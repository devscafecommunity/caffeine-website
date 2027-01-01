# Scripting API: parity and roadmap

<div class="doc-meta">
  <span class="doc-badge doc-badge--reference">Reference</span>
  <span>Last updated: <time datetime="2027-01-01">2027-01-01</time></span>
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
| `onCreate`, `onUpdate`, `onFixedUpdate` | yes | yes |
| `onCollision` (2D) | yes | no |
| `onPostProcess` | yes | no |
| `onDestroy` | never called | no |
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
| Isolated copy per entity (`Isolated`) | yes | no |
| Reload while the game runs | no | yes |
| Events, UI, 2D drawing, picking, assets, native modules | yes | no |
| Animation, effects, navigation, post-process, procedural | yes | no |

In total, 246 functions across 29 namespaces: Lua has 217 and Dryad has 119. 90 exist in both, 32 of them from the table; 127 are still Lua only and 29 Dryad only.

## 3. Known issues

Current behaviour that contradicts what a script expects. Checked against the code on 2026-12-29, the last two rows on 2027-01-01; they are the first thing to fix (phase S0).

| Issue | Where | Effect |
|---|---|---|
| `onFixedUpdate` only reaches the first entity | `ScriptSystem.cpp`: `consumeFixedSteps()` is called inside the entity loop and empties the pending steps | Each frame, only the first scripted entity gets the fixed steps; the others (and Dryad scripts, when there is Lua) get none |
| `onDestroy` is never called | `ScriptEngine::callOnDestroy` exists, but nothing calls it | Clean-up code in a script never runs |
| `require` does not return the module | `RuntimeScriptBindings.cpp`: runs the file in its own environment and returns `nil`, again on every call | Code can only be shared by putting it in a shared table such as `caffeine` |
| Lua scripts do not reload during Play | `ScriptWatcher` is not wired; the editor does not call `reloadScript` | Changes only apply on the next Play (Dryad already reloads) |
| `onCollision` does not reach Dryad | `GameSimulation.cpp` calls the Lua engine's `callOnCollision` even for `.dyd` | A `.dyd` with `onCollision` is silently ignored |
| 3D collisions do not reach scripts | The `OnCollision3D` / `OnTrigger3D` events exist, but no subscriber calls scripts | There is no way to react to 3D contacts or triggers |
| `caffeine.world.hasComponent` knows four names | `ScriptEngine.cpp`: only `Transform`, `Sprite`, `RigidBody2D`, `Collider2D` | For the others, use `caffeine.component.has` |
| Isolated copies are not freed | `ScriptSystem.cpp`: the `path#id` environment stays in memory | With many entities created and destroyed, memory grows |
| A Dryad hook has to take two parameters | `DryadHost::call` always passes `(entity, dt)` | `function onCreate(entity)` fails with "Function expects between 1 and 1 arguments, got 2"; write `onCreate(entity, dt)` |
| Dryad has no plain way to measure a list | A Dryad array has no `length`; only the built-in `__runtime_array_length(list)` counts it | A script needs that name to walk what `caffeine_entity_find_all` or `caffeine_hierarchy_children` give |

## 4. The Script component

`ScriptComponent` is more than a path. Its fields show in the Inspector through reflection and are saved with the scene; older scenes load with the defaults.

| Field | Default | Meaning |
|---|---|---|
| `Script` | empty | `.lua` or `.dyd` path, relative to the project |
| `Enabled` | on | a disabled script is skipped entirely: no `onCreate`, no updates |
| `Order` | 0 | lowest runs first in the frame; ties keep entity order |
| `Properties` | empty | per-entity values for the exposed variables, e.g. `speed=4.5; god=true; label=hi` (Lua and Dryad) |
| `Isolated` | off | Lua only: this entity runs its own copy of the script, with private globals |

`Properties` entries are separated by `;` or a new line. The value is a boolean for `true`/`false`, a number when it fully converts, and text otherwise; malformed entries are ignored. They are applied before each of that entity's hooks. Without `Isolated`, Lua state is shared per file, so per-entity values change the shared globals before each hook instead of creating private ones. Dryad state is always shared per file.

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
- [x] Doppio's script editor (hover cards, completion, Ctrl+click) reads the registry: every function of both languages, with its parameter types.
- [ ] The node editor offers one node per function of the table.
- [ ] Move the hand-written namespaces into the table: the 58 functions bound twice, the 127 that are Lua only and the 29 that are Dryad only.
- [ ] A result with named fields (a ray hit, a transform), for the functions that give a Lua table today.

### Phase S0 — Fix what already exists

- [ ] `onFixedUpdate` on every entity: consume the fixed steps once per frame, before the loop, for Lua and Dryad.
- [ ] Call `onDestroy` when the entity is destroyed (by a script, the editor or a scene change) and free the isolated copy.
- [ ] `require` that returns the module's value and caches it, as plain Lua does.
- [ ] Reload Lua scripts during Play with `ScriptWatcher`, as Dryad already does.
- [ ] `caffeine.world.hasComponent` through the reflection registry.
- [ ] Error reports: script name, line and one Console entry per failure.
- [ ] Dryad hooks that take fewer parameters than the engine passes (`onCreate(entity)`).
- [ ] A length for lists in Dryad.

### Phase S1 — Close the parity gaps

- [ ] `onCollision`, `onDestroy` and `onPostProcess` in Dryad, dispatched by the `ScriptSystem`.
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
- [ ] 3D physics: `onCollision3D` / `onTrigger3D` in scripts, `overlapSphere`.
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
