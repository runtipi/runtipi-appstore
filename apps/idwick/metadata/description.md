**idwick** is a lightweight, self-hosted **OpenID Connect (OIDC)** Identity Provider and user account portal written in **Rust**. It runs in ~18 MB RAM with zero telemetry and includes a single-file SQLite WAL storage mode.

## Features

- **Standards-compliant OIDC 1.0**: mandatory PKCE (`S256`), `EdDSA` / `ES256` / `RS256` JWKS with zero-downtime key rotation, refresh-token reuse detection, Back-Channel Logout, Device Flow, Client Credentials (M2M), and Step-Up authentication (`acr_values` / `max_age`).
- **Flexible authentication**: Passkeys (WebAuthn), TOTP and Email 2FA, Backup Codes, Magic Links, Email OTP, optional Argon2id passwords with HIBP breach checks, plus Google, GitHub, Discord, Apple, custom OIDC, and Telegram login.
- **Homelab-ready**: Caddy / Nginx / Traefik ForwardAuth, one-click OIDC setup presets (Grafana, Forgejo, Nextcloud, OpenCloud, Immich, Outline, Portainer), offline MaxMind `.mmdb` GeoIP, instant SSE session kickout, and GDPR self-service export/deletion.
- **API-first with optional UI**: full OpenAPI 3.1 API with official TypeScript, Python (FastAPI), and Rust (Axum) SDKs, plus an embedded React SPA.

## Links

- Website: https://idwick.nvclab.com
- Source & Docs: https://github.com/NvcLab/idwick
- Live Demo: https://id.nvclab.com
