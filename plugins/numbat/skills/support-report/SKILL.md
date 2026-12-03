---
name: support-report
description: Write a report on how customer support went in a Numbat workspace over a period, from its analytics. Use when the user asks for a weekly or monthly report, KPIs, stats, how the AI is doing, or a summary of support.
---

# Support report

1. `numbat_get_agent_analytics` for the period: `days` 7 for a week, 30 for a month (up to 90). To
   compare with the period before, also call it for twice the days and take the difference (the longer
   period includes the shorter one).
2. Report, briefly:
   - volume: conversations, by channel, busiest days and hours (`by_day`, `by_channel`, `by_hour`, in
     the workspace's timezone).
   - the AI: share it took part in, resolution rate, handover rate and the top handover reasons.
   - speed and quality: median first reply (AI and team), ratings, sentiment.
   - tickets: open now by status, opened and closed in the period.
   - topics: the top few, and which the AI handles worst.
   - AI credits used this month against the plan.
3. End with two or three things worth doing, each tied to a number above.

If the user wants charts, call `numbat_open_app` with `view: "analytics"` and the same `days` (and
`channel`): Claude and ChatGPT show them as a screen.
