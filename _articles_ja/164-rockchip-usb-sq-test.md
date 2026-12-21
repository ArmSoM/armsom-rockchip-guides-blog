---
title: RockchipUSB信号の品質とコンプライアンステストガイド
description: RockchipUSB信号の品質とコンプライアンステストガイド — V2.7.0
excerpt: RockchipUSB信号の品質とコンプライアンステストガイド
translation_key: 164-rockchip-usb-sq-test
slug: 164-rockchip-usb-sq-test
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
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipUSB信号の品質とコンプライアンステストガイド

プラットフォーム参照:中国ソースV2.7.0(RK-CS-YF-094)は29/30/31/32/33/35、PX、RV、ソフィア、MCUシリーズ、およびすべてのカーネルバージョンをリストします。これは、すべてのArmSoMボードでサポートを約束しません。 特に、SOC、コントローラ、ポート、BSP、カーネル、TRM、特にType-C電源/ロールを確認してください。 これらはArmSoMハードウェア測定ではなく、ソース例です。 中国語PDFのみが利用可能です。4つの言語は元の画像を保持しています。

注意: io はレジスタを直接書き込みます。モード/電源切換は危険で、ハードウェアコマンドが実行されません。 ソースの曖昧さは保持:いくつかの猫のsys / ...パスは、主要なスラッシュを欠いています。 ホストセクションは、デバイス; BERは10e-12書かれています。 デバイスチャネルテキストは、スクリーンショットが5インチと言う間11インチを言います。 10センチメートル境界は未指定です。 表6はデバイスの下に表示され、列のホストをラベル付けします。 元のアドレスと定数が推測されず、変更されたりしませんでした。

技術的なpreface: USB2は高速信号の質および受信機の感受性を詳述する高く/十分に/低速をカバーします。 USB3の詳細はTxのコンプライアンス;Rxは原則と注意事項だけを提供します。 Rockchipコントローラは独立しています。コマンドを選択する前に TRM にご相談ください。 機器には、Agilent、Tektronix、LeCroy が含まれます。関連するメーカーのマニュアルに従ってください。 すべてのUSBテストコマンドは、テスト中のポートを参照します。

その他のUSB2項目には、パケットパラメータ、CHIRPタイミング、サスペンド/リセム/リセプトタイミング、テストJ / KおよびSE0_NAKが含まれます。 コマンドは、コントローラーモデルで編成され、ソフトウェアの知識が必要です。RockchipUSB SQツールを使用して、回路図ポート名で直接コマンドを検索します。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

## 1. . USB 2.0 の承諾テスト {#1-usb-20-compliance-test}

### 1.1 USB2の承諾テスト項目 {#11-usb2-compliance-test-items}

USB 2.0 Tx 信号品質検査は、アイダイアグラム、信号速度、エンド・オブ・パケット幅、クロスオーバー・電圧範囲(低/フル・スピード)、JK/KJ ジッタ、連続ジッタ、単調性(高速)、上昇/降下時間をカバーします。 USB 2.0 Rxの受信機の感受性は感度、スクリュックのしきい値および最低 SYNC 分野をカバーします。

### 1.2 USB2 Tx コマンドとツール {#12-usb2-tx-commands-and-tools}

USB 2.0 Tx SQ は、テストパケットモードを入力するために、コントローラのテストコントロールレジスタを設定します。 コントローラは、定期的なテストパターンを継続的に送信します。オシロスコープは、信号の完全性のために波形を分析します。 Rockchipデバイスポートは、コマンドやテストツールを使用してこのモードを入力します。ホストポートはコマンドを必要とします。

#### 1.2.1 USB2 デバイス Tx コマンドとツール {#121-usb2-device-tx-commands-and-tools}

USB 2.0 デバイス SQ コマンドは、表 1 にリストされ、UART や ADB 上で入力できます。 表1:USB 2.0デバイスSQコマンド。

| チップ | DWC2_0 OTG 2.0装置 | DWC3_0 OTG 2.0 装置 | DWC3_1 OTG 2.0 装置 |
| --- | --- | --- | --- |
| RK1808 | N.A | io -4 0xfd00c704 0x8c000a08 | N.A |
| RK1820 | N.A | io -4 0x102500c704 0x8c000a08 | io -4 0x102400c704 0x8c000a08 |
| RK2108 | io -4 0x41300804 0x40 | N.A | N.A |
| RK2116 | io -4 0x40040804 0x40 | N.A | N.A |
| RK2118 | io -4 0x50040804 0x40 | N.A | N.A |
| RK2206 | io -4 0x43040804 0x40 | N.A | N.A |
| RK29XX RK30XX RK31XX | io -4 0x10180804 0x40 | N.A | N.A |
| RK3228 RK3229 | io -4 0x30040804 0x40 | N.A | N.A |
| RK3288 RK3228H RK3328 RK3368 | io -4 0xff580804 0x40 | N.A | N.A |
| RK3308 RK3308B-S RK3308H-S | io -4 0xff400804 0x40 | N.A | N.A |
| RK3326 RK3326S PX30 PX30S | io -4 0xff300804 0x40 | N.A | N.A |
| RV1103 RV1106 | N.A | io -4 0xffb0c704 0x8c000a08 | N.A |
| RV1103B | N.A | io -4 0x20b0c704 0x8c000a08 | N.A |
| RV1108 | io -4 0x30180804 0x40 | N.A | N.A |
| RV1126 RV1109 | N.A | io -4 0xffd0c704 0x8c000a08 | N.A |
| RV1126B | N.A | io -4 0x2150c704 0x8c000a08 | N.A |
| SOFIA-3GR | io -4 0xe2100804 0x40 | N.A | N.A |
| RK3366 | io -4 0xff4c0804 0x40 | io -4 0xff50c704 0x8c000a08 | N.A |
| RK3399 | N.A | io -4 0xfe80c704 0x8c000a08 | io -4 0xfe90c704 0x8c000a08 |
| RK3506 | io -4 0xff740804 0x40 | N.A | N.A |
| RK3528 | N.A | io -4 0xfe50c704 0x8c000a08 | N.A |
| RK3538 | N.A | io -4 0xfc00c704 0x8c000a08 | N.A |
| RK3562 | N.A | io -4 0xfe50c704 0x8c000a08 | N.A |
| RK3576 | N.A | io -4 0x2300c704 0x8c000a08 | io -4 0x2340c704 0x8c000a08 |
| RK3566 RK3568 | N.A | io -4 0xfcc0c704 0x8c000a08 | N.A |
| RK625 | io -4 0x40180804 0x40 | N.A | N.A |
| RK3588 RK3588S | N.A | io -4 0xfc00c704 0x8c000a08 | io -4 0xfc40c704 0x8c000a08 |

RK3506 OTG1 デバイスコマンド: `io -4 0xff780804 0x40`. または、USB-IF USB HSET ツール: XHCI 用の EHCI または USBHSET 用の USBHSET を使用します。 ダウンロード:

