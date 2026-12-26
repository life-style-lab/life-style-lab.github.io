---
title: メールの予約送信｜Outlook・Gmailで送る時間を指定する
date: 2026-12-26T18:32:00+09:00
category: productivity
description: 夜や休日にメールを書き終えたけれど、相手の勤務時間外に送るのは気が引ける…という人へ。Gmailの「送信日時を設定」、Outlookの「送信のスケジュール」、Teamsのメッセージのスケジュールの使い方と、予約の取り消し方、使えない環境と注意点を公式ヘルプをもとにまとめました。
tags: [メール, 予約送信, Gmail, Outlook, 在宅ワーク]
---

:::reader
在宅ワークだと、夜に思いついたことをメールに書いてしまうことがあります。でも、夜中に送ると相手に気をつかわせそうで…。朝まで下書きに置いておくと、今度は送り忘れるんです。
:::

:::writer
そんなときは**予約送信**が便利です。書いたメールに「明日の朝9時に送る」と時間を指定しておけば、送り忘れも、時間外の連絡も避けられます。Gmail・Outlook・Teamsの使い方を見ていきましょう！
:::

在宅ワークでは働く時間がばらばらになりやすく、==相手の勤務時間外にメールやチャットを送ってしまう==ことがあります。予約送信を使えば、書くタイミングと届くタイミングを分けられます。

この記事では、==Gmail・Outlook・Teamsの予約送信の手順と、予約を取り消す方法、注意点==を公式ヘルプをもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **Gmailは送信ボタン横の矢印 →「送信日時を設定」、新しいOutlookは「送信」横の矢印 →「送信のスケジュール」**で日時を指定できる
2. **予約したメールはGmailは「送信予定」、Outlookは「下書き」に入る**。そこから取り消しや変更ができる
3. **予約したあとに状況が変わることもある**。送る前日や当日の朝に、予約の一覧を確認する習慣をつける
:::

## 予約送信が役立つ場面

予約送信は、==「今書きたい」と「今送りたくない」がずれるとき==に役立ちます。

| 場面 | 予約の例 |
|---|---|
| 夜や休日に書いたメール | 翌営業日の朝、相手の始業時刻のあとに送る |
| 時差のある相手へのメール | 相手の現地時間の午前中に届ける |
| 会議の前日に送りたい資料 | 前日の夕方に送るよう、早めに予約しておく |
| 休暇に入る前に書いたメール | 休暇明けに届くよう予約する |

時差のある相手とのやりとりは[海外とのWeb会議の時間調整](/articles/meeting-time-zone/)で解説しています。チャットでの時間外の連絡の配慮は[チャットで伝わる書き方](/articles/chat-writing-tips/)も参考にしてください。

:::figure 予約送信で「書く時間」と「届く時間」を分ける
<svg viewBox="0 0 400 250" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar95" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<text x="14" y="20" font-size="12" font-weight="bold">例：夜に書いたメールを翌朝に届ける（説明用）</text>
<line x1="20" y1="80" x2="380" y2="80" stroke="#b9bfc4" stroke-width="2"/>
<text x="40" y="100" text-anchor="middle" font-size="10" fill="#5f6670">18時</text>
<text x="120" y="100" text-anchor="middle" font-size="10" fill="#5f6670">22時</text>
<text x="200" y="100" text-anchor="middle" font-size="10" fill="#5f6670">深夜</text>
<text x="280" y="100" text-anchor="middle" font-size="10" fill="#5f6670">6時</text>
<text x="350" y="100" text-anchor="middle" font-size="10" fill="#5f6670">9時</text>
<rect x="20" y="70" width="40" height="20" fill="#e6e8ea"/>
<rect x="320" y="70" width="60" height="20" fill="#e6e8ea"/>
<text x="40" y="62" text-anchor="middle" font-size="10" fill="#5f6670">相手の勤務</text>
<text x="350" y="62" text-anchor="middle" font-size="10" fill="#5f6670">相手の勤務</text>
<circle cx="120" cy="80" r="7" fill="#c07a10"/>
<text x="120" y="126" text-anchor="middle" font-weight="bold" fill="#c07a10">書き終える</text>
<text x="120" y="142" text-anchor="middle" font-size="10">送信日時を「翌9時」に</text>
<circle cx="350" cy="80" r="7" fill="#1f8a70"/>
<text x="350" y="126" text-anchor="middle" font-weight="bold" fill="#1f8a70">相手に届く</text>
<text x="350" y="142" text-anchor="middle" font-size="10">勤務時間内</text>
<path d="M128,72 Q235,44 336,70" fill="none" stroke="#1f8a70" stroke-width="2" stroke-dasharray="5,3" marker-end="url(#ar95)"/>
<text x="226" y="40" text-anchor="middle" font-size="10" fill="#1f8a70">予約中はGmail「送信予定」／Outlook「下書き」</text>
<rect x="14" y="168" width="372" height="66" rx="4" fill="#ffffff" stroke="#c07a10" stroke-width="2"/>
<text x="24" y="188" font-weight="bold" fill="#c07a10">予約したら確認すること</text>
<text x="24" y="206" font-size="10">・日付と時刻（午前・午後、相手のタイムゾーン）</text>
<text x="24" y="222" font-size="10">・送る前日・当日の朝に、予約の一覧を見直す</text>
</g>
</svg>
:::

