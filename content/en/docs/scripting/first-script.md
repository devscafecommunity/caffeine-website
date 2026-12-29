# First script

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Guide</span>
  <span class="doc-badge">Doppio</span>
  <span>Verified: <time datetime="2026-12-29">2026-12-29</time></span>
</div>

<p class="doc-lede">From nothing to a cube that moves with the keys, in Lua, inside Doppio. It takes ten minutes, and at the end you know the hooks, the <code>caffeine</code> API and per-entity variables.</p>

## Before you start

- A project open in Doppio with an entity in the scene (a cube will do: **Create Entity > Cube**).
- Scripts live in `scripts/` inside the project. It is not mandatory, but it is where the engine looks first and what `require` uses.

## 1. Create the file

1. Select the entity.
2. Open **Add Behaviour** and choose **New script…**. The asset wizard opens with the **Lua Script** template already chosen.
3. Name it `player` and create it in the `scripts` folder.

The new file already has the two main hooks:

```lua
-- player
-- Attach this script to an entity; the engine calls these hooks in play mode.

function onCreate(entityId)
end

function onUpdate(entityId, dt)
end
```

## 2. Attach the script to the entity

Open `scripts/player.lua` in the script editor, with the entity selected, and press **Attach Selected**. You can also open **Add Behaviour** and pick the script from the list.

The entity gets a **Script** component with `Script = scripts/player.lua`. The component's other fields (`Enabled`, `Order`, `Properties`, `Isolated`) come in step 5.

## 3. Move the entity

Replace the contents with:

```lua
speed = 4

function onCreate(entity)
    caffeine.debug.log("player ready: " .. caffeine.entity.name(entity))
end

function onUpdate(entity, dt)
    local x = caffeine.input.getAxis("Horizontal")   -- A / D
    local z = caffeine.input.getAxis("Vertical")     -- S / W

    local t = caffeine.world.getTransform(entity)
    caffeine.world.setTransform(entity, {
        x = t.x + x * speed * dt,
        y = t.y,
        z = t.z - z * speed * dt,
    })
end
```

Save and press **Play**. The Console shows `player ready: Cube` and the cube moves with A, D, W and S.

- **`dt`** is the seconds since the previous frame, with the time scale already applied. Multiplying by `dt` makes the speed the same at 30 or 144 fps.
- **`getTransform`** returns `{x, y, z, rotation, scaleX, scaleY}`. It works with 2D and 3D entities.
- A misspelled function does not crash the game: the error shows up in the Console with the file name.

Changes to a Lua script apply on the **next Play**: stop and press Play again after saving.

## 4. React to a key once

`getAxis` gives a continuous value. For something that happens once per press, use an action:

```lua
function onUpdate(entity, dt)
    if caffeine.input.isActionPressed("Jump") then   -- Space
        caffeine.audio.play("audio/jump.wav", 0.8)
    end
end
```

`isActionPressed` is only true on the frame the key goes down; `isActionDown` is true while it is held. The default actions and axes are in the [Input](api/input.md) reference.

## 5. A different speed per entity

`speed = 4` is an **exposed variable**: any global holding a number, boolean or text. To give one entity another value without copying the file, write in the Script component's `Properties` field:

```text
speed=8
```

Several entries are separated by `;` or a new line: `speed=8; god=true; label=boss`. The value is applied before each of that entity's hooks.

Watch out for shared state: every entity using the same file shares its globals. If the script keeps its own state (a counter, a target), store it in a per-entity table:

```lua
local state = {}

function onCreate(entity)
    state[entity] = { jumps = 0 }
end

function onUpdate(entity, dt)
    if caffeine.input.isActionPressed("Jump") then
        state[entity].jumps = state[entity].jumps + 1
    end
end
```

Or turn on `Isolated` in the component so that entity runs its own copy of the script.

## 6. Script order

With several scripts, the `Order` field decides who runs first each frame: lowest first and, on a tie, in entity order. A camera script that follows the player should have a higher `Order` than the player's, so it reads the already updated position.

## Where to go next

- [Recipes](recipes.md): follow a target, timers, events, change scene.
- [API reference](api/index.md): every function, with examples.
- [Dryad scripts](dryad-scripts.md): the same, in Dryad or as nodes.
- [Scripting](README.md): hooks, environment and limits.
