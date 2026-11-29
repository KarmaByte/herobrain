<div align="center">

<img src="docs/images/logo-256.png" width="96" height="96" alt="Herobrain logo">

# Herobrain: AI Minecraft builder (MCP server)

**Describe a build to your AI assistant. Get a real Minecraft build back:
a 3D viewer in the chat, renders, sliders to make variants, and a `.schem` you can paste with WorldEdit.**

[![Website](https://img.shields.io/badge/site-herobrain.net-2b7a3d)](https://herobrain.net)
[![Gallery](https://img.shields.io/badge/gallery-try%20builds%20without%20an%20account-2b7a3d)](https://herobrain.net/gallery)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-net.herobrain%2Fminecraft--builder-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=net.herobrain/minecraft-builder)
[![Herobrain MCP connector on Glama](https://glama.ai/mcp/connectors/net.herobrain/herobrain-ai-minecraft-builder/badges/score.svg)](https://glama.ai/mcp/connectors/net.herobrain/herobrain-ai-minecraft-builder)
[![Docs license: CC BY 4.0](https://img.shields.io/badge/docs-CC%20BY%204.0-lightgrey)](LICENSE)

[**Connect in 2 minutes**](https://herobrain.net/connect) · [Gallery](https://herobrain.net/gallery) · [Report a problem](../../issues/new/choose)

</div>

> [!NOTE]
> This repository holds **documentation, configuration examples and the issue tracker** for Herobrain.
> Herobrain is a **hosted service** at `https://herobrain.net/mcp`. Its source code is not published, and there is
> nothing to install or self-host.

## Built with Herobrain

Every image below is a real build from the public gallery, made by an AI assistant through Herobrain. Click one to
open it in the 3D viewer. Builds marked with sliders can be changed right in the browser, no account needed.

| | | |
|:---:|:---:|:---:|
| [![Japanese castle with cherry blossoms](https://herobrain.net/api/gallery/52ac3c13-194b-4595-96c2-35f2af2a9f38/render/isometric?w=480)](https://herobrain.net/builds/52ac3c13-194b-4595-96c2-35f2af2a9f38) | [![Floating sky castle](https://herobrain.net/api/gallery/fd96451a-6484-4fa5-8b6f-c55f091b6ffa/render/isometric?w=480)](https://herobrain.net/builds/fd96451a-6484-4fa5-8b6f-c55f091b6ffa) | [![Pirate frigate with cannons](https://herobrain.net/api/gallery/5ad5bf5c-6adb-4a21-b77e-c8a6e707b715/render/isometric?w=480)](https://herobrain.net/builds/5ad5bf5c-6adb-4a21-b77e-c8a6e707b715) |
| Japanese castle with cherry blossoms | Floating sky castle | Pirate frigate with cannons |
| [![Elven tree house village](https://herobrain.net/api/gallery/874e5c86-efd7-417f-aa76-e228b05650f3/render/isometric?w=480)](https://herobrain.net/builds/874e5c86-efd7-417f-aa76-e228b05650f3) | [![Domed baroque cathedral with library](https://herobrain.net/api/gallery/f697a96e-90ca-45ad-a41c-f5b63f5cfbd0/render/isometric?w=480)](https://herobrain.net/builds/f697a96e-90ca-45ad-a41c-f5b63f5cfbd0) | [![Viking mega longhouse](https://herobrain.net/api/gallery/930efef0-6e38-47e1-b57c-a3e3e32f8f3c/render/isometric?w=480)](https://herobrain.net/builds/930efef0-6e38-47e1-b57c-a3e3e32f8f3c) |
| Elven tree house village | Domed baroque cathedral | Viking mega longhouse |

More in the [gallery](https://herobrain.net/gallery).

## What it does

You make the design calls (style, palette, roof, floor plan). Your assistant writes a WorldEdit script, Herobrain
runs it on a real headless WorldEdit 7 and sends back what came out.

- **3D viewer in the chat.** In Claude, each build opens as an interactive viewer: orbit, zoom, fly inside.
- **One build, endless variants.** Builds come with sliders for size, floors, style or materials. Move one and the
  build regenerates in seconds.
- **The AI checks its own work.** It gets isometric, front, side, back, top and cross-section renders, and fixes
  what looks wrong.
- **Iterate instead of starting over.** "Make the walls deeper", "add a second floor": it edits the same script.
- **Take it into your world.** Download a Sponge `.schem` and paste it with WorldEdit, or send it to your own Paper
  server with the Herobrain plugin.
- **Bring your own AI.** Herobrain has no model of its own. It works with Claude, ChatGPT, Claude Code, Cursor,
  VS Code, Devin Desktop and any MCP client with remote servers.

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
| Price | Free, with daily limits (see below) |

Step-by-step guide with screenshots for every client: **<https://herobrain.net/connect>**.

### Claude (web and desktop)

One click: **[Add to Claude](https://herobrain.net/connect)** opens Claude's "Add custom connector" window already
filled in. By hand:

1. **Customize → Connectors → + → Add custom connector**.
2. Name `Herobrain`, URL `https://herobrain.net/mcp`, **Add**.
3. Sign in with Google or GitHub.
4. In a chat: **+ → Connectors** → switch Herobrain on.

The free Claude plan allows one custom connector. The 3D viewer appears inline in Claude.

### Claude Code

```bash
claude mcp add --transport http herobrain https://herobrain.net/mcp
```

Then run `/mcp`, pick `herobrain` and sign in. Add `--scope user` before the name to use it in every project.

### ChatGPT (web)

Works on **Plus and Pro** (may need Developer mode) and on **Business, Enterprise and Edu** (your workspace admin
may have to allow it). Free and Go may not have custom connectors: use Claude instead, its free plan works.

1. **Settings → Apps → Create** (or **Add custom connector**). Don't see the option? Turn on Developer mode first:
   **Settings → Apps → Advanced settings → Developer mode**.
2. Name `Herobrain`, URL `https://herobrain.net/mcp`, authentication **OAuth**, then create it.
3. Sign in, then pick Herobrain from the **+** menu (or type `@`) in a chat.

### Cursor, VS Code, Devin Desktop and others

Ready-to-copy configs are in [`examples/`](examples):

| Client | File |
|---|---|
| Cursor | [`examples/cursor.mcp.json`](examples/cursor.mcp.json) → `~/.cursor/mcp.json` |
| VS Code (GitHub Copilot) | [`examples/vscode.mcp.json`](examples/vscode.mcp.json) → `.mcp.json` in the workspace |
| Devin Desktop (formerly Windsurf) | [`examples/devin.mcp_config.json`](examples/devin.mcp_config.json) |
| stdio-only clients | [`examples/mcp-remote.json`](examples/mcp-remote.json) (uses [mcp-remote](https://github.com/geelen/mcp-remote), needs Node.js) |

Scripts and agent frameworks without OAuth can use an API key from <https://herobrain.net/account/keys>, sent as
`Authorization: Bearer hb_…`.

### Your first build

```text
Use Herobrain to build a small stone watchtower next to a river. Before you start, ask me about the
block palette and the roof shape. Then show me the renders and tell me what you would improve.
```

More ideas:

- "Build a cozy two-storey cottage with a hip roof, and show me a section through the ground floor."
- "Make a fantasy lighthouse on a small rocky island, then render it from the back."
- "Build a medieval tower I can resize: height, number of floors and wall material."
- "Read the script of my last build and make the walls deeper with stone trim."

## Tools

| Tool | What it does | Changes data? |
|---|---|---|
| `prepare_build` | Reads the request and returns a build plan, the guides to read, a palette and design questions | No |
| `search_docs` | Reads Herobrain's building guides (styles, roofs, interiors, block states…) | No |
| `execute_script` | Runs a WorldEdit CraftScript and returns renders, stats, the 3D viewer and a saved build (private until you publish it) | Creates a build |
| `read_script` | Shows one of your saved scripts with line numbers | No |
| `edit_script` | Edits a saved script and re-runs it, updating the same build. With `publish`, publishes your build or makes it private again | Updates your build |
| `render_view` | Renders a build from other angles or as a cross-section, without rebuilding | Saves the new views |
| `delete_build` | Permanently deletes one of your builds | Deletes |
| `place_in_world` | Queues a build for **your own** Minecraft server through the Herobrain plugin | Queues a paste |

The in-chat 3D viewer also uses app-only tools (`get_schematic`, `viewer_get_build`, `viewer_rebuild`) that the
assistant does not call directly.

## Limits, privacy and safety

- **Free, with daily limits per account**: 60 new builds, 150 edits, 150 extra renders and 30 sends to a Minecraft
  server per 24 hours, plus short burst limits. Limits can change; the error message says when yours resets.
- **What is public**: during the beta, builds you save are **private**: only you see them, in
  [My builds](https://herobrain.net/me/builds). Herobrain tells the assistant to ask you before publishing one, and you can publish or
  make it private again there at any time. A published build appears in the public
  [gallery](https://herobrain.net/gallery) with its name, your display name, renders and a schematic download.
  Your email, prompts and scripts always stay private.
- **What we store**: your email and display name from Google or GitHub, and what you build. No ad trackers, no
  sale of data. You can delete any build with `delete_build`, or ask us to delete your account.
- **Scripts run sandboxed** on our servers, with time and size limits. Nothing runs on your computer.
- **Minecraft servers**: `place_in_world` only targets servers you registered yourself, each with its own key.
- Full details: [Privacy policy](https://herobrain.net/privacy) · [Terms](https://herobrain.net/terms).

## Feedback and support

- **Something broke, or a build came out wrong?** [Open an issue](../../issues/new/choose). Include the build link
  and which assistant you used. Never paste API keys or private data.
- **Security problems**: please don't open a public issue. See [SECURITY.md](SECURITY.md).
- **Anything else**: support@herobrain.net.

## Find Herobrain in

- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=net.herobrain/minecraft-builder) (`net.herobrain/minecraft-builder`)
- [Glama](https://glama.ai/mcp/connectors/net.herobrain/herobrain-ai-minecraft-builder)
- [mcpservers.org](https://mcpservers.org)

## License

The documentation, images and configuration examples in **this repository** are licensed under
[CC BY 4.0](LICENSE). That license does **not** cover the Herobrain service, its source code, the Herobrain name or
logo, or the builds in the gallery. The service is proprietary and not open source; its use is governed by the
[Terms](https://herobrain.net/terms). See [NOTICE.md](NOTICE.md).

---

<sub>NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.
Herobrain is made by KarmaByte.</sub>
