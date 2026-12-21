---
title: RK730時計とオーディオパス:PLL、I2S、サイドトーン、I2C
description: RK730 V1.2 PLLの選択肢、ADCルーティング、サイドトーン、I2C、SPIと5つのデジタルオーディオタイミングフォーマット。
excerpt: RK730 V1.2 PLLの選択肢、ADCルーティング、サイドトーン、I2C、SPIと5つのデジタルオーディオタイミングフォーマット。
translation_key: rk730-clocks-audio-i2c
slug: rk730-clocks-audio-i2c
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
image: /assets/rk3572-hardware-20261119/rk730-v12-block.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RK730データシートV1.2 に更新しました。 パラメーターは、ArmSoMハードウェア測定ではなく、ベンダー仕様です。 シリコンリビジョン、ボード接続、SDK/BSP、ドライバーのマッチング 付属の英語オリジナルから、全ての数字が来ます。

[![RK730時計とオーディオパス:PLL、I2S、サイドトーン、I2C](/assets/rk3572-hardware-20261119/rk730-v12-block.webp)](/assets/rk3572-hardware-20261119/rk730-v12-block.webp)

*RK730クロックとオーディオパス:PLA、I2S、サイドトーン、I2C*

## 時計所有権を最初に確立する {#establish-clock-ownership-first}

コードックをプログラミングする前に、MCLK、BCLK、LRCLK、SDI、SDOの方向を描画します。 時計の所有権、サンプルレート家族、データ幅、スロット幅は同意しなければなりません。 I2C応答は正しいオーディオクロックを証明しません。 デジタルミュート前のパワーとクロックをチェックし、チャンネルが有効でアナログルーティングが可能。

## PLL 選択テーブル {#pll-selection-table}



| 4ビット選択 | リファレンスMHz | サンプルレート家族 | ソース |
|---|---|---|---|
| 0000 | 12.288 | 48 kHz | MCLK |
| 0001 | 12.288 | 44.1 kHz | MCLK |
| 0010 | 12.288 | 32 kHz | MCLK |
| 0011 | 12 | 48 kHz | MCLK |
| 0100 | 12 | 44.1 kHz | MCLK |
| 0101 | 12 | 32 kHz | MCLK |
| 0110 | 3.072 | 48 kHz | BCLK |
| 0111 | 2.822 | 44.1 kHz | BCLK |
| 1000 | 2.048 | 32 kHz | BCLK |
| 1001 | 24 | 48 kHz | MCLK |
| 1010 | 24 | 44.1 kHz | MCLK |
| 1011 | 24 | 32 kHz | MCLK |
| 1100 | 6.144 | 48 kHz | MCLK |
| 1101 | 11.2896 | 44.1 kHz | MCLK |
| 1110 | 8.192 | 32 kHz | MCLK |
| 1111 | — | — | — |



## PLL選択と残りの曖昧性を更新 {#updated-pll-selection-and-remaining-ambiguity}

V1.2表4-2は、`1001–1011` から**MCLK** へ 24 MHz の入力を明示的に割り当てます。このページはそれに応じて修正されています。 `0110/0111/1000` は 3.072/2.822/2.048 MHz で BCLK を使用します。 `CODEC_SYSPLL_3[7:4]` の 0x6–0x8 の説明も変更しました。 新規文書は、2.822 MHzを`0111`に印刷します。その値を保持し、2.8224 MHzを仮定するのではなく、ドライバーとクロックを確認します。 `1111` は、有効な選択をしていません。 48 kHz ファミリー リスト 12/24/48/96/192 kHz; 44.1 kHz ファミリー リスト 11.025/22.05/44.1/88.2/176.4 kHz; 32 kHz ファミリー リスト 8/16/32/64/128 kHz。

## ADCのレプリケーションとサイドトーンの混合 {#adc-replication-and-sidetone-mixing}



