---
title: RK3572の貯蔵およびブート:eMMC、UFSおよびFSPIの配線および力
description: RK3572 eMMC、UFSおよびFSPI:ブートの限界、供給、電圧ドメイン、配線およびPCBは点検します。
excerpt: RK3572 eMMC、UFSおよびFSPI:ブートの限界、供給、電圧ドメイン、配線およびPCBは点検します。
translation_key: rk3572-storage-boot-design
slug: rk3572-storage-boot-design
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
image: /assets/rk3572-hardware-20261119/guide-en-2-22.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## 利用条件 {#applicability}

このガイドでは、ArmSoM Zero5プロジェクトでRK3572ボードの設計と評価をサポートしています。 RK3572ハードウェア設計ガイドV1.1と付属のハードウェアパッケージを使用しています。 SoC インターフェイスは必ずしもボードに露出されていない。 最終的な Zero5 構成、オペレーティングシステム、カーネルのバージョンは、特定のハードウェアリビジョンのドキュメントに対してチェックする必要があります。 本記事ではArmSoMハードウェア測定が行なわれず、

RK3572 の eMMC、UFS または SPI フラッシュの選択は、BootROM のアクセス、コントローラーの機能、I/O 電圧、ピン 多重化および PCB の制約を一緒に点検することを要求します。 特に、ホスト速度から UFS デバイスリビジョンを区別します。新しいデバイスは、RK3572 UFS 2.0 コントローラーをアップグレードしません。

## 1. . ストレージパスを選択する {#1-choosing-a-storage-path}

| アイテム | 設計要件 |
|---|---|
| eMMC | eMMC 5.1; HS400 高められたストロボ/HS400/HS200/DDR50;1/4/8ビット |
| UFS | UFS 2.0 ホスト、2レーン、5.8 Gbit/s/lane; 互換デバイスはホスト限定のまま |
| FSPI0 | eMMCピンをシェアする。 VCCIO0は1.8 Vです |
| FSPI1 | M0 は VCCIO1 を使用します; M1 は VCCIO4 を使用します; 一貫して全ドメインを構成します |

SDKファイルシステムサポートは、直接BootROMサポートを確立しません。 PCIe SSDシステムディスクは、サポートされているブートメディアからブートローダを要求します。 ブート ADC 選択とブートローダの実装はパスを決定します。 保存するUSB DRD0プログラミングは、完全に保守のための健全なストレージに依存するよりもむしろ保存します。

## 2. . eMMC:CMD、D0、CLKおよびストロボ {#2-emmc-cmd-d0-clk-and-strb}

[![eMMC 参照の関係](/assets/rk3572-hardware-20261119/guide-en-2-18.webp)](/assets/rk3572-hardware-20261119/guide-en-2-18.webp)

*eMMC 参照関係*

| アイテム | 設計要件 |
|---|---|
| CMD | 外部10kΩプルアップ |
| D0 | 10 kΩのプルアップを予約します。他のデータラインの内部プルアップの参照を確認してください |
| CLK | SoCの0Ωシリーズ; 10 pFをeMMCの近くで地面に予約して下さい |
| STRB | eMMC付近の0Ω; 47kΩプルダウンを予約 |
| RST_n | 参照のデフォルトはCMDの調整と接続されません;ハードウェアリセットは点検された引き、0のΩおよび100 nFを必要とします |

eMMCおよびFSPI0は電圧ドメインを共有します。 3.3 V対応フラッシュは、VCCIO0を3.3 Vに変更する正当化していません。 容量、HS400および高められたストロボの可用性は装置およびBSPによってまた決まります。 遅いモードでの起動が成功すると、ターゲット高速モードが検証されません。

## 3. . UFSの互換性と供給 {#3-ufs-compatibility-and-supplies}

