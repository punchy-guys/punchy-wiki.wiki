<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Resource-Pack-Compatibility-Guide-JA-JP">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Specific-Animation-&-More-Tuning-System-JA-JP">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Punchy デバッグ位置と調整ガイド

このページでは、デバッグ位置を有効にする方法と、ゲーム内でアイテムと腕を調整する方法を示します。

## 1. デバッグ位置をオンにする
チャットでこのコマンドを実行します:
```
/punchy debugposition
```
デバッグ位置がオフの場合、調整キーは何もしません。

## 2. 編集できるもの
3つのコンテキストを編集できます:
* アイテム変換 (Item transforms)
* 腕変換 (Arm transforms)
* 腕メッシュ変換 (Arm mesh transforms)

特異性 (Specificity) も選択できます:
* ToolKind によるグループ
* 特定のアイテム ID
* グローバル値

画面上のテキストには、現在のターゲット、手、モード、および軸が表示されます。

## 3. デフォルトのキーバインド
これらは、Punchy Tuning の下のコントロールで変更できます。

ナビゲーション
* コンテキストの切り替え: `INSERT`
* 特異性の切り替え: `PAGE UP`
* 種類またはグループの循環: `HOME`
* 手の切り替え: `PAGE DOWN`

調整モード
* モードの循環: `DELETE`
* 軸の循環: `END`
* 軸を直接設定: `NUMPAD 4`, `NUMPAD 5`, `NUMPAD 6`

変更の適用
* 値を増やす: `UP ARROW` (上矢印)
* 値を減らす: `DOWN ARROW` (下矢印)
* `Sprint` を押し続けると 5倍のステップ
* `Shift` を押し続けると 0.2倍のステップ

保存とリセット
* 調整を保存: `F6`
* 現在のターゲットをリセット: `R`
* 現在のターゲットをミラーリング: `F8`

## 4. コンテキストの仕組み
* ITEM はアイテムを動かします。
* ARM は腕を動かし、アイテムはそれに従います。
* ARM MESH は Punchy の腕メッシュのみを動かし、アイテムは動かしません。

## 5. 特異性の仕組み
* GROUP は ToolKind 全体またはカスタムグループに適用されます。
* SPECIFIC は保持しているアイテムにのみ適用されます。
* GLOBAL はすべてに適用されます。

ARM SPECIFIC モードでは、`HOME` を押すと、保持しているアイテムの `armKind` が変更されます。

## 6. 保存とエクスポート
`F6` を押して保存します:
`config/punchy/punchy_tuning.json`

Punchy は以下も作成します:
`config/punchy/creator_tuning_helper.json`

そのヘルパーファイルには、`item` と `itemSpecific` の変更のみが含まれています。リソースパックの互換ファイルに貼り付けることができます。

腕メッシュを編集した場合は、`punchy_tuning.json` からそれらの部分をコピーしてください。

## 7. ヒント
* JSON を編集した後は、`F3 + T` を使用してリソースパックをリロードしてください。
* ピボットモードはアイテム変換にのみ影響します。
* 画面上のテキストは、編集している内容を確認するための最良の方法です。
