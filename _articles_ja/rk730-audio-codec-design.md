---
title: RK730の可聴周波コーデックの設計:マイクロフォン、I2Sの時計および差動の出力
description: RK730 V1.2信号パス、供給、PLAおよびI2Cの要件を読んで、ソースの曖昧さとCM1 / Forge1オーディオプロジェクトのための統合チェック。
excerpt: RK730 V1.2信号パス、供給、PLAおよびI2Cの要件を読んで、ソースの曖昧さとCM1 / Forge1オーディオプロジェクトのための統合チェック。
translation_key: rk730-audio-codec-design
slug: rk730-audio-codec-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- CM1
- Forge1
tags:
- RK730
- ハードウェア設計
- ArmSoM
image: /assets/rk3572-hardware-20261119/rk730-v12-block.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RK730データシートV1.2 に更新しました。 パラメーターは、ArmSoMハードウェア測定ではなく、ベンダー仕様です。 シリコンリビジョン、ボード接続、SDK/BSP、ドライバーのマッチング 付属の英語オリジナルから、全ての数字が来ます。

[![RK730の可聴周波コーデックの設計:マイクロフォン、I2Sの時計および差動の出力](/assets/rk3572-hardware-20261119/rk730-v12-block.webp)](/assets/rk3572-hardware-20261119/rk730-v12-block.webp)

※RK730 音声コーデック設計:マイク、I2Sクロック、差分出力*

## まずはコーデック・ツー・ボード・リレーションズを確立 {#establish-the-codec-to-board-relationship-first}

RK730は2つのADCチャネル、2つのDACチャネル、マイクロフォンの増幅およびヘッドホーンのドライバーを統合します。 RK3506-family の音声設計のための参照オプションですが、この記事では、すべての CM1 または Forge1 リビジョンには RK730 が含まれていることを確立していません。 拡張を計画する前に、適合したコーデック、露出されたSAI/I2Sインターフェイス、制御バス、電圧およびBSPのドライバーを識別して下さい。



[![RK730ブロック図と正規出力アプリケーション](/assets/rk3572-hardware-20261119/rk730-v12-differential.webp)](/assets/rk3572-hardware-20261119/rk730-v12-differential.webp)


## 信号チェーンとして仕様を読みます {#read-the-specifications-as-a-signal-chain}

| ブロック | V1.0 ソースパラメータ | 工学通訳 |
| --- | --- | --- |
| ADC | 24ビット; 8-192kHz; SNR 100dB; 典型的なTHD + N -95dB | マイクロホン、供給およびレイアウトはシステム騒音に影響を与えます |
| マイクロホンの利益 | +54dBまで;差分/pseudo差分入力 | アナログとデジタルゲインを割り当てる前のマッチ入力振幅 |
| DAC | 24ビット; 8-192kHz;SNR 98dB;THD+N − 85dB | 外部アンプとスピーカーシステムには、これらは仕様ではありません |
| ヘッドホン出力 | 50mW を 32Ωに; 100mW に 16Ω | パワー図で負荷条件を保ちましょう |
| 差分出力 | 3.3V供給で4.8Vppまで | 差分ローディングは、シングルエンドの接地条件付き接続ではありません |
| 制御/データ | 400kHzまでのI2C;I2S/PCMの可聴周波 | 制御通信は正しいオーディオクロックやデータが証明されていません |

p. の関数リスト。 8は、pのアナログテーブルが100dBとしてADCダイナミックレンジを与えます。 14は異なった細部と101dBを与えます。 測定結果にマージすることなく、機能リストを追従します。 以前のRK3506プレゼンテーションの図は、この後続のデータシートを上書きしません。

## V1.2 の外部供給および NC ピン {#external-supplies-and-nc-pins-in-v12}

V1.2では、`PVDD`はデジタルI/Oを供給し、内部でデジタルコア供給を生成します。 `HPVDD`はヘッドホン出力を出力し、アナログコア供給を生成します。 推奨PVDDは1.62-3.6 V、通常1.8 / 3.3 Vです。 HPVDDは3.0-3.6 V、通常3.3 Vです。 **ピン2と17はNCで、ピン9が必須のので、フロートしなければなりません。** V1.0 DVDD / AVDD配線を保持しないでください。 参照回路に示すように、VREF、VMID、ADCVREFをデポプルします。それらは汎用的な供給出力ではありません。

## PLL選択と残りの曖昧性を更新 {#updated-pll-selection-and-remaining-ambiguity}

