# Reliability Commitments

**Effective:** 2026-05-15 · **Next quarterly review:** 2026-08-15 · **Owner:** Landomo Operations

Landomo publishes two reliability commitments — **RTO** (how quickly we restore
service after a disaster) and **RPO** (how much data we accept losing). Each
number is bounded by configured infrastructure and validated by a periodic
rehearsal. Both are reviewed quarterly.

## On-call

Current rotation window: **2026-05-18 → 2026-08-17** (13 weeks, primary + secondary, weekly handoff Monday 10:00 Europe/Berlin). Public ICS subscription:
`https://raw.githubusercontent.com/landomo-prod/landomo-infra/main/landomo-infra/oncall/rotation.ics` (assumes repo is public; otherwise mirror to the Upptime Pages site). Schedule table and source: [`oncall/rotation.md`](../oncall/rotation.md) · [`oncall/rotation.yml`](../oncall/rotation.yml).

## Definitions

- **RTO (Recovery Time Objective)** — wall-clock time from a declared disaster
  (primary datastore unrecoverable) until listings search and writes are
  serving traffic again on a freshly rebuilt primary.
- **RPO (Recovery Point Objective)** — maximum data loss tolerated, measured
  as wall-clock time of committed writes that may be missing after recovery.

## Commitments

| Data class    | RTO   | RPO                              | Scope                                                                |
| ------------- | ----- | -------------------------------- | -------------------------------------------------------------------- |
| Scrape data   | ≤ 8 h | ≤ 5 min (WAL archive lag)        | Properties, prices, listing lifecycle — rehydratable from portals.   |
| User data     | ≤ 8 h | 0 — no committed transaction loss | Authentication, watchdog filters, saved searches, notifications.     |

### Why two RPO classes

Scrape writes prioritise ingest throughput and are recoverable from source
portals on the next cycle, so they tolerate a bounded host-crash window. User
writes (auth, filters, notifications) run with per-role
`synchronous_commit=on` so a committed transaction survives any single-host
failure. WAL is continuously archived to off-site object storage with an
`archive_timeout` of 5 minutes, bounding archive lag by construction.

### How RTO is bounded

- WAL-G streams WAL continuously to Hetzner Object Storage. With
  `archive_timeout=300` the archive lag is ≤ 5 minutes regardless of write
  volume.
- A fresh primary is rebuilt from the most recent full base backup plus
  replayed WAL on a commodity Hetzner host within the 8-hour budget. The
  budget includes DNS / firewall reconfiguration, restore, WAL replay,
  integrity checks, reconnection of dependent services, and a smoke-test of
  the listings search path.

## Rehearsal evidence

| Evidence                                 | Status (2026-05-15) | Summary                                                                                                                          |
| ---------------------------------------- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Configured WAL archive lag (≤ 5 min)     | Verified by config  | Postgres `archive_timeout=300` + WAL-G continuous archive to `s3://landomo-backups/pg`. See `landomo-infra/docs/backup-walg.md`.  |
| Per-role `synchronous_commit=on`         | Verified by config  | Auth, watchdog, and notification roles configured with synchronous commit. End-to-end durability drill pending.                  |
| Cold-rebuild rehearsal (`dr-cold-rebuild`) | **Pending**       | Timed rebuild from base backup + WAL replay on a fresh host. Scheduled; results will be linked here when complete.               |
| Durability drill (`durability-sync-commit`) | **Pending**      | Kill-primary test confirming zero loss for synchronously-committed user-data transactions. Scheduled.                            |

> **Validation pending.** Numbers above are bounded by configured
> infrastructure. The end-to-end cold-rebuild and durability drills have not
> yet been executed; once they complete, this section will be updated with
> dated links to the artifacts and the numbers re-affirmed or revised.

## Review process

- Operations performs a quarterly review (next: 2026-08-15).
- An **out-of-cycle review** is triggered by any failed rehearsal, any
  production incident that exceeded RTO or RPO, or any infrastructure change
  that affects the durability or archiving path.
- Each review produces a new effective date and either re-affirms or revises
  the numbers via a tracked change.

## Out of scope

- Frontend availability and search latency — covered by service-level
  objectives, not by RTO/RPO.
- Per-scraper completeness — covered by scraper-health objectives.
- Cross-region failover — Landomo is single-region; the commitment is
  rebuild, not active-active failover.
