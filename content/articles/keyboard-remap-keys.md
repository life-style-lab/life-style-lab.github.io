---
title: キーの割り当てを変える｜使わないキーを便利にする方法
date: 2026-12-27T00:32:00+09:00
category: productivity
description: Caps Lockを押し間違えて大文字になる、ほとんど使わないキーがもったいない…という人へ。WindowsのPowerToys「Keyboard Manager」、Macの「修飾キー」、Copilotキーのカスタマイズの使い方と、割り当てを変えるときの注意点を公式情報をもとにまとめました。
tags: [キーボード, キー割り当て, PowerToys, Mac, 効率化]
---

:::reader
Caps Lockをうっかり押して、気づいたら大文字ばかり打っていることがあります。逆に、ほとんど使っていないキーもあって…。キーの役割って変えられるんでしょうか？
:::

:::writer
変えられますよ！Windowsなら**Microsoftの無料ツール「PowerToys」**、Macなら**標準の「修飾キー」の設定**で、キーの役割を入れ替えられます。押し間違えやすいキーを無効にしたり、よく使う操作に変えたりできるんです。
:::

キーボードには、==あまり使わないのに押し間違えやすいキー==があります。割り当てを変えれば、押し間違いを減らしたり、よく使う操作をキー1つで呼び出したりできます。

この記事では、==Windows・Macでキーの割り当てを変える方法と、変える前に知っておきたい注意点==を、MicrosoftとAppleの公式情報をもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **WindowsはPowerToysの「Keyboard Manager」**でキーやショートカットを入れ替えられる。PowerToysが起動している間だけ有効
2. **Macは「システム設定」→「キーボード」→「キーボードショートカット」→「修飾キー」**で、Caps Lockなどの動作を変えられる
3. **会社のPCでは、ツールのインストールや設定の変更が制限されていることがある**。変える前に社内のルールを確認する
:::

## 割り当てを変えると便利なキー

まず、==「押し間違えて困るキー」と「ほとんど使わないキー」==を探してみましょう。

| よくある悩み | 割り当ての例 |
|---|---|
| Caps Lockを押し間違えて大文字になる | Caps Lockを無効にする、またはCtrl（Control）にする |
| ほとんど使わないキーがある | よく使うショートカット（コピー、スクリーンショットなど）にする |
| WindowsとMacでキーの位置が違って戸惑う | 修飾キーの位置を、もう一方のOSに合わせる |
| Copilotキーをあまり使わない | 別のアプリを起動するキーにする（対応するPCのみ） |

日本語入力の切り替えに使うキーは、IMEの設定で変えるのが基本です。方法は[日本語入力の切り替えを楽にする設定](/articles/ime-input-switch/)で解説しています。

:::figure キーの割り当てを変える方法の比較
<svg viewBox="0 0 400 290" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar96" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<text x="14" y="20" font-size="12" font-weight="bold">例：Caps Lockの役割を変える</text>
<rect x="40" y="34" width="96" height="40" rx="5" fill="#e6e8ea" stroke="#5f6670"/>
<text x="88" y="59" text-anchor="middle" font-weight="bold">Caps Lock</text>
<line x1="140" y1="54" x2="200" y2="54" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar96)"/>
<rect x="204" y="34" width="70" height="40" rx="5" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="239" y="59" text-anchor="middle" font-weight="bold" fill="#1f8a70">Ctrl</text>
<text x="290" y="50" font-size="10">または</text>
<text x="290" y="66" font-size="10">無効にする</text>
<rect x="14" y="96" width="182" height="140" rx="6" fill="#ffffff" stroke="#1f8a70" stroke-width="2"/>
<text x="105" y="118" text-anchor="middle" font-size="12" font-weight="bold" fill="#1f8a70">Windows</text>
<text x="26" y="140" font-size="10">PowerToys</text>
<text x="26" y="154" font-size="10">「Keyboard Manager」</text>
<text x="26" y="176" font-size="10">・キーの再マップ</text>
<text x="26" y="192" font-size="10">・ショートカットの再マップ</text>
<text x="26" y="214" font-size="10" fill="#c07a10">PowerToysの起動中のみ有効</text>
<rect x="204" y="96" width="182" height="140" rx="6" fill="#ffffff" stroke="#2b2d2f" stroke-width="2"/>
<text x="295" y="118" text-anchor="middle" font-size="12" font-weight="bold">Mac</text>
<text x="216" y="140" font-size="10">システム設定 → キーボード</text>
<text x="216" y="154" font-size="10">→ キーボードショートカット</text>
<text x="216" y="168" font-size="10">→ 修飾キー</text>
<text x="216" y="190" font-size="10">・Caps Lock、Control、</text>
<text x="216" y="206" font-size="10">　Option、Commandなど</text>
<text x="216" y="224" font-size="10" fill="#5f6670">「デフォルトに戻す」あり</text>
<text x="200" y="262" text-anchor="middle" font-size="10" fill="#5f6670">会社のPCは、ツールのインストールや設定の変更が</text>
<text x="200" y="278" text-anchor="middle" font-size="10" fill="#5f6670">制限されていることがある</text>
</g>
</svg>
:::

