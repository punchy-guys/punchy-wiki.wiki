<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Model-Parts-Bedrock-Items-System-API-JA-JP">⬅️</a></td>
<td align="center"><a href="Home">➡️</a></td>
</tr>
</table>
</div>

Punchy Model Parts / Bedrock Items で使用されるパーティクル システムのドキュメント。

このドキュメントでは、Punchy Model Parts / Bedrock Items 用の JSON パーティクル API (ローコード) について説明します。
ここでの焦点は、パブリック API の動作と JSON オーサリングに重点を置いたリソース パックのオーサリング (プロップ、フォーマット、サンプル、および予期される動作) です。

## 設定する場所

### 定義 (項目 JSON)

典型的なファイル:

- `assets/.../model_parts_items/definitions/*.json`

定義 JSON で受け入れられるフィールド:

- `particle`
- `particles`
- `particle_effects`
- `particle_emission`
- `particleEmission`

上記の各フィールドは次のものを受け入れます。

- 完全な文字列: `"particle(type=minecraft:smoke, ...)"` 、
- `=` の短縮文字列: `"type=minecraft:smoke, bone=fogo"` 、
- プレーン パーティクル ID 文字列: `"minecraft:smoke"` 、
- JSON オブジェクト、
- 上記の任意の組み合わせを含む混合配列。

## 定義で受け入れられる形式 (JSON オブジェクト)

オブジェクトの例:

```json
{
  "type": "minecraft:flame",
  "bone": "fogo",
  "rate": 8,
  "count": 1,
  "triggers": { "mining": true }
}
```

このオブジェクトは API によって直接受け入れられます (文字列を手動で記述する必要はありません)。

### オブジェクト形式に関する重要な規則

- `enabled: false` はエントリ全体を無効にします (無視されます)。
- プリミティブ値 ( `string` 、 `number` 、 `boolean` ) は直接変換されます。
- 受け入れられるベクトル形式:
- 3値配列 `[x, y, z]`
- オブジェクト `{ "x": ..., "y": ..., "z": ... }`
- `triggers` (オブジェクト) は特別な処理を受け、`trigger_*` トークンを生成します。
- `on_animation` (オブジェクト) は特別な処理を受け、 `on_animation_name` / `on_animation_timecode` を生成します。

### オブジェクト形式で無視されるフィールド (定義)

定義オブジェクト形式では、次のフィールドは意図的に無視されます。

- `emissive_strength`
- `emission_strength`
- `emissive_blur`
- `emission_blur`
- `emissive_clamp`
- `emission_clamp`

注:

- これは定義内の `JSON object` エントリに適用されます
- オーサリングをシンプルかつ低ノイズに保つために、JSON/compat フローを推奨します。

## エミッションの仕組み (定義)

定義で宣言されたパーティクルの場合:

- 発行が許可される場合の `triggers` 制御
- `emit_for` / `duration` はエミッターの合計寿命を制限します
- `emit_interval` は `rate` よりも優先されます
- `rate` はアキュムレータを使用します (FPS に依存しません)
- `rate` と `emit_interval` を使用しない場合、ティックごとに最大 1 回発行されます (トリガーが一致している間)。

実際的な要約:

- `rate` : "1 秒あたり x 粒子"
- `emit_interval` : "x 秒ごとに 1 回の放出"
- 両方なし: 「ティックベース」

## サポートされている props (定義/互換 JSON) (1.21.11)

以下は、API でサポートされる props の完全なリファレンスです。

## 1) スポーン/排出ターゲット

### `type`

- パーティクルのタイプ ( `minecraft:smoke` 、 `minecraft:flame` など)
- デフォルト: `minecraft:crit`

### `bone`

- 参照ボーン/モデルパーツ名
- 一般的なアイテムの互換性で空の場合、いくつかの場合はアイテムの中心にフォールバックします

### `target` / `emit_target`

パーティクルのスポーン元を定義するショートカット (主に定義/アイテムのレンダリング用):

- `bone`
- `item_center`
- `face:<direction>` (例: `face:north` )
- `faces:all` (ランダムな顔)

例 (定義/JSON の互換性):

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

`target` と同じ考え方ですが、明示的/別のものです。

受け入れられる値 (エイリアスを含む):

