---
title: A733ディスプレイとカメラ:多重化、パワー、インプットブリッジ
description: A733ディスプレイとカメラ:多重化、電力および入力ブリッジ — ソースコードベースの回路の制約、パラメータ、検証。
excerpt: A733ディスプレイとカメラ:多重化、パワー、インプットブリッジ
translation_key: a733-display-camera-interface-design
slug: a733-display-camera-interface-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products: []
tags:
- A733
- ハードウェア設計
- オールウィンター
image: /assets/localized/figures/en/a09b9ed8c670824b87eb.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# A733ディスプレイとカメラ:多重化、パワー、インプットブリッジ

プラットフォーム参照用のソースコードベースのハードウェア設計トピックです。対応するArmSoMボードは確認できません。 パラメータは、ArmSoM測定ではなく、ソース参照です。 シリコンリビジョン、PCB、SDK/BSP、カーネル、ファームウェア、周辺仕様を実装前にチェックします。

A733 ソースは V0.9 ドラフトです。パラメーターとソフトウェアのサポートは変更される場合があります。 最終生産の約束ではありません。

**設計草案V0.9 §2.12–2.15、§2.18–2.19; PDF 83–100、102–106**

## ディスプレイリソースマップで始める {#start-with-a-display-resource-map}

4レーンのMIPI-DSIインターフェースは8レーンに組み込むことができます。DSI0のみDSCを持っています。 それぞれ4つのLVDSセットに4つのデータ車線があります:単一リンク1366×768@60Hzの二重リンク1920×1080@60Hz。 RGB888はPD/PBに及びます;D0/1/8/9/16/17は別のドメインの3.3V信号です。 LVDSクロックPD6/PD7はDSI時計PD4/PD5と異なり、コネクタの類似性は互換性を確立しません。 SPIインセルはSPI1を使用していますが、パネルのピンアウトと供給は異なります。 バックライトPWMは20kHz、参照30-50kHzの上のあります;力の設計の明るいパネルの一時的な事を評価して下さい。

## DPとUSB共有COMB0 {#dp-and-usb-share-comb0}

COMB0 を経由してのみ DP/eDP を終了します。 4レーンモードはUSB3を除外します。2レーンモードは共存できます。 別のeDPのパネルとタイプC DP-OUTを約束しないでください。 内部レーンの逆転がサポートされますが、P/N スワップはすべての差分ペアに一貫して適用されなければなりません。参照順序は SDK に一致します。 DP-REXTは3.01kΩ、1%です。eDPは100Ωおよび100nFのカップリングを使用し、共有タイプC USB3/DPのための95Ω参照と。 未使用でも、必要なレールを電源を入れたままにしてください。 HDMI OUT 2.0 は 4K60 に達しています。 0.8V/1.8V は、REXT は 1.62kΩ、1%、ペアは 100Ω です。

## カメラと外部ビデオ入力 {#cameras-and-external-video-input}

MCSIA/B はそれぞれ 4 つの車線および MCSIC 2 の参照の最高 2Gbps/lane、代わりとして NCSI を提供します。 カメラ再割り当てはソフトウェアの変更を必要とします。 SoC MCLK とリザーブキャパシタンス付近の33Ωを使用してください。 AVDD-CSIをクリーンかつ分離し、フォーカス/デジタルサプライを共有することで、シーケンス、電圧、電流に依存します。 TWIのプルアップを保持し、関連のない共有デバイスや同時センサーアドレスの競合を回避します。 A733には、ネイティブHDMI入力はありません。ガイドは、HDMI1.4参照最大でCSIブリッジを使用します。 DP入力は、外部のLT7911Dをネイティブレシーバーではなく使用しています。 CAMERA: ブリッジのドキュメントでプロトコルの方向を検証しながら、プロスは出力MIPI DSIを呼び出します。


## 参照図 {#reference-figures}

これらは、元の中国図ラベルを保持するページキャプチャです。 マッチング英語のエディションが見つかりませんでした。中国語のオリジナルを4言語で使用しています。 テキストパラメータと手順はコピー可能であり、サポートチェックをキャプチャします。 ページの数字は、物理的なPDFページです。