- EHCI 32ビット:https://www.usb.org/document-library/usbhset-ehci-32-bit
- EHCI 64ビット:https://www.usb.org/document-library/usbhset-ehci-64-bit
- xHCI 32ビット:https://www.usb.org/document-library/xhsett-x32
- xHCI 64ビット:https://www.usb.org/document-library/xhsett-x64e (ソースURL)

基本手順:

1. デバイスポートをPCにUSBケーブルで接続します。

2. ツールを開き、デバイスを選択し、テスト(図1)をクリックします。

![ソースコード — PDF p9](/docs/rockchip-usb-sq-test/assets/cn-p009-figure-01.webp)

図1. 試験の種類を選択します。

3. ターゲットデバイスとテストパックを選択し、EXECUTE(図2)。 コントローラーはテストパケットモードに入り、図3に示した波形で周期的なパケットを送信します。

![ソースコード — PDF p9](/docs/rockchip-usb-sq-test/assets/cn-p009-figure-02.webp)

図2. デバイスとテストコマンドを選択します。

![ソースコード — PDF p10](/docs/rockchip-usb-sq-test/assets/cn-p010-figure-01.webp)

図3. 波形をテストして下さい。

#### 1.2.2 USB2ホストTxコマンド {#122-usb2-host-tx-commands}

USB 2.0ホストSQは、コマンドを要求します。専用のテストツールは提供されていません。 ADB または UART 上で表 2–4 のコマンドを入力します。 表2: USB 2.0ホストSQコマンド(a)。

| チップ | DWC2_0 OTGホスト2.0 | DWC2_1のホスト2.0 | EHCI_0のホスト2.0 |
| --- | --- | --- | --- |
| RK1808 | N.A | N.A | io -4 0xffd80054 0x40000 |
| RK2116 | io -4 0x40040440 0x8000 から 0x8000 まで | N.A | N.A |
| RK2118 | io -4 0x50040440 0x8000 | N.A | N.A |
| RK2206 | io -4 0x43040440 0x8000 から | N.A | N.A |
| RK29XX RK30XX RK3188 | io -4 0x10180440 0x8000 | io -4 0x101c0440 0x8000 から 0x100 まで | N.A |
| RK312X | io -4 0x10180440 0x8000 | io -4 0x101c0440 0x8000 から 0x100 まで | io -4 0x101c0054 0x40000 |
| RK3228 RK3229 | io -4 0x30040440 0x8000 の | N.A | io -4 0x30080054 0x40000 |
| RK3288 | io -4 0xff580440 0x8000 | io -4 0xff540440 0x8000 から 0x8000 まで | io -4 0xff500054 0x40000 |
| RK3308 RK3308B-S RK3308H-S | io -4 0xff400440 0x8000 から 0x8000 まで | N.A | io -4 0xff440054 0x40000 |
| RK3326 RK3326S | io -4 0xff300440 0x8000 から | N.A | N.A |
| PX30 PX30S | io -4 0xff300440 0x8000 から | N.A | io -4 0xff340054 0x40000 |
| RK3228H RK3328 | io -4 0xff580440 0x8000 | N.A | io -4 0xff5c0054 0x40000 |
| RK3366 | io -4 0xff4c0440 0x8000 の | N.A | io -4 0xff480054 0x40000 |
| RK3368 | io -4 0xff580440 0x8000 | N.A | io -4 0xff500054 0x40000 |
| RV1108 | io -4 0x30180440 0x8000 から | N.A | io -4 0x30140054 0x40000 |
| RV1126 RV1109 | N.A | N.A | io -4 0xffe00054 0x40000 |
| RV1126B | N.A | N.A | io -4 0x21480054 0x40000 |
| SOFIA-3GR | io -4 0xe2100440 0x8000 の | N.A | N.A |
| RK3399 | N.A | N.A | io -4 0xfe380054 0x40000 |
| RK3506 | io -4 0xff740440 0x8000 | io -4 0xff780440 0x8000 から | N.A |
| RK3528 | N.A | N.A | io -4 0xff100054 0x40000 |
| RK3538 | N.A | N.A | io -4 0xfc100054 0x40000 |
| RK3562 | N.A | N.A | io -4 0xfed00054 0x40000 |
| RK3566 RK3568 | N.A | N.A | io -4 0xfd800054 0x40000 |
| RK3588 RK3588S | N.A | N.A | io -4 0xfc800054 0x40000 |

表3. USB 2.0 ホスト SQ コマンド (b)

| チップ | EHCI_1のホスト2.0 | EHCI_2のホスト2.0 | EHCI_HSICのホスト2.0 |
| --- | --- | --- | --- |
| RK3168 RK3188 | N.A | N.A | io -4 0x10240054 0x40000 |
| RK3288 | N.A | N.A | io -4 0xff5c0054 0x40000 |
| RK3228 RK3229 | io -4 0x300c0054 0x40000 | io -4 0x30100054 0x40000 | N.A |
| RK3368 | N.A | N.A | io -4 0xff5c0054 0x40000 |
| RK3399 | io -4 0xfe3c0054 0x40000 | N.A | io -4 0xfe340054 0x40000 |
| RK3566 RK3568 | io -4 0xfd880054 0x40000 | N.A | N.A |
| RK3588 RK3588S | io -4 0xfc880054 0x40000 | N.A | N.A |

表4. USB 2.0 ホスト SQ コマンド (c)

| チップ | DWC3_0 OTGホスト2.0 | DWC3_1 OTGホスト2.0 |
| --- | --- | --- |
| RK1808 | io -4 0xfd000424 0x40000000 | N.A |
| RK1820 | io -4 0x1025000424 0x40000000 | io -4 0x1024000424 0x40000000 |
| RK3228H | io -4 0xff600424 0x40000000 | N.A |
| RK3366 | io -4 0xff500424 0x40000000 | N.A |
| RK3399 | io -4 0xfe800424 0x40000000 | io -4 0xfe900424 0x40000000 |
| RV1103 RV1106 | io -4 0xffb00424 0x40000000 | N.A |
| RV1103B | io -4 0x20b00424 0x40000000 | N.A |
| RV1126 RV1109 | io -4 0xffd00424 0x40000000 | N.A |
| RV1126B | io -4 0x21500424 0x40000000 | N.A |
| RK3528 | io -4 0xfe500424 0x40000000 | N.A |
| RK3538 | io -4 0xfc000424 0x40000000 | N.A |
| RK3562 | io -4 0xfe500424 0x40000000 | N.A |
| RK3566 RK3568 | io -4 0xfcc00424 0x40000000 | io -4 0xfd000424 0x40000000 |
| RK3576 | io -4 0x23000424 0x40000000 | io -4 0x23400424 0x40000000 |
| RK3588 RK3588S | io -4 0xfc000424 0x40000000 | io -4 0xfc400424 0x40000000 |

### 1.3 USB2 Txのセットアップ {#13-usb2-tx-setup}

