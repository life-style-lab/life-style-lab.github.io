---
title: Excelのフィルターと並べ替え｜表から必要な行だけを見る
date: 2027-01-02T03:32:00+09:00
category: productivity
description: 長いExcelの表から、必要な行だけを探すのに時間がかかっている人へ。フィルターで絞り込む手順、数値・テキストの条件、複数の列での並べ替え、並べ替えで表が崩れないための注意点を、Microsoftの公式サポートをもとにまとめました。
tags: [Excel, フィルター, 並べ替え, 表, 在宅ワーク]
---

:::reader
何百行もある案件の一覧から、「担当が自分で、期限が今週のもの」だけを見たいんです。いつも上から目で探していて、見落としも多くて…。Excelで、もっと楽に探す方法はありますか？
:::

:::writer
それなら**フィルター**がぴったりです！条件に合う行だけを表示して、ほかの行をかくしてくれます。**並べ替え**と組み合わせると、期限の近い順に並べることもできますよ。手順と、表を崩さないための注意点を見ていきましょう！
:::

フィルターは、==条件に合う行だけを表示し、残りの行をかくす==機能です。並べ替えは、==行の順番そのものを入れかえる==機能です。この2つのちがいを知っておくと、表の扱いで失敗しにくくなります。

この記事では、==フィルターで絞り込む手順、数値やテキストの条件、複数の列での並べ替え、表を崩さないための注意点==を、Microsoftの公式サポートをもとにまとめます。

:::summary 忙しい人向け：この記事の結論
1. **表のセルを選んで［データ］→［フィルター］**（または**Ctrl＋Shift＋L**）。見出しの▼から条件を選ぶと、合う行だけが表示される
2. **並べ替えは［ユーザー設定の並べ替え］で「レベルの追加」**。最大64列まで、順番に条件を重ねられる
3. **並べ替えの前に、表全体が選ばれているか確かめる**。一部の列だけを並べ替えると、行のデータがずれる
:::

## フィルターと並べ替えのちがい

どちらも［データ］タブにある機能ですが、表への影響がちがいます。

| 機能 | 何をするか | 元に戻すには |
|---|---|---|
| フィルター | 条件に合わない行を**かくす**（消さない） | フィルターをクリアすると、全部の行が表示される |
| 並べ替え | 行の**順番を入れかえる** | 元の順番の列がないと戻しにくい |

==フィルターは行を消すわけではない==ので、気軽に使えます。並べ替えは行の順番が変わるので、元の順番に戻したいときのために、**番号の列**を作っておくと安心です。

