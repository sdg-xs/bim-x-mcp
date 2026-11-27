# Revit modeling methods

Use this as a set of Revit authoring heuristics, not a mandatory project sequence. Apply the methods for requested categories only. Project standards, explicit user requirements, and coordinated drawing evidence take precedence over generic defaults. For a small edit, use only the relevant checks.

## A modeler's decision loop

For each element or coherent group, reason through the decisions that affect its result:

1. **Intent and evidence:** What is requested? Which dimension, datum, view, schedule, detail, existing element, or user instruction supports it? Separate stated values from derived or approximate ones.
2. **Native element and type:** Which Revit category and family type represent the intended physical or analytical object? Check function, host/work-plane needs, dimensions, compound construction, and available types. Prefer the standard native element over generic geometry. Use an in-place family only for a genuinely unique project-specific form when appropriate.
3. **Controlling references:** What controls location and extent: a point, axis, curve, sketch boundary, level, face, host, work plane, or connector? Identify the intended reference face or centerline and the physical offset from it.
4. **Constraints and orientation:** Set only the constraints that belong to the element—base/top levels, offsets, work plane, host, slope, rotation, facing/hand, curve direction, or connectivity. Do not rely on defaults without checking their effect.
5. **Dependencies and placement:** Establish prerequisite datums, hosts, supports, or systems first. Make a small, coherent operation and preserve existing model conventions.
6. **Read back and inspect:** Query actual type, location, level, host, constraints, orientation, and geometry as relevant. Check the views that resolve the question; a successful command is not proof of correct geometry.
7. **Resolve or stop:** Correct a supported mismatch, disclose an unverified property, or stop and ask when a critical reference or decision is ambiguous. Do not silently guess or disguise uncertainty with coordinates.

Not every element uses every check. A level has an elevation but no host; a hosted family may need hand/facing and sill height; a duct route needs system/connectors and slope; annotation needs view and reference intent. Apply the checks that govern the element's actual Revit behavior.

## Shared placement and verification

Use the decision loop above across categories:

- **Location is not always physical geometry.** Revit may locate an element by a centerline, core face, wall location line, insertion point, work plane, sketch edge, or analytical line. Confirm what the dimension references and account for thickness, justification, and offsets.
- **Placement and orientation are separate.** Depending on the category, verify facing/hand, rotation, curve direction, slope, normal, framing direction, connector direction, or orientation in a host. Do not silently reverse coordinates to compensate for a wrong orientation.
- **Check the relationship as well as the object.** Confirm relevant host, level, support, join/cut, system, boundary, phase, or adjacent clearance. Check type and instance properties separately.
- **Use views that prove the result.** Plans resolve horizontal layout; sections/elevations resolve height and vertical constraints; 3D or element geometry helps with spatial relationships. Use more than one view when one cannot establish the controlling dimensions or orientation.
- **Be explicit about MCP limits.** Inspect the current tool schema and read-only options before calling. If a tool defaults a type, level, or offset, verify the resolved value afterward. When a required state cannot be set or queried by an available tool, say so and use a narrowly scoped supported alternative only when authorized.

## Datums and coordinates

### Levels and grids

- Read elevations, names, grid labels, spacing, extents, and dimension chains from the project and source drawings. Reuse matching datums; do not create duplicates to make placement easier.
- Establish the drawing-to-model axis mapping and units before deriving coordinates. Verify at least one independent dimension chain against the model.
- Check grid/level extent and view visibility separately from their position. A visually hidden datum is not evidence that it is absent.
- Create or move datums only from explicit information or user direction; record derived values and unresolved conflicts.

### Project and shared coordinates

- Distinguish internal origin, project base point, survey point, project north, and true north. Do not infer a real-world coordinate transform from a drawing's page orientation.
- Before linking, acquiring, or publishing coordinates, inspect the existing coordinate relationship and identify which model is authoritative. Treat coordinate changes as consequential project changes, not a placement shortcut.
- Verify model-to-link alignment using known control points or dimensions after any authorized operation.

Autodesk distinguishes the project base point from the survey point and documents shared-coordinate workflows; use those concepts rather than treating the points as interchangeable.

## Element and type selection

- Prefer the intended native category and an existing appropriate type. Compare function, dimensions, compound layers, material intent, host behavior, structural/architectural role, and relevant type parameters.
- Distinguish system families (such as walls, floors, and roofs) from loadable component families (such as many doors, windows, and fixtures). Do not use generic or in-place geometry to imitate a schedulable or host-aware object without a clear reason.
- Do not silently edit a shared type to fit one instance. Prefer a suitable existing type, or duplicate/modify only with authorization and a clearly scoped reason.
- State a material or dimensional substitution when the exact requested type is unavailable. Do not claim construction equivalence based only on a similar name.

