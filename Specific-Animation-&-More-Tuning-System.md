# Custom Animation & Tuning System

System for Resource Packs to customize item rendering, positioning, and animations without needing any code. You can adjust how items are held (transforms), which animations they play (custom clips), and group items together for easier management.


## 1. Defining Custom Animations (`customAnimation`)

You can override the default animations for specific actions using the `customAnimation` list within an item or group configuration.

**Supported Action Types:**

*   **`"attack"`**: Triggered when left-clicking entities or swinging a weapon.
    *   **Combo System:** Supports `var_1`, `var_2`, and `var_3`. The mod will cycle through these sequentially on each click to create a combo effect.
    *   **Real Animation Example:** `attack`, `attack_2`, `attack_3`.

*   **`"mining"`**: Triggered when left-clicking/holding on blocks.
    *   **Randomization:** Supports `var_1`, `var_2`, and `var_3`. The mod will pick one **randomly** each time the mining loop starts or loops, adding variety to the action.
    *   **Real Animation Example:** `sway_forward`, `sway_forward_2`, `sway_forward_3`.

*   **`"use"`** (also supports **`"useItem"`**): Triggered when right-clicking (eating, drinking, brushing, shielding).
    *   **Single Clip:** Uses the `name` field for the animation clip.
    *   **Real Animation Example:** `rise_shield`, `usebrush`, `eat`.

**Config Example:**
```json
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
  }
]
```

---

## 2. Custom Groups (Item Aliases)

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

## 3. Manual Transforms & Physics

If the native positioning isn't enough, you can manually adjust the position, rotation, scale, and physical behavior using `transforms`.

### Transform Properties
*   **`scale`**: Size multiplier (default 1.0).
*   **`offX`, `offY`, `offZ`**: Position offsets.
*   **`rotX`, `rotY`, `rotZ`**: Rotation in degrees.
*   **`pivotX`, `pivotY`, `pivotZ`**: Rotation pivot point (The Red Axis in Tuning GUI).

### Physics Modes (`physics`)
Punchy supports procedural pendulum physics. This can be applied using the `physics` property:

*   **`"NONE"`**: Default. Item is static in the hand.
*   **`"FULL_PENDULUM"`**: High reactivity. The item sways in all directions based on movement and camera speed. Perfect for lanterns or chains.
*   **`"FORWARD_PENDULUM"`**: Balanced sway. Primarily reacts to forward/backward movement. Ideal for heavy tools like Axes or Pickaxes.

### The Red Pivot (Center of Physics)
In the In-Game Tuning GUI, the **Red Axis/Pivot** represents the center of rotation for physics.
*   **How it works:** When physics is enabled, the item "swings" around this point. 
*   **Correct Placement:** For most tools, you should move the Red Pivot to the **base of the handle** (where the hand actually holds the item). 
*   **Adjustment:** Use `pivotX`, `pivotY`, and `pivotZ` to align the Red Axis with the grip point. If the pivot is correctly placed, the item will sway naturally without looking like it's detached from the hand.

---

## 4. Default Animation Names & Descriptions

Target these existing names from `bone_anchor.animation.json` for your overrides:

### Melee Attacks
*   **`attack`, `attack_2`, `attack_3`**: Sequential melee swings (Combo).
*   **`punch`**: Generic bare-hand swing.
*   **`punch_attack`**: Hit entity with empty hand.
*   **`attack_mace`**: Heavy downward smash.
*   **`attack_mace_charge`**: Looping charge while falling with Mace.

### Tool Sways (Mining Loops)
*   **`sway_forward`, `sway_forward_2`, `sway_forward_3`**: Vertical tool motion (Pickaxes/Hoes).
*   **`sway_sideways`, `sway_sideways_2`, `sway_sideways_3`**: Horizontal sweeping (Axes).
*   **`sway_digging`, `sway_digging_2`**: Shoveling motion.

### Special Weapon Actions
*   **`trident_attack`**: Forward jab.
*   **`trident_throw`, `trident_throw_release`**: Trident throw sequence.
*   **`spear_attack`**: Precise forward thrust.
*   **`bow_load_bow_hand`, `bow_load_arrow_hand`**: Synchronized bow drawing.
*   **`rise_shield`, `rise_shield_release`**: Blocking sequence.

### Interactions & Consumption
*   **`insert`**: Placing blocks or using items.
*   **`eat`, `drink`**: Consuming loop.
*   **`bucket_fill`, `bucket_throw`**: Bucket interaction.
*   **`usebrush`**: Brushing loop.
*   **`flint_and_steel`**: Striking motion.
*   **`inspect_my_item`**: Detailed item inspection (triggered by keybind).

---

## Complete Example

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
