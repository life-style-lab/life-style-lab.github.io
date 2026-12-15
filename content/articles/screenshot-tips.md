---
title: スクリーンショットの撮り方と共有のコツ｜Windows・Mac
date: 2026-12-15T18:32:00+09:00
category: productivity
description: 在宅ワークで画面の状態や操作手順をスクリーンショットで伝える機会が多い人向けに、撮り方と共有のコツを整理。WindowsのSnipping Tool、Macのスクリーンショット機能、必要な範囲だけを撮る・矢印や枠で示す方法、個人情報や通知の写り込みを防ぐ確認、チャットへの貼り付けと保存の使い分けをまとめました。
tags: [スクリーンショット, Snipping Tool, Mac, 情報共有, 在宅ワーク]
---

:::reader
「エラーが出たら画面を送って」と言われるけど、毎回画面全体を撮って送ってる…。もっと見やすく、早く送る方法はないかな？
:::

:::writer
スクリーンショットは、**必要な範囲だけを撮って、見てほしい場所を示す**だけで、ぐっと伝わりやすくなります。撮り方の基本と、送る前に確認したいことを整理しますね！
:::

在宅ワークでは、エラーの画面や操作手順を、文字で説明するよりスクリーンショットで見せたほうが早い場面がたくさんあります。ただ、画面全体をそのまま送ると、==どこを見てほしいのか伝わりにくく、関係ない情報まで写り込む==ことがあります。

この記事では、==Windows・Macでのスクリーンショットの撮り方と、伝わる・安全に共有するコツ==をまとめます。ショートカットキー全般は[作業が速くなるショートカットキー](/articles/keyboard-shortcuts-productivity/)で解説しています。

:::summary 忙しい人向け：この記事の結論
1. **Windowsは「Windows＋Shift＋S」、Macは「Shift＋Command＋4」で範囲を選んで撮る**。画面全体より必要な部分だけを撮る
2. **矢印や枠で「ここを見てほしい」を示し、一言説明を添える**と伝わりやすい
3. **送る前に、通知・個人情報・ほかの仕事の情報が写っていないか確認**する。必要なら塗りつぶす
:::

## 基本の撮り方

| やりたいこと | Windows | Mac |
|---|---|---|
| 範囲を選んで撮る | Windows＋Shift＋S（Snipping Tool） | Shift＋Command＋4 |
| ウィンドウだけを撮る | Windows＋Shift＋Sで「ウィンドウ」を選ぶ | Shift＋Command＋4のあとスペース |
| 画面全体を撮る | Windows＋Shift＋Sで「全画面」を選ぶ | Shift＋Command＋3 |
| ツールを開いて選ぶ | Snipping Toolアプリ | Shift＋Command＋5 |

Microsoftのサポート情報によると、Windowsでは「Windowsロゴキー＋Shift＋S」でSnipping Toolの切り取りが始まり、==四角形、自由な形、ウィンドウ、全画面==から選んで撮れます。

Macでは、Appleのサポート情報にあるとおり、Shift＋Command＋3・4・5で撮影でき、Shift＋Command＋5のパネルでは保存先も選べます。

## 伝わるスクリーンショットの撮り方

:::figure 伝わるスクリーンショットの例
<svg viewBox="0 0 400 290" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar86" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto"><path d="M0 0L10 5L0 10z" fill="#c07a10"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<text x="20" y="22" font-weight="bold" fill="#c07a10">✕ 画面全体をそのまま</text>
<rect x="20" y="32" width="170" height="110" fill="#ffffff" stroke="#b9bfc4" stroke-width="2"/>
<rect x="26" y="38" width="158" height="10" fill="#e6e8ea"/>
<rect x="26" y="52" width="40" height="84" fill="#e6e8ea"/>
<rect x="72" y="52" width="112" height="84" fill="#eef7f4"/>
<rect x="130" y="112" width="50" height="20" fill="#b9bfc4"/>
<text x="155" y="126" text-anchor="middle" font-size="10">通知</text>
<text x="105" y="160" text-anchor="middle" font-size="10" fill="#c07a10">どこを見ればいい？</text>
<text x="105" y="176" text-anchor="middle" font-size="10" fill="#c07a10">通知も写っている</text>
<text x="210" y="22" font-weight="bold" fill="#1f8a70">◎ 必要な範囲＋印</text>
<rect x="210" y="32" width="170" height="110" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<rect x="222" y="48" width="146" height="14" fill="#ffffff" stroke="#b9bfc4"/>
<rect x="222" y="70" width="146" height="14" fill="#ffffff" stroke="#b9bfc4"/>
<rect x="222" y="92" width="100" height="18" rx="3" fill="#ffffff" stroke="#c07a10" stroke-width="2.5"/>
<text x="272" y="105" text-anchor="middle" font-size="10">エラー表示</text>
<line x1="356" y1="132" x2="328" y2="108" stroke="#c07a10" stroke-width="2" marker-end="url(#ar86)"/>
<text x="295" y="160" text-anchor="middle" font-size="10" fill="#1f8a70">見てほしい場所が</text>
<text x="295" y="176" text-anchor="middle" font-size="10" fill="#1f8a70">ひと目で分かる</text>
<text x="20" y="214" font-weight="bold">送るときに一言添える</text>
<text x="20" y="234" font-size="10">「〇〇の画面で保存を押すと、赤枠のエラーが出ます。」</text>
<text x="20" y="252" font-size="10">→ 何をしたときの画面か、何に困っているかを書く</text>
<text x="20" y="282" font-size="10" fill="#5f6670">※模式図。印の付け方は使うツールによって異なる</text>
</g>
</svg>
:::

