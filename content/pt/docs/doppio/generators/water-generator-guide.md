# Water Generator: corpos de água construídos com nós

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Estável</span>
  <span class="doc-badge">Doppio</span>
  <span>Última atualização: <time datetime="2027-01-01">2027-01-01</time></span>
</div>

<p class="doc-lede">Monte lagos, rios, mares e tempestades a partir de um grafo de nós e coloque-os como uma superfície de água animada do motor.</p>

O separador **Water** (menu View, junto a Nature) constrói lagos, rios, mares e tempestades a partir de um **grafo de nós**
e coloca-os na cena como uma superfície de água animada do motor. Substitui o antigo bloco fixo de ondas de vento:
as ondas são agora *dados* que se montam, e as mesmas ondas conduzem a pré-visualização do editor, a malha do motor e
as consultas de gameplay (`water_height`, para objetos flutuantes).

<figure class="doc-figure">
  <img src="../../images/doppio/water/ui/water-storm.png" alt="O separador Water com o grafo Storm" loading="lazy">
  <figcaption>O separador Water com o grafo Storm</figcaption>
</figure>


<figure class="doc-figure">
  <img src="../../images/doppio/water/water-presets.png" alt="Os oito presets sobre um fundo de areia em declive, desenhados pelo motor" loading="lazy">
  <figcaption>Os oito presets sobre um fundo de areia em declive, desenhados pelo motor. As águas que ficam sobre chão que
  se pode ver mostram-no na parte rasa; os dois mares mantêm o aspeto que tinham.</figcaption>
</figure>

<figure class="doc-figure">
  <img src="../../images/doppio/water/water-storm.gif" alt="O preset Storm em movimento: ondas altas e íngremes a deslocarem-se pela superfície" loading="lazy">
  <figcaption>O preset Storm em movimento. As ondas são deslocadas na GPU (<code>water.vert</code>) a partir da lista de ondas, por isso a
  superfície é uma grelha plana e a taxa de fotogramas não depende de quantas ondas o grafo tem (até 16). Gerado por
  <code>./scripts/render-world-docs.sh</code>.</figcaption>
</figure>


## 1. Como funciona um grafo

Duas portas tipadas (duas cores); uma ligação só liga portas do mesmo tipo e nunca fecha um ciclo:

| Porta | Transporta |
|---|---|
| **Waves** | uma lista de ondas de Gerstner (direção, comprimento de onda, amplitude, steepness, fase) |
| **Look** | o **Water Material**: cor, opacidade (baixa = límpida), roughness e limiar de espuma |

| Categoria | Nós |
|---|---|
| Waves | **Gerstner Wave** (uma onda explícita), **Wind Sea** (um espetro a partir da velocidade do vento, direção, dispersão e choppiness), **Swell** (trens longos e regulares vindos de longe), **Ripples** (ondas curtas de muitas direções) |
| Modifiers | **Merge Waves** (até quatro fontes; mantém as 16 mais fortes), **Scale Waves** (amplitude, comprimento de onda, choppiness, rotação) |
| Look | **Water Material** |
| Output | **Output**: tamanho X/Z, nível da água, profundidade, resolução da malha, escala de tempo, seed, clareza, espuma da margem |

A interação é a mesma dos outros geradores: paleta à esquerda, canvas ao centro, parâmetros e
a **Surface preview** animada à direita. O undo/redo cobre todas as edições, *Export* escreve
`Water/<name>.generator.water` (uma receita que envolve o texto `CAFWATER1` / `WATERGRAPH1`), **Place in scene** cria
a entidade. A pré-visualização é um render vertical da mesma soma de Gerstner que o motor anima (vertentes iluminadas pelo sol, um
reflexo de céu de Fresnel, espuma onde as cristas se comprimem); é uma pré-visualização de forma, não o shading final.

## 1b. A água tem sempre o seu material

