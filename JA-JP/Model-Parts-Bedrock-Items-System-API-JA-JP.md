<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Bucket-Creatures-Physics-Wiki-Model-Parts-JA-JP">⬅️</a></td>
<td align="center"><a href="Model-Parts-Particle-System-JA-JP">➡️</a></td>
</tr>
</table>
</div>

以下に焦点を当てた、Punchy のモデル パーツ API (Bedrock のようなアイテム) の詳細ガイド。

- `definitions` (メイン JSON)
- `geo` (岩盤モデル)
- `animations` (岩盤クリップ)
- `modelPartsAnimation` (ステート/トリガーによるクリップ選択)
- ボーンごとのテクスチャ/テクスチャアニメーション
- 骨ごとの放射
- 物理フック/特殊ボーン
- `definition` (JSON) で宣言されたパーティクル
- `compat` との統合

このドキュメントでは、モデル パーツ/Bedrock アイテム用のパブリック JSON オーサリング API (ローコード) について説明します。
ここで焦点を当てているのは、パブリック API の動作と JSON オーサリングを中心としたリソース パックの構成 (プロップ、形式、例、予期される動作) です。
モデル パーツは、4 層のローコード JSON API として考えると簡単です。

1. `definition` はアイテム、地理、テクスチャ、アニメーション、および動作を選択します
2. `geo` はボーン/立方体を定義します (Bedrock モデル)
3. `animations` はクリップ (回転/位置/スケール) を定義します
4. `modelPartsAnimation` は、各状態 (アイドル、使用、マイニング、落下など) でどのクリップを再生するかを決定します。

実際には、このシステムは次のように適用されます。

- 表示変換
- 骨のアニメーション
- ボーンごとのテクスチャ
- 骨ごとの放射
- 物理フィードバック (アホロートル/パファー)
- `definition` からの粒子

## MOD がファイルを探す場所

パスが次の場合に限り、システムは任意の名前空間から `definitions` をロードします。

- `punchy/model_parts_items/definitions/*.json`

一般的なリソース パックの例:

- `assets/minecraft/punchy/model_parts_items/definitions/bucket_milk.json`

`geo` および `animations` は、 `definition` 内の `Identifier` によって参照されます。

## 使用法の概要

通常の使用時のフローは次のとおりです。

1. リソース パックは `definition` 、 `geo` 、および `animations` を提供します
2. `definition` はファイルを参照し、動作を構成します
3. `modelPartsAnimation` は状態/トリガーによってクリップを選択します
4. システムは設定からアニメーション、テクスチャ、エミッシブ、パーティクルを適用します。

## 推奨フォルダー構成（リソースパック）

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

## `definition` (メイン JSON)

`definition` は、モデル パーツ API のメイン ファイルです。

### 必須フィールド (実際には)

`definition` を有効にするには、API で次のものが必要です。

- `items` (または `item` )
- `geo`
- `texture`

これらのいずれかが欠落している場合、`definition` は破棄されます。

### サポートされるトップレベルフィールド (1.21.11)

## アイテムの識別と照合

- `items` : アイテム/タグの配列
- `item` : 単一の文字列 (単純なエイリアス)
- `customName` : カスタム名が完全に一致します (大文字と小文字は区別されません)。
- `name` : `customName` のエイリアス

## メインファイル参照

- `geo` : `.geo.json` ファイル `Identifier`
- `texture` : 基本テクスチャ (自動的に正規化されます)
- `animations` : `.animation.json` ファイルの配列
- `animation` : 単一の文字列 (エイリアス)

## モデル パーツ アニメーション (クリップ選択)

- `modelPartsAnimation` : エントリの配列 ( `CustomAnimationEntry` )

## 表示/レンダリング/動作

- `display` : ハンドごとの変換 (アイテム表示のようなキー)
- `physicsFeedback` : 物理フィードバック (アホロートル)
- `fallingFeedBack` : 従来のエイリアス (タイプミスはサポートされています)
- `fallingFeedback` : 従来のエイリアス
- `disable_sprint_lateral_tilt`
- `keep_arm_tuning`
- `keep_trigger_arm_tuning`
- `keep_arm_tuning_l`
- `keep_arm_tuning_r`

キープアームチューニングの優先順位:

- `keep_arm_tuning_l` は左腕のみを制御します
- `keep_arm_tuning_r` は右腕のみを制御します
- `keep_trigger_arm_tuning` はアニメーションをトリガーした腕のみでチューニングを継続します
- `keep_arm_tuning` は、サイド固有のフィールドが設定されていない場合の一般的なフォールバックとして機能します

## ボーンごとのテクスチャと放射

- `bone_textures`
- `texture_anim`
- `bone_texture_anim`
- `bone_emission`
- `bone_mirror`

## 特別なボーン/パイプライン コントロール

- `disable_physics_bones`
- `disable_pendulum_bones` (エイリアス)
- `camera_transparent_bones`
- `inside_visible_bones` (エイリアス)

## 定義内の粒子 (JSON)

- `particle`
- `particles`
- `particle_effects`
- `particle_emission`
- `particleEmission`

## 最小限の定義の例

```json
{
  "items": ["minecraft:water_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_water.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## アイテムの一致 ( `items` / `item` )

`definition` は次の方法で適用できます。

- 直接アイテム ID: `"minecraft:water_bucket"`
- タグ: `"#c:bucket"` (または任意の有効なタグ)

例：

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

### マッチングの仕組み (重要な詳細)

- その項目の `definition` に `customName` がある場合、システムは名前付き定義を優先します。
- 項目に名前付き定義が存在し、現在のカスタム名に一致するものがない場合、レンダリングがブロックされる可能性があります (汎用定義が存在する場合でも)。

これは次の場合に役立ちます。

- カスタム名のバリエーション
- CMDを使用しない特別なスキン

## `customName` / `name`

比較ルール:

- アイテム `CUSTOM_NAME` を使用します
- 大文字と小文字を区別しない比較
- 周囲の空白をトリミングします

例：

```json
{
  "items": ["minecraft:bucket"],
  "customName": "Bucket of Stars",
  "geo": "minecraft:meupack/punchy/model_parts_items/geo/bucket_stars.geo.json",
  "texture": "minecraft:meupack/punchy/model_parts_items/textures/bucket_stars"
}
```

## `texture` (ベース テクスチャ) と正規化

API は `texture` を自動的に正規化します。

- `punchy/model_parts_items/textures/` で始まる場合は、 `.png` のみが保証されます
- それ以外の場合は、`textures/` というプレフィックスが付けられ、`.png` が保証されます。

実際には同等です:

- `minecraft:punchy/model_parts_items/textures/baldes`
- `minecraft:punchy/model_parts_items/textures/baldes.png`

## `animations` / `animation`

受け入れられました:

- `animations` : `.animation.json` ファイルの配列
- `animation` : 単一の文字列

読み込まれたクリップは 2 つのキーに登録されます。

- `name` (例: `idle_axo` )
- `namespace:name` (例: `minecraft:idle_axo` )

これにより、`modelPartsAnimation` がネームスペースの有無にかかわらずクリップを参照できるようになります。

## `display` (ハンドごとの表示変換)

形式：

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

### API によって受け入れられるキー

定義では、ハンドごとに次のことを試行します。

- `thirdperson_righthand` ( `firstperson_righthand` へのフォールバック)
- `thirdperson_lefthand` ( `firstperson_lefthand` へのフォールバック)

注記：

- モデル パーツ レンダラーにとって実際に重要なのは `definition.display` です
- `.geo.json` 内の `item_display_transforms` (Bedrock エクスポートで一般的) は、このシステムでは使用されません

`display` が定義されていない場合:

- レンダラーはバニラのアイテム変換にフォールバックします ( `FIRST_PERSON_LEFT/RIGHT_HAND` )

## `modelPartsAnimation` (状態によるクリップ選択)

これは、モデル パーツ アニメーション API の中核です。

各 `modelPartsAnimation` エントリは、次のような同じ `CustomAnimationEntry` 構造 (カスタム アニメーション システムからの) を使用します。

- `type`
- `name` / `animation` / `var_1` (クリップ名)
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
- ワールドトリガー ( `in_water` 、 `inside_water` 、 `block_detection` 、 `weather_detection` 、 `time_detection` 、 `biome_detection` )
- エントリごとのローカル `items` フィルター

### 実際の例 (洗練されたバケット - 簡略化)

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

### クリップ名の解決方法（順序）

各エントリについて:

1. `animation`
2. `name`
3. `var_1`

次に、システムは次のことを試みます。

1. `clipName_<left|right>` (例: `idle_axo_left` )
2. `clipName`

### システムで使用される共通の `type` 値

ステート マシン/システムによって自然に使用されるタイプ:

- `idle`
- `useItem`
- `useDrink`
- `useEat`
- `mining`
- `falling`
- `hand_in`
- `hand_out`

注:

- `type` は正規化されます (小文字 + `_` 、 `-` 、スペースを削除します)
- `in_water` は `idle` バリアントとして扱われます (互換動作)

同等の例:

- `"useDrink"`
- `"use_drink"`
- `"use-drink"`

### `keep_looping` (イントロ + ループ)

2 フェーズ アニメーションに便利なパターン:

- `name` クリップを 1 回再生 (イントロ)
- 終了すると、システムはループ内の `keep_looping` クリップに切り替わります。

例：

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

システムの詳細:

- `keep_looping` は、ちらつきを避けるために小さなトリガー猶予ウィンドウ ( `KEEP_LOOP_FALSE_GRACE_TICKS` ) を使用します。

### フラグをブレンドする

- `skip_blend_in` : カット/ゼロのブレンドイン
- `skip_blend_out` : カット/ゼロのブレンドアウト

一般的な用途:

- インスタント リアクション ( `falling` 、 `useDrink` )
- 非常に異なるクリップ間でのゴーストの回避

## `modelPartsAnimation` のワールドトリガー

`modelPartsAnimation` エントリは、ワールド トリガー (カスタム アニメーションと同じ形状) をサポートします。

### 1) 水

- `in_water` : 水との接触 (厳密なチェック、プレイヤーの周囲のサンプル)
- `inside_water` : 水の中の目 ( `true` の場合は猶予付き)

例：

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

### 2) 天気 ( `weather_detection` )

フィールド:

- `raining`
- `thundering`
- `clear`

例：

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

システムの詳細:

- `raining=true` は猶予ティックを使用して、雨が止む/切り替わるときのちらつきを軽減します

### 3) 時間 ( `time_detection` )

フィールド:

- `min`
- `max`
- `range` ( `[min, max]` )

真夜中をまたぐ範囲をサポートします。

例：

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

### 4) ブロック (`block_detection`)

フィールド:

- `block` (単一文字列)
- `blocks` (リスト)
- `radius`
- `offsetX`
- `offsetY`
- `offsetZ`

アイテム ID とタグ ( `#tag` ) を受け入れます。

