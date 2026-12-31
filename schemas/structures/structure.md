# Text-to-Structure Problem Format

**Version:** v0.57

**Authors:** Ryan McClelland, NASA Goddard Space Flight Center; Matthew Vaerewyck, MRI Technologies; Michael Biskach, MRI Technologies; Nathan Wagenhoffer, Element 84

## 1. Overview

This JSON format defines a structural design problem for a bracket: the fasteners that fix it, the components it carries, the volumes it must avoid, its material, the load factors, the design constraints it must meet, and the objective used to rank designs. [schema.json](schema.json) is the machine-checkable form of this specification.

## 2. Structure

```json
{
  "schema_version": "0.57",
  "bracket_id": "EXAMPLE",
  "project_name": "",
  "project_desc": "",
  "geometry": {
    "fixed_fasteners": [
      {
        "type": "bolt",
        "name": "SF1",
        "location (mm)": {"x": 75, "y": 50, "z": 25},
        "install_vector": {"x": 0, "y": 0, "z": 1},
        "mount_type": "clearance",
        "bolt_spec": {"size": "M6", "thread_pitch": 1.0}
      }
    ],
    "loading_interfaces": [
      {
        "load_name": "TopLoad",
        "load_location (mm)": {"x": 75, "y": 50, "z": 25},
        "load_mass (kg)": 0.5,
        "load_fasteners": [
          {
            "name": "B1",
            "location (mm)": {"x": 0, "y": 0, "z": 0},
            "install_vector": {"x": 0, "y": 0, "z": 1},
            "mount_type": "clearance",
            "bolt_spec": {"size": "M6", "thread_pitch": 1.0}
          },
          {
            "name": "B2",
            "location (mm)": {"x": 100, "y": 0, "z": 5},
            "install_vector": {"x": 0.707, "y": 0, "z": 0.707},
            "mount_type": "threaded",
            "bolt_spec": {"size": "1/4", "thread_pitch": 20}
          }
        ]
      }
    ],
    "obstacles": [
      {
        "name": "OB1",
        "type": "box",
        "center (mm)": {"x": 50, "y": 25, "z": 10},
        "length (mm)": 40, "width (mm)": 20, "height (mm)": 15,
        "rx": 0, "ry": 0, "rz": 45
      },
      {
        "name": "OB2",
        "type": "cone",
        "start": {"location (mm)": {"x": 0, "y": 0, "z": 0}, "radius (mm)": 10},
        "end":   {"location (mm)": {"x": 0, "y": 0, "z": 50}, "radius (mm)": 10}
      },
      {
        "type": "step",
        "file": "obstacles.step"
      }
    ]
  },
  "material": {
    "name": "Aluminum 6061-T6",
    "property_reference": "Typical room-temperature values, not statistically based design allowables",
    "modulus_of_elasticity (MPa)": 68900,
    "poisson_ratio": 0.33,
    "density (kg/m^3)": 2700,
    "yield_strength (MPa)": 276
  },
  "load_factors (g)": {"x": 10, "y": 3, "z": 3},
  "design_constraints": {
    "safety_factor": 1.5,
    "min_natural_frequency (Hz)": 100,
    "max_mass (kg)": 0.2,
    "manufacturing_method": "any"
  },
  "optimization_criteria": "maximize_stiffness",
  "additional_notes": [
    "Ensure compatibility with existing mounting interface"
  ]
}
```

`bracket_id`, `project_name`, `material` and `geometry` are required. Everything else is optional. `schema_version` is recommended (§5).

### 2.1 Geometry

Throughout this section a **preserve** is a region of material the design must keep, for example the boss around a fastener. An **obstacle** is a region it must avoid.

#### 2.1.1 Coordinate system

All geometry shares **one right-handed Cartesian frame, in millimetres**: fastener locations and axes, load locations, and every obstacle. There is no per-entity datum, placement or transform. Every coordinate is absolute in that one frame.

This applies to imported geometry too. A STEP keep-out (§2.1.4) **must already be in the same frame, and in millimetres**. No transform is applied to it, so a file exported about a different origin, or in different units, places its keep-out volume incorrectly. Real projects often use absolute spacecraft coordinates, with origins hundreds or thousands of millimetres away, so align the STEP export with the frame used for the fasteners and loads.

#### 2.1.2 Fixed fasteners

The bolts that attach the bracket to its supporting structure. All of the loading is carried into this interface, and these fasteners form the **fixed** (fully constrained) boundary condition for the analysis. One set of fixed fasteners is allowed.

