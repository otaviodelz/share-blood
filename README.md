# ShareBlood

Aplicação de compartilhamento de tela/janelas para **jogos e vídeo em 30/60 FPS** (apresentador + espectador) e servidor relay desenvolvidos **100% em Blood** para **Linux e Windows**.

## Arquitetura do Workspace

- [`protocol/`](protocol/) — Biblioteca pura em Blood (zero FFI):
  - Códigos de sala (`XXX-XXX`), controle TCP emoldurado (`HelloHost`, `HelloHostAuth`, `RoomCreated`, `JoinRoom`, `Joined`, `UdpReady`, `RequestKeyframe` PLI, `ViewerCount`, `StopShare`, `Error`, `Ping`/`Pong`)
  - **Transporte UDP de baixa latência (`protocol/udp.blood`)**: fragmentação MTU-safe (≤ 1200 B), janela deslizante com remontagem fora de ordem, detecção instantânea de perda de pacotes + PLI (`RequestKeyframe`) sem Head-of-Line Blocking e **fallback automático para TCP** se o firewall bloquear UDP.
  - **Áudio em tempo real 100% Blood (`protocol/audio.blood`)**: estéreo 48 kHz em pacotes autocontidos de 20 ms com compressão **IMA-ADPCM 4:1** (967 B / ~386 kbps por datagrama UDP, com detecção de silêncio 0 bps); captura PipeWire (`parec`) + reprodução SDL3 Audio no Linux e reprodução nativa `winmm.dll` (`waveOut`) no Windows, com botões **`SOM: ON/OFF`** e **`MUDO (M)`**.
  - **Codec 100% Blood (`protocol/tile.blood`)**: **Tile-Delta 64×64 + LZ4** em BGRA32 (zero byte-swap no Windows GDI e Linux SDL3) para interoperabilidade Linux ↔ Windows.
- [`server/`](server/) — Servidor relay híbrido **TCP Controle + UDP Mídia** em Blood (`std.sys.Net`, `std.sys.Poll`, `std.sys.Random`, `std.tasks.PoolTasks`):
  - Encaminhamento UDP de fragmentos em < 1 ms (zero re-encoding, zero remontagem no caminho quente), cache de keyframes para quem entra atrasado, ponte automática para clientes só-TCP, autenticação por senha (`--password` / `SB_PASSWORD`), limites `--max-rooms` e `--max-viewers`, e unit `systemd` pronta ([`server/share-blood-server.service`](server/share-blood-server.service)).
- [`app/`](app/) — Aplicação desktop multiplataforma com arquitetura **PAL** (`app/platform/`) e visual inspirado em `blood-lang.org`:
  - [`app/platform/linux.blood`](app/platform/linux.blood) — SDL3 + FreeType (`Adwaita Mono`), Hyprland Unix IPC + Wayland Portal, captura GPU (`gpu-screen-recorder`), decodificação VAAPI H.264 e suporte a **`H.264 GPU`** e **`BLOOD LZ4`**.
  - [`app/platform/windows.blood`](app/platform/windows.blood) — Backend **Win32 nativo** (`user32.dll` + `gdi32.dll` + `kernel32.dll`, **zero DLLs de terceiros e zero FFmpeg**): GDI double-buffered com `Consolas` ClearType, captura de tela (`BitBlt` + cursor) e janela (`PrintWindow`), listagem de janelas e clipboard UTF-16.

## Como executar localmente

### 1. Servidor relay (TCP + UDP na porta 7878)

```sh
export PATH="$HOME/.blood/bin:$PATH"

# Modo aberto (teste local)
./share-blood-server --host 0.0.0.0 --port 7878

# Modo protegido por senha (recomendado na internet; padrao: max 5 salas simultaneas)
SB_PASSWORD="minha-senha-secreta" ./share-blood-server --host 0.0.0.0 --port 7878 --max-rooms 5 --max-viewers 20
```

Opções do servidor:
- `--host` (padrão `0.0.0.0`)
- `--port` (padrão `7878` — abre **TCP e UDP** na mesma porta)
- `--udp-port N` ou `--no-udp` (controla a porta UDP separadamente ou desativa UDP)
- `--password SENHA` ou variável de ambiente `SB_PASSWORD` (exige senha para abrir salas)
- `--max-rooms N` (padrão `5`), `--max-viewers N` (padrão `20`), `--workers N` (padrão `64`)

### 2. Aplicação desktop

```sh
# Linux (abre a interface gráfica)
./share-blood-app

# Exemplos via CLI:
./share-blood-app --server 127.0.0.1:7878 --password minha-senha --codec h264 --quality nativa --fps 60 --share
./share-blood-app --server 127.0.0.1:7878 --codec lz4 --quality media --fps 60 --share
./share-blood-app --server 127.0.0.1:7878 --watch K7M-4PX
```

Na barra superior durante a transmissão/visualização, o indicador **`UDP`** confirma que a mídia está trafegando por datagramas UDP de baixa latência (ou **`TCP`** caso a rede bloqueie UDP e ative o fallback automático).

## Deploy em Produção na Oracle Cloud Always Free (`systemd`, sem Docker)

