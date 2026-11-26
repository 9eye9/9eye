# Layouts

**Layouts** (top menu) is where a channel's week is drawn: which blocks run at which times on each
weekday, and which ad breaks interrupt each programme block. Scheduling places titles into these blocks,
and Playlist makes its dated weeks from them.

## Main and ads layouts

A channel has layouts for its **main playlist** and, if it sells ads, for its **ads playlist**. The
ads layout's blocks are the ad breaks; a main-layout block **links** the breaks that interrupt it.

A layout is valid between two dates — whole weeks, from the channel's first weekday to the day before
it — and on chosen weekdays. A channel can have several layouts: one after another over time, or two
that cover the same dates (Create weeks then asks which one to use). The left of the page lists the
channel's layouts, grouped "Main playlist" and "Ads playlist", each with its dates and whether it is in
use.

A channel without an ads playlist says so; its blocks have no linked breaks.

## The page

- **Header**: the channel picker, the channel's settings as text ("Week starts Saturday · day starts
  06:00 · 25 fps") with **Change in channel settings**; Undo, Redo, **Block types**, **Add block**, the
  "⋯" menu and **Save**. Nothing is saved until Save; "Unsaved changes" shows until then.
- **Status bar**: the layout's name, **Valid dates** with **Change dates**, and the **Active days**
  toggles.
- **Week grid**: one column per weekday in the channel's own order and an hour axis from the day start.
  Blocks show in their block group's colour with name and time, and a link mark with their number of
  breaks. A column header says "Same as <first day>", "Own layout" or "Not active". **Zoom** has eight
  levels (24 to 400 px per hour), so even a five-minute break shows its name; main and ads layouts keep
  their own zoom.
- **Right panel**, one at a time: **Block**, **Add block** or **Block types**.

### The "⋯" menu

**New layout…**, **Clone this layout…**, **Rename…**, **Linked-break lists…**, **Print**,
**Show on blocks** (block headers, block events, overlap, notes) and **Delete layout…**. Rename and
Change dates are saved with Save and can be undone; New, Clone and Delete act at once (after asking about
unsaved changes).

### A day's "⋯" menu

- **Copy this day to…** — tick other days; their blocks are replaced by this day's.
- **Add a block on this day**.
- **Repeat a time range…** (below).
- **Make this day active / not active**.

## Blocks

A block is a **block type** at a start time with a length. Blocks may not overlap, and a block type is
used once per day.

**Adding blocks**, three ways:

- **Add block** panel: the day, the start (by default right after the selected block), a break list for
  its breaks, and the block type (searchable, with group and length). **Add at a time** adds it there;
  **Place on the grid** arms it.
- **Place on the grid**: with a block type armed ("Placing … Esc to stop"), every click on an empty spot
  of a day adds it there. On a day that already has it, the next type of its numbered series goes in
  (RUN 1 → RUN 2 → …). A hover preview shows the time and the type.
- **Drag and drop**: drag a block type from the Block types panel or the Add block list onto a day.

**Moving and copying**: drag a block to another time or day; hold **Ctrl** or **Alt** to copy it. Moves
keep everything of the block, its linked breaks too. Dropping snaps to 1-minute or 5-minute steps,
depending on the zoom, and to a neighbour's edge or the day's start or end when close. A dashed preview
shows the time — red, with the reason, where the block cannot land (overlap, already on this day, not
valid on this day, past the day's end). Each drop is one undo step.

**The Block panel** shows the block's name, day and time; its block type with **Change**; start and
length in the channel's timecode; the switches **Fill gaps from rotation list** and **Opens with linked
break**; a note; **All details**; and **Remove block**.

## Linked breaks

On a main-layout block, the Block panel lists its **linked breaks** in order: number, colour, name and
**capacity** (the length of that block in the ads layout). Breaks can be reordered, opened in the ads
layout, and removed. The last line notes the gap holder every block ends with.

- **Add break** lists the ads-layout breaks in the block's hours (and the next hour) with their capacity;
  breaks already used are disabled. Break names are picked, never typed.
- **Use a list** puts a **break list** on the block (replacing its breaks), and offers **New list…**,
  **Save these breaks as a list…** and **Manage break lists…**. Break lists belong to each channel;
  there are no built-in ones.
- **Apply to other blocks…** copies the block's breaks to the **same block type on other days**, to all
  blocks of its **block group**, or to all blocks of its **length**, on chosen weekdays. Breaks are
  matched by **position** among the ads-layout breaks inside each target block's time (1st, 2nd, …),
  never by name. If any target has no match, nothing changes and the targets are listed.

On an ads-layout block, the panel shows **Linked from the main layout**: which main blocks on which days
use this break.

**Break lists** store positions, not names, so one list fits every hour: "the 1st and 3rd break inside
the block". When a list is used on a block, the page shows which breaks it gives that block, or why it
does not fit.

## Block types

The **Block types** panel is the library: search, **New**, and a scope — **In date** (valid on this
layout's dates), **All dates**, or **Other channels** (with a channel filter) — with block groups that
fold open. Each type has **Add to this layout…** and **Edit…**.

A new block type has: a name, its playlist (main or ads), a **block group** (or a new group), a colour and
text colour, a length, the dates and weekdays it is valid on, a note, and the switches **Fill gaps from
rotation list** and **Opens with linked break**. **Several, numbered** makes a series in one go: a base
name, the first number and how many (sp 1, sp 2, …).

A block type no layout uses can be deleted. Changing a block type's length does not change the blocks
already placed; each keeps its own length.

## Repeat a time range

From a day's "⋯" menu: take the blocks between two times (by default the hour of the selected block) and
repeat them **every** interval **until** the end of the day, on chosen days. Each copy gets its own block
types: the next numbers of each series (unused existing ones first) or the name with the copy's time. A
live preview shows what is created, reused and placed; it all happens, or nothing does.

## Safe saving

A layout has a version. If someone else saved it since you opened it, Save is refused and the page offers
to reload. Saving checks the whole layout (no overlaps, valid block types, breaks that exist) and lists
every problem.

Weeks already made from a layout keep their blocks when the layout changes later.

## The agent on this page

The **Agent** button opens the Layouts agents. With *Read and change* on Layouts, an agent can prepare
block changes (add, take out, move, change length), new, cloned, renamed or deleted layouts, block types
and break lists — each waiting for a person.

## With MCP

Read: `get_layout`, `get_channel`. Change: `edit_layout`, `create_layout`, `clone_layout`,
`rename_layout`, `delete_layout`, `create_block_type`, `edit_block_type`, `delete_block_type`,
`create_break_list`, `edit_break_list`, `delete_break_list`. See the
[tool reference](../mcp-tools.md#channels-and-layouts).

## Not built yet

**Download EPG…** (EPG exports), and limits per category on a block type (they come with more Media
rules). See the [roadmap](../roadmap.md).
