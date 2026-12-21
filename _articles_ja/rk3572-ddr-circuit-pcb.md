---
title: RK3572 DDRの設計:LPDDR4XおよびLPDDR5回路およびPCBの制約
description: RK3572 DRAM、ZQ、パワーとテンプレートを座標にし、LPDDR4X/LPDDR5 PCBのタイミングとパワーの完全性を確認します。
excerpt: RK3572 DRAM、ZQ、パワーとテンプレートを座標にし、LPDDR4X/LPDDR5 PCBのタイミングとパワーの完全性を確認します。
translation_key: rk3572-ddr-circuit-pcb
slug: rk3572-ddr-circuit-pcb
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
image: /assets/rk3572-hardware-20261119/guide-en-2-11.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## 利用条件 {#applicability}

このガイドでは、ArmSoM Zero5プロジェクトでRK3572ボードの設計と評価をサポートしています。 RK3572ハードウェア設計ガイドV1.1と付属のハードウェアパッケージを使用しています。 SoC インターフェイスは必ずしもボードに露出されていない。 最終的な Zero5 構成、オペレーティングシステム、カーネルのバージョンは、特定のハードウェアリビジョンのドキュメントに対してチェックする必要があります。 本記事ではArmSoMハードウェア測定が行なわれず、

RK3572 DDRの設計はDRAMの構成、配線、PCBの型板およびDDRBINの調整された選択を要求します。 「LPDDR5、8 GB」だけは不十分です:ランク、パッケージ、バイトのマッピング、供給および訓練の変数は信頼できる起動に影響を与えます。 マッチングベンダーテンプレートから始めて、実際のスタックアップのタイミングとパワーコンテグを検証します。

## 1. . バスの幅、容量およびトポロジー {#1-bus-width-capacity-and-topology}

| アイテム | 条件 |
|---|---|
| コントローラー | 32ビット; 1チャンネル; ≤4ランク; ≤16 GB |
| LPDDR4 / LPDDR4X | ≤4266 MT/s |
| LPDDR5 / LPDDR5X | ≤5500 MT/s |
| LPDDR4 / LPDDR4X, V1.1 | R17 は 2 つのランクと支えないです |

制限は、すべての容量、パッケージ、およびランクの組み合わせを検証しません。参照描画の「64ビットDRAM」は、メモリパッケージの構成と接続スキームを説明しています。RK3572コントローラ64ビットは作成しません。 2 デバイス参照は等しい容量を必要とします。 テンプレートとDDRBINに、部品、パッケージ、CS組織をマッチさせます。

[![32ビットDRAMとのポイントツーポイント接続](/assets/rk3572-hardware-20261119/guide-en-2-11.webp)](/assets/rk3572-hardware-20261119/guide-en-2-11.webp)

※32ビットDRAM*とのポイントツーポイント接続

[![代替DRAMパッケージトポロジ](/assets/rk3572-hardware-20261119/guide-en-2-12.webp)](/assets/rk3572-hardware-20261119/guide-en-2-12.webp)

*代替DRAMパッケージトポロジ*

## 2. . どの信号が交換されるか {#2-which-signals-may-be-swapped}

| アイテム | 条件 |
|---|---|
| バイトレーン | バイト 0↔1 と バイト 2↔3 だけ; クロスグループスワップなし |
| DQ | バイト内でスワップする;マッピングを記録する |
| DM / CLK / CS / WCK / DQS | 任意のDQスタイルのスワップを適用するしないでください |
| CA_A0–CA_A5 | グループ内でスワップ可能。CA_A6は除外されます |
| 4 ランク | ランク全体で一貫したマッピングをキープ |

## 3. . 供給とZQ:DRAMからSoCを区別 {#3-supplies-and-zq-distinguish-soc-from-dram}

| ノード | LPDDR4 | LPDDR4X | LPDDR5 / 5X |
|---|---|---|---|
| ドラム VDD1 | 1.8 V | 1.8 V | 1.8 V |
| ドラム VDD2/VDD2H | 1.1 V | 1.1 V | 1.05 V |
| ドラム VDD2L | — | — | 0.9 / 1.05 V |
| ドラム VDDQ | 1.1 V | 0.6 V | 0.5 V |
| フィフ・ヴダック/CKVDDQ | 0.75 V | 0.6 V | 0.5 V |
| フィフ・ヴダック | 1.1 V | 1.1 V | 1.05 V |

