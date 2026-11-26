# Roadmap

What is planned and **not built yet**. Many of these already have a place in the app — a menu item, a
section in Settings, a channel setting — that says it comes later. There are no dates; contributions are
welcome (see [CONTRIBUTING.md](../CONTRIBUTING.md)).

## Larger parts

- **As-run and reconciliation** — air logs from playout matched against the playlist, with the channel's
  reconciliation timing margin and each client's timing margin; days marked reconciled; broadcast history
  and "aired" counts for deals from them. (The **As-run** menu item and the Reconciled day state are
  there; the matching is not.)
- **Reports** — the Reports page.
- **More exports** — BXF, BXF Amagi, CSV, QMS, Nexio and ADC playout files (they can already be chosen
  on a channel, and their file names are known), **XMLTV EPG** ("Download EPG…"), automatic exports,
  custom exports, file systems and catch-up platforms.
- **MAM adapters** — media status, play, proxy and resync from a media asset management system through an
  adapter; connections in Settings › Plugins and MAM that are actually tested.
- **Sign-in security** — two-step sign-in (TOTP), changing and resetting a password on a page (invited
  people set their own), single sign-on, suspend and resume, a read-only "view as", channel sets.
- **Sales and billing** — prices, ad rates and invoices (break positions already have a price modifier).

## Playlist

- A week's own grid: **Open week**, one-off changes to one week, **Copy this day…**, **Copy week to other
  channels…**.
- **Columns & checks…**, and the tools **Search & change…**, **Clone…**, **Remove invalid placements…**,
  **Sync linked breaks…**, **Refresh from Media…**.
- Pulling in **Acquisitions**, **Stings** and **Graphics**; adding a **Rotation list** or a **Graphic**
  row; **Auto-place trailers**.
- **Playlist checks** assigned per channel (custom validation rules).

## Scheduling, Layouts and Media

- Rights bundles, pricing, clash codes and custom fields on plans.
- Limits per category on block types.
- **Schedule content to platforms** (a non-linear module).

## Channels and Settings

- **Time-shifted feeds** (+1 h, East / West) made from a channel's master schedule (decided in
  [0004](decisions/0004-time-model.md)).
- Settings sections that say "later": Overview, Channel groups, Related channels, External channels,
  Time-zone changes, Clash codes, Time windows, Playlist checks, Logos, Secondary events, Sources,
  Categories, Metadata entities, Metadata lists, Custom exports, Automatic exports, File systems,
  Catch-up platforms, Ratings, Rating targets, Configuration, Task viewer, Workflows, Custom events.
- The channel's **rotation list for gaps** and **channel group** settings.

## AI

- **"Sign in with 9eye"** for ChatGPT and claude.ai, which connect over the internet with a sign-in rather
  than a token, once an installation runs on its own public address.
- Previews of agents' changes on the pages of Scheduling, Ads, Media and Layouts (today on Playlist ›
  Day).
- Describing a new agent in words and letting it draft its own skill.
- A **Rights watcher** agent in the gallery, once rights data is in the tools.

## Platform

- **Search** across the app (Ctrl K) and a **Home** page.
- PostgreSQL **row-level security** as a second guard for company isolation.
- A packaged production setup (see [Installation](installation.md#running-it-for-real)).
