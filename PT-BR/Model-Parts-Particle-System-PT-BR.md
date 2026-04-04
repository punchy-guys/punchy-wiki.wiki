<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Model-Parts-Bedrock-Items-System-API-PT-BR">⬅️</a></td>
<td align="center"><a href="Home">➡️</a></td>
</tr>
</table>
</div>

Documentacao do sistema de particulas usado nos Model Parts / Bedrock Items do Punchy.

Este documento descreve a API de particulas em JSON (low-code) para Model Parts / Bedrock Items do Punchy.
O foco aqui e a autoria via resource pack (props, formatos, exemplos e comportamento esperado), sem expor implementacao interna do mod.

## Onde configurar

### Definition (JSON do item)

Arquivo tipico:

- `assets/.../model_parts_items/definitions/*.json`

Campos aceitos no JSON da definition:

- `particle`
- `particles`
- `particle_effects`
- `particle_emission`
- `particleEmission`

Cada campo acima aceita:

- string completa: `"particle(type=minecraft:smoke, ...)"`,
- string curta com `=`: `"type=minecraft:smoke, bone=fogo"`,
- string so com id de particula: `"minecraft:smoke"`,
- objeto JSON,
- array misto com qualquer combinacao dos formatos acima.

## Formatos aceitos na Definition (objeto JSON)

Exemplo de objeto:

```json
{
  "type": "minecraft:flame",
  "bone": "fogo",
  "rate": 8,
  "count": 1,
  "triggers": { "mining": true }
}
```

Esse objeto e aceito diretamente pela API (voce nao precisa escrever string manualmente).

### Regras importantes do formato objeto

- `enabled: false` desativa a entrada inteira (ela e ignorada).
- Valores primitivos (`string`, `number`, `boolean`) viram texto direto.
- Vetores aceitos:
- array de 3 valores `[x, y, z]`
- objeto `{ "x": ..., "y": ..., "z": ... }`
- `triggers` (objeto) recebe tratamento especial e gera tokens `trigger_*`.
- `on_animation` (objeto) recebe tratamento especial e gera `on_animation_name` / `on_animation_timecode`.

### Campos ignorados no formato objeto (definition)

No formato objeto da definition, estes campos sao ignorados propositalmente:

- `emissive_strength`
- `emission_strength`
- `emissive_blur`
- `emission_blur`
- `emissive_clamp`
- `emission_clamp`

Observacao:

- isso vale para `objeto JSON` na definition
- para manter a autoria simples, prefira o fluxo JSON/compat

## Como a emissao funciona (definition)

Para particulas declaradas na definition:

- `triggers` filtram quando a emissao pode acontecer
- `emit_for`/`duration` limita o tempo total de vida do emissor
- `emit_interval` tem prioridade sobre `rate`
- `rate` usa acumulador (independente de FPS)
- sem `rate` e sem `emit_interval`, emite no maximo 1 vez por tick (enquanto trigger bater)

Resumo pratico:

- `rate`: "x particulas por segundo"
- `emit_interval`: "uma emissao a cada x segundos"
- sem ambos: "tick-based"

## Props suportadas (JSON definitions/compat) (1.21.11)

Abaixo esta a referencia completa das props suportadas pela API.

## 1) Spawn / alvo da emissao

### `type`

- Tipo da particula (`minecraft:smoke`, `minecraft:flame`, etc.)
- Default: `minecraft:crit`

### `bone`

- Nome do bone/model part de referencia
- Se vazio em compat generic de item, varios casos caem para centro do item

### `target` / `emit_target`

Atalho para definir de onde no item a particula sai (principalmente em definition/item render):

- `bone`
- `item_center`
- `face:<direcao>` (ex.: `face:north`)
- `faces:all` (escolhe face aleatoria)

Exemplos (definition/compat JSON):

```json
{
  "particles": [
    { "type": "minecraft:crit", "target": "item_center" },
    { "type": "minecraft:smoke", "target": "face:up" },
    { "type": "minecraft:flame", "target": "faces:all" }
  ]
}
```

### `target_type` / `emit_target_type`

Mesma ideia do `target`, mas separado.

Valores aceitos (aliases incluidos):

- `bone`
- `item_center` (`center`, `item`)
- `face_center` (`face`)
- `all_faces` (`faces`)

### `target_face` / `face` / `direction` / `dir`

Face usada quando `target_type=face_center`.

Direcoes aceitas:

- `north` / `n`
- `south` / `s`
- `east` / `e`
- `west` / `w`
- `up` / `u` / `top`
- `down` / `d` / `bottom`

## 2) Quantidade e chance

