---
name: feast
description: Elegant event catering design with white, cobalt and lemon colors, light geometric sans headlines with italic serif accents, fine double lines and frames, pinstriped sections, a full width hero photo, menu cards and dietary markers.
license: MIT
metadata:
  author: Aimeos
---

# Feast Theme

## Direction

Feast looks like a printed menu card at a fine summer wedding: white linen, cobalt hairlines and a single lemon accent. It should feel elegant, calm and trustworthy, and answer three questions fast: what we serve, for which occasions and how to request a proposal.

## Sources of truth

- Use `schema.json` for theme tokens, page types, the `feast::caterer` config and the `feast::menu` element.
- Use `public/cms.css` for tokens, the header double rule, typography, ornaments and buttons.
- Use `views/menu.blade.php` with `public/menu.css` for the course menu card.
- Reuse the generic Pagible content views and only restyle them with the per-element CSS files.

## Visual language

- Background: white `#FFFFFF`, every second section on pale blue with fine vertical pinstripes (`repeating-linear-gradient`, 1px lines every 1.25rem) between 1px rules.
- Accents: cobalt `#1E44B8` for actions, links, lines and italic accents, lemon `#F7D54A` only for the bead of the headline ornament, the call to action card, badges and hover states. Never use lemon as text color on white.
- Lines: only 1px borders, no rounded corners (`--pico-border-radius: 0`) except pill buttons and badges. Inner frames use `outline` with a negative `outline-offset`, rings use `3px double` borders.
- Display typography: light geometric sans (`--pico-font-family-display`, weight 500) mixed with italic Georgia for `em` accents; labels in small, widely letterspaced uppercase (weight 600, 0.14–0.2em).
- Ornaments: two hairlines with a small lemon bead below section headlines, short 1px rules before eyebrows and as list markers.
- Buttons: cobalt pills with 1px borders turning lemon on hover.
- Footer stays navy with a lemon double rule and the call to action stays a framed lemon card on cobalt pinstripes in both color modes.
- Dark mode: deep navy background, light blue text and lines, lemon stays lemon.

## Components

- Header: logo with a finely drawn lemon slice, letterspaced uppercase menu with a hairline underline on hover, outlined last menu item, double rule below.
- Hero: photo across the full width with a white text card framed by an inner hairline and a letterspaced eyebrow after a short rule; on mobile the card overlaps the photo.
- Menus: `feast::menu` cards with a double frame, course names between hairlines and outlined diet badges; pricing items as bordered cards, the highlighted one in cobalt with an inner frame and a lemon badge on its top edge.
- Events: timeline with numbers in double rings joined by hairlines, contact form as a bordered card.
- Figures: numbers in double rings. Testimonials: bordered cards with a serif quote mark. Images in image-text elements get an offset hairline frame.

## Implementation rules

- Keep all feast-specific PHP, Blade, CSS, translations, tests and schema entries in `themes/feast`.
- Use the `--pico-*` variables for colors; literal colors only for the always-navy footer, the call to action and the highlighted pricing item.
- Translate all frontend and admin strings; the diet abbreviations V, VG and GF stay unchanged in every language so they match the legend.
- Do not use `@php` or `@endphp` in Blade templates.
- Keep hover motion behind `prefers-reduced-motion: no-preference`.
- Preserve the skip link, semantic headings, visible focus outlines and WCAG 2.2 AA contrast.

## Content

Write like an attentive event manager: warm, precise and calm. Name dishes, producers, guest numbers, prices per guest and what is included. Avoid generic luxury slogans.
