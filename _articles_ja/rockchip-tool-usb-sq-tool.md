---
title: USB SQツール1.5:USB eye-diagram診断からPHY設定まで
description: USB SQ Tool は、プラットフォーム固有のテストコマンドを生成し、設定を登録し、PHY-driver コードを参照します。
excerpt: USB SQ Tool は、プラットフォーム固有のテストコマンドを生成し、設定を登録し、PHY-driver コードを参照します。
translation_key: rockchip-tool-usb-sq-tool
slug: rockchip-tool-usb-sq-tool
lang: ja
date: '2026-11-15'
author: ArmSoM
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- USB SQツール
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![USB SQツール](/assets/rockchip-tools/flows/usb-sq-tool-en.svg)

## 完全なUSB SQ用具V1.4.0技術的な参照 {#complete-usb-sq-tool-v140-technical-reference}

このセクションでは、バンドルされたV1.4.0マニュアルに従います。 技術的なセクションに一致させることは、当社の校正 V1.8.0 の翻訳を再利用し、古いスコープにフィルタリングします。 新しいプラットフォームリストは、古いツールでサポートを確立しません。 とりあえず USB2 .0 の主なリストに含まれている RK3588/RK3588S, RK3568/RK3566/RK3562/RK3528, RK3399, PX30/PX30S, RK3308/RK3308B-S, RK3326/RK3326S, RK3228, RK3288, RK3328 とりあえず RV1103/RV1106. RK3328 カバー OTG/HOST が、除外します USB3 宇2PHY. USB3 .1 リスト RK3528/RK3562/RK3566/RK3568/RK3588 . . . 後方ソースセクションも議論 RK3036/RK312X とりあえず RV1109/RV1126 、ここに保持される不透明。 Windowsインターフェイスのシーケンスに従ってください:プラットフォーム、ポート、テストコマンド、パラメータ、確認とコード出力。 ケーブル、インピーダンス、電源を最初に改善し、目図に対して徐々にチューニングします。大きな値は、それほど劣らない。

ソースRK3562の例は、`]`で終了します。それは保持され、直接コンパイルできません。 楕円は、パッチを完成させない、インサートポイントのスケッチです。 数字は、元の中国V1.4.0の数字です。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p04-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p04-f01.webp" alt="USBプラットフォームとPHYタイプを選択します。" width="744" height="747" style="width:100%;max-width:744px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図1: USBプラットフォームとPHYタイプを選択します</strong></figcaption>
</figure>

### 1. . RK3399 USB2.0 調整インターフェイス {#1-rk3399-usb20-tuning-interface}

RK3399 USB2.0はTYPE-C0、TYPE-C1、HOST0およびHOST1を支えます。 調整手順:

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p05-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p05-f01.webp" alt="RK3399 USB2.0 PHYの調整インターフェイス" width="984" height="1002" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図2:RK3399 USB2.0 PHYチューニングインターフェース</strong></figcaption>
</figure>

1. 左の赤のボックス1でテストインターフェイスを選択します。右側のフィールドはSQテストコマンドを自動的に生成します。

2. 赤い箱のパラメーターを選択します。2. チェックボックスを使用して、プリエンファサイズを選択します。他の項目は、タイプされた値またはアップ/ダウンボタンを受け入れるボックス4などの制御を使用します。 各項目は有効な範囲および記述を示します。

3. パラメータを選択し、赤のボックス3で確認を押します。 隣接するフィールドは io コマンドを生成し、コード出力は box 5 で参照コードを生成します。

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

### 2. . RK3568 USB2.0 調整インターフェイス {#2-rk3568-usb20-tuning-interface}

RK3568 USB2.0はOTG、HOST1、HOST2およびHOST3を支えます。 調整手順:

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p07-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p07-f01.webp" alt="RK3568 USB2.0 PHY パラメータとコード出力" width="984" height="1025" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図3:RK3568 USB2.0 PHYパラメータとコード出力</strong></figcaption>
</figure>

1. 左の赤のボックス1でテストインターフェイスを選択します。右側のフィールドはSQテストコマンドを自動的に生成します。

2. RK3568 USB2.0 PHYは、上限16ビットwrite_enableビットの欠如を登録します。 関係のないビットや未調整ビットの変更を避けるため、赤のボックス2でコマンドを使用して初期登録値を読み込み、その右側に初期値フィールドに入力します。

3. 赤い箱3のパラメーターを選択します。 プリエンファサイズはチェックボックスを使用します。他の項目は、手動入力またはアップ/ダウンボタンで、ボックス5などの制御を使用します。 各項目は範囲および記述を供給します。

4. 赤い箱4で確認して下さい。 隣接フィールドは、io コマンドとコード出力をボックス 6 で生成し、参照コードを生成します。 重要:初期値フィールドにはデフォルトが含まれている。 手動で置換されていない場合、それらのデフォルトはチューニングに影響する可能性があります。 常に現在のレジスタ値を読み、テストの前に入力します。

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

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p09-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p09-f01.webp" alt="EOP の事前エンファシスオプション" width="984" height="381" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図4: EOP の事前エンファシスオプション</strong></figcaption>
</figure>

