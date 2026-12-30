---
title: スマホをWebカメラとして使う｜連係カメラと注意点
date: 2026-12-31T06:32:00+09:00
category: lighting
description: PCのカメラの画質が気になる、カメラが壊れた、という人へ。iPhoneをMacのWebカメラにする連係カメラ、AndroidをWindowsの接続済みカメラにする方法、PixelをUSBでWebカメラにする方法、置き方と注意点を公式情報をもとにまとめました。
tags: [Webカメラ, 連係カメラ, スマホ, Web会議, iPhone]
---

:::reader
ノートPCのカメラは画質がいまひとつで、顔が暗く映ってしまいます。手元のスマホのほうがきれいに撮れるので、Web会議のカメラにできたらいいなと思うんですが…。
:::

:::writer
できますよ！今は**スマホをPCのWebカメラとして使う機能**が、Apple・Microsoft・Googleから用意されています。組み合わせごとに条件がちがうので、使えるかどうかと、置き方のコツを見ていきましょう！
:::

スマホのカメラは、==専用のアプリを入れなくても、OSの機能でWebカメラとして使える==組み合わせが増えています。新しくWebカメラを買う前に、手元のスマホで試せるかを確かめてみましょう。

この記事では、==iPhone×Macの連係カメラ、Android×Windowsの接続済みカメラ、PixelのUSBウェブカメラ==の条件と使い方を、各社の公式情報をもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **iPhone×Macは連係カメラ**（macOS Ventura 13以降）。iPhoneを横向きに固定し、背面カメラを自分に向ける
2. **Android×Windowsは「接続済みカメラとして使用」**（Windows 11とAndroid 10以降）。**Pixelは、USBでつないで「ウェブカメラ」を選ぶ**方法もある
3. **スマホは目の高さに、しっかり固定**する。会議中の着信や通知、電池の減りにも気をつける
:::

## 組み合わせ別の使える方法

まずは、手元のスマホとPCの組み合わせで、使える方法を確かめましょう。

| スマホ × PC | 方法 | 主な条件 |
|---|---|---|
| iPhone × Mac | 連係カメラ | macOS Ventura 13以降、同じApple Accountで二要素認証 |
| Android × Windows | 接続済みカメラとして使用 | Windows 11、Android 10以降、「Windows にリンク」アプリ |
| Pixel × PC | USBでウェブカメラ | データ転送に対応したUSBケーブル、PCがUVCに対応 |

==どの方法も、OSやアプリのバージョンで使えるかどうかが決まります==。うまくいかないときは、まずスマホとPCを最新の状態に更新しましょう。

## iPhoneとMac：連係カメラ

Appleのサポートによると、連係カメラは**macOS Ventura 13以降のMac**で使えます。iPhoneとMacは、**同じApple Accountに二要素認証でサインイン**しておく必要があります。

iPhoneの［設定］→［一般］→［AirPlayと連係］（AirPlayとContinuity）で、連係カメラがオンになっているかを確かめます。初めからオンになっているのが通常です。

:::check 連係カメラを使う前の確認
- iPhoneとMacの**BluetoothとWi-Fiがオン**か
- 機器どうしが**約10メートル以内**にあるか
- iPhoneが**インターネット共有をしていない**か、Macもインターネットを共有していないか
- 無線で使うときは、Macで**AirPlayやSidecarを使っていない**か
- USBでつなぐときは、iPhoneで**このMacを信頼**しているか
:::

iPhoneは、**横向き**にして、Macの近くに**しっかり固定**し、==背面カメラを自分に向けて==置きます。会議アプリのカメラの選択で、iPhoneを選べば使えます。

### センターフレームとデスクビュー

iPhone 11以降（iPhone SEを除く）を使うと、**センターフレーム**（動いても顔を中央に映す機能）が使えます。自動で映す範囲を調整する仕組みは[Webカメラの自動フレーミング](/articles/webcam-auto-framing/)でも紹介しています。

**デスクビュー**を使うと、顔と机の上を同時に映せます。対象はiPhone 11以降（iPhone 16eとiPhone SEを除く）です。手元の資料を映す方法は[書画カメラの選び方](/articles/document-camera-meetings/)も参考にしてください。

## AndroidとWindows：接続済みカメラ

Microsoftのサポートによると、**Windows 11とAndroid 10以降**の組み合わせで、Androidのカメラを**接続済みカメラ**として使えます。Android側には「Windows にリンク」アプリが必要です。

