# Dryad scripts

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Guide</span>
  <span class="doc-badge">Engine</span>
  <span class="doc-badge">Doppio</span>
  <span>Verified: <time datetime="2027-01-02">2027-01-02</time></span>
  <span>Source: <a href="https://github.com/devscafecommunity/caffeine/blob/main/src/caffeine/script/DryadHost.hpp"><code>script/DryadHost.hpp</code></a></span>
</div>

<p class="doc-lede"><a href="https://www.dryadlang.org">Dryad</a> is a programming language of its own, with C-style syntax. In Caffeine, a <code>.dyd</code> file is a script just like a <code>.lua</code>: it is attached to an entity through the Script component and gets the same hooks. You can write it by hand or build it as nodes in Doppio.</p>

## A Dryad script

```dryad
let speed = 4;

function onCreate(entity) {
  caffeine_log("ready: " + caffeine_entity_name(entity));
}

function onUpdate(entity, dt) {
  let x = caffeine_input_axis("Horizontal");
  let z = caffeine_input_axis("Vertical");
  caffeine_translate(entity, x * speed * dt, 0, -z * speed * dt);
}
```

It does the same as the Lua example in [First script](first-script.md). Differences to keep in mind:

- Engine functions are **global natives** `caffeine_<area>_<verb>`, with no table: `caffeine_input_axis`, `caffeine_audio_play`, `caffeine_scene_load`.
- `let` declares variables; blocks use braces; statements end with `;`.
- A hook takes as many parameters as it declares: `onCreate(entity)`, `onUpdate(entity, dt)`. One declared past what the engine passes is `null`.
- A function that gives a list, such as `caffeine_entity_find_all`, gives a Dryad array: `list[0]` is the first item and `caffeine_list_length(list)` counts them.
- Dryad does not join a text and a number with `+`: write `"score: " + caffeine_text_of(score)`.
- Top-level globals holding a number, boolean or text (`let speed = 4;`) are exposed variables: the component's `Properties` field changes them per entity, as in Lua.

## Hooks

| Hook | Dryad |
|---|---|
| `onCreate(entity)`, `onUpdate(entity, dt)`, `onFixedUpdate(entity, dt)`, `onDestroy(entity)` | yes |
| `onCollision`, `onCollisionExit`, `onTriggerEnter`, `onTriggerExit`, each `(entity, other)` | yes |
| `onPostProcess` | not yet |

They are the hooks Lua has, called the same way: the [hooks reference](api/hooks.md) shows each with an example in both languages.

Each `.dyd` file has **one interpreter**, shared by every entity using it. For per-entity state, keep it in components (`caffeine_component_set_number`) or in the session, or turn on `Isolated` in the Script component: that entity then runs an interpreter of its own, freed when the entity goes.

## What the API covers

Dryad has 121 of the API's 248 functions. The [reference](api/index.md) shows each function's Dryad native when one exists.

| Area | Natives |
|---|---|
| Position and scale | `caffeine_set_position`, `caffeine_translate`, `caffeine_get_position_x/y/z`, `caffeine_set_scale`, `caffeine_get_scale_x/y/z` |
| World | `caffeine_world_create`, `_destroy`, `_is_alive`, `_distance` |
| Components | `caffeine_component_get_number`, `_set_number`, `_set_vec`, `_get_text`, `_set_text` and the generic ones |
| Time and input | `caffeine_time_*`, `caffeine_input_*` (keys, axes, actions, mouse) |
| Entities and hierarchy | `caffeine_entity_*`, `caffeine_hierarchy_*` |
| Math and random | `caffeine_math_*` (20 functions), `caffeine_random_*` |
| 3D physics | `caffeine_physics3d_*` (rays, forces, velocity, gravity) |
| Game | `caffeine_audio_*`, `caffeine_scene_*`, `caffeine_session_*`, `caffeine_game_state_*`, `caffeine_log` |

Left out for now: events, UI, 2D drawing, picking, animation, effects, navigation, post-process and procedural. The [roadmap](api-roadmap.md) says in which order they will come.

Natives never crash the script: with an invalid id, no world or an unknown name they return a neutral value (`0`, `false`, empty text).

## Reload while the game runs

During Play, the engine checks the file's timestamp every frame and recompiles the `.dyd` when it changes. Save and the new behaviour applies right away, without stopping the game. Lua does not do this yet.

## The node editor

Doppio's **Dryad Nodes** tab builds the same script as a graph. There are 58 nodes:

| Category | Nodes |
|---|---|
| Event | `OnUpdate` |
| Entity | `SelfEntity`, `GetPosition`, `SetPosition`, `Translate`, `GetScale`, `SetScale`, `IsAlive`, `Distance`, `DestroySelf` |
| Input | `KeyDown`, `ActionDown`, `Axis`, `MouseX`, `MouseY`, `MouseDeltaX`, `MouseDeltaY`, `MouseDown` |
| Time | `DeltaTime`, `FixedDelta`, `TotalTime`, `FrameCount` |
| Logic and values | `Constant`, `Branch`, `And`, `Or`, `Not`, `Less`, `Greater`, `Equal` |
| Math | `Add`, `Subtract`, `Multiply`, `Divide`, `Negate`, `Min`, `Max`, `Abs`, `Floor`, `Ceil`, `Round`, `Sqrt`, `Pow`, `Sin`, `Cos`, `Radians`, `Degrees`, `Sign`, `Clamp`, `Clamp01`, `Lerp`, `InverseLerp`, `Smoothstep` |
| Random | `RandomValue`, `RandomRange`, `RandomInt`, `RandomChance` |
| Debug | `Log` |

The graph lives in two files side by side:

- `player.dyd`: the Dryad code the engine runs, with `// @node` markers in comments;
- `player.node.json`: the nodes' positions on screen.

The tab's toolbar buttons:

| Button | What it does |
|---|---|
| **Save** | Generates the `.dyd` from the graph and writes both files |
| **Sync from .dyd** | Rebuilds the graph from the `.dyd`'s `// @node` markers |
| **Attach** | Attaches the open script to the selected entity |

A hand-written `.dyd` is still a valid script, but without `// @node` markers it does not go back to nodes: **Sync from .dyd** answers "Script has no // @node markers". The only event node is `OnUpdate`; for `onCreate` or `onFixedUpdate`, write the code by hand.

To create a node script: **Add Behaviour > New script…**, template **Dryad Script**. The wizard creates the `.dyd` and the `.node.json` with a starting graph.

## Related pages

- [Scripting](README.md)
- [First script](first-script.md)
- [API reference](api/index.md)
- [Parity and roadmap](api-roadmap.md)
- [Dryad node scripts plan](../plans/archive/2026-10-19-dryad-node-scripts.md)
- [The Dryad language](https://www.dryadlang.org)
