<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Mod-Debug-Position-ES-ES">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
[🇺🇸 English](Punchy!-Resource-Pack-Compatibility-Guide-EN-US.md) | [🇧🇷 Português](Punchy!-Resource-Pack-Compatibility-Guide-PT-BR.md) | [🇪🇸 Español](Punchy!-Resource-Pack-Compatibility-Guide-ES-ES.md)

# Guía de Compatibilidad para Paquetes de Recursos de Punchy!

Cómo los creadores de paquetes de recursos pueden anular las transformaciones de ítems y brazos solo cuando Punchy está activo.

Punchy te permite enviar datos de ajuste (tuning) dentro de un paquete de recursos. Se carga y descarga automáticamente con el paquete, por lo que puedes arreglar ítems flotantes, brazos desalineados y casos especiales sin tocar la configuración del mod.

## Dónde colocar los archivos de compatibilidad

Dentro de tu paquete de recursos:
```
tu-paquete-de-recursos/
  pack.mcmeta
  assets/
    minecraft/
      punchy/
        compat/
          <cualquier_nombre>.json
```

Punchy carga todos los archivos JSON dentro de `assets/minecraft/punchy/compat/`.

## Orden de carga y capas

Punchy aplica los ajustes en este orden:
1. Valores predeterminados base del mod
2. Tu configuración local `config/punchy/punchy_tuning.json`
3. Todos los archivos de compatibilidad de los paquetes de recursos

Dentro de cada archivo, el orden de anulación es:
1. `globalItem` y `globalArm`
2. grupos de ítems
3. `itemSpecific`

Las capas posteriores anulan a las anteriores.

## Flujo de trabajo rápido con la herramienta de ajuste en el juego

No necesitas escribir JSON a mano.
1. Habilita el modo de depuración con `/punchy debugposition`.
2. Usa las combinaciones de teclas de ajuste para mover ítems y brazos en tiempo real.
3. Presiona `F6` para guardar.
4. Copia desde `config/punchy/creator_tuning_helper.json` a tu archivo de compatibilidad.

Importante: `creator_tuning_helper.json` solo exporta `item` e `itemSpecific`. Si ajustas `armMesh` o las secciones proxy, copia esas partes de `config/punchy/punchy_tuning.json`.

## Descripción general de la estructura JSON

Claves de nivel superior que puedes usar:
* `customGroups` para alias
* `globalItem` y `globalArm`
* `item` para ajuste de grupos
* `itemSpecific` para ajuste por ítem
* `armMesh` para la malla del brazo de Punchy solamente

### Grupos personalizados

Usa `customGroups` para definir alias que puedes referenciar dentro de `item`.
```json
{
  "customGroups": [
    {
      "name": "daggers",
      "items": [
        "bettercombat:iron_dagger",
        "bettercombat:gold_dagger"
      ]
    }
  ]
}
```

### Ajuste global

```json
{
  "globalItem": {
    "right": { "offY": -0.02 },
    "left": { "offY": -0.02 }
  },
  "globalArm": {
    "right": { "rotZ": 2.0 },
    "left": { "rotZ": -2.0 }
  }
}
```

### Ajuste de grupo

Se aplica a todos los ítems de un `ToolKind` o un nombre de grupo personalizado.
```json
{
  "item": {
    "SWORD": {
      "transforms": {
        "right": { "offY": -0.05, "rotZ": 8.0 },
        "left":  { "offY": -0.05, "rotZ": -8.0 }
      },
      "armTransforms": {
        "right": { "offX": 0.06 },
        "left":  { "offX": -0.06 }
      },
      "physics": {
        "name": "FORWARD_PENDULUM",
        "limitDeg": 25.0,
        "speed": 1.0
      }
    },
    "daggers": {
      "transforms": {
        "right": { "scale": 0.9 }
      }
    }
  }
}
```

### Ajuste específico de ítem

Se aplica a un solo ID de ítem.
```json
{
  "itemSpecific": {
    "minecraft:diamond_sword": {
      "kind": "SWORD",
      "armKind": "TRIDENT",
      "transforms": {
        "right": { "offY": -0.1 }
      },
      "armTransforms": {
        "right": { "rotZ": 35.0 }
      }
    }
  }
}
```

### Ajuste de la malla del brazo

Esto mueve solo la malla del brazo de Punchy y no mueve el ítem.
```json
{
  "armMesh": {
    "global": {
      "right": { "offX": 0.02 },
      "left": { "offX": -0.02 }
    }
  }
}
```

## Referencia de campos de pose

`transforms`, `armTransforms` y los bloques proxy usan esta forma.

Transformaciones de ítem:
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivotX`, `pivotY`, `pivotZ`
* `physics` se puede usar por lado

Transformaciones de brazo:
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivot` es ignorado para brazos

Transformaciones proxy:
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`

## Opciones de física

Puedes establecer la física en un grupo o entrada específica. El valor puede ser:
* una cadena como `FULL_PENDULUM`
* un objeto con `name` y campos de ajuste
* una lista de objetos, Punchy usa el primero válido

Campos de física:
* `name`: uno de `NONE`, `FULL_PENDULUM`, `FORWARD_PENDULUM`
* `limitDeg`, `force`, `speed`, `cameraSens`, `gravity`, `motionSens`, `invert`

## Listas de ToolKind

Tipos de ítems para `item` e `itemSpecific.kind`:
`AXE`, `PICKAXE`, `HOE`, `SWORD`, `SHOVEL`, `SHIELD`, `BLOCK`, `CHEST`, `TORCH`, `LANTERN`,
`FLOWER_PENDULUM`, `CREATURE_BUCKET`, `MINECART`, `BOAT`, `BUTTON_PLATE`, `TRAPDOOR`,
`CARPET`, `BED`, `BOW`, `ARROW`, `CROSSBOW`, `SPYGLASS`, `FLINT`, `FOOD`, `SHUBBA_DUCK`,
`MACE`, `SPEAR`, `TRIDENT`, `FISHING_ROD`, `REDSTONE`, `INGREDIENT`

Tipos de brazos para `armKind`:
`AXE`, `PICKAXE`, `HOE`, `SWORD`, `SHOVEL`, `SHIELD`, `BLOCK`, `BLOCK_DOUBLE`, `FOOD`, `BOW`,
`BOW_DOUBLE`, `CROSSBOW`, `CROSSBOW_DOUBLE`, `SHUBBA_DUCK`, `MACE`, `SPEAR`, `TRIDENT`,
`TORCH`, `LANTERN`, `BOAT`, `BUTTON_PLATE`, `TRAPDOOR`, `CARPET`, `BED`, `ARROW`, `SPYGLASS`,
`FLINT`, `FISHING_ROD`, `REDSTONE`, `INGREDIENT`, `MINECART`, `CREATURE_BUCKET`,
`FLOWER_PENDULUM`

## Notas comunes

* `armKind` permite que un ítem específico use una lógica de brazo diferente a la de su tipo de ítem.
* `armTransforms` mueve el brazo y el ítem lo sigue.
* Usa `F3 + T` para recargar paquetes de recursos después de editar archivos JSON.
* Las animaciones personalizadas se configuran dentro de `customAnimation` y se describen en la guía de animación.
* `customGroups` se puede definir en cualquier archivo de compatibilidad y usarse en otro.
