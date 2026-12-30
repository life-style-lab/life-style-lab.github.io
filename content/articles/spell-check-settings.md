---
title: スペルチェック・文章校正の設定｜Word・ブラウザの使い方
date: 2026-12-30T09:32:00+09:00
category: productivity
description: 波線が出ない、社名にばかり線が引かれる、と困っている人へ。Wordの「入力時にスペル チェックを行う」と校正言語、Editorの項目設定、ChromeとEdgeの基本・拡張スペルチェックの違い、Macの自動修正を公式ヘルプをもとにまとめました。
tags: [スペルチェック, 文章校正, Word, Chrome, Edge]
---

:::reader
Wordで英文メールの下書きを書いていたら、つづりを間違えていたのに波線が出ていませんでした。逆に、社名や商品名にはいつも線が引かれてしまいます。どこで設定するんでしょうか？
:::

:::writer
スペルチェックは、**アプリごと・言語ごとに設定が分かれている**ので、オフになっていたり、言語の設定が合っていなかったりすることがあります。Word・ブラウザ・Macのそれぞれで、どこを見ればいいかを整理しましょう！
:::

スペルチェックや文章校正は、==「オンになっているか」と「校正の言語が合っているか」の2つ==で働き方が決まります。よく使う固有名詞は辞書に登録すると、線が引かれなくなります。

この記事では、==Word・Chrome・Edge・Macでのスペルチェックと文章校正の設定==を、Microsoft・Google・Appleの公式ヘルプをもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **Wordは［ファイル］→［オプション］→［文章校正］**で「入力時にスペル チェックを行う」を確認する。英語の部分は**校正言語**も合わせる
2. **ChromeとEdgeには「基本」と「拡張（Editor）」**がある。拡張は、入力した文字がGoogleやMicrosoftのサービスに送られる
3. **社名・専門用語は辞書に追加**すると、毎回の波線が減る。チェックで見つからない間違いもあるので、最後は読み直す
:::

## スペルチェックと文章校正の違い

スペルチェックは**単語のつづり**を、文章校正は**文法や表現**を確かめる機能です。どちらも、気になる箇所に線を引いて、直し方の候補を出します。

| 機能 | 確かめること | 例 |
|---|---|---|
| スペルチェック | 単語のつづり | 英単語の打ち間違い |
| 文章校正 | 文法・表現 | 主語と動詞の形が合っていない、など |
| Editorの文体チェック（Microsoft 365） | 読みやすさ・言い回し | 文を簡潔にする、より平易な語にする提案 |

==チェックは、その文字が何語かを手がかりに働きます==。英語の文に日本語の校正言語が設定されていると、英語のつづりの間違いに気づかないことがあります。

## Wordで設定する

Windows版のWordでは、**［ファイル］→［オプション］→［文章校正］**を開きます。「入力時にスペル チェックを行う」と「自動文章校正」のチェックで、入力しながらのチェックをオン・オフできます。

この画面では、**今開いている文書だけ**に設定するか、**すべての新しい文書**に設定するかを選べます。Mac版のWordは、［Word］メニューの［環境設定］（または［基本設定］）にある［スペル チェックと文章校正］から設定します。

