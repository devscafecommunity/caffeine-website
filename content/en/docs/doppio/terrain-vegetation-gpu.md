# Terrain vegetation on the GPU: culling, levels of detail and shadows

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Done</span>
  <span class="doc-badge">Doppio</span>
  <span>Last updated: <time datetime="2026-12-14">2026-12-14</time></span>
  <span>Source: <a href="https://github.com/devscafecommunity/caffeine/blob/main/caffeine-website/content/en/docs/doppio/terrain-vegetation-gpu.md"><code>terrain-vegetation-gpu.md</code></a></span>
</div>

<p class="doc-lede">The vegetation draw path of <a href="terrain-editing-phase-3.md">Phase 3</a> made GPU-driven: plants live in pages of a pool, a compute pass tests every plant against the frustum and its species' distance and picks a level of detail, the survivors are compacted and drawn with indirect calls whose counts the GPU wrote, and the plants cast shadows into the sun's cascades. C ABI 35. Impostors are not done and are listed as the next step.</p>

## 1. What changed

<table>
  <thead><tr><th>Piece</th><th>Where</th><th>What it does</th></tr></thead>
  <tbody>
    <tr><td>Instance pool</td><td><code>render/TerrainVegetationGpu.*</code></td><td>A chunk's plants are written, grouped by species variant, into pages of 64 instances (64 bytes each) of a 16 MB storage block; one upload per chunk, pages freed when an edit rebuilds the chunk</td></tr>
    <tr><td>Culling pass</td><td><code>render/shaders/vegetation_cull.comp</code></td><td>One workgroup per page: distance and frustum tests on the plant's bounding sphere, a level of detail from the projected error, an atomic append into the compacted list and into the draw's instance count</td></tr>
    <tr><td>Indirect draws</td><td><code>render/GpuSceneRenderer.cpp</code></td><td>One <code>drawIndexedIndirect</code> per species variant, level and sub-mesh; the CPU never reads the counts. The old per-chunk instanced draws remain for devices without compute or SPIR-V</td></tr>
    <tr><td>Levels of detail</td><td><code>render/VegetationLod.*</code></td><td>Coarser meshes cut from the mesh's Micromesh cluster hierarchy (quadric simplification with locked seams): the same sub-meshes, materials, UVs and colour stream with fewer triangles, built once per mesh</td></tr>
    <tr><td>Shadows</td><td><code>render/shaders/shadow_instanced.vert</code>, <code>shadow_foliage_instanced.vert</code></td><td>Each sun cascade runs its own culling pass (its box, without the near and far planes, since a caster toward the light still shades the box) and draws the survivors into the shadow map, with alpha cut-out and wind like the colour pass</td></tr>
    <tr><td>C ABI 35</td><td><code>capi/EngineAPI.*</code></td><td><code>caffeine_session_terrain_veg_gpu_stats</code>: what the camera's last culling kept, read back from the draw arguments (instances and triangles, in total and per level)</td></tr>
  </tbody>
</table>

## 2. How a frame goes

