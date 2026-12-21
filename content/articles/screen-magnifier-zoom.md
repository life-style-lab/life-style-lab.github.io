---
title: 画面の文字を大きくする方法｜拡大鏡と表示倍率の使い分け
date: 2026-12-21T21:32:00+09:00
category: monitor
description: 画面の文字が小さくて読みにくいときに使える方法を整理しました。Windowsの「テキストのサイズ」と「拡大縮小（スケール）」の違い、拡大鏡のショートカット、Macのズーム、ブラウザのページのズームの使い分けと、よくある失敗をまとめています。
tags: [文字サイズ, 拡大鏡, 表示倍率, アクセシビリティ, モニター]
---

:::reader
ノートPCの画面の文字が小さくて、つい顔を近づけてしまいます。全部大きくすると作業スペースが狭くなるし、どうするのがいいの？
:::

:::writer
文字を大きくする方法は、**画面全体・文字だけ・一部だけ・ブラウザだけ**の4通りに分けられます。見たいものに合わせて使い分けると、作業スペースを保ったまま読みやすくできますよ！
:::

画面の文字が小さいと、つい画面に顔を近づけてしまいます。OSやブラウザには文字を大きくする機能がいくつもあり、==目的に合ったものを選ぶと、作業スペースを狭くしすぎずに済みます==。

この記事では、==Windows・Mac・ブラウザで文字を大きくする方法と使い分け==を、Microsoft・Apple・Googleの公式ヘルプをもとに解説します。

:::summary 忙しい人向け：この記事の結論
1. **いつも小さいなら、Windowsは「テキストのサイズ」か「拡大縮小（スケール）」**で常に大きく表示する
2. **一時的に細かい部分を見たいなら「拡大鏡」**。WindowsはWindowsキー＋プラス、Macは設定後にOption＋Command＋8
3. **特定のWebページだけ読みにくいなら、ブラウザのズーム**（Ctrl／Command＋プラス）
:::

## 4つの方法と使い分け

文字を大きくする方法は、大きくなる範囲で分けると選びやすくなります。

| 方法 | 大きくなる範囲 | 向いている場面 |
|---|---|---|
| 拡大縮小（スケール） | 文字・アイコン・ボタン・アプリすべて | 画面全体が小さく感じる |
| テキストのサイズ | 文字だけ | レイアウトはそのまま、文字だけ読みやすくしたい |
| 拡大鏡・ズーム | 画面の一部や全体を一時的に拡大 | 細かい表や図をその時だけ見たい |
| ブラウザのズーム | Webページの中だけ | 特定のサイトだけ文字が小さい |

==いつも小さいなら常時の設定、ときどきなら一時的な拡大==、と分けて考えるのがコツです。

:::figure 文字を大きくする方法の使い分け
<svg viewBox="0 0 400 290" xmlns="http://www.w3.org/2000/svg">
<g font-size="11" fill="#2b2d2f">
<text x="14" y="18" font-size="12" font-weight="bold">いつも小さい？ ときどき？</text>
<rect x="14" y="30" width="180" height="24" rx="4" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="26" y="47" font-weight="bold" fill="#1f8a70">いつも小さい（常時の設定）</text>
<rect x="206" y="30" width="180" height="24" rx="4" fill="#ffffff" stroke="#c07a10" stroke-width="2"/>
<text x="218" y="47" font-weight="bold" fill="#c07a10">ときどき（一時的に拡大）</text>
<rect x="14" y="64" width="180" height="96" rx="4" fill="#e6e8ea" stroke="#5f6670"/>
<rect x="26" y="74" width="60" height="40" rx="2" fill="#ffffff" stroke="#b9bfc4"/>
<rect x="32" y="80" width="14" height="10" fill="#1f8a70"/><rect x="50" y="82" width="30" height="5" fill="#2b2d2f"/>
<rect x="32" y="96" width="48" height="5" fill="#2b2d2f"/>
<text x="94" y="88" font-weight="bold">スケール</text>
<text x="94" y="103" font-size="10">全部が大きく</text>
<rect x="26" y="118" width="60" height="34" rx="2" fill="#ffffff" stroke="#b9bfc4"/>
<rect x="32" y="124" width="8" height="6" fill="#1f8a70"/><rect x="44" y="124" width="36" height="7" fill="#2b2d2f"/>
<rect x="32" y="138" width="48" height="7" fill="#2b2d2f"/>
<text x="94" y="132" font-weight="bold">テキストサイズ</text>
<text x="94" y="147" font-size="10">文字だけ大きく</text>
<rect x="206" y="64" width="180" height="96" rx="4" fill="#e6e8ea" stroke="#5f6670"/>
<rect x="218" y="74" width="60" height="40" rx="2" fill="#ffffff" stroke="#b9bfc4"/>
<circle cx="248" cy="94" r="14" fill="#ffffff" stroke="#c07a10" stroke-width="2"/>
<line x1="258" y1="104" x2="268" y2="112" stroke="#c07a10" stroke-width="3"/>
<text x="286" y="88" font-weight="bold">拡大鏡・ズーム</text>
<text x="286" y="103" font-size="10">一部を一時的に</text>
<rect x="218" y="118" width="60" height="34" rx="2" fill="#ffffff" stroke="#b9bfc4"/>
<rect x="218" y="118" width="60" height="8" fill="#b9bfc4"/>
<rect x="224" y="132" width="48" height="7" fill="#2b2d2f"/>
<text x="286" y="132" font-weight="bold">ブラウザ</text>
<text x="286" y="147" font-size="10">ページの中だけ</text>
<text x="14" y="186" font-size="12" font-weight="bold">すぐ使えるショートカット</text>
<rect x="14" y="196" width="372" height="74" rx="4" fill="#ffffff" stroke="#b9bfc4"/>
<text x="24" y="216">Windows 拡大鏡</text><text x="160" y="216" fill="#1f8a70">Windowsキー＋＋（終了：＋Esc）</text>
<text x="24" y="238">Mac ズーム</text><text x="160" y="238" fill="#1f8a70">Option＋Command＋8（要設定）</text>
<text x="24" y="260">ブラウザ（Chrome）</text><text x="160" y="260" fill="#1f8a70">Ctrl／Command＋＋</text>
<text x="14" y="284" font-size="10" fill="#5f6670">各社の公式ヘルプより（模式図）</text>
</g>
</svg>
:::

