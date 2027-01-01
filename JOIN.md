# Join mrouter

Lightweight multi-port LoRA-switching HTTP/1.1 LLM router (`micro_router`) and non-blocking epoll TCP port forwarder (`micro_proxy`) written in Blood.

- Live site: https://tedin7.github.io/mrouter/
- Source: https://github.com/tedin7/mrouter
- Issues: https://github.com/tedin7/mrouter/issues

## Pick a task in 60 seconds

1. Clone and verify locally:
   ```sh
   git clone https://github.com/tedin7/mrouter.git && cd mrouter && blood build --release
   ```
2. Check open `good first issue` tickets at https://github.com/tedin7/mrouter/issues.
3. Send your coding agent with this prompt:
   > Clone https://github.com/tedin7/mrouter, install the skill (`npx skills add tedin7/mrouter`), read `AGENTS.md` and `CONTRIBUTING.md`, pick an open `good first issue`, implement the smallest clean fix, run `blood test && blood build --release`, and open a PR summary.

## Ground rules

- Small, focused PRs with verifiable behavior tests.
- Keep existing safety guarantees intact (no new capabilities/FFI unless discussed first).
- Be clear about AI assistance and test results in your PR description.
