# Overview

**9eye** plans what TV channels put on air. It holds a channel's media, draws its week of programme
blocks and ad breaks, places series and programmes into those blocks, books advertisers' spots into the
breaks, and builds each broadcast day as a frame-accurate playlist that is checked, approved by a person
and exported to playout. AI apps and 9eye's own agents can do the same work, under the same rules as
people, and every change they prepare can wait for a person's approval.

It is a web app for a team: traffic operators, programme schedulers, sales, and the administrators who
set up channels. One installation serves many companies, and each company many channels.

9eye is open source under the [AGPL-3.0 license](../LICENSE).

## Who it is for

- **Linear TV channels** with programme schedules and sold ad breaks.
- **FAST and streaming channels** that run the same kind of schedule.
- **Public and non-commercial channels** that fill breaks with trailers, stings and fillers instead of ads
  (a channel can have no ads playlist at all).
- **Groups that run many channels** in one or several companies.

## The ideas everything rests on

- **Frames, not seconds.** Every length and time is a whole number of frames at the channel's frame rate:
  23.976, 24, 25, 29.97 drop-frame, 30, 50 or 59.94 fps. Times show as timecode (`HH:MM:SS:FF`, or
  `HH:MM:SS;FF` on drop-frame channels).
- **The broadcast day.** Each channel's day starts at its own time (06:00, for example) and runs past
  midnight; what airs at 02:00 belongs to the day before. A day is named by its broadcast date.
- **The channel's own week.** Each channel says which weekday its week starts on, and every week,
  layout and grid follows it.
- **Settings, not code.** What differs between channels — frame rate, day start, week start, time zone,
  ads or no ads, breaks, export format — is a channel setting.
- **A person decides.** Changes are previewed before they are saved; days go on air only when a person
  approves them; AI changes can be held until a person approves them.
- **All or nothing.** Bulk operations (creating weeks, repeating a time range, copying a plan's week,
  applying breaks to many blocks) either succeed completely or change nothing, and say why.

## How a broadcast day is made

```mermaid
flowchart LR
  M["Media<br/>what can air"] --> S["Scheduling<br/>plans place titles<br/>in blocks"]
  L["Layouts<br/>the week of blocks<br/>and ad breaks"] --> S
  L --> W["Playlist › Weeks<br/>dated weeks made<br/>from layouts"]
  A["Ads<br/>deals and campaigns<br/>book spots in breaks"] --> D
  S --> D["Playlist › Day<br/>filled, checked,<br/>approved"]
  W --> D
  D --> X["Playout file<br/>Playout XML"]
```

1. **Media** holds everything that can air: categories (series, films, trailers, ads, …), their titles,
   each title's items (episodes or versions), and each item's cuts and parts with timecodes. Rotation
   lists hold the fillers that fill free time. → [Media](guide/media.md)
2. **Layouts** draw a channel's week: blocks of block types on each weekday, valid between two dates.
   A channel with ads has a main layout and an ads layout; the ads layout's blocks are the ad breaks, and
   each programme block links the breaks that interrupt it. → [Layouts](guide/layouts.md)
3. **Scheduling** places titles into the layout's blocks over a date range with **plans**: a series plan
   airs episodes in order, with first airings and repeats; programme, trailer, sting and graphics plans
   have their own ways of placing. A plan is a draft until it is confirmed. → [Scheduling](guide/scheduling.md)
4. **Ads** records clients and deals, and each deal's campaigns book spots into the breaks of the ads
   playlist. → [Ads](guide/ads.md)
5. **Playlist** creates dated **weeks** from the layouts, then fills each **day** step by step: the
   confirmed plans' airings (programme placements), the booked spots (break events), and fillers from
   rotation lists for the time left. The day shows planned and real start times, gaps and overruns,
   and lists what is still wrong. A person **approves** the day, and it is exported as a playout file.
   → [Playlist](guide/playlist.md)

Every step can also be done by an AI app over [MCP](mcp.md) or by one of 9eye's
[agents](ai-agents.md), within the company's [AI access table](ai-access.md).

## The screens

The top menu holds **Media, Layouts, Scheduling, Playlist, Ads** and **Agents** (with a count of what
waits for a person). **As-run** and **Reports** are in the menu and say they come later. The account
menu holds **AI access** (your tokens), **Settings** (for administrators), the **Light / Dark** theme and
the **Calm / Compact** density. The company switcher sits at the left of the top bar. On a phone, the
main parts are in a bottom tab bar.

Media, Layouts, Scheduling, Playlist and Ads each have an **Agent** button in their header that opens
the agents of that part beside the page.

## What it is built with

TypeScript throughout: a React 19 web app, an Express 5 API with Prisma 6 on PostgreSQL 16, and a shared
`@9eye/core` package that holds the rules the screen and the server must agree on (timecode, weeks,
layouts, plan operations, filling a day, export files). See [Architecture](architecture.md).

## What it does not do yet

As-run logs and reconciliation, reports, export formats other than Playout XML, EPG export, MAM
connections, two-step sign-in and invoicing are planned. See the [roadmap](roadmap.md).
