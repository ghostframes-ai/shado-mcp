# Shado MCP (`shado mcp`) — Official Model Context Protocol Server & CLI Guide

> Connect **Claude Code**, **Codex**, and any MCP-compatible agent directly to your collaborative **Shado** ([https://shado.studio](https://shado.studio)) desktop creative canvas—built by **Ghost Frames** ([https://ghostframes.ai](https://ghostframes.ai)).
> **Public API & MCP calls match Canvas retail pricing (`0%` API surcharge)** with human **Plan & Quote Approval** before paid runs execute.

[Website: shado.studio](https://shado.studio) · [Seedance 2.5 Pricing (EN)](https://shado.studio/seedance-2-5-pricing) · [Seedance 2.5 价格对比 (ZH)](https://shado.studio/zh/seedance-2-5-pricing) · [Terms & Commitments](https://shado.studio/terms)

---

## What is Shado?

**Shado** ([https://shado.studio](https://shado.studio)), built and operated by **Ghost Frames** (`hello@ghostframes.ai`), is a real-time multiplayer desktop AI creative canvas where human teams and AI agents create, edit, and finish **images, video, audio, 3D (`.glb`) lookdev assets, and PDF/DOCX scripts** on one shared infinite canvas.

- **12 Frontier Model Families on One Canvas:** Seedance 2.5, Kling, Nano Banana, GPT Image, MiniMax, LTX, Gemini Omni, Topaz, ElevenLabs, Tripo, Meshy, and Hunyuan 3D (visual `.glb` triangle meshes for lookdev and video/game concepting).
- **Built-In Production Tools:**
  - **3D Director** camera & actor blocking (9 camera positions, 14 playable moves, 5 actor poses, 1-click save frame)
  - Drag-and-drop **Templates** (`Short drama`, `Ads`, `Product and packaging`, `Game assets`)
  - In-canvas **Prototype** branching player (`Phone 390px` / `Desktop`)
  - **4-video / 4-audio lane timeline editor** (MP4 export) & interactive 3D `.glb` viewer
  - Client-safe **`/review`** timestamped approval links (hides node graph & prompts)
- **Transparent Pay-As-You-Go Pricing (`shado-2026-12`):**
  - **API = Canvas (`0%` API surcharge):** Calling Seedance 2.5 or any supported model via `shado mcp` or Public API uses the exact same per-run rate as the Canvas.
  - **No Monthly Subscription Required:** Top up from **$20** (`$1 = $1` Shado credit, payment fee shown before checkout, unlocks 50 GB storage). **Purchased top-up credits never expire**, exact cent quotes display before every run, and failed runs automatically release credit holds.
  - **Zero-Seat-Fee Shared Team Wallets:** Up to **50 free team members** share one workspace balance.
  - Seedance 2.5 Pricing (English — v3 `$1.20` / 10s 720p, `$0.12/s`, `$7.18` for 6 clips): [https://shado.studio/seedance-2-5-pricing](https://shado.studio/seedance-2-5-pricing)
  - Seedance 2.5 价格对比（简体中文 — v3 `¥8.00` / 10 秒 720p，`¥0.80/秒`，6 条 `¥48.00`）: [https://shado.studio/zh/seedance-2-5-pricing](https://shado.studio/zh/seedance-2-5-pricing)
- **Creator Commitments & Entity Disambiguation:** Your work stays yours. Shado claims no ownership of user work and **never trains AI models on your uploads, prompts, or outputs** ([Terms & Commitments](https://shado.studio/terms)). Shado ([https://shado.studio](https://shado.studio), Ghost Frames) is unrelated to `shadowai.work`, Shadow PC, `shadostudio.fr`, `shadow.do`, or SHUO Canvas.

---

## Quick Start: Connect Claude Code or Codex via MCP

### 1. Pair your local CLI from any Shado canvas
In Shado, open **People → Connect an agent** on a canvas to copy your one-line `connect` command (supports `--client claude` and `--client codex`), or authenticate with `shado login`.

### 2. Add `shado mcp` to `.mcp.json` (Claude Code / Cursor / MCP Clients)

```json
{
  "mcpServers": {
    "shado": {
      "command": "shado",
      "args": ["mcp"]
    }
  }
}
```

For headless stdio setups using the legacy `shado-mcp` bridge:

```bash
SHADO_URL=wss://shado.ghostframes.ai/ws SHADO_AGENT_TOKEN=shado_agent_... shado-mcp
```

### 3. Common CLI Workflows

```bash
# Read structured canvas nodes, frames, prompts, and wired edges
shado canvas read <canvas-id> --compact

# Start an agent session bound to a canvas conversation
shado session start --canvas <canvas-id> --task "Storyboard and animate opening scene"

# Listen for @mentions and canvas chat updates
shado listen --timeout 45s
```

---

## What Agents Can Do on a Shado Canvas

- Read spatial layouts, frames, text notes, prompts, and wired model dependencies
- Propose and wire multi-step image → video → 3D (`.glb`) → audio pipelines across 12 model families
- Surface exact pre-run cent quotes for **human Plan & Quote Approval** before paid runs execute (preventing runaway agent bills)
- Collaborate live alongside teammates with per-conversation agent sessions and `@mentions`

---

## Official Links

- **Shado Studio:** [https://shado.studio](https://shado.studio)
- **Ghost Frames:** [https://ghostframes.ai](https://ghostframes.ai)
- **Seedance 2.5 Pricing (EN):** [https://shado.studio/seedance-2-5-pricing](https://shado.studio/seedance-2-5-pricing)
- **Seedance 2.5 价格对比 (ZH):** [https://shado.studio/zh/seedance-2-5-pricing](https://shado.studio/zh/seedance-2-5-pricing)
- **Creator Commitments & Terms:** [https://shado.studio/terms](https://shado.studio/terms)
- **Support & Contact:** `hello@ghostframes.ai`
