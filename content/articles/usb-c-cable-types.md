---
title: USB-Cケーブルの選び方｜充電・データ・映像の対応の見分け方
date: 2026-12-07T06:35:00+09:00
category: productivity
description: 見た目が同じでも性能が違うUSB-Cケーブルの見分け方を整理。USB-IFの認証ロゴが示す電力（60W・240W）とデータ速度（20Gbps・40Gbps・80Gbps）、60Wを超える充電に必要な5A対応、USB 2.0のケーブルでは映像が出ない理由、用途別の選び方、手持ちのケーブルを整理するコツをまとめました。
tags: [USB-C, ケーブル, USB PD, USB4, 在宅ワーク]
---

:::reader
引き出しにUSB-Cケーブルが何本もあるけど、どれも見た目が同じ…。モニターにつないだら映らなかったり、充電が遅かったりして、どれが何に使えるのか分からない！
:::

:::writer
USB-Cは**端子の形の名前**なので、同じ形でも、ケーブルごとに流せる電力やデータの速さが違うんです。パッケージやロゴの見方を知っておくと、迷わず選べますよ。用途別に整理しますね！
:::

USB-Cケーブルは、スマホの充電からノートPCの給電、外付けSSD、モニターへの映像出力まで、1種類の端子でこなせます。ただし、==どの用途に使えるかはケーブルの性能で決まり==、見た目だけでは区別がつきません。

この記事では、==ケーブルの性能を示す表示の見方と、用途に合った選び方==をまとめます。モニターをケーブル1本でつなぐ方法は[USB-Cケーブル1本でつながるモニター](/articles/usb-c-monitor-one-cable/)で解説しています。

:::summary 忙しい人向け：この記事の結論
1. **USB-Cケーブルの性能は「電力（W）」と「データ速度（Gbps）」の2つで見る**。USB-IFの認証ロゴにも、この2つが表示される
2. **60Wを超える充電には5A対応（100W・240W）のケーブル、映像出力には5Gbps以上のケーブルが必要**
3. **USB 2.0（480Mbps）のケーブルは、充電はできても映像は出ない**。用途ごとにケーブルを分けて目印を付ける
:::

## USB-Cケーブルの性能は2つの軸で見る

USB規格の団体USB-IFは、認証を受けたUSB-C（両端がUSB-C）のケーブルに、==電力の対応（60Wまたは240W）を示すロゴ==を付けることを定めています。データ速度の速いケーブルでは、20Gbps・40Gbps・80Gbpsといった速度と電力を組み合わせたロゴも使われます。

:::figure USB-Cケーブルの性能の見方（電力×データ速度）
<svg viewBox="0 0 400 276" xmlns="http://www.w3.org/2000/svg">
<g font-size="11" fill="#2b2d2f">
<line x1="70" y1="200" x2="380" y2="200" stroke="#2b2d2f"/>
<line x1="70" y1="200" x2="70" y2="30" stroke="#2b2d2f"/>
<text x="225" y="232" text-anchor="middle" font-size="10">データ速度 →</text>
<text x="20" y="22" font-size="10">電力 ↑</text>
<text x="64" y="160" text-anchor="end" font-size="10">60W</text>
<text x="64" y="104" text-anchor="end" font-size="10">100W</text>
<text x="64" y="58" text-anchor="end" font-size="10">240W</text>
<text x="120" y="216" text-anchor="middle" font-size="10">480Mbps</text>
<text x="225" y="216" text-anchor="middle" font-size="10">5〜20Gbps</text>
<text x="330" y="216" text-anchor="middle" font-size="10">40〜80Gbps</text>
<rect x="78" y="62" width="86" height="130" rx="6" fill="#e6e8ea"/>
<text x="121" y="92" text-anchor="middle" font-size="10" font-weight="700">USB 2.0</text>
<text x="121" y="108" text-anchor="middle" font-size="10">充電・</text>
<text x="121" y="122" text-anchor="middle" font-size="10">キーボードなど</text>
<text x="121" y="138" text-anchor="middle" font-size="10" fill="#c07a10">映像は出ない</text>
<rect x="176" y="62" width="98" height="130" rx="6" fill="#eef7f4" stroke="#1f8a70"/>
<text x="225" y="92" text-anchor="middle" font-size="10" font-weight="700">USB 5〜20Gbps</text>
<text x="225" y="108" text-anchor="middle" font-size="10">SSD・ハブ</text>
<text x="225" y="122" text-anchor="middle" font-size="10">映像（機器が対応時）</text>
<rect x="284" y="40" width="94" height="152" rx="6" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="331" y="92" text-anchor="middle" font-size="10" font-weight="700">USB4 など</text>
<text x="331" y="108" text-anchor="middle" font-size="10">ドック・高解像度</text>
<text x="331" y="122" text-anchor="middle" font-size="10">の映像</text>
<line x1="70" y1="156" x2="380" y2="156" stroke="#c07a10" stroke-dasharray="4 3"/>
<text x="20" y="250" font-size="10" fill="#c07a10">破線より上（60W超）は5A対応のケーブルが必要</text>
<text x="20" y="266" font-size="10" fill="#5f6670">※模式図。組み合わせはケーブルごとに違うため表示を確認</text>
</g>
</svg>
:::

