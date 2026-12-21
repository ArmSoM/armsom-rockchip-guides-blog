---
title: RK3576レールとデカップリング:CPU、GPU、NPU、およびLOGIC供給計画
description: 電源レールの電圧、過渡電流、デカップリング部品の配置、待機状態を併せて確認します。以下の値はリファレンス設計またはベンダーの例に基づきます。CM5 の入力仕様でも、ArmSoM が測定した消費電力でもありません。
excerpt: 電源レールの電圧、過渡電流、デカップリング部品の配置、待機状態を併せて確認します。以下の値はリファレンス設計またはベンダーの例に基づきます。CM5 の入力仕様でも、ArmSoM が測定した消費電力でもありません。
translation_key: rk3576-power-domain-design
slug: rk3576-power-domain-design
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- ハードウェア設計
- CM5
- Sige5
image: /assets/rk3576-hardware-series/rk3576-en-p77.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# RK3576レールとデカップリング:CPU、GPU、NPU、およびLOGIC供給計画

電源レールの電圧、過渡電流、デカップリング部品の配置、待機状態を併せて確認します。以下の値はリファレンス設計またはベンダーの例に基づきます。CM5 の入力仕様でも、ArmSoM が測定した消費電力でもありません。

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.2.1–2.2.4

## アプリケーション名からレールを無効にしないでください {#do-not-disable-rails-merely-from-the-application-name}

初期起動時にAIのワークロードなしでもNPUの電源が必要です。ガイドは条件付きGPUシャットダウンを許可します。 ブート媒体は要求されたIO柵を定める:eMMC/FSPI0使用VCCIO0、SDMMC0/FSPI1_M0使用VCCIO1のFSPI1_M1の使用VCCIO3およびUFSはまたVCCIO7の振動子およびPHYの供給を要求します。 PMUIO0/1 は必須項目です。 他の柵は満たされる完全なシーケンシング、ウェイクおよび周辺条件とだけ無効にすることができます。

## コンデンサは負荷に従わなければなりません {#capacitors-must-serve-the-load}

トータル・ビッグコアキャパシタンスは、130μF以上のと、コアキャパシタンス88μFを超える必要があります。 GPUの主デカップリングは66μF、NPU 90μFおよびLOGICの合計88μFを超過します。 近接のSoCデカップリングからのPMICの出力容量を区別して下さい;調整装置のほかに全キャパシタンスを置いて下さい。 DCバイアスの劣化、ループ、過渡、プロービングを評価します。 LOGIC_MEMは、通常、LOGICを共有します。 別の電力もDVFSソフトウェアのレビューを必要とします。

## モジュールがボードの電源にピークを要しないで下さい {#do-not-sum-module-peaks-into-board-power}

Vendorテーブル2-19は、安定した動作の15分後にヒートシンクなしでベアボード上の25°Cで別々の極端なモジュールのワークロードを記録します。 エントリーは、同時全ボードのワークロードではありません。 実際の同時ワークロードの測定、ピーク電流の区別、持続電流および入力電力を追加します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | 価値または純 | レビューノート |
| --- | --- | --- |
| 大きい CPU | BUCK1; >4A; >130μF | デフォルトの参照電圧 0.85V |
| リトルCPU | BUCK3; >2A; >88μF | 総デカップリング |
| グラフィック | BUCK5; 3A; >66μF | SoC付近のメインデコープ |
| NPU | BUCK2; >4A; >90μF | AIが未使用時に起動電力を省略しないでください |
| トピック | BUCK7; >2A; >88μF | LOGIC_MEM共有を一貫して維持する |

## 参照回路および図 {#reference-circuits-and-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576の設計ガイドの参照・-53](/assets/rk3576-hardware-series/rk3576-en-p77.webp)](/assets/rk3576-hardware-series/rk3576-en-p77.webp)

オリジナル・PDF 77・2-53

## ArmSoM製品開発パス {#armsom-products-and-development-path}

CM5は、カスタムキャリアに統合コンピューティングをもたらします。 Sige5は、初期のLinuxと周辺評価をサポートしています。 SoCインターフェース機能では製品が露出するわけではありません。 購入やレイアウト前にコネクタ、ボードリビジョン、システムイメージをチェックします。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## シリーズ読書注文 {#series-reading-order}

- [RK3576 ハードウェア設計シリーズ:最小システムから DDR および USB](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 最小システム: 回路図のレビューから再現可能な最初のブートまで](/ja/articles/rk3576-hardware-bringup/)
- [RK3576時計設計:24MHzクリスタル、32kHzスタンバイと周辺クロック](/ja/articles/rk3576-clock-circuit-design/)
- [RK3576 リセット設計: NPOR、RK806S-5、ウォッチドッグおよびサーマルシャットダウン](/ja/articles/rk3576-reset-watchdog-design/)
- [RK3576 ブートおよびデバッグの設計: ストラップ、Maskrom、UART および JTAG](/ja/articles/rk3576-boot-debug-design/)
- [RK3576およびRK806S-5: PMICの選択、制御ピンおよびフィードバック](/ja/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 電源シーケンスとスタンバイ: リセット、保持レールおよびウェイク パス](/ja/articles/rk3576-power-sequencing-standby/)
- [RK3576 DDR 回路と電源: LPDDR4、LPDDR4X、および LPDDR5](/ja/articles/rk3576-ddr-circuit-power/)
- [RK3576 DDR PCB 配線: インピーダンス、長さ、リターン パス、および PDN](/ja/articles/rk3576-ddr-pcb-routing/)
- [RK3576 USB および Type-C ハードウェア補足: 多重化、回復、保護](/ja/articles/168-rockchip-rk3576-usb/)
