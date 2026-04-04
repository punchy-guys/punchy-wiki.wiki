<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Bucket-Creatures-Physics-Wiki-Model-Parts-ES-ES">⬅️</a></td>
<td align="center"><a href="Model-Parts-Particle-System-ES-ES">➡️</a></td>
</tr>
</table>
</div>

Guía detallada para la API de piezas de modelo de Punchy (elementos tipo Bedrock), centrada en:

- `definitions` (JSON principal)
- `geo` (modelo de lecho de roca)
- `animations` (clips de lecho de roca)
- `modelPartsAnimation` (selección de clip por estado/activador)
- texturas por hueso / animación de texturas
- Emisivo por hueso
- ganchos de física / huesos especiales
- partículas declaradas en `definition` (JSON)
- integración con `compat`

Este documento describe la API de creación JSON pública (código bajo) para piezas de modelo/elementos Bedrock.
El enfoque aquí es la configuración del paquete de recursos (accesorios, formatos, ejemplos y comportamiento esperado), centrado en el comportamiento de la API pública y la creación de JSON.
Es más fácil pensar en Model Parts como una API JSON de código bajo de 4 capas:

1. `definition` elige elementos, geografía, textura, animaciones y comportamiento.
2. `geo` define huesos/cubos (modelo Bedrock)
3. `animations` define clips (rotación/posición/escala)
4. `modelPartsAnimation` decide qué clip debe reproducirse en cada estado (inactivo, en uso, minero, cayendo, etc.)

En la práctica, el sistema se aplica:

- transformación de visualización
- animación ósea
- texturas por hueso
- Emisivo por hueso
- retroalimentación física (axolotl/puffer)
- partículas de `definition`

## Donde el mod busca archivos

El sistema carga `definitions` desde cualquier espacio de nombres, siempre que la ruta sea:

-`punchy/model_parts_items/definitions/*.json`

Ejemplo de paquete de recursos común:

-`assets/minecraft/punchy/model_parts_items/definitions/bucket_milk.json`

`geo` y `animations` están referenciados por `Identifier` dentro de `definition`.

## Descripción general de uso

En uso normal, el caudal es:

Primero, el paquete de recursos proporciona `definition`, `geo` y `animations`.
2. `definition` hace referencia a los archivos y configura el comportamiento
3. `modelPartsAnimation` selecciona clips por estado/activador
4. el sistema aplica animaciones, texturas, emisivas y partículas de la configuración.

## Estructura de carpetas recomendada (paquete de recursos)

```txt
assets/<namespace>/punchy/model_parts_items/
  definitions/
    my_item.json
  geo/
    my_item.geo.json
  animations/
    my_item.animation.json
  textures/
    base.png
    water.png
    glow.png
```

## `definition` (JSON principal)

`definition` es el archivo principal de la API de piezas del modelo.

### Campos obligatorios (en la práctica)

Para que `definition` sea válido, la API requiere:

- `items` (o `item`)
-`geo`
-`texture`

Si falta alguno de estos, se descarta `definition`.

### Campos de nivel superior admitidos (1.21.11)

## Identificación y coincidencia de artículos

- `items`: conjunto de elementos/etiquetas
- `item`: cadena única (alias simple)
- `customName`: coincidencia exacta de nombre personalizado (no distingue entre mayúsculas y minúsculas)
- `name`: alias de `customName`

## Referencias del archivo principal

- `geo`: `.geo.json` archivo `Identifier`
- `texture`: textura base (normalizada automáticamente)
- `animations`: matriz de archivos `.animation.json`
- `animation`: cadena única (alias)

## Animación de piezas de modelo (selección de clip)

- `modelPartsAnimation`: matriz de entradas (`CustomAnimationEntry`)

## Visualización/renderizado/comportamiento

- `display`: transformaciones por mano (teclas similares a visualización de elementos)
- `physicsFeedback`: retroalimentación física (ajolote)
- `fallingFeedBack`: alias heredado (se admite error tipográfico)
- `fallingFeedback`: alias heredado
-`disable_sprint_lateral_tilt`
-`keep_arm_tuning`
-`keep_trigger_arm_tuning`
-`keep_arm_tuning_l`
-`keep_arm_tuning_r`

