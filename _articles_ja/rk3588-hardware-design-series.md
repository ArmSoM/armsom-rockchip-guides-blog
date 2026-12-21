---
title: RK3588 ハードウェア設計：回路・PCB・検証の 30 テーマ
description: AIM7、Sige7、LM7 を念頭に、RK3588 の回路、PCB の制約、検証方法を学びます。
excerpt: AIM7、Sige7、LM7 を念頭に、RK3588 の回路、PCB の制約、検証方法を学びます。
translation_key: rk3588-hardware-design-series
slug: rk3588-hardware-design-series
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- ハードウェア設計
- AIM7
- Sige7
- LM7
image: /assets/rk3588-hardware-series/rk3588-en-p26.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3588 ハードウェア設計：回路・PCB・検証の 30 テーマ

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

## 読書道 {#reading-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

1. [RK3588 エッジ AI ハードウェア: ワークロードから検証まで](/ja/articles/rk3588-edge-ai-hardware-design/)
2. [RK3588クロック:24MHz、32kHzとレイアウト](/ja/articles/rk3588-clock-hardware-design/)
3. [RK3588 リセット、 watchdog および熱保護](/ja/articles/rk3588-reset-watchdog-hardware/)
4. [RK3588 起動と回復: マスクローム, JTAG と UART](/ja/articles/rk3588-boot-debug-hardware/)
5. [RK3588 レール: 起動要件と未使用 PHYs](/ja/articles/rk3588-power-rail-planning/)
6. [RK3588 電源シーケンシング:RESETn,S0/S3](/ja/articles/rk3588-power-sequencing-design/)
7. [RK3588 と RK806: シングルとデュアル PMIC のパワーツリー](/ja/articles/rk3588-rk806-pmic-design/)
8. [RK3588 DDR回路:LPDDR4/4X/5および容量](/ja/articles/rk3588-ddr-circuit-design/)
9. [RK3588 DDRルーティング:長さと遅延マッチング](/ja/articles/rk3588-ddr-pcb-routing/)
10. [RK3588 eMMC:時計、プルアップ、ストロボ](/ja/articles/rk3588-emmc-hardware-design/)
11. [RK3588 FSPI フラッシュ: 起動, 供給とマッチング](/ja/articles/rk3588-fspi-boot-hardware/)
12. [RK3588 SDMMCおよびSDIO Wi-Fi:電圧切替と保護](/ja/articles/rk3588-sdmmc-sdio-wifi-design/)
13. [RK3588 USBとタイプC:コントローラ、PHY、回復](/ja/articles/rk3588-usb-typec-hardware-design/)
14. [RK3588 SATA: 3つのコントローラーと共有PHY](/ja/articles/rk3588-sata-hardware-design/)
15. [RK3588 PCIe:車線、参照時計および供給](/ja/articles/rk3588-pcie-hardware-design/)
16. [RK3588カメラ:CSI、D/C PHY、CIF計画](/ja/articles/rk3588-camera-hardware-design/)
17. [RK3588 HDMI RX: キャプチャ入力、CEC、DDC レベル](/ja/articles/rk3588-hdmi-rx-hardware-design/)
18. [RK3588 HDMI TX:FRL,TMDS,互換性回路](/ja/articles/rk3588-hdmi-tx-hardware-design/)
19. [RK3588 MIPI ディスプレイ: D-PHY, C-PHY, パネルの統合](/ja/articles/rk3588-mipi-display-hardware/)
20. [RK3588 DPとeDP:共有PHY、AUXとカップリング](/ja/articles/rk3588-dp-edp-hardware-design/)
21. [RK3588 オーディオハードウェア:I2S、PDM、マイク配列](/ja/articles/rk3588-audio-hardware-design/)
22. [RK3588 イーサネット ハードウェア: GMAC、PHY およびクロックの方向](/ja/articles/rk3588-gmac-hardware-design/)
23. [RK3588 GPIOとSARADC:ドメインとボタン入力](/ja/articles/rk3588-gpio-saradc-hardware/)
24. [RK3588 UART, SPI, CAN, I2C, PWM割り当て](/ja/articles/rk3588-serial-control-hardware/)
25. [RK3588 スタッキングとファンアウト:HDI 対ルーホール](/ja/articles/rk3588-pcb-stackup-fanout/)
26. [RK3588 高速基板: 8GT/s を超えるパッドとビア](/ja/articles/rk3588-high-speed-pcb-review/)
27. [RK3588 電源基板と PDN: 銅、リターン、デカップリング](/ja/articles/rk3588-power-pcb-pdn-design/)
28. [RK3588 熱設計:参照の抵抗およびシステム検証](/ja/articles/rk3588-thermal-hardware-design/)
29. [RK3588 ESDとEMI:インターフェイス保護とリターンパス](/ja/articles/rk3588-esd-emi-hardware-design/)
30. [RK3588アセンブリとストレージ:リフロー、MSL3およびベークレコード](/ja/articles/rk3588-assembly-storage-design/)

## ソース図の使用 {#using-source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

- [ArmSoM AIM7](https://www.armsom.org/aim7)

- [ArmSoM Sige7](https://www.armsom.org/sige7)

- [ArmSoM LM7](https://www.armsom.org/lm7)
