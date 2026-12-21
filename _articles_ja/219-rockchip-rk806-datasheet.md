---
title: 'Rockchip RK806データシート: 電力チャネル、登録、電気制限'
description: 'RockchipRK806データシート: 電力チャネル, レジスタと電気限界 — Rev1.3'
excerpt: 'Rockchip RK806データシート: 電力チャネル、登録、電気制限'
translation_key: 219-rockchip-rk806-datasheet
slug: 219-rockchip-rk806-datasheet
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: hardware
products: []
tags:
- ArmSoM
- Rockchip
- RK806
- データシート
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RK806データシート: 電力チャネル、登録、電気制限

このArmSoMプラットフォームでは、RK806 ICを文書化し、特定のArmSoMボードとの互換性を確立しません。 正確なRK806の変種、回路図、レールおよびBSPを確認してください。 アプリケーション回路とパフォーマンスデータは、ArmSoM ハードウェアテストではなく、Rockchipの例です。 SDK/kernel のバージョンを指定していません。 出典:英語122ページ RK806 Rev1.3 PDF 日付の2023-10-19 (カバー:Oct.2023) 全部33点は、独自に英語をコピーしたオリジナルです。 カバー、リビジョンヒスト、非技術的な法的/連絡先は省略されます。技術的条件とソースの矛盾が保持されます。

## 1.1 概要 {#11-overview}

RK806は、いくつかの外部コンポーネントとの完全なソリューションを提供する複雑な電源管理ICです。 同期ステップダウンDC-DCコンバータは、高速負荷伝送応答のためのrippleベースの制御を使用します。 出力電圧は、プロセッサの動作状態と動的に変化して効率を最大化することができます。ほとんどのチャネルは、I2CまたはSPI上で構成されます。 ソフトスタートで侵入電流を削減 周波数を転換し、制御方法は外的なinductance/キャパシタンスを減らします。 6つのLDOチャネルはコンバージョン効率のためのto2Vの入力を受け付けます;5つの付加的なNMOS LDOsは統合されます。 LDO 出力電圧はすべて I2C/SPI 上で構成可能です。 OTP ベースの電源/ダウンシーケンシングは、カスタマイズされたシーケンス用に構成可能です。 RK806 装置は同期パワーアップ/ダウンとマスター/スレーブとして協力できます。 パッケージ: QFN68、7.0×7.0mm、0.35mmピッチ。

## 1.2 特徴 {#12-features}

入力範囲2.7–5.5V;低いスタンバイcurrent10uA。 出力範囲は0.5～3.4Vです。 BUCK1:6.5A 最高;BUCK2/3/4:5A;BUCK5/6/7/8/9/10:3A、非常に速い一時的な応答と。 NLDO1/2/5:300mA;NLDO3/4:500mA;PLDO1/4:500mA;PLDO2/3/5:300mA;VCCIO:300mA。 OTPプログラムのシーケンシングと電圧。 デュアル・ピーミーの協同およびI2C/SPIコミュニケーションは支えられます;7×7mm QFN68のパッケージ。

## 1.3 ブロック図 {#13-block-diagram}

![図1-1 機能ブロック図](/docs/rockchip-rk806-datasheet/images/figure-1-1.webp)

図1-1 機能ブロック図 — 英語の原本、Rev1.3、PDF のページ 9.

## 1.4 典型的な適用 {#14-typical-applications}

![単一RK806の適用](/docs/rockchip-rk806-datasheet/images/figure-1-2.webp)

シングルRK806アプリケーション — 英語のオリジナル、Rev1.3、PDFページ10.

![ツーRK806、I2C](/docs/rockchip-rk806-datasheet/images/figure-1-3.webp)

ツイート RK806 , I2C - 英語の原本, Rev1.3, PDFのページ 11.

![ツーRK806、SPI](/docs/rockchip-rk806-datasheet/images/figure-1-4.webp)

ツイート RK806 , SPI - 英語のオリジナル, Rev1.3, PDFのページ 11.

## 2 パッケージ情報 {#2-package-information}

RK806-1/-2/-3はRoHS QFN68 (7×7)、テープごとの供給された2000部分および巻き枠の箱ごとの5テープです。 マーキング:Rockchipブランド、RKXXXXチップ名、ABCサブコントラクター、xxxXXXダイロット、DEFGデイト、NXXXXXXXXX FXX OSATサブロット。 マークイラストはピン1を識別する3つのマークです。 湿気の感受性 MSL3; 鉛の終わり/ピン材料 Sn。 導線、角のリード、ダイアタッチパッドにコプランリティーを適用します。 次元bは金属で処理されたターミナル、測定された0.15–0.30mmに、他の端の任意半径を除いて加えます。

| 注文可能な装置 | RoHS指令 | パッケージ | 梱包材 |
| --- | --- | --- | --- |
| RK806-1 | RoHS指令 | QFN68 (7×7) | 2000 PC/テープ;5 テープ/箱;巻き枠 |
| RK806-2 | RoHS指令 | QFN68 (7×7) | 2000 PC/テープ;5 テープ/箱;巻き枠 |
| RK806-3 | RoHS指令 | QFN68 (7×7) | 2000 PC/テープ;5 テープ/箱;巻き枠 |

![RK806-1の上の印](/docs/rockchip-rk806-datasheet/images/figure-mark-1.webp)

RK806-1 のトップ マーク — 英語の原物、Rev1.3、PDF ページ 12.

![RK806-2の上の印](/docs/rockchip-rk806-datasheet/images/figure-mark-2.webp)

RK806-2 のトップ マーク — 英語の原物、Rev1.3、PDF ページ 12.

![RK806-3の上の印](/docs/rockchip-rk806-datasheet/images/figure-mark-3.webp)

RK806-3 のトップ マーク — 英語の原物、Rev1.3、PDF のページ 13.

![図2-1 QFN68寸法](/docs/rockchip-rk806-datasheet/images/figure-2-1.webp)

図2-1 QFN68 寸法 — 英語の原物、Rev1.3、PDF のページ 13.

| シンボル | 最小/mm | わずかな/mm | マックス/ mm |
| --- | --- | --- | --- |
| A | 0.80 | 0.85 | 0.90 |
| A1 | - | 0.02 | 0.05 |
| b | 0.10 | 0.15 | 0.20 |
| b1 | 0.08 再燃 |  |  |
| C | 0.18 | 0.20 | 0.25 |
| D | 6.90 | 7.00 | 7.10 |
| D2 | 5.39 | 5.49 | 5.59 |
| e | 0.35BSCの |  |  |
| ネッダ | 5.60BSCの |  |  |
| E | 6.90 | 7.00 | 7.10 |
| E2 | 5.39 | 5.49 | 5.59 |
| ネクスト | 5.60BSCの |  |  |
| L | 0.35 | 0.40 | 0.45 |
| L1 | 温度: 0.10BSC |  |  |
| L2 | 0.35 | 0.40 | 0.45 |
| k | 0.20 | - | - |
| h | 0.30 | 0.35 | 0.40 |
| aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa aaa を する | 0.07 |  |  |
| パンプス | 0.08 |  |  |
| カートン | 0.10 |  |  |
| ドッディ | 0.10 |  |  |
| イー | 0.10 |  |  |
| ふりがな | 0.05 |  |  |

単一値REF/BSCおよび幾何学的な許容セルは、ソースmin/nom/max列に及ぶ;値は独立した最小限ではなく、一度示される。

![図2-2 ピン代入、ピッチ0.35mm](/docs/rockchip-rk806-datasheet/images/figure-2-2.webp)

図2-2 ピン代入、ピッチ0.35mm — 英語原本、Rev1.3、PDFページ14

| ピン | 名前 | 説明 | I/O |
| --- | --- | --- | --- |
| 1 | VCC9 | バック9の電源。 | I |
| 2 | SYNC | マスターおよびスレーブ同期信号。 | I/O |
| 3 | SYNC_CLK | 32k同期のクラック。 | I/O |
| 4 | PWRON | 電源キー 内部プルアップ抵抗は、約45K〜VCCAです。 | I |
| 5 | VOUT8 | バック8の出力フィードバック電圧。 | I |
| 6 | SW8 | バック8のノードを切り替えます。 | O |
| 7 | VCC8 | バック8の電源。 | I |
| 8 | NLDO5 | NMOS LDO5の出力。 | O |
| 9 | VCC14 | NLDO4/5の電源。 | I |
| 10 | NLDO4 | NMOS LDO4の出力。 | O |
| 11 | NLDO3 | NMOS LDO3の出力。 | O |
| 12 | NLDO2 | NMOS LDO2の出力。 | O |
| 13 | VCC13 | NLDO1/2/3の電源。 | I |
| 14 | NLDO1 | NMOS LDO1の出力。 | O |
| 15 | MOSI/SDA | SPI MOSI の特長 I2C SDA. の特長 | I/O |
| 16 | MISO/PWRCRTL3 | SPI MISO の特長 PWRCRTL3制御。 | I/O |
| 17 | CLK/SCL | SPI CLK の特長 I2C SCL. の特長 | I |
| 18 | CS | 電源を入れるときにSPI/I2Cモードを選択します。(VCCAに接続しないと、VCCAに接続すると、I2Cモード)。 SPIモードでは、SPIのCSピンに使用します | I |
| 19 | INT | 中断。 | O |
| 20 | VCCIO | I2C/SPI の出力。 | O |
| 21 | VCCA | アナログ電源。 PLDO6/RESETB/INTおよびシステム論理の電源。 | I |
| 22 | VCC4 | バック4の電源。 | I |
| 23 | SW4 | バック4のノードを切り替えます。 | O |
| 24 | VOUT4 | バック4の出力フィードバック電圧。 | I |
| 25 | VOUT10 | バック10の出力フィードバック電圧。 | I |
| 26 | SW10 | バック10のノードを切り替えます。 | O |
| 27 | VCC10 | バック10の電源。 | I |
| 28 | VCC6 | バック6の電源。 | I |
| 29 | SW6 | バック6のノードを切り替えます。 | O |
| 30 | VOUT6 | バック6の出力フィードバック電圧。 | I |
| 31 | FB6 | 拡張された分けられた抵抗モードフィードバック電圧のバック6。 | I |
| 32 | VDC | 信号のVDC力。 | I |
| 33 | VCC2 | バック2の電源。 | I |
| 34 | VCC2 | バック2の電源。 | I |
| 35 | SW2 | バック2のノードを切り替えます。 | O |
| 36 | SW2 | バック2のノードを切り替えます。 | O |
| 37 | VOUT2 | バック2の出力フィードバック電圧。 | I |
| 38 | FB2 | 外部はバック2の抵抗モードフィードバック電圧を分けました。 | I |
| 39 | EXT_EN | 拡張DCDCDCDCを制御可能。 マスター/スレーブ選択。 | I/O |
| 40 | RESETB | AP をリセットします。 この足のGNDへの同等キャパシタンスは0.3uFよりも大きくなることはできません | I/O |
| 41 | VOUT7 | バック7の出力フィードバック電圧。 | I |
| 42 | SW7 | バック7のノードを切り替えます。 | O |
| 43 | VCC7 | バック7の電源。 | I |
| 44 | VCC5 | バック5の電源。 | I |
| 45 | SW5 | バック5のノードを切り替えます。 | O |
| 46 | VOUT5 | バック5の出力フィードバック電圧。 | I |
| 47 | FB5 | 外部は、バック5の抵抗モードフィードバック電圧を分割しました。 | I |
| 48 | FB1 | 外部はバック1の抵抗モードフィードバック電圧を分けました。 | I |
| 49 | VOUT1 | バック1の出力フィードバック電圧。 | I |
| 50 | SW1 | バック1のノードを切り替えます。 | O |
| 51 | SW1 | バック1のノードを切り替えます。 | O |
| 52 | VCC1 | バック1の電源。 | I |
| 53 | VCC1 | バック1の電源。 | I |
| 54 | VCC3 | バック3の電源。 | I |
| 55 | SW3 | バック3のノードを切り替えます。 | O |
| 56 | VOUT3 | バック3の出力フィードバック電圧。 | I |
| 57 | PLDO3 | PMOS LDO3の出力。 | O |
| 58 | PLDO2 | PMOS LDO2の出力。 | O |
| 59 | VCC11 | PLDO1/2/3の電源。 | I |
| 60 | PLDO1 | PMOS LDO1の出力。 | O |
| 61 | PWRCRTL2 | PWRCRTL2制御。 | I/O |
| 62 | PWRCRTL1 | PWRCRTL1制御。 | I/O |
| 63 | PLDO4 | PMOS LDO4の出力。 | O |
| 64 | VCC12 | PLDO4/5の電源。 | I |
| 65 | PLDO5 | PMOS LDO5の出力。 | O |
| 66 | FB9 | 外部はバック9の抵抗モードフィードバック電圧を分けました。 | I |
| 67 | VOUT9 | バック9の出力フィードバック電圧。 | I |
| 68 | SW9 | バック9のノードを切り替えます。 | O |
| 展示会情報 | ePAD | グラウンド |  |

## 3 電気特性 {#3-electrical-characteristics}

絶対最大定格を超過することは、デバイス/システム信頼性と安全性を永久に損傷し、妥協する可能性があります。 推奨条件外での機能性動作は保証しておりません。 他に明記されていない、典型的な電気データはVCCA=を使用します。 5.0V ,TA= ,TA= の 25°C . . . VCCAはアナログ供給であり、>= VCC1–VCC14 . . . Source のスペル EST_EN とりあえず SYNS_CLK 電気テーブルに、とは異なる、保存されます EXT_EN/SYNC_CLK 他の場所。 NLDO/PLDO の精度列は、しばしば0.99/1/ 1.01V ノート名が異なる正式な電圧を保ちながら、両方の列は、ソースを静かに修正することなく保持されます。

### 3.1 絶対最大定格 {#31-absolute-maximum-ratings}

| パラメータ | 分 | マックス | ユニット |
| --- | --- | --- | --- |
| 電圧範囲 すべてのピン | -0.3 | 6.5 | V |
| ピンの電圧範囲 SWX | -0.3（-2V のための &lt;20ns と - 3.5V のための &lt;10ns） | 6.5 (7V のための &lt;20ns) | V |
| 保管温度範囲、T S | -40 | 150 | ℃ |
| 動作温度範囲、T J | -40 | 125 | ℃ |
| 最高のはんだ付けする温度、Tの解決 |  | 300 | ℃ |

### 3.2 推奨動作条件 {#32-recommended-operating-conditions}

| パラメータ | 分 | 典型的な | マックス | ユニット |
| --- | --- | --- | --- | --- |
| ピンの電圧範囲 VCCx/VCCA/SYNC/SYNC_CLK/VDC/PWRON/EST_EN/CS/RESETB/INT | 2.7 | 5 | 5.5 | V |
| 電力の消散 |  |  | 2 | W |
| ピンVCCIO/MOSI/MISO/PWRCRTL1/PWRCRTL2の電圧範囲 | 1.62 |  | 3.4 | V |

| パラメータ | シンボル | 条件/ノート | 分 | 典型的な | マックス | ユニット |
| --- | --- | --- | --- | --- | --- | --- |
| I2Cインタフェース(7bit I2Cアドレス :マスターI2Cアドレスは0x23、スレーブI2Cアドレスは0x25) |  |  |  |  |  |  |
| SCLクロック周波数 | dc sc |  |  |  | 1000 | キロヘルツ |
| ロジック入力 |  |  |  |  |  |  |
| 入力低レベル電圧:PWRON、SYNC、SYNS_CLK | V IL(V IL)の特長 |  |  |  | 0.3+VCCAの特長 | V |
| 入力低レベル電圧:VDC | V IL1 |  |  |  | 0.65 | V |
| 入力高レベル電圧:MOSI、MISO、CS、PWRCRTL1/2、RESETB、INT | V IH1 |  | ヴィクシオ*0.7 |  | 0.3+VCCIO(VCCIO) | V |
| 入力高レベル電圧:PWRON、VCCx、VCCA、SYNC、SYNC_CLK | V IH2 |  | VCCA*0.7の特長 |  | 0.3+VCCAの特長 | V |
| 入力高レベル電圧:VDC | V IH3 |  | 0.88 |  |  | V |

### 3.3 DC 特性 {#33-dc-characteristics}

