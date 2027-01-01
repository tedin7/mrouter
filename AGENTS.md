# AGENTS.md — mrouter

## Purpose
Lightweight multi-port LoRA-switching HTTP/1.1 LLM router (`micro_router`) and non-blocking epoll TCP port forwarder (`micro_proxy`) written in Blood.

## Commands
- Install / setup: `git clone https://github.com/tedin7/mrouter.git && cd mrouter && blood build --release`
- Verify: `blood test && blood build --release`

## Rules for Coding Agents
- Read `README.md`, `CONTRIBUTING.md`, and `skills/mrouter/SKILL.md` before editing.
- Make minimal, surgical changes; do not refactor unrelated code.
- Preserve safety constraints (bounds checks, privacy headers, `caps: []` where declared).
- Run `blood test && blood build --release` after edits and report exact pass/fail results.
- Never commit secrets, credentials, or local machine paths.
