# Excalidraw Skill (OpenCode / Codex / Universal)

> v2 — REST API focused. Works with any AI coding assistant that can execute shell commands.
> For Claude Code with MCP support, use the `claude-code/SKILL.md` variant instead.

## Setup

The Excalidraw canvas server provides a REST API that any AI agent can use via `curl`.

### Install and Start
```bash
git clone https://github.com/yctimlin/mcp_excalidraw && cd mcp_excalidraw
npm ci && npm run build
HOST=0.0.0.0 PORT=3000 npm run canvas
```
Open `http://localhost:3000` in a browser. The canvas syncs in real-time.

### Verify Connection
```bash
curl -s http://localhost:3000/health
# → {"status":"ok"}
```

## API Quick Reference

| Operation | Endpoint | Method |
|-----------|----------|--------|
| Create elements | `/api/elements/batch` | POST `{"elements": [...]}` |
| Get all elements | `/api/elements` | GET |
| Get one element | `/api/elements/:id` | GET |
| Update element | `/api/elements/:id` | PUT |
| Delete element | `/api/elements/:id` | DELETE |
| Clear canvas | `/api/elements/clear` | DELETE |
| Sync (replace all) | `/api/elements/sync` | POST `{"elements": [...]}` |
| Take screenshot | `/api/export/image` | POST (returns base64 PNG) |
| Set viewport | `/api/viewport` | POST `{"scrollToContent": true}` |
| Save snapshot | `/api/snapshots` | POST `{"name": "..."}` |
| Restore snapshot | `/api/snapshots/:name` | GET, then POST to `/api/elements/sync` |

### Critical API Rules

1. **Labels**: Use `"label": {"text": "My Label"}` — NOT `"text": "My Label"`.
2. **Arrow binding**: Use `"start": {"id": "svc-a"}, "end": {"id": "svc-b"}` — NOT `"startElementId"`.
3. **fontFamily**: Must be a string (`"1"`) or omit it. Never pass a number.
4. **Screenshots**: `POST /api/export/image` returns `{"data": "<base64>"}`. Save to file for review.

## Quality Gate (MANDATORY)

After EVERY batch of elements, run a quality check. NEVER say "looks great" unless ALL pass.

### Checklist:
1. **Text truncation** — All text visible? Width = `max(160, labelTextLength * 9)`.
2. **Overlap** — No shapes sharing space? Zones must contain children with 50px padding.
3. **Arrow crossing** — Arrows don't cross unrelated elements? Use waypoints to route around.
4. **Spacing** — At least 40px gap between elements?
5. **Readability** — Font size >= 16 body, >= 20 titles?
6. **Isomorphism** — Remove all text: does the visual structure alone communicate the concept?
7. **Education** — Does the viewer learn something concrete? Include evidence (code, JSON), not just labels.

### Fix before proceeding:
```bash
# Update an element
curl -X PUT http://localhost:3000/api/elements/my-element-id \
  -H "Content-Type: application/json" \
  -d '{"width": 200, "height": 80}'

# Delete and recreate if needed
curl -X DELETE http://localhost:3000/api/elements/my-element-id
```

## Style Presets (Choose ONE before drawing)

| Preset | roughness | fontFamily | strokeWidth | fillStyle | Best For |
|--------|-----------|------------|-------------|-----------|----------|
| **sketch-note** | 1 | "1" (Virgil) | 2 | hachure | Blog posts, visual notes |
| **technical** | 0 | "3" (Cascadia) | 2 | solid | Architecture, system design |
| **minimalist** | 0 | "2" (Helvetica) | 1 | solid | Corporate decks, reports |
| **playful** | 1 | "8" (Comic Shanns) | 2 | zigzag | Educational, casual |
| **editorial** | 0 | "2" (Helvetica) | 1 | solid | Stakeholder reports |
| **dark-mode** | 0 | "3" (Cascadia) | 2 | solid | Developer blogs |

### Dark Mode Setup
First element must be a massive background:
```json
{"type": "rectangle", "x": -4000, "y": -3000, "width": 10000, "height": 7500,
 "backgroundColor": "#1e1e2e", "fillStyle": "solid", "strokeWidth": 0, "opacity": 100}
```

### Color Recipes

| Recipe | Stroke → Fill pairs |
|--------|-------------------|
| **Architecture** | Frontend: #1971c2→#a5d8ff, Backend: #9c36b5→#eebefa, Data: #0c8599→#99e9f2, Async: #e8590c→#ffd8a8 |
| **Flowchart** | Start: #2f9e44→#b2f2bb, Process: #1971c2→#a5d8ff, Decision: #e8590c→#ffd8a8, End: #e03131→#ffc9c9 |
| **Mind Map** | Hub: #9c36b5→#eebefa, Branch1: #1971c2→#a5d8ff, Branch2: #2f9e44→#b2f2bb, Branch3: #e8590c→#ffd8a8 |
| **Grayscale+Accent** | Shapes: #1e1e1e→#ffffff, Accent: #1971c2→#a5d8ff, Secondary: #868e96→#e9ecef |

**Rule:** Max 3-4 fill colors per diagram. Shade 8 stroke + shade 2 fill.

## Diagram Type Templates

