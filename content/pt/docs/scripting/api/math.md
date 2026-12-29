# Matemática

<div class="doc-meta">
  <span class="doc-badge doc-badge--reference">Reference</span>
  <span class="doc-badge">Core</span>
  <span>Última atualização: <time datetime="2026-12-29">2026-12-29</time></span>
  <span>Lua 23 · Dryad 20</span>
</div>

<p class="doc-lede">Tabelas de vetor ({x, y[, z]}), auxiliares escalares e conversão de ângulos. Define também as constantes caffeine.math.pi e caffeine.math.epsilon (1e-5).</p>

[Todos os namespaces](index.md)

Namespace: `caffeine.math`

## vec2

Lua: `caffeine.math.vec2`

```
vec2(x, y) -> table
```

Cria uma tabela de vetor 2D.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>x</code></td><td>number</td><td>X.</td></tr>
<tr><td><code>y</code></td><td>number</td><td>Y.</td></tr>
</tbody>
</table>

**Devolve:** `table`. {x, y}

**Exemplo**

```lua
local v = caffeine.math.vec2(1, 2)
```

## vec3

Lua: `caffeine.math.vec3`

```
vec3(x, y, z) -> table
```

Cria uma tabela de vetor 3D.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>x</code></td><td>number</td><td>X.</td></tr>
<tr><td><code>y</code></td><td>number</td><td>Y.</td></tr>
<tr><td><code>z</code></td><td>number</td><td>Z.</td></tr>
</tbody>
</table>

**Devolve:** `table`. {x, y, z}

**Exemplo**

```lua
local v = caffeine.math.vec3(1, 2, 3)
```

## add

Lua: `caffeine.math.add`

```
add(a, b) -> table
```

Soma componente a componente de dois vetores.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>a</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
<tr><td><code>b</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
</tbody>
</table>

**Devolve:** `table`. Tabela de vetor; só tem z se um operando tiver z.

**Exemplo**

```lua
local p = caffeine.math.add(a, b)
```

## sub

Lua: `caffeine.math.sub`

```
sub(a, b) -> table
```

Diferença componente a componente a - b.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>a</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
<tr><td><code>b</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
</tbody>
</table>

**Devolve:** `table`. Tabela de vetor; só tem z se um operando tiver z.

**Exemplo**

```lua
local d = caffeine.math.sub(a, b)
```

## mul

Lua: `caffeine.math.mul`

```
mul(a, b) -> table
```

Produto componente a componente de dois vetores (não é o produto escalar).

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>a</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
<tr><td><code>b</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
</tbody>
</table>

**Devolve:** `table`. Tabela de vetor; só tem z se um operando tiver z.

**Exemplo**

```lua
local m = caffeine.math.mul(a, b)
```

## scale

Lua: `caffeine.math.scale`

```
scale(v, s) -> table
```

Multiplica um vetor por um escalar.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>v</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
<tr><td><code>s</code></td><td>number</td><td>Fator escalar.</td></tr>
</tbody>
</table>

**Devolve:** `table`. Vetor escalado.

**Exemplo**

```lua
local v2 = caffeine.math.scale(v, 2)
```

## dot

Lua: `caffeine.math.dot`

```
dot(a, b) -> number
```

Produto escalar de dois vetores; um z em falta conta como 0.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>a</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
<tr><td><code>b</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Produto escalar.

**Exemplo**

```lua
local d = caffeine.math.dot(a, b)
```

## cross

Lua: `caffeine.math.cross`

```
cross(a, b) -> table
```

Produto vetorial; o resultado é sempre 3D.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>a</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
<tr><td><code>b</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
</tbody>
</table>

**Devolve:** `table`. Vetor {x, y, z}.

**Exemplo**

```lua
local n = caffeine.math.cross(a, b)
```

## length

Lua: `caffeine.math.length`

```
length(v) -> number
```

Comprimento de um vetor.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>v</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Comprimento do vetor.

**Exemplo**

```lua
local l = caffeine.math.length(v)
```

## lengthSquared

Lua: `caffeine.math.lengthSquared`

```
lengthSquared(v) -> number
```

Comprimento ao quadrado de um vetor, sem a raiz quadrada.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>v</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Comprimento ao quadrado.

**Exemplo**

```lua
local l2 = caffeine.math.lengthSquared(v)
```

## distance

Lua: `caffeine.math.distance`

```
distance(a, b) -> number
```

Distância entre dois pontos.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>a</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
<tr><td><code>b</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Distância entre os pontos.

**Exemplo**

```lua
local d = caffeine.math.distance(a, b)
```

## normalize

Lua: `caffeine.math.normalize`

```
normalize(v) -> table
```

Devolve o vetor escalado para comprimento 1.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>v</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
</tbody>
</table>

**Devolve:** `table`. Vetor unitário, ou zeros se o comprimento for no máximo 0.0001.

**Exemplo**

```lua
local dir = caffeine.math.normalize(caffeine.math.sub(b, a))
```

## lerpVec

Lua: `caffeine.math.lerpVec`

