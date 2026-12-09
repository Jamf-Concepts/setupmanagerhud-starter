# Configuration

This page covers storage, secrets, Worker bindings, and health checks for Setup
Manager HUD. For a first-time Deploy Button setup, start with
[Getting Started](getting-started.md).

---

## D1 Database (Required)

Setup Manager HUD stores webhook events in [Cloudflare D1](https://developers.cloudflare.com/d1/). Without this, webhook and API responses return a configuration error and the dashboard shows a storage warning.

### Option A: Deploy Button

Most Deploy Button users should not manually create a D1 database. Cloudflare
reads `wrangler.toml` and can provision the D1 binding declared there:

```toml
[[d1_databases]]
binding = "DB"
database_name = "setupmanagerhud-events"
database_id = "setupmanagerhud-events"
```

The deploy script applies migrations with the binding name:

```bash
npx wrangler d1 migrations apply DB --remote
```

During Deploy Button setup, Cloudflare asks for `WEBHOOK_TOKEN`, `CF_ACCESS_AUD`, and `CF_ACCESS_TEAM_DOMAIN` (see [Cloudflare Access values](#cloudflare-access-values-required-for-the-dashboard)). For `WEBHOOK_TOKEN`, enter a long random value, save it somewhere secure, and use that exact same value in Setup Manager. Do not leave it blank. After deployment, verify the Worker has a D1 binding named `DB` and that `WEBHOOK_TOKEN` is set before sending real Setup Manager webhooks.

Only use the manual D1 steps below if your health check shows D1 as missing,
not configured, or in error.

### Option B: Cloudflare Dashboard

Use this when you need to create or rebind D1 in the Cloudflare dashboard. You
can create and bind the database in the browser, but migrations still require a
local clone with Wrangler.

**1. Create the database:**

1. Log in to the [Cloudflare dashboard](https://dash.cloudflare.com)
2. Go to **Workers & Pages -> D1 SQL Database** in the left sidebar
3. Click **Create database**
4. Name it `setupmanagerhud-events`
5. Click **Add**

**2. Bind it to your Worker:**

1. Go to **Workers & Pages** -> click your Worker
2. Go to **Settings -> Bindings**
3. Click **Add binding** -> **D1 Database**
4. Variable name: `DB` (must be exactly this)
5. Select your database from the dropdown
6. Click **Save** and **Deploy**

> [!NOTE]
> Dashboard bindings can be removed if you later redeploy from GitHub with a `wrangler.toml` D1 section that points somewhere else. For persistent GitHub/CLI deploys, use the CLI method and commit your database ID to your fork.

**3. Apply the migration:**

If you created the database in the dashboard, apply the migration from a local clone:

```bash
npx wrangler d1 migrations apply DB --remote
```

### Option C: CLI with Wrangler

Bindings persist across redeploys when configured in `wrangler.toml`.

```bash
# Create the database
npx wrangler d1 create setupmanagerhud-events
# Copy the database_id from the output
```

Edit `wrangler.toml` and replace the Deploy Button placeholder ID with the UUID from `wrangler d1 create`:

```toml
[[d1_databases]]
binding = "DB"
database_name = "setupmanagerhud-events"
database_id = "paste-your-d1-database-id-here"
```

Apply migrations:

```bash
npx wrangler d1 migrations apply DB --remote
```

Redeploy:

```bash
npm run deploy
```

---

## Environment Variables

### Secrets (via Wrangler CLI)

Secrets are encrypted and never exposed in logs or code.

| Secret | Purpose | Required |
|--------|---------|----------|
| `WEBHOOK_TOKEN` | Shared token for webhook authentication | Yes |

Set a secret:

```bash
npx wrangler secret put WEBHOOK_TOKEN
# Paste your token when prompted
```

Use a non-empty value you know and have saved. Cloudflare hides Worker secrets after they are saved, so if you lose the value, generate a new token and update both the Worker secret and Setup Manager.

List secrets:

```bash
npx wrangler secret list
```

Delete a secret:

```bash
npx wrangler secret delete WEBHOOK_TOKEN
```

See [Security](security.md) for complete webhook token setup instructions.

### Cloudflare Access values (required for the dashboard)

| Name | Purpose | Default |
|------|---------|---------|
| `CF_ACCESS_AUD` | Application Audience (AUD) Tag of your Cloudflare Access application | (not set: dashboard returns `503`) |
| `CF_ACCESS_TEAM_DOMAIN` | Zero Trust team domain, for example `your-team.cloudflareaccess.com` | (not set: dashboard returns `503`) |

> [!IMPORTANT]
> Since `@motionbug/setupmanagerhud-core` 2.0.0, the dashboard, `/api/*`
> (including `/api/health`), and `/ws` return
> `503 Dashboard access is not configured` until **both** values are set. With
> both set, every dashboard request must carry a valid Cloudflare Access JWT.
> `/webhook` is not affected; it needs an Access Bypass policy and is protected
> by `WEBHOOK_TOKEN`.

The Deploy Button prompts for both values (they are listed in
`.dev.vars.example`) and stores them as Worker secrets. For existing
deployments, add them as **Secret** type in the Worker's **Settings -> Variables
and Secrets**, run `npx wrangler secret put CF_ACCESS_AUD` /
`npx wrangler secret put CF_ACCESS_TEAM_DOMAIN`, or commit them as `[vars]`:

```toml
[vars]
CF_ACCESS_AUD = "your-audience-tag"
CF_ACCESS_TEAM_DOMAIN = "your-team.cloudflareaccess.com"
```

Use one method per name; Wrangler rejects a name that is both a secret and a
var. See [Security - Cloudflare Access](security.md#cloudflare-access-required-for-the-dashboard)
for where to find the values and how to create the Access application.

`ALLOW_UNAUTHENTICATED_DASHBOARD="true"` skips the Access check and makes the
dashboard public. It is a discouraged opt-out for local development only
(`npx wrangler dev --var ALLOW_UNAUTHENTICATED_DASHBOARD:true`). Never set it on a
deployed Worker.

### Variables (via wrangler.toml)

Optional, non-sensitive configuration stored in `wrangler.toml`.

| Variable | Purpose | Default |
|----------|---------|---------|
| `APP_TITLE` | Custom dashboard title | `Setup Manager HUD` |
| `LOGO_URL` | Custom logo URL | (not set) |

```toml
[vars]
APP_TITLE = "Setup Manager HUD"
```

### Local Development (.dev.vars)

For local development with `npm run dev`, create a `.dev.vars` file:

```
WEBHOOK_TOKEN=local-test-token
```

See `.dev.vars.example` for a template. This file is gitignored.

Without Cloudflare Access values, the local dashboard returns `503` just like a
deployed Worker. Because `wrangler.toml` declares `[secrets] required`,
`wrangler dev` only loads `WEBHOOK_TOKEN` from `.dev.vars`. To view the
dashboard locally, pass the discouraged opt-out on the command line:

```bash
npx wrangler dev --var ALLOW_UNAUTHENTICATED_DASHBOARD:true
```

`/webhook` still requires `WEBHOOK_TOKEN` in this mode. Never set
`ALLOW_UNAUTHENTICATED_DASHBOARD` on a deployed Worker.

---

## wrangler.toml Reference

The `wrangler.toml` file configures your Worker deployment. Key sections:

### Basic Settings

```toml
name = "setupmanagerhud"
main = "src/index.ts"
compatibility_date = "2024-12-01"
compatibility_flags = ["nodejs_compat"]
```

- `name`: Your Worker name (becomes the subdomain)
- `main`: Entry point file
- `compatibility_date`: Cloudflare runtime version
- `compatibility_flags`: Enable Node.js compatibility

### D1 Database Binding

```toml
[[d1_databases]]
binding = "DB"
database_name = "setupmanagerhud-events"
database_id = "setupmanagerhud-events"
```

Deploy Button installs can use the placeholder-style `database_id` above during Cloudflare provisioning. Manual CLI/GitHub deploys should replace `database_id` with the D1 UUID from `npx wrangler d1 create setupmanagerhud-events`.

`binding = "DB"` is the Worker variable name used by the code. Keep it exactly
`DB`. `database_name` is the Cloudflare D1 database name, and admins sometimes
change it during setup.

### Durable Object Binding

```toml
[[durable_objects.bindings]]
name = "DASHBOARD_ROOM"
class_name = "DashboardRoom"

[[migrations]]
tag = "v1"
new_sqlite_classes = ["DashboardRoom"]
```

The Durable Object handles WebSocket connections. This is pre-configured and shouldn't need changes.

### Static Assets

```toml
[assets]
directory = "./public"
binding = "ASSETS"
run_worker_first = true
```

`run_worker_first = true` routes static asset requests through the Worker so
the Cloudflare Access check and security headers apply to the dashboard HTML,
JavaScript, and CSS too. The Worker serves files through the `ASSETS` binding.

The starter copies the dashboard assets from `@motionbug/setupmanagerhud-core`
into `public/` during `npm run build` or `npm run sync`. The `public/` folder is
gitignored because it is regenerated from the package.

### Environment Variables

```toml
# Required for the dashboard unless set as Worker secrets instead.
[vars]
CF_ACCESS_AUD = "your-audience-tag"
CF_ACCESS_TEAM_DOMAIN = "your-team.cloudflareaccess.com"
```

---

## Health Check

Verify your configuration via the health endpoint. `/api/health` is behind
Cloudflare Access, so open it in a browser after logging in (a plain `curl`
gets a `302` to the Access login page, or `503 Dashboard access is not
configured` if the `CF_ACCESS_*` values are missing):

```text
https://YOUR-WORKER.YOUR-SUBDOMAIN.workers.dev/api/health
```

Response:

```json
{
  "status": "healthy",
  "timestamp": 1735689600000,
  "d1": "connected",
  "durable_objects": "connected",
  "connections": 0
}
```

The endpoint returns **HTTP 200** when healthy and **HTTP 503** with a JSON body
when degraded. A plain-text `503 Dashboard access is not configured` is the
Access check, not a storage problem.

| Field | Healthy Value | Problem Value |
|-------|--------------|---------------|
| `status` | `healthy` | `degraded` |
| `d1` | `connected` | `not configured` or `error` |
| `durable_objects` | `connected` | `not configured` or `error` |

If any field shows a problem value, see [Troubleshooting](troubleshooting.md).

---

## Advanced: API Event Filters

`GET /api/events` returns an array of stored events. The endpoint supports server-side filtering for larger deployments.

| Parameter | Values |
|-----------|--------|
| `limit` | `1` to `1000` |
| `offset` | `0` or higher |
| `eventType` | `started`, `finished`, `failed` |
| `failedOnly` | `true` |
| `macOSVersion` | partial version text |
| `model` | partial model name |
| `serial` | partial serial number |
| `search` | searches serial, model, computer name, macOS version, and user ID |
| `timeRange` | `hour`, `day`, `week` |

Example:

```bash
curl "https://YOUR-WORKER.YOUR-SUBDOMAIN.workers.dev/api/events?eventType=failed&timeRange=week&limit=50"
```

### Dashboard Record Visibility

The dashboard uses record visibility endpoints for the Active and Disabled
views:

| Endpoint | Purpose |
|----------|---------|
| `GET /api/records` | Return active records |
| `GET /api/records?state=hidden` | Return disabled records |
| `POST /api/records/visibility` | Hide or show a record |

Visibility changes use a JSON body:

```json
{"eventId":"paste-event-id-here","hidden":true}
```

Set `hidden` to `true` to move a row out of Active, or `false` to enable it
again. Disabled records stay stored in D1; they are hidden from the Active
record list, not deleted.

Do not build new dashboard behavior around old URL shapes such as
`/api/events/:id/archive` or `/api/events/:id/disabled`. Those routes caused
content blockers to treat dashboard actions like tracking/event-collection
requests and should not be reintroduced.
