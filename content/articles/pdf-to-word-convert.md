---
title: PDFをWordで編集する｜変換とレイアウト崩れの対策
date: 2026-12-31T18:32:00+09:00
category: productivity
description: もらったPDFを直したいのに、Wordで開いたら表や改行が崩れた人へ。WordでPDFを開くしくみ、崩れやすいPDFの見分け方、Acrobatの書き出し、Googleドキュメントで開く方法、スキャンしたPDFの文字認識（OCR）を公式情報をもとにまとめました。
tags: [PDF, Word, 変換, レイアウト, OCR]
---

:::reader
取引先からもらったPDFの申込書を、少し直して使いたいんです。でも、Wordで開いてみたら表がずれたり、改行がおかしくなったりして…。きれいに変換する方法はありますか？
:::

:::writer
PDFは「見た目」を保存する形式なので、**Wordに変換すると、元とまったく同じにはならないことがある**んです。崩れやすいPDFを見分けて、方法を選べば、直す手間を減らせますよ。順番に見ていきましょう！
:::

PDFをWordで編集するときは、==「どんなPDFか」で変換のしやすさが大きく変わります==。文字が中心のPDFは変換しやすく、図や表が多いPDF、スキャンしたPDFは崩れやすくなります。

この記事では、==WordでPDFを開く方法と、Acrobat・Googleドキュメントでの変換、崩れたときの対策==を、Microsoft・Adobe・Googleの公式情報をもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **WordでPDFを開くと、PDFのコピーがWord文書に変換される**。元のPDFはそのまま残る。文字中心のPDFは変換しやすい
2. **表・段組み・脚注・図が多いPDFは崩れやすい**。少しだけ直すなら、変換せずにPDFに書き込むほうが早いこともある
3. **スキャンしたPDFは、文字認識（OCR）が必要**。AcrobatやGoogleドライブで文字をテキストにしてから編集する
:::

## PDFが崩れやすい理由

Microsoftのサポートによると、PDFは**文字・画像・図形の「位置」**を保存しますが、==段落や表、段組みといった「構造」の情報はほとんど持っていません==。Wordは、PDFの中身から構造を推測してWord文書に組み立て直します。

そのため、変換後の文書は**元のPDFと同じ見た目にならない**ことがあります。改行や改ページの位置が変わったり、脚注が普通の文字として扱われたりすることもあります。

| PDFの種類 | 変換のしやすさ | 注意点 |
|---|---|---|
| Wordなどから作った、文字が中心のPDF | 変換しやすい | 改行や改ページの位置が変わることはある |
| 表・段組み・脚注が多いPDF | 崩れやすい | 表がずれたり、脚注が本文にまざったりする |
| グラフや図が中心のPDF | 崩れやすい | ページ全体が画像になり、文字を編集できないことがある |
| 紙をスキャンしたPDF | 文字認識が必要 | OCRで文字をテキストにしないと編集できない |

