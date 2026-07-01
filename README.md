# Claude Code Themes

Accessible color themes for [Claude Code](https://code.claude.com), built in the **OKLCH** color space and tuned for readable contrast that stays comfortable over long terminal sessions.

Each theme is a small JSON file that overrides Claude Code's color tokens on top of a `dark` or `light` base preset — no build step, drop it in and switch with `/theme`.

![The Claude Code /theme picker showing the collection — 001-D · Mars, 001-L · Mercury and more — with a live diff preview](assets/cover.png)

## Themes

| Code | Name | Mode | Signature | Background |
|------|------|------|-----------|------------|
| `001-D` | **Mars** | Dark | warm coral | `#121313` |
| `001-L` | **Mercury** | Light | neon blue | `#ffffff` |

- **Mars** — a calm near-black backdrop with a warm coral accent and a balanced multi-hue palette. Every foreground role clears normal-text contrast; comfortable for all-day dark-mode use.
- **Mercury** — a bright, high-energy light theme with a neon-blue accent. Body text is extremely legible; accents lean vivid.

More of the collection (Neptune, Uranus, Earth, Europa, Iris, Veil, Venus…) will land here over time.

## Design principles

- **OKLCH-based.** Colors are chosen in a perceptually-uniform space, so a color's lightness matches its *perceived* brightness and its hue stays stable across the light/dark range. That makes contrast predictable and keeps palettes even instead of having one color visually scream.
- **Contrast-checked.** Text and UI roles are measured with **APCA** (and cross-checked against WCAG 2). Dark themes keep body text and accents comfortably above the readable threshold; light themes keep body text very high-contrast.
- **Balanced chroma.** Accent colors are kept at similar lightness and a consistent share of each hue's maximum chroma, so no single color dominates or vibrates against the background.
- **sRGB-safe.** All values are clamped to the sRGB gamut, so they render identically across terminals (no wide-gamut surprises).

## Install

Pick either method.

### 1 · As local themes (just for you)

Following the [custom theme docs](https://code.claude.com/docs/en/terminal-config#create-a-custom-theme):

```bash
mkdir -p ~/.claude/themes
cp themes/*.json ~/.claude/themes/
```

Then in Claude Code run `/theme` and choose **001-D · Mars** or **001-L · Mercury**. They appear in the picker tagged `(custom)`.

### 2 · As a plugin (shareable / global)

This repo is a valid Claude Code plugin — a [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) manifest pointing at `themes/`, per the [plugin themes docs](https://code.claude.com/docs/en/plugins-reference#themes). Load it by placing the repo under a skills directory:

```bash
# available in every project:
git clone https://github.com/Shahfarzane/claude-code-themes ~/.claude/skills/claude-code-themes
# …or per-project: clone into <your-project>/.claude/skills/
```

Then run `/reload-plugins` (or restart Claude Code) and open `/theme`. Plugin themes appear tagged `(from claude-code-themes)`.

> New plugins register most reliably on a fresh start — if a theme doesn't show after `/reload-plugins`, restart Claude Code.

## Theme format

A Claude Code theme is JSON with three keys:

```json
{
  "name": "001-D · Mars — warm coral",
  "base": "dark",
  "overrides": {
    "background": "#121313",
    "text": "#dfe0e0",
    "claude": "#fc9d7d"
  }
}
```

- **`name`** — the label shown in `/theme`.
- **`base`** — `dark` \| `light` (also `dark-daltonized`, `light-daltonized`, `dark-ansi`, `light-ansi`). Supplies every token you don't override.
- **`overrides`** — a **sparse** map of color token → color. Accepts any color string Claude Code can parse (hex, `rgb(...)`, `hsl(...)`); these themes use hex.

Tokens worth knowing:

| Token | Used for |
|---|---|
| `background`, `text`, `inverseText` | main surface / body text / text on colored fills |
| `claude` | the `●` marker, spinner, prompt accent (the signature color) |
| `success`, `error`, `warning` | status text and diff gutters |
| `suggestion`, `permission`, `planMode`, `autoAccept` | hints and the mode indicators |
| `diffAdded` / `diffRemoved` (+ `…Dimmed`, `…Word`) | diff line and word-level backgrounds |
| `subtle`, `inactive`, `promptBorder`, `bashBorder` | dimmed text, dividers, input border |

Anything not listed inherits from `base`.

## Palettes & contrast

`Lc` is the **APCA** lightness-contrast of each color against the theme background. Reference: normal text passes at **≥ 60**, large text at **≥ 45**, UI/graphical objects at **≥ 30**. Diff rows report body-text contrast on the tint.

### 001-D · Mars — warm coral (dark)

| Token | Hex | OKLCH | APCA Lc |
|---|---|---|---|
| text | `#dfe0e0` | `oklch(0.906 0.001 197)` | 87 |
| claude | `#fc9d7d` | `oklch(0.786 0.122 39)` | 62 |
| success | `#68d56f` | `oklch(0.785 0.173 145)` | 67 |
| error | `#eca39d` | `oklch(0.785 0.088 25)` | 62 |
| warning | `#e4ae5f` | `oklch(0.785 0.115 75)` | 63 |
| suggestion | `#98bceb` | `oklch(0.786 0.078 255)` | 64 |
| planMode | `#68cccb` | `oklch(0.785 0.094 195)` | 66 |
| autoAccept | `#ec96e4` | `oklch(0.785 0.142 330)` | 61 |
| subtle | `#979ca3` | `oklch(0.691 0.012 257)` | 48 |
| diffAdded | `#253225` | `oklch(0.301 0.029 145)` | 83 (text on) |
| diffRemoved | `#402523` | `oklch(0.299 0.042 24)` | 83 (text on) |

Every foreground role clears **Lc 60** (normal text); `subtle` sits at 48 by design as the dimmed secondary tone.

### 001-L · Mercury — neon blue (light)

| Token | Hex | OKLCH | APCA Lc |
|---|---|---|---|
| text | `#0a0a0a` | `oklch(0.145 0 90)` | 106 |
| claude | `#33a7ff` | `oklch(0.706 0.163 247)` | 50 |
| success | `#00ab6c` | `oklch(0.653 0.152 158)` | 56 |
| error | `#e91e2e` | `oklch(0.597 0.230 25)` | 69 |
| warning | `#e8b600` | `oklch(0.799 0.163 89)` | 36 |
| suggestion | `#33a7ff` | `oklch(0.706 0.163 247)` | 50 |
| planMode | `#00a6d0` | `oklch(0.674 0.127 224)` | 54 |
| autoAccept | `#cc1596` | `oklch(0.569 0.233 345)` | 73 |
| subtle | `#737373` | `oklch(0.556 0 90)` | 73 |
| diffAdded | `#cceee2` | `oklch(0.921 0.039 172)` | 91 (text on) |
| diffRemoved | `#fbd2d5` | `oklch(0.899 0.046 13)` | 85 (text on) |

Mercury is intentionally vibrant: body text is very high-contrast (Lc 106) and diff/text stays clear, but several accents (the blue accent, `warning`) are tuned for vividness and read as large-text / UI accents rather than clearing the strict normal-text bar. If you want a light theme with every accent at Lc ≥ 60, that variant is on the roadmap.

## Roadmap

- [ ] Add the rest of the collection (Neptune, Uranus, Earth, Europa, Iris, Veil, Venus)
- [ ] A fully AA-normal light variant
- [ ] Publish as a plugin marketplace for one-command `/plugin install`

## License

[MIT](LICENSE) © Shahfarzane
