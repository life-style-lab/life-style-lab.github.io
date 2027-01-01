---
title: スマホの通知をPCで確認する｜スマホ連携の設定
date: 2027-01-01T09:32:00+09:00
category: productivity
description: 作業中にスマホを手に取るたびに集中が切れる人へ。Windowsの「スマートフォン連携」でAndroidの通知をPCに表示する設定、MacでiPhoneの通知を受け取るiPhoneミラーリング、アプリごとに通知を絞る方法、届かないときの確認を公式情報をもとにまとめました。
tags: [スマホ連携, 通知, iPhoneミラーリング, Android, 在宅ワーク]
---

:::reader
仕事中、スマホが鳴るたびに手に取って確認していたら、そのままSNSを見てしまうことがあります。PCの画面でスマホの通知を確認できたら、スマホを触らずに済むと思うんですが…。
:::

:::writer
できますよ！**WindowsならAndroidの通知、MacならiPhoneの通知**を、PCの画面に表示する機能があります。ただし、全部の通知を出すとかえって気が散るので、**必要なアプリだけに絞る**のがコツです。設定を見ていきましょう！
:::

スマホの通知をPCで受け取ると、==スマホを手に取らずに、急ぎの連絡かどうかを確かめられます==。手に取る回数が減れば、そのままほかのアプリを開いてしまうことも減らせます。

この記事では、==Windowsの「スマートフォン連携」とMacの「iPhoneミラーリング」で通知を受け取る設定、アプリごとに通知を絞る方法==を、Microsoft・Appleの公式サポートをもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **Windows×Androidは「スマートフォン連携」**、**Mac×iPhoneは「iPhoneミラーリング」**で、スマホの通知をPCに表示できる
2. **通知はアプリごとに絞る**。Windowsはスマートフォン連携の設定、iPhoneは［設定］→［通知］の「Macに表示」で切り替える
3. **二段階認証のコードなど、PCに表示されない通知もある**（Android 15以降）。大事な確認はスマホ本体でする
:::

## PCでスマホの通知を見るメリット

PCの画面に通知が出ると、==スマホを持ち上げずに、内容を見て急ぎかどうかを判断==できます。

| 場面 | スマホで確認 | PCで確認 |
|---|---|---|
| 仕事中に通知が来た | スマホを手に取る | 画面の通知を見るだけ |
| 急ぎでない通知 | ついでにほかのアプリを開きがち | そのまま作業に戻れる |
| 会議中 | 画面に手を伸ばしてしまう | 通知を絞っておけば気にならない |

ただし、==全部の通知をPCに出すと、PCでも気が散る==ようになります。仕事に関係するアプリ（電話、SMS、仕事用のチャットなど）だけに絞るのがおすすめです。

:::figure スマホの通知がPCに届くまでの流れ
<svg viewBox="0 0 400 280" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="arpn" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<text x="200" y="20" font-size="13" fill="#2b2d2f" text-anchor="middle" font-weight="bold">通知を「絞って」PCに出す</text>
<rect x="15" y="40" width="100" height="120" rx="10" fill="#ffffff" stroke="#b9bfc4"/>
<text x="65" y="62" font-size="12" fill="#2b2d2f" text-anchor="middle" font-weight="bold">スマホ</text>
<text x="65" y="86" font-size="11" fill="#2b2d2f" text-anchor="middle">電話・SMS</text>
<text x="65" y="106" font-size="11" fill="#2b2d2f" text-anchor="middle">仕事のチャット</text>
<text x="65" y="126" font-size="11" fill="#5f6670" text-anchor="middle">SNS・ゲーム</text>
<text x="65" y="146" font-size="11" fill="#5f6670" text-anchor="middle">ショッピング</text>
<rect x="138" y="40" width="124" height="120" rx="6" fill="#eef7f4" stroke="#1f8a70"/>
<text x="200" y="66" font-size="12" fill="#1f8a70" text-anchor="middle" font-weight="bold">アプリごと</text>
<text x="200" y="84" font-size="12" fill="#1f8a70" text-anchor="middle" font-weight="bold">に選ぶ</text>
<text x="200" y="110" font-size="10" fill="#2b2d2f" text-anchor="middle">Windows：</text>
<text x="200" y="124" font-size="10" fill="#2b2d2f" text-anchor="middle">スマートフォン連携</text>
<text x="200" y="142" font-size="10" fill="#2b2d2f" text-anchor="middle">iPhone：Macに表示</text>
<rect x="285" y="40" width="100" height="120" rx="6" fill="#ffffff" stroke="#b9bfc4"/>
<text x="335" y="62" font-size="12" fill="#2b2d2f" text-anchor="middle" font-weight="bold">PC</text>
<text x="335" y="90" font-size="11" fill="#1f8a70" text-anchor="middle">電話・SMS</text>
<text x="335" y="110" font-size="11" fill="#1f8a70" text-anchor="middle">仕事のチャット</text>
<text x="335" y="138" font-size="10" fill="#5f6670" text-anchor="middle">（ほかは出さない）</text>
<line x1="116" y1="100" x2="134" y2="100" stroke="#1f8a70" stroke-width="2" marker-end="url(#arpn)"/>
<line x1="263" y1="100" x2="281" y2="100" stroke="#1f8a70" stroke-width="2" marker-end="url(#arpn)"/>
<rect x="15" y="180" width="370" height="84" rx="8" fill="#ffffff" stroke="#c07a10"/>
<text x="200" y="202" font-size="12" fill="#c07a10" text-anchor="middle" font-weight="bold">PCに出ない通知もある</text>
<text x="200" y="224" font-size="11" fill="#2b2d2f" text-anchor="middle">Android 15以降：二段階認証のコードなど</text>
<text x="200" y="242" font-size="11" fill="#2b2d2f" text-anchor="middle">機密の通知は自動で隠される</text>
<text x="200" y="258" font-size="10" fill="#5f6670" text-anchor="middle">（Microsoftのサポートより）</text>
</svg>
:::