| パラメータ | シンボル | 条件/ノート | 分 | 典型的な | マックス | ユニット |
| --- | --- | --- | --- | --- | --- | --- |
| パワー・ディストリビューション |  |  |  |  |  |  |
| 流れをシャットダウン | サインイン |  |  | 10 | 12 | uA |
| 電流の電源 1: すべてのバックス、LDOs の電源オン、Null の負荷 | アクア1 |  |  | 1.8 |  | mA |
| 電源オンと睡眠電流:すべてのバックス、LDOsの電源オン、低電力モード、スリープモード、Null負荷 | 眠り |  |  | 0.85 |  | mA |
| システム特性 |  |  |  |  |  |  |
| VCCx 電圧がそれより低いとき VB_UV のしきい値、PMIC は操業停止です。 | ヴィヴルフ | I2C による 2.7V~3.4 V はプログラムしました。 典型的なのは2.7Vです。 型式:VB_UV_SEL=0b000 | 2.646 | 2.7 | 2.754 | V |
|  |  | VB_UV_SEL=0b011 | 2.94 | 3.0 | 3.06 | V |
|  |  | VB_UV_SEL=0b111 | 3.332 | 3.4 | 3.468 | V |
| VCCx 電圧がそれより低いとき VB_LO のしきい値、PMIC は操業するか、または中断起こります。 | ヴィクトリア | I2C による 2.8V~3.5 V はプログラムしました。 典型的なのは3.2Vです。 VB_LO_SEL=0b000 | 2.744 | 2.8 | 2.856 | V |
|  |  | VB_LO_SEL= 0b100 | 3.136 | 3.2 | 3.264 | V |
|  |  | VB_LO_SEL= 0b111 | 3.43 | 3.5 | 3.57 | V |
| VCCx 電圧がそれより高いとき VB_OV のしきい値、PMIC は操業停止です。 | ヴィオフ |  | 5.8 | 6.0 | 6.2 | V |
| TSDは、温度がそれよりも高くなったら、PSMはシャットダウンします。 | ツイート | プログラミングされるI2C/SPIによる140/160 °C。 典型的なは160°Cです。 TSD_TEMP=0b0 | 135 | 140 | 145 | ℃ |
|  |  | TSD_TEMP=0b1 | 155 | 160 | 165 | ℃ |
| T 警告しきい値、温度がそれよりも高いとき、中断が発生します。 | ティワ | I2C/SPI による 85~115 °C はプログラムしました。 典型的なは115°Cです。 HOTDIE_TEMP[1:0]=0b00 | 80 | 85 | 90 | ℃ |
|  |  | HOTDIE_TEMP= 0b01 | 90 | 95 | 100 | ℃ |
|  |  | HOTDIE_TEMP= 0b10 | 100 | 105 | 110 | ℃ |
|  |  | HOTDIE_TEMP= 0b11 | 110 | 115 | 120 | ℃ |
| ロングプレスPWRONキータイム | テルプ | I2C/SPI による 6s~12s がプログラムしました。 典型的なは6sです。 PWRON_LP_OFF_TIME=0b00 | 5.76 | 6 | 6.24 | s |
|  |  | PWRON_LP_OFF_TIME=0b01 | 7.68 | 8 | 8.32 | s |
|  |  | PWRON_LP_OFF_TIME=0b10 | 9.6 | 10 | 10.4 | s |
|  |  | PWRON_LP_OFF_TIME=0b11 | 11.52 | 12 | 12.48 | s |
| RCオシレーターの周波数は32.768 kHzです | 32KHzクロック |  | 31.45 | 32.768 | 34.08 | kHz |
| 短押しPWRONのキーの時間 | ツイート | 20ms/500ms プログラミングとOTPプログラムのI2C/SPIによるプログラム 典型的なはあります 500ms. PWRON_ON_TIME=0b0 | 480 | 500 | 520 | ミリ秒 |
|  |  | PWRON_ON_TIME=0b1 | 19.2 | 20 | 20.8 | ミリ秒 |
| 順序を始動させる |  |  |  |  |  |  |
| チャンネル間の1mS間隔で起動 |  |  | 0.96 | 1 | 1.04 | mS |
| BUCK1:速い負荷一時的な応答のステップ ダウンのコンバーター |  |  |  |  |  |  |
| 入力供給電圧範囲 | パワーコンダクタ |  | 2.7 |  | 5.5 | V |
| フィードバック電圧、デフォルト | ヴィフブ1 | 外部抵抗器分岐器の選択、R1=R2=100K | 0.99 | 1.0 | 1.01 | V |
| 内部フィードバックの参照 | Vref_exfb | デフォルトは無効にします。 有効登録 0xFD&lt;0&gt;=1. | 0.495 | 0.5 | 0.505 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | ヴィフブ1 | 内部分岐モードを選択した場合: I2C/SPI がプログラムした 0.5V~3.4V がプログラムした。 典型的なのは、0.8V. レジスタ0x1A、ステップ= 6.25mVで調整します。 | 0.792 | 0.8 | 0.808 | V |
| 負荷一時的な応答 L=0.22uH、Cout=66uF。 | パワード1 | 6.5Aへの0.65A、1A/uS、Vout=0.8V |  | 38 |  | mV |
| 評価される出力電流 | いっぷ1 |  | 6.5 |  |  | A |
| CCMモード(Vin=3.8V、Vout=1.5V)のときの切換えの頻度 | フィス1 | ビン・ヴォート&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| 変換効率(Vin=4.2V、Vout=0.8V) |  | Iout=6.5A Iout=1.5A Iout=0.65A |  | 68 85 81 |  | % |
| BUCK2:速い負荷一時的な応答のステップ ダウンのコンバーター |  |  |  |  |  |  |
| 入力供給電圧範囲 | パワーコンボ2 |  | 2.7 |  | 5.5 | V |
| フィードバック電圧、デフォルト | ヴィクトリア2 | 外部抵抗器分岐器の選択、R1=R2=100K | 0.99 | 1.0 | 1.01 | V |
| 内部フィードバックの参照 | Vref_exfb | デフォルトは無効にします。 有効登録 0xFD&lt;1&gt;=1. | 0.495 | 0.5 | 0.505 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | ヴィクトリア2 | 内部分岐モードが選択されている場合: I2C /SPI によって 0.5V~3.4V はプログラムしました。 典型的なのは0.8Vです。 レジスタ 0x1B、ステップ=6.25mV で調整します。 | 0.792 | 0.8 | 0.808 | V |
| 負荷一時的な応答 L=0.22uH、Cout=66uF。 | パワード2 | 0.5A〜5A、1A / uS、Vout=0.8V |  | 30 |  | mV |
| 評価される出力電流 | Imax2の特長 |  | 5 |  |  | A |
| CCMモード(Vin=3.8V、Vout=1.5V)のときの切換えの頻度 | フィス2 | ビン・ヴォート&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| 変換効率(Vin=4.2V、Vout=0.8V) |  | Iout=5A Iout=1A Iout=0.5A |  | 67 84 81 |  | % |
| BUCK3:速い負荷一時的な応答のステップ ダウンのコンバーター |  |  |  |  |  |  |
| 入力供給電圧範囲 | パワー3 |  | 2.7 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | Vbuck3の特長 | I2C /SPI がプログラムした 0.5V~3.4V をプログラムしました。 典型的なのは0.8Vです。 レジスタ 0x1C、ステップ=6.25mV で調整して下さい | 0.792 | 0.8 | 0.808 | V |
| 負荷一時的な応答 L=0.22uH、Cout=66uF。 | Vdrop3の特長 | 0.5A〜5.0A、1A / uS、Vout=0.8V |  | 30 |  | mV |
| 評価される出力電流 | Imax3の特長 |  | 5 |  |  | A |
| CCMモード(Vin=3.8V、Vout=1.5V)のときの切換えの頻度 | フィス3 | ビン・ヴォート&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| 変換効率(Vin=4.2V、Vout=0.8V) |  | Iout=5A Iout=1A Iout=0.5A |  | 66 84 82 |  | % |
| BUCK4:速い負荷一時的な応答のステップ ダウンのコンバーター |  |  |  |  |  |  |
| 入力供給電圧範囲 | パワーコンボ4 |  | 2.7 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | Vfb4の特長 | I2C /SPI がプログラムした 0.5V~3.4V をプログラムしました。 典型的なのは0.8Vです。 レジスタ0x1D、ステップ=6.25mVで調整して下さい | 0.792 | 0.8 | 0.808 | V |
| 負荷一時的な応答 L=0.22uH、Cout=66uF。 | Vdrop4の特長 | 0.5A〜5A、1A / uS、Vout=0.8V |  | 22 |  | mV |
| 評価される出力電流 | Imax4の特長 |  | 5 |  |  | A |
| CCMモード(Vin=3.8V、Vout=1.5V)のときの切換えの頻度 | フィス4 | ビン・ヴォート&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| 変換効率(Vin=4.2V、Vout=0.8V) |  | Iout=5A Iout=1A Iout=0.5A |  | 66 84 82 |  | % |
| BUCK5:速い負荷一時的な応答のステップ ダウンのコンバーター |  |  |  |  |  |  |
| 入力供給電圧範囲 | パワー5 |  | 2.7 |  | 5.5 | V |
| フィードバック電圧、デフォルト | Vfb5の特長 | 外部抵抗器分岐器、R1=R2=100Kの選択。 | 0.99 | 1.0 | 1.01 | V |
| 内部フィードバックの参照 | Vref_exfb | デフォルトは無効にします。 有効登録 0xFD&lt;4&gt;=1. | 0.495 | 0.5 | 0.505 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | Vfb5の特長 | 内部分岐モードが選択されている場合: I2C /SPI によって 0.5V~3.4V はプログラムしました。 典型的なのは0.8Vです。 レジスタ 0x1E、ステップ=6.25mV で調整します。 | 0.792 | 0.8 | 0.808 | V |
| 負荷一時的な応答 L=470nH、Cout=44uF。 | パワード5 | 0.3A〜3A、1A / uS、Vout=0.8V |  | 20 |  | mV |
| 評価される出力電流 | Imax5の特長 |  | 3 |  |  | A |
| CCMモード(Vin=3.8V、Vout=1.5V)のときの切換えの頻度 | フィス5 | ビン・ヴォート&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| 変換効率(Vin=4.2V、Vout=0.8V) |  | Iout=3A Iout=1A Iout=0.25A |  | 65 82 81 |  | % |
| BUCK6:速い負荷一時的な応答のステップ ダウンのコンバーター |  |  |  |  |  |  |
| 入力供給電圧範囲 | Vcc6の特長 |  | 2.7 |  | 5.5 | V |
| フィードバック電圧、デフォルト | Vfb6の特長 | 外部抵抗器分岐器、R1=R2=100Kの選択。 | 0.99 | 1.0 | 1.01 | V |
| 内部フィードバックの参照 | Vref_exfb | デフォルトは無効にします。 有効登録 0xFD&lt;5&gt;=1. | 0.495 | 0.5 | 0.505 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | Vfb6の特長 | 内部分岐モードを選択した場合: I2C/SPI がプログラムした 0.5V~3.4V がプログラムした。 典型的なのは0.8Vです。 レジスタ 0x1F、ステップ=6.25mV で調整します。 | 0.792 | 0.8 | 0.808 | V |
| 負荷一時的な応答 L=470nH、Cout=44uF。 | Vdrop6の特長 | 0.3A〜3A、1A / uS、Vout=0.8V |  | 20 |  | mV |
| 評価される出力電流 | Imax6の特長 |  | 3 |  |  | A |
| CCMモード(Vin=3.8V、Vout=1.5V)のときの切換えの頻度 | フォス6 | ビン・ヴォート&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| 変換効率(Vin=4.2V、Vout=0.8V) |  | Iout=2.5A Iout=1A Iout=0.25A |  | 65 82 81 |  | % |
| BUCK7:速い負荷一時的な応答のステップ ダウンのコンバーター |  |  |  |  |  |  |
| 入力供給電圧範囲 | パワーコンダクタ |  | 2.7 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | Vfb7の特長 | I2C /SPI がプログラムした 0.5V~3.4V をプログラムしました。 典型的なのは0.8Vです。 調整する 0x20、ステップ=6.25mVを登録します。 | 0.792 | 0.8 | 0.808 | V |
| 負荷一時的な応答 L=470nH、Cout=44uF。 | Vdrop7の特長 | 0.3A〜3A、1A / uS、Vout=0.8V |  | 22 |  | mV |
| 評価される出力電流 | Imax7の特長 |  | 3 |  |  | A |
| CCMモード(Vin=3.8V、Vout=1.5V)のときの切換えの頻度 | フィス7 | ビン・ヴォート&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| 変換効率(Vin=4.2V、Vout=0.8V) |  | Iout=3A Iout=1A Iout=0.25A |  | 65 82 81 |  | % |
| BUCK8:速い負荷一時的な応答のステップ ダウンのコンバーター |  |  |  |  |  |  |
| 入力供給電圧範囲 | パワー8 |  | 2.7 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | Vfb8の特長 | I2C / SPI がプログラムした 0.5V~3.4V をプログラムしました。 典型的なのは0.8Vです。 レジスタ 0x21、ステップ=6.25mV で調整 | 0.792 | 0.8 | 0.808 | V |
| 負荷一時的な応答 L=470nH、Cout=44uF。 | パワード8 | 0.3A〜3A、1A / uS、Vout=0.8V |  | 22 |  | mV |
| 評価される出力電流 | Imax8の特長 |  | 3 |  |  | A |
| CCMモード(Vin=3.8V、Vout=1.5V)のときの切換えの頻度 | フォス8 | ビン・ヴォート&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| 変換効率(Vin=4.2V、Vout=0.8V) |  | Iout=3A Iout=1A Iout=0.25A |  | 65 82 81 |  | % |
| BUCK9:速い負荷一時的な応答のステップ ダウンのコンバーター |  |  |  |  |  |  |
| 入力供給電圧範囲 | パワーコンボ9 |  | 2.7 |  | 5.5 | V |
| フィードバック電圧、デフォルト | Vfb9の特長 | 外部抵抗器分岐器、R1=R2=100Kの選択。 | 0.99 | 1.0 | 1.01 | V |
| 内部フィードバックの参照 | Vref_exfb | デフォルトは無効にします。 有効登録 0xFE&lt;0&gt;=1. | 0.495 | 0.5 | 0.505 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | Vfb9の特長 | 内部分岐モードが選択されている場合: I2C / SPI によって 0.5V~3.4V がプログラムしました。 典型的なのは0.8Vです。 レジスタ 0x22、ステップ=6.25mV で調整して下さい | 0.784 | 0.8 | 0.816 | V |
| 負荷一時的な応答 L=470nH、Cout=44uF。 | ヴドロップ9 | 0.3A〜3A、1A / uS、Vout=0.8V |  | 20 |  | mV |
| 評価される出力電流 | Imax9の特長 |  | 3 |  |  | A |
| CCMモード(Vin=3.8V、Vout=1.5V)のときの切換えの頻度 | フォス9 | ビン・ヴォート&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| 変換効率(Vin=4.2V、Vout=0.8V) |  | Iout=3A Iout=1A Iout=0.25A |  | 65 82 81 |  | % |
| BUCK10:速い負荷一時的な応答のステップ ダウンのコンバーター |  |  |  |  |  |  |
| 入力供給電圧範囲 | Vcc10の特長 |  | 2.7 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | Vfb10の特長 | I2C / SPI がプログラムした 0.5V~3.4V をプログラムしました。 典型的なのは0.8Vです。 レジスタ 0x23、ステップ=6.25mV で調整 | 0.792 | 0.8 | 0.808 | V |
| 負荷一時的な応答 L=470nH、Cout=44uF。 | Vドロップ10 | 0.3A〜3A、0.5A / uS、Vout=0.8V |  | 22 |  | mV |
| 評価される出力電流 | Imax10の特長 |  | 3 |  |  | A |
| CCMモード(Vin=3.8V、Vout=1.5V)のときの切換えの頻度 | フォス10 | ビン・ヴォート&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| 変換効率(Vin=4.2V、Vout=0.8V) |  | Iout=3A Iout=1A Iout=0.25A |  | 65 82 81 |  | % |
| NLDO1 |  |  |  |  |  |  |
| 入力供給電圧範囲 | Vcc13の特長 | VCCA-NLDO1&gt;1.5V | 0.6 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | ヴンルド1 | I2C / SPI がプログラムした 0.5V~3.4V をプログラムしました。 典型的なのは1Vです。 調整して下さい登録0x43のステップ=12.5mVで。 | 0.99 | 1 | 1.01 | V |
| 評価される出力電流 | アクセル1 | Vcc13-Vnldo1&gt;0.2V | 300 |  |  | mA |
| PSRR@ 1キロヘルツ |  | ビンrms=200mV |  | 65 |  | dB |
| PSRR@10KHz |  | ビンrms=200mV |  | 60 |  | dB |
| NLDO2 |  |  |  |  |  |  |
| 入力供給電圧範囲 | Vcc13の特長 | VCCA-NLDO2&gt;1.5V | 0.6 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | ヴンルド2 | I2C SPI による 0.5V~3.4V がプログラムしました。 典型的なのは1.8Vです。 レジスタ 0x44、ステップ=12.5mV で調整 | 0.99 | 1 | 1.01 | V |
| 評価される出力電流 | アクセル2 | Vcc13-Vnldo2&gt;0.2V | 300 |  |  | mA |
| PSRR@ 1キロヘルツ |  | ビンrms=200mV |  | 65 |  | dB |
| PSRR@10KHz |  | ビンrms=200mV |  | 60 |  | dB |
| NLDO3 |  |  |  |  |  |  |
| 入力供給電圧範囲 | Vcc13の特長 | VCCA-NLDO3&gt;1.5V | 0.6 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | ヴンルド3 | I2C /SPI がプログラムした 0.5V~3.4V をプログラムしました。 典型的なのは1Vです。 レジスタ 0x45、ステップ=12.5mV で調整して下さい | 0.99 | 1 | 1.01 | V |
| 評価される出力電流 | アクセル3 | Vcc13-Vnldo3&gt;0.2V | 500 |  |  | mA |
| PSRR@ 1キロヘルツ |  | ビンrms=200mV |  | 65 |  | dB |
| PSRR@10KHz |  | ビンrms=200mV |  | 60 |  | dB |
| NLDO4 |  |  |  |  |  |  |
| 入力供給電圧範囲 | Vcc14の特長 | VCCA-NLDO4&gt;1.5V | 0.6 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | ヴンルド4 | I2C /SPI がプログラムした 0.5V~3.4V をプログラムしました。 典型的なのは1Vです。 レジスタ 0x46、ステップ=12.5mV で調整 | 0.99 | 1 | 1.01 | V |
| 評価される出力電流 | アクセシビリティ | Vcc14-Vnldo4&gt;0.2V | 500 |  |  | mA |
| PSRR@ 1キロヘルツ |  | ビンrms=200mV |  | 65 |  | dB |
| PSRR@10KHz |  | ビンrms=200mV |  | 60 |  | dB |
| NLDO5 |  |  |  |  |  |  |
| 入力供給電圧範囲 | Vcc14の特長 | VCCA-NLDO5&gt;1.5V | 0.6 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | ヴンルド5 | I2C /SPI がプログラムした 0.5V~3.4V をプログラムしました。 典型的なのは3Vです。 レジスタ 0x47、ステップ=12.5mV で調整 | 0.99 | 1 | 1.01 | V |
| 評価される出力電流 | アクセシビリティ | Vcc14-Vnldo5&gt;0.2V | 300 |  |  | mA |
| PSRR@ 1キロヘルツ |  | ビンrms=200mV |  | 65 |  | dB |
| PSRR@10KHz |  | ビンrms=200mV |  | 60 |  | dB |
| PLDO1 |  |  |  |  |  |  |
| 入力供給電圧範囲 | Vcc11の特長 |  | 1.9 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | ヴプルード1 | I2C /SPI がプログラムした 0.5V~3.4V をプログラムしました。 典型的なのは3Vです。 レジスタ0x4E、ステップ=12.5mVで調整して下さい | 0.99 | 1 | 1.01 | V |
| 評価される出力電流 | アクセル1 | Vcc11-Vpldo1&gt;0.2V VCC11≥2.0V | 500 |  |  | mA |
|  |  | Vcc11-Vpldo1&gt;0.1V | 250 |  |  | mA |
| PSRR@ 1キロヘルツ |  | ビンrms=200mV |  | 65 |  | dB |
| PSRR@10KHz |  | ビンrms=200mV |  | 60 |  | dB |
| PLDO2 |  |  |  |  |  |  |
| 入力供給電圧範囲 | Vcc11の特長 |  | 1.9 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | ヴォプド2 | I2C /SPI がプログラムした 0.5V~3.4V をプログラムしました。 典型的なのは2.8Vです。 調節して下さい登録0x4Fのステップ=12.5mVで | 0.99 | 1 | 1.01 | V |
| 評価される出力電流 | アクセル2 | Vcc11-Vpldo2&gt;0.2V、VCC11≥2.0V | 300 |  |  | mA |
|  |  | Vcc11-Vpldo2&gt;0.1V | 150 |  |  | mA |
| PSRR@ 1キロヘルツ |  | ビンrms=200mV |  | 65 |  | dB |
| PSRR@10KHz |  | ビンrms=200mV |  | 60 |  | dB |
| PLDO3 |  |  |  |  |  |  |
| 入力供給電圧範囲 | Vcc11の特長 |  | 1.9 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | ヴプルード3 | I2C /SPI がプログラムした 0.5V~3.4V をプログラムしました。 典型的なのは1.8Vです。 レジスタ0x50、ステップ=12.5mVで調整して下さい | 0.99 | 1 | 1.01 | V |
| 評価される出力電流 | アクセル3 | Vcc11-Vpldo3&gt;0.2V、VCC11≥2.0V | 300 |  |  | mA |
|  |  | Vcc11-Vpldo3&gt;0.1V | 150 |  |  | mA |
| PSRR@ 1キロヘルツ |  | ビンrms=200mV |  | 65 |  | dB |
| PSRR@10KHz |  | ビンrms=200mV |  | 60 |  | dB |
| PLDO4 |  |  |  |  |  |  |
| 入力供給電圧範囲 | Vcc12の特長 |  | 1.9 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | ヴプルード4 | I2C /SPI がプログラムした 0.5V~3.4V をプログラムしました。 典型的なのは1.5Vです。 レジスタ 0x51、ステップ=12.5mV で調整して下さい | 0.99 | 1 | 1.01 | V |
| 評価される出力電流 | アクセシビリティ | Vcc12-Vpldo4&gt;0.2V、Vcc12&gt;2.0 | 500 |  |  | mA |
|  |  | Vcc12-Vpldo4&gt;0.1V | 250 |  |  | mA |
| PSRR@ 1キロヘルツ |  | ビンrms=200mV |  | 65 |  | dB |
| PSRR@10KHz |  | ビンrms=200mV |  | 60 |  | dB |
| PLDO5 |  |  |  |  |  |  |
| 入力供給電圧範囲 | Vcc12の特長 |  | 1.9 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | ヴプルード5 | I2C /SPI がプログラムした 0.5V~3.4V をプログラムしました。 典型的なのは1.8Vです。 調整する 0x52、ステップ=12.5mV | 0.99 | 1 | 1.01 | V |
| 評価される出力電流 | アクセシビリティ | Vcc12-Vpldo5&gt;0.2V VCC12≥2.0V | 300 |  |  | mA |
|  |  | Vcc12-Vpldo5&gt;0.1V | 150 |  |  | mA |
| PSRR@ 1キロヘルツ |  | ビンrms=200mV |  | 65 |  | dB |
| PSRR@10KHz |  | ビンrms=200mV |  | 60 |  | dB |
| VCCIO |  |  |  |  |  |  |
| 入力供給電圧範囲[1] | ヴィクチャ |  | 2.0 |  | 5.5 | V |
| 出力電圧正確さ@すべての負荷@すべての入力電圧範囲 | ヴィクトリア | I2C /SPI がプログラムした 0.5V~3.4V をプログラムしました。 典型的なのは1.8Vです。 レジスタ 0x53、ステップ=12.5mV で調整して下さい | 1.782 | 1.8 | 1.818 | V |
| 評価される出力電流 | アクセル6 | 電圧: VccA-Vccio&gt;0.2V | 300 |  |  | mA |
| PSRR@ 1キロヘルツ |  | ビンrms=200mV |  | 65 |  | dB |
| PSRR@10KHz |  | ビンrms=200mV |  | 60 |  | dB |

## 4.1.1–4.1.2 状態機械および力オン {#411412-state-machine-and-power-on}

ステートマシンは、電源オン/ダウン、リセット、およびスリープ/出口遷移で、オフ、ACTIVE、SLEEP状態を持っています。 3つの電源オン方法: (1) VCCA、VCC1、VCC2 の VB_OK の上の、I2C/SPI にプログラム可能な PWRON の低い for500/20ms を握って下さい。 チャネルは、プリセットシーケンスでデフォルト電圧で開始します。 レールが安定して高い状態に。 T1は外部供給を点検します;3.5ms<T1<100ms is shown, and requirements must be met within100ms. The diagram also shows10ms and≤16ms intervals. (2) With those supplies above VB_OK, VDC high for more than2ms powers on; the same T1 requirement applies. (3) With0x5F<7>=0、OVP/UVLO は電源オン障害後に自動再起動をトリガーします。 起動は正常なシステム電圧が検出された後完了します。

![図4-1 状態/電源オンタイミング](/docs/rockchip-rk806-datasheet/images/figure-4-1.webp)

図4-1 状態/電源オンのタイミング — 英語の原本、Rev1.3、PDF ページの 25 です。

![図4-2 状態/電源オンのタイミング](/docs/rockchip-rk806-datasheet/images/figure-4-2.webp)

図4-2 状態/電源オンのタイミング — 英語の原本、Rev1.3、PDF ページの 25 です。

![図4-3 状態/電源オンのタイミング](/docs/rockchip-rk806-datasheet/images/figure-4-3.webp)

図4-3 状態/電源オンのタイミング — 英語の原本、Rev1.3、PDF ページの 26 です。

## 4.1.3 パワーダウン {#413-power-down}

ONまたはSLEEPの7つのシャットダウン方法:(1)0x76<6>=0およびPWRON低for6/8/10/12s (I2Cプログラム可能な偏差)。 RESETB は、設定されたシーケンスでシャットダウンした後に 1ms のチャネルが低くなります。 図は、EXT_EN の前に 1ms 間隔と 6ms を示しています。 (2)Write0x72<0>=1 と同じシーケンスです。 (3)0x5F<7>=1, VB_UV(typ.2.7V)またはVB_OV(typ.6.0V)を超えるVCCA/VCC1/VCC2は、SYNCを低くし、すぐにオフに切り替えます。 (4)With0x5E<3>=0, 上記VB_LO(typ.3.2V)の1msは、メソッド1シーケンスでシャットダウンします。 (5)PWRCTRLn_FUN=010およびアクティブPWRCTRLn(プログラム可能な極性)、同じシーケンス。 (6)TSD(typ.140°C)上の温度、同じシーケンス。 (7)With0x5F<7> = 0、VB_UV以下またはVB_OVを超える任意の監視された供給は、直ちにオフオフオフ; ソースはメソッド1のシーケンスも言う。両方の記述は保持される。

![図4-4 PWRON 停止タイミング](/docs/rockchip-rk806-datasheet/images/figure-4-4.webp)

図4-4 PWRON 停止タイミング — 英語オリジナル、Rev1.3、PDF ページの 26 です。

## 4.1.4 リセット {#414-reset}

ソースは4つのリセット方法が書かれていますが、5.0x72<7:6>=00はPMICの再起動を意味します。01は、すべてのチャンネルをデフォルトに復元し、リセットを登録することを意味します。 ON/SLEEP: (1)0x76<6>=1 および PWRON Low6/8/10/12s は再起動します。 不具合は I2C/SPI の構成可能です。 波形は1msのチャンネル間隔と244msを示しています。 (2)PWRCTRLn_FUN=011とアクティブPWRCTRLn、PWRCTRLn_POLで設定された極性、同じシーケンスで再起動します。 (3)RESETBの低リスタートを即座に、同じシーケンスにします。 (4)WDTは、0x73<4:3>=11が再起動し、同じシーケンス。 (5)Writing0x72<7:5>=001は、同じシーケンスを再起動します。

![図4-5 PWRON 再起動タイミング](/docs/rockchip-rk806-datasheet/images/figure-4-5.webp)

図4-5 PWRON 再起動タイミング — 英語のオリジナル、Rev1.3、PDF ページの 27 です。

## 4.1.5～4.1.6 電力シーケンスとスリープ {#415416-power-sequences-and-sleep}

下記の電源シーケンステーブルは、RK806-1マスター、RK806-2マスター/スレーブ、RK806-3マスターを区別します。 短押しプレスは20msです。 Note[1][2][3]: OTPは、デフォルト電圧を0.5〜3.4Vと起動順に変更できます。 BUCK1/2/5/6/9はカスタマイズされた価値のための外的なフィードバックの抵抗器を使用できます。 電源オン後、B2-C3セットのシャットダウン注文を登録します。 SLEEP では、PWRCTRLn_FUN=001 を設定し、PWRCTRLn_POL に従って PWRCTRLn を起動します。 睡眠は放散を減らします;0x0D=FF、0x0C=FF and0x61<1>=1は余白の流れをもっと減らします。

### RK806-1(マスター) {#rk806-1master}

| チャンネル | 出力範囲 | 最高の流れ | デフォルトの電圧 | スタートアップシーケンス |
| --- | --- | --- | --- | --- |
| BUCK1 | 0.5V-3.4V | 6.5A | 0.75V | 5 |
| BUCK2 | 0.5V-3.4V | 5A | 0.75V | 3 |
| BUCK3 | 0.5V-3.4V | 5A | 0.75V | 2 |
| BUCK4 | 0.5V-3.4V | 5A | 0.75V | 5 |
| BUCK5 | 0.5V-3.4V | 3A | 0.85V | 2 |
| BUCK6 | X(外部分岐抵抗器)または0.5V-3.4v(内部分岐抵抗器) | 3A | 0.5V | 4 |
| BUCK7 | 0.5V-3.4V | 3A | 2.0V | 1 |
| BUCK8 | 0.5V-3.4V | 3A | 3.3V | 6 |
| BUCK9 | X(外部分岐抵抗器)または0.5V-3.4v(内部分岐抵抗器) | 3A | 0.5V | 6 |
| BUCK10 | 0.5V-3.4V | 3A | 1.8V | 3 |
| NLDO1 | 0.5V-3.4V | 300mA | 0.75V | 2 |
| NLDO2 | 0.5V-3.4V | 300mA | 0.85V | 2 |
| NLDO3 | 0.5V-3.4V | 500mA | 0.75V | 2 |
| NLDO4 | 0.5V-3.4V | 500mA | 0.85V | 2 |
| NLDO5 | 0.5V-3.4V | 300mA | 0.75V | 2 |
| PLDO1 | 0.5V-3.4V | 500mA | 1.8V | 3 |
| PLDO2 | 0.5V-3.4V | 300mA | 1.8V | 3 |
| PLDO3 | 0.5V-3.4V | 300mA | 1.2V | 4 |
| PLDO4 | 0.5V-3.4V | 500mA | 3.3V | 6 |
| PLDO5 | 0.5V-3.4V | 300mA | 3.3V | 6 |
| PLDO6 | 0.5V-3.4V | 300mA | 1.8V | 3 |
| VB_OK | 2.8V-3.6V | x | 2.8V | x |
| RESETB | x | x | x | 11 |

### RK806-2(マスター) {#rk806-2master}

