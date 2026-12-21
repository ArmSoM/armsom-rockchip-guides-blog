---
title: A733周辺機器:USB、PCIe、Wi-Fi、イーサネット、オーディオ
description: A733周辺機器:USB、PCIe、Wi-Fi、イーサネット、オーディオ — ソースベースの回路の制約、パラメータ、検証。
excerpt: A733周辺機器:USB、PCIe、Wi-Fi、イーサネット、オーディオ
translation_key: a733-usb-pcie-network-audio-design
slug: a733-usb-pcie-network-audio-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products: []
tags:
- A733
- ハードウェア設計
- オールウィンター
image: /assets/localized/figures/en/ea8c8a90d1dce0f70cdd.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# A733周辺機器:USB、PCIe、Wi-Fi、イーサネット、オーディオ

プラットフォーム参照用のソースコードベースのハードウェア設計トピックです。対応するArmSoMボードは確認できません。 パラメータは、ArmSoM測定ではなく、ソース参照です。 シリコンリビジョン、PCB、SDK/BSP、カーネル、ファームウェア、周辺仕様を実装前にチェックします。

A733 ソースは V0.9 ドラフトです。パラメーターとソフトウェアのサポートは変更される場合があります。 最終生産の約束ではありません。

**設計草案V0.9 §2.7–2.9、§2.14、§2.16–2.17、§2.20–2.21; PDF 65–80、96–97、101–108**

## USB のコントローラーおよび PCIe の時計 {#usb-controllers-and-pcie-clocks}

USB0/1はUSB2.0です;USB2-U3は10Gbps USB3.1パスにアップしています。 USB0/2サポートOTG、USB1はホスト専用であり、書き込みはUSB0を使用します。 USB0/1は睡眠から目覚めます。 USB2はしません。 標準タイプCはUSB0とUSB2-U3を結合します。 SuperSpeed は COMB0/1 のデフォルト COMB0 を使用できます。 コントローラの数値はプロトコル生成ではありません。 USB2 DP/DM保護リファレンス<5pF、SuperSpeed <1pF;汎用90Ω USB2ルーティングは、95Ωで共有高速図を上書きしません。 PCIeは1レーン、2.0/3.0:2.0はSoCクロックとエンドポイントバイアスを使用しています。3.0は、そのバイアス回路なしで外部クロックを推薦します。

## 無線、イーサネットおよびセンサー {#wireless-ethernet-and-sensors}

Wi-Fi の SDIO を PG にマッチし、PM への中断を待ちます。1.8V 32KFOUT プルアップはスタンバイを生きなければなりません。 同梱のPCM DOUT/DIN、UART TX/RX、RTS/CTSを横断し、同名の時計と同期を接続します。 アンテナを準備する π マッチングと、新規ボード上での実行/マッチングテストを実行します。 SDIO CLKは33Ω、D0-D3をCLKの不一致<500mil>に使用します。 GMACは、外部のPHY、RTL8211Fを、任意25MHz SoCのfanoutと参照します;磁気のないRJ45は外的な変圧器を要求します。 センサーVCCとIOVCCを別々に検証し、アドレスの競合を避け、PL割込みでスタンバイセンサーを保ちます。 GPSは、統合衛星受信機ではなく、50Ω RF、起動電流およびリセットバックフィードレビューを必要とする外部モジュールです。

## 音声は戻りパスで始まり、状態を有効にします {#audio-starts-with-return-paths-and-enable-states}

AC101に2つのADCs/two DACsがあります;AC101Bに3つのADCs/two DACsおよび別のヘッドフォン検出の詰め物があります。 AEC は AC107 を参照します。 ポップアップに対して非TWIアンプENを低く引きます。 高出力アンプはPMU PS/DCINをロードしてはならない。 バッテリー式アンプは、電流感度後に接続します。 ヘッドホンジャック付近の地上HPOUTFB、L/Rにビーズを差し込みません。 ジャックなしで外部アンプは、フィードバックとRCネットワークを必要としています。 Type-C アナログオーディオ スイッチング デフォルト USB にフラッシュ オンとスタンバイ ウェイクのために動力を与えられたまま. DPでは、リファレンスはBCT4690を使用し、互換性のないWAS4766Cを使用します。 詰め物とソフトウェアの検出の極性を一緒に検証します。


## 参照図 {#reference-figures}

これらは、元の中国図ラベルを保持するページキャプチャです。 マッチング英語のエディションが見つかりませんでした。中国語のオリジナルを4言語で使用しています。 テキストパラメータと手順はコピー可能であり、サポートチェックをキャプチャします。 ページの数字は、物理的なPDFページです。

[![A733周辺機器:USB、PCIe、Wi-Fi、イーサネット、音声、A733設計・PDF 67](/assets/localized/figures/en/ea8c8a90d1dce0f70cdd.webp)](/assets/localized/figures/en/ea8c8a90d1dce0f70cdd.webp)

[![A733周辺機器:USB、PCIe、Wi-Fi、イーサネット、音声・A733設計・PDF 75](/assets/allwinner-hardware-series/a733-design-p75.webp)](/assets/allwinner-hardware-series/a733-design-p75.webp)

[![A733周辺機器:USB、PCIe、Wi-Fi、イーサネット、音声・A733設計・PDF 106](/assets/localized/figures/en/350bc526da2f43936be3.webp)](/assets/localized/figures/en/350bc526da2f43936be3.webp)

[![A733周辺機器:USB、PCIe、Wi-Fi、イーサネット、音声・A733設計・PDF 108](/assets/allwinner-hardware-series/a733-design-p108.webp)](/assets/allwinner-hardware-series/a733-design-p108.webp)

## ArmSoMプラットフォームの選択 {#choosing-an-armsom-platform}

ArmSoM プロジェクトでは、公式製品やドキュメントからプラットフォームを選択し、プロセッサ、インターフェイス、ソフトウェアのサポートを新たに確認します。 A733/H618回路は、別のSoCに仮定して転送されません。

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## シリーズ読書 {#series-reading}

- [A733 パワーシステム: AXP318W、シーケンシングと充電パス](/ja/articles/a733-power-sequence-pmic-design/)
- [A733メモリ設計:LPDDR4/4X/5、eMMCおよびUFS](/ja/articles/a733-ddr-emmc-ufs-design/)
- [A733時計と回復:26MHz、GPIOドメインとFEL](/ja/articles/a733-clock-gpio-recovery-design/)
- [A733 ディスプレイとカメラ: 多重化、電源、入力橋](/ja/articles/a733-display-camera-interface-design/)
- [A733 信頼性:ESD、EMI、サージ、熱的レビュー](/ja/articles/a733-esd-emi-thermal-review/)
- [A733・シリーズ指数](/ja/articles/a733-hardware-design-series/)
