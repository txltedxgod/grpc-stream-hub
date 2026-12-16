# grpc-stream-hub

[English](README.md) · [Українська](README.uk.md)

Прототип pub/sub хаба кімнат і базовий каркас gRPC-сервера на **Go** (`server/hub.go`, `server/interceptor.go`, `proto/chat/chat.proto`).

---

## Поточний стан реалізації

- **In-memory хаб (`server/hub.go`)**: Реалізує підписку на кімнати та розсилку повідомлень; покритий юніт-тестами (`server/hub_test.go`).
- **gRPC і клієнт (`server/main.go`, `client/main.go`)**: Наразі перебувають у стадії каркасу — згенеровані `*.pb.go` файли та реєстрація gRPC-сервісу ще не підключені, а `client/main.go` читає stdin локально без відкриття gRPC-стріму.

## Запуск і тестування

```bash
go vet ./...
go test -v -race ./...
go build -v ./...
```

## Ліцензія

[MIT](LICENSE)
