# Lagom plugin for Claude

[Lagom](https://uselagom.app) is production planning, costing and ordering software for small food producers: bakeries, butchers, cheese makers, farms, fish smokehouses and other makers. This plugin connects Claude to your Lagom account.

## What it adds

- **Lagom connector** (`.mcp.json`): the remote MCP server at `https://uselagom.app/mcp`. Claude reads your orders, production plan, recipes, products, costs, ingredients, stock and customers, and can, after you agree, create an order, change an order's status, add a production task or save a recipe. Nothing can be deleted through it.
- **Skills**:
  - `day-overview`: what to make, hand over and watch out for today.
  - `plan-production-week`: the week ahead day by day, busy days, ingredients to buy.
  - `price-a-product`: cost, price and margin of a product, and what to charge.

## Install

On claude.ai or in Claude Desktop, add a custom connector with the URL `https://uselagom.app/mcp`.

In Claude Code:

```
claude plugin marketplace add Wojtas93/lagom-claude-plugin
claude plugin install lagom@lagom-claude-plugin
```

Or add only the connector: `claude mcp add --transport http lagom https://uselagom.app/mcp`.

The first time a Lagom tool is used, Claude opens Lagom's sign-in page. Sign in and choose **Allow access**.

No Lagom account yet? Start the 30-day free trial at https://uselagom.app.

## Privacy and security

- Sign-in uses OAuth 2.1 with PKCE. Claude never sees your Lagom password.
- Claude sees only your own team's data, with the permissions of your role in the team.
- Claude receives what it reads from Lagom, and Anthropic handles it under your own agreement with them. Lagom stores only the connection (assistant name, dates) and the access keys in hashed form.
- You can end the connection at any time in Lagom: Settings, card **AI assistants**, **Disconnect**. The owner of the team can disconnect the assistants of every member.
- The connection also ends when Claude disconnects or after 90 days without use, and Claude loses access when you leave the team.

Full details: [Privacy policy](https://uselagom.app/privacy) · [Terms](https://uselagom.app/terms).

## Support

contact@uselagom.app · https://uselagom.app/about

## License

The plugin files (this folder) are MIT licensed, see [LICENSE](LICENSE). The Lagom service itself is not open source.

## Source

This plugin is maintained in Lagom's private app repository and mirrored to https://github.com/Wojtas93/lagom-claude-plugin. The folder is copied as it is, marketplace file included; bump `version` in `.claude-plugin/plugin.json` with every change.
