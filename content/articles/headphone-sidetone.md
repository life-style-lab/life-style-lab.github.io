---
title: サイドトーンとは｜ヘッドセットで自分の声を聞いて話しやすく
date: 2026-12-22T18:32:00+09:00
category: audio
description: ヘッドセットをつけると自分の声がこもって、つい大声になっていませんか。マイクで拾った自分の声をヘッドセットに返す「サイドトーン」の仕組み、使うと話しやすくなる理由、ロジクールやJabraのアプリでの調整方法、音量の決め方、よくある失敗をまとめました。
tags: [サイドトーン, ヘッドセット, Web会議, マイク, 在宅ワーク]
---

:::reader
密閉型のヘッドセットで会議をすると、自分の声がこもって聞こえて、気づくと大きな声で話しているみたいなんです。家族にも「声が大きい」と言われて…。
:::

:::writer
それは**サイドトーン**で改善できるかもしれません。マイクで拾った自分の声を、ヘッドセットにも少し返してくれる機能です。仕組みと設定のしかたを見ていきましょう！
:::

耳をふさぐタイプのヘッドセットやイヤホンをつけると、自分の声が聞き取りにくくなり、==必要以上に大きな声で話してしまう==ことがあります。そこで役立つのが「サイドトーン」です。

この記事では、==サイドトーンの仕組みと、ヘッドセットのアプリで調整する方法==を、JabraやPoly、ロジクールの公式情報をもとに解説します。

:::summary 忙しい人向け：この記事の結論
1. **サイドトーンは、マイクで拾った自分の声をヘッドセットに返す機能**。耳がふさがれていても自分の声が聞こえる
2. **耳をふさぐと声が大きくなりやすい**。サイドトーンで自分の声が聞こえると、普段の声の大きさで話しやすい
3. **設定はメーカーのアプリ（Logi Tune、Jabra Directなど）で**。少しずつ上げて、自然に聞こえる量にする
:::

## サイドトーンとは

Jabraは、サイドトーンを==話しているときにヘッドセットから聞こえる、自分の声のフィードバック==と説明しています。マイクで拾った声を、スピーカーにも少しだけ流す仕組みです。

耳をふさいだ状態でも、==自分が話している感覚を自然にする==ための機能と考えると分かりやすいでしょう。

:::figure サイドトーンの仕組みと効果
<svg viewBox="0 0 400 290" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar86" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<circle cx="80" cy="90" r="36" fill="#e6e8ea" stroke="#5f6670"/>
<path d="M40,80 A42,42 0 0 1 120,80" fill="none" stroke="#2b2d2f" stroke-width="5"/>
<rect x="34" y="76" width="14" height="30" rx="6" fill="#b9bfc4" stroke="#5f6670"/>
<rect x="112" y="76" width="14" height="30" rx="6" fill="#b9bfc4" stroke="#5f6670"/>
<path d="M120,104 Q140,130 112,138" fill="none" stroke="#5f6670" stroke-width="3"/>
<circle cx="110" cy="138" r="5" fill="#2b2d2f"/>
<text x="62" y="150" font-size="10" fill="#5f6670">マイク</text>
<rect x="190" y="44" width="196" height="36" rx="4" fill="#ffffff" stroke="#5f6670"/>
<text x="200" y="67">① マイクが自分の声を拾う</text>
<line x1="288" y1="80" x2="288" y2="96" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<rect x="190" y="100" width="196" height="40" rx="4" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="200" y="118" font-weight="bold" fill="#1f8a70">② 一部をヘッドセットに返す</text>
<text x="200" y="133" font-size="10">＝サイドトーン（音量を調整できる）</text>
<path d="M190,120 Q150,120 128,96" fill="none" stroke="#1f8a70" stroke-width="2" stroke-dasharray="4 3" marker-end="url(#ar86)"/>
<text x="14" y="186" font-size="12" font-weight="bold">サイドトーンの有無で変わること</text>
<rect x="14" y="196" width="180" height="78" rx="4" fill="#ffffff" stroke="#c07a10"/>
<text x="24" y="216" font-weight="bold" fill="#c07a10">なし（耳をふさいだ状態）</text>
<text x="24" y="236" font-size="10">自分の声がこもって聞こえる</text>
<text x="24" y="252" font-size="10">→ 声が大きくなりやすい</text>
<rect x="206" y="196" width="180" height="78" rx="4" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="216" y="216" font-weight="bold" fill="#1f8a70">あり</text>
<text x="216" y="236" font-size="10">自分の声が自然に聞こえる</text>
<text x="216" y="252" font-size="10">→ 普段の声の大きさで話しやすい</text>
</g>
</svg>
:::

