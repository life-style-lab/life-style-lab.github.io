---
title: PDFの結合・分割・ページ入れ替え｜無料でできる方法
date: 2026-12-19T21:32:00+09:00
category: productivity
description: 複数のPDFを1つにまとめたい、必要なページだけ取り出したい、ページの順番を入れ替えたい…という人向けに、無料でできるPDFの結合・分割・並べ替えの方法を整理。Macのプレビュー、WindowsのMicrosoft Print to PDF、Adobe Acrobatのオンラインツールの使い分け、注意点とよくある失敗をまとめました。
tags: [PDF, 結合, 分割, ページ入れ替え, ペーパーレス]
---

:::reader
見積書と請求書と資料、別々のPDFになってるのを1つにまとめて送りたい。逆に、長いPDFから数ページだけ抜き出したいこともある。有料ソフトがないとできないの？
:::

:::writer
多くの場合、**無料でできます**。MacならOS標準の「プレビュー」、Windowsなら「Microsoft Print to PDF」やAdobeのオンラインツールが使えます。目的別に整理しますね！
:::

PDFは見た目を崩さずに共有できる便利な形式ですが、==ページの追加や抜き出しのやり方==は意外と知られていません。無料の方法でも、日常の作業の多くはこなせます。

この記事では、==結合・分割・ページの並べ替えのやり方と、使い分けのポイント==をまとめます。PDFへの書き込みは[PDFに書き込む方法](/articles/pdf-annotation/)で解説しています。

:::summary 忙しい人向け：この記事の結論
1. **Macは「プレビュー」だけで、結合・並べ替え・削除までできる**
2. **Windowsで一部のページを抜き出すなら「Microsoft Print to PDF」でページ範囲を指定**。結合はAdobe Acrobatのオンラインツールが手軽
3. **作業前に元のファイルを複製しておき、機密情報はオンラインツールに上げる前に社内ルールを確認**する
:::

## 目的別の方法

| やりたいこと | Mac | Windows |
|---|---|---|
| 複数のPDFを1つにまとめる | プレビューでページを追加 | Adobe Acrobatのオンラインツールなど |
| 一部のページだけ取り出す | プレビューで不要なページを削除して保存 | Microsoft Print to PDFでページ範囲を指定 |
| ページの順番を入れ替える | プレビューのサムネールをドラッグ | Adobe Acrobatのオンラインツールなど |
| ページを削除する | プレビューで選んで削除 | ページ範囲を指定して必要なページだけ保存 |

