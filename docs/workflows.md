# Workflows

Step by step, the everyday work in 9eye — on the pages, and the same with [MCP tools](mcp-tools.md) for
an AI app or an [agent](ai-agents.md). Each step links to its full page.

## 1. Set up a channel

1. **Settings › Channels › New channel**: name, code, frame rate, broadcast day start, first weekday, and
   whether it sells ads (an ads playlist). Then, on the channel's page: time zone, date locale, default
   export (**Playout XML**), shortest break. → [Settings](guide/settings.md#channels)
2. **Layouts**, pick the channel. Open **Block types › New** and make the channel's block types: one at a
   time, or a numbered series ("Morning Run 1–6"), each with its block group, length and colour.
   → [Layouts](guide/layouts.md#block-types)
3. If the channel has ads: make the **ads layout** (⋯ › New layout…, playlist *Ads*) and draw its breaks
   — short blocks at the times breaks run. **Repeat a time range…** copies one hour's breaks across the
   day.
4. Make the **main layout** and draw the week: **Add block** or **Place on the grid**, drag and drop,
   **Copy this day to…** for days that are the same.
5. Give each programme block its **linked breaks** (Add break), save a set as a **break list**, and
   **Apply to other blocks…** — matched by position, all or nothing.
6. **Save**.

With MCP: `create_channel`, `edit_channel`, `create_block_type`, `create_layout`, `edit_layout`,
`create_break_list`.

## 2. Put a series into Media

1. **Media**: in **Categories**, select (or create) the category, e.g. *Series* (type Program).
2. In **Titles**, **Create** the title: title, Id, duration, number of parts.
3. In **Items**, **Create series**: initial episode, number of episodes, duration and parts — one item per
   episode, each with a cut of equal parts.
4. Fix what differs: an episode's real length, a cut's parts (**Regenerate**), media status, starts and
   expires dates.
5. For fillers: **Rotation lists** mode, **Create rotation list**, **Add items**; tick **Fill gaps from
   rotation list** on the block types that should use it.

With MCP: `create_title`, `create_episodes`, `recut`, `edit_media`, `create_rotation_list`,
`add_to_rotation_list`. → [Media](guide/media.md)

## 3. Plan the series

1. **Scheduling › New plan**: mode **Series**, the channel, a name, the dates, the items (the title brings
   its episodes in order), the first episode.
2. On the plan's week, click the blocks where it runs and **Add first airing**; on the next days, **Add a
   repeat** of each.
3. Plan menu › **Copy week to the whole plan**: every other week gets the same pattern, each new first
   airing taking the next episode. Or set allowed time windows and use **Auto-place…**.
4. **Save**, check the **Report**, then set the status to **Confirmed**.

With MCP: `create_plan`, `place_airings` (`copy_week`, `auto`), `get_plan`, `confirm_plan`.
→ [Scheduling](guide/scheduling.md)

## 4. Make the weeks

**Playlist › Weeks › Create weeks**: Main and Ads, from week … to week …, the layout for each playlist,
active days. The checks must pass; then every day of those weeks exists as a draft with the layout's
blocks and breaks.

With MCP: `create_weeks` (preview, then apply). → [Playlist](guide/playlist.md#create-weeks)

## 5. Sell and book a campaign

1. **Ads › Clients › New client** (advertiser or agency).
2. **Ads › Deals › New deal**: client, name, dates, channels, currency; then the deal value and notes.
3. On the deal, **New campaign**: one draft per channel, from a day to the deal's end.
4. On the campaign, add its **spots** (the ads, from Media).
5. Book: click breaks on the **week board**, or **Book spots…** for a date range — breaks by weekday,
   position, plays, rotate or same spot.
6. Set the campaign to **Confirmed**: only confirmed campaigns reach the ads playlist.

With MCP: `create_client`, `create_deal`, `create_campaigns`, `edit_campaign` (ads),
`book_campaign_spots` (with `break_in_block` and `position` when needed), `confirm_campaign`.
→ [Ads](guide/ads.md)

## 6. Build, check, approve and export a day

1. **Playlist › Day**, the date, **Ads playlist**: **Auto-place ads** (or Pull into this day ›
   **Campaigns**). Read the **Unplaced ads report** for spots that did not fit. **Save**.
2. **Main playlist**, Pull into this day:
   1. **Program placements** — the confirmed plans' airings, split across their breaks;
   2. **Break events** — the spots of each linked break, from the ads playlist;
   3. **Rotation lists** — fillers for the time left.
3. **Show issues**: each says which step fixes it. Fix the rest by hand (replace an item, add a sting,
   move a row). **Save**.
4. **Approve**: the day is read-only, ready for air.
5. ⋯ › **Export to the playout**: the Playout XML file of the day, with its ads.

With MCP: `fill_day` (steps `campaigns`, `programs`, `breaks`, `rotation`), `check_day`, `edit_day`,
`approve_day`, `export_day`. → [Playlist](guide/playlist.md#day)

## 7. Hand the daily checks to agents

1. **Settings › AI access**: **AI on**; the table (start from **Drafts**, or set Playlist › Approve to
   *Ask first*); **Keys for agents**: save the company's Claude, ChatGPT or Grok key.
2. **Agents › New agent**: add **Playlist checker** and **Gap filler** from the gallery; in the Playlist
   checker's **Works with**, tick the Gap filler.
3. **New room** `# playlist-checks`.
4. On the Playlist checker, **Routines › New routine**: at 18:00 every day, "Check tomorrow on every
   channel and hand what is wrong to the agent that fixes it", answering in `# playlist-checks`.
5. Each evening the checker posts what is wrong and @mentions the Gap filler; the Gap filler prepares the
   fill; its change card waits in the room and in **Waiting for you**. On Playlist › Day, **Preview on the
   page** shows the new rows in green; **Approve and save**.

→ [AI agents](ai-agents.md)

## 8. Work from Claude (or any MCP app)

1. Account menu › **AI access › New token**: a name, the company, *Same as <company>* (or narrower), the
   days. Copy the token and the line for Claude Code.
2. Run it once: `claude mcp add --transport http 9eye https://<your 9eye>/api/mcp --header "Authorization: Bearer 9eye_pat_…"`.
3. Ask: "Check tomorrow's playlist on every channel." The app reads with `list_channels` and `check_day`;
   for a change it shows the preview first and applies after you agree — or, where the table says *Ask
   first*, the change waits in 9eye for a person.

→ [Connect an AI app](mcp.md), [What AI may do](ai-access.md)
