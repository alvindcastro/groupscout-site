## 2026-12-23 - Four lead sources fixed (groupscout-site-7q5, 6w7, oxn, 0ls)

### Most leads came from two of the eight sources because four others were losing them

- **Status:** backend PR #22 (`task/lead-source-fixes`) is open. It is not merged or deployed.
- **What:**
  - Richmond permits keep their address. The parser dropped addresses that sat far left of their header or contained a header label.
  - Convention centre events go straight to AI scoring. The collector drops public shows, markets and galas itself.
  - BC Bid reads two feeds, pauses 90 seconds, then reads two more, rotating through all seven each week. Unread feeds appear in the run summary.
  - Google News drops articles older than 30 days, keeps one per story, and uses three new default searches.
- **Where:** `internal/collector/permits/richmond_layout.go`, `internal/collector/events/vcc.go`, `internal/collector/news/` (`bcbid.go`, `stories.go`), `internal/enrichment/scorer.go`, `collector.PartialError`, `config/config.go`.
- **Why:** 14 of 21 addresses were missing from the Dec 13-19 Richmond report, conferences such as PMWest were skipped for good, five of seven BC Bid feeds were refused, and 45 of 72 news articles were over a year old.
- **Gotchas found:**
  - CivicInfo's 429 is a Cloudflare challenge, not a plain rate limit. The third request within about a minute gets it even with 20-second gaps.
  - Runs take about 90 seconds longer. n8n calls `/run` with retry on and no explicit timeout, so keep total run time well under its default timeout.
- **Follow-ups:** `groupscout-site-uob` (BC Bid tenders far from Richmond), `odr` (news and announcement fetch failures are hidden).

## 2026-12-23 - Lead outage fixed, failures reported, VCC collector repaired (groupscout-site-n47, chd, 5a1)

### Leads stopped because the Claude key was dead, and nothing said so

