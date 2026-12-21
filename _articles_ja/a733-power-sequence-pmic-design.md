---
title: 'A733 の電力システム: AXP318W、シーケンシングおよび充満道'
description: 'A733 パワーシステム: AXP318W、シーケンシングと充電パス — ソースベースの回路の制約、パラメータ、検証。'
excerpt: 'A733 の電力システム: AXP318W、シーケンシングおよび充満道'
translation_key: a733-power-sequence-pmic-design
slug: a733-power-sequence-pmic-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products: []
tags:
- A733
- ハードウェア設計
- オールウィンター
image: /assets/allwinner-hardware-series/a733-design-p19.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# A733 の電力システム: AXP318W、シーケンシングおよび充満道

プラットフォーム参照用のソースコードベースのハードウェア設計トピックです。対応するArmSoMボードは確認できません。 パラメータは、ArmSoM測定ではなく、ソース参照です。 シリコンリビジョン、PCB、SDK/BSP、カーネル、ファームウェア、周辺仕様を実装前にチェックします。

A733 ソースは V0.9 ドラフトです。パラメーターとソフトウェアのサポートは変更される場合があります。 最終生産の約束ではありません。

**設計草案V0.9 §2.1; PDF 17–41**

## 参照力ツリーを保存 {#preserve-the-reference-power-tree}

AXP318Wは9つのDCDCs、2つのスイッチおよび29 LDOsを提供します;DCDC2–9はCOTを使用します。 電圧マッチのため、事前にプログラムされたレールまたは共有DCXO / PLLの供給を再オーダーしないでください。 VCC-RTCは、最初に立ち上がり、動力を与えられたままにします。 3つの安定供給ステップの後再設定リリース。メインオシレータは、PMU_RESETリリース後に6msを開始します。 BOOT0はVDD18-LPDDR≥VCC-DRAM≥VCC09-VDD2L≥VCC-VDDQのDRを可能にします。 ソフトウェアシャットダウンは、電源除去前にリセットを解除し、1ステップを待つ。 6秒の硬いシャットダウンやバッテリー除去は、このシーケンスを追っていません。

## フィードバックと安定性 {#feedback-and-stability}

DCDC2/3/4/5はSoC SYS/CPUB/GPU/CPULのフィードバック ピンから戻ります。 DCDC7は、PMU出力コンデンサで直接ではなく、SoCまたはDRAM負荷コンデンサで感覚します。 COT DCDC2-9はPMUで1 22μFを割り当てます;他のバルクコンデンサーは負荷に所属します。 静電容量を無差別に加えることはループ安定性をセットアップできます。 未使用のDCDC/LDO出力でも入力を保ちます。 SW1/SW2 G15/H15 の入力パスは少なくとも 2A を運びなければなりません。 ALDO2/3/4 は PSRR の入力として ALDO1 を使用します; DLDO は PS の入力を保持します。

## 入力、充電および一時的な負荷 {#input-charging-and-transient-loads}

HUSB311 VBUS を VBUS のコネクターに、VBUS-318 接続しません接続して下さい。 DCIN-PSバイパスは、対応する充電器/OVP保護された設計にのみ属しています。 デュアルタイプCの参照は、両方のポートを同時に満たすことはできません。 USB2.0擬似CCポートはPDアダプタと交渉しません。外部電源は、ポートあたり≤500mAおよび≤1A合計です。 AXP515は、5V/2A を参照しています。AXP519 2セル設計のデフォルトは、適切な OVP のしきい値を必要とする PD 9V/2A です。 電池保護、コネクター、BMUおよびPMUを渡るバックライト/アンプのtransientsを測定して下さい。 2セル設計では、システムIRQに直接ではなく、IRQからCPUSへのIRQを、AXP2602のガウジングも必要です。

## 変数参照 {#parameter-reference}

