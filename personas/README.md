# personas/

Who the assistant is when it talks to him.

- `ahmed.json` - a Character Card V2: `spec` is `chara_card_v2`, `spec_version` is `2.0`, and every field sits under `data`.

## How to import

Blorple imports a Character Card as JSON or PNG. Save `ahmed.json` to the phone, then import it from Personas in the app. The image is not used; a PNG card would work too, but the JSON is the same thing without one.

## The fields, and the limits

| Field | What Blorple does with it |
| --- | --- |
| `name` | The persona's name. Capped at 60 characters. |
| `description`, `personality`, `scenario` | Appended to the system prompt. Together with it they are capped at 16,000 characters. |
| `system_prompt` | Where the profile lives. This is the part that carries who he is and how to answer. |
| `first_mes` | The greeting the chat opens with. Capped at 4,000 characters. |
| `creator`, `tags` | Metadata. |
| `mes_example`, `alternate_greetings`, `post_history_instructions` | Ignored by Blorple. Do not rely on them. |

`{{char}}` and `{{user}}` are substituted when the card is imported, so they can appear in the text.

## Two caveats worth knowing

- A persona is a system prompt competing for the same 4,096-token context as the conversation and the retrieved passages. It makes the model start informed; it does not guarantee it follows every line. On a small model, keep it short.
- Nothing here is enforced. If a price or a promise matters, it has to be in the project documents, not in the persona.