- **必要な範囲だけを撮る**：画面全体ではなく、エラーや操作の部分が分かる範囲に絞る
- **見てほしい場所に印を付ける**：枠や矢印を書き込む。Snipping Toolなどには書き込みの機能がある
- **一言説明を添える**：「何をしたときの画面か」「何に困っているか」を書く
- **手順を伝えるときは番号を付ける**：複数枚になるときは、順番が分かるようにする

==画像だけ送ると、受け取った人が状況を推測しなければなりません==。チャットで送るときの書き方は[チャットで伝わる書き方](/articles/chat-writing-tips/)も参考にしてください。

## 送る前に確認したいこと

スクリーンショットには、画面に表示されているものがそのまま写ります。

:::warn 写り込みに注意
- **通知**：チャットやメールの通知の中身が写っていないか
- **個人情報**：名前、メールアドレス、電話番号、住所など
- **ほかの仕事の情報**：ブラウザのタブ名、別のファイル名、デスクトップのアイコン
- **パスワードやトークン**：設定画面のキーや、URLに含まれる情報
:::

見せる必要のない部分は、==切り取るか、塗りつぶしてから送りましょう==。ぼかしは画像の加工のしかたによっては読み取れることがあるため、塗りつぶしのほうが確実です。

通知を一時的に止める方法は[通知を減らして集中する設定](/articles/notification-focus-settings/)で解説しています。

## 保存とクリップボードの使い分け

| 方法 | 向いている場面 | ポイント |
|---|---|---|
| クリップボードにコピー（保存しない） | チャットにすぐ貼り付ける | ファイルが増えない |
| ファイルとして保存 | 手順書や報告書に使う、あとで見返す | 保存先と名前を決めておく |

Macでは、撮影のキーにControlを加えると、ファイルを作らずにクリップボードへコピーできます。ファイルとして保存する場合は、==デスクトップに散らばらないよう保存先を決めておく==と、あとで探しやすくなります。ファイル名の付け方は[ファイル名の付け方とフォルダ整理](/articles/file-naming-folders/)で解説しています。

:::point 動画のほうが伝わる場面も
操作の流れや、動きのある不具合は、静止画より画面録画のほうが伝わりやすいことがあります。画面録画のコツは[画面録画で説明動画を作るコツ](/articles/screen-recording-explain/)で解説しています。
:::

## 買い足すならこの順番

:::writer
スクリーンショットは標準機能で十分撮れます。よく使う操作をキー1つで呼び出したい人は、キーの割り当てができるキーボードを検討しましょう。
:::

:::product 1|キーの割り当てができるキーボード|キーボード ショートカットキー 割り当て
**こんな人に**：スクリーンショットなどの操作をキー1つで呼び出したい人

- 専用ソフトで、よく使う操作をキーに割り当てられる製品がある
- 毎日の小さな手間を減らせる

**選ぶときのチェック**：キーの割り当て機能、対応OS、配列
:::

:::item ロジクール MX Keys Mini for Business|-|https://www.logitech.com/ja-jp/business/shop/p/mx-keys-mini-for-business
複数の機器を切り替えて使える、コンパクトなワイヤレスキーボードの一例です。

- Easy-Switchで最大3台の機器を切り替え（メーカー公式サイトより）
- 接続：Logi BoltレシーバーとBluetooth Low Energy
- USB-Cで充電する充電式
:::

:::product 2|サブモニター|モニター 23.8インチ フルHD
**こんな人に**：スクリーンショットを撮りながら、説明を書くことが多い人

- 撮りたい画面と、チャットや文書を並べて表示できる
- 切り替えの手間が減る

**選ぶときのチェック**：画面サイズ、接続方式、机のスペース
:::

## よくある質問

### Q. Print Screenキーを押しても何も起こらない

Windowsでは、設定によってPrint Screenキーの動きが変わります。範囲を選んで撮りたいときは、Windows＋Shift＋Sを使うのが確実です。

### Q. 撮ったスクリーンショットが見つからない

Windowsでは、Snipping Toolで撮った画像はクリップボードにコピーされ、通知から開いて保存できます。Macでは、初期設定ではデスクトップに保存されます。保存先を変更している場合は、Shift＋Command＋5のオプションで確認しましょう。

### Q. スマホで画面を撮って送ってもいい？

画面の反射や角度で見にくくなるうえ、周りの物まで写り込むことがあります。PCの機能でスクリーンショットを撮るほうが、きれいで安全です。

## まとめ

:::summary この記事のポイント
1. **範囲を選んで撮る**（Windows＋Shift＋S、Shift＋Command＋4）
2. **枠や矢印で見てほしい場所を示し、一言説明を添える**
3. **通知・個人情報・ほかの仕事の情報が写っていないか**確認し、必要なら塗りつぶす
:::

スクリーンショットは、撮り方と送り方を少し工夫するだけで、相手の理解が早くなります。次に画面を送るときは、範囲を絞って印を付けてから送ってみてください。

[[shop:キーボード ショートカットキー 割り当て|キーボード]]

## 参考情報

- Microsoft サポート「Snipping Tool を使ってスクリーン ショットをキャプチャする」：https://support.microsoft.com/ja-jp/help/13776/
- Microsoft「Snipping Tool」：https://www.microsoft.com/en-us/windows/tips/snipping-tool
- Apple サポート「Mac でスクリーンショットを撮る」：https://support.apple.com/ja-jp/102646
- ロジクール「MX Keys Mini for Business」：https://www.logitech.com/ja-jp/business/shop/p/mx-keys-mini-for-business