## WindowsとAndroid：スマートフォン連携

Windowsでは、**「スマートフォン連携」**（Phone Link）アプリで、Androidの通知をPCに表示できます。Android側には**「Windows にリンク」**アプリを入れて、PCとつなぎます。つなぎ方は[スマホとPCでファイルを受け渡す](/articles/phone-pc-file-transfer/)でも紹介しています。

Microsoftのサポートによると、アプリごとの通知は、スマートフォン連携の**［設定］→［機能］→［通知］**から**「アプリを表示」**を選んで設定します。それぞれのアプリについて、次のように選べます。

| 設定 | どうなるか |
|---|---|
| 通知フィードに表示 | スマートフォン連携や通知センターに出る |
| バナーも表示 | 画面の隅にポップアップでも出る |
| オフ | PCには出さない |

==一覧に出てくるのは、一度でもPCに通知を送ったアプリ==です。まだ通知が来ていないアプリは、あとから一覧に加わります。通知の「…」のメニューから**「スマートフォンからの通知をオフにする」**を選んで、その場で止めることもできます。

## MacとiPhone：iPhoneミラーリング

Macでは、**iPhoneミラーリング**の機能で、iPhoneの通知をMacに表示できます。Appleのサポートによると、**macOS Sequoia 15以降のMac**（Appleシリコン搭載、またはApple T2チップ搭載）と、**iOS 18以降のiPhone**が必要です。

iPhoneとMacは、**同じApple Accountに二要素認証でサインイン**し、Wi-FiとBluetoothをオンにしておきます。==通知を受け取るとき、iPhoneが近くにある必要はなく、電源が入っていれば届く==とされています。

:::point iPhoneの通知を絞るには
- Macの**［システム設定］→［通知］**の「iPhoneからの通知を許可」で、アプリごとに切り替える
- iPhoneの**［設定］→［通知］**でアプリを選び、**「Macに表示」**をオフにする
- 同じアプリがMacにも入っている場合は、Mac版のアプリの通知だけが届くことがある
- iPhoneで通知を消すと、Macからも消える
:::

## 通知が届かないときの確認

スマートフォン連携で通知が届かなくなったときは、Microsoftのサポートで次のような確認が案内されています。

:::check 通知が届かないときの確認（Windows×Android）
- Androidの**「通知へのアクセス」**で、「Windows にリンク」を一度オフにしてからオンにし直す
- Androidの**バッテリーの最適化**の対象から、「Windows にリンク」を外す（最適化で接続が切れることがある）
- PCとスマホが、スマートフォン連携でつながった状態になっているか
- Android 15以降では、**二段階認証のコードなどの機密の通知は表示されない**。スマホ本体で確かめる
:::

二段階認証のコードは、スマホ本体で確かめる前提で考えておきましょう。二段階認証の設定は[二段階認証の設定](/articles/two-step-verification/)にまとめています。

## よくある失敗

:::warn こんな使い方に注意
- **全部のアプリの通知をPCに出す**：PCでも通知が続き、かえって集中しにくくなる
- **画面共有中に通知が出る**：会議の相手に、私用の通知の内容が見えてしまうことがある
- **会社のPCに、私物のスマホをつなぐ**：会社のルールで認められているか確かめる
- **PCで見られるからとスマホを遠くに置きすぎる**：届かない通知もあるので、大事な連絡はスマホでも確かめる
:::

