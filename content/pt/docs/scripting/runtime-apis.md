# APIs de runtime Lua (núcleo)

<div class="doc-meta">
  <span class="doc-badge doc-badge--reference">Reference</span>
  <span>Última atualização: <time datetime="2027-01-02">2027-01-02</time></span>
</div>

<p class="doc-lede">A tabela Lua caffeine: ciclo de vida, tempo, picking, desenho 2D, UI, assets, eventos, map, native, post-process e materiais.</p>

> **VM:** `Script::ScriptEngine` (sol2)  
> **Sistemas:** `ScriptSystem` (play mode)

Os bindings são registados em `ScriptEngine::init()`. O Doppio não duplica estas APIs: os plugins do editor e os scripts de jogo partilham a mesma tabela global `caffeine`. Para a lista completa, com assinaturas e exemplos, veja a [Referência da API](api/index.md).

---

## Ciclo de vida (`ScriptComponent`)

| Função | Quando |
|----------|------|
| `onCreate(entityId)` | Primeiro frame depois de carregar |
| `onUpdate(entityId, dt)` | Cada frame de play mode (com escala; ver `caffeine.time`) |
| `onFixedUpdate(entityId, dt)` | Passo fixo de simulação (60 Hz por omissão) |
| `onDestroy(entityId)` | O script acaba: a entidade é destruída, o script é removido ou desligado, a cena muda ou o jogo para |
| `onCollision(entityId, otherId)` | O corpo da entidade toca noutro: em cada frame de sobreposição em 2D, uma vez em 3D |
| `onCollisionExit(entityId, otherId)` | Dois corpos 3D deixam de se tocar |
| `onTriggerEnter(entityId, otherId)`, `onTriggerExit(entityId, otherId)` | Um corpo entra ou sai de um volume de trigger |

A [referência de hooks](api/hooks.md) tem cada hook com um exemplo em Lua e em Dryad.

`loadScript(path)` resolve caminhos a partir da raiz de pesquisa do projeto (`setSearchRoot`).  
`require("mod.name")` corre `scripts/mod/name.lua` uma vez, num ambiente próprio, e devolve o que o ficheiro devolveu (`true` quando não devolve nada).

---

## Tempo (`caffeine.time`)

`delta`, `unscaledDelta`, `time`, `timeScale`, `setTimeScale`, `paused`, `setPaused`, `fixedDelta`, `frame`, `seed`, `setSeed`.

---

## Picking (`caffeine.pick`)

| API | Descrição |
|-----|-------------|
| `world(x, y)` | Id da entidade numa posição do mundo (AABB 2D) |
| `screen(x, y)` | Id da entidade a partir de píxeis do ecrã |
| `atMouse()` | Id da entidade sob o cursor |
| `screenToWorld(x, y)` | Tabela `{ x, y }` |
| `raycast(origin, dir)` | Id da entidade mais próxima ao longo de um raio 3D |
| `register(fn)` | Seletor personalizado; `fn(wx, wy)` devolve um id próprio ou false |
| `unregister(handle)` | Remove um seletor personalizado |
| `query(wx, wy)` | `{ kind = "entity"\|"custom"\|"none", ... }` |

O play mode define o `PlayRenderContext` a partir da câmara 2D ativa e do viewport.

---

## Desenho 2D (`caffeine.draw2d`)

Registe as formas em `onUpdate` (o buffer é limpo em cada frame). Ordem de desenho: mundo → sobreposições → UI.

`line`, `circle`, `rect`, `poly`: cor `{r,g,b,a}`, espaço `"world"` ou `"screen"`.

Caminho GPU sem ImGui: `Render::Overlay2D::buildRhiMesh` / `drawRhi` (ver [overlay-2d-rhi.md](../rendering/overlay-2d-rhi.md)).

---

## UI de runtime (`caffeine.ui`)

`setLabel`, `setProgress`, `createCanvas`, `createLabel`, `createButton`, `hitTest`.

---

## Assets de texto (`caffeine.assets`)

`loadText(path)`: lê ficheiros relativos ao projeto, com cache.

---

## Estados de jogo (`caffeine.gameState`)

`push(id)`, `pop()`, `top()`, `pause()`, `resume()`: opcional e independente do tipo de jogo.

---

## Superfícies de mapa (`caffeine.map`)

Camadas lógicas genéricas de mapa (`MapSurface2DComponent`), sem ligação a geografia real nem a HTTP.

```lua
caffeine.map.onChunkRequest(function(payload)
  -- payload.surfaceEntityId, chunkX, chunkY, worldMinX, worldMinY, chunkSize
end)
```

Ligue `enableChunkRequests` no componente, no editor. O motor emite `mapChunkRequest` quando a vista da câmara cruza chunks novos.

---

## Módulos nativos (`caffeine.native`)

Bibliotecas de play mode em `native/*.so` (ver [native-modules.md](native-modules.md)).

`load(name)`, `call(module, function, argsJson?)` → texto do resultado ou erro.

---

## Pós-processamento (`caffeine.postprocess`)

Ver [post-processing.md](../rendering/post-processing.md).

---

## Render forward (`caffeine.forwardrender`)

Ver [forward-render-features.md](../rendering/forward-render-features.md).

---

## Materiais

Os materiais de runtime usam o `MaterialCache` e os componentes de malha; a edição de `.mat` faz-se no editor. Ver [materials-pbr.md](../rendering/materials-pbr.md).
