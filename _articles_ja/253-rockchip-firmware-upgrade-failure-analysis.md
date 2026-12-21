---
title: 'Rockchipファームウェアのアップグレード失敗解析: ブートコード、IDB、NAND、EMMC'
description: 'Rockchipファームウェアのアップグレード失敗解析: ブートコード、IDB、NAND、EMMC — V1.2'
excerpt: 'Rockchipファームウェアのアップグレード失敗解析: ブートコード、IDB、NAND、EMMC'
translation_key: 253-rockchip-firmware-upgrade-failure-analysis
slug: 253-rockchip-firmware-upgrade-failure-analysis
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- ファームウェア
- NAND
- EMMC
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchipファームウェアのアップグレード失敗解析: ブートコード、IDB、NAND、EMMC

ArmSoMプラットフォーム参照:メーカーRKファームウェアアップグレード障害分析1.2の技術的なコンテンツを完了します。 唯一のソースは、25ページ中国語PDFです。英語、ロシア語、ドイツ語は完全な翻訳であり、4つのすべての45オリジナルの数字を使用します。 ツールログ、バイナリ比較、PCBおよび波形の証拠は元のスクリーンショットに残ります。 未クリアな文字は推測されません。 読みやすいバッチコードと最終電源テーブルは、さらには、トランジブされます。 事例は、ArmSoMボードをテストしていない、いくつかの古いSoCs /ツールをカバーしています。 実際のハードウェア、BSP、メモリデータシート、ブートチェーンを確認します。

## スコープとソースチェック {#scope-and-source-checks}

- これらは、単一のメッセージが失敗したコンポーネントを識別するという証拠ではなく、ヒューリスティックスをトラブルシューティングするベンダーです。 ログを保存し、ファームウェア/電源を検証し、証拠を検査します。 働きおよび破片の取り替えは修飾された設備を要求します。
- 修理、IDB消去、リフレッシング、ミスク書き込みは、データや起動状態を破壊することができます。 ターゲット/パーティションのサイズをバックアップおよび検証します。 セキュア・ブート・デバイスは、認証を迂回しない、署名されたファームウェアにマッチする必要が伴います。
- Pin38-to-VCC、10Kの引き裂きおよびEXT CSD179/167/162は一致の部品/プラットホームだけに適用します。 ソースは、RTS_n、DATO、RK3329 を明示的にフラグ付けします。配線やSOC のアイデンティティを潜在的な typo から決して劣らないでください。
- FLASH IDテーブルは、すべての近代的な部品ではなく、歴史的に共通する値をカバーしています。 D3の後の追跡の分離器は秒の値を特定しません; どれも発明されます。 源の診断のコンテキスト、電気テストのための代りとしてだけ解釈00/FF。
- Page25は、行ごとに保存され、渡された画像のみのパワーテーブルです。 Ta=25°C at3.3V、VCC2.7V–3.6Vおよび60mVピークツーピークリップル。 ボディ100-300mA/100-700uAの範囲はこの単一モデル例に同じ保証ではないです。
- ページ17の3番目のバッチコードスクリーンショットは、PDFの右上に既にクリップされています。 完全なコマンドは、前回のスクリーンショットとexplicit-RK29→-RK30変更から復元できます。 元の両方の変更。 ログ内の日時は技術的な文脈を維持します。カバー日付、連絡先、リビジョンテーブルが削除されます。 書き込み、消去、変更やハードウェア操作の登録は行いません。

## 1. . プロフィール {#1-overview}

工場やエンジニアは、ファームウェアのアップグレード失敗に頻繁に遭遇します。 一般的な問題や診断の提案を収集します。 ツールは進化し続けるので、同じ失敗タイプのメッセージが似ている間、正確なメッセージは異なるかもしれません。

## 2. . 一般的な故障と分析 {#2-common-failures-and-analysis}

### .2.1.(日) ブート コードのダウンロードの失敗 {#21-boot-code-download-failure}

生産用具のメッセージ:

![オリジナルスクリーンショットや図形、PDFページ2、図1](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p002-figure-01.webp)

