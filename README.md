# Museu do Holocausto de Curitiba — Raspberry Pi | Modelo Libras

## 1. Objetivo

Configurar um Raspberry Pi dedicado à reprodução contínua de um vídeo do modelo Libras, em tela cheia, diretamente pela saída de vídeo do equipamento, sem ambiente gráfico e sem depender de internet durante a reprodução.

**Homologação inicial:** 22/12/2026. A inicialização automática após reboot foi confirmada no equipamento de teste. Os testes de estabilidade prolongada, operação offline e partida a frio ainda devem ser concluídos.

## 2. Ambiente de referência

| Item | Configuração |
| --- | --- |
| Sistema operacional | Raspberry Pi OS Lite (sem desktop) |
| Armazenamento de teste | microSD de 16 GB |
| Player | VLC 3.0.24 (cvlc), versão observada no teste |
| Usuário do sistema | `Definido durante a gravação do cartão pelo Raspberry Pi Imager` |
| Vídeo local | `/opt/videos/video.mp4` |
| Script | `/usr/local/bin/video-loop.sh` |
| Serviço | `video-loop.service` |
| Saída de vídeo | DRM, 1920 × 1080 observados no teste |
| Áudio | Desativado nesta configuração |

O modelo exato do Raspberry Pi e a versão do sistema não foram registrados no teste inicial. Antes de replicar a instalação, registrar:

```bash
cat /proc/device-tree/model
echo
cat /etc/os-release
uname -m
whoami
df -h /
```

## 3. Instalação do player

Iniciar o Raspberry Pi OS Lite, acessar o terminal com o usuário definido para reprodução e executar:

```bash
sudo apt update
sudo apt install -y --no-install-recommends vlc-bin vlc-plugin-base
```

Não é necessário instalar um ambiente gráfico para essa configuração.

## 4. Preparar o vídeo

Criar o diretório de reprodução:

```bash
sudo mkdir -p /opt/videos
sudo chown "$(id -un):$(id -gn)" /opt/videos
sudo chmod 755 /opt/videos
```

Transferir o vídeo para `/opt/videos/video.mp4`. Se o arquivo já estiver no diretório pessoal, por exemplo:

```bash
cp ~/video.mp4 /opt/videos/video.mp4
ls -lh /opt/videos/video.mp4
```

Utilizar preferencialmente vídeo MP4/H.264, com resolução compatível com o equipamento e o monitor. Não incluir vídeos institucionais ou materiais protegidos no repositório sem autorização.

## 5. Teste manual

Executar sem `sudo`:

```bash
cvlc -I rc --fullscreen --loop --no-osd --no-video-title-show --no-audio /opt/videos/video.mp4
```

Verificar a imagem na tela e o retorno ao início do vídeo após o término. O parâmetro `-I rc` habilita uma interface de controle por terminal.

Para encerrar corretamente, digitar:

```text
quit
```

Pressionar Enter. No equipamento de teste, esse método funcionou; Ctrl+C não encerrou o player corretamente. Ctrl+Z apenas suspende o processo e não deve ser usado como forma normal de encerramento.

## 6. Script de reprodução

```bash
sudo nano /usr/local/bin/video-loop.sh
```

Conteúdo:

```bash
#!/bin/bash

sleep 5

exec /usr/bin/cvlc \
    -I dummy \
    --fullscreen \
    --loop \
    --no-osd \
    --no-video-title-show \
    --no-audio \
    /opt/videos/video.mp4
```

Salvar o arquivo e aplicar:

```bash
sudo chmod +x /usr/local/bin/video-loop.sh
```

A espera de cinco segundos precede a execução do player. A interface `dummy` permite executá-lo sem interação pelo terminal; `exec` substitui o processo do script pelo VLC.

## 7. Serviço de inicialização automática

Criar o arquivo:

```bash
sudo nano /etc/systemd/system/video-loop.service
```

Conteúdo:

