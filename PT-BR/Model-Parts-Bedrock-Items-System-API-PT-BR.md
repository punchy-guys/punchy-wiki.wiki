<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Bucket-Creatures-Physics-Wiki-Model-Parts-PT-BR">⬅️</a></td>
<td align="center"><a href="Model-Parts-Particle-System-PT-BR">➡️</a></td>
</tr>
</table>
</div>

Guia detalhado da API de Model Parts do Punchy (Bedrock-like items), com foco em:

- `definitions` (JSON principal)
- `geo` (modelo Bedrock)
- `animations` (clips Bedrock)
- `modelPartsAnimation` (selecao de clips por estado/trigger)
- texturas por osso / animacao de textura
- emissive por osso
- physics hooks / bones especiais
- particulas declaradas na `definition` (JSON)
- integracao com `compat`

Esta documentacao descreve a API publica de autoria em JSON (low-code) para Model Parts / Bedrock Items.
O foco aqui e na configuracao via resource pack (props, formatos, exemplos e comportamento esperado), sem detalhar implementacao interna do mod.
Pense em Model Parts como uma API JSON low-code em 4 camadas:

1. `definition` escolhe item(s), geo, textura, animacoes e comportamento
2. `geo` define os bones/cubes (modelo Bedrock)
3. `animations` define clips (rotation/position/scale)
4. `modelPartsAnimation` decide qual clip tocar em cada estado (idle, use, mining, falling, etc.)

Na pratica, o sistema aplica:

- transform de display
- animacao dos bones
- texturas por osso
- emissive por osso
- physics feedback (axo/puffer)
- particulas da `definition`

## Onde o mod procura os arquivos

O sistema carrega `definitions` em qualquer namespace, desde que o path seja:

- `punchy/model_parts_items/definitions/*.json`

Exemplo comum em resource pack:

- `assets/minecraft/punchy/model_parts_items/definitions/bucket_milk.json`

Os `geo` e `animations` sao referenciados por `Identifier` dentro da `definition`.

## Visao geral de uso

Em uso normal, o fluxo e:

1. o resource pack fornece `definition`, `geo` e `animations`
2. a `definition` referencia os arquivos e configura o comportamento
3. `modelPartsAnimation` escolhe os clips por estado/trigger
4. o sistema aplica animacao, texturas, emissive e particulas conforme a configuracao

## Estrutura de pastas recomendada (resource pack)

```txt
assets/<namespace>/punchy/model_parts_items/
  definitions/
    meu_item.json
  geo/
    meu_item.geo.json
  animations/
    meu_item.animation.json
  textures/
    base.png
    water.png
    glow.png
```

## `definition` (JSON principal)

A `definition` e o arquivo principal da API de Model Parts.

### Campos obrigatorios (na pratica)

Para a `definition` ser valida, a API exige:

- `items` (ou `item`)
- `geo`
- `texture`

Se faltar algum desses, a `definition` e descartada.

### Campos top-level suportados (1.21.11)

## Identificacao e match de item

- `items`: array de itens/tags
- `item`: string unica (alias do caso simples)
- `customName`: nome customizado exato (case-insensitive)
- `name`: alias de `customName`

## Arquivos principais

- `geo`: `Identifier` do arquivo `.geo.json`
- `texture`: textura base (normalizada automaticamente)
- `animations`: array de arquivos `.animation.json`
- `animation`: string unica (alias)

## Animacao model parts (clip selection)

- `modelPartsAnimation`: array de entradas (`CustomAnimationEntry`)

## Display / render / comportamento

- `display`: transforms por mao (usa chaves estilo item display)
- `physicsFeedback`: feedback de fisica (axo)
- `fallingFeedBack`: alias legado (typo suportado)
- `fallingFeedback`: alias legado
- `disable_sprint_lateral_tilt`
- `keep_arm_tuning`
- `keep_trigger_arm_tuning`
- `keep_arm_tuning_l`
- `keep_arm_tuning_r`

Precedencia de keep arm tuning:

