# Texto

<div class="doc-meta">
  <span class="doc-badge doc-badge--reference">Reference</span>
  <span class="doc-badge">Core</span>
  <span>Última atualização: <time datetime="2027-01-02">2027-01-02</time></span>
  <span>Lua 1 · Dryad 1</span>
</div>

<p class="doc-lede">Passar valores a texto, para mensagens e nomes.</p>

[Todos os namespaces](index.md)

Namespace: `caffeine.text` · Dryad prefix: `caffeine_text_`

## of

Lua: `caffeine.text.of` · Dryad: `caffeine_text_of`

```
of(value) -> string
```

Escreve um valor em texto: 7, 1.5, true. O Dryad não junta um texto e um número com +, por isso uma mensagem escreve-se "score: " + caffeine_text_of(score); em Lua equivale a tostring para estes valores, só que um número inteiro nunca acaba em .0.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>value</code></td><td>any</td><td>Um número, um booleano ou um texto.</td></tr>
</tbody>
</table>

**Devolve:** `string`. O valor em texto; vazio para qualquer outra coisa.

**Exemplo**

```lua
print('score: ' .. caffeine.text.of(12))
```
