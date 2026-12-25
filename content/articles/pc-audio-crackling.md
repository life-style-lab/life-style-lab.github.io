---
title: PCの音がプツプツ途切れるとき｜確認する順番
date: 2026-12-26T00:32:00+09:00
category: audio
description: Web会議や動画の音が、プツプツ途切れたりパチパチとノイズが入ったりするときの確認手順を整理。ケーブルとUSBポート、出力先の設定、オーディオ拡張機能、既定の形式、ドライバーの更新まで、Windows・Macの公式サポートをもとに順番にまとめました。
tags: [音声トラブル, ノイズ, Windows, Mac, Web会議]
---

:::reader
Web会議の相手の声が、ときどきプツプツ途切れます。動画を見ていてもパチパチとノイズが入ることがあって…。スピーカーが壊れたんでしょうか？
:::

:::writer
すぐに故障と決めつける必要はありません。音の途切れは、**ケーブルの接続や、パソコンの音声の設定**で直ることも多いんです。簡単なものから順番に確認していきましょう！
:::

音がプツプツ途切れる原因は、ケーブルやポート、音声の出力先、パソコンの設定、ドライバーなどさまざまです。==手間の少ない確認から順番に試す==と、原因を絞り込みやすくなります。

この記事では、==Windows・Macの公式サポートで案内されている確認手順==を、試す順番に並べてまとめます。

:::summary 忙しい人向け：この記事の結論
1. **まずケーブルの差し込みと、別のUSBポート・別の出力先で変わるかを確認する**。どこで起きているかを切り分ける
2. **Windowsなら「オーディオ拡張機能」をオフにし、「既定の形式」を変えて試す**
3. **それでも直らなければ、ドライバーを更新・入れ直す**。Bluetoothの途切れは別の対処が必要
:::

## まず「どこで起きているか」を切り分ける

最初に、==特定の機器・アプリだけで起きるのか、どの機器でも起きるのか==を確かめます。原因の場所が分かれば、試す対処が絞れます。

| 確認すること | こうなったら | 考えられる場所 |
|---|---|---|
| 別のスピーカー・イヤホンで再生する | 直る | 元の機器やケーブル |
| 別のアプリ（動画など）で再生する | そのアプリだけ途切れる | アプリの設定・通信 |
| Web会議のときだけ途切れる | 動画は問題ない | 回線や相手側の可能性 |
| どの機器・アプリでも途切れる | 直らない | パソコンの設定・ドライバー |

Web会議のときだけ途切れる場合は、音声ではなく通信が原因のこともあります。回線の確認は[ネットが遅い・つながらないときの再起動の順番](/articles/router-restart-network-trouble/)を参考にしてください。

:::figure 音が途切れるときに確認する順番
<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar91" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<rect x="20" y="12" width="250" height="40" rx="4" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="32" y="30" font-weight="bold" fill="#1f8a70">① ケーブル・ポート</text>
<text x="32" y="45" font-size="10">差し直す、別のUSBポートにつなぐ</text>
<line x1="145" y1="52" x2="145" y2="64" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar91)"/>
<rect x="20" y="68" width="250" height="40" rx="4" fill="#ffffff" stroke="#1f8a70"/>
<text x="32" y="86" font-weight="bold">② 出力先・音量</text>
<text x="32" y="101" font-size="10">正しい機器が選ばれているか確認</text>
<line x1="145" y1="108" x2="145" y2="120" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar91)"/>
<rect x="20" y="124" width="250" height="40" rx="4" fill="#ffffff" stroke="#1f8a70"/>
<text x="32" y="142" font-weight="bold">③ オーディオ拡張機能をオフ</text>
<text x="32" y="157" font-size="10">Windowsのサウンド設定から</text>
<line x1="145" y1="164" x2="145" y2="176" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar91)"/>
<rect x="20" y="180" width="250" height="40" rx="4" fill="#ffffff" stroke="#1f8a70"/>
<text x="32" y="198" font-weight="bold">④ 既定の形式を変える</text>
<text x="32" y="213" font-size="10">サンプルレート・ビット深度を変更</text>
<line x1="145" y1="220" x2="145" y2="232" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar91)"/>
<rect x="20" y="236" width="250" height="40" rx="4" fill="#ffffff" stroke="#1f8a70"/>
<text x="32" y="254" font-weight="bold">⑤ ドライバーの更新・入れ直し</text>
<text x="32" y="269" font-size="10">メーカーの最新版を入れる</text>
<text x="286" y="34" font-size="10" fill="#5f6670">手間が少ない</text>
<line x1="384" y1="42" x2="384" y2="256" stroke="#b9bfc4" stroke-width="2" marker-end="url(#ar91)"/>
<text x="286" y="272" font-size="10" fill="#5f6670">手間が多い</text>
<rect x="282" y="110" width="92" height="64" rx="4" fill="#ffffff" stroke="#c07a10" stroke-width="2"/>
<text x="328" y="130" text-anchor="middle" font-size="10" font-weight="bold" fill="#c07a10">Bluetoothは別</text>
<text x="328" y="147" text-anchor="middle" font-size="10">ペアリングの</text>
<text x="328" y="162" text-anchor="middle" font-size="10">やり直しなど</text>
</g>
</svg>
:::

