---
title: RK3588 解説：8 コア CPU、6 TOPS NPU、高速拡張インターフェース
description: RK3588 の仕様、組み込み時の注意点、応用例を図とともに紹介します。
excerpt: RK3588 の仕様、組み込み時の注意点、応用例を図とともに紹介します。
translation_key: rk3588-chip-guide
slug: rk3588-chip-guide
lang: ja
date: '2026-11-02'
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
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RK3588は、コンピューティング、イメージング、ビデオ、および高速周辺機器を1つのプラットフォームで組み合わせています。 ArmSoMは、ダイレクトアプリケーションプロトタイピング用のSige7、取り外し可能なモジュール設計用AIM7、LGA統合用LM7の3つの出発点を提供しています。 データが入力する方法から、処理され、システムを残して、ハードウェアを選択します。

![元のRK3588のブロック図、V1.4のページ16](/assets/rk3588/block-diagram.webp)

## 建築と責任を計算する {#compute-architecture-and-responsibilities}

| ブロック | Datasheet V1.4 説明 | エンジニアリングの役割 |
|---|---|---|
| CPU | 4×の皮質A76 + 4×の皮質A55の共有された3MB L3 | アプリケーションロジック、サービス、前処理 |
| GPU | Mali-G610 MP4、OpenGL ES 3.2、OpenCL 2.2、Vulkan 1.2 | グラフィックとドライバーサポートの計算 |
| NPU | 3つのコア、独立したまたはペア/オール3で協力する。 6 TOPSまで | 変換、サポートされたニューラルネットワーク |
| メモリ | 4つの16ビット チャネル;LPDDR4/4X/5;32GBのアドレス スペースまで | マルチタスク、モデル、フレームバッファ |
| 拡張機能 | PCIe 3.0 および PCIe 2.x/SATA/USB コンボ インターフェイス | ストレージ、周辺機器およびキャプチャシステム |

Graphics API のバージョンは、ソース文書の能力を記述します。実際の可用性は OS とドライバーに依存します。 6 TOPSはフレームレートや言語モデルトークン/s をモデル化していません。 記録精度、入力形状、オペレーター、ランタイム、エンドツーエンド測定条件。 別のチップのスペシャリティフットノートをこのRK3588ドキュメントに転送しないでください。

## どのコーデックが8K60でもない {#not-every-codec-is-8k60}

| コードC/方向 | 詳細なV1.4限界 |
|---|---|
| H.265、VP9、AVS2のデコード | 8K60 |
| H.264デコード | 8K30 |
| AV1のデコード | 4K60 |
| H.264/H.265 エンコーダ | 8K30 |

これらの制限は、指定されたコーデック構成に適用され、同時フルレートストリームを保証するものではありません。 ビデオ分析ターミナルでは、解読、再サイズ、推論、表示および保存を別に検証し、コピー、帯域幅および持続的な温度を見ます。

## ISPピクセル数にはモードが必要です {#isp-pixel-counts-require-a-mode}

V1.4 は 48M (8064×6048@15) および 32M (6528×4898@30) の二重ISPモードを、単一ISP 16M モード(4672×3504@30)リストします。 正式な参照は48MP、32MPおよび二重16MPに同一の作動条件として扱われるべきではないです。 カメラの統合はセンサーのドライバー、調整、レンズおよび同時性を必要とします。

検査プロトタイプはカメラ→ ISP→ RGAのプリプロセッシング→ NPU → CPUの決定→表示/報告に従うことができます。 照明、捕獲条件およびサンプルをモデルの最適化の前に安定させます。 これはArmSoMの検査ベンチマークではなく、提案されたパイプラインです。

## RK3588 対 RK3588S: 拡張で始まります {#rk3588-versus-rk3588s-start-with-expansion}

中央の計算ロールは似ていますが、RK3588 PCIe 3.0とHDMI入力機能はRK3588S製品仕様にコピーされてはならない。 速いSSD、外部ビデオキャプチャまたはインターフェースの組み合わせについては、SoC、回路図および露出ポートを必ず確認してください。 利用可能なインターフェイスは、すべてのマルチプレックス関数が一緒に実行できることを意味しません。

## スタート地点のArmSoMを選択 {#choose-an-armsom-starting-point}

- **Sige7:** ディスプレイ、ネットワーク、ストレージを接続して、ソフトウェアと周辺機器を検証します。
- **AIM7:** モジュールとベースボード間の開発分割のためのマッチングキャリアを評価する。
- **LM7:**はカスタム寸法、インターフェイスおよび製造の要求とプロダクトにモジュールを統合します。

ハードウェアのリビジョンとイメージに対する検証が必要です。 デバイスツリー、パワー、カメラ、冷却が作業を要求する間、アプリケーションコードとモデルの経験は、持ち運びにつながります。 これらは、性能、電力、または顧客の開発要求を測定しない選択提案です。

## シリーズ・製品リンク {#series-and-product-links}

- [AIM7 は、Jetson Nano/Orin の代替手段として:ハードウェアレビューと RKNN 移行](/ja/articles/aim7-jetson-nano-orin-alternative/)
- [Sige7とLM7:試作から製品までの6つのRK3588アプリケーションパス](/ja/articles/sige7-lm7-rk3588-applications/)
- [RK3588データシート V1.4:ダウンロード、ブロック図、パッケージおよび電気ガイド](/ja/articles/rk3588-datasheet-v14/)
- [ArmSoM AIM7](https://docs.armsom.org/armsom-aim7)・[Sige7](https://docs.armsom.org/armsom-sige7)・[LM7](https://docs.armsom.org/armsom-lm7)

## 参考資料 {#references}

- [RockchipRK3588](https://www.rock-chips.com/a/en/products/RK35_Series/2022/0926/1660.html)
- [ArmSoM AIM7](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://docs.armsom.org/armsom-lm7)
- [NVIDIA Jetson モジュール](https://developer.nvidia.com/embedded/jetson-modules)
- [RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
