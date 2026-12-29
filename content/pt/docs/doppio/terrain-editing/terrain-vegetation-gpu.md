# Vegetação do terreno na GPU: descarte, níveis de detalhe e sombras

<div class="doc-meta">
  <span class="doc-badge doc-badge--stable">Feito</span>
  <span class="doc-badge">Doppio</span>
  <span>Última atualização: <time datetime="2026-12-14">2026-12-14</time></span>
  <span>Fonte: <a href="https://github.com/devscafecommunity/caffeine/blob/main/caffeine-website/content/pt/docs/doppio/terrain-vegetation-gpu.md"><code>terrain-vegetation-gpu.md</code></a></span>
</div>

<p class="doc-lede">O caminho de desenho da vegetação da <a href="terrain-editing-phase-3.md">Fase 3</a> passou a ser dirigido pela GPU: as plantas vivem em páginas de um pool, um passo de compute testa cada planta contra o frustum e a distância da sua espécie e escolhe um nível de detalhe, as sobreviventes são compactadas e desenhadas com chamadas indiretas cujas contagens a GPU escreveu, e as plantas projetam sombras nas cascatas do sol. C ABI 35. Os impostores não estão feitos e ficam como próximo passo.</p>

## 1. O que mudou

<table>
  <thead><tr><th>Peça</th><th>Onde</th><th>O que faz</th></tr></thead>
  <tbody>
    <tr><td>Pool de instâncias</td><td><code>render/TerrainVegetationGpu.*</code></td><td>As plantas de um chunk são escritas, agrupadas por variante de espécie, em páginas de 64 instâncias (64 bytes cada) de um bloco de armazenamento de 16 MB; um upload por chunk, páginas libertadas quando uma edição refaz o chunk</td></tr>
    <tr><td>Passo de descarte</td><td><code>render/shaders/vegetation_cull.comp</code></td><td>Um workgroup por página: testes de distância e de frustum na esfera envolvente da planta, um nível de detalhe a partir do erro projetado, um acréscimo atómico à lista compactada e à contagem de instâncias do desenho</td></tr>
    <tr><td>Desenhos indiretos</td><td><code>render/GpuSceneRenderer.cpp</code></td><td>Um <code>drawIndexedIndirect</code> por variante de espécie, nível e sub-malha; a CPU nunca lê as contagens. Os antigos desenhos instanciados por chunk continuam para dispositivos sem compute ou SPIR-V</td></tr>
    <tr><td>Níveis de detalhe</td><td><code>render/VegetationLod.*</code></td><td>Malhas mais grosseiras cortadas da hierarquia de clusters Micromesh da malha (simplificação quádrica com costuras travadas): as mesmas sub-malhas, materiais, UVs e fluxo de cores com menos triângulos, geradas uma vez por malha</td></tr>
    <tr><td>Sombras</td><td><code>render/shaders/shadow_instanced.vert</code>, <code>shadow_foliage_instanced.vert</code></td><td>Cada cascata do sol corre o seu próprio passo de descarte (a sua caixa, sem os planos perto e longe, pois um projetor do lado da luz ainda faz sombra na caixa) e desenha as sobreviventes no mapa de sombras, com corte alfa e vento como no passo de cor</td></tr>
    <tr><td>C ABI 35</td><td><code>capi/EngineAPI.*</code></td><td><code>caffeine_session_terrain_veg_gpu_stats</code>: o que o último descarte da câmara manteve, lido dos argumentos de desenho (instâncias e triângulos, no total e por nível)</td></tr>
  </tbody>
</table>

## 2. Como corre um frame

- A CPU continua a escolher chunks (um chunk de 32 m é testado como caixa contra o frustum e a distância da espécie mais longe) e constrói no máximo 6 por frame, os mais próximos primeiro. Lista as páginas dos chunks visíveis, reserva um segmento da lista compactada por variante de espécie e nível, e envia três buffers pequenos: a lista de páginas, a tabela de grupos e os argumentos de desenho (contagens de instâncias a zero).
- Um passo de compute (antes de qualquer passo de render) corre um workgroup por página. Uma planta sobrevive se a sua esfera envolvente está dentro da distância de desenho da espécie e dos planos; escolhe o nível mais grosseiro cujo erro, visto da sua distância, fica abaixo de um pixel e meio; toma um lugar com uma soma atómica e copia lá a sua matriz.
- Os desenhos leem a lista compactada como fluxo de instâncias e as contagens dos argumentos. Um segmento tem lugar para todas as plantas da sua variante (qualquer nível pode ficar com todas), por isso a lista custa 64 bytes por planta por cada nível de uma variante.
- As plantas são desenhadas duas vezes a partir das mesmas listas: primeiro só a profundidade, com um shader pequeno que recorta as folhas dos cartões (<code>plant_depth.frag</code>), depois a luz, apenas onde estão à vista. Numa copa há muitas folhas umas atrás das outras, e iluminar as escondidas era a maior parte do custo de uma floresta.
- Cada cascata de sombra repete o passo com buffers próprios (um slot de vista por cascata), de modo que o passo de cor e as cascatas nunca partilham uma lista.
- A cascata do sol mais próxima é desenhada em todas as imagens; as outras três desenham-se à vez enquanto só a câmara se move, cada uma enquanto ainda contiver o que a câmara vê. Qualquer outra mudança (um objeto, uma luz, uma planta, um material) desenha logo as quatro, por isso numa cena onde há sempre algo a mexer são todas desenhadas em cada imagem. O vento chega às sombras distantes até três imagens mais tarde.

