# Scripting API: parity and roadmap

<div class="doc-meta">
  <span class="doc-badge doc-badge--reference">Reference</span>
  <span>Last updated: <time datetime="2027-01-02">2027-01-02</time></span>
  <span>Source: <a href="https://github.com/devscafecommunity/caffeine/tree/main/src/caffeine/script"><code>src/caffeine/script</code></a></span>
</div>

<p class="doc-lede">One scripting surface, two languages. This page says what Lua and Dryad do today, what is broken, and in which order the API will grow without letting the two drift apart. It is the starting point for anyone about to work on scripting.</p>

## 1. Design rules

1. **One name, one meaning.** Every capability exists in both languages with parallel names: Lua `caffeine.<area>.<verb>`, Dryad `caffeine_<area>_<verb>`. Name tables (keys, axes and actions) are shared C++ (`ScriptInputNames.hpp`), so both accept the same strings.
2. **One declaration.** A function is declared once, in `src/caffeine/script/api/<namespace>.json` (names, typed parameters, result, text), and implemented once, as `Api::Impl::<namespace>_<name>`. `python3 scripts/gen-script-api.py` writes the table that binds it to Lua and to Dryad with the same arguments, and refuses a function that is not in both. No new function gets a hand-written binding; the namespaces that still have them move into the table one by one.
3. **Thin bindings.** Logic lives in engine modules (`ScriptWorldApi.hpp` and friends); an implementation calls it. A function never crashes on an invalid id, a missing world or an unknown name: in the table, a wrong or missing argument reads as the neutral value of its type (0, false, empty).
4. **Reflection first.** Component data goes through `caffeine.component` / `caffeine_component_*`, driven by the reflection registry, so a new component is reachable from scripts without new bindings.
5. **Messages remain the editor's only mutation path.** Scripts act on the game world, not on editor state.
6. **A feature is done when it is tested in both languages** (`tests/test_script_api.cpp`, `tests/test_script.cpp`, `tests/test_dryad_host.cpp`) and declared in the `src/caffeine/script/api/*.json` registry, which generates the [reference](api/index.md).

## 2. Parity matrix

| Area | Lua | Dryad |
|---|---|---|
| `onCreate`, `onUpdate`, `onFixedUpdate`, `onDestroy` | yes | yes |
| Contacts, 2D and 3D: `onCollision`, `onCollisionExit`, `onTriggerEnter`, `onTriggerExit` | yes | yes |
| `onPostProcess` | yes | no |
| Position and scale | yes (`caffeine.world.getTransform` / `setTransform`) | yes (`caffeine_set_position`, `caffeine_translate`, scale) |
| Components through reflection | yes | yes |
| Time | yes | yes (`caffeine_time_*`) |
| Input: keys, axes, actions, mouse | yes | yes (`caffeine_input_*`) |
| World: create, destroy, alive, distance | yes | yes (`caffeine_world_*`) |
| Entities and hierarchy | yes | yes |
| Math | yes (2D and 3D vectors, scalars) | yes (20 `caffeine_math_*` natives, no vectors) |
| Deterministic random | yes | yes |
| 3D physics: rays, forces, velocity, gravity | yes | yes |
| Audio, scenes, session | yes | yes |
| Game states (`caffeine.gameState`) | yes | yes |
| Exposed variables (`Properties`) | yes | yes |
| Isolated copy per entity (`Isolated`) | yes | yes |
| Reload while the game runs | yes | yes |
| Messages and failures in Doppio's Console | yes | yes |
| Events, UI, 2D drawing, picking, assets, native modules | yes | no |
| Animation, effects, navigation, post-process, procedural | yes | no |

In total, 248 functions across 31 namespaces: Lua has 219 and Dryad has 121. 92 exist in both, 34 of them from the table; 127 are still Lua only and 29 Dryad only.

## 3. Known issues

Current behaviour that contradicts what a script expects, checked against the code on 2027-01-02. What phase S0 fixed is ticked in the roadmap below.