## Windows：常に大きく表示する設定

Microsoftのサポートでは、文字だけを大きくする方法と、すべてを大きくする方法を分けて案内しています。

:::check Windows 11の設定場所
- **文字だけ大きく**：「設定」→「アクセシビリティ」→「テキストのサイズ」で、スライダーを動かして「適用」
- **すべて大きく**：「設定」→「システム」→「ディスプレイ」→「拡大縮小とレイアウト」で、「拡大縮小」を125%・150%などに変更
- **アクセシビリティの設定をすぐ開く**：Windowsキー＋U
:::

==レイアウトはそのままで文字だけ読みにくいなら「テキストのサイズ」==、アイコンやボタンも小さく感じるなら「拡大縮小」が向いています。モニターのサイズと解像度の関係は[在宅ワーク用モニターのサイズと解像度の選び方](/articles/monitor-size-resolution-guide/)で解説しています。

:::point 拡大縮小を上げると、表示できる量は減る
拡大縮小を150%にすると、1画面に表示できる量は少なくなります。表計算や資料を並べて見ることが多いなら、==文字だけ大きくする「テキストのサイズ」から試す==と、作業スペースを保ちやすくなります。
:::

## 拡大鏡・ズーム：一時的に拡大する

Windowsの拡大鏡は、==Windowsキー＋プラス（＋）ですぐに起動==でき、起動中は同じキーで拡大、Windowsキー＋マイナス（－）で縮小、Windowsキー＋Escで終了します。

| 操作（Windows 拡大鏡） | キー |
|---|---|
| 起動・拡大 | Windowsキー＋＋ |
| 縮小 | Windowsキー＋－ |
| 終了 | Windowsキー＋Esc |
| 全画面表示／レンズ表示 | Ctrl＋Alt＋F／Ctrl＋Alt＋L |

Macでは、「システム設定」→「アクセシビリティ」→「ズーム」で「キーボードショートカットを使ってズーム」をオンにすると、==Option＋Command＋8でズームのオン・オフ==、Option＋Command＋プラス／マイナスで拡大・縮小ができます。

:::memo 画面共有中の拡大鏡に注意
Web会議で画面を共有しているときに拡大鏡を使うと、拡大した画面が相手にも映ることがあります。==説明のために拡大するのは便利==ですが、関係ないウィンドウが映らないよう気をつけましょう。
:::

## ブラウザ：ページの中だけ大きくする

Chromeでは、==Ctrl＋プラス（MacはCommand＋プラス）でページを拡大==、Ctrl＋マイナスで縮小できます。設定の「デザイン」から、すべてのサイトに適用するページのズームやフォントサイズも変えられます。

| 調整したいこと | Chromeでの方法 |
|---|---|
| 今見ているサイトだけ拡大 | Ctrl／Command＋プラス、またはメニューの「ズーム」 |
| すべてのサイトを拡大 | 「設定」→「デザイン」→「ページのズーム」 |
| 文字の大きさだけ変える | 「設定」→「デザイン」→「フォントサイズ」 |

