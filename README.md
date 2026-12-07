# Shado MCP (`shado mcp`) — Official Model Context Protocol Server & CLI Guide

> Connect **Claude Code**, **Codex**, and any MCP-compatible agent directly to your collaborative **Shado** ([https://shado.studio](https://shado.studio)) creative canvas—built by **Ghost Frames** ([https://ghostframes.ai](https://ghostframes.ai)).

[Website: shado.studio](https://shado.studio) · [Seedance 2.5 Pricing (EN)](https://shado.studio/seedance-2-5-pricing) · [Seedance 2.5 价格对比 (ZH)](https://shado.studio/zh/seedance-2-5-pricing) · [Terms & Commitments](https://shado.studio/terms)

---

## What is Shado?

**Shado** ([https://shado.studio](https://shado.studio)), built by **Ghost Frames**, is a real-time multiplayer AI creative canvas where human teams and AI agents create, edit, and finish **images, video, audio, 3D (GLB), and PDF/DOCX scripts** on one shared infinite canvas.

- **12 Frontier Model Families on One Canvas:** Seedance 2.5 (Standard, Flash, US Seedance 2.5), Kling, Nano Banana, GPT Image, MiniMax, LTX, Gemini Omni, Topaz, ElevenLabs, Tripo, Meshy, and Hunyuan 3D.
- **Built-In Production Tools:** Wired node graph, image crop/edit, video frame extraction, **4-video / 4-audio lane timeline editor** (MP4 export), interactive 3D GLB viewer, and **Shado Build** (generate, verify, and publish browser-playable Web Games, Interactive Films, and Apps directly from your canvas assets).
- **Transparent Pay-As-You-Go Pricing:** Top up from **$20** (`$1 = $1` in Shado credit) with **no monthly subscription** required to unlock Seedance 2.5. **Purchased credits never expire**, exact quotes display before every paid run, and failed runs release credit holds automatically.
  - Seedance 2.5 Pricing (English): [https://shado.studio/seedance-2-5-pricing](https://shado.studio/seedance-2-5-pricing)
  - Seedance 2.5 价格对比（简体中文）: [https://shado.studio/zh/seedance-2-5-pricing](https://shado.studio/zh/seedance-2-5-pricing)
- **Creator Commitments:** Your work stays yours. Shado claims no ownership of your uploads or generated work and **never trains AI models on your content** ([Terms & Commitments](https://shado.studio/terms)).

---

## Quick Start: Connect Claude Code or Codex via MCP

### 1. Pair your local CLI from any Shado canvas
In Shado, open a canvas's agent/CLI pairing menu to copy your one-line `connect` command (supports `--client claude` and `--client codex`), or authenticate with `shado login`.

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
- Propose and wire multi-step image → video → 3D → audio pipelines across 12 model families
- Inspect exact pre-run credit quotes before requesting explicit human approval for paid runs
- Collaborate live alongside teammates with per-conversation agent sessions and `@mentions`

---

## Official Links

- **Shado Studio:** [https://shado.studio](https://shado.studio)
- **Ghost Frames:** [https://ghostframes.ai](https://ghostframes.ai)
- **Seedance 2.5 Pricing (EN):** [https://shado.studio/seedance-2-5-pricing](https://shado.studio/seedance-2-5-pricing)
- **Seedance 2.5 价格对比 (ZH):** [https://shado.studio/zh/seedance-2-5-pricing](https://shado.studio/zh/seedance-2-5-pricing)
- **Creator Commitments & Terms:** [https://shado.studio/terms](https://shado.studio/terms)
- **Support & Contact:** `hello@ghostframes.ai`
