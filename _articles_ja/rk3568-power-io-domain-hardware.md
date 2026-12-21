---
title: 'RK3568 力およびIO のドメイン: RK809-5、分離された柵およびスタンバイ'
description: 'RK3568 パワーと IO ドメイン: RK809-5、ディスクリートレールとスタンバイ — ソースベースの回路、インターフェイスの制約、PCB および検証境界。'
translation_key: rk3568-power-io-domain-hardware
slug: rk3568-power-io-domain-hardware
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige3
tags:
- RK3568
- ハードウェア設計
- PCB
image: /assets/localized/figures/en/3ad031645b7713d9f24a.webp
excerpt: 'RK3568 パワーと IO ドメイン: RK809-5、ディスクリートレールとスタンバイ — ソースベースの回路、インターフェイスの制約、PCB および検証境界。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3568 力およびIO のドメイン: RK809-5、分離された柵およびスタンバイ

本シリーズでは、RK3568 Hardware Design Guide V1.1（中国語、2021-06-08）と、別冊の High Speed PCB Design Guide V1.0.0（英語、2021-04-12）を、設計時の疑問に沿って整理します。ArmSoM [Sige3](https://www.armsom.org/sige3) は RK3568B2 を搭載しています。[ボードの資料](https://docs.armsom.org/armsom-sige3)は、各設計テーマを学び評価する際の製品側の参考になります。SoC のリファレンス回路は、Sige3 の全回路や利用可能な全インターフェースを示すものではありません。SDK/BSP、カーネル、シリコンのリビジョン、ファームウェア、周辺機器の組み合わせを確認してください。数値は原資料に基づく参考値であり、ArmSoM によるハードウェア実測値ではありません。

**CN V1.1 §2.1.11; §2.2・PDF 44–67**

## 物理的な柵およびソフトウェアを一直線に並べて下さい {#align-physical-rails-and-software}

PMUIO0 固定されます 1.8V とりあえず PMUIO1 でん 3.3V. PMUIO2 とりあえず VCCIO1 -7 サポート 1.8V/3.3V , しかし VCCIO2 選択する FLASH_VOL_SEL ハードウェア。 他のコンフィギュレーションドメインの DTS 設定は、物理的なレールに一致する必要があります。 周辺レベルやプルアップもマッチしていなければなりません。 未使用のドメイン供給を外す前に、必須の第一次パワーアップテーブルを調べる。 「未使用」だけでは十分ではありません。

## ピーク電流はシステム電力ではありません {#peak-current-is-not-system-power}

一般的な推奨事項は、少なくとも4AおよびGPU/NPU/LOGIC BUCKsを少なくとも2Aで評価したCPU BUCKを指定します。 総CPUデカップリングは135μFを上回ります;一般GPU/NPU/LOGICセクションは90μFに指定します。 VDD_CPU_COMをPCBの低下のための記述にBUCKのフィードバック道に接続して下さい。 ページ 67 参照モジュールのピークをリストします。SOC ピークにそれらを合計しないか、冷却のために要する使用しないでください。 起動、安定した負荷、DVFSおよび負荷の一時的な測定。

## スタンバイとシーケンシングのレビュー {#review-sequencing-together-with-standby}

ディスクリート方式では、最終レールが落ちた後に少なくとも10msを、RESETnをアサートし続けます。 レールがシャットダウンで崩壊する前にそれを主張します。 急速な循環はコンデンサー排出の分析を要求します。 PMIC_SLEEPは、動作が低く、スタンバイとウェイクで再び低くなります。 DDR自己リフレッシュ、PMUおよび必要なウェイクIOの供給を保持します。 USB HID の波は USB PHY を動力と要求します、従って最も深いスタンバイのテーブルは盲目に加えることができません。 初期化が掛かることを避けるために、非電力モジュールのDTSノードを無効にします。

## ソースの矛盾を目に見える保って下さい {#keep-source-discrepancies-visible}

ページの53は、ページ66のdiscreteのスキームとして、LOGICのBUCK ≥2Aが必要です≥1.5A。 一般的な負荷ステップのさざ波は±3%、discreteセクションの±5%を逆転させます;論理のdecouplingはまた>90μFおよび>99μFとして示されます。 本記事では、これらの仕様をサイレントにマージしません。 それらを現在のerrata、参照の設計および調整装置の一時的なモデルから解決し、PCB、温度および実質の負荷を検証して下さい。

## 完全なソースピーク電流テーブル {#complete-source-peak-current-table}

表2–14、PDFページ67。 TBDは未指定のままです。 これら値を SoC の力としてまとめないでください。

| パワーネーム | V | mA |
| --- | --- | --- |
| PMUPLL_AVDD_0V9 | 0.9 | 10 |
| PMUPLL_AVDD_1V8 | 1.8 | 9 |
| SYSPLL_AVDD_0V9 | 0.9 | 30 |
| SYSPLL_AVDD_1V8 | 1.8 | 18 |
| PMU_VDD_LOGIC_0V9 | 0.9 | 50 |
| VDD_CPU | DVFS | 3000 |
| VDD_GPU | DVFS | 1200 |
| VDD_NPU | DVFS | 1000 |
| VDD_LOGIC | 0.9 | 1200 |
| DDRPHY_VDDQ | 1.1/1.2/1.35/1.5 | TBD |
| DDRPHY_VDDQL | 0.6/1.1/1.2/1.35/1.5 | TBD |
| USB3_AVDD_0V9 | 0.9 | 5 |
| USB3_AVDD_1V8 | 1.8 | 30 |
| USB3_AVDD_3V3 | 3.3 | 10 |
| USB2_AVDD_0V9 | 0.9 | 5 |
| USB2_AVDD_1V8 | 1.8 | 30 |
| USB2_AVDD_3V3 | 3.3 | 10 |
| MULTI_PHY_AVDD_0V9 | 0.9 | 150 |
| MULTI_PHY_AVDD_1V8 | 1.8 | 21 |
| PCIE30_AVDD_0V9 | 0.9 | 160 |
| PCIE30_AVDD_1V8 | 1.8 | 60 |
| MIPI_CSI_RX_AVDD_0V9 | 0.9 | 10 |
| MIPI_CSI_RX_AVDD_1V8 | 1.8 | 2.5 |
| MIPI_DSI_TX0/LVDS_TX0_AVDD_0V9 | 0.9 | 50 |
| MIPI_DSI_TX0/LVDS_TX0_AVDD_1V8 | 1.8 | 15 |
| MIPI_DSI_TX1_AVDD_0V9 | 0.9 | 50 |
| MIPI_DSI_TX1_AVDD_1V8 | 1.8 | 15 |
| eDP_TX_AVDD_0V9 | 0.9 | 150 |
| eDP_TX_AVDD_1V8 | 1.8 | 100 |
| HDMI_TX_AVDD_0V9 | 0.9 | 25 |
| HDMI_TX_AVDD_1V8 | 1.8 | 16 |
| SARADC_AVDD_1V8 | 1.8 | 1.5 |
| OTP_VCC18 | 1.8 | 59 |
| PMUIO0 | 1.8 | TBD |
| PMUIO1 | 3.3 | TBD |
| PMUIO2/VCCIO1/2/3/4/5/6/7/ | 1.8/3.3 | TBD |


## ソースパラメータと制約 {#source-parameters-and-constraints}

| アイテム | ソース参照 |
| --- | --- |
| VDD_CPU | バックナンバー ≥4A; C >135μF |
| VDD_GPU / VDD_NPU | 袋 ≥2A; C >90μF |
| VDD_LOGIC | p53 ≥2A / p66 ≥1.5A |
| リセット | 最終的な柵の馬小屋の後の≥10ms |
| PMIC_SLEEP | RUN=0; SLEEP=1 |

VCCIO4のソースコードは、3.3Vの仕組みです。 供給の参照は一致しなければなりません。 別のボードの設定を貼り付けないでください。

```dts
&pmu_io_domains {
    status = "okay";
    pmuio2-supply = <&vcc_3v3>;
    vccio1-supply = <&vcc_3v3>;
    vccio3-supply = <&vcc_3v3>;
    vccio4-supply = <&vcc_3v3>;
    vccio5-supply = <&vcc_3v3>;
    vccio6-supply = <&vcc_3v3>;
    vccio7-supply = <&vcc_3v3>;
};
```

## ソース図 {#source-figures}

ソースページスクリーンショットは、回路ラベルとコンテキストを保存します。 記事のテキストとパラメータテーブルは編集可能になります。 中国語ガイドの英語版は付属していませんので、その数字は中国語を4つの言語で残しています。 別々の英語PCBガイドからのイメージはそれに応じて分類されます。 ページの参照は、物理的なPDFページです。

[![RK3568 パワーとIOドメイン: RK809-5、離散レールとスタンバイ - 中国ハードウェアガイド、PDF 63](/assets/localized/figures/en/3ad031645b7713d9f24a.webp)](/assets/localized/figures/en/3ad031645b7713d9f24a.webp)

中国語のハードウェアガイド・PDF 63

[![RK3568 パワーとIOドメイン: RK809-5、離散レールとスタンバイ - 中国ハードウェアガイド、PDF 65](/assets/localized/figures/en/3931ac2d2fa776ffb863.webp)](/assets/localized/figures/en/3931ac2d2fa776ffb863.webp)

中国語のハードウェアガイド・PDF 65

## さらなる読書と開発リソース {#further-reading-and-development-resources}

- [RK3568のハードウェア設計:10回路、PCBおよび生産のトピック](/ja/articles/rk3568-hardware-design-series/)
- [RK3568 最小システム:クロック、リセット、ブート、デバッグ](/ja/articles/rk3568-boot-clock-reset-hardware/)
- [RK3568 DDR設計:デバイス、トポロジー、ECCおよびルーティング制約](/ja/articles/rk3568-ddr-topology-routing/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
