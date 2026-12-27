---
title: Excelでよく使うショートカット｜在宅ワークの表作業を速くする
date: 2026-12-27T18:32:00+09:00
category: productivity
description: Excelの表作業で、マウスでの範囲選択やメニュー操作に時間がかかっている人へ。データの端への移動、範囲選択、日付の入力、セル内の改行、書式設定、フィルター、絶対参照の切り替えなど、Microsoft公式の一覧から実務でよく使うショートカットを用途別にまとめました。
tags: [Excel, ショートカット, 表計算, 効率化, 在宅ワーク]
---

:::reader
毎週の集計でExcelを使っていますが、何千行もある表をマウスでスクロールして範囲を選ぶのが大変です。ショートカットを覚えたほうがいいのは分かるけど、多すぎて何から覚えればいいのか…。
:::

:::writer
Excelのショートカットはとても多いので、**よく使う操作から5〜10個**覚えるだけで十分効果があります。Microsoftの公式の一覧から、表作業でよく使うものを用途別に選んでみました。順番に見ていきましょう！
:::

Excelの作業では、==移動・範囲選択・入力==の操作をくり返します。ここをキーボードでできるようになると、マウスに持ち替える回数がぐっと減ります。

この記事では、==Microsoftの公式のショートカット一覧から、表作業でよく使うものを用途別に==まとめます。ここで紹介するのはWindows版のキーです。

:::summary 忙しい人向け：この記事の結論
1. **まず覚えるのは「Ctrl＋方向キー」（データの端へ移動）と「Ctrl＋Shift＋方向キー」（端まで選択）**。大きな表で効果が大きい
2. **入力では「Ctrl＋;」（今日の日付）、「Alt＋Enter」（セル内で改行）、「Ctrl＋D」（上のセルをコピー）**が便利
3. **表の整理は「Ctrl＋T」（テーブル）、「Ctrl＋Shift＋L」（フィルター）、「Ctrl＋1」（書式設定）**。一度に覚えず、週に2〜3個ずつ増やす
:::

## 移動と範囲選択のショートカット

大きな表では、==移動と範囲選択==をキーボードでできるようになると、作業が速くなります。

| 操作 | キー（Windows） | 内容（公式一覧より） |
|---|---|---|
| データの端へ移動 | Ctrl＋方向キー | 今いるデータの範囲の端まで移動する |
| 端まで選択 | Ctrl＋Shift＋方向キー | 同じ行・列の、空白でない最後のセルまで選択を広げる |
| 1つずつ選択を広げる | Shift＋方向キー | 選択範囲を1セルずつ広げる |

:::point 空白のセルがあると止まる
Ctrl＋方向キーは、==データが続いている範囲の端==で止まります。途中に空白のセルがあると、そこで止まるので、表に空白の行や列を作らないようにしておくと使いやすくなります。
:::

:::figure Ctrl＋方向キーとCtrl＋Shift＋方向キーの動き
<svg viewBox="0 0 400 270" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar100" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<text x="100" y="18" text-anchor="middle" font-size="12" font-weight="bold">Ctrl＋↓（移動）</text>
<g stroke="#b9bfc4">
<rect x="40" y="28" width="120" height="22" fill="#ffffff"/>
<rect x="40" y="50" width="120" height="22" fill="#ffffff"/>
<rect x="40" y="72" width="120" height="22" fill="#ffffff"/>
<rect x="40" y="94" width="120" height="22" fill="#ffffff"/>
<rect x="40" y="116" width="120" height="22" fill="#ffffff"/>
<rect x="40" y="138" width="120" height="22" fill="#e6e8ea"/>
</g>
<rect x="40" y="28" width="120" height="22" fill="none" stroke="#1f8a70" stroke-width="3"/>
<rect x="40" y="116" width="120" height="22" fill="#eef7f4" stroke="#1f8a70" stroke-width="3"/>
<text x="100" y="43" text-anchor="middle" font-size="10">スタート</text>
<text x="100" y="131" text-anchor="middle" font-size="10" font-weight="bold" fill="#1f8a70">ここで止まる</text>
<text x="100" y="153" text-anchor="middle" font-size="10" fill="#5f6670">空白</text>
<line x1="170" y1="40" x2="170" y2="126" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar100)"/>
<text x="300" y="18" text-anchor="middle" font-size="12" font-weight="bold">Ctrl＋Shift＋↓（選択）</text>
<g stroke="#b9bfc4">
<rect x="240" y="28" width="120" height="22" fill="#eef7f4"/>
<rect x="240" y="50" width="120" height="22" fill="#eef7f4"/>
<rect x="240" y="72" width="120" height="22" fill="#eef7f4"/>
<rect x="240" y="94" width="120" height="22" fill="#eef7f4"/>
<rect x="240" y="116" width="120" height="22" fill="#eef7f4"/>
<rect x="240" y="138" width="120" height="22" fill="#e6e8ea"/>
</g>
<rect x="240" y="28" width="120" height="110" fill="none" stroke="#1f8a70" stroke-width="3"/>
<text x="300" y="87" text-anchor="middle" font-size="10" font-weight="bold" fill="#1f8a70">まとめて選択</text>
<text x="300" y="153" text-anchor="middle" font-size="10" fill="#5f6670">空白</text>
<rect x="14" y="184" width="372" height="72" rx="4" fill="#ffffff" stroke="#c07a10" stroke-width="2"/>
<text x="24" y="204" font-weight="bold" fill="#c07a10">ポイント</text>
<text x="24" y="222" font-size="10">・データが続いている範囲の端で止まる（途中の空白でも止まる）</text>
<text x="24" y="240" font-size="10">・表に空白の行・列を作らないと、思ったところまで動きやすい</text>
</g>
</svg>
:::

