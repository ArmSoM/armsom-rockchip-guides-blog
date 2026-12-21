---
title: 'RKNN3 Toolkit Lite: Pythonの推論と非同期リソースの所有権'
description: Pythonは、カメラ、キュー、プロトタイプに不本性を接続できますが、高レベルのAPIはデバイスメモリ、非同期タスク、セッションステートの懸念を取り除きません。
excerpt: Pythonは、カメラ、キュー、プロトタイプに不本性を接続できますが、高レベルのAPIはデバイスメモリ、非同期タスク、セッションステートの懸念を取り除きません。
translation_key: rknn3-v120-lite-python-inference
slug: rknn3-v120-lite-python-inference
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
image: /assets/rknn3-v120/rknn3-v120-lite-python-inference-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-lite-python-inference-en.webp
social_image_alt: ターゲットのPython:マッチングアーティファクトをロード → パーセンシャル属性のインスペクト → 完了を提出して待って → 結果とリリースを読む
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Pythonは、カメラ、キュー、プロトタイプに不本性を接続できますが、高レベルのAPIはデバイスメモリ、非同期タスク、セッションステートの懸念を取り除きません。 対立性を導入する前に、シングルリクエストの行動を確立します。

> 正式な文書に基づくオリジナルの技術解釈と実装ガイドです。 このワークフローはArmSoMハードウェアで検証されていない。 展開前にターゲットチップ、SDK、ランタイム、ドライバー、ファームウェアをマッチング。

[![ターゲットのPython:マッチングアーティファクトをロード → パーセンシャル属性のインスペクト → 完了を提出して待って → 結果とリリースを読む](/assets/rknn3-v120/rknn3-v120-lite-python-inference-en.webp)](/assets/rknn3-v120/rknn3-v120-lite-python-inference-en.svg)

※原本ArmSoMワークフローイラストはハードウェアテスト結果ではありません。 ベクトル版のイメージを開きます。*

## Lite は変換モデルを実行します {#lite-runs-converted-models}

V1.2.0 リファレンスは、変換されたモデルを一致するランタイムで実行するための Python インターフェイスとして `RKNN3Lite` を記述しています。 同期と非同期の推論、テンソル属性、LMセッション、コールバック、メモリ寿命をアドレスします。 変換はToolkitに所属しています。

開発コンピュータにコンバージョンパッケージをインポートすると、準備済みのデバイス環境が確立されません。 Python パッケージ、共有ライブラリ、モデルビルド ID を別々に検証します。

## アプリケーション境界で入力を検証する {#validate-inputs-at-the-application-boundary}

寸法、種類、レイアウト、およびバッチをデータとして入力し、アプリケーションを入力する。 不条件に鋳造するすべての入力は、上流変化を隠すことができ、不当さを延ばすことができます。

| 境界線 | おすすめのチェック |
| --- | --- |
| 応用入力 | フォーマット、寸法、欠落した値、由来 |
| モデル入力 | テンソル属性、プリプロセッシングおよびコンティグ |
| モデル出力 | カウント、構造および無効な結果 |
| 業務実績 | 境界線、座標、テキスト解析 |

既知のオフライン入力をカメラ、デコーダー、モデル実行からネットワーク動作を分離します。

## 処理の投入は完了を意味しない {#submission-is-not-completion}

インターフェイスは`inference_async`を含んでいます。 返された投稿は、完了した計算とは異なる:結果を読み込む前に文書化された待機契約を使用して、タスクが使用するオブジェクトを返還します。 コールバックは定義された寿命も必要です。

バッファプールでは、各スロットを自由に追跡したり、フライトで読みやすいようにします。 有効な移行のみを許可します。 リクエストを無期限に蓄積するのではなく、フルキューがドロップ、ブロック、または拒否するかどうかを明示的に決定します。

## セッションへのビジネス会話のマップ {#map-business-conversations-to-sessions}

アプリケーションの会話とランタイムセッション間の明示的な関係を維持します。 キャンセル、タイムアウト、ユーザー出発のクリーンアップを定義します。 2つの会話間でのリクエストを代替し、アプリケーションの状態とコールバックオブジェクトが交差しないことを確認します。 メモリ再利用とセッション再使用は、別々のチェックが必要です。

## 成功のプロトタイプを超えてテスト {#test-beyond-the-successful-prototype}

空の入力、間違った寸法、キャンセル、および繰り返しタスク作成を追加します。 回復、メモリのリターン、および次の要求の行動を観察します。 デバイス測定は、ここに主張されていません。 ArmSoM ホストの統合は、実際のアクセラレータ、イメージ、ランタイムの検証を要求します。

## ArmSoM ベースのプロジェクトを計画する {#plan-an-armsom-based-project}

ArmSoMボードがアプリケーションホストとして見なされる場合、 [Sige7](https://www.armsom.org/sige7)、 [Sige5](https://www.armsom.org/sige5)、 [CM5](https://www.armsom.org/cm5) の製品情報から始めます。 実際のボードとキャリアリビジョンのインターフェイス、電源、OSイメージ、ドライバを確認します。 これらは、RK182Xモジュールのプラグインとプレイの互換性の要求ではなく、ホスト選択参照です。 RK3588 / RK3576 の統合 NPU は、対応する RKNN Toolkit2 スタックを使用します。これらのホストの 1 つを選択すると、内部 NPU を RKNN3 に移動しません。

関連インターフェースとモジュールのドキュメンテーション: [RK182X M.2](/ja/articles/rk182x-m2-module-guide/)・[RK182X SO-DIMM](/ja/articles/rk182x-sodimm-module-datasheet/)・[RK3572データシートV1.0](/ja/articles/rk3572-datasheet-v10/)

## 公式のドキュメントとバージョン {#official-documentation-and-version}

正式リポジトリスナップショット`141883c8e11b0`に基づいて、2026-11-14でチェック。 完全なインターフェイス、変数および制限のための源を相談して下さい。 本記事は、マニュアルやPDFの完全版の複製物には代えません。

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/04_RKNN3_Toolkit_Lite_Python_API_Reference_V1.2.0.pdf">オフィシャル英語PDF(V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/04_RKNN3_Toolkit_Lite_Python_API_%E5%8F%82%E8%80%83_V1.2.0.pdf">中国語(簡体)のPDF(V1.2.0)</a>
- [すべての公式文書](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## 読書順序 {#reading-order}

- [シリーズ概要](/ja/articles/rknn3-v120-platform-guide/)
- 前: [RKNN3 Toolkit Python: モデル変換スクリプトをトレース可能にする](/ja/articles/rknn3-v120-toolkit-python-workflow/)
- 次: [RKNN3 C のランタイム: コンテキスト, モデル, セッションとメモリの寿命](/ja/articles/rknn3-v120-runtime-c-lifecycle/)
