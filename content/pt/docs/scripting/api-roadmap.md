# API de scripting: paridade e roadmap

<div class="doc-meta">
  <span class="doc-badge doc-badge--reference">Reference</span>
  <span>Última atualização: <time datetime="2027-01-02">2027-01-02</time></span>
  <span>Fonte: <a href="https://github.com/devscafecommunity/caffeine/tree/main/src/caffeine/script"><code>src/caffeine/script</code></a></span>
</div>

<p class="doc-lede">Uma superfície de scripting, duas linguagens. Esta página diz o que Lua e Dryad fazem hoje, o que está partido, e por que ordem a API vai crescer sem deixar as duas divergir. É o ponto de partida para quem vai trabalhar no scripting.</p>

## 1. Regras de desenho

1. **Um nome, um significado.** Cada capacidade existe nas duas linguagens com nomes paralelos: Lua `caffeine.<área>.<verbo>`, Dryad `caffeine_<área>_<verbo>`. As tabelas de nomes (teclas, eixos e ações) estão em C++ partilhado (`ScriptInputNames.hpp`), por isso as duas aceitam as mesmas strings.
2. **Uma declaração.** Uma função é declarada uma vez, em `src/caffeine/script/api/<namespace>.json` (nomes, parâmetros com tipo, resultado, texto), e implementada uma vez, como `Api::Impl::<namespace>_<nome>`. `python3 scripts/gen-script-api.py` escreve a tabela que a liga ao Lua e ao Dryad com os mesmos argumentos, e recusa uma função que não esteja nas duas. Nenhuma função nova recebe um binding escrito à mão; os namespaces que ainda os têm passam para a tabela um a um.
3. **Bindings finos.** A lógica vive nos módulos do motor (`ScriptWorldApi.hpp` e afins); uma implementação chama-a. Uma função nunca rebenta com um id inválido, sem mundo ou com um nome desconhecido: na tabela, um argumento errado ou em falta lê-se como o valor neutro do seu tipo (0, false, vazio).
4. **Reflexão primeiro.** Os dados de componentes passam por `caffeine.component` / `caffeine_component_*`, guiados pelo registo de reflexão, por isso um componente novo fica acessível aos scripts sem bindings novos.
5. **As mensagens continuam a ser o único caminho de mutação do editor.** Os scripts atuam no mundo de jogo, não no estado do editor.
6. **Uma funcionalidade está pronta quando tem teste nas duas linguagens** (`tests/test_script_api.cpp`, `tests/test_script.cpp`, `tests/test_dryad_host.cpp`) e está declarada no registo `src/caffeine/script/api/*.json`, que gera a [referência](api/index.md).

## 2. Matriz de paridade

| Área | Lua | Dryad |
|---|---|---|
| `onCreate`, `onUpdate`, `onFixedUpdate`, `onDestroy` | sim | sim |
| Contactos, 2D e 3D: `onCollision`, `onCollisionExit`, `onTriggerEnter`, `onTriggerExit` | sim | sim |
| `onPostProcess` | sim | não |
| Posição e escala | sim (`caffeine.world.getTransform` / `setTransform`) | sim (`caffeine_set_position`, `caffeine_translate`, escala) |
| Componentes por reflexão | sim | sim |
| Tempo | sim | sim (`caffeine_time_*`) |
| Input: teclas, eixos, ações, rato | sim | sim (`caffeine_input_*`) |
| Mundo: criar, destruir, vivo, distância | sim | sim (`caffeine_world_*`) |
| Entidades e hierarquia | sim | sim |
| Matemática | sim (vetores 2D e 3D, escalares) | sim (20 natives `caffeine_math_*`, sem vetores) |
| Aleatório determinístico | sim | sim |
| Física 3D: raios, forças, velocidade, gravidade | sim | sim |
| Áudio, cenas, sessão | sim | sim |
| Estados de jogo (`caffeine.gameState`) | sim | sim |
| Variáveis expostas (`Properties`) | sim | sim |
| Cópia isolada por entidade (`Isolated`) | sim | sim |
| Recarregar com o jogo a correr | sim | sim |
| Mensagens e falhas na Consola do Doppio | sim | sim |
| Eventos, UI, desenho 2D, picking, assets, módulos nativos | sim | não |
| Animação, efeitos, navegação, post-process, procedural | sim | não |

