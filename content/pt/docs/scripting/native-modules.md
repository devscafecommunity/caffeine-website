# Módulos nativos de runtime

<div class="doc-meta">
  <span class="doc-badge doc-badge--reference">Reference</span>
  <span>Última atualização: <time datetime="2026-12-29">2026-12-29</time></span>
</div>

<p class="doc-lede">Carregue módulos nativos pela C ABI estável e exponha-os a Lua e Dryad.</p>

A Caffeine pode carregar bibliotecas de **simulação de jogo** durante o play. Isto é separado dos **plugins do editor Doppio** (`PluginAPI.hpp`).

## Estrutura

```
your-project/
  native/
    my_sim.so      # Linux
    my_sim.dll     # Windows
```

Defina a raiz de pesquisa do projeto com `ScriptEngine::setSearchRoot` (saída do build ou raiz do projeto).

## ABI (versão 1)

Cabeçalho: `include/caffeine/runtime/NativeModuleAPI.h`

Export obrigatório:

```c
CAFFEINE_NATIVE_EXPORT const CaffeineNativeModuleInfo* caffeine_native_module_info(void);
```

Exports opcionais:

```c
CAFFEINE_NATIVE_EXPORT void caffeine_native_on_load(void* host_opaque);
CAFFEINE_NATIVE_EXPORT void caffeine_native_on_unload(void* host_opaque);
CAFFEINE_NATIVE_EXPORT int caffeine_native_call(const char* function, const char* args_json,
                                                char* out_buf, uint32_t out_capacity);
```

- `caffeine_native_call` devolve `0` em caso de sucesso e outro valor em caso de erro (com a mensagem em `out_buf`, quando possível).
- Os argumentos e os resultados são strings JSON em UTF-8, para portabilidade.

## Lua

```lua
caffeine.native.load("my_sim")
local result = caffeine.native.call("my_sim", "step", '{"dt":0.016}')
```

## Threads

Salvo indicação em contrário, o código nativo corre na **thread principal**, com a VM Lua e o ECS. Não chame Lua a partir de threads de trabalho sem sincronização.

## CI

Publique os módulos para cada plataforma alvo; o motor não faz compilação cruzada de código nativo.
