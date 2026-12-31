---
title: Excelを複数人で同時に編集する｜共同編集の注意点
date: 2027-01-01T00:32:00+09:00
category: productivity
description: チームで1つのExcelを同時に編集したいのに「ロックされています」と出る人へ。共同編集に必要な保存場所・形式・バージョン、旧来の「共有ブック」との違い、並べ替えやフィルターで困らないシートビュー、よくある失敗を公式情報をもとにまとめました。
tags: [Excel, 共同編集, OneDrive, SharePoint, 在宅ワーク]
---

:::reader
チームで集計表を作っていて、みんなで1つのExcelに入力したいんです。でも、誰かが開いていると「ロックされています」と出て編集できなくて…。同時に編集する方法はありますか？
:::

:::writer
Excelには、**複数の人が同時に同じブックを編集できる「共同編集」**の機能があります。使うには、**保存場所・ファイルの形式・Excelのバージョン**の3つの条件をそろえる必要があるんです。順番に確かめていきましょう！
:::

Excelの共同編集は、==OneDriveかSharePointに保存したブックを、対応したExcelで開く==と使えます。条件がそろっていないと、ほかの人が開いているあいだ「ロック」されて編集できません。

この記事では、==共同編集に必要な条件、ロックされるときの確認、並べ替えやフィルターで困らないコツ==を、Microsoftの公式サポートをもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **ブックはOneDriveかSharePoint（Microsoft 365）に保存**する。共有フォルダやほかのクラウドでは共同編集できない
2. **形式は .xlsx・.xlsm・.xlsb**。**Excel 2016・2019・2021 LTSC**は共同編集に対応していないので、Microsoft 365のExcelかWeb版を使う
3. **並べ替えやフィルターは全員の表示が変わる**。自分だけの表示にしたいときは「シートビュー」を使う
:::

## 共同編集を使うための条件

Microsoftのサポートによると、共同編集を使うには次の条件をそろえる必要があります。==1つでも当てはまらないと、ほかの人が開いているあいだブックがロックされる==ことがあります。

| 条件 | 共同編集できる | 共同編集できない例 |
|---|---|---|
| 保存場所 | OneDrive、OneDrive for Business、SharePoint（Microsoft 365） | PCのフォルダ、ネットワークの共有フォルダ、ほかのクラウドストレージ |
| ファイルの形式 | .xlsx、.xlsm、.xlsb | Strict Open XML形式 |
| Excelのバージョン | Microsoft 365のExcel、Web版のExcel | Excel 2016・2019・2021 LTSC |
| 保護・暗号化 | なし | パスワードでの暗号化、アクセス制限（IRM）、ActiveXコントロールを含む |

==共同編集に対応していないExcelで1人でも開いていると、対応したExcelを使っている人も含めて、全員がロックされる==とMicrosoftは説明しています。チームの全員が使っているExcelを確かめておきましょう。

:::figure 共同編集できるかの確認の順番
<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="arxc" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<text x="200" y="20" font-size="13" fill="#2b2d2f" text-anchor="middle" font-weight="bold">上から順に確かめる</text>
<rect x="20" y="32" width="250" height="44" rx="6" fill="#ffffff" stroke="#b9bfc4"/>
<text x="32" y="51" font-size="12" fill="#2b2d2f" font-weight="bold">1 保存場所</text>
<text x="32" y="68" font-size="11" fill="#5f6670">OneDrive・SharePointにある？</text>
<rect x="20" y="88" width="250" height="44" rx="6" fill="#ffffff" stroke="#b9bfc4"/>
<text x="32" y="107" font-size="12" fill="#2b2d2f" font-weight="bold">2 ファイルの形式</text>
<text x="32" y="124" font-size="11" fill="#5f6670">.xlsx・.xlsm・.xlsb？</text>
<rect x="20" y="144" width="250" height="44" rx="6" fill="#ffffff" stroke="#b9bfc4"/>
<text x="32" y="163" font-size="12" fill="#2b2d2f" font-weight="bold">3 全員のExcel</text>
<text x="32" y="180" font-size="11" fill="#5f6670">Microsoft 365版かWeb版？</text>
<rect x="20" y="200" width="250" height="44" rx="6" fill="#ffffff" stroke="#b9bfc4"/>
<text x="32" y="219" font-size="12" fill="#2b2d2f" font-weight="bold">4 保護・暗号化</text>
<text x="32" y="236" font-size="11" fill="#5f6670">パスワードの暗号化がない？</text>
<line x1="145" y1="76" x2="145" y2="86" stroke="#1f8a70" stroke-width="2" marker-end="url(#arxc)"/>
<line x1="145" y1="132" x2="145" y2="142" stroke="#1f8a70" stroke-width="2" marker-end="url(#arxc)"/>
<line x1="145" y1="188" x2="145" y2="198" stroke="#1f8a70" stroke-width="2" marker-end="url(#arxc)"/>
<line x1="145" y1="244" x2="145" y2="256" stroke="#1f8a70" stroke-width="2" marker-end="url(#arxc)"/>
<rect x="20" y="258" width="250" height="34" rx="6" fill="#eef7f4" stroke="#1f8a70"/>
<text x="145" y="280" font-size="12" fill="#1f8a70" text-anchor="middle" font-weight="bold">共同編集できる</text>
<rect x="285" y="32" width="105" height="212" rx="6" fill="#ffffff" stroke="#c07a10"/>
<text x="337" y="58" font-size="11" fill="#c07a10" text-anchor="middle" font-weight="bold">どれか1つでも</text>
<text x="337" y="76" font-size="11" fill="#c07a10" text-anchor="middle" font-weight="bold">合わないと</text>
<text x="337" y="110" font-size="11" fill="#2b2d2f" text-anchor="middle">ほかの人が</text>
<text x="337" y="128" font-size="11" fill="#2b2d2f" text-anchor="middle">開いている間は</text>
<text x="337" y="146" font-size="11" fill="#2b2d2f" text-anchor="middle">ロックされる</text>
<text x="337" y="186" font-size="10" fill="#5f6670" text-anchor="middle">古いExcelの人が</text>
<text x="337" y="202" font-size="10" fill="#5f6670" text-anchor="middle">1人いると</text>
<text x="337" y="218" font-size="10" fill="#5f6670" text-anchor="middle">全員がロック</text>
</svg>
:::

