# MCP tool reference

All **79 tools** of the 9eye MCP server — 17 that read and 62 that change — with what
each does, the cell of the company's [AI access table](ai-access.md) that governs it, which agent part
gives it to an [agent](ai-agents.md), and its inputs. To connect an app, see [mcp.md](mcp.md).

This page is generated from the server's own `tools/list`, so the descriptions are the ones an AI
model reads.

## How the change tools work

- **Preview first.** Every change tool takes `apply` (default `false`): without it, the tool only
  answers what *would* change and what stops it; nothing is saved. With `apply: true` it does it. An
  AI app should show its person the preview and apply only after they agree. (`apply` is left out of
  the tables below.)
- **At the version it showed.** Things with a version (days, plans, campaigns, clients, titles, …)
  are changed only if they are still at the version the preview showed; otherwise the apply is
  refused, and a new preview shows what changed.
- **Undo.** Every applied change answers a **change id**. `undo_change` puts it back while nobody has
  changed that thing since.
- **Ask first.** Where the company's table says *Ask first* for a tool's cell, `apply: true` saves the
  change as waiting in **Agents › Waiting for you** and answers that a person must approve it in 9eye.
- **Off.** Where the cell is Off, the tool is not offered at all.
- **The person's role** is checked by every tool, as on the pages.
- **Agents** get the tools of their parts; their change tools only prepare change cards for a person.
- Answers are plain text a model reads well: clock times, lengths as timecode at the channel's
  frame rate, and the ids and codes ("row 3f9a1c2e", "airing 3f9a1c2e", "block 7c0d2e11") the next
  call needs.

## Contents