No total, 248 funções em 31 namespaces: Lua tem 219 e Dryad tem 121. 92 existem nas duas, 34 delas a partir da tabela; 127 ainda são só Lua e 29 só Dryad.

## 3. Problemas conhecidos

Comportamentos atuais que contradizem o que um script espera, verificados no código em 2027-01-02. O que a fase S0 corrigiu está assinalado no roadmap, mais abaixo.

| Problema | Onde | Efeito |
|---|---|---|
| `caffeine.world.hasComponent` conhece quatro nomes | `ScriptEngine.cpp`: só `Transform`, `Sprite`, `RigidBody2D`, `Collider2D` | Para os outros, use `caffeine.component.has` |
| O `onCollision` corre em todos os frames em 2D e uma vez em 3D | O `PhysicsSystem2D` comunica um par em cada frame em que se sobrepõe e nunca diz quando deixa de o fazer | Um script 2D tem de distinguir o primeiro toque dos seguintes, e não recebe `onCollisionExit` |
| Um contacto não traz detalhes | Os hooks recebem `(entity, other)`; o ponto, a normal e o impulso ficam no evento | Um script não consegue pôr uma faísca onde duas coisas batem |
| O `onPostProcess` é só Lua e não recarrega | O `ScriptSystem.cpp` conduz-o à parte, fora do despacho dos hooks | Um `.dyd` não consegue conduzir um componente de post-process |
| Um erro Dryad não tem linha | As mensagens da linguagem não a trazem | A Consola só indica o ficheiro e o hook |

## 4. O componente Script

O `ScriptComponent` não é só um caminho. Os campos aparecem no Inspector por reflexão e são guardados na cena; cenas antigas carregam com os valores por omissão.

| Campo | Omissão | Significado |
|---|---|---|
| `Script` | vazio | caminho `.lua` ou `.dyd`, relativo ao projeto |
| `Enabled` | ligado | um script desligado é ignorado por completo: sem `onCreate`, sem updates |
| `Order` | 0 | o menor corre primeiro no frame; empates mantêm a ordem das entidades |
| `Properties` | vazio | valores por entidade para as variáveis expostas, ex.: `speed=4.5; god=true; label=hi` (Lua e Dryad) |
| `Isolated` | desligado | esta entidade corre a sua própria cópia do script, com globais privadas (Lua e Dryad); a cópia é libertada com a entidade |

As entradas de `Properties` separam-se com `;` ou mudança de linha. O valor é booleano para `true`/`false`, número quando converte por inteiro e texto caso contrário; entradas malformadas são ignoradas. São aplicadas antes de cada hook dessa entidade. Sem `Isolated`, o estado é partilhado por ficheiro nas duas linguagens, por isso os valores por entidade mudam as globais partilhadas antes de cada hook, em vez de criar globais privadas.

### Agrupar scripts

Os scripts classificam-se em grupos e subgrupos, de duas formas (`ScriptCatalog.hpp`):

1. **Etiquetas no cabeçalho**, nas primeiras 40 linhas, depois de `--`, `//` ou `#`: `@group Gameplay/Combat/Melee`, `@name Sword swing`, `@description ...`, `@tags weapon, player`.
2. **Pastas**: sem `@group`, `scripts/Gameplay/AI/patrol.lua` fica no grupo `Gameplay/AI`.

`scanScripts(projectRoot)` lê todos os `.lua` e `.dyd` em `scripts/`; `buildScriptTree` devolve uma árvore ordenada (`find("Gameplay/Combat")`, `totalScripts()`), com os soltos em **Ungrouped**. Ainda não está ligado ao painel Assets nem ao seletor de componentes.

