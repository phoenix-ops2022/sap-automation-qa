# /diagram — Technical Diagram Generator (draw.io)

Generate state-of-the-art, crisp technical diagrams saved as `.drawio` files.
Run this command with a description of the diagram you need.

Usage examples:
- `/diagram AWS microservices architecture with API gateway, Lambda, RDS, and S3`
- `/diagram SAP HA cluster failover sequence`
- `/diagram Kubernetes pod network topology`
- `/diagram CI/CD pipeline from commit to production`

---

## Your Task

The user has asked for a diagram. Read `$ARGUMENTS` to understand what to create.

Follow ALL steps below precisely.

---

## Step 1 — Classify the Diagram

Identify which type best fits the request:

| Type | Use When |
|------|----------|
| **Architecture** | Cloud, system, network, microservices, infrastructure |
| **Sequence** | Time-ordered interactions between actors/services |
| **Flowchart** | Decision trees, process flows, algorithms |
| **ER / Data Model** | Tables, schemas, entities and relationships |
| **C4 Context** | High-level system context, containers, components |
| **Mind Map** | Concept exploration, feature breakdown |
| **Network** | Physical/logical network topology |

---

## Step 2 — Choose the Right Shapes

### Architecture / Cloud shapes
- **Service/Microservice** — rounded rectangle, fillColor=#dae8fc, strokeColor=#6c8ebf
- **Database / Storage** — cylinder: `shape=mxgraph.flowchart.database`, fillColor=#d5e8d4, strokeColor=#82b366
- **Queue / Messaging** — `shape=mxgraph.flowchart.queue`, fillColor=#fff2cc, strokeColor=#d6b656
- **External System** — rectangle with dashed border: `dashed=1`, fillColor=#ffe6cc, strokeColor=#d79b00
- **User / Actor** — `shape=mxgraph.basic.person2`, fillColor=#e1d5e7, strokeColor=#9673a6
- **Cloud boundary** — ellipse, `shape=cloud`, fillColor=#f5f5f5, strokeColor=#666666, opacity=30
- **Cluster/Group boundary** — swimlane or dashed rectangle
- **Load Balancer** — `shape=mxgraph.cisco.routers.router`, fillColor=#f5f5f5
- **API Gateway** — `shape=mxgraph.cisco.routers.firewall`
- **Function/Lambda** — `shape=mxgraph.flowchart.manual_operation`, fillColor=#e1d5e7

### Sequence diagram shapes
- **Lifeline** — vertical lines (edges) with dashed style
- **Actor box** — rectangle at top of lifeline
- **Activation box** — thin tall rectangle on lifeline
- **Message arrow** — edge with label, `edgeStyle=orthogonalEdgeStyle`
- **Return arrow** — dashed edge

### Flowchart shapes
- **Process** — rectangle, rounded=1
- **Decision** — rhombus: `shape=rhombus`
- **Start/End** — ellipse (terminal): `ellipse;whiteSpace=wrap`
- **I/O** — parallelogram: `shape=mxgraph.flowchart.start_2`
- **Subprocess** — rectangle with double vertical bars on sides

### ER / Data Model shapes
- **Table** — swimlane with rows as child cells
- **PK field** — bold label prefix with 🔑 or `[PK]`
- **FK field** — italic label
- **Relationship line** — edge with ERone/ERmany start/end markers: `startArrow=ERzeroToOne;endArrow=ERmanyToOne`

---

## Step 3 — Color Palette (use consistently)

```
Primary Blue    #1e3a5f  (dark headers, title text)
Service Blue    #dae8fc  fill  /  #6c8ebf  stroke   → microservices, APIs
Data Green      #d5e8d4  fill  /  #82b366  stroke   → databases, storage
Warning Amber   #fff2cc  fill  /  #d6b656  stroke   → queues, async
External Orange #ffe6cc  fill  /  #d79b00  stroke   → 3rd-party, external
Client Purple   #e1d5e7  fill  /  #9673a6  stroke   → users, clients, UI
Critical Red    #f8cecc  fill  /  #b85450  stroke   → errors, alerts, critical
Neutral Gray    #f5f5f5  fill  /  #666666  stroke   → groups, boundaries
Dark Gray       #333333  (default label text)
White           #ffffff  (connector labels background)
```

---

## Step 4 — Typography & Style Rules

