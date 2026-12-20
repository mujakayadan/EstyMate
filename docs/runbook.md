# Esty Mate runbook

## Start locally

Use Node 24 from [.node-version](../.node-version). From the repository root run these commands.

```sh
npm ci
npm run dev
```

Open http://127.0.0.1:43127. The [development runner](../server/dev.ts) starts both services. For a second device, use the host’s reachable LAN address, set the matching web origin and allow access to both ports on a trusted network.

| Variable | Default | Where to set it |
| --- | --- | --- |
| `HOST` | `0.0.0.0` | Listen address for the combined runner and standalone socket process |
| `PORT` | `43127` | Web port for the combined runner |
| `SOCKET_PORT` | `43128` | Socket listener |
| `WEB_ORIGIN` | `http://127.0.0.1:<PORT>` | Socket service, including the browser scheme and any nonstandard port |
| `NEXT_PUBLIC_SOCKET_URL` | Page protocol and hostname on port 43128 | Web environment before starting development or building for deployment |
| `SMOKE_WEB_URL` | `http://127.0.0.1:43127` | Browser test terminal |
| `SMOKE_SOCKET_URL` | `http://127.0.0.1:43128` | Room test terminal |

Changing `SOCKET_PORT` also requires setting the public browser endpoint and the room test URL. A browser on another device resolves loopback to itself.

## Verify a running pair

Run from a second terminal. Install Chromium once per Playwright browser version.

```sh
npm run smoke:rooms
npx playwright install chromium
npm run smoke:browsers
```

The socket check prints `SMOKE OK` after two clients reach reveal. The browser check prints `BROWSER SMOKE OK` after host and guest see the reveal. For release verification, play through finals on two devices and check that a second room remains independent. See [launch requirements](../ARCHITECTURE.md#launch-requirements).

## Deploy the planned environments

1. Follow the [platform diagram](adr/0002-hosting.md). Start in preview with the `dev` revision. Configure a single always-on socket process with its web origin and internal listening port. Route the HTTPS socket endpoint to that port with WebSocket upgrades enabled.
2. Install with `npm ci --include=dev` and start the socket service with `npm run dev:socket`. This script runs the standalone entry point with `tsx`, a development dependency. The web build and `npm start` alone provide no socket process.
3. Set `NEXT_PUBLIC_SOCKET_URL` to the public HTTPS socket origin before building Next.js on Vercel. Set `WEB_ORIGIN` on the socket host to the exact HTTPS web origin. Keep credentials out of public build variables.
4. Point the smoke variables at preview and run both checks. Confirm the browser connects to preview and that production has separate room state. Repeat on the promoted `main` revision using production settings.

## Diagnose and recover

| Symptom | Action |
| --- | --- |
| `EADDRINUSE` | In PowerShell inspect `Get-NetTCPConnection -LocalPort 43127,43128 -State Listen` and identify the owning PID with `Get-Process -Id <PID>`. Reuse a verified service or choose unused ports. A passing smoke check can hit an older process. |
| Page loads but invites fail | Check the actual browser socket URL, TLS certificate, proxy upgrade support and web origin. An HTTP GET to the socket root should return `Esty Mate socket server`. Run the room smoke to verify the protocol. |
| Room disappears | Check service restarts, endpoint selection and replica count. Create a new room and share a fresh link. Lost scores cannot be restored. |
| Release regression | Pause rollout. Restore the last verified web build and compatible socket revision with the same environment settings. Announce room loss before restarting the socket service. Repeat both smoke checks and verify an invite from another device. |

## GitOps

Work branches target `dev`. Promote `dev` to `main` by pull request. On pushes to `main`, [release-please](../.github/workflows/release-please.yml) manages eligible releases and [branch sync](../.github/workflows/sync-main-to-dev.yml) opens a PR when `dev` lacks commits from `main`. Merge sync PRs with a merge commit to preserve ancestry.

Both workflows use the repository Actions secret `GITOPS_TOKEN` when available and otherwise use the workflow token. To configure automation, create an expiring [fine-grained token](https://github.com/settings/personal-access-tokens/new) limited to EstyMate with read and write access to Contents and Pull requests. Save it directly in [Actions secrets](https://github.com/mujakayadan/EstyMate/settings/secrets/actions). Keep the value out of logs, issues and chat.

Check the next newly opened automation PR for `pr-policy` and `verify`. For an existing PR, inspect Actions for runs awaiting approval. Replacing the secret does not replay an earlier event. Rotate before expiry by replacing the secret, verifying a new run and revoking the superseded token.
