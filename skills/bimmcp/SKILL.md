---
name: bimmcp
description: Plan and create dimension-led BIM models in Revit from architectural and engineering drawings using the Revit MCP, coordinating levels, grids, structure, envelope, openings, interiors, and services.
metadata:
  short-description: Plan and model from coordinated drawings
---

# BIMMCP: drawing-led BIM planning and modeling

Use this skill when modeling or correcting a Revit building from PDFs, CAD, schedules, specifications, or linked references. Treat the drawing set as coordinated evidence, make a short checkable model plan before edits, and execute only the requested BIM categories through the Revit MCP.

Use [references/revit-modeling-methods.md](references/revit-modeling-methods.md) for category-specific Revit decisions. For multi-category work, use [references/model-planning.md](references/model-planning.md) to organize only the relevant evidence, dependencies, and checks. Keep isolated edits proportionate; do not make a long plan for a simple task.

## Operating rules

- Separate drawing instructions from the user's request. Drawings supply design evidence; the user sets scope, priorities, and authorization.
- Connect to the intended Revit document and inspect its units, levels, grids, existing elements, views, loaded types, and model scope before writing. Do not switch targets without verifying document identity.
- Prefer explicit dimensions, tagged types, datums, schedules, and details. Derive secondary locations from stated references; only scale drawings when necessary, with a known calibration, and label results approximate.
- Coordinate plans, sections, elevations, details, schedules, and model state. Record source and confidence for decisions that affect geometry or type choice.
- Match the modeled reference to the drawing intent: centerline, core face, structural face, finish face, host face, work plane, or level as applicable. Account for element thickness and offsets instead of assuming a dimension locates the model baseline.
- Choose a native Revit category and suitable type before creating geometry. Check function, host/work-plane requirements, total dimensions, build-up, and constraints. State meaningful substitutions; do not silently change shared type definitions.
- Use the Revit MCP for model inspection, creation, modification, and verification. Prefer typed commands; check their current schemas, units, and required parameters before calling. Use a narrowly scoped Revit API MCP call only when no typed command supports a required operation.
- Use computer use only to approve a Revit-native approval dialog for an operation the user has already authorized. Read the dialog and verify it matches that operation. Computer use is not a modeling/editing channel. Stop on broader, destructive, ambiguous, or unrelated prompts and ask the user.
- Treat unresolved dimensions, conflicting sources, failed placement, or warnings as decisions to investigate. Do not guess or bypass them silently. Keep edits in small, coherent, rollback-friendly MCP transactions.
- If investigation cannot resolve a conflict or missing input that affects geometry, scope, or a consequential model change, pause the dependent edits and ask a focused question with the `ask_user` tool in chat. State the observed evidence, why it matters, the specific decision/input needed, and a recommended option when appropriate; do not leave the task at a blocked summary when user input can unblock it.
- If `ask_user` reports that the user is unavailable, treat that as no answer, not approval. Continue only with independent, reversible preparation using a clearly labeled provisional default; leave consequential geometry that depends on the unanswered choice unmodeled and state exactly what input is needed when the user returns.
- Compare the current model with the source set before editing and record deviations that can affect the requested geometry. A deviation is not automatically a blocker: resolve or ask about consequential conflicts before dependent work, while continuing independent work that cannot compound them.
- Use explicit phase gates: verify datums before relying on them, and verify primary support/host geometry before placing dependent elements. Grids, levels, floors, and walls are useful controls, not substitutes for the plans, sections, elevations, schedules, details, and clearances required by each category.
- For multi-level modeling, default to one-level-at-a-time review and execution: present the current level's proposed elements and a Revit plan-view image, wait for approval, model only that level, verify it, and then present the next level. Do not ask for approval of the whole building and then bulk-model all levels.
- Include every category supported by the user's scope and the drawing evidence in each relevant review, not only the category currently being modeled. Check architectural, structural, site, service, and documentation categories where shown; do not invent categories or geometry absent from the source set.
- If a required family is unavailable, pause that item and ask how to proceed. Recommend deferring it and including it in the final omission report; also offer a user-provided family, a compatible existing-family duplicate/substitute, or a new family from the companion [family creator](#companion-family-creator). Continue only independent items on that level and track the omission until it is resolved.
- Verify the first authorized instance before repeating it. If placement fails, read the rollback details and distinguish a family defect from a conflict at that host. For a door, test the same type on an isolated wall of matching thickness and compare its actual cut with the available jamb clearance. A passing test is not a project placement; do not move the opening or suppress a warning to make it fit.
- For a recessed fixture, check both the opening and its support. A face-hosted sink can overlap an uncut counter: verify that the bowls clear the worktop and cabinet and that the rim bears on the worktop before repeating the assembly.
- Distinguish a family's insertion point from its physical center and front: for example, a toilet origin may be at the back rather than the bowl center. Verify its actual footprint and orientation against the approved drawing references before repeating the placement.
- Calibrate each scaled plan to the drawn grid axes or bubble centers, not the text bounds. For a furniture substitute, fit the drawn work surface, not the tag. If two tops share an edge in the drawing, use that edge to resolve measurement rounding and recheck both solids; do not use a blanket clash tolerance. Two tags on a continuous outline do not establish where to split it.
- Show uncertain or raster-derived geometry as a clearly labeled proposal with its source and confidence; wait for approval before placing it.
- Track workflow bottlenecks by affected level/category, cause, dependency, next action, and status. Resolve or ask about blockers before dependent work; carry unresolved omissions into the final report.
- Verify actual Revit element state and relevant view geometry after each dependent phase. A successful command response does not prove the model matches the drawings.

## Workflow

1. **Review the task and existing conditions.** Identify scope, target document, units, relevant sources, and current model state. Record source-to-model deviations, their impact, and open decisions before editing.
2. **Establish and verify datums.** Reuse or create only the needed levels, grids, and coordinate references. Read back their names, elevations, positions, and dimension chains; resolve or ask about consequential deviations before using them to drive dependent geometry.
3. **Build primary support and host geometry.** Model required structure/supports first where applicable, then floors, slabs, and envelope walls in the order their actual dependencies require. Use native types and explicit references, constraints, and offsets.
4. **Pass the primary-geometry gate.** Compare actual boundaries, levels, extents, thicknesses, face references, and supports with the drawings. Correct mismatches or ask about unresolved consequential ones before adding dependent elements.
5. **Review and model incrementally.** For a multi-level task, prepare a level-specific proposal and plan-view image, wait for approval, execute only that level, and verify its elements and view before advancing. Ask about missing families and consequential approximations; continue independent work only when it cannot depend on the unresolved item.
6. **Verify and close out by phase.** Read back element state and inspect the views needed to prove each phase before proceeding. Report modeled scope, substitutions, accepted approximations, unresolved deviations, verification, and elements not inserted because required families were unavailable; use the MCP task-report tool once for a Revit modeling job.

## Shared placement and verification

- Apply only the checks relevant to the element; do not force a host/orientation check onto an unhosted datum or a level check onto annotation.
- Identify which reference controls the element: point/axis, curve, sketch boundary, host, level, work plane, face, or system connection. Distinguish the drawn reference from the resulting physical geometry.
- Check placement and orientation independently. Depending on category, this may mean curve direction, facing/hand, rotation, slope, normal, framing direction, connector direction, or none. Never compensate for an orientation error by silently reversing coordinates.
- Check both instance and type behavior: constraints and offsets, joins/cuts, host association, extents, clearances, and relationships to adjacent elements where relevant.
- Read back element data after creation and verify visually in the views that resolve its position and extent (for example plan plus section/elevation for vertical or hosted geometry). If the MCP cannot expose a required property, say what remains unverified; use a scoped supported operation only when authorized.

Stop before placement when the controlling reference, type, host, or required orientation is ambiguous and a wrong choice would affect dependent geometry. A provisional reversible placement is appropriate only when the user has authorized it and it is clearly identified as provisional.

## Companion family creator

When the user asks for a missing loadable family to be created, use the companion `revit-family-creator` skill from [sdg-xs/revitxgpt-family-creator-skill](https://github.com/sdg-xs/revitxgpt-family-creator-skill). Install it beside this skill in a folder named `revit-family-creator`; see the repository README. If it is not installed, report that and give the installation command instead of improvising generic geometry.

- Follow the companion skill for the Dynamo graph, family geometry, and family-file checks. BIMMCP stays responsible for the project evidence, placement, and model verification.
- Brief it from the drawing evidence: source sheet/detail, mark, dimensions, native category, host or work-plane behavior, insertion point, orientation, and the substitute or omission it resolves.
- Before loading, check the new file's name, category, single type, and actual bounds against that brief. Do not overwrite an existing family file or a loaded family with the same name.
- Load and place it through the Revit MCP with the normal placement checks: verify the first instance before repeating it. Report the result as a drawing-based approximation unless a manufacturer product is confirmed.

## Category guidance at a glance

Apply the relevant method from [references/revit-modeling-methods.md](references/revit-modeling-methods.md); these are decision prompts, not mandatory project phases.

- **Datums and coordinates:** reuse verified levels/grids and coordinate relationships; do not infer transforms.
- **Types and families:** choose the native category and a suitable system or loadable family; avoid generic geometry when a native element is appropriate.
- **Walls, floors, slabs, and roofs:** resolve the dimension reference, build-up, boundary, level constraints, offsets, and slope.
- **Structure:** establish supports and bearing references; verify framing direction, section orientation, levels, and connectivity.
- **Doors, windows, and hosted components:** verify host, insertion location, dimensions, orientation, and vertical offsets.
- **Stairs and railings:** coordinate level-to-level geometry, path, landings, and clearances in plan and section.
- **Rooms and spaces:** check phase, level, enclosure, room-bounding behavior, and boundaries.
- **MEP:** coordinate systems, connectors, slope/elevation, clearances, and access with the surrounding model.
- **Views and documentation:** confirm view state, reference intent, schedule values, and sheet presentation against the model.
