# ADR 0001 — Anonymous rooms in one socket process

**Accepted for v1.** Players need a short path from an invite to a shared game. A match lasts eight rounds and requires no account.

## Decision

Keep room state and the socket-to-player index in one Node.js process per environment. The server validates host actions, draws questions and scores rounds. Browsers render snapshots. Display names are temporary and can repeat.

## Consequences

- An active room depends on its process. Restarts end matches and require a new invitation. Schedule maintenance between sessions where practical.
- Keep a single socket replica. Independent replicas cannot agree on room membership or scores. Web instances can scale independently.
- Accounts, persistent rankings, custom question authoring, spectators, late joins and native clients are outside v1.

Revisit storage if matches must survive restarts. Revisit shared state and event delivery together if one socket process cannot handle measured demand.