### `count` / `burst`

- Quantidade base por evento de emissao
- Default: `1`
- Clamp: `0..120`
- Observacao: o valor final segue o fator `ease + t` (com ajuste de escala conforme o contexto visual)

### `chance`

- Chance de o evento emitir
- Default: `1.0`
- Clamp: `0..1`

Exemplo (definition/compat JSON):

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "count": 6,
      "chance": 0.25
    }
  ]
}
```

## 3) Posicao / espalhamento / velocidade

### `offset`

- Deslocamento da origem da particula (vec3 `x:y:z`)
- Default: `0:0:0`

### `spread`

- Aleatoriedade aplicada no spawn (e uma parte dela tambem na velocidade)
- Default: `0:0:0`

Nota:

- `spread` entra no spawn completo
- e tambem entra na velocidade com fator `0.25`

### `velocity`

- Velocidade inicial (vec3 `x:y:z`)
- E multiplicada pelo fator `eased` (`ease + t`)
- Default: `0:0:0`

Exemplo (definition/compat JSON):

```json
{
  "particles": [
    {
      "type": "minecraft:smoke",
      "offset": [0, 0.05, 0],
      "spread": [0.01, 0.02, 0.01],
      "velocity": [0, 0.03, 0]
    }
  ]
}
```

## 4) Easing local da emissao (escala do evento)

### `ease`

- Curva usada para calcular o fator `eased` via `t`
- Default: `linear`

Curvas suportadas:

- `linear`
- `ease_in_quad`
- `ease_out_quad`
- `ease_in_out_cubic`

Qualquer outro nome:

- cai para comportamento linear (sem erro)

### `t`

- Parametro `0..1` usado pelo `ease`
- Default: `1.0`
- Clamp: `0..1`

Uso pratico:

- controla intensidade do evento (quantidade/velocidade etc.) sem mudar o formato JSON da API

## 5) Emissao ao longo do tempo (rate / interval / duracao)

### `rate` / `rate_per_sec` / `pps`

- Taxa de emissao por segundo
- Default: `0`
- Clamp: `0..120`

### `emit_interval` / `emit_every_seconds` / `interval_seconds` / `spawn_every_seconds`

- Intervalo fixo entre emissoes (segundos)
- Default: `0`
- Clamp: `0..60`

### `emit_for` / `duration`

- Duracao maxima do emissor (segundos)
- Default: `0` (sem limite extra)
- Clamp: `0..30`

### `emit_ease`

- Curva de ramp de emissao ao longo da vida do emissor
- Usa as mesmas curvas de `ease`
- Mais relevante em emissores ativos (ex.: emissao ligada ao tempo de uma animacao)

### `emit_full_anim` / `emit_full_animation` / `full_anim` / `full_animation`

- Quando aplicavel, estende emissao para a duracao da animacao inteira
- Mais util quando a emissao depende do tempo de uma animacao

Nota (definition):

- em emissor passivo de definition, `emit_ease`/`emit_full_animation` nao sao o principal mecanismo
- o comportamento continuo vem de `rate`, `emit_interval`, `triggers`, `emit_for`

## 6) Vida e visual da particula

### `life` / `lifetime`

- Vida da particula em segundos
- Default: `1.1`
- Clamp: `0.05..60`

### `size`

- Tamanho inicial
- Default: `0.028`
- Clamp: `0.001..2.0`

### `size_end`

- Tamanho final (interpolado por `ease` ao longo da vida)
- Default: `0.006`
- Clamp: `0..2.0`

### `alpha`

- Alpha inicial
- Default: `0.95`
- Aceita `0..1` (normal) e tambem `0..255` (convertido automaticamente)
- Clamp final: `0..1`

### `alpha_end`

- Alpha final
- Default: `0.0`
- Aceita `0..1` (normal) e tambem `0..255` (convertido automaticamente)
- Clamp final: `0..1`

### `drag`

- Arrasto aplicado por tick (com ajuste para delta time)
- Default: `0.93`
- Clamp: `0..1.2`

Regra pratica:

- `< 1.0` desacelera
- `= 1.0` sem arrasto
- `> 1.0` acelera (pode ficar mais "explosivo")

### `gravity`

- Gravidade aplicada no eixo Y por simulacao
- Default: `0.0`
- Clamp: `-2..2`

Observacao:

- valor positivo sobe (adiciona Y)
- valor negativo desce

## 7) Luz / brilho / emissive

### `fullbright` / `full_bright`

- Ativa iluminacao total
- Default: `true`

### `full_day_light` / `fulldaylight` / `day_fullbright` / `daylight_fullbright`

- Forca fullbright somente durante o dia (0..12000) em dimensoes com skylight
- Default: `false`

### `light_percent` / `light_pct` / `light` / `brightness_percent`

- Mistura entre luz amostrada do mundo e fullbright
- Default: `-1` (nao definido internamente)
- Clamp quando informado: `0..100`

Exemplos:

- `light_percent=0` -> usa luz normal do mundo
- `light_percent=50` -> mistura 50%
- `light_percent=100` -> fullbright

### `emissive_strength` / `emission_strength` / `emissive` / `strength`

- Intensidade da camada emissive overlay
- Default: `100`
- Clamp: `0..100`

### `emissive_blur` / `emission_blur` / `blur`

- Ativa blur glow extra na camada emissive
- Default: `false`

### `emissive_clamp` / `emission_clamp` / `clamp`

- Controle de clamp na render layer emissive
- Default: `true`

Nota:

- a camada emissive extra so aparece quando `fullbright` (ou `full_day_light` ativo) e `light_percent` nao esta "limitando" abaixo de ~100

## 8) Cor e textura

### `texture`

- Textura custom da particula
- Aceita `namespace:path`
- Pode ser caminho direto ou path parcial

Exemplos:

- `minecraft:particle/flame`
- `minecraft:textures/particle/flame.png`
- `minecraft:punchy/particles/blue_glow`

### `tint` / `color` / `rgb`

- Cor multiplicativa (vec3 em faixa `0..1`)
- Clamp por canal: `0..1`

Exemplo (definition/compat JSON):

```json
{
  "particles": [
    {
      "type": "minecraft:smoke",
      "tint": [0.2, 0.7, 1.0]
    }
  ]
}
```

### Como a textura e resolvida (ordem)

Quando `texture` foi informado:

1. tenta caminho direto (`namespace:path(.png)`)
2. tenta `namespace:textures/<path>.png`
3. tenta `namespace:textures/particle/<path>.png`
4. compat extra para paths iniciando com `particle/...` -> `textures/particle/...`

Se nada existir, usa o id explicito como fallback (`.png` se precisar).

Quando `texture` NAO foi informado:

1. tenta `assets/<ns>/particles/<type>.json` e pega a primeira textura
2. tenta `textures/particle/<type>.png`
3. tenta `textures/particle/<type>_0.png`
4. fallback heuristico por nome (`soul`, `smoke`, `campfire/ash`)
5. fallback final: flame padrao

### Tint automatico (caso especial)

Se `tint` nao for definido:

- alguns tipos de lava (`falling_lava`, `landing_lava`, etc.) recebem tint automatico
- resto fica branco (`1,1,1`)

## 9) Movimento orbital (orbit)

### `motion` / `movement` / `motion_mode`

Valores:

- `linear` (default)
- `orbit`

Aliases aceitos:

- `default`, `drag` -> `linear`
- `orbital`, `circle` -> `orbit`

### `motion_space` / `orbit_space`

- Espaco usado para `orbit_axis` e `orbit_center`
- Default: `bone`

### `orbit_radius` / `radius`

- Raio da orbita
- Clamp: `0..4`

### `orbit_speed` / `angular_speed`

- Velocidade angular (convertida internamente para rad/tick)
- Clamp: `-20..20`

### `orbit_axis` / `axis`

- Eixo da orbita (vec3)
- Default: `0:1:0`

### `orbit_phase` / `phase`

- Fase inicial em graus
- Sem clamp (float)

### `orbit_center` / `center_offset` / `motion_center`

- Offset do centro da orbita (vec3)
- Somado ao centro de emissao

Exemplo (definition/compat JSON):

```json
{
  "particles": [
    {
      "type": "minecraft:end_rod",
      "bone": "fogo",
      "motion": "orbit",
      "orbit_radius": 0.05,
      "orbit_speed": 2.0,
      "orbit_axis": [0, 1, 0],
      "orbit_phase": 90,
      "rate": 10,
      "life": 0.8
    }
  ]
}
```

## 10) Triggers (definition e strings)

Voce pode configurar triggers tanto:

- por tokens diretos (`trigger_jump=true`, etc.)
- por objeto `triggers` no formato JSON da definition

### Triggers suportados

- `jump` (pulso)
- `landing` (pulso)
- `walking` (continuo)
- `sprinting` (continuo)
- `swimming` (continuo)
- `falling` (continuo, com opcional `min_blocks`)
- `attacking` (pulso)
- `useItem` (continuo, por mao que esta usando o item)
- `mining` (hibrido: continuo e tambem pulso)
- `biome` (filtro continuo)

### Aliases comuns de trigger (API)

- `trigger_jump`, `jump`
- `trigger_landing`, `landing`
- `trigger_walking`, `walking`, `walkgin` (alias com typo suportado)
- `trigger_sprinting`, `sprinting`
- `trigger_swimming`, `swimming`, `swiming` (alias com typo suportado)
- `trigger_falling`, `falling`
- `trigger_attacking`, `attacking`, `attack`
- `trigger_use_item`, `trigger_useitem`, `use_item`, `useitem`
- `trigger_mining`, `mining`

### `falling` com minimo de blocos

Em objeto `triggers`, aceita:

```json
"triggers": {
  "falling": { "min_blocks": 3 }
}
```

Aliases de `min_blocks` aceitos no objeto:

- `min_blocks`
- `minBlocks`
- `min_height`
- `minHeight`
- `min`

### `biome` aceito em varios formatos

Aceita:

- string: `"minecraft:badlands"`
- array: `["minecraft:badlands", "#minecraft:is_overworld"]`
- objeto com 1 biome: `{ "name": "minecraft:badlands" }`
- objeto com lista: `{ "names": ["minecraft:badlands"] }`
- objeto com alias de lista: `{ "biomes": ["minecraft:badlands"] }`

Tambem aceita tag com `#`.

