---
title: 回線速度の測り方｜Web会議に必要な速さの目安
date: 2026-12-30T21:32:00+09:00
category: productivity
description: Web会議で映像が止まるとき、回線が遅いのか分からない人へ。速度テストで見る下り・上り・遅延（Ping）・ジッターの意味、ZoomやMicrosoftが示す目安の数値、正しく比べるための測り方のコツを公式情報をもとにまとめました。
tags: [回線速度, 速度テスト, Web会議, Ping, ジッター]
---

:::reader
Web会議の途中で、自分の声が途切れると言われました。回線が遅いのかなと思って速度テストをしてみたんですが、数字がたくさん出てきて、どれを見ればいいのか分かりません…。
:::

:::writer
速度テストの結果には、**下りの速さだけでなく、上りの速さや「遅延」の数字**も出てきます。Web会議では、この上りと遅延がとくに大事なんです。見る順番と目安の数値を整理しましょう！
:::

速度テストは、==「下り」「上り」「遅延（Ping）」「ジッター」の4つ==を見ると、Web会議に向いた回線かどうかが分かりやすくなります。1回だけでなく、時間や場所を変えて比べることも大切です。

この記事では、==速度テストの数字の読み方と、Web会議に必要な速さの目安、正しく比べるための測り方==を、Zoom・Microsoftの公式情報などをもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **Web会議では「上り」と「遅延」も見る**。自分の映像と声を送るのは上りの通信
2. **Zoomの目安は、グループ通話の720pで上り2.6Mbps・下り1.8Mbps**。遅延は150ms以下、ジッターは40ms以下が推奨とされている
3. **測るときは、会議をする場所・同じ機器・ちがう時間帯**で何回か比べる。Wi-Fiと有線でも比べると、原因を絞り込みやすい
:::

## 速度テストで出る4つの数字

速度テストの結果には、たいてい次のような数字が並びます。==下りの数字が大きくても、上りや遅延がよくないと、会議の声や映像が乱れる==ことがあります。

| 項目 | 意味 | Web会議への影響 |
|---|---|---|
| 下り（ダウンロード） | 受け取る速さ（Mbps） | 相手の映像や画面共有を受け取る |
| 上り（アップロード） | 送る速さ（Mbps） | 自分の映像と声を送る |
| 遅延（Ping・レイテンシ） | データが往復するまでの時間（ms） | 大きいと、会話のずれが目立つ |
| ジッター | 遅延のばらつき（ms） | 大きいと、声や映像が途切れやすい |

Mbpsは「1秒間に何メガビット送れるか」、msは「1,000分の1秒」の単位です。速さ（Mbps）は大きいほど、遅延とジッター（ms）は小さいほど、よい状態です。

:::figure Web会議のために見る数字と目安
<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg">
<text x="200" y="20" font-size="13" fill="#2b2d2f" text-anchor="middle" font-weight="bold">速度テストの見方（Zoomの目安）</text>
<rect x="10" y="34" width="185" height="110" rx="8" fill="#ffffff" stroke="#b9bfc4"/>
<text x="102" y="56" font-size="12" fill="#2b2d2f" text-anchor="middle" font-weight="bold">下り（受け取る）</text>
<text x="102" y="90" font-size="13" fill="#1f8a70" text-anchor="middle" font-weight="bold">1.8Mbps</text>
<text x="102" y="110" font-size="11" fill="#5f6670" text-anchor="middle">グループ・720p</text>
<text x="102" y="128" font-size="11" fill="#5f6670" text-anchor="middle">大きいほどよい</text>
<rect x="205" y="34" width="185" height="110" rx="8" fill="#eef7f4" stroke="#1f8a70"/>
<text x="297" y="56" font-size="12" fill="#2b2d2f" text-anchor="middle" font-weight="bold">上り（送る）</text>
<text x="297" y="90" font-size="13" fill="#1f8a70" text-anchor="middle" font-weight="bold">2.6Mbps</text>
<text x="297" y="110" font-size="11" fill="#5f6670" text-anchor="middle">グループ・720p</text>
<text x="297" y="128" font-size="11" fill="#5f6670" text-anchor="middle">自分の映像と声</text>
<rect x="10" y="154" width="185" height="110" rx="8" fill="#ffffff" stroke="#b9bfc4"/>
<text x="102" y="176" font-size="12" fill="#2b2d2f" text-anchor="middle" font-weight="bold">遅延（Ping）</text>
<text x="102" y="210" font-size="13" fill="#c07a10" text-anchor="middle" font-weight="bold">150ms以下</text>
<text x="102" y="230" font-size="11" fill="#5f6670" text-anchor="middle">往復にかかる時間</text>
<text x="102" y="248" font-size="11" fill="#5f6670" text-anchor="middle">小さいほどよい</text>
<rect x="205" y="154" width="185" height="110" rx="8" fill="#ffffff" stroke="#b9bfc4"/>
<text x="297" y="176" font-size="12" fill="#2b2d2f" text-anchor="middle" font-weight="bold">ジッター</text>
<text x="297" y="210" font-size="13" fill="#c07a10" text-anchor="middle" font-weight="bold">40ms以下</text>
<text x="297" y="230" font-size="11" fill="#5f6670" text-anchor="middle">遅延のばらつき</text>
<text x="297" y="248" font-size="11" fill="#5f6670" text-anchor="middle">小さいほどよい</text>
<text x="200" y="288" font-size="11" fill="#5f6670" text-anchor="middle">パケット損失は2%以下が推奨（Zoomの統計画面の案内）</text>
</svg>
:::

