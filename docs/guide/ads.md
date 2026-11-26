# Ads

**Ads** (top menu) records who buys airtime and books their spots into the channel's real ad breaks.
Booked spots of confirmed campaigns are then placed into the ads playlist of each day, and from there into
the linked breaks of the main playlist.

```mermaid
flowchart LR
  C[Client] --> D["Deal<br/>dates · currency · value · channels"]
  D --> K1["Campaign<br/>channel A"]
  D --> K2["Campaign<br/>channel B"]
  K1 --> B["Bookings<br/>spot × break × day"]
  B --> P["Ads playlist<br/>Auto-place ads"]
  P --> M["Main playlist<br/>Break events"]
```

## Clients

The **Clients** tab lists advertisers and agencies: name, type (advertiser, agency or both), country.
A client has an address and a billing address, e-mail, phone, web, fax, VAT number, notes, and a
**timing margin** (how many seconds its spots may air from their booked time, for as-run matching
later). A client with deals cannot be deleted.

## Deals

The **Deals** tab lists every deal: deal, client, dates, channels, campaigns and spots booked, with
filters for state and channel and a search over deals and clients. **New deal** asks for the client, a
name, dates, channels and the currency.

A deal's page has its **details** (name, client, dates, currency, **deal value**, channels, notes), its
**totals** (spots booked, in playlists, aired), and its **campaigns**: campaign, channel, spots, booked,
state. A channel a campaign uses stays on the deal; a deal with campaigns cannot be deleted.

## Campaigns

A deal has **one campaign per channel**: **New campaign** picks the channels and makes a draft on each
channel's main layout, from a day to the deal's last day. A campaign is **Draft** or **Confirmed**; only
confirmed campaigns reach the ads playlist. A campaign with booked spots cannot be deleted.

A campaign's page:

- **Spots of this campaign** — the ads it may book, added from Media, each with how often it is booked.
- **Campaign details** — name and dates (within the deal), and its state.
- The **week board** — the campaign channel's real breaks of one week, day by day, with how full each
  break is. Move week by week within the campaign's dates. Show the **whole day** or only the **booked
  hours**, **booked only**, and **same breaks on every day**.

### Booking on the board

**A click on the board** can either:

- **Book** — a click books the chosen spot (with its position in the break and its plays); a click on a
  booked break opens it, or
- **Select** — clicks select breaks, and a bar acts on all of them: book them, or remove their spots.

A booked break shows its spot; it can be removed, moved to another position in the break, or booked at
**the same break on the other days**. Undo and redo cover every change; **Save** keeps the week.

### Book spots… (in bulk)

For long campaigns, **Book spots…** books a date range in one go:

- **From – to**, and **breaks by day of the week**;
- a **position** in the break and the number of **plays**;
- **which spot goes where**: **rotate over the breaks** (break 1 gets the first spot, break 2 the next,
  starting again each day) or **the same spot everywhere**.

It counts what it would book before it does, and saves at once (so unsaved changes on the board must be
saved or discarded first).

## Break positions

**Settings › Break positions** sets, for the whole company, where in a break a spot may go: "First",
"Last", and any others, each with a colour, an optional **price modifier** and categories. One is the
**default**, and their **order** is the order spots keep inside a break. A position that a booking uses
cannot be taken out. Without positions, spots go into a break in the order they come.

## Into the playlist

In Playlist, the ads playlist's **Auto-place ads** (or the **Campaigns** step) places every booked spot of
the day's confirmed campaigns into its break: while the break has room, never right after the same spot,
keeping break-position order. The **Unplaced ads report** gives the reason for every spot left out. The
main playlist's **Break events** step then copies each break's spots into the linked breaks of the
programme blocks. See [Playlist](playlist.md#placing-ads).

## The agent on this page

With *Read and change* on Ads, an agent can prepare clients, deals, campaigns, bookings over a date
range, removals and confirmations — each waiting for a person. Over MCP and for agents, booking can also
target the Nth break of every block (`break_in_block: 2` with a position "Commercial Bottom", for
example).

## With MCP

Read: `list_clients`, `list_deals`, `get_deal`, `get_campaign`. Change: `create_client`, `edit_client`,
`delete_client`, `create_deal`, `edit_deal`, `delete_deal`, `create_campaigns`, `edit_campaign`,
`delete_campaign`, `book_campaign_spots`, `remove_campaign_spots`, `confirm_campaign`, and
`edit_break_positions`. See the [tool reference](../mcp-tools.md#ads).

## Not built yet

Prices, ad rates and invoices; aired counts from as-run logs; bookings from a web bookings API. See the
[roadmap](../roadmap.md).
