# Features, bodies and materials

Read when creating or editing features (extrude, cut, shell, fillet, chamfer, patterns, lofts, multibody operations) or assigning materials. Working code: [cookbook.md](cookbook.md). Call details: [api-quick-reference.md](api-quick-reference.md).

## Checklist

- Check every creation result for null and `GetErrorCode2`, then name the feature (`Cad.Checked`). A returned feature is not proof of the intended geometry.
- After each consequential feature, verify direction, end condition and the material actually added or removed (volume change, extents, sections).
- Find faces and edges again by geometry after every feature; handles, names and indices go stale.
- Check body count and body validity (`IBody2.Check3`) as well as feature errors.
- Prefer one coherent native feature (Shell, Fill Pattern, pattern) over many hand-built pieces when it expresses the design intent.

## Creating and editing features

Create the required native features and preserve source-required construction order. When modifying a supplied model, inspect existing features, references and configurations before choosing what to edit. If an exercise requires editing the original extrusion or changing a sketch plane, adding a visually equivalent replacement feature can violate the method requirement.

Validate selections, start/end conditions, direction and actual material removed after each consequential feature. A through-all cut may pierce an opposite wall that the source section leaves intact. Blind depth, D-shaped openings, tangent blends and chamfers must be checked in useful sections or measured geometry. Feature or face names can change after edits; reacquire references rather than relying on stale object handles or assumed face indices.

`FeatureCut4`'s second argument flips the side to cut (removing everything outside the profile); the third reverses the direction. `FeatureCut4` toward a side with no material returns null and changes nothing. Retrying the opposite direction is acceptable only with a check of the material actually removed, such as volume or a probe point, because a cut in the unintended direction also succeeds wherever material exists. An offset `InsertRefPlane` with the flip option (256) places the plane on the opposite side of its reference. Read the plane's actual position back before sketching on it or driving its offset from an equation. On reference planes whose normal sign is not obvious (a plane through a line, perpendicular to an edge, at an angle), use `ExtrudeToward(sketch, name, depth, pointMm)`: it extrudes toward a model point and flips once if the solid does not reach it.

Locate a face using its actual trimmed boundaries and component transform. The origin of an underlying cylindrical surface can lie outside the bounded face; it does not establish a hole's height, flange location or assembly orientation.

## Feature order when editing a model

A feature only merges with, or is cut by, what exists at its position in the tree. A boss that should hang from a wall added later (for example a magnet boss moved onto a new partition) rebuilds as a separate body. Seat or pocket cuts that come before a newly patterned support never reach it, so a panel pad then clashes with the bare support. Insert new supporting geometry earlier with `cad.RollBackBefore(...)`, or move the dependent feature with `cad.MoveBefore(...)`. Then check the body count in every configuration. A merged face, such as a raised strip coplanar with an existing open face, kept the Shell's open-face reference in SOLIDWORKS 2025. Still check the Shell's error code after inserting anything before it.

## Bodies, validity and identity

Check body count and native body validity as well as the feature tree's errors/suppressions. Fillet/chamfer success may depend on feature order; use a justified sequence, preserve failed attempts and inspect the resulting surfaces. A saved file with no feature error can still contain the wrong geometry.

`IFeature.GetTypeName2` can return `ICE` for both later boss-extrudes and cut-extrudes. Classify a feature by its definition interface or its observed material change, not by the type name alone. Solid-body names are not stable either: a later upstream edit can rename a body after its final feature even after you named it. Reidentify bodies by geometry, such as bounds, before per-body exports or checks.

COM handles to features, faces, edges and bodies can disconnect (`RPC_E_DISCONNECTED`, 0x80010108) after the first `SaveAs` of a new document and after exports. The document handle itself stayed valid. Read names and other values you need before saving, and look entities up again afterwards. Do not reuse plane or body handles across a save.

## Shells, perforation fields and patterns

For constant-wall enclosures, one native `Shell` is more robust and editable than separate cavity and plate features. Use `IModelDoc2.InsertFeatureShell` with the open faces preselected. It returns nothing, so take the last feature, check its type and error code, and drive its thickness dimension from the wall parameter. Shell walls end in the plane of each removed face. On a wall inclined at angle θ to that plane, the opening's inner edge is offset by `T / sin θ` (`T·√2` at 45°). Size mating panels and their clearances from the measured inner edge, not from the outer profile line.

For perforation fields, the native Fill Pattern works through `CreateDefinition(swFmFillPattern)` → `IFillPatternFeatureData` → `CreateFeature`. Select the seed feature (mark 4), a straight model edge as the direction (mark 1) and the boundary sketch (mark 16384) together. Then set the complete definition, not only the layout type. A seed placed at the boundary's centroid sat exactly on a grid position; verify against neighboring instances if you place it elsewhere. Driving the pitch dimension of the fill feature from a parameter keeps the field editable. The same boundary, seed position, direction edge and pitch in two parts produced coincident hole grids. Verify that kind of alignment by comparing unique hole-axis positions in both parts; counting cylindrical faces can overstate the holes. Use a blind seed depth when bosses or ribs sit behind the perforated wall.

## Lofts and surfaces