A água não pode existir sem material: a porta **Material** do Output precisa de um nó **Water Material**, e um grafo
sem ele não é construído ("The water has no material: wire a Water Material node..."). **Place in scene** escreve
esse nó como um asset real do projeto, `Water/<name>.mat` (cor e opacidade, roughness, uma refletância base baixa, um
clearcoat fino, transmissão e o índice de refração da água, alpha blend), e atribui-o à entidade de água, de modo que o
material fica visível no painel Assets e editável no separador **Material** como qualquer outro. O motor desenha a
água com o material da entidade sempre que existe um (sem material recorre a um aspeto de água incorporado).
Colocar outra vez regenera o `.mat` a partir do nó; mantenha as suas edições atribuindo depois o seu próprio material.

## 1c. Água sobre o chão: clareza e espuma da margem

Dois números do nó **Output** dizem o que a água faz onde fica sobre o chão. São ambos metros e, a 0, estão ambos
desligados.

| Número | O que faz |
|---|---|
| **Clarity (m)** | Até onde se vê dentro da água. O chão vê-se através da água rasa, desviado pela refração, e perde-se na funda, onde a cor do Water Material toma conta. À distância da clareza resta um décimo do chão. As cores que a água não tem vão primeiro: água azul-esverdeada põe o fundo azul-esverdeado antes de o esconder. |
| **Shore foam (m)** | A profundidade de água que leva espuma onde encontra o chão. A faixa avança e recua ao longo da margem e desfaz-se em renda para o lado da água aberta. A água parada não tem: um lago fica a 0. |

<figure class="doc-figure">
  <img src="../../images/doppio/water/lake-shallows.png" alt="O exemplo Lake visto de cima da água rasa: seixos vistos através da água, perdidos em azul-esverdeado mais adiante" loading="lazy">
  <figcaption>O exemplo Lake visto de cima da água rasa, com uma clareza de 5 m: os seixos do fundo veem-se bem sob um metro de
  água e desaparecem sob cinco.</figcaption>
</figure>

1. Selecione o nó **Output** e defina **Clarity (m)**: cerca de 0,5 para um pântano, 5 para um lago, 25 para uma piscina.
2. Dê a um mar, a um rio ou a uma lagoa um **Shore foam (m)** de 0,1 a 0,3.
3. **Place in scene.** A água que já está na cena tem os mesmos dois números no Inspector, como **Clarity** e **Shore Foam**
   do seu componente de água.

Com clareza, a água espelha como a água espelha: um quinquagésimo do que está por cima quando vista de cima, quase tudo em
ângulo rasante. A 0 mantém o aspeto que sempre teve, que espelha muito mais de cima e dá a profundidade só pelo ângulo de
visão. A água funda com clareza é por isso mais escura do que a mesma água sem ela, e precisa de um céu para espelhar: numa
cena sem Sky fica quase preta.

## 2. Porque é modular e barato

* **As ondas são a unidade de trabalho.** Um mar é um punhado de ondas bem escolhidas, não uma textura nem uma simulação. O
  motor avalia no máximo **16 ondas explícitas** numa malha com deslocamento de vértices, por isso o custo é
  `vértices x ondas` independentemente de como as construiu. *Merge* mantém as mais fortes; o limite de estabilidade
  de Gerstner (`sum(Q k A) < 1`, as cristas nunca se dobram sobre si próprias) é imposto pelas fontes e testado.
* **Um só modelo para tudo.** Lago, rio, piscina e oceano diferem apenas no grafo e no Output: um rio são duas
  ondas esticadas ao longo do fluxo mais ondulações cruzadas; uma tempestade é um espetro movido a vendaval mais uma swell alta.
* **O gameplay pode amostrá-la.** `caffeine_session_water_height(entity, x, z)` devolve a altura da
  superfície simulada, por isso barcos e objetos flutuantes seguem as mesmas ondas que vê.
