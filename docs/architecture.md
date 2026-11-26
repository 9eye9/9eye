# Architecture

9eye is one TypeScript repository (npm workspaces) with four parts:

| Folder | Package | What |
|---|---|---|
| [`packages/core/`](../packages/core/) | `@9eye/core` | The rules screen and server must agree on: frames and timecode, weeks, layouts, plan operations, filling and checking a day, day edits, export files, ids, roles and exporters |
| [`apps/api/`](../apps/api/) | `@9eye/api` | The Express 5 API with Prisma 6 on PostgreSQL 16, the MCP server and the agent runner |
| [`apps/web/`](../apps/web/) | `@9eye/web` | The React 19 web app; `src/ui` is the design system, `e2e/` the Playwright tests |
| [`apps/site/`](../apps/site/) | `@9eye/site` | The public website (Astro, static) |

```mermaid
flowchart LR
  subgraph Clients
    W["Web app<br/>React 19 · Vite · Tailwind · Radix"]
    AI["AI apps<br/>Claude · ChatGPT · own agents"]
  end
  subgraph API["API — Express 5 · Prisma 6"]
    R["REST /api<br/>a role check on every route"]
    M["MCP /api/mcp<br/>personal access tokens"]
    G["Agent runner<br/>routines · change cards"]
  end
  C["@9eye/core<br/>shared rules"]
  DB[("PostgreSQL 16<br/>company isolation")]
  LLM["The company's own<br/>Claude / ChatGPT / Grok key"]
  P["Playout<br/>Playout XML file"]
  W --> R
  AI --> M
  R --> DB
  M --> DB
  G --> LLM
  G --> M
  C -. same rules .- R
  C -. same rules .- W
  R --> P
```

## The web app

React 19 with React Router 7, TanStack Query for server state, Tailwind CSS 4 and Radix primitives,
built with Vite. Every page is drawn from one design system in `apps/web/src/ui` (Light and Dark themes,
Calm and Compact density; decisions [0003](decisions/0003-ui-design-system.md) and
[0009](decisions/0009-calm-ui.md)). Editors (layouts, plans, days, campaign weeks) keep an in-page draft
with undo and redo, and send it on **Save** with the version they started from.

In development the web app runs on `127.0.0.1:4101` and sends `/api` to the API on `127.0.0.1:4100`.

## The API

Express 5 on Node.js 20.19+, Prisma 6 on PostgreSQL 16, zod for every request body.

- **Sign-in**: a session cookie; every route except `/api/health` and `/api/auth/*` needs one.
- **The company** of a request is the `X-Tenant: <short name>` header; it must be one the person can
  open.
- **Roles on every route**: `src/rules.ts` maps each route to the grant it needs (module × action, and
  the channel it touches).
- **Company isolation** in one place, `src/db.ts`: every query on a company-owned table gets the current
  company's id, and fails without one.
- **The audit log**: `src/audit.ts` records every change, by a person, an AI app or an agent.

### REST routes

| Area | Routes |
|---|---|
| Sign-in and me | `POST /auth/sign-in`, `POST /auth/sign-out`, `GET /auth/me`, `GET /tenants`, `GET /me/ai-access`, `POST /me/ai-tokens`, `DELETE /me/ai-tokens/:id` |
| Channels | `GET/POST /channels`, `GET/PUT /channels/:id`, `GET /channels/:id/usage` |
| Layouts | `GET /channels/:id/templates`, `POST /templates`, `GET/PUT/DELETE /templates/:id`, `POST /templates/:id/clone`; block types and groups `GET/POST /block-types`, `POST /block-types/bulk`, `PATCH/DELETE /block-types/:id`, `GET /block-groups`; break lists `GET/POST /channels/:id/break-lists`, `PATCH/DELETE /break-lists/:id` |
| Weeks and days | `GET /channels/:id/weeks`, `POST /channels/:id/weeks/check`, `POST /channels/:id/weeks`, `GET/PATCH/DELETE /weeks/:id`; `GET /channels/:id/days/:date`, `GET /channels/:id/days/:date/export`, `PUT /days/:id`, `POST /days/:id/run`, `POST /days/:id/publish`, `POST /days/:id/unpublish`, `POST /days/catalog-rows`, `GET /rotation-lists` |
| Media | `/catalog/types`, `/catalog/contents/:id/productions`, `/catalog/search`, `/catalog/lookups`, `/catalog/columns/:level`, `/catalog/items/:level[/:id]`, `/catalog/delete-check/:level`, `/catalog/delete/:level`, `/catalog/bulk-edit/:level`, `/catalog/contents/:id/next-episode`, `/catalog/contents/:id/series`, `/catalog/productions/:id/segmentations`, `/catalog/segmentations/:id/regenerate`, `/catalog/rotation-lists/:id/{clone,items,shuffle}`, `/catalog/relations/:level/:id` |
| Scheduling | `GET /channels/:id/orders`, `GET /channels/:id/schedule-week`, `GET /channels/:id/main-template`, `POST /orders`, `GET/PUT/DELETE /orders/:id`, `GET /orders/:id/occupied`, `POST /orders/:id/duplicate`, `POST /orders/:id/split`, `GET /orders/:id/move-targets`, `POST /orders/:id/move` |
| Ads | `/commercials/clients[/:id]`, `/commercials/contracts[/:id]`, `POST /commercials/contracts/:id/orders`, `GET/PUT/DELETE /commercials/orders/:id`, `GET/PUT /commercials/orders/:id/week`, `POST /commercials/orders/:id/book` |
| Settings | `/admin/companies`, `/admin/roles[/:id]`, `/admin/users[/:id]`, `/admin/break-positions`, `/admin/connections[/:id]`, `/admin/ai-access`, `/admin/ai-tokens[/:id]`, `/admin/activity`, `/admin/ai-providers[/:provider]` |
| Agents | `GET/POST /agents`, `GET/PUT/DELETE /agents/:id`, `/agents/:id/chat`, `/agents/:id/routines`, `/agents/:id/runs`, `DELETE /agents/:id/memory/:memoryId`; `GET /agents/changes`, `POST /agents/changes/:id/{approve,reject,undo}`, `GET /agents/changes/:id/day`; `POST /agents/messages/:id/skill`; `PUT/DELETE /agents/routines/:id`, `POST /agents/routines/:id/run`; `POST /agents/runs/:id/stop`; `POST /agents/rooms`, `GET/PUT/DELETE /agents/rooms/:id`, `POST /agents/rooms/:id/messages` |
| Health | `GET /health` |

