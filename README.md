# Reef

<!-- product-intro-video -->
<a href="https://github.com/awdemos/reef/releases/download/intro-video/awdemos-reef-intro.mp4?v=3"><img src="https://github.com/awdemos/reef/releases/download/intro-video/awdemos-reef-preview.gif?v=3" alt="Reef intro video preview (click for full video with sound)" width="100%"></a>

<p align="center"><a href="https://github.com/awdemos/reef/releases/download/intro-video/awdemos-reef-intro.mp4?v=3">Watch or download the intro video with sound (MP4)</a> | <a href="https://github.com/awdemos/reef/releases/download/intro-video/awdemos-reef-poster.jpg?v=3">Poster image</a></p>
<!-- /product-intro-video -->


Reef is a Rust control plane for the CowabungaAI project. It serves OpenAI-compatible HTTP endpoints, orchestrates runs through an async worker, talks to inference backends over gRPC, and stores state in Postgres, libSQL, or memory.

## Why it exists

The original Python control plane worked, but had rough edges at scale: request handling blocked on retrieval and token generation, storage code was tied to one hosted database, and deployment meant managing Python environments and CUDA variants in air-gapped networks. Reef replaces that with a single compiled binary, a storage trait with three implementations, and an event-sourced run worker.

| Problem | Reef approach |
|---|---|
| Request-blocking inference | Event-sourced run engine with an async worker queue |
| One-database storage code | One `StorageBackend` trait: Postgres, libSQL, or in-memory |
| Plaintext gRPC to backends | `tonic` clients, with mTLS still on the roadmap |
| Python deployment in air-gapped sites | Single static binary plus model weights |
| Hardcoded vector dimensions | Backend capability registry with dynamic model advertisement |

## What it does

Reef is a Cargo workspace. Each crate has one job:

| Crate | Purpose |
|---|---|
| `crates/reef` | Binary entry point: CLI parsing, server startup, background worker |
| `crates/reef-api` | HTTP layer built on axum: routing, middleware, request/response models |
| `crates/reef-engine` | Run orchestration, backend registry, model downloading, gRPC and embedded backends |
| `crates/reef-storage` | Storage trait plus in-memory, Postgres and libSQL implementations, and SQL migrations |
| `crates/reef-rag` | Retrieval augmented generation (RAG) document parsing and processing graph |
| `crates/reef-proto` | Protocol buffer definitions under `proto/cowabunga_sdk`, compiled with `tonic-build` and `prost` |

The API crate contains route modules for chat, threads, assistants, files, vector stores, API keys, metrics and a `dev` module, plus auth middleware and shared state. The engine crate contains a capability registry, a run state machine, a worker loop, a model puller, and backend implementations for gRPC and for an embedded runtime. The RAG crate splits into a parser and a directed acyclic graph (DAG) of processing steps. The storage crate exposes one `StorageBackend` trait with three implementations, so CRUD code does not care which database is behind it.

## Requirements

- Rust 1.80 or newer (the workspace sets `rust-version = "1.80"`, edition 2021).
- Optional: a Postgres database with the `pgvector` extension if you want the Postgres storage backend.
- Optional: a running gRPC inference backend that implements the `cowabunga_sdk` services.

The `reef-proto` crate generates Rust code from its `.proto` files at build time through `tonic-build` and `prost`.

## Build and test

Run cargo commands from the repository root, where the workspace `Cargo.toml` lives.

```bash
cargo build --release
cargo test --workspace
```

To test a single crate:

```bash
cargo test -p reef-engine --lib
cargo test -p reef-storage --lib
cargo test -p reef-api --test integration
```

## CLI

The subcommands are:

```
Usage: reef <COMMAND>

Commands:
  serve     Start the API server and run worker
  worker    Start only the background run worker
  pull      Pull a model from HuggingFace or NGC
  list      List cached models
  run       Run a model interactively (embedded inference)
  migrate   Run database migrations
  health    Health check against a running server
  help      Print this message or the help of the given subcommand(s)
```

`crates/reef/src/cli.rs` is the source of truth for the current subcommands and flags, and server startup and the worker loop live next to it in `crates/reef/src/server.rs` and `crates/reef/src/worker.rs`.

### Start the server

In-memory storage, which is the default and needs no database:

```bash
cargo run -- serve
```

