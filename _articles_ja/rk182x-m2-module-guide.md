---
title: RK182X M.2モジュール:20 TOPS、3B/7Bモデルおよび二重出力入力
description: RK182X M.2モジュール:20 TOPS、3B/7Bモデルおよび二重出力入力
excerpt: RK182X M.2モジュール:20 TOPS、3B/7Bモデルおよび二重出力入力
translation_key: rk182x-m2-module-guide
slug: rk182x-m2-module-guide
lang: ja
date: '2026-11-02'
author: ArmSoM
category: ai
tags:
- RK182X
- RK1820
- RK1828
- RKNN3
- AI
image: /assets/rk182x/m2-dimensions.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RM182XMC0はRK182X M.2のキーM AIプロセッサ家族です:RM1820MC0およびRM1828MC0。 本記事では、ArmSoMプラットフォームの評価用の2ページRev1.0の仕様、性能表、パワー、図、注文データを整理しています。 ソース測定はArmSoMテストではありません。

[オリジナル2ページM.2の簡単なダウンロード](/assets/rk182x/RK182X-M2-Brief-V1.0.pdf)

## 1. . モデルと計算 {#1-models-and-compute}

| オーダーモデル | チップ | 内蔵DRAM | ソース位置決め | インターフェース |
|---|---|---|---|---|
| RM1820MC0 | RK1820 | 2.5GB | 3B | M.2 キー M, PCIe2.1 |
| RM1828MC0 | RK1828 | 5GB | 7B | M.2 キー M, PCIe2.1 |

定格は、INT4/INT8/INT16/FP8/FP16/BF16と20TOPS@INT8です。 中国語の簡略化は、DRAMを内蔵した「GBの狩猟」高帯域幅を持つように記述します。1秒単位、正確な数または試験条件。 GB/s の数字はここに発明されていません。 単独でモデルサイズは量子化、コンテキストの長さまたはランタイムのメモリの適性を確立しません。

## 2. . リストされたモデルとソフトウェア {#2-listed-models-and-software}

リスト名 Qwen2.5 0.5B/1.5B/3B、Qwen3 0.6B/1.7B、FastVLM、MobilnetV1、MobilnetV2、Resnet50V2、yolov5s、yolov6s、yolov8s。 `Mobilnet`は、ソースのスペルを保持します。 Qwen2.5 7Bは、そのリストから欠損しているにもかかわらず、パフォーマンステーブルに別々に表示されます。 どちらも保持されます。

ソフトウェアは開発ホストRKNN3 Toolkit、ボード・サイドRKNN3のランタイムおよびRKNN3モデル動物園の転換/deploymentの例から成ります。 簡単なことは、正確なバージョン、インストールコマンド、ホストOSマトリックス、または定量設定を一切与えません。 デプロイメントのマッチングパッケージとドキュメントを入手します。

## 3. . 源の性能および力 {#3-source-performance-and-power}

どちらのモードも**Inputトークンを指定します。128**。 TTFTはトークンを初めて使う時間です。TPSは生成率です。 ソースを再現する値。

| モデル | モード | TTFT (ms) | TPS(トークン/秒) | 平均出力(W) | ピーク電力(W) |
|---|---|---|---|---|---|
| プレン2.5 3B | パワーセービング | 144.455 | 54.537 | 5.35 | 15.14 |
| プレン2.5 3B | スタンダード | 96.05 | 77.945 | 7.2 | 24.86 |
| プレン2.5 7B | パワーセービング | 288.255 | 35.044 | 7.02 | 16.11 |
| プレン2.5 7B | スタンダード | 186.435 | 51.476 | 10.4 | 27.28 |

ホスト、ファームウェア、定量化、出力長さ、サンプリング、冷却および電力測定境界は完全に開示されません。 これらの図は、任意の3B / 7Bモデルの速度を約束しません。平均出力はピーク供給需要ではありません。

## 4. . パワーとホストの配線 {#4-power-and-host-wiring}

![モジュールとホスト接続、簡単なページ2](/assets/rk182x/m2-host.webp)

** M.2-slot3.3V と一緒に追加12V入力が必要です。** 図は PCIe0 EP を PCIe2.1 x1 で、CLKREQ、オプション WAKE、RESETN_IN/0Ω、オプション SMBus/I2C、ファン PWM/タコメータを介して RC をホストする接続します。 キーMは、このNVMe SSDを作らないか、任意のスロット電源/ソフトウェアの互換性を保証するものではありません。

## 5. .. 機械整理 {#5-mechanical-clearance}

![ベアモジュールと冷却アセンブリ寸法](/assets/rk182x/m2-dimensions.webp)

側面図の棒モジュールは22×80mmwith6mmです。 冷却されたアセンブリは、25mmの広いand21.75mm高いmark81mm長く、マークされています。 配線、取り付け、空気の流れを2280ボードの輪郭を越えて許可して下さい。 完成品の製作・販売は出来ません。

## 6. .. SO-DIMMの差 {#6-difference-from-so-dimm}

M.2 の発注コードは RM1820MC0/RM1828MC0 です; SO-DIMM コードは RM1820SA0/RM1828SA0 です。 共有チップファミリーは、インターフェイス、パワー、機械式、ファームウェアと一致しません。 SO-DIMM8-14.4Vの範囲、260ピン定義またはM.2への熱限界を確認なしで移さないで下さい。

## 7. . ArmSoM評価シーケンス {#7-armsom-evaluation-sequence}

ホストRCとスロット配線→確認3.3V、add12Vおよびピークマージン→冷却クリアランスの確認→マッチングドライバ、ファームウェア、RKNN3 →の検証精度、TTFT / TPS、安定性。 これらのPDFは、特定のArmSoMボードに直接サポートを組み入れないため、実際のハードウェアのリビジョンを検証するものではありません。


## 関連文書 {#related-documentation}

- [RK182X SO-DIMMモジュール:アーキテクチャ、260ピンピンピン、電源と統合](/ja/articles/rk182x-sodimm-module-datasheet/)
- [ArmSoM Docs](https://docs.armsom.org/)
