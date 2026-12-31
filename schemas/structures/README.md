# Text-to-Structure Schema

JSON Schema and documentation for the Text-to-Structure problem format (v0.57).

## Files

| File | Description |
|------|-------------|
| [structure.md](structure.md) | Field-by-field specification of the format |
| [schema.json](schema.json) | JSON Schema (draft 2020-12) for validating problem files |

The [Text-to-Structure Design Challenge](../../challenges/text-to-structure/) publishes 18 problems in this format.

## Validation

```python
import json
import jsonschema

schema = json.load(open("schema.json"))
problem = json.load(open("my_bracket.json"))

jsonschema.validate(instance=problem, schema=schema)
# Raises jsonschema.ValidationError with a precise message if invalid
# Silent if valid
```
