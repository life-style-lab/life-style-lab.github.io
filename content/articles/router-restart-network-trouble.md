---
title: ネットが遅い・つながらないときの再起動の順番｜ONU・ルーター・PC
date: 2026-12-22T00:32:00+09:00
category: productivity
description: 在宅ワーク中にネットが遅い・つながらないとき、まず確認したいことと、ONU（光回線終端装置）・Wi-Fiルーター・PCを再起動する正しい順番、待ち時間の目安、再起動しても直らないときの確認先、よくある失敗を回線事業者・メーカーの公式情報をもとにまとめました。
tags: [インターネット, ルーター, ONU, 再起動, 在宅ワーク]
---

:::reader
会議の直前にネットがつながらなくなって焦りました。とりあえずルーターのコンセントを抜いたけど、それで合ってた？ONUっていう箱もあって、どれから再起動すればいいのか分からなくて…。
:::

:::writer
再起動は効果的な対処ですが、**抜く順番と入れる順番**があります。慌てていると逆にしがちなので、確認の流れと一緒に整理しておきましょう！
:::

ネットの不調は、機器の再起動で直ることが少なくありません。ただし、回線事業者やメーカーは==ONU（光回線終端装置）とルーターを再起動する順番==を案内しています。

この記事では、==つながらないときに確認する順番と、再起動の正しい手順==を、NTT東日本・ソフトバンク・NURO 光・アイ・オー・データ機器などの公式情報をもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **まず「つながらないのはPCだけか、家の全端末か」を確認**。PCだけならPCの再起動から
2. **全端末がダメなら、切るのは「PC → ルーター → ONU」、入れるのは「ONU → ルーター → PC」**の順
3. **電源を抜いたら1〜5分ほど待ち、ランプが落ち着いてから次の機器へ**。それでも直らなければ障害情報を確認
:::

## まず「どこが原因か」を切り分ける

ソフトバンクは、==手持ちの端末すべてがインターネットにつながらない場合は、ネットワーク機器の問題の可能性がある==と説明しています。逆に、一部の端末だけがつながらないなら、その端末側を先に確認するのが近道です。

| 症状 | 原因の可能性 | 最初にすること |
|---|---|---|
| PCだけつながらない（スマホはOK） | PCの設定・Wi-Fi接続 | PCのWi-Fiをオフ→オン、PCの再起動 |
| 家の端末すべてがつながらない | ルーター・ONU・回線 | 機器のランプを確認し、順番どおりに再起動 |
| つながるが遅い | 混雑・電波・機器の不調 | 有線で試す、時間を変えて試す、再起動 |
| ONUのランプがいつもと違う | 回線側の問題 | 回線事業者の障害情報を確認 |

WindowsでWi-Fiの問題を調べるときは、Microsoftのサポートの「Windows で Wi-Fi 接続の問題を修正する」の手順も参考になります。

## 再起動の正しい順番

NTT東日本やソフトバンクの案内では、==電源を切るときは端末側から、入れるときは回線側から==が基本です。

