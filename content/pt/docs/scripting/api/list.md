# Listas

<div class="doc-meta">
  <span class="doc-badge doc-badge--reference">Reference</span>
  <span class="doc-badge">Core</span>
  <span>Última atualização: <time datetime="2027-01-02">2027-01-02</time></span>
  <span>Lua 1 · Dryad 1</span>
</div>

<p class="doc-lede">O que um script precisa para percorrer uma lista que o motor lhe deu.</p>

[Todos os namespaces](index.md)

Namespace: `caffeine.list` · Dryad prefix: `caffeine_list_`

## length

Lua: `caffeine.list.length` · Dryad: `caffeine_list_length`

```
length(list) -> integer
```

Conta os itens de uma lista. Os arrays Dryad não têm comprimento próprio, por isso é assim que um script Dryad percorre o que caffeine_entity_find_all ou caffeine_hierarchy_children devolvem; em Lua é igual a #list.

<table>
<thead><tr><th>Parâmetros</th><th>Tipo</th><th>Descrição</th></tr></thead>
<tbody>
<tr><td><code>list</code></td><td>any</td><td>Uma lista: uma tabela Lua lida de 1 ao comprimento, ou um array Dryad.</td></tr>
</tbody>
</table>

**Devolve:** `integer`. Quantos itens tem; 0 para o que não for uma lista.

**Exemplo**

```lua
local n = caffeine.list.length(caffeine.entity.findAll('Coin'))
```