- **fontFamily**: `Helvetica` (draw.io default — don't override unless asked)
- **fontSize**: 14 for node labels, 12 for sub-labels, 11 for edge labels, 18+ for diagram title
- **fontStyle**: 1 = Bold, 2 = Italic, 4 = Underline; combine: 3 = Bold+Italic
- **fontColor**: #333333 on light fills; #ffffff on dark fills (#1e3a5f)
- **html=1** on all cells so labels support `<b>`, `<br>`, `<font>` tags
- **whiteSpace=wrap** on all vertex cells
- **rounded=1** on service/process boxes (4px corner radius feel)
- **shadow=1** on the mxGraphModel for subtle depth
- **grid=1, gridSize=10** — always align to 10px grid
- **Edges**: `edgeStyle=orthogonalEdgeStyle;rounded=1;exitX` for clean right-angle routing
- Edge label background: `labelBackgroundColor=#ffffff;labelBorderColor=none`
- Arrow: `endArrow=block;endFill=1` for directed, `endArrow=none` for bidirectional

---

## Step 5 — Layout Rules

- **Minimum node size**: 120×60 for services; 140×80 for databases
- **Spacing between nodes**: ≥40px horizontal, ≥60px vertical
- **Group/swimlane padding**: 30px inside all edges
- **Page size**: Use A4 landscape (1654×1169) for architecture; auto-size for sequences
- **Flow direction**: Left-to-right for pipelines; Top-to-bottom for hierarchies
- **Number of nodes per row**: max 4–5 before wrapping to next tier
- **Title**: Place a text cell at top-center, fontSize=20, fontStyle=1, fontColor=#1e3a5f
- **Legend**: If using multiple colors, add a small legend box bottom-left

---

## Step 6 — Generate the draw.io XML

Build complete, valid `mxfile` XML. Template to expand:

```xml
<mxfile host="app.diagrams.net" modified="TIMESTAMP" agent="Claude" version="24.0.0" type="device">
  <diagram id="UNIQUE_ID" name="DIAGRAM_NAME">
    <mxGraphModel dx="1422" dy="762" grid="1" gridSize="10" guides="1" tooltips="1"
                  connect="1" arrows="1" fold="1" page="1" pageScale="1"
                  pageWidth="1654" pageHeight="1169" math="0" shadow="1">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />

        <!-- TITLE -->
        <mxCell id="title" value="YOUR DIAGRAM TITLE" style="text;html=1;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;whiteSpace=wrap;rounded=0;fontSize=20;fontStyle=1;fontColor=#1e3a5f;" vertex="1" parent="1">
          <mxGeometry x="327" y="20" width="1000" height="40" as="geometry" />
        </mxCell>

        <!-- ADD ALL YOUR NODES AND EDGES HERE -->

      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

### Cell ID rules
- Use descriptive IDs: `svc-api`, `db-postgres`, `queue-events`, `edge-api-to-db`
- Never reuse an ID; start non-root cells at id="2" upward

### Vertex cell template
```xml
<mxCell id="ID" value="LABEL" style="STYLE" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="W" height="H" as="geometry" />
</mxCell>
```

### Edge cell template
```xml
<mxCell id="ID" value="LABEL" style="edgeStyle=orthogonalEdgeStyle;rounded=1;html=1;exitX=1;exitY=0.5;exitDx=0;exitDy=0;entryX=0;entryY=0.5;entryDx=0;entryDy=0;labelBackgroundColor=#ffffff;fontSize=11;" edge="1" source="SOURCE_ID" target="TARGET_ID" parent="1">
  <mxGeometry relative="1" as="geometry" />
</mxCell>
```

### Swimlane / Group template
```xml
<mxCell id="grp-aws" value="AWS Cloud" style="swimlane;startSize=30;fillColor=#f5f5f5;strokeColor=#666666;fontColor=#333333;fontStyle=1;fontSize=14;rounded=1;arcSize=3;" vertex="1" parent="1">
  <mxGeometry x="80" y="100" width="700" height="400" as="geometry" />
</mxCell>
<!-- Children use parent="grp-aws" and relative coordinates -->
```

---

## Step 7 — Compute Layout Before Writing

Before writing XML, mentally sketch the layout:
1. List all nodes and assign (x,y) coordinates
2. Group related nodes inside swimlanes
3. Ensure no overlapping cells
4. Route edges to avoid crossing node boundaries
5. Verify every `source` and `target` edge attribute points to a real cell ID

---

## Step 8 — Save the File

Determine output filename:
- Slugify the diagram topic: `aws-microservices-architecture.drawio`
- Save to `docs/diagrams/` if that directory exists, otherwise project root
- Create the directory if needed

Use the Write tool to save the file with the complete XML.

---

## Step 9 — Report to User

After saving, tell the user:
1. The file path saved
2. A brief description of what's in the diagram (layers, key components)
3. How to open it: **"Open with draw.io desktop app, VS Code Draw.io extension, or drag into app.diagrams.net"**
4. Any design decisions made (color choices, layout direction, groupings)

---

## Quality Checklist (verify before finishing)

- [ ] All cell IDs are unique and descriptive
- [ ] Every edge `source` and `target` references an existing vertex ID
- [ ] Colors follow the palette defined above
- [ ] Labels are concise (≤3 words preferred, use `<br>` for multi-line)
- [ ] No nodes overlap
- [ ] Grid-aligned coordinates (multiples of 10)
- [ ] File is valid XML (balanced tags, escaped special chars `&amp;` `&lt;` `&gt;`)
- [ ] Title cell present
- [ ] File saved with `.drawio` extension
