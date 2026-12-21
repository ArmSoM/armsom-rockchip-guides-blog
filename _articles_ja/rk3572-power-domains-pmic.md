---
title: 'RK3572 パワー設計: ドメイン、RK806-5、デュアル PMIC オプション'
description: RK3572供給ドメイン、保持、RK806-5コンポーネントとデュアルPMICタイプC検出チェック。
excerpt: RK3572供給ドメイン、保持、RK806-5コンポーネントとデュアルPMICタイプC検出チェック。
translation_key: rk3572-power-domains-pmic
slug: rk3572-power-domains-pmic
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
image: /assets/rk3572-hardware-20261119/guide-en-2-54.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## 利用条件 {#applicability}

このガイドでは、ArmSoM Zero5プロジェクトでRK3572ボードの設計と評価をサポートしています。 RK3572ハードウェア設計ガイドV1.1と付属のハードウェアパッケージを使用しています。 SoC インターフェイスは必ずしもボードに露出されていない。 最終的な Zero5 構成、オペレーティングシステム、カーネルのバージョンは、特定のハードウェアリビジョンのドキュメントに対してチェックする必要があります。 本記事ではArmSoMハードウェア測定が行なわれず、

RK3572の電源設計は接続電圧柵よりです。 ドメインシーケンシング、動的負荷、DDR保持、ウェイクパス、および周辺機器によるバックパワーメントのアカウントが必要です。 RK806-5 リファレンスとRK809C-8 と RK805B-8 オプションは、出力をカウントするだけで交換できません。

## 1. . 参照アーキテクチャを選択します。 {#1-select-the-reference-architecture}

パッケージは、RK806-5/RK806S-5 および RK809C-8 と RK805B-8 ブランチにバッテリープロジェクトを直接します。 RK806とRK806Sの対応する-5種類のバリエーションは、互換性のあるオプションとして提示されますが、メーカー、入力推奨事項、OTP構成は依然として問題ありません。 RK806-2はRK806-5の直接代わりではないです。 ベース名 RK806 は、電源シーケンスを識別しません。

[![典型的なRK806の関係](/assets/rk3572-hardware-20261119/guide-en-2-50.webp)](/assets/rk3572-hardware-20261119/guide-en-2-50.webp)

*典型的なRK806の関係*

## 2. . パワーツリーとローカルインターフェイスシーケンス {#2-power-tree-and-local-interface-sequences}

[![RK3572 の力木](/assets/rk3572-hardware-20261119/guide-en-2-54.webp)](/assets/rk3572-hardware-20261119/guide-en-2-54.webp)

*RK3572 パワーツリー*

| ブロック | ローカルシーケンス |
|---|---|
| UFS | 0.85 V → 1.8 V |
| USB | 0.75 V → 1.8 V → 3.3 V |
| MIPI/HDMI/eDP | 0.75 V → 1.8 V |
| PCIe/SATA/USBのコンボのPHY | 0.85 V → 1.8 V |
| DDR の PHY | DVDD → VDDQH → VDDQ / CKVDDQ |

ローカルインターフェイスシーケンスは、完全なパワーツリーの一部だけです。 参照は、最初にコア関連の供給を置きます, 続いて 1.8 V, DDR VDD2/1.2 V, 選択 3.3 V と SD の供給, DDR 0.9 V およびアクティブ状態 3.3 V, DDRPHY_VDDQ と最終的に RESET_L リリース. S0/S3 は参照の設計の力の状態を記述します; それらは自身によって別の板のスタンバイの行動を定義しません。

## 3. . ウェイクソースは保持力を決定する {#3-wake-sources-determine-retention-power}

| ユースケース | 確認のための保持条件 |
|---|---|
| 最少電力参照の状態 | DDRPHY_VDDQH + PMU_LOGIC + PMUIO0/1 |
| USBの隠された | OSC + USB2 PHY(シーエスシーピー) |
| USB 4Gの波 | OSC + PLL + LOGIC + USB |
| 音声/GMAC の波 | OSC + PLL + LOGIC |
| CEC | OSC + LOGIC |
| IR / PWM | OSC を選択します。 PMU ドメイン PWM を選択します。 |
| その他のGPIO | OSC + LOGIC + 対応するVCCIO |