## Walls and partitions

- Decide whether the wall is architectural, structural, curtain, or another intended category before placement. Confirm type, total thickness/layers, function, and whether it is expected to host openings or bound rooms.
- Resolve whether plan dimensions refer to centerline, core face, finish face, or another reference. Select the corresponding wall location line and account for its offset; changing type does not necessarily move the wall reference line.
- Set base constraint, base offset, top constraint or unconnected height, and top offset from sections/elevations. Do not use an arbitrary height when the design gives a level or datum.
- Check joins, disallowed joins, wall orientation, and intersections only where they affect the intended geometry. Avoid moving neighboring walls just to make joins look clean without evidence.
- Verify plan alignment and thickness, then inspect vertical extent and openings in section/elevation. Check the resulting wall geometry and constraints, not only its drawn centerline.

Autodesk documents the wall location line and base/top constraints as instance properties. Treat them as modeling controls, not cosmetic settings.

## Floors, slabs, and roofs

- Determine the correct category and type: architectural finish floor, structural slab, roof, ceiling, or another element. Confirm level, thickness/build-up, bearing/support intent, openings, and whether slope is required.
- Build the boundary from dimensioned edges and references. Check that the sketch closes and represents the intended boundary; account for wall faces and avoid double-counting thickness.
- Apply slope using the method that matches the design evidence (such as slope-defining edges or an explicit slope arrow). Do not infer slope direction from an ambiguous plan symbol.
- Verify boundary, holes, top/bottom elevations, slope, and edge relationship to supports in plan and section. A closed sketch alone does not establish correct bearing or vertical coordination.
- Use roof-specific behavior when the element is a roof; do not substitute a floor merely because a generic boundary tool is available.

Autodesk's floor guidance covers sketch boundaries, sloped floors, and editing a floor sketch; use current tool support to decide whether that workflow can be represented safely through MCP.

## Structural elements

### Columns and walls

- Use structural categories and structural types for load-bearing elements; distinguish them from architectural columns or walls when both exist.
- Align supports to documented grids, bearing points, and levels. Check base/top constraints, offsets, height, rotation, and section orientation where supported.
- Verify actual extents and bearing/alignment in plan and elevation/3D. A correct insertion point does not prove that the physical section or analytical intent is aligned.

### Beams and framing

- Determine framing direction, span, support locations, level, and the intended reference line from structural plans, sections, and schedules.
- Check level/offset, end conditions, justification, rotation, and connectivity. Revit beam physical geometry may be justified relative to its location line; do not assume the line is the beam center.
- Verify both ends and the physical section against supports and clearances in plan, section, and 3D as needed.

### Foundations

- Resolve the supported element, bearing location, foundation type, level, and dimensions from structural information. Do not infer footing sizes from a symbol unless a schedule or detail supports it.
- Place and verify supports in relation to columns/walls and levels; check overlap, alignment, offsets, and intended support contact.

Autodesk's beam properties document work plane, level offsets, and geometry justification. The applicable MCP tools and parameter names vary; inspect live schemas rather than assuming these controls are exposed.

## Doors, windows, and other hosted components

- Confirm the host category and face, family/type, opening dimensions, placement level, and any sill/head or instance offset from schedules, elevations, and details.
- Resolve horizontal position from an explicit dimension chain, grid, face, or adjacent reference. Check the actual host and both sides of the opening; do not infer correct placement from a family symbol alone.
- Verify orientation independently from location: facing/hand, hinge/swing, flip state, and any family-specific rotation. Use plan symbols for swing and vertical views for sill/head relationships.
- Check that the host cut, frame/rough opening, and surrounding wall/floor remain as intended. A host association alone does not prove correct location, orientation, or opening dimensions.
- If the available placement tool cannot set or report a required family state, surface that limitation instead of pretending it was verified.

This is the category-specific application of the shared placement method, not a separate workflow.

## Stairs, railings, rooms, and spaces

