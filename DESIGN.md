---
name: BKND Software
description: Warehouse automation software from two developers who run logistics themselves.
colors:
  ink: "#1c1917"
  text: "#44403c"
  muted: "#78716c"
  line: "#e7e1d8"
  line-strong: "#d6cec2"
  paper: "#fbf9f6"
  paper-deep: "#f5f1eb"
  card: "#ffffff"
  accent: "#1d4ed8"
  accent-dark: "#1e3a8a"
  accent-soft: "#eef2fb"
  on-accent-muted: "#dbe3f4"
  warm: "#b45309"
  warm-soft: "#fbf1e4"
  warm-line: "#f0e2cf"
  warm-deep: "#9a4a0b"
  green: "#15803d"
typography:
  display:
    fontFamily: "'Source Serif 4', Georgia, 'Times New Roman', serif"
    fontSize: "3.75rem"
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: "-0.015em"
  headline:
    fontFamily: "'Source Serif 4', Georgia, 'Times New Roman', serif"
    fontSize: "2.4rem"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "-0.01em"
  headline-case:
    fontFamily: "'Source Serif 4', Georgia, 'Times New Roman', serif"
    fontSize: "1.9rem"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "-0.01em"
  title-serif:
    fontFamily: "'Source Serif 4', Georgia, 'Times New Roman', serif"
    fontSize: "1.65rem"
    fontWeight: 600
    lineHeight: 1.2
  title:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: "1.2rem"
    fontWeight: 700
    lineHeight: 1.4
  lead:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 400
    lineHeight: 1.6
  body:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: "1.1rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: "0.85rem"
    fontWeight: 600
    lineHeight: 1.4
rounded:
  xs: "4px"
  sm: "6px"
  md: "12px"
  lg: "14px"
  xl: "16px"
  panel: "20px"
  pill: "999px"
spacing:
  xs: "8px"
  sm: "16px"
  md: "24px"
  lg: "32px"
  xl: "48px"
  section: "80px"
components:
  email-block:
    backgroundColor: "{colors.card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "18px 20px 18px 28px"
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.card}"
    rounded: "{rounded.md}"
  button-primary-hover:
    backgroundColor: "{colors.accent-dark}"
  ask-panel:
    backgroundColor: "{colors.accent-dark}"
    textColor: "{colors.card}"
    rounded: "{rounded.panel}"
    padding: "48px 56px"
  case-card:
    backgroundColor: "{colors.card}"
    textColor: "{colors.text}"
    rounded: "{rounded.panel}"
    padding: "48px"
  capability-row:
    textColor: "{colors.text}"
    padding: "28px"
  copy-button:
    backgroundColor: "{colors.accent-soft}"
    textColor: "{colors.accent}"
  founder-portrait:
    rounded: "{rounded.lg}"
    size: "148px"
  trust-panel:
    backgroundColor: "{colors.warm-soft}"
    textColor: "{colors.text}"
    rounded: "{rounded.panel}"
    padding: "56px 48px"
  courier-tile:
    backgroundColor: "{colors.paper}"
    rounded: "{rounded.md}"
    height: "76px"
  chip:
    backgroundColor: "{colors.card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
---

# Design System: BKND Software

## Overview

**Creative North Star: "The Shop-Floor Ledger"**

The site reads like a well-kept operations logbook, written by people who work on the warehouse floor. It is warm, plain and orderly. Information sits in ruled rows, every case is entered as *problem → what we built → result*, and nothing is decorated beyond what helps a warehouse owner judge whether these two developers can be trusted. The warmth comes from the paper-toned background and the serif voice in the headlines. The order comes from hairline rules, consistent row grids, and one blue reserved for the things you can act on.

The ledger is honest in what it shows. Real equipment photos, real carrier logos and real demo recordings carry the persuasion. The visual system supports them and never competes with them. Motion is small and mechanical: a dock door rolls up, a parcel rides a belt under a camera, and it only plays when you hover.

The site rejects four looks. Generic SaaS gradients: purple-to-blue washes, gradient text, glassy heroes, metric tiles. The enterprise logistics corporation: stock trucks and handshakes, heavy corporate navy. The dev-agency dark mode: black backgrounds, neon accents, terminal styling. Card-everything grids, where every piece of content is boxed in an identical rounded card.

