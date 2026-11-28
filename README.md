# OKlume

An OKLCH palette studio for designers and brand teams. Enter one brand color, optionally add a secondary and tertiary, and OKlume generates four theme palettes, scores color harmony and accessibility, and previews everything on a live mock UI.

## Features

- **Brand input**: one required Primary color (hex). Secondary and Tertiary are optional and only appear when you add them. Each slot has manual hex entry, a color picker, a live swatch, shuffle (nudges hue, chroma and lightness slightly) and remove.
- **Color theory**: Analogous, Complementary, Split Complementary and Triadic. Drag the colors on the hue wheel, snap them to the selected theory, or apply one of the quick suggestions built from the primary.
- **Harmony score**: 0–100 fit against the selected theory, with notes on how far each color is from its ideal position and which theory the spacing is closest to.
- **Four themes in OKLCH**: Black, White, Dark Colored and Light Colored, each with 11 tokens (`--bg-dark`, `--bg`, `--bg-2`, `--text`, `--text-muted`, `--primary-v1/v2`, `--secondary-v1/v2`, `--tertiary-v1/v2`).
- **Side-by-side workspace**: theme tokens and sliders on the left, the mock UI preview pinned on the right, so every edit is visible immediately.
- **Four sections**: Pick your brand colors, Themes and Tuning, Contrast scores, and Copy or Save. Hover the **?** next to each heading for a short explanation.
- **Token editor**: hue, chroma and lightness sliders for every token. The chroma slider marks both the sRGB and Display P3 limits; the lightness slider shows the range that passes WCAG AA against the token's partners.
- **Display P3**: colors can go beyond sRGB into Display P3 and render in P3 on wide-gamut screens. Turn on **sRGB only** in the toolbar to cap every color at sRGB.
- **Mock UI preview**: nav, hero, KPI cards, charts, activity list, form, pricing card and banner, all painted with the generated tokens, including derived hover states. Hovered cards get a border 10 lightness points away from `--bg-2` (lighter in dark themes, darker in light themes) and a soft shadow of `--primary-v2` at 90% opacity. Switch themes instantly and toggle desktop or mobile width.
- **Accessibility**: WCAG 2.2 AA/AAA contrast ratios and APCA Lc for text, buttons and accent graphics, with pass/warn/fail indicators, notes and one-click fixes.
- **CSS export**: copy all themes (or just the current one) as OKLCH, closest HSL, or HEX. Colors beyond sRGB always come with an sRGB fallback (see below). Tick **Hover tokens** to add the derived hover colors: `--primary-hover`, `--secondary-hover`, `--card-hover-border` and `--card-hover-shadow`. These are not part of the 11 theme tokens and are not listed with them.
- **SVG export**: **Download SVG** asks whether to fill the color tiles in **OKLCH** (oklch() values, including Display P3, best for browsers and code) or **HEX** (sRGB hex with P3 colors using their fallback, which design apps like Figma, Illustrator, Sketch and Inkscape can read). Either way the file has every token as a tile with its name, OKLCH value, HEX/HSL (or sRGB fallback) and usage as real, editable text. Each tile is its own named group. It follows the All themes / Current setting.
- **Presets**: save up to 3 palettes (all colors, theory, tuned token values and gamut) and load, replace or delete them later. Presets live in your browser's `localStorage`, so they stay on that browser and device only.



## Default theme lightness values

| Token | Black | White | Dark Colored | Light Colored |
|---|---|---|---|---|
| `--bg-dark` | 14% | 95% | 14% | 95% |
| `--bg` | 16% | 98% | 16% | 98% |
| `--bg-2` | 24% | 90% | 24% | 90% |
| `--text` | 95% | 5% | 95% | 5% |
| `--text-muted` | 70% | 30% | 70% | 30% |
| `--primary-v1` | 80% | 52% | 80% | 52% |
| `--primary-v2` | 20% | 96% | 20% | 96% |
| `--secondary-v1` / `--tertiary-v1` | 20% | 96% | 20% | 96% |
| `--secondary-v2` / `--tertiary-v2` | 65% | 67% | 65% | 67% |

Black and White use zero hue and chroma for surfaces and text. The colored themes take hue and chroma from the primary. Brand tokens take hue and chroma from their own slot, or fall back to zero chroma when that slot isn't set. Chroma is capped at the edge of the active gamut (Display P3 or sRGB) for each lightness.

The `-v1` secondary and tertiary tints track `--primary-v2`. The `-v2` accents keep their earlier relationship to `--primary-v1`: 15 points lighter or darker, toward the background.

## Wide-gamut colors and fallbacks

With P3 allowed, any token whose chroma goes past sRGB is written with its Display P3 value in the theme block. An sRGB fallback (same lightness and hue, chroma reduced to the sRGB edge) follows at the end for screens that can't show P3:

```css
[data-theme="dark-colored"] {
  --primary-v1: oklch(80% 0.263 156.9); /* Display P3 · sRGB fallback below */
}

/* sRGB fallbacks: screens that cannot show Display P3 */
@media not (color-gamut: p3) {
  [data-theme="dark-colored"] {
    --primary-v1: oklch(80% 0.190 156.9);
  }
}
```

HSL and HEX exports write P3 colors as `color(display-p3 r g b)` and add a second fallback block, `@supports not (color: color(display-p3 0 0 0))`, for browsers without that syntax. The live preview follows the same rule. Contrast checks test both the P3 color and its fallback and report the lower ratio. In the SVG export, the OKLCH version keeps the P3 color on each tile and the HEX version uses the sRGB fallback.


## Browser support

Fonts are [General Sans](https://www.fontshare.com/fonts/general-sans) from Fontshare (ITF Free Font License) and [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) from Google Fonts.

Requires `oklch()`, `color-mix()` and container queries: Chrome/Edge 111+, Safari 16.4+, Firefox 113+. P3 rendering also needs a wide-gamut display. Your current palette and presets are saved in the browser's `localStorage`.

## License

MIT. See [LICENSE](LICENSE).
