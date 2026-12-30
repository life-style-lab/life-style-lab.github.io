---
title: チャットの書式を使う｜太字・箇条書き・引用で読みやすく
date: 2026-12-31T03:32:00+09:00
category: productivity
description: 長いチャットが読みにくい、太字や箇条書きの入れ方が分からない人へ。Teams・Slack・Google Chatで書式を付ける方法、記号で書式を付けるマークダウン、コードや引用の使い方、書式を使いすぎないコツを公式ヘルプをもとにまとめました。
tags: [チャット, 書式, マークダウン, Teams, Slack]
---

:::reader
チャットで手順や確認事項を送ると、文字がずらっと並んで読みにくくなってしまいます。太字や箇条書きを使いたいんですが、どうやって入れるんでしょうか？
:::

:::writer
多くのチャットツールには、**太字・箇条書き・引用などの書式**を付ける機能があります。ボタンで付ける方法と、記号を入力して付ける方法があるんです。Teams・Slack・Google Chatのそれぞれで見ていきましょう！
:::

チャットの書式は、==大事な一言を目立たせたり、手順を見やすく並べたりする==ための道具です。少し使うだけで、相手が読み飛ばしにくくなります。

この記事では、==Teams・Slack・Google Chatで書式を付ける方法と、記号で書式を付けるマークダウンの基本==を、Microsoft・Slack・Googleの公式ヘルプをもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **書式はボタンか記号で付けられる**。Teamsは入力欄の下の［書式］、SlackとGoogle Chatは書式のボタンや記号を使う
2. **SlackとGoogle Chatは、`*` で囲むと太字、`_` で囲むと斜体、`~` で囲むと取り消し線**になる
3. **太字は1メッセージに1〜2か所まで**。手順や確認事項は箇条書き、相手の発言は引用でまとめる
:::

## チャットで使える主な書式

まずは、どんな書式があって、どんな場面に向いているかを整理しましょう。

| 書式 | 向いている場面 | 例 |
|---|---|---|
| 太字 | いちばん伝えたい一言 | 期限、決まったこと |
| 箇条書き | 手順・確認事項・選択肢 | 「確認してほしい3点」 |
| 引用 | 相手の発言を受けて返事をする | 質問の一文を引用して答える |
| コード | ファイル名、コマンド、URLの一部 | 記号をそのまま見せたいとき |
| 取り消し線 | 予定の変更を示す | 変更前の日時 |

==書式は「目立たせる場所を絞る」ほど効果があります==。全部を太字にすると、どこが大事か分からなくなります。

## SlackとGoogle Chatで記号を使う

SlackとGoogle Chatでは、文字を記号で囲むと書式が付きます。記号で書式を付ける書き方は、**マークダウン（マークアップ）**と呼ばれます。

| 入力のしかた | 表示 |
|---|---|
| アスタリスク（`*`）で囲む | 太字 |
| アンダースコア（`_`）で囲む | 斜体 |
| チルダ（`~`）で囲む | 取り消し線 |
| バッククォート1つで囲む | インラインコード |
| バッククォート3つで囲む | コードブロック（複数行） |

Slackでは、行の先頭に `>` を付けると引用になります。

記号はどれも**半角**で入力します。==全角の記号では書式にならないことがある==ので、日本語入力のまま打っていないか確かめましょう。

