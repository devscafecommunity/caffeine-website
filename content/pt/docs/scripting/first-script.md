# Primeiro script

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Guide</span>
  <span class="doc-badge">Doppio</span>
  <span>Verificado em: <time datetime="2026-12-29">2026-12-29</time></span>
</div>

<p class="doc-lede">Do zero até um cubo que anda com as teclas, em Lua, dentro do Doppio. São dez minutos e no fim fica a conhecer os hooks, a API <code>caffeine</code> e as variáveis por entidade.</p>

## Antes de começar

- Um projeto aberto no Doppio com uma entidade na cena (um cubo serve: **Create Entity > Cube**).
- Os scripts ficam em `scripts/` dentro do projeto. Não é obrigatório, mas é aí que o motor procura primeiro e é o que o `require` usa.

## 1. Criar o ficheiro

1. Selecione a entidade.
2. Abra **Add Behaviour** e escolha **New script…**. Abre o assistente de assets com o modelo **Lua Script** já escolhido.
3. Dê-lhe o nome `player` e crie-o na pasta `scripts`.

O ficheiro novo já traz os dois hooks principais:

```lua
-- player
-- Attach this script to an entity; the engine calls these hooks in play mode.

function onCreate(entityId)
end

function onUpdate(entityId, dt)
end
```

## 2. Ligar o script à entidade

Abra `scripts/player.lua` no editor de scripts, com a entidade selecionada, e carregue em **Attach Selected**. Também pode abrir **Add Behaviour** e escolher o script na lista.

A entidade ganha um componente **Script** com o campo `Script = scripts/player.lua`. Os outros campos do componente (`Enabled`, `Order`, `Properties`, `Isolated`) ficam para o passo 5.

## 3. Mexer a entidade

Substitua o conteúdo por:

```lua
speed = 4

function onCreate(entity)
    caffeine.debug.log("player pronto: " .. caffeine.entity.name(entity))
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

Guarde e carregue em **Play**. A Consola mostra `player pronto: Cube` e o cubo anda com A, D, W e S.

- **`dt`** são os segundos desde o frame anterior, já com a escala de tempo. Multiplicar por `dt` faz a velocidade ser a mesma a 30 ou a 144 fps.
- **`getTransform`** devolve `{x, y, z, rotation, scaleX, scaleY}`. Funciona com entidades 2D e 3D.
- Uma função com um nome errado não rebenta o jogo: o erro aparece na Consola com o nome do ficheiro.

As alterações a um script Lua entram no **próximo Play**: pare e volte a carregar em Play depois de guardar.

## 4. Reagir a uma tecla uma vez

`getAxis` dá um valor contínuo. Para algo que acontece uma vez por toque, use uma ação:

```lua
function onUpdate(entity, dt)
    if caffeine.input.isActionPressed("Jump") then   -- Espaço
        caffeine.audio.play("audio/jump.wav", 0.8)
    end
end
```

`isActionPressed` só é verdadeiro no frame em que a tecla desce; `isActionDown` é verdadeiro enquanto está premida. As ações e os eixos por omissão estão na referência de [Entrada](api/input.md).

## 5. Uma velocidade diferente por entidade

`speed = 4` é uma **variável exposta**: qualquer global com número, booleano ou texto. Para dar outro valor a uma entidade sem copiar o ficheiro, escreva no campo `Properties` do componente Script:

```text
speed=8
```

Várias entradas separam-se com `;` ou mudança de linha: `speed=8; god=true; label=boss`. O valor é aplicado antes de cada hook dessa entidade.

Atenção ao estado partilhado: todas as entidades com o mesmo ficheiro partilham as globais. Se o script guardar estado próprio (um contador, um alvo), guarde-o numa tabela por entidade:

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

Ou ligue `Isolated` no componente para essa entidade correr a sua própria cópia do script.

## 6. Ordem dos scripts

Com vários scripts, o campo `Order` decide quem corre primeiro em cada frame: o menor primeiro e, em caso de empate, pela ordem das entidades. Um script de câmara que segue o jogador deve ter um `Order` maior do que o do jogador, para ler a posição já atualizada.

## Para onde ir a seguir

- [Receitas](recipes.md): seguir um alvo, temporizadores, eventos, mudar de cena.
- [Referência da API](api/index.md): todas as funções, com exemplos.
- [Scripts Dryad](dryad-scripts.md): o mesmo, em Dryad ou em nós.
- [Scripting](README.md): hooks, ambiente e limites.
