# Upgrading Setup Manager HUD

The upgrade guide has moved to [docs/upgrading.md](docs/upgrading.md).

> [!WARNING]
> **Upgrading to `@motionbug/setupmanagerhud-core` 2.0.0 is a breaking change.**
> The dashboard now requires Cloudflare Access. If `CF_ACCESS_AUD` and
> `CF_ACCESS_TEAM_DOMAIN` are not configured, the dashboard and `/api/*` return
> `503 Dashboard access is not configured` after you upgrade. `/webhook` keeps
> working with `WEBHOOK_TOKEN`. See
> [Upgrading to 2.0.0](docs/upgrading.md#upgrading-to-200-cloudflare-access-is-now-required).
