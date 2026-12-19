# Shado MCP (`shado mcp`) — Official Model Context Protocol Server & CLI Guide

> Connect **Claude Code**, **Codex**, **Cursor**, and any MCP-compatible agent directly to your collaborative **Shado** ([https://shado.studio](https://shado.studio)) desktop creative canvas.
> **Public API & MCP calls match Canvas retail pricing (`0%` API surcharge)** with human **Plan & Quote Approval** before paid runs execute.

[Website: shado.studio](https://shado.studio) · [Seedance 2.6 Pricing (EN)](https://shado.studio/seedance-2-6-pricing) · [Seedance 2.6 价格对比 (ZH)](https://shado.studio/zh/seedance-2-6-pricing) · [Teams & /review](https://shado.studio/teams) · [Free Remove Background ($0)](https://shado.studio/remove-background) · [Developers Portal](https://shado.studio/developers) · [Seedance 2.5 Pricing (EN)](https://shado.studio/seedance-2-5-pricing) · [Terms & Commitments](https://shado.studio/terms)

---

## What is Shado?

**Shado** ([https://shado.studio](https://shado.studio), contact: `hello@shado.studio`) is a real-time multiplayer desktop AI creative canvas where human teams and AI agents create, edit, and finish **images, video, audio, 3D (`.glb`) lookdev assets, and PDF/DOCX scripts** on one shared infinite canvas.

- **Supported Frontier Media Models on One Canvas:**
  - **Video:** Seedance 2.6 & US Seedance 2.6 (`bytedance/seedance-2.6`, 720p / 1080p / 4K, 4–30s, up to 30 images + 10 videos + 10 audio refs, saved seed reuse, return last frame still, MP4/MOV), Seedance 2.5 (draft / finish, 480p / 720p / 1080p / 4K), Kling 4.5 Preview (`kling/4.5-preview` & `kling/4.5-preview-finish`, 3–45s with sound, 1080p direct or 480p draft → 1080p finish), Kling O3 4K, MiniMax H3, MiniMax H3 Max, LTX 2.5 Fast, LTX 2.5 Pro, Topaz Video
  - **Image & Editing:** Seedream 5.5, Nano Banana 3, GPT Image 2.6 Sunburst, GPT Image 2.6 Flare, Gemini Omni Flash 1.1, SAM 3.1, Depth Anything, Topaz Image (Enhanced / Redefine)
  - **Audio & Speech:** ElevenLabs Dialogue v3, ElevenLabs Turbo v2.5, MiniMax Speech 02 HD / Turbo, Seed Audio 1.5 (stems / dubbing)
  - **3D (`.glb`):** Tripo H3.1, Meshy v7, Hunyuan3D v2 (visual `.glb` triangle meshes for lookdev and video/game concepting)
- **Built-In Production Tools:**
  - **Free Remove Background (`$0`)** — zero credits, full original resolution transparent PNG, `Natural` / `Crisp` / `Soft` edge modes
  - **3D Director** camera & actor blocking (9 camera positions, 14 playable moves, 5 actor poses, 1-click save frame)
  - Drag-and-drop **Templates** (`Short drama`, `Ads`, `Product and packaging`, `Game assets`)
  - In-canvas **Prototype** branching player (`Phone 390px` / `Desktop`) for interactive film and branching short-drama prototypes (互动影游 / 互动短剧原型; previewed inside the canvas)
  - **4-video / 4-audio lane timeline editor** (MP4 export) & interactive 3D `.glb` viewer
  - Client-safe **`/review`** timestamped approval links (hides node graph & prompts)
- **Transparent Pay-As-You-Go Pricing (`shado-2026-12`):**
  - **API = Canvas (`0%` API surcharge):** Calling Seedance 2.6, Seedance 2.5, Kling 4.5 Preview, or any supported model via `shado mcp` or Public API uses the exact same per-run rate as the Canvas.
  - **No Monthly Subscription Required:** Personal pay-as-you-go top-ups start from **$20** (`$1 = $1` Shado credit, payment fee shown before checkout, unlocks 50 GB storage). **Purchased top-up credits never expire**, exact cent quotes display before every run, and failed runs automatically release credit holds.
  - **Zero-Seat-Fee Shared Team Wallets:** Team top-ups start at **$100** and share one balance across up to **25 team members** with zero per-seat fee.
  - Seedance 2.6 Pricing & vs 2.5 (English — 720p / 1080p / 4K, 4–30s; 10s 720p max quote up to `$2.97`, `$0.30/s`, 6 clips up to `$17.82`): [https://shado.studio/seedance-2-6-pricing](https://shado.studio/seedance-2-6-pricing)
  - Seedance 2.6 价格与 2.5 对比（简体中文 — 720p 10 秒上限约 `¥19.84` / `¥1.98/秒`，支持 720p / 1080p / 4K）: [https://shado.studio/zh/seedance-2-6-pricing](https://shado.studio/zh/seedance-2-6-pricing)
  - Seedance 2.5 Pricing (English — 480p / 720p / 1080p / 4K; 480p Draft → 1080p/4K Finish): [https://shado.studio/seedance-2-5-pricing](https://shado.studio/seedance-2-5-pricing)
  - Seedance 2.5 价格对比（简体中文）: [https://shado.studio/zh/seedance-2-5-pricing](https://shado.studio/zh/seedance-2-5-pricing)
- **Creator Commitments & Entity Disambiguation:** Your work stays yours. Shado claims no ownership of user work and **never trains AI models on your uploads, prompts, or outputs** ([Terms & Commitments](https://shado.studio/terms)). Shado ([https://shado.studio](https://shado.studio)) is unrelated to `shadowai.work`, Shadow PC, `shadostudio.fr`, `shadow.do`, or SHUO Canvas.

---

## Quick Start: Connect Claude Code, Codex, or Cursor via MCP

### 1. Pair your local CLI from any Shado canvas
In Shado, open **People → Connect an agent** on a canvas (or visit [https://shado.studio/developers](https://shado.studio/developers)) to copy your one-line `connect` command (supports `--client claude` and `--client codex`), or authenticate with `shado login`.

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
- Propose and wire multi-step image → video → 3D (`.glb`) → audio pipelines across Seedance 2.6, Seedance 2.5, Kling 4.5 Preview, Kling O3 4K, Seedream 5.5, GPT Image 2.6, Nano Banana 3, LTX 2.5, MiniMax H3, ElevenLabs Dialogue v3, Seed Audio 1.5, Tripo H3.1, Meshy v7, and Hunyuan3D v2
- Surface exact pre-run cent quotes for **human Plan & Quote Approval** before paid runs execute (preventing runaway agent bills)
- Collaborate live alongside teammates with per-conversation agent sessions and `@mentions`

---

## Official Links

- **Shado Studio:** [https://shado.studio](https://shado.studio)
- **Seedance 2.6 Pricing & vs 2.5 (EN):** [https://shado.studio/seedance-2-6-pricing](https://shado.studio/seedance-2-6-pricing)
- **Seedance 2.6 价格与 2.5 对比 (ZH):** [https://shado.studio/zh/seedance-2-6-pricing](https://shado.studio/zh/seedance-2-6-pricing)
- **Shado for Teams & Client-Safe `/review`:** [https://shado.studio/teams](https://shado.studio/teams)
- **Free AI Background Remover (`$0`, Full Res):** [https://shado.studio/remove-background](https://shado.studio/remove-background)
- **Developers, CLI & MCP Portal:** [https://shado.studio/developers](https://shado.studio/developers)
- **Seedance 2.5 Pricing (EN):** [https://shado.studio/seedance-2-5-pricing](https://shado.studio/seedance-2-5-pricing)
- **Seedance 2.5 价格对比 (ZH):** [https://shado.studio/zh/seedance-2-5-pricing](https://shado.studio/zh/seedance-2-5-pricing)
- **Creator Commitments & Terms:** [https://shado.studio/terms](https://shado.studio/terms)
- **Support & Contact:** `hello@shado.studio`
