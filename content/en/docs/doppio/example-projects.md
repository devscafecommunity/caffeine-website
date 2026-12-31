# Example projects

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Stable</span>
  <span class="doc-badge">Doppio</span>
  <span>Last updated: <time datetime="2026-12-27">2026-12-27</time></span>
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

## 3. Light Room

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

## 4. Sun Hall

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

## 5. How an example is written

- A step is a list of the messages the panels send, and a check of the result. It cannot call the engine to make a change.
- The first step that logs an error or fails its check stops the build and says why.
- When a step cannot be written, the tool is missing something: fix the tool.
- Raise <code>version</code> in <code>uikit/example_projects.rs</code> when the steps change.

## 6. Verification

```bash
scripts/build-examples.sh [OUT_DIR]
```

It builds every example, opens it again from disk, checks that the files are there and that the cameras are above the ground, and saves a picture from each camera. It needs a GPU and <code>libcaffeine-capi</code>. <code>DOPPIO_EXAMPLES_ONLY=light_room</code> builds only that one.
