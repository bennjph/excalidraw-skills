---
type: research
topic: excalidraw-diagram-design
created: 2026-03-09
status: complete
tags: [excalidraw, diagrams, visual-design, design-patterns, color-palettes]
---

# Excalidraw Diagram Design Research

Deep research into best Excalidraw diagram styles, design patterns, and visual techniques for creating stunning, professional, and creative diagrams -- with focus on programmatic creation by AI agents.

---

## 1. COMPLETE OPEN COLORS PALETTE (Excalidraw's Foundation)

Excalidraw uses the Open Colors palette by yeun. 13 color families, 10 shades each (0 = lightest, 9 = darkest). Lightest values work for canvas backgrounds, darkest for strokes, mid-range for fills.

### Gray
| Shade | Hex     | Use |
|-------|---------|-----|
| 0     | #f8f9fa | Canvas bg, zone fills |
| 1     | #f1f3f5 | Light zone bg |
| 2     | #e9ecef | Light fill, secondary bg |
| 3     | #dee2e6 | Border light |
| 4     | #ced4da | Disabled, muted |
| 5     | #adb5bd | Secondary text |
| 6     | #868e96 | Annotations, muted stroke |
| 7     | #495057 | Body text |
| 8     | #343a40 | Dark text |
| 9     | #212529 | Darkest text |

### Red
| Shade | Hex     | Use |
|-------|---------|-----|
| 0     | #fff5f5 | Light alert bg |
| 1     | #ffe3e3 | |
| 2     | #ffc9c9 | Light fill (pairs with #e03131 stroke) |
| 3     | #ffa8a8 | |
| 4     | #ff8787 | |
| 5     | #ff6b6b | |
| 6     | #fa5252 | |
| 7     | #f03e3e | |
| 8     | #e03131 | Stroke: errors, warnings, critical |
| 9     | #c92a2a | Darkest red stroke |

### Pink
| Shade | Hex     |
|-------|---------|
| 0     | #fff0f6 |
| 1     | #ffdeeb |
| 2     | #fcc2d7 |
| 3     | #faa2c1 |
| 4     | #f783ac |
| 5     | #f06595 |
| 6     | #e64980 |
| 7     | #d6336c |
| 8     | #c2255c |
| 9     | #a61e4d |

### Grape (Purple)
| Shade | Hex     | Use |
|-------|---------|-----|
| 0     | #f8f0fc | |
| 1     | #f3d9fa | |
| 2     | #eebefa | Light fill (pairs with #9c36b5 stroke) |
| 3     | #e599f7 | |
| 4     | #da77f2 | |
| 5     | #cc5de8 | |
| 6     | #be4bdb | |
| 7     | #ae3ec9 | |
| 8     | #9c36b5 | Stroke: services, middleware |
| 9     | #862e9c | |

### Violet
| Shade | Hex     |
|-------|---------|
| 0     | #f3f0ff |
| 1     | #e5dbff |
| 2     | #d0bfff |
| 3     | #b197fc |
| 4     | #9775fa |
| 5     | #845ef7 |
| 6     | #7950f2 |
| 7     | #7048e8 |
| 8     | #6741d9 |
| 9     | #5f3dc4 |

### Indigo
| Shade | Hex     |
|-------|---------|
| 0     | #edf2ff |
| 1     | #dbe4ff |
| 2     | #bac8ff |
| 3     | #91a7ff |
| 4     | #748ffc |
| 5     | #5c7cfa |
| 6     | #4c6ef5 |
| 7     | #4263eb |
| 8     | #3b5bdb |
| 9     | #364fc7 |

### Blue
| Shade | Hex     | Use |
|-------|---------|-----|
| 0     | #e7f5ff | Lightest blue bg |
| 1     | #d0ebff | |
| 2     | #a5d8ff | Light fill (pairs with #1971c2 stroke) |
| 3     | #74c0fc | |
| 4     | #4dabf7 | |
| 5     | #339af0 | |
| 6     | #228be6 | |
| 7     | #1c7ed6 | |
| 8     | #1971c2 | Stroke: primary actions, links |
| 9     | #1864ab | |

### Cyan
| Shade | Hex     | Use |
|-------|---------|-----|
| 0     | #e3fafc | |
| 1     | #c5f6fa | |
| 2     | #99e9f2 | Light fill (pairs with #0c8599 stroke) |
| 3     | #66d9e8 | |
| 4     | #3bc9db | |
| 5     | #22b8cf | |
| 6     | #15aabf | |
| 7     | #1098ad | |
| 8     | #0c8599 | Stroke: data stores, databases |
| 9     | #0b7285 | |