| Issue | Where | Effect |
|---|---|---|
| `caffeine.world.hasComponent` knows four names | `ScriptEngine.cpp`: only `Transform`, `Sprite`, `RigidBody2D`, `Collider2D` | For the others, use `caffeine.component.has` |
| `onCollision` runs every frame in 2D and once in 3D | `PhysicsSystem2D` reports a pair every frame it overlaps and never says when it stops | A 2D script has to tell the first touch from the rest itself, and gets no `onCollisionExit` |
| A contact has no details | The hooks get `(entity, other)`; the point, normal and impulse stay in the event | A script cannot place a spark where two things hit |
| `onPostProcess` is Lua only and does not reload | `ScriptSystem.cpp` drives it on its own, outside the hooks' dispatcher | A `.dyd` cannot drive a post-process component |
| A Dryad error has no line | The language's messages carry none | The Console names the file and the hook only |

## 4. The Script component

`ScriptComponent` is more than a path. Its fields show in the Inspector through reflection and are saved with the scene; older scenes load with the defaults.

| Field | Default | Meaning |
|---|---|---|
| `Script` | empty | `.lua` or `.dyd` path, relative to the project |
| `Enabled` | on | a disabled script is skipped entirely: no `onCreate`, no updates |
| `Order` | 0 | lowest runs first in the frame; ties keep entity order |
| `Properties` | empty | per-entity values for the exposed variables, e.g. `speed=4.5; god=true; label=hi` (Lua and Dryad) |
| `Isolated` | off | this entity runs its own copy of the script, with private globals (Lua and Dryad); the copy is freed with the entity |

`Properties` entries are separated by `;` or a new line. The value is a boolean for `true`/`false`, a number when it fully converts, and text otherwise; malformed entries are ignored. They are applied before each of that entity's hooks. Without `Isolated`, the state is shared per file in both languages, so per-entity values change the shared globals before each hook instead of creating private ones.

### Grouping scripts

Scripts are sorted into groups and subgroups in two ways (`ScriptCatalog.hpp`):

1. **Header tags**, in the first 40 lines, after `--`, `//` or `#`: `@group Gameplay/Combat/Melee`, `@name Sword swing`, `@description ...`, `@tags weapon, player`.
2. **Folders**: without `@group`, `scripts/Gameplay/AI/patrol.lua` lands in the `Gameplay/AI` group.

`scanScripts(projectRoot)` reads every `.lua` and `.dyd` under `scripts/`; `buildScriptTree` returns a sorted tree (`find("Gameplay/Combat")`, `totalScripts()`), with loose scripts under **Ungrouped**. It is not wired to the Assets panel or the component picker yet.

## 5. Coverage: what the engine has and scripts cannot reach

| Engine module | Scripts today | Missing |
|---|---|---|
| 3D physics (`PhysicsWorld3D`) | `caffeine.physics3d`: rays, forces, impulse, velocity, gravity, surface rule | collision and trigger callbacks (the events already exist), overlap queries |
| 2D physics | `onCollision`, velocity and body in `caffeine.world` | trigger enter and exit, 2D rays |
| Audio (`AudioSystem`) | `caffeine.audio`: WAV, 2D position, handles, volume, loop, listener | OGG/MP3, 3D sources, the `AudioEmitter` component, per-sound pitch |
| Scenes | `caffeine.scene` (load, reload, current) and `caffeine.session`, in the runtime and in Play | additive loading, transitions |
| Camera and lights | components through `caffeine.component` | `screenToRay`, `worldToScreen`, look-at |
| Terrain, water, fluids | components only | terrain height, water height, splat painting |
| Prefabs | none | instantiate with overrides |
| Assets | text only | load textures, meshes and materials |
| Photon and render features | forward-render and post-process | Photon quality, reflections and probes |
| Timers and coroutines | none | `after`, `every`, `wait` |
| Saving and data | none | persistent storage, JSON |

## 6. Roadmap

Each step ships with tests in both languages, a registry entry and a page in this section.

### Phase T — One table for both languages and the nodes

- [x] The table: declared in the registry, implemented once, bound to Lua and Dryad by `ScriptApiLua.cpp` and `ScriptApiDryad.cpp`; whole numbers reach Lua as integers.
- [x] `entity`, `hierarchy`, `random`, `time` and `gameState` come from the table. Dryad gained `caffeine_entity_is_alive`, `caffeine_time_seed`, `caffeine_time_set_seed` and the five `caffeine_game_state_*` natives.
- [x] `list.length` and `text.of`, for what Dryad has no way of its own to do: count a list and write a number as text.
- [x] The hooks are declared once too, in `hooks.json`: the engine's dispatcher, the script editor's help and the [hooks page](api/hooks.md) are built from it.
- [x] Doppio's script editor (hover cards, completion, Ctrl+click) reads the registry: every function of both languages, with its parameter types.
- [ ] The node editor offers one node per function of the table.
- [ ] Move the hand-written namespaces into the table: the 58 functions bound twice, the 127 that are Lua only and the 29 that are Dryad only.
- [ ] A result with named fields (a ray hit, a transform), for the functions that give a Lua table today.

