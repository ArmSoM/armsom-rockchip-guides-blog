---
title: RK3572ディスプレイとカメラ:HDMI、eDP、MIPI、電圧マッチング
description: RK3572 CSI車線、カメラ力、HDMI/eDP多重化、レベル翻訳、パネル制御、PCBチェック。
excerpt: RK3572 CSI車線、カメラ力、HDMI/eDP多重化、レベル翻訳、パネル制御、PCBチェック。
translation_key: rk3572-display-camera-design
slug: rk3572-display-camera-design
lang: ja
author: ArmSoM 編集部
category: production
products: []
tags:
- RK3572
- ハードウェア設計
- ArmSoM
date: '2026-11-19'
last_modified_at: '2026-12-01'
image: /assets/rk3572-hardware-20261119/guide-en-2-98.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## 利用条件 {#applicability}

このガイドでは、ArmSoM Zero5プロジェクトでRK3572ボードの設計と評価をサポートしています。 RK3572ハードウェア設計ガイドV1.1と付属のハードウェアパッケージを使用しています。 SoC インターフェイスは必ずしもボードに露出されていない。 最終的な Zero5 構成、オペレーティングシステム、カーネルのバージョンは、特定のハードウェアリビジョンのドキュメントに対してチェックする必要があります。 本記事ではArmSoMハードウェア測定が行なわれず、

RK3572の表示およびカメラの設計はピクセル スループット、VOP/ISP パス、PHY の多重交換および電圧レベルから始まります。 物理的にフィットするコネクタは、解像度、フレームレート、車線、電源シーケンス、またはドライバーの互換性を確立しません。 カメラ入力と表示出力は、回路図チェックをサポートするために、以下に個別に審査されます。

## 1. . 4レーンCSIグループと分割モードの2つ {#1-two-four-lane-csi-groups-and-split-modes}

RK3572は2つのMIPI D-PHY CSI RXのグループ、D-PHY 1.2を2.5までGbit/s/lane提供します。 各4レーングループでは、各々の2レーンインターフェイスに、それぞれ対応するクロックペアを描画することができます。 4つのデータレーンの任意の割り当てを4つのセンサーに許可しません。

| データリソース | 分割インターフェイス |
|---|---|
| CSI0 D0/D1 | CSI0 D0/D1 + CLK0 |
| CSI0 D2/D3 | CSI1 D0/D1 + CLK1 |
| CSI2 D0/D1 | CSI2 D0/D1 + CLK2 |
| CSI2 D2/D3 | CSI3 D0/D1 + CLK3 |

[![CSI0/CSI1車線の配分](/assets/rk3572-hardware-20261119/guide-en-2-95.webp)](/assets/rk3572-hardware-20261119/guide-en-2-95.webp)

※CSI0/CSI1 レーン割込み*

[![CSI2/CSI3車線の配分](/assets/rk3572-hardware-20261119/guide-en-2-96.webp)](/assets/rk3572-hardware-20261119/guide-en-2-96.webp)

※CSI2/CSI3 レーン割込み*

## 2. . センサー力、MCLKおよびI2C {#2-sensor-power-mclk-and-i2c}

カメラの参照は1.8 V、1.2 Vおよび2.8 V柵を使用しますが、センサーは1.5 Vか1.8 V DVDDを要求するかもしれません;そのデータシートは選択します。 100 mA上のコアレールのDC / DCを評価します。 マッチDOVDD to SoC VCCIO2/VCCIO4 と I2C レベル. 同一のI2Cアドレスを持つ2つのセンサーは、別々のバスや検証済みのアドレス管理スキームが必要です。

アナログ出力から別々のオートフォーカス2.8 V、またはフェライトビーズで分離し、コネクタの近くにデカップリングを配置します。 PWDNとRESETのデフォルトでは、意図しない起動を防ぐ必要があります。参照RESETコンデンサは100 nFです。 選択したモジュールの MCLK 周波数、レベル、供給シーケンスを確認します。 ガイドのシーケンスは、すべてのカメラにユニバーサルではありません。

## 3. . 並列入力幅とデータ注文 {#3-parallel-input-widths-and-data-ordering}

CIFはBT.601 RAW 8/10/12ビットおよび8ビットYCbCr422、BT.656 8ビットおよびBT.1120 16ビット配線を支えます。 低い直線はデータ[0:n−1]、高い直線データ[16−n:15]を使用します。 BT.1120 Y/C をソースに注文するマッチ。等しいバス幅はバイトの発注を保証するものではありません。 参照は、クロック入力とクロック出力のSoC付近のソースの近くで22Ωを使用します。 ボードツーボードリンクでダンピングとESDを検証します。