Prioridad de mantener el ajuste del brazo:

- `keep_arm_tuning_l` controla solo el brazo izquierdo
- `keep_arm_tuning_r` controla solo el brazo derecho
- `keep_trigger_arm_tuning` sigue sintonizando solo el brazo que activó la animación.
- `keep_arm_tuning` funciona como respaldo general cuando los campos específicos del lado no están configurados

## Textura por hueso y emisivo.

-`bone_textures`
-`texture_anim`
-`bone_texture_anim`
-`bone_emission`
-`bone_mirror`

## Controles especiales de huesos/tuberías

-`disable_physics_bones`
- `disable_pendulum_bones` (alias)
-`camera_transparent_bones`
- `inside_visible_bones` (alias)

## Partículas en definición (JSON)

-`particle`
-`particles`
-`particle_effects`
-`particle_emission`
-`particleEmission`

## Ejemplo de definición mínima

```json
{
  "items": ["minecraft:water_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_water.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## Coincidencia de elementos (`items` / `item`)

Un `definition` puede ser aplicado por:

- ID de artículo directo: `"minecraft:water_bucket"`
- etiqueta: `"#c:bucket"` (o cualquier etiqueta válida)

Ejemplo:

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

### Cómo funciona el emparejamiento (detalle importante)

- si algún `definition` para ese elemento tiene `customName`, el sistema prioriza las definiciones con nombre
- si existen definiciones con nombre para el elemento y ninguna coincide con el nombre personalizado actual, es posible que se bloquee la representación (incluso si existe una definición genérica)

Esto es útil para:

- variantes de nombre personalizado
- máscaras especiales sin CMD

## `customName` / `name`

Reglas de comparación:

- utiliza el artículo `CUSTOM_NAME`
- comparación que no distingue entre mayúsculas y minúsculas
- adornos que rodean los espacios en blanco

Ejemplo:

```json
{
  "items": ["minecraft:bucket"],
  "customName": "Bucket of Stars",
  "geo": "minecraft:meupack/punchy/model_parts_items/geo/bucket_stars.geo.json",
  "texture": "minecraft:meupack/punchy/model_parts_items/textures/bucket_stars"
}
```

## `texture` (textura base) y normalización

La API normaliza `texture` automáticamente:

- si comienza con `punchy/model_parts_items/textures/`, solo garantiza `.png`
- de lo contrario, antepone `textures/` y garantiza `.png`

Equivalente en la práctica:

-`minecraft:punchy/model_parts_items/textures/baldes`
-`minecraft:punchy/model_parts_items/textures/baldes.png`

## `animations` / `animation`

Aceptado:

- `animations`: matriz de archivos `.animation.json`
- `animation`: cadena única

Los clips cargados se registran con 2 teclas:

- `name` (ej.: `idle_axo`)
- `namespace:name` (ej.: `minecraft:idle_axo`)

Esto permite que `modelPartsAnimation` haga referencia a clips con o sin espacio de nombres.

## `display` (transformación de visualización por mano)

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

### Claves aceptadas por la API

Para cada mano, la definición intenta:

- `thirdperson_righthand` (respaldo a `firstperson_righthand`)
- `thirdperson_lefthand` (respaldo a `firstperson_lefthand`)

Nota:

- lo que realmente le importa al renderizador de piezas del modelo es `definition.display`
- Este sistema no utiliza `item_display_transforms` dentro de `.geo.json` (común en las exportaciones de Bedrock)

Si `display` no está definido:

- el renderizador recurre a la transformación de elemento básico (`FIRST_PERSON_LEFT/RIGHT_HAND`)

## `modelPartsAnimation` (selección de clip por estado)

Este es el núcleo de la API de animación de Model Parts.

Cada entrada `modelPartsAnimation` utiliza la misma estructura `CustomAnimationEntry` (del sistema de animación personalizado), que incluye:

-`type`
- `name` / `animation` / `var_1` (nombre del clip)
-`keep_looping`
-`skip_blend_in`
-`skip_blend_out`
-`loop_speed_max`
-`loop_speed_ramp`
-`isJavaBlock`
-`disable_swim_animation`
-`disable_walk_on_water_animation`
-`disable_rain_dry_out`
- `disable_physics_bones` / `disable_pendulum_bones`
- activadores mundiales (`in_water`, `inside_water`, `block_detection`, `weather_detection`, `time_detection`, `biome_detection`)
- filtro local `items` por entrada

### Ejemplo real (cubos refinados - simplificado)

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

### Cómo se resuelve el nombre del clip (orden)

Para cada entrada:

1.`animation`
2.`name`
3. `var_1`

Entonces el sistema intenta:

1. `clipName_<left|right>` (ej.: `idle_axo_left`)
2. `clipName`

### Valores `type` comunes utilizados por el sistema

Tipos utilizados naturalmente por las máquinas/sistemas de estado:

-`idle`
-`useItem`
-`useDrink`
-`useEat`
-`mining`
-`falling`
-`hand_in`
-`hand_out`

Notas:

- `type` está normalizado (minúsculas + elimina `_`, `-`, espacios)
- `in_water` se trata como una variante `idle` (comportamiento de compatibilidad)

Ejemplos equivalentes:

-`"useDrink"`
-`"use_drink"`
-`"use-drink"`

### `keep_looping` (introducción + bucle)

Patrón útil para animaciones de 2 fases:

- El clip `name` se reproduce una vez (introducción)
- cuando termina, el sistema cambia al clip en bucle `keep_looping`

Ejemplo:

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

detalle del sistema:

- `keep_looping` utiliza una pequeña ventana de gracia de activación (`KEEP_LOOP_FALSE_GRACE_TICKS`) para evitar el parpadeo

### Mezclar banderas

- `skip_blend_in`: mezcla de cortes/ceros
- `skip_blend_out`: mezcla de cortes/ceros

Uso común:

- reacciones instantáneas (`falling`, `useDrink`)
- evitar imágenes fantasma entre clips muy diferentes

## Disparadores mundiales en `modelPartsAnimation`

Las entradas `modelPartsAnimation` admiten activadores mundiales (la misma forma que las animaciones personalizadas).

### 1) Agua

- `in_water`: contacto con el agua (verificación sólida; muestras alrededor del jugador)
- `inside_water`: ojos en el agua (con gracia hace tictac cuando `true`)

Ejemplo:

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

-`raining`
-`thundering`
-`clear`

Ejemplo:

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

detalle del sistema:

- `raining=true` usa tics de gracia para reducir el parpadeo cuando la lluvia se detiene o alterna

### 3) Hora (`time_detection`)

Campos:

-`min`
-`max`
-`range` (`[min, max]`)

Admite rangos que cruzan la medianoche.

Ejemplo:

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

### 4) Bloquear (`block_detection`)

Campos:

- `block` (cadena única)
- `blocks` (lista)
-`radius`
-`offsetX`
-`offsetY`
-`offsetZ`

Acepta identificadores y etiquetas de artículos (`#tag`).

