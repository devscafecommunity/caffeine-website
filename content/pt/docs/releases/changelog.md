# Changelog

<div class="doc-meta">
  <span class="doc-badge doc-badge--generated">Generated</span>
  <span>Última atualização: <time datetime="2026-12-29">2026-12-29</time></span>
</div>

<p class="doc-lede">Todas as alterações da Caffeine, do Doppio e dos repositórios à volta deles, por ordem cronológica: do primeiro commit, a 6 de abril de 2026, até hoje. Primeiro os marcos, depois todos os commits.</p>

## Repositórios

| Repositório | Papel | Primeiro commit | Commits |
|---|---|---|---|
| [caffeine](https://github.com/devscafecommunity/caffeine) | Motor e editor Doppio | 2026-04-06 | 556 |
| [caf-pack](https://github.com/devscafecommunity/caf-pack) | Empacotador de assets | 2026-04-09 | 13 |
| [caffeine-website](https://github.com/devscafecommunity/caffeine-website) | Site de documentação | 2026-10-15 | 94 |
| [caffeine-launcher](https://github.com/devscafecommunity/caffeine-launcher) | Launcher | 2026-10-17 | 1 |
| [doppio-plugins](https://github.com/devscafecommunity/doppio-plugins) | Plugins oficiais do Doppio | 2026-09-22 | 20 |

## Marcos

### 6 de abril de 2026 — Início do projeto

`caffeine`

**Adicionado**

- Repositório inicial, README, manifesto de desenvolvimento e roadmap.
- Estrutura de documentação e planos das fases 0–6.

### 7 de abril de 2026 — Fase 1: fundação atómica

`caffeine`

**Adicionado**

- Tipos base (`u8`–`u64`, `f32`, defines de plataforma).
- Allocators próprios (Linear, Pool, Stack, `IAllocator`).
- Contentores (`Vector`, `HashMap`, `FixedString`, `StringView`).
- Matemática (`Vec2`–`Vec4`, `Mat4`).
- CMake e a suite de testes Catch2.
- CI no GitHub Actions (build e testes).

**Alterado**

- Documentação consolidada em `docs/`, diagramas Mermaid no roadmap.

### 9 de abril de 2026 — Repositório caf-pack

`caf-pack`

**Adicionado**

- O empacotador de assets caf-pack começa como repositório próprio, mais tarde submódulo da Caffeine.

### 14 de abril de 2026 — Concorrência e RHI

`caffeine`

**Adicionado**

- Timer de alta resolução (µs).
- Game loop de passo fixo (60 Hz) com interpolação.
- Sistema de input por ações, remapeável.
- Ferramentas de depuração (log, profiler, debug draw).
- Job system com work stealing (RF2.2–RF2.6).
- **RHI** sobre SDL_GPU: RenderDevice e CommandBuffer (RF3.1–RF3.2).

### 24 de abril de 2026 — Scripts de build e binários

`caffeine`

**Adicionado**

- Gestor de build em Python e scripts `.sh` / `.bat` / `.fish`.
- Gestão de versões e binários.

### 7 a 11 de maio de 2026 — ECS, sistemas e o primeiro editor

`caffeine`

**Adicionado**

- **ECS** por arquétipos com CommandBuffer e ComponentQuery.
- **EventBus** pub/sub com despacho diferido.
- **AssetManager** síncrono e assíncrono, com cache e hot reload.
- **BatchRenderer**, TextureAtlas e Camera2D.
- **SceneManager** e SceneSerializer, física 2D, sistema de UI, áudio espacial SDL3.
- Máquina de estados de animação 2D, carregador de malhas OBJ, encoders do pipeline de assets.
- Integração ImGui (profiler, consola, overlay de estatísticas).
- Quaterniões e SLERP, Camera3D (FPS, orbital, seguir), octree, frustum culling.
- Animação esquelética (ossos, blend tree).
- Scripting Lua (sol2) e o executável `caffeine-studio`.

### 14 a 16 de maio de 2026 — Doppio IDE (Caffeine Studio)

`caffeine`

**Adicionado**

- **caffeine-core** separado do executável **doppio**.
- Painéis: Hierarchy, Inspector, Viewport, Asset Browser e o orquestrador Scene Editor.
- Undo/redo por snapshots, SceneSerializer binário, gizmos de transformação.
- Arrastar do Asset Browser para o viewport, ProjectManager, SceneTabManager.
- Pipeline de assets (TextureCompiler, HotReloader), FileWatcher nativo para Windows.
- Editor de scripts, NativeScriptComponent, sandbox Lua, bindings Lua do ECS.
- Sistema de partículas, timeline de animação, editor de tilemaps, paleta de comandos.
- Editor de materiais (ShaderGraph e ImNodes), pré-visualização de áudio, BuildDialog.
- ProjectStartupDialog com toasts e projetos recentes.

**Alterado**

- Painéis do editor reorganizados em pares `.hpp/.cpp` com desenho por membros.

### 17 a 19 de maio de 2026 — Play mode, inspector e scripting; empacotador caf-pack

`caffeine` · `caf-pack`

**Adicionado**

- **Play / Pause / Stop** com snapshot das entidades.
- Registo de componentes unificado e Add Component com pesquisa.
- Painel Camera Preview, frustum Camera2D/3D no viewport.
- Overlay de depuração de colisores, carregamento de tilesets, scripting duplo em Lua e C++.
- Navegação em CAP, pré-visualização de forma de onda e auto-pack por arrastar no Asset Browser.
- Grelha no viewport e os componentes Camera, Light e MeshRenderer.
- caf-pack: o empacotador completo, com o formato binário CAF/CAP (`CafTypes.hpp`), ids de assets FNV-1a, compressão zstd, processador de malhas OBJ → CAF e o gerador de cabeçalhos de ids no CLI.

### 20 a 22 de maio de 2026 — Viewport 3D, animação e ECS

`caffeine`

**Adicionado**

- Modos de vista 2D / 3D / isométrico, câmara orbital, grelha 3D, gizmos XYZ.
- Componente `Transform` unificado (substitui Position2D, Rotation e Scale2D).
- Animator Controller, timeline com scrubber, parâmetros com nome.
- Hierarquia com herança de transformações e expansão automática ao arrastar.

**Alterado**

- Removidos `Health` e `Velocity2D` (a velocidade passou para `RigidBody2D`).

### 23 de maio de 2026 — Malhas, prefabs e renderização 3D

`caffeine`

**Adicionado**

- Pipeline glTF/GLB → `.caf`, cache de malhas, framework de LOD.
- Arrastar malhas para o viewport, "Save as Prefab".
- Renderização 3D de malhas glTF com texturas embutidas e preenchimento semitransparente.

### 24 de maio de 2026 — Testes de UI e seleção 3D

`caffeine`

**Adicionado**

- Framework de testes de UI em JSON (`TestUIMapper`, `TestRequestHandler`, Doppio headless).
- Raycasting de seleção 3D, seleção múltipla, focar a câmara com duplo clique.
- Raycast do gizmo contra eixos finitos.

### 18 a 21 de setembro de 2026 — Runtime, pipeline de build e acabamentos

`caffeine`

**Adicionado**

- Pipeline de build do jogo (`BuildDialog`, `BuildSystem`, 7 etapas).
- Executável `caffeine-runtime` para jogar sem o editor.
- Primeiro sistema de plugins no Doppio.
- Melhorias de fluxo: diálogo inicial, asset browser, gestor de projetos.

**Alterado**

- Refinamentos de UX do editor e correções gerais, atualização da documentação.

### 22 de setembro de 2026 — Plugins opcionais e qualidade GPU

`caffeine` · `doppio-plugins`

**Adicionado**

- **SDK de plugins** público (`include/caffeine/plugin/`) com API do host, registo de serviços e carregamento dinâmico (`dlopen` + `-rdynamic`).
- Plugins opcionais: **Git**, **Terrain Generator**, **Procedural Tools**, **Post Processing**, **Hello** (demo); o repositório `doppio-plugins` começa com os primeiros plugins.
- Painel Git com estado, stage/unstage, commit, branches, remotes, stash, log e diff.
- Sistema procedural modular (perfil de terreno, gerador de estruturas, benchmarks em Lua).
- Pós-processamento modular por efeito, presets de benchmark e bindings Lua.
- Importador de heightmaps de terreno, construtor de malha de colisão, algoritmo ultra-realista (Node.js).
- Roadmaps: pilares do motor, renderização, handles GPU Phong, qualidade do viewport.

**Alterado**

- Núcleo do Doppio enxuto: a geração de terreno e a UI das funcionalidades passaram para plugins.
- `CAFFEINE_BUNDLE_DEFAULT_PLUGINS` (desligado por omissão): os plugins não são copiados automaticamente.
- Pré-visualização de pós-processamento no Scene Viewport; paleta de comandos em **Ctrl+L**.
- Ids estáveis de plugins (o nome do `.so`), corrigindo um crash ao carregar vários plugins.
- GPU: materiais Phong, shadow maps (direcional, pontual, spot), LOD e cache de texturas, `GpuSceneRenderer`, shaders `scene_lit`/`terrain_lit`.
- `TimerScheduler`, `Camera3DSystem`, `PluginSymbolExports`.

**Removido**

- Geração procedural de terreno embutida no núcleo (`src/caffeine/terrain/`) e as pontes internas de terreno e procedural.

### 23 de setembro de 2026 — Performance do editor, profiler hierárquico e I/O do Cafpack

`caffeine` · `caf-pack`

**Adicionado**

- **Profiler hierárquico**: árvore de scopes com self ms, total ms, % do frame e % do pai.
- `CF_PROFILE_SCOPE` detalhado no editor de cena, no viewport e no `GpuSceneRenderer`.
- Cache de GPU nas pré-visualizações Gameplay e Camera.
- Skybox adaptativo ao movimento: desenhado a 384 px enquanto a câmara se mexe.
- caf-pack: as APIs Reader e Registry fazem do Cafpack a camada única de I/O de assets da suite.

**Alterado**

- **Viewport do editor de ~10 para ~100 FPS**: separação GPU/CPU por frame, UBO de sombras uma vez por passagem, cache de texturas de terreno, LOD ×2, limite de 1280 px, sem sombras no editor.

**Corrigido**

- Skybox a piscar e terreno atrasado nas pré-visualizações.
- Erros ImGui `Missing TreePop()` / `PushID` na árvore do profiler.
- Engasgos da câmara depois de retirado o throttle do skybox.

### 2 a 3 de outubro de 2026 — PBR forward HDR e edição no editor

`caffeine`

**Adicionado**

- Pipeline PBR forward em HDR, stack de pós-processamento na GPU e APIs completas de materiais e de pós-processamento.
- Edição de materiais, animação, navegação e efeitos de cena no editor.

### 14 de outubro de 2026 — Capacidades do runtime

`caffeine`

**Adicionado**

- Picking, overlay 2D, superfícies de mapa, LOD de sprites e módulos nativos, em duas fases; ver as [notas de runtime](runtime-capabilities-patch-notes.md).

### 15 a 21 de outubro de 2026 — Site de documentação, submódulos e Dryad

`caffeine` · `caffeine-website` · `caffeine-launcher` · `doppio-plugins`

**Adicionado**

- Repositório `caffeine-website`: monorepo de documentação com site em Svelte, livros em TeX, o corpus HTML e um servidor MCP das docs; a documentação do motor passa para lá.
- Repositório `caffeine-launcher` e o mapa de submódulos do ecossistema (caf-pack, Convoy, WaveShaper, launcher).
- Plugins de exemplo do editor e docs de build de plugins no `doppio-plugins`.
- Host de scripts **Dryad**, emissor do grafo de nós e o canvas de nós do Doppio.

**Alterado**

- Repositório do motor mais leve: as docs vivem no submódulo.

### 7 a 10 de novembro de 2026 — Photon GI, nuvens, Natural Fluids e o kit de elementos de UI

`caffeine` · `doppio-plugins` · `caffeine-website`

**Adicionado**

- **Photon GI**: GI por radiance cascades em espaço de ecrã, oclusão ambiente pré-calculada com compute na GPU (alternativa em CPU), arquitetura P0–P5; o Photon passa a funcionalidade nativa do motor em vez de plugin.
- Nuvens volumétricas e névoa (VC&M) com painel no Inspector.
- **Natural Fluids**: superfícies de água e fluidos eulerianos.
- Kit de vegetação CC0 e modos de alpha glTF.
- Kit de elementos de UI componíveis e UI Gallery (TreeView, Dialog, CurveEditor, AssetCard, DataTable); todos os painéis do editor e dos plugins migrados.
- Canvas de nós Dryad utilizável, com zoom, paleta de nós e o NodeCanvas reutilizável; os scripts visuais Dryad correm em cenas 3D.

**Alterado**

- Os plugins oficiais passam para o repositório `doppio-plugins`; o carregamento de plugins é opcional.
- A edição de terreno passa para o editor nativo.

**Corrigido**

- Deixam de ser criados rigs humanoides para malhas estáticas.

### 13 a 16 de novembro de 2026 — Doppio reescrito em Rust e Iced

`caffeine` · `caffeine-website`

**Adicionado**

- C ABI para sessões de cena (estado sujo, gravar, posições de entidades, assets do projeto) e os bindings em Rust.
- Viewport real do motor na UI em Rust, com readback sem bloqueio e controlos de câmara.
- Timeline de undo/redo, Hierarchy em árvore, Inspector genérico a partir de um esquema de componentes, painéis com separadores, filtros tipados na consola.
- Testes de UI ao estilo Playwright, uma ponte para agentes, ids de UI hierárquicos, capturas anotadas e regressão visual.
- Editor de scripts e editor de nós Dryad.
- Pipeline de materiais, texture sets, gestor de projetos e asset browser.
- Biblioteca procedural realista (17 operações, 37 presets) e deslocamento geométrico.

**Alterado**

- O `caffeine-core` deixa de depender de UI; o Doppio passa a workspace Rust e o editor C++/ImGui fica arquivado.

**Corrigido**

- Shadow maps dependentes da ordem de desenho, relevo com luz direta, hot reload de texturas e texturas GPU desatualizadas depois de um bake.

### 17 a 20 de novembro de 2026 — Geradores, a API de scripting e a revisão das docs

`caffeine` · `caf-pack` · `caffeine-website`

**Adicionado**

- Separadores dos geradores de Textura, Natureza, Água e Terreno no Doppio, nós de variação, receitas de geradores com referências e variantes por semente.
- Natureza: atlas de folhas, agulhas e folhas compostas, vento na folhagem; os materiais de natureza e de água são nós e assets do projeto.
- Scripting: reflexão de componentes partilhada por Lua e Dryad (43 componentes), natives Dryad de tempo, input e mundo, matemática 3D em Lua, registo da API com entidades, hierarquia, aleatório e física 3D, APIs de áudio, cenas e sessão, o componente Script e o catálogo.
- Ajuda no editor de scripts (cartões ao passar o rato, Ctrl+clique, completação) e mais nós Dryad.
- Gravação headless para GIF, MP4 e WebM com ffmpeg.
- caffeine-website: gerador estático do site caffeine.devscafe.org (EN/PT, pesquisa, navegação, imagens).
- caffeine-website: norma de escrita HTML-first (`DOCS_STYLE.md`) com faixas de metadados, figuras, destaques, blocos recolhíveis e tabelas ricas.
- caffeine-website: `audit-docs.py`, `fix-doc-paths.py` e `modernize-docs.py` para links, caminhos de código e estrutura HTML.
- caffeine-website: capturas headless do editor e tours em MP4/GIF.

**Alterado**

- O caf-pack ignora ficheiros só do editor (receitas de geradores, sidecars de grafos) em vez de falhar.
- caffeine-website: todas as páginas têm faixa `doc-meta`; as páginas do editor descrevem o Doppio em Rust/Iced; os espelhos EN/PT são verificados pela estrutura.

**Corrigido**

- caffeine-website: caminhos de código desatualizados, links partidos, páginas em português em falta e estados desatualizados.

### 21 a 23 de novembro de 2026 — Slots de materiais, áudio, meteorologia, Play e física

`caffeine` · `caf-pack` · `caffeine-website`

**Adicionado**

- Slots de materiais por submalha e geradores interligados.
- LOD de micromalhas, máscaras de terreno, tabela de biomas e Scatter on Terrain.
- Bundles de árvores, receitas e prefabs e um nó de edição da biblioteca.
- Áudio volumétrico, meteorologia, Photon por vista, Play no editor, vistas de cena, explorador de ficheiros e o separador Performance.
- AssetManager como referência dos assets do projeto e a base da edição de terreno (fase 0).
- Física: passo fixo a qualquer frame rate, colisão com o terreno, eventos de contacto e de trigger, correções 2D.
- caf-pack: conversor de terreno (`caf-pack --convert-terrain`).
- caffeine-website: os guias do Doppio e o desenho do World Composer.

### 24 a 27 de novembro de 2026 — Edição de terreno e o World Composer

`caffeine` · `caffeine-website`

**Adicionado**

- Escultura de terreno (fase 1): 16 modos de pincel, uma biblioteca de 58 pincéis, ficheiros `.brush`.
- Materiais de terreno (fase 2): paleta de até 64 camadas, pintura e camadas automáticas.
- Vegetação no terreno (fases 3 e 4): paleta de espécies, fontes procedurais e manuais, desenho instanciado por chunk, espécies a partir de receitas de natureza com novo bake automático.
- Edição de terreno, fases 5.1 e 5.2: máscaras pintadas, estradas e rios por spline.
- **World Composer** C1–C5: modelo de composição e build headless, camada de água e adaptação, bake de instâncias `.cinst`, componente World Instances, separador World, C ABI v28 e o grafo de nós da composição.

**Alterado**

- caffeine-website: navegação reorganizada nos grupos Doppio, Motor e Ecossistema.

### 15 a 16 de dezembro de 2026 — Vegetação na GPU e árvores a sério

`caffeine` · `caffeine-website`

**Adicionado**

- Vegetação do terreno na GPU: culling em compute, desenho indireto, níveis de detalhe e sombras.
- Nature Generator: árvores e arbustos que crescem como vegetação.

### 27 a 28 de dezembro de 2026 — Floresta, luz e projetos de exemplo

`caffeine` · `caffeine-website`

**Adicionado**

- Nature Generator por etapas (madeira, rebentos, folhas) com um material cada; folhas com três níveis de nervuras, relevo e verso; cascas com sulcos e placas partidas; nós Strata e Fracture, presets Layered Cliff e Fractured Granite.
- Cascas, folhas e materiais da biblioteca são nós que qualquer pessoa pode abrir e alterar.
- Example Projects no Project Manager: Forest (benchmark), Light Room e Sun Hall, construídos com as ferramentas do próprio Doppio.
- Area lights com sombras suaves; reflexos Photon e materiais emissivos que iluminam a cena; raios de luz na névoa; color grading com tabelas .cube; sombra da copa e luz refletida do chão no Skybox.
- As camadas de terreno usam materiais completos com relevo e rugosidade (C ABI 36, 37).
- Detalhe das plantas ao longe como definição da cena no separador Performance.

**Alterado**

- As plantas do terreno desenham primeiro a profundidade e só iluminam o que está à vista; os níveis de detalhe rareiam folhas soltas, galhos e relva; sem engasgos quando entram plantas novas no campo de visão.

**Corrigido**

- A luz já não atravessa paredes grandes (os shadow maps guardam a profundidade por píxel); as sombras do sol ao longe mantêm-se enquanto só a câmara se mexe; três falhas do motor encontradas pelo benchmark da floresta.

### 29 de dezembro de 2026 — Mapa de cobertura e docs de scripting

`caffeine` · `caffeine-website`

**Adicionado**

- Mapa de cobertura: todas as partes da Caffeine, do Doppio e do caf-pack avaliadas de vermelho a verde e verificadas pelo CI; publicado como heatmap nas docs.
- Opção de CMake `CAFFEINE_COVERAGE` e o workflow Coverage para a cobertura de linhas.
- Guias de scripting: primeiro script, scripts Dryad, receitas, e os problemas conhecidos no roadmap de scripting.

**Alterado**

- caffeine-website: planos desatualizados arquivados, guias do Doppio subagrupados, changelog refeito por ordem cronológica em todos os repositórios.

### Por lançar

Nada por agora.

## Histórico completo de commits

Todos os commits do ramo principal de cada repositório, exceto merges, do mais antigo para o mais recente (684 commits). Os merges de pull requests ficam de fora; as alterações deles são os commits listados.


### Abril de 2026 (69 commits)

- `2026-04-06` · caffeine · [`387aeaa`](https://github.com/devscafecommunity/caffeine/commit/387aeaac565ce604a451ebda2a6d72e089594f24) Initial commit
- `2026-04-06` · caffeine · [`53b9af6`](https://github.com/devscafecommunity/caffeine/commit/53b9af6e7a1bd196eebfeabfebc22b7a83dbca33) Create README.md
- `2026-04-06` · caffeine · [`8d2a6b1`](https://github.com/devscafecommunity/caffeine/commit/8d2a6b1f2371e03c89b997a3f601c6dd68d81c71) Update README.md
- `2026-04-06` · caffeine · [`dc6bac5`](https://github.com/devscafecommunity/caffeine/commit/dc6bac56f02d29999ef20e12a55495578d265430) Create dev\_manifesto.md
- `2026-04-06` · caffeine · [`629d4c1`](https://github.com/devscafecommunity/caffeine/commit/629d4c1b9dc8cf71363e3d7553449fee900deb64) Create roadmap.md
- `2026-04-06` · caffeine · [`ee8b146`](https://github.com/devscafecommunity/caffeine/commit/ee8b1462b70b3b5e92f47d67f120bffcebd9e1bb) Update README.md
- `2026-04-06` · caffeine · [`d8e8abe`](https://github.com/devscafecommunity/caffeine/commit/d8e8abeb6dfd3cebf4a1aed12dde32a714d9dad7) feat/major refactor
- `2026-04-06` · caffeine · [`020038d`](https://github.com/devscafecommunity/caffeine/commit/020038dd111b9a07be22665f7dd0deb7462469c6) Update README.md
- `2026-04-06` · caffeine · [`068c964`](https://github.com/devscafecommunity/caffeine/commit/068c964640a26257e67af9c573e4379fcebc0337) Rename MASTER.md to README.md
- `2026-04-06` · caffeine · [`5f34a2d`](https://github.com/devscafecommunity/caffeine/commit/5f34a2dd02d6aade6b290a574ae217fc5801a5ab) feat/major refactor
- `2026-04-06` · caffeine · [`d8e8d61`](https://github.com/devscafecommunity/caffeine/commit/d8e8d617c2cae13b8b09c7a7a317e42d0bc320f2) Update README.md
- `2026-04-06` · caffeine · [`06bdae7`](https://github.com/devscafecommunity/caffeine/commit/06bdae7f68d0c296e083c46630588d9e37370631) docs: convert ASCII diagrams to Mermaid in ROADMAP.md
- `2026-04-06` · caffeine · [`8d58880`](https://github.com/devscafecommunity/caffeine/commit/8d58880f3cb873442d4d87cecf0f5848140edfe4) feat/major refactor
- `2026-04-07` · caffeine · [`2b97375`](https://github.com/devscafecommunity/caffeine/commit/2b973752af2ba810df3eb816725397d211bcdf57) feat(core): add core types and platform definitions
- `2026-04-07` · caffeine · [`339cef7`](https://github.com/devscafecommunity/caffeine/commit/339cef758d7ca79a382ade7cdd6d548f58210969) feat(memory): add custom allocator system
- `2026-04-07` · caffeine · [`7ffde40`](https://github.com/devscafecommunity/caffeine/commit/7ffde405b1f598a0c040872df7015683ea7af879) feat(containers): add custom containers and math types
- `2026-04-07` · caffeine · [`79fa9c9`](https://github.com/devscafecommunity/caffeine/commit/79fa9c91678840bfcac7a5f4796906e8990d6494) feat(build): add main include header and CMake setup
- `2026-04-07` · caffeine · [`ede0f3e`](https://github.com/devscafecommunity/caffeine/commit/ede0f3eeef0097207ce6fd6d7ec888a0a6024c63) feat(tests): add test system design doc
- `2026-04-07` · caffeine · [`5fc9cf8`](https://github.com/devscafecommunity/caffeine/commit/5fc9cf8fb3d2673ca2ff8530377c4d00fb04a105) fix(ci): use correct std versions per compiler
- `2026-04-07` · caffeine · [`73cece3`](https://github.com/devscafecommunity/caffeine/commit/73cece34af3acdda548ce8422700b4b056e0505b) fix(ci): use integer std versions (20/17 instead of c++20/c++17)
- `2026-04-07` · caffeine · [`5c469a0`](https://github.com/devscafecommunity/caffeine/commit/5c469a0b777be4aa3017a6e9f922f56759c8cff2) fix(tests): replace MSVC-only /W4 flags with cross-platform equivalents
- `2026-04-07` · caffeine · [`2933910`](https://github.com/devscafecommunity/caffeine/commit/29339105124c819037099fe034030c36d4c13748) fix(tests): add Catch2 subdirectory to include path
- `2026-04-07` · caffeine · [`92cf593`](https://github.com/devscafecommunity/caffeine/commit/92cf5936850f50a945916725869180889ec66a7e) fix(containers): move HashMap constructor implementation out of class body
- `2026-04-07` · caffeine · [`adab94f`](https://github.com/devscafecommunity/caffeine/commit/adab94f74385bd76e5c823eddc886eb8ceb2a7b3) fix(tests): qualify all Math namespace functions to avoid ambiguity with std::
- `2026-04-07` · caffeine · [`ff95152`](https://github.com/devscafecommunity/caffeine/commit/ff951528f1609b45bfc4a9e8915b50178f8322e8) fix(tests): fix CF\_INLINE test - macro expands to keywords, not value
- `2026-04-07` · caffeine · [`cef1270`](https://github.com/devscafecommunity/caffeine/commit/cef1270204476f1ec5c7c086fc155b70b516695e) fix(tests): add CATCH\_CONFIG\_MAIN to provide main() function
- `2026-04-07` · caffeine · [`49cf0d0`](https://github.com/devscafecommunity/caffeine/commit/49cf0d0ffd525da1cc235e52b1d3a5b5c6f4d28b) fix(tests): remove benchmarks - Catch2 v2 doesn't support BENCHMARK
- `2026-04-07` · caffeine · [`11fd8d6`](https://github.com/devscafecommunity/caffeine/commit/11fd8d6695968254d7811e59e5ccea2bdce0fdae) fix(ci): fix executable paths - tests are in build/tests/
- `2026-04-07` · caffeine · [`c530caa`](https://github.com/devscafecommunity/caffeine/commit/c530caa91e93bd3f0c1e859a87b47e1de0b450f0) simplify(ci): minimal test workflow - build + run only
- `2026-04-07` · caffeine · [`70e8314`](https://github.com/devscafecommunity/caffeine/commit/70e8314fb2d901ca6c671ce67135006b6ae9823d) fix(ci): skip stress tests in CI - 1M allocations is too slow
- `2026-04-07` · caffeine · [`f78952f`](https://github.com/devscafecommunity/caffeine/commit/f78952f2d9275b98bf7730513075986f1f1f7bed) fix(containers): add null allocator checks to prevent segfault
- `2026-04-07` · caffeine · [`be79322`](https://github.com/devscafecommunity/caffeine/commit/be79322326fec1cdfa35138e00d457a9741ec23b) fix(containers): support Vector without allocator - use global new/delete
- `2026-04-07` · caffeine · [`8e6f522`](https://github.com/devscafecommunity/caffeine/commit/8e6f5227e0e8e7184a0a0cfe75903accbc4a4d8e) fix(tests): correct failing test assertions
- `2026-04-07` · caffeine · [`56b6975`](https://github.com/devscafecommunity/caffeine/commit/56b697588a1c8857e3d43522c0e1a5348d4351d9) docs(tests): add test summary with architecture principles
- `2026-04-07` · caffeine · [`3e27864`](https://github.com/devscafecommunity/caffeine/commit/3e278648ea26651093a78c8e12c2453f7dc8d6a5) docs: consolidate documentation into docs/ directory
- `2026-04-07` · caffeine · [`5c2f3fc`](https://github.com/devscafecommunity/caffeine/commit/5c2f3fcf56ea03fe6bdf041a2be78b6911f7224e) docs: add Phase 1 technical documentation with cross-references
- `2026-04-07` · caffeine · [`29e360d`](https://github.com/devscafecommunity/caffeine/commit/29e360dfb826a16fe43311320c24789e86e6ea57) docs: add Phase 1 detailed review document
- `2026-04-07` · caffeine · [`e4269f3`](https://github.com/devscafecommunity/caffeine/commit/e4269f38893c248db7ba7dc7f0d0b568493e3b5f) docs: move Phase1 review to docs/reviews/ and add stress test workflow
- `2026-04-07` · caffeine · [`f4ea9b6`](https://github.com/devscafecommunity/caffeine/commit/f4ea9b6abe1fce1e2972f0c1de57fa4657573772) Update docs/containers/vector.md
- `2026-04-07` · caffeine · [`fe41527`](https://github.com/devscafecommunity/caffeine/commit/fe415270c59dfcaf2c1fb1039a27b96a889e5214) Update docs/containers/vector.md
- `2026-04-07` · caffeine · [`b13753b`](https://github.com/devscafecommunity/caffeine/commit/b13753baccd314e9e93e5da0c010328c343b3b79) Apply suggestion from @Copilot
- `2026-04-07` · caffeine · [`a6fcaf9`](https://github.com/devscafecommunity/caffeine/commit/a6fcaf95556fb0ea14d7442f0e47d8666f204cfc) Apply suggestion from @Copilot
- `2026-04-08` · caffeine · [`62b6d0f`](https://github.com/devscafecommunity/caffeine/commit/62b6d0f9b055026d6d86a22177967bd7ededfdcc) docs: add 4.2 Caffeine Binary System (.caf) asset format section
- `2026-04-08` · caffeine · [`2dfdaee`](https://github.com/devscafecommunity/caffeine/commit/2dfdaee253e736f692ea71ad9e5f85a157d18dd7) Update README.md
- `2026-04-09` · caf-pack · [`a5c110a`](https://github.com/devscafecommunity/caf-pack/commit/a5c110a30b416f46ee3853d6db57d422f70bb6d5) Initial commit
- `2026-04-09` · caf-pack · [`03d6066`](https://github.com/devscafecommunity/caf-pack/commit/03d60663d1755d771adc74d143fe0bf143ccf494) Update README.md
- `2026-04-11` · caffeine · [`c80fb7f`](https://github.com/devscafecommunity/caffeine/commit/c80fb7f295765b5e3ed8b8880b9d0a97741ee590) feat/setup documentation guidelines for job system
- `2026-04-14` · caffeine · [`fea12c2`](https://github.com/devscafecommunity/caffeine/commit/fea12c26d62714f24d2b605aea09253049d63c7f) feat/setup guide docs
- `2026-04-14` · caffeine · [`6866ed3`](https://github.com/devscafecommunity/caffeine/commit/6866ed35250f1d01661b14f207c75af25a95aad4) feat(timer): implement high-resolution timer with RF2.1 microsecond precision
- `2026-04-14` · caffeine · [`eb4edae`](https://github.com/devscafecommunity/caffeine/commit/eb4edaee13487f504cad1a106a53757c0c32ff7d) feat(timer): port high-resolution timer from main branch
- `2026-04-14` · caffeine · [`6a17572`](https://github.com/devscafecommunity/caffeine/commit/6a1757211cfc19b530c5cb8216137b8a0751159c) feat(gameloop): implement fixed timestep game loop with accumulator pattern (RF2.7, RF2.8)
- `2026-04-14` · caffeine · [`467d7e5`](https://github.com/devscafecommunity/caffeine/commit/467d7e566650a74a5849049c762652268083e4a4) feat(input): implement action-based input system with remappable bindings (RF2.9)
- `2026-04-14` · caffeine · [`63f116e`](https://github.com/devscafecommunity/caffeine/commit/63f116ed37613bcb7495d4ed68dfdec2325a6e3f) feat/debug tools
- `2026-04-14` · caffeine · [`9630ee2`](https://github.com/devscafecommunity/caffeine/commit/9630ee20c732d86aad60f7b9ad5881cba52a08c0) build(rhi): integrate SDL3 dependency with find\_package and DLL auto-copy
- `2026-04-14` · caffeine · [`6e3bcb6`](https://github.com/devscafecommunity/caffeine/commit/6e3bcb64da7504c42c7ab3758e24c656cc91a09d) feat(rhi): implement RenderDevice and CommandBuffer abstraction over SDL\_GPU (RF3.1, RF3.2)
- `2026-04-14` · caffeine · [`fc2a10c`](https://github.com/devscafecommunity/caffeine/commit/fc2a10c4d0a3e67a9acda8a66629a7ed7dbfd13b) build(rhi): make SDL3 optional so CI builds without it
- `2026-04-14` · caffeine · [`7f34033`](https://github.com/devscafecommunity/caffeine/commit/7f34033f1a7ac6536cce204f0e0b708d5403943c) feat(threading): implement Job System with work-stealing thread pool (RF2.2-RF2.6)
- `2026-04-15` · caffeine · [`57c45b0`](https://github.com/devscafecommunity/caffeine/commit/57c45b011716880ea841eab09f583b001112cad5) docs: consolidate legacy plans/ into fase2-6 structure
- `2026-04-16` · caffeine · [`d0a8329`](https://github.com/devscafecommunity/caffeine/commit/d0a8329b4529d34361c46790023c0b73015ae4fd) Update README.md
- `2026-04-16` · caffeine · [`c7e3e1d`](https://github.com/devscafecommunity/caffeine/commit/c7e3e1da441f3c6af56c5920c3d0ceb9f2ef9940) docs(readme): update documentation structure with phase details and status
- `2026-04-24` · caffeine · [`283b483`](https://github.com/devscafecommunity/caffeine/commit/283b483c1c30a4b52c83082539b6a8a4d44cef73) feat: add Python build manager core
- `2026-04-24` · caffeine · [`c86b199`](https://github.com/devscafecommunity/caffeine/commit/c86b199cc081df8a7cdafe29cb0bebdaf146adfc) fix: correct build\_manager spec compliance (missing methods, return types, directories)
- `2026-04-24` · caffeine · [`ad2aa24`](https://github.com/devscafecommunity/caffeine/commit/ad2aa245b2c87b7296984f81be421317bd522e9f) feat: add Windows build script (.bat)
- `2026-04-24` · caffeine · [`e5347b0`](https://github.com/devscafecommunity/caffeine/commit/e5347b01ea060ff65a79df3b8bba30265f961a7b) feat: add Unix build script (.sh)
- `2026-04-24` · caffeine · [`e6e8873`](https://github.com/devscafecommunity/caffeine/commit/e6e8873a23146b6c5a63bc49a6eb23ac8497857a) docs: add scripts documentation
- `2026-04-24` · caffeine · [`72a8a84`](https://github.com/devscafecommunity/caffeine/commit/72a8a84debdd0bda926bd75444a93ed7f9d1a1e0) feat: add Fish shell build script (.fish)
- `2026-04-24` · caffeine · [`c22f359`](https://github.com/devscafecommunity/caffeine/commit/c22f359455d742a61cbbb917f920a058f189f7ca) feat: add binary management scripts
- `2026-04-24` · caffeine · [`1897f13`](https://github.com/devscafecommunity/caffeine/commit/1897f139724cc846a6d34570358db259f572cd24) feat: add version manager for binaries
- `2026-04-24` · caffeine · [`3406df0`](https://github.com/devscafecommunity/caffeine/commit/3406df0580c222d06a5385371a597a4a37846285) docs: add implementation summary for binary management scripts

### Maio de 2026 (286 commits)

- `2026-05-07` · caffeine · [`67ee38a`](https://github.com/devscafecommunity/caffeine/commit/67ee38ad259c2b739e57da2e03e0ded53d20145b) Task 14: Expose ECS Core in Caffeine.hpp public API
- `2026-05-07` · caffeine · [`6e9ba1b`](https://github.com/devscafecommunity/caffeine/commit/6e9ba1b8c9e9745a404819fc7bd97b724dc42e2b) Task 15: Add comprehensive ECS documentation and examples
- `2026-05-07` · caffeine · [`4761f52`](https://github.com/devscafecommunity/caffeine/commit/4761f52203bbaa63e9df3d2de0a1d8175fa77dff) Add ECS development artifacts and planning documents
- `2026-05-07` · caffeine · [`756de69`](https://github.com/devscafecommunity/caffeine/commit/756de6944570b48c8b04431ba72932aeaafcdb5d) Fix: Include \<functional\> in ComponentSet.hpp to enable std::hash specialization
- `2026-05-07` · caffeine · [`bec1364`](https://github.com/devscafecommunity/caffeine/commit/bec1364a6ea0b6afbec8c3fd3697fe92f6e92103) feat(io): implement .caf Caffeine Asset Format (Issue \#28)
- `2026-05-07` · caffeine · [`5900f39`](https://github.com/devscafecommunity/caffeine/commit/5900f3967aadf888f6cc600bddfc57c2905f76fc) fix(io): address validation findings from engineering requirements audit
- `2026-05-08` · caffeine · [`07ec865`](https://github.com/devscafecommunity/caffeine/commit/07ec8657bbcc493a0df0f966f0c139a65163c4ea) feat(events): implement EventBus with pub/sub, deferred dispatch, and thread-safe queue
- `2026-05-08` · caffeine · [`6143b62`](https://github.com/devscafecommunity/caffeine/commit/6143b62d8e40bf7727dc09992498be74d3561b50) docs: update events.md and caf-format.md to reflect implemented state
- `2026-05-08` · caffeine · [`ec86b12`](https://github.com/devscafecommunity/caffeine/commit/ec86b12e8fd5603be3dabd9370c5fd6b5dbda253) feat(assets): implement AssetManager with async/sync loading, cache, and hot-reload
- `2026-05-08` · caffeine · [`c787dcb`](https://github.com/devscafecommunity/caffeine/commit/c787dcbee9c77bf3a6abc6e70f8df9e2e411caf3) feat(render): implement Camera2D system (RF3.7)
- `2026-05-08` · caffeine · [`8f228ed`](https://github.com/devscafecommunity/caffeine/commit/8f228eddd42899ee9fd712a2b55e6c6e5ee957c4) feat(render): implement BatchRenderer and TextureAtlas (\#27)
- `2026-05-08` · caffeine · [`5835df2`](https://github.com/devscafecommunity/caffeine/commit/5835df23a5ce7a74d2c5ca3782ad46b980d454c8) feat(scene): implement SceneManager and SceneSerializer (RF4.5)
- `2026-05-08` · caffeine · [`33fbe84`](https://github.com/devscafecommunity/caffeine/commit/33fbe84c6bbea0331427c421d55e8c043b6764f2) fix(scene): remove Color static const members, fix GCC default arg error
- `2026-05-08` · caffeine · [`03fa4f3`](https://github.com/devscafecommunity/caffeine/commit/03fa4f3c08ebe2d633827b1784fbd450d194edbb) fix(scene): add explicit default ctor to TransitionConfig for GCC compat
- `2026-05-08` · caffeine · [`14acfd3`](https://github.com/devscafecommunity/caffeine/commit/14acfd33877483ba60a9a05efa5655f3deaba5ad) fix(scene): move TransitionType+TransitionConfig to namespace scope, fix GCC nested class error
- `2026-05-08` · caffeine · [`e858991`](https://github.com/devscafecommunity/caffeine/commit/e858991f376b4c80d3cab9235cd5c83284425d1d) feat(physics): implement Physics2D system (RF4.10)
- `2026-05-08` · caffeine · [`fb69c78`](https://github.com/devscafecommunity/caffeine/commit/fb69c781069e8bb96fed3ac21e0fb90da850b27f) fix(physics): qualify ComponentQuery as ECS::ComponentQuery for GCC
- `2026-05-08` · caffeine · [`c7da097`](https://github.com/devscafecommunity/caffeine/commit/c7da0973505c33f6ba76b4bc493c958d30301a45) fix(physics): use std::fabs/sqrt/floor/fmin/fmax for GCC compatibility
- `2026-05-08` · caffeine · [`645d402`](https://github.com/devscafecommunity/caffeine/commit/645d4025842cb5a026dbaab51dded8ab329be733) fix(physics): fix std::fabsf in test file for GCC
- `2026-05-08` · caffeine · [`6ddd514`](https://github.com/devscafecommunity/caffeine/commit/6ddd5144ce633ffef4e2c049f6577ae3454ff9a4) fix(physics): replace Entity::get\<T\>() with World::get\<T\>(entity) for GCC compat
- `2026-05-08` · caffeine · [`8c69ef4`](https://github.com/devscafecommunity/caffeine/commit/8c69ef49fab1f37498fcbea82986f4a419e4c3f2) fix(physics): fix layerMask test - set collider layerMask to exclude query layer
- `2026-05-08` · caffeine · [`90970b6`](https://github.com/devscafecommunity/caffeine/commit/90970b676db6f0e962d4b07b3c2c436b20c9e755) feat(ui): implement UI system — RF4.11
- `2026-05-08` · caffeine · [`412d36f`](https://github.com/devscafecommunity/caffeine/commit/412d36f771493d0f15987cf7d3dd45d3892e3a00) fix(ui): replace c\_str() with cStr() for FixedString GCC compat
- `2026-05-08` · caffeine · [`145fe34`](https://github.com/devscafecommunity/caffeine/commit/145fe34867c0c5fbd908f36ce6151f56d2078971) fix(ui): exclude Canvas from hitTest — layout roots are not interactive targets
- `2026-05-08` · caffeine · [`416cee1`](https://github.com/devscafecommunity/caffeine/commit/416cee1b141a601cd649047e85c35a8ee725d631) feat(audio): implement AudioSystem with SDL3 streaming and spatial 2D audio
- `2026-05-08` · caffeine · [`7dc9ae7`](https://github.com/devscafecommunity/caffeine/commit/7dc9ae7e2ee24034c4573152a19a883d2116d021) feat(animation): implement AnimationSystem with sprite state machine (RF4.9)
- `2026-05-08` · caffeine · [`30096cb`](https://github.com/devscafecommunity/caffeine/commit/30096cb650a822db7ca5470ecbd7d165de9487ba) feat(mesh): implement MeshLoader with OBJ parser and MeshSystem (RF5.2)
- `2026-05-08` · caffeine · [`68589d8`](https://github.com/devscafecommunity/caffeine/commit/68589d89c52d72cc8be137242a6ab6f63ff433ee) feat(editor): implement Dear ImGui integration with ProfilerWindow, ConsoleWindow, StatsOverlay (RF6.1, RF6.2)
- `2026-05-08` · caffeine · [`dbc1559`](https://github.com/devscafecommunity/caffeine/commit/dbc1559c8e92913a59fb1fe9a53468d810edcdbd) feat(pipeline): implement Asset Pipeline with TextureEncoder, AudioEncoder, MeshEncoder, AssetManifest (RF6.5)
- `2026-05-08` · caffeine · [`055f3bc`](https://github.com/devscafecommunity/caffeine/commit/055f3bc78d5fd9820a3787f6cabe29efb679fb29) fix(pipeline): fix AssetManifest load parsing multiple entries
- `2026-05-09` · caffeine · [`31e055a`](https://github.com/devscafecommunity/caffeine/commit/31e055a4f019230d0541c8d9d27b55612d3a38c4) fix(pipeline): fix AssetManifest load parsing of string fields (id, path, type)
- `2026-05-09` · caffeine · [`928cc4c`](https://github.com/devscafecommunity/caffeine/commit/928cc4c569589f3e9a1cc882a41db3dd1e6da119) fix(pipeline): remove orphaned brace from AssetManifest load
- `2026-05-09` · caffeine · [`bc46871`](https://github.com/devscafecommunity/caffeine/commit/bc468712f09ae1089708859d2199520f026771d0) feat(math): implement Quaternion with SLERP/NLERP, Euler, axis-angle (RF5.1)
- `2026-05-10` · caffeine · [`69bc719`](https://github.com/devscafecommunity/caffeine/commit/69bc7197f665891a7f2e88d5127c04a9820d2f0f) Update README.md
- `2026-05-10` · caffeine · [`5669b0f`](https://github.com/devscafecommunity/caffeine/commit/5669b0ff172c2ab4b9a1d2f0cecf85cd6206fb58) Update README.md
- `2026-05-10` · caffeine · [`6aa80de`](https://github.com/devscafecommunity/caffeine/commit/6aa80deb2ca39e2aa4ade417e7662e6a0e620af2) fix(tests): correct Quat toEuler pitch/yaw, FP comparisons, PoolAllocator assertions, CF\_ASSERT signal handling
- `2026-05-10` · caffeine · [`46af94d`](https://github.com/devscafecommunity/caffeine/commit/46af94d8d3954d0d29bc89b0104929beec85e9b5) feat(editor): implement EditorContext and NameComponent
- `2026-05-10` · caffeine · [`0be4783`](https://github.com/devscafecommunity/caffeine/commit/0be4783f95fc1fff6ef0c8ac298a7d8b13728824) feat(editor): implement Hierarchy, Inspector, Viewport, and AssetBrowser panels
- `2026-05-10` · caffeine · [`b0ee6a5`](https://github.com/devscafecommunity/caffeine/commit/b0ee6a508efc669a41cd69c465e36c6b6ad38416) feat(editor): implement SceneEditor orchestrator
- `2026-05-10` · caffeine · [`d0d272d`](https://github.com/devscafecommunity/caffeine/commit/d0d272da19c822caa38529b5f7a2034da9306885) feat(editor): integrate editor includes into Caffeine.hpp and mark RF6.3/RF6.4 complete
- `2026-05-10` · caffeine · [`c461c5c`](https://github.com/devscafecommunity/caffeine/commit/c461c5c0e0fe6369e013559a7d1169bc0d764eb2) feat(spatial): implement Octree with AABB3D, Frustum, and spatial queries
- `2026-05-10` · caffeine · [`ef1b64b`](https://github.com/devscafecommunity/caffeine/commit/ef1b64b12d725dfc23737e4451176342c098c441) feat(spatial): integrate Octree module into main engine header
- `2026-05-10` · caffeine · [`97fb937`](https://github.com/devscafecommunity/caffeine/commit/97fb937455494ea3dbfde01cd10530cdb5b84e85) docs(spatial): update spatial partitioning documentation for Octree module
- `2026-05-10` · caffeine · [`97af1c6`](https://github.com/devscafecommunity/caffeine/commit/97af1c6557699fd88423ee07f00534bfb51c1e37) feat(math): add Mat4::inverted() using cofactor expansion
- `2026-05-10` · caffeine · [`228162c`](https://github.com/devscafecommunity/caffeine/commit/228162cfdb80b780d9d83af8155d188e5259cfef) feat(camera3d): implement Camera3D with FPS, Orbital, Follow modes and frustum culling
- `2026-05-10` · caffeine · [`c556d52`](https://github.com/devscafecommunity/caffeine/commit/c556d52e8477a37905616b0c7646caddb47b78ba) test(camera3d): add 20+ test cases for Camera3D
- `2026-05-10` · caffeine · [`6de934c`](https://github.com/devscafecommunity/caffeine/commit/6de934cb23eb1336e4abd76335fd2efa1d594877) fix(camera3d): correct Mat4::inverted() transpose bug and Camera3D sync directions
- `2026-05-10` · caffeine · [`e305f90`](https://github.com/devscafecommunity/caffeine/commit/e305f909fb625d7b036ab060ca9558aca6ba147a) feat(skeletal-animation): implement Bone/Skeleton, keyframe interpolation, blend tree, and ECS system
- `2026-05-11` · caffeine · [`578605a`](https://github.com/devscafecommunity/caffeine/commit/578605aac31e49c29d074badb39a656fb710ae3d) feat(script): implement Lua scripting with sol2 and fix SIGSEGV from archetype mutation
- `2026-05-11` · caffeine · [`e32eb57`](https://github.com/devscafecommunity/caffeine/commit/e32eb57b5f90cf3a92c5f21d02acc3a66f1cb5c2) docs: remove old phase-based documentation structure
- `2026-05-11` · caffeine · [`70848a6`](https://github.com/devscafecommunity/caffeine/commit/70848a6276f8b3ed8e2ff11478e8c48c51f52847) docs: reorganize documentation into functional modules
- `2026-05-11` · caffeine · [`9ccda52`](https://github.com/devscafecommunity/caffeine/commit/9ccda5249b4d5decf3b7b4a1119f1bb6df39a9f4) docs: add Caffeine Studio IDE planning (M1-M4 milestones)
- `2026-05-11` · caffeine · [`cdf9b4f`](https://github.com/devscafecommunity/caffeine/commit/cdf9b4f3795a8b0d05d01e95227e4d9fe824bbb4) ci: add release workflow for v0.0.1-beta with core, ide, and bundle artifacts
- `2026-05-11` · caffeine · [`bf024d7`](https://github.com/devscafecommunity/caffeine/commit/bf024d7004c85906c465a42890d599a40a6c4d08) ci: fix release workflow - separate core/full builds to avoid ImGui API errors
- `2026-05-11` · caffeine · [`f78401f`](https://github.com/devscafecommunity/caffeine/commit/f78401fb4375fb651def4d2c72a8eebfd8228c40) feat(ide): add caffeine-studio executable and fix ImGui 1.91.9 API compatibility
- `2026-05-11` · caffeine · [`76c5db5`](https://github.com/devscafecommunity/caffeine/commit/76c5db52f88eab5f9328c69f8df0ae5d784d5e23) fix(ide): fix ImGui 1.91.9 API compat and AssetManager constructor
- `2026-05-11` · caffeine · [`1848649`](https://github.com/devscafecommunity/caffeine/commit/18486495445dacf40e9f0da1a19969a5981afbf8) fix(ide): change InspectorPanel HashMap key from ComponentID to u32
- `2026-05-14` · caffeine · [`5bb352b`](https://github.com/devscafecommunity/caffeine/commit/5bb352b0350430122e94b38d09872cabebfd33d9) docs(planning): add T0 - core/IDE decoupling into caffeine-engine and doppio
- `2026-05-14` · caffeine · [`1e4a782`](https://github.com/devscafecommunity/caffeine/commit/1e4a7827fda8d15911e4f3642766b9673055f8ea) refactor(build): split into caffeine-core library and doppio IDE executable (T0)
- `2026-05-14` · caffeine · [`d6f939f`](https://github.com/devscafecommunity/caffeine/commit/d6f939f38ced6d56f8f1fb455d7e2ac47eec8687) fix(tools): add missing \<cstring\> include in TextureEncoder.hpp
- `2026-05-14` · caffeine · [`881e136`](https://github.com/devscafecommunity/caffeine/commit/881e136fb16d72a5905058e21954592107084684) feat(editor): implement EditorContext with snapshot-based undo/redo
- `2026-05-14` · caffeine · [`7b425ed`](https://github.com/devscafecommunity/caffeine/commit/7b425ed21a49b5fedc37079b45fd517aef5d974a) feat(editor): implement dedicated HierarchyPanel with search, context menu, delete key
- `2026-05-14` · caffeine · [`806a30b`](https://github.com/devscafecommunity/caffeine/commit/806a30b80a702f76d7754344fc5a382e5fa48542) Fix build: add missing HierarchyPanel.hpp include in test\_editor.cpp
- `2026-05-14` · caffeine · [`7361406`](https://github.com/devscafecommunity/caffeine/commit/7361406189ca6ad81761cc0fc20fff43a62c66d9) refactor(editor): split SceneViewport into .hpp/.cpp with member-based design (RF6.4)
- `2026-05-14` · caffeine · [`e0e4bbe`](https://github.com/devscafecommunity/caffeine/commit/e0e4bbe1f7915f08c2e2edf066a89249ac4291fc) refactor(editor): split AssetBrowser into .hpp/.cpp with filesystem navigation (RF6.5)
- `2026-05-14` · caffeine · [`c27ae3e`](https://github.com/devscafecommunity/caffeine/commit/c27ae3e5bf0493b09c6972182267c5f704496b02) refactor(editor): split InspectorPanel into .hpp/.cpp with component drawers (RF6.3)
- `2026-05-14` · caffeine · [`c262926`](https://github.com/devscafecommunity/caffeine/commit/c26292624c284e430bb41ab970afdec4e6be1dfd) feat(editor): split SceneEditor into .hpp/.cpp with dockspace, menus, console, profiler (RF6.6)
- `2026-05-14` · caffeine · [`64f0f86`](https://github.com/devscafecommunity/caffeine/commit/64f0f8664d7941f9fed7e68e13e02fc76dcafeef) feat(editor): SceneSerializer with binary save/load + unsaved changes popup (RF6.7)
- `2026-05-14` · caffeine · [`ede11e9`](https://github.com/devscafecommunity/caffeine/commit/ede11e9856fcf33fb34cd1e1c9a8e582a382d0dd) docs: add Transform Gizmos design document
- `2026-05-14` · caffeine · [`2dc4298`](https://github.com/devscafecommunity/caffeine/commit/2dc42986053e8b7b3b469d61ca368ed1b3680b12) docs: add Transform Gizmos implementation plan
- `2026-05-14` · caffeine · [`671a48d`](https://github.com/devscafecommunity/caffeine/commit/671a48d4e1f84ba70e0cb9a82e80a498f57a7195) feat(editor): implement Transform Gizmos with translate/rotate/scale modes
- `2026-05-14` · caffeine · [`52ce138`](https://github.com/devscafecommunity/caffeine/commit/52ce1389bbe79231fad51d6fcdb884f900c952d9) fix: remove glm dependency, use Caffeine::Vec2/Vec3 instead
- `2026-05-15` · caffeine · [`0260fdf`](https://github.com/devscafecommunity/caffeine/commit/0260fdf24af8f0fb557f9c15c246fbc5b8e31b1e) feat(editor): DragDropSystem with AssetBrowser→Viewport and Inspector asset drops (RF6.2)
- `2026-05-15` · caffeine · [`227a87e`](https://github.com/devscafecommunity/caffeine/commit/227a87ecad3f1c6be2c322ca58b0c6da9a630e16) chore: retrigger CI
- `2026-05-15` · caffeine · [`4431659`](https://github.com/devscafecommunity/caffeine/commit/44316596aa4d595c306430f82ce798e00eb8b72a) docs: add Asset Pipeline design document
- `2026-05-15` · caffeine · [`dc842ae`](https://github.com/devscafecommunity/caffeine/commit/dc842aea515d25366a5869e5a3f71e6fcf8bc24d) feat(core): add native Windows FileWatcher (ReadDirectoryChangesW)
- `2026-05-15` · caffeine · [`36aa01d`](https://github.com/devscafecommunity/caffeine/commit/36aa01d618a241ae9afb8758bd74f3400d8134a2) feat(assets): add AssetPipeline with IAssetCompiler interface and manifest system
- `2026-05-15` · caffeine · [`d4be1cd`](https://github.com/devscafecommunity/caffeine/commit/d4be1cd3fb2007908873fbfe04b49c0393f38931) feat(assets): add TextureCompiler with stb\_image PNG/JPG to .caf conversion
- `2026-05-15` · caffeine · [`4b3c025`](https://github.com/devscafecommunity/caffeine/commit/4b3c025da07f6c20df31cca6f23e2e56d1feea36) fix(core): guard FileWatcher Windows API behind \_WIN32 for cross-platform build
- `2026-05-15` · caffeine · [`e095133`](https://github.com/devscafecommunity/caffeine/commit/e09513361d61a1d11a9ccf9e4813d59b490f531c) feat(assets): implement HotReloader for .caf asset hot-reloading
- `2026-05-15` · caffeine · [`03dd9f2`](https://github.com/devscafecommunity/caffeine/commit/03dd9f2b1bc3ff696707a3d557e360dc188fd0a1) docs: add HotReloader design document
- `2026-05-15` · caffeine · [`a9ed4b3`](https://github.com/devscafecommunity/caffeine/commit/a9ed4b3f7b8096878acd153eea43789ed633734d) feat(editor): implement ProjectManager for project lifecycle
- `2026-05-15` · caffeine · [`5aec7d4`](https://github.com/devscafecommunity/caffeine/commit/5aec7d41edc34f272c649784da558af93a38e1e3) fix: add missing \<algorithm\> include for std::find on GCC/Linux
- `2026-05-15` · caffeine · [`8292dc7`](https://github.com/devscafecommunity/caffeine/commit/8292dc7d9e300d85b9e592edd67be6c64631065b) feat(editor): implement AssetBrowser v2 with data/UI separation
- `2026-05-15` · caffeine · [`137e577`](https://github.com/devscafecommunity/caffeine/commit/137e5775a5b30a18052d00e384eace8e0f289a80) feat(editor): add SceneTabManager with data/UI layers
- `2026-05-15` · caffeine · [`7301491`](https://github.com/devscafecommunity/caffeine/commit/7301491e6ebe4f2f36776d356074b5dc3b6d5d53) feat(editor): integrate SceneTabManager into SceneEditor
- `2026-05-15` · caffeine · [`2aa4a9b`](https://github.com/devscafecommunity/caffeine/commit/2aa4a9b1d29994185806efb7cee72105613e379c) test(editor): add SceneTabManager tests
- `2026-05-15` · caffeine · [`466de9e`](https://github.com/devscafecommunity/caffeine/commit/466de9e5ea7fcdbc1c3b64809911ec08a2dfddb6) build: add caffeine-ui interface library and caffeine-combined executable targets
- `2026-05-15` · caffeine · [`a071c6d`](https://github.com/devscafecommunity/caffeine/commit/a071c6db76dbd9c4367f625ea03bd24ccfcd810c) fix(assets,audio): fix MeshLoader createBuffer signature and SDL3 audio device constant
- `2026-05-15` · caffeine · [`858c074`](https://github.com/devscafecommunity/caffeine/commit/858c07471531b21362c78c189c70efa3184fb8ea) fix(rhi): fix frame lifecycle — acquire swapchain in beginFrame, create real render pass in beginRenderPass
- `2026-05-15` · caffeine · [`88fbcc4`](https://github.com/devscafecommunity/caffeine/commit/88fbcc49ee703b376e17c9ca240efc4e022385d9) fix(editor): fix doppio startup crash — enable docking, guard null viewport texture, add imgui\_internal
- `2026-05-15` · caffeine · [`3a91665`](https://github.com/devscafecommunity/caffeine/commit/3a916653c9b1e9e74cdeb60b9fdd0b9680e516ba) feat(apps): add caffeine-combined app demonstrating core + ui integration
- `2026-05-15` · caffeine · [`30eff55`](https://github.com/devscafecommunity/caffeine/commit/30eff55411c70070833d9dc61d1e1e06c6aefd2c) feat(editor): add native Script Editor for .lua files
- `2026-05-15` · caffeine · [`737d0cd`](https://github.com/devscafecommunity/caffeine/commit/737d0cd7679d61b01e12dda3b4b54ac54d5b34df) fix(doppio): fix SceneViewport default Config + add ScriptEditorWindow to build
- `2026-05-15` · caffeine · [`b03e195`](https://github.com/devscafecommunity/caffeine/commit/b03e195bb425d60d3ca40e9ae118d201004b3d49) feat(script): add NativeScriptComponent for C++ scripts
- `2026-05-15` · caffeine · [`a00f557`](https://github.com/devscafecommunity/caffeine/commit/a00f557ba16eef91f854e01b0e2d916bce016a50) feat(script): complete sandboxing implementation
- `2026-05-15` · caffeine · [`ca8dbc1`](https://github.com/devscafecommunity/caffeine/commit/ca8dbc13bbd01c93f3f71a54015967f2166e8550) feat(script): add addTransform/addSprite aliases to match spec API
- `2026-05-15` · caffeine · [`0122d6b`](https://github.com/devscafecommunity/caffeine/commit/0122d6b12923ae963e46fb4917a875bad2c52c2a) feat(editor): add ScriptComponent to InspectorPanel
- `2026-05-16` · caffeine · [`fb3853e`](https://github.com/devscafecommunity/caffeine/commit/fb3853efa7fb80eb5a0ff22abe7a45c72a90f2cb) feat(graphics): add Particle System
- `2026-05-16` · caffeine · [`a0dfb46`](https://github.com/devscafecommunity/caffeine/commit/a0dfb4623ebab87903768d2e2833d5981fca7093) feat(editor): add Animation Timeline Editor panel
- `2026-05-16` · caffeine · [`a615c03`](https://github.com/devscafecommunity/caffeine/commit/a615c03a452550949854bb3e20e67226aa4708e9) feat(editor): add Tilemap Editor panel
- `2026-05-16` · caffeine · [`7e93ba4`](https://github.com/devscafecommunity/caffeine/commit/7e93ba47b432b91afd0c960072f2eb365f8f5610) feat(editor): add Command Palette
- `2026-05-16` · caffeine · [`55a6eda`](https://github.com/devscafecommunity/caffeine/commit/55a6edaf8f54a1948f56c1a2552ba93fe2e0d6d6) feat(editor): integrate new panels into SceneEditor
- `2026-05-16` · caffeine · [`5e090b1`](https://github.com/devscafecommunity/caffeine/commit/5e090b1e5b487fe97fcbd6bf440c5ecc547381ad) fix: suppress unused parameter warnings
- `2026-05-16` · caffeine · [`46f12b5`](https://github.com/devscafecommunity/caffeine/commit/46f12b5d1aafc0a6fb36408aa3e21b35dc076222) fix: resolve CI build warnings and test failures
- `2026-05-16` · caffeine · [`59f7db8`](https://github.com/devscafecommunity/caffeine/commit/59f7db844b0a8464f9afbda5a8da349b2dee1cdb) docs: add Material & Shader Editor design document
- `2026-05-16` · caffeine · [`4a292f8`](https://github.com/devscafecommunity/caffeine/commit/4a292f8bfb8678bca042ceb618cfc9be571f459d) feat(editor): add ShaderNode hierarchy with code generation
- `2026-05-16` · caffeine · [`9b58e63`](https://github.com/devscafecommunity/caffeine/commit/9b58e636c96e8c6c9784fa32a8aa49d5c5dac16b) feat(editor): add ShaderGraph with GLSL compilation
- `2026-05-16` · caffeine · [`458804b`](https://github.com/devscafecommunity/caffeine/commit/458804bc9681b7663d270e9c496d06bbb312607b) feat(editor): add Material Editor panel with ImNodes graph
- `2026-05-16` · caffeine · [`380282a`](https://github.com/devscafecommunity/caffeine/commit/380282a309fb1a9743d2adccf6d5f7817643a7d6) feat(editor): add PreviewRenderer with ImGui fallback
- `2026-05-16` · caffeine · [`b108fcf`](https://github.com/devscafecommunity/caffeine/commit/b108fcfa627c9d84ef95c8b02cd24eeee2f3b2de) feat(editor): add edge case handling for node deletion and empty graph
- `2026-05-16` · caffeine · [`00e2dce`](https://github.com/devscafecommunity/caffeine/commit/00e2dce2c4909e8f8db280d730c6cdcd6f13a775) docs: add implementation plan, remove fmt dependency from shader files
- `2026-05-16` · caffeine · [`8ae3c74`](https://github.com/devscafecommunity/caffeine/commit/8ae3c743fb8bec3e70069d489428f3266b592196) feat(editor): add Audio Preview & Spatial Placement (\#121)
- `2026-05-16` · caffeine · [`7fbca5d`](https://github.com/devscafecommunity/caffeine/commit/7fbca5d2c714d6908b2eafdfba816495a1f4f31e) fix(editor): add ImNodes CreateContext and fix query ordering to prevent MaterialEditorPanel crash
- `2026-05-16` · caffeine · [`8400763`](https://github.com/devscafecommunity/caffeine/commit/8400763a3ac813461b936bf736c59276c110a165) test: add E2E testing infrastructure with imgui\_test\_engine and DoppioTest
- `2026-05-16` · caffeine · [`81855ed`](https://github.com/devscafecommunity/caffeine/commit/81855ed1b3efcc65c5b1219b8d9b1b839c8fa56a) docs: complete frontend audit - implement drawRigidBody2D, document unfinished stubs
- `2026-05-16` · caffeine · [`477d959`](https://github.com/devscafecommunity/caffeine/commit/477d9590c9ab90c797c00e7f82943a6336d9951c) feat: add universal build script for easy project compilation
- `2026-05-16` · caffeine · [`d65b19b`](https://github.com/devscafecommunity/caffeine/commit/d65b19b5e354d07531c8a3f55549d50b6d932661) docs: add BuildSystem Integration design document
- `2026-05-16` · caffeine · [`80d5611`](https://github.com/devscafecommunity/caffeine/commit/80d5611a1437f4ba628d57afcb32afd17e4ec2e8) feat: implement BuildSystem integration with 7-stage pipeline, BuildDialog UI, and AssetCooker stubs
- `2026-05-16` · caffeine · [`81e8245`](https://github.com/devscafecommunity/caffeine/commit/81e82450a117b6765ae03c75533f37c293b84f33) fix: add imgui\_test\_engine sources to doppio executable linking
- `2026-05-16` · caffeine · [`0bf8067`](https://github.com/devscafecommunity/caffeine/commit/0bf8067d55d4d985ae8b89bcc4a580745eeabd6d) feat: implement ProjectStartupDialog - critical project startup workflow
- `2026-05-16` · caffeine · [`c1c7d67`](https://github.com/devscafecommunity/caffeine/commit/c1c7d67e0040ee0fda322c3cf33bf704ec67a193) feat: add drag-drop support to ScriptEditorWindow - drag .lua files from Asset Browser
- `2026-05-16` · caffeine · [`0413395`](https://github.com/devscafecommunity/caffeine/commit/0413395fe7c7d0b5983cebbfbf363f4afb45b971) feat: add drag-drop support to AudioPreviewPanel - drag .wav/.ogg files from Asset Browser
- `2026-05-16` · caffeine · [`60d5957`](https://github.com/devscafecommunity/caffeine/commit/60d595792bc93676e74057749367ccb9f57c8b1d) feat: implement AnimationTimeline playback with delta time - add frame timing and advance animations during render
- `2026-05-16` · caffeine · [`238637f`](https://github.com/devscafecommunity/caffeine/commit/238637f74fcf3e0885255c2bf380a011264925c1) feat: implement TilemapEditor visual grid canvas with tile painting and tools - adds interactive grid display with brush, bucket, eraser, and picker tools
- `2026-05-16` · caffeine · [`e118639`](https://github.com/devscafecommunity/caffeine/commit/e11863935407c6a3b99305315b260187993a9e8c) fix: use BeginPopupModal for ProjectStartupDialog to ensure proper rendering
- `2026-05-16` · caffeine · [`d4e48d7`](https://github.com/devscafecommunity/caffeine/commit/d4e48d71f4f80b6608a4d1f3c8a5219f81d5aa23) Fix ProjectStartupDialog: switch from modal popup to regular window, simplify UI
- `2026-05-16` · caffeine · [`a135349`](https://github.com/devscafecommunity/caffeine/commit/a135349e61ccb5518224f34b5148212d7957d434) Fix: ProjectStartupDialog ImGui rendering
- `2026-05-16` · caffeine · [`4cb2f45`](https://github.com/devscafecommunity/caffeine/commit/4cb2f45464cebaa48a19fb06f21f4d5c4532183c) docs: add ProjectStartupDialog tabs design specification
- `2026-05-16` · caffeine · [`a4aef38`](https://github.com/devscafecommunity/caffeine/commit/a4aef3816a60f9754924a81d87a008f54c4a6572) docs: add ProjectStartupDialog tabs implementation plan
- `2026-05-16` · caffeine · [`6ef22e6`](https://github.com/devscafecommunity/caffeine/commit/6ef22e6a29a7d2507654576932cca320d91557e8) feat: add toast notification data structure to ProjectStartupDialog
- `2026-05-16` · caffeine · [`946af26`](https://github.com/devscafecommunity/caffeine/commit/946af262e29d74356ea9f3e2f38c068bb42556cc) feat: implement toast notification methods (showToast, updateToasts)
- `2026-05-16` · caffeine · [`af1a708`](https://github.com/devscafecommunity/caffeine/commit/af1a70840ca48b52dc54cb5aeb6a2c31343b669b) feat: implement toast notification rendering with ImGui
- `2026-05-16` · caffeine · [`fa5b334`](https://github.com/devscafecommunity/caffeine/commit/fa5b3343f77c534d73db58dcbd8c9ba6050ea746) feat: refactor render() into tab-based architecture with BeginTabBar
- `2026-05-16` · caffeine · [`6e7b7f9`](https://github.com/devscafecommunity/caffeine/commit/6e7b7f9809c06e915df423fca726b849775c5e28) feat: add recent projects state variables to ProjectStartupDialog
- `2026-05-16` · caffeine · [`690affe`](https://github.com/devscafecommunity/caffeine/commit/690affe17a4fa3b06290230d1eed59108fd64df1) feat: implement Open Recent tab with search filtering
- `2026-05-16` · caffeine · [`4f1031f`](https://github.com/devscafecommunity/caffeine/commit/4f1031f4ca2eef72c489f35cfbec3715e425aea4) feat: implement Browse Projects tab with results list
- `2026-05-16` · caffeine · [`27177fc`](https://github.com/devscafecommunity/caffeine/commit/27177fc04b600e88e50905077e0bada0c53b42e9) feat: implement file picker for project creation and browsing
- `2026-05-16` · caffeine · [`ba207d4`](https://github.com/devscafecommunity/caffeine/commit/ba207d4943330a92a009938e1570bfc673e0bf2e) fix: prevent state pollution between multiple file pickers
- `2026-05-16` · caffeine · [`6096d96`](https://github.com/devscafecommunity/caffeine/commit/6096d96153c9d851519a0f5f40fa340457b2d857) fix: file picker state management and integration
- `2026-05-16` · caffeine · [`67e85c5`](https://github.com/devscafecommunity/caffeine/commit/67e85c5f20de447506178a70b54e8ef713569258) fix: prevent file picker from re-opening after cancellation
- `2026-05-16` · caffeine · [`ec1a61b`](https://github.com/devscafecommunity/caffeine/commit/ec1a61b6a894eec556cf57ea197e34d45d35ba78) fix: call ImGui::End() regardless of Begin() return value
- `2026-05-16` · caffeine · [`feea0ee`](https://github.com/devscafecommunity/caffeine/commit/feea0ee868c8fc832f8078c486c86516dc01adc4) fix: ImGui ID conflicts in Open Recent and Browse tabs
- `2026-05-16` · caffeine · [`107ed2c`](https://github.com/devscafecommunity/caffeine/commit/107ed2cb63dfce33d3a367007eab3a141db6a13c) fix: close ProjectStartupDialog when project is selected
- `2026-05-16` · caffeine · [`adf49c4`](https://github.com/devscafecommunity/caffeine/commit/adf49c4b4d3fe5c8df40738aecb10a7ff937e47a) docs: add comprehensive session summary for ProjectStartupDialog implementation
- `2026-05-17` · caffeine · [`23d3f57`](https://github.com/devscafecommunity/caffeine/commit/23d3f57ab711ec9e52b7580a0f5a4704f9af83a9) chore: add .worktrees/ to gitignore
- `2026-05-17` · caf-pack · [`198b551`](https://github.com/devscafecommunity/caf-pack/commit/198b551d37b2b23fb2f2b91bf5d654b4c4f9d9ab) feat: implement complete caf-pack asset packer with unified ecosystem integration
- `2026-05-17` · caf-pack · [`8c3d23a`](https://github.com/devscafecommunity/caf-pack/commit/8c3d23a0039c2cadf0985b5c6b4bf9cb456ef2c9) feat: add CafTypes.hpp header with CAF/CAP binary format specifications
- `2026-05-17` · caffeine · [`fc6094d`](https://github.com/devscafecommunity/caffeine/commit/fc6094d30c4cc7c85d5f0775a33bf3d4eb40b5ba) docs: add three-phase design for doppio editor integration + phase 2-3 features
- `2026-05-17` · caffeine · [`45db648`](https://github.com/devscafecommunity/caffeine/commit/45db648f0cefc3109950e3b421098a2c81c5ff33) docs: add detailed three-phase implementation plan with bite-sized tasks
- `2026-05-17` · caffeine · [`fc4c941`](https://github.com/devscafecommunity/caffeine/commit/fc4c941f2299dc6f50e5eb1ecb26011915b84308) feat: add CAP file browsing mode to Asset Browser
- `2026-05-17` · caffeine · [`9abec52`](https://github.com/devscafecommunity/caffeine/commit/9abec527ad758a05bb71796718bd06ce9f78f919) feat: add audio waveform generator for Asset Browser previews
- `2026-05-17` · caffeine · [`715a95c`](https://github.com/devscafecommunity/caffeine/commit/715a95c2ac6af8dabd439cd448481aa6cff36828) feat: add drag-drop auto-pack import to Asset Browser
- `2026-05-17` · caffeine · [`b2e2108`](https://github.com/devscafecommunity/caffeine/commit/b2e210807cf991ad9eeaf15d3cf1a3f07c9bbb54) feat: add placeholder for game.cap auto-load on project open
- `2026-05-17` · caffeine · [`5c2187b`](https://github.com/devscafecommunity/caffeine/commit/5c2187bbcaa05743c0ca748685f815d14ed6f92b) feat: add Phase 1 integration tests with Catch2
- `2026-05-17` · caf-pack · [`02590bd`](https://github.com/devscafecommunity/caf-pack/commit/02590bd47bb9dbe06e3e3879c6a3fdb0b2776a12) feat: add mesh processor for OBJ to CAF conversion
- `2026-05-17` · caffeine · [`bb5135d`](https://github.com/devscafecommunity/caffeine/commit/bb5135db743d617294dd747d2ff3688eac10525b) chore: update caf-pack submodule reference (Task 2.1: Mesh Processor)
- `2026-05-17` · caf-pack · [`8e2d7d5`](https://github.com/devscafecommunity/caf-pack/commit/8e2d7d5477332be9ee3caf77f275bb9ac2e29cb6) feat: add zstd compression support to caf-pack
- `2026-05-17` · caffeine · [`7ed1c73`](https://github.com/devscafecommunity/caffeine/commit/7ed1c7316deeaddfdf851df9bdfaf5704ac246bf) chore: update caf-pack submodule reference (Task 2.2: Compression)
- `2026-05-17` · caf-pack · [`6cba6c7`](https://github.com/devscafecommunity/caf-pack/commit/6cba6c75f323d80c7ed7cfffc4675e77230997ff) Task 2.3: Integrate Asset ID Header Generator with caf-pack CLI
- `2026-05-17` · caffeine · [`24a517c`](https://github.com/devscafecommunity/caffeine/commit/24a517c5798a355bc83eb6b7319ee52b58938d14) Submodule: Update caf-pack to include Task 2.3 (Asset ID Header Generator)
- `2026-05-17` · caffeine · [`4ad5118`](https://github.com/devscafecommunity/caffeine/commit/4ad511836215cc3d65535584f05272d8e63ad11c) Task 3.1: Implement async asset loading infrastructure
- `2026-05-17` · caffeine · [`33ec08d`](https://github.com/devscafecommunity/caffeine/commit/33ec08dd73918c2a3647c1238055d7b32a359be5) Task 3.2: Document complete ecosystem workflow
- `2026-05-17` · caffeine · [`0c7f14d`](https://github.com/devscafecommunity/caffeine/commit/0c7f14d5b8ef06c20f345f3c43cd83200dc46cdb) Task 3.3: Add Phase 2 & 3 verification tests
- `2026-05-17` · caffeine · [`9103dc0`](https://github.com/devscafecommunity/caffeine/commit/9103dc0971b27cac19be87c6e3c31a593b0dc103) fix: add missing CapLoader and AudioWaveformRenderer to DoppioTest
- `2026-05-17` · caf-pack · [`89759d2`](https://github.com/devscafecommunity/caf-pack/commit/89759d2de2f7774ad0de9031ec9b6fd5550209d2) fix: use FNV-1a hash instead of MurmurHash3 per spec
- `2026-05-17` · caffeine · [`2a5de94`](https://github.com/devscafecommunity/caffeine/commit/2a5de9418826abfc7bd10f1cd3a5a532ec722de1) fix: update caf-pack submodule to use FNV-1a per specification
- `2026-05-17` · caffeine · [`4596a2d`](https://github.com/devscafecommunity/caffeine/commit/4596a2d3f60ce756928d3d0c86681cc2fe0177ac) feat: add grid rendering to Scene Viewport
- `2026-05-17` · caffeine · [`d5fb975`](https://github.com/devscafecommunity/caffeine/commit/d5fb9758ba7731a141afe68bfb4abe62ad066751) feat: add Camera2D and Camera3D components
- `2026-05-17` · caffeine · [`45b9d6b`](https://github.com/devscafecommunity/caffeine/commit/45b9d6bf71c2403f7656a09ed1aacb11305f56aa) feat: add Light components (Directional, Point, Spot)
- `2026-05-17` · caffeine · [`c5f5bd0`](https://github.com/devscafecommunity/caffeine/commit/c5f5bd0b833e2ef174ce7be4ab685cdc631f193a) feat: add MeshRenderer components
- `2026-05-17` · caffeine · [`770c4a0`](https://github.com/devscafecommunity/caffeine/commit/770c4a0edb1c97137899d4d56920de3e92bc131f) feat: add entity type selector UI to Hierarchy Panel
- `2026-05-17` · caffeine · [`99152ef`](https://github.com/devscafecommunity/caffeine/commit/99152ef9cc0dd3410da08c0c89872091780196fa) fix: rename ECS components to avoid namespace collisions
- `2026-05-18` · caffeine · [`6eaad41`](https://github.com/devscafecommunity/caffeine/commit/6eaad41362feb32fd91723745a7cd3c0b7bb96c1) Fix namespace collision and build errors - remove using namespace Caffeine from editor headers
- `2026-05-18` · caffeine · [`fa7b949`](https://github.com/devscafecommunity/caffeine/commit/fa7b949d81b6e454386921ffa0c82c2407adabf3) Fix caf-pack subdirectory reference in CMakeLists.txt
- `2026-05-18` · caffeine · [`0ccdfb8`](https://github.com/devscafecommunity/caffeine/commit/0ccdfb8d63d9c140999d6783f66ed77f2bc65ff5) fix: make caf-pack submodule optional in CMake build
- `2026-05-18` · caffeine · [`57bd09d`](https://github.com/devscafecommunity/caffeine/commit/57bd09d6cd76e0fe7fee290241a56dc503b12dc5) fix: make editor dependencies optional for headless build
- `2026-05-18` · caffeine · [`88d768a`](https://github.com/devscafecommunity/caffeine/commit/88d768a237488fc0d5e15d9ec082c6cb31433376) fix: wrap caf-pack dependencies in AssetBrowser and disable tests
- `2026-05-18` · caffeine · [`e097e67`](https://github.com/devscafecommunity/caffeine/commit/e097e6777ce6582d1334fdb84f7ac792b858f9d3) fix: resolve ProjectStartupDialog linker errors in doppio
- `2026-05-18` · caffeine · [`2767410`](https://github.com/devscafecommunity/caffeine/commit/27674100296b3212cca708e33c7d8276b2c187ec) fix: enable FilePicker on Windows for Browse and Recent tabs
- `2026-05-18` · caffeine · [`40a575b`](https://github.com/devscafecommunity/caffeine/commit/40a575b71f29c7f64ac1eacfc6339254ef6cc254) feat: apply cleaner default layout profile on IDE startup
- `2026-05-18` · caffeine · [`05ef449`](https://github.com/devscafecommunity/caffeine/commit/05ef4496eea38e6c7c2258e1f472afb78e02bcfd) fix: increase FilePicker window size to reduce scrolling
- `2026-05-18` · caffeine · [`417a0d4`](https://github.com/devscafecommunity/caffeine/commit/417a0d4785edafa8388ef793dbebd188b4b513eb) feat: enable Lua scripting by default for editor build
- `2026-05-18` · caffeine · [`ac7125a`](https://github.com/devscafecommunity/caffeine/commit/ac7125adecf0fafd2dfcb3716b31828c21257fd0) feat(editor): add play mode state and system members to SceneEditor
- `2026-05-18` · caffeine · [`d30b98d`](https://github.com/devscafecommunity/caffeine/commit/d30b98da6b5f77da0a1fb10978e002ebbf57b9b8) feat(editor): implement play/pause/stop mode with entity snapshot and system ticking
- `2026-05-18` · caffeine · [`dd6e12f`](https://github.com/devscafecommunity/caffeine/commit/dd6e12f6bf086e46c74dd2ea287619c48b141fd7) feat(editor): add physics collider debug overlay to scene viewport
- `2026-05-18` · caffeine · [`ae5161d`](https://github.com/devscafecommunity/caffeine/commit/ae5161d55b710658eb423629c200df38e77c6627) feat(editor): add script component inspector drawer with path and load button
- `2026-05-18` · caffeine · [`1f47794`](https://github.com/devscafecommunity/caffeine/commit/1f477948b5dddddb89ed4fa9993122c40f815968) feat(editor): add tileset asset loading with texture-based tile palette
- `2026-05-18` · caffeine · [`59929fa`](https://github.com/devscafecommunity/caffeine/commit/59929faf7df78bfccc86c289662cbca3d9fbda62) feat(editor): wire tileset load command into command palette
- `2026-05-18` · caffeine · [`5f33437`](https://github.com/devscafecommunity/caffeine/commit/5f3343744d0588dcedff74d87dc6211057859254) feat(editor): add Collider2D, Velocity2D and Health inspector drawers
- `2026-05-18` · caffeine · [`52ab107`](https://github.com/devscafecommunity/caffeine/commit/52ab107dd4ee67e09dcac9bce16ff5890b5ebb7d) fix(editor): sync recent projects list from ProjectManager on every render
- `2026-05-18` · caffeine · [`b0ddf27`](https://github.com/devscafecommunity/caffeine/commit/b0ddf272d4527e666e7411a2cfc3f8bfb103d9cc) feat: multi-select, copy/paste/duplicate, physics debug toggle, snap to grid, undo coverage, settings apply
- `2026-05-18` · caffeine · [`71ccdf6`](https://github.com/devscafecommunity/caffeine/commit/71ccdf6e27f302e7f49077cd13d9164bcff25f69) feat: add GameObject primitives, UI components, and UISystem integration
- `2026-05-18` · caffeine · [`3cd1d10`](https://github.com/devscafecommunity/caffeine/commit/3cd1d10ebc85ee8121ad3bd849caae1565845079) docs: add Inspector 2.0 implementation plan
- `2026-05-18` · caffeine · [`092717e`](https://github.com/devscafecommunity/caffeine/commit/092717ec13e0cccb6bd73eabafec68a607954239) feat(ecs): add Transform component and DisabledTag
- `2026-05-18` · caffeine · [`0bdef6d`](https://github.com/devscafecommunity/caffeine/commit/0bdef6d00f367665bbe6ae1c2174f30597377aa8) feat(editor): add InspectorWidgets helper library
- `2026-05-18` · caffeine · [`71eef32`](https://github.com/devscafecommunity/caffeine/commit/71eef326336fc5a1ec71e2625e22f92b49dab476) feat(editor): add ComponentRegistry with all component entries
- `2026-05-18` · caffeine · [`7b4148c`](https://github.com/devscafecommunity/caffeine/commit/7b4148c62043541c20af208f168fc39c7e425c0a) feat(inspector): unified Transform drawer and ComponentHeader lifecycle
- `2026-05-18` · caffeine · [`79fea16`](https://github.com/devscafecommunity/caffeine/commit/79fea16c4cad39e8ef8b2e557ee146cddeb071d3) feat(inspector): asset picker fields for Sprite, AudioSource, MeshFilter
- `2026-05-18` · caffeine · [`8d97efe`](https://github.com/devscafecommunity/caffeine/commit/8d97efe3c2c68a1033839f794b7c6205015d09f6) feat(inspector): searchable Add Component menu via ComponentRegistry
- `2026-05-18` · caffeine · [`9790e25`](https://github.com/devscafecommunity/caffeine/commit/9790e253fb853f02d81b2d6caa70864f68b01e5c) feat(hierarchy): new entities created with Transform component
- `2026-05-19` · caffeine · [`70c0a23`](https://github.com/devscafecommunity/caffeine/commit/70c0a23e559de0cb81fc273cb5c7852977e1354d) fix: 4 editor bugs - transform sync, gizmo, component popup, tab flickering
- `2026-05-19` · caffeine · [`de326a0`](https://github.com/devscafecommunity/caffeine/commit/de326a0682e24febc87371b14d67477907378a04) feat: dual script system - Lua and C++ scripts
- `2026-05-19` · caffeine · [`60f61e2`](https://github.com/devscafecommunity/caffeine/commit/60f61e2662d453b30356a840170464617d60d675) refactor: move game scripts from scripts/ to assets/scripts/
- `2026-05-19` · caffeine · [`3191715`](https://github.com/devscafecommunity/caffeine/commit/31917150186a7a13862c5ff0175af820d806dbeb) feat(editor): move play/pause/stop buttons into main menu bar
- `2026-05-19` · caffeine · [`b03e83f`](https://github.com/devscafecommunity/caffeine/commit/b03e83fdbe39463fb5eaa58838b2c466b87b24b0) fix(editor): add missing Position2D constraint in enterPlayMode query to prevent segfault
- `2026-05-19` · caffeine · [`2e4979c`](https://github.com/devscafecommunity/caffeine/commit/2e4979cf03a711dedd6ba7595ac411654bd86440) feat(editor): empty entities now include Transform/Position2D/Rotation/Scale2D by default
- `2026-05-19` · caffeine · [`d4101f3`](https://github.com/devscafecommunity/caffeine/commit/d4101f3cd5693416eab3f51625ab1fbb1e9df564) feat(viewport): draw diamond marker for empty entities with Position2D but no Sprite
- `2026-05-19` · caffeine · [`59434b2`](https://github.com/devscafecommunity/caffeine/commit/59434b202e3bc7ef24d21473d389568802b7770c) fix(editor): add Transform/Position2D to entities created via toolbar + button
- `2026-05-19` · caffeine · [`d035dac`](https://github.com/devscafecommunity/caffeine/commit/d035dac4528049420d609b5b55b0533e719c7feb) feat(editor): collider debug color per-collider + ColorEdit4 in inspector
- `2026-05-19` · caffeine · [`800b1aa`](https://github.com/devscafecommunity/caffeine/commit/800b1aacaa17a6736a10b1285b1bd38bea7e6adc) fix(physics): remove Collider2D dependency from integrate/sleep; auto-add Velocity2D with RigidBody2D
- `2026-05-19` · caffeine · [`454fef1`](https://github.com/devscafecommunity/caffeine/commit/454fef128b405d5978ccd3a2960a82b8c9e2341d) fix(collider): world-unit sizes — default 1x1, drag step 0.01 so colliders appear at correct scale
- `2026-05-19` · caffeine · [`cdc2ad4`](https://github.com/devscafecommunity/caffeine/commit/cdc2ad48f80ec27ca97dbf97abe6209c06320468) fix(physics): correct gravity (-9.81 not \*60), disable sleep under gravity, lower sleep threshold to 0.05
- `2026-05-19` · caffeine · [`b781a2f`](https://github.com/devscafecommunity/caffeine/commit/b781a2f2f9b98b8186b4443f0d13be3511eb5006) fix(collider): default size 1x1 radius 0.5 in ComponentRegistry (was hardcoded 64x64)
- `2026-05-19` · caffeine · [`1d88045`](https://github.com/devscafecommunity/caffeine/commit/1d8804584bc5a491dc8a269c33f763f130890316) feat(editor): Camera Preview dock panel — shows scene from camera POV, No Cameras detected fallback
- `2026-05-19` · caffeine · [`1563e7a`](https://github.com/devscafecommunity/caffeine/commit/1563e7ac042d091d58d6b2a53a750bd8fbe33355) chore: remove stale example script files
- `2026-05-20` · caffeine · [`ad87924`](https://github.com/devscafecommunity/caffeine/commit/ad879241bc60c4b106e2b411a5c3160e654df2b1) feat(editor): Camera2D auto-adds Position2D; draw camera frustum in scene viewport
- `2026-05-20` · caffeine · [`ce447ae`](https://github.com/devscafecommunity/caffeine/commit/ce447aeddced7af22acc9497aff806ed25e38794) feat(ecs): unify Transform component, remove Position2D/Rotation/Scale2D
- `2026-05-20` · caffeine · [`5b6e004`](https://github.com/devscafecommunity/caffeine/commit/5b6e00488ad45e6cf23f71acedd1979554372547) feat(editor): add ViewMode + camera orbit state to EditorContext
- `2026-05-20` · caffeine · [`1005469`](https://github.com/devscafecommunity/caffeine/commit/10054698d66a1e524b4bba76cd90e61d52180553) feat(viewport): 3D/2D/Iso modes, XYZ gizmos, orbit camera, 3D grid
- `2026-05-20` · caffeine · [`08b802a`](https://github.com/devscafecommunity/caffeine/commit/08b802ae4566d83fc6e43e80f68e46b9205c1a67) fix(viewport): infinite grid, 3D pan, projected gizmo axes
- `2026-05-20` · caffeine · [`654a565`](https://github.com/devscafecommunity/caffeine/commit/654a5651d3744a01ada2de9aa046152ef939883e) fix(viewport): extend grid to horizon, normalize gizmo axis lengths
- `2026-05-20` · caffeine · [`2269540`](https://github.com/devscafecommunity/caffeine/commit/2269540c51ba14327b002468902ca3d59fb279e7) fix(viewport): depth-clip grid, arrow key navigation, revert middle mouse
- `2026-05-20` · caffeine · [`874e3e2`](https://github.com/devscafecommunity/caffeine/commit/874e3e289ab614d49c3c5eea41db5ce5d050714d) fix(viewport): arrow key ux, grid quadrant, gizmo Z fallback, nav widget label
- `2026-05-20` · caffeine · [`1467b5c`](https://github.com/devscafecommunity/caffeine/commit/1467b5c8f82c5afbb42ee24fbc41160ee92ef613) fix(viewport): near-plane clip grid lines instead of skipping
- `2026-05-20` · caffeine · [`2897f47`](https://github.com/devscafecommunity/caffeine/commit/2897f473a57698734319e8ba66f3a7b7a72a3cda) fix(viewport): camera-oriented mini gizmo, gizmo Z/Y overlap guard, arrow key directions
- `2026-05-20` · caffeine · [`13d241a`](https://github.com/devscafecommunity/caffeine/commit/13d241a5354710e0029de53a03516177bd394122) docs: add formal LaTeX specification for Caffeine Engine internals
- `2026-05-20` · caffeine · [`d478a11`](https://github.com/devscafecommunity/caffeine/commit/d478a11fe6ed18f379179c7a228c27f87e90d376) refactor(docs): split caffeine-internals into folder structure with sub-files
- `2026-05-20` · caffeine · [`2745396`](https://github.com/devscafecommunity/caffeine/commit/2745396538cc11d5a422f4dddc9a83ceaf9cbd86) fix(docs): prevent orphan headings and split lists with needspace + widow/club penalties
- `2026-05-20` · caffeine · [`91d2b3d`](https://github.com/devscafecommunity/caffeine/commit/91d2b3d03c17544b199815a467388765f1829e43) docs: complete caffeine-internals LaTeX spec with 11 new chapters
- `2026-05-20` · caffeine · [`b455de7`](https://github.com/devscafecommunity/caffeine/commit/b455de7c0a1735bfe219c064d51c9e33c089307f) fix(editor): TransformGizmo absolute drag, MaterialEditorPanel layout + fix(docs): LaTeX errors, add provisional logo to cover
- `2026-05-20` · caffeine · [`f118777`](https://github.com/devscafecommunity/caffeine/commit/f1187775ffac71fc0c2b2210c5eea091cb3e8b20) Changes
- `2026-05-21` · caffeine · [`94be56e`](https://github.com/devscafecommunity/caffeine/commit/94be56eaee6b868411897a0098de786f8f3c6217) docs(latex): fix LaTeX syntax errors in specbox environments and compile PDF
- `2026-05-21` · caffeine · [`a6a7662`](https://github.com/devscafecommunity/caffeine/commit/a6a766247a4dc90f5f5c9203251440c3945efe75) fix(gizmo): world-space axes \\u2014 remove hardcoded screen-space fallback, show dot when axis collapses toward camera
- `2026-05-21` · caffeine · [`bf30b8b`](https://github.com/devscafecommunity/caffeine/commit/bf30b8b7d24023e379e4f513ff2cef9d63264303) fix(editor): TransformGizmo analytic foreshortening for 3D world-space axes
- `2026-05-21` · caffeine · [`21df694`](https://github.com/devscafecommunity/caffeine/commit/21df694babb6b9ed56780d7dac6a90fd3e5e7dde) fix(editor): drawGizmo 3D analytic foreshortening with depth sort and alpha
- `2026-05-21` · caffeine · [`f249394`](https://github.com/devscafecommunity/caffeine/commit/f249394542b39212b49462d326eebe53509b9f89) feat(editor): gizmo 3D rotate rings, axis hover highlight, X/Y/Z key constraint
- `2026-05-21` · caffeine · [`50a45a6`](https://github.com/devscafecommunity/caffeine/commit/50a45a6ea10fba21118d0806d2a7bd1d0adf0384) fix(editor): gizmo local space + inspector 3D rotation/scale fields
- `2026-05-21` · caffeine · [`12d4e94`](https://github.com/devscafecommunity/caffeine/commit/12d4e947478c888e0031db0977293b0123a1eb82) feat(editor): entity hierarchy with transform inheritance
- `2026-05-21` · caffeine · [`56092cd`](https://github.com/devscafecommunity/caffeine/commit/56092cd8624b4c43b3d4fbdda290a3ee8586f538) feat(editor): auto-expand parent after drag-drop + Unparent action
- `2026-05-21` · caffeine · [`943c412`](https://github.com/devscafecommunity/caffeine/commit/943c412a86bbbefcd7eabf75b16dd898fd566af7) feat(hierarchy): transform/disabled/layer inheritance
- `2026-05-22` · caffeine · [`b63c0b1`](https://github.com/devscafecommunity/caffeine/commit/b63c0b1b640f2e4addaa1cdd2d3fc0790321d82a) feat(animation): named parameter system with SetBool/SetFloat/SetTrigger and HashMap range-for
- `2026-05-22` · caffeine · [`5f59e97`](https://github.com/devscafecommunity/caffeine/commit/5f59e974a26a8e3bbb65654b8b46d2528e961225) feat(editor): AnimationTimeline ruler, scrubber and keyframe diamonds
- `2026-05-22` · caffeine · [`1376a53`](https://github.com/devscafecommunity/caffeine/commit/1376a539b22f5ede7b7556cf4e0db54483822423) feat(editor): AnimatorController window with state machine canvas and internal animator
- `2026-05-22` · caffeine · [`a0b511d`](https://github.com/devscafecommunity/caffeine/commit/a0b511dd02518f98f9800d66ef45cf3d6ec5f0ac) feat(editor): wire AnimatorController into SceneEditor docking, command palette and View menu
- `2026-05-22` · caffeine · [`56fe630`](https://github.com/devscafecommunity/caffeine/commit/56fe6309985119416c04b6bcc2a07712d5a34d75) refactor(ecs): remove game-specific Health struct and migrate Velocity2D into RigidBody2D
- `2026-05-22` · caffeine · [`a90dcbd`](https://github.com/devscafecommunity/caffeine/commit/a90dcbd5726de9f11bf7b568ab52a26ea8c4b698) refactor(editor): remove Health and Velocity2D from inspector, registry, serializer and hierarchy
- `2026-05-22` · caffeine · [`ee2c2e4`](https://github.com/devscafecommunity/caffeine/commit/ee2c2e4949d61b27d0d78b9c1b75c2b0ba769711) refactor(engine): remove Health and Velocity2D from scene serializer and Lua scripting bindings
- `2026-05-22` · caffeine · [`d9fbb23`](https://github.com/devscafecommunity/caffeine/commit/d9fbb23d37a00e29b63d57798243f9b33dd66b6e) feat(editor): AssetBrowser updates
- `2026-05-22` · caffeine · [`d9fb901`](https://github.com/devscafecommunity/caffeine/commit/d9fb9018efbac149fe37b5166a4d64e77a9ca78c) docs(animation): add scripting reference chapter 11 covering animation API
- `2026-05-23` · caffeine · [`bf94a16`](https://github.com/devscafecommunity/caffeine/commit/bf94a16e28dc87a148394f5729cfb5c8ae008fd4) fix: support Position3D/Rotation3D in light gizmo rendering
- `2026-05-23` · caffeine · [`4ab0a9d`](https://github.com/devscafecommunity/caffeine/commit/4ab0a9de44bf8a2f65999b7e703976832047990e) docs: add chapter on polygons and 3D representations to internal reference
- `2026-05-23` · caffeine · [`3fb5eaa`](https://github.com/devscafecommunity/caffeine/commit/3fb5eaace9aa453ad93dcc523a28fb2d004ac4db) feat: implement glTF/glb mesh encoding to .caf format
- `2026-05-23` · caffeine · [`351e759`](https://github.com/devscafecommunity/caffeine/commit/351e759a69cb2d9ed9f6393e63c27652143c80b4) feat: add mesh asset resolution to runtime AssetManager
- `2026-05-23` · caffeine · [`e925027`](https://github.com/devscafecommunity/caffeine/commit/e9250277bbcc3e1895ed00f26dfd0da00d6c49cd) feat: add prefab asset resolution to runtime AssetManager
- `2026-05-23` · caffeine · [`95c61e1`](https://github.com/devscafecommunity/caffeine/commit/95c61e1afea3b0ab326023041216df6931d66604) feat: enable mesh drag-and-drop in scene viewport
- `2026-05-23` · caffeine · [`2892631`](https://github.com/devscafecommunity/caffeine/commit/289263114806972ebbaed2b7e1acd856eda8528b) feat: add 'Save as Prefab' command to inspector
- `2026-05-23` · caffeine · [`01aa9cd`](https://github.com/devscafecommunity/caffeine/commit/01aa9cd750f9f2ace060559c0d3cb1ca199ce334) fix: update PrefabSerializer to use CAF format instead of custom binary
- `2026-05-23` · caffeine · [`3ee31f7`](https://github.com/devscafecommunity/caffeine/commit/3ee31f7366c4dadd53db044628e05c1d6508cdc5) feat: complete mesh and prefab pipeline wiring with editor integration
- `2026-05-23` · caffeine · [`883b45a`](https://github.com/devscafecommunity/caffeine/commit/883b45aed0c36e182e8d74d30f5903b6b9f43097) wiring: integrate mesh and prefab components with editor systems
- `2026-05-23` · caffeine · [`0f33e1d`](https://github.com/devscafecommunity/caffeine/commit/0f33e1d1f7a03d915178b104f685e9ccd241b520) feat: Implement 3D glTF mesh rendering in viewport
- `2026-05-23` · caffeine · [`03d5d30`](https://github.com/devscafecommunity/caffeine/commit/03d5d303b8f3fea1a42064898048e8b68416098b) feat: add mesh caching system to avoid reloading per frame
- `2026-05-23` · caffeine · [`dbc6319`](https://github.com/devscafecommunity/caffeine/commit/dbc6319fba4b383b6a5859283f6d69d31610cff3) feat: integrate mesh cache into viewport rendering
- `2026-05-23` · caffeine · [`0d222a3`](https://github.com/devscafecommunity/caffeine/commit/0d222a36b3f068654c3541177c6f651a906afdb0) feat: add filled geometry rendering with semi-transparent blue fill
- `2026-05-23` · caffeine · [`d6568a9`](https://github.com/devscafecommunity/caffeine/commit/d6568a9e2ced9e5f2fae0f3ce40d97230ae6d398) feat: load and display embedded glTF textures in viewport
- `2026-05-23` · caffeine · [`826fae3`](https://github.com/devscafecommunity/caffeine/commit/826fae387aed778d88f2f6271b3ddd64923dcd59) feat: add LOD level generation framework for mesh simplification
- `2026-05-23` · caffeine · [`53bfd40`](https://github.com/devscafecommunity/caffeine/commit/53bfd40830e8abb6857dd113b58335711f13d38c) docs: add detailed implementation plan for gizmo raycasting with VP-inverse
- `2026-05-23` · caffeine · [`6737367`](https://github.com/devscafecommunity/caffeine/commit/67373676e8f8628ae4ec1bd4c47643e3af1b5a5a) feat(gizmo): add screenToWorldRay helper for VP-inverse raycasting
- `2026-05-23` · caffeine · [`a4dd94e`](https://github.com/devscafecommunity/caffeine/commit/a4dd94eba6ad3ac12408279ed4b689bed703dd91) feat(gizmo): add rayToAxisSegmentDistance for finite axis picking
- `2026-05-23` · caffeine · [`bafbc47`](https://github.com/devscafecommunity/caffeine/commit/bafbc47fc8949ed9156771c79b78391c1d9bfe34) feat(gizmo): integrate raycasting into intersectTest for world-space picking
- `2026-05-23` · caffeine · [`561ec8e`](https://github.com/devscafecommunity/caffeine/commit/561ec8ea20460f4e7c480b094a355f5218fd71e4) fix(gizmo): add edge case handling for VP inverse and axis length validation
- `2026-05-23` · caffeine · [`9a569f3`](https://github.com/devscafecommunity/caffeine/commit/9a569f366ab6111bc84c8de89e420b068cf035c4) docs(gizmo): add performance & threshold tuning analysis
- `2026-05-23` · caffeine · [`3d8c1a9`](https://github.com/devscafecommunity/caffeine/commit/3d8c1a9ceeb796e9f54b034a9990e416e9bf177e) feat(selection): add rayIntersectsAABB and raycastSelectEntity functions
- `2026-05-23` · caffeine · [`3044f14`](https://github.com/devscafecommunity/caffeine/commit/3044f14d98b29e6195510bda2a30109fd9f84ee2) feat(selection): integrate click detection and raycasting into viewport
- `2026-05-23` · caffeine · [`6f200fc`](https://github.com/devscafecommunity/caffeine/commit/6f200fc216c75163fefc95124cef46501e527c25) fix(selection): add edge case handling for invalid AABBs and point entities
- `2026-05-23` · caffeine · [`f76d062`](https://github.com/devscafecommunity/caffeine/commit/f76d06210531179e2a31241c318980e37518c1f4) feat(editor): add delete key to remove selected entity with undo
- `2026-05-23` · caffeine · [`f3e8a10`](https://github.com/devscafecommunity/caffeine/commit/f3e8a10b5bb928fcae479f6da4c4f59543ab66d7) feat(editor): add multi-select with Shift+Click (toggle selection)
- `2026-05-23` · caffeine · [`638db40`](https://github.com/devscafecommunity/caffeine/commit/638db4029b8388e4ce6b3cfb35cd7d61fe8dd7a6) feat(editor): add double-click to focus camera on selected entity
- `2026-05-24` · caffeine · [`3ce2bf0`](https://github.com/devscafecommunity/caffeine/commit/3ce2bf0df3cc1a308b381c3a0ed11188b0e56ec8) feat: add TestUIMapper and TestRequestHandler headers for UI test framework
- `2026-05-24` · caffeine · [`ccb42ea`](https://github.com/devscafecommunity/caffeine/commit/ccb42ea5c5f443a4d3e760d3fe91cc39a4d00e9e) feat: implement TestUIMapper::captureViewportState and clickAtCoordinate
- `2026-05-24` · caffeine · [`91b0f7e`](https://github.com/devscafecommunity/caffeine/commit/91b0f7ec76c20f342d620f8ea0182c8689a33bbb) feat: implement TestRequestHandler JSON parsing and response generation
- `2026-05-24` · caffeine · [`2d0886b`](https://github.com/devscafecommunity/caffeine/commit/2d0886bb71f01d69c2d0fddd3d8249c8974cc942) feat: integrate TestRequestHandler into SceneViewport render loop
- `2026-05-24` · caffeine · [`3b7346c`](https://github.com/devscafecommunity/caffeine/commit/3b7346c21257d8071f896014007a04bf298def62) feat: add JSON-based UI test framework with headless Doppio
- `2026-05-24` · caffeine · [`5950274`](https://github.com/devscafecommunity/caffeine/commit/595027446a0971dd7adaa0fb0c545431d6db2a67) Content update
- `2026-05-26` · caffeine · [`38668c8`](https://github.com/devscafecommunity/caffeine/commit/38668c8e84fa86254964c2b070528d5d2b552e1c) fix: correct 3D rendering pipeline and add automated UI tests
- `2026-05-29` · caffeine · [`0a7146b`](https://github.com/devscafecommunity/caffeine/commit/0a7146b8fd281c79e61cac1bfc7c242e36f65257) fix(math): correct Mat4::transformVector() for non-diagonal matrices

### Setembro de 2026 (17 commits)

- `2026-09-18` · caffeine · [`716a990`](https://github.com/devscafecommunity/caffeine/commit/716a990192a7125f66ddfd9e1014554e614e4878) feat(editor): add build pipeline, runtime, plugins, and editor UX fixes
- `2026-09-18` · caffeine · [`72cc4dc`](https://github.com/devscafecommunity/caffeine/commit/72cc4dc134abf59ebf088d196fa8fa3ac6b2ac40) feat(editor): polish project workflow, asset browser, and editor UX
- `2026-09-18` · caffeine · [`461971e`](https://github.com/devscafecommunity/caffeine/commit/461971e94385cd7623a39331bff92c840d9617d9) Major changes
- `2026-09-18` · caffeine · [`90abf19`](https://github.com/devscafecommunity/caffeine/commit/90abf196b55a75947c9f179885477b7502c1a247) major fix
- `2026-09-19` · caffeine · [`33b9bd2`](https://github.com/devscafecommunity/caffeine/commit/33b9bd2548c552332f4203b69ca43ac7b7a5d0e4) major fix
- `2026-09-20` · caffeine · [`60e83a2`](https://github.com/devscafecommunity/caffeine/commit/60e83a2aa1cce6e85e8571defcb84d3a6cbdfe23) major fix
- `2026-09-21` · caffeine · [`d9aa52d`](https://github.com/devscafecommunity/caffeine/commit/d9aa52d6e7088e5abdd6944661bdc15ee8c9780e) updating documentation
- `2026-09-22` · caffeine · [`ba774aa`](https://github.com/devscafecommunity/caffeine/commit/ba774aaa3a6f75ebf4cec6b005928e604ea0020a) Add optional editor plugin SDK and move feature tooling out of Doppio core.
- `2026-09-22` · doppio-plugins · [`7f4e819`](https://github.com/devscafecommunity/doppio-plugins/commit/7f4e8193bc903b6c81270e3c95deb0cef94b2f09) Initial commit
- `2026-09-22` · doppio-plugins · [`b7a258c`](https://github.com/devscafecommunity/doppio-plugins/commit/b7a258c8a3c62e19f605a87c8381f35d55dbd540) first plugins
- `2026-09-22` · caffeine · [`cfbc012`](https://github.com/devscafecommunity/caffeine/commit/cfbc012dc0711c0a25c06a8a7cd648e5d4743cba) Improve GPU viewport rendering quality, shadows, and texture LOD.
- `2026-09-23` · caffeine · [`b26fbfa`](https://github.com/devscafecommunity/caffeine/commit/b26fbfacbc2dcec536cd2e17d38136971d2c26e9) Improve editor viewport performance and add hierarchical profiler.
- `2026-09-23` · caf-pack · [`677d202`](https://github.com/devscafecommunity/caf-pack/commit/677d202424b1c453f57de1d718b2164b793286c5) ...
- `2026-09-23` · caffeine · [`2035e46`](https://github.com/devscafecommunity/caffeine/commit/2035e46c66160f2f25f6a2f1e233b05ad18d08a4) Bump caf-pack submodule
- `2026-09-23` · caffeine · [`067ea20`](https://github.com/devscafecommunity/caffeine/commit/067ea20e34a382f7b932e15a4e2b034cbe500381) Restore .gitmodules for caf-pack, Convoy, and WaveShaper submodules.
- `2026-09-23` · caf-pack · [`d4d859d`](https://github.com/devscafecommunity/caf-pack/commit/d4d859dea7b462e2a2decf6c92385f34466312fd) Add Reader and Registry APIs as the unified caf-pack I/O layer.
- `2026-09-23` · caffeine · [`cb86b74`](https://github.com/devscafecommunity/caffeine/commit/cb86b74f6159e3e4a6a2f6b35a1b269af1922f0a) Establish Cafpack as the unified asset I/O layer for the Caffeine suite.

### Outubro de 2026 (15 commits)

- `2026-10-02` · caffeine · [`297b9eb`](https://github.com/devscafecommunity/caffeine/commit/297b9eb28795100c7878c8625830567633a77841) Add HDR forward PBR pipeline, GPU post stack, and full material/post APIs.
- `2026-10-02` · caffeine · [`f2b28cd`](https://github.com/devscafecommunity/caffeine/commit/f2b28cd792d5a7a3b01b9a5fdb97a0de0f7aa023) Add editor authoring for materials, animation, navigation, and scene effects.
- `2026-10-03` · caffeine · [`40aff67`](https://github.com/devscafecommunity/caffeine/commit/40aff6735f16fb0bdc04f38db013d49be2b9ba4c) Changes
- `2026-10-03` · caffeine · [`2f15857`](https://github.com/devscafecommunity/caffeine/commit/2f15857f82de155dd0dc34ae4010dcff2ee67192) Changes
- `2026-10-14` · caffeine · [`374b84a`](https://github.com/devscafecommunity/caffeine/commit/374b84aafa1726b120044ce2ae5c3ac165a9c622) Runtime capabilities — patch notes
- `2026-10-15` · caffeine-website · [`49fa0ef`](https://github.com/devscafecommunity/caffeine-website/commit/49fa0eff0b2b382043330b32c960933b88aefdbf) Initial documentation monorepo: Svelte site, TeX books, HTML corpus, docs MCP.
- `2026-10-15` · caffeine · [`466fb1f`](https://github.com/devscafecommunity/caffeine/commit/466fb1f3c2cb4f97f878dad173c2b43a3b01ad0f) Move documentation to caffeine-website submodule and slim the engine repo.
- `2026-10-16` · caffeine · [`283fe32`](https://github.com/devscafecommunity/caffeine/commit/283fe322abf3214e319c7bd895d70ca47d7fa5de) Bump Convoy, WaveShaper, and caf-pack submodule pointers.
- `2026-10-16` · doppio-plugins · [`199f367`](https://github.com/devscafecommunity/doppio-plugins/commit/199f367dd4e6fb369034d693154f85f16d7c63cc) Add sample editor plugins and refresh Doppio plugin build docs.
- `2026-10-17` · caffeine-launcher · [`aff4612`](https://github.com/devscafecommunity/caffeine-launcher/commit/aff46123c3586d6eda18251dc5073ca6859ba701) Initial Setup
- `2026-10-17` · caffeine-website · [`6ef3fd4`](https://github.com/devscafecommunity/caffeine-website/commit/6ef3fd4158b223a266e4dcd4f3011642e3b7d6f7) Initial Setup
- `2026-10-17` · caffeine · [`7c11fc3`](https://github.com/devscafecommunity/caffeine/commit/7c11fc3a68dc8835e6b9413535a9243284d27f23) setup sumodules
- `2026-10-17` · caffeine · [`82eca1e`](https://github.com/devscafecommunity/caffeine/commit/82eca1ea387ca785365d4cb71b1b4853dc85bc22) chore: map ecosystem submodules and add caffeine-launcher
- `2026-10-19` · caffeine-website · [`13ffa48`](https://github.com/devscafecommunity/caffeine-website/commit/13ffa48d4146bd054c595ccc9445e55911360f1d) Changes documentation
- `2026-10-21` · caffeine · [`b1689dd`](https://github.com/devscafecommunity/caffeine/commit/b1689ddce724fe7d42f65adda42f064d17c71501) Add Dryad script host, node graph emitter, and Doppio canvas.

### Novembro de 2026 (216 commits)

- `2026-11-07` · doppio-plugins · [`82b915f`](https://github.com/devscafecommunity/doppio-plugins/commit/82b915f9a1fc4fd04c5da53ef2bf7c283a8b3ba7) Move official plugins to the standalone repository
- `2026-11-07` · caffeine-website · [`45cc492`](https://github.com/devscafecommunity/caffeine-website/commit/45cc492e4903c3b637f1aa90a54c79437d62b6bf) Consolidate engine documentation and add editor media
- `2026-11-07` · doppio-plugins · [`30b0c67`](https://github.com/devscafecommunity/doppio-plugins/commit/30b0c67d67e12d84054c8a1a4a53ea94f7795045) Document opt-in plugin loading and standalone installation
- `2026-11-07` · caffeine-website · [`ba1ec32`](https://github.com/devscafecommunity/caffeine-website/commit/ba1ec324234b29d3acaa7f509f49e8832d9b0fed) Add getting-started guides and fix cross-references
- `2026-11-07` · caffeine-website · [`47e4aab`](https://github.com/devscafecommunity/caffeine-website/commit/47e4aab606fa38a98edc23d3f2aed4462b523d8b) Add architecture and workspace diagrams
- `2026-11-07` · caffeine · [`3b32f63`](https://github.com/devscafecommunity/caffeine/commit/3b32f6359476143a6b383714e49e95e57e21e2af) Rework Doppio UI, extract plugins and consolidate docs
- `2026-11-07` · caffeine-website · [`156525f`](https://github.com/devscafecommunity/caffeine-website/commit/156525fc87e685de2580b23d8fe6cf31cae7aa97) Document the UI kit, viewport toolbar, and legacy tool removal
- `2026-11-07` · caffeine · [`7e46f44`](https://github.com/devscafecommunity/caffeine/commit/7e46f443fdd8bf576e064498799dfe14980655ff) Update caffeine-website docs submodule
- `2026-11-07` · caffeine-website · [`550b06c`](https://github.com/devscafecommunity/caffeine-website/commit/550b06ce2aad3f17d89753b15684f1f6fd62eaa0) Expand plugin migration and compatibility documentation
- `2026-11-07` · caffeine · [`984c5a1`](https://github.com/devscafecommunity/caffeine/commit/984c5a161ec5ac4eb7ef0347fb97574a48cf947d) Update docs submodule (plugin migration and compatibility)
- `2026-11-07` · caffeine-website · [`9bb1c5b`](https://github.com/devscafecommunity/caffeine-website/commit/9bb1c5bd3df550c5a95d865027affaf9b98d8a70) Add documentation repository and capture guides
- `2026-11-07` · caffeine · [`e4ed5d6`](https://github.com/devscafecommunity/caffeine/commit/e4ed5d6631e1adeb43d297db709f06f3979c23c7) Update docs submodule (documentation guides)
- `2026-11-07` · caffeine · [`fbe061f`](https://github.com/devscafecommunity/caffeine/commit/fbe061f7188bb4a690ab32a0c788f725158772c8) Ignore the external Dryad checkout
- `2026-11-07` · doppio-plugins · [`142fe82`](https://github.com/devscafecommunity/doppio-plugins/commit/142fe82dda3f61c8d7e7660b8e5959bb83e971dd) Add VC&M volumetric clouds and mist plugin
- `2026-11-07` · caffeine-website · [`74839a9`](https://github.com/devscafecommunity/caffeine-website/commit/74839a99f0d186da3692dcb6f40499d21044251c) Document the VC&M volumetric clouds and mist plugin
- `2026-11-07` · caffeine · [`e2300a0`](https://github.com/devscafecommunity/caffeine/commit/e2300a0d4447b559177948642fbf5720cc8e315e) Add volumetric clouds and mist rendering for VC&M
- `2026-11-07` · doppio-plugins · [`1be14f7`](https://github.com/devscafecommunity/doppio-plugins/commit/1be14f726261d00156f2f47779b73874283079d1) Use the Inspector component header for VC&M
- `2026-11-07` · caffeine · [`57735b6`](https://github.com/devscafecommunity/caffeine/commit/57735b61d01d070e0ded03a674ad8e0af9a86950) Add Inspector drawer for volumetric clouds
- `2026-11-07` · doppio-plugins · [`e52c9b1`](https://github.com/devscafecommunity/doppio-plugins/commit/e52c9b139025cdd182d6fa08e7026e74635b154a) Expose VC&M under View and Plugins menus
- `2026-11-07` · caffeine-website · [`1851951`](https://github.com/devscafecommunity/caffeine-website/commit/185195137353c7973bf3e2e22ea3a3787f5316bc) Point VC&M users to the View menu
- `2026-11-07` · caffeine · [`8da8daf`](https://github.com/devscafecommunity/caffeine/commit/8da8daf7dfc1067ac336ea0fed39b35790a2b84a) Make plugin panels discoverable and add a plugin build helper
- `2026-11-07` · doppio-plugins · [`b4b93f4`](https://github.com/devscafecommunity/doppio-plugins/commit/b4b93f4a9fb39c48f9f54ec800a9dd68fbc940f5) Add one-click VC&M creation action
- `2026-11-07` · caffeine-website · [`7928331`](https://github.com/devscafecommunity/caffeine-website/commit/7928331695e3453fc5bb24f16e17e7fb129248cd) Document the VC&M Quick Search and create action
- `2026-11-07` · caffeine · [`a94d6f6`](https://github.com/devscafecommunity/caffeine/commit/a94d6f601195adfa498e249442e385608a795f55) Make Quick Search add-component work without a selection
- `2026-11-07` · caffeine-website · [`6292c88`](https://github.com/devscafecommunity/caffeine-website/commit/6292c88793f463cc6e33f6cbcba60f21dbfeb69c) Document that the engine build compiles every plugin
- `2026-11-07` · caffeine · [`ae6086e`](https://github.com/devscafecommunity/caffeine/commit/ae6086efb3c04e4f94df74eb660db9a19551ade5) Compile every plugin and fix runtime-only scenes
- `2026-11-07` · doppio-plugins · [`1097c04`](https://github.com/devscafecommunity/doppio-plugins/commit/1097c0467ff011ed7f796d28d11991f40e636a63) Add Photon hybrid radiance-cascade GI plugin
- `2026-11-07` · caffeine-website · [`44a825f`](https://github.com/devscafecommunity/caffeine-website/commit/44a825f2da4ca7eb2a50b8dbb7f8d622ac8c5644) Document the Photon GI plugin
- `2026-11-07` · caffeine · [`fa2b057`](https://github.com/devscafecommunity/caffeine/commit/fa2b057d34b0da6aaf5977d178955bee9c8d2bae) Add Photon screen-space radiance-cascade GI
- `2026-11-07` · doppio-plugins · [`2c0f498`](https://github.com/devscafecommunity/doppio-plugins/commit/2c0f498dd4828345ef5dab451beab79e60920053) Fix Photon preset combo outside a property grid
- `2026-11-07` · caffeine · [`0f33bc3`](https://github.com/devscafecommunity/caffeine/commit/0f33bc38aea92c3adfa62a2e59f9b247fecfd240) Guard UIKit property helpers against missing grids
- `2026-11-07` · doppio-plugins · [`b159d1c`](https://github.com/devscafecommunity/doppio-plugins/commit/b159d1cf01377e41e724028d67a6866f20cf078b) Add precomputed ambient occlusion baker to Photon
- `2026-11-07` · caffeine-website · [`b8d101b`](https://github.com/devscafecommunity/caffeine-website/commit/b8d101b922a04b4599a5add7028a102bd7016586) Document Photon baked ambient occlusion
- `2026-11-07` · caffeine · [`c81dd02`](https://github.com/devscafecommunity/caffeine/commit/c81dd0274a79dd3b1bd78679348ac6545738fcb5) Add Photon baked AO and tighten the coupling audit
- `2026-11-07` · doppio-plugins · [`c2b9217`](https://github.com/devscafecommunity/doppio-plugins/commit/c2b921726477d57103e46a743acc5695d1c1e452) Use GPU compute for Photon AO bake with CPU fallback
- `2026-11-07` · caffeine-website · [`5fb8aa2`](https://github.com/devscafecommunity/caffeine-website/commit/5fb8aa203b3d96cb083eff3b5224e3b5f02791bd) Document GPU compute AO baking
- `2026-11-07` · caffeine · [`8a4875c`](https://github.com/devscafecommunity/caffeine/commit/8a4875cab23fe7d670363c1e17e1d3d4e357b586) Add GPU compute AO baking and RHI compute support
- `2026-11-08` · doppio-plugins · [`319375b`](https://github.com/devscafecommunity/doppio-plugins/commit/319375bf328ca6c9b283f0b3c074db65b5dc698e) Move Photon out of the plugin repo into native Caffeine
- `2026-11-08` · caffeine-website · [`7a2ccc1`](https://github.com/devscafecommunity/caffeine-website/commit/7a2ccc1b7ebb2f803645895bd6580bbb07dad8aa) Document Photon as a native engine feature
- `2026-11-08` · caffeine · [`c4982ee`](https://github.com/devscafecommunity/caffeine/commit/c4982ee24a348bde7acaf6c946dbc31a683f9481) Make Photon native and add CPU/GPU bake tests
- `2026-11-08` · caffeine-website · [`13aaeee`](https://github.com/devscafecommunity/caffeine-website/commit/13aaeee29a6360b769908a235e9bf90d8e591ca3) Document Photon bake troubleshooting
- `2026-11-08` · caffeine · [`ba77c62`](https://github.com/devscafecommunity/caffeine/commit/ba77c62d11bdb5637cf77b12ed37992358682216) Add Photon panel bake tests and configurable AO output
- `2026-11-08` · caffeine-website · [`83b83e7`](https://github.com/devscafecommunity/caffeine-website/commit/83b83e7f110f23e3fe699cc15f46176930c8e8b0) Document the vegetation kit and glTF alpha modes
- `2026-11-08` · caffeine · [`7a2195c`](https://github.com/devscafecommunity/caffeine/commit/7a2195c492c0a5362131c7f27fecfce15a3d2751) Add a CC0 vegetation kit and import glTF alpha modes
- `2026-11-08` · caffeine-website · [`28a278f`](https://github.com/devscafecommunity/caffeine-website/commit/28a278f55d5edd00c973c8357dc55c62922347ee) Document explicit humanoid rig fitting for static meshes
- `2026-11-08` · caffeine · [`edcf207`](https://github.com/devscafecommunity/caffeine/commit/edcf207ee6996cb3e61b47a1b65297749143b37a) Do not synthesize humanoid rigs for static meshes
- `2026-11-08` · doppio-plugins · [`7a0f031`](https://github.com/devscafecommunity/doppio-plugins/commit/7a0f031d4ac67ce110ddd6377194076db3275bc3) Keep terrain editing in the engine, not the generator plugin
- `2026-11-08` · caffeine-website · [`49228dd`](https://github.com/devscafecommunity/caffeine-website/commit/49228ddeaae6282964087aa31a285e732ddc5ffd) Document the native terrain editor and natural defaults
- `2026-11-08` · caffeine · [`dfd1a92`](https://github.com/devscafecommunity/caffeine/commit/dfd1a925977b6b2091c1f9dda75b1b4cd49ad380) Move terrain authoring into the native editor
- `2026-11-08` · caffeine-website · [`d71afc7`](https://github.com/devscafecommunity/caffeine-website/commit/d71afc721f458de672ef5aa04391a9a72a4fc64e) Clarify the terrain screenshot caption
- `2026-11-08` · caffeine · [`8d72ec9`](https://github.com/devscafecommunity/caffeine/commit/8d72ec9a5b89eb2567cb359f562364d586c50d10) Update terrain documentation pointer
- `2026-11-08` · caffeine-website · [`969d6f9`](https://github.com/devscafecommunity/caffeine-website/commit/969d6f9d407aff84d4de8d1016a6555f7b15c183) Document runnable Dryad scripts in 3D
- `2026-11-08` · caffeine · [`650d736`](https://github.com/devscafecommunity/caffeine/commit/650d7369d4e1e9259f69e2504a376be53a3b0291) Make Dryad visual scripts run in 3D scenes
- `2026-11-08` · caffeine · [`9841b17`](https://github.com/devscafecommunity/caffeine/commit/9841b17b9f1b8efc393fdd84ec82192439636ab2) Restore the benchmark scene touched by test runs
- `2026-11-08` · caffeine · [`1134372`](https://github.com/devscafecommunity/caffeine/commit/1134372b48851ef93964a8f0c824741dee74a0dc) Mark the scene dirty after a Dryad preview run
- `2026-11-08` · caffeine-website · [`2778a2d`](https://github.com/devscafecommunity/caffeine-website/commit/2778a2d3fb75445406ea7c1842e5c2ef072697e1) Document the reworked Dryad canvas controls
- `2026-11-08` · caffeine · [`2ad245e`](https://github.com/devscafecommunity/caffeine/commit/2ad245ee2398f19fdac2a5a2bbfc20c6f72594e0) Make the Dryad node canvas usable
- `2026-11-08` · caffeine-website · [`a69ba1f`](https://github.com/devscafecommunity/caffeine-website/commit/a69ba1f2badf0c935afac27000993cd1e52ea964) Document canvas zoom, the reusable NodeCanvas and the Dryad Nodes palette
- `2026-11-08` · caffeine · [`adc5ef0`](https://github.com/devscafecommunity/caffeine/commit/adc5ef0d09f9df51102e9488766061fa07967980) Add canvas zoom, a reusable NodeCanvas UI component and a node palette
- `2026-11-08` · caffeine-website · [`c646cc9`](https://github.com/devscafecommunity/caffeine-website/commit/c646cc96338b8dd48cb218644009b931d40c6a65) Document the Natural Fluids plugin
- `2026-11-08` · doppio-plugins · [`88ec999`](https://github.com/devscafecommunity/doppio-plugins/commit/88ec999449b21515a1d11082d1b409705a61ab07) Add the Natural Fluids plugin
- `2026-11-08` · caffeine · [`b990d06`](https://github.com/devscafecommunity/caffeine/commit/b990d0638f5061d576afeba59e5326e8bb55f7db) Add Natural Fluids: water surfaces and real Eulerian fluids
- `2026-11-09` · caffeine · [`d75d196`](https://github.com/devscafecommunity/caffeine/commit/d75d1967431f2eaf4f27c12aaf90f38e6753745a) Add Photon GI architecture (P0-P4a)
- `2026-11-09` · doppio-plugins · [`443f016`](https://github.com/devscafecommunity/doppio-plugins/commit/443f0164c39c2dae7303c82f90d66906f8aa38fc) Point plugins at the caffeine core include root
- `2026-11-09` · caffeine · [`85dc411`](https://github.com/devscafecommunity/caffeine/commit/85dc4110adfea06ce6d77a59aff22fab438c831f) Finish Photon P4/P5 and split core from the Doppio IDE
- `2026-11-09` · caffeine-website · [`31f4160`](https://github.com/devscafecommunity/caffeine-website/commit/31f4160a4c5ef00481f574590c5d86293f67306c) Document the composable UI element kit
- `2026-11-09` · doppio-plugins · [`09b2355`](https://github.com/devscafecommunity/doppio-plugins/commit/09b23550d757d520e4054993105c0d5b024109dd) Use the composable UI kit in the Natural Fluids panel
- `2026-11-09` · caffeine · [`4c07bc1`](https://github.com/devscafecommunity/caffeine/commit/4c07bc1976d78a5db067d47e14efcab6fb3628bd) Add the composable UI element kit and the UI Gallery
- `2026-11-09` · caffeine-website · [`bad1a53`](https://github.com/devscafecommunity/caffeine-website/commit/bad1a5389b3c6c8d4f20defafadd0b657e3f3e39) Update UI kit examples for the Elements namespace
- `2026-11-09` · doppio-plugins · [`ead83fb`](https://github.com/devscafecommunity/doppio-plugins/commit/ead83fba7489a2d2137759e2086cc71d9f4305c8) Move the Natural Fluids panel to the Elements namespace
- `2026-11-09` · caffeine · [`f8f326a`](https://github.com/devscafecommunity/caffeine/commit/f8f326a2c1661274c076a65d5fc3835dc6f9bee0) Migrate the first panel batch to the UI element kit
- `2026-11-09` · caffeine-website · [`afd1079`](https://github.com/devscafecommunity/caffeine-website/commit/afd1079cf098292008d2b11082c1ac77957ce373) Document TreeView/TreeItem and Dialog in the UI kit
- `2026-11-09` · caffeine · [`8d93d4b`](https://github.com/devscafecommunity/caffeine/commit/8d93d4b42874b7901930c6db844ac633a2ac46a1) Add TreeView/TreeItem and Dialog, migrate Dryad Nodes and Command Palette
- `2026-11-09` · caffeine · [`296e20e`](https://github.com/devscafecommunity/caffeine/commit/296e20e44c9d378d8603b9ba6b9e7a72c10a27bf) Migrate Hierarchy to TreeView and harden tree/dialog elements
- `2026-11-09` · caffeine · [`0585fe7`](https://github.com/devscafecommunity/caffeine/commit/0585fe7c52e2786599afe83c1709e0fbd0c0178d) Migrate Settings to the composable element kit
- `2026-11-09` · caffeine · [`4e29ff1`](https://github.com/devscafecommunity/caffeine/commit/4e29ff1874acd878a127955d3676f1a4cf7db854) Migrate Entity Debugger to the element kit
- `2026-11-09` · caffeine · [`7b3ba55`](https://github.com/devscafecommunity/caffeine/commit/7b3ba55b5944df67c8fbe3573f7344d51f448aff) Migrate HUD Editor to the element kit
- `2026-11-09` · caffeine · [`5dccb61`](https://github.com/devscafecommunity/caffeine/commit/5dccb614e0ce3d0814fb7d72c0bfb3370b7e6973) Migrate Tilemap Editor and Build Dialog to the element kit
- `2026-11-09` · caffeine · [`a17fcbe`](https://github.com/devscafecommunity/caffeine/commit/a17fcbe8d0acdea06782cbec0f54e1814277d8f8) Migrate Plugin Manager to the element kit
- `2026-11-09` · caffeine · [`97c1f65`](https://github.com/devscafecommunity/caffeine/commit/97c1f65a7093f659095db610e9841dd8b9b89de1) Migrate File Picker to the element kit
- `2026-11-09` · caffeine · [`f866534`](https://github.com/devscafecommunity/caffeine/commit/f8665345bbb078d906e74c8c4240b35042ca93ee) Migrate Project Startup dialog to the element kit
- `2026-11-09` · caffeine · [`9a1606c`](https://github.com/devscafecommunity/caffeine/commit/9a1606c972ba51e651ccbaffcc8f219f02054cdc) Migrate Material Editor to the element kit
- `2026-11-09` · caffeine · [`d1921ca`](https://github.com/devscafecommunity/caffeine/commit/d1921cad7e11acd2786d33a8f7a237b54e04924a) Migrate Console and Stats overlay to the element kit
- `2026-11-09` · caffeine · [`14b035c`](https://github.com/devscafecommunity/caffeine/commit/14b035c8424f287687e00f19e0c00e2b39cae22a) Migrate Toolbox to the element kit
- `2026-11-10` · doppio-plugins · [`a76b8bf`](https://github.com/devscafecommunity/doppio-plugins/commit/a76b8bf849af9178932632ef0f772299ebf8d441) Migrate plugin panels to the composable element kit
- `2026-11-10` · caffeine · [`793fac3`](https://github.com/devscafecommunity/caffeine/commit/793fac30175ad1ba7468139743b95b17bfc96aa4) Migrate all plugin panels to the element kit
- `2026-11-10` · caffeine · [`2206209`](https://github.com/devscafecommunity/caffeine/commit/2206209bc1ad4662d65bb1c28fe616b7ce5efd89) Add AssetCard and migrate Asset Browser dialogs/grid
- `2026-11-10` · caffeine · [`dc89b24`](https://github.com/devscafecommunity/caffeine/commit/dc89b24cccbc36693bb43b14443b323b95672399) Add DataTable and migrate Profiler to the element kit
- `2026-11-10` · caffeine · [`af18450`](https://github.com/devscafecommunity/caffeine/commit/af18450077ed769c0bb082e9d91192ebbb149c95) Migrate Dryad Node Script chrome to the element kit
- `2026-11-10` · caffeine-website · [`db9b316`](https://github.com/devscafecommunity/caffeine-website/commit/db9b3162c152fa474d94d2555253d3bf3cdef88d) Document AssetCard, DataTable and new property elements
- `2026-11-10` · caffeine · [`992a3d0`](https://github.com/devscafecommunity/caffeine/commit/992a3d097d728777856f42d7cb8799bf09892776) Bump website docs for the new UI kit elements
- `2026-11-10` · caffeine · [`5c6d682`](https://github.com/devscafecommunity/caffeine/commit/5c6d6820a7bd09b0b90ee83557601779e003ede2) Finish Asset Browser migration to the element kit
- `2026-11-10` · caffeine · [`fabcd6f`](https://github.com/devscafecommunity/caffeine/commit/fabcd6f328f07929e514c448b95c590217f12620) Migrate Gameplay and Camera Preview panels
- `2026-11-10` · caffeine-website · [`d3c6d07`](https://github.com/devscafecommunity/caffeine-website/commit/d3c6d07c2c0d13c98da9930ee9d148106fa5c112) Document the CurveEditor element
- `2026-11-10` · caffeine · [`540b1c7`](https://github.com/devscafecommunity/caffeine/commit/540b1c7fab962144a8f88e0aadc200a113320273) Add CurveEditor and migrate the curve widget
- `2026-11-10` · caffeine · [`9a331de`](https://github.com/devscafecommunity/caffeine/commit/9a331dea895e91b7e333c1d3f569ed3ac9b8daaf) Migrate Inspector chrome to the element kit
- `2026-11-10` · caffeine · [`ec51667`](https://github.com/devscafecommunity/caffeine/commit/ec51667d54147f1d71ec2dd8aa8f9177154ea85f) Clarify non-panel shader graph entries in the migration map
- `2026-11-13` · caffeine · [`0b6a668`](https://github.com/devscafecommunity/caffeine/commit/0b6a66808057c910e52d625b5e39732cfbf12976) Add isolated Iced/Rust UI proof of concept
- `2026-11-13` · caffeine · [`a80d5b3`](https://github.com/devscafecommunity/caffeine/commit/a80d5b355771c2c9d6717494a9dc121b59c22074) Add core/ImGui coupling audit for the Rust UI migration
- `2026-11-13` · caffeine · [`c9a4868`](https://github.com/devscafecommunity/caffeine/commit/c9a4868829b0f81f635a9e558843425e9331b346) Make caffeine-core UI-free and add editor support target
- `2026-11-13` · caffeine · [`47d2eb5`](https://github.com/devscafecommunity/caffeine/commit/47d2eb525ecb31253c060f1fd411bff27054a8dc) Add the first C ABI slice for scene sessions
- `2026-11-13` · caffeine · [`7ec5eed`](https://github.com/devscafecommunity/caffeine/commit/7ec5eed95fbba35b810a4cea23ec43de9613cd6a) Bridge the Rust/Iced PoC to the C ABI
- `2026-11-13` · caffeine · [`58dd626`](https://github.com/devscafecommunity/caffeine/commit/58dd62623f5fba3eef342a4c44169ad63b29fbe0) Expose entity position through the C ABI and Rust UI
- `2026-11-13` · caffeine · [`54e11dd`](https://github.com/devscafecommunity/caffeine/commit/54e11dd6c8f53f62d84f8d726ba1a16c33a033d5) Add dirty state and scene save to the C ABI
- `2026-11-14` · caffeine · [`2e7cea9`](https://github.com/devscafecommunity/caffeine/commit/2e7cea931622e3be2dd7257c2d03d13e187f425f) Restructure Doppio as a Rust workspace and archive the C++ editor
- `2026-11-14` · caffeine · [`2647f1c`](https://github.com/devscafecommunity/caffeine/commit/2647f1c030d765d3cfa20e18682fd4ce1affe226) Add a real engine viewport to the Rust UI via CPU readback
- `2026-11-14` · caffeine · [`015bfca`](https://github.com/devscafecommunity/caffeine/commit/015bfca174eaf5eb08bfc478b27ca3e13b308f0a) Add a real render viewport and camera controls to Doppio UI
- `2026-11-14` · caffeine · [`7bf2930`](https://github.com/devscafecommunity/caffeine/commit/7bf2930bf5c87b5661d0379e4149a7aa64a4cda0) Add real project asset listing to the C ABI and Rust UI
- `2026-11-14` · caffeine-website · [`a308759`](https://github.com/devscafecommunity/caffeine-website/commit/a308759e6c525f85e601d9eba443980be13a7c6f) Point legacy UI-kit docs at the live header tree
- `2026-11-14` · caffeine · [`aff3275`](https://github.com/devscafecommunity/caffeine/commit/aff32754bb102137a178b2f8732edc6680c577ed) Remove the legacy C++ Doppio from the live tree
- `2026-11-14` · caffeine · [`60dc003`](https://github.com/devscafecommunity/caffeine/commit/60dc003c7b894c05b089db971ce4580137eb465c) Add Playwright-style UI tests and an agent bridge to Doppio
- `2026-11-14` · caffeine · [`d9d9e84`](https://github.com/devscafecommunity/caffeine/commit/d9d9e84c8d7e9dfc2f36f9431039d6e9d7c54cb7) Give Doppio hierarchical UI ids and native visual captures
- `2026-11-14` · caffeine-website · [`d83557b`](https://github.com/devscafecommunity/caffeine-website/commit/d83557b3798088d2bab60c522753731bb5a072af) Add generated Doppio UI reference for en and pt
- `2026-11-14` · caffeine · [`628ff78`](https://github.com/devscafecommunity/caffeine/commit/628ff7800150ed203fd1dac8e3bd6e051a4a1086) Add annotated UI captures, doc generation and visual regression
- `2026-11-14` · caffeine · [`1654e53`](https://github.com/devscafecommunity/caffeine/commit/1654e53c1b201cf0a5f509086dab75031c4e0d27) Stream Doppio viewport frames with non-blocking readback
- `2026-11-14` · caffeine-website · [`e9a235f`](https://github.com/devscafecommunity/caffeine-website/commit/e9a235f3566d701a679ac6292a0f88523d6111df) Refresh generated UI reference with the viewport surface
- `2026-11-14` · caffeine · [`12beb84`](https://github.com/devscafecommunity/caffeine/commit/12beb845d24afa70d795fc95f4387b5f2c3fdbae) Document the Rust/Iced Doppio architecture in AGENTS.md
- `2026-11-14` · caffeine-website · [`0982680`](https://github.com/devscafecommunity/caffeine-website/commit/098268071e9a7edf97353c22213375188fe3c770) Refresh generated UI reference with undo and redo
- `2026-11-14` · caffeine · [`4c307cc`](https://github.com/devscafecommunity/caffeine/commit/4c307cc18c0be2a98eb337dbfbec943ebe397d98) Add an undo/redo timeline to the Doppio editor
- `2026-11-14` · caffeine-website · [`68b2792`](https://github.com/devscafecommunity/caffeine-website/commit/68b2792b5dd6e18adeb48b8522521d032cf83379) Refresh generated UI reference for the generic inspector
- `2026-11-14` · caffeine · [`a2ee528`](https://github.com/devscafecommunity/caffeine/commit/a2ee5288bab9943f0152ded159853d07b7655066) Add a component schema and a generic Inspector to Doppio
- `2026-11-14` · caffeine-website · [`2e7ac61`](https://github.com/devscafecommunity/caffeine-website/commit/2e7ac616c7ce88b0a86c33b2a7d1c1435a2dc445) Refresh generated UI reference for the new workspace chrome
- `2026-11-14` · caffeine · [`8ca0c1c`](https://github.com/devscafecommunity/caffeine/commit/8ca0c1cd7efcce811650d5c033136fc8d95b005d) Polish the Doppio workspace and make the viewport interactive
- `2026-11-14` · caffeine-website · [`6b8a106`](https://github.com/devscafecommunity/caffeine-website/commit/6b8a10675c4e3ec8427d41715f68ed9974fd8c32) Refresh generated UI reference for menus and direct interactions
- `2026-11-14` · caffeine · [`6b88fdc`](https://github.com/devscafecommunity/caffeine/commit/6b88fdcbbca7addf9e07a2e75cd7d11fa6e7537f) Prefer menus, gestures and context menus over button rows
- `2026-11-14` · caffeine-website · [`9b55266`](https://github.com/devscafecommunity/caffeine-website/commit/9b55266fd1e425cf6ee966796ab74cf257594b5f) Refresh generated UI reference for the tree hierarchy
- `2026-11-14` · caffeine · [`a17e50b`](https://github.com/devscafecommunity/caffeine/commit/a17e50babce8eff3d58e62a2c3a480802af120e3) Make the Hierarchy a tree and add panel layout controls
- `2026-11-14` · caffeine · [`c25e709`](https://github.com/devscafecommunity/caffeine/commit/c25e70980d92db2daf93978c8f001e64e16ea37f) Float menu dropdowns above the workspace
- `2026-11-14` · caffeine-website · [`285edb1`](https://github.com/devscafecommunity/caffeine-website/commit/285edb1e09d300a62ebe753f6c8cb0ee671dd4c6) Refresh generated UI reference for tabs, console filters and inspector fields
- `2026-11-14` · caffeine · [`eb4213c`](https://github.com/devscafecommunity/caffeine/commit/eb4213c31e5bef064781238d7a9e410b975ea7c6) Add tabbed panes, typed console filters and richer inspector fields
- `2026-11-15` · caffeine · [`90007b6`](https://github.com/devscafecommunity/caffeine/commit/90007b6f2deb47f1d5f4687d2c122735615a8b2d) Add Doppio material pipeline, texture sets, project manager and asset browser
- `2026-11-15` · caffeine · [`73016da`](https://github.com/devscafecommunity/caffeine/commit/73016da56e389bd68a0de81fee30605e1cd07565) Add Doppio script editor and Dryad node editor
- `2026-11-16` · caffeine · [`dfb093b`](https://github.com/devscafecommunity/caffeine/commit/dfb093b42ce6a2d3e99fdde2d56246359330fbc5) Bump qs in /assets/general-ultra-realistic-terrain-algorithm
- `2026-11-16` · caffeine · [`372dfd4`](https://github.com/devscafecommunity/caffeine/commit/372dfd4e3ff65d5e1b55454053c40a3718a0c391) Bump body-parser in /assets/general-ultra-realistic-terrain-algorithm
- `2026-11-16` · caffeine · [`925c3a3`](https://github.com/devscafecommunity/caffeine/commit/925c3a37142ae547c5e5dcc51b20939a916da331) Add geometric displacement, POM fix and Doppio UI/material pipeline rework
- `2026-11-16` · caffeine · [`154be69`](https://github.com/devscafecommunity/caffeine/commit/154be691ba9cad713ec7212ee27b79fc0f7a337d) Fix draw-order dependent shadow maps; add material preview light and shadow controls
- `2026-11-16` · caffeine · [`838dfb3`](https://github.com/devscafecommunity/caffeine/commit/838dfb310d43ec02f768755bc2513a859f469a71) Reload GPU textures rewritten in place (bake no longer shows stale maps in the preview)
- `2026-11-16` · caffeine · [`4d2351e`](https://github.com/devscafecommunity/caffeine/commit/4d2351e85ce5787141e3add1818c08f0ffe21df0) Add realistic procedural library (17 ops, 37 presets), fix cross-session GPU cache, document
- `2026-11-16` · caffeine · [`4b244dd`](https://github.com/devscafecommunity/caffeine/commit/4b244dd9a1002e024dba27b08136260732b9f07a) Fix direct-light relief, texture hot reload and 2K generator bakes
- `2026-11-17` · caffeine · [`a6401b1`](https://github.com/devscafecommunity/caffeine/commit/a6401b15fbe723ce1127283522ebab052bce60d2) Doppio: Texture, Nature, Water and Terrain generator tabs, Variation nodes, gizmo and marker rework
- `2026-11-17` · caffeine · [`95ea5d4`](https://github.com/devscafecommunity/caffeine/commit/95ea5d47582c2ae1ca9d79d7053139b35dcbbffd) Docs: texture, nature, water and terrain generator guides, gizmos and markers, capture scripts and images
- `2026-11-17` · caffeine · [`6bad39b`](https://github.com/devscafecommunity/caffeine/commit/6bad39b3a9c58389c07f3d5cc8c682ae0eebd62a) doppio-engine: wrappers for uv\_object\_scale, water (ABI v7) and terrain (ABI v8)
- `2026-11-17` · caffeine · [`317afc1`](https://github.com/devscafecommunity/caffeine/commit/317afc1c02a225f1c550aaddabd4ecee699b3ba6) Engine: uv\_object\_scale, split-transform fixes, explicit water waves and terrain from generated data
- `2026-11-17` · caffeine · [`f5b9dac`](https://github.com/devscafecommunity/caffeine/commit/f5b9dac2f585f36e651712b4d3a68d1bee46572a) Headless: record\_start/record\_stop encode GIF, MP4 and WebM with ffmpeg
- `2026-11-17` · caffeine · [`fe83927`](https://github.com/devscafecommunity/caffeine/commit/fe83927ad56a7689c71a1ac361e2d672cca3751e) Release test GPU devices so long UI suites do not exhaust the driver
- `2026-11-17` · caffeine · [`cb71f73`](https://github.com/devscafecommunity/caffeine/commit/cb71f73c1e2c655007d1a635caf11dd5c66959f2) Bump zip from 2.6.1 to 9.0.5 in /doppio
- `2026-11-17` · caffeine-website · [`ec0e4e1`](https://github.com/devscafecommunity/caffeine-website/commit/ec0e4e165f827a9ae72b2d702ce5f14d9be9b653) Docs: scripting generic component access (Lua and Dryad)
- `2026-11-17` · caffeine · [`8bc3432`](https://github.com/devscafecommunity/caffeine/commit/8bc3432b680737d315293a26b436506799026855) Scripting phase 1: shared component reflection for Lua and Dryad
- `2026-11-17` · caffeine-website · [`0c38fbc`](https://github.com/devscafecommunity/caffeine-website/commit/0c38fbcc9c74cc045e350e8ea2f1f07412590263) Docs: component reflection covers 43 components; generator workflow
- `2026-11-17` · caffeine · [`ffd5e38`](https://github.com/devscafecommunity/caffeine/commit/ffd5e384489544811f133fc2732e8b6f8cb4c249) Nature: leaf atlas with folded drooping leaves; needle and compound leaf ops
- `2026-11-17` · caffeine · [`8151fd7`](https://github.com/devscafecommunity/caffeine/commit/8151fd75ba0fa1ef2efd478f19512fe63386b298) Water: faster preview and surface mesh
- `2026-11-17` · caffeine · [`4e94064`](https://github.com/devscafecommunity/caffeine/commit/4e940649a3dfa4773ed8d569afd9bb6a21f65174) Scripting phase 2: reflect 27 more components via a header generator
- `2026-11-18` · caffeine · [`09a8e6a`](https://github.com/devscafecommunity/caffeine/commit/09a8e6ae6e303185af722707e9ab604617c2b777) Water: draw with the entity's authored material when it has one
- `2026-11-18` · caffeine · [`06cf38b`](https://github.com/devscafecommunity/caffeine/commit/06cf38b2b740a4f79de67224e8f5ee8451abd275) Nature and Water: materials are nodes and real project assets
- `2026-11-18` · caffeine · [`1685297`](https://github.com/devscafecommunity/caffeine/commit/168529736c1c80ceff0949e1568feb26d820efc9) Terrain: layer pictures are project assets; add headless render example
- `2026-11-18` · caf-pack · [`8a666ae`](https://github.com/devscafecommunity/caf-pack/commit/8a666aef78855b1fdb15e647f9823b78ce51def8) Docs: HTML-first README with Reader/Registry API
- `2026-11-18` · caffeine-website · [`efd4718`](https://github.com/devscafecommunity/caffeine-website/commit/efd4718c3f81150f84a8f5320a54afbe69db2752) Docs: HTML-first refresh, new audits and headless captures
- `2026-11-18` · caffeine · [`46524fc`](https://github.com/devscafecommunity/caffeine/commit/46524fcbb38010b8f6cb4dcf568ef2e9b9200bc2) Doppio: nature and water material nodes; terrain layer assets
- `2026-11-18` · caffeine · [`d10d7c2`](https://github.com/devscafecommunity/caffeine/commit/d10d7c24311261c266ffc020e3dc49567aa97d7c) Docs: HTML-first refresh, audits and headless editor captures
- `2026-11-18` · caffeine · [`0119b1a`](https://github.com/devscafecommunity/caffeine/commit/0119b1a5ee94aa4df15322bf3fd6726ecf2d1158) Scripting: Dryad time/input/world natives, Lua 3D math, roadmaps
- `2026-11-18` · caffeine-website · [`1efa6aa`](https://github.com/devscafecommunity/caffeine-website/commit/1efa6aa0f392797c9ff013ef5fab4c20d0b9f18b) Docs: scripting API parity and roadmap (EN/PT)
- `2026-11-18` · caffeine · [`acb09ce`](https://github.com/devscafecommunity/caffeine/commit/acb09ceb80c70a3a89773d8d312d43e219e29834) Add foliage wind, run-time material modifiers and nature texture layers
- `2026-11-19` · caffeine-website · [`84e4ec5`](https://github.com/devscafecommunity/caffeine-website/commit/84e4ec5bda7817b104136f82f30d502a92be4387) Docs: generated scripting API reference (EN/PT), Script component, coverage
- `2026-11-19` · caffeine · [`78cda61`](https://github.com/devscafecommunity/caffeine/commit/78cda61dde697bdf72ff5e2539a944044e67e005) Scripting: API registry, entity/hierarchy/random/physics3d, Script component, catalog
- `2026-11-19` · caffeine-website · [`f13b4a2`](https://github.com/devscafecommunity/caffeine-website/commit/f13b4a20ae90184b3c269f15b2c61915627b4fc1) Docs: audio, scene and session API reference (EN/PT)
- `2026-11-19` · caffeine · [`37eab19`](https://github.com/devscafecommunity/caffeine/commit/37eab191cb64d6d872d877897f34f2dbb2ed3a96) Scripting: audio, scene and session APIs; runtime handles scene requests
- `2026-11-19` · caffeine-website · [`b68996f`](https://github.com/devscafecommunity/caffeine-website/commit/b68996fef2a6b3b38cc99cba140502f4f83c81b3) Docs: cafpack architecture page updates (EN/PT)
- `2026-11-19` · caffeine · [`178cc10`](https://github.com/devscafecommunity/caffeine/commit/178cc103ca0b1eab913927739bf970202ebce433) Bump caffeine-website (cafpack docs)
- `2026-11-20` · caffeine-website · [`75fe8fc`](https://github.com/devscafecommunity/caffeine-website/commit/75fe8fc17e9fd1d897ba73764a836919063ae860) Site: static generator for caffeine.devscafe.org (EN/PT, search, nav, images)
- `2026-11-20` · caffeine · [`28735af`](https://github.com/devscafecommunity/caffeine/commit/28735afe6d2ce32bfd9b7bda339a9907764d0a38) Doppio: generator recipes, script editor assistance, more Dryad nodes; engine fixes
- `2026-11-20` · caf-pack · [`dbb2a3b`](https://github.com/devscafecommunity/caf-pack/commit/dbb2a3b5d8c382bdb0549cf93e818058d41e0825) Skip editor-only sources (generator recipes, graph sidecars) instead of failing
- `2026-11-20` · caffeine · [`a4b086e`](https://github.com/devscafecommunity/caffeine/commit/a4b086e76ce981a9735d427623a09af72d7e0dcc) Doppio: recipe references, seeded variants, gizmo snapping, reseed; core hash
- `2026-11-20` · caffeine-website · [`7030400`](https://github.com/devscafecommunity/caffeine-website/commit/70304009416da21a20d5769ce2c6ac432815e1ad) docs: add static documentation website generator
- `2026-11-21` · caffeine · [`4157a1d`](https://github.com/devscafecommunity/caffeine/commit/4157a1d09f83bc4f829f19d9b45b5cef93e81130) Micromesh LOD, terrain masks, biome table and Scatter on Terrain
- `2026-11-21` · caffeine · [`35c9b8d`](https://github.com/devscafecommunity/caffeine/commit/35c9b8da54313256202593d48ccc811b6646dd97) Material slots per submesh, interconnected generators and UI/UX pass
- `2026-11-21` · caffeine-website · [`1768ae1`](https://github.com/devscafecommunity/caffeine-website/commit/1768ae1e328f682b50e9de20f034ca69c2a5c77e) docs: add the Doppio guides (EN/PT), capture flows and captions
- `2026-11-21` · caffeine · [`c391921`](https://github.com/devscafecommunity/caffeine/commit/c3919210382dcb1dab1215b090980e04467689ae) Doppio: tree/recipe/prefab bundles, library edit node, richer trees; docs move to the website
- `2026-11-22` · caffeine-website · [`114ffdf`](https://github.com/devscafecommunity/caffeine-website/commit/114ffdf4b1506ba12d169dc35111529d769d4a72) docs: Doppio panels, volumetric audio, Play, detach, file browser, assets and performance (EN/PT)
- `2026-11-22` · caffeine · [`fd341b1`](https://github.com/devscafecommunity/caffeine/commit/fd341b14038686c03b94603bbefd3170547f73b0) Doppio and engine: volumetric audio, weather, Photon per view, Play, scene views, assets, file browser, performance
- `2026-11-23` · caf-pack · [`8690ae1`](https://github.com/devscafecommunity/caf-pack/commit/8690ae1c930df3d2fcb384c7d140522470b81f13) Add the terrain converter: caf-pack --convert-terrain
- `2026-11-23` · caffeine-website · [`25084d4`](https://github.com/devscafecommunity/caffeine-website/commit/25084d4e78a892a177cafdf2bbc9f0db68f8d9d3) docs: terrain editing roadmap and Phase 0 report, physics, asset manager and script API (EN/PT)
- `2026-11-23` · caffeine · [`c9ec080`](https://github.com/devscafecommunity/caffeine/commit/c9ec080e4a3dcc78f9c00d89c81d96b7fded954d) Physics: fixed step at any frame rate, terrain collision, contact events, 2D fixes
- `2026-11-23` · caffeine · [`1f80b02`](https://github.com/devscafecommunity/caffeine/commit/1f80b029b258d6273a4403b0568cacda6f095390) AssetManager as the project's asset references; terrain editing foundation (Phase 0)
- `2026-11-23` · caffeine · [`23a78c7`](https://github.com/devscafecommunity/caffeine/commit/23a78c7e9f565561a94a3a354dd8c3979eb9fbab) Doppio: headless capture flows and script for the Capello Studio site clips
- `2026-11-23` · caffeine-website · [`9486ad2`](https://github.com/devscafecommunity/caffeine-website/commit/9486ad20e181d76d32aeea90f38447ce8346b39b) docs: World Composer design; lazy-load images in the nature and terrain guides
- `2026-11-23` · caffeine · [`fdd2549`](https://github.com/devscafecommunity/caffeine/commit/fdd2549fa8b002a3d5f08b3d295bc737cbc5ef1f) Bump caffeine-website: World Composer design and merged Doppio guides
- `2026-11-24` · caffeine-website · [`a9f4d6f`](https://github.com/devscafecommunity/caffeine-website/commit/a9f4d6f00012795bd11fdfe5c7eee8cdac042872) docs: terrain editing Phase 1 report (sculpting) and roadmap status, EN/PT
- `2026-11-24` · caffeine · [`3f399d6`](https://github.com/devscafecommunity/caffeine/commit/3f399d6a5dbba43c02700ca5156fd02407630f1b) Terrain sculpting (Phase 1): 16 brush modes, 58-brush library, .brush files, Terrain Brush tab
- `2026-11-24` · caffeine · [`ea4bd14`](https://github.com/devscafecommunity/caffeine/commit/ea4bd145e7f08fcaf7466e7e1d7ea72a01bd87c3) Terrain materials (Phase 2): palette of up to 64 layers, layer map, painting, auto-layering, Terrain Paint tab
- `2026-11-24` · caffeine-website · [`067027a`](https://github.com/devscafecommunity/caffeine-website/commit/067027a83b2d890866102fc2a37ae89c05528a09) docs: terrain editing Phase 2 report (material palette and painting), EN/PT
- `2026-11-25` · caffeine · [`7245320`](https://github.com/devscafecommunity/caffeine/commit/7245320bf32cb1bd7d42be103603aa1fc72f04a5) Terrain vegetation (Phase 3): species palette, procedural and manual sources, brush tools, per-chunk instanced draws
- `2026-11-25` · caffeine-website · [`1a598f3`](https://github.com/devscafecommunity/caffeine-website/commit/1a598f33a20550c79b65f3a2d35cb1a78c5dcc8b) docs: terrain editing Phase 3 report (vegetation), EN/PT
- `2026-11-25` · caffeine · [`fdf6a37`](https://github.com/devscafecommunity/caffeine/commit/fdf6a37f0d0d5c373c4e3de2005a81bbdcafb560) Terrain vegetation (Phase 4): species from nature recipes, automatic re-bake, adaptation by mask, per-part materials, C ABI 31
- `2026-11-25` · caffeine-website · [`ceb3b28`](https://github.com/devscafecommunity/caffeine-website/commit/ceb3b28752c0472b0dc2a06c25873fcbc4b6e812) docs: terrain editing Phase 4 report (species from recipes), EN/PT
- `2026-11-25` · caffeine · [`af2ab18`](https://github.com/devscafecommunity/caffeine/commit/af2ab1805b9f81b48dc0aaf893e0a23b47d46390) World Composer C1: composition model and headless build in the core
- `2026-11-25` · caffeine · [`b5d944a`](https://github.com/devscafecommunity/caffeine/commit/b5d944a72f804af034f1d6bebda8e3576f520479) World Composer C2/C3: water layer, ground context and adapt in the build
- `2026-11-25` · caffeine · [`ea0c42d`](https://github.com/devscafecommunity/caffeine/commit/ea0c42d9c63bf53c3a44c841d745fbfd2f04a196) World Composer C ABI v28: caffeine\_world\_build and Rust bindings
- `2026-11-25` · caffeine · [`6bdba7c`](https://github.com/devscafecommunity/caffeine/commit/6bdba7c6b69aaa6d1cfad82df4fc5cf3d66b93d0) World Composer C4: .cinst instance bake and persistent bake cache
- `2026-11-25` · caffeine · [`a44531d`](https://github.com/devscafecommunity/caffeine/commit/a44531d5aee9e09bd4b37c2d34e0103071f23685) World Composer C3 v2: adapt param.\<name\> drives nature bake parameters
- `2026-11-25` · caffeine · [`3a21df5`](https://github.com/devscafecommunity/caffeine/commit/3a21df5d610d9bcac67dcb2525abf70cb4d27aba) World Composer C4: World Instances component draws a .cinst bake
- `2026-11-25` · caffeine · [`d4acc89`](https://github.com/devscafecommunity/caffeine/commit/d4acc89b3f032ba3054a1127b5636f0a61486716) Nature: exposed parameters and bake\_nature\_instance for the World Composer
- `2026-11-25` · caffeine · [`a4b0a1f`](https://github.com/devscafecommunity/caffeine/commit/a4b0a1f12405a17c3be9583410d5a5522f76100c) Doppio: World Composer tab (C5), World recipe kind, build, prefab, overrides
- `2026-11-25` · caffeine · [`e3fe8ea`](https://github.com/devscafecommunity/caffeine/commit/e3fe8eaf9926bfe758fa1daf698a6348d9d33d61) Bump caffeine-website: World Composer docs, PT mirror and captures
- `2026-11-25` · caffeine · [`7898114`](https://github.com/devscafecommunity/caffeine/commit/78981146fe4826ecbc8ef71343c4020bf4ea8d1f) Doppio World tab: remove brush, lakes, carving on cache hits, large-world test
- `2026-11-25` · caffeine-website · [`cdc3aa7`](https://github.com/devscafecommunity/caffeine-website/commit/cdc3aa7c412f40e31ade568a0a6c25d1e536181b) docs: World Composer built (C0-C6), PT mirror, guides linked, captures
- `2026-11-25` · caffeine · [`0acd479`](https://github.com/devscafecommunity/caffeine/commit/0acd479980c9039923b0a92fb7a575d02c847a99) Rebuild
- `2026-11-25` · caffeine-website · [`272691f`](https://github.com/devscafecommunity/caffeine-website/commit/272691f08208f88c9ba91b7acd87294805287468) update docs
- `2026-11-26` · caffeine · [`4c3e3c5`](https://github.com/devscafecommunity/caffeine/commit/4c3e3c5a21646ef75460cd26823fe5d93734801b) World Composer: node graph of the composition, fix nature\_variants\_with borrow
- `2026-11-26` · caffeine-website · [`117e3e1`](https://github.com/devscafecommunity/caffeine-website/commit/117e3e1e0b68afbc3d34b07b9ebf8c42c54be931) Docs IA: put Doppio, the engine and the ecosystem each in one place
- `2026-11-26` · caffeine · [`bd64e56`](https://github.com/devscafecommunity/caffeine/commit/bd64e56351e634f61a8bcf745d7f1e85722081b2) Bump caffeine-website: docs IA rework (Doppio/Engine/Ecosystem groups)
- `2026-11-26` · caffeine-website · [`3c840a8`](https://github.com/devscafecommunity/caffeine-website/commit/3c840a86344c21fd6de29fa62b095df2acc710f9) world-composition.md: bump last-updated date for the Graph section
- `2026-11-26` · caffeine · [`59c2880`](https://github.com/devscafecommunity/caffeine/commit/59c288012f95e3c69c922aebed400c3356b92ea9) Bump caffeine-website: world-composition.md date
- `2026-11-26` · caffeine-website · [`e4a4f20`](https://github.com/devscafecommunity/caffeine-website/commit/e4a4f20c51111cb5d35ead5db067d4cd9b8258fb) Fix: hero/tour overflow off-screen on phones and small tablets
- `2026-11-26` · caffeine · [`d9882d4`](https://github.com/devscafecommunity/caffeine/commit/d9882d460cd0fa4fab840e7dca13fd845e94d6dc) Bump caffeine-website: fix mobile hero/tour grid overflow
- `2026-11-27` · caffeine-website · [`6a924c6`](https://github.com/devscafecommunity/caffeine-website/commit/6a924c6c52f9a2c6705967bb8948bf0b02a4d377) Docs: terrain editing phase 5.1 (masks) and 5.2 (roads and rivers)
- `2026-11-27` · caffeine · [`1982bab`](https://github.com/devscafecommunity/caffeine/commit/1982baba523263569b06ef6b2c148823fe9ca528) Terrain editing (Phase 5.1, 5.2): painted masks, roads and rivers by spline, Go to Panel, grouped View menu

### Dezembro de 2026 (81 commits)

- `2026-12-06` · caffeine-website · [`b87ea7c`](https://github.com/devscafecommunity/caffeine-website/commit/b87ea7c829fecb7003afd86039a2b7cf4a71cf45) Bump dompurify from 3.4.18 to 3.5.1
- `2026-12-15` · caffeine · [`dfbc149`](https://github.com/devscafecommunity/caffeine/commit/dfbc1495b7a43da1654d10a35756670cef8437f3) Terrain vegetation on the GPU: compute culling, indirect draws, LOD, shadows
- `2026-12-15` · caffeine-website · [`db5f171`](https://github.com/devscafecommunity/caffeine-website/commit/db5f17191a4fe22a80480e6313805bf0d6134632) Docs: terrain vegetation on the GPU (culling, levels of detail, shadows)
- `2026-12-16` · caffeine-website · [`f02cf16`](https://github.com/devscafecommunity/caffeine-website/commit/f02cf160d6fd39b9485bca27b74f910d69229150) Docs: Nature Generator trees that grow like trees
- `2026-12-16` · caffeine · [`6e18f7f`](https://github.com/devscafecommunity/caffeine/commit/6e18f7f852e30d973b47e5600e697ae87574bcf2) Nature Generator: trees and shrubs that look like vegetation
- `2026-12-27` · caffeine · [`a449209`](https://github.com/devscafecommunity/caffeine/commit/a44920905d8427f52ef095b67d8c0be72b799abe) Nature Generator: Strata and Fracture nodes, Layered Cliff and Fractured Granite presets, build-cost report
- `2026-12-27` · caffeine · [`4791e52`](https://github.com/devscafecommunity/caffeine/commit/4791e52466fcf994b27680d86afd0a7e2bf9e4a1) Nature Generator: the Ancient Oak shows its trunk under the crown, the Birch is fuller
- `2026-12-27` · caffeine · [`8500489`](https://github.com/devscafecommunity/caffeine/commit/8500489c75730c94c43251fd65a899ff57f58e4c) Nature Generator: trees built in separate stages, wood, shoots and leaves with a material each
- `2026-12-27` · caffeine · [`eda6941`](https://github.com/devscafecommunity/caffeine/commit/eda6941584654e8f0433d6b7c5f6a989a40d8522) Forest benchmark scene, and the three engine faults it found
- `2026-12-27` · caffeine · [`854efb4`](https://github.com/devscafecommunity/caffeine/commit/854efb40a77f01067d57d684ee0518c0437a31de) Foliage and ground light: leaves the right way up, one sky for every surface, real albedo
- `2026-12-27` · caffeine-website · [`a9a46e4`](https://github.com/devscafecommunity/caffeine-website/commit/a9a46e475efb8f330d2f2074701f4751af9cecc3) Docs: example projects of the Project Manager
- `2026-12-27` · caffeine · [`a1d75e4`](https://github.com/devscafecommunity/caffeine/commit/a1d75e48f54fcbc3b151bd0d574aed1df6b0ba23) Example projects: the forest benchmark built with Doppio's own tools
- `2026-12-27` · caffeine · [`3f6d129`](https://github.com/devscafecommunity/caffeine/commit/3f6d12942c43425dd5b46dc22cb6161f81c711c6) Leaves with an anatomy: three levels of veins, relief, roughness, thickness and an underside
- `2026-12-27` · caffeine · [`ab48bff`](https://github.com/devscafecommunity/caffeine/commit/ab48bff1a1bd826b1564c8876f94eec6a6424e2e) Bark, ferns and grass of their own
- `2026-12-27` · caffeine · [`a107bea`](https://github.com/devscafecommunity/caffeine/commit/a107bea5751f238704676526b77283d2b249c9ab) Bark, library materials and leaves are nodes a developer can open and change
- `2026-12-27` · caffeine-website · [`d89e094`](https://github.com/devscafecommunity/caffeine-website/commit/d89e09493c8ec5c56617a2c8f694dc7321f9a33a) Docs: make your own foliage and ground
- `2026-12-27` · caffeine · [`f3fb270`](https://github.com/devscafecommunity/caffeine/commit/f3fb2703aca620e146cb38b6a35879ceb83b106d) Terrain layers wear whole materials, with relief
- `2026-12-27` · caffeine-website · [`206b311`](https://github.com/devscafecommunity/caffeine-website/commit/206b3110446cf380bbf862722369be876b6354d4) Docs: twig cards, real grass, fallen leaves
- `2026-12-27` · caffeine · [`9814df5`](https://github.com/devscafecommunity/caffeine/commit/9814df5d41c3e7044a080eb6a2282eac36db2d35) Twig cards, plant colours, and bark, litter and grass that look like the real thing
- `2026-12-27` · caffeine · [`a2d8352`](https://github.com/devscafecommunity/caffeine/commit/a2d835293fd208b0d1fa8be094cb6e058cd78c0c) Rock without cells, and leaves with a natural green
- `2026-12-27` · caffeine-website · [`de5f926`](https://github.com/devscafecommunity/caffeine-website/commit/de5f9260cb65a58365e61bb090989ea3a577e115) Docs: crown shape and broken rock
- `2026-12-27` · caffeine · [`ac0616b`](https://github.com/devscafecommunity/caffeine/commit/ac0616b8f6a88c76541ccd448a0a51ec9104aba8) Crowns of leaf masses, looser conifers, rock split along joints
- `2026-12-28` · caffeine-website · [`5710926`](https://github.com/devscafecommunity/caffeine-website/commit/5710926b1d4031038a7465ac0f68faa83709db6a) Docs: dark young twigs
- `2026-12-28` · caffeine · [`d33dafa`](https://github.com/devscafecommunity/caffeine/commit/d33dafab4e354a840f990fe4fdd6b2bc74334089) Darker ferns, dark birch twigs, thinner spruce limbs
- `2026-12-28` · caffeine · [`49e5803`](https://github.com/devscafecommunity/caffeine/commit/49e5803366deaf3f300ebfc44926753c5e96c57b) Bark with running ridges, fir sprays with needles all round, trees of all sizes
- `2026-12-28` · caffeine · [`c916806`](https://github.com/devscafecommunity/caffeine/commit/c916806d16dd4c9c09bede8fd5a4e543c6eac9f3) Ground without ghost projections or a visible grid; cut-out sheets lit from the side in view
- `2026-12-28` · caffeine-website · [`04096ae`](https://github.com/devscafecommunity/caffeine-website/commit/04096aebd6d0254388fc01a45394ad1743744db9) Docs: trunk runs into the crown
- `2026-12-28` · caffeine · [`72b18d0`](https://github.com/devscafecommunity/caffeine/commit/72b18d006d130eed607d27ea98eb5d73acd8cfb1) Oaks with an upright trunk, spruce limbs covered by their sprays
- `2026-12-28` · caffeine · [`93701cc`](https://github.com/devscafecommunity/caffeine/commit/93701ccfdb8819898dfabf09f56e2472d69eb984) Bark with furrows of all widths, leaf litter of one tone
- `2026-12-28` · caffeine-website · [`b86fbcd`](https://github.com/devscafecommunity/caffeine-website/commit/b86fbcd13da5c56403b8c3b2cb289afe74c5be9a) Docs: relief depth
- `2026-12-28` · caffeine · [`3b12baf`](https://github.com/devscafecommunity/caffeine/commit/3b12baf8589374d68b5e2711145bc0181cf5fed7) Relief that holds at every resolution, and a finish for natural materials
- `2026-12-28` · caffeine-website · [`cb19268`](https://github.com/devscafecommunity/caffeine-website/commit/cb192686694d6c99b0627dc32cf879f6ff977482) Docs: roughness of terrain layers
- `2026-12-28` · caffeine · [`bf6fed0`](https://github.com/devscafecommunity/caffeine/commit/bf6fed00b26a37535e7d48038789998214a19628) Ground that shines or stays matt by its material (C ABI 36)
- `2026-12-28` · caffeine-website · [`85242ed`](https://github.com/devscafecommunity/caffeine-website/commit/85242ed472693eddc6acdd137f5e27bc9a4babe2) Docs: Bark Flakes
- `2026-12-28` · caffeine · [`3a426b3`](https://github.com/devscafecommunity/caffeine/commit/3a426b3ef3e24411417450de8e67b8e9ca288c8a) Bark made of broken plates lying over each other
- `2026-12-28` · caffeine · [`5263d6a`](https://github.com/devscafecommunity/caffeine/commit/5263d6aff17d43718c6a72a5c2f003088f527f58) Oak bark with furrows that run on, litter with natural moss
- `2026-12-28` · caffeine · [`db1ee0d`](https://github.com/devscafecommunity/caffeine/commit/db1ee0d5f4351f629062fb41618371959b2bdbb8) Hollows in shade, not in black
- `2026-12-28` · caffeine-website · [`a9cab50`](https://github.com/devscafecommunity/caffeine-website/commit/a9cab500841dc19b1c139c80fd1fb6fbb0bc6b94) Docs: ground bounce
- `2026-12-28` · caffeine · [`ed6d193`](https://github.com/devscafecommunity/caffeine/commit/ed6d1936db56751609ebe786b3499ecda755eb93) Light from below comes from the ground (Skybox: Ground Bounce, Ground Color)
- `2026-12-28` · caffeine · [`609c2a5`](https://github.com/devscafecommunity/caffeine/commit/609c2a5ffd94ee9212bd46cb83b8e2b581cf1961) Painted ground keeps to its own relief
- `2026-12-28` · caffeine-website · [`bcaaf38`](https://github.com/devscafecommunity/caffeine-website/commit/bcaaf38e893f49825a626b3952752996161c5381) Docs: relief depth of terrain layers
- `2026-12-28` · caffeine · [`5e269bd`](https://github.com/devscafecommunity/caffeine/commit/5e269bd5059dc298b3731fa7101ceb19d3ee8d64) Ground with volume near the camera (C ABI 37)
- `2026-12-28` · caffeine · [`a79238b`](https://github.com/devscafecommunity/caffeine/commit/a79238b598d728aafcc4ab13527f6e6e04934ac1) Test: a twig atlas bakes to a card picture
- `2026-12-28` · caffeine-website · [`ce2897e`](https://github.com/devscafecommunity/caffeine-website/commit/ce2897e36c8a8ae810a3d654c08512e6e06a0872) Docs: canopy shade
- `2026-12-28` · caffeine · [`6c34d97`](https://github.com/devscafecommunity/caffeine/commit/6c34d971949cfb902e31c3bfb40c98300531daa5) Trees shade the sky's light below them (Skybox: Canopy Shade, Canopy Color)
- `2026-12-28` · caffeine-website · [`e879e92`](https://github.com/devscafecommunity/caffeine-website/commit/e879e9222e4f1ee9cd71e3c9ca759086689d87a6) Docs: uneven bark furrows
- `2026-12-28` · caffeine · [`6493c45`](https://github.com/devscafecommunity/caffeine/commit/6493c450af43d9cefa25a0a17ed6ec362c8f41a8) Oak ridges of uneven width, scaled spruce bark, a trail without repeated blots
- `2026-12-28` · caffeine-website · [`93c83fd`](https://github.com/devscafecommunity/caffeine-website/commit/93c83fd5a6890d89af5f7cd3df03b2e69ce501b5) Docs: covering litter with real leaves near the camera
- `2026-12-28` · caffeine · [`ababd68`](https://github.com/devscafecommunity/caffeine/commit/ababd6826a30650f85466bb200549eaac1a12a45) Forest: a carpet of real leaves around the camera
- `2026-12-28` · caffeine · [`f737c82`](https://github.com/devscafecommunity/caffeine/commit/f737c8214976a5b54758f915b91330ed8d64a1e4) Forest: damp stretches painted along the path
- `2026-12-28` · caffeine-website · [`5113e07`](https://github.com/devscafecommunity/caffeine-website/commit/5113e079a7b78f0bd08f471e98b8604c5232d34b) Docs: glowing materials light the scene, the Light Room example
- `2026-12-28` · caffeine · [`970311e`](https://github.com/devscafecommunity/caffeine/commit/970311e99ae53e44af35f97da1d63de1348a2cf7) Photon: glowing materials light the scene; Light Room example
- `2026-12-28` · caffeine-website · [`f6a28e0`](https://github.com/devscafecommunity/caffeine-website/commit/f6a28e0218c3c9947fc427b40aabc68b3efcd0b3) Docs: area lights
- `2026-12-28` · caffeine · [`b03edfb`](https://github.com/devscafecommunity/caffeine/commit/b03edfb60638d1c4d2d5d511e707e08fcb9fd3f7) Area lights: rectangles with soft shadows (Create Entity \> Area Light)
- `2026-12-28` · caffeine · [`87943dd`](https://github.com/devscafecommunity/caffeine/commit/87943dd81d1715e0f3af95463ed7f6f0481e4b74) Shadow maps store their depth per pixel: light no longer leaks through large walls
- `2026-12-28` · caffeine-website · [`b94b581`](https://github.com/devscafecommunity/caffeine-website/commit/b94b581c7f7ce0088e81e3cfb8b750650a1480e2) Docs: color grading guide
- `2026-12-28` · caffeine · [`100ea41`](https://github.com/devscafecommunity/caffeine/commit/100ea412b952ccef09263103149d75b71f229c83) Color grading: shadows, midtones, highlights, .cube tables and a Color Grading tab
- `2026-12-28` · caffeine-website · [`b7467d6`](https://github.com/devscafecommunity/caffeine-website/commit/b7467d6b22c308aafe9895abdccdbbe94e8661b2) Docs: light rays in the fog and the Sun Hall example
- `2026-12-28` · caffeine · [`ec51286`](https://github.com/devscafecommunity/caffeine/commit/ec5128698df8e78400380336ed7226884f7034cd) Light rays in the fog, and no sky light inside closed rooms
- `2026-12-28` · caffeine-website · [`d343a1b`](https://github.com/devscafecommunity/caffeine-website/commit/d343a1b6b88edbe6bc09a0e780e8ecfefea06c35) Docs: Photon reflections and the sun through narrow openings
- `2026-12-28` · caffeine · [`90e608b`](https://github.com/devscafecommunity/caffeine/commit/90e608bd1a8d918032a2aef9b73a2ed202c1a4cd) Photon reflections: surfaces mirror the lit scene, on the screen and off it
- `2026-12-28` · caffeine · [`40654fa`](https://github.com/devscafecommunity/caffeine/commit/40654faff65281d5e2972bae6c7da5f67a5013b5) Meshes in memory are found without searching the disk
- `2026-12-28` · caffeine-website · [`ddb1f2b`](https://github.com/devscafecommunity/caffeine-website/commit/ddb1f2b9f3dec4999d6ddac15d4cfafdb82664f5) Docs: the Forest example turns on shadows and color grading
- `2026-12-28` · caffeine · [`91e43a6`](https://github.com/devscafecommunity/caffeine/commit/91e43a6e3aae7996dcf089a651d06730cb8d335e) Forest example: light tuned with the sun's shadows on (version 23)
- `2026-12-28` · caffeine-website · [`d44121c`](https://github.com/devscafecommunity/caffeine-website/commit/d44121ccac5b47f8373fbb1d53b099ee8e426498) Docs: loose leaves and grass are thinned with distance
- `2026-12-28` · caffeine · [`60fb450`](https://github.com/devscafecommunity/caffeine/commit/60fb45026cfb872fc201debf0697c4f39e794301) Vegetation levels of detail thin loose leaves, twigs and grass
- `2026-12-28` · caffeine-website · [`298ae57`](https://github.com/devscafecommunity/caffeine-website/commit/298ae57bfc8baab1c7d71488b719797d172914bb) Docs: plant detail at a distance
- `2026-12-28` · caffeine · [`c644e7c`](https://github.com/devscafecommunity/caffeine/commit/c644e7c2c898364be0d897caebac7d9052e931f1) Plant detail at a distance: a scene setting in the Performance tab
- `2026-12-28` · caffeine-website · [`e8d0ec5`](https://github.com/devscafecommunity/caffeine-website/commit/e8d0ec515ae520ca40c39773dd8e22510ded982e) Docs: plants draw their depth before their light
- `2026-12-28` · caffeine · [`1aba29c`](https://github.com/devscafecommunity/caffeine/commit/1aba29cb84dc28b21eaacb245981b4395cae34fc) Terrain plants draw their depth first and light only what is in sight
- `2026-12-28` · caffeine-website · [`ee796bc`](https://github.com/devscafecommunity/caffeine-website/commit/ee796bc698fe1d2b6bacdcace11c182878793023) Docs: distant sun shadows are kept between frames
- `2026-12-28` · caffeine · [`e0b1cf6`](https://github.com/devscafecommunity/caffeine/commit/e0b1cf658022cdce2497b391b42a3a7301d40e9d) Distant sun shadows are kept while only the camera moves
- `2026-12-28` · caffeine-website · [`f487ca2`](https://github.com/devscafecommunity/caffeine-website/commit/f487ca271eb077c4a3f4879f7e6df600f42f530a) Docs: levels of detail and textures are prepared on threads
- `2026-12-28` · caffeine · [`4c9ccb2`](https://github.com/devscafecommunity/caffeine/commit/4c9ccb24dd8b614d1d85f7a874b7ddac76c10bca) No more stops when new plants come into view
- `2026-12-28` · caffeine · [`79f9c26`](https://github.com/devscafecommunity/caffeine/commit/79f9c265d50d82f80f4710dcfdc0fab2336e7eb5) Engine crate: clippy clean
- `2026-12-29` · caffeine-website · [`b878348`](https://github.com/devscafecommunity/caffeine-website/commit/b878348e8d595115ef64ce85a124c805655794e7) Docs: archive stale plans, sub-group Doppio, refresh its README
- `2026-12-29` · caffeine · [`a39609e`](https://github.com/devscafecommunity/caffeine/commit/a39609e7e9e87a2a85e38f5b3ffb3ed54f25e4f4) Bump caffeine-website: organize and refresh docs (archive, Doppio sub-groups)
- `2026-12-29` · caffeine-website · [`5f4a0a9`](https://github.com/devscafecommunity/caffeine-website/commit/5f4a0a9503c7666caec7110484b62889f2aadc53) docs(scripting): guias, problemas conhecidos e referência atualizada
- `2026-12-29` · caffeine · [`012589c`](https://github.com/devscafecommunity/caffeine/commit/012589cf30f7d5ccd98fcb3fbc62d62f84f676b3) Coverage map: every part of the project, scored and checked by CI
- `2026-12-29` · caffeine-website · [`a00d5e8`](https://github.com/devscafecommunity/caffeine-website/commit/a00d5e8f145f00fc5bdcc154cb8b6805cb5ff86f) docs: mapa de cobertura (heatmap gerado pelo motor)
- `2026-12-29` · caffeine · [`d86941b`](https://github.com/devscafecommunity/caffeine/commit/d86941be14b860c079b90d89dff1ba7af6802de4) Bump caffeine-website: scripting docs and the coverage map page

## Como esta página é construída

Gerada por `scripts/generate-changelog.py` no repositório do motor: os marcos vêm de `scripts/changelog/milestones.json` e o histórico vem do git. Não editar à mão.