```ini
[Unit]
Description=Video Loop
After=local-fs.target

[Service]
Type=simple
User=$(id -un)
ExecStart=/usr/local/bin/video-loop.sh
Restart=always
RestartSec=2
StandardInput=null
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Alterar `User=mainoffice` caso outro usuário não privilegiado seja utilizado. Não executar o VLC como root.

O serviço não depende de login automático e não reserva o terminal tty1. Não manter outros serviços de reprodução ativos simultaneamente.

Recarregar e testar:

```bash
sudo systemctl daemon-reload
sudo systemctl start video-loop
sudo systemctl status video-loop --no-pager
```

Verificar a imagem no monitor. Testar a interrupção e a retomada:

```bash
sudo systemctl stop video-loop
sudo systemctl start video-loop
```

Após validar a reprodução, habilitar o serviço no boot e reiniciar:

```bash
sudo systemctl enable video-loop
sudo reboot
```

O Raspberry deve iniciar diretamente a reprodução em tela cheia após a inicialização do sistema.

## 8. Manutenção

Os comandos abaixo podem ser executados via SSH se ele estiver habilitado e houver conectividade, ou em um terminal local disponível.

| Ação | Comando |
| --- | --- |
| Parar a reprodução | `sudo systemctl stop video-loop` |
| Iniciar | `sudo systemctl start video-loop` |
| Reiniciar | `sudo systemctl restart video-loop` |
| Verificar status | `sudo systemctl status video-loop --no-pager` |
| Desativar o boot automático | `sudo systemctl disable --now video-loop` |
| Reativar o boot automático | `sudo systemctl enable --now video-loop` |
| Consultar logs recentes | `sudo journalctl -u video-loop -n 100 --no-pager` |
| Acompanhar logs | `sudo journalctl -u video-loop -f` |
| Verificar espaço em disco | `df -h /` |

### Substituição do vídeo

Parar o serviço antes de substituir o material. A nova mídia deve manter o nome `video.mp4`.

```bash
sudo systemctl stop video-loop
cp ~/novo-video.mp4 /opt/videos/video.mp4
ls -lh /opt/videos/video.mp4
sudo systemctl start video-loop
```

Confirmar a reprodução no monitor. Manter uma cópia de segurança do conteúdo original antes de sobrescrever.

## 9. Problemas observados e resolução

| Mensagem ou ocorrência | Tratamento |
| --- | --- |
| PulseAudio server connection failure | Raspberry Pi OS Lite utiliza ALSA; no ambiente testado a mensagem não impediu a reprodução. A configuração Libras atual está sem áudio. |
| globalhotkeys initialization failed | Aviso referente à inicialização de atalhos globais em ambiente sem desktop. |
| qt-fullscreen-screennumber does not exist | Aviso observado mesmo quando o DRM foi inicializado; não foi impeditivo na configuração testada. |
| video output creation failed / failed to create video output | Ocorreu após a suspensão de uma instância anterior com Ctrl+Z. O processo anterior foi encerrado e o novo teste conseguiu inicializar o DRM. |
| Ctrl+C não interrompe o vídeo | Utilizar `quit` no teste manual com `-I rc`; no serviço, utilizar `systemctl stop video-loop`. |
| Using DRM Video Accel for hardware decoding | Mensagem positiva indicando uso do mecanismo de decodificação por hardware. |

Caso haja um processo manual suspenso, verificar os jobs e identificar os processos:

```bash
jobs -l
pgrep -a vlc
```

Encerrar uma instância do serviço com `systemctl stop`. Somente se uma instância manual permanecer suspensa e não puder ser encerrada normalmente, utilizar o comando de recuperação usado no teste (ele encerra todos os processos VLC do usuário atual):

```bash
pkill -9 -u "$(id -u)" -x vlc
pgrep -a vlc
```

Se a imagem continuar ausente, consultar os logs do serviço e as conexões DRM disponíveis:

```bash
sudo journalctl -u video-loop -n 100 --no-pager
kmsprint | grep Connector
```

Não instalar desktop nem trocar o player antes de investigar os logs e a saída de vídeo.

## 10. Checklist de homologação

- [x] Instalação no cartão de 16 GB.
- [x] Inicialização do VLC com saída DRM e decodificação por hardware.
- [x] Encerramento manual com `quit`.
- [x] Inicialização automática do vídeo após reboot.
- [ ] Confirmar reprodução contínua durante vários ciclos e horas.
- [ ] Confirmar funcionamento sem conexão de rede.
- [ ] Confirmar partida a frio após desligamento normal e religamento.
- [ ] Verificar se a tela permanece ativa durante operação prolongada.
- [ ] Registrar modelo e versão do sistema usados em produção.

## Referência

- [Documentação oficial do Raspberry Pi OS — reprodução de áudio e vídeo](https://www.raspberrypi.com/documentation/computers/os.html#play-audio-and-video)
