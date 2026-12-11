---
title: ノートPCで2画面出力できない原因｜MSTとDisplayLinkの違い
date: 2026-12-11T18:32:00+09:00
category: monitor
description: ノートPCに外部モニターを2台つないだのに同じ画面しか映らない、1台しか映らない人向けに、原因と対処法を整理。PC側の最大台数、映像に対応したUSB-Cポートか、MSTハブとデイジーチェーンの仕組み、MacでMSTが使えない理由、DisplayLinkアダプターの特徴と注意点をまとめました。
tags: [デュアルモニター, MST, DisplayLink, ノートPC, 在宅ワーク]
---

:::reader
ノートPCにハブをつないでモニターを2台つないだのに、2台とも同じ画面…。1台しか映らないこともあるし、何が悪いの？
:::

:::writer
2画面にならない原因は、**PCが出せる画面の数、ポートの対応、ハブの方式**のどこかにあることが多いです。とくにMacでは、ハブの方式によって同じ画面しか映らないことがあります。原因を順番に整理しますね！
:::

ノートPCで外部モニターを2台使おうとすると、「2台目が映らない」「2台とも同じ画面になる」といったトラブルがよく起こります。原因は、ケーブルやモニターではなく、==PCとハブの組み合わせ==にあることが少なくありません。

この記事では、==2画面出力できない原因の切り分け方==と、MST・DisplayLinkという2つの方式の違いをまとめます。2画面の配置や使い方は[デュアルモニターの配置と設定](/articles/dual-monitor-setup/)で解説しています。

:::summary 忙しい人向け：この記事の結論
1. **まずPCが外部モニターを何台まで出せるかを確認**する。ハブを使っても、PCの最大台数は増えない
2. **WindowsはMST対応ハブやデイジーチェーンで2台に分けられる**。MacはMSTに対応していないため、MSTハブでは同じ画面の複製になる
3. **台数が足りないときはDisplayLink対応のアダプターやドック**で増やせる。ドライバーのインストールが必要で、動画やゲームには向かない
:::

## 2画面にならない主な原因

まずは、次の表で自分の症状に近いものを探してみましょう。

| 症状 | 考えられる原因 | 確認すること |
|---|---|---|
| 2台目がまったく映らない | PCが出せる外部画面の数が1台まで | PCの仕様の「外部ディスプレイの台数」 |
| 2台目がまったく映らない | つないだUSB-Cポートが映像出力に非対応 | ポート横のマーク、PCの仕様 |
| 2台とも同じ画面になる | Macで、MST方式のハブを使っている | ハブの方式（MST／DisplayLinkなど） |
| 2台とも同じ画面になる | OSの表示設定が「複製」になっている | Windowsは「Windowsキー＋P」で「拡張」を選ぶ |
| デイジーチェーンで2台目が映らない | モニター側でMST（DP 1.2）が無効 | モニターのメニューの設定 |

==「1台しか映らない」ならPCやポートの上限、「同じ画面になる」ならハブの方式や設定==を疑うのが切り分けの基本です。

## 原因1：PCが出せる外部画面の数

ノートPCには、同時に出せる外部モニターの台数に上限があります。Appleのサポート情報では、M3チップ搭載のMacBook Proは==蓋を閉じた状態で最大2台==の外部ディスプレイに対応するとされています。

同じAppleのサポート情報では、==ハブやデイジーチェーンを使っても、接続できるディスプレイの最大数は増えない==とも説明されています。Macはモデルによって外部ディスプレイが1台までのものもあります。Windowsも含め、==まずPCの仕様で上限を確認してからハブやドックを選ぶ==と失敗しにくくなります。

## 原因2：USB-Cポートが映像に対応していない

USB-Cポートは、形が同じでも映像を出せるものと出せないものがあります。映像を出すには、ポートがDisplayPort Alternate Mode（DP Alt Mode）やThunderboltに対応している必要があります。

