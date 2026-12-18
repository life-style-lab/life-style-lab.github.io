---
title: 画像やPDFの文字をテキストにする｜OCRで書き写しを減らす方法
date: 2026-12-19T06:32:00+09:00
category: productivity
description: スクリーンショットや紙の資料、スキャンしたPDFの文字を、手で打ち直さずにテキストにする方法を整理。WindowsのSnipping Tool、Macのテキスト認識表示（Live Text）、Googleドライブでの変換、スマホの活用、読み取りの精度を上げるコツと、機密情報を扱うときの注意をまとめました。
tags: [OCR, 文字認識, Snipping Tool, Live Text, ペーパーレス]
---

:::reader
取引先から届いたPDFが画像になっていて、文字をコピーできない…。毎回手で打ち直してるけど、時間がかかるし打ち間違いも心配。
:::

:::writer
画像の文字をテキストにする**OCR（文字認識）**を使えば、打ち直しの手間をかなり減らせます。実は、WindowsにもMacにも標準で入っている機能があるんです。使い方を整理しますね！
:::

OCRは、画像の中の文字を読み取ってテキストに変換する技術です。==スクリーンショット、写真、スキャンしたPDF==から文字を取り出し、コピーや検索ができるようになります。

この記事では、==Windows・Mac・Googleドライブで使える方法と、精度を上げるコツ、注意点==をまとめます。紙の書類をデータにする方法は[書類のペーパーレス化](/articles/document-scanner-paperless/)で解説しています。

:::summary 忙しい人向け：この記事の結論
1. **Windowsは Snipping Tool の「テキストアクション」、Macは「テキスト認識表示（Live Text）」**で、画像の文字をそのままコピーできる
2. **スキャンしたPDFは、Googleドライブで「Googleドキュメントで開く」**とテキストに変換できる
3. **読み取り結果は必ず見直す**。数字や固有名詞は間違いやすく、機密情報はクラウドに上げる前に社内ルールを確認
:::

## 主な方法の比較

| 方法 | 使える環境 | 向いている場面 |
|---|---|---|
| Snipping Tool のテキストアクション | Windows 11 | 画面に表示された文字をすぐコピーしたい |
| テキスト認識表示（Live Text） | Mac（写真・プレビューなど） | 写真や画像ファイルの文字をコピーしたい |
| Googleドライブで変換 | ブラウザ（Googleアカウント） | スキャンしたPDFを編集できる文書にしたい |
| スマホのカメラ・写真アプリ | iPhone・Android | 紙の資料や名刺の文字を読み取りたい |

==画面の文字ならSnipping ToolかLive Text、PDF全体ならGoogleドライブ==と使い分けると迷いません。

:::figure OCRで文字をテキストにする流れ
<svg viewBox="0 0 400 270" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar86" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="#1f8a70"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<rect x="14" y="20" width="100" height="110" rx="4" fill="#ffffff" stroke="#b9bfc4" stroke-width="2"/>
<text x="24" y="40" font-weight="bold">画像・PDF</text>
<rect x="24" y="52" width="80" height="7" fill="#b9bfc4"/><rect x="24" y="66" width="70" height="7" fill="#b9bfc4"/><rect x="24" y="80" width="78" height="7" fill="#b9bfc4"/><rect x="24" y="94" width="60" height="7" fill="#b9bfc4"/>
<text x="24" y="120" font-size="10" fill="#5f6670">文字を選べない</text>
<line x1="118" y1="75" x2="146" y2="75" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<rect x="150" y="20" width="100" height="110" rx="4" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="160" y="40" font-weight="bold" fill="#1f8a70">OCR</text>
<text x="160" y="62" font-size="10">Snipping Tool</text>
<text x="160" y="78" font-size="10">Live Text</text>
<text x="160" y="94" font-size="10">Googleドライブ</text>
<text x="160" y="110" font-size="10">スマホ</text>
<line x1="254" y1="75" x2="282" y2="75" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<rect x="286" y="20" width="100" height="110" rx="4" fill="#ffffff" stroke="#b9bfc4" stroke-width="2"/>
<text x="296" y="40" font-weight="bold">テキスト</text>
<text x="296" y="62" font-size="10">コピー・貼り付け</text>
<text x="296" y="78" font-size="10">検索</text>
<text x="296" y="94" font-size="10">編集</text>
<text x="296" y="120" font-size="10" fill="#c07a10">必ず見直す</text>
<rect x="14" y="146" width="372" height="116" rx="4" fill="#ffffff" stroke="#b9bfc4"/>
<text x="24" y="166" font-weight="bold">精度を上げるコツ</text>
<text x="24" y="188">▸ 文字が大きくはっきり写るように拡大・撮影する</text>
<text x="24" y="208">▸ 影・傾き・ピンぼけを避ける（明るい場所で真上から）</text>
<text x="24" y="228">▸ 数字・記号・固有名詞は、元の資料と見比べる</text>
<text x="24" y="248">▸ 機密情報はクラウドに上げる前に社内ルールを確認</text>
</g>
</svg>
:::

