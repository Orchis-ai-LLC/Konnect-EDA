# Konnect — Tool Directory

Canonical reference for every MCP tool exposed by Konnect. Generated from the Rust source (not from hand-maintained prose), so it reflects what the binary actually serves.


## What your AI sees

Your AI sees 23 guided tools in six phases, and each phase lists only its own.
The toolsets further down are the engine behind them. They are not offered to
your AI, and are listed here for reference.

| Tool | What it does | Phases |
| --- | --- | --- |
| `project_state` | Opens a project and says where it stands | all |
| `phase_transition` | Moves to another phase once its checks pass, or starts a draft | all |
| `transaction_rollback` | Restores the project from a checkpoint | all |
| `query_graph` | Answers what is connected to what | all |
| `pcb_shell` | Runs a command when no tool fits (stdio only) | all |
| `catalog_search` | Finds symbols and footprints in the installed libraries | all |
| `datasheet_fetch` | Reads datasheets; downloads only if you allow it | all |
| `design_view` | Shows the AI a picture of the design | all |
| `part_ground` | Records a part's pins and ratings from its datasheet | schematic |
| `part_swap` | Replaces a part | schematic |
| `part_import` | Adds a part's downloaded symbol, footprint and 3D model | schematic |
| `rules_declare` | Records requirements, rails and netclasses | schematic, board, routing |
| `schematic_apply` | Places parts, connects pins, adds and reuses sheets | schematic |
| `schematic_cleanup` | Tidies the drawing | schematic |
| `schematic_verify` | Checks the schematic | verification |
| `erc_waiver_audit` | Reviews ERC findings and their waivers | verification |
| `board_sync_stackup` | Brings the schematic, outline and stackup to the board | board setup |
| `placement_apply` | Places footprints | board setup |
| `placement_verify` | Checks the placement | board setup |
| `routing_analyze` | Measures routes and geometry | board setup, routing |
| `routing_apply` | Tracks, vias, pours, pairs and the autorouter | routing |
| `board_verify` | Refills zones and runs KiCad's DRC | routing |
| `mfg_export_audit` | Re-checks everything, then writes production files | manufacturing |


## Overview

- **22 toolsets** organized into 11 categories
- **240 registered tools** + **7 always-visible meta-tools** = **247 total**
- **Discovery pattern**: the server pre-loads only the **starter kit** (`project`, `config`, `freehand`) so baseline `tools/list` costs ~2K tokens instead of ~23K. The LLM reads `list_toolboxes` → calls `load_toolset(name)` to expose additional tools on demand; `unload_toolset(name)` prunes them. `tools/list_changed` is notified on every mutation. If the LLM calls a tool whose toolset isn't loaded, the error names the owning toolset so recovery is a single `load_toolset` hop. `load_toolset` also accepts an array of names to load several toolsets with a single `tools/list` refresh.
- **Observability**: every `tools/call` is recorded — ring buffer of the last 100 calls + per-tool counters + JSONL at `<konnect dir>/logs/calls.jsonl`. The LLM self-diagnoses via `get_recent_calls` and `server_stats`.

## Meta-tools (always visible)

Seven cross-platform tools, grouped into *discovery/routing*, *observability*,
and *runtime diagnostics*. The standalone Unix executable running exclusively
over stdio also advertises `reload_server`; embedded, HTTP, mixed-transport,
and Windows servers do not.

### Discovery / routing

| Tool | Purpose |
|------|---------|
| `list_toolboxes` | List all 22 toolsets with category, tool count, and whether each is currently loaded. The LLM's starting point. |
| `load_toolset` | Load a toolset by name to expose its tools in `tools/list`. Returns the list of tools added. |
| `unload_toolset` | Unload a toolset to prune its tools from `tools/list`. Use when switching tasks to keep context small. |
| `get_active_toolsets` | Return the currently loaded toolsets and how many tools each provides. |

### Observability

| Tool | Purpose |
|------|---------|
| `get_recent_calls` | Last N tool calls (newest first) — `call_id`, tool, toolset, duration, status (ok/error/not_found), `error_kind`. The LLM's debug log. Default limit 20, max 100. |
| `server_stats` | Uptime, total/error call counts, per-tool totals + errors, and the JSONL log path. |

### Runtime diagnostics

| Tool | Purpose |
|------|---------|
| `get_installation_info` | Report the serving build version and commit, executable path, verified install source, on-disk binary version, KiCad CLI version, redacted IPC endpoint, proven stale-process evidence, platform-specific restart guidance, and whether installed skills, agents, and hooks match this build's bundle. |

### Unix stdio maintenance

| Tool | Purpose |
|------|---------|
| `reload_server` | After explicit confirmation, open and validate the on-disk Konnect binary, preserve the original argv (including `--config`), flush the reply, stop accepting requests, release process bookkeeping, recheck the candidate identity at the final handoff, and replace the current standalone Unix stdio process image. Linux executes the open file directly. Same-version development rebuilds require `allow_same_version=true`; downgrades are refused. |

---

## Project

### `project` · 7 tools
**Purpose:** Create, open, save, rename, snapshot KiCAD projects, and launch the live schematic viewer.

| Tool | Description |
|------|-------------|
| `create_project` | Create a new KiCAD project at the given path. Creates the directory, a blank `.kicad_pro`, empty `.kicad_sch`, and blank `.kicad_pcb`; refuses to replace any existing project file. |
| `open_project` | List PCB documents open in the running KiCad UI and optionally check a specific `.kicad_pro` or `.kicad_pcb` path over IPC; when KiCad does not answer, `ipc_failure` names why. |
| `save_project` | Save the currently open PCB board file via KiCAD IPC. Requires KiCAD to be running with IPC enabled. |
| `get_project_info` | Read project metadata from a `.kicad_pro` file. Returns name, schematic/PCB paths, last-modified time, project-file format version, and the generator versions recorded by the sibling design files. |
| `rename_project` | Rename the `.kicad_pro`/`.kicad_sch`/`.kicad_pcb`/`.kicad_prl`/`.kicad_dru` files *and* the internal references that carry the old name in every sheet in the hierarchy. Renaming the files alone makes KiCad treat the design as unannotated, losing every reference designator, because each symbol instance stores `(project "name")`. A failure undoes the whole rename. Supports `dry_run`. |
| `snapshot_project` | Export the schematic and PCB to PDF as a timestamped snapshot/checkpoint. Useful before major edits. |
| `open_schematic_viewer` | Launch the live schematic viewer (SVG with auto-refresh on file change). Use after placing components so the user can see changes in real time. |

### `editor_navigation` · 5 tools
**Purpose:** Observe and semantically navigate exact KiCad editor, document, sheet, selection, and cross-probe context.

| Tool | Description |
|------|-------------|
| `get_editor_state` | Observe the configured KiCad IPC endpoint's running version, addressable schematic/PCB editors, exact open document identities, capability availability, and explicit active-context limitations. |
| `get_editor_selection` | Read the selection from one exact editor, project, document, and hierarchical sheet instance with stable KIID/UUID identities and document-readback freshness checks. |
| `resolve_navigation_target` | Resolve an exact open project/document/sheet object by stable KIID, or by a human reference only when saved KiCad structure yields one unambiguous candidate. |
| `mutate_editor_selection` | Clear, add to, or remove from one exact editor selection after saved-object validation; report success only when a fresh typed selection readback proves the complete requested set transition. |
| `resolve_cross_probe_target` | Resolve an exact schematic-symbol/PCB-footprint destination in either direction from saved KiCad symbol-path linkage, while proving both explicit live document contexts and performing no activation or selection. |

---

## Schematic

### `sch_components` · 19 tools
**Purpose:** Add, edit, move, rotate, and delete schematic symbols.

