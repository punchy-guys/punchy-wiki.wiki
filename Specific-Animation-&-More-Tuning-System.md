# Custom Animation & Tuning System

System for Resource Packs to customize item rendering, positioning, and animations without needing any code.
You can adjust how items are held (transforms), which animations they play (custom clips), and group items together for easier management.


## 1. Creating New Animations (Resource Pack Override)

You can add or override GeckoLib animations using a resource pack. This allows you to:
- Replace existing default clips from `punchy:bone_anchor`.
- Add brand new clips and reference them from `customAnimation`.

**Default animation file (built-in):**  
`assets/punchy/geckolib/animations/bone_anchor.animation.json`

**Resource pack override location:**  
`assets/minecraft/punchy/compat/<any_name>.animation.json`

Rules:
- If the resource pack defines an animation with the same name as a default clip, it overrides the default.
- If the resource pack defines a new animation name, you can reference it from `customAnimation` just like any default clip.
- Reload with `F3+T` after editing resource pack files.

**Minimal override example:**
```json
{
  "format_version": "1.8.0",
  "animations": {
    "attack_custom": {
      "loop": false
    },
    "attack": {
      "loop": false
    }
  }
}
```


## 2. Defining Custom Animations (`customAnimation`)

You can override the default animations for specific actions using the `customAnimation` list within an item or group configuration.

**Supported Action Types:**
- **`"attack"`**: Triggered when left-clicking entities or swinging a weapon.
  - **Combo system:** Supports `var_1`, `var_2`, and `var_3`. The mod cycles through these sequentially on each click.
  - **Example clips:** `attack`, `attack_2`, `attack_3`.
- **`"mining"`**: Triggered when left-clicking/holding on blocks.
  - **Randomization:** Supports `var_1`, `var_2`, and `var_3`. The mod picks one randomly each time the mining loop starts or loops.
  - **Example clips:** `sway_forward`, `sway_forward_2`, `sway_forward_3`.
- **`"use"`** (also supports **`"useItem"`**): Triggered when right-clicking (eating, drinking, brushing, shielding).
  - **Single clip:** Uses the `name` field.
  - **Example clips:** `rise_shield`, `usebrush`, `eat`.
- **`"hand_in"`**: Triggered when equipping an item into the hand (enter animation).
  - **Single clip:** Uses the `name` field.
  - **Example clip:** `hand_in_spear`.
- **`"hand_out"`** (also supports **`"hand_ou"`**): Triggered when unequipping/swapping away from an item (exit animation).
  - **Single clip:** Uses the `name` field.
  - **Example clip:** `hand_out_spear`.

**Config Example:**
```json
{
  "customAnimation": [
    {
      "type": "attack",
      "var_1": "attack",
      "var_2": "attack_2",
      "var_3": "attack_3"
    },
    {
      "type": "mining",
      "var_1": "sway_forward",
      "var_2": "sway_forward_2",
      "var_3": "sway_forward_3"
    },
    {
      "type": "use",
      "name": "rise_shield"
    },
    {
      "type": "hand_in",
      "name": "hand_in_spear"
    },
    {
      "type": "hand_out",
      "name": "hand_out_spear"
    }
  ]
}
```

---

## 3. Custom Groups (Item Aliases)

Instead of repeating the same configuration for many items, you can define a **Custom Group**. This allows you to create an alias for a list of items and configure them all at once.

**Important:** The system is cross-file. You can define a group in one file (e.g., `groups.json`) and use it in another (e.g., `tuning.json`).

### Step A: Define the Group
Use the `customGroups` block to create named lists of items.

```json
{
  "customGroups": [
    {
      "name": "daggers",
      "items": ["bettercombat:iron_dagger", "bettercombat:gold_dagger", "bettercombat:diamond_dagger"]
    }
  ]
}
```

### Step B: Configure the Group
Use the `item` block to target your group name (alias) and apply settings.

