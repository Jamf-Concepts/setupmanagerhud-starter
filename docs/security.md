# Security

> [!WARNING]
> **Webhook tokens are required for every usable deployment.**
> Without a token, anyone who discovers your Worker URL can POST fake enrollment events to your dashboard.

## Webhook Token Setup (Required)

You must configure **both sides** for webhook authentication to work:
1. **Worker Side:** Set `WEBHOOK_TOKEN` as a Cloudflare Worker secret
2. **Setup Manager Side:** Add `token` key to your webhook plist

If these values don't match, webhooks return **401 Unauthorized**.

### 1. Worker Side (Cloudflare)

First, generate a secure random token:

```bash
openssl rand -hex 24
```

Save this value — you'll need it for both the Worker and Setup Manager configuration.

#### Option A: Cloudflare Dashboard (recommended for Deploy Button users)

If the **Deploy to Cloudflare** setup screen asks for `WEBHOOK_TOKEN`, paste your generated token there during setup. Do not leave it blank. Save the value before continuing because Cloudflare secrets are hidden after they are saved.

If you skipped it during Deploy Button setup, add it manually:

1. Go to [Workers & Pages](https://dash.cloudflare.com/?to=/:account/workers-and-pages) in the Cloudflare dashboard
2. Click on your Worker (e.g., `setupmanagerhud`)
3. Go to **Settings** → **Variables and Secrets**
4. Click **Add** under the Secrets section
5. Name: `WEBHOOK_TOKEN`
6. Type: **Secret** (not Text — secrets are encrypted and hidden after save)
7. Value: paste your generated token
8. Click **Save and Deploy**

#### Option B: Wrangler CLI

If you cloned the repo locally:

```bash
npx wrangler secret put WEBHOOK_TOKEN
# Paste your token when prompted
```

The secret is stored securely by Cloudflare and never exposed in logs or code.

### 2. Setup Manager Side (plist)

Add the `token` key to **each** webhook in your Setup Manager configuration plist:

```xml
<key>webhooks</key>
<dict>
  <key>started</key>
  <dict>
    <key>url</key>
    <string>https://YOUR-WORKER.YOUR-SUBDOMAIN.workers.dev/webhook</string>
    <key>token</key>
    <string>paste-your-secret-here</string>
  </dict>
  <key>finished</key>
  <dict>
    <key>url</key>
    <string>https://YOUR-WORKER.YOUR-SUBDOMAIN.workers.dev/webhook</string>
    <key>token</key>
    <string>paste-your-secret-here</string>
  </dict>
</dict>
```

> [!IMPORTANT]
> The token value must be **identical** to what you set in `WEBHOOK_TOKEN`. Setup Manager sends this as a raw `Authorization: <token>` request header. The Worker also accepts `Authorization: Bearer <token>` for curl and other tools.
> A blank `WEBHOOK_TOKEN` is not valid. If you do not know the saved value, generate a new token, update the Worker secret, and update Setup Manager with the same new value.

### Verifying Token Setup

Test your configuration with curl:

```bash
curl -X POST https://YOUR-WORKER.YOUR-SUBDOMAIN.workers.dev/webhook \
  -H "Authorization: Bearer your-token-here" \
  -H "Content-Type: application/json" \
  -d '{"name":"Started","event":"com.jamf.setupmanager.started","timestamp":"2025-01-01T00:00:00Z","started":"2025-01-01T00:00:00Z","modelName":"Test Mac","modelIdentifier":"Mac15,3","macOSBuild":"24A335","macOSVersion":"15.0","serialNumber":"TEST001","setupManagerVersion":"2.0.0"}'
```

- **200 OK** = Token matches, webhook accepted
- **401 Unauthorized** = Token mismatch or missing

Setup Manager sends the token as a raw `Authorization: <token>` header. The
curl examples use `Authorization: Bearer <token>` because the Worker accepts
both forms for easier manual testing.

> **Note:** Setup Manager also supports Basic Auth (`username` + `password` keys instead of `token`), but this Worker validates the `token` key through the `Authorization` header. Use the `token` key for compatibility.

---

## Cloudflare Access (Required for the Dashboard)

Cloudflare Access is **required** to view the dashboard. Starting with
`@motionbug/setupmanagerhud-core` 2.0.0, the Worker refuses every dashboard,
`/api/*`, and `/ws` request with `503 Dashboard access is not configured` until
both `CF_ACCESS_AUD` and `CF_ACCESS_TEAM_DOMAIN` are set. Once they are set,
each request must carry a valid Cloudflare Access JWT or the Worker returns
`403`. Both responses keep the normal security headers, including CSP and HSTS.

This is fail-closed by design: a fresh deployment never exposes enrollment data
(serial numbers, computer names, user details) to anyone who guesses the Worker
URL.

```
User   -> Cloudflare Access (login) -> Worker verifies Access JWT -> Dashboard
Device -> POST /webhook (Access Bypass policy) -> Worker checks WEBHOOK_TOKEN -> D1
```

`/webhook` is never checked for an Access JWT by the Worker. It must have an
Access **Bypass** policy so Setup Manager devices can post events, and it is
protected separately by `WEBHOOK_TOKEN`. Cloudflare Access does not replace
`WEBHOOK_TOKEN`.

> [!IMPORTANT]
> **Choose your login method first.** One-time PIN is the fastest setup: Cloudflare emails a code to users allowed by your Access policy. You can also connect an existing identity provider such as GitHub, Google Workspace, Microsoft Entra ID, Okta, JumpCloud, SAML, or OIDC. The steps below use One-time PIN because it requires the least setup, but Setup Manager HUD works with any Cloudflare Access identity provider.

### 1. Create the Access application

1. **Enable Zero Trust:** Go to [dash.cloudflare.com](https://dash.cloudflare.com), choose a team name, select Free plan
2. **Choose a login method:** Go to **Zero Trust -> Integrations -> Identity providers**
   - For the quickest setup, choose **Add new identity provider -> One-time PIN**.
   - For existing organization login, add your provider, such as GitHub, Google, Microsoft, Okta, SAML, or OIDC.
   - If your provider already appears under **Your identity providers**, you can use the existing provider.
3. **Create application:** Go to **Zero Trust -> Access -> Applications -> Add an application -> Self-hosted**
   - Name: `Setup Manager HUD`
   - Domain: `YOUR-WORKER.YOUR-SUBDOMAIN.workers.dev`
4. **Create Allow policy:** Include your email address or domain
5. **Create Bypass policy for webhook:**
   - Policy name: `Bypass webhook`
   - Action: `Bypass`
   - Include: `Everyone`
   - Path: `/webhook`
   - **Position this ABOVE the Allow policy**

> [!TIP]
> Your Worker hostname is `WORKER-NAME.YOUR-SUBDOMAIN.workers.dev`. You can find
> your `workers.dev` subdomain under **Workers & Pages -> Overview** before you
> deploy, so you can create the Access application first and paste the values
> into the Deploy Button. Alternatively, open the deployed Worker and use
> **Settings -> Domains & Routes -> workers.dev -> Enable Cloudflare Access**,
> which creates the Access application for you and shows its AUD tag. Add the
> `/webhook` Bypass policy to that application as well.

### 2. Find the Access values

1. Open [Cloudflare Zero Trust](https://dash.cloudflare.com)
2. Go to **Access -> Applications**, open your Setup Manager HUD application, and copy the **Application Audience (AUD) Tag**. This is `CF_ACCESS_AUD`.
3. Go to **Settings -> Team name and domain** (or look at your Zero Trust login URL) and copy the team domain, for example `your-team.cloudflareaccess.com`. This is `CF_ACCESS_TEAM_DOMAIN`. Do not include `https://`.

### 3. Give the values to the Worker

Use **one** of these methods per value. A name cannot be both a secret and a
`[vars]` entry; Wrangler rejects the deploy if it is.

**Deploy Button (new deployments).** The setup page asks for `CF_ACCESS_AUD`
and `CF_ACCESS_TEAM_DOMAIN` next to `WEBHOOK_TOKEN` (they are listed in
`.dev.vars.example`). They are stored as Worker secrets, so later Git pushes and
redeploys keep them.

**Cloudflare dashboard (existing deployments, no code change).** Open the
Worker -> **Settings -> Variables and Secrets -> Add**, choose type **Secret**,
and add `CF_ACCESS_AUD` and `CF_ACCESS_TEAM_DOMAIN`. Secrets are not removed by
later `wrangler deploy` runs. (Plain-text variables added in the dashboard
*are* removed by the next `wrangler deploy`, so use the Secret type.)

**Wrangler CLI:**

```bash
npx wrangler secret put CF_ACCESS_AUD
npx wrangler secret put CF_ACCESS_TEAM_DOMAIN
```

**`wrangler.toml` `[vars]` (keeps the values in Git).** The values are not
sensitive, so you can commit them instead:

```toml
[vars]
CF_ACCESS_AUD = "paste-your-audience-tag-here"
CF_ACCESS_TEAM_DOMAIN = "your-team.cloudflareaccess.com"
```

If you used the Deploy Button, `wrangler.toml` lives in the GitHub repository
Cloudflare created for you. Edit it there (or in a local clone), commit, and
push; Cloudflare rebuilds and redeploys from that repository. If you deploy with
the included GitHub Actions workflow instead, run **Actions -> Deploy to
Cloudflare Workers -> Run workflow** after pushing.

### 4. Verify

```bash
curl -i https://YOUR-WORKER.YOUR-SUBDOMAIN.workers.dev/api/health
```

- `302` redirect to `your-team.cloudflareaccess.com`: Access is protecting the dashboard. Open the URL in a browser and log in.
- `503 Dashboard access is not configured`: the Worker does not have both `CF_ACCESS_*` values yet.
- `403 Unauthorized: ...`: the request reached the Worker without a valid Access token, or the AUD/team domain do not match the Access application. See [Troubleshooting](troubleshooting.md#cloudflare-access-issues).

Also confirm the webhook still bypasses Access: the test `curl` in
[Getting Started](getting-started.md#7-send-a-test-event) should return `200`
(or `401` with a wrong token), never a `302` redirect.

### Route Summary

| Route | Authentication | Who |
|-------|---------------|-----|
| `/` (dashboard and static assets) | Cloudflare Access + Worker JWT check | Authorized users only |
| `/ws` (WebSocket) | Cloudflare Access + Worker JWT check | Authorized users only |
| `/api/*` (including `/api/health`) | Cloudflare Access + Worker JWT check | Authorized users only |
| `/webhook` | Access Bypass policy, protected by `WEBHOOK_TOKEN` | Setup Manager devices only |

The starter sets `run_worker_first = true` in `wrangler.toml` so the dashboard
HTML, JavaScript, and CSS also pass through the Worker's Access check instead of
being served directly from static assets.

### Opting out (discouraged, local development only)

The core package honours `ALLOW_UNAUTHENTICATED_DASHBOARD="true"` to skip the
Access check when the `CF_ACCESS_*` values are missing. **This makes the
dashboard and API public.** Do not set it on a deployed Worker, in
`wrangler.toml`, or in the Deploy Button. It exists for local development:

```bash
npx wrangler dev --var ALLOW_UNAUTHENTICATED_DASHBOARD:true
```

(`wrangler dev` only loads the secrets declared in `[secrets] required` from
`.dev.vars`, so pass the opt-out with `--var` rather than putting it in
`.dev.vars`.)

---

## Rate Limiting (Optional)

Add a Cloudflare WAF rate limiting rule to prevent webhook flooding:

1. Cloudflare dashboard -> Security -> WAF -> Rate limiting rules
2. Create rule:
   - Match: URI Path equals `/webhook`
   - Rate: 30 requests per minute per IP (adjust for fleet size)
   - Action: Block for 1 minute

| Fleet Size | Concurrent Enrollments | Suggested Rate |
|------------|----------------------|----------------|
| Small (1-10 devices) | 1-10 | 30 req/min |
| Medium (10-50 devices) | 10-50 | 120 req/min |
| Large (50+ from one IP) | 50+ | 300 req/min |

> **Calculation:** Each device sends 2 webhooks per enrollment (started + finished). A rate of 30 req/min supports ~15 concurrent enrollments from a single IP. If devices share a NAT gateway, use a higher limit based on expected concurrent enrollment count.
