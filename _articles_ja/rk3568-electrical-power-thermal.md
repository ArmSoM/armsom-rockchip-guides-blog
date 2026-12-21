---
title: RK3568の電気および熱ガイド:供給、I/Oおよび熱抵抗
description: 動作条件から個別のストレス制限;供給、USB、PLA、熱データに対するTBDおよびテスト条件を保存します。
excerpt: 動作条件から個別のストレス制限;供給、USB、PLA、熱データに対するTBDおよびテスト条件を保存します。
translation_key: rk3568-electrical-power-thermal
slug: rk3568-electrical-power-thermal
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige3
tags:
- RK3568
- データシート
- ハードウェア設計
- ArmSoM
image: /assets/datasheet-series-20261110/rk3568-datasheet-p19.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

この記事では、指定されたデータシートのリビジョンを使用します。 値は、ArmSoM測定ではなく、ベンダー仕様です。新しいハードウェア検証は行いません。 実際のシリコンリビジョン、基板スキーマティック、SDK/BSP、カーネル、ドライバを確認します。 説明と編集可能なテーブルは、読み出しを手助けします。 完全な仕様とビット定義については、元のPDFを参照してください。

RK3568・RockchipRK3568データシート V1.2-20210601.pdf・PDF 54-62.**


[![RK3568の電気および熱ガイド:供給、I/Oおよび熱抵抗](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)

※オリジナル英語図、ソースPDF p 日 時 分


## ストレス制限と操作ポイント {#stress-limits-and-operating-points}

絶対 maxima は規制設定点ではありません。 推奨Min/Typ/Max値がシーケンシング、過渡分析、シリコン固有の周波数/電圧テーブルを交換しません。 起動時にチップで測定し、レギュレータ出力だけでなく、アイドルとロードトランジションを計測します。

## 推奨品・時計 {#recommended-supplies-and-clocks}


### PDF 61 データシート {#pdf-55}


| レール/クロック | 分 | タイプ | マックス | ユニット |
|---|---|---|---|---|
| VDD_CPU | 0.8 | 0.9 | 1.2 | V |
| VDD_GPU | 0.8 | 0.9 | 1.1 | V |
| VDD_NPU | 0.8 | 0.9 | 1.1 | V |
| VDD_LOGIC | 0.81 | 0.9 | 0.99 | V |
| PMU_VDD_LOGIC_0V9 | 0.81 | 0.9 | 0.99 | V |
| PMUIO1 | 2.97 | 3.3 | 3.63 | V |
| VCCIO1,VCCIO2, VCCIO3, VCCIO4VCCIO5, VCCIO6, VCCIO7, PMUIO2 | 2.97 1.62 | 3.3 1.8 | 3.63 1.98 | V |
| DDR3 / DDRPHY_VDDQ/DDRPHY_VDDQL | 1.425 | 1.5 | 1.575 | V |
| DDR3L / DDRPHY_VDDQ/DDRPHY_VDDQL | 1.283 | 1.35 | 1.417 | V |
| LPDDR3 / DDRPHY_VDDQ/DDRPHY_VDDQL | 0.994 | 1.2 | 1.3 | V |
| DDR4 / DDRPHY_VDDQ/DDRPHY_VDDQL | 0.994 | 1.2 | 1.3 | V |
| LPDDR4 / DDRPHY_VDDQ/DDRPHY_VDDQL | 1.0 | 1.1 | 1.21 | V |
| LPDDR4X / DDRPHY_VDDQ | 1.0 | 1.1 | 1.21 | V |
| LPDDR4X / DDRPHY_VDDQL | 0.54 | 0.6 | 0.66 | V |
| PMUPLL_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| PMUPLL_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| SYSPLL_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| SYSPLL_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| USB2_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| USB2_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| USB2_AVDD_3V3 | 2.97 | 3.3 | 3.63 | V |
| USB3_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| USB3_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| USB3_AVDD_3V3 | 2.97 | 3.3 | 3.63 | V |
| MULTI_PHY_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| MULTI_PHY_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| PCIE30_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| PCIE30_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| MIPI_CSI_RX_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| MIPI_CSI_RX_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| MIPI_DSI_TX0/LVDS_TX0_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| MIPI_DSI_TX0/LVDS_TX0_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| MIPI_DSI_TX1_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| MIPI_DSI_TX1_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| EDP/DP_TX_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| EDP/DP_TX_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| HDMI_TX_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |
| HDMI_TX_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| SARADC_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |


### PDF 61 データシート {#pdf-56}


| レール/クロック | 分 | タイプ | マックス | ユニット |
|---|---|---|---|---|
| OTP_VCC_1V8 | 1.62 | 1.8 | 1.98 | V |
| OSC | NA | 24 | NA | MHz |
| CPU | NA | NA | TBD | GHzの |
| GPU | NA | NA | TBD | MHz |
| NPU | NA | NA | 1.0 | GHzの |
| TA | 0 | NA | 80 | ℃ |



## GPIOレベルと内部抵抗器 {#gpio-levels-and-internal-resistors}



| アイテム | 仕様/ソースノート |
|---|---|
| 3.3 V I/O: ヴィル | −0.3…0.8 V |
| 3.3 V I/O: VIH(シイ) | ..VDDO+ は、 0.3 V |
| 3.3 V I/O: ボル | −0.3…0.4 V |
| 3.3 V I/O: VOH | ..VDDO+ の 0.3 V |
| 1.8 V I/O:最高VIL | 0.35×VDDO(VDDO) |
| 1.8 V I/O: VIH分 | 電圧:0.65 × VDDO |
| 1.8 V I/O:VOH分 | 1.4 V |
| 内部の引き | 16 / NA / 43 kΩ(最小/タイプ/マックス) |



## PLLとUSBパラメータ {#pll-and-usb-parameters}



| アイテム | 仕様/ソースノート |
|---|---|
| PLL整数:フィン/フボコ/フアウト | 10–800 / 475–1900 / 9–1900 MHz |
| PLL整数:ロック | 1000 typ/1500 最高の入力クロック周期 |
| PLLの僅か: ひれ/Fvco/Fout | 1–1200 / 950–3800 / 19–3800 MHz |
| PLLの僅か:ロック | 250 typ/500 最高の入力クロック周期 |
| USBの出力抵抗 | 40.5 / 45 / 49.5 Ω |
| USB HS 高 | 360 / 400 / 440 mV |
| USB HSの低い | −40 / 0 / 40 mV |
| USBの切断 | 570 / 590 / 625 mV |
| USB のスクリュック | 100 / 112 / 150 mV |



## 温度および冷却の限界 {#temperature-and-cooling-limits}

耐熱性は、ArmSoM測定ではなく、指定されたPCB上のベンダーシミュレーションです。 エンクロージャ、銅区域、気流、脱熱器および電力配分は温度の上昇に影響を与えます。 センサー範囲は周囲の動作範囲ではありません。

| アイテム | 仕様/ソースノート |
|---|---|
| θJA / θJB / θJC | 15.925 / 10.813 / 0.487 °C/W |
| サーマルモデル | 4層基板・114.3×101.6 mm・1.6 mm・周囲25 °C |
| ツイート | ソースは、125 °Cの下の要求します |
| テイクアウト | 0…80 °C |
| SARADC | 10ビット・≦1 MS/s |
| TSADC | −20...120 °C;電気テーブル:±5 °Cの決断 |



## 保存されたソースの問題 {#preserved-source-issues}

RK3568の絶対/推薦されたマキシマは異なっています:CPU 1.25/1.2 V;GPU/NPU 1.2/1.1 V。 CPU/GPU 周波数 maxima は TBD のまま; NPU は 1 GHz までのリストをリストします。 ソースのLPDDR3/DDR4は、1.14 Vに静かに変更されるのではなく保存された0.994 Vです。 80～120ΩマルチPHYエントリーは、非エンファシスのワーキングを使用しています。 PHY仕様に対する名前とユニットを確認します。

RK3528 USBの接続解除やスケルチのしきい値をコピーしないでください。 DDR リークは 125 °C のテスト条件を持ち、室温電力予算を直接定義することはできません。

## ArmSoM製品とアプリケーション制限 {#armsom-products-and-application-limits}

Sige3 は RK3568B2 を使用します。 この記事では、一般的なRK3568 V1.2データシートを参照し、B2の注文バリアント、ボードリビジョン、および露出されたインタフェースをチェックする交換はしません。

- [Sige3](https://www.armsom.org/sige3)・[Docs](https://docs.armsom.org/armsom-sige3)

## データシートシリーズとオリジナルPDF {#datasheet-series-and-original-pdf}

- [RK3568の概要](/ja/articles/rk3568-datasheet-v12/)
- [RK3568 パッケージとピン:全636ボール代](/ja/articles/rk3568-package-pin-reference/)
- [RK3568アーキテクチャ:DDR、ディスプレイ、共有PHY](/ja/articles/rk3568-architecture-phy-resource-planning/)
- [RK3568電気・熱ガイド:供給、I/Oおよび熱抵抗](/ja/articles/rk3568-electrical-power-thermal/)
- [PDFファイルのダウンロード](/assets/datasheet-series-20261110/Rockchip-RK3568-Datasheet-V1.2-20210601.pdf)
