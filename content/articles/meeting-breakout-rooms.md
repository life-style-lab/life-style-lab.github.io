---
title: ブレイクアウトルームの使い方｜少人数に分かれるWeb会議
date: 2026-12-23T18:32:00+09:00
category: productivity
description: Web会議の参加者を少人数のグループに分けて話し合う「ブレイクアウトルーム」。Teams・Google Meet・Zoomでの作り方と割り当て方法（自動・手動・事前割り当て）、タイマーの設定、主催者が準備しておきたいこと、参加者としての動き方、よくある失敗をまとめました。
tags: [ブレイクアウトルーム, Web会議, Teams, Google Meet, Zoom]
---

:::reader
今度の社内研修で、Web会議の参加者をグループに分けて話し合ってもらうことになりました。ブレイクアウトルームって、どうやって使えばいいの？
:::

:::writer
ブレイクアウトルームは、**1つの会議の中に小部屋を作って、参加者を振り分ける機能**です。ツールごとの作り方と、当日あわてないための準備をまとめますね！
:::

人数の多いWeb会議では、発言する人が限られがちです。ブレイクアウトルームを使うと、==少人数のグループで話し合ってから全体に戻る==、といった進め方ができます。

この記事では、==Teams・Google Meet・Zoomでのブレイクアウトルームの作り方と、主催者・参加者のコツ==を、各社の公式ヘルプをもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **ブレイクアウトルームを作れるのは基本的に主催者（開催者）**。共同主催者にも手伝ってもらうと進めやすい
2. **割り当ては「自動」「手動」「事前割り当て」**から選べる。タイマーを設定すると、時間になったらメインの会議に戻れる
3. **事前に「話し合うお題・時間・戻ったあとの発表方法」**を決めて伝えておくと、ルームでの話し合いが進みやすい
:::

## ブレイクアウトルームの流れ

ブレイクアウトルームは、メインの会議から小部屋に分かれ、時間が来たらメインに戻る、という流れで使います。

:::figure ブレイクアウトルームの流れ
<svg viewBox="0 0 400 280" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar86" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<rect x="100" y="12" width="200" height="48" rx="6" fill="#e6e8ea" stroke="#5f6670"/>
<text x="200" y="32" text-anchor="middle" font-weight="bold">メインの会議</text>
<text x="200" y="50" text-anchor="middle" font-size="10">お題と時間を説明</text>
<line x1="150" y1="60" x2="70" y2="96" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<line x1="200" y1="60" x2="200" y2="96" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<line x1="250" y1="60" x2="330" y2="96" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<rect x="14" y="100" width="112" height="64" rx="6" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="70" y="124" text-anchor="middle" font-weight="bold" fill="#1f8a70">ルーム1</text>
<text x="70" y="144" text-anchor="middle" font-size="10">少人数で話す</text>
<rect x="144" y="100" width="112" height="64" rx="6" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="200" y="124" text-anchor="middle" font-weight="bold" fill="#1f8a70">ルーム2</text>
<text x="200" y="144" text-anchor="middle" font-size="10">少人数で話す</text>
<rect x="274" y="100" width="112" height="64" rx="6" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="330" y="124" text-anchor="middle" font-weight="bold" fill="#1f8a70">ルーム3</text>
<text x="330" y="144" text-anchor="middle" font-size="10">少人数で話す</text>
<rect x="134" y="176" width="132" height="24" rx="12" fill="#ffffff" stroke="#c07a10"/>
<text x="200" y="192" text-anchor="middle" font-size="10" fill="#c07a10">⏱ タイマーで終了</text>
<line x1="70" y1="164" x2="150" y2="222" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<line x1="200" y1="200" x2="200" y2="222" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<line x1="330" y1="164" x2="250" y2="222" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<rect x="100" y="226" width="200" height="46" rx="6" fill="#e6e8ea" stroke="#5f6670"/>
<text x="200" y="246" text-anchor="middle" font-weight="bold">メインに戻る</text>
<text x="200" y="263" text-anchor="middle" font-size="10">各ルームの話を共有</text>
</g>
</svg>
:::