- `keep_arm_tuning_l` controla apenas o braco esquerdo
- `keep_arm_tuning_r` controla apenas o braco direito
- `keep_trigger_arm_tuning` mantem apenas no braco que disparou o trigger da animacao
- `keep_arm_tuning` funciona como fallback geral quando os campos por lado nao forem definidos

## Textura e emissive por osso

- `bone_textures`
- `texture_anim`
- `bone_texture_anim`
- `bone_emission`
- `bone_mirror`

## Bones especiais / pipeline

- `disable_physics_bones`
- `disable_pendulum_bones` (alias)
- `camera_transparent_bones`
- `inside_visible_bones` (alias)

## Particulas em definition (JSON)

- `particle`
- `particles`
- `particle_effects`
- `particle_emission`
- `particleEmission`

## Exemplo minimo (definition)

```json
{
  "items": ["minecraft:water_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_water.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## Match de itens (`items` / `item`)

A `definition` pode ser aplicada por:

- item id direto: `"minecraft:water_bucket"`
- tag: `"#c:bucket"` (ou qualquer tag valida)

Exemplo:

```json
{
  "items": [
    "minecraft:cod_bucket",
    "#minecraft:fishes"
  ],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_cod.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

### Como o match funciona (detalhe importante)

- se existir `customName` em alguma `definition` para aquele item, o sistema da preferencia para as defs nomeadas
- se houver defs nomeadas para o item e nenhuma bater no nome, a renderizacao pode ser bloqueada (mesmo se existir def generica)

Isso e util para:

- variantes por nome customizado
- "skins" especiais sem CMD

## `customName` / `name`

Comparacao:

- usa `CUSTOM_NAME` do item
- comparacao case-insensitive
- trim nas pontas

Exemplo:

```json
{
  "items": ["minecraft:bucket"],
  "customName": "Bucket of Stars",
  "geo": "minecraft:meupack/punchy/model_parts_items/geo/bucket_stars.geo.json",
  "texture": "minecraft:meupack/punchy/model_parts_items/textures/bucket_stars"
}
```

## `texture` (textura base) e normalizacao

A API normaliza `texture` automaticamente:

- se comecar com `punchy/model_parts_items/textures/`, ele apenas garante `.png`
- caso contrario, prefixa `textures/` e garante `.png`

Exemplos equivalentes (na pratica):

- `minecraft:punchy/model_parts_items/textures/baldes`
- `minecraft:punchy/model_parts_items/textures/baldes.png`

## `animations` / `animation`

Aceita:

- `animations`: array de arquivos `.animation.json`
- `animation`: string unica

Os clips carregados sao registrados com 2 chaves:

- `nome` (ex.: `idle_axo`)
- `namespace:nome` (ex.: `minecraft:idle_axo`)

Isso permite referenciar clips em `modelPartsAnimation` com ou sem namespace.

## `display` (transform de exibicao por mao)

Formato:

```json
{
  "display": {
    "thirdperson_righthand": {
      "rotation": [70, 0, 0],
      "translation": [0, 1.5, -1.75],
      "scale": [0.6, 0.6, 0.6]
    },
    "thirdperson_lefthand": {
      "rotation": [70, 0, 0],
      "translation": [0, 1.5, -1.75],
      "scale": [0.6, 0.6, 0.6]
    }
  }
}
```

### Chaves aceitas pela API

Para cada mao, a `definition` tenta:

- `thirdperson_righthand` (fallback para `firstperson_righthand`)
- `thirdperson_lefthand` (fallback para `firstperson_lefthand`)

Nota:

- quem vale de fato para o renderer dos Model Parts e a `definition.display`
- o campo `item_display_transforms` dentro do `.geo.json` (comum em arquivos Bedrock) nao e lido por esse sistema

Se `display` nao for definido:

- o renderer cai no transform vanilla do item (`FIRST_PERSON_LEFT/RIGHT_HAND`)

## `modelPartsAnimation` (selecao de clips por estado)

Esse e o coracao da API de animacoes de Model Parts.

Cada entrada de `modelPartsAnimation` usa a mesma estrutura de `CustomAnimationEntry` (do sistema de custom animations), incluindo:

- `type`
- `name` / `animation` / `var_1` (nome do clip)
- `keep_looping`
- `skip_blend_in`
- `skip_blend_out`
- `loop_speed_max`
- `loop_speed_ramp`
- `isJavaBlock`
- `disable_swim_animation`
- `disable_walk_on_water_animation`
- `disable_rain_dry_out`
- `disable_physics_bones` / `disable_pendulum_bones`
- triggers de mundo (`in_water`, `inside_water`, `block_detection`, `weather_detection`, `time_detection`, `biome_detection`)
- filtro `items` por entry

### Exemplo real (Refined Buckets - simplificado)

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_axo"
    },
    {
      "type": "falling",
      "name": "falling_puffer",
      "keep_looping": "falling_puffer_loop",
      "in_water": false
    }
  ]
}
```

### Como o clip e resolvido (ordem)

Para cada entry:

1. `animation`
2. `name`
3. `var_1`

Depois o sistema tenta:

1. `clipName_<left|right>` (ex.: `idle_axo_left`)
2. `clipName`

### Tipos (`type`) comuns usados pelo sistema

Tipos que o sistema usa naturalmente (via state machines / sistema):

- `idle`
- `useItem`
- `useDrink`
- `useEat`
- `mining`
- `falling`
- `hand_in`
- `hand_out`

Observacoes:

- `type` e normalizado (lowercase + remove `_`, `-`, espacos)
- `in_water` e tratado como variante de `idle` (compatibilidade)

Exemplos validos equivalentes:

- `"useDrink"`
- `"use_drink"`
- `"use-drink"`

### `keep_looping` (intro + loop)

Padrao util para animacoes em 2 fases:

- clip `name` toca uma vez (intro)
- ao terminar, troca para `keep_looping` em loop

Exemplo:

```json
{
  "modelPartsAnimation": [
    {
      "type": "falling",
      "name": "falling_intro",
      "keep_looping": "falling_loop"
    }
  ]
}
```

Observacao:

- `keep_looping` tem uma pequena grace window de trigger (`KEEP_LOOP_FALSE_GRACE_TICKS`) para evitar flicker

### Blend flags

- `skip_blend_in`: corta/zera blend-in
- `skip_blend_out`: corta/zera blend-out

Uso comum:

- reacoes instantaneas (`falling`, `useDrink`)
- evitar "fantasma" entre clips muito diferentes

## Triggers de mundo em `modelPartsAnimation`

As entries de `modelPartsAnimation` aceitam world triggers (mesmo formato das custom animations).

### 1) Agua

- `in_water`: contato com agua (mais robusto; faz amostragem ao redor)
- `inside_water`: olhos em agua (com grace ticks quando `true`)

Exemplo:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_underwater",
      "inside_water": true
    }
  ]
}
```