Ejemplo:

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

- `biome` (cadena única)
- `biomes` (lista)
-`radius`
-`offsetX`
-`offsetY`
-`offsetZ`

Acepta identificadores y etiquetas de bioma (`#tag`).

Ejemplo (similar a Refined Buckets):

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

### Prioridad entre entradas

Cuando coinciden varias entradas del mismo `type`:

- el sistema prioriza el que tiene mayor especificidad de activación mundial
- la especificidad cuenta cuántos de estos campos existen:
-`in_water`
-`inside_water`
-`block_detection`
-`weather_detection`
-`time_detection`
-`biome_detection`

Si está empatado, el orden de la matriz puede afectar cuál se comporta como respaldo.

## `geo` (geometría de Bedrock): soporte real en 1.21.11

El sistema admite un subconjunto práctico de la geometría Bedrock.

### Estructura esperada

- root con `minecraft:geometry` (matriz)
- sólo se utiliza el primer elemento
- debe tener `bones`

### Dimensiones de textura

Leer de:

1.`description.texture_width` / `description.texture_height`
2. respaldo heredado: raíz `texture_width` / `texture_height`

### Compatible `bones`

Campos óseos usados:

-`name`
-`parent`
-`pivot`
-`rotation`
-`cubes`

### Compatible `cubes`

