# claude-matrix-bot

[![release](https://img.shields.io/github/v/release/marcobockelbrink/claude-matrix-bot)](https://github.com/marcobockelbrink/claude-matrix-bot/releases)
[![docker](https://github.com/marcobockelbrink/claude-matrix-bot/actions/workflows/docker.yml/badge.svg)](https://github.com/marcobockelbrink/claude-matrix-bot/actions/workflows/docker.yml)
[![CodeQL](https://github.com/marcobockelbrink/claude-matrix-bot/actions/workflows/codeql.yml/badge.svg)](https://github.com/marcobockelbrink/claude-matrix-bot/actions/workflows/codeql.yml)
[![Trivy](https://github.com/marcobockelbrink/claude-matrix-bot/actions/workflows/trivy.yml/badge.svg)](https://github.com/marcobockelbrink/claude-matrix-bot/actions/workflows/trivy.yml)
[![signed commits](https://img.shields.io/badge/commits-signed-blue)](https://github.com/marcobockelbrink/claude-matrix-bot/commits/main)

🇩🇪 [Deutsche Version](README.de.md)

A Matrix chat bot, powered by the [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk),
that operates a [Home Assistant](https://www.home-assistant.io/) instance from your phone.
Message it in a private Matrix room and it reads states, edits automations, calls services,
inspects logs, and restarts Home Assistant Core on your behalf — the same kind of work you'd
do from a Claude Code session, reachable wherever your phone has signal.

> ⚠️ **Read this before running it.** This gives a chat bot the keys to your house. Most tool
> calls (shell commands, HA service calls) run **without a per-action approval prompt** — the
> main guard is the sender allowlist: the bot responds only to the Matrix IDs (and Signal
> numbers) you list and ignores everyone else. With `CONFIRM_DESTRUCTIVE=true` (default), destructive commands
> (deletes, HA restart/stop, backup deletion) additionally require a yes/no confirmation in
> the chat. Use a strong, unique password on the bot's Matrix account, keep the room private
> and encrypted, and treat the host running the container as trusted infrastructure. This is
> intentionally powerful; make sure that's what you want.

## Features

- **Chat-ops for Home Assistant** — read states, call services, edit automations, inspect
  logs, restart Core, all through the HA HTTP API.
- **Voice messages** — send a Matrix voice message; the bot transcribes it locally
  (faster-whisper, no cloud STT) and treats it as a prompt.
- **Images & files back** — the agent drops camera snapshots, charts, or config files into
  an outbox that gets uploaded to the room (E2E-encrypted where the room is).
- **Proactive notifications** — HA automations POST to the bot's webhook; the message is
  posted verbatim, or (with `"smart": true`) investigated and phrased by the agent.
- **Daily briefing** — an optional scheduled agent run (PV forecast, weather, waste
  collection, fuel prices, HA errors — see `system_prompt.md`).
- **Persistent memory** — the agent keeps a notes file on a mounted volume that survives
  restarts.
- **Destructive-action confirmation** — dangerous shell commands wait for a **yes/no**
  (or 👍/👎 reaction) from you in the chat.
- **Bilingual** — bot UI strings in German or English (`BOT_LANG`); the agent always mirrors
  the language you write in.
- **Multi-user & optional Signal channel** — allowlist several Matrix users (family), and/or
  enable Signal as a second chat surface via a `signal-cli-rest-api` sidecar.
- **Looks after itself** — a run that hangs is stopped after 15 minutes; an agent session that
  answers with an API error instead of doing the work is replaced and the request retried; a
  daily restart keeps the session fresh. After a start the bot says "back online" in the chat
  with its version.
- **Status page** — `/status` shows version, connections, agent backend, agent state, recent
  runs and the latest log lines, as HTML or JSON.
- **Claude or Mistral** — `AGENT_BACKEND=claude|mistral` picks the agent backend (Claude Agent
  SDK vs. the bot's own tool-calling loop against the Mistral API; the destructive-command gate
  applies to both). The active backend can also be switched at runtime on the token-protected
  webhook port: `POST /config {"backend": "mistral", "model": "devstral-small-latest"}`
  (`X-Token` header or `?token=`), persisted in `data/state.json` across restarts.

## How it works

```
Phone (Element / any Matrix client)
        │  Matrix protocol (E2E-encrypted room)
        ▼
  ha-matrix-bot (Docker container, outbound-only)
   ├─ matrix-nio: joins one room, only reacts to the allowlisted user
   └─ Claude Agent SDK: persistent session with Bash / Read / Write / Edit /
      WebFetch / WebSearch tools; talks to HA over its HTTP API using curl
        │  outbound HTTPS
        ▼
  https://your-home-assistant/api/...   (e.g. via a Cloudflare Tunnel)
```

The bot never needs an inbound port, and LAN access only for an internal HA URL — it only makes outbound connections (to
matrix.org and to your HA's URL). It talks to Home Assistant through the **REST/WebSocket
API**; with a public URL it works from anywhere, with an internal one from your own network. (It does *not* use SSH, so
file-level edits to `custom_components/` are out of scope for now — that's a possible v2.)
The one optional inbound port is the webhook and status port (`8321`).

For the components, the flows and the design decisions behind them see
[docs/architecture.md](docs/architecture.md).

## Setup

### 1. Create two Matrix accounts

Register two accounts on [matrix.org](https://matrix.org) (or any homeserver):

- **Your** account — the one you'll chat from on your phone (via [Element](https://element.io/)).
- **The bot's** account — a separate account the container logs in as.

matrix.org signup has a captcha, so this step is manual.

### 2. Create a private, encrypted room

From your account in Element: create a new room, enable **encryption** in its settings, keep it
**private**, and **invite the bot's account**. The bot auto-accepts an invite only from your
allowlisted user ID, so you can just invite it and it'll join on next sync.

### 3. Configure

```bash
cp .env.example .env
```

Fill in `.env`:

- `CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`, uses your Claude subscription) **or**
  `ANTHROPIC_API_KEY` (pay-per-use, from the [Claude Console](https://platform.claude.com/)).
- `HA_BASE_URL` / `HA_TOKEN` — your HA URL and a long-lived access token
  (Home Assistant → your profile → Security → Long-lived access tokens). If the bot runs in
  the same network, an internal address (`http://192.168.x.x:8123`) works without exposing HA;
  the token then travels unencrypted, so use `http://` only inside a network you trust.
- `MATRIX_HOMESERVER` / `MATRIX_USER` / `MATRIX_PASSWORD` — the **bot's** account.
- `MATRIX_ALLOWED_USERS` — comma-separated Matrix IDs (e.g. `@you:matrix.org`). These are the
  only senders the bot will ever respond to or accept invites from.

Optional features (see comments in `.env.example`): `BOT_LANG` (de/en), `WEBHOOK_TOKEN`
(enables the notification webhook; at least 24 random characters), `NOTIFY_ROOM` (fixed room
for notifications), `NOTIFY_SMART_LIMIT` (agent runs from notifications per 10 minutes,
default 6), `BRIEFING_TIME` (daily briefing, e.g. `07:00`), `WHISPER_MODEL` (voice
transcription, `off` to disable), `CONFIRM_DESTRUCTIVE`, `AGENT_TIMEOUT_S` (cap on one agent
run, default 900), `RESTART_TIME` (daily restart, default `03:00`, `off` to disable),
`ANNOUNCE_SCHEDULED_RESTART` (`true` also sends "back online" after the daily restart, default
`false`).

`.env` is gitignored — it never gets committed.

### 4. Run

```bash
docker compose up -d --build
docker compose logs -f        # watch it log in and start syncing
```

Then message the room from your phone. First reply may take a few seconds while the agent
gathers context.

The `store/` directory (created next to the compose file, mounted into the container) holds the
bot's Matrix device identity and encryption keys — keep it around so the bot doesn't re-key on
every restart.

## Optional: Signal as a second channel

If (part of) the family prefers Signal over Element, the bot can serve both at once. The
Signal side runs as a sidecar container ([signal-cli-rest-api](https://github.com/bbernhard/signal-cli-rest-api))
with its own dedicated phone number (a prepaid SIM you use once for registration is fine).

1. **Start the sidecar** (it's behind a compose profile, so it's off by default):

   ```bash
   docker compose --profile signal up -d
   ```

2. **Register the bot's number** (one-time). The API is exposed on `127.0.0.1:8380`:

   ```bash
   # Request SMS verification (if it fails with a captcha error, solve one at
   # https://signalcaptchas.org/registration/generate.html and pass it along):
   curl -X POST http://127.0.0.1:8380/v1/register/+49XXXXXXXXX
   curl -X POST http://127.0.0.1:8380/v1/register/+49XXXXXXXXX \
     -H 'Content-Type: application/json' -d '{"captcha": "<token>"}'

   # Confirm with the SMS code:
   curl -X POST http://127.0.0.1:8380/v1/register/+49XXXXXXXXX/verify/<code>
   ```

3. **Configure the bot** in `.env` and restart it:

   ```bash
   SIGNAL_API_URL=http://signal:8080
   SIGNAL_NUMBER=+49XXXXXXXXX
   SIGNAL_ALLOWED_NUMBERS=+49...,+49...   # family members' numbers
   SIGNAL_NOTIFY=+49...                   # or group.<id>, for briefing/webhook pushes
   ```

Family members then simply message the bot's number on Signal (or you add the bot to a
Signal group — group ids via `GET /v1/groups/<SIGNAL_NUMBER>`). Voice messages, images from
the agent, and destructive-command confirmations all work on Signal too. Registration state
lives in `signal-data/` (gitignored) — keep it, or you'll have to re-register.

## Hooking up Home Assistant notifications

The webhook listens on port `8321` (mapped in `docker-compose.yml`). In Home Assistant,
define a `rest_command` pointing at the host running the bot:

```yaml
# configuration.yaml
rest_command:
  matrix_bot_notify:
    url: "http://<bot-host-ip>:8321/notify"
    method: post
    headers:
      X-Token: !secret matrix_bot_webhook_token
    content_type: application/json
    payload: '{"message": {{ message | tojson }}, "smart": {{ smart | default(false) | tojson }}}'
```

Then call it from any automation:

```yaml
actions:
  - action: rest_command.matrix_bot_notify
    data:
      message: "Battery below 30% — pool pump switched off."
      smart: true   # let the agent investigate and phrase the push message
```

With `smart: false` (default) the message is posted verbatim, prefixed with 🔔.

Smart notifications are capped so that an automation stuck in a loop cannot queue agent runs
without end: at most `NOTIFY_SMART_LIMIT` runs start per 10 minutes, and only one waits for
the agent. Anything beyond that is still delivered, just verbatim; the response then says
`"smart": false`.

### Status page

The same port serves `http://<bot-host-ip>:8321/status` (same token, as `X-Token` header or
`?token=`): version, uptime, Matrix/Signal connection, agent state (`agent_ok`,
`agent_failure`), next briefing and restart, the last 20 runs and the latest log lines. With
`?format=json` or without an HTML `Accept` header it returns JSON, which a Home Assistant
REST sensor can watch. `/healthz` needs no token and only says whether the Matrix sync loop
is alive. `POST /config` (same token) switches the agent backend at runtime — see
**Claude or Mistral** above.

## Where to run it

Any host with outbound internet works (inbound is only needed for the optional
notification webhook):

- **A small always-on box** (Raspberry Pi, mini-PC, NAS with Docker/Container Manager, a cheap VPS).
- **This machine**, for testing (`docker compose up`) — but it's only reachable while that
  machine is on.
- **Kubernetes** — see below.

### Prebuilt image

GitHub Actions builds multi-arch images (amd64 + arm64):

| Image tag | What it is |
| --- | --- |
| `vX.Y.Z` | exactly that release |
| `latest` | the newest release |
| `edge` | the current `main`, between releases |

```
ghcr.io/marcobockelbrink/claude-matrix-bot:latest
```

To use it with compose instead of building locally, replace `build: .` with
`image: ghcr.io/marcobockelbrink/claude-matrix-bot:latest`.

The bot reports the version it was built from (`v0.6.0`, or `v0.6.0-3-gabc1234` for the
third commit after that release) in its startup log, on `/status` and in the "back online"
chat message.

**Cutting a release:** bump the image tag in `deploy/k8s/bot.yaml` and
`deploy/helm/ha-matrix-bot/` (`values.yaml`, `Chart.yaml`), merge, then tag `main`:

```bash
git tag -s vX.Y.Z -m "vX.Y.Z" && git push origin vX.Y.Z
```

The tag push does the rest, and only if every step passes: the tag must be signed and on
`main`, the unit tests run inside the image, a Trivy scan must find no fixable HIGH/CRITICAL
vulnerability; then `vX.Y.Z` is built, signed and attested, `latest` moves, and the GitHub
release is created with the image digest.

**Verifying an image** (digest and exact commands are in each release's notes):

```bash
cosign verify ghcr.io/marcobockelbrink/claude-matrix-bot:vX.Y.Z \
  --certificate-identity https://github.com/marcobockelbrink/claude-matrix-bot/.github/workflows/docker.yml@refs/tags/vX.Y.Z \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com

gh attestation verify oci://ghcr.io/marcobockelbrink/claude-matrix-bot:vX.Y.Z \
  --repo marcobockelbrink/claude-matrix-bot
```

### Kubernetes (plain manifests)

```bash
cp deploy/k8s/secret.example.yaml deploy/k8s/secret.yaml   # fill in, don't commit
kubectl apply -f deploy/k8s/secret.yaml -f deploy/k8s/bot.yaml
# optional Signal sidecar:
kubectl apply -f deploy/k8s/signal.yaml
```

One replica only (the bot holds a Matrix device identity and a persistent agent session);
two PVCs persist the Matrix E2E store and the agent's memory/Whisper cache.

### Kubernetes (Helm)

```bash
helm install ha-matrix-bot deploy/helm/ha-matrix-bot \
  --namespace ha-matrix-bot --create-namespace \
  --values my-values.yaml
```

Minimal `my-values.yaml`:

```yaml
secrets:
  values:
    CLAUDE_CODE_OAUTH_TOKEN: "sk-ant-oat01-..."
    HA_BASE_URL: "https://your-home-assistant.example.com"
    HA_TOKEN: "..."
    MATRIX_HOMESERVER: "https://matrix.org"
    MATRIX_USER: "@yourbot:matrix.org"
    MATRIX_PASSWORD: "..."
    MATRIX_ALLOWED_USERS: "@you:matrix.org"
    WEBHOOK_TOKEN: "long-random-string"
config:
  briefingTime: "07:00"
signal:
  enabled: false   # flip on + add SIGNAL_* secrets for the Signal channel
```

Alternatively point `secrets.existingSecret` at a Secret you manage (e.g. via
sealed-secrets / SOPS). See `deploy/helm/ha-matrix-bot/values.yaml` for all options.

## Notes / limitations

- **Allowlist-only.** The bot talks to the Matrix IDs / Signal numbers you list, nobody else.
  Webhook/briefing messages go to `NOTIFY_ROOM` if set, otherwise to the room someone
  allowlisted last wrote in (plus `SIGNAL_NOTIFY`, if configured).
- **Fresh conversation on restart.** The chat transcript is held in memory; the agent's
  `memory.md` notes file (in the `data/` volume) is what carries over. With the default
  `RESTART_TIME` that happens every night at 03:00.
- **The scheduled restart needs a restart policy.** The bot only exits; `restart:
  unless-stopped` (compose) or the pod's restart policy brings it back.
- **REST/WS only, no SSH.** Automations, service calls, config-entry flows, and restarts are
  all covered; editing files inside `custom_components/` is not.
- **Serial.** One agent run at a time — fine for a single-user home-automation chat.
- **Voice transcription is CPU-bound.** The first voice message downloads the Whisper model
  (cached in `data/`); transcription of a short message takes a few seconds on a modern CPU.

## Security

- Commits and release tags are signed; a release is only built from a signed tag on `main`.
- Images are signed with Sigstore (keyless, bound to the release workflow) and carry SBOM and
  build provenance attestations. Nothing is published unless the unit tests pass and the image
  has no fixable HIGH/CRITICAL vulnerability.
- Dependencies are locked with hashes (`uv.lock`); the runtime image has no compiler and no pip.
- `main` only changes through pull requests with green checks; release tags cannot be moved
  or deleted.
- The Matrix password and the webhook token are removed from the agent's reach before its
  session starts. What the agent can still read is listed in [SECURITY.md](SECURITY.md).
- CI runs [CodeQL](https://github.com/marcobockelbrink/claude-matrix-bot/security/code-scanning)
  and Trivy (filesystem, IaC, and container-image scans) on every push; Renovate watches
  the Python lockfile, Docker, and GitHub Actions dependencies. Secret scanning with push
  protection is on.
- Found a vulnerability? Please use
  [private vulnerability reporting](https://github.com/marcobockelbrink/claude-matrix-bot/security/advisories/new) —
  see [SECURITY.md](SECURITY.md).

## Development

`bot.py` is a single-file bridge — the matrix-nio event loop on one side, a persistent
`ClaudeSDKClient` on the other. `system_prompt.md` is the Home Assistant runbook fed to the
agent. [docs/architecture.md](docs/architecture.md) describes the parts, the flows and the
known limits.

**Tests.** `tests/` holds unit tests for the decision logic. They need the bot's
dependencies, so they run inside the image (CI does the same):

```bash
docker build -t ha-matrix-bot:test .
docker run --rm -v "$PWD/bot.py:/work/bot.py:ro" -v "$PWD/tests:/work/tests:ro" \
  -w /work --entrypoint python ha-matrix-bot:test -m unittest discover -s tests -v
```

**Container image.** Multi-stage build on `python:3.14-slim`: the builder installs exactly the
versions pinned in `uv.lock` (hash-checked; after changing `pyproject.toml` run `uv lock`), the
runtime stage ships only `curl`, `git` and the installed packages — no compiler, no pip.
**Alpine was evaluated and rejected**: `ctranslate2`
(the engine behind faster-whisper) publishes no musl wheels at all, so voice transcription
would have to be dropped or the whole C++ engine built from source. Don't retry without
solving that first.

🤖 Built with [Claude Code](https://claude.com/claude-code)
