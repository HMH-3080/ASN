---
date: 2026-12-23
type: security
scope: services
summary: Bump plug to 1.21.0 in all three services to clear CVE-2026-155471
breaking: false
adr: -
contracts: -
---

# Bump plug to 1.21.0 to clear CVE-2026-155471

## Change

- `services/chat-service/mix.lock`
- `services/event-broker/mix.lock`
- `services/social-api/mix.lock`

`plug` 1.20.6 -> 1.21.0 in each service lockfile. No `mix.exs` change is needed: the existing `~> 1.14` constraint already permits 1.21.0.

## Why

`Plug.Upload.random_file/1` created upload directories with default permissions, so any local user could read files uploaded by visitors (CVE-2026-155471 / GHSA-98gh-x2cw-f3v8 / EEF-CVE-2026-155471, LOW). The advisory was published on 2026-12-22, after PR #1 merged, which is why the Security workflow went red on the merge commit even though the phoenix/postgrex fixes were in.

## Verification

- `mix hex.audit` in `services/chat-service`, `services/event-broker` and `services/social-api` -> "No retired or security advisory packages found" (Elixir 1.20.5 / OTP 29 in the `elixir:latest` container, after `mix local.hex --force` and `mix deps.get`).
- `mix deps.update plug` upgraded only the `plug` entry in each lockfile (no other dependency moved).

## Follow-ups

- None. Re-run the `Security` workflow on `main` to confirm it goes green.
