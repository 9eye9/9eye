# What AI may do

Every company decides, in one table, what AI may do in it — for AI apps that connect over [MCP](mcp.md)
with a person's token, and for the company's own [agents](ai-agents.md). It lives in
**Settings › AI access**.

## The switch

**AI on** turns AI on or off for the whole company. Off: no token works and no agent runs. Tokens are kept
and work again when AI is turned back on.

## The table

Rows are the **parts**, columns the **actions**:

| Part | Holds | Read | Change | Create and delete | Approve | Export |
|---|---|:-:|:-:|:-:|:-:|:-:|
| **Media** | Categories, titles, items, rotation lists | ✓ | ✓ | ✓ | — | — |
| **Layouts** | Layouts, block types, break lists | ✓ | ✓ | ✓ | — | — |
| **Scheduling** | Plans and their airings | ✓ | ✓ | ✓ | Confirm a plan | — |
| **Playlist** | Weeks and day playlists | ✓ | ✓ | ✓ | Approve or reopen a day for air | A day's playout file |
| **Ads** | Clients, deals, campaigns, bookings | ✓ | ✓ | ✓ | Confirm a campaign | — |
| **Channels** | New channels, channel settings, break positions | ✓ | ✓ | ✓ | — | — |

A dash is a cell that has no meaning. Each other cell is one of:

- **Allowed** — the AI applies the change after its preview. (An AI app still asks its own person before
  each change, as MCP apps do.)
- **Ask first** — the AI prepares the change and it **waits in 9eye**, in **Agents › Waiting for you**,
  until a person who may make it approves it. Approving a day for air is asked twice.
- **Off** — the AI does not get the tool at all.

**Read** and **Export** are Allowed or Off only.

Every [MCP tool](mcp-tools.md) belongs to exactly one cell; `list_channels` and `undo_change` are always
there while AI is on.

## Presets

**Start from** sets the whole table at once:

| Preset | What it allows |
|---|---|
| **Read only** | Read everywhere; nothing else |
| **Drafts** | Read everywhere; Playlist › Change and Create and delete (weeks and days); Ads › Change (bookings). No clients, deals or campaigns made or deleted |
| **Full** | Everything Allowed — whatever a person with the same role could do |
| **Custom** | Shown as soon as a cell is changed |

## Three limits — the smallest wins

1. The **person's role** — the person whose token it is, or the person an agent works for. A role that
   cannot edit Playlist gives no Playlist changes, whatever the table says. (Channels › Read is open to
   every role; the rest of the Channels row needs Settings.)
2. The **company's table**.
3. The **token's own table**, or the **agent's parts**. A person can narrow a token when making it —
   *Same as <company>*, *Read only* or *Custom* — never wider than the company; a custom table wider than
   the company's is refused, naming the cell. An agent's parts (Nothing, Read, Read and change) narrow it
   the same way.

**Agents always ask first**: every change an agent prepares waits for a person. For agents the table only
decides what is Off.

## Never open to AI

Shown locked under the table, with no tool at all: **people and roles, companies, AI access and tokens,
connections and sign-in.**

## How "Ask first" works

1. The AI app calls a change tool with `apply: false` and gets the preview, as always.
2. It calls it again with `apply: true`. Because the cell is *Ask first*, 9eye **saves the change with its
   preview** as waiting, and answers the app that a person must approve it in 9eye. The same request twice
   is one waiting change.
3. In **Waiting for you**, the card says which app and whose token asked ("AI app · via <token> · asked
   first").
4. A person approves it. It is applied with what **both** the token's person and the approver may do, at
   the version of the preview — or refused if the thing changed since, or if the cell has been turned Off
   since ("AI may not do this in … now").
5. The audit log records it via the token, approved by that person.

## Tokens

Each person makes their own tokens in **account menu › AI access** (see
[Account](guide/account.md#your-ai-tokens-account-menu--ai-access)): a name, a company, what it can do,
and how many days it lives.

- **Longest token life**: set by the company for new tokens (90 days by default, at most 365). Tokens
  made before keep their date.
- **Tokens in this company** (Settings › AI access) lists every person's tokens, with expired and revoked
  ones on request, and **Revoke** for each — for a token that leaked or a person who left.
- Only the token's SHA-256 is stored; the token itself is shown once.
- Tokens can also be made in the terminal — read only unless made with `--edit`:

  ```bash
  npm -w @9eye/api run token -- create <email> <company short name> "<name>" [days] [--edit]
  ```

## Keys for agents

Agents think with the company's own account at **Claude (Anthropic)**, **ChatGPT (OpenAI)** or
**Grok (xAI)**. A person who may change Settings saves a key per provider in **Settings › AI access ›
Keys for agents**. Keys are encrypted (AES-256-GCM), shown again only as their last four characters, and
hidden in the audit log. The provider bills the company for what its agents use; each agent has a monthly
token limit.

## Seeing what AI did

**Settings › Activity** shows every AI step: reads, changes, refusals and undos, by app (via its token)
or by agent, and for *Ask first*, who approved it. See [Settings](guide/settings.md#activity).
