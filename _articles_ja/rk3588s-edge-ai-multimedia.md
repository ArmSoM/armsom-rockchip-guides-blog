---
title: RK3588SのエッジAIとマルチメディア:CM7SまたはSige7Sで製品を計画
description: RK3588Sの加速、モデル展開および測定可能な受諾の基準の視野、表示および埋め込まれた適用を計画して下さい。
excerpt: RK3588Sの加速、モデル展開および測定可能な受諾の基準の視野、表示および埋め込まれた適用を計画して下さい。
translation_key: rk3588s-edge-ai-multimedia
slug: rk3588s-edge-ai-multimedia
lang: ja
date: '2026-11-01'
author: ArmSoM
category: ai
products:
- CM7S
- Sige7S
tags:
- RK3588S
- CM7S
- Sige7S
- ArmSoM
- Rockchip
image: /assets/rk3588s/block-diagram.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RK3588S の設計は、適切なハードウェア エンジンに作業を割り当て、不要なデータコピーを回避します。 CM7SとSige7Sは、このアプローチでポイントをスタートさせます。 以下は、顧客の展開やベンチマークの結果を確認していないアプリケーションパスを提案しています。

## ローカルビジョン分析 {#local-vision-analysis}

典型的なパイプラインは、カメラまたはストリーム入力→キャプチャ/デコード→リサイズとフォーマット変換→NPU推論→後処理→表示または結果アップロードです。 CPU は、ビジネスロジック、サポートされたビデオがハードウェアコーデックを通過し、互換性のあるイメージ変換は RGA を使用できます。また、NPU 上で実行されるサポートモデルを変換します。

![RK3588Sのハードウェア ブロック](/assets/rk3588s/block-diagram.webp)

Sige7S のプロトタイプは、検証済み入力デバイスで行います。 センサーの選択、分離またはエンクロージャの条件の要求の注文のハードウェアが要求するとき CM7S キャリアを考慮して下さい。 成功するキャプチャだけでは不十分です:暴露、白バランス、レンズの歪みとIQチューニングは、推論品質に影響を与えます。

## インタラクティブなディスプレイとマルチメディア端末 {#interactive-displays-and-multimedia-terminals}

統合グラフィックス、デコード、表示処理により、RK3588Sは、情報端末やローカルビデオアプリケーションの評価に値する価値があります。 8Kデコーダー仕様は、すべてのブラウザ、プレーヤー、コネクタ出力8Kを意味しません。 フォーマットのサポート、加速パス、ケーブルおよび表示はすべての一致しなければなりません。

ビット深さ、コーデック、字幕、UIの構成を含む実際のコンテンツをテストします。 同時にAIが実行されると、メモリの圧力、温度、エンドツーエンドレイテンシを1つのエンジンのピークスループットではなく測定します。

## 専用デバイスへの統合 {#integration-into-a-dedicated-device}

CM7Sは、アプリケーション固有のコネクタと通信インタフェースを備えたカスタムキャリアにRK3588Sコンプトを置くことができます。 システムレベルの CAN または RS485 接続には、トランシーバー、保護、時には分離が必要です。 内部コントローラーは、フィールドバスポートが完成していません。

## ソフトウェアおよび受諾の基準 {#software-and-acceptance-criteria}

RockchipのRKNN-Toolkit2リポジトリは、変換とデプロイメントツールを提供します。 古い RKNN-Toolkit は Toolkit2 と互換性がありません。 言語モデルに分けてRKNN-LLMを評価します。 選択したリリースで演算子や例をチェックします。フレームワークサポートだけでは任意のモデルのサポートを証明しません。

| ステージ | 記録 |
|---|---|
| 変換 | ツールバージョン、モデルハッシュ、入力形状、校正データセット |
| 精度: | 検証セットの前後の結果 |
| 導入事例 | ボードリビジョン、イメージ、カーネル、ドライバー、ランタイム |
| パフォーマンス | エンドツーエンドレイテンシ、スループット、CPU負荷、温度および電力 |
| 信頼性 | 長期操業、力の回復、無効な入力および貯蔵の耐久性 |

再現可能な例から、モデルとデータを紹介します。 ArmSoM のドキュメントと、このブログの RKNN 資料は開発パスを確立するのに役立ちます。 性能の要求を作る前にフレーム率、力および正確さを目標プロダクトで測定して下さい。


## さらなる読書と製品リソース {#further-reading-and-product-resources}

- [RK3588S 説明: 8 CPU コア、6 TOPS NPU および ArmSoM プラットフォーム](/ja/articles/rk3588s-chip-guide/)
- [CM7S と Sige7S：RK3588S 開発プラットフォームの選び方](/ja/articles/cm7s-sige7s-rk3588s-selection/)
- [RK3588Sデータシート V1.3:ダウンロード、ブロック図とハードウェア読書ガイド](/ja/articles/rk3588s-datasheet-v13/)

### 製品と開発リソース {#products-and-development-resources}

- [CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)
- [Rockchip RKNN-ツールキット2](https://github.com/airockchip/rknn-toolkit2)・[RKNN-LLM](https://github.com/airockchip/rknn-llm)

- [RKNN-Toolkit2 V2.5.0:YOLOv5](/ja/articles/rknn-v250-sdk-quickstart-yolov5/)
- [RockchipMPP](/ja/articles/089-rockchip-mpp/)
- [RGA IM2D API](/ja/articles/129-rockchip-rga-im2d-api/)
