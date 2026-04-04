<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Model-Parts-Bedrock-Items-System-API-ZH-CN">⬅️</a></td>
<td align="center"><a href="Home">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>

<div align="center"> 
 <table> 
 <tr> 
 <td align="center"> <a href="Home"> 🏠 </a> </td> 
 <td align="center"> <a href="#idtop"> ⬆️ </a> </td> 
 <td align="center"> <a href="Model-Parts-Bedrock-Items-System-API-EN-US"> ⬅️ </a> </td> 
 <td align="center"> <a href="Home"> ➡️ </a> </td> 
 </tr> 
 </table> 
 </div>

Punchy 模型零件/基岩物品使用的粒子系统的文档。

本文档描述了 Punchy 模型零件/基岩物品的 JSON 粒子 API（低代码）。
这里的重点是资源包创作（道具、格式、示例和预期行为），重点关注公共 API 行为和 JSON 创作。

## 在哪里配置

### 定义（项目 JSON）

典型文件：

- `assets/.../model_parts_items/definitions/*.json`

定义 JSON 中接受的字段：

- `particle` 
- `particles` 
- `particle_effects` 
- `particle_emission` 
- `particleEmission`

上面的每个字段接受：

- 完整字符串：`"particle(type=minecraft:smoke, ...)"` ，
- 带有 `=` 的简写字符串：`"type=minecraft:smoke, bone=fogo"` ，
- 普通粒子 ID 字符串：`"minecraft:smoke"` ，
- JSON 对象，
- 与上述任意组合的混合阵列。

## 定义中接受的格式（JSON 对象）

示例对象：

```json
{
  "type": "minecraft:flame",
  "bone": "fogo",
  "rate": 8,
  "count": 1,
  "triggers": { "mining": true }
}
```

该对象直接被 API 接受（不需要手动编写字符串）。

### 对象格式的重要规则

- `enabled: false` 禁用整个条目（它被忽略）。
- 原始值（`string`、`number`、`boolean`）直接转换。
- 接受的矢量格式：
- 3值数组`[x, y, z]` 
- 对象 `{ "x": ..., "y": ..., "z": ... }` 
- `triggers`（对象）进行特殊处理并生成 `trigger_*` 令牌。
- `on_animation` （对象）进行特殊处理并生成 `on_animation_name` / `on_animation_timecode` 。

### 对象格式中忽略的字段（定义）

在定义对象格式中，这些字段被有意忽略：

- `emissive_strength` 
- `emission_strength` 
- `emissive_blur` 
- `emission_blur` 
- `emissive_clamp` 
- `emission_clamp`

笔记：

- 这适用于定义中的 `JSON object` 条目
- 为了保持创作简单和低噪音，更喜欢 JSON/compat 流程

## 发射如何工作（定义）

对于定义中声明的粒子：

- `triggers` 控制何时允许发射
- `emit_for` / `duration` 限制发射器总寿命
- `emit_interval` 优先于 `rate` 
- `rate` 使用累加器（与 FPS 无关）
- 没有 `rate` 和 `emit_interval` ，它每个tick最多发出一次（当触发器匹配时）

实用总结：

- `rate`：“每秒 x 个粒子”
- `emit_interval`：“每 x 秒发射一次”
- 没有两者：“基于蜱”

## 支持的属性（定义/兼容 JSON）(1.21.11)

以下是 API 支持的 props 的完整参考。

## 1) 生成/发射目标

### `type`

- 粒子类型（ `minecraft:smoke` 、 `minecraft:flame` 等）
- 默认：`minecraft:crit`

### `bone`

- 参考骨骼/模型零件名称
- 如果通用项目兼容性为空，有几种情况会退回到项目中心

### `target` / `emit_target`

定义粒子产生位置的快捷方式（主要用于定义/项目渲染）：

- `bone` 
- `item_center` 
- `face:<direction>` （例如：`face:north` ）
- `faces:all`（随机面孔）

示例（定义/兼容 JSON）：

```json
{
  "particles": [
    { "type": "minecraft:crit", "target": "item_center" },
    { "type": "minecraft:smoke", "target": "face:up" },
    { "type": "minecraft:flame", "target": "faces:all" }
  ]
}
```

### `target_type` / `emit_target_type`

与 `target` 相同的想法，但明确/单独。

接受的值（包括别名）：

- `bone` 
- `item_center` (`center`, `item`)
- `face_center` (`face`)
- `all_faces` (`faces`)

### `target_face` / `face` / `direction` / `dir`

当 `target_type=face_center` 时使用的面。

接受的指示：

