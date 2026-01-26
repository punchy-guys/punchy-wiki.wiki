<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Model-Parts-Guide-ZH-CN">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# 资源包模型和 Geo 映射

本页面仅涵盖 Geo 映射。关于模型部件，请使用模型部件指南。

## 这有什么用
Punchy 可以将物品映射到您包中的 Bedrock geo 模型，以便可以渲染和动画化它们。

## 文件和文件夹
像这样放置文件：
```
your-resourcepack/
  assets/
    <namespace>/
      punchy/
        rp_geo_map.json
      geo/
        my_item.geo.json
```

注意
* 映射文件可以有任何以 `rp_geo_map.json` 结尾的名称。
* 文件必须在 `assets/<namespace>/punchy/` 内。

## 映射格式
在 `mappings` 内部使用 `geo`。

目标格式
* `namespace:item/<item_id>`
* 示例 `minecraft:item/diamond_sword`

Geo 格式
* 示例 `mymod:geo/diamond_sword.geo.json`

示例
```json
{
  "mappings": [
    {
      "target": "minecraft:item/diamond_sword",
      "geo": "mymod:geo/diamond_sword.geo.json"
    }
  ]
}
```

## 按附魔的有条件映射
当物品有附魔时，您可以交换 geo 模型。
使用带有完整 ID 的 `require_enchant`。

顺序很重要。将最具体的条目放在最前面。

示例
```json
{
  "mappings": [
    {
      "target": "minecraft:item/diamond_sword",
      "geo": "mymod:geo/diamond_sword_fire.geo.json",
      "require_enchant": "minecraft:fire_aspect"
    },
    {
      "target": "minecraft:item/diamond_sword",
      "geo": "mymod:geo/diamond_sword.geo.json"
    }
  ]
}
```

## 动画提示
在兼容性 JSON 中使用 `customAnimation` 来选择攻击、挖掘、使用和空闲 (idle) 片段。
模型中的骨骼名称必须与片段骨骼匹配。