Agilent 9000/90000、TektronixまたはLeCroyのようなUSBテスト ソフトウェアが付いているオシロスコープを使用して下さい。 この例では、Agilent 9000: N5416A USB2ソフトウェアとMSO9254Aを使用しています。 113xAアクティブ差動プローブ; E2678A差動プローブヘッド; E2649-66401デバイスとE2649-66402ホストフィクスチャ; USB2ケーブル。 ケーブルは厳しくUSB2の指定を満たしなければなりません。 エンドマスクは10cm以下のケーブル長で、10cmを超えるファーエンドのマスクを使用してください。 過度のケーブル長またはインピーダンスの不一致は、終了の失敗を引き起こす可能性があります。

### 1.4 USB2 Txのプロシージャ {#14-usb2-tx-procedure}

1. セットアップをビルドします。 豊富な、Agilent N5416A USB 2.0の承諾テスト選択およびAgilent USB2.0の高速装置SQテストに従って下さい。 Tektronix/LeCroy では、公式ウェブサイトから指示書を受け取ります。 図4は、Agilent USB2 Device SQ セットアップを示しています。

![ソースコード — PDF p14](/docs/rockchip-usb-sq-test/assets/cn-p014-figure-01.webp)

図4. アクセシビリティーUSB2 SQセットアップ

2. パケットモードをテストして下さい。 まずは通常のUSB通信を確認します。 OTGデバイスポートでは、フィクスチャ/ケーブルでPCに接続し、PC認識を検証し、先に説明したデバイスコマンドやPCツールを使用します。 ホストポートでは、フィクスチャーとオシロスコープの違いが異なります。アジレントとテトロニックスの例は続きます。

2.1 豊富な試験装置

フィクスチャーの1つの端にテストの下にホストを接続し、フラッシュドライブなどの高速デバイスを他の(図5)に接続し、テストコマンドを実行します。

![ソースコード — PDF p15](/docs/rockchip-usb-sq-test/assets/cn-p015-figure-01.webp)

図5. 豊富なUSB2の据え付け品の関係。

2.2 Tektronix装置:その備品はホスト用の1つのポートしかないので、別の高速デバイスを同時に接続することはできません。 フィクスチャを取り外し、ホストにフラッシュドライブなどの高速デバイスを取り付け、テストコマンドを実行します。 一度テストモードが入ったら、装置を取除き、据え付け品およびテストを接続して下さい。 高速デバイスは必須です。フル/ロースピードマウスやキーボードは使用しないでください。

3. 自動USBソフトウェアで波形を解析します。 試験モードでは、連続周期テストパケットパターンがオシロスコープ(図6)で表示されます。 ソフトウェアはそれらを分析し、完全なテストレポートを発生させます。

![ソースコード — PDF p16](/docs/rockchip-usb-sq-test/assets/cn-p016-figure-01.webp)

図6. USB2信号品質分析。

### 1.5 USB2 眼科分析 {#15-usb2-eye-diagram-analysis}

#### 1.5.1 標準 USB2 目図 {#151-standard-usb2-eye-diagram}

USB2は、エンドとファーエンドの目マスクを使用できます。 高速SQでは、ポートとフィクスチャーの使用間10cm以上のケーブルが短くなります。 10cmを超えるケーブルはファーエンドを使用します。 信頼できるRockchip USB2の質のために、源は共通参照として端のマスクの近くで厳密な推薦します。 マスクの7/8は標準目を示します。

![ソースコード — PDF p16](/docs/rockchip-usb-sq-test/assets/cn-p016-figure-02.webp)

図7. USB2 の高速端の目の図の近く。

![ソースコード — PDF p17](/docs/rockchip-usb-sq-test/assets/cn-p017-figure-01.webp)

図8. USB2 高速遠方エンドアイ図。 標準的な目は細い跡および広い入り口があります。 インターシムボル干渉歪みは波形を歪め、シンボルが整列し、ぼかし/目を閉じるのを防ぎます。 ノイズをさらにぼかすと、開口部を狭くする。 目開きは歪みと干渉の重症度を示します。

#### 1.5.2 USB2の目diagram問題 {#152-usb2-eye-diagram-problems}

1. 目テストトリガーが検出されません: フィクスチャーの配線とoscilloscope USB-softwareの設定を確認してください。 図1-3の周期パターンを探します。 不在はテストコマンドが失敗したり、誤りをしたりする場合があります。

2. 振幅の間違いや崩壊などの重度の歪みは、通常、誤ったテスト手順を示します。 図9では、振幅は2倍の正常である。 と あいだに、これは一般的にD + / Dで50オームSMAの終了を欠落させることを意味します。 図10の崩壊は通常、Agilentフィクスチャースイッチがオンでないことを意味します。

![ソースコード — PDF p18](/docs/rockchip-usb-sq-test/assets/cn-p018-figure-01.webp)

図9。 目の広さのゆがみ。

![ソースコード — PDF p18](/docs/rockchip-usb-sq-test/assets/cn-p018-figure-02.webp)

図10. 目の信号は崩壊します。

3. クローズドアイ: 図11はマスクを交差させます。 大容量ESDデバイスや電子スイッチ用のDP/DMをチェックし、現在再試用するために削除します。 USB ドライバーエンジニアリングのサポートで、ソフトウェアの PHY ドライブの強度と上昇/降下エッジを調整します。

![ソースコード — PDF p18](/docs/rockchip-usb-sq-test/assets/cn-p018-figure-03.webp)

図11 USB の目を閉めて下さい。

4. ぼやけたか密かに縞目(図12)は、重度のクロストーク、おそらくインピーダンスの不一致または騒音を示しています。 まずは、DP/DMの高容量ESD部品やスイッチを取り外して再テストします。 次にケーブルのインピーダンスを点検するか、またはケーブルを取り替えて下さい。 最後にPCBのルーティング、USB 24 MHzのクロックソースとPHYの供給のさざ波を点検して下さい。

![ソースコード — PDF p19](/docs/rockchip-usb-sq-test/assets/cn-p019-figure-01.webp)

図12. USB の目を悩まして下さい。

### 1.6 USB2 Rxの承諾テスト {#16-usb2-rx-compliance-test}

#### 1.6.1 USB2の受信機の感受性の主義 {#161-usb2-receiver-sensitivity-principle}

USB 2.0電気コンプライアンステスト仕様1.07は、EL_16受信機の感度@スケルチ、EL_17受信機の感度とEL_18最小SYNCフィールドを定義します。 SE0_NAKモードにDUTを入れます。 ジェネレータは、パケットを送るUSBホストをシミュレートします。正しく受信したパケットは、DUT NAK応答を引き起こします。 速度の変動とNAKを観察して感度を測定します。 EL_16は、高い低域に供給します。100 mV以下の応答は、過度の感度と故障を意味します。 EL_17は、低から高まで供給します。200 mVを超える安定した応答は、不十分な感度と故障を意味します。 元のEL_17の限界は150 mVでした、ECNによって200 mVに変更しました。 発電機はホストとして機能しますので、ホストではなく、デバイス/ハブのアップストリームポートのみをテストできます。 NAKパターン: 32ビット同期(31ゼロ+ 1 1)、8ビットNAK PID 10100101。

