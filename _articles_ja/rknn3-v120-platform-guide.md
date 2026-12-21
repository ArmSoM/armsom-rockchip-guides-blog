---
title: 'RKNN3 V1.2.0 プラットフォームガイド: RK182X、RK3572、ArmSoMの展開選択'
description: 'RKNN3は、アプリケーションが実行するシステムの一部として評価されるべき: チップが推論を実行する場所、データが到達する方法、および故障が再現できる方法。'
excerpt: 'RKNN3は、アプリケーションが実行するシステムの一部として評価されるべき: チップが推論を実行する場所、データが到達する方法、および故障が再現できる方法。'
translation_key: rknn3-v120-platform-guide
slug: rknn3-v120-platform-guide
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
image: /assets/rknn3-v120/rknn3-v120-platform-guide-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-platform-guide-en.webp
social_image_alt: 'プラットフォームと展開: ターゲットを識別 → デプロイメントロールを選択 → ピンソフトウェアバージョン → ベースラインを測定'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RKNN3は、アプリケーションが実行するシステムの一部として評価されるべき: チップが推論を実行する場所、データが到達する方法、および故障が再現できる方法。 ArmSoM プロジェクトでは、すべてのRockchip NPUが使用できるという新しいSDK番号は証拠ではありません。

> 正式な文書に基づくオリジナルの技術解釈と実装ガイドです。 このワークフローはArmSoMハードウェアで検証されていない。 展開前にターゲットチップ、SDK、ランタイム、ドライバー、ファームウェアをマッチング。

[![プラットフォームと展開: ターゲットを識別 → デプロイメントロールを選択 → ピンソフトウェアバージョン → ベースラインを測定](/assets/rknn3-v120/rknn3-v120-platform-guide-en.webp)](/assets/rknn3-v120/rknn3-v120-platform-guide-en.svg)

※原本ArmSoMワークフローイラストはハードウェアテスト結果ではありません。 ベクトル版のイメージを開きます。*

## 2つのシステムの役割を分けて下さい {#separate-the-two-system-roles}

リリースノートは、RK1820/RK1828のコプロセッサーの展開とRK3572の統合NPUを記述します。 最初にホストとワーキング・コミュニケーション・パスが必要です。2つ目の実行は、ターゲットの SoC で行います。 RK3588/RK3576はNPUsの使用Toolkit2を統合しました。 外部のRK182Xのホストとしてこれらの破片を使用して別の設計です。

| 作品紹介 | 第一次選考 |
| --- | --- |
| 既存のボードのNPUを使用する | チップ、ソフトウェアスタック、イメージをマッチ |
| ホストにアクセラレータを追加します。 | 配線、力、ドライバーおよび輸送を検証して下さい |
| RK3572の評価 | 実際のボードのリビジョンとSDKを特定する |

## 製品の要件をV1.2.0で読む {#read-v120-through-product-requirements}

このリリースでは、MoE、PagedAttention、LoRAの体重の輸出と文法の制約を分離します。 これらを評価の方向として扱います。モデル、メモリおよび応答時間測定の代入は行いません。

提案されたすべての更新のために、それがアドレスする製品の問題を記録します。, それが必要入力, 受諾基準とロールバックルート. クリアなアプリケーション要件のない機能が待機できます。 変数が少ないので、説明が容易になります。

## ArmSoM プロジェクト用のバージョンレコードを作成する {#create-a-version-record-for-an-armsom-project}

レコードボードとキャリアリビジョン、イメージの起源、カーネル、ランタイム、ツールキット、モデルチェックサム、テストデータバージョン。 変換やデバイス環境を別々のレコードとして保存します。 ホストを交換したり、画像を転がしたりするときは、ライブラリやハードウェアの変更からモデルの変更を区別するのに役立ちます。

成功する公式の例は、有用なベースラインです。 製品の信頼性は、代表的な入力、回復行動、熱チェック、持続的な操作が必要です。

## 性能図を使用して選択 {#use-performance-figures-for-selection}

