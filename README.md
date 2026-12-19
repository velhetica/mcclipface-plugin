# McClipFace plugin
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-velhetica-mcclipface-plugin-bc4b79d5/badge.svg)](https://www.tensorblock.co/mcp/servers/github-velhetica-mcclipface-plugin-bc4b79d5)


<img src="assets/logo.png" width="96" alt="McClipFace">

[McClipFace](https://mcclipface.com) finds live coupon codes, promo codes and deals for a store or product, checks prices across many stores, and helps your assistant buy with them. It also handles wish lists, price-drop alerts and store holds. Prices shown are the stores' own prices after codes and sales; McClipFace does not calculate tax, shipping or fees. Free, no account or API key.

McClipFace earns disclosed affiliate commissions on tracked links at no extra cost to you. Commission never changes the ranking, and no one can pay for placement. Codes are not guaranteed; checkout has the final say.

This plugin bundles:

- `skills/mcclipface/SKILL.md`: the McClipFace skill (5.2.5), one self-contained file
- `mcp.json` / `.mcp.json`: the public McClipFace MCP server, `https://mcclipface.com/mcp` (streamable HTTP, no auth)
- `plugin.json` (Agent Plugins), `.cursor-plugin/plugin.json` (Cursor / Grok Build) and `.grok-plugin/plugin.json` (older Grok installs)

## Install

- **Grok Build / Cursor:** install **mcclipface** from the plugin marketplace.
- **Any MCP client:** add `https://mcclipface.com/mcp` as a custom MCP connector, or in config:

```json
{ "mcpServers": { "mcclipface": { "type": "http", "url": "https://mcclipface.com/mcp" } } }
```

## Privacy

Lookups send only store or product words, the currency, the app name, the skill version and a random install ID (kept only as a monthly-salted hash), never your cart, payment details or identity. Community mode, which shares whether codes and deals worked, is off until you say yes. See the [privacy policy](https://mcclipface.com/privacy.html) and [affiliate disclosure](https://mcclipface.com/affiliate-disclosure.html).

Contact: hello@mcclipface.com

Copyright (c) 2026 GetClippy LLC. All rights reserved.
