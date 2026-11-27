# SeattleBuilds (`.github`) — Agent Instructions

This repository holds the GitHub organization profile (`profile/README.md`), org-wide community health defaults (`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`), and reusable **Link-and-Override** templates for `github.com/seattlebuilds`.

---

## Core Contract

- **Canonical Playbook Lives in `seattlebuilds/seattlebuilds.ai`:** Do not duplicate long-form playbook prose here. Link back to `https://seattlebuilds.ai/vocabulary/`, `https://seattlebuilds.ai/standards/`, and `https://seattlebuilds.ai/adopt/`.
- **Zero-Friction Reuse (CC0 1.0):** All templates in `ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE.md`, and `templates/CONTRIBUTING.starter.md` are dedicated under **CC0 1.0 Public Domain** so participating orgs (`tuesday.sh`, `SureThingNet`, SURF cohorts, Seattle Secure AI Alliance repos) can adopt them without friction.
- **Stay in Sync:** Whenever `templates/CONTRIBUTING.starter.md` changes, mirror the update inside `seattlebuilds.ai/adopt.md`.
- **YAML Integrity:** Validate `ISSUE_TEMPLATE/*.yml` before committing.
- **Line Endings:** Always write LF (`\n`), never CRLF (`\r\n`).
- **Git Workflow:** Always `git pull --rebase origin main` before editing; commits are shared between WSL `agy` CLI and Windows editorial sessions.