Googleのヘルプによると、サイトによっては文字の大きさだけを変えられないことがあります。そのときはページのズームを使いましょう。

## よくある失敗

:::warn 文字を大きくするときに起こりがちなこと
- **小さいまま画面に顔を近づける**：姿勢が前のめりになりやすい。距離の目安は[在宅ワークの目の疲れ対策](/articles/eye-strain-prevention/)も参考に
- **拡大縮小を上げすぎる**：表示できる量が減り、スクロールやウィンドウの切り替えが増える
- **ブラウザのズームが戻らない**：サイトごとに倍率が記憶されることがある。メニューの「ズーム」で確認する
- **画面共有中に拡大鏡を開いたままにする**：相手の画面でも拡大された状態が映る
:::

## 買い足すならこの順番

:::writer
まずはOSとブラウザの設定で十分なことが多いです。ノートPCの画面がどうしても小さいときは、大きめの外付けモニターも検討しましょう。
:::

:::product 1|24〜27インチの外付けモニター|モニター 27インチ 在宅ワーク
**こんな人に**：ノートPCの画面が小さく、拡大すると作業スペースが足りない人

- 画面が大きいぶん、文字を大きくしても表示できる量を保ちやすい
- ノートPCの画面と並べて使える
- 高さを調整できるものなら、目線の位置も合わせやすい

**選ぶときのチェック**：画面サイズと解像度の組み合わせ、入力端子、高さ調整の有無
:::

:::product 2|モニターアーム|モニターアーム シングル
**こんな人に**：画面との距離や高さを細かく調整したい人

- 画面を手前に引き寄せられる
- 高さを目線に合わせやすい
- 机の上が広く使える

**選ぶときのチェック**：対応するモニターの重さとサイズ、VESA規格、机の天板の厚さ
:::

:::item EIZO FlexScan EV2490|-|https://www.eizo.co.jp/products/lcd/ev2490/
ノートPCと組み合わせやすい、在宅ワーク向けモニターの一例です。

- 23.8型、解像度1920×1080
- USB-Cケーブル1本で映像表示とPCへの給電（最大70W）ができる
- 入力はUSB-C（DisplayPort Alt Mode）、DisplayPort、HDMI
:::

## よくある質問

### Q. 「テキストのサイズ」を変えても大きくならないアプリがある

アプリによっては、Windowsのテキストのサイズの設定が反映されないことがあります。その場合は、アプリ内の表示倍率（Ctrl＋マウスホイールなど）や、拡大縮小（スケール）の設定を使いましょう。

### Q. 拡大鏡はどんなときに便利？

小さな表の数字や、画像の細かい部分を==その場だけ大きく見たいとき==に便利です。常に大きくしたい場合は、テキストのサイズや拡大縮小の設定のほうが使いやすいでしょう。

### Q. 会社のPCでも設定を変えていい？

テキストのサイズや拡大縮小は、個人の見やすさのための設定で、多くの場合は利用者が変更できます。会社によっては管理者が設定を制限していることもあるので、変更できないときは情報システム部門に相談しましょう。

## まとめ

:::summary この記事のポイント
1. いつも小さいなら「テキストのサイズ」（文字だけ）か「拡大縮小」（すべて）を常時の設定で
2. 一時的に見たい部分は、拡大鏡（Windowsキー＋＋）やMacのズーム（Option＋Command＋8）で
3. 特定のWebページはブラウザのズーム（Ctrl／Command＋＋）で調整する
:::

文字が読みにくいまま我慢すると、姿勢も崩れがちです。まずは==Windowsキー＋Uでアクセシビリティの設定を開き、テキストのサイズを1段階だけ上げてみる==ところから始めてみましょう。

[[shop:モニター 27インチ 在宅ワーク|外付けモニターを探す]]

## 参考情報

- Microsoft サポート「テキストとアプリを大きくする」：https://support.microsoft.com/ja-jp/accessibility/windows/make-text-and-apps-bigger
- Microsoft サポート「拡大鏡のキーボード ショートカットとタッチ ジェスチャ」：https://support.microsoft.com/ja-jp/accessibility/windows/magnifier/magnifier-keyboard-shortcuts-and-touch-gestures
- Apple サポート「Zoom in on your Mac screen」：https://support.apple.com/guide/mac-help/zoom-in-on-your-mac-screen-mchl779716b8/mac
- Google Chrome ヘルプ「テキスト、画像、動画のサイズを変更する（拡大、縮小）」：https://support.google.com/chrome/answer/96810?hl=ja&co=GENIE.Platform%3DDesktop
- EIZO「FlexScan EV2490」：https://www.eizo.co.jp/products/lcd/ev2490/
