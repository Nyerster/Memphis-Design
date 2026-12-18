# Memphis Design System — Layout & UI Standards

This document is the shared source of truth for spacing, sizing, typography, color, and component consistency across Memphis products. Apply it to every new screen and every revision. Do not invent local spacing values when a token already exists.

## 1. Design direction

- Visual language: **Luxury Dark Technology**.
- Deep near-black green surfaces, restrained muted-green accent, precise geometry.
- Clean, dense layouts. Avoid oversized empty areas, oversized gaps, decorative clutter, excessive cards, and unnecessary gradients/glows.
- Accent color is for primary actions, selected states, and small emphasis only.
- Components should feel related across Launcher, Control, and future Memphis applications, without forcing every product into the same page layout.

## 2. Color tokens

| Token | Hex | Usage |
|---|---|---|
| canvas | `#0B0D0C` | Main application background |
| sidebar | `#0E1110` | Navigation rail/sidebar |
| surface-primary | `#141816` | Main panels and cards |
| surface-raised | `#191F1C` | Raised controls and nested surfaces |
| surface-hover | `#202824` | Hovered surfaces |
| border-subtle | `#252D29` | Default separators and borders |
| border-strong | `#35423B` | Focused/emphasized borders |
| text-primary | `#F1F4F1` | Main text |
| text-secondary | `#A0AAA3` | Supporting text |
| text-muted | `#69756D` | Muted metadata |
| accent-primary | `#477C69` | Primary accent |
| accent-soft | `#20382F` | Soft accent surface |
| success | `#70A98A` | Success status |
| warning | `#C9A66A` | Warning status |
| danger | `#C97878` | Error/destructive status |
| info | `#8BA6A0` | Informational status |

Do not introduce a new accent or background color for an individual screen without a deliberate system-wide decision.

## 3. Spacing scale

Use a 4 px base unit. Preferred spacing tokens:

| Token | Value | Typical use |
|---|---:|---|
| 1 | 4 px | Icon/text micro-gap |
| 2 | 8 px | Tight control spacing |
| 3 | 12 px | Compact internal spacing |
| 4 | 16 px | Standard control gap |
| 5 | 20 px | Compact card gap |
| 6 | 24 px | Standard card/panel padding and grid gap |
| 8 | 32 px | Large internal separation |
| 10 | 40 px | Main content edge gutter |

Rules:
- Prefer these values. Do not use arbitrary values such as 27, 38, 53 px unless geometry genuinely requires them.
- Main content on a 1920×1080 desktop frame starts 40 px after the sidebar and ends 40 px before the window edge.
- Standard gap between peer cards/panels: **24 px**. Compact card gap: **16 px**. Never leave 30–60 px gaps between cards without a clear hierarchy reason.
- Standard panel inner padding: **24 px**. Dense panels may use 20 px; large hero panels may use 32 px.
- Related label/value pairs: 8 px. Separate form fields: 16–20 px. Separate sections: 24–32 px.
- Page title group: eyebrow-to-title 8 px; title-to-subtitle 8–12 px; subtitle-to-content 28–32 px.
- Align panel edges and card rows to a shared grid. Do not independently nudge elements by eye.

## 4. Desktop layout grid

Reference design frame: **1920×1080**.

- Sidebar width: **300 px**.
- Main content left edge: **x = 340 px** (40 px after sidebar).
- Main content right edge: **x = 1880 px** (40 px from right edge).
- Usable content width: **1540 px**.
- Use a consistent 24 px gutter between columns unless a compact layout is explicitly required.
- Two-column panels should share aligned top and bottom edges where practical.
- Three-card rows should have equal card widths and equal gaps; calculate widths from the available content width rather than guessing.
- Keep content vertically balanced. Avoid pushing the only useful content into a small area while leaving large unused bands.
- Page-level headings, panels, tables, and card grids should share the same left alignment.

For other window sizes, preserve the same tokens and hierarchy. Scale/reflow the grid; do not scale spacing randomly.

## 5. Component geometry

- Corner radius: 5 px (small controls), 8 px (standard controls), 12 px (cards/panels), 16 px (large modal/special surfaces).
- Icon sizes: 16, 18, or 20 px. Center icons precisely in their hit areas.
- Standard button height: 40–44 px. Prominent primary action: 48–52 px. Use larger heights only when the design clearly requires it.
- Inputs: 44–48 px high.
- Sidebar navigation item: consistent height and horizontal padding across all pages.
- Borders: 1 px, subtle by default. Do not outline every nested element.
- Card contents must use consistent inner padding and align to a shared baseline.
- Avoid nested cards unless there is a clear information hierarchy.

## 6. Typography

- Typeface: **Manrope**.
- Page title: 30–34 px, semibold/bold.
- Section title: 18–20 px, semibold.
- Card title: 15–17 px, semibold.
- Body: 14–15 px, regular.
- Supporting text: 12–13 px.
- Small metadata/eyebrow: 10–11 px, medium/semibold, restrained letter spacing.
- Keep text colors consistent with the color tokens. Do not use muted text for essential information.

## 7. Interaction and motion

- Hover: subtle surface shift and restrained accent/border emphasis.
- Focus: clearly visible, consistent accent outline or border.
- Press: short, controlled feedback; no exaggerated scale bounce.
- Panels, menus, and dialogs: smooth, brief transitions with consistent easing.
- Loading: quiet progress indication; avoid distracting perpetual glow.
- Motion should communicate state, not decorate empty space.

## 8. Consistency checklist — required before finishing any screen

- [ ] Uses the shared color tokens; no one-off palette.
- [ ] Uses the 4 px spacing scale.
- [ ] Main content respects the 40 px desktop edge gutters.
- [ ] Peer cards use equal dimensions and consistent 16/24 px gaps.
- [ ] Panel padding is consistent (normally 24 px).
- [ ] Headings and content align to the same grid.
- [ ] Icons are optically and geometrically centered.
- [ ] Same component types have the same dimensions and states across screens.
- [ ] No unexplained large empty spaces or oversized margins.
- [ ] No unrequested widgets, cards, labels, or decorative elements.
- [ ] Check the actual rendered screen at the target size before calling the design finished.

## 9. Decision rule

When a screen appears inconsistent, fix the layout using these shared tokens first. Do not create a new spacing, radius, typography, or color rule for one screen just to make it fit. If a genuine exception is needed, document it here so every Memphis screen can follow the same rule.