開発ツールのメッセージ:

![オリジナルスクリーンショット、図形、PDFページ2、図2](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p002-figure-02.webp)

プロダクションツールのログディレクトリにログファイル:

![オリジナルスクリーンショットや図形、PDFページ3、図3](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p003-figure-01.webp)

開発ツールのログディレクトリにログファイル:

![オリジナルスクリーンショットや図形、PDFページ3、図4](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p003-figure-02.webp)

考えられる原因:

1. 貧しいUSB信号の質。

2. 貧しい SoC はんだの接合箇所か力の問題。

3. DDR関連の問題。

4. 十分な電源。

5. セキュアなブート対応デバイスで使用したファームウェアを非署名。

診断手順:

1. はんだ接合の問題をチェックするためにDDRテストツールを使用します。

2. アップグレードのために、背面のPC USBポートに接続された、短い高品質のUSB 2.0ケーブルを使用します。

3. USB-line ESD コンポーネントが現在、正しく指定されているか確認してください。

4. USB 供給電圧およびさざ波を点検して下さい。

5. USBトレースが他のトレースに並行して、隣接するレイヤーで実行されているかどうかを確認します。

6. SoCとUSBの回路の周りの抵抗値とコンデンサ値を確認してください。

7. 基板の外部供給やバッテリーをご使用ください。

8. セキュア・ブート・デバイスは、適切な署名されたファームウェアが必要です。

### . 2.2. デバイステストは、成功したブートコードのダウンロード後に失敗します {#22-device-test-fails-after-successful-boot-code-download}

生産ツール メッセージ:

![オリジナルスクリーンショットや図形、PDFページ4、図5](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p004-figure-01.webp)

開発ツール メッセージ:

![オリジナルスクリーンショットや図形、PDFページ4、図6](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p004-figure-02.webp)

生産用具のログ:

![オリジナルスクリーンショットや図形、PDFページ5、図7](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p005-figure-01.webp)

開発ツールのログ:

![オリジナルスクリーンショットや図形、PDFページ5、図8](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p005-figure-02.webp)

考えられる原因:

1. DDRコンポーネントまたはDDR PCBルーティング。 ソースは、これらを比較的可能性が高い考慮します。

2. 貧しいUSB信号の質。

3. U-Bootの下部にミニローダーを包装するときに使用した間違った usbplug。

診断手順:

1. DDR のはんだ付けする DDR テスト用具とテストして下さい。

2. レイアウトルール違反のDDR PCBルーティングを確認します。

3. 診断で保証されたらDDRコンポーネントを交換します。

4. USBチェックでは、セクション2.1に従ってください。

5. シリアルコンソールを接続し、CPUがDDRの初期化やUSBplugに達するかどうかを判断します。

### 2.3. . IDBの準備: 否定的なフラッシュかEMMCはんだ付けする問題 {#23-idb-preparation-nand-flash-or-emmc-soldering-problems}

製造ツールは、IDBの準備障害を報告します。

![オリジナルスクリーンショットや図形、PDFページ6、図9](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p006-figure-01.webp)

生産用具のログ:

![オリジナルスクリーンショットや図形、PDFページ6、図10](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p006-figure-02.webp)

ID_BLOCKを書くための開発ツールのレポートの失敗:

![オリジナルスクリーンショットや図形、PDFページ 7,図11](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p007-figure-01.webp)

開発ツールのログは、NAND FLASHが見つかりませんでしたと、ID_BLOCK書き込みが失敗しました。

考えられる原因:

1. 貧しいNAND FLASH/EMMCはんだの接合箇所を乾燥します。

2. ナンドフラッシュをサポートしていません。

3. PCBの欠陥。

4. FLASH VCCQ の不適切な供給。

5. 不正なFLASH SEL選択をAPで行います。

6. CMDとEMMCのD0プルアップを見逃す。

診断手順:

1. 働きNANDフラッシュ/EMMCはんだ付けし、PCBを点検しま、修飾された板修理プロシージャを使用して。

