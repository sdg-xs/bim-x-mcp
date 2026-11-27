# BIMMCP model planning

Use this planning method before multi-category Revit work. It adapts the useful structure of implementation planning to physical model work: name the evidence and dependencies, make each phase small and verifiable, and close the loop against the source drawings. The result may be a concise in-chat plan or a task-specific Markdown note when the user requests a saved artifact.

Keep the plan proportional to the request: a small edit needs only focused checks; multi-category work benefits from a concise phase sequence. Use [revit-modeling-methods.md](revit-modeling-methods.md) for Revit-specific element, placement, constraint, and verification decisions. Do not copy every category into a plan when it is outside scope.

## Plan header

- **Goal:** one sentence describing the model outcome and requested categories.
- **Source set:** file names, sheet/view names, revisions, units, and any reference model.
- **Revit target:** verified document and unit system.
- **Coordinate assumptions:** project origin, X/Y mapping, project north/shared coordinates only when evidenced.
- **Scope:** requested categories; explicitly exclude unrequested categories.
- **Open decisions:** conflicting, missing, or low-confidence evidence that can change geometry.

## Build a reference schedule

Capture only values that drive geometry or type selection. For each, record value/unit, reference name, source sheet/view, whether it is explicit or derived, confidence, and any conflict.

| Reference | Required evidence |
|---|---|
| Datums | level names/elevations; grid labels/positions; project zero; coordinate mapping |
| Geometry | overall dimensions; dimension chains; reference face/centerline; offsets; angles; boundary closures |
| Types | category, mark/type, total thickness, build-up, material/function, nominal size |
| Openings | mark, host, width/height, offsets to datums/faces, hinge/hand/swing, sill/head/base offsets |
| Vertical coordination | slab tops/bottoms; wall base/top; head/sill; ceiling/roof elevations, slopes, clearances |
| Structure/services | support lines, bearing, framing direction, shafts, risers, equipment and service zones |
| Documentation | required plans, sections, elevations, schedules, tags, dimensions, sheet references |

Use written dimensions first. Derive secondary locations arithmetically and show the dimension chain. Scale a raster only with a known calibration dimension; label the result approximate and lower confidence. When dimensions fail to close, record the delta and do not distribute the error invisibly.

## Sequence category phases by dependency

Include only categories in scope. For each phase, record only what makes it actionable: **inputs/evidence; elements and relevant operations; expected result; checks; unresolved decisions.** Apply placement checks that matter for those elements (for example host, level, work plane, orientation, slope, or connectivity), rather than requiring every check for every category. A phase is complete only when its relevant checks pass or remaining issues are explicitly carried forward.

| Phase | Typical categories | Depends on | Main checks before next phase |
|---|---|---|---|
| 0. Existing conditions | linked models/CAD, survey points, project info, phases, existing elements | drawing/model inventory | intended document, units, link placement, existing-vs-new scope, coordinates |
| 1. Datums and control | levels, grids, reference planes | phase 0 | elevations and axis locations match references; dimensions close |
| 2. Primary structure | foundations, columns, structural walls, beams, framing, structural slabs | phases 0–1 | bearing/alignment, levels/offsets, spans/direction, support relationships |
| 3. Floor plates and envelope | floors/slabs, exterior walls, curtain walls, roofs | phases 1–2 as applicable | boundary closure, wall faces/thickness, joins, slopes, base/top constraints |
| 4. Hosted openings | doors, windows, wall openings | host walls/floors and datums | host ID, jamb offsets, size, level/head/sill, orientation/swing |
| 5. Interior and circulation | partitions, stairs, ramps, railings, ceilings, shafts | phases 1–4 as applicable | face offsets, vertical clearances, landings, room boundaries, openings |
| 6. Spaces and finishes | rooms, areas, MEP spaces, finish assignments | enclosing geometry and phases | enclosure, level/phase, room-bounding settings, finish extents |
| 7. Building services | ducts, pipes, cable trays, conduit, fixtures, equipment, terminals | structure, openings, ceiling/space coordination | systems, connectors, slopes/sizes, clearances, access, penetrations |
| 8. Documentation | views, sections, elevations, dimensions, tags, schedules, sheets | stable model geometry | view coverage, datum references, legibility, schedules agree with model |

This is a default dependency graph, not a mandatory list. For example, a small architectural plan can omit structural or MEP phases. If a project-specific dependency changes the order, name it in the plan. Do not model a dependent category until its host/control geometry is stable enough to verify.

## Phase gates and deviation tracking

Start with a source-to-model review and record deviations that could affect the requested geometry. For each material deviation, note the source and expected value, current model value, delta, impact on dependent work, and status (corrected, user-approved provisional, or unresolved). Use project tolerances or the precision of the source dimensions; do not invent a universal tolerance. A deviation is not automatically a reason to stop all work: pause only the geometry that depends on an unresolved consequential choice, and continue independent work that cannot compound it.

Use these gates before moving downstream:

1. **Datums:** read back levels, grids, coordinate mapping, and dimension chains; compare them with the drawings and existing model. Resolve consequential differences before using the datums to locate primary geometry.
2. **Primary supports and hosts:** after the applicable structure, floors, and walls are modeled, verify boundaries, levels, heights, thickness/build-up, face references, offsets, and support/host relationships against the relevant plan and vertical views. Correct or escalate consequential mismatches before dependent placement.
3. **Specific/dependent elements:** place openings, stairs, interiors, services, and other detailed categories only after their controlling geometry is stable. Use their own plans, sections, elevations, schedules, details, and clearance requirements; grids, levels, floors, and walls alone may not provide enough evidence.

