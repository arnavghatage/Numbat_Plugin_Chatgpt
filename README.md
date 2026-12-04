# Numbat plugins for Claude and Codex

[![mcptry](https://mcptry.com/badge/com.asknumbat/numbat)](https://mcptry.com/servers/com.asknumbat/numbat)

The official Numbat plugin: it connects Claude (Claude Code, the Claude apps, Cowork) and Codex to
your Numbat workspace through the Numbat MCP server, `https://mcp.asknumbat.com/mcp`, and adds
skills on using its tools well. You sign in with your own Numbat account (OAuth); there's no API key.
After signing in, you pick the account and what the client may do in each area.

## Install

**Claude Code**

```
/plugin marketplace add arnavghatage/Numbat_Plugin_Chatgpt
/plugin install numbat@numbat
```

Then run `/mcp`, pick `numbat` and choose Authenticate.

**Codex**

```
codex plugin marketplace add arnavghatage/Numbat_Plugin_Chatgpt
```

Then open `/plugins` in Codex, install Numbat, and sign in when asked.

**Claude (claude.ai, desktop), ChatGPT, Cursor and other MCP clients** don't need the plugin: add
`https://mcp.asknumbat.com/mcp` as a custom connector or MCP server. Settings › MCP server in Numbat
shows the steps for each.

Don't also add a server called `numbat` by hand: a manual entry with the same name takes the
plugin's place.

## What it can do

Read and search conversations and tickets; take chats over from the AI or hand them back; update
tickets, add notes and reply to customers; add and update the knowledge the AI answers from; change
the AI agent's instructions, procedures and actions; ask the AI a test question; see analytics,
overall or by channel.

**Screens.** In Claude and ChatGPT, `numbat_open_app` shows the workspace as a screen in the chat:
an overview, the helpdesk (open a ticket, reply, add a note, change its status), conversations
(search, filter by channel, read the transcript) and analytics charts. Other clients get the same
data as text.

**Skills.** Besides the main `numbat` skill on the tools, the plugin has workflows: triage-tickets,
draft-ticket-reply, review-handovers, fill-knowledge-gaps, support-report, test-ai-agent,
build-procedure and customer-history.

## Permissions

After you sign in, the client's first use of Numbat gives you a link (in Claude and ChatGPT also a
button on the screen). On that Numbat page you pick the account to connect and, for each area (the AI
agent, knowledge sources, procedures, AI actions, conversations, tickets, analytics), switch it on
and tick Read, Write and Delete separately; Delete is off unless you tick it. Until then the
client can only see who you are. It can never do more than your role allows in each workspace.
Open the same link again to change what it may do. Each connection is listed under Settings › MCP
server, where you or an account owner or admin can disconnect it; the client then has to sign in
again and gets a new link.

## Data

The plugin holds no data and no keys: it points your client at the Numbat MCP server. What the
server returns comes from your workspace, as your account sees it. Privacy policy:
https://asknumbat.com/legal/privacy/

## Layout

```
.claude-plugin/marketplace.json      Claude Code marketplace
.agents/plugins/marketplace.json     Codex marketplace
server.json                          MCP registry entry
plugins/numbat/
  .claude-plugin/plugin.json         Claude manifest
  .codex-plugin/plugin.json          Codex manifest
  .mcp.json                          the server, shared by both
  skills/numbat/SKILL.md             how to use the tools, shared by both
  skills/<workflow>/SKILL.md         the workflows (triage, replies, reports, ...)
  assets/logo.svg
```

Bump `version` in both manifests (and `server.json`) for every release, or installed copies won't
update.
