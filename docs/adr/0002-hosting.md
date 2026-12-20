# ADR 0002 — Separate the web and socket services

**Accepted deployment target.** Provisioning and verification are tracked in [#9](https://github.com/mujakayadan/EstyMate/issues/9).

## Decision

Use Vercel for the Next.js UI. Run one always-on Node.js socket service per environment so connections and [room state](0001-rooms.md) remain together. Use a stable preview web origin for the socket configuration.

```mermaid
flowchart TB
    subgraph Preview
        D[dev] --> PW[Vercel preview]
        D --> PS[Preview socket service]
        PB[Preview browsers] -->|HTTPS| PW
        PB <-->|Socket.IO over TLS| PS
        PS --> PR[(Preview rooms)]
    end
    subgraph Production
        M[main] --> W[Vercel production]
        M --> S[Production socket service]
        B[Player browsers] -->|HTTPS| W
        B <-->|Socket.IO over TLS| S
        S --> R[(Production rooms)]
    end
```

## Consequences

Set each web build’s public socket URL to its paired service. Configure the service with the matching browser origin. Keep each environment’s room state independent. Verify protocol compatibility before releasing either component because players may still have an earlier web build open.

The socket host must support long-lived connections, TLS termination and WebSocket upgrades. Select a provider and validate these requirements in preview before production. Follow the [runbook](../runbook.md) for rollout and recovery.