| チャンネル | 出力範囲 | 最高の流れ | デフォルトの電圧 | スタートアップシーケンス |
| --- | --- | --- | --- | --- |
| BUCK1 | 0.5V-3.4V | 6.5A | 0.75V | 7 |
| BUCK2 | 0.5V-3.4V | 5A | 0.75V | 7 |
| BUCK3 | 0.5V-3.4V | 5A | 0.75V | 2 |
| BUCK4 | 0.5V-3.4V | 5A | 0.75V | 7 |
| BUCK5 | 0.5V-3.4V | 3A | 0.75V | 7 |
| BUCK6 | 0.5V-3.4V | 3A | 0.75V | 7 |
| BUCK7 | 0.5V-3.4V | 3A | 2.0V | 1 |
| BUCK8 | 0.5V-3.4V | 3A | 0.75V | 7 |
| BUCK9 | X(外部分岐抵抗器)または0.5V-3.4v(内部分岐抵抗器) | 3A | 0.5V | 4 |
| BUCK10 | 0.5V-3.4V | 3A | 1.10V | 1 |
| NLDO1 | 0.5V-3.4V | 300mA | 0.75V | 2 |
| NLDO2 | 0.5V-3.4V | 300mA | 0.90V | 5 |
| NLDO3 | 0.5V-3.4V | 500mA | 0.75V | 2 |
| NLDO4 | 0.5V-3.4V | 500mA | 0.75V | 2 |
| NLDO5 | 0.5V-3.4V | 300mA | 0.85V | 2 |
| PLDO1 | 0.5V-3.4V | 500mA | 1.80V | 3 |
| PLDO2 | 0.5V-3.4V | 300mA | 1.80V | 3 |
| PLDO3 | 0.5V-3.4V | 300mA | 1.80V | 3 |
| PLDO4 | 0.5V-3.4V | 500mA | 3.30V | 6 |
| PLDO5 | 0.5V-3.4V | 300mA | 3.30V | 6 |
| PLDO6 | 0.5V-3.4V | 300mA | 1.80V | 3 |
| VB_OK | 2.8V-3.6V | x | 2.8V | x |
| RESETB | x | x | x | 20 |

### RK806-2(スレーブ) {#rk806-2slave}

| チャンネル | 出力範囲 | 最高の流れ | デフォルトの電圧 | スタートアップシーケンス |
| --- | --- | --- | --- | --- |
| BUCK1 | 0.5V-3.4V | 6.5A | 0.75V | 9 |
| BUCK2 | 0.5V-3.4V | 5A | 0.75V | 9 |
| BUCK3 | 0.5V-3.4V | 5A | 0.75V | 8 |
| BUCK4 | 0.5V-3.4V | 5A | 3.30V | 6 |
| BUCK5 | 0.5V-3.4V | 3A | 0.75V | 9 |
| BUCK6 | 0.5V-3.4V | 3A | 0.75V | 9 |
| BUCK7 | 0.5V-3.4V | 3A | 1.80V | 3 |
| BUCK8 | 0.5V-3.4V | 3A | 0.75V | 8 |
| BUCK9 | X(外部分岐抵抗器)または0.5V-3.4v(内部分岐抵抗器) | 3A | 0.5V | 6 |
| BUCK10 | 0.5V-3.4V | 3A | 0.85V | 2 |
| NLDO1 | 0.5V-3.4V | 300mA | 0.75V | 2 |
| NLDO2 | 0.5V-3.4V | 300mA | 0.85V | 2 |
| NLDO3 | 0.5V-3.4V | 500mA | 0.85V | 2 |
| NLDO4 | 0.5V-3.4V | 500mA | 0.50V | OFF |
| NLDO5 | 0.5V-3.4V | 300mA | 1.20V | 4 |
| PLDO1 | 0.5V-3.4V | 500mA | 0.50V | OFF |
| PLDO2 | 0.5V-3.4V | 300mA | 1.80V | 3 |
| PLDO3 | 0.5V-3.4V | 300mA | 1.80V | 3 |
| PLDO4 | 0.5V-3.4V | 500mA | 3.30V | 6 |
| PLDO5 | 0.5V-3.4V | 300mA | 2.80V | OFF |
| PLDO6 | 0.5V-3.4V | 300mA | 1.80V | 3 |
| VB_OK | 2.8V-3.6V | x | 2.8V | x |
| RESETB | x | x | x | 20 |

### RK806-3(マスター) {#rk806-3master}

| チャンネル | 出力範囲 | 最高の流れ | デフォルトの電圧 | スタートアップシーケンス |
| --- | --- | --- | --- | --- |
| BUCK1 | X(外部分岐抵抗器)または0.5V-3.4v(内部分岐抵抗器) | 6.5A | X | 40 |
| BUCK2 | X(外部分岐抵抗器)または0.5V-3.4v(内部分岐抵抗器) | 5A | X | 40 |
| BUCK3 | 0.5V-3.4V | 5A | 0.8V | 0 |
| BUCK4 | 0.5V-3.4V | 5A | 0.8V | 5 |
| BUCK5 | 0.5V-3.4V | 3A | 0.8V | 40 |
| BUCK6 | 0.5V-3.4V | 3A | 0.8V | 45 |
| BUCK7 | 0.5V-3.4V | 3A | 2.0V | 5 |
| BUCK8 | 0.5V-3.4V | 3A | 1.0V | 5 |
| BUCK9 | 0.5V-3.4V | 3A | 1.8V | 45 |
| BUCK10 | 0.5V-3.4V | 3A | 1.8V | 10 |
| NLDO1 | 0.5V-3.4V | 300mA | 0.8V | 40 |
| NLDO2 | 0.5V-3.4V | 300mA | 0.8V | 15 |
| NLDO3 | 0.5V-3.4V | 500mA | 0.8V | 25 |
| NLDO4 | 0.5V-3.4V | 500mA | 1.8V | 20 |
| NLDO5 | 0.5V-3.4V | 300mA | 1.8V | 43 |
| PLDO1 | 0.5V-3.4V | 500mA | 1.8V | 30 |
| PLDO2 | 0.5V-3.4V | 300mA | 1.8V | 35 |
| PLDO3 | 0.5V-3.4V | 300mA | 1.8V | 35 |
| PLDO4 | 0.5V-3.4V | 500mA | 1.8V | 43 |
| PLDO5 | 0.5V-3.4V | 300mA | 1.8V | 55 |
| PLDO6 | 0.5V-3.4V | 300mA | 3.3V | 55 |
| VB_OK | 2.8V-3.6V | x | 2.8V | x |
| RESETB | x | x | x | 63 |

## 4.1.7 マスター/スレーブの協同 {#417-masterslave-cooperation}

RK806装置はマスター/スレーブとして協力するかもしれません。 最初に電源オンで、VCCAに縛られたEXT_ENはスレーブを選びます;浮遊するか、または抵抗の脈動低いはマスターを選びます。 SYNC_CLK ピンと SYNC ピンの両方を接続します。 マスターは、SYNC_CLKのスレーブクロックを供給します。 SYNCは、スタートアップ、シャットダウン、リセット、電力移行を同期させます。 PWRONペアとRESETBペアをそれぞれ電源オンと外部ボタンリセットに接続します。 VDC ピンは、スレーブ VDC をマスター EXT_EN に接続するか、または接続することができます。 ホストIOが不十分である場合、INTピンも結合できます。ソフトウェアは、各レジスタセットを読んで、中断されたソースを区別します。

## 4.1.8 I2CおよびSPI {#418-i2c-and-spi}

マスター/スレーブバスアドレスは0x23/0x25(ソースはアドレスを登録する呼び出し)です。 最初に電源を入れた CS は、VCCA に紐づけられた I2C を選択しました。そうしないと SPI です。 VCCIOは1.62Vを上回る必要があり、スタンバイでは無効にしないでください。 SPI は to3-wire をデフォルトで設定します。 use4-wire を使うには、ホスト初期化は E8<2>=1 を設定します。スレーブ SO ピンは E9<5>=1 で構成する必要があります。 CLKが高くなると、CLKが落ちるエッジやラッチでデータを用意します。 最大クロック20MHz。 MISOは、SLEEP3を3線モードのみで提供できます。 PMIC MOSIを介してデータを交換するホストMOSI / MISOに参加してください。 SPI データを送信した後、追加の 2 つのダミー バイトを送信します。 詳細はCRCの波形ルールを別途、ダミーパケット数を指定します。

| 信号 | シンボル | パラメータ | 分 | 典型的な | マックス | ユニット |
| --- | --- | --- | --- | --- | --- | --- |
| CLK | フォーク | クロック周波数 | — | — | 20 | MHz |
| CLK | th_sclk | 時計のハイタイム | 5 | 25 | — | ns |
| CLK | tl_sclk | 時計の低時間 | 5 | 25 | — | ns |
| CS | tsu_cs | CS入力設定 | 10 | — | — | ns |
| CS | thold_cs | CS入力ホールド | 20 | — | — | ns |
| MOSI | tsu_mosi | データ入力設定 | 2 | — | — | ns |
| MOSI | thold_mosi | データ入力ホールド | 2 | — | — | ns |
| MISO | tod_miso | クロックが低いため、出力が有効 | — | 20 | 23 | ns |

## 4.1.9 SPI コマンド形式 {#419-spi-command-format}

CMD、REG_L、REG_H から転送されます。 CMDはR/W\[7](0読み取り、1書き込み)、CRC_EN\[6](1有効、0無効)、Len[3:0]が含まれています。 CRC では、Len=n−1, 最大16 のデータバイト; ホスト/スレーブは、Len+1 の位置でCRCを送信します。 CRC がなければ、Len は無視され、スレーブレジスタは 0–255 以内に増加します。 REG_Lはアドレスbits7:0です;REG_Hはbits15:8ですが、RK806はそれをas0と無視します。 REG_H in3-wire では、ホストスイッチ MO を読み込み、スレーブ SI が SO になるため、両方の側面が入力され、スレーブの力はデータを to0 に受信しました。 CRC の多項式は X8+X4+X+1、初期0x00 です。 初の説明では、CRC計算時にREG_L=REG_H=0が記述されます。その後の定義には、REG_L、REG_H、データが含まれます。 これらのソースステートメントは、黙って再構成されていないまま保持されます。 CRC は、内部計算/輸送のための CRC の後の追加の CRC_CLK_DATA ダミーバイトを必要とします。 これらの 8 ビット後のさらなる認識されていないクロックは、CRC_ERR と RK806 が動作を停止します。 CRC 読み取りには、そのようなダミーバイトを必要としません。CRC を超えるクロックは応答や無効なデータはありません。 Waveforms: 非CRCシングル書き込みは、レンに関係なく、アドレスのafter8クロックを増やします。 単一のCRC書き込みは、Dummy1を追加します。 マルチバイトCRC書き込みは、少なくとも1ダミーパケットfor≤8バイトと2 for>8バイトを送信します。 4線式CRCは、MISOの戻り値とCRCを読みます。 3線式CRC読み取りには、強制0の空のREG_H間隔が空に含まれています。 非CRCは、アドレスを8クロックごとに自動増分します。 これらの詳細なパケットは、creexist を 2 dummy-byte ステートメント in4.1.8 でカウントします。

![SPI 波形: spi コマンド](/docs/rockchip-rk806-datasheet/images/figure-spi-command.webp)

SPI 波形: spi-command — 日本語原本、Rev1.3、PDF ページの 33.

![SPI 波形: spi-write-no-crc](/docs/rockchip-rk806-datasheet/images/figure-spi-write-no-crc.webp)

SPI 波形: spi-write-no-crc — 英語のオリジナル、Rev1.3、PDF のページ 34。

![SPI 波形: spi-write-crc](/docs/rockchip-rk806-datasheet/images/figure-spi-write-crc.webp)

SPI 波形: spi-write-crc — 日本語 オリジナル, Rev1.3, PDF ページ 34.

![SPI 波形: spi-write-multi-crc](/docs/rockchip-rk806-datasheet/images/figure-spi-write-multi-crc.webp)

SPI 波形: spi-write-multi-crc — 英語の原本、Rev1.3、PDF のページ 34。

![SPI 波形: spi-read-four ワイヤー](/docs/rockchip-rk806-datasheet/images/figure-spi-read-four-wire.webp)

SPI波形: spi-read-four-wire — 日本語原本、Rev1.3、PDFページ34。

![SPI 波形: spi-read-three-wire](/docs/rockchip-rk806-datasheet/images/figure-spi-read-three-wire.webp)

SPI波形: spi-read-three-wire — 日本語版, Rev1.3, PDFページ 35.

![SPI 波形: spi-read-no-crc](/docs/rockchip-rk806-datasheet/images/figure-spi-read-no-crc.webp)

SPI波形: spi-read-no-crc — 日本語原本、Rev1.3、PDFページ 35

## 4.2.1 バックコンバーター {#421-buck-converters}

同期バックコンバーター10個まで、最大6.5A、5Aまたは3Aの納入が可能です。 定時オンタイム(COT)制御を強化することで、過渡応答が向上します。 2MHz スイッチングと制御アーキテクチャは、外部インダクタンス/キャパシタンス要件を削減します。 DVSは操作の間に線形、段階的な電圧傾斜路を割り当てます。 保護には、短絡保護が含まれています。 ソース例は、 BUCK1 Vout= で 0.8V ,Vin= ,Vin= 5V 、L=0.22uHのCout=66uFの負荷0.065 - 6.5Aのslew3A/ uS MOSFETトランジションを使用して、上昇荷重ドロップは約38mVです。 建築物と建築物を共有しているほかのバックス。 電気テーブルは別々に0.65 -> 6.5Aと1A/を 指定します uS ;これらは、ArmSoMテスト結果ではなく、異なるソース条件です。 原作の図は、積立条件で上昇/降下方向と効率曲線を維持します。

![図4-6 BUCK1負荷過渡](/docs/rockchip-rk806-datasheet/images/figure-4-6.webp)

図4-6 BUCK1 ロードトランジェント — 英語オリジナル、Rev1.3、PDF のページ 35

![図7-BUCK1負荷過渡](/docs/rockchip-rk806-datasheet/images/figure-4-7.webp)

図7-BUCK1 ロードトランジェント — 英語のオリジナル、Rev1.3、PDF ページの 36.

![図4-8 BUCK1の効率](/docs/rockchip-rk806-datasheet/images/figure-4-8.webp)

図4.4 BUCK1の効率 — 英語の原物、Rev1.3、PDFページ36。

![図4-9 BUCK2の効率](/docs/rockchip-rk806-datasheet/images/figure-4-9.webp)

図4-9 BUCK2の効率 — 英語の原物、Rev1.3、PDFページ36。

![図4-10 BUCK3の効率](/docs/rockchip-rk806-datasheet/images/figure-4-10.webp)

図4-10 BUCK3 の効率 — 英語の原物、Rev1.3、PDF ページの 37.

![図4-11 BUCK4の効率](/docs/rockchip-rk806-datasheet/images/figure-4-11.webp)

図4-11 BUCK4 の効率 — 英語の原物、Rev1.3、PDF ページの 37.

![図4-12 BUCK5の効率](/docs/rockchip-rk806-datasheet/images/figure-4-12.webp)

図4-12 BUCK5 の効率 — 英語の原物、Rev1.3、PDF ページの 37.

![図4-13 BUCK6の効率](/docs/rockchip-rk806-datasheet/images/figure-4-13.webp)

図4-13 BUCK6 の効率 — 英語の原物、Rev1.3、PDF のページ 38。

![図4-14 BUCK7の効率](/docs/rockchip-rk806-datasheet/images/figure-4-14.webp)

図4-14 BUCK7 の効率 — 英語の原物、Rev1.3、PDF のページ 38.

![図4-15 BUCK8の効率](/docs/rockchip-rk806-datasheet/images/figure-4-15.webp)

図4-15 BUCK8 の効率 — 英語の原物、Rev1.3、PDF のページ 38。

![図4-16 BUCK9の効率](/docs/rockchip-rk806-datasheet/images/figure-4-16.webp)

図4-16 BUCK9 の効率 — 英語の原物、Rev1.3、PDF ページの 39.

![図4-17 BUCK10の効率](/docs/rockchip-rk806-datasheet/images/figure-4-17.webp)

図4-17 BUCK10 の効率 — 英語の原物、Rev1.3、PDF ページの 39.

## 4.2.2 LDOs(LDO) {#422-ldos}

効率テスト曲線は、デフォルトバック出力電圧(plots state0.8V)を使用し、PFMモードで5500/4200/3000mV入力を比較します。 RK806は5つのNLDOsを統合します:NLDO3/4までの500mA、NLDO1/2/5まで300mA;6つのPLDOsはPLDO1/4を500mAまで含んでいます。 この段落は、PLDO2/3/VCCIOを300mAでリストしますが、PLDO5を省略します。機能と電気テーブルもPLDO5を300mAで指定します。 LDO チャンネルは、コストを削減するために出力容量1.0uF を使用する場合があります。 異なるモードの出力電圧およびその他のパラメータは、I2C / SPIを介して調整可能です。

## 5.1 集計登録 {#51-register-summary}

| 名前 | オフセット | サイズ | リセット値 | 説明 |
| --- | --- | --- | --- | --- |
| POWER_EN0 | 0x0000 | B | OTP |  |
| POWER_EN1 | 0x0001 | B | OTP |  |
| POWER_EN2 | 0x0002 | B | OTP |  |
| POWER_EN3 | 0x0003 | B | OTP |  |
| POWER_EN4 | 0x0004 | B | OTP |  |
| POWER_EN5 | 0x0005 | B | OTP |  |
| POWER_SLP_EN0 | 0x0006 | B | OTP |  |
| POWER_SLP_EN1 | 0x0007 | B | OTP |  |
| POWER_SLP_EN2 | 0x0008 | B | OTP |  |
| POWER_DISCHRG_EN0 | 0x0009 | B | 0xff |  |
| POWER_DISCHRG_EN1 | 0x000a | B | 普通のxdf |  |
| POWER_DISCHRG_EN2 | 0x000b | B | 0x3f |  |
| BUCK_FB_CONFIG | 0x000c | B | 0x01 |  |
| SLP_LP_CONFIG | 0x000d | B | 0x00 |  |
| POWER_FPWM_EN0 | 0x000e | B | 0x00 |  |
| POWER_FPWM_EN1 | 0x000f | B | 0x00 |  |
| BUCK1_CONFIG | 0x0010 | B | 0x64 |  |
| BUCK2_CONFIG | 0x0011 | B | 0x64 |  |
| BUCK3_CONFIG | 0x0012 | B | 0x64 |  |
| BUCK4_CONFIG | 0x0013 | B | 0x64 |  |
| BUCK5_CONFIG | 0x0014 | B | 0x64 |  |
| BUCK6_CONFIG | 0x0015 | B | 0x64 |  |
| BUCK7_CONFIG | 0x0016 | B | 0x64 |  |
| BUCK8_CONFIG | 0x0017 | B | 0x64 |  |
| BUCK9_CONFIG | 0x0018 | B | 0x64 |  |
| BUCK10_CONFIG | 0x0019 | B | 0x64 |  |
| BUCK1_ON_VSEL | 0x001a | B | OTP |  |
| BUCK2_ON_VSEL | 0x001b | B | OTP |  |
| BUCK3_ON_VSEL | 0x001c | B | OTP |  |
| BUCK4_ON_VSEL | 0x001d | B | OTP |  |
| BUCK5_ON_VSEL | 0x001e | B | OTP |  |
| BUCK6_ON_VSEL | 0x001f | B | OTP |  |
| BUCK7_ON_VSEL | 0x0020 | B | OTP |  |
| BUCK8_ON_VSEL | 0x0021 | B | OTP |  |
| BUCK9_ON_VSEL | 0x0022 | B | OTP |  |
| BUCK10_ON_VSEL | 0x0023 | B | OTP |  |
| BUCK1_SLP_VSEL | 0x0024 | B | OTP |  |
| BUCK2_SLP_VSEL | 0x0025 | B | OTP |  |
| BUCK3_SLP_VSEL | 0x0026 | B | OTP |  |
| BUCK4_SLP_VSEL | 0x0027 | B | OTP |  |
| BUCK5_SLP_VSEL | 0x0028 | B | OTP |  |
| BUCK6_SLP_VSEL | 0x0029 | B | OTP |  |
| BUCK7_SLP_VSEL | 0x002a | B | OTP |  |
| BUCK8_SLP_VSEL | 0x002b | B | OTP |  |
| BUCK9_SLP_VSEL | 0x002c | B | OTP |  |
| BUCK10_SLP_VSEL | 0x002d | B | OTP |  |
| BUCK_DEBUG13 | 0x003c | B | 0x44 |  |
| BUCK_DEBUG14 | 0x003d | B | 0x44 |  |
| BUCK_DEBUG15 | 0x003e | B | 0x44 |  |
| BUCK_DEBUG16 | 0x003f | B | 0x44 |  |
| BUCK_DEBUG17 | 0x0040 | B | 0x44 |  |
| NLDO_IMAX | 0x0042 | B | 0x00 |  |
| NLDO1_ON_VSEL | 0x0043 | B | OTP |  |
| NLDO2_ON_VSEL | 0x0044 | B | OTP |  |
| NLDO3_ON_VSEL | 0x0045 | B | OTP |  |
| NLDO4_ON_VSEL | 0x0046 | B | OTP |  |
| NLDO5_ON_VSEL | 0x0047 | B | OTP |  |
| NLDO1_SLP_VSEL | 0x0048 | B | OTP |  |
| NLDO2_SLP_VSEL | 0x0049 | B | OTP |  |
| NLDO3_SLP_VSEL | 0x004a | B | OTP |  |
| NLDO4_SLP_VSEL | 0x004b | B | OTP |  |
| NLDO5_SLP_VSEL | 0x004c | B | OTP |  |
| PLDO_IMAX | 0x004d | B | 0x00 |  |
| PLDO1_ON_VSEL | 0x004e | B | OTP |  |
| PLDO2_ON_VSEL | 0x004f | B | OTP |  |
| PLDO3_ON_VSEL | 0x0050 | B | OTP |  |
| PLDO4_ON_VSEL | 0x0051 | B | OTP |  |
| PLDO5_ON_VSEL | 0x0052 | B | OTP |  |
| PLDO6_ON_VSEL | 0x0053 | B | OTP |  |
| PLDO1_SLP_VSEL | 0x0054 | B | OTP |  |
| PLDO2_SLP_VSEL | 0x0055 | B | OTP |  |
| PLDO3_SLP_VSEL | 0x0056 | B | OTP |  |
| PLDO4_SLP_VSEL | 0x0057 | B | OTP |  |
| PLDO5_SLP_VSEL | 0x0058 | B | OTP |  |
| PLDO6_SLP_VSEL | 0x0059 | B | OTP |  |
| CHIP_NAME | 0x005a | B | 0x80 |  |
| CHIP_VER | 0x005b | B | 0x62 |  |
| OTP_VER | 0x005c | B | OTP |  |
| SYS_STS | 0x005d | B | 0x00 |  |
| SYS_CFG0 | 0x005e | B | 0x0c |  |
| SYS_CFG1 | 0x005f | B | 0x00 |  |
| SYS_OPTION | 0x0061 | B | 0x00 |  |
| PWRCTRL_CONFIG0 | 0x0062 | B | 0x88 |  |
| PWRCTRL_CONFIG1 | 0x0063 | B | 0x08 |  |
| VSEL_CTR_SEL0 | 0x0064 | B | 0x00 |  |
| VSEL_CTR_SEL1 | 0x0065 | B | 0x00 |  |
| VSEL_CTR_SEL2 | 0x0066 | B | 0x00 |  |
| VSEL_CTR_SEL3 | 0x0067 | B | 0x00 |  |
| VSEL_CTR_SEL4 | 0x0068 | B | 0x00 |  |
| VSEL_CTR_SEL5 | 0x0069 | B | 0x00 |  |
| DVS_CTRL_SEL0 | 0x006a | B | 0x00 |  |
| DVS_CTRL_SEL1 | 0x006b | B | 0x00 |  |
| DVS_CTRL_SEL2 | 0x006c | B | 0x00 |  |
| DVS_CTRL_SEL3 | 0x006d | B | 0x00 |  |
| DVS_CTRL_SEL3 | 0x006e | B | 0x00 |  |
| DVS_START_CTRL | 0x0070 | B | 0x00 |  |
| PWRCTRL_GPIO | 0x0071 | B | 0x00 |  |
| SYS_CFG3 | 0x0072 | B | 0x00 |  |
| WDT_REG | 0x0073 | B | 0x00 |  |
| ON_SOURCE | 0x0074 | B | 0x00 |  |
| OFF_SOURCE | 0x0075 | B | 0x00 |  |
| PWRON_KEY | 0x0076 | B | 0x06 bit7:OTP(オットプ) |  |
| INT_STS0 | 0x0077 | B | 0x00 |  |
| INT_MSK0 | 0x0078 | B | 0x00 |  |
| INT_STS1 | 0x0079 | B | 0x00 |  |
| INT_MSK1 | 0x007a | B | 0x00 |  |
| GPIO_INT_CONFIG | 0x007b | B | 0x02 |  |
| DATA_REG0 | 0x007c | B | 0x00 |  |
| DATA_REG1 | 0x007d | B | 0x00 |  |
| DATA_REG2 | 0x007e | B | 0x00 |  |
| DATA_REG3 | 0x007f | B | 0x00 |  |
| DATA_REG4 | 0x0080 | B | 0x00 |  |
| DATA_REG5 | 0x0081 | B | 0x00 |  |
| DATA_REG6 | 0x0082 | B | 0x00 |  |
| DATA_REG7 | 0x0083 | B | 0x00 |  |
| DATA_REG8 | 0x0084 | B | 0x00 |  |
| DATA_REG9 | 0x0085 | B | 0x00 |  |
| DATA_REG10 | 0x0086 | B | 0x00 |  |
| DATA_REG11 | 0x0087 | B | 0x00 |  |
| DATA_REG12 | 0x0088 | B | 0x00 |  |
| DATA_REG13 | 0x0089 | B | 0x00 |  |
| DATA_REG14 | 0x008a | B | 0x00 |  |
| DATA_REG15 | 0x008b | B | 0x00 |  |
| BUCK_SEQ_REG0 | 0x00B2 | B | 0x00 |  |
| BUCK_SEQ_REG1 | 0x00B3 | B | 0x00 |  |
| BUCK_SEQ_REG2 | 0x00B4 | B | 0x00 |  |
| BUCK_SEQ_REG3 | 0x00B5 | B | 0x00 |  |
| BUCK_SEQ_REG4 | 0x00B6 | B | 0x00 |  |
| BUCK_SEQ_REG5 | 0x00B7 | B | 0x00 |  |
| BUCK_SEQ_REG6 | 0x00B8 | B | 0x00 |  |
| BUCK_SEQ_REG7 | 0x00B9 | B | 0x00 |  |
| BUCK_SEQ_REG8 | 普通 0x00BA | B | 0x00 |  |
| BUCK_SEQ_REG9 | 普通 0x00BB | B | 0x00 |  |
| BUCK_SEQ_REG10 | 日报社(9月30日) | B | 0x00 |  |
| BUCK_SEQ_REG11 | 本体サイズ:0x00BD | B | 0x00 |  |
| BUCK_SEQ_REG12 | 普通 0x00BE | B | 0x00 |  |
| BUCK_SEQ_REG13 | 普通 1x00BF | B | 0x00 |  |
| BUCK_SEQ_REG14 | 0x00C0 | B | 0x00 |  |
| BUCK_SEQ_REG15 | 0x00C1 | B | 0x00 |  |
| BUCK_SEQ_REG16 | 0x00C2 | B | 0x00 |  |
| BUCK_SEQ_REG17 | 0x00C3 | B | 0x00 |  |
| BACKUP_REG7 | 普通 3x00DC | B | 0x00 |  |
| BACKUP_REG6 | 0x00E6 | B | 0x00 |  |
| BACKUP_REG5 | 0x00E7 | B | 0x00 |  |
| BACKUP_REG1 | 0x00E8 | B | 0x00 |  |
| BACKUP_REG2 | 0x00E9 | B | 0x00 |  |
| BACKUP_REG3 | 普通 0x00EA | B | 0x00 |  |
| BACKUP_REG4 | 普通 0x00EB | B | 0x00 |  |
| BUCK_RSERVE_REG3 | 普通 0x00FD | B | 0x00 |  |
| BUCK_RSERVE_REG4 | 普通 0x00FE | B | 0x00 |  |

