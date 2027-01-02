# Lists

<div class="doc-meta">
  <span class="doc-badge doc-badge--reference">Reference</span>
  <span class="doc-badge">Core</span>
  <span>Last updated: <time datetime="2027-01-02">2027-01-02</time></span>
  <span>Lua 1 · Dryad 1</span>
</div>

<p class="doc-lede">What a script needs to walk a list the engine gave it.</p>

[All namespaces](index.md)

Namespace: `caffeine.list` · Dryad prefix: `caffeine_list_`

## length

Lua: `caffeine.list.length` · Dryad: `caffeine_list_length`

```
length(list) -> integer
```

Counts the items of a list. Dryad arrays have no length of their own, so this is how a Dryad script walks what caffeine_entity_find_all or caffeine_hierarchy_children give; in Lua it equals #list.

<table>
<thead><tr><th>Parameters</th><th>Type</th><th>Description</th></tr></thead>
<tbody>
<tr><td><code>list</code></td><td>any</td><td>A list: a Lua table read from 1 to its length, or a Dryad array.</td></tr>
</tbody>
</table>

**Returns:** `integer`. How many items it holds; 0 for anything that is not a list.

**Example**

```lua
local n = caffeine.list.length(caffeine.entity.findAll('Coin'))
```
