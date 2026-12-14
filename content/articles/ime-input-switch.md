---
title: 日本語入力の切り替えを楽にする設定｜かな・英数キーの使い方
date: 2026-12-15T03:32:00+09:00
category: productivity
description: 日本語と英字の入力切り替えで打ち間違いが多い人向けに、切り替えを楽にする設定を整理。Windows 11のMicrosoft IMEで無変換・変換キーに日本語入力のオフ・オンを割り当てる方法、Macのかな・英数キーとCaps Lockでの切り替え、英語配列キーボードでの注意、パスワード入力時の注意をまとめました。
tags: [日本語入力, IME, キーボード, ショートカット, 在宅ワーク]
---

:::reader
メールやチャットで、日本語のつもりが英字になっていたり、その逆だったり…。毎回「半角/全角」キーを押して、今どっちか確認するのが面倒！
:::

:::writer
WindowsのIMEは、**キーを押すたびに切り替わる「トグル」方式**なので、今の状態が分かりにくいんです。「このキーは必ず英字、このキーは必ず日本語」と決まった操作にすると、打ち間違いがぐっと減りますよ。設定方法を整理しますね！
:::

文章を書く仕事では、日本語と英字（URLやメールアドレス、数字など）を何度も切り替えます。切り替えを間違えると、==打ち直しの手間がかかり、集中も途切れ==がちです。

この記事では、==Windows・Macで日本語入力の切り替えを楽にする設定==をまとめます。キーボードの配列の選び方は[在宅ワーク向けキーボードの選び方](/articles/keyboard-for-remote-work/)で解説しています。

:::summary 忙しい人向け：この記事の結論
1. **「押すたびに切り替わる」より「押せば必ずその状態になる」キー**のほうが、今の状態を気にせず入力できる
2. **WindowsのMicrosoft IMEでは、無変換キーに日本語入力オフ、変換キーにオンを割り当てる**と、Macのかな・英数キーに近い操作になる
3. **Macはかな・英数キーが基本**。英語配列ならCaps Lockで切り替える設定も使える
:::

## 「トグル」と「決まった状態にする」キーの違い

| 方式 | 例 | 特徴 |
|---|---|---|
| トグル（押すたびに切り替え） | Windowsの「半角/全角」キー | 今どちらの状態か確認が必要 |
| 決まった状態にする | Macの「かな」「英数」キー | 押せば必ずその状態になる |

==トグル方式は、今の状態が分からないと、押すことで逆に切り替えてしまう==ことがあります。「英字にしたいときはこのキー、日本語にしたいときはこのキー」と決まっていれば、状態を確認せずに打ち始められます。