2. 回路図とNANDデータシート、特にピン38を比較します。 ソースは、ほとんどの東芝、サンディスク、サムスンの部分は、他の部品のためのそのような要件なしで、そこにVCCを必要とすると言う。 これは、歴史的一般化です。正確な部分のデータシートとパッケージは、権威あるものです。

3. NAND をサポートしていない場合は、ベンダーのサポートチャネルからドライバーの更新を行い、NAND サポートリストを調べて実際の部品を確認します。

4. シリアルログを使用して、はんだ付けを診断するのに役立ちます。 通常のNANDデバイスは、以下の通りフラッシュIDを印刷します。 EMMC デバイスは通常、このソースのブートパスで FLASH ID を印刷しません。

![オリジナルスクリーンショットや図形、PDFページ 8, 図12](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p008-figure-01.webp)

FLASH ID バイトがメーカーを識別する最初のバージョン:

| ID | メーカー |
| --- | --- |
| 2C | ミクロン |
| AD | ハイニックス |
| 45 | サンディスク |
| 89 | インテル |
| EC | サムスン |
| 98 | 東芝 |
| 00 | 接続されていないNAND FLASH |
| FF | 接続されていないNAND FLASH |
| その他の値 | 貧しいはんだ付けするか、または支えないNANDのフラッシュ。 |

2 バイト目は、容量を表します。一般的なソース値は次のようになります。

| ID | 容量: |
| --- | --- |
| 75 | 32MB |
| 76 | 64MB |
| 78、79、F1、D1 | 128MB |
| DA,71(税抜) | 256MB |
| DC | 512MB |
| D3、 | 1GB |
| D5、48 | 2GB |
| D7、68 | 4GB |
| 寸法:D9、88、DE3、A、64 | 8GB |
| 3C、A8、84 | 16GB |
| その他の値 | 貧しいはんだ付けするか、または支えないNANDのフラッシュ。 |

診断例:

1. 下のログは、NAND FLASHやEMMCのはんだ付けが悪いというソースによって属性づけられます。

![オリジナルスクリーンショットや図形、PDFページ9、図13](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p009-figure-01.webp)

2. ナットは2個のみ装着しますが、4個分はシステムが検出されます。 ソースは、この属性を不良な NAND チップ選択 (CS) はんだ付けします。

![オリジナルスクリーンショットや図形、PDFページ10、図14](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p010-figure-01.webp)

3. NANDチップは2枚装着して検出しますが、IDは誤りがあります。 初期バイト2cは、ミクロンを識別します。 この例では、予想88の代わりに2バイト目は8Cです。 ソースははんだ付け障害を解消します。 正確な部分を点検しないで欠陥としてすべてのリストされていない ID を扱いません。

![オリジナルスクリーンショットや図形、PDFページ10、図15](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p010-figure-02.webp)

### 2.4. . IDB 書き込み障害 {#24-idb-writing-failure}

生産ツールは、ID_BLOCK書き込み障害を報告します。

![オリジナルスクリーンショットや図形、PDFページ 11,図16](/assets/localized/figures/en/6b83396022819731c41d.webp)

開発ツールID_BLOCK書き込み障害:

![オリジナルスクリーンショットや図形、PDFページ 11, 図17](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p011-figure-02.webp)

開発ツールのログは比較ミスマッチを報告します。

![オリジナルスクリーンショットや図形、PDFページ12、図18](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p012-figure-01.webp)

生産用具のログ:

![オリジナルスクリーンショットや図形、PDFページ12、図19](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p012-figure-02.webp)

LOGディレクトリに複数のバイナリファイルも表示されます。

![オリジナルスクリーンショットや図形、PDFページ12、図20](/assets/localized/figures/en/125b08234da50d649109.webp)

同じ接頭辞とサフィックス「フラッシュ」と「ファイル」のファイルに関するバイナリ比較ツールを使用します。

![オリジナルスクリーンショットや図形、PDFページ13、図21](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p013-figure-01.webp)

以下に示す例では、DDRのトラブルを示唆するビットがいくつか異なるビットが1つまたは数回表示されます。 セクション2.2に従ってください。これは診断手掛かりで、それ自体が証明されていません。

