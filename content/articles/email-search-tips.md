---
title: メールを素早く探す｜Outlook・Gmailの検索のコツ
date: 2026-12-28T18:32:00+09:00
category: productivity
description: 「あのメール、どこだっけ」と受信トレイをさかのぼって探している人へ。Gmailの検索演算子（from:、has:attachment、after:など）、Outlookの検索フィルターと検索の書き方、探しやすくする習慣、見つからないときの確認ポイントを公式ヘルプをもとにまとめました。
tags: [メール, 検索, Gmail, Outlook, 効率化]
---

:::reader
「先月送った見積書のメール、もう一度送ってもらえますか？」と言われて、受信トレイをずっとスクロールしていました。キーワードで検索しても、関係ないメールがたくさん出てきて…。
:::

:::writer
メールの検索は、**「誰から」「いつ」「添付ファイルがあるか」**で絞り込むと、ぐっと早く見つかります。GmailにもOutlookにも、そのための書き方や絞り込みの機能があるんです。順番に見ていきましょう！
:::

メールが増えるほど、==キーワードだけの検索では目的のメールが埋もれ==やすくなります。送った人や期間、添付ファイルの有無で絞り込めば、探す時間を短くできます。

この記事では、==Gmailの検索演算子と、Outlookの検索フィルター・検索の書き方==を、GoogleとMicrosoftの公式ヘルプをもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **「誰から」「いつ」「添付の有無」の3つで絞り込む**。キーワードはそのあとに加える
2. **Gmailは「from:」「has:attachment」「after:」「before:」**などを検索ボックスに入力して組み合わせる
3. **Outlookは検索ボックスの横のフィルターで、送信者・添付ファイル・期間を指定**できる。「from:」などの書き方も使える
:::

## 探すときは「誰から・いつ・添付」で絞る

メールを探すときは、==キーワードの前に、条件で絞り込む==のがコツです。

| 絞り込む条件 | 例 | 効果 |
|---|---|---|
| 誰から（送信者） | 取引先の担当者のアドレス | 関係ない人のメールを除ける |
| いつ（期間） | 先月の初めから終わりまで | 古いメールや新しいメールを除ける |
| 添付ファイルの有無 | 添付ありだけ | 資料を探すときに便利 |
| キーワード | 「見積」「請求書」 | 最後に加えて、さらに絞る |

PCの中のファイルを探す方法は[PC内のファイルをすばやく探す](/articles/file-search-quick/)で解説しています。

:::figure メール検索の絞り込み方
<svg viewBox="0 0 400 290" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar105" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<text x="14" y="20" font-size="12" font-weight="bold">条件を足すほど、候補が減る（説明用）</text>
<rect x="20" y="30" width="360" height="30" rx="4" fill="#e6e8ea"/>
<text x="200" y="50" text-anchor="middle">すべてのメール</text>
<line x1="200" y1="60" x2="200" y2="72" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar105)"/>
<rect x="60" y="76" width="280" height="30" rx="4" fill="#eef7f4" stroke="#1f8a70"/>
<text x="200" y="96" text-anchor="middle">① 誰から（from:）</text>
<line x1="200" y1="106" x2="200" y2="118" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar105)"/>
<rect x="100" y="122" width="200" height="30" rx="4" fill="#eef7f4" stroke="#1f8a70"/>
<text x="200" y="142" text-anchor="middle">② いつ（期間）</text>
<line x1="200" y1="152" x2="200" y2="164" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar105)"/>
<rect x="130" y="168" width="140" height="30" rx="4" fill="#eef7f4" stroke="#1f8a70"/>
<text x="200" y="188" text-anchor="middle">③ 添付あり</text>
<line x1="200" y1="198" x2="200" y2="210" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar105)"/>
<rect x="150" y="214" width="100" height="30" rx="4" fill="#1f8a70"/>
<text x="200" y="234" text-anchor="middle" fill="#ffffff" font-weight="bold">見つかった</text>
<rect x="14" y="254" width="372" height="30" rx="4" fill="#ffffff" stroke="#b9bfc4"/>
<text x="24" y="273" font-size="10">Gmailの例：from:相手のアドレス has:attachment after:2026/11/01</text>
</g>
</svg>
:::

