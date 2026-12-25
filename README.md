# T3 Code Snow Theme

A custom theme for T3 Code that matches the stock light and dark themes, adds gently falling snow behind the conversation, builds snow drifts along the prompt box, user message bubbles, and thread details card, and lets you gradually clear drifts by hovering over them.

## Features

- **Matches stock T3 Code** in both light and dark modes.
- **Falling snow** rendered with two parallax SVG flake layers behind chat messages.
- **Accumulating snow drifts** on top of the prompt box, user message bubbles, and thread details card that gradually build up over ~4 minutes.
- **Gradual hover-to-melt** — hovering over a user message bubble, the prompt box, or the thread details card slowly melts its snow drift (~2.6s to fully clear, so brief passes shave off a little at a time); moving away lets it slowly rebuild over ~3 minutes.
- **Reduced motion support** via `prefers-reduced-motion: reduce` (pauses snowfall, transitions, and shows the drifts statically).
- **Low overhead surfaces** — disables backdrop blur on the prompt box and thread details card so falling flakes behind them don't trigger continuous blur recomputation.
- **Survives app updates** — installed as a standalone user theme file outside the app bundle.

## Installation

### Install via GUI

1. Download [`snow.json`](https://raw.githubusercontent.com/johnnymayodev/T3-Code-Snow-Theme/main/snow.json) (or copy its contents).
2. In T3 Code, open **Settings** → **Appearance**.
3. Click **Add theme**.
4. Under **or import a file**, do one of the following:
   - Click **Choose files** and select `snow.json` (or drag and drop `snow.json` onto the **Theme file** area).
   - Or paste the contents of `snow.json` into the **Theme JSON** box.
5. Click **Add theme** at the bottom of the dialog. **Snow** will be added and selected automatically.

### Install via terminal (macOS / Linux)

```bash
mkdir -p ~/.t3/userdata/themes
curl -fsSL https://raw.githubusercontent.com/johnnymayodev/T3-Code-Snow-Theme/main/snow.json -o ~/.t3/userdata/themes/snow.json
```

Or manually place [`snow.json`](./snow.json) into `~/.t3/userdata/themes/snow.json`.

## Usage

- **Turn on:** Press `Cmd+Option+A` (or run **Change theme** from the command palette) and select **Snow**.
- **Turn off:** Open the theme picker and switch back to **T3 Code** (or any other theme).

## Notes

- Because the buildup is CSS-driven, the snow drift resets whenever the prompt box is remounted (for example, after a reload).
- The falling snow animates continuously while the theme is active; switch back to another theme if you want to reduce idle GPU/battery usage.
