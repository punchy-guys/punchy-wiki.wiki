<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Specific-Animation-&-More-Tuning-System-ZH-CN">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-ZH-CN">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Punchy 模型部件指南

模型部件 (Model Parts) 是普通的物品 JSON 模型，Punchy 会在您手持物品时渲染它们。如果骨骼名称与您的动画片段匹配，您可以对它们进行动画处理。

## 快速设置
### 1. 创建映射文件
在以下位置创建一个以 `rp_geo_map.json` 结尾的 JSON 文件：
```
assets/<namespace>/punchy/
```

### 2. 将物品映射到模型
在映射条目中使用 `model`。

目标格式
* `namespace:item/<item_id>`
* 示例 `minecraft:item/end_crystal`

模型格式
* 完整 ID `mymod:models/item/end_crystal.json`
* 简短 ID `mymod:item/end_crystal`

示例 `rp_geo_map.json`:
```json
{
  "mappings": [
    {
      "target": "minecraft:item/end_crystal",
      "model": "minecraft:item/end_crystal"
    }
  ]
}
```

### 3. 创建模型文件
将模型放在这里：
```
assets/<namespace>/models/item/<model_name>.json
```

### 4. 添加纹理
纹理使用物品图集。将它们放在这里：
```
assets/<namespace>/textures/item/
```

### 5. 重新加载
在游戏中按 `F3 + T`。

## 模型规则
* 模型必须包含 `elements`，否则会被忽略。
* `groups` 变为骨骼。如果您不使用组，元素名称变为骨骼。
* 支持非 16x16 纹理的 `texture_size`。
* 使用标准物品图集。

## 照明选项
在模型 JSON 中为每个 `element` 添加这些选项。

### light_emission
范围 0 到 17。越高越亮。

### world_light
如果为真 (true)，该元素有助于光影的手持光源。
这不会在世界中产生真正的光。

示例
```json
{
  "from": [1, 1, 1],
  "to": [3, 3, 3],
  "light_emission": 12,
  "world_light": true,
  "faces": { }
}
```

## 光影说明
* 手持光源取决于 Iris 和像 Dynamic Handlight 这样的光影选项。
* 如果光影关闭，`world_light` 没有效果。
* `light_emission` 仍然影响亮度。

## 故障排除
* 模型未显示。检查映射文件位置和模型 ID。
* 无动画。骨骼名称必须与您的动画片段匹配。
* 无手持光源。确保至少有一个元素具有 `world_light: true` 并且已启用光影。