:::figure 記号で囲むと書式になる（Slack・Google Chat）
<svg viewBox="0 0 400 270" xmlns="http://www.w3.org/2000/svg">
<text x="105" y="20" font-size="13" fill="#2b2d2f" text-anchor="middle" font-weight="bold">入力する文字</text>
<text x="300" y="20" font-size="13" fill="#2b2d2f" text-anchor="middle" font-weight="bold">送ったあとの表示</text>
<defs><marker id="arcf" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<rect x="15" y="34" width="180" height="40" rx="6" fill="#ffffff" stroke="#b9bfc4"/>
<text x="105" y="59" font-size="13" fill="#2b2d2f" text-anchor="middle"><tspan fill="#c07a10">*</tspan>期限は金曜<tspan fill="#c07a10">*</tspan></text>
<rect x="215" y="34" width="170" height="40" rx="6" fill="#eef7f4" stroke="#1f8a70"/>
<text x="300" y="59" font-size="13" fill="#2b2d2f" text-anchor="middle" font-weight="bold">期限は金曜</text>
<line x1="197" y1="54" x2="212" y2="54" stroke="#1f8a70" stroke-width="2" marker-end="url(#arcf)"/>
<rect x="15" y="84" width="180" height="40" rx="6" fill="#ffffff" stroke="#b9bfc4"/>
<text x="105" y="109" font-size="13" fill="#2b2d2f" text-anchor="middle"><tspan fill="#c07a10">_</tspan>参考まで<tspan fill="#c07a10">_</tspan></text>
<rect x="215" y="84" width="170" height="40" rx="6" fill="#eef7f4" stroke="#1f8a70"/>
<text x="300" y="109" font-size="13" fill="#2b2d2f" text-anchor="middle" font-style="italic">参考まで</text>
<line x1="197" y1="104" x2="212" y2="104" stroke="#1f8a70" stroke-width="2" marker-end="url(#arcf)"/>
<rect x="15" y="134" width="180" height="40" rx="6" fill="#ffffff" stroke="#b9bfc4"/>
<text x="105" y="159" font-size="13" fill="#2b2d2f" text-anchor="middle"><tspan fill="#c07a10">~</tspan>10時から<tspan fill="#c07a10">~</tspan></text>
<rect x="215" y="134" width="170" height="40" rx="6" fill="#eef7f4" stroke="#1f8a70"/>
<text x="300" y="159" font-size="13" fill="#2b2d2f" text-anchor="middle">10時から</text>
<line x1="270" y1="155" x2="330" y2="155" stroke="#2b2d2f" stroke-width="1"/>
<line x1="197" y1="154" x2="212" y2="154" stroke="#1f8a70" stroke-width="2" marker-end="url(#arcf)"/>
<rect x="15" y="184" width="180" height="40" rx="6" fill="#ffffff" stroke="#b9bfc4"/>
<text x="105" y="209" font-size="13" fill="#2b2d2f" text-anchor="middle"><tspan fill="#c07a10">`</tspan>report.xlsx<tspan fill="#c07a10">`</tspan></text>
<rect x="215" y="184" width="170" height="40" rx="6" fill="#e6e8ea" stroke="#b9bfc4"/>
<text x="300" y="209" font-size="13" fill="#2b2d2f" text-anchor="middle" font-family="monospace">report.xlsx</text>
<line x1="197" y1="204" x2="212" y2="204" stroke="#1f8a70" stroke-width="2" marker-end="url(#arcf)"/>
<text x="200" y="250" font-size="11" fill="#5f6670" text-anchor="middle">記号はすべて半角で入力する</text>
</svg>
:::

### Slackの書式ボタンと設定

Slackのヘルプによると、書式は**入力欄のツールバー**から付けるのが既定の設定です。記号で書式を付けたい人は、［環境設定］の［詳細設定］にある入力のオプションで、**マークアップで書式を設定する**方法を選べます。

Slackのヘルプでは、デスクトップ版の入力欄の見た目が変わり、==書式は書式のアイコンから選ぶ形になる==という案内もあります。画面が変わったときは、最新のヘルプを確かめましょう。

### Google Chatのライブマークダウン

Google Chatでは、文字を選んでから**書式設定のアイコン**を使う方法と、記号を入力する方法があります。Googleのヘルプによると、設定でライブマークダウンをオフにすると、記号を入力したまま表示され、**送信したときに書式に変わります**。

## Teamsで書式を付ける

Teamsでは、入力欄の下にある**［書式］**（書式設定オプションの表示）を選ぶと、太字・斜体・下線・蛍光ペン・文字の大きさ・箇条書きなどを選べます。長い文を書くときは、先に書式の欄を開いておくと便利です。

Teamsも記号での書式（マークダウン）に対応していて、Microsoftのサポートによると、==入力中に書式の結果がそのまま入力欄に表示==されます。行の先頭に「>」を付けると引用、「-」で始めると箇条書きになります。

:::point Teamsのショートカット（デスクトップ版）
- **Ctrl＋B**：太字
- **Ctrl＋Shift＋C**：インラインコード
- **Ctrl＋Shift＋B**：コードブロック
- Web版では一部のショートカットがちがうことがある
:::

Microsoftのサポートによると、Teamsの「コードスニペット」は2025年5月30日以降、新しく作れなくなりました。==コードを送るときは、コードブロックを使う==よう案内されています。

## 読みやすくする使い方のコツ

書式は、たくさん使うほど読みやすくなるわけではありません。==目立たせる場所を絞ると、本当に大事なところが伝わります==。

:::check 送る前に見直したいこと
- **太字は1メッセージに1〜2か所**までになっているか
- 手順や確認事項は**箇条書き**になっているか
- 返事をするときは、どの発言への返事か**引用**で分かるか
- ファイル名やURLの一部が、**コード**で正しく見えるか
- 色や大きさを変えた文字が、**多すぎない**か
:::

伝わる文章そのものの組み立て方は[チャットで伝わる書き方](/articles/chat-writing-tips/)、会議中のチャットのマナーは[Web会議中のチャットの使い方](/articles/meeting-chat-usage/)にまとめています。

## よくある失敗

