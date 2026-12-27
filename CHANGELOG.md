# Changelog

Notable changes to this project, newest first.

## 2026-12-26

### New
- **Switch for org deployments.** Jobs that need an org run only if the repository variable `SF_DEPLOY_ENABLED` is `true`. Without it they are skipped, so the blueprint can be used before any org is connected.

### Fixed
- `deploy-shared.yml` and `deploy-org-deltas.yml` contained an invalid `secrets` key, and GitHub rejected both files.
- The workflows read the wrong output names of `detect-changes.sh`, so they never found a changed package or org.
- The setup guide describes `SF_AUTH_URL` per environment, which is what the workflows read.

### If you already use this blueprint
- Set `SF_DEPLOY_ENABLED` to `true`. Otherwise deployments and releases are skipped.