## Web会議に必要な速さの目安

Zoomのシステム要件では、ビデオ通話に必要な帯域が、画質ごとに示されています。

| Zoomの通話 | 画質 | 上り／下り |
|---|---|---|
| 1対1 | 720p | 1.2Mbps／1.2Mbps |
| グループ | 720p | 2.6Mbps／1.8Mbps |
| グループ | 1080p | 3.8Mbps／3.0Mbps |
| 画面共有（映像のサムネイルなし） | — | 50〜75kbps |

Microsoftの資料では、==TeamsはHDの映像を1.5Mbps未満で届けられる==とされています。使う帯域は、画面のレイアウトや解像度によって変わります。

これらは**1人が会議に参加するときの目安**です。家族が同じ回線で動画を見ていたり、別の会議をしていたりすると、そのぶん多くの帯域が必要になります。通信量の目安は[Web会議のデータ通信量の目安](/articles/web-meeting-data-usage/)にまとめています。

### 遅延・ジッター・パケット損失の目安

Zoomのヘルプでは、会議中の統計情報の見方として、==遅延は150ms以下、ジッターは40ms以下、パケット損失は2%以下==が推奨とされています。

Microsoft 365の接続テストツールでは、より厳しい目安（遅延100ms未満、ジッター30ms未満、パケット損失1%未満）が使われています。どちらも、==小さいほど会議は安定しやすい==と考えておきましょう。

## 正しく比べるための測り方

速度テストの結果は、そのときの混み具合や、つないでいるサーバーによって変わります。1回の数字で判断せず、**条件をそろえて何回か測る**のがコツです。

:::check 速度を測るときの手順
- **会議をする場所で、会議に使うPC**で測る
- ほかのアプリの**ダウンロードや動画の再生を止めて**から測る
- **朝・昼・夜など、時間帯を変えて**何回か測る
- **ルーターのそば**と**仕事部屋**で測って比べる
- 有線LANがつなげるなら、**Wi-Fiと有線**でも比べる
:::

ルーターのそばでは速いのに仕事部屋だけ遅いなら、Wi-Fiの電波が原因の可能性があります。どこで測っても遅い、または特定の時間だけ遅いなら、回線そのものの混雑も考えられます。

Measurement Labの解説によると、==速度テストによって測り方やサーバーの場所がちがうため、結果が同じにならないことがある==とされています。比べるときは、同じテストを使いましょう。

## 数字が悪かったときの対策

数字が目安に届かないときは、原因に合わせて対策を選びます。

| 測った結果 | 考えられる原因 | 対策の例 |
|---|---|---|
| 仕事部屋だけ遅い | Wi-Fiの電波が弱い | ルーターの置き場所を変える、有線LANにする |
| どこでも上りが遅い | 回線の上りが混んでいる・遅い | 会議中はほかの通信を止める、カメラの画質を下げる |
| 遅延・ジッターが大きい | 無線の混雑、VPNの経由など | 有線LANにする、会社のVPNの設定を確かめる |
| 夜だけ遅い | 回線の混雑 | 時間帯を記録して、回線の会社に相談する |

Wi-Fiの改善は[在宅ワークのWi-Fiが遅いときの対策](/articles/home-wifi-for-remote-work/)、有線化は[有線LANでWeb会議を安定させる](/articles/wired-lan-home-office/)で詳しく紹介しています。会社のVPNを使っているなら、[在宅ワークのVPNとは？](/articles/vpn-remote-work/)も確かめてみてください。

## よくある失敗

:::warn こんな測り方に注意
- **スマホで測って、PCも同じだと思う**：機器やつなぎ方がちがうと、結果も変わる
- **下りの数字だけを見る**：Web会議では、上りと遅延も大事
- **1回だけ測って判断する**：時間帯によって大きく変わることがある
- **契約の最大速度と比べる**：表示される最大速度は理論上の値で、実際の速さとはちがう
:::

