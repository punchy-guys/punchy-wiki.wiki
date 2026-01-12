[🇺🇸 English](Punchy!-Resource-Pack-Compatibility-Guide-EN-US.md) | [🇧🇷 Português](Punchy!-Resource-Pack-Compatibility-Guide-PT-BR.md) | [🇪🇸 Español](Punchy!-Resource-Pack-Compatibility-Guide-ES-ES.md)

# Punchy! Resource Pack Compatibility Guide

How resource pack creators can override item and arm transforms only when Punchy is active.

Punchy lets you ship tuning data inside a resource pack. It auto loads and unloads with the pack, so you can fix floating items, misaligned arms, and special cases without touching the mod config.

## Where to place compat files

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

Punchy loads every JSON file inside `assets/minecraft/punchy/compat/`.

## Load order and layering

Punchy applies tuning in this order:
1. Base defaults from the mod
2. Your local config `config/punchy/punchy_tuning.json`
3. All compat files from resource packs

Inside each file, the override order is:
1. `globalItem` and `globalArm`
2. item groups
3. `itemSpecific`

Later layers override earlier ones.

## Quick workflow with the in game tuning tool

You do not need to write JSON by hand.
1. Enable debug mode with `/punchy debugposition`.
2. Use the tuning keybinds to move items and arms in real time.
3. Press `F6` to save.
4. Copy from `config/punchy/creator_tuning_helper.json` into your compat file.

Important: `creator_tuning_helper.json` only exports `item` and `itemSpecific`. If you tune `armMesh` or the proxy sections, copy those from `config/punchy/punchy_tuning.json` instead.

## JSON structure overview

Top level keys you can use:
* `customGroups` for aliases
* `globalItem` and `globalArm`
* `item` for group tuning
* `itemSpecific` for per item tuning
* `armMesh` for the Punchy arm mesh only

### Custom groups

Use `customGroups` to define aliases you can reference inside `item`.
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

Applies to all items of a `ToolKind` or a custom group name.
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

Applies to a single item id.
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

### Arm mesh tuning

This moves only the Punchy arm mesh and does not move the item.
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

## Pose fields reference

`transforms`, `armTransforms`, and the proxy blocks use this shape.

Item transforms:
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivotX`, `pivotY`, `pivotZ`
* `physics` can be used per side

Arm transforms:
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivot` is ignored for arms

Proxy transforms:
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`

## Physics options

You can set physics on a group or specific entry. The value can be:
* a string like `FULL_PENDULUM`
* an object with `name` and tuning fields
* a list of objects, Punchy uses the first valid one

Physics fields:
* `name` one of `NONE`, `FULL_PENDULUM`, `FORWARD_PENDULUM`
* `limitDeg`, `force`, `speed`, `cameraSens`, `gravity`, `motionSens`, `invert`

## ToolKind lists

Item kinds for `item` and `itemSpecific.kind`:
`AXE`, `PICKAXE`, `HOE`, `SWORD`, `SHOVEL`, `SHIELD`, `BLOCK`, `CHEST`, `TORCH`, `LANTERN`,
`FLOWER_PENDULUM`, `CREATURE_BUCKET`, `MINECART`, `BOAT`, `BUTTON_PLATE`, `TRAPDOOR`,
`CARPET`, `BED`, `BOW`, `ARROW`, `CROSSBOW`, `SPYGLASS`, `FLINT`, `FOOD`, `SHUBBA_DUCK`,
`MACE`, `SPEAR`, `TRIDENT`, `FISHING_ROD`, `REDSTONE`, `INGREDIENT`

Arm kinds for `armKind`:
`AXE`, `PICKAXE`, `HOE`, `SWORD`, `SHOVEL`, `SHIELD`, `BLOCK`, `BLOCK_DOUBLE`, `FOOD`, `BOW`,
`BOW_DOUBLE`, `CROSSBOW`, `CROSSBOW_DOUBLE`, `SHUBBA_DUCK`, `MACE`, `SPEAR`, `TRIDENT`,
`TORCH`, `LANTERN`, `BOAT`, `BUTTON_PLATE`, `TRAPDOOR`, `CARPET`, `BED`, `ARROW`, `SPYGLASS`,
`FLINT`, `FISHING_ROD`, `REDSTONE`, `INGREDIENT`, `MINECART`, `CREATURE_BUCKET`,
`FLOWER_PENDULUM`

## Common notes

* `armKind` lets a specific item use a different arm logic than its item kind.
* `armTransforms` moves the arm and the item follows it.
* Use `F3 + T` to reload resource packs after editing JSON files.
* Custom animations are configured inside `customAnimation` and described in the animation guide.
* `customGroups` can be defined in any compat file and used in another one.
