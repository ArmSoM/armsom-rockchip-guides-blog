---
title: 'RKNN3 演算子はチェックします: サポートされている名前が十分でない理由'
description: マニュアルにリストされている演算子があらゆるモデルで動作しなければならないと、一般的な変換ミスは仮定しています。
excerpt: マニュアルにリストされている演算子があらゆるモデルで動作しなければならないと、一般的な変換ミスは仮定しています。
translation_key: rknn3-v120-operator-audit
slug: rknn3-v120-operator-audit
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
image: /assets/rknn3-v120/rknn3-v120-operator-audit-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-operator-audit-en.webp
social_image_alt: 'オペレータ制約: 在庫グラフノード → 対象セクションを選択 → チェックタイプと形状 → 最小限のケースを作成する'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

マニュアルにリストされている演算子があらゆるモデルで動作しなければならないと、一般的な変換ミスは仮定しています。 デプロイメントは、ターゲットハードウェア、データタイプ、形状、属性の組み合わせ、コンパイル時にどの値が知られるかにも依存します。

> 正式な文書に基づくオリジナルの技術解釈と実装ガイドです。 このワークフローはArmSoMハードウェアで検証されていない。 展開前にターゲットチップ、SDK、ランタイム、ドライバー、ファームウェアをマッチング。

[![オペレータ制約: 在庫グラフノード → 対象セクションを選択 → チェックタイプと形状 → 最小限のケースを作成する](/assets/rknn3-v120/rknn3-v120-operator-audit-en.webp)](/assets/rknn3-v120/rknn3-v120-operator-audit-en.svg)

※原本ArmSoMワークフローイラストはハードウェアテスト結果ではありません。 ベクトル版のイメージを開きます。*

## 正しいプラットフォームセクションを開く {#open-the-correct-platform-section}

V1.2.0 参照は RK182X および RK3572 を分けます。 エントリーは、Subgraph、RegEmit、NRV、NRVReg、Runtime/Simulatorなどの実装ラベルで、タイプ、寸法、パラメータの制限を記述します。 文書化されたパスは、すべてのターゲットで同じ実行を行わない。

サポートされている名前のリストのスクリーンショットだけでなく、正確なエントリとSDKバージョンを録画します。

## 在庫グラフノードが最初に {#inventory-graph-nodes-first}

この編集者は、外部の重みデータをロードすることなく構造を読みます。 RKNN3の互換性は決定しません:

```python
from collections import Counter
import onnx

model = onnx.load("model.onnx", load_external_data=False)
counts = Counter((node.domain or "ai.onnx", node.op_type)
                 for node in model.graph.node)
for (domain, op_type), count in sorted(counts.items()):
    print(domain, op_type, count)
```

ONNX が必要です。 出力を審査の開始点として使用して下さい、自動サポート 証明書。

## 個々のノードインスタンスをレビューする {#review-individual-node-instances}

| チェック | 質問 |
| --- | --- |
| タイプ | 入力、重量、出力タイプは何ですか? |
| 形状 | 寸法、バッチ、ダイナミックレンジは定義されていますか? |
| 属性 | 特定の組み合わせは制限されていますか? |
| 定数: | コンパイル時に必要な値が使えますか? |
| ネグバーズ | トランスポーズ、放送、またはフュージョンの変更制約はありますか? |

同じ演算子名を持つ2つのノードは異なる形状を持つことができます。 初回のみの発生を想定して、失敗したケースを見逃す可能性があります。

## 再現性のある問題に減少 {#reduce-to-a-reproducible-problem}

失敗ノードの周りに必要な入力と関係を保ち、小さなグラフが故障を再現するかどうかをテストします。 単純化が削除されると、変更されたものや条件を増分的に復元します。

専用モデルでは、マッチング寸法の合成データと構造上の問題が分離されることがあります。 精度の問題は、最終的に実際の入力や信頼できる参照出力を必要とします。

## 無効なモデルが書き換える {#revalidate-model-rewrites}

オペレータの交換には、行動比較や別の変換が必要です。 成功するビルドは、コピー、CPU の作業や数値変更をまだ導入できます。 修正、終了までの時間とメモリを一緒にチェックします。 RKNN3のコンパイルはここに行わなかった。 在庫スクリプトは公式の制約リファレンスを置き換えません。

## ArmSoM ベースのプロジェクトを計画する {#plan-an-armsom-based-project}

ArmSoMボードがアプリケーションホストとして見なされる場合、 [Sige7](https://www.armsom.org/sige7)、 [Sige5](https://www.armsom.org/sige5)、 [CM5](https://www.armsom.org/cm5) の製品情報から始めます。 実際のボードとキャリアリビジョンのインターフェイス、電源、OSイメージ、ドライバを確認します。 これらは、RK182Xモジュールのプラグインとプレイの互換性の要求ではなく、ホスト選択参照です。 RK3588 / RK3576 の統合 NPU は、対応する RKNN Toolkit2 スタックを使用します。これらのホストの 1 つを選択すると、内部 NPU を RKNN3 に移動しません。

関連インターフェースとモジュールのドキュメンテーション: [RK182X M.2](/ja/articles/rk182x-m2-module-guide/)・[RK182X SO-DIMM](/ja/articles/rk182x-sodimm-module-datasheet/)・[RK3572データシートV1.0](/ja/articles/rk3572-datasheet-v10/)

## 公式のドキュメントとバージョン {#official-documentation-and-version}

正式リポジトリスナップショット`141883c8e11b0`に基づいて、2026-11-14でチェック。 完全なインターフェイス、変数および制限のための源を相談して下さい。 本記事は、マニュアルやPDFの完全版の複製物には代えません。

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/07_RKNN3_Supported_Operators_and_Constraints_Reference_V1.2.0.pdf">オフィシャル英語PDF(V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/07_RKNN3_%E7%AE%97%E5%AD%90%E6%94%AF%E6%8C%81%E4%B8%8E%E7%BA%A6%E6%9D%9F%E5%8F%82%E8%80%83_V1.2.0.pdf">中国語(簡体)のPDF(V1.2.0)</a>
- [すべての公式文書](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## 読書順序 {#reading-order}

- [シリーズ概要](/ja/articles/rknn3-v120-platform-guide/)
- 前: [RKLLM3 Server: ローカルの推論からアプリケーション API への段階的なパス](/ja/articles/rknn3-v120-rkllm-server/)
- 次: [RKNN3 MoEエクスポート: フルモデルの前にルートされた専門家を検証](/ja/articles/rknn3-v120-moe-export/)
