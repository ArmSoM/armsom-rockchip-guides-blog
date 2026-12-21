---
title: 'RK3588S の可聴周波ハードウェア: I2S、PDM およびマイクロフォンの配列'
description: 'RK3588S オーディオハードウェア: I2S、PDM、マイクアレイ。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。'
excerpt: 'RK3588S オーディオハードウェア: I2S、PDM、マイクアレイ。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。'
translation_key: rk3588s-audio-hardware-design
slug: rk3588s-audio-hardware-design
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
image: /assets/localized/figures/en/92c4801a8501333919df.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S の可聴周波ハードウェア: I2S、PDM およびマイクロフォンの配列

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.3.9;3.4§.18

## 内部および外部インターフェイスを分けて下さい {#separate-internal-and-external-interfaces}

唯一の 4 つの 11 の I2S インターフェイスは外部に露出します。, 他の人はビデオを提供します。. I2S0/1は8つのチャネルおよびI2S/PCM/TDMを支えます、一方I2S2/3は2チャネルI2S/PCMを提供します。 内部カウントはキャリアポートカウントではありません。 コードc/ADC/DAC を選択した後、マスター/スレーブ、MCLK、SCLK/LRCK、単語幅、サンプルレートを定義します。

## 時計とアナログパスを一緒にレビューする {#review-clocks-and-analog-paths-together}

複数のI2S/PDM装置にダイシーチェーンクロックを使用し、長い枝を避ける。 ガイドは、SoCで22Ω以上を推奨し、別途ガードクロックルートをお勧めします。 マイクとアンプはDDR、ディスプレイ、RF、インダクタから離れたパスを保ちます。 再生参照で配列は、チャンネル同期とソフトウェアマッピングチェックを必要とし、単に聞こえない録画ではなく、.

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| 外部 I2S | 4グループ |
| I2S0/1; I2S2/3 | 8チャンネル; 2チャンネル |
| 源の幅/サンプル率 | 16～32bit/192kHzまで |
| 時計シリーズ参照 | 22Ω |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S オーディオハードウェア: I2S、PDM、マイクアレイ・ 2-132](/assets/localized/figures/en/92c4801a8501333919df.webp)](/assets/localized/figures/en/92c4801a8501333919df.webp)

中国語オリジナル・PDF 124・2-132

[![RK3588S オーディオハードウェア: I2S、PDM、マイクアレイ・ 2-138](/assets/localized/figures/en/8d26d4ab13b9fdb4b9d1.webp)](/assets/localized/figures/en/8d26d4ab13b9fdb4b9d1.webp)

中国語オリジナル・PDF 132・2-138

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S DPとeDP:共有PHY、AUXとカップリング](/ja/articles/rk3588s-dp-edp-hardware-design/)
- [RK3588S イーサネット ハードウェア: GMAC、PHY およびクロックの方向](/ja/articles/rk3588s-gmac-hardware-design/)
