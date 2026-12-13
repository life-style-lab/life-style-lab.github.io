---
title: ウィンドウを並べて作業効率を上げる｜画面分割（スナップ）の使い方
date: 2026-12-14T00:32:00+09:00
category: productivity
description: 資料を見ながら書く、会議しながらメモを取るなど、複数のウィンドウを並べて作業したい人向けに、画面分割の方法を整理。Windows 11のスナップレイアウトとショートカット、Macのウインドウのタイル表示、PowerToysのFancyZonesで自分好みの配置を作る方法、画面サイズ・解像度ごとの分け方の目安をまとめました。
tags: [スナップ, 画面分割, ウィンドウ, モニター, 在宅ワーク]
---

:::reader
資料を見ながら報告書を書くとき、ウィンドウを切り替えてばかり…。マウスでウィンドウの大きさを調整するのも面倒で、もっと楽に並べられないかな？
:::

:::writer
WindowsにもMacにも、**ウィンドウを画面の半分や4分の1にピタッと並べる機能**があります。キーボードやマウスの簡単な操作で使えるので、方法と画面サイズごとの分け方の目安を整理しますね！
:::

在宅ワークでは、ノートPCの画面ひとつで作業することも多く、ウィンドウの切り替えが増えがちです。==2つのウィンドウを左右に並べるだけでも、見比べたり書き写したりする作業がぐっと楽に==なります。

この記事では、==Windows・Macの画面分割の方法と、画面サイズに合った分け方==をまとめます。モニターを2台使う方法は[デュアルモニターの配置と設定](/articles/dual-monitor-setup/)で解説しています。

:::summary 忙しい人向け：この記事の結論
1. **Windows 11は「スナップ」で、ウィンドウを画面の半分や4分の1に並べられる**。最大化ボタンにマウスを合わせると配置の候補が出る
2. **Macは、ウインドウを画面の端にドラッグすると半分や4分の1に並ぶ**（macOS Sequoia以降）
3. **自分好みの配置にしたいなら、WindowsはPowerToysのFancyZones**。27インチ以上の画面なら3分割も使いやすい
:::

## Windows 11のスナップの使い方

Microsoftのサポート情報によると、Windowsの「スナップ」は、ウィンドウを画面の端や角に合わせて並べる機能です。主な使い方は次の3つです。

| 方法 | 操作 | できること |
|---|---|---|
| ドラッグ | ウィンドウのタイトルバーを画面の端や角までドラッグする | 半分・4分の1に並べる |
| スナップレイアウト | 最大化ボタンにマウスを合わせる | 2分割・3分割・4分割などの配置候補から選ぶ |
| キーボード | Windowsキー＋←／→ | 左右の半分に並べる |

スナップレイアウトは、==最大化ボタンにマウスを合わせると、画面の分け方の候補が表示==されます。置きたい場所をクリックすると、そのウィンドウが配置され、残りの枠に入れるウィンドウを候補から選べます。キーボードの「Windowsキー＋Z」でも同じ候補を表示できると紹介されています。

