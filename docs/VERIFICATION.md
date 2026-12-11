# Verification Report — AlphaX AI Command Center

Validated on a clean clone on Kali Linux, Node.js 22, using an isolated data
directory (`ALPHAX_HOME`) so the host's existing install was untouched.

**Verdict:** the build is clean and the server serves the full UI, but a fresh
install on `main` **crashed on startup** — `Fatal: Error: no such table:
main.audit_log`. That defect is fixed on this branch (see
[Bugs found and fixed](#bugs-found-and-fixed)). After the fix the app starts,
authenticates with the printed access token, and all main views render.

---

## 1. Install

```bash
git clone https://github.com/cyberdefacademy/AlphaX-AI-CC.git
cd AlphaX-AI-CC
npm install            # workspaces: server + web
npm run build          # tsc (server) + vite (web)
```

Requirements: Node.js ≥ 20 (22 verified), npm ≥ 10. The server uses the
built-in `node:sqlite` module, so no external database is needed. Node prints
an `ExperimentalWarning: SQLite is an experimental feature` line — that is
expected.

## 2. Configure

| Variable | Default | Purpose |
|----------|---------|---------|
| `ALPHAX_HOME` | `~/.alphax` | data dir: `data.db`, `logs/server.log` |
| `HOST` | `127.0.0.1` | bind address (keep loopback unless behind a proxy) |
| `PORT` | `8455` | HTTP port |
| `NODE_ENV` | `development` | enables verbose logging |

On first start the server creates `ALPHAX_HOME/data.db`, generates an admin
record and prints a one-time access token:

```
  AlphaX Agents OS is running
  Access token : ax-073c36fe010e29f15982952a4d492d82406f7991899279d7
```

Keep that token — it is the bootstrap credential for `POST /api/auth/login`
(`{"token": "ax-…"}`). It is stored hashed in `settings`, so it cannot be
recovered later from the database.

## 3. Run / use

```bash
ALPHAX_HOME=$PWD/.alphax-home HOST=127.0.0.1 PORT=8455 npm start
# UI + API: http://127.0.0.1:8455/
curl -s http://127.0.0.1:8455/api/health
```

Sign in with the access token, then use the hash routes:

| Hash route | View |
|-----------|------|
| `#/` | Overview / posture |
| `#/operator-console` | agent console (prompt + live events) |
| `#/mission-control` | missions, approvals, audit timeline |
| `#/agents` | agent inventory and capability profiles |
| `#/security` | security control plane (scopes, policies, evidence) |

## 4. Test evidence

```
$ npm run build
> tsc -p tsconfig.json            # server  — no errors
> vite build                       # web     — 48 modules, built in 1.3 s

$ curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:8455/
200

$ curl -s http://127.0.0.1:8455/api/health
{"ok":true,"name":"alphax-agents-os","securityControlPlane":"enabled", ... }

$ curl -s -X POST http://127.0.0.1:8455/api/auth/login \
    -H 'Content-Type: application/json' -d '{"token":"ax-…"}'
HTTP/1.1 200 OK
Set-Cookie: session=…; HttpOnly; SameSite=Strict; Path=/; Max-Age=2592000
```

CI: `.github/workflows/ci.yml` now runs `npm ci` → `typecheck` → `build` →
**startup smoke test** on a clean install, so this class of regression fails
the build instead of shipping.

### Screenshots

| | |
|---|---|
| ![Login](screenshots/verification/01-login.png) | ![Overview](screenshots/verification/02-overview.png) |
| Token login | Overview |
| ![Operator console](screenshots/verification/03-operator-console.png) | ![Mission control](screenshots/verification/04-mission-control.png) |
| Operator console | Mission control |
| ![Agents](screenshots/verification/05-agents.png) | ![Security](screenshots/verification/06-security.png) |
| Agents | Security control plane |
| ![Tasks](screenshots/verification/07-tasks.png) | ![Safety](screenshots/verification/08-safety.png) |
| Task queue | Safety / guardrails |
| ![Settings](screenshots/verification/09-settings.png) | ![Activity](screenshots/verification/10-activity.png) |
| Settings | Activity ledger |

## 5. Bugs found and fixed

**Startup crash on a clean install.** `server/src/mission-audit.ts` created an
index on `audit_log`:

```ts
CREATE INDEX IF NOT EXISTS idx_audit_resource_time
  ON audit_log(resource_id, created_at);
```

`CREATE INDEX` has no `IF EXISTS` safety for the *table* — if `audit_log` does
not exist, SQLite raises `ERR_SQLITE_ERROR: no such table: main.audit_log` and
the process dies before binding the port. The table was renamed to the
canonical `security_audit` ledger (`resource`, `ts` columns) elsewhere, so the
mission-audit layer was pointing at a table nobody created.

Fix (`bfb1281`, adapted here):

```ts
export function initMissionAuditSchema(): void {
  getDb().exec(`CREATE INDEX IF NOT EXISTS
    idx_security_audit_resource_time ON security_audit(resource, ts);`);
}
```

…with the timeline/summary queries rewritten to read
`security_audit(resource, ts, …)` and `json_extract(metadata_json,'$.missionId')`.
Verified: server boots on an empty `ALPHAX_HOME` and `/api/health` returns 200.

**CI gap.** `main` had no startup check, which is why the crash shipped. The
workflow now boots the server against a throw-away `ALPHAX_HOME` and asserts
`/api/health` answers.

## 6. Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Fatal: Error: no such table: main.audit_log` | pre-fix build | use this branch / `git pull` and rebuild |
| `Invalid access token` | token from a different `ALPHAX_HOME` | read the token printed at startup of *this* instance, or delete the data dir to re-bootstrap |
| UI loads but every API call is 401 | session cookie missing | log in again; cookies are HttpOnly + SameSite=Strict, so the browser must be on `127.0.0.1` |
| `EADDRINUSE :8455` | another instance running | `ss -ltnp \| grep 8455` |
| No agent data | no MCP providers configured | add providers under `#/security`; the control plane starts empty by design |

## 7. Update

```bash
git pull --ff-only
npm install          # only if lockfile changed
npm run build
npm start            # restart; data.db is forward-compatible
```

Back up `ALPHAX_HOME/data.db` before upgrading in production. The schema
initialiser is idempotent (`CREATE TABLE IF NOT EXISTS`), so no manual
migration is needed for the current schema.