* **Consciente da malha.** Uma malha de vértices não consegue mostrar uma onda mais curta do que cerca de três das suas células. Em vez de fazer aliasing
  em padrões aos blocos, essas ondas são **atenuadas** (entre 2.5 e 4 células) e o separador diz quantas.
  O detalhe fino precisa de uma *Mesh resolution* mais alta (até 256), de um corpo mais pequeno ou de ondas mais longas.

## 3. Presets

| Grupo | Presets |
|---|---|
| Still | **Calm Lake**, **Pond**, **Swimming Pool** |
| Coast | **Tropical Lagoon** |
| Inland | **River**, **Swamp** |
| Sea | **Open Sea**, **Storm** |

Cada um é um grafo que pode abrir e editar. Propriedades testadas: todos os presets produzem água válida, a tempestade é
mais alta do que o mar, que é mais alto do que o lago, um mar mais tempestuoso tem um limiar de espuma mais baixo, as seeds alteram
as ondas, e nenhum preset contém uma onda que a sua malha não consiga mostrar.

As águas que ficam sobre chão que se pode ver têm clareza: **Swamp** 0,4 m, **Pond** 0,8 m, **River** 2,5 m, **Calm Lake**
6 m, **Tropical Lagoon** 14 m e **Swimming Pool** 25 m; River e Tropical Lagoon têm também espuma da margem. **Open Sea** e
**Storm** deixam as duas a 0.

## 4. Lado do motor (C ABI v7)

* `NaturalFluidComponent` ganhou `customWaveCount` e `customWaves[16][6]`, **acrescentados** no fim: cenas
  mais antigas carregam sem alterações (o serializador copia o prefixo comum) e há testes a cobri-lo. Com ondas personalizadas o
  componente usa-as em vez do espetro de vento gerado (`WaveSettings::explicitWaves`; a relação de
  dispersão preenche a frequência angular em falta).
* `CaffeineWater` (POD, até 16 `CaffeineWaterWave`) com `caffeine_session_set_water`,
  `caffeine_session_water` e `caffeine_session_water_height`. A crate Rust `doppio-engine` encapsula-os como
  `Water`, `WaterWave`, `Engine::set_water/water/water_height`.
* `caffeine_session_tick` agora avança os fluidos naturais, e o editor faz tick do motor enquanto uma superfície de água está
  na cena, por isso a superfície anima no viewport (a aplicação runtime já o fazia).
* **As ondas correm na GPU.** A superfície era reconstruída no CPU a cada fotograma (uma grelha de 256 x 256 amostrada
  contra 16 ondas, normais incluídas, e depois enviada de novo: cerca de **28 ms por fotograma** a 256 x 256). Agora um
  mar analítico é uma **grelha plana enviada uma só vez**; `water.vert` avalia a soma de Gerstner (a mesma matemática de
  `WaveField::sample`, por isso `water_height` concorda com o que vê) e o custo de CPU por fotograma é praticamente zero.
  A caixa de culling é alargada pela amplitude das ondas e pela choppiness (`MeshGeometryComponent::boundsPadding`).
  As superfícies com **física de águas rasas** ou com mais de 16 ondas mantêm a malha no CPU, como antes.
* **Aspeto da água no shader** (`scene_lit.frag`, ativado para superfícies de água): duas camadas de **normais de ondulação**
  procedimentais que desaparecem com a distância (o detalhe fino e caótico que uma malha deslocada não consegue mostrar),
  **cor de profundidade** (águas rasas turquesa ao olhar para baixo, azul profundo em ângulos rasantes), **whitecaps** a partir do
  Jacobiano das ondas (cristas que se comprimem), quebrados por ruído, e brilhos do sol vindos das ondulações na
  superfície polida. O corpo continua a ser o caminho PBR transparente com o F0 baixo reajustado e o clearcoat fino.
* **A água como volume (C ABI v40).** `NaturalFluidComponent` ganhou `clarity` e `shoreFoam`, acrescentados no fim como as
  ondas, por isso as cenas mais antigas carregam com os dois a 0. `CaffeineWaterDepth` transporta-os por
  `caffeine_session_set_water_depth` e `caffeine_session_water_depth`; é uma estrutura à parte, para `CaffeineWater` manter
  o tamanho. O crate Rust tem-nos como `Water::clarity` e `Water::shore_foam`, definidos e lidos com a água.
