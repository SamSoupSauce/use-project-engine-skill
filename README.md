# `use-project-engine` Skill

Universal AI agent skill for connecting to, dynamically introspecting, and controlling a running [Project Engine](https://github.com/SamSoupSauce/project-engine) instance over HTTP JSON-RPC (`POST /rpc`) and WebSocket (`GET /ws`), locally or via Cloudflare Tunnel.

## Contents

- [`SKILL.md`](SKILL.md): Discovery protocol, mandatory `engine.query_docs` bootstrap capability audit, wire schemas, and action playbooks.
- [`examples/`](examples/): Shell scripts for `engine.ping`, `engine.query_docs`, `engine.query_prefabs`, `engine.query_components`, `engine.spawn_prefab`, `engine.console_exec`, `engine.capture_frame`, and WebSocket (`websocat`) duplex streaming.

## Installation

Clone directly into your agent's skills directory:

```bash
git clone git@github.com:SamSoupSauce/use-project-engine-skill.git ~/.gemini/config/skills/use-project-engine
```