### Architecture (Layered, 4 tiers)
```
Zone:   x=0, y=0,   w=800, h=700,  fill=#f8f9fa, opacity=30
Tier 1: y=30   — Client/UI         (2-3 boxes, 200px apart)
Tier 2: y=170  — Gateway/API       (1-2 boxes centered)
Tier 3: y=310  — Services          (3-5 boxes, 180px apart)
Tier 4: y=460  — Data stores       (2-3 boxes, 200px apart)
Side:   x=850  — Observability     (offset 50px right of zone)
```

### Flowchart (Top-Down)
```
Start:     x=300, y=30   — ellipse  120x60, green
Step 1:    x=280, y=140  — rect     160x70, blue
Decision:  x=290, y=260  — diamond  120x120, orange
  Yes→:    x=280, y=430  — rect (below)
  No→:     x=500, y=260  — rect (right)
Step N:    y += 150 per step
End:       last y + 150  — ellipse, red
```

### Mind Map (Radial)
```
Hub:       x=350, y=300  — 280x140, hero
Branch 1:  x=0,   y=50   — 180x80 (top-left)
Branch 2:  x=700, y=50   — 180x80 (top-right)
Branch 3:  x=0,   y=520  — 180x80 (bottom-left)
Branch 4:  x=700, y=520  — 180x80 (bottom-right)
```

### Timeline (Horizontal)
```
Line:   x=50, y=250, points=[[0,0],[900,0]]
Dots:   y=250, spaced 150px apart — ellipse 16x16
Labels: alternate above (y=180) and below (y=290)
```

## Workflow: Draw A Diagram

1. **Choose a style preset** from the table above.
2. **Pick a diagram template** or plan your coordinate grid.
3. Clear canvas: `curl -X DELETE http://localhost:3000/api/elements/clear`
4. Create all elements in one batch:
   ```bash
   curl -X POST http://localhost:3000/api/elements/batch \
     -H "Content-Type: application/json" \
     -d '{"elements": [
       {"id": "svc-a", "type": "rectangle", "x": 0, "y": 0, "width": 160, "height": 60,
        "backgroundColor": "#a5d8ff", "strokeColor": "#1971c2", "roughness": 0,
        "fillStyle": "solid", "strokeWidth": 2, "roundness": {"type": 3},
        "label": {"text": "Service A"}},
       {"id": "svc-b", "type": "rectangle", "x": 0, "y": 200, "width": 160, "height": 60,
        "backgroundColor": "#eebefa", "strokeColor": "#9c36b5", "roughness": 0,
        "fillStyle": "solid", "strokeWidth": 2, "roundness": {"type": 3},
        "label": {"text": "Service B"}},
       {"type": "arrow", "x": 0, "y": 0,
        "start": {"id": "svc-a"}, "end": {"id": "svc-b"},
        "strokeColor": "#1971c2", "strokeWidth": 2}
     ]}'
   ```
5. Fit viewport: `curl -X POST http://localhost:3000/api/viewport -H "Content-Type: application/json" -d '{"scrollToContent": true}'`
6. **Screenshot and evaluate**: `curl -X POST http://localhost:3000/api/export/image -o screenshot.json`
7. Run Quality Checklist. Fix issues before adding more elements.
8. Repeat: add next section → screenshot → verify → fix.

## Arrow Routing

Straight arrows cause crossing in complex diagrams. Use waypoints:

**Curved arrow:**
```json
{"type": "arrow", "x": 100, "y": 100,
 "points": [[0, 0], [50, -40], [200, 0]],
 "roundness": {"type": 2}, "strokeColor": "#1971c2"}
```

**Elbowed arrow (L-shaped):**
```json
{"type": "arrow", "x": 100, "y": 100,
 "points": [[0, 0], [0, -50], [200, -50], [200, 0]],
 "roundness": {"type": 2}, "strokeColor": "#1971c2"}
```

## Advanced Techniques

### Fill Styles
| fillStyle | Visual | Best For |
|-----------|--------|----------|
| `solid` | Flat color | Professional |
| `hachure` | Diagonal hatching | Hand-drawn |
| `cross-hatch` | Cross-hatching | Emphasis |
| `zigzag` | Zigzag pattern | Playful |
| `dots` | Dotted pattern | Airy |

### Rounded Corners
Add `"roundness": {"type": 3}` for softer shapes.

### Zones
- Opacity 30-35, fill #f8f9fa, stroke #868e96.
- 50px padding around children.
- Label with standalone text, not inside the zone.

### Complex Shapes from Primitives
| Shape | Recipe |
|-------|--------|
| Database | Ellipse (top) + Rectangle (body) + Ellipse (bottom) |
| Cloud | 3-4 overlapping ellipses |

### Visual Patterns
| Pattern | When to Use |
|---------|-------------|
| Fan-Out | One-to-many relationships |
| Convergence | Many-to-one aggregation |
| Tree | Hierarchies |
| Cycle | Feedback loops |
| Assembly Line | Transformations |
| Timeline | Sequential events |

### Container Discipline
- Default to free-floating text.
- Target <30% of text in containers.
- Typography (fontSize + color) creates hierarchy — not boxes.

### Opacity Tricks
- Zones: opacity 30-35.
- "Many" effect: offset semi-transparent copies.
- Secondary elements: opacity 50-70.
