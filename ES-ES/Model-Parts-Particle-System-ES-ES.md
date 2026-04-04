<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Model-Parts-Bedrock-Items-System-API-ES-ES">⬅️</a></td>
<td align="center"><a href="Home">➡️</a></td>
</tr>
</table>
</div>

Documentación para el sistema de partículas utilizado por Punchy Model Parts / Bedrock Items.

Este documento describe la API de partículas JSON (código bajo) para piezas de modelo Punchy/elementos Bedrock.
El enfoque aquí es la creación de paquetes de recursos (accesorios, formatos, ejemplos y comportamiento esperado), centrado en el comportamiento de API pública y la creación de JSON.

## Dónde configurar

### Definición (elemento JSON)

Archivo típico:

-`assets/.../model_parts_items/definitions/*.json`

Campos aceptados en la definición JSON:

-`particle`
-`particles`
-`particle_effects`
-`particle_emission`
-`particleEmission`

Cada campo de arriba acepta:

- cadena completa: `"particle(type=minecraft:smoke, ...)"`,
- cadena abreviada con `=`: `"type=minecraft:smoke, bone=fogo"`,
- cadena de identificación de partícula simple: `"minecraft:smoke"`,
- objeto JSON,
- matriz mixta con cualquier combinación anterior.

## Formatos aceptados en Definición (objeto JSON)

Objeto de ejemplo:

```json
{
  "type": "minecraft:flame",
  "bone": "fogo",
  "rate": 8,
  "count": 1,
  "triggers": { "mining": true }
}
```

La API acepta este objeto directamente (no es necesario escribir cadenas manualmente).

### Reglas importantes para el formato de objetos

- `enabled: false` desactiva toda la entrada (se ignora).
- Los valores primitivos (`string`, `number`, `boolean`) se convierten directamente.
- Formatos vectoriales aceptados:
- Matriz de 3 valores `[x, y, z]`
- objeto `{ "x": ..., "y": ..., "z": ... }`
- `triggers` (objeto) recibe un manejo especial y genera tokens `trigger_*`.
- `on_animation` (objeto) recibe un manejo especial y genera `on_animation_name`/`on_animation_timecode`.

### Campos ignorados en formato de objeto (definición)

En el formato de objeto de definición, estos campos se ignoran intencionalmente:

-`emissive_strength`
-`emission_strength`
-`emissive_blur`
-`emission_blur`
-`emissive_clamp`
-`emission_clamp`

Notas:

- esto se aplica a `JSON object` entradas en las definiciones
- para mantener la creación simple y silenciosa, prefiera el flujo JSON/compat

## Cómo funciona la emisión (definición)

Para partículas declaradas en la definición:

- `triggers` control cuando se permite la emisión
- `emit_for` / `duration` limita la vida útil total del emisor
- `emit_interval` tiene prioridad sobre `rate`
- `rate` utiliza un acumulador (independiente de FPS)
- sin `rate` y sin `emit_interval`, emite como máximo una vez por tick (mientras los activadores coinciden)

Resumen práctico:

- `rate`: "x partículas por segundo"
- `emit_interval`: "una emisión cada x segundos"
- sin ambos: "basado en ticks"

## Accesorios admitidos (definiciones/compatibilidad JSON) (1.21.11)

A continuación se muestra la referencia completa de los accesorios compatibles con la API.

## 1) Objetivo de generación/emisión

### `type`

- Tipo de partícula (`minecraft:smoke`, `minecraft:flame`, etc.)
- Predeterminado: `minecraft:crit`

### `bone`

- Referencia del hueso/nombre de la pieza del modelo
- Si está vacío en la compatibilidad de artículos genéricos, varios casos regresan al centro de artículos

### `target` / `emit_target`

Atajo para definir de dónde se genera la partícula (principalmente para definición/renderizado de elementos):

-`bone`
-`item_center`
- `face:<direction>` (ej.: `face:north`)
- `faces:all` (cara aleatoria)

Ejemplos (definición/compatibilidad JSON):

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

La misma idea que `target`, pero explícita/separada.

Valores aceptados (incluidos alias):

-`bone`
-`item_center` (`center`, `item`)
-`face_center` (`face`)
-`all_faces` (`faces`)

### `target_face` / `face` / `direction` / `dir`

Cara utilizada cuando `target_type=face_center`.