### Teal
| Shade | Hex     |
|-------|---------|
| 0     | #e6fcf5 |
| 1     | #c3fae8 |
| 2     | #96f2d7 |
| 3     | #63e6be |
| 4     | #38d9a9 |
| 5     | #20c997 |
| 6     | #12b886 |
| 7     | #0ca678 |
| 8     | #099268 |
| 9     | #087f5b |

### Green
| Shade | Hex     | Use |
|-------|---------|-----|
| 0     | #ebfbee | |
| 1     | #d3f9d8 | |
| 2     | #b2f2bb | Light fill (pairs with #2f9e44 stroke) |
| 3     | #8ce99a | |
| 4     | #69db7c | |
| 5     | #51cf66 | |
| 6     | #40c057 | |
| 7     | #37b24d | |
| 8     | #2f9e44 | Stroke: success, approved, healthy |
| 9     | #2b8a3e | |

### Lime
| Shade | Hex     |
|-------|---------|
| 0     | #f4fce3 |
| 1     | #e9fac8 |
| 2     | #d8f5a2 |
| 3     | #c0eb75 |
| 4     | #a9e34b |
| 5     | #94d82d |
| 6     | #82c91e |
| 7     | #74b816 |
| 8     | #66a80f |
| 9     | #5c940d |

### Yellow
| Shade | Hex     |
|-------|---------|
| 0     | #fff9db |
| 1     | #fff3bf |
| 2     | #ffec99 |
| 3     | #ffe066 |
| 4     | #ffd43b |
| 5     | #fcc419 |
| 6     | #fab005 |
| 7     | #f59f00 |
| 8     | #f08c00 |
| 9     | #e67700 |

### Orange
| Shade | Hex     | Use |
|-------|---------|-----|
| 0     | #fff4e6 | |
| 1     | #ffe8cc | |
| 2     | #ffd8a8 | Light fill (pairs with #e8590c stroke) |
| 3     | #ffc078 | |
| 4     | #ffa94d | |
| 5     | #ff922b | |
| 6     | #fd7e14 | |
| 7     | #f76707 | |
| 8     | #e8590c | Stroke: async, queues, events |
| 9     | #d9480f | |

---

## 2. SEMANTIC COLOR SYSTEM FOR DIAGRAMS

The MCP diagram guide and the coleam00 skill both define color with meaning, not decoration.

### Recommended Stroke + Fill Pairs

| Semantic Role       | Stroke    | Fill      | When to Use |
|---------------------|-----------|-----------|-------------|
| Default / neutral   | #1e1e1e   | #ffffff   | Body text, generic containers |
| Primary / action    | #1971c2   | #a5d8ff   | Primary actions, links, info/input |
| Success / approved  | #2f9e44   | #b2f2bb   | Success states, data, approved |
| Error / critical    | #e03131   | #ffc9c9   | Errors, warnings, critical paths |
| Service / middleware | #9c36b5  | #eebefa   | Services, middleware, processing |
| Async / events      | #e8590c   | #ffd8a8   | Async flows, queues, event-driven |
| Data / storage      | #0c8599   | #99e9f2   | Databases, data stores, caching |
| Annotation / muted  | #868e96   | #e9ecef   | Annotations, secondary info |

### Color Rules for AI Agents
- Limit to 3-4 fill colors per diagram. More creates visual noise.
- Darker strokes always pair with lighter fills (shade 8 stroke + shade 2 fill).
- Colors encode information semantically -- never decoratively.
- Each purpose (start, end, decision, AI, error) gets a designated pair.
- Free-floating text uses color for hierarchy (dark = important, gray = secondary).

---

## 3. TYPOGRAPHY AND FONT SYSTEM

### Available Font Families

| ID | Name         | Style          | Best For |
|----|-------------|----------------|----------|
| 1  | Virgil      | Hand-drawn     | Informal sketches, brainstorming |
| 2  | Helvetica   | Sans-serif     | Professional, corporate diagrams |
| 3  | Cascadia    | Monospace      | Code snippets, technical content |
| 5  | Excalifont  | Rough hand-drawn | Playful, sketch-note style |
| 6  | Nunito      | Rounded sans   | Regular text, friendly |
| 7  | Lilita One  | Bold display   | Headers, titles |
| 8  | Comic Shanns | Comic          | Playful, casual |

### Font Size Guidelines
- Titles/headers: >= 20px (24-28 for hero elements)
- Body text: >= 16px (standard)
- Small labels: >= 14px (minimum readable)
- Evidence artifacts / code: 12-14px in dark containers

