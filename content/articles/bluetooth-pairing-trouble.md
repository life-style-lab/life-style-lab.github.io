---
title: Bluetooth機器がつながらないときの対処｜ペアリングのやり直し
date: 2026-12-17T06:32:00+09:00
category: desk
description: Bluetoothのキーボードやマウス、イヤホンが急につながらない、途切れるときの対処を順番に整理。まず確認する基本項目、ペアリングのやり直し方（Windows・Mac）、Wi-Fiや電子レンジとの電波干渉、複数台接続の注意、レシーバー式との使い分けをまとめました。
tags: [Bluetooth, ペアリング, 接続トラブル, ワイヤレス, 周辺機器]
---

:::reader
Bluetoothのキーボードが朝から反応しない…。昨日まで普通に使えてたのに。会議前にイヤホンがつながらないこともあって困ってる。
:::

:::writer
Bluetoothのトラブルは、**電池・電源・接続先の確認→ペアリングのやり直し→電波環境の見直し**の順に試すと、多くの場合は解決の糸口が見つかります。順番に見ていきましょう！
:::

Bluetooth機器がつながらない原因は、電池切れから電波の干渉まで様々です。やみくもに設定をいじるより、==簡単な確認から順番に試す==ほうが早く解決できます。

この記事では、==基本の確認、ペアリングのやり直し、電波干渉の対策==をまとめます。有線とワイヤレスの違いは[キーボード・マウスは有線とワイヤレスどっち？](/articles/wired-vs-wireless-peripherals/)で解説しています。

:::summary 忙しい人向け：この記事の結論
1. **まずは電池・電源・Bluetoothのオン・接続先の機器を確認**。複数台切り替えの機器は「今どの機器につながっているか」も
2. **直らなければ、PC側で機器を削除してペアリングをやり直す**
3. **途切れるなら電波干渉を疑う**。Wi-Fiルーターや電子レンジから離す、Wi-Fiを5GHz帯にする
:::

## まず確認したい基本項目

Appleのサポート情報では、Bluetooth機器が動かないときは、==Bluetoothがオンになっているか、機器が検出可能な状態で充電されているか==を確認するよう案内しています。WindowsでもMacでも、まずは次の項目から確認しましょう。

:::check つながらないときの最初の確認
- 機器の電池残量・充電は十分か（電池を新しいものに替えてみる）
- 機器の電源スイッチがオンになっているか
- PC側のBluetoothがオンか（機内モードになっていないか）
- 複数台を切り替えて使う機器なら、今どの機器につながっているか
- PCと機器の距離が離れすぎていないか、間に金属の物がないか
:::

マルチペアリングのキーボードでは、==切り替えボタンを押して別のスマホやタブレットにつながっていた==、ということがよくあります。切り替えの仕組みは[マルチペアリングキーボードの選び方](/articles/multi-pairing-keyboard/)で解説しています。

:::figure Bluetoothがつながらないときの確認の順番
<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar86" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="#1f8a70"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<rect x="14" y="12" width="372" height="58" rx="4" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="24" y="32" font-weight="bold" fill="#1f8a70">① 基本の確認（数十秒）</text>
<text x="24" y="52" font-size="10">電池・電源スイッチ・PCのBluetoothオン・接続先の切り替え</text>
<line x1="200" y1="72" x2="200" y2="90" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<rect x="14" y="94" width="372" height="58" rx="4" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="24" y="114" font-weight="bold" fill="#1f8a70">② 再起動・オフ→オン</text>
<text x="24" y="134" font-size="10">機器の電源とPCのBluetoothを入れ直す、PCを再起動する</text>
<line x1="200" y1="154" x2="200" y2="172" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar86)"/>
<rect x="14" y="176" width="372" height="58" rx="4" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="24" y="196" font-weight="bold" fill="#1f8a70">③ ペアリングのやり直し</text>
<text x="24" y="216" font-size="10">PC側で機器を削除 → 機器をペアリングモードに → 再登録</text>
<rect x="14" y="246" width="372" height="46" rx="4" fill="#ffffff" stroke="#c07a10"/>
<text x="24" y="266" font-weight="bold" fill="#c07a10">途切れる・遅れる場合は電波干渉も</text>
<text x="24" y="284" font-size="10">Wi-Fiルーター・電子レンジから離す、Wi-Fiは5GHz帯に</text>
</g>
</svg>
:::

## 再起動と入れ直しを試す

基本の確認で直らなければ、==機器の電源とPCのBluetoothをいったんオフにしてからオンにする==、それでもだめならPCを再起動します。一時的な不具合なら、これだけで直ることがあります。

Windowsの場合、Microsoftは「取得ヘルプ」アプリの==Bluetoothトラブルシューティング==を最初に実行するよう案内しています。自動で診断し、よくある問題の修正を試みる機能です。ドライバーの更新を確認することも勧めています。

## ペアリングをやり直す

それでも直らない場合は、==PC側に登録された機器をいったん削除して、ペアリングをやり直し==ます。

| OS | 削除する場所 |
|---|---|
| Windows 11 | 「設定」→「Bluetoothとデバイス」→ 機器の「…」から「デバイスの削除」 |
| Mac | 「システム設定」→「Bluetooth」→ 機器の横の「i」や「×」から登録解除 |

削除したら、機器を==ペアリングモード（ボタンの長押しなどでランプが点滅する状態）==にして、PCから改めて追加します。ペアリングモードへの入り方は機器によって違うので、取扱説明書やメーカーのサポートページで確認しましょう。

