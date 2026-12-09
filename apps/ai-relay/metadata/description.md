# AI Relay

Lightweight, MIT-licensed personal multi-relay AI API gateway built for **Claude Code**, **Codex**, **Antigravity**, Cursor, and Cherry Studio.

## Features

- **Tri-Protocol Engine**: Native `/v1/chat/completions`, `/v1/responses`, `/v1/messages`, and `/v1beta` Gemini pass-through and cross-protocol translation.
- **Multi-Relay Hub**: Aggregate official APIs and third-party NewAPI / OneAPI relays with Tier 1→2→3 routing, `429` exponential cooldown, `402/401` key quarantine, unified balance probing, and Webhook alerts.
- **Visual Admin Console**: Access `/admin` to manage provider keys, routing rules, health probes, and request logs. Persists directly to `/app/data` with zero external database required.
- **Live Demo (No Login)**: https://airelay.moyuday.com/demo