例：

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

### 5) バイオーム ( `biome_detection` )

フィールド:

- `biome` (単一文字列)
- `biomes` (リスト)
- `radius`
- `offsetX`
- `offsetY`
- `offsetZ`

バイオーム ID とタグ ( `#tag` ) を受け入れます。

例 (洗練されたバケットに類似):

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

### エントリ間の優先順位

同じ `type` の複数のエントリが一致する場合:

- システムはワールドトリガーの特異性が高いものを優先します
- 特異性は、次のフィールドがいくつ存在するかをカウントします。
- `in_water`
- `inside_water`
- `block_detection`
- `weather_detection`
- `time_detection`
- `biome_detection`

結合した場合、配列の順序がどれがフォールバックとして動作するかに影響を与える可能性があります。

## `geo` (Bedrock ジオメトリ) - 1.21.11 での実際のサポート

このシステムは、Bedrock ジオメトリの実用的なサブセットをサポートしています。

### 予想される構造

- `minecraft:geometry` (配列) を持つ root
- 最初の要素のみが使用されます
- `bones` が必要です

### テクスチャの寸法

以下から読む：

1. `description.texture_width` / `description.texture_height`
2. レガシー フォールバック: ルート `texture_width` / `texture_height`

### サポートされる `bones`

使用されたボーン フィールド:

- `name`
- `parent`
- `pivot`
- `rotation`
- `cubes`

### サポートされる `cubes`

使用されるキューブ フィールド:

- `origin`
- `size`
- `inflate`
- `mirror`
- `pivot` (キューブごとのピボット)
- `rotation` (キューブごとの回転)
- `uv`

