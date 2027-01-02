# Text

<div class="doc-meta">
  <span class="doc-badge doc-badge--reference">Reference</span>
  <span class="doc-badge">Core</span>
  <span>Last updated: <time datetime="2027-01-02">2027-01-02</time></span>
  <span>Lua 1 · Dryad 1</span>
</div>

<p class="doc-lede">Turning values into text, for messages and names.</p>

[All namespaces](index.md)

Namespace: `caffeine.text` · Dryad prefix: `caffeine_text_`

## of

Lua: `caffeine.text.of` · Dryad: `caffeine_text_of`

```
of(value) -> string
```

Writes a value as text: 7, 1.5, true. Dryad does not join a text and a number with +, so a message is built as "score: " + caffeine_text_of(score); in Lua it matches tostring for these values, except that a whole number never ends in .0.

<table>
<thead><tr><th>Parameters</th><th>Type</th><th>Description</th></tr></thead>
<tbody>
<tr><td><code>value</code></td><td>any</td><td>A number, a boolean or a text.</td></tr>
</tbody>
</table>

**Returns:** `string`. The value as text; empty for anything else.

**Example**

```lua
print('score: ' .. caffeine.text.of(12))
```