:::figure PDFの種類で変わる、Wordで編集するまでの流れ
<svg viewBox="0 0 400 290" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="arpw2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<text x="200" y="20" font-size="13" fill="#2b2d2f" text-anchor="middle" font-weight="bold">手元のPDFはどれ？</text>
<rect x="10" y="34" width="120" height="56" rx="6" fill="#eef7f4" stroke="#1f8a70"/>
<text x="70" y="58" font-size="12" fill="#2b2d2f" text-anchor="middle">文字が中心</text>
<text x="70" y="76" font-size="11" fill="#5f6670" text-anchor="middle">（Wordなどで作成）</text>
<rect x="140" y="34" width="120" height="56" rx="6" fill="#ffffff" stroke="#c07a10"/>
<text x="200" y="58" font-size="12" fill="#2b2d2f" text-anchor="middle">表・図が多い</text>
<text x="200" y="76" font-size="11" fill="#5f6670" text-anchor="middle">（段組み・脚注）</text>
<rect x="270" y="34" width="120" height="56" rx="6" fill="#ffffff" stroke="#c07a10"/>
<text x="330" y="58" font-size="12" fill="#2b2d2f" text-anchor="middle">スキャンした</text>
<text x="330" y="76" font-size="11" fill="#5f6670" text-anchor="middle">（紙を読み取った）</text>
<line x1="70" y1="92" x2="70" y2="124" stroke="#1f8a70" stroke-width="2" marker-end="url(#arpw2)"/>
<line x1="200" y1="92" x2="200" y2="124" stroke="#1f8a70" stroke-width="2" marker-end="url(#arpw2)"/>
<line x1="330" y1="92" x2="330" y2="124" stroke="#1f8a70" stroke-width="2" marker-end="url(#arpw2)"/>
<rect x="10" y="128" width="120" height="70" rx="6" fill="#ffffff" stroke="#b9bfc4"/>
<text x="70" y="152" font-size="11" fill="#2b2d2f" text-anchor="middle">Wordでそのまま</text>
<text x="70" y="168" font-size="11" fill="#2b2d2f" text-anchor="middle">開いて編集</text>
<text x="70" y="188" font-size="10" fill="#5f6670" text-anchor="middle">改行のずれを直す</text>
<rect x="140" y="128" width="120" height="70" rx="6" fill="#ffffff" stroke="#b9bfc4"/>
<text x="200" y="152" font-size="11" fill="#2b2d2f" text-anchor="middle">少し直すだけなら</text>
<text x="200" y="168" font-size="11" fill="#2b2d2f" text-anchor="middle">PDFに書き込む</text>
<text x="200" y="188" font-size="10" fill="#5f6670" text-anchor="middle">大きく直すなら変換</text>
<rect x="270" y="128" width="120" height="70" rx="6" fill="#ffffff" stroke="#b9bfc4"/>
<text x="330" y="152" font-size="11" fill="#2b2d2f" text-anchor="middle">先にOCRで</text>
<text x="330" y="168" font-size="11" fill="#2b2d2f" text-anchor="middle">テキストにする</text>
<text x="330" y="188" font-size="10" fill="#5f6670" text-anchor="middle">誤認識を確かめる</text>
<rect x="10" y="214" width="380" height="64" rx="8" fill="#eef7f4" stroke="#1f8a70"/>
<text x="200" y="238" font-size="12" fill="#1f8a70" text-anchor="middle" font-weight="bold">どの方法でも：元のPDFは残しておく</text>
<text x="200" y="260" font-size="11" fill="#2b2d2f" text-anchor="middle">変換後は、元のPDFと見比べて数字や表を確かめる</text>
</svg>
:::

## WordでPDFを開いて編集する

Windows版のWordでは、**［ファイル］→［開く］**からPDFを選ぶと、PDFの内容がWord文書に変換されます。Microsoftのサポートによると、==Wordが作るのはPDFのコピーで、元のPDFは変更されません==。

編集が終わったら、**Word文書として保存**するか、**PDFとして保存**し直せます。相手にPDFで返すなら、［名前を付けて保存］でファイルの種類にPDFを選びましょう。

:::point 変換したあとに見直すところ
- **改行・改ページ**の位置がずれていないか
- **表**の列や罫線がずれていないか
- **脚注**が本文の途中にまざっていないか
- **数字・日付・金額**が元のPDFと同じか
:::

## Acrobatで書き出す

Adobe Acrobatには、PDFをWordの形式に**書き出す**機能があります。Adobeの案内では、「PDFを書き出し」ツールで書き出す形式にMicrosoft Wordを選び、「Word文書」を選んで書き出します。

==スキャンした文字があるPDFは、Wordに変換するときに文字の認識（OCR）が自動で行われる==と説明されています。Adobeは、無料のオンラインツールでPDFをWordに変換する方法も紹介しています。

:::warn 外部のサービスに書類をアップロードする前に
オンラインの変換ツールは手軽ですが、ファイルをインターネット上のサービスに送ることになります。契約書や個人情報を含む書類は、会社のルールで外部のサービスへのアップロードが認められているかを確かめましょう。
:::

## Googleドキュメントで開く

Googleドライブのヘルプによると、ドライブにアップロードしたPDFを右クリックし、**［アプリで開く］→［Googleドキュメント］**を選ぶと、文字をテキストとして取り出せます。

| 保たれやすいもの | 認識されにくいもの |
|---|---|
| 太字・斜体・文字の大きさ・フォントの種類・改行 | 箇条書き・表・段組み・脚注・文末脚注 |

ヘルプでは、==ファイルは2MB以下で、文字がはっきりした、明るさが均一な画像==のほうが変換しやすいとされています。向きが違うときは、アップロードする前に回転させておきましょう。

## スキャンしたPDFは文字認識から

紙をスキャンしたPDFは、文字が**画像**として保存されています。そのままでは文字を編集できないので、先に**OCR（文字認識）**でテキストにします。

文字認識の精度は、スキャンの画質に左右されます。==傾きや影があると、文字をまちがえて読み取ることがある==ので、変換したあとは必ず元のPDFと見比べましょう。OCRのくわしい使い方は[画像やPDFの文字をテキストにする](/articles/ocr-text-from-image/)、スキャンのコツは[プリンターでスキャンしてPCに取り込む](/articles/printer-scan-to-pc/)にまとめています。

## よくある失敗

