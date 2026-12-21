---
title: RK3572 PCIeとSATA:コンボPHYマルチプレックス、クロック、ルーティング
description: RK3572コントローラー/PHYカウントを解決し、PCIe/SATAのmuxing、参照の時計、サイドバンドおよびPCBの制約を見直して下さい。
excerpt: RK3572コントローラー/PHYカウントを解決し、PCIe/SATAのmuxing、参照の時計、サイドバンドおよびPCBの制約を見直して下さい。
translation_key: rk3572-high-speed-interface-design
slug: rk3572-high-speed-interface-design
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
image: /assets/rk3572-hardware-20261119/guide-en-2-84.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## 利用条件 {#applicability}

このガイドでは、ArmSoM Zero5プロジェクトでRK3572ボードの設計と評価をサポートしています。 RK3572ハードウェア設計ガイドV1.1と付属のハードウェアパッケージを使用しています。 SoC インターフェイスは必ずしもボードに露出されていない。 最終的な Zero5 構成、オペレーティングシステム、カーネルのバージョンは、特定のハードウェアリビジョンのドキュメントに対してチェックする必要があります。 本記事ではArmSoMハードウェア測定が行なわれず、

RK3572 SSD、SATAドライブおよび速い周辺機器は、コネクターのカウントではなく、コントローラーからPHYマップで始まります。 3つのコンボPHYsは3つの独立したPCIeと3つの独立したSATAのコントローラーを意味しません。 1つのコントローラーのM0/M1のルートは2つの同時使用可能な港ではないです。

## 1. . インターフェイスのカウントを解決し、最初に多重化します {#1-resolve-interface-counts-and-multiplexing-first}

| PHY | 選択可能な機能 |
|---|---|
| コロンボ PHY0 | PCIe0_M0 / SATA0_M0 / USB3_DRD0 |
| コロンボ PHY1 | PCIe0_M1 / SATA0_M1 / USB3_DRD1 |
| コロンボ PHY2 | PCIe1 / SATA1 の特長 |

[![PCIe コントローラー-PHY マップ](/assets/rk3572-hardware-20261119/guide-en-2-84.webp)](/assets/rk3572-hardware-20261119/guide-en-2-84.webp)

*PCIe コントローラからPHY 地図へ*

ハードウェアガイドV1.1は、EPモードのない2つのPCIe 2.1 x1コントローラー、RCのみ、SATAコントローラーを明示的に説明しています。 Datasheet V1.1 は PCIe/SATA/USB のコンボインターフェイスと 1 つの PCIe/SATA のコンボ インターフェイスを 2 つリストします。 3 つの多重化された PHY パス。 コントローラーのカウントと PHY は、異なるリソースを記述します。 代替のmuxルートを追加し、3つの独立したPCIeまたはSATAポートを主張しないでください。 露出されたインターフェイスは、ボードのデザインに依存しています。

[![USB2とPCIe0の参照の組み合わせ](/assets/rk3572-hardware-20261119/guide-en-2-66.webp)](/assets/rk3572-hardware-20261119/guide-en-2-66.webp)

※USB2とPCIe0*の参照の組み合わせ

[![USB2とSATA0の参照の組み合わせ](/assets/rk3572-hardware-20261119/guide-en-2-67.webp)](/assets/rk3572-hardware-20261119/guide-en-2-67.webp)

※USB2とSATA0の参考組み合わせ*

## 2. . PCIe 参照時計とサイドバンド信号 {#2-pcie-reference-clocks-and-sideband-signals}

PCIE0/1_REFCLKP/N は、外部 EP の出力にデフォルトで入力または出力することができます。 100 MHzクロックソースを特定します。両方の端を出力として設定しないでください。 TXは100 nFシリーズのコンデンサー、できれば0201を使用します;RXおよびREFCLKは指定として直接接続します。 TXP/TXN の極性反転は、プロトコル対応で、他のクロック、レーン、コントロールを交換する権限はありません。