### `trigger_mode` / `trigger_logic` / `triggers_mode` / `triggers_logic`

Controla combinacao entre triggers:

- padrao: `ALL` (todos precisam bater)
- `any` / `or`: qualquer trigger configurado pode bater

Exemplo (definition/compat JSON):

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "trigger_walking": true,
      "trigger_sprinting": true,
      "trigger_mode": "any"
    }
  ]
}
```

## 11) Trigger por animacao (`on_animation`)

Suporta disparar por nome + timecode de animacao.

### Formas aceitas em JSON (recomendado)

Forma curta em campo string:

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "on_animation": "nome_da_animacao@0.25"
    }
  ]
}
```

ou separado (campos diretos):

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "on_animation_name": "nome_da_animacao",
      "on_animation_timecode": 0.25
    }
  ]
}
```

Aliases aceitos:

- `on_animation_name` / `trigger_animation_name` / `animation_name`
- `on_animation_timecode` / `trigger_animation_timecode` / `animation_timecode` / `timecode`
- `on_animation` / `trigger_on_animation`

### Forma aceita (objeto na definition)

```json
"on_animation": {
  "name": "mining_forward",
  "timecode": 0.15
}
```

Observacoes:

- compara nome da animacao atual (case-insensitive)
- funciona com loop (o tempo e tratado de forma continua)
- e um trigger de pulso (nao continuo)

## 12) Props avancadas (normalmente so para tuning fino)

Estas props existem e sao suportadas, mas sao avancadas:

### `ignore_model_rotation_for_emit` / `ignore_model_rotation` / `emit_ignore_model_rotation` / `no_model_rot_emit`

- Default: `true`
- Influencia como offset/centro de emissao sao orientados no camada visual in-hand
- Pode ajudar quando rotacao do item gera drift visual indesejado

### `synthetic_world_local` / `fake_world_local` / `pseudo_world_local`

- Default: `true`
- Modo especial para estabilidade visual em local-space (especialmente em certas situacoes de camera/shader)

### `lock_in_model` / `lock_model` / `pinned_in_model`

- Default: `false`
- Quando `true`, a particula fica travada no modelo/item (sem drift de camera/world).
- Desativa simulacao dinamica da particula:
  - sem movimento por `velocity`/`drag`/`gravity`
  - sem orbit
  - sem animacao por `size_end` / `alpha_end`
  - sem animacao de textura por frame
- `life` deixa de ser relevante para uso pratico (particula fica persistente por toda a sessao do emissor).
- Quando nao ha `rate` nem `emit_interval`, o emissor faz spawn unico (nao fica respawnando a cada tick).

### `world_preview_behind_local` / `world_layer_behind_local` / `world_behind_local` / `release_preview_layer`

- Default: `true`
- Controle de preview world-pass atras da camada local (configuracao avancada)

### `world_preview_bias` / `world_layer_bias` / `behind_local_bias` / `release_preview_bias`

- Default recomendado: `0.0015`
- Clamp: `0..0.05`

Observacao:

- esse grupo e de configuracao avancada
- algumas opcoes avancadas podem mudar entre versoes; use apenas se precisar corrigir artefatos visuais especificos
- use so se voce estiver ajustando artefatos visuais

## Valores padrao importantes (resumo rapido)

- `type = minecraft:crit`
- `count = 1`
- `chance = 1.0`
- `ease = linear`
- `t = 1.0`
- `life = 1.1`
- `size = 0.028`
- `size_end = 0.006`
- `alpha = 0.95`
- `alpha_end = 0.0`
- `drag = 0.93`
- `gravity = 0.0`
- `fullbright = true`
- `offset_space = bone`
- `velocity_space = world`
- `motion_mode = linear`
- `motion_space = bone`
- `orbit_axis = 0:1:0`

## Exemplos

### Exemplo 1: fumaca simples em um bone (definition/compat JSON)

```json
{
  "particles": [
    {
      "type": "minecraft:smoke",
      "bone": "fogo",
      "rate": 18,
      "count": 1,
      "life": 1.2,
      "size": 0.03,
      "size_end": 0.01,
      "alpha": 0.95,
      "alpha_end": 0.0,
      "drag": 0.93,
      "gravity": -0.01,
      "offset": [0, 0, 0],
      "spread": [0.01, 0.01, 0.01]
    }
  ]
}
```

O que isso faz:

- solta fumaca continuamente
- cada particula nasce um pouco aleatoria (`spread`)
- vai sumindo e encolhendo com o tempo

### Exemplo 2: brilho azul custom com trigger de mining (definition objeto)

```json
{
  "particles": [
    {
      "type": "minecraft:falling_lava",
      "bone": "fogo",
      "rate": 10,
      "count": 1,
      "fullbright": true,
      "texture": "minecraft:punchy/particles/blue_glow",
      "tint": [0.25, 0.55, 1.0],
      "triggers": {
        "mining": true
      }
    }
  ]
}
```

O que isso faz:

- emite so quando `mining` estiver ativo
- usa textura custom
- colore a particula de azul

### Exemplo 3: poeira ao cair so depois de certa altura

```json
{
  "particles": [
    {
      "type": "minecraft:campfire_cosy_smoke",
      "target": "item_center",
      "rate": 8,
      "count": 1,
      "triggers": {
        "falling": { "min_blocks": 3 }
      }
    }
  ]
}
```

O que isso faz:

- nao ativa em quedas pequenas
- comeca a emitir quando a queda passa do limite

### Exemplo 4: trigger por animacao no tempo certo

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "count": 8,
      "chance": 1.0,
      "on_animation": {
        "name": "attack_right",
        "timecode": 0.12
      }
    }
  ]
}
```

