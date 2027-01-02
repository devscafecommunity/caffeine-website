# Scripting

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Stable</span>
  <span class="doc-badge">Engine</span>
  <span class="doc-badge">Doppio</span>
  <span>Verified: <time datetime="2027-01-02">2027-01-02</time></span>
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

The functions are moving into one table, where each is declared once and reaches Lua and Dryad with the same arguments: `entity`, `hierarchy`, `random`, `time`, `gameState`, `list` and `text` are there already. The [roadmap](api-roadmap.md) says what is still written once per language.

| | Lua | Dryad |
|---|---|---|
| File | `.lua` | `.dyd` (plus a `.node.json` when edited as nodes) |
| Hooks | the eight of the [hooks reference](api/hooks.md), plus `onPostProcess` | the same eight |
| API | 219 of the reference's 248 functions | 121 of them: time, input, world, components, math, 3D physics, audio, scenes, session, entities, hierarchy, random, game states, lists, text |
| Events, UI, 2D drawing, picking | yes | no |
| Reload while the game runs | no: changes apply on the next Play | yes: the file is recompiled when it changes |
| Visual editor | no | **Dryad Nodes** tab |

Rule of thumb: **Lua** for full gameplay; **Dryad** for short per-entity logic, or when you want to edit as nodes.

## How a script runs

1. The entity has a **Script** component whose `Script` field points at the file, relative to the project (`scripts/player.lua`).
2. When you press **Play**, the `ScriptSystem` loads each file once and calls each entity's hooks, in the order of the `Order` field (lowest first). Lua and Dryad scripts are in one list: the order does not depend on the language.
3. Functions receive the entity's numeric id. Everything else goes through the `caffeine` table (Lua) or the `caffeine_*` natives (Dryad).

| Hook | When |
|---|---|
| `onCreate(entity)` | Once, before the entity's first `onUpdate`; again after the script is reloaded |
| `onUpdate(entity, dt)` | Every frame; `dt` has the time scale applied |
| `onFixedUpdate(entity, dt)` | Once per fixed step (1/60 s), after `onUpdate`; every entity gets the same number of steps |
| `onDestroy(entity)` | Once when the script ends: the entity is destroyed, its script is removed, disabled or replaced, the scene changes or the game stops. The entity can still be read |
| `onCollision(entity, other)` | The entity's body touches another: once in 3D, every frame of overlap in 2D |
| `onCollisionExit(entity, other)` | Two 3D bodies stop touching |
| `onTriggerEnter(entity, other)`, `onTriggerExit(entity, other)` | A body enters or leaves a trigger volume, in 2D and in 3D; both entities get it |
| `onPostProcess(entity, dt, api)` | Lua only. On entities with a `PostProcessComponent`; if the script does not define it, the engine calls `onUpdate` |

Apart from `onPostProcess`, the hooks are the same in Lua and in Dryad. They are declared once, in [`hooks.json`](https://github.com/devscafecommunity/caffeine/blob/main/src/caffeine/script/hooks.json): the engine calls them from it, and the script editor's help and the [hooks reference](api/hooks.md) are built from it. A script declares the hooks it needs, with as many of the parameters as it uses.

A hook missing from the file is skipped. An error inside a hook goes to Doppio's Console once, with the script's file (and the line, in Lua), however many frames it repeats, and the game keeps running. What a script writes with `print`, `caffeine.debug.log` or `caffeine_log` goes to the Console too.

### Saving while the game runs

Save a `.lua` or `.dyd` while the game plays and it is loaded again within half a second. Every entity that runs it gets `onDestroy` from the old code and `onCreate` from the new one, and the script's globals start over. A file that no longer loads leaves the old code running, and the mistake shows in the Console. Saving a module that Lua scripts `require` loads those scripts again.

### Shared state

A script file has **one state per path**, in Lua and in Dryad: every entity using `scripts/enemy.lua` shares the same globals. To keep per-entity state, use a table keyed by the id (Lua), a component or the session, or turn on `Isolated` in the component: that entity then runs its own copy of the script, which is freed when the entity goes.

### Exposed variables

Globals holding a number, boolean or text (`speed = 4`) are the script's exposed variables. The component's `Properties` field changes them per entity, for example `speed=6; god=true`, before each hook. It works in Lua and Dryad.

## What a script can and cannot do

Game scripts run in a restricted environment. They have `math`, `string`, `table`, `pcall`/`xpcall`, the `caffeine` table and their own `require`. They do not have `io`, `package`, `debug`, `load`, `loadfile` or `dofile`; `os` only has `os.clock`. Project files are read with `caffeine.assets.loadText`.

`require("ai.patrol")` runs `scripts/ai/patrol.lua` once, in its own environment, and gives what the file returned, as plain Lua does (`true` when it returns nothing). Asking again gives the same value without running the file; a module that requires itself is an error.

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
