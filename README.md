<div align="center">

<img src="docs/images/logo-256.png" width="96" height="96" alt="Herobrain logo">

# Herobrain – AI Minecraft Builder

**Describe a Minecraft build to your AI assistant and get the real blocks back, in 3D.**

[![Website](https://img.shields.io/badge/site-herobrain.net-2b7a3d)](https://herobrain.net)
[![Gallery](https://img.shields.io/badge/gallery-try%20builds%20without%20an%20account-2b7a3d)](https://herobrain.net/gallery)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-net.herobrain%2Fminecraft--builder-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=net.herobrain/minecraft-builder)
[![Herobrain MCP connector on Glama](https://glama.ai/mcp/connectors/net.herobrain/herobrain-ai-minecraft-builder/badges/score.svg)](https://glama.ai/mcp/connectors/net.herobrain/herobrain-ai-minecraft-builder)
[![Docs license: CC BY 4.0](https://img.shields.io/badge/docs-CC%20BY%204.0-lightgrey)](LICENSE)

[**Connect in 2 minutes**](https://herobrain.net/connect) · [Gallery](https://herobrain.net/gallery) · [Report a problem](../../issues/new/choose)

<img src="docs/demo.gif" width="560" alt="AI Minecraft builder demo: a parametric radio telescope in the Herobrain 3D viewer, moving the sliders rebuilds it in the browser">

</div>

> [!NOTE]
> This repository holds **documentation, configuration examples and the issue tracker** for Herobrain.
> Herobrain is a **hosted MCP server** at `https://herobrain.net/mcp`. Its source code is not published, and there is
> nothing to install or self-host.

## What it does

Herobrain is an AI Minecraft builder and schematic generator for Claude and other MCP apps. Ask your AI assistant
for a house, a castle, a ship or a farm. You make the design calls (style, palette, roof, floor plan); your assistant
writes a WorldEdit script, and Herobrain runs it on a real headless WorldEdit 7 and sends back the blocks that came
out, as a 3D build you can download as a .schem or .litematic schematic.

- **3D viewer in the chat.** In Claude and other apps that support MCP Apps, each build opens as an interactive
  viewer: orbit, zoom, fly inside, select a part and ask for a change there.
- **One build, endless variants.** Builds come with sliders for size, floors, style or materials. Move one and the
  build regenerates in seconds.
- **The AI checks its own work.** It gets isometric, front, side, back, top and cross-section renders, and fixes
  what looks wrong.
- **Iterate instead of starting over.** "Make the walls deeper", "add a second floor": it edits the same script.
- **Take it into your world.** Download the build and paste it in, or send it to your own Paper server with the
  Herobrain plugin.
- **Bring your own AI.** Herobrain has no model of its own. It works with Claude, Claude Code, Cursor, VS Code,
  Codex, Antigravity, Windsurf, LM Studio, Goose and other MCP apps.

## Built with Herobrain

Every image below is a real build from the public gallery, made by an AI assistant through Herobrain. Click one to
open it in the 3D viewer. Builds with sliders can be changed right in the browser, no account needed.

| | | |
|:---:|:---:|:---:|
| [![Japanese castle with cherry blossoms](https://herobrain.net/api/gallery/52ac3c13-194b-4595-96c2-35f2af2a9f38/render/isometric?w=480)](https://herobrain.net/builds/52ac3c13-194b-4595-96c2-35f2af2a9f38) | [![Floating sky castle](https://herobrain.net/api/gallery/fd96451a-6484-4fa5-8b6f-c55f091b6ffa/render/isometric?w=480)](https://herobrain.net/builds/fd96451a-6484-4fa5-8b6f-c55f091b6ffa) | [![Pirate frigate with cannons](https://herobrain.net/api/gallery/5ad5bf5c-6adb-4a21-b77e-c8a6e707b715/render/isometric?w=480)](https://herobrain.net/builds/5ad5bf5c-6adb-4a21-b77e-c8a6e707b715) |
| Japanese castle with cherry blossoms | Floating sky castle | Pirate frigate with cannons |
| [![Elven tree house village](https://herobrain.net/api/gallery/874e5c86-efd7-417f-aa76-e228b05650f3/render/isometric?w=480)](https://herobrain.net/builds/874e5c86-efd7-417f-aa76-e228b05650f3) | [![Domed baroque cathedral with library](https://herobrain.net/api/gallery/f697a96e-90ca-45ad-a41c-f5b63f5cfbd0/render/isometric?w=480)](https://herobrain.net/builds/f697a96e-90ca-45ad-a41c-f5b63f5cfbd0) | [![Viking mega longhouse](https://herobrain.net/api/gallery/930efef0-6e38-47e1-b57c-a3e3e32f8f3c/render/isometric?w=480)](https://herobrain.net/builds/930efef0-6e38-47e1-b57c-a3e3e32f8f3c) |
| Elven tree house village | Domed baroque cathedral | Viking mega longhouse |

More in the [gallery](https://herobrain.net/gallery).

<p align="center">
  <img src="docs/images/viewer-castle.png" width="760" alt="Herobrain 3D viewer inside a Claude chat, showing a Japanese castle">
</p>
<p align="center">
  <img src="docs/images/viewer-parameters.png" width="380" alt="Parameter sliders of a parametric castle">
  <img src="docs/images/viewer-variant.png" width="380" alt="The same tree house village regenerated with 8 houses in a golden style">
</p>

## Connect

| | |
|---|---|
| Server URL (Streamable HTTP) | `https://herobrain.net/mcp` |
| Legacy SSE (older clients) | `https://herobrain.net/sse` |
| Sign-in | OAuth with Google or GitHub. You never paste a password or key into your assistant |
| Price | Free, with fair-use limits. No credits: use your own AI (Claude's free plan works) |

Each app has its own page with the exact steps, and a one-click install button where the app supports one:

| App | Steps | Quick way |
|---|---|---|
| Claude (web, desktop, phone) | [herobrain.net/connect/claude](https://herobrain.net/connect/claude) | One click: **Add to Claude** on that page. Free plan works (one custom connector) |
| Claude Code | [herobrain.net/connect/claude-code](https://herobrain.net/connect/claude-code) | `claude mcp add --transport http herobrain https://herobrain.net/mcp` |
| Cursor | [herobrain.net/connect/cursor](https://herobrain.net/connect/cursor) | One-click install link, or [`examples/cursor.mcp.json`](examples/cursor.mcp.json) |
| VS Code (GitHub Copilot) | [herobrain.net/connect/vscode](https://herobrain.net/connect/vscode) | One-click install link, or [`examples/vscode.mcp.json`](examples/vscode.mcp.json) as `.vscode/mcp.json` |
| OpenAI Codex | [herobrain.net/connect/codex](https://herobrain.net/connect/codex) | `codex mcp add herobrain --url https://herobrain.net/mcp`, then `codex mcp login herobrain` |
| Google Antigravity | [herobrain.net/connect/antigravity](https://herobrain.net/connect/antigravity) | [`examples/antigravity.mcp_config.json`](examples/antigravity.mcp_config.json) |
| Windsurf (Devin Desktop) | [herobrain.net/connect/windsurf](https://herobrain.net/connect/windsurf) | [`examples/devin.mcp_config.json`](examples/devin.mcp_config.json) |
| LM Studio | [herobrain.net/connect/lm-studio](https://herobrain.net/connect/lm-studio) | One-click install link, then add your `hb_` key |
| Goose | [herobrain.net/connect/goose](https://herobrain.net/connect/goose) | One-click install link, or [`examples/goose.config.yaml`](examples/goose.config.yaml) |
| ChatGPT | [herobrain.net/connect/chatgpt](https://herobrain.net/connect/chatgpt) | Doesn't work on the Free, Go, Plus or Pro plans. Use Claude (its free plan works) |

This repository also ships a [`.mcp.json`](.mcp.json) at its root, so apps that read a project config (such as
Claude Code) pick Herobrain up when you open the folder. Apps that only speak stdio can use
[`examples/mcp-remote.json`](examples/mcp-remote.json) (uses [mcp-remote](https://github.com/geelen/mcp-remote),
needs Node.js).

Scripts and apps without OAuth can use an API key from <https://herobrain.net/me/keys>, sent as
`Authorization: Bearer hb_…`.

### Your first build

```text
Build me a medieval house with Herobrain.
```

More ideas:

- "Use Herobrain to build a small stone watchtower next to a river. Ask me about the palette and the roof first."
- "Build a cozy two-storey cottage with a hip roof, and show me a section through the ground floor."
- "Build a medieval tower I can resize: height, number of floors and wall material."
- "Read the script of my last build and make the walls deeper with stone trim."

## Downloads

Every build is a Minecraft schematic you can download as:

| Format | For |
|---|---|
| `.schem` | WorldEdit (Sponge schematic v3) |
| `.litematic` | Litematica |
| `.nbt` | Create, structure blocks |
| Data pack | Vanilla Minecraft, no mods |
| `.mcstructure` | Bedrock structure blocks. Experimental: common blocks; some details may differ |

The Java Edition formats cover blocks up to Minecraft 1.21.11.

## Tools

| Tool | What it does | Changes data? |
|---|---|---|
| `prepare_build` | First step of a build: classifies it and returns which guides to read, a palette, techniques, pitfalls, a plan and design questions | No |
| `search_docs` | Reads Herobrain's building guides a section at a time (styles, palettes, roofs, interiors, block states, the scripting API) | No |
| `execute_script` | Runs a WorldEdit CraftScript on headless WorldEdit, returns renders and the 3D viewer, and saves the build (private until you publish it) | Creates a build |
| `read_script` | Shows one of your saved scripts with line numbers | No |
| `edit_script` | Edits a saved script and runs it again, updating the same build. It can also publish your build or make it private again | Updates your build |
| `render_view` | Renders an existing build from new cameras (interior, corner, cutaway) without rebuilding it | Saves the new views |
| `delete_build` | Permanently deletes one of your builds, only when you ask | Deletes |
| `place_in_world` | Queues one of your builds (private or published), or a published build, for one of **your own** Minecraft servers running the Herobrain plugin | Queues a paste |

The in-chat 3D viewer also uses a few app-only tools that the assistant does not call directly.

## Privacy and safety

- **Your builds are private by default.** New builds are visible only to you, in
  [My builds](https://herobrain.net/me/builds), until you publish one. Herobrain asks your assistant to check with
  you before publishing, and you can publish or make a build private again at any time. A published build appears
  in the public [gallery](https://herobrain.net/gallery) with its name, your creator name, renders and downloads.
  You can still send a private build to your own Minecraft server.
- **Your email, prompts and scripts stay private.** Builds show a creator name you choose, never your email.
- **What we store**: your email and name from Google or GitHub, and what you build. No ad trackers, no sale of data.
  You can delete any build, or ask us to delete your account.
- **Scripts run sandboxed** on our servers, with time and size limits. Nothing runs on your computer.
- **Minecraft servers**: `place_in_world` only targets servers you registered yourself, each with its own key.
- **Free, with fair-use limits.** No credits and no payments. A fair-use limit per account only stops abuse; normal
  use never reaches it. If you ever hit one, the message says when it resets.
- Full details: [Privacy policy](https://herobrain.net/privacy) · [Terms](https://herobrain.net/terms).

## Links and support

- Website: <https://herobrain.net> · Gallery: <https://herobrain.net/gallery>
- Setup for every app: <https://herobrain.net/connect> · FAQ: <https://herobrain.net/faq>
- For AI agents: <https://herobrain.net/llms.txt> · [MCP server card](https://herobrain.net/.well-known/mcp/server-card.json)
- **Something broke, or a build came out wrong?** [Open an issue](../../issues/new/choose). Include the build link
  and which assistant you used. Never paste API keys or private data.
- **Security problems**: please don't open a public issue. See [SECURITY.md](SECURITY.md).
- **Anything else**: support@herobrain.net.

## Find Herobrain in

- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=net.herobrain/minecraft-builder) (`net.herobrain/minecraft-builder`)
- [Glama](https://glama.ai/mcp/connectors/net.herobrain/herobrain-ai-minecraft-builder)
- [mcpservers.org](https://mcpservers.org/servers/herobrain-net-connect)

## License

The documentation, images and configuration examples in **this repository** are licensed under
[CC BY 4.0](LICENSE). That license does **not** cover the Herobrain service, its source code, the Herobrain name or
logo, or the builds in the gallery. The service is proprietary and not open source; its use is governed by the
[Terms](https://herobrain.net/terms). See [NOTICE.md](NOTICE.md).

---

<sub>NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.
Herobrain is made by KarmaByte.</sub>
