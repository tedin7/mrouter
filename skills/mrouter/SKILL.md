---
name: mrouter
description: Build, configure, and extend mrouter's micro_router (lazy /lora-adapters HTTP/1.1 router) and micro_proxy (epoll TCP forwarder) in Blood.
---

# mrouter

Lightweight multi-port LoRA-switching HTTP/1.1 LLM router (`micro_router`) and non-blocking epoll TCP port forwarder (`micro_proxy`) written in Blood.

Install:
```sh
git clone https://github.com/tedin7/mrouter.git && cd mrouter && blood build --release
```

Verify:
```sh
blood test && blood build --release
```

## When to use
- Routing multiple logical local ports onto a shared `llama-server` backend with lazy `POST /lora-adapters` switching (`micro_router`).
- Running lightweight multi-port non-blocking epoll TCP forwarding (`micro_proxy`).
- Probing `/router-status` or `/router-meta` health endpoints.

## Key rules
- Read CLI args and `MROUTER_*` env vars on `main()` before spawning workers.
- Keep `micro_router` and `micro_proxy` workspace builds green with `blood test && blood build --release`.

