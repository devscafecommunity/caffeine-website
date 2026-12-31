# Doppio: the editor guides

<div class="doc-meta">
  <span class="doc-badge doc-badge--reference">Reference</span>
  <span class="doc-badge">Doppio</span>
  <span>Last updated: <time datetime="2026-11-26">2026-11-26</time></span>
  <span>Source: <a href="https://github.com/devscafecommunity/caffeine-website/tree/main/content/en/docs/doppio"><code>content/en/docs/doppio</code></a></span>
</div>

<p class="doc-lede">The guides of the Rust/Iced Doppio editor: how the UI is built, how to drive it headless, the World
Composer, terrain editing, and the generators that make rocks, trees, water, terrain, textures and materials. The
engine repository keeps the same files next to the code.</p>

## 1. The editor

| Page | What it covers |
|---|---|
| [`rust-ui.md`](rust-ui.md) | Architecture of the Iced editor: panes, panels, components, ids, messages, the agent bridge |
| [`world-composition.md`](world-composition.md) | World Composer: compose a world from generator recipes, its node Graph, Rules and the build/bake pipeline |
| [`headless-testing.md`](headless-testing.md) | The `doppio-headless` driver: actions, targets, flows, screenshots |
| [`example-projects.md`](example-projects.md) | Example projects built with the editor's own tools: the tab, the Forest, how to write one |
| [`gizmos-and-markers.md`](gizmos-and-markers.md) | Transform gizmos and the scene markers for lights, cameras and colliders |
| [`runtime-modifiers.md`](runtime-modifiers.md) | Tint, wetness, snow and age on materials at run time |

## 2. Generators (`generators/`)

| Page | What it covers |
|---|---|
| [`generator-recipes.md`](generators/generator-recipes.md) | `generator.*` recipes, prefabs and how a generated thing stays editable |
| [`nature-generator-guide.md`](generators/nature-generator-guide.md) | Rocks, trees and plants from a node graph, the Edit Library Material node |
| [`terrain-vegetation-guide.md`](terrain-editing/terrain-vegetation-guide.md) | Painting trees, plants and rocks on a terrain: the palette, the brush, mixed strokes, C ABI 39 |
| [`terrain-generator-guide.md`](generators/terrain-generator-guide.md) | Terrains from field sources, modifiers, masks and erosion |
| [`water-generator-guide.md`](generators/water-generator-guide.md) | Water surfaces from wave sources and modifiers |
| [`texture-generator-guide.md`](generators/texture-generator-guide.md) | Textures, VFX and flipbooks from a node graph |
| [`materials-guide.md`](generators/materials-guide.md) | The material library, depth, variation and UV scale, with renders |
| [`material-pipeline.md`](generators/material-pipeline.md) | The living checklist of the material pipeline |
| [`micromeshes.md`](generators/micromeshes.md) | Micromeshes: a cluster hierarchy and a GPU cut for dense meshes |

## 3. Terrain editing (`terrain-editing/`)

| Page | What it covers |
|---|---|
| [`terrain-editing-roadmap.md`](terrain-editing/terrain-editing-roadmap.md) | The terrain editing plan: custom brushes, a material palette, adaptive vegetation and the native terrain format |
| [`terrain-editing-phase-0.md`](terrain-editing/terrain-editing-phase-0.md) | The foundation as built: tile model, stroke engine, native container, regional GI, brush cursor, C ABI 25 to 27 |
| [`terrain-editing-phase-1.md`](terrain-editing/terrain-editing-phase-1.md) | Sculpting as built: 16 brush modes, 58 brushes, `.brush` files, symmetry, protection, the Terrain Brush tab, C ABI 28 |
| [`terrain-editing-phase-2.md`](terrain-editing/terrain-editing-phase-2.md) | Painting up to 64 material layers as built: palette, layer map, auto-layering, the Terrain Paint tab, C ABI 29 |
| [`terrain-editing-phase-3.md`](terrain-editing/terrain-editing-phase-3.md) | Vegetation as terrain data as built: species palette, grown and hand-placed plants, the Terrain Vegetation tab, C ABI 30 |
| [`terrain-editing-phase-4.md`](terrain-editing/terrain-editing-phase-4.md) | Species from `.generator.nature` recipes: baked variants, per-part materials, masks re-adapting size and colour, C ABI 31 |
| [`terrain-editing-phase-5-masks.md`](terrain-editing/terrain-editing-phase-5-masks.md) | Stored terrain masks painted with the same brush as sculpting and layers, read by rules and auto-layering |
| [`terrain-editing-phase-5-paths.md`](terrain-editing/terrain-editing-phase-5-paths.md) | Roads and rivers as a spline over the terrain: levels the ground, paints a layer, writes a mask, one undo step |
| [`terrain-vegetation-gpu.md`](terrain-editing/terrain-vegetation-gpu.md) | Phase 3's vegetation draw path made GPU-driven: pooled pages, compute culling and LOD, indirect draws, shadows, C ABI 35 |

## 4. Rendering and roadmaps

| Page | What it covers |
|---|---|
| [`photon-guide.md`](photon-guide.md) | Photon: global illumination, the Photon tab, the voxel volume and its statistics |
| [`profiler-guide.md`](profiler-guide.md) | Profiler: timed scopes for the renderer, GPU timing, the Profiler tab and how to read a profile |
| [`color-grading-guide.md`](color-grading-guide.md) | Color grading: the Color Grading tab, its presets, shadows, midtones and highlights, and .cube lookup tables |
| [`environment-guide.md`](environment-guide.md) | Environment: clouds, height fog and rain, the Environment tab, and how they agree with the sun and Photon |
| [`graphics-roadmap.md`](graphics-roadmap.md) | The renderer plan: Micromeshes, Photon and what is next |
| [`photoreal-world-roadmap.md`](photoreal-world-roadmap.md) | The content plan: terrain, nature, water, scatter and streaming |
