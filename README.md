<p align="center">
  <a href="https://tedin7.github.io/mrouter/">
    <img src="site/headline.png" alt="mrouter" width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/mrouter/"><strong>Website</strong></a> ·
  <a href="#install">Install</a> ·
  <a href="skills/mrouter/SKILL.md">Agent Skill</a> ·
  <a href="JOIN.md">Join</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

# mrouter

Lightweight multi-port LoRA-switching HTTP/1.1 LLM router (`micro_router`) and non-blocking epoll TCP port forwarder (`micro_proxy`), written in [Blood](https://github.com/anomalyco/blood).

<p align="center">
  <a href="https://tedin7.github.io/mrouter/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="mrouter live demo preview">
    </picture>
  </a>
</p>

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

---

## Agent Skill

Give your coding agent exact knowledge of `mrouter`:

```sh
npx skills add tedin7/mrouter
```

## Help build it

Pick an open issue at [https://github.com/tedin7/mrouter/issues](https://github.com/tedin7/mrouter/issues) or read [JOIN.md](JOIN.md), then send your agent:

> Clone `https://github.com/tedin7/mrouter`, install the skill (`npx skills add tedin7/mrouter`), read `AGENTS.md`, pick an open `good first issue`, implement the smallest tested fix (`blood test && blood build --release`), and open a PR summary.
