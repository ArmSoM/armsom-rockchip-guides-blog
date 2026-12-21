---
title: RK730のパッケージ、ピンアウトおよび供給:QFN28の可聴周波コーデック
description: 全28ピン、露出パッド、パッケージ寸法およびオーディオ電気条件、ボード検証から分離。
excerpt: 全28ピン、露出パッド、パッケージ寸法およびオーディオ電気条件、ボード検証から分離。
translation_key: rk730-package-power-pinout
slug: rk730-package-power-pinout
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- CM1
- Forge1
tags:
- RK730
- データシート
- ハードウェア設計
- ArmSoM
image: /assets/rk3572-hardware-20261119/rk730-v12-package.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RK730データシートV1.2 に更新しました。 パラメーターは、ArmSoMハードウェア測定ではなく、ベンダー仕様です。 シリコンリビジョン、ボード接続、SDK/BSP、ドライバーのマッチング 付属の英語オリジナルから、全ての数字が来ます。

[![RK730のパッケージ、ピンアウトおよび供給:QFN28の可聴周波コーデック](/assets/rk3572-hardware-20261119/rk730-v12-package.webp)](/assets/rk3572-hardware-20261119/rk730-v12-package.webp)

*RK730のパッケージ、ピンアウトおよび供給:QFN28の可聴周波コーデック*

## 音声機能とスコープ {#audio-capability-and-scope}

RK730は、デュアルADCs、デュアルDAC、ヘッドフォン出力を備えた外部オーディオコーデックです。 統合は、ホストSOCだけでなく、I2S / I2C、供給、クロック、ドライバに依存します。 最大出力電力、ダイナミックレンジおよび歪みは異なるテスト条件を持ち、一つの組み合わせた動作ポイントではありません。

| アイテム | 仕様/ソースノート |
|---|---|
| ADC / DAC | 2 / 2 / 24ビット・8-192 kHz |
| 出力電力 | 50 mW / 32 Ω; 100 mW / 16 Ω |
| 差分出力 | 3.3 Vの供給の4.8 Vpp |
| マイクロホンの利益 | ≤54 dB |



## パッケージ次元(mm) {#package-dimensions-mm}



| シンボル | 最低/タイプ/最高か源の価値 |
|---|---|
| パッケージ | QFN28・4×4 mm・0.45 mmピッチ |
| A | 0.70 / 0.75 / 0.80 |
| A1 | 0 / 0.02 / 0.05 |
| b | 0.15 / 0.20 / 0.25 |
| b1 | 0.14 再燃 |
| c | 0.18 / 0.20 / 0.25 |
| D / E | 3.90 / 4.00 / 4.10 |
| D2 / E2 | 2.30 / 2.40 / 2.50 |
| e | 寸法: 40°C |
| ネ / ネッド | 2.70 BSCの特長 |
| L | 0.35 / 0.40 / 0.45 |
| h | 0.30 / 0.35 / 0.40 |



## 完全なピン テーブル {#complete-pin-table}



| 番号 番号 | 名前 | ソース方向 | 機能 |
|---|---|---|---|
| 1 | MCLK | I | マスタークロック入力 |
| 2 | NC | — | 浮遊する葉 |
| 3 | PVDD | ソリューション | デジタルI/Oの供給 |
| 4 | DGND | ソリューション | デジタル地上 |
| 5 | BCLK | I/O | ビットクロック |
| 6 | SDI | I | 音声データ入力 |
| 7 | LRCLK | I/O | 左/右クロック |
| 8 | SDO | O | 音声データ出力 |
| 9 | NC | — | 浮遊する葉 |
| 10 | VREF | O | 参照の電圧 |
| 11 | ROUT1 | O | 右出力 1 |
| 12 | LOUT1 | O | 左出力 1 |
| 13 | HPGND | ソリューション | ヘッドフォングラウンド |
| 14 | ROUT2 | O | 右出力2 |
| 15 | LOUT2 | O | 左出力 2 |
| 16 | HPVDD | ソリューション | ヘッドフォン供給 |
| 17 | NC | — | 浮遊する葉 |
| 18 | AGND | ソリューション | アナログの地面 |
| 19 | ADCVREF | O | ADC リファレンス |
| 20 | VMID | O | ミッドポイント参照 |
| 21 | MIC2P | I | マイクロフォン2 正 |
| 22 | MIC2N | I | マイクロフォン2 否定的な |
| 23 | MIC1P | I | マイクロフォン1 正 |
| 24 | MIC1N | I | マイクロフォン1 マイナス |
| 25 | MIC_BIAS | O | マイクロフォン バイアス |
| 26 | CE | I | I2Cアドレス選択 |
| 27 | SDA | I/O | I2Cデータ |
| 28 | SCL | O | I2Cクロック; ソースはOを言います, 確認します |
| EPAD | EPAD | ソリューション | パッドを地面に露出 |



