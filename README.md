# FileHub

**A self-hosted, secure file sharing application for Windows local networks — built as a real deployable tool, not a demo.**

FileHub solves a specific problem: sharing files securely across machines on a home or small office network without depending on cloud services, third-party accounts, or open shares. It combines a FastAPI backend with JWT authentication and HTTPS, a native PyQt6 desktop client with drag-and-drop file management, and a distributable installer for deploying the client to additional machines.

---

## What It Does

- Browse, upload, download, move, delete, and search files through a Windows desktop interface
- Authenticate with token-based login and role-based access (admin, api, user, readonly)
- Communicate over HTTPS with auto-generated self-signed TLS certificates
- Deploy client-only nodes to additional machines via a packaged installer
- Launch silently on Windows startup via a VBS wrapper

---

## Architecture

```
PyQt6 Desktop Client
        |
        | HTTPS + JWT
        v
   FastAPI Backend
        |
        v
  Local File Storage
```

**Three clean layers:**

- `server/` — API routes, authentication, file operations, config, TLS setup
- `client/` — login flow, file browser UI, drag-and-drop, admin tools
- `shared/` — constants, exceptions, utility functions shared across both

---

## Security Model

- **JWT authentication** — token creation, verification, and refresh
- **bcrypt password hashing** — credentials never stored in plaintext
- **Self-signed TLS** — auto-generated on first run with SAN entries for `localhost` and `filehub.local`
- **Path traversal protection** — all file operations sanitized and validated via `relative_to` checks
- **Upload size enforcement** — configurable limits applied before write
- **Role model** — four roles defined (admin, api, user, readonly)
- **IP whitelist** — present in config schema, designed for enforcement

---

## Desktop Client

The PyQt6 client is a full file manager interface, not a web UI wrapper:

- Login dialog with server URL field and live connection test
- File table with browsing, search, and multi-operation support
- External drag-and-drop for uploading files from Windows Explorer
- Internal drag-and-drop for moving files between folders
- Admin menu for user management directly from the desktop

---

## Distribution

FileHub ships with two deployment paths:

**Full installer** (`Client_FileHub/INSTALL.bat`) — copies client files, installs dependencies, creates desktop and Start Menu shortcuts, and emits connection info for the end user.

**Portable runner** (`Client_FileHub/RUN_CLIENT.bat`) — run the client directly without installation.

The server and client can be launched together via `FileHub.bat` or split into separate processes for development or advanced deployment.

---

## Codebase

| Metric | Value |
|---|---|
| Python source files | 19 |
| Python LOC | ~3,072 |
| API endpoints | 11 |
| Launcher scripts | 3 |
| Release tracks | Active, GitHub/sanitized, Archive |

---

## Known Engineering Gaps

Documented honestly as engineering maturity signals:

- **RBAC partially implemented** — role functions exist and are defined but `require_permission` is not yet applied in API routes; authentication enforces identity, not role-based access
- **TLS verification disabled on client** — client disables certificate verification for self-signed certs; acceptable for local network use, needs proper cert trust for any broader deployment
- **CORS permissive** — wildcard `allow_origins` with credentials; should be environment-configurable
- **User management writes locally** — admin user management edits `~/.filehub/config.yaml` directly rather than through a server-side API; functional but not suitable for multi-server deployment
- **Stale startup script** — `START_SERVER_AND_CLIENT.bat` references removed files; use `FileHub.bat` instead
- **No automated tests in active tree** — tested through UX review and manual bug cycles during development
- **Hardcoded IP/credential examples** in packaging docs need parameterization before public distribution

All gaps are known, scoped, and represent clear next steps rather than architectural problems.

---

## Stack

- **Backend:** FastAPI, Uvicorn, Pydantic, aiofiles
- **Auth/Security:** python-jose (JWT), passlib + bcrypt, self-signed TLS generation
- **Client:** PyQt6
- **Config:** YAML (`~/.filehub/config.yaml`)
- **Packaging:** Windows batch scripts, VBS silent launcher, client installer

---

## How It Was Built

FileHub was built through iterative human-AI collaboration — requirements defined upfront, features tested through UX review and bug report cycles, and each version revised until it deployed cleanly on real Windows hardware. The goal was a tool that actually works on a home network, not a portfolio piece that only runs in a demo environment.

---

*Built and directed by Simon Steele — Richlands, Virginia*