## 5.2 説明を登録する {#52-register-descriptions}

以下は、全476ビットフィールド行、属性、値のリセットを再現します。 ソースの整合性は保持されます:いくつかの説明は、別のバック/ LDOを参照してください。一部のフィールドのスペルは異なります。 BUCK9現在のリミットのコーディングのrepes010; BUCK10レートのコーディングは、低ビットと高ビットの記述と異なる。 元のregister0xEA omits bit2、視覚的に確認済み。定義は発明されていません。 RW/R/W1C と識別子は、リテラルのままです。この PDF に付加的なテーブルではなく、ソースコードはソースのクロスリファレンスです。

### 0x00 — POWER_EN0 {#0x00--power_en0}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK4_EN_MASK BUCK4_EN_MASK:対応するBUCK4_ENビットを変更したい場合は、BUCK4_EN_MASKビットをクリアする必要がありますBUCK4_ENビットが書かれているとき。 |
| 6 | RW | 0x0 | BUCK3_EN_MASK BUCK3_EN_MASK:対応するBUCK3_ENビットを変更したい場合は、BUCK3_EN_MASKビットをクリアする必要がありますBUCK3_ENビットが書かれているとき。 |
| 5 | RW | 0x0 | BUCK2_EN_MASK BUCK2_EN_MASK:対応するBUCK2_ENビットを変更したい場合は、BUCK2_EN_MASKビットをクリアする必要がありますBUCK2_ENビットが書かれているとき。 |
| 4 | RW | 0x0 | BUCK1_EN_MASK BUCK1_EN_MASK:対応するBUCK1_ENビットを変更したい場合は、BUCK1_EN_MASKビットをクリアする必要がありますBUCK1_ENビットが書かれているとき。 |
| 3 | RW | OTP | BUCK4_EN BUCK4_EN:BUCK4は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |
| 2 | RW | OTP | BUCK3_EN BUCK3_EN:BUCK3は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |
| 1 | RW | OTP | BUCK2_EN BUCK2_EN:BUCK2は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |
| 0 | RW | OTP | BUCK1_EN BUCK1_EN:BUCK1は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |

### 0x01 — POWER_EN1 {#0x01--power_en1}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK8_EN_MASK BUCK8_EN_MASK:対応するBUCK8_ENビットを変更したい場合は、BUCK8_EN_MASKビットをクリアする必要がありますBUCK8_ENビットが書かれているとき。 |
| 6 | RW | 0x0 | BUCK7_EN_MASK BUCK7_EN_MASK:対応するBUCK7_ENビットを変更したい場合は、BUCK7_EN_MASKビットをクリアする必要がありますBUCK7_ENビットが書かれているとき。 |
| 5 | RW | 0x0 | BUCK6_EN_MASK BUCK6_EN_MASK:対応するBUCK6_ENビットを変更したい場合は、BUCK6_EN_MASKビットをクリアする必要がありますBUCK6_ENビットが書かれているとき。 |
| 4 | RW | 0x0 | BUCK5_EN_MASK BUCK5_EN_MASK:対応するBUCK5_ENビットを変更したい場合は、BUCK5_EN_MASKビットをクリアする必要がありますBUCK5_ENビットが書かれているとき。 |
| 3 | RW | OTP | BUCK8_EN BUCK8_EN:BUCK8は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |
| 2 | RW | OTP | BUCK7_EN BUCK7_EN:BUCK7は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |
| 1 | RW | OTP | BUCK6_EN BUCK6_EN:BUCK6は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |
| 0 | RW | OTP | BUCK5_EN BUCK5_EN:BUCK5は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |

### 0x02 — POWER_EN2 {#0x02--power_en2}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:リザーブ |
| 5 | RW | 0x0 | BUCK10_EN_MASK BUCK10_EN_MASK:対応するBUCK10_ENビットを変更したい場合は、BUCK10_EN_MASKビットをクリアする必要がありますBUCK10_ENビットが書かれているとき。 |
| 4 | RW | 0x0 | BUCK9_EN_MASK BUCK9_EN_MASK:対応するBUCK9_ENビットを変更したい場合は、BUCK9_EN_MASKビットをクリアする必要がありますBUCK9_ENビットが書かれているとき。 |
| 3:2 | RW | 0x0 | RESV RESV:リザーブ |
| 1 | RW | OTP | BUCK10_EN BUCK10_EN:BUCK10は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |
| 0 | RW | OTP | BUCK9_EN BUCK9_EN:BUCK9は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |

### 0x03 — POWER_EN3 {#0x03--power_en3}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | NLDO4_EN_MASK NLDO4_EN_MASK:対応するNLDO4_ENビットを変更したい場合は、NLDO4_EN_MASKビットをクリアする必要がありますNLDO4_ENビットが書かれているとき。 |
| 6 | RW | 0x0 | NLDO3_EN_MASK NLDO3_EN_MASK:対応するNLDO3_ENビットを変更したい場合は、NLDO3_EN_MASKビットをクリアする必要がありますNLDO3_ENビットが書かれているとき。 |
| 5 | RW | 0x0 | NLDO2_EN_MASK NLDO2_EN_MASK:対応するNLDO2_ENビットを変更したい場合は、NLDO2_EN_MASKビットをクリアする必要がありますNLDO2_ENビットが書かれているとき。 |
| 4 | RW | 0x0 | NLDO1_EN_MASK NLDO1_EN_MASK:対応するNLDO1_ENビットを変更したい場合は、NLDO1_EN_MASKビットをクリアする必要がありますNLDO1_ENビットが書かれているとき。 |
| 3 | RW | OTP | NLDO4_EN NLDO4_EN:NLDO4は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |
| 2 | RW | OTP | NLDO3_EN NLDO3_EN:NLDO3は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |
| 1 | RW | OTP | NLDO2_EN NLDO2_EN:NLDO2は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |
| 0 | RW | OTP | NLDO1_EN NLDO1_EN:NLDO1は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |

### 0x04 — POWER_EN4 {#0x04--power_en4}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | PLDO3_EN_MASK PLDO3_EN_MASK:対応するPLDO3_ENビットを変更したい場合は、PLDO3_EN_MASKビットをクリアする必要がありますPLDO3_ENビットが書かれているとき。 |
| 6 | RW | 0x0 | PLDO2_EN_MASK PLDO2_EN_MASK:対応するPLDO2_ENビットを変更したい場合は、PLDO2_EN_MASKビットをクリアする必要がありますPLDO2_ENビットが書かれているとき。 |
| 5 | RW | 0x0 | PLDO1_EN_MASK PLDO1_EN_MASK:対応するPLDO1_ENビットを変更したい場合は、PLDO1_EN_MASKビットをクリアする必要がありますPLDO1_ENビットが書かれているとき。 |
| 4 | RW | 0x0 | PLDO6_EN_MASK PLDO6_EN_MASK:対応するPLDO6_ENビットを変更したい場合は、PLDO6_EN_MASKビットをクリアする必要がありますPLDO6_ENビットが書かれているとき。 |
| 3 | RW | OTP | PLDO3_EN PLDO3_EN:PLDO3は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |
| 2 | RW | OTP | PLDO2_EN PLDO2_EN:PLDO2は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |
| 1 | RW | OTP | PLDO1_EN PLDO1_EN:PLDO1は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |
| 0 | RW | OTP | PLDO6_EN PLDO6_EN:PLDO6は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |

### 0x05 — POWER_EN5 {#0x05--power_en5}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | RESV RESV:リザーブ |
| 6 | RW | 0x0 | NLDO5_EN_MASK NLDO5_EN_MASK:対応するNLDO5_ENビットを変更したい場合は、NLDO5_EN_MASKビットをクリアする必要がありますNLDO5_ENビットが書かれているとき。 |
| 5 | RW | 0x0 | PLDO5_EN_MASK PLDO5_EN_MASK:対応するPLDO5_ENビットを変更したい場合は、PLDO5_EN_MASKビットをクリアする必要がありますPLDO5_ENビットが書かれているとき。 |
| 4 | RW | 0x0 | PLDO4_EN_MASK PLDO4_EN_MASK:対応するPLDO4_ENビットを変更したい場合は、PLDO4_EN_MASKビットをクリアする必要がありますPLDO4_ENビットが書かれているとき。 |
| 3 | RW | 0x0 | RESV RESV:リザーブ |
| 2 | RW | OTP | NLDO5_EN NLDO5_EN:NLDO5は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |
| 1 | RW | OTP | PLDO5_EN PLDO5_EN:PLDO5は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |
| 0 | RW | OTP | PLDO4_EN PLDO4_EN:PLDO4は、アクティブモードで有効にします。1、0を有効にすると、デフォルト値がOTPによって設定されます |

### 0x06 — POWER_SLP_EN0 {#0x06--power_slp_en0}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | OTP | BUCK8_SLP_EN BUCK8_SLP_EN: BUCK8はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 6 | RW | OTP | BUCK7_SLP_EN BUCK7_SLP_EN: BUCK7はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 5 | RW | OTP | BUCK6_SLP_EN BUCK6_SLP_EN: BUCK6はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 4 | RW | OTP | BUCK5_SLP_EN BUCK5_SLP_EN: BUCK5はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 3 | RW | OTP | BUCK4_SLP_EN BUCK4_SLP_EN: BUCK4はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 2 | RW | OTP | BUCK3_SLP_EN BUCK3_SLP_EN: BUCK3はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 1 | RW | OTP | BUCK2_SLP_EN BUCK2_SLP_EN: BUCK2はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 0 | RW | OTP | BUCK1_SLP_EN BUCK1_SLP_EN: BUCK1はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |

### 0x07 — POWER_SLP_EN1 {#0x07--power_slp_en1}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | OTP | BUCK10_SLP_EN BUCK10_SLP_EN: BUCK10はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 6 | RW | OTP | BUCK9_SLP_EN BUCK9_SLP_EN: BUCK9はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 5 | RW | OTP | RESV RESV:リザーブ |
| 4 | RW | OTP | NLDO5_SLP_EN NLDO5_SLP_EN: NLDO5はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 3 | RW | OTP | NLDO4_SLP_EN NLDO4_SLP_EN: NLDO4はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 2 | RW | OTP | NLDO3_SLP_EN NLDO3_SLP_EN: NLDO3はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 1 | RW | OTP | NLDO2_SLP_EN NLDO2_SLP_EN: NLDO2はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 0 | RW | OTP | NLDO1_SLP_EN NLDO1_SLP_EN: NLDO1はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |

### 0x08 — POWER_SLP_EN2 {#0x08--power_slp_en2}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:リザーブ |
| 5 | RW | OTP | PLDO5_SLP_EN PLDO5_SLP_EN: PLDO5はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 4 | RW | OTP | PLDO4_SLP_EN PLDO4_SLP_EN: PLDO4はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 3 | RW | OTP | PLDO3_SLP_EN PLDO3_SLP_EN: PLDO3はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 2 | RW | OTP | PLDO2_SLP_EN PLDO2_SLP_EN: PLDO2はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 1 | RW | OTP | PLDO1_SLP_EN PLDO1_SLP_EN: PLDO1はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |
| 0 | RW | OTP | PLDO6_SLP_EN PLDO6_SLP_EN: PLDO6はSLEEPモード1で有効にします、0を有効にして下さい、デフォルト値を無効にして下さいotpによって置かれます |

### 0x09 — POWER_DISCHRG_EN0 {#0x09--power_dischrg_en0}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x1 | BUCK8_DISCHG_EN BUCK8_DISCHG_EN: チャネルが0を離れたとき、BUCK8の排出は有効にします: 無効にして下さい1:enable |
| 6 | RW | 0x1 | BUCK7_DISCHG_EN BUCK7_DISCHG_EN: チャネルが0を離れたとき、BUCK7の排出は有効にします: 無効にして下さい1:enable |
| 5 | RW | 0x1 | BUCK6_DISCHG_EN BUCK6_DISCHG_EN: チャネルが0を離れたとき、BUCK6の排出は有効にします: 無効にして下さい1:enable |
| 4 | RW | 0x1 | BUCK5_DISCHG_EN BUCK5_DISCHG_EN: チャネルが0を離れたとき、BUCK5の排出は有効にします: 無効にして下さい1:enable |
| 3 | RW | 0x1 | BUCK4_DISCHG_EN BUCK4_DISCHG_EN: チャネルが0を離れたとき、BUCK4の排出は有効にします: 無効にして下さい1:enable |
| 2 | RW | 0x1 | BUCK3_DISCHG_EN BUCK3_DISCHG_EN: チャネルが0を離れたとき、BUCK3の排出は有効にします: 無効にして下さい1:enable |
| 1 | RW | 0x1 | BUCK2_DISCHG_EN BUCK2_DISCHG_EN: チャネルが0を離れたとき、BUCK2の排出は有効にします: 無効にして下さい1:enable |
| 0 | RW | 0x1 | BUCK1_DISCHG_EN BUCK1_DISCHG_EN: チャネルが0を離れたとき、BUCK1の排出は有効にします: 無効にして下さい1:enable |

### 0x0A — POWER_DISCHRG_EN1 {#0x0a--power_dischrg_en1}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x1 | BUCK10_DISCHG_EN BUCK10_DISCHG_EN: チャネルが0を離れたとき、BUCK10の排出は有効にします: 無効にして下さい1:enable |
| 6 | RW | 0x1 | BUCK9_DISCHG_EN BUCK9_DISCHG_EN: チャネルが0を離れたとき、BUCK9の排出は有効にします: 無効にして下さい1:enable |
| 5 | RW | 0x0 | RESV RESV:リザーブ |
| 4 | RW | 0x1 | NLDO5_DISCHG_EN NLDO5_DISCHG_EN: チャネルが0を離れたとき、NLDO5の排出は有効にします: 無効にして下さい1:enable |
| 3 | RW | 0x1 | NLDO4_DISCHG_EN NLDO4_DISCHG_EN: チャネルが0を離れたとき、NLDO4の排出は有効にします: 無効にして下さい1:enable |
| 2 | RW | 0x1 | NLDO3_DISCHG_EN NLDO3_DISCHG_EN: チャネルが0を離れたとき、NLDO3の排出は有効にします: 無効にして下さい1:enable |
| 1 | RW | 0x1 | NLDO2_DISCHG_EN NLDO2_DISCHG_EN: チャネルが0を離れたとき、NLDO2の排出は有効にします: 無効にして下さい1:enable |
| 0 | RW | 0x1 | NLDO1_DISCHG_EN NLDO1_DISCHG_EN: チャネルが0を離れたとき、NLDO1の排出は有効にします: 無効にして下さい1:enable |

### 0x0B — POWER_DISCHRG_EN2 {#0x0b--power_dischrg_en2}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:リザーブ |
| 5 | RW | 0x1 | PLDO6_DISCHG_EN PLDO6_DISCHG_EN: チャネルが0を離れたとき、PLDO6の排出は有効にします: 無効にして下さい1:enable |
| 4 | RW | 0x1 | PLDO5_DISCHG_EN PLDO5_DISCHG_EN: チャネルが0を離れたとき、PLDO5の排出は有効にします: 無効にして下さい1:enable |
| 3 | RW | 0x1 | PLDO4_DISCHG_EN PLDO4_DISCHG_EN: チャネルが0を離れたとき、PLDO4の排出は有効にします: 無効にして下さい1:enable |
| 2 | RW | 0x1 | PLDO3_DISCHG_EN PLDO3_DISCHG_EN: チャネルが0を離れたとき、PLDO3の排出は有効にします: 無効にして下さい1:enable |
| 1 | RW | 0x1 | PLDO2_DISCHG_EN PLDO2_DISCHG_EN: チャネルが0を離れたとき、PLDO2の排出は有効にします: 無効にして下さい1:enable |
| 0 | RW | 0x1 | PLDO1_DISCHG_EN PLDO1_DISCHG_EN: チャネルが0を離れたとき、PLDO1の排出は有効にします: 無効にして下さい1:enable |

### 0x0C — BUCK_FB_CONFIG {#0x0c--buck_fb_config}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK10_LP_EN BUCK10_LP_EN:低電力機能により、BUCK10 0のビットが有効:1:有効 |
| 6 | RW | 0x0 | BUCK9_LP_EN BUCK9_LP_EN:低電力機能により、BUCK9 0のビットが有効:1:有効 |
| 5 | RW | 0x0 | RESV RESV:リザーブ |
| 4 | RW | 0x0 | PLDO_SLP_LP_EN PLDO_SLP_LP_EN:低電力機能でPLDO 0のビットを有効にします:無効にします 1:enable |
| 3 | RW | 0x0 | NLDO_SLP_LP_EN NLDO_SLP_LP_EN:低電力機能によりNLDO 0のビットを有効にします:無効1:有効 |
| 2 | RW | 0x0 | BK_LDO3V_LPEN BUCK3_LP_EN:低電力機能により3VLDOのビットを有効にします 0:無効1:有効 |
| 1 | RW | 0x0 | BK_LDO3V_BPEN BK_LDO3V_BPEN:3V LDOはVDDに無効化し、ビット0を有効にします:無効1:有効 |
| 0 | RW | 0X1 | BK_LDO3V_EN BK_LDO3V_EN:BK_LDO3Vのビットを有効にして下さい 0:無効1:有効 |

### 0x0D — SLP_LP_CONFIG {#0x0d--slp_lp_config}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK8_LP_EN BUCK8_LP_EN:低電力機能により、BUCK8 0のビットが有効:1:有効 |
| 6 | RW | 0x0 | BUCK7_LP_EN BUCK7_LP_EN:低電力機能により、BUCK7 0のビットが有効:1:有効 |
| 5 | RW | 0x0 | BUCK6_LP_EN BUCK6_LP_EN:低電力機能により、BUCK6 0のビットが有効:1:有効 |
| 4 | RW | 0x0 | BUCK5_LP_EN BUCK5_LP_EN:低電力機能により、BUCK5 0のビットが有効:1:有効 |
| 3 | RW | 0x0 | BUCK4_LP_EN BUCK4_LP_EN:低電力機能により、BUCK4 0のビットが有効:1:有効 |
| 2 | RW | 0x0 | BUCK3_LP_EN BUCK3_LP_EN:低電力機能により、BUCK3 0のビットが有効:1:有効 |
| 1 | RW | 0x0 | BUCK2_LP_EN BUCK2_LP_EN:低電力機能により、BUCK2 0のビットが有効:1:有効 |
| 0 | RW | 0X1 | BUCK1_LP_EN BUCK1_LP_EN:低電力機能により、BUCK1 0のビットが有効:1:有効 |

### 0x0E — POWER_FPWM_EN0 {#0x0e--power_fpwm_en0}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK8_ON_FPWM BUCK8_ON_FPWM:BUCK8 強制PWMモードの選択1、活動的なモードで強制されたPWMモード;0、PWM/PFM自動変更モード |
| 6 | RW | 0x0 | BUCK7_ON_FPWM BUCK7_ON_FPWM:BUCK7 強制PWMモードの選択1、活動的なモードで強制されたPWMモード;0、PWM/PFM自動変更モード |
| 5 | RW | 0x0 | BUCK6_ON_FPWM BUCK6_ON_FPWM:BUCK6 強制PWMモードの選択1、活動的なモードで強制されたPWMモード;0、PWM/PFM自動変更モード |
| 4 | RW | 0x0 | BUCK5_ON_FPWM BUCK5_ON_FPWM:BUCK5 強制PWMモードの選択1、活動的なモードで強制されたPWMモード;0、PWM/PFM自動変更モード |
| 3 | RW | 0x0 | BUCK4_ON_FPWM BUCK4_ON_FPWM:BUCK4 強制PWMモードの選択1、活動的なモードで強制されたPWMモード;0、PWM/PFM自動変更モード |
| 2 | RW | 0x0 | BUCK3_ON_FPWM BUCK3_ON_FPWM:BUCK3 強制PWMモードの選択1、活動的なモードで強制されたPWMモード;0、PWM/PFM自動変更モード |
| 1 | RW | 0x0 | BUCK2_ON_FPWM BUCK2_ON_FPWM:BUCK2 強制PWMモードの選択1、活動的なモードで強制されたPWMモード;0、PWM/PFM自動変更モード |
| 0 | RW | 0X1 | BUCK1_ON_FPWM BUCK1_ON_FPWM:BUCK1 強制PWMモードの選択1、活動的なモードで強制されたPWMモード;0、PWM/PFM自動変更モード |