**Key Characteristics:**
- Warm off-white paper, never pure white, as the page ground
- Serif headlines (Source Serif 4) over a neutral sans body (Inter)
- One action blue; amber marks results and the human side
- Ruled rows and hairlines rather than boxes; cards only for case studies and media
- Real photos and recordings as the evidence; icons are drawn line art in the accent color
- Small, mechanical, hover-only motion that respects reduced motion

## Colors

A warm stone neutral ramp on cream paper, with a single committed blue for action and an amber accent for outcomes and people.

### Primary
- **Dispatch Blue** (#1d4ed8): links, the video play button, icon strokes, focus outlines. This is what you can act on.
- **Night Shift Blue** (#1e3a8a): hover state for links and buttons, and the fill of the "ask" contact panel and the closing CTA.
- **Blue Tint** (#eef2fb): background wells behind capability icons.
- **On-Blue Text** (#dbe3f4): body copy set on Night Shift Blue panels.

### Secondary
- **Amber Ledger** (#b45309): the "The result" label in case rows, trust-section icons, and the warm strokes in animated icons. It marks outcomes and the human side.
- **Amber Wash** (#fbf1e4): the trust-section panel and warm fills in icons.
- **Amber Rule** (#f0e2cf): the border of the Amber Wash panel.
- **Deep Amber** (#9a4a0b): amber text set on Amber Wash (the "We write the code and pick up the phone" line), where Amber Ledger falls just short of 4.5:1.

### Neutral
- **Ink** (#1c1917): headlines, strong text, the 2px top rule of the value row, and the video backing.
- **Body Stone** (#44403c): running text.
- **Muted Stone** (#78716c): footnotes and secondary metadata.
- **Hairline** (#e7e1d8): every rule and card border.
- **Hairline Strong** (#d6cec2): card borders on hover.
- **Paper** (#fbf9f6): the page ground and the courier tiles.
- **Paper Deep** (#f5f1eb): the footer band.
- **Card White** (#ffffff): card surfaces, the email block, and trust icons.
- **Signal Green** (#15803d): confirmation only, such as the check after a successful copy.

### Named Rules
**The One Blue Rule.** Blue means "you can act on this" (a link, a play button, the contact panel). Never use it for decoration or emphasis.

**The Amber Marks Outcomes Rule.** Amber marks results and the people behind the work. It never competes with blue for a call to action.

**The Paper, Not White Rule.** The page ground is always Paper (#fbf9f6). Pure white is kept for surfaces that sit on top of it.

## Typography

**Display font:** Source Serif 4 (fallback Georgia, Times New Roman). Weight 600, slightly tight tracking. It gives headlines the voice of a written letter or a ledger entry, not a marketing banner.
**Body font:** Inter (fallback system sans), weights 400 to 700. It is neutral and legible and carries all running text, row labels and UI.
**Icon font:** Material Symbols Outlined for UI glyphs, loaded as a subset (`icon_names=arrow_forward,check,close,content_copy,mail,pause,play_arrow,zoom_in`). Add a name there, in alphabetical order, before using a new glyph.

### Hierarchy
- **Display** (Source Serif 4 600, 3.75rem, line-height 1.12, -0.015em; 2.4rem under 768px): the hero H1 only, max 920px wide.
- **Headline** (Source Serif 4 600, 2.4rem, 1.25, -0.01em; 1.85rem on mobile): section H2s.
- **Headline Case** (Source Serif 4 600, 1.9rem; 1.6rem on mobile): case-study titles, which are `h3` under the section `h2`.
- **Title Serif** (Source Serif 4 600, 1.65rem, 1.2): value-row item titles (set as `p`, not headings), and the brand name beside the logo at 1.6rem.
- **Title** (Inter 700, 1.125–1.3rem, 1.4): capability and trust item headings, and case-row `dt` labels at 1.2rem.
- **Lead** (Inter 400, 1.25–1.4rem, 1.6): the hero subtitle, section intros, and the "proven software" text, max about 800px.
- **Body** (Inter 400, 1–1.2rem, 1.6): card copy and case-row `dd` at 1.2rem. Base size is 16px on the home page and 18px on the WMS page.
- **Label** (Inter 600, 0.85rem): playlist eyebrows and small meta on the WMS page.

### Named Rules
**The Serif Speaks, Sans Works Rule.** The serif is only for headings: something said to the reader. Labels, data, rows and UI are always in Inter.

**The Generous Body Rule.** Running text stays at 1.1rem or larger, and 1.2rem in case rows. These readers are judging a vendor, not skimming a feed.

## Layout

- **Containers:** 1280px max on the home page, with 2rem side padding (1rem under 768px). The WMS page uses `min(1080px, 100% - 4rem)`. Text blocks are capped at about 760–920px, and short paragraphs at 28–60ch.
- **Section rhythm:** 5rem (80px) between sections, 3rem on mobile. Contact panels get 4rem of margin.
- **Grids:** the value row is 3 equal columns separated by vertical hairlines. The capability row is 4 columns, then 2 under 1024px, then 1 under 768px. The case index is 2 columns, 1 on mobile. Case rows use a 220px label column plus a fluid value column, collapsing to one column under 768px. Split cases put text and media side by side at 1.15fr/1fr. Courier logos are a 3×3 grid at every width.
- **Breakpoints:** 1024px, 900px, 768px (the main one), 640px and 600px.
- **Alignment:** the hero and section titles are centered. Rows, cases and contact panels are left-aligned.

## Elevation & Depth

The site is mostly flat. Structure comes from hairline rules and tonal grounds (Paper, Card White, Amber Wash, Night Shift Blue). Cards keep only a faint ambient shadow, which rises slightly on hover.

**Shadow Vocabulary**
- `0 1px 2px rgba(28,25,23,0.04), 0 8px 24px rgba(28,25,23,0.04)`: resting case-study cards and WMS promise panels.
- `0 8px 20px rgba(28,25,23,0.06)`: card hover.
- `0 6px 20px rgba(28,25,23,0.08)` → `0 14px 32px rgba(28,25,23,0.14)`: photos at rest → hover.
- `0 10px 30px rgba(29,78,216,0.4)`: the blue video play disc, the only colored shadow.

### Named Rules
**The Ledger Over Boxes Rule.** Group content with rules and rows first. A card is only justified when the content is a self-contained case or wraps media.

## Shapes

Corners are gently rounded and grow with the size of the element: 4px for duration badges, 6px for thumbnails, 12px for courier tiles and buttons, 14px for photos, video frames, the email block and capability cards, 16px for WMS demo frames, 20px for case cards and full-width panels, and 999px pills for WMS hero points. Borders are always a 1px Hairline. The one heavier line is the 2px Ink top rule of the value row, which works as a ledger header. Founder portraits are 148px squares with 14px corners (120px on mobile); the closing CTA repeats them as overlapping 48px circles.

## Components

**Value row (the ledger header).** Three columns under a 2px Ink rule, with hairline dividers between columns and a hairline at the bottom. Each column has a Title Serif heading and one line of body text. It has no background or shadow. On mobile it stacks, with hairlines between items.

**Brand lockup.** The 64px logo (52px on mobile, `images/logo/logo7.svg`) beside "BKND Software" in Title Serif, centred above the H1. It is the only place the name appears in the hero; there is no eyebrow above the headline.

**Ask panel / closing CTA.** Both are flat Night Shift Blue panels (20px radius, 48–56px padding), with a serif headline in white and body text in On-Blue. No gradients and no glow. The ask panel puts the email block on the right on desktop and stacks under 900px. Each panel carries the email hint ("Helpful to include: …") in a lighter blue (#c3cfeb) and the reply note ("We usually reply within one business day") under the email block. The closing CTA adds the two founder faces with "You’ll be writing to Artem and Boris".

**Email block (the primary action).** A white rectangle (14px radius) holding two controls:
- a `mailto:` link (mail icon in Dispatch Blue, address in Inter 600 at 1.35rem, Ink) that opens a new email with a subject and a prefilled outline;
- a copy button on a Blue Tint fill (rounded right corners only), labelled "Copy email address".

Copy uses the Clipboard API. On success the icon turns into a green check and a dark tooltip says "Copied". On failure the address is selected and the tooltip says "Press Ctrl+C (⌘C) to copy". A `role="status"` region announces both. The whole block lifts 2px on hover. It is the only call to action; there is no form.

**Case-study card.** A white card (20px radius, 48px padding, 32px on mobile) with a Headline Case title, followed by a `dl` of case rows. Each row has a hairline on top, a 220px `dt` in Inter 700 and a `dd` in Body. The result row's `dt` is Amber Ledger and its `dd` is Ink 600. Media goes either below (a gallery of up to 3 photos, 280px tall, cover-cropped) or beside (a split layout). When the split media is a video, the case link sits under the text on desktop and after the video on mobile. Photos are `<button>` elements that open a lightbox dialog; the dialog focuses its close button, keeps focus there, closes on Esc or a click outside the photo, and returns focus to the photo.

**Inline video demo.** A 14px-radius frame on an Ink backing, with a translucent slate veil and an 88px Dispatch Blue play disc (64px on mobile). Hover scales the disc to 1.08. While playing, the same button stays as a 44px dark pause disc in the bottom-right corner, so playback can always be stopped from the keyboard. Every video has a poster frame taken from the middle of the workflow. The focus outline is 3px Dispatch Blue.

**Capability row.** Four columns between two hairlines, divided by vertical hairlines, the same ledger move as the value row: a 48px custom line-art SVG (2px Dispatch Blue stroke, amber details) with no tile behind it, a Title heading and a Body line. No card surface, no hover lift. The icon animates only while its column is hovered and freezes in place when the pointer leaves. It becomes 2×2 under 1024px and one column under 768px.

**Case index.** A two-column list of the eight case titles as links, each row a 48px-tall hairline-ruled line, sitting under the cases intro. One column on mobile. Each case card has an `id` and a scroll margin.

**Trust panel ("Who we are").** An Amber Wash panel (20px radius) with an Amber Rule border:
- founder portraits with first-name captions on the left, the section heading, intro and a Deep Amber line on the right (stacked under 900px);
- below, four points as hairline-ruled rows in two columns (one on mobile), each a Title heading and a Body line. No icons.

**Founders.** Artem and Boris appear by first name and photo, with no role titles. They appear in the trust panel and again, smaller, at the closing CTA.

**Courier tile.** Nine tiles in a 3×3 grid at every width. A Paper tile (76px tall, 12px radius, hairline border) with a centered logo (28px default height, adjustable through `--logo-h`). Hover turns it white, lifts it 2px and adds a soft shadow.

**Links.** Dispatch Blue, weight 600, no underline, turning Night Shift Blue on hover. Case links carry a trailing arrow icon.

**Primary button (WMS page).** Dispatch Blue fill, white text, 12px radius, blue-tinted shadow (`0 6px 16px rgba(29,78,216,0.22)`), and Night Shift Blue on hover.

**Footer.** A Paper Deep band with a hairline on top, holding a row of contact links with icons in Dispatch Blue and a muted note.

## Do's and Don'ts

### Do:
- **Do** set every page on Paper (#fbf9f6) and keep pure white for surfaces placed on it.
- **Do** write headings in Source Serif 4 600 and everything else in Inter.
- **Do** present work as ruled `dt`/`dd` rows: *The problem / What we built / The result*, with the result label in Amber Ledger (#b45309).
- **Do** use real photos, real carrier logos and real screen recordings as the evidence.
- **Do** keep icon motion mechanical, hover-triggered and disabled under `prefers-reduced-motion`.
- **Do** keep the email block as the single call to action, and repeat it at the top and bottom. The address opens a new email; copying is a separate button.
- **Do** show Artem and Boris by name and photo wherever the page asks the visitor to write.
- **Do** use a real `<button>` or `<a>` for anything clickable, with a visible 3px Dispatch Blue focus outline.

### Don't:
- **Don't** use purple/blue gradients, gradient text, glass effects or metric tiles.
- **Don't** look like an enterprise logistics corporation: no stock trucks, handshakes or heavy corporate navy everywhere.
- **Don't** go dark-mode dev agency: no black grounds, neon accents or terminal styling.
- **Don't** box every piece of content in identical rounded cards. Reach for rules and rows first.
- **Don't** use Dispatch Blue (#1d4ed8) for decoration, or amber for calls to action.
- **Don't** invent metrics, client logos or testimonials to fill the layout.
- **Don't** put a one-sided border on a rounded box, even as a divider; use a tint or a full border.
- **Don't** put an eyebrow or kicker label above a heading.
