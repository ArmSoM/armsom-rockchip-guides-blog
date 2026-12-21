---
title: RK730は参照を登録します:65の住所、調整し、グループを制御して下さい
description: アナログパワー、ADC/DAC、ボリューム、I2S制御チェックでデータシートの完全集計を行えます。
excerpt: アナログパワー、ADC/DAC、ボリューム、I2S制御チェックでデータシートの完全集計を行えます。
translation_key: rk730-register-map-reference
slug: rk730-register-map-reference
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

[![RK730は参照を登録します:65の住所、調整し、グループを制御して下さい](/assets/rk3572-hardware-20261119/rk730-v12-block.webp)](/assets/rk3572-hardware-20261119/rk730-v12-block.webp)

※RK730 は、65 アドレス、リセット、管理グループ*を登録します。

## バスアドレス、レジスタオフセットおよびビット フィールド {#bus-address-register-offset-and-bit-field}

セリウムは0x16/0x17 I2Cの住所を選びます;次のような価値はオフセットを登録します。 B は 8 ビットのデータを意味します。4 個の重相相相差は 16 ビットのデータを意味しません。 リセット値は、初期化された動作値ではありません。 ビットフィールドの章でアクセス属性をチェックし、アドレスのギャップを保ちながら、すべての中間アドレスを想定するのではなく、アドレスのギャップを保ちます。

## 完全登録要約 {#complete-register-summary}



| 登録する | オフセット | 幅 | リセット値 |
|---|---|---|---|
| `CODEC_HK_TOP_0` | `0x0000` | `B` | `0x08` |
| `CODEC_HK_TOP_1` | `0x0001` | `B` | `0xC0` |
| `CODEC_HK_TOP_2` | `0x0002` | `B` | `0x20` |
| `CODEC_HK_TRIM` | `0x0003` | `B` | `0x00` |
| `CODEC_ADC_0` | `0x0004` | `B` | `0x03` |
| `CODEC_ADC_1` | `0x0005` | `B` | `0x42` |
| `CODEC_ADC_2` | `0x0006` | `B` | `0x02` |
| `CODEC_ADC_3` | `0x0007` | `B` | `0x05` |
| `CODEC_DAC_0` | `0x0008` | `B` | `0x07` |
| `CODEC_DAC_1` | `0x0009` | `B` | `0x70` |
| `CODEC_MIC_BOOST_0` | `0x000a` | `B` | `0x01` |
| `CODEC_MIC_BOOST_1` | `0x000b` | `B` | `0x01` |
| `CODEC_MIC_BOOST_2` | `0x000c` | `B` | `0x01` |
| `CODEC_MIC_BOOST_3` | `0x000d` | `B` | `0x01` |
| `CODEC_ADC_PGA_BLOCK_0` | `0x000e` | `B` | `0x01` |
| `CODEC_ADC_PGA_BLOCK_1` | `0x000f` | `B` | `0x01` |
| `CODEC_SYSPLL_0` | `0x0010` | `B` | `0xff` |
| `CODEC_SYSPLL_3` | `0x0013` | `B` | `0x04` |
| `CODEC_LDO` | `0x001f` | `B` | `0x11` |
| `CODEC_MIC_BIAS` | `0x0020` | `B` | `0x09` |
| `CODEC_HP_0` | `0x0021` | `B` | `0xAC` |
| `CODEC_HP_1` | `0x0022` | `B` | `0x80` |
| `CODEC_HP_2` | `0x0023` | `B` | `0x00` |
| `CODEC_SPK_0` | `0x0024` | `B` | `0xAC` |
| `CODEC_SPK_1` | `0x0025` | `B` | `0x80` |
| `CODEC_DTOP_DIGEN_CLKE` | `0x0040` | `B` | `0x00` |
| `CODEC_DTOP_SRT` | `0x0041` | `B` | `0x00` |
| `CODEC_DADC_SEL` | `0x0042` | `B` | `0x00` |
| `CODEC_DDAC_SEL` | `0x0043` | `B` | `0x88` |
| `CODEC_DTOP_VUCTL` | `0x0044` | `B` | `0x03` |
| `CODEC_DTOP_VUCTIME` | `0x0045` | `B` | `0xFF` |
| `CODEC_DADC_VOLL` | `0x0046` | `B` | `0x00` |
| `CODEC_DADC_VOLR` | `0x0047` | `B` | `0x00` |
| `CODEC_DDAC_VOLL` | `0x0048` | `B` | `0x00` |
| `CODEC_DDAC_VOLR` | `0x0049` | `B` | `0x00` |
| `CODEC_DADC_RVOLL` | `0x004a` | `B` | `0xFF` |
| `CODEC_DADC_RVOLR` | `0x004b` | `B` | `0xFF` |
| `CODEC_DDAC_RVOLL` | `0x004c` | `B` | `0xFF` |
| `CODEC_DDAC_RVOLR` | `0x004d` | `B` | `0xFF` |
| `CODEC_DADC_FILTER` | `0x004e` | `B` | `0x1E` |
| `CODEC_DDAC_FILTER` | `0x004f` | `B` | `0xF4` |
| `CODEC_DDAC_PREL` | `0x0050` | `B` | `0x00` |
| `CODEC_DDAC_PRER` | `0x0051` | `B` | `0x00` |
| `CODEC_DDAC_POSTL` | `0x0052` | `B` | `0x1F` |
| `CODEC_DDAC_POSTR` | `0x0053` | `B` | `0x1F` |
| `CODEC_DDAC_DRC0` | `0x005e` | `B` | `0x9A` |
| `CODEC_DDAC_DRC1` | `0x005f` | `B` | `0xCC` |
| `CODEC_DDAC_DRC2` | `0x0060` | `B` | `0x1F` |
| `CODEC_DDAC_DRC3` | `0x0061` | `B` | `0xCC` |
| `CODEC_DDAC_DRC4` | `0x0062` | `B` | `0x0E` |
| `CODEC_DDAC_DRC5` | `0x0063` | `B` | `0x08` |
| `CODEC_DDAC_DRC6` | `0x0064` | `B` | `0x06` |
| `CODEC_DDAC_DRC7` | `0x0065` | `B` | `0x02` |
| `CODEC_DDAC_DRC8` | `0x0066` | `B` | `0x05` |
| `CODEC_DDAC_DRC9` | `0x0067` | `B` | `0x01` |
| `CODEC_READ1` | `0x0068` | `B` | `0x00` |
| `CODEC_DI2S_CKM` | `0x0069` | `B` | `0x01` |
| `CODEC_DI2S_OFFSET` | `0x006a` | `B` | `0x00` |
| `CODEC_DI2S_RSD` | `0x006b` | `B` | `0x00` |
| `CODEC_DI2S_RXCR1` | `0x006c` | `B` | `0x00` |
| `CODEC_DI2S_RXCR2` | `0x006d` | `B` | `0x17` |
| `CODEC_DI2S_RXCMD_TSD` | `0x006e` | `B` | `0x00` |
| `CODEC_DI2S_TXCR1` | `0x006f` | `B` | `0x00` |
| `CODEC_DI2S_TXCR2` | `0x0070` | `B` | `0x17` |
| `CODEC_DI2S_TXCR3_TXCMD` | `0x0071` | `B` | `0x00` |



