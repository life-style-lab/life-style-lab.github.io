---
title: リモートデスクトップで会社のPCを使う｜接続と注意点
date: 2027-01-02T15:32:00+09:00
category: productivity
description: 自宅から会社のPCを操作するリモートデスクトップを使うことになった人へ。しくみとVPNとのちがい、Windowsの「リモート デスクトップ接続」の使い方、接続先のPCで必要な設定、つながらないときの確認、情報を守るための注意点を公式情報をもとにまとめました。
tags: [リモートデスクトップ, テレワーク, Windows, VPN, セキュリティ]
---

:::reader
会社から「自宅のPCから、会社の自分のPCにリモートデスクトップで接続して仕事をしてください」と言われました。画面が映るだけなのか、データはどこに保存されるのか、よく分からなくて不安です…。
:::

:::writer
リモートデスクトップは、**自宅のPCの画面で、会社にあるPCを操作する**しくみです。作業したデータは**会社のPCの側に残る**のが基本なんですよ。しくみと使い方、気をつけたいことを見ていきましょう！
:::

総務省の「テレワークセキュリティガイドライン」では、リモートデスクトップ方式は==オフィスのPCを自宅などから遠隔で操作する方式で、作業したデータはオフィスの側に保存される==と説明されています。手元のPCにデータを残しにくいのが特徴です。

この記事では、==リモートデスクトップのしくみ、Windowsでの使い方、つながらないときの確認、情報を守るための注意点==を、総務省とMicrosoftの公式情報をもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **リモートデスクトップは、会社のPCを遠隔で操作するしくみ**。データは会社のPCの側に保存され、手元のPCには残しにくい
2. **Windowsのリモートデスクトップでは、接続先のPCがWindowsのPro版**である必要がある。接続する側は、Home版でも「リモート デスクトップ接続」で操作できる
3. **接続先のPCは電源を入れたまま、スリープしない設定**にしておく。会社の指定する方法（VPNなど）と設定に従う
:::

## リモートデスクトップのしくみ

リモートデスクトップでは、==会社のPCの画面が自宅のPCに送られてきて、自宅のキーボードやマウスで会社のPCを操作==します。

| 方式（総務省のガイドラインより） | しくみ | データの保存先 |
|---|---|---|
| リモートデスクトップ方式 | オフィスのPCを遠隔で操作する | オフィスのPCの側 |
| 仮想デスクトップ（VDI）方式 | 会社のサーバー上のデスクトップに遠隔でログインする | 会社のサーバーの側 |
| VPN方式 | 手元のPCから会社のネットワークにつなぐ | 手元のPCで作業する（会社のルールによる） |

総務省のガイドラインでは、リモートデスクトップ方式は、==設定によって手元の端末にデータを保存させないことができ、データの管理がしやすい==とされています。VPNについては[在宅ワークのVPNとは？](/articles/vpn-remote-work/)で紹介しています。

:::figure リモートデスクトップのしくみ
<svg viewBox="0 0 400 260" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="arrd" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker><marker id="arrd2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#c07a10"/></marker></defs>
<text x="80" y="24" font-size="13" fill="#2b2d2f" text-anchor="middle" font-weight="bold">自宅</text>
<text x="320" y="24" font-size="13" fill="#2b2d2f" text-anchor="middle" font-weight="bold">会社</text>
<rect x="20" y="40" width="120" height="80" rx="6" fill="#ffffff" stroke="#b9bfc4"/>
<rect x="32" y="52" width="96" height="50" fill="#e6e8ea"/>
<text x="80" y="82" font-size="10" fill="#2b2d2f" text-anchor="middle">会社のPCの画面</text>
<text x="80" y="138" font-size="11" fill="#2b2d2f" text-anchor="middle">自宅のPC</text>
<text x="80" y="154" font-size="10" fill="#5f6670" text-anchor="middle">（キーボード・マウス）</text>
<rect x="260" y="40" width="120" height="80" rx="6" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="320" y="72" font-size="12" fill="#1f8a70" text-anchor="middle" font-weight="bold">会社のPC</text>
<text x="320" y="92" font-size="10" fill="#2b2d2f" text-anchor="middle">データはここに保存</text>
<text x="320" y="106" font-size="10" fill="#2b2d2f" text-anchor="middle">スリープさせない</text>
<line x1="144" y1="66" x2="256" y2="66" stroke="#c07a10" stroke-width="2" marker-end="url(#arrd2)"/>
<text x="200" y="58" font-size="10" fill="#c07a10" text-anchor="middle">操作を送る</text>
<line x1="256" y1="96" x2="144" y2="96" stroke="#1f8a70" stroke-width="2" marker-end="url(#arrd)"/>
<text x="200" y="114" font-size="10" fill="#1f8a70" text-anchor="middle">画面が届く</text>
<rect x="20" y="176" width="360" height="74" rx="8" fill="#ffffff" stroke="#b9bfc4"/>
<text x="200" y="198" font-size="12" fill="#2b2d2f" text-anchor="middle" font-weight="bold">Windowsのリモートデスクトップの場合</text>
<text x="200" y="218" font-size="11" fill="#2b2d2f" text-anchor="middle">接続先（会社のPC）：Windows の Pro 版が必要</text>
<text x="200" y="236" font-size="11" fill="#2b2d2f" text-anchor="middle">接続する側（自宅のPC）：Home 版でも操作できる</text>
</svg>
:::