:::warn こんな使い方に注意
- **全角の記号で囲む**：書式にならず、記号がそのまま表示されることがある
- **長い文章をまるごと太字にする**：かえって大事なところが分からなくなる
- **書式を付けた文を、メールや別のアプリに貼る**：記号が残ったり、見た目が崩れたりすることがある
- **ツールによって記号がちがうことを忘れる**：別のツールでは同じ記号でも書式にならないことがある
:::

チャットの文章をほかの資料に貼るときは、[書式なしで貼り付ける](/articles/paste-plain-text/)方法を使うと、見た目をそろえやすくなります。

## 買い足すならこの順番

:::writer
書式のショートカットや定型文をよく使うなら、**キーにまとめて割り当てられる道具**があると入力が楽になります。まずはショートカットを覚えて、足りなければ道具を足しましょう。
:::

:::product 1|専用アプリで機能を割り当てられるキーボード|キーボード キー割り当て ワイヤレス
**こんな人に**：太字やコードブロックなど、よく使う操作をキー1つで呼び出したい人

- 専用アプリで、キーにショートカットや操作を割り当てられるものがある
- 複数の機器を切り替えて使えるものは、PCとタブレットの両方で使いやすい
- チャットの長文も打ちやすい、フルサイズの配列を選べる

**選ぶときのチェック**：割り当てに使うアプリの対応OS、つなぎ方、キー配列
:::

:::product 2|左手用のショートカットキーパッド|左手デバイス ショートカット キーパッド
**こんな人に**：書式や定型の操作をくり返すことが多い人

- よく使うショートカットを、ボタンにまとめて登録できる
- キーボードの横に置いて、左手で操作できる
- アプリごとに割り当てを切り替えられるものもある

**選ぶときのチェック**：ボタンの数、割り当てアプリの対応OS、つなぎ方
:::

:::item ロジクール MX KEYS S|-|https://logitech.com/en-sa/shop/p/mx-keys-s
専用アプリで機能を割り当てられる、ワイヤレスキーボードの一例です。

- Smart Actions（複数の操作をまとめて実行する機能）に対応（メーカー公式サイトより）
- 接続：Bluetooth、Logi Bolt（同上）
- 最大3台の機器を切り替えて使える（同上）
:::

## よくある質問

### Q. 記号を書式にせず、そのまま表示したいときは？

Google Chatでは、設定でライブマークダウンをオフにすると、記号を入力したまま表示され、送信したときに書式に変わります。記号そのものを見せたいときは、コードとして囲む方法もあります。

### Q. 相手のアプリでも、同じ見た目で表示されますか？

同じツールの中なら、多くの場合は同じ書式で表示されます。ただし、通知の画面やほかのアプリに転送したときは、書式が外れることがあります。

### Q. 太字は、どのくらい使うのがいいですか？

決まりはありませんが、1つのメッセージで目立たせるのは1〜2か所にすると、伝えたいことがはっきりします。期限や決まったことなど、読み落とされると困る部分に使いましょう。

## まとめ

:::summary この記事のまとめ
1. **書式はボタンか記号で付けられる**。Teamsは［書式］、SlackとGoogle Chatは書式のボタンや記号を使う
2. **SlackとGoogle Chatは `*` で太字、`_` で斜体、`~` で取り消し線**。記号は半角で入力する
3. **太字は1〜2か所に絞り**、手順は箇条書き、返事は引用で分かりやすくする
:::

次にチャットを送るときは、いちばん大事な一言だけ太字にしてみてください。それだけで、相手が読み落とすことが減ります。

[[shop:キーボード キー割り当て ワイヤレス|キー割り当てができるキーボードを探す]]

## 参考情報

- [Microsoft Teams でメッセージを書式設定する（Microsoft サポート）](https://support.microsoft.com/ja-jp/teams/chat/format-a-message-in-microsoft-teams)
- [Microsoft Teams の Markdown 書式設定を使用する（Microsoft サポート）](https://support.microsoft.com/ja-jp/office/microsoft-teams-%E3%81%AE-markdown-%E6%9B%B8%E5%BC%8F%E8%A8%AD%E5%AE%9A%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B-4d10bd65-55e2-4b2d-a1f3-2bebdcd2c772)
- [Send code snippets in a message in Microsoft Teams（Microsoft Support）](https://support.microsoft.com/en-us/teams/chat/send-code-snippets-in-a-message-in-microsoft-teams)
- [Format your messages in Slack with markup（Slack ヘルプセンター）](https://slack.com/help/articles/360039953113-Format-your-messages-in-Slack-with-markup)
- [Format your messages in Slack（Slack ヘルプセンター）](https://slack.com/help/articles/202288908-Format-your-messages-in-Slack)
- [Google Chat のメッセージで書式を設定する（Google Chat ヘルプ）](https://support.google.com/chat/answer/7649118?hl=ja&co=GENIE.Platform%3DDesktop)
- [ロジクール MX KEYS S（ロジクール公式）](https://logitech.com/en-sa/shop/p/mx-keys-s)