## 供給および温度 {#supplies-and-temperature}

V1.2では、`PVDD`はデジタルI/Oを供給し、内部でデジタルコア供給を生成します。 `HPVDD`はヘッドホン出力を出力し、アナログコア供給を生成します。 推奨PVDDは1.62-3.6 V、通常1.8 / 3.3 Vです。 HPVDDは3.0-3.6 V、通常3.3 Vです。 **ピン2と17はNCで、ピン9が必須のので、フロートしなければなりません。** V1.0 DVDD / AVDD配線を保持しないでください。 参照回路に示すように、VREF、VMID、ADCVREFをデポプルします。それらは汎用的な供給出力ではありません。

| アイテム | 仕様/ソースノート |
|---|---|
| PVDD | 最低 1.62 V · Typ 1.8/3.3 V ·最高の 3.6 V |
| HPVDD | 最少3.0 V ·タイツ 3.3 V ·最高の3.6 V |
| 絶対供給/入力範囲 | −0.3…3.6 V |
| ソースの動作温度エントリ | −40…85 °C |
| 保管温度 | −65…150 °C |



## オーディオテスト条件とソースの矛盾 {#audio-test-conditions-and-source-discrepancies}

ADCダイナミックレンジは、100 dB で、電気テーブルに搭載された101 dB A級の特長です。 静かにそれらをマージするのではなく、後者の条件を保存します。 Pin 28 はテーブルの O 方向で SCL と名付けられ、インターフェイスの説明では I2C クロックを呼び出します。実際の設計と現在の文書に対する方向を確認します。 これらの品質図は、CM1 や Forge1 の測定ではなく、ベンダーのデータです。

| アイテム | 仕様/ソースノート |
|---|---|
| ADC | フルスケール1 Vrms;SNR 100 dB;ダイナミックレンジ101 dB A級;THD −95 dBタイプ;入力20 kΩ |
| ADC フィルター | パスバンド 0.4917 Fs; 停止バンド 0.5479 Fs; さざ波 0.05 dB; 減衰 100 dB |
| DAC の正常 | 1 バルム; SNR 98 dB; ダイナミックレンジ 100 dB; THD − 85 dB |
| DAC の差動 | 2 バルム; SNR 98 dB; ダイナミックレンジ 103 dB; THD −88 dB |



## 追加のソース図 {#additional-source-figures}


[![RK730のパッケージ、ピンアウトおよび供給:QFN28の可聴周波コーデック](/assets/rk3572-hardware-20261119/rk730-v12-pinout.webp)](/assets/rk3572-hardware-20261119/rk730-v12-pinout.webp)


## ArmSoM製品とアプリケーション制限 {#armsom-products-and-application-limits}

CM1 と Forge1 は、オーディオ周辺デザインのためのプラットフォームリファレンスです。 本稿では、オンボードRK730や、ドロップインドライバーのサポートを要求しません。 必要なI2S、I2C、クロックおよび電圧レベルが露出されているかどうかを最初に点検して下さい。

- [CM1](https://www.armsom.org/cm1)・[Docs](https://docs.armsom.org/armsom-cm1)
- [Forge1](https://www.armsom.org/armsom-forge1)・[Docs](https://docs.armsom.org/armsom-forge1)

## 関連RK730の記事 {#related-rk730-articles}

- [RK730の概要](/ja/articles/rk730-audio-codec-design/)
- [RK730パッケージ、ピンアウト、供給:QFN28オーディオコーデック](/ja/articles/rk730-package-power-pinout/)
- [RK730クロックとオーディオパス:PLA、I2S、サイドトーン、I2C](/ja/articles/rk730-clocks-audio-i2c/)
- [RK730 レジスタ参照:65 アドレス、リセット、コントロールグループ](/ja/articles/rk730-register-map-reference/)
- [RK730 起動とシャットダウン: パワー, ADC 録画と DAC 再生](/ja/articles/rk730-power-adc-dac-sequences/)
