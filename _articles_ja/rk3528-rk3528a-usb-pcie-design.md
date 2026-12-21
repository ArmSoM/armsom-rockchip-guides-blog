---
title: RK3528 / RK3528A USBとPCIe:共有PHYとチャネルレビュー
description: RK3528 / RK3528A USBとPCIe:共有PHYとチャネルレビュー。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。
excerpt: RK3528 / RK3528A USBとPCIe:共有PHYとチャネルレビュー。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。
translation_key: rk3528-rk3528a-usb-pcie-design
slug: rk3528-rk3528a-usb-pcie-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige1
tags:
- RK3528
- RK3528A
- ハードウェア設計
image: /assets/localized/figures/en/705dedf565baedc15edb.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3528 / RK3528A USBとPCIe:共有PHYとチャネルレビュー

このエンジニアリングトピックは、中国RK3528 V1.0(2023-05-25)とRK3528A V1.0(2023-07-12)のハードウェアガイドに基づいています。 PDFの逐次翻訳ではありません。 議論された章は、ドロップインチップの互換性を確立しない密接に整列されます。 オフィシャル[Sige1ボードのドキュメンテーション](https://docs.armsom.org/armsom-sige1)は、ArmSoM [Sige1](https://www.armsom.org/sige1)でRK3528を識別し、関連するアプリケーションを評価する製品を提供します。 これは、RK3528AボードとしてSige1を識別したり、チップの交換性を確立しません。 SoC 参照回路は Sige1 の回路図ではありません。 実際の製品にピン、パッケージ、BSP/SDK、カーネル、ボードリビジョンを確認します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**§2.3.4; PDF 55–61、141–145**

## コネクターを引く前に組合せを選んで下さい {#choose-the-combination-before-drawing-connectors}

2つのUSB2 PHYsおよび1 PCIe2.0/USB3のコンボPHYはすべての港が同時に作動しません。 ガイドリストUSB2 HOST1 + USB2 OTG0 + PCIe2.0、またはUSB2 HOST1 + USB3 OTG0。 PCIeはRCとして運営しています。 USB2 OTG0はファームウェアダウンロードパスです:製品がユーザーUSBポートを持っていない場合でも、D + / D -とVBUSDETを保存します。 ファームウェア、デバイスツリー、および回路図の割り当ては、1つのリソースマトリクスを共有する必要があります。

## 力、終了および保護を一緒に見直して下さい {#review-power-termination-and-protection-together}

USB HOST 5Vは、22μF以上のフィルタリングと100nFの電流制限スイッチを使用する必要があります。 ポータブルドライブでは、ソースは100μF以上を推奨し、実際の侵入と切換能力チェックで続きます。 USB2データでは、2.2Ωを使用しています。USB3 TXは100nF、できれば0201、RXは0Ωを予約します。 使用する場合には、OTG ID は 100Ω および ESD の保護を要求します。 回路の章はPCBのテーブルが≤0.2pFを与える間USB3 ESDのキャパシタンス≤0.33pFを与えます。 参照を両方見やすくし、予算をきつくり、選択した部分を検証します。

## PCB 値を明示的な制約に変える {#turn-pcb-values-into-explicit-constraints}

PCIe データは、差動 90Ω±10%、対向ミスマッチ <6mil、長さ <6in; REFCLK は 100Ω±10% と誤差 <12mil、 より大きな 2 つで使用しています。 USB3は90Ω±10%、不一致<6mil、HOSTの長さ<6inおよびDevice/OTG <5in、できればほとんどの2つのビアで使用します。 USB2は90Ω±10%、不一致<20milおよび長さ<6in;できればほとんどの4つのビアスで6つ以上決して使用しません。 PCIeテーブルの相互ペアマッチングエントリは、意味のあるタイミングの説明なしで<6inです。 正確なスカウ予算としてそれを処理しないでください。 ステッチガードは、約300milの地面をガードし、連続参照グラウンドを維持します。

## 参照パラメータ {#reference-parameters}

| アイテム | ソース値 |
| --- | --- |
| USB3/PCIeのデータインピーダンス | 90Ω ±10% |
| PCIe REFCLK インピーダンス | 100Ω ±10% |
| USB3 ESD:2つのソース制限 | ≤0.3pF/≤0.2pF |


## ソースイラストと場所 {#source-illustrations-and-locations}

対応する英語の原本は供給されません。 中国語PDFは、以下の4つの言語で、チップと物理的なページごとにラベルを付けて使用しています。 RK3528の画像はRK3528Aイメージとして提示されていません。

[![RK3528・RK3528 / RK3528A USBとPCIe:共有PHYとチャンネルレビュー・PDF 56](/assets/localized/figures/en/705dedf565baedc15edb.webp)](/assets/localized/figures/en/705dedf565baedc15edb.webp)

RK3528・CN・PDF 56

[![RK3528 · RK3528 / RK3528A USBとPCIe:共有PHYとチャネルレビュー·PDF 60](/assets/localized/figures/en/3eccde420c5e5a12613c.webp)](/assets/localized/figures/en/3eccde420c5e5a12613c.webp)

RK3528・CN・PDF 60

[![RK3528・RK3528 / RK3528A USBとPCIe:共有PHYとチャンネルレビュー・PDF 58](/assets/localized/figures/en/10806f723504e3bf6ea6.webp)](/assets/localized/figures/en/10806f723504e3bf6ea6.webp)

RK3528・CN・PDF 58

[![RK3528A・RK3528 / RK3528A USBとPCIe:共有PHYとチャンネルレビュー・PDF 56](/assets/localized/figures/en/697d73f83dc5d69536f6.webp)](/assets/localized/figures/en/697d73f83dc5d69536f6.webp)

RK3528A・CN・PDF 56

[![RK3528A · RK3528 / RK3528A USBとPCIe:共有PHYとチャネルレビュー·PDF 60](/assets/localized/figures/en/1f3e78347b2a74881ea8.webp)](/assets/localized/figures/en/1f3e78347b2a74881ea8.webp)

RK3528A・CN・PDF 60

[![RK3528A・RK3528 / RK3528A USBとPCIe:共有PHYとチャンネルレビュー・PDF 58](/assets/localized/figures/en/35fa0d9a3552acdd8fe6.webp)](/assets/localized/figures/en/35fa0d9a3552acdd8fe6.webp)

RK3528A・CN・PDF 58

## 開発・文書化 {#development-and-documentation}

独自のドキュメントからArmSoM製品を選択します。このシリーズは、ArmSoMがRK3528 / RK3528Aボードを提供すると主張していません。 既存のArmSoMボードのインターフェースとソフトウェア経験により、ワークフローを通知できますが、これらの電圧、ピン、PCBルールは変更できません。

- [ArmSoM](https://www.armsom.org/)・[ArmSoM Docs](https://docs.armsom.org/)
- [RK3528/RK3528A ハードウェア設計:9つの工学トピック](/ja/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528/RK3528A ストレージおよびワイヤレスインターフェース: eMMC、FSPI、SDMMC、SDIO](/ja/articles/rk3528-rk3528a-storage-sdio-design/)
- [RK3528/RK3528A ディスプレイとオーディオ:HDMI、CVBS、TSI、アナログレイアウト](/ja/articles/rk3528-rk3528a-display-audio-design/)
