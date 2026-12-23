# PlugNGo plugins for Claude Code

A Claude Code marketplace. It has one plugin: [plugngo](plugins/plugngo/README.md).

## Install

```
/plugin marketplace add abivikings/plugngo-claude-plugins
/plugin install plugngo@plugngo
```

Then run `/mcp`, choose `business-agent` and sign in with your Business Agent phone and password.

## Develop

From the repository root:

```bash
claude plugin validate --strict .
claude plugin validate --strict plugins/plugngo
claude --plugin-dir plugins/plugngo
```

Raise `version` in `plugins/plugngo/.claude-plugin/plugin.json` with each release, or installed copies will not update.
