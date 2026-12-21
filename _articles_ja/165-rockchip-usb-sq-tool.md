---
title: RockchipUSB SQツール:USB2.0/USB3.1 PHYチューニングとコード統合
description: RockchipUSB SQツール:USB2.0/USB3.1 PHYチューニングとコード統合 — V1.8.0
excerpt: RockchipUSB SQツール:USB2.0/USB3.1 PHYチューニングとコード統合
translation_key: 165-rockchip-usb-sq-tool
slug: 165-rockchip-usb-sq-tool
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- PHY
- Linux
- 信号
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipUSB SQツール:USB2.0/USB3.1 PHYチューニングとコード統合

中国のRK-SM-YF-195 V1.8.0からのArmSoMのプラットホームの参照。 ソースリスト Linux 4.4/4.19/5.10/6.1 と RT-Thread; チップ/ポートのサポートは、以下です。 実際のArmSoMボード、BSP、PHYドライバを検証します。すべてのボードがサポートされていない。 付属のペアに英語PDFが存在しません。英語/ロシア語/ドイツ語のフル翻訳は、中国語の13図をすべて使用しています。 ソースは、PHY マニュアルが公開されていないことを説明し、TRM は詳細な PHY レジスタを欠いている; ツールは、コンプライアンステストと調整コマンドを提供し、PHY ドライバーリファレンスコードを生成することでデバッグを簡素化します。 チューニングやハードウェアテストは行いません。