:::figure スペルチェックの設定がある場所
<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg">
<text x="200" y="20" font-size="13" fill="#2b2d2f" text-anchor="middle" font-weight="bold">どこでオン・オフするか</text>
<rect x="10" y="34" width="185" height="120" rx="8" fill="#eef7f4" stroke="#1f8a70"/>
<text x="102" y="56" font-size="13" fill="#1f8a70" text-anchor="middle" font-weight="bold">Word（Windows）</text>
<text x="22" y="80" font-size="11" fill="#2b2d2f">ファイル → オプション</text>
<text x="22" y="98" font-size="11" fill="#2b2d2f">→ 文章校正</text>
<text x="22" y="122" font-size="11" fill="#5f6670">英語の部分は 校閲 → 言語</text>
<text x="22" y="140" font-size="11" fill="#5f6670">→ 校正言語 も確認</text>
<rect x="205" y="34" width="185" height="120" rx="8" fill="#ffffff" stroke="#b9bfc4"/>
<text x="297" y="56" font-size="13" fill="#2b2d2f" text-anchor="middle" font-weight="bold">Chrome</text>
<text x="217" y="80" font-size="11" fill="#2b2d2f">設定 → 言語</text>
<text x="217" y="98" font-size="11" fill="#2b2d2f">→ スペルチェック</text>
<text x="217" y="122" font-size="11" fill="#5f6670">基本：Googleに送らない</text>
<text x="217" y="140" font-size="11" fill="#c07a10">拡張：Googleに送る</text>
<rect x="10" y="166" width="185" height="120" rx="8" fill="#ffffff" stroke="#b9bfc4"/>
<text x="102" y="188" font-size="13" fill="#2b2d2f" text-anchor="middle" font-weight="bold">Edge</text>
<text x="22" y="212" font-size="11" fill="#2b2d2f">edge://settings/languages</text>
<text x="22" y="230" font-size="11" fill="#2b2d2f">→ 入力支援の設定</text>
<text x="22" y="254" font-size="11" fill="#5f6670">基本：端末内でチェック</text>
<text x="22" y="272" font-size="11" fill="#c07a10">Editor：クラウドに送る</text>
<rect x="205" y="166" width="185" height="120" rx="8" fill="#ffffff" stroke="#b9bfc4"/>
<text x="297" y="188" font-size="13" fill="#2b2d2f" text-anchor="middle" font-weight="bold">Mac</text>
<text x="217" y="212" font-size="11" fill="#2b2d2f">システム設定 → キーボード</text>
<text x="217" y="230" font-size="11" fill="#2b2d2f">→ テキスト入力の「編集」</text>
<text x="217" y="254" font-size="11" fill="#5f6670">アプリごとは</text>
<text x="217" y="272" font-size="11" fill="#5f6670">編集 → スペルと文法</text>
</svg>
:::

### 英語の部分は校正言語を合わせる

日本語の文書に英文を入れるときは、英文の範囲を選んで**［校閲］→［言語］→［校正言語の設定］**から英語を選びます。Windows版のWordには、入力している言語を見分けて校正ツールを切り替える**「言語を自動的に検出する」**というオプションもあります。

Microsoftのサポートによると、==自動で見分けられるのは、言語の一覧で上のほうに表示される言語（編集言語として追加した言語）だけ==とされています。英語を使う人は、Officeの編集言語に英語が入っているか確かめておきましょう。

### Web版のWordは言語で切り替える

Web版のWord（Word for the web）には、スペルチェックをオン・オフする**1つのスイッチがありません**。チェックしたくない部分を選んで、校正言語を「スペル チェックと文章校正を行わない」にする方法が案内されています。

## Editorでチェックする項目を選ぶ

Microsoft 365のWordでは、**Editor（エディター）**がつづり・文法に加えて、文体についても提案します。指摘が多すぎると感じたら、チェックする項目を自分で選べます。

Microsoftのサポートでは、Editorの文法の設定から**「提案をカスタマイズする」**を開き、チェックする項目とそうでない項目を選ぶ手順が紹介されています。==文法と文体の設定は、今の文書だけでなく、編集するすべての文書に適用される==点に注意しましょう。

:::point 誤検出を減らす設定
- **大文字だけの単語、数字を含む単語、インターネットアドレス**は、スペルチェックで無視する設定がある
- 社名・商品名・専門用語は、右クリックから**辞書に追加**する
- 日本語の変換候補に出したい言葉は、IMEのユーザー辞書に登録する（[よく使う文章をすばやく入力する方法](/articles/text-snippets-dictionary/)）
:::

## ブラウザ（Chrome・Edge）で設定する

Webメールやチャット、フォームに書く文章は、ブラウザのスペルチェックが担当します。ChromeもEdgeも、**端末の中だけで確かめる方式**と、**サービスに送って確かめる方式**から選べます。

| ブラウザ | 方式 | 入力した文字の扱い |
|---|---|---|
| Chrome | 基本のスペルチェック | Googleに送られない |
| Chrome | 拡張スペルチェック | Googleに送られる（Google検索のスペルチェックを使う） |
| Edge | 基本 | 端末内でチェック。Microsoftのクラウドに送られない |
| Edge | Microsoft Editor | Microsoftのクラウドに送って、つづりと文法を確かめる |