Na **Oracle Cloud Always Free** (região **São Paulo**, 10 TB/mês grátis de saída), o `share-blood-server` roda com ~5 MB de RAM e ~0,3% de CPU. Diferente de WebRTC, ele **não precisa de `-public-ip`** atrás de NAT nem de domínio.

### 1. Compilar o binário para a arquitetura da sua VM

- **Se a VM for x86_64 (AMD/Intel):** compile aqui ou baixe `share-blood-server-linux-x64` da GitHub Release:
  ```sh
  BLOOD_CPU=generic blood build server.main -o ./share-blood-server
  ```
- **Se a VM for ARM64 (Oracle Ampere A1 — recomendado no Free Tier):** instale `clang` + Blood (`install.sh` suporta `linux-arm64`) na própria VM e compile lá:
  ```sh
  sudo apt-get update && sudo apt-get install -y clang git curl
  curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh | sh
  export PATH="$HOME/.blood/bin:$PATH"
  git clone https://github.com/SEU-USUARIO/share-blood.git && cd share-blood
  blood pkg fetch
  BLOOD_CPU=generic blood build server.main -o ./share-blood-server
  ```

### 2. Abrir porta `7878` (TCP e UDP) em DOIS lugares na Oracle Cloud

1. **Painel da Oracle (VCN → Security List → Ingress Rules):**
   - `0.0.0.0/0` · **TCP** · Destination Port `7878`
   - `0.0.0.0/0` · **UDP** · Destination Port `7878`
2. **Firewall interno da VM (`iptables`):**
   ```sh
   sudo iptables -I INPUT -p tcp --dport 7878 -j ACCEPT
   sudo iptables -I INPUT -p udp --dport 7878 -j ACCEPT
   sudo netfilter-persistent save
   ```

### 3. Instalar como serviço `systemd` (com senha + limite de 5 salas)

```sh
sudo mkdir -p /opt/share-blood
sudo cp share-blood-server /opt/share-blood/share-blood-server
sudo chmod +x /opt/share-blood/share-blood-server

sudo cp server/share-blood-server.service /etc/systemd/system/
sudo nano /etc/systemd/system/share-blood-server.service   # troque SB_PASSWORD!

sudo systemctl daemon-reload
sudo systemctl enable --now share-blood-server
journalctl -u share-blood-server -f
```

Depois, no `share-blood-app`, informe `SEU_IP_PUBLICO:7878` no campo **servidor** e a mesma senha no campo **senha** (quem assiste só precisa do IP e do código da sala!).

> **Segurança em redes públicas:** o protocolo atual ainda não usa TLS nativo (a cripto/TLS da std do Blood `0.0.21` é pré-alfa não auditada). Para tráfego 100% criptografado entre amigos hoje, recomenda-se rodar a VPS e os clientes na mesma rede **Tailscale / WireGuard**.

## Build no Windows (executáveis standalone sem DLLs extras)

Pré-requisitos no Windows 10/11 x64: PowerShell 7, Blood (`install.ps1`), Clang 16+, `lld-link`, MSVC Build Tools e Windows SDK.

```powershell
blood pkg fetch
blood check
blood test
blood build server.main -o share-blood-server.exe
blood build app.main -o share-blood-app.exe
```

## Compilação, testes e CI

```sh
blood check
blood test
blood build server.main -o ./share-blood-server
blood build app.main -o ./share-blood-app

# Verificação cruzada de LLVM IR para Windows a partir do Linux:
blood build app.main --target x86_64-pc-windows-msvc --emit ir -o /tmp/win-app-ir
```

O workflow [`.github/workflows/build.yml`](.github/workflows/build.yml) executa `blood check`, `blood test`, compila o servidor Linux portátil (`BLOOD_CPU=generic`) e os executáveis standalone Windows (`.exe` sem DLLs de terceiros), e publica uma **GitHub Release automática** sempre que você enviar uma tag `v*`:

```sh
git tag v0.1.0
git push origin main --tags
```

### Reconexão automática
- Se o Wi-Fi do **apresentador** oscilar, o servidor mantém a sala ativa por **30 segundos** sem desconectar os espectadores; o apresentador reconecta automaticamente com o **mesmo código** (`ReconnectHost`) e o vídeo/áudio retomam sozinhos.
- Se a internet do **espectador** piscar, o app tenta reconectar automaticamente na mesma sala com backoff progressivo (`1s → 2s → 3s → 5s`) até a conexão voltar.

## Code Signing Policy (SignPath Foundation)

Free code signing provided by [SignPath.io](https://signpath.io/), certificate by [SignPath Foundation](https://signpath.org/).

- **Committers and Reviewers:** [@otaviodelz](https://github.com/otaviodelz)
- **Approvers:** [@otaviodelz](https://github.com/otaviodelz)
- **Build & Release Integrity:** All signed Windows binaries are built reproducibly on GitHub-hosted runners (`windows-latest`) from this public repository via [`.github/workflows/build.yml`](.github/workflows/build.yml) and published with `SHA256SUMS.txt`.
- **Privacy Policy:** ShareBlood collects no telemetry, analytics, or personal data. Screen frames and audio are streamed solely to the user-configured relay server while an active room session is running and are never stored on disk.
