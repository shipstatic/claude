# ShipStatic for Claude

Upload your HTML and get a link to share.

This plugin connects Claude to ShipStatic. Ask Claude to put a page or a site online, and you get back a link anyone can open right away.

## Install

Find **ShipStatic** in Claude's plugin directory and add it.

In Claude Code you can also install it from this repository:

```
/plugin marketplace add shipstatic/claude
/plugin install shipstatic@shipstatic
```

## Sign in

The first time Claude uses ShipStatic, it asks you to sign in to your ShipStatic account. A free account is enough, and you can make one on the sign-in page. Everything you publish goes into your account and stays online until you delete it.

## Then just ask

Ask in your own words, for example:

- "Make a one-page site for my bakery and give me a link I can share."
- "Publish this page with a password."
- "Show me the sites I've published."
- "Put my site on `bakery.shipstatic.com`."

Want it private? Ask for a password. Visitors have to type it before they see anything, on the site's link and on any domain pointing at it.

## What you can do

- Publish a page or a whole site and get a link.
- See, label and delete what you've published.
- Give a site a ShipStatic domain like `yourname.shipstatic.com`, free.
- Use your own domain like `www.example.com`, on a paid plan.

You can also see and manage everything at [my.shipstatic.com](https://my.shipstatic.com).

## What the plugin sends

The plugin connects Claude to ShipStatic's MCP server. It sends the files you ask Claude to publish to your ShipStatic account, and nothing else. It runs nothing on your computer.

## Also available

| Surface | Reach it |
|---------|----------|
| **[MCP](https://mcp.shipstatic.com)** | Drop `https://mcp.shipstatic.com` into any MCP client |
| **[CLI and SDK](https://github.com/shipstatic/ship)** | `npx @shipstatic/ship ./dist` |
| **[VS Code](https://marketplace.visualstudio.com/items?itemName=shipstatic.ship-vscode)** | Search "ShipStatic" in the Extensions view; also on [Open VSX](https://open-vsx.org/extension/shipstatic/ship-vscode) |
| **[Plugin](https://github.com/shipstatic/plugin)** | Install it in Cursor, Claude Code, Codex or Gemini CLI |
| **[OpenCode](https://github.com/shipstatic/opencode)** | `opencode plugin add opencode-shipstatic` |
| **[Antigravity](https://github.com/shipstatic/antigravity)** | `agy plugin install https://github.com/shipstatic/antigravity` |
| **[n8n](https://www.npmjs.com/package/n8n-nodes-shipstatic)** | Search "ShipStatic" in n8n's node panel |
| **[GitHub Action](https://github.com/shipstatic/action)** | `shipstatic/action@v3` |
| **[Agent Skill](https://www.shipstatic.com/SKILL.md)** | `npx skills add shipstatic/plugin` |

[Support](https://www.shipstatic.com/support) • [Privacy](https://www.shipstatic.com/privacy) • [Terms](https://www.shipstatic.com/terms)

## License

MIT