* **Como a profundidade é desenhada.** Antes da passagem das coisas transparentes, o renderer guarda uma cópia da cor e da
  profundidade da cena opaca; a água com um dos números acima de 0 é desenhada nessa passagem. Para cada píxel o shader
  mede a água entre a superfície e o chão ao longo do raio de visão, desvia a leitura pela refração e mistura o chão com a
  cor iluminada da água por `exp(-absorção x caminho)`, uma absorção por canal de cor, tirada da cor da água. A
  profundidade só é copiada enquanto houver água dessas à vista.

### Artefactos que foram corrigidos (e porque não podem voltar)

<table class="doc-table">
  <thead><tr><th>O que se via</th><th>Causa</th><th>Correção e salvaguarda</th></tr></thead>
  <tbody>
    <tr>
      <td>Linhas finas, retas e brilhantes a formar uma grelha sobre a água</td>
      <td>As normais das ondulações vinham de ruído de <em>valor</em> com mistura suave. A sua inclinação é exatamente zero ao longo de cada linha da rede, por isso cada linha é uma faixa plana, brilhante como um espelho, num campo de ondulações inclinadas.</td>
      <td>As ondulações usam agora <strong>ruído de gradiente (Perlin)</strong> com um hash inteiro, com cada oitava rodada para que duas redes nunca se alinhem. Já não resta nenhuma linha sem inclinação.</td>
    </tr>
    <tr>
      <td>Grandes manchas pretas suaves com bordas duras e recortadas (muito visíveis na Storm)</td>
      <td>O traço de reflexo em espaço de ecrã da água lia a profundidade e a cor do fotograma anterior. A água não escreve profundidade, por isso o traço acertava em píxeis antigos ou pretos, e a borda da mancha seguia o limite do ecrã.</td>
      <td>A água não tem <strong>nenhum reflexo em espaço de ecrã</strong>: reflete apenas o céu/probe. A direção do espelho também é mantida acima do horizonte (<code>R.y = abs(R.y)</code>) para que uma ondulação inclinada nunca amostre a metade escura do ambiente, a do chão. Salvaguarda: <code>storm_water_has_no_dark_reflection_patches</code> desenha o mar e depois a tempestade e verifica que os 5&nbsp;% mais escuros do fotograma ficam dentro de 72&nbsp;% da mediana (era 64&nbsp;% antes da correção, 81&nbsp;% depois).</td>
    </tr>
    <tr>
      <td>Cristas que se dobram sobre si próprias</td>
      <td><code>Scale</code> (choppiness acima de 1) e <code>Merge</code> podem fazer <code>sum(Q&nbsp;k&nbsp;A)</code> passar de 1.</td>
      <td>A lista final de ondas é escalada para que <code>sum(Q&nbsp;k&nbsp;A) &le; 0.95</code>, tanto no editor (<code>limit_total_steepness</code>) como no motor para ondas criadas à mão (<code>WaveField::configure</code>). Salvaguarda: um teste C++ com oito ondas demasiado íngremes verifica que o Jacobiano e a normal se mantêm positivos numa grelha de pontos.</td>
    </tr>
  </tbody>
</table>

O compromisso: como a água não tem reflexo em espaço de ecrã, os objetos dentro da água ainda não são espelhados nela. Uma passagem de reflexo planar para a água é a forma de os obter (indicada abaixo).

## 5. Agentes e scripting

O separador é um painel como os outros (`editor.pane.water_generator`, ids `watergen.*`). Headless: fixture
`water` (`reset` aceita um `preset`, por exemplo `Storm`); não é preciso motor para o grafo e a pré-visualização. A colocação
e a animação são cobertas por testes com o motor.

## 6. Limites e roadmap

### Alvos de referência e o que dizem sobre a distância a percorrer

