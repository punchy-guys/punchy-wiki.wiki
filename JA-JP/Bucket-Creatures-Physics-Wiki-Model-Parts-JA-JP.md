<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-JA-JP">⬅️</a></td>
<td align="center"><a href="Model-Parts-Bedrock-Items-System-API-JA-JP">➡️</a></td>
</tr>
</table>
</div>

このガイドでは、現在の Punchy パイプラインのバケット クリーチャーに対して物理学を正しく機能させる方法について説明します。

現在のコードのステータス:
- Axolotl: `BedrockAxolPhysicsStateMachine` を使用し、axolotl モデルの検出を必要とします。
- フグ: `BedrockPufferPhysicsStateMachine` を使用し、フグ モデルの検出が必要です。
- その他のクリーチャー: 専用のステート マシンがまだありません (実装が必要)。

## 1. 定義 (JSON)

`model_parts_items/definitions/<your_model>.json` で、次のように設定します。

```json
{
  "physicsFeedback": true
}
```

パーサーによって受け入れられるキーの互換性:
- `physicsFeedback` (推奨)
- `fallingFeedBack` (レガシー)
- `fallingFeedback` (レガシー)

注:
- axolotl の場合、物理を適用するには `physicsFeedback: true` が必要です。
- フグの場合、検出は現在、解決されたフグ モデルに関連付けられていますが、将来の一貫性のために `physicsFeedback: true` を維持します。

## 2. 骨の構造 - ウーパールートル

予期される名前 (大文字と小文字が区別されます):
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

重要な契約:
- ドリフトを避けるために、`head` はえら / 視覚的な頭部構造の親である必要があります。
- `body` は、胴体と脚のメイン構造の親である必要があります。
- `leg1` / `leg2` / `leg4` / `leg5` は、ハイフォール中に上げたポーズに使用される腕/脚です。
- `tail` は、攻撃的な孤立した物理を受け取ってはなりません。階層構造を通じて本体に従う必要があります。

## 3. 骨の構造 - フグ

パファー検出で期待されるベース名:
- `fish` (魚体の根元)
- `body`
- `left_fin` または `fin_left`
- `right_fin` または `fin_right`

推奨:
- `fish` をフグのルート (体 + ヒレ + 子としての追加パーツ) として使用します。
- 「小さな腕」スタイルのフィードバックを受け取ることができるように、ヒレを別のボーンに保持します。

## 4. 正しい階層 (「ゆるい骨」を避ける)

実際的なルール:
- 「くっつく」必要があるものはすべて、動く骨の子である必要があります。

例:
- アホロートル: えらは `head` の子である必要があります。
- アホロートル: 足と尻尾は `body` / 体のチェーンに従う必要があります。
- フグ: 地域に応じて、ヒレはフィッシュ チェーン ( `fish` / `body` ) の子である必要があります。

親が動いているときに子が固まっているように見える場合:
- `.geo.json` で親を確認します
- 本当の親ではなく平行ボーンをアニメートしているかどうかを確認してください

## 5. 個別のクリーチャーとバケツ

バケットはクリーチャーの物理学を継承してはなりません。

ベストプラクティス:
- バケット ボーンには独自の名前 ( `bucket` 、 `water` 、 `handle` など) を使用する必要があります。
- クリーチャーのボーンは分離したままにする必要があります ( `fish` 、 `head` 、 `body` 、 `legs` など)。
- `bone_textures` では、クリーチャーボーンとバケットボーンを別々に宣言します。

## 6. クイック デバッグ チェックリスト

1. `definitions` には `physicsFeedback: true` があります。
2. アイテムはこの定義に解決されます (正しいアイテム/CMD)。
3. ボーン名は 100% 正確に一致します (大文字と小文字は区別されます)。
4. 階層は正しいです (子が正しい親に接続されています)。
5. 移動したいボーンには、実際には立方体、またはレンダリングされた立方体を持つ子が含まれています。
6. アクティブなアニメーションには `disable_physics_bones` との競合はありません。
7. axolotl の場合: `head` / `body` / `legs` が現在の地域に存在することを確認します。
8. フグの場合: 検出可能な `fish` + `body` + ヒレを確認します。

## 7. 生き物ごとに予想される行動

ウーパールートル：
- ジャンプ/落下/着地のフィードバック。
- ハイフォール中は腕が徐々に上がります。
- カメラの反応と歩行動作はステート マシンに統合されています。

フグ：
- より多くの「ゼリー状/弾む」フィードバック。
- ヒレは手足のように反応します。
- ジャンプ/落下/着地とカメラ/歩行の反応はステートマシンで処理されます。