ソースの洞窟: §3.13 RK3562 は `}` ではなく `]` で終了します。 ソースページはこれを確認します。そのため、保持され、直接コンパイルできません。 §3.25/3.26のエリプシス例はパッチを完成させません。 §2.1 USB3.1 リストのオムツRK3588Sが、表2にはそれが含まれています。 両方は保持され、実際のサポートは確認が必要です。 TXPREEMPPLUSEは、書面で保持されます。 中国語の図の中のツールテキストは再描画されません。 パラメータ値が大きいので、自動的に値が向上しません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipUSB SQツール](https://redmine.rock-chips.com/documents/113)

## 1. . RockchipUSB PHY信号チューニング {#1-rockchip-usb-phy-signal-tuning}

実際のアプリケーションにおけるUSB信号品質の問題は、ハードウェア回路の改善やソフトウェアでUSB PHYレジスタのチューニングにより対処できます。 どちらの場合も、USB の目図を最初に測定し、分析および調節のためのレポートを使用します。 RockchipUSB SQツールは、故障した眼テスト、信号品質やPHY供給電圧差、予期しない切断、および不正侵入を検出できない原因による列挙障害のためのソフトウェア調整を提供します。 信号の問題は、ハードウェアに依存します。, 貧しい/長いケーブルや過度の痕跡やケーブルのインピーダンスを含みます. ハードウェアを最初に改善します。ハードウェアの改良が利用できなくなった場合にのみソフトウェアチューニングを検討してください。

## 2. . RockchipUSB SQツールインターフェイス {#2-rockchip-usb-sq-tool-interface}

### 2.1 メインウィンドウ {#21-main-window}

USB 2.0チューニング対応 RK1808, RK1820, RK2116, RK2118, RK3036, RK312X, RK3228, RK3288, RK3308, RK3308B-S, RK3326, RK3326S, RK3328, RK3399, RK3506, RK3528, RK3562, RK3566, RK3568, RK3576, RK3588, RK3588S, RV1103, RV1103B, RV1106, RV1109, RV1126, RV1126B, RV1126B-P, PX30 とりあえず PX30S. RK3328 現在サポートしているだけ USB2 .0 OTGとHOSTチューニングではなく、 USB3 .0 U2PHY.. USB 3.1 チューニング対応 RK1808, RK1820, RK3399, RK3528, RK3562, RK3566, RK3568, RK3576, RK3588 とりあえず RV1126B ; 開発/検証後に他のプラットフォームが計画されています。 ツールはWindows上でのみ実行されます。 ソースのダウンロード: https://redmine.rock-chips.com/documents/113 . . . Rockchip USB SQ Tool.exe を開きます。図1のプラットフォームセレクターが表示されます。 プラットフォームボタンを選択して、チューニングウィンドウを開きます。

![中国ソースからのインターフェース図](/docs/rockchip-usb-sq-tool/assets/cn-p006-figure-01.webp)

図1. USB SQツールメインウィンドウ。 一部のプラットフォームでは、同じ PHY チューニングインターフェースを共有しているため、グループを表しています。 表1と2は、USB2.0とUSB3.1プラットフォームをマッピングして、その例のインターフェイスにマップします。

表1. USB2.0 PHYインターフェイス例。

| プラットフォーム | インターフェイスを調整する例 PHY |
| --- | --- |
| RK1808 | RK1808 USB2.0 調整インターフェイス |
| RK3036、RK312X、RK3228、RK3308、RK3326、RK3328 、RK3399、PX30 | RK3399 USB2.0 調整インターフェイス |
| RK1820、RK3308B-S、RK3326S、RK3506、RK3528、RK3562、RK3566、 RK3568、RV1126B、RV1126B-P、PX30S | RK3568 USB2.0 調整インターフェイス |
| RK3576、RK3588、RK3588S | RK3588 USB2.0 調整インターフェイス |
| RK2116、RK2118、RV1103、RV1103B、RV1106 | RV1106 USB2.0 調整インターフェイス |
| RV1109、RV1126 | RV1109 USB2.0 調整インターフェイス |

表2. USB3.1 PHYインターフェイス例。

| プラットフォーム | インターフェイスを調整する例 PHY |
| --- | --- |
| RK1808 | RK1808 USB3.1 調整インターフェイス |
| RK1820 | RK1820 USB3.1 調整インターフェイス |
| RK3399 | RK3399 USB3.1 調整インターフェイス |
| RK3528、RK3562、RK3566、RK3568、RV1126B | RK3528 USB3.1 調整インターフェイス |
| RK3576、RK3588、RK3588S | RK3588 USB3.1 調整インターフェイス |

ツールに示されているチューニング順に従ってください。 以前の手順が結果を改善したり、要件を満たしていない場合にのみ、次のステップに進みます。 無視できない効果のある手順はスキップされることがあります。 信号調整は危険を運びます:盲目に調節しません。 適度な変化を生じながら、目を引く図を理想的に観察します。 要件が満たされているとき、より大きな設定は必ずしも良くないため、停止します。 ユーザーは、リスクを自ら評価しなければなりません。

### 2.2 RK1808 USB2.0 調整インターフェイス {#22-rk1808-usb20-tuning-interface}

RK1808 USB2.0 チューニングは、RK3568と同じパラメータを持っています。 RK3568とは異なり、PHYレジスタには、上-16ビットのwrite_enableビットが搭載されているため、初期値を読み込むことは不要です。 パラメーターの説明は RK3568 USB2.0 サブセクションにあります。

![中国ソースからのインターフェース図](/assets/localized/figures/en/1ee969962805c20a4dcf.webp)

図2. RK1808 USB2.0 PHYの調整インターフェイス

### 2.3 RK3399 USB2.0 調整インターフェイス {#23-rk3399-usb20-tuning-interface}

RK3399 USB2.0はTYPE-C0、TYPE-C1、HOST0およびHOST1を支えます。 調整手順:

1. 左の赤のボックス1でテストインターフェイスを選択します。右側のフィールドはSQテストコマンドを自動的に生成します。

2. 赤い箱のパラメーターを選択します。2. チェックボックスを使用して、プリエンファサイズを選択します。他の項目は、タイプされた値またはアップ/ダウンボタンを受け入れるボックス4などの制御を使用します。 各項目は有効な範囲および記述を示します。

3. パラメータを選択し、赤のボックス3で確認を押します。 隣接するフィールドは io コマンドを生成し、コード出力は box 5 で参照コードを生成します。

![中国ソースからのインターフェース図](/assets/localized/figures/en/bb34ee32a153682f7f7d.webp)

図3. RK3399 USB2.0 PHY 調整インターフェースRK3399 USB2.0 信号調整パラメータ。 

表3. RK3399 USB2.0信号調整パラメータ

| パラメータ | 説明 |
| --- | --- |
| プリエンファサイズ | HS Tx の事前エンファシスを調節して下さい |
| 袖口率 | HS Tx の目の袖口率を調節して下さい |
| 補償電圧 | HS Txの電圧口径測定を調節して下さい;それを上げることは目の高さを高めます |
| 報酬の流れ | HS Txの現在の口径測定を調節して下さい;それを上げることは目の高さを高めます |
| 強度を事前にエンファサイズ | HS Txの事前エンパシス強度を調整する |
| バイパスODT &amp;のドライバーの強さ | 補償回路のバイパス自動抵抗調整で、眼の高さを調整 |
| シュケルチ | HS Rx のスクリュックのしきい値を調整します |
| リモート接続検出 | HS の切断境界を調整します。; HOST のみ |

### 2.4 RK3568 USB2.0 調整インターフェイス {#24-rk3568-usb20-tuning-interface}

RK3568 USB2.0はOTG、HOST1、HOST2およびHOST3を支えます。 調整手順:

1. 左の赤のボックス1でテストインターフェイスを選択します。右側のフィールドはSQテストコマンドを自動的に生成します。

2. RK3568 USB2.0 PHYは、上限16ビットwrite_enableビットの欠如を登録します。 関係のないビットや未調整ビットの変更を避けるため、赤のボックス2でコマンドを使用して初期登録値を読み込み、その右側に初期値フィールドに入力します。

3. 赤い箱3のパラメーターを選択します。 プリエンファサイズはチェックボックスを使用します。他の項目は、手動入力またはアップ/ダウンボタンで、ボックス5などの制御を使用します。 各項目は範囲および記述を供給します。

4. 赤い箱4で確認して下さい。 隣接フィールドは、io コマンドとコード出力をボックス 6 で生成し、参照コードを生成します。 重要:初期値フィールドにはデフォルトが含まれている。 手動で置換されていない場合、それらのデフォルトはチューニングに影響する可能性があります。 常に現在のレジスタ値を読み、テストの前に入力します。

![中国ソースからのインターフェース図](/assets/localized/figures/en/84f1861ff683aea3953a.webp)

図4. RK3568 USB2.0 PHYインターフェイス。 4つのカテゴリが提供されます:SQ、スクレンチのしきい値、切断しきい値およびB_Sessionvalid。 SQは、前エンファシス、目の高さ、足の率およびドライブの強さを調節します。 表4は、パラメータをリストします。

| パラメータ | 説明 |
| --- | --- |
| プリエンファサイズ | HS Tx の事前エンファシスを調節して下さい |
| HSの目の高さ | HS Txの目の高さを調節して下さい |
| HS ODT 値 | 45Ω ODT抵抗を調節して下さい。 より高い入力は抵抗を下げ、目の高さを高めます、またFS/LSの袖の速度を高めます |
| 袖口率 | HSの目の袖口率を調節して下さい;効果は小さいです |
| シュケルチ | HS Rx のスクリュックのしきい値を調整します |
| リモート接続検出 | 切断しきい値を調整する; 停止のみ |
| B_Session 有効な | VBUS DETのしきい値を調整します。デバイスのみ |

RK3568 USB2.0 スクリュック:長持ち、品質不良、高インピーダンスケーブルは高速デバイスの列挙を防ぐことができます。 PHYノイズのしきい値は通常、150mVです。 ケーブル減衰は、150mVの下の有効な信号を下げることができ、それらが騒音として扱われる原因になります。 スクリュックチューニングは、通常、125mVまたは112.5mVに適度に閾値下げすることができます。

RK3568 は、閾値の切断を解除します。ホストの切断検出チューニングを使用します。 典型的なRockchipホストの添付ログは以下に従います:

```text
[ 1204.092638] usb 1-1: new high-speed USB device number 3 using ehci-platform
[ 1204.280373] usb 1-1: New USB device found, idVendor=058f, idProduct=6387, bcdDevice= 1.04
[ 1204.280449] usb 1-1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 1204.280476] usb 1-1: Product: Mass Storage
[ 1204.280498] usb 1-1: SerialNumber: FA45A19C
```

典型的なRockchipホストの切断ログ:

```text
[ 985.341233] usb 1-1: USB disconnect, device number 2
```

1) USB2.0 デバイスを解凍しない。 削除が切断ログを生成しない場合は、次の改善を試してください。

