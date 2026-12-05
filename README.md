# Spin the Wheel

A random picker inspired by wheelofnames.com, built as a single self-contained HTML page (`index.html`). There is no server and no build step. Open the file in a browser, or use one of the published versions:

- Live site: https://nicoicon22.github.io/spin-the-wheel/
- claude.ai version: https://claude.ai/artifact/R3rk716UCuheSuzBdN5WPG
- GitHub repository: https://github.com/NicoIcon22/spin-the-wheel

## Features

**Wheels**
- First visit starts with two wheels: **Pitches** (A, A#/Bb, B, C, C#/Db, D, Eb/D#, E, F, F#/Gb, G, G#/Ab) and **Chords** (Major, Minor, Dominant). If you only have one wheel (for example after loading a one-wheel setup), **+ Add wheel** adds a second one (2 at most).
- On phones (screens up to 600 px wide) the wheels open at 340 px; the Size control still works.
- Each wheel has its own name, entries, colour palette, spin time and remove-winners setting. One **Size** control under the wheels (160 to 900 px) resizes all wheels together: drag the slider, or use the arrow buttons beside it to change the size 1 px at a time (hold an arrow to keep going).
- Click a wheel or its **Spin** button to spin that wheel. **Spin** (the big button just below the wheels, or Ctrl/Cmd + Enter) spins both together.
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
- Shows the winner, or both winners after Spin, with confetti and a fanfare.
- **Close** and **Spin again**. Spin again spins the same wheel(s) again. Enter (or Ctrl/Cmd + Enter) presses Spin again; Esc closes.
- Optional (in Customize): **Close the winner message automatically** after 1 to 30 seconds, with a countdown in the message, and **Then spin again automatically**, which keeps spinning the same wheel(s) in a loop. Press **Close** or Esc to stop the loop.

**Save / Load**
- Save the current wheels (names, entries, sizes, colours, spin times, remove-winners settings and the page title) under a name, and load any saved setup later. Saving with an existing name updates it.
- Loading a setup replaces the current wheels. If the current wheels weren't saved, they're kept first as “Before loading”.
- Backup and move: **Copy code** / **Load from code**, **Download file** / **Open file** (.json). Use these to move setups between browsers, or between the claude.ai page and the GitHub Pages site. (Download file is hidden inside claude.ai, where downloads are blocked.)

**Customize**
- Pick a wheel at the top (for example **Pitches** or **Chords**). Changes in **Settings for …** apply only to that wheel: wheel name, spin time (1 to 20 seconds), colour palette (Carnival, Classic, Pastel, Ocean, Sunset, Ink) and remove winners automatically.
- **All wheels**: page title, sound on/off, confetti on/off, show the Spin button in Clean view, close the winner message automatically after N seconds, then spin again automatically.

**Clean view**
- **Clean view** (the yellow button at the start of the header) hides the title, buttons, panel, Size control and wheel names, leaving just the wheels (with their own Spin buttons in the centre) and a big **SPIN** button between the two wheels that spins both. With only one wheel, the Spin button sits below it. After 2 seconds without moving the mouse, the corner **Show controls** button and the mouse pointer fade out too.
- To hide the big SPIN button as well, turn off **Show the Spin button in Clean view** in Customize. You can still spin by clicking a wheel or pressing Ctrl/Cmd + Enter.
- Press Esc, or move the mouse and click **Show controls** in the top-right corner, to bring everything back. The page remembers which mode you were in.

**Other**
- Full screen button, light and dark themes, works on phones (layout stacks under 900 px), respects reduced-motion settings.

## How data is kept

Everything is saved in the viewer's own browser (`localStorage`, keys starting with `wheel:`): wheels, entries, sizes, palettes, settings, results, saved setups (up to 50) and whether the panel is hidden. Nothing is sent anywhere, and other people opening the link see their own copy, not yours.

## Code map (index.html)

- `PAL`: colour palettes. `SAMPLES`: starter entries for new wheels.
- `parseLine` / `update`: turn entry text into slices (`segs`) with angles and colours.
- `build` / `chrome`: create the wheel elements and sync the header, panel and wheel chips.
- `draw`: draws one wheel on its canvas. `current`: which slice is under the pointer.
- `spin`: animates one or more wheels (ease-out over the spin time), then `showWin`.
- `showWin` / `renderWin` / `closeWin`: winner popup; `startCd` / `stopCd`: its auto-close countdown. `renderResults`: Results tab.
- `snap` / `loadSetup` / `openSav`: Save / Load dialog (saved setups in `presets`).
- `openCfg` / `fillWheelCfg` / `applyCfg`: Customize dialog (per-wheel part and All wheels part). `setPanel`: hide/show the side panel. `setFocus` / `wake`: Clean view and its auto-hide. `setSizeAll` / `showSize`: the shared Size control.
- `DEFAULTS`: the two wheels a first-time visitor starts with.
- Sounds are made with the Web Audio API (no audio files). Fonts: Fredoka and Nunito from Google Fonts.

## Change history (5 Dec 2026)

1. First version: one wheel, entries, results, winner popup, Customize.
2. Added a second wheel and a Size slider for each wheel.
3. Removed the Remove buttons under the wheels; capped at 2 wheels.
4. Removed the Remove / Remove all buttons from the winner popup.
5. Added a Spin again button to the winner popup.
6. Added Hide panel / Show panel to the header.
7. Published to GitHub Pages; fixed the wheel switcher showing with only one wheel.
8. Added Save / Load for wheel setups, with backup code and file.
9. Added arrow buttons to the Size control for 1 px steps; moved Spin all to just below the wheels.
10. Added Wheels only mode; renamed Spin all to Spin; first visit starts with the Pitches and Chords wheels.
11. Renamed Wheels only to Clean view and moved it to the front of the header; the corner button and mouse pointer now fade out; option to hide the Spin button in Clean view.
12. Clean view: big SPIN button between the two wheels; the small Spin buttons stay in the wheel centres.
13. Wider, more spaced-out size controls on their own row under each wheel name.
14. Customize: close the winner message automatically after N seconds, and optionally spin again automatically.
15. Winner message and Spin buttons respond to a single press on every device; Ctrl/Cmd + Enter acts as Spin again while the message is open; Clean view keeps the pointer visible while the message is open.
16. Wheels open at 340 px on phones.
17. One shared Size control for all wheels, under the wheels.
18. Customize lets you pick which wheel to change; name, spin time, colours and remove winners are per wheel.
