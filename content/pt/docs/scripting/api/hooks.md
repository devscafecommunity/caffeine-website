# Hooks

<div class="doc-meta">
  <span class="doc-badge doc-badge--reference">Reference</span>
  <span>Última atualização: <time datetime="2027-01-02">2027-01-02</time></span>
  <span>Lua e Dryad</span>
</div>

<p class="doc-lede">As funções que o motor chama num script. Um script declara as que precisa, com os parâmetros que usar; o Lua e o Dryad recebem os mesmos hooks com os mesmos argumentos.</p>

[Todos os namespaces](index.md)

Um script pode declarar menos parâmetros do que o hook tem, ou mais: recebe tantos quantos declarar, e um parâmetro depois do último é nil.

## onCreate

```
onCreate(entity)
```

Corre uma vez, antes do primeiro onUpdate da entidade, e outra vez depois de o script ser recarregado.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>A entidade que corre o script.</td></tr>
</tbody>
</table>

**Exemplo**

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

Corre em todos os frames.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>A entidade que corre o script.</td></tr>
<tr><td><code>dt</code></td><td>number</td><td>Segundos desde o último frame, já com a escala de tempo; 0 em pausa.</td></tr>
</tbody>
</table>

**Exemplo**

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

Corre uma vez por passo fixo, depois do onUpdate: nenhuma, uma ou várias vezes num frame, e o mesmo número de vezes para todas as entidades.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>A entidade que corre o script.</td></tr>
<tr><td><code>dt</code></td><td>number</td><td>O passo fixo em segundos (1/60, salvo alteração).</td></tr>
</tbody>
</table>

**Exemplo**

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

Corre uma vez quando o script acaba: a entidade é destruída, o script é removido, desligado ou trocado, a cena muda ou o jogo para. Corre também antes de recarregar.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>A entidade que corre o script, ainda viva: os componentes podem ser lidos.</td></tr>
</tbody>
</table>

**Exemplo**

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

Corre quando o corpo da entidade toca noutro. Em 3D corre uma vez, quando os dois começam a tocar-se; em 2D corre em todos os frames em que se sobrepõem.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>A entidade que corre o script.</td></tr>
<tr><td><code>other</code></td><td>entity</td><td>A entidade em que tocou.</td></tr>
</tbody>
</table>

**Exemplo**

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

Corre uma vez quando dois corpos 3D deixam de se tocar.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>A entidade que corre o script.</td></tr>
<tr><td><code>other</code></td><td>entity</td><td>A entidade em que deixou de tocar.</td></tr>
</tbody>
</table>

**Exemplo**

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

Corre uma vez quando um corpo entra num volume de trigger (um collider marcado como trigger), em 2D e em 3D. As duas entidades recebem-no.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>A entidade que corre o script: o trigger, ou o corpo que entrou nele.</td></tr>
<tr><td><code>other</code></td><td>entity</td><td>O outro dos dois.</td></tr>
</tbody>
</table>

**Exemplo**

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

Corre uma vez quando um corpo sai de um volume de trigger, em 2D e em 3D. As duas entidades recebem-no.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>entity</code></td><td>entity</td><td>A entidade que corre o script: o trigger, ou o corpo que saiu dele.</td></tr>
<tr><td><code>other</code></td><td>entity</td><td>O outro dos dois.</td></tr>
</tbody>
</table>

**Exemplo**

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

## Como esta página é construída

Gerada a partir do registo de hooks no repositório do engine, que é também o que o engine chama. Não editar à mão.
