---
domain: cad
type: gotcha
author: batracs-autonomous-charging-system
verified: "2026-11-22, FreeCAD 1.1.4 + freecad-mcp addon 0.1.32 (neka-nat), Linux"
---
# FreeCAD via MCP: build parametric PartDesign, not dead Part solids

## Context
An agent drives FreeCAD through the `freecad` MCP server (`execute_code` runs Python in the GUI
process). The natural reflex, `Part.makeBox(...).cut(...)` assigned to a `Part::Feature`, gives
one solid with no features in the tree that the user cannot edit. Users expect a parametric model.

## Solution
- Start with `get_rpc_status` (needs FreeCAD running in the GUI, with the addon's RPC auto-start on).
- Put every dimension in a `Spreadsheet::Sheet` (`Params`): an alias per cell, a description,
  derived values as formulas, and check cells that must stay > 0.
- Use a `PartDesign::Body`, with sketches on the origin planes (`AttachmentSupport`,
  `MapMode="FlatFace"`, offset via `setExpression(".AttachmentOffset.Base.z", ...)`) feeding
  `Pad`/`Pocket`.
- Fully constrain each sketch; `renameConstraint`, then
  `setExpression(".Constraints.<name>", "Params.<alias>")`.
- A symmetric copy is an `App::Link` with a placement, not a second solid.
- Verify numerically after `recompute()`: `FullyConstrained`, `isValid()`, `distToShape`,
  `common().Volume`. Then flex two or three parameters and check again.

## Gotchas / Warnings
- Spreadsheet aliases that are unit names (`t`, `L`, `D`, `R`, ...) raise `ValueError: Invalid alias`.
- Unitless trig args in expressions are degrees.
- `Symmetric` about an axis + `Vertical` on the same segment is redundant and the solver complains.
- Check the contact geometry on paper first (e.g. a 90° V-groove on a cylinder touches at R·cos45°
  from the axis, which may lie outside the jaw face).
