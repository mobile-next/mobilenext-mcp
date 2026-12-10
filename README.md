# Mobile Next MCP

Mobile Next MCP is a **remote MCP server** that gives your AI agent real iOS and Android devices in the cloud. There is nothing to install: add one URL to your agent, log in through your browser, and your agent can allocate a device, install your app, and tap, type and take screenshots.

```
https://app.mobilenext.ai/mcp
```

Transport: streamable HTTP. Authorization: OAuth, on first connect.

> Want an MCP server that runs on your machine and drives your local simulators, emulators and phones? That is [Mobile MCP](https://github.com/mobile-next/mobile-mcp), a separate, open-source server. It can also use Mobile Next cloud devices.

## Add it to your agent

**Claude Code**

```
claude mcp add mobilenext --transport http https://app.mobilenext.ai/mcp
```

**Codex**

```
codex mcp add mobilenext --url https://app.mobilenext.ai/mcp
```

**Gemini CLI**

```
gemini mcp add --transport http --scope user mobilenext https://app.mobilenext.ai/mcp
```

**Cursor**

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=mobilenext&config=eyJ1cmwiOiJodHRwczovL2FwcC5tb2JpbGVuZXh0LmFpL21jcCJ9)

Or: Cursor Settings → MCP → Add new MCP Server. Name `mobilenext`, type **URL**, URL `https://app.mobilenext.ai/mcp`.

**Claude (web and desktop)**

Customize → Connect your apps → Manage connectors → **+** → Add custom connector. Name `mobilenext`, URL `https://app.mobilenext.ai/mcp`, then **Connect**. [Step-by-step with screenshots](https://mobilenext.ai/docs/cloud/installation/claude-web-desktop).

**Any other MCP client**

Add a remote (HTTP) server with the URL above. The first tool call opens your browser to authorize your Mobile Next account.

## Then ask for a device

> Allocate an iOS device, install my app, and walk through the login flow.

## What your agent can do

- **Allocate and release** real iOS and Android devices on demand
- **Install apps**: upload your own `.apk` or `.ipa` (unsigned iOS builds are re-signed automatically)
- **Drive the UI**: tap, swipe, type, press buttons, read the accessibility tree
- **See the screen**: screenshots, screen recordings, and a live device view

Full tool reference: [Tools and prompts](https://mobilenext.ai/docs/cloud/tools-and-prompts).

## Pricing

Free: 10 device minutes a day, no card required. Pro: pay as you go, $0.15 a minute, no monthly fee. Details: [mobilenext.ai/pricing](https://mobilenext.ai/pricing).

## Links

- Docs: [mobilenext.ai/docs/cloud](https://mobilenext.ai/docs/cloud/introduction)
- Website: [mobilenext.ai](https://mobilenext.ai)
- Official MCP Registry: `ai.mobilenext/mcp` (this repository's [`server.json`](server.json))

This repository holds the server's public metadata and documentation. The server itself is hosted by Mobile Next.