- [Every part](#every-part) — `list_channels`, `undo_change`
- [Channels and layouts](#channels-and-layouts) — `get_layout`, `get_channel`, `edit_layout`, `edit_channel`, `rename_layout`, `edit_block_type`, `edit_break_list`, `edit_break_positions`, `create_channel`, `create_layout`, `clone_layout`, `delete_layout`, `create_block_type`, `delete_block_type`, `create_break_list`, `delete_break_list`
- [Scheduling](#scheduling) — `list_plans`, `get_plan`, `edit_plan`, `place_airings`, `remove_airings`, `shift_episodes`, `replace_items`, `move_airings`, `create_plan`, `duplicate_plan`, `split_plan`, `delete_plan`, `confirm_plan`
- [Playlist](#playlist) — `get_day_playlist`, `check_day`, `list_weeks`, `fill_day`, `edit_day`, `rename_week`, `create_weeks`, `delete_week`, `approve_day`, `reopen_day`, `export_day`
- [Ads](#ads) — `list_deals`, `get_deal`, `get_campaign`, `list_clients`, `book_campaign_spots`, `remove_campaign_spots`, `edit_client`, `edit_deal`, `edit_campaign`, `create_client`, `delete_client`, `create_deal`, `delete_deal`, `create_campaigns`, `delete_campaign`, `confirm_campaign`
- [Media](#media) — `search_media`, `list_categories`, `get_title`, `get_rotation_lists`, `edit_media`, `add_to_rotation_list`, `edit_category`, `edit_title`, `recut`, `edit_rotation_list`, `shuffle_rotation_list`, `edit_relations`, `create_category`, `create_title`, `create_item`, `create_episodes`, `delete_media`, `create_cut`, `create_rotation_list`, `clone_rotation_list`, `delete_rotation_list`

## Every part

### `list_channels`

**List channels** · reads · AI access cell: always (while AI is on) · agents: every agent

The channels you can open in this company: code, frame rate, day start, current broadcast day and playlists.

### `undo_change`

**Undo a change** · changes · AI access cell: always (while AI is on) · agents: people undo agents’ changes on their cards

Put back what one applied change of a write tool made, by its change id — only while nobody has changed that day, layout, item, list, campaign or week since. Rotation lists keep the place the saves gave them.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `change` | string | yes | The change id the write tool answered with. |

## Channels and layouts

### `get_layout`

**Layout** · reads · AI access cell: Layouts › Read · agents: Layouts › Read

A channel's layout: its blocks on each weekday (start, length, block type, gap filling, linked breaks, and the code edit_layout names it by), the block types it can use, its version. Default: the layout valid today.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `layout` | string |  | Its name or id. |

### `get_channel`

**Channel settings** · reads · AI access cell: Channels › Read · agents: AI apps only (agents have no Channels part)

One channel's settings (name, code, frame rate, day start, first weekday, time zone, ads playlist, default break list, shortest break, version), its layouts with their dates and versions, and its break lists.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |

### `edit_layout`

**Change a layout** · changes, with a preview first · AI access cell: Layouts › Change · agents: Layouts › Read and change

Change the blocks of a channel's layout: add a block of a block type at a time on chosen weekdays, take a block out, move it to another time, or change its length. Blocks are named by the code get_layout shows ("block 7c0d2e11"). Weeks made already keep their blocks; the weeks made from now on follow the layout. Preview first: it lists the changes and every problem. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `layout` | string |  | Its name or id. Default: the layout valid today. |
| `changes` | object {op, block_type, at, weekdays, length} or object {op, block} or object {op, block, at} or object {op, block, length} list | yes | Done in this order. |
| `version` | integer |  |  |

### `edit_channel`

**Change a channel** · changes, with a preview first · AI access cell: Channels › Change · agents: AI apps only (agents have no Channels part)

Change a channel's settings: name, code, time zone, date format, day start, first weekday, shortest break, default break list. Preview first; applying checks it against the channel's layouts and weeks (a change they do not allow is refused, with why). undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `name` | string |  |  |
| `code` | string |  |  |
| `time_zone` | string or null |  | An IANA time zone, e.g. Asia/Tehran; null = none. |
| `date_locale` | string |  |  |
| `day_start` | string |  | HH:MM |
| `week_start` | string |  |  |
| `shortest_break` | string |  | HH:MM:SS:FF |
| `default_break_list` | string or null |  | A break list name or id; null = none. |
| `version` | integer |  |  |

### `rename_layout`

**Rename a layout, or change its dates** · changes, with a preview first · AI access cell: Layouts › Change · agents: Layouts › Read and change

Change a layout's name, the dates it is valid, or the weekdays it is active. Its blocks stay. Preview first. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `layout` | string | yes | Its name or id. |
| `name` | string |  |  |
| `valid_from` | date |  |  |
| `valid_to` | date |  |  |
| `weekdays` | list of `Sun` \| `Mon` \| `Tue` \| `Wed` \| `Thu` \| `Fri` \| `Sat` |  | The weekdays it is active. |
| `version` | integer |  |  |

### `edit_block_type`

**Change a block type** · changes, with a preview first · AI access cell: Layouts › Change · agents: Layouts › Read and change

Change a block type: its name, length, colour, dates, weekdays, gap filling, note. Layouts' blocks keep their own length. Preview first. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `block_type` | string | yes | Its name or id. |
| `name` | string |  |  |
| `length` | string |  | HH:MM:SS:FF |
| `color` | string |  |  |
| `valid_from` | date |  |  |
| `valid_to` | date |  |  |
| `weekdays` | list of `Sun` \| `Mon` \| `Tue` \| `Wed` \| `Thu` \| `Fri` \| `Sat` |  | The weekdays it may be used on. Default: every day. |
| `fill_gaps` | boolean |  | Its free time is filled from a rotation list. |
| `opens_with_break` | boolean |  |  |
| `note` | string |  |  |

### `edit_break_list`

**Change a break list** · changes, with a preview first · AI access cell: Layouts › Change · agents: Layouts › Read and change

Rename a break list or change its positions. Preview first. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `list` | string | yes | Its name or id. |
| `name` | string |  |  |
| `positions` | integer list |  | The break positions of the list, in order (1 = first). |

### `edit_break_positions`

**Change break positions** · changes, with a preview first · AI access cell: Channels › Change · agents: AI apps only (agents have no Channels part)

Change the company's break positions (where in a break a spot may be booked: "First", "Last", …): add one, rename one, make one the default, or take one out that no booking uses. Preview first. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `add` | string list |  | New positions, by name, at the end. |
| `rename` | object {from, to} list |  |  |
| `remove` | string list |  | Positions to take out, by name. |
| `default` | string |  | The position that is the default. |

### `create_channel`

**Create a channel** · changes, with a preview first · AI access cell: Channels › Create and delete · agents: AI apps only (agents have no Channels part)

Create a channel with its main playlist (and an ads playlist when it has ads). Preview first. undo_change can put it back while nobody changes it since. (undo removes it while nothing uses it)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `name` | string | yes |  |
| `code` | string | yes | 1–20 letters, digits, "-" or "_": used in export file names. |
| `frame_rate` | `24` \| `25` \| `30` \| `50` \| `23.976` \| `29.97df` \| `59.94df` |  | Default: `"25"`. |
| `day_start` | string |  | When its broadcast day starts, HH:MM. Default: `"06:00"`. |
| `week_start` | string |  | The first weekday of its weeks. Default: `"Saturday"`. |
| `ads` | boolean |  | It has an ads playlist (breaks with spots). Default: `true`. |

### `create_layout`

**Create a layout** · changes, with a preview first · AI access cell: Layouts › Create and delete · agents: Layouts › Read and change

Create an empty layout for a channel's playlist, valid between two dates (whole weeks: from the channel's first weekday to the day before). Then edit_layout puts blocks in it. Preview first. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `name` | string | yes |  |
| `valid_from` | date | yes | First day, the channel's first weekday. |
| `valid_to` | date | yes | Last day, the day before the first weekday. |

### `clone_layout`

**Clone a layout** · changes, with a preview first · AI access cell: Layouts › Create and delete · agents: Layouts › Read and change

Copy a layout with all its blocks under a new name and dates. Preview first. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `layout` | string | yes | The layout to copy: its name or id. |
| `name` | string | yes |  |
| `valid_from` | date | yes |  |
| `valid_to` | date | yes |  |

### `delete_layout`

**Delete a layout** · changes, with a preview first · AI access cell: Layouts › Create and delete · agents: Layouts › Read and change

Delete a layout. Weeks made from it keep their blocks. Preview first. undo_change brings it back.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `layout` | string | yes | Its name or id. |

### `create_block_type`

**Create a block type** · changes, with a preview first · AI access cell: Layouts › Create and delete · agents: Layouts › Read and change

Create a block type for a channel's playlist (what a layout's blocks are made of): a name, a length, a group. Preview first. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `name` | string | yes |  |
| `group` | string | yes | Its block group: an existing one by name, or a new one. |
| `length` | string | yes | HH:MM:SS:FF |
| `color` | string |  |  |
| `valid_from` | date |  |  |
| `valid_to` | date |  |  |
| `weekdays` | list of `Sun` \| `Mon` \| `Tue` \| `Wed` \| `Thu` \| `Fri` \| `Sat` |  | The weekdays it may be used on. Default: every day. |
| `fill_gaps` | boolean |  | Its free time is filled from a rotation list. |
| `opens_with_break` | boolean |  |  |
| `note` | string |  |  |

### `delete_block_type`

**Delete a block type** · changes, with a preview first · AI access cell: Layouts › Create and delete · agents: Layouts › Read and change

Delete a block type that no layout uses. Preview first. undo_change brings it back.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `block_type` | string | yes | Its name or id. |

### `create_break_list`

**Create a break list** · changes, with a preview first · AI access cell: Layouts › Create and delete · agents: Layouts › Read and change

Create a break list for a channel with an ads playlist (which linked breaks a block offers). Preview first. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `name` | string | yes |  |
| `positions` | integer list | yes | The break positions of the list, in order (1 = first). |

### `delete_break_list`

**Delete a break list** · changes, with a preview first · AI access cell: Layouts › Create and delete · agents: Layouts › Read and change

Delete a break list. Preview first. undo_change makes it again.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `list` | string | yes | Its name or id. |

## Scheduling

### `list_plans`

**List plans** · reads · AI access cell: Scheduling › Read · agents: Scheduling › Read

A channel's Scheduling plans (which titles air in which blocks): kind, status, dates, items, this week's first airings and repeats, the last airing, and any issue.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `query` | string |  | Only plans whose name contains these words. |

### `get_plan`

**Plan** · reads · AI access cell: Scheduling › Read · agents: Scheduling › Read

One Scheduling plan in full: its settings (kind, status, dates, limits, time windows), its items with their places ("item 3"), the blocks of its layout, and its airings in a span of days, each with its code ("airing 3f9a1c2e") — the names the plan tools take.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `plan` | string | yes | The plan: its name or id (list_plans shows them). |
| `from` | date |  | The first day of airings to list. Default: this week, or the plan's first or last week when it is not running. |
| `days` | integer |  | How many days of airings to list. Default: `7`. |

### `edit_plan`

**Change a plan** · changes, with a preview first · AI access cell: Scheduling › Change · agents: Scheduling › Read and change

Change a plan's settings and items: name, dates, colour, the first episode, start again, limits, time windows; add items from Media or take out items no airing uses. Only what is given changes. Preview first; apply saves at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `plan` | string | yes | The plan: its name or id (list_plans shows them). |
| `name` | string |  |  |
| `from` | date |  | A new first day. |
| `to` | date |  | A new last day. |
| `colour` | string |  |  |
| `first_item` | string |  | Series: the episode to place first ("item 3", …), or "none" for the first of the list. |
| `start_again` | boolean |  |  |
| `max_airings` | integer or null |  | null = no limit. |
| `total_airings` | integer or null |  | null = not set. |
| `allowed_times` | object {days, from, to} list |  | Replaces the list. Times are clock times of the channel; a block is inside when it starts inside. |
| `never_times` | object {days, from, to} list |  | Replaces the list. Times are clock times of the channel; a block is inside when it starts inside. |
| `add_items` | string list |  | Items of Media to add at the end of the list. |
| `remove_items` | string list |  | Items of the plan to take out (only ones no airing uses). |
| `version` | integer |  | With apply: the plan version the preview showed. |

### `place_airings`

**Place airings** · changes, with a preview first · AI access cell: Scheduling › Change · agents: Scheduling › Read and change

Place a plan's airings on a channel — auto: every free block inside its time windows takes the next item (trailers, stings, graphics: plays of the whole list in every block), replacing its airings on that channel; copy_week: one complete week copied over every other week of the plan; rotation (trailers, stings, graphics): plays a day spread over the blocks, each item by its share; blocks: first airings in chosen blocks; repeats: repeats of one first airing. Preview first; apply saves at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `plan` | string | yes | The plan: its name or id (list_plans shows them). |
| `how` | `auto` \| `copy_week` \| `rotation` \| `blocks` \| `repeats` | yes |  |
| `plays_per_block` | integer |  | auto, for trailers, stings and graphics: plays of the list in every block. Default: `1`. |
| `week` | date |  | copy_week: the first day of a complete week of the plan, whose airings are copied over every other week. |
| `plays_per_day` | integer |  | rotation: plays a day. |
| `shares` | object {item, percent} list |  | rotation: each item's share in percent, adding up to 100. Default: the same for every item. |
| `blocks` | object {date, block, item, plays} list |  | blocks and repeats: the days and blocks. |
| `repeat_of` | string |  | repeats: the first airing to repeat. |
| `version` | integer |  | With apply: the plan version the preview showed. |

### `remove_airings`

**Take out airings** · changes, with a preview first · AI access cell: Scheduling › Change · agents: Scheduling › Read and change

Take airings out of a plan on a channel: by their codes, or every airing in a span of days and/or in some blocks; a first airing takes its repeats with it. Preview first; apply saves at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `plan` | string | yes | The plan: its name or id (list_plans shows them). |
| `airings` | string list |  | The airings, by code. |
| `from` | date |  | Every airing from this day… |
| `to` | date |  | …to this day (default: the plan’s first / last day). |
| `blocks` | string list |  | Only in these blocks. |
| `repeats_only` | boolean |  | Only repeats; first airings stay. Default: `false`. |
| `version` | integer |  | With apply: the plan version the preview showed. |

### `shift_episodes`

**Move episodes along the airing days** · changes, with a preview first · AI access cell: Scheduling › Change · agents: Scheduling › Read and change

Series and programmes: move the episodes along the plan's airing days — the days and blocks stay, the episodes move. by > 0: the chosen first airing and every one after it go that many airing days later (new days continue the weekly pattern at the end); by < 0: it and every one before it go earlier. Preview first; apply saves at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `plan` | string | yes | The plan: its name or id (list_plans shows them). |
| `from_airing` | string | yes | The first airing where the move starts. |
| `by` | integer | yes | Airing days: 2 = two airing days later, -1 = one earlier. |
| `version` | integer |  | With apply: the plan version the preview showed. |

### `replace_items`

**Replace items** · changes, with a preview first · AI access cell: Scheduling › Change · agents: Scheduling › Read and change

Put one item in place of others in a plan's airings, from / to a day, optionally only in some blocks. The new item may be one of the plan or come from Media (it joins the list). Preview first; apply saves at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `plan` | string | yes | The plan: its name or id (list_plans shows them). |
| `items` | string list | yes | The items of the plan to replace. |
| `with` | string | yes | The new item: one of the plan ("item 3", …), or an item of Media by id or code. |
| `from` | date |  |  |
| `to` | date |  |  |
| `blocks` | string list |  |  |
| `version` | integer |  | With apply: the plan version the preview showed. |

### `move_airings`

**Move airings to another plan** · changes, with a preview first · AI access cell: Scheduling › Change · agents: Scheduling › Read and change

Move the airings of some items (their first airings with their repeats) into another plan with the same dates, channels and kind; the items join its list. All or nothing; a block the other plan holds on that day stops it. Preview first; apply needs both versions the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `plan` | string | yes | The plan: its name or id (list_plans shows them). |
| `items` | string list | yes | Items of this plan whose airings move. |
| `to_plan` | string | yes | The other plan: its name or id. |
| `version` | integer |  | With apply: the plan version the preview showed. |
| `to_version` | integer |  | With apply: the other plan's version the preview showed. |

### `create_plan`

**Create a plan** · changes, with a preview first · AI access cell: Scheduling › Create and delete · agents: Scheduling › Read and change

Create a Scheduling plan on a channel: a draft, born with its items and no airings (place_airings places them). Preview first. undo_change can put it back while nobody changes it since. (undo deletes it)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `name` | string | yes |  |
| `kind` | `series` \| `programmes` \| `trailers` \| `stings` \| `graphics` | yes | series: episodes in order, one in each first airing, with repeats; programmes: titles placed block by block; trailers, stings, graphics: played in turn in the blocks. |
| `from` | date | yes | The first day, YYYY-MM-DD. |
| `to` | date | yes | The last day, YYYY-MM-DD. |
| `items` | string list |  | Default: `[]`. |
| `first_item` | string |  | Series: the episode to place first (one of the items). Default: the first. |
| `start_again` | boolean |  | Series: start the list again when it runs out. Default: `false`. |
| `max_airings` | integer or null |  | The most airings it may place (series: first airings; else plays). Default: `null`. |
| `total_airings` | integer or null |  | Default: `null`. |
| `allowed_times` | object {days, from, to} list |  | Where its airings may go; series and programmes need one to place automatically. Replaces the list. Times are clock times of the channel; a block is inside when it starts inside. Default: `[]`. |
| `never_times` | object {days, from, to} list |  | Where they never go. Replaces the list. Times are clock times of the channel; a block is inside when it starts inside. Default: `[]`. |

### `duplicate_plan`

**Duplicate a plan** · changes, with a preview first · AI access cell: Scheduling › Create and delete · agents: Scheduling › Read and change

A new plan with a new name and the same settings, items and airings; it is a draft. Preview first. undo_change can put it back while nobody changes it since. (undo deletes the copy)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `plan` | string | yes | The plan: its name or id (list_plans shows them). |
| `name` | string | yes |  |

### `split_plan`

**Split a plan** · changes, with a preview first · AI access cell: Scheduling › Create and delete · agents: Scheduling › Read and change

End a plan the day before a date; from that day on, the rest goes into a new plan with the same settings and items. All or nothing. Preview first; apply saves at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `plan` | string | yes | The plan: its name or id (list_plans shows them). |
| `date` | date | yes | The first day of the new plan. |
| `name` | string | yes | The name of the new plan. |
| `version` | integer |  | With apply: the plan version the preview showed. |

### `delete_plan`

**Delete a plan** · changes, with a preview first · AI access cell: Scheduling › Create and delete · agents: Scheduling › Read and change

Delete a plan with its items and airings. Preview first; apply needs the version the preview showed. undo_change can put it back while nobody changes it since. (undo brings it back)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `plan` | string | yes | The plan: its name or id (list_plans shows them). |
| `version` | integer |  | With apply: the plan version the preview showed. |

### `confirm_plan`

**Confirm a plan** · changes, with a preview first · AI access cell: Scheduling › Approve · agents: Scheduling › Read and change

Confirm a plan, or put it back to Draft. Confirmed: filling a day's Program placements (fill_day, or Import on the day page) places its airings in the playlist; days stay drafts until a person approves them. Preview first; apply saves at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `plan` | string | yes | The plan: its name or id (list_plans shows them). |
| `confirmed` | boolean |  | true = Confirmed; false = back to Draft. Default: `true`. |
| `version` | integer |  | With apply: the plan version the preview showed. |

## Playlist

### `get_day_playlist`

**Day playlist** · reads · AI access cell: Playlist › Read · agents: Playlist › Read

One broadcast day of a channel: every block with its planned and real start and length, and (rows: true) every row — clock time, length, kind, title, episode, media state, note. Use check_day to see what is wrong with a day.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `date` | date |  | The broadcast day, YYYY-MM-DD. Default: the channel's current broadcast day. |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `rows` | boolean |  | false = blocks only (shorter). Default: `true`. |

### `check_day`

**Check a day** · reads · AI access cell: Playlist › Read · agents: Playlist › Read

What is still to do or wrong on one broadcast day, the same checks as the day page: the steps that fill the day and how far each got, issues (with the step that fixes each), blocks short or over their planned length, and rows whose media is not ready.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `date` | date |  | The broadcast day, YYYY-MM-DD. Default: the channel's current broadcast day. |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |

### `list_weeks`

**List weeks** · reads · AI access cell: Playlist › Read · agents: Playlist › Read

A channel's weeks: number, name, playlist, dates, layout, how many days are approved, drafts or switched off, version and id.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `playlist` | `main` \| `ads` |  | Default: both. |
| `from` | date |  | Weeks from the one holding this day. Default: this week. |
| `weeks` | integer |  | Default: `8`. |

### `fill_day`

**Fill a day** · changes, with a preview first · AI access cell: Playlist › Change · agents: Playlist › Read and change

Run one step that fills a day from what exists, like the day page's Import: Program placements (the airings of confirmed plans), Break events (the spots of each break, from the ads playlist), Rotation lists (fill the blocks' free time), or Campaigns (ads playlist: the booked spots of confirmed campaigns). Preview first: it says what goes in, and what cannot and why. Apply saves the day only if it is still at the version the preview showed. An approved day cannot be changed: a person must reopen it. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `date` | date |  | The broadcast day, YYYY-MM-DD. Default: the channel's current broadcast day. |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `step` | `programs` \| `breaks` \| `rotation` \| `campaigns` | yes | programs and breaks: main playlist; campaigns: ads playlist; rotation: either. |
| `mode` | `missing` \| `all` |  | missing = only what is not in the day yet; all = take out what this step placed before, then place everything again. Default: `"missing"`. |
| `version` | integer |  | The day version the preview showed (needed with apply: true). |

### `edit_day`

**Change rows of a day** · changes, with a preview first · AI access cell: Playlist › Change · agents: Playlist › Read and change

Change rows of one day playlist by hand, as on the day page: replace the item of a row, take rows out, put a catalog item in after a row (or at the end of a block), move a row. Rows are named by the code get_day_playlist shows ("row 3f9a1c2e"), items by their id (search_media). Breaks and gap holders stay as they are. Preview first: it lists every change, the blocks that end short or over, and what stops it. Apply saves only if the day is still at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `date` | date |  | The broadcast day, YYYY-MM-DD. Default: the channel's current broadcast day. |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `changes` | object {op, row, item} or object {op, row} or object {op, item, after, block} or object {op, row, after, block} list | yes | Done in this order. |
| `version` | integer |  |  |

### `rename_week`

**Rename a week** · changes, with a preview first · AI access cell: Playlist › Change · agents: Playlist › Read and change

Give a week of a channel's playlist a new name. Preview first; apply saves at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `date` | date | yes | Any day of the week, YYYY-MM-DD. |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `name` | string | yes |  |
| `version` | integer |  | With apply: the week version the preview showed. |

### `create_weeks`

**Create weeks** · changes, with a preview first · AI access cell: Playlist › Create and delete · agents: Playlist › Read and change

Create the weeks of a channel's playlists from their layouts, so their days can be filled — all or nothing. Preview first: it lists the weeks it would make, and every problem that stops it. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `from_week` | date | yes | The first day of the first week, YYYY-MM-DD (the channel's week-start day). |
| `to_week` | date |  | The first day of the last week. Default: from_week (one week). |
| `playlists` | list of `main` \| `ads` |  | Default: every playlist of the channel. |
| `main_layout` | string |  | Only where several main layouts fit the weeks: its name or id. |
| `ads_layout` | string |  | Only where several ads layouts fit the weeks: its name or id. |

### `delete_week`

**Delete a week** · changes, with a preview first · AI access cell: Playlist › Create and delete · agents: Playlist › Read and change

Delete a week of a channel's playlist with its day playlists — refused while a day of it is approved, reconciled or holds rows. Preview first; apply needs the version the preview showed. undo_change can put it back while nobody changes it since. (undo makes the week again from its layout, with its name)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `date` | date | yes | Any day of the week, YYYY-MM-DD. |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `version` | integer |  | With apply: the week version the preview showed. |

### `approve_day`

**Approve a day for air** · changes, with a preview first · AI access cell: Playlist › Approve · agents: Playlist › Read and change

Approve one day playlist for air, as Approve on the day page: it becomes read-only, ready to export. Preview first: it shows what is still wrong with the day; apply only after the person agrees. Where the change waits for a person in 9eye, they approve a day for air twice. undo_change reopens it while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `date` | date |  | The broadcast day, YYYY-MM-DD. Default: the channel's current broadcast day. |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `version` | integer |  |  |

### `reopen_day`

**Reopen a day** · changes, with a preview first · AI access cell: Playlist › Approve · agents: Playlist › Read and change

Reopen an approved day playlist, so it can change again (it must be approved again before it airs). Preview first. undo_change approves it again while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `date` | date |  | The broadcast day, YYYY-MM-DD. Default: the channel's current broadcast day. |
| `playlist` | `main` \| `ads` |  | main = programmes, trailers and breaks; ads = the spots of each break. Default: `"main"`. |
| `version` | integer |  |  |

### `export_day`

**A day's playout file** · reads · AI access cell: Playlist › Export · agents: Playlist › Read

The playout file of one broadcast day (Playout XML), made from its saved main playlist with the ads in it, as text the app can save under the file name it gives. It changes nothing in 9eye. A draft day can be exported, but only an approved day is ready for air.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `channel` | string | yes | The channel: its name, code or id (list_channels shows them). |
| `date` | date | yes | The broadcast day, YYYY-MM-DD. |
| `format` | `playout-xml` |  | Default: `"playout-xml"`. |

## Ads

### `list_deals`

**List deals** · reads · AI access cell: Ads › Read · agents: Ads › Read

Deals with ad clients: client, dates, channels, campaigns and booked spots. Use get_deal for one deal with its campaigns.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `query` | string |  | Only deals whose name or client contains these words. |
| `on` | date |  | Only deals running on this date (YYYY-MM-DD). |

### `get_deal`

**Get a deal** · reads · AI access cell: Ads › Read · agents: Ads › Read

One deal: client, dates, deal value, notes and its campaigns per channel with their booked spots.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `deal` | string | yes | The deal's id or its exact name (list_deals shows both). |

### `get_campaign`

**Get a campaign** · reads · AI access cell: Ads › Read · agents: Ads › Read

One ad campaign: status, dates, version, channel, its deal and client, the ads it may book with how often each is booked, the breaks it can book into, and the break positions.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `campaign` | string | yes | The campaign: its id or name (get_deal lists them). |

### `list_clients`

**List clients** · reads · AI access cell: Ads › Read · agents: Ads › Read

The ad clients (advertisers and agencies): type, country, contacts, VAT number, tolerance, how many deals, version and id.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `query` | string |  | Only clients whose name has these words. |

### `book_campaign_spots`

**Book campaign spots** · changes, with a preview first · AI access cell: Ads › Change · agents: Ads › Read and change

Book a campaign's ads into the breaks of the ads playlist over a date range (at most 62 days at a time): every chosen break on every chosen day that has it; a break the campaign has booked already keeps its spot. Preview first: it counts the spots and their length, and the breaks a weekday does not have. Apply needs the campaign version from get_campaign or the preview. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `campaign` | string | yes | The campaign: its id or name (get_deal lists them). |
| `from` | date |  | First day. Default: the campaign start. |
| `to` | date |  | Last day. Default: the campaign end. |
| `breaks` | string list |  | Break names as get_campaign lists them. Default: every break, narrowed by break_name_contains and between. |
| `break_name_contains` | string |  | Only breaks whose name contains these words, e.g. "Ad Pod". |
| `between` | object {from, to} |  | Only breaks that start in this clock-time range, "HH:MM" (the broadcast day can run past midnight). |
| `break_in_block` | integer |  | Only the Nth break of each block (2 = the second break of every block), day by day from the layout; breaks, break_name_contains and between narrow it further. |
| `weekdays` | list of `Sun` \| `Mon` \| `Tue` \| `Wed` \| `Thu` \| `Fri` \| `Sat` |  | Default: every day. |
| `ads` | string list |  | "V1", "V2"… as get_campaign lists them, or their ids. Default: all its ads. |
| `spread` | `rotate` \| `same` |  | rotate = the ads take turns over each day's breaks; same = the first ad in every break. Default: `"rotate"`. |
| `position` | string |  | A break position from get_campaign. Default: none. |
| `plays` | integer |  | How many times the spot plays in each break. Default: `1`. |
| `version` | integer |  | The campaign version (needed with apply: true). |

### `remove_campaign_spots`

**Take out campaign spots** · changes, with a preview first · AI access cell: Ads › Change · agents: Ads › Read and change

Take a campaign's booked spots out of breaks over a date range (at most 62 days at a time): every booking it has there, or only in some breaks or weekdays. Preview first: it lists what goes. Apply needs the campaign version. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `campaign` | string | yes | The campaign: its id or name (get_deal lists them). |
| `from` | date |  | First day. Default: the campaign start. |
| `to` | date |  | Last day. Default: the campaign end. |
| `breaks` | string list |  | Only these breaks, by name (get_campaign lists them). |
| `break_name_contains` | string |  | Only breaks whose name contains these words. |
| `weekdays` | list of `Sun` \| `Mon` \| `Tue` \| `Wed` \| `Thu` \| `Fri` \| `Sat` |  | Only these weekdays. Default: every day. |
| `version` | integer |  |  |

### `edit_client`

**Change a client** · changes, with a preview first · AI access cell: Ads › Change · agents: Ads › Read and change

Change an ad client's name, type, country, addresses, contacts, VAT number, notes or tolerance. Only what is given changes. Preview first; apply saves at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `client` | string | yes | The client: its id or name (list_clients shows them). |
| `name` | string |  |  |
| `type` | `advertiser` \| `agency` \| `both` |  | advertiser, agency, or both. |
| `country` | string |  |  |
| `address` | string |  |  |
| `billing_address` | string |  |  |
| `web` | string |  |  |
| `email` | string |  |  |
| `phone` | string |  |  |
| `fax` | string |  |  |
| `vat_number` | string |  |  |
| `notes` | string |  |  |
| `tolerance_seconds` | integer or null |  | How many seconds a spot may run over or under. |
| `version` | integer |  | With apply: the version the preview showed. |

### `edit_deal`

**Change a deal** · changes, with a preview first · AI access cell: Ads › Change · agents: Ads › Read and change

Change a deal's client, name, dates, currency, value, notes or channels (a channel a campaign of the deal uses stays). Only what is given changes. Preview first; apply saves at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `deal` | string | yes | The deal: its id or name (list_deals shows them). |
| `client` | string |  | The client: its id or name (list_clients shows them). |
| `name` | string |  |  |
| `from` | date |  |  |
| `to` | date |  |  |
| `currency` | string |  |  |
| `value` | number |  |  |
| `notes` | string |  |  |
| `channels` | string list |  | The whole list of channels (replaces it). |
| `version` | integer |  | With apply: the version the preview showed. |

### `edit_campaign`

**Change a campaign** · changes, with a preview first · AI access cell: Ads › Change · agents: Ads › Read and change

Change a campaign's name or dates (within its deal, holding every booking), add ads it may book, or take out ads that are not booked. Only what is given changes. Preview first; apply saves at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `campaign` | string | yes | The campaign: its id or name (get_deal lists them). |
| `name` | string |  |  |
| `from` | date |  |  |
| `to` | date |  |  |
| `add_ads` | string list |  | Ads to add at the end of its list. |
| `remove_ads` | string list |  | Ads to take out (only ones not booked). |
| `version` | integer |  | With apply: the version the preview showed. |

### `create_client`

**Create a client** · changes, with a preview first · AI access cell: Ads › Create and delete · agents: Ads › Read and change

Create an ad client (an advertiser, an agency, or both). Preview first. undo_change can put it back while nobody changes it since. (undo deletes it while it has no deals)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `name` | string | yes |  |
| `type` | `advertiser` \| `agency` \| `both` |  | advertiser, agency, or both. |
| `country` | string |  |  |
| `address` | string |  |  |
| `billing_address` | string |  |  |
| `web` | string |  |  |
| `email` | string |  |  |
| `phone` | string |  |  |
| `fax` | string |  |  |
| `vat_number` | string |  |  |
| `notes` | string |  |  |
| `tolerance_seconds` | integer or null |  | How many seconds a spot may run over or under. |

### `delete_client`

**Delete a client** · changes, with a preview first · AI access cell: Ads › Create and delete · agents: Ads › Read and change

Delete an ad client that has no deals. Preview first; apply needs the version the preview showed. undo_change can put it back while nobody changes it since. (undo brings it back)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `client` | string | yes | The client: its id or name (list_clients shows them). |
| `version` | integer |  | With apply: the version the preview showed. |

### `create_deal`

**Create a deal** · changes, with a preview first · AI access cell: Ads › Create and delete · agents: Ads › Read and change

Create a deal with an ad client: its dates, currency, value, notes and channels. Its campaigns come next (create_campaigns). Preview first. undo_change can put it back while nobody changes it since. (undo deletes it while it has no campaigns)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `client` | string | yes | The client: its id or name (list_clients shows them). |
| `name` | string | yes |  |
| `from` | date | yes | The first day, YYYY-MM-DD. |
| `to` | date | yes | The last day, YYYY-MM-DD. |
| `currency` | string | yes | A three-letter currency code, such as USD or EUR. |
| `value` | number |  | The deal value agreed, in its currency. Default: `0`. |
| `notes` | string |  | Default: `""`. |
| `channels` | string list | yes | Channels by name, code or id. |

### `delete_deal`

**Delete a deal** · changes, with a preview first · AI access cell: Ads › Create and delete · agents: Ads › Read and change

Delete a deal that has no campaigns. Preview first; apply needs the version the preview showed. undo_change can put it back while nobody changes it since. (undo brings it back)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `deal` | string | yes | The deal: its id or name (list_deals shows them). |
| `version` | integer |  | With apply: the version the preview showed. |

### `create_campaigns`

**Create campaigns** · changes, with a preview first · AI access cell: Ads › Create and delete · agents: Ads › Read and change

Create a deal's campaigns: one draft per channel, on the channel's main layout, from a day to the deal's last day, optionally with the ads they may book. Then book_campaign_spots books them. Preview first. undo_change can put it back while nobody changes it since. (undo deletes them while nothing is booked)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `deal` | string | yes | The deal: its id or name (list_deals shows them). |
| `channels` | string list |  | Default: the deal's channels. A channel not in the deal joins it. |
| `from` | date |  | The first day. Default: the deal's first day. |
| `ads` | string list |  | The ads they may book (V1, V2, … in this order). Default: `[]`. |

### `delete_campaign`

**Delete a campaign** · changes, with a preview first · AI access cell: Ads › Create and delete · agents: Ads › Read and change

Delete a campaign that has no booked spots. Preview first; apply needs the version the preview showed. undo_change can put it back while nobody changes it since. (undo brings it back)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `campaign` | string | yes | The campaign: its id or name (get_deal lists them). |
| `version` | integer |  | With apply: the version the preview showed. |

### `confirm_campaign`

**Confirm a campaign** · changes, with a preview first · AI access cell: Ads › Approve · agents: Ads › Read and change

Confirm a draft campaign, so the ads playlists take its booked spots (fill_day, step campaigns). Preview first. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `campaign` | string | yes | The campaign: its id or name (get_deal lists them). |
| `version` | integer |  |  |

## Media

### `search_media`

**Search media** · reads · AI access cell: Media › Read · agents: Media › Read

Find titles and items in Media by name or code: category, episode, length, media state and rights dates.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `query` | string | yes | Words in the title or item name, or an item code. |
| `kind` | `programmes` \| `trailers_and_stings` \| `ads` |  | Only this kind of media. Default: all. |

### `list_categories`

**List categories** · reads · AI access cell: Media › Read · agents: Media › Read

The categories of Media (what titles are: series, films, trailers, ads, …): kind, code, colour, how many titles, version and id.

### `get_title`

**Title** · reads · AI access cell: Media › Read · agents: Media › Read

One title of Media: its category, fields and version, and its items (episodes or versions) with episode, code, length, media state, rights dates, cuts and their parts — and the next free episode number.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `title` | string | yes | A title: its id, name or code (search_media finds them). |

### `get_rotation_lists`

**Rotation lists** · reads · AI access cell: Media › Read · agents: Media › Read

The rotation lists (what fills the free time of blocks): without a list, every list with its settings and how many items; with one, its items in order (numbered, as the list tools take them) and the one played last.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `list` | string |  | A rotation list: its id or name (get_rotation_lists shows them). |

### `edit_media`

**Change a media item** · changes, with a preview first · AI access cell: Media › Change · agents: Media › Read and change

Change fields of one item (an episode or version of a title): its title, episode number, length, the days it may air (starts / expires), its media state, notes. Preview first. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `item` | string | yes | The item id (search_media). |
| `title` | string |  |  |
| `episode` | integer |  |  |
| `length` | string |  | HH:MM:SS:FF at the catalog frame rate. |
| `starts` | date or null |  | First day it may air; null = no limit. |
| `expires` | date or null |  | Last day it may air; null = no limit. |
| `media` | `ready` \| `not-ready` \| `unknown` |  |  |
| `notes` | string |  |  |
| `version` | integer |  |  |

### `add_to_rotation_list`

**Add items to a rotation list** · changes, with a preview first · AI access cell: Media › Change · agents: Media › Read and change

Put catalog items at the end of a rotation list (the lists that fill the free time of blocks). Preview first. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `list` | string | yes | The list's name or id. |
| `items` | string list | yes | Item ids (search_media). |

### `edit_category`

**Change a category** · changes, with a preview first · AI access cell: Media › Change · agents: Media › Read and change

Change a category's name, code or colour. Preview first; apply saves at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `category` | string | yes | A category: its id, name or code (list_categories shows them). |
| `name` | string |  |  |
| `code` | string |  |  |
| `colour` | string |  |  |
| `version` | integer |  | With apply: the version the preview showed. |

### `edit_title`

**Change a title** · changes, with a preview first · AI access cell: Media › Change · agents: Media › Read and change

Change a title's fields: title, code, original title, season, length, parts, valid dates, genres, synopsis, notes. Only what is given changes. Preview first; apply saves at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `title_ref` | string | yes | The title to change: its id, name or code. |
| `title` | string |  | A new title. |
| `code` | string |  |  |
| `original_title` | string |  |  |
| `season` | string or null |  |  |
| `length` | string or null |  | The usual length, HH:MM:SS:FF; null = none. |
| `parts` | integer |  | How many parts its items have. |
| `valid_from` | date or null |  |  |
| `valid_to` | date or null |  |  |
| `genres` | string |  |  |
| `synopsis` | string |  |  |
| `notes` | string |  |  |
| `version` | integer |  | With apply: the version the preview showed. |

### `recut`

**Recut** · changes, with a preview first · AI access cell: Media › Change · agents: Media › Read and change

Replace the parts of a cut with new equal ones (and rename it). Preview first; apply saves at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `cut` | string | yes | The cut: its id or name (get_title lists them). |
| `item` | string |  | The item, when the cut name is not enough. |
| `parts` | integer | yes |  |
| `length` | string |  | The length to split. Default: the item's. |
| `name` | string |  |  |
| `source` | string |  |  |
| `version` | integer |  | With apply: the version the preview showed. |

### `edit_rotation_list`

**Change a rotation list** · changes, with a preview first · AI access cell: Media › Change · agents: Media › Read and change

Change a rotation list: its name and settings, take items out, move items to another place. Only what is given changes. Preview first; apply saves at the version the preview showed. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `list` | string | yes | A rotation list: its id or name (get_rotation_lists shows them). |
| `name` | string |  |  |
| `days_between` | integer |  | Days before an item may play again. |
| `same_day_repeat` | boolean |  | An item may play twice the same day. |
| `random_insert` | boolean |  | Items are picked at random, not in turn. |
| `channel_restrictions` | boolean |  | Items keep their channels' limits. |
| `item_repeats` | boolean |  | An item may repeat inside one block. |
| `overlap` | boolean |  | A block may run over with the last item. |
| `remove_items` | string list |  | Items to take out: their place ("3"), name, code or item title. |
| `move` | object {item, to} list |  |  |
| `version` | integer |  | With apply: the version the preview showed. |

### `shuffle_rotation_list`

**Shuffle a rotation list** · changes, with a preview first · AI access cell: Media › Change · agents: Media › Read and change

Put a rotation list's items in a random order (drawn when applied). Preview first. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `list` | string | yes | A rotation list: its id or name (get_rotation_lists shows them). |
| `version` | integer |  | With apply: the version the preview showed. |

### `edit_relations`

**Change relations** · changes, with a preview first · AI access cell: Media › Change · agents: Media › Read and change

Set one kind of relations of a category, title or item — stings (pre / post), graphics, time windows (allowed / rejected), product codes (ads) — replacing its own rows of that kind; what it inherits stays. rows: [] takes them all out. Preview first. undo_change can put it back while nobody changes it since.

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `category` | string |  | A category: its id, name or code (list_categories shows them). |
| `title` | string |  | A title: its id, name or code (search_media finds them). |
| `item` | string |  | An item: its id, code or title (search_media, get_title). |
| `kind` | `stings` \| `graphics` \| `time_windows` \| `product_codes` | yes |  |
| `rows` | object {sting, when, graphic, layer, window, rule, code, parts, channel} list | yes |  |

### `create_category`

**Create a category** · changes, with a preview first · AI access cell: Media › Create and delete · agents: Media › Read and change

Create a category of Media (what its titles are). Preview first. undo_change can put it back while nobody changes it since. (undo deletes it while it has no titles)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `name` | string | yes |  |
| `kind` | `programmes` \| `trailers_and_stings` \| `ads` | yes | programmes, trailers_and_stings or ads. |
| `code` | string |  | Default: from the name. |
| `colour` | string |  | Default #64748b. |

### `create_title`

**Create a title** · changes, with a preview first · AI access cell: Media › Create and delete · agents: Media › Read and change

Create a title in a category of Media (a series, a film, a trailer, an ad, …); its items come next (create_item, create_episodes). Preview first. undo_change can put it back while nobody changes it since. (undo deletes it while it has no items)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `category` | string | yes | A category: its id, name or code (list_categories shows them). |
| `title` | string | yes |  |
| `code` | string |  |  |
| `original_title` | string |  |  |
| `season` | string or null |  |  |
| `length` | string or null |  | The usual length, HH:MM:SS:FF; null = none. |
| `parts` | integer |  | How many parts its items have. |
| `valid_from` | date or null |  |  |
| `valid_to` | date or null |  |  |
| `genres` | string |  |  |
| `synopsis` | string |  |  |
| `notes` | string |  |  |

### `create_item`

**Create an item** · changes, with a preview first · AI access cell: Media › Create and delete · agents: Media › Read and change

Create one item of a title (an episode, a version, a trailer, an ad). Its code comes from the media source's pattern when not given. Preview first. undo_change can put it back while nobody changes it since. (undo deletes it while nothing uses it)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `title` | string | yes | A title: its id, name or code (search_media finds them). |
| `name` | string |  | The item title. Default: "<title> - <episode>" for programmes, else the title. |
| `episode` | integer |  | Default: the next free episode for programmes, else 0. |
| `code` | string |  |  |
| `length` | string |  | HH:MM:SS:FF at the catalog frame rate. |
| `source` | string |  | The media source by name or code. Default: the title's, else the company's first. |
| `starts` | date |  | First day it may air. |
| `expires` | date |  | Last day it may air. |
| `media` | `ready` \| `not-ready` |  |  |
| `notes` | string |  |  |

### `create_episodes`

**Create episodes** · changes, with a preview first · AI access cell: Media › Create and delete · agents: Media › Read and change

Create numbered episodes of a series title in one go ("<name> - 12", "- 13", …), each with one cut of equal parts. Refused when an episode number exists. Preview first. undo_change can put it back while nobody changes it since. (undo deletes them while nothing uses them)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `title` | string | yes | A title: its id, name or code (search_media finds them). |
| `count` | integer | yes |  |
| `first` | integer |  | The first episode number. Default: the next free one. |
| `name` | string |  | The name before " - N". Default: the title. |
| `length` | string |  | HH:MM:SS:FF at the catalog frame rate. |
| `parts` | integer |  | Parts of each episode's cut. Default: the title's. |
| `source` | string |  | The media source by name or code. Default: the title's, else the company's first. |

### `delete_media`

**Delete from Media** · changes, with a preview first · AI access cell: Media › Create and delete · agents: Media › Read and change

Delete categories, titles or items with everything under them (items, cuts, parts, their relations) — or nothing, when anything of them is used in plans, playlists, campaigns or rotation lists. Preview first. undo_change can put it back while nobody changes it since. (undo brings them back)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `what` | `categories` \| `titles` \| `items` | yes |  |
| `refs` | string list | yes | Ids, names or codes. |

### `create_cut`

**Create a cut** · changes, with a preview first · AI access cell: Media › Create and delete · agents: Media › Read and change

Create a cut of an item: its parts, equal in length, with time codes when the length is known. Preview first. undo_change can put it back while nobody changes it since. (undo deletes it while nothing uses it)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `item` | string | yes | An item: its id, code or title (search_media, get_title). |
| `parts` | integer | yes |  |
| `length` | string |  | The length to split. Default: the item's. |
| `name` | string |  | Default: "<item code>-<n>". |
| `source` | string |  | The media source. Default: the item's, else the company's first. |

### `create_rotation_list`

**Create a rotation list** · changes, with a preview first · AI access cell: Media › Create and delete · agents: Media › Read and change

Create a rotation list (what fills the free time of blocks) with its settings and, optionally, its items. Preview first. undo_change can put it back while nobody changes it since. (undo deletes it while no block uses it)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `name` | string | yes |  |
| `days_between` | integer |  | Days before an item may play again. |
| `same_day_repeat` | boolean |  | An item may play twice the same day. |
| `random_insert` | boolean |  | Items are picked at random, not in turn. |
| `channel_restrictions` | boolean |  | Items keep their channels' limits. |
| `item_repeats` | boolean |  | An item may repeat inside one block. |
| `overlap` | boolean |  | A block may run over with the last item. |
| `items` | string list |  | Items of Media (id, code or title; a title brings all its items). Default: `[]`. |

### `clone_rotation_list`

**Clone a rotation list** · changes, with a preview first · AI access cell: Media › Create and delete · agents: Media › Read and change

A copy of a rotation list with its settings and items, named "<name> (Clone)". Preview first. undo_change can put it back while nobody changes it since. (undo deletes the copy)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `list` | string | yes | A rotation list: its id or name (get_rotation_lists shows them). |

### `delete_rotation_list`

**Delete a rotation list** · changes, with a preview first · AI access cell: Media › Create and delete · agents: Media › Read and change

Delete a rotation list no block type or layout uses. Preview first; apply needs the version the preview showed. undo_change can put it back while nobody changes it since. (undo brings it back)

| Input | Type | Required | What it is |
|---|---|:-:|---|
| `list` | string | yes | A rotation list: its id or name (get_rotation_lists shows them). |
| `version` | integer |  | With apply: the version the preview showed. |
