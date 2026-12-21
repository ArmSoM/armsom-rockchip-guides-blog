---
title: 'RK3308 力および DDR: 柵、スタンバイおよび S の変形'
description: 'RK3308 力および DDR: 柵、スタンバイおよび S の変形。 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。'
excerpt: 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
translation_key: rk3308-power-ddr-hardware-design
slug: rk3308-power-ddr-hardware-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- P2pro
tags:
- RK3308
- ハードウェア設計
- ArmSoM
image: /assets/localized/figures/en/fd38e082e1b92bb7e1d3.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3308 力および DDR: 柵、スタンバイおよび S の変形

RK3308ハードウェア設計ガイドV1.0(2018-09-14)に基づいて、2023 V1.1の互換性ノートを使用して、バリアント境界を特定します。 P2 Pro は RK3308B-S を使用します。歴史的な参照は、ボードのデザインを置き換えません。 このページの翻訳は、ページごとの完全ではありません。 ソース値はArmSoM測定ではありません。 実際のインターフェース、SDK/BSP、カーネル、ファームウェアを基板のリビジョンにチェックします。

**RK3308硬件设计指南_V1.0_20180914.pdf** ·§2.1.6;§2.2; 互換性V1.1

## DDRとパワーは、バリアントに依存します {#ddr-and-power-depend-on-the-variant}

オリジナル RK3308 支援サービス DDR3/DDR3L/DDR2/LPDDR2 16bit チャンネルで、最大 512MB; RK3308G 統合する 64MB DDR2. LPDDR2 必須条件 1.8V 前後に上昇する 1.2V . . . ガイドリストまで 800MHz のための DDR3 /3Lおよび 533MHz のための DDR2/LPDDR2 . . . これらは、P2 ProのインストールされたメモリまたはDDR周波数ではなく、歴史的なプラットフォームリファレンスです。

## CPU の供給およびアナログの星は明瞭にパスを置いて下さい {#keep-cpu-supply-and-analog-star-paths-distinct}

古い離散参照は4つのバックスと1つのLDOを使用します。 CPU VDD_COREはDVFSをサポートしています。 バックを交換するとき、ガイドは1.5〜2A機能と任意のPWMネットワークの変更なしで0.6Vフィードバックリファレンスをお勧めします。 VDD_LOG と VDD_1V0 は、マージCPU の電力を正規化しないビーズを介して結合されます。 アナログ3.3Vをバックソースからルートし、アナログ1.8Vは、ローノイズLDOソースから別々の星ブランチとして、これらのパスでWi-Fi負荷電流を回避します。 PMIC_SLEEPは、常にオンと切り替え可能なドメインを分離します。CPUでPLL電源をオフにしないでください。

## より新しい違いに対する古い参照を見直します {#review-old-references-against-the-newer-differences}

2018 RK816-3スキームは、外部の32.768kHzクリスタルが必要です。 プローブCLK32K:通常のプローブでクリスタルに触れると、振動を停止する場合があります。 2023 の互換性ノートは、RK816B-3 GF から SMIC S のため、供給および駆動強度の変更とともに、RK816B-6 を区別します。完全なサフィックスで選択します。 古いEVB電流測定はCPU 1.3GHz、DDR 589MHz、20MHzのオシロスコープ帯域幅と指定されたオーディオ/Wi-Fiワークロード、P2 Pro条件ではありません。 起動、電圧移行、音声ノイズ、再開、ボードのリビジョンと測定条件の有効化

## RK3308 EVBピーク電流とテスト条件 {#rk3308-evb-peak-current-and-test-conditions}

| ネットショップ | 電圧/V | ピーク電流/ mA |
| --- | --- | --- |
| VDD_CORE | 0.95–1.34 | 1055 |
| VDD_LOG | 1.04 | 204 |
| VDD_1V0 | 1.04 | 9.8 |
| VCC_DDR | 1.5 | 289 |
| VCC_1V8 | 1.8 | 83.8 |
| VCC_IO(WiFi含む) | 3.3 | 709 |

ソース:テーブル2〜9、PDF31。 ベンダーRK3308 EVB、1.3GHz、589MHz、20MHzに限られるオシロスコープの帯域幅で固定されるDDRまでのCPU。 メモリストレステストと6マイクロホンモニタリングアルゴリズムを、WiFi経由で同時オンライン音楽で使用。 ソースは、データ参照のみを呼び出します。 古いEVB電流、DDR電圧または最大周波数をP2 Pro RK3308B-Sに直接転送しないでください。最初に正確なコンポーネント、電源設計、ソフトウェア、およびワークロードを確認します。

## ソース図とレビューページ {#source-figures-and-review-pages}

中国語のみのオリジナルは、このバッチでご利用いただけます。 同じソースイメージを4言語で使用し、図文を保持する。画像ラベルは翻訳されていない。 編集可能。 ページの数字は、物理的なPDFページです。

[![RK3308 パワーと DDR: レール, スタンバイと S のバリエーション · PDF 19](/assets/localized/figures/en/fd38e082e1b92bb7e1d3.webp)](/assets/localized/figures/en/fd38e082e1b92bb7e1d3.webp)

PDF 19 データシート

[![RK3308 パワーと DDR: レール, スタンバイと S のバリエーション · PDF 22](/assets/localized/figures/en/b7d45fe279bbd4fa9d01.webp)](/assets/localized/figures/en/b7d45fe279bbd4fa9d01.webp)

PDF 22 データシート

[![RK3308 パワーと DDR: レール, スタンバイと S のバリエーション · PDF 25](/assets/localized/figures/en/f27e8b62b883a0e1fc47.webp)](/assets/localized/figures/en/f27e8b62b883a0e1fc47.webp)

PDF 25 データシート

[![RK3308 パワーと DDR: レール, スタンバイと S のバリエーション · PDF 27](/assets/localized/figures/en/a8f7bbe42a5b601e0abc.webp)](/assets/localized/figures/en/a8f7bbe42a5b601e0abc.webp)

PDF 71 データシート

[![RK3308 パワーと DDR: レール, スタンバイと S のバリエーション · PDF 29](/assets/localized/figures/en/8871130bc5e39bc66653.webp)](/assets/localized/figures/en/8871130bc5e39bc66653.webp)

PDF 29 データシート

## ArmSoM製品とドキュメント {#armsom-products-and-documentation}

- [ArmSoM P2 Pro](https://www.armsom.org/product-page/p2pro)・[P2 Pro Docs](https://docs.armsom.org/armsom-p2pro)

## 続きを読みます {#continue-reading}

- [シリーズ内容](/ja/articles/rk3308-hardware-design-series/)
- [RK3308 起動とストレージ:クロック、FLASH_SEL と回復](/ja/articles/rk3308-clock-boot-storage-design/)
- [RK3308 マイク配列:アナログ、I2S、PDM、ループバック](/ja/articles/rk3308-audio-array-hardware-design/)
- [RK3308周辺機器:USB、RMII、ディスプレイ、デバッグ](/ja/articles/rk3308-usb-network-peripheral-design/)
- [RK3308 熱、ESDおよび生産レビュー](/ja/articles/rk3308-thermal-esd-production-design/)