:::figure 日本語入力の切り替えキーの割り当て例（JIS配列）
<svg viewBox="0 0 400 270" xmlns="http://www.w3.org/2000/svg">
<g font-size="11" fill="#2b2d2f">
<text x="20" y="22" font-weight="bold">Windows（Microsoft IMEの設定例）</text>
<rect x="20" y="34" width="360" height="56" rx="6" fill="#e6e8ea"/>
<rect x="30" y="54" width="40" height="24" rx="4" fill="#ffffff" stroke="#b9bfc4"/>
<text x="50" y="70" text-anchor="middle" font-size="10">Alt</text>
<rect x="76" y="54" width="56" height="24" rx="4" fill="#ffffff" stroke="#c07a10" stroke-width="2"/>
<text x="104" y="70" text-anchor="middle" font-size="10" fill="#c07a10">無変換</text>
<rect x="138" y="54" width="110" height="24" rx="4" fill="#ffffff" stroke="#b9bfc4"/>
<text x="193" y="70" text-anchor="middle" font-size="10">スペース</text>
<rect x="254" y="54" width="48" height="24" rx="4" fill="#ffffff" stroke="#1f8a70" stroke-width="2"/>
<text x="278" y="70" text-anchor="middle" font-size="10" fill="#1f8a70">変換</text>
<rect x="308" y="54" width="60" height="24" rx="4" fill="#ffffff" stroke="#b9bfc4"/>
<text x="338" y="70" text-anchor="middle" font-size="10">カタカナ</text>
<text x="104" y="106" text-anchor="middle" font-size="10" fill="#c07a10">→ 英字（IMEオフ）</text>
<text x="278" y="106" text-anchor="middle" font-size="10" fill="#1f8a70">→ 日本語（IMEオン）</text>
<text x="20" y="146" font-weight="bold">Mac（JIS配列）</text>
<rect x="20" y="158" width="360" height="56" rx="6" fill="#e6e8ea"/>
<rect x="60" y="178" width="56" height="24" rx="4" fill="#ffffff" stroke="#c07a10" stroke-width="2"/>
<text x="88" y="194" text-anchor="middle" font-size="10" fill="#c07a10">英数</text>
<rect x="122" y="178" width="140" height="24" rx="4" fill="#ffffff" stroke="#b9bfc4"/>
<text x="192" y="194" text-anchor="middle" font-size="10">スペース</text>
<rect x="268" y="178" width="56" height="24" rx="4" fill="#ffffff" stroke="#1f8a70" stroke-width="2"/>
<text x="296" y="194" text-anchor="middle" font-size="10" fill="#1f8a70">かな</text>
<text x="88" y="230" text-anchor="middle" font-size="10" fill="#c07a10">→ 英字</text>
<text x="296" y="230" text-anchor="middle" font-size="10" fill="#1f8a70">→ 日本語</text>
<text x="20" y="260" font-size="10" fill="#5f6670">※模式図。キーの位置や表記はキーボードによって異なる</text>
</g>
</svg>
:::

## Windows：Microsoft IMEのキー設定

Windows 10（バージョン2004以降）とWindows 11のMicrosoft IMEでは、==無変換キーや変換キーなどに割り当てる機能を変更==できます。

1. タスクバーの「A」または「あ」を右クリックし、「設定」を選ぶ
2. 「キーとタッチのカスタマイズ」を開く
3. 無変換キーに「IME-オフ」、変換キーに「IME-オン」を割り当てる

こうすると、==スペースキーの左右の親指の位置で、英字と日本語を確実に切り替えられ==、Macの「英数」「かな」キーに近い使い方になります。

:::memo 割り当てられるキーには限りがある
新しいMicrosoft IMEでは、機能を割り当てられるキーは、無変換キー、変換キー、Ctrl＋Space、Shift＋Spaceなどに限られています。以前のIMEのように、自由なキーの組み合わせに割り当てることはできません。
:::

## Mac：かな・英数キーとCaps Lock

MacのJIS配列のキーボードでは、==「かな」キーで日本語、「英数」キーで英字==に切り替えるのが基本です。押せば必ずその状態になるので、今の状態を気にせず入力できます。

Appleのサポート情報によると、入力ソースの設定でオプションを選ぶと、==Caps Lockキーで英字と日本語の入力ソースを切り替える==こともできます。英語配列のキーボードで「かな」「英数」キーがない場合に便利です。

また、Control＋Option＋スペースバーで入力メニューの次の入力ソースを、Control＋スペースバーで前の入力ソースを選べます。

## 英語配列のキーボードを使う場合

英語配列（US配列）のキーボードには、「半角/全角」「無変換」「変換」キーがありません。==キーボードの配列と、OSで設定しているキーボードの種類が合っているか==を確認しましょう。合っていないと、記号の位置がずれて入力しにくくなります。

マルチペアリングのキーボードで、WindowsとMacを切り替えて使う場合は、OSごとにキーの役割が変わることもあります。詳しくは[マルチペアリングキーボードの選び方](/articles/multi-pairing-keyboard/)で解説しています。

:::warn パスワード入力のときは状態を確認する
パスワードの入力欄では、入力した文字が「●」で表示されるため、日本語入力のまま打っても気づきにくいことがあります。ログインできないときは、日本語入力がオフになっているか、Caps Lockがオンになっていないかを確認しましょう。
:::

## 入力の効率をさらに上げる

