---
title: 削除したファイルを元に戻す｜ごみ箱とクラウドの復元
date: 2026-12-29T21:32:00+09:00
category: productivity
description: 大事なファイルをうっかり消してしまった人へ。WindowsとMacのごみ箱から戻す方法、OneDrive・Googleドライブのごみ箱の保存期間（30日など）と復元の手順、Time Machineからの復元、消してしまう前にしておきたい備えを公式サポートをもとにまとめました。
tags: [ファイル復元, ごみ箱, OneDrive, Googleドライブ, バックアップ]
---

:::reader
フォルダを整理していたら、必要なファイルまで消してしまいました…。ごみ箱も空にした気がします。もう戻せないんでしょうか？
:::

:::writer
まずは落ち着いて、**どこから消したのか**を思い出してみましょう。パソコンのごみ箱、クラウドのごみ箱、バックアップなど、戻せる場所がいくつかあります。確認する順番を見ていきましょう！
:::

削除したファイルは、==すぐに完全に消えるとは限りません==。パソコンやクラウドには、一定の期間ファイルを残しておく「ごみ箱」があります。

この記事では、==パソコンのごみ箱、OneDrive・Googleドライブのごみ箱、バックアップからの復元のしかた==を、Microsoft・Google・Appleの公式サポートをもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **まずパソコンのごみ箱を確認する**。Macはごみ箱で項目を選んで「戻す」で元の場所に戻せる
2. **クラウドで消したファイルは、クラウドのごみ箱から戻す**。OneDriveの個人用アカウントとGoogleドライブは削除から30日以内が目安
3. **ごみ箱から消えていたら、バックアップ（Time Machineなど）から戻す**。日ごろからバックアップをとっておくことが大切
:::

## どこから消したかで探す場所が変わる

ファイルを探す場所は、==どこに保存していたファイルを、どう消したか==で変わります。

| 消したファイル | まず探す場所 |
|---|---|
| パソコンの中のファイル | パソコンのごみ箱 |
| OneDriveやGoogleドライブのファイル | クラウドのごみ箱（Webの画面） |
| ごみ箱を空にした・完全に削除した | バックアップ（Time Machineなど） |
| 上書きして内容が変わった | バージョン履歴 |

上書きしてしまった場合の戻し方は[ファイルの自動保存とバージョン履歴](/articles/autosave-version-history/)で解説しています。

:::figure 削除したファイルを探す順番
<svg viewBox="0 0 400 290" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="ar109" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<g font-size="11" fill="#2b2d2f">
<rect x="20" y="12" width="250" height="50" rx="5" fill="#eef7f4" stroke="#1f8a70" stroke-width="2"/>
<text x="32" y="32" font-weight="bold" fill="#1f8a70">① パソコンのごみ箱</text>
<text x="32" y="50" font-size="10">選んで「元に戻す」「戻す」</text>
<line x1="145" y1="62" x2="145" y2="78" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar109)"/>
<text x="152" y="74" font-size="10" fill="#5f6670">ない</text>
<rect x="20" y="82" width="250" height="50" rx="5" fill="#ffffff" stroke="#1f8a70"/>
<text x="32" y="102" font-weight="bold">② クラウドのごみ箱</text>
<text x="32" y="120" font-size="10">OneDriveなど：Webの画面から復元</text>
<line x1="145" y1="132" x2="145" y2="148" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar109)"/>
<text x="152" y="144" font-size="10" fill="#5f6670">ない</text>
<rect x="20" y="152" width="250" height="50" rx="5" fill="#ffffff" stroke="#1f8a70"/>
<text x="32" y="172" font-weight="bold">③ バックアップ</text>
<text x="32" y="190" font-size="10">Time Machine・外付けドライブなど</text>
<line x1="145" y1="202" x2="145" y2="218" stroke="#1f8a70" stroke-width="2" marker-end="url(#ar109)"/>
<text x="152" y="214" font-size="10" fill="#5f6670">ない</text>
<rect x="20" y="222" width="250" height="50" rx="5" fill="#ffffff" stroke="#c07a10" stroke-width="2"/>
<text x="32" y="242" font-weight="bold" fill="#c07a10">④ 会社の担当者に相談</text>
<text x="32" y="260" font-size="10">共有フォルダや会社のアカウントの場合</text>
<rect x="286" y="12" width="100" height="190" rx="6" fill="#ffffff" stroke="#b9bfc4"/>
<text x="336" y="34" text-anchor="middle" font-size="10" font-weight="bold">ごみ箱の</text>
<text x="336" y="48" text-anchor="middle" font-size="10" font-weight="bold">保存期間の目安</text>
<text x="296" y="74" font-size="10">OneDrive</text>
<text x="296" y="90" font-size="10">個人：30日</text>
<text x="296" y="106" font-size="10">職場：93日</text>
<text x="296" y="132" font-size="10">Googleドライブ</text>
<text x="296" y="148" font-size="10">30日</text>
<text x="296" y="180" font-size="10" fill="#5f6670">設定で変わる</text>
<text x="296" y="194" font-size="10" fill="#5f6670">ことがある</text>
</g>
</svg>
:::

