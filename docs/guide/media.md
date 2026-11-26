# Media

**Media** (top menu) is the library of everything that can air: programmes, films, trailers, idents,
fillers and ads, down to the parts that are cut around ad breaks. Scheduling, Playlist and Ads all pick
from it.

The page has three modes, switched at the top: **Media**, **Graphics** and **Rotation lists**. Each mode
is a row of columns, from the top level on the left to the most detailed on the right; selecting a row
in one column fills the next, and the form of the selected row sits on the right.

## Media mode: five levels

| Level | Holds | Its form |
|---|---|---|
| **Categories** | What titles are (series, films, trailers, ads, …) | Name, Id, colour, type (**Program**, **Filling** or **Advertisement**); how it shows in the grid (show in grid, title, part, chapter, has logo, deal free); EPG and press (show in EPG, where the EPG name, short description and description come from — the block, the title or the item; show in press) |
| **Titles** | A series, film, trailer or ad | Title, original title, Id, next item id, season, duration, number of parts, source; valid from / to; genres, directors, nationalities, languages, countries, synopsis, EPG description, notes; age logo and channel logo; channels (empty = every channel), companies, secondary actions |
| **Items** | One episode or version of a title | Title, original title, Id (made from the source's pattern when left empty), chapter (episode number), default chapter, duration, source, number of parts; **starts** and **expires** (the days it may air); custom fields; description fields as for titles plus thematics and actors; channels and secondary actions; media status (**Ready** / **Not ready**), media and proxy availability, published externally, external id, thumbnail, additional data |
| **Cuts** | One way an item is cut for air | Id, name |
| **Parts** | A piece of a cut | Id, source, media id, **TC in**, **TC out**, duration, notes |

Timecodes in Media use the company's media frame rate; a channel's playlists count in the channel's own
frame rate. An item without a length is marked "No length in Media", and the playlist will not
place it.

Titles and items can hide expired rows. Each column has its own menu:

- **Create** at every level (Create item, Create part, …).
- **Create series** (Items, with a title selected): numbered episodes in one go — initial episode,
  number of episodes, duration, number of parts and source. Each episode gets one cut of equal parts.
- **Regenerate** (Parts, with a cut selected): replace the cut's parts with new equal ones.
- **Create from layout**: a new item copied from one ticked item.
- **Bulk edit**: tick rows (up to a limit), choose fields and conditions, then **Set value** or
  **Clear field** for all of them at once.
- **Delete selected items**: first checks what uses them — airings in plans, rows in playlists, campaign
  spots, rotation list items. Nothing is deleted while anything does; the page names what is in the way.

## Related items

Selected categories, titles and items have **Related items**, a dialog with one tab per kind:

- **Stings** — what plays before (**Pre-roll**) or after (**Post-roll**) it, for every channel or one.
- **Graphics** — graphic templates to run with it, on a part and a layer.
- **Time windows** — when it may air (**Allowed**) or may not (**Rejected**), per weekday and time.
- **Product codes** — for ads.

A title inherits what its category has; an item inherits from its title and category. A tab with
unsaved changes shows "!". An item's time windows are checked when rotation lists fill gaps (plans
have time windows of their own, in Scheduling).

## Graphics mode

Three columns: **Graphic sources** (name, Id, channel), **Graphic templates** (name, source, graphic
object, description, start type and offset or TC in, end type and duration or TC out, frequency and
layer) and **Graphic objects**. Graphics plans in Scheduling place them.

## Rotation lists mode

A rotation list is an ordered list of items that fills the free time of blocks. Two columns:
**Rotation lists** and **List items** (name, item, cut, order, when it was inserted last).

A list has a name, the **last item inserted** (where it goes on from), an **insertion days interval**,
and rules: **Allow repetition on the same day**, **Random insert**, **Apply channel restrictions**,
**Allow item repeats**, **Allow overlap**.

List actions: **Create rotation list**, **Add items**, **Clone** (a copy named "<name> (Clone)"),
**Shuffle** (a random order).

When the playlist fills a block's free time from a list, it walks the list from where it left off and
takes every item that fits the time left, skipping an item that:

- already airs that day, or aired within the insertion days interval (unless the list allows repetition
  on the same day);
- has not started yet or has expired on that day;
- is not for this channel (when the list applies channel restrictions);
- is outside its allowed time windows, or inside a rejected one.

With **Random insert** the list is walked in a random order.

## The agent on this page

The **Agent** button opens the Media agents beside the page; it sees the mode and the row picked. With
*Read and change* on Media, an agent can prepare any Media change — categories, titles, items, episodes,
cuts, rotation lists, related items, deletes — each waiting for a person. See [AI agents](../ai-agents.md).

## With MCP

Read: `search_media`, `list_categories`, `get_title`, `get_rotation_lists`. Change: `create_category`,
`edit_category`, `create_title`, `edit_title`, `create_item`, `create_episodes`, `edit_media`,
`delete_media`, `create_cut`, `recut`, `create_rotation_list`, `clone_rotation_list`,
`edit_rotation_list`, `add_to_rotation_list`, `shuffle_rotation_list`, `delete_rotation_list`,
`edit_relations`. See the [tool reference](../mcp-tools.md#media).

## Not built yet

Play, proxy and resync need a connected MAM ([roadmap](../roadmap.md)); **Schedule content to platforms**
needs the non-linear module. Categories, metadata entities and metadata lists in Settings come later.
