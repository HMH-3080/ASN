---
date: 2026-12-22
type: fix
scope: deps
summary: Bump Phoenix, Postgrex, hpax, decimal and ws to clear security advisories
breaking: false
---

# Bump dependencies to clear security advisories

## Change

- `services/event-broker`, `services/chat-service`, and `services/social-api`:
  `phoenix 1.8.17 -> 1.8.19`, `postgrex 0.22.4 -> 0.23.1`,
  `hpax 1.1.0 -> 1.1.1`, `decimal 3.2.0 -> 3.2.1`. Lockfiles regenerated.
- Root `bun.lock`: `ws 8.22.1 -> 8.23.0` (transitive via `happy-dom`).
- `hpax` and `decimal` arrive transitively via `bandit`/`postgrex`; the
  constraints in `mix.exs` were already wide enough, so only lockfiles changed
  for those two.

## Why

`mix hex.audit` was failing on `main` with live advisories:

- `phoenix 1.8.17`: `EEF-CVE-2026-121807` (HIGH) — fixed in 1.8.19.
- `postgrex 0.22.4`: `139965` (LOW) and `151446` (HIGH) — fixed in 0.23.1.
- `hpax 1.1.0`: three MEDIUM advisories reached through `bandit` — fixed in 1.1.1.
- `decimal 3.2.0`: MEDIUM — fixed in 3.2.1.
- `ws 8.22.1`: MEDIUM (Bun audit) — fixed in 8.23.0.

All bumps stay inside the existing `~>` constraints, so no `mix.exs` requirement
changed. These are lockfile-level regressions the audit gate rejects, and the
Security workflow runs on `pull_request`, so the fix must land before the red
status on `main` propagates.

## Verification

- `mix hex.audit` for all three services — no advisories.
- `bun audit` — no vulnerabilities (177 packages).
- `mix compile` — all three services.
- `mix test` — event-broker 109 passed, chat-service 151 passed, social-api 20 passed.
- `mix format --check-formatted` on the three services — clean.

## Follow-ups

- None. Re-run PR CI to confirm the Security workflow turns green on this branch.