#### 1.6.2 USB2 Rx コマンド {#162-usb2-rx-commands}

表5. USB2テストSE0_NAKコマンド。

| チップ | USB 2.0 コマンドをテスト SE0_NAK |
| --- | --- |
| RK1808 | io -4 0xfd00c704 0x8c000a06 |
| RK1820 | io -4 0x102500c704 0x8c000a06 |
| RK2108 | io -4 0x41300804 0x30 |
| RK2116 | io -4 0x40040804 0x30 |
| RK2206 | io -4 0x43040804 0x30 |
| RK29XX RK30XX RK31XX | io -4 0x10180804 0x30 |
| RK3228 RK3229 | io -4 0x30040804 0x30 |
| RK3288 RK3228H RK3328 RK3368 | io -4 0xff580804 0x30 |
| RK3308 RK3308B-S RK3308H-S | io -4 0xff400804 0x30 |
| RK3326 RK3326S PX30 PX30S | io -4 0xff300804 0x30 |
| RV1103 RV1106 | io -4 0xffb0c704 0x8c000a06 |
| RV1108 | io -4 0x30180804 0x30 |
| RV1126 RV1109 | io -4 0xffd0c704 0x8c000a06 |
| RV1126B | io -4 0x2150c704 0x8c000a06 |
| RK3399 | io -4 0xfe80c704 0x8c000a06 |
| RK3566 RK3568 | io -4 0xfcc0c704 0x8c000a06 |
| RK625 | io -4 0x40180804 0x30 |
| RK3588 RK3588S | io -4 0xfc00c704 0x8c000a06 |

#### 1.6.3 USB2 Rxのプロシージャ {#163-usb2-rx-procedure}

標準手順については、セクションを参照してください。 4.2.1 USB 2.0 の電気コンプライアンス テスト仕様 1.07 の流港の受信機の感受性。 Tektronixの機器は、

##### 1.6.3.1 USB2 Rxの注意事項 {#1631-usb2-rx-precautions}

コマンドを発行する前に、フィクスチャからPCホストに接続してDUTを接続すると、デバイスPHYは中断しません。 UART でテスト SE0_NAK を入力してください。 EL_18 では、Tektronix ジェネレーターが 32 ビットから 12 ビット SYNC に切り替えると、チャンネルの極性を反転します。

##### 1.6.3.2 USB2 Rxのプロシージャ {#1632-usb2-rx-procedure}

1. デバイス感度フィクスチャーをTektronixジェネレーターとoscilloscope を図13のように接続します。

![ソースコード — PDF p22](/docs/rockchip-usb-sq-test/assets/cn-p022-figure-01.webp)

図13. Tektronix USB2 Rx 接続

![ソースコード — PDF p23](/docs/rockchip-usb-sq-test/assets/cn-p023-figure-01.webp)

図14. Tektronix信号発生器。

![ソースコード — PDF p23](/docs/rockchip-usb-sq-test/assets/cn-p023-figure-02.webp)

図15. USB2 Rx装置感受性の据え付け品。

2. フィクスチャのDIPスイッチをオンにし、備品をPCのホストに接続します。

3. 表5コマンドを選択し、UARTでSE0_NAKモードにDUTを入れます。

4. フィクスチャのDIPスイッチOFFを設定します。

5. Tektronixのテストパターンを設定し、EL_16、EL_17、EL_18を順番に実行します。

##### 1.6.3.3 USB2 Rx 結果解析 {#1633-usb2-rx-result-analysis}

図16は、リアルタイムでパケットとDUT NAK応答の発生器をサンプリングし、図形テストレポートを作成します。

![ソースコード — PDF p24](/docs/rockchip-usb-sq-test/assets/cn-p024-figure-01.webp)

図16. USB2 Rx信号。

![ソースコード — PDF p24](/docs/rockchip-usb-sq-test/assets/cn-p024-figure-02.webp)

図17. USB2 Rxのレポート。 EL_16/EL_17 が失敗したら、USB2 PHY Squelch パラメータを調整してみてください。Rockchip USB SQ ツールを参照してください。

## 2. . USB2 HUB SQテスト {#2-usb2-hub-sq-test}

HUB SQは上流および下流港をカバーしていますが、典型的なプロダクトはここに記述されるユーザー ファーシングの下流のテストだけを必要とします。 一般的なUSB2ハブ:FE1.1、FE1.1S、GL850、GL852、USX2064、HX2VL;HSICハブ:USB4604、GL850H。 USB2は、以下の方法をサポートしています。 HSICは2メソッドのみです。 方法1は、ホストテストコマンドを使用します。接続されたホストコントローラーとテーブル2〜4のコマンドを識別し、すべての下流ポートのUSB2手順に従ってください。 ポートは、同じコマンド/プロシージャを使用します。 メソッド2はスクリプトをコンパイル/実行します。より複雑ですが、USB2とHSIC HUBの汎用性です。

1. https://redmine.rockchip.com.cn/documents/113 から USB_HUB_Compliance_Test_Script をダウンロードしてコンパイルします。

2. コンパイルされた linux-eye がシステムデータディレクトリに実行可能でコピーし、`chmod 777 linux-eye` を実行し、linux-eye を起動し、テストコマンドをプロンプトとして入力します。

```text
[root@hari LinuxEye]# ./linuxEye
LinuxEye - select one of the following hub for testing.
[ 0] 4-port Full-Speed hub at tier 2 of Bus 3
(VID: 0451, PID: 1446, Address: 3)
[ 1] 4-port High-Speed hub at tier 2 of Bus 1
(VID: 1A40, PID: 0101, Address: 15)
[ 2] 4-port High-Speed hub at tier 2 of Bus 1
(VID: 1A40, PID: 0101, Address: 10)
[ 3] 7-port High-Speed hub at tier 3 of Bus 1
(VID: 1A40, PID: 0201, Address: 50)
Please enter [0 ~ 3] to select a hub or 'q' to quit: 2 （表⽰共有4个HUB， 测试HUB[2]）
[ 1] is connected to Low-Speed device
[ 2] is open
[ 3] is connected to High-Speed device
[ 4] is connected to Low-Speed device
Please enter [1 ~ 4] to select a port or 'q' to quit: 2 （表⽰测试HUB的第2个port）
LinuxEye - Start testing port 2 of device 10 on bus 1
Type 'q' to stop the test: q (退出测试脚本)
[root@hari LinuxEye]#
```

## 3. . USB3の承諾テスト {#3-usb3-compliance-test}

USB3は、デュアルバスアーキテクチャーを備え、USB2にSuperSpeedを追加しています。 ANSI 8b/10bエンコーディング、フルデュプレックス、ケーブル長3mまで5 Gbpsで超高速バスが運行しています。 図18は典型的なアーキテクチャを示しています。

![ソースコード — PDF p26](/docs/rockchip-usb-sq-test/assets/cn-p026-figure-01.webp)

図18. USB3バスアーキテクチャ。

