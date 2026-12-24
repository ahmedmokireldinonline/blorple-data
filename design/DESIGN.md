---
version: "1.0"
name: Ahmed Elsayed Mohamed — brand design system
brand: Ahmed Elsayed Mohamed (ahmedmokireldin)
scope: "Web pages, web apps, desktop and mobile app UIs, and in-chat creatives built for Ahmed's personal brand."
description: "Ahmed's identity: a deep navy ground, white space, one red reserved for actions and offers, gold as a detail line, and turquoise only as a small touch. Readex Pro sets everything, Arabic first with a real right-to-left layout and a properly rewritten English version beside it. The system is flat and confident: navy bands, hairline rules, real photographs of him unaltered, official platform logos in their own colors, and motion that keeps a page alive without hiding the offer."
note: "The hex values below are our reading of Ahmed's brand, not values he confirmed. See Known Gaps before treating any of them as final."

colors:
  primary: "#0B1F3A"
  on-primary: "#FFFFFF"
  action: "#E01B2F"
  action-hover: "#C41527"
  action-pressed: "#A91121"
  on-action: "#FFFFFF"
  gold: "#C9A227"
  gold-soft: "#E8D9A6"
  turquoise: "#17BEBB"
  canvas: "#FFFFFF"
  surface-card: "#F4F6F9"
  surface-band: "#0B1F3A"
  surface-band-deep: "#071427"
  hairline: "#E2E6EC"
  hairline-strong: "#C9D1DB"
  hairline-on-navy: "#243A57"
  ink: "#0B1F3A"
  ink-muted: "#4A5A70"
  ink-subtle: "#7B8798"
  ink-on-navy: "#FFFFFF"
  ink-on-navy-muted: "#B9C6D6"
  overlay-photo: "#0B1F3A"

typography:
  display:
    fontFamily: Readex Pro
    fontSize: 56px
    fontWeight: 600
    lineHeight: 64px
    letterSpacing: -0.5px
  h1:
    fontFamily: Readex Pro
    fontSize: 40px
    fontWeight: 600
    lineHeight: 52px
    letterSpacing: -0.3px
  h2:
    fontFamily: Readex Pro
    fontSize: 32px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.2px
  h3:
    fontFamily: Readex Pro
    fontSize: 24px
    fontWeight: 500
    lineHeight: 34px
    letterSpacing: 0
  h4:
    fontFamily: Readex Pro
    fontSize: 20px
    fontWeight: 500
    lineHeight: 30px
    letterSpacing: 0
  lead:
    fontFamily: Readex Pro
    fontSize: 20px
    fontWeight: 300
    lineHeight: 34px
    letterSpacing: 0
  body-lg:
    fontFamily: Readex Pro
    fontSize: 18px
    fontWeight: 400
    lineHeight: 30px
    letterSpacing: 0
  body:
    fontFamily: Readex Pro
    fontSize: 16px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0
  body-sm:
    fontFamily: Readex Pro
    fontSize: 14px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0
  caption:
    fontFamily: Readex Pro
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  label:
    fontFamily: Readex Pro
    fontSize: 12px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.6px
  price:
    fontFamily: Readex Pro
    fontSize: 28px
    fontWeight: 600
    lineHeight: 36px
    letterSpacing: 0
  name-band:
    fontFamily: Readex Pro
    fontSize: 44px
    fontWeight: 700
    lineHeight: 56px
    letterSpacing: 0

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 96px
  section-mobile: 56px
  gutter: 24px
  container: 1200px

rounded:
  none: 0px
  xs: 6px
  sm: 10px
  md: 14px
  lg: 20px
  xl: 28px
  full: 9999px

components:
  button-action:
    backgroundColor: "{colors.action}"
    textColor: "{colors.on-action}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    padding: 14px 28px
    height: 48px
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    border: "1px solid {colors.primary}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    padding: 14px 28px
    height: 48px
  button-secondary-on-navy:
    backgroundColor: "transparent"
    textColor: "{colors.on-primary}"
    border: "1px solid {colors.ink-on-navy-muted}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    padding: 14px 28px
    height: 48px
  offer-badge:
    backgroundColor: "{colors.action}"
    textColor: "{colors.on-action}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    padding: 4px 10px
  service-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    border: "1px solid {colors.hairline}"
    rounded: "{rounded.md}"
    padding: 28px
  name-band:
    backgroundColor: "{colors.surface-band}"
    textColor: "{colors.on-primary}"
    typography: "{typography.name-band}"
    padding: 32px 40px
  tools-strip:
    backgroundColor: "{colors.surface-card}"
    border: "1px solid {colors.hairline}"
    padding: 24px 0
---

## Overview