## 3. Níveis de detalhe

- Uma malha com pelo menos 24 triângulos ganha até três níveis mais grosseiros, cortados a 1,5%, 5% e 12% do seu raio envolvente; um corte só é mantido se remove pelo menos um quarto dos triângulos do último mantido. Uma malha que não simplifica tem um nível.
- Folhas, raminhos e erva são peças soltas, sem arestas para juntar. Uma sub-malha com 40 peças ou mais, cada uma com 32 triângulos no máximo, é desbastada: os níveis guardam 60%, 30% e 12% das peças e aumentam-nas (três vezes no máximo) para a copa cobrir o mesmo. As peças compridas só alargam. Os níveis começam a 6%, 16% e 40% do tamanho mediano das peças, em vez das percentagens do raio acima.
- Cada sub-malha é soldada e cortada à parte, assim a casca e as folhas de uma árvore mantêm os seus desenhos e materiais, e uma costura de UV ou uma aresta dura continuam costura ou aresta. Os níveis partilham os materiais da espécie.
- O nível é escolhido na GPU por planta a partir do erro do corte escalado pelo tamanho da planta e dividido pela sua distância. A cache é indexada por malha e revisão de geometria e verifica também uma assinatura da geometria, porque o endereço de uma malha pode ser reutilizado.
- <strong>Plant detail at a distance</strong> (separador Performance, cartão Terrain vegetation; <code>Vegetation: Detail</code> do Forward Render Features) multiplica essa distância: 2 mantém cada nível até ao dobro, 0,5 até metade. Pertence à cena, por isso o jogo também o usa.
- Os níveis de uma malha vista pela primeira vez são feitos numa thread, uma malha de cada vez; até lá as suas plantas são desenhadas completas. Uma textura pedida noutra qualidade também é descodificada numa thread, e entretanto usa-se a que está em memória. <code>caffeine_session_loading</code> (C ABI 38) diz se ainda há algo a caminho, e o editor continua a desenhar até não haver.

## 4. Verificação

Tudo numa NVIDIA GeForce RTX 2060 SUPER (8 GB, Vulkan 1.4).

- <code>vegetation_casts_shadows_on_the_ground_from_the_gpu_culled_lists</code> (crate do motor): a luminância média dos pixels de chão que não são plantas desce de 21,5 para 17,5 quando se ligam as sombras, e com a espécie escondida as mesmas duas definições dão o mesmo chão (25,31 em ambas), logo a diferença é das plantas.
- <code>the_gpu_culls_plants_and_picks_a_coarser_level_of_detail_with_distance</code>: uma espécie de esfera de 1 536 triângulos vista de cima a 9 m tem 8 de 187 plantas desenhadas (as outras descartadas pelo frustum), todas no nível 0 com 1 536 triângulos cada; vista a 380 m, as plantas usam o nível mais grosseiro (496 triângulos cada). Os números são contados na GPU a partir dos argumentos de desenho.
- Os testes de render que já existiam (contagem de pixels de plantas, apagar, desfazer, esconder, materiais por sub-malha, adaptação ao terreno) passam no caminho GPU. C++: <code>tests/test_vegetation_lod.cpp</code> (os níveis são menores e menos exatos, sub-malhas, materiais e cores mantidos, a cache acompanha a malha) e um caso da C ABI para a chamada de estatísticas.
- <strong>Benchmark</strong> (<code>a_million_plants_are_culled_and_drawn_on_the_gpu</code>, ignorado por omissão): um terreno de 512 m com 915 000 plantas pequenas (384 triângulos cada) enche-se em 16 s; vistas de 420 m, 890 000 são desenhadas no primeiro nível mais grosseiro (184 triângulos cada, 164 milhões de triângulos) e um frame de 1280 x 720 leva uma mediana de 45,7 ms (p90 47,4 ms). Esse tempo inclui a leitura do frame para a CPU e o pós-processamento, e 224 MB de memória da GPU guardam o pool e as listas. Com 130 000 plantas o frame leva 11,6 ms.

## 5. Decisões registradas

- Os níveis de detalhe vêm da hierarquia Micromesh em vez de um novo simplificador: um algoritmo para manter, costuras travadas, atributos transportados.
- A CPU continua a escolher chunks e a construí-los; a GPU decide por planta. A visibilidade de chunks é barata e precisa da fila de construção; os testes por planta é que escalam.
- As sombras usam só as cascatas do sol; o segmento de cada nível tem lugar para todas as plantas da sua variante, o que troca memória por um passo sem leitura de contagens.

## 6. Limites conhecidos e o que vem

- <strong>Os impostores não estão feitos.</strong> O nível mais grosseiro é um corte da malha (cerca de 128 triângulos no fundo de uma hierarquia), por isso um milhão de plantas distantes ainda custam 160 milhões de triângulos. A correção prevista é um impostor octaédrico gerado da malha (albedo, normal, alfa), desenhado como um quad por planta com o seu próprio pipeline.
- Não há descarte por oclusão contra a profundidade do frame anterior (o caminho Micromesh tem a pirâmide para isso), e o descarte ainda não tem tempo de GPU; os tempos de frame acima são tempos de parede.
- As luzes de ponto e de foco não recebem sombras da vegetação, e os reflexos planares continuam sem desenhar vegetação.
- Um frame envia no máximo cerca de 21 buffers pequenos para um terreno e um sol; o dispositivo espera pela GPU quando um frame passa de 32 envios, o que vários terrenos ou sóis poderiam atingir.
