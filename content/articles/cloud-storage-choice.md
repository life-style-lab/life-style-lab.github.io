---
title: 仕事用クラウドストレージの選び方｜OneDrive・Googleドライブ・Dropbox
date: 2026-12-18T00:32:00+09:00
category: productivity
description: 在宅ワークで使うクラウドストレージ、どれを選べばいい？OneDrive・Googleドライブ・Dropboxの特徴、無料で使える容量、使っているOfficeソフトやメールとの相性、会社のルールと個人アカウントの注意、フォルダの同期設定のコツ、よくある失敗をまとめました。
tags: [クラウドストレージ, OneDrive, Googleドライブ, Dropbox, ファイル管理]
---

:::reader
フリーランスで在宅の仕事を始めたけど、資料はどのクラウドに置けばいい？取引先によってGoogleだったりMicrosoftだったりして、全部に入るのも面倒…。
:::

:::writer
迷いますよね。選ぶときは**「普段使っているソフトとの相性」「必要な容量」「取引先や会社のルール」**の3つで考えると決めやすいです。主なサービスの違いから整理しますね！
:::

クラウドストレージは、ファイルをインターネット上に保存して、==どの端末からでも開ける・共有できる・PCが壊れても残る==サービスです。在宅ワークでは、ほぼ欠かせない道具になっています。

この記事では、==主なサービスの特徴と、仕事用に選ぶときの基準、使い方の注意==をまとめます。大きいファイルの送り方は[大きなファイルの送り方](/articles/large-file-sharing/)で解説しています。

:::summary 忙しい人向け：この記事の結論
1. **WordやExcelが中心ならOneDrive、GoogleドキュメントやGmailが中心ならGoogleドライブ**が使いやすい
2. **無料の容量はOneDriveが5GB、Googleは15GB（Gmail・フォトと共通）**。足りなければ有料プランへ
3. **会社員は会社指定のサービスを使う**。個人アカウントに仕事のファイルを置かない
:::

## 主なクラウドストレージの特徴

| サービス | 無料の容量 | 相性のよいソフト・サービス | 向いている人 |
|---|---|---|---|
| OneDrive | 5GB | Word・Excel・PowerPoint、Windows | Microsoft 365を使う人、Windows中心の人 |
| Googleドライブ | 15GB（Gmail・Googleフォトと共通） | Googleドキュメント・スプレッドシート、Gmail | Googleのサービス中心の人 |
| Dropbox | 無料プランあり（容量は公式で確認） | OSやソフトを問わず使いやすい | 取引先とのファイル共有が多い人 |

Microsoftによると、==無料のMicrosoftアカウントには5GBのOneDrive用ストレージ==が付属します。Googleは、==Googleアカウントの15GBの保存容量をGmail・Googleドライブ・Googleフォトで共有==すると説明しています。

有料プランの容量や料金は変わることがあるため、==契約前に各社の公式ページで最新の内容==を確認しましょう。