:::figure PDFの結合・分割・並べ替えのイメージ
<svg viewBox="0 0 400 290" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar86" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="#1f8a70"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<text x="14" y="18" font-size="12" font-weight="bold">結合</text>
<rect x="20" y="28" width="28" height="36" fill="#ffffff" stroke="#5f6670"/><text x="27" y="50" font-size="10">A</text>
<rect x="56" y="28" width="28" height="36" fill="#ffffff" stroke="#5f6670"/><text x="63" y="50" font-size="10">B</text>
<line x1="92" y1="46" x2="120" y2="46" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<rect x="126" y="28" width="28" height="36" fill="#eef7f4" stroke="#1f8a70"/><rect x="132" y="34" width="28" height="36" fill="#eef7f4" stroke="#1f8a70"/><text x="140" y="56" font-size="10">A+B</text>
<text x="214" y="18" font-size="12" font-weight="bold">分割（抜き出し）</text>
<rect x="214" y="28" width="28" height="36" fill="#ffffff" stroke="#5f6670"/><rect x="220" y="34" width="28" height="36" fill="#ffffff" stroke="#5f6670"/><text x="224" y="56" font-size="10">1〜9</text>
<line x1="256" y1="50" x2="284" y2="50" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<rect x="290" y="30" width="28" height="36" fill="#eef7f4" stroke="#1f8a70"/><text x="294" y="52" font-size="10">3〜5</text>
<text x="326" y="52" font-size="10" fill="#5f6670">だけ保存</text>
<text x="14" y="104" font-size="12" font-weight="bold">並べ替え</text>
<rect x="20" y="114" width="40" height="50" fill="#ffffff" stroke="#5f6670"/><text x="35" y="144">1</text>
<rect x="70" y="114" width="40" height="50" fill="#ffffff" stroke="#5f6670"/><text x="85" y="144">3</text>
<rect x="120" y="114" width="40" height="50" fill="#ffffff" stroke="#c07a10" stroke-width="2"/><text x="135" y="144" fill="#c07a10">2</text>
<path d="M140,170 C140,190 90,190 90,172" fill="none" stroke="#c07a10" stroke-width="2" marker-end="url(#ar86)"/>
<text x="170" y="140" font-size="10" fill="#c07a10">サムネールをドラッグして順番を変える</text>
<rect x="14" y="204" width="372" height="78" rx="4" fill="#ffffff" stroke="#b9bfc4"/>
<text x="24" y="224" font-weight="bold">作業前のポイント</text>
<text x="24" y="244">▸ 元のファイルは複製して残しておく</text>
<text x="24" y="262">▸ 機密情報はオンラインツールに上げる前に社内ルールを確認</text>
<text x="24" y="278" font-size="10" fill="#5f6670">▸ 保存後、ページ数と順番を確認してから送る</text>
</g>
</svg>
:::

## Mac：プレビューで結合・並べ替え・削除

Appleのサポート情報によると、Macの==「プレビュー」では、PDFのページの追加、削除、並べ替え、PDF間でのページの移動==ができます。

1. まとめたいPDFの1つ目をプレビューで開き、「表示」→「サムネール」でページの一覧を表示する
2. 「編集」→「挿入」→「ファイルからのページ」で、2つ目のPDFを追加する
3. サムネールをドラッグして、ページの順番を入れ替える
4. 不要なページはサムネールで選んで、「編集」→「削除」

:::warn プレビューの変更は自動で保存される
プレビューでは、加えた変更が自動で保存されることがあります。元のPDFを残したい場合は、作業の前に「ファイル」→「複製」でコピーを作ってから編集しましょう。
:::

## Windows：Microsoft Print to PDFでページを抜き出す

Windowsでは、==印刷機能の「Microsoft Print to PDF」==を使うと、PDFの一部のページだけを新しいPDFとして保存できます。

1. PDFをEdgeなどで開き、Ctrl＋Pで印刷画面を開く
2. プリンターで「Microsoft Print to PDF」を選ぶ
3. ページの範囲を「3-5」のように指定する
4. 「印刷」を押し、保存先とファイル名を決める

==実際のプリンターを選ばない==よう注意しましょう。印刷の仕組みを使うため、しおりやリンクなどが引き継がれないことがあります。

## Adobe Acrobatのオンラインツールで結合する

Adobeは、ブラウザで使えるPDF結合のオンラインツールを提供しています。Adobeによると、==最大100ファイル、各ファイル500ページまで、結合後の合計は1,500ページまで==結合でき、並べ替えもできます。パスワード付きのPDFは、結合の前にパスワードの入力が必要です。

:::memo オンラインツールを使う前に
オンラインツールは、ファイルをインターネット上にアップロードして処理します。取引先の資料や個人情報を含むファイルは、会社で使ってよいサービスかを確認しましょう。会社で許可されたPDFソフトがあれば、そちらを使うのが確実です。
:::

## よくある失敗

- **元のファイルを上書きしてしまう**：作業の前に複製しておく
- **ページの順番やページ数を確認せずに送る**：保存後に最初から最後まで目を通す
- **機密資料をオンラインツールに上げる**：社内ルールを確認する
- **ファイル名が分かりにくい**：「見積書_請求書_2026-12」のように中身が分かる名前にする（[ファイル名の付け方とフォルダ整理](/articles/file-naming-folders/)）
- **スキャンした向きがバラバラ**：まとめる前に、ページの回転も確認する