Ahmed's brand reads as a business card handed over in person: deep navy, a lot of white, and exactly one thing asking you to act. The page sits on `{colors.canvas}` white, headings and body text are navy (`{colors.ink}`, #0B1F3A), and structure comes from navy bands (`{colors.surface-band}`) and 1px hairlines rather than from boxes and shadows. Red (`{colors.action}`, #E01B2F) is the loudest thing in the system and it appears only where money or a decision happens: the order button, the offer, the "book a call" action. Gold (`{colors.gold}`, #C9A227) draws the thin detail lines, the small icon strokes and the numbers that deserve a second look. Turquoise (`{colors.turquoise}`, #17BEBB) is a spark: a 2px focus ring, a dot, one icon detail. Never a fill.

Typography carries the brand more than any graphic does. Readex Pro is the single family, from 200 for large light statements to 700 for his name. It sets Arabic and Latin in the same voice, which is the point: the Arabic page is the original and the English page is a real redesign of the same message, not a translation with the words swapped. His name is the one place where weight, size and a solid navy band are used at full strength, white with "Elsayed" in red, the lines below aligned to the same edge.

What makes it his and not a template: his real photograph, unaltered, placed with room around it and never under text; the official logos of the platforms he works with, in their own colors, in one "Tools & platforms" strip; navy bands that close a page with his number, his social accounts and the developer credit. The page should feel alive, with a moving ticker, a gradient inside a navy band, and cards that settle into place on scroll, while every price, number and button stays plainly legible.

**Key Characteristics:**
- Navy and white structure (`{colors.ink}` on `{colors.canvas}`), with `{colors.surface-band}` bands for the hero, the closing call to action and the footer.
- One action color. `{colors.action}` marks buttons, offers and price reductions only.
- `{colors.gold}` for detail: 1px rules, icon strokes, small numerals, the top edge of a featured card.
- `{colors.turquoise}` in small doses only: focus ring, active dot, one icon accent.
- Readex Pro everywhere, Arabic first, real RTL, with a rewritten English version beside it.
- His real photo, never AI-redrawn, never with text over it.
- Official platform logos in natural colors, grouped in one strip, never recolored and never invented.
- Flat surfaces and hairline rules. Depth comes from navy bands and one soft shadow for floating menus.
- Motion in the hero and the tools strip; nothing that delays a readable price or a working button.

## Colors

> Values are our reading of Ahmed's brand and are unconfirmed (see Known Gaps). Hover, pressed and neutral values are derived from the base hues.

