---
title: RKNN3 Toolkit Python:モデル変換スクリプトをトレース可能にする
description: 変換スクリプトは開発ツールと配信記録の両方です。
excerpt: 変換スクリプトは開発ツールと配信記録の両方です。
translation_key: rknn3-v120-toolkit-python-workflow
slug: rknn3-v120-toolkit-python-workflow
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
image: /assets/rknn3-v120/rknn3-v120-toolkit-python-workflow-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-toolkit-python-workflow-en.webp
social_image_alt: Pythonモデル変換:モデルを凍結し、コンフィグ→すべての戻り値をチェック → 一致するアーティファクトをエクスポート → ログとハッシュを保存
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

変換スクリプトは開発ツールと配信記録の両方です。 メンテナンスされたプロジェクトは、使用した入力、構成、ソフトウェア、および失敗した正確なステージを識別しなければなりません。

> 正式な文書に基づくオリジナルの技術解釈と実装ガイドです。 このワークフローはArmSoMハードウェアで検証されていない。 展開前にターゲットチップ、SDK、ランタイム、ドライバー、ファームウェアをマッチング。

[![Pythonモデル変換:モデルを凍結し、コンフィグ→すべての戻り値をチェック → 一致するアーティファクトをエクスポート → ログとハッシュを保存](/assets/rknn3-v120/rknn3-v120-toolkit-python-workflow-en.webp)](/assets/rknn3-v120/rknn3-v120-toolkit-python-workflow-en.svg)

※原本ArmSoMワークフローイラストはハードウェアテスト結果ではありません。 ベクトル版のイメージを開きます。*

## SDK名からインポートを差し込みません {#do-not-infer-imports-from-the-sdk-name}

V1.2.0 リファレンスは、`from rknn.api import RKNN` でクラスをインポートします。 変換パスは、`config`、`load_onnx`、`build`、`export_rknn`、`release`を使用します。 `.rknn` をエクスポートし、`.weight` ファイルを 1 つのビルドのアーティファクトとして管理する必要があります。

同様に、Pythonの名前空間は、見やすく間違った環境を作る。 デバッグモデルの設定の前に、実際のインポート場所を確認します。

## スクリプトで使われる環境を特定する {#identify-the-environment-used-by-the-script}

この編集者の診断は読み取り専用であり、モデルを変換しません。

```python
import sys
from importlib.util import find_spec

print("python:", sys.executable)
spec = find_spec("rknn")
print("rknn:", None if spec is None else spec.origin)
```

インストールレコードで出力を保存します。 モジュールを見つけると、正しいバージョンがインストールされていないか、モデルが実行されるかが分かりません。

## 各ステージに検証可能な結果を与える {#give-each-stage-a-verifiable-result}

| ステージ | 記録 |
| --- | --- |
| 入力 | モデルチェックサム、外部重量および入力定義 |
| 設定 | ターゲット、プリプロセスおよび量子化の選択 |
| ビルド | ステータス、ログ、期間の返送 |
| 輸出入 | ファイル、サイズ、チェックサムのマッチング |
| 検証 | 入出力、参照比較の修正 |

失敗したステージは配達を停止しなければなりません。 出力ディレクトリに残っている古いファイルは、現在のビルドが成功したという証拠ではありません。 検証後だけアーティファクトをビルドし、アーティファクトをプロモートすることで、ディレクトリを分離します。

## インターフェイス設計の一部としてクリーンアップを扱います {#treat-cleanup-as-part-of-interface-design}

オブジェクトと一時ファイルの所有権を割り当てます。 障害経路は、診断ログを保存しながら、取得されたリソースを解放する必要があります。 例外を飲み込むか、出力ファイルの存在を成功の基準として扱うべきではありません。

## 統合パッケージを配信 {#deliver-an-integration-package}

ArmSoM の統合のハンドオーバーはモデル構成、ターゲット環境の条件および固定テスト サンプルを含むべきです。 特定のArmSoMハードウェアのリビジョンへの受諾から別々にレコード変換完了。 本記事ではSDK変換は実行されません。フルパラメータ、デフォルト値、制限値についてはバージョンリファレンスを参照してください。

## ArmSoM ベースのプロジェクトを計画する {#plan-an-armsom-based-project}

ArmSoMボードがアプリケーションホストとして見なされる場合、 [Sige7](https://www.armsom.org/sige7)、 [Sige5](https://www.armsom.org/sige5)、 [CM5](https://www.armsom.org/cm5) の製品情報から始めます。 実際のボードとキャリアリビジョンのインターフェイス、電源、OSイメージ、ドライバを確認します。 これらは、RK182Xモジュールのプラグインとプレイの互換性の要求ではなく、ホスト選択参照です。 RK3588 / RK3576 の統合 NPU は、対応する RKNN Toolkit2 スタックを使用します。これらのホストの 1 つを選択すると、内部 NPU を RKNN3 に移動しません。

関連インターフェースとモジュールのドキュメンテーション: [RK182X M.2](/ja/articles/rk182x-m2-module-guide/)・[RK182X SO-DIMM](/ja/articles/rk182x-sodimm-module-datasheet/)・[RK3572データシートV1.0](/ja/articles/rk3572-datasheet-v10/)

## 公式のドキュメントとバージョン {#official-documentation-and-version}

正式リポジトリスナップショット`141883c8e11b0`に基づいて、2026-11-14でチェック。 完全なインターフェイス、変数および制限のための源を相談して下さい。 本記事は、マニュアルやPDFの完全版の複製物には代えません。

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/03_RKNN3_Toolkit_Python_API_Reference_V1.2.0.pdf">オフィシャル英語PDF(V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/03_RKNN3_Toolkit_Python_API_%E5%8F%82%E8%80%83_V1.2.0.pdf">中国語(簡体)のPDF(V1.2.0)</a>
- [すべての公式文書](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## 読書順序 {#reading-order}

- [シリーズ概要](/ja/articles/rknn3-v120-platform-guide/)
- 前: [RKNN3モデルの検証、レイテンシビリティ、メモリを1つの受入計画で実施](/ja/articles/rknn3-v120-accuracy-performance/)
- 次へ: [RKNN3 Toolkit Lite: Pythonの推論と非同期リソースの所有権](/ja/articles/rknn3-v120-lite-python-inference/)