設定は、PCの**［設定］→［Bluetooth とデバイス］→［モバイル デバイス］**を開き、［デバイスの管理］で**「接続済みカメラとして使用」**をオンにします。まだつないでいないスマホは、表示されるQRコードを読み取って追加します。

==スマホにカメラの許可の通知が出ないときは、スマホの設定で「Windows にリンク」のカメラの権限をオン==にするよう案内されています。

## Pixel：USBでウェブカメラにする

Googleのヘルプによると、PixelはUSBでPCにつなぐだけでウェブカメラとして使えます。**データ転送に対応したUSBケーブル**でつなぎ、スマホに出る「このデバイスを USB で充電中」の通知をタップして、**「ウェブカメラ」**を選びます。

使えるのは、**UVC（USB Video Class）に対応した機器**です。ウェブカメラとして使っている間も充電されます。ただし、==スマホでカメラを使うアプリを開くと、映像の配信は一時停止==します。

:::memo ほかのAndroidでも使える？
コミュニティでは、Android 14以降の一部の機種でも同じようにUSBでウェブカメラにできるという報告があります。ただし、機種によっては使えないこともあるので、メーカーのサポート情報を確かめましょう。
:::

## スマホを置くときのコツ

スマホのカメラは、**置き方しだいで映りが大きく変わります**。目の高さに近い位置に、ぐらつかないように固定しましょう。

:::figure スマホをWebカメラにするときの置き方
<svg viewBox="0 0 400 290" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="arpw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<text x="200" y="20" font-size="13" fill="#2b2d2f" text-anchor="middle" font-weight="bold">横から見た置き方</text>
<circle cx="320" cy="92" r="18" fill="#ffffff" stroke="#2b2d2f" stroke-width="1.5"/>
<line x1="320" y1="110" x2="320" y2="180" stroke="#2b2d2f" stroke-width="2"/>
<rect x="300" y="180" width="50" height="10" fill="#b9bfc4"/>
<text x="320" y="64" font-size="11" fill="#2b2d2f" text-anchor="middle">自分</text>
<rect x="40" y="200" width="200" height="10" fill="#b9bfc4"/>
<line x1="60" y1="210" x2="60" y2="270" stroke="#b9bfc4" stroke-width="4"/>
<line x1="220" y1="210" x2="220" y2="270" stroke="#b9bfc4" stroke-width="4"/>
<text x="140" y="228" font-size="11" fill="#5f6670" text-anchor="middle">机</text>
<rect x="110" y="140" width="12" height="60" fill="#e6e8ea" stroke="#5f6670"/>
<text x="90" y="186" font-size="11" fill="#5f6670" text-anchor="end">PC画面</text>
<line x1="125" y1="106" x2="125" y2="200" stroke="#2b2d2f" stroke-width="2"/>
<rect x="120" y="78" width="10" height="28" rx="2" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="100" y="92" font-size="11" fill="#1f8a70" text-anchor="end">スマホ</text>
<text x="100" y="108" font-size="11" fill="#1f8a70" text-anchor="end">（横向き）</text>
<line x1="136" y1="92" x2="296" y2="92" stroke="#1f8a70" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#arpw)"/>
<text x="215" y="84" font-size="11" fill="#1f8a70" text-anchor="middle">目の高さに近づける</text>
<text x="215" y="112" font-size="11" fill="#2b2d2f" text-anchor="middle">背面カメラを自分に向ける</text>
<text x="200" y="285" font-size="11" fill="#5f6670" text-anchor="middle">スタンドやマウントで、ぐらつかないように固定する</text>
</svg>
:::

カメラが下にあると、見下ろすような映り方になりがちです。高さの目安は[Web会議のカメラ位置と目線](/articles/eye-level-camera-position/)、顔を明るく映すコツは[Web会議で顔を明るく映す方法](/articles/webcam-and-lighting-for-meetings/)にまとめています。

## よくある失敗

:::warn こんな使い方に注意
- **スマホを手で持ったり、立てかけたりする**：映像が揺れたり、倒れたりする
- **会議中の着信や通知をそのままにする**：通知の音や表示で会議がさえぎられることがある
- **電池の残りを確かめない**：無線で使う長い会議では、電池が足りなくなることがある
- **会社のルールを確かめない**：会社のPCでは、私物のスマホをつなぐことが禁止されている場合がある
:::

==スマホをカメラにすると、会議中はスマホを電話やチャットに使いにくくなります==。会議の前に、通知を切る設定や集中モードをオンにしておきましょう。

## 買い足すならこの順番