- `north` / `n` 
- `south` / `s` 
- `east` / `e` 
- `west` / `w` 
- `up` / `u` / `top` 
- `down` / `d` / `bottom`

## 2) 计数和机会

### `count` / `burst`

- 每次排放事件的基本金额
- 默认：`1` 
- 钳位：`0..120` 
- 注意：最终值遵循 `ease + t` 因子（根据视觉上下文进行比例调整）

### `chance`

- 事件发出的机会
- 默认：`1.0` 
- 钳位：`0..1`

示例（定义/兼容 JSON）：

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "count": 6,
      "chance": 0.25
    }
  ]
}
```

## 3) 位置/扩散/速度

### `offset`

- 生成原点偏移量 (vec3)
- 默认：`0:0:0`

### `spread`

- 应用于生成的随机分布（部分应用于速度）
- 默认：`0:0:0`

笔记：

- `spread` 影响完整生成位置
- 并且还通过 `0.25` 因素影响速度

### `velocity`

- 初始速度（vec3）
- 乘以 `eased` 因子 (`ease + t` )
- 默认：`0:0:0`

示例（定义/兼容 JSON）：

```json
{
  "particles": [
    {
      "type": "minecraft:smoke",
      "offset": [0, 0.05, 0],
      "spread": [0.01, 0.02, 0.01],
      "velocity": [0, 0.03, 0]
    }
  ]
}
```

## 4) 地方排放宽松（事件规模）

### `ease`

- 用于根据 `t` 计算 `eased` 因子的曲线 
- 默认：`linear`

实现的曲线：

- `linear` 
- `ease_in_quad` 
- `ease_out_quad` 
- `ease_in_out_cubic`

任何其他名称：

- 回到线性行为（没有错误）

### `t`

- `ease` 使用的 `0..1` 参数 
- 默认：`1.0` 
- 钳位：`0..1`

实际使用：

- 控制事件强度（计数/速度/等）而不改变系统逻辑

## 5) 随时间的排放（速率/间隔/持续时间）

### `rate` / `rate_per_sec` / `pps`

- 每秒发射率
- 默认：`0` 
- 钳位：`0..120`

### `emit_interval` / `emit_every_seconds` / `interval_seconds` / `spawn_every_seconds`

- 发射之间的固定间隔（秒）
- 默认：`0` 
- 钳位：`0..60`

### `emit_for` / `duration`

- 最大发射器持续时间（秒）
- 默认：`0`（无额外限制）
- 钳位：`0..30`

### `emit_ease`

- 发射器寿命期间的发射斜坡曲线
- 使用与 `ease` 相同的曲线名称 
- 与活动发射器更相关（例如：与动画时间相关的发射）

### `emit_full_anim` / `emit_full_animation` / `full_anim` / `full_animation`

- 如果适用，将发射延长到整个动画持续时间
- 当发射取决于动画时间时最有用

注意（定义）：

- 在被动定义发射器中，`emit_ease` / `emit_full_animation` 不是主要机制
- 连续行为主要由 `rate` 、 `emit_interval` 、 `triggers` 、 `emit_for` 驱动

## 6) 粒子寿命和视觉效果

### `life` / `lifetime`

- 粒子寿命（以秒为单位）
- 默认：`1.1` 
- 钳位：`0.05..60`

### `size`

- 初始尺寸
- 默认：`0.028` 
- 钳位：`0.001..2.0`

### `size_end`

- 最终大小（使用 `ease` 在生命周期内插值）
- 默认：`0.006` 
- 钳位：`0..2.0`

### `alpha`

- 初始阿尔法
- 默认：`0.95` 
- 接受 `0..1`（正常）和 `0..255`（自动转换）
- 最终钳位：`0..1`

### `alpha_end`

- 最终阿尔法
- 默认：`0.0` 
- 接受 `0..1`（正常）和 `0..255`（自动转换）
- 最终钳制：`0..1`

### `drag`

- 每刻度拖动（增量时间调整）
- 默认：`0.93` 
- 钳位：`0..1.2`

实用规则：

- `< 1.0` 速度减慢
- `= 1.0` 无拖动
- `> 1.0` 加速（看起来爆炸）

### `gravity`

- Y轴模拟重力
- 默认：`0.0` 
- 钳位：`-2..2`

笔记：

- 正值向上移动（添加 Y）
- 负值向下移动

## 7) 照明/亮度/发射

### `fullbright` / `full_bright`

- 启用全亮度照明
- 默认：`true`

### `full_day_light` / `fulldaylight` / `day_fullbright` / `daylight_fullbright`

- 仅在白天（0..12000）在带天窗的尺寸中强制全亮
- 默认：`false`

### `light_percent` / `light_pct` / `light` / `brightness_percent`

- 将世界采样的照明与全亮混合在一起
- 内部默认值：`-1`（未设置）
- 提供时夹紧：`0..100`

示例：

- `light_percent=0` -> 仅世界照明
- `light_percent=50` -> 50% 混合
- `light_percent=100` -> 全亮

### `emissive_strength` / `emission_strength` / `emissive` / `strength`

- 发射叠加强度
- 默认：`100` 
- 钳位：`0..100`

### `emissive_blur` / `emission_blur` / `blur`

- 启用额外的发射模糊发光
- 默认：`false`

### `emissive_clamp` / `emission_clamp` / `clamp`

- 发射渲染层的钳位控制
- 默认：`true`

笔记：

- 额外的发​​射覆盖仅在启用 `fullbright` （或活动 `full_day_light` ）且 `light_percent` 不限制亮度低于 ~100 时显示

## 8) 颜色和纹理

### `texture`

- 自定义粒子纹理
- 接受 `namespace:path` 
- 可以是直接路径或部分路径

示例：

- `minecraft:particle/flame` 
- `minecraft:textures/particle/flame.png` 
- `minecraft:punchy/particles/blue_glow`

### `tint` / `color` / `rgb`

- 乘法颜色（`0..1`范围内的vec3）
- 每通道钳位：`0..1`

示例（定义/兼容 JSON）：

```json
{
  "particles": [
    {
      "type": "minecraft:smoke",
      "tint": [0.2, 0.7, 1.0]
    }
  ]
}
```

### 纹理分辨率顺序

当提供 `texture` 时：

1.尝试直接路径（`namespace:path(.png)`）
2.尝试`namespace:textures/<path>.png` 
3.尝试`namespace:textures/particle/<path>.png` 
4. 以 `particle/...` -> `textures/particle/...` 开头的路径的额外兼容性

如果不存在，它将保留显式 id 作为后备（如果需要，添加 `.png`）。

当未提供 `texture` 时：

1.尝试`assets/<ns>/particles/<type>.json`并使用第一个纹理
2.尝试`textures/particle/<type>.png` 
3.尝试`textures/particle/<type>_0.png` 
4.按名称启发式回退（`soul`、`smoke`、`campfire/ash`）
5.最后的后备：默认火焰纹理

### 自动调色（特殊情况）

如果未定义 `tint`：

- 一些熔岩粒子类型（ `falling_lava` 、 `landing_lava` 等）获得自动色调
- 否则它保持白色（`1,1,1`）

## 9）轨道运动（轨道）

### `motion` / `movement` / `motion_mode`

价值观：

- `linear`（默认）
- `orbit`

接受的别名：

- `default`，`drag` -> `linear` 
- `orbital`，`circle` -> `orbit`

### `motion_space` / `orbit_space`

- `orbit_axis` 和 `orbit_center` 使用的空间 
- 默认：`bone`

### `orbit_radius` / `radius`

- 轨道半径
- 钳位：`0..4`

### `orbit_speed` / `angular_speed`

- 角速度（以 rad/tick 形式应用）
- 钳位：`-20..20`

### `orbit_axis` / `axis`

- 轨道轴（vec3）
- 默认：`0:1:0`

### `orbit_phase` / `phase`

- 初始阶段（以度为单位）
- 无夹具（浮动）

### `orbit_center` / `center_offset` / `motion_center`

- 轨道中心偏移（vec3）
- 添加到排放中心

示例（定义/兼容 JSON）：

```json
{
  "particles": [
    {
      "type": "minecraft:end_rod",
      "bone": "fogo",
      "motion": "orbit",
      "orbit_radius": 0.05,
      "orbit_speed": 2.0,
      "orbit_axis": [0, 1, 0],
      "orbit_phase": 90,
      "rate": 10,
      "life": 0.8
    }
  ]
}
```

## 10) 触发器（定义和标记样式字段）

您可以使用以下方式配置触发器：

- JSON 中的直接字段（ `trigger_jump=true` 等）
- 定义 JSON 中的 `triggers` 对象

### 支持的触发器

- `jump`（脉冲）
- `landing`（脉冲）
- `walking`（连续）
- `sprinting`（连续）
- `swimming`（连续）
- `falling` （连续，可选 `min_blocks` ）
- `attacking`（脉冲）
- `useItem`（连续，每手使用该物品）
- `mining`（混合：连续+脉冲）
- `biome`（连续过滤器）

### 通用触发器别名 (API)

- `trigger_jump`，`jump` 
- `trigger_landing`，`landing` 
- `trigger_walking` 、 `walking` 、 `walkgin` （支持拼写错误别名）
- `trigger_sprinting`，`sprinting` 
- `trigger_swimming` 、 `swimming` 、 `swiming` （支持拼写错误别名）
- `trigger_falling`，`falling` 
- `trigger_attacking`、`attacking`、`attack` 
- `trigger_use_item`、`trigger_useitem`、`use_item`、`useitem` 
- `trigger_mining`，`mining`

### `falling` 具有最小块数

在 `triggers` 对象中，接受：

```json
"triggers": {
  "falling": { "min_blocks": 3 }
}
```

对象中接受的 `min_blocks` 别名：

- `min_blocks` 
- `minBlocks` 
- `min_height` 
- `minHeight` 
- `min`

### `biome` 接受的格式

公认：

- 字符串：`"minecraft:badlands"` 
- 数组：`["minecraft:badlands", "#minecraft:is_overworld"]` 
- 单一生物群系对象：`{ "name": "minecraft:badlands" }` 
- 列表对象：`{ "names": ["minecraft:badlands"] }` 
- 别名列表对象：`{ "biomes": ["minecraft:badlands"] }`

还支持带有 `#` 的生物群系标签。

