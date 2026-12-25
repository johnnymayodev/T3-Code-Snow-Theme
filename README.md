# T3 Code Snow Theme

A custom theme for T3 Code that matches the stock light and dark themes, adds gently falling snow behind the conversation, and builds a snow drift along the top edge of the prompt box.

## Features

- **Matches stock T3 Code** in both light and dark modes.
- **Falling snow** rendered with two parallax SVG flake layers behind chat messages.
- **Accumulating snow drift** along the top of the prompt box that gradually builds up over ~4 minutes.
- **Reduced motion support** via `prefers-reduced-motion: reduce` (pauses snowfall and shows the drift statically).
- **Low overhead composer** — disables backdrop blur on the prompt box so falling flakes behind it don't trigger continuous blur recomputation.
- **Survives app updates** — installed as a standalone user theme file outside the app bundle.

## Installation

### Quick install (macOS / Linux)

```bash
mkdir -p ~/.t3/userdata/themes
curl -fsSL https://raw.githubusercontent.com/johnnymayodev/T3-Code-Snow-Theme/main/snow.json -o ~/.t3/userdata/themes/snow.json
```

### Manual install

Download [`snow.json`](./snow.json) and place it in your T3 Code themes directory:

```text
~/.t3/userdata/themes/snow.json
```

## Usage

- **Turn on:** Press `Cmd+Option+A` (or run **Change theme** from the command palette) and select **Snow**.
- **Turn off:** Open the theme picker and switch back to **T3 Code** (or any other theme).

## Notes

- Because the buildup is CSS-driven, the snow drift resets whenever the prompt box is remounted (for example, after a reload).
- The falling snow animates continuously while the theme is active; switch back to another theme if you want to reduce idle GPU/battery usage.