### Typography Rules
- Default to fontFamily: 3 (Cascadia/monospace) for technical diagrams
- Use fontFamily: 2 (Helvetica) for professional/corporate style
- Use fontFamily: 1 (Virgil) for informal brainstorming
- textAlign: "center" and verticalAlign: "middle" as defaults
- Free-floating text creates hierarchy without containers
- Target <30% of text elements inside containers

---

## 4. ROUGHNESS AND STROKE STYLE

### Roughness Settings
| Value | Style         | Use Case |
|-------|---------------|----------|
| 0     | Clean, crisp  | Technical, professional, formal |
| 1     | Hand-drawn    | Friendly, approachable, brainstorming |
| 2     | Very rough    | Very sketchy, draft-like |

### Stroke Styles
| Style   | Name        | Use Case |
|---------|-------------|----------|
| solid   | Solid       | Sync calls, direct relationships, primary flows |
| dashed  | Dashed      | Async, optional, event-driven flows |
| dotted  | Dotted      | Weak dependencies, annotations, notes |

### Stroke Width
| Width | Use |
|-------|-----|
| 1     | Thin elegance, annotations |
| 2     | Standard elements |
| 3     | Emphasis (use sparingly) |

### Arrowhead Types
| Type     | Use Case |
|----------|----------|
| arrow    | Directed flow (default) |
| dot      | Data stores, endpoints |
| bar      | Barriers, terminators |
| triangle | Strong directional flow |
| null     | Lines without direction |

---

## 5. ELEMENT SIZING SYSTEM

### Shape Hierarchy (by importance)

| Role      | Width | Height | Isolation (whitespace) |
|-----------|-------|--------|------------------------|
| Hero      | 300   | 150    | 200px+ |
| Primary   | 180   | 90     | 80-120px |
| Secondary | 120   | 60     | 40-80px |
| Small     | 60    | 40     | 20-40px |
| Dot/marker | 10-20 | 10-20 | 10px |

### Standard Element Sizes by Diagram Type

**Architecture Diagrams:**
- Services: 160x80 rectangles
- Small components: 120x60
- Zone backgrounds: large light-gray rectangles

**Flowcharts:**
- Process steps: 140x70 rectangles
- Decisions: 100x100 diamonds
- Start/End: 120x60 ellipses

**ER Diagrams:**
- Entities: 180x40 (wider for attribute lists)
- 80px between entities

**Sequence Diagrams:**
- Actor boxes: 120x40 rectangles
- Activation boxes: thin rectangles on lifelines
- Lifeline spacing: 200px between participants

### Spacing Rules
- Minimum between shapes: 40px
- Standard between shapes: 40-80px
- Between major sections: 80-120px
- Grid snap: align to 20px grid
- Padding inside shapes: at least 20px for text
- Arrow minimum length: 80px between connected shapes

---

## 6. LAYOUT PATTERNS

### Primary Flow Directions

**Left-to-Right (Horizontal):**
Best for: temporal sequences, data pipelines, request-response flows.
Reader follows natural reading direction.

**Top-to-Bottom (Vertical):**
Best for: hierarchies, flowcharts, inheritance, layered architectures.
Gravity implies importance flowing downward.

**Radial / Hub-Spoke:**
Best for: mind maps, concept maps, ecosystem views, partner relationships.
Central node radiates outward to related concepts.

**Grid:**
Best for: comparison matrices, dashboards, feature matrices.
Rows and columns for structured data.

**Freeform:**
Best for: brainstorming, visual notes, creative exploration.
Organic placement with connecting lines.

