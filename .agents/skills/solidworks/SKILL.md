---
name: solidworks
description: Create, edit, verify and export native SOLIDWORKS parts, assemblies, drawings and Visualize renders on Windows by driving the installed application through typed API jobs (the bundled SwKit helpers) and its native UI. Use for SOLIDWORKS modeling, parametric and configurable models, assemblies and mates, drawings, STEP/STL/PDF exports, Pack and Go or project relocation, automation recovery and photorealistic rendering; not for substituting meshes, screenshots or neutral files for required native CAD files or ray-traced renders.
---

# Work in SOLIDWORKS

Produce the requested editable CAD result and evidence that the saved files meet the source requirements. Work from the user's specification, original drawings and supplied native files. Use an existing work map when provided; this skill also works with an ordinary task brief and local files. Submission remains governed by the user's authorization and any requested review.

## Quick start

1. **Probe** the running session, read-only: installation, version and open documents. Use the bounded probe job (`scripts/jobs/probe-session.ps1` through `scripts/invoke-solidworks-job.ps1`; the command is in [automation.md](references/automation.md#bounded-jobs)). `scripts/probe-solidworks.ps1` gives the same answer without a deadline when SOLIDWORKS is known to be idle.
2. **Write** one stage of work as a C# job body against `scripts/lib/SwKit.cs`. Start from the skeleton and recipes in [cookbook.md](references/cookbook.md). Before writing raw API, search [swkit-api.md](references/swkit-api.md), the generated index of every kit helper (sketches, 3D sketches, DXF import, surfaces, features, top-down parts, assemblies, drawings, BOMs, exports). Look up any raw call offline with `scripts/api-lookup.ps1 -Type IFeatureManager -Member FeatureCut4`, or `-Enum swEndConditions_e`, or `-Search Rollback`.
3. **Run** it with one command. This compiles the kit and body offline first (exit 3 on a C# error, nothing touches SOLIDWORKS), then runs the job bounded and prints `{Stage, Outcome, Ok, Error, Result, Log, LastSteps, RunDirectory, Memory}`:
   `powershell.exe -NoProfile -STA -File "<skill>/scripts/sw-job.ps1" -BodyPath "D:/work/stage1.cs" -ArgsPath "D:/work/stage1-args.json" -TimeoutSeconds 180`.
   Exit 0 means the job returned Ok, 1 that it threw (`Error` names the step and `At` the body line), and 2 a timeout or unknown outcome: inspect SOLIDWORKS before any new call, starting with `scripts/list-dialogs.ps1`; `LastSteps` names the call that did not return. `Memory.Advice` says when the session needs a restart. The pieces can also be run separately (`compile-check.ps1`, `invoke-solidworks-job.ps1` with `jobs/run-csharp-job.ps1`; see [automation.md](references/automation.md#c-jobs-with-swkit)).
4. **Verify** the saved result against the source, then save, close and reopen ([verification-recovery.md](references/verification-recovery.md)).

On a new machine or SOLIDWORKS version, run all three smoke tests once before real work, through `sw-job.ps1` with an `outDir` in a scratch folder:

- `scripts/examples/smoke-tray.cs` — shelled part with configurations, edits and an assembly.
- `scripts/examples/smoke-features.cs` — multibody part, interior walls, two-sided cuts, multi-slot sketch, concentric mate and view capture; args `{"outDir", "wallMm": 2.5, "count": 2, "flag": true}`.
- `scripts/examples/smoke-topdown.cs` — a part built in the context of an assembly (virtual part, in-context sketch and extrude, saved to its own file); args `{"outDir"}`.

All three build, check and close their documents. `tests/solidworks-helper/run-kit-offline.ps1` checks the tooling without a session.

## Find the right reference

| When you need to                                                                          | Read                                                                     |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Connect, run bounded jobs, write C# jobs, own a session, change preferences               | [automation.md](references/automation.md)                                |
| Copy working code for a task                                                              | [cookbook.md](references/cookbook.md)                                    |
| Find a kit helper and its signature (generated from `SwKit.cs`, never stale)              | [swkit-api.md](references/swkit-api.md)                                  |
| Edit an existing model: rollback, reorder, sketch edits, definitions, configuration traps | [cookbook.md](references/cookbook.md#edit-an-existing-model)             |
| Look up arguments, selection marks, enums or return values of a call                      | [api-quick-reference.md](references/api-quick-reference.md)              |
| Draw sketches, dimensions and relations; 3D sketches, DXF/DWG import, blocks              | [sketches.md](references/sketches.md)                                    |
| Create or edit features, bodies or materials                                              | [features.md](references/features.md)                                    |
| Drive a model by parameters or build a family of variants                                 | [parameters-configurations.md](references/parameters-configurations.md)  |
| Assemble, mate, pattern components, explode, test motion, check clearances                | [assemblies.md](references/assemblies.md)                                |
| Build parts in the assembly (top-down, in context, layout sketches), mirror components    | [assemblies.md](references/assemblies.md#top-down-parts-through-the-api) |
| Make drawings: templates, views, sections, dimensions, title block, BOMs and balloons     | [drawings.md](references/drawings.md)                                    |
| Save, export STEP/STL, Pack and Go, relocate a project                                    | [files-exports.md](references/files-exports.md)                          |
| Verify results, run interference, recover from a stall or crash                           | [verification-recovery.md](references/verification-recovery.md)          |
| Render photorealistic images in SOLIDWORKS Visualize                                      | [visualize.md](references/visualize.md)                                  |

## Rules that prevent most failures

1. The API takes metres and radians, whatever the document displays. SwKit takes millimetres and converts at its boundary.
2. A failed call usually returns null or false instead of throwing. Check every return, and check `GetErrorCode2` on every new feature.
3. Find planes, faces and edges by type and position, never by display name or index. Find them again after each feature and after a new document's first save, and name every feature you create.
4. Read job arguments with `Cad.ArgDouble`/`ArgInt`/`ArgBool`/`ArgString`, never direct casts (integers arrive as Int32). Map model points into each sketch through `ModelToSketchTransform`. Create entities with `AddToDB` (slots also with inference off), and add dimensions with "Input dimension value" switched off so no modal box blocks the call. Confirm each dimension comes back driving.
5. Keep intent editable: one global variable per design quantity, equations naming the exact dimension owner, and variants as configuration-specific values rather than copies.
6. Do one stage per job, with the job and its input persisted and a deadline set. After a stall or timeout, inspect the application before any new call, and never resend blindly.
7. Verify against the source specification, not against the script's own constants. Check every required configuration, including its body count and whether features you added are suppressed there: a configuration can silently suppress new features.
8. Save, close and reopen before claiming success. Open packaged or relocated copies with no same-named originals loaded, and check the resolved paths.
9. Touch only documents the job created or opened, never discard others' unsaved work, and restore every preference you change.
10. When the kit lacks a call, get the exact signature and enum values with `scripts/api-lookup.ps1` (read the official help page for remarks), write it raw through `cad.Doc`/`cad.App`, and let the compile gate check it before anything runs.
11. Some calls report success and do nothing. Observed on 2025: `ISketchPoint.Select4` while a part is edited in context, `IBody2.SetMaterialProperty`, `SkippedItemArray` set before a component pattern is created, `MirrorComponents3`'s return array, a knit with "create solid" that leaves a closed surface. Read the outcome back (selection count, mass, the feature definition, files on disk, body type) instead of trusting the return value.
12. Watch `Memory` in every job result. After many heavy documents SOLIDWORKS can hold 15-20 GB and then warns before every command; save, close all documents, run a job that calls `cad.App.ExitApp()`, and relaunch ([verification-recovery.md](references/verification-recovery.md#long-sessions)).
13. When a native feature fails or comes out wrong, suspect the model before the API: replay the same call on a reference model that is known to work (a supplied finished file, a tutorial result) and compare. A guide-curve sweep was once written off as an API fault and replaced by a loft; the real causes were a horizontal relation on the profile, the wrong path and the wrong twist option, and a reviewer rejected the substitute.

## Establish the job

Identify required parts, assemblies, configurations, drawings, exports and dependent files. Inspect archive contents for embedded briefs as well as CAD components. Inspect the source figures at readable scale, including sections and small dimension symbols. Record the source pages and original file hashes. Determine units, dimensions, fits, tolerances and any required construction method. Resolve missing or conflicting requirements from authorized sources; do not turn a guessed measurement into a driving dimension.

Distinguish a specification that permits a chosen modeling method from an exercise that requires a feature sequence or tutorial. When walkthrough videos are supplied alongside drawings or transcripts, inspect the actual video steps for feature order, wall directions, hidden reference geometry and UI-only settings that summaries omit. A correct-looking result does not establish that the required method was used. Keep original files unchanged, make named working copies and retain failed attempts before replacing them. Store real work and traces privately when publishing reusable automation.

## Use the actual application

Read [automation.md](references/automation.md) for session discovery, installed typed interop and automation boundaries. Verify the actual running version, license readiness and working document identity. Prefer supported native APIs for precise geometry; use an available native computer-use skill for UI operations and visual inspection. Only one worker controls a SOLIDWORKS session at a time. Other workers may research sources or derive independent criteria offline.

Before a material operation, record its input identity, intended result and start time. After it returns, inspect the actual outcome and record the end/result. Use the bounded job launcher in [automation.md](references/automation.md), or an equivalent controller, to preserve the exact script and input and impose an actual deadline. A timeout, disappeared dialog or notification sound is not a successful calculation. Do not repeat a nonreturning call without diagnosis; follow [verification-recovery.md](references/verification-recovery.md).

## Model and document

Keep design intent editable: source dimensions and meaningful geometric relations, appropriate native feature types and deliberate component placement. Prefer fully defined construction sketches when practical; always satisfy an explicit fully defined requirement. Report remaining freedom instead of concealing it with indiscriminate fixed relations. Sketch, feature and assembly guidance is in [sketches.md](references/sketches.md), [features.md](references/features.md) and [assemblies.md](references/assemblies.md).

When a requirement varies between builds (clearance, offset, size), make it one configuration-specific global variable that drives every dependent feature and placement, as described in [parameters-configurations.md](references/parameters-configurations.md). Verify and export every configuration rather than editing copies.

Read [drawings.md](references/drawings.md) and [files-exports.md](references/files-exports.md) when drawings or portable packages are required. Native views, associated dimensions, sections and file dependencies are part of the result. Screenshots, neutral exports and a prose dimension list supplement required native files; they do not replace them.

Read [visualize.md](references/visualize.md) when photorealistic renders, appearances or decals in SOLIDWORKS Visualize are required. Verify active GPU/engine throughput, transparent-vessel geometry clearances, decal readability and actual output dimensions/DPI rather than substituting SOLIDWORKS viewport screenshots.

## Verify and deliver

Read [verification-recovery.md](references/verification-recovery.md). Check source-critical geometry, sketch state, feature errors, bodies/components, references and warning flags in the target application. Compare with the original specification, not only with constants from the generating script. Where independent review is warranted, derive its acceptance criteria from sources before inspecting the candidate.

Save, close and reopen the actual candidate files. Preserve full native quality and record exact output hashes. Test portable references from a separate extraction with no identically named candidate documents already open. Recheck only what an actual change or unresolved concern affects; an inspection helper must not silently run expensive assembly calculations on every open.

Provide a short review package with native files, required exports, readable previews, observed checks and limitations. Keep construction, technical verification, human approval, delivery and external acceptance distinct. An unresolved warning or missing required source remains visible. Restore temporary preferences, close only documents owned by this job after handling unsaved work, and release the session to the next worker.