1. EOP の事前エンファシスを有効にします。, デフォルトで SDK で無効に, 図 5 で示されているように.

![中国ソースからのインターフェース図](/assets/localized/figures/en/38a55f524ce61936f05d.webp)

図5. EOP の事前エンファシスを有効活用する。

2. ホストの切断しきい値を減らす。 一部のRockchipチップは、EOP調整はありません。実際のツールインターフェイスに従ってステップ1をスキップします。 ステップ1が明確な改善を与えなければステップ1に加えてステップ2を実行しない。 しきい値を減らすことは、通常の使用中に自発的な切断を引き起こす可能性があること。 このリスクを評価する。

2) 通常の動作中にUSB2.0の切断を解凍:ホストの切断しきい値を増やすようにしてください。 接続が不利な状態ではないため、デバイスの故障やハードウェアの状態がしばしば責任を負います。そのため、盲目的に調整しないでください。 EOP の事前エンファシスは、SDK でデフォルトで既にオフされます。追加の非処理の書き込みは必要ありません。 過剰なしきい値が増加すると、プラグの検出を防ぐことができます。

RK356X B_Sessionvalidチューニングは、USBデバイス(ADB/MTP)を認識し、検出後に紛失してもPCが失敗するアドレスをアドレスします。 電圧決定閾値の下げをお試しください: デフォルト 3'b000; 推奨ソース設定は 3'b111 (7) または 3'b101 (5) です。

デバイス接続障害の3つの主要なハードウェア原因:低VBUS(4.7Vが一般的に問題を引き起こしている)。過度のUSB_AVDD1V0は、または有効な残留検出を防ぐ1.2Vにそれを上げ、;過度の論理電圧のさざ波、コントローラを破壊する。

### 2.5 RK3588 USB2.0 調整インターフェイス {#25-rk3588-usb20-tuning-interface}

RK3588 USB2.0はタイプC0、タイプC1、USB2.0 HOST0およびUSB2.0 HOST1を支えます。 ステップ:

1. 左の赤のボックス1でテストインターフェイスを選択します。右側のフィールドはSQテストコマンドを自動的に生成します。

2. 上下ボタンを入力または使用することにより、赤のボックス2でパラメータを選択します。 各項目は範囲および記述を示します。

3. パラメータを選択し、赤のボックス2で確認を押します。 隣接フィールドは io コマンドを生成し、コード出力をボックス 3 で生成します。

![中国ソースからのインターフェース図](/assets/localized/figures/en/370bda39ef8a8d498fef.webp)

図6. RK3588 USB2.0 PHY 調整インターフェースRK3588 USB2.0 信号調整パラメータ。 

表5. RK3588 USB2.0信号調整パラメータ

| パラメータ | 説明 |
| --- | --- |
| TXRISE | HS Txの旋回速度を調整して上昇/降下時間を変更 |
| TXPREEMPAMP | HS Tx の事前エンファシスの流れを調節して下さい |
| TXPREEMPPLUSE | 事前エンファシス電流デューティサイクルを調整します。 TXPREEMPAMP TUNE が有効 |
| TXHSXV | HS Tx DP/DMの交差電圧を調節して下さい;明らかな変更無し |
| TXVREF | HS Tx DC電圧を調整します。目の大きさを視覚的に変更します |
| TXRES | HS Txインピーダンスを調整します。振幅と上昇/降下時間を変更します |
| TXFSLS | FS/LS Txインピーダンスを調整します。振幅、上昇/降下時間、交差電圧およびデューティサイクルを変更します。 |
| ファースト・ディコネクトの検出 | 切断しきい値を調整する; 停止のみ |

### 2.6 RV1106 USB2.0 調整インターフェイス {#26-rv1106-usb20-tuning-interface}

RV1106 USB2.0は、プレエンファシス、その強度、ODT、目の高さ、スクリュック、バリド、および切断しきい値をサポートしています。 RV1103 と RV1103B は VBUS DET パッケージ ピンを欠いているため、Bvalid を調整できません。他のオプションは RV1106 にマッチします。

![中国ソースからのインターフェース図](/assets/localized/figures/en/d3a9f7d9ed3cd96bf660.webp)