## WindowsはPowerToysの「Keyboard Manager」

Microsoftの無料ツール「PowerToys」には、キーの割り当てを変える==「Keyboard Manager」==という機能があります。Microsoft Learnによると、次の2種類の設定ができます。

| 機能 | できること |
|---|---|
| キーの再マップ | あるキーを押したときに、別のキーとして動くようにする（例：Caps LockをCtrlにする） |
| ショートカットの再マップ | あるショートカットを、別のショートカットに置き換える。特定のアプリだけに適用することもできる |

:::memo PowerToysが起動している間だけ有効
Microsoft Learnによると、再マップを有効にするには、==PowerToysがバックグラウンドで起動していて、Keyboard Managerが有効になっている==必要があります。PowerToysを終了すると、キーは元の動きに戻ります。
:::

Microsoft Learnでは、次のような制限も案内されています。

:::warn Keyboard Managerの主な制限
- **パスワードの入力画面では効かない**：サインインの画面などでは、元のキーの動きになる
- **管理者として動いているアプリでは効かないことがある**：PowerToys自体を管理者として起動すると改善する場合がある
- **OSが予約しているキーは変えられない**：一部のショートカットは置き換えられない
- **キー入力の記録（マクロ）はできない**：一連の操作を記録して再生する機能はない
:::

パスワードの画面では元のキーの動きになるため、==パスワードに使う文字のキーは変えない==ほうが安心です。

## Macは「修飾キー」の設定

Macでは、標準の設定で==修飾キーの動作==を変えられます。Appleのサポートによると、手順は次のとおりです。

| 手順 | 操作（公式サポートより） |
|---|---|
| 1 | アップルメニュー →「システム設定」→ サイドバーの「キーボード」 |
| 2 | 「キーボードショートカット」→ サイドバーの「修飾キー」 |
| 3 | 変えたいキーのポップアップメニューで、押したときの動作を選ぶ（動作なしも選べる） |
| 4 | 元に戻すときは「デフォルトに戻す」 |

Appleのサポートでは、==Caps Lockの位置にControlキーがあるキーボードに慣れている人向けに、Caps LockをControlとして動かす==例が紹介されています。修飾キー以外の割り当ては、キーボードのメーカーのアプリで変えられる場合があります。

## Copilotキーのカスタマイズ（Windows 11）

最近のWindows 11のPCには、==Copilotキー==が付いているものがあります。Microsoftのサポートによると、設定の「キーボード」の項目から、このキーを押したときの動作を選べます。

:::point Copilotキーで選べる動作
Microsoftのサポートでは、選べる動作として「検索」やCopilot関連のアプリ、「カスタム」などが挙げられています。カスタムで別のアプリを起動させる場合は、==署名済みのMSIXパッケージのアプリ==である必要があると説明されています。選べる項目は、アカウントの設定やインストールされているアプリによって変わります。
:::

キーボードにCopilotキーがない場合は、この設定を変えても効果はありません。設定の場所は、Windowsのバージョンによって違うことがあります。

## 割り当てを変えるときの注意点

キーの割り当てを変えると便利になる一方、==ほかの人がPCを使うときや、別のPCを使うとき==に戸惑うことがあります。

:::check 割り当てを変える前の確認
- 会社のPCなら、ツールのインストールや設定の変更が認められているか
- 変えたキーを一覧にメモしておく（元に戻すとき、別のPCで同じ設定にするときに使う）
- パスワードに使う文字のキーは変えない
- 一度にたくさん変えず、1〜2個から試す
- 家族など、ほかの人も同じPCを使うか
:::

ショートカットキーそのものを覚えたい場合は[作業が速くなるショートカットキー](/articles/keyboard-shortcuts-productivity/)も参考にしてください。キーが反応しないときは、割り当てではなく故障や設定の問題かもしれません。確認の手順は[キーボードの一部のキーが反応しないとき](/articles/keyboard-keys-not-working/)で解説しています。

## よくある失敗