1. EOP の事前エンファシスを有効にします。, デフォルトで SDK で無効に, 図 4 で示されているように.

2. ホストの切断しきい値を減らす。 一部のRockchipチップは、EOP調整はありません。実際のツールインターフェイスに従ってステップ1をスキップします。 ステップ1が明確な改善を与えなければステップ1に加えてステップ2を実行しない。 しきい値を減らすことは、通常の使用中に自発的な切断を引き起こす可能性があること。 このリスクを評価する。

2) 通常の動作中にUSB2.0の切断を解凍:ホストの切断しきい値を増やすようにしてください。 接続が不利な状態ではないため、デバイスの故障やハードウェアの状態がしばしば責任を負います。そのため、盲目的に調整しないでください。 EOP の事前エンファシスは、SDK でデフォルトで既にオフされます。追加の非処理の書き込みは必要ありません。 過剰なしきい値が増加すると、プラグの検出を防ぐことができます。

RK356X B_Sessionvalidチューニングは、USBデバイス(ADB/MTP)を認識し、検出後に紛失してもPCが失敗するアドレスをアドレスします。 電圧決定閾値の下げをお試しください: デフォルト 3'b000; 推奨ソース設定は 3'b111 (7) または 3'b101 (5) です。

デバイス接続障害の3つの主要なハードウェア原因:低VBUS(4.7Vが一般的に問題を引き起こしている)。過度のUSB_AVDD1V0は、または有効な残留検出を防ぐ1.2Vにそれを上げ、;過度の論理電圧のさざ波、コントローラを破壊する。

### 3. . RK3588 USB2.0 調整インターフェイス {#3-rk3588-usb20-tuning-interface}

RK3588 USB2.0はタイプC0、タイプC1、USB2.0 HOST0およびUSB2.0 HOST1を支えます。 ステップ:

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p10-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p10-f01.webp" alt="RK3588 USB2.0 PHYの調整インターフェイス" width="984" height="828" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図5:RK3588 USB2.0 PHY調整インターフェイス</strong></figcaption>
</figure>

1. 左の赤のボックス1でテストインターフェイスを選択します。右側のフィールドはSQテストコマンドを自動的に生成します。

2. 上下ボタンを入力または使用することにより、赤のボックス2でパラメータを選択します。 各項目は範囲および記述を示します。

3. パラメータを選択し、赤のボックス2で確認を押します。 隣接フィールドは io コマンドを生成し、コード出力をボックス 3 で生成します。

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

### 4. . RK3588 USB3.1 調整インターフェイス {#4-rk3588-usb31-tuning-interface}

RK3588 USB3.1の調整はUSB3-OTG0 (USB3&amp;Dpの櫛Phy0)、カバーします USB3-OTG1 (USB3&amp;Dpの櫛Phy1)およびUSB3-HOST2 (USB3&amp;PCIE&amp;SATAの櫛Phy)。 ステップ:

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p12-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p12-f01.webp" alt="RK3588 USB3.1 PHYの港および変数" width="984" height="1041" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図6:RK3588 USB3.1 PHYポートとパラメータ</strong></figcaption>
</figure>

1. 左の赤のボックス1でテストインターフェイスを選択します。右側のフィールドはSQテストコマンドを自動的に生成します。

2. USB3-OTG0/1 では、まず、CombPhy0/1 のオリエンテーションレジスタをボックス2で読み、その値を入力します。 0xCx または 0x3x にマッチして、エラーが現れます。 読みが失敗した場合(通常、Type-C で)、テストの下のポートに USB ケーブルを取り付けます。CombPhy0/1 がアクティブで、再度読みます。

3. USB3-HOST2のスキップ箱2のため、箱3のSTARTを押して下さい。

4. START の後、USB3-OTG0/1 は箱 5 の左側の Confirm ボタンを活動化させ、箱 6 の右側の USB3-HOST2 ボタンを無効にします; HOST2 はこれを逆転させます。

5. RK3588 USB3.1 PHYは、上限16ビットwrite_enableビットの欠如を登録します。 関係のないビットや未調整ビットの変更を避けるため、赤のボックス4でコマンドを使用して初期登録値を読み込み、その右側に初期値フィールドに入力します。

6. パラメータを選択し、赤のボックス5で確認を押します。 隣接フィールドは io コマンドを生成し、コード出力は ボックス 7 で参照コードを生成します。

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

### 5. .. RV1106 USB2.0 調整インターフェイス {#5-rv1106-usb20-tuning-interface}

RV1106 USB2.0は、プレエンファシス、その強度、ODT、目の高さ、スクリュック、バリド、および切断しきい値をサポートしています。 RV1103 と RV1103B は VBUS DET パッケージ ピンを欠いているため、Bvalid を調整できません。他のオプションは RV1106 にマッチします。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p14-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p14-f01.webp" alt="RV1106 USB2.0 PHYの調整インターフェイス" width="984" height="960" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図7:RV1106 USB2.0 PHY調整インターフェイス</strong></figcaption>
</figure>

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

