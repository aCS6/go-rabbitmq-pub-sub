# go-rabbitmq-pub-sub

Starter codebase for the **Pub/Sub with RabbitMQ in Go** (Peril) hands-on project on Banglay Backend.

## Structure

- `cmd/server` — Game server entry point
- `cmd/client` — Game client entry point
- `internal/gamelogic` — Core Peril game logic (spawn, move, war, pause, log writer)
- `internal/routing` — Exchange names, routing key constants, and message models
- `rabbit.sh` — Helper script to start, stop, and view logs of the local RabbitMQ Docker container
- `multiserver.sh` — Helper script to launch multiple server instances for scaling exercises

## Quick Start

```bash
./rabbit.sh start
go run ./cmd/server
go run ./cmd/client
```
