---
title: 'Rockchip RKNN ソフトウェア スタック: Toolkit2、ランタイム、プラットフォーム、および v2.3.2 リファレンス'
description: '完全な README PDF テクニカル リファレンス: RKNN アーキテクチャ、プラットフォーム リスト、ダウンロード、Python 互換性ノート、LLM リンク、および v2.3.2 の変更点 (元の図付き)。'
translation_key: 090-rockchip-rknn-software-stack
slug: 090-rockchip-rknn-software-stack
lang: ja
date: '2026-10-21'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- Sige3
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- Rockchip
- RKNN
- RK3588
- RK3576
- NPU
- ツールキット2
keywords: ArmSoM Rockchip RKNN ツールキット2 実行時間 RK3588 RK3576 NPU
excerpt: '完全な README PDF テクニカル リファレンス: RKNN アーキテクチャ、プラットフォーム リスト、ダウンロード、Python 互換性ノート、LLM リンク、および v2.3.2 の変更点 (元の図付き)。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RKNN ソフトウェア スタック: Toolkit2、ランタイム、プラットフォーム、および v2.3.2 リファレンス

## ArmSoM の適用性とソース {#armsom-applicability-and-source}

これは、ArmSoMテストレポートではなく、Rockchipプラットフォーム参照です。 ソースは、RK3588 や RK3576 を含むプラットフォームをリストしますが、ボード、SDK/BSP やカーネルのバージョンを指定していません。 マッチングNPUドライバー、ランタイム、ツールキット、オペレーティングシステム、モデルのサポートを検証し、特定のArmSoMボードに適応させる前に、マッチングSOC名だけは互換性を証明しません。 中国語と英語のディレクトリのREADME.pdfはバイトの識別子であり、その体は英語です。 中国語、ロシア語、ドイツ語は同じ内容に完全に翻訳します。 中国語は中国語の直接PDF(単語ラベルは英語)から図を使用します。英語、ロシア語、ドイツ語は対応する英語ディレクトリのオリジナルを使用します。 ドキュメントバージョン番号はありません。 v2.3.2 は、ソフトウェアのスナップショットを識別し、最新のリリースに関するクレームではありません。 ハードウェアやモデル性能検証は行いません。

[編集メモ](/docs/rockchip-rknn-software-stack/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/)

## 1. . コンテンツ {#1-description}

RKNN ソフトウェア スタックは、ユーザーが AI モデルを Rockchip チップに迅速に展開するのに役立ちます。その全体的な枠組みは次のとおりです。

![オリジナルRKNNソフトウェアスタック図, PDFページ 1](/docs/rockchip-rknn-software-stack/assets/en-p001-framework.png)

RKNPU を使用するには、まずコンピューター上で RKNN-Toolkit2 を実行してトレーニング済みモデルを RKNN 形式に変換し、次に RKNN C API または Python API を使用して開発ボード上で推論を実行します。

- **RKNN-Toolkit2** は、PC および Rockchip NPU プラットフォームでのモデル変換、推論、パフォーマンス評価のためのソフトウェア開発キットです。
- **RKNN-Toolkit-Lite2** は、Rockchip NPU プラットフォーム用の Python プログラミング インターフェイスを提供し、RKNN モデルの展開と AI アプリケーションの実装の加速を支援します。
- **RKNN ランタイム** は、Rockchip NPU プラットフォーム用の C/C++ プログラミング インターフェイスを提供し、RKNN モデルの展開と AI アプリケーションの実装の加速を支援します。
- **RKNPU カーネル ドライバー** は、NPU ハードウェアと対話します。これはオープンソースであり、Rockchip カーネル コードに含まれています。

## 2. . ソースのサポートされているプラットフォーム {#2-supported-platforms-in-the-source}

- RK3588シリーズ
- RK3576シリーズ
- RK3566/RK3568シリーズ
- RK3562シリーズ
- RV1103/RV1106
- RV1103B/RV1106B
- RV1126B
- RK2118

RK1808/RV1109/RV1126/RK3399Pro のソースは、代わりに次のプロジェクトに読者を参照します。 上記のツールキット2プラットフォームリストとそれらを混同しないでください。

- [rknn-ツールキット](https://github.com/airockchip/rknn-toolkit)
- [rknpu](https://github.com/airockchip/rknpu)
- [RK3399Pro_npu](https://github.com/airockchip/RK3399Pro_npu)

## 3. . 資料ダウンロード {#3-download}

全てのパッケージ、Dockerイメージ、例、ドキュメント、およびプラットフォームツールは、[RKNPU2_SDK](https://console.zbox.filez.com/l/I00fc3)から入手できます。 ソースリストには、コードの取得コードの`rknn`を取得します。 詳細は、 [rknn_model_zoo](https://github.com/airockchip/rknn_model_zoo)で利用可能です。 これらは、ソースドキュメントのダウンロードリファレンスです。 この作業中にソフトウェアをダウンロードまたは実行されていません。

## 4. . ノートとPythonのバージョン {#4-notes-and-python-versions}

RKNN-Toolkit2は[RKNN-Toolkit](https://github.com/airockchip/rknn-toolkit)と互換性がありません。ソースには、次の Python バージョンがリストされています。

- Python 3.6
- Python 3.7
- Python 3.8
- Python 3.9
- Python 3.10
- Python 3.11
- Python 3.12

ソースには「最新バージョン：v2.3.2」と記載されています。これは、現在の最新リリースではなく PDF スナップショットを記録しており、すべてのパッケージが上記のすべての Python バージョンをサポートしていることを保証するものではありません。

## 5. .. ラクーン・LM {#5-rknn-llm}

LLM (Large Language Model) デプロイメントの場合、ソースでは RKNN-LLM という名前の SDK が導入されています。 [rknn-llm](https://github.com/airockchip/rknn-llm) を参照してください。元のリンクと名前は、別の製品名に自動的に置き換えられるのではなく、保持されます。

## 6. .. v2.3.2の技術的な変更 {#6-technical-changes-in-v232}

- RV1126Bプラットフォームのサポート
- einsum および Norm 操作のサポートが改善されました。
- 自動混合精度機能が追加されました。
- グラフ最適化機能が強化されました。

古いリリースの場合、ソースは `CHANGELOG` を参照します。その PDF ハイパーリンクは、公開ページではなく内部ローカル ファイルをターゲットとしています。ファイル名は、クリック可能な内部パスを公開せずに保持されます。使用中の SDK に付属の CHANGELOG を参照してください。

{% endraw %}