### Zone / Grouping Technique
Large light-gray background rectangles (#e9ecef fill, #868e96 stroke) define zones:
- Label zones with 20px fontSize text
- Cluster related components inside zones
- Different fill color per layer (frontend=blue, backend=purple, data=cyan)
- Zones create visual hierarchy without rigid structure

### Eye Flow Control
- Hero elements (largest) anchor the viewer's starting point
- Whitespace around hero elements increases their perceived importance
- Arrows guide the eye from one cluster to the next
- Position alone doesn't show relationships -- every connection needs an arrow or line
- Trace the viewer's eye path before creating elements

---

## 7. DIAGRAM TYPE PATTERNS

### 7.1 Architecture Diagrams

**Layered Architecture:**
- Horizontal layers stacked vertically
- Each layer is a zone rectangle with light fill
- Components within each layer as smaller rectangles
- Arrows between layers show dependencies
- Color per layer: frontend (#a5d8ff), API/services (#eebefa), data (#99e9f2)

**Microservices:**
- Independent service boxes with different colors
- Load balancer at top distributing to services
- Message bus / event queue connecting services (dashed arrows)
- Database per service shown below each
- API Gateway as entry point

**Cloud Architecture (AWS/Azure/GCP):**
- Use pre-made icon libraries from libraries.excalidraw.com
- Region boundaries as large zone rectangles
- VPC/subnet nesting with lighter fills for inner zones
- Service icons from community libraries

### 7.2 Flowcharts

**Standard shapes and meanings:**
- Rectangle: process/action/step
- Diamond: decision/condition (Yes/No branches)
- Ellipse: start/end/terminal
- Parallelogram: input/output

**Layout:**
- Top-to-bottom, 60px vertical spacing
- Green start node, red end node, blue process steps
- Decisions branch left (No) and down (Yes) by convention
- Labels on arrows from diamonds ("Yes" / "No")

**Swimlane Flowcharts:**
- Vertical zone columns per actor/team/system
- Horizontal flow crosses lanes
- Lane headers at top

**Decision Trees:**
- Binary branching from diamond nodes
- Each path labeled with condition
- Leaf nodes show outcomes

### 7.3 Mind Maps

**Structure:**
- Central concept as hero node (300x150)
- Primary branches radiating outward
- Sub-branches from primaries
- Use different colors per branch family

**Spider Maps (Radial):**
- Central theme hub
- Equal-weight spokes radiating outward
- Good for organizing single topics with subtopics

**Hierarchy Maps:**
- Top-down tree structure
- Trunk line with branches
- Free-floating labels (no containers on leaf nodes)

### 7.4 Sequence Diagrams

**Structure:**
- Participants as labeled rectangles across the top
- Vertical lifelines descending from each participant
- Horizontal arrows between lifelines = messages
- Activation boxes on lifelines = active processing

**Arrow conventions:**
- Solid arrow with filled head = synchronous call
- Solid arrow with open head = asynchronous call
- Dashed arrow = return message
- U-shaped arrow = self-call

### 7.5 Data Flow Diagrams

**Elements:**
- Circles = processes
- Rectangles = external entities
- Open-ended rectangles = data stores
- Arrows = data flows with labels

**Rules:**
- Every process and data store needs at least one input and one output
- Data flows through processes before entering storage
- Avoid crossing data flows
- Use consistent notation (Yourdon-Coad or Gane-Sarson)

### 7.6 Timelines

**Structure:**
- Central horizontal or vertical line
- Small ellipses (10-20px) as timeline markers/dots
- Events branch off from dots with labels
- Color-code by category or phase

### 7.7 Gantt Charts

**Structure:**
- Y-axis: task names
- X-axis: time periods
- Colored bars for task duration
- Dependencies as arrows between bars
- Color coding: green=complete, gray=pending, red=delayed

### 7.8 Comparison / Side-by-Side Diagrams

**Structure:**
- Two or more columns, parallel layout
- Matching elements at same vertical position
- Shared labels on left, differences highlighted by color
- "Before/After" pattern: left column = before, right = after

### 7.9 Network / Topology Diagrams

**Structure:**
- Use community icon libraries for routers, switches, servers
- Zone rectangles for subnets/VLANs
- Color-coded connections by type
- The hand-drawn aesthetic helps audiences understand they're looking at a sketch that can change

### 7.10 Entity-Relationship Diagrams

**Structure:**
- Entity boxes: 180x40, wider for attribute lists
- Light-blue fill (#a5d8ff) for entities
- No fill for junction tables
- Arrowheads show cardinality (1:1, 1:N, M:N)
- 80px between entities

### 7.11 Wireframes / UI Mockups

**Structure:**
- Use UX/wireframing libraries (buttons, inputs, dropdowns)
- Mobile device frames from community libraries
- Low-fidelity: rough boxes, placeholder text
- The hand-drawn style naturally communicates "this is a draft"
- Excalidraw's wireframe-to-code AI feature can convert to prototypes

---

## 8. VISUAL STYLE CATEGORIES

### 8.1 Minimalist / Clean
- roughness: 0
- fontFamily: 2 (Helvetica)
- strokeWidth: 1
- 2-3 colors maximum
- Generous whitespace
- No fill on most elements, or very light gray only
- Best for: professional documentation, corporate decks

### 8.2 Sketch-Note / Hand-Drawn
- roughness: 1-2
- fontFamily: 1 (Virgil) or 5 (Excalifont)
- strokeWidth: 2
- Mixed colors, playful
- Icons and small illustrations mixed with text
- Best for: brainstorming, blog posts, visual notes

### 8.3 Technical / Formal
- roughness: 0
- fontFamily: 3 (Cascadia/monospace)
- strokeWidth: 2
- Semantic colors (blue=info, green=success, red=error)
- Evidence artifacts (code snippets, JSON)
- Grid-aligned layouts
- Best for: architecture docs, API docs, system design

### 8.4 Playful / Creative
- roughness: 1
- fontFamily: 8 (Comic Shanns) or 5 (Excalifont)
- strokeWidth: 2-3
- Bright, varied colors
- Freeform layout
- Best for: educational content, presentations, kids/casual

### 8.5 Corporate / Editorial
- roughness: 0
- fontFamily: 2 (Helvetica)
- strokeWidth: 1-2
- Limited palette (brand colors + gray)
- Clean zones and alignment
- Best for: reports, stakeholder presentations, docs

### 8.6 Dark Mode / Code-Themed
- Dark background (#1e1e1e or #343a40)
- Light text (#f8f9fa)
- Bright accent colors for fills
- fontFamily: 3 (monospace)
- Best for: developer blogs, code architecture, terminal-style docs

---

## 9. DESIGN PRINCIPLES (from the coleam00 Excalidraw Diagram Skill)

### Core Philosophy: Diagrams Should Argue, Not Display

Two tests for every diagram:

**The Isomorphism Test:** If you removed all text, would the visual structure alone communicate the concept? Fan-outs for one-to-many. Timelines for sequences. Convergence for aggregation. The shape mirrors the behavior.

**The Education Test:** Does the viewer learn a concrete concept, or just read labels arranged in boxes? Technical diagrams must include evidence artifacts -- actual code, JSON, API signatures -- not generic placeholders.

### Visual Pattern Library

| Pattern       | Shape Behavior | When to Use |
|---------------|---------------|-------------|
| Fan-Out       | Radial arrows from central hub | One-to-many relationships |
| Convergence   | Funnel/merge to single point | Many-to-one aggregation |
| Tree          | Trunk lines with branches | Hierarchies, taxonomies |
| Spiral/Cycle  | Arrows returning to start | Feedback loops, iterations |
| Cloud         | Overlapping ellipses | Abstract states, contexts |
| Assembly Line | Before -> Process -> After | Transformations |
| Side-by-Side  | Parallel structures | Comparisons, trade-offs |
| Gap/Break     | Visual whitespace | Phase separation |
| Timeline      | Central line with dots+labels | Sequential events |

### Shape Semantics

| Concept              | Shape                  | Why |
|----------------------|------------------------|-----|
| Labels/descriptions  | Free-floating text     | Typography creates hierarchy |
| Timeline markers     | Small ellipses 10-20px | Visual anchors without containment |
| Start/trigger/input  | Ellipse                | Soft, origin-like |
| Decision/condition   | Diamond                | Classic decision symbol |
| Process/action/step  | Rectangle              | Contained action |
| Abstract state       | Overlapping ellipses   | Fuzzy, cloud-like |

### Multi-Zoom Architecture (for complex diagrams)

Three simultaneous levels:
1. **Level 1 - Summary Flow:** Simplified overview (Input -> Processing -> Output)
2. **Level 2 - Section Boundaries:** Labeled zones grouping by responsibility/phase
3. **Level 3 - Detail Inside Sections:** Evidence artifacts, code, concrete examples

### Container Discipline
- Default to free-floating text; add containers only when shapes carry semantic meaning
- Target <30% of text elements in containers
- Use lines as structural elements for trees/timelines
- Typography alone creates hierarchy

---

## 10. AI AGENT PROGRAMMATIC CREATION GUIDE

### Element Creation via MCP

The Excalidraw MCP server provides tools for programmatic creation:
- `create_element` / `batch_create_elements` for shapes
- Arrow binding via `startElementId` / `endElementId` (auto-routes to edges)
- Custom `id` fields for referencing elements in arrows
- `describe_scene` for reading back what exists
- `get_canvas_screenshot` for visual validation

### Build Strategy for Large Diagrams

1. Build section-by-section, not all at once
2. Namespace element IDs by section (100xxx, 200xxx)
3. Create background zones first (large rectangles with light fill)
4. Add primary shapes with labels
5. Connect with arrows using binding IDs
6. Add annotations as standalone text
7. Align, distribute, verify spacing
8. Screenshot to visually validate

### Render-Validate Loop (Mandatory)

1. Render to screenshot
2. Audit against planned design
3. Check for: text clipping, overlapping, arrow routing, spacing balance
4. Fix identified issues
5. Re-render and review
6. Repeat 2-4 iterations until clean

### Anti-Patterns to Avoid
- Overlapping elements (always leave gaps)
- Cramped spacing (minimum 40px between shapes)
- Tiny fonts (never below 14px)
- Manual arrow coordinates (always use startElementId/endElementId binding)
- Too many colors (max 3-4 fills per diagram)
- Inconsistent sizes (same-role shapes = same dimensions)
- No labels (every shape and meaningful arrow should have text)
- Flat layouts (use zones/groups for visual hierarchy)
- Generating entire large diagram in one pass (section-by-section is mandatory)

### Recommended Drawing Order
1. Background zones (large rectangles, light fill, low opacity)
2. Primary shapes (services, entities, steps -- with text labels)
3. Arrows (connect using binding IDs)
4. Annotations (standalone text for titles, notes)
5. Refinement (align, distribute, adjust, screenshot verify)

---

## 11. AVAILABLE LIBRARIES AND TEMPLATES

### Official Libraries (libraries.excalidraw.com)

**Cloud & Infrastructure:**
- AWS Serverless Icons (Lambda, API Gateway, DynamoDB, etc.)
- AWS Architecture Icons (comprehensive set)
- Google Cloud Platform Icons
- Cloud Design Patterns (Azure architecture patterns)
- DevOps Icons
- Network Topology Icons

**UI/Wireframing:**
- UX/wireframing elements (buttons, inputs, checkboxes, dropdowns)
- Basic HTML input elements
- Mobile device frames

**System Design:**
- Systems Design Components (by Arach Tchoupani) -- most popular
- Excalidraw System Design Library (Gumroad)
- System design templates (github.com/aretecode)

**Other:**
- Wardley Maps components
- Blank PowerPoint templates
- Various domain-specific icon sets

### Template Sources
- Excalidraw Marketplace (marketplace.excalidraw.com)
- DiagrammingAI templates (diagrammingai.com)
- Community GitHub libraries

---

## 12. SPECIFIC COLOR PALETTE RECIPES

### Recipe 1: Technical Architecture (Clean)
- Zone bg: #e9ecef (gray-2)
- Frontend: stroke #1971c2, fill #a5d8ff
- Backend: stroke #9c36b5, fill #eebefa
- Data layer: stroke #0c8599, fill #99e9f2
- Events/async: stroke #e8590c, fill #ffd8a8 (dashed arrows)
- Errors: stroke #e03131, fill #ffc9c9
- Text: #1e1e1e

### Recipe 2: Flowchart (Warm)
- Start: stroke #2f9e44, fill #b2f2bb
- Process: stroke #1971c2, fill #a5d8ff
- Decision: stroke #e8590c, fill #ffd8a8
- End: stroke #e03131, fill #ffc9c9
- Annotations: stroke #868e96, fill #e9ecef

### Recipe 3: Mind Map (Colorful)
- Center hub: stroke #9c36b5, fill #eebefa
- Branch 1: stroke #1971c2, fill #a5d8ff
- Branch 2: stroke #2f9e44, fill #b2f2bb
- Branch 3: stroke #e8590c, fill #ffd8a8
- Branch 4: stroke #0c8599, fill #99e9f2

### Recipe 4: Minimalist (Grayscale + One Accent)
- Shapes: stroke #1e1e1e, fill #ffffff
- Accent: stroke #1971c2, fill #a5d8ff
- Secondary: stroke #868e96, fill #e9ecef
- Text: #1e1e1e, annotations #868e96

### Recipe 5: Dark Theme
- Background: #1e1e1e
- Shapes: stroke #868e96, fill #343a40
- Accent 1: stroke #4dabf7, fill #1971c2
- Accent 2: stroke #69db7c, fill #2f9e44
- Text: #f8f9fa

### Recipe 6: Comparison / Before-After
- "Before" side: stroke #e03131, fill #ffc9c9
- "After" side: stroke #2f9e44, fill #b2f2bb
- Neutral/shared: stroke #868e96, fill #e9ecef
- Arrow between: stroke #1971c2

---

## 13. KEY DESIGN TIPS SUMMARY

1. **Diagrams argue, they don't display.** Every diagram should reveal relationships, causality, and flow that words alone cannot.

2. **Shape mirrors meaning.** Fan-outs for one-to-many. Convergence for aggregation. Timelines for sequences. The visual structure encodes the concept.

3. **Color encodes semantics.** Blue = info. Green = success. Red = error. Orange = async. Cyan = data. Never decorative.

4. **Free-floating text by default.** Only containerize when the box carries semantic meaning. Target <30% of text in containers.

5. **Build in layers.** Zones first, shapes second, arrows third, annotations fourth, refinement fifth.

6. **Consistent sizing within roles.** All service boxes should be the same size. All decision diamonds the same size. Hierarchy comes from role, not random variation.

7. **Whitespace = importance.** More whitespace around an element = more visual weight. Hero elements get 200px+ isolation.

8. **Always bind arrows.** Use startElementId/endElementId, never manual coordinates. Excalidraw auto-routes to edges.

9. **3-4 colors maximum per diagram.** More creates visual noise. Exception: mind maps where each branch family gets its own color.

10. **Validate visually.** Screenshot every diagram. Check for overlaps, clipping, alignment, balance. 2-4 iteration rounds is normal.

---

## Sources

- [Excalidraw Official Use Cases](https://plus.excalidraw.com/use-cases)
- [Software Architecture Diagrams](https://plus.excalidraw.com/use-cases/software-architecture-diagram)
- [Flowchart Guide](https://plus.excalidraw.com/use-cases/flowchart)
- [Data Flow Diagrams](https://plus.excalidraw.com/use-cases/data-flow-diagram)
- [Sequence Diagrams](https://plus.excalidraw.com/use-cases/sequence-diagram)
- [Mind Maps](https://plus.excalidraw.com/use-cases/mind-map)
- [Gantt Charts](https://plus.excalidraw.com/use-cases/gantt-chart)
- [Wireframes](https://plus.excalidraw.com/use-cases/wireframe)
- [Competitor Analysis](https://plus.excalidraw.com/use-cases/competitor-analysis)
- [Presentations](https://plus.excalidraw.com/use-cases/presentations)
- [Visual Brainstorming](https://plus.excalidraw.com/use-cases/visual-brainstorming)
- [Open Colors Blog Post](https://plus.excalidraw.com/blog/open-colors)
- [Open Colors Palette (yeun)](https://yeun.github.io/open-color/)
- [Excalidraw Libraries](https://libraries.excalidraw.com/)
- [coleam00 Excalidraw Diagram Skill](https://github.com/coleam00/excalidraw-diagram-skill)
- [yctimlin MCP Excalidraw](https://github.com/yctimlin/mcp_excalidraw)
- [Official Excalidraw MCP](https://github.com/excalidraw/excalidraw-mcp)
- [Excalidraw Custom Fonts](https://plus.excalidraw.com/excalifont)
- [Network Diagrams with Excalidraw](https://www.codeslikeaduck.com/posts/excalidrawnetworkdiagrams/)
- [Excalidraw for Technical Blog Posts](https://draft.dev/learn/how-to-create-diagrams-for-technical-blog-posts)
- [Dark Mode Diagrams in Astro](https://alexop.dev/posts/excalidraw-dark-mode-astro-diagrams/)
- [Excalidraw Tips and Tricks](https://csswolf.com/awesome-excalidraw-tips-and-tricks/)
- [AI Architecture Review Agents](https://techcommunity.microsoft.com/blog/educatordeveloperblog/stop-drawing-architecture-diagrams-manually-meet-the-open-source-ai-architecture/4496271)
- [AI-Driven Diagram Generation with MCP](https://dev.to/thangchung/ai-driven-software-architecture-diagram-generation-automating-excalidraw-and-drawio-with-mcp-apps-3edc)
- [Excalidraw Obsidian Plugin](https://github.com/zsviczian/obsidian-excalidraw-plugin)
- [Excalidraw Cheat Sheet](https://1337skills.com/cheatsheets/excalidraw/)
- [System Design Templates](https://github.com/aretecode/system-design-templates-excalidraw)

---

## 14. ADVANCED TECHNIQUES (from deep research)

### 14.1 Fill Styles (Beyond Solid)

| Style | Visual Effect | Best For |
|-------|--------------|----------|
| `solid` | Flat color fill | Clean, professional |
| `hachure` | Diagonal hatching lines | Classic hand-drawn sketch |
| `cross-hatch` | Cross-hatching pattern | Dense emphasis |
| `zigzag` | Zigzag pattern fill | Playful, energetic |
| `zigzag-line` | Zigzag line pattern | Variation of zigzag |
| `dots` | Dotted pattern fill | Light, airy |
| `dashed` | Dashed pattern fill | De-emphasized, secondary |

### 14.2 Streaming / Progressive Drawing Order

**Bad** (blank boxes appear first): all shapes -> all labels -> all arrows
**Good** (complete nodes appear sequentially): cameraUpdate -> bg_zone -> shape1+label1 -> arrow1 -> shape2+label2 -> arrow2 -> decorations

### 14.3 Camera Sizes (4:3 Ratio Required)

| Size | Dimensions | Min Font | Use |
|------|-----------|----------|-----|
| S | 400x300 | 14px | Close-up on 2-3 elements |
| M | 600x450 | 14px | Section of diagram |
| L | 800x600 | 16px | Standard full diagram (default) |
| XL | 1200x900 | 18px | Large overview |
| XXL | 1600x1200 | 21px | Panorama |

### 14.4 Simulating Complex Shapes from Primitives

| Shape | Recipe | Group? |
|-------|--------|--------|
| Database cylinder | Ellipse (top) + Rectangle (body) + Ellipse (bottom) | Yes |
| Cloud | 3-4 overlapping ellipses, same fill/stroke | Yes |
| Stick figure | Ellipse 20x20 (head) + Rectangle 22x26 (body) | Yes |
| Sun with rays | Central ellipse + 8 lines radiating outward | Yes |

### 14.5 Dark Mode Implementation

First element = massive background rectangle:
- Position: x=-4000, y=-3000, width=10000, height=7500
- backgroundColor: #1e1e2e, fillStyle: solid, strokeWidth: 0

Dark mode fills: #1e3a5f (blue), #1a4d2e (green), #2d1b69 (purple), #5c3d1a (orange), #5c1a1a (red), #1a4d4d (teal)
Text: primary #e5e5e5, secondary #a0a0a0

### 14.6 Arrow fixedPoint Binding Positions

| Position | fixedPoint |
|----------|-----------|
| Top center | [0.5, 0] |
| Bottom center | [0.5, 1] |
| Left center | [0, 0.5] |
| Right center | [1, 0.5] |

### 14.7 Rounded Corners

Add `"roundness": { "type": 3 }` to shapes for a softer, polished look. Most styles benefit from this.

### 14.8 Zone Opacity

Background zones should use 30-35 opacity, not 100. Creates visual grouping without dominating.

### 14.9 Optimal Node Counts

| Diagram Type | Max Nodes | If Larger |
|-------------|-----------|-----------|
| Architecture | 6-15 | Split into sub-diagrams |
| Detailed flow | 10-25 | Break into phases |
| Mind map | 5-12 | Use sub-branches |

### 14.10 Opacity and Layering Tricks

- Barely visible frames: opacity 30-35 on background rectangles
- Plural forms: slightly offset semi-transparent copies suggest "many"
- Secondary elements: opacity 50-70 for annotations and secondary arrows
- Hex alpha: append 2 hex digits (e.g. #FF000040 = 25% opacity red)

### 14.11 Mermaid Conversion Boundaries

| Mermaid Type | Conversion | Output |
|-------------|------------|--------|
| Flowcharts (graph TD/LR) | Native | Editable elements |
| Sequence diagrams | Native | Editable elements |
| Class diagrams | Native | Editable elements |
| Everything else | Fallback | Embedded SVG (not editable) |

### 14.12 Label Property on Shapes

Use `label: { text: "...", fontSize: 16 }` directly on shapes instead of separate text elements. Text auto-centers, containers auto-resize. Saves tokens and avoids positioning errors.

---

## Additional Sources

- [Excalidraw JSON Schema (Official)](https://docs.excalidraw.com/docs/codebase/json-schema)
- [Creating Elements Programmatically](https://docs.excalidraw.com/docs/@excalidraw/excalidraw/api/excalidraw-element-skeleton)
- [DeepWiki: Scene Serialization](https://deepwiki.com/excalidraw/excalidraw/6.2-json-serialization)
- [DeepWiki: Element Binding and Geometry](https://deepwiki.com/excalidraw/excalidraw/3.1-element-binding-and-geometry)
- [DeepWiki: MCP Element Format](https://deepwiki.com/excalidraw/excalidraw-mcp/7.2-excalidraw-element-format)
- [DeepWiki: Supported Mermaid Types](https://deepwiki.com/excalidraw/mermaid-to-excalidraw/2.2-supported-diagram-types)
- [Mermaid-to-Excalidraw API](https://docs.excalidraw.com/docs/@excalidraw/mermaid-to-excalidraw/api)
- [AI Visual Brain for Coding Agents](https://atalupadhyay.wordpress.com/2026/03/04/how-to-give-your-ai-coding-agent-a-visual-brain-excalidraw-diagram-skill-for-claude-code/)
- [Auto-Generating Architecture Diagrams](https://medium.com/@ooi_yee_fei/custom-claude-code-skill-auto-generating-updating-architecture-diagrams-with-excalidraw-431022f75a13)
- [CC-Excalidraw-Skill (rnjn)](https://github.com/rnjn/cc-excalidraw-skill/blob/main/SKILL.md)
- [Excalidraw Architect MCP (Glama)](https://glama.ai/mcp/servers/BV-Venky/excalidraw-architect-mcp)
- [Roughness Issue #7239](https://github.com/excalidraw/excalidraw/issues/7239)
- [Excalidraw in 2024 (Blog)](https://plus.excalidraw.com/blog/excalidraw-in-2024)
- [How to Create Beautiful Diagrams (Hazeflow)](https://research.hazeflow.xyz/p/excalidraw-how-to-create-beautiful)