For lofts, inspect profile order and connector correspondence. `ILoftFeatureData.PickPoints` contains connector chains, each containing native `MathPoint` objects; read their `ArrayData` instead of treating the outer array as one numeric point per profile. Preserve already-correct connectors. At a tangent join, check the direction and body validity: an apparently smooth, error-free feature can double back into its neighbor. Diagnose returned fault codes and affected faces before changing the tangent direction; do not assume a universal reverse setting. For complex surfacing, prefer robust native paths (`Surface-Sweep` with pierced profile endpoints and guide curves, `Surface-Fill` with `G1` tangent boundaries, `Surface-Knit` with `Create Solid`) over crash-prone legacy raw loft/net-blend API calls; when a single 3D sketch holds multiple closed and open loops for a loft, select them through `SelectionManager` contour groups or native UI selection.

A half-model surfacing sequence that works through the kit (computer mouse: `LoftSurfaceGuided`, `SurfaceExtrude`, `FillSurface`, `MirrorBodies`, `PlanarSurface`, `Knit`):

- Side surface: `LoftSurfaceGuided` with open arcs as profiles (two arcs sharing one sketch are passed as separate segment groups, as the SelectionManager does), the bottom-edge sketch and the projected parting-line curve as guides, and `swTangencyNormalToProfile` at both ends so the mirrored halves meet without a crease. Every profile end needs a pierce or coincident relation to its guide.
- Top surface: a crown sketch on the mirror plane, extruded as a helper surface AWAY from the half being built, then `FillSurface` with Tangent on the helper's edge and Contact on the side surface's edge (pick surface edges, not the sketches behind them).
- Mirror the surface bodies, close the bottom with `PlanarSurface` over the two bottom edges, and `Knit` with create solid. Without Gap Control the knit of such a set stays a closed surface body (no open edges, no faults) and the solid is silently not made; the kit retries with Gap Control. Confirm one solid body, zero faults and a plausible volume.

## Multibody workflows

In multibody modeling and split-to-assembly workflows (`Save Bodies`), keep an explicit copy of any tool body (`Body-Move/Copy`) before `Combine (Subtract)` consumes it, and order `Shell` deliberately relative to embossed or recessed surface features so interior walls stay clean.

## Feature calls that misbehave through the API (2025)

- `CreateFillet` adds a radius dimension to every fillet: delete the extras and use equal relations.
- `Thicken` with both sides applies the thickness to EACH side.
- `CombineBodies` with direct arguments returned null for intersect; the kit falls back to selection marks 1 and 2.
- `PreTrimSurface`/`PostTrimSurface` returned null for every selection variant: thicken and combine (intersect) instead.
- `InsertLoftRefSurface2` between a closed planar sketch and a closed projected 3D curve creates nothing. Projected curves select as `REFCURVE`.
- Sweep with guide curves works through the API (`SweepWithGuides`: profile mark 1, path mark 4, guides mark 2, selected as features, sketch segments or edges), but only when the model is right. SOLIDWORKS re-solves the profile sketch at every station, so the guides shape the body only through the profile's relations: pierce (or coincident) from profile points to each guide and to the path, and nothing that pins the profile's size or attitude. A diameter dimension, or a horizontal relation on a base line that must tilt, makes the sweep fail or come out as a straight shape between the ends. With a path and two guides that rise and tilt, pass `swTwistControlFollowFirstSecondGuideCurves`; the default Follow Path fails there. For a one-sided shape (finger grooves on one side of a grip) put the path on the far edge and the guide on the near edge, with the circle held between them by its centre line and two coincident relations. Check the body against a point of a guide away from the profile, not against the end extents. Do not substitute a loft for a sweep the task asks for.
- `InsertMoveCopyBody2`'s rotation argument for Z was stored as a rotation about X: `CopyBodyRotated` reads the definition back and corrects it.
- Save Bodies needs a typed `Body2[]` (an `object[]` returns null and leaves an empty untitled assembly), skips hidden bodies silently and asks a units question once per body (`SaveBodies` answers it). The saved parts carry no features, only the stock body, so part-level work (shell, materials) happens in them.
- Renaming a body to a name still held by a consumed body fails silently: use a new name.
- `HoleWizard5` with several `SelectByRay` picks creates the hole at the first point only: `HoleWizardAt` adds the rest to the placement sketch. ISO 10642 is `swStandardISOSocketCTSKFlatHead`, ISO 7046 `swStandardISOCTSKFlatHead`; ISO tapped sizes are written like `M5x0.8`.
- Up To Next from a plate face can run on through the next component in an assembly: use Blind with the plate thickness.

## Materials and mass

For material assignment, distinguish the database path supplied to `SetMaterialPropertyName2` from the database name returned by `GetMaterialPropertyName2`; the latter may omit `.sldmat`. Resolve the name to a unique intended installed database and retain its path/hash. Verify the actual material, density, mass and override state separately from visual appearance. When assigning body-level materials (`IBody2.SetMaterialProperty`), do not suppress exceptions or assume a visual color override (`MaterialPropertyValues2`) persisted a material; read `GetMaterialPropertyName` back on each body after saving and reopening. On SOLIDWORKS 2025 `SetMaterialProperty` returned 1 (no error) and changed nothing: the mass stayed at the part material's value. For a vessel and its liquid as two bodies of one part, the part keeps one material and the liquid body gets its own appearance; state that in the drawing notes, or save the liquid as its own part when its mass or material must be right. `SetMaterial` assigns and reads back the part material. A returned naming difference alone does not justify reconstructing correct geometry.

When a small cut fails a volume comparison, establish the calculation accuracy before changing correct geometry or widening the tolerance. Compare both source and result using `IMassProperty2` at the appropriate accuracy with explicit units and recalculation results. Coarse body mass properties can obscure small removed volumes. Preserve the failed comparison and distinguish calculation error from a geometric discrepancy.