1. `type`: optional; `bolt` (default), `insert` or `screw`.
2. `name`: a label for reference only.
3. `location (mm)`: the x, y, z point where the preserve starts, on the fastener axis. The preserve extends from here into the bracket body, on the side set by `mount_type`. The point is normally on the mating face. It may also be inside an obstacle: the obstacle then trims the preserve, and the trimmed surface is the mating face. This is how a bracket conforms to a curved surface.
4. `install_vector`: the direction the fastener is installed, **from the head toward the threaded end**. It is normalized on input, so only the direction matters. `{"x": 0, "y": 0, "z": 1}` installs along +Z, with the head on the -Z side; `{"x": 1, "y": 1, "z": 0}` installs at 45 degrees in the XY plane.
5. `mount_type`: how the fastener passes through the bracket, which also sets the side of `location (mm)` the bracket is on:
    - `clearance`: the fastener passes through a clearance hole in the bracket and threads into the mating part. The bracket is on the **head side**, opposite to `install_vector`.
    - `threaded`: the fastener passes through the mating part and threads into the bracket. The bracket is on the **threaded side**, along `install_vector`.
6. `bolt_spec`:
    - `size`: for example `M4`, `#6` or `1/4`.
    - `thread_pitch`: threads per inch for inch sizes, millimetres for metric sizes.

#### 2.1.3 Loading interfaces

Each loading interface is one component the bracket carries.

1. `load_name`: a label for reference only.
2. `load_location (mm)`: the x, y, z location of the component's center of gravity.
3. `load_mass (kg)`: the component's mass, carried through its `load_fasteners`.
4. `load_fasteners`: the fasteners that attach the component to the bracket, with the same fields as a fixed fastener (§2.1.2).

#### 2.1.4 Obstacles

Obstacles are keep-out volumes the bracket must not enter. The key is optional; omit it or pass an empty array when there are none. An obstacle is either a **primitive** defined inline (`box`, `cone`) or **imported geometry** in a STEP file (`step`), selected by `type`. All obstacle types share a base carrying `type` and an optional `name`. A new type extends that base with its own `type` value, so the list can grow without breaking existing files.

Every obstacle is interpreted in the shared frame of §2.1.1.

1. `name`: optional label, for reference only.
2. `type`: `box`, `cone` or `step`.

**Box** (`"type": "box"`):

3. `center (mm)`: the x, y, z location of the box center.
4. `length (mm)`, `width (mm)`, `height (mm)`: the box dimensions along X, Y and Z in the box's unrotated frame.
5. `rx`, `ry`, `rz`: optional rotations in **degrees** about the box's local X, Y and Z axes, applied about the box center in **X, then Y, then Z order**. Each defaults to 0.

**Cone** (`"type": "cone"`):

6. `start`, `end`: the two ends of the cone, each with a `location (mm)` and a `radius (mm)`. Equal radii make a cylinder. A cone is a natural way to describe a clear aperture or a field of view.

**STEP** (`"type": "step"`), for keep-outs too complex to express as primitives:

7. `file`: the name of the STEP file supplied with the problem, for example `"obstacles.step"`. It must be a bare file name ending in `.step` or `.stp`; directory paths are not accepted.
8. The geometry **must already be in the shared frame and in millimetres** (§2.1.1). The solids are used exactly as they appear in the file.
9. Several `step` obstacles may be listed, each naming its own file.

## 3. Material, loads, constraints and objective

### 3.1 Material

Either a **named material** or a **custom isotropic material**.

Both forms accept an optional `property_reference`: where the property values came from (handbook edition and table, vendor datasheet or test report), including the statistical basis (A-basis, B-basis, typical) where it applies. It is optional but recommended, so that the analysis properties are traceable.

**Named material**: a plain string, or an object with `name` (required) and `property_reference`.

```json
"material": "Aluminum 6061-T6"
```

```json
"material": {
  "name": "Aluminum 6061-T6",
  "property_reference": "MMPDS-2023 Rev A, Table 3.6.2.0(b1), A-basis"
}
```

The following names are commonly used. The list is not exhaustive and is not a constraint:

- "Aluminum 6061-T6"
- "Titanium Alloy (Ti-6Al-4V)"
- "Inconel 718"
- "Stainless Steel 316L"
- "Magnesium Alloy (AZ31B)"
- "Copper Beryllium"
- "Nickel 200"
- "High-Strength Low-Alloy Steel"
- "Armor Plate Steel (MIL-A-12560)"
- "Maraging Steel"
- "D6AC Steel"
- "Titanium Beta-C"
- "Aerospace-Grade Aluminum 7075-T6"
- "Copper Alloy C10100"
- "Tungsten Heavy Alloy"
- "Aluminum Bronze"
- "Magnesium AZ91D"
- "Silicon Carbide"
- "Alumina"
- "Glass Fiber"

