---
title: ブラウザのブックマーク整理｜フォルダとバーの使い方
date: 2026-12-28T21:32:00+09:00
category: productivity
description: ブックマークが増えすぎて、よく使うページがすぐに見つからない人へ。Chrome・Edge・Safariのブックマーク（お気に入り）バーの表示、フォルダの作り方、名前順の並べ替え、ほかのブラウザからの取り込み、整理のコツと注意点を公式ヘルプをもとにまとめました。
tags: [ブックマーク, お気に入り, Chrome, Edge, Safari]
---

:::reader
仕事でよく使うページをブックマークしているうちに、何百個にもなってしまいました。勤怠のページを開くのにも、毎回一覧をスクロールして探していて…。
:::

:::writer
ブックマークは、**「毎日使うものはバーに、それ以外はフォルダに」**と分けるだけで、ぐっと使いやすくなります。Chrome・Edge・Safariそれぞれの整理のしかたを見ていきましょう！
:::

ブックマークは増えるほど、==よく使うページが埋もれて、探す時間がかかる==ようになります。置き場所を決めて整理すれば、必要なページをすぐに開けます。

この記事では、==Chrome・Edge・Safariのブックマーク（お気に入り）の整理のしかたと、整理を続けるコツ==を、各社の公式ヘルプをもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **毎日使う5〜10個はブックマークバー（お気に入りバー）に、それ以外は用途別のフォルダに**入れる
2. **Chromeは Ctrl＋Shift＋B でバーの表示を切り替え、Ctrl＋Shift＋O でブックマーク マネージャー**を開ける
3. **名前順に並べ替える機能を使い、使わなくなったものは定期的に消す**。パスワードなどはブックマークの名前に書かない
:::

## バーとフォルダの使い分け

ブックマークは、==すぐ開きたいものと、たまに使うもの==で置き場所を分けると整理しやすくなります。

| 置き場所 | 入れるもの | 数の目安 |
|---|---|---|
| ブックマークバー（お気に入りバー） | 毎日開くページ（勤怠、社内ポータル、メールなど） | 5〜10個程度 |
| バーの中のフォルダ | 用途ごとにまとめたいページ（案件別、経費関係など） | 1つのフォルダに10〜20個程度 |
| その他のブックマーク | たまに見る資料、あとで読むページ | 定期的に見直す |

数の目安は、使いやすさのための説明用の例です。==自分が迷わずに見つけられる数==を目安にしましょう。タブの整理と組み合わせる方法は[ブラウザのタブを整理するコツ](/articles/browser-tab-management/)で解説しています。

:::figure ブックマークの置き場所の分け方
<svg viewBox="0 0 400 280" xmlns="http://www.w3.org/2000/svg">
<g font-size="11" fill="#2b2d2f">
<rect x="14" y="12" width="372" height="30" rx="4" fill="#e6e8ea"/>
<text x="24" y="31" font-size="10" fill="#5f6670">アドレスバー</text>
<rect x="14" y="46" width="372" height="32" rx="4" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<rect x="22" y="53" width="50" height="18" rx="3" fill="#ffffff" stroke="#1f8a70"/>
<text x="47" y="66" text-anchor="middle" font-size="10">勤怠</text>
<rect x="78" y="53" width="50" height="18" rx="3" fill="#ffffff" stroke="#1f8a70"/>
<text x="103" y="66" text-anchor="middle" font-size="10">メール</text>
<rect x="134" y="53" width="60" height="18" rx="3" fill="#ffffff" stroke="#1f8a70"/>
<text x="164" y="66" text-anchor="middle" font-size="10">ポータル</text>
<rect x="200" y="53" width="70" height="18" rx="3" fill="#ffffff" stroke="#c07a10"/>
<text x="235" y="66" text-anchor="middle" font-size="10">案件A ▾</text>
<rect x="276" y="53" width="70" height="18" rx="3" fill="#ffffff" stroke="#c07a10"/>
<text x="311" y="66" text-anchor="middle" font-size="10">経費 ▾</text>
<text x="14" y="98" font-size="10" fill="#1f8a70" font-weight="bold">ブックマークバー（お気に入りバー）</text>
<rect x="14" y="110" width="182" height="100" rx="6" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="105" y="132" text-anchor="middle" font-weight="bold" fill="#1f8a70">バーに直接置く</text>
<text x="105" y="152" text-anchor="middle" font-size="10">毎日開くページ</text>
<text x="105" y="168" text-anchor="middle" font-size="10">5〜10個程度（目安）</text>
<text x="105" y="190" text-anchor="middle" font-size="10" fill="#5f6670">短い名前に変える</text>
<rect x="204" y="110" width="182" height="100" rx="6" fill="#ffffff" stroke="#c07a10" stroke-width="2"/>
<text x="295" y="132" text-anchor="middle" font-weight="bold" fill="#c07a10">フォルダにまとめる</text>
<text x="295" y="152" text-anchor="middle" font-size="10">案件別・用途別</text>
<text x="295" y="168" text-anchor="middle" font-size="10">名前順に並べ替える</text>
<text x="295" y="190" text-anchor="middle" font-size="10" fill="#5f6670">使わないものは消す</text>
<rect x="14" y="220" width="372" height="56" rx="4" fill="#ffffff" stroke="#b9bfc4"/>
<text x="24" y="237" font-weight="bold">Chromeのショートカット（Windows）</text>
<text x="24" y="253" font-size="10">Ctrl＋Shift＋B：バーの表示・非表示</text>
<text x="24" y="268" font-size="10">Ctrl＋Shift＋O：ブックマーク マネージャー</text>
</g>
</svg>
:::