Chromeは**［設定］→［言語］→［スペルチェック］**で、「ウェブページにテキストを入力するときにスペルミスがないか確認する」をオン・オフできます。Edgeは**edge://settings/languages**の、入力支援（Writing assistance）の設定から選びます（表示名は版によって異なる場合があります）。

==社外秘の文章を書くことが多いなら、送信しない「基本」を選ぶか、会社のルールを確認==しておくと安心です。会社のPCでは、管理者がポリシーで方式を決めている場合もあります。

## Macで設定する

Macでは、**［システム設定］→［キーボード］→ テキスト入力の［編集］**で、「スペルを自動修正」などをオン・オフできます。アプリごとに変えたいときは、そのアプリの**［編集］→［スペルと文法］**のメニューを使います。

Appleのユーザガイドによると、「スペルと一緒に文法をチェック」をオンにすると、文法の誤りに青い点線の下線が付きます。==Command＋セミコロン（;）で次の誤りに移動==でき、Controlを押しながらクリックすると修正の候補が出ます。文法チェックは、地域や言語によって使えない場合があります。

## よくある失敗

:::warn こんな使い方に注意
- **校正言語が日本語のまま英文を書く**：英語のつづりの間違いに気づかないことがある
- **指摘を全部「無視」で片づける**：本当の打ち間違いまで見逃しやすい
- **チェックを通ったから大丈夫と思う**：つづりは正しくても、意味が違う単語（toとtooなど）は見つからないことがある
- **拡張スペルチェックを気にせず使う**：入力した文字が外部のサービスに送られる
:::

大事なメールや資料は、[音声読み上げで文章を見直す](/articles/text-to-speech-proofreading/)方法と組み合わせると、目では見落とした間違いにも気づきやすくなります。

## 買い足すならこの順番

:::writer
スペルチェックは設定だけで使えるので、まずは無料の機能を見直しましょう。そのうえで、**表記をそろえる手がかり**と、**打ち間違いしにくい入力環境**を整えると安心です。
:::

:::product 1|用字用語の表記辞典（書籍）|用字用語辞典 表記
**こんな人に**：「行う・行なう」など、日本語の表記のゆれを自分で判断したい人

- スペルチェックでは分かりにくい、送りがなや漢字・ひらがなの使い分けを調べられる
- 社内の資料で表記をそろえるときの手がかりになる

**選ぶときのチェック**：発行年（新しい版か）、収録されている語の数、引きやすさ
:::

:::product 2|複数の機器で使えるワイヤレスキーボード|マルチペアリング キーボード
**こんな人に**：ノートPCの小さいキーで打ち間違いが多い人

- 外付けにすると、キーの大きさや配列を選べる
- PC・タブレット・スマホを切り替えて文字を打てる
- ノートPCの画面を目の高さに近づけやすい

**選ぶときのチェック**：キー配列（日本語配列かUS配列か）、つなぐ方式、電源（乾電池か充電式か）
:::

:::item ロジクール K380 マルチデバイス Bluetooth キーボード|-|https://www.logicool.co.jp/content/dam/logitech/ja/business/pdf/k380-multi-device-bluetooth-keyboard.pdf
複数の機器で使える、コンパクトなワイヤレスキーボードの一例です。

- Easy-Switchキーで最大3台の機器を切り替えられる（メーカー公式資料より）
- 単4形乾電池2本で動作する（同上）
- 後継モデルとして「K380s（Pebble Keys 2）」も発売されている
:::

## よくある質問

### Q. 英語と日本語がまざった文書でも、きちんとチェックできますか？

Windows版のWordには、入力している言語を見分けて校正ツールを切り替える「言語を自動的に検出する」オプションがあります。うまくいかないときは、英語の部分を選んで校正言語を英語にしてみましょう。

### Q. 拡張スペルチェックは使っても大丈夫ですか？

候補がより適切になる一方で、入力した文字がGoogleやMicrosoftのサービスに送られます。社外に出してはいけない情報を扱うなら、「基本」を選ぶか、会社のルールに従いましょう。

### Q. 波線が出ていなければ、間違いはないと考えていいですか？