図7. RV1106 USB2.0 PHYの調整インターフェイス

表6. RV1106 USB2.0信号調整パラメータ

| パラメータ | 説明 |
| --- | --- |
| プリエンファサイズ | HS Tx の事前エンファシスを調節して下さい; デフォルトによって有効にして下さい |
| 強度を事前にエンファサイズ | HS Tx の事前エンファシス強度を調整します。事前エンファシスが有効になっている場合にのみ登録が有効です |
| HS ODT 値 | 45Ω ODTの抵抗を調節して下さい。 より高い入力は抵抗を下げ、FS/LSの袖口率に影響を与えないで目の高さを上げます |
| 目の高さ | HS Tx の目の高さを調節して下さい。 4:470mV はまた破片の論理電圧 &gt; 850mV を要求します |
| シュケルチ | HS Rx のスクリュックのしきい値を調整します |
| バルディド | VBUS DETのしきい値を調整します。デバイスのみ |
| リモート接続検出 | 切断しきい値を調整する; 停止のみ |

### 2.7 RV1109 USB2.0 調整インターフェイス {#27-rv1109-usb20-tuning-interface}

RV1109 USB2.0は、足のレート、目の高さ、スクリュックをサポートし、しきい値を切断します。 RV1126 には同じオプションがあります。

![中国ソースからのインターフェース図](/assets/localized/figures/en/8334c5bb4fd76c520bf9.webp)

図8. RV1109 USB2.0 PHYの調整インターフェイス



表7. RV1109 USB2.0信号調整パラメータ

| パラメータ | 説明 |
| --- | --- |
| 袖口率 | HS Tx の目の袖口率を調節して下さい |
| 目の高さ | HS Txの目の高さを調節して下さい |
| シュケルチ | HS Rx のスクリュックのしきい値を調整します |
| リモート接続検出 | 切断しきい値を調整する; 停止のみ |

### 2.8 RK1808 USB3.1 調整インターフェイス {#28-rk1808-usb31-tuning-interface}

RK1808 USB3.1はTxのドライバーの電圧、Txのドライバーの振動およびTxのドライバーの予備エンパシスの強さを支えます。

![中国ソースからのインターフェース図](/docs/rockchip-usb-sq-tool/assets/cn-p018-figure-01.webp)

図9。 RK1808 USB3.1 PHYの調整インターフェイス

表8. RK1808 USB3.1信号調整パラメータ

| パラメータ | 説明 |
| --- | --- |
| TXのドライバーの電圧 | Tune TxはTXP/TXNの差動信号の共通モード電圧を出力しました |
| TX ドライバースイング | Tune Txドライバースイング |
| TXドライバの事前エンファシス強度 | Tune Txドライバプレエンファシス強度 |

### 2.9 RK1820 USB3.1 調整インターフェイス {#29-rk1820-usb31-tuning-interface}

RK1820 USB3.1は完全なTxswingおよびTxmarginの低い振動およびTxmargin、Tx Deemphasisおよびブーストのレベルを支えます。 ステップ:

1. RK1820 USB3.1はPHY ID構成を支えます。 赤いボックス1でコマンドを使用してレジスタを読んで、レジスタ値フィールドに値を入力します。そうしないとエラーが報告されます。

2. 赤いボックス2で起動して、確認ボタンを有効にします。

3. パラメータを選択し、赤のボックス3で確認を押します。 隣接するフィールドは io コマンドを生成し、コード出力をボックス コード出力でコード出力が参照コードを生成します。

![中国ソースからのインターフェース図](/assets/localized/figures/en/b271cdd3e8649ee2da49.webp)

### 2.10 RK3399 USB3.1の調整インターフェイス {#210-rk3399-usb31-tuning-interface}

RK3399 USB3.1はOTG0およびOTG1を支えます。 ステップ:

1. 左の赤のボックス1でテストインターフェイスを選択します。右側のフィールドはSQテストコマンドを自動的に生成します。

2. RK3399 USB3.1は、Type-Cの向きの両方を検出します。 Type-Cケーブルを正しく取り付けて、ボックス2のコマンドを使用してオリエンテーションレジスタを読んで、その値を入力します。そうしないとエラーが表示されます。

3. プレスボックス3でスタートします。 箱1のインターフェース選択が利用できなくなり、箱5で確認するとアクティブになります。

4. RK3399 USB3.1 PHYは、上限16ビットwrite_enableビットの欠如を登録します。 関係のないビットや未調整ビットの変更を避けるため、赤のボックス4でコマンドを使用して初期登録値を読み込み、その右側に初期値フィールドに入力します。

5. パラメータを選択し、赤のボックス5で確認を押します。 隣接フィールドは io コマンドを生成し、コード出力は ボックス 6 で参照コードを生成します。

![中国ソースからのインターフェース図](/assets/localized/figures/en/cfba2426ee4f2b3c2be6.webp)

図10. RK3399 USB3.1 PHY 調整インターフェースRK3399 USB3.1 信号調整パラメータ。 

表9. RK3399 USB3.1信号調整パラメータ

| パラメータ | 説明 |
| --- | --- |
| ポストのレベラー | Tx のブースト レベルを調節して下さい |

### 2.11 RK3528 USB3.1 調整インターフェイス {#211-rk3528-usb31-tuning-interface}

RK3528 USB3.1は完全なTxswingおよびTxmarginの低い振動およびTxmargin、Tx Deemphasisおよびブーストのレベルを支えます。 RK3562 と RK3568 は、これらのオプションを共有します。

