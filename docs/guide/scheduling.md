# Scheduling

**Scheduling** (top menu) places Media into a channel's layout blocks over a period of time. Each set of
placements is a **plan**: "Harbor Nights, season 2, weekdays at 21:00, repeats the next afternoon", or
"these trailers, twice in every evening block". Filling a day in Playlist then puts the confirmed plans'
airings into the day.

## Plans and their modes

| Mode | For | How it places |
|---|---|---|
| **Series** | Series | Items air in list order: each new first airing takes the next episode |
| **Programmes** | Films, shows, news | Chosen items on chosen days and blocks |
| **Trailers** | Trailers, idents and music clips | Rotated through blocks, a number of plays per block |
| **Stings** | Opening and closing elements | Around programmes |
| **Graphics** | Logos, tickers, age ratings (Media › Graphics) | On-screen graphics in blocks |

A plan is **Draft** or **Confirmed**. Drafts are left out of the playlist; only confirmed plans are
placed when a day is filled.

A plan can run on **more than one channel**: one item list, each channel placed on its own layout.

### A plan's settings

- **Name**, **colour**, **dates** (start and end), its channels.
- **Items** from Media — a title brings all its episodes in order.
- **First episode to place**, and **Start again when episodes run out** (series).
- **Limits**: maximum airings and the total airings expected.
- **Time windows**: allowed windows (none: anywhere) and rejected windows — what auto-place and rotation
  keep to.

## The plan list

`/scheduling` lists a channel's plans for chosen dates: name, mode, status, dates, what it does **this
week**, **progress** (for a series, "12 of 26 aired"), and **needs attention** with the reason. Search
and filter by mode and status; **Columns…**, **Print** and **Export the list…** (CSV). Each plan's menu
has **Open**, **Duplicate…**, **Split…**, **Report** and **Delete…**. **New plan** starts one.

## A new plan

**New plan** asks for the mode, the channel (and **+ Channel** for a multi-channel plan), the name, the
dates, the first episode and the limits, and shows the channel's week as it is — empty blocks, confirmed
programmes, layout blocks — so the plan is made in context. It is created as a draft.

## The plan page

The plan opens on the channel's week: the layout's blocks with this plan's **first airings** and
**repeats**, and (if chosen) other plans' programmes, linked breaks and block names. Move week by week,
zoom, switch to a **Table** of the week's airings, or to the **Report**. Undo and redo cover every change;
**Save** keeps them. If someone else saved the plan since you opened it, the page offers to reload.

### Block by block

Clicking a block opens it on the right:

- **Add first airing** (series and programmes), choosing the item; or **Change episode…**.
- **Add a repeat** of an earlier airing (from the previous days), or **Change what it repeats…**.
- **Plays in this block** (trailers, stings, graphics): fewer or more.
- **Other plans in this block** — named, never hidden.
- **Block colour in this plan**, **Open first airing**, **Remove**, **Delete this plan's airings here**.

**Quick placement** (plan menu) turns clicks on blocks into new first airings — or into repeats of a
chosen first airing.

### The plan menu

| Action | What it does |
|---|---|
| **Copy week to the whole plan** | One complete week of the channel is copied over every other week of the plan. In series mode each new first airing takes the next episode; repeats follow their first airing. If any airing cannot be placed, nothing changes |
| **Auto-place…** | Fills the plan from its settings, replacing its airings on the channel. Series and programmes: every free block inside the allowed time windows, day by day, takes the next item (it needs at least one allowed window); blocks another programme plan holds are skipped. Trailers, stings, graphics: a number of plays of the whole list in every block inside the windows |
| **Rotation…** | Trailers, stings, graphics: plays per day and a share per item (shares add up to 100 %; the first 100 items rotate); the placement is replaced on every day of the plan, or nothing changes if the plays do not fit |
| **Split plan…** | Ends the plan the day before a date; the rest continues in a new plan with the same settings and items |
| **Move airings…** | Moves the airings of some items (first airings with their repeats) into another plan of the same kind, dates and channels |
| **Shift airings…** | Moves episodes a number of airing days later or earlier; the days and blocks stay, the episodes move |
| **Replace items…** | Puts one item in place of others from a date, optionally only in some block types; the new item may come from Media |
| **Refresh durations** | Reads the items' lengths from Media again |
| **Duplicate plan…** | A new draft with the same settings, items and airings |
| **Report** | Per item and per week: lengths and totals; printable |
| **Clear all airings…** / **Delete plan…** | Asks first |

Copy week, auto-place, replace, shift, refresh durations and clear change the open plan as an undoable
step; split, move and duplicate work on the saved plan and ask you to save first.

### Table view

The week's airings as rows (date, block, episode or item, day, time), with **Select all**, **Bulk edit…**
(keep each airing's block or item, or set new ones) and **Delete**.

## Conflicts

A block holds one programme plan at a time. When a placement would land where another plan already
airs, the page names that plan and refuses or skips the block, rather than overwriting it silently.

## The agent on this page

With *Read and change* on Scheduling, an agent can prepare new plans, changes, placements (auto, copy
week, rotation, block by block, repeats), removals, episode shifts, item replacements, moves,
duplicates, splits, deletes and confirmations — each a change card a person approves. A preview lists
what changes in the airings: `+` new, `−` taken out, `~` changed, with day, block time and episode.

## With MCP

Read: `list_plans`, `get_plan`. Change: `create_plan`, `edit_plan`, `place_airings` (modes: auto,
copy_week, rotation, blocks one by one, repeats), `remove_airings`, `shift_episodes`, `replace_items`,
`move_airings`, `duplicate_plan`, `split_plan`, `delete_plan`, `confirm_plan`. See the
[tool reference](../mcp-tools.md#scheduling).

## Not built yet

Rights bundles, pricing, clash codes and custom fields on plans come with their modules. See the
[roadmap](../roadmap.md).
