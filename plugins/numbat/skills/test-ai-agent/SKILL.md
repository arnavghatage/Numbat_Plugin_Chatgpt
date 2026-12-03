---
name: test-ai-agent
description: Test a Numbat AI agent with a set of customer questions and report how it answers. Use when the user asks to test, check, QA or evaluate their AI agent, or to see how it handles certain questions.
---

# Test the AI agent

1. `numbat_get_agent` to see its instructions, tone and whether it's on.
2. Agree the questions with the user: theirs, or a set you propose from the workspace (common topics in
   `numbat_get_agent_analytics`, recent questions in `numbat_search_conversations`). Include a few the
   AI should hand over or refuse.
3. Each question is one `numbat_chat` call and uses one AI credit: say how many you'll run first. For
   a follow-up turn, pass the earlier turns in `history`. Nothing reaches a customer.
4. Grade each answer: correct and complete, partly, wrong, or handed over, with a line on why. Check
   facts against `numbat_list_sources` / `numbat_get_source` rather than your own knowledge.
5. Report a table of question, verdict and note, then the fixes you suggest (knowledge to add with
   fill-knowledge-gaps, an instruction change, a procedure). Change nothing without approval; after a
   change, run the failed questions again.