- `bone`
- `item_center` ( `center` 、 `item` )
- `face_center` ( `face` )
- `all_faces` ( `faces` )

### `target_face` / `face` / `direction` / `dir`

`target_type=face_center` の場合に使用される顔。

受け入れられる道順:

- `north` / `n`
- `south` / `s`
- `east` / `e`
- `west` / `w`
- `up` / `u` / `top`
- `down` / `d` / `bottom`

## 2) カウントとチャンス

### `count` / `burst`

- 排出イベントごとの基本量
- デフォルト: `1`
- クランプ: `0..120`
- 注: 最終値は `ease + t` 係数に従います (視覚的なコンテキストに応じてスケール調整が行われます)

### `chance`

- イベントが発生するチャンス
- デフォルト: `1.0`
- クランプ: `0..1`

例 (定義/JSON の互換性):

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

## 3) 位置/広がり/速度

### `offset`

- スポーン原点オフセット (vec3)
- デフォルト: `0:0:0`

### `spread`

- ランダムなスプレッドがスポーン (および部分的に速度) に適用されます
- デフォルト: `0:0:0`

注記：

- `spread` は完全なスポーン位置に影響します
- `0.25` 係数で速度にも影響します

### `velocity`

- 初速度 (vec3)
- `eased` 係数を乗算します ( `ease + t` )
- デフォルト: `0:0:0`

例 (定義/JSON の互換性):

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

## 4) 地域排出緩和（イベント規模）

### `ease`

- `t` から `eased` 係数を計算するために使用される曲線
- デフォルト: `linear`

実装された曲線:

- `linear`
- `ease_in_quad`
- `ease_out_quad`
- `ease_in_out_cubic`

他の名前:

- 線形動作に戻ります (エラーなし)

### `t`

- `ease` によって使用される `0..1` パラメータ
- デフォルト: `1.0`
- クランプ: `0..1`

実用：

- システムロジックを変更せずにイベントの強度（カウント/速度など）を制御します

## 5) 時間の経過に伴う放出 (レート / 間隔 / 期間)

### `rate` / `rate_per_sec` / `pps`

- 1秒あたりの放出速度
- デフォルト: `0`
- クランプ: `0..120`

### `emit_interval` / `emit_every_seconds` / `interval_seconds` / `spawn_every_seconds`

- 一定の発光間隔 (秒)
- デフォルト: `0`
- クランプ: `0..60`

### `emit_for` / `duration`

- エミッターの最大継続時間 (秒)
- デフォルト: `0` (追加の制限なし)
- クランプ: `0..30`

### `emit_ease`

- エミッタ寿命にわたる発光ランプ曲線
- `ease` と同じカーブ名を使用します
- アクティブなエミッタに関連性が高くなります (例: アニメーション時間に関連付けられた放出)

### `emit_full_anim` / `emit_full_animation` / `full_anim` / `full_animation`

- 該当する場合、放出をアニメーション期間全体まで延長します
- 放出がアニメーション時間に依存する場合に最も役立ちます

注 (定義):

- パッシブ定義エミッタでは、`emit_ease` / `emit_full_animation` は主要なメカニズムではありません
- 継続的な動作は主に `rate` 、 `emit_interval` 、 `triggers` 、 `emit_for` によって駆動されます

## 6) 粒子の寿命とビジュアル

### `life` / `lifetime`

- 粒子の寿命 (秒単位)
- デフォルト: `1.1`
- クランプ: `0.05..60`

### `size`

- 初期サイズ
- デフォルト: `0.028`
- クランプ: `0.001..2.0`

### `size_end`

- 最終サイズ ( `ease` を使用して寿命にわたって補間)
- デフォルト: `0.006`
- クランプ: `0..2.0`

### `alpha`

- 初期アルファ
- デフォルト: `0.95`
- `0..1` (通常) および `0..255` (自動変換) を受け入れます
- 最終クランプ: `0..1`

### `alpha_end`

- 最終アルファ版
- デフォルト: `0.0`
- `0..1` (通常) および `0..255` (自動変換) を受け入れます
- 最終クランプ: `0..1`

### `drag`

- ティックごとのドラッグ (デルタタイム調整済み)
- デフォルト: `0.93`
- クランプ: `0..1.2`

実際的なルール:

