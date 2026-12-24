---
title: 電話でWeb会議に参加する方法｜回線が不安定なときの備え
date: 2026-12-25T03:32:00+09:00
category: productivity
description: ネット回線が不安定で会議の音声が途切れる、外出先でPCが使えない…。そんなときに役立つ「電話でWeb会議に参加する（ダイヤルイン）」方法を、Zoom・Teams・Google Meetの公式ヘルプをもとにまとめました。招待状のどこを見るか、ID・PINの入力、電話でのミュートや挙手の操作、使えないケース、事前の準備も紹介します。
tags: [Web会議, 電話参加, ダイヤルイン, 回線トラブル, 在宅ワーク]
---

:::reader
大事な会議の直前にネットが不安定になって、音声がブツブツ途切れました。こういうとき、電話で会議に入れるって聞いたけど、どうやるの？
:::

:::writer
多くのWeb会議ツールには、**電話番号に電話をかけて音声だけで参加する（ダイヤルイン）**仕組みがあります。ただし、主催者側の契約や設定によっては使えないことも。事前に確認しておきたいポイントをまとめますね！
:::

ネット回線が不安定なときや、PCが使えないとき、==電話で会議に参加できれば音声だけでも話し合いに加われます==。会議の招待状に電話番号が書かれていれば、その番号に電話をかけて参加できます。

この記事では、==Zoom・Teams・Google Meetに電話で参加する方法と、使えないケース、事前の準備==を、各社の公式ヘルプをもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **会議の招待状に「電話番号」と「会議ID・PIN」があれば、電話で参加できる**
2. **使えるかどうかは主催者側の契約・設定しだい**。Zoomは有料プランと音声プランの追加、Teamsは主催者の電話会議ライセンス、Meetは Google Workspace の主催者と管理者の設定が必要
3. **電話からのミュートは、ZoomもGoogle Meetも「*6」**。大事な会議の前に、招待状の電話番号をスマホに控えておく
:::

## 電話で参加する流れ

どのツールも、基本の流れは同じです。==招待状に書かれた電話番号に電話をかけ、会議IDやPINを入力==します。

:::figure 電話でWeb会議に参加する流れ
<svg viewBox="0 0 400 280" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar86" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<rect x="14" y="12" width="176" height="96" rx="6" fill="#ffffff" stroke="#5f6670"/>
<rect x="14" y="12" width="176" height="24" rx="6" fill="#e6e8ea"/>
<text x="24" y="29" font-weight="bold">会議の招待状</text>
<text x="24" y="54" font-size="10">参加URL：https://…</text>
<text x="24" y="72" font-size="10" fill="#1f8a70" font-weight="bold">電話番号：03-XXXX-XXXX</text>
<text x="24" y="90" font-size="10" fill="#1f8a70" font-weight="bold">会議ID / PIN：123 456 789#</text>
<line x1="190" y1="60" x2="212" y2="60" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<rect x="216" y="12" width="170" height="96" rx="6" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="226" y="34" font-weight="bold" fill="#1f8a70">電話で参加</text>
<text x="226" y="54" font-size="10">① 電話番号に発信</text>
<text x="226" y="72" font-size="10">② 会議ID・PINを入力して #</text>
<text x="226" y="90" font-size="10">③ 案内に従って参加</text>
<text x="14" y="138" font-size="12" font-weight="bold">電話からの操作（ボタン）</text>
<rect x="14" y="148" width="180" height="56" rx="4" fill="#ffffff" stroke="#1f8a70"/>
<text x="104" y="172" text-anchor="middle" font-size="16" font-weight="bold" fill="#1f8a70">*6</text>
<text x="104" y="194" text-anchor="middle" font-size="10">ミュートの切り替え（Zoom・Meet）</text>
<rect x="206" y="148" width="180" height="56" rx="4" fill="#ffffff" stroke="#1f8a70"/>
<text x="296" y="172" text-anchor="middle" font-size="16" font-weight="bold" fill="#1f8a70">*9</text>
<text x="296" y="194" text-anchor="middle" font-size="10">挙手の切り替え（Zoom）</text>
<rect x="14" y="216" width="372" height="50" rx="4" fill="#ffffff" stroke="#c07a10" stroke-width="2"/>
<text x="24" y="236" font-weight="bold" fill="#c07a10">電話番号が書かれていない招待状もある</text>
<text x="24" y="254" font-size="10">主催者側の契約・設定によっては、電話で参加できない</text>
<text x="200" y="276" text-anchor="middle" font-size="10" fill="#5f6670">番号・IDは例。Zoom・Google Meetの公式ヘルプをもとにした模式図</text>
</g>
</svg>
:::