:::figure フィルターで必要な行だけを表示する
<svg viewBox="0 0 400 280" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="arfs" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f8a70"/></marker></defs>
<text x="95" y="20" font-size="12" fill="#2b2d2f" text-anchor="middle" font-weight="bold">元の表</text>
<text x="305" y="20" font-size="12" fill="#2b2d2f" text-anchor="middle" font-weight="bold">担当＝自分 で絞り込み</text>
<rect x="10" y="30" width="170" height="24" fill="#e6e8ea" stroke="#b9bfc4"/>
<text x="20" y="47" font-size="11" fill="#2b2d2f">No</text>
<text x="55" y="47" font-size="11" fill="#2b2d2f">案件</text>
<text x="120" y="47" font-size="11" fill="#2b2d2f">担当 ▼</text>
<rect x="10" y="54" width="170" height="24" fill="#eef7f4" stroke="#b9bfc4"/>
<text x="20" y="71" font-size="11" fill="#2b2d2f">1</text><text x="55" y="71" font-size="11" fill="#2b2d2f">A社</text><text x="120" y="71" font-size="11" fill="#1f8a70">自分</text>
<rect x="10" y="78" width="170" height="24" fill="#ffffff" stroke="#b9bfc4"/>
<text x="20" y="95" font-size="11" fill="#5f6670">2</text><text x="55" y="95" font-size="11" fill="#5f6670">B社</text><text x="120" y="95" font-size="11" fill="#5f6670">田中</text>
<rect x="10" y="102" width="170" height="24" fill="#eef7f4" stroke="#b9bfc4"/>
<text x="20" y="119" font-size="11" fill="#2b2d2f">3</text><text x="55" y="119" font-size="11" fill="#2b2d2f">C社</text><text x="120" y="119" font-size="11" fill="#1f8a70">自分</text>
<rect x="10" y="126" width="170" height="24" fill="#ffffff" stroke="#b9bfc4"/>
<text x="20" y="143" font-size="11" fill="#5f6670">4</text><text x="55" y="143" font-size="11" fill="#5f6670">D社</text><text x="120" y="143" font-size="11" fill="#5f6670">鈴木</text>
<rect x="10" y="150" width="170" height="24" fill="#eef7f4" stroke="#b9bfc4"/>
<text x="20" y="167" font-size="11" fill="#2b2d2f">5</text><text x="55" y="167" font-size="11" fill="#2b2d2f">E社</text><text x="120" y="167" font-size="11" fill="#1f8a70">自分</text>
<line x1="186" y1="100" x2="212" y2="100" stroke="#1f8a70" stroke-width="2" marker-end="url(#arfs)"/>
<rect x="220" y="30" width="170" height="24" fill="#e6e8ea" stroke="#b9bfc4"/>
<text x="230" y="47" font-size="11" fill="#2b2d2f">No</text>
<text x="265" y="47" font-size="11" fill="#2b2d2f">案件</text>
<text x="330" y="47" font-size="11" fill="#1f8a70" font-weight="bold">担当 ▼</text>
<rect x="220" y="54" width="170" height="24" fill="#eef7f4" stroke="#b9bfc4"/>
<text x="230" y="71" font-size="11" fill="#2b2d2f">1</text><text x="265" y="71" font-size="11" fill="#2b2d2f">A社</text><text x="330" y="71" font-size="11" fill="#1f8a70">自分</text>
<rect x="220" y="78" width="170" height="24" fill="#eef7f4" stroke="#b9bfc4"/>
<text x="230" y="95" font-size="11" fill="#2b2d2f">3</text><text x="265" y="95" font-size="11" fill="#2b2d2f">C社</text><text x="330" y="95" font-size="11" fill="#1f8a70">自分</text>
<rect x="220" y="102" width="170" height="24" fill="#eef7f4" stroke="#b9bfc4"/>
<text x="230" y="119" font-size="11" fill="#2b2d2f">5</text><text x="265" y="119" font-size="11" fill="#2b2d2f">E社</text><text x="330" y="119" font-size="11" fill="#1f8a70">自分</text>
<text x="305" y="148" font-size="10" fill="#5f6670" text-anchor="middle">2・4行目はかくれただけ</text>
<text x="305" y="162" font-size="10" fill="#5f6670" text-anchor="middle">（消えていない）</text>
<rect x="10" y="196" width="380" height="74" rx="8" fill="#ffffff" stroke="#c07a10"/>
<text x="200" y="218" font-size="12" fill="#c07a10" text-anchor="middle" font-weight="bold">並べ替えの前に確かめる</text>
<text x="200" y="240" font-size="11" fill="#2b2d2f" text-anchor="middle">表全体が選ばれているか、見出しの行があるか</text>
<text x="200" y="258" font-size="11" fill="#2b2d2f" text-anchor="middle">元の順番に戻すための「No」の列を作っておく</text>
</svg>
:::

## フィルターで絞り込む

Microsoftのサポートによると、フィルターは次の手順で使います。

:::check フィルターの基本の手順
- 表の中の**どこかのセルを選ぶ**
- **［データ］→［フィルター］**を選ぶ（**Ctrl＋Shift＋L**でもオン・オフできる）
- 絞り込みたい列の**見出しの▼**を選ぶ
- 表示したい値にチェックを入れるか、**［テキスト フィルター］**や**［数値フィルター］**で条件を選ぶ
:::

数値フィルターでは、「指定の値より大きい」「指定の範囲内」「トップテン」などの条件を選べます。日付の列なら、期間を選んで絞り込むこともできます。