### 3.1 追加USB3テスト仕様 {#31-additional-usb3-test-specifications}

校正/テストは、最悪のケース相互接続を表すコンプライアンスチャネルの端で行われます:ホスト3 mケーブル+5インチのトレース。デバイス3 m + 11インチトレース。 Txは、黄金のSパラメータを使用してチャネル埋め込みを可能にします。 ソース指定10e-12 BERでDJ/RJ/TJを計算し、10、20および33 MHzでコンプライアンスPjをテストします。 CTLEで後処理し、同等化した目を分析: 5 Gbps 信号は長いケーブル/PCB 伝達の後で閉まるかもしれません;受信機 CTLE は高周波損失を償います、従ってオシロスコープ ソフトウェアは現実的な結果のための CTLE を必要とします。 装置受信機の目口径測定:145 mVp-p;ホスト:180 mVpp。

USB3の電気テストはTx、Rxの許容の承諾およびケーブル/コネクター テストから成っています。

### 3.2 USB3 Txの承諾テスト {#32-usb3-tx-compliance-test}

#### 3.2.1 USB3 Txの条件 {#321-usb3-tx-requirements}

送信機は指定されたパターンを放つ必要があります。 リアルタイムスコープは、目、振幅、ジッタ、平均的なデータレートを分析し、上昇/降下時間を表示します。 USB2、5 Gbps USB3とは異なり、低振幅の12 GHzおよび低ノイズ上のスコープが必要です。 指定されたテストポイントは、直接フィクスチャ測定ではなく、コンプライアンスチャネルの終了です。 チャネル モデル ホスト3のmケーブル+5インチPCBか装置3のm + 11インチのPCB。 USB3はSパラメータモデルを提供します。 練習では、フィクスチャから直接DUTを接続し、Sパラメータを使用してスコープ内のチャンネルを埋め込む。 図19のTP1は測定ポイントです。

![ソースコード — PDF p27](/docs/rockchip-usb-sq-test/assets/cn-p027-figure-01.webp)

図19. USB3 Txテストモデル。

![ソースコード — PDF p27](/docs/rockchip-usb-sq-test/assets/cn-p027-figure-02.webp)

図20。 USB3 Txの目の条件。

画像テーブルの編集可能(参照されたメモテキストは画像に供給されません)

| 信号特性 | 最小限 | ノミナル | マックス | 単位 | ノート番号 |
| --- | --- | --- | --- | --- | --- |
| 目の高さ | 100 |  | 1200 | mV | 2, 4 |
| ダイジェスト |  |  | 0.43 | UI | 1, 2, 3 |
| ライヴ |  |  | 0.23 | UI | 1, 2, 3, 5 |
| ツイート |  |  | 0.66 | UI | 1, 2, 3 |

![ソースコード — PDF p28](/docs/rockchip-usb-sq-test/assets/cn-p028-figure-01.webp)

図21。 USB3 Txの電気条件。

画像テーブルの編集可能(参照されたメモテキストは画像に供給されません)

| シンボル | パラメータ | 5.0 GT/sの | 単位 | 投稿ナビゲーション |
| --- | --- | --- | --- | --- |
| UI | 単位間隔 | 199.94 (分); 200.06 (最高) | ps | UIは、デバイスごとの±300 ppmの許容範囲に対応します。期間はSSC誘発の変動を除外します。 |
| V_TX-DIFF-PP | 差動p-p Txの電圧振動 | 0.8(分);1.2(最高) | V | わずかな 1 V p-p。 |
| V_TX-DIFF-PP-LOW | 低電力差動p-p Tx電圧スイング | 0.4(分);1.2(最高) | V | セクションを参照してください。 6.7.2. このモードでは非空襲要件はありません。 実装固有の。 |
| V_TX-DE-RATIO | Tx デンプハシス | 3.0 (分); 4.0 (最高) | dB | わずかな 3.5 dB。 |

#### 3.2.2 USB3 Txのテスト項目 {#322-usb3-tx-test-items}

LFPS(端を隠す)、SSC(端を隠す)、Tx(端/端を囲む):目図、Tj/Rj/Djおよび広さ。

![ソースコード — PDF p28](/docs/rockchip-usb-sq-test/assets/cn-p028-figure-02.webp)

図22. USB3 Tx の豊富なオプション。

#### 3.2.3 USB3 Txのテスト モード {#323-usb3-tx-test-mode}

USB3はTx信号統合のテストの前にコンプライアンス モードを要求します。 ポーリング時に最初のLFPSタイムアウトの後、コントローラーはPolling.LFPSをコンプライアンスモード(図23)に残します。

![ソースコード — PDF p29](/docs/rockchip-usb-sq-test/assets/cn-p029-figure-01.webp)

図23. USB3 のコンプライアンス・モードに入る。

#### 3.2.4 USB3 Txのセットアップ {#324-usb3-tx-setup}

Agilentは、90000シリーズのスコープ(13 GHzまで)、U7243A自動準拠ソフトウェアおよびUSB3トランスミッタテスト用のU7242Aフィクスチャを推薦します。

![ソースコード — PDF p29](/assets/localized/figures/en/cf59f9f56625be5d6c61.webp)

図24. アクセシビリティーUSB3 Txのセットアップ

![ソースコード — PDF p29](/docs/rockchip-usb-sq-test/assets/cn-p029-figure-03.webp)

図25. 豊富なUSB3 Tx U7242の据え付け品。

また、USB3.1 Gen1 Type-C(図26)にはN7015A、U7242Aと同じソフトウェアを使用しております。 USB3/3.1 Type-C信号統合テストでは、Keysight N7015A-16A Type-C Test Kitを参照してください。

![ソースコード — PDF p30](/docs/rockchip-usb-sq-test/assets/cn-p030-figure-01.webp)

図26. 豊富なN7015AタイプCの据え付け品。 図27にTektronixのセットアップが示されています。 DPO/MSO70000 の USB-Tx は自動 USB3 の送信機の測定を提供します: https://www.tek.com.cn/datasheet/usb3-transmitter-and-receiver-solutions-datasheet 。

![ソースコード — PDF p31](/docs/rockchip-usb-sq-test/assets/cn-p031-figure-01.webp)

図27. Tektronix USB3 Tx 接続

#### 3.2.5 USB3装置Txの命令 {#325-usb3-device-tx-commands}

一部のチップは、CP1 をトリガーするために、デバイス Tx コマンドが必要です。 スコープがCP1を求めるときだけ入力してください。それ以外の場合は、CP0/CP1スイッチが異常になる場合があります。 表6は、これらのコマンドをリストします。

| チップ | DWC3_0 OTGのホスト3.0 | DWC3_1 OTGのホスト3.0 |
| --- | --- | --- |
| RK1808 | io -4 0xff384008 0xc | N.A |
| RK3228H RK3328 | io -4 0xff478408 0xc | N.A |

通常、デバイスはコマンドなしでTxテストモードに入ります。 表6では、RK1808/RK3228H/RK3328は、手動でCP1を入力するコマンドが必要です。 RK3399/RK3568/RK3588は、デバイスコマンドを必要としません。