ポートの横にあるマーク（DisplayPortのマークや稲妻のマーク）や、PCの仕様表で確認しましょう。ケーブルの違いは[USB-Cケーブルの選び方](/articles/usb-c-cable-types/)で詳しく解説しています。

## MST・デイジーチェーン・DisplayLinkの違い

1つのポートから2台以上のモニターに映像を出す方法には、主に3つあります。

:::figure 1つのポートから2台に出力する3つの方式
<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar86" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto"><path d="M0 0L10 5L0 10z" fill="#2b2d2f"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<text x="10" y="20" font-weight="bold">① MSTハブ</text>
<rect x="10" y="30" width="56" height="34" rx="4" fill="#e6e8ea"/><text x="38" y="51" text-anchor="middle" font-size="10">PC</text>
<line x1="66" y1="47" x2="112" y2="47" stroke="#2b2d2f" stroke-width="1.5" marker-end="url(#ar86)"/>
<rect x="116" y="32" width="60" height="30" rx="4" fill="#b9bfc4"/><text x="146" y="51" text-anchor="middle" font-size="10">MSTハブ</text>
<line x1="176" y1="40" x2="222" y2="34" stroke="#2b2d2f" stroke-width="1.5" marker-end="url(#ar86)"/>
<line x1="176" y1="54" x2="222" y2="60" stroke="#2b2d2f" stroke-width="1.5" marker-end="url(#ar86)"/>
<rect x="226" y="24" width="44" height="20" fill="#eef7f4" stroke="#1f8a70"/>
<rect x="226" y="52" width="44" height="20" fill="#eef7f4" stroke="#1f8a70"/>
<text x="280" y="42" font-size="10" fill="#1f8a70">Windows：拡張OK</text>
<text x="280" y="66" font-size="10" fill="#c07a10">Mac：複製になる</text>
<text x="10" y="112" font-weight="bold">② デイジーチェーン</text>
<rect x="10" y="122" width="56" height="34" rx="4" fill="#e6e8ea"/><text x="38" y="143" text-anchor="middle" font-size="10">PC</text>
<line x1="66" y1="139" x2="112" y2="139" stroke="#2b2d2f" stroke-width="1.5" marker-end="url(#ar86)"/>
<rect x="116" y="126" width="56" height="26" fill="#eef7f4" stroke="#1f8a70"/><text x="144" y="143" text-anchor="middle" font-size="10">モニター1</text>
<line x1="172" y1="139" x2="214" y2="139" stroke="#2b2d2f" stroke-width="1.5" marker-end="url(#ar86)"/>
<rect x="218" y="126" width="56" height="26" fill="#eef7f4" stroke="#1f8a70"/><text x="246" y="143" text-anchor="middle" font-size="10">モニター2</text>
<text x="280" y="135" font-size="10">DP出力付きモニター</text>
<text x="280" y="149" font-size="10">同士をつなぐ（MST）</text>
<text x="10" y="204" font-weight="bold">③ DisplayLink</text>
<rect x="10" y="214" width="56" height="34" rx="4" fill="#e6e8ea"/><text x="38" y="230" text-anchor="middle" font-size="10">PC</text><text x="38" y="243" text-anchor="middle" font-size="10">＋ドライバー</text>
<line x1="66" y1="231" x2="112" y2="231" stroke="#2b2d2f" stroke-width="1.5" marker-end="url(#ar86)"/>
<text x="89" y="224" text-anchor="middle" font-size="10">USB</text>
<rect x="112" y="216" width="68" height="30" rx="4" fill="#b9bfc4"/><text x="146" y="230" text-anchor="middle" font-size="10">DisplayLink</text><text x="146" y="242" text-anchor="middle" font-size="10">アダプター</text>
<line x1="176" y1="231" x2="222" y2="231" stroke="#2b2d2f" stroke-width="1.5" marker-end="url(#ar86)"/>
<rect x="226" y="221" width="44" height="20" fill="#eef7f4" stroke="#1f8a70"/>
<text x="280" y="228" font-size="10" fill="#1f8a70">Windows・Mac</text>
<text x="280" y="242" font-size="10" fill="#1f8a70">どちらも拡張OK</text>
<text x="10" y="288" font-size="10" fill="#5f6670">※PC側の最大台数や、各製品の対応OSの範囲内で動作する</text>
</g>
</svg>
:::