電力とデータ速度は別々の性能です。たとえば「100W対応」でもデータ速度はUSB 2.0（480Mbps）というケーブルもあり、==充電が速くても、映像やSSDの高速転送には向かない==ことがあります。

## 電力：60Wを超えるなら5A対応

USB PDの充電は、電圧と電流の組み合わせで電力が決まります。一般的なUSB-Cケーブルは3A（20Vで60W）までで、==60Wを超える充電には、5A（20Vで100W、48Vで240W）に対応したケーブル==が必要です。

| ケーブルの電力表示 | 向いている用途 |
|---|---|
| 60W（3A） | スマホ・タブレット、消費電力の小さいノートPC |
| 100W（5A） | 付属アダプターが65W〜100Wのノートの充電 |
| 240W（5A・USB PD EPR） | 100Wを超える高出力に対応した機器・充電器 |

ノートPCの付属アダプターのW数を確認し、==ケーブルの電力表示がそれ以上か==を見ておくと安心です。充電器そのものの選び方は[モバイルバッテリーの選び方と安全な使い方](/articles/mobile-battery-safe-use/)でも触れています。

## データと映像：5Gbps以上かを確認

エレコムは製品の注意書きで、==USB-Cで映像を出力するには、5Gbps（USB 3.0相当）以上のUSB-Cケーブル、またはHDMIなどへの映像変換ケーブルが必要==と説明しています。USB 2.0（480Mbps）のケーブルでは、映像は出ません。

:::check 用途別の目安
- **スマホの充電・キーボードやマウスの接続**：USB 2.0のケーブルで十分なことが多い
- **外付けSSDの高速転送**：SSDの速度に合わせて10Gbps以上など
- **モニターへの映像出力**：5Gbps以上で映像（DisplayPort Alt Mode）に対応したもの。PCとモニターも対応している必要がある
- **ドッキングステーション・高解像度のモニター**：40Gbps以上（USB4・Thunderbolt）を目安に、機器の説明書で確認する
:::

速いケーブルほど、短い製品が多い傾向があります。机の上で使う長さを測り、==必要以上に長いケーブルを選ばない==ようにしましょう。

:::item エレコム USB4ケーブル USB4-CCPE10NBK|-|https://www.elecom.co.jp/products/USB4-CCPE10NBK.html
データ・電力・映像のすべてに対応しやすい、USB4の認証ケーブルの一例です。

- 長さ：1.0m
- データ速度：最大40Gbps（理論値）
- 電力：最大240W

仕様はメーカー公式の製品ページの記載です。映像出力には、接続するすべての機器がDisplayPort Alt Modeに対応している必要があるとされています。
:::

## 手持ちのケーブルを整理するコツ

:::point ケーブル整理のコツ
- **機器に付属していたケーブルは、その機器の近くに置く**：対応が確かなことが多い
- **パッケージやケーブル本体のロゴ・表示（W数・Gbps）を確認する**
- **用途ごとに、ケーブルの両端に色付きのタグやマスキングテープで目印を付ける**（例：映像用・充電用）
- **表示が分からないケーブルは、充電やキーボード用に回す**
- **被覆が破れたり、端子がぐらついたりするケーブルは使わない**
:::

机の上のケーブルのまとめ方は[デスク周りの配線整理](/articles/cable-management/)、ハブやドックの選び方は[USB-Cハブとドッキングステーションの違いと選び方](/articles/usb-c-hub-docking-station/)で紹介しています。

