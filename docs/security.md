# Security

How 9eye protects a company's data and keeps people and AI within their limits. To **report a
vulnerability**, follow [SECURITY.md](../SECURITY.md) instead of opening a public issue.

## Sign-in and sessions

- **E-mail and password.** Passwords are hashed with **scrypt** (Node's own crypto) and must have at least
  12 characters. E-mail is matched without case or spaces. A person without a password cannot sign in.
- **Passwords are set in the terminal** (`user:create`, `user:password`), never on a page or on the
  command line. Setting a password signs the person out everywhere.
- **Sessions** are a random 32-byte token in the cookie `nineeye_session` (HttpOnly, SameSite=Lax, Secure
  over HTTPS), valid for 7 days. Only the token's SHA-256 is stored. Signing out deletes the session.
- **Too many tries.** Five wrong passwords in a row lock that account's sign-in for 15 minutes (the right
  password is refused too); 30 wrong passwords from one address in 15 minutes stop that address. Proxy
  headers are trusted only from the same machine.
- **Every API route** except `/api/health` and `/api/auth/*` needs a session.

## Companies and isolation

- One database for all companies, with **`tenant_id` on every company-owned row**. The data layer adds the
  current company to every query on those tables, in one place, and fails a query that has no company.
- A request names its company (`X-Tenant`); it must be one the person can open — every company for a
  platform admin, otherwise only companies where their membership is active.
- People, sessions and tokens are shared platform tables; everything else belongs to one company.

## Roles

- A role is **module × action** (View, Edit, Approve, Export) on **all channels or selected channels**.
  Every route checks the grant it needs, and the channel it touches. See
  [Settings › Roles](guide/settings.md#roles).
- A person has one role per company. The **Company admin** role can do everything and cannot be changed;
  a company keeps at least one. **Platform admins** administer every company.
- Saving checks versions: a change made over someone else's newer save is refused, never merged silently.

## AI

- **Tokens** are personal, per company and per app, with an expiry (at most the company's longest token
  life, 365 days at most). Only their SHA-256 is stored; the token is shown once. Each person can revoke
  theirs; company admins can revoke any of the company's.
- **Three limits, the smallest wins:** the person's role, the company's AI access table, and the token's
  own table (or the agent's parts). See [What AI may do](ai-access.md).
- **Never open to AI:** people and roles, companies, AI access and tokens, connections and sign-in — no
  tool exists for them.
- **Every change has a preview**, applies only at the version it showed, and can be undone while nothing
  changed since. *Ask first* changes, and every change an agent prepares, wait for a person; approving a
  day for air asks twice. An approval applies with what both the asker and the approver may do.
- **Agents** run on the company's own provider key, with a step limit per run and a token limit per month;
  AI off for the company stops every token and agent.
- 9eye runs no AI model itself; agents send the provider only what a run needs (the agent's job, skill,
  memory, the conversation and tool results).

## Secrets

Provider keys for agents and connection credentials are encrypted at rest with **AES-256-GCM**, using
`NINEEYE_SECRET_KEY`. They are write-only in the UI — shown again only as their last four characters, or
not at all — and hidden in the audit log.

## The audit log

An append-only `audit_event` table records every change: who (a person, an AI app via its token, or an
agent, and who approved it), what, which item, the result (done, refused, read, undone) and the change id.
**Settings › Activity** shows it with filters. Chat messages in rooms and agent chats change no data and
are kept in their conversations rather than the audit log.

## Network

In development every service binds to `127.0.0.1`: the API (4100), the web app (4101) and PostgreSQL
(5442, in Docker, memory-limited). For a server, put HTTPS and a reverse proxy in front; see
[Installation](installation.md#running-it-for-real).

## Not built yet

Two-step sign-in (TOTP), password reset and change on a page, single sign-on, suspending and resuming
people, a read-only "view as", PostgreSQL row-level security as a second guard for company isolation,
and sign-in for remote MCP apps ("Sign in with 9eye"). See the [roadmap](roadmap.md).