## ドライバーをコントロールグループでマップ {#map-the-driver-by-control-group}



| アイテム | 仕様/ソースノート |
|---|---|
| HK_TOP / 0x0000–0x0003 | 参照、発振器、バイアスおよびアナログ制御 |
| 平均値: 0x0004–0x0007 | アナログADCの力および制御 |
| 寸法: 0x0008–0x0009 | アナログDAC力および制御 |
| MIC / PGA / 0x000a–0x000f | マイクロホンのゲインと予防 |
| 0x0010 / 0x0013 / 0x001f | システムPLL、PLL制御、バイアス;非連続 |
| 0x0020–0x0025 | ヘッドフォンアナログ出力制御 |
| 0x0040–0x0053 | デジタル ADC/DAC、率、容積およびろ過 |
| 0x005e–0x0071 | AGC、混合、I2S。 要約のアドレスのみを使用する |



## 例:HK_TOP_0は1バイト単位のスイッチではありません {#example-hk_top_0-is-not-a-single-byte-wide-switch}



| アイテム | 仕様/ソースノート |
|---|---|
| 0x0000[7] / [6] | VREF/OSCテスト制御 |
| 0x0000[5:4] | 電圧: 0x0=1.6 V; 0x1=1.52 V; 0x2=1.7 V; 0x3=1.8 V |
| 0x0000[3] | オシレーターが有効に、リセット1 |
| 0x0000[2] | ハーフ・カレント・モード制御 |
| 0x0000[1:0] | DACチョップ: 0 / 200 / 400 / 800 kHz |
| 0x0001[7] / [6] | VAG / DACバッファパワーダウンビット; 1をリセット |



## V1.2 の重要なレジスタ変更 {#important-register-changes-in-v12}

オフセットを登録すると、ソースマッピングが保持されます。新しいリセット値が古いシリコンに書き込まれないため、ソフトウェアパッチがあったら、新しいリセット値を古いシリコンに書き出しません。 `CODEC_HK_TOP_2`は、`0x20`にリセットされました。 `[7:4]`は、リセット値`0x02`でCHIPバージョンです。 古い+2 dBから`CODEC_DAC_1[1:0]`の変更の`11`を-1.4 dBに符号化。 `CODEC_DI2S_TXCR1[0]`の`CODEC_DI2S_RXCR1[0]`およびLSB_TXのLSB_RXは両方`0=MSB, 1=LSB`になります。 古いドライバを適応させると、これらのフィールド、PLL選択およびシリコンバージョンの識別を確認してください。

## 参照を正しく使用して下さい {#using-the-reference-correctly}

ドライバーのマスク更新ロジックからターゲットビットを更新する前にアクセス属性をチェックし、他のビットを保存します。 ページの20〜21から値を再設定すると、ページ21〜44でビット定義を完全に置き換えることはありません。 マイクロホンのゲインエンコーディングは、dBのステップではなく、PLL、フィルタリング、AGCも定義を必要としています。 電源リセット後、レジスタの状態を比較し、初期化と開始/停止をドライバーで設定し、レイヤーが変更された状態をコントロールします。 統一された全デバイス書き込みスクリプトが供給されていません。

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
