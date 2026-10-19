# Tintwork

An OKLCH palette studio for designers and brand teams. Enter one brand color, optionally add a secondary and tertiary, and Tintwork generates four theme palettes, scores color harmony and accessibility, and previews everything on a live mock UI.

## Features

- **Brand input**: one required Primary color (hex), plus optional Secondary and Tertiary slots. Each slot has manual hex entry, a color picker, a live swatch, shuffle (nudges hue, chroma and lightness slightly) and remove.
- **Color theory**: Analogous, Complementary, Split Complementary and Triadic. Drag the colors on the hue wheel, snap them to the selected theory, or apply one of the quick suggestions built from the primary.
- **Harmony score**: 0–100 fit against the selected theory, with notes on how far each color is from its ideal position and which theory the spacing is closest to.
- **Four themes in OKLCH**: Black, White, Dark Colored and Light Colored, each with 11 tokens (`--bg-dark`, `--bg`, `--bg-2`, `--text`, `--text-muted`, `--primary-v1/v2`, `--secondary-v1/v2`, `--tertiary-v1/v2`). Chroma is capped at the edge of the active gamut (Display P3 or sRGB) for each lightness.
- **Token editor**: hue, chroma and lightness sliders for every token. The chroma slider marks both the sRGB and Display P3 limits; the lightness slider shows the range that passes WCAG AA against the token's partners.
- **Side-by-side workspace**: the theme tokens and sliders sit on the left and the mock UI preview stays pinned on the right, so every edit is visible immediately.
- **Mock UI preview**: nav, hero, KPI cards, charts, activity list, form, pricing card and banner, all painted with the generated tokens, including derived hover states. Switch themes instantly and toggle desktop or mobile width.
- **Accessibility**: WCAG 2.2 AA/AAA contrast ratios and APCA Lc for text, buttons and accent graphics, with pass/warn/fail indicators, notes and one-click fixes.
- **Display P3**: generated and edited colors can go beyond sRGB into Display P3 and render in P3 on wide-gamut screens. Turn on **sRGB only** in the toolbar to cap every color at sRGB.
- **CSS export**: copy all themes (or just the current one) as OKLCH, closest HSL, or HEX. Colors beyond sRGB always come with an sRGB fallback (see below).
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

## Wide-gamut colors and fallbacks

With P3 allowed, any token whose chroma goes past sRGB is written with its Display P3 value in the theme block. An sRGB fallback (same lightness and hue, chroma reduced to the sRGB edge) follows at the end for screens that can't show P3:

```css
[data-theme="dark-colored"] {
  --primary-v1: oklch(65% 0.158 181.6); /* Display P3 · sRGB fallback below */
}

/* sRGB fallbacks: screens that cannot show Display P3 */
@media not (color-gamut: p3) {
  [data-theme="dark-colored"] {
    --primary-v1: oklch(65% 0.116 181.6);
  }
}
```

HSL and HEX exports write P3 colors as `color(display-p3 r g b)` and add a second fallback block, `@supports not (color: color(display-p3 0 0 0))`, for browsers without that syntax. The live preview follows the same rule. Contrast checks test both the P3 color and its fallback and report the lower ratio.

## Browser support

Requires `oklch()`, `color-mix()` and container queries (P3 rendering also needs a wide-gamut display): Chrome/Edge 111+, Safari 16.4+, Firefox 113+. Fonts load from Google Fonts with system fallbacks. Your last palette is saved in the browser's `localStorage`.

## License

MIT. See [LICENSE](LICENSE).