### サポートされている UV (2 フォーマット)

1. シンプル UV (クラシック Bedrock):

```json
"uv": [0, 0]
```

2. 顔ごとの UV:

```json
"uv": {
  "north": { "uv": [0, 0], "uv_size": [4, 4] },
  "south": { "uv": [4, 0], "uv_size": [4, 4] },
  "up":    { "uv": [0, 4], "uv_size": [4, 4], "uv_rotation": 90 }
}
```

面ごとの UV では、システムは以下を使用します。

- `uv`
- `uv_size`
- `uv_rotation` (またはエイリアス `rotation` )

### Bedrock -> 強力な互換性メモ

システムは座標/回転をシステム空間に変換/ミラーします。

- X 位置がミラーリングされます
- X と Y の回転はミラーリングされます (地理/アニメーションのインポート中)

実際的な要約:

- Bedrock からエクスポートされたファイルは通常動作します
- ただし、ミラーリング/左手の動作のため、微調整にはテストが必要な場合があります。

### 通常無視されるもの/使用されないもの

このシステムが直接使用しない一般的な Bedrock ファイル フィールド:

- `.geo.json` 内の `item_display_transforms`
- エディターのメタデータ
- `bones/cubes/uv` 以外のより高度な Bedrock 機能

項目表示変換には `definition.display` を使用します。

## `animations` ( `*.animation.json` ) - 1.21.11 での実際のサポート

アニメーション システムは、いくつかの調整を加えた Bedrock スタイルの形式を受け入れます。

### 予想される構造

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

### サポートされているクリップレベルのフィールド

- `animation_length`
- `loop`

`loop` は以下を受け入れます:

- ブール値 ( `true` / `false` )
- 文字列 ( `"true"` 、 `"false"` )
- 特別な文字列: `"hold_on_last_frame"`

`loop = "hold_on_last_frame"` の場合:

- クリップはループしません
- 最後のフレームを保持します

### サポートされているボーン トラック

`animations.<clip>.bones.<bone>` の場合:

- `rotation`
- `position`
- `scale`

それぞれは次のとおりです。

1. 固定配列 ( `0.0` で適用)
2. 時間キーを含むキーフレーム オブジェクト ( `"0.0"` 、 `"0.5"` など)

### サポートされているキーフレーム値

システムは以下を受け入れます:

- 単純な配列: `[x, y, z]`
- `post` を持つオブジェクト
- `vector` を持つオブジェクト
- `pre` を持つオブジェクト

例（作品）：

```json
"position": {
  "0.0": { "post": [0, 0, 0], "lerp_mode": "catmullrom" },
  "0.5": { "post": [0, 1, 0], "lerp_mode": "catmullrom" }
}
```

### 重要な制限: `lerp_mode`

システム：

- オブジェクトを受け入れます
- ただし現在は `lerp_mode` を無視します
- `"linear"` 補間でキーフレームを作成します

`catmullrom` をエクスポートすると受け入れられますが、システムは `1.21.11` でその曲線を使用しません。

### アニメーション内の式 (文字列)

`position` / `rotation` / `scale` コンポーネントは次のとおりです。

- 番号
- 数値文字列 ( `"1.25"` )
- `AnimationExpression` によってコンパイル可能な式

例 (ユースケースに応じて):

```json
"rotation": {
  "0.0": ["0", "0", "0"],
  "0.5": ["query.anim_time * 10", 0, 0]
}
```

注:

- 文字列が式としてコンパイルされない場合、システムは数値の受け入れを試みます
- 両方が失敗した場合は、`0` に戻ります。

## アニメーション ファイルのタイムライン (エフェクト)

システムは引き続き `timeline` を受け入れ、時間ごとに文字列効果を収集します。

`1.21.11` のバージョンノート:

- `.animation` からのタイムライン パーティクルは無効になります
- 定義パーティクルの JSON `on_animation` が主なソースです

実際的な要約:

- ファイル内に `timeline` が存在する可能性があります
- ただし、パーティクルの場合は、`definition` + `on_animation` の `particles` を優先します。

## `bone_textures` (ボーンごとのテクスチャ)

ベース テクスチャ全体を置き換えることなく、ボーンごとにテクスチャを交換できます。

### 受け入れられる形式