:::figure 画面分割の例と、画面サイズごとの目安
<svg viewBox="0 0 400 290" xmlns="http://www.w3.org/2000/svg">
<g font-size="11" fill="#2b2d2f">
<text x="20" y="22" font-weight="bold">分け方の例</text>
<rect x="20" y="32" width="110" height="66" fill="#ffffff" stroke="#2b2d2f" stroke-width="2"/>
<rect x="22" y="34" width="52" height="62" fill="#eef7f4"/>
<rect x="76" y="34" width="52" height="62" fill="#e6e8ea"/>
<text x="75" y="114" text-anchor="middle" font-size="10">2分割（左右）</text>
<rect x="145" y="32" width="110" height="66" fill="#ffffff" stroke="#2b2d2f" stroke-width="2"/>
<rect x="147" y="34" width="34" height="62" fill="#eef7f4"/>
<rect x="183" y="34" width="34" height="62" fill="#e6e8ea"/>
<rect x="219" y="34" width="34" height="62" fill="#eef7f4"/>
<text x="200" y="114" text-anchor="middle" font-size="10">3分割（縦長）</text>
<rect x="270" y="32" width="110" height="66" fill="#ffffff" stroke="#2b2d2f" stroke-width="2"/>
<rect x="272" y="34" width="52" height="30" fill="#eef7f4"/>
<rect x="326" y="34" width="52" height="30" fill="#e6e8ea"/>
<rect x="272" y="66" width="52" height="30" fill="#e6e8ea"/>
<rect x="326" y="66" width="52" height="30" fill="#eef7f4"/>
<text x="325" y="114" text-anchor="middle" font-size="10">4分割</text>
<text x="20" y="150" font-weight="bold">画面サイズ・解像度ごとの目安</text>
<text x="20" y="172" font-size="10">・ノートPC（13〜14インチ、フルHD前後）：2分割まで</text>
<text x="20" y="192" font-size="10">・24インチ（フルHD 1920×1080）：2分割が基本</text>
<text x="20" y="212" font-size="10">・27インチ（WQHD 2560×1440）：2分割にゆとり、3分割も可</text>
<text x="20" y="232" font-size="10">・34インチ前後のウルトラワイド（3440×1440）：3分割が使いやすい</text>
<text x="20" y="270" font-size="10" fill="#5f6670">※目安。文字の大きさ（拡大率）や使うアプリによって変わる</text>
</g>
</svg>
:::

## Macのウインドウのタイル表示

macOS Sequoiaでは、==ウインドウを画面の端にドラッグすると、半分や4分の1の大きさにそろえて並べられる==ようになりました。画面の端に近づけると白い枠が表示され、そこで離すと配置されます。

ドラッグ中にOptionキーを押すと、画面の端まで動かさなくても枠が表示されると紹介されています。端まで動かしすぎると隣のデスクトップ（スペース）に移ってしまうことがあるので、この方法が便利です。

:::memo フルスクリーンの「Split View」とは別の機能
Macには以前から、フルスクリーン表示で2つのアプリを並べる「Split View」があります。タイル表示は、通常のウインドウのまま並べられる機能です。
:::

## 自分好みの配置を作る：PowerToysのFancyZones

Windowsの標準のスナップでは物足りない場合は、Microsoftの無料ツール「PowerToys」に含まれる「FancyZones」が便利です。Microsoft Learnによると、FancyZonesでは==ウィンドウを置く枠（ゾーン）を自由に作り、ドラッグでその枠に合わせて配置==できます。

- **Shiftキーを押しながらドラッグ**すると、ゾーンが表示される（初期設定）
- **レイアウトエディター**で、3分割や左右非対称など好きな配置を作れる
- 会社のPCでは、ツールのインストールが認められているかを確認する

## 画面サイズに合った分け方

ウィンドウを並べると、1つあたりの表示が小さくなります。==画面のサイズと解像度に合わせて、分ける数を決める==と使いやすくなります。

| 画面 | おすすめの分け方 | 使い方の例 |
|---|---|---|
| ノートPC（13〜14インチ） | 2分割まで | 資料とメモ、ブラウザとチャット |
| 24インチ（フルHD） | 2分割 | 資料と作成中の文書 |
| 27インチ（WQHD） | 2分割〜3分割 | 文書・資料・チャット |
| ウルトラワイド（34インチ前後） | 3分割 | 中央にメイン、左右に資料とチャット |

画面の大きさと解像度の選び方は[在宅ワーク用モニターのサイズと解像度の選び方](/articles/monitor-size-resolution-guide/)、ウルトラワイドモニターについては[ウルトラワイドモニターは仕事に向いている？](/articles/ultrawide-monitor-guide/)で解説しています。

:::point Web会議中の並べ方
Web会議の画面を左、メモや資料を右に並べると、相手の顔を見ながらメモを取れます。画面共有するときは、共有するウィンドウだけを選ぶと、ほかのウィンドウが映りません。
:::

:::warn よくある失敗
- **分けすぎて文字が小さくなる**：ノートPCで4分割すると読みにくい。画面サイズに合わせる
- **画面共有で隣のウィンドウが映る**：画面全体ではなく、ウィンドウ単位で共有する
- **ショートカットが効かない**：Windowsの設定でスナップがオフになっていないか確認する
:::

