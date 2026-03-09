# Excalidraw Skill (Universal)

> v2 — Works with any AI coding assistant. Combine the design intelligence sections below
> with whatever tool interface your agent supports (MCP, REST API, or direct file editing).

## Core Design Intelligence

This section applies regardless of which tool interface you use.

### Style Presets (Choose ONE before drawing)

| Preset | roughness | fontFamily | strokeWidth | fillStyle | Best For |
|--------|-----------|------------|-------------|-----------|----------|
| **sketch-note** | 1 | 1 (Virgil) | 2 | hachure | Blog posts, visual notes |
| **technical** | 0 | 3 (Cascadia) | 2 | solid | Architecture docs, system design |
| **minimalist** | 0 | 2 (Helvetica) | 1 | solid | Corporate decks, reports |
| **playful** | 1 | 8 (Comic Shanns) | 2 | zigzag | Educational, casual |
| **editorial** | 0 | 2 (Helvetica) | 1 | solid | Stakeholder reports |
| **dark-mode** | 0 | 3 (Cascadia) | 2 | solid | Developer blogs |

### Color Recipes

| Recipe | Stroke → Fill pairs |
|--------|-------------------|
| **Architecture** | Frontend: #1971c2→#a5d8ff, Backend: #9c36b5→#eebefa, Data: #0c8599→#99e9f2, Async: #e8590c→#ffd8a8 |
| **Flowchart** | Start: #2f9e44→#b2f2bb, Process: #1971c2→#a5d8ff, Decision: #e8590c→#ffd8a8, End: #e03131→#ffc9c9 |
| **Mind Map** | Hub: #9c36b5→#eebefa, Branch1: #1971c2→#a5d8ff, Branch2: #2f9e44→#b2f2bb, Branch3: #e8590c→#ffd8a8 |
| **Grayscale+Accent** | Shapes: #1e1e1e→#ffffff, Accent: #1971c2→#a5d8ff, Secondary: #868e96→#e9ecef |
| **Before/After** | Before: #e03131→#ffc9c9, After: #2f9e44→#b2f2bb, Neutral: #868e96→#e9ecef |
| **Dark Theme** | Shapes: #868e96→#343a40, Accent1: #4dabf7→#1971c2, Accent2: #69db7c→#2f9e44, Text: #f8f9fa |

**Rule:** Max 3-4 fill colors per diagram. Shade 8 stroke + shade 2 fill.

### Quality Checklist (8 checks)

1. **Text truncation** — Width = `max(160, labelTextLength * 9)`. Height: 60 (1 line), 80 (2 lines), 100 (3 lines).
2. **Overlap** — No shapes sharing space. Zones contain children with 50px padding.
3. **Arrow crossing** — Use waypoints to route around obstacles. Never accept crossing arrows.
4. **Arrow-text overlap** — Keep arrow labels short (1-2 words). Reposition if overlapping.
5. **Spacing** — 40px minimum between shapes. 60px vertical between tiers.
6. **Readability** — Font >= 16px body, >= 20px titles.
7. **Isomorphism** — Remove all text: does visual structure alone communicate the concept?
8. **Education** — Does viewer learn something concrete? Include evidence (code, JSON), not just labels.

### Diagram Templates (Pre-Calculated Grids)

#### Architecture (4 tiers)
```
Zone:   x=0, y=0,   w=800, h=700,  fill=#f8f9fa, opacity=30
Tier 1: y=30   — Client/UI         (2-3 boxes, 200px apart)
Tier 2: y=170  — Gateway/API       (1-2 boxes centered)
Tier 3: y=310  — Services          (3-5 boxes, 180px apart)
Tier 4: y=460  — Data stores       (2-3 boxes, 200px apart)
Side:   x=850  — Observability     (offset 50px right)
```

#### Flowchart (Top-Down)
```
Start:     x=300, y=30   — ellipse  120x60, green
Step:      x=280, y=140  — rect     160x70, blue
Decision:  x=290, y=260  — diamond  120x120, orange
Step N:    y += 150 per step
End:       last y + 150  — ellipse, red
```

#### Mind Map (Radial)
```
Hub:       x=350, y=300  — 280x140 (hero)
Branches:  corners at x=0/700, y=50/520 — 180x80 each
Sub-nodes: 200px outward from branches
```

#### Timeline (Horizontal)
```
Line:   x=50, y=250, length=900
Dots:   y=250, 150px apart — 16x16 ellipses
Labels: alternate y=180 (above) and y=290 (below)
```

#### Comparison (Side-by-Side)
```
Left:  x=0,   w=380 — "Before" zone
Right: x=420, w=380 — "After" zone
Rows:  y=60, 200, 340 — matching elements
```

### Visual Pattern Library

| Pattern | When to Use |
|---------|-------------|
| Fan-Out | One-to-many (radial arrows from hub) |
| Convergence | Many-to-one (funnel to single point) |
| Tree | Hierarchies (trunk + branches) |
| Cycle | Feedback loops (arrows returning to start) |
| Assembly Line | Transformations (Before → Process → After) |
| Side-by-Side | Comparisons (parallel structures) |
| Timeline | Sequential events (line + dots + labels) |

### Advanced Techniques

**Fill styles:** solid, hachure, cross-hatch, zigzag, dots, dashed
**Rounded corners:** `"roundness": {"type": 3}` — recommended for most styles
**Zone opacity:** 30-35 (not 100) — groups without dominating
**Complex shapes:** Database = ellipse+rect+ellipse (grouped). Cloud = 3-4 overlapping ellipses.
**Container discipline:** Default to free-floating text. <30% of text in containers.
**Opacity tricks:** Zones 30-35, "many" effect via offset copies, secondary elements 50-70.

### Drawing Order

1. Background zones (large rectangles, light fill, low opacity)
2. Primary shapes (services, entities, steps — with labels)
3. Arrows (bind to shape IDs for auto-routing)
4. Annotations (standalone text for titles, notes)
5. Screenshot → Quality Checklist → Fix → Repeat

### Max Node Counts

| Type | Max | If larger |
|------|-----|-----------|
| Architecture | 6-15 | Split into sub-diagrams |
| Flowchart | 10-25 | Break into phases |
| Mind map | 5-12 per level | Sub-branches |

## Tool Interface: REST API

If your agent can run shell commands, use the REST API. See `skills/opencode/SKILL.md` for the full REST API reference.

## Tool Interface: MCP

If your agent supports MCP (Model Context Protocol), use MCP tools. See `skills/claude-code/SKILL.md` for the full MCP reference.

## Tool Interface: Direct File Editing

If your agent can only write files (no shell, no MCP), create `.excalidraw` JSON files directly:

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "ai-agent",
  "elements": [
    {
      "id": "svc-a",
      "type": "rectangle",
      "x": 0, "y": 0, "width": 160, "height": 60,
      "strokeColor": "#1971c2",
      "backgroundColor": "#a5d8ff",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "roughness": 0,
      "roundness": {"type": 3},
      "text": "Service A"
    }
  ],
  "appState": {"viewBackgroundColor": "#ffffff"}
}
```

Open the `.excalidraw` file in Excalidraw (app or Obsidian plugin) to view.
