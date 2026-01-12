[🇺🇸 English](Specific-Animation-&-More-Tuning-System-EN-US.md) | [🇧🇷 Português](Specific-Animation-&-More-Tuning-System-PT-BR.md) | [🇪🇸 Español](Specific-Animation-&-More-Tuning-System-ES-ES.md)

# Sistema de Animaciones Personalizadas y Ajustes

Esta página explica cómo agregar o sobrescribir animaciones mediante un paquete de recursos y cómo apuntar a ellas usando `customAnimation`.

## Dónde colocar los archivos de animación

Punchy carga animaciones desde estas carpetas.

Animaciones en primera persona:
* Archivo base del mod: `assets/punchy/animations/player.animation.json`
* Sobrescrituras y adiciones en el paquete de recursos: `assets/minecraft/punchy/animations/*.animation.json`

## Reglas de fusión

Punchy siempre carga primero los archivos base. Después carga todos los demás archivos de animación JSON que encuentra y los fusiona por nombre de clip. Si un archivo posterior define un clip con el mismo nombre, ese clip reemplaza al anterior.
Esto significa que puedes enviar archivos pequeños que solo contengan los clips que deseas sobrescribir.

Recarga con `F3 + T` después de editar.

## Entradas de CustomAnimation

Puedes definir `customAnimation` dentro de `item` o `itemSpecific`. El sistema no distingue entre mayúsculas y minúsculas e ignora espacios, guiones y guiones bajos en el campo `type`.

Tipos soportados y comportamiento:
* `attack`: usa una lista de combos en orden `var_1`, `var_2`, `var_3`
* `mining`: usa un único clip desde `name` o `var_1`
* `useItem`: usa un único clip desde `name` o `var_1`
* `hand_in`: usa un único clip al cambiar al ítem
* `hand_out`: usa un único clip al cambiar a otro ítem
* `falling_on_ground`: se reproduce en bucle mientras cae hacia el suelo
* `falling_on_water`: se reproduce en bucle mientras cae hacia el agua, si falta usa `falling_on_ground`
* `inspect`: se reproduce con la tecla de inspección
* `triggerable`: se reproduce con una tecla personalizada
* `idle`: se usa solo para modelos de ítems animados

Ejemplo con múltiples tipos:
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
* `useItem` es el único tipo válido para uso. El antiguo nombre `use` es ignorado.
* Si el nombre del clip no existe, Punchy vuelve a su lógica predeterminada.
* Solo se usa la primera entrada para un tipo, excepto `triggerable` que selecciona por tecla.

## Teclas activables (Triggerable keys)

`triggerable` soporta un campo `key`. El resolutor acepta muchos formatos y normaliza la entrada eliminando espacios, guiones y guiones bajos.

Ejemplos que funcionan:
* `G`, `H`, `1`, `0`
* `F1` a `F25`
* `INSERT`, `HOME`, `PAGEUP`, `PAGEDOWN`, `END`
* `NUMPAD5`, `KP5`, `KEY.KEYPAD.5`

Si existen múltiples entradas `triggerable`, Punchy selecciona la primera entrada con una tecla coincidente. Si no se define ninguna tecla, se usa la primera entrada.

## Mantener en el último frame (Hold on last frame)

Las animaciones pueden marcar el campo `loop` como `hold_on_last_frame` para congelarse en la pose final. Esto es útil para acciones de mantener como cubrirse con escudo o uso sostenido.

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

## Efectos y disparadores de línea de tiempo

Punchy lee efectos desde `effects`, `effect`, `events`, `event`, y también desde entradas de `timeline`. Puedes colocar una cadena única, un arreglo o un objeto. Múltiples efectos pueden separarse por punto y coma en una sola cadena.

Nombres de efectos incorporados útiles:
* `dual_handed`: permite que ambas manos se animen
* `disable_tuning`: deshabilita el ajuste del ítem durante el clip
* `disable_arm_tuning`: deshabilita el ajuste del brazo durante el clip
* `start_mesh_animation`, `loadstart`, `load_start`: permiten lógica de supresión de animación de uso
* `left_switch_item_<id>` y `right_switch_item_<id>`: cambian el ítem renderizado durante el clip
* `hide_left_switch_item` y `hide_right_switch_item`: ocultan un ítem del brazo
* `hide_item`: oculta la mano secundaria durante clips a dos manos

Ejemplo de línea de tiempo:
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

## Efectos de sonido

Puedes reproducir sonidos desde el JSON de animación con `sound_effects`.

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
* Punchy busca en `assets/punchy/sounds/animationssounds/<nombre>.ogg`.
* Si agregas nuevos nombres de sonido, incluye `assets/punchy/sounds.json` en tu paquete para que Minecraft conozca el evento de sonido.
