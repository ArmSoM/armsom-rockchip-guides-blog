---
title: ArmSoM CM1:あなたの産業ターミナルのためのRK3506Jモジュール
description: 計算モジュールはプロセッサと基本的なストレージを統合しているため、製品チームはインターフェイス、エンクロージャ、アプリケーションに集中できます。
excerpt: 計算モジュールはプロセッサと基本的なストレージを統合しているため、製品チームはインターフェイス、エンクロージャ、アプリケーションに集中できます。
translation_key: cm1-rk3506j-industrial-module
slug: cm1-rk3506j-industrial-module
lang: ja
date: '2026-11-02'
author: ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK3506J
- RK3506B
- CM1
- Forge1
- Rockchip
- ArmSoM
image: /assets/rk3506/cm1.jpg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![オリジナルイラスト — ArmSoM CM1](/assets/rk3506/cm1.jpg)

計算モジュールはプロセッサと基本的なストレージを統合しているため、製品チームはインターフェイス、エンクロージャ、アプリケーションに集中できます。 RK3506J ベースのArmSoM CM1 ターゲット産業ターミナル、表示制御および接続された装置。 専用キャリアを設計する前に、CM1-IO と評価。

## キットからモジュールを分離 {#separate-the-module-from-the-kit}

| アイテム | CM1モジュール | CM1-IO キット |
|---|---|---|
| プロセッサー | RK3506J | CM1を使う |
| 記憶/貯蔵 | 256/512MB DDR3Lおよび256/512MB NAND構成 | 適合モジュールによって決定される |
| 寸法: | 70×42mm | キャリア: 100×70mm |
| ディスプレイ | MIPI DSI | 選択したパネルとドライバーを検証 |
| 通信ネットワーク | 拡張信号 | デュアル10/100イーサネット、Wi-Fi 5/BT 4.2 |
| USB | タイプC力/プログラミング | 2つのUSB2.0のホスト ポート |

イーサネット コネクター、無線および2 USB のホスト ポートはキャリア キット、ないベア モジュールに属します。 ドキュメントリスト- 40から85°C操作;完全な製品は、電源、パネル、ストレージ、エンクロージャーで検証を必要とします。

## 専用機器パネル {#a-dedicated-equipment-panel}

包装機械、環境の器械および測定ターミナルは頻繁に注文のコネクターおよびハウジングを必要とします。 CM1 は、キャリア上のフィールド・シグナルの調節と保護を使用して UI、設定、通信を実行してみましょう。 回路図設計のときのパネルのサイズ、バックライト力および接触インターフェイスを一緒に選ぶ。

## 機器接続モジュール {#an-equipment-connectivity-module}

シリアルまたは CAN を介して既存のコントローラーを接続します。処理、バッファリング、アップロードのために Linux を使用します。 機器の状態、タイムアウト動作、オフライン保持の所有権を定義します。 丸太の成長と緊急行動を回避するネットワークサービスに依存します。

## 製品の共有コンピュートコア {#a-shared-compute-core-across-products}

1つのモジュールは、壁パネル、デスクトップの機器、DINレールのゲートウェイをアンダーピンすることができます。 応用ソフトウェアは再使用されるかもしれませんが、コネクターの割り当て、装置木、冷却および製造業テストはプロダクト特異的ままです。 再利用は、電気設計をスキップするのではなく、一貫したソフトウェアと検証から来ています。

## キットから試作まで {#from-kit-to-prototype}

1. CM1の設定、ハードウェアのリビジョンとビルドルートイメージを修正しました。
2. ディスプレイ、タッチ、ストレージ、ネットワーク、フィールドプロトコルを検証します。
3. 各信号の多重化、電圧、引き、ブートの状態および保護を記録して下さい。
4. パワー損失の回復、失敗した更新ロールバック、watchdogsおよびログの限界を点検して下さい。
5. 最終的な力、エンクロージャおよびケーブルが付いている温度、安定性およびインターフェイスをテストして下さい。

40-PIN/44-PIN のカウントからの互換性を差し込みません。 キャリア上の部分的な Raspberry Pi 40 ピンの互換性は、モジュールが別の計算モジュールを直接置き換えることができるという意味ではありません。

## CM1が合うとき {#when-cm1-fits}

カスタマイズした機械的およびインターフェイス設計がArmSoMの文書、参照ハードウェアおよびソフトウェアリソースで構築すべきである場合、CM1を選択してください。 即時のフルボード試作では、Forge1 の評価も行います。 これらは、開発の推奨事項であり、認証や生産検証を完成させません。

## 関連記事・公式リソース {#related-articles-and-official-resources}

- [RK3506J 説明:産業HMIと接続機器](/ja/articles/rk3506j-chip-guide/)
- [ArmSoM Forge1:産業ゲートウェイ、HMI、データ取得](/ja/articles/forge1-industrial-hmi-gateway/)
- [RK3506Bデータシート V1.0:ダウンロード、アーキテクチャ、ピン、電気設計](/ja/articles/rk3506b-datasheet-v10/)
- [RockchipRK3506](https://www.rock-chips.com/a/cn/product/RK35xilie/2025/1208/2125.html)
- [ArmSoM CM1](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://docs.armsom.org/armsom-forge1)
- [ArmSoM](https://www.armsom.org/)