:::memo マルチペアリング機器のやり直し
複数台を登録できる機器は、切り替えボタンごとに登録先が分かれています。やり直すときは、つながらない機器に割り当てたボタンを選んでからペアリングモードにしましょう。
:::

## 途切れる・遅れるときは電波干渉を疑う

総務省の資料では、身近な電波障害の例として==BluetoothとWi-Fiの混信や、電子レンジの影響==を取り上げています。症状として、ペアリングができない、接続が切れるといったケースが挙げられています。

BluetoothとWi-Fiの2.4GHz帯は同じ周波数帯を使うため、==お互いに干渉することがあり==ます。総務省は、機器同士を離す、使わない機器の電源を切る、Wi-Fiを5GHz帯で使う、といった対策を示しています。

| 干渉の原因 | 対策 |
|---|---|
| Wi-Fiルーター | ルーターから離す、PCのWi-Fiを5GHz帯に |
| 電子レンジ | 使用中は離れる、デスクを近くに置かない |
| 金属製の机・棚 | 機器とPCの間に金属の物を置かない |

Wi-Fiの周波数帯の切り替えは[在宅ワークのWi-Fiが遅いときの対策](/articles/home-wifi-for-remote-work/)も参考にしてください。

## よくある失敗

- **ペアリングを何度も重ねて登録する**：古い登録が残ったままだと不安定になることがある。削除してから登録し直す
- **会議の直前にイヤホンを接続しようとする**：つながらないと焦るので、会議の5分前には接続を確認する
- **スマホに自動でつながってしまう**：イヤホンが近くのスマホを優先することがある。スマホ側のBluetoothをオフにして確認する
- **会社のPCでドライバーを勝手に入れ替える**：社内の担当者に相談してから行う

## 買い足すならこの順番

:::writer
多くのトラブルは、確認とペアリングのやり直しで解決できます。それでも途切れやすい環境なら、Bluetoothに頼らない接続方法も検討してみてください。
:::

:::product 1|USBレシーバー式とBluetoothの両対応キーボード・マウス|キーボード レシーバー Bluetooth 両対応
**こんな人に**：Bluetoothが途切れやすい、またはPCのBluetoothが不安定な人

- 専用レシーバーで、OSのBluetooth設定に頼らず接続できる
- 出先ではBluetooth、自宅ではレシーバー、と使い分けられる
- 複数台の切り替えに対応した製品も多い

**選ぶときのチェック**：レシーバーの種類と端子（USB-A・USB-C）、対応OS、電源方式
:::

:::item ロジクール MX Keys Mini for Business|-|https://www.logitech.com/ja-jp/business/shop/p/mx-keys-mini-for-business
複数の機器を切り替えて使える、コンパクトなワイヤレスキーボードの一例です。

- 接続：Logi BoltレシーバーとBluetooth Low Energy（メーカー公式サイトより）
- Easy-Switchで最大3台の機器を切り替え
- USB-Cで充電する充電式
:::

:::product 2|有線のヘッドセット・イヤホン|ヘッドセット USB 有線
**こんな人に**：会議中に音声が途切れると困る人

- 挿すだけで使え、ペアリングや充電の手間がない
- 電波干渉の影響を受けない
- 会議用のバックアップとして1つ持っておくと安心

**選ぶときのチェック**：PCの端子（USB-A・USB-C・3.5mm）、マイクの有無、ケーブルの長さ
:::

## よくある質問

### Q. ペアリングしても、すぐ切れてしまいます。

電池残量、PCとの距離、Wi-Fiルーターなど2.4GHz帯の機器との位置関係を確認しましょう。==PCの省電力設定でBluetoothが止まる==こともあるため、電源設定も見直してみてください。

### Q. Bluetoothの項目自体が見当たりません。

Microsoftは、設定の誤り、ドライバーの不具合、サービスの停止、ハードウェアの故障、更新プログラムによる問題などが原因になりうるとしています。==PCを再起動しても戻らなければ、メーカーや社内の担当者に相談==しましょう。

### Q. 何台まで同時につなげますか？

PCや機器によって異なります。同時につなぐ台数が多いと不安定になる場合もあるため、==使わない機器は接続を切っておく==のがおすすめです。

## まとめ

:::summary この記事のまとめ
1. **電池・電源・Bluetoothのオン・接続先を確認**し、入れ直しや再起動を試す
2. **直らなければ、PC側で機器を削除してペアリングをやり直す**
3. **途切れるなら電波干渉を疑い、Wi-Fiルーターや電子レンジから離す**
:::

会議前に慌てないよう、イヤホンやキーボードの接続確認は5分前に済ませる習慣を付けておきましょう。どうしても不安定なら、有線やレシーバー式を1つ用意しておくと安心です。

[[shop:キーボード レシーバー Bluetooth 両対応|両対応キーボードを探す]]

## 参考情報

- [Microsoft サポート：Windows での Bluetooth の問題を解決する](https://support.microsoft.com/ja-JP/Windows/Hardware/Bluetooth/fix-bluetooth-problems-in-windows)
- [Microsoft サポート：Windows で Bluetooth が見つからない問題を解決する](https://support.microsoft.com/ja-jp/windows/hardware/bluetooth/fix-bluetooth-disappeared-in-windows)
- [Apple Platform Support：周辺機器の接続に関するトラブルシューティング](https://support.apple.com/guide/platform-support/troubleshoot-peripheral-connections-supeaf1f53b8/web)
- [総務省：身近な電波障害に関する資料](https://www.soumu.go.jp/main_content/000844653.pdf)
- [ロジクール：MX Keys Mini for Business 製品ページ](https://www.logitech.com/ja-jp/business/shop/p/mx-keys-mini-for-business)