:::figure クラウドストレージの選び方の流れ
<svg viewBox="0 0 400 290" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar86" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="#1f8a70"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<rect x="90" y="10" width="220" height="36" rx="6" fill="#ffffff" stroke="#c07a10" stroke-width="2"/>
<text x="104" y="33" font-weight="bold" fill="#c07a10">会社指定のサービスがある？</text>
<line x1="200" y1="48" x2="200" y2="66" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<text x="208" y="62" font-size="10" fill="#5f6670">ない（個人など）</text>
<line x1="312" y1="28" x2="326" y2="28" stroke="#c07a10" stroke-width="2"/>
<text x="330" y="24" font-size="10" fill="#c07a10">ある →</text>
<text x="330" y="38" font-size="10" fill="#c07a10">それを使う</text>
<rect x="90" y="70" width="220" height="36" rx="6" fill="#ffffff" stroke="#b9bfc4" stroke-width="2"/>
<text x="110" y="93" font-weight="bold">普段使っているソフトは？</text>
<line x1="150" y1="108" x2="80" y2="134" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<line x1="200" y1="108" x2="200" y2="134" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<line x1="250" y1="108" x2="320" y2="134" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<rect x="14" y="138" width="120" height="70" rx="4" fill="#eef7f4" stroke="#1f8a70"/>
<text x="22" y="158" font-size="10">Word・Excel</text>
<text x="22" y="174" font-size="10">Windows中心</text>
<text x="22" y="198" font-weight="bold" fill="#1f8a70">OneDrive</text>
<rect x="140" y="138" width="120" height="70" rx="4" fill="#eef7f4" stroke="#1f8a70"/>
<text x="148" y="158" font-size="10">Googleドキュメント</text>
<text x="148" y="174" font-size="10">Gmail中心</text>
<text x="148" y="198" font-weight="bold" fill="#1f8a70">Googleドライブ</text>
<rect x="266" y="138" width="120" height="70" rx="4" fill="#eef7f4" stroke="#1f8a70"/>
<text x="274" y="158" font-size="10">取引先ごとにバラバラ</text>
<text x="274" y="174" font-size="10">共有が中心</text>
<text x="274" y="198" font-weight="bold" fill="#1f8a70">Dropboxなど</text>
<rect x="14" y="222" width="372" height="58" rx="4" fill="#ffffff" stroke="#b9bfc4"/>
<text x="24" y="242">▸ 容量が足りなければ、同じサービスの有料プランへ</text>
<text x="24" y="260">▸ 取引先が指定するサービスは「受け取り用」と割り切る</text>
<text x="24" y="276" font-size="10" fill="#5f6670">※容量・料金は変わるため公式ページで確認</text>
</g>
</svg>
:::

## 選ぶときの3つの基準

### 1. 普段使っているソフトとの相性

WordやExcelで資料を作ることが多いなら、==OneDriveに保存するとMicrosoft 365の自動保存やバージョン履歴が使える==ため相性がよいです。詳しくは[ファイルの自動保存とバージョン履歴](/articles/autosave-version-history/)で解説しています。

Googleドキュメントやスプレッドシート、Gmailを中心に使うなら、==Googleドライブにまとめる==と管理しやすくなります。

### 2. 必要な容量

文書や表計算が中心なら、無料の容量でも始められます。写真や動画、デザインデータを扱う場合は、==早めに有料プランを検討==しましょう。Googleは容量をGmailやフォトと共有するため、メールの添付ファイルが多い人は==思ったより早く容量が埋まる==ことがあります。

### 3. 取引先や会社のルール

会社員の場合は、==会社が指定したサービスとアカウントを使う==のが原則です。総務省のテレワークセキュリティガイドラインでも、クラウドの利用を含めたセキュリティ対策について、経営者・システム管理者・勤務者それぞれの役割が示されています。

## 同期の設定で容量と動作を軽くする

クラウドストレージのアプリは、PCのフォルダとクラウドを同期します。すべてのファイルをPCにも保存すると、==PCのストレージが足りなくなる==ことがあります。

OneDriveの「ファイル オンデマンド」のように、==ファイルを必要なときだけダウンロードする機能==を使うと、PCの容量を節約できます。設定方法は[PCのストレージ容量が足りないときの対処](/articles/disk-space-cleanup/)で解説しています。

:::point フォルダの分け方のコツ
クラウドの中も「取引先・案件ごと」「年度ごと」など、ルールを決めてフォルダを作りましょう。ファイル名の付け方は[ファイル名の付け方とフォルダ整理](/articles/file-naming-folders/)が参考になります。
:::

## よくある失敗

