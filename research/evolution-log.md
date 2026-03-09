# Excalidraw Skill Evolution Log

How v1 became v2, and why each upgrade matters.

## Starting Point: v1 (272 lines)

The original skill focused exclusively on **mechanics** — how to connect to the canvas server, create elements, bind arrows, and validate output. It solved the "how do I draw?" problem but ignored the "how do I draw *well*?" problem.

v1 was reliable. Agents could create diagrams that were technically correct: no overlapping elements, no truncated text, proper arrow routing. But the diagrams were *boring*. Every architecture diagram looked the same — uniform blue rectangles in a grid, connected by straight arrows. No visual variety, no design intelligence, no ability to match the diagram style to its audience.

## Research Phase

We ran 5 parallel research agents, each covering a non-overlapping aspect:

| Agent | Focus | Key Findings |
|-------|-------|-------------|
| 1 — MCP Tools | Full API surface | 22 tools documented, built-in design guide extracted |
| 2 — Visual Styles | Design patterns | Open Colors palette (130 hex codes), 6 visual styles, 13 diagram types |
| 3 — Codebase Audit | Existing skills | Found 2 complementary systems (canvas-level + HTML-based) |
| 4 — Advanced Techniques | Beyond basics | Fill styles, dark mode, streaming order, complex shapes |
| 5 — JSON Format | Element schema | 12 element types, Mermaid conversion boundaries, label property |

Total research output: 923 lines of documented findings with 40+ sources.

### Key Insight: coleam00 Design Philosophy

The most impactful discovery came from analyzing the coleam00 Excalidraw diagram skill. It introduced two tests that fundamentally changed how we evaluate diagram quality:

**The Isomorphism Test:** If you removed all text, would the visual structure alone communicate the concept? Fan-outs should look like fan-outs. Timelines should look linear. The shape mirrors the behavior.

**The Education Test:** Does the viewer learn something concrete, or just see labels arranged in boxes? Technical diagrams must include evidence — actual code, JSON, API signatures — not generic placeholders.

Most AI-generated diagrams fail both tests. They produce uniform grids of same-sized rectangles regardless of the relationship being modeled. The research pointed directly at the fix: style presets, diagram templates, and visual pattern libraries.

## Upgrades Applied (v1 → v2)

### Upgrade 1: Style Presets (+6 named styles)
**Problem:** Agents defaulted to roughness=1, fontFamily=1, creating inconsistent hand-drawn diagrams even for formal architecture docs.
**Fix:** 6 named presets (sketch-note, technical, minimalist, playful, editorial, dark-mode) with pre-set roughness, fontFamily, strokeWidth, and fillStyle. Agents pick one preset before drawing.

### Upgrade 2: Color Recipes (+6 palettes)
**Problem:** Agents picked random colors from the 130-color Open Colors palette, creating visually noisy diagrams.
**Fix:** 6 purpose-specific recipes (Architecture, Flowchart, Mind Map, Grayscale+Accent, Before/After, Dark Theme) with pre-paired stroke→fill combinations. Each recipe enforces the shade-8-stroke + shade-2-fill pairing rule.

### Upgrade 3: Diagram Type Templates (+6 coordinate grids)
**Problem:** Agents spent tokens calculating x/y coordinates from scratch, often miscalculating and producing overlapping layouts.
**Fix:** Pre-calculated coordinate grids for the 6 most common diagram types (Architecture, Flowchart, Mind Map, Sequence, Timeline, Comparison). Agents copy the grid and fill in their content.

### Upgrade 4: Mermaid-First Workflow
**Problem:** Agents didn't know which Mermaid diagram types convert to editable elements vs. embedded SVG.
**Fix:** Clear documentation of the conversion boundary: flowcharts (graph TD/LR), sequenceDiagram, and classDiagram convert natively. Everything else produces non-editable SVG. Added a Mermaid-first workflow path for the fastest diagram creation.

### Upgrade 5: Isomorphism + Education Tests (+2 quality gate items)
**Problem:** Diagrams passed all 6 mechanical checks (no overlap, no truncation) but still looked like generic label-in-box arrangements.
**Fix:** Added items 7 (Isomorphism) and 8 (Education) to the quality checklist. Forces agents to verify that visual structure encodes meaning and that viewers learn something concrete.

### Upgrade 6: Advanced Techniques
**Problem:** Agents only used solid fills, rectangular shapes, and full-opacity elements.
**Fix:** Added fill styles (7 options from solid to dots), rounded corners, zone opacity rules (30-35 not 100), complex shape recipes (database cylinder, cloud, stick figure), visual pattern library (7 patterns), container discipline, and opacity tricks.

## Result: v2 (442 lines)

| Metric | v1 | v2 | Delta |
|--------|----|----|-------|
| Lines | 272 | 442 | +170 |
| Quality checks | 6 | 8 | +2 (Isomorphism, Education) |
| Style presets | 0 | 6 | +6 |
| Color recipes | 0 | 6 | +6 |
| Diagram templates | 0 | 6 | +6 |
| Fill styles documented | 1 | 7 | +6 |
| Visual patterns | 0 | 7 | +7 |
| Workflow paths | 2 (MCP, REST) | 3 (+Mermaid) | +1 |

## Design Principles That Emerged

1. **Operations manual, not encyclopedia.** The skill file stays compact (442 lines) while the research reference holds the detail (923 lines). Agents read the skill at task start — every line costs tokens.

2. **Tables over prose.** Style presets, color recipes, and diagram templates all use table format. Agents parse tables faster and more accurately than paragraphs.

3. **Defaults over options.** Each preset defines *all* properties. Agents don't choose roughness AND fontFamily AND strokeWidth separately — they pick one preset that sets everything.

4. **Recipes over palettes.** The full Open Colors palette has 130 hex codes. Agents don't need 130 choices — they need 6 curated recipes with 3-4 pre-paired colors each.

5. **Coordinate grids over layout algorithms.** Pre-calculated x/y positions eliminate the most common source of agent error: spatial math. Copy the grid, fill in labels.

## What's Next

Potential v3 upgrades (not yet implemented):
- **Diagram-as-prompt**: natural language → diagram type detection → auto-select template + preset
- **Multi-zoom architecture**: automated Level 1/2/3 views for complex systems
- **Library integration**: auto-import community icon libraries for cloud architecture diagrams
- **Animation/streaming order**: progressive reveal for presentations
- **Responsive export**: auto-resize for different target formats (blog, slide, documentation)
