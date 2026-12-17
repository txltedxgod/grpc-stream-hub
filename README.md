# grpc-stream-hub

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/grpc-stream-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/grpc-stream-hub/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Prototype pub/sub room hub and gRPC server scaffolding in **Go** (`server/hub.go`, `server/interceptor.go`, `proto/chat/chat.proto`).

## Highlights

- **Focused Go codebase** — structured around `Dockerfile`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    IN[Client / Targets] --> CORE[Core Go Packages]
    CORE --> OUT[Metrics / Output]
```

## Project layout

```text
Dockerfile
client/ (main.go)
go.mod
go.sum
proto/ (chat)
server/ (hub.go, hub_test.go, interceptor.go, main.go)
```

## Quick start

```bash
go build ./...
```

### Docker

```bash
docker build -t grpc-stream-hub .
```

## Testing

```bash
go vet ./...
go test -v -race ./...
```

## License

[MIT](LICENSE)