### Brand & Accent
- **Navy** (`{colors.primary}`, #0B1F3A): the brand's ground and its ink. Headers, section bands, headings, footer, the name band, and primary text on white.
- **Action Red** (`{colors.action}`, #E01B2F): the order button, "book a consultation", the offer badge, a struck-through old price, the discount percentage. Nothing else.
- **Action Hover** (`{colors.action-hover}`, #C41527): hovered and active state of any red control.
- **Gold** (`{colors.gold}`, #C9A227): 1px rules under section titles, small icon strokes, the top edge of a featured card, numerals in a stat row, a gold outline on a "featured" pill.
- **Gold Soft** (`{colors.gold-soft}`, #E8D9A6): gold at low strength for a divider inside a navy band or a hover tint on a gold outline.
- **Turquoise** (`{colors.turquoise}`, #17BEBB): focus rings, the active dot in a tab or carousel, one detail inside an icon, a live status dot. Small touches only.

### Surface
- **Canvas** (`{colors.canvas}`, #FFFFFF): the page background. Most of any page is this.
- **Card** (`{colors.surface-card}`, #F4F6F9): service cards, the tools strip, form panels, table zebra rows. A neutral, slightly cool grey, not a brand color.
- **Navy Band** (`{colors.surface-band}`, #0B1F3A): hero band, the "Tools & platforms" opener, the closing call to action, the footer, and the band that carries his name.
- **Navy Deep** (`{colors.surface-band-deep}`, #071427): the end stop of a gradient inside a navy band, and the footer base when a page already used navy above.
- **Hairline** (`{colors.hairline}`, #E2E6EC): card borders, table rules, input borders, dividers.
- **Hairline Strong** (`{colors.hairline-strong}`, #C9D1DB): hovered card borders and input borders on focus-adjacent states.
- **Hairline on Navy** (`{colors.hairline-on-navy}`, #243A57): dividers and outlined controls inside a navy band.

### Text
- **Ink** (`{colors.ink}`, #0B1F3A): headings and body text on white. Navy is the text color, not black.
- **Ink Muted** (`{colors.ink-muted}`, #4A5A70): descriptions, captions, dates, helper text.
- **Ink Subtle** (`{colors.ink-subtle}`, #7B8798): placeholder text, disabled labels, footnotes.
- **On Navy** (`{colors.ink-on-navy}`, #FFFFFF): all text inside a navy band.
- **On Navy Muted** (`{colors.ink-on-navy-muted}`, #B9C6D6): secondary text and icon strokes inside a navy band.

### Semantic
- **Success** and **warning** states use navy text on `{colors.surface-card}` with a gold or turquoise dot. Do not invent green, amber or purple brand colors for them.
- **Error** is the one sanctioned non-action use of `{colors.action}`: a red 1px border and red helper text on a field, a red inline message. It stays at text and border weight, never a red page section.

### Color Rules
1. Red is a signal, not a decoration. If a red element is not an action, an offer, a discount or an error, it is the wrong color.
2. Turquoise never fills an area larger than an icon, a dot or a 2px ring. If it reads as a block of color, it is too much.
3. Gold is a line, a stroke or a numeral. Gold never becomes a button fill and never becomes body text.
4. Navy and white carry the page. A layout with three navy sections in a row needs a white or grey section between them.
5. Photographs keep their own colors. Do not tint his photo navy, duotone it, or lay a gradient across his face.

## Typography

### Font Family
One family: **Readex Pro** (Google Fonts, weights 200 to 700), loaded for both `latin` and `arabic` subsets. It sets Arabic and Latin in one voice, which is why it replaced everything else in his work. Weights in use: 200 for large light statements, 300 for lead paragraphs, 400 body, 500 headings and card titles, 600 section titles and buttons, 700 for his name and for prices on an offer.

### Hierarchy

| Token | Size | Weight | Line height | Letter spacing | Use |
|---|---|---|---|---|---|
| `{typography.display}` | 56px | 600 | 64px | -0.5px | Home hero headline, one per page |
| `{typography.h1}` | 40px | 600 | 52px | -0.3px | Page title, section opener on an interior page |
| `{typography.h2}` | 32px | 600 | 44px | -0.2px | Section titles ("خدماتنا" / "Our services") |
| `{typography.h3}` | 24px | 500 | 34px | 0 | Card titles, service names |
| `{typography.h4}` | 20px | 500 | 30px | 0 | Sub-headings, form group titles |
| `{typography.lead}` | 20px | 300 | 34px | 0 | The sentence under a hero headline |
| `{typography.body-lg}` | 18px | 400 | 30px | 0 | Long Arabic body copy, service descriptions |
| `{typography.body}` | 16px | 400 | 28px | 0 | Default body text, button labels, inputs |
| `{typography.body-sm}` | 14px | 400 | 24px | 0 | Card descriptions, table cells, helper text |
| `{typography.caption}` | 13px | 400 | 20px | 0.1px | Dates, metadata, footnotes, legal lines |
| `{typography.label}` | 12px | 600 | 18px | 0.6px | Badges, eyebrow labels, uppercase Latin only |
| `{typography.price}` | 28px | 600 | 36px | 0 | Product price, plan price, quote total |
| `{typography.name-band}` | 44px | 700 | 56px | 0 | "Ahmed Elsayed Mohamed" on the navy band |

### Principles
- **Arabic sets the size.** Arabic body copy runs one step larger and looser than Latin: `{typography.body-lg}` at 30px line height for paragraphs, never 16px with a 24px leading. Latin text can drop to `{typography.body}`.
- **Readex Pro does not need faux bold.** Use the real weights. Never apply `font-weight: 800` or synthetic bold, which breaks Arabic letterforms.
- **Two scripts, two rhythm choices.** Latin uppercase `{typography.label}` may carry 0.6px tracking; Arabic never takes letter-spacing at all. Set `letter-spacing: 0` on any element with Arabic content.
- **Digits.** Prices, phone numbers, order numbers and dates use Western digits (0-9) in both languages. Phone numbers must be Western and LTR even inside an Arabic sentence, wrapped in `dir="ltr"` so +201012025650 does not break.
- **One display size per page.** `{typography.display}` belongs to the hero only. Interior pages open at `{typography.h1}`.
- **Line length.** Arabic paragraphs cap at 60 characters, Latin at 75. Wider than that and the text stops being read.

### Note on Font Substitutes
Readex Pro is open source and should be self-hosted or loaded from Google Fonts, so no substitute is normally needed. If it cannot load, fall back to `"IBM Plex Sans Arabic", "Noto Kufi Arabic", "Cairo", system-ui, sans-serif` in that order, and keep the same sizes and weights. Never substitute a Latin-only family for Arabic text.

## Layout

### Spacing System
An 8px base. `{spacing.xxs}` to `{spacing.xxl}` cover component internals: 16px inside a button's vertical rhythm, 28px padding in a card, 48px between a card grid and the next section title. Section gaps are `{spacing.section}` 96px on desktop and `{spacing.section-mobile}` 56px on mobile. Page gutters are `{spacing.gutter}` 24px, rising to 40px above 1280px.

### Grid & Container
A `{spacing.container}` 1200px content column, centred, on a 12-column grid with 24px gutters. Service and product grids run three across at desktop (384px cards), two at tablet, one at mobile. Text-only sections narrow to 720px. The hero band is full-bleed navy with its content held inside the 1200px column.

### Whitespace Philosophy
Space is what makes navy feel premium rather than heavy. A navy band is followed by at least `{spacing.section}` of white before the next band. Cards are separated by gutters, not by shadows. A section title gets 24px above it and 32px below it, and a 1px gold rule sits between the title and the content when the section is a major one.

### Direction and Bilingual Layout
- The page ships as two real layouts: Arabic at `dir="rtl"` and English at `dir="ltr"`. Both use CSS logical properties (`margin-inline-start`, `padding-inline-end`, `border-inline-start`) so nothing is hand-mirrored.
- Icons that imply direction flip with the layout: arrows, chevrons, breadcrumbs, carousel controls. Icons that represent a real object do not flip: the WhatsApp glyph, the play triangle, platform logos, numbers.
- The English page is a redesign, not a translation. Headline lengths, line breaks and the order of the proof points are written again for English, and Latin type sizes drop one step (`{typography.body}` instead of `{typography.body-lg}`).
- Keep the language toggle in the header at both ends, labelled in the target language ("English" on the Arabic page, "العربية" on the English one), and preserve the current page when switching.

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat on `{colors.canvas}`, no border | Body sections, text blocks, hero content on navy |
| 1 | `{colors.canvas}` with 1px `{colors.hairline}` border | Service cards, product cards, form panels, tables |
| 2 | `{colors.surface-card}` fill, no border | Tools strip, zebra rows, inset form areas |
| 3 | `0 8px 24px rgba(11, 31, 58, 0.08)` | Floating menus, dropdowns, a sticky order bar, a modal |
| 4 | `{colors.surface-band}` full band | Hero, closing call to action, footer, name band |

### Decorative Depth
- Gradients are allowed inside navy bands only: `{colors.surface-band}` to `{colors.surface-band-deep}` at 135 degrees, optionally with one turquoise radial glow at 6 to 10 percent opacity behind a headline. Never a gradient on a white section.
- Hairlines do the work shadows would do elsewhere: 1px `{colors.hairline}` between list rows, 1px `{colors.gold}` under a major section title, 1px `{colors.hairline-on-navy}` between footer columns.
- Motion adds the rest: a marquee in the tools strip, a 200 to 300ms fade and 8px rise on scroll for cards, a number that counts up in a stat row. Every animation must respect `prefers-reduced-motion` and must never delay a price, a phone number or a button from being readable and tappable.

## Shapes

### Border Radius Scale
| Token | Value | Use |
|---|---|---|
| `{rounded.none}` | 0px | Navy bands, table rows, hairline list rows |
| `{rounded.xs}` | 6px | Badges, tags, small chips, image thumbnails |
| `{rounded.sm}` | 10px | Buttons, inputs, selects |
| `{rounded.md}` | 14px | Service and product cards, form panels |
| `{rounded.lg}` | 20px | Feature panels, the photo card on the About page |
| `{rounded.xl}` | 28px | The one oversized panel allowed per page, such as a hero media card |
| `{rounded.full}` | 9999px | Pills, filter chips, the language toggle, avatar and About photo |

### Photography Geometry
- **His photo is the asset, not the decoration.** Use the real photograph, unaltered: no AI-redrawn face or body, no re-lit composite of his arm or hand, no face swap, no "improved" version. Change the composition around the photo, never the photo itself.
- **Cut-outs must be clean.** When his photo is cut out, the hair edge carries no halo or transparent fringe, the collar carries no colour bleed, and nothing overlaps the strip of platform logos.
- **No text over his photo.** A name, a phone number, a price or a headline never sits on top of his face or body. Put text in its own band, card or column beside the photo.
- **Framing.** Full-bleed portrait in a hero band: photo anchored to one side, content column to the other, 40px of navy around the cut-out. About page: his photo in an oval (`{rounded.full}`) frame above his name. Cards: square or 4:5 portrait at `{rounded.md}`, never stretched or cropped through the face.
- **Product and service imagery.** Real photographs of the real thing. When a drawn or generated object is all that exists, stop and ask for a photo instead of drawing it.

## Components

### Buttons

**`button-action`** — "اطلب الآن" / "Order now", "احجز استشارة" / "Book a consultation", the offer's call to action.
- `{colors.action}` fill, `{colors.on-action}` label in `{typography.body}` at weight 600, `{rounded.sm}`, padding 14px 28px, 48px tall.
- Hover: `{colors.action-hover}` fill, 1px lift. Active: `{colors.action-pressed}`, no lift. Focus-visible: 2px `{colors.turquoise}` ring at 2px offset. Disabled: `{colors.surface-card}` fill, `{colors.ink-subtle}` label, no lift, `cursor: not-allowed`.
- Loading: label replaced by a 16px spinner in `{colors.on-action}`, width locked to the pre-loading size so the button does not jump.
- One `button-action` per view. A second red button on the same screen splits the decision.

**`button-secondary`** — "اعرف أكتر" / "Learn more" beside the main action on white.
- `{colors.canvas}` fill, `{colors.primary}` label in `{typography.body}`, 1px `{colors.primary}` border, `{rounded.sm}`, padding 14px 28px, 48px tall.
- Hover: `{colors.surface-card}` fill. Focus-visible: `{colors.turquoise}` ring. Disabled: `{colors.hairline}` border, `{colors.ink-subtle}` label.

**`button-secondary-on-navy`** — the quieter action inside a navy band.
- Transparent fill, `{colors.on-primary}` label, 1px `{colors.ink-on-navy-muted}` border, `{rounded.sm}`, 48px tall.
- Hover: `rgba(255, 255, 255, 0.08)` fill and a white border.

**`button-whatsapp`** — the "كلمني على واتساب" / "Message me on WhatsApp" action in the header, the closing band and every app's About screen.
- `{colors.primary}` fill, white label, the official WhatsApp glyph at 20px in its own green, `{rounded.sm}`, 48px tall. On a navy band, use `{colors.canvas}` fill with `{colors.primary}` label instead.
- The glyph keeps WhatsApp's real colours. Do not recolour it white, and do not substitute a generic chat bubble.
- The link carries the source so he can see where the lead came from (`?text=` prefilled with the page or product name). Use the number he gave for this: +201012025650.

**`button-icon`** — carousel arrows, the language toggle, the menu button.
- 44px square, `{colors.canvas}` fill, `{colors.primary}` glyph, 1px `{colors.hairline}` border, `{rounded.full}`. On navy, transparent fill with `{colors.ink-on-navy-muted}` glyph and a `{colors.hairline-on-navy}` border.

### Cards & Containers

**`service-card`** — the six service tiles ("تطوير SaaS", "أتمتة AI", "تدريب LLM", "واتساب بوت", "الاستشارات", "تحليل المنافسين").
- `{colors.canvas}` fill, 1px `{colors.hairline}` border, `{rounded.md}`, 28px padding.
- A 24px line icon in `{colors.primary}` with one `{colors.gold}` stroke detail, a `{typography.h3}` title, a `{typography.body-sm}` description in `{colors.ink-muted}`, and a text link "التفاصيل" in `{colors.primary}` with a 1px gold underline.
- Hover: border becomes `{colors.hairline-strong}`, card rises 2px, the icon's gold stroke grows to 2px. No colour fill on hover, and no red.

**`product-card`** — a product or plan with a price ("$299").
- `{colors.canvas}` fill, 1px `{colors.hairline}`, `{rounded.md}`, 24px padding. Title in `{typography.h3}`, three benefit rows in `{typography.body-sm}` with a turquoise 4px dot as the bullet, `{typography.price}` in `{colors.ink}` at the bottom, then `button-action`.
- An offer variant puts a `{colors.action}` `offer-badge` at the top-left (top-right in RTL), shows the old price in `{typography.body-sm}` struck through in `{colors.ink-subtle}`, and the new price in `{colors.action}`.
- A featured variant gets a 3px `{colors.gold}` top edge and a "الأكثر طلباً" pill outlined in `{colors.gold}` with `{colors.ink}` text.

**`photo-hero`** — the signature opening of the home page and of any campaign page.
- Full-bleed `{colors.surface-band}` band, optional navy gradient and a low-opacity turquoise glow. His photo on one side, unaltered, cut out cleanly. Content column on the other: `{typography.display}` headline in white, `{typography.lead}` subline in `{colors.ink-on-navy-muted}`, then `button-action` and `button-secondary-on-navy` 12px apart.
- Text never crosses into the photo's area. On mobile the photo moves below the text and is cropped at the waist, not the face.

**`name-band`** — the navy strip that carries his name, used on the About page, in app About screens and on closing creatives.
- `{colors.surface-band}` fill, `{rounded.none}`, 32px 40px padding. "Ahmed Elsayed Mohamed" in `{typography.name-band}` white with "Elsayed" in `{colors.action}`, and the lines below ("SaaS Developer | AI Automation") in `{typography.body-sm}` `{colors.ink-on-navy-muted}`, all left-aligned to the same edge (right-aligned in RTL).
- The name is never set on a faded, busy or photographic background. It goes on the solid band.

**`tools-strip`** — the "Tools & platforms" section, his most-requested component.
- `{colors.surface-card}` fill, 1px `{colors.hairline}` top and bottom, 24px vertical padding, full-bleed. A single marquee row of official logos (Make, n8n, SendPulse, Meta, TikTok, WhatsApp, AWS, DigitalOcean, Oracle, Zid, Binance and the rest he uses), each at 24 to 32px height with its real colours and a `{typography.caption}` label underneath.
- Logos are official artwork in natural colours: never all-white, never a monochrome variant, never an invented glyph, never a letter in a circle standing in for a brand. If a logo cannot be identified with certainty, leave it out rather than approximate it.
- One strip for all platforms. Do not scatter platform logos through the page as decoration.
- Pause the marquee on hover and on focus, and freeze it under `prefers-reduced-motion`.

**`about-card`** — the About panel in every app he ships and on the site's About page.
- `{colors.canvas}` fill, `{rounded.lg}`, 32px padding. His photo in an oval (`{rounded.full}`) 96 to 120px above his name in `{typography.h3}`, the credit line "Developed by Ahmed El Sayed" in `{typography.body-sm}` `{colors.ink-muted}`, then a row of 20px official social icons (LinkedIn, Facebook, Instagram, Threads, TikTok, YouTube, Telegram, X, WhatsApp) and his WhatsApp number beside them in `{typography.body-sm}`.
- Show an icon only for an account whose URL is confirmed. Never guess a handle, never link a dead profile.

**`developer-credit`** — the strip at the bottom of every app and desktop program.
- `{colors.surface-band}` fill, `{typography.caption}` in `{colors.ink-on-navy-muted}`: program name, "Developed by Ahmed El Sayed", exact version, last-update date, and the language toggle. A `button-whatsapp` at 36px height sits at the end.

**`offer-banner`** — the promo strip under the header ("خصم 40% على أول طلب").
- `{colors.surface-band}` fill, `{typography.body-sm}` white, the percentage in `{colors.gold}`, a small `button-action` at 36px height on the inline end. Dismissible, and it must not push the header off-screen on mobile.

### Inputs & Forms

**`input`** — name, email, WhatsApp number, company, message.
- `{colors.canvas}` fill, 1px `{colors.hairline}` border, `{rounded.sm}`, 48px tall, 14px inline padding, `{typography.body}` text in `{colors.ink}`, placeholder in `{colors.ink-subtle}`, label above in `{typography.body-sm}` `{colors.ink-muted}`.
- Focus: 1px `{colors.primary}` border plus a 2px `{colors.turquoise}` ring at 2px offset. Turquoise is the focus colour in this system; red is never a focus colour.
- Error: 1px `{colors.action}` border, helper text in `{colors.action}` `{typography.caption}`, `aria-invalid` set. Do not shake the field.
- Disabled: `{colors.surface-card}` fill, `{colors.ink-subtle}` text.

**`select`** and **`textarea`** follow the same tokens. The textarea is 140px tall with a 1.6 line height, and its chevron or resize handle flips side in RTL.

**`phone-input`** — the WhatsApp number field, the most important field on any form.
- A fixed `+20` prefix in `{colors.ink-muted}` with `dir="ltr"` on the number itself, `{typography.body}`, 48px tall, `inputmode="tel"`. The number must stay LTR and Western digits even on the Arabic page.

**`language-toggle`** — "AR | EN" in the header.
- Two `{rounded.full}` chips, 36px tall, the active one filled `{colors.primary}` with white text, the inactive one transparent with `{colors.ink-muted}`. Switching preserves the page and scroll position.

### Navigation

**`nav-bar`** — the sticky header on every page.
- `{colors.canvas}` fill, 1px `{colors.hairline}` bottom border, 72px tall, content in the 1200px column. His name or monogram on the inline start in `{typography.h4}` `{colors.ink}`, links in `{typography.body}` `{colors.ink-muted}`, the active link in `{colors.ink}` with a 2px `{colors.gold}` underline.
- `language-toggle`, `button-whatsapp` at 40px height, and the one `button-action` for the page's main offer sit at the inline end.
- On scroll past the hero the bar stays white and gains the level-3 shadow. It never turns navy.

**`footer`** — the closing band.
- `{colors.surface-band}` fill, `{colors.ink-on-navy-muted}` text in `{typography.body-sm}`. Three or four columns of links separated by `{colors.hairline-on-navy}` rules, `{colors.on-primary}` column titles in `{typography.label}`, the official social icons, the WhatsApp number in Western digits with `dir="ltr"`, and a final line with the developer credit and the copyright.

### Signature Components

**`stat-row`** — three or four numbers with labels under the hero.
- Numbers in `{typography.h2}` `{colors.ink}`, labels in `{typography.caption}` `{colors.ink-muted}`, separated by 1px `{colors.hairline}` vertical rules. Only real numbers. Never a fabricated client count, conversion rate or year count.

**`bridge-panel`** — the composition he asked for repeatedly: one object crosses from the upper scene into the lower one and carries the message.
- Two stacked bands (navy above, white or `{colors.surface-card}` below) with a single photographed object crossing the seam. The object is a real photo, and it carries the point of the section, not decoration. Use it once per page at most.

**`quote-card`** — a client sentence, when a real one exists.
- `{colors.surface-card}` fill, `{rounded.md}`, 28px padding, `{typography.body-lg}` in `{colors.ink}`, the name and role in `{typography.caption}` `{colors.ink-muted}`, a 2px `{colors.gold}` left border (right border in RTL). Real names only.

## Do's and Don'ts

### Do
- Build on white (`{colors.canvas}`) with navy ink, and use `{colors.surface-band}` for the hero, the closing call to action and the footer.
- Reserve `{colors.action}` for buttons, offers, discounts and errors. One red action per view.
- Use `{colors.gold}` as a 1px rule, a 2px stroke or a numeral, and `{colors.turquoise}` as a focus ring, a dot or a single icon detail.
- Set everything in Readex Pro, Arabic first, with `dir="rtl"`, logical CSS properties and flipped directional icons.
- Use his real photograph, unaltered, with clean cut-out edges, and keep all text out of its area.
- Put his name on the solid `name-band`, large, white, with "Elsayed" in `{colors.action}`.
- Show official platform logos in their own colours, grouped in one `tools-strip`.
- Use real photographs of real products over drawn or generated objects.
- Keep motion in the hero, the tools strip and scroll reveals, at 200 to 300ms, with `prefers-reduced-motion` respected.
- Show a real number, a real price and a real client name, or show nothing.

### Don't
- Don't put red on headings, borders, backgrounds, icons or hover fills. Red that is not an action, an offer or an error is a bug.
- Don't fill a block, card or band with turquoise, or use it as a second brand colour.
- Don't use gold as a button fill or as body text.
- Don't redraw his face or body with AI, don't composite a generated arm or hand, don't retouch him into a different person, and don't tint or duotone the photo.
- Don't place text, a badge, a price or a logo on top of his photo.
- Don't recolour a platform logo white or mono, and don't invent a glyph or use a letter in a circle for a brand.
- Don't reach for a stock portrait or a generated face when his photo is missing. Stop and ask.
- Don't introduce a generic SaaS look: purple or indigo gradients, glassmorphism, pill-everything, drop-shadow-heavy cards.
- Don't add fake social proof: invented testimonials, client counts, "99%" claims, made-up years of experience.
- Don't leave internal notes, placeholders or review comments on a client-facing page.
- Don't set Arabic with letter-spacing, faux bold or Latin-only fallback fonts, and don't let a phone number break across a line.

## Responsive Behavior

### Breakpoints
| Name | Width | Key Changes |
|---|---|---|
| Wide | 1440px+ | 1200px container, 40px gutters, three-up grids, full hero with photo beside the text |
| Desktop | 1200–1439px | 1200px container, 24px gutters, three-up grids |
| Laptop | 1024–1199px | Container fluid with 32px gutters, three-up cards tighten to 320px |
| Tablet | 768–1023px | Two-up grids, hero photo moves under the headline, `{typography.display}` drops to `{typography.h1}` |
| Mobile | below 768px | Single column, 20px gutters, `{spacing.section-mobile}` between sections, nav collapses to a drawer |

### Touch Targets
Buttons are 48px tall, inputs 48px, icon buttons and chips 44px minimum. On touch, a card's whole surface is the tap target, not just its title. Keep 8px of dead space between two adjacent actions so a mis-tap does not order the wrong thing.

### Collapsing Strategy
- Header: links fold into a full-height drawer below 768px; `button-action` and the language toggle stay visible in the bar.
- Service grid: three-up, then two-up, then one-up; cards keep their icon and title, and the description truncates to two lines.
- Tools strip: stays a marquee on mobile at a slower speed, one row, 24px logos.
- Tables (pricing, comparison): become stacked cards below 768px, each row a labelled line.
- Hero: headline first, then the two actions, then the photo. Never the photo first on mobile.

### Image Behavior
- His photo keeps its aspect ratio, never stretches, and is cropped at the waist rather than through the face on narrow screens.
- Platform logos render from SVG at 24 to 32px height and stay sharp on retina; they never scale below 20px, where they become unreadable.
- Product photos use `object-fit: cover` inside their card, with the product centred.
- Provide width and height on every image so the layout does not shift while loading.

## Iteration Guide

1. Change one component at a time, and refer to it by its `components:` token name so the change is traceable.
2. Before adding a colour, check whether it is navy, white, grey, red for an action, gold for a detail, or turquoise for a touch. If it is none of those, it does not belong in this system.
3. When a new section is needed, decide first whether it sits on white, on `{colors.surface-card}` or on a navy band, then pick components that already exist.
4. Keep the Arabic and English versions in step. A change to one is a change to both.
5. Run `npx @google/design.md lint DESIGN.md` after edits, and keep the front matter tokens in sync with the prose.
6. Add new variants as separate component entries with their own states, rather than adding options to an existing one.
7. If a design decision needs a value this file does not have, mark it as an open question in Known Gaps instead of inventing a token.

## Agent Prompt Guide

Paste this when you want a page, screen or creative built in his identity:

> Build [the page or screen] for Ahmed Elsayed Mohamed following `design/DESIGN.md` in this repo.
> Ground: white canvas, navy #0B1F3A for structure and text, red #E01B2F only on the one primary action and any offer, gold #C9A227 as 1px rules and small icon strokes, turquoise #17BEBB only as a focus ring or dot. Readex Pro for all text. Arabic first with `dir="rtl"` and logical properties, plus a rewritten English version, not a translation.
> Use his real photo from [path], unaltered: no AI-redrawn face or body, no text or badge over the photo, clean cut-out edges. Put his name on a solid navy band, large, white, with "Elsayed" in red.
> Use official platform logos in their natural colours in one tools strip, never recoloured or invented. No fabricated testimonials, client counts or stats.
> Deliver 48px touch targets, 96px section spacing on desktop, hairline rules instead of heavy shadows, and motion at 200 to 300ms that respects `prefers-reduced-motion`.
> Before you finish, check every item on the acceptance list below and report which ones you could not meet.

### Acceptance checklist
- [ ] Red appears only on the primary action, an offer or an error.
- [ ] Turquoise appears only as a focus ring, a dot or one icon detail.
- [ ] Gold appears only as a rule, a stroke or a numeral.
- [ ] All text is Readex Pro; Arabic has no letter-spacing and no faux bold.
- [ ] The Arabic layout is real RTL, not a mirrored screenshot, and directional icons are flipped.
- [ ] The English version reads as written English, not a literal translation.
- [ ] His photo is the real one, unaltered, with a clean edge.
- [ ] No text, badge or logo overlaps his photo.
- [ ] His name is on a solid navy band, large and legible, "Elsayed" in red.
- [ ] Every platform logo is official artwork in its own colours.
- [ ] Phone numbers and prices use Western digits and stay LTR.
- [ ] No invented testimonials, stats or client names.
- [ ] Every button is at least 48px tall and every input is 48px.
- [ ] Motion stops under `prefers-reduced-motion`.
- [ ] Both language versions are complete and in step.

## Known Gaps

- **The hex values are unconfirmed.** #0B1F3A, #E01B2F, #C9A227 and #17BEBB come from our reading of his brand (the palette file in `brand/` marks them unconfirmed too). They are consistent with the designs he approved, but he has never confirmed them as final values. Treat them as the working palette and ask before publishing anything where the exact colour is contractual, such as print or a paid ad.
- **Hover, pressed and neutral values are derived.** `{colors.action-hover}`, `{colors.action-pressed}`, `{colors.surface-card}`, the hairlines and the muted inks are our constructions from the four brand hues, not values he supplied.
- **No dark mode is specified.** Navy bands are the dark surface. A full dark theme would need its own pass.
- **The logo set is not enumerated.** The tools strip lists the platforms he uses most; the authoritative list of icons and their official artwork still lives in his Drive design folder, and any logo not identifiable with certainty must be left out.
- **Photographs live outside this repo.** His photos, the approved cut-outs and the product shots are in his Drive image catalog (sheet and thumbnails folder), not here. A build needs the real file.
- **Social URLs are partly unconfirmed.** Only link accounts whose URL is verified; several of his handles are still unconfirmed.
- **Print specifications are out of scope.** This file covers screens. A print flyer needs bleed, CMYK values and paper stock, none of which are set.
