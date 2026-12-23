# prompts/

Reusable prompt templates, as plain text.

## How to use them

There is no import path for a prompt file in Blorple. Open the file, copy the text, and paste it into the composer's templates or the prompt library in the app. Text inside `{braces}` is a parameter you fill in each time.

## Files

- `client-reply.txt` - draft a reply to a client in his voice.
- `service-quote.txt` - draft a quote for one service.

## Rules

- Plain text only. No Markdown headings, no front matter.
- One job per template.
- Parameters in lowercase with underscores: `{client_name}`, `{service}`, `{language}`.
- Point the model at the project documents for facts instead of writing prices into the template.