Direcciones aceptadas:

- `north` / `n`
- `south` / `s`
- `east` / `e`
- `west` / `w`
- `up` / `u` / `top`
- `down` / `d` / `bottom`

## 2) Conteo y probabilidad

### `count` / `burst`

- Monto base por evento de emisión
- Predeterminado: `1`
- Abrazadera: `0..120`
- Nota: el valor final sigue el factor `ease + t` (con ajuste de escala según el contexto visual)

### `chance`

- Posibilidad de que se emita el evento.
- Predeterminado: `1.0`
- Abrazadera: `0..1`

Ejemplo (definición/compatibilidad JSON):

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

## 3) Posición / extensión / velocidad

### `offset`

- Desplazamiento del origen de generación (vec3)
- Predeterminado: `0:0:0`

### `spread`

- Distribución aleatoria aplicada al desove (y parcialmente a la velocidad)
- Predeterminado: `0:0:0`

Nota:

- `spread` afecta la posición de generación completa
- y también afecta la velocidad con un factor `0.25`

### `velocity`

- Velocidad inicial (vec3)
- Multiplicado por el factor `eased` (`ease + t`)
- Predeterminado: `0:0:0`

Ejemplo (definición/compatibilidad JSON):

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

## 4) Flexibilización de emisiones locales (escala de evento)

### `ease`

- Curva utilizada para calcular el factor `eased` a partir de `t`
- Predeterminado: `linear`

Curvas implementadas:

-`linear`
-`ease_in_quad`
-`ease_out_quad`
-`ease_in_out_cubic`

Cualquier otro nombre:

- vuelve al comportamiento lineal (sin error)

### `t`

- Parámetro `0..1` utilizado por `ease`
- Predeterminado: `1.0`
- Abrazadera: `0..1`

Uso práctico:

- controla la intensidad del evento (recuento/velocidad/etc.) sin cambiar la lógica del sistema

## 5) Emisión en el tiempo (tasa/intervalo/duración)

### `rate` / `rate_per_sec` / `pps`

- Tasa de emisión por segundo
- Predeterminado: `0`
- Abrazadera: `0..120`

### `emit_interval` / `emit_every_seconds` / `interval_seconds` / `spawn_every_seconds`

- Intervalo fijo entre emisiones (segundos)
- Predeterminado: `0`
- Abrazadera: `0..60`

### `emit_for` / `duration`

- Duración máxima del emisor (segundos)
- Predeterminado: `0` (sin límite adicional)
- Abrazadera: `0..30`

### `emit_ease`

- Curva de rampa de emisión a lo largo de la vida útil del emisor
- Utiliza los mismos nombres de curva que `ease`
- Más relevante para emisores activos (ej.: emisión ligada al tiempo de animación)

### `emit_full_anim` / `emit_full_animation` / `full_anim` / `full_animation`

- Cuando corresponda, extiende la emisión a la duración completa de la animación.
- Más útil cuando la emisión depende del tiempo de animación.

Nota (definición):

- en emisores de definición pasiva, `emit_ease` / `emit_full_animation` no son el mecanismo principal
- el comportamiento continuo está impulsado principalmente por `rate`, `emit_interval`, `triggers`, `emit_for`

## 6) Vida útil de las partículas y efectos visuales

### `life` / `lifetime`

- Vida útil de las partículas en segundos.
- Predeterminado: `1.1`
- Abrazadera: `0.05..60`

### `size`

- Tamaño inicial
- Predeterminado: `0.028`
- Abrazadera: `0.001..2.0`

### `size_end`

- Tamaño final (interpolado a lo largo de la vida usando `ease`)
- Predeterminado: `0.006`
- Abrazadera: `0..2.0`

### `alpha`

- Alfa inicial
- Predeterminado: `0.95`
- Acepta `0..1` (normal) y también `0..255` (convertido automáticamente)
- Abrazadera final: `0..1`

### `alpha_end`

- Alfa final
- Predeterminado: `0.0`
- Acepta `0..1` (normal) y también `0..255` (convertido automáticamente)
- Abrazadera final: `0..1`

### `drag`

- Arrastre por tick (ajustado en tiempo delta)
- Predeterminado: `0.93`
- Abrazadera: `0..1.2`

Regla práctica:

- `< 1.0` se ralentiza
- `= 1.0` sin arrastre
- `> 1.0` acelera (puede parecer explosivo)

### `gravity`

- Simulación de gravedad en el eje Y.
- Predeterminado: `0.0`
- Abrazadera: `-2..2`

Nota:

- el valor positivo se mueve hacia arriba (suma Y)
- el valor negativo se mueve hacia abajo

## 7) Iluminación / brillo / emisivo

### `fullbright` / `full_bright`

- Permite una iluminación con brillo total
- Predeterminado: `true`

### `full_day_light` / `fulldaylight` / `day_fullbright` / `daylight_fullbright`

- Fuerza el brillo total sólo durante el día (0..12000) en dimensiones con claraboya
- Predeterminado: `false`

### `light_percent` / `light_pct` / `light` / `brightness_percent`

- Combina iluminación de muestras mundiales con brillo total
- Valor predeterminado interno: `-1` (desarmado)
- Abrazadera cuando se proporciona: `0..100`

Ejemplos:

- `light_percent=0` -> solo iluminación mundial
- `light_percent=50` -> 50% mezcla
- `light_percent=100` -> brillo completo

### `emissive_strength` / `emission_strength` / `emissive` / `strength`

- Intensidad de superposición emisiva
- Predeterminado: `100`
- Abrazadera: `0..100`

### `emissive_blur` / `emission_blur` / `blur`

- Permite un brillo desenfocado extra emisivo
- Predeterminado: `false`

### `emissive_clamp` / `emission_clamp` / `clamp`

- Control de sujeción para la capa de renderizado emisivo
- Predeterminado: `true`

Nota:

- la superposición emisiva adicional solo se muestra cuando `fullbright` (o `full_day_light` activo) está habilitado y `light_percent` no limita el brillo por debajo de ~100

## 8) Color y textura

### `texture`

- Textura de partículas personalizada
- Acepta `namespace:path`
- Puede ser camino directo o camino parcial.

Ejemplos:

-`minecraft:particle/flame`
-`minecraft:textures/particle/flame.png`
-`minecraft:punchy/particles/blue_glow`

### `tint` / `color` / `rgb`

- Color multiplicativo (vec3 en el rango `0..1`)
- Abrazadera por canal: `0..1`

Ejemplo (definición/compatibilidad JSON):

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

### Orden de resolución de textura

Cuando se proporciona `texture`:

1. Pruebe la ruta directa (`namespace:path(.png)`)
2. prueba `namespace:textures/<path>.png`
3. prueba `namespace:textures/particle/<path>.png`
4. compatibilidad adicional para rutas que comienzan con `particle/...` -> `textures/particle/...`

Si no existe ninguno, mantiene la identificación explícita como alternativa (agrega `.png` si es necesario).

Cuando `texture` NO se proporciona:

1. prueba `assets/<ns>/particles/<type>.json` y usa la primera textura
2. prueba `textures/particle/<type>.png`
3. prueba `textures/particle/<type>_0.png`
4. respaldo heurístico por nombre (`soul`, `smoke`, `campfire/ash`)
5. respaldo final: textura de llama predeterminada

### Tinte automático (caso especial)

Si `tint` no está definido:

- algunos tipos de partículas de lava (`falling_lava`, `landing_lava`, etc.) obtienen un tinte automático
- de lo contrario permanece blanco (`1,1,1`)

## 9) Movimiento orbital (órbita)

### `motion` / `movement` / `motion_mode`

Valores:

- `linear` (predeterminado)
-`orbit`

Alias ​​aceptados:

- `default`, `drag` -> `linear`
- `orbital`, `circle` -> `orbit`

### `motion_space` / `orbit_space`

- Espacio utilizado para `orbit_axis` y `orbit_center`
- Predeterminado: `bone`

### `orbit_radius` / `radius`

- Radio de órbita
- Abrazadera: `0..4`

### `orbit_speed` / `angular_speed`

- Velocidad angular (aplicada como rad/tick)
- Abrazadera: `-20..20`

### `orbit_axis` / `axis`

- Eje de órbita (vec3)
- Predeterminado: `0:1:0`

### `orbit_phase` / `phase`

- Fase inicial en grados
- Sin abrazadera (flotador)

### `orbit_center` / `center_offset` / `motion_center`

- Desplazamiento del centro de la órbita (vec3)
- Agregado al centro de emisión.