## 4. . VOP出力とHDMI/eDPのマルチプレックス {#4-vop-outputs-and-hdmiedp-multiplexing}

[![VOPとディスプレイインターフェイスマップ](/assets/rk3572-hardware-20261119/guide-en-2-98.webp)](/assets/rk3572-hardware-20261119/guide-en-2-98.webp)

※VOP・ディスプレイインターフェイスマップ*

HDMI および eDP はコンボ PHY を共有し、2 つの独立した同時出力ではないです。 データシート V1.1 は、2048×1080@60, 8ビットとして VideoPort1 を仕様し、ハードウェアガイドは 2560×1600@60 秒表示例を与えます。 これにより、最大デュアルディスプレイの組み合わせが有望に陥らないため、不透明度の高い機能です。 リンク帯域幅、VOP制限、BSPモードを別々にチェックします。 これらのインターフェイスは、Type-C DP Alt Mode も確立しません。

## 5. .. HDMI: REXT、カップリングおよびTMDSバイアス {#5-hdmi-rext-coupling-and-tmds-bias}

[![HDMI REXT リファレンス抵抗器](/assets/rk3572-hardware-20261119/guide-en-2-100.webp)](/assets/rk3572-hardware-20261119/guide-en-2-100.webp)

*HDMI REXT リファレンス抵抗器*

[![HDMIの差動カップリング](/assets/rk3572-hardware-20261119/guide-en-2-101.webp)](/assets/rk3572-hardware-20261119/guide-en-2-101.webp)

*HDMIの差動のカップリング*

[![TMDSバイアスとスイッチング回路](/assets/rk3572-hardware-20261119/guide-en-2-102.webp)](/assets/rk3572-hardware-20261119/guide-en-2-102.webp)

*TMDSバイアス・スイッチング回路*

8.2 kΩ、REXTからSOCと220 nFシリーズコンデンサの近くで1%、好ましく0201、差動チャンネルで使用してください。 MOSデバイスは、590ΩTMDSバイアスネットワークを制御し、FRLとTMDSの異なる状態をコントロールします。 特定のRK628F TMDS接続は、オフステートの漏れやコンプライアンスチェックも必要としている一般的な外部HDMIコネクタ設計を置き換えません。 ガイドにリストされているFRLプロトコルモードは、このSoCがすべてのモードをサポートしているという証拠ではありません。 RK3572 PHYの制限とBSPに従ってください。

## 6. .. HDMI制御ピン電圧マッチング {#6-hdmi-control-pin-voltage-matching}

[![CEC絶縁リファレンス](/assets/rk3572-hardware-20261119/guide-en-2-107.webp)](/assets/rk3572-hardware-20261119/guide-en-2-107.webp)

*CEC絶縁参考*

[![DDCレベルの翻訳](/assets/rk3572-hardware-20261119/guide-en-2-108.webp)](/assets/rk3572-hardware-20261119/guide-en-2-108.webp)

*DDCレベルの翻訳*

選択したVCCIO6またはPMUIO1ドメインにHPDを一致させます。 CECは3.3 Vおよび27 kΩの引き込みを使用します;分離MOSの漏出および出力容量はスタンバイおよび波形に影響を与えます。 外部DDCは、SOCピン5 V耐性を生じさせない5 Vです。参照レベルの翻訳者を保持し、D5601などのデバイスのリバース漏れを確認します。 HDMI ピン 18 は参照 1 μF のdecoupling の 4.8-5.3 V を要求します。 速い信号のための<=0.2 pFのESDのキャパシタンスを点検して下さい他のラインのための<=1 pF。

## 7. . eDP、DSIおよびパネル制御 {#7-edp-dsi-and-panel-control}

[![eDPのメインリンクACカップリング](/assets/rk3572-hardware-20261119/guide-en-2-110.webp)](/assets/rk3572-hardware-20261119/guide-en-2-110.webp)

※eDP 主リンク AC カップリング*

[![eDP AUXリファレンス接続](/assets/rk3572-hardware-20261119/guide-en-2-111.webp)](/assets/rk3572-hardware-20261119/guide-en-2-111.webp)

*eDP AUX リファレンス接続*

