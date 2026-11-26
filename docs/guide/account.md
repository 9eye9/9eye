# Account and display

## Signing in

Every page is behind sign-in. The sign-in page asks for your work e-mail and password ("Welcome back.
Use your work email to continue."). A session lasts seven days in this browser; signing out ends it.
Five wrong passwords in a row lock that account's sign-in for 15 minutes. Forgotten passwords are reset
by your company admin (see [Installation](../installation.md#people-and-passwords)); see
[Security](../security.md#sign-in-and-sessions) for the details.

## The top bar

- **Company switcher** (left): the companies you belong to. Switching changes everything on screen to
  that company, without signing in again. Your role can differ from company to company.
- **Main menu**: Media, Layouts, Scheduling, Playlist, Ads, As-run, Reports, Agents. **Agents** shows a
  count of the changes waiting for a person. (Home opens Layouts for now; As-run and Reports come later.)
- **Search** (Ctrl K) is shown but not built yet.
- **Account menu** (right): **AI access** (your own tokens), **Settings** (for people who may change
  Settings), the display settings, and sign out.

## Display

In the account menu:

- **Theme**: **Light** or **Dark**. Every page is drawn from one design system in both.
- **Density**: **Calm** (more space) or **Compact** (more rows on screen).

Both are remembered in this browser.

## On a phone

Below 720 px wide, the main parts move to a **bottom tab bar** (Home, Layouts, Scheduling, Playlist, Ads,
and **More** for the rest), and pages rearrange for the narrow screen.

## Your AI tokens: account menu › AI access

A **token** lets one AI app work **as you**, in **one company**. Make one per app, so you can revoke one
alone.

**New token** asks for:

- a **name** ("Claude on my laptop");
- the **company**;
- **what it can do**: **Same as <company>** (the company's AI access table), **Read only**, or **Custom**
  (a small table of its own, never wider than the company's and never more than your role);
- **expires in** a number of days, up to the company's longest token life.

The token is shown **once** ("Copy it now. It is not shown again"), with what to do next:

- **Claude Code** — a ready-made `claude mcp add …` line to run once in a terminal;
- **Other MCP app** — the address, the transport (Streamable HTTP) and the header
  `Authorization: Bearer <the token>`.

Your tokens are listed with their company, limits and expiry, each with **Revoke**. Anyone with a token
can work as you: revoke it if it leaks. Company admins see every token of the company in
**Settings › AI access** and can revoke them too. See [Connect an AI app](../mcp.md) and
[What AI may do](../ai-access.md).
