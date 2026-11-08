# Authentication

All `/api/*` routes require login. The WebUI shows a login overlay on load.

## Credentials
- Username defaults to `admin`.
- On first run without `AUTH_PASS`, a random password is generated, printed to the console, and saved to `.auth` (mode 0600).
- Set `AUTH_USER` and `AUTH_PASS` env vars to use your own credentials (recommended for production).
- Optional `AUTH_SECRET` signs session cookies; auto-generated and persisted to `.secret` if unset.

## Session
- httpOnly, `SameSite=Strict` cookie, 7-day expiry.
- Login rate-limited: 8 attempts/min/IP.

## HTTPS
For HTTPS behind a reverse proxy, set `FORCE_SECURE=1` (or rely on `X-Forwarded-Proto`).

## Files
Never commit `.auth` / `.secret` (gitignored).