:::warn キーの割り当てで起こりがちなこと
- **割り当てを変えたことを忘れる**：キーが思った動きをせず、故障と勘違いする
- **PowerToysを終了して元の動きに戻る**：起動時にPowerToysが自動で起動する設定か確認する
- **よく使うキーを別の役割にしてしまう**：かえって作業が遅くなる
- **WindowsとMacで設定がばらばら**：両方使うなら、どちらかに合わせる
- **ツールを配布元が分からないサイトから入れる**：PowerToysはMicrosoftの公式の配布元から入れる
:::

## 買い足すならこの順番

:::writer
キーの割り当ては、OSの設定やPowerToysだけで変えられます。そのうえで、キーボードの側でも割り当てを変えたい人や、よく使う操作をキー1つで呼び出したい人は、専用アプリに対応したキーボードを検討してみてください。
:::

:::product 1|キーの割り当てを変えられるキーボード|キーボード キー割り当て ワイヤレス
**こんな人に**：OSの設定に加えて、キーボード側でも機能を割り当てたい人

- メーカーのアプリで、キーに好きな機能を割り当てられるものがある
- 複数のPCを切り替えて使えるものもある
- 配列（JIS・US）を選べる。違いは[JIS配列とUS配列の違い](/articles/jis-us-keyboard-layout/)を参考に

**選ぶときのチェック**：割り当てに使うアプリの対応OS、配列、接続方式
:::

:::product 2|左手用のショートカットキーパッド|左手デバイス ショートカット キーパッド
**こんな人に**：よく使うショートカットを、片手でまとめて呼び出したい人

- 小さなキーやダイヤルに、好きな操作を割り当てられる
- キーボードの割り当てを変えずに機能を増やせる
- 資料作りや画像編集など、同じ操作をくり返す作業で使いやすい

**選ぶときのチェック**：キーの数、割り当てアプリの対応OS、置き場所
:::

:::item ロジクール MX KEYS S|-|https://logitech.com/en-sa/shop/p/mx-keys-s
専用アプリで機能を割り当てられる、ワイヤレスキーボードの一例です。

- Smart Actions（複数の操作をまとめて実行する機能）に対応
- 接続：Bluetooth、Logi Bolt
- 最大3台の機器を切り替えて使える
:::

## よくある質問

### Q. 割り当てを変えたら元に戻せる？

PowerToysでは、Keyboard Managerの設定から割り当てを削除するか、機能をオフにすると元の動きに戻ります。Macでは「修飾キー」の画面の「デフォルトに戻す」で初期設定に戻せます。

### Q. 決まった文章を1つのキーで入力したい

PowerToysのKeyboard Managerには、キー入力を記録して再生する機能はありません。よく使う文章は、IMEのユーザー辞書などで登録するのが手軽です。方法は[よく使う文章をすばやく入力する方法](/articles/text-snippets-dictionary/)で解説しています。

### Q. Fnキーの割り当ても変えられる？

Fnキーは、キーボードの中で処理されていることが多く、OSやPowerToysでは変えられない場合があります。キーボードのメーカーのアプリや取扱説明書を確認しましょう。

## まとめ

:::summary この記事のポイント
1. WindowsはPowerToysのKeyboard Manager、Macは「修飾キー」の設定で割り当てを変えられる
2. PowerToysは起動中のみ有効で、パスワードの画面などでは効かない
3. 会社のPCではルールを確認し、変えたキーはメモしておく
:::

キーの割り当ては、1つ変えるだけでも押し間違いのストレスが減ります。まずは==いちばん押し間違えやすいキーを1つ選んで、無効にするか別の役割にしてみる==ことから始めましょう。

[[shop:キーボード キー割り当て ワイヤレス|キー割り当てができるキーボードを探す]]

## 参考情報

- Microsoft Learn「キーとショートカットを再割り当て PowerToys Keyboard Manager」：https://learn.microsoft.com/ja-jp/windows/powertoys/keyboard-manager
- Microsoft Learn「Run PowerToys in Administrator Mode on Windows」：https://learn.microsoft.com/windows/powertoys/administrator
- Apple サポート「Change the behavior of the modifier keys on Mac」：https://support.apple.com/guide/mac-help/mchlp1011/mac
- Microsoft サポート「Understand updates to the Copilot key on Windows devices」：https://support.microsoft.com/en-us/windows/understand-updates-to-the-copilot-key-on-windows-devices-e1411d5a-a0ab-49ec-8024-7e1ed268816b
- Microsoft サポート「スクリーン リーダーを使用して Windows で Copilot 設定を管理する」：https://support.microsoft.com/ja-jp/accessibility/windows/copilot/use-a-screen-reader-to-manage-copilot-settings-in-windows
- Logitech「MX KEYS S」：https://logitech.com/en-sa/shop/p/mx-keys-s
