---
title: RK3588データシートV1.4:ダウンロード、ブロック図、パッケージおよび電気ガイド
description: RK3588データシートV1.4:ダウンロード、ブロック図、パッケージおよび電気ガイド。 仕様、統合ガイダンス、および応用アイデアを記述しました。
excerpt: RK3588データシートV1.4:ダウンロード、ブロック図、パッケージおよび電気ガイド。 仕様、統合ガイダンス、および応用アイデアを記述しました。
translation_key: rk3588-datasheet-v14
slug: rk3588-datasheet-v14
lang: ja
date: '2026-11-02'
last_modified_at: '2026-12-01'
author: ArmSoM
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- AIM7
- Sige7
- LM7
- Rockchip
- ArmSoM
image: /assets/rk3588/block-diagram.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

**RK3588データシートV1.4、更新2022-05-24、機能、パッケージ、ピン、電気条件および熱管理上の34ページ**が含まれています。 ラインバイラインの翻訳ではなく、読み書きガイドです。 元のファイルはすべて保存されます。

[RK3588データシートV1.4 オリジナルPDF](/assets/rk3588/Rockchip-RK3588-Datasheet-V1.4-20220524.pdf)をダウンロード

## ドキュメントマップ {#document-map}

| ページの先頭へ | コンテンツ | 利用条件 |
|---|---|---|
| 6–16 | CPU、メモリ、NPU、ビデオ、ディスプレイ、インターフェイス | システムアーキテクチャと機能レビュー |
| 16 | ブロック図 | ブロックとマルチプレックス |
| 17–19 | マーキング、パッケージ寸法、MSL、ボール素材 | パッケージ/製造の参照 |
| 19–27 | ピン番号テーブル | SoC信号とパワードメイン |
| 28 | 絶対最大定格 | 制限、推奨動作ポイントなし |
| 29–33 | 推奨条件とインターフェイス特性 | パワーと信号の設計 |
| 34 | 熱管理 | 条件の記載された条件の参照 |

## 建築と計算 {#architecture-and-compute}

![RK3588 V1.4ブロック図](/assets/rk3588/block-diagram.webp)

4 A76と4 A55コアは、3MB L3を共有しています。 各A76には512KB L2と各A55 128KB L2があります。 32GBアドレス空間まで、16ビットの4チャンネル対応LPDDR4/4X/5に対応 NPU は 6 TOPS に、INT4/INT8/INT16、FP16、BF16 および TF32 によってリストされている評価されます。 チップフォーマットは、すべてのツールバージョンですべてのオペレータの組み合わせを保証するものではありません。

## ビデオ、ISPおよびソースの曖昧さ {#video-isp-and-source-ambiguities}

詳細なエントリは、H.265/VP9/AVS2 8K60、H.264 8K30、AV1 4K60デコード、H.264 / H.265 8K30エンコーディング。 ISPモードには、デュアルISP 48M@15および32M@30、シングルISP 16M@30が含まれます。 それらを適用する際に完全な解像度とモードを保持します。

JPEGデコーダは、見出しに不整合性、ページ9の端に「エンベデッド4エンコーダユニット」をサブセクションします。 このページは、PDFの元の保存元であり、デザインに関する明確化を要求する4つのデコーダに黙って変更しません。 パブリックページやPDFもグラフィックAPI、ISP、DPの説明と異なる。 このガイドは、最新の文書を呼び出しずに名前付きリビジョンにその主張を固定します。

## パッケージおよび次元 {#package-and-dimensions}

![マーク・トップビュー 17ページ](/assets/rk3588/marking-top.webp)

![ボトムとサイドビュー、ページ 18](/assets/rk3588/package-bottom-side.webp)

![パッケージ次元のテーブル、ページ19](/assets/rk3588/package-dimensions.webp)

FCBGA1088Lは23×23mmボディ、わずかな0.36mmの球の直径および0.65mmピッチ、MSL3およびSnAgCuの球材料を持っています。 V1.4の技術的なリビジョンには、パッケージ寸法と図が含まれます。 公正な寸法だけでなく、フルトレースや公式デザインファイルからPCBフットプリントを構築します。

## 電気および熱設計 {#electrical-and-thermal-design}

ページの30は、2.2-2.4GHz、GPU/NPUとして最大CPU周波数を1000MHzおよび周囲の動作として0-80°Cとして提供します。 これらは、すべてのボード上の持続的な最大クロックを保証するものではありません。

このページ 34 は、125°C の下の接合温度と θJA=8.7, θJB=3.5, θJC=0.12°C/W をリストする必要があります。 テキストは、シミュレーションリファレンスを10層の114×101mm PCBと25°C周囲に呼び出し、物理的検証の対象となります。 任意のヒートシンク、エンクロージャ、LM7/AIM7モジュールに直接適用することはできません。 接合部と周囲温度は異なる量です。

## ArmSoM ハードウェアで使用 {#using-it-with-armsom-hardware}

Sige7 ユーザーは、ボードの電源と冷却から始める必要があります。 AIM7のキャリアはモジュールのコネクターの検討を要求します;LM7の設計はLGAモジュールの足跡および供給の指定を要求します。 SoC の球はモジュールのコネクター ピンではないです。 ここに電気パラメーターが再試行されず、PDFと元の図のマークが保存されます。

## シリーズ・製品リンク {#series-and-product-links}

- [RK3588 説明: 8 CPU コア、6 TOPS NPU および高速拡張](/ja/articles/rk3588-chip-guide/)
- [AIM7 は、Jetson Nano/Orin の代替手段として:ハードウェアレビューと RKNN 移行](/ja/articles/aim7-jetson-nano-orin-alternative/)
- [Sige7とLM7:試作から製品までの6つのRK3588アプリケーションパス](/ja/articles/sige7-lm7-rk3588-applications/)
- [ArmSoM AIM7](https://docs.armsom.org/armsom-aim7)・[Sige7](https://docs.armsom.org/armsom-sige7)・[LM7](https://docs.armsom.org/armsom-lm7)

## 参考資料 {#references}

- [RockchipRK3588](https://www.rock-chips.com/a/en/products/RK35_Series/2022/0926/1660.html)
- [ArmSoM AIM7](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://docs.armsom.org/armsom-lm7)
- [NVIDIA Jetson モジュール](https://developer.nvidia.com/embedded/jetson-modules)
- [RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)


<!-- datasheet-related-20261110 -->
## その他のチップデータシート {#other-chip-datasheets}

これらのリンクは、クロスプラットフォームの読み取りをサポートし、電気条件とピンは交換できません。

- [RK3506B](/ja/articles/rk3506b-datasheet-v10/)
- [RK3576](/ja/articles/rk3576-datasheet-v10/)
- [RK3528](/ja/articles/rk3528-datasheet-v10/)
- [RK3568](/ja/articles/rk3568-datasheet-v12/)
- [RK730](/ja/articles/rk730-audio-codec-design/)
