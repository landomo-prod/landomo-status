# Landomo public status page

Published at https://status.landomo.com. Built with [Upptime](https://upptime.js.org). Probes run every 5 min as scheduled GitHub Actions; the static site is published to GitHub Pages.

## Reliability commitments

RTO ≤ 8 h, RPO ≤ 5 min (scrape) / 0 (user data, per-role `synchronous_commit=on`). See [RELIABILITY.md](RELIABILITY.md). Effective 2026-05-15, reviewed quarterly.

## Source of truth

Config is mirrored from `landomo-prod/landomo-infra/status/`. Edit there and copy here at every change; do not diverge.

## Sev1/Sev2 incident process

See `landomo-infra/RUNBOOK_STATUS_PAGE.md` in `landomo-prod/landomo-infra`. tl;dr — declare in `#landomo-alerts`, open an issue here with label `incident` + `major`/`minor`, update on cadence, close on resolution.