==画面共有の前には、通知を止める集中モードをオン==にしておくと安心です。集中モードの設定は[通知を減らして集中する設定](/articles/notification-focus-settings/)で紹介しています。

## 買い足すならこの順番

:::writer
通知をPCで確かめるようにしたら、スマホは**手の届かない位置で、充電しながら立てておく**のがおすすめです。画面が見える向きに立てておくと、電話の着信にもすぐ気づけますよ。
:::

:::product 1|スタンド型のワイヤレス充電器|ワイヤレス充電器 スタンド Qi2
**こんな人に**：仕事中、スマホを立てて充電しておきたい人

- 置くだけで充電でき、ケーブルを抜き差しする手間がない
- 立てて置けるので、着信の画面が見やすい
- マグネット式のものは、位置がずれにくい

**選ぶときのチェック**：対応規格（Qi・Qi2）、出力、別に必要な充電器
:::

:::product 2|角度を変えられるスマホスタンド|スマホスタンド 卓上 角度調整
**こんな人に**：机の奥など、手の届きにくい場所にスマホを置きたい人

- 画面が見える角度に調整できる
- 充電ケーブルをつないだまま立てられるものもある
- 折りたためるものは、持ち運びもしやすい

**選ぶときのチェック**：角度の調整範囲、安定感、ケーブルを通せるか
:::

:::item Anker MagGo Wireless Charger (Stand)|-|https://www.ankerjapan.com/products/a25x1
Qi2に対応した、立てて置くスタンド型のワイヤレス充電器の一例です。

- Qi2対応、マグネット式ワイヤレス出力：最大15W（メーカー公式ページより）
- 入力：9V⎓2.5A（同上）
- 給電には25Wの充電器を使うよう案内されている（充電器は別売り）（同上）
:::

## よくある質問

### Q. iPhoneとWindowsの組み合わせでも使えますか？

この記事ではAndroidでの使い方を紹介しました。iPhoneで使えるかどうかや使える機能は、Microsoftの「スマートフォン連携の要件と設定」のページで確かめましょう。スマホの置き場所は[仕事中のスマホの置き場所](/articles/smartphone-place-desk/)で紹介しています。

### Q. 仕事用と私用のスマホがあります。どちらをつなぐべきですか？

仕事の連絡を見逃したくないなら、仕事用のスマホをつなぐのが自然です。2台の使い分けは[仕事用と私用のスマホは分けるべき？](/articles/work-phone-separate/)を参考にしてください。

### Q. 通知の一覧に、設定したいアプリが出てきません。

Microsoftのサポートによると、スマートフォン連携の一覧には、一度でもPCに通知を送ったアプリが表示されます。そのアプリから通知が届いたあとに、もう一度設定を開いてみましょう。

## まとめ

:::summary この記事のまとめ
1. **Windows×Androidはスマートフォン連携、Mac×iPhoneはiPhoneミラーリング**で通知をPCに表示できる
2. **通知はアプリごとに絞る**。仕事に関係するアプリだけを出す
3. **二段階認証のコードなど、PCに出ない通知もある**。大事な確認はスマホ本体でする
:::

まずは、電話と仕事のチャットだけをPCに出す設定から始めてみてください。スマホを手に取る回数が減るだけで、作業に戻りやすくなります。

[[shop:ワイヤレス充電器 スタンド Qi2|スタンド型のワイヤレス充電器を探す]]

## 参考情報

- [スマートフォン連携での通知の設定（Microsoft サポート）](https://support.microsoft.com/ja-jp/windows/apps/phonelink/setting-up-notifications-in-the-phone-link)
- [View and manage mobile notifications on your PC（Microsoft Support）](https://support.microsoft.com/en-us/windows/apps/view-and-manage-mobile-notifications-on-your-pc)
- [スマートフォン連携での通知のトラブルシューティング（Microsoft サポート）](https://support.microsoft.com/ja-jp/windows/apps/phonelink/troubleshooting-notifications-in-the-phone-link)
- [スマートフォン連携の要件と設定（Microsoft サポート）](https://support.microsoft.com/ja-JP/Windows/Apps/PhoneLink/phone-link-requirements-and-setup)
- [iPhone Mirroring: Use your iPhone from your Mac（Apple サポート）](https://support.apple.com/en-us/120421)
- [Manage Live Activities and notifications on Mac（Apple サポート）](https://support.apple.com/en-us/120684)
- [Anker MagGo Wireless Charger (Stand)（Anker 公式）](https://www.ankerjapan.com/products/a25x1)