### 0x0F — POWER_FPWM_EN1 {#0x0f--power_fpwm_en1}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:2 | RW | 0x0 | RESV RESV:リザーブ |
| 1 | RW | 0x0 | BUCK10_ON_FPWM BUCK10_ON_FPWM:BUCK10 強制PWMモードの選択1、活動的なモードで強制されたPWMモード;0、PWM/PFM自動変更モード |
| 0 | RW | 0X1 | BUCK9_ON_FPWM BUCK9_ON_FPWM:BUCK9 強制PWMモードの選択1、活動的なモードで強制されたPWMモード;0、PWM/PFM自動変更モード |

### 0x10 — BUCK1_CONFIG {#0x10--buck1_config}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK1_RATE BUCK1_RATE: 電圧変化率の後の DVS(2M の clack)、3BIT、BIT&lt;2&gt; EB の登録 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK1_ILPK BUCK1_ILPK:BUCK1ピーク電流制限の選択、BUCK1_ ILVLとのMUSTの連結調整(同じコードを書きます) 000:6.4A 001:7.0A 010:7.6A 011:8.3A 100:9A 101:9.8A 110:10.7A 111:11.6A |
| 2:0 | RW | 0x4 | BUCK1_ILVL BUCK1_ILVL:BUCK1の谷の現在の限界は、BUCK1_ ILPK (同じコードを書きます)との連結の調節を選抜します 000:5.0A 001:5.4A 010:5.9A 011:6.4A 100:7A 101:7.6A 110:8.3A 111:9.0A |

### 0x11 — BUCK2_CONFIG {#0x11--buck2_config}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK2_RATE BUCK2_RATE: 電圧変化率の後の DVS(2M の clack)、3BIT、BIT&lt;2&gt; EB の登録 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK2_ILPK BUCK2_ILPK:BUCK1ピーク電流制限の選択、BUCK2_ILVL(同じコードを書き換える)とのMUSTの連結調整 000:4.8A 001:5.3A 010:5.8A 011:6.4A 100:7A 101:7.7A 110:8.5A 111:9.3A |
| 2:0 | RW | 0x4 | BUCK2_ILVL BUCK2_ILVL:BUCK2の谷の現在の限界は、BUCK2_ILPK (同じコードを書きます)との連結の調節を選抜します 000:3.4A 001:3.8A 010:4.1A 011:4.5A 100:5A 101:5.5A 110:6.1A 111:6.7A |

### 0x12 — BUCK3_CONFIG {#0x12--buck3_config}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK3_RATE BUCK3_RATE: 電圧変化率の後の DVS(2M の clack)、3BIT、BIT&lt;2&gt; EB の登録 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK3_ILPK BUCK3_ILPK:BUCK3ピーク電流制限の選択、BUCK3_ILVL(同じコードを書き換える)とのMUSTの連結調整 000:4.8A 001:5.3A 010:5.8A 011:6.4A 100:7A 101:7.7A 110:8.5A 111:9.3A |
| 2:0 | RW | 0x4 | BUCK3_ILVL BUCK3_ILVL:BUCK3の谷の現在の限界は、BUCK3_ILPK (同じコードを書きます)との連結の調節を選抜します 000:3.4A 001:3.8A 010:4.1A 011:4.6A 100:5A 101:5.5A 110:6.1A 111:6.7A |

### 0x13 — BUCK4_CONFIG {#0x13--buck4_config}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK4_RATE BUCK4_RATE: 電圧変化率の後の DVS(2M の clack)、3BIT、BIT&lt;2&gt; EB の登録 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK4_ILPK BUCK4_ILPK:BUCK4ピーク電流制限の選択、BUCK4_ILVL(同じコードを書き換える)とのMUSTの連結調整 000:4.8A 001:5.3A 010:5.8A 011:6.4A 100:7A 101:7.7A 110:8.5A 111:9.3A |
| 2:0 | RW | 0x4 | BUCK4_ILVL BUCK4_ILVL:BUCK4の谷の現在の限界は、BUCK4_ILPK (同じコードを書きます)との連結の調節を選抜します 000:3.4A 001:3.8A 010:4.1A 011:4.5A 100:5A 101:5.5A 110:6.1A 111:6.7A |

### 0x14 — BUCK5_CONFIG {#0x14--buck5_config}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK5_RATE BUCK5_RATE: 電圧変化率の後の DVS(2M の clack)、3BIT、BIT&lt;2&gt; EB の登録 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK5_ILPK BUCK5_ILPK:BUCK5ピーク電流制限の選択、BUCK5_ILVL(同じコードを書き換える)とのMUSTの連結調整 000:2.7A 001:3A 010:3.3A 011:3.6A 100:4A 101:4.4A 110:4.8A 111:5.3A |
| 2:0 | RW | 0x4 | BUCK5_ILVL BUCK5_ILVL:BUCK5の谷の現在の限界は、BUCK5_ILPK (同じコードを書きます)との連結の調節を選抜します 000:2.2A 001:2.4A 010:2.6A 011:2.9A 100:3.2A 101:3.5A 110:3.9A 111:4.3A |

### 0x15 — BUCK6_CONFIG {#0x15--buck6_config}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK6_RATE BUCK6_RATE: 電圧変化率の後の DVS(2M の clack)、3BIT、BIT&lt;2&gt; EB の登録 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK6_ILPK BUCK6_ILPK:BUCK6ピーク電流制限の選択、BUCK6_ILVL(同じコードを書き換える)とのMUSTの連結調整 000:2.7A 001:3A 010:3.3A 011:3.6A 100:4A 101:4.4A 110:4.8A 111:5.3A |
| 2:0 | RW | 0x4 | BUCK6_ILVL BUCK6_ILVL:BUCK6の谷の現在の限界は、BUCK6_ILPK (同じコードを書きます)との連結の調節を選抜します 000:2.2A 001:2.4A 010:2.6A 011:2.9A 100:3.2A 101:3.5A 110:3.9A 111:4.3A |

### 0x16 — BUCK7_CONFIG {#0x16--buck7_config}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK7_RATE BUCK7_RATE: 電圧変化率の後の DVS(2M の clack)、3BIT、BIT&lt;2&gt; EB の登録 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK7_ILPK BUCK7_ILPK:BUCK7ピーク電流制限の選択、BUCK1_ILVL(同じコードを書き換える)とのMUSTの連結調整 000:2.7A 001:3A 010:3.3A 011:3.6A 100:4A 101:4.4A 110:4.8A 111:5.3A |
| 2:0 | RW | 0x4 | BUCK7_ILVL BUCK7_ILVL:BUCK7の谷の現在の限界は、BUCK7_ILPK (同じコードを書きます)との連結の調節を選抜します 000:2.2A 001:2.4A 010:2.6A 011:2.9A 100:3.2A 101:3.5A 110:3.9A 111:4.3A |

### 0x17 — BUCK8_CONFIG {#0x17--buck8_config}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK8_RATE BUCK8_RATE: 電圧変化率の後の DVS(2M の clack)、3BIT、BIT&lt;2&gt; EB の登録 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK8_ILPK BUCK8_ILPK:BUCK8ピーク電流制限の選択、BUCK8_ILVL(同じコードを書き換える)とのMUSTの連結調整 000:2.7A 001:3A 010:3.3A 011:3.6A 100:4A 101:4.4A 110:4.8A 111:5.3A |
| 2:0 | RW | 0x4 | BUCK8_ILVL BUCK8_ILVL:BUCK8の谷の現在の限界は、BUCK8_ILPK (同じコードを書きます)との連結の調節を選抜します 000:2.2A 001:2.4A 010:2.6A 011:2.9A 100:3.2A 101:3.5A 110:3.9A 111:4.3A |

### 0x18 — BUCK9_CONFIG {#0x18--buck9_config}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK9_RATE BUCK9_RATE: 電圧変化率の後の DVS(2M の clack)、3BIT、BIT&lt;2&gt; EA の登録 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK9_ILPK BUCK9_ILPK:BUCK9ピーク電流制限の選択、BUCK9_ILVL(同じコードを書き換える)とのMUSTの連結調整 000:2.7A 010:3A 010:3.3A 011:3.6A 100:4A 101:4.4A 110:4.8A 111:5.3A |
| 2:0 | RW | 0x4 | BUCK9_ILVL BUCK9_ILVL:BUCK9の谷の現在の限界は、BUCK9_ILPK (同じコードを書きます)との連結の調節を選抜します 000:2.2A 001:2.4A 010:2.6A 011:2.9A 100:3.2A 101:3.5A 110:3.9A 111:4.3A |

### 0x19 — BUCK10_CONFIG {#0x19--buck10_config}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK10_RATE BUCK10_RATE: 電圧変化率の後の DVS(2M の clack)、3BIT、BIT&lt;2&gt; EA の登録 000: 4lsb/1clk;001: 2lsb/4clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK10_ILPK BUCK10_ILPK:BUCK10ピーク電流制限の選択、BUCK10_ILVL(同じコードを書き換える)とのMUSTの連結調整 000:2.7A 001:3A 010:3.3A 011:3.6A 100:4A 101:4.4A 110:4.8A 111:5.3A |
| 2:0 | RW | 0x4 | BUCK10_ILVL BUCK10_ILVL:BUCK10の谷の現在の限界は、BUCK10_ILPK (同じコードを書きます)との連結の調節を選抜します 000:2.2A 001:2.4A 010:2.6A 011:2.9A 100:3.2A 101:3.5A 110:3.9A 111:4.3A |

### 0x1A — BUCK1_ON_VSEL {#0x1a--buck1_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK1_ON_VSEL BUCK1_ON_VSEL:BUCK1のアクティブ モード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x1B — BUCK2_ON_VSEL {#0x1b--buck2_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK2_ON_VSEL BUCK2_ON_VSEL:BUCK2のアクティブ モード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x1C — BUCK3_ON_VSEL {#0x1c--buck3_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK3_ON_VSEL BUCK3_ON_VSEL:BUCK3のアクティブ モード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x1D — BUCK4_ON_VSEL {#0x1d--buck4_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK4_ON_VSEL BUCK4_ON_VSEL:BUCK4のアクティブ モード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x1E — BUCK5_ON_VSEL {#0x1e--buck5_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK5_ON_VSEL BUCK5_ON_VSEL:BUCK5のアクティブ モード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x1F — BUCK6_ON_VSEL {#0x1f--buck6_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK6_ON_VSEL BUCK6_ON_VSEL:BUCK1のアクティブ モード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x20 — BUCK7_ON_VSEL {#0x20--buck7_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK7_ON_VSEL BUCK7_ON_VSEL:BUCK7のアクティブ モード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x21 — BUCK8_ON_VSEL {#0x21--buck8_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK8_ON_VSEL BUCK8_ON_VSEL:BUCK8のアクティブ モード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x22 — BUCK9_ON_VSEL {#0x22--buck9_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK9_ON_VSEL BUCK9_ON_VSEL:BUCK9のアクティブ モード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x23 — BUCK10_ON_VSEL {#0x23--buck10_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK10_ON_VSEL BUCK10_ON_VSEL:BUCK10のアクティブ モード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x24 — BUCK1_SLP_VSEL {#0x24--buck1_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK1_SLP_VSEL BUCK1_SLP_VSEL:BUCK1 SLEEPモード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x25 — BUCK2_SLP_VSEL {#0x25--buck2_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK2_SLP_VSEL BUCK2_SLP_VSEL:BUCK2 SLEEPモード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x26 — BUCK3_SLP_VSEL {#0x26--buck3_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK3_SLP_VSEL BUCK3_SLP_VSEL:BUCK3 SLEEPモード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x27 — BUCK4_SLP_VSEL {#0x27--buck4_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK4_SLP_VSEL BUCK4_SLP_VSEL:BUCK4 SLEEPモード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x28 — BUCK5_SLP_VSEL {#0x28--buck5_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK5_SLP_VSEL BUCK5_SLP_VSEL:BUCK5 SLEEPモード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x29 — BUCK6_SLP_VSEL {#0x29--buck6_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK6_SLP_VSEL BUCK6_SLP_VSEL:BUCK6 SLEEPモード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x2A — BUCK7_SLP_VSEL {#0x2a--buck7_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK7_SLP_VSEL BUCK7_SLP_VSEL:BUCK7 SLEEPモード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x2B — BUCK8_SLP_VSEL {#0x2b--buck8_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK8_SLP_VSEL BUCK8_SLP_VSEL:BUCK8 SLEEPモード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x2C — BUCK9_SLP_VSEL {#0x2c--buck9_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK9_SLP_VSEL BUCK9_SLP_VSEL:BUCK9 SLEEPモード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x2D — BUCK10_SLP_VSEL {#0x2d--buck10_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK10_SLP_VSEL BUCK10_SLP_VSEL:BUCK10 SLEEPモード電圧選択、0.5V~1.5V (step=6.25mV)、1.5~3.4V (step=25mV)はシートで示される細部ビットのデコードを「Decode」と呼ばれるデフォルト値はOTPによって置かれます。 |

### 0x3C — BUCK_DEBUG13 {#0x3c--buck_debug13}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK2_CMIN_ENB BUCK2_CMIN_ENB:BUCK2の最低の現在の限界は有効にします。 0:有効1:無効 |
| 6:4 | RW | 0x4 | BUCK2_CMIN_SEL BUCK2_CMIN_SEL:BUCK2の最低の現在の限界は選択します。 東京都中央区銀座6丁目2番1号 六本木ビル3F |
| 3 | RW | 0x0 | BUCK1_CMIN_ENB BUCK1_CMIN_ENB:BUCK1の最低の現在の限界は有効にします。 0:有効1:無効 |
| 2:0 | RW | 0x4 | BUCK1_CMIN_SEL BUCK1_CMIN_SEL:BUCK1の最低の現在の限界は選択します。 東京都中央区銀座6丁目2番1号 六本木ビル3F |

### 0x3D — BUCK_DEBUG14 {#0x3d--buck_debug14}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK4_CMIN_ENB BUCK4_CMIN_ENB:BUCK4の最低の現在の限界は有効にします。 0:有効1:無効 |
| 6:4 | RW | 0x4 | BUCK4_CMIN_SEL BUCK4_CMIN_SEL:BUCK4の最低の現在の限界は選択します。 東京都中央区銀座6丁目2番1号 六本木ビル3F |
| 3 | RW | 0x0 | BUCK3_CMIN_ENB BUCK3_CMIN_ENB:BUCK3の最低の現在の限界は有効にします。 0:有効1:無効 |
| 2:0 | RW | 0x4 | BUCK3_CMIN_SEL BUCK3_CMIN_SEL:BUCK3の最低の現在の限界は選択します。 東京都中央区銀座6丁目2番1号 六本木ビル3F |

### 0x3E — BUCK_DEBUG15 {#0x3e--buck_debug15}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK6_CMIN_ENB BUCK6_CMIN_ENB:BUCK6の最低の現在の限界は有効にします。 0:有効1:無効 |
| 6:4 | RW | 0x4 | BUCK6_CMIN_SEL BUCK6_CMIN_SEL:BUCK6の最低の現在の限界は選択します。 Publish Date:2017-05-01TSFM:MS皮鞋 X 千代洋服,紳裝入門提案 |
| 3 | RW | 0x0 | BUCK5_CMIN_ENB BUCK5_CMIN_ENB:BUCK5の最低の現在の限界は有効にします。 0:有効1:無効 |
| 2:0 | RW | 0x4 | BUCK5_CMIN_SEL BUCK5_CMIN_SEL:BUCK5の最低の現在の限界は選択します。 Publish Date:2017-05-01TSFM:MS皮鞋 X 千代洋服,紳裝入門提案 |

### 0x3F — BUCK_DEBUG16 {#0x3f--buck_debug16}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK8_CMIN_ENB BUCK8_CMIN_ENB:BUCK8の最低の現在の限界は有効にします。 0:有効1:無効 |
| 6:4 | RW | 0x4 | BUCK8_CMIN_SEL BUCK8_CMIN_SEL:BUCK8の最低の現在の限界は選択します。 Publish Date:2017-05-01TSFM:MS皮鞋 X 千代洋服,紳裝入門提案 |
| 3 | RW | 0x0 | BUCK7_CMIN_ENB BUCK7_CMIN_ENB:BUCK7の最低の現在の限界は有効にします。 0:有効1:無効 |
| 2:0 | RW | 0x4 | BUCK7_CMIN_SEL BUCK7_CMIN_SEL:BUCK7の最低の現在の限界は選択します。 Publish Date:2017-05-01TSFM:MS皮鞋 X 千代洋服,紳裝入門提案 |

### 0x40 — BUCK_DEBUG17 {#0x40--buck_debug17}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK10_CMIN_ENB BUCK10_CMIN_ENB:BUCK10の最低の現在の限界は有効にします。 0:有効1:無効 |
| 6:4 | RW | 0x4 | BUCK10_CMIN_SEL BUCK10_CMIN_SEL:BUCK10の最低の現在の限界は選択します。 Publish Date:2017-05-01TSFM:MS皮鞋 X 千代洋服,紳裝入門提案 |
| 3 | RW | 0x0 | BUCK9_CMIN_ENB BUCK9_CMIN_ENB:BUCK9の最低の現在の限界は有効にします。 0:有効1:無効 |
| 2:0 | RW | 0x4 | BUCK9_CMIN_SEL BUCK9_CMIN_SEL:BUCK9の最低の現在の限界は選択します。 Publish Date:2017-05-01TSFM:MS皮鞋 X 千代洋服,紳裝入門提案 |

### 0x42 — NLDO_IMAX {#0x42--nldo_imax}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | RESV RESV:リザーブ |
| 6 | RW | 0x0 | RESV RESV:リザーブ |
| 5 | RW | 0x0 | RESV RESV:リザーブ |
| 4 | RW | 0x0 | NLDO5_IMAX NLDO5_IMAX:NLDO5の現在の限界の設定0:正常、1:正常な価値の130% |
| 3 | RW | 0x0 | NLDO4_IMAX NLDO4_IMAX:NLDO4の現在の限界の設定0:正常、1:正常な価値の130% |
| 2 | RW | 0x0 | NLDO3_IMAX NLDO3_IMAX:NLDO3の現在の限界の設定0:正常、1:正常な価値の130% |
| 1 | RW | 0x0 | NLDO2_IMAX NLDO2_IMAX:NLDO2の現在の限界の設定0:正常、1:正常な価値の130% |
| 0 | RW | 0x0 | NLDO1_IMAX NLDO1_IMAX:NLDO1の現在の限界の設定0:正常、1:正常な価値の130% |

### 0x43 — NLDO1_ON_VSEL {#0x43--nldo1_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO1_ON_VSEL NLDO1_ON_VSEL:NLDO1のアクティブ モード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x44 — NLDO2_ON_VSEL {#0x44--nldo2_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO2_ON_VSEL NLDO2_ON_VSEL:NLDO2のアクティブ モード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x45 — NLDO3_ON_VSEL {#0x45--nldo3_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO3_ON_VSEL NLDO3_ON_VSEL:NLDO3のアクティブ モード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x46 — NLDO4_ON_VSEL {#0x46--nldo4_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO4_ON_VSEL NLDO4_ON_VSEL:NLDO4のアクティブ モード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x47 — NLDO5_ON_VSEL {#0x47--nldo5_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO5_ON_VSEL NLDO5_ON_VSEL:NLDO5のアクティブ モード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x48 — NLDO1_SLP_VSEL {#0x48--nldo1_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO1_SLP_VSEL NLDO1_SLP_VSEL:NLDO1 SLEEPモード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x49 — NLDO2_SLP_VSEL {#0x49--nldo2_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO2_SLP_VSEL NLDO2_SLP_VSEL:NLDO2 SLEEPモード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x4A — NLDO3_SLP_VSEL {#0x4a--nldo3_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO3_SLP_VSEL NLDO3_SLP_VSEL:NLDO3 SLEEPモード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x4B — NLDO4_SLP_VSEL {#0x4b--nldo4_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO4_SLP_VSEL NLDO4_SLP_VSEL:NLDO4 SLEEPモード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x4C — NLDO5_SLP_VSEL {#0x4c--nldo5_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO5_SLP_VSEL NLDO5_SLP_VSEL:NLDO5 SLEEPモード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x4D — PLDO_IMAX {#0x4d--pldo_imax}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:リザーブ |
| 5 | RW | 0x0 | PLDO6_IMAX PLDO6_IMAX:PLDO6の現在の限界の設定0:正常、1:正常な価値の130% |
| 4 | RW | 0x0 | PLDO5_IMAX PLDO5_IMAX:PLDO5の現在の限界の設定0:正常、1:正常な価値の130% |
| 3 | RW | 0x0 | PLDO4_IMAX PLDO4_IMAX:PLDO4の現在の限界の設定0:正常、1:正常な価値の130% |
| 2 | RW | 0x0 | PLDO3_IMAX PLDO3_IMAX:PLDO3の現在の限界の設定0:正常、1:正常な価値の130% |
| 1 | RW | 0x0 | PLDO2_IMAX PLDO2_IMAX:PLDO2の現在の限界の設定0:正常、1:正常な価値の130% |
| 0 | RW | 0x0 | PLDO1_IMAX PLDO1_IMAX:PLDO1の現在の限界の設定0:正常、1:正常な価値の130% |

### 0x4E — PLDO1_ON_VSEL {#0x4e--pldo1_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO1_ON_VSEL PLDO1_ON_VSEL:PLDO1のアクティブ モード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x4F — PLDO2_ON_VSEL {#0x4f--pldo2_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO2_ON_VSEL PLDO2_ON_VSEL:PLDO2のアクティブ モード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x50 — PLDO3_ON_VSEL {#0x50--pldo3_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO3_ON_VSEL PLDO3_ON_VSEL:PLDO3のアクティブ モード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x51 — PLDO4_ON_VSEL {#0x51--pldo4_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO4_ON_VSEL PLDO4_ON_VSEL:PLDO4のアクティブ モード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x52 — PLDO5_ON_VSEL {#0x52--pldo5_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO5_ON_VSEL PLDO5_ON_VSEL:PLDO5のアクティブ モード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x53 — PLDO6_ON_VSEL {#0x53--pldo6_on_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO6_ON_VSEL PLDO6_ON_VSEL:PLDO6のアクティブ モード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x54 — PLDO1_SLP_VSEL {#0x54--pldo1_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO1_ON_VSEL PLDO1_ON_VSEL:PLDO1 SLEEPモード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x55 — PLDO2_SLP_VSEL {#0x55--pldo2_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO2_ON_VSEL PLDO2_ON_VSEL:PLDO2 SLEEPモード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x56 — PLDO3_SLP_VSEL {#0x56--pldo3_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO3_ON_VSEL PLDO3_ON_VSEL:PLDO3 SLEEPモード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x57 — PLDO4_SLP_VSEL {#0x57--pldo4_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO4_ON_VSEL PLDO4_ON_VSEL:PLDO4 SLEEPモード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x58 — PLDO5_SLP_VSEL {#0x58--pldo5_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO5_ON_VSEL PLDO5_ON_VSEL:PLDO5 SLEEPモード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x59 — PLDO6_SLP_VSEL {#0x59--pldo6_slp_vsel}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO6_ON_VSEL PLDO6_ON_VSEL:PLDO6 SLEEPモード電圧選択、0.5V~3.4V (step=12.5mV)。 シートに「デコード」という詳細ビットのデコード。デフォルト値はOTPで設定されます。 |

### 0x5A — CHIP_VER {#0x5a--chip_ver}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RO | 0x80 | CHIP_NAME&lt;11:4&gt; CHIP_NAME&lt;11:4&gt;: RK806 |