## ツールごとの参加方法

| ツール | 電話での参加方法（公式ヘルプより） |
|---|---|
| Zoom | 招待状の番号に発信し、ミーティングID → #、参加者ID → #（電話だけで参加するなら#で飛ばせる）、求められたらパスコード → # |
| Microsoft Teams | 招待状のダイヤルイン番号に発信し、会議IDを入力。案内に従って参加する |
| Google Meet | 招待状や予定に書かれた番号に発信し、PINを入力して # |

Zoomでは、==パソコンやスマホのアプリで参加している人が音声だけ電話に切り替える==ときに、参加者IDを入力すると、映像と音声が同じ参加者として表示されます。

:::check 電話での操作
- **ミュートの切り替え**：Zoom・Google Meetは「*6」
- **挙手**：Zoomは「*9」
- **Teams**：電話からの操作は、会議の案内に従う
:::

Teamsのドキュメントによると、主催者が会議を始める前に電話で参加した人は、==ロビーで待つ==ことになります。Google Meetのヘルプでも、会議が始まる前に電話をかけるとPINを認識できないことがあるとされています。

## 電話で参加できないケース

電話で参加できるかどうかは、==参加者側ではなく、主催者側の契約や設定==で決まります。

| ツール | 電話参加に必要なこと（公式情報より） |
|---|---|
| Zoom | 主催者のアカウントが有料プラン以上で、音声プランの追加が必要。主催者が電話参加を許可している |
| Microsoft Teams | 主催者に電話会議のライセンスが必要。電話で参加する人にはライセンスは不要。無料版のTeamsでは電話で参加できない |
| Google Meet | Google Workspaceのユーザーが主催する会議で、管理者がダイヤルインを有効にしている場合に電話番号が追加される |

==招待状に電話番号が書かれていなければ、その会議は電話で参加できない==と考えましょう。大事な会議なら、事前に主催者へ「回線が不安定なときに電話で参加できますか」と確認しておくと安心です。

:::memo 電話料金と番号に注意
Google Meetのヘルプでは、日本は追加料金なしでダイヤルインできる国の一覧に含まれていますが、通話料は契約している電話のプランによってかかることがあります。番号が国ごとに違う場合もあるので、招待状に書かれた番号を確認しましょう。
:::

## 回線トラブルに備えて準備しておくこと

:::check 大事な会議の前に
- 招待状の電話番号と会議ID・PINを、スマホのメモやカレンダーに控えておく
- スマホを充電しておき、イヤホンマイクを用意する
- 電話で参加できない会議なら、スマホのアプリやテザリングでの参加を準備する
- 回線が切れたときの連絡先（主催者のチャット・電話）を確認しておく
:::

ネットの不調への対処は[ネットが遅い・つながらないときの再起動の順番](/articles/router-restart-network-trouble/)、予備の通信手段は[在宅ワークの予備回線](/articles/backup-internet-line/)で解説しています。テザリングで参加するときの通信量は[Web会議のデータ通信量の目安](/articles/web-meeting-data-usage/)も参考にしてください。

## よくある失敗

:::warn 電話参加で起こりがちなこと
- **トラブルが起きてから番号を探す**：招待状を開けず、番号が分からない
- **パソコンの音声を切らずに電話で入る**：ハウリングしたり、二重に参加したりする
- **会議が始まる前にかける**：PINが認識されない、ロビーで待たされる
- **電話のスピーカーで参加する**：周りの音が入りやすく、相手が聞き取りにくい
:::

## 買い足すならこの順番

:::writer
電話参加の準備は、スマホがあれば始められます。長い会議に電話で入ることがあるなら、マイク付きのイヤホンと、スマホ用のモバイルバッテリーがあると安心です。
:::