:::point フィルターを使うときのコツ
- フィルターは**重ねがけ**できる。2つ目の列のフィルターは、1つ目で絞り込んだ結果に対してかかる
- 1つのシートで、フィルターをかけられるのは**1つの範囲だけ**
- 「トップテン」は、絞り込んだ結果ではなく**元の範囲**をもとに判定される
- フィルターの一覧に表示される値は、重複しない**最初の10,000件**まで
:::

==フィルターがかかっている列は、見出しのボタンの表示が変わります==。表の行が少なく見えるときは、どこかの列にフィルターがかかっていないか確かめましょう。

## 複数の列で並べ替える

並べ替えは、**［ホーム］→［並べ替えとフィルター］→［ユーザー設定の並べ替え］**から設定します。Microsoftのサポートによると、==並べ替えの条件は最大64列まで==重ねられます。

| 手順 | 設定の例 |
|---|---|
| 1つ目の条件 | 「担当」を昇順（五十音順） |
| ［レベルの追加］で2つ目 | 「期限」を古い順 |
| ［レベルの追加］で3つ目 | 「金額」を大きい順 |

表の1行目が見出しなら、**「先頭行をデータの見出しとして使用する」**（データの見出しを含む）をオンにしておきます。オフのままだと、見出しの行まで並べ替えられてしまいます。

### 独自の順番で並べたいときは

「高・中・低」のように、五十音順やアルファベット順では並ばない順番にしたいときは、**ユーザー設定リスト**を使います。Microsoftのサポートによると、ユーザー設定リストは**値**で作るもので、セルの色などの書式では作れません。

## 表を崩さないための注意点

並べ替えは、行の順番を入れかえるので、==一部の列だけを選んで並べ替えると、ほかの列とのつながりが崩れる==ことがあります。

:::warn 並べ替えで気をつけること
- **一部の列だけを選んで並べ替えない**：名前と金額がずれるなど、行のデータがばらばらになる
- **見出しの行を含めたまま並べ替えない**：「データの見出しを含む」を確かめる
- **共同編集中に並べ替えるときは、ほかの人の表示にも気をつける**（[Excelを複数人で同時に編集する](/articles/excel-co-authoring/)）
- **セル範囲の並べ替えの条件は保存されない**：同じ条件をくり返し使うなら、表をテーブルにする
:::

Microsoftのサポートでは、==セル範囲に対して並べ替えをした場合、並べ替えの条件はブックといっしょに保存されない==と説明されています。条件をあとで使い回したいときは、表を**テーブル**にしておきましょう。テーブルやショートカットの使い方は[Excelでよく使うショートカット](/articles/excel-shortcuts-basics/)にまとめています。

## よくある失敗

:::warn こんな使い方に注意
- **フィルターをかけたまま保存して共有する**：受け取った人が、一部の行しかないと思ってしまう
- **フィルターで絞った状態でコピーする**：かくれた行が含まれるかどうか、貼り付けた先で確かめる
- **空の行が途中にある表で使う**：空の行の先が、表の範囲から外れることがある
- **元の順番に戻せない**：並べ替える前に「No」の列を作っておく
:::

==共有する前に、フィルターを解除しておく==のが親切です。フィルターをクリアするには、もう一度 Ctrl＋Shift＋L を押すか、［データ］→［クリア］を選びます。

## 買い足すならこの順番

:::writer
長い表を扱うなら、**表を広く表示できる画面**と、**スクロールしやすいマウス**があると作業が楽になります。まずは画面の広さから見直してみましょう。
:::

:::product 1|24型前後の外部モニター|モニター 24インチ USB-C
**こんな人に**：ノートPCの画面では、Excelの表の列が見切れてしまう人

- 表の列や行を広く表示できる
- フィルターの一覧や並べ替えの画面も見やすい
- ノートPCの画面と並べて、資料と表を同時に見られる

**選ぶときのチェック**：画面サイズと解像度、入力端子、スタンドの高さ調整
:::