![中国ソースからのインターフェース図](/assets/localized/figures/en/c4de060c0f443eb7b3b9.webp)

図11 RK3528 USB3.1 PHYの調整インターフェイス

表 10. RK3528 USB3.1信号調整パラメータ

| パラメータ | 説明 |
| --- | --- |
| 完全なTxswingおよびTXmargin | フルスイング/Txmarginチューニング:TX_SWINGとTX_MARGIN[2:0] 共同でTx出力振幅を制御する |
| 低スイングとTxmargin | 低い振動/Txmargin 調整;完全な Tx の振動、別のレベルと同じ機能 |
| TX デンプハシス | 送信機の非emphasisのレベルを構成して下さい |
| ブーストレベル | Tx のブースト レベルを調節して下さい |

### 2.12 RK3588 USB3.1 調整インターフェイス {#212-rk3588-usb31-tuning-interface}

RK3588 USB3.1の調整はUSB3-OTG0 (USB3&amp;Dpの櫛Phy0)、カバーします USB3-OTG1 (USB3&amp;Dpの櫛Phy1)およびUSB3-HOST2 (USB3&amp;PCIE&amp;SATAの櫛Phy)。 ステップ:

1. 左の赤のボックス1でテストインターフェイスを選択します。右側のフィールドはSQテストコマンドを自動的に生成します。

2. USB3-OTG0/1 では、まず、CombPhy0/1 のオリエンテーションレジスタをボックス2で読み、その値を入力します。 0xCx または 0x3x にマッチして、エラーが現れます。 読みが失敗した場合(通常、Type-C で)、テストの下のポートに USB ケーブルを取り付けます。CombPhy0/1 がアクティブで、再度読みます。

3. USB3-HOST2のスキップ箱2のため、箱3のSTARTを押して下さい。

4. START の後、USB3-OTG0/1 は箱 5 の左側の Confirm ボタンを活動化させ、箱 6 の右側の USB3-HOST2 ボタンを無効にします; HOST2 はこれを逆転させます。

5. RK3588 USB3.1 PHYは、上限16ビットwrite_enableビットの欠如を登録します。 関係のないビットや未調整ビットの変更を避けるため、赤のボックス4でコマンドを使用して初期登録値を読み込み、その右側に初期値フィールドに入力します。

6. パラメータを選択し、赤のボックス5で確認を押します。 隣接フィールドは io コマンドを生成し、コード出力は ボックス 7 で参照コードを生成します。

![中国ソースからのインターフェース図](/assets/localized/figures/en/a230a04adf4e2fbb29af.webp)

図12. RK3588 USB3.0 PHY 調整インターフェースRK3588 USB3.1 信号調整パラメータ。 

表11. RK3588 USB3.1信号調整パラメータ

| パラメータ | 説明 |
| --- | --- |
| TX ドライバーメインタップレベル(USB3-OTG) | SS Txの電圧を調節して下さい |
| TX Pmosの現在の制御(USB3-OTG) | SS Tx を現在の調節して下さい;電圧調整が不十分な場合だけ使用して下さい |
| TX De-emphasis(USB3-OTG) | SS Txの非空襲を調節して下さい |
| TXの袖の速度(USB3-OTG) | SS Txの袖口率を調節して下さい |
| 完全なTxswingおよびTXmargin (USB3-HOST) | フルスイング/Txmarginチューニング:TX_SWINGとTX_MARGIN[2:0] 共同でTx出力振幅を制御する |
| 低スイングとTxmargin(USB3-HOST) | 低い振動/Txmargin 調整;完全な Tx の振動、別のレベルと同じ機能 |
| TX De-emphasis(USB3- HOST) の | 送信機の非emphasisのレベルを構成して下さい |

## 3. . USB PHY チューニングコードを生成 {#3-generated-usb-phy-tuning-code}

### 3.1 RK1808 USB2.0 PHY {#31-rk1808-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` の `rk1808_usb2phy_tuning()` でコードをチューニング RK1808 USB2.0 を追加します。

```text
static int rk1808_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG/Host PHY Tuning Code */
}
```

### 3.2 RK1820 USB2.0 PHY {#32-rk1820-usb20-phy}

`bsp/rockchip/common/hal/lib/hal/src/hal_usb_phy.c` の `HAL_USB_HsPhyInit()` でコードをチューニング RK1820 USB2.0 を追加します。

```text
HAL_Status HAL_USB_HsPhyInit(uint8_t id)
{
    ...
#elif defined(SOC_RK1820)
    /* OTG/Host PHY Tuning Code */
#elif defined(XXXX)
    ...
}
```

### 3.3 RK2116 USB2.0 PHY {#33-rk2116-usb20-phy}

`bsp/rockchip/common/hal/lib/hal/src/hal_usb_phy.c` の `HAL_USB_HsPhyInit()` でコードをチューニング RK2116 USB2.0 を追加します。

```text
HAL_Status HAL_USB_HsPhyInit(uint8_t id)
{
    ...
#elif defined(RKMCU_RK2116)
    /* OTG PHY Tuning Code */
#elif defined(XXXX)
    ...
}
```

### 3.4 RK2118 USB2.0 PHY {#34-rk2118-usb20-phy}

`bsp/rockchip/common/hal/lib/hal/src/hal_usb_phy.c` の `HAL_USB_HsPhyInit()` でコードをチューニング RK2118 USB2.0 を追加します。

```text
HAL_Status HAL_USB_HsPhyInit(uint8_t id)
{
    ...
#elif defined(RKMCU_RK2118)
    /* OTG PHY Tuning Code */
#elif defined(XXXX)
    ...
}
```