Campos de cubo usados:

-`origin`
-`size`
-`inflate`
-`mirror`
- `pivot` (pivote por cubo)
- `rotation` (rotación por cubo)
-`uv`

### UV compatible (2 formatos)

1. UV simple (Bedrock clásico):

```json
"uv": [0, 0]
```

2. UV por cara:

```json
"uv": {
  "north": { "uv": [0, 0], "uv_size": [4, 4] },
  "south": { "uv": [4, 0], "uv_size": [4, 4] },
  "up":    { "uv": [0, 4], "uv_size": [4, 4], "uv_rotation": 90 }
}
```

En UV por cara, el sistema utiliza:

-`uv`
-`uv_size`
- `uv_rotation` (o alias `rotation`)

### Bedrock -> Notas de compatibilidad de Punchy

el sistema convierte/refleja coordenadas/rotaciones al espacio del sistema:

- La posición X se refleja
- Las rotaciones X e Y se reflejan (durante la importación geográfica/animación)

Resumen práctico:

- Los archivos exportados por Bedrock normalmente funcionan.
- pero el ajuste fino aún puede requerir pruebas debido al comportamiento de espejo/mano izquierda

### Lo que normalmente se ignora/no se utiliza

Campos de archivos comunes de Bedrock que este sistema no utiliza directamente:

- `item_display_transforms` dentro de `.geo.json`
- metadatos del editor
- Funciones de Bedrock más avanzadas fuera de `bones/cubes/uv`

Utilice `definition.display` para transformaciones de visualización de elementos.

## `animations` (`*.animation.json`) - soporte real en 1.21.11

El sistema de animación acepta el formato estilo Bedrock con algunas adaptaciones.

### Estructura esperada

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

### Campos de nivel de clip admitidos

-`animation_length`
-`loop`

`loop` acepta:

- booleano (`true` / `false`)
- cadena (`"true"`, `"false"`)
- cadena especial: `"hold_on_last_frame"`

Cuando `loop = "hold_on_last_frame"` :

- el clip no se repite
- se mantiene en el último cuadro

### Pistas óseas soportadas

En `animations.<clip>.bones.<bone>`:

-`rotation`
-`position`
-`scale`

Cada uno puede ser:

1. matriz fija (se aplica en `0.0`)
2. objeto de fotograma clave con claves de tiempo (`"0.0"`, `"0.5"`, etc.)

### Valores de fotogramas clave admitidos

El sistema acepta:

- matriz simple: `[x, y, z]`
- objeto con `post`
- objeto con `vector`
- objeto con `pre`

Ejemplo (funciona):

```json
"position": {
  "0.0": { "post": [0, 0, 0], "lerp_mode": "catmullrom" },
  "0.5": { "post": [0, 1, 0], "lerp_mode": "catmullrom" }
}
```

### Limitación importante: `lerp_mode`

sistema:

- acepta el objeto
- pero actualmente ignora `lerp_mode`
- y crea fotogramas clave con interpolación `"linear"`

Si exporta `catmullrom`, acepta, pero el sistema no usa esa curva en `1.21.11`.

### Expresiones en animaciones (cadenas)

Los componentes `position` / `rotation` / `scale` pueden ser:

- numero
- cadena numérica (`"1.25"`)
- expresión compilable por `AnimationExpression`

Ejemplo (dependiendo de su caso de uso):

```json
"rotation": {
  "0.0": ["0", "0", "0"],
  "0.5": ["query.anim_time * 10", 0, 0]
}
```

Notas:

- si la cadena no se compila como expresión, el sistema intenta la aceptación numérica
- si ambos fallan, vuelve a `0`

## Línea de tiempo en archivos de animación (efectos)

El sistema todavía acepta `timeline` y recopila efectos de cadena por tiempo.

