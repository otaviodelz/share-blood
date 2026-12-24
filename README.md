# ShareBlood

Aplicação de compartilhamento de tela (apresentador + espectador) e servidor relay desenvolvidos **inteiramente em Blood**.

## Arquitetura do Workspace

- [`protocol/`](protocol/) — Biblioteca pura em Blood: geração/normalização/formatação de códigos de sala (`XXX-XXX`), protocolo binário emoldurado sobre TCP (`HelloHost`, `RoomCreated`, `JoinRoom`, `Joined`, `Frame`, `ViewerCount`, `StopShare`, `Error`, `Ping`/`Pong`) e utilitários de socket.
- [`server/`](server/) — Servidor relay TCP concorrente em Blood (`std.sys.Net`, `std.sys.Random`, `std.tasks.PoolTasks`, `std.sync.Shared`/`Mutex`/`Channel`): gera códigos únicos de 6 caracteres, gerencia salas ativas e retransmite o quadro mais recente do apresentador para múltiplos espectadores simultâneos sem acúmulo de fila.
- [`app/`](app/) — Aplicação desktop nativa em Blood (interface GPU via `SDL3` + `FreeType`, transmissão direta **H.264 Annex-B** acelerada por GPU via `gpu-screen-recorder` sem `ffmpeg` no Wayland, decodificação H.264 via `libavcodec` direto para `SDL_PIXELFORMAT_IYUV` na GPU com zero conversão RGB na CPU, fallback automático para `grim`/`x11grab`, e renderização event-driven).

## Como executar

Garanta que o Blood esteja no `PATH`:

```sh
export PATH="$HOME/.blood/bin:$PATH"
```

### 1. Iniciar o servidor relay

```sh
./share-blood-server --host 0.0.0.0 --port 7878
# ou diretamente via Blood:
blood run server.main -- --host 0.0.0.0 --port 7878
```

### 2. Abrir a aplicação desktop

```sh
./share-blood-app
# ou diretamente via Blood:
blood run app.main
```

Opções úteis de linha de comando:

```sh
./share-blood-app --server 127.0.0.1:7878 --quality nativa --fps 60 --share
./share-blood-app --server 127.0.0.1:7878 --portal
./share-blood-app --server 127.0.0.1:7878 --watch K7M-4PX
```

### Como usar

1. **Compartilhar tela ou janela:** na aba **COMPARTILHAR**, escolha o endereço do servidor, a **FONTE** (**TELA INTEIRA**, **JANELA** — selecionando uma janela aberta na lista do Hyprland — ou **PORTAL** — seletor nativo do compositor via PipeWire que isola a janela mesmo em outro workspace ou atrás de outras), a **RESOLUÇÃO** (`RÁPIDA`, `MÉDIA`, `ALTA` ou `NATIVA`) e a **TAXA DE QUADROS** (`30 FPS` ou `60 FPS`), e clique em **INICIAR COMPARTILHAMENTO**. Um código de 6 caracteres (ex.: `K7M-4PX`) será exibido no topo junto com o botão **copiar**, contador de espectadores ao vivo e prévia.
2. **Assistir:** em outra instância da aplicação (ou em outra máquina na rede), abra a aba **Assistir**, informe o endereço do servidor e o código recebido (aceita com ou sem hífen, maiúsculas ou minúsculas; `Ctrl+V` cola) e clique em **Assistir Tela**. Pressione `F11` para alternar tela cheia.

## Compilação e testes

```sh
blood check
blood test
blood build server.main -o ./share-blood-server
blood build app.main -o ./share-blood-app
```