:::warn クラウドストレージの使い方で注意したいこと
- **個人アカウントに会社のファイルを保存する**：情報漏えいの原因になる。会社のルールに従う
- **共有リンクを「リンクを知っている全員」にしたまま**：関係のない人にも見られるおそれがある。共有範囲を確認する
- **同期フォルダのファイルを消せば容量が空くと思う**：クラウド側からも消えることがある
- **複数のサービスにバラバラに保存する**：どこに何があるか分からなくなる。メインは1つに決める
- **クラウドだけに頼る**：誤削除やアカウントのトラブルに備えて、大事なデータは別の場所にも控えを残す
:::

## 買い足すならこの順番

:::writer
クラウドストレージは、まず無料の容量で使い勝手を試してみてください。そのうえで、大事なデータを手元にも残しておきたい人は、次のような備えも検討しましょう。
:::

:::product 1|バックアップ用のポータブルSSD|ポータブルSSD USB
**こんな人に**：クラウドの誤削除やアカウントのトラブルに備えたい人

- クラウドとは別の場所にデータの控えを残せる
- 大容量のデータも短時間でコピーしやすい
- 持ち運びやすく、PCの買い替え時のデータ移行にも使える

**選ぶときのチェック**：容量、接続端子、暗号化機能の有無
:::

:::item バッファロー ポータブルSSD SSD-PUTVBシリーズ|-|https://www.buffalo.jp/product/detail/ssd-putvb1.0u3-b.html
USBメモリに近い大きさの、スティック型ポータブルSSDの一例です。

- 容量：250GB／500GB／1.0TB（メーカー公式サイトより）
- インターフェース：USB 3.2（Gen 1）、端子はType-A
- ソフトウェア方式の暗号化（AES 256bit）に対応
:::

バックアップの考え方は[在宅ワークのデータバックアップ](/articles/data-backup-for-remote-work/)で詳しく解説しています。

## よくある質問

### Q. 取引先ごとに違うサービスを使うよう言われます。

受け取り・共有用として、==取引先の指定に合わせてアカウントを用意する==のが無難です。自分の作業用のメインは1つに決め、受け取ったファイルはそこに整理すると迷いません。

### Q. 無料の容量だけで仕事に使えますか？

文書中心なら始められますが、容量がいっぱいになると==新しいファイルの保存や同期ができなくなる==ことがあります。残りの容量を定期的に確認しましょう。

### Q. クラウドに保存すれば、バックアップは不要ですか？

クラウドは便利ですが、==誤って削除した・同期で上書きされた==といった場合に備えて、大事なデータは別の場所にも控えを残すと安心です。

## まとめ

:::summary この記事のまとめ
1. **Word・Excel中心ならOneDrive、Google中心ならGoogleドライブ**
2. **無料はOneDrive 5GB、Google 15GB（Gmail・フォトと共通）**。容量・料金は公式で確認
3. **会社員は会社指定のサービスを使い、共有範囲と同期の設定**に注意する
:::

まずは、普段使っているソフトとメールに合わせて、メインのクラウドを1つ決めてみてください。保存場所が1つにまとまるだけで、ファイルを探す時間が減ります。

[[shop:ポータブルSSD USB|ポータブルSSDを探す]]

## 参考情報

- [Microsoft：OneDrive（オンライン クラウド ストレージ）](https://www.microsoft.com/ja-jp/microsoft-365/onedrive/online-cloud-storage)
- [Google One：プランと保存容量](https://one.google.com/about/plans?hl=ja)
- [Microsoft サポート：Windows 用 OneDrive ファイル オンデマンドでディスク領域を節約する](https://support.microsoft.com/ja-jp/office/save-disk-space-with-onedrive-files-on-demand-for-windows-0e6860d3-d9f3-4971-b321-7092438fb38e)
- [総務省：テレワークにおけるセキュリティ確保](https://www.soumu.go.jp/main_sosiki/cybersecurity/telework/index.html)
- [バッファロー：SSD-PUTVB1.0U3-B 製品ページ](https://www.buffalo.jp/product/detail/ssd-putvb1.0u3-b.html)
