# knowledge/

Documents Blorple answers from. Import them into a project; retrieval searches only that project's files.

## How to import

Create a project in Blorple, then add the files from this folder to it. Retrieval can be keyword, semantic or hybrid, and four passages go to the model per question.

## Formats

Markdown or CSV. PDF and TXT also import, but Markdown is what this folder uses because it is easy to edit on a phone.

## How to write them

- Small, self-contained blocks of about 300 words. Blorple chunks at roughly 450 tokens with 75 tokens of overlap, so a block that stands on its own survives being cut.
- Repeat the service name inside every block, not only in the heading. A passage retrieved alone has to make sense alone.
- One topic per file, lowercase names with dashes: `services.md`, `prices.md`, `faq.md`, `service-whatsapp-automation.md`.
- Only confirmed prices go in `prices.md`, with the date they were set. Nothing estimated, nothing invented.
- No client names, phone numbers or private arrangements.
