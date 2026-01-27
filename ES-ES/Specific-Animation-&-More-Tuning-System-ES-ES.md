<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Mod-Debug-Position-ES-ES">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Model-Parts-Guide-ES-ES">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Sistema de Animaciones Personalizadas

Esta página muestra cómo agregar o reemplazar animaciones en un paquete de recursos y cómo llamarlas desde `customAnimation` en el JSON de compatibilidad.

## Archivos de animación
Punchy carga estos archivos.

Animaciones en primera persona
* Archivo base `assets/punchy/animations/player.animation.json`
* Archivos del paquete `assets/minecraft/punchy/animations/*.animation.json`

Reglas de fusión (Merge)
Punchy carga el archivo base primero. Luego carga todos los archivos del paquete y los fusiona por nombre de clip. Si un archivo posterior tiene el mismo nombre de clip, reemplaza al anterior.

Recarga con `F3 + T` después de los cambios.

## Uso del bbmodel de Punchy
Este es el flujo de trabajo simplificado para utilizar los recursos de animación del mod.

![Desktop2026-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/924318dd-9df9-4045-83fd-8c8ca31679f0)

Notas del bbmodel
* `right_arm` y `left_arm` son los huesos principales que controlan los brazos del jugador en el juego y ejecutan las animaciones.
* Dentro de ellos, `itemgrip_right` e `itemgrip_left` se utilizan para acoplar objetos y animarlos.
* Estos huesos envían datos de posición, rotación y escala a las mallas de los brazos y de los objetos.
* Los cubos 3D en el bbmodel son solo guías visuales y no se utilizan en el juego.

### 📥 Descargar Archivos
[**Haz clic aquí para descargar el paquete de animación (.zip)**](https://github.com/punchy-mod/punchy-wiki/releases/download/Release/Punchy.Custom.Animation.Files.zip)

**Archivos incluidos en el paquete:**
* `player.animation.json`
* `punchy-player.geo.bbmodel`

> ⚠️⚠️ **El uso del espacio Global registra la animación en coordenadas mundiales. En el juego, Punchy aplica transformaciones de huesos en el espacio local y también aplica las transformaciones de los padres (brazo, cámara, etc.). Eso significa que una animación Global recibe sus transformaciones dos veces: una de los valores globales registrados y otra de la jerarquía de los padres. El resultado son desfases y rotaciones que se ven deformados o "rotos" en el juego. Para las animaciones de Punchy, debes animar en espacio Local, de modo que las claves se almacenen en relación con el hueso padre, que es exactamente como el juego las evalúa.** ⚠️⚠️

---

### 🎥 Requerido: Plugin Cameras
<img width="259" height="115" alt="Cameras Plugin" src="https://github.com/user-attachments/assets/1fd87141-8d22-4b45-bbb3-2f21eb6ad337" />

Asegúrate de tener el **plugin Cameras** instalado antes de abrir el modelo para habilitar la cámara en primera persona.

[Plugin Cameras en GitHub](https://github.com/JannisX11/blockbench-plugins/tree/master/plugins/cameras.js)

---

### 🛠️ Pasos del flujo de trabajo
1. **Abre** el modelo bbmodel de Punchy en Blockbench.
2. **Edita o crea** tus animaciones.
3. **Exporta** a `.animation.json`.
4. **Coloca** el archivo en `assets/minecraft/punchy/animations/` dentro de tu paquete.
5. **Llama** al nombre del clip en `customAnimation`.
6. **Recarga** con `F3 + T`.

Notas
* Mantén los mismos nombres de huesos.
* Si un nombre de clip ya existe, tu archivo lo reemplaza.

## Entradas de customAnimation
Puedes usar `customAnimation` dentro de `item`, `itemSpecific` o `emptyHand`.
El campo `type` no distingue mayúsculas y minúsculas e ignora espacios, guiones y guiones bajos.

Tipos soportados
* `attack` usa orden de combo `var_1`, `var_2`, `var_3`
  * Opcional `critical_hit` para golpes críticos
* `mining` usa `name` o `var_1`
* `useItem` usa `name` o `var_1`
* `hand_in` y `hand_out` se reproducen al cambiar de ítem
* `falling_on_ground` se repite mientras cae al suelo
* `falling_on_water` se repite mientras cae al agua, vuelve a ground si no existe
* `inspect` se reproduce con la tecla de inspección
* `triggerable` se reproduce con una tecla personalizada
* `idle` es para modelos de ítems animados

Ejemplo
```json
{
  "itemSpecific": {
    "minecraft:lantern": {
      "customAnimation": [
        { "type": "attack", "var_1": "lantern_attack_1", "var_2": "lantern_attack_2", "critical_hit": "lantern_attack_crit" },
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

Notas importantes
* `useItem` es el único tipo de uso válido. `use` se ignora.
* `loop_speed_max` y `loop_speed_ramp` funcionan solo en clips en bucle (looping).
* Si el clip no existe, Punchy usa su lógica predeterminada.
* Solo se usa la primera entrada de cada tipo, excepto `triggerable` que coincide por tecla.

## Sufijos izquierdo y derecho
Si agregas `_left` o `_right`, Punchy usa la mano que activó la acción.
Si no agregas sufijos, usa `name` tal cual.
Si el clip elegido tiene `dual_handed`, se reproduce con ambas manos.

## Teclas activables (Triggerable keys)
Ejemplos de teclas válidas
* `G`, `H`, `1`, `0`
* `F1` a `F25`
* `INSERT`, `HOME`, `PAGEUP`, `PAGEDOWN`, `END`
* `NUMPAD5`, `KP5`, `KEY.KEYPAD.5`

Si existen múltiples entradas activables, Punchy usa la primera que coincida con la tecla.

## Mantener en el último fotograma
Puedes establecer `loop` en `hold_on_last_frame` para congelar en la última pose.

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
Puedes usar una cadena, una matriz o un objeto. Usa punto y coma para separar múltiples efectos en una cadena.

Efectos comunes
* `dual_handed`
* `disable_tuning`
* `disable_arm_tuning`
* `start_mesh_animation`, `loadstart`, `load_start`
* `left_switch_item_<id>` y `right_switch_item_<id>`
* `hide_left_switch_item` y `hide_right_switch_item`
* `hide_item`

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

## Efectos de sonido
Puedes agregar `sound_effects` en el JSON de animación.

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

Reglas de sonido
* Punchy lee `assets/punchy/sounds/animationssounds/<name>.ogg`.
* Si agregas nuevos nombres de sonido, incluye `assets/punchy/sounds.json`.