Quatro referências enquadram o ponto a que a água tem de chegar. São contexto, não assets: as imagens não estão guardadas aqui.

1. **Um bloco esculpido de mar estilizado** (cristas em camadas, dobradas, brilhantes, de turquesa a azul). A água real
   **não é uniforme**: as ondas ultrapassam-se, ficam mais íngremes, dobram-se e quebram umas contra as outras, e a cor muda com
   a profundidade e o ângulo. Os nossos grafos são uma *soma de 16 ondas de Gerstner regulares*, o que é suave e periódico; à
   distância lê-se como um padrão que se repete. Precisa de energia irregular e sem repetição: um espetro real com
   muitos mais componentes (FFT), amplitude e direção guiadas por ruído que variam no espaço, grupos de ondas,
   e rebentação/espuma onde as cristas se dobram.
2. **Um corte de piscina com caustics** (padrões de luz brilhantes em forma de rede no chão e nas paredes, uma esfera
   a flutuar na superfície). A água é um **volume**: a luz interessante acontece *por baixo* da superfície, por isso
   precisa de **absorção, refração e caustics baseadas na profundidade**, além de paredes e um chão que as recebam.
3. **Um pato de borracha numa superfície simulada, anotado**: *water simulation, object interaction, reflection,
   god rays, shadow, caustic*. Estas são as camadas que um sistema completo tem, e os objetos tanto flutuam como
   **perturbam a água**. Isso é acoplamento nos dois sentidos (deslocamento e impulsos dos corpos para o
   height field), que o solver de águas rasas do motor pode fornecer.
4. **Uma ondulação vista de cima, causada por um impacto** (anéis concêntricos que interferem, filamentos de caustics, uma
   borda mais brilhante). As ondulações são **uma simulação, não uma soma de ondas fixas**: espalham-se a partir de um ponto, refletem-se nas margens,
   interferem e desvanecem. As ondas de Gerstner não as conseguem fazer; um **solver de height field** (águas rasas ou uma
   equação de onda numa grelha) conduzido por gotas e objetos em movimento consegue.

O que isto muda no roadmap, por ordem:

* **Caos antes do polimento.** Adicionar ondas *com variação espacial* e *sem repetição*: um **nó de oceano FFT/espetro**
  com várias centenas de componentes, **amplitude e direção moduladas por ruído** (para que dois troços nunca sejam
  iguais), **grupos de ondas** e **espuma de rebentação**. Um Wind Sea feito à mão com 8-12 ondas terá sempre um aspeto arrumado.
* **A água como volume.** A absorção e a cor baseadas na profundidade e a refração do que está sob a superfície estão feitas
  (secção 1c); as **caustics** projetadas em chãos e paredes e os **god rays** não. O contentor é o terreno: uma bacia
  segura um lago, como no exemplo Lake.
* **Uma camada de simulação ao lado das ondas.** Um **nó de solver de height field** (gotas, impactos, chuva, reflexão
  nas fronteiras) adicionado por cima das ondas analíticas; os objetos acrescentam **flutuabilidade** e empurram a superfície de volta
  (**interação nos dois sentidos**), com `water_height` já disponível para a primeira metade.
* **Detalhe sem vértices.** Camadas de normal map e um **shader de água dedicado** para as ondulações
  finas e caóticas que uma malha deslocada não consegue mostrar (veja o limite da malha abaixo).
* **Reflexo e sombra.** Reflexo planar/em espaço de ecrã afinado para água, e a sombra dos objetos flutuantes
  na água e no chão por baixo.

### Limites da implementação atual

Esta é a base da reformulação, não a totalidade. Estado honesto:

* **O shading da água é um modo do shader iluminado, não um shader de água completo.** Feito: detalhe de ondulação,
  whitecaps, ondas na GPU e, com clareza, o chão visto através da água, a refração e a espuma da margem (secção 1c). Ainda
  em falta: **caustics**, **god rays** e o **reflexo de objetos**: a água só espelha o céu, por isso uma montanha ou uma
  árvore na outra margem não aparecem nela (o traço em espaço de ecrã está desligado para a água, uma passagem de reflexo
  planar é a solução). A grelha do editor vê-se através de água límpida (faz parte da cena refratada).
