---
name: fill-knowledge-gaps
description: Find questions a Numbat AI agent answered badly or couldn't answer, and add the missing knowledge with the user's approval. Use when the user asks to improve the AI's answers, fill gaps in its knowledge, or add FAQs.
---

# Fill knowledge gaps

1. Find the gaps:
   - `numbat_search_conversations` with `handed_over: true`, and with words like "sorry", "don't know",
     "not sure"; read the likely ones with `numbat_export_conversations`.
   - `numbat_get_agent_analytics` topics with many handovers.
   - Or start from questions the user gives you.
2. For each question, check what the AI says now: `numbat_chat` (one AI credit each; ask before
   running more than ten).
3. See what knowledge exists: `numbat_get_sources_summary`, `numbat_list_sources`. A source with
   `status: "error"` or `searchable: "missing"` may be the real problem: read it again with
   `numbat_update_source` (`read_again: true`).
4. Propose the fix for each gap: a Q&A snippet (question and answer), a page to add (`kind: "url"`),
   or text (`kind: "text"`). Write answers from facts the user gives or confirms, never guesses.
5. Add them only after the user approves: `numbat_create_source`. It's read in the background: check
   `numbat_get_source` until `status` is `ready` and `searchable` is `yes`.
6. Ask `numbat_chat` the same questions again and show the user before and after.