### 大画像 : RK3036/RK312X USB2.0 PHY {#35-rk3036rk312x-usb20-phy}

RK3036 は、現在カーネル 3.10 のみをサポートしています。 のコードを`kernel/drivers/usb/dwc_otg_310/usbdev_rk3036.c`に`usb20otg_hw_init()`に追加します。

```text
static void usb20otg_hw_init(void) {
    .../* OTG/Host PHY Tuning Code */
}
```

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` で `rk312x_usb2phy_tuning()` のコードをチューニングする RK312X を追加します。

```text
static int rk312x_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG/Host PHY Tuning Code */
}
```

### 3.6 RK3228 USB2.0 PHY {#36-rk3228-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` で `rk3228_usb2phy_tuning()` のコードをチューニングする RK3228 を追加します。

```text
static int rk3228_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG/Host PHY Tuning Code */
}
```

### 3.7 RK3288 USB2.0 PHY {#37-rk3288-usb20-phy}

RK3288 には、PHY ドライバーバージョンが2つあります。 カーネル4.4以上、または4.19でカーネル4.1以降、カーネル4.4.19以降でカーネルバージョン4.4を選択します。 これは、io コマンドではなく生成されたコード形式のみに影響します。 4.19 年、`kernel/drivers/phy/rockchip/phy-rockchip-usb.c` で `rk3288_usb_phy_probe_init()` に調整をつけて下さい。 3つのUSBポートは、各変換されたコードのフラグメントの前にレジスタオフセット条件が必要です。 OTGコード:

```text
if (rk_phy->reg_offset == 0x320) {
    ... /* OTG PHY Tuning Code */
}
```

HOST1コード:

```text
if (rk_phy->reg_offset == 0x334) {
    ... /* HOST1 PHY Tuning Code */
}
```

HOST2コード:

```text
if (rk_phy->reg_offset == 0x348) {
    ... /* HOST2 PHY Tuning Code */
}
```

RK3288 カーネル 4.4 ドライバー: `kernel/drivers/usb/dwc_otg_310/usbdev_rk32.c`。 ODGコードを`usb20otg_hw_init()`、HOST1に`rk_ehci_hw_init()`、HOST2に`usb20host_hw_init()`に差し込みます。

### 3.8 RK3308B_S/RK3308 USB2.0 PHY {#38-rk3308b_srk3308-usb20-phy}

のために RK3308B_S , 末尾にコードを追加します。 `soc_is_rk3308bs()` ブランチ `rk3308_usb2phy_tuning()` でん `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
if (soc_is_rk3308bs()) {
    ... /* OTG/HOST PHY Tuning Code */
}
```

RK3308 の場合、`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` の `rk3308_usb2phy_tuning()` にコードを付加します。

```text
if (soc_is_rk3308bs()) {
    ...
} else {
    .../* OTG/HOST PHY Tuning Code */
}
```

### 3.9 RK3326S/PX30S/RK3326/PX30/RK3328 USB2.0 PHY {#39-rk3326spx30srk3326px30rk3328-usb20-phy}

RK3326S/PX30S の場合、`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` の `rk3328_usb2phy_tuning()` の `soc_is_px30s()` ブランチにコードを付加します。

```text
if (soc_is_px30s()) {
    .../* OTG/HOST PHY Tuning Code */
}
```

RK3326/PX30/RK3328 の `rk3328_usb2phy_tuning()` の他の枝にコードを、`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` で加えて下さい。

```text
if (soc_is_px30s()) {
    ...
} else {
    .../* OTG/HOST PHY Tuning Code */
}
```

### 3.10 RK3399 USB2.0 PHY {#310-rk3399-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`の`rk3399_usb2phy_tuning()`で`if (!of_property_read_bool(node, "rockchip,u2phy-tuning"))`の前にRK3399 USB2.0調整を加えて下さい。 TYPE-C0/HOST0は0xe450でPHYを共有します;TYPE-C1/HOST1は0xe460を共有します。 生成されたコードをレジスタアドレス条件でプレフィックスして、これらの4つのポートを区別します。

```text
if (rphy->phy_cfg->reg == 0xe450) {
    .../* TYPE-C0/HOST0 PHY Tuning Code */
} else {
    ... /* TYPE-C1/HOST1 PHY Tuning Code */
}
if (!of_property_read_bool(node, "rockchip,u2phy-tuning"))
    return ret;
```

### 3.11 RK3506 USB2.0 PHY {#311-rk3506-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` の `rk3506_usb2phy_tuning()` でコードをチューニング RK3506 USB2.0 を追加します。

```text
static int rk3506_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* USB2.0 PHY Tuning Code */
}
```

### 3.12 RK3528 USB2.0 PHY {#312-rk3528-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` の `rk3528_usb2phy_tuning()` でコードをチューニング RK3528 USB2.0 を追加します。

```text
static int rk3528_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* USB2.0 PHY Tuning Code */
}
```

### 3.13 RK3562 USB2.0 PHY {#313-rk3562-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` の `rk3562_usb2phy_tuning()` でコードをチューニング RK3562 USB2.0 を追加します。

```text
static int rk3562_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* USB2.0 PHY Tuning Code */
]
```

### 3.14 RK3568/RK3566 USB2.0 PHY {#314-rk3568rk3566-usb20-phy}

RK3568/RK3566 のコードは `rk3568_usb2phy_tuning()` に `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` に付属しています。 RK3568 OTG/HOST1の共有の基盤0xfe8a0000;HOST2/HOST3の共有0xfe8b0000。 生成されたコードの前にベースアドレス条件を使用します。 OTG/HOST1:

```text
if (rphy->phy_cfg->reg == 0xfe8a0000) {
    ... /* OTG/Host1 PHY Tuning Code */
}
```

HOST2/HOST3コード:

```text
if (rphy->phy_cfg->reg == 0xfe8b0000) {
    ... /* Host2/Host3 PHY Tuning Code */
}
```

### 3.15 RK3576 USB2.0 PHY {#315-rk3576-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`の`rk3576_usb2phy_tuning()`.0調整でRK3576 USB2.0を追加。 その2つのポートOTG0/OTG1は、`rphy->phy_cfg->reg`によって区別されます。

```text
static int rk3576_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
        unsigned int reg;
        int ret = 0;

        if (rphy->phy_cfg->reg == 0x0) {
            .../* OTG0 PHY Tuning Code */
        } else if (rphy->phy_cfg->reg == 0x2000) {
            .../* OTG1 PHY Tuning Code */
        }
        return ret;
}
```

### 3.16 RK3588 USB2.0 PHY {#316-rk3588-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` に `rk3588_usb2phy_tuning()` で調整する RK3588 USB2.0 を加えて下さい。 ディストリビューター TYPE-C0、TYPE-C1、HOST0、HOST1、`rphy->phy_cfg->reg`

```text
if (rphy->phy_cfg->reg == 0x0000) {
    .../* TYPE-C0 PHY Tuning Code */
} else if (rphy->phy_cfg->reg == 0x4000) {
    .../* TYPE-C1 PHY Tuning Code */
} else if (rphy->phy_cfg->reg == 0x8000) {
    .../* HOST0 PHY Tuning Code */
} else if (rphy->phy_cfg->reg == 0xc000) {
    .../* HOST1 PHY Tuning Code */
}
```

### 3.17 RV1103/RV1106 USB2.0 PHY {#317-rv1103rv1106-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` で `rv1106_usb2phy_tuning()` の調整コードを RV1103/RV1106 に追加します。

```text
static int rv1106_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG PHY Tuning Code */
}
```

### 3.18 RV1103B USB2.0 PHY {#318-rv1103b-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` で `rv1103b_usb2phy_tuning()` のコードをチューニングする RV1103B を追加します。

```text
static int rv1103b_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG PHY Tuning Code */
}
```

### 3.19 RV1109/RV1126 USB2.0 PHY {#319-rv1109rv1126-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-naneng-usb2.c` で `rv1126_usb2phy_tuning()` の調整コードを RV1109/RV1126 に追加します。

```text
static int rv1126_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    if (rphy->phy_cfg->reg == 0xff4c0000) {
        .../* OTG PHY Tuning Code */
    }
    if (rphy->phy_cfg->reg == 0xff4c8000) {
        .../* HOST PHY Tuning Code */
    }
}
```

### 3.20 RV1126B/RV1126B-P USB2.0 PHY {#320-rv1126brv1126b-p-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` に `rv1126b_usb2phy_tuning()` で RV1126B/RV1126B-P の調整コードを加えて下さい。

```text
static int rv1126b_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG/HOST PHY Tuning Code */
}
```

### 3.21 RK1808 USB3.1 PHY {#321-rk1808-usb31-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-combphy.c` に `rk1808_combphy_cfg` でコードをチューニング RK1808 USB3.1 を追加します。

```text
static int rk1808_combphy_cfg(struct rockchip_combphy_priv *priv)
{
    ...
    if (priv->phy_type == PHY_TYPE_PCIE) {
        ...
    } else if (priv->phy_type == PHY_TYPE_USB3) {
        ...
        /*
         * Tuning Tx:
         * offset 0x21b8 bit[7:4]: lane 0 TX driver swing
         * tuning bits with weight, "1111" represents the
         * largest swing and "0000" the smallest.
         */
        reg = readl(priv->mmio + 0x21b8);
        reg = (reg & ~0xf0) | 0xe0;
        writel(reg, priv->mmio + 0x21b8);

        .../* USB3.1 PHY Tuning Code */

        ...
    } else {
        dev_err(priv->dev, "failed to cfg incompatible PHY type\n");
        return -EINVAL;
    }
    return 0;
}
```

### 3.22 RK1820 USB3.1 PHY {#322-rk1820-usb31-phy}

`bsp/rockchip/common/hal/lib/hal/src/hal_usb_phy.c` に `HAL_USB_SsPhyInit()` でコードをチューニング RK1820 USB3.1 を追加します。

```text
HAL_Status HAL_USB_SsPhyInit(uint8_t id)
{
    ...
    switch (id) {
    case 0:
#ifdef COMB_PIPE_PHY0_BASE
    /* OTG PHY Tuning Code */
#endif
        break;
    case 1:
#ifdef COMB_PIPE_PHY1_BASE
    /* OTG PHY Tuning Code */
#endif
        break;
    default:
        break;
    }
    ...
}
```

### 3.23 RK3399 USB3.1 PHY {#323-rk3399-usb31-phy}

`kernel/drivers/phy/phy-rockchip-typec.c` に `tcphy_tx_usb3_cfg_lane()` でコードをチューニング RK3399 USB3.1 を追加します。

```text
static void tcphy_tx_usb3_cfg_lane(struct rockchip_typec_phy *tcphy, u32 lane)
{
    .../* OTG0/OTG1 PHY Tuning Code */
}
```

### 3.24 RK3528/RK3562/RK3566/RK3568 USB3.1 特長 {#324-rk3528rk3562rk3566rk3568-usb31-phy}