## Windows：Snipping Toolのテキストアクション

Windows 11のSnipping Toolには、==画面の切り取り画像から文字を認識してコピーする「テキストアクション」==があります。@ITの解説によると、切り取った画像を開いて「テキストアクション」のボタンを押すと、画像内の文字が選べるようになります。

同じく@ITの記事では、==Windowsキー＋Shift＋Tで、範囲を選んで文字を直接取り出す==ショートカットも紹介されています。アプリのバージョンによって使える機能が違うため、使えない場合はMicrosoft Storeでアプリを更新しましょう。スクリーンショットの撮り方は[スクリーンショットの撮り方と共有のコツ](/articles/screenshot-tips/)で解説しています。

## Mac：テキスト認識表示（Live Text）

Appleのサポート情報によると、Macでは==「プレビュー」や「写真」で、画像の中の文字を選択してコピー==できます。文字をドラッグして選び、Controlキーを押しながらクリックして「テキストをコピー」を選びます。

プレビューで文字を選べない場合は、==「ツール」メニューの「テキスト選択」をオン==にします。写っている電話番号やWebサイトのアドレスは、そのまま電話をかけたりページを開いたりすることもできます。

## Googleドライブ：PDFや画像をテキストに変換

Googleのヘルプでは、==PDFや画像ファイルをGoogleドライブにアップロードし、「アプリで開く」から「Googleドキュメント」を選ぶ==と、テキストに変換できると案内しています。

変換後のドキュメントは、==元のレイアウト（表や段組み）が崩れることがある==ため、文字の取り出しに使うと割り切るのがおすすめです。PDFへの書き込みは[PDFに書き込む方法](/articles/pdf-annotation/)で解説しています。

:::warn 機密情報の扱いに注意
Googleドライブなどのクラウドで変換すると、ファイルがインターネット上に保存されます。取引先の資料や個人情報を含むファイルは、会社のルールで許可されたサービスかを確認してから使いましょう。
:::

## 読み取りの精度を上げるコツ

OCRは便利ですが、==読み取りミスが起きることがある==ため、元の画像の品質が大切です。

| 原因 | 対策 |
|---|---|
| 文字が小さい・ぼやけている | 画面を拡大してから切り取る、高めの解像度でスキャンする |
| 影や反射がある | 明るい場所で、真上から撮影する |
| 紙が傾いている | まっすぐ置き直すか、アプリの補正機能を使う |
| 手書き文字 | 読み取れないことが多い。重要な部分は手で確認 |

==特に数字（0とO、1とl）、記号、人名や社名==は間違いやすいため、元の資料と見比べましょう。

## よくある失敗