切り替えの設定とあわせて、よく使う言葉を辞書に登録したり、ショートカットを覚えたりすると、入力がさらに速くなります。

- **ユーザー辞書**：よく使うあいさつや住所を短い読みで登録する（[よく使う文章をすばやく入力する方法](/articles/text-snippets-dictionary/)）
- **ショートカット**：コピーや貼り付け、元に戻すなどの基本操作（[作業が速くなるショートカットキー](/articles/keyboard-shortcuts-productivity/)）

## 買い足すならこの順番

:::writer
まずは今のキーボードで、切り替えキーの設定を見直してみましょう。WindowsとMacの両方で使うなら、OSに合わせてキーの役割を切り替えてくれるキーボードも便利です。
:::

:::product 1|日本語配列（JIS）のキーボード|キーボード 日本語配列 薄型
**こんな人に**：無変換・変換キーで入力を切り替えたい人

- 無変換・変換キーがあり、IMEのオン・オフを割り当てやすい
- かな表記があり、日本語入力に慣れた配列

**選ぶときのチェック**：配列、キーの大きさ、接続方式
:::

:::item エレコム Bluetooth薄型ミニキーボード “Slint” TK-TM10BP|-|https://www.elecom.co.jp/products/TK-TM10BPBK.html
OSに合わせて入力モードを切り替える機能を持つ、ミニキーボードの一例です。

- Windows・macOS・ChromeOS・iOS/iPadOS・AndroidのOSを自動で識別する（メーカー公式サイトより）
- 最大3台までの機器を切り替えて使える
:::

:::product 2|WindowsとMacの両方に対応したキーボード|キーボード Windows Mac 両対応
**こんな人に**：WindowsとMacを1台のキーボードで使いたい人

- OSに合わせてキーの役割を切り替えられる製品もある
- 印字にWindows・Macの両方のキーが書かれているものは迷いにくい

**選ぶときのチェック**：対応OS、切り替え方法、配列
:::

## よくある質問

### Q. 「半角/全角」キーはもう使わなくていい？

無変換・変換キーで切り替えるようにすれば、「半角/全角」キーを押す回数は減らせます。「半角/全角」キーの機能はそのままなので、慣れた操作と併用しても問題ありません。

### Q. 会社のPCでIMEの設定を変えてもいい？

IMEのキー設定は、個人の使いやすさのための設定で、変更できることが多いです。ただし、会社が設定を管理している場合は変えられないこともあるので、その場合は情報システム部門に確認しましょう。

### Q. ローマ字入力とかな入力、どちらがいい？

どちらでも構いません。今慣れている方法を続けるのが効率的です。ローマ字入力は英字のキー配置と共通なので、英字の入力にも慣れやすいという面があります。

## まとめ

:::summary この記事のポイント
1. **押せば必ずその状態になるキー**で切り替えると、打ち間違いが減る
2. **Windowsは無変換キーにIMEオフ、変換キーにIMEオン**を割り当てる
3. **Macはかな・英数キー**。英語配列ならCaps Lockでの切り替えも使える
:::

切り替えの設定は数分で終わりますが、毎日の入力のストレスを確実に減らしてくれます。まずは今日、IMEのキー設定を開いて、無変換・変換キーの割り当てを確認してみてください。

[[shop:キーボード 日本語配列 薄型|日本語配列キーボード]]

## 参考情報

- 日本HP「Microsoft IMEのキー設定を変更する方法」：https://jp.ext.hp.com/v-ivr/common/os-howto/faq/93/
- @IT「Windows 11のMicrosoft IMEで、いつものキーカスタマイズができないときの対処法」：https://atmarkit.itmedia.co.jp/ait/articles/2111/29/news024.html
- Apple サポート「日本語入力ユーザガイド」：https://support.apple.com/ja-jp/guide/japanese-input-method/jpimf6ffb247
- エレコム 公式サイト「Bluetooth薄型ミニキーボード “Slint”」：https://www.elecom.co.jp/products/TK-TM10BPBK.html
