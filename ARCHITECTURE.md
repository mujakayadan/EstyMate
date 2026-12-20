# Esty Mate architecture

Players use separate browsers. A host shares a four-character code or a `/?room=CODE` link. Each browser sends its own estimates. The socket server decides when to reveal the answer and how to award points.

## Runtime

```mermaid
flowchart LR
    H[Host browser] -->|Load game| W[Next.js on 43127]
    G[Guest browser] -->|Open invite| W
    H <-->|Commands and state| S[Socket.IO on 43128]
    G <-->|Commands and state| S
    S --> M[RoomManager]
    M --> R[(In-memory rooms and socket index)]
    M --> Q[Question bank]
```

| Component | Responsibility |
| --- | --- |
| [Game client](src/components/game/esty-mate-game.tsx) | Collect names and estimates, display the current phase and show host controls. |
| [Socket endpoint](src/lib/socket-url.ts) | Use the configured browser endpoint or the page protocol and hostname on port 43128. |
| [Event contract](src/lib/game.ts) | Define commands, acknowledgements and public room snapshots shared by client and server. |
| [Socket server](server/socket.ts) | Handle events, return acknowledgements for create and join, emit `room_state` and report failures through `error_message`. |
| [Room manager](server/rooms.ts) | Associate sockets with players, check host permissions, manage membership, score guesses and construct each viewer’s snapshot. |
| [Question bank](src/lib/questions.ts) | Supply 30 questions, player limits and the eight-round match length. |

## Match lifecycle

```mermaid
stateDiagram-v2
    [*] --> lobby : create_room
    lobby --> lobby : join_room
    lobby --> estimating : host starts
    estimating --> reveal : all active guesses in or host reveals early
    reveal --> scoreboard : host advances
    scoreboard --> estimating : next question
    scoreboard --> finished : final round complete
```

1. The lobby accepts up to six connected players. Only the host can send a successful `start_game`, with at least two players. The server shuffles a copy of the bank and draws eight questions without replacement.
2. During `estimating`, each player can lock one finite number with `submit_guess`. The server rounds it to an integer. Snapshots show who has guessed and withhold the answer and guess values.
3. The last required submission triggers scoring. The host can also send `advance` once a connected player has guessed. Each connected guess at the minimum absolute distance earns one point, including ties.
4. The host advances through the reveal and scoreboard. The next round clears guesses and keeps scores. Round eight ends at the final standings.

Leaving removes a lobby player or marks a participant disconnected during play. Hosting passes to another connected player when possible. The last departure removes the room. A new socket cannot reclaim a seat mid-match. A socket process restart clears every room.

## Launch requirements

Room membership must bound state delivery. Before opening shared play, verify that simultaneous games, departures and room changes never deliver another room’s state. Track this in [#8](https://github.com/mujakayadan/EstyMate/issues/8). A code is an invitation, not an identity credential.

## Deployment target

The [platform diagram](docs/adr/0002-hosting.md) shows separate preview and production services. The [workflows](.github/workflows) check changes, manage releases and sync branches. Hosting is tracked separately in [#9](https://github.com/mujakayadan/EstyMate/issues/9).

The [room model decision](docs/adr/0001-rooms.md) covers storage and scaling limits. Use the [runbook](docs/runbook.md) for configuration, smoke checks and recovery. See [TODO](TODO.md) for priorities.