## サイドトーンを使うと話しやすくなる理由

Polyの解説によると、==耳がふさがれていると、必要以上に大きな声で話しやすくなる==とされています。自分の声がヘッドセットから聞こえると、この傾向をやわらげられます。

| 状態 | 起こりやすいこと |
|---|---|
| サイドトーンなし・耳をふさぐヘッドセット | 自分の声がこもる。声が大きくなりやすい |
| サイドトーンあり（適量） | 自分の声が自然に聞こえ、声の大きさを調整しやすい |
| サイドトーンが大きすぎる | 自分の声が気になる。周りの音まで大きく聞こえることも |

Polyは、サイドトーンのないヘッドセットで長い会話をすると、疲れを感じる人もいると説明しています。長時間の会議で耳が疲れやすい人は、[ヘッドホンで耳が疲れるときの対策](/articles/headphone-ear-fatigue/)もあわせてどうぞ。

:::point 家族への配慮にもなる
自宅で会議をしていると、声の大きさは家族にも気になるものです。サイドトーンで==普段どおりの声の大きさで話せる==ようになると、周りへの配慮にもつながります。
:::

## サイドトーンの調整方法

サイドトーンは、主にヘッドセットのメーカーが用意するアプリで設定します。機種によっては、本体のボタン操作で切り替えられるものもあります。

| メーカー | 設定方法（公式情報より） |
|---|---|
| ロジクール（Zoneシリーズなど） | PCアプリ「Logi Tune」でサイドトーンを選び、ダイヤルで調整 |
| Jabra（PC） | 「Jabra Direct」のヘッドセットの設定で、側音（Sidetone）をオンにして音量を選ぶ |
| Jabra（スマホ） | 「Jabra Sound+」の通話の設定から調整（機種によってファームウェア更新が必要） |

Jabra Directでは、側音の音量は==既定が0dBで、＋側にすると自分の声が大きく、－側にすると小さく==なります。

:::check サイドトーンを合わせる手順
- ヘッドセットのアプリで、サイドトーン（側音）をオンにする
- 小さめの設定から始め、普段の声で話してみる
- 自分の声が「耳をふさいでいないときと同じくらい」に聞こえるところで止める
- 会議のテスト通話で、相手に声の大きさが適切か確認してもらう
:::

会議前の音声確認のしかたは[Web会議前の音声チェック](/articles/meeting-audio-check/)で解説しています。

:::memo サイドトーンがないヘッドセットの場合
サイドトーンの機能がない機種では、==片耳タイプや、耳をふさぎにくいヘッドセット==を使うと、自分の声が聞き取りやすくなります。ヘッドセットの種類の違いは[Web会議はヘッドセットとイヤホンどっち？](/articles/headset-vs-earbuds-meetings/)を参考にしてください。
:::

## よくある失敗

:::warn サイドトーンで起こりがちなこと
- **サイドトーンを大きくしすぎる**：自分の声やキーボードの音まで大きく聞こえて、気が散る
- **周りの音を取り込む機能と混同する**：サイドトーンは主に通話中の自分の声を返す機能。周囲の音を聞く機能とは別に設定がある機種もある
- **設定を変えたのに反映されない**：アプリが対応していない機種や、ファームウェアが古い場合がある
- **スピーカーで自分の声を流す設定にする**：PCのスピーカーから声が出ると、ハウリングの原因になる
:::

## 買い足すならこの順番

:::writer
今のヘッドセットでサイドトーンが使えるか、まずはアプリで確認してみましょう。対応していない場合は、サイドトーンを調整できる機種や、耳をふさぎにくいタイプが候補です。
:::