### 1) オブジェクト (マップ)

```json
{
  "bone_textures": {
    "water": "minecraft:punchy/model_parts_items/textures/water",
    "fish": "minecraft:punchy/model_parts_items/textures/axos"
  }
}
```

### 2) 配列 (例でよく使用されます)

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

### レンダラーでの解決方法

- 各ボーンはマップされたテクスチャを使用します (定義されている場合)
- それ以外の場合は、階層を介してベーステクスチャに継承/フォールバックします。
- レンダラーは階層を考慮してボーンごとのテクスチャを解決します

## `texture_anim` および `bone_texture_anim` (垂直ストリップ テクスチャ アニメーション)

これらのフィールドは、フレームごとにテクスチャをアニメーション化します (例: 水、溶岩)。

### `texture_anim` (グローバルデフォルト)

ボーン/テクスチャのデフォルトとして適用されます (有効な場合):

- `frames`
- `frametime`
- `frame_height`

### `bone_texture_anim` (ボーンごとのオーバーライド)

同じ形式ですが、ボーンごとに次のようになります。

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

### 重要なシステム規則

アニメーションが機能するために、レンダラーは以下を検証します。

- `frames > 1`
- `frametime > 0`
- 実際に読み込まれたテクスチャのサイズ
- `texturePixelHeight == frame_height * frames`

高さが一致しない場合、テクスチャ アニメーションは無視されます。

これにより、壊れた UV アニメーションが回避されます。

## `bone_emission` (ボーンごとのエミッシブ)

ボーンごとにグロー/発光を制御します(パーティクルとは別に)。

### フォーマット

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

### 特殊キー

- `strength` (エイリアス: `intensity` 、 `brightness` ) -> グローバル スケール `0..100`
- `blur` -> エミッシブブラー
- `clamp` -> エミッシブ レンダー レイヤ クランプ

### ボーンキー

他の数値キーは骨の強度として扱われます。

- `0..100`

行動：

- `1..15` : ベースグロー
- `> 15` : 追加の輝き

## `bone_mirror` (アニメーションインポートミラーリングオーバーライド)

インポーターは既に Bedrock -> システム ミラーリングを適用しています。

`bone_mirror` は、特定のボーンがそのミラーリングの一部を保持または削除する必要がある場合を修正するために存在します。

### 受け入れられる形式

### 1) 単純なブール値

```json
{
  "bone_mirror": {
    "meu_bone": false
  }
}
```

### 2) アスペクトごとのオブジェクト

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

注記：

- `position` の `false` / `rotation` により、インポート中に適用されたミラーリングの一部がシステムによって「元に戻される」ようになります
- これは微調整ツールです。ボーンが正しくミラーリングされていない場合にのみ使用してください

## `disable_physics_bones` / `disable_pendulum_bones`

アイテムの物理的影響 (振り子/物理デルタ) を受けるべきではないボーンのリスト。

定義できます:

- `definition` 内 (アイテムのグローバル)
- アクティブな `modelPartsAnimation` エントリ内 (状態ごとに動的)

例：

```json
{
  "disable_pendulum_bones": ["fish"]
}
```

システムの詳細:

- アクティブな `modelPartsAnimation` エントリは、`disable_physics_bones` 経由でこの動作をオーバーライドできます。

## `camera_transparent_bones` / `inside_visible_bones`

カメラがモデルの内部に入ると、特別な透明度/可視性の動作でレンダリングされるボーンのリスト。

例：

```json
{
  "camera_transparent_bones": ["inside", "water"]
}
```

システムの詳細:

- 階層が考慮されます (祖先がリストされている場合、子孫は動作を継承する可能性があります)

## `physicsFeedback` (およびエイリアス)

受け入れられるフィールド:

- `physicsFeedback`
- `fallingFeedBack` (従来のタイプミス)
- `fallingFeedback`

`1.21.11` の場合:

- このフラグは、axolotl のようなモデルで物理フィードバックを有効にするために使用されます ( `axolModel` )
- Puffer には独自の専用の状態/パイプラインがレンダラーに統合されています

実際の例 ( `Refined Buckets` ):

