# Features

Everything 9eye does today, grouped by part. Each group links to its full page. Planned work is in the
[roadmap](roadmap.md), not here.

## Channels and companies

- Many companies in one installation; one person can belong to several, with a role in each, and switch
  company from the top bar without signing in again.
- Channels with a name, code, frame rate (23.976, 24, 25, 29.97 drop-frame, 30, 50, 59.94 fps),
  broadcast day start, first weekday, optional time zone (IANA name) and date locale.
- A main playlist on every channel and an optional ads playlist; channels without ads are fully supported.
- Channel defaults: default break list, shortest break, age logo position, default playout export and
  the exports it allows, EPG types, BXF times in UTC.
- Safe channel changes: frame rate and day start lock while layouts or block types exist; a first
  weekday that existing layouts do not fit is refused and the layouts are listed; turning the ads
  playlist off is refused while it is in use. "What can change" and "Used by" show it all on the page.
- → [Settings](guide/settings.md)

## Media

- Five levels: **categories → titles → items → cuts → parts**, each with its own columns and form.
- Item fields include episode (chapter), code (from the media source's pattern when left empty), length,
  starts / expires dates, media status (Ready / Not ready), media and proxy availability, external id,
  channels, countries, languages, genres, synopsis, EPG description, notes and custom fields.
- Timecodes in the company's media frame rate.
- **Create series**: numbered episodes of a title in one go, each with a cut of equal parts.
- **Regenerate** a cut's parts as equal parts; **Create from layout** copies a ticked item.
- **Bulk edit** of many rows by conditions (set a value, or clear a field), with a safe **Delete** that
  first checks what uses the rows and deletes nothing while anything does.
- **Related items**: stings before and after (per channel), graphics, allowed and rejected time windows,
  product codes for ads — on a category, title or item, inherited downwards.
- **Graphics** mode: graphic sources, templates and objects.
- **Rotation lists** mode: lists with their items in order; create, clone, add items, shuffle.
- Expired titles and items can be hidden.
- → [Media](guide/media.md)

## Layouts

- Main and ads layouts per channel, each valid between two dates and on chosen weekdays; several
  layouts per channel over time; new, clone, rename, change dates, delete.
- A **week grid** in the channel's own week: blocks in their group's colour, drag and drop to add, move
  or (with Ctrl / Alt) copy, place-by-click mode, eight zoom levels, undo and redo, one Save.
- **Block types** library: in date, all dates, or other channels' types; new types one at a time or a
  numbered series; group, colour, length, valid dates and weekdays, gap filling, note.
- **Linked breaks**: each programme block lists the ads-layout breaks that interrupt it, in order, with
  their capacity; add by picking (never by typing names), reorder, open in the ads layout.
- **Break lists**: a channel's saved sets of breaks by position, used for new blocks and applied to many
  blocks at once ("Apply to other blocks…") — all or nothing.
- **Copy this day to…** other days, **Add a block on this day**, make a day active or not.
- **Repeat a time range…**: repeat an hour's blocks across the day on chosen days, creating the block
  types it needs, all or nothing, with a live preview.
- Print. Optimistic locking: a layout saved by someone else since is never overwritten.
- → [Layouts](guide/layouts.md)

## Scheduling

- **Plans** in five modes: Series, Programmes, Trailers, Stings, Graphics; on one channel or several.
- Plan settings: name, colour, dates, first episode to place, start again when episodes run out,
  limits (maximum airings, total expected), allowed and rejected time windows.
- A **week calendar** of the channel's layout with the plan's first airings and repeats, other plans'
  programmes, linked breaks and block names; zoom; a **table view** with bulk edit.
- Block by block: add a first airing, add repeats of earlier airings, change the episode or what a
  repeat repeats, plays per block, block colour, remove.
- **Auto-place** inside the allowed time windows; **Copy week to the whole plan**; **Rotation** for
  trailers, stings and graphics (plays per day and share per item); **Split**, **Move airings** to
  another plan, **Shift airings** (episodes earlier or later), **Replace items**, **Refresh durations**,
  **Duplicate**, **Clear all airings**, **Delete**.
- Conflicts with other plans are named, never hidden; drafts are left out of the playlist.
- **Report** per item and per week; the plan list with search, filters, progress, "needs attention",
  columns, print and CSV export.
- → [Scheduling](guide/scheduling.md)

## Playlist

- **Weeks** tab: a year of months, each week's seven days with their state (draft, approved,
  reconciled, not active) and block count; **Create weeks** for one week or a run, from the layouts,
  with a check list before anything is made (all or nothing); rename and delete weeks.
