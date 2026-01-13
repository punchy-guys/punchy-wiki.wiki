# Custom Animation and Tuning System

This page explains how to add or override animations with a resource pack and how to target them from `customAnimation` entries in compat JSON.

## Animation file locations
Punchy loads animations from these folders.

First person animations:
* Mod base file `assets/punchy/animations/player.animation.json`
* Resource pack overrides and additions `assets/minecraft/punchy/animations/*.animation.json`

### Merge rules
Punchy always loads the base files first. After that it loads every other animation JSON file it can find and merges by clip name. If a later file defines a clip with the same name, that clip replaces the previous one. This means you can ship small files that only contain the clips you want to override.

Reload with `F3 + T` after edits.

## CustomAnimation entries
You can define `customAnimation` inside `item` or `itemSpecific`. The system is case insensitive and ignores spaces, hyphens, and underscores in the `type` field.

Supported types and behavior:
* `attack` uses a combo list in order `var_1`, `var_2`, `var_3`
* `mining` uses a single clip from `name` or `var_1`
* `useItem` uses a single clip from `name` or `var_1`
* `hand_in` uses a single clip when switching to the item
* `hand_out` uses a single clip when switching away
* `falling_on_ground` loops while falling toward ground
* `falling_on_water` loops while falling toward water, falls back to `falling_on_ground` if missing
* `inspect` plays on the inspect keybind
* `triggerable` plays on a custom key
* `idle` is used only for animated item models

Example with multiple types:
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

Important details:
* `useItem` is the only valid use type. The older `use` name is ignored.
* If the clip name does not exist, Punchy falls back to its default logic.
* Only the first entry for a type is used, except `triggerable` which selects by key.

## Dual handed per hand (suffixes) or no hand split
This rule applies to any type (attack, mining, useItem, hand_in/out, falling_*, inspect, triggerable, etc).

How it works:
* If `name_left` or `name_right` exists, Punchy ignores `name` and picks the animation by the triggering hand.
* If no suffix exists, Punchy uses `name` as-is.
* If the chosen clip has the `dual_handed` effect, it plays with both hands regardless of which hand triggered it.

Examples:
* `mining_use_foward_left`/`mining_use_foward_right` override `mining_use_foward`.
* Only `use_crossbow` + `dual_handed` = same animation for any hand.

## Triggerable keys
`triggerable` supports a `key` field. The resolver accepts many formats and normalizes input by removing spaces, hyphens, and underscores.

Examples that work:
* `G`, `H`, `1`, `0`
* `F1` to `F25`
* `INSERT`, `HOME`, `PAGEUP`, `PAGEDOWN`, `END`
* `NUMPAD5`, `KP5`, `KEY.KEYPAD.5`

If multiple triggerable entries exist, Punchy selects the first entry with a matching key. If no key is defined, the first entry is used.

## Hold on last frame
Animations can mark the `loop` field as `hold_on_last_frame` to freeze at the final pose. This is useful for hold actions like shielding or sustained use.

Example:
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
Punchy reads effects from `effects`, `effect`, `events`, `event`, and also from `timeline` entries. You can place a single string, an array, or an object. Multiple effects can be separated by semicolons in one string.

Useful built in effect names:
* `dual_handed` allows both hands to animate
* `disable_tuning` disables item tuning during the clip
* `disable_arm_tuning` disables arm tuning during the clip
* `start_mesh_animation`, `loadstart`, `load_start` allow use animation suppression logic
* `left_switch_item_<id>` and `right_switch_item_<id>` swap the rendered item during the clip
* `hide_left_switch_item` and `hide_right_switch_item` hide an arm item
* `hide_item` hides the off hand during dual handed clips

Timeline example:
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
You can play sounds from animation JSON with `sound_effects`.

Example:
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

Sound rules:
* Punchy looks for `assets/punchy/sounds/animationssounds/<name>.ogg`.
* If you add new sound names, include `assets/punchy/sounds.json` in your pack so Minecraft knows the sound event.
