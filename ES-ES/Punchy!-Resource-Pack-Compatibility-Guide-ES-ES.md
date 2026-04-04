<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Home">⬅️</a></td>
<td align="center"><a href="Punchy!-Mod-Debug-Position-ES-ES">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
# Guía de compatibilidad del paquete de recursos

Esta guía muestra cómo enviar ajustes de Punchy dentro de un paquete de recursos. El paquete se carga y descarga con Punchy, por lo que puedes arreglar las posiciones de los elementos y los brazos sin tocar la configuración del mod.

## Dónde colocar archivos compatibles
Dentro de su paquete de recursos:
 ```
your-resourcepack/
  pack.mcmeta
  assets/
    minecraft/
      punchy/
        compat/
          <any_name>.json
```
Punchy carga cada JSON dentro de `assets/minecraft/punchy/compat/`.

## Cargar orden
Punchy aplica el ajuste en este orden:
1. Modificaciones predeterminadas
2. Tu configuración local `config/punchy/punchy_tuning.json`
3. Compatibilidad de archivos de paquetes de recursos

Dentro de cada archivo, el orden es:
1. `globalItem` y `globalArm`
2. `item` grupos
3.`itemSpecific`

Las capas posteriores anulan las anteriores.

## Flujo de trabajo rápido con la herramienta de ajuste
1. Ejecute `/punchy debugposition`.
2. Utilice las teclas de sintonización para mover objetos y brazos.
3. Presione `F6` para guardar.
4. Copie desde `config/punchy/creator_tuning_helper.json` a su archivo de compatibilidad.

Nota
 `creator_tuning_helper.json` solo exporta `item` y `itemSpecific`.
Si editas `armMesh`, cópialo de `config/punchy/punchy_tuning.json`.

## Descripción general de la estructura JSON
Teclas de nivel superior:
*`customGroups`
*`globalItem`, `globalArm`
*`item`
*`emptyHand`
*`itemSpecific`
*`armMesh`

### Grupos personalizados
Utilice alias que pueda reutilizar en `item`.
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

### Sintonización global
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

### Sintonización grupal
Se aplica a un tipo de herramienta o a un nombre de grupo personalizado.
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

### Ajuste específico del artículo
Se aplica a una identificación de artículo.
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

### Manos vacías
Se utiliza cuando la mano está vacía.
 ```json
{
  "emptyHand": {
    "armTransforms": {
      "right": { "rotZ": 3.0 },
      "left": { "rotZ": -3.0 }
    },
    "customAnimation": [
      { "type": "attack", "var_1": "punch_air_1", "var_2": "punch_air_2" }
    ]
  }
}
```

### Malla de brazo
Mueve solo la malla del brazo Punchy. No mueve el artículo.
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

## Campos de pose
 `transforms` y `armTransforms` utilizan estos campos.

El artículo se transforma
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivotX`, `pivotY`, `pivotZ`
* `physics` se puede configurar por lado

El brazo se transforma
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
*`pivot` se ignora para armas

## Opciones de física
Puede configurar la física en un grupo o en un elemento específico.
El valor puede ser:
* Una cadena como `FULL_PENDULUM`
* Un objeto con `name` y campos de ajuste
* Una lista de objetos. Punchy usa el primero válido

Campos de física
* `name` uno de `NONE`, `FULL_PENDULUM`, `FORWARD_PENDULUM`
* `limitDeg`, `limitDegUp`, `limitDegDown`, `force`, `speed`, `cameraSens`, `gravity`, `motionSens`, `invert` , `handSpace` , `enableCreaturePhysics`

Notas
* `limitDegUp` y `limitDegDown` te permiten fijar el tono para subir y bajar.
* `handSpace: true` aplica el péndulo antes de la rotación del elemento.
* `enableCreaturePhysics: false` desactiva el movimiento dentro de los cubos de criaturas.

## Listas de tipos de herramientas
Reglas de bloqueo
* Los bloques de cubos completos siempre usan `FULL_BLOCK`.
* Otros bloques pueden usar `BUILDING_BLOCKS`, `COLORED_BLOCKS`, `NATURAL_BLOCKS` o `FUNCTIONAL_BLOCKS` si la etiqueta básica coincide.
* Si nada coincide, Punchy usa `BLOCK`.

Tipos de elementos para `item` y `itemSpecific.kind`
 ```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, CHEST, TORCH, LANTERN,
FLOWER_PENDULUM, CREATURE_BUCKET, MINECART, BOAT, BUTTON_PLATE, TRAPDOOR,
BUCKET, CARPET, BED, BOW, ARROW, CROSSBOW, SPYGLASS, FLINT, FOOD, SHUBBA_DUCK,
MACE, SPEAR, TRIDENT, FISHING_ROD, REDSTONE, INGREDIENT
```

Tipos de brazo para `armKind`
 ```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, BLOCK_DOUBLE, FOOD, BOW,
BOW_DOUBLE, CROSSBOW, CROSSBOW_DOUBLE, SHUBBA_DUCK, MACE, SPEAR, TRIDENT,
TORCH, LANTERN, BOAT, BUTTON_PLATE, TRAPDOOR, CARPET, BED, ARROW, SPYGLASS,
FLINT, FISHING_ROD, REDSTONE, INGREDIENT, MINECART, CREATURE_BUCKET,
BUCKET, FLOWER_PENDULUM
```

## Notas comunes
* `armKind` permite que un elemento use una lógica de armado diferente a la de su tipo de elemento.
*`armTransforms` mueve el brazo y el objeto lo sigue.
* Utilice `F3 + T` para recargar paquetes de recursos después de editar JSON.
* Las animaciones personalizadas están configuradas en `customAnimation` y se describen en la guía de animación.
* `customGroups` se puede definir en cualquier archivo de compatibilidad y usarse en otro.