| 方式 | 仕組み | Windows | Mac | 注意点 |
|---|---|---|---|---|
| MSTハブ | DisplayPortの信号を複数のモニターに分ける | 拡張表示できる | 複製になる | PCがDisplayPort 1.2以降のMSTに対応している必要がある |
| デイジーチェーン | DP出力付きのモニターを数珠つなぎにする | 拡張表示できる | 使えない | モニター側でMSTを有効にする設定が必要 |
| DisplayLink | USB経由で映像を送り、アダプター側で表示する | 拡張表示できる | 拡張表示できる | ドライバーが必要。動画やゲームには向かない |

### MST（マルチストリーム・トランスポート）

MSTは、DisplayPort 1.2で加わった仕組みで、1本のDisplayPort接続で複数のモニターに別々の映像を送れます。Dellのモニターのユーザーガイドでは、グラフィックスとモニターの性能によって、==MSTで最大4台まで構成できる==と説明されています。

ただし、Plugableのサポート情報では、==MSTはmacOSでは使えない==とされています。MacでMSTハブを使うと、つないだモニターに同じ画面が複製されて表示されます。

:::warn デイジーチェーンは設定が必要
Dellのモニターのユーザーガイドでは、デイジーチェーンを使う場合、PCにつなぐ側のモニターの設定を「DP 1.2」にしてMSTを有効にする必要があると説明されています。初期設定のままだと、2台目が映らないことがあります。
:::

### DisplayLink

DisplayLinkは、Synapticsの技術で、USB経由で映像のデータを送り、アダプターやドックに内蔵されたチップで表示する方式です。PCに専用のドライバー（Macでは「DisplayLink Manager」）をインストールして使います。

==PC側の映像出力の上限とは別に画面を増やせる==のが大きなメリットです。一方で、PCの処理能力を使って映像を送るため、動画の再生やゲームのように動きの多い用途には向いていません。

## 自分に合う方法の選び方

| こんな人 | おすすめの方法 |
|---|---|
| Windowsで、PCが2台以上の外部出力に対応 | MST対応ハブ、またはデイジーチェーン対応モニター |
| Macで、PCが2台以上の外部出力に対応 | ポートを分けて1台ずつ直接つなぐ、または対応するThunderboltドック |
| Macで、PCが外部1台まで | 2台目以降はDisplayLinkのアダプターやドック |
| 動画編集やゲームをする | DisplayLinkではなく、PCの映像出力に直接つなぐ |

ハブとドックの違いは[USB-Cハブとドッキングステーションの違いと選び方](/articles/usb-c-hub-docking-station/)で詳しく解説しています。

## 買い足すならこの順番

:::writer
まずは「PCの上限内で足りるか」を確認しましょう。足りるなら、OSに合った方式のハブを選べば十分です。上限を超えるときだけ、DisplayLinkを検討するのがおすすめです。
:::

:::product 1|DisplayLink対応のディスプレイアダプター・ドック|DisplayLink ドッキングステーション デュアル
**こんな人に**：PCの外部出力の上限を超えてモニターを増やしたい人

- USB経由で画面を増やせるので、外部1台までのPCでも2台以上に出せる
- WindowsとMacの両方で拡張表示に対応する製品が多い
- 専用ドライバーのインストールが必要

**選ぶときのチェック**：対応OSとバージョン、出力できる解像度、ドライバーの提供状況
:::

