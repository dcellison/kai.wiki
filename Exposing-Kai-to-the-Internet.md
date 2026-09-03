# Exposing Kai to the Internet

Kai's webhook server binds to loopback (`127.0.0.1:8080`) unconditionally; there is no setting that binds it wider, so tunnels and reverse proxies always target that address. You need to expose it to the internet if you want either of these:

- **Telegram webhook mode** - lower latency than polling, set via `TELEGRAM_WEBHOOK_URL` in `.env`
- **GitHub/generic webhooks** - receive push notifications, PR events, etc.

If you're happy with polling mode (the default) and don't need GitHub notifications, you can skip this page entirely.

This page walks through the recommended approach using Cloudflare Tunnel.

## Security model

Before exposing anything, it's important to understand what gets exposed and what stays private.

Kai's HTTP server has two categories of endpoints:

**Public-facing** (safe to expose):
- `POST /webhook/telegram` - receives Telegram updates; registered only when the Telegram adapter is enabled and only in webhook mode
- `POST /webhook/github` - receives GitHub events, validates HMAC-SHA256 signatures; registered only when `GITHUB_WEBHOOK_SECRET` is set
- `POST /webhook` - receives generic webhooks, validates a shared secret; registered only when `GENERIC_WEBHOOK_SECRET` is set
- `GET /health` - returns `{"status": "ok"}`

An unregistered route returns 404, not 401; if GitHub's ping gets a 404, the secret is missing from the env, not wrong.

**Internal-only** (never exposed by the tunnel rules below):
- The scheduling API (`/api/schedule`, `/api/jobs...`)
- `POST /api/services/{name}`, `POST /api/send-message`, `POST /api/send-file`
- `POST /api/agent-delegations` and the `/api/memory/*` routes

The internal APIs are used by the inner agent processes on the same machine, each authenticating with its own process-lifetime, scope-limited credential. They should never be reachable from the internet.

### Defense in depth

Even the public-facing endpoints validate authentication:
- Telegram webhooks require a valid `X-Telegram-Bot-Api-Secret-Token` header matching your `TELEGRAM_WEBHOOK_SECRET`
- GitHub webhooks require a valid HMAC-SHA256 signature matching your `GITHUB_WEBHOOK_SECRET`
- Generic webhooks require the `X-Webhook-Secret` header to match `GENERIC_WEBHOOK_SECRET`

The three ingress secrets are independent and must stay different: Kai exits at startup if any two match, so one leaked secret can never unlock another surface. Even if an attacker reaches an endpoint, they can't inject fake events without the matching secret, and the tunnel config adds a second layer by keeping internal endpoints unreachable.

## Option 1: Cloudflare Tunnel (recommended)

Cloudflare Tunnel creates an outbound-only connection from your machine to Cloudflare's edge network. No ports are opened on your machine, no firewall rules needed, and TLS is handled by Cloudflare.

### Prerequisites

