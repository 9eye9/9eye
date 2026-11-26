# AI agents

9eye's agents are AI teammates that work inside the app: they check playlists, fill gaps, book campaigns,
build weeks, prepare plans and layouts, and hand work to each other — and **every change they prepare
waits for a person**. A company makes as many as it wants, each with one job.

Agents think with the company's **own** account at Claude, ChatGPT or Grok (a key in
**Settings › AI access › Keys for agents**, stored encrypted); 9eye itself runs no AI model. They use the
same [tools](mcp-tools.md) as AI apps over MCP, and the company's [AI access table](ai-access.md) decides
what is off for them.

## The Agents page

**Agents** in the top menu (with a count of what waits for a person) has a sidebar:

- **New agent** and **New room**;
- **Waiting for you** — every change that waits for a person, with its count;
- **Rooms** — shared chats;
- **Agents** — each with its mark, a state dot and a status line ("Idle · next 18:00").

Every member of the company sees the agents and rooms, chats with agents, and decides the changes their
role allows. People who may change Settings make and change agents, rooms and keys.

## Making an agent

**New agent** opens a gallery of jobs, each ready with its parts and a step-by-step skill:

| Agent | Its job | Works on |
|---|---|---|
| **Playlist checker** | Checks the coming days' playlists of every channel and says what is wrong: short or long blocks, missing media, rows that clash; hands media problems to the Media fixer and short blocks to the Gap filler | Playlist (read), Media (read) |
| **Gap filler** | Fills the free time of short blocks from the rotation lists | Playlist (read and change) |
| **Media fixer** | Looks into missing or wrong media in a playlist and finds the item that should air | Media (read), Playlist (read and change) |
| **Ads booker** | Books campaigns' ads into the breaks of the ads playlist | Ads (read and change) |
| **Weeks builder** | Creates the coming weeks of each channel from its layouts | Playlist (read and change), Layouts (read) |
| **Day reporter** | Writes a short report of a broadcast day: what airs, which ads, what is still wrong | Playlist, Ads, Scheduling (read) |

Or **Start empty**: a name (people bring it into a room with @ and its name), the role it acts with and a
model — and write its job and skill yourself, or tell it in the chat.

## An agent's page

Three tabs: **Chat**, **Settings**, **Work done**.

### Settings

