---
name: review-handovers
description: Find out why a Numbat AI agent handed chats over to the team, and what would let it handle them itself. Use when the user asks why the AI escalates, what it can't answer, what to automate, or how to lower handovers.
---

# Review handovers to the team

1. `numbat_get_agent_analytics` (`days`: 30 unless the user says otherwise). Look at `handed_over`,
   `handover_rate`, `handover_reasons` and the `topics` with the most handovers. Add `channel` to look
   at one channel.
2. `numbat_search_conversations` with `handed_over: true` for recent examples; read a handful from the
   top topics with `numbat_export_conversations` (up to 20 ids per call).
3. Group what you find by cause:
   - knowledge missing or wrong (the AI didn't know): fix with fill-knowledge-gaps.
   - a request that needs steps or a lookup (refunds, order status): a procedure (build-procedure) or
     an AI action.
   - the customer asked for a person, or a rule sent it: often fine; say so.
4. Report: the handover rate, the top causes with a count and one or two example quotes, and the
   change you suggest for each, biggest win first.
5. Make changes only when the user agrees, one at a time, and check each with `numbat_chat`.

`numbat_open_app` with `view: "analytics"` shows the charts if the user wants to see them.