- **読み取った数字をそのまま使う**：金額や日付は、必ず元の資料と照合する
- **画質の悪い写真で読み取る**：ピンぼけや影で、誤認識が増える
- **機密資料を無断でクラウドに上げる**：社内ルールを確認する
- **レイアウトまで再現しようとする**：表や段組みは崩れやすい。文字の取り出しに使う

## 買い足すならこの順番

:::writer
画面上の文字なら、まずはOSの標準機能で試してみてください。紙の資料を読み取る機会が多い人は、きれいに読み取れる道具があると精度も手間も改善します。
:::

:::product 1|ドキュメントスキャナー|ドキュメントスキャナー A4 両面
**こんな人に**：紙の資料をまとめてPDFにし、文字を検索できるようにしたい人

- 複数枚をまとめて読み取れるADF付きが便利
- 付属ソフトで、文字を検索できるPDFを作れる製品もある
- 傾きや影が出にくく、OCRの精度が上がりやすい

**選ぶときのチェック**：読み取り速度、ADFの枚数、接続方式、付属ソフトの機能
:::

:::item PFU ScanSnap iX1600|-|https://www.pfu.ricoh.com/scansnap/products/ix1600/
ADF付きのシートフィード型ドキュメントスキャナーの一例です。

- 読み取り速度：A4カラー300dpiで両面・片面とも毎分40枚（メーカー公式サイトより）
- ADF：A4（80g/m²）で最大50枚
- 接続：USB、Wi-Fi（IEEE802.11a/b/g/n/ac）
:::

:::product 2|書画カメラ（ドキュメントカメラ）|書画カメラ USB
**こんな人に**：本や厚い資料を、ページを開いたまま読み取りたい人

- 机に置いた資料を真上から撮影できる
- Web会議で手元の資料を見せるのにも使える
- スキャナーに通せない資料にも対応しやすい

**選ぶときのチェック**：解像度、撮影範囲、対応OS
:::

## よくある質問

### Q. 手書きの文字も読み取れますか？

読み取れる場合もありますが、==活字よりも誤認識が多く==なります。重要な内容は、手で確認・修正しましょう。

### Q. 縦書きの日本語も読み取れますか？

ツールによって対応が違います。うまく読み取れない場合は、==別のツールを試すか、範囲を小さく区切って==読み取ってみましょう。

### Q. 会社のPCでGoogleドライブを使えません。

会社が許可しているツールを使いましょう。==Snipping ToolやLive Textのように、PCの中で処理できる標準機能==が使えることもあります。

## まとめ

:::summary この記事のまとめ
1. **画面の文字はSnipping Tool（Windows）やLive Text（Mac）で直接コピー**
2. **スキャンしたPDFはGoogleドライブで「Googleドキュメントで開く」**とテキストに変換できる
3. **数字や固有名詞は必ず見直し、機密情報は社内ルールを確認**
:::

まずは、次に手で打ち直そうとしている資料で、OSの標準機能を試してみてください。数行の書き写しでも、繰り返せば大きな時間の節約になります。

[[shop:ドキュメントスキャナー A4 両面|ドキュメントスキャナーを探す]]

## 参考情報

- [Apple サポート：Macのプレビューで写真内のテキストを操作する](https://support.apple.com/ja-jp/guide/preview/prvw625a5b2c/mac)
- [Google ドライブ ヘルプ：PDF ファイルや写真ファイルをテキストに変換する](https://support.google.com/drive/answer/176692)
- [@IT：キャプチャー画像をOCRで素早くテキスト化 Snipping Toolの活用法](https://atmarkit.itmedia.co.jp/ait/articles/2406/14/news034.html)
- [@IT：Windows＋Shift＋Tで画像内の文字をコピーするショートカット](https://atmarkit.itmedia.co.jp/ait/articles/2609/04/news014.html)
- [PFU：ScanSnap iX1600 製品ページ](https://www.pfu.ricoh.com/scansnap/products/ix1600/)