## ツールごとの作り方

ブレイクアウトルームの作り方や上限は、ツールによって違います。

| ツール | 作れる人・主な仕様（公式ヘルプより） |
|---|---|
| Microsoft Teams | 会議の開催者が、会議コントロールの「ルーム」から作成。部屋数を選び、自動か手動で割り当てる。時間制限（タイマー）を設定でき、時間が来るとメインの会議に戻る |
| Google Meet | 主催者が会議中にパソコンから開始。1回の通話で最大100ルーム。Googleカレンダーの予定で事前に設定もできる。タイマーは終了30秒前からカウントダウン |
| Zoom | ホストが最大100のルームに分けられる。自動・手動のほか、参加者が自分で部屋を選ぶ設定や、スケジュール時の事前割り当てもある。管理者の設定で機能を有効にしておく必要がある |

Teamsのヘルプでは、==自動の割り当ては会議の途中からは使えない==と案内されています。途中から参加した人は、手動で割り当てます。

:::memo Zoomで「ブレイクアウトルーム」が出てこない
Zoomでは、ウェブポータルの設定でブレイクアウトルームを有効にしておく必要があります。==設定がグレーで変えられない場合は、アカウントの管理者がロックしている==ので、管理者に依頼しましょう。
:::

## 割り当て方の選び方

| 割り当て方 | 向いている場面 |
|---|---|
| 自動 | 毎回メンバーを入れ替えたい、知らない人同士で話してほしい |
| 手動 | 部署や役割をそろえたい・混ぜたい |
| 事前割り当て | 参加者が多く、当日の作業を減らしたい |
| 参加者が選ぶ（Zoom） | テーマごとに部屋を分けて、興味のある部屋に入ってもらう |

人数が多い会議では、==事前割り当てや共同主催者の協力==で、当日の操作を減らせます。Google Meetでは、会議中に共同主催者を追加できます。

## 主催者が準備しておくこと

:::check ブレイクアウトの前に伝えること
- 話し合うお題（画面共有やチャットに書いておく）
- 話し合う時間と、残り時間の確認方法
- 進行役・記録係・発表係を誰がするか
- メインに戻ったあと、何をどう共有するか
- 困ったときの連絡方法（Zoomの「ヘルプを求める」など）
:::

==お題と時間をチャットに残しておく==と、ルームに移動してからも確認できます。共同で書き込める場所があると、戻ったあとの共有も楽になります。[オンラインホワイトボードの使い方](/articles/online-whiteboard-tools/)も参考にしてください。

:::point 1ルームの人数は話しやすい規模に
人数が多すぎると、ルームの中でも発言しにくくなります。お題に合わせて、==全員が一度は話せる人数==になるよう部屋数を決めましょう。
:::

## 参加者としての動き方

| タイミング | すること |
|---|---|
| ルームに入ったら | 一言あいさつし、進行役・記録係を決める |
| 話し合いの途中 | 残り時間を確認しながら進める |
| 困ったとき | 主催者に助けを求める（Zoomの「ヘルプを求める」など） |
| 終了前 | 発表する内容を短くまとめる |

ルームで話すときも、マイクのミュートやカメラの使い方はメインの会議と同じです。発言のタイミングをつかむには[Web会議のリアクション・挙手機能](/articles/meeting-reactions-hand-raise/)も役立ちます。

## よくある失敗

:::warn ブレイクアウトルームで起こりがちなこと
- **お題を伝えずに分ける**：ルームに入ってから「何を話すんでしたっけ？」となる
- **主催者が使い方を当日はじめて試す**：割り当てやタイマーの操作に手間取る。事前に練習しておく
- **遅れて入った人が割り当てられていない**：メインの会議に1人残ってしまう
- **戻ったあとの発表時間が足りない**：ルームの時間とあわせて、共有の時間も確保する
:::

