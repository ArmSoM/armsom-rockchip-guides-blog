---
title: RK3576時計の設計:24MHzの水晶、32kHzスタンバイおよび周辺クロック
description: クロック障害は、起動、USB、ウェイクアップ障害を引き起こす可能性があります。 視認振動子の回路、精度、出力電圧、およびスタンバイでアクティブのままのソース; 24MHzクリスタル単独の存在は不十分です。
excerpt: クロック障害は、起動、USB、ウェイクアップ障害を引き起こす可能性があります。 視認振動子の回路、精度、出力電圧、およびスタンバイでアクティブのままのソース; 24MHzクリスタル単独の存在は不十分です。
translation_key: rk3576-clock-circuit-design
slug: rk3576-clock-circuit-design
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
image: /assets/rk3576-hardware-series/rk3576-en-p23.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# RK3576時計の設計:24MHzの水晶、32kHzスタンバイおよび周辺クロック

クロック障害は、起動、USB、ウェイクアップ障害を引き起こす可能性があります。 視認振動子の回路、精度、出力電圧、およびスタンバイでアクティブのままのソース; 24MHzクリスタル単独の存在は不十分です。

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1.1

## パッシブクリスタルの周りの重要な部分 {#critical-parts-around-the-passive-crystal}

XOUT_24M のシリーズの 22Ω 抵抗は、オーバードライブを制限します。XOUT と XIN の間の 510kΩ 抵抗器を任意に変更しないでください。 水晶負荷容量CLは12pFを超過してはならない。 実際の結晶のCL1/CL2を選択し、検証します。18pFは参照設計値です。 C0G/NP0 コンデンサと 4 枚のパッドを適切に接続して使用してください。 プローブキャパシタンスは、振動を妨げることができます。

## 活動的な入力および義務の周期 {#active-input-and-duty-cycle}

参照の能動態クロックの電圧は50%の義務周期および20ppmの正確さの1.05–1.8Vです。 ガイドは、R1100を調整しながらREF_CLK0_OUT(Pin V29)で24MHzをバイパスしたことを観察します。これはユニバーサルレジスタコマンドではありません。 0.8V入力は50%のデューティサイクルに達することができないため、振動だけではコンプライアンスを実証しません。

## スタンバイと出力クロックを一緒にレビュー {#review-standby-and-output-clocks-together}

24MHzを停止する前に、PMU_PVTMまたは外部32.768kHzに切り替えて、ウェイクソースが24MHzを必要としないことを確認。 PMUIO0/1 の割込みに最低のスタンバイは頼ります。 CLK32K_IN に接続されたオープンドレイン RTC 用の GPIO 内部プルダウンを無効にします。 CLK0/1_32K_OUTは24MHz停止の後で保証されません。 カメラやイーサネットクロック出力用のピンの多重化と周辺電圧もチェックします。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | 価値または純 | レビューノート |
| --- | --- | --- |
| クリスタル許容 | ≤20ppm | 室温、供給源ごとの |
| 外的なスタンバイの時計 | 32.768kHz ±30ppm; 45〜55% | 振幅 0.7×VDD に VDD = PMUIO0 |
| 参照出力 | REF_CLK0/1/2_OUT | 12/24/25/26/27/37.125/74.25/10/20/40/50/58.5/100MHz |
| カメラクロック | CAM_CLK0/1/2_OUT | デフォルト 24MHz; 代わり 27/37.125/74.25MHz |

## 参照回路および図 {#reference-circuits-and-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576の設計ガイドの参照・2-1/2-2](/assets/rk3576-hardware-series/rk3576-en-p23.webp)](/assets/rk3576-hardware-series/rk3576-en-p23.webp)

英語オリジナル・PDF 23・2-1・2-2

## ArmSoM製品開発パス {#armsom-products-and-development-path}

CM5は、カスタムキャリアに統合コンピューティングをもたらします。 Sige5は、初期のLinuxと周辺評価をサポートしています。 SoCインターフェース機能では製品が露出するわけではありません。 購入やレイアウト前にコネクタ、ボードリビジョン、システムイメージをチェックします。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## シリーズ読書注文 {#series-reading-order}

- [RK3576 ハードウェア設計シリーズ:最小システムから DDR および USB](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 最小システム: 回路図のレビューから再現可能な最初のブートまで](/ja/articles/rk3576-hardware-bringup/)
- [RK3576 リセット設計: NPOR、RK806S-5、ウォッチドッグおよびサーマルシャットダウン](/ja/articles/rk3576-reset-watchdog-design/)
- [RK3576 ブートおよびデバッグの設計: ストラップ、Maskrom、UART および JTAG](/ja/articles/rk3576-boot-debug-design/)
- [RK3576 レールとデカップリング: CPU、GPU、NPU、および LOGIC の供給計画](/ja/articles/rk3576-power-domain-design/)
- [RK3576およびRK806S-5: PMICの選択、制御ピンおよびフィードバック](/ja/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 電源シーケンスとスタンバイ: リセット、保持レールおよびウェイク パス](/ja/articles/rk3576-power-sequencing-standby/)
- [RK3576 DDR 回路と電源: LPDDR4、LPDDR4X、および LPDDR5](/ja/articles/rk3576-ddr-circuit-power/)
- [RK3576 DDR PCB 配線: インピーダンス、長さ、リターン パス、および PDN](/ja/articles/rk3576-ddr-pcb-routing/)
- [RK3576 USB および Type-C ハードウェア補足: 多重化、回復、保護](/ja/articles/168-rockchip-rk3576-usb/)
