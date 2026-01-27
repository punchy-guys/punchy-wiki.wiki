<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Mod-Debug-Position-JA-JP">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Model-Parts-Guide-JA-JP">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# カスタムアニメーションと調整システム

このページでは、リソースパックにアニメーションを追加または置換する方法と、互換 JSON の `customAnimation` からそれらを呼び出す方法を示します。

## アニメーションファイル
Punchy はこれらのファイルをロードします。

一人称アニメーション
* ベースファイル `assets/punchy/animations/player.animation.json`
* パックファイル `assets/minecraft/punchy/animations/*.animation.json`

マージルール
Punchy は最初にベースファイルをロードします。次に、すべてのパックファイルをロードし、クリップ名でマージします。後のファイルに同じクリップ名がある場合、それは古いものを置き換えます。

変更後は `F3 + T` でリロードしてください。

## Punchy bbmodel の使用方法
これは、Modのアニメーションリソースを利用するための簡略化されたワークフローです。

![Desktop2026-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/924318dd-9df9-4045-83fd-8c8ca31679f0)

bbmodel に関する注意点
* `right_arm` と `left_arm` は、ゲーム内のプレイヤーの腕を制御し、アニメーションを実行する主要なボーンです。
* その中にある `itemgrip_right` と `itemgrip_left` は、アイテムを装着してアニメーションさせるために使用されます。
* これらのボーンは、腕とアイテムのメッシュに位置、回転、スケールのデータを送信します。
* bbmodel 内の3Dキューブは視覚的なガイドに過ぎず、ゲーム内では使用されません。