At each gate, compare read-back Revit state and relevant views with the reference schedule. Carry forward only explicit, understood, and appropriately authorized assumptions; do not silently propagate a deviation into later phases.

## Level-by-level review and execution

For multi-level work, default to an incremental approval loop unless the user requests another cadence. Do not present a whole-building review and then model every level in bulk. Review all requested categories supported by the drawings at each level, not only the most recently active category. Exclude categories not requested or not evidenced.

1. Prepare one level at a time. Inventory applicable categories and show a Revit plan-view image plus a concise proposal table containing category, element/mark, proposed family and type, dimensions, host/location references, source, confidence, and deviations or missing families. Include relevant cross-level categories (such as stairs or roof) in their own review gate.
2. Wait for the user's approval before changing that level. Model only the approved level, then read back the created elements and inspect the same plan view plus any section/elevation needed to verify vertical placement.
3. Correct or escalate issues on that level before presenting the next level. Continue only after the current level passes its checks or its remaining deviations are explicitly accepted.
4. If a required family is unavailable, pause the affected item and ask whether the user will provide/load a family, approve a compatible existing-family duplicate/substitute, or have one created with the companion `revit-family-creator` skill. Continue independent items on the current level when they do not depend on that item. Track omitted items for the final missing-family report.
5. If a location or dimension is raster-derived or otherwise uncertain, show the proposed value, derivation, and confidence in the level review; do not place it until the user approves that approximation.
6. Treat roofs and other cross-level elements as their own review gate after the controlling floor levels are complete.

Keep the level review actionable and brief. Do not ask the user to approve elements whose type, location, and controlling references are already explicit and verified in the proposal.

## Bottleneck tracking

Maintain a short task-level register of bottlenecks discovered during drawing review and modeling. For each, record the affected level/category, cause (for example missing family, unclear or conflicting dimension, unsupported operation, host limitation, or dependency), impact, next action or user decision, and status. Resolve blockers before dependent work, continue independent work when safe, and carry unresolved or skipped elements into the final report. Do not silently omit a category because its family or operation is unavailable.

## Make each phase checkable

Write short actions with observable completion conditions. Good examples:

- “Read the Level 1 and Level 2 annotations; record elevations and source views; confirm their difference matches the section.”
- “Create grids A–D from the dimension schedule; query their coordinates; compare outer grid spacing with the overall plan dimension.”
- “Place beam B12 between the documented supports; confirm type, level, offsets, span direction, and end positions, then compare the physical section to the structural section.”
- “Place door D07 in host wall W12 from the specified jamb offset; confirm host, size, level, hand, and swing in plan, then sill/head in section.”

Avoid vague actions such as “model the plan,” “fix doors,” or “check everything.” Split a phase when independent parts need different sources or validations. Keep dependent operations together only when one coherent transaction is safer and reversible.

## Escalate unresolved decisions

Investigate a source/model conflict against the available plans, sections, elevations, schedules, details, units, and Revit state first. If a missing or conflicting input still affects geometry, scope, or a consequential model change, pause that dependent work and ask the user through the `ask_user` tool in chat. Give the relevant source and current-model values, explain the impact, ask for the exact decision or missing input, and offer a recommended option when the evidence supports one. Do not guess, silently abandon the task, or provide only a blocked close-out when a focused question can unblock it. Continue only independent work that cannot compound the unresolved decision; after the user responds, update the reference schedule and proceed.

If `ask_user` reports that the user is unavailable (for example, in an unattended or autopilot session), treat that as no answer rather than confirmation. Continue only with independent, reversible preparation using a clearly labeled provisional default. Do not model consequential geometry that depends on the unanswered choice; record the exact input needed and resume that work when the user can respond.

## MCP execution and approval boundary

1. Inspect live MCP schemas and supported categories; verify the active target before writes.
2. Prefer typed MCP commands for creation and edits. Group related operations atomically only when the batch supports them and rollback behavior is clear. Record created IDs and returned locations/types/hosts.
3. If a typed command cannot express a required action, use the Revit API only through the MCP, scoped to explicit element IDs and intended values.
4. Computer use may only approve a Revit-native approval dialog for an action the user has authorized. Read the prompt; stop on scope changes, destructive choices, unresolved warnings, or ambiguous effects. Do not model through the UI.
5. After each phase, query actual element state and inspect required views. Do not repeat a timed-out mutation blindly; inspect its operation state first.

## Plan self-review before editing

- Every requested category appears in a phase, and unrequested categories are excluded.
- Every category has its required host, datum, or upstream geometry identified.
- Each critical value traces to a named source or is explicitly marked derived/approximate.
- Dimension references and physical offsets are accounted for where they affect the element.
- Each element has the applicable location, host/datum, constraint, orientation, or connectivity checks, with views suited to the property being verified.
- Each phase has a read-back and view-based pass condition.
- Conflicts and unresolved choices are listed, not hidden in coordinates or family defaults.
- The plan is proportionate: enough detail to guide safe modeling, without duplicating the whole drawing set.