:::product 1|マイク付きのイヤホン（スマホ用）|イヤホン マイク付き スマホ 有線
**こんな人に**：スマホで電話参加するときに、声をはっきり届けたい人

- 口元に近いマイクで声を拾いやすい
- 両手が空くので、メモを取りながら話せる
- 有線なら充電の心配がない

**選ぶときのチェック**：スマホの端子（イヤホン端子・USB-C・Lightning）、マイクの位置
:::

:::product 2|スマホ用のモバイルバッテリー|モバイルバッテリー USB-C 急速充電
**こんな人に**：長い会議にスマホで参加することがある人

- 会議中にスマホの電池が切れる心配を減らせる
- 停電や回線トラブルのときにも役立つ
- 安全な使い方は[モバイルバッテリーの選び方と安全な使い方](/articles/mobile-battery-safe-use/)も参考に

**選ぶときのチェック**：容量、出力、PSEマークの有無
:::

:::item Anker Power Bank (20K, 87W, Built-In USB-C Cable) A1383|-|https://service.anker.com/product-description/a085g00000GjEw8AAF
スマホやノートPCの充電にも使える、USB-Cケーブル内蔵の大容量モバイルバッテリーの一例です。

- 容量：20,000mAh
- 合計出力：最大87W
- USB-Cポート・内蔵ケーブルで最大65W
:::

## よくある質問

### Q. 電話で参加すると、画面共有は見られない？

電話は音声だけの参加なので、画面共有や映像は見られません。資料が必要な会議なら、事前に資料を受け取っておくか、スマホのアプリで画面を見ながら音声だけ電話で聞く方法もあります。

### Q. パソコンで参加中に、音声だけ電話に切り替えられる？

Zoomでは、参加者IDを入力して電話で参加すると、パソコンやスマホでの参加と電話の音声が同じ参加者として扱われます。切り替えるときは、パソコン側の音声を切ってハウリングを防ぎましょう。

### Q. 個人のアカウントで作った会議にも電話で入れる？

ツールや契約によります。たとえばTeamsの無料版では電話で参加できず、Google Meetも個人のアカウントで主催した会議ではダイヤルインを使えない場合があります。

## まとめ

:::summary この記事のポイント
1. 招待状に電話番号と会議ID・PINがあれば、電話で参加できる
2. 電話参加は主催者側の契約・設定しだい。招待状に番号がなければ使えない
3. 電話からのミュートはZoom・Meetとも「*6」。大事な会議の前に番号を控えておく
:::

電話での参加は、回線トラブルのときの心強い備えです。次の大事な会議の前に、==招待状の電話番号と会議IDをスマホに控えておく==ところから始めましょう。

[[shop:イヤホン マイク付き スマホ 有線|マイク付きイヤホンを探す]]

## 参考情報

- Zoom サポート「電話でZoomミーティングまたはウェビナーに参加」：https://support.zoom.com/hc/ja/article?id=zm_kb&sysparm_article=KB0060577
- Zoom サポート「Joining a Zoom meeting or webinar by phone」：https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0060564
- Microsoft Learn「電話会議に関するよくある質問」：https://learn.microsoft.com/ja-jp/microsoftteams/audio-conferencing-common-questions
- Microsoft サポート「Microsoft Teams で会議に参加する」：https://support.microsoft.com/ja-jp/office/teams-%E3%81%A7%E4%BC%9A%E8%AD%B0%E3%81%AB%E3%82%B3%E3%83%BC%E3%83%AB%E3%82%A4%E3%83%B3%E3%81%99%E3%82%8B-44607421-aeae-4481-8c39-d6b40bc5d554
- Google Meet ヘルプ「ビデオ会議に電話音声を使用する」：https://support.google.com/meet/answer/9518557?hl=ja
- Google Meet ヘルプ「Meet で電話を使用できる国」：https://support.google.com/meet/answer/9683440?hl=ja
- Anker「Anker Power Bank (20K, 87W, Built-In USB-C Cable)」：https://service.anker.com/product-description/a085g00000GjEw8AAF
