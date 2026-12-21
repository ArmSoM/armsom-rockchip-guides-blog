---
title: RK3572 ハードウェア設計：リファレンス選択から初号機の検証まで
description: ArmSoM Zero5 プロジェクトの評価に向け、RK3572 のリファレンス設計を選び、最小システム、電源、DDR、ストレージ、インターフェースの確認をつなげます。
excerpt: ArmSoM Zero5 プロジェクトの評価に向け、RK3572 のリファレンス設計を選び、最小システム、電源、DDR、ストレージ、インターフェースの確認をつなげます。
translation_key: rk3572-hardware-design-series
slug: rk3572-hardware-design-series
lang: ja
author: ArmSoM 編集部
category: production
products: []
tags:
- RK3572
- ハードウェア設計
- ArmSoM
date: '2026-11-19'
last_modified_at: '2026-12-01'
image: /assets/rk3572-hardware-20261119/guide-en-1-2.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## 利用条件 {#applicability}

このガイドでは、ArmSoM Zero5プロジェクトでRK3572ボードの設計と評価をサポートしています。 RK3572ハードウェア設計ガイドV1.1と付属のハードウェアパッケージを使用しています。 SoC インターフェイスは必ずしもボードに露出されていない。 最終的な Zero5 構成、オペレーティングシステム、カーネルのバージョンは、特定のハードウェアリビジョンのドキュメントに対してチェックする必要があります。 本記事ではArmSoMハードウェア測定が行なわれず、

RK3572パッケージには、データシート、ハードウェアガイド、EVBマニュアル、DDRテンプレート、リファレンススキーマ、テストレポートが含まれています。 異なる目的のために意図された修正と参照のデザインを組み合わせることから、多くの場合、リワークが来ます。 このシリーズは、エンジニアリングの決定に従い、各インターフェイスのトピックをハードウェアのコンテキストに縛ら続けます。

[![RK3572 EVBの参照の塗布](/assets/rk3572-hardware-20261119/guide-en-1-2.webp)](/assets/rk3572-hardware-20261119/guide-en-1-2.webp)

※RK3572 EVB リファレンスアプリケーション*

[![RK3572機能とインターフェイス図](/assets/rk3572-hardware-20261119/guide-en-1-1.webp)](/assets/rk3572-hardware-20261119/guide-en-1-1.webp)

*RK3572機能とインターフェイス図*


## 正しい参照の設計を最初に選びなさい {#choose-the-correct-reference-design-first}

| 文書 | 目的 | このバッチの治療 |
|---|---|---|
| RK3572データシートV1.1 | SoCの特徴、ピンおよび電気限界 | 既存の記事を更新する |
| ハードウェア設計ガイド V1.1 CN/EN | 回路図とPCBのガイド | 設計タスクで分割;中国語、EN/RU/DEのための英語の数字のための中国図 |
| RK3572_AIOT_REF_SCH_V13 | 非電池AIoTボードのベースライン | 主要な参照およびTMI3255Sの足跡の訂正を点検して下さい |
| RK809C-8 + RK805B-8 V14 | 電池式設計の参考 | アダプター/タイプCの検出およびHUSB311を点検して下さい |
| EVB1 / EVB2 / EVB3 | インターフェイス操作と機能的参照 | デフォルトでは現在の生産回路図ではありません |
| NVR/E-ink デモ | 用途別実証 | 選択ノートから更新とスタンバイ制限を保持 |

選択ノートは、EVB1が更新されず、生産PCB / schematicベースラインとして直接使用すべきではないことを示す。 NVR リファレンスは更新とスタンバイ設計の制限があり、E-ink DEMO は完全な低電力ソリューションではありません。 最初にパワーアーキテクチャを選択し、DDRテンプレートとマッチングファームウェアを選択し、最終的には複数のインターフェイスを割り当てます。

## 要件から最初のボードへの6つのチェックポイント {#six-checkpoints-from-requirements-to-first-board}

