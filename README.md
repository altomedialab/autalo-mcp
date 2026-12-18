# Autalo car rental

[![MCP Registry — com.autalo/car-rental](https://img.shields.io/badge/MCP_Registry-com.autalo%2Fcar--rental-155e75)](https://registry.modelcontextprotocol.io/v0.1/servers/com.autalo%2Fcar-rental/versions/latest)

[Autalo](https://autalo.com) lets you compare live car rental prices from local rental companies in nine countries. Ask your assistant to check the rental total, deposit and card requirements for your dates. Once you choose an offer, follow the link to **complete your booking on [autalo.com](https://autalo.com)**.

The hosted [MCP server](https://autalo.com/en/car-rental-mcp/) has five read-only tools. They cannot reserve a car, take payment or confirm a booking. This repository contains connection settings, documentation and registry metadata. Autalo runs the server.

**Coverage** includes Cyprus, Georgia, Mauritius, Montenegro, Morocco, Portugal, Seychelles, Turkey and the United Arab Emirates. No-deposit and no-credit-card filters narrow the results to matching offers. Availability and terms vary by offer.

## Connect

Use `https://autalo.com/mcp` with **Streamable HTTP** and **no authentication**. No API key is needed. Choose one setup for your client. Merge entries into existing configuration files to preserve your other servers.

### Claude

Autalo is listed in the [Claude connectors directory](https://claude.ai/plugins/id/plugin_0184EdbwbKeaZeTZ7dB3JzKw). To add it manually instead: in **Customize → Connectors**, choose **Add → Custom → Web**. Name the connector **Autalo**, paste the endpoint and continue. Review the settings, choose **No sign in** and add the connector. Enable it in your chat. [Claude connector guide](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)

### ChatGPT developer mode

The current [custom MCP setup](https://developers.openai.com/api/docs/guides/custom-mcp-server) uses [Plugins](https://chatgpt.com/plugins) on the web. Choose **+ → Add custom MCP server**. Name it **Autalo**, enter the endpoint under **Connection → Server URL** and select **No authentication**. Review the warning and permissions. If you agree, choose **Create as a plugin**, then install the plugin before using it in a chat. Workspace permissions apply.

### VS Code with GitHub Copilot

With Copilot selected in chat, run **Chat: Open Customizations**. Choose **MCP Servers → Add Server**, enter the HTTP endpoint and select **Global → Copilot Global** for personal use. For a shared project, merge [`.mcp.json`](.mcp.json) into the workspace root instead. Review tool permissions and try a location query. [VS Code configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)

### Cursor

Add this configuration to `.cursor/mcp.json` in your project or `~/.cursor/mcp.json` for all projects. Enable Autalo in Cursor's MCP settings. [Cursor configuration guide](https://cursor.com/guides/coding-agent-mcp)

```json
{
  "mcpServers": {
    "autalo": {
      "url": "https://autalo.com/mcp"
    }
  }
}
```

### Gemini CLI

Install the [extension](gemini-extension.json) from a terminal, review the requested access and restart Gemini CLI.

```sh
gemini extensions install https://github.com/altomedialab/autalo-mcp
```

Alternatively, register only the endpoint.

```sh
gemini mcp add --transport http autalo https://autalo.com/mcp
```

[Gemini CLI extensions](https://github.com/google-gemini/gemini-cli/blob/main/docs/extensions/reference.md) · [MCP configuration](https://github.com/google-gemini/gemini-cli/blob/main/docs/tools/mcp-server.md)

### Claude Code

```sh
claude mcp add --transport http autalo https://autalo.com/mcp
```

Use `/mcp` to check the connection. For project-wide configuration, use [`.mcp.json`](.mcp.json) at the project root instead. [Claude Code MCP guide](https://code.claude.com/docs/en/mcp)

### Codex

```sh
codex mcp add autalo --url https://autalo.com/mcp
```

Check the server with `codex mcp list`. [Codex MCP guide](https://developers.openai.com/codex/mcp/)

## Tools

| Tool | When to use it |
| --- | --- |
| `list_locations` | Find pickup cities and airports or resolve an airport code. |
| `rental_guide` | Explore recorded monthly prices, local rental rules and branch ratings where published. Historical prices are for planning. |
| `search_cars` | Search live offers for specific dates and locations. Filter by deposit, card requirements or car features. |
| `get_offer` | Recheck one offer's availability, price, deposit, insurance and pickup conditions. |
| `create_booking_session` | Get a time-limited link for the selected offer. Review the terms and finish booking on Autalo. |

## Try asking

- “Which airports in Cyprus have car rental pickup?”
- “What do recorded prices in Portugal look like in September? I haven't picked my dates yet.”
- “Find automatic cars at Tbilisi airport from 10 to 17 May next year. Show only offers that require no credit card and compare total prices.”
- “Check the deposit and mileage limit on the second offer. If the price is unchanged, give me the Autalo booking link.”

## Privacy and licensing

Keep payment, passport and contact details out of chat. Enter booking details on Autalo. Read the [privacy policy for AI assistants](https://autalo.com/en/privacy/#ai-assistants) and [terms of use](https://autalo.com/en/terms/).

The [MIT license](LICENSE) covers this repository's metadata, configuration and documentation. The hosted service and Autalo branding, including the [logo](logo-512.png), are outside that grant.
