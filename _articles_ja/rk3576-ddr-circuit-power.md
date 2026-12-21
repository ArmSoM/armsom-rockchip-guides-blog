---
title: RK3576 DDR回路と電力:LPDDR4、LPDDR4XおよびLPDDR5
description: DDRの互換性はパッケージよりも多くを含みます。 メモリとPHYの供給、ZQ、信号の割り当て、スタンバイおよびファームウェアを一致させて下さい。 表は、ソースの典型的な値を保持し、PHY から DRAM を分離し、LPDDR4 の 1.1V と PHY の 0.61V 間の混乱を防ぎます。
excerpt: DDRの互換性はパッケージよりも多くを含みます。 メモリとPHYの供給、ZQ、信号の割り当て、スタンバイおよびファームウェアを一致させて下さい。 表は、ソースの典型的な値を保持し、PHY から DRAM を分離し、LPDDR4 の 1.1V と PHY の 0.61V 間の混乱を防ぎます。
translation_key: rk3576-ddr-circuit-power
slug: rk3576-ddr-circuit-power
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
image: /assets/rk3576-hardware-series/rk3576-en-p36.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# RK3576 DDR回路と電力:LPDDR4、LPDDR4XおよびLPDDR5

DDRの互換性はパッケージよりも多くを含みます。 メモリとPHYの供給、ZQ、信号の割り当て、スタンバイおよびファームウェアを一致させて下さい。 表は、ソースの典型的な値を保持し、PHY から DRAM を分離し、LPDDR4 の 1.1V と PHY の 0.61V 間の混乱を防ぎます。

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1.7

## インターフェイスと容量の境界 {#interface-and-capacity-boundaries}

RK3576は、32ビットの合計で2つの16ビットチャネルでLPDDR4/4X/5をサポートしています。 8GB/チャンネルと16GBの合計は、すべてのCM5またはSige5 SKUではなく、SoCアドレスを記述します。 DQ/CAを任意に交換しないでください。 テンプレートとテーブル2-4に対するレビューピン。 LPDDR5は2×または4×CKでWCKを導入しています。 LPDDR4 CKEと他の割付けは、単に再使用することはできません。

## ZQとPMICの分岐器 {#zq-and-pmic-dividers}

PHY ZQは240Ω、1%からDDRPHY_VDDQ_S0を使用します。 LPDDR4X/5メモリZQは、そのドメインに接続しますが、LPDDR4 ZQはVDD2_DDR_S3に接続します。 LPDDR4/4X ODT_CAはVDD2_DDR_S3に接続します。 メモリを選択した後、RK806S-5 FB6(Pin31)のディバイダーをVDDQ_DDR_S0およびFB9(Pin66)でVDD2_DDR_S3にチェックします。 典型的な値は、メモリ許容値やシーケンシング要件を置き換えません。

## ポップアップオプションとスタンバイ {#population-options-and-standby}

RK3576_Template_LP4XD200P132SD6_24X34_2133MHzでは、低スタンバイパワーLPDDR4はQ3800/Q3801/R3810/R3811/C3845およびomits R3805/R3807を使用します。 代替LPDDR4オプションはR3805を使用します。 LPDDR4XはR3807を使用し、対応する緑色のボックス回路を省略します。 これらの参照は、任意のCM5キャリアの変更ではなく、そのテンプレートにのみ属します。 DDRPHY_CKE_VDDQをスタンバイで保持し、各レールをメモリーのJEDECシーケンスから確認します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | 価値または純 | レビューノート |
| --- | --- | --- |
| ドラム VDD1 | 1.8 / 1.8 / 1.8V | 注文全体: LPDDR4/4X/5 |
| ドラム VDD2/VDD2H | 1.1 / 1.1 / 1.05V | LPDDR5は、VDD2L=0.9Vをさらに使用しています |
| ドラム VDDQ | 1.1 / 0.61 / 0.51V | PHYレールと混同しないでください |
| フィフ・ヴダック/CK_VDDQ | 0.61 / 0.61 / 0.51V | 典型的な |
| フィジス CKE_VDDQ | 1.1 / 1.1 / 1.05V | スタンバイで保持 |
| フィフティングDVDD / PLL_DVDD | 0.75–0.85V | PLL_AVDD1V8=1.8V |

## 参照回路および図 {#reference-circuits-and-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576の設計ガイドの参照・2-13](/assets/rk3576-hardware-series/rk3576-en-p36.webp)](/assets/rk3576-hardware-series/rk3576-en-p36.webp)

オリジナル・PDF 36・2-13

[![RK3576の設計ガイドの参照・2-15](/assets/rk3576-hardware-series/rk3576-en-p37.webp)](/assets/rk3576-hardware-series/rk3576-en-p37.webp)

オリジナル・PDF 37・2-15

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
- [RK3576 レールとデカップリング: CPU、GPU、NPU、および LOGIC の供給計画](/ja/articles/rk3576-power-domain-design/)
- [RK3576およびRK806S-5: PMICの選択、制御ピンおよびフィードバック](/ja/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 電源シーケンスとスタンバイ: リセット、保持レールおよびウェイク パス](/ja/articles/rk3576-power-sequencing-standby/)
- [RK3576 DDR PCB 配線: インピーダンス、長さ、リターン パス、および PDN](/ja/articles/rk3576-ddr-pcb-routing/)
- [RK3576 USB および Type-C ハードウェア補足: 多重化、回復、保護](/ja/articles/168-rockchip-rk3576-usb/)
