# Receitas

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Guide</span>
  <span>Verificado em: <time datetime="2027-01-02">2027-01-02</time></span>
</div>

<p class="doc-lede">Soluções curtas para o que quase todos os jogos precisam. Cada receita usa só funções que existem hoje na <a href="api/index.md">API</a>; quando há versão Dryad, aparece a seguir à de Lua.</p>

## Seguir outra entidade

Uma câmara (ou um companheiro) que persegue o jogador com algum atraso.

```lua
smoothing = 5   -- maior = segue mais depressa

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

Dê a este script um `Order` maior do que o do jogador, para ler a posição já atualizada nesse frame. `target` é partilhado por todas as entidades com este ficheiro; se houver várias câmaras, use uma tabela por entidade.

## Fazer algo a cada N segundos

Ainda não há temporizadores na API ([roadmap](api-roadmap.md)); somar `dt` resolve:

```lua
interval = 2

local timers = {}

function onUpdate(entity, dt)
    timers[entity] = (timers[entity] or 0) + dt
    if timers[entity] >= interval then
        timers[entity] = timers[entity] - interval
        caffeine.debug.log("tick de " .. caffeine.entity.name(entity))
    end
end
```

Subtrair `interval` em vez de pôr a zero mantém o ritmo certo quando um frame demora mais. Com o jogo em pausa, `dt` é 0 e o temporizador para também.

## Falar entre scripts

Um script emite um evento com nome e quem estiver subscrito recebe os argumentos.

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
    -- destruir fora do callback de colisão deixa a outra entidade receber o seu onCollision
    if collected[entity] then caffeine.world.destroy(entity) end
end
```

```lua
-- scripts/hud.lua
local coins = 0

function onCreate(entity)
    caffeine.events.on("coin", function(amount)
        coins = coins + amount
        caffeine.debug.log("moedas: " .. coins)
    end)
end
```

`on` devolve um handle para `caffeine.events.off(handle)`. Os eventos só existem em Lua, por agora.

## Contar pontos e mudar de cena

Uma mudança de cena apaga todas as entidades; o que tem de sobreviver vai para a sessão.

```lua
local label = 0

function onCreate(entity)
    if not caffeine.session.has("coins") then caffeine.session.set("coins", 0) end
    local canvas = caffeine.ui.createCanvas()
    label = caffeine.ui.createLabel(canvas, "", { x = 24, y = 24 })
end

function onUpdate(entity, dt)
    local coins = caffeine.session.get("coins")
    caffeine.ui.setLabel(label, "Moedas: " .. coins)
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

O pedido de mudança é diferido: a cena troca depois de todos os scripts do frame correrem. A sessão guarda números, booleanos e texto enquanto o jogo corre; não grava em disco.

## Reagir a colisões

`onCollision` é chamado nas duas entidades, cada uma a receber a outra como segundo argumento. Precisa de corpos e colisores nas duas, 2D ou 3D. Em 3D corre uma vez, quando as duas começam a tocar-se, e o `onCollisionExit` corre quando deixam de o fazer; em 2D corre em cada frame em que se sobrepõem.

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

Um colisor marcado como trigger não trava nada e chama antes `onTriggerEnter` e `onTriggerExit`, nas duas entidades.

## Ver o que está à frente (física 3D)

`caffeine.physics3d.raycast` devolve o primeiro corpo sólido atingido, com o ponto e a normal.

```lua
function onUpdate(entity, dt)
    local p = caffeine.world.getTransform(entity)
    -- começa um pouco fora do próprio corpo, para não se atingir a si mesmo
    local hit = caffeine.physics3d.raycast(p.x, p.y, p.z - 0.6, 0, 0, -1, 20)
    if hit then
        caffeine.debug.log(caffeine.entity.name(hit.entity) .. " a " .. hit.distance .. " m")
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

Sem física 3D no host, `raycast` devolve `nil` e as forças devolvem `false`; nada rebenta. As forças só mexem corpos dinâmicos.

## Ler e escrever um componente

Qualquer componente que aparece no Inspector lê-se e escreve-se pelo nome, sem bindings próprios.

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

Os nomes são os do Inspector ("Rigid Body 3D", "Mass"). `caffeine.component.names()` lista todos os componentes conhecidos e a página de [acesso genérico a componentes](../api/scripting-components.md) explica os tipos de campo.

## Páginas relacionadas

- [Primeiro script](first-script.md)
- [Scripts Dryad](dryad-scripts.md)
- [Referência da API](api/index.md)
- [Paridade e roadmap](api-roadmap.md)