O que isso faz:

- dispara um burst no frame/tempo da animacao
- bom para "impact spark", "slash dust", etc.

### Exemplo 5: orbita em volta do centro do item

```json
{
  "particles": [
    {
      "type": "minecraft:end_rod",
      "target": "item_center",
      "rate": 6,
      "life": 0.8,
      "motion": "orbit",
      "orbit_radius": 0.05,
      "orbit_speed": 3.0,
      "orbit_axis": [0, 1, 0],
      "orbit_phase": 45,
      "fullbright": true,
      "tint": [0.5, 1.0, 0.9]
    }
  ]
}
```

## Dicas praticas (workflow)

1. Comece simples:
- `type`, `bone/target`, `rate`, `life`, `size`, `alpha`

2. Depois adicione movimento:
- `offset`, `spread`, `velocity`

3. Depois refine visual:
- `texture`, `tint`, `fullbright`, `light_percent`

4. So por ultimo use avancadas:
- `motion=orbit`
- `trigger_mode=any`
- `on_animation`
- props avancadas de compatibilidade visual

## Troubleshooting

### "Nada aparece"

Checklist:

- `type` valido (`minecraft:smoke`, etc.)
- `count > 0`
- `chance > 0`
- `alpha > 0` e `size > 0`
- trigger esta realmente acontecendo
- `F3 + T` para recarregar packs

### "Trigger nao dispara"

- confirme se esta usando `triggers` (objeto) ou `trigger_*` (token)
- se usar varios triggers, lembre que padrao e `ALL`
- teste `trigger_mode=any`
- para `attacking`, precisa alvo de ataque valido (entidade danificavel)
- para `useItem`, precisa estar usando item de fato (segurando uso)
- para `mining`, precisa estado de mining/aim em bloco

### "Textura custom nao aparece"

- teste path completo com namespace
- confira `.png`
- confira se o arquivo esta em `assets/<namespace>/...`
- tente `textures/particle/...` explicitamente

### "Brilho/emissive estranho"

- `fullbright` controla muita coisa do resultado final
- `light_percent` pode "segurar" o brilho (ex.: 50)
- `emissive_*` em objeto da definition e ignorado (prefira `fullbright`/`light_percent` no fluxo JSON para evitar ruido)