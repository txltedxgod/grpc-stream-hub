# grpc-stream-hub

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/grpc-stream-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/grpc-stream-hub/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Прототип pub/sub хаба кімнат і базовий каркас gRPC-сервера на **Go** (`server/hub.go`, `server/interceptor.go`, `proto/chat/chat.proto`).

## Ключові особливості

- **Чітка структура на Go** — основні компоненти зосереджені в `Dockerfile`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    IN[Клієнт / Цілі] --> CORE[Основні пакети Go]
    CORE --> OUT[Метрики / Вивід]
```

## Структура проєкту

```text
Dockerfile
client/ (main.go)
go.mod
go.sum
proto/ (chat)
server/ (hub.go, hub_test.go, interceptor.go, main.go)
```

## Швидкий старт

```bash
go build ./...
```

### Docker

```bash
docker build -t grpc-stream-hub .
```

## Тестування

```bash
go vet ./...
go test -v -race ./...
```

## Ліцензія

[MIT](LICENSE)
