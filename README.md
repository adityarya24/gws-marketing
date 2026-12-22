# gws-marketing

**v0.3.0** — Agent-facing MCP server for Google marketing data over stdio MCP,
so local agents (OpenCode/Claude/Codex/Cursor) can query Search Console, GA4,
Gmail, Calendar and Drive without leaving chat.

Everything is read-only **except** `gmail_create_draft`, which writes a draft.
Sending mail is deliberately not implemented — every outbound message stays
human-reviewed.

Low-level `mcp` stdio server with explicit JSON schemas, a tool registry as the
single source of truth, and mocked tests (113 passing).

## What's shipped

- **18 MCP tools** across GSC, GA4, Gmail, Calendar, Drive, a public-site SEO
  audit, and built-in auth
- **Scoped OAuth** — default consent is `search + analytics` only; Gmail and
  Drive are opt-in restricted scopes
- **Multi-account** token profiles via optional `account` parameter
- **Structured MCP errors** — validation and runtime failures return JSON the
  agent can act on
- Live-smoked against real Google accounts (GSC, GA4, Workspace reads)

See [CHANGELOG.md](CHANGELOG.md) for release history.

## Tools

| Tool | Scope group | Description |
|---|---|---|
| `gsc_list_sites` | `search` | List searchable GSC properties for the authenticated user |
| `gsc_search_analytics` | `search` | Click/impression/CTR/position rows by dimensions |
| `gsc_list_sitemaps` | `search` | List submitted sitemaps for a property |
| `gsc_inspect_url` | `search` | URL inspection (indexing status) |
| `gsc_submit_sitemap` | `search_write` (opt-in) | Submit or resubmit a sitemap (the only Search Console write) |
| `gsc_classify_queries` | `search` + TypeSafe key | Label top queries by search intent, with confidence and best page ([TypeSafe Jev](https://typesafe.ai)) |
| `site_seo_audit` | none (public HTTP, no login) | Audit a site's robots.txt, sitemap, redirects and per-page SEO; returns a severity-sorted fixes list |
| `ga4_list_properties` | `analytics` | List GA4 properties |
| `ga4_run_report` | `analytics` | Run a GA4 report by metrics/dimensions, optionally filtered to an exact hostname |
| `gmail_search_messages` | `gmail` | Search the mailbox |
| `gmail_get_message` | `gmail` | Fetch one message |
| `gmail_create_draft` | `gmail` | **Writes** a draft (never sends) |
| `gcal_list_calendars` | `calendar` | List calendars |
| `gcal_list_events` | `calendar` | List events in a window |
| `drive_search_files` | `drive` | Search Drive files |
| `auth_status` / `auth_login` / `auth_logout` | — | Credential management |

## Scopes: you are only asked for what you use

Scopes are grouped, and `auth_login` requests **only the groups you name**.

| Group | Google scopes | Notes |
|---|---|---|
| `search` | `webmasters.readonly` | Default |
| `analytics` | `analytics.readonly` | Default |
| `gmail` | `gmail.readonly`, `gmail.compose` | **Restricted** — full mailbox read |
| `calendar` | `calendar.readonly` | Sensitive |
| `drive` | `drive.readonly` | **Restricted** — full Drive read |

The default is `["search", "analytics"]`: the marketing core, and neither is a
restricted scope. Reading Search Console numbers should never cost you your
mailbox.

Add a group only when you want its tools:

```jsonc
{"tool": "auth_login", "arguments": {"scopes": ["search", "analytics", "gmail"]}}
```

Or set a machine-wide default: `GWS_SCOPES=search,analytics,gmail`.

Calling a tool whose group you never granted fails immediately with a message
naming the group to add, rather than surfacing an opaque 403 from Google.
`auth_status` lists the groups each profile actually holds.

**If you plan to distribute this to other people:** `gmail.readonly` and
`drive.readonly` are restricted scopes, so a published app using them needs
Google verification and a security assessment. Staying on the default two
groups avoids that entirely.

## Authentication (built into the server)

Agents manage auth themselves over MCP — no CLI required:

- `auth_status` — list stored token profiles: accounts, scopes, refresh-token presence.
- `auth_login` — open the Google consent page in the browser and store tokens
  when the user finishes. Optional `account` name creates a separate profile
  (e.g. `{"account": "support"}` for a second Google account). Optional
  `scopes` selects which groups to request (see above).
- `auth_logout` — delete a stored profile.

Tokens live at `%USERPROFILE%\.config\gws-marketing\tokens.json`
(`tokens.<account>.json` for extra profiles), mode 600, never in the repo.

## Setup

```bash
py -3.12 -m venv .venv
.venv\Scripts\pip install -e ".[dev]"
```

One-time per machine: put a desktop OAuth client secret from your own GCP
project at `%USERPROFILE%\.config\gws-marketing\client_secret.json`
(or point `GWS_CLIENT_SECRET_FILE` at it). The first `auth_login` call then
completes everything else interactively. CLI fallback:
`.venv\Scripts\gws-marketing-login`.

Never commit client secrets or tokens — `.gitignore` covers the common
filename patterns.

Run the server:

```bash
.venv\Scripts\gws-marketing-server
```

Register in an MCP client config as a stdio server pointing at the venv's
`gws-marketing-server` executable.

### Cursor / Claude Desktop / Codex (stdio MCP)

Point the client at the venv executable. Adjust the path to your clone:

```json
{
  "mcpServers": {
    "gws-marketing": {
      "command": "C:\\Users\\YOU\\gws-marketing\\.venv\\Scripts\\gws-marketing-server.exe",
      "args": []
    }
  }
}
```

On macOS/Linux, use `.venv/bin/gws-marketing-server` instead.

First run from the agent: call `auth_status`, then `auth_login` with only the
scope groups you need (default is `search` + `analytics`).

## Scheduled reports

`gws-marketing-report --site sc-domain:example.com --inspect https://example.com/`
prints a weekly Search Console summary: clicks, impressions and position against
the previous week, top and new queries, top pages, index status for the URLs you
name, and sitemap health.

[`examples/`](examples/) has two jobs built on it for a Linux box with systemd:

- `gsc_telegram_jobs.py report` sends that summary to a Telegram chat.
- `gsc_telegram_jobs.py sitemap` resubmits your sitemap once per new commit on
  your site's branch, after the host (Vercel, Netlify) reports the deploy as
  successful. It needs a profile with the opt-in `search_write` group.

Copy `gsc-jobs.env.example` to `~/.config/gws-marketing/gsc-jobs.env`, fill it
in, copy the `.service` and `.timer` files to `~/.config/systemd/user/`, then run
`systemctl --user enable --now gsc-report.timer gsc-sitemap.timer`.

Google has no API for the "Request indexing" button (the Indexing API only
covers job postings and livestreams), so a sitemap resubmit is the automated
nudge; request indexing by hand for important pages.

## Roadmap

| Next | Blocked on |
|---|---|
| Composite workflows (SEO digest → draft email, inbox triage) | — |
| Approval-gated writes (Gmail send, Calendar events, Drive mutations) | product design |
| Business Profile reads | Google API access approval |
| Google Ads tools | Ads developer token (Basic Access) |

## Pre-push check

Run once per clone, after creating `.venv` and installing `.[dev]`:

```bash
git config core.hooksPath .githooks
```

Each push then runs `ruff check .` and `pytest -q` on the exact commit first, the
same steps as CI, and stops if either fails.