eDP 1.3は1つのMbit/s AUXと1.62/2.7/5.4 Gbit/sの1/2/4レーンを支えます;任意に車線を交換しません。 回路セクションでは、100 kΩ AUXPプルダウンとAUXNプルアップを3.3 Vにパネルで要求するオプションのメインリンクとAUXの100 nFを指定します。 代わりに、PCBセクションは220 nFカップリングをリストします。 この100/220 nFの競合は、無声に解決されていないまま保持されます。 製造前に最新のベンダーのガイダンスとパネルの要件を確認します。

MIPI DSIは、選択したパネルに続く4つの出力レーンを提供します。 初期化、供給、リセット、バックライト。 1%のバックライトフィードバック抵抗と、起動フラッシュを避けるためにEN/PWM上のデフォルトプルダウンを使用します。 タッチI2Cのプルアップ電圧とアドレスを別々にチェックします。 並列RGB、BT.1120およびMCUの表示モードは選択したIOMUXを必要とし、他の周辺機器と占有ピンを共有できません。 MCU ディスプレイインターフェースの読み込みバックは想定しないでください。

## 8. . PCB制約とシステム受入 {#8-pcb-constraints-and-system-acceptance}

| アイテム | MIPI | HDMI | eDP |
|---|---|---|---|
| 差分インピーダンス | 100 Ω ±10% | 100 Ω ±10% | 90 Ω ±10% |
| 対面スキュー | <1 ps / 6 mil | <1 ps / 6 mil | <1 ps / 6 mil |
| タイトル | <6 インチ | <4 インチ | <6 インチ |
| 信号ビアス | ≤4 | できる場所を避けて下さい | ≤2 |
| ペア・スパッシング | ≥4W;最少3W | ≥7W | ≥4W |

MIPIクロックツーデータスキューは、<2 ps/12 mil と HDMI のペアスキュー <80 ps/480 mil で別途確認してください。 これらは、ユニバーサルタイムツーロングコンバージョン因子ではなく、ソースルーティング制約です。 ターゲット解像度、フレームレート、カラー深さ、ホットプラグ、ブランクスクリーン回復、バックライト、タッチ、カメラフレームの損失と同時負荷をテストします。 ケーブル、パネル/センサー モデルおよびBSPと単一および複数のストリーム結果を記録して下さい。 ひとつの作業表示は、全ての組み合わせを検証しません。

## ArmSoM製品と次の手順 {#armsom-products-and-next-steps}

コンパクトなRK3572製品では、ArmSoMのゼロフォームファクタプランから始めて、ディスプレイ、ストレージ、ネットワーク、パワーインターフェイスをリストして設計ニーズを把握できます。 計画記事は、リリースされたモデル仕様や最終回路図ではありません。 利用可能なプラットフォームを選択してインターフェイスをチェックするときに、公式の製品カタログとドキュメントを使用します。

- [RK3572/ArmSoM Zero製品プラン](/ja/articles/rockchip-rk3572-armsom-zero-preview/)
- [ArmSoM](https://www.armsom.org/category/all-products)・[ArmSoM Docs](https://docs.armsom.org/)

## このシリーズを通した読解パス {#reading-path-through-this-series}

- [RK3572データシート V1.1:仕様、インターフェイス、リビジョン変更](/ja/articles/rk3572-datasheet-v10/)
- [RK3572 ハードウェア設計:リファレンス選択からファーストボード検証まで](/ja/articles/rk3572-hardware-design-series/)
- [RK3572 最小システム:24 MHz クロック, リセット, ブートとUART 立ち上げ](/ja/articles/rk3572-minimum-system-bringup/)
- [RK3572 パワーデザイン:ドメイン、RK806-5、デュアルPMICオプション](/ja/articles/rk3572-power-domains-pmic/)
- [RK3572 DDRの設計:LPDDR4XおよびLPDDR5回路およびPCBの制約](/ja/articles/rk3572-ddr-circuit-pcb/)
- [RK3572 DDRBIN 構成: テンプレート、ADC 選択と複数のプロファイル](/ja/articles/rk3572-ddrbin-adc-configuration/)
- [RK3572 ストレージとブート: eMMC、UFS および FSPI 配線と電源](/ja/articles/rk3572-storage-boot-design/)
- [RK3572 USBとType-C:プログラミング、ロール、パワー検出](/ja/articles/rk3572-usb-typec-power-design/)
- [RK3572 PCIeとSATA:コンボPHYマルチプレックス、クロック、ルーティング](/ja/articles/rk3572-high-speed-interface-design/)
- [RK3572 ディスプレイとカメラ: HDMI、eDP、MIPI、電圧マッチング](/ja/articles/rk3572-display-camera-design/)