[![A733 ディスプレイとカメラ: 多重化、パワー、インプットブリッジ・A733-design・PDF 84](/assets/localized/figures/en/a09b9ed8c670824b87eb.webp)](/assets/localized/figures/en/a09b9ed8c670824b87eb.webp)

[![A733 ディスプレイとカメラ: 多重化、パワー、インプットブリッジ・A733-design・PDF 89](/assets/localized/figures/en/fd5b9818c71325a6d9ff.webp)](/assets/localized/figures/en/fd5b9818c71325a6d9ff.webp)

[![A733 ディスプレイとカメラ: 多重化、パワー、インプットブリッジ・A733-design・PDF 98](/assets/localized/figures/en/4315b6ab2d0328b526aa.webp)](/assets/localized/figures/en/4315b6ab2d0328b526aa.webp)

## ArmSoMプラットフォームの選択 {#choosing-an-armsom-platform}

ArmSoM プロジェクトでは、公式製品やドキュメントからプラットフォームを選択し、プロセッサ、インターフェイス、ソフトウェアのサポートを新たに確認します。 A733/H618回路は、別のSoCに仮定して転送されません。

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## シリーズ読書 {#series-reading}

- [A733 パワーシステム: AXP318W、シーケンシングと充電パス](/ja/articles/a733-power-sequence-pmic-design/)
- [A733メモリ設計:LPDDR4/4X/5、eMMCおよびUFS](/ja/articles/a733-ddr-emmc-ufs-design/)
- [A733時計と回復:26MHz、GPIOドメインとFEL](/ja/articles/a733-clock-gpio-recovery-design/)
- [A733周辺機器:USB、PCIe、Wi-Fi、イーサネット、オーディオ](/ja/articles/a733-usb-pcie-network-audio-design/)
- [A733 信頼性:ESD、EMI、サージ、熱的レビュー](/ja/articles/a733-esd-emi-thermal-review/)
- [A733・シリーズ指数](/ja/articles/a733-hardware-design-series/)

<!-- editable-source-tables -->

## 付録:MCSIピンマッピングを完了 {#appendix-complete-mcsi-pin-mapping}

V0.9・テーブル 2-6・PDF 98

| CSI | パッド | 2レーン | 4レーン |
| --- | --- | --- | --- |
| MCSI-A | PK0 | MCSIA_D0N | MCSIA_D0N |
| MCSI-A | PK1 | MCSIA_D0P | MCSIA_D0P |
| MCSI-A | PK2 | MCSIA_D1N | MCSIA_D1N |
| MCSI-A | PK3 | MCSIA_D1P | MCSIA_D1P |
| MCSI-A | PK4 | MCSIA_CKN | MCSIA_CKN |
| MCSI-A | PK5 | MCSIA_CKP | MCSIA_CKP |
| MCSI-A | PK6 | \ | MCSIA_D2N |
| MCSI-A | PK7 | \ | MCSIA_D2P |
| MCSI-A | PK8 | \ | MCSIA_D3N |
| MCSI-A | PK9 | \ | MCSIA_D3P |
| MCSI-B | PK10 | MCSIB_D0N | MCSIB_D0N |
| MCSI-B | PK11 | MCSIB_D0P | MCSIB_D0P |
| MCSI-B | PK12 | MCSIB_D1N | MCSIB_D1N |
| MCSI-B | PK13 | MCSIB_D1P | MCSIB_D1P |
| MCSI-B | PK14 | MCSIB_CKN | MCSIB_CKN |
| MCSI-B | PK15 | MCSIB_CKP | MCSIB_CKP |
| MCSI-B | PK16 | \ | MCSIB_D2N |
| MCSI-B | PK17 | \ | MCSIB_D2P |
| MCSI-B | PK18 | \ | MCSIB_D3N |
| MCSI-B | PK19 | \ | MCSIB_D3P |
| MCSI-C | PK20 | MCSIC_D0N | — |
| MCSI-C | PK21 | MCSIC_D0P | — |
| MCSI-C | PK22 | MCSIC_D1N | — |
| MCSI-C | PK23 | MCSIC_D1P | — |
| MCSI-C | PK24 | MCSIC_CKN | — |
| MCSI-C | PK25 | MCSIC_CKP | — |
