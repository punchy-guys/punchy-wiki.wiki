### How Resource Pack creators can override item transforms exclusively for Punchy

Punchy allows Resource Packs to define **custom item transforms** (position, rotation, scale, and pivot) that apply **only when Punchy is active** and **only when the Resource Pack includes a compat file**.

This system provides:

- ✔ Per-item transforms
- ✔ Per-hand transforms (right / left)
- ✔ Global transforms
- ✔ Item-specific overrides using full item IDs
- ✔ Auto-activation when the RP is enabled
- ✔ Auto-removal when the RP is disabled
- ✔ No changes to vanilla unless the RP explicitly provides Punchy compat

---

# Required Folder Structure

Inside the Resource Pack:
```
your-resourcepack/
│ pack.mcmeta
│ ...
└─ assets/
└─ punchy/
└─ compat/
└─ <name>.json ← Punchy compat file (any name)
```
Punchy loads **all** JSON files found in `assets/punchy/compat/`.

---

# JSON Structure

A compat file can contain the following top level fields:

- `globalItem` – global offsets/rotations for all items
- `item` – transforms per Punchy `ToolKind`
- `itemSpecific` – transforms for **individual item IDs** (minecraft:diamond_sword, etc.)

The most commonly used ones are `item`, `globalItem`, and `itemSpecific`.

---

# ToolKind List

These are the valid item categories you can override:
```
SWORD
AXE
PICKAXE
SHOVEL
HOE
BOW
CROSSBOW
TRIDENT
FISTS
SHIELD
FISHING_ROD
```
---

# Pose Fields

Each transform supports:

| Field     | Type  | Description |
|-----------|-------|-------------|
| `scale`   | float | Item scale |
| `offX`    | float | Offset on X |
| `offY`    | float | Offset on Y |
| `offZ`    | float | Offset on Z |
| `rotX`    | float | Rotation X (degrees) |
| `rotY`    | float | Rotation Y (degrees) |
| `rotZ`    | float | Rotation Z (degrees) |
| `pivotX`  | float | Pivot X |
| `pivotY`  | float | Pivot Y |
| `pivotZ`  | float | Pivot Z |

You may omit any fields you do not use.

---

# Example: Override Only the AXE
```
{
  "item": {
    "AXE": {
      "right": {
        "scale": 1.0,
        "offX": 0.0,
        "offY": -2.5,
        "offZ": 0.0,
        "rotX": 0.0,
        "rotY": 0.0,
        "rotZ": 0.0,
        "pivotX": 0.0,
        "pivotY": 0.0,
        "pivotZ": 0.0
      },
      "left": {
        "scale": 1.0,
        "offX": 0.0,
        "offY": -2.5,
        "offZ": 0.0,
        "rotX": 0.0,
        "rotY": 0.0,
        "rotZ": 0.0,
        "pivotX": 0.0,
        "pivotY": 0.0,
        "pivotZ": 0.0
      }
    }
  }
}
```
---

# Example: Global Offsets for All Items
```
{
  "globalItem": {
    "right": {
      "offY": -1.0
    },
    "left": {
      "offY": -1.0
    }
  }
}
```
---

# Item-Specific Overrides (minecraft:item_id)

Use this when you want to override **only one specific item**, without affecting other items of the same ToolKind.

Example: tuning only `minecraft:iron_axe`:
```
{
  "itemSpecific": {
    "minecraft:iron_axe": {
      "kind": "AXE",
      "transforms": {
        "right": {
          "offX": -1.0,
          "offY": -2.0,
          "rotZ": 12.0
        },
        "left": {
          "offX": 1.0,
          "offY": -2.0,
          "rotZ": -12.0
        }
      }
    }
  }
}
```


Notes:

- `"kind"` must be a valid `ToolKind`
- You may specify only `right`, only `left`, or both
- Punchy will combine global → item → itemSpecific

---

# Advanced Example (global + item + itemSpecific)

```
{
  "globalItem": {
    "right": {
      "offY": -1.0
    },
    "left": {
      "offY": -1.0
    }
  },
  "item": {
    "PICKAXE": {
      "right": {
        "offY": -3.0,
        "rotX": 5.0
      }
    }
  },
  "itemSpecific": {
    "minecraft:diamond_pickaxe": {
      "kind": "PICKAXE",
      "transforms": {
        "right": {
          "offX": -0.5,
          "rotZ": -15
        },
        "left": {
          "offX": 0.5,
          "rotZ": 15
        }
      }
    }
  }
}
```

---

# Automatic Reloading / Activation

Punchy automatically:

- Detects compat files when a Resource Pack is enabled
- Loads all JSON files from `assets/punchy/compat/`
- Reapplies transforms immediately
- Removes them when the RP is disabled
- Restores the default Punchy tuning without restart
- Never affects vanilla models unless the compat file exists

No configuration is required from the Resource Pack maker beyond including the file.

---

# Full Template (copy and edit)

```
{
  "globalItem": {
    "right": {
      "scale": 1,
      "offX": 0,
      "offY": 0,
      "offZ": 0,
      "rotX": 0,
      "rotY": 0,
      "rotZ": 0
    },
    "left": {
      "scale": 1,
      "offX": 0,
      "offY": 0,
      "offZ": 0,
      "rotX": 0,
      "rotY": 0,
      "rotZ": 0
    }
  },
  "item": {
    "SWORD": {
      "right": {
        "scale": 1,
        "offX": 0,
        "offY": 0,
        "offZ": 0,
        "rotX": 0,
        "rotY": 0,
        "rotZ": 0
      },
      "left": {
        "scale": 1,
        "offX": 0,
        "offY": 0,
        "offZ": 0,
        "rotX": 0,
        "rotY": 0,
        "rotZ": 0
      }
    }
  },
  "itemSpecific": {
    "minecraft:diamond_sword": {
      "kind": "SWORD",
      "transforms": {
        "right": {
          "offX": -1.0,
          "offY": -1.5,
          "rotZ": 8
        },
        "left": {
          "offX": 1.0,
          "offY": -1.5,
          "rotZ": -8
        }
      }
    }
  }
}
```

---

# FAQ

### Does this replace vanilla positions?
No Punchy applies transforms *only if the RP provides compat files*.

### Can the RP define multiple compat files?
Yes. Punchy loads all `.json` files inside `assets/punchy/compat/`.

### Are missing fields a problem?
No. Punchy only applies fields that exist.

### Does it require a game restart?
No everything reloads automatically when the Resource Pack reloads.