## Gmailで予約送信する

Gmailのヘルプでは、パソコンでの手順が次のように案内されています。

| 操作 | 手順（公式ヘルプより） |
|---|---|
| 予約する | メールを作成 → 送信ボタンの横の下矢印 →「送信日時を設定」→ 日時を選ぶ |
| 予約したメールを見る | 左側のパネルの「送信予定」 |
| 取り消す | 「送信予定」で対象のメールを選ぶ → 右上の「送信をキャンセル」 |

Gmailのヘルプによると、==送信日時を設定できるメールは最大100件==です。キャンセルしたメールは下書きに戻るので、内容を直してから予約し直せます。スマホのGmailアプリでも、送信の操作から日時を設定できます。

## Outlookで予約送信する

Microsoftのサポートでは、新しいOutlookとOutlook on the webでの手順が案内されています。

| 操作 | 手順（公式サポートより） |
|---|---|
| 予約する | メッセージの作成中に「送信」の横のドロップダウン →「送信のスケジュール」→ 候補か任意の日時を選ぶ |
| 予約したメールを見る | 配信時刻まで「下書き」フォルダーに入る |
| 取り消して今すぐ送る | 「下書き」で予約したメッセージを開く →「送信の取り消し」→「送信」 |

:::memo IMAP・POPのアカウントでは使えない
Microsoftのサポートによると、新しいOutlookの予約送信は==IMAPやPOPのアカウントでは利用できない==とされています。Outlook for Macで予約送信を使う場合も、Exchangeのアカウントが必要と案内されています。
:::

従来のWindows版Outlookでは、メッセージの配信オプションで「配信開始日時の指定」を設定する方法が案内されています。この場合、==指定した時刻にOutlookが起動していてオンラインである必要==があると説明されています。

## Teamsのチャットも予約できる

メールだけでなく、Microsoft Teamsのチャットやチャネルのメッセージも予約できます。Microsoftのサポートによると、==作成欄の「アクションとアプリ」から「メッセージのスケジュール」==を選び、日時を指定して送信します。

| 項目 | 内容（公式サポートより） |
|---|---|
| 前提 | 予約する前に、相手との会話が始まっている必要がある |
| モバイル | 送信ボタンを長押しすると、送信のスケジュールを選べる |
| 変更・削除 | 予約したメッセージの編集から日時を変えたり、削除したりできる |

ボタンの名前や場所は、アプリのバージョンによって変わることがあります。見つからない場合は、公式ヘルプの最新版を確認しましょう。

## 予約送信で気をつけたいこと

予約送信は便利ですが、==送るまでの間に状況が変わる==ことがあります。

:::warn 予約送信で起こりがちなこと
- **日付や午前・午後を間違える**：予約したあとに、一覧で日時を確認する
- **予約のあとに状況が変わる**：会議が中止になった、相手から先に連絡が来たなど、内容が古くなっていないか確認する
- **予約したことを忘れて、同じメールを手動でも送る**：同じ内容が2通届いてしまう
- **急ぎの連絡まで予約してしまう**：急ぐ内容は、すぐに送るか電話やチャットで伝える
- **添付ファイルや宛先の確認を忘れる**：予約前にも、送るときと同じ確認をする
:::

宛先や添付の確認のしかたは[メールの誤送信を防ぐ](/articles/email-mis-send-prevention/)でまとめています。

:::point 相手の勤務時間に合わせて予約する
相手の勤務時間が分からない場合は、カレンダーの勤務時間の設定を見ると参考になることがあります。設定の方法は[カレンダーに勤務時間と勤務場所を設定する](/articles/calendar-working-location/)で解説しています。相手のタイムゾーンが違う場合は、==相手の現地時間で何時に届くか==も確認しましょう。
:::

