# Changelog

One version number covers the whole repository: the schemas and the Text-to-Structure Design Challenge dataset. Each version is a release tag.

## v0.57 (2026-12-31)

Challenge:

- M6 now allows a different alloy when the manufacturing method needs one: same base metal, with published typical yield strength and modulus of at least 90% of the case values. The analysis and the leaderboard still use the case values, and the design must also meet M1 and M2 with the chosen alloy's published values where those are lower.
- Submissions are accepted through the issue form only, not by pull request.
- Fastener holes: tap-drill diameter is now preferred for threaded holes, and anything up to the nominal diameter is accepted. Close-fit clearance holes are also accepted.
- First verified entries on the leaderboard: A15, A36, A65, A66 and A67.
- No change to the case geometry, loads, limits or material values. Results from v0.56 remain comparable.

## v0.56 (2026-12-30)

Challenge:

- Added the missing mounting surfaces as obstacles: the structure side of A15, A20, A39, A44 and A68, the component side of A68, and both sides of A29 and A46, which had no obstacles before. Designs that enter the new keep-outs no longer pass M4.
- M4 now also forbids material in the space directly behind a mounting slab, within its outline. A slab marks where a mating surface is, not how deep the part behind it goes.
- Each case folder has a `preview.png`, and the case table shows them.
- New extra credit: a fabrication quote, a fabricated part, or a tested part. These are shown as self-reported and are not ranked.
- Removed three duplicate solids from the A41 obstacles. The keep-out volume is unchanged.
- New requirement M8, Installable: at least 1.5 D of thread engagement, and access for fasteners and tools.
- Stress evaluation rule: stress within 0.15 × the hole diameter of a fixed hole face is excluded, with a maximum element size there.
- Fastener holes are modeled as plain cylinders: a normal-fit clearance hole, or the nominal fastener diameter for a threaded hole.
- Explained that a fastener location inside an obstacle (A55) is intended, so that the bracket conforms to a curved surface.

Schema (structures):

- Values that cannot be physical now fail validation, such as a zero `install_vector` or a negative mass. `fixed_fasteners` and `loading_interfaces` are required and cannot be empty.
- The specification now says which side of a fastener location the bracket is on for each `mount_type`, and that `"MAC"` does not define a curve.

## v0.55 (2026-12-30)

Challenge:

- Analysis convention: each supported component connects to its fastener holes through a load-distributing connection that adds no stiffness (RBE3 or equivalent), not a rigid connection. Results computed with a rigid connection are not comparable.
- Submissions must be STEP. Mesh files (STL, 3MF) are not accepted.
- The case table lists the same facts for every case, generated from the case files.

Schema (structures):

- Wording only: the items a bracket carries are now called components. No rule changed.

Repository:

- Removed the NASA logo.

## v0.54 (2026-12-29)

Schema (structures):

- Added the optional `schema_version` field, so a file can state which version of the format it follows.
- The schema address (`$id`) is now tied to the release tag.
- The specification lists the full set of commonly used material names again.

Challenge:

- Case files are renamed from `schema_v0_53.json` to `problem.json`, and each carries `schema_version`.
- Added a Question issue form.

## v0.53 (2026-12-29)

Repository:

- The repository is now laid out as the Text-to-Spaceship standards repository: `schemas/` for the formats and `challenges/text-to-structure/` for the design challenge.
- Licenses: Apache 2.0 for the schemas and documentation, CC0 1.0 for the challenge dataset.

Schema (structures), first public version:

- `optimization_criteria` is a single string, `minimize_mass` or `maximize_stiffness`. It was an object holding `natural_frequency` and `mass_limit (kg)`.
- The frequency floor and the mass ceiling are in `design_constraints`, as `min_natural_frequency (Hz)` and `max_mass (kg)`. `design_constraints` is closed: an unknown key fails validation.
- `maximize_stiffness` requires `max_mass (kg)`.
- `safety_factor` defaults to 1.5 (was 2.0). `manufacturing_method` defaults to `any` (was `CNC`).
- `environmental_conditions` was removed. It was never used.

Challenge:

- Each case names its `obstacles.step` under `geometry.obstacles` and carries its material properties in the `material` block.
- The A41 and A59 obstacle files are now in millimetres, like every other case. The geometry is unchanged.

## v0.52 (2026-12-29)

- First public release of the Text-to-Structure Design Challenge: 18 bracket design cases.