### `trigger_mode` / `trigger_logic` / `triggers_mode` / `triggers_logic`

控制触发器的组合方式：

- 默认值：`ALL`（所有配置的触发器必须匹配）
- `any` / `or` ：任何配置的触发器都可以匹配

示例（定义/兼容 JSON）：

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "trigger_walking": true,
      "trigger_sprinting": true,
      "trigger_mode": "any"
    }
  ]
}
```

## 11）动画触发器（`on_animation`）

支持动画名称+时间码触发。

### 接受的 JSON 形式（推荐）

字符串字段中的缩写形式：

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "on_animation": "nome_da_animacao@0.25"
    }
  ]
}
```

或者分成直接字段：

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "on_animation_name": "nome_da_animacao",
      "on_animation_timecode": 0.25
    }
  ]
}
```

接受的别名：

- `on_animation_name` / `trigger_animation_name` / `animation_name` 
- `on_animation_timecode` / `trigger_animation_timecode` / `animation_timecode` / `timecode` 
- `on_animation` / `trigger_on_animation`

### 定义中接受的对象形式

```json
"on_animation": {
  "name": "mining_forward",
  "timecode": 0.15
}
```

笔记：

- 比较当前动画剪辑名称（不区分大小写）
- 支持循环剪辑（系统处理时间环绕）
- 表现为脉冲触发（不连续）

## 12) 高级道具（通常仅用于微调）

这些道具存在并受支持，但是是高级的：

### `ignore_model_rotation_for_emit` / `ignore_model_rotation` / `emit_ignore_model_rotation` / `no_model_rot_emit`

- 默认：`true` 
- 影响在现有管道中应用偏移/发射中心方向的方式
- 当物品旋转导致视觉漂移时可以提供帮助

### `synthetic_world_local` / `fake_world_local` / `pseudo_world_local`

- 默认：`true` 
- 局部空间视觉稳定性的特殊模式（特别是在某些相机/着色器场景中）

### `lock_in_model` / `lock_model` / `pinned_in_model`

- 默认：`false` 
- 当 `true` 时，粒子被锁定到模型/物品（没有相机/世界漂移）。
- 动态模拟被禁用：
  - 无 `velocity` / `drag` / `gravity` 动议
  - 无轨道
  - 无 `size_end` / `alpha_end` 插值
  - 没有基于帧的纹理动画
- `life` 实际上变得无关紧要（粒子在发射器生命周期内保持持久状态）。
- 如果 `rate` 和 `emit_interval` 均未配置，则发射器将执行一次生成（不会每刻重生成）。

### `world_preview_behind_local` / `world_layer_behind_local` / `world_behind_local` / `release_preview_layer`

- 默认：`true` 
- 控制本地层后面的世界通行证预览（高级视觉行为）

### `world_preview_bias` / `world_layer_bias` / `behind_local_bias` / `release_preview_bias`

- 内部默认值：`0.0015` 
- 钳位：`0..0.05`

笔记：

- 该组为高级配置
- 在当前的 `1.21.11` 管道中，部分延迟发布/世界预览流程被简化/禁用以避免漂移
- 仅当您要修复视觉伪影时才使用这些

## 重要的默认值（快速摘要）

- `type = minecraft:crit` 
- `count = 1` 
- `chance = 1.0` 
- `ease = linear` 
- `t = 1.0` 
- `life = 1.1` 
- `size = 0.028` 
- `size_end = 0.006` 
- `alpha = 0.95` 
- `alpha_end = 0.0` 
- `drag = 0.93` 
- `gravity = 0.0` 
- `fullbright = true` 
- `offset_space = bone` 
- `velocity_space = world` 
- `motion_mode = linear` 
- `motion_space = bone` 
- `orbit_axis = 0:1:0`

## 示例

### 示例 1：骨头上的简单烟雾（定义/兼容 JSON）

```json
{
  "particles": [
    {
      "type": "minecraft:smoke",
      "bone": "fogo",
      "rate": 18,
      "count": 1,
      "life": 1.2,
      "size": 0.03,
      "size_end": 0.01,
      "alpha": 0.95,
      "alpha_end": 0.0,
      "drag": 0.93,
      "gravity": -0.01,
      "offset": [0, 0, 0],
      "spread": [0.01, 0.01, 0.01]
    }
  ]
}
```

它的作用：

- 持续冒烟
- 每个粒子的产生具有一定的随机性（`spread`）
- 粒子随着时间的推移逐渐消失和缩小

### 示例 2：带有挖掘触发器的自定义蓝色发光（定义对象）

```json
{
  "particles": [
    {
      "type": "minecraft:falling_lava",
      "bone": "fogo",
      "rate": 10,
      "count": 1,
      "fullbright": true,
      "texture": "minecraft:punchy/particles/blue_glow",
      "tint": [0.25, 0.55, 1.0],
      "triggers": {
        "mining": true
      }
    }
  ]
}
```

它的作用：

- 仅当 `mining` 处于活动状态时发出
- 使用自定义纹理
- 将粒子着色为蓝色

### 示例 3：仅在更高的跌落后才产生灰尘

```json
{
  "particles": [
    {
      "type": "minecraft:campfire_cosy_smoke",
      "target": "item_center",
      "rate": 8,
      "count": 1,
      "triggers": {
        "falling": { "min_blocks": 3 }
      }
    }
  ]
}
```

它的作用：

- 小跌落时不会激活
- 跌倒超过阈值后开始发射

### 示例 4：在确切的动画时刻触发

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "count": 8,
      "chance": 1.0,
      "on_animation": {
        "name": "attack_right",
        "timecode": 0.12
      }
    }
  ]
}
```

