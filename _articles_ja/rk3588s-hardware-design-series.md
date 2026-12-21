---
title: RK3588S ハードウェア設計：回路・PCB・検証の 30 テーマ
description: CM7S と Sige7S を念頭に、RK3588S の回路、PCB の制約、検証方法を学びます。
excerpt: CM7S と Sige7S を念頭に、RK3588S の回路、PCB の制約、検証方法を学びます。
translation_key: rk3588s-hardware-design-series
slug: rk3588s-hardware-design-series
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- CM7s
- Sige7s
tags:
- RK3588S
- ハードウェア設計
- CM7s
- スカイプ7s
image: /assets/rk3588s-hardware-series/rk3588s-cn-p17.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3588S ハードウェア設計：回路・PCB・検証の 30 テーマ

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

## 読書道 {#reading-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

1. [RK3588S および CM7S キャリア設計: リソースと検証](/ja/articles/rk3588s-cm7s-carrier-design/)
2. [RK3588Sクロック:24MHz、32kHzとレイアウト](/ja/articles/rk3588s-clock-hardware-design/)
3. [RK3588S リセット、 watchdog および熱保護](/ja/articles/rk3588s-reset-watchdog-hardware/)
4. [RK3588S 起動と回復: マスクローム, JTAG と UART](/ja/articles/rk3588s-boot-debug-hardware/)
5. [RK3588S レール: 起動要件と未使用 PHYs](/ja/articles/rk3588s-power-rail-planning/)
6. [RK3588S 電源シーケンシング:RESETn,S0/S3](/ja/articles/rk3588s-power-sequencing-design/)
7. [RK3588S と RK806: シングルとデュアル PMIC のパワーツリー](/ja/articles/rk3588s-rk806-pmic-design/)
8. [RK3588S DDR回路:LPDDR4/4X/5および容量](/ja/articles/rk3588s-ddr-circuit-design/)
9. [RK3588S DDRルーティング:長さと遅延マッチング](/ja/articles/rk3588s-ddr-pcb-routing/)
10. [RK3588S eMMC:時計、プルアップ、ストロボ](/ja/articles/rk3588s-emmc-hardware-design/)
11. [RK3588S FSPI フラッシュ: 起動, 供給とマッチング](/ja/articles/rk3588s-fspi-boot-hardware/)
12. [RK3588S SDMMCおよびSDIO Wi-Fi:電圧切替と保護](/ja/articles/rk3588s-sdmmc-sdio-wifi-design/)
13. [RK3588S USBとタイプC:コントローラ、PHY、回復](/ja/articles/rk3588s-usb-typec-hardware-design/)
14. [RK3588S SATA: 3つのコントローラーと共有PHY](/ja/articles/rk3588s-sata-hardware-design/)
15. [RK3588S PCIe:車線、参照時計および供給](/ja/articles/rk3588s-pcie-hardware-design/)
16. [RK3588Sカメラ:CSI、D/C PHY、CIF計画](/ja/articles/rk3588s-camera-hardware-design/)
17. [RK3588S対RK3588S2:カメラPHYと互換性](/ja/articles/rk3588s-rk3588s2-hardware-differences/)
18. [RK3588S HDMI TX:FRL,TMDS,互換性回路](/ja/articles/rk3588s-hdmi-tx-hardware-design/)
19. [RK3588S MIPI ディスプレイ: D-PHY, C-PHY, パネルの統合](/ja/articles/rk3588s-mipi-display-hardware/)
20. [RK3588S DPとeDP:共有PHY、AUXとカップリング](/ja/articles/rk3588s-dp-edp-hardware-design/)
21. [RK3588S オーディオハードウェア:I2S、PDM、マイク配列](/ja/articles/rk3588s-audio-hardware-design/)
22. [RK3588S イーサネット ハードウェア: GMAC、PHY およびクロックの方向](/ja/articles/rk3588s-gmac-hardware-design/)
23. [RK3588S GPIOとSARADC:ドメインとボタン入力](/ja/articles/rk3588s-gpio-saradc-hardware/)
24. [RK3588S UART, SPI, CAN, I2C, PWM割り当て](/ja/articles/rk3588s-serial-control-hardware/)
25. [RK3588S スタッキングとファンアウト:HDI 対ルーホール](/ja/articles/rk3588s-pcb-stackup-fanout/)
26. [RK3588S 高速基板: 8GT/s を超えるパッドとビア](/ja/articles/rk3588s-high-speed-pcb-review/)
27. [RK3588S 電源基板と PDN: 銅、リターン、デカップリング](/ja/articles/rk3588s-power-pcb-pdn-design/)
28. [RK3588S 熱設計:参照の抵抗およびシステム検証](/ja/articles/rk3588s-thermal-hardware-design/)
29. [RK3588S ESDとEMI:インターフェイス保護とリターンパス](/ja/articles/rk3588s-esd-emi-hardware-design/)
30. [RK3588Sアセンブリとストレージ:リフロー、MSL3およびベークレコード](/ja/articles/rk3588s-assembly-storage-design/)

## ソース図の使用 {#using-source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)

- [ArmSoM Sige7S](https://www.armsom.org/sige7s)
