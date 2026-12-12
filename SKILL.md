---
name: feast
description: Sunny Riviera garden party design for event catering with white, cobalt and lemon colors, heavy sans headlines with italic serif accents, gingham and striped tablecloth patterns, scalloped edges, a full width hero photo, menu cards and dietary markers.
license: MIT
metadata:
  author: Aimeos
---

# Feast Theme

## Direction

Feast looks like a summer garden party on the Riviera: a white tablecloth, cobalt and white striped awnings and lemons on the table. It should feel sunny, generous and trustworthy, and answer three questions fast: what we serve, for which occasions and how to request a proposal.

## Sources of truth

- Use `schema.json` for theme tokens, page types, the `feast::caterer` config and the `feast::menu` element.
- Use `public/cms.css` for tokens, the header awning, typography, ornaments and buttons.
- Use `views/menu.blade.php` with `public/menu.css` for the course menu card.
- Reuse the generic Pagible content views and only restyle them with the per-element CSS files.

## Visual language

- Background: white `#FFFFFF`, every second section on a pale blue gingham (`conic-gradient` from the muted tokens); cards in white sections use the muted background instead.
- Accents: cobalt `#1E44B8` for actions, links and italic accents, lemon `#F7D54A` as background for eyebrow pills, diet badges, dots and hover states. Never use lemon as text color on white.
- Scallops: cards, menu cards, pricing items, forms, the hero text card and the bottom hem of the hero photo get scalloped edges with `radial-gradient` masks.
- Awnings: cobalt and white stripes with a scalloped valance below the header, lemon and white stripes on top of the footer, cobalt stripes behind the call to action.
- Display typography: heavy geometric sans (`--pico-font-family-display`, weight 800) mixed with italic Georgia for `em` accents.
- Ornaments: a row of lemon polka dots below section headlines, dashed "stitching" lines instead of hairlines.
- Buttons: round cobalt pills turning lemon on hover.
- Footer stays navy and the call to action stays a lemon card on cobalt stripes in both color modes.
- Dark mode is a summer night: deep navy background, light blue text and accents, lemon stays lemon.

## Components

- Header: logo with a lemon slice, bold uppercase menu with a lemon underline on hover, cobalt pill as last menu item, awning valance.
- Hero: photo across the full width with a scalloped hem and a scalloped white text card with a lemon eyebrow pill; on mobile the card overlaps the photo.
- Menus: `feast::menu` cards with stitched edges, course names between dotted lines and lemon diet badges; pricing items as scalloped cards, the highlighted one in cobalt.
- Events: timeline with numbers on lemon slices joined by dashed lines, contact form as a scalloped card.
- Figures: numbers on lemon circles. Testimonials: scalloped notes with a lemon quote mark.

## Implementation rules

- Keep all feast-specific PHP, Blade, CSS, translations, tests and schema entries in `themes/feast`.
- Use the `--pico-*` variables for colors; literal colors only for the always-navy footer, the call to action and the highlighted pricing item.
- Translate all frontend and admin strings; the diet abbreviations V, VG and GF stay unchanged in every language so they match the legend.
- Do not use `@php` or `@endphp` in Blade templates.
- Keep hover motion behind `prefers-reduced-motion: no-preference`.
- Preserve the skip link, semantic headings, visible focus outlines and WCAG 2.2 AA contrast.

## Content

Write like an attentive event manager: warm, precise and calm. Name dishes, producers, guest numbers, prices per guest and what is included. Avoid generic luxury slogans.