## Windowsのリモートデスクトップの使い方

Microsoftのサポートによると、Windowsの標準のリモートデスクトップは、==接続先のPCがWindowsのPro版==である必要があります。会社のPCは、情報システム部門が設定していることが多いので、まずは会社の手順書を確かめましょう。

### 接続先（会社のPC）の準備

:::check 接続先のPCで必要なこと（Microsoftのサポートより）
- ［設定］→［システム］→［バージョン情報］で、**エディションがPro**かを確かめる
- ［設定］→［システム］→［リモート デスクトップ］で、**リモートデスクトップをオン**にする
- 表示される**PC名**を控えておく
- 接続に使うアカウントが、**管理者**か、**リモートでアクセスできるユーザー**に追加されているか確かめる
- **スリープや休止状態にならない設定**にしておく（スリープ中のPCにはつなげない）
:::

### 接続する側（自宅のPC）の操作

自宅のPCでは、タスクバーの検索で**「リモート デスクトップ接続」**を開き、控えたPC名を入力して**［接続］**を選び、アカウントでサインインします。Microsoftのサポートでは、Microsoft Storeなどの**「Windows App」**を使う方法も案内されています。

==会社の外から会社のPCにつなぐときは、会社が指定する方法（VPNなど）を先につなぐ==必要があることが多いです。接続の順番は、会社の手順に従いましょう。

## つながらないときの確認

リモートデスクトップがつながらないときは、次の点を順に確かめます。

| 確認すること | 内容 |
|---|---|
| 会社のPCの電源 | 電源が入っていて、スリープになっていないか |
| ネットワーク | 会社が指定するVPNなどに先につないでいるか |
| PC名・アカウント | PC名の入力ミスや、パスワードのまちがいがないか |
| 権限 | 自分のアカウントが、リモートでアクセスできるユーザーに入っているか |
| 自宅の回線 | 回線が不安定だと、画面の表示が遅れたり切れたりする |

画面の動きが遅いときは、自宅の回線を見直すのも1つの方法です。有線でつなぐ方法は[有線LANでWeb会議を安定させる](/articles/wired-lan-home-office/)、スリープの設定は[PCのスリープと電源設定](/articles/pc-sleep-power-settings/)で紹介しています。

## 情報を守るための注意点

リモートデスクトップは手元にデータを残しにくい方式ですが、使い方によっては情報が漏れるおそれもあります。総務省のガイドラインでは、==私用の端末を使う場合は、データの保存を制限・禁止し、利用のルールや端末のセキュリティを確かめる==ことが必要とされています。

:::warn こんな使い方に注意
- **会社のPCのファイルを、自宅のPCにコピーする**：手元にデータが残ってしまう。会社のルールで禁止されていることが多い
- **画面を開いたまま席を離れる**：家族や来客に画面を見られることがある（[離席時の画面ロック](/articles/screen-auto-lock/)）
- **パスワードを自宅のPCに保存したままにする**：ほかの人が自宅のPCから会社のPCに入れてしまう
- **会社に許可されていない方法でつなぐ**：会社が認めた方法・ツールだけを使う
:::