### 2) Clima (`weather_detection`)

Campos:

- `raining`
- `thundering`
- `clear`

Exemplo:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_rain",
      "keep_looping": "idle_rain_loop",
      "weather_detection": {
        "raining": true
      }
    }
  ]
}
```

Observacao:

- `raining=true` usa grace ticks para reduzir flicker quando chuva para/oscila

### 3) Tempo (`time_detection`)

Campos:

- `min`
- `max`
- `range` (`[min, max]`)

Suporta faixa cruzando meia-noite.

Exemplo:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_night",
      "time_detection": {
        "range": [13000, 23000]
      }
    }
  ]
}
```

### 4) Bloco (`block_detection`)

Campos:

- `block` (string unica)
- `blocks` (lista)
- `radius`
- `offsetX`
- `offsetY`
- `offsetZ`

Aceita id e tag (`#tag`).

Exemplo:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_on_sand",
      "block_detection": {
        "blocks": ["minecraft:sand", "#minecraft:sand"],
        "radius": 1,
        "offsetY": -1
      }
    }
  ]
}
```

### 5) Bioma (`biome_detection`)

Campos:

- `biome` (string unica)
- `biomes` (lista)
- `radius`
- `offsetX`
- `offsetY`
- `offsetZ`

Aceita id e tag (`#tag`).