## Gmailの検索演算子

Gmailでは、検索ボックスに==「検索演算子」==という書き方を入力して絞り込めます。Gmailのヘルプでは、次のような演算子が紹介されています。

| 演算子 | 意味（公式ヘルプより） | 例 |
|---|---|---|
| from: | 送信者で絞る | from:me、from:相手のアドレス |
| to: | 宛先で絞る | to:相手のアドレス |
| subject: | 件名に含まれる言葉で絞る | subject:見積 |
| has:attachment | 添付ファイルのあるメール | has:attachment |
| filename: | 添付ファイルの名前や種類で絞る | filename:pdf |
| after: / before: | 指定した日付より後・前に届いたメール | after:2026/11/01 before:2026/12/01 |
| larger: | 指定したサイズより大きいメール | larger:10M |

:::point 演算子は組み合わせて使える
演算子は、==スペースで区切って組み合わせ==られます。たとえば「from:相手のアドレス has:attachment after:2026/11/01」と入力すると、その人から11月以降に届いた添付付きのメールだけを表示できます。書き方を覚えていなくても、検索ボックスの「検索オプション」から同じ条件を入力できます。
:::

Gmailのヘルプでは、容量を空けたいときに「has:attachment larger:10M」で大きな添付ファイル付きのメールを探す方法も紹介されています。

## Outlookの検索

Microsoftのサポートによると、新しいOutlookやOutlook on the webでは、==検索ボックスの横にあるフィルター==から、条件を指定して検索できます。

| 方法 | 内容（公式サポートより） |
|---|---|
| フィルターで絞る | 検索ボックスの右側のフィルターを開き、送信者・宛先・件名・キーワード・期間・添付ファイルなどを指定する |
| 送信者で絞る | 「from:」に続けてメールアドレスを入力する。表示名を使う場合は二重引用符で囲む |
| 添付ファイルで絞る | 「hasattachment:yes」と入力すると、添付ファイルのあるメールを探せる |

:::memo 日付の指定はフィルターを使うと確実
Outlookの検索では、日付の書き方がバージョンや設定によって違うことがあります。==期間を指定するときは、フィルターの期間の欄を使う==と、書き方を気にせずに絞り込めます。古いメールが見つからないときは、検索する範囲（今のフォルダーか、すべてのフォルダーか）も確認しましょう。
:::

Microsoftのサポートには、Outlookの検索がうまく動かないときのトラブルシューティングも公開されています。

## 探しやすくする習慣

検索のしかたに加えて、==メールを送るときや受け取ったときの工夫==で、あとから探しやすくなります。

:::check あとで探しやすくするコツ
- 件名に、案件名や「見積」「請求」などの言葉を入れる
- 返信を重ねて件名と内容がずれたら、件名を直す
- 大事なメールには、ラベルやフラグを付けておく
- 添付ファイルの名前に、日付や案件名を入れる
:::

メールの処理のしかたは[メール処理を早くするコツ](/articles/email-inbox-processing/)で、ファイル名の付け方は[ファイル名の付け方とフォルダ整理](/articles/file-naming-folders/)で紹介しています。

## 見つからないときの確認

検索しても見つからないときは、次の点を確認しましょう。

| 確認すること | 理由 |
|---|---|
| 迷惑メールやゴミ箱のフォルダー | 検索の対象に入っていないことがある |
| 検索する範囲 | 今のフォルダーだけを検索していることがある |
| 送信者のアドレス | 相手が別のアドレスから送っていることがある |
| 期間の指定 | 期間が狭すぎることがある |
| 共有の受信トレイや別のアカウント | 別のアカウントで受け取っていることがある |

検索で見つけたメールを開くときは、心当たりのないリンクや添付ファイルに注意しましょう。見分け方は[フィッシングメールの見分け方](/articles/phishing-email-signs/)で解説しています。

## よくある失敗

:::warn メール検索で起こりがちなこと
- **キーワードだけで探す**：関係ないメールが大量に出てくる
- **よくある言葉で検索する**：「よろしく」「資料」などは多くのメールに含まれる
- **期間を狭くしすぎる**：思っていたより前に届いていることがある
- **迷惑メールのフォルダーを確認しない**：大事なメールが振り分けられていることがある
:::

