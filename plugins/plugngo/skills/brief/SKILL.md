---
name: brief
description: Give the owner a short daily brief of their PlugNGo business - yesterday's results against the day before, today so far, and overdue and due tasks. Use when the user asks for a business brief, morning update, or what needs attention in their business today.
argument-hint: "[period, default yesterday]"
---

# Business brief

Period, if given: $ARGUMENTS. Otherwise use `yesterday`.

If the `business-agent` tools need authentication, tell the user to run `/mcp`, choose `business-agent` and sign in. Then stop.

1. Make these calls together:
   - `summarize_tenant_metrics` for the period with `compare: true`
   - `summarize_tenant_metrics` with `period: today`
   - `list_tasks` with `status: overdue`
   - `list_tasks` with `status: today`
2. Write a brief that fits on one screen:
   - **Headline**: one sentence on the most important change
   - **Results**: up to five figures, each with its change from the previous period
   - **Today so far**: one line, noting the day is not finished
   - **Needs attention**: overdue tasks first, then today's, with times
3. Suggest at most two next steps, each tied to a figure or task above.

Keep outlet sales, milking and online orders separate; never add them together. Leave out sections with no data. If a call fails, say which part is missing. Do not explain why a figure moved unless the data shows it. This brief only reads: do not create or change tasks unless the user then asks.
