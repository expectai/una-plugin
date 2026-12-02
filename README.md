# Una plugin for Claude

Una gives a UK business its Business Passport. This repository is a Claude plugin marketplace with one plugin, **Una Business Passport**.

> **Preview.** This version connects to Una's test environment, not live Una. Accounts and data there are for testing.

You need a Una account. Nothing works until you sign in or sign up on Una's own page.

## Install

**Easiest:** paste this into Claude, ChatGPT or another AI app that can add an MCP connector:

> Please follow https://raw.githubusercontent.com/expectai/una-plugin/main/install.md to connect Una and help me get started.

**Claude (Customize > Plugins):** Add > Add marketplace > `expectai/una-plugin`, then install Una Business Passport and press Connect on its Connectors tab.

**Claude Code:**

```bash
claude plugin marketplace add expectai/una-plugin
```

```bash
claude plugin install una-passport@una --scope user
```

**Connector only (no guides):** [Add Una to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Una%20Business%20Passport&connectorUrl=https%3A%2F%2Fazure-qa-api.expectai.com%2Fmcp)

## What is in here

- `.claude-plugin/marketplace.json`: the marketplace, named `una`.
- `plugins/una-passport/`: the plugin (manifest, connector address, eight guides).
- `install.md`: setup steps for the user's AI assistant.

Privacy policy: https://expectai.com/privacy-policy
