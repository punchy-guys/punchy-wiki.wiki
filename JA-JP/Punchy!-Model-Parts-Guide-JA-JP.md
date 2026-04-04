<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Specific-Animation-&-More-Tuning-System-JA-JP">⬅️</a></td>
<td align="center"><a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-JA-JP">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
# モデルパーツガイド

モデル パーツは、アイテムを持ったときに Punchy がレンダリングする通常のアイテムの JSON モデルです。ボーン名がアニメーション クリップと一致する場合は、アニメーション化できます。

## クイックセットアップ
### 1. マッピング ファイルを作成する
内部に `rp_geo_map.json` で終わる JSON ファイルを作成します。
 ```
assets/<namespace>/punchy/
```

### 2. アイテムをモデルにマッピングする
マッピング エントリで `model` を使用します。

対象フォーマット
* `namespace:item/<item_id>`
* 例 `minecraft:item/end_crystal`

モデル形式
* 完全な ID `mymod:models/item/end_crystal.json`
* 短縮 ID `mymod:item/end_crystal`

例 `rp_geo_map.json` :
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
ここにモデルを置きます:
 ```
assets/<namespace>/models/item/<model_name>.json
```

### 4. テクスチャを追加する
テクスチャはアイテムアトラスを使用します。それらをここに置きます:
 ```
assets/<namespace>/textures/item/
```

### 5. リロード
ゲーム内で `F3 + T` を押してください。

## モデルのルール
* モデルには `elements` が含まれている必要があります。そうでない場合は無視されます。
* `groups` がボーンになります。グループを使用しない場合、要素名はボーンになります。
* `texture_size` は 16x16 以外のテクスチャでサポートされます。
※標準品アトラスを使用します。

## 照明オプション
これらをモデル JSON の `element` ごとに追加します。

### 発光
範囲は 0 ～ 17。大きいほど明るくなります。

### ワールドライト
true の場合、要素はシェーダーのハンド ライトに寄与します。
これでは現実世界の光は作成されません。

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

## シェーダーノート
* ハンドライトはアイリスとダイナミック ハンドライトなどのシェーダ オプションに依存します。
* シェーダがオフの場合、`world_light` は効果がありません。
* `light_emission` は依然として明るさに影響します。

## トラブルシューティング
※モデルは表示されていません。マップ ファイルの場所とモデル ID を確認します。
※アニメーションはありません。ボーン名はアニメーション クリップと一致する必要があります。
※手元ライトはありません。少なくとも 1 つの要素に `world_light: true` があり、シェーダーが有効になっていることを確認してください。