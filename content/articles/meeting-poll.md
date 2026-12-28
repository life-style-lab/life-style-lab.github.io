---
title: Web会議の投票機能｜Zoom・Teamsでアンケートを取る
date: 2026-12-28T15:32:00+09:00
category: productivity
description: Web会議で「賛成の人は手を挙げて」と聞いても反応が分かりにくい人へ。Zoomの投票、TeamsのFormsを使った投票、Google Meetのアンケートの作り方と、匿名にする設定、結果の共有・受け取り方、使うときの注意点を公式ヘルプをもとにまとめました。
tags: [Web会議, 投票, アンケート, Zoom, Teams]
---

:::reader
Web会議で「どちらの案がいいですか？」と聞いても、カメラオフの人が多くて反応が分かりません。チャットで答えてもらうと、先に書いた人の意見に流されがちで…。
:::

:::writer
そんなときは、Web会議の**投票（アンケート）機能**を使ってみてください。選択肢を出して全員に答えてもらえば、結果がすぐに集計されます。匿名にもできるので、本音を聞きたいときにも便利ですよ！
:::

Web会議では、==参加者の考えを一度に確かめるのが難しい==ことがあります。投票機能を使えば、全員の意見を短時間で集めて、結果をその場で共有できます。

この記事では、==Zoom・Teams・Google Meetの投票機能の使い方、匿名にする設定、結果の扱い==を、各社の公式ヘルプをもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **Zoomは「投票／クイズ」、TeamsはFormsを使った投票、Google Meetは「アンケート」**で、会議中に全員から回答を集められる
2. **質問は会議の前に作って保存しておく**と、会議中は起動するだけで済む
3. **本音を聞きたいときは匿名にする**。ただし、匿名の扱いはツールや設定によって違うので、事前に確認する
:::

## 投票機能が役立つ場面

投票機能は、==全員の考えを短時間で確かめたい==ときに役立ちます。

| 場面 | 質問の例 |
|---|---|
| 案を決める | 「A案とB案、どちらがいいですか？」 |
| 理解度を確かめる | 「今の説明は分かりましたか？（分かった・少し不安・分からない）」 |
| 次の予定を決める | 「次回の会議は、どの曜日が都合がいいですか？」 |
| 意見を聞く | 「この進め方に賛成ですか？（匿名）」 |

挙手やリアクションで手軽に反応してもらう方法は[Web会議のリアクション・挙手機能](/articles/meeting-reactions-hand-raise/)で紹介しています。日程の候補を決めるだけなら、[日程調整ツールの使い方](/articles/scheduling-tool-booking/)で紹介している投票機能も使えます。

:::figure Web会議で投票を使う流れ
<svg viewBox="0 0 400 280" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar104" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<rect x="14" y="14" width="112" height="64" rx="5" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="70" y="36" text-anchor="middle" font-weight="bold" fill="#1f8a70">① 会議の前に作る</text>
<text x="70" y="54" text-anchor="middle" font-size="10">質問と選択肢</text>
<text x="70" y="68" text-anchor="middle" font-size="10">匿名にするか決める</text>
<line x1="126" y1="46" x2="138" y2="46" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar104)"/>
<rect x="142" y="14" width="112" height="64" rx="5" fill="#ffffff" stroke="#1f8a70"/>
<text x="198" y="36" text-anchor="middle" font-weight="bold">② 会議中に起動</text>
<text x="198" y="54" text-anchor="middle" font-size="10">回答の時間を</text>
<text x="198" y="68" text-anchor="middle" font-size="10">1〜2分とる</text>
<line x1="254" y1="46" x2="266" y2="46" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar104)"/>
<rect x="270" y="14" width="116" height="64" rx="5" fill="#ffffff" stroke="#1f8a70"/>
<text x="328" y="36" text-anchor="middle" font-weight="bold">③ 結果を共有</text>
<text x="328" y="54" text-anchor="middle" font-size="10">その場で見せる</text>
<text x="328" y="68" text-anchor="middle" font-size="10">議事録に残す</text>
<text x="14" y="106" font-size="12" font-weight="bold">結果の画面のイメージ（説明用）</text>
<rect x="14" y="116" width="372" height="96" rx="5" fill="#ffffff" stroke="#b9bfc4" stroke-width="2"/>
<text x="24" y="136" font-weight="bold">Q. 次回の進め方はどちらがいいですか？</text>
<text x="24" y="160" font-size="10">A案</text>
<rect x="70" y="150" width="190" height="14" fill="#1f8a70"/>
<text x="268" y="161" font-size="10">60%</text>
<text x="24" y="186" font-size="10">B案</text>
<rect x="70" y="176" width="126" height="14" fill="#b9bfc4"/>
<text x="204" y="187" font-size="10">40%</text>
<text x="300" y="204" font-size="10" fill="#5f6670">数値は例</text>
<rect x="14" y="224" width="372" height="46" rx="4" fill="#ffffff" stroke="#c07a10" stroke-width="2"/>
<text x="24" y="243" font-weight="bold" fill="#c07a10">匿名の扱いはツールや設定で違う</text>
<text x="24" y="260" font-size="10">名前が記録されるかどうかを、作るときに確認する</text>
</g>
</svg>
:::