==使い終わったら、リモートデスクトップの接続を切る==ことも忘れずに。会社のPCにサインインしたままにしないようにしましょう。

## 買い足すならこの順番

:::writer
リモートデスクトップでは、会社のPCの画面を自宅の画面に映すので、**自宅の画面が大きいほど作業しやすく**なります。回線が不安定なら、**有線LAN**も検討してみましょう。
:::

:::product 1|24型前後の外部モニター|モニター 24インチ USB-C
**こんな人に**：ノートPCの小さい画面で、会社のPCを操作しにくい人

- 会社のPCの画面を、大きく表示できる
- 文字が小さくなりにくく、資料を読みやすい
- ノートPCとつないで、画面を広く使える

**選ぶときのチェック**：画面サイズと解像度、入力端子、スタンドの高さ調整
:::

:::product 2|USB接続の有線LANアダプター|USB LAN アダプター 有線
**こんな人に**：Wi-Fiが不安定で、リモートデスクトップの画面が止まりやすい人

- LAN端子のないノートPCでも、有線でつなげる
- 無線より通信が安定しやすい
- 1Gbpsに対応したものが多い

**選ぶときのチェック**：PC側の端子（USB-CかUSB-Aか）、対応速度、対応OS
:::

:::item EIZO FlexScan EV2490|-|https://www.eizoglobal.com/products/flexscan/ev2490/
在宅ワーク向けの、24型クラスのモニターの一例です。

- 23.8型、解像度1920×1080（メーカー公式サイトより）
- USB-Cケーブル1本で映像表示とPCへの給電（最大70W）ができる（同上）
- 入力はUSB-C（DisplayPort Alt Mode）、DisplayPort、HDMI（同上）
:::

## よくある質問

### Q. 自宅のPCがWindowsのHome版です。使えますか？

Microsoftのサポートによると、Pro版が必要なのは接続先（会社のPC）の側です。自宅のPCがHome版でも、「リモート デスクトップ接続」で会社のPCに接続できます。会社が別のツールを指定している場合は、その手順に従いましょう。

### Q. Macから会社のWindowsのPCにつなげますか？

Microsoftのサポートでは、Apple App Storeなどで入手できる「Windows App」を使う方法が案内されています。会社が認めている方法かどうかを、先に確かめましょう。

### Q. 会社のPCの電源が切れてしまいました。

リモートデスクトップは、会社のPCの電源が入っていないとつなげません。会社にいる人に電源を入れてもらうか、情報システム部門に相談しましょう。出社できないときの備えとして、停電や再起動のあとの扱いも確かめておくと安心です。

## まとめ

:::summary この記事のまとめ
1. **リモートデスクトップは会社のPCを遠隔で操作するしくみ**で、データは会社の側に保存される
2. **接続先はWindowsのPro版**、接続する側はHome版でも操作できる。接続先はスリープしない設定にする
3. **会社の指定する方法とルールに従い**、ファイルのコピーや画面の出しっぱなしに気をつける
:::

リモートデスクトップを使いはじめる前に、会社の手順書で「つなぐ順番」と「してはいけないこと」を一度確かめてみてください。それだけで、つながらないトラブルと情報の持ち出しの心配を減らせます。

[[shop:モニター 24インチ USB-C|USB-C対応のモニターを探す]]

## 参考情報

- [How to use Remote Desktop（Microsoft Support）](https://support.microsoft.com/en-us/windows/how-to-use-remote-desktop-5fe128d5-8fb1-7a23-3b8a-41e636865e8c)
- [リモート デスクトップ クライアントに関する FAQ（Microsoft Learn）](https://learn.microsoft.com/ja-jp/windows-server/remote/remote-desktop-services/remotepc/remote-pc-connections-faq)
- [テレワークセキュリティガイドライン 第5版（総務省）](https://www.soumu.go.jp/main_content/000752925.pdf)
- [テレワークセキュリティガイドライン 第4版（総務省）](https://www.soumu.go.jp/main_content/000545372.pdf)
- [設定解説資料（Windows リモートデスクトップ）（総務省）](https://www.soumu.go.jp/main_content/001053551.pdf)
- [EIZO FlexScan EV2490（EIZO 公式）](https://www.eizoglobal.com/products/flexscan/ev2490/)
