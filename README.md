# Go gRPC Microservices

A learning-focused microservices project written in Go. It demonstrates gRPC services, Protocol Buffers, REST-to-gRPC communication, in-memory storage, Docker images, and service discovery through Docker Compose networking.

The project is made up of:

- A REST API gateway on port `8080`
- A task gRPC service on port `50051`
- A user gRPC service on port `50052`

## Features

- REST endpoints for creating users and managing tasks
- Separate task and user gRPC services
- Protocol Buffer request and response definitions
- REST-to-gRPC proxying through the API gateway
- Request context propagation from the gateway to downstream services
- gRPC status-to-HTTP status mapping
- Gorilla Mux routing
- Thread-safe in-memory storage for users and tasks
- Unary gRPC server interceptors for logging and timing
- Multi-stage Docker builds
- Docker Compose networking between services

## Tech Stack

- Go 1.26.4
- gRPC
- Protocol Buffers
- Gorilla Mux
- Docker and Docker Compose
- Alpine Linux runtime images

## Project Structure

```text
go-grpc-microservices/
├── api-gateway/
│   ├── Dockerfile
│   ├── go.mod
│   └── main.go
├── grpc-basics/
│   ├── proto/
│   │   ├── task.proto
│   │   ├── task.pb.go
│   │   └── task_grpc.pb.go
│   ├── server/
│   │   └── main.go
│   ├── Dockerfile
│   └── go.mod
├── user-service/
│   ├── proto/
│   │   ├── user.proto
│   │   ├── user.pb.go
│   │   └── user_grpc.pb.go
│   ├── server/
│   │   └── main.go
│   ├── Dockerfile
│   └── go.mod
├── compose.yaml
└── docker-backend-learning.md
```

The repository contains separate Go modules. Run Go commands from the module directory, or run a specific Go file when the directory contains experimental duplicate implementations.

## Prerequisites

- Go 1.26.4 or later
- Docker with the Compose plugin
- Protocol Buffer compiler `protoc`
- `protoc-gen-go`
- `protoc-gen-go-grpc`
- Optional: Evans gRPC CLI

## Quick Start

### Run the services locally

Open three terminals in the repository root.

Start the task service:

```bash
cd grpc-basics
go run ./server/main.go
```

Start the user service:

```bash
cd user-service
go run ./server/main.go
```

Start the REST gateway:

```bash
cd api-gateway
go run .
```

The services will listen on:

| Service | Address |
| --- | --- |
| REST API gateway | `http://localhost:8080` |
| Task gRPC service | `localhost:50051` |
| User gRPC service | `localhost:50052` |

### Run with Docker Compose

From the repository root:

```bash
docker compose up --build
```

This builds and starts all three services on the `grpc-net` network. Only the gateway is published to the host, on `http://localhost:8080`; the gRPC ports are reachable only inside the network, so use the local run above for Evans. Stop everything with `docker compose down`. Add `sudo` before `docker` if your Docker setup requires it.

### Run individual Docker images

Build the images from the repository root:

```bash
docker build -t task-service -f grpc-basics/Dockerfile ./grpc-basics
docker build -t user-service -f user-service/Dockerfile ./user-service
docker build -t api-gateway -f api-gateway/Dockerfile .
```

Run the gRPC services on a shared Docker network:

```bash
docker network create grpc-net

docker run -d --name task-service --network grpc-net task-service
docker run -d --name user-service --network grpc-net user-service

docker run -d --name api-gateway \
  --network grpc-net \
  -p 8080:8080 \
  -e TASK_SERVICE_ADDR=task-service:50051 \
  -e USER_SERVICE_ADDR=user-service:50052 \
  api-gateway
```

The API gateway is published on `http://localhost:8080`.

## REST API

### Create a user

```bash
curl -X POST http://localhost:8080/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Gajendra","email":"gajendra@example.com"}'
```

### Create a task

Create a user first, then use the returned user ID:

```bash
curl -X POST http://localhost:8080/tasks \
  -H "Content-Type: application/json" \
  -d '{"description":"Learn gRPC","user_id":1}'
```

