---
title: Jetson Nano／Orin の代替としての AIM7：ハードウェア確認と RKNN 移行
description: AIM7 の仕様、組み込み時の確認事項、RKNN 移行と応用例を図とともに紹介します。
excerpt: AIM7 の仕様、組み込み時の確認事項、RKNN 移行と応用例を図とともに紹介します。
translation_key: aim7-jetson-nano-orin-alternative
slug: aim7-jetson-nano-orin-alternative
lang: ja
date: '2026-11-02'
author: ArmSoM
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- AIM7
- Sige7
- LM7
- Rockchip
- ArmSoM
image: /assets/rk3588/aim7.png
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

ジェットソンナノまたは特定のジェットソンオリンモジュールを使用してプロジェクトのために、ArmSoM AIM7は、評価するRK3588プラットフォームを提供しています。 CPU、GPU、NPUは異なる役割を果たす。 適性はモデル、周辺機器、ソフトウェア依存関係およびシステム要件を一緒に依存します。

![ArmSoM AIM7モジュール](/assets/rk3588/aim7.png)

## ナノとオリンは、互換性のターゲットを1つにしない {#nano-and-orin-are-not-one-compatibility-target}

AIM7の文書は、キャリア固有のピン、パワーおよび周辺チェックを必要とする間、260ピンSO-DIMMの設計とJetson Nanoの互換性パスを記述します。 **マッチングコネクタは、ユニバーサルキャリアの互換性を証明しません。**

オリインは、オリンナノ、オリンNX、AGXオリン、その他多様体を含みます。 本記事では、AIM7 は、それらのための普遍的なプラグインの交換を主張しません。 正確なモジュールを最初に特定し、そのキャリアを見直します。 検証済みのAIM7キャリアでソフトウェア評価を開始

## 価値あるプロジェクト {#projects-worth-evaluating}

主にLinux CPU上でビジネスロジックが実行される優先システム。そのモデルは、カメラ/ディスプレイの選択肢が柔軟であり、そのパフォーマンスターゲットは実際のサンプルでテストすることができます。 分類、検出、情報端末、ビデオイベント分析は、潜在的な開始点です。

カスタムCUDA演算子、TensorRTプラグイン、NVIDIA固有のパイプラインの周りに構築されたプロジェクトは、より大幅にポーティングを必要とします。 開発、テスト、メンテナンスコストなしでモジュールの価格を比較し、またはすべてのOrinモデルとの相性を約束しないでください。

## テノールRTからRKNNへの変更は? {#what-changes-from-tensorrt-to-rknn}

| 既存コンポーネント | AIM7の評価パス |
|---|---|
| Python/C++ アプリケーションロジック | ターゲットLinuxシステム上の依存関係を再構築し、テストする |
| オリジナルトレーニングモデル | サポートされている表現をエクスポートし、RKNN-Toolkit2 と変換します。 |
| テノールRTエンジン/CUDAのオペレータ | RKNNモデルとして直接使用可能ではありません。バックエンドと演算子を適応させます |
| カメラ、ディスプレイ、ビデオパイプライン | Rockchipドライバーと関連する加速インターフェイスのレビュー |
| コンテナ | 建築、図書館、デバイスアクセスのマッチング |

Rockchip のドキュメントフローは、開発コンピューターでモデルを変換し、C/C++ や、ボード上の Python インターフェイスを介して実行します。 成功のコンバージョンは、サポートされていない演算子、量子化精度、前処理および後処理を検証するだけです。

## 同じテストセットで決定 {#decide-with-the-same-test-set}

1. オリジナルのJetsonモデル、ソフトウェアバージョン、実際の入力を修正しました。
2. 記録の正確さ、P50/P95 の潜伏、スループット、記憶および全システム力。
3. AIM7の同じ入力と受諾ルールを使用して、出力を速度の前に比較します。
4. カメラ、ネットワーク、録画、表示を追加。フルパイプラインを測定します。
5. 持続的な負荷、回復、更新およびロールバックを検証します。

交換性能比率はここで発明されていません。 異なる精度、間隔、または電源モードで測定されたTOPSの数値を分割しても、適合性が低下しません。 AIM7の値は、申請の許容結果を通じて確立されなければなりません。

## 次のステップ {#next-step}

機種構造、入力寸法、周辺リスト、現行Jetson SKU、性能要件を収集し、AIM7およびマッチングキャリアを選択する前に取得します。 Sige7は、要件が進化しながらRK3588ソフトウェアを試作することができます。最終製品は、はんだ付きモジュールを必要とするときにLM7は考慮することができます。

## シリーズ・製品リンク {#series-and-product-links}

- [RK3588 説明: 8 CPU コア、6 TOPS NPU および高速拡張](/ja/articles/rk3588-chip-guide/)
- [Sige7とLM7:試作から製品までの6つのRK3588アプリケーションパス](/ja/articles/sige7-lm7-rk3588-applications/)
- [RK3588データシート V1.4:ダウンロード、ブロック図、パッケージおよび電気ガイド](/ja/articles/rk3588-datasheet-v14/)
- [ArmSoM AIM7](https://docs.armsom.org/armsom-aim7)・[Sige7](https://docs.armsom.org/armsom-sige7)・[LM7](https://docs.armsom.org/armsom-lm7)

## 参考資料 {#references}

- [RockchipRK3588](https://www.rock-chips.com/a/en/products/RK35_Series/2022/0926/1660.html)
- [ArmSoM AIM7](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://docs.armsom.org/armsom-lm7)
- [NVIDIA Jetson モジュール](https://developer.nvidia.com/embedded/jetson-modules)
- [RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
