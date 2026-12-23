---
name: report
description: Create an Excel or PDF report file of the user's PlugNGo business for a period. Use when the user wants a business report as a file to download, print or send. For figures in chat, use the ask skill.
argument-hint: "[xlsx|pdf] [period]"
---

# Business report file

Request, if given: $ARGUMENTS

If the `business-agent` tools need authentication, tell the user to run `/mcp`, choose `business-agent` and sign in. Then stop.

1. Settle the format and period. Default to `xlsx` and `last_month`, and say so. Periods: `today`, `yesterday`, `this_week`, `last_week`, `this_month`, `last_month`, `last_30_days`, or `date_from` and `date_to` as `YYYY-MM-DD`.
2. Call `generate_business_report`.
3. Give the user the `download_url` with the business name, period and headline figures it returned. Say that the link expires after `expires_in_minutes`.

The link opens the report without signing in, so do not post it anywhere or write it to a file. Download the file only if the user asks, to the path they choose. If the link has expired, create a new report.
