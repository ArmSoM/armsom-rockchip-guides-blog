---
title: RK3528の電気および熱ガイド:供給、I/Oおよび熱抵抗
description: 動作条件から個別のストレス制限;供給、USB、PLA、熱データに対するTBDおよびテスト条件を保存します。
excerpt: 動作条件から個別のストレス制限;供給、USB、PLA、熱データに対するTBDおよびテスト条件を保存します。
translation_key: rk3528-electrical-power-thermal
slug: rk3528-electrical-power-thermal
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige1
tags:
- RK3528
- データシート
- ハードウェア設計
- ArmSoM
image: /assets/datasheet-series-20261110/rk3528-datasheet-p14.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

この記事では、指定されたデータシートのリビジョンを使用します。 値は、ArmSoM測定ではなく、ベンダー仕様です。新しいハードウェア検証は行いません。 実際のシリコンリビジョン、基板スキーマティック、SDK/BSP、カーネル、ドライバを確認します。 説明と編集可能なテーブルは、読み出しを手助けします。 完全な仕様とビット定義については、元のPDFを参照してください。

RK3528・RockchipRK3528データシート V1.0-20230522.pdf・PDF 23–28**


[![RK3528の電気および熱ガイド:供給、I/Oおよび熱抵抗](/assets/datasheet-series-20261110/rk3528-datasheet-p14.webp)](/assets/datasheet-series-20261110/rk3528-datasheet-p14.webp)

※オリジナル英語図、ソースPDF p 日 時


## ストレス制限と操作ポイント {#stress-limits-and-operating-points}

絶対 maxima は規制設定点ではありません。 推奨Min/Typ/Max値がシーケンシング、過渡分析、シリコン固有の周波数/電圧テーブルを交換しません。 起動時にチップで測定し、レギュレータ出力だけでなく、アイドルとロードトランジションを計測します。

## 推奨品・時計 {#recommended-supplies-and-clocks}


### PDF 176 データシート {#pdf-23}


| レール/クロック | 分 | タイプ | マックス | ユニット |
|---|---|---|---|---|
| CPU_DVDD | 0.81 | 0.90 | TBD | V |
| GPU_DVDD | 0.81 | 0.90 | TBD | V |
| LOGIC_DVDD | 0.81 | 0.90 | 0.99 | V |
| PMU_LOGIC_DVDD | 0.81 | 0.90 | 0.99 | V |
| PMU_PLL_AVDD1V8 DDR_PLL_AVDD1V8 | 1.62 | 1.8 | TBD | V |
| ヴィクシオイ(i=0~4) | 1.62 3.0 | 1.8 3.3 | 1.98 3.465 | V |
| PMUIO_VCC3V3 | 3.0 | 3.3 | 3.465 | V |
| HDMI_TX_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| USB20_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| USB20_AVDD3V3 | 3.0 | 3.3 | 3.6 | V |
| FEPHY_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| FEPHY_AVDD3V3 | 2.97 | 3.3 | 3.63 | V |
| OTP_VCC1V8 | 1.62 | 1.8 | 1.98 | V |
| VDAC_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| ACODEC_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |


### PDF 24 データシート {#pdf-24}


| レール/クロック | 分 | タイプ | マックス | ユニット |
|---|---|---|---|---|
| PCIE20_USB30_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| SARADC_AVDD1V8 | 1.62 | 1.8 | 1.98 | V |
| DDR3 / DDR_VDDQ | 1.425 | 1.5 | 1.575 | V |
| DDR3L / DDR_VDDQ | 1.283 | 1.35 | 1.417 | V |
| LPDDR3 / DDR_VDDQ | 1.14 | 1.2 | 1.3 | V |
| DDR4 / DDR_VDDQ | 1.14 | 1.2 | 1.3 | V |
| LPDDR4 / DDR_VDDQ | 1.06 | 1.1 | 1.17 | V |
| LPDDR4X / DDR_VDDQL | 0.54 | 0.6 | 0.66 | V |
| CPU | NA | NA | TBD | GHzの |
| GPU | NA | NA | TBD | MHz |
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
| 内部の引き | 16 / 26 / 43キロワット(分/タイプ/マックス) |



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
| USBの切断 | 570 / 600 / 664 mV |
| USB のスクリュック | 100 / NA / 150 mV |



## 温度および冷却の限界 {#temperature-and-cooling-limits}

耐熱性は、ArmSoM測定ではなく、指定されたPCB上のベンダーシミュレーションです。 エンクロージャ、銅区域、気流、脱熱器および電力配分は温度の上昇に影響を与えます。 センサー範囲は周囲の動作範囲ではありません。

| アイテム | 仕様/ソースノート |
|---|---|
| θJA / θJB / θJC | 22.8 / 9.3 / 6.87 °C/W |
| サーマルモデル | 4層基板・114.3×101.6 mm |
| ツイート | ソースは、125 °Cの下の要求します |
| テイクアウト | 0…80 °C |
| SARADC | 10ビット・≦1 MS/s |
| TSADC | ・・・125 °C・±3 °Cの精度・0.6 °Cの解像度 |



## 保存されたソースの問題 {#preserved-source-issues}

多くのRK3528の絶対maxima、CPU/GPUの最高の電圧および頻度は、PLLの供給の最高ですTBDを残ります。 別のチップの値を代入しないでください。 機能チャプターは、5 °C温度解像度を与えます。電気テーブルは、0.6 °Cと±3 °Cの精度を提供します。 熱誘導は、絶対的な温度行がNAと言いますが、125 °Cの下のTjを要求します;サプライヤーとのこれらの違いを確認します。

DACの93 dB SNRと-84 dB THDは、すべての負荷の約束ではなく、1 kHz、48 kHzサンプリングと600Ω負荷を含むソース条件を使用します。

## ArmSoM製品とアプリケーション制限 {#armsom-products-and-application-limits}

Sige1はRK3528プロダクト記入項目ポイントです。 チップ機能とは、すべてのインターフェイスがボードに露出されていることを意味しません。Sige1 のドキュメントは、コネクタ、電圧、画像、ピンの割り当てに使用されます。

- [Sige1](https://www.armsom.org/sige1)・[Docs](https://docs.armsom.org/armsom-sige1)

## データシートシリーズとオリジナルPDF {#datasheet-series-and-original-pdf}

- [RK3528の概要](/ja/articles/rk3528-datasheet-v10/)
- [RK3528アーキテクチャ:メモリ、4Kビデオと共有PHY](/ja/articles/rk3528-architecture-memory-media/)
- [RK3528 パッケージとピン: 401 ボールの割り当て](/ja/articles/rk3528-package-pin-reference/)
- [RK3528電気・熱ガイド:供給、I/Oおよび熱抵抗](/ja/articles/rk3528-electrical-power-thermal/)
- [PDFファイルのダウンロード](/assets/datasheet-series-20261110/Rockchip-RK3528-Datasheet-V1.0-20230522.pdf)