Ejemplo (definición/compatibilidad JSON):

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

## 10) Activadores (campos de definición y estilo de token)

Puede configurar desencadenadores usando:

- campos directos (`trigger_jump=true`, etc.) en JSON
- `triggers` objeto en definición JSON

### Desencadenadores admitidos

- `jump` (pulso)
- `landing` (pulso)
- `walking` (continuo)
- `sprinting` (continuo)
- `swimming` (continuo)
- `falling` (continuo, opcional `min_blocks`)
- `attacking` (pulso)
- `useItem` (continuo, por mano que esté usando el artículo)
- `mining` (híbrido: continuo + pulso)
- `biome` (filtro continuo)

### Alias ​​de activación comunes (API)

-`trigger_jump`, `jump`
-`trigger_landing`, `landing`
- `trigger_walking`, `walking`, `walkgin` (se admite alias de error tipográfico)
-`trigger_sprinting`, `sprinting`
- `trigger_swimming`, `swimming`, `swiming` (se admite alias de error tipográfico)
-`trigger_falling`, `falling`
-`trigger_attacking`, `attacking`, `attack`
-`trigger_use_item`, `trigger_useitem`, `use_item`, `useitem`
-`trigger_mining`, `mining`

### `falling` con bloques mínimos

En el objeto `triggers`, aceptado:

```json
"triggers": {
  "falling": { "min_blocks": 3 }
}
```

Alias ​​aceptados para `min_blocks` en el objeto:

-`min_blocks`
-`minBlocks`
-`min_height`
-`minHeight`
-`min`

### `biome` formatos aceptados

Aceptado:

- cadena: `"minecraft:badlands"`
- matriz: `["minecraft:badlands", "#minecraft:is_overworld"]`
- objeto de bioma único: `{ "name": "minecraft:badlands" }`
- objeto de lista: `{ "names": ["minecraft:badlands"] }`
- objeto de lista de alias: `{ "biomes": ["minecraft:badlands"] }`

También se admiten etiquetas de bioma con `#`.

### `trigger_mode` / `trigger_logic` / `triggers_mode` / `triggers_logic`

Controla cómo se combinan los activadores:

- predeterminado: `ALL` (todos los activadores configurados deben coincidir)
- `any` / `or`: cualquier activador configurado puede coincidir

Ejemplo (definición/compatibilidad JSON):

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

## 11) Activador de animación (`on_animation`)

Admite activación por nombre de animación + código de tiempo.

### Formularios JSON aceptados (recomendado)

Forma corta en un campo de cadena:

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

O dividir en campos directos:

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

Alias ​​aceptados:

- `on_animation_name` / `trigger_animation_name` / `animation_name`
- `on_animation_timecode` / `trigger_animation_timecode` / `animation_timecode` / `timecode`
- `on_animation` / `trigger_on_animation`

### Forma de objeto aceptada en la definición

```json
"on_animation": {
  "name": "mining_forward",
  "timecode": 0.15
}
```

Notas:

- compara el nombre del clip de animación actual (no distingue entre mayúsculas y minúsculas)
- admite clips de bucle (el sistema maneja el ajuste de tiempo)
- se comporta como un disparador de pulso (no continuo)

## 12) Accesorios avanzados (generalmente solo para ajustes finos)

Estos accesorios existen y son compatibles, pero son avanzados:

### `ignore_model_rotation_for_emit` / `ignore_model_rotation` / `emit_ignore_model_rotation` / `no_model_rot_emit`

- Predeterminado: `true`
- Afecta cómo se aplica la orientación del centro de emisión/compensación en la tubería en mano
- Puede ayudar cuando la rotación de elementos provoca una desviación visual

### `synthetic_world_local` / `fake_world_local` / `pseudo_world_local`

- Predeterminado: `true`
- Modo especial para estabilidad visual en el espacio local (especialmente en algunos escenarios de cámara/sombreador)

### `lock_in_model` / `lock_model` / `pinned_in_model`

- Predeterminado: `false`
- Cuando `true`, la partícula está bloqueada en el modelo/elemento (sin cámara/deriva mundial).
- La simulación dinámica está deshabilitada:
  - sin movimiento `velocity` / `drag` / `gravity`
  - sin órbita
  - sin interpolación `size_end` / `alpha_end`
  - sin animación de textura basada en cuadros
