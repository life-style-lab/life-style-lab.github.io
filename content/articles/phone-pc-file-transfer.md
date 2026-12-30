---
title: スマホとPCでファイルを受け渡す｜写真や資料を送る方法
date: 2026-12-30T18:32:00+09:00
category: productivity
description: スマホで撮った写真や資料を、自分あてにメールしてPCに移している人へ。AirDrop、Quick Share、スマホ連携、USBケーブル、クラウドの使い分けと、受け取ったファイルの保存先、つながらないときの確認を公式情報をもとにまとめました。
tags: [スマホ, ファイル転送, AirDrop, Quick Share, スマホ連携]
---

:::reader
スマホで撮ったホワイトボードの写真をPCに移したいとき、いつも自分あてにメールしています。もっと簡単な方法はありませんか？
:::

:::writer
自分あてのメールは手軽ですが、枚数が多いと大変ですよね。スマホとPCの**組み合わせに合った方法**を選ぶと、数回の操作で受け渡せます。iPhone・Android・Windows・Macの組み合わせごとに整理しましょう！
:::

スマホとPCのファイルの受け渡しは、==「どのスマホと、どのPCか」で使える方法が変わります==。近くにある機器どうしなら、無線でそのまま送れる方法があります。

この記事では、==AirDrop・Quick Share・スマホ連携・USBケーブル・クラウドの使い分けと、つながらないときの確認==を、Apple・Google・Microsoftの公式情報をもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **iPhoneとMacはAirDrop**、**AndroidとWindowsはQuick Shareかスマホ連携**で、近くの機器に無線で送れる
2. **iPhoneとWindowsは、USBケーブルかクラウド**で受け渡すのが基本。Windowsでは「Apple Devices」アプリを使う
3. **無線で送れないときは、Wi-FiとBluetoothがオンか、機器が近くにあるか**を確かめる。仕事のファイルは会社のルールも確認する
:::

## 組み合わせ別の早見表

まずは、手元のスマホとPCの組み合わせで、使える方法を確かめましょう。

| スマホ × PC | 無線で送る方法 | そのほかの方法 |
|---|---|---|
| iPhone × Mac | AirDrop | USBケーブル、iCloud Drive |
| Android × Windows | Quick Share、スマホ連携 | USBケーブル、クラウド |
| iPhone × Windows | （標準の無線送信はなし） | USBケーブル＋Apple Devices、クラウド |
| Android × Mac | （標準の無線送信はなし） | クラウド、USBケーブル（別のアプリが必要な場合あり） |

==どの組み合わせでも使えるのは、クラウドストレージ==です。スマホのアプリでアップロードして、PCで開けば受け渡せます。

:::figure スマホとPCの組み合わせで選ぶ受け渡しの方法
<svg viewBox="0 0 400 290" xmlns="http://www.w3.org/2000/svg">
<text x="200" y="20" font-size="13" fill="#2b2d2f" text-anchor="middle" font-weight="bold">近くの機器に送る方法</text>
<text x="150" y="44" font-size="12" fill="#5f6670" text-anchor="middle">Mac</text>
<text x="300" y="44" font-size="12" fill="#5f6670" text-anchor="middle">Windows</text>
<text x="40" y="94" font-size="12" fill="#5f6670" text-anchor="middle">iPhone</text>
<text x="40" y="184" font-size="12" fill="#5f6670" text-anchor="middle">Android</text>
<rect x="80" y="54" width="140" height="80" rx="8" fill="#eef7f4" stroke="#1f8a70"/>
<text x="150" y="88" font-size="13" fill="#1f8a70" text-anchor="middle" font-weight="bold">AirDrop</text>
<text x="150" y="108" font-size="11" fill="#2b2d2f" text-anchor="middle">約10m以内</text>
<rect x="230" y="54" width="140" height="80" rx="8" fill="#ffffff" stroke="#b9bfc4"/>
<text x="300" y="84" font-size="12" fill="#2b2d2f" text-anchor="middle" font-weight="bold">USBケーブル</text>
<text x="300" y="102" font-size="11" fill="#2b2d2f" text-anchor="middle">＋Apple Devices</text>
<text x="300" y="120" font-size="11" fill="#5f6670" text-anchor="middle">またはクラウド</text>
<rect x="80" y="144" width="140" height="80" rx="8" fill="#ffffff" stroke="#b9bfc4"/>
<text x="150" y="178" font-size="12" fill="#2b2d2f" text-anchor="middle" font-weight="bold">クラウド</text>
<text x="150" y="198" font-size="11" fill="#5f6670" text-anchor="middle">（標準の無線送信なし）</text>
<rect x="230" y="144" width="140" height="80" rx="8" fill="#eef7f4" stroke="#1f8a70"/>
<text x="300" y="174" font-size="13" fill="#1f8a70" text-anchor="middle" font-weight="bold">Quick Share</text>
<text x="300" y="194" font-size="11" fill="#2b2d2f" text-anchor="middle">スマホ連携</text>
<text x="300" y="212" font-size="10" fill="#5f6670" text-anchor="middle">Win 11＋Android 10以降</text>
<rect x="20" y="238" width="360" height="40" rx="8" fill="#ffffff" stroke="#1f8a70"/>
<text x="200" y="262" font-size="12" fill="#2b2d2f" text-anchor="middle">どの組み合わせでも：<tspan fill="#1f8a70" font-weight="bold">クラウドストレージ</tspan></text>
</svg>
:::