これらは、ガイドからウェイク関連の保持アイテムであり、DDR、PMIC、および周辺機器の要件と組み合わせることです。 LOGICをオフにするGPIO保持を設定。 SoC I/O がオフ時に周辺機器が作動している場合、後処理と未塗装のプルアップを確認してください。 電流、ドメイン電圧、ウェイクソースを使用してサスペンション/再開ログを一緒に検証します。

## 4. . RK806制御、ボタンおよび入力供給 {#4-rk806-control-buttons-and-input-supply}

| チェック | 設計要件 |
|---|---|
| VCCA | 最初に、または他の入力で適用して下さい;他の入力を遅れないで下さい |
| I2C | CS → VCCA; SDA/SCL: 2.2 kΩ → PMUIO0 |
| RESETB | 100 nF;総容量≤0.3 μF |
| PWRON | 45 kΩ内部プルアップ。20 msの低速は電源オンを開始します |
| VDC | 0.8 Vの高しきい値; 推奨 >1 V VCCA以上 |

参照板の推薦からRK806の入力指定を分けて下さい:文書化された操作範囲は2.7–5.5 Vです、一方通常のRK806の参照は4 Vを推薦します。 特定のRK806Sオプションの入力機能も確認します。 長押しの操業停止は6/8/10/12sを選ぶことができます。 VDCを恒久的に高まるとハードウェアシャットダウンに影響します。そのため、ボタンと自動起動で調整します。

## 5. .. バックインダクタ、コンデンサーおよび動的負荷 {#5-buck-inductors-capacitors-and-dynamic-loads}

| バックナンバー | 口の最高 | ジン/クアウト | L | イスラーム | DCR |
|---|---|---|---|---|---|
| 1 | 6.5 A | 22 / 66 µF | 0.24 µH | ≥7.8 A | <15 mΩ |
| 2–4 | 5 A | 22 / 66 µF | 0.24 µH | ≥6.5 A | <20 mΩ |
| 5–10 | 3 A | 10 / 44 µF | 0.47 µH | ≥4 A | <40 mΩ |

これらは、参照選択条件であり、添加物の見積もりではなく RK3572 消費。 誘導器の温度上昇、DCの偏差および一時的な飽和を点検し、DCの偏差の後で陶磁器のキャパシタンスを評価して下さい。 LDOの出力容量は少なくとも2.2 μFです。 PLDO入力は、少なくとも出力を上回る必要があります 0.2 V 少なくとも 2 V . . . NLDO もニーズも 0.2 V ヘッドルーム、VCCA で出力する追加限定 1.5 V.

## 6. .. デュアルPMIC V1.4のC型検出 {#6-type-c-detection-in-dual-pmic-v14}

デュアルPMIC V1.4 参照は 2026-10-12 アダプターおよび Type-C 共有 RK809C VDC (pin 61) のための HUSB311 の検出を加えます。 HUSB311は、変更ノートのデフォルトで、代替GPIOセクション部品が非人口化されています。 GPIO 電圧検出は、完全な USB PD 実装ではありません。 古い回路図を再利用する際に、CC の検出、VDC、インサート/リモバル、シャットダウンを一緒に確認します。

## 7. . プレレイアウトリリースとファーストボードチェックリスト {#7-pre-layout-release-and-first-board-checklist}

完全なPMICのサフィックス、OTPの入力源、柵の電圧および現在の予算を記録して下さい。 デフォルトの GPIO の状態、周辺機器のバックパワー、RESET_L および DDR シーケンシングを確認します。 コールドブート、ウォームリセット、ロングプレスシャットダウン、パワーインサート/リモバルを測定します。 負荷テストはCPU、NPU、DDRおよび周辺機器を組み合わせる必要があります。 電圧のミニマとリップルをスコープに検査し、平均的なマルチメーター読み取りだけでなく、。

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
