# Scripting

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Stable</span>
  <span class="doc-badge">Engine</span>
  <span class="doc-badge">Doppio</span>
  <span>Verificado em: <time datetime="2026-12-29">2026-12-29</time></span>
  <span>Fonte: <a href="https://github.com/devscafecommunity/caffeine/tree/main/src/caffeine/script"><code>src/caffeine/script</code></a></span>
</div>

<p class="doc-lede">Os scripts dão comportamento às entidades: mexer o jogador, reagir a colisões, trocar de cena, tocar sons. A Caffeine aceita duas linguagens, Lua 5.4 e Dryad, que usam a mesma API e os mesmos hooks. Esta página diz por onde começar e o que o motor faz hoje, sem promessas.</p>

## Por onde começar

| Quero… | Página |
|---|---|
| Escrever o meu primeiro script e vê-lo a correr no Doppio | [Primeiro script](first-script.md) |
| Usar Dryad, à mão ou no editor de nós | [Scripts Dryad](dryad-scripts.md) |
| Resolver um problema comum (seguir um alvo, contar pontos, mudar de cena) | [Receitas](recipes.md) |
| Ver todas as funções, com assinaturas e exemplos | [Referência da API](api/index.md) |
| Saber o que falta e o que vem a seguir | [Paridade e roadmap](api-roadmap.md) |

## Lua ou Dryad

As duas linguagens chamam a mesma implementação em C++, por isso uma função faz o mesmo nas duas. Os nomes são paralelos: `caffeine.input.isKeyDown` em Lua é `caffeine_input_key_down` em Dryad.

| | Lua | Dryad |
|---|---|---|
| Ficheiro | `.lua` | `.dyd` (mais um `.node.json` quando é editado em nós) |
| Hooks | `onCreate`, `onUpdate`, `onFixedUpdate`, `onCollision`, `onPostProcess` | `onCreate`, `onUpdate`, `onFixedUpdate` |
| API | Toda a referência (246 funções) | Tempo, input, mundo, componentes, matemática, física 3D, áudio, cenas, sessão, entidades, hierarquia, aleatório |
| Eventos, UI, desenho 2D, picking | sim | não |
| Recarregar com o jogo a correr | não: as alterações entram no próximo Play | sim: o ficheiro é recompilado quando muda |
| Editor visual | não | separador **Dryad Nodes** |

Regra prática: **Lua** para gameplay completo; **Dryad** para lógica curta por entidade, ou quando se quer editar em nós.

## Como um script corre

1. A entidade tem um componente **Script** com o campo `Script` a apontar para o ficheiro, relativo ao projeto (`scripts/player.lua`).
2. Ao carregar em **Play**, o `ScriptSystem` carrega cada ficheiro uma vez e chama os hooks de cada entidade, por ordem do campo `Order` (o menor primeiro).
3. As funções recebem o id numérico da entidade. Tudo o resto passa pela tabela `caffeine` (Lua) ou pelos natives `caffeine_*` (Dryad).

| Hook | Quando | Lua | Dryad |
|---|---|---|---|
| `onCreate(entity)` | No primeiro frame de Play da entidade | sim | sim |
| `onUpdate(entity, dt)` | Em cada frame; `dt` vem com a escala de tempo aplicada | sim | sim |
| `onFixedUpdate(entity, dt)` | Em cada passo fixo (1/60 s). Problema conhecido: hoje só a primeira entidade com script recebe os passos de cada frame ([roadmap](api-roadmap.md)) | sim | sim |
| `onCollision(entity, other)` | Quando dois corpos 2D colidem, no Play e no runtime | sim | não |
| `onPostProcess(entity, dt, api)` | Em entidades com `PostProcessComponent`; se o script não o definir, o motor chama `onUpdate` | sim | não |
| `onDestroy(entity)` | Ainda não é chamado: ver o [roadmap](api-roadmap.md) | — | — |

Um hook que não existe no ficheiro é ignorado. Um erro dentro de um hook vai para a Consola e o jogo continua.

### Estado partilhado

Um ficheiro Lua tem **um ambiente por caminho**: todas as entidades com `scripts/enemy.lua` partilham as mesmas variáveis globais. Para guardar estado por entidade, use uma tabela indexada pelo id, ou ligue `Isolated` no componente para essa entidade ter a sua própria cópia. Em Dryad o estado é sempre partilhado por ficheiro.

### Variáveis expostas

As variáveis globais com número, booleano ou texto (`speed = 4`) são as variáveis expostas do script. O campo `Properties` do componente muda-as por entidade, por exemplo `speed=6; god=true`, antes de cada hook. Funciona em Lua e em Dryad.

## O que um script pode e não pode fazer

Os scripts de jogo correm num ambiente restrito. Têm `math`, `string`, `table`, `pcall`/`xpcall`, a tabela `caffeine` e um `require` próprio. Não têm `io`, `package`, `debug`, `load`, `loadfile` nem `dofile`; `os` só tem `os.clock`. Os ficheiros do projeto leem-se com `caffeine.assets.loadText`.

`require("ai.patrol")` corre `scripts/ai/patrol.lua` num ambiente próprio e devolve `nil`. Para partilhar funções entre ficheiros, o módulo tem de as pôr numa tabela partilhada, como `caffeine`. Está no roadmap devolver o módulo, como no Lua normal.

## Mapa de ficheiros

| Ficheiro | Função |
|---|---|
| `ScriptEngine.hpp` / `.cpp` | VM Lua (sol2), ambientes, sandbox, load e chamadas de hooks |
| `ScriptSystem.hpp` / `.cpp` | Corre os scripts Lua, Dryad, nativos, C++ e de post-process em cada frame |
| `DryadHost.hpp` / `.cpp` | Um interpretador Dryad por ficheiro `.dyd`, com os natives `caffeine_*` |
| `*Bindings.cpp` | Uma família de funções por ficheiro (mundo, áudio, física 3D, animação…) |
| `api/*.json` | Registo da API: gera a referência e um teste falha se faltar um binding |
| `ScriptTypes.hpp` | `ScriptComponent`, `NativeScriptComponent`, `CppScriptComponent` |
| `ScriptProperties.hpp` | Leitura do campo `Properties` |
| `ScriptCatalog.hpp` | Grupos e etiquetas dos scripts (`@group`, `@tags`) |
| `nodes/` | Catálogo, grafo e emissor do editor de nós Dryad |

Também há scripts nativos em C++ (`NativeScriptComponent`, `CppScriptComponent`) e [módulos nativos](native-modules.md) carregados pela C ABI.

## Páginas relacionadas

- [Primeiro script](first-script.md)
- [Scripts Dryad](dryad-scripts.md)
- [Receitas](recipes.md)
- [Referência da API](api/index.md)
- [Paridade e roadmap](api-roadmap.md)
- [APIs de runtime Lua](runtime-apis.md)
- [Acesso genérico a componentes](../api/scripting-components.md)
- [Módulos nativos](native-modules.md)