```json
{
  "item": {
    "daggers": {
      "transforms": {
        "right": {
          "scale": 0.8,
          "offX": 0.1
        }
      },
      "customAnimation": [
        { "type": "attack", "var_1": "attack_3" }
      ]
    }
  }
}
```

---

## 4. Manual Transforms & Physics

If the native positioning isn't enough, you can manually adjust the position, rotation, scale, and physical behavior using `transforms`.

### Transform Properties
- **`scale`**: Size multiplier (default 1.0).
- **`offX`, `offY`, `offZ`**: Position offsets.
- **`rotX`, `rotY`, `rotZ`**: Rotation in degrees.
- **`pivotX`, `pivotY`, `pivotZ`**: Rotation pivot point (the red axis in the tuning GUI).

### Physics Modes (`physics`)
Punchy supports procedural pendulum physics. This can be applied using the `physics` property:
- **`"NONE"`**: Default. Item is static in the hand.
- **`"FULL_PENDULUM"`**: High reactivity. Sways in all directions based on movement and camera speed. Best for lanterns or chains.
- **`"FORWARD_PENDULUM"`**: Balanced sway. Primarily reacts to forward/backward movement. Good for heavy tools like axes or pickaxes.

### The Red Pivot (Center of Physics)
In the in-game tuning GUI, the **red axis/pivot** represents the center of rotation for physics.
- **How it works:** When physics is enabled, the item swings around this point.
- **Correct placement:** For most tools, move the pivot to the base of the handle (where the hand holds the item).
- **Adjustment:** Use `pivotX`, `pivotY`, and `pivotZ` to align the red axis with the grip point.

---

## 5. Default Animation Names & Descriptions

Target these existing names from `bone_anchor.animation.json` for your overrides:

### Melee Attacks
- **`attack`, `attack_2`, `attack_3`**: Sequential melee swings (combo).
- **`punch`**: Generic bare-hand swing.
- **`punch_attack`**: Hit entity with empty hand.
- **`attack_mace`**: Heavy downward smash.
- **`attack_mace_charge`**: Looping charge while falling with mace.

### Tool Sways (Mining Loops)
- **`sway_forward`, `sway_forward_2`, `sway_forward_3`**: Vertical tool motion (pickaxes/hoes).
- **`sway_sideways`, `sway_sideways_2`, `sway_sideways_3`**: Horizontal sweeping (axes).
- **`sway_digging`, `sway_digging_2`**: Shoveling motion.

### Special Weapon Actions
- **`trident_attack`**: Forward jab.
- **`trident_throw`, `trident_throw_release`**: Trident throw sequence.
- **`spear_attack`**: Precise forward thrust.
- **`bow_load_bow_hand`, `bow_load_arrow_hand`**: Synchronized bow drawing.
- **`rise_shield`, `rise_shield_release`**: Blocking sequence.
- **`hand_in_*`, `hand_out_*`**: Optional enter/exit clips for item swap.

### Interactions & Consumption
- **`insert`**: Placing blocks or using items.
- **`eat`, `drink`**: Consuming loop.
- **`bucket_fill`, `bucket_throw`**: Bucket interaction.
- **`usebrush`**: Brushing loop.
- **`flint_and_steel`**: Striking motion.
- **`inspect_my_item`**: Detailed item inspection (triggered by keybind).

---

## 6. Complete Example

```json
{
  "customGroups": [
    {
      "name": "heavy_hammers",
      "items": ["mod:iron_hammer", "mod:gold_hammer"]
    }
  ],
  "item": {
    "heavy_hammers": {
      "physics": "FORWARD_PENDULUM",
      "transforms": {
        "right": {
          "scale": 1.2,
          "pivotY": -0.5
        }
      },
      "customAnimation": [
        { "type": "mining", "var_1": "sway_forward_3" },
        { "type": "attack", "var_1": "attack_mace" }
      ]
    }
  },
  "itemSpecific": {
    "minecraft:water_bucket": {
      "customAnimation": [{ "type": "useItem", "name": "rise_shield" }]
    }
  }
}
```
