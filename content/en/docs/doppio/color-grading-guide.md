# Color grading: the look of the finished picture

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Stable</span>
  <span class="doc-badge">Doppio</span>
  <span>Last updated: <time datetime="2026-12-28">2026-12-28</time></span>
</div>

<p class="doc-lede">The Color Grading tab changes the colours of the whole picture, of its shadows, midtones and highlights, and lays a .cube lookup table over it, in the editor as in the game.</p>

The grading is part of the reflected `Post Process` component. Doppio edits it from the **Color Grading** tab (View menu) and from
the Inspector; both write the same fields. The editor's viewport draws the scene's `Post Process` like the game does, except the
anti-aliasing, which is the viewport's own (Performance tab).

<figure class="doc-figure">
  <img src="../images/doppio/grading/grading-pane.png" alt="The Color Grading tab with a grading added" loading="lazy">
  <figcaption>The Color Grading tab: a look, the whole picture, then one card for each tone</figcaption>
</figure>

## 1. Using the tab

**Add color grading** creates the component on a new entity when the scene has none; it starts neutral. Every edit is one undo step.

| Control | What it does |
|---|---|
| **Preset** | Neutral, Warm afternoon, Cold morning, Film, Faded or Black and white. Exposure and lookup table stay as they are |
| **Exposure** | Multiplies the light before the tone curve: 2 is one stop more |
| **Contrast**, **Saturation** | 1 changes nothing; saturation 0 is black and white |
| **Temperature**, **Tint** | Blue to orange, and green to magenta; 0 changes nothing |
| **Shadows**, **Midtones**, **Highlights** | A **Color** that tints without changing the brightness, and a **Gain** that does |
| **Lookup table** | A `.cube` file of the project and how much of it shows |

<figure class="doc-figure">
  <img src="../images/doppio/grading/presets.png" alt="The Light Room with each of the six presets" loading="lazy">
  <figcaption>The six presets on the Light Room example</figcaption>
</figure>

## 2. Lookup tables

Import a `.cube` file into the project's assets and choose it under **Lookup table**. It must be a 3D table of 2 to 128 entries a side
over the range 0 to 1, made for display colours (sRGB): it is applied after the tone curve. A table made for a camera's log colours gives
wrong colours. A file that cannot be read is skipped and the log says why; a file that changes on disk is read again.

## 3. How it works

The composite pass works in this order: exposure, white balance, contrast, saturation, tones, tone curve (ACES), lookup table. The
tones are weighted by how many stops a colour is from mid grey: shadows fade out half a stop below it, highlights are complete three stops
above, and the three weights always add up to one.

Agents use the `grading` query and the `show_grading`, `grading_add` and `grading_set` actions. Tests: `test_weather_gpu.cpp`
(`[grading]`), `test_cube_lut.cpp` and `the_color_grading_panel_changes_the_picture_of_the_light_room`.
