# Deployment

CanvAssist is no longer hosted. [canvassist.com](https://canvassist.com) is a static project page
served by Netlify from [`site/`](../site), and the app itself is meant to be run locally (see
[Running locally](../README.md#running-locally)). This page covers the project page and how to
self-host the full app if you want it online.

## Project page

[`netlify.toml`](../netlify.toml) publishes `site/` as-is. There is no build step. Every push to
`main` redeploys it. Unknown paths, including old app routes, return the project page with a 404
status.

`site/` is plain HTML and CSS. Its screenshots, icons and fonts are copies, so if you re-shoot
`frontend/public/screenshots/`, copy them over too. To preview it, serve the folder with any
static server, for example `python3 -m http.server -d site 8080`.

## Self-hosting the app

The frontend is a static Vite build and the backend is a standard ASGI app, so any host works.

### Frontend

```bash
cd frontend
npm ci
VITE_API_BASE_URL=https://api.example.com npm run build   # output in dist/
```

Serve `dist/` from any static host. All routing is hash-based, so no rewrite rules are needed.
Hashed files under `dist/assets/` can be cached forever; serve `index.html` with `no-cache`.

### Backend

Run `app:app` with any ASGI server. [`backend/Procfile`](../backend/Procfile) uses Uvicorn. For
production, gunicorn with Uvicorn workers is included in `requirements.txt`:

```bash
gunicorn -k uvicorn.workers.UvicornWorker -w 1 -b 0.0.0.0:8080 app:app
```

Use one worker: the Canvas response cache and background sync live in process memory.

On startup the app verifies database connectivity and creates any missing tables. When
`AWS_REGION` or `AWS_EXECUTION_ENV` is set, it treats itself as a cloud runtime and refuses to
start without a reachable database and a `TOKEN_ENCRYPTION_KEY`.

Settings to get right in production (the full list is in the [README](../README.md#backend-configuration)
and [`backend/.env.example`](../backend/.env.example)):

- `DATABASE_URL` should point at PostgreSQL.
- `TOKEN_ENCRYPTION_KEY` must stay the same across deploys. Changing it makes every stored
  Canvas token unreadable, and users have to re-enter their tokens.
- `SECURE_COOKIES=true`, and `ALLOWED_ORIGINS` must list the frontend origin. The session cookie
  uses `SameSite=None` so the frontend and the API can be on different subdomains.
- `FRONTEND_BASE_URL` is used in password-reset links. Set the `SMTP_*` variables to send them
  by email; otherwise they are only logged.
- `ADMIN_EMAILS` (comma-separated) lists the accounts that see Settings → Usage. Their own
  activity is excluded from the counts.
- `TRUSTED_PROXY_HOPS` (default 1) is how many proxies in front of the app append to
  `X-Forwarded-For`. IP-based rate limits key on that entry from the right.
- Demo sessions are stateless signed tokens, so they survive restarts and scale across instances.

### Canvas OAuth

Canvas's API policy requires apps used by more than one person to get tokens through OAuth with a
developer key issued by the school. The OAuth flow (`backend/canvas_oauth.py`) stays off until
these are set:

| Variable | Value |
|---|---|
| `CANVAS_OAUTH_CLIENT_ID` | the developer key's client ID |
| `CANVAS_OAUTH_CLIENT_SECRET` | the key's secret (keep it in your host's secret store) |
| `CANVAS_OAUTH_REDIRECT_URI` | `https://<your API host>/api/auth/canvas/callback` (must match the key exactly) |
| `CANVAS_OAUTH_SCOPES` | optional; space-separated `url:GET\|/api/v1/...` scopes if the key enforces scopes |

When those are present, the token page shows **Connect Canvas** instead of the paste-a-token form,
pasted tokens are refused, and users who still have one are asked to reconnect once. Set
`CANVAS_ALLOW_PERSONAL_TOKENS=true` to keep accepting pasted tokens during a transition.

The app only reads from Canvas. It calls these GET endpoints:

- `/api/v1/users/self/profile`, `/api/v1/users/self/enrollments`
- `/api/v1/courses/:id`, `/api/v1/courses/:id/tabs`
- `/api/v1/courses/:id/assignments`, `/api/v1/courses/:id/assignments/:id`,
  `/api/v1/courses/:id/assignment_groups`
- `/api/v1/courses/:id/discussion_topics`, `/api/v1/courses/:id/discussion_topics/:id/view`
- `/api/v1/announcements`, `/api/v1/planner/items`

## History

While it was hosted, CanvAssist ran on AWS: the frontend in S3 behind CloudFront (deployed by a
GitHub Actions workflow), the API on App Runner at `api.canvassist.com`, PostgreSQL for data,
Secrets Manager for credentials, and SES for password-reset email. That setup was retired in
December 2026; its configuration remains in the git history.
