# Architecture

## Components

- **Kelvex Core** (`webui/app.py`) — a Flask app (port 8822) that is the dashboard,
  the agent registration/approval authority, and the license verifier. SQLite storage
  via `core/memory/database.py` (`~/.config/kelvex/memory.db`).
- **Kelvex Agent** (`desktop_agent/tray.py`) — a pystray + tkinter system-tray app on
  the monitored endpoint. Detects local processes talking to known LLM/agent API
  endpoints (`core/security/connection_monitor.py` + `llm_endpoints.py`, psutil-based,
  no root needed) and reports them to Core.

## Agent registration flow

1. Agent generates a random `client_id` (UUID) on first run, persisted to
   `~/.config/kelvex/agent.json`.
2. `POST /api/agent/register {client_id, hostname}` — idempotent; returns `pending`
   until an operator approves it in the dashboard.
3. Once approved, Core issues a Bearer token (`secrets.token_urlsafe(32)`).
4. The agent polls `POST /api/agent/report` (detections + its own `agent_version`)
   every 30s with that token. The response can carry two optional things back:
   - `config` — a generic dict of Core-pushed settings (currently just `language`;
     the agent applies only keys it recognizes).
   - `update` — `{version}` if Core is running/serving a newer agent version than the
     one reporting.

## Admin-OTP-gated local settings

After an agent's first-time setup (`core_url` already set), opening its local
Settings dialog requires a one-time code generated in the dashboard
(`POST /api/agents/<id>/otp`), verified online against Core
(`POST /api/agent/verify-otp`, Bearer-authed). If Core is unreachable, local settings
cannot be opened — there is no offline fallback for this check.

## Core self-update

`core/updater.py` checks a remote version endpoint (check-only, no auto-apply).
`core/update_apply.py` actually applies an update — either downloaded online or
uploaded as a file through the dashboard — by extracting a release zip over the
current installation and reinstalling `requirements.txt`. It never restarts the
process automatically; the dashboard shows a "restart required" banner with the exact
command for the current OS.

## Licensing

See [Licensing](Licensing) for the full model. In short: `core/licensing/` verifies
Ed25519-signed, hardware-bound, time-limited license files completely offline — no
license server, no network call.