:::product 1|サイドトーンを調整できるUSBヘッドセット|ヘッドセット サイドトーン USB
**こんな人に**：密閉型のヘッドセットで、自分の声がこもって聞こえる人

- 専用アプリで、自分の声の聞こえ方を調整できる
- 口元のマイクで声を拾いやすい
- 会議ツールで使いやすいモデルが多い

**選ぶときのチェック**：サイドトーンの対応と調整方法、専用アプリの対応OS、重さ
:::

:::product 2|片耳タイプのヘッドセット|ヘッドセット 片耳 USB
**こんな人に**：自分の声や周りの音も自然に聞いていたい人

- 片方の耳が開いているので、自分の声が聞こえやすい
- 家族の呼びかけやインターホンにも気づきやすい
- 軽いものが多い

**選ぶときのチェック**：マイクの位置、つけ心地、接続方式
:::

:::item ロジクール Zone Wired|-|https://www.logitech.com/content/dam/logitech/en_us/video-collaboration/pdf/zone-wired-uc-datasheet.pdf
アプリでサイドトーンを調整できる、USB接続のヘッドセットの一例です。

- 「Logi Tune」デスクトップアプリで、通話中に聞こえる自分の声の量を調整できる
- 重量：211g、ドライバー：40mm
- ケーブル長：1.9m
:::

## よくある質問

### Q. サイドトーンとノイズキャンセリングは同時に使える？

機種によって異なります。お使いのヘッドセットのアプリや説明書で、それぞれの設定項目を確認しましょう。

### Q. ワイヤレスイヤホンでもサイドトーンは使える？

一部のワイヤレスイヤホンやヘッドセットでも、メーカーのアプリでサイドトーンを調整できます。Jabraはスマホアプリ「Jabra Sound+」での調整方法を案内しています。

### Q. 自分の声が遅れて聞こえて話しにくい

サイドトーンではなく、会議ツールやPCの設定でマイクの音を再生している可能性があります。PCの「このデバイスを聴く」などの設定が有効になっていないか確認してみましょう。

## まとめ

:::summary この記事のポイント
1. サイドトーンは、マイクで拾った自分の声をヘッドセットに返す機能
2. 耳をふさぐと声が大きくなりやすい。サイドトーンで普段の声の大きさで話しやすくなる
3. 設定はLogi TuneやJabra Directなどのアプリで。小さめから少しずつ調整する
:::

声が大きいと言われたら、まずは==ヘッドセットのアプリでサイドトーンの項目を探してみる==ところから始めましょう。設定ひとつで、会議の話しやすさが変わることがあります。

[[shop:ヘッドセット サイドトーン USB|ヘッドセットを探す]]

## 参考情報

- Jabra「What is sidetone?」：https://www.jabra.com/supportpages/jabra-evolve2-65/26599-999-889/faq/what-is-sidetone
- Jabra「Jabra Direct で側音の音量を調整するには」：https://www.jabra.com/ja-jp/supportpages/null/26599-999-998/faq/When-I-speak-into-the-microphone-I-cannot-hear-my-voice-or-I-hear-too-much-of-my-voice
- Jabra「How do I adjust sidetone to hear myself speaking during calls using Jabra Sound+?」：https://www.jabra.com/supportpages/jabra-elite-3/100-91410000-20/faq/how-do-i-adjust-sidetone-to-hear-myself-speaking-during-calls-using-jabra-sound-plus
- Poly「Sidetone Explained」：https://www.poly.com/pl/pl/support/knowledge-base/kb-article-page?lang=en_US&type=Product_Information__kav&urlName=Sidetone-Explained
- Logitech「Zone Wired データシート」：https://www.logitech.com/content/dam/logitech/en_us/video-collaboration/pdf/zone-wired-uc-datasheet.pdf
- ロジクール「Zone Vibe Wireless：自分の声を聞くためにサイドトーンをオンにしますか?」：https://ja.hub.sync.logitech.com/zonevibewireless/post/how-do-i-set-the-zone-vibe-wireless-sidetone-to-hear-my-own-voice-back-u69nu8AYWh7KNIG
