<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Bucket-Creatures-Physics-Wiki-Model-Parts-ZH-CN">⬅️</a></td>
<td align="center"><a href="Model-Parts-Particle-System-ZH-CN">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>

<div align="center"> 
 <table> 
 <tr> 
 <td align="center"> <a href="Home"> 🏠 </a> </td> 
 <td align="center"> <a href="#idtop"> ⬆️ </a> </td> 
 <td align="center"> <a href="Bucket-Creatures-Physics-Wiki-Model-Parts-EN-US"> ⬅️ </a> </td> 
 <td align="center"> <a href="Model-Parts-Particle-System-EN-US"> ➡️ </a> </td> 
 </tr> 
 </table> 
 </div>

Punchy 模型零件 API（类似基岩的物品）的详细指南，重点关注：

- `definitions`（主要 JSON）
- `geo`（基岩模型）
- `animations`（基岩剪辑）
- `modelPartsAnimation`（按状态/触发器选择剪辑）
- 每骨骼纹理/纹理动画
- 每骨发射
- 物理钩子/特殊骨骼
- 在 `definition` (JSON) 中声明的粒子
- 与 `compat` 集成

本文档描述了模型零件/基岩项目的公共 JSON 创作 API（低代码）。
这里的重点是资源包配置（属性、格式、示例和预期行为），以公共 API 行为和 JSON 创作为中心。
模型部件更容易被视为 4 层低代码 JSON API：

1. `definition` 选择项目、地理、纹理、动画和行为
2. `geo` 定义骨骼/立方体（基岩模型）
3. `animations` 定义剪辑（旋转/位置/缩放）
4. `modelPartsAnimation` 决定在每种状态下播放哪个片段（空闲、使用、采矿、坠落等）

在实践中，该制度适用：

- 显示变换
- 骨骼动画
- 每个骨骼的纹理
- 每骨发射
- 物理反馈（美西螈/河豚）
- 来自 `definition` 的粒子

## mod 寻找文件的位置

系统从任何命名空间加载 `definitions`，只要路径是：

- `punchy/model_parts_items/definitions/*.json`

常用资源包示例：

- `assets/minecraft/punchy/model_parts_items/definitions/bucket_milk.json`

`geo` 和 `animations` 由 `definition` 内的 `Identifier` 引用。

## 使用概述

正常使用时，流程为：

1.资源包提供 `definition` 、 `geo` 、 `animations` 
2. `definition` 引用文件并配置行为
3. `modelPartsAnimation` 按状态/触发选择剪辑
4. 系统应用配置中的动画、纹理、发射和粒子

## 推荐的文件夹结构（资源包）

```txt
assets/<namespace>/punchy/model_parts_items/
  definitions/
    my_item.json
  geo/
    my_item.geo.json
  animations/
    my_item.animation.json
  textures/
    base.png
    water.png
    glow.png
```

## `definition`（主要 JSON）

`definition` 是模型部件 API 的主文件。

### 必填字段（实践中）

为了使 `definition` 有效，API 需要：

- `items` （或 `item` ）
- `geo` 
- `texture`

如果缺少其中任何一个，则 `definition` 将被丢弃。

### 支持的顶级字段 (1.21.11)

## 物品识别与匹配

- `items`：项目/标签数组
- `item`：单个字符串（简单别名）
- `customName`：精确的自定义名称匹配（不区分大小写）
- `name` ：`customName` 的别名

## 主要文件参考

- `geo` ：`.geo.json` 文件 `Identifier` 
- `texture`：基础纹理（自动标准化）
- `animations` ：`.animation.json` 文件数组
- `animation` ：单个字符串（别名）

## 模型零件动画（剪辑选择）

- `modelPartsAnimation`：条目数组（`CustomAnimationEntry`）

## 显示/渲染/行为

- `display`：每手变换（类似项目显示的键）
- `physicsFeedback`：物理反馈（axolotl）
- `fallingFeedBack`：旧别名（支持拼写错误）
- `fallingFeedback`：旧别名
- `disable_sprint_lateral_tilt` 
- `keep_arm_tuning` 
- `keep_trigger_arm_tuning` 
- `keep_arm_tuning_l` 
- `keep_arm_tuning_r`