:::item Plugable USB 2.0 ディスプレイアダプター UGA-165|-|https://www.plugable.com/products/uga-165
DisplayLinkのチップを使ったディスプレイアダプターの一例です。

- DisplayLink DL-165チップ搭載。最大1920×1080で表示（メーカー公式サイトより）
- Windowsは最大6台、macOSは最大4台まで、アダプターを追加して画面を増やせる
- HDCP非対応で、著作権保護された映像の再生やゲームには推奨されていない
:::

:::product 2|MST対応のUSB-Cハブ（Windows向け）|MST ハブ USB-C デュアル HDMI
**こんな人に**：Windowsのノートで、1つのポートから2台に出したい人

- 1本のUSB-Cから2台のモニターに別々の画面を出せる
- ドライバーのインストールが不要なものが多い

**選ぶときのチェック**：PCがMSTに対応しているか、Macでは複製表示になる点
:::

:::product 3|デイジーチェーン対応モニター|モニター デイジーチェーン DisplayPort出力
**こんな人に**：Windowsで、配線をすっきりさせたい人

- モニター同士をつなぐので、PCからのケーブルは1本で済む
- DisplayPortの出力端子が付いたモニターが必要

**選ぶときのチェック**：DisplayPort出力（またはUSB-C出力）の有無、MSTの対応
:::

## よくある質問

### Q. Thunderboltドックなら、Macでも2台に出せる？

PC側が2台以上の外部ディスプレイに対応していれば、Thunderboltドックを使って2台に出せる場合があります。ただし、Appleのサポート情報にあるとおり、ドックを使っても最大台数は増えません。ドックの対応機種も確認しましょう。

### Q. DisplayLinkで映像がカクつくのはなぜ？

DisplayLinkは、PCの処理能力を使って映像を圧縮し、USBで送る方式です。動きの多い映像ではPCへの負担が大きくなり、なめらかに表示されないことがあります。文書作成やブラウザなどの作業向けと考えましょう。

### Q. ノートPCを閉じると2台に出せる？

Macの一部のモデルは、本体の画面を閉じた状態で2台目の外部ディスプレイに対応しています。閉じて使うときの設定は[ノートPCを閉じて外部モニターで使う方法](/articles/laptop-clamshell-mode/)を参考にしてください。

## まとめ

:::summary この記事のポイント
1. **最初にPCの外部ディスプレイの最大台数を確認**する。ハブやドックでは上限は増えない
2. **WindowsはMSTハブやデイジーチェーンで2台に分けられる**。MacはMST非対応で、MSTハブでは複製になる
3. **上限を超えるならDisplayLink**。ドライバーが必要で、動画やゲームには向かない
:::

2画面にならないときは、ケーブルやモニターを買い替える前に、PCの上限とハブの方式を確認するのが近道です。自分のPCとOSに合った方法を選んでください。

[[shop:DisplayLink アダプター HDMI|DisplayLinkアダプター]]

## 参考情報

- Apple サポート「M3チップ搭載MacBook Proに接続できるディスプレイの台数」：https://support.apple.com/ja-jp/149477
- Dell サポート「How to Daisy Chain Multiple Monitors Using DisplayPort Multi-Stream Transport (MST)」：https://www.dell.com/support/kbdoc/ro-ro/000128707/how-to-daisy-chain-multiple-monitors-using-displayport-multi-stream-transport-mst
- Dell「U2715H ユーザーズガイド」：https://dl.dell.com/manuals/all-products/esuprt_display_projector/esuprt_display/dell-u2715h_user's%20guide3_ja-jp.pdf
- Plugable ナレッジベース「DisplayPort Multi-Stream Transport (DP MST) Explained」：https://kb.plugable.com/docking-stations-and-video/mst-explained
- Synaptics「DisplayLink macOS Software」：https://www.synaptics.com/products/displaylink-graphics/downloads/macos
- Plugable 公式サイト「UGA-165」：https://www.plugable.com/products/uga-165
