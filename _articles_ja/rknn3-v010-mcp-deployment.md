---
title: 'RKNN3 MCP: 展開作業を見直し、回復可能にする'
description: 自然言語は、ツールを使いやすくすることができますが、エンジニアリングデリバリーは、トレーサブルな計画、入力、受諾条件を必要とします。
excerpt: 自然言語は、ツールを使いやすくすることができますが、エンジニアリングデリバリーは、トレーサブルな計画、入力、受諾条件を必要とします。
translation_key: rknn3-v010-mcp-deployment
slug: rknn3-v010-mcp-deployment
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
- V0.1.0
image: /assets/rknn3-v120/rknn3-v010-mcp-deployment-en.webp
social_image: /assets/rknn3-v120/rknn3-v010-mcp-deployment-en.webp
social_image_alt: MCP導入検討:タスクを定義し、アクセス → 計画を見直し → ローカル操作の記録 → 成果物と結果を受け取る
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

自然言語は、ツールを使いやすくすることができますが、エンジニアリングデリバリーは、トレーサブルな計画、入力、受諾条件を必要とします。 RKNN3 MCP は、十分な証拠として「失業成功」を受け入れるのではなくワークフローの支援として扱う。

> 正式な文書に基づくオリジナルの技術解釈と実装ガイドです。 このワークフローはArmSoMハードウェアで検証されていない。 展開前にターゲットチップ、SDK、ランタイム、ドライバー、ファームウェアをマッチング。

[![MCP導入検討:タスクを定義し、アクセス → 計画を見直し → ローカル操作の記録 → 成果物と結果を受け取る](/assets/rknn3-v120/rknn3-v010-mcp-deployment-en.webp)](/assets/rknn3-v120/rknn3-v010-mcp-deployment-en.svg)

※原本ArmSoMワークフローイラストはハードウェアテスト結果ではありません。 ベクトル版のイメージを開きます。*

## 業務を請負業者から分離 {#separate-the-service-from-the-executor}

V0.1.0 ガイドは、MCP Server に知識、計画、パラメータチェック、タスク・ステート管理を割り当てます。 ローカルまたはワークサーバ環境でクライアントエージェントを介して実行されるモデル処理とボード操作。 ガイドは、MCP Server がクライアントファイルを直接読み出し、クライアントプログラムを実行していない状態です。

エージェントのツールが実際に送信、読み込み、実行するサービスと操作の両方を評価します。 サーバ側の境界は、完全なワークフローがデータを送信できないことを証明しません。

## エージェントに具体的なタスクを割り当てる {#give-the-agent-a-concrete-task}

この編集要件テンプレートはコマンドを実行しません。

```text
Target chip and board revision:
SDK, Runtime and firmware versions:
Model path and checksum:
Input shapes and preprocessing:
Required output and quality threshold:
Allowed directories and device access:
Actions requiring human approval:
Evidence required for completion:
```

明確な目標と境界は、サポートされていないモデル、不足している依存関係および実行前の不要なアクセスを調べるのに役立ちます。

## 確認可能なチェックポイントを使用する {#use-reviewable-checkpoints}

| ステージ | インタビュー |
| --- | --- |
| 解析 | モデル、プラットフォームおよび環境適合 |
| 企画・制作 | 変化とアーティファクトの集中化 |
| 実行手順 | コマンド、ログ、値とファイルを返す |
| 認証 | 精度、デバイス結果、残りの作業 |
| ハンドオーバー | 所在地、バージョンおよび回復手順 |

完成したツールコールは完成したプロジェクトではありません。 ファイル作成、変換、デバイス実行、アプリケーション受け入れが異なる結果です。

## 接続前にアクセスを把握 {#understand-access-before-connecting}

ドキュメントエンドポイントは、ストリーム可能なHTTPを使用して、`https://rknn-mcp.rock-chips.com/mcp`です。 この記事では、エージェントの設定、モデルのアップロード、またはデバイスアクセスの承認を行うことはできません。

マッチングツールを用意し、境界モデル解析タスクで開始します。 選択した作業が実際にデバイス検証を必要とする場合にのみ、ボード接続情報を供給します。

## 回復証拠ベースの {#make-recovery-evidence-based}

最後の成功ステージ、アーティファクトチェックサム、環境記録、未解決の問題を保存します。 ストール結果を再利用する代わりに、それらのレコードを再開する前に確認します。 ArmSoM プロジェクトでは、再現可能なデバイス動作とアプリケーション基準は、最終的な自動化ステップに到達するだけでなく、受諾を決定します。

## ArmSoM ベースのプロジェクトを計画する {#plan-an-armsom-based-project}

ArmSoMボードがアプリケーションホストとして見なされる場合、 [Sige7](https://www.armsom.org/sige7)、 [Sige5](https://www.armsom.org/sige5)、 [CM5](https://www.armsom.org/cm5) の製品情報から始めます。 実際のボードとキャリアリビジョンのインターフェイス、電源、OSイメージ、ドライバを確認します。 これらは、RK182Xモジュールのプラグインとプレイの互換性の要求ではなく、ホスト選択参照です。 RK3588 / RK3576 の統合 NPU は、対応する RKNN Toolkit2 スタックを使用します。これらのホストの 1 つを選択すると、内部 NPU を RKNN3 に移動しません。

関連インターフェースとモジュールのドキュメンテーション: [RK182X M.2](/ja/articles/rk182x-m2-module-guide/)・[RK182X SO-DIMM](/ja/articles/rk182x-sodimm-module-datasheet/)・[RK3572データシートV1.0](/ja/articles/rk3572-datasheet-v10/)

## 公式のドキュメントとバージョン {#official-documentation-and-version}

正式リポジトリスナップショット`141883c8e11b0`に基づいて、2026-11-14でチェック。 完全なインターフェイス、変数および制限のための源を相談して下さい。 本記事は、マニュアルやPDFの完全版の複製物には代えません。

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/09_RKNN3_MCP_QuickStart_V0.1.0.pdf">オフィシャル英語PDF(V0.1.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/09_RKNN3_MCP_%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8_V0.1.0.pdf">中国語(簡体)のPDF(V0.1.0)</a>
- [すべての公式文書](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## 読書順序 {#reading-order}

- [シリーズ概要](/ja/articles/rknn3-v120-platform-guide/)
- 前: [RKNN3 MoE エクスポート: フルモデルの前にルートされた専門家を検証](/ja/articles/rknn3-v120-moe-export/)