#### 3.2.6 USB3装置Txのプロシージャ {#326-usb3-device-tx-procedure}

下記のデバイスTx手順では、Agilent 90000シリーズDSO91204AとU7242Aフィクスチャを使用します。 TektronixまたはLeCroyの手順については、公式ガイドを参照してください。

 3.2.6.1 USB3装置Txの予防措置

チェックテーブル6 最初に. デバイスは通常、接続後に自動的にコンプライアンスモードに入ります。必要に応じて、スコープリクエストのCP1にコマンドを発行します。 デバイスはVBUSの5 Vをソースしてはならない。 スコープまたはPCからU7242A USB電源接続を介してVBUSを供給します。

 3.2.6.2 USB3装置Txのステップ

ステップ1:自動テストソフトウェアを設定します。

![ソースコード — PDF p32](/docs/rockchip-usb-sq-test/assets/cn-p032-figure-01.webp)

図28はソフトウェアV2.01を示しています。 Newer V3.00.0001 は異なるインタフェースです。 以下のようにチャンネルを設定します。

![ソースコード — PDF p33](/docs/rockchip-usb-sq-test/assets/cn-p033-figure-01.webp)

図29. ノーマルチャンネルのデフォルトは3 mケーブルと5インチのPCBモデルを埋め込まれています。 フィクスチャーを直接DUTに接続します。 10cmを超える物理的なケーブルは、ファーエンドテストに失敗する可能性があります。 [なし] または 10 cm 未満のケーブルを使用する。

ステップ2:すべてのUSB3テストを選択します。

![ソースコード — PDF p33](/docs/rockchip-usb-sq-test/assets/cn-p033-figure-02.webp)

図30. 試験項目の選択

ステップ3:自動テストパターン変更をオートメイトに設定し、他の設定をデフォルトで残します。

![ソースコード — PDF p34](/docs/rockchip-usb-sq-test/assets/cn-p034-figure-01.webp)

図31. 設定をテストして下さい。

ステップ4:5 V VBUSの供給を含む、スコープ、備品および装置をプロンプトで接続して下さい。

![ソースコード — PDF p34](/docs/rockchip-usb-sq-test/assets/cn-p034-figure-02.webp)

図32. デバイスTx接続。

ステップ5:Txテストを開始します。

5.1 LFPSテスト指示。

![ソースコード — PDF p35](/docs/rockchip-usb-sq-test/assets/cn-p035-figure-01.webp)

図33。 LFPSテストの前に、DUTからUSB3フィクスチャを取り外し、OKをクリックし、再接続します。

![ソースコード — PDF p35](/assets/localized/figures/en/5285c7fadd7ea460f9b4.webp)

図34. LFPS参照波形。

5.2 LFPSの後、SSCテストのためにプロンプトとして接続を変更します。

![ソースコード — PDF p36](/assets/localized/figures/en/c1a38e286095c6b2bd1b.webp)

図35. SSC接続

5.3 SSC の後、アイ・ディグラムおよびジッタ テストのための関係を変えて下さい。

![ソースコード — PDF p36](/docs/rockchip-usb-sq-test/assets/cn-p036-figure-02.webp)

図36。 眼科とジッタ接続。

5.4 生成されたテストレポートを自動的に確認します。

![ソースコード — PDF p37](/docs/rockchip-usb-sq-test/assets/cn-p037-figure-01.webp)

図37. 試験報告。

![ソースコード — PDF p37](/docs/rockchip-usb-sq-test/assets/cn-p037-figure-02.webp)

図38。 LFPSバースト幅。

![ソースコード — PDF p38](/docs/rockchip-usb-sq-test/assets/cn-p038-figure-01.webp)

図39. LFPSは時間の間隔を繰り返します。

![ソースコード — PDF p38](/docs/rockchip-usb-sq-test/assets/cn-p038-figure-02.webp)

図40. ショートチャンネルアイ。

![ソースコード — PDF p39](/docs/rockchip-usb-sq-test/assets/cn-p039-figure-01.webp)

図41. 遠いエンドの目。

#### 3.2.7 USB3ホストTxコマンド {#327-usb3-host-tx-commands}

表7. USB3 ホスト Tx テストコマンド。

| チップ | DWC3_0 OTGのホスト3.0 | DWC3_1 OTGのホスト3.0 | DWC3_2のホスト3.0 |
| --- | --- | --- | --- |
| RK1808 | io -4 0xff384008 0xc io -4 0xfd000430 0x0a010340 | N.A | N.A |
| RK1820 | io -4 0x1025000430 0x0a010340 | N.A | N.A |
| RK3228H RK3328 | io -4 0xff478408 0xc io -4 0xff600430 0x0a010340 | N.A | N.A |
| RK3366 | io -4 0xff500430 0x0a010340 | N.A | N.A |
| RK3399 | io -4 0xfe800430 0x0a010340 | io -4 0xfe900430 0x0a010340 | N.A |
| RK3528 | io -4 0xfe500430 0x0a010340 | N.A | N.A |
| RK3562 | io -4 0xfe500430 0x0a010340 | N.A | N.A |
| RK3566 RK3568 | io -4 0xfcc00430 0x0a010340 | io -4 0xfd000430 0x0a010340 | N.A |
| RK3576 | io -4 0x23000430 0x0a010340 | io -4 0x23400430 0x0a010340 | N.A |
| RK3588 RK3588S | io -4 0xfc000430 0x0a010340 | io -4 0xfc400430 0x0a010340 | io -4 0xfcd00430 0x0a010340 |
| RV1126B | io -4 0x21500430 0x0a010340 | N.A | N.A |

RK1808/RK3228H/RK3328 には2つのコマンドがあります。最初の書き込みは 0xc で、CP1 を手動でトリガーします。 普通は両方を一緒に実行します。 CP0/CP1の切換えが失敗したら、最初に0x0a010340を書き、そしてCP1が要求されるとき0xcを書きます。 io コマンドは、チップとカーネルを横断して適用します。 RK3399 Linux 3.10/4.4 Type-C カーネルノードについては、セクション 3.4.2 を参照してください。

#### 3.2.8 USB3のホストTxのプロシージャ {#328-usb3-host-tx-procedure}

ソースは、ホストセクションに表示されるが、Agilent 90000シリーズDSO91204A / U7242AデバイスTx手順として、以下を説明します。 TektronixやLeCroyの公式ガイドをご覧ください。

 3.2.8.1 USB3ホストTxの注意事項

まず、USB3ディスクを接続し、ログのSuperSpeedを検証し、削除します。 このステップを省略すると、RK3399 Type-Aテストが失敗する可能性があります。 テストの前にテーブル 7 コマンドを実行します。 ホストは、5 V VBUSを供給します。備品は、デバイステストの反対に供給してはならない。 コマンドのタイミングは Type-A と Type-C の違いです。

 3.2.8.2 USB3ホストTxのステップ

ステップ1: デバイステスト用のソフトウェアを設定します。