保持臂调整优先级：

- `keep_arm_tuning_l` 仅控制左臂
- `keep_arm_tuning_r` 仅控制右臂
- `keep_trigger_arm_tuning` 仅持续调整触发动画的手臂
- 当未设置特定于侧面的字段时，`keep_arm_tuning` 用作一般后备

## 每根骨骼的纹理和发射

- `bone_textures` 
- `texture_anim` 
- `bone_texture_anim` 
- `bone_emission` 
- `bone_mirror`

## 特殊骨骼/管道控制

- `disable_physics_bones` 
- `disable_pendulum_bones`（别名）
- `camera_transparent_bones` 
- `inside_visible_bones`（别名）

## 定义中的粒子 (JSON)

- `particle` 
- `particles` 
- `particle_effects` 
- `particle_emission` 
- `particleEmission`

## 最小定义示例

```json
{
  "items": ["minecraft:water_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_water.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## 项目匹配（`items` / `item`）

`definition` 可以通过以下方式应用：

- 直接项目 ID：`"minecraft:water_bucket"` 
- 标签：`"#c:bucket"`（或任何有效标签）

例子：

```json
{
  "items": [
    "minecraft:cod_bucket",
    "#minecraft:fishes"
  ],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_cod.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

### 匹配的工作原理（重要细节）

- 如果该项目的任何 `definition` 具有 `customName` ，则系统优先考虑命名定义
- 如果该项目存在命名定义并且没有一个与当前自定义名称匹配，则可能会阻止渲染（即使存在通用定义）

这对于：

- 自定义名称变体
- 没有CMD的特殊皮肤

## `customName` / `name`

比较规则：

- 使用项目 `CUSTOM_NAME` 
- 不区分大小写的比较
- 修剪周围的空白

例子：

```json
{
  "items": ["minecraft:bucket"],
  "customName": "Bucket of Stars",
  "geo": "minecraft:meupack/punchy/model_parts_items/geo/bucket_stars.geo.json",
  "texture": "minecraft:meupack/punchy/model_parts_items/textures/bucket_stars"
}
```

## `texture`（基础纹理）和标准化

API 自动标准化 `texture`：

- 如果以 `punchy/model_parts_items/textures/` 开头，则仅确保 `.png` 
- 否则它会添加前缀 `textures/` 并确保 `.png`

实践中等效：

- `minecraft:punchy/model_parts_items/textures/baldes` 
- `minecraft:punchy/model_parts_items/textures/baldes.png`

## `animations` / `animation`

公认：

- `animations` ：`.animation.json` 文件数组
- `animation`：单个字符串

加载的剪辑使用 2 个键注册：

- `name`（例如：`idle_axo`）
- `namespace:name`（例如：`minecraft:idle_axo`）

这允许 `modelPartsAnimation` 引用带有或不带有命名空间的剪辑。

## `display`（每手显示变换）

格式：

```json
{
  "display": {
    "thirdperson_righthand": {
      "rotation": [70, 0, 0],
      "translation": [0, 1.5, -1.75],
      "scale": [0.6, 0.6, 0.6]
    },
    "thirdperson_lefthand": {
      "rotation": [70, 0, 0],
      "translation": [0, 1.5, -1.75],
      "scale": [0.6, 0.6, 0.6]
    }
  }
}
```

### API 接受的密钥

对于每手牌，定义尝试：

- `thirdperson_righthand` （回退到 `firstperson_righthand` ）
- `thirdperson_lefthand` （回退到 `firstperson_lefthand` ）

笔记：

- 对模型零件渲染器真正重要的是 `definition.display` 
- 此系统不使用 `.geo.json` 内的 `item_display_transforms`（在基岩导出中常见）

如果未定义 `display`：

- 渲染器回退到普通项目转换（`FIRST_PERSON_LEFT/RIGHT_HAND`）

## `modelPartsAnimation`（按州选择剪辑）

这是模型部件动画 API 的核心。

每个 `modelPartsAnimation` 条目使用相同的 `CustomAnimationEntry` 结构（来自自定义动画系统），包括：

- `type` 
- `name` / `animation` / `var_1`（剪辑名称）
- `keep_looping` 
- `skip_blend_in` 
- `skip_blend_out` 
- `loop_speed_max` 
- `loop_speed_ramp` 
- `isJavaBlock` 
- `disable_swim_animation` 
- `disable_walk_on_water_animation` 
- `disable_rain_dry_out` 
- `disable_physics_bones` / `disable_pendulum_bones` 
- 世界触发器（`in_water`、`inside_water`、`block_detection`、`weather_detection`、`time_detection`、`biome_detection`）
- 每个条目本地 `items` 过滤器

### 真实示例（精炼桶 - 简化）

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_axo"
    },
    {
      "type": "falling",
      "name": "falling_puffer",
      "keep_looping": "falling_puffer_loop",
      "in_water": false
    }
  ]
}
```

### 剪辑名称如何解析（顺序）

对于每个条目：

1.`animation` 
2.`name` 
3.`var_1`

然后系统尝试：

1.`clipName_<left|right>`（例如：`idle_axo_left`）
2.`clipName`

### 系统使用的常见`type`值

状态机/系统自然使用的类型：

- `idle` 
- `useItem` 
- `useDrink` 
- `useEat` 
- `mining` 
- `falling` 
- `hand_in` 
- `hand_out`

笔记：

- `type` 已标准化（小写 + 删除 `_` 、 `-` 、空格）
- `in_water` 被视为 `idle` 变体（兼容行为）

等效示例：

- `"useDrink"` 
- `"use_drink"` 
- `"use-drink"`

### `keep_looping`（简介+循环）

两阶段动画的有用模式：

- `name` 剪辑播放一次（简介）
- 当结束时，系统切换到循环中的 `keep_looping` 剪辑

例子：

```json
{
  "modelPartsAnimation": [
    {
      "type": "falling",
      "name": "falling_intro",
      "keep_looping": "falling_loop"
    }
  ]
}
```

系统详细信息：

- `keep_looping` 使用小的触发宽限窗口（`KEEP_LOOP_FALSE_GRACE_TICKS`）来避免闪烁

### 混合标志

- `skip_blend_in`：剪切/归零混合
- `skip_blend_out`：剪切/零混合

常见用途：

- 即时反应（`falling`，`useDrink`）
- 避免截然不同的剪辑之间出现重影

## `modelPartsAnimation` 中的世界触发器

`modelPartsAnimation` 个条目支持世界触发器（与自定义动画形状相同）。

### 1) 水

- `in_water`：水接触（稳健检查；玩家周围的样本）
- `inside_water` ：眼睛在水中（当 `true` 时有恩典刻度）

例子：

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_underwater",
      "inside_water": true
    }
  ]
}
```

