# Scripts Dryad

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Guide</span>
  <span class="doc-badge">Engine</span>
  <span class="doc-badge">Doppio</span>
  <span>Verificado em: <time datetime="2027-01-02">2027-01-02</time></span>
  <span>Fonte: <a href="https://github.com/devscafecommunity/caffeine/blob/main/src/caffeine/script/DryadHost.hpp"><code>script/DryadHost.hpp</code></a></span>
</div>

<p class="doc-lede">O <a href="https://www.dryadlang.org">Dryad</a> é uma linguagem de programação própria, com sintaxe ao estilo de C. Na Caffeine, um ficheiro <code>.dyd</code> é um script como um <code>.lua</code>: liga-se a uma entidade pelo componente Script e recebe os mesmos hooks. Pode escrevê-lo à mão ou montá-lo em nós no Doppio.</p>

## Um script Dryad

```dryad
let speed = 4;

function onCreate(entity) {
  caffeine_log("pronto: " + caffeine_entity_name(entity));
}

function onUpdate(entity, dt) {
  let x = caffeine_input_axis("Horizontal");
  let z = caffeine_input_axis("Vertical");
  caffeine_translate(entity, x * speed * dt, 0, -z * speed * dt);
}
```

Faz o mesmo que o exemplo Lua do [Primeiro script](first-script.md). As diferenças a ter em conta:

- As funções do motor são **natives globais** `caffeine_<área>_<verbo>`, sem tabela: `caffeine_input_axis`, `caffeine_audio_play`, `caffeine_scene_load`.
- `let` declara variáveis; os blocos usam chavetas; as instruções acabam em `;`.
- Um hook recebe tantos parâmetros quantos declara: `onCreate(entity)`, `onUpdate(entity, dt)`. Um que declare para lá do que o motor passa é `null`.
- Uma função que devolve uma lista, como `caffeine_entity_find_all`, devolve um array Dryad: `lista[0]` é o primeiro item e `caffeine_list_length(lista)` conta-os.
- O Dryad não junta um texto e um número com `+`: escreva `"score: " + caffeine_text_of(score)`.
- As globais de topo com número, booleano ou texto (`let speed = 4;`) são variáveis expostas: o campo `Properties` do componente muda-as por entidade, como em Lua.

## Hooks

| Hook | Dryad |
|---|---|
| `onCreate(entity)`, `onUpdate(entity, dt)`, `onFixedUpdate(entity, dt)`, `onDestroy(entity)` | sim |
| `onCollision`, `onCollisionExit`, `onTriggerEnter`, `onTriggerExit`, cada um com `(entity, other)` | sim |
| `onPostProcess` | ainda não |

São os hooks que o Lua tem, chamados da mesma forma: a [referência de hooks](api/hooks.md) mostra cada um com um exemplo nas duas linguagens.

Cada ficheiro `.dyd` tem **um interpretador**, partilhado por todas as entidades que o usam. Para estado por entidade, guarde-o em componentes (`caffeine_component_set_number`) ou na sessão, ou ligue `Isolated` no componente Script: essa entidade passa a correr um interpretador só seu, libertado quando a entidade desaparece.

## O que a API cobre

O Dryad tem 121 das 248 funções da API. A [referência](api/index.md) mostra o native Dryad de cada função quando existe.

| Área | Natives |
|---|---|
| Posição e escala | `caffeine_set_position`, `caffeine_translate`, `caffeine_get_position_x/y/z`, `caffeine_set_scale`, `caffeine_get_scale_x/y/z` |
| Mundo | `caffeine_world_create`, `_destroy`, `_is_alive`, `_distance` |
| Componentes | `caffeine_component_get_number`, `_set_number`, `_set_vec`, `_get_text`, `_set_text` e os genéricos |
| Tempo e input | `caffeine_time_*`, `caffeine_input_*` (teclas, eixos, ações, rato) |
| Entidades e hierarquia | `caffeine_entity_*`, `caffeine_hierarchy_*` |
| Matemática e aleatório | `caffeine_math_*` (20 funções), `caffeine_random_*` |
| Física 3D | `caffeine_physics3d_*` (raios, forças, velocidade, gravidade) |
| Jogo | `caffeine_audio_*`, `caffeine_scene_*`, `caffeine_session_*`, `caffeine_game_state_*`, `caffeine_log` |

Ficam de fora, por agora: eventos, UI, desenho 2D, picking, animação, efeitos, navegação, post-process e procedural. O [roadmap](api-roadmap.md) diz por que ordem vão entrar.

Os natives nunca rebentam o script: com um id inválido, sem mundo ou com um nome desconhecido devolvem um valor neutro (`0`, `false`, texto vazio).

## Recarregar com o jogo a correr

Durante o Play, o motor verifica a data do ficheiro em cada frame e recompila o `.dyd` quando muda. Guarde e o comportamento novo entra logo, sem parar o jogo. Em Lua isto ainda não acontece.

## O editor de nós

O separador **Dryad Nodes** do Doppio monta o mesmo script como um grafo. Há 58 nós:

| Categoria | Nós |
|---|---|
| Evento | `OnUpdate` |
| Entidade | `SelfEntity`, `GetPosition`, `SetPosition`, `Translate`, `GetScale`, `SetScale`, `IsAlive`, `Distance`, `DestroySelf` |
| Input | `KeyDown`, `ActionDown`, `Axis`, `MouseX`, `MouseY`, `MouseDeltaX`, `MouseDeltaY`, `MouseDown` |
| Tempo | `DeltaTime`, `FixedDelta`, `TotalTime`, `FrameCount` |
| Lógica e valores | `Constant`, `Branch`, `And`, `Or`, `Not`, `Less`, `Greater`, `Equal` |
| Matemática | `Add`, `Subtract`, `Multiply`, `Divide`, `Negate`, `Min`, `Max`, `Abs`, `Floor`, `Ceil`, `Round`, `Sqrt`, `Pow`, `Sin`, `Cos`, `Radians`, `Degrees`, `Sign`, `Clamp`, `Clamp01`, `Lerp`, `InverseLerp`, `Smoothstep` |
| Aleatório | `RandomValue`, `RandomRange`, `RandomInt`, `RandomChance` |
| Depuração | `Log` |

O grafo vive em dois ficheiros lado a lado:

- `player.dyd`: o código Dryad que o motor corre, com marcadores `// @node` em comentário;
- `player.node.json`: as posições dos nós no ecrã.

Os botões da barra do separador:

| Botão | O que faz |
|---|---|
| **Save** | Gera o `.dyd` a partir do grafo e grava os dois ficheiros |
| **Sync from .dyd** | Reconstrói o grafo a partir dos marcadores `// @node` do `.dyd` |
| **Attach** | Liga o script aberto à entidade selecionada |

Um `.dyd` escrito à mão continua a ser um script válido, mas sem marcadores `// @node` não volta para nós: **Sync from .dyd** responde "Script has no // @node markers". O único evento em nós é `OnUpdate`; para `onCreate` ou `onFixedUpdate`, escreva o código à mão.

Para criar um script em nós: **Add Behaviour > New script…**, modelo **Dryad Script**. O assistente cria o `.dyd` e o `.node.json` com um grafo inicial.

## Páginas relacionadas

- [Scripting](README.md)
- [Primeiro script](first-script.md)
- [Referência da API](api/index.md)
- [Paridade e roadmap](api-roadmap.md)
- [Plano dos scripts Dryad em nós](../plans/archive/2026-10-19-dryad-node-scripts.md)
- [Linguagem Dryad](https://www.dryadlang.org)
