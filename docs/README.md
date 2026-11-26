# 9eye documentation

9eye is open-source broadcast scheduling and TV traffic software with AI agents built in. These pages
describe what it does today, part by part, in the words its screens use. Anything that is planned but
not built is marked as such and listed in the [roadmap](roadmap.md).

## Start here

| Page | What it covers |
|---|---|
| [Overview](overview.md) | What 9eye is, who it is for, and how a broadcast day is made in it, from media to playout |
| [Features](features.md) | Every capability in one list, grouped by part |
| [Glossary](glossary.md) | The words 9eye uses: category, title, item, cut, part, layout, plan, deal, campaign, … |
| [Workflows](workflows.md) | Step-by-step: set up a channel, plan a series, build and approve a day, book a campaign, hand work to an agent |

## The parts of the app

| Page | Top menu | What it covers |
|---|---|---|
| [Media](guide/media.md) | Media | Categories, titles, items, cuts and parts; graphics; rotation lists; related items; bulk edit; series |
| [Layouts](guide/layouts.md) | Layouts | A channel's week of blocks, block types, linked ad breaks, break lists, repeat a time range |
| [Scheduling](guide/scheduling.md) | Scheduling | Plans for series, programmes, trailers, stings and graphics: first airings, repeats, auto-place, reports |
| [Playlist](guide/playlist.md) | Playlist | Weeks and frame-accurate day playlists: filling a day, checks, approval, playout export |
| [Ads](guide/ads.md) | Ads | Clients, deals, campaigns, spot booking on the real breaks, break positions, auto-placing ads |
| [Settings](guide/settings.md) | Account menu › Settings | Channels, companies, users, roles, break positions, connections, AI access, activity |
| [Account and display](guide/account.md) | Account menu | Signing in, switching company, your AI tokens, theme, density, the phone layout |

## AI

| Page | What it covers |
|---|---|
| [AI agents](ai-agents.md) | A team of agents: the gallery, each agent's settings, chat, rooms, hand-offs, routines, the agent in every page, change cards |
| [What AI may do](ai-access.md) | The company's permission table (part × action: Allowed, Ask first, Off), tokens, limits, Waiting for you |
| [Connect an AI app (MCP)](mcp.md) | Making a token and adding 9eye to Claude Code or any MCP client, over HTTP or stdio |
| [MCP tool reference](mcp-tools.md) | All 79 tools: what each reads or changes, its part and action, preview and undo |

## Running 9eye

| Page | What it covers |
|---|---|
| [Installation](installation.md) | The one-command Docker demo, running from source, first user, tokens, running it for real |
| [Architecture](architecture.md) | Packages, the API and its routes, the MCP server, the agent runner, the data model, the time model |
| [Security](security.md) | Sign-in, sessions, roles, company isolation, encrypted secrets, the audit log, AI limits |
| [Roadmap](roadmap.md) | What is planned and not built yet |
| [FAQ](faq.md) | Short answers to common questions |

## For contributors

- [Design decisions](decisions/README.md) — why 9eye is built the way it is, one record per decision.
- [Design references](design/) — page-by-page build references, the data model and the UI foundation.
  They record how each page was agreed and built; where a page was renamed since (Templates → Layouts,
  Catalog → Media, Orders → Plans and Ads, Admin → Settings), these feature pages use today's words.
- [CONTRIBUTING.md](../CONTRIBUTING.md), [SECURITY.md](../SECURITY.md) (reporting a vulnerability),
  [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md).