## よくある失敗

:::warn やりがちなこと
- **スマホに付属していたUSB 2.0のケーブルで、モニターにつなごうとする**
- **60Wのケーブルで100Wのノートを充電し、充電が遅い・充電されない**
- **長いケーブルを選び、速度や映像の対応が下がる**
- **表示のないケーブルを何本も持ち、どれが何用か分からなくなる**
- **傷んだケーブルを使い続ける**：発熱などのトラブルにつながるおそれがある
:::

## 買い足すならこの順番

:::writer
特定ブランドの順位ではなく、タイプごとに紹介します。順位は「在宅ワークで困りやすい用途をカバーできる広さ」です。
:::

:::product 1|映像・データ・100W以上に対応したUSB-Cケーブル（1m前後）|USB-Cケーブル 映像出力 100W 認証
**こんな人に**：ノートPCとモニターを1本でつなぎたい人

- 映像・データ・給電をまとめて任せやすい
- 机の上で使いやすい長さ
- 認証ロゴ付きの製品なら性能を確認しやすい

**選ぶときのチェック**：データ速度（Gbps）、電力（W）、長さ、映像出力の対応
:::

:::product 2|充電用のUSB-Cケーブル（100W・5A対応）|USB-Cケーブル 100W 5A
**こんな人に**：ノートPCやスマホの充電用に、長めのケーブルがほしい人

- 60Wを超えるノートPCの充電にも使える
- 長さの選択肢が多い
- 映像が不要なら、手頃な製品も多い

**選ぶときのチェック**：電力（W）、長さ、データ速度の表示
:::

:::product 3|ケーブル用のタグ・クリップ|ケーブルタグ 識別 クリップ
**こんな人に**：手持ちのケーブルを用途ごとに見分けたい人

- 色や文字で用途が分かる
- 机の裏の配線もまとめやすい
- 付け外しできるタイプもある

**選ぶときのチェック**：ケーブルの太さに合うか、色の数
:::

## よくある質問

### Q. 「Thunderbolt」と書かれたケーブルはUSB-Cとして使える？

ThunderboltのケーブルもUSB-Cの端子を使っていて、多くの場合USB-Cの機器にも使えます。ただし機器の組み合わせによっては使えない機能もあるため、説明書で確認しましょう。

### Q. ロゴのないケーブルは使っても大丈夫？

認証ロゴがないからといって使えないわけではありませんが、性能が分かりにくくなります。製品ページやパッケージに、W数やGbpsの記載があるかを確認しましょう。

### Q. USB-CとLightningや他の端子をつなぐケーブルは？

片側がUSB-C以外のケーブルは、対応する速度や電力がさらにさまざまです。つなぐ機器の説明書で、推奨されるケーブルを確認しましょう。

## まとめ

:::summary USB-Cケーブル選びのポイント
- 性能は「電力（W）」と「データ速度（Gbps）」の2つで見る
- 60Wを超える充電には5A対応（100W・240W）のケーブル
- 映像出力には5Gbps以上の映像対応ケーブル。USB 2.0では映らない
- 用途ごとに目印を付け、表示の分からないケーブルは充電用に回す
:::

まずは、引き出しのUSB-Cケーブルのパッケージや本体の表示を確認し、映像用・充電用に分けて目印を付けてみてください。次に「映らない」と困ったとき、すぐに正しい1本を選べます。

[[shop:USB-Cケーブル 映像出力 100W 認証|USB-Cケーブル]]

## 参考情報

- USB-IF「USB Type-C Cable Power Rating Logos」発表：https://www.sttinfo.fi/tiedote/69920438/usb-if-announces-new-certified-usb-type-c-cable-power-rating-logos?publisherId=58763726
- USB-IF「Trademark License Agreement - Licensed Mark Requirements（PDF）」：https://usb.org/sites/default/files/trademark_license_agreement_licensed_mark_requirements_jan26_final_1.pdf
- エレコム「USB4ケーブル（認証品）USB4-CCPE10NBK」：https://www.elecom.co.jp/products/USB4-CCPE10NBK.html
- エレコム 製品仕様書（映像出力の注意書き・PDF）：https://www.elecom.co.jp/photo/ps1/MPA-ACTPSS10WH_s1.pdf
