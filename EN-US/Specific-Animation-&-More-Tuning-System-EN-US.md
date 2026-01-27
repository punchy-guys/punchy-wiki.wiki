<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Mod-Debug-Position-EN-US">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Model-Parts-Guide-EN-US">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Specific Animation & More Tuning System

This page shows how to add or replace animations in a resource pack and how to call them from `customAnimation` in compat JSON.

## **THIS GUIDE ASSUMES YOU HAVE AVERAGE BLOCK BENCH KNOWLEDGE**

## Animation files
Punchy loads these files.

First person animations
* Base file `assets/punchy/animations/player.animation.json`
* Pack files `assets/minecraft/punchy/animations/*.animation.json`

Merge rules
Punchy loads the base file first. Then it loads all pack files and merges by clip name. If a later file has the same clip name, it replaces the old one.

Reload with `F3 + T` after changes.

## Using the Punchy bbmodel
This is the simplified workflow for utilizing the mod's animation resources.

![Desktop2026-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/924318dd-9df9-4045-83fd-8c8ca31679f0)

bbmodel notes
* `right_arm` and `left_arm` are the main bones that control the player arms in-game and run the animations.
* Inside them, `itemgrip_right` and `itemgrip_left` are used to attach items and animate them.
* These bones send position, rotation, and scale data to the arm and item meshes.
* The 3D cubes in the bbmodel are only visual guides and are not used in-game.


### 📥 Download Files
[**Click here to download the Animation Package (.zip)**](https://github.com/punchy-mod/punchy-wiki/releases/download/Release/Punchy.Custom.Animation.Files.zip)

**Files included in the package:**
* `player.animation.json`
* `punchy-player.geo.bbmodel`

⚠️⚠️ _**Using Global space records the animation in world coordinates. In-game, Punchy applies bone transforms in local space and also applies the parent transforms (arm, camera, etc). That means a Global animation gets its transforms applied twice: once from the recorded global values and again from the parent hierarchy. The result is offsets and rotations that look warped or “broken” in game. For Punchy animations you must animate in Local space, so the keys are stored relative to the parent bone, which is exactly how the game evaluates them.**_ ⚠️⚠️

---

### 🎥 Required: Cameras Plugin
<img width="259" height="115" alt="Cameras Plugin" src="https://github.com/user-attachments/assets/1fd87141-8d22-4b45-bbb3-2f21eb6ad337" />

Ensure you have the **Cameras plugin** installed before opening the model to enable the first-person camera.

[Cameras Plugin on GitHub](https://github.com/JannisX11/blockbench-plugins/tree/master/plugins/cameras.js)

---

### 🛠️ Workflow Steps
1. **Open** the Punchy bbmodel in Blockbench.
2. **Edit or create** your animations.
3. **Export** to `.animation.json`.
4. **Place** the file in `assets/minecraft/punchy/animations/` inside your pack.
5. **Call** the clip name in `customAnimation`.
6. **Reload** with `F3 + T`.

Notes
* Keep the same bone names.
* If a clip name already exists, your file replaces it.

## customAnimation entries
You can use `customAnimation` inside `item`, `itemSpecific`, or `emptyHand`.
The `type` field is case insensitive and ignores spaces, hyphens, and underscores.

Supported types
* `attack` uses combo order `var_1`, `var_2`, `var_3`
  * Optional `critical_hit` for critical hits
* `mining` uses `name` or `var_1`
* `useItem` uses `name` or `var_1`
* `hand_in` and `hand_out` play on item swap
* `falling_on_ground` loops while falling to ground
* `falling_on_water` loops while falling to water, falls back to ground
* `inspect` plays on the inspect key
* `triggerable` plays on a custom key
* `idle` is for animated item models

Example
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

Important notes
* `useItem` is the only valid use type. `use` is ignored.
* `loop_speed_max` and `loop_speed_ramp` work only on looping clips.
* If the clip does not exist, Punchy uses its default logic.
* Only the first entry of each type is used, except `triggerable` which matches by key.

## Left and right suffixes
If you add `_left` or `_right`, Punchy uses the hand that triggered the action.
If you do not add suffixes, it uses `name` as is.
If the chosen clip has `dual_handed`, it plays with both hands.

## Triggerable keys
Examples of valid keys
* `G`, `H`, `1`, `0`
* `F1` to `F25`
* `INSERT`, `HOME`, `PAGEUP`, `PAGEDOWN`, `END`
* `NUMPAD5`, `KP5`, `KEY.KEYPAD.5`

If multiple triggerable entries exist, Punchy uses the first that matches the key.

## Hold on last frame
You can set `loop` to `hold_on_last_frame` to freeze on the last pose.

Example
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

## Effects and timeline
Punchy reads effects from `effects`, `effect`, `events`, `event`, and `timeline`.
You can use a string, an array, or an object. Use semicolons to separate multiple effects in one string.

Common effects
* `dual_handed`
* `disable_tuning`
* `disable_arm_tuning`
* `start_mesh_animation`, `loadstart`, `load_start`
* `left_switch_item_<id>` and `right_switch_item_<id>`
* `hide_left_switch_item` and `hide_right_switch_item`
* `hide_item`

Timeline example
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
You can add `sound_effects` in the animation JSON.

Example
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

Sound rules
* Punchy reads `assets/punchy/sounds/animationssounds/<name>.ogg`.
* If you add new sound names, include `assets/punchy/sounds.json`.
