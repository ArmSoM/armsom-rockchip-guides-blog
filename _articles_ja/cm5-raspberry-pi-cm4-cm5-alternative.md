---
title: Raspberry Pi CM4／CM5 の代替としての ArmSoM CM5：選定と移行
description: ArmSoM CM5 への移行を検討する際の仕様、製品資料、組み込み条件を、図と参考情報で整理します。
excerpt: ArmSoM CM5 への移行を検討する際の仕様、製品資料、組み込み条件を、図と参考情報で整理します。
translation_key: cm5-raspberry-pi-cm4-cm5-alternative
slug: cm5-raspberry-pi-cm4-cm5-alternative
lang: ja
date: '2026-11-02'
author: ArmSoM
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- CM5
- Sige5
- Rockchip
- ArmSoM
image: /assets/rk3576/cm5.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Raspberry Pi CM4 や CM5 を想定したプロジェクトでは、ArmSoM CM5 は、RK3576 をベースにした異なるルートを提供しています。8つのCPUコアとNPUがコンパクトなモジュールで、アプリケーション周辺機器に接続されたキャリアを介して接続されています。 現地の推論やシステムアーキテクチャの評価は、実際の製品に対するマイグレーション評価が得られる価値があります。

![ArmSoM CM5の計算モジュール](/assets/rk3576/cm5.webp)

## 代替の2つの意味 {#two-meanings-of-alternative}

A **プラットフォームの代替**プロセッサ、ソフトウェア、周辺計画を変更します。 A**車載対応の交換** には、電気、ピン、インターフェース、ソフトウェアの互換性が別途必要です。 ArmSoM は、Raspberry Pi CM4 キャリアパスと HDMI/DSI カウントの違いを文書化します。 これは、すべてのサードパーティのCM4キャリアを保証するものではありません。また、ラズベリーPi CM5 IOボードとの互換性を確立しません。

| 既存のプロジェクト | 推奨アプローチ |
|---|---|
| Raspberry Pi CM4 IO ボード | 実際の周辺機器をマッチングするArmSoMイメージとドキュメントで検証します。 |
| サードパーティーCM4キャリア | 回路図、ピンアウト、パワー、インターフェイスを個別にレビューする |
| Raspberry Pi CM5 キャリア | プラットフォームの移行として扱います。名前ベースのスワップではなく |
| エッジAIデバイス | CM5とカスタムハードウェアの前にマッチングキャリアをプロトタイプ化 |

## なぜArmSoM CM5を検討するのですか? {#why-consider-armsom-cm5}

RK3576は、CPUがプロトコルとアプリケーションロジックを処理する一方で、変換されたビジョン分類および検出モデル用の専用のNPUパスを提供します。 RKNN変換と精度チェックが必要です。 6 TOPS INT8 図は、スパリティーを使用し、ユニバーサルモデルのスループットではありません。

モジュールはまたキャリアがプロダクトの力、コネクターおよび機械条件に従っさせます。 既存の機械的およびキャリア投資は、一部再利用可能な可能性がありますが、これはハードウェアやソフトウェアの変更を想定しないのではなく確立する必要があります。

## ワークロードを比較し、コアカウントだけでなく {#compare-workloads-not-just-core-counts}

Raspberry Pi は、CM5 の 4 つの Cortex-A76 コアを指しています。ArmSoM CM5 は 4 つの A72 コアと 4 A53 コアを使用します。 異なるマイクロアーキテクチャの4コアを8軸に、勝者を判断しません。 ドライバー、メンテナンス、移行コストなど、ソフトウェアの応答遅延、スループット、メモリ使用、エネルギーを測定します。

Raspberry Pi OSイメージはRK3576イメージではありません。 python やコンテナ化されたビジネスロジックは、GPIO の番号付け、カメラソフトウェア、加速されたビデオ、デバイスツリー、ブートパスが別の作業を必要とする間、比較的簡単に転送できます。 共有アームの指示セットは、ドライバーが交換できないようにします。

## 五段移行 {#a-five-step-migration}

1. **在庫の依存関係:**カメラ、表示、USB、PCIe、無線およびGPIO。
2. ** ハードウェアを見直して下さい:**モジュールの修正、コネクター、ピンアウトおよび力シーケンス。 ArmSoM は、初期の CM5 v1.2 Pin 21 の問題が v1.3 で修正されたことに注意を払って、物理的なリビジョンを確認してください。
3. **ソフトウェアを確立して下さい:**特定のモジュールおよびキャリアのためのイメージを使用して下さい;カーネルおよびドライバーを記録して下さい。
4. **適用を取付けて下さい:**基本的な操作を確立し、そして加速および周辺アクセスを合わせて下さい。
5. **システム:** 冷間開始、電力損失、ネットワークの停電、熱行動および支えられた負荷。

## Sige5 で始まるとき {#when-to-start-with-sige5}

キャリアが未決定の場合、Sige5は機能の検証を行うための直接的な方法を提供します。 寸法、コネクタ位置、生産要件が知られている場合、カスタム統合のためのCM5を評価します。 これは、エンジニアリング選択パスです。, 未テストのパフォーマンスやコストの優位性の主張ではありません.

## シリーズ・製品リンク {#series-and-product-links}

- [RK3576 説明: 8 CPU コアから ArmSoM エッジ AI 製品まで](/ja/articles/rk3576-chip-guide/)
- [Sige5 で何ができる？ RK3576 を使った六つのエッジコンピューティング用途](/ja/articles/sige5-rk3576-applications/)
- [RK3576データシート V1.0:ダウンロード、パッケージ、電気および熱ガイド](/ja/articles/rk3576-datasheet-v10/)
- [ArmSoMCM5](https://www.armsom.org/cm5) · [ArmSoMSige5](https://docs.armsom.org/armsom-sige5)

## 参考資料 {#references}

- [RockchipRK3576](https://www.rock-chips.com/a/en/products/RK35_Series/2024/1212/2033.html)
- [RK3576 簡略 V1.2 (2025-08-28)](https://www.rock-chips.com/uploads/pdf/2024.3.18/191/RK3576%20Brief%20Datasheet%20V1.2-20250828.pdf)
- [ArmSoM CM5](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://docs.armsom.org/armsom-sige5)
- [ラズベリーパイCM5](https://www.raspberrypi.com/products/compute-module-5/)
