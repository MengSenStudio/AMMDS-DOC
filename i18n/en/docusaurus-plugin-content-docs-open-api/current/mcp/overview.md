---
title: Use MCP to Connect AI Assistants to AMMDS
sidebar_label: MCP Overview
description: AMMDS has a built-in MCP server (fixed path /mcp). This page explains what it is, how to enable it, how to get an MCP key, how tools are risk-tiered, and the manual approval and audit trail for high-risk operations.
---

# Use MCP to Connect AI Assistants to AMMDS

AMMDS has a built-in **MCP server**. MCP (Model Context Protocol) is a standard that lets AI assistants / agents call external tools. Once connected, an MCP-capable client can "query movies, view system status, run scan/scrape jobs, change config" for you — **but what each step can do, and whether it needs your confirmation, is decided on the AMMDS side, not by whatever role the client claims.**

:::warning[Set the boundary first]
MCP means "letting AI operate your AMMDS with permission". It is **off** by default; write and dangerous operations need to be **separately enabled** and go through **manual approval**. If unsure, don't turn on write permission; treat enabling it as handing your admin keys to an automated program.
:::

## Who this is for

| What you want | Read this? |
| --- | --- |
| Let an MCP-capable AI client (agents / IDE plugins) read/write my AMMDS | Yes |
| Use AMMDS's built-in admin AI sidebar chat | Also applies — it uses the same tools, with tighter permissions (see below) |
| Just call the HTTP open API from your own script | Not here — see [API conventions](../api/conventions.md) |

## What the MCP server looks like

- **The entry is fixed at `/mcp`** (path hard-coded, not changeable, to avoid mismatched config).
- Transport is **Streamable HTTP + JSON-RPC**: the client POSTs to `/mcp`; the server returns a session id in the `Mcp-Session-Id` response header, which the client sends on subsequent requests to reuse the session. End a session with `DELETE /mcp`; `GET /mcp` is rejected (405, only POST / DELETE allowed).
- Sessions idle-expire after **30 minutes**, with at most **256 concurrent** sessions; a single request body is capped at **1 MB**, over which it's blocked.

## How to enable

MCP toggles are in **admin "System Config / Integration → MCP"**, or forced via environment variable before startup. Priority: **environment variable > page config**.

| Toggle | Page config item | Env var | Default | Effect when on |
| --- | --- | --- | --- | --- |
| MCP master switch | Enabled | `AMMDS_MCP_ENABLED` | Off | Off means `/mcp` refuses everything |
| Allow write tools | Allow write | `AMMDS_MCP_ALLOW_WRITE` | Off | Only then can R1 / R2 / R3 "changes data/config" tools be called |
| Allow critical tools | Allow dangerous | `AMMDS_MCP_ALLOW_CRITICAL` | Off | R3 needs **both** "allow write" and "allow dangerous" on |

Other tunable boundaries (all have defaults, usually leave alone): read rate limit (default 120), write rate limit (default 20), approval timeout (default 300s), audit retention days (default 30), and a **tool blacklist** (comma-separated names that no role can call).

> Note: an older "force confirm on high risk" switch is deprecated — R2 / R3 now **always require manual approval**, unaffected by it.

## Get an MCP key

MCP recognizes **each user's own MCP system key**, not your web login.

- **Initialize an MCP key** in the admin (personal center / MCP management): this is idempotent — with a valid key already, clicking again returns the same one, no new key.
- The key determines which **role** the caller is seen as: AMMDS derives the role from the account behind the key (GUEST / ADMIN / OWNER) and **does not trust a client-claimed role**. So a normal user's key has at most that user's rights and can't impersonate an admin.

## How tools are tiered (most important)

Every MCP tool carries a **risk level**, which decides "is write needed, is approval needed":

| Level | Meaning | Needs to call | Manual approval? |
| --- | --- | --- | --- |
| **R0 read-only** | Only queries, changes nothing | Enabled MCP is enough | No |
| **R1 normal write** | Light write | Needs "allow write" | No |
| **R2 core modify** | Changes key data/config | Needs "allow write" | **Forces approval** |
| **R3 dangerous** | Delete, restart, etc. | Needs **both** "allow write" + "allow dangerous" | **Forces approval** |

