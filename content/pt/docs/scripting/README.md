# Scripting

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Stable</span>
  <span class="doc-badge">Engine</span>
  <span class="doc-badge">Doppio</span>
  <span>Verificado em: <time datetime="2027-01-02">2027-01-02</time></span>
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

As funções estão a passar para uma só tabela, onde cada uma é declarada uma vez e chega ao Lua e ao Dryad com os mesmos argumentos: `entity`, `hierarchy`, `random`, `time`, `gameState`, `list` e `text` já lá estão. O [roadmap](api-roadmap.md) diz o que ainda está escrito uma vez por linguagem.

| | Lua | Dryad |
|---|---|---|
| Ficheiro | `.lua` | `.dyd` (mais um `.node.json` quando é editado em nós) |
| Hooks | os oito da [referência de hooks](api/hooks.md), mais o `onPostProcess` | os mesmos oito |
| API | 219 das 248 funções da referência | 121 delas: tempo, input, mundo, componentes, matemática, física 3D, áudio, cenas, sessão, entidades, hierarquia, aleatório, estados de jogo, listas, texto |
| Eventos, UI, desenho 2D, picking | sim | não |
| Recarregar com o jogo a correr | não: as alterações entram no próximo Play | sim: o ficheiro é recompilado quando muda |
| Editor visual | não | separador **Dryad Nodes** |

Regra prática: **Lua** para gameplay completo; **Dryad** para lógica curta por entidade, ou quando se quer editar em nós.

## Como um script corre

1. A entidade tem um componente **Script** com o campo `Script` a apontar para o ficheiro, relativo ao projeto (`scripts/player.lua`).
2. Ao carregar em **Play**, o `ScriptSystem` carrega cada ficheiro uma vez e chama os hooks de cada entidade, por ordem do campo `Order` (o menor primeiro). Os scripts Lua e Dryad estão numa só lista: a ordem não depende da linguagem.
3. As funções recebem o id numérico da entidade. Tudo o resto passa pela tabela `caffeine` (Lua) ou pelos natives `caffeine_*` (Dryad).

| Hook | Quando |
|---|---|
| `onCreate(entity)` | Uma vez, antes do primeiro `onUpdate` da entidade; outra vez depois de o script ser recarregado |
| `onUpdate(entity, dt)` | Em cada frame; `dt` vem com a escala de tempo aplicada |
| `onFixedUpdate(entity, dt)` | Uma vez por passo fixo (1/60 s), depois do `onUpdate`; todas as entidades recebem o mesmo número de passos |
| `onDestroy(entity)` | Uma vez quando o script acaba: a entidade é destruída, o script é removido, desligado ou trocado, a cena muda ou o jogo para. A entidade ainda pode ser lida |
| `onCollision(entity, other)` | O corpo da entidade toca noutro: uma vez em 3D, em cada frame de sobreposição em 2D |
| `onCollisionExit(entity, other)` | Dois corpos 3D deixam de se tocar |
| `onTriggerEnter(entity, other)`, `onTriggerExit(entity, other)` | Um corpo entra ou sai de um volume de trigger, em 2D e em 3D; as duas entidades recebem-no |
| `onPostProcess(entity, dt, api)` | Só Lua. Em entidades com `PostProcessComponent`; se o script não o definir, o motor chama `onUpdate` |

Tirando o `onPostProcess`, os hooks são os mesmos em Lua e em Dryad. Estão declarados uma vez, em [`hooks.json`](https://github.com/devscafecommunity/caffeine/blob/main/src/caffeine/script/hooks.json): o motor chama-os a partir dele, e a ajuda do editor de scripts e a [referência de hooks](api/hooks.md) são construídas a partir dele. Um script declara os hooks que precisa, com os parâmetros que usar.

Um hook que não existe no ficheiro é ignorado. Um erro dentro de um hook vai para a Consola do Doppio uma vez, com o ficheiro do script (e a linha, em Lua), por muitos frames que se repita, e o jogo continua. O que um script escreve com `print`, `caffeine.debug.log` ou `caffeine_log` vai também para a Consola.

### Gravar com o jogo a correr

Grave um `.lua` ou um `.dyd` com o jogo a correr e ele é carregado de novo em meio segundo. Cada entidade que o corre recebe o `onDestroy` do código antigo e o `onCreate` do novo, e as globais do script recomeçam. Um ficheiro que deixou de carregar deixa o código antigo a correr, e o erro aparece na Consola. Gravar um módulo que scripts Lua pedem com `require` volta a carregar esses scripts.

### Estado partilhado

Um ficheiro de script tem **um estado por caminho**, em Lua e em Dryad: todas as entidades com `scripts/enemy.lua` partilham as mesmas variáveis globais. Para guardar estado por entidade, use uma tabela indexada pelo id (Lua), um componente ou a sessão, ou ligue `Isolated` no componente: essa entidade passa a correr a sua própria cópia do script, que é libertada quando a entidade desaparece.

### Variáveis expostas

As variáveis globais com número, booleano ou texto (`speed = 4`) são as variáveis expostas do script. O campo `Properties` do componente muda-as por entidade, por exemplo `speed=6; god=true`, antes de cada hook. Funciona em Lua e em Dryad.

## O que um script pode e não pode fazer

Os scripts de jogo correm num ambiente restrito. Têm `math`, `string`, `table`, `pcall`/`xpcall`, a tabela `caffeine` e um `require` próprio. Não têm `io`, `package`, `debug`, `load`, `loadfile` nem `dofile`; `os` só tem `os.clock`. Os ficheiros do projeto leem-se com `caffeine.assets.loadText`.

`require("ai.patrol")` corre `scripts/ai/patrol.lua` uma vez, num ambiente próprio, e devolve o que o ficheiro devolveu, como no Lua normal (`true` quando não devolve nada). Pedir outra vez dá o mesmo valor sem correr o ficheiro; um módulo que se pede a si próprio é um erro.

## Mapa de ficheiros

| Ficheiro | Função |
|---|---|
| `ScriptEngine.hpp` / `.cpp` | VM Lua (sol2), ambientes, sandbox, load e chamadas de hooks |
| `ScriptSystem.hpp` / `.cpp` | Corre os scripts Lua, Dryad, nativos, C++ e de post-process em cada frame |
| `DryadHost.hpp` / `.cpp` | Um interpretador Dryad por ficheiro `.dyd`, com os natives `caffeine_*` |
| `api/*.json` | Registo da API: cada função é declarada aqui uma vez. Gera a referência, a tabela abaixo e a ajuda do editor de scripts do Doppio; um teste falha se faltar um binding |
| `ScriptApi.hpp`, `ScriptApi*.cpp` | A tabela de funções de script: uma implementação por função, ligada ao Lua e ao Dryad por um adaptador cada (`scripts/gen-script-api.py` escreve-a a partir do registo) |
| `*Bindings.cpp` | Bindings escritos à mão dos namespaces que ainda não estão na tabela, uma família de funções por ficheiro (mundo, áudio, física 3D, animação…) |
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
