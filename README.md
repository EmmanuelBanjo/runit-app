# RunIt app: shipped, measured and recovered (RunIt Weekend)

[![runit Weekend 2026 · Verified by SKILL.SCH](screenshots/runit_badge.png)](https://skill-sch.com/certificate/runit-harden-efa9145a74e4)

A small Python web app, containerised with Docker, deployed by a GitHub Actions pipeline to Azure Container Apps, and run with the basics of reliability engineering.

## Live app
https://runit-app.purplecoast-9205cf2c.northeurope.azurecontainerapps.io
![live_page](screenshots/liveapp.png)

## Architecture
GitHub push to `main` → GitHub Actions (build the image, push it to GitHub Container Registry as `ghcr.io/emmanuelbanjo/runit-app:<short sha>`, deploy) → Azure Container Apps (`runit-app` in resource group `runit-rg`, North Europe) → users.

## What's in the repo
| File | What it does |
|------|--------------|
| `app.py` | The web app (Python standard library only). Serves the home page on `/` and a health check on `/health`, on `$PORT` (default 8080). |
| `Dockerfile` | Builds the image: `python:3.12-slim`, runs as `nobody`, with a `HEALTHCHECK` on `/health`. |
| `check.sh` | Spot check: sends 20 requests to `/` and reports how many succeeded. |
| `.github/workflows/deploy.yml` | Builds, pushes and deploys on every push to `main` (or by hand with "Run workflow"). |
| `postmortem.md` | Postmortem of the incident drill. |

## Run it locally
```bash
docker build -t runit-app .
docker run --rm -p 8080:8080 runit-app
./check.sh                      # checks http://localhost:8080
```
Or without Docker: `python app.py`.

## SLO
**99.5% of requests to the home page succeed (HTTP 200), measured over 30 days.** That error budget is about 3.6 hours a month.

`check.sh` is a quick spot check, not the SLO measurement itself: 20 requests are too few to measure 99.5%, so it raises the alarm when fewer than 19 of 20 succeed. Run it against the live app with:
```bash
./check.sh https://runit-app.purplecoast-9205cf2c.northeurope.azurecontainerapps.io
```

## Health check
`GET /health` returns `{"status": "ok"}` while the process is running. The Dockerfile's `HEALTHCHECK` uses it, so `docker ps` shows the container as healthy or unhealthy. It only proves the process answers: the incident drill shows it can stay green while every user gets an error.

## How to deploy
Push to `main`. The workflow in `.github/workflows/deploy.yml` builds the image, pushes it to GHCR and runs `az containerapp update`, which creates a new revision. It needs the `AZURE_CREDENTIALS` repository secret.

To roll back: `git revert <bad commit>` and push. The pipeline redeploys the previous code in under a minute.

## Incident drill
I shipped a bad release on purpose (`033cf59`, which read a `DISCOUNT_PERCENT` setting that was never set), detected it with `check.sh` and the logs, rolled back with `git revert` (`35fff8f`), and wrote [postmortem.md](postmortem.md).

**Time to restore: about 3 minutes** (bad revision live at 14:35 UTC, fixed revision live at 14:38 UTC on 2026-12-07).
