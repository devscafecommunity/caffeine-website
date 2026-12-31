# Nature Generator: procedural rocks, trees and plants, built with nodes

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Stable</span>
  <span class="doc-badge">Doppio</span>
  <span>Last updated: <time datetime="2026-12-28">2026-12-28</time></span>
</div>

<p class="doc-lede">Build rocks, trees and low vegetation from a node graph, choose a quality level and place the result in the scene.</p>

The **Nature** tab (next to Inspector and Material) builds rocks, trees and low vegetation from a **node
graph**. The same graph serves a flat-shaded low-poly pine and a hi-fi mossy forest: pick a **Quality**,
wire the nodes you want, give every part **your own material or texture**, and **Place in scene**. Terrain is a separate tool: nothing here scatters over a landscape automatically.

<figure class="doc-figure">
  <img src="../../images/doppio/nature/ui/nature-pane.png" alt="The Nature tab with the Oak graph" loading="lazy">
  <figcaption>The Nature tab with the Oak graph</figcaption>
</figure>


<figure class="doc-figure">
  <img src="../../images/doppio/nature/ui/nature-scene.png" alt="Generated trees placed in the scene" loading="lazy">
  <figcaption>Generated trees placed in the scene</figcaption>
</figure>



<div class="doc-note">
<strong>Everything is saved, and nothing is lost.</strong> <em>Place in scene</em> and <em>Export</em> write the meshes, a
material (and its textures) per part, <code>generator.nature</code> (with the list of files it wrote),
<code>generator.material</code> for each library material, and <code>Prefabs/&lt;name&gt;.prefab</code>. Double-click the
recipe, the prefab's model or call <code>open_generator</code> to get the graph back; double-click the prefab to place
another copy. See <a href="generator-recipes.md">Generator recipes</a>.
</div>

## 1. How a graph works

Three typed ports, drawn in three colours; a link only connects ports of the same type and never closes a
cycle (the status line says why a link was refused):

| Port | Carries |
|---|---|
| **Mesh** | geometry (positions, normals, UVs, indices) |
| **Skeleton** | a branch tree (trunk, branches, roots) that *Branch Tubes* and *Leaves* turn into meshes |
| **Points** | positions, orientations and scales produced by *Scatter Points* |