いいえ。つづりが正しい別の単語への打ち間違いや、数字・固有名詞の間違いは見つからないことがあります。送る前に、宛先や添付と一緒に読み直しましょう（[メールの誤送信を防ぐ](/articles/email-mis-send-prevention/)）。

## まとめ

:::summary この記事のまとめ
1. **Wordは［ファイル］→［オプション］→［文章校正］**で入力時のチェックを確認し、英語の部分は校正言語を合わせる
2. **ChromeとEdgeは「基本」か「拡張」か**を選ぶ。拡張は入力した文字がサービスに送られる
3. **固有名詞は辞書に追加**して誤検出を減らし、最後は自分で読み直す
:::

波線の出方に困っていたら、まずは今使っているアプリの設定画面を開いて、オンになっているかと校正言語を確かめてみてください。打ち間違いが多いと感じるなら、入力しやすいキーボードを選ぶのも1つの方法です。

[[shop:マルチペアリング キーボード|複数の機器で使えるキーボードを探す]]

## 参考情報

- [Office でスペル チェックと文章校正を行う（Microsoft サポート）](https://support.microsoft.com/ja-jp/office/office-%E3%81%A7%E3%82%B9%E3%83%9A%E3%83%AB-%E3%83%81%E3%82%A7%E3%83%83%E3%82%AF%E3%81%A8%E6%96%87%E7%AB%A0%E6%A0%A1%E6%AD%A3%E3%82%92%E8%A1%8C%E3%81%86-5cdeced7-d81d-47de-9096-efd0ee909227)
- [異なる言語のスペル チェックおよび文章校正を行う（Microsoft サポート）](https://support.microsoft.com/ja-jp/office/%E7%95%B0%E3%81%AA%E3%82%8B%E8%A8%80%E8%AA%9E%E3%81%AE%E3%82%B9%E3%83%9A%E3%83%AB-%E3%83%81%E3%82%A7%E3%83%83%E3%82%AF%E3%81%8A%E3%82%88%E3%81%B3%E6%96%87%E7%AB%A0%E6%A0%A1%E6%AD%A3%E3%82%92%E8%A1%8C%E3%81%86-667ba67a-a202-42fd-8596-edc1fa320e00)
- [自動言語検出をオンにする（Microsoft サポート）](https://support.microsoft.com/ja-jp/office/languages/turn-on-automatic-language-detection?ui=ja-jp&rs=ja-jp&ad=jp)
- [Word for the web でスペル チェックのオンとオフを切り替える（Microsoft サポート）](https://support.microsoft.com/ja-jp/office/word-for-the-web-%E3%81%A7%E3%82%B9%E3%83%9A%E3%83%AB-%E3%83%81%E3%82%A7%E3%83%83%E3%82%AF%E3%81%AE%E3%82%AA%E3%83%B3%E3%81%A8%E3%82%AA%E3%83%95%E3%82%92%E5%88%87%E3%82%8A%E6%9B%BF%E3%81%88%E3%82%8B-fe0b5644-10e6-4e61-b661-441bff362a84?ad=jp&rs=ja-jp&ui=ja-jp)
- [Check grammar, spelling, and more in Word（Microsoft Support）](https://support.microsoft.com/en-us/word/training/check-grammar-spelling-and-more-in-word)
- [Ignore uppercase words, numbers, or Internet addresses when checking spelling（Microsoft Support）](https://support.microsoft.com/en-US/Word/ignore-uppercase-words-numbers-or-internet-addresses-when-checking-spelling)
- [Microsoft Edge ブラウザー ポリシー MicrosoftEditorProofingEnabled（Microsoft Learn）](https://learn.microsoft.com/ja-jp/deployedge/microsoft-edge-policies/microsofteditorproofingenabled)
- [Chrome のスペルチェックをオンまたはオフにする（Google Chrome ヘルプ）](https://support.google.com/chrome/answer/12027911?hl=ja)
- [Get typing suggestions and correct mistakes on Mac（Apple サポート）](https://support.apple.com/guide/mac-help/typing-suggestions-correct-mistakes-mac-mchlp2299/mac)
- [ロジクール K380 製品資料（ロジクール公式）](https://www.logicool.co.jp/content/dam/logitech/ja/business/pdf/k380-multi-device-bluetooth-keyboard.pdf)