:::figure ONU・ルーター・PCの再起動の順番
<svg viewBox="0 0 400 290" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar86" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<text x="14" y="18" font-size="12" font-weight="bold">① 電源を切る（端末側から）</text>
<rect x="14" y="28" width="100" height="40" rx="4" fill="#e6e8ea" stroke="#5f6670"/>
<text x="64" y="53" text-anchor="middle" font-weight="bold">PC</text>
<line x1="114" y1="48" x2="144" y2="48" stroke="#c07a10" stroke-width="2" marker-end="url(#ar86)"/>
<rect x="148" y="28" width="100" height="40" rx="4" fill="#e6e8ea" stroke="#5f6670"/>
<text x="198" y="53" text-anchor="middle" font-weight="bold">ルーター</text>
<line x1="248" y1="48" x2="278" y2="48" stroke="#c07a10" stroke-width="2" marker-end="url(#ar86)"/>
<rect x="282" y="28" width="104" height="40" rx="4" fill="#e6e8ea" stroke="#5f6670"/>
<text x="334" y="53" text-anchor="middle" font-weight="bold">ONU</text>
<rect x="14" y="84" width="372" height="40" rx="4" fill="#ffffff" stroke="#c07a10" stroke-width="2"/>
<text x="200" y="102" text-anchor="middle" font-weight="bold" fill="#c07a10">② 1〜5分ほど待つ</text>
<text x="200" y="117" text-anchor="middle" font-size="10" fill="#5f6670">待ち時間は事業者・機器の案内を優先</text>
<text x="14" y="148" font-size="12" font-weight="bold">③ 電源を入れる（回線側から）</text>
<rect x="14" y="158" width="100" height="40" rx="4" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="64" y="183" text-anchor="middle" font-weight="bold">ONU</text>
<line x1="114" y1="178" x2="144" y2="178" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<rect x="148" y="158" width="100" height="40" rx="4" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="198" y="183" text-anchor="middle" font-weight="bold">ルーター</text>
<line x1="248" y1="178" x2="278" y2="178" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<rect x="282" y="158" width="104" height="40" rx="4" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="334" y="183" text-anchor="middle" font-weight="bold">PC</text>
<text x="64" y="216" text-anchor="middle" font-size="10" fill="#1f8a70">ランプが</text>
<text x="64" y="229" text-anchor="middle" font-size="10" fill="#1f8a70">落ち着いたら</text>
<text x="198" y="216" text-anchor="middle" font-size="10" fill="#1f8a70">ランプが</text>
<text x="198" y="229" text-anchor="middle" font-size="10" fill="#1f8a70">落ち着いたら</text>
<text x="14" y="258" font-size="10" fill="#5f6670">ONUとルーターが一体型の機器は、その1台を再起動すればよい</text>
<text x="14" y="274" font-size="10" fill="#5f6670">（NTT東日本・ソフトバンクなどの案内をもとにした模式図）</text>
</g>
</svg>
:::

:::check 再起動の手順（ONUとルーターが別々の場合）
- 作業中のファイルを保存し、PCやスマホの電源を切る（またはWi-Fiを切る）
- Wi-Fiルーターの電源プラグを抜く
- ONUの電源プラグを抜く
- 1〜5分ほど待つ
- ONUの電源を入れ、ランプが正常な状態に落ち着くまで待つ
- ルーターの電源を入れ、ランプが落ち着くまで待つ
- PCの電源を入れ、つながるか確認する
:::

NTT東日本は、==ONUとルーターが一体になった機器は、順番を気にせず再起動してよい==としています。どちらの構成か分からないときは、契約時の書類や機器のラベルを確認しましょう。

## 待ち時間の目安

待ち時間は、案内元によって違います。急いで差し直すと再起動の効果が出ないことがあるので、==迷ったら長めに待つ==のが安全です。

| 案内元 | 電源を抜いてから待つ時間 |
|---|---|
| ソフトバンク | 1分程度 |
| NURO 光 | 約5分 |
| アイ・オー・データ機器（ONUとルーターを両方再起動する場合） | 約5分 |
| NTT西日本（機器の再起動） | 10秒ほど（ランプが戻るまで2分程度） |

アイ・オー・データ機器は、再起動後に==接続が安定するまで10分ほど==かかる場合があると案内しています。会議の直前に再起動するときは、時間に余裕を持ちましょう。

:::point 会議の前に「予備の手段」を決めておく
再起動を待つ間に会議が始まることもあります。スマホのテザリングなど、==つながらないときの予備の手段==を決めておくと慌てずに済みます。詳しくは[在宅ワークの予備回線](/articles/backup-internet-line/)で解説しています。
:::

## 再起動しても直らないとき

再起動で直らない場合は、機器以外に原因があるかもしれません。

:::check 次に確認すること
- 契約している回線事業者・プロバイダーの障害・メンテナンス情報
- ONUのランプの状態（点灯・消灯・点滅の色）を説明書と照らし合わせる
- LANケーブルの抜け・差し間違い
- ルーターのファームウェアが古くないか
- 回線事業者の診断ツールやサポート窓口
:::

ルーターの更新は[ルーターのファームウェア更新](/articles/router-firmware-update/)、遅さが続く場合の対策は[在宅ワークのWi-Fiが遅いときの対策](/articles/home-wifi-for-remote-work/)も参考にしてください。

## よくある失敗

:::warn 再起動で起こりがちなこと
- **ルーターより先にONUを入れ忘れる・同時に差す**：NTT東日本は、順序を守らないと不具合の原因になる可能性があるとしている
- **抜いてすぐ差し直す**：数秒では機器が十分にリセットされないことがある
- **初期化（リセット）ボタンを押してしまう**：再起動と違い、設定が消える。押すのは最後の手段
- **会社のVPNや機器を勝手に設定し直す**：会社支給の機器は、手順を情報システム部門に確認する
:::

## 買い足すならこの順番

