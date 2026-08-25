# Appearance and Branding

StarryBio’s appearance is configured through `theme`, `layout`, `animation`, and `footer` in `config/starrybio.config.ts`. Built-in theme presets supply the actual palette tokens; an accent override changes the theme accent without requiring CSS edits.

## Pick a theme

```ts
theme: {
  preset: 'aurora',
  accent: '#6ee7b7',
  buttonStyle: 'glass',
  background: 'starfield',
  animationIntensity: 'normal',
},
```

Supported presets are:

| Preset         | Useful starting point                                        |
| -------------- | ------------------------------------------------------------ |
| `nebula`       | Purple space palette.                                        |
| `midnight`     | The default dark blue/gray palette.                          |
| `classic-blue` | The renamed v2 Bright-style blue gradient.                   |
| `aurora`       | Green, aurora-like palette.                                  |
| `eclipse`      | Pink/red dark palette.                                       |
| `cosmic-gold`  | Warm gold dark palette.                                      |
| `minimal`      | Light, restrained palette; defaults to a minimal background. |
| `terminal`     | High-contrast green terminal presentation.                   |

Set `theme: 'aurora'` when a preset is all you need. Use the object form to override it. `accent` must be a hex color: `#RGB`, `#RRGGBB`, or `#RRGGBBAA`.

`mode` accepts `dark` or `light`; it is emitted as a document attribute. The bundled palette tokens are determined by the selected preset, and StarryBio does not automatically switch themes based on the visitor’s operating-system preference. `minimal` is the only preset that defaults to `light`; all other presets default to `dark`.

## Change cards, background, and movement

### Button style

`theme.buttonStyle` affects link controls, featured cards, and generated-download actions:

- `glass` — default translucent presentation.
- `solid` — blends the accent into the control background.
- `outline` — transparent controls with an outline.
- `minimal` — low-emphasis controls without the normal shadow.
- `terminal` — square-ish terminal controls without the normal shadow.

### Background

`theme.background` accepts:

- `starfield` — preset background plus the animated star canvas.
- `gradient` — uses the preset’s background gradient without the star canvas styling.
- `minimal` — a flat preset background.

### Motion

`theme.animationIntensity` controls the starfield’s base intensity: `none`, `subtle`, `normal`, or `high`. It combines with the optional numeric multipliers:

```ts
animation: {
  starMultiplier: 0.7,
  shootingStarMultiplier: 0.25,
},
```

Set either multiplier to `0` to remove that effect. StarryBio respects `prefers-reduced-motion`: visitors who request reduced motion receive a static, reduced visual treatment and no shooting stars. Use `none` or zero multipliers when you want the site itself to be quiet for everyone.

## Choose the page layout

```ts
layout: {
  mode: 'portfolio',
  linkStyle: 'cards',
  profilePosition: 'top',
  featuredPosition: 'above-links',
},
```

| `layout.mode`  | Current behavior on a wide screen                                                       |
| -------------- | --------------------------------------------------------------------------------------- |
| `centered`     | Default centered profile card.                                                          |
| `split-screen` | Profile header/actions in a left column; sections and featured cards in a right column. |
| `profile-card` | A narrower profile-card width.                                                          |
| `compact`      | A smaller card and profile image.                                                       |
| `creator-grid` | Wider card with sections arranged in two columns.                                       |
| `portfolio`    | Wider two-column sections plus two-column featured cards.                               |
| `terminal`     | Wider, left-aligned monospace card with a prompt before the name.                       |

`creator-grid`, `portfolio`, and `split-screen` collapse to a single-column mobile layout below the project’s responsive breakpoint. `profilePosition` accepts `top` or `left`; it is part of the supported configuration contract, though the current stock layout modes provide the visible positioning behavior described above. Test the result you choose rather than assuming every combination creates a distinct layout.

`linkStyle` accepts `cards`, `buttons`, `minimal`, or `terminal`. The current stock stylesheet does not define separate visual rules for those values; the visible control treatment comes from `theme.buttonStyle`. It remains part of the supported configuration contract and is available for a customized stylesheet. Use matching `terminal` values if you extend the terminal presentation.

`featuredPosition` is reliable and direct:

- `above-links` is the default and places featured cards before sections.
- `below-links` puts the same cards after all sections.

## Footer and built-in attribution

```ts
footer: {
  copyright: '© {year} Morgan Lee',
},
```

`{year}` is replaced with the current build-time year. If you omit `footer.copyright`, the page shows `© <current year> StarryBio`.

The stock page also includes a separate “Powered by StarryBio v…” link. The user-facing configuration only changes the copyright text; removing or changing the separate attribution requires a source modification in `src/components/ProfileCard.astro`. See [Architecture and Customization](Architecture-and-Customization).

## Practical review

1. Start `pnpm dev` and test the selected theme in both a wide and a narrow window.
2. Use the browser’s reduced-motion emulation or operating-system setting to confirm the page remains usable without animation.
3. Check text contrast after an accent change, especially with `solid` buttons.
4. If the result needs a new preset, layout behavior, or CSS change rather than configuration, use the developer guidance in [Architecture and Customization](Architecture-and-Customization).

Related: [Managing Content](Managing-Content) controls what the layout contains, while [SEO and Analytics](SEO-and-Analytics) controls the browser theme-color metadata.
