---
title: 'RKLLM3 Server: ローカルの推論からアプリケーション API への段階的なパス'
description: ローカルでモデルが実行されると、アプリケーションはAPIが必要になることが多い。
excerpt: ローカルでモデルが実行されると、アプリケーションはAPIが必要になることが多い。
translation_key: rknn3-v120-rkllm-server
slug: rknn3-v120-rkllm-server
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
image: /assets/rknn3-v120/rknn3-v120-rkllm-server-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-rkllm-server-en.webp
social_image_alt: モデルサービング:モデルバンドルを検証 → ローカルサービスを開始 → 1つのリクエスト → 統合およびモニターを検証
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

ローカルでモデルが実行されると、アプリケーションはAPIが必要になることが多い。 キュー、会話の状態、キャンセル、タイムアウト、アクセス制御を追加。 開口部は完全展開ではありません。

> 正式な文書に基づくオリジナルの技術解釈と実装ガイドです。 このワークフローはArmSoMハードウェアで検証されていない。 展開前にターゲットチップ、SDK、ランタイム、ドライバー、ファームウェアをマッチング。

[![モデルサービング:モデルバンドルを検証 → ローカルサービスを開始 → 1つのリクエスト → 統合およびモニターを検証](/assets/rknn3-v120/rknn3-v120-rkllm-server-en.webp)](/assets/rknn3-v120/rknn3-v120-rkllm-server-en.svg)

※原本ArmSoMワークフローイラストはハードウェアテスト結果ではありません。 ベクトル版のイメージを開きます。*

## 互換性には定義されたスコープがあります {#compatibility-has-a-defined-scope}

RKLLM3サーバーV1.2.0はOpenAI互換のチャット インターフェイスおよび文書`/health`、`/v1/models`および`/v1/chat/completions`を提供します。 また、マルチモーダル入力、LoRA、キャッシュ、文法、複数のカードをカバーしています。 特定のモデルとパラメータは、検証を必要としている。

クライアントは、テストされたフィールドと動作のみに依存する必要があります。 ストリーミング、エラー応答、条件の停止、および別のサービスの全体の動作が変更されていない状況を想定する代わりにパラメータの優先順位をチェックします。

## 最低限のサービスチェックから始める {#start-with-minimal-service-checks}

既にポート8080でサービスが聴いていると仮定すると、これらの編集チェックは読み取り専用です。

```bash
curl --fail --max-time 10 http://127.0.0.1:8080/health
curl --fail --max-time 10 http://127.0.0.1:8080/v1/models
```

実際の設定されたアドレスとポートを使用します。 健康は正しい答えを証明しません;出力構造および質を確かめる固定要求に従って下さい。 この記事を準備しながら、推論サービスは始まりませんでした。

## 4層の有効化 {#validate-four-layers}

| レイヤー | 証拠 |
| --- | --- |
| モデル | 完全なアーティファクトと正しい入力/出力 |
| 業務内容 | スタートアップ、健康、障害ログ |
| プロトコル | フィールド、ストリーミング、タイムアウト、エラー |
| 応用分野 | 答えの質、concurrencyおよび回復 |

未確認レイヤーを明示的に特定するため、アプリケーション統合は、以下の説明されていない動作に依存しません。

## 複数のモジュールおよび構造された出力を別にテストして下さい {#test-multimodal-and-structured-output-separately}

画像や音声入力用のフォーマット、サイズ、コンテンツタイプのテストを作成できます。 JSON 出力では、意味と構造を検証します。有効なオブジェクトは、未然に正しい答えを含むことができます。 ツールコールをモデルに要求する場合、実際の実行をコントロールする必要があります。

1つのモデル、要求および短い入力から始めて下さい。 ベースラインの動作が安定している、監視キューの時間とピークメモリの後にのみコンテキスト、コンポレーション、モデルの組み合わせを増加させます。

## ArmSoM 統合ハンドオーバーを定義する {#define-the-armsom-integration-handover}

レコードバインドアドレス、認証エントリポイント、ログ、再起動動作とモデルパッケージのバージョン。 サービスの露出前に、アプリケーションネットワークアクセス要件を適用します。 ArmSoMボードのパフォーマンス約束ではなく、アーキテクチャと受け入れガイドです。

## ArmSoM ベースのプロジェクトを計画する {#plan-an-armsom-based-project}

ArmSoMボードがアプリケーションホストとして見なされる場合、 [Sige7](https://www.armsom.org/sige7)、 [Sige5](https://www.armsom.org/sige5)、 [CM5](https://www.armsom.org/cm5) の製品情報から始めます。 実際のボードとキャリアリビジョンのインターフェイス、電源、OSイメージ、ドライバを確認します。 これらは、RK182Xモジュールのプラグインとプレイの互換性の要求ではなく、ホスト選択参照です。 RK3588 / RK3576 の統合 NPU は、対応する RKNN Toolkit2 スタックを使用します。これらのホストの 1 つを選択すると、内部 NPU を RKNN3 に移動しません。

関連インターフェースとモジュールのドキュメンテーション: [RK182X M.2](/ja/articles/rk182x-m2-module-guide/)・[RK182X SO-DIMM](/ja/articles/rk182x-sodimm-module-datasheet/)・[RK3572データシートV1.0](/ja/articles/rk3572-datasheet-v10/)

## 公式のドキュメントとバージョン {#official-documentation-and-version}

正式リポジトリスナップショット`141883c8e11b0`に基づいて、2026-11-14でチェック。 完全なインターフェイス、変数および制限のための源を相談して下さい。 本記事は、マニュアルやPDFの完全版の複製物には代えません。

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/06_RKLLM3_Server_User_Guide_V1.2.0.pdf">オフィシャル英語PDF(V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/06_RKLLM3_Server_%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97_V1.2.0.pdf">中国語(簡体)のPDF(V1.2.0)</a>
- [すべての公式文書](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## 読書順序 {#reading-order}

- [シリーズ概要](/ja/articles/rknn3-v120-platform-guide/)
- 前: [RKNN3 C 実行時間: コンテキスト, モデル, セッションとメモリの寿命](/ja/articles/rknn3-v120-runtime-c-lifecycle/)
- 次: [RKNN3 演算子チェック:サポートされている名前が十分でない理由](/ja/articles/rknn3-v120-operator-audit/)