### List tasks

```bash
curl http://localhost:8080/tasks
```

The response includes each task together with the associated user.

### Get a task

```bash
curl http://localhost:8080/tasks/1
```

### Complete a task

```bash
curl -X PUT http://localhost:8080/tasks/1
```

## REST Response Behavior

The gateway maps gRPC status codes to HTTP status codes:

| gRPC status | HTTP status |
| --- | --- |
| `InvalidArgument` | `400 Bad Request` |
| `NotFound` | `404 Not Found` |
| `AlreadyExists` | `409 Conflict` |
| `DeadlineExceeded` | `504 Gateway Timeout` |
| `Unavailable` | `503 Service Unavailable` |
| `Unauthenticated` | `401 Unauthorized` |
| Other server errors | `500 Internal Server Error` |

JSON errors use:

```json
{
  "error": "description cannot be empty"
}
```

## Architecture

```text
HTTP client
    |
    v
API Gateway (:8080)
    ├── gRPC TaskClient ─────> Task Service (:50051)
    └── gRPC UserClient ─────> User Service (:50052)
```

The gateway checks that the user exists (via `GetUser`) before creating a task, creates or retrieves tasks through the task service, and combines task and user data in list and detail responses.

## Protocol Buffer Generation

Install the protobuf tools:

```bash
brew install protobuf
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
export PATH="$PATH:$(go env GOPATH)/bin"
```

Regenerate task stubs:

```bash
cd grpc-basics
protoc --go_out=. --go_opt=paths=source_relative \
  --go-grpc_out=. --go-grpc_opt=paths=source_relative \
  proto/task.proto
```

Regenerate user stubs:

```bash
cd user-service
protoc --go_out=. --go_opt=paths=source_relative \
  --go-grpc_out=. --go-grpc_opt=paths=source_relative \
  proto/user.proto
```

## Evans gRPC Client

Install Evans and connect directly to the task service:

```bash
brew install evans
evans --host localhost --port 50051 repl
```

Useful REPL commands:

```text
show package
package task
show service
service TaskService
show message
call CreateTask
call GetTask
call ListTasks
call CompleteTask
```

The task service can also be used with the proto file directly:

```bash
evans --host localhost --port 50051 -r repl --proto grpc-basics/proto/task.proto
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `TASK_SERVICE_ADDR` | Task gRPC service address | `localhost:50051` |
| `USER_SERVICE_ADDR` | User gRPC service address | `localhost:50052` |

## Design Decisions

- Tasks and users are stored in memory, so data is reset whenever a service restarts.
- User ID and task ID values start at `1`.
- Concurrent access to each in-memory store is protected with a mutex.
- The task service adds RFC3339 timestamps for creation and completion.
- The gateway creates task and user gRPC clients once during startup.
- The gateway forwards the HTTP request context into downstream gRPC calls.
- Docker runtime images contain only compiled binaries and CA certificates.

## Tests

The repository has no dedicated automated test suite. Build and compile the active server entry points with:

```bash
cd grpc-basics
go build ./server/main.go

cd ../user-service
go build ./server/main.go

cd ../api-gateway
go build .
```

Remove generated binaries after validation if they are written into the repository directories.

## Known Limitations

- The services use in-memory storage and are not persisted.
- `grpc-basics/client/client.go` is an earlier example client excluded from builds by a `//go:build ignore` tag; `client/main.go` is the default client.
- The task service does not expose task deletion or user listing through the REST gateway.
- There is no authentication, authorization, TLS, or production database.
- IDs and state are process-local and do not survive restarts.

## Troubleshooting

- **Go reports missing checksums:** run `go mod download` in the affected module directory.
- **Protobuf plugin not found:** add `$(go env GOPATH)/bin` to `PATH`.
- **Gateway cannot reach a service:** verify the service address and that all processes or containers are on the same network.
- **Docker container cannot resolve another service:** use the Compose service name or Docker network container name, not `localhost`.
- **Port 8080 is already in use:** stop the existing process or change the gateway host port mapping.
