# Numbat

Work in your Numbat workspace from Claude or Codex. Numbat is customer support with an AI agent:
a chat widget that answers customers from your knowledge, a team inbox and tickets.

Install in Claude Code with `/plugin marketplace add arnavghatage/Numbat_Plugin_Chatgpt`, then
`/plugin install numbat@numbat`; in Codex with `codex plugin marketplace add arnavghatage/Numbat_Plugin_Chatgpt`.
Sign in with your Numbat account when asked.

With it, your agent can search conversations and tickets, update tickets and reply to customers,
take chats over from the AI or hand them back, manage the knowledge, procedures and actions the AI
uses, and ask the AI a test question. It can do only what your role in the workspace allows, and
every change shows in the workspace's activity log.

## Data

The plugin holds no data, keys or code; it points your client at one server,
`https://mcp.asknumbat.com/mcp`, run by Numbat. Sign-in goes through Numbat's sign-in page (WorkOS
AuthKit), and the client keeps the token it gets. Each tool call sends that token and the call's
inputs (for example a search term, a ticket number, a reply or note you asked for, or knowledge to
add) to that server, which answers from your Numbat workspace with what your account may see. Nothing
else is sent or fetched. Privacy policy: https://asknumbat.com/legal/privacy/ · Terms:
https://asknumbat.com/legal/terms/