- **Stairs and circulation:** Resolve level-to-level height, run direction, landings, width, headroom, and adjacent openings from plans and sections. Verify rise/run and clearances in section; do not validate from plan alone.
- **Railings:** Identify the hosted path or boundary, height, termination, and stair/landing relationship. Check continuity and clearances in plan and 3D.
- **Rooms:** Confirm phase, level, enclosure, room-bounding elements, upper/lower limits, and room separation lines. Verify room boundaries and area rather than assuming visible walls create the intended room.
- **Spaces:** Confirm the intended MEP phase/level and spatial enclosure, then verify the space volume and relationship to room-bounding geometry. Do not use a room as a substitute for an MEP space.

Rooms are phase-specific in Revit; room boundaries and reported area depend on the elements bounding the room in that phase.

## MEP elements and systems

- Establish the intended system, service zone, equipment/terminal endpoints, level, and required access/clearance before routing. Coordinate with structure, openings, and ceilings.
- Select appropriate system type, size, elevation/slope, and connectors. For connected elements, verify connector compatibility and connectivity; visual intersection alone is not proof of a connected system.
- Check route continuity, slope where required, fittings, clashes, and access in plan/section/3D. Surface unsupported connection, sizing, or system assignment rather than treating a geometrically placed segment as a complete system.

## Views, annotation, schedules, and sheets

- Create documentation after the relevant model geometry and datums are stable, unless the requested task is specifically documentation.
- Dimension to the intended reference (face, centerline, grid, level, or opening datum) and verify that the annotation communicates design intent without masking conflicts.
- Check view range, phase, scale, crop, visibility, and template effects before diagnosing a missing element.
- Verify schedule fields, filters, and values against model elements. For sheets, check view placement, titleblock, numbering, and legibility.

## References and authority

Use sources according to what they establish:

1. **Project instructions and coordinated design evidence** decide what this project intends.
2. **Autodesk Revit Help** establishes Revit element behavior and UI properties; it does not determine project-specific dimensions or design intent.
3. **Live Revit MCP schemas and results** establish what this connection can actually set and verify; tool support may differ from the full Revit UI/API.
4. **BIMForum LOD Specification** helps communicate expected element geometry/reliability when a project uses it. It does not prescribe the modeling sequence or replace project requirements.
5. **ISO 19650** informs broader information-management and exchange context. It is not a Revit authoring manual.
6. **Practitioner articles** can suggest reliable habits, but should not override project requirements or documented Revit behavior.

### Selected references

- [Autodesk: About the Different Kinds of Families](https://help.autodesk.com/cloudhelp/2026/ENU/Revit-Model/files/GUID-403FFEAE-BFF6-464D-BAC2-85BF3DAB3BA2.htm)
- [Autodesk: Wall Instance Properties](https://help.autodesk.com/cloudhelp/2026/ENU/RevitLT-ArchDes/files/GUID-ED2045E5-90BF-418F-AAD6-3BB1544F34F5.htm)
- [Autodesk: Floors](https://help.autodesk.com/cloudhelp/2026/ENU/Revit-ArchDesign/files/GUID-8099AC26-F02D-4C9A-9209-AAD95A10D119.htm)
- [Autodesk: Beam Instance Properties](https://help.autodesk.com/cloudhelp/2027/ENU/RevitLT-StructEng/files/GUID-89D4AB0D-4D2E-4391-802E-F8AF478637FC.htm)
- [Autodesk: Doors](https://help.autodesk.com/cloudhelp/2026/ENU/RevitLT-ArchDes/files/GUID-05A0DA70-E276-4944-ACCA-5702DC8B9DCA.htm)
- [Autodesk: Project Base Point and Survey Point](https://help.autodesk.com/cloudhelp/2026/ENU/Revit-Model/files/GUID-68611F67-ED48-4659-9C3B-59C5024CE5F2.htm)
- [Autodesk: About Phase-Specific Rooms and Boundaries](https://help.autodesk.com/cloudhelp/2026/ENU/Revit-ArchDesign/files/GUID-2D1748B4-D94B-4445-BF90-6C2FDFB4B86E.htm)
- [BIMForum: Level of Development Specification](https://bimforum.org/resource/lod-level-of-development-lod-specification/)
- [ISO 19650-1: Concepts and Principles](https://www.iso.org/standard/68078.html)
- [Autodesk University: Increase the Reliability of Your Revit Model with Better Modeling Habits](https://www.autodesk.com/autodesk-university/article/Increase-Reliability-Your-Revit-Model-Better-Modeling-Habits-2019)
- [SDG-XS: Revit Family Creator companion skill](https://github.com/sdg-xs/revitxgpt-family-creator-skill) for missing loadable families. It is a Dynamo family-authoring workflow, not a source of project dimensions or design intent.
