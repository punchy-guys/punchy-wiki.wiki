<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-ZH-CN">⬅️</a></td>
<td align="center"><a href="Model-Parts-Bedrock-Items-System-API-ZH-CN">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>

<div align="center"> 
 <table> 
 <tr> 
 <td align="center"> <a href="Home"> 🏠 </a> </td> 
 <td align="center"> <a href="#idtop"> ⬆️ </a> </td> 
 <td align="center"> <a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-EN-US"> ⬅️ </a> </td> 
 <td align="center"> <a href="Model-Parts-Bedrock-Items-System-API-EN-US"> ➡️ </a> </td> 
 </tr> 
 </table> 
 </div>

本指南解释了如何使当前 Punchy 管道中的桶生物的物理效果正确发挥作用。

当前代码状态：
- Axolotl：使用 `BedrockAxolPhysicsStateMachine` 并需要 axolotl 模型检测。
-河豚：使用`BedrockPufferPhysicsStateMachine`并且需要河豚模型检测。
- 其他生物：还没有专用的状态机（需要实现）。

## 1. 定义（JSON）

在 `model_parts_items/definitions/<your_model>.json` 中，设置：

```json
{
  "physicsFeedback": true
}
```

解析器接受的关键兼容性：
- `physicsFeedback`（推荐）
- `fallingFeedBack`（旧版）
- `fallingFeedback`（旧版）

注意：
- 对于蝾螈，应用物理需要 `physicsFeedback: true`。
- 对于河豚，检测当前与已解析的河豚模型相关联，但保留 `physicsFeedback: true` 以便将来保持一致性。

## 2. 骨骼结构 - 蝾螈

预期名称（区分大小写）：
- `fish` 
- `head` 
- `top_gills` 
- `left_gills` 
- `right_gills` 
- `body` 
- `legs_front` 
- `legs_rear` 
- `leg1` 
- `leg2` 
- `leg4` 
- `leg5` 
- `tail`

重要合同：
- `head` 必须是鳃/视觉头结构的父级以避免漂移。
- `body` 必须是主要躯干和腿部结构的父级。
- `leg1` / `leg2` / `leg4` / `leg5` 是高处坠落时用于抬起姿势的手臂/腿。
- `tail` 不应接收攻击性的孤立物理；它应该通过等级制度跟随身体。

## 3. 骨骼结构 - 河豚

河豚检测的预期碱基名称：
- `fish`（鱼体的根）
- `body` 
- `left_fin` 或 `fin_left` 
- `right_fin` 或 `fin_right`

推荐：
- 使用 `fish` 作为河豚的根（身体+鳍+额外的部分作为孩子）。
- 将鳍放在单独的骨头中，以便它们可以接收“小手臂”式的反馈。

## 4. 正确的层次结构（避免“松散的骨头”）

实用规则：
- 需要“粘住”的所有东西都必须是移动骨骼的子代。

示例：
- Axolotl：鳃应该是 `head` 的子代。
- 蝾螈：腿和尾巴应该遵循`body` /身体链。
- 河豚：根据您的地理位置，鳍应该是鱼链的子项（`fish` / `body`）。

如果当父母移动时孩子看起来僵住了：
- 检查 `.geo.json` 中的父项 
- 检查您是否正在为平行骨骼而不是真正的父骨骼设置动画

## 5. 单独的生物与桶

水桶不能继承该生物的物理特性。

最佳实践：
- 桶骨骼应使用自己的名称（ `bucket` 、 `water` 、 `handle` 等）。
- 生物骨骼应保持独立（ `fish` 、 `head` 、 `body` 、 `legs` 等）。
- 在 `bone_textures` 中，分别声明生物骨骼和桶骨骼。

## 6. 快速调试清单

1. `definitions` 有 `physicsFeedback: true` 。
2. 该项目解析为该定义（正确的项目/CMD）。
3. 骨骼名称 100% 完全匹配（大小写重要）。
4. 层次结构正确（子级附加到右父级）。
5. 您要移动的骨骼实际上具有立方体或具有渲染立方体的子级。
6.与活动动画中的`disable_physics_bones`不存在冲突。
7. 对于 axolotl：确认当前 geo 中存在 `head` / `body` / `legs`。
8. 对于河豚：确认可检测到的 `fish` + `body` + 鳍。

## 7. 每个生物的预期行为

蝾螈：
- 跳跃/坠落/着陆反馈。
- 在高处坠落时，手臂逐渐举起。
- 相机反应和行走行为集成在状态机中。

河豚：
- 更多“果冻状/有弹性”的反馈。
- 鳍的反应就像四肢一样。
- 跳跃/坠落/着陆和相机/行走反应在状态机中处理。