- `< 1.0` が遅くなる
- `= 1.0` ドラッグなし
- `> 1.0` が加速します (爆発的に見える可能性があります)

### `gravity`

- Y軸上の重力シミュレーション
- デフォルト: `0.0`
- クランプ: `-2..2`

注記：

- 正の値は上に移動します (Y を追加します)
- 負の値は下に移動します

## 7) 照明/明るさ/放射

### `fullbright` / `full_bright`

- 最大輝度の照明を有効にします
- デフォルト: `true`

### `full_day_light` / `fulldaylight` / `day_fullbright` / `daylight_fullbright`

- 天窓のあるディメンションで日中のみ強制的に全輝度 (0..12000)
- デフォルト: `false`

### `light_percent` / `light_pct` / `light` / `brightness_percent`

- 世界的にサンプリングされた照明と全輝度をブレンドします
- 内部デフォルト: `-1` (未設定)
- クランプが提供されている場合: `0..100`

例:

- `light_percent=0` -> ワールド ライティングのみ
- `light_percent=50` -> 50% ブレンド
- `light_percent=100` -> フルブライト

### `emissive_strength` / `emission_strength` / `emissive` / `strength`

- 発光オーバーレイ強度
- デフォルト: `100`
- クランプ: `0..100`

### `emissive_blur` / `emission_blur` / `blur`

- 追加の発光ぼかしグローを有効にします
- デフォルト: `false`

### `emissive_clamp` / `emission_clamp` / `clamp`

- エミッシブレンダーレイヤーのクランプコントロール
- デフォルト: `true`

注記：

- 追加の放射オーバーレイは、 `fullbright` (またはアクティブな `full_day_light` ) が有効で、 `light_percent` が明るさを ~100 以下に制限していない場合にのみ表示されます。

## 8) 色と質感

### `texture`

- カスタムパーティクルテクスチャ
- `namespace:path` を受け入れます
- 直接パスまたは部分パスを使用できます

例:

- `minecraft:particle/flame`
- `minecraft:textures/particle/flame.png`
- `minecraft:punchy/particles/blue_glow`

### `tint` / `color` / `rgb`

- 乗算カラー (`0..1` 範囲の vec3)
- チャネルごとのクランプ: `0..1`

例 (定義/JSON の互換性):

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

### テクスチャ解像度の順序

`texture` が指定された場合:

1. ダイレクトパス ( `namespace:path(.png)` ) を試してください。
2. `namespace:textures/<path>.png` を試してください
3. `namespace:textures/particle/<path>.png` を試してください
4. `particle/...` -> `textures/particle/...` で始まるパスの追加互換性

存在しない場合は、明示的な ID をフォールバックとして保持します (必要に応じて `.png` を追加します)。

`texture` が指定されていない場合:

1. `assets/<ns>/particles/<type>.json` を試し、最初のテクスチャを使用します
2. `textures/particle/<type>.png` を試してください
3. `textures/particle/<type>_0.png` を試してください
4. 名前によるヒューリスティックフォールバック ( `soul` 、 `smoke` 、 `campfire/ash` )
5. 最終フォールバック: デフォルトの炎のテクスチャ

### 自動色合い (特殊な場合)

`tint` が定義されていない場合:

- 一部の溶岩粒子タイプ ( `falling_lava` 、 `landing_lava` など) は自動色合いを取得します。
- それ以外の場合は白のままです ( `1,1,1` )

＃＃９）軌道運動（軌道）

### `motion` / `movement` / `motion_mode`

値:

- `linear` (デフォルト)
- `orbit`

受け入れられるエイリアス:

- `default` 、 `drag` -> `linear`
- `orbital` 、 `circle` -> `orbit`

### `motion_space` / `orbit_space`

- `orbit_axis` および `orbit_center` に使用されるスペース
- デフォルト: `bone`

### `orbit_radius` / `radius`

- 軌道半径
- クランプ: `0..4`

### `orbit_speed` / `angular_speed`

- 角速度 (rad/tick として適用)
- クランプ: `-20..20`

### `orbit_axis` / `axis`

- 軌道軸(vec3)
- デフォルト: `0:1:0`

### `orbit_phase` / `phase`

- 初期位相 (度)
- クランプなし（フロート）

### `orbit_center` / `center_offset` / `motion_center`