### 2) 天气 (`weather_detection`)

领域：

- `raining` 
- `thundering` 
- `clear`

例子：

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_rain",
      "keep_looping": "idle_rain_loop",
      "weather_detection": {
        "raining": true
      }
    }
  ]
}
```

系统详细信息：

- `raining=true` 使用宽限刻度来减少雨停/切换时的闪烁

### 3) 时间 (`time_detection`)

领域：

- `min` 
- `max` 
- `range` (`[min, max]`)

支持跨越午夜的范围。

例子：

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_night",
      "time_detection": {
        "range": [13000, 23000]
      }
    }
  ]
}
```

### 4) 阻止 (`block_detection`)

领域：

- `block`（单个字符串）
- `blocks`（列表）
- `radius` 
- `offsetX` 
- `offsetY` 
- `offsetZ`

接受项目 ID 和标签 (`#tag`)。

例子：

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_on_sand",
      "block_detection": {
        "blocks": ["minecraft:sand", "#minecraft:sand"],
        "radius": 1,
        "offsetY": -1
      }
    }
  ]
}
```

### 5) 生物群落 (`biome_detection`)

领域：

- `biome`（单个字符串）
- `biomes`（列表）
- `radius` 
- `offsetX` 
- `offsetY` 
- `offsetZ`

接受生物群落 ID 和标签 (`#tag`)。