### 📥 ファイルのダウンロード
[**ここをクリックしてアニメーションパッケージ（.zip）をダウンロード**](https://github.com/punchy-mod/punchy-wiki/releases/download/Release/Punchy.Custom.Animation.Files.zip)

**パッケージに含まれるファイル:**
* `player.animation.json`
* `punchy-player.geo.bbmodel`

> ⚠️⚠️ **グローバル空間（Global space）を使用すると、アニメーションはワールド座標で記録されます。ゲーム内では、Punchyはローカル空間でボーンのトランスフォームを適用し、さらに親のトランスフォーム（腕、カメラなど）も適用します。つまり、グローバルアニメーションは、記録されたグローバル値から一度、そして親の階層からもう一度、計二回トランスフォームが適用されることになります。その結果、ゲーム内では位置のずれや回転の歪みが生じ、「壊れた」ように見えてしまいます。Punchyのアニメーションでは、必ずローカル空間（Local space）でアニメーションを作成してください。そうすることで、キーは親ボーンを基準に保存され、ゲーム内で正しく評価されるようになります。** ⚠️⚠️

---

### 🎥 必須: Cameras プラグイン
<img width="259" height="115" alt="Cameras Plugin" src="https://github.com/user-attachments/assets/1fd87141-8d22-4b45-bbb3-2f21eb6ad337" />

モデルを開く前に **Cameras プラグイン** がインストールされていることを確認して、一人称カメラを有効にしてください。

[GitHub 上の Cameras プラグイン](https://github.com/JannisX11/blockbench-plugins/tree/master/plugins/cameras.js)

---

### 🛠️ ワークフローステップ
1. Blockbench で Punchy bbmodel を **開きます**。
2. アニメーションを **編集または作成** します。
3. `.animation.json` に **エクスポート** します。
4. パック内の `assets/minecraft/punchy/animations/` にファイルを **配置** します。
5. `customAnimation` でクリップ名を **呼び出します**。
6. `F3 + T` で **リロード** します。

注意
* 同じボーン名を維持してください。
* クリップ名が既に存在する場合、ファイルはそれを置き換えます。

## customAnimation エントリ
`item`, `itemSpecific`, または `emptyHand` 内で `customAnimation` を使用できます。
`type` フィールドは大文字と小文字を区別せず、スペース、ハイフン、アンダースコアを無視します。

サポートされているタイプ
* `attack` はコンボ順序 `var_1`, `var_2`, `var_3` を使用します
  * オプションの `critical_hit` はクリティカルヒット用
* `mining` は `name` または `var_1` を使用します
* `useItem` は `name` または `var_1` を使用します
* `hand_in` と `hand_out` はアイテム交換時に再生されます
* `falling_on_ground` は地面に落ちている間にループします
* `falling_on_water` は水に落ちている間にループし、存在しない場合は ground にフォールバックします
* `inspect` は検査キーで再生されます
* `triggerable` はカスタムキーで再生されます
* `idle` はアニメーションアイテムモデル用です

例
```json
{
  "itemSpecific": {
    "minecraft:lantern": {
      "customAnimation": [
        { "type": "attack", "var_1": "lantern_attack_1", "var_2": "lantern_attack_2", "critical_hit": "lantern_attack_crit" },
        { "type": "mining", "name": "lantern_mining" },
        { "type": "useItem", "name": "lantern_use" },
        { "type": "hand_in", "name": "lantern_hand_in" },
        { "type": "hand_out", "name": "lantern_hand_out" },
        { "type": "falling_on_ground", "name": "lantern_fall_ground" },
        { "type": "falling_on_water", "name": "lantern_fall_water" },
        { "type": "inspect", "name": "lantern_inspect" },
        { "type": "triggerable", "name": "lantern_trigger", "key": "G" }
      ]
    }
  }
}
```

重要な注意点
* `useItem` は唯一の有効な使用タイプです。`use` は無視されます。
* `loop_speed_max` と `loop_speed_ramp` はループクリップでのみ機能します。
* クリップが存在しない場合、Punchy はデフォルトのロジックを使用します。
* 各タイプの最初のエントリのみが使用されますが、`triggerable` はキーで一致します。

## 左と右のサフィックス
`_left` または `_right` を追加すると、Punchy はアクションをトリガーした手を使用します。
サフィックスを追加しない場合、`name` をそのまま使用します。
選択したクリップに `dual_handed` がある場合、両手で再生されます。

## トリガー可能なキー (Triggerable keys)
有効なキーの例
* `G`, `H`, `1`, `0`
* `F1` から `F25`
* `INSERT`, `HOME`, `PAGEUP`, `PAGEDOWN`, `END`
* `NUMPAD5`, `KP5`, `KEY.KEYPAD.5`

複数のトリガー可能なエントリが存在する場合、Punchy はキーに一致する最初のものを使用します。

## 最後のフレームで保持
`loop` を `hold_on_last_frame` に設定して、最後のポーズでフリーズできます。

例
```json
{
  "animations": {
    "shield_hold": {
      "loop": "hold_on_last_frame",
      "bones": {}
    }
  }
}
```

## エフェクトとタイムライン
Punchy は `effects`, `effect`, `events`, `event`, および `timeline` からエフェクトを読み取ります。
文字列、配列、またはオブジェクトを使用できます。文字列内で複数のエフェクトを区切るにはセミコロンを使用します。

一般的なエフェクト
* `dual_handed`
* `disable_tuning`
* `disable_arm_tuning`
* `start_mesh_animation`, `loadstart`, `load_start`
* `left_switch_item_<id>` および `right_switch_item_<id>`
* `hide_left_switch_item` および `hide_right_switch_item`
* `hide_item`

タイムラインの例
```json
{
  "animations": {
    "swap_demo": {
      "timeline": {
        "0.2": "right_switch_item_minecraft:torch",
        "0.7": "hide_right_switch_item"
      }
    }
  }
}
```

## サウンドエフェクト
アニメーション JSON に `sound_effects` を追加できます。

例
```json
{
  "animations": {
    "charge": {
      "sound_effects": {
        "0.0": "load_bow",
        "0.6": { "effect": "pancada_chaves" }
      }
    }
  }
}
```

サウンドルール
* Punchy は `assets/punchy/sounds/animationssounds/<name>.ogg` を読み取ります。
* 新しいサウンド名を追加する場合は、`assets/punchy/sounds.json` を含めてください。