- 軌道中心オフセット (vec3)
- 放出中心に追加

例 (定義/JSON の互換性):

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

## 10) トリガー (定義およびトークン形式のフィールド)

以下を使用してトリガーを構成できます。

- JSON の直接フィールド ( `trigger_jump=true` など)
- 定義JSON内の`triggers`オブジェクト

### サポートされているトリガー

- `jump` (パルス)
- `landing` (パルス)
- `walking` (継続)
- `sprinting` (継続)
- `swimming` (継続)
- `falling` (継続的、オプションの `min_blocks` )
- `attacking` (パルス)
- `useItem` (アイテムを使用しているハンドごとに継続)
- `mining` (ハイブリッド: 連続 + パルス)
- `biome` (連続フィルター)

### 一般的なトリガーのエイリアス (API)

- `trigger_jump` 、 `jump`
- `trigger_landing` 、 `landing`
- `trigger_walking` 、 `walking` 、 `walkgin` (タイプミス エイリアスをサポート)
- `trigger_sprinting` 、 `sprinting`
- `trigger_swimming` 、 `swimming` 、 `swiming` (タイプミス エイリアスをサポート)
- `trigger_falling` 、 `falling`
- `trigger_attacking` 、 `attacking` 、 `attack`
- `trigger_use_item` 、 `trigger_useitem` 、 `use_item` 、 `useitem`
- `trigger_mining` 、 `mining`

### `falling` (最小ブロック数)

`triggers` オブジェクトで受け入れられるもの:

```json
"triggers": {
  "falling": { "min_blocks": 3 }
}
```

オブジェクト内の `min_blocks` に対して受け入れられるエイリアス:

- `min_blocks`
- `minBlocks`
- `min_height`
- `minHeight`
- `min`

### `biome` が受け入れられる形式

受け入れられました:

- 文字列: `"minecraft:badlands"`
- 配列: `["minecraft:badlands", "#minecraft:is_overworld"]`
- 単一バイオーム オブジェクト: `{ "name": "minecraft:badlands" }`
- リストオブジェクト: `{ "names": ["minecraft:badlands"] }`
- エイリアス リスト オブジェクト: `{ "biomes": ["minecraft:badlands"] }`

`#` のバイオーム タグもサポートされています。

### `trigger_mode` / `trigger_logic` / `triggers_mode` / `triggers_logic`

トリガーの組み合わせ方法を制御します。

- デフォルト: `ALL` (設定されたすべてのトリガーが一致する必要があります)
- `any` / `or` : 設定されたトリガーはどれも一致する可能性があります

例 (定義/JSON の互換性):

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

## 11) アニメーショントリガー (`on_animation`)

アニメーション名 + タイムコードによるトリガーをサポートします。

### 受け入れられる JSON フォーム (推奨)

文字列フィールドの短い形式:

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

または、直接フィールドに分割します。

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

受け入れられるエイリアス:

- `on_animation_name` / `trigger_animation_name` / `animation_name`
- `on_animation_timecode` / `trigger_animation_timecode` / `animation_timecode` / `timecode`
- `on_animation` / `trigger_on_animation`

### 定義で受け入れられるオブジェクト形式

```json
"on_animation": {
  "name": "mining_forward",
  "timecode": 0.15
}
```

注:

- 現在のアニメーション クリップ名を比較します (大文字と小文字は区別されません)。
- ループクリップをサポート (システムはタイムラップを処理します)
- パルストリガーとして動作します（連続的ではありません）

## 12) 高度なプロパティ (通常は微調整のみ)

これらのプロパティは存在し、サポートされていますが、高度です。

### `ignore_model_rotation_for_emit` / `ignore_model_rotation` / `emit_ignore_model_rotation` / `no_model_rot_emit`

- デフォルト: `true`
- オフセット/放出中心の向きがインハンド パイプラインに適用される方法に影響します。
- アイテムの回転により視覚的なずれが生じる場合に役立ちます

### `synthetic_world_local` / `fake_world_local` / `pseudo_world_local`

- デフォルト: `true`
- ローカル空間の視覚安定性のための特別モード (特に一部のカメラ/シェーダー シナリオ)

### `lock_in_model` / `lock_model` / `pinned_in_model`

