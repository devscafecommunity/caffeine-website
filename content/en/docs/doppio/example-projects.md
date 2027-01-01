# Example projects

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Stable</span>
  <span class="doc-badge">Doppio</span>
  <span>Last updated: <time datetime="2027-01-01">2027-01-01</time></span>
  <span>Source: <a href="https://github.com/devscafecommunity/caffeine/blob/main/doppio/crates/ui/src/windows/main/examples.rs"><code>windows/main/examples.rs</code></a></span>
</div>

<p class="doc-lede">The Example Projects tab of the Project Manager builds complete projects with the editor's own tools. An example tests Doppio while it is being built and the engine once it is open.</p>

## 1. Building one

1. Open <kbd>Ctrl</kbd>+<kbd>O</kbd> and choose <em>Example Projects</em>.
2. Press <em>Build & Open</em>. The project goes to the location of the <em>Create New</em> tab.
3. Watch the scene grow. A card names the step; <em>Stop</em> leaves what was built so far.

A finished example can be opened again from the tab. <em>Build a fresh copy</em> makes another folder and never writes over the first.

## 2. Forest

The forest benchmark as a project: 512 m of hills, a footpath, a clearing, fourteen species painted on the ground, a sun, a sky and five cameras.

| Step | Tool |
|---|---|
| Hills | Terrain Generator, <em>Rolling Hills</em> |
| Litter, footpath, grass and rock materials | Material Generator, then <em>Use selected material or picture</em> in Terrain Paint |
| Clearing mask and ground rules | Terrain Paint |
| Footpath | Terrain Path |
| Fourteen species, each modelled and then painted: the wood in one set of strokes, grass and stones in another | Nature Generator, then **Paint area** in [Terrain Vegetation](terrain-editing/terrain-vegetation-guide.md) |
| Sun, sky and cameras | Create Entity, Inspector, <em>Align Selection with View</em> |
| Shadows, and the look of the picture | Performance, Color Grading |

To look through a camera, select it and choose <em>Scene > View from Selection</em>.

The wood stops short of the east side, which was left open: <em>Camera · Edge</em> looks along the line where the brush stopped.

## 3. Lake

A mountain basin 800 m across, filled with clear, still water: the bed shows through the shallows and is lost in the deep. There are
boulders at the waterline, grass on the damp bank, pines on dry ground, a sun, a sky and three cameras. It is the place to judge water.

<figure class="doc-figure">
  <img src="../images/doppio/water/lake-shore.png" alt="The Lake example from its bank: pebbles under clear water, a mossy boulder in the shallows, pines and mountains beyond" loading="lazy">
  <figcaption><em>Camera · Shore</em>: the bed through the shallows, and the colour of the water where it gets deep.</figcaption>
</figure>

| Step | Tool |
|---|---|
| The basin, with gentler ridges and fewer gullies than the preset | Terrain Generator, <em>Highland Lake</em> |
| Pebbles for the bed, gravel for the shore, meadow and rock | Material Generator, then the layers of Terrain Paint |
| The water, over the whole terrain at the level of the lake, with a **Clarity** of 5 m | [Water Generator](generators/water-generator-guide.md), <em>Calm Lake</em> |
| Pines, mossy rocks, tall grass and pebbles, each modelled and then painted in one stroke round the lake | Nature Generator, <em>Paint on terrain</em>, then the brush of [Terrain Vegetation](terrain-editing/terrain-vegetation-guide.md) |
| Pines on dry ground only, grass on the damp bank only, neither on a rock face | Rules on the terrain's <code>wetness</code> and <code>slope</code> masks |
| Sun, sky and cameras | Create Entity, Inspector, <em>Align Selection with View</em> |
| Shadows | Performance |

The ground is dressed before the water is placed. The water does not mirror the mountains yet, only the sky: see the limits of the
[Water Generator](generators/water-generator-guide.md).

## 4. Light Room

Two closed rooms, one white and one with a red and a green wall. There is no sun and no sky: an area light in the ceiling lights
what it sees and **Photon** the rest, so a change in the bounced light shows here first.

| Step | Tool |
|---|---|
| Four materials, one of them with <em>Emission</em> | Material |
| Walls, boxes and panels | Create Entity (<em>Cube</em>), Inspector |
| The light in each panel | Create Entity (<em>Area Light</em>), Inspector |
| Bounced light, with the sky at 0 | Photon |
| Shadows | Performance |
| One camera per room | <em>Align Selection with View</em> |

## 5. Sun Hall

A closed hall with narrow windows and gaps in the roof, a low sun, haze in the air and one lamp in the dark end: the place to judge light
rays, fog and shadows, and to see whether sky light leaks indoors.

| Step | Tool |
|---|---|
| Two materials, walls and roof | Material, Create Entity (<em>Cube</em>), Inspector |
| The sun and the lamp | Create Entity (<em>Directional Light</em>, <em>Spot Light</em>), Inspector |
| Dark fog with <em>Light rays</em> | Environment |
| Polished tiles and a metal ball | Material, Create Entity (<em>Sphere</em>), Inspector |
| Bounced light and reflections | Photon |
| Shadows | Performance |

## 6. How an example is written

- A step is a list of the messages the panels send, and a check of the result. It cannot call the engine to make a change.
- The first step that logs an error or fails its check stops the build and says why.
- When a step cannot be written, the tool is missing something: fix the tool.
- Raise <code>version</code> in <code>uikit/example_projects.rs</code> when the steps change.

## 7. Verification

```bash
scripts/build-examples.sh [OUT_DIR]
```

It builds every example, opens it again from disk, checks that the files are there and that the cameras are above the ground, and saves a picture from each camera, plus one from straight above when the example has a terrain. It needs a GPU and <code>libcaffeine-capi</code>. <code>DOPPIO_EXAMPLES_ONLY=light_room</code> builds only that one.