* **A clareza trabalha com o que está no ecrã.** O chão é lido da imagem da cena opaca: o que está fora do ecrã, ou atrás de
  algo que fica à frente da água, não se vê através dela, e o desvio da refração é encurtado junto às bordas da imagem.
  Outras coisas transparentes sob a superfície (vidro, uma segunda água) não se veem através dela. Vale uma só lei de cor
  para o corpo todo: sem lodo junto à margem, sem algas.
* **A espuma da margem é um padrão, não uma simulação.** Não conhece as ondas que chegam à margem, e uma faixa com mais de
  cerca de meio metro de largura parece tinta.
* **Grelha com deslocamento de vértices**, até 256 x 256 células (alguns milhares de quads não custam nada agora; a grelha já não é
  reconstruída). Uma **malha clipmap/LOD** em torno da câmara é o que permite a um oceano chegar ao horizonte com o detalhe
  perto de si; as ondas já são dados simples para isso.
* **Pré-visualização sem órbita**: o separador pré-visualiza a superfície de cima; o aspeto 3D está no viewport depois de Place.
* Sem nó de **oceano FFT**, sem **flow maps** (os rios são ondas esticadas, não advetadas), sem **ondulações
  interativas** de objetos ainda (o solver de águas rasas existe no motor e é a forma de as obter), sem componente de
  **flutuabilidade**, e os corpos de água são retângulos planos: uma margem ou uma ilha é onde o chão sai de
  dentro de um.
* As plantas e as rochas da margem pintam-se com o [Terrain Vegetation](../terrain-editing/terrain-vegetation-guide.md). A
  máscara `wetness` do terreno, que vale 1 abaixo do nível do mar do Terrain Generator e cai para 0 um pouco acima, mantém uma
  espécie na margem seca ou na linha de água: o exemplo Lake faz isto.

## 7. Regenerar as imagens

```bash
./scripts/capture-water-docs.sh                                   # the tab (headless, no engine)
DOPPIO_WATER_DUMP=/tmp/water cargo test -p doppio-ui --lib water_presets_render   # engine renders of every preset
./scripts/render-world-docs.sh                                    # the preset sheet and the animated storm
DOPPIO_EXAMPLES_ONLY=lake ./scripts/build-examples.sh /tmp/examples   # the Lake through its cameras
```

## O material é um asset desde o início

O nó Water Material é um molde. Aplicar um preset (ou colocar) escreve `Water/<name>.mat` no
projeto e transforma o nó em **Your Water Material (.mat)** a apontar para ele. Um ficheiro existente nunca
é sobrescrito, por isso repintá-lo no separador Material, ou apontar o nó para o seu próprio `.mat`,
fica guardado. As camadas de splat do terreno continuam a ser sombreadas pelo motor; torná-las
materiais do projeto precisa de uma alteração ao motor e está na lista.

### Abrir ficheiros `.water` antigos

Um grafo guardado antes de o material ser obrigatório não tem nó Water Material. Recebe o nó por omissão ligado
ao Output quando carrega, por isso volta a construir-se; aplique ou coloque para o transformar no `.mat` do projeto.
Os grafos guardados com *Your Water Material* mantêm o caminho do seu `.mat` (guardado com o grafo, espaços escapados).

## Usar num mundo

No [World Composer](../world-composition.md) uma linha `water` indica uma receita `*.generator.water` e diz onde está a
água: `follow flow min 0.8` para um rio ao longo da máscara de escoamento do terreno (com `carve <metros>` para
escavar o leito) ou `fill basins level 0.18` para um lago nas bacias abaixo de um nível normalizado. O composer
escreve depois a máscara `water_distance`, para que as classes façam crescer juncos só na margem.
