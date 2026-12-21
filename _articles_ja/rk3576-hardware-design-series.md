---
title: RK3576 ハードウェア設計：回路・PCB・検証の 30 テーマ
description: 回路設計、PCB レビュー、初回電源投入時の検証をつなぐ、30 テーマの学習ガイドです。
excerpt: 回路設計、PCB レビュー、初回電源投入時の検証をつなぐ、30 テーマの学習ガイドです。
translation_key: rk3576-hardware-design-series
slug: rk3576-hardware-design-series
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

# RK3576 ハードウェア設計：回路・PCB・検証の 30 テーマ

回路設計、PCB レビュー、初回電源投入時の検証をつなぐ、30 テーマの学習ガイドです。

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

## どこから始めるべきか {#where-to-start}

最初の SoC ボードの場合は、以下の順序に従います。 CM5 キャリアの場合は、最小限のシステム、ブート/デバッグ、シーケンス、USB を優先してから、モジュール コネクタと IO ボードのドキュメントに戻ります。 DDR および内部 PMIC 設計はモジュールの境界を説明するものであり、キャリア上で重複するべきではありません。

1. [RK3576 最小システム: 回路図のレビューから再現可能な最初のブートまで](/ja/articles/rk3576-hardware-bringup/)
2. [RK3576時計設計:24MHzクリスタル、32kHzスタンバイと周辺クロック](/ja/articles/rk3576-clock-circuit-design/)
3. [RK3576 リセット設計: NPOR、RK806S-5、ウォッチドッグおよびサーマルシャットダウン](/ja/articles/rk3576-reset-watchdog-design/)
4. [RK3576 ブートおよびデバッグの設計: ストラップ、Maskrom、UART および JTAG](/ja/articles/rk3576-boot-debug-design/)
5. [RK3576 レールとデカップリング: CPU、GPU、NPU、および LOGIC の供給計画](/ja/articles/rk3576-power-domain-design/)
6. [RK3576およびRK806S-5: PMICの選択、制御ピンおよびフィードバック](/ja/articles/rk3576-rk806s5-pmic-design/)
7. [RK3576 電源シーケンスとスタンバイ: リセット、保持レールおよびウェイク パス](/ja/articles/rk3576-power-sequencing-standby/)
8. [RK3576 DDR 回路と電源: LPDDR4、LPDDR4X、および LPDDR5](/ja/articles/rk3576-ddr-circuit-power/)
9. [RK3576 DDR PCB 配線: インピーダンス、長さ、リターン パス、および PDN](/ja/articles/rk3576-ddr-pcb-routing/)
10. [RK3576 USB および Type-C ハードウェア補足: 多重化、回復、保護](/ja/articles/168-rockchip-rk3576-usb/)

## パラメータと数値の使用 {#using-parameters-and-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

各記事は範囲、標準値の資格、および出典の矛盾を保持します。アドレス制限を標準の製品容量に変えたり、基準ピークを測定されたボード電力に変えたり、オプションのインターフェイスを露出コネクタに変えたりしないでください。 Sige5 評価からカスタム CM5 製品に移行する際に、SDK、ボード リビジョン、検証証拠を記録します。

[ArmSoMCM5](https://www.armsom.org/cm5) · [ArmSoMSige5](https://www.armsom.org/sige5)

## 高度なトピック: ストレージ、インターフェイス、信頼性 {#advanced-topics-storage-interfaces-and-reliability}

11. [RK3576 eMMC ハードウェア: 電源、プルアップ、HS400 配線](/ja/articles/rk3576-emmc-hardware-design/)
12. [RK3576 UFS ハードウェア: デバイスの互換性、シーケンス、および差動ルーティング](/ja/articles/rk3576-ufs-hardware-design/)
13. [RK3576 FSPI ブート ハードウェア: NOR/NAND、電圧およびチップセレクトのデフォルト](/ja/articles/rk3576-fspi-boot-hardware/)
14. [RK3576 SD カードと SDIO Wi-Fi: 電圧切り替え、電源、RF レイアウト](/ja/articles/rk3576-sdio-wifi-hardware/)
15. [RK3576 PCIe 設計: ルートコンプレックス モード、共有 PHY、エンドポイント電源](/ja/articles/rk3576-pcie-hardware-design/)
16. [RK3576 SATA ハードウェア: PHY 共有、結合、および駆動電力](/ja/articles/rk3576-sata-hardware-design/)
17. [RK3576 カメラ ハードウェア: CSI グループ化、DCPHY モードおよび電源シーケンス](/ja/articles/rk3576-camera-hardware-design/)
18. [RK3576 ディスプレイ ハードウェア: MIPI、RGB、バックライト、タッチ パワー](/ja/articles/rk3576-display-panel-hardware/)
19. [RK3576 HDMI ハードウェア: FRL/TMDS、DDC レベルと保護](/ja/articles/rk3576-hdmi-hardware-design/)
20. [RK3576 DP/eDP 設計: PHY 割り当て、AUX およびカップリングの不一致](/ja/articles/rk3576-dp-edp-hardware-design/)
21. [RK3576 オーディオ ハードウェア: SAI、PDM、ASRC およびマイク レイアウト](/ja/articles/rk3576-audio-hardware-design/)
22. [RK3576 イーサネット ハードウェア: RGMII 遅延、PHY クロックおよび保護](/ja/articles/rk3576-gmac-hardware-design/)
23. [RK3576 GPIO および SARADC: 電圧ドメイン、バックパワーおよびキー センシング](/ja/articles/rk3576-gpio-saradc-hardware/)
24. [RK3576 制御インターフェース: UART、I2C/I3C、SPI、CAN、PWM](/ja/articles/rk3576-industrial-control-interfaces/)
25. [RK3576 FlexBus および DSMC: FPGA、PSRAM およびパラレル ルーティング](/ja/articles/rk3576-flexbus-dsmc-hardware/)
26. [RK3576 PCB スタックアップとファンアウト: 6/8 層および混合ピッチ BGA](/ja/articles/rk3576-pcb-stackup-fanout/)
27. [RK3576 高速インターフェイス: インピーダンス、リターン パス、スタブ、チャネルのレビュー](/ja/articles/rk3576-high-speed-interface-design/)
28. [RK3576 パワー PCB および PDN: RK806S-5、フィードバックおよび高電流ループ](/ja/articles/rk3576-power-pcb-pdn-design/)
29. [RK3576 熱設計: 熱抵抗、PCB の伝導、持続負荷](/ja/articles/rk3576-thermal-hardware-design/)
30. [RK3576 ESD および EMI: コネクタの放電、リセット耐性および製造レビュー](/ja/articles/rk3576-esd-emi-reliability-design/)