![オリジナルスクリーンショットや図形、PDFページ13、図22](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p013-figure-02.webp)

異なるビットは、通常、ソースの例ではNANDトラブルを示します。 アップグレードを再試行するのがおすすめです。 過度のNAND供給のさざ波か不用なフィルター コンデンサーは同じ徴候を引き起こすことができます。 電源が正常で、アップグレードを繰り返しても、その診断を確認した後にNANDを交換してください。

![オリジナルスクリーンショットや図形、PDFページ13、図23](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p013-figure-03.webp)

### . 2.5. . ファームウェアのダウンロードの失敗 {#25-firmware-download-failure}

生産ツールは、ファームウェアのダウンロードの失敗を報告します:

![オリジナルスクリーンショットや図形、PDFページ14、図24](/assets/localized/figures/en/57ce9b4014559971daeb.webp)

制作ツールのログ: `WriteLBA failed`、エラーコード `(-3)`。

![オリジナルスクリーンショットや図形、PDFページ14、図25](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p014-figure-02.webp)

制作ツールのログ: `ReadLBA failed`、エラーコード `(-4)`。

![オリジナルスクリーンショットや図、PDFページ 14, 図26](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p014-figure-03.webp)

ソースは、USB通信を中断するケースの両方に属性します。 2.1 のチェックをセクションで使用します。

生産ツールのログ: `RKA_File_Check failed`.

![オリジナルスクリーンショットや図形、PDFページ15、図27](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p015-figure-01.webp)

log ディレクトリには、ファームウェアのデータと誤ったデータがフラッシュから読み戻すように2つのファイルも含まれています。

![オリジナルスクリーンショットや図形、PDFページ15、図28](/assets/localized/figures/en/53f5c7e24e52644f0eda.webp)

2つのファイルを比較します。 異なるビットが DDR トラブルを示唆する 1 つまたはいくつか; セクション 2.2 に従ってください。

![オリジナルスクリーンショットや図形、PDFページ16、図29](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p016-figure-01.webp)

![オリジナルスクリーンショットや図形、PDFページ16、図30](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p016-figure-02.webp)

様々なビットでは、NANDが疑わしいと判断し、製造ツールの「修理」モードや、開発ツールの「消去IDB」を改良する前に提案するソースです。 これらの操作は、データを破壊し、メタデータをブートすることができます。 バックアップして、最初にターゲットを検証します。 オリジナルボタン画像は下記の通りです。

![オリジナルスクリーンショットや図形、PDFページ16、図31](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p016-figure-03.webp)

選択した修理/消去ステップと必要なチェックの後にのみ、リフレアします。

過度のNAND供給のさざ波か欠落したフィルター コンデンサーはこれも引き起こすことができます。 供給チェックやリフレが解決しない場合は、診断後にNANDを交換してください。

![オリジナルスクリーンショットや図形、PDFページ16、図32](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p016-figure-04.webp)

開発ツールメッセージ/ログは、生産ツールと似ているので、同じ解析を適用します。

### 2.6. . チップ検証の失敗 {#26-chip-verification-failure}

生産ツールチップ検証は通常、選択したファームウェアがSoCに一致しないと失敗します。 開発中、ファームウェアをパッケージ化するために使用されるチップパラメータは誤ってもよい。 ソースは、開発ツールがチップ情報をチェックしないと述べています。 間違ったファームウェアは、起動またはアップグレードモードに戻りません。 正しいファームウェアを洗い流します。

![オリジナルスクリーンショットや図形、PDFページ 17, 図33](/assets/localized/figures/en/4bb112bb7a31b1d3da6f.webp)

ファームウェアはRK30ですが、RK29と誤ってパッケージ化されています。 `mkupdate.bat` を開き、チップ引数を補正します。

![オリジナルスクリーンショットや図形、PDFページ 17, 図34](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p017-figure-02.webp)

```bat
Afptool -pack ./ Image\update.img
RKImageMaker.exe -RK29 RK30xxLoader(L)_V1.20.bin Image\update.img update.img -os_type:androidos
rem update.img is new format, Image\update.img is old format, so delete older format
del Image\update.img
pause
```

