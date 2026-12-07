# Postmortem: home page returned errors after the discount release

**Date:** 2026-12-07 · **Status:** resolved · **Severity:** high (home page down for all users) · **Duration:** about 3 minutes · **Blameless:** yes

## Summary
The "show today's discount" release (`033cf59`) made the home page return HTTP 500 for every visitor. The `/health` check stayed green, so the platform saw nothing wrong and did not restart or replace the app. We rolled back with `git revert` (`35fff8f`), and the pipeline redeployed the previous code. The home page was down for about 3 minutes.

## Impact
- Every request to `/` returned HTTP 500 ("Something went wrong") from about 14:35 to 14:38 UTC.
- `/health` kept returning 200 the whole time.
- About 3 minutes of downtime uses roughly 1.4% of the monthly error budget (about 3.6 hours at a 99.5% SLO).

## Timeline
All times are UTC on 2026-12-07, taken from git, the GitHub Actions runs and the Azure Container Apps revisions.

| Time (UTC) | Event |
|------------|-------|
| 14:34:25 | `033cf59` "feat: show today's discount" committed and pushed to `main` |
| 14:34:44 | Deploy run [47843565262](https://github.com/EmmanuelBanjo/runit-app/actions/runs/47843565262) starts: builds and pushes the image |
| 14:35:17 | Azure creates revision `runit-app--0000002` with the bad image. **Home page starts returning 500** |
| 14:35–14:37 | Detected: `check.sh` reports 0/20 requests succeeded, and the logs show `ERROR serving /: KeyError('DISCOUNT_PERCENT')` (exact time not recorded) |
| 14:37:33 | `35fff8f` "Revert \"feat: show today's discount\"" committed and pushed |
| 14:37:53 | Deploy run [47844196831](https://github.com/EmmanuelBanjo/runit-app/actions/runs/47844196831) starts |
| 14:38:23 | Azure creates revision `runit-app--0000003` with the reverted image `runit-app:35fff8f`. **Home page works again** |
| 14:38:33 | Deploy run finishes. `check.sh` reports 20/20 requests succeeded. Incident resolved |

**Time to restore: about 3 minutes** (bad revision live at 14:35:17, fixed revision live at 14:38:23).
Time from detection to the rollback being pushed: under 3 minutes. Time for the pipeline to deploy the rollback: 50 seconds.

## Root cause
`033cf59` changed `home_page()` in `app.py` to read the discount with `int(os.environ["DISCOUNT_PERCENT"])`. That environment variable was never set on the Azure Container App (and the Dockerfile does not set it either), so every call raised `KeyError`. The request handler in `do_GET` catches all exceptions, logs them and returns a 500, so the process kept running and kept serving errors.

## What went well
- `check.sh` and the logs made the failure, and its cause, obvious within minutes.
- The rollback was a single `git revert` and push: the pipeline built and deployed it in under a minute.
- Every image is tagged with its commit SHA, so it is clear which code each revision is running.

## Contributing factors
- The pipeline (`.github/workflows/deploy.yml`) deploys every push to `main` straight to production, with no test step and no check after the deploy.
- No test exercised the home page with production-like settings.
- `/health` (and the Dockerfile `HEALTHCHECK`) only proves the process answers, not that the home page works, so Azure kept routing traffic to the broken revision.
- The new feature depended on a setting, but nothing listed it or made sure it was set before release.

## Action items
| Action | Owner | Due |
|--------|-------|-----|
| Read required settings once at start-up, outside any try/except, so a release with a missing setting fails to start instead of serving errors (use `os.environ.get` with a default only for optional settings) | me | next release |
| Add a step to the pipeline that runs the image and requests `/` before deploying | me | this week |
| Run `check.sh` against the live URL after each deploy and fail the run if the SLO check breaks | me | this week |
| Alert when the success rate drops below the SLO | me | this week |
