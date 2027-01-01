# Pintar vegetação num terreno

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Estável</span>
  <span class="doc-badge">Doppio</span>
  <span>Última atualização: <time datetime="2027-01-01">2027-01-01</time></span>
  <a href="https://github.com/devscafecommunity/caffeine/blob/main/doppio/crates/ui/src/uikit/panels/terrain_vegetation.rs">Código</a>
</div>

<p class="doc-lede">O separador Terrain Vegetation funciona como um seletor de cores: constrói uma árvore, uma planta ou uma rocha com nós, escolhe-a na paleta e pinta-a no chão. O motor arruma as plantas onde pintou, com espaço entre elas.</p>

Nada se coloca sozinho num terreno. Uma espécie cresce onde o pincel cobriu o chão e em mais lado nenhum; o que fica guardado é
onde ela vive, e as suas plantas vêm de uma seed. Um mundo inteiro criado por regras é trabalho do
[World Composer](../world-composition.md), não deste separador.

<figure class="doc-figure">
  <img src="../../images/doppio/vegetation/forest-edge.png" alt="O exemplo Forest visto do lado aberto: o bosque acaba onde o pincel parou" loading="lazy">
  <figcaption>O exemplo Forest visto do lado aberto: o bosque acaba onde o pincel parou, e para lá dele só se pintou erva e pedras</figcaption>
</figure>

## 1. De um modelo para a paleta

| Maneira | O que faz |
|---|---|
| **Paint on terrain** no [Nature Generator](../generators/nature-generator-guide.md) | Guarda o modelo como receita, junta-o à paleta como espécie, define os seus números pelo tamanho do modelo e liga o pincel |
| **Add species** e depois **Recipe** | O mesmo à mão: escreva o caminho de um ficheiro `.generator.nature` do projeto; as variantes são feitas logo |
| **From selected asset** | Uma espécie a partir de uma mesh selecionada no painel Assets |

O **Paint on terrain** dá à espécie um ponto de partida pelo tamanho do modelo. Mude o que quiser em *Selected species*.

| Número | Começa como |
|---|---|
| **Per hectare** | As plantas ficam um pouco mais juntas do que a sua largura |
| **Room (m)** | Um quinto da largura: o espaço do tronco, não o da copa, por isso as copas tocam-se |
| **Priority** | Dez vezes o espaço: a planta maior fica primeiro com o lugar |
| **Drawn to (m)** | 40 vezes a altura, de 60 m a 400 m |

Pintar outra vez o mesmo modelo seleciona a sua espécie e refaz as variantes; não cria uma segunda.

## 2. Pintar

Ligue **Brush on**, selecione uma espécie e arraste no terreno. Um arrasto é um passo de undo. O espaço de trabalho **Nature**
(<kbd>Ctrl</kbd>+<kbd>3</kbd>) põe o Nature Generator ao lado deste separador, e o **Terrain** (<kbd>Ctrl</kbd>+<kbd>2</kbd>) junta-o às outras ferramentas de terreno.

| Ferramenta | O que faz |
|---|---|
| **Paint area** | Cobre o chão com a espécie selecionada: ela cresce aí, mais rala onde a tinta for mais fraca |
| **Clear area** | Tira a tinta, de uma espécie ou de todas (*Acts on*) |
| **Place by hand** | Coloca plantas soltas, *Per 100 m2*, para a árvore ou rocha que tem de ficar num sítio certo |
| **Erase**, **Scale**, **Rotate**, **Tint**, **Replace**, **Thin out** | Mudam as plantas debaixo do pincel, crescidas ou colocadas |

- **Strength** a meio enche o centro do pincel numa passagem. Um pincel fraco dá um crescimento ralo, e as passagens somam-se.
- <kbd>Ctrl</kbd> transforma *Paint area* em *Clear area* enquanto estiver premido; <kbd>[</kbd> e <kbd>]</kbd> mudam o tamanho.
- **Painted together with it** lista as outras espécies: marque algumas e um só traço deixa um bosque misto.
- Pintar o mesmo chão duas vezes não acrescenta nada. As plantas dependem da tinta e da seed, não dos traços.

## 3. O que decide onde fica cada planta

- O separador mostra a paleta, o pincel e a espécie selecionada. *Where it grows*, *How the ground changes it*,
  *Arrangement* e *Terrain* começam fechadas: clique num cabeçalho para abrir.
- **Per hectare** é a densidade com a tinta cheia e **Room** a distância que duas plantas guardam. Nada se sobrepõe.
- **Priority** decide quem fica com um lugar que duas espécies querem. Dê à planta maior a prioridade mais alta: com prioridades
  iguais, uma espécie densa como um feto fica com quase todo o espaço das árvores pintadas com ela.
- **Where it grows** guarda regras sobre declive, altura, curvatura e as máscaras do terreno. Valem dentro da tinta, por isso um
  bosque pintado por cima de um trilho continua fora do trilho.
- **Arrangement** guarda a seed. *Reseed* arruma as plantas de novo nos mesmos sítios pintados. *Bake selected* transforma as
  plantas crescidas de uma espécie em plantas soltas, que pode mover e editar uma a uma; *Re-derive selected* desfaz isso.