## iPhoneとMac：AirDropで送る

iPhoneとMacの組み合わせなら、**AirDrop**が手軽です。iPhoneでは、写真やファイルの共有ボタンからAirDropを選び、送り先のMacをタップします。

受け取る側の設定は「連絡先のみ」か「すべての人（10分間のみ）」から選びます。Appleのサポートによると、==「すべての人（10分間のみ）」は10分たつと元の設定に戻ります==。

:::check AirDropが使えないときの確認
- 送る側と受け取る側の両方で、**Wi-FiとBluetoothがオン**か
- 機器どうしが**約10メートル以内**にあるか
- 受け取る側の設定が**受信しない**になっていないか
:::

## AndroidとWindows：Quick Shareかスマホ連携

AndroidとWindowsの組み合わせでは、Googleの**Quick Share**か、Microsoftの**スマホ連携**を使えます。

| 方法 | 必要なもの | 受け取ったファイルの保存先 |
|---|---|---|
| Quick Share | PCにWindows用Quick Shareアプリ（64ビット版のWindows 10以降） | PCの「ダウンロード」内の「Quick Share」フォルダ |
| スマホ連携 | Windows 11とAndroid 10以降、Androidに「Windows にリンク」アプリ | PCの「ダウンロード」内の「Phone Link」フォルダ |

Quick Shareは、Googleのヘルプによると、==受け取る側が承認すると転送が始まります==。機器がBluetoothの届く範囲にあり、Wi-Fiがオンになっていることが条件です。

スマホ連携では、Androidの共有メニューから「Windows にリンク」→「PC に送信」を選びます。Microsoftのサポートでは、==クラウドに保存されたファイルは、ファイルそのものではなくリンクが共有される==と説明されています。

## iPhoneとWindows：USBケーブルかクラウド

iPhoneからWindowsに写真を移すときは、Appleのサポートでは**USBケーブルでつなぐ方法**が案内されています。Microsoft Storeから**Apple Devices**アプリを入れ、iPhoneをつないでロックを解除し、iPhoneに出た確認で**「信頼」または「許可」**をタップします。

写真の取り込みには、Windowsの**フォト**アプリを使います。==iCloud写真をオンにしている場合は、先に元の高解像度の写真をiPhoneにダウンロード==しておく必要があります。

:::memo Windowsで写真が開けないときは
Appleのサポートによると、iPhoneの［設定］→［カメラ］→［フォーマット］で「互換性優先」を選ぶと、そのあとに撮る写真はJPEG形式で保存されます。Windowsで扱いやすい形式にしたいときの方法です。
:::

## USBケーブルで受け渡すときの注意

Androidは、USBケーブルでPCにつないだあと、**スマホの通知からUSBの使い方を「ファイル転送」に切り替える**機種が多くあります。表示の名前は、機種やAndroidのバージョンによってちがいます。

USBケーブルには、**充電だけで、データを送れないもの**があります。PCがスマホを認識しないときは、ケーブルを替えてみましょう。ケーブルの見分け方は[USB-Cケーブルの選び方](/articles/usb-c-cable-types/)、そのほかの確認は[USB機器が認識されないときの確認](/articles/usb-device-not-recognized/)にまとめています。

## よくある失敗

:::warn こんな受け渡しに注意
- **AirDropを「すべての人」のままにする**：知らない人から送られてくることがある
- **会社のPCに、ルールにないアプリを入れる**：Quick Shareなどを入れる前に、会社の決まりを確かめる
- **仕事のファイルを個人のクラウドに置く**：情報の持ち出しのルールに反することがある
- **受け取ったファイルを探せない**：保存先のフォルダ（「ダウンロード」など）を先に確かめておく
:::

==自分あてのメールは、送ったファイルがメールに残り続ける==点にも気をつけましょう。重い写真を送るときは、[画像のサイズを小さくする](/articles/image-resize-send/)方法も役立ちます。