1. 各ディスプレイ、カメラ、USB、PCIe、SATA、GPIO機能用の機能マトリックス録画コントローラ、PHY、mux、供給ドメインおよびコネクタを構築します。
2. 主時計、リセット、ブートADC、UART0、USB DRD0プログラミングのテストアクセスで最小限のシステムを凍結します。
3. DRAM の部分、容量、ランク、PCB の型板、ADC Config および 1 つの構成として DDRBIN を管理して下さい。
4. 供給電圧、シーケンシング、保持レール、ウェイクソースを一緒に見直します。
5. 製作前に、インピーダンス、遅延マッチング、参照平面、ビアス、コネクタ、ESD を返します。
6. 最初のボードでは、電源を確立し、アクセスをダウンロードし、メモリ、ストレージおよび個々のインターフェイスをダウンロードします。 同時負荷をテストし、最後に再開します。

## 試験報告書が確立するもの {#what-the-test-report-establishes}

ハードウェアテストレポートは、テストケースと機器の状態を定義するのに役立ちます。 その結果は、実際にテストされたEVB、ファームウェアおよび環境に属します。 スタックアップ、DRAM、PMIC、コネクタ、ケーブル、エンクロージャの変更には、影響を受けるテストを繰り返します。 ここでのワークフローは、ArmSoM Zero5がベンダーのテストに合格したと主張するものではありません。

## このバッチのスコープ {#scope-of-this-batch}

このバッチは、オリエンテーション、最小システム、パワー、DDRBIN、ストレージ、USB、PCIe/SATA、ディスプレイ、カメラをカバーし、データシートと既存のRK730記事を更新する9つのトピックを追加します。 ガイドのオーディオ、GMAC、低速I/O、EMC、生産およびはんだ付け材料の章ごとの翻訳を主張しません。これらは、別々のフォローアップトピックです。

## ArmSoM製品と次の手順 {#armsom-products-and-next-steps}

コンパクトなRK3572製品では、ArmSoMのゼロフォームファクタプランから始めて、ディスプレイ、ストレージ、ネットワーク、パワーインターフェイスをリストして設計ニーズを把握できます。 計画記事は、リリースされたモデル仕様や最終回路図ではありません。 利用可能なプラットフォームを選択してインターフェイスをチェックするときに、公式の製品カタログとドキュメントを使用します。

- [RK3572/ArmSoM Zero製品プラン](/ja/articles/rockchip-rk3572-armsom-zero-preview/)
- [ArmSoM](https://www.armsom.org/category/all-products)・[ArmSoM Docs](https://docs.armsom.org/)

## このシリーズを通した読解パス {#reading-path-through-this-series}

- [RK3572データシート V1.1:仕様、インターフェイス、リビジョン変更](/ja/articles/rk3572-datasheet-v10/)
- [RK3572 ハードウェア設計:リファレンス選択からファーストボード検証まで](/ja/articles/rk3572-hardware-design-series/)
- [RK3572 最小システム:24 MHz クロック, リセット, ブートとUART 立ち上げ](/ja/articles/rk3572-minimum-system-bringup/)
- [RK3572 パワーデザイン:ドメイン、RK806-5、デュアルPMICオプション](/ja/articles/rk3572-power-domains-pmic/)
- [RK3572 DDRの設計:LPDDR4XおよびLPDDR5回路およびPCBの制約](/ja/articles/rk3572-ddr-circuit-pcb/)
- [RK3572 DDRBIN 構成: テンプレート、ADC 選択と複数のプロファイル](/ja/articles/rk3572-ddrbin-adc-configuration/)
- [RK3572 ストレージとブート: eMMC、UFS および FSPI 配線と電源](/ja/articles/rk3572-storage-boot-design/)
- [RK3572 USBとType-C:プログラミング、ロール、パワー検出](/ja/articles/rk3572-usb-typec-power-design/)
- [RK3572 PCIeとSATA:コンボPHYマルチプレックス、クロック、ルーティング](/ja/articles/rk3572-high-speed-interface-design/)
- [RK3572 ディスプレイとカメラ: HDMI、eDP、MIPI、電圧マッチング](/ja/articles/rk3572-display-camera-design/)