RK3528、RK3562およびRK3568 USB3.1コードは`kernel/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c`の対応するcombphy_cfg機能に所属します。 `rk3528_combphy_cfg`のRK3528のインサートポイントは以下のとおりです。

```text
case PHY_TYPE_USB3:
    ...
    /* Enable adaptive CTLE for USB3.0 Rx */
    val = readl(priv->mmio + 0x200);
    val &= ~GENMASK(17, 17);
    val |= 0x01;
    writel(val, priv->mmio + 0x200);
    ...
    .../* USB3.1 PHY Tuning Code */
    ...
    param_write(priv->phy_grf, &cfg->pipe_txcomp_sel, false);
    param_write(priv->phy_grf, &cfg->pipe_txelec_sel, false);
    param_write(priv->phy_grf, &cfg->usb_mode_set, true);
    break;
```

RK3562 インサートポイント `rk3562_combphy_cfg`:

```text
case PHY_TYPE_USB3:
    /* Set SSC downward spread spectrum */
    val = readl(priv->mmio + (0x1f << 2));
    val &= ~GENMASK(5, 4);
    val |= 0x01 << 4;
    writel(val, priv->mmio + 0x7c);
    ...
    .../* USB3.1 PHY Tuning Code */
    ...
    param_write(priv->phy_grf, &cfg->pipe_sel_usb, true);
    param_write(priv->phy_grf, &cfg->pipe_txcomp_sel, false);
    param_write(priv->phy_grf, &cfg->pipe_txelec_sel, false);
    param_write(priv->phy_grf, &cfg->usb_mode_set, true);
    break;
```

RK3566 と RK3568 のコードをシェアします。この点で `rk3568_combphy_cfg` に入力してください。

```text
case PHY_TYPE_USB3:
    ...
    /* Set PLL KVCO to min and set PLL charge pump current to max */
    writel(0xf0, priv->mmio + (0xa << 2));
    ...
    .../* USB3.1 PHY Tuning Code */
    ...
    param_write(priv->phy_grf, &cfg->pipe_sel_usb, true);
    param_write(priv->phy_grf, &cfg->pipe_txcomp_sel, false);
    param_write(priv->phy_grf, &cfg->pipe_txelec_sel, false);
    param_write(priv->phy_grf, &cfg->usb_mode_set, true);
```

### 3.25 RK3576 USB3.1 PHY {#325-rk3576-usb31-phy}

RK3576 USB3-OTG0 チューニングを`udphy_init()`に`kernel/drivers/phy/rockchip/phy-rockchip-usbdp.c`で追加。

```text
ret = udphy_status_check(udphy);
if (ret)
    goto assert_phy;
    .../* USB3-OTG0 PHY Tuning Code */
return 0;
```

RK3576 USB3-OTG1 チューニングを`rk3576_combphy_cfg()`に`kernel/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c`で追加。

```text
case PHY_TYPE_USB3:
    /* Set Rx squelch input filler bandwidth */
    writel(0x0d, priv->mmio + (0x14 << 2));
    ...
    .../* USB3-OTG1 PHY Tuning Code */
    ...
    param_write(priv->phy_grf, &cfg->pipe_txcomp_sel, false);
    param_write(priv->phy_grf, &cfg->pipe_txelec_sel, false);
    param_write(priv->phy_grf, &cfg->usb_mode_set, true);
    break;
```

### 3.26 RK3588 USB3.1 PHY {#326-rk3588-usb31-phy}

RK3588 USB3-OTG と USB3-HOST は、異なるインサートポイントを使用します。 USB3-OTG は、USB2.0 のような専用のチューニングインターフェイスがまだ欠いています。そのため、`kernel/drivers/phy/rockchip/phy-rockchip-usbdp.c` の `rk3588_udphy_init()` にコードを追加してください。

```text
ret = rk3588_udphy_status_check(udphy);
if (ret)
    goto assert_phy;
    .../* USB3-OTG PHY Tuning Code */
return 0;
```

RK3588 USB3-HOSTチューニングは、`kernel/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c`の`rk3588_combphy_cfg()`に所属しています。

```text
case PHY_TYPE_USB3:
    /* Set SSC downward spread spectrum */
    val = readl(priv->mmio + (0x1f << 2));
    val &= ~GENMASK(5, 4);
    val |= 0x01 << 4;
    ...
    .../* USB3-HOST PHY Tuning Code */
    ...
    param_write(priv->phy_grf, &cfg->pipe_txcomp_sel, false);
    param_write(priv->phy_grf, &cfg->pipe_txelec_sel, false);
    param_write(priv->phy_grf, &cfg->usb_mode_set, true);
    break;
```

### 3.27 RV1126B USB3.1 PHY {#327-rv1126b-usb31-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c` に `rv1126b_combphy_cfg()` でコードをチューニング RV1126B USB3.1 を追加します。

```text
case PHY_TYPE_USB3:
    /* Set Rx squelch input filler bandwidth */
    writel(0x0e, priv->mmio + (0x14 << 2));
    ...
    .../* USB3.1 PHY Tuning Code */
    ...
    rockchip_combphy_param_write(priv->phy_grf, &cfg->pipe_sel_usb, true);
    rockchip_combphy_param_write(priv->phy_grf, &cfg->pipe_txcomp_sel, false);
    rockchip_combphy_param_write(priv->phy_grf, &cfg->pipe_txelec_sel, false);
    rockchip_combphy_param_write(priv->phy_grf, &cfg->usb_mode_set, true);
    break;
```

{% endraw %}
