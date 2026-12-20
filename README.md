# LCARdS Mockup Editor

This is a sketch tool to design dashboard views in Home Assistant that use the wonderful [LCARdS – LCARS Card System for Home Assistant](https://github.com/snootched/LCARdS). Draw the screen instead of describing it: place elbows, bars, buttons, text, values, tables, sliders and placeholder areas on a canvas the size of your target device, then copy a **layout plan**: a short text with every position, size and theme role. Paste the plan into a chat with an AI assistant (for example Claude with the LCARdS skill) and have it build the real `custom:lcards-layout-view`.

An unofficial community tool, not part of LCARdS.

## Why a layout plan

Describing a screen in words ("a bar at the top, three buttons below on the left, a bit smaller") leaves every size open, and a photo or hand sketch has to be interpreted. Both lead to rounds of "a bit further left". The layout plan removes the guessing: it states, for every element, its type, position, width and height in CSS px, its theme role, its label and, if you entered them, the entity and tap action. Whoever builds the view, an AI assistant or you, reads the numbers instead of estimating them.

The plan records **roles** (`ui-primary`, `card-button` …), not colours, so the finished view follows whichever HA-LCARS theme is active. The theme picker in the editor is for preview only.

The workflow:

1. **Measure** the target device with `measure_screen.yaml` (below).
2. **Sketch** in the editor at exactly that size.
3. **Copy plan** and paste it into your chat with the AI assistant, with a sentence on what the view is for.
4. The assistant builds the `custom:lcards-layout-view`. To change it later, have it send the view back as a plan, **Load plan**, keep drawing.

## Measure the screen first

The size you sketch at must be the size of the view **on the device, in the app it runs in**. The same screen reports different numbers in different apps: one car radio measured 1143 × 626 CSS px for the view in the Home Assistant Companion app and 867 × 520 in Firefox. Font scaling, the sidebar and the theme change the numbers too. So measure, don't estimate.

`measure_screen.yaml` is a read-only LCARdS view that shows these numbers on the device itself. It needs LCARdS (2026.11.0 or newer) and, for the once-a-minute refresh, the *Time & Date* integration (`sensor.time`).

1. **Add it as an extra view** to the dashboard that runs on the device: Dashboard → pencil → ⋮ → **Raw configuration editor**, paste the file as another entry under `views:` (mind the indentation). Or add a new view and paste it into that view's YAML editor.
2. **Match the theme.** If your real view has a `theme:` line (for example `theme: LCARS TNG`), uncomment the same line in the measurement view. The theme sets the header height and with it the top edge of the view (40 px with an HA-LCARS theme, 56 px without).
3. **Open it on the device**, in the app the dashboard will run in, **not in edit mode** (leave the editor with *Done*).
4. **Read the top block** ("Type these two numbers …"): width × height in large figures (for example `1143 × 626`), with the font scale and the top edge below. Type the two numbers into the editor (no selection → **View** → Width / Height), or paste the block or the `VIEW` line into **Paste measurement** and click **Apply size**.
5. **Check the font scale.** If it isn't 100 % (shown in the accent colour), the device enlarges all text (130 % means every font size appears 1.3× larger). Sketch with the sizes you want to see; **Paste measurement** adds a note to the plan so the builder divides the font sizes by that factor.
6. Delete the view when you're done, or keep it for the next device.

The rulers at the top and left (100 px per section) are a cross-check on a photo: count the sections to the edge. If a ruler is cut off at the top or left, something covers that edge, usually the Home Assistant header.

## One screen size, on purpose

The editor draws for **one measured size**, the size of the view on the target device. That is deliberate: LCARS screens usually run on one fixed device (a wall tablet, a car radio, a TV), and LCARS looks right only when the geometry is exact. Whether an elbow is 100 or 104 px wide shows. A sketch at the real size is the only way to get that right.

**Does a sketch adapt to other screens?** Not by itself. A view has two kinds of parts:

- **Fixed parts**: elbows, side bars, buttons, dividers. They keep their size on every screen, or the screen stops looking like LCARS.
- **Parts that may stretch**: content areas such as a table, a map, a chart or a long bar. In LCARdS that is the difference between fixed `px` tracks and `1fr`.

The plan records the size of every part, not which ones may stretch. Say so in the element's **Note for the AI** (for example "may grow with the screen") or in the view's **Notes**, and the builder uses `1fr` there and fixed pixels everywhere else.

For a different device, measure it with `measure_screen.yaml`, set the new size (or **Rotate** for portrait), and adjust the sketch. **Load plan** brings back an earlier sketch to start from.

## Installation

The editor is a single file, `index.html`, with no build step and no libraries. Nothing has to be installed in Home Assistant for it to work, and LCARdS does not need to be installed on the machine you sketch on. The Antonio font loads from Google Fonts; offline it falls back to a narrow system font (the sizes in the plan stay the same).

Pick one of three ways.

### A. Open it in a browser

1. Download `index.html` (open the file on GitHub, then **Download raw file**).
2. Double-click it. It opens in your default browser.

### B. Run it from Home Assistant, with a sidebar entry

Use this to sketch on the same screen you build on. No `configuration.yaml` edits are needed.

1. **Get to the config folder.** Use one of the add-ons *File editor*, *Studio Code Server* or *Samba share* (Settings → Add-ons → Add-on store).
2. **Create the folder `www`** next to `configuration.yaml` if it doesn't exist yet. If you had to create it, **restart Home Assistant** once (Settings → System → ⋮ → Restart), otherwise `/local/` won't serve it.
3. **Copy the file** into it as `www/lcards-mockup-editor.html`.
4. **Open it:** `http://<your-ha>:8123/local/lcards-mockup-editor.html`.
5. **Optional, sidebar entry:** Settings → Dashboards → **Add dashboard** → **Webpage**, URL `/local/lcards-mockup-editor.html`, give it a title and an icon (for example `mdi:pencil-ruler`).

Updating: replace the file and reload the page (Ctrl+F5 if the browser shows the old version). Your sketch stays, it is kept in the browser.

> Files under `/config/www` are served at `/local/` **without Home Assistant sign-in**. The editor holds nothing secret, but don't put anything private next to it.

### C. Use the hosted page

If GitHub Pages is enabled for this repository, the editor runs at the repository's Pages address (see the *About* box on the right). Nothing to download.

### Where sketches are kept

Each browser keeps its own sketch (browser storage). A sketch drawn on the PC does not appear on the tablet. To move one, use **Copy plan** on one device and **Load plan** on the other. The copied plan is what lasts: keep it, for example in a text file or in your chat.

## Features

- Canvas size in CSS px, as measured on the target device (without the Home Assistant header); rotate for portrait.
- A palette in four tabs (**Elements**, **Bars & frames**, **Controls** for buttons and sliders, **Animations**) whose tiles show what they insert, in the preview theme. **Frames**: the four corners header-left, header-right, footer-left, footer-right as segmented (double) LCARdS elbows, ready to drag in.
- **Animations**: rows or columns of small blocks that **flicker** (random, like a failing panel light) or **blink** (full ↔ dim), in the fixed light blue `--lcards-blue-light` (#93E1FF) by default, previewed in the editor, built as decorative LCARdS buttons with the `flicker` or `blink` animation preset (each block its own seed). The SVG export shows them still. The light blue is also in every colour list: it stays the same in every theme.
- **Bars**: horizontal or vertical, split into weighted segments with a gap, round or slanted ends or parallelogram segments,. Every bar is **single** or **double** (a second, segmentable strip along one side, so you never draw a thin line by hand). Bar thickness, strip thickness and the gap are set separately, in the panel or with the blue handles; the other parts stay as they are. **Single or double** is the first setting for bars and elbows. A red **×** beside each segment deletes it; its length goes to the neighbour, so the bar keeps its length.
- **Icon buttons**: buttons can carry an MDI icon (`icon`, as on `custom:lcards-button`); plus, minus, triangles, arrows, chevrons, stop, play and pause are drawn in the preview, any other MDI name is shown as text. Ready-made small +, −, ▲, ▼, arrow and stop/play buttons, with a "rounded corners" shape.
- **Sliders and levels** (as in `custom:lcards-slider`), flat or upright: the *gauge* look with a ruler of big and small ticks, numbers, an optional fill bar and a triangle indicator; the *pills* look for volume or levels, with the number of pills, gap, corner radius, a colour gradient and the opacity of unlit pills. Both can have end caps with a rounded outer corner (`style.border`).
- **Match nearest segmented elbow** (bar panel): gives a bar the outer thickness, gap, strip and colours of the closest segmented elbow and lines it up with its arm (or side bar, for an upright bar), so the double line continues seamlessly.
- Bar segments without typing numbers: set how many, then drag the orange handle in each gap to change the widths; the strip is "continuous" or "split like the bar"; segment colours are "all the same" or "alternate with a second colour".
- **Several elements at once**: Shift+click, a box dragged on empty canvas, or Ctrl+A; move them together, align (left, centre, right, top, middle, bottom), distribute in a row or column with a fixed gap or evenly, make them the same width or height, set one colour role for all; copy and paste keep the group.
- Elbows are shaped on the canvas: orange handles for the curves, blue handles for the side bar width and the top/bottom bar height, on a segmented elbow also for the inner elbow. The inner elbow always stays concentric with the outer one (its outer curve follows the outer inner curve less the gap); its innermost curve has its own handle (clear the field to go back to auto). Text on buttons, text and values aligns horizontally and vertically (top, middle, bottom).
- Drag elements from the palette; snapping to a grid, to the edges of other elements (also the inner edges of elbows, the inner elbow of a segmented one, bar segments and strips) and to a fixed gap (4–10 px); hold Alt to place freely.
- Colour pickers show a colour bar next to every role, in the current preview theme; properties are grouped under headings (outer / inner elbow, bar / strip, pills / scale / caps).
- Colours by theme role (`ui-primary` … `card-bottom`), previewed in the 21 HA-LCARS themes: pick one in the top bar or step through them with ◀ ▶, and **Compare** shows the sketch in all of them side by side.
- Zoom with Ctrl + mouse wheel over the canvas (or a touchpad pinch) around the pointer; move the view with the middle mouse button or Space + drag; Shift+1 fit, Shift+0 100 %, + / − zoom. The browser keeps its own Ctrl zoom shortcuts.
- Undo/redo, Ctrl+C / Ctrl+V / Ctrl+X, duplicate, layers.
- A **background / trace image** (photo or screenshot) under the sketch, to draw over it: choose a file, paste an image with Ctrl+V, or drop an image file on the canvas. It keeps its original size and is only scaled down when larger than the canvas. Click it (on the canvas or as "Background image" in Layers) like any element: drag to move, corners to resize (shape kept, Shift = free), arrow keys, X/Y/width/height, opacity, Original size / Fit / Stretch. **Lock** lets clicks go through it while you draw.
- The status bar shows whether the LCARS font Antonio is available: loaded from Google Fonts, installed on this device, or missing (a stand-in font is used). Inside Home Assistant, LCARdS itself provides Antonio on its dashboards.
- **Export SVG**: the sketch as a picture in the current preview theme, without outlines and trace image. Copy the SVG text, or download it as a `.svg` file. Text uses the Antonio font where the viewer has it installed.
- **Dialogs** (load, save, copy, export) are LCARS frames in the editor's own colours: title in the top bar, the actions as double bars down the left (**Quit** or Esc closes).
- **Versions and file names**: give the view a version under **View** (**+0.1** raises it). **Save plan** saves `<view name>_v<version>_plan.txt`, the SVG download `<view name>_v<version>.svg`; before every save a small dialog shows the version (with **+0.1**) and the complete file name. **Load plan** also opens a saved plan file.
- **Line breaks**: press Enter in the label of a text, area, button or elbow for a new line; the plan stores it as `\n`.
- **Version label**: the **Version** tile under **Elements** shows the view's version on the canvas. `{version}` works in any label (text, button, elbow), and the plan keeps the placeholder so the built view can show it too.
- Load a plan back to keep drawing on it.

The sketch is kept only in the browser that drew it. The copied plan is what lasts.

## Layout plan (format version 2)

Plans from editor v2.0 that use `corner` (tl/tr/bl/br) for elbows still load.

```
# LCARdS Mockup Editor – layout plan
{
 "format": "lcards-mockup",
 "format_version": 2,
 "view": "Example",
 "version": "1.0",
 "width": 1143,
 "height": 626,
 "preview_theme": "LCARS TNG",
 "notes": "",
 "elements": [
  {"type": "elbow", "x": 0, "y": 20, "w": 520, "h": 150, "role": "ui-primary",
   "elbow_type": "header-left", "style": "segmented", "bw": 90, "bh": 20, "ro": 45, "ri": 22,
   "gap": 4, "inner_bw": 30, "inner_bh": 10, "inner_role": "ui-secondary", "label": "V1.0", "size": 14},
  {"type": "button", "x": 0, "y": 176, "w": 100, "h": 60, "role": "card-button",
   "shape": "square", "label": "LIGHTS", "size": 20, "align": "right", "text_color": "auto",
   "entity": "light.desk", "tap": "toggle"}
 ]
}
```

- Sizes in CSS px, origin at the top left of the view. Element order = drawing order (back to front).
- `role`: theme role; text on a surface uses the role's `-text` partner variable.
- `elbow` = `custom:lcards-elbow`: `elbow_type` = `elbow.type` (header-left, header-right, footer-left, footer-right, header/footer-contained, header/footer-open), `style` simple | segmented. `bw`, `bh`, `ro`, `ri` = `bar_width`, `bar_height`, `outer_curve`, `inner_curve` (segmented: of the outer segment). Segmented only: `gap`, `inner_bw`, `inner_bh`, `inner_role` = `segments.gap` and the inner segment; `inner_ri` (only when set) = the inner segment's `inner_curve`; its `outer_curve` is always left to LCARdS, so the two elbows stay concentric. LCARdS draws segmented only on the four corners.
- `button`: `shape` round | round-left | round-right | rounded (`corner` radius) | square; `icon` = MDI icon name, `icon_size` (0 = auto); `align` left | center | right; `valign` top | middle | bottom (together the LCARdS text position, e.g. bottom-right).
- `slider` = `custom:lcards-slider`: `track` gauge | pills (`style.track.type`), `direction` = `style.track.orientation`, `value` = sample position in %; pills only: `count`, `gap`, `radius` = `segments.count`, `segments.gap`, `segments.shape.radius`; `role` and `end_role` = `segments.gradient.start` / `end`; `unfilled` = opacity of unlit pills. Gauge only: `scale_min`/`scale_max` = `style.track.display.min`/`max`, `major`/`minor` = tick intervals, `show_labels`, `ticks_role`, `fill` = progress bar, `pointer: triangle` with `pointer_role` = the indicator. Both: `cap_start`, `cap_end`, `cap_role`, `corner` = `style.border` caps and the outer corner radius.
- `bar`: `orientation` horizontal | vertical; `ends` square | round | round-start | round-end | slant-start | slant-end | parallelogram (`slant` in px); `segments` = weights along the bar with `gap`, `seg_roles` cycled over them; `style: segmented` adds a strip along one side (`inner_side`, `inner_th`, `inner_gap`, `inner_segments`: weights, `same` = like the bar, `inner_role`) inside the bar's box.
- `table`: `rows` = lines, cells separated by `|`; `columns` = widths in px, `*` shares the rest.
- `slider`: `direction` horizontal | vertical, `value` = sample position in %.
- Every element may carry `entity`, `tap` and `note`.

Plans from version 1 (German keys) still load.

## Files

| File | What it is |
|---|---|
| `index.html` | The editor (single file) |
| `measure_screen.yaml` | Measurement view for the target device (LCARdS) |
| `README.md` | This guide |
| `LICENSE` | MIT licence |

## Licence

MIT, see `LICENSE`. Theme role colours are taken from [HA-LCARS](https://github.com/th3jesta/ha-lcars) (MIT).