`RKImageMaker.exe` チップ引数を `-RK30` に変更して、この RK30 の例を変更します。

![オリジナルスクリーンショットや図形、PDFページ 17, 数字35](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p017-figure-03.webp)

```bat
Afptool -pack ./ Image\update.img
RKImageMaker.exe -RK30 RK30xxLoader(L)_V1.20.bin Image\update.img update.img -os_type:androidos
rem update.img is new format, Image\update.img is old format, so delete older format
del Image\update.img
pause
```

さらなる構成詳細は、ファームウェア生成ツールディレクトリーのドキュメントを参照してください。

## 3. . その他の問題 {#3-other-problems}

### 3.1. . それでも自動再起動後のアップグレードモード {#31-still-in-upgrade-mode-after-automatic-reboot}

ケース1:開発ツールで書き込みした後、デバイスは起動せず、USB上でアップグレードモードに表示されます。 シリアル出力は以下に示します。

![オリジナルスクリーンショットや図形、PDFページ18、図36](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p018-figure-01.webp)

読みやすいキーシリアル状態(抜粋;完全なログは元の画像に残します):

```text
unsigned!
SecureBootEn = 0
Boot ver: 2012-11-13#1.20
Error: Invaid tag(0x00000000)!
Load failed!
Begin recover...
GetRemapTbl flag = 1
Error: Invaid tag(0x00000000) in backup!
Start RockUsb...
2900305 UsbConnected
```

ソースは、recovery.imgをフラッシュすることなくmisc.imgを書き込みさせるケースです。

![オリジナルスクリーンショットや図形、PDFページ19、図37](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p019-figure-01.webp)

治療:recovery.imgを磨きます。 ソースは、32KBよりも大きい別のファイルを記述して、そのコマンドをクリアするために誤って書きすることも説明しています。これは破壊的であり、現代のレイアウトに盲目を適用してはならない。

ケース2: RK3329とRK3368をtrust.imgがフラッシュされていない場合、起動に失敗する可能性がある例としてリストします。 マッチングtrust.imgをフラッシュします。 RK3329は、書面で保持され、プラットフォームの検証が必要です。

### 3.2. . EMMC 装置は電源オンで起動しません {#32-emmc-devices-do-not-boot-at-power-on}

ソースは、このほとんどにRK3188、PX3、PX2、RK3066、RK3168を関連付けます。 ローダーを更新するか、事前にプログラムされたメモリを組み立てた後。 チェックをフォローします。

1. 回路図/レイアウトを点検して下さい。 CMDとDATA0-DATA7は、プルアップを必要とします。 ソースは10Kをお勧めします。 はんだ付けをチェックしてください。 EMMC トレースは、NC ピンへの接続を介してルーティングされてはならない。

2. 振動計でパワーアップタイミングを測定します。 CMDは、EMMC VCCQで上昇する必要があります。 CMDがVCCQよりも遅く上昇すると、EMMCデバイスは起動できません。

![オリジナルスクリーンショットや図形、PDFページ 20, 図38](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p020-figure-01.webp)

3. CMDとCLKをグリッチにチェック。 一部のEMMCデバイスは、不具合が発生した場合に起動できません。 ソースは、RK3066とTI PMUでこれを観察し、パワーアップシーケンスを変更提案します。

![オリジナルスクリーンショットや図形、PDFページ 20, 図39](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p020-figure-02.webp)

4. CMD、CLK、データに関するオーバーシュートチェック、シリーズの終了はヘルプが必要となる場合があります。 たとえば強いCLKリングは、ロジックエラーが発生する可能性があります。

![オリジナルスクリーンショットや図形、PDFページ21、図40](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p021-figure-01.webp)

5. VCC ripple をチェックし、適切なフィルタリングコンデンサを検討してください。

6. プリプログラムされたメモリでは、EXT CSD の設定を確認してください。