## 5. Cobertura: o que o motor tem e os scripts não alcançam

| Módulo do motor | Scripts hoje | Em falta |
|---|---|---|
| Física 3D (`PhysicsWorld3D`) | `caffeine.physics3d`: raios, forças, impulso, velocidade, gravidade, regra de superfície | callbacks de colisão e trigger (os eventos já existem), consultas de overlap |
| Física 2D | `onCollision`, velocidade e corpo em `caffeine.world` | triggers de entrada e saída, raios 2D |
| Áudio (`AudioSystem`) | `caffeine.audio`: WAV, posição 2D, handles, volume, loop, ouvinte | OGG/MP3, fontes 3D, o componente `AudioEmitter`, pitch por som |
| Cenas | `caffeine.scene` (load, reload, current) e `caffeine.session`, no runtime e no Play | carregamento aditivo, transições |
| Câmara e luzes | componentes via `caffeine.component` | `screenToRay`, `worldToScreen`, look-at |
| Terreno, água, fluidos | só componentes | altura do terreno, altura da água, pintura de splat |
| Prefabs | nenhum | instanciar com overrides |
| Assets | só texto | carregar texturas, malhas e materiais |
| Photon e render features | forward-render e post-process | qualidade do Photon, reflexos e probes |
| Temporizadores e corrotinas | nenhum | `after`, `every`, `wait` |
| Gravação e dados | nenhum | armazenamento persistente, JSON |

## 6. Roadmap

Cada passo chega com testes nas duas linguagens, entrada no registo da API e uma página nesta secção.

### Fase T — Uma tabela para as duas linguagens e os nós

- [x] A tabela: declarada no registo, implementada uma vez, ligada ao Lua e ao Dryad por `ScriptApiLua.cpp` e `ScriptApiDryad.cpp`; os números inteiros chegam ao Lua como inteiros.
- [x] `entity`, `hierarchy`, `random`, `time` e `gameState` saem da tabela. O Dryad ganhou `caffeine_entity_is_alive`, `caffeine_time_seed`, `caffeine_time_set_seed` e os cinco natives `caffeine_game_state_*`.
- [x] `list.length` e `text.of`, para o que o Dryad não tem forma própria de fazer: contar uma lista e escrever um número em texto.
- [x] Os hooks também estão declarados uma vez, em `hooks.json`: o despacho do motor, a ajuda do editor de scripts e a [página de hooks](api/hooks.md) são construídos a partir dele.
- [x] O editor de scripts do Doppio (cartões de hover, completar, Ctrl+clique) lê o registo: todas as funções das duas linguagens, com os tipos dos parâmetros.
- [ ] O editor de nós oferece um nó por cada função da tabela.
- [ ] Passar para a tabela os namespaces escritos à mão: as 58 funções ligadas duas vezes, as 127 que são só Lua e as 29 que são só Dryad.
- [ ] Um resultado com campos com nome (o impacto de um raio, um transform), para as funções que hoje devolvem uma tabela Lua.

### Fase S0 — Corrigir o que já existe