### 0x5B — CHIP_VER {#0x5b--chip_ver}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:4 | RO | 0x6 | CHIP_NAME&lt;3:0&gt; CHIP_NAME&lt;3:0&gt;: RK806 |
| 3:0 | RO | 0x2 | CHIP_VER&lt;3:0&gt; CHIP_VER&lt;3:0&gt;:CHIP版 |

### 0x5C — OTP_VER {#0x5c--otp_ver}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:4 | RO | 0x0 | RESV RESV:リザーブ |
| 3:0 | RO | OTP | OTP_VER&lt;3:0&gt; OTP_VER&lt;3:0&gt;:OTP版 |

### 0x5D — SYS_STS {#0x5d--sys_sts}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RO | 0x0 | PWRON_STS PWRON_STS:PWRONのキーの状態0:PWRON出版物1:押されるPWRONボタン |
| 6 | RO | 0x0 | VDC_STS VDC_STS:0:低レベル; 1:高レベル |
| 5 | RO | 0x0 | VB_UV_STS VB_UV_STS:電圧ロックアウト状態の下のVCC1(ビット=1) |
| 4 | RO | 0x0 | VB_LO_STS VB_LO_STS: 電池の低電圧の状態 0: VCC1&gt;VB_LO_SEL 1: VCC1&lt;VB_LO_SEL |
| 3 | RO | 0x0 | HOTDIE_STS HOTDIE_STS:熱間ダイの警告 |
| 2 | RO | 0x0 | TSD_STS TSD_STS:熱は締めました |
| 1 | RO | 0x0 | RESV RESV:リザーブ |
| 0 | RO | 0x0 | VB_OV_STS VB_OV_STS:SYS OVは起こります |

### 0x5E — SYS_CFG0 {#0x5e--sys_cfg0}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | VB_UV_DLY VB_UV_DLY:電圧、システムの下でVCC1は有効な時間を締めました 0:5us 1:50us |
| 6:4 | RW | 0x0 | VB_UV_SEL VB_UV_SEL::システム操業電圧は000~111:2.7v~3.4v --をタイプします |
| 3 | RW | 0x1 | VB_LO_ACT VB_LO_ACT:VCC1低動作 0:システムを停止 1: インサート割込み |
| 2:0 | RW | 0x4 | VB_LO_SEL VB_LO_SEL:VCC1の低電圧のしきい値000~111:2.8V~ 3.5V、step=100mV |

### 0x5F — SYS_CFG1 {#0x5f--sys_cfg1}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | ABNORDET_ENB ABNORDET_ENB:異常に0を有効にして下さい:有効1:Disable |
| 6 | RW | 0x0 | TSD_TEMP TSD_TEMP:TSD_TEMP:熱操業停止tempertureのしきい値0:140°C; 1: 160°C |
| 5:4 | RW | 0x0 | HOTDIE_TEMP HOTDIE_TEMP:熱間ダイスの温度のしきい値 00:85°C 01:95°C 10:105°C 11:115°C |
| 3 | RW | 0x0 | SYS_OV_SD_EN SYS_OV_SD_EN:VCC1 OVが0の場合、BUCK1〜10をシャットダウン:無効1:有効 |
| 2 | RW | 0x0 | SYS_OV_SD_DLY_SEL SYS_OV_SD_DLY_SEL: SYS OVの比較者の遅れの時間の選択 0: 8uS 1:30uS |
| 1:0 | RW | 0x0 | DLY_ABN_SHORT DLY_ABN_SHORT: 空中検出遅延 00:x1 01:x0.875 10:x0.75 11:x0.625 |

### 0x61 — SYS_OPTION {#0x61--sys_option}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0  | VBUVLOCK_EN VBUVLOCK_EN: 起動0の後にUVを締めて下さい:使い捨て可能1:有効 |
| 6 | RW | 0x0 | BG_PW_SEL BG_PW_SEL:内部電源は0を選択:VCCRTC 1:LDO3V |
| 5:4 | RW | 0x0 | VCCXDET_DIS VCCXDET_DIS:OVP/UVLO/VB_LO 機能の行為のための 00:VCCA、VCC1、VCC2 01: VCCA、VCC2 10:VCCA、VCC1 11: VCCA |
| 3 | RW | 0x0 | RESV RESV:リザーブ |
| 2 | RW | 0x0 | TDLY_ABN_LONG TDLY_ABN_LONG:異常は遅れを 0 を検出します: x1 1:x1.5 |
| 1 | RW | 0x0 | 2M_ENB2 2M_ENB2:デジタル出力2MHzクロックフォースは0:有効1:無効 |
| 0 | RW | 0x0 | 32K_ENB 32K_ENB:デジタル出力32KHzクロック力は0を有効にします:有効1:Disable |

### 0x62 — PWRCTRL_CONFIG0 {#0x62--pwrctrl_config0}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x1 | PWRCTRL2_POL PWRCTRL2_POL:PWRCTRL2 ピン極性 0:活動的な低い 1:活動的な高い |
| 6:4 | RW | 0x0 | PWRCTRL2_FUN PWRCTRL2_FUN: PWRCTRL2ピン機能選択:(注意:この機能が選択されたと、RK806は応答に100usを必要とします。) 000:効果無し 001:睡眠機能:PWRCTRL2ピン効果がSLEEP状態に行く場合、 PWRCTRL2 ピン効果がなければ SLEEP の状態 010:shutdown 機能:PWRCTRL2 ピン効果がシャットダウン PMIC 011:restart 機能: PWRCTRL2 ピン効果が再起動した場合 PMIC 100:voltage は機能を選びます: PWRCTRL2 ピンの効果がグループの n の電源を XX_SLP_VSEL の値を、 PWRCTRL2ピンが効果を起こさないと、XX_ON_VSELの値にグループnの電源をオンにします(注:XX_VSEL_CTR_SELレジスタは、電圧選択機能を終了PWRCTRL2_FUNの前にリセットする必要があります)101:GPIO関数。 |
| 3 | RW | 0x1 | PWRCTRL1_POL PWRCTRL1_POL:PWRCTRL1 ピン極性 0:活動的な低い 1:活動的な高い |
| 2:0 | RW | 0x0 | PWRCTRL1_FUN PWRCTRL1_FUN:PWRCTRL1ピン機能選択:(注意:この機能が選択されたと、RK806は応答に100usを必要とします。) 000:効果無し 001:睡眠機能:PWRCTRL1ピン効果がSLEEP状態に行く場合、 PWRCTRL1 ピン効果がなければ SLEEP の状態 010:shutdown 機能:PWRCTRL1 ピン効果がシャットダウン PMIC 011:restart 機能: PWRCTRL1 ピン効果が再起動した場合 PMIC 100:電圧調整機能: 効果の PWRCTRL1 がグループの n の電源を XX_SLP_VSEL の値を回して下さい、 PWRCTRL1ピンが効果を起こさないと、XX_ON_VSELの値にグループnの電源をオンにします(注:XX_VSEL_CTR_SELレジスタは、電圧選択機能を終了PWRCTRL1_FUNの前にリセットする必要があります)101:GPIO関数。 |

### 0x63 — PWRCTRL_CONFIG1 {#0x63--pwrctrl_config1}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:4 | RW | 0x0 | RESV RESV:リザーブ |
| 3 | RW | 0x1 | PWRCTRL3_POL PWRCTRL3_POL:PWRCTRL3 ピン極性 0:活動的な低い 1:活動的な高い |
| 2:0 | RW | 0x0 | PWRCTRL3_FUN PWRCTRL3_FUN:PWRCTRL3ピン機能選択:(注意:この機能が選択されたと、RK806は応答に100usを必要とします。) 000:効果無し 001:睡眠機能:PWRCTRL3ピン効果がSLEEP状態に行く場合、 PWRCTRL3 ピン効果がなければ SLEEP の状態 010:shutdown 機能:PWRCTRL3 ピン効果がシャットダウン PMIC 011:restart 機能: PWRCTRL3 ピン効果が再起動した場合 PMIC 100:voltage の調整機能: PWRCTRL3 ピン効果が、XX_SLP_VSEL の価値にグループの n の電源を回す場合、 PWRCTRL3ピンが効果を起こさないと、XX_ON_VSELの値にグループnの電源をオンにします(注:XX_VSEL_CTR_SELレジスタは、電圧選択機能を終了PWRCTRL3_FUNの前にリセットする必要があります)101:GPIO関数。 |

### 0x64 — VSEL_CTR_SEL0 {#0x64--vsel_ctr_sel0}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK2_DVS_CTR_SEL BUCK2_DVS_CTR_SEL: 電源はPWRCRTL(1~3)ピン0で制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を調節できません、DVS_START1は「1」10を書きます:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません、 DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 5:4 | RW | 0x0 | BUCK2_VSEL_CTR_SEL BUCK2_VSEL_CTR_SEL : 00:no 効果 01:制御 PWRCTRL1 :() PWRCTRL1 信号制御 O_BUCK2_VSEL 選択する BUCK2_ON_VSEL または BUCK2_SLP_VSEL ,O_ と BUCK2_EN 選択する BUCK2_EN または BUCK2_SLP_EN ) 10:制御される PWRCTRL2 :() PWRCTRL2 信号制御 O_BUCK2_VSEL 選択する BUCK2_ON_VSEL または BUCK2_SLP_VSEL ,O_ と BUCK2_EN 選択する BUCK2_EN または BUCK2_SLP_EN ) 11:制御される PWRCTRL3 :(S) PWRCTRL3 信号制御 O_BUCK2_VSEL 選択する BUCK2_ON_VSEL または BUCK2_SLP_VSEL ,O_ と BUCK2_EN 選択する BUCK2_EN または BUCK2_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |
| 3:2 | RW | 0x0 | BUCK1_DVS_CTR_SEL BUCK1_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 1:0 | RW | 0x0 | BUCK1_VSEL_CTR_SEL BUCK1_ VSEL _CTR_SEL: 00:no 効果 01:制御 PWRCTRL1 :() PWRCTRL1 信号制御 O_BUCK1_VSEL 選択する BUCK1_ON_VSEL または BUCK1_SLP_VSEL ,O_ と BUCK1_EN 選択する BUCK1_EN または BUCK1_SLP_EN ) 10:制御される PWRCTRL2 :() PWRCTRL2 信号制御 O_BUCK1_VSEL 選択する BUCK1_ON_VSEL または BUCK1_SLP_VSEL ,O_ と BUCK1_EN 選択する BUCK1_EN または BUCK1_SLP_EN ) 11:制御される PWRCTRL3 :(S) PWRCTRL3 信号制御 O_BUCK1_VSEL 選択する BUCK1_ON_VSEL または BUCK1_SLP_VSEL ,O_ と BUCK1_EN 選択する BUCK1_EN または BUCK1_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |

### 電圧:0x65 - VSEL _CTR_SEL1 {#0x65--vsel-_ctr_sel1}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK4_DVS_CTR_SEL BUCK4_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 5:4 | RW | 0x0 | BUCK4_VSEL_CTR_SEL BUCK4_ VSEL _CTR_SEL: 00:no 効果 01:制御 PWRCTRL1 :() PWRCTRL1 信号制御 O_BUCK4_VSEL 選択する BUCK4_ON_VSEL または BUCK4_SLP_VSEL ,O_ と BUCK4_EN 選択する BUCK4_EN または BUCK4_SLP_EN ) 10:制御される PWRCTRL2 :() PWRCTRL2 信号制御 O_BUCK4_VSEL 選択する BUCK4_ON_VSEL または BUCK4_SLP_VSEL ,O_ と BUCK4_EN 選択する BUCK4_EN または BUCK4_SLP_EN ) 11:制御される PWRCTRL3 :(S) PWRCTRL3 信号制御 O_BUCK4_VSEL 選択する BUCK4_ON_VSEL または BUCK4_SLP_VSEL ,O_ と BUCK4_EN 選択する BUCK4_EN または BUCK2_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN \ |
| 3:2 | RW | 0x0 | BUCK3_DVS_CTR_SEL BUCK3_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 1:0 | RW | 0x0 | BUCK3_VSEL_CTR_SEL BUCK3_ VSEL _CTR_SEL: 00:no 効果 01:制御 PWRCTRL1 :() PWRCTRL1 信号制御 O_BUCK3_VSEL 選択する BUCK3_ON_VSEL または BUCK3_SLP_VSEL ,O_ と BUCK3_EN 選択する BUCK3_EN または BUCK3_SLP_EN ) 10:制御される PWRCTRL2 :() PWRCTRL2 信号制御 O_BUCK3_VSEL 選択する BUCK3_ON_VSEL または BUCK3_SLP_VSEL ,O_ と BUCK3_EN 選択する BUCK3_EN または BUCK3_SLP_EN ) 11:制御される PWRCTRL3 :(S) PWRCTRL3 信号制御 O_BUCK3_VSEL 選択する BUCK3_ON_VSEL または BUCK3_SLP_VSEL ,O_ と BUCK3_EN 選択する BUCK3_EN または BUCK3_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |

### 0x66 — VSEL_CTR_SEL2 {#0x66--vsel_ctr_sel2}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK6_DVS_CTR_SEL BUCK6_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 5:4 | RW | 0x0 | BUCK6_VSEL_CTR_SEL BUCK6_ VSEL _CTR_SEL: 00:no 効果 01:制御 PWRCTRL1 :() PWRCTRL1 信号制御 O_BUCK6_VSEL 選択する BUCK6_ON_VSEL または BUCK6_SLP_VSEL ,O_ と BUCK6_EN 選択する BUCK6_EN または BUCK6_SLP_EN ) 10:制御される PWRCTRL2 :() PWRCTRL2 信号制御 O_BUCK6_VSEL 選択する BUCK6_ON_VSEL または BUCK6_SLP_VSEL ,O_ と BUCK6_EN 選択する BUCK6_EN または BUCK6_SLP_EN ) 11:制御される PWRCTRL3 :(S) PWRCTRL3 信号制御 O_BUCK6_VSEL 選択する BUCK6_ON_VSEL または BUCK6_SLP_VSEL ,O_ と BUCK6_EN 選択する BUCK6_EN または BUCK6_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |
| 3:2 | RW | 0x0 | BUCK5_DVS_CTR_SEL BUCK5_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 1:0 | RW | 0x0 | BUCK5_VSEL_CTR_SEL BUCK5_VSEL_CTR_SEL : 00:no 効果 01:制御 PWRCTRL1 :() PWRCTRL1 信号制御 O_BUCK5_VSEL 選択する BUCK5_ON_VSEL または BUCK5_SLP_VSEL ,O_ と BUCK5_EN 選択する BUCK5_EN または BUCK5_SLP_EN ) 10:制御される PWRCTRL2 :() PWRCTRL2 信号制御 O_BUCK5_VSEL 選択する BUCK5_ON_VSEL または BUCK5_SLP_VSEL ,O_ と BUCK5_EN 選択する BUCK5_EN または BUCK5_SLP_EN ) 11:制御される PWRCTRL3 :(S) PWRCTRL3 信号制御 O_BUCK5_VSEL 選択する BUCK5_ON_VSEL または BUCK5_SLP_VSEL ,O_ と BUCK5_EN 選択する BUCK5_EN または BUCK5_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |

### 0x67 — VSEL_CTR_SEL3 {#0x67--vsel_ctr_sel3}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK8_DVS_CTR_SEL BUCK8_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 5:4 | RW | 0x0 | BUCK8_VSEL_CTR_SEL BUCK8_VSEL_CTR_SEL : 00:no 効果 01:制御 PWRCTRL1 :() PWRCTRL1 信号制御 O_BUCK8_VSEL 選択する BUCK8_ON_VSEL または BUCK8_SLP_VSEL ,O_ と BUCK8_EN 選択する BUCK8_EN または BUCK8_SLP_EN ) 10:制御される PWRCTRL2 :() PWRCTRL2 信号制御 O_BUCK8_VSEL 選択する BUCK8_ON_VSEL または BUCK8_SLP_VSEL ,O_ と BUCK8_EN 選択する BUCK8_EN または BUCK8_SLP_EN ) 11:制御される PWRCTRL3 :(S) PWRCTRL3 信号制御 O_BUCK8_VSEL 選択する BUCK8_ON_VSEL または BUCK8_SLP_VSEL ,O_ と BUCK8_EN 選択する BUCK8_EN または BUCK8_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |
| 3:2 | RW | 0x0 | BUCK7_DVS_CTR_SEL BUCK7_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 1:0 | RW | 0x0 | BUCK7_VSEL_CTR_SEL BUCK7_VSE _CTR_SEL: 00:no 効果 01:制御 PWRCTRL1 :() PWRCTRL1 信号制御 O_BUCK7_VSEL 選択する BUCK7_ON_VSEL または BUCK7_SLP_VSEL ,O_ と BUCK7_EN 選択する BUCK7_EN または BUCK7_SLP_EN ) 10:制御される PWRCTRL2 :() PWRCTRL2 信号制御 O_BUCK7_VSEL 選択する BUCK7_ON_VSEL または BUCK7_SLP_VSEL ,O_ と BUCK7_EN 選択する BUCK7_EN または BUCK7_SLP_EN ) 11:制御される PWRCTRL3 :(S) PWRCTRL3 信号制御 O_BUCK7_VSEL 選択する BUCK7_ON_VSEL または BUCK7_SLP_VSEL ,O_ と BUCK7_EN 選択する BUCK7_EN または BUCK7_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |

### 0x68 — VSEL_CTR_SEL4 {#0x68--vsel_ctr_sel4}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK10_DVS_CTR_SEL BUCK10_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 5:4 | RW | 0x0 | BUCK10_VSEL_CTR_SEL BUCK10_VSEL_CTR_SEL : 00:no 効果 01:制御 PWRCTRL1 :() PWRCTRL1 信号制御 O_BUCK10_VSEL 選択する BUCK10_ON_VSEL または BUCK10_SLP_VSEL ,O_ と BUCK10_EN 選択する BUCK10_EN または BUCK10_SLP_EN ) 10:制御される PWRCTRL2 :() PWRCTRL2 信号制御 O_BUCK10_VSEL 選択する BUCK10_ON_VSEL または BUCK10_SLP_VSEL ,O_ と BUCK10_EN 選択する BUCK10_EN または BUCK10_SLP_EN ) 11:制御される PWRCTRL3 :(S) PWRCTRL3 信号制御 O_BUCK10_VSEL 選択する BUCK10_ON_VSEL または BUCK10_SLP_VSEL ,O_ と BUCK10_EN 選択する BUCK10_EN または BUCK10_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |
| 3:2 | RW | 0x0 | BUCK9_DVS_CTR_SEL BUCK9_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 1:0 | RW | 0x0 | BUCK9_VSEL_CTR_SEL BUCK9_VSEL_CTR_SEL : 00:no 効果 01:制御 PWRCTRL1 :() PWRCTRL1 信号制御 O_BUCK9_VSEL 選択する BUCK9_ON_VSEL または BUCK9_SLP_VSEL ,O_ と BUCK9_EN 選択する BUCK9_EN または BUCK9_SLP_EN ) 10:制御される PWRCTRL2 :() PWRCTRL2 信号制御 O_BUCK9_VSEL 選択する BUCK9_ON_VSEL または BUCK9_SLP_VSEL ,O_ と BUCK9_EN 選択する BUCK9_EN または BUCK9_SLP_EN ) 11:制御される PWRCTRL3 :(S) PWRCTRL3 信号制御 O_BUCK9_VSEL 選択する BUCK9_ON_VSEL または BUCK9_SLP_VSEL ,O_ と BUCK9_EN 選択する BUCK9_EN または BUCK9_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |

### 0x69 — VSEL_CTR_SEL5 {#0x69--vsel_ctr_sel5}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | NLDO2_DVS_CTR_SEL NLDO2_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 5:4 | RW | 0x0 | NLDO2_VSEL_CTR_SEL NLDO2_VSEL_CTR_SEL : 効果無し 01:PWRCRTL によって制御される:(thethethe PWRCRTL1 信号制御 O_ NLDO2_VSEL 選択する NLDO2_ON_VSEL または NLDO2_SLP_VSEL ,O_ と NLDO2_EN 選択する NLDO2_EN または NLDO2_SLP_EN ) 10:制御される PWRCRTL2 :() PWRCRTL2 信号制御 O_ NLDO2_VSEL 選択する O_ NLDO2_VSEL または NLDO2_SLP_VSEL ,O_ と NLDO2_EN 選択する NLDO2_EN または NLDO2_SLP_EN ) 11:制御される PWRCRTL3 :() PWRCRTL3 信号制御 O_ NLDO2_VSEL 選択する NLDO2_ON_VSEL または NLDO2_SLP_VSEL ,O_ と NLDO2_EN 選択する NLDO2_EN または NLDO2_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |
| 3:2 | RW | 0x0 | NLDO1_DVS_CTR_SEL NLDO1_DVS_CTR_SEL: 電源はPWRCRTL(1~3)ピン0で制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を調節できません、DVS_START1は「1」10を書きます:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません、 DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 1:0 | RW | 0x0 | NLDO1_VSEL_CTR_SEL NLDO1_VSEL_CTR_SEL : 00:no 効果 01:制御 PWRCRTL1 :() PWRCRTL1 信号制御 O_ NLDO1_VSEL 選択する NLDO1_ON_VSEL または NLDO1_SLP_VSEL ,O_ と NLDO1_EN 選択する NLDO1_EN または NLDO1_SLP_EN ) 10:制御される PWRCRTL2 :() PWRCRTL2 信号制御 O_ NLDO1_VSEL 選択する O_ NLDO1_VSEL または NLDO1_SLP_VSEL ,O_ と NLDO1_EN 選択する NLDO1_EN または NLDO1_SLP_EN ) 11:制御される PWRCRTL3 :() PWRCRTL3 信号制御 O_ NLDO1_VSEL 選択する NLDO1_ON_VSEL または NLDO1_SLP_VSEL ,O_ と NLDO1_EN 選択する NLDO1_EN または NLDO1_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |

### 0x6A — DVS_CTRL_SEL0 {#0x6a--dvs_ctrl_sel0}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | NLDO4_DVS_CTR_SEL NLDO4_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 5:4 | RW | 0x0 | NLDO4_VSEL_CTR_SEL NLDO4_VSEL_CTR_SEL : 00:no 効果 01:制御 PWRCRTL1 :() PWRCRTL1 信号制御 O_ NLDO4_VSEL 選択する NLDO4_ON_VSEL または NLDO4_SLP_VSEL ,O_ と NLDO4_EN 選択する NLDO4_EN または NLDO4_SLP_EN ) 10:制御される PWRCRTL2 :() PWRCRTL2 信号制御 O_ NLDO4_VSEL 選択する O_ NLDO4_VSEL または NLDO4_SLP_VSEL ,O_ と NLDO4_EN 選択する NLDO4_EN または NLDO4_SLP_EN ) 11:制御される PWRCRTL3 :() PWRCRTL3 信号制御 O_ NLDO4_VSEL 選択する NLDO4_ON_VSEL または NLDO4_SLP_VSEL ,O_ と NLDO4_EN 選択する NLDO4_EN または NLDO4_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |
| 3:2 | RW | 0x0 | NLDO3_DVS_CTR_SEL NLDO3_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 1:0 | RW | 0x0 | NLDO3_VSEL_CTR_SEL NLDO3_VSEL_CTR_SEL : 00:no 効果 01:制御 PWRCRTL1 :() PWRCRTL1 信号制御 O_ NLDO3_VSEL 選択する NLDO3_ON_VSEL または NLDO3_SLP_VSEL ,O_ と NLDO1_EN 選択する NLDO3_EN または NLDO3_SLP_EN ) 10:制御される PWRCRTL2 :() PWRCRTL2 信号制御 O_ NLDO3_VSEL 選択する O_ NLDO3_VSEL または NLDO3_SLP_VSEL ,O_ と NLDO3_EN 選択する NLDO3_EN または NLDO3_SLP_EN ) 11:制御される PWRCRTL3 :() PWRCRTL3 信号制御 O_ NLDO3_VSEL 選択する NLDO3_ON_VSEL または NLDO3_SLP_VSEL ,O_ と NLDO3_EN 選択する NLDO3_EN または NLDO3_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |

### 0x6B — DVS_CTRL_SEL1 {#0x6b--dvs_ctrl_sel1}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:4 | RW | 0x0 | RESV RESV:リザーブ |
| 3:2 | RW | 0x0 | NLDO5_DVS_CTR_SEL NLDO5_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 1:0 | RW | 0x0 | NLDO5_VSEL_CTR_SEL NLDO5_VSEL_CTR_SEL : 00:no 効果 01:制御 PWRCRTL1 :() PWRCRTL1 信号制御 O_ NLDO5_VSEL 選択する NLDO5_ON_VSEL または NLDO5_SLP_VSEL ,O_ と NLDO5_EN 選択する NLDO5_EN または NLDO5_SLP_EN ) 10:制御される PWRCRTL2 :() PWRCRTL2 信号制御 O_ NLDO5_VSEL 選択する O_ NLDO5_VSEL または NLDO5_SLP_VSEL ,O_ と NLDO5_EN 選択する NLDO5_EN または NLDO5_SLP_EN ) 11:制御される PWRCRTL3 :() PWRCRTL3 信号制御 O_ NLDO5_VSEL 選択する NLDO5_ON_VSEL または NLDO5_SLP_VSEL ,O_ と NLDO5_EN 選択する NLDO5_EN または NLDO5_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |

### 0x6C — DVS_CTRL_SEL2 {#0x6c--dvs_ctrl_sel2}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO2_DVS_CTR_SEL PLDO2_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 5:4 | RW | 0x0 | PLDO2_VSEL_CTR_SEL PLDO2_VSEL_CTR_SEL : 00:no 効果 01:制御 PWRCRTL1 :() PWRCRTL1 信号制御 O_ PLD02_VSEL 選択する PLDO2_ON_VSEL または PLDO2_SLP_VSEL ,O_ と PLDO2_EN 選択する PLDO2_EN または PLDO2_SLP_EN ) 10:制御される PWRCRTL2 :() PWRCRTL2 信号制御 O_ PLDO2_VSEL 選択する PLDO2_ON_VSEL または PLDO2_SLP_VSEL ,O_ と PLDO2_EN 選択する PLDO2_EN または PLDO2_SLP_EN ) 11:制御される PWRCRTL3 :() PWRCRTL3 信号制御 O_ PLDO2_VSEL 選択する PLDO2_ON_VSEL または PLDO2_SLP_VSEL ,O_ と PLDO2_EN 選択する PLDO2_EN または PLDO2_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |
| 3:2 | RW | 0x0 | PLDO1_DVS_CTR_SEL PLDO1_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 1:0 | RW | 0x0 | PLDO1_VSEL_CTR_SEL PLDO1_VSEL_CTR_SEL : 00:no 効果 01:制御 PWRCRTL1 :() PWRCRTL1 信号制御 O_ PLD01_VSEL 選択する PLDO1_ON_VSEL または PLDO1_SLP_VSEL ,O_ と PLDO1_EN 選択する PLDO1_EN または PLDO1_SLP_EN ) 10:制御される PWRCRTL2 :() PWRCRTL2 信号制御 O_ PLDO1_VSEL 選択する PLDO1_ON_VSEL または PLDO1_SLP_VSEL ,O_ と PLDO1_EN 選択する PLDO1_EN または PLDO1_SLP_EN ) 11:制御される PWRCRTL3 :() PWRCRTL3 信号制御 O_ PLDO1_VSEL 選択する PLDO1_ON_VSEL または PLDO1_SLP_VSEL ,O_ と PLDO1_EN 選択する PLDO1_EN または PLDO1_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |

### 0x6D — DVS_CTRL_SEL3 {#0x6d--dvs_ctrl_sel3}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO4_DVS_CTR_SEL PLDO4_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 5:4 | RW | 0x0 | PLDO4_VSEL_CTR_SEL PLDO4_VSEL_CTR_SEL : 00:no 効果 01:制御 PWRCRTL1 :() PWRCRTL1 信号制御 O_ PLD04_VSEL 選択する PLDO4_ON_VSEL または PLDO4_SLP_VSEL ,O_ と PLDO4_EN 選択する PLDO4_EN または PLDO4_SLP_EN ) 10:制御される PWRCRTL2 :() PWRCRTL2 信号制御 O_ PLDO4_VSEL 選択する PLDO4_ON_VSEL または PLDO4_SLP_VSEL ,O_ と PLDO4_EN 選択する PLDO4_EN または PLDO4_SLP_EN ) 11:制御される PWRCRTL3 :() PWRCRTL3 信号制御 O_ PLDO4_VSEL 選択する PLDO4_ON_VSEL または PLDO4_SLP_VSEL ,O_ と PLDO4_EN 選択する PLDO4_EN または PLDO4_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |
| 3:2 | RW | 0x0 | PLDO3_DVS_CTR_SEL PLDO3_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 1:0 | RW | 0x0 | PLDO3_VSEL_CTR_SEL PLDO3_VSEL_CTR_SEL : 00:no 効果 01:制御 PWRCRTL1 :() PWRCRTL1 信号制御 O_ PLD03_VSEL 選択する PLDO3_ON_VSEL または PLDO3_SLP_VSEL ,O_ と PLDO3_EN 選択する PLDO3_EN または PLDO3_SLP_EN ) 10:制御される PWRCRTL2 :() PWRCRTL2 信号制御 O_ PLDO3_VSEL 選択する PLDO3_ON_VSEL または PLDO3_SLP_VSEL ,O_ と PLDO3_EN 選択する PLDO3_EN または PLDO3_SLP_EN ) 11:制御される PWRCRTL3 :() PWRCRTL3 信号制御 O_ PLDO3_VSEL 選択する PLDO3_ON_VSEL または PLDO3_SLP_VSEL ,O_ と PLDO3_EN 選択する PLDO3_EN または PLDO3_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |

### 0x6E — DVS_CTRL_SEL4 {#0x6e--dvs_ctrl_sel4}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO6_DVS_CTR_SEL PLDO6_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 5:4 | RW | 0x0 | PLDO6_VSEL_CTR_SEL PLDO6_VSEL_CTR_SEL : 00:no 効果 01:制御 PWRCRTL1 :() PWRCRTL1 信号制御 O_ PLD02_VSEL 選択する PLDO6_ON_VSEL または PLDO6_SLP_VSEL ,O_ と PLDO2_EN 選択する PLDO6_EN または PLDO6_SLP_EN ) 10:制御される PWRCRTL2 :() PWRCRTL2 信号制御 O_ PLDO6_VSEL 選択する PLDO6_ON_VSEL または PLDO6_SLP_VSEL ,O_ と PLDO6_EN 選択する PLDO6_EN または PLDO6_SLP_EN ) 11:制御される PWRCRTL3 :() PWRCRTL3 信号制御 O_ PLDO6_VSEL 選択する PLDO6_ON_VSEL または PLDO6_SLP_VSEL ,O_ と PLDO6_EN 選択する PLDO6_EN または PLDO6_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |
| 3:2 | RW | 0x0 | PLDO5_DVS_CTR_SEL PLDO5_DVS_CTR_SEL: 電源はPWRCRTL (1~3)ピン 00:noの効果によって制御されます: 電圧01を調節するために記録を書きます:DVS_START1によって制御される:ライト レジスタは電圧を、DVS_START1の記述「1」10を除いて調節できません:DVS_START2によって制御される:ライト レジスタは電圧を調節することができません DVS_START2 以外の「1」11:DVS_START3 で制御:write は、DVS_START3 が「1」を書く以外電圧を調整できません。 |
| 1:0 | RW | 0x0 | PLDO5_VSEL_CTR_SEL PLDO5_VSEL_CTR_SEL : 00:no 効果 01:制御 PWRCRTL1 :() PWRCRTL1 信号制御 O_ PLD05_VSEL 選択する PLDO5_ON_VSEL または PLDO5_SLP_VSEL ,O_ と PLDO5_EN 選択する PLDO5_EN または PLDO5_SLP_EN ) 10:制御される PWRCRTL2 :() PWRCRTL2 信号制御 O_ PLDO5_VSEL 選択する PLDO5_ON_VSEL または PLDO5_SLP_VSEL ,O_ と PLDO5_EN 選択する PLDO5_EN または PLDO5_SLP_EN ) 11:制御される PWRCRTL3 :() PWRCRTL3 信号制御 O_ PLDO5_VSEL 選択する PLDO5_ON_VSEL または PLDO5_SLP_VSEL ,O_ と PLDO5_EN 選択する PLDO5_EN または PLDO5_SLP_EN )注:選択がSLEEPモード、すべてのチャネルを書き入れると同時に制御されるピンのどれも O_XX_VSEL カットする SLP_VSEL 、同じのための行きます O_XX_EN |

### 0x70 — DVS_START_CTRL {#0x70--dvs_start_ctrl}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:4 | RW | 0x0 | RESV RESV:リザーブ |
| 3 | RW | 0x0 | DVS_READ_DATA DVS_READ_DATA: 0: DVS_STARTが書き出さないとき、rのe XX_ON_VSELのレジスタ値は新しく書かれている値です。 1: DVS_STARTが書き込みしない場合、1、再広告XX_ON_VSELレジスタ値は実際の電圧に対応するコードval ueです |
| 2 | RW | 0x0 | DVS_START3 DVS_START3: このビットは1を書き、そして同期DVS Vのoltageの調整装置はこのグループの力suのpplyとして構成されます |
| 1 | RW | 0x0 | DVS_START2 DVS_START2: このビットは1を書き、そして同期DVS Vのoltageの調整装置はこのグループの力suのpplyとして構成されます |
| 0 | RW | 0x0 | DVS_START1 DVS_START1: このビットは1を書き、そして同期DVS Vのoltageの調整装置はこのグループの力suのpplyとして構成されます |

### 0x71 — PWRCTRL_GPIO {#0x71--pwrctrl_gpio}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | RESV RESV:リザーブ |
| 6 | RW | 0x0 | PWRCTRL3_DATA PWRCTRL3_DATA:PWRCTRL3ピンがGPIO機能である場合、データビットです |
| 5 | RW | 0x0 | PWRCTRL2 _DATA PWRCTRL2 _DATA:PWRCTRL2ピンがGPIO機能の場合、データビットです |
| 4 | RW | 0x0 | SLP1_DATA SLP1_DATA:PWRCTRL1ピンがGPIO機能である場合、データビットです |
| 3 | RW | 0x0 | RESV RESV:リザーブ |
| 2 | RW | 0x0 | PWRCTRL3_DR PWRCTRL3_DR:GPIO 0:input 1:outputとして使用されるPWRCTRL3ピン |
| 1 | RW | 0x0 | PWRCTRL2_DR PWRCTRL2_DR:GPIO 0:input 1:outputとして使用されるPWRCTRL2ピン |
| 0 | RW | 0x0 | PWRCTRL1_DR PWRCTRL1_DR:GPIO 0:input 1:outputとして使用されるPWRCTRL1ピン |

### 0x72 — SYS_CFG3 {#0x72--sys_cfg3}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RST_FUN RST_FUN: 00:restart PMU 01: アクティブモード1Xに転換する状態を強制するすべての電源オフのリセットレジスタを再設定します。すべての電源オフレジスタをリセットし、状態を強制してアクティブモードに切り替え、そして同時調整は解放する前に5mSのためのRESETB PINを5mSに引き下げます |
| 5 | RW | 0x0 | DEV_RST DEV_RST: 1 を書きなさい PMIC を、リセット モードは RST_FUN (RST_FUN: リセット モードをトリガーする 2 つの方法: 1)DEV_RST 書きます 1;2)PWRCTRL PIN の効果および SLP_FUN=011; 3)RESETB の低い |
| 4:2 | RW | 0x0 | RESV RESV:リザーブ |
| 1 | RW | 0x0 | SLAVE_RESTART_FUN SLAVE_RESTART_FUN: 1:スレーブチップがシャットダウンのプロセスを通過すると、自動的にレストバーrt(中間遅延は500ms)0:効果はありません。 |
| 0 | RW | 0x0 | DEV_OFF DEV_OFF:書き込み1は、オフまたはSLEEPがデバイス状態遷移(スイッチオフイベント)にACTIVEを開始します。 オフ状態でクリアするビットです。 |

### 0x73 — WDT_REG {#0x73--wdt_reg}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:5 | RW | 0x0 | RESV RESV:リザーブ |
| 4 | RW | 0x0 | WDT_ACT WDT_ACT: 0: 送信割込みのみ;1:restart |
| 3 | RW | 0x0 | WDT_EN WDT_EN: watchdog は 0:disable 1;enable を有効にします。 |
| 2:0 | RW | 0x0 | WDT_SET WDT_SET: watchdog のセットの時間: 000:50ms;001:100ms;010:500ms;011:resve:100:2S;101:10s;110: 1min;111:10min;111:10min; 背部の四ギヤ(100~111)はセットの時間の後で WDT の中断を、そうでなければ時間の前に先立って 1S. |

### 0x74 — ON_SOURCE {#0x74--on_source}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | ON_PWRON ON_PWRON:PMUをオンにするために出版物のPWRON |
| 6 | RW | 0x0 | ON_VDC ON_VDC:DVCはPMUをオンにするために高い置きました |
| 5 | RW | 0x0 | ON_ABNORMAL ON_ABNORMAL: PMUを再起動するABNORMAL |
| 4 | RW | 0x0 | RESTART_RESETB RESTART_RESETB: プルローは、PMUを再起動するためにNRESPWRON PIN |
| 3 | RW | 0x0 | RESTART_PWRON_LP RESTART_PWRON_LP: ロングプレスPWRON PMUを再起動 |
| 2 | RW | 0x0 | RESTART_ PWR CTRL RESTART_ PWR CTRL: PWRCTRL PIN ACTIVE を再起動します。 |
| 1 | RW | 0x0 | RESTART_DEV_RST RESTART_DEV_RST: DEV_RSTセット1とST_FUN=00を再起動してPMUを再起動 |
| 0 | RW | 0x0 | RESTART_WDT RESTART_WDT:PMUを再起動するためにオーバーフローされた watchdog |

### 0x75 — OFF_SOURCE {#0x75--off_source}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | OFF_ PWRCTRL オフ_ PWR CTRL: PMU をオフにするために PIN ACTIVE を CTRL CTRL PIN で CTRL をOFF |
| 6 | RW | 0x0 | VB_SYS_OV VB_SYS_OV:SYS OVをオフにするためにPMU |
| 5 | RW | 0x0 | OFF_TSD OFF_TSD:TSDをPMUをオフにする |
| 4 | RW | 0x0 | OFF_SYNC OFF_SYNC:SYNC低レベルからPMUをオフにする |
| 3 | RW | 0x0 | OFF_DEV_OFF OFF_DEV_OFF:I2CはPMUを断ち切るためにDEV_OFFを書きます |
| 2 | RW | 0x0 | OFF_PWRON_LP OFF_PWRON_LP:PMUを断ち切るために長い出版物PWRON |
| 1 | RW | 0x0 | OFF_ABNORMAL OFF_ABNORMAL:ABNORMALはオフに回します |
| 0 | RW | 0x0 | OFF_VB_LO OFF_VB_LO:SYS Low(VB_LO_ACT=0)PMUをオフにする |

### 0x76 — PWRON_KEY {#0x76--pwron_key}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | PWRON_ON_TIME PWRON_ON_TIME:0:500mS;1:20mS |
| 6 | RW | 0x0 | PWRON_LP_ACT PWRON_LP_ACT:PWRONの長い出版物は0を機能します:オフにして下さい(USBの有効な場合、それは再度開始されます) 1:オフおよびそれから再起動して下さい |
| 5:4 | RW | 0x0 | PWRON_LP_OFF_TIME PWRON_LP_OFF_TIME: PWRON ロングプレス時間: 00: 6s、01: 8s、10:10s、11:12s |
| 3:2 | RW | 0x0 | PWRON_LP_TM_SEL&lt;1:0&gt; PWRON_LP_TM_SEL&lt;1:0&gt;:PWRONの長い出版物の中断の時間選択:00:00S 01:1S 10:1.5S 11:2S |
| 1:0 | RW | 0x0 | PWRON_DB_SEL&lt;1:0&gt; PWRON_DB_SEL&lt;1:0&gt;:PWRONの中断の反動の時間選択:00:00 32uS 01:10mS 10:20mS 11:40mS |

### 0x77 — INT_STS0 {#0x77--int_sts0}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | VB_LO_INT VB_LO_INT:電圧警報でき事の中断の状態の下のVCC1。 |
| 6 | RW | 0x0 | VDC_FALL_INT VDC_FALL_INT: VDC落下イベント割込み |
| 5 | RW | 0x0 | VDC_RISE_INT VDC_RISE_INT: VDCの上昇でき事の中断 |
| 4 | RW | 0x0 | HOTDIE_INT HOTDIE_INT:熱間型イベント割込み状況。 |
| 3 | RW | 0x0 | PWRON_LP_INT PWRON_LP_INT:PWRON PINの長い出版物のでき事の中断の状態。 |
| 2 | RW | 0x0 | PWRON_INT PWRON_INT:PWRONイベント割込み状況。 |
| 1 | RW | 0x0 | PWRON_RISE_INT PWRON_RISE_INT: PWRONの上昇でき事の中断 |
| 0 | RW | 0x0 | PWRON_FALL_INT PWRON_FALL_INT: PWRON落下イベント割込み |

### 0x78 — INT_MSK0 {#0x78--int_msk0}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | VB_LO_IM VB_LO_IM:0:マスクの中断をしないで下さい 1:電圧警報でき事の中断の下のマスクVCC1 |
| 6 | RW | 0x0 | VDC_FALL_INT_IM VDC_FALL_INT_IM:0:マスクの中断無し1:マスクVDC落下でき事の中断 |
| 5 | RW | 0x0 | VDC_RISE_IM VDC_RISE_IM:0:マスクの中断をしないで下さい 1: マスクVDCの上昇でき事の中断 |
| 4 | RW | 0x0 | HOTDIE_IM HOTDIE_IM:0:マスクの中断をしないで下さい 1:マスクの熱間でき事の中断 |
| 3 | RW | 0x0 | PWRON_LP_IM PWRON_LP_IM:0:マスクの中断をしないで下さい 1:マスクPWRON PINの長い出版物のでき事の中断 |
| 2 | RW | 0x0 | PWRON_IM PWRON_IM:0:マスクの中断無し1:マスクPWRONでき事の中断 |
| 1 | RW | 0x0 | PWRON_RISE_INT_IM PWRON_RISE_INT_IM:0:マスクの中断をしないで下さい 1:マスクPWRONの上昇でき事の中断をマスクして下さい |
| 0 | RW | 0x0 | PWRON_FALL_INT_IM PWRON_FALL_INT_IM:0:マスクの中断無し1:マスクPWRON落下でき事の中断 |

### 0x79 — INT_STS1 {#0x79--int_sts1}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | WDT_INT WDT_INT: 犬のエフェクトイベントの中断を監視 |
| 6 | RW | 0x0 | PWRCTRL1_GPIO_INT PWRCTRL1_GPIO_INT:GPIOイベント割込みに使用されるPWRCTRL1ピン |
| 5 | RW | 0x0 | PWRCTRL2_GPIO_INT PWRCTRL2_GPIO_INT:GPIOイベント割込みに使用されるPWRCTRL2ピン |
| 4 | RW | 0x0 | PWRCTRL3_GPIO_INT PWRCTRL3_GPIO_INT:GPIOイベント割込みに使用されるPWRCTRL3ピン |
| 3 | RW | 0x0 | CRC_ERROR_INT CRC_ERROR_INT:CRCの証拠の間違いのでき事の中断 |
| 2:0 | RW | 0x0 | RESV RESV:リザーブ |

### 0x7A — INT_MSAK1 {#0x7a--int_msak1}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | WDT_INT_ IM WDT_INT_ IM: 0:マスクの中断をしないで下さい 1: マスクの腕時計の犬の効果の中断 |
| 6 | RW | 0x0 | PWRCTRL1_GPIO_ IM PWRCTRL1_GPIO_ IM: 0:マスクの中断をしないでください 1: GPIO効果イベントの中断として使用されるマスクPWRCTRL1ピン |
| 5 | RW | 0x0 | PWRCTRL2_GPIO_ IM PWRCTRL2_GPIO_ IM: 0:マスクの中断をしないでください 1: GPIO効果イベントの中断として使用されるマスクPWRCTRL2ピン |
| 4 | RW | 0x0 | PWRCTRL3_GPIO_ IM PWRCTRL3_GPIO_ IM: 0:マスクの中断をしないでください 1: GPIO効果イベントの中断として使用されるマスクPWRCTRL3ピン |
| 3 | RW | 0x0 | CRC_ERROR_ IM CRC_ERROR_ IM: 0:マスクの中断をしないで下さい 1: マスクCRCの証拠の間違いでき事の中断 |
| 2:0 | RW | 0x0 | RESV RESV:リザーブ |

### 0x7B — GPIO_INT_CONFIG {#0x7b--gpio_int_config}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:2 | RW | 0x0 | RESV RESV:リザーブ |
| 1 | RW | 0x0 | INT_POL INT_POL: 有効な低い1:活動的な高い |
| 0 | RW | 0x0 | INT_FC_EN INT_FC_EN: 中断のwatchdog機能は0を可能にしました:disable 1:enable |

### 0x7C — DATA_REG0 {#0x7c--data_reg0}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG0 DATA_REG0:データバッファ |

### 0x7D — DATA_REG1 {#0x7d--data_reg1}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG1 DATA_REG1:データバッファ |

### 0x7E — DATA_REG2 {#0x7e--data_reg2}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG2 DATA_REG2:データバッファ |

### 0x7F — DATA_REG3 {#0x7f--data_reg3}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG3 DATA_REG3:データバッファ |

### 0x80 — DATA_REG4 {#0x80--data_reg4}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG4 DATA_REG4:データバッファ |

### 0x81 — DATA_REG5 {#0x81--data_reg5}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG5 DATA_REG5:データバッファ |

### 0x82 — DATA_REG6 {#0x82--data_reg6}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG6 DATA_REG6:データバッファ |

### 0x83 — DATA_REG7 {#0x83--data_reg7}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG7 DATA_REG7:データバッファ |

### 0x84 — DATA_REG8 {#0x84--data_reg8}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG8 DATA_REG8:データバッファ |

### 0x85 — DATA_REG9 {#0x85--data_reg9}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG9 DATA_REG9:データバッファ |

### 0x86 — DATA_REG10 {#0x86--data_reg10}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG10 DATA_REG10:データバッファ |

### 0x87 — DATA_REG11 {#0x87--data_reg11}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG11 DATA_REG11:データバッファ |

### 0x88 — DATA_REG12 {#0x88--data_reg12}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG12 DATA_REG12:データバッファ |

### 0x89 — DATA_REG13 {#0x89--data_reg13}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG13 DATA_REG13:データバッファ |

### 0x8A — DATA_REG14 {#0x8a--data_reg14}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG14 DATA_REG14:データバッファ |

### 0x8B — DATA_REG15 {#0x8b--data_reg15}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG15 DATA_REG15:データバッファ |

### 普通 3xB2 — BUCK_SEQ_REG0 {#0xb2--buck_seq_reg0}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 |  |  | RESV RESV:リザーブ |
| 5:0 | RW | 0x0 | BUCK1_SEQ&lt;5:0&gt; BUCK1_SEQ&lt;5:0&gt;:BUCK1は1つのステップのための順序1MSを断ち切る |

### 普通 3xB3 — BUCK_SEQ_REG1 {#0xb3--buck_seq_reg1}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 |  |  | RESV RESV:リザーブ |
| 5:0 | RW | 0x0 | BUCK2_SEQ&lt;5:0&gt; BUCK2_SEQ&lt;5:0&gt;:BUCK2は1つのステップのための順序1MSを断ち切る |