ステップ2:備品とスコープを接続しますが、まだホストを接続しないでください。

ステップ3:LFPSテストでは、スコープはホストから備品を切断するように求めます。

ステップ4:テーブル7のチップとポートのコマンドを見つけます。

ステップ5: Type-Aの場合、接続する前にコマンドを発行します。Type-Cの場合は、2〜3秒間待機してからコマンドを発行します。

ステップ6:備品とホストを接続します。テストモードが自動的に始まります。

ステップ7:残りのスコーププロンプトに従って、すべてのテストを完了します。

#### 3.2.9 USB3 Txの承諾モードの確認 {#329-checking-usb3-tx-compliance-mode}

デバイスTxクエリ:`cat /sys/kernel/debug/usb/xxxx/link_state`、テストされたUSBコントローラーノードでXXXXを交換します。 `Compliance`はデバイスTxモードを意味します。 Linux 4.19 以降でホスト Tx の場合、io で xHCI PORTSC を読み込みます。ビット [8:5] はポート リンク状態 (PLS) です。 PLS = 10 (決定) は、コンプライアンスモードを意味します(ソースはデバイスを呼び出します)。 ベースはチップに依存し、TRMを確認してください。 オフセットは0x430です。 RK3399 Host0 PORTSCは0xfe800430およびHost1です0xfe900430。 Linux 5.10以降は、便利なホストTxステータスのポートscノードを公開します。

`cat sys/kernel/debug/usb/xhci/xxxx/ports/port02/portsc`は、XxxxをテストしたxHCIコントローラーノードに置き換えます。 `Link:Compliance mode`はホストTxのテスト モードを意味します。

### 3.3 USB3 Rxの承諾テスト {#33-usb3-rx-compliance-test}

USB3 Rxの電気テストは受信機のジッターの許容テストです。 設定が接続された後、コントローラーは自動的にLoopbackモードに入り、Rxのテストが開始されます。 セットアップは複雑でスコープ依存性なので、このドキュメントではRxの手順が詳しくないため、スコープマニュアルを参照してください。 Loopback エントリーとステータスチェックのみを説明します。

#### 3.3.1 USB3 Rxのプロシージャ {#331-usb3-rx-procedure}

ループバックエントリ: Polling.Configuration でリンクトレーニング, テスターの T2 パターン内の Loopback ビットの検出は自動的に、USB3 PHY をループバックモード (図 42) に設定します。

![ソースコード — PDF p42](/docs/rockchip-usb-sq-test/assets/cn-p042-figure-01.webp)

図42。 USB3のループバックの記入項目。 受信機のジッター許容テスト手順については、SuperSpeed USB Rev の電気コンプライアンステスト仕様を参照してください。

1.0aのセクションTD.1.5受信機のジッターの許容テスト、詳細なテスト手順を与えます。

#### 3.3.2 USB3 Rxのループバック モードの確認 {#332-checking-usb3-rx-loopback-mode}

デバイス Rx クエリ: `cat /sys/kernel/debug/usb/xxxx/link_state`、テスト済み USB コントローラー ノードで xxxx を交換します。

`Loopback`はデバイスRxモードを意味します。 Linux 4.19 以前では、ホスト Rx については、io で xHCI PORTSC を読み込みます。ビット [8:5] PLS = 11 (決定) は Loopback モードを意味します。 ベース用のチップTRMをチェックします。オフセットは0x430です。 RK3399 Host0 PORTSC = 0xfe800430、Host1 = 0xfe900430。 Linux 5.10以降では、`cat sys/kernel/debug/usb/xhci/xxxx/ports/port02/portsc` を使用して、実際の xHCI ノードで xxxx を置き換えます。 `Link:Test mode`はホストRxモードを意味します。

### 3.4 USB3のコンプライアンスの問題とソリューション {#34-usb3-compliance-problems-and-solutions}

#### 3.4.1 デバイスはTxモードに入ることができません {#341-device-cannot-enter-tx-mode}

USB3 デバイスは通常、コマンドなしで Tx モードに入ります。 いない場合は、VBUS を最初に測定します。 デバイスTx準拠仕様は、VBUS 5 Vのセルフ供給からデバイスを禁止します。これにより、自動コンプライアンスエントリが防止されます。 備品はVBUSを供給しなければなりません:USBケーブルでスコープまたはPCにUSB電源ポートを接続して下さい。

#### 3.4.2 RK3399 USB3の問題 {#342-rk3399-usb3-issues}

1. RK3399 Type-A HostはTxを入力することができません。ホストTxの注意に記載されているテストの前にUSB3ディスクを差し込みます。それ以外のエントリが失敗する可能性があります。 あるいは、DTS ノード `usbdrd_dwc3_0` および `usbdrd_dwc3_1` から `snps,usb3-warm-reset-on-resume-quirk` を削除することもできます。

2. RK3399 Type-C HostはTxを入力することができません。通常、ホストTxの手順が動作します。 失敗した場合はVBusをチェックしてください。 恒久的に電源を入れられたVBusはエントリを防ぐことができます。 方法1:VBusソフトウェア制御を行い、5 Vをデフォルトで使用せず、Type-C-to-Type-Aケーブルを取り付けた後にのみ5 Vを使用できます。 方法2:対応するDTS `dr_mode`を`"host"`にセットして下さい。

3. RK3399 Type-A Host は Rx Loopback を入力できません。まず USB3 ディスクを差し込み、シリアルログで SuperSpeed を確認し、ファームウェアが USB3 をサポートしていることを確認してください。 ディスクを削除し、テストを開始します。 このステップがなければ、Type-A は Loopback に入らないかもしれません。

4. RK3399 Linux 3.10/4.4 USB3ホストTxの手順。

注意: RK3399 のみに適用されます。

1. RK3399 Linux 3.10 / 初期Linux 4.4. Type-C0 の正規/逆方向では、次の first/second コマンドを使用します。Type-C1 では、第 3 分の 4 を使用します。

```sh
echo test_u3 > /sys/kernel/debug/usb@fe800000/host_testmode
echo test_flip_u3 > /sys/kernel/debug/usb@fe800000/host_testmode
echo test_u3 > /sys/kernel/debug/usb@fe900000/host_testmode
echo test_flip_u3 > /sys/kernel/debug/usb@fe900000/host_testmode
```

2. RK3399のより新しいLinux 4.4:タイプC0のノーマル/逆転させた使用命令1/2のタイプC1は3/4を命令します。 最終クエリはエントリをチェックします。 U2: test_packet は U2 のテスト モードを意味します。 U3: コンプライアンス モードは U3 テスト モードを意味します; U3: UNKNOWN はテスト モードで意味しません。

```text
echo test_u3 > /sys/devices/platform/usb0/host_testmode
echo test_flip_u3 > /sys/devices/platform/usb0/host_testmode
echo test_u3 > /sys/devices/platform/usb1/host_testmode
echo test_flip_u3 > /sys/devices/platform/usb1/host_testmode
cat /sys/kernel/debug/usb3 控制器节点/host_testmode
U2: test_packet // means that U2 in test mode
U3: compliance mode // means that U3 in test mode
```

