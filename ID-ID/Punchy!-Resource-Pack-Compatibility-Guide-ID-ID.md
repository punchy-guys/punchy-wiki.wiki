# Bahasa Indonesia: Punchy!-Resource-Pack-Compatibility-Guide

(Translated content for Bahasa Indonesia)

<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Mod-Debug-Position-EN-US">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Resource Pack Compatibility Guide

This guide shows how to ship Punchy tuning inside a resource pack. The pack loads and unloads with Punchy, so you can fix item and arm positions without touching the mod config.

## Where to put compat files
Inside your resource pack:
```
your-resourcepack/
  pack.mcmeta
  assets/
    minecraft/
      punchy/
        compat/
          <any_name>.json
```
Punchy loads every JSON inside `assets/minecraft/punchy/compat/`.

## Load order
Punchy applies tuning in this order:
1. Mod defaults
2. Your local config `config/punchy/punchy_tuning.json`
3. Compat files from resource packs

Inside each file, the order is:
1. `globalItem` and `globalArm`
2. `item` groups
3. `itemSpecific`

Later layers override earlier ones.

## Fast workflow with the tuning tool
1. Run `/punchy debugposition`.
2. Use the tuning keys to move items and arms.
3. Press `F6` to save.
4. Copy from `config/punchy/creator_tuning_helper.json` into your compat file.

Note
`creator_tuning_helper.json` only exports `item` and `itemSpecific`.
If you edit `armMesh`, copy it from `config/punchy/punchy_tuning.json`.

## JSON structure overview
Top level keys:
* `customGroups`
* `globalItem`, `globalArm`
* `item`
* `emptyHand`
* `itemSpecific`
* `armMesh`

### Custom groups
Use aliases you can reuse in `item`.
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

### Global tuning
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

### Group tuning
Applies to a ToolKind or a custom group name.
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

### Item specific tuning
Applies to one item id.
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

### Empty hands
Used when a hand is empty.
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

### Arm mesh
Moves only the Punchy arm mesh. It does not move the item.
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

## Pose fields
`transforms` and `armTransforms` use these fields.

Item transforms
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivotX`, `pivotY`, `pivotZ`
* `physics` can be set per side

Arm transforms
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivot` is ignored for arms

## Physics options
You can set physics on a group or a specific item.
The value can be:
* A string like `FULL_PENDULUM`
* An object with `name` and tuning fields
* A list of objects. Punchy uses the first valid one

Physics fields
* `name` one of `NONE`, `FULL_PENDULUM`, `FORWARD_PENDULUM`
* `limitDeg`, `limitDegUp`, `limitDegDown`, `force`, `speed`, `cameraSens`, `gravity`, `motionSens`, `invert`, `handSpace`, `enableCreaturePhysics`

Notes
* `limitDegUp` and `limitDegDown` let you clamp pitch for up and down.
* `handSpace: true` applies pendulum before item rotations.
* `enableCreaturePhysics: false` disables motion inside creature buckets.

## ToolKind lists
Block rules
* Full cube blocks always use `FULL_BLOCK`.
* Other blocks may use `BUILDING_BLOCKS`, `COLORED_BLOCKS`, `NATURAL_BLOCKS`, or `FUNCTIONAL_BLOCKS` if the vanilla tag matches.
* If nothing matches, Punchy uses `BLOCK`.

Item kinds for `item` and `itemSpecific.kind`
```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, CHEST, TORCH, LANTERN,
FLOWER_PENDULUM, CREATURE_BUCKET, MINECART, BOAT, BUTTON_PLATE, TRAPDOOR,
BUCKET, CARPET, BED, BOW, ARROW, CROSSBOW, SPYGLASS, FLINT, FOOD, SHUBBA_DUCK,
MACE, SPEAR, TRIDENT, FISHING_ROD, REDSTONE, INGREDIENT
```

Arm kinds for `armKind`
```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, BLOCK_DOUBLE, FOOD, BOW,
BOW_DOUBLE, CROSSBOW, CROSSBOW_DOUBLE, SHUBBA_DUCK, MACE, SPEAR, TRIDENT,
TORCH, LANTERN, BOAT, BUTTON_PLATE, TRAPDOOR, CARPET, BED, ARROW, SPYGLASS,
FLINT, FISHING_ROD, REDSTONE, INGREDIENT, MINECART, CREATURE_BUCKET,
BUCKET, FLOWER_PENDULUM
```

## Common notes
* `armKind` lets one item use a different arm logic than its item kind.
* `armTransforms` moves the arm and the item follows it.
* Use `F3 + T` to reload resource packs after editing JSON.
* Custom animations are set in `customAnimation` and described in the animation guide.
* `customGroups` can be defined in any compat file and used in another.