- A domain on Cloudflare DNS (free plan is fine)
- `cloudflared` installed (`brew install cloudflared` on macOS, or see [Cloudflare's install docs](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) for Linux)

### Step-by-step setup

**1. Authenticate with Cloudflare**

```bash
cloudflared tunnel login
```

This opens a browser where you select your domain. After approval, credentials are saved to `~/.cloudflared/cert.pem`.

**2. Create the tunnel**

```bash
cloudflared tunnel create kai
```

Note the tunnel ID from the output - you'll need it for the config file. Credentials are saved to `~/.cloudflared/<tunnel-id>.json`.

**3. Route DNS**

```bash
cloudflared tunnel route dns kai kai.yourdomain.com
```

This creates a CNAME record on Cloudflare pointing your subdomain to the tunnel.

**4. Create the config file**

Create `~/.cloudflared/config.yml`:

```yaml
tunnel: <your-tunnel-id>
credentials-file: /path/to/.cloudflared/<your-tunnel-id>.json

ingress:
  - hostname: kai.yourdomain.com
    path: /webhook/*
    service: http://localhost:8080
  - hostname: kai.yourdomain.com
    path: /health
    service: http://localhost:8080
  - service: http_status:404
```

The ingress rules are evaluated top-to-bottom. Only `/webhook/*` and `/health` are routed to your server. This covers GitHub webhooks (`/webhook/github`), generic webhooks (`/webhook`), and Telegram webhooks (`/webhook/telegram`). Everything else - including `/api/*` - hits the catch-all rule and returns a 404 from Cloudflare's edge, never reaching your machine.

**5. Test the tunnel**

Run in the foreground first to verify:

```bash
cloudflared tunnel run kai
```

From another terminal (or your phone):

```bash
curl https://kai.yourdomain.com/health
# Should return: {"status": "ok"}
```

**6. Install as a system service**

On macOS:

```bash
sudo cloudflared service install
```

This creates a launchd plist at `/Library/LaunchDaemons/com.cloudflare.cloudflared.plist`.

**Important:** The generated plist may not include the correct arguments. Check it:

```bash
cat /Library/LaunchDaemons/com.cloudflare.cloudflared.plist
```

The `ProgramArguments` array should look like this:

```xml
<key>ProgramArguments</key>
<array>
    <string>/opt/homebrew/bin/cloudflared</string>
    <string>tunnel</string>
    <string>--config</string>
    <string>/Users/youruser/.cloudflared/config.yml</string>
    <string>run</string>
</array>
```

If the plist only contains the path to the `cloudflared` binary with no arguments, edit it to add the `tunnel --config <path> run` arguments, then reload:

```bash
sudo launchctl unload /Library/LaunchDaemons/com.cloudflare.cloudflared.plist
sudo launchctl load /Library/LaunchDaemons/com.cloudflare.cloudflared.plist
```

On Linux:

```bash
sudo cloudflared service install
sudo systemctl enable cloudflared
sudo systemctl start cloudflared
```

This creates a systemd unit at `/etc/systemd/system/cloudflared.service`. The config file should be at `/etc/cloudflared/config.yml` - copy yours there if it isn't already:

```bash
sudo mkdir -p /etc/cloudflared
sudo cp ~/.cloudflared/config.yml /etc/cloudflared/config.yml
sudo cp ~/.cloudflared/<tunnel-id>.json /etc/cloudflared/<tunnel-id>.json
```

Update the `credentials-file` path in `/etc/cloudflared/config.yml` to match the new location, then restart:

```bash
sudo systemctl restart cloudflared
```

### Multi-user macOS note

If `cloudflared` is installed via Homebrew under one user account but the tunnel credentials are under a different user (e.g., a dedicated `kai` user), the system daemon runs as root and can read both. Just make sure the config file paths point to the correct user's home directory.

## Option 2: ngrok (quick testing)

For quick testing without a domain:

```bash
ngrok http 8080
```

This gives you a public URL like `https://abc123.ngrok-free.app`. Use that as your webhook URL. The URL changes every time you restart ngrok (unless on a paid plan), so this is best for testing, not permanent use.

ngrok exposes **all** paths by default - there's no equivalent to Cloudflare's ingress filtering. Pointed at `127.0.0.1:8080`, it makes your internal APIs reachable too; they still demand scoped per-agent credentials, but exposing them buys you nothing and widens the attack surface. Use ngrok for short-lived webhook testing only.

## Option 3: Reverse proxy

If you have a server with a public IP, you can use nginx or Caddy as a reverse proxy. Configure it to only forward `/webhook/*` and `/health` to your Kai machine, similar to the Cloudflare Tunnel ingress rules.

This approach requires managing TLS certificates (Caddy handles this automatically via Let's Encrypt), firewall rules, and keeping the proxy server updated.

## The Workshop client is a separate decision

When `WORKSHOP_LAN_HOST` is set, Kai opens a second listener on that private LAN address (same port) carrying only the Workshop client routes; webhook ingress and the internal APIs stay on loopback no matter what. That listener exists for trusted-LAN browser access, and its sessions ride plain HTTP bearer tokens.

Do not tunnel the Workshop client to the internet. The ingress rules above deliberately route only `/webhook/*` and `/health`; leave `/workshop/` and `/v1/*` out of any public ingress. If you want remote browser access, front the LAN listener with a TLS-terminating proxy on a network you control instead. Details in the [Workshop Operator Guide](Workshop-Operator-Guide#network-exposure).

## Configuring GitHub webhooks

Once your server is reachable:

1. Go to your repo on GitHub: **Settings > Webhooks > Add webhook**
2. **Payload URL:** `https://kai.yourdomain.com/webhook/github`
3. **Content type:** `application/json`
4. **Secret:** your `GITHUB_WEBHOOK_SECRET` value (generated by the wizard)
5. **Events:** select the events you want:
   - Pushes
   - Pull requests
   - Issues
   - Issue comments

Or use the `gh` CLI:

```bash
gh api repos/OWNER/REPO/hooks --method POST \
  --field name=web \
  --field active=true \
  --field config[url]='https://kai.yourdomain.com/webhook/github' \
  --field config[content_type]=json \
  --field config[secret]='YOUR_GITHUB_WEBHOOK_SECRET' \
  --field 'events[]=push' \
  --field 'events[]=pull_request' \
  --field 'events[]=issues' \
  --field 'events[]=issue_comment'
```

After creating the webhook, GitHub sends a `ping` event to verify connectivity. Check your Kai logs - you should see it acknowledged.

**Tip:** GitHub activity lands on a notification channel chosen per person. See [GitHub Notification Routing](GitHub-Notification-Routing) for destinations, levels, and quiet hours.

## Configuring Telegram webhook mode

Once your tunnel is running, you can switch Kai from polling to webhook mode for lower-latency message delivery.

Add these to your `.env`:

```bash
TELEGRAM_WEBHOOK_URL=https://kai.yourdomain.com/webhook/telegram
TELEGRAM_WEBHOOK_SECRET=your-telegram-webhook-secret
```

Generate a strong secret:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

The secret must be 1-256 characters using only `A-Z`, `a-z`, `0-9`, `_`, and `-` (a Telegram API constraint). Left unset, Kai generates a fresh secret per process, which works fine since Kai registers the webhook itself on startup. Whatever you set must differ from the GitHub and generic webhook secrets; matching values are a startup error.

Restart Kai. On startup, it registers the webhook URL with the Telegram API. You'll see `Telegram transport: webhook` in the log. If the URL is not set, Kai falls back to polling and logs `Telegram transport: polling`.

To switch back to polling, comment out or remove `TELEGRAM_WEBHOOK_URL` from `.env` and restart.