## 入力を速くするショートカット

データを入力するときに便利なショートカットです。

| 操作 | キー（Windows） | 内容（公式一覧より） |
|---|---|---|
| 今日の日付を入力 | Ctrl＋;（セミコロン） | 今日の日付を入力する |
| 今の時刻を入力 | Ctrl＋Shift＋; | 今の時刻を入力する |
| セル内で改行 | Alt＋Enter | 同じセルの中で改行する |
| 上のセルをコピー | Ctrl＋D | 選択範囲の一番上のセルの内容と書式を、下のセルにコピーする |
| セルを編集 | F2 | 選んだセルを編集の状態にし、カーソルを末尾に置く |

:::memo F2で「上書き」を防ぐ
セルを選んでそのまま文字を打つと、もとの内容が上書きされます。==一部だけ直したいときはF2==で編集の状態にしてから直すと、内容を消してしまう失敗を防げます。
:::

## 表を整理するショートカット

集計やチェックの作業では、==テーブル・フィルター・書式設定==をよく使います。

| 操作 | キー（Windows） | 内容（公式一覧より） |
|---|---|---|
| テーブルにする | Ctrl＋T | 「テーブルの作成」ダイアログを開く |
| フィルターのオン・オフ | Ctrl＋Shift＋L | オートフィルターのオンとオフを切り替える |
| セルの書式設定 | Ctrl＋1 | 「セルの書式設定」ダイアログを開く |

テーブルにしておくと、行を追加しても書式がそろいやすく、フィルターも最初から付きます。Ctrl＋Shift＋Lは、Wordなどほかのアプリでは別の操作に割り当てられているので注意しましょう。

## 数式で便利なショートカット

数式を入力するときは、==F4キー==を覚えておくと便利です。

| 操作 | キー（Windows） | 内容（公式一覧より） |
|---|---|---|
| 絶対参照・相対参照の切り替え | 数式の中でセル参照を選んでF4 | 「$」の付き方を順に切り替える |
| 直前の操作をくり返す | F4（数式の外で） | 直前の操作をもう一度行う |

:::point F4は2つの使い方がある
F4は、==数式の中では参照の切り替え、それ以外では直前の操作のくり返し==に使えます。たとえば、セルに色を付けたあと、ほかのセルを選んでF4を押すと、同じ色を付けられます。
:::

## Macで使うときは

Mac版のExcelでは、==CtrlのかわりにCommandを使う==ショートカットがあります。たとえば、上のセルをコピーする操作は、Macでは Command＋D です。キーの組み合わせが違うものもあるので、Mac版の一覧で確認しましょう。

WindowsとMacに共通するショートカットの基本は[作業が速くなるショートカットキー](/articles/keyboard-shortcuts-productivity/)で解説しています。

## 覚え方のコツ

ショートカットは、==一度にたくさん覚えようとしない==のが続けるコツです。

:::check 無理なく覚えるコツ
- まずは、毎日使う操作から2〜3個だけ選ぶ
- 選んだキーを付箋に書いて、モニターの横に貼っておく
- 1週間使って慣れたら、次の2〜3個を追加する
- マウスで操作しそうになったら、いったん手を止めてキーで試す
:::