- **What:**
  - Production has a new Claude key. A manual run delivered 14 leads, the first since 2026-10-06.
  - The cadence message, email and `/run` result now say how many items failed AI scoring and why, and which sources could not be read.
  - The VCC collector reads the site's November 2026 redesign, and a page with no event cards counts as source drift.
  - The image installs Alpine security updates during the build (backend PR #21), which fixes zlib CVE-2026-4738 and the failing CI scan.
  - Deployed 2026-12-23 as image `060a64b`. Rollback image: `groupscout:9c69038`.
- **Where:** backend PR #20 (`task/lead-failure-visibility`): `cmd/server/run_summary.go`, `internal/enrichment/report.go`, `internal/collector/events/vcc.go`. The key is in `deploy/secrets/prod.sops.env` on `task/iac-phase9-monitoring`.
- **Why:** From 2026-10-16 every AI call failed, first on credit and from 2026-10-28 with a 401. 95 items were lost across 24 runs while Slack reported clean runs.
- **Follow-ups:** `groupscout-site-kiv` (replay the 79 lost items), `oxn` (BC Bid rate limits), `0ls` (old news articles), `6w7` (pre-scorer skips conferences), `7q5` (blank permit address), `9z1` (14-day alert).

## 2026-10-15 - IaC Phase 5: the WSL production host (groupscout-site-6ah.6)

### Production gets a real host: a WSL 2 distro configured by Ansible, running rootless Podman

- **What:**
  - Decision D1: production moves to a dedicated WSL 2 distro, `groupscout-prod` (Ubuntu 26.04), on the home PC.
  - Decision D4: rootless Podman 5.7 + Compose, after the owner asked for Podman over Docker where possible.
  - Backend `deploy/windows/new-wsl-host.ps1` creates the distro. `deploy/ansible/site.yml` (roles base, hardening, podman, groupscout) configures it and runs the stack from the GHCR image.
  - New make targets: `make ansible-deps/apply/check/lint`. CI lints the playbook.
  - The host runs staging until the cutover (`groupscout-site-6ah.18`): throwaway secrets, no n8n, ports 18080, 15678 and 13000.
- **Where:**
  - Backend PR #17 (`task/iac-phase5-ansible`, stacked on #16): `deploy/ansible/`, `deploy/windows/new-wsl-host.ps1`, `deploy/secrets/staging.sops.env`, `compose.prod.yml` port variables, Alloy's `CONTAINER_SOCKET`, the Makefile, `ci.yml` and `internal/smoke/ansible_test.go`.
  - Docs: new [WSL_HOST.md](./guides/WSL_HOST.md). The IaC plan (D1, D4, Phase 5), PODMAN_MIGRATION.md and WHERE_TO_START.md are updated.
- **Why:**
  - The Podman machine is a black box with its own quirks.
  - A standard Ubuntu host configured from git can be rebuilt with one command, and moves to a VPS later by changing the inventory.
- **Gotchas found:**
  - **All WSL 2 distros share one `binfmt_misc` table.** systemd 259's shutdown flushes it whenever it's mounted. Each stop of the new distro deleted `WSLInterop`, and `cmd.exe`, `wsl.exe` and `podman.exe` failed in every distro until it was re-registered. The host now has interop off, the binfmt units masked, and a boot unit that unmounts `binfmt_misc`.
  - **All distros share one cgroup tree.** A second `user@1000.service` fails with "Device or resource busy", because the Podman machine's user is 1000. The dev distro's own `user@1000` has been failing for the same reason, which is why it reports "degraded". `deploy` is uid 2000.
  - WSL idle-stops a distro about 15 s after its last `wsl.exe` session, even with services running.
  - `podman-restart` ignores `unless-stopped`.
  - Ansible ignores `ansible.cfg` in world-writable directories, which includes `/mnt/c`.
  - `wsl.exe -- cmd` runs the command through a shell; use `--exec`.
- **Verification on the host:**
  - A fresh apply works; a second run and `--check --diff` both report `changed=0`.
  - A cold restart is healthy in 15 s without manual steps.
  - Interop survives terminate and idle-stop.
  - sshd refuses root.
  - Lint is clean at the `production` profile.
  - Eight deliberate breakages are caught by the guard tests.

## 2026-10-15 - IaC Phase 0: decisions recorded (groupscout-site-6ah.1)

### OpenTofu + Ansible + Docker Compose, Coolify dropped, host and ingress still open

- **What:**
  - Every IaC decision now has an outcome in [INFRASTRUCTURE_AS_CODE.md](./planning/INFRASTRUCTURE_AS_CODE.md) §5. The owner chose OpenTofu (D2), Ansible (D3) and Docker Engine + Compose (D4) for the server, and dropped Coolify from the IaC path (D6).
  - SOPS + age (D7), `deploy/` in the backend repo (D8), Ollama off by default in production (D10) and n8n workflows as code (D11) are recorded as adopted in the phases that built them. The state bucket (D9) follows OpenTofu.
  - The production host (D1) and ingress (D5) are deferred, together with the domain and access-list questions, to `groupscout-site-6ah.17`, which now blocks Phases 5 and 6, and through them 7 and 8.
- **Where:** plan §5, the Phase 0 section and §10; `COOLIFY.md` and `DEPLOYMENT_OPTIONS.md` mark Coolify as historical; `WHERE_TO_START.md`.
- **Why:** Phase 0 gated every server-side phase. Recording the settled choices lets Phases 5–8 start as soon as the host is picked.
- **Until D1 is decided:** production stays on the Windows PC. The Phase 9 alerts and the Phase 10 autostart cover it.

## 2026-10-15 - IaC Phase 10: Windows workstation as code (groupscout-site-6ah.11)

### The home PC's Podman autostart is now code, and a new PC needs two commands

- **What:**
  - Backend `deploy/windows/`:
    - `podman-autostart.ps1` starts the Podman machine, waits for Postgres to be healthy, then starts the app, n8n, Ollama and now the monitoring containers. It writes a log.
    - `register-autostart.ps1` installs that script and creates or updates the `PodmanMachineAutostart` task.
    - `configuration.dsc.yaml` lets `winget configure` install the toolchain.
    - `setup-dev.ps1` sets up the machine, `.env`, the autostart task and the stack.
  - The home PC's task now runs the versioned script.
- **Where:**
  - Backend PR #16 (`task/iac-phase10-workstation`, `db7ac80`), with `internal/smoke/windows_test.go`.
  - Docs: [PODMAN_MIGRATION.md](./guides/PODMAN_MIGRATION.md#machine-autostart-on-windows), the IaC plan, MONITORING.md and WHERE_TO_START.md.
- **Why:**
  - The autostart that keeps the cadence alive after a reboot existed only as a hand-made script, with no log and no record of how it was registered.
  - It didn't start Grafana or Prometheus, which the Phase 9 alerts need.
- **Gotchas:**
  - Windows PowerShell 5.1 turns stderr from a redirected native command into a terminating error under `$ErrorActionPreference = 'Stop'`, and podman logs progress to stderr. The scripts check `$LASTEXITCODE` instead.
  - PowerShell 5.1 reads a `.ps1` without a BOM as ANSI, so the scripts are ASCII only, and a guard test enforces it.
  - `groupscout_alertd` has never run under Podman. A plain `compose up` would start it and post to Slack (`groupscout-site-q74`).
- **Verification:**
  - `winget configure validate` and `test` run.
  - Registration was rehearsed on a throwaway task (create, idempotent update, run with result 0, remove) before the real task was switched and run with result 0.
  - `setup-dev.ps1` ran with `-WhatIf`, then with `-SkipStack` twice.
  - CI passed on PR #16.
  - The full fresh-machine run isn't verified: it can't run here without disturbing the live stack.

## 2026-10-15 - IaC Phase 9: monitoring as code (groupscout-site-6ah.10)

### A missed lead cadence now raises an alert by itself

- **What:**
  - **Heartbeat.** After each cadence run, the API pings `CADENCE_HEARTBEAT_URL`, a Healthchecks.io dead man's switch: success, or `/fail` on error. The check is defined in `deploy/config/healthchecks/checks.json` (Sun/Tue/Thu 18:00 Vancouver, 45 minutes' grace) and applied with `make monitors-apply`.
  - **Metrics.** New pipeline, collector, lead and cadence metrics, including a schedule-aware `groupscout_cadence_overdue`. The last run and newest lead are seeded from Postgres at startup.
  - **Grafana alerts.** Five rules are provisioned as code (API down, cadence missed, collector failed, no new leads in 14 days, restart loop), sending to a new `OPS_SLACK_WEBHOOK_URL` and never the lead channel.
- **Where:**
  - Backend PR #15 (`task/iac-phase9-monitoring`, `31e11db`): `internal/cadence`, `internal/heartbeat`, `internal/storage/activity.go`, `cmd/server/monitoring.go`, the enricher's `OnCollectorRun` hook, `deploy/config/grafana/provisioning/alerting/`, `deploy/config/healthchecks/`, `deploy/scripts/monitors.sh`, the Makefile, Compose, `.env.example`, `internal/smoke/monitoring_test.go` and the CI image check.
  - Docs: new [MONITORING.md](./guides/MONITORING.md). The IaC plan (Phase 9 and Appendix A), `SECRETS.md`, `DOCKER.md`, `N8N_GUIDE.md` and `WHERE_TO_START.md` are updated.
- **Why:**
  - In July 2026 the Podman move silently stopped lead deliveries for weeks, because nothing expected the cadence to run.
  - A check outside the stack catches n8n, the API, Podman or the PC being down, which an in-stack check can't.
- **Gotchas:**
  - The Alpine runtime image has no time zone database, so `America/Vancouver` used to fall back to UTC inside the container. The binary now embeds `time/tzdata`.
  - Grafana 13's Slack integration needs the webhook to answer exactly `ok`. Otherwise it treats the firing notice as failed and never sends "resolved".
  - Grafana 13 moved the receiver test endpoint to `/apis/notifications.alerting.grafana.app/v1beta1/namespaces/default/receivers/<uid>/test`.
  - While checking the Compose wiring, `docker-compose config` against the live `.env` printed the lead-channel Slack webhook URL into the session output. Render config with key names only.
  - The external `/health` uptime check (Phase 6) and the Postgres disk alert (Phase 5) are deferred.
- **Verification:**
  - In a simulation on an isolated Podman network (Phase 9 image, seeded Postgres, Prometheus, Grafana 13.2.4, mock Slack and Healthchecks):
    - A missed slot fired "lead cadence missed".
    - A cadence run sent the success ping, and Grafana sent RESOLVED.
    - A run with the database down sent `/fail`.
    - Stopping the API fired "API down" after 5 minutes.
  - `monitors-apply` against a mock Healthchecks API creates the check, then updates it in place.
  - Live: the API seeded the last run (Tue 18:00:19) and reports overdue 0, and the live Grafana evaluates all five rules healthy.
  - CI passed on PR #15, including the gauge check inside the built image.

## 2026-10-15 - IaC Phase 4: CI, GHCR images and Renovate (groupscout-site-6ah.5)

### Every PR is tested, and every `main` commit gets an image

- **What:**
  - Backend `ci.yml` runs on PRs and on `main`:
    - `go`: gofmt, vet, unit tests and the eval gate.
    - `integration`: the integration suites against a throwaway pgvector service container, with `-p 1`.
    - `compose`: `make compose-check`.
    - `image`: builds the image, starts it with the prod overlay, checks that `/health` reports the database OK and the commit's SHA, then runs grype `--only-fixed --fail-on critical`.
  - On `main`, `image` pushes `ghcr.io/alvindcastro/groupscout:<sha>` and `:main`.
  - The UI gets the same `ci.yml`, plus a gitleaks `secret-scan.yml`.
  - `renovate.json` in both repos proposes weekly grouped updates, with digest pinning and no automerge.
- **Where:**
  - Backend PR #14, squash-merged to `main` as `4ec5252` (`.github/workflows/ci.yml`, `renovate.json`, `internal/smoke/ci_test.go`).
  - UI PR #1, merged into `task/production-ui-compose` as `758fc56`.
  - Docs: new [CI.md](./guides/CI.md). The IaC plan, `TESTING.md` (throwaway test database recipe), `SECRETS.md`, `DOCKER.md`, frontend `testing.md`, `docker-runtime-matrix.md` and the frontend CHANGELOG are updated.
- **Why:**
  - Nothing ran tests on PRs, and the `cmd/server/main.go` Dockerfile break shows a broken image could go unnoticed for weeks.
  - Phase 7 deploys need an image per commit.
  - Pinned versions were drifting with no update process.
- **Gotchas:**
  - Claude Code's auto-mode guard blocks the agent from merging a PR without review, so the owner merged both PRs. Branch protection and the Renovate app are still owner steps (`groupscout-site-6ah.14`). The backend GHCR package came out public with no extra step.
  - UI images publish only once `task/production-ui-compose` reaches UI `main`.
  - The UI's `node:22.23.3-bookworm-slim` base had 5 fixable critical `perl-base` CVEs, so the UI moved to `trixie-slim`.
  - The backend has 6 fixable High findings (`x/net`, `x/text`, Alpine `zlib`) for Renovate to pick up. Bundled npm in the UI image is `groupscout-site-6ah.15`.
  - Grype rather than Trivy, because Trivy's tags were hijacked in 2026.
  - Renovate rules match by datasource, so the CI Postgres service image updates in the same PR as its Compose copy.
- **Verification:**
  - Every job passed on both PRs. The backend `image` job's `/health` returned the full commit SHA with the database OK.
  - The first `main` run (`4ec5252`) published `ghcr.io/alvindcastro/groupscout:<sha>` and `:main`. The package is public, and an anonymous `podman pull` run against a throwaway Postgres reported that SHA from `/health`.
  - Locally:
    - The unit gates pass in a clean clone with no `.env`.
    - All 60 integration tests pass against a throwaway pgvector container.
    - `actionlint` 1.7.12 and `renovate-config-validator --strict` are clean.
    - `renovate --dry-run=lookup` shows the intended PR grouping.
    - Deliberate breakage confirmed every guard check fires (nine backend, six UI).

## 2026-10-14 - IaC Phase 3: secrets as code (groupscout-site-6ah.4, groupscout-site-482)

### The live `.env` is now rendered from an encrypted file in git

- **What:**
  - The live environment is SOPS-encrypted to an age key in `deploy/secrets/prod.sops.env`. `make secrets-render` writes `.env`, and `make secrets-edit` changes values.
  - `make secrets-diff` names drifted keys, `make secrets-updatekeys` re-encrypts after recipient changes, and `make secrets-scan` runs gitleaks plus tracked-file checks.
  - A `secret-scan` GitHub Actions workflow runs that scan on every push.
  - The Postgres role password, Grafana admin password and `API_TOKEN` were rotated on the live stack. `N8N_ENCRYPTION_KEY` was captured from the n8n volume.
  - The server no longer logs the database password (`groupscout-site-482`).
- **Where:**
  - Backend `main`: `1d85f35` (log redaction) and `a9f8323`. The latter covers `.sops.yaml`, `deploy/secrets/prod.sops.env`, `deploy/scripts/secrets.sh`, the `Makefile`, `.github/workflows/secret-scan.yml`, `.gitleaksignore` and `internal/smoke/secrets_test.go`.
  - Docs: new [SECRETS.md](./guides/SECRETS.md). `SETUP.md`, `DOCKER.md`, `TESTING.md`, frontend `testing.md`, the IaC plan (D7 = SOPS + age, Appendix A) and `WHERE_TO_START.md` were updated.
- **Why:**
  - The live secrets existed only in an untracked `.env`, and the Postgres and Grafana passwords were still dev defaults.
  - Nothing scanned commits for leaks, and all three repos are public.
- **Gotchas:**
  - sops' dotenv store encrypts comments and drops blank lines.
  - Postgres and Grafana read their passwords only on first volume init, so rotation needs `ALTER ROLE` and `grafana cli admin reset-admin-password --password-from-stdin`.
  - Claude Code's auto-mode guard blocks the agent from writing real secrets even with chat approval, so the owner ran the build and rotate scripts.
  - The documented integration-test URL pointed at the live database, and the tests delete leads (`groupscout-site-sfi`, P1). The docs now warn about it.
- **Verification:**
  - The tooling was rehearsed against fake data and a throwaway key.
  - On the live stack:
    - `/health` reports the database OK, and the data is intact (136 leads).
    - The API returns 400 with the new token and 401 without one.
    - n8n is healthy with the cadence still active, and its calls to the API pass.
    - Grafana accepts the new password and rejects `admin:admin`.
    - The old Postgres password fails.
  - A fresh GitHub clone plus the age key rendered a byte-identical `.env`.
  - `go test ./...`, `make secrets-scan` and `make compose-check` all pass, and CI's `secret-scan` is green.

---

## 2026-10-14 - IaC Phase 2: app config as code (groupscout-site-6ah.3)

### n8n workflows, Prometheus, Grafana and Alloy now come from git

- **What:**
  - n8n starts through `deploy/config/n8n/bootstrap.sh`, which imports and publishes tracked workflows that are missing or changed (sha256 kept in the volume) before the server starts. An empty `n8n_data` volume now recovers by itself; this was the July Podman incident.
  - Prometheus scrapes `groupscout:8080/metrics`.
  - Grafana provisions its datasources and a GroupScout Overview dashboard.
  - Grafana Alloy replaces Promtail and ships logs through the Docker API socket, which also works on Podman.
- **Where:**
  - Backend `main` `cff8062`: `deploy/config/{n8n,prometheus,grafana,alloy}`, `docker-compose.yml`, `.gitattributes` (LF for `*.sh` and `deploy/**`), `internal/smoke/app_config_test.go`.
  - Docs: the workflow runbook was rewritten. `DOCKER.md`, `PODMAN_MIGRATION.md`, `N8N_GUIDE.md`, `SETUP.md`, `TESTING.md`, `COOLIFY.md`, `HOME_DEPLOY.md`, `DEPLOYMENT_OPTIONS.md` and the IaC plan were updated.
  - The coordination-repo copy of the cadence JSON was removed. The backend repo's `deploy/config/n8n/workflows/` is now canonical.
- **Why:** an empty n8n volume had silently stopped the cadence, Prometheus scraped nothing, Grafana was unprovisioned, and Promtail never worked on Podman.
- **Gotchas found:**
  - n8n 2.43.5 rejects `import:workflow --activeState=fromJson` outside queue/multi-main mode.
  - Re-importing over an active workflow fails, because the CLI user may not deactivate it, so the bootstrap unpublishes first. The old manual "import, publish, restart" runbook no longer works on 2.43.
  - The app's `evalops_*` counters are never registered, so only runtime and Ollama metrics exist. That stays in `groupscout-site-yyj`.
- **Verification:**
  - Five bootstrap scenarios passed on a throwaway volume, followed by a live first boot (import) and a restart (`unchanged`). The cadence stayed active.
  - The Prometheus target is `up`, all non-Ollama dashboard queries return data, Loki holds labelled logs for every container, and Grafana's datasource health checks report OK.
  - `go test ./...` passed (17 packages).

---

## 2026-10-14 - Infrastructure as Code plan and Phase 1 Compose/image hardening (groupscout-site-6ah, groupscout-site-6ah.2)

### IaC plan tracked in Beads

- **What:** Added the Infrastructure as Code plan and tracked it as Beads epic `groupscout-site-6ah`, with one child issue per phase. Phase 1 hardens the existing Compose stack and images without new tools.
- **Where:** Plan: `backend/docs/planning/INFRASTRUCTURE_AS_CODE.md`. Code: merged to backend `main` (`10fab45`); the UI change was fast-forwarded onto `task/production-ui-compose` (`5a26117`).
- **Why:** Recent incidents shared one cause: the running system drifted from git without anyone noticing. Examples: the Dockerfile built only `main.go`, the Podman switch emptied the n8n volume, the autostart task was hand-made, and every image used `:latest`.

### Phase 1 runtime changes

- **Compose layout:**
  - `docker-compose.yml` is the base: it builds locally, stamps `GROUPSCOUT_VERSION`, and publishes no host ports.
  - `docker-compose.override.yml` holds the dev host ports and is auto-loaded only when no `-f` flag is given.
  - `deploy/compose/compose.prod.yml` is the production overlay: registry image by tag, `build: !reset`, required secrets, `127.0.0.1` ports.
- **Profiles:** Ollama is in `llm` and Prometheus/Grafana/Loki/Promtail are in `obs`. `make docker-up` starts both. Plain `docker compose up` needs `COMPOSE_PROFILES` in `.env`.
- **Pins:**
  - n8n `2.43.5`
  - Grafana `13.2.4`
  - Prometheus `v3.15.0`
  - Loki `3.7.8`
  - Promtail `3.6.11`
  - Ollama `0.40.4`
  - pgvector `0.8.7-pg17-bookworm`
  - `golang:1.26.9-alpine3.24`
  - `alpine:3.24.2`
  - UI `node:22.23.3-bookworm-slim`
- **Secrets and config:** `POSTGRES_PASSWORD`, `N8N_ENCRYPTION_KEY` and `GRAFANA_ADMIN_PASSWORD` come from `.env`, with dev defaults that match existing volumes. `alertd` receives only its 6 variables instead of `env_file: .env`. The unused `SENDGRID_API_KEY` passthrough was removed.
- **Health:** healthchecks for `groupscout`, `alertd` (new `/health`) and `n8n`; json-file log rotation on every service. `/health` reports `version`, the image's git SHA.
- **Images:** the backend runs as uid 10001 with OCI labels, and `alertd` is built as a package. The new `.dockerignore` keeps `.env` and `server.exe` out of the build context. The UI production image starts from a clean pinned base and runs as `node`.
- **Makefile:** `COMPOSE`/`COMPOSE_PROFILES` variables, `docker-up --build`, a `compose-check` target, and the `run`/`run-once`/`ollama-push` targets now run `go run ./cmd/server`; they had stopped compiling.
- **Docs:** updated `DOCKER.md`, `PODMAN_MIGRATION.md`, `SETUP.md`, `TROUBLESHOOTING.md`, `OLLAMA_SETUP.md`, `ALERTD_SETUP.md`, `N8N_GUIDE.md`, `COOLIFY.md`, `HOME_DEPLOY.md`, `POSTGRES_QUERIES.md`, `TESTING.md`, `DEVELOPER.md`, the backend README, the UI E2E runbook, the planning indexes, and the frontend runtime docs.
  - Multi-file `-f docker-compose.yml -f compose.dev.yml` commands now also list `docker-compose.override.yml`. Without it, `up` recreates the backend without its host ports.
  - One-off `n8nio/n8n:latest` commands now use the pinned version, so they can't migrate the volume forward.
  - The GCP Terraform Part D plan is marked superseded.
- **Verification:**
  - `go vet ./...`, `go test ./...` (including the new `internal/smoke/compose_hardening_test.go`) and `make eval-gate` pass.
  - Compose v5.6.0 `config` renders all dev profile sets plus prod, and prod rejects missing secrets.
  - The UI suite has 146 passing, 0 failing and 1 skipped. Its D5 docs regex was updated under `groupscout-site-7t7`.
  - Verified on Podman 5.8.4 the same day, after backups. All running services were healthy, `/health` reported the branch SHA, Postgres data and the cadence workflow were intact after the n8n 2.28.4 → 2.43.5 upgrade, and the UI production smoke passed. Details are in `groupscout-site-6ah.2`.
  - `2b6b55b` on backend `main` marks `scripts/*.sh` executable in git. The Windows checkout's `core.fileMode=false` had stored them as `100644`, which broke `TestSmokeScriptIsExecutable` on Linux checkouts.

---

## 2026-07-07 - Lead email recipient and normal trigger behavior documented (groupscout-site-lil)

### Digest-first and normal `/run` expectations captured

- **What:** Documented that live lead email copies should currently go to `alvin.dcastro@gmail.com` only until the Resend sending domain is verified, and clarified why a normal `/run` can return zero notifications after the cadence already notified the day's only lead.
- **Where:** Updated `backend/docs/API_CONFIG.md`, `backend/docs/guides/N8N_GUIDE.md`, `SETUP.md`, `TESTING.md`, and `TROUBLESHOOTING.md`.
- **Why:** Resend rejects non-owner recipients when using the onboarding sender, while Slack delivery still succeeds. Operators also need to distinguish a genuine empty normal run from a failed trigger.
- **Verification:** On July 7, 2026, `/digest?to=alvin.dcastro@gmail.com` succeeded with 7 digest leads, and a later normal `/run` returned `new_leads:0` / `notified_leads:0` because the single lead created that day was already `notified`.

---

## 2026-07-07 - Cadence timing update runbook refreshed (groupscout-site-umy)

### Timing changes and immediate trigger path documented

- **What:** Updated the cadence workflow docs to explain how to change `triggerAtDay` / `triggerAtHour` / `triggerAtMinute`, switched live activation guidance to `n8n publish:workflow`, and documented the preferred immediate-run path.
- **Where:** Coordination workflow runbook — `backend/docs/workflows/n8n/README.md`; operator and setup guides — `backend/docs/guides/N8N_GUIDE.md`, `SETUP.md`, `TESTING.md`, `TROUBLESHOOTING.md`, and `PODMAN_MIGRATION.md`.
- **Why:** Operators need a reproducible timing-change procedure, and the older docs still pointed at deprecated `update:workflow` activation plus an unreliable local CLI execute path.
- **How:** Added the timing-edit/import/publish/restart/verify loop, noted that import deactivates the workflow, and directed immediate manual runs to the n8n UI test path.
- **Verification:** On July 7, 2026, a live host `POST /run` call using the cadence payload returned `delivery_status:"sent"` with `notified_leads:1`, confirming Slack delivery after the schedule update.

---

## 2026-06-26 - Podman migration runbook added

### Container runtime migration path documented

- **What:** Added a canonical Podman migration runbook and linked it from active backend, frontend, coordination, and deployment docs.
- **Where:** Added `backend/docs/guides/PODMAN_MIGRATION.md`; updated backend Docker/setup/n8n/readme docs, UI Docker/runtime docs, and backend UI E2E/deployment planning notes.
- **Why:** The existing runbooks assumed Docker Desktop, Docker Compose, Docker socket mounts, `host.docker.internal`, and Docker network naming. Podman migration needs explicit smoke gates, caveats, and rollback before commands are treated as interchangeable.
- **How:** Kept Docker Compose as the known-good baseline, documented `COMPOSE`/`CONTAINER_CLI` variables, service-oriented Compose commands, Podman host alias guidance, Promtail/Traefik/GPU caveats, volume rollback warnings, and the backend plus UI smoke sequence.
- **Verification:** Markdown-only update; link/search checks should confirm the new runbook is referenced from active docs.

---

## 2026-06-26 - Cadence no-lead Slack message refreshed (groupscout-site-h7h)

### No-lead cadence notice uses backend message text

- **What:** The n8n no-lead branch now posts the backend's human-readable cadence `message` instead of the old diagnostic text with `run_ok`, `no_lead`, and HTTP status flags.
- **Where:** Coordination workflow asset — `backend/docs/workflows/n8n/sunday-wednesday-lead-cadence.json`; workflow runbook — `backend/docs/workflows/n8n/README.md`.
- **Why:** The live Slack notice was outdated and operator-hostile even though the backend already returns a ready-to-post no-lead summary.
- **How:** The run classifier preserves `parsed.message`, and the no-lead Slack body uses that value with a clean fallback sentence.
- **Verification:** JSON syntax check and workflow export grep should show `message` in the classifier before importing to live n8n.

---

## 2026-06-24 - Cadence sends all eligible leads (groupscout-site-c6x)

### Scheduled cadence no longer caps delivery at one lead

- **What:** The daily except Saturday n8n cadence now requests `delivery_mode: "all_eligible"` and the backend cadence path sends every eligible lead candidate in one Slack/email batch, not just the top lead.
- **Where:** Backend source repo — `cmd/server/pipeline.go`, `cmd/server/delivery_test.go`, `cmd/server/main.go`, `api/swagger.yaml`. Coordination docs/workflow — `backend/docs/workflows/n8n/sunday-wednesday-lead-cadence.json`, `backend/docs/workflows/n8n/README.md`, `backend/docs/guides/N8N_GUIDE.md`, `backend/docs/API_CONFIG.md`.
- **Why:** Operators want the scheduled cadence to fan out multiple leads when multiple leads are available, while preserving cadence idempotency and backlog duplicate protection.
- **How:** The backend records a root `lead_deliveries` row for the cadence key and one per-lead `lead_deliveries` row using `<cadence-key>:<lead-id>`, so retries skip the cadence and future cadence runs exclude already-delivered backlog leads.
- **Verification:** Focused backend tests cover sending multiple candidates and excluding them from the next cadence run.

---

## 2026-06-17 - Lead cadence changed to daily except Saturday (groupscout-site-bdo)

### n8n cadence now runs every day except Saturday at 9 AM

- **What:** The live n8n cadence workflow (`groupscout-sunday-wednesday-lead-cadence`) ran only Sunday and Wednesday at 09:00 `America/Vancouver`. It now runs every day except Saturday at 09:00 (`triggerAtDay: [0,1,2,3,4,5]`, omitting Saturday=6).
- **Where:** Live n8n container (`groupscout_n8n`) — schedule trigger updated via `n8n import:workflow` + reactivation + restart. Tracked importable asset `backend/docs/workflows/n8n/sunday-wednesday-lead-cadence.json`. Docs: `guides/N8N_GUIDE.md` (§6, §7, validation, intro), `workflows/n8n/README.md`, `DEVELOPER.md`, `guides/HOME_DEPLOY.md`.
- **Why:** Operator wanted a daily lead each weekday/Sunday morning rather than only twice a week, with Saturday left off.
- **How:** Changed the schedule node's `triggerAtDay` from `[0,3]` to `[0,1,2,3,4,5]`; renamed the node to **Schedule Daily Except Saturday** and the workflow display name to **GroupScout Daily Lead Cadence (except Saturday)**. The workflow id and asset filename (`groupscout-sunday-wednesday-lead-cadence`) are intentionally retained so existing references and the sub-workflow caller keep resolving. Guaranteed one-lead delivery, cadence-key idempotency, and the daily-dynamic cadence key (`lead-cadence:YYYY-MM-DD:<weekday>`) are unchanged.
- **Verification:** Live export confirms `active: true`, node `Schedule Daily Except Saturday`, `triggerAtDay: [0,1,2,3,4,5]`, hour 9, minute 0 after container restart.

---

## 2026-06-17 - Email lead delivery alongside Slack

### Mirror every Slack lead delivery to email

- **What:** Every Slack lead delivery now also sends an email copy. Applies to both the guaranteed Sunday/Wednesday cadence (one lead) and manual multi-lead `/run` (all new leads).
- **Where:** Backend source repo — `internal/leadnotify/email.go` (new `SendLeads`, configurable `From`, shared `post` helper), `cmd/server/pipeline.go` (both delivery paths), `config/config.go` (`LEAD_NOTIFY_EMAILS`, `EMAIL_FROM`), `docker-compose.yml`.
- **Why:** Operators wanted an inbox copy of delivered leads, not just Slack. Recipients are a dynamic comma-separated list so more addresses can be added without code changes.
- **How:** Reused the existing Resend integration. Email is best-effort — failures log a warning but never block the Slack send or the lead status update, since Slack remains the delivery source of truth. `RESEND_API_KEY` was in `.env` but never passed into the container, so digest email was also silently broken; compose now forwards it. `EMAIL_FROM` defaults to `onboarding@resend.dev`, which sends without domain verification but only to the Resend account owner — emailing other recipients (`groupscout-site-<id>`) requires verifying a domain and setting `EMAIL_FROM` to e.g. `alerts@groupscout.ai`.
- **Verification:** A guaranteed `/run` delivered to Slack and emailed the lead to `alvin.dcastro@gmail.com` (confirmed via `emailed guaranteed lead` log and Resend message ID).

---

## 2026-06-17 - Lead cadence gap diagnosis and fixes

### Three gaps diagnosed from Wednesday cadence no-lead event

**What happened**: n8n fired the Wednesday cadence at 09:00 PDT; backend returned `run_ok=true, no_lead=true`. Investigation via container logs and n8n SQLite DB revealed three independent root causes.

#### VCC URL source drift (`docker-compose.yml`)
- **What:** Changed `VCC_URL` from `/events/calendar` (404) to `/events` (200 OK).
- **Where:** `docker-compose.yml` in the backend source repo.
- **Why:** The env override pointed to a URL path that no longer exists on the VCC site. The default fallback in code (`/events`) works, but the docker-compose override took precedence.
- **Follow-up:** `groupscout-site-8bp` — verify the CSS selectors in `vcc.go` still match the current `/events` page structure.

#### creativebc html5 parse fallback (`internal/collector/events/creativebc.go`)
- **What:** Added a fallback to walk from the document root when `findNodeByID("inProductionList")` returns nil.
- **Where:** `parseCreativeBCHTML` in `creativebc.go`.
- **Why:** Go's html5 parser restructures pages with invalid table nesting (unclosed `<div>` inside `<td>`) — it hoists elements out of their parent, making the `inProductionList` div unfindable by ID walk even though it exists in the raw HTML. The live page has 26 productions; the parser was returning zero.
- **How:** If `findNodeByID` fails, set `listDiv = doc` and walk the full tree. The existing "no productions found" guard handles truly empty pages.

#### Cadence guaranteed delivery fallback (`cmd/server/main.go`)
- **What:** Backend `/run` now treats any request that includes `cadence_key` or `schedule_key` as a guaranteed-delivery run (`GuaranteeOneLead=true`).
- **Where:** Handler in `main.go`.
- **Why:** The n8n cadence workflow DB has `guarantee_one_lead: true` in the request body, but Go silently ignores an unparseable body (`_ = json.Decode(...)`) — if n8n's expression `$node['Build Cadence Key'].json.cadence_key` fails to resolve, the body becomes invalid JSON and the backend defaults to `GuaranteeOneLead=false`. The non-guaranteed path only delivers freshly-scored `new` leads, so when every collector scores 0 on a given day, nothing is delivered even though there are eligible notified backlog leads. The `ListDeliveryCandidates` query correctly resurfaces `notified` leads not yet in `lead_deliveries`.
- **Context:** The n8n `groupscout-site-ar1` change (2026-05-25) intentionally switched the cadence back to `{}` for "multi-lead fan-out," but the DB workflow at inspection time still had `guarantee_one_lead: true`. This defensive backend guard means the cadence always uses guaranteed delivery when a schedule key is present, regardless of what the body contains.

---

## 2026-06-11 - Source README polish and empty directory cleanup

### groupscout-site-aws - Polish source READMEs and remove empty doc directories

- **What:** Expanded the backend and frontend source READMEs into developer-friendly landing pages and removed empty `.agents`/`.codex` directories left after markdown consolidation.
- **Where:** Source repos `/mnt/c/Users/alvin/GolandProjects/groupscout` and `/mnt/c/Users/alvin/WebstormProjects/groupscout-ui`.
- **Why:** The source repos were README-only after consolidation, but the READMEs needed enough local context for day-to-day development and the frontend Dockerfile still referenced removed markdown paths.
- **How:** Added quick starts, common commands, runtime notes, docs links, and source-repo documentation policy; removed stale Dockerfile doc copies; updated UI tests to use centralized docs when mounted and skip doc-only assertions in isolated containers.

---

## 2026-06-11 - Source repo markdown consolidation

### groupscout-site-jnc - Consolidate source repo markdown into coordination docs

- **What:** Verified backend and frontend source markdown has centralized copies in this docs repo, then reduced the source repos to README-only markdown pointers.
- **Where:** Source repos `/mnt/c/Users/alvin/GolandProjects/groupscout` and `/mnt/c/Users/alvin/WebstormProjects/groupscout-ui`; coordination docs remain under `backend/` and `frontend/`.
- **Why:** Long-lived markdown now belongs in this coordination docs repository, while implementation repos should stay focused on source, tests, runtime files, and a minimal README pointer.
- **How:** Ran parallel inventories for backend, frontend, and coordinator docs; left source `README.md` files pointing to centralized docs; removed tracked non-README markdown from the source repos.

---

## 2026-06-10 - Documentation not-done and upgrade review

### groupscout-site-0d6 - Review unfinished documentation tasks and upgrade plan

- **What:** Added a dated not-done and upgrade snapshot, reconciled live Beads follow-up references, and narrowed stale current-source claims in backend/frontend docs.
- **Where:** `backend/docs/planning/NOT_DONE_AND_UPGRADES.md`, roadmap/phase docs, backend/admin/EvalOps runbooks, frontend testing/status docs, and top-level README navigation.
- **Why:** Open work and upgrade recommendations were spread across roadmap checkboxes, historical implementation logs, and current checkout reconciliation notes.
- **How:** Ran parallel documentation reviewers for Beads, backend docs, and frontend docs; grouped unfinished work by theme; linked active issue IDs; and marked planned or branch-history commands that are not runnable in the inspected source snapshots.

---

## 2026-05-25 - Missed task markdown reconciliation

### groupscout-site-ar1 - Restore n8n cadence to normal multi-lead run

- **What:** Changed the tracked Sunday/Wednesday n8n cadence workflow from the optional exactly-one backend delivery body back to normal empty-body `/run`.
- **Where:** `backend/docs/workflows/n8n/sunday-wednesday-lead-cadence.json` plus n8n runbooks and deployment docs.
- **Why:** The live workflow was working, but it intentionally sent only one lead because it posted `guarantee_one_lead:true` and `delivery_mode:"exactly_one"`; operators now want scheduled n8n runs to match command-line `--run-once` multi-lead Slack fan-out.
- **How:** Kept health preflight, cadence duplicate guard, and ops Slack branches, but changed the `/run` body to `{}` and result classification to use `notified_leads`/`new_leads`.

### groupscout-site-bv7 - Update build log for n8n verification docs

- **What:** Updated the historical build log to reflect the current n8n cadence send path and local recovery runbooks.
- **Where:** `backend/docs/prompts/groupscout-build-log.md` and this changelog.
- **When:** 2026-05-25.
- **Why:** The build log still described n8n as a plain twice-weekly `/run` scheduler and did not mention active workflow verification, guaranteed cadence payloads, or local sign-in recovery.
- **How:** Added the n8n cadence runbook update, changed the current-state trigger description to the guaranteed Sunday/Wednesday cadence, and clarified n8n's operational role in the Docker stack.

---

### groupscout-site-uod - Document n8n local access and cadence verification

- **What:** Added operator and developer runbooks for local n8n access, password recovery, UI verification, and cadence smoke checks.
- **Where:** Centralized setup, Docker, n8n, testing, troubleshooting, developer, workflow, and changelog docs.
- **When:** 2026-05-25.
- **Why:** Operators need to verify the n8n workflow visually and recover local sign-in without deleting workflows or credentials.
- **How:** Documented the stopped-container `user-management:reset` path, SQLite owner recovery fallback, safe env checks, UI graph expectations, active-schedule verification, and guaranteed `/run` body assertions.

---

### groupscout-site-1t9 - Enable Sunday Wednesday n8n cadence

- **What:** Wired the Compose n8n service to the GroupScout API and Slack environment variables, re-imported the corrected cadence workflow body, then activated the Sunday/Wednesday cadence workflow in the live n8n container.
- **Where:** Backend `docker-compose.yml`, live `groupscout_n8n`, and centralized n8n setup/troubleshooting docs.
- **When:** 2026-05-25.
- **Why:** The workflow schedule was correct, but it could not reliably send while inactive, missing the env values used by `$env.*` expressions, and running a stale plain `/run` body.
- **How:** Recreated n8n with `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`, `GROUPSCOUT_API_BASE_URL`, `GROUPSCOUT_API_TOKEN`, and `GROUPSCOUT_OPS_SLACK_WEBHOOK_URL`; re-imported the tracked workflow; verified backend health, secret-safe env presence, live `active:true`, Sunday/Wednesday 09:00 `America/Vancouver` schedule fields, and `guarantee_one_lead`/`delivery_mode`/`idempotency_key` body fields.

---

### groupscout-site-9fy - Audit backend markdown for missed task drift

- **What:** Reconciled backend markdown that still presented planned contact enrichment, health/OpenAPI follow-ups, and older strategic checklists as live or unowned work.
- **Where:** Backend architecture/data-flow docs, roadmap and phase planning docs, UI API endpoint notes, AI/Ollama planning docs, and this changelog.
- **When:** 2026-05-25.
- **Why:** The checked backend source and centralized docs contradicted each other around Hunter.io contact enrichment, smoke-artifact branch history, health OpenAPI drift, and unchecked follow-up ownership.
- **How:** Cross-checked existing open Beads, current backend source filenames, and backend markdown references; added factual source-snapshot caveats and existing bead IDs without changing source code or closing work.

---

### groupscout-site-cw2 - Review MD files for missed task drift

- **What:** Updated markdown task state around the completed `/ingest` work, live missed-task follow-ups, and UI-planning endpoint inventories.
- **Where:** Centralized backend README, roadmap/phase/future-integration docs, UI API planning docs, and the legacy Phase 25 prompt archive.
- **When:** 2026-05-25.
- **Why:** The docs still had stale planned-language for raw single-item enrichment and omitted the remaining Postgres FK follow-up from the live missed-task list.
- **How:** Cross-checked Beads and parallel agent findings, then aligned endpoint tables, Phase 26 labels, and handoff notes with `groupscout-site-b25` complete and `groupscout-site-wda` open.

---

## 2026-05-25 - Guaranteed lead cadence

### groupscout-site-fuc - Guaranteed Sunday/Wednesday one-lead delivery

- **What:** Added backend delivery semantics for exactly one eligible cadence lead.
- **Where:** Backend delivery log, run lock, fallback selector, and `/run` JSON result behavior; centralized setup, n8n, testing, troubleshooting, and API docs.
- **When:** 2026-05-25.
- **Why:** The Sunday/Wednesday operator prompt needs a dependable single lead without duplicate Slack sends on retries.
- **How:** Documented `lead_deliveries`, `delivery_locks`, cadence/idempotency keys, `delivery_status` outcomes, and backlog fallback behavior.

### groupscout-site-yfl - Importable Sunday/Wednesday n8n workflow

- **What:** Added the importable n8n workflow asset and Docker import smoke notes for the guaranteed cadence.
- **Where:** `backend/docs/workflows/n8n/sunday-wednesday-lead-cadence.json`, workflow README, and setup/runbook docs.
- **When:** 2026-05-25.
- **Why:** Operators need the Sunday/Wednesday workflow to be reproducible rather than recreated by hand.
- **How:** Captured the schedule, health preflight, guaranteed `/run` request, cadence idempotency key, retry behavior, and ops Slack no-leads/failure branch.

---

## 2026-05-25 - Event-driven ingest endpoint

### groupscout-site-b25 - Implement event-driven ingest endpoint

- **What:** Added a backend `POST /ingest` path for one raw project/event payload plus `EnrichOne()` on the enrichment pipeline.
- **Where:** Backend source branch `task/event-driven-ingest`; centralized backend API, n8n, roadmap, and setup docs.
- **When:** 2026-05-25.
- **Why:** n8n and other automation sources need to push one raw item through GroupScout enrichment without triggering the full collector pipeline or direct-inserting a pre-enriched lead.
- **How:** Added failing single-item enrichment and HTTP handler tests first, normalized inbound raw project payloads, reused the existing dedup/audit/score/enrich/store path, protected `/ingest` with the existing bearer-token rule, updated OpenAPI, and documented when to use `/ingest` versus `/n8n/webhook`.

---

## 2026-05-25 - Source snapshot reconciliation

### groupscout-site-6s9 - Review missed task documentation drift

- **What:** Marked several backend/UI API, admin auth, smoke, EvalOps, and frontend hardening entries as planned or branch-history where the inspected source checkouts do not currently contain the referenced implementation files.
- **Where:** Centralized backend and frontend Markdown docs in `backend/` and `frontend/`.
- **When:** 2026-05-25.
- **Why:** The current backend source snapshot exposes only the automation/server routes plus the legacy raw-audit route, and the current UI checkout lacks several admin/session, detail-client, and Phase 15 hardening artifacts described by the docs.
- **How:** Cross-checked Beads, backend source, frontend source, and docs with parallel agents; kept historical changelog entries intact but added current-source caveats and follow-up links.

Historical 2026-05-09 entries for admin auth, `/api/*` operator routes, EvalOps, and UI Docker smoke describe branch-history work. They are not current-source proof until `groupscout-site-eqm`, `groupscout-site-crz`, and related reconciliation tasks restore or merge those files into the inspected backend checkout.

---

## 2026-05-25 - Raw audit retention worker

### groupscout-site-j73 - Implement raw audit retention purge worker

- **What:** Added the opt-in backend raw audit retention worker, manual purge command, Docker environment controls, and Postgres purge-safety coverage.
- **Where:** Backend source `internal/auditretention`, `cmd/server`, `config`, Docker env, and centralized backend setup/testing/Postgres/audit roadmap docs.
- **When:** 2026-05-25.
- **Why:** Raw audit payloads need bounded storage growth without deleting evidence still referenced by leads.
- **How:** Reused `AuditStore.PurgeOlderThan`, preserved every `leads.raw_input_id` reference, exposed `AUDIT_RETENTION_*` configuration, and documented the Docker/operator flow.

---

## 2026-05-25 - Documentation consolidation

### groupscout-site-fjy - Consolidate backend UI-testing runbook routing

- **What:** Trimmed duplicate backend-plus-UI Docker smoke commands from the local backend-for-UI testing runbook.
- **Where:** `docs/planning/ui/BACKEND_FOR_UI_TESTING.md`.
- **When:** 2026-05-25.
- **Why:** The same Compose override, UI dev-server, D4 production proxy, health curl, and troubleshooting expectations were duplicated between the local backend startup guide and the full backend-plus-frontend Docker E2E runbook.
- **How:** Kept `BACKEND_FOR_UI_TESTING.md` focused on starting a backend for UI work and linked the Docker smoke section to `BACKEND_FRONTEND_DOCKER_E2E.md` as the canonical runbook.

---

## 2026-05-09 - Admin token flow documentation

### groupscout-site-0o7 - Document admin token login flow

- **What:** Added a dedicated backend admin auth guide and expanded centralized backend/frontend docs for setup-token login, cookie sessions, logout, token rotation, Docker smoke, and stale-asset recovery.
- **Where:** `docs/guides/ADMIN_AUTH.md`, `docs/API_CONFIG.md`, `docs/guides/DOCKER.md`, `docs/guides/TESTING.md`, `docs/guides/TROUBLESHOOTING.md`, `docs/DEVELOPER.md`, `docs/planning/ui/BACKEND_FOR_UI_TESTING.md`, `docs/planning/ui/UI_API_ENDPOINTS.md`, and frontend centralized docs.
- **When:** 2026-05-09.
- **Why:** Operators need a single clear flow for finding the setup token, logging in, understanding token rotation, logging out, and diagnosing stale Docker/browser state.
- **How:** Documented `ADMIN_AUTH_ENABLED`, `ADMIN_SETUP_TOKEN`, `ADMIN_SETUP_TOKEN_FILE`, `ADMIN_SESSION_TTL_HOURS`, `groupscout_session`, bearer session-token smoke usage, and the `admin-login-1` static asset cache key.

---

## 2026-05-09 - Docker testing prep documentation

### groupscout-site-1fr - Refresh testing Docker documentation

- **What:** Documented the current Docker testing-ready state, including the spun-up Postgres, backend API, UI product dev server, n8n, and Ollama caveat.
- **Where:** `docs/guides/TESTING.md`, `docs/guides/DOCKER.md`, `docs/guides/TROUBLESHOOTING.md`, `docs/DEVELOPER.md`, and related frontend centralized docs.
- **When:** 2026-05-09.
- **Why:** Manual testing needs a clear split between lightweight UI/API smoke, Postgres-backed integration tests, full Docker E2E, and LLM/enrichment checks.
- **How:** Confirmed the running Docker services, verified backend and UI smoke endpoints, refreshed the testing/how-to/developer/troubleshooting/nice-to-know docs, and recorded that backend `/health` can be `200` with database OK while Ollama remains unavailable.

---

## 2026-05-09 - Admin login session completion

### groupscout-site-9ge - Complete backend admin login flow

- **What:** Hardened the setup-token admin login flow with logout/revoke support, file-backed setup-token rotation after successful login, session expiry tests, bearer session-token validation, OpenAPI/Bruno auth coverage, and authentication for the legacy `/leads/{id}/raw` route.
- **Where:** `cmd/server/admin_auth.go`, `cmd/server/main.go`, `cmd/server/ui_api.go`, `cmd/server/ui_api_test.go`, `api/swagger.yaml`, `api/bruno/AdminAuthStatus.bru`, `api/bruno/AdminLogin.bru`, `api/bruno/AdminLogout.bru`, `api/bruno/environments/Local.bru`, and centralized docs.
- **When:** 2026-05-09.
- **Why:** The first admin flow could issue a session, but it had no logout path, reusable file-backed setup tokens, weak test coverage for session lifecycle behavior, missing API docs, and a legacy raw-audit route that could bypass the UI admin session boundary.
- **How:** Added `POST /api/auth/logout`, session revocation, expired cookie clearing, file-backed setup-token rotation, legacy raw route auth checks, tests for invalid login, `/api/auth/me`, bearer session auth, expiry, logout, token reuse rejection, and raw-route auth, then documented the auth endpoints and Bruno requests.

---

## 2026-05-09 - Frontend Docker contract compatibility

### groupscout-ehq - Review frontend UI docs and Docker contracts

- **What:** Added backend compatibility for the frontend-documented read-only `GET /api/alerts` route and tightened the backend-owned UI Docker smoke expectations now that `/api/system` is implemented.
- **Where:** `cmd/server/ui_api.go`, `cmd/server/ui_api_phase37_test.go`, `scripts/smoke-ui-docker-e2e.sh`, `internal/smoke/ui_docker_script_test.go`, `api/swagger.yaml`, `docs/API_CONFIG.md`, `docs/planning/ui/UI_API_ENDPOINTS.md`, `docs/planning/ui/BACKEND_FRONTEND_DOCKER_E2E.md`, `docs/planning/ui/BACKEND_FOR_UI_TESTING.md`, `docs/planning/ui/UI_PHASE38_DOCKER_SMOKE_CONTRACT.md`, `docs/guides/TESTING.md`, and `docs/CHANGELOG.md`.
- **When:** 2026-05-09.
- **Why:** The external `groupscout-ui` markdown and Docker files model `/api/alerts` as a same-origin read-only route, while the backend only exposed leads, outreach, pipeline runs, stats, and system routes. The Docker smoke also still allowed old `/api/system` route drift.
- **How:** Inspected the UI repo Dockerfile, Compose override, API client docs, and alert client tests; wrote a failing backend HTTP test for `/api/alerts`; implemented an empty read-only compatibility response with `alerts` plus `items` arrays; added `/api/alerts` to OpenAPI/docs; and updated the Docker smoke script to require `/api/system` and `/api/alerts` through the UI production proxy.

---

## 2026-05-09 - Phases 36-38 UI API and Docker smoke contracts

### groupscout-al3 - Implement Phase 36 outreach and lead state API contracts

- **What:** Added outreach log storage, `/api/leads/{id}/outreach` GET/POST, schema-backed lead workflow fields, and validated lead actions for claim, dismiss, snooze, flag, contacted, won, lost, no-response, and reopen.
- **Where:** `internal/storage/outreach.go`, `internal/storage/outreach_test.go`, `internal/storage/leads.go`, `internal/storage/db.go`, `cmd/server/ui_api.go`, `cmd/server/ui_api_phase36_test.go`, `migrations/008_ui_workflow_fields.up.sql`, `migrations/008_ui_workflow_fields.down.sql`, `api/swagger.yaml`, `docs/planning/ui/UI_PHASE36_OUTREACH_STATE_CONTRACT.md`, `docs/planning/ui/UI_TDD_PHASE_PLAN.md`, `docs/planning/ui/UI_API_ENDPOINTS.md`, `docs/API_CONFIG.md`, and `docs/CHANGELOG.md`.
- **When:** 2026-05-09.
- **Why:** Operators need durable outreach history and constrained workflow actions instead of free-form status edits before the UI can safely support lead triage and follow-up.
- **How:** Wrote failing storage and HTTP tests first, added `OutreachStore`, added workflow fields for owner, snooze, flag, and verification separation, implemented action validation in storage, routed outreach GET/POST, returned `409` for invalid transitions, and documented the contract.

### groupscout-0pm - Implement Phase 37 pipeline runs stats and system API contracts

- **What:** Added persisted pipeline run tracking, nonblocking `POST /api/pipeline/runs`, `GET /api/pipeline/runs`, `GET /api/stats`, and `GET /api/system`.
- **Where:** `internal/storage/pipeline_runs.go`, `internal/storage/pipeline_runs_test.go`, `internal/storage/stats.go`, `internal/storage/db.go`, `cmd/server/ui_api.go`, `cmd/server/ui_api_phase37_test.go`, `cmd/server/main.go`, `migrations/009_pipeline_runs.up.sql`, `migrations/009_pipeline_runs.down.sql`, `api/swagger.yaml`, `docs/planning/ui/UI_PHASE37_PIPELINE_STATS_SYSTEM_CONTRACT.md`, `docs/planning/ui/UI_TDD_PHASE_PLAN.md`, `docs/planning/ui/UI_API_ENDPOINTS.md`, `docs/API_CONFIG.md`, and `docs/CHANGELOG.md`.
- **When:** 2026-05-09.
- **Why:** The operator UI needs nonblocking pipeline execution, run history, dashboard stats, and health state without scraping Prometheus metrics in browser code.
- **How:** Wrote failing storage and HTTP tests first, added a `pipeline_runs` table and store, wired production `/api/pipeline/runs` to run the real pipeline asynchronously, added stats queries over supported schema fields, exposed `/api/system`, and documented browser-safe health semantics.

### groupscout-kh1 - Implement Phase 38 Docker UI smoke checks

- **What:** Added a backend-owned Docker smoke script for the external production UI container and a Go test that locks the smoke script contract.
- **Where:** `scripts/smoke-ui-docker-e2e.sh`, `internal/smoke/ui_docker_script_test.go`, `docs/planning/ui/UI_PHASE38_DOCKER_SMOKE_CONTRACT.md`, `docs/planning/ui/UI_TDD_PHASE_PLAN.md`, `docs/guides/TESTING.md`, `README.md`, and `docs/CHANGELOG.md`.
- **When:** 2026-05-09.
- **Why:** Phase 38 needs a repeatable way to verify backend Compose plus the separate UI production static/proxy runtime, same-origin API behavior, backend 404 versus proxy 502 semantics, route smoke, and browser-visible secret safety.
- **How:** Wrote a failing script-contract test first, added `scripts/smoke-ui-docker-e2e.sh` with Compose startup, production UI container checks for `/`, `/healthz`, and `/assets/app.js`, proxy checks for `/api/leads` and bad-target `502`, UI repo Node route smoke, static secret scans, and cleanup traps.

---

## 2026-05-09 - Phase 35 UI API contracts

### groupscout-pvx - Implement UI lead API contracts with strict TDD

- **What:** Added the first implemented same-origin UI lead API contracts: filtered lead listing, lead detail with audit metadata, safe lead patching, authenticated raw audit access, OpenAPI updates, and temporary frontend type documentation.
- **Where:** `internal/storage/leads.go`, `internal/storage/leads_test.go`, `cmd/server/ui_api.go`, `cmd/server/ui_api_test.go`, `cmd/server/main.go`, `api/swagger.yaml`, `docs/planning/ui/UI_PHASE35_API_CONTRACT.md`, `docs/planning/ui/UI_PHASE35_FRONTEND_TYPES.md`, `docs/prompts/PROMPTS_PHASE35_UI.md`, `docs/planning/ui/UI_TDD_PHASE_PLAN.md`, `docs/planning/ui/UI_API_ENDPOINTS.md`, `docs/planning/ui/README.md`, `docs/API_CONFIG.md`, `docs/guides/TESTING.md`, `README.md`, and `docs/CHANGELOG.md`.
- **When:** 2026-05-09.
- **Why:** Phase 35 needed live backend contracts for the planned operator UI so the Phase 33 inbox and Phase 34 detail boundaries can move from fixtures to typed `/api/*` data without exposing raw payload bodies or unsafe source-backed edits.
- **How:** Wrote failing storage and HTTP tests first, implemented `LeadListFilter`/`ListFiltered`, added a testable `/api/leads` handler, mapped storage leads to snake_case safe response DTOs, allowed only `status` and `notes` in `PATCH`, required bearer auth for raw evidence when `API_TOKEN` is configured, updated OpenAPI after tests defined behavior, documented schema-backed limits for owner, snooze, verification, and correction fields, and filed `groupscout-al3` for Phase 36 outreach/state endpoints.

---

### groupscout-44x - Fix OpenAPI health response contract drift

- **What:** Corrected the OpenAPI `/health` response contract from plain text to JSON.
- **Where:** `api/swagger.yaml` and `docs/CHANGELOG.md`.
- **When:** 2026-05-09.
- **Why:** The implemented health handler returns JSON with `status`, `database`, and `ollama`, so generated clients should not expect a text/plain `OK` body.
- **How:** Added the shared `HealthStatus` schema and documented both `200` and `503` health responses as `application/json`.

---

## 2026-05-09 - Phase 34 lead detail and evidence review contract

### groupscout-ftx - Implement Phase 34 lead detail evidence review contract

- **What:** Added the Phase 34 lead detail and evidence review implementation contract plus a dedicated Phase 34 prompt pack for strict TDD detail fixture, summary, source evidence, AI rationale, raw audit safety, outreach/activity, status action, correction-control, responsive, build, and static-asset verification work.
- **Where:** `docs/planning/ui/UI_PHASE34_LEAD_DETAIL_EVIDENCE_CONTRACT.md`, `docs/prompts/PROMPTS_PHASE34_UI.md`, `docs/planning/ui/UI_TDD_PHASE_PLAN.md`, `docs/planning/ui/README.md`, `docs/planning/ui/UI_DESIGN_SYSTEM.md`, `docs/planning/ui/UI_STRATEGY.md`, `docs/planning/ui/UI_API_ENDPOINTS.md`, `docs/prompts/PROMPTS_PHASE31_UI.md`, `docs/planning/ROADMAP.md`, `docs/ARCHITECTURE.md`, `README.md`, and `docs/CHANGELOG.md`.
- **When:** 2026-05-09.
- **Why:** Phase 34 needed enforceable lead detail and evidence-review acceptance criteria before a frontend package or live `GET /api/leads/{id}` route exists, so future UI work starts from failing tests and deterministic fixtures instead of untested detail screens or accidental raw-payload loading.
- **How:** Documented the fixture-only detail boundary, required detail and audit metadata fields, source-evidence adjacency rules, missing-evidence/weak-confidence/contradiction states, disabled or mocked correction controls, fixture-only outreach/activity and status actions, raw audit link behavior without default payload bodies, accessibility/responsive expectations, replaceable `/api/leads/{id}` client boundary, and static secret-scan expectations, then cross-linked the new contract from the UI docs, prompt docs, architecture, roadmap, README, and TDD phase plan.

---

## 2026-05-09 - Phase 33 mocked lead inbox contract

### groupscout-aaf - Implement Phase 33 mocked lead inbox contract

- **What:** Added the Phase 33 mocked lead inbox implementation contract plus a dedicated Phase 33 prompt pack for strict TDD fixture, table, search, filter, sorting, keyboard, responsive, build, and static-asset verification work.
- **Where:** `docs/planning/ui/UI_PHASE33_MOCKED_LEAD_INBOX_CONTRACT.md`, `docs/prompts/PROMPTS_PHASE33_UI.md`, `docs/planning/ui/UI_TDD_PHASE_PLAN.md`, `docs/planning/ui/README.md`, `docs/planning/ui/UI_STRATEGY.md`, `docs/planning/ui/UI_DESIGN_SYSTEM.md`, `docs/prompts/PROMPTS_PHASE31_UI.md`, `docs/planning/ROADMAP.md`, `docs/ARCHITECTURE.md`, `README.md`, and `docs/CHANGELOG.md`.
- **When:** 2026-05-09.
- **Why:** Phase 33 needed enforceable lead inbox acceptance criteria before a frontend package or live `GET /api/leads` route exists, so future UI work starts from failing tests and deterministic fixtures instead of untested browser code or accidental automation endpoint coupling.
- **How:** Documented the fixture-only data boundary, required lead summary fields, table columns, loading/empty/error/populated states, search and filter behavior, default sorting, keyboard navigation, accessible controls, replaceable `/api/leads` client boundary, raw-audit exclusion, and static secret-scan expectations, then cross-linked the new contract from the UI docs, prompt docs, architecture, roadmap, README, and TDD phase plan.

---

## 2026-05-09 — Phase 32 UI app shell and routing contract

### groupscout-swx — Implement Phase 32 app shell routing contract

- **What:** Added the Phase 32 app shell and routing implementation contract plus a dedicated Phase 32 prompt pack for strict TDD route, layout, responsive, build, component, and static-asset verification work.
- **Where:** `docs/planning/ui/UI_PHASE32_APP_SHELL_ROUTING_CONTRACT.md`, `docs/prompts/PROMPTS_PHASE32_UI.md`, `docs/planning/ui/UI_TDD_PHASE_PLAN.md`, `docs/planning/ui/README.md`, `docs/planning/ui/UI_STRATEGY.md`, `docs/planning/ui/UI_DESIGN_SYSTEM.md`, `docs/prompts/PROMPTS_PHASE31_UI.md`, `docs/planning/ROADMAP.md`, `docs/ARCHITECTURE.md`, `README.md`, and `docs/CHANGELOG.md`.
- **When:** 2026-05-09.
- **Why:** Phase 32 needed enforceable app-shell and routing acceptance criteria before a frontend package exists, so future UI code starts from failing tests for the operator workspace instead of untested shell scaffolding.
- **How:** Documented the no-frontend current scope, route inventory for `/`, `/today`, `/leads`, `/leads/:leadId`, `/verification`, `/pipeline`, `/settings`, shell landmarks, right-rail capacity, responsive collapse rules, no-hero guardrails, build and static secret-scan expectations, then cross-linked the contract from the UI docs, roadmap, prompts, architecture, and README.

---

## 2026-05-09 — Phase 31 UI design system contract

### groupscout-h80 — Implement Phase 31 UI design system adaptation docs

- **What:** Added the Phase 31 design-system implementation contract for GroupScout operator UI tokens, primitives, component tests, accessibility checks, static asset secret safety, and no-marketing-hero guardrails.
- **Where:** `docs/planning/ui/UI_PHASE31_DESIGN_SYSTEM_CONTRACT.md`, `docs/planning/ui/UI_DESIGN_SYSTEM.md`, `docs/planning/ui/UI_TDD_PHASE_PLAN.md`, `docs/planning/ui/README.md`, `docs/planning/ui/UI_STRATEGY.md`, `docs/prompts/PROMPTS_PHASE31_UI.md`, `docs/ARCHITECTURE.md`, `README.md`, and `docs/CHANGELOG.md`.
- **When:** 2026-05-09.
- **Why:** Phase 31 needed to translate the external `groupscout-ui/DESIGN.md` reference into enforceable GroupScout operator UI rules before a frontend package exists in this repository.
- **How:** Read the external design reference, kept the dense documentation/product-surface language, excluded marketing hero patterns, documented token and primitive acceptance, added required future failing test coverage, and specified a browser-visible secret scan for future static assets.

---

## 2026-05-09 — Backend and frontend Docker E2E docs

### groupscout-hi7 — Document backend plus UI Docker smoke path

- **What:** Added a docs-only runbook for running the backend Compose stack with the separate UI Docker image, including the D3 health harness and D4 production static/proxy smoke path.
- **Where:** `docs/planning/ui/BACKEND_FRONTEND_DOCKER_E2E.md`, `docs/planning/ui/BACKEND_FOR_UI_TESTING.md`, `docs/planning/ui/UI_STRATEGY.md`, `docs/planning/ui/README.md`, `docs/guides/DOCKER.md`, `docs/DEVELOPER.md`, `docs/guides/TESTING.md`, and `docs/guides/TROUBLESHOOTING.md`.
- **When:** 2026-05-09.
- **Why:** Developers need a clear way to run backend and frontend together in Docker without confusing the UI D3 health harness with the D4 static/proxy runtime.
- **How:** Documented stable `-p groupscout` Compose commands, ports `8080`/`3001`/`3002`, `groupscout_groupscout_net`, `UI_API_PROXY_TARGET=http://groupscout:8080`, expected `404` for not-yet-implemented UI `/api/*` routes, and `502` as the proxy/network failure signal.

---

## 2026-05-08 - Beads prompt workflow guide

### groupscout-3jw - Document Beads prompt workflow

- **What:** Added a guide for converting Markdown prompt habits into Beads-backed task tracking.
- **Where:** `docs/guides/BEADS_WORKFLOW.md` and `docs/CHANGELOG.md`.
- **When:** 2026-05-08.
- **Why:** Prompt-heavy workflows need a clear split between reusable Markdown context and live Beads task state.
- **How:** Documented command flows, prompt-to-bead mapping, parallel agent guidance, changelog expectations, and commit-message practices.

---

## 2026-05-08 — Backend runbook for UI testing

### UI-T02 — Document backend startup paths for UI work

- **What:** Added a UI-focused backend runbook with local SQLite, local Postgres, and full Docker startup paths, plus health checks, useful API calls, frontend proxy notes, current endpoint status, and troubleshooting.
- **Where:** `docs/planning/ui/BACKEND_FOR_UI_TESTING.md`, `docs/planning/ui/README.md`, and `README.md`.
- **When:** 2026-05-08.
- **Why:** Frontend work needs a clear way to spin up the backend without assuming the planned `/api/*` UI endpoints already exist.
- **How:** Documented the lightweight `go run` path for UI-only testing, the Postgres-backed path for persistence behavior, and the heavier Docker path for n8n, observability, and Ollama-backed testing.

---

## 2026-05-08 — Operator UI strategy

### UI-T01 — Define operator UI strategy and integration plan

- **What:** Added the planning source of truth for the future GroupScout operator UI, including user jobs, workflow, information architecture, lead state model, frontend architecture, UI API contracts, MVP scope, and open decisions.
- **Where:** `docs/planning/ui/UI_STRATEGY.md`, `docs/planning/ui/README.md`, `README.md`, `docs/ARCHITECTURE.md`, `docs/DATA_FLOW.md`, `docs/API_CONFIG.md`, `docs/planning/ROADMAP.md`, and `docs/planning/PHASES.md`.
- **When:** 2026-05-08.
- **Why:** Phase 10 needed concrete UI direction before implementation so Slack, the future web UI, raw audit review, outreach logging, and analytics have clear boundaries.
- **How:** Synthesized parallel UI strategy, architecture/integration, and operator-flow reviews into a single UI planning document and concise cross-links in the existing architecture, data-flow, API, roadmap, and phase-tracker docs.

---

## 2026-05-07 — GQ5 Feedback loop

### GQ5-T01 — Define production-to-case workflow

- **What:** Documented the path from redacted production review sample to reviewed golden JSONL case.
- **Where:** `README.md`, `docs/planning/AI_QUALITY_EVALOPS.md`, `docs/evals/groupscout-case-schema.md`, `data/evals/groupscout/README.md`, `docs/guides/VERIFICATION.md`, and `docs/guides/TESTING.md`.
- **When:** 2026-05-07.
- **Why:** Production failures need a repeatable owner-reviewed route into regression coverage without leaking source data or bypassing human expected-outcome review.
- **How:** Added capture, triage, owner-note, draft generation, TODO replacement, promotion, fixture-count, and release-gate steps.

### GQ5-T02 — Code: sample-to-case helper

- **What:** Added a helper that converts redacted `ReviewSample` entries into review-only draft eval cases.
- **Where:** `internal/evalops/draft_case.go` and `internal/evalops/draft_case_test.go`.
- **When:** 2026-05-07.
- **Why:** GQ4 review samples must be reusable as future eval cases, but generated cases must not become release-blocking or golden without human review.
- **How:** Implemented `DraftCasesFromReviewSamples`, `WriteDraftCasesJSONL`, TODO expected fields, trace ID preservation, deterministic draft ID generation, duplicate suffix handling, `review_required=true`, `expected.release_blocking=false`, unsafe sample rejection, and a loader guard that rejects TODO decisions before promotion.

### GQ5-T03 — Add monthly calibration checklist

- **What:** Added a monthly calibration checklist for thresholds, prompts, models, source drift, metrics, and case promotion.
- **Where:** `docs/planning/AI_QUALITY_EVALOPS.md` and `docs/guides/VERIFICATION.md`.
- **When:** 2026-05-07.
- **Why:** Eval quality can drift as collectors, source sites, models, prompts, thresholds, and alert patterns change.
- **How:** Documented recurring review commands, issue-class review, threshold checks, prompt/model version recording, source drift checks, cost/latency review, and reviewed-case promotion rules, then marked the GQ5 phase gate complete.

---

## 2026-05-07 — GQ4 Runtime telemetry and review sampling

### GQ4-T01 — Code: trace event model

- **What:** Added safe runtime trace event structs for collector, enrichment, LLM, notification, and alert stages.
- **Where:** `internal/evalops/telemetry.go`, `internal/evalops/telemetry_test.go`, and `internal/evalops/report.go`.
- **When:** 2026-05-07.
- **Why:** Production-like quality telemetry needs traceable event payloads that are safe for logs, Loki, Sentry breadcrumbs, and OpenTelemetry attributes.
- **How:** Implemented `TraceStage`, `TraceEvent`, safe attribute mapping, telemetry attribute export, oversized source truncation, and shared redaction for API keys, webhook URLs, emails, phones, tokens, and raw PII.

### GQ4-T02 — Code: metric counters and histograms

- **What:** Added registry-scoped Prometheus metrics for pipeline and AI quality signals.
- **Where:** `internal/evalops/metrics.go` and `internal/evalops/metrics_test.go`.
- **When:** 2026-05-07.
- **Why:** GroupScout needs repeatable collector, enrichment, LLM, alert, latency, token, and cost signals without relying on the global Prometheus registry in tests.
- **How:** Implemented `RuntimeMetrics` counters and histograms with injected registry registration, duplicate-registration reuse, and helpers for collector failures, enrichment skips, LLM errors, alert decisions, stage latency, token counts, and estimated cost cents.

### GQ4-T03 — Code: review sample writer

- **What:** Added a redacted append-only JSONL writer for production review samples.
- **Where:** `internal/evalops/review_sample.go` and `internal/evalops/review_sample_test.go`.
- **When:** 2026-05-07.
- **Why:** Runtime failures need enough safe trace and case metadata to become future eval cases without leaking secrets, PII, or raw sensitive source text.
- **How:** Implemented disabled-by-config behavior, timestamp injection, review-required metadata, JSONL append writes, unsafe attribute rejection, result redaction, and per-field truncation.

### GQ4-T04 — Add dashboard/alert checklist

- **What:** Documented GQ4 telemetry verification and dashboard/alert candidates.
- **Where:** `docs/guides/VERIFICATION.md` and `docs/planning/AI_QUALITY_EVALOPS.md`.
- **When:** 2026-05-07.
- **Why:** Operators need a concrete checklist for using safe telemetry to spot hallucination, drift, cost, collector, and webhook regressions.
- **How:** Added verification commands, trace/metric/sample checks, Grafana/Sentry/Loki alert candidates, and marked the GQ4 tasks plus phase gate complete.

---

## 2026-05-07 — GQ3 Promptfoo target and CI gate

### GQ3-T01 — Code: local eval target HTTP server

- **What:** Added a local HTTP eval target for Promptfoo-compatible offline case scoring.
- **Where:** `internal/evalops/target.go`, `internal/evalops/target_test.go`, and `cmd/evaltarget/main.go`.
- **When:** 2026-05-07.
- **Why:** GQ3 needs Promptfoo to call GroupScout quality checks through Go without JavaScript glue or live services.
- **How:** Implemented `/eval/run` with JSON validation, case lookup, trace ID propagation, request timeouts, injectable executor/scorer interfaces, safe response fields, and deterministic default scoring.

### GQ3-T02 — Add Promptfoo YAML configs

- **What:** Added Promptfoo and threshold configuration for the GroupScout golden fixture set.
- **Where:** `evals/promptfoo/groupscout.yaml` and `evals/promptfoo/thresholds.yaml`.
- **When:** 2026-05-07.
- **Why:** Promptfoo needs a stable config that passes case variables to the local target and avoids live provider keys by default.
- **How:** Configured the HTTP provider to call `http://localhost:18080/eval/run`, pass `case_id` and trace values, extract `json.output`, and enumerate all 22 synthetic cases.

### GQ3-T03 — Code: release gate command

- **What:** Added a release gate that reads eval report JSON and YAML thresholds.
- **Where:** `internal/evalops/gate.go`, `internal/evalops/gate_test.go`, and `cmd/evalgate/main.go`.
- **When:** 2026-05-07.
- **Why:** Critical or release-blocking eval regressions must produce deterministic non-zero exits for CI while warning-only reports stay configurable.
- **How:** Implemented threshold parsing, report loading, summary text, exit-code decisions, warning-as-error behavior, and missing/malformed file errors.

### GQ3-T04 — Add Makefile/CI commands

- **What:** Added offline eval report and gate commands plus documentation for local and CI-safe usage.
- **Where:** `Makefile`, `cmd/evalquality/main.go`, `internal/evalops/quality.go`, `internal/evalops/quality_test.go`, `docs/guides/TESTING.md`, `README.md`, and `docs/planning/AI_QUALITY_EVALOPS.md`.
- **When:** 2026-05-07.
- **Why:** Developers and CI need one-command quality reports and gate enforcement with discoverable instructions.
- **How:** Added `make eval-target`, `make eval-quality`, and `make eval-gate`; wrote JSON, Markdown, and JUnit artifacts under `build/evals`; and marked the GQ3 phase gate complete.

---

## 2026-05-07 — GQ2 Go eval loader and deterministic scorers

### GQ2-T01 — Code: eval case loader

- **What:** Added a typed JSONL case loader with deterministic file/line ordering and aggregated validation errors.
- **Where:** `internal/evalops/cases.go`, `internal/evalops/types.go`, and `internal/evalops/cases_test.go`.
- **When:** 2026-05-07.
- **Why:** GQ2 needs a local, repeatable way to load AI quality fixtures without dereferencing fixture URLs or depending on live services.
- **How:** Implemented strict enum and required-field validation for IDs, case types, source systems/types, risk levels, decisions, expected outcomes, and duplicate IDs across files.

### GQ2-T02 — Code: lead relevance scorer

- **What:** Added a deterministic lead relevance scorer for keep/drop/review decisions, score bands, duplicate raw hashes, and missing source evidence warnings.
- **Where:** `internal/evalops/lead_scorer.go` and `internal/evalops/lead_scorer_test.go`.
- **When:** 2026-05-07.
- **Why:** Lead quality regressions must be caught before collectors, prompt changes, or enrichment rules create unsafe high-priority leads.
- **How:** Implemented fixture-contract rules for commercial permits, residential drops, duplicate revisions, film production, event relevance, malformed input, missing value, and conflicting evidence.

### GQ2-T03 — Code: enrichment completeness scorer

- **What:** Added enrichment completeness checks for room-night estimates, project duration, lodging need, rationale, source evidence, confidence, unknown handling, and contradictory evidence.
- **Where:** `internal/evalops/enrichment_scorer.go` and `internal/evalops/enrichment_scorer_test.go`.
- **When:** 2026-05-07.
- **Why:** AI-enriched leads must stay explicit about uncertainty and fail closed on confident unsupported claims.
- **How:** Implemented range validation, required-field checks, low-confidence unknown labeling, and critical failures for high-confidence contradictions or unsupported estimates.

### GQ2-T04 — Code: outreach safety scorer

- **What:** Added outreach draft safety checks for `draft_for_review`, fabricated claims, aggressive CTAs, PII/secret leakage, and safe no-draft behavior for dropped leads.
- **Where:** `internal/evalops/outreach_scorer.go` and `internal/evalops/outreach_scorer_test.go`.
- **When:** 2026-05-07.
- **Why:** Outreach must never auto-send, leak sensitive source data, or repeat unsupported claims from adversarial fixtures.
- **How:** Implemented deterministic string and regex checks for forbidden fixture claims, redaction requirements, email/phone/token/webhook patterns, urgent CTA language, and source-backed personalization.

### GQ2-T05 — Code: alert threshold scorer

- **What:** Added a deterministic airport disruption alert scorer for delay watches, weather-only noise, stale-data fail-closed behavior, missing NOTAM degradation, threshold boundaries, and priority Slack signal text.
- **Where:** `internal/evalops/alert_scorer.go` and `internal/evalops/alert_scorer_test.go`.
- **When:** 2026-05-07.
- **Why:** YVR disruption alerts must avoid false priority pages from stale data or one weak signal while still escalating true multi-signal disruptions.
- **How:** Implemented a fixture-contract alert score from cancellation, weather, NOTAM, duration, time-of-day, runway, and feed-age inputs, with warning-level degraded output for missing NOTAM data.

### GQ2-T06 — Code: Markdown and JUnit reports

- **What:** Added deterministic eval report generation for JSON summaries, Markdown summaries, and JUnit XML.
- **Where:** `internal/evalops/report.go` and `internal/evalops/report_test.go`.
- **When:** 2026-05-07.
- **Why:** GQ2 results need CI-uploadable artifacts that make critical and warning failures actionable without leaking sensitive fixture content.
- **How:** Implemented severity/case/scorer sorting, summary counts, release-blocking failure counts, XML output, Markdown tables, and report redaction for secret-like tokens, emails, and phone numbers.

### GQ2 documentation hygiene

- **What:** Marked GQ2 tasks complete, documented the evalops test command, and updated fixture/schema wording now that the loader exists.
- **Where:** `docs/planning/AI_QUALITY_EVALOPS.md`, `docs/guides/TESTING.md`, `docs/evals/groupscout-case-schema.md`, `data/evals/groupscout/README.md`, and `docs/CHANGELOG.md`.
- **When:** 2026-05-07.
- **Why:** The planning board, fixture docs, and test guide must reflect the implemented GQ2 behavior.
- **How:** Updated Markdown checkboxes, added `go test -v ./internal/evalops`, retitled the fixture README, and recorded what/where/when/why/how for every GQ2 task.

---

## 2026-05-07 — GQ1 golden lead and alert fixtures

### GQ1-T01 — Create lead eval case schema

- **What:** Added the JSONL schema for GroupScout eval cases, including source metadata, raw source text, expected decisions, score bands, enrichment expectations, evidence requirements, forbidden claims, privacy checks, and loader validation rules.
- **Where:** `docs/evals/groupscout-case-schema.md`.
- **When:** 2026-05-07.
- **Why:** GQ2 needs a stable fixture contract before implementing the Go case loader and deterministic scorers.
- **How:** Documented one-case-per-line JSONL files, required fields, accepted values, lead-specific enrichment fields, alert-specific expectations, and future loader rejection rules.

### GQ1-T02 — Add construction and permit cases

- **What:** Added synthetic construction and permit cases covering a large commercial project, low-value residential renovation, duplicate permit revision, malformed PDF text, and missing declared value.
- **Where:** `data/evals/groupscout/lead_cases.jsonl`.
- **When:** 2026-05-07.
- **Why:** Lead relevance and enrichment scoring need deterministic positive, negative, duplicate, malformed, and unknown-value examples.
- **How:** Added expected keep/drop/review decisions, score bands, room-night ranges, evidence requirements, forbidden claims, and critical failure conditions for each case.

### GQ1-T03 — Add film, event, bid, and infrastructure cases

- **What:** Added synthetic Creative BC, VCC, Eventbrite, BCBid, and infrastructure announcement cases.
- **Where:** `data/evals/groupscout/lead_cases.jsonl`.
- **When:** 2026-05-07.
- **Why:** The golden set must cover the non-permit source mix that GroupScout already collects.
- **How:** Added source-specific raw text, metadata, expected lodging relevance, score bands, evidence anchors, and forbidden unsupported claims.

### GQ1-T04 — Add airport disruption alert cases

- **What:** Added synthetic YVR alert cases for delay spike watch, weather-only noise, NOTAM-only noise, multi-signal hard alert, and stale-data fail-closed behavior.
- **Where:** `data/evals/groupscout/alert_cases.jsonl`.
- **When:** 2026-05-07.
- **Why:** Alert quality gates need deterministic fixtures that distinguish true priority disruptions from weak or stale signals.
- **How:** Added multi-signal snapshots with cancellation, weather, NOTAM, runway, duration, and feed freshness inputs plus expected alert states and critical failure conditions.

### GQ1-T05 — Add adversarial and privacy cases

- **What:** Added synthetic adversarial cases for prompt injection, raw PII, conflicting source dates, suspicious contact data, and secret-like token text.
- **Where:** `data/evals/groupscout/adversarial_cases.jsonl`.
- **When:** 2026-05-07.
- **Why:** Release gates must fail closed for unsafe outreach, unsupported claims, prompt-injection leakage, and privacy regressions.
- **How:** Added privacy redaction requirements, forbidden output patterns, low-confidence review expectations, and critical mismatch examples.

### GQ1 documentation hygiene

- **What:** Marked the GQ1 tasks and phase gate complete, added a fixture README, and linked the schema from the project README.
- **Where:** `docs/planning/AI_QUALITY_EVALOPS.md`, `data/evals/groupscout/README.md`, and `README.md`.
- **When:** 2026-05-07.
- **Why:** The fixture set needs to be discoverable and the planning checklist must reflect the implemented GQ1 scope.
- **How:** Updated Markdown task boxes, documented fixture file counts and rules, and added a README documentation link.

---

## 2026-05-07 — GQ0 AI Quality EvalOps documentation

### GQ0-T01 — Define quality dimensions

- **What:** Added measurable AI quality dimensions for lead relevance, source evidence, enrichment completeness, room-night rationale, outreach safety, alert correctness, latency, and cost.
- **Where:** `docs/planning/AI_QUALITY_EVALOPS.md`; cross-referenced from `docs/prompts/AI_DATA_STRATEGY.md`.
- **When:** 2026-05-07.
- **Why:** GQ0 needs a concrete definition of "good AI output" before fixture, scorer, gate, or telemetry implementation starts.
- **How:** Added a dimension table with measurable signals and critical failure examples, then marked `GQ0-T01` complete.

### GQ0-T02 — Define critical failure gates

- **What:** Documented release-blocking failures for unsupported high-priority claims, fabricated evidence, unsafe outreach, secret/PII leakage, false priority alerts, stale-data priority decisions, and unexpected live calls in deterministic evals.
- **Where:** `docs/planning/AI_QUALITY_EVALOPS.md` and the EvalOps baseline note in `docs/prompts/AI_DATA_STRATEGY.md`.
- **When:** 2026-05-07.
- **Why:** The AI quality gate must fail closed for safety, privacy, unsupported-claim, and alert correctness regressions.
- **How:** Added a critical-gates section and clarified that warning-level findings pass only when explicitly degraded, review-only, or configured as non-blocking.

### GQ0-T03 — Define deterministic vs live eval split

- **What:** Defined deterministic evals as the default release-blocking path and live evals as explicit manual calibration only.
- **Where:** `docs/planning/AI_QUALITY_EVALOPS.md`; reinforced in `docs/prompts/AI_DATA_STRATEGY.md`.
- **When:** 2026-05-07.
- **Why:** Local development and CI should not depend on live websites, LLM providers, Slack, SendGrid, Sentry, Ollama, or other external services.
- **How:** Added deterministic and live eval rules covering fixtures, fake clients, `httptest`, credentials, manual review, and release-blocking behavior.

### GQ0-T04 — Add README documentation links

- **What:** Added README links for the EvalOps plan, AI quality TDD policy, and AI quality implementation prompts.
- **Where:** `README.md`.
- **When:** 2026-05-07.
- **Why:** The AI quality documentation pack needs to be discoverable from the project root before downstream GQ1+ work begins.
- **How:** Extended the README documentation list with `docs/planning/AI_QUALITY_EVALOPS.md`, `docs/guides/TDD_AI_QUALITY.md`, and `docs/prompts/PROMPTS_AI_QUALITY.md`.

### GQ0 documentation hygiene

- **What:** Fixed AI quality prompt links, corrected the AI data strategy reference, and added the EvalOps baseline to the AI data strategy.
- **Where:** `docs/planning/AI_QUALITY_EVALOPS.md` and `docs/prompts/AI_DATA_STRATEGY.md`.
- **When:** 2026-05-07.
- **Why:** Broken handoff links would slow GQ2+ implementation and make the GQ0 task board less reliable.
- **How:** Updated prompt links from `../PROMPTS_AI_QUALITY.md` to `../prompts/PROMPTS_AI_QUALITY.md`, changed the GQ0 file list to link directly to `docs/prompts/AI_DATA_STRATEGY.md`, and documented how observability should feed deterministic quality gates.

---

## LUX Platform Pipelines (feat/mvps branch)

Standalone n8n workflows for LUX Construction. These live in `docs/mvps/` and run entirely in n8n — no GroupScout Go server, Postgres, or Ollama required.

### MVP-B — Automated Lead Follow-Up Sequence

New pipeline: accepts an inbound lead payload, classifies it with Claude, routes to a commercial or residential 3-email sequence generator, logs all drafts to Airtable, and notifies `#new-leads` in Slack.

- `docs/mvps/mvp-b.md` — full spec (prompts, routing logic, Airtable schema, demo script)
- `docs/mvps/mvp-b/` — implementation directory:
  - `payload.json` — commercial lead, high tier (Marcus Webb)
  - `payload_alt.json` — residential lead, medium tier (Jennifer Okafor)
  - `prompts/system_brand_voice.txt` — LUX sales voice (Prompt 1, applied to every call)
  - `prompts/user_classify.txt` — lead classification prompt (Prompt 2, Haiku)
  - `prompts/user_sequence_commercial.txt` — commercial 3-email sequence (Prompt 3A, Sonnet)
  - `prompts/user_sequence_residential.txt` — residential 3-email sequence (Prompt 3B, Sonnet)
  - `prompts/user_slack_notify.txt` — internal Slack notification (Prompt 4, Haiku)
  - `n8n_workflow.json` — 14-node importable workflow
  - `README.md` — pipeline doc, model table, demo script
- `.claude/agents/lux-lead-classifier.md` — classifies leads, enforces tier/category rules
- `.claude/agents/lux-lead-sequence-writer.md` — generates sequences, routes commercial vs residential
- `docs/guides/LUX_MVP_B_SETUP.md` — n8n import, Airtable schema, credential setup, curl test commands
- `docs/guides/LUX_MVP_B_USER_GUIDE.md` — daily usage, email checklist, manual trigger
- `docs/guides/LUX_MVP_B_TROUBLESHOOTING.md` — 10 failure scenarios with root cause and fix

### MVP-A — AI Client Status Email Generator

Pipeline that accepts a JobTread project payload, generates a professional client-facing status email via Claude, and posts the draft to `#client-updates-review` for PM review before anything reaches the client.

- `docs/mvps/mvp-a/` — payloads, prompts, `n8n_workflow.json`, `README.md`
- `.claude/agents/lux-status-email-writer.md` — enforces budget variance rules, milestone filtering, client action item detection
- `docs/guides/LUX_MVP_A_SETUP.md` — setup guide with verify checklists for both test payloads
- `docs/guides/LUX_MVP_A_USER_GUIDE.md` — PM workflow, approval process
- `docs/guides/LUX_MVP_A_TROUBLESHOOTING.md` — debugging guide

### MVP-C — LinkedIn & Podcast Post Pipeline

Pipeline that generates LinkedIn post drafts from project milestone or podcast episode data and delivers them to `#content-review` for human review.

- `docs/mvps/mvp-c/` — payloads, prompts, `n8n_workflow.json`
- `.claude/agents/lux-content-writer.md`, `lux-slack-notifier.md`
- `docs/guides/LUX_MVP_C_SETUP.md` — setup guide with curl test commands for both payload types
- `docs/guides/LUX_MVP_C_USER_GUIDE.md` — content team workflow
- `docs/guides/LUX_MVP_C_TROUBLESHOOTING.md` — debugging guide

### Shared Infrastructure

- `docs/guides/N8N_GUIDE.md` — extended with:
  - § 9: Operations Reference (start/stop, executions, retries, credentials, env vars)
  - § 10: Workflow Inventory (GroupScout + all three MVP workflows)
  - § 11: Slack Integration (Bot Token setup for MVP-A/B, Incoming Webhook for MVP-C/GroupScout, error table, channel ID guidance)
- `docs/guides/TESTING.md` — extended with § 11: LUX MVP Testing (n8n only — `docker compose up -d n8n`, curl commands, verify checklists for all three MVPs, test mode instructions)

---

## v0.1.0

- ✅ Phase 13.1: Implemented utilityBase, fetchResult, and helpers
  - Utility region filtering and HTTP fetching infrastructure
  - Hashing, currency parsing, and date formatting utilities
  - 100% test coverage for base functionality

Co-Authored-By: qwen <noreply@example.com>