(All under `/api`. Code names keep older words: `templates` are layouts, `orders` plans, `commercials/
contracts` deals, `commercials/orders` campaigns, `catalog` Media.)

### The MCP server

`/api/mcp` speaks the Model Context Protocol over Streamable HTTP, stateless; `scripts/mcp-stdio.ts` serves
the same tools over stdio. A request carries a personal access token (`Authorization: Bearer 9eye_pat_…`);
the server looks up its SHA-256, and acts as the token's person in the token's company, with that person's
role, the company's AI access table and the token's own table. Each tool is defined once
(`apps/api/src/mcp/`), calls the same services as the REST API, and returns plain text a model reads well.
Change tools preview, apply at a version, and record a change id for `undo_change`. See [mcp.md](mcp.md)
and [decision 0023](decisions/0023-mcp-server.md).

### The agent runner

Agents run inside the API process (`apps/api/src/agents/`):

- `runner.ts` runs one agent's loop: the system prompt (job, skill, memory, parts, rules, 9eye's words),
  the last 30 messages of the room or chat, and the tools its parts give; the model thinks at the
  provider and the tools run in process, at most the agent's step limit, within its monthly token limit.
- `providers.ts` has one adapter per provider: Claude through the Anthropic SDK, ChatGPT through the
  OpenAI SDK, Grok through the OpenAI SDK at xAI's address.
- `service.ts` keeps agents, rooms, messages, runs and **change cards**; approving one applies the tool at
  the previewed version with what both the agent and the approver may do.
- `routines.ts` checks every 30 seconds for routines that are due, and listens for events
  (`src/events.ts`: a week created, a campaign confirmed).

See [decision 0024](decisions/0024-agents.md) and [0025](decisions/0025-ai-permissions.md).

## The data model

The tables are in [`apps/api/prisma/schema.prisma`](../apps/api/prisma/schema.prisma); every model and
field says what it is, and [design/data-model.md](design/data-model.md) draws the picture.

- **Integer frames** for every length and time; a time in a day is frames from the channel's day start.
  Dates are plain dates (the broadcast day's label).
- **UUID v7** ids; a **version** on every editable whole (layout, day, plan, campaign, …) for optimistic
  locking.
- **Company isolation**: `tenant_id` on every company-owned table, added by the data layer.
- **Soft deletes** where other rows may point at a row; an append-only **audit_event** table.
- **All or nothing**: bulk operations run in one transaction.

Main groups of models:

| Part | Models |
|---|---|
| Platform | `Tenant`, `User`, `Membership`, `Role`, `RoleGrant`, `RoleScope`, `Session`, `AccessToken`, `AuditEvent`, `Connection` |
| Channels and layouts | `Channel`, `ChannelPlaylist`, `BlockGroup`, `BlockType`, `Template`, `TemplateBlock`, `LinkedBreak`, `BreakList` |
| Media | `ContentType`, `Content`, `Production`, `Segmentation`, `Segment`, `Source`, `RotationList`, `RotationListItem`, `GraphicSource`, `GraphicTemplate`, `GraphicObject`, `TimeWindow`, `ProductCode`, `CatalogRelation`, `CustomField`, … |
| Weeks and days | `Week`, `DayPlaylist`, `PlaylistBlock`, `PlaylistEvent` |
| Scheduling and ads | `Order`, `OrderChannel`, `OrderItem`, `Airing`, `AiringItem`, `Client`, `Contract`, `ContractChannel`, `BreakPosition` |
| AI | `AiProvider`, `Agent`, `AgentMemory`, `AgentSkillVersion`, `AgentRoom`, `AgentMessage`, `AgentRun`, `AgentChange`, `AgentRoutine` |

## The time model

Frame rates 23.976, 24, 25, 29.97 drop-frame, 30, 50 and 59.94 fps; timecode `HH:MM:SS:FF` (`;FF` on
drop-frame). Each channel has its own broadcast day start (rows after midnight belong to the day before),
its own first weekday, and an optional IANA time zone (without one, times are wall-clock). Media's
timecodes use the company's own media frame rate; a channel's playlists count in the channel's. See
[decision 0004](decisions/0004-time-model.md).

## Tests

- `packages/core`: unit tests of the rules (Vitest).
- `apps/api`: integration tests against a real PostgreSQL database (`nineeye_test`), one file at a time.
- `apps/web`: unit tests, and 17 Playwright suites that drive the real app in a browser.
- `npm test` runs the name check first, then core, API and web tests. Together over 300 tests.

## Decisions

Why it is built this way — one global product, the time model, configurable channels, tenancy and roles,
the calm UI, layouts with linked breaks, sign-in, the MCP server, agents, AI permissions — is written down
in [decisions/](decisions/README.md).