## 共同編集のはじめ方

Microsoftのサポートでは、共同編集をするときは**自動保存をオン**にしておくことが勧められています。ブックがOneDriveやSharePointに保存されていると、自動保存がオンになります。

ブックを共有するには、Excelの右上の**［共有］**から、いっしょに編集する人を選びます。==ほかの人の変更は数秒で反映され、ほかの人が選んでいるセルは色の枠で表示==されます。

:::point 共同編集を始める前の準備
- ブックを**OneDriveかSharePoint**に保存し直す
- **自動保存**がオンになっているか確かめる
- 全員が**Microsoft 365のExcelかWeb版**で開けるか確かめる
- パスワードでの暗号化がかかっていれば、**［ファイル］→［情報］→［ブックの保護］**から外せるか検討する
:::

保存した内容をあとで戻したいときは、バージョン履歴が役立ちます。使い方は[ファイルの自動保存とバージョン履歴](/articles/autosave-version-history/)にまとめています。

## 旧来の「共有ブック」とのちがい

Excelには、以前から**「共有ブック」**という機能もあります。Microsoftのサポートでは、共有ブックは**多くの制限がある古い方法**で、==共同編集に置き換えられた==と説明されています。

| 項目 | 共同編集 | 共有ブック（旧来） |
|---|---|---|
| 保存場所 | OneDrive・SharePoint | ネットワークの共有フォルダ |
| 変更の反映 | 数秒で反映される | （制限が多い古い方法） |
| おすすめ度 | Microsoftが勧める方法 | 制限が多く、置き換えられた |

共有ブックの設定が残っていると、共同編集の妨げになることがあります。共同編集を使うなら、共有ブックの設定を外しておきましょう。

## 並べ替えやフィルターは「シートビュー」で

共同編集中に**並べ替えやフィルター**をすると、==ブックを開いている全員の表示が変わってしまいます==。ほかの人が入力している途中で表が並べ替わると、作業のじゃまになります。

Microsoftのサポートによると、**シートビュー**を使うと、ほかの人の表示を変えずに、自分だけの並べ替えやフィルターをかけられます。［表示］タブの**［シートビュー］→［新規］**から作ります。共同編集中に並べ替えやフィルターをすると、自分だけに適用するか全員に適用するかを、Excelが尋ねてくれます。

:::memo シートビューの注意点
シートビューは、自分だけのものではありません。同じブックを共有している人も、［表示］タブの［シートビュー］から見られます。名前を付けておくと、誰のビューか分かりやすくなります。
:::

## よくある失敗

:::warn こんな共同編集に注意
- **ブックをメールに添付して回す**：それぞれが別のファイルを直すことになり、どれが最新か分からなくなる
- **PCに同期したファイルを、それぞれのPCで別々に編集する**：「競合」ファイルができることがある（[クラウド同期の「競合」ファイルとは](/articles/cloud-sync-conflict-files/)）
- **黙って並べ替える**：ほかの人の表示が変わってしまう。シートビューを使う
- **同じセルを同時に直す**：入力がぶつかることがある。担当する範囲やシートを分けておく
:::