## 買い足すならこの順番

:::writer
ブレイクアウトルームは追加の機材なしで使えます。少人数で顔を見て話す時間が増えるので、映像と音声を整えておくと話し合いがスムーズです。
:::

:::product 1|マイク付きのUSBヘッドセット|USBヘッドセット マイク付き
**こんな人に**：少人数の話し合いで、声をはっきり届けたい人

- 口元のマイクで声を拾いやすい
- 周りの生活音が入りにくい
- PCにつなぐだけで使えるものが多い

**選ぶときのチェック**：接続端子、マイクの位置、ミュートの操作
:::

:::product 2|外付けWebカメラ|Webカメラ フルHD
**こんな人に**：ノートPCの内蔵カメラの映りが暗い・粗いと感じる人

- 画質や明るさの補正に対応したものがある
- モニターの上に付けて、目線を合わせやすい
- 選び方は[Webカメラは1080pと4Kどちらが必要？](/articles/webcam-resolution-choice/)も参考に

**選ぶときのチェック**：解像度、画角、取り付け方法
:::

:::item ロジクール C920n PRO HDウェブカメラ|-|https://www.logicool.co.jp/ja-jp/shop/p/hd-pro-webcam-c920n
モニターの上に取り付けて使う、外付けWebカメラの一例です。

- フルHD（1080p／30fps）のビデオ
- 視野（画角）：78°
- HD自動光補正に対応
:::

## よくある質問

### Q. 主催者以外もブレイクアウトルームを作れる？

ツールや設定によります。Teamsでは開催者が作成・管理し、Google MeetやZoomでは共同主催者・共同ホストが管理を手伝える場合があります。会議の前に役割を設定しておきましょう。

### Q. ブレイクアウトルームは録画できる？

Google Meetのヘルプでは、ブレイクアウトルームはライブ配信も録画もできないとされています。ほかのツールでも扱いが違うので、記録が必要な場合は、ルームごとに記録係を決めてメモを残しましょう。

### Q. ルームを移動したいときは？

主催者が参加者をほかのルームに移すことができます。Zoomでは、主催者の設定によって参加者が自分でルームを選べる場合もあります。

## まとめ

:::summary この記事のポイント
1. ブレイクアウトルームは主催者が作成し、自動・手動・事前割り当てから選ぶ
2. タイマーを設定すると、時間が来たらメインの会議に戻れる
3. お題・時間・役割・戻ったあとの共有方法を事前に伝えておく
:::

ブレイクアウトルームは、準備さえしておけば、Web会議でも活発な話し合いを作れる機能です。まずは==少人数の打ち合わせで一度試して、割り当てとタイマーの操作に慣れておく==ところから始めましょう。

[[shop:USBヘッドセット マイク付き|USBヘッドセットを探す]]

## 参考情報

- Microsoft サポート「Microsoft Teams でブレークアウト ルームを管理する」：https://support.microsoft.com/ja-jp/teams/meetings/manage-breakout-rooms-in-microsoft-teams
- Microsoft サポート「クラス会議中にブレークアウト ルームを作成して管理する」：https://support.microsoft.com/ja-jp/teams/education/create-and-manage-breakout-rooms-during-class-meetings
- Google Meet ヘルプ「Google Meet でブレイクアウト セッションを使用する（会議の主催者）」：https://support.google.com/meet/answer/13054147?hl=ja&co=GOOGLE_MEET._MeetingUserType%3DHost
- Zoom サポート「ミーティングのブレイクアウトルームを有効または無効にする」：https://support.zoom.com/hc/ja/article?id=zm_kb&sysparm_article=KB0061596
- Zoom サポート「Managing meeting breakout rooms」：https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0062540
- ロジクール「C920n PRO HDウェブカメラ」：https://www.logicool.co.jp/ja-jp/shop/p/hd-pro-webcam-c920n
