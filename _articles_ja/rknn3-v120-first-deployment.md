---
title: RKNN3 初の展開:環境チェックから再現可能な推論まで
description: 最初の展開は、正確な目標を持っている必要があります:識別されたソフトウェアと輸送で既知の入力のための検証可能な出力を入手してください。
excerpt: 最初の展開は、正確な目標を持っている必要があります:識別されたソフトウェアと輸送で既知の入力のための検証可能な出力を入手してください。
translation_key: rknn3-v120-first-deployment
slug: rknn3-v120-first-deployment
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
image: /assets/rknn3-v120/rknn3-v120-first-deployment-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-first-deployment-en.webp
social_image_alt: ファースト展開:環境チェック→接続の確認→ベースラインモデルの実行 → 入力と出力の保存
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

最初の展開は、正確な目標を持っている必要があります:識別されたソフトウェアと輸送で既知の入力のための検証可能な出力を入手してください。 カメラ、コンテナ、ビジネスサービス、複数のモデルを追加する前に、最小限のパスを確立します。

> 正式な文書に基づくオリジナルの技術解釈と実装ガイドです。 このワークフローはArmSoMハードウェアで検証されていない。 展開前にターゲットチップ、SDK、ランタイム、ドライバー、ファームウェアをマッチング。

[![ファースト展開:環境チェック→接続の確認→ベースラインモデルの実行 → 入力と出力の保存](/assets/rknn3-v120/rknn3-v120-first-deployment-en.webp)](/assets/rknn3-v120/rknn3-v120-first-deployment-en.svg)

※原本ArmSoMワークフローイラストはハードウェアテスト結果ではありません。 ベクトル版のイメージを開きます。*

## 3つの場所を特定する {#identify-three-locations}

変換コンピュータ、アプリケーションを実行しているホスト、および推論を行なうチップを記録します。 共同プロセッサーシステムでは、同じデバイスではなく、同じデバイスを必要としています。 「Linux」または「Windows」のみが不十分です。OSバージョン、CPUアーキテクチャ、Python ABIおよびライブラリの場所が含まれます。

クイックスタートガイドは、RK182XとRK3572パスを分離し、開発ボードホストをPCホストから区別します。 macOS USBホストの指示は、ツールキットボードの評価のサポートを確立していません。 API リファレンス内で別途 macOS Toolkit の機能境界を確認してください。

## 再現性ハンドオーバーを準備する {#prepare-a-reproducibility-handover}

| アイテム | 保存する証拠 |
| --- | --- |
| デバイス ID | 板、ハードウェアのリビジョンおよびターゲット チップ |
| ソフトウェアID | 映像ソース、パッケージ、モデルチェックサム |
| 接続方法 | 港、ケーブルおよび通気の結果 |
| 正しい精度 | 固定入出力と予想結果 |
| 回復 | 障害ログと回復手順 |

別のエンジニアは、このレコードから結果を再現できるようにする必要があります。 「昨日働いた」変更されたイメージ、モデル、またはPython環境から変更されたケーブルを区別できません。

## インストール前に環境を録音する {#record-the-environment-before-installation}

これらの編集コマンドは、選択したPython環境を報告するだけです。ソフトウェアをインストールしたり、ボードに接続したりすることはありません。

```bash
python -c "import sys, platform; print(sys.executable); print(sys.version); print(platform.platform()); print(platform.machine())"
python -m pip --version
python -m pip check
```

出力を保存し、実際のアーキテクチャ、Python、リリースに合ったパッケージを選択します。 同様のパッケージ名は互換性の証明ではありません。 時間の経過とともに依存関係を蓄積した環境で、関連のないツールチェーンを組み合わせることは避けてください。

## 一度に1層を追加 {#add-one-layer-at-a-time}

電源と通報をチェックし、通信サービスを行い、マッチング公式例を確認します。 そのベースラインが成功した後にのみ、その入力を置き換えます。 同時に、ランタイム、モデル、ケーブルを変更しないように、失敗したレイヤーのログを保存します。

カメラを追加すると、フレームを1枚保存し、オフライン入力で比較します。 ネットワークサービスを追加する場合は、単一のリクエストで開始します。 実行やスケジューリングの問題から入力フォームの問題を分離します。

## スクリーンショットを成功させるよりも多くの保存 {#preserve-more-than-a-successful-screenshot}

コマンド、作業ディレクトリ、入力、出力、ログを保持します。 プロセスを再起動した後、その後の実行から最初の負荷動作を区別し、繰り返します。 再現性のある操作は、有用な最適化のための前提条件です。 この記事では、フラッシュ、デバイスの推論やArmSoMハードウェアの互換性テストを報告しません。

## ArmSoM ベースのプロジェクトを計画する {#plan-an-armsom-based-project}

ArmSoMボードがアプリケーションホストとして見なされる場合、 [Sige7](https://www.armsom.org/sige7)、 [Sige5](https://www.armsom.org/sige5)、 [CM5](https://www.armsom.org/cm5) の製品情報から始めます。 実際のボードとキャリアリビジョンのインターフェイス、電源、OSイメージ、ドライバを確認します。 これらは、RK182Xモジュールのプラグインとプレイの互換性の要求ではなく、ホスト選択参照です。 RK3588 / RK3576 の統合 NPU は、対応する RKNN Toolkit2 スタックを使用します。これらのホストの 1 つを選択すると、内部 NPU を RKNN3 に移動しません。

関連インターフェースとモジュールのドキュメンテーション: [RK182X M.2](/ja/articles/rk182x-m2-module-guide/)・[RK182X SO-DIMM](/ja/articles/rk182x-sodimm-module-datasheet/)・[RK3572データシートV1.0](/ja/articles/rk3572-datasheet-v10/)

## 公式のドキュメントとバージョン {#official-documentation-and-version}

正式リポジトリスナップショット`141883c8e11b0`に基づいて、2026-11-14でチェック。 完全なインターフェイス、変数および制限のための源を相談して下さい。 本記事は、マニュアルやPDFの完全版の複製物には代えません。

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/01_RKNN3_SDK_QuickStart_V1.2.0.pdf">オフィシャル英語PDF(V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/01_RKNN3_SDK_%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8_V1.2.0.pdf">中国語(簡体)のPDF(V1.2.0)</a>
- [すべての公式文書](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## 読書順序 {#reading-order}

- [シリーズ概要](/ja/articles/rknn3-v120-platform-guide/)
- 次: [RKNN3モデルの検証、レイテンシビリティ、メモリを1つの受入計画で実行](/ja/articles/rknn3-v120-accuracy-performance/)
