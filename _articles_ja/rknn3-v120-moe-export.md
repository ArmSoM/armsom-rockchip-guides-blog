---
title: RKNN3 MoEエクスポート:フルモデルの前にルーティングされた専門家を検証
description: MoEは、保存された合計パラメータから1つの計算に使用されている専門家を分離します。
excerpt: MoEは、保存された合計パラメータから1つの計算に使用されている専門家を分離します。
translation_key: rknn3-v120-moe-export
slug: rknn3-v120-moe-export
lang: ja
date: '2026-11-14'
author: ArmSoM
category: ai
products: []
reference_products:
- Sige7
- Sige5
- CM5
tags:
- RKNN3
- RK182X
- RK3572
- Rockchip
- ArmSoM
- V1.2.0
image: /assets/rknn3-v120/rknn3-v120-moe-export-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-moe-export-en.webp
social_image_alt: MoEモデルエクスポート:エキスパート構造の検査 → 体重のレイアウトの確認 → 1層の検証 → モデルとデバイスを検証
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

MoEは、保存された合計パラメータから1つの計算に使用されている専門家を分離します。 Edge デプロイメントは、アクティブなパラメータ数よりも多く必要です。重み、ルーティング、キャッシュ、および完全モデルのリソースはすべて問題です。

> 正式な文書に基づくオリジナルの技術解釈と実装ガイドです。 このワークフローはArmSoMハードウェアで検証されていない。 展開前にターゲットチップ、SDK、ランタイム、ドライバー、ファームウェアをマッチング。

[![MoEモデルエクスポート:エキスパート構造の検査 → 体重のレイアウトの確認 → 1層の検証 → モデルとデバイスを検証](/assets/rknn3-v120/rknn3-v120-moe-export-en.webp)](/assets/rknn3-v120/rknn3-v120-moe-export-en.svg)

※原本ArmSoMワークフローイラストはハードウェアテスト結果ではありません。 ベクトル版のイメージを開きます。*

## 輸出境界を特定する {#identify-the-export-boundary}

V1.2.0 適応ガイドは、`rknn::exUnifiedMoE` を介してルートされた専門家を表しています。 共有専門家と組み合わせは、そのノードの外側に残っています。 現行のバッチ制約は1で、行列重量は`[in,out]`を使用します。

トランスポーズを決める前に元の重量のレイアウトを確認します。 転写を2回塗布すると、明らかに可塑性寸法を残しながら正しい表現を腐らせることができます。

## 数値証拠から分離された構造 {#separate-structure-from-numerical-evidence}

| インタビュー | 証拠 |
| --- | --- |
| 構造: | エキスパート、ルーティング、入力/出力と組み合わせポイント |
| 体重 | レイアウト、パッキング、dtypeおよびチェックサム |
| 数値的な動作 | 同一入力の参照出力とエラー |
| フルモデル | 応用出力および質のメートル |

構造的レビューは、すべての数値エラーを検出できません。 数値テストは、ブランチごとに行わない場合があります。 証拠の形態は両方必要です。

## レイヤー結果を使用してモデルの失敗を説明 {#use-a-layer-result-to-explain-a-model-failure}

固定層の入力を保存することは、生成された最終回答だけを維持するよりも、より有用です。 参照がルートされた専門家だけか完全なモジュールを含んでいるかどうか決定し、そして同等の出力を比較して下さい。

エラーの最大値と位置を平均誤差とともに調べます。 少数のトークンが鋭く分散する場合、平均的な非表示ローカル障害を通知する代わりに入力カバレッジを展開します。 レイアウトの変更、ルーティング、定量化を一度に行います。

## 未サポートのオプションを明示的に処理 {#treat-unsupported-options-explicitly}

セクション3.2は、`enable_moe_tc`を実装/サポートされていないとマークします。, それを有効にする方法を説明するにもかかわらず、. 本記事では、使用不能と初期評価のデフォルト無効設定を保持しています。

ドキュメントのパラメータ名は、配信可能な機能の証明ではありません。 バージョン、機能の状態、検証結果をまとめて保存します。

## 製品の受入を継続 {#continue-toward-product-acceptance}

レイヤー検証後、フルモデルのメモリ、スタートアップ、持続的なインフェレンスとリカバリーを測定します。 あらゆるコンテキストのプルーフとして、ワンショートプロンプトを使用してではなく、入力サイズ全体で結果を確立します。 ここにはMORE変換や測定を行いません。ArmSoM製品にはモデル容量や世代別速度の要求はありません。

## ArmSoM ベースのプロジェクトを計画する {#plan-an-armsom-based-project}

ArmSoMボードがアプリケーションホストとして見なされる場合、 [Sige7](https://www.armsom.org/sige7)、 [Sige5](https://www.armsom.org/sige5)、 [CM5](https://www.armsom.org/cm5) の製品情報から始めます。 実際のボードとキャリアリビジョンのインターフェイス、電源、OSイメージ、ドライバを確認します。 これらは、RK182Xモジュールのプラグインとプレイの互換性の要求ではなく、ホスト選択参照です。 RK3588 / RK3576 の統合 NPU は、対応する RKNN Toolkit2 スタックを使用します。これらのホストの 1 つを選択すると、内部 NPU を RKNN3 に移動しません。

関連インターフェースとモジュールのドキュメンテーション: [RK182X M.2](/ja/articles/rk182x-m2-module-guide/)・[RK182X SO-DIMM](/ja/articles/rk182x-sodimm-module-datasheet/)・[RK3572データシートV1.0](/ja/articles/rk3572-datasheet-v10/)

## 公式のドキュメントとバージョン {#official-documentation-and-version}

正式リポジトリスナップショット`141883c8e11b0`に基づいて、2026-11-14でチェック。 完全なインターフェイス、変数および制限のための源を相談して下さい。 本記事は、マニュアルやPDFの完全版の複製物には代えません。

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/08_RKNN3_MoE_ONNX_Export_And_Conversion_Guide_V1.2.0.pdf">オフィシャル英語PDF(V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/08_RKNN3_moe%E7%BB%93%E6%9E%84%E5%AF%BC%E5%87%BA%E9%80%82%E9%85%8D%E8%AF%B4%E6%98%8E_V1.2.0.pdf">中国語(簡体)のPDF(V1.2.0)</a>
- [すべての公式文書](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## 読書順序 {#reading-order}

- [シリーズ概要](/ja/articles/rknn3-v120-platform-guide/)
- 前: [RKNN3 オペレータは、サポート名が十分でない理由](/ja/articles/rknn3-v120-operator-audit/)をチェックします
- 次: [RKNN3 MCP: 展開作業を見直し、回復可能にする](/ja/articles/rknn3-v010-mcp-deployment/)