| アイテム | ソース参照 |
| --- | --- |
| DCDC1/6/8/9 誘導器 | 1μH; 4A;負荷≤80%;DCR <100mΩ |
| DCDC2/3/4/5 誘導器 | 0.33μH; 4A;負荷≤80%;DCR <100mΩ |
| バッテリーレスドロップのデフォルト閾値 | 2.8V;ソフトウェア構成可能 |
| AXP519の誘導器の参照 | 2.2μH;≥3.5A;負荷≤80%の飽和の流れ;DCR <100mΩ |

## 参照図 {#reference-figures}

これらは、元の中国図ラベルを保持するページキャプチャです。 マッチング英語のエディションが見つかりませんでした。中国語のオリジナルを4言語で使用しています。 テキストパラメータと手順はコピー可能であり、サポートチェックをキャプチャします。 ページの数字は、物理的なPDFページです。

[![A733 パワーシステム: AXP318W、シーケンシングと充電パス ・ A733-design ・ PDF 19](/assets/allwinner-hardware-series/a733-design-p19.webp)](/assets/allwinner-hardware-series/a733-design-p19.webp)

[![A733 パワーシステム: AXP318W、シーケンシングと充電パス ・ A733-design ・ PDF 24](/assets/localized/figures/en/8017de4b5a29c4d511d1.webp)](/assets/localized/figures/en/8017de4b5a29c4d511d1.webp)

[![A733 パワーシステム: AXP318W、シーケンシングと充電パス ・ A733-design ・ PDF 33](/assets/localized/figures/en/999ac3c2ff2d4cadb152.webp)](/assets/localized/figures/en/999ac3c2ff2d4cadb152.webp)

## ArmSoMプラットフォームの選択 {#choosing-an-armsom-platform}

ArmSoM プロジェクトでは、公式製品やドキュメントからプラットフォームを選択し、プロセッサ、インターフェイス、ソフトウェアのサポートを新たに確認します。 A733/H618回路は、別のSoCに仮定して転送されません。

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## シリーズ読書 {#series-reading}

- [A733メモリ設計:LPDDR4/4X/5、eMMCおよびUFS](/ja/articles/a733-ddr-emmc-ufs-design/)
- [A733時計と回復:26MHz、GPIOドメインとFEL](/ja/articles/a733-clock-gpio-recovery-design/)
- [A733 ディスプレイとカメラ: 多重化、電源、入力橋](/ja/articles/a733-display-camera-interface-design/)
- [A733周辺機器:USB、PCIe、Wi-Fi、イーサネット、オーディオ](/ja/articles/a733-usb-pcie-network-audio-design/)
- [A733 信頼性:ESD、EMI、サージ、熱的レビュー](/ja/articles/a733-esd-emi-thermal-review/)
- [A733・シリーズ指数](/ja/articles/a733-hardware-design-series/)

<!-- editable-source-tables -->

## 付録: SoC-sideのdecoupling {#appendix-soc-side-decoupling}

V0.9・PDF 53

ソースは「またはより大きい」と述べ、≥として保持されます。 DC-biasの判定、パッケージ、参照BOMを一緒にチェックしてください。 わずかな総容量は個々の部品を交換しません。

| レール | 上場コンデンサ | 予約済み |
| --- | --- | --- |
| VDD-CPUB | 2 × ≥22µF; 1 × 10µF; 1 × 4.7µF; 3 × 2.2µF; 2 × 1µF | 1～2×100nF |
| VDD-CPUL | 2 × ≥22µF; 1 × 10µF; 1 × 4.7µF; 4 × 2.2µF; 4 × 1µF | — |
| VDD-GPU | 1 × ≥10µF; 4 × 2.2µF | 2～3×100nF |
| VDD-VE | 1 × ≥10µF; 1 × ≥4.7µF; 1 × 2.2µF; 1 × 1µF | 1～2×100nF |
| VDD-SYS | 2 × ≥22µF; 3 × 10µF; 2 × 4.7µF; 1 × 2.2µF; 3 × 1µF | 3～4×100nF |
| VCC-DRAM | 1 × ≥22µF; 1 × 10µF; 1 × 2.2µF; 4 × 1µF | 2～3×100nF |