## 買い足すならこの順番

:::writer
メールの検索は、GmailやOutlookの機能だけで十分に使えます。そのうえで、メールを読む時間が長い人は、画面やキーボードを見直すと、探したり読んだりする作業が楽になります。
:::

:::product 1|縦置きできるモニター（回転対応スタンド）|モニター 縦置き 回転 ピボット
**こんな人に**：メールの一覧や長い本文を、スクロールを減らして読みたい人

- 縦向きにすると、一度に表示できるメールの数が増える
- 長い本文や、返信が重なったメールを読みやすい
- 設定は[モニターの縦置き活用](/articles/monitor-vertical-orientation/)を参考に

**選ぶときのチェック**：縦置き（ピボット）への対応、モニターアームの対応
:::

:::product 2|複数の機器を切り替えられるキーボード|キーボード マルチペアリング 3台
**こんな人に**：PCとスマホの両方でメールを確認・返信する人

- ボタンひとつで、つなぐ機器を切り替えられる
- 検索の文字を素早く入力できる
- 選び方は[マルチペアリングキーボードの選び方](/articles/multi-pairing-keyboard/)を参考に

**選ぶときのチェック**：切り替えられる台数、対応OS、配列
:::

:::item ロジクール K380|-|https://www.logicool.co.jp/content/dam/logitech/ja/business/pdf/k380-multi-device-bluetooth-keyboard.pdf
最大3台の機器を切り替えて使える、Bluetoothキーボードの一例です。

- Easy-Switchで最大3台の機器を切り替え
- 電源：単4形乾電池×2
:::

## よくある質問

### Q. 検索の書き方を覚えられない

Gmailは検索ボックスの「検索オプション」、Outlookはフィルターから、条件を入力欄に入れるだけで検索できます。よく使う条件だけ覚えれば十分です。

### Q. 添付ファイルだけをまとめて探したい

Gmailは「has:attachment」、Outlookは「hasattachment:yes」やフィルターの添付ファイルの項目で、添付ファイル付きのメールに絞り込めます。ファイルの種類まで絞りたい場合、Gmailでは「filename:pdf」のように指定できます。

### Q. 古いメールが検索に出てこない

検索する範囲が今のフォルダーだけになっていないか、アーカイブや別のフォルダーに移動していないかを確認しましょう。Outlookでは、検索の範囲を設定で変えられます。

## まとめ

:::summary この記事のポイント
1. 「誰から」「いつ」「添付の有無」で絞り込み、キーワードは最後に加える
2. Gmailは「from:」「has:attachment」「after:」などの演算子を組み合わせる
3. Outlookはフィルターで送信者・期間・添付を指定し、見つからないときは検索の範囲を確認する
:::

メールの検索は、条件で絞り込むだけで、探す時間が大きく変わります。次にメールを探すときは、==まず送信者で絞り込んでから、キーワードを足す==ことから始めましょう。

[[shop:モニター 縦置き 回転 ピボット|縦置きできるモニターを探す]]

## 参考情報

- Gmail ヘルプ「Gmail の検索を絞り込む」：https://support.google.com/mail/answer/7190?hl=ja
- Gmail ヘルプ「Manage your storage in Drive, Gmail & Photos」：https://support.google.com/mail/answer/6374270?hl=en
- Microsoft サポート「Outlook で検索する方法」：https://support.microsoft.com/ja-jp/office/d824d1e9-a255-4c8a-8553-276fb895a8da
- Microsoft サポート「Find all messages with attachments in Outlook」：https://support.microsoft.com/en-us/outlook/find-all-messages-with-attachments-in-outlook
- Microsoft サポート「Outlook の検索に関する問題のトラブルシューティング」：https://support.microsoft.com/ja-JP/Outlook/troubleshooting-outlook-search-issues
- ロジクール「K380」データシート：https://www.logicool.co.jp/content/dam/logitech/ja/business/pdf/k380-multi-device-bluetooth-keyboard.pdf
