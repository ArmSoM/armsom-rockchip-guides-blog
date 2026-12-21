---
title: RK3308B-SデータシートV1.0:ダウンロード、オーディオアーキテクチャ、電気ガイド
description: 72ページRK3308B-S V1.0マニュアルをダウンロードして、B-S / H-Sの違い、パッケージ図面、オーディオ、電気および熱データを確認します。
excerpt: 72ページRK3308B-S V1.0マニュアルをダウンロードして、B-S / H-Sの違い、パッケージ図面、オーディオ、電気および熱データを確認します。
translation_key: rk3308bs-datasheet-v10
slug: rk3308bs-datasheet-v10
lang: ja
date: '2026-11-02'
author: ArmSoM
category: production
products:
- P2pro
tags:
- RK3308B-S
- RK3308
- プチプロ
- オーディオ
- クラウド
- ArmSoM
image: /assets/rk3308bs/block-diagram.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![オリジナルイラスト — RK3308B-S](/assets/rk3308bs/block-diagram.webp)

オリジナルの**RK3308B-SデータシートV1.0、2021-10、72ページ**をダウンロードし、このエンジニアリングガイドをアーキテクチャ、オーディオ、パッケージング、電気限界、熱データにダウンロードしてください。 ラインバイラインの翻訳ではありません。ボールマップ、ピンマルチプレックス、電気テーブルはPDFに保存されます。

## ダウンロードとバリエーションのスコープ {#download-and-variant-scope}

[RK3308B-SデータシートV1.0](/assets/rk3308bs/Rockchip-RK3308B-S-Datasheet-V1.0-20211010.pdf)をダウンロード

ドキュメントは、**RK3308B-SとRK3308H-S**の両方をカバーしています。 H-S の統合 64MB DDR2 は B-S の機能ではないです。 パッケージ、ボールマップおよび熱テーブルのバリアント見出しを読みます。 P2 Pro は B-S を使用します。DDR をインストールし、オプションのストレージは設定に依存します。

| ページの先頭へ | コンテンツ |
|---|---|
| 7–14 | CPU、ストレージ、ディスプレイ、オーディオ、接続 |
| 15 / 16 | B-S / H-Sブロック図 |
| 17–20 | 多彩な印、パッケージおよび次元 |
| 21–28 | 多彩なボールマップ |
| 29–33 | B-Sピン番号リスト |
| 34–65 | パワー、機能IO、マルチプレックス、IOタイプ |
| 66–71 | 絶対限界、推薦された条件およびインターフェイス/オーディオ電気データ |
| 72 | 両方の変形のための熱参照 |

## 計算、メモリおよびストレージ {#compute-memory-and-storage}

4アームv8-A コアテックス A35 コアは、NEON をサポートします。 マニュアルは、32KB L1命令キャッシュ、32KB L1データキャッシュ、256KB L2と256KB SRAMをリストします。 外部 16ビット DDR2/DDR3/DDR3L/LPDDR2 は 512MB までのアドレスを扱います。

eMMCはCMDのキューなしで明示的にHS200まで4.41/4.51/5.0/5.1、1/4/8ビットおよび最高サポートします。 非同期NAND、SPI NOR/NAND、SDもリストされている。これはすべてのボードがそれらをすべてポップスレートを意味しません。

## 音声接続パスをフォロー {#follow-the-audio-connection-path}

| 機能 | V1.0 説明と資格 |
|---|---|
| リファレンス | 24ビットADC、最大8マイクロホンチャンネル。 24ビットステレオDAC |
| PDM | ステレオマイク8台まで |
| I2S_8CH | 4つのコンポーネント: 0/1 外部 IO、2/3 を内部コーデックに接続します |
| TDM | 対応するI2Sコントローラーをシェア。192kHz@2CH、48kHz@8CH がリストされている |
| VAD | マルチチャネルプレ/ポストエベントストレージオプションによるシングルマイクアクティビティ検出 |
| SPDIF | TX/RXおよびHDMI ARCの機能は、オンボードHDMIのビデオ ポートではなく、 |

コントローラー、内部リンクおよび板ポートは異なるレベルです。 チャンネル数やレートを乗ったり、各インターフェイスを一緒に追加したりしないでください。 VADは、ウェイクワードや完全な認識アルゴリズムではありません。

## オリジナルパッケージイラスト {#original-package-illustrations}

![RK3308B-S の印、元のページ 17](/assets/rk3308bs/marking.webp)

![RK3308B-Sの上、側面および底パッケージのビュー、元のページ 18](/assets/rk3308bs/package.webp)

マニュアルはTFBGA355を仕様します。 正式な寸法とPCBの足跡の許容を、Webイメージを測定するのではなく使用してください。 隣接するH-Sパッケージ図面は、代替されてはならない。

## 電気・熱条件を保ち、 {#preserve-electrical-and-thermal-conditions}

| パラメータ | B-S V1.0 |
|---|---|
| 最大 A35 周波数、ページ 67 | 1.1GHz |
| 推奨CPU供給 | 最小TBD、タイプ0.90V、最高TBD |
| おすすめの周囲のタ | 最小/最大25 / 85°C、最小/タイプ/最大 |
| 最高の接合温度 | 125°C;熱支部はそれの下でとどまる必要があります |
| θJA / θJB / θJC | 45 / 35 / 15°C / W、メーカーの参照値 |

熱条件: 4 層テスト PCB、101.6×114.3mm、1.6mm の厚い、包囲された 25°C。 これらはP2 Proボードの測定ではなく、直接封入された製品温度を予測しません。 Codec の現在のところは、指定されたコーデック供給ドメインとモードではなく、全ボードの電源を参照します。

## 公開ページの違い {#differences-from-public-webpages}

P2 Pro ページの状態 1.2GHz/1.3GHz; この電気テーブルは、1.1GHz を言います。 B-S が 1080p と言ったときに、一般的な RK3308 ページは 720P ディスプレイを言います。 配信されたハードウェアに適用される、推測するよりもソースを保存します。 P2 Pro の文書化 0–70°C の範囲はチップ 0–85°C の範囲にならない。

元のファイルと透かしは変更されません。 シリコンリビジョン、リリースされたドキュメント、BSP、供給、回路図、測定を実装前に検証します。 ハードウェアテストは、このシリーズでは行いません。

## 関連記事・公式リソース {#related-articles-and-official-resources}

- [RK3308B-S 説明:音声、音声、接続された組み込みデバイス](/ja/articles/rk3308bs-chip-guide/)
- [ArmSoM P2 Pro:マイクキャプチャ、音声インタラクション、ネットワークオーディオ](/ja/articles/p2pro-voice-audio-applications/)
- [ArmSoM P2 Pro:IoT取得と軽量ゲートウェイ開発](/ja/articles/p2pro-iot-lightweight-gateway/)
- [Rockchipオーディオ](/ja/articles/023-rockchip-audio/)
- [RockchipRK3308](https://www.rock-chips.com/a/cn/product/RK33xilie/2018/0614/908.html)
- [P2 Pro — Docs](https://docs.armsom.org/armsom-p2pro)
- [P2 Pro — ArmSoM](https://www.armsom.org/product-page/p2pro)
- [P2 Pro — BSP](https://github.com/ArmSoM/armsom-p2pro-bsp)