## Zoomの投票

Zoomのサポートによると、Zoomでは==「投票／クイズ」==の機能で、会議中に参加者から回答を集められます。

| 項目 | 内容（公式サポートより） |
|---|---|
| 会議の前に作る | Zoomのウェブポータルの「ミーティング」から「投票／クイズ」タブを開き、「＋作成」 |
| 会議中に作る・起動する | デスクトップアプリのミーティングコントロールにある「投票／クイズ」から |
| 匿名にする | 作成するときの設定で変えられる。管理者が常に匿名にするよう設定することもできる |
| 結果 | ホストは会議のあとに投票のレポートをダウンロードできる |

:::memo Zoomの投票を使うための条件
Zoomのサポートでは、投票を使うには==ホストが有料のライセンスを持っていて、投票の機能が有効になっている==必要があると案内されています。参加者も、対応するバージョン以上のアプリを使う必要があります。会社のアカウントでは、管理者が機能を有効にしているか確認しましょう。
:::

## Teamsの投票

Microsoftのサポートによると、Teamsでは==Microsoft Formsを使った投票==を会議で使えます。

| 項目 | 内容（公式サポートより） |
|---|---|
| 会議の前に作る | 発表者が会議の前に投票を作り、下書きとして保存しておける |
| 会議中に起動する | 準備ができたら起動し、モバイル・Web・デスクトップのどれからでも回答できる |
| 設定 | 「投票後に自動的に結果を共有する」「回答を匿名にする」などを選べる |
| 結果 | 結果の画面から、投票を閉じる、結果をエクスポートする、削除するといった操作ができる |

:::warn 匿名の設定は事前に確認する
Microsoftのサポートでは、Formsで匿名の回答を集めるつもりで作っても、==名前が記録されない意図が損なわれるケースがある==と注意しています。本当に匿名にしたいときは、作るときに設定を確認しましょう。記録された回答者の名前は、会議の開催者と発表者にだけ表示されると説明されています。
:::

## Google Meetのアンケート

Google Meetのヘルプによると、Meetでは会議中に==「アンケート」==を作って、参加者に回答してもらえます。

| 項目 | 内容（公式ヘルプより） |
|---|---|
| 作る | 会議中に、右下の会議ツールから「アンケート」→「アンケートを開始」で質問と選択肢を入力し、「公開」または「保存」 |
| 匿名 | 匿名で回答してもらう設定ができる |
| スマホ | モバイルデバイスでは作れないが、回答はできる |
| 結果 | 会議のあと、回答者の名前と回答を含むレポートが主催者にメールで届く（匿名の場合、名前は共有されない） |

Meetのアンケートは、Google Workspaceの有料の機能として案内されています。使えるかどうかは、契約しているプランを確認しましょう。

## 投票を上手に使うコツ

投票は、==質問の作り方と、使うタイミング==で効果が変わります。

:::check 投票を使うときのコツ
- 質問は1つにつき1つのことだけを聞く
- 選択肢は2〜4個くらいに絞り、「その他」や「分からない」も入れる
- 会議の前に作って保存し、会議中は起動するだけにする
- 回答の時間を1〜2分とり、締め切りを伝える
- 匿名にするかどうかを、参加者に先に伝える
- 結果は議事録に残し、何を決めたかまで書く
:::

会議の進め方は[会議のアジェンダの作り方](/articles/meeting-agenda-template/)、結果の記録は[議事録の書き方](/articles/meeting-minutes-writing/)で解説しています。

## よくある失敗

:::warn 投票で起こりがちなこと
- **会議中に質問を作り始めて、時間がかかる**：事前に作って保存しておく
- **選択肢が多すぎる**：迷って回答が遅くなる
- **匿名だと思っていたのに、名前が記録されていた**：作るときに設定を確認し、参加者にも伝える
- **結果を見せたあと、何を決めたかを確認しない**：結果をもとに、次にやることを決める
- **機能が使えないことに会議中に気づく**：プランや管理者の設定を事前に確認する
:::

