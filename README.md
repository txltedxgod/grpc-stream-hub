# grpc-stream-hub

[English](README.md) · [Українська](README.uk.md)

Prototype pub/sub room hub and gRPC server scaffolding in **Go** (`server/hub.go`, `server/interceptor.go`, `proto/chat/chat.proto`).

---

## Current Implementation Status

- **In-memory Hub (`server/hub.go`)**: Implements room-based subscription and message broadcasting, covered by unit tests (`server/hub_test.go`).
- **gRPC & Client (`server/main.go`, `client/main.go`)**: Currently scaffolding — generated `*.pb.go` bindings and gRPC service registration on `grpcServer` are not yet wired up, and `client/main.go` reads stdin locally without opening a gRPC stream.

## Quick Start & Testing

```bash
go vet ./...
go test -v -race ./...
go build -v ./...
```

## License

[MIT](LICENSE)
