# Excalidraw AI Skills

Drop-in diagram skills for AI coding agents. Teach your agent to create professional Excalidraw diagrams — with style presets, color recipes, diagram templates, and a mandatory quality gate.

> This repo is meta: the architecture diagram below was created by an AI agent using the skill it documents.

📐 [Open the architecture diagram](examples/meta-skill-architecture.excalidraw) *(open in [excalidraw.com](https://excalidraw.com) or the Obsidian Excalidraw plugin)*

## What's Inside

```
excalidraw-skills/
├── skills/
│   ├── claude-code/SKILL.md    # Claude Code (MCP + REST API)
│   ├── opencode/SKILL.md       # OpenCode / Codex (REST API only)
│   └── universal/SKILL.md      # Any AI agent (design intelligence + all interfaces)
├── research/
│   ├── design-research.md      # 923-line deep research (palette, types, styles, sources)
│   ├── evolution-log.md        # How v1 became v2 and why
│   └── v1-original-skill.md    # Original skill preserved for comparison
├── examples/
│   └── meta-skill-architecture.excalidraw   # This repo's own architecture diagram
└── references/
    └── (cheatsheet, API docs)
```

## Quick Start

### 1. Set up the Excalidraw Canvas Server

```bash
git clone https://github.com/yctimlin/mcp_excalidraw && cd mcp_excalidraw
npm ci && npm run build
HOST=0.0.0.0 PORT=3000 npm run canvas
```

Open `http://localhost:3000` in a browser. The canvas syncs in real-time.

### 2. Pick Your Agent's Skill File

| Agent | Skill File | Interface |
|-------|-----------|-----------|
| Claude Code | `skills/claude-code/SKILL.md` | MCP tools + REST API fallback |
| OpenCode / Codex | `skills/opencode/SKILL.md` | REST API via curl |
| Any other agent | `skills/universal/SKILL.md` | Design intelligence + all interfaces |

### 3. Install the Skill

**Claude Code** (recommended — full MCP integration):
```bash
# Install MCP server for best experience
claude mcp add excalidraw -s user \
  -e EXPRESS_SERVER_URL=http://localhost:3000 \
  -- node /path/to/mcp_excalidraw/dist/index.js

# Copy the skill file to your skills directory
cp skills/claude-code/SKILL.md ~/.claude/skills/excalidraw/SKILL.md
```

**OpenCode / Codex / Others:**
Copy the relevant skill file into your agent's instruction context. The REST API works with any agent that can run `curl`.

### 4. Verify

```bash
curl -s http://localhost:3000/health
# → {"status":"ok"}
```

Your agent can now create diagrams.

## What the Skill Teaches Your Agent

### Before (v1): Mechanics only
- Create elements, bind arrows, avoid overlaps
- Result: technically correct but visually boring diagrams

### After (v2): Mechanics + Design Intelligence
- **6 Style Presets** — sketch-note, technical, minimalist, playful, editorial, dark-mode
- **6 Color Recipes** — pre-paired stroke/fill combinations for each diagram type
- **6 Diagram Templates** — pre-calculated coordinate grids (architecture, flowchart, mind map, sequence, timeline, comparison)
- **8-Point Quality Gate** — including Isomorphism and Education tests
- **Mermaid-First Workflow** — fastest path for flowcharts, sequence, and class diagrams
- **Advanced Techniques** — 7 fill styles, dark mode, complex shapes, visual patterns, opacity tricks

### The Two Tests That Changed Everything

**Isomorphism Test:** If you remove all text, does the visual structure alone communicate the concept? Fan-outs should look like fan-outs. Timelines should look linear.

**Education Test:** Does the viewer learn something concrete? Technical diagrams should include actual code, JSON, or API signatures — not generic label-in-box arrangements.

## Style Presets at a Glance

| Preset | roughness | fontFamily | fillStyle | Best For |
|--------|-----------|------------|-----------|----------|
| sketch-note | 1 | Virgil | hachure | Blog posts, brainstorming |
| technical | 0 | Cascadia | solid | Architecture, system design |
| minimalist | 0 | Helvetica | solid | Corporate, professional |
| playful | 1 | Comic Shanns | zigzag | Educational, casual |
| editorial | 0 | Helvetica | solid | Reports, stakeholders |
| dark-mode | 0 | Cascadia | solid | Developer blogs |

## Color Recipes

| Recipe | Palette |
|--------|---------|
| Architecture | Blue (frontend) + Purple (backend) + Cyan (data) + Orange (async) |
| Flowchart | Green (start) + Blue (process) + Orange (decision) + Red (end) |
| Mind Map | Purple (hub) + Blue/Green/Orange/Cyan (branches) |
| Dark Theme | Gray shapes + bright accents on #1e1e2e background |

All colors use the Open Colors palette: shade 8 for strokes, shade 2 for fills.

## Research

The `research/` directory contains:

- **design-research.md** — 923 lines of findings from 5 parallel research agents, covering the complete Open Colors palette (130 hex codes, 13 families), 13 diagram type patterns, 6 visual style categories, typography system, coleam00 design philosophy, and 40+ sources.
- **evolution-log.md** — the full story of how v1 (272 lines, mechanics only) became v2 (442 lines, mechanics + design intelligence), with metrics and design principles that emerged.
- **v1-original-skill.md** — the original skill preserved for comparison.

## How This Was Built

1. **5 parallel research agents** scanned MCP tools, web resources, community skills, JSON schemas, and Mermaid conversion boundaries.
2. **923 lines of findings** were synthesized into a research reference.
3. **7 upgrades** were distilled from the research and applied to the skill file.
4. **3 skill variants** were created for different AI tools (Claude Code, OpenCode, Universal).
5. **This README** was written by an AI agent. The architecture diagram was drawn by one too.

## Contributing

Found a better color recipe? A diagram template that works well? A quality check we missed?

Open an issue or PR. The research file (`research/design-research.md`) is the source of truth for design decisions — reference it when proposing changes.

## License

MIT