## 買い足すならこの順番

:::writer
PDFの結合や分割は、多くの場合OSの機能や無料のツールで足ります。紙の書類をPDFにしてからまとめる作業が多いなら、きれいに読み取れるスキャナーがあると手間がぐっと減ります。
:::

:::product 1|ドキュメントスキャナー|ドキュメントスキャナー A4 両面
**こんな人に**：紙の書類をPDFにして、まとめて管理したい人

- 複数枚をまとめて読み取って、1つのPDFにできる
- 両面を一度に読み取れる製品が多い
- ページの向きの自動補正がある製品もある

**選ぶときのチェック**：読み取り速度、ADFの枚数、接続方式、付属ソフト
:::

:::item PFU ScanSnap iX1600|-|https://www.pfu.ricoh.com/scansnap/products/ix1600/
ADF付きのシートフィード型ドキュメントスキャナーの一例です。

- 読み取り速度：A4カラー300dpiで両面・片面とも毎分40枚（メーカー公式サイトより）
- ADF：A4（80g/m²）で最大50枚
- 接続：USB、Wi-Fi（IEEE802.11a/b/g/n/ac）
:::

:::product 2|PDF編集ソフト|PDF 編集 ソフト
**こんな人に**：結合・分割・ページ入れ替えを頻繁に行う人、オンラインツールを使えない人

- PC上で処理できるので、ファイルをアップロードしなくてよい
- しおりやページ番号の追加など、細かい編集にも対応する製品が多い
- 会社で使う場合は、許可されたソフトか確認する

**選ぶときのチェック**：対応OS、必要な機能、買い切りかサブスクリプションか
:::

紙の書類のPDF化は[書類のペーパーレス化](/articles/document-scanner-paperless/)で解説しています。

## よくある質問

### Q. スマホでもPDFを結合できますか？

アプリによってはできます。ただし==画面が小さく、ページの確認がしにくい==ため、ページ数の多いPDFはPCで作業するほうが確実です。

### Q. 結合したらファイルサイズが大きくなりました。

画像の多いPDFをまとめると、サイズが大きくなります。メールで送れない場合は、[大きなファイルの送り方](/articles/large-file-sharing/)を参考に、共有リンクで送る方法を検討しましょう。

### Q. パスワード付きのPDFも結合できますか？

多くのツールでは、==パスワードを入力して開ける状態でないと結合できません==。パスワードが分からない場合は、送ってくれた相手に確認しましょう。

## まとめ

:::summary この記事のまとめ
1. **Macはプレビューで結合・並べ替え・削除までできる**
2. **Windowsは「Microsoft Print to PDF」でページを抜き出し、結合はAdobeのオンラインツールが手軽**
3. **元のファイルを複製し、機密情報はオンラインツールに上げる前に社内ルールを確認**
:::

次に複数のPDFを送るときは、1つにまとめてから送ってみてください。受け取る側が開く手間も減り、資料の見落としも防げます。

[[shop:ドキュメントスキャナー A4 両面|ドキュメントスキャナーを探す]]

## 参考情報

- [Apple サポート：Macのプレビューで PDF のページを追加／削除／移動する](https://support.apple.com/ja-jp/guide/preview/prvw11793/mac)
- [Adobe：PDF結合（オンラインツール）](https://www.adobe.com/jp/acrobat/online/merge-pdf.html)
- [Microsoft Tech Community：How do I split PDF pages into separate files on Windows 11?](https://techcommunity.microsoft.com/discussions/windows11/how-do-i-split-pdf-pages-into-separate-files-on-windows-11/4522178/replies/4522198)
- [PFU：ScanSnap iX1600 製品ページ](https://www.pfu.ricoh.com/scansnap/products/ix1600/)