少人数に分かれて話し合ったあとに投票で意見をまとめる方法もあります。分かれて話す方法は[ブレイクアウトルームの使い方](/articles/meeting-breakout-rooms/)で紹介しています。

## 買い足すならこの順番

:::writer
投票機能は、Web会議のツールだけで使えます。会議を進めながら投票の結果や参加者の様子を確認したい人は、画面を広く使える環境があると進行しやすくなります。
:::

:::product 1|24インチ前後の外付けモニター|モニター 24インチ USB-C
**こんな人に**：資料を共有しながら、投票の結果や参加者の画面も見たい人

- 共有する画面と、進行用の画面を分けられる
- ノートPCの画面と合わせて2画面で使える
- USB-Cで映像と給電を1本でつなげるものもある

**選ぶときのチェック**：画面サイズと解像度、接続端子、スタンドの調整
:::

:::product 2|プレゼンター（ワイヤレスリモコン）|プレゼンター ワイヤレス レーザーポインター
**こんな人に**：対面とオンラインを組み合わせた会議で、資料をめくりながら進行したい人

- 離れた場所からスライドを進められる
- 手元で操作できるので、パソコンの前に戻らなくてよい
- 選び方は[プレゼンター（リモコン）の選び方](/articles/presentation-clicker/)を参考に

**選ぶときのチェック**：接続方式、対応するOS、ボタンの数
:::

:::item EIZO FlexScan EV2490|-|https://www.eizo.co.jp/products/lcd/ev2490/
USB-Cで接続できる、23.8型のモニターの一例です。

- 23.8型、解像度1920×1080
- USB-Cで70Wの給電に対応
- 入力端子：USB-C、DisplayPort、HDMI
:::

## よくある質問

### Q. 参加者が投票画面を見つけられない

ツールのバージョンが古いと、投票が表示されないことがあります。Zoomのサポートでも、参加者は対応するバージョン以上のアプリを使う必要があると案内されています。会議の前に、アプリの更新をお願いしておくと安心です。

### Q. 結果はあとから見られる？

Zoomはホストが会議のあとにレポートをダウンロードでき、Teamsは結果の画面からエクスポートでき、Google Meetは主催者にメールでレポートが届きます。どれも、主催者や発表者が確認する形です。

### Q. 会議以外でアンケートを取りたい

会議の外で時間をかけて回答してもらう場合は、Microsoft FormsやGoogleフォームなどのフォームのツールを使う方法があります。

## まとめ

:::summary この記事のポイント
1. Zoomは「投票／クイズ」、TeamsはFormsの投票、Google Meetは「アンケート」で回答を集められる
2. 質問は会議の前に作って保存し、会議中は起動するだけにする
3. 匿名の扱いはツールや設定で違うので、作るときに確認して参加者にも伝える
:::

投票機能を使えば、カメラオフの参加者が多い会議でも、全員の意見を集めやすくなります。次の会議では、==アジェンダの中で「決めたいこと」を1つ選び、投票の質問を事前に作っておく==ことから始めましょう。

[[shop:プレゼンター ワイヤレス レーザーポインター|プレゼンターを探す]]

## 参考情報

- Zoom サポート「ミーティングでの投票実施」：https://support.zoom.com/hc/ja/article?id=zm_kb&sysparm_article=KB0066159
- Zoom サポート「ミーティングの投票機能を有効または無効にする」：https://support.zoom.com/hc/ja/article?id=zm_kb&sysparm_article=KB0064631
- Microsoft サポート「Teams 会議中に出席者の投票を行う」：https://support.microsoft.com/ja-jp/forms/poll-attendees-during-a-teams-meeting
- Microsoft サポート「Set up your survey so names aren't recorded when collecting responses」：https://support.microsoft.com/en-us/forms/set-up-your-survey-so-names-aren-t-recorded-when-collecting-responses
- Google Meet ヘルプ「Google Meet でアンケートを実施する」：https://support.google.com/meet/answer/10165071?hl=ja&co=GENIE.Platform%3DDesktop
- Google Meet ヘルプ「Google Workspace 向けの Meet のプレミアム機能」：https://support.google.com/meet/answer/10459644?hl=ja
- EIZO「FlexScan EV2490」：https://www.eizo.co.jp/products/lcd/ev2490/