- **About** — name, mark and colour, **its job**, the **provider** (Claude, ChatGPT or Grok) and
  **model** (Claude Opus 5.5 by default; Claude Sonnet 5.5, Haiku 5.5 or Fable 5.2; for ChatGPT and
  Grok, the model's id at the provider), and the **role it acts with**.
- **What it works on** — for each of Scheduling, Playlist, Ads, Media and Layouts: **Nothing**, **Read**
  (it looks things up) or **Read and change** (it also prepares changes, which wait for a person); and its
  channels: every channel its role reaches, or only some.
- **Skill** — how it does its job, step by step. Change it here, or ask it in the chat to work
  differently. The skill keeps its history: who changed it, where (settings or chat) and when.
- **Memory** — what the team told it to keep; it reads it before every conversation. Each entry can be
  removed.
- **Works with** — the agents it may hand work to in rooms.
- **Routines** — see below.
- **Limits and use** — at most so many **steps in one run** (30 by default) and **tokens a month**
  (2,000,000 by default); whether it is working or paused (a paused agent does not answer and does
  nothing); **Delete agent**.

### Chat

Only you and the agent. Give it work ("check tomorrow on every channel"), or tell it how to work from now
on:

- a lasting instruction comes back as a **skill change** card — the skill with the new line marked —
  with **Save to its skill**, **Only this time** or **Dismiss**;
- a small preference goes to its memory: "Saved to memory: …".

The agent's steps (the tools it called) fold under its answer. **Stop** ends a run.

### Work done

Its runs: what it did, when, where, and how each ended.

## What an agent may do

An agent never does more than **all** of these allow at once:

1. **the role it acts with**;
2. **its parts and channels**;
3. **the person it works for** — who asked it, or who made the routine; and for an approval, the person
   who approves;
4. **the company's AI access table** — a part or action that is Off there is off for agents too. If AI
   is off for the company, agents do not run.

With **Read**, a part gives its reading tools; with **Read and change**, also its change tools — whose
changes are only **prepared**. *Read and change* on Playlist includes preparing the approval or reopening
of a day; an agent's parts never grant exporting.

## Change cards and Waiting for you

When an agent calls a change tool, 9eye works out the **preview** and turns it into a **change card**:
what it changes and where, the preview, and **Approve** / **Reject**. The card appears in the room or chat
where the agent works, on the page (in the agent panel), and in **Waiting for you**.

- **Approve** applies the change at the version the preview showed. If the thing changed since, it is
  refused ("changed since"), and the agent can prepare it again.
- **Reject** drops it.
- **Undo** puts an applied change back, while nobody has changed that thing since.
- Only someone whose role may make that change decides it ("Someone who can change this decides").
- A change that **puts a day on air** says so — "Puts the day on air: you approve it twice" — and asks
  "Approve this day for air?" before it applies.
- A card can say **Then it goes on: …** — after you approve it, the agent continues by itself and prepares
  the next change, now with a preview that is right.

The same card comes from an AI app whose change is *Ask first* in the AI access table: "AI app · via
<token> · asked first".

## Rooms

A room is a shared chat (e.g. `# playlist-checks`, "What the checks find, and who fixes it") for people and
agents:

- **@mention** an agent by its whole name to start it.
- Agents post what they found and **hand work on** to an agent they work with; the other agent's answer
  comes back to the one that asked, and an approved change of a handed-off agent reports back too. A chain
  of hand-offs ends after **3**, and never goes back to an agent already in it.
- Everyone sees every step: "fixed, check again" → "checked again: fine".
- A person can correct an agent in the room; the agent saves it to its memory.

Rooms can be renamed, described and deleted.

## The agent in every page

Media, Layouts, Scheduling, Playlist and Ads each have an **Agent** button in their header. It opens a
panel beside the page with the agents of that part (pick one; it is remembered), what the agent **sees**
("Sees this page: …" — the channel, day or item on screen, so "this day" means the day you are looking
at), quick requests, and your chat with it.

On **Playlist › Day**, a waiting change of the day on screen has **Preview on the page**: the day shows
the result, new or changed rows in green, under "<agent>'s change, not saved yet", with **Reject**,
**Hide** and **Approve and save** (refused while you have unsaved changes of your own). After you approve
a change in the panel, **Make it a routine** offers to do it every day at a time.

## Routines

A routine starts an agent by itself:

- **At a time** — a time on chosen days of the week, in a time zone; or
- **When something happens** — **a week is created** or **a campaign is confirmed**, optionally only on
  some channels.

A routine has a name and a request ("Check tomorrow on every channel and hand what is wrong to the agent
that fixes it"), and answers in a room or in its maker's chat. It **works for the person who made it**,
with their role. Every member can make their own; its maker, or someone who can change Settings, can
change, pause, **Run now** or delete it. The API looks for due routines every 30 seconds; a routine more
than an hour late (the server was down) waits for its next time.

## What is recorded

Every tool call an agent makes and every decision on a change card is in the audit log
(**Settings › Activity**), by the agent and the person. Chat messages and stops change no data and are not
in the audit log; they stay in the room or chat.

## Behind it

The **agent runner** is part of the API. For each run it gives the model the agent's job, skill, memory,
parts, the rules and 9eye's words, the last 30 messages of the room or chat, and the tools it may use; the
model thinks at the provider, the tools run inside 9eye. A run ends when the model is done, or at the
agent's step limit. A server restart marks running runs as failed. See [Architecture](architecture.md).