With Postgres:

```bash
export DATABASE_URL="postgres://user:password@localhost/cowabungaai"
cargo run -- serve --storage postgres
```

With Turso:

```bash
export TURSO_URL="libsql://your-db.turso.io"
export TURSO_AUTH_TOKEN="your-token"
cargo run -- serve --storage turso
```

## API

Reef implements the OpenAI API shape. Key endpoints:

| Endpoint | Description |
|---|---|
| `POST /v1/chat/completions` | Chat with streaming SSE support |
| `POST /v1/embeddings` | Text embeddings |
| `POST /v1/threads` | Create conversation thread |
| `POST /v1/threads/{id}/messages` | Add message to thread |
| `POST /v1/threads/{id}/runs` | Execute assistant run |
| `POST /v1/assistants` | Create assistant |
| `POST /v1/files` | Upload file (multipart) |
| `POST /v1/vector_stores` | Create vector store |
| `POST /v1/api_keys` | Generate API key |
| `GET /metrics` | Runtime metrics |

Chat completion with streaming:

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama-3.1-8b",
    "messages": [{"role": "user", "content": "Hello!"}],
    "stream": true
  }'
```

Create an API key:

```bash
curl http://localhost:8080/v1/api_keys \
  -H "Authorization: Bearer your-jwt" \
  -H "Content-Type: application/json" \
  -d '{"name": "production", "scopes": ["read", "write"]}'
```

## Model management

Pull a model from HuggingFace Hub:

```bash
cargo run -- pull hf:TheBloke/Llama-2-7B-GGUF/llama-2-7b.Q4_K_M.gguf
```

Pull from NVIDIA NGC:

```bash
cargo run -- pull ngc:nvidia/nemo/megatron-gpt/1.0/model.bin
```

List what is already cached:

```bash
cargo run -- list
```

## Storage backends

The `--storage` flag on `serve` picks between the three implementations in the storage crate:

- `memory` (`memory.rs`), the default. Fast and ephemeral, for local development and tests.
- `postgres` (`postgres.rs`), via `sqlx`, with the initial schema in `crates/reef-storage/migrations/001_initial_schema.sql`. Use it when you want vector similarity search.
- `turso` (`turso.rs`), the open source fork of SQLite that Turso is built on, via the `libsql` crate. Fits laptop and single-node deployments.

## Configuration

| Variable | Description |
|---|---|
| `DATABASE_URL` | Postgres connection string |
| `TURSO_URL` | libSQL / Turso database URL |
| `TURSO_AUTH_TOKEN` | Turso authentication token |
| `HF_TOKEN` | HuggingFace Hub token, needed for gated models |
| `NGC_API_KEY` | NVIDIA NGC API key |
| `RUST_LOG` | Log level, for example `reef=debug,tower_http=info` |

Logging goes through `tracing` and `tracing-subscriber`, which is configured for environment filtering and JSON output.

## Repository layout

```
reef/
├── Cargo.toml              # workspace manifest
├── src/main.rs             # top-level binary entry point
├── crates/
│   ├── reef/               # CLI, server, worker
│   ├── reef-api/           # HTTP routes and middleware
│   ├── reef-engine/        # orchestration, registry, backends
│   ├── reef-storage/       # storage trait, backends, migrations
│   ├── reef-rag/           # document parsing and processing
│   └── reef-proto/         # protobuf definitions and build script
└── LICENSE
```

## Roadmap

Done:

- [x] OpenAI-compatible REST API
- [x] Event-sourced run orchestration
- [x] gRPC backend integration
- [x] Postgres and pgvector storage
- [x] Turso / libSQL storage
- [x] Model pulling from HuggingFace Hub and NGC
- [x] API key management
- [x] SSE streaming
- [x] Multipart file upload

Planned:

- [ ] mTLS for gRPC channels
- [ ] Distributed worker queue
- [ ] Native llama.cpp inference
- [ ] OpenTelemetry tracing
- [ ] GPU scheduling

Native inference through llama.cpp is not wired up. The `llama-cpp-2` dependency is present but commented out in the workspace manifest, and `crates/reef-engine/src/backends/embedded_llama.rs` is the starting point if you want to finish it. GGUF is the model file format that llama.cpp uses.

## License

Apache-2.0. See `LICENSE`.