[![出力として参照時計](/assets/rk3572-hardware-20261119/guide-en-2-87.webp)](/assets/rk3572-hardware-20261119/guide-en-2-87.webp)

*出力時の参照時計*

[![参照の時計は入力として](/assets/rk3572-hardware-20261119/guide-en-2-88.webp)](/assets/rk3572-hardware-20261119/guide-en-2-88.webp)

※入力時の参考クロック*

| アイテム | 条件 |
|---|---|
| CLKREQN | 通常のGPIOではなく、機能ピンを使用する |
| PERSTN / WAKEN / PRSNT | 電圧マッチングGPIOを使うことができます。 方向とデフォルトの状態をチェックします |
| クレクレン M0/M1/M2/M3 | VCCIO4 / VCCIO3 / VCCIO2 / VCCIO6 |
| 標準スロット制御レベル | 3.3 V |

## 3. . SATA配線、ホットプラグ、ポートマルチプライヤー {#3-sata-wiring-hot-plug-and-port-multipliers}

[![SATAコントローラーとコンボPHY](/assets/rk3572-hardware-20261119/guide-en-2-82.webp)](/assets/rk3572-hardware-20261119/guide-en-2-82.webp)

*SATAコントローラーとコンボPHYs*

SATAは1.5/3/6 Gbit/sおよびeSATAを支えます。 ガイドはポートマルチプライヤーを介してポートごとの5つのデバイスを最大にすることができます。 ストリーム帯域幅を共有し、コントローラーを追加しません。 SATA TX と RX は 10 nF AC カップリング コンデンサーを両方使用し、0201 ; PCIe TX 値を 100 nF コピーしないでください。 パラシティックキャパシタンスが付いているコネクターの近くでeSATAの保護を0.4 pFよりより上り置いて下さい。

SATA0_ACTLED および SATA1_ACTLED は、VCCIO4/VCCIO6 の mux の位置の活動を示します。 管理者に割り当てられた制御リソースを、登録者によって共有するCPDET、MPSWIT、CPPODは共有されます。 二つのホットプラグコネクタは、独立して同じリソースを要求してはならない。 電源スイッチ、コネクタシーケンシング、およびオペレーティングシステムのホットプラグのサポートも整列しなければなりません。

## 4. . PCBインピーダンス、長さおよび保護 {#4-pcb-impedance-length-and-protection}

| アイテム | PCIe | SATA |
|---|---|---|
| 差分インピーダンス | ±10%、REFCLK 100Ω ±10% | 100 Ω ±10% |
| 対面スキュー | <1 ps / 6 mil | <1 ps / 6 mil |
| タイトル | <6 インチ | <6 インチ |
| 信号ビアス | ≤2 | ≤2 |
| ACカップリング | TX 100 nF ±20% | TX/RX 10 nF ±20% |
| ペア・スパッシング | ≥4W | ≥4W |

PCIe 参照クロックイントラペアスキューは、それ以外に、それ以下 12 マイルの制限に対して別途チェックします。 データのペアから他の信号への5Wを優先し、4Wの最小値。 SATAは100Ωを好みます。ガイドによって許可される低いターゲットは積み重ねおよびシミュレーションの検討を要求します。 許容差は、インピーダンスを無視する理由ではありません。 トランジションでパスを返し、参照プレーン分割を避けます。

## 5. .. 未使用のインターフェースと立ち上げ {#5-unused-interfaces-and-bring-up}

ガイドの未使用PCIe手順は、フローティングデータ/クロック、供給処理、DTSノードの無効化をカバーします。 まず、USB または SATA が共有 PHY を使用しているかどうかを確認します。 PCIe を無効にすると、別のアクティブ機能で必要な供給をグラウンドにすることはできません。 立ち上げ時、パワー、REFCLK、PERSTN、PHYの選定を確定し、リンク速度、幅、エラーを調べてI/Oを維持しました。 履歴書や周辺電力を個別にテストします。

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