- **Day** tab: the broadcast day to the frame — blocks with planned start and length, real start and
  length, gap or overlap; rows with clock time, TC in / out, duration, category, episode, media state.
- **Pull into this day**: Program placements, Break events and Rotation lists (main playlist);
  Campaigns and Rotation lists (ads playlist) — each "only what is missing" or "all again".
- **Steps for this day** and **issues**, each issue with the step that fixes it.
- Edit by hand: add items, stings, notes and linked breaks; cut, copy, paste, delete, move up and down;
  undo and redo.
- **Auto-place ads** with break positions, room and "never back to back" rules, an **Unplaced ads
  report** with the reason for every spot that did not fit, and **Manual ads**.
- **Approve** a day for air (it becomes read-only) and **Reopen** it; **Export to the playout** as a
  Playout XML file.
- → [Playlist](guide/playlist.md)

## Ads

- **Clients**: advertisers and agencies with addresses, contacts, VAT number, notes and timing margin.
- **Deals**: client, dates, currency, deal value, channels, notes, and totals (spots booked, in
  playlists, aired).
- **Campaigns**: one per channel of a deal, draft or confirmed, with the ads (spots) they may book.
- A **week board** of the campaign channel's real breaks: book with a click, select many breaks and act
  on all, same breaks on every day, hours shown, booked only, previous / next week.
- **Book spots…** in bulk over a date range: breaks by day of the week, position, plays, and which spot
  goes where (rotate over the breaks, or the same spot everywhere).
- Company-wide **break positions** with a default, an order, colours and a price modifier.
- → [Ads](guide/ads.md)

## AI

- **MCP server** at `/api/mcp` (Streamable HTTP) and over stdio, with **79 tools** named after the work:
  read, preview, apply at the previewed version, and undo. → [MCP](mcp.md), [tool reference](mcp-tools.md)
- **Personal access tokens** per person, app and company, with an expiry and their own narrower limits;
  only their SHA-256 is stored.
- **What AI may do**: one table per company — Media, Layouts, Scheduling, Playlist, Ads, Channels ×
  Read, Change, Create and delete, Approve, Export — each Allowed, Ask first or Off; presets Read only,
  Drafts, Full. → [What AI may do](ai-access.md)
- **Agents**: as many as a company wants, from a gallery or empty; each with a job, parts, channels, a
  model (Claude, ChatGPT or Grok, on the company's own key), a role, a skill, memory, routines, limits.
- **Chat** with each agent; **rooms** where agents hand work to each other (at most 3 deep); the agent
  panel in every page; **routines** at a time or on an event.
- **Waiting for you**: every change an agent prepares, and every *Ask first* change of an AI app, waits
  as a card with its preview; approve, reject, undo; approving a day for air asks twice.
- → [AI agents](ai-agents.md)

## Platform

- E-mail and password sign-in (scrypt), session cookie, five wrong tries lock the sign-in for 15 minutes.
- Roles as module × action × channel scope, with five built-in roles.
- Company isolation in the data layer; secrets encrypted at rest (AES-256-GCM); an audit log of every
  change, shown in **Settings › Activity** with filters for people and AI apps.
- Light and Dark themes, Calm and Compact density, a phone layout with a bottom tab bar.
- A one-command Docker demo with fictional sample companies.
- → [Security](security.md), [Installation](installation.md)
