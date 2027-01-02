# Recipes

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Guide</span>
  <span>Verified: <time datetime="2027-01-02">2027-01-02</time></span>
</div>

<p class="doc-lede">Short solutions for what almost every game needs. Each recipe only uses functions that exist today in the <a href="api/index.md">API</a>; when there is a Dryad version, it follows the Lua one.</p>

## Follow another entity

A camera (or a companion) that chases the player with some lag.

```lua
smoothing = 5   -- higher = follows faster

local target = 0

function onCreate(entity)
    target = caffeine.entity.find("Player")
end

function onUpdate(entity, dt)
    if target == 0 or not caffeine.entity.isAlive(target) then return end
    local me = caffeine.world.getTransform(entity)
    local goal = caffeine.world.getTransform(target)
    local t = caffeine.math.clamp01(smoothing * dt)
    caffeine.world.setTransform(entity, {
        x = caffeine.math.lerp(me.x, goal.x, t),
        y = caffeine.math.lerp(me.y, goal.y + 3, t),
        z = caffeine.math.lerp(me.z, goal.z + 6, t),
    })
end
```

Give this script a higher `Order` than the player's, so it reads the position already updated that frame. `target` is shared by every entity using this file; with several cameras, use a per-entity table.

## Do something every N seconds

There are no timers in the API yet ([roadmap](api-roadmap.md)); adding up `dt` does it:

```lua
interval = 2

local timers = {}

function onUpdate(entity, dt)
    timers[entity] = (timers[entity] or 0) + dt
    if timers[entity] >= interval then
        timers[entity] = timers[entity] - interval
        caffeine.debug.log("tick from " .. caffeine.entity.name(entity))
    end
end
```

Subtracting `interval` instead of resetting to zero keeps the right rhythm when a frame takes longer. With the game paused, `dt` is 0 and the timer stops too.

## Talk between scripts

One script emits a named event and whoever subscribed receives the arguments.

```lua
-- scripts/coin.lua
local collected = {}

function onCollision(entity, other)
    if caffeine.entity.name(other) == "Player" and not collected[entity] then
        collected[entity] = true
        caffeine.events.emit("coin", 1)
    end
end

function onUpdate(entity, dt)
    -- destroying outside the collision callback lets the other entity get its own onCollision
    if collected[entity] then caffeine.world.destroy(entity) end
end
```

```lua
-- scripts/hud.lua
local coins = 0

function onCreate(entity)
    caffeine.events.on("coin", function(amount)
        coins = coins + amount
        caffeine.debug.log("coins: " .. coins)
    end)
end
```

`on` returns a handle for `caffeine.events.off(handle)`. Events only exist in Lua, for now.

## Count points and change scene

A scene change removes every entity; whatever has to survive goes into the session.

```lua
local label = 0

function onCreate(entity)
    if not caffeine.session.has("coins") then caffeine.session.set("coins", 0) end
    local canvas = caffeine.ui.createCanvas()
    label = caffeine.ui.createLabel(canvas, "", { x = 24, y = 24 })
end

function onUpdate(entity, dt)
    local coins = caffeine.session.get("coins")
    caffeine.ui.setLabel(label, "Coins: " .. coins)
    if coins >= 10 then
        caffeine.scene.load("scenes/level2.scene")
    end
end
```

```dryad
function onUpdate(entity, dt) {
  if (caffeine_session_get("coins") >= 10) {
    caffeine_scene_load("scenes/level2.scene");
  }
}
```

The change request is deferred: the scene switches after every script of the frame has run. The session keeps numbers, booleans and text while the game runs; it does not write to disk.

## React to collisions

`onCollision` is called on both entities, each receiving the other as the second argument. Both need bodies and colliders, 2D or 3D. In 3D it runs once, when the two start touching, and `onCollisionExit` runs when they stop; in 2D it runs every frame they overlap.

```lua
function onCollision(entity, other)
    if caffeine.entity.name(other) == "Spikes" then
        caffeine.scene.reload()
    end
end
```

```dryad
function onCollision(entity, other) {
    if (caffeine_entity_name(other) == "Spikes") {
        caffeine_scene_reload();
    }
}
```

A collider marked as trigger stops nothing and calls `onTriggerEnter` and `onTriggerExit` instead, on both entities.

## See what is ahead (3D physics)

`caffeine.physics3d.raycast` returns the first solid body hit, with the point and the normal.

```lua
function onUpdate(entity, dt)
    local p = caffeine.world.getTransform(entity)
    -- start slightly outside the entity's own body, so it does not hit itself
    local hit = caffeine.physics3d.raycast(p.x, p.y, p.z - 0.6, 0, 0, -1, 20)
    if hit then
        caffeine.debug.log(caffeine.entity.name(hit.entity) .. " at " .. hit.distance .. " m")
    end
end
```

```dryad
function onUpdate(entity, dt) {
  if (caffeine_input_action_pressed("Jump")) {
    caffeine_physics3d_add_impulse(entity, 0, 5, 0);
  }
}
```

Without 3D physics in the host, `raycast` returns `nil` and forces return `false`; nothing crashes. Forces only move dynamic bodies.

## Read and write a component

Any component shown in the Inspector can be read and written by name, with no bindings of its own.

```lua
function onCreate(entity)
    local light = caffeine.component.get(entity, "Light")
    if light then
        caffeine.component.setField(entity, "Light", "Intensity", light["Intensity"] * 2)
    end
end
```

```dryad
function onCreate(entity) {
  let mass = caffeine_component_get_number(entity, "Rigid Body 3D", "Mass");
  caffeine_component_set_number(entity, "Rigid Body 3D", "Mass", mass * 2);
}
```

Names are the Inspector's ("Rigid Body 3D", "Mass"). `caffeine.component.names()` lists every known component, and the [generic component access](../api/scripting-components.md) page explains the field types.

## Related pages

- [First script](first-script.md)
- [Dryad scripts](dryad-scripts.md)
- [API reference](api/index.md)
- [Parity and roadmap](api-roadmap.md)
