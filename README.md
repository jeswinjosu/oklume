# Tintwork

An OKLCH palette studio for designers and brand teams. Enter one brand color, optionally add a secondary and tertiary, and Tintwork generates four theme palettes, scores color harmony and accessibility, and previews everything on a live mock UI.


## Features

- **Brand input**: one required Primary color (hex), plus optional Secondary and Tertiary slots. Each slot has manual hex entry, a color picker, a live swatch, shuffle (nudges hue, chroma and lightness slightly) and remove.
- **Color theory**: Analogous, Complementary, Split Complementary and Triadic. Drag the colors on the hue wheel, snap them to the selected theory, or apply one of the quick suggestions built from the primary.
- **Harmony score**: 0–100 fit against the selected theory, with notes on how far each color is from its ideal position and which theory the spacing is closest to.
- **Four themes in OKLCH**: Black, White, Dark Colored and Light Colored, each with 11 tokens (`--bg-dark`, `--bg`, `--bg-2`, `--text`, `--text-muted`, `--primary-v1/v2`, `--secondary-v1/v2`, `--tertiary-v1/v2`). Chroma is capped at the sRGB limit for each lightness.
- **Token editor**: hue, chroma and lightness sliders for every token. The chroma slider marks the sRGB gamut limit; the lightness slider shows the range that passes WCAG AA against the token's partners.
- **Mock UI preview**: nav, hero, KPI cards, charts, activity list, form, pricing card and banner, all painted with the generated tokens, including derived hover states. Switch themes instantly and toggle desktop or mobile width.
- **Accessibility**: WCAG 2.2 AA/AAA contrast ratios and APCA Lc for text, buttons and accent graphics, with pass/warn/fail indicators, notes and one-click fixes.
- **CSS export**: copy all themes (or just the current one) as OKLCH, closest HSL, or HEX.
- **Undo / Redo**: up to 3 steps each way (⌘Z / ⇧⌘Z or Ctrl+Z / Ctrl+Y).

## Theme lightness values

| Token | Black | White | Dark Colored | Light Colored |
|---|---|---|---|---|
| `--bg-dark` | 0% | 94% | 0% | 94% |
| `--bg` | 14% | 98% | 10% | 98% |
| `--bg-2` | 10% | 90% | 10% | 90% |
| `--text` | 95% | 5% | 95% | 5% |
| `--text-muted` | 70% | 30% | 70% | 30% |
| `--primary-v1` | 65% | 35% | 65% | 35% |
| `--primary-v2` | 10% | 90% | 10% | 90% |
| `--secondary-v1` / `--tertiary-v1` | 10% | 90% | 10% | 90% |
| `--secondary-v2` / `--tertiary-v2` | 50% | 50% | 50% | 50% |

Black and White use zero hue and chroma for surfaces and text. The colored themes take hue and chroma from the primary. Brand tokens take hue and chroma from their own slot, or fall back to zero chroma when that slot isn't set.

## Browser support

Requires `oklch()`, `color-mix()` and container queries: Chrome/Edge 111+, Safari 16.4+, Firefox 113+. Fonts load from Google Fonts with system fallbacks. Your last palette is saved in the browser's `localStorage`.

