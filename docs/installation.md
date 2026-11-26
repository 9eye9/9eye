# Installation

Three ways to run 9eye: the **Docker demo** to look around, **from source** to develop or evaluate it on
your own data, and notes for **running it for real**.

## The Docker demo (one command)

A single image with PostgreSQL, the API, the web app and fictional sample companies:

```bash
docker build -t 9eye https://github.com/9eye9/9eye.git
docker run --rm -p 4101:4101 9eye
```

Open <http://localhost:4101> and sign in as `demo@9eye.local` / `9eye-demo-password` (a platform admin
of the sample companies).

What is in it: the sample station *KMTR 7* (29.97 fps drop-frame, week from Sunday) with media, layouts,
weeks, programme plans and ad campaigns — all made by 9eye's own MCP tools when the image is built — and
an agent team (Playlist checker, Gap filler, Media fixer, Ads booker), a room, an AI-app token and a few
changes waiting in **Agents › Waiting for you**. Every name is made up.

The same image serves the MCP server over stdio, as the demo admin, for a desktop MCP client:

```bash
docker run --rm -i 9eye mcp
```

The demo has a built-in password and MCP token, and no AI key: agents cannot think until a key is saved
in Settings › AI access › Keys for agents. Use it to look around, not for real data. Data lives in the
container and is gone when it stops.

## From source

**Requirements:** Node.js 20.19 or newer, npm, and Docker (for PostgreSQL). Everything binds to
`127.0.0.1`.

```bash
git clone https://github.com/9eye9/9eye.git && cd 9eye
cp .env.example .env
```

Edit `.env`:

| Setting | What |
|---|---|
| `NINEEYE_DB_PASSWORD` | The database password — also put it in both URLs below |
| `DATABASE_URL` | `postgresql://nineeye:<password>@127.0.0.1:5442/nineeye` |
| `TEST_DATABASE_URL` | The test database, `…/nineeye_test` |
| `API_HOST`, `API_PORT` | Where the API listens (default `127.0.0.1:4100`) |
| `DEV_TENANT` | The company used when a request names none — local development only |
| `NINEEYE_SECRET_KEY` | The key for credentials stored in the database (AES-256-GCM): base64 of 32 random bytes, e.g. `openssl rand -base64 32` |

Then:

```bash
npm install
npm run db:up        # PostgreSQL 16 in Docker on 127.0.0.1:5442 (memory-limited, localhost only)
npm run db:migrate   # the tables
npm run db:seed      # two sample companies with their channels (optional)

# the first person who can sign in: a platform admin (asks for the password twice)
npm -w @9eye/api run user:create -- you@example.com "Your Name" --admin

npm run dev:api      # API on http://127.0.0.1:4100
npm run dev:web      # web app on http://127.0.0.1:4101 — sign in there
```

## People and passwords

Passwords are typed in the terminal, never on a page or on the command line, and must have at least 12
characters.

```bash
# a member of one company with a built-in role (company-admin, traffic, scheduler, sales, viewer — default viewer)
npm -w @9eye/api run user:create -- <email> "<name>" --company <short name> --role <role>

# set or reset a password: also unlocks the sign-in and signs the person out everywhere
npm -w @9eye/api run user:password -- <email>
```

People can also be invited in **Settings › Users**; they sign in once their password is set with
`user:password`.

## Tokens for AI apps

In the app: account menu › **AI access › New token**. Or in the terminal (read only unless `--edit`):

```bash
npm -w @9eye/api run token -- create <email> <company short name> "<name>" [days] [--edit]
```

Then add the server to the app — see [Connect an AI app](mcp.md).

## Useful commands

| Command | What |
|---|---|
| `npm test` | The name check, then the core, API (on the test database) and web unit tests |
| `npm run typecheck` | TypeScript checks of core, API and web |
| `npm -w @9eye/web run e2e` | Playwright browser tests against the running app (they make a throw-away company) |
| `npm run db:stop` | Stops the database container |
| `npm -w @9eye/api run db:deploy` | Applies migrations without creating new ones (for a server) |
| `npm -w @9eye/api run mcp:stdio` | The MCP server over stdio, as `NINEEYE_MCP_TOKEN`'s person |
| `npm run dev:site` / `build:site` | The public website (Astro; needs Node.js 22+) |

## Running it for real

9eye does not ship a packaged production setup yet. What a server needs today:

- **PostgreSQL 16** with backups; `DATABASE_URL` and a strong `NINEEYE_SECRET_KEY` (keep it: without it,
  stored provider keys and connection credentials cannot be read).
- **Migrations** with `npm -w @9eye/api run db:deploy`.
- **The API** with `npm -w @9eye/api run start`, kept running by a process manager, on `127.0.0.1`.
- **The web app** built with `npm -w @9eye/web run build` and served as static files.
- **A reverse proxy** with HTTPS in front of both, on one address: the web app's files, and `/api` passed
  to the API. The API trusts proxy headers only from the same machine, and marks the session cookie
  Secure when the request came over HTTPS.
- The first platform admin with `user:create … --admin`.

Never use the Docker demo image for real data: its password and token are public.

If you want 9eye set up, moved in from your current system and connected to your playout,
[9eye Studio](https://9eye.org/studio) does it as a fixed-price project.