Every mesh that should end up in the model goes through a **Part** node into the **Output** node (one input
per part). A Part is a mesh **and its material, both wired in**: its *Material* port takes a node from the
**Materials** category, and nothing is chosen inside the Part. A part with no material refuses to build ("The
trunk part has no material: wire a material node..."). The engine gives one material per mesh, so each part
becomes its own entity when placed.

Interaction: add nodes from the left palette (search box, categories) or drag from it; drag nodes by their
header; drag from an output port to an input port; **Fit** frames the graph; undo/redo cover every edit.
Selecting a node shows its parameters in the right column, beside the live 3D preview (drag to orbit).
Everything is deterministic: the same graph, quality and seeds always build the same model.

## 2. Node catalogue

| Category | Nodes |
|---|---|
| Shapes | **Icosphere**, **Ellipsoid** |
| Modifiers | **Noise Displace** (fractal lumps), **Strata** (tilted layers, the harder ones standing proud), **Fracture** (joints that split the stone in blocks), **Cut Planes** (faceted rock faces), **Flat Base**, **Transform**, **Place on Ground**, **Subdivide**, **Shade** (smooth / flat / crease angle), **UV Box Projection** |
| Surface | **Rock Surface** (a texture set baked from the model, section 4b) |
| Combine | **Merge** |
| Trees | Wood: **Grow Branches** or **Grow (Space Colonization)** (skeletons), **Twigs**, **Roots**, **Branch Tubes**. Foliage in one node: **Leaves** (folded, drooping cards with a leaf-shape atlas, or blobs). Foliage in stages: **Shoot**, **Leaf Sites**, **Leaf**, **Place Leaves** |
| Plants | **Grass Blades**, **Fern Fronds**, **Leafy Bush**, **Stem**, **Petals** |
| Scatter | **Scatter Points**, **Ground Points** (lays anything on the ground), **Instance on Points** (moss, pebbles, small leaves on any mesh) |
| Output | **Texture** (images summed into a material), **Material** (surface settings), **Part**, **Output** |
| Materials | **Library Material** (rock, bark, ground presets), **Leaf / Petal Texture** (cards and atlases), **Solid Colour**, **Your Material (.mat)**, **Your Texture (PNG)**, **Edit Library Material** (section 4) |
| Output | **Part**, **Output** |

Rocks are `Icosphere → Noise Displace → Cut Planes → Noise Displace (grain) → Flat Base → Transform → Place
on Ground → Shade → UV Box → Part`. Trees are `Grow Branches → Branch Tubes → Part` plus
`Grow Branches → Leaves → Part` (and **Roots**). Because the stages are nodes, you can insert your own:
a second noise for weathering, a Merge of two rocks, a Scatter of pebbles on a boulder.

## 3. Quality: low poly to high fidelity

Quality is a property of the graph (the toolbar picker); nodes read it, so **one graph covers the whole
range**.

| Quality | What changes |
|---|---|
| **Stylized (low poly)** | at most 2 icosphere subdivisions, faceted rocks, blob crowns and 5-sided flat-shaded trunks, half the counts; materials fall back to **solid colours** (no textures needed) |
| Balanced | the graph as authored |
| **Detailed** | one more subdivision, rounder trunks, 1.6x the segments, leaves and blades, roots and moss that stay off at lower quality |

Tested rule: Stylized < Balanced < Detailed in triangle count for rocks, trees and plants.

<figure class="doc-figure">
  <img src="../../images/doppio/nature/nature-rocks.png" alt="Rock presets" loading="lazy">
  <figcaption>Rock presets</figcaption>
</figure>


<figure class="doc-figure">
  <img src="../../images/doppio/nature/nature-trees.png" alt="Tree presets" loading="lazy">
  <figcaption>Tree presets</figcaption>
</figure>


<figure class="doc-figure">
  <img src="../../images/doppio/nature/nature-plants.png" alt="Plant presets" loading="lazy">
  <figcaption>Plant presets</figcaption>
</figure>


Presets are graphs too (36 of them; open one and every node is there to edit). The hi-fi ones show what
the graph is for: **Mossy Rock** (moss cards scattered over the rock), **Ancient Oak** (roots, thick
branches and a dense crown) and **Fern Patch** (a scatter of fern clumps). Low-poly presets: Low-poly Rock,
Low-poly Tree and Low-poly Pine. **Spruce** joins Pine as a second conifer (a narrow, drooping fir).

| Category | Presets |
|---|---|
| Rocks (10) | Boulder, Cut Stone, Flat Slab, Pebble, Crystal Spire, Layered Cliff, Fractured Granite, Mossy Rock, Photoreal Rock, Low-poly Rock |
| Trees (12) | Natural Oak, Orchard Tree, Young Tree, Oak, Ancient Oak, Birch, Autumn Maple, Pine, Spruce, Dead Tree, Low-poly Tree, Low-poly Pine |
| Twigs (4) | Broadleaf Twig, Autumn Twig, Fir Spray, Pine Tuft: made for **Bake Card**, which turns them into the pictures a crown wears |
| Plants (10) | Grass Clump, Tall Grass, Meadow Patch, Fallen Leaves, Fern, Fern Patch, Shrub, Autumn Shrub, Pink Flower, White Flower |

<figure class="doc-figure">
  <img src="../../images/doppio/nature/nature-twigs.png" alt="Twig presets" loading="lazy">
  <figcaption>The twig presets, seen from the front as Bake Card sees them</figcaption>
</figure>

### How a tree grows

<figure class="doc-figure">
  <img src="../../images/doppio/nature/nature-tree-portraits.png" alt="Engine renders of the tree and shrub presets: oak, pine, spruce, birch, autumn maple, shrub, dead tree, low-poly pine, low-poly tree and ancient oak" loading="lazy">
  <figcaption>The tree and shrub presets placed in a project and drawn by the engine, one per picture, with a sun and a ground
  plane. Made by the <code>nature_engine_portraits_for_review</code> test (see section 9).</figcaption>
</figure>

**Grow Branches** grows the skeleton level by level, the way the tree-modelling papers (Weber and Penn) describe it,
so a small segment budget thins the whole crown evenly instead of finishing one limb and starving the rest:

| What | How |
|---|---|
| **Crown shape** | *Auto* (round for broadleaf, a cone for conifers), *Round*, *Cone*, *Dome*, *Column*, *Vase* or *Flame*. The shape sets the length of each main limb by its height on the trunk, so the outline of the crown is the shape you pick. |
| **Even spread** | Limbs turn round the trunk by the golden angle and are spaced evenly up it (with a little jitter), so there are no clumps and no bare sides. Conifers grow **whorls** of 3-5 branches. |
| **Smooth limbs** | Every branch is a curve: it bends away from its parent, wobbles with *Gnarl*, sags under *Droop* and turns up at the tip (*Tips reach up*). A step never turns more than about 20°, so there are no kinks. Broadleaf trees keep a **leader** to the top of the crown. |
| **Taper** | Radii follow the pipe model (a child is thinner than its parent by its share of the flow), so trunks end in thin twigs. *Trunk flare* widens the base where it meets the ground; every limb ends in a rounded cap. |
| **Styles** | *Broadleaf*, *Conifer*, *Dead* (bare, with broken stubs) and *Shrub* (several stems from the ground, no trunk). |

**Leaves** put the cards where leaves are on a real tree: in **clusters** at the twig nodes (*Leaves per cluster*), turned
toward the light with a little roll, smaller toward the twig tip, tinted per twig and darker deep inside the crown.
Young leaves sit at the tips; the dry cell of the atlas is rare. The **twig atlases** of the *Leaf / Petal Texture* node
carry a whole sprig per card: *Broadleaf Sprigs* and *Autumn Sprigs* (shoots with real leaves, baked from the *Broadleaf Twig* and *Autumn Twig* presets),
*Conifer Sprays* (fir shoots) and *Pine Needles* (long needle bundles). With a twig atlas each card is one sprig, so the
crown is dense for few triangles. Low poly makes solid **blob clumps** for broadleaf crowns and **tiered cones** for conifers.

### Trees built in separate stages

*Natural Oak*, *Orchard Tree* and *Young Tree* keep wood, shoots and leaves apart: three parts, each with its own
mesh, material and texture, so you can change one and leave the others alone.

| Stage | Node | What it decides |
|---|---|---|
| 1. Wood | **Grow (Space Colonization)** | Points fill the crown and the branches compete for them, so limbs fork where there is room. *Age* sets the height and the trunk by a growth curve; *Crown shape*, *Gaps in the crown*, *Leaf masses* and *Uneven outline* shape it. |
| 2. Shoots | **Twigs** | Fine shoots on the thin wood only: *Shoots per metre*, *Length* and *Grow on wood up to* (a share of the trunk's radius). |
| 3. Where leaves grow | **Leaf Sites** | *Arrangement* (alternate, spiral, opposite or whorled), nodes per metre and how much they *Face the light*. |
| 4. One leaf | **Leaf** | A real mesh: *Outline*, length, width, fold, droop and stalk. *Card (texture cuts it)* leaves the outline to the picture. |
| 5. The crown | **Place Leaves** | Copies the leaf to every site, within a *Triangle budget*, with *Colour variation* and *Shade inside the crown*. |

The leaves go through **Place Leaves** to a Part of their own; the wood and the shoots each go through **Branch Tubes** to theirs.

## 4. Materials are nodes, and they are real assets

Nothing about a material is hidden inside a generated object. Every part has a **material node** wired into its
Part, and the preset graphs show them (a bark node feeding the trunk, a leaf texture feeding the leaves):

| Node | Gives |
|---|---|
| **Library Material** | a preset from the PBR library (rock, bark, ground), baked once into `Nature/Materials/` |
| **Leaf / Petal Texture** | a procedural cut-out card (leaf, petal) or an **atlas** (*Broadleaf Mix*, *Autumn Mix*: eight leaf shapes and tints in one image) or a **twig atlas** (*Broadleaf Sprigs*, *Autumn Sprigs*, *Conifer Sprays*, *Pine Needles*: a whole sprig per cell) baked to RGBA |
| **Solid Colour** | a plain colour and roughness, ideal for low poly |
| **Your Material (.mat)** | any `.mat` of the project, used **as it is**, never copied or rebaked |
| **Your Texture (PNG)** | a PNG with alpha; a **Cutout** material is made around it (`Nature/Materials/project_<name>.mat`) |
| **Edit Library Material** | takes a *Library Material* or *Leaf / Petal Texture* (or another edit node) and passes it on with changes on top; see below |

When you **Place in scene**, each part's material is written to the project as a normal asset and assigned to
the entity: open it in the **Material** tab or the Texture Generator and change it. Swap a node (a Solid Colour
for your own `.mat`) to change what the whole model uses. Low poly (*Stylized*) turns library and card
materials into solid colours, but **your own assets are never replaced**.

The **Leaves** node also takes the leaf texture on its *Texture* port (the same node that feeds the leaves'
Part), which is how it knows the atlas layout, and sizes the leaves as a **percentage of the tree's height**
(*Leaf size*, default 7 %), so the proportions follow the tree instead of being a number in metres.

UVs come from the nodes (UV Box for rocks, tube UVs for trunks, card UVs for leaves) so your textures tile as
expected. Saved `.nature` files from before this change have no material nodes and need one wired in.

### Editing a library material or a leaf texture

A library asset is read-only: it is the same bark or leaf atlas for every tree. To change it for *this* model, select
the **Library Material** or **Leaf / Petal Texture** node and press **Edit this material** (agent action
`nature_edit_material`). Doppio adds an **Edit Library Material** node after it and wires it between the library node and
whatever used it, so the tree keeps its look until you move a slider. The node only accepts a library node, another
edit node, or a **Your Material** node that points at a material the library baked into the project (`Materials/Nature/…`:
applying a preset in a project turns its library nodes into those) on its *Material* port: anything else is refused, so
what it edits is always a library asset. A chain of edit nodes applies in order.

<figure class="doc-figure">
  <img src="../../images/doppio/nature/ui/nature-edit-node.png" alt="The Nature Generator with an Edit Library Material node wired between the leaf material and the leaves' Part, and its sliders in the inspector" loading="lazy">
  <figcaption>The leaf material of the Oak after <strong>Edit this material</strong>: the new node sits below the graph, wired between
  the material and the leaves' Part, with its sliders on the right. Captured by
  <code>docs/flows/capture-nature-docs.json</code>.</figcaption>
</figure>

The other generators have no such node because they have no fixed library asset to protect: a Material, Texture, Water or
Terrain preset loads as a whole graph, and every node of it is already editable.

| Slider | What it does |
|---|---|
| **Hue shift**, **Saturation**, **Brightness**, **Contrast**, **Tint R/G/B** | a colour grade of the colour map (a leaf atlas keeps its alpha). A graded copy of the picture is written; a *Solid Colour* base changes its colour instead. |
| **Roughness ×**, **Normal strength ×**, **Extra depth (parallax)** | the surface: multiplies the base roughness and normal strength; the depth is added to the parallax height (the height lives in the normal map's alpha, so leaves and bark have some). |
| **Texture repeats ×** | multiplies the material's UV tiling (a tighter or looser bark or ground). |
| **Cut-out threshold shift** | grows or thins the leaf shapes of a cut-out material. |
| **Translucency +**, **Wind sway +**, **Leaf flutter +** | added to what the part already has. |

Placing writes the result as `<base>_e<hash>.mat` and `<base>_e<hash>_albedo.png` beside the base material; the hash is of
the slider values, so each set of changes is its own pair of files and the library material underneath is never touched.
A preset keeps its library nodes live when an edit node reads them (the *golden rule* below turns the others into
*Your Material* files), so you can go back to the node and keep editing.

### Texture and Material nodes

Textures go **after the object**: wire the mesh (Leaves, Branch Tubes, a rock...) into a **Texture** node, then
into a **Part**. A new Part keeps *From nodes (Material / Texture)*, so what the nodes made is what is placed;
choosing any other material in the Part overrides them.

* **Texture** takes one image through an **asset slot**: a thumbnail with the file name, a **×** to clear it, **drag an image from the Assets pane onto it**, or click it to open the **picker with previews** (search included); a path field stays for typing and puts it in a **map**:
  *Albedo*, *Normal* or *Occlusion / Roughness / Metal*. Chain several Texture nodes and they are **summed**
  per map, in wiring order, each with a **blend** (*Replace*, *Add*, *Multiply*, *Overlay*), a strength, its own
  repeats and (for albedo) a tint: a bark colour, then a moss texture multiplied on top, then a normal map of
  cracks added to a second one. Normals add their slopes instead of their colours.
* **Fit to the object** re-projects the part's UVs from its own size, so the texture adapts to the object:
  *Fit to object* repeats it N times across the whole part, *Per metre* keeps the texel density whatever the
  size. *Keep mesh UVs* leaves the node's UVs (leaf cards keep their atlas cell).
* An albedo image with transparency makes the material **cut out** automatically (a leaf PNG); the cut-out also
  casts alpha-tested shadows.
* **Material** has a **Base material (.mat)** slot (same picker, drag and drop, materials only): the placed material starts from that `.mat` (its maps and settings stay) and only the layers and switches you set change it. It sets the surface of the mesh: colour (the base the layers blend over), roughness, metallic,
  cut-out, normal strength, translucency, wind sway and flutter. Put it before or after the Texture nodes: the
  layers stay.

Placing bakes the summed maps to `Textures/Nature/custom_<hash>_{albedo,normal,orm}.png` plus a `.mat` in `Materials/Nature/` (the
hash comes from the settings, so different settings never overwrite each other). Source images are read from
the project and never copied or changed.

## 4b. Generated surfaces: a texture set baked from the model itself

The **Rock Surface** node (category *Surface*, between the last mesh node and **Part**) replaces a library
preset with a **generated PBR texture set** (albedo, normal + height, occlusion/roughness/metal), so a
rock gets the surface of a scan instead of one repeating texture.

<figure class="doc-figure">
  <img src="../../images/doppio/nature/nature-photoreal-rock.png" alt="The Photoreal Rock preset, placed in the engine" loading="lazy">
  <figcaption>The Photoreal Rock preset, placed in the engine</figcaption>
</figure>


How it works (`uikit/nature/bake.rs`, `surface.rs`):

1. **Atlas**: the mesh is re-unwrapped into six non-overlapping charts (a cube map from the model's centre),
   each fitted into its own cell. Baked maps need unique UVs; the box-projection UVs of the other nodes repeat.
2. **Mesh maps**: for every texel, the position, smooth normal, **curvature** (convex edges vs crevices),
   **ambient occlusion** (disk occluders in a spatial hash, no ray casting) and height are rasterised into UV space.
3. **Layers** read those maps and 3D noise at the baked positions, so nothing breaks at seams: stone tones
   and strata, grain, **cracks** that deepen in crevices, **edge wear** on convex curvature, **lichen** crusts
   on exposed faces, **moss** in cavities and on top, **dust** on upward faces.
4. The height becomes the normal map (and its alpha, for parallax/geometric displacement); occlusion and
   roughness are packed into the ORM map. Placement writes `Textures/Nature/rock_*_{albedo,normal,orm}.png`
   plus a `.mat`, reused until a parameter changes.

<figure class="doc-figure">
  <img src="../../images/doppio/nature/nature-surface-maps.png" alt="Albedo, normal, ORM, ambient occlusion and curvature of the Photoreal Rock" loading="lazy">
  <figcaption>Albedo, normal, ORM, ambient occlusion and curvature of the Photoreal Rock</figcaption>
</figure>


Parameters: moss, lichen, cracks, edge wear, dust, pattern scale, warmth (grey to sandstone), texture size
(256-2048; Stylized caps it at 512) and seed. Everything is deterministic and tested (coverage, curvature
sign, more moss means more green, same inputs give the same maps).

The engine samples texture rows as `v * height` (no V flip) and applies `ORM` over the material scalars with
the AO scaled by the material's AO strength; the bake follows both.

## 4c. Realism: bark, leaves, wind and translucency

Placing a model now writes materials that do more than carry one flat texture.

<figure class="doc-figure">
  <img src="../../images/doppio/nature/nature-oak-wind.gif" alt="A placed oak swaying in a gust: the crown leans and the leaves shimmer, the trunk base stays still" loading="lazy">
  <figcaption>A placed oak in the engine, in a steady gust. The crown leans more than the trunk base (sway grows with the height
  above the origin), the leaf cards shimmer on top of that, and the shadow moves with them. Rendered by
  <code>./scripts/render-world-docs.sh</code>.</figcaption>
</figure>

| What | How |
|---|---|
| **Bark** | The *Oak*, *Pine* and *Birch* bark choices are **generated**, not the flat library bake: a tileable albedo, a normal map with the height in its alpha (parallax and micro self-shadowing in the furrows) and an occlusion/roughness map. Oak has deep meandering furrows with a little moss in the cracks, pine large plates cut by horizontal cracks, birch smooth pale bark with dark lenticels. One repeat covers the trunk once around. |
| **Leaf normals** | Every leaf and petal card gets a **normal map derived from the card**: veins from the luminance, a rounded blade profile from the alpha edge. Roughness drops to 0.55 so leaves catch a highlight. |
| **Crown depth** | Cards deep inside the crown pick the atlas's **dark mature leaf** more often than the outer shell, and every leaf vertex carries **baked occlusion** (darker inside the crown, a little different per leaf) in its painted colour. |
| **Alpha-tested shadows** | Cut-out cards (leaves, petals, blades) **cast shadows through their alpha**: the engine's shadow pass reads the albedo and discards the gaps, so the sun falls through the crown and every leaf shades the ones below it. |
| **Painted colour and flutter weight** | Leaf cards and grass/fern blades are exported with a **vertex colour** (`v x y z r g b a` in the `.obj`): rgb tints the albedo (occlusion, per-leaf variation), alpha is the **flutter weight** painted along the blade: 0 at the stalk or root (rigid, it follows its branch), 1 at the tip (full shimmer). The engine reads it into a second vertex stream; the lean with the wind always follows the object, only the flutter is painted. |
| **GPU-instanced scatter** | *Instance on Points* parts (moss, pebbles, small plants on a surface) are placed as **one template mesh plus one entity per copy**, grouped under a holder entity. Copies share mesh and material, so the renderer batches them into one instanced draw call, and each copy has its own wind phase. The merged geometry is still what the preview and **Export** use. This also holds for meshes with a painted colour stream (a third vertex buffer feeds the instanced foliage pipeline). |
| **Translucency** | Leaves, blades, fronds and petals let light through: the face turned away from the sun glows in the leaf colour (back-lit crowns stop going black), brighter when you look toward the sun. Values: leaves 0.55, blades and fronds 0.45, petals 0.4. |
| **Wind** | `wind_strength` is the sway **per metre of height above the entity origin**, so a tall crown moves more than the trunk base and grass moves at its tips. Trunk, branches and leaves use the same 0.012 (a 6 m crown leans about 20 cm in a gust, phased per tree so a forest does not move in lockstep); leaves add `wind_flutter` 0.6 (fast per-vertex shimmer). Low plants use 0.25. The shadow pass applies the same offset, so shadows move with the foliage. |

Since this pass the library is sharper and the leaves sit better on the tree:

| What | Now |
|---|---|
| **Resolution** | Bark, ground and rock bake at **1024 px** (was 512); the leaf atlas is **2048 x 1024** (eight 512 px leaves). Materials written at the old size are **rebuilt once** the next time you place. |
| **Leaf height map** | The leaf normal map carries a **height** in its alpha (veins stand proud of the blade, the blade rises from its edge) and the material uses a little parallax (0.02), so a leaf has depth instead of being a flat card. |
| **Bark is not stretched** | The bark picture goes round a limb a whole number of times and its length follows the limb's own girth, so the texels stay square on a twig as on a trunk (`bark_scale`: repeats round per metre of girth). |
| **Leaf size** | The broadleaf presets use leaves of 0.28 to 0.38 m on a 5 to 7 m tree (they were 0.5 to 0.75 m), with more of them and more branch levels; the **triangle budget** is spread evenly over the branches, so the crown is filled instead of the first branches taking it all. |
| **Round crown** | The Grow Branches node has two new parameters, **Extra main limbs** (`scaffold`) and **Limbs sweep up** (`lift`), both 0 by default so every other preset and old file grows as before. The Oak uses 4 and 0.5: eight main limbs spread evenly round the trunk (golden-angle azimuths, starting higher up) that leave it sweeping up and out, so the crown fills out instead of being a few spindly arms. |
| **Leaf shape** | Balanced leaves are built with 3 rows (5 in Detailed) and the broadleaf presets cup and arch them (*Fold* 0.55, *Droop* 0.4), so a leaf has a profile instead of lying flat; it is still a card, with the relief of its height map. |
| **Brighter leaves** | The leaf picture is lifted (brightness x1.45, saturation x1.12) when it is baked, into `<name>_leaf.png` and `_leaf_n.png`; older `_cards` files are rebuilt once. |
| **Shade** | Translucent surfaces (leaves, petals, blades) get a floor of scattered sky light in the shader, so the side of a crown away from the sun is dark green instead of black. Use *Brightness* on an edit node to push it further. |

These settings are also sliders in the **Material** tab (*Translucency*, *Wind sway*, *Wind speed*, *Leaf
flutter*) for your own materials, and live in the `.mat` as `wind_strength`, `wind_speed`, `wind_flutter` and
`translucency` (C ABI v9). Wind is time-based, so it plays in the viewport while the engine renders.

**Stylized (low poly)** keeps all of this: solid colours still sway, flutter and let light through, so a
5-sided trunk with blob crowns moves and glows like the detailed model. Parts called `rock`, `moss`, `ground`
and `body` stay still.

Material files written by earlier versions are not reused: the wind profile is part of the file name
(for example `green_leaf_w12f60t55.mat`), so placing again writes the new ones.

## 4d. Asset folders

Every generator asks one place (`uikit/asset_folders.rs`) where to write, and that place **reuses an existing
folder whatever its case** (a project with `textures/` keeps using it) and only creates the capitalised name
when there is none:

| Content | Folder |
|---|---|
| Nature meshes and `.nature` recipes | `Models/Nature/` |
| Nature `.mat` files | `Materials/Nature/` |
| Baked maps of those materials | `Textures/Nature/` |
| Texture Generator `.png` + `.texgraph` | `Textures/` |
| Texture Set projects | `TextureSets/` |
| Material Generator output | `Materials/` |

## 5. Placing models in the scene

A model reaches a scene in two ways. **Paint on terrain** adds it to the terrain's palette as a species and turns the vegetation
brush on: you paint where it lives and the engine arranges the plants (see [Painting vegetation](../terrain-editing/terrain-vegetation-guide.md)).
That is the way for anything that covers ground. **Place in scene** puts one model at the camera's focus, for a single tree or rock.

**Export** writes `Models/Nature/<name>_<part>.obj` (one per part) and the editable recipe
`Models/Nature/<name>.generator.nature` into the project's assets folder (see *Asset folders* below). **Place in scene** does that and builds the model as a **group entity** with one
child per part:

* the mesh goes on a **Mesh Filter** (primitive Custom) plus a Mesh Renderer;
* every part casts shadows; cut-out cards use alpha-tested shadows (see 4c);
* scattered parts become a holder entity with one child per copy (see 4c, GPU-instanced scatter);
* the group appears at the viewport's focus, is selected, and the placement is one undo step.

### Merge parts: one entity, a material slot per part

With **Merge parts** on (the default, a checkbox in the toolbar next to *Place in scene*; agent action `nature_merge_parts`) the parts that are not scattered copies
are placed as **at most two entities**: one for the solid parts (trunk, branches, roots, rocks) and one for the cut-out parts (leaves, petals,
blades; they keep their no-shadow setting). Each merged entity has **one mesh with a sub-mesh per part**: Place writes
`<name>_solid.obj` / `<name>_foliage.obj` with a `usemtl <part>` group per part (the engine turns every group into a sub-mesh), and fills the
Mesh Filter's **Material slots** with each part's `.mat`, in the same order (`a.mat;b.mat`, an empty slot uses the entity's own material).
Material slots are an engine feature, not a Nature trick: any OBJ with `usemtl` groups or a glTF with several primitives takes them (see
`micromeshes.md` and the roadmap). Switch Merge parts off to get one entity per part again.

### Micromesh on placing

With **Micromesh** on (also in the toolbar; agent action `nature_micromesh`) a solid part of **3 000 triangles or more** is placed with the Mesh
Renderer's Micromesh switch on, so dense rocks and trunks draw as a GPU-selected cluster cut (see `micromeshes.md`). Cut-out cards and
scattered copies never get it (alpha-tested and instanced paths stay as they are); a part with wind sway falls back to a plain draw by itself.

### Add to scatter plan: from one tree to a forest

**Add to scatter plan** (toolbar; agent action `nature_add_to_scatter`) writes the model into the project's `Scatter/default.scatter` as a **composite
class**: the solid and the foliage meshes are written as merged OBJs with their material slots, and the class lists them as `part` lines, so every
instance the scatter action places is an empty entity with one child per part. Spacing comes from the model's footprint (a 6 m crown gets about 2.4 m of
radius and 7 m between cells), the scale range is 0.8 to 1.3, and *where* starts as gentle slopes; edit the plan to change any of it
(*Terrain* tab > *Edit scatter plan*). See *Scatter on a terrain* in `terrain-generator-guide.md`. Tested end to end: an Oak added from the Nature tab
is planted by the Terrain tab's *Scatter* as a forest of two-part trees (`nature_models_scatter_from_the_terrain_tab_as_composite_instances`).

<figure class="doc-figure">
  <img loading="lazy" src="../../images/doppio/nature/material-slots.png" alt="One rock with two sub-meshes drawn with the slots moss;stone and stone;moss, and a Pink Flower placed merged">
  <figcaption>Material slots in the engine. Left and middle: the same two-group rock, <code>Material slots</code> = <code>moss;stone</code> and
  <code>stone;moss</code>. Right: the Pink Flower placed with Merge parts, 4 entities become 2 (stem and leaf share one, petals and centre the
  other), each with its own slot list. Regenerate with <code>scripts/render-material-slots-docs.sh</code>.</figcaption>
</figure>

## 6. Files, scripting and agents

`.nature` is text: the header `CAFNATURE2`, the name and quality, then the `NATUREGRAPH1` node and link lines
(including any project asset paths). Loading it rebuilds exactly the same model. Without a window or engine:

```bash
doppio-material nature --list
doppio-material nature Oak --out /tmp/nature --quality 2
doppio-material nature --all --out /tmp/nature --seed 7
```

MCP (`--features agent`): query `nature` (graph, nodes, parameters, presets); actions `nature_apply_preset
{ name }`, `nature_add_node { op }`, `nature_connect { from, output, to, input }`, `nature_set { node, param,
value | string, quality, name }`, `nature_export` and `nature_place`. Headless: fixture `nature` builds an
engine-backed scene of generated models (`reset` accepts a `preset`).

### Variants from a recipe

The saved recipe is also an input for other tools. `doppio-material variants Oak.generator.nature --out DIR --count 8 --seed 3`
bakes eight deterministic variants: every node's `seed` is moved by a hash of the variant seed, and the OBJ parts go into
`DIR/<name>_<key>/`, where the key hashes the recipe's graph, its `generator_version`, the seed and the quality. Running
it again reuses the folders; editing the recipe changes the key. A scatter or vegetation generator is meant to call the same
function (`uikit::recipe_ref::nature_variants`). See [`generator-recipes.md`](generator-recipes.md).

## 7. Engine fixes found while building this

* **A crash in `propagateTransforms`**: a group whose children had no world matrix yet added the component
  while the hierarchy was being iterated, which invalidated the iteration. New matrices are now collected
  first and written afterwards (C++ test in `tests/test_scenemanager.cpp`).
* Custom meshes are drawn from the **Mesh Filter**, not from the Mesh Renderer's `Mesh` path, so placement
  sets the filter.

## 8. Limits and roadmap

### Leaves: what is done, what is still missing

<figure class="doc-figure">
  <img src="../../images/doppio/nature/nature-oak-round-crown.png" alt="The Oak placed in the engine: a round crown of cupped, green leaves on main limbs that sweep up and out" loading="lazy">
  <figcaption>The Oak placed in a project, as the engine draws it, with the round crown, the smaller cupped leaves and the lifted leaf
  picture. Rendered from the placed entities with a directional light.</figcaption>
</figure>

<figure class="doc-figure">
  <img src="../../images/doppio/nature/nature-oak-atlas.png" alt="An oak with the broadleaf atlas: different shapes, tints, folds and droop" loading="lazy">
  <figcaption>An oak with the broadleaf atlas: different shapes, tints, folds and droop</figcaption>
</figure>


**Done (the first refinement of vegetation):**

* **Leaves of many shapes.** The Leaves node's *Leaf shapes* option uses a **4 x 2 atlas** baked from the Texture
  Generator's leaf operator: ovate, serrated, narrow, rounded, dark mature, young yellow-green, dry-edged and
  lobed leaves (*Broadleaf Mix*), or the autumn palette (*Autumn Mix*). Every card picks a random cell, so a crown
  mixes shapes and tints; card sizes vary from 0.55x to 1.35x. Oak, Birch, Autumn Maple, Ancient Oak and the
  other broadleaf presets use it.
* **Leaves that are not a flat quad.** Each card is a **folded, drooping blade**: three vertices across (the
  edges sit lower than the midrib, a shallow V), 2-4 segments along it by quality, the tip drooping under its
  weight and a little twist. *Fold* and *Droop* are node parameters. A test checks the atlas is sampled in full,
  the blade is not planar and Detailed has more segments than Balanced.

**Still missing:**

* **Real 3D leaf meshes only near the camera.** *Leaf* and *Place Leaves* build them, but for the whole crown. (The translucent back face and the card normal map are done,
  see 4c.)
* **Compound leaves** as atlas cells (sprigs and needle sprays are done, see section 3; the Texture Generator has *Compound Leaf* and *Fern Frond*, each
  a single picture). Per-leaf tint now comes from the painted vertex colour as well as the atlas cells.
* **Bark from the mesh bake.** The generated bark (4c) tiles in UV space; the same bake used by the Rock Surface
  (curvature, AO, height) could drive knots, peeling, moss on the shady side, roots flaring into the ground,
  broken branches and stumps (the reference is a mossy rotten stump).
* **Ground cover that blends.** Moss carpets and low grass mixed with leaf litter, twigs, cones and small
  plants, as a **blended ground material plus instances**: moss as a surface layer (it already is one on rocks)
  and as thick clumps; grass as GPU-instanced blades with colour variation and dry patches.
* **Trees as a model plus a texture set**: a trunk mesh with its bark set, branch tubes with their own, and
  leaf clusters, all driven from the same graph and quality range.

References for the target: a photoreal mossy stump with ferns, clover and leaf litter around it; a dense
oak crown with varied, curved leaves.

* The Rock Surface node covers **rock only** for now; bark, grass-card and soil surfaces use the same bake with other layers. Steep faces of a very lumpy rock still stretch a little in the cube atlas (a seam-aware unwrap would fix it).
* Material slots exist now (see *Merge parts*); what is left for hi-fi vegetation is the root flare and the ground-contact blend.
* The slot list is one text field of at most ~250 bytes: about seven slots with project-relative paths. Placement keeps the slots that fit whole
  and reports the rest.
* Grass and fern presets still use the earlier blades and fronds; the new growth only covers trees and shrubs.
* Painted colour exists only on leaf cards and blades (trunks and rocks are white). Plants of a terrain get coarser levels with distance
  (see [terrain vegetation](../terrain-editing/terrain-vegetation-gpu.md)); there is no billboard impostor for the farthest trees.
* The preview is a quick shape render without textures or shadows; **Place in scene** shows the real thing.
* `.obj` only (no `.glb` writer yet).
* Scattering over terrain, biomes and density maps belong to the terrain generator, which is separate.

Scatter, LOD and impostors are planned in [`photoreal-world-roadmap.md`](../photoreal-world-roadmap.md).

## 8b. Near-photoreal trees with what exists today

A photoreal tree is not one feature: it is a **silhouette** that is irregular, **bark** with real relief, a crown
whose leaves differ and shade each other, **light that goes through the leaves**, **motion**, and above all
**variety** (no two trees alike). The tool already has an answer for most of these; this section is the recipe to
combine them, then an honest list of what is still short of a close-up photograph.

<table class="doc-table">
  <thead><tr><th>Ingredient</th><th>Status</th><th>How to get it now</th></tr></thead>
  <tbody>
    <tr><td>Irregular skeleton</td><td>Done</td><td><strong>Grow (Space Colonization)</strong>: <em>Leaf masses</em>, <em>Uneven outline</em>, <em>Gnarl</em>; or <strong>Grow Branches</strong>: <em>Gnarl</em>, <em>Droop</em>, 3-4 levels, <em>Branches start at</em> 0.3-0.4, a high segment budget, different seeds</td></tr>
    <tr><td>Bark relief and colour</td><td>Done (UV-space)</td><td>generated oak, pine or birch bark: parallax furrows, occlusion in the cracks, moss in oak crevices; stack your own scans with <strong>Texture</strong> nodes</td></tr>
    <tr><td>Roots and trunk base</td><td>Partial</td><td><strong>Roots</strong> node (flare is geometry, not a blended skirt)</td></tr>
    <tr><td>Varied leaves</td><td>Done</td><td>4 x 2 leaf atlas, folded and drooping cards, 0.55-1.35x sizes, dark inner leaves</td></tr>
    <tr><td>Leaf shading</td><td>Done</td><td>baked crown occlusion in the vertex colour, normal map from the card, alpha-tested shadows, <em>translucency</em></td></tr>
    <tr><td>Motion</td><td>Done</td><td>wind sway shared by trunk and crown, painted flutter on the leaf tips, phase per tree</td></tr>
    <tr><td>Variety across a forest</td><td>Done</td><td>Terrain Vegetation (<em>Tint</em>, <em>Colour jitter</em>, several recipes per species), the <a href="../world-composition.md">World Composer</a>, or seeded variants (<code>doppio-material variants</code>)</td></tr>
    <tr><td>Season, rain, snow, age</td><td>Done</td><td>run-time modifiers on the Mesh Renderer or the material: tint, wetness, snow, age</td></tr>
    <tr><td>Mass of trees</td><td>Partial</td><td>terrain plants are instanced and get coarser levels with distance; no impostors yet</td></tr>
  </tbody>
</table>

### The recipe (a mature broadleaf, about 12 m)

1. **Quality: Detailed.** It adds segments, rounder trunks and the roots; keep the preview on Balanced while you edit.
2. **Skeleton.** *Grow Branches*: Height 12, Trunk radius 0.35-0.45, Branch levels 4, Branches per limb 4-5, Branch angle
   40-55, Child length 0.55-0.65, Taper 0.85, **Gnarl 0.4-0.55**, **Droop 0.2-0.3**, Branches start at 0.35, Segment budget
   4000-6000. Gnarl and droop are what separate a tree from a diagram; change only the seed to get a sibling.
3. **Trunk.** *Branch Tubes* with ~10-12 sides, then a **Roots** node (6-9 roots, Dive below ground 0.4) merged into the same
   part so the base flares. Add a *Texture* node after it (see below) instead of one flat bark preset.
4. **Bark material.** A *Library Material* for the generated oak bark gives relief and occlusion. For a close-up, wire
   *Texture* nodes in this order into the trunk: **Albedo** (your bark scan, *Per metre* 0.5), **Normal** (the scan's
   normal map, *Add*), **ORM** (its roughness and occlusion), then a second **Albedo** with a moss or lichen image
   (*Multiply*, strength 0.4, tint toward green) so the shady lower trunk is not the same colour as the upper limbs.
   *Per metre* keeps the same texel density on a 12 m trunk and on a 2 m branch.
5. **Leaves.** *Leaves* on the outer limbs and ~0.45 on the inner ones, **Leaf shapes: Atlas**, Leaf size about 5-7 % of
   the tree height, Fold 0.35, Droop 0.3, triangle budget 15000-30000. The atlas gives eight shapes and tints; the inner
   leaves automatically use the dark cell and carry baked occlusion, which is most of the "depth" in the crown.
6. **Leaf material.** A *Leaf / Petal Texture* with the broadleaf atlas, or your own PNG with alpha through a *Texture*
   node (it becomes cut-out and casts shadows through its alpha). Add a *Material* node: **Translucency 0.5-0.6, Wind sway
   0.012 (the same as the trunk), Leaf flutter 0.5-0.7**. The sway must match the trunk's or the leaves detach from the
   branches.
7. **Ground contact.** Put the tree on the terrain with *Place on Ground*; scatter *Instance on Points* moss, fern and
   leaf-litter parts around the base (they place as batched copies with their own wind phase).
8. **Variants.** Save the recipe and bake eight to sixteen seeds (`doppio-material variants Oak.generator.nature --count 12`)
   so a stand of trees is not twelve copies. Scale (0.8-1.25) and a tint jitter of a few percent per channel are the second
   half of the variety; the scatter core generates both per instance.

### Lighting and rendering settings that matter

* A **directional light with cascaded shadows** and the environment sky: leaves look right only when light reaches them
  from behind. Translucency is what stops a back-lit crown from going black.
* Keep **alpha-tested shadows** on (default): the crown shades itself and the trunk.
* Leave **Photon** or ambient occlusion on for contact darkening between the trunk and the ground.
* Use the **run-time modifiers** instead of re-baking: *Age* 0.2-0.4 on an old tree, *Wetness* after rain (darker bark,
  glossy leaves), *Snow* by season, a warm *Tint* for autumn.

### What is still short of a close-up photograph

<details>
  <summary>Honest list, and which roadmap closes each item</summary>
  <ul>
    <li><strong>Most crowns are cards, not meshes.</strong> At a metre the silhouette is a card with an alpha edge. <em>Leaf</em> and <em>Place Leaves</em> make real leaves, but nothing swaps them in only near the camera yet.</li>
    <li><strong>Bark is tiled in UV space.</strong> No knots, peeling plates, broken stubs or moss that follows the shady side: the mesh bake that drives the Rock Surface could do it (<em>Bark from the mesh bake</em>).</li>
    <li><strong>One material per kind of surface.</strong> A merged entity has a material slot per part (trunk, branches, roots, each with its own bark), but solid and cut-out parts stay two entities because shadows are per entity.</li>
    <li><strong>No subsurface scattering model.</strong> Translucency is a back-lit term, not light diffusing inside a leaf or bark.</li>
    <li><strong>No impostors.</strong> Plants of a terrain have levels of detail (<a href="../terrain-editing/terrain-vegetation-gpu.md">terrain-vegetation-gpu.md</a>), but the farthest trees are still drawn as geometry (<a href="../photoreal-world-roadmap.md">photoreal-world-roadmap.md</a>, phase 4).</li>
    <li><strong>The Nature tab places one model at a time.</strong> To cover a terrain, use the recipe as a species in Terrain Vegetation or as a class in the <a href="../world-composition.md">World Composer</a>.</li>
    <li><strong>Global illumination is screen-space for direct light.</strong> Light bouncing under a crown is approximate until Photon injects the real lights (<a href="../graphics-roadmap.md">graphics-roadmap.md</a>, phase P-A).</li>
    <li><strong>Dense geometry.</strong> A 100k-triangle trunk with real bark geometry needs the cluster renderer, and it exists: turn on <strong>Micromesh</strong> in the Mesh Renderer of a placed opaque part (rocks, trunks, boulders) and it draws as a GPU-selected cluster cut with shadows, vertex colours and sub-meshes (see <a href="micromeshes.md">micromeshes.md</a>; 6x fewer triangles on dense rocks, 3x on a dense forest). Placing switches it on for solid parts of 3 000 triangles or more (the <strong>Micromesh</strong> checkbox), and alpha-tested foliage cards and wind-animated parts stay on the instanced path by design.</li>
  </ul>
</details>

### Quality checklist before you place a hero tree

| Check | Target |
|---|---|
| Triangles | 40-120 k for a hero tree at Detailed, 8-20 k at Balanced, under 2 k at Stylized |
| Silhouette | no two limbs parallel, taper and gnarl visible from 30 m |
| Bark | relief visible in grazing light, at least two colour layers, no visible tiling from 5 m |
| Crown | dark interior, bright rim, sun glowing through leaves from behind |
| Motion | trunk and crown sway together, only the tips flutter |
| Forest | 8+ variants, per-instance scale and tint, wetness or age set by the world, not baked |

## 9. Regenerating the images

```bash
./scripts/render-nature-docs.sh       # the three preview sheets (software renderer, no engine)
./scripts/capture-nature-docs.sh      # headless screenshots of the tab and the placed scene (needs libcaffeine-capi)
```

The tree portraits come from a test that places each preset in a fresh engine and renders it offscreen
(`DOPPIO_NATURE_PORTRAIT_ONLY=Oak,Pine` limits the list):

```bash
cd doppio && DOPPIO_NATURE_PORTRAITS=/tmp/portraits cargo test -p doppio-ui --lib nature_engine_portraits_for_review
```

## Golden rule: every material is an asset

The Library Material, Leaf / Petal Texture and Solid Colour nodes (and every preset) are only
**moulds**. Applying a preset, or placing a model, writes each material's picture and `.mat` into
`Nature/Materials/` in your project and turns the node into **Your Material (.mat)** pointing at
them. Nothing stays hidden in the menu: open the `.mat` in the Material tab, repaint the PNG, or
point the node at another file. A material is only written once, so your edits to it are kept.
Your Material and Your Texture carry *Shapes across / down*, the atlas layout of the picture, which
the Leaves node reads to know how many leaf shapes it holds.

### Opening old `.nature` files

Files saved before materials became nodes (`NATUREGRAPH1`) are migrated when they load. Each Part gets the
material node its old choice meant (library, texture, solid colour with its old colour, your `.mat` or your
PNG with its old path). The Leaves node is wired to its leaf part's texture so it reads the atlas from it,
and its old size in metres becomes a share of the tree height (measured on that tree), with fold and droop
kept. Saving writes the new format (`NATUREGRAPH2`), which older builds cannot open. A leaf-shape choice
of "atlas" on a single-picture texture is not carried over: the layout now comes from the texture.

## Using it in a world

The [World Composer](../world-composition.md) places nature recipes by reference: a `class` line names a
`*.generator.nature` recipe and the composer bakes its variant pool, so editing the recipe changes every tree of the
world. Expose a parameter of the graph and a composition can drive it from the ground with
`adapt param.<name> <mask>`: a crown that grows larger near water, for instance. The graph text declares it with one
line per parameter, `expose <name> <node>.<param> [min max]` (for example `expose rough 2.amount 0.1 1.25`); without
a range the parameter's own range applies, and a graph with nothing exposed is unchanged, so old recipes and their
bake caches stay valid. A `unique on` class is baked once
per instance, for hero objects.

## Make your own foliage and ground

Nothing in the library is closed: every picture is a graph you can open, change and export.

| What | Where |
|---|---|
| Bark | Material Generator, nodes <em>Bark Flakes</em>, <em>Bark Plates</em> and <em>Papery Bark</em>. Library barks used by a tree are in <code>Materials/Nature</code> with their graph beside them; bake and save, and the trees wear the change. |
| Leaves, fronds, grass | Texture Generator, nodes <em>Leaf</em>, <em>Fern Frond</em> and <em>Grass Blade</em>. <em>Export</em> writes the picture and, beside it, <code>_n.png</code> (relief) and <code>_orm.png</code> (roughness, and in its alpha the light that gets through). |
| Your leaf on a plant | Nature Generator, node <em>Your Texture</em>: it finds the two maps by their names. |
| Twigs for a crown | Nature Generator: build a twig (<em>Shoot</em>, <em>Leaf Sites</em> with <em>Seen from: The front</em>, <em>Leaf</em>, <em>Place Leaves</em>) or start from the presets <em>Broadleaf Twig</em>, <em>Autumn Twig</em>, <em>Fir Spray</em> and <em>Pine Tuft</em>. <em>Bake Card</em> looks at the model from the front in eight variations and writes a cut-out material with colour, relief, roughness and thickness. Put it in a tree with <em>Your Material</em>. |
| Real grass and fallen leaves | Nature Generator: the <em>Meadow Patch</em> and <em>Fallen Leaves</em> presets. <em>Grass Blades</em> has <em>Dry blades</em>; <em>Ground Points</em> lays anything on the ground, with its own tilt and lift. Under them, the ground materials <em>Dead Grass</em> (node <em>Grass Thatch</em>) and <em>Forest Floor</em> (node <em>Leaf Litter</em>). |
| Shape of a crown | Nature Generator, node <em>Grow (Space Colonization)</em>: <em>Leaf masses</em> builds the crown from separate rounded masses with air between them, <em>Uneven outline</em> makes its sides differ. <em>Trunk runs into the crown</em> keeps the trunk upright up there instead of bending to the first mass. For conifers, <em>Grow Branches</em> has <em>Loose whorls</em> and <em>Leaves</em> has <em>Sprays hang</em>. |
| Broken rock | Nature Generator, node <em>Fracture</em>: joints in three directions at unequal distances; <em>Closed joints</em> leaves fewer of them open and <em>Steps between blocks</em> shifts the slabs. The stone itself is the <em>Weathered Rock</em> node of the Material Generator. |
| Twigs darker than the trunk | Nature Generator, node <em>Branch Tubes</em>: <em>Dark young twigs</em>, and below which radius (<em>Twigs are thinner than</em>). The <em>Birch</em> preset uses it. |
| Colour of a species | Terrain Vegetation: <em>Tint</em> and <em>Colour jitter</em>, which makes every plant a little different. |
| Terrain layers | Terrain Paint: select a material in Assets and press <em>Use selected material or picture</em>. The height in the alpha of its normal map decides which layer shows where two meet. |
