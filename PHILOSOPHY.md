# Nova Design — Philosophy & Reference

> Dark-first (`#181818`), sharp (`border-radius: 0`), monospace-driven (`Iosevka Web`), accented with `#ffdd33`.

---

## 1. Core Principles

### Spend boldness in one place
Our visual boldness comes from the contrast between `#181818` charcoal and `#ffdd33` yellow, paired with razor-sharp `0` corners and `Iosevka Web`. Everything around it stays quiet: stepped dark surfaces (`#202020`, `#282828`), `1px` borders, and no drop shadows. Before shipping a screen, look for one decorative element you can remove.

### Visual structure is information
Borders, dividers, and numbering exist to organize content—not to decorate it:
* Use `1px` borders and surface contrast instead of soft shadows.
* Only use numbered prefixes (`01`, `02`, `03`) when the content is actually a sequence or ordered workflow.
* Never stack unnecessary eyebrow labels above every heading just to fill space.

### Single-family typographic discipline
* **One family (`Iosevka Web`):** Hierarchy comes from size, weight (`400` / `700`), line-height, and color (`--fg-primary` vs. `--fg-secondary` vs. `--fg-muted`)—not from mixing three fonts.
* **Readable floor:** Never go below `14px` (`0.875rem`).
* **Comfortable measure:** Keep prose under `65ch` (`--measure-prose`).
* **Aligned data:** Use `tabular-nums` (`.text-metric`) for counters, metrics, and tables.

---

## 2. Color Rules (60 / 30 / 10)

* **60% Quiet Surfaces:** `--bg-canvas` (`#181818`) and `--bg-surface` (`#202020`).
* **30% Structure & Secondary Text:** `--bg-elevated` (`#282828`), `--border-default` (`#333333`), `--fg-secondary` (`#a8a8a2`).
* **10% `#ffdd33` Accent:** Reserve yellow strictly for primary actions (`.btn-primary`), links, active indicators, `:focus-visible` rings, and `::selection` highlights.
* **Contrast rule:** Never put white text on `#ffdd33`. Always pair `#ffdd33` fills with `--fg-on-accent` (`#181818`).
* **Status separation:** `warning` uses warm orange (`#fb923c`) so it never gets confused with the `#ffdd33` brand accent.

---

## 3. Layout — Anchor Structure, Scroll Content

Every layout divides into two layers: **structural surfaces** and **content regions**.

**Structural surfaces** are elements whose purpose is orientation or control:
* Navigation panels and sidebars
* Breadcrumbs and page headings that show the current location (e.g., `> Home > Cart`)
* Tab bars and segment controls
* Toolbars and action bars (Filter, Sort, Add)
* Input and compose forms — the entry point to create or search
* Footers with shortcuts, help, or persistent global controls
* Status bars (connection state, sync state)

**Content regions** are the data between them: task lists, feeds, search results, item grids.

Structural surfaces must never move out of the viewport. They are the controls. Content regions scroll independently inside their own container using `overflow-y: auto`. If reaching a navigation section requires scrolling the navigation, the layout is wrong. If submitting a form requires scrolling past a list to reach it, the layout is wrong. The user must always know where they are and always have their controls within reach — no scrolling required.

### Zero layout shift on state changes
Hidden or conditional elements—form validation errors, status messages, loading indicators, tooltips—must never push surrounding UI around when they appear or disappear. Prevent reflow in one of two ways:
* **Reserve the space upfront:** Give inline slots (such as field-level error or helper text) a fixed `min-height` so the form geometry never jumps when an error renders.
* **Render out of flow:** Place transient feedback (toasts, popovers, floating alerts) in an overlay layer (`position: fixed` or `absolute` using `--z-*` tokens) rather than injecting it into document flow.

The same applies to `:hover` and `:focus` states: never change `border-width`, `padding`, or `font-weight` in a way that shifts neighboring elements.

---

## 4. Motion & Interaction

* **Answer the user, don't perform:** Use fast, subtle transitions (`120ms ease`) for hover, focus, and state changes. Avoid scattered scroll-reveal animations on every card.
* **Keyboard & selection first-class:** Every interactive element must show a clear `:focus-visible` ring (`#ffdd33`), and text selection uses `#ffdd33` with `#181818` text.

---

## 5. UI Writing & Microcopy

Words are design content, not filler:
* **User's language, not system internals:** Name things by what the user does (*"Notifications"*, not *"Webhook Config"*).
* **Active, verb-first CTAs:** Say what happens (*"Save changes"*, not *"Submit"*). Keep the same verb across the flow (*"Publish"* → *"Published"*).
* **Actionable errors:** State what went wrong and how to fix it. Don't apologize or write vague copy.
* **Sentence case:** Default to sentence case for headings, labels, and buttons unless a token explicitly calls for uppercase (e.g., `.badge`).

---

## 6. Anti-Patterns ("Never Do")

* No rounded corners (`border-radius` stays `0`).
* No soft gray drop shadows (`box-shadow` decoration).
* No single-word color/italic highlights inside headings.
* No gratuitous `→` arrows appended to every link or button.
* No hardcoded hex values in components—always reference [styles/tokens.css](styles/tokens.css).
* No layout where navigating a panel or reaching a form requires scrolling.
* No layout shift when conditional UI appears (reserve space for inline errors or float them out of flow).

---

## 7. File Map

* [styles/tokens.css](styles/tokens.css) — Colors, `Iosevka Web` font tokens, type scale, `4px` spacing scale, `0` radius, containers, `z-index`.
* [styles/base.css](styles/base.css) — Reset, dark-first `body` defaults, `:focus-visible`, `::selection`.
* [styles/typography.css](styles/typography.css) — `h1–h4`, `p`, `blockquote`, `label`, `a`, `code`, and `.text-*` role classes.
* [styles/components.css](styles/components.css) — `.btn`, `.card`, `.input`/`.textarea`/`.select`, `.badge`.
* [styles/index.css](styles/index.css) — Single entry point importing `iosevka.css` and all stylesheets in order.
* [index.html](index.html) — Live specimen page for previewing the full system.