:::note[The built-in AI chat is more conservative]
The admin's built-in AI sidebar chat caps tool use at **R1**; **core modify and delete are not open at that entry**. To let AI do R2 / R3, go the external-MCP-client + manual-approval route.
:::

## How manual approval works

When AI initiates an R2 / R3 action, it doesn't run immediately; it generates an **approval ticket** for you to decide:

1. The ticket enters the admin "**AI Approval**" list (only admins view/decide), filterable by status.
2. An admin clicks **approve / reject**, optionally with a note.
3. You can also be notified via approval channels (**Feishu / DingTalk** bots supported, with a test-send in the admin).
4. **Timeout with no decision is treated as rejection** (default 300s), nothing is left hanging.
5. If nobody approves, or it's rejected, the action doesn't run.

Every MCP call goes into the **audit trail**, queryable by tool name and result status with paging, auto-cleaned after retention. In short: everything AI does for you is logged.

## Which tools exist now

Tool names are "domain.action", roughly grouped as follows (**the full list is what the admin actually shows**; admins can see all registered tool names in MCP management, useful for whitelist/blacklist):

| Group | Typical tools | Risk |
| --- | --- | --- |
| System | `system.status` (version / uptime / running jobs / thread pools), `system.health` (DB / disk / plugin summary), `system.jobs` (scheduled-job success rate) | R0 read |
| Config (read) | `config.scan` / `config.scrape` / `config.arrange`, `system.config`, `config.proxy`, `config.catalog`, `integration.plugins`, `system.routes` | R0 read |
| Media | `media.search`, `movie.get` | R0 read |
| Subscribe / Download | `subscribe.list`, `download.list` | R0 read |
| Task | `task.list` / `task.detail` / `task.records` (R0), `task.run` (trigger), `task.cancel` (cancel) | Read vs write |
| Approval | `approval.pending` | Read |
| Config (write) | `config.integration.set`, `config.proxy.set`, `config.system.set` | R1 / R2, dangerous ones via approval |

:::tip[Read tools are safe, write/dangerous ones need care]
To try it, just turn on the MCP master switch (leave write off) — AI can only read-only things like `media.search`, `system.health`, changing nothing. When you trust it and truly need AI to run jobs or edit config, then enable write and understand R2 / R3 will stop for your approval.
:::

## Field reference

| Field | What to fill | If missing / wrong |
| --- | --- | --- |
| MCP master switch | On / off | Off means every `/mcp` request is refused; a correct key won't help |
| Allow write | On / off | Off means no R1 / R2 / R3 tool is callable; AI is read-only |
| Allow dangerous | On / off | Off means R3 can never run (even with write on) |
| MCP key | Initialize in personal center | No key means the client can't connect; init is idempotent |
| Read / write rate limit | Counts, default 120 / 20 | Too small causes frequent throttling; usually leave alone |
| Approval timeout | Seconds, default 300 | Timeout is treated as rejection; dangerous ops never auto-pass |
| Tool blacklist | Comma-separated tool names | Listed tools are unavailable to any role, to precisely "disable a few" |
| Audit retention | Days, default 30 | Auto-cleaned at expiry; raise to keep longer |

## When something goes wrong

- **AI can't connect to `/mcp`**: confirm the master switch is on; then the key belongs to a user and was initialized; `/mcp` only accepts POST / DELETE, GET returns 405 (by design, not broken).
- **Reads work, writes get refused**: "allow write" isn't on; R3 also needs "allow dangerous".
- **It keeps "waiting for approval" when AI changes config / runs a job**: that's expected for R2 / R3 — approve/reject in admin "AI Approval"; if nobody decides, it auto-rejects after 300s.
- **A tool still unavailable despite write being on**: likely in the **tool blacklist**, or the key's user role is insufficient; check the admin's per-identity available-tool list.
- **Want AI to change nothing at all**: turn off the MCP master switch; write/dangerous flags then don't matter.

## See also

- [Platform overview](../getting-started/overview.md)
- [Get a key first](../getting-started/api-key.md)
- [API conventions](../api/conventions.md)
- [System config reference](/docs/backend/system/config)