## 4. Espécies de cenas antigas

Uma espécie de uma cena feita antes da pintura, ou com `procedural 1` no ficheiro, cobre o terreno inteiro sozinha. A
paleta marca-a como *everywhere* e as suas definições oferecem **Grow only where painted**: depois disso não tem plantas até
ser pintada. Uma espécie marcada *by hand* só tem plantas soltas; o mesmo botão torna-a pintada.

## 5. Motor e ficheiros (C ABI 39)

| Peça | O que é |
|---|---|
| `CaffeineVegSpecies.procedural` | 0 só o que é colocado à mão, 1 em todo o lado que as regras deixem, 2 só onde foi pintada |
| `CAFFEINE_VEG_COVER`, `CAFFEINE_VEG_UNCOVER` | As duas ferramentas, num traço de `caffeine_session_terrain_veg_paint_begin` |
| `caffeine_session_terrain_veg_paint_also` | Mais uma espécie para o traço Cover que está aberto |
| `caffeine_session_terrain_veg_coverage` | A tinta de uma espécie, de 0 a 1, num ponto medido a partir do canto do terreno |

- A tinta é uma grelha de células de 2 m por espécie, guardada só nos blocos de 32 m que foram pintados: 256 bytes cada.
- Fica gravada no ficheiro `.terrainveg` do terreno (versão 2; os ficheiros antigos abrem como estavam).
- O exemplo Forest, com 14 espécies em 512 m, guarda 1,4 MB. As suas plantas não são guardadas.
- Remover uma espécie remove a sua tinta; o undo traz as duas de volta.

## 6. Agentes

| Ação | O que faz |
|---|---|
| `nature_paint_on_terrain` | O botão **Paint on terrain** |
| `terrain_vegetation_edit_species` com `painted` | Torna a espécie selecionada pintada, ou uma que cobre o terreno |
| `terrain_vegetation_set` com `tool` | `cover` e `uncover` são as duas ferramentas; `paint` é *Place by hand* |
| `terrain_vegetation_set` com `also` | `{ "species": índice, "on": bool }`: uma espécie pintada juntamente com a selecionada |
| `terrain_vegetation_stroke` | Um traço ao longo de pontos, com a ferramenta escolhida |

## 7. Limites

- Uma célula tem 2 m: não se consegue pintar um limite mais fino do que isso.
- A tinta em si não é desenhada. Vê-se onde vive uma espécie pelas suas plantas, por isso uma espécie sem mesh não mostra nada.
- O que o World Composer constrói é desenhado pelo seu próprio componente e não pode ser repintado com este pincel.
- Os flows headless não conseguem criar um terreno, por isso o separador é coberto por testes de harness e ações de agente, não por um flow.
- O exemplo Forest a 512 m desenha mais árvores do que a 256 m: cerca de 60 a 75 ms por imagem a partir do chão, em 1080p com sombras,
  e 110 a 130 ms acima das copas, numa GeForce RTX 2060 SUPER. A erva é desenhada até 60 m, o que se nota em terreno aberto.

## 8. Onde vive e como é testado

| Parte | Onde |
|---|---|
| A tinta e o crescimento | [`TerrainVegetation.cpp`](https://github.com/devscafecommunity/caffeine/blob/main/src/caffeine/terrain/vegetation/TerrainVegetation.cpp), [`VegetationStroke.cpp`](https://github.com/devscafecommunity/caffeine/blob/main/src/caffeine/terrain/vegetation/VegetationStroke.cpp) |
| O separador | [`terrain_vegetation.rs`](https://github.com/devscafecommunity/caffeine/blob/main/doppio/crates/ui/src/uikit/panels/terrain_vegetation.rs), [`terrainvegetation.rs`](https://github.com/devscafecommunity/caffeine/blob/main/doppio/crates/ui/src/windows/main/terrainvegetation.rs) |
| O exemplo | [`examples.rs`](https://github.com/devscafecommunity/caffeine/blob/main/doppio/crates/ui/src/windows/main/examples.rs), `paint_plants` |

- C++: `tests/test_terrain_vegetation.cpp` (`[cover]`) e `tests/test_capi.cpp`: uma espécie pintada cresce só dentro da tinta
  e sem sobreposições, um pincel fraco torna-a rala, um traço leva duas espécies, limpar, o ficheiro, undo.
- Crate do motor: a imagem mostra plantas só onde passou um traço.
- Doppio: uma espécie nova não coloca nada até ser pintada; **Paint on terrain** a partir de um modelo do Nature Generator; o
  exemplo Forest constrói-se a pintar e verifica a tinta de cada espécie.

## 9. Relacionado

- [Nature Generator](../generators/nature-generator-guide.md): construir os modelos.
- [Vegetação do terreno na GPU](terrain-vegetation-gpu.md): como as plantas são desenhadas.
- [Composição de mundos](../world-composition.md): mundos inteiros criados por regras.
- [Projetos de exemplo](../example-projects.md): a Forest.
