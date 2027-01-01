# Projetos de exemplo

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Estável</span>
  <span class="doc-badge">Doppio</span>
  <span>Última atualização: <time datetime="2027-01-01">2027-01-01</time></span>
  <span>Fonte: <a href="https://github.com/devscafecommunity/caffeine/blob/main/doppio/crates/ui/src/windows/main/examples.rs"><code>windows/main/examples.rs</code></a></span>
</div>

<p class="doc-lede">O separador Example Projects do Project Manager constrói projetos completos com as ferramentas do próprio editor. Um exemplo testa o Doppio enquanto é construído e o motor depois de aberto.</p>

## 1. Construir um

1. Abre <kbd>Ctrl</kbd>+<kbd>O</kbd> e escolhe <em>Example Projects</em>.
2. Carrega em <em>Build & Open</em>. O projeto fica na localização do separador <em>Create New</em>.
3. Vê a cena crescer. Um cartão diz o passo; <em>Stop</em> deixa o que já foi construído.

Um exemplo terminado pode ser reaberto no separador. <em>Build a fresh copy</em> cria outra pasta e nunca escreve por cima da primeira.

## 2. Forest

O benchmark da floresta como projeto: 512 m de colinas, um trilho, uma clareira, catorze espécies pintadas no chão, um sol, um céu e cinco câmaras.

| Passo | Ferramenta |
|---|---|
| Colinas | Terrain Generator, <em>Rolling Hills</em> |
| Materiais da folhada, do trilho, da relva e da rocha | Material Generator e depois <em>Use selected material or picture</em> no Terrain Paint |
| Máscara da clareira e regras do chão | Terrain Paint |
| Trilho | Terrain Path |
| Catorze espécies, cada uma modelada e depois pintada: o bosque num conjunto de traços, a erva e as pedras noutro | Nature Generator e depois **Paint area** no [Terrain Vegetation](terrain-editing/terrain-vegetation-guide.md) |
| Sol, céu e câmaras | Create Entity, Inspector, <em>Align Selection with View</em> |
| Sombras, e o aspeto da imagem | Performance, Color Grading |

Para ver por uma câmara, seleciona-a e escolhe <em>Scene > View from Selection</em>.

O bosque não chega ao lado leste, que ficou aberto: a <em>Camera · Edge</em> olha ao longo da linha onde o pincel parou.

## 3. Lake

Uma bacia de montanha com 800 m de lado, cheia de água parada e límpida: o fundo vê-se através da água rasa e perde-se na funda. Há
rochas na linha de água, erva na margem húmida, pinheiros em chão seco, um sol, um céu e três câmaras. É o sítio para avaliar a água.

<figure class="doc-figure">
  <img src="../images/doppio/water/lake-shore.png" alt="O exemplo Lake visto da margem: seixos sob água límpida, uma rocha com musgo na água rasa, pinheiros e montanhas ao fundo" loading="lazy">
  <figcaption><em>Camera · Shore</em>: o fundo através da água rasa, e a cor da água onde fica funda.</figcaption>
</figure>

| Passo | Ferramenta |
|---|---|
| A bacia, com cristas mais suaves e menos sulcos do que o preset | Terrain Generator, <em>Highland Lake</em> |
| Seixos para o fundo, gravilha para a margem, prado e rocha | Material Generator e depois as camadas do Terrain Paint |
| A água, sobre o terreno inteiro ao nível do lago, com uma **Clarity** de 5 m | [Water Generator](generators/water-generator-guide.md), <em>Calm Lake</em> |
| Pinheiros, rochas com musgo, erva alta e seixos, cada um modelado e depois pintado num só traço à volta do lago | Nature Generator, <em>Paint on terrain</em>, e depois o pincel do [Terrain Vegetation](terrain-editing/terrain-vegetation-guide.md) |
| Pinheiros só em chão seco, erva só na margem húmida, nenhum dos dois numa parede de rocha | Regras sobre as máscaras <code>wetness</code> e <code>slope</code> do terreno |
| Sol, céu e câmaras | Create Entity, Inspector, <em>Align Selection with View</em> |
| Sombras | Performance |

O chão é vestido antes de a água ser colocada. A água ainda não espelha as montanhas, só o céu: veja os limites do
[Water Generator](generators/water-generator-guide.md).

## 4. Light Room

Duas salas fechadas, uma branca e uma com uma parede vermelha e outra verde. Não há sol nem céu: uma area light no teto
ilumina o que vê e o **Photon** o resto, por isso uma mudança na luz refletida vê-se primeiro aqui.

| Passo | Ferramenta |
|---|---|
| Quatro materiais, um deles com <em>Emission</em> | Material |
| Paredes, caixas e placas | Create Entity (<em>Cube</em>), Inspector |
| A luz de cada placa | Create Entity (<em>Area Light</em>), Inspector |
| Luz refletida, com o céu a 0 | Photon |
| Sombras | Performance |
| Uma câmara por sala | <em>Align Selection with View</em> |

## 5. Sun Hall

Uma sala fechada com janelas estreitas e aberturas no telhado, sol baixo, névoa no ar e um candeeiro no lado escuro: o sítio para avaliar raios
de luz, névoa e sombras, e para ver se a luz do céu entra onde não deve.

| Passo | Ferramenta |
|---|---|
| Dois materiais, paredes e telhado | Material, Create Entity (<em>Cube</em>), Inspector |
| O sol e o candeeiro | Create Entity (<em>Directional Light</em>, <em>Spot Light</em>), Inspector |
| Névoa escura com <em>Light rays</em> | Environment |
| Ladrilhos polidos e uma bola de metal | Material, Create Entity (<em>Sphere</em>), Inspector |
| Luz refletida e reflexos | Photon |
| Sombras | Performance |

## 6. Como se escreve um exemplo

- Um passo é uma lista das mensagens que os painéis enviam e uma verificação do resultado. Não pode chamar o motor para fazer alterações.
- O primeiro passo que registe um erro ou falhe a verificação para a construção e diz porquê.
- Quando um passo não se consegue escrever, falta algo à ferramenta: corrige-se a ferramenta.
- Sobe <code>version</code> em <code>uikit/example_projects.rs</code> quando os passos mudarem.

## 7. Verificação

```bash
scripts/build-examples.sh [OUT_DIR]
```

Constrói todos os exemplos, volta a abri-los do disco, verifica que os ficheiros existem e que as câmaras estão acima do chão, e guarda uma imagem de cada câmara, mais uma vista de cima quando o exemplo tem terreno. Precisa de GPU e de <code>libcaffeine-capi</code>. <code>DOPPIO_EXAMPLES_ONLY=light_room</code> constrói só esse.