## 自分の働き方も見直す

予約送信は、夜や休日に働くことを前提にする機能ではありません。==夜の作業が続く場合は、働く時間そのものを見直す==ことも大切です。

仕事とプライベートの切り替え方は[在宅ワークでオンオフを切り替える方法](/articles/work-life-boundary/)で紹介しています。

## 買い足すならこの順番

:::writer
予約送信は、パソコンやスマホのアプリだけで使えます。時刻を意識して仕事を区切りたい人は、画面を見なくても時間が分かる時計を机に置いておくと、終業の目安にもなります。選び方は[卓上時計・タイマーの選び方](/articles/desk-clock-time-management/)で解説しています。
:::

:::product 1|卓上の電波時計|電波時計 卓上 デジタル
**こんな人に**：画面を開かなくても、今の時刻と終業の時間を確かめたい人

- 電波を受信して時刻を合わせるので、ずれにくい
- 机の上で時刻をひと目で確認できる
- 日付や曜日を表示するものもある

**選ぶときのチェック**：表示の大きさ、電波の受信方式、電池の種類
:::

:::product 2|卓上カレンダー|卓上カレンダー 2027 シンプル
**こんな人に**：予約送信の日付を、カレンダーで確かめながら決めたい人

- 翌営業日や休暇明けの日付をひと目で確認できる
- 祝日も確かめやすい
- 書き込めるものなら、予約したメールのメモにも使える

**選ぶときのチェック**：サイズ、書き込み欄の広さ、祝日の表示
:::

:::item カシオ 電波置時計 DQD-S01J-1JF|-|https://www.casio.com/jp/watches/casio/clock/product.DQD-S01J-1/
机の上に置いて使える、デジタル表示の電波時計の一例です。

- 電波受信：JJY（40kHz・60kHz）
- 電源：単4形乾電池×2
- サイズ：71×96×36mm、重さ：145g
:::

## よくある質問

### Q. 予約したメールの内容を直したい

Gmailでは「送信予定」から送信をキャンセルすると下書きに戻るので、直してから予約し直します。Outlookでは「下書き」フォルダーから予約したメッセージを開いて操作します。

### Q. パソコンの電源を切っていても予約したメールは送られる？

GmailやOutlook on the web、新しいOutlookの予約送信は、ヘルプの案内どおりに予約すれば指定した時刻に送られます。一方、従来のWindows版Outlookで配信開始日時を指定する方法は、指定した時刻にOutlookが起動していてオンラインである必要があると案内されています。

### Q. 相手にとって予約送信だと分かる？

予約したことを相手に伝える機能について、ここで紹介した公式ヘルプには記載がありません。届いた時刻のメールとして表示されると考えておけばよいでしょう。

## まとめ

:::summary この記事のポイント
1. Gmailは「送信日時を設定」、新しいOutlookは「送信のスケジュール」、Teamsは「メッセージのスケジュール」で予約できる
2. 予約したメールはGmailは「送信予定」、Outlookは「下書き」から取り消し・変更できる
3. 日時の間違いや状況の変化に備え、送る前に予約の一覧を見直す
:::

予約送信を使えば、書きたいときに書いて、相手の時間に合わせて届けられます。次に夜や休日にメールを書いたら、==「送信」ではなく「送信日時を設定」を選んでみる==ことから始めましょう。

[[shop:電波時計 卓上 デジタル|卓上の電波時計を探す]]

## 参考情報

- Gmail ヘルプ「メールの送信日時を設定する」：https://support.google.com/mail/answer/9214606?hl=ja&co=GENIE.Platform%3DDesktop
- Microsoft サポート「Delay or schedule sending email messages in Outlook」：https://support.microsoft.com/en-us/office/delay-or-schedule-sending-email-messages-in-outlook-026af69f-c287-490a-a72f-6c65793744ba
- Microsoft サポート「Outlook on the webの送信をスケジュールする」：https://support.microsoft.com/ja-jp/outlook/schedule-send-for-outlook-on-the-web
- Microsoft サポート「Use Schedule Send in Outlook for Mac」：https://support.microsoft.com/en-us/outlook/use-schedule-send-in-outlook-for-mac
- Microsoft サポート「Microsoft Teams でチャット メッセージをスケジュールする」：https://support.microsoft.com/ja-jp/teams/chat/schedule-chat-messages-in-microsoft-teams
- カシオ「DQD-S01J-1JF」：https://www.casio.com/jp/watches/casio/clock/product.DQD-S01J-1/
