---
title: 'RK3572 DDRBIN構成: テンプレート、ADC選択と複数のプロファイル'
description: RK3572 ADC Config のインデックスと Linux、Windows、マルチプロファイル DDRBIN ワークフローを理解します。
excerpt: RK3572 ADC Config のインデックスと Linux、Windows、マルチプロファイル DDRBIN ワークフローを理解します。
translation_key: rk3572-ddrbin-adc-configuration
slug: rk3572-ddrbin-adc-configuration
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
image: /assets/rk3572-hardware-20261119/ddrbin-config-6.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## 利用条件 {#applicability}

このガイドでは、ArmSoM Zero5プロジェクトでRK3572ボードの設計と評価をサポートしています。 RK3572ハードウェア設計ガイドV1.1と付属のハードウェアパッケージを使用しています。 SoC インターフェイスは必ずしもボードに露出されていない。 最終的な Zero5 構成、オペレーティングシステム、カーネルのバージョンは、特定のハードウェアリビジョンのドキュメントに対してチェックする必要があります。 本記事ではArmSoMハードウェア測定が行なわれず、

DDRBIN の設定は、すべてのメモリに 1 つのパラメーターが設定されていません。 RK3572 DDRテンプレート、ADCセレクション、DRAMタイプ、バイナリバージョンを一緒に記録します。 この記事は、LinuxとWindows用の2026-05-18指示に従い、元のコマンドパラメータの意味を保存します。

## 1. . 3つのマッチング入力を用意する {#1-prepare-three-matching-inputs}

実際のDDR回路図/PCBテンプレート、`_ddrbin_tool_config.txt`、およびSDKに一致する`rk3572_ddr_*MHz_v*.*.bin`を用意します。 テンプレートが設定ファイルがない場合は、その選択の rkbin デフォルトとレコードを使用する指示に従ってください。 同様のメモリ容量から設定を発明しないでください。 元のバイナリ、設定、ツールバージョン、ロールバックと再現性のための出力チェックサムを保存します。

## 2. . ADC Config は、サンプル値ではなくインデックスです。 {#2-adc-config-is-an-index-not-the-sampled-value}

| 設定 | ラインナップ | ダウン | ADC | DDRテンプレートの選定 |
|---|---|---|---|---|
| 1 | NC | 10 kΩ | 0 | LPDDR4(X) 200ボール |
| 2 | 10 kΩ | 1.13 kΩ | 416 | 顧客サービス |
| 3 | 10 kΩ | 2.49 kΩ | 816 | LPDDR4(X) 376-ボール |
| 4 | 10 kΩ | 4.3 kΩ | 1231 | LPDDR4(X) 196-ボール |
| 5 | 10 kΩ | 6.8 kΩ | 1658 | LPDDR4 342ボール |
| 6 | 10 kΩ | 10 kΩ | 2048 | LPDDR4(X) 556-ボール(4 CS) |
| 7 | 10 kΩ | 14.7 kΩ | 2437 | LPDDR5(X) 496-ボール(4 CS) / LPDDR4(X) 2×200-ボール(4 CS) |
| 8 | 10 kΩ | 23.2 kΩ | 2862 | LPDDR5(X) 441-ボール(4 CS) / LPDDR4(X) e/uMCP 254-ボール |
| 9 | 10 kΩ | 40.2 kΩ | 3279 | LPDDR5(X) 245-ボール / LPDDR4(X) 366-ボール (15×15) |
| 10 | 10 kΩ | 88.7 kΩ | 3680 | RFU |
| 11 | 10 kΩ | NC | 4095 | LPDDR5(X) 315ボール |

例えば、ADC 416 は Config 2 に対応しているため、`adc_value_to_ddr_config=2` ではなく `=416` を使用します。 Config 2は、LPDDR4ボードの普遍的な選択ではなく、ソース例で使用される顧客のスロットです。 ブート・ミディアム・セレクションは、ADCディバイダーテーブルも使用していますが、そのテーブルはブートオーダーを記述し、DDRマッピングをここで置き換えることができません。

## 3. . Linux の設定ワークフロー {#3-linux-configuration-workflow}

最初に一致するバージョンから `rkbin/tools/ddrbin_tool_user_guide.txt` を読み、ツールディレクトリから `ddrbin_tool.py` を実行します。 下記のコマンドはソーステンプレートを保持します。 テンプレート名と周波数/バージョンのワイルドカードを正確なファイル名に置き換えます。ワイルドカードは複数のDDRバイナリを選択することはできません。 ホストファイルを編集し、フラッシュをボードしない。

```text
./ddrbin_tool.py rk3572 模板名称_ddrbin_tool_config.txt rk3572_ddr_*MHz_v*.*.bin LPDDR4 adc_value_to_ddr_config=2
```

プラットフォーム rk3572、実際のPCBテンプレート構成、意図したDRAMタイプ、およびハードウェア抵抗器によって選択したADC Configを確認してください。 出力場所と命名は、インストールされたツールの指示に従います。 マッチングSDKパッケージフローを使用する前に、結果と修正ファイルを調べます。 ソースは、ADCテーブルなしでプラットフォーム上でDRAM-typeとADC引数を省略するように言います。このRK3572の例をすべてのプラットフォームに適用しないでください。

[![DDRBINツールと構成フィールド](/assets/rk3572-hardware-20261119/ddrbin-config-5.webp)](/assets/rk3572-hardware-20261119/ddrbin-config-5.webp)

*DDRBINツールと構成フィールド*

## 4. . Windows の設定ワークフロー {#4-windows-configuration-workflow}

ソースは、`rk_ddrBin_tool_windows`を使用します。 プラットフォーム、DramType(LPDDR4)、ADC Config(2例)を選択し、対象のDDRBINをインポートし、フィールドでテンプレートパラメータフィールドを入力します。 Linux-to-GUI フィールドマッピングをスクリーンショットからのみ推し出さない。マッチングツールのドキュメント、テンプレート、出力チェックを使用してください。 スクリーンショットの容量とタイミングは異なるDRAM部品ではデフォルトではありません。

[![Windows DDR パラメータの設定](/assets/rk3572-hardware-20261119/ddrbin-config-6.webp)](/assets/rk3572-hardware-20261119/ddrbin-config-6.webp)

*Windows DDRパラメータ設定*

## 5. .. 複数のプロファイルを1つの結果のバイナリで蓄積 {#5-accumulate-multiple-profiles-in-one-resulting-binary}

選択したDRAMタイプとADCプロファイルのみの動作が1つに変わります。 複数のプロファイルでは、最初の変更されたバイナリを2番目の入力として使用してから、その結果から続行します。 元のバイナリを一度に再オープンしても、以前の変更が蓄積されない。 レコード入力、出力、DRAMタイプ、コンフィグインデックスの各ステップで、各ハードウェア選択を検証します。

## 6. .. ファームウェアリリース前のアクセダンスレコード {#6-acceptance-record-before-firmware-release}

| アイテム | 条件 |
|---|---|
| ハードウェア | PCBの修正、完全なDRAMの部品、容量、ランクおよび合うACDの抵抗器 |
| ファイルのファイル | テンプレート、設定、ツールバージョン、オリジナル/最終バイナリチェックサム |
| 検証 | ログ、容量、メモリのストレスをブートし、各プロファイルの履歴書を再開 |

このページでは、設定ツールが実行されていないため、ゼロ5で生成されたファイルはテストされていない。 製造前に、ハードウェアとSDKの所有者は、最終バイナリを検証する必要があります。 正常に起動する1つの参照EVBは、すべてのメモリオプションを修飾しません。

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
