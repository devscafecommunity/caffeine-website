# Hooks

<div class="doc-meta">
  <span class="doc-badge doc-badge--reference">Reference</span>
  <span>Last updated: <time datetime="2027-01-02">2027-01-02</time></span>
  <span>Lua and Dryad</span>
</div>

<p class="doc-lede">The functions the engine calls in a script. A script declares the ones it needs, with as many of the parameters as it uses; Lua and Dryad get the same hooks with the same arguments.</p>

[All namespaces](index.md)

A script may declare fewer parameters than the hook has, or more: it gets as many as it declares, and a parameter past the last one is nil.

## onCreate

```
onCreate(entity)
```

Runs once, before the first onUpdate of the entity, and again after the script is reloaded.

<table>
<thead><tr><th>Parameters</th><th>Type</th><th>Description</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>The entity that runs the script.</td></tr>
</tbody>
</table>

**Example**

```lua
function onCreate(entity)
  caffeine.entity.setName(entity, 'Player')
end
```

```dryad
function onCreate(entity) {
    caffeine_entity_set_name(entity, "Player");
}
```

## onUpdate

```
onUpdate(entity, dt)
```

Runs every frame.

<table>
<thead><tr><th>Parameters</th><th>Type</th><th>Description</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>The entity that runs the script.</td></tr>
<tr><td><code>dt</code></td><td>number</td><td>Seconds since the last frame, after the time scale; 0 while paused.</td></tr>
</tbody>
</table>

**Example**

```lua
local elapsed = 0
function onUpdate(entity, dt)
  elapsed = elapsed + dt
end
```

```dryad
let elapsed = 0.0;
function onUpdate(entity, dt) {
    elapsed = elapsed + dt;
}
```

## onFixedUpdate

```
onFixedUpdate(entity, dt)
```

Runs once per fixed step, after onUpdate: none, one or several times in a frame, and the same number of times for every entity.

<table>
<thead><tr><th>Parameters</th><th>Type</th><th>Description</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>The entity that runs the script.</td></tr>
<tr><td><code>dt</code></td><td>number</td><td>The fixed step in seconds (1/60 unless changed).</td></tr>
</tbody>
</table>

**Example**

```lua
function onFixedUpdate(entity, dt)
  caffeine.physics3d.addForce(entity, 0, 10, 0)
end
```

```dryad
function onFixedUpdate(entity, dt) {
    caffeine_physics3d_add_force(entity, 0.0, 10.0, 0.0);
}
```

## onDestroy

```
onDestroy(entity)
```

Runs once when the script ends: the entity is destroyed, its script is removed, disabled or replaced, the scene changes or the game stops. Also runs before a reload.

<table>
<thead><tr><th>Parameters</th><th>Type</th><th>Description</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>The entity that runs the script, still alive: its components can be read.</td></tr>
</tbody>
</table>

**Example**

```lua
function onDestroy(entity)
  print('gone: ' .. caffeine.entity.name(entity))
end
```

```dryad
function onDestroy(entity) {
    caffeine_log(caffeine_entity_name(entity));
}
```

## onCollision

```
onCollision(entity, other)
```

Runs when the entity's body touches another one. In 3D it runs once, when the two start touching; in 2D it runs every frame the two overlap.

<table>
<thead><tr><th>Parameters</th><th>Type</th><th>Description</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>The entity that runs the script.</td></tr>
<tr><td><code>other</code></td><td>entity</td><td>The entity it touched.</td></tr>
</tbody>
</table>

**Example**

```lua
function onCollision(entity, other)
  print('hit ' .. caffeine.entity.name(other))
end
```

```dryad
function onCollision(entity, other) {
    caffeine_log(caffeine_entity_name(other));
}
```

## onCollisionExit

```
onCollisionExit(entity, other)
```

Runs once when two 3D bodies stop touching.

<table>
<thead><tr><th>Parameters</th><th>Type</th><th>Description</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>The entity that runs the script.</td></tr>
<tr><td><code>other</code></td><td>entity</td><td>The entity it no longer touches.</td></tr>
</tbody>
</table>

**Example**

```lua
function onCollisionExit(entity, other)
  grounded = false
end
```

```dryad
function onCollisionExit(entity, other) {
    grounded = false;
}
```

## onTriggerEnter

```
onTriggerEnter(entity, other)
```

Runs once when a body enters a trigger volume (a collider marked as trigger), in 2D and in 3D. Both entities get it.

<table>
<thead><tr><th>Parameters</th><th>Type</th><th>Description</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>The entity that runs the script: the trigger, or the body that went into it.</td></tr>
<tr><td><code>other</code></td><td>entity</td><td>The other of the two.</td></tr>
</tbody>
</table>

**Example**

```lua
function onTriggerEnter(entity, other)
  caffeine.scene.load('scenes/level2.caf')
end
```

```dryad
function onTriggerEnter(entity, other) {
    caffeine_scene_load("scenes/level2.caf");
}
```

## onTriggerExit

```
onTriggerExit(entity, other)
```

Runs once when a body leaves a trigger volume, in 2D and in 3D. Both entities get it.

<table>
<thead><tr><th>Parameters</th><th>Type</th><th>Description</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>The entity that runs the script: the trigger, or the body that left it.</td></tr>
<tr><td><code>other</code></td><td>entity</td><td>The other of the two.</td></tr>
</tbody>
</table>

**Example**

```lua
function onTriggerExit(entity, other)
  print('left')
end
```

```dryad
function onTriggerExit(entity, other) {
    caffeine_log("left");
}
```

## How this page is built

Generated from the hooks registry in the engine repository, which is also what the engine calls. Do not edit by hand.