- デフォルト: `false`
- `true` の場合、パーティクルはモデル/アイテムにロックされます(カメラ/ワールド ドリフトなし)。
- 動的シミュレーションが無効になっている場合:
  - `velocity` / `drag` / `gravity` モーションなし
  - 軌道なし
  - `size_end` / `alpha_end` 補間なし
  - フレームベースのテクスチャ アニメーションはありません
- `life` は事実上無関係になります (パーティクルはエミッターの存続期間中永続的に残ります)。
- `rate` も `emit_interval` も設定されていない場合、エミッターは 1 回のスポーンを実行します (ティックごとのリスポーンはありません)。

### `world_preview_behind_local` / `world_layer_behind_local` / `world_behind_local` / `release_preview_layer`

- デフォルト: `true`
- ローカル レイヤーの背後にあるワールドパス プレビューを制御します (高度な視覚的動作)

### `world_preview_bias` / `world_layer_bias` / `behind_local_bias` / `release_preview_bias`

- 内部デフォルト: `0.0015`
- クランプ: `0..0.05`

注記：

- このグループは高度な構成です
- 現在の `1.21.11` パイプラインでは、ドリフトを避けるために、遅延リリース/ワールド プレビュー フローの一部が簡素化/無効化されました。
- 視覚的なアーティファクトを修正する場合にのみこれらを使用してください。

## 重要なデフォルト (簡単な概要)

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

## 例

### 例 1: 骨についた単純な煙 (定義/互換性のある JSON)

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

機能:

- 煙を継続的に放出します
- 各パーティクルはある程度のランダム性を持って生成されます ( `spread` )
- 粒子は時間の経過とともに消えて縮小します

### 例 2: マイニング トリガーを使用したカスタムの青いグロー (定義オブジェクト)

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

機能:

- `mining` がアクティブな間のみ発行します
- カスタムテクスチャを使用します
- パーティクルを青色に着色します

### 例 3: より高く落下した後にのみ粉塵が発生する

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

機能:

- 小さな落下では作動しません
- 落下が閾値を超えた後に放射を開始します

### 例 4: アニメーションの瞬間にトリガーする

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

機能:

- アニメーション時間/フレームでバーストを放出します。
- 衝撃火花、スラッシュダストなどに適しています。

### 例 5: アイテムの中心を中心に周回する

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

## 実践的なワークフローのヒント

1. 簡単に始めます:
- `type` 、 `bone/target` 、 `rate` 、 `life` 、 `size` 、 `alpha`

2. 次にモーションを追加します。
- `offset` 、 `spread` 、 `velocity`

3. 次に、ビジュアルを調整します。
- `texture` 、 `tint` 、 `fullbright` 、 `light_percent`

4. その場合にのみ、高度な機能を使用します。
- `motion=orbit`
- `trigger_mode=any`
- `on_animation`
- 高度なビジュアル互換プロップ

## トラブルシューティング

### 「何も表示されない」

チェックリスト:

- 有効な `type` ( `minecraft:smoke` など)
- `count > 0`
- `chance > 0`
- `alpha > 0` および `size > 0`
- トリガー条件が実際に発生している
- `F3 + T` を使用してパックをリロードします

### 「トリガーがかからない」

- `triggers` (オブジェクト) または `trigger_*` (直接フィールド) を使用しているかどうかを確認します。
- 複数のトリガーを使用する場合は、デフォルトが `ALL` であることを覚えておいてください。
- `trigger_mode=any` をテストします
- `attacking` の場合、有効なダメージ可能なターゲットが必要です
- `useItem` の場合、アイテムをアクティブに使用している必要があります (使用を保留)
- `mining` の場合、アクティブなマイニング状態/ブロックを目指す必要があります

### 「カスタム テクスチャが表示されない」

- 完全な名前空間パスを使用してテストします
- `.png` を確認してください
- `assets/<namespace>/...` でファイルの場所を確認します
- 明示的な `textures/particle/...` を試してください

### 「発光/明るさが間違っているように見えます」

- `fullbright` は最終結果の多くを制御します
- `light_percent` は明るさを制限できます (例: 50)
- 定義内の `emissive_*` オブジェクト フィールドは無視されます (ノイズを減らすために、JSON では `fullbright` / `light_percent` を推奨します)