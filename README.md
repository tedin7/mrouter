# mrouter

Lightweight multi-port LoRA-switching HTTP/1.1 LLM router (`micro_router`) and non-blocking epoll TCP port forwarder (`micro_proxy`), written in [Blood](https://github.com/anomalyco/blood).

This is an independent project, written with AI assistance.

## Components

- **`micro_router`**: Exposes one dedicated local port per logical model/LoRA task while sharing a single `llama-server` backend process. Automatically serializes requests on the shared backend, performs lazy LoRA adapter switching via `/lora-adapters` only when the active adapter changes, supports chunked HTTP/1.1 responses, and exposes `/router-status` / `/router-meta` health telemetry.
- **`micro_proxy`**: Single-process non-blocking epoll TCP port forwarder with configurable bind/remote hosts, multiple port mappings, and connection timeouts.

## Configuration (`micro_router`)

| Environment variable | Description |
|---|---|
| `MROUTER_BIND_HOSTS` | Comma-separated bind IPv4 addresses (default `127.0.0.1`) |
| `MROUTER_PORT_OFFSET` | Integer offset added to all route ports |
| `MROUTER_BACKEND_4B` | Shared 4B backend `host:port` (default `127.0.0.1:18230`) |
| `MROUTER_BACKEND_2B` | Dedicated 2B backend `host:port` (default `127.0.0.1:18231`) |
| `MROUTER_WORKERS` | Worker concurrency |

## Build & Test

```sh
blood test
blood build --release
```

## License

MIT
