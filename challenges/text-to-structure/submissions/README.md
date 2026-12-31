# Submissions

Submit through the issue form, not by pull request. After verification, the maintainers add each entry here as `submissions/<case>/<team>/`, with the design files and a `results.json` like this:

```json
{
  "case": "A10",
  "dataset_version": "v0.57",
  "team": "The University: R. Name",
  "geometry_file": "design.step",
  "mass (kg)": 0.0,
  "first_natural_frequency (Hz)": 0.0,
  "max_von_mises (MPa)": {"x": 0.0, "y": 0.0, "z": 0.0},
  "manufacturing_method": "5-axis milling",
  "method_category": "human in the loop",
  "tool_or_model": "",
  "verified": false
}
```

Units follow the case files: millimetres, kilograms, MPa, Hz. `verified` is set by the maintainers after the independent check.