表は、ガイドの供給例を反映しています。選択したDRAMデータシートは、そのデバイスに対して権限を付与します。 SoC ZQは120Ω、1%から DDRPHY_VDDQ_S0 . . . DRAM ZQは240Ω、1%を使用します: VDD2 のための LPDDR4 と VDDQ のための LPDDR4X/LPDDR5. LPDDR4 ODT_CA 接続する VDD2 . . . 抵抗と宛先ネットの両方をチェックします。2つのZQ回路は同一ではありません。

[![RK3572 DDR ZQピン](/assets/rk3572-hardware-20261119/guide-en-2-9.webp)](/assets/rk3572-hardware-20261119/guide-en-2-9.webp)

*RK3572 DDR ZQピン*

[![DRAM ZQとODTのリファレンス](/assets/rk3572-hardware-20261119/guide-en-2-10.webp)](/assets/rk3572-hardware-20261119/guide-en-2-10.webp)

※DRAM ZQ、ODT参照*

## 4. . LPDDR5 CK、WCKおよびRDQS {#4-lpddr5-ck-wck-and-rdqs}

LPDDR5は、データクロックWCKからコマンドクロックCKを分離し、2〜4回CKで実行できます。RDQSも読みます。 ルーティンググループ、遅延マッチング、トレーニングは、LPDDR4ルールを継承するのではなく、このアーキテクチャに従う必要があります。 DDRPHY_VDDQHは、低電力保持状態に依って必要です。他の供給を外す前に、自己リフレッシュと再開を確認します。

## 5. .. PCBインピーダンスと遅延マッチング {#5-pcb-impedance-and-delay-matching}

| アイテム | 条件 |
|---|---|
| DQ / DM / CA | 40～45Ω ±10%; 40Ω以上 |
| CLK / DQS / WCK | 90Ω差動±10% |
| DQ/DM ↔ DQS/WCK | ≤45 ps/≤90 ミル |
| CA/Control ⇔ CLK(コントロール) | ≤45 ps/≤90 ミル |
| 対面スキュー | ≤1 ps/≤5 mil |
| LPDDR5:DQS/WCK ↔ CLK | ≤130 ps/≤550 ミル |
| LPDDR4:DQS ↔ CLK | ≤90 ps/≤410 ミル |

ガイドはpsとmilの制約をリストします。それらは普遍的な変換因子を確立しません。 遅延は、スタックアップ、誘電およびビアスに依存します。 フライト時間をチェックする。 通常の間隔は、少なくとも2Wです。クロックやストロボが他のトレースと異なるトレースを優先的に使用する必要があります。 3W、2W 最小限に。 S を間隔をあけている Serpentine は少なくとも 3W です; しっかりと詰められた meanders はタイミングの分析のための代りではないです。

[![サーペンタインスパッシング制約](/assets/rk3572-hardware-20261119/guide-en-3-113.webp)](/assets/rk3572-hardware-20261119/guide-en-3-113.webp)

*蛇口の間隔制約*

## 6. .. 参照平面、によるリターンおよび力の完全性 {#6-reference-planes-return-vias-and-power-integrity}

[![レイヤー遷移付近で戻ります](/assets/rk3572-hardware-20261119/guide-en-3-109.webp)](/assets/rk3572-hardware-20261119/guide-en-3-109.webp)

*レイヤートランジション付近での戻り*

[![信号と戻り込みの配置](/assets/rk3572-hardware-20261119/guide-en-3-110.webp)](/assets/rk3572-hardware-20261119/guide-en-3-110.webp)

*サイン・返却・手配*

レイヤートランジションでは、ガイドは中心から中心までの距離を制限し、25ミルに渡る距離を移動します。 隣接したリターンパス、連続的な地上の参照および少なくとも12ミルを跡から参照平面の端に提供して下さい。 DRAM グラウンドピンあたり最低 0.8 地面を経由してチェックします。 間隔を通した時計の接地ガードは400ミル以上です。 パッドで未使用の除去は、製造と信頼性の制約を引き続き尊重しなければなりません。

| レール | 100 kHz–30 MHz | 30–100 MHz |
|---|---|---|
| LPDDR4X VDD2/VDDQ;LPDDR5 VDDQ/VDD2H | ≤0.03 Ω | ≤0.04 Ω |
| LPDDR5 VDD2L | ≤0.075 Ω | ≤0.08 Ω |

パッケージ、デカップリングおよびPCBのシミュレーションとこれらのPDNターゲットを評価して下さい。 力面を重くしないで、密な信号を通す。 コンデンサーは、短距離でパスを返します。0603/0805 コンデンサの電源/地上を経由して2つ以上呼び出します。 ファーストボードのテストは、冷間開始、繰り返しリセット、容量検出、メモリストレス、温度変化および中断/再開をカバーする必要があります。 ワン成功したブートはDDR資格ではありません。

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