==共同編集では、担当するシートや列を先に決めておく==と、入力がぶつかりにくくなります。コメントで相談するときのコツは[共同編集のコメントと提案モード](/articles/document-comments-suggestions/)も参考にしてください。

## 買い足すならこの順番

:::writer
共同編集で大きな表を扱うなら、**表を広く見渡せる画面**があると、ほかの人の入力も確かめやすくなります。数字の入力が多いなら、**テンキー**も便利ですよ。
:::

:::product 1|24型前後の外部モニター|モニター 24インチ USB-C
**こんな人に**：ノートPCの画面では、Excelの表が狭く感じる人

- 表の列や行を広く表示できる
- ほかの人が選んでいるセルの色の枠も、見つけやすくなる
- ノートPCの画面と並べて、資料と表を同時に見られる

**選ぶときのチェック**：画面サイズと解像度、入力端子、スタンドの高さ調整
:::

:::product 2|外付けのテンキー|テンキー ワイヤレス
**こんな人に**：テンキーのないノートPCで、数字をたくさん入力する人

- 数字を右手だけで、すばやく入力できる
- 使わないときは片づけられる
- ワイヤレスのものは、机の上に置く場所を選びやすい

**選ぶときのチェック**：つなぎ方（USB・Bluetooth）、キーの配列、電源（乾電池か充電式か）
:::

:::item EIZO FlexScan EV2490|-|https://www.eizoglobal.com/products/flexscan/ev2490/
在宅ワーク向けの、24型クラスのモニターの一例です。

- 23.8型、解像度1920×1080（メーカー公式サイトより）
- USB-Cケーブル1本で映像表示とPCへの給電（最大70W）ができる（同上）
- 入力はUSB-C（DisplayPort Alt Mode）、DisplayPort、HDMI（同上）
:::

## よくある質問

### Q. Excel 2019を使っている人がいます。共同編集できますか？

Microsoftのサポートによると、Excel 2016・2019・2021 LTSCは共同編集に対応していません。その人はWeb版のExcelで開くと、共同編集に参加できます。外付けのテンキーの選び方は[テンキーは必要？](/articles/numeric-keypad-tenkey/)で紹介しています。

### Q. マクロ付きのブック（.xlsm）でも共同編集できますか？

ファイルの形式としては、.xlsmも共同編集に対応しています。ただし、暗号化やActiveXコントロールなど、共同編集に対応していない機能が含まれていると使えません。

### Q. 誰がどこを編集しているか分かりますか？

共同編集中は、ほかの人が選んでいるセルが色の枠で表示されます。よく使う操作のショートカットは[Excelでよく使うショートカット](/articles/excel-shortcuts-basics/)にまとめています。

## まとめ

:::summary この記事のまとめ
1. **OneDriveかSharePointに保存**し、**.xlsx・.xlsm・.xlsb**の形式で使う
2. **全員がMicrosoft 365のExcelかWeb版**で開く。古いExcelの人が1人いると全員がロックされる
3. **並べ替え・フィルターはシートビュー**で、担当する範囲は先に決めておく
:::

まずは、チームの集計表の保存場所と、全員が使っているExcelのバージョンを確かめてみてください。条件がそろえば、ファイルを回さなくても、みんなで同時に入力できるようになります。

[[shop:モニター 24インチ USB-C|USB-C対応のモニターを探す]]

## 参考情報

- [Excel ブックの共同編集を使用して同時に共同作業を行う（Microsoft サポート）](https://support.microsoft.com/ja-jp/excel/get-started/collaborate-on-excel-workbooks-at-the-same-time-with-co-authoring?ui=ja-jp&rs=ja-jp&ad=jp)
- [Excel ファイルの編集中にロックされる（Microsoft サポート）](https://support.microsoft.com/ja-jp/office/excel-%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E7%B7%A8%E9%9B%86%E3%81%8C%E3%83%AD%E3%83%83%E3%82%AF%E3%81%95%E3%82%8C%E3%81%A6%E3%81%84%E3%82%8B-6fa93887-2c2c-45f0-abcc-31b04aed68b3)
- [共有ブック機能について（Microsoft サポート）](https://support.microsoft.com/ja-jp/excel/about-the-shared-workbook-feature)
- [Excel でのシート ビューの作成と管理（Microsoft サポート）](https://support.microsoft.com/ja-jp/excel/create-and-manage-sheet-views-in-excel)
- [自動保存とは（Microsoft サポート）](https://support.microsoft.com/ja-jp/office/%E8%87%AA%E5%8B%95%E4%BF%9D%E5%AD%98%E3%81%A8%E3%81%AF-6d6bd723-ebfd-4e40-b5f6-ae6e8088f7a5?ad=jp&rs=ja-jp&ui=ja-jp)
- [EIZO FlexScan EV2490（EIZO 公式）](https://www.eizoglobal.com/products/flexscan/ev2490/)