## Chromeのブックマークを整理する

Chromeのヘルプでは、ブックマークの整理に==「ブックマーク マネージャー」==を使う方法が案内されています。

| 操作 | 方法（公式ヘルプより） |
|---|---|
| バーの表示・非表示 | Ctrl＋Shift＋B（Macは Command＋Shift＋B） |
| ブックマーク マネージャーを開く | Ctrl＋Shift＋O（Macは Command＋Option＋B） |
| フォルダを作る | ブックマーク マネージャーの右上のメニューから新しいフォルダを追加する。バーを右クリックしてフォルダを追加することもできる |
| 並べ替える | ドラッグで上下に動かしたり、フォルダに移したりする |

:::point バーが消えたら Ctrl＋Shift＋B
「ブックマークが消えた」と思ったら、==バーが非表示になっているだけ==のこともあります。Chromeでは Ctrl＋Shift＋B でバーの表示を切り替えられるので、まず試してみましょう。
:::

## Edgeのお気に入りを整理する

Edgeでは、ブックマークは==「お気に入り」==と呼ばれます。Microsoftのサポートでは、次のような操作が案内されています。

| 操作 | 方法（公式サポートより） |
|---|---|
| 名前順に並べ替える | 「設定など」→「お気に入り」→「その他のオプション」→「お気に入りページを開く」→ お気に入りバーのページで右クリック →「名前で並べ替え」 |
| ほかのブラウザから取り込む | 設定の「プロファイル」→「ブラウザー データのインポート」。HTMLファイルからも取り込める |

:::memo 取り込んだお気に入りは「Imported」フォルダに入ることがある
Microsoftのサポートによると、ほかのブラウザから取り込んだお気に入りは、お気に入りバーのフォルダに入り、==「Imported」のような名前==になることがあります。取り込んだあとは、フォルダの中身を確認して、必要なものだけを整理し直しましょう。
:::

Microsoftのサポートでは、Edgeの「コレクション」の機能は今後使えなくなる予定で、保存したページをお気に入りのフォルダに移す操作が案内されています。コレクションを使っている人は、お気に入りに移しておきましょう。

## Safariのブックマークを整理する

Appleのサポート（Safariユーザガイド）では、Macでの次のような操作が案内されています。

| 操作 | 方法（公式サポートより、英語版のメニュー名） |
|---|---|
| お気に入りバーを表示 | 「表示」→「お気に入りバーを表示」 |
| フォルダを作る | サイドバーのブックマークで、Moreボタン →「New Folder」 |
| 名前の変更・移動 | 項目をControlキーを押しながらクリックして、名前の変更や別のフォルダへの移動を選ぶ |
| 並べ替える | Moreボタンの「Sort By」で並び順を選ぶ。お気に入りバーの項目はドラッグで動かせる |

## 整理を続けるコツ

ブックマークは、一度整理しても==すぐにまた増えて==いきます。続けやすいルールを決めておきましょう。

:::check ブックマーク整理のルールの例
- バーには、毎日使うものだけを置く
- 名前を短く変える（「勤怠」「経費」など）
- 終わった案件のフォルダは、まとめて消すか「アーカイブ」フォルダに移す
- 月に1回、使っていないブックマークを見直す
- 仕事用と私用は、ブラウザのプロファイルで分ける
:::

仕事用と私用をプロファイルで分ける方法は[ブラウザのタブを整理するコツ](/articles/browser-tab-management/)で紹介しています。

## 安全に使うための注意

ブックマークは、フィッシング対策にも役立ちます。フィッシング対策協議会の資料では、メールのリンクを使わず、==自分でブックマークした公式サイトからログインする==方法が案内されています。よく使うサービスのログインページはブックマークしておきましょう。見分け方は[フィッシングメールの見分け方](/articles/phishing-email-signs/)で解説しています。

:::warn ブックマークで気をつけたいこと
- **ブックマークの名前やURLにパスワードを書かない**：同期しているほかの端末からも見える
- **会社のアカウントと私用のアカウントで同期を混ぜない**：仕事のページが私用の端末に同期されることがある
- **知らない拡張機能にブックマークを読ませない**：拡張機能を入れる前に、必要な権限を確認する
:::

