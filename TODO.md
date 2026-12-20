# Esty Mate delivery checklist

GitHub issues hold progress and verification evidence. Update this checklist when the matching acceptance checks pass.

## Before shared play

- [ ] [#8 — Verify concurrent rooms and complete matches](https://github.com/mujakayadan/EstyMate/issues/8). Run two independent games through eight rounds. Verify isolation, tied scores, host transfer and cleanup in CI.

## Before production

- [ ] [#10 — Verify automated PR checks](https://github.com/mujakayadan/EstyMate/issues/10). Confirm sync and release PRs start policy and CI checks automatically. Record workflow links and arrange credential rotation privately.
- [ ] [#9 — Provision preview and production](https://github.com/mujakayadan/EstyMate/issues/9). Choose the socket host, pair each web build with its own service and test TLS, WebSocket upgrades and environment isolation. Verify a two-device match and rehearse rollback in preview before promoting.

See the [architecture](ARCHITECTURE.md) and [operations runbook](docs/runbook.md).