Nota de versión para `1.21.11`:

- las partículas de la línea de tiempo de `.animation` están deshabilitadas
- JSON `on_animation` en la definición de partículas es la fuente principal

Resumen práctico:

- `timeline` puede existir en el archivo
- pero para partículas, prefiera `particles` en `definition` + `on_animation`

## `bone_textures` (textura por hueso)

Le permite intercambiar texturas por hueso sin reemplazar toda la textura base.

### Formatos aceptados

### 1) Objeto (mapa)

```json
{
  "bone_textures": {
    "water": "minecraft:punchy/model_parts_items/textures/water",
    "fish": "minecraft:punchy/model_parts_items/textures/axos"
  }
}
```

### 2) Matriz (se usa mucho en los ejemplos)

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

### Cómo se resuelve en el renderizador

- cada hueso utiliza su textura mapeada (si está definida)
- de lo contrario hereda/recurre a través de la jerarquía a la textura base
- El renderizador resuelve la textura por hueso considerando la jerarquía.

## `texture_anim` y `bone_texture_anim` (animación de textura de tira vertical)

Estos campos animan texturas por fotograma (ej.: agua, lava).

### `texture_anim` (predeterminado global)

Se aplica por defecto para huesos/texturas (cuando sea válido):

-`frames`
-`frametime`
-`frame_height`

### `bone_texture_anim` (anulación por hueso)

Mismo formato, pero por hueso:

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

### Reglas importantes del sistema

Para que la animación funcione, el renderizador valida:

-`frames > 1`
-`frametime > 0`
- tamaño de textura real cargado
-`texturePixelHeight == frame_height * frames`

Si la altura no coincide, se ignora la animación de la textura.

Esto evita la animación UV rota.

## `bone_emission` (emisivo por hueso)

Controla el brillo/emisivo por hueso (separado de las partículas).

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

### Teclas especiales

- `strength` (alias: `intensity`, `brightness`) -> escala global `0..100`
- `blur` -> desenfoque emisivo
- `clamp` -> abrazadera de capa de renderizado emisivo

### Llaves de hueso

Cualquier otra clave numérica se trata como una intensidad ósea:

-`0..100`

Comportamiento:

- `1..15`: brillo base
- `> 15`: brillo adicional

## `bone_mirror` (anulación de duplicación de importación de animación)

El importador ya aplica Bedrock -> duplicación del sistema.

`bone_mirror` existe para solucionar casos en los que un hueso específico debe conservar/eliminar parte de ese reflejo.

### Formatos aceptados

### 1) booleano simple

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

- `false` en `position` / `rotation` hace que el sistema "deseche" parte de la duplicación aplicada durante la importación
- se trata de una herramienta de ajuste; Úselo solo cuando un hueso se refleje incorrectamente

## `disable_physics_bones` / `disable_pendulum_bones`

Lista de huesos que no deberían recibir alguna influencia física del elemento (péndulo/delta física).

Se puede definir:

- en `definition` (global para el artículo)
- en la entrada activa `modelPartsAnimation` (dinámica por estado)

Ejemplo:

```json
{
  "disable_pendulum_bones": ["fish"]
}
```

detalle del sistema:

- La entrada activa `modelPartsAnimation` puede anular este comportamiento a través de `disable_physics_bones`

## `camera_transparent_bones` / `inside_visible_bones`

Lista de huesos renderizados con un comportamiento especial de transparencia/visibilidad cuando la cámara ingresa al modelo.

Ejemplo:

```json
{
  "camera_transparent_bones": ["inside", "water"]
}
```

detalle del sistema:

- se considera la jerarquía (si aparece un antepasado, los descendientes pueden heredar el comportamiento)

## `physicsFeedback` (y alias)

Campos aceptados:

-`physicsFeedback`
- `fallingFeedBack` (error tipográfico heredado)
-`fallingFeedback`

En `1.21.11`:

- esta bandera se usa para habilitar la retroalimentación física en modelos similares a ajolote (`axolModel`)
- Puffer tiene su propia integración de estado/canalización dedicada en el renderizador.

Ejemplo real (`Refined Buckets`):

