# ShareBlood

Aplicação de compartilhamento de tela/janelas (apresentador + espectador) e servidor relay desenvolvidos **100% em Blood** para **Linux e Windows**.

## Arquitetura do Workspace (PAL — Platform Abstraction Layer)

- [`protocol/`](protocol/) — Biblioteca pura em Blood (zero FFI):
  - Códigos de sala (`XXX-XXX`), protocolo binário TCP emoldurado (`HelloHost`, `RoomCreated`, `JoinRoom`, `Joined`, `Frame`, `ViewerCount`, `StopShare`, `Error`, `Ping`/`Pong`)
  - **Codec de vídeo 100% Blood (`protocol/tile.blood`)**: **Tile-Delta 64×64 + LZ4** (`pkg/lz4`) em formato BGRA32 (zero byte-swap tanto em Win32 DIB quanto em SDL3 GPU), com detecção SIMD de tiles sujos (`std.bytes.eq`), skip de tela estática (0 bytes na rede) e conversão/redimensionamento nativo em Blood.
- [`server/`](server/) — Servidor relay TCP concorrente multiplataforma em Blood (`std.sys.Net`, `std.sys.Random`, `std.tasks.PoolTasks`, `Shared<Vec<u8>>` zero-copy GOP fan-out + `WaitFlag` sem polling).
- [`app/`](app/) — Aplicação desktop multiplataforma com visual inspirado em `blood-lang.org`:
  - `main.blood`, `ui.blood`, `worker.blood` — 100% independentes de sistema operacional.
  - [`app/platform/platform.blood`](app/platform/platform.blood) — PAL unificada com despacho em tempo de compilação via `std.os.target()`.
  - [`app/platform/linux.blood`](app/platform/linux.blood) — Backend Linux (`@target(os: "linux")`): SDL3 + FreeType (`Adwaita Mono`), Hyprland Unix IPC + Wayland Portal, captura GPU via `gpu-screen-recorder`, decodificação VAAPI H.264 e suporte a **BLOOD LZ4** (Linux ↔ Windows) e **H.264 GPU** (Linux ↔ Linux).
  - [`app/platform/windows.blood`](app/platform/windows.blood) — Backend Windows nativo (`@target(os: "windows")`): **zero DLLs de terceiros e zero FFmpeg** — usa exclusivamente `user32.dll`, `gdi32.dll` e `kernel32.dll` para janela nativa, renderização GDI double-buffered com `Consolas` ClearType, listagem de janelas em Z-order, clipboard UTF-16 e captura de tela/janela (`BitBlt` + cursor / `PrintWindow(PW_RENDERFULLCONTENT)`) integrada ao codec **BLOOD LZ4**.

## Como executar

### Linux

```sh
export PATH="$HOME/.blood/bin:$PATH"

# 1) Servidor relay
./share-blood-server --host 0.0.0.0 --port 7878

# 2) App desktop (padrão: BLOOD LZ4 compatível com Windows e Linux)
./share-blood-app
./share-blood-app --server 127.0.0.1:7878 --codec lz4 --quality media --fps 60 --share
./share-blood-app --server 127.0.0.1:7878 --codec h264 --quality nativa --fps 60 --share
./share-blood-app --server 127.0.0.1:7878 --watch K7M-4PX
```

### Windows (executáveis standalone sem DLLs extras)

Pré-requisitos no Windows 10/11 x64: PowerShell 7, Blood (`install.ps1`), Clang 16+, `lld-link`, MSVC Build Tools e Windows SDK.

```powershell
blood pkg fetch
blood check
blood test
blood build server.main -o share-blood-server.exe
blood build app.main -o share-blood-app.exe

# Iniciar servidor ou app
.\share-blood-server.exe --host 0.0.0.0 --port 7878
.\share-blood-app.exe --server 192.168.1.10:7878
```

> **Interoperabilidade Linux ↔ Windows:** o servidor relay funciona em qualquer um dos dois sistemas. Para compartilhar entre Linux e Windows (em qualquer direção), use o codec **`BLOOD LZ4`** (padrão em ambos os sistemas). O espectador detecta o codec automaticamente.

## Compilação, testes e CI

```sh
blood check
blood test
blood build server.main -o ./share-blood-server
blood build app.main -o ./share-blood-app

# Verificação cruzada de LLVM IR para Windows a partir do Linux:
blood build app.main --target x86_64-pc-windows-msvc --emit ir -o /tmp/win-app-ir
```

O workflow [`.github/workflows/build.yml`](.github/workflows/build.yml) executa `blood check`, `blood test` e gera binários nativos em `ubuntu-latest` e `windows-latest`.