它的作用：

- 在动画时间/帧处发出爆发
- 适合碰撞火花、切割灰尘等。

### 示例 5：围绕项目中心旋转

```json
{
  "particles": [
    {
      "type": "minecraft:end_rod",
      "target": "item_center",
      "rate": 6,
      "life": 0.8,
      "motion": "orbit",
      "orbit_radius": 0.05,
      "orbit_speed": 3.0,
      "orbit_axis": [0, 1, 0],
      "orbit_phase": 45,
      "fullbright": true,
      "tint": [0.5, 1.0, 0.9]
    }
  ]
}
```

## 实用的工作流程技巧

1.从简单开始：
- `type`、`bone/target`、`rate`、`life`、`size`、`alpha`

2.然后添加动作：
- `offset`、`spread`、`velocity`

3. 然后完善视觉效果：
- `texture`、`tint`、`fullbright`、`light_percent`

4. 然后才能使用高级功能：
- `motion=orbit` 
- `trigger_mode=any` 
- `on_animation` 
- 高级视觉兼容道具

## 故障排除

###“什么也没出现”

清单：

- 有效的 `type` （`minecraft:smoke` 等）
- `count > 0` 
- `chance > 0` 
- `alpha > 0` 和 `size > 0` 
- 触发条件确实发生
- 使用 `F3 + T` 重新加载包

###“触发器不触发”

- 确认您使用的是`triggers`（对象）还是`trigger_*`（直接字段）
- 如果使用多个触发器，请记住默认值为 `ALL` 
- 测试`trigger_mode=any` 
- 对于 `attacking` ，您需要一个有效的可损坏目标
- 对于 `useItem` ，您必须主动使用某个项目（持有使用）
- 对于 `mining` ，您需要活跃的挖掘状态/瞄准一个块

###“自定义纹理不显示”

- 使用完整命名空间路径进行测试
- 检查 `.png` 
- 确认 `assets/<namespace>/...` 下的文件位置 
- 尝试显式 `textures/particle/...`

###“发射/亮度看起来不对”

- `fullbright` 控制了很多最终结果
- `light_percent` 可以限制亮度（例如：50）
- 定义中的 `emissive_*` 对象字段被忽略（首选 JSON 中的 `fullbright` / `light_percent` 以减少噪音）