| Tool | Description |
|------|-------------|
| `add_schematic_component` | Add a symbol from a KiCAD library to the schematic. Snaps to the 1.27mm grid, copies the library Value and Footprint unless explicitly overridden, preserves every saved hierarchy instance, and reports committed-file readback. Refuses stale instance metadata before writing. |
| `delete_schematic_component` | Remove a component and all of its placed units by reference designator. |
| `edit_schematic_component` | Update shared fields consistently across every placed unit of a component, and move, hide or justify any field's text. |
| `get_schematic_component` | Get shared properties and every placed unit's position for a component. |
| `list_schematic_components` | List all symbol instances with positions, values, footprints, and properties. |
| `move_schematic_component` | Move the lowest-numbered unit to a new position and translate every other unit by the same delta. Does NOT adjust connected wires. Junction dots are re-judged, and a no-connect flag travels with the pin it protects. Refused, writing nothing, when a pin would land on another net. |
| `rotate_schematic_component` | Set the lowest-numbered unit's absolute rotation and rotate every other unit by the same delta. Does NOT adjust connected wires; junction dots are re-judged where the pins turned, and a no-connect flag travels with the pin it protects. |
| `move_connected` | Move a symbol and stretch/shrink connected wire stubs to preserve connections. |
| `move_region` | Move all symbols within a bounding box by a given offset. Wiring between moved parts goes along; connections to parts left behind break and are listed. Refused if the move would join another net. |
| `annotate_schematic` | Number `?` designators the way eeschema's Tools → Annotate does (first free number in the project, ascending X per sheet instance, numbers reserved across every instance in the file, both places written). The units of one multi-unit part share one designator. Separate parts sharing a designator are reported as `unresolved` with a `partial` outcome, or renumbered with `resolve_duplicates`; a shared designator that could be a package is never renumbered. Annotates one project's instance records (`project`, default the schematic's owner). Konnect's own implementation; kicad-cli has no annotate command. |
| `get_schematic_pin_locations` | Get exact (X,Y) coordinates of every pin on every placed unit, accounting for rotation/mirroring, plus each pin's `orientation_degrees` and `length_mm`. Each pin is listed once, tagged with its `unit`; `units` gives each placement's position. |
| `batch_get_schematic_pin_locations` | Get pin locations for multiple components in a single file read, with the same fields as `get_schematic_pin_locations`. |
| `add_component_annotation` | Add or update a custom property across every placed unit of a component. |
| `group_components` | Add or update a group property across every placed unit of multiple components. |
| `replace_component` | Replace every placed unit's `lib_id` while preserving and validating its unit number. Connected pins must stay put and units keep their pins; unconnected pins may move. Value, Description and Datasheet follow the new symbol unless edited. |
| `update_symbols_from_library` | Re-embed placed symbols' definitions from their libraries, like KiCad's "Update Symbols from Library". Refuses a symbol whose pins moved or disappeared (wires attach at pin coordinates) unless `allow_pin_moves` is set. |
| `reset_schematic_field_positions` | Move each symbol's Reference and Value text back to its library anchor, through the symbol's rotation — KiCad's "Reset field text positions". Repairs sheets whose fields sit at a uniform offset. |
| `get_schematic_view` | Render a sheet with kicad-cli and return the path to the SVG it wrote. There is no PNG — KiCad has no schematic rasteriser. The file lands in a temp directory; use `export_schematic_svg` to choose the location. |
| `set_part_selection` | Write a qualified part's manufacturer, MPN and LCSC number into every unit of a placed symbol, and record the dated sourcing evidence in the project's `.konnect/part_evidence.json`. Checks the local JLCPCB catalog, stock, footprint package, a numeric Value and other part-number fields first, writing nothing on any failure. The field write is refused while eeschema has the schematic open; recording evidence alone is not. |

### `sch_wiring` · 20 tools
**Purpose:** Wires, net labels, power symbols, junctions, no-connects, pin-to-pin connections.

| Tool | Description |
|------|-------------|
| `add_wire` | Add a wire segment (H or V) between two points. T-junctions are auto-detected and junction dots inserted. |
| `batch_add_wire` | Add multiple wire segments in a single file read/write cycle. |
| `delete_schematic_wire` | Delete a wire segment by UUID or by matching start/end coordinates, pruning the junction dots it leaves unjustified. |
| `batch_delete_schematic_wire` | Delete multiple wire segments in a single file read/write cycle, pruning the junction dots they leave unjustified. |
| `split_wire_at_point` | Split a wire at a given point, creating two segments and a junction. Joins nothing new: writes no junction where another wire crosses the point, and refuses as `plan_blocked`, naming the wire, where another wire ends there without a junction, and naming the pin where a pin or sheet pin sits there without one. |
| `add_schematic_net_label` | Add a net label (`net_label`, `global_label`, or `hierarchical_label`). Refuses a `shape` other than `input`, `output`, `bidirectional`, `tri_state` or `passive`, and a `rotation` other than 0, 90, 180 or 270. |
| `delete_schematic_net_label` | Delete a net label by net name and position. |
| `rotate_schematic_label` | Rotate a net label to 0, 90, 180 or 270 degrees and update its justify direction. |
| `move_labels_by_offset` | Move all labels matching a net name by a given X/Y offset. Refuses the whole move if any label would leave the wire or pin it is on. |
| `batch_rotate_labels` | Rotate multiple labels by net name in a single file read/write cycle. Refuses the whole batch, writing nothing, if an item lacks `net`, `x`, `y` or `rotation`, names a label that is not there or is already listed, or has a `rotation` other than 0, 90, 180 or 270. |
| `add_power_symbol` | Add a power symbol (VCC, GND, etc.). Snaps to the 1.27mm grid like the other placers and reports the placed coordinates. Auto-numbers the internal `#PWR` reference to the lowest number free on the sheet. Preserves every saved hierarchy instance and reports committed-file readback; refuses stale instance metadata before writing. |
| `add_no_connect` | Add a no-connect flag (X marker) to an unconnected pin endpoint. Refuses a point that is not on a pin, a power symbol's own pin, or a pin that is connected or already flagged. |
| `delete_no_connect` | Remove a no-connect flag at a given position. |
| `batch_delete_no_connect` | Delete multiple no-connect flags in a single file read/write cycle. |
| `batch_add_no_connect` | Add multiple no-connect flags in one write. Marking one MCU's unused pins is routinely 15–20 flags. A position `add_no_connect` would refuse is reported in `errors`; when none can be flagged, the reply is an error and nothing is written. |
| `add_junction` | Add a junction dot at a point where wires cross or T-intersect. |
| `batch_add_junction` | Add multiple junction dots in a single file read/write cycle. Refuses the whole batch if any position lacks a numeric `x` or `y`. |
| `connect_to_net` | Connect a pin to a named net by adding a short wire stub + net label. Name the pin (reference + pin_number) or give its coordinates; a coordinate no pin ends at is refused. The stub direction defaults to `auto`, pointing away from the symbol body. The stub and label join only that pin and the named net: when they would also touch a pin, wire, label, junction or sheet pin on another net, `auto` turns the stub square to the pin, and an explicit `direction`, or no clear way, is refused as `plan_blocked`, writing nothing. `label_type: hierarchical_label` makes the pin part of the sheet's interface; `shape` sets a global or hierarchical label's direction (`input` when omitted) and is refused with a `net_label`. |
| `connect_pins` | Connect two component pins by reference+pin number. Looks up pin coordinates and routes a wire. Refuses as `plan_blocked`, writing nothing, when the wire would also touch a pin, wire, label or junction on another net; use `connect_to_net` for those pins. |
| `add_schematic_connection` | Connect two schematic points directly with a wire (auto H+V routing). Use `connect_pins` if you have references instead of coordinates. A point inside an existing wire joins that wire, with a junction. Refuses as `plan_blocked`, writing nothing, when the wire would also touch a pin, wire, label or junction on another net. |

### `sch_bus` · 4 tools
**Purpose:** Buses, bus entries, and fanning a group of pins out onto a bus.

| Tool | Description |
|---|---|
| `add_bus` | Add a bus segment. Geometrically a wire; KiCad treats it as a bus, carrying the members named by the bus label (`NAME[1..6]` or `{A B C}`). Wires join it only through a bus entry. |
| `batch_add_bus` | Add multiple bus segments in one file read/write cycle. |
| `add_bus_entry` | Add the 45° tick that connects a wire to a bus. Required — a wire and bus that merely touch are *not* connected. `x`/`y` are the wire-side end; `direction` picks which corner the tick runs to (`down_right` default, `down_left`, `up_right`, `up_left`). |
| `connect_pins_to_bus` | Fan a set of pins onto a bus: wire stub + bus entry + member label per pin. Bus membership is by name, so the label is part of the connection, not decoration. |

### `sch_analysis` · 15 tools
**Purpose:** Net connectivity, pin queries, trace paths, overlap/orphan detection.

| Tool | Description |
|------|-------------|
| `list_schematic_wires` | List all wire segments with start/end coordinates and UUIDs. |
| `list_schematic_nets` | List all distinct net names from net labels, global labels, and power symbols. |
| `list_schematic_labels` | List all label instances (net/global/hierarchical) with positions, names, and types. |
| `get_net_connections` | Get every component pin on a net, as a flat list, from KiCad's netlist export of the saved design (kicad-cli). `schematic` may be any sheet of the project; the answer is design-wide, with each pin's `source` and `sheet_instance_path`. `net` is resolved as in `get_net_components`. Label positions: use `get_net_connectivity` or `list_schematic_labels`. |
| `get_net_connectivity` | Build the full connectivity graph for a net using union-find. Returns wires, labels, and T-junction locations. |
| `get_pin_connections` | Get the net a component's pin is on, from KiCad's netlist export of the saved design (kicad-cli). `schematic` may be any sheet; the answer is design-wide, with `net_names` and the part's `source`. A hidden power pin reports the net KiCad joins it to. Positions: `get_schematic_pin_locations`. |
| `get_pin_net_name` | The same reply as `get_pin_connections`: the net a pin is on, from KiCad's netlist export of the saved design (kicad-cli). `schematic` may be any sheet; the answer is design-wide, with `net_names` and the part's `source`. A hidden power pin reports the net KiCad joins it to. Positions: `get_schematic_pin_locations`. |
| `get_component_nets` | Get the net on every pin of a component, from KiCad's netlist export of the saved design (kicad-cli). `schematic` may be any sheet of the project; the answer is design-wide. Each pin is listed once with its `pin_type`, KiCad's net name, and `net_names`. A hidden power pin reports the net KiCad joins it to. Pin positions: use `get_schematic_pin_locations`. |
| `get_net_components` | Get every component with a pin on a net, and those pins, from KiCad's netlist export of the saved design (kicad-cli). `schematic` may be any sheet of the project; the answer is design-wide, with each component's `source` and `sheet_instance_path`. `net` is KiCad's name (`/SDA`) or any name a sheet label or power symbol gives it (`SDA`); a name on no net, or on several, is refused with the candidates. |
| `trace_from_point` | Trace connectivity from any (X,Y) point — returns the wires, labels, component pins and junction dots at that point, and the net it belongs to. Hierarchical sheet pins and no-connect flags are not reported, so an empty pins_here does not prove a wire dangles. |
| `find_orphan_items` | Find dangling wire ends, floating labels, and unconnected pin endpoints. Pins, sheet pins, junctions, and no-connect flags all count as connections. |
| `find_shorted_nets` | Detect accidentally merged nets — distinct net names that KiCad nets together, through a wire path they share or through a name that joins their segments. |
| `find_single_pin_nets` | Find named nets that reach at most one pin design-wide, from KiCad's netlist export of the saved design (kicad-cli). Power symbols and `PWR_FLAG` are not pins. `schematic_scope` `file` (default) lists the nets whose one pin is in this file; `hierarchy` lists them all. Labels that reach no pin: `find_orphan_items`, `run_erc`. A sub-sheet no project owns is read alone, with `connectivity_source: "sheet_scan"` and a warning. |
| `get_connected_items` | Get all wires, labels, and components connected to a given component by tracing each of its pins. |
| `check_schematic_overlaps` | Find collisions using transformed symbol drawings and pins (excluding free text), with a reported origin fallback when geometry is unavailable. |

### `sch_batch` · 12 tools
**Purpose:** Bulk add, edit, delete, and move schematic elements in one call.

| Tool | Description |
|------|-------------|
| `batch_connect_to_net` | Connect many pins to a named net by adding labels at each endpoint, oriented away from the symbol body. `stub_length`, `direction` and `label_type` give `connect_to_net`'s stub and label for every pin in the call; a `pins[]` item's own `stub_length` or `direction` overrides the call's for that pin. `label_type` also takes `hierarchical_label`, and `shape` sets a global or hierarchical label's direction (`input` when omitted). Refuses the whole batch as `plan_blocked`, writing nothing, when any pin's stub or label would also touch a pin, wire, label, junction or sheet pin on another net, and names each such pin. Single read → all edits → single write. |
| `batch_delete` | Delete multiple schematic items (wires, labels, junctions, components) by UUID or reference — single file write. |
| `bulk_move_schematic_components` | Move multiple components by a uniform dx/dy offset in a single atomic write. Wiring between moved parts goes along; connections to parts left behind break and are listed. Refused if the move would join another net. Junction dots are re-judged, and a no-connect flag travels with the pin it protects. |
| `batch_edit_schematic_components` | Update fields on multiple schematic components in one atomic write. Set `create_missing: true` to create missing custom fields on every placed unit; built-in fields remain update-only. Per-field `updated_units` and `created_units` report what happened. Each edit may also move, hide or justify field text through `field_placements` and `unit`, with the rules of `edit_schematic_component`; placed fields are read back from the saved file. |
| `batch_delete_schematic_components` | Delete multiple components by reference designator in a single atomic write. |
| `connect_passthrough` | Add a wire stub and matching net label at a point to route a signal through a region without drawing a full path. Direction defaults to `auto`. |
| `add_schematic_text` | Add a text annotation (non-net label) to the schematic at a given position. Aligns the text against that position with `justify`, per axis and defaulting to `left bottom` as KiCad does; an omitted axis is centred, and `center` centres both. Takes `bold`, `italic`, `thickness` and `color` for the font. |
| `get_schematic_layout` | Return component positions and transformed drawing/pin bounds (excluding free text), reporting unresolved geometry; optionally include wires and labels. |
| `validate_wire_connections` | Check all wire endpoints for floating ends not connected to a pin, label, or another wire. |
| `validate_component_connections` | Check that every connectable pin on this one sheet file has at least one wire or label connected; use `run_erc` for the whole design. Reports unconnected pins. Refuses an unknown reference, and a sheet with unresolved library pin geometry. |
| `batch_place_components` | Place multiple symbols from KiCAD libraries in one write with committed-file readback. Copies each library Value and Footprint unless that entry explicitly overrides it, preserves every saved hierarchy instance, and preflights stale metadata before any placement. Pass explicit references -- there is no auto-numbering; an omitted reference becomes '?' like an eeschema-unannotated symbol, same as `add_schematic_component`. |
| `batch_connect_pins` | Connect multiple component pin pairs by reference and pin number, in a single file read/write cycle. Refuses the whole batch as `plan_blocked`, writing nothing, when any wire would also touch a pin, wire, label or junction on another net, and names each such connection. |

### `sch_export` · 10 tools
**Purpose:** Export schematic to SVG/PDF/PNG/netlist, run ERC, and synchronize a live PCB.

| Tool | Description |
|------|-------------|
| `export_schematic_svg` | Export a schematic sheet to SVG using kicad-cli, with optional monochrome rendering and colour theme. |
| `render_schematic_png` | Render a sheet to PNG: kicad-cli SVG rasterized in-process with deterministic stroke-font rendering. Returns the path and actual pixel dimensions; `inline` adds base64 content so the caller can inspect its own output. |
| `set_visual_baseline` | Capture the current render of a sheet as its visual baseline under the project's `.konnect/baselines/`, recording the source hash and renderer identity. |
| `compare_visual_baseline` | Re-render at the baseline's width and report pixel drift vs a 2% threshold, with the changed region's bounding box; "no baseline stored" is an explicit result, and a stale-renderer baseline is flagged, never silently trusted. |
| `export_schematic_pdf` | Export a schematic to PDF using kicad-cli, optionally monochrome or limited to the root sheet. |
| `generate_netlist` | Generate a KiCAD netlist file from the schematic using kicad-cli. |
| `export_netlist_summary` | Return a human-readable JSON netlist summary (components, nets, pin counts). Nets come from labels and power symbols. Does not require kicad-cli. |
| `run_erc` | Run the Electrical Rules Check via kicad-cli and return violations filtered by severity (`error`, `warning` or `info`; kicad-cli reports only errors and warnings). Runs on the root `run_design_review` uses: a sheet a project owns, or a loose sheet with hierarchical labels, is refused. A report that is not in kicad-cli's ERC shape, or a severity other than error or warning, is `editor_unavailable`, never zero violations. `include_exclusions` also lists the violations the project's ERC exclusions hide and checks each exclusion against the saved files (`accepted`, `missing_reason`, `stale`, `unrecognized`); a hidden violation is `unverified` when the exclusions could not be checked. |
| `fix_connectivity` | Scan for near-miss wire endpoints within `snap_tolerance` of a pin/label and snap them into place. Supports `dry_run`. |
| `update_pcb_from_schematic` | Plan or atomically apply saved schematic hierarchy changes to the live KiCad PCB. Defaults to a non-mutating dry run; apply requires its exact plan revision. Preserves placement, routing, board-only footprints, and footprint artwork. A symbol with no footprint assigned is reported under `unassigned_footprints` and the sync proceeds for every other component. As in KiCad's Update PCB, by default a board footprint whose footprint ID differs from the schematic is kept and listed under `kept_footprints`, grouped; one that also needs other changes is left unchanged there as `footprint_id_held`, unless it is renamed. With `differing_footprints: "replace"` each such footprint is instead rebuilt from the schematic's library footprint in the same commit, keeping its position, rotation, side, lock, identity and fields where they sit, with pads, graphics, models and attributes from the library; a renamed one is still refused, and a replacement that would remove, move or take a copper layer off a pad routed copper ends on is refused as `routed_pad_removed`, `routed_pad_moved` or `routed_pad_layers_lost`, and one whose routed pad KiCad sent without its place or copper as `routed_pad_copper_unknown`. A board footprint whose reference the schematic gives to another identity is kept the same way when no schematic component claims that footprint's identity; when one does, the plan is a `reference_identity_conflict`. To re-link a footprint, use KiCad's Update PCB with Re-link ticked. A library footprint that cannot be placed, or a connected pad its footprint does not have, makes the dry run a conflict whose diagnostics name the footprint and every part that needs it. |

### `sch_hierarchy` · 14 tools
**Purpose:** Sheet files and hierarchical sheets: create a schematic file and set its page size, add/edit/move/delete/duplicate a sheet, hierarchy and page-numbering queries, import/add/edit/delete sheet pins, pin/label sync validation.

| Tool | Description |
|------|-------------|
| `create_schematic` | Create a new blank `.kicad_sch` schematic file, on A4 unless another paper size is given. Use `set_schematic_page` to change it later. |
| `set_schematic_page` | Set the sheet's paper size (A0–A5, A–E, US Letter/Legal/Ledger) and orientation. Returns the size in mm — content outside the frame still exports and still nets up, so a too-small page is a silent defect. |
| `add_hierarchical_sheet` | Insert a hierarchical sheet into a parent schematic, linking it to a child `.kicad_sch` file. Creates the child file if it doesn't exist, or links to an existing one (multi-instance reuse). Patches existing symbols' instance paths if the linked file already has components. |
| `edit_sheet` | Rename, resize, reposition, or repoint (`Sheetfile`) an existing sheet. |
| `move_sheet` | Reposition a sheet on the parent canvas without touching any other field. |
| `delete_sheet` | Remove a sheet reference from the parent schematic. Does not delete the child file. |
| `duplicate_sheet` | Copy an existing sheet and its child file under a new name/file, offset from the source, with an independent internal UUID. |
| `get_sheet_hierarchy` | Recursively walk the sheet tree, returning nested JSON with each sheet's name/file/uuid/position/size/page/pins and its own children. |
| `renumber_sheet_pages` | Walk the whole sheet tree and reassign sequential page numbers in depth-first order, fixing gaps left by delete/duplicate. |
| `import_sheet_pins` | Scan the child sheet's hierarchical_labels and auto-generate matching pins on the parent sheet block, skipping names that already have a pin — the primary way pins get created. Optional `side` (`right`, `left`, `top`, `bottom`, default `right`) picks the edge and sets each pin's rotation, which is what KiCad reads the edge from; a `right`/`left` stack runs down the edge, a `top`/`bottom` one across it. Pins stack after the pin that reaches furthest along that edge, so an existing gap is left alone rather than filled — one pin on the last slot therefore fills the edge, and the refusal says so rather than suggesting a resize. An occupied slot is never written over, including one held by a pin whose rotation names no edge or one the sheet shrank away from. The whole import is planned and validated before anything is written, and refused entire — nothing written — if it would run past a corner, because KiCad clamps such a pin back onto the box. |
| `add_sheet_pin` | Manually add a single pin to an existing sheet block. Optional `side` (`right`, `left`, `top`, `bottom`) selects the edge by writing the rotation KiCad reads it from, and makes the call validate `x`/`y` against that edge on both axes, corners included — an off-edge position is refused rather than written and then relocated by KiCad on load. Omitting `side` keeps the previous behavior: rotation `0` and no position check. `x`, `y`, and `side` in the response are read back off the saved pin. |
| `edit_sheet_pin` | Rename a pin, change its electrical type, reposition it along the sheet border, or move it to another edge with the optional `side` (`right`, `left`, `top`, `bottom`). `side` is judged against the position the pin ends up with, so `side` and `x`+`y` in one call are checked together. `changed_fields` names only what actually differs — restating the side a pin already has is an honest no-op that writes nothing — alongside `requested_fields` and the `pin` read back off the file. |
| `delete_sheet_pin` | Remove a single pin without touching the rest of the sheet. |
| `validate_sheet_pins` | Read-only. Walk the sheet tree and report unmatched hierarchical labels/pins and stored pin positions inconsistent with their rotation-selected edge or its span. Geometry findings identify the pin, stored position, expected edge and recovery action; no pins are repaired. |

---

## PCB

### `pcb_board` · 13 tools
**Purpose:** Board outline, layers, physical stackup, zones, mounting holes, board text, SVG logo import.

| Tool | Description |
|------|-------------|
| `set_board_size` | Replace the board outline with a rectangle of the given dimensions on Edge.Cuts. Refuses, writing nothing, when Edge.Cuts holds anything but lines or its lines draw more than one outline (a cut-out or slot), and refuses a `width` or `height` of zero or less, or one that rounds to 0 at KiCad's 1 nm resolution. Also refuses when a line of the old outline is locked in KiCad or in a locked group (`plan_blocked`, or `unsupported_capability` before KiCad 10.0.7, which does not report a group's lock). |
| `get_board_info` | Return metadata about the PCB: title, revision, company, paper size (with `paper_size_mm` dimensions on a custom User size), `layer_count`, `copper_layer_count`, and `net_count`. Reads the live board where it can (`board_source`) and answers from the saved file only when it can say why (`source_evidence`); the file parse counts from the tree, so KiCad 10 boards report real numbers instead of 0. |
| `get_board_extents` | Return the box enclosing the board's items, footprint text excluded. Reads the live board where it can (`board_source`); a saved-file answer names what it could not measure, and a live answer names each item class KiCad would not list (tables and generators on KiCad 10). |
| `get_layer_list` | Return the board's enabled layers: `name`, `display_name` and a `copper` flag, plus the file-backed `id`, `type` and optional `user_name`. IPC-first, so an unsaved stackup change in a live KiCad is visible; `board_source` (`auto`/`live`/`saved`) selects the board state and `sources` names where each part of the answer came from. |
| `get_board_stackup` | Read the physical stackup of the board KiCad holds open: each layer's type, thickness and material, dielectric εr and loss tangent, the copper finish, impedance control, edge settings, and the board thickness KiCad computes from the stack. `findings` lists unspecified fabrication values and, given `expected`, every value that differs from it. Live only and read-only; changes are made in Board Setup. |
| `add_layer` | Add a new inner copper or technical layer to the board stack. Rejects a non-canonical layer name — KiCad refuses to open a board containing one. Use the canonical name and pass your own label as its user name. KiCad will not open a board with an odd copper count, so inner copper is added as the next contiguous pair (`In1.Cu`+`In2.Cu`, then `In3.Cu`+`In4.Cu`); `added_layers` lists both. With the board open in KiCad it refuses and points to Board Setup → Board Stackup, which also rebuilds the stackup. |
| `set_active_layer` | Return `unsupported_capability` without writing: active layer is editor-session state and the bundled stable KiCad IPC protocol exposes no supported mutation/readback. |
| `add_board_outline` | Add a rectangular Edge.Cuts outline with sharp or circular rounded corners, identically over IPC and file fallback. Appends — clear the old edges with `delete_graphics` first. |
| `delete_graphics` | Delete board graphics (lines, rects, arcs, circles, polys, curves, text, textboxes, dimensions) matching a UUID/layer/type filter; `dry_run` lists them instead. Refuses the whole call, `dry_run` included, when a matched graphic is locked in KiCad or in a locked group (`plan_blocked`, or `unsupported_capability` before KiCad 10.0.7, which does not report a group's lock). |
| `add_mounting_hole` | Add an NPTH mounting hole footprint at the specified position, under the MountingHole library name stock KiCad 10 ships for that drill; a drill with no shipped footprint is refused. |
| `add_board_text` | Add a silkscreen or fabrication text string to the board. Refuses a layer that is not a canonical KiCad name or that the board does not have. |
| `add_zone` | Add a copper fill zone polygon on a specified layer and net, with optional `name`, `priority` and `pad_connection` (`solid`/`thermal`/`none`). Tries KiCad IPC first — a live board gets the zone through the API and a refill, so it appears immediately and is undoable — and falls back to an S-expression file insert only when no live KiCad answers, reporting `source` and a `warning` when it does. Refuses a layer that is not a copper layer the board has, and a net the board does not declare rather than binding copper to net 0, and refuses outright if KiCad answers but rejects the request. |
| `import_svg_logo` | Import an SVG file as filled silkscreen/copper artwork (curves flattened to polygons). The SVG canvas is scaled to `width_mm` with its top-left at (`x`, `y`), transforms applied; fills follow each path's `fill-rule`, so holes stay open. Strokes are not drawn (counted in `strokes_not_drawn`), colour is ignored, and text must be converted to paths. Refuses a layer that is not a canonical KiCad name or that the board does not have, and a `width_mm` of zero or less. |

### `pcb_components` · 20 tools
**Purpose:** Place, refresh, move, rotate, flip, align, duplicate and repair PCB footprints; inspect pads and 3D models; inspect and edit a placed footprint's graphics.

| Tool | Description |
|------|-------------|
| `place_component` | Place a footprint on the PCB at a given position and layer via KiCAD IPC. On a closed board it writes the file, refusing a reference the board already has and a file that changed since it was read; an older library footprint whose reference is `fp_text reference` gets the placed reference there. |
| `move_component` | Move a placed footprint to a new X/Y position, keeping its rotation. Uses KiCAD IPC when KiCad holds the board; otherwise edits the closed board file as KiCad would (pads, texts and the footprint's zones follow), and reports `source` and the position read back from the file. On a board open in KiCad, refuses a footprint whose saved copy has what KiCad's API cannot carry (a component class, groups inside it, or before KiCad 10.0.8 a units block) as `plan_blocked`. Also refuses a footprint locked in KiCad, or in a locked group (`plan_blocked`, or `unsupported_capability` before KiCad 10.0.7, which does not report a group's lock); unlock it or its group in KiCad first. |
| `rotate_component` | Set the absolute rotation angle of a placed footprint, keeping its position. Uses KiCAD IPC when KiCad holds the board; otherwise edits the closed board file as KiCad would, and reports `source` and the placement read back from the file. On a board open in KiCad, refuses a footprint whose saved copy has what KiCad's API cannot carry (a component class, groups inside it, or before KiCad 10.0.8 a units block) as `plan_blocked`. Also refuses a footprint locked in KiCad, or in a locked group (`plan_blocked`, or `unsupported_capability` before KiCad 10.0.7, which does not report a group's lock); unlock it or its group in KiCad first. |
| `flip_component` | Flip a placed footprint to `F.Cu` or `B.Cu`, about its own position. Uses KiCad's native flip in one undo step when KiCad 10.0.6 or newer holds the board, and refuses an older KiCad holding it. Otherwise edits the closed board file as KiCad would: layers swap sides, inner copper moves to the layer facing it in the board's stack, footprint-local y is mirrored, angles and text mirroring follow, 3D models are left alone. Refuses a footprint with inner copper the board does not have, or with `private_layers`. Reports `layer` read back and `changed`. Refuses a footprint locked in KiCad, or in a locked group (`plan_blocked`, or `unsupported_capability` before KiCad 10.0.7, which does not report a group's lock); unlock it or its group in KiCad first. |
| `set_component_placements` | Set X/Y positions and absolute rotations for multiple existing footprints atomically, using one live KiCAD update and one undo step or one revision-aware closed-board write. On a board open in KiCad, refuses a footprint whose saved copy has what KiCad's API cannot carry (a component class, groups inside it, or before KiCad 10.0.8 a units block) as `plan_blocked`. Also refuses the whole batch when any footprint in it is locked in KiCad or in a locked group, naming each one (`plan_blocked`, or `unsupported_capability` before KiCad 10.0.7, which does not report a group's lock). |
| `delete_component` | Remove a footprint from the board via KiCAD IPC. Refuses a footprint locked in KiCad, or in a locked group (`plan_blocked`, or `unsupported_capability` before KiCad 10.0.7, which does not report a group's lock); unlock it or its group in KiCad first. |
| `edit_component` | Update the value or other properties of a placed footprint via KiCAD IPC. Refuses a footprint whose saved copy has what KiCad's API cannot carry (a component class, groups inside it, or before KiCad 10.0.8 a units block) as `plan_blocked`. |
| `repair_corrupted_footprints` | Dry-run and atomically repair the exact legacy corruption from issue #244: anonymous layerless pads that replaced footprint drawing shapes. Restores only the drawing shapes the board lost, as the registered library draws them, and keeps every pad, drawing and text the footprint still has as KiCad holds it; apply requires the dry-run revision and is one KiCAD undo commit. A footprint whose saved copy has what KiCad's API cannot carry (a component class, groups inside it, or before KiCad 10.0.8 a units block) is a `conflict` with `instance_data_not_carried`. |
| `find_component` | Find a footprint by reference designator and return its position. |
| `set_placed_footprint_models` | Inspect, append, replace, or remove one exact indexed 3D-model entry on a placed footprint through live KiCad IPC. Mutations require the latest inspection revision, update the complete parent footprint in one undo step, preserve unrelated entries, and return fresh readback. There is no open-board file fallback. Refuses a footprint whose saved copy has what KiCad's API cannot carry (a component class, groups inside it, or before KiCad 10.0.8 a units block) as `plan_blocked`. |
| `list_board_footprint_graphics` | List the graphic shapes (silkscreen, fabrication, courtyard and similar artwork) inside a placed footprint through live KiCad IPC, with points in footprint-local millimetres as the `.kicad_mod` shows them, optionally on one layer. Reports each shape's UUID, kind, layer, outline and hole counts, and whether it is an editable polygon. No pads, texts, fields, zones or models. |
| `edit_board_footprint_graphic` | Replace the vertices of one polygon inside a placed footprint, by UUID, through live KiCad IPC. Points are footprint-local millimetres; the outline stays closed and every other property is kept. Refuses other shape kinds, several outlines and holes before writing. One undo step, proven by fresh readback; an unconfirmed readback is reported as uncertain. Refuses a footprint whose saved copy has what KiCad's API cannot carry (a component class, groups inside it, or before KiCad 10.0.8 a units block) as `plan_blocked`. |
| `get_component_pads` | Return board-space pad positions, layers, and net assignments. Reads the live board where it can (`board_source`) and answers from the saved file only when it can say why (`source_evidence`). A pad whose saved net node is present but unreadable reports `null` rather than an empty string. |
| `get_pad_position` | Return the board-space position, layers, and net assignment of a specific pad number. Reads the board as `get_component_pads` does and carries its `sources` and `source_evidence`. |
| `get_component_list` | List all footprints on the board with positions, layers, and values. |
| `place_component_array` | Place multiple copies of a footprint in a grid or line array via KiCAD IPC. |
| `align_components` | Align multiple footprints along a common X or Y axis via KiCAD IPC. Refuses a footprint whose saved copy has what KiCad's API cannot carry (a component class, groups inside it, or before KiCad 10.0.8 a units block) as `plan_blocked`. Also refuses the whole call when any footprint is locked in KiCad or in a locked group, naming each one (`plan_blocked`, or `unsupported_capability` before KiCad 10.0.7, which does not report a group's lock). |
| `duplicate_component` | Duplicate an existing footprint at a new position via KiCAD IPC. |
| `update_footprints_from_library` | Refresh placed footprints from their libraries on the board open in KiCad, as KiCad's own Update Footprints from Library does, in one undoable KiCad commit; never edits the board file. Keeps placement, ids, nets, the instance's own texts and fields, board-only/BOM/position/DNP flags and the schematic link; takes pads, drawings, description, mounting style, clearance and mask/paste overrides and 3D models from the library. Dry run by default. To apply the reviewed plan, set `dry_run: false` and pass the dry run's returned `plan_revision` as `expected_plan_revision`. Reports `changed_domains`, `pads_added`, `pads_removed` and `nets_dropped` per footprint. |
| `get_board_2d_view` | Render the board with kicad-cli and return a base64 PNG. This is the 3-D render viewed from the top, not a layer plot, and takes no layer selection — use `export_svg` for layer-aware output. |

### `pcb_routing` · 17 tools
**Purpose:** Traces, vias, copper pours, net classes, differential pairs, and strict Specctra SES import.

| Tool | Description |
|------|-------------|
| `add_net` | Idempotently add a net to a pre-KiCad-10 board's top-level net table (S-expression insert, no IPC required). Existing names return their observed ID without writing. KiCad 10 has no top-level net table. For a schematic-backed board, use `connect_to_net` on the schematic pins and transfer the net with `update_pcb_from_schematic`. |
| `route_trace` | Route a trace segment between two points on a copper layer via KiCAD IPC. Refuses, adding nothing, a width that is not positive, a zero-length segment, a layer that is not copper, or a segment that would touch a pad, track or via of another net. Clearance short of touching is left to `run_drc`. |
| `route_pad_to_pad` | Route a direct trace between two pads of named components (L-bend routing) via IPC. Refuses as `plan_blocked`, adding nothing, when either pad is on another net or has no copper on the layer, or when the trace would touch a pad, track or via of another net, and names each one. Clearance short of touching is left to `run_drc`. |
| `add_via` | Add a through-hole via at a position and assign it to a net via IPC. The via is free, as KiCad's own via tool places it, so it keeps its net inside another net's pour. |
| `plan_specctra_ses_import` | Strictly validate a Freerouting SES against its revision-bound manifest and the exact live board, refusing any wire narrower than its net's KiCad netclass track width and any copper off the board or nearer its edge than the `.kicad_pro`'s `min_copper_edge_clearance`, and returning every planned route item, the width rules checked, the copper-to-edge check (`copper_edge_check`), the job's plane layers and the wires on them (`planes`), and the preserved locked-track/via inventory without mutation. |
| `apply_specctra_ses` | Preserve the manifest-bound locked straight tracks and through vias, apply a validated SES through KiCad IPC as one undo transaction, refuse copper off the board or nearer its edge than the `.kicad_pro`'s `min_copper_edge_clearance` (reported as `copper_edge_check`), verify post-commit IPC read-back, create a separate candidate board, and run KiCad DRC on it with the source project's rules. That DRC uses the netclasses and net-to-class assignments KiCad holds, unsaved edits included, as the DSN export does; board minimums and rule severities come from the saved `.kicad_pro`, so save the board before an import if you changed them. An error-severity violation that names an imported track, arc or via rolls the import back and refuses it with those violations; other DRC findings are reported, not gated. When the job has plane layers, that DRC refills the candidate's zones first (`drc.zones_refilled`), and `next_step` asks for `refill_zones` on the live board. A count KiCad did not check is `null`, not zero. The candidate has no schematic, so schematic parity is never checked there: `schematic_parity_note` says why, and `clean` is `false` or `null`. Run `run_drc` on the saved board for parity. |
| `add_copper_pour` | Alias of `add_zone`, kept for compatibility: same arguments, same defaults, same IPC-first behaviour. (Its `min_width` default was 0.25 and is now 0.2, matching `add_zone` and KiCad.) |
| `delete_trace` | Delete one observed trace segment by UUID via KiCad IPC. Refuses non-trace or stale UUIDs before deletion, targets the requested board, and reports the observed preimage only after readback proves the segment is absent. Refuses a segment locked in KiCad or in a locked group (`plan_blocked`, or `unsupported_capability` before KiCad 10.0.7, which does not report a group's lock). |
| `delete_via` | Delete one via by UUID via KiCad IPC. Refuses a UUID that is not a via on the requested board (`stale_target`) or a via locked in KiCad or in a locked group (`plan_blocked`, or `unsupported_capability` before KiCad 10.0.7, which does not report a group's lock), removes only the via as KiCad's Delete does, lists in `left_attached` the tracks and arcs with an end where its centre was (`delete_trace` removes tracks, not arcs), and reads the vias back before reporting success. |
| `modify_via` | Move or resize one via by UUID via KiCad IPC, as one undo step. A move also moves each same-net straight track end exactly on its centre, on a copper layer it spans (only that end moves; not KiCad's drag), and refuses (`plan_blocked`) an attached segment that is locked (itself or by a locked group) or has or would get zero length, a same-net end inside the pad off its centre, or an arc there. Refuses a non-via UUID (`stale_target`), a via locked in KiCad or in a locked group (`unsupported_capability` before KiCad 10.0.7, which does not report a group's lock), a resize of a non-`PST_NORMAL` pad stack, and a drill not smaller than the pad. Does not check clearance; reads the via and moved ends back before reporting success, and reports an unproven outcome as `mutation_outcome_uncertain`. |
| `query_traces` | List trace segments on the board, optionally filtered by net and/or layer. |
| `get_nets_list` | Return all nets defined on the PCB via KiCAD IPC. |
| `modify_trace` | Replace a trace segment with one built from new parameters, as one KiCad undo step. If KiCad refuses the new segment, the original stays. Refuses a segment locked in KiCad or in a locked group (`plan_blocked`, or `unsupported_capability` before KiCad 10.0.7, which does not report a group's lock), and a UUID that is not a trace segment on the board (`stale_target`). |
| `create_netclass` | Create or update a netclass in the project's `net_settings` (the sibling `.kicad_pro`, where KiCad keeps netclasses since v7). Never touches the board file. An update changes only the settings named; use `get_netclasses` to look, since naming an unknown class here creates it. |
| `get_netclasses` | Read every netclass with its settings, its `netclass_patterns` and the board nets those patterns match. Mixed-source: definitions and patterns come from the `.kicad_pro`, the board nets from a live KiCad where one holds the board and from the saved board file otherwise (`board_source` selects that), and `sources` names each. KiCad need not be running. Reports `Default` (marked) and any pattern naming a class that does not exist. |
| `assign_net_to_class` | Assign a net to an existing netclass via a `netclass_patterns` entry in the `.kicad_pro`; reassigning moves the entry. |
| `route_differential_pair` | Route a differential pair (two parallel traces with a specified gap). |

### `placement` · 6 tools
**Purpose:** Placement quality and automation — score, plan decoupling rows, plan BGA fanouts; every plan reports its own before/after score.

| Tool | Description |
|------|-------------|
| `score_placement` | Score the placement 0-100 with named deductions (courtyard collisions, off-board copper, connector edge distance, decoupling distance). Hard failures decide the verdict regardless of the numeric score; a missing outline blocks a pass rather than passing silently. Courtyard collisions and copper too near the board edge come from `kicad-cli pcb drc` run on the scored content with the saved project rules (`drc` in the reply); without kicad-cli it refuses with `editor_unavailable`. Bounding-box overlaps that DRC clears are listed in `courtyard_candidates` and block nothing; a courtyard reaching past the outline with every pad inside is listed in `needs_evidence` and gives the `needs_evidence` verdict instead of a pass. Off-board and connector-edge checks only count against a provably axis-aligned rectangular outline; any other Edge.Cuts shape (concave, notched, rounded, rotated, multi-boundary) skips them and gets the `outline_unproven` verdict instead of a pass, reported in `outline_shape` (`rectangular` / `unproven` / `missing`) and `outline_unproven`. A decoupling deduction requires the capacitor and IC to share a non-ground net with bounded fanout; `decoupling_associations` reports the qualifying evidence and `unproven_decoupling_caps` explains capacitors that cannot be associated conservatively. A cap sitting on a connector's own pins for cable filtering is judged against that connector instead of the nearest IC, and every such waiver is listed in `interface_filter_caps` — evidence that the check ran and was answered, not a separate score. Scores the live board where it can (`board_source`) and the saved file only when it can say why (`source_evidence`). |
| `place_decoupling_caps` | Plan (dry-run default) or apply a row of decoupling caps beside an IC, from `capacitor_references` the caller supplies — never discovered by shared nets, since GND alone pairs a cap with nearly every IC on the board. Reports a blocked plan status naming why it can't apply (a target outside the board outline, a named cap locked in KiCad, or no score improvement) before anything is written. |
| `plan_bga_fanout` | Plan a BGA fanout with the pitch detected from the pad grid: dogbone or inline vias for inner pads, stub traces, conservative via sizes. Apply executes the whole plan as one KiCad undo commit over live IPC. |
| `auto_place_from_schematic` | **Deprecated:** diagnostic planning only. It can return a deterministic net-clustered starting plan and before/after scores, but autonomous whole-board mutation is retired. `dry_run: false` returns structured `plan_blocked` without writing; apply bounded, explicit `move_component` operations instead. |
| `refine_placement_force_directed` | **Deprecated:** diagnostic deterministic spring embedder, not a recommended bulk-placement workflow. Dry-run reports applicability and displacement; non-converged, non-improving (including score ties), hard-fail, off-board, unbounded, or over-limit plans cannot apply. A board outline that is not provably rectangular is refused with `plan_blocked` before any plan is made. Use explicit moves for justified score-neutral changes. |
| `tidy_reference_designators` | Move footprint Reference designators off pads, other silkscreen, other references and the board edge, on the board open in KiCad. KiCad measures every text, pad, silkscreen item and Edge.Cuts item (`GetBoundingBox`); a Reference already clear by the project's `min_silk_clearance` stays, the rest go to the first clear spot around their footprint, upright then turned a quarter, keeping `min_silk_clearance` plus 0.1 mm. Ones that fit nowhere or are locked stay and are listed under `unplaced` with why; text is never hidden or resized. One undo step; `apply: false` plans only. Returns `moved` (from/to read back), `unplaced`, `unchanged`; run `run_drc` to confirm. |

---

### `pcb_export` · 15 tools
**Purpose:** Gerber, PDF, SVG, 3D model, BOM, revision-bound Specctra DSN, pick-and-place, DRC, DXF/GenCAD/IPC-2581/ODB++.

| Tool | Description |
|------|-------------|
| `export_gerber` | Export Gerber production files for all copper/mask layers using kicad-cli. |
| `export_pdf` | Export selected PCB layers to one PDF file using kicad-cli, optionally in black and white. |
| `export_svg` | Export selected PCB layers to one SVG file using kicad-cli, optionally in black and white. |
| `export_3d` | Export the PCB as a 3D model using kicad-cli, with explicit control over unspecified footprint models. A STEP export that leaves out VRML models answers `complete: false` and `skipped_vrml_models`. |
| `export_bom` | Generate KiCad 10's CSV Bill of Materials from schematic fields. `variant` exports one KiCad 10 design variant; a name KiCad does not know is refused as `invalid_argument`, and a variant with a clause token of no verified BOM effect or with units that disagree as `plan_blocked`, before kicad-cli runs. |
| `export_netlist` | Export a netlist using kicad-cli. A `.kicad_pcb` exports only format `ipc` (IPC-D-356). A `.kicad_sch` exports `kicad` (the default), `xml`, `spice`, `spicemodel`, `cadstar`, `orcad`, `pads` or `allegro`, but not `ipc`. Another format with a `.kicad_pcb`, `ipc` with a `.kicad_sch`, any other input file and an `output` that names the input are refused before kicad-cli runs; kicad-cli reports a schematic format it does not know. |
| `export_specctra_dsn` | Export a deterministic, revision-bound Specctra DSN plus reverse manifest from a supported live KiCad board. The Rust exporter is the default. On KiCad 10, explicitly set `native_bridge_mode` to `prefer` or `require` for the optional authenticated ActionPlugin native exporter. Exports circle, rectangle, rounded-rectangle and oval pads, oval drills, and repeated pad numbers (as KiCad's `SH@1`-style pins). Accepts one closed Edge.Cuts loop of lines and arcs, flattening arcs within 5 um on the board side; refuses cutouts, including footprint Edge.Cuts. Writes the `.kicad_pro`'s `min_copper_edge_clearance` into the DSN boundary as a clearance class and reports it with its source as `copper_edge_clearance`; refuses a missing rule, pads nearer the edge than it, and the native bridge when it is above zero. Preserves locked straight tracks and through vias as fixed wiring; refuses unlocked routing, routed copper arcs, unsupported geometry, or incomplete rules. Takes two copper layers or four (F.Cu, In1.Cu, In2.Cu, B.Cu): an inner layer KiCad types `power` is a plane layer, and each copper zone on it is written as a DSN plane, reported as `plane_layers`. Refuses copper zones on other layers and any rule area, naming it. |
| `export_position_file` | Generate a component placement (pick-and-place) position file for SMT assembly. |
| `export_dxf` | Export the PCB to DXF, one file per requested layer, using kicad-cli. `layers` is required — there is no all-layers default. For mechanical CAD interchange. |
| `export_gencad` | Export the PCB in GenCAD format using kicad-cli. |
| `export_ipc2581` | Export the PCB in IPC-2581 format using kicad-cli — a unified fab/assembly/test data format. |
| `export_odb` | Export the PCB in ODB++ format using kicad-cli — a unified fabrication data format. |
| `refill_zones` | Refill every copper pour zone over KiCad IPC. Per-zone selection is not available; requires a running KiCad with the board open. |
| `list_variants` | List a saved schematic's KiCad 10 design variants and resolve every component for one of them (value, footprint, fields, DNP, in-BOM, on-board, and what the variant overrides), with a fingerprint of the files read. Read only, from the saved files. Reports unregistered, orphaned, inconsistent and unverified variant data as diagnostics. |
| `get_drc_violations` | Run the Design Rule Check and return a list of violations. Each violation item names what owns it — `owner.kind` `board` or `footprint` (with the reference), plus `item_kind`, `layer`, and `ownership_status` — resolved by exact UUID against the board that was checked. |

---

## Library

### `library` · 17 tools
**Purpose:** Search, register, and author symbol and footprint libraries — create symbols and footprints, edit pads, graphics, metadata and 3D models.

| Tool | Description |
|------|-------------|
| `create_footprint` | Create a new footprint (`.kicad_mod`) file from a pad layout description; refuses to replace an existing file at `output`. Each pad may set its own `layers` (KiCad file names, written in KiCad's order), `rotation` (normalised to 0–360 and included when sizing the generated outline and courtyard) and, for a roundrect pad, `roundrect_rratio` (0–0.5, default 0.25). Refuses a pad `type` other than `smd`, `thru_hole` or `np_thru_hole`, a `shape` other than `rect`, `oval`, `circle` or `roundrect`, and a `thru_hole` or `np_thru_hole` pad without a `drill` above 0. |
| `edit_footprint_pad` | Atomically edit or renumber matching pads, including valid circle/rect/oval/roundrect shape transitions, independent dimensions, and the pad's zone connection override. Edits the first pad with the number, or every pad that shares it with `match_all`; `new_number` renumbers. A file changed since it was read is refused as a conflict. |
| `set_footprint_graphics` | Append, replace or delete the drawn shapes (lines, arcs, rectangles, circles, polygons) on one layer of a library footprint file. New shapes are rounded to the nanometre and written in KiCad's layout and arc direction; text, pads and other layers are never touched. Refuses to remove shapes that belong to a group. |
| `set_footprint_models` | Append, replace or delete the 3D model references in a library footprint file. `replace` rewrites the whole set; new models are written last, in KiCad's layout, and every other byte of the file is left as it was. A model path is written as given and not checked. |
| `set_footprint_metadata` | Edit a library footprint's description, keywords or fabrication attributes in place. Only the supplied fields change, an empty value removes the item, and attributes are a complete set written in KiCad's order. Every other byte of the file is left as it was; a file changed since it was read is refused as a conflict. |
| `register_footprint_library` | Register a local footprint library directory in the KiCAD global or project library table. Reports `state`: `inserted`, `unchanged` (already there, or there with another location) or `updated` (its URI replaced, with `replace_existing`), plus the table's `uri` and the `requested_uri`. A project whose directory does not exist is refused. |
| `list_footprint_libraries` | List all registered footprint libraries (global and/or project). |
| `create_symbol` | Create a new KiCAD schematic symbol and append it to a `.kicad_sym` library, in KiCad 10's symbol format. A new library gets KiCad 10's header; an existing one keeps its own. A `~` pin name is written unnamed (`""`), and a name the library already holds is refused. |
| `delete_symbol` | Delete a symbol definition from a `.kicad_sym` library. |
| `list_symbols_in_library` | List all symbol names defined in a `.kicad_sym` library file. |
| `register_symbol_library` | Register a `.kicad_sym` library file in the KiCAD global or project symbol table. Reports `state` (`inserted`, `unchanged` or `updated`), `uri` and `requested_uri` like `register_footprint_library`, and takes the same `replace_existing`. |
| `list_symbol_libraries` | List all registered symbol libraries (global and/or project). |
| `search_symbols` | Search for symbols across all registered libraries by name or keyword. |
| `list_library_footprints` | List all footprints in a specific registered library (`.pretty` directory). |
| `get_footprint_info` | Return detailed information about a footprint: pad layout, courtyard, description. With `include_graphics` (or `graphics_layer` for one layer) it also lists the drawn shapes in `set_footprint_graphics`' keys, plus `layer` and `item_id`; Bézier curves are listed as `curve`. |
| `search_footprints` | Search for footprints across all registered libraries by name or keyword. |
| `get_symbol_info` | Return detailed information about a schematic symbol: pins, properties, description. |

---

## Integration

### `integration` · 10 tools
**Purpose:** JLCPCB parts database, local Freerouting MCP routing, datasheet URLs.

| Tool | Description |
|------|-------------|
| `download_jlcpcb_database` | Download or update the local JLCPCB parts database cache (SQLite). |
| `search_jlcpcb_parts` | Search the local JLCPCB database by keyword, value, or category. The query is split on whitespace; a part matches only if every word appears, in any order, in its LCSC number, MPN, package, manufacturer or description (case-insensitive, `%` and `_` literal). |
| `get_jlcpcb_part` | Retrieve full details for a single JLCPCB part by LCSC part number, with when the catalog was observed, its stock then and its price breaks; a quantity names the applicable break. |
| `qualify_part` | Check candidate parts against required limits and an exact package, then the local JLCPCB catalog's stock and price at the build quantity; reports the qualified part and why each other candidate was rejected or could not be checked. Read-only; the requirement facts are the caller's. |
| `suggest_jlcpcb_alternatives` | Suggest JLCPCB-stocked parts with the same value in the package a KiCad footprint maps to. Excludes parts below a stock floor and ranks Basic, then Preferred, then Extended parts, then known price and stock; the response states the LCSC package names matched, the ranking and what was excluded. |
| `get_jlcpcb_database_stats` | Statistics about the local JLCPCB cache: part count, file size, and when the catalog snapshot was observed and downloaded. |
| `enrich_datasheets` | Fetch and cache datasheet URLs for all components in a schematic (LCSC API). |
| `get_datasheet_url` | Retrieve the datasheet URL for a component by MPN or LCSC ID — from the local JLCPCB catalog first, falling back to the LCSC API. |
| `check_freerouting` | Locate a Freerouting installation, including KiCad PCM plugin directories, then report `engine_found`, `native_mcp_available`, and `bridge_available` as separate observed facts, with `ready` when all of them hold. A failed check sends the last 4,000 bytes of Freerouting's stderr; a working one sends none. |
| `route_specctra_dsn` | Route a DSN through the discovered local Freerouting JAR's native headless MCP server and create a new SES without cloud upload or replacement. Fanout is turned off so wires keep their class width. Refuses to start a job whose `max_passes`, `job_timeout_seconds` or optimizer setting Freerouting did not apply. Only a `COMPLETED` job yields an SES; any other terminal state ends the call at once. Check `routing_complete` before planning the import: it is `false` when `unrouted_connections` (Freerouting's own count) is above 0 and `null` when Freerouting reported none, with `next_step` and, when it could be read, Freerouting's own `unrouted_detail`. The owned unauthenticated service is loopback-only; its child is reaped on every exit path. |

Migration from the former `autoroute` tool: use `export_specctra_dsn`,
`route_specctra_dsn`, then `plan_specctra_ses_import` / `apply_specctra_ses`.
Konnect delegates routing to Freerouting's native MCP server instead of duplicating
the router or relying on the KiCad ActionPlugin workflow.

Every launch of the JAR passes `--usage_and_diagnostic_data.disable_analytics=true`,
which turns off the usage analytics Freerouting otherwise sends to
`api.freerouting.app`. Freerouting also asks `api.github.com` for its latest release
each time it starts, and has no setting to turn that off.

---

## Verification

### `verification` · 12 tools
**Purpose:** DRC, design rules, layer constraints, clearance checks, KiCAD UI control. ERC lives in `sch_export` (`run_erc`), not here.

| Tool | Description |
|------|-------------|
| `run_drc` | Run KiCad's complete configured DRC ruleset — schematic parity included when the board's project has a root schematic to compare against, reported as unchecked (`null`, with a diagnostic quoting KiCad) when KiCad says it could not fetch one — and return structured violation results. By default it checks the saved board file (`source: saved_file`) and excludes unsaved editor changes. Use `sync_live_board: true` to save and verify the matching open board before checking. Each violation item names what owns it — `owner.kind` `board` or `footprint` (with the reference), plus `item_kind`, `layer`, and `ownership_status` — so an `Edge.Cuts` hit on a footprint's own cutout is distinguishable from one on the board outline. |
| `set_design_rules` | Set board-level design rules (clearance, trace width, via size, hole size, hole-to-hole) in the sibling `.kicad_pro` project file. `min_via_drill` is KiCad's minimum hole size and applies to every drilled hole, pad holes included. Only the given values change, reported in `changed`; `rules` holds all five as stored. The board file is not modified. |
| `get_design_rules` | Return the current design rule constraints from the sibling `.kicad_pro` project file, with `null` for one the file lacks. |
| `set_predefined_sizes` | Write the PCB editor Pre-defined Sizes list (track widths and via pad/drill pairs) into the sibling `.kicad_pro`. These fill the Track/Via dropdowns; they are not DRC limits. |
| `get_predefined_sizes` | Return the Pre-defined Sizes list from the sibling `.kicad_pro`, including the 0 / 0,0 netclass sentinel. |
| `check_kicad_ui` | Check whether the KiCad GUI is running and whether IPC responds within the requested bounded timeout; when it does not, `ipc_failure` names why. |
| `launch_kicad_ui` | Launch the KiCAD GUI application and optionally open a project file. |
| `close_kicad_ui` | Save a board through IPC and close the standalone PCB editor started on it, waiting until the editor has exited and its lock file is gone; `closed: false, reason: not_open` when no KiCad holds it. Use it instead of killing KiCad processes. Windows only (prototype). |
| `copy_routing_pattern` | Copy the routing (straight and curved tracks, and vias) lying entirely inside a source rectangle to a destination, giving each copy a new UUID and, with net_map, a destination net. Items crossing the rectangle's edge are not copied and are counted in partly_inside_not_copied. Edits the closed board file; refuses while KiCad holds the board open. |
| `set_layer_constraints` | Set per-layer design constraints (min trace width, clearance) as named rules in the sibling `.kicad_dru` custom-rules file. Reports in `later_rules` any later rule that may override them, and refuses a rules file KiCad would ignore. |
| `check_clearance` | Measure footprint spacing. Reads the live board where it can (`board_source`) and answers from the saved file only when it can say why (`source_evidence`). `mode: "anchor"` (default) preserves placement-origin distance and its deprecated `distance_mm` alias. `mode: "courtyard"` measures transformed authored-courtyard bbox edge distance, reports overlap, and refuses absent/unreadable courtyards or opposite-side comparisons. Neither mode measures copper clearance; use `run_drc` for that. |
| `check_pcb_readiness` | Decide whether the saved schematic is ready for PCB work: `READY`, `NOT READY` or `INCOMPLETE`, mapped onto a gate status, with the evidence behind it. Runs ERC with the project's exclusions (as `run_erc` with `include_exclusions`) and previews `update_pcb_from_schematic` against the board open in KiCad without changing it. An active ERC error, an exclusion that is stale, has no reason or is unrecognized, a part the sync cannot place, or a kept footprint that holds back the part's other changes is a blocker; ERC warnings are not. `output` must be a `.json` path. With the board not open the preview is unavailable. It also runs `check_design_requirements` (#475): a finding that check fails or a requirement with a failing conclusion is a blocker; no record, a stale or unresolved conclusion, or a rating it could not compare (a non-V unit or a part on several record rails included) leaves the check unavailable; its warnings do not block and are listed under the check's `warnings`. The other checks #474–#480 build are listed as `unavailable: check not built`, so the verdict is not `READY` until they ship. Reports on the saved files and their `revision`; a named `variant` is refused (v1 checks the default variant); a missing kicad-cli is `editor_unavailable`. |

---

## Configuration

### `config` · 7 tools
**Purpose:** User preferences, project rules, design rules, fab constraints. **Call `load_user_config` at session start.**

| Tool | Description |
|------|-------------|
| `load_user_config` | Load the user's global Konnect preferences (manufacturers, fab constraints, default passives, design rules). Call at session start. `source` says file or defaults; a file that exists but cannot be parsed or read is refused (`invalid_configuration`), never replaced by defaults. |
| `save_user_config` | Update a user preference using dot-notation, e.g. `fab_constraints.fab_house`. Keeps every other key, reports the file as read back, and refuses to write over a file it could not read. |
| `load_project_config` | Load project-specific config from `<project_dir>/.konnect/project.json`. Project overrides user. `source` says file or defaults; an unusable file is refused. |
| `save_project_config` | Save a project-specific rule or override (same dot-notation and the same refusals as `save_user_config`). |
| `get_effective_config` | Return the merged config (user defaults + project overrides) with `sources` for each half. The config Claude should use for design decisions; refuses rather than merge defaults in place of a file that cannot be used. |
| `add_design_rule` | Add a natural-language design rule Claude should follow. Examples: "Always use 100nF X7R for MCU decoupling within 3mm of power pin". |
| `list_design_rules` | List all active design rules (user-level + project-level). |

---

## Design Review

### `design_review` · 9 tools
**Purpose:** AI-powered design audits: decoupling, connections, power rails, DFM, BOM health, and the design requirements record and its check.

| Tool | Description |
|------|-------------|
| `audit_decoupling` | Audit schematic connectivity between IC power pins and decoupling capacitors, on KiCad's netlist of the saved design (needs kicad-cli; a capacitor on another sheet counts). Checks `power_in` pins that are not no-connect, DNP or on ground; does not measure PCB placement distance. Defaults to one file's parts, exported from the owning root; `schematic_scope: hierarchy` on the root covers every sheet instance. |
| `audit_connections` | Check that I2C `SDA`/`SCL` and reset pins have a pull-up (a resistor from the pin's net to a rail; to ground is a pull-down), on KiCad's netlist of the saved design (needs kicad-cli; a pull-up on another sheet counts, unnamed nets are checked). Use `run_erc` for floating inputs and conflicting outputs. Defaults to one file's parts, exported from the owning root; `schematic_scope: hierarchy` on the root covers every sheet instance. |
| `audit_power_rails` | Check power rail integrity: missing decoupling or bulk capacitance and no test point per rail, on KiCad's netlist of the saved design (needs kicad-cli; a capacitor on another sheet counts). Defaults to the rails one file's parts are on, exported from the owning root; `schematic_scope: hierarchy` on the root covers every rail. |
| `audit_manufacturing` | Four DFM checks against a fab house (`jlcpcb`, `pcbway`, `oshpark`; argument, then project config, then user config, then `jlcpcb`): board outline, minimum track width, footprint origins under 1 mm apart, and both-side assembly. Not DRC: use `run_drc` or `run_design_review`. |
| `run_design_review` | Run all available audit checks across every reachable schematic sheet and produce a consolidated report with status, coverage, and diagnostics. It runs KiCad's ERC on the project root, and DRC when a board is given, and lists at most 50 findings per audit, with exact counts. When ERC or DRC cannot run, or the schematic is a sheet a project owns, it reports why and never approves: `NOT READY` when errors are found, `INCOMPLETE` otherwise. |
| `check_bom_health` | Check every part on KiCad's BOM (`in_bom`, not DNP, sheet flags included) for a value, a footprint (parts placed on the board only) and a part number in one of `MPN`, `Manufacturer Part Number`, `Manufacturer_Part_Number`, `MANUFACTURER_PART_NUMBER`, `LCSC` or `LCSC Part`. Counts parts as KiCad's `sch export bom --exclude-dnp` does: one per reference. Defaults to one file; `schematic_scope: hierarchy` covers every reachable sheet instance. |
| `get_design_requirements` | Read the project's design requirements record from `.konnect/requirements.json` (blocks, ports and peers, rails and budgets, component roles and ratings, unconnected-pin dispositions, requirements with their conclusions and evidence) and its `record_sha256`; `record: null` when there is none. A file that cannot be used is refused with `invalid_configuration`. |
| `set_design_requirements` | Replace the whole design requirements record, conditional on the `expected_sha256` that was read (omitted to create); a mismatch is `conflict` and writes nothing. Refuses a duplicate id or a reference that does not resolve inside the record as `invalid_argument` naming the field. Identical content writes nothing; `dry_run` reports what would change. Writes only `.konnect/requirements.json`, never a KiCad file. |
| `check_design_requirements` | Check the requirements record against KiCad's netlist of the saved design (needs kicad-cli): `dangling_target` for a symbol path, pin or net the design lacks, `ambiguous_target` for a name on several nets, `stale_conclusion` for evidence whose reviewed files or requirement changed, or that does not record the requirement's `subject_sha256`, `unresolved_requirement` for a limit with no current conclusion, `missing_peer` for a port nothing connects, `unbudgeted_rail` for a rail the record does not budget or budgets past its source, `unclassified_pin` for an unconnected or marked no-connect pin with no disposition, and `limit_violated` for a component voltage rating below its rail, with the margin. Returns a #474 check envelope with each requirement's current verdict and `subject_sha256`. Read-only; reflects the saved files. |

---

## Templates

### `templates` · 4 tools
**Purpose:** Reference circuit library — USB-C, LDO, buck converter, STM32, I2C, LED — verified component values.

| Tool | Description |
|------|-------------|
| `search_templates` | Search the reference circuit template library. Returns matches for common subcircuits; templates have verified component values. |
| `get_template` | Get full details for a template: components, connections, design notes. Use the template ID from `search_templates`. |
| `apply_template` | Instantiate a template into the current schematic. Places all components and wires per the connection map; `net_mappings` re-binds template nets to project nets. |
| `list_template_categories` | List all available template categories and the number of templates in each. |

**Built-in templates** (loaded by `load_all_templates` in `templates.rs`):
`usb_c_5v_sink`, `ldo_3v3`, `stm32_minimal`, `i2c_pullups`, `led_indicator`, `buck_converter`.

---

## Manufacturing

### `manufacturing` · 3 tools
**Purpose:** Design-to-fab pipeline: export Gerber+BOM+positions package, validate for fab house, estimate cost.

| Tool | Description |
|------|-------------|
| `export_manufacturing_package` | Generate Gerbers, drill, fab-house BOM, and pick-and-place. JLCPCB assembly requires the exact board open with IPC enabled: native pad-box midpoints and board exports share a stable live snapshot, then versioned CPL corrections apply. Geometry and correction evidence remain separate; Component Placements preview is required. Fab house (`jlcpcb`, `pcbway`, `oshpark`): argument, then project config, then user config, then `jlcpcb`; an unknown one is refused. Optional `variant` packages one KiCad 10 design variant. A JLCPCB assembly package needs the schematic and is all or nothing: its BOM is read back against the saved design and nothing is written unless every export and check passes. |
| `validate_for_manufacturing` | Board pre-flight before ordering: checks outline, the project's minimum track width (`.kicad_pro`) against the fab house's, footprints, routing evidence, and complete DRC results. Fab house: argument, then project config, then user config, then `jlcpcb`; an unknown one is refused. |
| `estimate_cost` | Estimate total manufacturing cost from board dimensions, layers, and footprint count, with an itemized breakdown (`oshpark`: a flat board price only). Fab house: argument, then project config, then user config, then `jlcpcb`; an unknown one is refused. |

---

## Freehand

### `freehand` · 1 tool
**Purpose:** The fallback when no tool fits or a tool keeps failing: one shell command in a KiCad project, under a timeout the model sets. Served over stdio only; an HTTP server leaves this toolset out.

| Tool | Description |
|------|-------------|
| `pcb_shell` | Run a shell command and return its combined stdout and stderr with the exit code: the fallback when no loaded tool does what you need. The shell is bash (Git Bash on Windows), or PowerShell on Windows without Git for Windows; the last line of each result names it. You set timeout_s (1-600 s, default 120); the command and everything it started are killed when it runs out. Longer work can run detached and log to a file; a job still running when the command ends is left running. KONNECT_KICAD_CLI and KICAD_API_SOCKET are set when known, with kicad-cli on PATH. With project (a .kicad_pro or its folder) the command runs in the project folder, with KONNECT_PROJECT_DIR, KONNECT_PRO_FILE, KONNECT_BOARD_FILE and KONNECT_SCH_FILE set; a project file KiCad has open is put back if the command changes it, as is any that no longer parses, and the call then fails. Output over 40000 characters is cut in the middle; the full output stays in the log file the result names. This is the user's machine, and KiCad may be open with unsaved work: leave KiCad running and its settings and lock files alone, and when KiCad is in the way, say what the user should do. Before downloading or installing a tool, check whether it is already installed. |