- The CPU still chooses chunks (a 32 m chunk is tested as a box against the frustum and the farthest species' distance) and builds at most 6 a frame, nearest first. It lists the pages of the visible chunks, lays out one segment of the compacted list per species variant and level, and uploads three small buffers: the page list, the group table and the draw arguments (instance counts zero).
- A compute pass (before any render pass) runs one workgroup per page. A plant survives if its bounding sphere is within its species' draw distance and inside the planes; it picks the coarsest level whose error, seen from its distance, is under a pixel and a half; it takes a slot with an atomic add and copies its matrix there.
- The draws read the compacted list as the instance stream and the counts from the arguments. A segment has room for all of its variant's plants (any level may take them all), so the list costs 64 bytes a plant for every level of a variant.
- The plants are drawn twice from the same lists: first their depth alone, with a small shader that cuts the leaves out of their cards (<code>plant_depth.frag</code>), then their light, only where they are in sight. Leaves lie many deep in a crown, and lighting the hidden ones was most of the cost of a forest.
- Each shadow cascade repeats the pass with its own buffers (a view slot per cascade), so the colour pass and the cascades never share a list.
- The sun's nearest cascade is drawn every frame; the other three take turns while only the camera moves, each as long as it still holds what the camera sees. Any other change (an object, a light, a plant, a material) draws all four at once, so in a scene where something always moves they are all drawn every frame. Wind reaches distant shadows up to three frames late.

## 3. Levels of detail

- A mesh with at least 24 triangles gets up to three coarser levels, cut at 1.5%, 5% and 12% of its bounding radius; a cut is kept only if it removes at least a quarter of the triangles of the last kept one. A mesh that does not simplify has one level.
- Leaves, twigs and grass are loose pieces with no edge to collapse. A sub-mesh of 40 pieces or more, each of at most 32 triangles, is thinned: the levels keep 60%, 30% and 12% of the pieces and enlarge them (at most three times) so the crown covers as much. Long pieces only get wider. The levels start at 6%, 16% and 40% of the median piece size, instead of the shares of the radius above.
- Each sub-mesh is welded and cut on its own, so a tree's bark and leaves keep their draws and their materials, and a UV seam or hard edge stays a seam or an edge. Levels share the species' materials.
- The level is chosen on the GPU per plant from the cut's error scaled by the plant's size and divided by its distance. The cache is keyed by mesh and geometry revision and also checks a signature of the geometry, because a mesh's address can be reused.
- <strong>Plant detail at a distance</strong> (Performance tab, card Terrain vegetation; <code>Vegetation: Detail</code> of Forward Render Features) scales that distance: 2 keeps every level twice as far, 0.5 half as far. It belongs to the scene, so the game uses it too.
- The levels of a mesh seen for the first time are built on a thread, one mesh at a time; until then its plants are drawn whole. A texture asked for at another quality is decoded on a thread too, and the one in memory stands in. <code>caffeine_session_loading</code> (C ABI 38) says whether something is still on its way, and the editor keeps drawing until it is not.

## 4. Verification

All of it on an NVIDIA GeForce RTX 2060 SUPER (8 GB, Vulkan 1.4).

- <code>vegetation_casts_shadows_on_the_ground_from_the_gpu_culled_lists</code> (engine crate): the mean luminance of the ground pixels that are not plants falls from 21.5 to 17.5 when shadows are turned on, and with the species hidden the same two settings give the same ground (25.31 both), so the difference is the plants'.
- <code>the_gpu_culls_plants_and_picks_a_coarser_level_of_detail_with_distance</code>: a 1 536-triangle sphere species seen from above at 9 m has 8 of 187 plants drawn (the rest culled by the frustum), all at level 0 with 1 536 triangles each; seen from 380 m, the plants use the coarsest level (496 triangles each). The numbers are counted on the GPU from the draw arguments.
- The existing render tests (pixel counts of plants, erase, undo, hide, sub-mesh materials, ground adaptation) pass on the GPU path. C++: <code>tests/test_vegetation_lod.cpp</code> (levels are smaller and less exact, sub-meshes, materials and colours kept, the cache follows the mesh) and a C ABI case for the stats call.
- <strong>Benchmark</strong> (<code>a_million_plants_are_culled_and_drawn_on_the_gpu</code>, ignored by default): a 512 m terrain with 915 000 small plants (384 triangles each) fills in 16 s; seen from 420 m, 890 000 are drawn at the first coarser level (184 triangles each, 164 million triangles) and a 1280 x 720 frame takes a median 45.7 ms (p90 47.4 ms). That time includes the frame's CPU read-back and the post-processing, and 224 MB of GPU memory hold the pool and the lists. With 130 000 plants the frame takes 11.6 ms.

## 5. Decisions recorded

- Levels of detail come from the Micromesh hierarchy instead of a new simplifier: one algorithm to maintain, seams locked, attributes carried.
- The CPU keeps choosing chunks and building them; the GPU decides per plant. Chunk visibility is cheap and needs the build queue; per-plant tests are what scales.
- Shadows use the sun's cascades only; the segment of each level has room for every plant of its variant, which trades memory for a pass without a count read-back.

## 6. Known limits and what is next

- <strong>Impostors are not done.</strong> The coarsest level is a cut of the mesh (about 128 triangles at the bottom of a hierarchy), so a million distant plants still cost 160 million triangles. The planned fix is an octahedral impostor baked from the mesh (albedo, normal, alpha), drawn as one quad per plant through its own pipeline.
- There is no occlusion culling against the previous frame's depth (the Micromesh path has the pyramid for it), and the cull has no GPU timing yet; the frame times above are wall times.
- Spot and point lights do not get vegetation shadows, and the planar reflections still do not draw vegetation.
- A frame uploads at most about 21 small buffers for one terrain and one sun; the device waits for the GPU when a frame passes 32 uploads, which several terrains or suns could reach.