ベンダーの数字は、候補者を特定することができます。あなたのワークロードは受諾ベースラインを確立しなければなりません。 入力データ、プリプロセッシング、出力長さ、コンランス、実行時間を修正。 レコードテールレイテンシー、ピークメモリ、エラーレート、スループット。 連続使用時に作業が蓄積するかどうかは、単一のピーク値が表示できません。

## ステージでシリーズをフォロー {#follow-the-series-in-stages}

まずは展開から、精度、性能まで。 ツールキットLiteまたはC Runtimeをアプリケーションに応じて選択し、必要に応じてサービング、オペレータチェック、MEまたはMCPを追加します。 それぞれのステージで再現可能な入力と結果を保存して、後で最適化することで有意義な比較ができます。

## ArmSoM ベースのプロジェクトを計画する {#plan-an-armsom-based-project}

ArmSoMボードがアプリケーションホストとして見なされる場合、 [Sige7](https://www.armsom.org/sige7)、 [Sige5](https://www.armsom.org/sige5)、 [CM5](https://www.armsom.org/cm5) の製品情報から始めます。 実際のボードとキャリアリビジョンのインターフェイス、電源、OSイメージ、ドライバを確認します。 これらは、RK182Xモジュールのプラグインとプレイの互換性の要求ではなく、ホスト選択参照です。 RK3588 / RK3576 の統合 NPU は、対応する RKNN Toolkit2 スタックを使用します。これらのホストの 1 つを選択すると、内部 NPU を RKNN3 に移動しません。

関連インターフェースとモジュールのドキュメンテーション: [RK182X M.2](/ja/articles/rk182x-m2-module-guide/)・[RK182X SO-DIMM](/ja/articles/rk182x-sodimm-module-datasheet/)・[RK3572データシートV1.0](/ja/articles/rk3572-datasheet-v10/)

## 公式のドキュメントとバージョン {#official-documentation-and-version}

正式リポジトリスナップショット`141883c8e11b0`に基づいて、2026-11-14でチェック。 完全なインターフェイス、変数および制限のための源を相談して下さい。 本記事は、マニュアルやPDFの完全版の複製物には代えません。

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/00_RKNN3_SDK_Release_Notes_V1.2.0.pdf">オフィシャル英語PDF(V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/00_RKNN3_SDK_%E5%8F%91%E5%B8%83%E8%AF%B4%E6%98%8E_V1.2.0.pdf">中国語(簡体)のPDF(V1.2.0)</a>
- [すべての公式文書](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## 読書順序 {#reading-order}

| # | トピック |
| --- | --- |
| 01 | RKNN3 V1.2.0 プラットフォームガイド: RK182X、RK3572、ArmSoMの展開選択 |
| 02 | [RKNN3 初展開:環境チェックから再現可能な推論まで](/ja/articles/rknn3-v120-first-deployment/) |
| 03 | [RKNN3モデルの検証・レイテンシー・メモリを1つの受入計画で実施](/ja/articles/rknn3-v120-accuracy-performance/) |
| 04 | [RKNN3 Toolkit Python:モデル変換スクリプトをトレース可能にする](/ja/articles/rknn3-v120-toolkit-python-workflow/) |
| 05 | [RKNN3 Toolkit Lite:Pythonの推論と非同期リソースの所有権](/ja/articles/rknn3-v120-lite-python-inference/) |
| 06 | [RKNN3 C のランタイム: コンテキスト、モデル、セッション、メモリの寿命](/ja/articles/rknn3-v120-runtime-c-lifecycle/) |
| 07 | [RKLLM3 Server: ローカルの推論からアプリケーション API への段階的なパス](/ja/articles/rknn3-v120-rkllm-server/) |
| 08 | [RKNN3 演算子チェック:サポートされている名前が十分でない理由](/ja/articles/rknn3-v120-operator-audit/) |
| 09 | [RKNN3 MoE エクスポート: フルモデルの前にルートされた専門家を検証](/ja/articles/rknn3-v120-moe-export/) |
| 10 | [RKNN3 MCP: 展開作業を見直し、回復可能にする](/ja/articles/rknn3-v010-mcp-deployment/) |