## ケーブル・ポート・出力先を確認する

Microsoftのサポートでは、最初に==ケーブルの接続が緩んでいないか==を確認するよう案内されています。

:::check 最初に確認すること
- スピーカー・ヘッドホンのケーブルがしっかり差し込まれているか
- 3.5mmのジャックを使う場合、正しい差し込み口につながっているか
- USB接続の機器なら、別のUSBポートに差し替えて変わるか
- 音声の出力先として、使いたい機器が選ばれているか
:::

USBハブを通している場合は、パソコン本体のポートに直接つないで試すのもひとつの方法です。USB機器の接続の確認は[USB機器が認識されないときの確認](/articles/usb-device-not-recognized/)でも解説しています。

Macの場合、Appleのサポートでは、==外部の機器を外して内蔵スピーカーで再生する==切り分けが案内されています。システム設定の「サウンド」で出力先を選び、出力音量やミュートも確認しましょう。モニターから音を出している場合は、[モニターから音を出す方法](/articles/monitor-audio-output/)も参考にしてください。

## Windowsのサウンド設定を見直す

ケーブルや出力先に問題がなければ、パソコンの音声の設定を見直します。Microsoftのサポートでは、次の2つが案内されています。

| 設定 | 内容（公式サポートより） | 場所 |
|---|---|---|
| オーディオ拡張機能 | 一部の環境では、音の歪みの原因になることがある。オフにしてから音をテストする | 設定 →「システム」→「サウンド」→ 出力デバイスを選ぶ |
| 既定の形式 | サンプルレートとビット深度の組み合わせを、別の値に変えて試す | 同じ出力デバイスの詳細設定 |

:::point 1つずつ変えて、そのたびに音を確認する
設定を一度にまとめて変えると、どれが効いたのか分からなくなります。==1つ変えたら音を再生して確かめる==ようにしましょう。直らなかった設定は、元に戻しておくと安心です。
:::

Microsoftのサポートでは、Windows Audioのサービスを再起動する方法も紹介されています。まずはパソコン自体を再起動してみるのも手軽な確認です。

## ドライバーを更新・入れ直す

設定を変えても直らない場合は、==オーディオのドライバー==を確認します。Microsoftのサポートでは、デバイスマネージャーの「サウンド、ビデオ、およびゲーム コントローラー」からドライバーを更新する方法が案内されています。

それでも直らない場合は、ドライバーをアンインストールし、==デバイスの製造元のWebサイトから最新版を入れ直す==方法も示されています。ノートパソコンなら、パソコンのメーカーのサポートページで配布されていることが多いです。

アプリやOSの更新の習慣づけは[アプリの更新を習慣にする](/articles/app-update-habits/)で紹介しています。

## Bluetoothのイヤホン・ヘッドホンで途切れるとき

Bluetoothの機器で途切れる場合は、電波や接続の問題であることが多く、別の確認が必要です。Appleのサポートでは、接続が不安定な場合に==ペアリングを解除してから、もう一度ペアリングする==よう案内されています。

:::memo マイクを使うと音質が下がることがある
Appleのサポートによると、Bluetoothのヘッドホンでマイクを使うアプリを開くと、音質や音量が下がったり、ノイズが出たりすることがあります。Web会議でワイヤレスイヤホンを使うときの注意は[ワイヤレスイヤホンでWeb会議](/articles/bluetooth-earbuds-meetings-latency/)で解説しています。
:::

電波干渉やペアリングのやり直し方は[Bluetooth機器がつながらないときの対処](/articles/bluetooth-pairing-trouble/)で詳しくまとめています。

## よくある失敗