### 普通 3xB4 — BUCK_SEQ_REG2 {#0xb4--buck_seq_reg2}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 |  |  | RESV RESV:リザーブ |
| 5:0 | RW | 0x0 | BUCK3_SEQ&lt;5:0&gt; BUCK3_SEQ&lt;5:0&gt;:BUCK3は1つのステップのための順序1MSを断ち切る |

### ジグスブ5 - BUCK_SEQ_REG3 {#0xb5--buck_seq_reg3}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO6_SEQ&lt;5:4&gt; PLDO6_SEQ&lt;5:4&gt;:PLDO6は1つのステップのための順序1MSを断ち切ます |
| 5:0 | RW | 0x0 | BUCK4_SEQ&lt;5:0&gt; BUCK4_SEQ&lt;5:0&gt;:BUCK4は1つのステップのための順序1MSを断ち切る |

### 普通 3xB6 — BUCK_SEQ_REG4 {#0xb6--buck_seq_reg4}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO6_SEQ&lt;3:2&gt; PLDO6_SEQ&lt;3:2&gt;:PLDO6は1つのステップのための順序1MSを断ち切る |
| 5:0 | RW | 0x0 | BUCK5_SEQ&lt;5:0&gt; BUCK5_SEQ&lt;5:0&gt;:BUCK5は1つのステップのための順序1MSを断ち切る |

### 普通 3xB7 — BUCK_SEQ_REG5 {#0xb7--buck_seq_reg5}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO6_SEQ&lt;1:0&gt; PLDO6_SEQ&lt;1:0&gt;:PLDO6は1つのステップのための順序1MSを断ち切る |
| 5:0 | RW | 0x0 | BUCK6_SEQ&lt;5:0&gt; BUCK6_SEQ&lt;5:0&gt;:BUCK6は1つのステップのための順序1MSを断ち切る |

### ジックスB8 — BUCK_SEQ_REG6 {#0xb8--buck_seq_reg6}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO1_SEQ&lt;5:4&gt; PLDO1_SEQ&lt;5:4&gt;:PLDO1は1つのステップのための順序1MSを断ち切ます |
| 5:0 | RW | 0x0 | BUCK7_SEQ&lt;5:0&gt; BUCK7_SEQ&lt;5:0&gt;:BUCK7は1つのステップのための順序1MSを断ち切る |

### 普通 3xB9 — BUCK_SEQ_REG7 {#0xb9--buck_seq_reg7}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO1_SEQ&lt;3:2&gt; PLDO1_SEQ&lt;3:2&gt;:PLDO1は1つのステップのための順序1MSを断ち切る |
| 5:0 | RW | 0x0 | BUCK8_SEQ&lt;5:0&gt; BUCK8_SEQ&lt;5:0&gt;:BUCK8は1つのステップのための順序1MSを断ち切る |

### 普通 - 0xBA BUCK_SEQ_REG8 {#0xba--buck_seq_reg8}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO1_SEQ&lt;1:0&gt; PLDO1_SEQ&lt;1:0&gt;:PLDO1は1つのステップのための順序1MSを断ち切る |
| 5:0 | RW | 0x0 | BUCK9_SEQ&lt;5:0&gt; BUCK9_SEQ&lt;5:0&gt;:BUCK9は1つのステップのための順序1MSを断ち切る |

### 0xBB - の BUCK_SEQ_REG9 {#0xbb--buck_seq_reg9}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO2_SEQ&lt;5:4&gt; PLDO2_SEQ&lt;5:4&gt;:PLDO2は1つのステップのための順序1MSを断ち切ます |
| 5:0 | RW | 0x0 | BUCK10_SEQ&lt;5:0&gt; BUCK10_SEQ&lt;5:0&gt;:BUCK10は1つのステップのための順序1MSを断ち切る |

### 日 時 分 時 分 分 時 時 分 間 時 分 度 時 分 ? 時 分 点 ? ? ? - ? ? . ? ? , ? ? ; ? ? ! ? ? 。 ? ? は ? ? の ? ? と ? ? が ? ? から ? ? を ? ? で ? ? に ? ? ' ? ? s ? ? ) BUCK_SEQ_REG10 {#0xbc--buck_seq_reg10}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO2_SEQ&lt;3:2&gt; PLDO2_SEQ&lt;3:2&gt;:PLDO2は1つのステップのための順序1MSを断ち切る |
| 5:0 | RW | 0x0 | NLDO1_SEQ&lt;5:0&gt; NLDO1_SEQ&lt;5:0&gt;:NLDO1は1つのステップのための順序1MSを断ち切る |

### ジグスブド - BUCK_SEQ_REG11 {#0xbd--buck_seq_reg11}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO2_SEQ&lt;1:0&gt; PLDO2_SEQ&lt;1:0&gt;:PLDO2は1つのステップのための順序1MSを断ち切る |
| 5:0 | RW | 0x0 | NLDO2_SEQ&lt;5:0&gt; NLDO2_SEQ&lt;5:0&gt;:NLDO2は1つのステップのための順序1MSを断ち切る |

### 日 時 分 時 分 分 時 時 分 入 時 分 間 時 分 経 時 分 度 時 分 計 時 分 ? 時 分 点 分 時 ? 時 ? ? ? 時 時 ? 分 ? ? 分 時 点 ? ? - ? ? . BUCK_SEQ_REG12 {#0xbe--buck_seq_reg12}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO3_SEQ&lt;5:4&gt; PLDO3_SEQ&lt;5:4&gt;:PLDO3は1つのステップのための順序1MSを断ち切ます |
| 5:0 | RW | 0x0 | NLDO3_SEQ&lt;5:0&gt; NLDO3_SEQ&lt;5:0&gt;:NLDO3は1つのステップのための順序1MSを断ち切る |

### 日 時 分 時 分 分 時 時 分 間 時 分 度 時 分 計 時 分 入 時 分 経 時 分 ? 時 分 点 時 分 報 時 分 - - - ? BUCK_SEQ_REG13 {#0xbf--buck_seq_reg13}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO3_SEQ&lt;3:2&gt; PLDO3_SEQ&lt;3:2&gt;:PLDO3は1つのステップのための順序1MSを断ち切る |
| 5:0 | RW | 0x0 | NLDO4_SEQ&lt;5:0&gt; NLDO4_SEQ&lt;5:0&gt;:NLDO4は1つのステップのための順序1MSを断ち切る |

### ゼロックスC0 — BUCK_SEQ_REG14 {#0xc0--buck_seq_reg14}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO3_SEQ&lt;1:0&gt; PLDO3_SEQ&lt;1:0&gt;:PLDO3は1つのステップのための順序1MSを断ち切る |
| 5:0 | RW | 0x0 | NLDO5_SEQ&lt;5:0&gt; NLDO5_SEQ&lt;5:0&gt;:NLDO5は1つのステップのための順序1MSを断ち切る |

### 温度: 0xC1 BUCK_SEQ_REG15 {#0xc1--buck_seq_reg15}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:リザーブ |
| 5:0 | RW | 0x0 | PLDO4_SEQ&lt;5:0&gt; PLDO4_SEQ&lt;5:0&gt;:PLDO4は1つのステップのための順序1MSを断ち切る |

### 普通 3xC2 — BUCK_SEQ_REG16 {#0xc2--buck_seq_reg16}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:リザーブ |
| 5:0 | RW | 0x0 | PLDO5_SEQ&lt;5:0&gt; PLDO5_SEQ&lt;5:0&gt;:PLDO5は1つのステップのための順序1MSを断ち切る |

### 普通 3xC3 — BUCK_SEQ_REG17 {#0xc3--buck_seq_reg17}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:リザーブ |
| 5:0 | RW | 0x0 | SESET&lt;5:0&gt; SESET&lt;5:0&gt;:PLDO4は1つのステップのための順序1MSを離れて回します |

### 日 時 分 時 分 分 時 時 分 度 分 時 間 時 分 計 時 分 間 時 時 時 間 分 時 ? 時 分 ? 時 ? ? ? 時 時 ? 分 ? ? 分 時 点 ? ? - ? ? . BACKUP_REG7 {#0xdc--backup_reg7}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK10_SET_SST BUCK10_SET_SST:BUCK10 ソフトスタート時間 00:400uS 01:200uS 10:100uS 11:50uS |
| 5:4 | RW | 0x0 | BUCK9_SET_SST BUCK9_SET_SST:BUCK9 ソフトスタート時間 00:400uS 01:200uS 10:100uS 11:50uS |
| 3:2 | RW | 0x0 | BUCK8_SET_SST BUCK8_SET_SST:BUCK8 ソフトスタート時間 00:400uS 01:200uS 10:100uS 11:50uS |
| 1:0 | RW | 0x0 | BUCK7_SET_SST BUCK7_SET_SST:BUCK7 ソフトスタート時間 00:400uS 01:200uS 10:100uS 11:50uS |

### 普通 3xE6 - BACKUP_REG6 {#0xe6--backup_reg6}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK4_SET_SST BUCK4_SET_SST:BUCK4 ソフトスタート時間 00:400uS 01:200uS 10:100uS 11:50uS |
| 5:4 | RW | 0x0 | BUCK3_SET_SST BUCK3_SET_SST:BUCK3 ソフトスタート時間 00:400uS 01:200uS 10:100uS 11:50uS |
| 3:2 | RW | 0x0 | BUCK2_SET_SST BUCK2_SET_SST:BUCK2 ソフトスタート時間 00:400uS 01:200uS 10:100uS 11:50uS |
| 1:0 | RW | 0x0 | BUCK1_SET_SST BUCK1_SET_SST:BUCK1 ソフトスタート時間 00:400uS 01:200uS 10:100uS 11:50uS |

### 普通 3xE7 - BACKUP_REG5 {#0xe7--backup_reg5}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK5_SET_SST BUCK5_SET_SST:BUCK4 ソフトスタート時間 00:400uS 01:200uS 10:100uS 11:50uS |
| 5:4 | RW | 0x0 | RESV RESV:リザーブ |
| 3:2 | RW | 0x0 | VCC14_UVSEL VCC14_UVSEL:VCC14入力しきい値選択 0:0.6v 1:0.8v 10:1.0v 11:1.2V |
| 1:0 | RW | 0x0 | VCC13_UVSEL VCC13_UVSEL:VCC13入力しきい値選択 0:0.6v 1:0.8v 10:1.0v 11:1.2V |

### 日 時 分 時 分 分 時 時 分 度 時 分 秒 時 分 間 時 分 計 時 分 経 時 分 ? 時 分 点 時 分 入 時 分 出 時 分 報 時 分 気 時 分 程 時 分 日 時 時 時 ? BACKUP_REG1 {#0xe8--backup_reg1}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK6_SET_SST BUCK6_SET_SST:BUCK4 ソフトスタート時間 00:400uS 01:200uS 10:100uS 11:50uS |
| 6:5 | RW | 0x0 | RESV RESV:リザーブ |
| 4 | RW | 0x0 | VBOVLOCK_DIS VBOVLOCK_DIS:PMICの回転の後で、VBOVは0を締めました:enable 1:disable |
| 3 | RW | 0x0 | SYSOV_SEL SYSOV_SEL: VCCx OVPのしきい値 0:5.8V 1:5.6V |
| 2 | RW | 0x0 | SPI_4WIRE SPI_4WIRE:SPIモードは0:3wire; 1:4wireを選ばします |
| 1:0 |  |  | RESV RESV:リザーブ |

### 普通 3xE9 - BACKUP_REG2 {#0xe9--backup_reg2}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK_DVS_FPWM_EN BUCK_DVS_FPWM_EN: BUCK DVSのとき、そしてFPWM機能1の有効 0:disableをオンにして下さい |
| 6 | RW | 0x0 | LDO_DVS_RLOAD_EN LDO_DVS_RLOAD_EN: LDO DVSのそして内部排出の抵抗の1をオンにして下さい:disable 0:disable |
| 5 | RW | 0x0 | MISO_PAD_OE MISO_PAD_OE:MISOを出力ピン1:enable 0:disableにセットして下さい |
| 4 | RW | 0x0 | WDT_CLR_mask: 対応するWDT_CLRビットを変更したい場合は、「1」にそれらを書き込み、WDT_CLR _MASKビットはWDT_CLRビットが書かれているときクリアする必要があります。 |
| 3:1 | RW | 0x0 | RESV RESV:リザーブ |
| 0 | RW | 0x0 | WDT_CLR: 遅延WDTトリガー1:enable 0:disable Note: 遅延時間は watchdogによって設定された時間に依存します。 ビットがセット時間内に1つとして再び書かれている限り、 watchdog トリガーは再び遅延します |

### ジクシー - BACKUP_REG3 {#0xea--backup_reg3}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:リザーブ |
| 5:3 | RW | 0x0 | LDO_RATE&lt;2:0&gt; LDO_RATE&lt;2:0&gt;:DVS (2Mの不足分)の後の電圧変更率 000:4lsb/1clk;001:2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk;110:1lsb/13clk;111:1lsb/32clk;注記:LDOの電圧を変えるとき電圧変更率0XXは無効にします。 |
| 1 | RW | 0x0 | BUCK10_RATE&lt;2&gt; BUCK10_RATE&lt;2&gt;:DVS (2Mの袋)、3BITの後の電圧変更率、 BIT&lt;1:0&gt; 19 登録000: 4lsb/1clk;001:2lsb/1clk;010:1lsb/1clk;011:1lsb/2clk;100:1lsb/4clk;101:1lsb/8clk;110:1lsb/13clk;111:1lsb/32clk; |
| 0 | RW | 0x0 | BUCK9_RATE&lt;2&gt; BUCK9_RATE&lt;2&gt;:DVS (2Mの袋)、3BITのBIT&lt;1:0&gt; 18の登録000の:4lsb/1clk;001:2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101:1lsb/8clk;110:1lsb/13clk;111:1lsb/32clk; |

### ジグスイム - BACKUP_REG4 {#0xeb--backup_reg4}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK8_RATE&lt;2&gt; BUCK8_RATE&lt;2&gt;:DVS (2Mの袋)、3BITの後の電圧変更率、 BIT&lt;1:0&gt; 17 登録000: 4lsb/1clk;001:2lsb/1clk;010:1lsb/1clk;011:1lsb/2clk;100:1lsb/4clk;101:1lsb/8clk;110:1lsb/13clk;111:1lsb/32clk; |
| 6 | RW | 0x0 | BUCK7_RATE&lt;2&gt; BUCK7_RATE&lt;2&gt;:DVS (2Mの袋)、3BITの後の電圧変更率、 BIT&lt;1:0&gt; 16 登録000: 4lsb/1clk;001:2lsb/1clk;010:1lsb/1clk;011:1lsb/2clk;100:1lsb/4clk;101:1lsb/8clk;110:1lsb/13clk;111:1lsb/32clk; |
| 5 | RW | 0x0 | BUCK6_RATE&lt;2&gt; BUCK6_RATE&lt;2&gt;:DVS (2Mの袋)、3BITの後の電圧変更率、 BIT&lt;1:0&gt; 15登録000:4lsb/1clk;001:2lsb/1clk;010:1lsb/1clk;011:1lsb/2clk;100:1lsb/4clk;101:1lsb/8clk;110:1lsb/13clk;111:1lsb/32clk; |
| 4 | RW | 0x0 | BUCK5_RATE&lt;2&gt; BUCK5_RATE&lt;2&gt;:DVS (2Mの袋)、3BITの後の電圧変更率、 BIT&lt;1:0&gt; 14 登録000: 4lsb/1clk;001:2lsb/1clk;010:1lsb/1clk;011:1lsb/2clk;100:1lsb/4clk;101:1lsb/8clk;110:1lsb/13clk;111:1lsb/32clk; |
| 3 | RW | 0x0 | BUCK4_RATE&lt;2&gt; BUCK4_RATE&lt;2&gt;:DVS (2Mの袋)、3BITの後の電圧変更率、 BIT&lt;1:0&gt; 13 登録000: 4lsb/1clk;001:2lsb/1clk;010:1lsb/1clk;011:1lsb/2clk;100:1lsb/4clk;101:1lsb/8clk;110:1lsb/13clk;111:1lsb/32clk; |
| 2 | RW | 0x0 | BUCK3_RATE&lt;2&gt; BUCK3_RATE&lt;2&gt;:DVS (2Mの袋)、3BITの後の電圧変更率、 BIT&lt;1:0&gt; 12登録000:4lsb/1clk;001:2lsb/1clk;010:1lsb/1clk;011:1lsb/2clk;100:1lsb/4clk;101:1lsb/8clk;110:1lsb/13clk;111:1lsb/32clk; |
| 1 | RW | 0x0 | BUCK2_RATE&lt;2&gt; BUCK2_RATE&lt;2&gt;:DVS (2Mの袋)、3BITの後の電圧変更率、 BIT&lt;1:0&gt; 11登録000:4lsb/1clk;001:2lsb/1clk;010:1lsb/1clk;011:1lsb/2clk;100:1lsb/4clk;101:1lsb/8clk;110:1lsb/13clk;111:1lsb/32clk; |
| 0 | RW | 0x0 | BUCK1_RATE&lt;2&gt; BUCK1_RATE&lt;2&gt;:DVS (2Mの袋)、3BITの後の電圧変更率、 BIT&lt;1:0&gt; 10登録000:4lsb/1clk;001:2lsb/1clk;010:1lsb/1clk;011:1lsb/2clk;100:1lsb/4clk;101:1lsb/8clk;110:1lsb/13clk;111:1lsb/32clk; |

### ゼロックスFD — BUCK_RSERVE_REG3 {#0xfd--buck_rserve_reg3}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:リザーブ |
| 5 | RW | 0x0 | BUCK6_EX_RES_SET BUCK6_EX_RES_SET:BUCK6外部フィードバックレジスタを有効にします。 0:Disable 1:Enable |
| 4 | RW | 0x0 | BUCK5_EX_RES_SET BUCK5_EX_RES_SET:BUCK5外部フィードバックレジスタを有効にします。 0:Disable 1:Enable |
| 3:2 | RW | 0x0 | RESV RESV:リザーブ |
| 1 | RW | 0x0 | BUCK2_EX_RES_SET BUCK2_EX_RES_SET:BUCK2外部フィードバックレジスタを有効にします。 0:Disable 1:Enable |
| 0 | RW | 0x0 | BUCK1_EX_RES_SET BUCK1_EX_RES_SET:BUCK1外部フィードバックレジスタを有効にします。 0:Disable 1:Enable |

### ゼロックスフェース - BUCK_RSERVE_REG4 {#0xfe--buck_rserve_reg4}

| ビット | アドバンテージ | リセット | 説明 |
| --- | --- | --- | --- |
| 7:1 | RW | 0x0 | RESV RESV:リザーブ |
| 0 | RW | 0x0 | BUCK9_EX_RES_SET BUCK9_EX_RES_SET:BUCK9外部フィードバックレジスタを有効にします。 0:Disable 1:Enable |

## 6. .. 熱管理 {#6-thermal-management}

### 6.1 概要 {#61-overview}

RK806の絶対最大接合温度は、125°Cの下のままにする必要があります。 スマートフォン、タブレット、パーソナルナビゲーションデバイス、または同様の製品、熱管理ソフトウェアおよび最悪の熱アプリケーションの機械的/熱設計は、高温への接合を露出することがあります。 最悪のユースケースに測定された電力を使用して、デバイスレベルの熱シミュレーションを実行します。

### 6.2 パッケージ熱特徴 {#62-package-thermal-characteristics}

| QFN7×7-68 | パワー/W | θJA / °C / W | θJB/°C/W | θJC/°C/W |
| --- | --- | --- | --- | --- |
| RK806 | 2 | 21.99 | 12 | 6.58 |

PCBをテストして下さい:4層、114×76mm、1.6mmの厚い、85°Cの包囲された。 下のPbフリーテーブルは、元の(mmcess-C / mmcess-Class / mmcess-Cl)のボリュームヘッダを目視して破損しています。このPDFから範囲が確認できません。 範囲が発明されていない。

テーブル6-2。 SnPb ユーテックスプロセス分類温度(TC)

| パッケージの厚さ | 容積 &lt;350 mms | 容積 ≥350のmm |
| --- | --- | --- |
| &lt;2.5 mm | 235°C | 220°C |
| ≥2.5 mm | 220°C | 220°C |

表6-3. Pbフリープロセス分類温度(TC)

| パッケージの厚さ | ボリューム mmcess-C | ボリューム mmcess-Class | ボリューム mmcess-Cl |
| --- | --- | --- | --- |
| &lt;1.6 mm | 260°C | 260°C | 260°C |
| 1.6 mm–2.5 mm | 260°C | 250°C | 245°C |
| &gt;2.5 mm | 250°C | 245°C | 245°C |

1. デバイスメーカーは、ボードアセンブラ/ユーザーではなく、ソース参照テーブル6-2および6-3の値を上回るために、最大ピークパッケージ-ボディ温度TPを許可するかもしれません。 温度が大きいTpは分類温度Tcを変えません。
2. パッケージの容積は球、隆起、土地および鉛および非必要なヒートシンクのような外的なターミナルを除外します。
3. 再流中の最大成分温度は、パッケージの厚さとボリュームによって異なります。 導流はパッケージ間で温度勾配を低下させますが、異なるSMD熱量によって引き起こされる勾配は残ることができます。
4. Pbフリーアセンブリ用に意図されたコンポーネントの耐感度レベルは、Pbフリーの分類温度と元の「Tables 4.2 and 6-4」で参照されるプロファイルを使用して評価されなければならない。コンポーネント自体がPbフリーであるかどうか。 これらのソースの参照は矛盾して、検証が必要です。
5. 従来のJ-STD-020、JESD22-A112(rescinded)またはIPC-SM-786(rescinded)の手順/基準に分類されるSMDパッケージは、変更された分類レベルかより高いピーク分類温度が望まれる場合を除き、再分類する必要はありません。

表6-4。 分類の退潮のプロフィール

| プロフィールの特徴 | Sn-Pb の eutectic アセンブリ | Pbフリーアセンブリ |
| --- | --- | --- |
| 予熱/浸漬最小 Tsmin | 100°C | 150°C |
| 予熱/浸漬最大 Tsmax | 150°C | 200°C |
| Tsmax、ts へのタイム tsmin | 60–120 s | 60–120 s |
| 平均ランプアップ Tsmax へ Tp | ≤3°C/s | ≤3°C/s |
| 液体温度 TL | 183°C | 217°C |
| 液体の時 tL | 60–150 s | 60–150 s |
| ピークパッケージ-ボディ温度 Tp* | テーブル 6-2 | 表6-3 |
| 時刻 tp** 指定された分類温度の 5°C 内の Tc | 20** s | 30** s |
| 平均ランプダウンTpをTsmaxに | ≤6°C/s | ≤6°C/s |
| 25°Cからピークまでの時間 | ≤6 分 | ≤8 分 |

* ピークプロファイル温度Tpの許容は、サプライヤー最小値と最大ユーザーです。

** ピークプロファイル温度Tpの時間の許容は、サプライヤー最小かつ最大です。

1. 温度は、リフロー(ライブバグ、ソースの誤りが「ive-bug」)の間に上向きに直面する体表のパッケージセンターを指します。 デッドバグなど、他の方向に部品が再配置されている場合は、Tp はライブバグの ±2°C 内で、まだ Tc を満たしている必要があります。それ以外の場合は、プロファイルを調整します。 正確なピーク体温測定のために、JEP140の熱電対の推薦に相談して下さい。
2. 基板アセンブリの仕様ではなく、分類/条件下で構成します。 実際のプロセスとボード設計用のアセンブリプロファイルを開発し、表6-4で参照されているパラメータを超えていません。 例えば、Tc=260°CとTp time=30秒で:サプライヤーは少なくとも260°Cに達し、255°Cよりも30秒以上費やす必要があります。 260°Cまたは255°Cよりも30秒を超えることはできません。
3. 試験負荷の各コンポーネントは、分類プロファイルの要件を満たす必要があります。
4. 既に、J-STD-020、JESD22-A112(rescinded)またはIPC-SM-786(rescinded)の初期の湿気感受性レベルに分類されるSMDパッケージは分類のレベルの変更かより高いピークの分類の温度が望まれる場合を除き、再分類されなかったです。

{% endraw %}
