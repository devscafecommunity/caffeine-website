# Color grading: o aspeto da imagem final

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Estável</span>
  <span class="doc-badge">Doppio</span>
  <span>Última atualização: <time datetime="2026-12-28">2026-12-28</time></span>
</div>

<p class="doc-lede">O separador Color Grading muda as cores da imagem inteira, das suas sombras, meios-tons e luzes, e aplica-lhe uma tabela .cube, no editor tal como no jogo.</p>

O grading faz parte do componente refletido `Post Process`. O Doppio edita-o no separador **Color Grading** (menu View) e no
Inspector; ambos escrevem os mesmos campos. O viewport do editor desenha o `Post Process` da cena como o jogo, menos o
anti-aliasing, que é do próprio viewport (separador Performance).

<figure class="doc-figure">
  <img src="../images/doppio/grading/grading-pane.png" alt="O separador Color Grading com um grading acrescentado" loading="lazy">
  <figcaption>O separador Color Grading: um aspeto, a imagem inteira e depois um cartão para cada tom</figcaption>
</figure>

## 1. Usar o separador

**Add color grading** cria o componente numa entidade nova quando a cena não tem nenhum; começa neutro. Cada alteração é um passo de desfazer.

| Controlo | O que faz |
|---|---|
| **Preset** | Neutral, Warm afternoon, Cold morning, Film, Faded ou Black and white. A exposição e a tabela ficam como estão |
| **Exposure** | Multiplica a luz antes da curva de tons: 2 é mais um stop |
| **Contrast**, **Saturation** | 1 não muda nada; saturação 0 é preto e branco |
| **Temperature**, **Tint** | De azul a laranja, e de verde a magenta; 0 não muda nada |
| **Shadows**, **Midtones**, **Highlights** | Uma **Color** que tinge sem mudar o brilho, e um **Gain** que o muda |
| **Lookup table** | Um ficheiro `.cube` do projeto e quanto dele se vê |

<figure class="doc-figure">
  <img src="../images/doppio/grading/presets.png" alt="A Light Room com cada uma das seis predefinições" loading="lazy">
  <figcaption>As seis predefinições no exemplo Light Room</figcaption>
</figure>

## 2. Tabelas de cor

Importa um ficheiro `.cube` para os assets do projeto e escolhe-o em **Lookup table**. Tem de ser uma tabela 3D de 2 a 128 entradas por lado,
no intervalo 0 a 1, feita para cores de ecrã (sRGB): é aplicada depois da curva de tons. Uma tabela feita para cores log de uma câmara dá
cores erradas. Um ficheiro que não se consegue ler é ignorado e o log diz porquê; um ficheiro que muda no disco é lido outra vez.

## 3. Como funciona

O passo de composição segue esta ordem: exposição, balanço de brancos, contraste, saturação, tons, curva de tons (ACES), tabela. Os
tons pesam conforme os stops a que uma cor está do cinzento médio: as sombras acabam meio stop abaixo dele, as luzes estão completas três stops
acima, e os três pesos somam sempre um.

Os agentes usam a consulta `grading` e as ações `show_grading`, `grading_add` e `grading_set`. Testes: `test_weather_gpu.cpp`
(`[grading]`), `test_cube_lut.cpp` e `the_color_grading_panel_changes_the_picture_of_the_light_room`.
