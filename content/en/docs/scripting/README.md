# Scripting

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Stable</span>
  <span class="doc-badge">Engine</span>
  <span class="doc-badge">Doppio</span>
  <span>Verified: <time datetime="2027-01-01">2027-01-01</time></span>
  <span>Source: <a href="https://github.com/devscafecommunity/caffeine/tree/main/src/caffeine/script"><code>src/caffeine/script</code></a></span>
</div>

<p class="doc-lede">Scripts give entities behaviour: moving the player, reacting to collisions, switching scenes, playing sounds. Caffeine takes two languages, Lua 5.4 and Dryad, which share the same API and the same hooks. This page tells you where to start and what the engine does today, without promises.</p>

## Where to start

| I want to… | Page |
|---|---|
| Write my first script and see it run in Doppio | [First script](first-script.md) |
| Use Dryad, by hand or in the node editor | [Dryad scripts](dryad-scripts.md) |
| Solve a common problem (follow a target, count points, change scene) | [Recipes](recipes.md) |
| See every function, with signatures and examples | [API reference](api/index.md) |
| Know what is missing and what comes next | [Parity and roadmap](api-roadmap.md) |

## Lua or Dryad

Both languages call the same C++ implementation, so a function does the same thing in both. Names are parallel: `caffeine.input.isKeyDown` in Lua is `caffeine_input_key_down` in Dryad.

The functions are moving into one table, where each is declared once and reaches Lua and Dryad with the same arguments: `entity`, `hierarchy`, `random`, `time` and `gameState` are there already. The [roadmap](api-roadmap.md) says what is still written once per language.

| | Lua | Dryad |
|---|---|---|
| File | `.lua` | `.dyd` (plus a `.node.json` when edited as nodes) |
| Hooks | `onCreate`, `onUpdate`, `onFixedUpdate`, `onCollision`, `onPostProcess` | `onCreate`, `onUpdate`, `onFixedUpdate` |
| API | 217 of the reference's 246 functions | 119 of them: time, input, world, components, math, 3D physics, audio, scenes, session, entities, hierarchy, random, game states |
| Events, UI, 2D drawing, picking | yes | no |
| Reload while the game runs | no: changes apply on the next Play | yes: the file is recompiled when it changes |
| Visual editor | no | **Dryad Nodes** tab |

Rule of thumb: **Lua** for full gameplay; **Dryad** for short per-entity logic, or when you want to edit as nodes.

## How a script runs

1. The entity has a **Script** component whose `Script` field points at the file, relative to the project (`scripts/player.lua`).
2. When you press **Play**, the `ScriptSystem` loads each file once and calls each entity's hooks, in the order of the `Order` field (lowest first).
3. Functions receive the entity's numeric id. Everything else goes through the `caffeine` table (Lua) or the `caffeine_*` natives (Dryad).

| Hook | When | Lua | Dryad |
|---|---|---|---|
| `onCreate(entity)` | On the entity's first Play frame | yes | yes |
| `onUpdate(entity, dt)` | Every frame; `dt` has the time scale applied | yes | yes |
| `onFixedUpdate(entity, dt)` | Every fixed step (1/60 s). Known issue: today only the first scripted entity gets each frame's steps ([roadmap](api-roadmap.md)) | yes | yes |
| `onCollision(entity, other)` | When two 2D bodies collide, in Play and in the runtime | yes | no |
| `onPostProcess(entity, dt, api)` | On entities with a `PostProcessComponent`; if the script does not define it, the engine calls `onUpdate` | yes | no |
| `onDestroy(entity)` | Not called yet: see the [roadmap](api-roadmap.md) | — | — |

A hook missing from the file is skipped. An error inside a hook goes to the Console and the game keeps running.

### Shared state

A Lua file has **one environment per path**: every entity using `scripts/enemy.lua` shares the same globals. To keep per-entity state, use a table keyed by the id, or turn on `Isolated` in the component so that entity gets its own copy. In Dryad, state is always shared per file.

### Exposed variables

Globals holding a number, boolean or text (`speed = 4`) are the script's exposed variables. The component's `Properties` field changes them per entity, for example `speed=6; god=true`, before each hook. It works in Lua and Dryad.

## What a script can and cannot do

Game scripts run in a restricted environment. They have `math`, `string`, `table`, `pcall`/`xpcall`, the `caffeine` table and their own `require`. They do not have `io`, `package`, `debug`, `load`, `loadfile` or `dofile`; `os` only has `os.clock`. Project files are read with `caffeine.assets.loadText`.

`require("ai.patrol")` runs `scripts/ai/patrol.lua` in its own environment and returns `nil`. To share functions between files, the module has to put them in a shared table such as `caffeine`. Returning the module, as plain Lua does, is on the roadmap.

## File map

| File | Role |
|---|---|
| `ScriptEngine.hpp` / `.cpp` | Lua VM (sol2), environments, sandbox, loading and hook calls |
| `ScriptSystem.hpp` / `.cpp` | Runs Lua, Dryad, native, C++ and post-process scripts every frame |
| `DryadHost.hpp` / `.cpp` | One Dryad interpreter per `.dyd` file, with the `caffeine_*` natives |
| `api/*.json` | API registry: each function is declared here once. It generates the reference, the table below and the help of Doppio's script editor; a test fails when a binding is missing |
| `ScriptApi.hpp`, `ScriptApi*.cpp` | The table of scripted functions: one implementation per function, bound to Lua and to Dryad by one adapter each (`scripts/gen-script-api.py` writes it from the registry) |
| `*Bindings.cpp` | Hand-written bindings of the namespaces that are not in the table yet, one family of functions per file (world, audio, 3D physics, animation…) |
| `ScriptTypes.hpp` | `ScriptComponent`, `NativeScriptComponent`, `CppScriptComponent` |
| `ScriptProperties.hpp` | Parsing of the `Properties` field |
| `ScriptCatalog.hpp` | Script groups and tags (`@group`, `@tags`) |
| `nodes/` | Catalogue, graph and emitter of the Dryad node editor |

There are also native C++ scripts (`NativeScriptComponent`, `CppScriptComponent`) and [native modules](native-modules.md) loaded through the C ABI.

## Related pages

- [First script](first-script.md)
- [Dryad scripts](dryad-scripts.md)
- [Recipes](recipes.md)
- [API reference](api/index.md)
- [Parity and roadmap](api-roadmap.md)
- [Lua runtime APIs](runtime-apis.md)
- [Generic component access](../api/scripting-components.md)
- [Native modules](native-modules.md)