パスワードの扱い方は[在宅ワークのパスワード管理](/articles/password-manager-remote-work/)、拡張機能の注意点は[ブラウザ拡張機能を安全に使う](/articles/browser-extensions-safety/)で解説しています。

## よくある失敗

:::warn ブックマーク整理で起こりがちなこと
- **何でもバーに置いて、バーがいっぱいになる**：毎日使うものだけに絞る
- **フォルダを細かく分けすぎる**：どこに入れたか分からなくなる
- **名前が長いまま**：バーに入る数が少なくなる
- **ブラウザを変えたときに取り込んだまま放置する**：「Imported」フォルダの中身を整理する
:::

## 買い足すならこの順番

:::writer
ブックマークの整理は、ブラウザの機能だけでできます。そのうえで、ブラウザを使う時間が長い人は、マウスの「戻る」「進む」ボタンや、ショートカットを使いやすいキーボードがあると、ページの行き来が楽になります。
:::

:::product 1|戻る・進むボタン付きのマウス|マウス サイドボタン 戻る 進む
**こんな人に**：ブラウザでページを行き来することが多い人

- 親指のボタンで、ページを戻る・進むができる
- ボタンに好きな操作を割り当てられるものもある
- 使い方は[マウスのサイドボタン活用術](/articles/mouse-side-buttons/)を参考に

**選ぶときのチェック**：ボタンの位置、本体の大きさ、接続方式
:::

:::product 2|専用アプリで機能を割り当てられるキーボード|キーボード キー割り当て ワイヤレス
**こんな人に**：ブックマーク マネージャーなどのショートカットを、キー1つで呼び出したい人

- メーカーのアプリで、キーに好きな機能を割り当てられるものがある
- 複数の機器を切り替えて使えるものもある
- 配列（JIS・US）を、今使っているキーボードに合わせて選ぶ

**選ぶときのチェック**：割り当てに使うアプリの対応OS、配列、接続方式
:::

:::item ロジクール MX KEYS S|-|https://logitech.com/en-sa/shop/p/mx-keys-s
専用アプリで機能を割り当てられる、ワイヤレスキーボードの一例です。

- Smart Actions（複数の操作をまとめて実行する機能）に対応
- 接続：Bluetooth、Logi Bolt
- 最大3台の機器を切り替えて使える
:::

## よくある質問

### Q. ブックマークを別のブラウザに移したい

Edgeでは、設定の「プロファイル」→「ブラウザー データのインポート」から、ほかのブラウザやHTMLファイルのブックマークを取り込めます。Chromeにもブックマークを取り込む機能があります。

### Q. ブックマークをバックアップしておきたい

ブラウザのアカウントで同期しておけば、ほかの端末でも同じブックマークを使えます。会社のPCでは、同期してよいアカウントかどうかを確認しましょう。

### Q. あとで読むページもブックマークしていい？

一時的に読みたいページは、「あとで読む」用のフォルダを1つ作り、読み終えたら消すようにすると、ブックマークが増えすぎるのを防げます。

## まとめ

:::summary この記事のポイント
1. 毎日使うものはバーに、それ以外は用途別のフォルダに入れる
2. ChromeはCtrl＋Shift＋Bでバー、Ctrl＋Shift＋Oでマネージャー。Edgeは「名前で並べ替え」も使える
3. 名前を短くし、使わなくなったものは定期的に消す。パスワードはブックマークに書かない
:::

ブックマークは、置き場所を決めるだけで探す時間が減ります。まずは==毎日開くページを5つ選んで、バーに短い名前で並べる==ことから始めましょう。

[[shop:マウス サイドボタン 戻る 進む|サイドボタン付きマウスを探す]]

## 参考情報

- Google Chrome ヘルプ「Chrome でブックマークを作成、表示、編集する」：https://support.google.com/chrome/answer/188842?hl=ja&co=GENIE.Platform%3DDesktop
- Google Chrome ヘルプ「Chrome のキーボード ショートカット」：https://support.google.com/chrome/answer/157179?hl=ja&co=GENIE.Platform%3DDesktop
- Microsoft サポート「Microsoft Edge でお気に入りを整理する」：https://support.microsoft.com/ja-jp/edge/organize-favorites-in-microsoft-edge
- Microsoft サポート「Microsoft Edge でお気に入りやパスワードをインポートする」：https://support.microsoft.com/ja-jp/edge/import-your-favorites-and-passwords-in-microsoft-edge
- Apple サポート「Add a bookmarks folder in Safari on Mac」：https://support.apple.com/guide/safari/ibrwd006449a/mac
- Apple サポート「Organize your Favorites in Safari on Mac」：https://support.apple.com/guide/safari/ibrwa04d5959/mac
- フィッシング対策協議会「利用者向けフィッシング詐欺対策ガイドライン 2024年度版」：https://www.antiphishing.jp/report/consumer_antiphishing_guideline_2024.pdf
- Logitech「MX KEYS S」：https://logitech.com/en-sa/shop/p/mx-keys-s
