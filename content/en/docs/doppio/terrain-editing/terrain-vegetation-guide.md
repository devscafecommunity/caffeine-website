# Painting vegetation on a terrain

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Stable</span>
  <span class="doc-badge">Doppio</span>
  <span>Last updated: <time datetime="2027-01-01">2027-01-01</time></span>
  <a href="https://github.com/devscafecommunity/caffeine/blob/main/doppio/crates/ui/src/uikit/panels/terrain_vegetation.rs">Source</a>
</div>

<p class="doc-lede">The Terrain Vegetation tab works like a colour picker: you build a tree, a plant or a rock with nodes, pick it in the palette and paint it on the ground. The engine arranges the plants where you painted, with room between them.</p>

Nothing places itself on a terrain. A species grows where the brush covered the ground and nowhere else; what is stored is
where it lives, and its plants come from a seed. A whole world grown by rules is the work of the
[World Composer](../world-composition.md), not of this tab.

<figure class="doc-figure">
  <img src="../../images/doppio/vegetation/forest-edge.png" alt="The Forest example from its open side: the wood ends where the brush stopped" loading="lazy">
  <figcaption>The Forest example from its open side: the wood ends where the brush stopped, and only grass and stones were painted beyond it</figcaption>
</figure>

## 1. From a model to the palette

| Way | What it does |
|---|---|
| **Paint on terrain** in the [Nature Generator](../generators/nature-generator-guide.md) | Saves the model as a recipe, adds it to the palette as a species, sets its numbers from the model's size and turns the brush on |
| **Add species**, then **Recipe** | The same by hand: type the project path of a `.generator.nature` file; the variants are baked at once |
| **From selected asset** | A species from a mesh selected in the Assets panel |

**Paint on terrain** starts a species from the size of the model. Change any of it in *Selected species*.

| Number | Starts as |
|---|---|
| **Per hectare** | Plants stand a little closer than they are wide |
| **Room (m)** | A fifth of the width: the trunk's room, not the crown's, so crowns touch |
| **Priority** | Ten times the room: the bigger plant gets its spot first |
| **Drawn to (m)** | 40 times the height, from 60 m to 400 m |

Painting the same model again selects its species and bakes it anew; it does not add a second one.

## 2. Painting

Turn on **Brush on**, select a species and drag on the terrain. One drag is one undo step. The **Nature** workspace
(<kbd>Ctrl</kbd>+<kbd>3</kbd>) puts the Nature Generator beside this tab, and **Terrain** (<kbd>Ctrl</kbd>+<kbd>2</kbd>) puts it with the other terrain tools.

| Tool | What it does |
|---|---|
| **Paint area** | Covers the ground with the selected species: it grows there, thinner where the paint is thinner |
| **Clear area** | Takes the paint away, of one species or of all (*Acts on*) |
| **Place by hand** | Places single plants, *Per 100 m2*, for the one tree or rock that must stand in a certain spot |
| **Erase**, **Scale**, **Rotate**, **Tint**, **Replace**, **Thin out** | Change the plants under the brush, grown or placed |

- **Strength** at half fills the middle of the brush in one pass. A weak brush gives a thin growth, and passes add up.
- <kbd>Ctrl</kbd> turns *Paint area* into *Clear area* while it is held; <kbd>[</kbd> and <kbd>]</kbd> change the size.
- **Painted together with it** lists the other species: tick some and one stroke lays down a mixed wood.
- Painting the same ground twice adds nothing. The plants are a function of the paint and the seed, not of the strokes.

## 3. What decides where each plant stands

- The tab shows the palette, the brush and the selected species. *Where it grows*, *How the ground changes it*,
  *Arrangement* and *Terrain* start closed: click a header to open it.
- **Per hectare** is the density at full paint and **Room** the distance two plants keep. Nothing overlaps.
- **Priority** decides who gets a spot that two species want. Give the bigger plant the higher one: with equal priorities
  a dense species such as a fern takes most of the room of the trees painted with it.
- **Where it grows** holds rules on slope, height, curvature and the terrain's masks. They apply inside the paint, so a wood
  painted over a footpath still keeps off the path.
- **Arrangement** holds the seed. *Reseed* arranges the plants anew in the same painted places. *Bake selected* turns a
  species' grown plants into single ones that you can move and edit one by one; *Re-derive selected* takes them back.

