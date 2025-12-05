# Punchy! Resource Pack Compatibility Guide
### How Resource Pack creators can override item and arm transforms exclusively for Punchy

Punchy allows Resource Packs to define **custom item and arm transforms** (position, rotation, scale, and pivot) that apply **only when Punchy is active**. This is essential for fixing "floating items" or misaligned arms caused by custom models in your resource pack.

This system provides:
- Per-item transforms
- Per-hand transforms (right / left)
- **New:** Per-item ARM transforms (adjust the arm position specific to an item or group)
- Global transforms
- Auto-activation/removal with the RP

---

# The Easy Way: In-Game Tuning Tool

You don't need to write JSON manually! Punchy includes a built-in developer tool to position items in-game and export the changes.

1.  **Enable Debug Mode:** Run `/punchy debugposition true`.
2.  **Adjust in Real-Time:** Use the keypad/arrow keys (see the [Debug Position Wiki](https://github.com/punchy-mod/punchy-wiki/wiki/Punchy!-Mod-Debug-Position-Wiki-Tutorial) for full controls).
    *   Move items with `ITEM_KIND` (Group) or `ITEM_SPECIFIC`.
    *   Move arms with `ARM_KIND` or `ARM_SPECIFIC`.
3.  **Save (F6):** Press `F6` to save your changes.
4.  **Export:** Open your Minecraft folder: `config/punchy/creator_tuning_helper.json`.
    *   This file contains **only** the changes you made in that session.
    *   **Copy-paste the content of this file** directly into your Resource Pack compat file (see folder structure below).

---

# Required Folder Structure

Inside your Resource Pack:
```
your-resourcepack/
│ pack.mcmeta
│ ...
└─ assets/
  └─ minecraft/
   └─ punchy/
    └─ compat/
      └─ <any_name>.json ← Paste your creator_tuning_helper.json content here
```
Punchy loads **all** JSON files found in `assets/punchy/compat/`.

---

# JSON Structure

The structure has been updated to support **Arm Tuning** inside the item definitions.

### Fields
- `transforms`: The Position/Rotation of the **Item**.
- `armTransforms`: The Position/Rotation of the **Arm** holding that item.
- `armKind`: (Optional, specific only) Forces the item to use a different arm animation type (e.g., making a specific sword use "AXE" arm logic).

### 1. Group (Kind) Tuning
Applies to ALL items of a type (e.g., all Swords).

```json
{
  "item": {
    "SWORD": {
      "transforms": {
        "right": { "offY": -1.0, "rotZ": 10.0 },
        "left":  { "offY": -1.0, "rotZ": -10.0 }
      },
      "armTransforms": {
        "right": { "offX": 0.5 },
        "left":  { "offX": -0.5 }
      }
    }
  }
}
```

### 2. Item Specific Tuning
Applies to a single item ID (e.g., `minecraft:diamond_sword`).

```json
{
  "itemSpecific": {
    "minecraft:diamond_sword": {
      "kind": "SWORD",
      "transforms": {
        "right": { "offY": -2.0 }
      },
      "armTransforms": {
        "right": { "rotZ": 45.0 }
      }
    }
  }
}
```

### 3. Changing Arm Type (Re-Parenting)
If you have a specific item (e.g., a Spear) that behaves like a Sword but you want it to have the Arm positioning/animation of a Trident or Axe:

```json
{
  "itemSpecific": {
    "yourmod:spear": {
      "kind": "SWORD",
      "armKind": "TRIDENT",
      "transforms": { ... }
    }
  }
}
```

---

# ToolKind List

Valid categories for `"kind"` and `"armKind"`:
```
SWORD, AXE, PICKAXE, SHOVEL, HOE, BOW, CROSSBOW, TRIDENT, SHIELD, FISHING_ROD,
TORCH, LANTERN, BLOCK, FOOD, ITEM, ... (and many more specific ones)
```

---

# Pose Fields Reference

Each `transforms` or `armTransforms` block (`right`/`left`) supports:

| Field     | Type  | Description |
|-----------|-------|-------------|
| `scale`   | float | Scale multiplier |
| `offX`    | float | Offset X |
| `offY`    | float | Offset Y |
| `offZ`    | float | Offset Z |
| `rotX`    | float | Rotation X (degrees) |
| `rotY`    | float | Rotation Y (degrees) |
| `rotZ`    | float | Rotation Z (degrees) |
| `pivotX`  | float | Pivot X (Item only) |
| `pivotY`  | float | Pivot Y (Item only) |
| `pivotZ`  | float | Pivot Z (Item only) |

---

# FAQ

### How do I make the item move WITH the arm?
When you adjust `armTransforms` (or use `ARM_KIND`/`ARM_SPECIFIC` in-game), the item automatically "sticks" to the arm. This is the preferred way to fix general alignment issues before tweaking the item itself.

### Can I combine Group and Specific?
Yes. Punchy applies logic in this order:
1. `Global` Settings
2. `Group` (Kind) Settings
3. `Specific` Settings
(Later layers override earlier ones).

### Do I need to restart the game?
No! Just edit the JSON file in your Resource Pack or use the in-game tool and reload resources (`F3 + T`).