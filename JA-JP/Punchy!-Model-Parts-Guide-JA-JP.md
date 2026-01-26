<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Specific-Animation-&-More-Tuning-System-JA-JP">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-JA-JP">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Punchy モデルパーツガイド

モデルパーツ (Model Parts) は、アイテムを持っているときに Punchy がレンダリングする通常のアイテム JSON モデルです。ボーン名がアニメーションクリップと一致する場合、それらをアニメーション化できます。

## クイックセットアップ
### 1. マッピングファイルを作成する
以下の中に `rp_geo_map.json` で終わる JSON ファイルを作成します:
```
assets/<namespace>/punchy/
```

### 2. アイテムをモデルにマッピングする
マッピングエントリで `model` を使用します。

ターゲット形式
* `namespace:item/<item_id>`
* 例 `minecraft:item/end_crystal`

モデル形式
* 完全な ID `mymod:models/item/end_crystal.json`
* 短い ID `mymod:item/end_crystal`

例 `rp_geo_map.json`:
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

### 3. モデルファイルを作成する
モデルをここに置きます:
```
assets/<namespace>/models/item/<model_name>.json
```

### 4. テクスチャを追加する
テクスチャはアイテムアトラスを使用します。ここに置きます:
```
assets/<namespace>/textures/item/
```

### 5. リロード
ゲーム内で `F3 + T` を押します。

## モデルルール
* モデルには `elements` が含まれている必要があります。そうでない場合は無視されます。
* `groups` はボーンになります。グループを使用しない場合、要素名がボーンになります。
* `texture_size` は、16x16 以外のテクスチャでサポートされています。
* 標準のアイテムアトラスを使用します。

## ライティングオプション
モデル JSON の `element` ごとにこれらを追加します。

### light_emission
範囲 0 から 17。高いほど明るくなります。

### world_light
true の場合、要素はシェーダーの手のライトに寄与します。
これは現実の世界の光を作成しません。

例
```json
{
  "from": [1, 1, 1],
  "to": [3, 3, 3],
  "light_emission": 12,
  "world_light": true,
  "faces": { }
}
```

## シェーダーに関する注意
* 手のライトは、Iris と Dynamic Handlight などのシェーダーオプションに依存します。
* シェーダーがオフの場合、`world_light` は効果がありません。
* `light_emission` は依然として明るさに影響します。

## トラブルシューティング
* モデルが表示されない。マップファイルの場所とモデル ID を確認してください。
* アニメーションがない。ボーン名はアニメーションクリップと一致する必要があります。
* 手のライトがない。少なくとも1つの要素に `world_light: true` があり、シェーダーが有効になっていることを確認してください。