Exemplo (similar ao `Refined Buckets`):

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_cold",
      "inside_water": false,
      "biome_detection": {
        "biomes": [
          "minecraft:snowy_plains",
          "minecraft:ice_spikes"
        ],
        "radius": 2,
        "offsetY": 0
      }
    }
  ]
}
```

### Prioridade entre entries

Quando varias entries do mesmo `type` combinam:

- o sistema prioriza a entry com maior especificidade de triggers de mundo
- especificidade conta quantos destes campos existem:
- `in_water`
- `inside_water`
- `block_detection`
- `weather_detection`
- `time_detection`
- `biome_detection`

Se empatar, a ordem do array pode influenciar o primeiro match/fallback.

## `geo` (Bedrock geometry) - suporte real na 1.21.11

O sistema suporta um subconjunto pratico de Bedrock geometry.

### Estrutura esperada

- root com `minecraft:geometry` (array)
- usa apenas o primeiro elemento
- precisa de `bones`

### Dimensoes de textura

Lidas de:

1. `description.texture_width` / `description.texture_height`
2. fallback legacy: `texture_width` / `texture_height` na raiz do geo

### `bones` suportado

Campos usados por bone:

- `name`
- `parent`
- `pivot`
- `rotation`
- `cubes`

### `cubes` suportado

Campos usados por cube:

- `origin`
- `size`
- `inflate`
- `mirror`
- `pivot` (pivot por cube)
- `rotation` (rotacao por cube)
- `uv`

### UV suportado (2 formatos)

1. UV simples (Bedrock classico):

```json
"uv": [0, 0]
```

2. UV por face:

```json
"uv": {
  "north": { "uv": [0, 0], "uv_size": [4, 4] },
  "south": { "uv": [4, 0], "uv_size": [4, 4] },
  "up":    { "uv": [0, 4], "uv_size": [4, 4], "uv_rotation": 90 }
}
```

No UV por face, o sistema usa:

- `uv`
- `uv_size`
- `uv_rotation` (ou alias `rotation`)

### Observacoes de compatibilidade Bedrock -> Punchy

O sistema converte e espelha coordenadas/rotacoes para o espaco usado no renderer:

- posicao X e espelhada
- rotacoes X e Y sao espelhadas (na importacao de animacao/geo)

Resumo pratico:

- arquivos exportados de workflow Bedrock geralmente funcionam
- mas ajustes finos podem precisar testes por causa de espelhamento/mao esquerda

### O que geralmente NAO e usado / ignorado

Exemplos comuns de arquivo Bedrock que este sistema nao usa diretamente:

- `item_display_transforms` dentro do `.geo.json`
- varios metadados de editor
- recursos Bedrock mais avancados fora de `bones/cubes/uv`

Use `definition.display` para transform de exibicao.

## `animations` (`*.animation.json`) - suporte real na 1.21.11

O sistema de animacao aceita formato Bedrock-style com algumas adaptacoes.

### Estrutura esperada

```json
{
  "format_version": "1.8.0",
  "animations": {
    "idle_axo": {
      "animation_length": 2.0,
      "loop": true,
      "bones": { ... }
    }
  }
}
```

### Clip-level suportado

- `animation_length`
- `loop`

`loop` aceita:

- boolean (`true` / `false`)
- string (`"true"`, `"false"`)
- string especial: `"hold_on_last_frame"`

Quando `loop = "hold_on_last_frame"`:

- clip nao entra em loop
- segura no ultimo frame

### Bone tracks suportados

Em `animations.<clip>.bones.<bone>`:

- `rotation`
- `position`
- `scale`

Cada um pode ser:

1. array fixa (aplica em `0.0`)
2. objeto de keyframes com chaves de tempo (`"0.0"`, `"0.5"`, etc.)

### Keyframe values suportados

O sistema aceita:

- array simples: `[x, y, z]`
- objeto com `post`
- objeto com `vector`
- objeto com `pre`

Exemplo (funciona):

```json
"position": {
  "0.0": { "post": [0, 0, 0], "lerp_mode": "catmullrom" },
  "0.5": { "post": [0, 1, 0], "lerp_mode": "catmullrom" }
}
```

### Limitacao importante: `lerp_mode`

O sistema:

- aceita o objeto
- mas atualmente ignora `lerp_mode`
- e cria keyframes com interpolacao `"linear"` no clip

Se voce exportar `catmullrom`, o arquivo aceita, mas o sistema nao usa essa curva (na `1.21.11`).

### Expressoes em animacao (strings)

Os componentes de `position`/`rotation`/`scale` podem ser:

- numero
- string numerica (`"1.25"`)
- expressao compilavel pelo `AnimationExpression`

Exemplo (dependendo do seu uso):

```json
"rotation": {
  "0.0": ["0", "0", "0"],
  "0.5": ["query.anim_time * 10", 0, 0]
}
```

Observacao:

- se a string nao compilar como expressao, o sistema tenta aceitar como numero
- se falhar, cai para `0`

## Timeline em animation files (efeitos)

O sistema ainda aceita `timeline` e coleta strings por tempo.

Observacao sobre a versao `1.21.11`:

- timeline particles de `.animation` estao desabilitadas
- `on_animation` em JSON (definition particles) vira a fonte principal

Traduzindo:

- pode existir `timeline` no arquivo
- mas para particulas, prefira `particles` na `definition` + `on_animation`

## `bone_textures` (textura por osso)

Permite trocar textura por bone sem trocar a textura base inteira.

### Formatos aceitos

### 1) Objeto (mapa)

```json
{
  "bone_textures": {
    "water": "minecraft:punchy/model_parts_items/textures/water",
    "fish": "minecraft:punchy/model_parts_items/textures/axos"
  }
}
```

### 2) Array (muito usado nos exemplos)

```json
{
  "bone_textures": [
    {
      "texture": "minecraft:punchy/model_parts_items/textures/water",
      "bones": ["water"]
    },
    {
      "texture": "minecraft:punchy/model_parts_items/textures/baldes",
      "bones": ["bucket", "handle"]
    }
  ]
}
```

### Como resolve no render

- cada bone usa sua textura (se definida)
- se nao tiver override, herda/busca fallback ate a textura base
- o renderer resolve textura por bone considerando hierarquia

## `texture_anim` e `bone_texture_anim` (textura animada em strip vertical)

Esses campos permitem animar texturas por frame (ex.: agua, lava).

### `texture_anim` (default global)

Aplica como default para os bones/texturas (quando valido):

- `frames`
- `frametime`
- `frame_height`

### `bone_texture_anim` (override por osso)

Mesmo formato, mas por bone:

```json
{
  "bone_texture_anim": {
    "water": {
      "frames": 32,
      "frametime": 2,
      "frame_height": 16
    }
  }
}
```

### Regras importantes (sistema)

Para a animacao funcionar, o renderer valida:

- `frames > 1`
- `frametime > 0`
- tamanho real da textura carregada
- `texturePixelHeight == frame_height * frames`

Se a altura nao bater, a animacao de textura e ignorada.

Isso evita UV quebrada.

## `bone_emission` (emissive por osso)

Controla brilho/emissive por bone (separado das particulas).

### Formato

```json
{
  "bone_emission": {
    "lava": 100,
    "strength": 100,
    "blur": false,
    "clamp": true
  }
}
```

### Chaves especiais

- `strength` (aliases: `intensity`, `brightness`) -> escala global `0..100`
- `blur` -> blur emissive
- `clamp` -> clamp da render layer emissive

### Chaves de bones

Qualquer outra chave numerica e interpretada como intensidade do bone:

- `0..100`

Comportamento:

- `1..15`: brilho base
- `> 15`: adiciona glow extra

## `bone_mirror` (override de espelhamento na animacao importada)

O importador ja aplica espelhamento Bedrock -> sistema.

`bone_mirror` existe para corrigir casos em que um bone especifico precisa manter/retirar espelhamento.

### Formatos aceitos

### 1) Boolean simples

```json
{
  "bone_mirror": {
    "meu_bone": false
  }
}
```

### 2) Objeto por aspecto

```json
{
  "bone_mirror": {
    "meu_bone": {
      "position": false,
      "rotation": true
    }
  }
}
```

Nota:

- `false` em `position`/`rotation` faz o sistema "desfazer" parte do espelhamento aplicado no import
- isso e ajuste fino; so use quando um bone estiver espelhando errado

## `disable_physics_bones` / `disable_pendulum_bones`

Lista de bones que nao devem receber certas influencias de fisica do item (pendulum/physics delta).

Pode ser definido:

- na `definition` (global do item)
- na entry ativa de `modelPartsAnimation` (dinamico por estado)

Exemplo:

```json
{
  "disable_pendulum_bones": ["fish"]
}
```

No sistema:

- a entry ativa de `modelPartsAnimation` pode sobrescrever esse comportamento via `disable_physics_bones`

## `camera_transparent_bones` / `inside_visible_bones`

Lista de bones para render com comportamento especial de transparencia/visibilidade quando a camera entra no modelo.

Exemplo:

```json
{
  "camera_transparent_bones": ["inside", "water"]
}
```

Observacao:

- o check considera a hierarquia (se um ancestral esta na lista, descendentes podem herdar o comportamento)

## `physicsFeedback` (e aliases)

Campos aceitos:

- `physicsFeedback`
- `fallingFeedBack` (typo legado)
- `fallingFeedback`

Na `1.21.11`:

- esse flag e usado para ativar feedback de fisica em modelos de axolotl (`axolModel`)
- para puffer existe pipeline especifica (estado do puffer) e integracao propria no renderer

Exemplo real (`Refined Buckets`):

```json
{
  "items": ["minecraft:pufferfish_bucket"],
  "physicsFeedback": true,
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_puffer.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## Particulas em `definition` de Model Parts (JSON) [recomendado]

Model Parts aceita particulas declaradas direto na `definition`, usando os mesmos campos documentados na doc de particulas.

Campos top-level aceitos:

- `particle`
- `particles`
- `particle_effects`
- `particle_emission`
- `particleEmission`

### Recomendacao atual (1.21.11)

Use particulas via `definition` + `on_animation` (JSON), porque:

- timeline particles em `.animation` estao desabilitadas no versao atual

### Exemplo: glow de agua no bone `water`

```json
{
  "items": ["minecraft:water_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_water.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes",
  "bone_textures": [
    {
      "texture": "minecraft:punchy/model_parts_items/textures/water",
      "bones": ["water"]
    }
  ],
  "particles": [
    {
      "type": "minecraft:end_rod",
      "bone": "water",
      "rate": 6,
      "life": 0.8,
      "size": 0.02,
      "size_end": 0.0,
      "alpha": 0.8,
      "alpha_end": 0.0,
      "fullbright": true,
      "tint": [0.45, 0.85, 1.0]
    }
  ]
}
```

### Exemplo: burst no momento da animacao (`on_animation`)

```json
{
  "items": ["minecraft:milk_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_milk.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes",
  "animations": [
    "minecraft:punchy/model_parts_items/animations/bucket_milk.animation.json"
  ],
  "particles": [
    {
      "type": "minecraft:crit",
      "bone": "milk",
      "count": 10,
      "chance": 1.0,
      "spread": [0.03, 0.03, 0.03],
      "on_animation": {
        "name": "drink_milk",
        "timecode": 1.58
      }
    }
  ]
}
```

### Exemplo: particula condicional por trigger de mundo

```json
{
  "particles": [
    {
      "type": "minecraft:splash",
      "bone": "water",
      "rate": 8,
      "triggers": {
        "swimming": true
      }
    }
  ]
}
```

Observacao:

- os triggers de particula (`triggers`) sao avaliados pelo sistema de particulas
- isso e separado dos triggers de `modelPartsAnimation`

## `compat` + Model Parts (como trabalham juntos)

Model Parts nao substitui `compat`; eles se complementam.

Uso tipico (como no `Refined Buckets`):

- `compat.json` cuida de:
- transforms de item/braco
- fisica (pendulum / creature physics)
- customAnimation do braco (nao do modelo Bedrock)

- `definition` cuida de:
- geo/texture/animations do Model Parts
- `modelPartsAnimation` (clips do modelo)
- texturas por osso / emissive / particulas

### Regra pratica

Use `compat` para "como a mao segura o item".

Use `definition` para "como o modelo 3D do item vive por dentro".

## Exemplo completo (estilo production, simplificado)

```json
{
  "items": ["minecraft:milk_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_milk.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes",
  "animations": [
    "minecraft:punchy/model_parts_items/animations/bucket_milk.animation.json"
  ],

  "bone_textures": [
    {
      "texture": "minecraft:punchy/model_parts_items/textures/baldes",
      "bones": ["handle", "outside", "bottom", "inside", "top"]
    },
    {
      "texture": "minecraft:punchy/model_parts_items/textures/milk",
      "bones": ["milk"]
    }
  ],

  "bone_texture_anim": {
    "milk": {
      "frames": 32,
      "frametime": 2,
      "frame_height": 16
    }
  },

  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_axo",
      "disable_walk_on_water_animation": true,
      "disable_rain_dry_out": true
    },
    {
      "type": "useDrink",
      "name": "drink_milk",
      "skip_blend_in": true,
      "skip_blend_out": true
    }
  ],

  "particles": [
    {
      "type": "minecraft:cloud",
      "bone": "milk",
      "on_animation": {
        "name": "drink_milk",
        "timecode": 1.4
      },
      "count": 4,
      "spread": [0.02, 0.02, 0.02],
      "alpha": 0.8,
      "alpha_end": 0.0
    }
  ]
}
```

## Troubleshooting (Model Parts)

### "Nao renderiza nada"

Checklist:

- `items`/`item` presente
- `geo` valido
- `texture` valido
- arquivo esta em `assets/<ns>/punchy/model_parts_items/definitions/*.json`
- pack recarregado (`F3 + T`)

### "Modelo aparece, mas sem animacao"

- `animations` aponta para arquivo correto
- clip existe no arquivo `animations`
- `modelPartsAnimation` tem `type` que o sistema realmente usa (`idle`, `useItem`, `useDrink`, `mining`, `falling`, etc.)
- nome do clip em `name/animation/var_1` existe

### "Animacao existe, mas clip nao toca"

- se for mao esquerda, teste clip com sufixo `_left` e sem sufixo
- confira triggers da entry (`inside_water`, `weather_detection`, etc.)
- confira `items` dentro da entry (se voce usou filtro local)

### "Textura animada nao anima"

- confira `frames`, `frametime`, `frame_height`
- confira altura real da textura: precisa bater `frame_height * frames`
- confira se o bone esta mapeado em `bone_textures`/`bone_texture_anim`

### "Particula por animacao nao dispara"

- use `particles` na `definition`, nao timeline da `.animation` (timeline particle desabilitada na `1.21.11`)
- confira `on_animation.name` com nome real do clip tocado
- confira `timecode`
- teste sem trigger primeiro (`rate`) para validar spawn/base

### "Display do geo nao aplica"

- `item_display_transforms` no `.geo` e comum em exportadores, mas este sistema usa `definition.display`
- se nao definir `display`, usa transform vanilla

## LimitaÃ§Ãµes e comportamentos importantes (1.21.11)

- Timeline particles em `.animation` estao desabilitadas no versao atual.
- `lerp_mode` em keyframes Bedrock e ignorado (sistema usa linear nos keyframes importados).
- `definition.display` e o caminho oficial para transform de exibicao no renderer de Model Parts.
- `definition` invalida (sem `items`, `geo` ou `texture`) e descartada silenciosamente.
- Chaves desconhecidas em varios pontos tendem a ser ignoradas sem erro.
