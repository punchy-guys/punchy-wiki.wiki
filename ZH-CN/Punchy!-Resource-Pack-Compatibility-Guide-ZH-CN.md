<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Mod-Debug-Position-ZH-CN">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# 资源包兼容性指南

本指南展示了如何在资源包中发布 Punchy 调整配置。该配置随 Punchy 加载和卸载，因此您可以在不触及模组配置的情况下修复物品和手臂位置。

## 放置兼容性文件的位置
在您的资源包内：
```
your-resourcepack/
  pack.mcmeta
  assets/
    minecraft/
      punchy/
        compat/
          <任意名称>.json
```
Punchy 会加载 `assets/minecraft/punchy/compat/` 内的每一个 JSON 文件。

## 加载顺序
Punchy 按以下顺序应用调整：
1. 模组默认值
2. 您的本地配置 `config/punchy/punchy_tuning.json`
3. 来自资源包的兼容性文件

在每个文件内部，顺序为：
1. `globalItem` 和 `globalArm`
2. `item` 组
3. `itemSpecific`

后面的层级会覆盖前面的层级。

## 使用调整工具的快速工作流
1. 运行 `/punchy debugposition`。
2. 使用调整按键移动物品和手臂。
3. 按 `F6` 保存。
4. 从 `config/punchy/creator_tuning_helper.json` 复制到您的兼容性文件。

注意
`creator_tuning_helper.json` 仅导出 `item` 和 `itemSpecific`。
如果您编辑了 `armMesh`，请从 `config/punchy/punchy_tuning.json` 复制它。

## JSON 结构概览
顶级键：
* `customGroups`
* `globalItem`, `globalArm`
* `item`
* `emptyHand`
* `itemSpecific`
* `armMesh`

### 自定义组 (Custom groups)
使用可在 `item` 中重用的别名。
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

### 全局调整 (Global tuning)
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

### 组调整 (Group tuning)
应用于 `ToolKind` 或自定义组名称。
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

### 特定物品调整 (Item specific tuning)
应用于单个物品 ID。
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

### 空手 (Empty hands)
当手为空时使用。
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

### 手臂网格 (Arm mesh)
仅移动 Punchy 手臂网格。它不移动物品。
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

## 姿势字段
`transforms` 和 `armTransforms` 使用这些字段。

物品变换
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivotX`, `pivotY`, `pivotZ`
* `physics` 可按每侧设置

手臂变换
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivot` 对于手臂被忽略

## 物理选项
您可以对组或特定物品设置物理效果。
该值可以是：
* 字符串，如 `FULL_PENDULUM`
* 带有 `name` 和调整字段的对象
* 对象列表。Punchy 使用第一个有效的

物理字段
* `name` 为 `NONE`, `FULL_PENDULUM`, `FORWARD_PENDULUM` 之一
* `limitDeg`, `limitDegUp`, `limitDegDown`, `force`, `speed`, `cameraSens`, `gravity`, `motionSens`, `invert`, `handSpace`, `enableCreaturePhysics`

注意
* `limitDegUp` 和 `limitDegDown` 允许您限制上下的俯仰角。
* `handSpace: true` 在物品旋转之前应用摆动。
* `enableCreaturePhysics: false` 禁用生物桶内的运动。

## ToolKind 列表
方块规则
* 完整立方体方块总是使用 `FULL_BLOCK`。
* 其他方块如果原版标签匹配，可以使用 `BUILDING_BLOCKS`, `COLORED_BLOCKS`, `NATURAL_BLOCKS`, 或 `FUNCTIONAL_BLOCKS`。
* 如果都不匹配，Punchy 使用 `BLOCK`。

`item` 和 `itemSpecific.kind` 的物品种类
```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, CHEST, TORCH, LANTERN,
FLOWER_PENDULUM, CREATURE_BUCKET, MINECART, BOAT, BUTTON_PLATE, TRAPDOOR,
BUCKET, CARPET, BED, BOW, ARROW, CROSSBOW, SPYGLASS, FLINT, FOOD, SHUBBA_DUCK,
MACE, SPEAR, TRIDENT, FISHING_ROD, REDSTONE, INGREDIENT
```

`armKind` 的手臂种类
```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, BLOCK_DOUBLE, FOOD, BOW,
BOW_DOUBLE, CROSSBOW, CROSSBOW_DOUBLE, SHUBBA_DUCK, MACE, SPEAR, TRIDENT,
TORCH, LANTERN, BOAT, BUTTON_PLATE, TRAPDOOR, CARPET, BED, ARROW, SPYGLASS,
FLINT, FISHING_ROD, REDSTONE, INGREDIENT, MINECART, CREATURE_BUCKET,
BUCKET, FLOWER_PENDULUM
```

## 通用说明
* `armKind` 允许一个物品使用与其物品种类不同的手臂逻辑。
* `armTransforms` 移动手臂，物品跟随它。
* 编辑 JSON 后使用 `F3 + T` 重新加载资源包。
* 自定义动画在 `customAnimation` 中设置，并在动画指南中描述。
* `customGroups` 可以在任何兼容性文件中定义并在另一个文件中使用。