## 買い足すならこの順番

:::writer
無線で送れない組み合わせや、写真や動画がたくさんあるときは、**データを送れるUSBケーブル**が1本あると安心です。スマホとPCの端子に合わせて選びましょう。
:::

:::product 1|データ転送に対応したUSB-Cケーブル|USB-C ケーブル データ転送
**こんな人に**：スマホとPCをケーブルでつないで、写真やファイルを移したい人

- 充電だけでなく、データも送れるものを選べば、PCがスマホを認識できる
- 机の上で使うなら、1〜2mの長さが取り回しやすい
- 両端がUSB-Cのものと、片方がUSB-Aのものがある

**選ぶときのチェック**：データ転送に対応しているか、転送の規格、PC側の端子
:::

:::product 2|スマホとPCの両方に差せるUSBメモリ|USBメモリ Type-C Type-A 両対応
**こんな人に**：ネットにつながない場所でも、スマホとPCでファイルを受け渡したい人

- Type-CとType-Aの両方の端子があるものは、スマホにもPCにも差せる
- 通信量を気にせず、大きいファイルを移せる
- 仕事で使うなら、暗号化に対応したものも選べる

**選ぶときのチェック**：スマホの端子と対応状況、容量、紛失したときの対策
:::

:::item Apple 240W USB-C充電ケーブル（2 m）|-|https://www.apple.com/jp/shop/product/myqt3fe/a/240w-usb-c%E5%85%85%E9%9B%BB%E3%82%B1%E3%83%BC%E3%83%96%E3%83%AB2-m
両端がUSB-Cの、充電とデータ転送に使えるケーブルの一例です。

- 最大240Wの充電に対応（メーカー公式ページより）
- USB 2の速度でデータを転送できる（同上）
- 編み込みのデザイン。電源アダプタは別売り（同上）
:::

## よくある質問

### Q. 一度にたくさんの写真を送るなら、どの方法がいいですか？

近くの機器どうしなら、AirDropやQuick Shareでまとめて選んで送れます。数が多いときや時間がかかるときは、USBケーブルでつなぐ方法も検討しましょう。

### Q. 会社のPCでも使えますか？

会社のPCでは、アプリのインストールやBluetoothの利用が制限されていることがあります。使う前に、会社のルールや管理者の案内を確かめましょう。

### Q. クラウドを使うときの注意はありますか？

仕事のファイルは、会社が指定するクラウドを使いましょう。選び方は[仕事用クラウドストレージの選び方](/articles/cloud-storage-choice/)で紹介しています。

## まとめ

:::summary この記事のまとめ
1. **iPhone×MacはAirDrop、Android×WindowsはQuick Shareかスマホ連携**で無線で送れる
2. **iPhone×Windowsは、USBケーブル＋Apple Devicesかクラウド**が基本
3. **送れないときは、Wi-Fi・Bluetooth・距離・ケーブル**を確かめ、仕事のファイルは会社のルールに従う
:::

自分あてのメールをやめて、組み合わせに合った方法を1つ決めておくと、受け渡しがぐっと楽になります。ケーブルでつなぐなら、データを送れるものを1本用意しておきましょう。

[[shop:USB-C ケーブル データ転送|データ転送に対応したUSB-Cケーブルを探す]]

## 参考情報

- [Use AirDrop on iPhone to send items to nearby Apple devices（Apple サポート）](https://support.apple.com/guide/iphone/use-airdrop-to-send-items-iphcd8b9f0af/ios)
- [How to use AirDrop on your iPhone or iPad（Apple サポート）](https://support.apple.com/en-us/119857)
- [Use AirDrop to send items to nearby Apple devices（Mac ユーザガイド）](https://support.apple.com/guide/mac-help/use-airdrop-to-send-items-to-nearby-devices-mh35868/mac)
- [Quick Share を使用して Android と Windows の間でファイルを共有する（Android ヘルプ）](https://support.google.com/android/answer/13801258?hl=ja)
- [デバイス間でコンテンツをシームレスに転送する（Microsoft サポート）](https://support.microsoft.com/ja-jp/windows/apps/phonelink/seamlessly-transfer-content-between-your-devices)
- [Transfer photos from your iPhone or iPad（Apple サポート）](https://support.apple.com/en-us/120267)
- [240W USB-C充電ケーブル（2 m）（Apple 公式）](https://www.apple.com/jp/shop/product/myqt3fe/a/240w-usb-c%E5%85%85%E9%9B%BB%E3%82%B1%E3%83%BC%E3%83%96%E3%83%AB2-m)
