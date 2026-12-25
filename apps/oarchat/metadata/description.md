**OarChat** is an open-source Slack alternative written in Rust (AGPL-3.0-only) with unlimited members, unlimited searchable history, 6-platform lossless imports, and native clients across macOS, Windows, Linux, iOS, Android, and Web.

## Highlights

- **2-Container Rust + PostgreSQL 16 Stack**: Multi-arch `linux/amd64` + `linux/arm64` image (`ghcr.io/oarchat/oarchat`) with standard PostgreSQL 16 storage and zero proprietary lock-in.
- **Unlimited Self-Hosted Core**: No 10k-message cap, no 250-user cap, full channels, threads, reactions, files, and SAML/OIDC SSO.
- **6-Platform Lossless Imports**: Migrate archives from Slack, Mattermost, Zulip, Rocket.Chat, Discord, and OarChat.
- **Zero-Peek Ops Console**: Isolated admin console cannot read private DMs or unsent drafts.
- **Mobile Push Included**: 1,500 free monthly official ID-Only mobile push relay alerts plus free Web Push and Android UnifiedPush.

## First-Boot Owner Bootstrap

After starting OarChat, create your initial Ops Console owner inside the `oarchat` container:

```bash
docker exec -it oarchat oarchat-server --create-admin \
  --email ops@example.com \
  --password "<strong-password>" \
  --name "Workspace Owner" \
  --role owner
```

Documentation: https://oarchat.com/docs/