:::writer
スマホをWebカメラにするなら、いちばん大事なのは**しっかり固定できるスタンド**です。毎日使うなら、充電しながら使える置き方も考えておきましょう。
:::

:::product 1|PCの上やモニターに付けるスマホ用マウント|スマホ マウント ノートパソコン 連係カメラ
**こんな人に**：ノートPCの画面の上に、スマホを目の高さで固定したい人

- 画面の上に付けると、カメラを目の高さに近づけやすい
- 横向き・縦向きに回せるものは、連係カメラやデスクビューにも使いやすい
- 使わないときは外して持ち運べる

**選ぶときのチェック**：対応するスマホ（MagSafeか、はさむタイプか）、PCの画面の厚み、向きを変えられるか
:::

:::product 2|高さを変えられる卓上スマホスタンド|スマホスタンド 卓上 高さ調整
**こんな人に**：外付けモニターを使っていて、机の上にスマホを置きたい人

- 高さを変えられるものは、目の高さに合わせやすい
- 充電ケーブルをつないだまま置けるものもある
- 重さのある台座は、倒れにくい

**選ぶときのチェック**：高さの調整幅、スマホを横向きに置けるか、台座の安定感
:::

:::item Belkin iPhone Mount with MagSafe for Mac Notebooks（MMA006）|-|https://www.belkin.com/p/iphone-mount-with-magsafe-for-mac-notebooks/MMA006btWH.html
MacBookの画面の上にiPhoneを付ける、連係カメラ向けマウントの一例です。

- MagSafeに対応したiPhone（iPhone 12以降）に対応（メーカー公式サイトより）
- iPhoneを横向き・縦向きに回して使える（同上）
- 折りたたみ式の脚でMacBookの画面の上に載せる。Mac側にケースを付けての使用は推奨されていない（メーカー公式FAQより）
:::

## よくある質問

### Q. 画質は、普通のWebカメラより良くなりますか？

スマホの背面カメラを使うので、内蔵カメラより映りがよくなることがあります。ただし、映りは明るさや置き方にも左右されるので、照明もあわせて整えましょう。画質を決める要素は[Webカメラは1080pと4Kどちらが必要？](/articles/webcam-resolution-choice/)で解説しています。

### Q. 会議アプリで、スマホのカメラが選べません。

まず、スマホとPCが条件を満たしているか、同じアカウントでサインインしているかを確かめます。Windowsの接続済みカメラでは、スマホ側で「Windows にリンク」のカメラの権限がオンになっているかも確認しましょう。

### Q. 会社のPCでも使えますか？

会社のPCでは、Bluetoothや私物のスマホの接続が制限されている場合があります。使う前に、会社のルールや管理者の案内を確かめましょう。

## まとめ

:::summary この記事のまとめ
1. **iPhone×Macは連係カメラ**、**Android×Windowsは接続済みカメラ**、**PixelはUSBでウェブカメラ**として使える
2. **条件（OSのバージョン・アカウント・ケーブル）**を満たしているかを先に確かめる
3. **スマホは横向きで目の高さに固定**し、会議中の通知と電池にも気をつける
:::

新しいWebカメラを買う前に、まずは手元のスマホで一度試してみてください。うまく映るなら、あとはしっかり固定できるスタンドを用意するだけで、毎日の会議に使えます。

[[shop:スマホ マウント ノートパソコン 連係カメラ|スマホ用のマウントを探す]]

## 参考情報

- [Continuity Camera: Use iPhone as a webcam for Mac（Apple サポート）](https://support.apple.com/en-us/102546)
- [Use Center Stage to keep you centered in the camera frame（Apple サポート）](https://support.apple.com/en-us/111102)
- [Macでデスクビューを使用する（Apple サポート）](https://support.apple.com/ja-jp/guide/mac-help/mchl06927be8/mac)
- [Manage Mobile devices in Windows（Microsoft Support）](https://support.microsoft.com/en-us/windows/apps/phonelink/manage-mobile-devices-in-windows)
- [Google Pixel をウェブカメラとして使用する（Pixel カメラ ヘルプ）](https://support.google.com/pixelcamera/answer/14274129?hl=ja)
- [Belkin iPhone Mount with MagSafe for Mac Notebooks（Belkin 公式）](https://www.belkin.com/p/iphone-mount-with-magsafe-for-mac-notebooks/MMA006btWH.html)
- [Belkin MMA006 FAQs（Belkin 公式サポート）](https://www.belkin.com/support-article/?articleNum=335168)