:::writer
再起動しても不調が続き、ルーターが古い場合は買い替えも選択肢です。Web会議を安定させたいなら、有線接続も効果的です。
:::

:::product 1|Wi-Fi 6対応のWi-Fiルーター|Wi-Fiルーター Wi-Fi6
**こんな人に**：ルーターが古く、再起動しても不調が続く人

- 新しい規格に対応した端末と組み合わせて使える
- WPA3など新しいセキュリティ方式に対応したものが多い
- 有線LANポートの速度も確認しておく

**選ぶときのチェック**：Wi-Fiの規格、有線LANポートの速度（1Gbps以上か）、間取りに合うか
:::

:::product 2|カテゴリー6AのLANケーブル|LANケーブル CAT6A
**こんな人に**：Web会議の途切れを減らしたい人

- Wi-Fiの電波の影響を受けにくい
- 原因がWi-Fiか回線かを切り分けるときにも使える
- 長さを選べば、ルーターから作業机まで引ける

**選ぶときのチェック**：長さ、カテゴリー（CAT6A以上）、PCにLAN端子があるか
:::

:::item バッファロー WSR-3000AX4P|-|https://www.buffalo.jp/product/detail/wsr-3000ax4p-bk.html
家庭向けのWi-Fi 6対応ルーターの一例です。

- 無線：Wi-Fi 6（11ax）、5GHz帯 2401Mbps・2.4GHz帯 573Mbps（いずれも規格上の理論値）
- 有線：INTERNETポート1基・LANポート3基、最大1Gbps
- セキュリティ：WPA3 Personalに対応
:::

## よくある質問

### Q. ルーターは定期的に再起動したほうがいい？

不調がないなら、無理に頻繁に再起動する必要はありません。遅い・つながらないなどの症状が出たときに、順番どおり再起動するのが基本です。

### Q. ルーターの電源プラグに手が届かない

アイ・オー・データ機器によると、ルーターの設定画面から再起動できる機種もあります。普段から==機器の電源プラグがどれかラベルを貼っておく==と、いざというときに迷いません。

### Q. 再起動してもONUのランプが消えたまま・赤いまま

回線側の障害や機器の故障の可能性があります。ランプの意味を説明書で確認し、回線事業者の障害情報やサポート窓口に問い合わせましょう。

## まとめ

:::summary この記事のポイント
1. まずPCだけの問題か、家の全端末の問題かを切り分ける
2. 切るのは「PC → ルーター → ONU」、入れるのは「ONU → ルーター → PC」の順
3. 抜いたら1〜5分ほど待ち、ランプが落ち着いてから次へ。直らなければ障害情報を確認
:::

ネットが止まると焦りますが、==順番どおりの再起動==で直ることも多いです。この手順を印刷するかスマホに保存して、機器の近くで確認できるようにしておきましょう。

[[shop:Wi-Fiルーター Wi-Fi6|Wi-Fiルーターを探す]]

## 参考情報

- NTT東日本「光回線がつながらない原因3選！7つの対処法と接続を安定させるポイントを紹介」：https://flets.com/column/optical-line-not-connected/
- NTT東日本（法人）「ルーター再起動の方法は2つ！」：https://business.ntt-east.co.jp/column/service/omakase_it_monitoring/routerreboot_none.html
- NTT西日本「インターネットの接続に関するトラブル解決」：https://flets-w.com/user/support/solve/notconnect/thunder/
- ソフトバンク「インターネットがつながらないときの5つのチェックポイントと解決方法を紹介！」：https://www.softbank.jp/internet/special/how-to-choose/internet-no-connection/
- NURO 光 よくあるご質問「急にインターネット接続ができなくなった場合の対処について」：https://support.nuro.jp/faqsupport/nuro/web/knowledge11084.html
- アイ・オー・データ機器「ルーターの再起動方法」：https://www.iodata.jp/support/qanda/answer/s20269.htm
- Microsoft サポート「Windows で Wi-Fi 接続の問題を修正する」：https://support.microsoft.com/ja-jp/windows/windows-%E3%81%A7-wi-fi-%E6%8E%A5%E7%B6%9A%E3%81%AE%E5%95%8F%E9%A1%8C%E3%82%92%E4%BF%AE%E6%AD%A3%E3%81%99%E3%82%8B-9424a1f7-6a3b-65a6-4d78-7f07eee84d2c
- バッファロー「WSR-3000AX4P-BK」：https://www.buffalo.jp/product/detail/wsr-3000ax4p-bk.html
