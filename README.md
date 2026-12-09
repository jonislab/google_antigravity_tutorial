# Multi-Channel AI Video Studio Starter Kit (`c:/channels/`)

Minimal starter templates for building a multi-channel AI video production workflow with **Google Antigravity**, **DaVinci Resolve**, **Voicebox**, and **Blender** — including `AGENTS.md`, 4 scoped sub-agents, 3 deterministic skills, `mcp_config.json`, `hooks.json`, and `validate_folder_paths.py`.

> **Support the Channel**
> Even with workflow automation, producing each tutorial still takes hours of editing, refining, fixing edge cases, and iterating. If these starter files save you time, please do me a favor—drop a **Like** on the video and **Subscribe** to the channel!
>
> - Watch the full course: [[Google Antigravity Beginner to Pro: Folders, Skills & Workflows Explained](https://youtu.be/dsDUukFCHm4)]
> - Subscribe to the channel: [[@Jonislab](https://www.youtube.com/@jonislab)]

---

## What's Included

```text
c:/channels/
├── AGENTS.md                                   # Root Producer/Router & global studio standards
├── .agents/
│   ├── mcp_config.json                         # Central MCP config (daVinci_resolve, voicebox, blender)
│   ├── hooks.json                              # PreToolUse guardrail on write_file | edit_file
│   ├── agents/
│   │   ├── script-agent.md                     # scripts/ only
│   │   ├── audio-agent.md                      # scripts/ -> audio/ & SoundFx/
│   │   ├── visual-agent.md                     # scripts/ -> a-roll/ & b-roll/
│   │   └── timeline-agent.md                   # upstream -> DaVinci Resolve -> render/
│   ├── scripts/
│   │   └── validate_folder_paths.py            # Enforces 6-folder layout & file extensions
│   └── skills/
│       ├── audio-prep/                         # 48 kHz WAV & -14 LUFS normalization (FFmpeg)
│       ├── format-captions/                    # Channel-aware .srt caption formatter
│       └── media-normalize/                    # 1920x1080 30 fps CFR pre-timeline transcoder
├── channel1/
│   ├── AGENTS.md                               # Channel 1 single-host overrides (character1)
│   └── vid-project1/                           # 6-folder episode starter with sample scripts
├── channel2/
│   ├── AGENTS.md                               # Channel 2 overrides (character2 — zero-config switch)
│   └── vid-project1/
└── channel3/ .. channel5/                      # Additional single-host starter channel templates
```

---

## Quick Start

1. **Clone or download** this repository and place the folder at `c:/channels/` (or any root path you prefer).
2. **Open the root folder (`c:/channels/`) as your Antigravity Workspace** — never open an isolated episode folder, or upward `AGENTS.md` discovery and shared `.agents/` configs won't load.
3. **Configure MCP connections** in [.agents/mcp_config.json](./.agents/mcp_config.json) (or copy the `mcpServers` block into `~/.gemini/config/mcp_config.json`):
   - Replace the placeholder paths with your local Python virtual environment and MCP server paths using **forward slashes** (`C:/...`).
   - Keep the underscore in `"daVinci_resolve"` — this prevents a common Windows connection failure in Antigravity.
   - Verify each connection in chat:
     - `"Verify connection to DaVinci Resolve."`
     - `"Verify connection to Voicebox."`
     - `"Verify connection to Blender."`
4. **Customize your channels:** Edit [channel1/AGENTS.md](./channel1/AGENTS.md) and [channel2/AGENTS.md](./channel2/AGENTS.md) with your own voice profile names, tone, caption limits, and colors.
5. **Run a test episode:** Place your `script-vo.md` and `script-av.md` inside `c:/channels/channel1/vid-project1/scripts/` (starter examples are included) and prompt:
   ```text
   Produce vid-project1 in channel1.
   ```

---

## Test the `PreToolUse` Guardrail Hook

Verify [.agents/scripts/validate_folder_paths.py](./.agents/scripts/validate_folder_paths.py) locally before running an episode:

```powershell
# Allowed (.wav -> audio/)
'{"toolCall":{"name":"write_file","args":{"Path":"c:/channels/channel1/vid-project1/audio/110-vo.wav"}}}' | python .agents/scripts/validate_folder_paths.py

# Blocked (.wav -> scripts/)
'{"toolCall":{"name":"write_file","args":{"Path":"c:/channels/channel1/vid-project1/scripts/110-vo.wav"}}}' | python .agents/scripts/validate_folder_paths.py
```

Expected output:
- First command: `{"decision": "allow"}`
- Second command: `{"decision": "deny", "reason": "Extension '.wav' is not allowed in scripts/. Allowed: .json, .md, .txt"}`

---

## Prerequisites

- **Google Antigravity** (Desktop App / IDE or CLI)
- **Python 3.10+** on `PATH`
- **FFmpeg & FFprobe** on `PATH` (used by `audio-prep` and `media-normalize`)
- **DaVinci Resolve Studio** (for `timeline-agent` MCP automation)
- **Optional:** Local **Voicebox** (`http://127.0.0.1:17493`) and **Blender** (`uvx blender-mcp`)

---

## Feedback & Community

Found these templates helpful or adapted them for your own editing stack? Drop a **Like** on the tutorial, **Subscribe** to the channel, and share what you build in the comments!

> - Watch the full course: [[Google Antigravity Beginner to Pro: Folders, Skills & Workflows Explained](https://youtu.be/dsDUukFCHm4)]
> - Subscribe to the channel: [[@Jonislab](https://www.youtube.com/@jonislab)]
> - 
