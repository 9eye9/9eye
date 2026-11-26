# Playlist

**Playlist** (top menu) turns layouts, plans and bookings into broadcast days: dated **weeks** made from
the layouts, and each **day** filled, checked to the frame, approved by a person and exported to
playout.

The page has two tabs, **Weeks** and **Day**, under one header: the channel, the channel's settings as
text ("Week starts Sunday · day starts 06:00 · 29.97 fps"), and a **Main playlist / Ads playlist** switch
(hidden on a channel without ads). The address keeps the channel, playlist, month, tab and date, so a day
can be linked to.

## Weeks

### The year and its months

On the left: the year (‹ ›), its twelve months each with how many of their weeks exist ("4 of 5"), and
**Today**. In the middle: the month's weeks in the channel's own week order. Each row shows the week
(number and name, or "No week yet") and its seven days — date, state and number of blocks. A week
belongs to the month its first day is in; its number is the ISO week number of its first day.

Day states: **Draft**, **Approved**, **Reconciled**, **Not active** (the week has that weekday off), or
empty (not created). Clicking a day opens it in the Day tab.

A week's "⋯" menu: **Rename…** and **Delete week…**.

### Create weeks

**Create weeks** (header, or **Create** on an empty row) makes one week or a run of weeks:

1. **Playlists**: Main and Ads (Main is created first, then Ads).
2. **From week … to week …**.
3. **Layouts**: per playlist, the layout whose dates hold the week — and a picker when more than one
   fits, never a silent choice.
4. **Active days**: the layout's days, or changed for this run; a day that is off gets no playlist.
5. **Names**: "Week 46 2026 <channel> M" / "… Ads" by default; a week can be renamed later.
6. **Checks**, before the button is enabled: weeks that already exist (never made twice), weeks outside
   every layout's dates, and linked breaks without a matching ads block (a warning).

Any problem stops the whole run; nothing is made until it is solved. A new week copies the layout: one
day playlist per date, each layout block of that weekday, and in every main-playlist block its linked
breaks (in order) and a gap holder.

**Delete week** lists its seven days and is refused while any day is approved, reconciled or holds rows.

## Day

One broadcast day of one playlist, frame-accurate, from the channel's day start to the same time the next
morning.

### What it shows

- **Blocks**, each with its planned start and length, its real start and length, and its **gap or
  overlap**; blocks fold and unfold.
- **Rows** inside each block: clock time, TC in and TC out, duration, kind, title, episode, category,
  media state, fixed start, notes. Programme parts sit between the block's linked breaks. Every main
  block ends with its gap holder, which stays last.
- A day's details: rows, starts, filled length, and what each step filled it from.
- In the ads playlist, times run on from the start of the day; real air times are in the main playlist,
  where the breaks are linked.

### Filling a day: Pull into this day

Each step pulls in what already exists elsewhere in 9eye:

| Playlist | Step | What goes in |
|---|---|---|
| Main | **Program placements** | The airings of confirmed plans on this day, each programme split into its parts across the block's linked breaks |
| Main | **Break events** | The spots of each linked break, copied from the ads playlist |
| Main | **Rotation lists** | Items from rotation lists for the free time of blocks that fill their gaps (each block's own list, or one list chosen for all) |
| Ads | **Campaigns** | The booked spots of confirmed campaigns (the same as **Auto-place ads**) |
| Ads | **Rotation lists** | As above, in the ads playlist |

Each step can run **Only what is missing** (what it placed before stays) or **All again** (what it placed
before is taken out first). The result is a change to the open day; **Save** keeps it. **Fill gaps
automatically** (Tools) runs the rotation step.

### Steps and issues

**Steps for this day** shows each step: whether it ran, how far it got, and why it cannot run yet
("Create the week of the ads playlist first"). **Show issues** lists what is still wrong, each with the
step that fixes it:

- confirmed airings not in the day, airings with no block, airings that changed since they were placed;
- linked breaks missing spots, or spots that differ from the ads playlist;
- booked spots not placed, or placed spots that changed;
- blocks still short after the rotation lists;
- rows whose media is not ready.

### Placing ads

In the ads playlist, **Auto-place ads** puts every booked spot of the day's confirmed campaigns into a
block of its break, once per play: while the break has room, never right after the same spot, and keeping
the spots in break-position order. Spots, blocks and gaps are tried in random order, and the pass repeats
until nothing more fits. The **Unplaced ads report** gives the reason for every spot that did not go in:
no such break on this day, no room left, it would air right after itself, its position does not fit the
order of the spots already there, or it has no length in Media.

**Manual ads** puts booked spots in by hand at the selected place, one row per spot, still linked to their
booking.

### Changing rows by hand

The sidebar **Add to playlist** adds, after the selected row or at the end of the selected block:
**Item** (from Media), **Note**, **Stings**, **Linked break** (main playlist) and **Manual ads** (ads
playlist). Rows can be cut, copied, pasted, deleted, and moved up and down; stings can be added around a
row. Undo and redo cover every step. A break's spots come from the ads playlist; removing a break leaves
its spots as plain rows.

### Approve, reopen, export

- **Approve** makes the day read-only, ready for air. Save the day first.
- **Reopen** makes an approved day editable again; it must be approved again before it airs.
- A **reconciled** day (matched with what aired) is read-only.
- **Export to the playout** makes the channel's playout file from the **saved** main playlist, which
  already holds the ads. Today the file is **Playout XML**, named after the day's start
  (`2026_11_27_06_00_00.xml`). Rows without a playout file are listed. A draft can be exported, but only
  an approved day is ready for air.

If someone else saved the day since you opened it, the page offers to reload it; reloading drops your
unsaved changes. Leaving the page with unsaved changes asks first.

## The agent on this page

With *Read and change* on Playlist, an agent can prepare new weeks, a step that fills a day, row changes,
approving or reopening a day, renaming and deleting weeks. A waiting change of the day on screen has
**Preview on the page**: the Day tab shows the result with new or changed rows in green under a bar
"<agent>'s change, not saved yet", with **Reject**, **Hide** and **Approve and save**. Approving a day for
air asks twice.

## With MCP

Read: `list_weeks`, `get_day_playlist`, `check_day`. Change: `create_weeks`, `rename_week`,
`delete_week`, `fill_day`, `edit_day`, `approve_day`, `reopen_day`. Export: `export_day`. See the
[tool reference](../mcp-tools.md#playlist).

## Not built yet

A week's own grid (**Open week**, one-off changes to one week, **Copy week to other channels…**, copying
a day), **Columns & checks…**, the tools **Search & change…**, **Clone…**, **Remove invalid
placements…**, **Sync linked breaks…** and **Refresh from Media…**, pulling in **Acquisitions**,
**Stings** and **Graphics**, adding a **Rotation list** or **Graphic** row, **Auto-place trailers**, EPG
download, export formats other than Playout XML, and as-run reconciliation. See the [roadmap](../roadmap.md).