## 4. Species from older scenes

A species from a scene made before painting, or with `procedural 1` in its file, covers the whole terrain by itself. The
palette marks it *everywhere* and its settings offer **Grow only where painted**: after that it has no plants until you
paint it. A species marked *by hand* holds only single plants; the same button makes it a painted one.

## 5. Engine and files (C ABI 39)

| Piece | What it is |
|---|---|
| `CaffeineVegSpecies.procedural` | 0 only what is placed by hand, 1 everywhere its rules allow, 2 only where painted |
| `CAFFEINE_VEG_COVER`, `CAFFEINE_VEG_UNCOVER` | The two tools, in a stroke of `caffeine_session_terrain_veg_paint_begin` |
| `caffeine_session_terrain_veg_paint_also` | One more species for the Cover stroke that is open |
| `caffeine_session_terrain_veg_coverage` | The paint of a species, 0 to 1, at a point measured from the terrain's corner |

- The paint is a grid of 2 m cells per species, kept only for the 32 m chunks that were painted: 256 bytes each.
- It is saved in the terrain's `.terrainveg` file (version 2; older files open as they were).
- The Forest example, 14 species over 512 m, stores 1.4 MB. Its plants are not stored.
- Removing a species removes its paint; undo brings both back.

## 6. Agents

| Action | What it does |
|---|---|
| `nature_paint_on_terrain` | The **Paint on terrain** button |
| `terrain_vegetation_edit_species` with `painted` | Makes the selected species a painted one, or one that covers the terrain |
| `terrain_vegetation_set` with `tool` | `cover` and `uncover` name the two tools; `paint` is *Place by hand* |
| `terrain_vegetation_set` with `also` | `{ "species": index, "on": bool }`: a species painted together with the selected one |
| `terrain_vegetation_stroke` | A stroke along points, with the tool that is set |

## 7. Limits

- A cell is 2 m: an edge finer than that cannot be painted.
- The paint itself is not drawn. You see where a species lives by its plants, so a species with no mesh shows nothing.
- What the World Composer builds is drawn by its own component and cannot be repainted with this brush.
- Headless flows cannot make a terrain, so the tab is covered by harness tests and agent actions, not by a flow.
- The Forest example at 512 m draws more trees than at 256 m: about 60 to 75 ms a frame from the ground at 1080p with shadows,
  110 to 130 ms from above the canopy, on a GeForce RTX 2060 SUPER. Grass is drawn to 60 m, which shows on open ground.

## 8. Where it lives and how it is tested

| Part | Where |
|---|---|
| The paint and the growth | [`TerrainVegetation.cpp`](https://github.com/devscafecommunity/caffeine/blob/main/src/caffeine/terrain/vegetation/TerrainVegetation.cpp), [`VegetationStroke.cpp`](https://github.com/devscafecommunity/caffeine/blob/main/src/caffeine/terrain/vegetation/VegetationStroke.cpp) |
| The tab | [`terrain_vegetation.rs`](https://github.com/devscafecommunity/caffeine/blob/main/doppio/crates/ui/src/uikit/panels/terrain_vegetation.rs), [`terrainvegetation.rs`](https://github.com/devscafecommunity/caffeine/blob/main/doppio/crates/ui/src/windows/main/terrainvegetation.rs) |
| The example | [`examples.rs`](https://github.com/devscafecommunity/caffeine/blob/main/doppio/crates/ui/src/windows/main/examples.rs), `paint_plants` |

- C++: `tests/test_terrain_vegetation.cpp` (`[cover]`) and `tests/test_capi.cpp`: a painted species grows only in the paint
  and without overlaps, a weak brush thins it, one stroke takes two species, clearing, the file, undo.
- Engine crate: the picture shows plants only where a stroke went.
- Doppio: a new species places nothing until it is painted; **Paint on terrain** from a Nature Generator model; the Forest
  example builds by painting and checks the paint of every species.

## 9. Related

- [Nature Generator](../generators/nature-generator-guide.md): building the models.
- [Terrain vegetation on the GPU](terrain-vegetation-gpu.md): how the plants are drawn.
- [World composition](../world-composition.md): whole worlds grown by rules.
- [Example projects](../example-projects.md): the Forest.