ガイドは、UFS 2.0/2.1/2.2/3.0/3.1 デバイス用の接続オプションを UFS 4.0 ではなくリストします。 RSTNおよびREFCLKのためのVCCIO7は1.2 Vです。 0.85 Vと1.8 V、SoC VCCIO7、および装置VCC/VCCQ/VCCQ2のPHYは個々の点検を必要とする別の網です。

| UFS装置 | VCC | VCCQ | VCCQ2 |
|---|---|---|---|
| 2.0 | 3.3 V | 1.2 V | 1.8 V |
| 2.1 / 2.2 | 3.3 V | — | 1.8 V |
| 3.0 / 3.1 | 2.5 / 3.3 V | 1.2 V | — |

[![UFS I/O および供給ドメイン](/assets/rk3572-hardware-20261119/guide-en-2-20.webp)](/assets/rk3572-hardware-20261119/guide-en-2-20.webp)

※UFS I/O および供給ドメイン*

[![UFS 参照接続](/assets/rk3572-hardware-20261119/guide-en-2-22.webp)](/assets/rk3572-hardware-20261119/guide-en-2-22.webp)

*UFS参照接続*

TX/RXは直接接続します。 REFCLK は SoC 側 0 Ω抵抗器と予約済みデバイス側のシャウントコンデンサを使用しています。RSTN は、予約済み 1 nF コンデンサと直接接続します。 参照はUFS 0.85 V、そして1.8 V、それからVCCIO7を開始します。 装置をVCCQ2/VCCQ要求に応じて、VCCIO7の前にVCCと加えて下さい。 デバイスデータシートやJEDECのタイミングの要件も適用します。 未使用の UFS については、専用の PHY の供給とソフトウェア ノードのガイドに従ってください。非強力なデバイスは、有意なリンク テストではありません。

## 4. . FSPI:チップ選択のプルアップを省略しないでください {#4-fspi-do-not-omit-chip-select-pull-ups}

[![FSPI0 4ビット参照](/assets/rk3572-hardware-20261119/guide-en-2-24.webp)](/assets/rk3572-hardware-20261119/guide-en-2-24.webp)

※FSPI0 4ビット参照*

[![FSPI1 4ビット参照](/assets/rk3572-hardware-20261119/guide-en-2-25.webp)](/assets/rk3572-hardware-20261119/guide-en-2-25.webp)

※FSPI1 4ビット参照*

FSPI1 M0 と M1 は、コントローラーを 1 つの互換ピン ルートで、2 つのコントローラーではなく、別のピン ルートです。 FSPI0チップセレクトには内部プルアップが搭載されています。FSPI1チップは、デフォルトで高いインピーダンスを選択し、フラッシュ付近の外部2.2kΩプルアップが必要です。CS1/RSTマルチプレックスのレビューを含みます。 単一ビットモードで4ビットインターフェイスを使用する場合は、D2/D3で10kΩを合わせます。 SOCでCLK 0Ω抵抗器を装着し、8ビットDQSではフラッシュ付近の0Ω位を置く。

## 5. .. PCBおよび検証 {#5-pcb-and-validation}

| アイテム | eMMC | UFS |
|---|---|---|
| インピーダンス | 50 Ω ±10% | 100Ω差動±10% |
| スキー | CLK/データ <20 ps / 120 mil | ペアの中で <1 ps / 6 mil; ペア間 <16 ps / 100 mil |
| タイトル | <3.5インチ | <4 インチ |
| 信号ビアス | ≤2 | ≤2 |
| 帰り道の間隔 | ≤30ミル | ≤25ミル |

UFS は、4W と 5W を他の信号からペアリングします。地上ガード REFCLK は、400 マイルを超える間隔で間隔をあけます。 eMMCの通常の間隔は少なくとも2W、好ましく時計のまわりの3Wです。 記録装置の同一性、交渉されたモード、読まれた/書き換えの間違い、支えられた積み荷および力の損失の回復結果。 スループットは容量、ファームウェアおよびテスト条件を必要とします;インターフェイス率はファイル転送速度ではないです。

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