キーボードでの作業が増えたら、手や指をこまめに休めることも大切です。合間にできるストレッチは[タイピングの合間にできる手と指のストレッチ](/articles/hand-stretch-typing/)で紹介しています。

## よくある失敗

:::warn Excelのショートカットで起こりがちなこと
- **一度にたくさん覚えようとして、どれも定着しない**：毎日使うものから少しずつ
- **セルを選んでそのまま打ち、内容を上書きする**：直すときはF2
- **空白の行がある表でCtrl＋方向キーを使う**：途中で止まる
- **ノートPCでFキーが効かない**：Fnキーと一緒に押す必要がある機種もある
:::

## 買い足すならこの順番

:::writer
ショートカットは、今のキーボードのままで使えます。そのうえで、数字の入力が多い人や、大きな表を広く見たい人は、次のものを検討してみてください。
:::

:::product 1|外付けテンキー|テンキー ワイヤレス
**こんな人に**：ノートPCで、数字をまとめて入力することが多い人

- 電卓のような配列で、数字を素早く入力できる
- 必要なときだけ横に置ける
- 選び方は[テンキーは必要？](/articles/numeric-keypad-tenkey/)を参考に

**選ぶときのチェック**：接続方式、キーの配列、Tabキーなどの有無
:::

:::product 2|24インチ前後の外付けモニター|モニター 24インチ USB-C
**こんな人に**：大きな表を、スクロールを減らして見たい人

- 一度に表示できる行や列が増える
- ノートPCの画面と並べて、元の資料と表を同時に見られる
- 横に長い表なら、ワイドなモニターも選択肢

**選ぶときのチェック**：画面サイズと解像度、接続端子、スタンドの調整
:::

:::item EIZO FlexScan EV2490|-|https://www.eizo.co.jp/products/lcd/ev2490/
USB-Cで接続できる、23.8型のモニターの一例です。

- 23.8型、解像度1920×1080
- USB-Cで70Wの給電に対応
- 入力端子：USB-C、DisplayPort、HDMI
:::

横に長い表を扱うことが多い人は、[ウルトラワイドモニターは仕事に向いている？](/articles/ultrawide-monitor-guide/)も参考にしてください。

## よくある質問

### Q. F4キーを押しても反応しない

ノートPCでは、Fキーが音量や明るさの調整などに割り当てられていて、==Fnキーと一緒に押す==必要がある機種があります。PCの取扱説明書で確認しましょう。

### Q. Ctrl＋;で日付が入らない

日本語入力がオンになっていると、ショートカットが効かないことがあります。半角英数の入力に切り替えてから試してみましょう。

### Q. ショートカットの一覧を見たい

Microsoftのサポートに、Excelのショートカットの一覧が公開されています。印刷して手元に置いておく、よく使うものだけ書き出すといった使い方がおすすめです。

## まとめ

:::summary この記事のポイント
1. まずCtrl＋方向キー（端へ移動）とCtrl＋Shift＋方向キー（端まで選択）を覚える
2. 入力はCtrl＋;（日付）、Alt＋Enter（セル内改行）、Ctrl＋D（上のセルをコピー）、F2（編集）が便利
3. 表の整理はCtrl＋T・Ctrl＋Shift＋L・Ctrl＋1、数式ではF4。週に2〜3個ずつ増やす
:::

Excelのショートカットは、毎日使う操作から少しずつ覚えれば、自然と手が動くようになります。まずは==次に表を開いたとき、Ctrl＋方向キーで表の端まで移動してみる==ことから始めましょう。

[[shop:テンキー ワイヤレス|外付けテンキーを探す]]

## 参考情報

- Microsoft サポート「Excel のキーボード ショートカット」：https://support.microsoft.com/ja-jp/accessibility/excel/keyboard-shortcuts-in-excel
- Microsoft サポート「Keyboard shortcuts in Excel」：https://support.microsoft.com/en-us/office/keyboard-shortcuts-in-excel-1798d9d5-842a-42b8-9c99-9b7213f0040f
- Microsoft サポート「Excel でスクリーン リーダーを使ってワークシートにテーブルを挿入する」：https://support.microsoft.com/ja-jp/office/1ca888e2-b284-4675-871d-89ae012a5dc6
- EIZO「FlexScan EV2490」：https://www.eizo.co.jp/products/lcd/ev2490/