### Phase S0 — Fix what already exists

- [x] `onFixedUpdate` on every entity: the fixed steps are taken once per frame, for Lua and Dryad alike.
- [x] `onDestroy`, called while the entity can still be read: when it is destroyed (by a script, the physics or the host), when its script is removed, disabled or replaced, before a scene change and when the game stops. The isolated copy is freed with it.
- [x] `require` gives the module's value and runs its file once, as plain Lua does.
- [x] Lua scripts reload while the game runs, as Dryad did: the `ScriptSystem` looks at the files twice a second. A reload is `onDestroy` with the old code and `onCreate` with the new; a file that no longer loads keeps the old code.
- [ ] `caffeine.world.hasComponent` through the reflection registry.
- [x] Error reports: the script's file, the hook and the message, once per failure, in the log and in Doppio's Console (C ABI v41, `caffeine_session_game_messages`). A Lua message carries the line; a Dryad one does not, because the language gives none.
- [x] Dryad hooks take as many parameters as they declare (`onCreate(entity)`).
- [x] A length for lists in Dryad: `caffeine_list_length`.
- [x] Contacts reach scripts at all: the game loop dispatches the events the physics queues. Nothing did, so `onCollision` never ran in the game, in Lua either.
- [x] Destroying an entity twice does nothing the second time; it used to remove another entity.

### Phase S1 — Close the parity gaps

- [x] `onCollision` and `onDestroy` in Dryad: one dispatcher in the `ScriptSystem` runs both languages.
- [x] An isolated copy per entity (`Isolated`) in Dryad.
- [ ] `onPostProcess` in Dryad.
- [ ] Events in Dryad: `caffeine_events_emit/on/off` over the `EventBus`.
- [x] Lookup by name and hierarchy (`caffeine.entity`, `caffeine.hierarchy`), in both languages.
- [ ] `caffeine.entity.findWith(component)`.
- [ ] Prefabs: `instantiate(prefab, position)`, `destroyAfter(entity, seconds)`.

### Phase S2 — Structure and ergonomics

- [ ] An entity object in Lua (`local e = caffeine.entity(id)`, `e:position()`, `e:get("Light")`) over the same functions, plus `Vec3` and `Quat` userdata with operators.
- [ ] Timers and coroutines: `caffeine.timer.after/every/cancel` and `caffeine.wait(seconds)`, on a scheduler driven by the `ScriptSystem`; the Dryad equivalent as natives.
- [x] Per-entity values for the exposed variables (`Properties`), in Lua and Dryad.
- [ ] A module system for Dryad (`import`) resolved from the project root.

### Phase S3 — 3D gameplay surface

- [x] 3D physics: `raycast`, `addForce`, `addImpulse`, `setVelocity`, gravity.
- [x] 3D contacts in scripts: `onCollision`, `onCollisionExit`, `onTriggerEnter`, `onTriggerExit`.
- [ ] 3D physics: the point, normal and impulse of a contact; `overlapSphere`.
- [ ] 3D camera and picking: `screenToRay`, `worldToScreen`.
- [x] Audio: `play`, `stop`, `pause`, `setVolume`, `setLoop`, listener.
- [ ] Audio: 3D sources.
- [x] Scenes: `load`, `reload`, `current` and the session across scenes.
- [ ] Animation, navigation and effects parity in Dryad.

### Phase S4 — Tools

- [x] API reference generated from the registry (`src/caffeine/script/api/*.json`), checked by a test.
- [x] Script editor assistance: hover cards, Ctrl+click to the definition and completion, from the same reference.
- [ ] Parity matrix generated from the registry.
- [ ] Sandbox limits: per-frame instruction budget, memory limit, watchdog for stuck scripts.
- [ ] Reload that keeps script state where the exposed variables allow it.
- [ ] Debugging: breakpoints and a variables view in the script editor (Lua first).
- [ ] Show the script group tree in the Assets panel and in **Add Behaviour**, with group filter and tag search.