:::warn 音の途切れで起こりがちなこと
- **いきなりスピーカーを買い替える**：ケーブルや設定が原因なら、新しい機器でも同じことが起きる
- **設定を一度にたくさん変える**：何が効いたのか分からず、元に戻せなくなる
- **ドライバーを配布元が分からないサイトから入れる**：パソコンや機器のメーカーの公式ページから入れる
- **Web会議の途切れを音声の故障と思い込む**：通信が原因のこともある
:::

## 買い足すならこの順番

:::writer
確認しても直らず、イヤホンジャックやBluetoothまわりが原因らしいときは、接続方式を変えてみるのもひとつの方法です。USB接続の機器なら、パソコンのイヤホンジャックを使わずに音を出せます。
:::

:::product 1|USB接続のヘッドセット|USBヘッドセット 有線 マイク付き
**こんな人に**：Bluetoothやイヤホンジャックで途切れが続く人

- 有線のUSB接続なので、電波の影響を受けない
- マイクも一緒に使え、Web会議にそのまま使える
- 片耳・両耳タイプを選べる

**選ぶときのチェック**：接続端子（USB-A・USB-C）、重さ、ケーブルの長さ
:::

:::product 2|USBオーディオ変換アダプタ|USB オーディオ 変換アダプタ 3.5mm
**こんな人に**：今のイヤホン・スピーカーを、USB経由で使いたい人

- パソコンのイヤホンジャックを使わずに音を出せる
- 3.5mmのプラグをそのまま差して使える
- 小型で、ノートパソコンと一緒に持ち歩きやすい

**選ぶときのチェック**：接続端子、マイク入力の有無、プラグの極数
:::

:::item ロジクール Zone Wired|-|https://www.logitech.com/content/dam/logitech/en_us/video-collaboration/pdf/zone-wired-uc-datasheet.pdf
有線のUSBで接続する、Web会議向けヘッドセットの一例です。

- 重さ：211g
- ドライバー：40mm
- ケーブル長：1.9m、Logi Tuneでサイドトーンを調整できる
:::

## よくある質問

### Q. 再起動すると直るけれど、またすぐ途切れる

一時的な不具合は再起動で直ることがありますが、繰り返すなら設定やドライバーを見直しましょう。オーディオ拡張機能をオフにする、既定の形式を変えるなど、1つずつ試してみてください。

### Q. Web会議のときだけ途切れる

動画などほかの再生で問題がなければ、通信や相手側の環境が原因のこともあります。会議前の確認方法は[Web会議前の音声チェック](/articles/meeting-audio-check/)で紹介しています。

### Q. どこまで試しても直らない

ケーブル・ポート・設定・ドライバーを確認しても直らない場合は、機器やパソコンの故障の可能性もあります。保証の期間を確認し、メーカーのサポートに相談しましょう。

## まとめ

:::summary この記事のポイント
1. まず別の機器・別のポート・別のアプリで試し、どこで起きているかを切り分ける
2. Windowsは、オーディオ拡張機能をオフにし、既定の形式を変えて1つずつ試す
3. 直らなければドライバーをメーカーの最新版に入れ直し、Bluetoothは別の対処をする
:::

音の途切れは、原因の場所が分かれば対処しやすくなります。まずは==別のイヤホンや別のUSBポートで試して、どこで起きているかを確かめる==ことから始めましょう。

[[shop:USBヘッドセット 有線 マイク付き|USBヘッドセットを探す]]

## 参考情報

- Microsoft サポート「Windows でオーディオの歪みやノイズを修正する」：https://support.microsoft.com/ja-jp/windows/hardware/audio/fix-distorted-or-crackling-audio-in-windows
- Microsoft サポート「Windows のサウンドまたはオーディオの問題を修正する」：https://support.microsoft.com/ja-jp/windows/hardware/audio/fix-sound-or-audio-problems-in-windows
- Microsoft サポート「Windows でオーディオ ドライバーを更新する」：https://support.microsoft.com/ja-jp/windows/hardware/audio/update-audio-drivers-in-windows
- Apple サポート「If the internal speakers on your Mac aren't working」：https://support.apple.com/en-us/102411
- Apple サポート「If the sound from your wireless headphones cuts out or is distorted」：https://support.apple.com/en-us/102530
- Apple サポート「If sound quality is reduced when using Bluetooth headphones with your Mac」：https://support.apple.com/en-us/102217
- Logitech「Zone Wired データシート」：https://www.logitech.com/content/dam/logitech/en_us/video-collaboration/pdf/zone-wired-uc-datasheet.pdf
