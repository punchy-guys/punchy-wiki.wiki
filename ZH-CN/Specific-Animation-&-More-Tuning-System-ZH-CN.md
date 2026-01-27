<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Mod-Debug-Position-ZH-CN">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Model-Parts-Guide-ZH-CN">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# 自定义动画和调整系统

本页面展示了如何在资源包中添加或替换动画，以及如何从兼容性 JSON 中的 `customAnimation` 调用它们。

## 动画文件
Punchy 加载这些文件。

第一人称动画
* 基础文件 `assets/punchy/animations/player.animation.json`
* 包文件 `assets/minecraft/punchy/animations/*.animation.json`

合并规则
Punchy 首先加载基础文件。然后加载所有包文件并按片段名称合并。如果后来的文件具有相同的片段名称，它将替换旧的。

更改后使用 `F3 + T` 重新加载。

## 使用 Punchy bbmodel
这是使用该模组动画资源的简化工作流程。

![Desktop2026-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/924318dd-9df9-4045-83fd-8c8ca31679f0)

bbmodel 注意事项
* `right_arm` 和 `left_arm` 是控制游戏中玩家手臂并运行动画的主要骨骼。
* 在它们内部，`itemgrip_right` 和 `itemgrip_left` 用于附着物品并制作动画。
* 这些骨骼将位置、旋转和缩放数据发送到手臂和物品网格。
* bbmodel 中的 3D 立方体仅作为视觉参考，在游戏中并未使用。

### 📥 下载文件
[**点击此处下载动画包 (.zip)**](https://github.com/punchy-mod/punchy-wiki/releases/download/Release/Punchy.Custom.Animation.Files.zip)

**包内包含的文件：**
* `player.animation.json`
* `punchy-player.geo.bbmodel`

> ⚠️⚠️ **使用全局空间（Global space）会以世界坐标记录动画。在游戏中，Punchy 在局部空间（Local space）中应用骨骼变换，同时也应用父级变换（手臂、相机等）。这意味着全局动画的变换会被应用两次：一次来自记录的全局值，另一次来自父级层级。这会导致在游戏中出现位置偏移和旋转扭曲。对于 Punchy 动画，您必须在局部空间（Local space）中进行动画制作，以便关键帧相对于父骨骼存储，这正是游戏评估它们的方式。** ⚠️⚠️

---

### 🎥 必需：Cameras 插件
<img width="259" height="115" alt="Cameras Plugin" src="https://github.com/user-attachments/assets/1fd87141-8d22-4b45-bbb3-2f21eb6ad337" />

在打开模型之前，请确保已安装 **Cameras 插件** 以启用第一人称摄像机。

[GitHub 上的 Cameras 插件](https://github.com/JannisX11/blockbench-plugins/tree/master/plugins/cameras.js)

---

### 🛠️ 工作流步骤
1. 在 Blockbench 中 **打开** Punchy bbmodel。
2. **编辑或创建** 您的动画。
3. **导出** 为 `.animation.json`。
4. 将文件 **放置** 在包内的 `assets/minecraft/punchy/animations/` 中。
5. 在 `customAnimation` 中 **调用** 片段名称。
6. 使用 `F3 + T` **重新加载**。

注意
* 保持相同的骨骼名称。
* 如果片段名称已存在，您的文件将替换它。

## customAnimation 条目
您可以在 `item`, `itemSpecific`, 或 `emptyHand` 内部使用 `customAnimation`。
`type` 字段不区分大小写，并忽略空格、连字符和下划线。

支持的类型
* `attack` 使用连击顺序 `var_1`, `var_2`, `var_3`
  * 可选 `critical_hit` 用于暴击
* `mining` 使用 `name` 或 `var_1`
* `useItem` 使用 `name` 或 `var_1`
* `hand_in` 和 `hand_out` 在物品交换时播放
* `falling_on_ground` 在落向地面时循环
* `falling_on_water` 在落向水面时循环，如果不存在则回退到 ground
* `inspect` 在按下检查键时播放
* `triggerable` 在按下自定义键时播放
* `idle` 用于动画物品模型

示例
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

重要提示
* `useItem` 是唯一有效的使用类型。`use` 被忽略。
* `loop_speed_max` 和 `loop_speed_ramp` 仅适用于循环片段。
* 如果片段不存在，Punchy 使用其默认逻辑。
* 每个类型仅使用第一个条目，除了 `triggerable` 是按键匹配的。

## 左和右后缀
如果您添加 `_left` 或 `_right`，Punchy 使用触发动作的那只手。
如果您不添加后缀，它按原样使用 `name`。
如果选定的片段具有 `dual_handed`，它将用双手播放。

## 可触发按键 (Triggerable keys)
有效按键示例
* `G`, `H`, `1`, `0`
* `F1` 到 `F25`
* `INSERT`, `HOME`, `PAGEUP`, `PAGEDOWN`, `END`
* `NUMPAD5`, `KP5`, `KEY.KEYPAD.5`

如果存在多个可触发条目，Punchy 使用第一个与按键匹配的条目。

## 保持在最后一帧
您可以将 `loop` 设置为 `hold_on_last_frame` 以冻结在最后一个姿势。

示例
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

## 效果和时间轴
Punchy 从 `effects`, `effect`, `events`, `event`, 和 `timeline` 读取效果。
您可以使用字符串、数组或对象。使用分号在字符串中分隔多个效果。

常见效果
* `dual_handed`
* `disable_tuning`
* `disable_arm_tuning`
* `start_mesh_animation`, `loadstart`, `load_start`
* `left_switch_item_<id>` 和 `right_switch_item_<id>`
* `hide_left_switch_item` 和 `hide_right_switch_item`
* `hide_item`

时间轴示例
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

## 音效
您可以在动画 JSON 中添加 `sound_effects`。

示例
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

声音规则
* Punchy 读取 `assets/punchy/sounds/animationssounds/<name>.ogg`。
* 如果您添加新的声音名称，请包含 `assets/punchy/sounds.json`。
