# Feast Theme

Sunny Riviera garden party design for event catering, with gingham and striped tablecloth patterns, scalloped edges, a full width hero photo, menu cards and dietary markers for [PagibleAI CMS](https://pagible.com).

This package is part of the [PagibleAI CMS monorepo](https://github.com/aimeos/pagible).

## Installation

```bash
composer require aimeos/pagible-themes-feast
php artisan vendor:publish --tag=cms-theme
```

Select *Feast* as **Theme** in the page properties of the root page; new subpages inherit it, existing pages can be switched with the bulk edit dialog.

## Design

- **Style**: A summer garden party with gingham sections, striped awnings, scalloped cards and photos and lemon polka dots
- **Palette**: White (`#FFFFFF`), cobalt (`#1E44B8`), lemon (`#F7D54A`) and navy (`#14286B`); dark mode turns into a deep navy summer night
- **Typography**: Heavy geometric sans headlines mixed with italic serif accents and bold uppercase labels
- **Header**: Sticky header with a scalloped cobalt and white awning valance, bold uppercase menu, phone link and a cobalt pill as last menu item
- **Elements**: Full width hero photo with a scalloped text card, stitched course menu cards with lemon diet badges, scalloped pricing packages, lemon slice timelines, a lemon call to action on cobalt stripes and a navy footer
- **Motion**: Gentle image zooms only with `prefers-reduced-motion: no-preference`
- **CSS framework**: Pico CSS with `--pico-*` custom property overrides

## Page Types

| Type | Description |
|------|-------------|
| `page` | Home, menus, events and about pages |
| `docs` | Information pages like allergens or terms |
| `blog` | News, recipes and event stories |

## Theme Content Elements

| Type | Description |
|------|-------------|
| `feast::menu` | Printed course menu with dishes, dietary markers and price per guest |

The `feast::menu` element renders a menu card with a subtitle, title and intro text followed by its courses. Each course lists one or more dishes, alternatives are separated by an italic "or". Dishes can be marked as vegetarian, vegan and gluten-free, shown as small badges with a legend below the menu that only lists the markers in use. The card ends with an optional price, unit (e.g. "per guest"), minimum number of guests, a note and up to two buttons. Each menu is also published as `Menu` structured data including the suitable diets of every dish.

## Configuration

The `feast::caterer` config element in the root page properties stores the business details used across the site:

| Field | Description |
|-------|-------------|
| `name` | Name of the catering business |
| `cuisine` | Comma separated list of cuisines |
| `telephone` | Phone number for event inquiries, shown in the header |
| `email` | E-mail address for event inquiries |
| `locality`, `country` | Home city and ISO country code |
| `area` | Comma separated list of regions served |
| `menu` | Page or link to the menus |
| `price-range` | Price level, e.g. `€€€` or `$$$` |

The data is published as `FoodEstablishment` structured data on every page.

## Customization

Theme colors and properties can be customized in the admin panel:

| Property | Default | Description |
|----------|---------|-------------|
| `--pico-color` | `#22305F` | Body text color |
| `--pico-background-color` | `#FFFFFF` | Page background (white) |
| `--pico-contrast` | `#14286B` | Navy for headlines and dark text |
| `--pico-primary` | `#1E44B8` | Primary accent (cobalt) |
| `--pico-secondary` | `#F7D54A` | Secondary accent (lemon) for pills, badges and dots |
| `--pico-border-radius` | `0.75rem` | Base border radius |
| `--pico-font-family-sans-serif` | `'Gill Sans', 'Gill Sans MT', Seravek, …` | Body font stack |
| `--pico-font-family-display` | `Futura, 'Futura PT', 'Century Gothic', …` | Headline font stack |

Further `--pico-*` variables (hover colors, selection color, dark mode colors, …) are available in the admin panel.

## Demo

```bash
php artisan cms:demo --theme=feast
```

The package includes `Database\Seeders\FeastDemo` which builds the site of the fictional Tafel & Thyme caterer in Munich with a home page, a menus page with three course menus, a weddings and events page with packages and an inquiry form, and an about page.

Without `--tenant`, the demo is created for the `feast` tenant; use `--tenant=` on single-tenant sites. Seeding replaces all existing content of the tenant, see [cms:demo](../../theme/README.md#cmsdemo).

## Structure

```
├── composer.json
├── schema.json          Theme configuration, caterer config and menu element schema
├── database/seeders/    FeastDemo seeder
├── lang/                Frontend translations
├── src/
│   └── FeastServiceProvider.php
├── public/              CSS and admin translations published to public/vendor/cms/feast/
│   ├── cms.css          Tokens, header, typography and buttons
│   ├── cms-lazy.css     Footer, search and other below-the-fold styles
│   ├── menu.css         Course menu card
│   ├── i18n/            Admin translations of the config and element fields
│   └── *.css            Content element and layout styles
└── views/
    ├── hero.blade.php   Hero with full width image sizes
    ├── menu.blade.php   Course menu card
    └── layouts/
        └── main.blade.php
```

## License

MIT
