<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Mod-Debug-Position-ES-ES">⬅️</a></td>
<td align="center"><a href="Punchy!-Model-Parts-Guide-ES-ES">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
## Archivos de animación
Punchy carga estos archivos.

animaciones en primera persona
* Archivo base `assets/punchy/animations/player.animation.json`
* Empaquetar archivos `assets/minecraft/punchy/animations/*.animation.json`

Fusionar reglas
Punchy carga primero el archivo base. Luego carga todos los archivos del paquete y los fusiona por nombre de clip. Si un archivo posterior tiene el mismo nombre de clip, reemplaza al anterior.

Vuelva a cargar con `F3 + T` después de los cambios.

## Usando el modelo bb Punchy
Este es el flujo simple. Obtendrá el bbmodel y la animación JSON predeterminada de Punchy.

Descargas
 ```
https://github.com/punchy-mod/punchy-wiki/blob/main/player.animation.json
https://github.com/punchy-mod/punchy-wiki/blob/main/punchy-player.geo.bbmodel
```

notas de bbmodel
* `right_arm` y `left_arm` son los huesos principales que controlan los brazos del jugador en el juego y ejecutan las animaciones.
* Dentro de ellos, `itemgrip_right` y `itemgrip_left` se utilizan para adjuntar elementos y animarlos.
* Estos huesos envían datos de posición, rotación y escala a las mallas del brazo y del elemento.
* Los cubos 3D en bbmodel son solo guías visuales y no se usan en el juego.

1. Abra el bbmodel Punchy en Blockbench.
2. Edita o crea tus animaciones.
3. Exportar a `.animation.json`.
4. Ponlo en `assets/minecraft/punchy/animations/` dentro de tu mochila.
5. Indique el nombre del clip en `customAnimation` o en `default_animations`.
6. Vuelva a cargar con `F3 + T`.

Notas
*Mantener los mismos nombres de huesos.
* Si ya existe un nombre de clip, su archivo lo reemplaza.

## entradas de animación personalizadas
Puedes usar `customAnimation` dentro de `item` , `itemSpecific` o `emptyHand` .
El campo `type` no distingue entre mayúsculas y minúsculas e ignora espacios, guiones y guiones bajos.

Tipos soportados
* `attack` usa el orden combinado `var_1`, `var_2`, `var_3`
  * Opcional `critical_hit` para golpes críticos
* `mining` usa `name` o `var_1` (versión antigua)
* `mining_v2` usa `start`, `looping` y `end` para las fases de animación
* `useItem` usa `name` o `var_1`
* `eating` usa `start`, `looping` y `end` (`skip_blend_in` opcional: verdadero/falso)
* `drinking` usa `start`, `looping` y `end` (`skip_blend_in` opcional: verdadero/falso)
* `spear_charge` usa `stage_1`, `stage_2` y `stage_3`
* `hand_in` y `hand_out` juegan en el intercambio de artículos
* `falling_on_ground` bucles mientras cae al suelo
* `falling_on_water` hace un bucle mientras cae al agua, vuelve a caer al suelo
* `inspect` se reproduce en la tecla de inspección
* `triggerable` se reproduce en una clave personalizada
* `idle` es para modelos de elementos animados

Ejemplo
 ```json
{
  "itemSpecific": {
    "minecraft:lantern": {
      "customAnimation": [
        { "type": "attack", "var_1": "lantern_attack_1", "var_2": "lantern_attack_2", "critical_hit": "lantern_attack_crit" },
        { "type": "mining_v2", "start": "lantern_mine_start", "looping": "lantern_mine_loop", "end": "lantern_mine_end" },
        { "type": "useItem", "name": "lantern_use" },
        { "type": "hand_in", "name": "lantern_hand_in" },
        { "type": "hand_out", "name": "lantern_hand_out" },
        { "type": "falling_on_ground", "name": "lantern_fall_ground" },
        { "type": "falling_on_water", "name": "lantern_fall_water" },
        { "type": "inspect", "name": "lantern_inspect" },
        { "type": "triggerable", "name": "lantern_trigger", "key": "G" }
      ]
    }
  }
}
```