```json
{
  "items": ["minecraft:pufferfish_bucket"],
  "physicsFeedback": true,
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_puffer.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## Partículas en piezas del modelo `definition` (JSON) [recomendado]

Model Parts admite partículas declaradas directamente en `definition`, utilizando los mismos campos documentados en el documento de partículas.

Campos de partículas de nivel superior aceptados:

-`particle`
-`particles`
-`particle_effects`
-`particle_emission`
-`particleEmission`

### Recomendación actual (21.1.11)

Utilice partículas a través de `definition` + `on_animation` (JSON), porque:

- Las partículas de la línea de tiempo en `.animation` están deshabilitadas en el sistema actual

### Ejemplo: brillo de agua en el hueso `water`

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

### Ejemplo: explosión en el momento de la animación (`on_animation`)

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

### Ejemplo: partícula con disparador mundial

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

Nota:

- las partículas `triggers` son evaluadas por el sistema de partículas
- esto es independiente de los activadores `modelPartsAnimation`

## `compat` + Piezas del modelo (cómo funcionan juntas)

Las piezas del modelo no reemplazan a `compat`; se complementan.

Uso típico (como en `Refined Buckets`):

- `compat.json` maneja:
- transformaciones de objeto/brazo
- física (péndulo / física de criaturas)
- Arm CustomAnimation (no selección de clip de modelo Bedrock)

- `definition` maneja:
- geo/textura/animaciones para piezas del modelo
- `modelPartsAnimation` (clips de modelo)
- texturas por hueso / emisivas / partículas

### Regla práctica

Utilice `compat` para "cómo la mano sostiene el artículo".

Utilice `definition` para conocer "cómo se comporta el modelo de elemento 3D".

## Ejemplo completo (simplificado)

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

## Solución de problemas (piezas del modelo)

### "Nada se procesa"

Lista de verificación:

- `items` / `item` presente
- válido `geo`
- válido `texture`
- el archivo está bajo `assets/<ns>/punchy/model_parts_items/definitions/*.json`
- paquete recargado (`F3 + T`)

### "Aparece el modelo, pero no hay animación"

- `animations` apunta al archivo correcto
- el clip existe en el archivo de animación
- `modelPartsAnimation` tiene un sistema `type` que realmente usa (`idle`, `useItem`, `useDrink`, `mining`, `falling`, etc.)
- el nombre del clip existe en `name` / `animation` / `var_1`

### "La animación existe, pero el clip no se reproduce"

- para la mano izquierda, pruebe tanto el sufijo `_left` como el clip sin sufijo
- comprobar los activadores de entrada (`inside_water`, `weather_detection`, etc.)
- verifique el filtro local `items` dentro de la entrada (si se usa)

### "La textura animada no anima"

- marque `frames`, `frametime`, `frame_height`
- verifique la altura real de la textura: debe coincidir con `frame_height * frames`
- verifique que el hueso esté asignado en `bone_textures` / `bone_texture_anim`

### "La partícula cronometrada por animación no se activa"

- use `particles` en `definition`, no la línea de tiempo en `.animation` (las partículas de la línea de tiempo están deshabilitadas en `1.21.11`)
- verifique `on_animation.name` con el nombre real del clip
- marque `timecode`
- prueba sin disparador primero (`rate`) para validar el spawn/base

### "La transformación de visualización geográfica no se aplica"

- `item_display_transforms` en `.geo` es común en exportadores, pero este sistema usa `definition.display`
- si `display` está ausente, el renderizador usa una transformación básica

## Limitaciones y comportamiento importante (21.1.11)

- Las partículas de la línea de tiempo en `.animation` están deshabilitadas en el sistema actual.
- Se ignora `lerp_mode` en los fotogramas clave de Bedrock (el sistema utiliza lineal en los fotogramas clave importados).
- `definition.display` es la ruta oficial de visualización y transformación para el renderizador de piezas de modelo.
- El `definition` no válido (falta `items`, `geo` o `texture`) se descarta de forma silenciosa.
- Las claves desconocidas suelen ignorarse silenciosamente.