==「契約は1Gbpsなのに遅い」と感じても、Web会議に必要なのは数Mbps程度==です。速さそのものより、上りの余裕と、遅延・ジッターの安定を見るほうが役に立ちます。

## 買い足すならこの順番

:::writer
測った結果、Wi-Fiが原因だと分かったら、**ルーターを見直すか、有線でつなぐ**のが近道です。どちらも、測った数字が改善の手がかりになりますよ。
:::

:::product 1|Wi-Fi 6に対応したルーター|Wi-Fi6 ルーター
**こんな人に**：古いルーターを使っていて、仕事部屋でWi-Fiが遅い人

- Microsoftの資料では、5GHz帯は干渉が少なく速度が出やすいとされている
- 有線LANの端子があるものは、PCを有線でもつなげる

**選ぶときのチェック**：Wi-Fiの規格、LAN端子の速度（1Gbps以上か）、間取りに合うか
:::

:::product 2|USB接続の有線LANアダプター|USB LAN アダプター 有線
**こんな人に**：LAN端子のないノートPCを、有線でつなぎたい人

- USBの端子に差すだけで、有線LANを使える
- 遅延やジッターを小さくしたいときの選択肢になる
- 1Gbpsに対応したものが多い

**選ぶときのチェック**：PC側の端子（USB-CかUSB-Aか）、対応速度、対応OS
:::

:::item バッファロー WSR-3000AX4P|-|https://www.buffalo.jp/product/detail/wsr-3000ax4p-bk.html
2.4GHz・5GHzの両方に対応した、Wi-Fi 6ルーターの一例です。

- Wi-Fi 6対応：5GHz 2401Mbps、2.4GHz 573Mbps（規格上の理論値。メーカー公式ページより）
- INTERNET端子1つ、LAN端子3つ（1Gbps）（同上）
- セキュリティ：WPA3に対応（同上）
:::

## よくある質問

### Q. 速度テストは、どのサイトを使えばいいですか？

どのテストでも、下り・上り・遅延の目安は分かります。テストによって測り方がちがうため、比べるときは毎回同じテストを使いましょう。

### Q. 会議中の回線の状態は確かめられますか？

Zoomでは、会議中に統計情報を開いて、遅延やジッター、パケット損失を確かめられます。会議中に乱れたときは、そのときの数字をメモしておくと原因を探しやすくなります。

### Q. 速さが目安を超えているのに、映像が止まります。

遅延やジッターが大きいか、PCの処理が追いついていない可能性があります。Zoomのヘルプでも、ネットワークやCPUに問題があるときはHDビデオをオフにする方法が紹介されています。

## まとめ

:::summary この記事のまとめ
1. **Web会議では、下りだけでなく上りと遅延・ジッターも見る**
2. **Zoomのグループ通話（720p）は上り2.6Mbps・下り1.8Mbpsが目安**。遅延150ms以下、ジッター40ms以下が推奨
3. **会議をする場所・同じ機器・ちがう時間帯**で何回か測り、Wi-Fiと有線でも比べる
:::

まずは、今日の会議の前に仕事部屋で1回、ルーターのそばで1回測ってみてください。数字を比べるだけで、Wi-Fiと回線のどちらを見直せばいいかが見えてきます。

[[shop:Wi-Fi6 ルーター|Wi-Fi 6ルーターを探す]]

## 参考情報

- [Zoomのシステム要件：Windows、macOS、Linux（Zoom サポート）](https://support.zoom.com/hc/ja/article?id=zm_kb&sysparm_article=KB0060761)
- [ミーティングおよび電話の統計にアクセスする（Zoom サポート）](https://support.zoom.com/hc/ja/article?id=zm_kb&sysparm_article=KB0070507)
- [Prepare your organization's network for Teams（Microsoft Learn）](https://learn.microsoft.com/en-us/microsoftteams/prepare-network)
- [Microsoft 365 network connectivity test tool（Microsoft Learn）](https://learn.microsoft.com/en-us/microsoft-365/networking/office-365-network-mac-perf-onboarding-tool?view=o365-worldwide)
- [Why are my M-Lab results different from other speed tests?（Measurement Lab）](https://support.measurementlab.net/help/en-us/6-measurement-services/11-why-are-my-m-lab-results-different-from-other-speed-tests)
- [バッファロー WSR-3000AX4P 製品ページ（バッファロー公式）](https://www.buffalo.jp/product/detail/wsr-3000ax4p-bk.html)