A named material leaves the property values to the tool that reads the file, so use a custom material when results must be comparable across tools.

**Custom isotropic material**: defined by its properties.

```json
"material": {
  "name": "Aluminum 6061-T6",
  "property_reference": "Typical room-temperature values, not statistically based design allowables",
  "modulus_of_elasticity (MPa)": 68900,
  "poisson_ratio": 0.33,
  "density (kg/m^3)": 2700,
  "yield_strength (MPa)": 276
}
```

| Field | Required | Meaning |
| :--- | :---: | :--- |
| `modulus_of_elasticity (MPa)` | yes | Young's modulus |
| `poisson_ratio` | yes | Poisson's ratio (dimensionless) |
| `density (kg/m^3)` | yes | Mass density |
| `yield_strength (MPa)` | yes | Yield strength, compared with von Mises stress |
| `cte (1/K)` | no | Coefficient of thermal expansion |
| `reference_temperature (K)` | no | Stress-free reference temperature |
| `thermal_conductivity (W/m-K)` | no | Thermal conductivity |
| `name` | no | Label, for reference only |
| `property_reference` | no | Source of the property values |

### 3.2 Load factors

`load_factors (g)` gives the quasi-static load factor along each axis, as a multiple of standard gravity (g = 9.80665 m/s²). Each axis takes a number or the string `"MAC"`:

- A **number** is the load factor for that axis. It may be negative to act along the negative axis. `0` means a zero load factor and is not the same as `"MAC"`.
- `"MAC"` means the value is derived from a Mass-Acceleration Curve for the total supported mass. Omitting an axis is the same as `"MAC"`. This format does not define the curve, so two tools may derive different loads. Give numbers when results must be comparable across tools.

Because the factors are already multiples of g, do not enter an acceleration in m/s²: `9.81` means 9.81 g, not 1 g.

### 3.3 Design constraints

`design_constraints` holds the requirements every design must meet. Unlike the other containers it is **closed**: an unknown key fails validation, so a misspelled limit is caught instead of being silently ignored.

| Field | Default | Meaning |
| :--- | :---: | :--- |
| `safety_factor` | 1.5 | Factor on yield: max von Mises stress × `safety_factor` must be below `yield_strength (MPa)` in every load case |
| `min_natural_frequency (Hz)` | none | Floor on the first natural frequency. Omit for no floor. |
| `max_mass (kg)` | none | Ceiling on bracket mass. Omit for no ceiling. Required when the objective is `maximize_stiffness`. |
| `manufacturing_method` | `any` | Required manufacturing method, or `any` to leave it to the designer |

### 3.4 Optimization criteria

`optimization_criteria` is a single string naming the objective used to rank designs that meet every constraint.

| Value | Better means |
| :--- | :--- |
| `minimize_mass` (default) | Lower mass |
| `maximize_stiffness` | Higher first natural frequency, with mass at or under `max_mass (kg)` |

Note that `maximize_stiffness` is ranked by first natural frequency, not by static compliance.

### 3.5 Additional notes

`additional_notes` is a string or a list of strings: background for a human reader. Notes are not requirements.

## 4. Validation

```python
import json
import jsonschema

schema = json.load(open("schema.json"))
problem = json.load(open("my_bracket.json"))

jsonschema.validate(instance=problem, schema=schema)
# Raises jsonschema.ValidationError with a precise message if invalid
# Silent if valid
```

Small value objects (`Point3D`, `Vector3D`, `ConePoint`, `BoltSpec`, the custom material) and `design_constraints` are **strict**: they reject unknown keys, so a typo such as `lenght` fails validation instead of being ignored. Values that cannot be physical also fail: a zero `install_vector`, a mass, modulus, density, yield strength or box dimension that is not above zero, a negative cone radius, a Poisson's ratio outside -1 to 0.5, or a problem with no fixed fasteners or no loading interfaces. The other containers (the problem itself, geometry, fasteners, loading interfaces, obstacles) stay open, so a tool can add fields without breaking other readers.

## 5. Versions

A file states the version of this format it follows in `schema_version`. Each published version of [schema.json](schema.json) has its own address, tied to the release tag, so a file checked against one version keeps passing when a later version changes the rules. The [CHANGELOG](../../CHANGELOG.md) lists what changed in each version.
