# Realtime Canvas

**A collaborative whiteboard built around ordered operations, conflict handling, and resumable synchronization.**

Realtime Canvas lets multiple people draw, edit, and move objects in a shared room. The engineering focus is the synchronization layer: concurrent changes are ordered consistently, durable operations are persisted, and reconnecting clients recover from the last sequence they observed.

**Repository:** https://github.com/Shivraj098/Realtime-Canvas

## Why this project exists

Collaborative editing is not just a matter of broadcasting pointer events. Clients can disconnect, retry messages, receive updates out of order, and edit different fields of the same object simultaneously. This project explores how to preserve a consistent shared state under those conditions.

## Product capabilities

- Shared rooms identified through a room token in the URL.
- Rectangle, ellipse, diamond, triangle, line, arrow, free-text, and shape-label editing.
- Move, resize, recolour, duplicate, and delete interactions.
- Live cursors and ephemeral drag previews.
- Reconnect and catch-up from a last-seen room sequence.
- PNG export, keyboard shortcuts, light/dark themes, and accessible shape/control labels.

## Synchronization design

### Authoritative ordering

The server assigns accepted operations a Hybrid Logical Clock timestamp and a monotonically increasing sequence number per room. Client timestamps may only nudge the server clock within a bounded time window; they do not determine the final order.

### Field-level conflict resolution

Shape attributes are reconciled as independent last-writer-wins registers. A position update and a colour update can therefore both be retained when they affect different fields. Deletions leave tombstones so that replayed older create operations do not resurrect removed objects.

The same shared operation-application logic is used by the client and server to avoid divergent conflict semantics.

### Durable log and reconnect recovery

Accepted operations are written to a SQLite write-ahead-logged operation store. A unique room/operation identifier constraint makes retries idempotent. Reconnecting clients provide their last-seen sequence and receive only the missing operations; a full snapshot is used when incremental catch-up is not valid. Periodic snapshots bound reconstruction work.

### Optimistic client state

The client renders server-confirmed state with its unacknowledged local operation queue applied on top. If an operation is rejected, the pending operation is removed and the view converges back to confirmed state without a full rollback.

Durable state-changing operations and ephemeral presence/preview messages use separate paths and rate limits.

## Architecture

```mermaid
flowchart TD
  C1[Browser client A] --> WS[WebSocket gateway]
  C2[Browser client B] --> WS
  WS --> V[Zod frame validation]
  V --> O[Server ordering and room sequence]
  O --> DB[(SQLite operation log and snapshots)]
  O --> B[Broadcast durable operation]
  B --> C1
  B --> C2
  C1 -->|last seen sequence on reconnect| WS
  WS -->|missing operations or snapshot| C1
  C1 --> SH[Shared operation reducer]
  C2 --> SH
```

## Reliability and hardening

The server includes frame validation, token-bucket rate limits, connection/room/shape limits, heartbeats, idle-room eviction, an Origin allowlist, a health endpoint, and graceful shutdown handling. Room identifiers are high-entropy access tokens; anyone holding a room URL can join, so rooms are not private user accounts or authenticated workspaces.

## Technology

| Area | Technologies |
|---|---|
| Client | TypeScript, Vite |
| Server | Node.js, TypeScript, WebSocket (`ws`) |
| Shared domain | TypeScript shared workspace |
| Validation | Zod |
| Persistence | SQLite via `better-sqlite3` |
| Testing | Vitest, fast-check, Playwright |
| Build and quality | npm workspaces, esbuild, ESLint, Prettier, GitHub Actions, Docker |

## Getting started

### Requirements

- Node.js 22.12 or newer
- npm

### Install

```bash
git clone https://github.com/Shivraj098/Realtime-Canvas.git
cd Realtime-Canvas
npm ci
```

Start the WebSocket server and browser client in separate terminals:

```bash
npm run dev -w server
npm run dev -w client
```

Open http://localhost:5173 in two browser windows and share the room URL between them. The local operation database is created under `server/data/` and is ignored by Git.

To run the quality checks:

```bash
npm run lint
npm run format:check
npm run typecheck
npm run test
npm run build
npm run e2e
```

## Repository layout

```text
shared/   Wire types, Hybrid Logical Clock and shared operation reducer
server/   WebSocket gateway, validation, room state, SQLite log and limits
client/   Vite interface, canvas interactions, rendering and sync state machine
docs/     Client internals and deployment notes
```

## Deployment

The repository includes Docker and Vercel configuration plus deployment notes in [docs/deployment.md](docs/deployment.md). No live demo URL is currently recorded in the repository metadata or README, so this document does not claim a public demo.

## License

The repository includes a [LICENSE](LICENSE) file.