## パソコンのごみ箱から戻す

パソコンの中のファイルを消した場合は、まず==ごみ箱==を確認しましょう。

| OS | 戻し方 |
|---|---|
| Windows | デスクトップの「ごみ箱」を開き、戻したいファイルを右クリックして「元に戻す」を選ぶ |
| Mac | Dockの「ゴミ箱」を開き、項目をドラッグして外に出すか、選んで「ファイル」→「戻す」を選ぶ（Appleのサポートより） |

:::warn ごみ箱を空にすると、そこからは戻せない
Appleのサポートでは、ゴミ箱を空にした項目は完全に削除されると説明されています。Windowsのごみ箱も、空にしたり、自動で削除される設定にしていたりすると戻せません。ごみ箱を自動で空にする設定については[PCのストレージ容量が足りないときの対処](/articles/disk-space-cleanup/)で解説しています。
:::

## OneDriveのごみ箱から戻す

Microsoftのサポートによると、OneDriveで削除したファイルは、==OneDriveのごみ箱==に一定の期間残ります。

| 項目 | 内容（公式サポートより） |
|---|---|
| 個人用のアカウント | 削除してから30日以内のファイルやフォルダーを戻せる |
| 職場・学校のアカウント | 削除してから93日以内に戻せる（管理者が保持の設定を変えていない場合） |
| 戻し方 | ブラウザでOneDriveのごみ箱を開き、ファイルを選んで「復元」 |
| 注意 | ごみ箱から完全に削除したファイルは戻せない。ごみ箱がいっぱいになると、古いものから自動で削除されることがある |

:::memo クラウドで消したファイルは、パソコンのごみ箱にないことも
Microsoftのサポートでは、クラウドから削除したファイル（オンラインのみのファイルを含む）は、==パソコンのごみ箱には表示されない==と説明されています。OneDriveのファイルを消した場合は、ブラウザでOneDriveのごみ箱を確認しましょう。Microsoft 365を契約している場合は、OneDrive全体を過去の時点に戻す機能もあります。
:::

## Googleドライブのゴミ箱から戻す

Googleのヘルプによると、Googleドライブで削除したファイルは、==ゴミ箱に入ってから30日後に自動で削除==されます。

| 項目 | 内容（公式ヘルプより） |
|---|---|
| 戻せる期限 | 完全に削除される前の30日以内 |
| 戻し方 | drive.google.comで左側の「ゴミ箱」を開き、ファイルを右クリックして「復元」 |
| 戻る場所 | 元の場所。元の場所がない場合は「マイドライブ」 |
| 注意 | 手動でゴミ箱を空にすると、そのファイルは完全に削除される |

クラウドストレージの選び方は[仕事用クラウドストレージの選び方](/articles/cloud-storage-choice/)で紹介しています。

## ごみ箱にないときはバックアップから

ごみ箱を空にしていた場合は、==バックアップ==から戻せることがあります。Appleのサポートによると、MacではTime Machineのバックアップから、消した項目を戻せます。

| 方法 | 内容（公式サポートより） |
|---|---|
| Time Machineから戻す | Time Machineを開き、タイムラインで日付を選んで、項目を選んで「復元」。復元した項目は元の場所に戻る |
| 書類の以前の版に戻す | 多くのアプリで「ファイル」→「バージョンを戻す」→「すべてのバージョンをブラウズ」 |

:::check ふだんからしておきたい備え
- 大事なファイルは、クラウドか外付けのドライブにバックアップする
- Macなら、Time Machineでのバックアップを設定しておく
- ごみ箱は、すぐに空にしない
- 会社のファイルは、会社が決めた保存場所に置く
:::

バックアップの方法は[在宅ワークのデータバックアップ](/articles/data-backup-for-remote-work/)で詳しく解説しています。

## よくある失敗

