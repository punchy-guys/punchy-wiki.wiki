<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Mod-Debug-Position-JA-JP">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# リソースパック互換性ガイド

このガイドでは、リソースパック内に Punchy の調整（チューニング）を含める方法を示します。パックは Punchy とともにロードおよびアンロードされるため、Mod の設定に触れることなく、アイテムや腕の位置を修正できます。

## 互換ファイルを配置する場所
リソースパック内:
```
your-resourcepack/
  pack.mcmeta
  assets/
    minecraft/
      punchy/
        compat/
          <任意の名前>.json
```
Punchy は `assets/minecraft/punchy/compat/` 内のすべての JSON をロードします。

## ロード順序
Punchy は次の順序で調整を適用します:
1. Mod のデフォルト値
2. ローカル設定 `config/punchy/punchy_tuning.json`
3. リソースパックからの互換ファイル

各ファイル内の順序は次のとおりです:
1. `globalItem` および `globalArm`
2. `item` グループ
3. `itemSpecific`

後のレイヤーは前のレイヤーを上書きします。

## 調整ツールを使用した高速ワークフロー
1. `/punchy debugposition` を実行します。
2. 調整キーを使用してアイテムと腕を動かします。
3. `F6` を押して保存します。
4. `config/punchy/creator_tuning_helper.json` から互換ファイルにコピーします。

注意
`creator_tuning_helper.json` は `item` と `itemSpecific` のみをエクスポートします。
`armMesh` を編集する場合は、`config/punchy/punchy_tuning.json` からコピーしてください。

## JSON 構造の概要
トップレベルのキー:
* `customGroups`
* `globalItem`, `globalArm`
* `item`
* `emptyHand`
* `itemSpecific`
* `armMesh`

### カスタムグループ (Custom groups)
`item` で再利用できるエイリアスを使用します。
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

### グローバル調整 (Global tuning)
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

### グループ調整 (Group tuning)
`ToolKind` またはカスタムグループ名に適用されます。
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

### アイテム固有の調整 (Item specific tuning)
単一のアイテム ID に適用されます。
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

### 空の手 (Empty hands)
手が空のときに使用されます。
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

### 腕メッシュ (Arm mesh)
Punchy の腕メッシュのみを動かします。アイテムは動かしません。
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

## ポーズフィールド
`transforms` と `armTransforms` はこれらのフィールドを使用します。

アイテム変換
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivotX`, `pivotY`, `pivotZ`
* `physics` は側面ごとに設定可能

腕変換
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivot` は腕の場合は無視されます

## 物理オプション
グループまたは特定のアイテムに物理を設定できます。
値は以下のようになります:
* `FULL_PENDULUM` のような文字列
* `name` と調整フィールドを持つオブジェクト
* オブジェクトのリスト。Punchy は最初の有効なものを使用します

物理フィールド
* `name` は `NONE`, `FULL_PENDULUM`, `FORWARD_PENDULUM` のいずれか
* `limitDeg`, `limitDegUp`, `limitDegDown`, `force`, `speed`, `cameraSens`, `gravity`, `motionSens`, `invert`, `handSpace`, `enableCreaturePhysics`

注意
* `limitDegUp` と `limitDegDown` を使用すると、上下のピッチを制限できます。
* `handSpace: true` は、アイテムの回転の前に振り子を適用します。
* `enableCreaturePhysics: false` は、生き物のバケツ内の動きを無効にします。

## ToolKind リスト
ブロックルール
* 完全な立方体ブロックは常に `FULL_BLOCK` を使用します。
* 他のブロックは、バニラのタグが一致する場合、`BUILDING_BLOCKS`, `COLORED_BLOCKS`, `NATURAL_BLOCKS`, または `FUNCTIONAL_BLOCKS` を使用する場合があります。
* 何も一致しない場合、Punchy は `BLOCK` を使用します。

`item` および `itemSpecific.kind` のアイテムの種類
```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, CHEST, TORCH, LANTERN,
FLOWER_PENDULUM, CREATURE_BUCKET, MINECART, BOAT, BUTTON_PLATE, TRAPDOOR,
BUCKET, CARPET, BED, BOW, ARROW, CROSSBOW, SPYGLASS, FLINT, FOOD, SHUBBA_DUCK,
MACE, SPEAR, TRIDENT, FISHING_ROD, REDSTONE, INGREDIENT
```

`armKind` の腕の種類
```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, BLOCK_DOUBLE, FOOD, BOW,
BOW_DOUBLE, CROSSBOW, CROSSBOW_DOUBLE, SHUBBA_DUCK, MACE, SPEAR, TRIDENT,
TORCH, LANTERN, BOAT, BUTTON_PLATE, TRAPDOOR, CARPET, BED, ARROW, SPYGLASS,
FLINT, FISHING_ROD, REDSTONE, INGREDIENT, MINECART, CREATURE_BUCKET,
BUCKET, FLOWER_PENDULUM
```

## 一般的な注意点
* `armKind` を使用すると、アイテムはそのアイテムの種類とは異なる腕のロジックを使用できます。
* `armTransforms` は腕を動かし、アイテムはそれに従います。
* JSON を編集した後は、`F3 + T` を使用してリソースパックをリロードしてください。
* カスタムアニメーションは `customAnimation` で設定され、アニメーションガイドで説明されています。
* `customGroups` は任意の互換ファイルで定義し、別のファイルで使用できます。
