# Settings

**Settings** (account menu, for people whose role may change Settings) sets up a company: its channels,
people and roles, rules, connections and what AI may do. "Settings for <company>: … Changes apply to this
company only." The sections are grouped on the left; built sections open their page, the others say they
come later.

| Group | Built | Later |
|---|---|---|
| Organisation | Companies, Users, Roles, AI access, Activity | Overview, Channel groups |
| Channels | Channels | Related channels, External channels, Time-zone changes |
| Scheduling rules | Break positions | Clash codes, Time windows, Playlist checks |
| On screen | — | Logos, Secondary events, Sources |
| Media | — | Categories, Metadata entities, Metadata lists |
| Output | Plugins and MAM | Custom exports, Automatic exports, File systems, Catch-up platforms |
| Audience | — | Ratings, Rating targets |
| System | — | Configuration, Task viewer, Workflows, Custom events |

## Channels

A table of the company's channels — name and code, playlists (Main / Ads), frame rate, broadcast day
start, first weekday — with search and **New channel** (name, code, frame rate, day start, first weekday,
and whether it has an ads playlist). A row opens the channel.

### A channel

Cards on one page, saved together with **Save** (or **Discard**):

| Card | Settings |
|---|---|
| **Channel** | Name, code (both unique in the company) |
| **Time** | Frame rate, **broadcast day starts**, **first weekday**, **time zone** (an IANA name, or none: wall-clock time), date locale |
| **Playlists** | Main playlist (always), **Ads playlist** on or off, age logo position |
| **Defaults** | Default **break list**, **shortest break** |
| **Export and EPG** | **Default export**, the **allowed exports** (Playout XML, BXF, BXF Amagi, CSV, QMS, Nexio, ADC), EPG types (XMLTV), BXF times in UTC |
| **Checks and reconciliation** | The reconciliation timing margin |

On the right: **Used by** (the layouts that use the channel, each opening Layouts), **What can change**
(each rule below with its state), and **Export file name** — the file name today's export gets, for any
broadcast day you pick.

**What can change**, checked here and again by the server (one save, all or nothing):

- **Frame rate and day start** are locked while the channel has layouts or block types: their times are
  stored in frames counted from the day start.
- **First weekday**: refused while any layout does not run from the new first weekday to the day before
  it; those layouts are listed with **Open**.
- **Ads playlist off**: refused while the ads playlist has layouts or block types, or a main layout has
  linked breaks.
- The time zone and date locale must be known; the default export must be one of the allowed ones; a
  save over someone else's newer save is refused.

## Companies

A card per company: its name and short name, whether it is live and with how many channels. **Add
company** (name and short name) is for platform admins. Every company is separate: its own channels,
media, plans, playlists, ads, people's roles and AI settings.

## Users

The company's people: name, e-mail, role, whether they are a **platform admin**. **Invite user** adds a
person with a role; **Change role…** and remove from this company act per person. A person can have a
different role in each company. An invited person signs in once their password is set (see
[Installation](../installation.md#people-and-passwords)); setting a password on a page comes later.

## Roles

Roles are **module × action**, on **all channels** or **selected channels**:

| Module | Covers | Actions |
|---|---|---|
| Media | Titles, episodes, files | View, Edit, Export |
| Layouts | Layouts, block types, break lists | View, Edit, Approve, Export |
| Playlist | Daily playlists, import, approve | View, Edit, Approve, Export |
| Plans and campaigns | Programme plans and ad campaigns | View, Edit, Approve, Export |
| As-run | Air logs and certificates | View, Edit, Approve, Export |
| Reports | Reports and exports | View, Edit, Approve, Export |
| Settings | Users, roles, channels, integrations | View, Edit |

Every company starts with five roles:

| Role | Can |
|---|---|
| **Company admin** | Everything; it cannot be changed, and a company keeps at least one |
| **Traffic operator** | Plans, playlists and export: views Media and Layouts; everything in Playlist and Plans and campaigns; views and exports As-run and Reports |
| **Program scheduler** | Media, layouts, programmes: edits Media; edits and approves Layouts; edits Playlist; views the rest |
| **Sales** | Views Media; views and exports Plans and campaigns, As-run and Reports |
| **Viewer** | Views everything except Settings |

**New role** makes more, with a name, what it is for, its grants and its channels. A **platform admin**
is above all companies and is the company admin of each.

## Break positions

Where in a break a spot may go, for the whole company: name, colour, **price modifier**, categories, a
**default** position, and the **order** (drag a row by its handle, or use the arrow keys). See
[Ads](ads.md#break-positions).

## Plugins and MAM

Connections to other systems, one row each: its kind (**MAM**, **Playout export**, **As-run logs**,
**Bookings**), the system or adapter, what it is for, the address, a user name and a password or key.
Credentials are encrypted and never shown again after saving. A row says **Set up, not checked** or
**Not connected**: no connection is tested against the other system yet.

## AI access

Whether AI works in the company at all (**AI on**), the table of **what AI may do** (part × action:
Allowed, Ask first, Off), the presets, the **longest token life** for new tokens, every token of the
company (with **Revoke**), and **Keys for agents** — the company's own API keys for Claude, ChatGPT or
Grok, stored encrypted and never shown again. See [What AI may do](../ai-access.md).

## Activity

The company's audit log: **time**, **who** (a person, an AI app via its token, or an agent), **what**,
the **item**, the **result** (Done, Refused, Read, Undone) and the **change id**. Filter by date, by
person, and by **All**, **App** or **AI apps**; **Load older** goes further back. A row shows what was
sent. An AI app can put a change back with `undo_change` and its change id, while nobody has changed that
thing since. See [Security](../security.md#the-audit-log).