```
lerpVec(a, b, t) -> table
```

Interpolação linear entre dois vetores.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>a</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
<tr><td><code>b</code></td><td>table</td><td>Tabela de vetor {x, y[, z]}.</td></tr>
<tr><td><code>t</code></td><td>number</td><td>Fator de mistura; não é limitado.</td></tr>
</tbody>
</table>

**Devolve:** `table`. Tabela de vetor; só tem z se um operando tiver z.

**Exemplo**

```lua
local mid = caffeine.math.lerpVec(a, b, 0.5)
```

## clamp

Lua: `caffeine.math.clamp` · Dryad: `caffeine_math_clamp`

```
clamp(v, lo, hi) -> number
```

Limita um valor a um intervalo; limites trocados são aceites.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>v</code></td><td>number</td><td>Valor.</td></tr>
<tr><td><code>lo</code></td><td>number</td><td>Limite inferior.</td></tr>
<tr><td><code>hi</code></td><td>number</td><td>Limite superior.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Valor limitado.

**Exemplo**

```lua
local hp = caffeine.math.clamp(hp, 0, 100)
```

## clamp01

Lua: `caffeine.math.clamp01` · Dryad: `caffeine_math_clamp01`

```
clamp01(v) -> number
```

Limita um valor a 0..1.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>v</code></td><td>number</td><td>Valor.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Valor limitado a 0..1.

**Exemplo**

```lua
local t = caffeine.math.clamp01(t)
```

## lerp

Lua: `caffeine.math.lerp` · Dryad: `caffeine_math_lerp`

```
lerp(a, b, t) -> number
```

Interpolação linear entre dois números.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>a</code></td><td>number</td><td>Início.</td></tr>
<tr><td><code>b</code></td><td>number</td><td>Fim.</td></tr>
<tr><td><code>t</code></td><td>number</td><td>Fator de mistura; não é limitado.</td></tr>
</tbody>
</table>

**Devolve:** `number`. a + (b - a) * t

**Exemplo**

```lua
local x = caffeine.math.lerp(0, 10, 0.25)
```

## inverseLerp

Lua: `caffeine.math.inverseLerp` · Dryad: `caffeine_math_inverse_lerp`

```
inverseLerp(a, b, v) -> number
```

O inverso de lerp; o resultado não é limitado.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>a</code></td><td>number</td><td>Início.</td></tr>
<tr><td><code>b</code></td><td>number</td><td>Fim.</td></tr>
<tr><td><code>v</code></td><td>number</td><td>Valor.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Posição de v entre a e b; 0 se a e b forem iguais.

**Exemplo**

```lua
local t = caffeine.math.inverseLerp(0, 10, 5)
```

## remap

Lua: `caffeine.math.remap` · Dryad: `caffeine_math_remap`

```
remap(v, inLo, inHi, outLo, outHi) -> number
```

Mapeia um valor de um intervalo para outro.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>v</code></td><td>number</td><td>Valor.</td></tr>
<tr><td><code>inLo</code></td><td>number</td><td>Início do intervalo de entrada.</td></tr>
<tr><td><code>inHi</code></td><td>number</td><td>Fim do intervalo de entrada.</td></tr>
<tr><td><code>outLo</code></td><td>number</td><td>Início do intervalo de saída.</td></tr>
<tr><td><code>outHi</code></td><td>number</td><td>Fim do intervalo de saída.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Valor remapeado (não limitado).

**Exemplo**

```lua
local pct = caffeine.math.remap(hp, 0, 100, 0, 1)
```

## smoothstep

Lua: `caffeine.math.smoothstep` · Dryad: `caffeine_math_smoothstep`

```
smoothstep(e0, e1, v) -> number
```

Interpolação suave de Hermite entre dois limites.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>e0</code></td><td>number</td><td>Limite inferior.</td></tr>
<tr><td><code>e1</code></td><td>number</td><td>Limite superior.</td></tr>
<tr><td><code>v</code></td><td>number</td><td>Valor.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Valor suave entre 0 e 1.

**Exemplo**

```lua
local s = caffeine.math.smoothstep(0, 1, t)
```

## approach

Lua: `caffeine.math.approach` · Dryad: `caffeine_math_approach`

```
approach(cur, target, step) -> number
```

Move um valor para um alvo em no máximo step.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>cur</code></td><td>number</td><td>Valor atual.</td></tr>
<tr><td><code>target</code></td><td>number</td><td>Valor alvo.</td></tr>
<tr><td><code>step</code></td><td>number</td><td>Mudança máxima; usa-se o valor absoluto.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Novo valor, nunca além do alvo.

**Exemplo**

```lua
speed = caffeine.math.approach(speed, 0, 20 * caffeine.time.delta())
```

## sign

Lua: `caffeine.math.sign` · Dryad: `caffeine_math_sign`

```
sign(v) -> number
```

Sinal de um número.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>v</code></td><td>number</td><td>Valor.</td></tr>
</tbody>
</table>

