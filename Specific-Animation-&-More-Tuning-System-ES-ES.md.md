# Custom Animation and Tuning System (ES)

Esta pagina explica como agregar o sobrescribir animaciones con un resource pack y como apuntarlas desde entradas `customAnimation` en JSON de compatibilidad.

## Animation file locations
Punchy carga animaciones desde estas carpetas.

Animaciones en primera persona:
* Archivo base del mod `assets/punchy/animations/player.animation.json`
* Overrides y nuevas animaciones en el pack `assets/minecraft/punchy/animations/*.animation.json`

### Reglas de merge
Punchy siempre carga primero los archivos base. Despues carga todos los demas archivos de animacion y hace merge por nombre de clip. Si un archivo posterior define un clip con el mismo nombre, reemplaza al anterior. Asi puedes enviar archivos pequenos con solo los clips que quieres cambiar.

Recarga con `F3 + T` despues de editar.

## Entradas de customAnimation
Puedes definir `customAnimation` dentro de `item` o `itemSpecific`. El sistema no distingue mayusculas y ignora espacios, guiones y guiones bajos en el campo `type`.

Tipos soportados y comportamiento:
* `attack` usa un combo en orden `var_1`, `var_2`, `var_3`
* `mining` usa un solo clip por `name` o `var_1`
* `useItem` usa un solo clip por `name` o `var_1`
* `hand_in` suena al cambiar al item
* `hand_out` suena al cambiar fuera del item
* `falling_on_ground` reproduce en loop al caer hacia el suelo
* `falling_on_water` reproduce en loop al caer hacia el agua, si no existe usa `falling_on_ground`
* `inspect` reproduce con la tecla de inspeccion
* `triggerable` reproduce con una tecla definida
* `idle` se usa solo para modelos de item animados

Ejemplo con varios tipos:
```json
{
  "itemSpecific": {
    "minecraft:lantern": {
      "customAnimation": [
        { "type": "attack", "var_1": "lantern_attack_1", "var_2": "lantern_attack_2" },
        { "type": "mining", "name": "lantern_mining" },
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

Detalles importantes:
* `useItem` es el unico tipo valido para uso. El antiguo `use` se ignora.
* Si el nombre del clip no existe, Punchy aplica su logica por defecto.
* Solo se usa la primera entrada de cada tipo, excepto `triggerable` que elige por la tecla.

## Dual handed por mano (sufijos) o sin diferenciar la mano
Esta regla aplica a cualquier tipo (attack, mining, useItem, hand_in/out, falling_*, inspect, triggerable, etc).

Como funciona:
* Si existe `name_left` o `name_right`, Punchy ignora `name` y elige la animacion por la mano que disparo.
* Si no existe ningun sufijo, Punchy usa `name` tal cual.
* Si el clip elegido tiene el efecto `dual_handed`, se reproduce con ambas manos sin importar cual mano disparo.

Ejemplos:
* `mining_use_foward_left`/`mining_use_foward_right` reemplazan `mining_use_foward`.
* Solo `use_crossbow` + `dual_handed` = misma animacion para cualquier mano.

## Teclas para triggerable
`triggerable` acepta el campo `key`. El resolvedor acepta varios formatos y normaliza quitando espacios, guiones y guiones bajos.

Ejemplos validos:
* `G`, `H`, `1`, `0`
* `F1` a `F25`
* `INSERT`, `HOME`, `PAGEUP`, `PAGEDOWN`, `END`
* `NUMPAD5`, `KP5`, `KEY.KEYPAD.5`

Si hay varias entradas triggerable, Punchy usa la primera que coincide con la tecla. Si no hay `key`, usa la primera entrada.

## Hold on last frame
Las animaciones pueden usar `loop` con el valor `hold_on_last_frame` para congelar en el ultimo frame. Esto es util para acciones de mantener, como el escudo.

Ejemplo:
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

## Effects and timeline triggers
Punchy lee efectos desde `effects`, `effect`, `events`, `event` y tambien desde `timeline`. Puedes usar string unico, array u objeto. Varios efectos pueden separarse por punto y coma en un string.

Efectos utiles:
* `dual_handed` permite animar las dos manos
* `disable_tuning` desactiva el tuning del item durante el clip
* `disable_arm_tuning` desactiva el tuning del brazo durante el clip
* `start_mesh_animation`, `loadstart`, `load_start` ayudan en el control de la animacion de uso
* `left_switch_item_<id>` y `right_switch_item_<id>` cambian el item renderizado
* `hide_left_switch_item` y `hide_right_switch_item` esconden el item
* `hide_item` esconde la off hand durante clips dual handed

Ejemplo de timeline:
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

## Sound effects
Puedes reproducir sonidos con `sound_effects`.

Ejemplo:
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

Reglas de sonido:
* Punchy busca en `assets/punchy/sounds/animationssounds/<name>.ogg`.
* Si agregas nuevos nombres, incluye `assets/punchy/sounds.json` en tu pack para registrar el evento.