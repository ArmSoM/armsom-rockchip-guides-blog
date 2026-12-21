---
title: 'A733 メモリ設計: LPDDR4/4X/5、eMMC および UFS'
description: A733メモリ設計:LPDDR4/4X/5、eMMCおよびUFS — ソースコードベースの回路制約、パラメータ、検証。
excerpt: 'A733 メモリ設計: LPDDR4/4X/5、eMMC および UFS'
translation_key: a733-ddr-emmc-ufs-design
slug: a733-ddr-emmc-ufs-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products: []
tags:
- A733
- ハードウェア設計
- オールウィンター
image: /assets/localized/figures/en/e7434ad6bbc713df60e2.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# A733 メモリ設計: LPDDR4/4X/5、eMMC および UFS

プラットフォーム参照用のソースコードベースのハードウェア設計トピックです。対応するArmSoMボードは確認できません。 パラメータは、ArmSoM測定ではなく、ソース参照です。 シリコンリビジョン、PCB、SDK/BSP、カーネル、ファームウェア、周辺仕様を実装前にチェックします。

A733 ソースは V0.9 ドラフトです。パラメーターとソフトウェアのサポートは変更される場合があります。 最終生産の約束ではありません。

**設計草案V0.9 §2.2、§2.4–2.6; PDF 41–44、55–65**

## 等しいDDRの電圧は変更可能な柵をしません {#equal-ddr-voltages-do-not-make-rails-interchangeable}

一致する回路図/PCBテンプレートを選択する前に、タイプ、チップの選択と幅を選択し、参照の指定子を保存します。 差動インピーダンスは85Ω、単体50Ωです。 SoC SZQは、120Ω、1%プルダウンを採用しています。 デバイス側の参照は240Ω、1%からVCC-VDDQまで、実際のメモリの対象となります。 GPADC と固定 PH16 は 16 DRAM_PARA セット番号 0–15 を選択します。 後で GPIO 再使用はブートの革紐のために考慮しなければなりません。 検証が変更されるまで、コンデンサーのフットプリントとデバッギングのプロビジョニングを保持します。

## eMMCおよびSDに異なった制約があります {#emmc-and-sd-have-different-constraints}

HS200/HS400は、1.8V VCCQとモノトーンのスタートアップでPCドメインを要求します。 200MHzのHS400は<1000milを推薦します;一般的なセクションは別々に<2000milおよび≤300milの不一致をCLKに可能にします。 一般的な制限を高速モードに置き換えないでください。 SoCクロック、50Ωルーティング、フローティングNC/RFUで33Ω使用 SD3.0は内部の転換のための3.3V/1.8Vの供給を両方必要とします。 クロックのshuntのキャパシタンス≤15pF;SD3.0のためのTVS ≤5pFおよびSD2.0のための<35pF;DETの1kΩを保って下さい。 メタルカードトレイはソフトスタートが必要です。シンプルな0Ωリンクで供給保護を交換しないでください。

## 配線力の前にUFSの生成を一致して下さい {#match-ufs-generation-before-wiring-power}

インターフェイスは、ドラフトの11.6Gbps /レーンまで2レーンを持っています。 UFS3.1は、ストレージ機能に限定されています。 UFS2.0/2.2 は VCCQ2=1.8V および VCC=3.3V を使用します; 3.0/3.1 は VCCQ=1.2V および VCC=2.5V をデフォルト、任意に 3.3V を使用します。 DC8SETとPMICの出力を一緒に構成します。 DINとRXをDOUTに接続します。 RSTは1.2Vを目標にし、1.8V IOの設計のためのディバイダーを要求します。 SoC によって証明される時計を頑固なまま保護します。 供給のさざ波 <5%、跡>30milおよび少なくとも600mA容量。 UFS 信号を未使用にすると、フロートが生じることがありますが、必要な供給は動力を与えられたままです。

## 変数参照 {#parameter-reference}

| アイテム | ソース参照 |
| --- | --- |
| 供給ドメイン | LPDDR4 / LPDDR4X / LPDDR5 |
| VCC-DRAM: DCDC7 | 1.1V / 1.1V / 1.05V |
| VCC-DRAML: DCDC6 | 0.8V / 0.6V / 0.5V |
| デバイス VCC-VDDQ | DCDC7 1.1V / DCDC6 0.6V / DCDC6 0.5V |
| LPDDR5 VDD2L | ELDO1 0.9V |
| デバイス / SoC 1.8V | CLDO1 / CLDO3 |

## 参照図 {#reference-figures}

これらは、元の中国図ラベルを保持するページキャプチャです。 マッチング英語のエディションが見つかりませんでした。中国語のオリジナルを4言語で使用しています。 テキストパラメータと手順はコピー可能であり、サポートチェックをキャプチャします。 ページの数字は、物理的なPDFページです。

[![A733メモリ設計:LPDDR4/4X/5、eMMCおよびUFS・A733設計・PDF 43](/assets/localized/figures/en/e7434ad6bbc713df60e2.webp)](/assets/localized/figures/en/e7434ad6bbc713df60e2.webp)

[![A733 メモリ設計: LPDDR4/4X/5、eMMC および UFS ・ A733-design ・ PDF 44](/assets/localized/figures/en/c46c547d0cd0aa3949b9.webp)](/assets/localized/figures/en/c46c547d0cd0aa3949b9.webp)

[![A733メモリ設計:LPDDR4/4X/5、eMMCおよびUFS・A733設計・PDF 64](/assets/allwinner-hardware-series/a733-design-p64.webp)](/assets/allwinner-hardware-series/a733-design-p64.webp)

## ArmSoMプラットフォームの選択 {#choosing-an-armsom-platform}

ArmSoM プロジェクトでは、公式製品やドキュメントからプラットフォームを選択し、プロセッサ、インターフェイス、ソフトウェアのサポートを新たに確認します。 A733/H618回路は、別のSoCに仮定して転送されません。

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## シリーズ読書 {#series-reading}

- [A733 パワーシステム: AXP318W、シーケンシングと充電パス](/ja/articles/a733-power-sequence-pmic-design/)
- [A733時計と回復:26MHz、GPIOドメインとFEL](/ja/articles/a733-clock-gpio-recovery-design/)
- [A733 ディスプレイとカメラ: 多重化、電源、入力橋](/ja/articles/a733-display-camera-interface-design/)
- [A733周辺機器:USB、PCIe、Wi-Fi、イーサネット、オーディオ](/ja/articles/a733-usb-pcie-network-audio-design/)
- [A733 信頼性:ESD、EMI、サージ、熱的レビュー](/ja/articles/a733-esd-emi-thermal-review/)
- [A733・シリーズ指数](/ja/articles/a733-hardware-design-series/)