ソースEXT CSDの設定: バイト179 = 0x08 (ACKなしでboot1から起動します)。 バイト167 = 0x1F; バイト162 = 0x01(有効リセットピン)。 デフォルトで他のすべての設定を残します。 これらは、プラットフォーム固有のソース値であり、ユニバーサルプログラミングの指示ではありません。いくつかの設定は不可逆的である可能性があります。

RK312X、RK3228、RK3366、RK3288およびRK3399のために、供給は書き込みの後でMASKROMで残っていると通常1つまたはより不正確に接続されたEMMC D0-D7ラインを示します。

### 3.3. . EMMC 装置はリセットの後でブートに失敗します {#33-emmc-device-fails-to-boot-after-reset}

SoCのEMMC_PWENが、ソースのRTS_nと呼ばれるEMMCピンに接続していることを確認してください。 実際の回路図とデータシートのシグナル名を検証します。この潜在的な誤ったラベルからの接続を妨げないでください。

RK3188、PX3、PX2、RK3066、RK3168の事前プログラミングファームウェアでは、ソースはEXTCSDバイト162 = 0x01が必要です。

### 3.4. . EMMCのLOADER前の長い遅れ {#34-long-delay-before-loader-on-emmc}

ソースは、NAND検出に入ったBOOTROMへの遅延を属性として、数秒かかります。 チェックをフォローします。

1. 回路図/レイアウト、CMDおよびDATA0-DATA7のプルアップ(推奨10K)、およびはんだのジョイントを点検して下さい。 NCピンでEMMC信号をルートしない 基板は、NCピンでDATA6を接続し、その結果、ゆっくりとブートをブートします。

![オリジナルスクリーンショットや図形、PDFページ 22, 図41](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p022-figure-01.webp)

2. パワーアップでDATA0-DATA7を測定(ソースは最初の信号DATOを綴ります)。 データは、この例では2usより下回る必要があります。 図2は、図1の赤字領域を拡張し、上昇時間を測定します。

図1:

![オリジナルスクリーンショットや図形、PDFページ23、図42](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p023-figure-01.webp)

図2: 上昇時間波形を拡大。

![オリジナルスクリーンショットや図形、PDFページ23、図43](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p023-figure-02.webp)

### . . . Android が実行している間、EMMC はエラーを読み書きします {#35-emmc-readwrite-errors-while-android-runs}

考えられる原因:

1. 動作中に電圧が崩壊するVCC/VCCQ供給が不足しています。

2. 気孔のルーティングと重度の干渉。

救済:

1. Wi-Fi などの外部アクティビティが EMMC の電源を妨害するかどうかをチェックします。 ソースは別の供給をお勧めします。
2. 振動計でバスのタイミングを測定します。 たとえば、DDRモードのCLKエッジが低下する時に不十分な保持時間を示します。これは、ロジックエラーを引き起こす可能性があります。

![オリジナルスクリーンショットや図形、PDFページ 24, 数字 44](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p024-figure-01.webp)

### 3.6. . EMMCのパワー消費量 {#36-emmc-power-consumption}

ソースは100-300mAを引用し、読み書きとスタンバイで100-700uAを引用します。 消費は速度モード、EMMCの頻度/容量、インターフェイス電圧、温度、製造業者プロセスおよび引き込み抵抗によって決まります。 以下は、ユニバーサル・リミテッドではなく、指定されていないEMMCモデルの典型的な例です。

![オリジナルスクリーンショットや図形、PDFページ 25, 図45](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p025-figure-01.webp)

タブ= 25°C @3.3V

| モード | 最大/型の値 | ユニット |
| --- | --- | --- |
| 自動睡眠 | 350 | uA |
| 睡眠(CMD5) | 200 最高;130 典型的な | uA |
| 読み込み: デフォルト速度 | 100 | mA |
| 読む: 高速 | 200 | mA |
| Write: デフォルト速度 | 100 | mA |
| 書き込み: 高速 | 200 | mA |

VCC:2.7V–3.6V;最高のripple60mVピークツーピークピーク。

[Rockchip](https://www.rock-chips.com/)・[ArmSoM](https://docs.armsom.org/)

{% endraw %}