## 買い足すならこの順番

:::writer
ノートPCの画面だけで並べるのが窮屈なら、外部モニターを足すのが一番の近道です。2分割をゆったり使うなら27インチ、3分割まで使うならウルトラワイドが選択肢になります。
:::

:::product 1|27インチ・WQHDのモニター|モニター 27インチ WQHD USB-C
**こんな人に**：2つのウィンドウをゆったり並べたい人

- 2分割しても1つあたりの表示に余裕がある
- USB-C対応なら、ノートPCとケーブル1本でつなげる製品もある

**選ぶときのチェック**：解像度、接続端子、高さ調整
:::

:::item EIZO FlexScan EV2781|-|https://www.eizo.co.jp/products/lcd/ev2781/
27インチ×WQHDで、USB Type-C給電に対応したモニターの一例です。

- 画面サイズ27.0型、推奨解像度2560×1440（メーカー公式サイトより）
- 入力端子：USB Type-C（DisplayPort Alt Mode、最大70W給電）、DisplayPort、HDMI
- 高さ調整幅176.6mm
:::

:::product 2|ウルトラワイドモニター（34インチ前後）|ウルトラワイドモニター 34インチ
**こんな人に**：3つのウィンドウを並べて作業したい人

- 横に長い画面で、3分割しても使いやすい
- 2台のモニターを並べるより、画面の境目がない

**選ぶときのチェック**：解像度、曲面か平面か、机の奥行き
:::

:::item デル 34インチ 曲面 USB-Cハブ モニター P3424WE|-|https://www.delltechnologies.com/asset/ja-jp/products/electronics-and-accessories/technical-support/dell-34-curved-monitor-p3424we-datasheet.pdf
34インチの曲面ウルトラワイドモニターの一例です。

- 解像度3440×1440、IPSパネル、60Hz（メーカー公式資料より）
- USB-C（USB 3.2 Gen 1）で最大90Wの給電
:::

## よくある質問

### Q. スナップのショートカットが効かない

Windowsの「設定」→「システム」→「マルチタスク」で、ウィンドウのスナップがオンになっているか確認しましょう。アプリによっては、ウィンドウの最小サイズが決まっていて、きれいに並ばないこともあります。

### Q. 2台のモニターでもスナップは使える？

使えます。それぞれのモニターの中で、半分や4分の1に並べられます。Windowsキー＋←／→を続けて押すと、隣のモニターにウィンドウを移動できます。

### Q. Macの古いバージョンでは使えない？

タイル表示はmacOS Sequoiaで加わった機能です。古いバージョンでは、フルスクリーンのSplit Viewや、ウインドウの大きさを手動で調整する方法を使いましょう。

## まとめ

:::summary この記事のポイント
1. **Windows 11はスナップ、Macはタイル表示**で、ウィンドウを半分や4分の1に並べられる
2. **自分好みの配置はPowerToysのFancyZones**で作れる
3. **画面サイズに合わせて分ける数を決める**。ノートPCは2分割、ウルトラワイドなら3分割が目安
:::

ウィンドウを並べる操作は、一度覚えると毎日の作業で何度も使えます。まずは今日、資料と作業中の文書を左右に並べるところから試してみてください。

[[shop:モニター 27インチ WQHD USB-C|27インチモニター]]

## 参考情報

- Microsoft サポート「Windows をスナップする」：https://support.microsoft.com/ja-JP/Windows/Experience/snap-your-windows
- Microsoft Learn「FancyZones utility」：https://learn.microsoft.com/windows/powertoys/fancyzones
- PC Watch「macOS Sequoia のウインドウのタイル表示」：https://pc.watch.impress.co.jp/docs/column/macinfo/1634818.html
- EIZO 公式サイト「FlexScan EV2781」：https://www.eizo.co.jp/products/lcd/ev2781/
- デル「P3424WE データシート」：https://www.delltechnologies.com/asset/ja-jp/products/electronics-and-accessories/technical-support/dell-34-curved-monitor-p3424we-datasheet.pdf