- `life` se vuelve efectivamente irrelevante (la partícula permanece persistente durante la vida útil del emisor).
- Si no se configuran `rate` ni `emit_interval`, el emisor realiza una generación única (no reaparece cada tick).

### `world_preview_behind_local` / `world_layer_behind_local` / `world_behind_local` / `release_preview_layer`

- Predeterminado: `true`
- Controla la vista previa del pase mundial detrás de la capa local (comportamiento visual avanzado)

### `world_preview_bias` / `world_layer_bias` / `behind_local_bias` / `release_preview_bias`

- Valor predeterminado interno: `0.0015`
- Abrazadera: `0..0.05`

Nota:

- este grupo es de configuración avanzada
- en el proceso actual `1.21.11`, parte del flujo de lanzamiento retrasado/vista previa mundial se simplificó/deshabilitó para evitar la deriva
- Úselos sólo si está reparando artefactos visuales

## Valores predeterminados importantes (resumen rápido)

-`type = minecraft:crit`
-`count = 1`
-`chance = 1.0`
-`ease = linear`
-`t = 1.0`
-`life = 1.1`
-`size = 0.028`
-`size_end = 0.006`
-`alpha = 0.95`
-`alpha_end = 0.0`
-`drag = 0.93`
-`gravity = 0.0`
-`fullbright = true`
-`offset_space = bone`
-`velocity_space = world`
-`motion_mode = linear`
-`motion_space = bone`
-`orbit_axis = 0:1:0`

## Ejemplos

### Ejemplo 1: humo simple sobre un hueso (definición/compatibilidad JSON)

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

Qué hace:

- emite humo continuamente
- cada partícula se genera con cierta aleatoriedad (`spread`)
- las partículas se desvanecen y se encogen con el tiempo

### Ejemplo 2: brillo azul personalizado con activador de minería (objeto de definición)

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

Qué hace:

- emite solo mientras `mining` está activo
- utiliza una textura personalizada
- colorea la partícula de azul

### Ejemplo 3: polvo solo después de una caída más alta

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

Qué hace:

- no se activa en caso de pequeñas caídas
- comienza a emitir después de que la caída supera el umbral

### Ejemplo 4: activar en el momento exacto de la animación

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

Qué hace:

- emite una ráfaga en el tiempo/cuadro de la animación
- bueno para chispas de impacto, polvo cortado, etc.

### Ejemplo 5: órbita alrededor del centro del elemento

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

## Consejos prácticos para el flujo de trabajo

1. Empiece de forma sencilla:
- `type`, `bone/target`, `rate`, `life`, `size`, `alpha`

2. Luego agregue movimiento:
-`offset`, `spread`, `velocity`

3. Luego refine las imágenes:
-`texture`, `tint`, `fullbright`, `light_percent`

4. Sólo entonces utilice funciones avanzadas:
-`motion=orbit`
-`trigger_mode=any`
-`on_animation`
- accesorios avanzados de compatibilidad visual

## Solución de problemas

### "No aparece nada"

Lista de verificación:

- `type` válido (`minecraft:smoke`, etc.)
-`count > 0`
-`chance > 0`
- `alpha > 0` y `size > 0`
- la condición desencadenante está sucediendo realmente
- recargar paquetes con `F3 + T`

### "El gatillo no dispara"

- confirme si está utilizando `triggers` (objeto) o `trigger_*` (campos directos)
- si utiliza varios activadores, recuerde que el valor predeterminado es `ALL`
- prueba `trigger_mode=any`
- para `attacking`, necesitas un objetivo dañable válido
- para `useItem`, debes estar usando activamente un elemento (manteniendo el uso)
- para `mining`, necesitas un estado minero activo/apuntar a un bloque

### "La textura personalizada no se muestra"

- prueba con ruta completa con espacio de nombres
- comprobar `.png`
- confirmar la ubicación del archivo en `assets/<namespace>/...`
- prueba `textures/particle/...` explícito

### "La emisividad/brillo parece incorrecto"

- `fullbright` controla gran parte del resultado final
- `light_percent` puede limitar el brillo (ej.: 50)
- Los campos de objeto `emissive_*` en las definiciones se ignoran (prefiera `fullbright` / `light_percent` en JSON para reducir el ruido)