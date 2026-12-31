# Text-to-Structure Design Challenge

An open benchmark of spacecraft bracket design problems, for **Super Intelligence (SI) systems and human designers alike**.

The cases are real NASA bracket applications from Evolved Structures, NASA Goddard Space Flight Center's work on generatively designed structures. They are not artificial problems built to stress optimization algorithms. Each case defines the bracket's interfaces, the components it carries, the volumes it must stay out of, the loads and stiffness it must meet, and how designs are ranked.

**Meet the requirements, then maximize performance.** Each case ranks designs on one metric, set by its objective: lowest mass, or highest first natural frequency within the mass limit.

**This is the first set.** These 18 cases are simpler applications from a database of more than 70. Later releases will add more, including more complex interfaces and applications with thermal conductance constraints.

**Open ended:** no deadline, no prizes, no winners. Verified results go on a per-case leaderboard.

---

## How it works

1. **Pick a case** from the [case table](#the-cases) and download its folder from `cases/`.
2. **Design a bracket** with any method: generative design, SI CAD agent, topology optimization, manual CAD, or a mix.
3. **Check it** against the **Must have** requirements. Every one must pass.
4. **Submit** it through a GitHub issue (see [Submitting](#submitting)).
5. **We verify it** independently. Verified entries are added to the leaderboard.

---

## What's in each case folder

| File | What it is |
| :--- | :--- |
| `problem.json` | The full problem, in the [structures format](../../schemas/structures/structure.md): fixed fasteners, loading interfaces (the components the bracket carries, with their masses and centers of gravity), material, load factors (g), design constraints, and the optimization objective. See [Case file fields](#case-file-fields). |
| `obstacles.step` | Keep-out geometry, in millimetres and in the same coordinate frame as the JSON. See [Obstacles](#obstacles). |
| `preview.png` | A picture of the case: obstacles, fasteners with their install directions, and each component's center of gravity. For orientation only; the JSON and STEP files are the source of truth. |

The JSON is the source of truth and is meant to be read on its own. This README only explains it. If the two ever disagree, the JSON wins; please open an issue so we can fix the README.

---

## Requirements

Every case uses the same three tiers.

### Must have (pass/fail)

Miss any one of these and the design does not pass.

| # | Requirement |
| :--- | :--- |
| M1 | **Strength:** max von Mises × `design_constraints.safety_factor` < yield, for every load case (the factor is 1.5 in every case). Peak stress is read as set out in [Stress evaluation](#stress-evaluation). |
| M2 | **Frequency:** first natural frequency ≥ `design_constraints.min_natural_frequency (Hz)`, if the case has one. |
| M3 | **Mass:** mass ≤ `design_constraints.max_mass (kg)`, if the case has one. |
| M4 | **Keep-outs:** no material inside the obstacles in `obstacles.step`, or in the space directly behind a mounting slab (see [Obstacles](#obstacles)). |
| M5 | **Interfaces:** connects every fixed fastener and every loading-interface fastener in the JSON. |
| M6 | **Material:** analyze with the material values given in the JSON. If your manufacturing method needs a different alloy, name one of the same base metal with published typical yield strength and modulus of at least 90% of those values. For example, A6061-RAM2 for printed 6061-T6. The design must also meet M1 and M2 with that alloy's published typical values, if they are lower than the case values. |
| M7 | **Manufacturable:** can be built by the method you name (for example 3-axis milling, 5-axis milling, additive manufacturing, casting). |
| M8 | **Installable:** every fastener can be installed. A threaded hole has at least 1.5 D of full thread, where D is the nominal fastener diameter, measured from where the fastener enters the bracket material. A clearance hole has a flat seat for the fastener head or washer, and a straight path for the fastener and its tool that the bracket itself does not block. Any assembly order is allowed. |

### Goal (how passing designs are ranked)

Each case names one objective in `optimization_criteria`.

| Case objective | Better means |
| :--- | :--- |
| `minimize_mass` | Lighter |
| `maximize_stiffness` | Higher first natural frequency, still at or under the mass limit |

A frequency floor is a **floor, not a target**. In `minimize_mass` cases, exceeding it does not improve your rank.

### Extra credit (optional, shown on the leaderboard)

| Extra | What to show |
| :--- | :--- |
| Frequency margin | First mode ≥ 1.2 × the floor |
| Buckling | Buckling load factor ≥ 2 |
| Manufacturing plan | A short plan for how it would be built (setups, tooling, build orientation, supports) |
| Editable CAD | Native or parametric CAD source (for example a CAD part file, or a CadQuery or FeatureScript script), not just a STEP file |
| Fabrication quote | A dated quote for one part, in the case material, by the method you named, from a fabrication service or shop |
| Fabricated part | Photos of the built part, and its measured mass on a scale |
| Tested part | A test of the built part, for example a measured first natural frequency or a static proof load, with the setup described |

We verify the analysis, not hardware. The leaderboard marks a quote, a fabricated part or a test as self-reported, with your evidence. A quote is shown, not ranked, and naming a vendor is not an endorsement. A bench test cannot reproduce the analysis boundary conditions exactly, so its frequency is not expected to match.

---

## Setting up the analysis

So that results are comparable across entries, use these conventions.

- **Units:** millimetres, kilograms, and g for load factors, as named in the JSON keys. Every `obstacles.step` is in millimetres, in the same coordinate frame as the JSON.
- **Fixed interface:** the cylindrical faces of every `fixed_fasteners` hole are fixed in all degrees of freedom. The same boundary condition applies to the static and the modal analysis.
- **Fastener holes:** model every hole as a plain cylinder along the fastener axis: a close-fit or normal-fit clearance hole, or the tap-drill diameter for a threaded hole (preferred; anything up to the nominal fastener diameter is accepted). Do not model threads.
- **Supported loads:** each loading interface is a point mass `load_mass (kg)` at `load_location (mm)`, connected to the hole faces of its `load_fasteners` by a load-distributing connection that adds no stiffness: an **RBE3** in Nastran or OptiStruct, a distributing coupling in Abaqus or CalculiX, or a deformable remote point in Ansys. **Do not use a rigid connection** (RBE2, kinematic coupling, rigid remote point), which ties the fasteners together and artificially stiffens the bracket. The same connection applies to the static and the modal analysis.
- **Load cases:** three separate static load cases, one per axis. Case x applies each component mass × the x load factor along x, and likewise for y and z. M1 must pass in all three. A load case whose factor is 0 is skipped. The load factors also act on the bracket's own mass. Use g = 9.80665 m/s².
- **Modal analysis:** the same fixed hole faces and load connections, with the point masses included.
- **Mass:** all bracket material, including bosses and pads around fastener holes. The component masses and the fastener hardware are excluded.
- **Material properties:** use the values in each case's `material` block (modulus, Poisson's ratio, density, yield strength), so that every entry and the verification compute margins and frequencies the same way.

### Stress evaluation

The fixed hole faces are a stress singularity: the peak there keeps rising as the mesh is refined, so it is not a property of the design. For M1:

- Use second-order elements, no larger than 0.15 × the hole diameter at the fixed holes.
- Exclude stress within 0.15 × the hole diameter of a fixed hole face. At the largest allowed element size this is one element.
- All other stress counts, including at the loading-interface holes and at fillets. Report the highest value outside the excluded zones for each load case.

---

## Obstacles

- Every keep-out is an obstacle in `obstacles.step`, which the case JSON names under `geometry.obstacles`. This includes clear apertures and fields of view. Anything outside the obstacles is open design space.
- The obstacles also model the supported components and the surfaces the bracket mounts to. Where the real extent of a mounting surface is not known, it is a plain 10 mm slab behind the fasteners. Material may touch an obstacle but not enter it.
- Obstacles may not show the whole component or structure. A mounting slab marks where a mating surface is, not how deep the part behind it goes. Bracket material may not enter the space directly behind a slab, within its outline.
- Fastener locations sit at obstacle faces or slightly inside them. Where a location is inside an obstacle, build the fastener boss from that location, then cut it with the obstacle. The cut face is the mating face, so the bracket conforms to the surface it bolts to. A55 does this on a cylindrical component.

---

## Case file fields

Each `problem.json` follows the [Text-to-Structure problem format](../../schemas/structures/structure.md) and validates against its [JSON Schema](../../schemas/structures/schema.json). Notes specific to this challenge:

| Field | In this challenge |
| :--- | :--- |
| `schema_version` | The version of the format the file follows. |
| `bracket_id` | Case ID, matching the folder name. |
| `project_name`, `project_desc` | Intentionally blank. |
| `geometry.obstacles` | Names `obstacles.step` in every case. |
| `material` | A custom material with typical property values. Use these values in every analysis; see M6 for methods that need a different alloy. |
| `design_constraints` | The must-have limits for M1 to M3. `manufacturing_method` is `any` in every case: use any method you can name and justify (M7). |
| `optimization_criteria` | The Goal. |
| `additional_notes` | Background, not requirements. "Originally designed for CNC machining" records the design intent of the source part; it does not mean the part was built, and it is not a constraint. |

---

## The cases

Every case uses a safety factor of 1.5 on yield. A dash means the case has no frequency floor or no mass limit.

| Case | Objective | f₁ floor | Mass limit | Material | Components (total mass) | Load factors x / y / z (g) | Fixed fasteners | Preview |
| :--- | :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| [A10](cases/A10) | `minimize_mass` | 100 Hz | - | Al 6061-T6 | 1 (5 kg) | 3 / 0 / 0 | 4 | <a href="cases/A10/preview.png"><img src="cases/A10/preview.png" width="120" alt="Case A10"></a> |
| [A15](cases/A15) | `maximize_stiffness` | 100 Hz | 0.2 kg | Al 6061-T6 | 1 (1.35 kg) | 10 / 3 / 3 | 3 | <a href="cases/A15/preview.png"><img src="cases/A15/preview.png" width="120" alt="Case A15"></a> |
| [A19](cases/A19) | `minimize_mass` | - | - | Al 6061-T6 | 2 (24.1 kg) | 29 / 9 / -18 | 6 | <a href="cases/A19/preview.png"><img src="cases/A19/preview.png" width="120" alt="Case A19"></a> |
| [A20](cases/A20) | `minimize_mass` | 50 Hz | - | Al 6061-T6 | 1 (93.6 kg) | 17.5 / 17.5 / 17.5 | 8 | <a href="cases/A20/preview.png"><img src="cases/A20/preview.png" width="120" alt="Case A20"></a> |
| [A22](cases/A22) | `minimize_mass` | 100 Hz | - | Al 6061-T6 | 2 (1 kg) | 69 / 69 / 69 | 4 | <a href="cases/A22/preview.png"><img src="cases/A22/preview.png" width="120" alt="Case A22"></a> |
| [A29](cases/A29) | `minimize_mass` | 100 Hz | - | Al 6061-T6 | 1 (0.269 kg) | 68 / 68 / 68 | 4 | <a href="cases/A29/preview.png"><img src="cases/A29/preview.png" width="120" alt="Case A29"></a> |
| [A36](cases/A36) | `maximize_stiffness` | 100 Hz | 0.14 kg | Al 6061-T6 | 3 (0.485 kg) | 68 / 68 / 68 | 4 | <a href="cases/A36/preview.png"><img src="cases/A36/preview.png" width="120" alt="Case A36"></a> |
| [A39](cases/A39) | `minimize_mass` | - | - | Al 6061-T6 | 2 (0.1 kg) | 68 / 68 / 68 | 2 | <a href="cases/A39/preview.png"><img src="cases/A39/preview.png" width="120" alt="Case A39"></a> |
| [A41](cases/A41) | `minimize_mass` | 140 Hz | - | Al 6061-T6 | 1 (0.68 kg) | 68 / 68 / 68 | 3 | <a href="cases/A41/preview.png"><img src="cases/A41/preview.png" width="120" alt="Case A41"></a> |
| [A44](cases/A44) | `minimize_mass` | 150 Hz | - | Al 6061-T6 | 3 (0.225 kg) | 68 / 68 / 68 | 3 | <a href="cases/A44/preview.png"><img src="cases/A44/preview.png" width="120" alt="Case A44"></a> |
| [A46](cases/A46) | `minimize_mass` | 100 Hz | - | Al 6061-T6 | 1 (2.8 kg) | -49 / -49 / -49 | 4 | <a href="cases/A46/preview.png"><img src="cases/A46/preview.png" width="120" alt="Case A46"></a> |
| [A55](cases/A55) | `minimize_mass` | - | - | Al 6061-T6 | 1 (6.804 kg) | 2 / 2 / 9 | 4 | <a href="cases/A55/preview.png"><img src="cases/A55/preview.png" width="120" alt="Case A55"></a> |
| [A58](cases/A58) | `minimize_mass` | 100 Hz | - | Al 6061-T6 | 2 (0.41 kg) | 4.2 / 5.6 / 4.2 | 3 | <a href="cases/A58/preview.png"><img src="cases/A58/preview.png" width="120" alt="Case A58"></a> |
| [A59](cases/A59) | `minimize_mass` | - | - | Ti-6Al-4V | 1 (0.322 kg) | 63.725 / 63.725 / 63.725 | 6 | <a href="cases/A59/preview.png"><img src="cases/A59/preview.png" width="120" alt="Case A59"></a> |
| [A65](cases/A65) | `minimize_mass` | 100 Hz | - | Al 6061-T6 | 1 (2 kg) | 2 / 2 / 2 | 2 | <a href="cases/A65/preview.png"><img src="cases/A65/preview.png" width="120" alt="Case A65"></a> |
| [A66](cases/A66) | `minimize_mass` | 100 Hz | - | Al 6061-T6 | 1 (2 kg) | 2 / 2 / 2 | 2 | <a href="cases/A66/preview.png"><img src="cases/A66/preview.png" width="120" alt="Case A66"></a> |
| [A67](cases/A67) | `minimize_mass` | 100 Hz | - | Al 6061-T6 | 1 (2 kg) | 2 / 2 / 2 | 2 | <a href="cases/A67/preview.png"><img src="cases/A67/preview.png" width="120" alt="Case A67"></a> |
| [A68](cases/A68) | `minimize_mass` | - | - | Al 6061-T6 | 1 (1 kg) | 10.2 / 10.2 / 10.2 | 4 | <a href="cases/A68/preview.png"><img src="cases/A68/preview.png" width="120" alt="Case A68"></a> |

A65, A66 and A67 share the same obstacles, with different fastener layouts.

---

## Submitting

Open a **new issue** using the **Submission** form, titled `<Case>: <Institution>: <Lead author>` (for example `A10: The University: R. Name`).

The form asks for:

| Field | Required |
| :--- | :---: |
| Case ID and dataset version (for example `A10`, `v0.57`) | ✅ |
| Geometry file (STEP) | ✅ |
| Mass (kg) | ✅ |
| First natural frequency (Hz) | ✅ |
| Max von Mises per load case (MPa) | ✅ |
| Images of the design | ✅ |
| Manufacturing method | ✅ |
| Must-have compliance (M1 to M8) | ✅ |
| Modeling assumptions (solver, mesh, boundary conditions) | ✅ |
| Method category: fully automated / human in the loop / generative design / manual CAD | ✅ |
| Tool or model used | ✅ |
| Prompt, number of attempts, amount of human editing, time or cost | SI entries |
| Extra-credit claims, with evidence | optional |

Submissions by pull request are not accepted. We add the files to `challenges/text-to-structure/submissions/<case>/<team>/` after verification.

Questions: open a new issue using the **Question** form.

---

## Verification

We re-run every submission in our own model and post a pass/fail block on the issue. Your self-reported numbers are kept, but **the leaderboard uses the verified numbers**, and they may differ from yours.

Stress is read by the same rule for every entry: see [Stress evaluation](#stress-evaluation).

Verified entries are copied into `submissions/<case>/<team>/` and included in the next tagged release.

---

## Why safety factor 1.5 on yield

It meets or exceeds the NASA-STD-5001B minimums for metallic structures (Table 1: yield 1.25 protoflight, 1.0 prototype; ultimate 1.4). Because Ftu ≥ Fty, it also covers the 1.4 ultimate factor. Factors apply to limit stress, including additive thermal or pressure stresses (§4.2a).

---

## Leaderboard

Frequency and stress are our verified numbers under the current analysis rules.

| Case | Objective | Rank | Team | Mass (kg) | First mode (Hz) | Max von Mises (MPa) | Method | Verified against |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | :--- | :--- |
| A15 | `maximize_stiffness` | 1 | [NASA: Sam Kweskin](submissions/A15/NASA-Sam-Kweskin/verification.md) | 0.1991 | 184.5 | 21.3 | Human in the loop | v0.54 |
| A36 | `maximize_stiffness` | 1 | [NASA: Sam Kweskin](submissions/A36/NASA-Sam-Kweskin/verification.md) | 0.1398 | 346.5 | 143.0 | Human in the loop | v0.54 |
| A65 | `minimize_mass` | 1 | [BREPcode: RandoTechNerd](submissions/A65/BREPcode/verification.md) | 0.0312 | 105.7 | 13.1 | Human in the loop | v0.56 |
| A66 | `minimize_mass` | 1 | [BREPcode: RandoTechNerd](submissions/A66/BREPcode/verification.md) | 0.0215 | 109.2 | 18.4 | Human in the loop | v0.56 |
| A67 | `minimize_mass` | 1 | [BREPcode: RandoTechNerd](submissions/A67/BREPcode/verification.md) | 0.0491 | 105.6 | 13.4 | Human in the loop | v0.56 |

---

## License and citation

Everything in this folder (`challenges/text-to-structure/`) is released under CC0 1.0 (see [LICENSE](LICENSE)). The [schemas](../../schemas/) are under the Apache License 2.0 (see the [repository LICENSE](../../LICENSE)). To cite this dataset, use [CITATION.cff](../../CITATION.cff).
