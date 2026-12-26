# PlugNGo for Claude Code

Use your PlugNGo business from Claude Code: ask about sales and orders, make changes, get a daily brief, create report files and manage follow-ups.

## Install

```
/plugin marketplace add abivikings/plugngo-claude-plugins
/plugin install plugngo@plugngo
```

Then run `/mcp`, choose `business-agent` and sign in with your Business Agent phone and password. You need a tenant admin account. No API key is needed.

## Skills

| Command | What it does |
|---|---|
| `/plugngo:ask how were sales last week?` | Answers from live business data |
| `/plugngo:manage mark order 1052 as delivered` | Changes your business, after showing you a preview |
| `/plugngo:brief` | Yesterday's results, today so far, and tasks that need attention |
| `/plugngo:report pdf last_month` | Creates an Excel or PDF file with a 10-minute download link |
| `/plugngo:followup call Karim tomorrow at 11` | Creates and manages reminders, follow-ups and saved facts |

You can also just ask; Claude picks the right skill.

## Access and privacy

- At sign-in you choose whether Claude may make changes or only read.
- Changes go through your own dashboard as your admin account. Claude shows a preview and is told to wait for your yes. Keep `confirm_app_change` on "ask" in your permissions, so Claude Code also asks you each time.
- Claude cannot delete records, make refunds, or change users, roles, passwords, billing, plugins or payment accounts.
- Claude can create and change reminders, follow-ups and Business Agent memory. If you turned on WhatsApp alerts, due reminders are also posted to your WhatsApp group.
- One connection is one business. To switch, clear the sign-in under `/mcp` and sign in again.
- Business data Claude reads becomes part of your Claude conversation.
- To disconnect, open Business Agent → Settings → Connect to Claude.
- [Privacy policy](https://plugngo.one/privacy/business-agent/)

## Licence

The files in this plugin are under the [MIT licence](LICENSE). The PlugNGo service, name and logo are not covered by it.
