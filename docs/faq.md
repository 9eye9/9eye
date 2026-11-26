# FAQ

**What is 9eye?**
Open-source broadcast scheduling and TV traffic software: media, layouts, programme plans, ad bookings
and frame-accurate day playlists for linear, FAST and streaming channels, with AI agents built in. See the
[overview](overview.md).

**Is it free?**
Yes. 9eye is open source under the [AGPL-3.0](../LICENSE) license, AI agents included. There is no paid
edition. If you change it and let other people use your changed version over a network, you offer them
its source under the same license.

**Can I try it without installing anything but Docker?**
Yes: `docker build -t 9eye https://github.com/9eye9/9eye.git` then `docker run --rm -p 4101:4101 9eye`,
and sign in at <http://localhost:4101> as `demo@9eye.local` / `9eye-demo-password`. See
[Installation](installation.md).

**Which frame rates and time models does it support?**
23.976, 24, 25, 29.97 drop-frame, 30, 50 and 59.94 fps; a broadcast day that starts at any time and runs
past midnight; any first weekday; an optional time zone per channel.

**Does it work for channels without ads?**
Yes. A channel can have no ads playlist; its blocks have no linked breaks, and trailers, stings and
fillers fill its time.

**Which playout formats can it export?**
Today, **Playout XML**, one file per broadcast day from the saved main playlist with its ads. BXF and
other formats, and XMLTV EPG, are on the [roadmap](roadmap.md).

**Does it do as-run reconciliation?**
Not yet; it is the next larger part on the [roadmap](roadmap.md).

**Do the AI agents change my schedule on their own?**
No. Every change an agent prepares waits as a card for a person to approve, with its preview; approving a
day for air asks twice; an applied change can be undone. See [AI agents](ai-agents.md).

**Which AI do the agents use? Does 9eye send my data to an AI company?**
The agents use your company's own key for Claude, ChatGPT or Grok, which you save in Settings › AI
access; 9eye runs no model itself. A run sends the provider the agent's instructions, the conversation and
the results of the tools it used. Without a key, or with AI turned off, nothing is sent.

**Can I use 9eye from Claude, ChatGPT or my own agent?**
Yes, over MCP: make a token in account menu › AI access, then add the server to the app. 79 tools cover
reading and changing every part, each change with a preview and an undo. See [mcp.md](mcp.md).

**How do I limit what AI may do?**
One table in Settings › AI access: each part × action is Allowed, Ask first or Off. A token or an agent can
be narrower, never wider, and the person's role limits everything. See [What AI may do](ai-access.md).

**Can several people edit the same layout, plan or day?**
Yes, one save at a time: every editable whole has a version, and a save over someone else's newer save is
refused with an offer to reload, never merged silently.

**Can one installation hold several companies?**
Yes. Companies are isolated from each other; a person can belong to several, with a different role in
each, and switch from the top bar.

**Can I bring my existing catalog and schedules?**
There is no import screen yet. Media, layouts and plans can be created in bulk through the
[MCP tools](mcp-tools.md) (the Docker demo's sample data is made that way), and
[9eye Studio](https://9eye.org/studio) moves data in from spreadsheets or exports of your current system
as a project.

**Who makes 9eye, and can we get help?**
9eye is built and maintained by [9eye Studio](https://9eye.org/studio), which also sets it up, connects it
to playout and builds custom agents and automation as fixed-price projects. Questions and bugs:
[GitHub issues](https://github.com/9eye9/9eye/issues).
