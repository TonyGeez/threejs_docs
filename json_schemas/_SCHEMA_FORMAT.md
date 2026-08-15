# JSON Schema Generation Instructions

You are generating JSON Schema files for Three.js classes from flattened prose documentation.

## Task

For each `.md` file in your assigned folder, produce TWO JSON Schema files in `/home/tony/threejs_docs/schemas/<Folder>/`:

1. `<name>.schema.json` — the **API schema** (class structure: constructor, properties, methods, static methods, inheritance).
2. `<name>.serialization.schema.json` — the **serialization schema** (the JSON output of `toJSON()`).

Where `<name>` is the lowercase filename without `.md` (e.g. `vector3.md` → `vector3.schema.json`).

## How to read the flattened docs

The `.md` files are Three.js docs flattened into prose. You must reconstruct the class structure:

- The first line `# ClassName` is the class name.
- A line like `ParentClass →` (or `A → B →`) near the top indicates inheritance (`extends`).
- "Constructs a new X." marks the constructor; the following short phrases are constructor parameters.
- Property descriptions are followed by "Default is X." — these are instance properties with defaults.
- Method descriptions ("Returns...", "Adds...", "Sets...") are methods; the short phrases after them are parameters.
- "Factory method..." / "static" methods go under `staticMethods`.
- The last line `src/.../X.js` is the source path.
- Bullet lists at the very end are usually extra notes/examples — capture as `notes` if useful.

## API schema format (exact)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://threejs.org/schemas/<Folder>/<ClassName>.schema.json",
  "title": "<ClassName>",
  "description": "<first descriptive sentence>",
  "type": "object",
  "required": ["className"],
  "properties": {
    "className": { "const": "<ClassName>" },
    "extends": { "const": "<ParentClass or null>" },
    "source": { "const": "src/.../X.js" },
    "constructor": {
      "type": "object",
      "description": "Constructs a new ...",
      "properties": {
        "<paramName>": { "type": "...", "description": "...", "default": "..." }
      }
    },
    "properties": {
      "type": "object",
      "properties": {
        "<propName>": { "type": "...", "description": "...", "default": "..." }
      }
    },
    "methods": {
      "type": "object",
      "properties": {
        "<methodName>": {
          "type": "object",
          "description": "...",
          "properties": {
            "<paramName>": { "type": "...", "description": "..." },
            "returns": { "type": "..." }
          }
        }
      }
    },
    "staticMethods": {
      "type": "object",
      "properties": { "...": { "..." } }
    }
  },
  "$defs": { "..." }
}
```

## Serialization schema format (exact)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://threejs.org/schemas/<Folder>/<ClassName>.serialization.schema.json",
  "title": "<ClassName> (Serialization)",
  "description": "JSON serialization format produced by <ClassName>.toJSON().",
  "type": "object",
  "required": ["..."],
  "properties": {
    "<field>": { "type": "...", "description": "..." }
  },
  "$defs": { "..." }
}
```

## Rules

- Use `"type": "number"` for numeric values, `"string"` for strings, `"boolean"` for booleans, `"array"` for arrays, `"object"` for objects.
- When a type is another Three.js class, use `{ "$ref": "#/$defs/<ClassName>" }` and add a minimal `$defs` entry, OR use `{ "type": "object", "description": "..." }` for brevity. Prefer `$ref` for cross-class references.
- Preserve "Default is X." values as `"default": X` (use the literal value; for enum-like defaults like `LoopRepeat`, `InterpolateLinear`, `NormalAnimationBlendMode`, `Infinity`, use the string form).
- Preserve descriptions verbatim (concatenate multi-line descriptions with spaces).
- If a class has no serialization info in the doc, still produce a serialization schema with the class's serializable properties (name, uuid, and any documented data properties).
- Every file must be valid JSON (no trailing commas, no comments).
- Do NOT skip any file. Every `.md` in the folder must have both schema files.

## Reference example

See `/home/tony/threejs_docs/schemas/Animation/animationclip.schema.json` and `animationclip.serialization.schema.json` for the exact style to match.

## Output

Write files directly using the Write tool. When done, report the list of files created and any files you could not confidently reconstruct.