```json
{
  "items": ["minecraft:pufferfish_bucket"],
  "physicsFeedback": true,
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_puffer.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## モデル パーツ内のパーティクル `definition` (JSON) [推奨]

モデル パーツは、パーティクル ドキュメントに記載されているのと同じフィールドを使用して、 `definition` で直接宣言されたパーティクルをサポートします。

受け入れられるトップレベルのパーティクル フィールド:

- `particle`
- `particles`
- `particle_effects`
- `particle_emission`
- `particleEmission`

### 現在の推奨事項 (1.21.11)

`definition` + `on_animation` (JSON) 経由でパーティクルを使用します。理由は次のとおりです。

- `.animation` のタイムライン パーティクルは現在のシステムでは無効になっています

### 例: `water` ボーン上の水の輝き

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

### 例: アニメーションタイミングでバースト ( `on_animation` )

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

### 例: ワールドトリガーを備えたパーティクル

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

注記：

- パーティクル `triggers` はパーティクル システムによって評価されます
- これは `modelPartsAnimation` トリガーとは別のものです

## `compat` + モデル パーツ (それらがどのように連携するか)

モデル パーツは `compat` を置き換えません。それらは互いに補完し合います。

一般的な使用法 ( `Refined Buckets` など):

- `compat.json` は以下を処理します:
- アイテム/アームの変形
- 物理学 (振り子/生き物の物理学)
- アームカスタムアニメーション (Bedrock モデルクリップ選択ではありません)

- `definition` は以下を処理します:
- モデルパーツのジオ/テクスチャ/アニメーション
- `modelPartsAnimation` (モデルクリップ)
- ボーンごとのテクスチャ / エミッシブ / パーティクル

### 実際のルール

「アイテムの持ち方」には `compat` を使用します。

「3D アイテム モデルの動作」には `definition` を使用します。

## 完全な例 (簡略化)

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

## トラブルシューティング (モデル部品)

### 「何もレンダリングされません」

チェックリスト:

- `items` / `item` が存在します
- 有効な `geo`
- 有効な `texture`
- ファイルは `assets/<ns>/punchy/model_parts_items/definitions/*.json` の下にあります
- パックがリロードされました ( `F3 + T` )

### 「モデルは表示されますが、アニメーションは表示されません」

- `animations` は正しいファイルを指します
- アニメーション ファイル内にクリップが存在します
- `modelPartsAnimation` には、システムが実際に使用する `type` があります ( `idle` 、 `useItem` 、 `useDrink` 、 `mining` 、 `falling` など)
- クリップ名は `name` / `animation` / `var_1` に存在します

### 「アニメーションは存在しますが、クリップが再生されません」

- 左手の場合、`_left` サフィックスとサフィックスのないクリップの両方をテストします。
- エントリートリガーを確認します ( `inside_water` 、 `weather_detection` など)
- エントリ内のローカル `items` フィルターを確認します (使用されている場合)

### 「アニメーション化されたテクスチャがアニメーション化されない」

- `frames` 、 `frametime` 、 `frame_height` をチェックします
- 実際のテクスチャ高さを確認します: `frame_height * frames` と一致する必要があります
- ボーンが `bone_textures` / `bone_texture_anim` にマッピングされていることを確認します

### 「アニメーションタイミングのパーティクルがトリガーされない」

- `.animation` のタイムラインではなく、 `definition` の `particles` を使用します (タイムライン パーティクルは `1.21.11` で無効になります)
- 実際のクリップ名に対して `on_animation.name` をチェックします
- `timecode` を確認してください
- 最初にトリガーなしでテスト ( `rate` ) してスポーン/ベースを検証します

### 「地理表示変換は適用されません」

- `.geo` の `item_display_transforms` はエクスポーターでは一般的ですが、このシステムでは `definition.display` を使用します
- `display` が存在しない場合、レンダラーはバニラ変換を使用します

## 制限と重要な動作 (1.21.11)

- `.animation` のタイムライン パーティクルは、現在のシステムでは無効になっています。
- Bedrock キーフレームの `lerp_mode` は無視されます (システムはインポートされたキーフレームでリニアを使用します)。
- `definition.display` は、モデル パーツ レンダラーの公式の表示変換パスです。
- 無効な `definition` ( `items` 、 `geo` 、または `texture` が欠落している) はサイレントに破棄されます。
- 不明なキーは多くの場合、黙って無視されます。