:::warn 削除したファイルで起こりがちなこと
- **ごみ箱をすぐに空にする**：戻せる期間がなくなる
- **クラウドで消したファイルを、パソコンのごみ箱で探す**：クラウドのごみ箱を確認する
- **気づくのが遅れて、保存期間を過ぎる**：消したと気づいたらすぐに探す
- **共有フォルダのファイルを消して、誰にも言わない**：ほかの人にも影響するので、早めに担当者に伝える
:::

共有しているファイルが同期で重複した場合の対処は[クラウド同期の「競合」ファイルとは](/articles/cloud-sync-conflict-files/)で解説しています。

## 買い足すならこの順番

:::writer
削除したファイルは、ごみ箱やクラウドの機能で戻せることも多いですが、確実に戻すにはバックアップが欠かせません。外付けのSSDに定期的にバックアップしておくと、もしものときに安心です。
:::

:::product 1|バックアップ用のポータブルSSD|ポータブルSSD USB 暗号化
**こんな人に**：大事なファイルを、パソコンとは別の場所に残しておきたい人

- Time Machineなどのバックアップ先として使える
- 読み書きが速く、バックアップの時間が短くなりやすい
- 暗号化に対応したものなら、持ち運ぶときも安心

**選ぶときのチェック**：容量、接続端子、暗号化の対応
:::

:::product 2|大容量の外付けHDD|外付けHDD バックアップ 4TB
**こんな人に**：写真や動画など、大きなデータをまとめてバックアップしたい人

- 容量あたりの値段が比較的安いものが多い
- 机に置いたまま、定期的なバックアップに使える
- 落としたりぶつけたりしないよう、置き場所に気をつける

**選ぶときのチェック**：容量、接続端子、電源の取り方
:::

:::item バッファロー SSD-PUTVB|-|https://www.buffalo.jp/product/detail/ssd-putvb1.0u3-b.html
暗号化に対応した、ポータブルSSDの一例です。

- 容量：250GB・500GB・1.0TB
- 接続：USB 3.2（Gen 1）Type-A
- AES 256bitのハードウェア暗号化に対応
:::

## よくある質問

### Q. ごみ箱を空にしてしまった。もう戻せない？

パソコンのごみ箱を空にしても、バックアップがあれば戻せることがあります。OneDriveやGoogleドライブのファイルなら、クラウドのごみ箱にまだ残っている場合もあるので確認しましょう。

### Q. 会社の共有フォルダのファイルを消してしまった

会社の共有フォルダやサーバーには、管理者がバックアップをとっていることがあります。自分で何度も操作する前に、早めに会社の担当者に相談しましょう。

### Q. 復元ソフトを使えば戻せる？

市販の復元ソフトで戻せる場合もありますが、確実ではありません。会社のPCでは、ソフトを入れる前に社内のルールを確認し、担当者に相談しましょう。

## まとめ

:::summary この記事のポイント
1. まずパソコンのごみ箱を確認し、Windowsは「元に戻す」、Macは「戻す」で戻す
2. クラウドで消したファイルはクラウドのごみ箱から。OneDriveの個人用とGoogleドライブは30日以内が目安
3. ごみ箱にないときはバックアップから戻す。日ごろからバックアップをとっておく
:::

削除したファイルは、気づいた時点ですぐに探すほど戻せる可能性が高くなります。まずは==今使っているクラウドのごみ箱の場所を、一度開いて確かめておく==ことから始めましょう。

[[shop:ポータブルSSD USB 暗号化|ポータブルSSDを探す]]

## 参考情報

- Microsoft サポート「Restore files deleted from your OneDrive」：https://support.microsoft.com/en-us/office/delete-or-restore-files-from-your-onedrive-recycle-bin-in-android-ios-or-windows-mobile-9656a348-afc3-45de-92f0-a66dc1c09eb5
- Microsoft サポート「OneDrive モバイル アプリを使用して OneDrive からファイルを削除、消去、または復元する」：https://support.microsoft.com/ja-jp/onedrive/delete-purge-or-restore-files-from-your-onedrive-using-the-onedrive-mobile-app
- Google ドライブ ヘルプ「Google ドライブで削除したファイルを復元する」：https://support.google.com/drive/answer/1716222?hl=ja
- Google ドライブ ヘルプ「Google ドライブのファイルを削除、復元する」：https://support.google.com/drive/answer/2375102?hl=ja
- Apple サポート「MacでTime Machineを使って、バックアップを作成した項目を復元する」：https://support.apple.com/ja-jp/guide/mac-help/mh11422/mac
- Apple サポート「Delete files and folders on Mac」：https://support.apple.com/guide/mac-help/mchlp1093/mac
- バッファロー「SSD-PUTVB」：https://www.buffalo.jp/product/detail/ssd-putvb1.0u3-b.html
