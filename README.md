# Nova Design

A dark-first (`#181818`), sharp (`border-radius: 0`), monospace (`Iosevka Web`) frontend design system accented with `#ffdd33`.

## Usage

Copy `styles/` and `assets/` into your project and import `styles/index.css`:

```html
<link rel="stylesheet" href="./styles/index.css" />
```

Or in CSS:

```css
@import "./styles/index.css";
```

## Structure

* [`PHILOSOPHY.md`](PHILOSOPHY.md) — Design principles, 60/30/10 color rules, copywriting guidelines, and anti-patterns.
* [`styles/index.css`](styles/index.css) — Entry point importing the local font and all stylesheets in order.
* [`styles/tokens.css`](styles/tokens.css) — Color, typography, spacing (`4px` base), zero-radius, container, and `z-index` tokens.
* [`styles/base.css`](styles/base.css) — Reset, dark-first `body` defaults, `:focus-visible`, and `::selection`.
* [`styles/typography.css`](styles/typography.css) — `h1–h4`, `p`, `blockquote`, `label`, `a`, `code`, and `.text-*` role classes.
* [`styles/components.css`](styles/components.css) — `.btn`, `.card`, `.input`, `.textarea`, `.select`, and `.badge` primitives.
* `assets/fonts/iosevka/` — Local `Iosevka Web` font files.
* [`index.html`](index.html) — Specimen page for previewing all features (colors, typography, spacing, and components).

## Preview

`index.html` is for previewing the features of the design system. Serve the root directory over HTTP so the local `Iosevka Web` font loads cleanly:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.