- [x] `onFixedUpdate` em todas as entidades: os passos fixos são tirados uma vez por frame, para Lua e Dryad da mesma forma.
- [x] `onDestroy`, chamado enquanto a entidade ainda pode ser lida: quando é destruída (por um script, pela física ou pelo host), quando o script é removido, desligado ou trocado, antes de uma mudança de cena e quando o jogo para. A cópia isolada é libertada com ela.
- [x] O `require` devolve o valor do módulo e corre o ficheiro uma vez, como no Lua normal.
- [x] Os scripts Lua recarregam com o jogo a correr, como o Dryad já fazia: o `ScriptSystem` olha para os ficheiros duas vezes por segundo. Recarregar é `onDestroy` com o código antigo e `onCreate` com o novo; um ficheiro que deixou de carregar mantém o código antigo.
- [ ] `caffeine.world.hasComponent` pelo registo de reflexão.
- [x] Relatório de erros: o ficheiro do script, o hook e a mensagem, uma vez por falha, no log e na Consola do Doppio (C ABI v41, `caffeine_session_game_messages`). Uma mensagem Lua traz a linha; uma Dryad não, porque a linguagem não a dá.
- [x] Os hooks Dryad recebem tantos parâmetros quantos declaram (`onCreate(entity)`).
- [x] Um comprimento para as listas em Dryad: `caffeine_list_length`.
- [x] Os contactos chegam de todo aos scripts: o ciclo do jogo despacha os eventos que a física põe em fila. Nada o fazia, por isso o `onCollision` nunca correu no jogo, nem em Lua.
- [x] Destruir uma entidade duas vezes não faz nada à segunda; antes removia outra entidade.

### Fase S1 — Fechar as lacunas de paridade

- [x] `onCollision` e `onDestroy` no Dryad: um só despacho no `ScriptSystem` corre as duas linguagens.
- [x] Uma cópia isolada por entidade (`Isolated`) no Dryad.
- [ ] `onPostProcess` no Dryad.
- [ ] Eventos no Dryad: `caffeine_events_emit/on/off` sobre o `EventBus`.
- [x] Procura por nome e hierarquia (`caffeine.entity`, `caffeine.hierarchy`), nas duas linguagens.
- [ ] `caffeine.entity.findWith(component)`.
- [ ] Prefabs: `instantiate(prefab, position)`, `destroyAfter(entity, seconds)`.

### Fase S2 — Estrutura e ergonomia

- [ ] Objeto de entidade em Lua (`local e = caffeine.entity(id)`, `e:position()`, `e:get("Light")`) sobre as mesmas funções, mais userdata `Vec3` e `Quat` com operadores.
- [ ] Temporizadores e corrotinas: `caffeine.timer.after/every/cancel` e `caffeine.wait(seconds)`, num agendador movido pelo `ScriptSystem`; o equivalente Dryad como natives.
- [x] Valores por entidade para as variáveis expostas (`Properties`), em Lua e Dryad.
- [ ] Sistema de módulos para o Dryad (`import`) resolvido a partir da raiz do projeto.

### Fase S3 — Superfície de gameplay 3D

- [x] Física 3D: `raycast`, `addForce`, `addImpulse`, `setVelocity`, gravidade.
- [x] Contactos 3D nos scripts: `onCollision`, `onCollisionExit`, `onTriggerEnter`, `onTriggerExit`.
- [ ] Física 3D: o ponto, a normal e o impulso de um contacto; `overlapSphere`.
- [ ] Câmara e picking em 3D: `screenToRay`, `worldToScreen`.
- [x] Áudio: `play`, `stop`, `pause`, `setVolume`, `setLoop`, ouvinte.
- [ ] Áudio: fontes 3D.
- [x] Cenas: `load`, `reload`, `current` e a sessão entre cenas.
- [ ] Paridade de animação, navegação e efeitos no Dryad.

### Fase S4 — Ferramentas

- [x] Referência da API gerada a partir do registo (`src/caffeine/script/api/*.json`), verificada por um teste.
- [x] Editor de scripts com ajuda: cartões ao passar o rato, Ctrl+clique para a definição e completação, a partir da mesma referência.
- [ ] Matriz de paridade gerada a partir do registo.
- [ ] Limites de sandbox: orçamento de instruções por frame, limite de memória, watchdog de scripts presos.
- [ ] Recarregar mantendo o estado do script onde as variáveis expostas o permitem.
- [ ] Depuração: breakpoints e vista de variáveis no editor de scripts (Lua primeiro).
- [ ] Mostrar a árvore de grupos de scripts no painel Assets e no **Add Behaviour**, com filtro por grupo e pesquisa por etiqueta.
