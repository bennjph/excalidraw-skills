# Excalidraw Skill — v1 (Original)

> Preserved for comparison. This was the starting point before the deep research upgrade.
> 272 lines. Strong on mechanics (MCP/REST, quality gate, arrow routing), but no design intelligence.

---

## What v1 had:
- Dual-mode support (MCP + REST API)
- Quality gate with 6 checks (text truncation, overlap, arrow crossing, spacing, readability)
- Arrow binding and routing (curved + elbowed)
- Iterative refinement workflow with screenshot verification
- File I/O, snapshots, duplication, viewport control
- REST API gotchas (label format, arrow binding format, fontFamily type)

## What v1 lacked:
- No style presets (agents had to guess roughness, fontFamily, fillStyle)
- No color recipes (agents picked random colors)
- No diagram type templates (agents had to calculate coordinates from scratch)
- No Mermaid-first workflow (agents didn't know which types convert natively)
- No Isomorphism or Education quality tests (diagrams displayed but didn't argue)
- No fill style options (only solid fills used)
- No dark mode setup guide
- No complex shape recipes (database cylinders, clouds)
- No visual pattern library (fan-out, convergence, timeline patterns)
- No container discipline rules
- No opacity tricks

## Metrics:
- v1: 272 lines, 6 quality checks, 0 style presets, 0 diagram templates
- v2: 442 lines, 8 quality checks, 6 style presets, 6 diagram templates, 6 color recipes