### 6. .. RV1109 USB2.0 調整インターフェイス {#6-rv1109-usb20-tuning-interface}

RV1109 USB2.0は、足のレート、目の高さ、スクリュックをサポートし、しきい値を切断します。 RV1126 には同じオプションがあります。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p15-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p15-f01.webp" alt="RV1109 USB2.0 PHYの調整インターフェイス" width="984" height="666" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図8:RV1109 USB2.0 PHY調整インターフェイス</strong></figcaption>
</figure>

表7. RV1109 USB2.0信号調整パラメータ

| パラメータ | 説明 |
| --- | --- |
| 袖口率 | HS Tx の目の袖口率を調節して下さい |
| 目の高さ | HS Txの目の高さを調節して下さい |
| シュケルチ | HS Rx のスクリュックのしきい値を調整します |
| リモート接続検出 | 切断しきい値を調整する; 停止のみ |

### 7. . RK3528 USB3.1 調整インターフェイス {#7-rk3528-usb31-tuning-interface}

RK3528 USB3.1は完全なTxswingおよびTxmarginの低い振動およびTxmargin、Tx Deemphasisおよびブーストのレベルを支えます。 RK3562 と RK3568 は、これらのオプションを共有します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p16-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p16-f01.webp" alt="RK3528 USB3.1 PHYの調整インターフェイス" width="984" height="687" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図9:RK3528 USB3.1 PHY調整インターフェイス</strong></figcaption>
</figure>

表 10. RK3528 USB3.1信号調整パラメータ

| パラメータ | 説明 |
| --- | --- |
| 完全なTxswingおよびTXmargin | フルスイング/Txmarginチューニング:TX_SWINGとTX_MARGIN[2:0] 共同でTx出力振幅を制御する |
| 低スイングとTxmargin | 低い振動/Txmargin 調整;完全な Tx の振動、別のレベルと同じ機能 |
| TX デンプハシス | 送信機の非emphasisのレベルを構成して下さい |
| ブーストレベル | Tx のブースト レベルを調節して下さい |

### 8. . RK3036/RK312X USB2.0 PHY {#8-rk3036rk312x-usb20-phy}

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

### 9. . RK3228 USB2.0 PHYの特長 {#9-rk3228-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` で `rk3228_usb2phy_tuning()` のコードをチューニングする RK3228 を追加します。

```text
static int rk3228_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG/Host PHY Tuning Code */
}
```

### 日 時 RK3288 USB2.0 PHYの特長 {#10-rk3288-usb20-phy}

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

### 11.11.11 RK3308B_S/RK3308 USB2.0 PHY {#11-rk3308b_srk3308-usb20-phy}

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

### 日 時 大画像 : RK3326S/PX30S/RK3326/PX30/RK3328 USB2.0 PHY {#12-rk3326spx30srk3326px30rk3328-usb20-phy}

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

### 日 時 RK3399 USB2.0 PHYの特長 {#13-rk3399-usb20-phy}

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

### 日 時 RK3528 USB2.0 PHYの特長 {#14-rk3528-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` の `rk3528_usb2phy_tuning()` でコードをチューニング RK3528 USB2.0 を追加します。

```text
static int rk3528_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* USB2.0 PHY Tuning Code */
}
```

### 15. . RK3562 USB2.0 PHYの特長 {#15-rk3562-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` の `rk3562_usb2phy_tuning()` でコードをチューニング RK3562 USB2.0 を追加します。

```text
static int rk3562_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* USB2.0 PHY Tuning Code */
]
```

### 16. . RK3568/RK3566 USB2.0 PHY {#16-rk3568rk3566-usb20-phy}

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

### 17. . RK3528/RK3562/RK3566/RK3568 USB3.1 特長 {#17-rk3528rk3562rk3566rk3568-usb31-phy}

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

### 18. . RK3588 USB2.0 PHYの特長 {#18-rk3588-usb20-phy}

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

### 19. . RK3588 USB3.1 PHYの特長 {#19-rk3588-usb31-phy}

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

### 20. . RV1103/RV1106 USB2.0 PHY {#20-rv1103rv1106-usb20-phy}

`kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c` で `rv1106_usb2phy_tuning()` の調整コードを RV1103/RV1106 に追加します。

```text
static int rv1106_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG PHY Tuning Code */
}
```

### 21. . RV1109/RV1126 USB2.0 PHY {#21-rv1109rv1126-usb20-phy}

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

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## ソース文書と数字 {#source-documents-and-figures}

- Rockchip_Introduction_USB_SQ_Tool_CN_V1.4.0.pdf

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [RockchipUSB SQツール:USB2.0/USB3.1 PHYチューニングとコード統合](/ja/articles/165-rockchip-usb-sq-tool/)
- [PinDebug:Rockchip IOMUX、GPIOおよび電圧ドメインの点検](/ja/articles/rockchip-tool-pin-debug/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
