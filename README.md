# blorple-data

Ahmed's own data for Blorple, in the formats Blorple actually imports. Private repository: nothing here is a secret, but it is his business, not public material.

Nothing sensitive belongs in here: no API keys, no passwords, no client contact details, no private arrangements. Blorple keeps the model key in its own settings; this repository holds only what a model may read.

## What is in each folder

| Folder | Format | What goes in it |
| --- | --- | --- |
| `personas/` | Character Card V2 JSON | Who the assistant is when it talks to him: the profile as a system prompt, plus a greeting. |
| `skills/` | one folder per skill with `SKILL.md` | Things he does repeatedly, as instructions the chat runs from a slash command. |
| `knowledge/skill-index.md` | Markdown | Which skill in the 500-skill library covers which part of the work: the eight domains (Windows and Android apps, web, data and scraping, automation and WhatsApp, design and copy, sales and business, funding, education and LLM) mapped to skill paths. Reference for pointing at the right file instead of explaining from memory. |
| `knowledge/` | Markdown or CSV | Documents the chat answers from: services, prices, FAQ, offers. Imported into a Blorple project, where retrieval is scoped to that project's files. |
| `prompts/` | plain text | Prompt templates with `{parameter}` placeholders, pasted into the composer's templates. |
| `brand/` | Markdown and JSON | His colours, typeface and usage rules. Reference material, not a Blorple import type. |

## The import step for each folder

**personas/** - save `personas/ahmed.json` to the phone and import it from Personas. It is a Character Card V2: `spec` is `chara_card_v2`, `spec_version` is `2.0`, fields under `data`. `system_prompt` carries the profile; `description`, `personality` and `scenario` are appended to it and the whole lot is capped at 16,000 characters; `first_mes` is the greeting, capped at 4,000; `name` is capped at 60. `{{char}}` and `{{user}}` are substituted at import. The image is not used, and `mes_example`, `alternate_greetings` and `post_history_instructions` are ignored.

**skills/** - import from the raw URL of the file itself, never the repository root:

```
https://raw.githubusercontent.com/ahmedmokireldinonline/blorple-data/main/skills/client-reply/SKILL.md
```

Each `SKILL.md` has YAML front matter with exactly `name` and `description` (written as "use when ..."), then the body. `name` must match `^[a-z0-9][a-z0-9-]{1,39}$`; `description` is clipped to 400 characters; the body is capped at 20,000. Scripts, references and assets inside a skill folder are ignored, so each skill is self-contained in its body. A skill folder can also be zipped and imported as a folder.

**knowledge/** - create a project in Blorple, then add the files from `knowledge/` to it. Markdown or CSV; retrieval can be keyword, semantic or hybrid and searches only that project's files. Blorple chunks at roughly 450 tokens with 75 of overlap and sends four passages to the model, so the files are written in self-contained blocks of about 300 words with the service name repeated inside each block.

**prompts/** - there is no import path. Open the file, copy the text, and paste it into the composer's templates or the prompt library in the app.

**brand/** - nothing to import. `brand/palette.md` and `brand/palette.json` are what anything written or drawn for him should follow. If the chat itself should know the colours, add `palette.md` to a project's documents too; it imports like any other Markdown file.

## Two honest caveats

- A small on-device model, around 1B parameters, may ignore `load_skill` and never load a skill. The `/name` slash command is the reliable route.
- A persona is a system prompt competing for the same 4,096-token context as the conversation and the retrieved passages. It makes the model start informed; it does not guarantee it follows every line.

## Private repository, so how does a raw URL work

A raw GitHub URL on a private repository does not open without a token. Three ways out:

- make this repository public if the content is meant to be readable by anyone;
- download the folder as a zip and import it from the phone;
- generate a fine-grained token scoped to this repository (read-only) and use it where Blorple asks for one.

## Editing rules

- One topic per knowledge file, lowercase names with dashes.
- Only confirmed prices go in `knowledge/prices.md`, with the date they were set.
- Never commit a key, a password, a client's contact details or anything marked private in his notes.
- The hex values in `brand/` are marked unconfirmed. Do not present them as his locked brand values until he confirms them.
