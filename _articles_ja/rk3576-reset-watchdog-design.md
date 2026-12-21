---
title: RK3576のリセット設計:NPOR、RK806S-5、watchdogおよび熱操業停止
description: リセットネットは、SOC、PMIC、watchdog、温度保護を接続します。 方向、電圧ドメイン、低パルス持続時間、および総ネットキャパシタンスを見直し、リセットボタンを追加するのではなく、します。
excerpt: リセットネットは、SOC、PMIC、watchdog、温度保護を接続します。 方向、電圧ドメイン、低パルス持続時間、および総ネットキャパシタンスを見直し、リセットボタンを追加するのではなく、します。
translation_key: rk3576-reset-watchdog-design
slug: rk3576-reset-watchdog-design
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
image: /assets/rk3576-hardware-series/rk3576-en-p26.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# RK3576のリセット設計:NPOR、RK806S-5、watchdogおよび熱操業停止

リセットネットは、SOC、PMIC、watchdog、温度保護を接続します。 方向、電圧ドメイン、低パルス持続時間、および総ネットキャパシタンスを見直し、リセットボタンを追加するのではなく、します。

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1.2; §2.2.3

## NPORのタイミング {#npor-timing}

NPOR(Pin W28)は、活動的に低くなります。 ソースは、24MHzの少なくとも100サイクルを指し、「少なくとも4μs」を固定する。 100/24MHz≈4.167μs 以来、100 サイクルの要件を保持します。 4μs は近似であり、正確な 4.000μs パルスは 100 サイクルを提供していません。 最終レールの安定化からRESET_Lリリースまでの≥1ms間隔は別の起動条件です。

## RESETBがその役割を変えた {#resetb-changes-its-role}

初期の電源-RK806S-5は、RESETBを低く保持し、レールと遅延が有効になった後に解放します。外部プルアップはネットを上げます。 動作中、または睡眠中にRESETBを低く引き出すと、PMICを再起動し、シーケンシングを繰り返す。 RESET_L を PMUIO0_VCC1V8 まで引きて下さい。 参照はリセットネットで100nFを使用しますが、PMICは総容量≤0.3μFを必要とします。各ブランチにコンデンサーを蓄積しません。

## Watchdogおよび熱保護 {#watchdog-and-thermal-protection}

TSADC1は6つのチャネルを持っています。 設定した閾値では、内部のTSADC_SHUTを介してCRUを信号し、TSADC_CTRL_M0を低速運転することができます。 外部の watchdog は、そのネットに接続されていると、コンセプションを避けるためにオープンドレイン出力が必要です。 リセット、レールの再起動、UARTログを一緒に保存します。 BSPのしきい値、watchdogのルーティングと回復ポリシーを確認してください。 統一された普遍的な温度のしきい値が供給されません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | 価値または純 | レビューノート |
| --- | --- | --- |
| 外部リセット | NPOR / W28 | 活動的な低;少なくとも100×24MHzの期間 |
| プルアップレール | PMUIO0_VCC1V8 | 任意に3.3Vを使用しないでください |
| 総純容量 | ≤0.3μF | SoC、PMIC、外部リセットブランチを含める |

## 参照回路および図 {#reference-circuits-and-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576の設計ガイドの参照・2-4](/assets/rk3576-hardware-series/rk3576-en-p26.webp)](/assets/rk3576-hardware-series/rk3576-en-p26.webp)

英語オリジナル・PDF 26・2-4

## ArmSoM製品開発パス {#armsom-products-and-development-path}

CM5は、カスタムキャリアに統合コンピューティングをもたらします。 Sige5は、初期のLinuxと周辺評価をサポートしています。 SoCインターフェース機能では製品が露出するわけではありません。 購入やレイアウト前にコネクタ、ボードリビジョン、システムイメージをチェックします。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## シリーズ読書注文 {#series-reading-order}

- [RK3576 ハードウェア設計シリーズ:最小システムから DDR および USB](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 最小システム: 回路図のレビューから再現可能な最初のブートまで](/ja/articles/rk3576-hardware-bringup/)
- [RK3576時計設計:24MHzクリスタル、32kHzスタンバイと周辺クロック](/ja/articles/rk3576-clock-circuit-design/)
- [RK3576 ブートおよびデバッグの設計: ストラップ、Maskrom、UART および JTAG](/ja/articles/rk3576-boot-debug-design/)
- [RK3576 レールとデカップリング: CPU、GPU、NPU、および LOGIC の供給計画](/ja/articles/rk3576-power-domain-design/)
- [RK3576およびRK806S-5: PMICの選択、制御ピンおよびフィードバック](/ja/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 電源シーケンスとスタンバイ: リセット、保持レールおよびウェイク パス](/ja/articles/rk3576-power-sequencing-standby/)
- [RK3576 DDR 回路と電源: LPDDR4、LPDDR4X、および LPDDR5](/ja/articles/rk3576-ddr-circuit-power/)
- [RK3576 DDR PCB 配線: インピーダンス、長さ、リターン パス、および PDN](/ja/articles/rk3576-ddr-pcb-routing/)
- [RK3576 USB および Type-C ハードウェア補足: 多重化、回復、保護](/ja/articles/168-rockchip-rk3576-usb/)
