<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Model-Parts-Guide-JA-JP">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# リソースパックモデルと Geo マッピング

このページでは、Geo マッピングのみを扱います。モデルパーツについては、モデルパーツガイドを使用してください。

## これは何をするものか
Punchy は、アイテムをパックの Bedrock geo モデルにマッピングして、レンダリングおよびアニメーション化できるようにします。

## ファイルとフォルダ
ファイルを次のように配置します:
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
* マップファイルには、`rp_geo_map.json` で終わる任意の名前を付けることができます。
* ファイルは `assets/<namespace>/punchy/` 内にある必要があります。

## マッピング形式
`mappings` 内で `geo` を使用します。

ターゲット形式
* `namespace:item/<item_id>`
* 例 `minecraft:item/diamond_sword`

Geo 形式
* 例 `mymod:geo/diamond_sword.geo.json`

例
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

## エンチャントによる条件付きマッピング
アイテムにエンチャントがある場合、geo モデルを交換できます。
完全な ID で `require_enchant` を使用します。

順序は重要です。最も具体的なエントリを最初に配置します。

例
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

## アニメーションのヒント
互換 JSON の `customAnimation` を使用して、攻撃、採掘、使用、および待機 (idle) クリップを選択します。
モデル内のボーン名は、クリップのボーンと一致する必要があります。