| アイテム | 仕様/ソースノート |
|---|---|
| ADC 00 の | L → L; R → R |
| ADC 01 の | L → L/R |
| ADC 10の特長 | R → L/R |
| ADC 11の特長 | L ↔ R |
| サイドトーン 0000 | ADC 100%/I2S 0% |
| サイドトーン0001 | 平均気温 0.7%/ 湿度 比 1% |
| サイドトーン 0010 | ADC 75%/I2S 25% |
| サイドトーン 0011 | 平均値:ADC 62.5%/I2S 37.5% |
| サイドトーン 0100 | ADC 50% / I2S 50% |
| サイドトーン 0101 | 平均気温: 0.7.5% / 湿度: 60% |
| サイドトーン 0110 | ADC 25%/I2S 75% |
| サイドトーン 0111 | 平均気温 12.5%/ I2S 87.5% |
| サイドトーン 1XXX (111111) | ADC 0%/I2S 100% |
| サイドトーン 1111 | (I2S_L + I2S_R) / 2 |



## サイドトーン信号パス {#sidetone-signal-path}

[![ADCとI2Sのデジタル混合](/assets/rk3572-hardware-20261119/rk730-v12-sidetone.webp)](/assets/rk3572-hardware-20261119/rk730-v12-sidetone.webp)

※ADCとI2Sのデジタル混合

## I2Cアドレス選択 {#i2c-address-selection}

アドレスは、R/Wビットを別々に7ビット表記を使用します。 セリウムはバス スレーブ アドレスを選びます; レジスタのオフセットは別のアドレス層です。 レジスタのインデックスとして 0x16/0x17 を扱いません。 I2Cは400kbit/sに限られます。 ホストI/Oレベルとプルアップドメインを確認し、手動でアクセスする前にカーネルドライバーと調整します。

| アイテム | 仕様/ソースノート |
|---|---|
| セリウム = 0 | 0x16 |
| セリウム = 1 | 0x17 |



[![I2Cデータ転送タイミング](/assets/rk3572-hardware-20261119/rk730-v12-i2c.webp)](/assets/rk3572-hardware-20261119/rk730-v12-i2c.webp)

*I2Cデータ転送タイミング*

## SPIと5つのデジタルオーディオタイミング図 {#spi-and-five-digital-audio-timing-diagrams}

V1.2 は SPI スレーブ制御回路の説明を追加します。低 SPI_CSn はインターフェイスを選択し、ホストは SPI_CLK を生成し、SPI_DIN は上昇端にサンプルされます。 書き込みには、7ビットのチップアドレスとR / Wビット、アドレスを登録し、データを登録する3つの8ビットの単語が含まれています。 28ピンテーブルへのSPIのmuxマッピングは提供されていません。そのため、インターフェイス名だけで配線を妨げる必要はありません。 実際の装置および参照回路を最初に確認して下さい。 音声フォーマットは、PCM A/Bのタイミングで、I2S、正当化、右正当化、DSP/PCM、です。 図を使用して、フレームエッジ、LRCLKと有効なデータ幅の相対的な最初のビット遅延をチェックします。

[![SPI](/assets/rk3572-hardware-20261119/rk730-v12-spi.webp)](/assets/rk3572-hardware-20261119/rk730-v12-spi.webp)

*SPI*(SPI)*

[![I2S](/assets/rk3572-hardware-20261119/rk730-v12-i2s.webp)](/assets/rk3572-hardware-20261119/rk730-v12-i2s.webp)

*I2S*

[![左の正当化](/assets/rk3572-hardware-20261119/rk730-v12-left-justified.webp)](/assets/rk3572-hardware-20261119/rk730-v12-left-justified.webp)

*左記*

[![権利正当化](/assets/rk3572-hardware-20261119/rk730-v12-right-justified.webp)](/assets/rk3572-hardware-20261119/rk730-v12-right-justified.webp)

*右記*

[![DSP/PCM A の](/assets/rk3572-hardware-20261119/rk730-v12-pcm-a.webp)](/assets/rk3572-hardware-20261119/rk730-v12-pcm-a.webp)

*DSP/PCM A*

[![DSP/PCM B の特長](/assets/rk3572-hardware-20261119/rk730-v12-pcm-b.webp)](/assets/rk3572-hardware-20261119/rk730-v12-pcm-b.webp)

*DSP/PCM B* は、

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
