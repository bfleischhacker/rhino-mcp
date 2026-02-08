# Rhino 8 MCP Server — Implementation Plan

## Context

Existing Rhino MCP servers (rhinomcp, rhinoMcpServer, etc.) have a fundamental limitation: without visual feedback, Claude can't understand the current state of a 3D scene. But screenshots are expensive (tokens + latency). We're building a **visual-awareness-first MCP server** that uses a **tiered context system** — cheap structured text by default, with screenshots available on-demand — plus **operation history tracking** so Claude understands not just *what exists* but *what was done*.

**Primary domain: Jewelry design.** Rhino is the industry-standard tool for jewelry CAD. Jewelry has specific needs — sub-millimeter precision, domain vocabulary (prongs, bezels, pavé, shanks), material-aware weight estimation, and printability analysis for lost-wax casting. The tiered context system and tools are designed with jewelry workflows first, while remaining general enough for other Rhino use cases.

**Prior art we're building on:**
- [jingcheng-chen/rhinomcp](https://github.com/jingcheng-chen/rhinomcp) — Two-component architecture (MCP server + Rhino plugin over TCP sockets)
- [ahujasid/blender-mcp](https://github.com/ahujasid/blender-mcp) — Proven Blender equivalent with similar architecture
- MCP Python SDK (`mcp` package with FastMCP)

**MCP servers for other CAD tools** (same architectural pattern):
- [Fusion 360 MCP](https://github.com/Joe-Spencer/fusion-mcp-server)
- [Revit MCP](https://github.com/revit-mcp/revit-mcp)
- [FreeCAD MCP](https://github.com/neka-nat/freecad-mcp)

**Research backing our design decisions:**
- **Construction history is the best LLM-friendly CAD representation.** Papers like DeepCAD (ICCV 2021), CAD-GPT (arXiv 2412.19663), and Text2CAD (NeurIPS 2024 Spotlight) all represent CAD models as ordered operation sequences (sketch → extrude → fillet). This is far more token-efficient than coordinate dumps and captures design *intent*. Our operation history tracking directly implements this insight.
- **LLMs excel at generating executable CAD code.** Text-to-CadQuery (arXiv 2505.06507), CAD-Coder (arXiv 2505.19713), and Zoo.dev's KCL language all show LLMs are best at creating geometry through code generation, not coordinate specification. Our `run_python_script` tool leverages this.
- **Visual feedback should be selective, not constant.** CADFusion (arXiv 2501.19054) uses visual rendering as an intermittent feedback signal, not continuous input. Aligns with our tiered approach where screenshots are on-demand.
- **Solver-aided languages** (AIDL, arXiv 2502.09819) offload spatial reasoning to constraint solvers. Future direction: we could add a tool that sets up geometric constraints rather than explicit coordinates.

## Architecture

```
Claude Code <--stdio/MCP--> MCP Server (Python) <--TCP/JSON--> Rhino Bridge (Python script inside Rhino 8)
```

Two components:
1. **MCP Server** — Python package, runs as a standalone process, communicates with Claude Code via stdio
2. **Rhino Bridge** — Python script that runs inside Rhino 8's CPython 3.9 environment, starts a TCP server on `localhost:1999`

### Why Python for the Rhino Bridge (not C#)
- No compilation needed (no Visual Studio dependency)
- Rhino 8 has CPython 3.9 built in with full RhinoCommon access via PythonNet
- Users can read, modify, and debug it directly
- Loaded via `RunPythonScript` command — no plugin installation

### Communication Protocol
- TCP socket with **length-prefixed JSON framing** (4-byte big-endian length header + UTF-8 JSON payload)
- Improvement over existing projects that use fragile "read until valid JSON" approaches
- Critical for reliability with large payloads (base64 images)

---

## Tiered Context System (Core Differentiator)

Instead of always sending expensive screenshots, context is served in tiers:

### Tier 1: Structured Scene Tree (always cheap, ~200-500 tokens)
```json
{
  "document": {"name": "engagement_ring.3dm", "units": "Millimeters"},
  "total_objects": 34,
  "type_summary": {"Surface": 12, "Brep": 8, "SubD": 3, "Curve": 11},
  "layers": [
    {"name": "Shank", "objects": 4, "visible": true},
    {"name": "Head", "objects": 6, "visible": true},
    {"name": "Prongs", "objects": 6, "visible": true},
    {"name": "Stones", "objects": 7, "visible": true},
    {"name": "Construction", "objects": 11, "visible": false}
  ],
  "selection": [{"id": "guid", "name": "Center_Stone", "type": "Brep"}],
  "bounding_box": {"min": [-9.5,-9.5,-1.2], "max": [9.5,9.5,7.8]},
  "materials": {
    "applied": ["14K Yellow Gold", "Diamond (round brilliant)"],
    "metal_volume_cm3": 2.34,
    "estimated_weight_g": 30.6
  }
}
```

The scene tree recognizes common jewelry layer conventions (`Shank`, `Head`, `Prongs`, `Stones`, `Gallery`, `Construction`) and uses them to improve spatial descriptions. Coordinates use **millimeter precision** (2-3 decimal places) since jewelry features are sub-mm scale.

### Tier 2: Semantic Spatial Description (~100-300 tokens)
Auto-generated natural language describing spatial relationships, using **jewelry-specific vocabulary** when objects are at jewelry scale (bounding box < ~50mm):
```
Solitaire ring, ~18.5mm inner diameter (approx. US size 8.5).
Shank: comfort-fit band, 2.1mm wide, 1.8mm thick at base.
Head: 6-prong basket setting, 7.2mm across, sits 5.4mm above finger line.
Center stone: round brilliant placeholder, 6.5mm girdle diameter.
Gallery: open cathedral style, 3.2mm clearance below stone.
Currently selected: Center_Stone (Brep on "Stones" layer).
```

**Jewelry vocabulary the description generator understands:**
- **Ring anatomy**: shank, head/crown, gallery, shoulders, bridge, split shank
- **Setting types**: prong (4/6/8), bezel, channel, pavé, flush/gypsy, tension, halo
- **Stone anatomy**: table, crown, pavilion, girdle, culet; cut shapes (round brilliant, princess, emerald, marquise, pear, oval, cushion, asscher)
- **Spatial relationships**: "stone sits X mm above finger line," "prongs contact stone at girdle," "pavé stones follow shank curve," "gallery clearance is X mm"

For non-jewelry-scale models, falls back to generic spatial descriptions (bounding boxes, clusters, containment relationships).

### Tier 3: Operation History (~50-200 tokens per entry)
```
Recent operations (last 5):
1. Created torus (ID=18.5mm, profile=2.1mm) → "Shank" on layer "Shank"
2. Created 6-prong basket via script → "Prong_1" through "Prong_6" on layer "Prongs"
3. Boolean difference: cut 6 cylindrical seats (Ø1.3mm) into "Head" for pavé stones
4. Applied mirror across XZ plane to "Left_Shoulder" → "Right_Shoulder"
5. Flowed "Filigree_Pattern" along "Shank" surface
```
Tracked by hooking into Rhino's command history and document events. The history recognizes common jewelry operations (boolean for stone seats, array along curve for pavé, mirror for symmetry) and describes them in domain terms.

### Tier 4: SVG Wireframe (medium cost, text-based visual)
Use Rhino's viewport to generate a simplified wireframe, exported as SVG.
Claude reads the SVG as text — cheaper than rasterized images while still "visual."

### Tier 5: Screenshot (expensive, on-demand only)
JPEG viewport capture at 800x600, quality 70. Only used when Claude explicitly needs to verify visual appearance, materials, or complex spatial judgments. Saved to temp file as fallback for Claude Code's Read tool.

---

## MCP Tools

### Scene Understanding Tools

| Tool | Tier | Purpose |
|------|------|---------|
| `get_scene_state` | 1+2+3 | **Primary tool.** Returns structured tree + spatial description + recent history. Cheap, use frequently. |
| `capture_viewport` | 5 | Screenshot of a viewport. Parameters: `viewport` (perspective/top/front/right/active), `width`, `height`, `jpeg_quality`. Returns image + temp file path. |
| `get_objects` | 1 | Query objects with filters: `layer`, `type`, `name_pattern`, `selected_only`. Returns metadata list. |
| `get_layers` | 1 | Layer hierarchy with visibility, lock state, object counts. |
| `get_object_info` | 1 | Detailed info on a specific object by ID: geometry type, control points, surface degree, etc. |
| `get_history` | 3 | Get the last N operations performed in Rhino. |

### Action Tools

| Tool | Tier | Purpose |
|------|------|---------|
| `run_python_script` | — | Execute Python code inside Rhino. Params: `code`, `capture_after` (bool, default false). Returns stdout + optional screenshot. |
| `run_command` | — | Execute a Rhino command string (e.g., `_Box 0,0,0 10,10,10`). Params: `command`, `capture_after`. |
| `select_objects` | 1 | Select objects by `ids`, `layer`, `type`, `name_pattern`. Returns count + updated scene state. |
| `import_file` | — | Import a file. Params: `file_path`. |
| `export_file` | — | Export scene/selection. Params: `file_path`, `selected_only`, `format`. |
| `modify_object` | — | Change object properties: `name`, `layer`, `color`, `visible`. |
| `delete_objects` | — | Delete objects by ID list. |

### Jewelry & Analysis Tools

| Tool | Tier | Purpose |
|------|------|---------|
| `estimate_weight` | 1 | Calculate metal weight from volume + alloy density. Params: `object_ids` (optional, defaults to all metal objects), `metal` (enum: `14k_yellow`, `14k_white`, `14k_rose`, `18k_yellow`, `18k_white`, `platinum_950`, `sterling_silver`, `palladium`). Returns volume (cm³), weight (g), and troy oz. |
| `check_printability` | 1 | Analyze model for 3D print / lost-wax casting issues. Checks: minimum wall thickness (default 0.5mm), unsupported overhangs, minimum feature size, open surfaces, non-manifold edges. Params: `min_wall_mm` (default 0.5), `min_feature_mm` (default 0.3). Returns list of issues with locations. |
| `ring_size_reference` | — | Convert between ring size systems. Params: `size` (number), `system` (enum: `US`, `EU`, `UK`, `JP`), `to_system` (optional). Returns inner diameter (mm), inner circumference (mm), and equivalent sizes in all systems. |
| `measure_clearance` | 1 | Minimum distance between two objects or object groups. Params: `object_ids_a`, `object_ids_b`. Returns minimum distance (mm) and the closest point pair. Useful for checking stone-to-metal contact, prong gaps, pavé spacing. |
| `symmetry_check` | 1 | Detect and report symmetry planes in selected objects. Returns detected symmetry axes, deviation from perfect symmetry (mm), and asymmetric features. |

### Key design decisions for tools:
- `capture_after` defaults to **false** (not true) — screenshots are opt-in, not automatic
- `get_scene_state` is the "go-to" tool — returns rich text context cheaply
- Operation history is maintained by the Rhino Bridge and included in `get_scene_state`
- Jewelry tools (`estimate_weight`, `check_printability`, etc.) are cheap metadata operations — they analyze existing geometry, not render it
- `estimate_weight` uses standard alloy densities: 14k yellow = 13.07 g/cm³, 18k yellow = 15.58, platinum 950 = 20.10, sterling = 10.36

---

## Operation History Tracking

The Rhino Bridge maintains a rolling log of operations:

```python
class OperationLog:
    def __init__(self, max_entries=50):
        self.entries = []  # List of {timestamp, type, description, details}

    def record(self, op_type, description, details=None):
        self.entries.append({
            "timestamp": datetime.now().isoformat(),
            "type": op_type,  # "command", "script", "import", "export", "select", "modify", "delete"
            "description": description,
            "details": details
        })
```

Sources of history:
- Every MCP tool call is logged automatically
- Rhino command events via `RhinoApp.CommandEnded` event handler
- Document change events via `RhinoDoc.AddRhinoObject`, `RhinoDoc.DeleteRhinoObject`

This gives Claude context like "6 prong seats were just boolean-cut into the Head" without needing a screenshot.

---

## Project Location

`/home/bfly2/workspace/rhino-mcp/`

## File Structure

```
rhino-mcp/
├── pyproject.toml              # Package config (installable via pip/uv)
├── README.md
├── src/
│   └── rhino_mcp/
│       ├── __init__.py
│       ├── __main__.py         # Entry point: python -m rhino_mcp
│       ├── server.py           # FastMCP server setup, tool registration
│       ├── connection.py       # TCP connection to Rhino Bridge (length-prefixed JSON)
│       └── tools/
│           ├── __init__.py
│           ├── scene.py        # get_scene_state, get_objects, get_layers, get_object_info
│           ├── viewport.py     # capture_viewport
│           ├── execute.py      # run_python_script, run_command
│           ├── selection.py    # select_objects
│           ├── file_io.py      # import_file, export_file
│           ├── modify.py       # modify_object, delete_objects
│           ├── history.py      # get_history
│           ├── measurement.py  # estimate_weight, measure_clearance, ring_size_reference
│           └── analysis.py     # check_printability, symmetry_check
│
├── rhino_bridge/
│   └── rhino_bridge.py         # Single script that runs inside Rhino 8
│
└── tests/
    └── ...
```

### Key Files

- **`src/rhino_mcp/server.py`** — MCP server entry point. Uses FastMCP, manages RhinoConnection singleton, registers all tools.
- **`src/rhino_mcp/connection.py`** — TCP socket client with length-prefixed framing. Handles connect/reconnect, send/receive, timeout.
- **`rhino_bridge/rhino_bridge.py`** — The single most critical file. Runs inside Rhino 8. Contains: TCP server, command handlers, viewport capture via `ViewCapture.CaptureToBitmap()`, scene metadata collection, operation history tracking, jewelry-aware spatial analyzer, volume/weight calculations, printability checks, UI thread marshaling via `RhinoApp.InvokeOnUiThread()`.
- **`src/rhino_mcp/tools/scene.py`** — The `get_scene_state` tool that combines Tier 1-3 context. Formats metadata + spatial description + history into a compact text response. Uses jewelry vocabulary when objects are at jewelry scale.
- **`src/rhino_mcp/tools/measurement.py`** — Weight estimation (volume × alloy density), clearance measurement between objects, ring size conversion tables.
- **`src/rhino_mcp/tools/analysis.py`** — Printability analysis (wall thickness, feature size, manifold checks), symmetry detection.

---

## Installation & Setup

### 1. Install MCP Server
```bash
pip install rhino-mcp   # or: uv pip install rhino-mcp
```

### 2. Configure Claude Code
Add to Claude Code MCP settings:
```json
{
  "mcpServers": {
    "rhino": {
      "command": "python",
      "args": ["-m", "rhino_mcp"],
      "env": {
        "RHINO_HOST": "127.0.0.1",
        "RHINO_PORT": "1999"
      }
    }
  }
}
```

### 3. Load Bridge in Rhino
In Rhino 8 command line: `RunPythonScript` → select `rhino_bridge.py`
Output: `MCP Bridge listening on 127.0.0.1:1999`

Optional: Add to Rhino startup commands for auto-start.

---

## Implementation Phases

### Build approach: Minimal prototype first, then iterate

We build the core loop first (connect → understand scene → execute code → verify state), then validate with challenging test cases before adding more tools.

### Phase 1: Foundation
- Python package structure with `pyproject.toml`
- `connection.py` — TCP client with length-prefixed framing
- `rhino_bridge.py` — TCP server skeleton with `ping` handler, UI thread marshaling, `# async:true` header
- `server.py` — FastMCP setup with stdio transport
- Verify: MCP server connects to Rhino Bridge, ping/pong works

### Phase 2: Scene Context (Tier 1-3)
- `get_scene_state` handler in Bridge — collect document info, object metadata, layer tree, bounding boxes, material summary
- `get_objects`, `get_layers`, `get_object_info` handlers
- Operation history tracking (`OperationLog` class, command event hooks)
- Jewelry-aware spatial description generator:
  - Detect jewelry-scale models (bounding box < ~50mm) and switch to jewelry vocabulary
  - Recognize standard jewelry layer names (`Shank`, `Head`, `Prongs`, `Stones`, `Gallery`, `Construction`)
  - Describe ring anatomy, setting types, stone properties in domain terms
  - For non-jewelry models, fall back to generic spatial descriptions
- `get_scene_state` MCP tool — format and return structured text
- Verify: Claude can call `get_scene_state` and understand a ring design from text alone

### Phase 3: Script Execution & Commands
- `run_python_script` handler — execute code with stdout/stderr capture
- `run_command` handler — `RhinoApp.RunScript()` with command logging
- `capture_after` option for optional viewport screenshot
- Operation log recording for both
- Verify: Claude can create geometry via scripts and understand results from history + metadata

### Phase 4: Viewport Capture (Tier 5)
- `capture_viewport` handler — `ViewCapture.CaptureToBitmap()`, JPEG encoding, base64
- Dual-path return: inline MCP Image + saved temp file path
- Resolution/quality parameters
- Verify: Claude can request and see a screenshot when needed

### Phase 5: Validation with Jewelry Test Cases (before building more tools)
Run these scenarios to validate the context system is rich enough for fine-grained jewelry work:

**Test 1: Parametric ring creation** — "Create a solitaire engagement ring, US size 7, with a 6-prong setting for a 6.5mm round brilliant"
- Validates: Claude can plan multi-step parametric creation at mm precision (shank from ring size → head/basket → 6 prongs → stone placeholder), use `run_python_script` iteratively, track progress via operation history, use `get_scene_state` to understand the ring structure

**Test 2: Spatial identification at jewelry scale** — "The left prong on the north side is too thick — slim it down to 0.8mm"
- Validates: Claude can identify individual prongs by spatial position from scene state alone (no screenshot), understand sub-mm dimensions, apply targeted modifications

**Test 3: Pattern operation** — "Add a pavé halo of 1.2mm stones around the center stone"
- Validates: Claude can create array/pattern operations, understand "halo" as a jewelry concept, check clearance between stones, track the operation in history

**Test 4: Material & manufacturing check** — "What's the estimated weight in 14k yellow gold? Is it printable?"
- Validates: `estimate_weight` calculates volume → weight correctly, `check_printability` identifies issues (thin walls, unsupported prong tips, etc.)

**Test 5: Visual verification** — "Show me how it looks now"
- Validates: Screenshot capture works, Claude can see and describe the jewelry piece

Based on test results, iterate on the context system (e.g., improve jewelry vocabulary coverage, add more spatial relationship info for settings, refine printability thresholds) before proceeding.

### Phase 6: Jewelry & Analysis Tools
- `estimate_weight` handler — compute mesh/brep volume, multiply by alloy density lookup table
- `check_printability` handler — wall thickness analysis via ray casting or mesh inspection, manifold checks, minimum feature detection
- `ring_size_reference` handler — lookup table for US/EU/UK/JP sizes ↔ inner diameter/circumference
- `measure_clearance` handler — minimum distance between object pairs via `Rhino.Geometry.Brep.ClosestPoint` or mesh distance
- `symmetry_check` handler — detect mirror planes by comparing geometry across candidate planes
- MCP tool registration for all five
- Verify: Claude can estimate ring weight, identify printability issues, convert ring sizes

### Phase 7: Object Manipulation & File I/O
- `select_objects`, `modify_object`, `delete_objects` handlers
- `import_file`, `export_file` handlers
- All operations logged to history
- Verify: Full workflow — import jewelry model, query state, check weight, modify objects, verify printability, export for printing

### Phase 8: Grasshopper Integration (Future)
- `set_grasshopper_sliders` — set named slider values in a running Grasshopper definition
- `bake_grasshopper` — bake Grasshopper preview geometry into Rhino document
- `get_grasshopper_params` — list all input parameters (sliders, toggles, panels) with names, types, and current values/ranges
- This is critical for parametric jewelry — changing center stone size should ripple through prong positions, head size, gallery height
- Deferred to a future phase because it requires Grasshopper scripting API access and is not needed for the core workflow

### Phase 9: Polish
- Error handling, reconnection logic, graceful shutdown
- Logging on both sides
- README with installation instructions and jewelry workflow examples
- Example Claude Code configuration

---

## Verification Plan

1. **Unit test**: TCP framing (send/receive with length prefix)
2. **Integration test**: Start Rhino Bridge in Rhino 8, connect MCP server, run `ping`
3. **End-to-end jewelry workflow** (the critical test):
   - Create a complete solitaire ring from scratch using only `run_python_script` + `get_scene_state`
   - Identify and modify individual prongs by spatial reference ("slim the north-left prong")
   - Verify Claude can track ring construction through operation history without constant screenshots
   - Estimate weight in 14k gold, check printability for wax casting
4. **Full jewelry pipeline test**:
   - Import a jewelry model → query state → check weight → modify settings → verify printability → export STL for printing
   - Screenshot capture when explicitly requested for visual verification
5. **Token efficiency test**: Compare context tokens between tiered approach vs always-screenshot approach
6. **Domain vocabulary test**: Verify Tier 2 descriptions correctly use jewelry terms (not generic CAD terms) for jewelry-scale models