示例（类似于精炼桶）：

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_cold",
      "inside_water": false,
      "biome_detection": {
        "biomes": [
          "minecraft:snowy_plains",
          "minecraft:ice_spikes"
        ],
        "radius": 2,
        "offsetY": 0
      }
    }
  ]
}
```

### 条目之间的优先级

当相同 `type` 的多个条目匹配时：

- 系统优先考虑具有较高世界触发特异性的系统
- 特异性计算存在多少个这些字段：
- `in_water` 
- `inside_water` 
- `block_detection` 
- `weather_detection` 
- `time_detection` 
- `biome_detection`

如果绑定，数组顺序可能会影响哪一个作为后备。

## `geo`（基岩几何）- 1.21.11 中真正支持

该系统支持基岩几何的实用子集。

### 预期结构

- 带有 `minecraft:geometry` 的根（数组）
- 仅使用第一个元素
- 必须有 `bones`

### 纹理尺寸

阅读自：

1.`description.texture_width` / `description.texture_height` 
2. 旧版本后备：根 `texture_width` / `texture_height`

### 支持`bones`

使用的骨场：

- `name` 
- `parent` 
- `pivot` 
- `rotation` 
- `cubes`

### 支持`cubes`

使用的立方体字段：

- `origin` 
- `size` 
- `inflate` 
- `mirror` 
- `pivot`（每个立方体枢轴）
- `rotation`（每立方体旋转）
- `uv`

### 支持的 UV（2 种格式）

1.简单UV（经典基岩）：

```json
"uv": [0, 0]
```

2. 单面UV：

```json
"uv": {
  "north": { "uv": [0, 0], "uv_size": [4, 4] },
  "south": { "uv": [4, 0], "uv_size": [4, 4] },
  "up":    { "uv": [0, 4], "uv_size": [4, 4], "uv_rotation": 90 }
}
```

在每个面的 UV 中，系统使用：

- `uv` 
- `uv_size` 
- `uv_rotation` （或别名 `rotation` ）

### 基岩 -> 有力的兼容性说明

系统将坐标/旋转转换/镜像到系统空间：

- X 位置是镜像的
- X 和 Y 旋转被镜像（在地理/动画导入期间）

实用总结：

- 基岩导出的文件通常有效
- 但由于镜像/左手行为，微调可能仍需要测试

### 通常被忽略/不使用的内容

该系统不直接使用的常见基岩文件字段：

- `.geo.json` 内的 `item_display_transforms` 
- 编辑元数据
- `bones/cubes/uv` 之外的更多高级基岩功能

使用 `definition.display` 进行项目显示转换。

## `animations` (`*.animation.json`) - 1.21.11 中真正支持

动画系统接受基岩风格的格式并进行一些调整。

### 预期结构

```json
{
  "format_version": "1.8.0",
  "animations": {
    "idle_axo": {
      "animation_length": 2.0,
      "loop": true,
      "bones": { ... }
    }
  }
}
```

### 支持的剪辑级别字段

- `animation_length` 
- `loop`

`loop` 接受：

- 布尔值（`true` / `false`）
- 字符串（`"true"`，`"false"`）
- 特殊字符串：`"hold_on_last_frame"`

当 `loop = "hold_on_last_frame"` 时：

- 剪辑不循环
- 保留最后一帧

### 支持的骨骼轨迹

在 `animations.<clip>.bones.<bone>` 中：

- `rotation` 
- `position` 
- `scale`

每一项都可以是：

1. 固定数组（适用于 `0.0` ）
2. 具有时间关键帧的关键帧对象（ `"0.0"` 、 `"0.5"` 等）

### 支持的关键帧值

系统接受：

- 简单数组：`[x, y, z]` 
- 带有 `post` 的对象 
- 带有 `vector` 的对象 
- 带有 `pre` 的对象

示例（作品）：

```json
"position": {
  "0.0": { "post": [0, 0, 0], "lerp_mode": "catmullrom" },
  "0.5": { "post": [0, 1, 0], "lerp_mode": "catmullrom" }
}
```

### 重要限制：`lerp_mode`

系统：

- 接受对象
- 但目前忽略 `lerp_mode` 
- 并使用 `"linear"` 插值创建关键帧

如果导出 `catmullrom` ，它会接受，但系统不会在 `1.21.11` 中使用该曲线。

### 动画中的表达式（字符串）

`position` / `rotation` / `scale` 组件可以是：

- 数量
- 数字字符串（`"1.25"`）
- 可通过 `AnimationExpression` 编译的表达式

示例（取决于您的用例）：

```json
"rotation": {
  "0.0": ["0", "0", "0"],
  "0.5": ["query.anim_time * 10", 0, 0]
}
```

笔记：

- 如果字符串未编译为表达式，系统会尝试数字接受
- 如果两者都失败，则回退到 `0`

## 动画文件中的时间轴（效果）

系统仍然接受`timeline`并按时间收集字符串效果。

`1.21.11` 的版本说明：

- 来自 `.animation` 的时间轴粒子被禁用
- 定义粒子中的 JSON `on_animation` 是主要来源

实用总结：

- 文件中可能存在 `timeline`
- 但对于粒子，更喜欢`particles`中的`definition` + `on_animation`

## `bone_textures`（每个骨骼纹理）

允许您交换每个骨骼的纹理，而无需替换整个基础纹理。

### 接受的格式

### 1) 对象（地图）

```json
{
  "bone_textures": {
    "water": "minecraft:punchy/model_parts_items/textures/water",
    "fish": "minecraft:punchy/model_parts_items/textures/axos"
  }
}
```

### 2) 数组（在示例中大量使用）

```json
{
  "bone_textures": [
    {
      "texture": "minecraft:punchy/model_parts_items/textures/water",
      "bones": ["water"]
    },
    {
      "texture": "minecraft:punchy/model_parts_items/textures/baldes",
      "bones": ["bucket", "handle"]
    }
  ]
}
```

### 它如何在渲染器中解析

- 每个骨骼都使用其映射纹理（如果已定义）
- 否则它会通过层次结构继承/回退到基础纹理
- 渲染器考虑层次结构来解析每个骨骼的纹理

## `texture_anim` 和 `bone_texture_anim`（竖条纹理动画）

这些字段按帧对纹理进行动画处理（例如：水、熔岩）。

### `texture_anim`（全局默认）

应用为骨骼/纹理的默认值（有效时）：

- `frames` 
- `frametime` 
- `frame_height`

### `bone_texture_anim`（每个骨骼覆盖）

相同的格式，但每个骨骼：

```json
{
  "bone_texture_anim": {
    "water": {
      "frames": 32,
      "frametime": 2,
      "frame_height": 16
    }
  }
}
```

### 重要系统规则

为了使动画正常工作，渲染器验证：

- `frames > 1` 
- `frametime > 0` 
- 实际加载的纹理大小
- `texturePixelHeight == frame_height * frames`

如果高度不匹配，则忽略纹理动画。

这可以避免 UV 动画损坏。

## `bone_emission`（每骨骼发射）

控制每个骨骼的发光/发射（与粒子分开）。

＃＃＃ 格式

```json
{
  "bone_emission": {
    "lava": 100,
    "strength": 100,
    "blur": false,
    "clamp": true
  }
}
```

### 特殊键

- `strength` (别名: `intensity` , `brightness` ) -> 全球规模 `0..100` 
- `blur` -> 发射模糊
- `clamp` -> 发射渲染层钳位

### 骨钥匙

任何其他数字键都被视为骨骼强度：

- `0..100`

行为：

- `1..15`：基础发光
- `> 15`：额外的发光

## `bone_mirror`（动画导入镜像覆盖）

导入器已应用基岩 -> 系统镜像。

`bone_mirror` 的存在是为了修复特定骨骼应保留/删除部分镜像的情况。

### 接受的格式

### 1) 简单布尔值

```json
{
  "bone_mirror": {
    "meu_bone": false
  }
}
```

### 2) 每个方面对象

```json
{
  "bone_mirror": {
    "meu_bone": {
      "position": false,
      "rotation": true
    }
  }
}
```

笔记：

- `position` / `rotation` 上的 `false` 使系统“撤消”导入期间应用的镜像的一部分
- 这是一个微调工具；仅当骨骼镜像不正确时才使用它

## `disable_physics_bones` / `disable_pendulum_bones`

不应受到某些项目物理影响的骨骼列表（钟摆/物理增量）。

可以定义：

- 在 `definition` 中（该项目的全局）
- 在活动的 `modelPartsAnimation` 条目中（每个状态动态）

例子：

```json
{
  "disable_pendulum_bones": ["fish"]
}
```

系统详细信息：

- 活动的 `modelPartsAnimation` 条目可以通过 `disable_physics_bones` 覆盖此行为

## `camera_transparent_bones` / `inside_visible_bones`

当相机进入模型内部时，以特殊透明度/可见性行为渲染的骨骼列表。

例子：

```json
{
  "camera_transparent_bones": ["inside", "water"]
}
```

系统详细信息：

- 考虑层次结构（如果列出了祖先，则后代可以继承行为）

## `physicsFeedback`（和别名）

接受的字段：

- `physicsFeedback` 
- `fallingFeedBack`（旧版拼写错误）
- `fallingFeedback`

在 `1.21.11` 中：

- 该标志用于启用类似蝾螈模型的物理反馈（`axolModel`）
- puffer 在渲染器中有自己专用的状态/管道集成

真实示例（`Refined Buckets`）：

```json
{
  "items": ["minecraft:pufferfish_bucket"],
  "physicsFeedback": true,
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_puffer.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## 模型零件中的粒子 `definition` (JSON) [推荐]

模型部件支持直接在 `definition` 中声明的粒子，使用粒子文档中记录的相同字段。

接受的顶级粒子场：

- `particle` 
- `particles` 
- `particle_effects` 
- `particle_emission` 
- `particleEmission`

### 当前推荐 (1.21.11)

通过 `definition` + `on_animation` (JSON) 使用粒子，因为：

- `.animation` 中的时间轴粒子在当前系统中被禁用

### 示例：`water` 骨骼上的水发光

```json
{
  "items": ["minecraft:water_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_water.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes",
  "bone_textures": [
    {
      "texture": "minecraft:punchy/model_parts_items/textures/water",
      "bones": ["water"]
    }
  ],
  "particles": [
    {
      "type": "minecraft:end_rod",
      "bone": "water",
      "rate": 6,
      "life": 0.8,
      "size": 0.02,
      "size_end": 0.0,
      "alpha": 0.8,
      "alpha_end": 0.0,
      "fullbright": true,
      "tint": [0.45, 0.85, 1.0]
    }
  ]
}
```

### 示例：在动画定时突发 (`on_animation`)

```json
{
  "items": ["minecraft:milk_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_milk.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes",
  "animations": [
    "minecraft:punchy/model_parts_items/animations/bucket_milk.animation.json"
  ],
  "particles": [
    {
      "type": "minecraft:crit",
      "bone": "milk",
      "count": 10,
      "chance": 1.0,
      "spread": [0.03, 0.03, 0.03],
      "on_animation": {
        "name": "drink_milk",
        "timecode": 1.58
      }
    }
  ]
}
```

### 示例：具有世界触发器的粒子

```json
{
  "particles": [
    {
      "type": "minecraft:splash",
      "bone": "water",
      "rate": 8,
      "triggers": {
        "swimming": true
      }
    }
  ]
}
```

笔记：

- 粒子 `triggers` 由粒子系统评估
- 这与 `modelPartsAnimation` 触发器是分开的

## `compat` + 模型部件（它们如何协同工作）

模型部件不会替换 `compat` ；它们相辅相成。

典型用法（如 `Refined Buckets` ）：

- `compat.json` 句柄：
- 物品/手臂变形
- 物理学（钟摆/生物物理学）
- 手臂自定义动画（不是基岩模型剪辑选择）

- `definition` 句柄：
- 模型零件的地理/纹理/动画
- `modelPartsAnimation`（模型剪辑）
- 每骨骼纹理/发射/粒子

### 实用规则

使用 `compat` 表示“手如何握住物品”。

使用 `definition` 表示“3D 项目模型的行为方式”。

## 完整示例（简化）

```json
{
  "items": ["minecraft:milk_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_milk.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes",
  "animations": [
    "minecraft:punchy/model_parts_items/animations/bucket_milk.animation.json"
  ],

  "bone_textures": [
    {
      "texture": "minecraft:punchy/model_parts_items/textures/baldes",
      "bones": ["handle", "outside", "bottom", "inside", "top"]
    },
    {
      "texture": "minecraft:punchy/model_parts_items/textures/milk",
      "bones": ["milk"]
    }
  ],

  "bone_texture_anim": {
    "milk": {
      "frames": 32,
      "frametime": 2,
      "frame_height": 16
    }
  },

  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_axo",
      "disable_walk_on_water_animation": true,
      "disable_rain_dry_out": true
    },
    {
      "type": "useDrink",
      "name": "drink_milk",
      "skip_blend_in": true,
      "skip_blend_out": true
    }
  ],

  "particles": [
    {
      "type": "minecraft:cloud",
      "bone": "milk",
      "on_animation": {
        "name": "drink_milk",
        "timecode": 1.4
      },
      "count": 4,
      "spread": [0.02, 0.02, 0.02],
      "alpha": 0.8,
      "alpha_end": 0.0
    }
  ]
}
```

## 故障排除（模型零件）

###“没有任何渲染”

清单：

- 存在 `items` / `item`
- 有效的 `geo` 
- 有效的 `texture` 
- 文件位于 `assets/<ns>/punchy/model_parts_items/definitions/*.json` 下 
- 包重新加载（`F3 + T`）

###“模型出现，但没有动画”

- `animations` 指向正确的文件
- 动画文件中存在剪辑
- `modelPartsAnimation` 有一个 `type` 系统实际使用（ `idle` 、 `useItem` 、 `useDrink` 、 `mining` 、 `falling` 等）
- 剪辑名称存在于 `name` / `animation` / `var_1` 中

###“动画存在，但剪辑无法播放”

- 对于左手，测试 `_left` 后缀和无后缀的剪辑
- 检查条目触发器（ `inside_water` 、 `weather_detection` 等）
- 检查条目内的本地 `items` 过滤器（如果使用）

###“动画纹理没有动画”

- 检查 `frames` 、 `frametime` 、 `frame_height` 
- 检查实际纹理高度：必须匹配 `frame_height * frames` 
- 检查骨骼是否映射到 `bone_textures` / `bone_texture_anim`

###“动画定时粒子不触发”

- 在 `definition` 中使用 `particles` ，而不是在 `.animation` 中使用时间线（在 `1.21.11` 中禁用时间线粒子）
- 根据实际剪辑名称检查 `on_animation.name`
- 检查 `timecode` 
- 首先在没有触发器的情况下进行测试（`rate`）以验证生成/基地

###“地理显示转换不适用”

- `.geo`中的`item_display_transforms`在出口商中很常见，但本系统使用`definition.display` 
- 如果 `display` 不存在，渲染器使用普通变换

## 限制和重要行为 (1.21.11)

- `.animation` 中的时间轴粒子在当前系统中被禁用。
- 基岩关键帧中的 `lerp_mode` 被忽略（系统在导入的关键帧上使用线性）。
- `definition.display` 是模型零件渲染器的官方显示转换路径。
- 无效的 `definition` （缺少 `items` 、 `geo` 或 `texture` ）被静默丢弃。
- 未知的键通常会被默默地忽略。