:::product 2|手に合う大きさのワイヤレスマウス|ワイヤレスマウス 静音 サイズ
**こんな人に**：長い表を上下にスクロールすることが多い人

- 手の大きさに合うものは、長い時間使っても疲れにくい
- ホイールでのスクロールがしやすい
- 静かなクリックのものは、会議中でも使いやすい

**選ぶときのチェック**：本体の大きさ、ボタンの数、つなぎ方（Bluetooth・USB）
:::

:::item ロジクール Signature M650 for Business|-|https://www.logicool.co.jp/content/dam/logitech/ja/business/pdf/m650-signature-for-business-data-sheet.pdf
手の大きさに合わせて2サイズから選べる、ワイヤレスマウスの一例です。

- Mサイズ：高さ37.8×幅61.8×奥行107.9mm、101.2g（電池含む）（メーカー公式のデータシートより）
- Lサイズ（M650 L）：41.5×65.6×118.9mm、111.2g（同上）
:::

## よくある質問

### Q. フィルターをかけた行の合計だけを出したいです。

フィルターで表示されている行だけを集計する関数（SUBTOTAL関数など）があります。表をテーブルにすると、集計の行を追加して表示中の行の合計を出すこともできます。スクロールの設定は[マウスのスクロール速度と方向の設定](/articles/mouse-scroll-settings/)で紹介しています。

### Q. 並べ替えをしたら、表がおかしくなりました。

すぐに Ctrl＋Z で元に戻しましょう。並べ替える前に、表全体が選ばれているか、見出しの行の設定が合っているかを確かめると、同じ失敗を防げます。

### Q. 条件に合う行を、別の場所に取り出したいです。

Microsoft 365 などのExcelでは、FILTER関数を使うと、条件に合う行を別のセルに取り出せます。元の表を変えずに一覧を作りたいときに便利です。

## まとめ

:::summary この記事のまとめ
1. **フィルターは［データ］→［フィルター］かCtrl＋Shift＋L**。条件に合わない行はかくれるだけで、消えない
2. **並べ替えは［ユーザー設定の並べ替え］**で、レベルを追加して条件を重ねる（最大64列）
3. **並べ替えの前に表全体と見出しを確かめ**、元の順番に戻すための「No」の列を作っておく
:::

まずは、ふだん使っている一覧表で Ctrl＋Shift＋L を押して、担当や期限の列を絞り込んでみてください。目で探していた時間が、ぐっと短くなります。

[[shop:モニター 24インチ USB-C|USB-C対応のモニターを探す]]

## 参考情報

- [Excel で範囲またはテーブルのデータをフィルター処理する（Microsoft サポート）](https://support.microsoft.com/ja-jp/excel/get-started/filter-data-in-a-range-or-table-in-excel)
- [Filter data in a range or table in Excel（Microsoft Support）](https://support.microsoft.com/en-us/excel/get-started/filter-data-in-a-range-or-table-in-excel)
- [Excel でスクリーン リーダーを使ってテーブルの並べ替えまたはフィルター処理を実行する（Microsoft サポート）](https://support.microsoft.com/ja-jp/accessibility/excel/use-a-screen-reader-to-sort-or-filter-a-table-in-excel?ui=ja-jp&rs=ja-jp&ad=jp)
- [Excel の範囲または表のデータを並べ替える（Microsoft サポート）](https://support.microsoft.com/ja-jp/excel/sort-data-in-a-range-or-table-in-excel)
- [ユーザー設定リストを使ってデータを並べ替える（Microsoft サポート）](https://support.microsoft.com/ja-jp/excel/sort-data-using-a-custom-list)
- [FILTER 関数（Microsoft サポート）](https://support.microsoft.com/ja-jp/office/filter-%E9%96%A2%E6%95%B0-f4f7cb66-82eb-4767-8f7c-4877ad80c759)
- [ロジクール Signature M650 for Business データシート（ロジクール公式）](https://www.logicool.co.jp/content/dam/logitech/ja/business/pdf/m650-signature-for-business-data-sheet.pdf)
