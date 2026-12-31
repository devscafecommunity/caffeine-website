# Projetos de exemplo

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Estável</span>
  <span class="doc-badge">Doppio</span>
  <span>Última atualização: <time datetime="2026-12-27">2026-12-27</time></span>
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

## 3. Light Room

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

## 4. Sun Hall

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

## 5. Como se escreve um exemplo

- Um passo é uma lista das mensagens que os painéis enviam e uma verificação do resultado. Não pode chamar o motor para fazer alterações.
- O primeiro passo que registe um erro ou falhe a verificação para a construção e diz porquê.
- Quando um passo não se consegue escrever, falta algo à ferramenta: corrige-se a ferramenta.
- Sobe <code>version</code> em <code>uikit/example_projects.rs</code> quando os passos mudarem.

## 6. Verificação

```bash
scripts/build-examples.sh [OUT_DIR]
```

Constrói todos os exemplos, volta a abri-los do disco, verifica que os ficheiros existem e que as câmaras estão acima do chão, e guarda uma imagem de cada câmara. Precisa de GPU e de <code>libcaffeine-capi</code>. <code>DOPPIO_EXAMPLES_ONLY=light_room</code> constrói só esse.