Notas importantes
* `useItem` es el único tipo de uso válido.  `use` se ignora.
* `loop_speed_max` y `loop_speed_ramp` funcionan solo en clips en bucle.
* Si el clip no existe, Punchy usa su lógica predeterminada.
* Sólo se utiliza la primera entrada de cada tipo, excepto `triggerable` que coincide por clave.
* Para la orientación de elementos renombrados en `itemSpecific`, utilice `renamed` y un sufijo de clave único como `minecraft:totem_of_undying#patrick`.

## Animaciones predeterminadas (default_animations)
Puede definir animaciones globales predeterminadas para el reproductor directamente en JSON, sin especificar elemento por elemento. Esto se coloca en la raíz del archivo de compatibilidad:

```json
{
  "default_animations": [
    {
      "type": "mining_v2",
      "start": "new_punch_start",
      "looping": "new_punch_loop",
      "end": "new_punch_end"
    },
    {
      "type": "attack",
      "var_1": "new_punch_attack"
    },
    {
      "type": "eating",
      "skip_blend_in": true,
      "start": "eat_start",
      "looping": "eat_loop",
      "end": "eat_end"
    },
    {
      "type": "drinking",
      "skip_blend_in": true,
      "start": "drink_start",
      "looping": "drink_loop",
      "end": "drink_end"
    }
  ]
}
```

## Sufijos izquierdo y derecho
Si agrega `_left` o `_right`, Punchy usa la mano que desencadenó la acción.
Si no agrega sufijos, usa `name` tal como está.
Si el clip elegido tiene `dual_handed`, se reproduce con ambas manos.

## Teclas activables
Ejemplos de claves válidas
* `G`, `H`, `1`, `0`
*`F1` a `F25`
* `INSERT`, `HOME`, `PAGEUP`, `PAGEDOWN`, `END`
* `NUMPAD5`, `KP5`, `KEY.KEYPAD.5`

Si existen varias entradas activables, Punchy usa la primera que coincida con la clave.

## Espera el último fotograma
Puedes configurar `loop` a `hold_on_last_frame` para congelarse en la última pose.

Ejemplo
 ```json
{
  "animations": {
    "shield_hold": {
      "loop": "hold_on_last_frame",
      "bones": {}
    }
  }
}
```

## Efectos y línea de tiempo
Punchy lee efectos de `effects`, `effect`, `events`, `event` y `timeline`.
Puede utilizar una cadena, una matriz o un objeto. Utilice punto y coma para separar varios efectos en una cadena.

Efectos comunes
*`dual_handed`
* `sync_walk_arms` (úselo con `dual_handed` para mantener ambos brazos sincronizados durante la caminata, el sprint o el balanceo impulsado por la cámara, con movimientos más ligeros)
*`disable_tuning`
*`disable_arm_tuning`
* `start_mesh_animation`, `loadstart`, `load_start`
*`left_switch_item_<id>` y `right_switch_item_<id>`
*`hide_left_switch_item` y `hide_right_switch_item`
*`hide_item`

Ejemplo de línea de tiempo
 ```json
{
  "animations": {
    "swap_demo": {
      "timeline": {
        "0.2": "right_switch_item_minecraft:torch",
        "0.7": "hide_right_switch_item"
      }
    }
  }
}
```

Ejemplo de caminata sincronizada con dos manos
 ```json
{
  "animations": {
    "inspect_dual_demo": {
      "timeline": {
        "0.0": "dual_handed;sync_walk_arms;"
      }
    }
  }
}
```

## Efectos de sonido
Puedes agregar `sound_effects` en la animación JSON.

Ejemplo
 ```json
{
  "animations": {
    "charge": {
      "sound_effects": {
        "0.0": "load_bow",
        "0.6": { "effect": "pancada_chaves" }
      }
    }
  }
}
```

reglas sanas
* Punchy lee `assets/punchy/sounds/animationssounds/<name>.ogg`.
* Si agrega nuevos nombres de sonido, incluya `assets/punchy/sounds.json` .json `.son` .