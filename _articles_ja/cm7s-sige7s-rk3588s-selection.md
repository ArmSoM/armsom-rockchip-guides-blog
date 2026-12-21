---
title: CM7S または Sige7S? RK3588S開発プラットフォームの選択
description: CM7SおよびSige7Sのフォーマット、力の条件および工学の仕事を比較して下さいRK3588Sのプラットホームを選ぶ前に。
excerpt: CM7SおよびSige7Sのフォーマット、力の条件および工学の仕事を比較して下さいRK3588Sのプラットホームを選ぶ前に。
translation_key: cm7s-sige7s-rk3588s-selection
slug: cm7s-sige7s-rk3588s-selection
lang: ja
date: '2026-11-01'
author: ArmSoM
category: production
products:
- CM7S
- Sige7S
tags:
- RK3588S
- CM7S
- Sige7S
- ArmSoM
- Rockchip
image: /assets/rk3588s/cm7s.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RK3588Sプラットフォームを選択すると、製品フォーマットが始まります。外部コネクタと組み立てられたボード、または独自のハードウェア内のコンピュートモジュールが必要ですか? **Sige7Sは、クイックアプリケーション開始をサポートし、CM7Sはキャリアカスタマイズをサポートしています。**これは、コンピューティングのパフォーマンスのランキングではありません。

![ArmSoM CM7Sモジュール](/assets/rk3588s/cm7s.webp)

## 開発ルートの選択 {#choose-the-development-route}

| 条件 | 開始ポイント | 計画する仕事 |
|---|---|---|
| Linux アプリケーションまたはデモンストレーション | Sige7S | 画像、冷却、周辺機器およびアプリケーション検証 |
| 注文のエンクロージャおよびコネクター | CM7S +カスタムキャリア | 電力、信号の完全性、装置木およびシステム検証 |
| モジュールベースの製品のための初期ソフトウェア | CM7S + CM7S-IO | キャリア上で検証し、カスタムハードウェアに移行します。 |

CM7Sの文書は55の× 40の× 1.6 mmモジュールおよび3つの100ピン板に板コネクターを指示します。 モジュールは、キャリアがアプリケーションインターフェイスに焦点を合わせることを可能にします。 類似の寸法は、ラズベリーPi CM4 / CM5キャリアとの互換性を確立しません。 置換を検討する前に、コネクタ、ピンの割り当ておよび電力を確認します。

## Sige7S: 最初にアプリケーションに焦点を合わせて下さい {#sige7s-focus-first-on-the-application}

![ArmSoM Sige7Sシングルボードコンピュータ](/assets/rk3588s/sige7s.webp)

Sige7S のドキュメントでは、ギガビット・イーサネット、Wi-Fi 6、HDMI、USB および拡張ヘッダーがリストされています。 エッジ・インフェレンス・ターミナル、ディスプレイ・コントローラー、Linuxのプロトタイプの候補となります。 シリコンの最大の基板コネクタやドライバーの要件からカメラを選択し、ディスプレイを選択します。

例えば、Sige7S DP 接続は 2 つのレーンを使用し、4K60 までの定格値です。 チップデータシートの4レーン最大値から異なる構成です。 カメラとDSIレーンのカウント、ケーブル、ドライバーもチェックが必要です。

## CM7S: お使いのデバイスの周りにキャリアを構築 {#cm7s-build-the-carrier-around-your-device}

CM7S-IOでソフトウェアを評価し、必要なエンクロージャと周辺機器のキャリアを開発します。 検証済みのソフトウェアバージョンをマイグレーション中に保存しますが、デバイスツリー、電源シーケンス、インターフェイスを再検証します。

モジュールとキャリアの供給は明確に: CM7S の文書は 5V 入力を指定します; CM7S-IO は 12V DC 入力を指定します。 キャリア入力電圧をモジュールの電源ピンに直接接続しないでください。 ドキュメントは、CN2 ピン 2 と 4 を CM7S v1.1 にフラグ付けします。実際のリビジョンと errata が設計前に確認します。

## 注文する前に5つのチェック {#five-checks-before-ordering}

1. 送信されたRAMとeMMCの設定を確認します。
2. ディスプレイ、カメラ、拡張インターフェースが露出されているかを確認します。
3. マッチイメージ、カーネル、NPUランタイム、周辺ドライバー。
4. ピーク電力、冷却、エンクロージャおよび周囲条件を検証します。
5. 記録的な生産のイメージ、回復プロシージャおよびハードウェア修正。

Sige7S のドキュメントには、異なる次元エントリが含まれています。 エンクロージャの設計のための値ではなく、実際のリビジョンのために機械的なファイルを使用します。 測定性能比較ではなく、選択ガイダンスです。


## さらなる読書と製品リソース {#further-reading-and-product-resources}

- [RK3588S 説明: 8 CPU コア、6 TOPS NPU および ArmSoM プラットフォーム](/ja/articles/rk3588s-chip-guide/)
- [RK3588SエッジAIとマルチメディア:CM7SまたはSige7Sで製品を計画](/ja/articles/rk3588s-edge-ai-multimedia/)
- [RK3588Sデータシート V1.3:ダウンロード、ブロック図とハードウェア読書ガイド](/ja/articles/rk3588s-datasheet-v13/)

### 製品と開発リソース {#products-and-development-resources}

- [CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)
- [Rockchip RKNN-ツールキット2](https://github.com/airockchip/rknn-toolkit2)・[RKNN-LLM](https://github.com/airockchip/rknn-llm)
