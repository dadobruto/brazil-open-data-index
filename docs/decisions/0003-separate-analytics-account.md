# 0003 — Use a separate general-purpose analytics account

- Date: 2026-11-29
- Status: Accepted

## Context
The owner wants this project and future independent projects managed outside an existing
project-specific analytics account.

## Decision
Use a separate general-purpose GoatCounter account, created manually by the owner.
The first site code is `brazil-open-data-index`, matching the deployed tracker.
Additional projects can use separate site codes under this new account.

## Consequences
- This project's dashboard and counts remain tied to its own site code.
- Account emails and credentials stay outside this public repo.
- The app uses the public `/count` endpoint; no analytics API token is required.