**Devolve:** `number`. -1, 0 ou 1.

**Exemplo**

```lua
local s = caffeine.math.sign(-3)
```

## radians

Lua: `caffeine.math.radians` · Dryad: `caffeine_math_radians`

```
radians(deg) -> number
```

Converte graus em radianos.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>deg</code></td><td>number</td><td>Graus.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Radianos.

**Exemplo**

```lua
local r = caffeine.math.radians(90)
```

## degrees

Lua: `caffeine.math.degrees` · Dryad: `caffeine_math_degrees`

```
degrees(rad) -> number
```

Converte radianos em graus.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>rad</code></td><td>number</td><td>Radianos.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Graus.

**Exemplo**

```lua
local d = caffeine.math.degrees(caffeine.math.pi)
```

## caffeine_math_min

Lua: indisponível · Dryad: `caffeine_math_min`

```
min(a, b) -> number
```

O menor de dois números. Só em Dryad; em Lua use a biblioteca math padrão.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>a</code></td><td>number</td><td>a.</td></tr>
<tr><td><code>b</code></td><td>number</td><td>b.</td></tr>
</tbody>
</table>

**Devolve:** `number`. O menor de dois números.

**Exemplo**

```dryad
var r = caffeine_math_min(1, 1);
```

## caffeine_math_max

Lua: indisponível · Dryad: `caffeine_math_max`

```
max(a, b) -> number
```

O maior de dois números. Só em Dryad; em Lua use a biblioteca math padrão.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>a</code></td><td>number</td><td>a.</td></tr>
<tr><td><code>b</code></td><td>number</td><td>b.</td></tr>
</tbody>
</table>

**Devolve:** `number`. O maior de dois números.

**Exemplo**

```dryad
var r = caffeine_math_max(1, 1);
```

## caffeine_math_abs

Lua: indisponível · Dryad: `caffeine_math_abs`

```
abs(v) -> number
```

Valor absoluto. Só em Dryad; em Lua use a biblioteca math padrão.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>v</code></td><td>number</td><td>v.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Valor absoluto.

**Exemplo**

```dryad
var r = caffeine_math_abs(1);
```

## caffeine_math_floor

Lua: indisponível · Dryad: `caffeine_math_floor`

```
floor(v) -> number
```

Arredonda para baixo. Só em Dryad; em Lua use a biblioteca math padrão.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>v</code></td><td>number</td><td>v.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Arredonda para baixo.

**Exemplo**

```dryad
var r = caffeine_math_floor(1);
```

## caffeine_math_ceil

Lua: indisponível · Dryad: `caffeine_math_ceil`

```
ceil(v) -> number
```

Arredonda para cima. Só em Dryad; em Lua use a biblioteca math padrão.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>v</code></td><td>number</td><td>v.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Arredonda para cima.

**Exemplo**

```dryad
var r = caffeine_math_ceil(1);
```

## caffeine_math_round

Lua: indisponível · Dryad: `caffeine_math_round`

```
round(v) -> number
```

Arredonda para o inteiro mais próximo. Só em Dryad; em Lua use a biblioteca math padrão.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>v</code></td><td>number</td><td>v.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Arredonda para o inteiro mais próximo.

**Exemplo**

```dryad
var r = caffeine_math_round(1);
```

## caffeine_math_sqrt

Lua: indisponível · Dryad: `caffeine_math_sqrt`

```
sqrt(v) -> number
```

Raiz quadrada; entrada negativa dá 0. Só em Dryad; em Lua use a biblioteca math padrão.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>v</code></td><td>number</td><td>v.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Raiz quadrada; entrada negativa dá 0.

**Exemplo**

```dryad
var r = caffeine_math_sqrt(1);
```

## caffeine_math_sin

Lua: indisponível · Dryad: `caffeine_math_sin`

```
sin(rad) -> number
```

Seno de um ângulo em radianos. Só em Dryad; em Lua use a biblioteca math padrão.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>rad</code></td><td>number</td><td>rad.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Seno de um ângulo em radianos.

**Exemplo**

```dryad
var r = caffeine_math_sin(1);
```

## caffeine_math_cos

Lua: indisponível · Dryad: `caffeine_math_cos`

```
cos(rad) -> number
```

Cosseno de um ângulo em radianos. Só em Dryad; em Lua use a biblioteca math padrão.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>rad</code></td><td>number</td><td>rad.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Cosseno de um ângulo em radianos.

**Exemplo**

```dryad
var r = caffeine_math_cos(1);
```

## caffeine_math_pow

Lua: indisponível · Dryad: `caffeine_math_pow`

```
pow(base, exponent) -> number
```

Eleva um número a uma potência. Só em Dryad; em Lua use a biblioteca math padrão.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>base</code></td><td>number</td><td>base.</td></tr>
<tr><td><code>exponent</code></td><td>number</td><td>exponent.</td></tr>
</tbody>
</table>

**Devolve:** `number`. Eleva um número a uma potência.

**Exemplo**

```dryad
var r = caffeine_math_pow(1, 1);
```
