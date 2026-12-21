---
title: RK3308マイクロフォン配列:アナログ、I2S、PDMおよびループバック
description: RK3308マイクロフォン配列:アナログ、I2S、PDMおよびループバック。 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
excerpt: 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
translation_key: rk3308-audio-array-hardware-design
slug: rk3308-audio-array-hardware-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- P2pro
tags:
- RK3308
- ハードウェア設計
- ArmSoM
image: /assets/localized/figures/en/2d04bfe2230db6369bd5.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3308マイクロフォン配列:アナログ、I2S、PDMおよびループバック

RK3308ハードウェア設計ガイドV1.0(2018-09-14)に基づいて、2023 V1.1の互換性ノートを使用して、バリアント境界を特定します。 P2 Pro は RK3308B-S を使用します。歴史的な参照は、ボードのデザインを置き換えません。 このページの翻訳は、ページごとの完全ではありません。 ソース値はArmSoM測定ではありません。 実際のインターフェース、SDK/BSP、カーネル、ファームウェアを基板のリビジョンにチェックします。

**RK3308硬件设计指南_V1.0_20180914.pdf** · §2.3

## アルゴリズムでアナログチャンネルをアライメント {#align-analog-channels-with-the-algorithm}

RK3308は8つのADCおよび2つのDACチャネルを提供します。 6 マイク/ 2 スピーカーの例では、MIC3-MIC8 を使用して、キャプチャと MIC1-MIC2 ループバック。 それぞれ2つのMICBIAS出力は3mAを供給します。参照は6つのマイクロフォンを均等に分割しますが、実際のマイクロフォンの現在の問題はまだ起こります。 ラインアウトは外部アンプをフィードし、スピーカー出力として処理されてはならない。 HP Out PHONE_DETは、1.8Vです。 露出したチャンネルやコネクタのP2 Proの回路図を確認してください。

## 二重アカウントI2SとPDMリソースは使用しないでください {#do-not-double-count-i2s-and-pdm-resources}

I2S0_2CH、I2S0_8CHおよびI2S1_8CHはマスター/スレーブ サポート、源の192kHzおよび16–32bitまで3つの独立したインターフェイスです。 I2S1_8CH M0/M1は2つのインターフェイスではなく、muxの代替品です。 PDMには1つのコントローラーがあり、M0/M1/M2のみが選択できます。 各SDIは2つのマイクを運ぶことができます。マイクのL / Rの極性を確認してください。 連続したスタンバイボイスキャプチャでは、CLK_M_M2の代わりにガイドはPDM_8CH_CLK_S_M2を勧め、睡眠中に止まります。 SDK が完全なウェイクアルゴリズムを実装しているという、連続クロックは証明しません。

## アンプ出力用のループバックを選択します {#choose-loopback-for-the-amplifier-output}

デジタルアンプは、I2S出力/リターンループを形成することができます。 アナログループバックは減衰、ろ過およびDCの妨げを必要とします。 クラス D 出力に LC のろ過、または LC のない第 2 順序 RC の参照があるとき源の分岐器方式を使用して下さい。 ソースは、500mVの下のA / BでDC電圧を必要とします。スピーカー出力をACDに直接接続することはありません。 第二のRC参照とSOCカップリングコンデンサは、約22Hz-22kHzバンドパスを形成し、実際のアンプの値を検証します。 ローカルESDでマイクの開口部を保護します。 各チャンネルを最初に記録し、物理的順序、極性およびレベルを確認し、再生コンポレーション、エコーのキャンセルおよびスリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/

## ソースマイクとループバック割り当て {#source-microphone-and-loopback-allocation}

| 応用分野 | マイクロホン入力 | ループバック |
| --- | --- | --- |
| 6 MIC + 2 スピーカー | MIC3–MIC8 | MIC1–MIC2 |
| 6 MIC + 1 スピーカー | MIC3–MIC8 | MIC1 |
| 5 MIC + 2 スピーカー | MIC4–MIC8 | MIC1–MIC2 |
| 5 MIC + 1 スピーカー | MIC4–MIC8 | MIC3 |
| 4 MIC + 2 スピーカー | MIC5–MIC8 | MIC3–MIC4 |
| 4 MIC + 1 スピーカー | MIC5–MIC8 | MIC3 |
| 3 MIC + 1 スピーカー | MIC6–MIC8 | MIC5 |
| 2 MIC + 1 スピーカー | MIC7–MIC8 | MIC5 |

ソース:テーブル2-10、PDF33。 MIC1/2 にすべてを正規化するのではなく、異なるループバックの割り当てを保存します。 これは、P2 Proがあらゆる組み合わせを露出または検証する証拠ではないシリコンリファレンスです。

## ソース図とレビューページ {#source-figures-and-review-pages}

中国語のみのオリジナルは、このバッチでご利用いただけます。 同じソースイメージを4言語で使用し、図文を保持する。画像ラベルは翻訳されていない。 編集可能。 ページの数字は、物理的なPDFページです。

[![RK3308マイクロホン配列:アナログ、I2S、PDM、ループバック・PDF 33](/assets/localized/figures/en/2d04bfe2230db6369bd5.webp)](/assets/localized/figures/en/2d04bfe2230db6369bd5.webp)

PDF 33 データシート

[![RK3308マイクロホン配列:アナログ、I2S、PDM、ループバック・PDF 34](/assets/localized/figures/en/56220819769743100bfb.webp)](/assets/localized/figures/en/56220819769743100bfb.webp)

PDF 346 データシート

[![RK3308マイクロホン配列:アナログ、I2S、PDM、ループバック・PDF 39](/assets/localized/figures/en/854f1f4f509cbfc355b7.webp)](/assets/localized/figures/en/854f1f4f509cbfc355b7.webp)

PDF 39 データシート

[![RK3308マイクロホン配列:アナログ、I2S、PDM、ループバック・PDF 40](/assets/localized/figures/en/e060588d491b7ebf9b92.webp)](/assets/localized/figures/en/e060588d491b7ebf9b92.webp)

PDF 40 データシート

[![RK3308マイクロホン配列:アナログ、I2S、PDM、ループバック・PDF 41](/assets/localized/figures/en/3632dc592f524faeaf56.webp)](/assets/localized/figures/en/3632dc592f524faeaf56.webp)

PDF 61 データシート

[![RK3308マイクロホン配列:アナログ、I2S、PDM、ループバック・PDF 42](/assets/localized/figures/en/52c0765a78d905888a7b.webp)](/assets/localized/figures/en/52c0765a78d905888a7b.webp)

PDF 42 データシート

## ArmSoM製品とドキュメント {#armsom-products-and-documentation}

- [ArmSoM P2 Pro](https://www.armsom.org/product-page/p2pro)・[P2 Pro Docs](https://docs.armsom.org/armsom-p2pro)

## 続きを読みます {#continue-reading}

- [シリーズ内容](/ja/articles/rk3308-hardware-design-series/)
- [RK3308 起動とストレージ:クロック、FLASH_SEL と回復](/ja/articles/rk3308-clock-boot-storage-design/)
- [RK3308 パワーと DDR: レール、スタンバイ、S バリアント](/ja/articles/rk3308-power-ddr-hardware-design/)
- [RK3308周辺機器:USB、RMII、ディスプレイ、デバッグ](/ja/articles/rk3308-usb-network-peripheral-design/)
- [RK3308 熱、ESDおよび生産レビュー](/ja/articles/rk3308-thermal-esd-production-design/)
