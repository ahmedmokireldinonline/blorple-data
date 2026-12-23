# skills/

Each skill is a folder with a `SKILL.md` inside. Blorple imports a single `SKILL.md` or a zipped skill folder, and it can import straight from a raw GitHub URL.

## How to import

Point the import at the file, never at the repository root:

```
https://raw.githubusercontent.com/ahmedmokireldinonline/blorple-data/main/skills/client-reply/SKILL.md
```

A raw URL on a private repository needs a token. If the import refuses, either make the repository public, or download the folder as a zip and import that instead.

Once imported, the skill runs from the chat as `/client-reply`.

## What a SKILL.md must look like

- YAML front matter with exactly two keys: `name` and `description`.
- `name` is slugified and must match `^[a-z0-9][a-z0-9-]{1,39}$` (2 to 40 characters).
- `description` is written as "use when ...", because that is what the model matches against. It is clipped to 400 characters.
- The body is capped at 20,000 characters.
- Scripts, references and assets inside a skill folder are ignored by Blorple. Everything the skill needs must be in the body.

## Two caveats

- A small model, around 1B parameters, may ignore `load_skill` and never load the skill. The `/name` slash command is the reliable route.
- A skill is instructions, not a guarantee. Anything that matters (prices, promises) still has to come from the project documents.