:::warn こんな変換に注意
- **元のPDFを残さない**：変換がうまくいかなかったとき、元に戻せなくなる
- **数字を見比べずに使う**：OCRの誤認識で、金額や日付がまちがっていることがある
- **崩れた表を一から直す**：少しだけ直すなら、[PDFに書き込む方法](/articles/pdf-annotation/)のほうが早いこともある
- **相手が作った書類を勝手に作り直す**：書式の変更が必要なら、元のWordファイルをもらえないか相談する
:::

==いちばんきれいなのは、元のWordファイルをもらうこと==です。編集が必要なら、まずは相手に元のファイルがあるかを聞いてみましょう。

## 買い足すならこの順番

:::writer
紙の書類をPDFにしてから編集することが多いなら、**きれいに読み取れるスキャナー**があると、文字認識の手直しが減ります。変換後の見比べには、**縦に長く表示できるモニター**も便利ですよ。
:::

:::product 1|ADF（自動給紙）つきのドキュメントスキャナー|ドキュメントスキャナー ADF 両面
**こんな人に**：紙の書類をまとめてPDFにして、編集することが多い人

- 何枚もの書類を、自動でまとめて読み取れる
- 傾きや影の少ない画像にしやすく、文字認識の精度を保ちやすい
- 両面をまとめて読み取れるものもある

**選ぶときのチェック**：1分あたりの読み取り枚数、ADFにセットできる枚数、つなぎ方（USB・Wi-Fi）
:::

:::product 2|縦向きに回せるモニター|モニター 縦置き ピボット
**こんな人に**：元のPDFと変換後のWordを並べて見比べたい人

- 縦向きにすると、A4の書類を1ページまるごと表示しやすい
- ノートPCの画面と並べて、元と変換後を見比べられる
- 長い書類のスクロールが減る

**選ぶときのチェック**：画面を縦に回せるか（ピボット）、画面サイズ、入力端子
:::

:::item PFU ScanSnap iX1600|-|https://www.pfu.ricoh.com/scansnap/products/ix1600/
ADFつきの、ドキュメントスキャナーの一例です。

- 読み取り速度：A4縦で40枚/分（自動・ノーマルなどのモード。メーカー公式ページより）
- 原稿をセットできる枚数：最大50枚（A4・80g/m²）（同上）
- Wi-Fi：IEEE802.11a/b/g/n/ac、2.4GHz・5GHz（同上）
:::

## よくある質問

### Q. Web版のWordでもPDFを変換できますか？

Web版のWordは、デスクトップ版と使える機能がちがうことがあります。うまく変換できないときは、デスクトップ版で開いてみましょう。モニターを縦にして見比べる方法は[モニターの縦置き活用](/articles/monitor-vertical-orientation/)で紹介しています。

### Q. 変換したWordファイルが開けない・崩れて見えます。

使っているWordのバージョンや、相手の環境によって表示が変わることがあります。ファイルの形式の確認は[Word・Excelのファイルが開けない](/articles/office-file-compatibility/)を参考にしてください。

### Q. 図だけのページは、どうやって直せばいいですか？

Microsoftのサポートによると、グラフなどが中心のPDFは、ページ全体が画像になって文字を編集できないことがあります。その場合は、図を作り直すか、元のデータを相手にもらえないか相談しましょう。

## まとめ

:::summary この記事のまとめ
1. **WordでPDFを開くとコピーが変換される**。文字中心のPDFは変換しやすい
2. **表・図が多いPDFは崩れやすい**。少しだけ直すなら、PDFへの書き込みも検討する
3. **スキャンしたPDFは先にOCR**。変換後は元のPDFと見比べて、数字を確かめる
:::

まずは、手元のPDFが「文字が中心」「表や図が多い」「スキャンした」のどれかを確かめてから、方法を選んでみてください。それだけで、崩れた表を直す時間を減らせます。

[[shop:ドキュメントスキャナー ADF 両面|ドキュメントスキャナーを探す]]

## 参考情報

- [Word で PDF ファイルを開く（Microsoft サポート）](https://support.microsoft.com/ja-jp/word/opening-pdfs-in-word)
- [PDF を編集する（Microsoft サポート）](https://support.microsoft.com/ja-jp/word/training/edit-a-pdf)
- [PDFをWordに変換（Adobe）](https://www.adobe.com/jp/acrobat/how-to/pdf-to-word-doc-converter.html)
- [PDFをWordで開く方法（Adobe）](https://www.adobe.com/jp/acrobat/roc/blog/pdf-to-word.html)
- [PDF や写真のファイルをテキストに変換する（Google ドライブ ヘルプ）](https://support.google.com/drive/answer/176692?hl=ja&co=GENIE.Platform%3DDesktop)
- [ScanSnap iX1600（PFU 公式）](https://www.pfu.ricoh.com/scansnap/products/ix1600/)