#### 3.4.3 RK1808 USB3の問題 {#343-rk1808-usb3-issues}

1. RK1808 Type-A USB3 HostはRx Loopbackを入力することができません:以下の変更を使用してソフトウェアのハブの自動停止を無効にします。

```text
diff --git a/drivers/usb/core/usb.c b/drivers/usb/core/usb.c
index 36e5098..0b2930d 100644
--- a/drivers/usb/core/usb.c
+++ b/drivers/usb/core/usb.c
@@ -66,7 +66,7 @@ int usb_disabled(void)
 EXPORT_SYMBOL_GPL(usb_disabled);

 #ifdef CONFIG_PM
-static int usb_autosuspend_delay = 2;          /* Default delay value,
+static int usb_autosuspend_delay = -1;         /* Default delay value,
```

#### 3.4.4 RK3588 USB3の問題 {#344-rk3588-usb3-issues}

Linux 5.10 の RK3588 USB3 Tx/Rx テストは、次の注意が必要です。

1. Type-C0 デバイステストの前に、コントローラーの自動停止を無効にします。

```text
echo on > /sys/devices/platform/usbdrd3_0/fc000000.usb/power/control
```

2. Type-C ホストのテストでは、Type-C フィクスチャーを最初にポートに接続し、2～3秒間待機して自動ホストスイッチングを行い、ホストコマンドをテーブル 7 で発行します。

3. Rx が自動的に Loopback を入力することができない場合は、`snps,dis_u3_susphy_quirk;` を DTS DWC3 コントローラーの設定に追加します。

4. Type-C0 デバイス Tx: `cat /sys/kernel/debug/usb/fc000000.usb/link_state`; `Compliance` はテスト モードを確認します。

5. Type-C0 デバイス Rx: `cat /sys/kernel/debug/usb/fc000000.usb/link_state`; `Loopback` はテスト モードを確認します。

6. ホストTxは、タイプC1を例に使用します。`cat sys/kernel/debug/usb/xhci/xhci-hcd.8.auto/ports/port02/portsc`;`Link:Compliance mode`はホストTxモードを確認します。

7. ホストRxは、タイプC1を例に使用:`cat sys/kernel/debug/usb/xhci/xhci-hcd.8.auto/ports/port02/portsc`;`Link:Test mode`はホストRxモードを確認します。

## 4. . USB3 HUBの承諾テスト {#4-usb3-hub-compliance-test}

スクリプトの注釈: USB2 の例には 4 つの HUB が、HUB[2] を選択し、2 を移植し、q で終了します。 USB3 は、スーパースピードハブの 0 を選択し、1 ポート1 で (ポート2 の場合は 2 ) 。 q はテストを終了します。 元のターミナル出力および中国のアノテーションは変更されません。

USB3 HUBのコンプライアンスは上流および下流港をカバーしていますが、実用的なアプリケーションは通常、ここで主題であるユーザーアクセス可能な下流港だけをテストします。 一般的なチップは、GL352x、VL812、VL813、USB5734、RTS5411、およびCYPRESS HX3が含まれています。 USB2 HUBテストとは異なり、RockchipUSB3 HUBコンプライアンスはスクリプトのみを使用しています。

1. テストスクリプトをダウンロードしてコンパイルします。 ソース: https://redmine.rockchip.com.cn/documents/113、USB_HUB_Compliance_Test_Script ファイル。

2. スクリプトを実行します。: 例はRK3399でGL3523をテストします。 (1)スクリプトをAdbでAndroidにプッシュします。 (2) Linux-eyeの権限を変更します。 (3) それを実行してUSB3 HUBポートテストモードに入ります。 (3.1) カーネルログからテストされたHUBを識別します。

```text
adb push C:\Users\user\Desktop\linux-eye /data
root@rk3399:/data # chmod 777 linux-eye
```

```text
[  139.427845] usb 6-1: new SuperSpeed USB device number 2 using xhci-hcd
[  139.445641] usb 6-1: New USB device found, idVendor=05e3, idProduct=0612
[  139.445708] usb 6-1: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[  139.445738] usb 6-1: Product: USB3.0 Hub
[  139.445763] usb 6-1: Manufacturer: GenesysLogic
[  139.452409] usb 5-1: new high-speed USB device number 2 using xhci-hcd
[  139.463572] hub 6-1:1.0: USB hub found
[  139.465861] hub 6-1:1.0: 4 ports detected
[  139.589854] usb 5-1: New USB device found, idVendor=05e3, idProduct=0610
[  139.589920] usb 5-1: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[  139.589950] usb 5-1: Product: USB2.0 Hub
[  139.589975] usb 5-1: Manufacturer: GenesysLogic
[  139.607244] hub 5-1:1.0: USB hub found
[  139.609146] hub 5-1:1.0: 4 ports detected
```

(3.2) テストスクリプトを実行します。

```text
root@rk3399:/ # ./data/linux-eye

LinuxEye - select one of the following hub for testing.

        [ 0]    4-port Super-Speed hub at tier 2 of Bus 6
                (VID: 05E3, PID: 0612, Address: 2)

        [ 1]    4-port High-Speed hub at tier 2 of Bus 5
                (VID: 05E3, PID: 0610, Address: 2)

    Please enter [0 ~ 1] to select a hub or 'q' to quit: 0 （输⼊0，表⽰测试super-speed）
                [ 1] is open
                [ 2] is open
                [ 3] is open
                [ 4] is open
    Please enter [1 ~ 4] to select a port or 'q' to quit: 1 （输⼊1，表⽰测试USB3 HUB
port1，如果测试port2，则输⼊2，以此类推）
    device file /dev/bus/usb/006/002 opened successfully
           Port (1) Status: 02A0
    LinuxEye - Start testing port 1 of device 2 on bus 6    （开始测试）
                Type 'q' to stop the test: q                （测试结束，输⼊q，退出）
```

(3.3) 他のUSB3 HUBの下り流港のために繰り返して下さい。

## 5. .. RockchipUSB SQツール {#5-rockchip-usb-sq-tool}

RockchipUSB SQツールは、RockchipのUSB PHY信号統合デバッガです。 テストコマンドをクエリし、PHY シグナルを動的に調整し、チューニング結果から PHY ドライバーコードを生成します。 Rockchip_Introduction_USB_SQ_Tool_CN をご覧ください。 ダウンロード: https://redmine.rockchip.com.cn/documents/113 .

## 6. .. リファレンス {#6-references}

1. USB 2.0の指定

2. USB 3.1の指定

3. 豊富な N5416A USB 2.0 の承諾テスト選択

4. 豊富なUSB2.0の高速装置SQテスト

5. Keysight N7015A-16A Type-Cテストキット

6. USB 2.0電気コンプライアンステスト仕様バージョン1.07

7. 超速USBのRevのための電気コンプライアンス テストの指定。 1.0aの

{% endraw %}
