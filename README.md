# Spin the Wheel

A random picker inspired by wheelofnames.com, built as a single self-contained HTML page (`index.html`). There is no server and no build step. Open the file in a browser, or use one of the published versions:

- Live site: https://nicoicon22.github.io/spin-the-wheel/
- claude.ai version: https://claude.ai/artifact/R3rk716UCuheSuzBdN5WPG

## Features

**Wheels**
- One wheel to start; **+ Add wheel** adds a second one (2 at most). The second wheel can't be removed once added.
- Each wheel has its own name, entries, colour palette and **Size** slider (160 to 900 px).
- Click a wheel or its **Spin** button to spin that wheel. **Spin all** (or Ctrl/Cmd + Enter) spins both together.
- Spin animation: the wheel slows down gradually, with a ticking sound and a pointer that flicks at each slice.

**Entries panel (right side)**
- One entry per line. Add `*N` after an entry (for example `Major *3`) to give it N times the slice size and N times the chance of winning.
- Switch between wheels and rename the selected wheel.
- Shuffle, Sort, Undo (up to 30 steps per wheel), Clear.
- **Hide panel / Show panel** in the header. Clicking a wheel's name chip under the wheel opens the panel on that wheel.

**Results**
- Winners are listed newest first, with the time, the slice colour and which wheel they came from.
- Shows the most-picked entry. Copy results (numbered list) or clear them. Keeps the last 500.

**Winner popup**
- Shows the winner, or both winners after Spin all, with confetti and a fanfare.
- **Close** and **Spin again**. Spin again spins the same wheel(s) again. Enter presses Spin again; Esc closes.

**Customize**
- Page title, spin time (1 to 20 seconds), colour palette per wheel (Carnival, Classic, Pastel, Ocean, Sunset, Ink).
- Sound on/off, confetti on/off, remove winners automatically when the popup closes.

**Other**
- Full screen button, light and dark themes, works on phones (layout stacks under 900 px), respects reduced-motion settings.

## How data is kept

Everything is saved in the viewer's own browser (`localStorage`, keys starting with `wheel:`): wheels, entries, sizes, palettes, settings, results and whether the panel is hidden. Nothing is sent anywhere, and other people opening the link see their own copy, not yours.

## Code map (index.html)

- `PAL`: colour palettes. `SAMPLES`: starter entries for new wheels.
- `parseLine` / `update`: turn entry text into slices (`segs`) with angles and colours.
- `build` / `chrome`: create the wheel elements and sync the header, panel and wheel chips.
- `draw`: draws one wheel on its canvas. `current`: which slice is under the pointer.
- `spin`: animates one or more wheels (ease-out over the spin time), then `showWin`.
- `showWin` / `renderWin` / `closeWin`: winner popup. `renderResults`: Results tab.
- `openCfg` / `applyCfg`: Customize dialog. `setPanel`: hide/show the side panel.
- Sounds are made with the Web Audio API (no audio files). Fonts: Fredoka and Nunito from Google Fonts.

## Change history (5 Dec 2026)

1. First version: one wheel, entries, results, winner popup, Customize.
2. Added a second wheel and a Size slider for each wheel.
3. Removed the Remove buttons under the wheels; capped at 2 wheels.
4. Removed the Remove / Remove all buttons from the winner popup.
5. Added a Spin again button to the winner popup.
6. Added Hide panel / Show panel to the header.