V1.2表4-2は、`1001–1011` から**MCLK** へ 24 MHz の入力を明示的に割り当てます。このページはそれに応じて修正されています。 `0110/0111/1000` は 3.072/2.822/2.048 MHz で BCLK を使用します。 `CODEC_SYSPLL_3[7:4]` の 0x6–0x8 の説明も変更しました。 新規文書は、2.822 MHzを`0111`に印刷します。その値を保持し、2.8224 MHzを仮定するのではなく、ドライバーとクロックを確認します。 `1111` は、有効な選択をしていません。 48 kHz ファミリー リスト 12/24/48/96/192 kHz; 44.1 kHz ファミリー リスト 11.025/22.05/44.1/88.2/176.4 kHz; 32 kHz ファミリー リスト 8/16/32/64/128 kHz。

## I2Cが到達可能になった後 {#after-i2c-becomes-reachable}

ソースは、CEの低/高を結ぶことによって、`0x16` / `0x17`を選択します。 ドライバーのアドレス規約をチェックし、値を仮定してシフトしたり書き換えたりしないでください。 それから力および時計、ADC/DAC のルート、mute の状態、入力の利益および出力モードを確かめて下さい。 未検証のボードレベルのレジスタライトスクリプトはここに供給されていません。

モノADCレプリケーションとサイドトーンミキシングが利用可能です。 インターコムでは、監視、エコー設定、スピーカー・ループバックパスを明示的に識別します。 ミキサー機能は、完全な音響エコーキャンセレーションアルゴリズムではありません。



[![RK730の差出出力の参照回路](/assets/rk3572-hardware-20261119/rk730-v12-differential.webp)](/assets/rk3572-hardware-20261119/rk730-v12-differential.webp)


## 参照回路および修正の点検 {#reference-circuit-and-revision-checks}

このページはRK730データシートV1.2(2025-08, 47ページ)を利用しています。 複数の参照回路値が変更されました。10 kΩから2.2 kΩまでのプルアップ、選択された10 μFデカップリングコンデンサを4.7 μFに、220 μFから47 μFへの出力カップリング、および2.2 μFの参考コンデンサを4.7 μFに選択しました。 ノードで新しい描画ノードを適用する、他のボードの空白の置換ではなく。 繰り返しのROUT2の名前を持つ古い差出血パラグラフは、新しいリビジョンから欠損します。 ピン28 SCLは、新しいテーブルで方向Oを持ち、実際の制御インターフェースからチェックする必要があります。

## CM1とForge1プロジェクト検証 {#validation-for-cm1-and-forge1-projects}

まず、ハードウェアが実際にRK730を使用し、マッチングオーディオドライバとデバイスツリーの設定を取得するかどうかを確立します。 再生、キャプチャ、双方向通信、サンプルレート変更、およびシーケンス中の中断/再開をテストします。 同時ネットワーキング、表示および貯蔵の負荷、記録騒音、歪み、ポップスおよび低下のサンプルの下。 製品リンクは、ホストプラットフォームを選択するのに役立ちます。それらはコーデックの互換性を確立しません。


## 製品と開発リソース {#products-and-development-resources}

- **CM1** — [製品](https://www.armsom.org/cm1)・[ドキュメント](https://docs.armsom.org/armsom-cm1)
- **Forge1** — [製品](https://www.armsom.org/armsom-forge1)・[ドキュメント](https://docs.armsom.org/armsom-forge1)

<!-- datasheet-series-20261110 -->

## 関連RK730の記事 {#related-rk730-articles}

- [RK730の概要](/ja/articles/rk730-audio-codec-design/)
- [RK730パッケージ、ピンアウト、供給:QFN28オーディオコーデック](/ja/articles/rk730-package-power-pinout/)
- [RK730クロックとオーディオパス:PLA、I2S、サイドトーン、I2C](/ja/articles/rk730-clocks-audio-i2c/)
- [RK730 レジスタ参照:65 アドレス、リセット、コントロールグループ](/ja/articles/rk730-register-map-reference/)
- [RK730 起動とシャットダウン: パワー, ADC 録画と DAC 再生](/ja/articles/rk730-power-adc-dac-sequences/)

<!-- datasheet-related-20261110 -->
## その他のチップデータシート {#other-chip-datasheets}

これらのリンクは、クロスプラットフォームの読み取りをサポートし、電気条件とピンは交換できません。

- [RK3506B](/ja/articles/rk3506b-datasheet-v10/)
- [RK3576](/ja/articles/rk3576-datasheet-v10/)
- [RK3588](/ja/articles/rk3588-datasheet-v14/)
- [RK3528](/ja/articles/rk3528-datasheet-v10/)
- [RK3568](/ja/articles/rk3568-datasheet-v12/)
