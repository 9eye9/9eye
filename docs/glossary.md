# Glossary

The words 9eye uses on its screens, in its MCP tools and in these pages. Code and URLs sometimes keep
older names: `catalog` is Media, `templates` are layouts, `orders` are plans and campaigns, `contracts`
are deals.

## Company and channel

| Word | Meaning |
|---|---|
| **Company** | One organisation's own space: its channels, media, people and settings. One person can belong to several companies, with a role in each. |
| **Channel** | One output with its own playlist. It has a name, a code, a frame rate, a broadcast day start, a first weekday, an optional time zone and a date locale. |
| **Main playlist** | The channel's programmes. Every channel has one. |
| **Ads playlist** | The channel's sold breaks, on channels that have ads. Its blocks are the ad breaks. |
| **Frame rate** | 23.976, 24, 25, 29.97 drop-frame, 30, 50 or 59.94 fps. All times of the channel are counted in its frames. |
| **Broadcast day** | The channel's day, from its day start (e.g. 06:00) to the same time next morning. Named by the date it starts on. |
| **First weekday** | The day the channel's week starts on. Layouts and weeks run from it to the day before it. |

## Media

| Word | Meaning |
|---|---|
| **Category** | What titles are: series, films, trailers, ads, idents, fillers, … with a code and a colour. |
| **Title** | A series, film, trailer or ad, inside a category. |
| **Item** | One episode or version of a title, with its length, code, media state and rights dates (starts / expires). |
| **Cut** | One way an item is cut for air: its parts. An item can have several cuts. |
| **Part** | A piece of a cut between a TC in and a TC out. A programme's parts are split across the breaks of its block. |
| **Media state** | Whether the item's file is ready for air. Rows whose media is not ready are reported on the day. |
| **Rotation list** | An ordered list of items (fillers, trailers, idents) that fills the free time of blocks, one after the other, remembering the last one played. |
| **Graphics** | Graphic sources, graphic templates and graphic objects (logos, tickers, age ratings), in Media › Graphics. |
| **Related items** | Rules attached to a category, title or item: **stings** before (pre-roll) or after (post-roll), **graphics**, **time windows** allowed or rejected, and **product codes** for ads. Titles and items inherit what is set above them. |
| **Create series** | Make numbered episodes of a series title in one go. |
| **Regenerate** | Replace the parts of a cut with new equal parts. |

## Layouts

| Word | Meaning |
|---|---|
| **Layout** | A channel's week of blocks for one playlist (main or ads), valid between two dates and on chosen weekdays. A channel can have several layouts over time. |
| **Block** | A slot in the layout on one weekday: a block type at a start time with a length. |
| **Block type** | What a block is (e.g. "1H Series Run Block", "Prime Drama"): a name, a length, a block group, a colour, valid dates and weekdays, and whether it fills its gaps from a rotation list. |
| **Block group** | A group of block types (Morning, News, Prime time, …) that gives them their colour. |
| **Linked break** | An ads-layout block (a break) linked to a main-layout block, in order. The programme's parts are split around its linked breaks. |
| **Break list** | A channel's saved set of linked breaks, stored by position (1st, 2nd, … break inside a block's time), so one list fits every hour. |
| **Gap holder** | The zero-length row that ends every main-playlist block and takes up its free time. |

## Scheduling

| Word | Meaning |
|---|---|
| **Plan** | Places items of Media into a channel's layout blocks over a date range. Its mode is **Series** (episodes in list order), **Programmes** (chosen items on chosen days and blocks), **Trailers** (trailers, idents and music clips rotated through blocks), **Stings** (opening and closing elements around programmes) or **Graphics** (logos, tickers, age ratings). |
| **Draft / Confirmed** | A plan's status. Only confirmed plans are placed into playlists. |
| **Multi-channel plan** | A plan on more than one channel: one item list, each channel placed on its own layout. |
| **Airing** | One placement of a plan in a block on a day. |
| **First airing / Repeat** | A first airing shows an episode for the first time; a repeat airs an earlier first airing again. |
| **Plays** | How many times an item airs in a block (trailers, stings, graphics). |
| **Time windows** | When a plan's items may air (allowed) or may not (rejected). |
| **Limits** | A plan's maximum airings and the total airings expected. |

## Playlist

| Word | Meaning |
|---|---|
| **Week** | A dated copy of a layout for one playlist of one channel: seven day playlists. |
| **Day playlist** | One broadcast day of one playlist: blocks and their rows, with planned and real start times. |
| **Row** | One line of a day: an item part, a sting, a linked break, a note, a gap holder. |
| **Steps** | The ways a day is filled: **Program placements** (airings of confirmed plans), **Break events** (spots of each linked break, from the ads playlist), **Rotation lists** (free time), and in the ads playlist **Campaigns** (booked spots). |
| **Draft / Approved / Reconciled** | A day's state. Approved days are read-only and ready to export; reconciled days were matched with what aired. |
| **Playout XML** | The playout file format 9eye exports today. |

## Ads

| Word | Meaning |
|---|---|
| **Client** | An advertiser, an agency, or both: addresses, contacts, VAT number, timing margin. |
| **Deal** | An agreement with a client: dates, currency, deal value, channels and notes. |
| **Campaign** | One channel's part of a deal: its dates, the ads it may book, and its bookings. Draft until confirmed. |
| **Spot** | One booking of an ad in a break on a day. |
| **Break position** | Where in a break a spot may go: first, last, …, set for the company, with a default and an order. |
| **Timing margin** | How many seconds a client's spot may air from its booked time when the as-run log is matched (kept for as-run, which comes later). |

## AI

| Word | Meaning |
|---|---|
| **MCP** | The Model Context Protocol, through which AI apps such as Claude or ChatGPT use 9eye's tools. |
| **Token** | A personal access token that lets one AI app work as one person in one company. |
| **AI access table** | The company's table of what AI may do: part × action, each **Allowed**, **Ask first** or **Off**. |
| **Agent** | One of the company's own AI teammates, with a job, parts, a role, a skill, memory and routines. |
| **Room** | A shared chat where people and agents work together and agents hand work to each other. |
| **Skill** | An agent's step-by-step way of doing its job. |
| **Memory** | What the team told an agent to keep; it reads it before every conversation. |
| **Routine** | Starts an agent by itself, at a time or when something happens. |
| **Change card** | A change an agent or an AI app prepared, with its preview, waiting for a person to approve or reject. |
| **Waiting for you** | The list of every change card that waits for a person. |

## People

| Word | Meaning |
|---|---|
| **Role** | What a person may do in a company: modules × actions (View, Edit, Approve, Export) on all or selected channels. |
| **Company admin** | The built-in role that can do everything; it cannot be changed. |
| **Platform admin** | A person who administers every company of the installation. |
