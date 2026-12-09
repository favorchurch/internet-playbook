# AGENTS.md — Workspace Root

Instructions for AI agents modifying or working within this repository.

---

## Workspace Directory Structure

- **`/` (Root)**
  - **`README.md`** — The *Favor Manila Internet Team — Master SOP*. This is the single source of truth for operational procedures, schedules, volunteer roles, credentials, and troubleshooting.
  - **`AGENTS.md`** — This file (root-level developer and agent rules).
- **`Internet Schematic/`** — Subfolder for reference assets (floor plans, network topology/stream diagrams, and slides).
  - **`README.md`** — Annotation layer for local assets.
  - **`AGENTS.md`** — Instructions specific to updating `Internet Schematic/README.md` and maintaining asset consistency.
  - **`slide-generator/`** — Node.js utility for generating slides.

---

## General Rules for Agents

### 1. Package Management
- Always use **`pnpm`** (never `npm` or `yarn`) when installing or modifying dependencies.
- Run `pnpm install` after modifying dependencies to ensure `pnpm-lock.yaml` is kept up to date.

### 2. Testing & Validating NextJS
- For Next.js/React applications (e.g., inside `slide-generator/`), validate changes by running **lint tests only**. Do not run full production builds to save time.

### 3. Credential Updates
- Master credentials live in root `README.md` §11.
- Before modifying or displaying credentials, verify against active code/configs and the referenced Google Sheets.
- When password rotations occur:
  1. Update the credentials table in root `README.md` §11.
  2. Add an entry to the version history in root `README.md` §12.
  3. **Do not** modify the WiFi tables in `Internet Schematic/README.md` Slides 7 and 11, as those are kept as deprecated historical records.

### 4. Updating Documentation
- Maintain strict separation between operational procedures (root `README.md`) and asset/diagram descriptions (`Internet Schematic/README.md`).
- Follow the specific updating procedures in [Internet Schematic/AGENTS.md](file:///Users/rico/Documents/Claude/Projects/Tech Team/Internet Schematic/AGENTS.md) when working inside that folder.

<!-- favor-review-policy:start -->
## Mandatory Favor PR review

Every pull request in this repository **MUST** be reviewed by Favor Review, the canonical PR review service, by posting the PR comment `/review` (default reviewer). Use `gh pr comment <n> --body "/review"`.

- **MUST NOT** replace it with self-review, a locally dispatched reviewer, a subagent, a direct model call or `@claude review`. These may supplement it only.
- **MUST** honor an explicit reviewer choice with the documented syntax: `/review codex`, `/review sonnet`, `/review opus`, `/review sonnet sub`, `/review opus sub` (default is `/review` or `/review shared`). Never switch reviewer silently.
- **MUST** confirm the published review is for the PR's current HEAD and base, and resolve blocking findings before merging. After any push, request the review again with the same command.
- **MUST** fail visibly: if the review fails, is unavailable, or the reviewer's subscription is exhausted, say so on the PR and stop. Do not merge on an acknowledgement alone. Only if the service is genuinely unavailable for this repository and repository policy permits another independent review may you use one, recorded on the PR as a **bootstrap exception** (never called a Favor Review).
- Reviews never authorize a merge by themselves; branch protection, required checks and deployment rules still apply.

Full instructions: the `favor-review` skill in https://github.com/favorchurch/favor-skills and https://github.com/favorchurch/favor-review/blob/main/docs/USAGE.md.
<!-- favor-review-policy:end -->
