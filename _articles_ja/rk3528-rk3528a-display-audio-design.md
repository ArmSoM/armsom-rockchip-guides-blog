---
title: RK3528/RK3528Aの表示および可聴周波:HDMI、CVBS、TSIおよびアナログのレイアウト
description: RK3528/RK3528Aの表示および可聴周波:HDMI、CVBS、TSIおよびアナログのレイアウト。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。
excerpt: RK3528/RK3528Aの表示および可聴周波:HDMI、CVBS、TSIおよびアナログのレイアウト。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。
translation_key: rk3528-rk3528a-display-audio-design
slug: rk3528-rk3528a-display-audio-design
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
image: /assets/localized/figures/en/ea744a874a77adaef97d.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3528/RK3528Aの表示および可聴周波:HDMI、CVBS、TSIおよびアナログのレイアウト

このエンジニアリングトピックは、中国RK3528 V1.0(2023-05-25)とRK3528A V1.0(2023-07-12)のハードウェアガイドに基づいています。 PDFの逐次翻訳ではありません。 議論された章は、ドロップインチップの互換性を確立しない密接に整列されます。 オフィシャル[Sige1ボードのドキュメンテーション](https://docs.armsom.org/armsom-sige1)は、ArmSoM [Sige1](https://www.armsom.org/sige1)でRK3528を識別し、関連するアプリケーションを評価する製品を提供します。 これは、RK3528AボードとしてSige1を識別したり、チップの交換性を確立しません。 SoC 参照回路は Sige1 の回路図ではありません。 実際の製品にピン、パッケージ、BSP/SDK、カーネル、ボードリビジョンを確認します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**§2.3.5–2.3.7;§3.3 HDMI/ACODEC/audio; PDF 62–75、143、148–149**

## HDMI 機能を回路とともに読む {#read-hdmi-capability-together-with-its-circuit}

VOPには2つの出力ポートがあり、ガイドはHDMIとCVBSパスを表示します。 HDMI2.0 TXは4K@60HzにRGB/YCbCr444/YCbCr420を10bitまで達します。 HDMI_REXTは1kΩ、1%をSOCの近くで接地させる必要があります。 任意にそれを変更しないでください。 CP は 3.3V であるが、HPD および DDC ピンは 5V の許容として記述されます: これはすべての関連した IO 5V を互換性作らない。 コネクタでHPDに1kΩを置き、100kΩのプルダウンを予約します。 5Vの供給動作とホットプラグを検証します。

## コンプライアンスのための調整オプションを予約 {#reserve-adjustment-options-for-compliance}

ソースは、HDMIアナログ部分がHDMI2.1のために設計されていましたが、HDMI2.0として露出された機能を説明すると述べています。これはHDMI2.1の機能の証拠ではありません。 速いTMDSの端のために、それは任意1pFをデータP/N、シリーズの4.7Ωおよび目およびEMIの結果に従ってポップされるクロック共通モードチョークで基づかせることを提案します。 PCBの参照は100Ω±10%、対対対の不一致<6milの、対の<480milの長さ <5inのESDの容量≤0.2pFであり、ほとんどの2つのビアでできれば。 TSIは、搬送ストリーム入力です。テーブルの誤字CIFはカメラインターフェイスを確立しません。

## アナログ・デジタルオーディオを別々に見直し {#review-analog-and-digital-audio-separately}

ACODECアナログ出力は、スピーカーを駆動するアンプが必要です。 録音は、PDMマイクロフォン、外部I2S/PDM ADCs、または別々のコーデックを使用できます。 アナログ ACODEC/CVBS トレースは12milを越え、連続的な地上層を参照し、DDRの転換の誘導器およびRFを避けるべきです。 電源ケーブルは、SOC付近のCVBS 75Ωを置き、AVコネクタ付近のフィルタリングを行います。左右の音声を別々にガードします。 デジタルオーディオクロックは、ソース側22Ωと複数のデバイス用のダイアシチェーントポロジーを使用します。 PDMグループ内の両方のクロックは、ピンが許可したときにブランチングを削減することができます。 個別にテストチャンネルをテストし、表示とワイヤレスアクティビティでノイズを測定します。

## 参照パラメータ {#reference-parameters}

| アイテム | ソース値 |
| --- | --- |
| HDMI_REXT | 1kΩ ±1% |
| HDMIの差動のインピーダンス | 100Ω ±10% |
| HDMIの長さ | <5インチ |
| CVBS終了 | 75Ω |


## ソースイラストと場所 {#source-illustrations-and-locations}

対応する英語の原本は供給されません。 中国語PDFは、以下の4つの言語で、チップと物理的なページごとにラベルを付けて使用しています。 RK3528の画像はRK3528Aイメージとして提示されていません。

[![RK3528・RK3528/RK3528Aディスプレイとオーディオ:HDMI、CVBS、TSI、アナログレイアウト・PDF 63](/assets/localized/figures/en/ea744a874a77adaef97d.webp)](/assets/localized/figures/en/ea744a874a77adaef97d.webp)

RK3528・CN・PDF 63

[![RK3528・RK3528/RK3528Aディスプレイとオーディオ:HDMI、CVBS、TSI、アナログレイアウト・PDF 74](/assets/localized/figures/en/642c89dec802a4bf63aa.webp)](/assets/localized/figures/en/642c89dec802a4bf63aa.webp)

RK3528・CN・PDF 74

[![RK3528・RK3528/RK3528Aディスプレイとオーディオ:HDMI、CVBS、TSI、アナログレイアウト・PDF 64](/assets/localized/figures/en/f14a3918ea7479803179.webp)](/assets/localized/figures/en/f14a3918ea7479803179.webp)

RK3528・CN・PDF 64

[![RK3528・RK3528/RK3528Aディスプレイとオーディオ:HDMI、CVBS、TSI、アナログレイアウト・PDF 66](/assets/localized/figures/en/3873584783ab0d401369.webp)](/assets/localized/figures/en/3873584783ab0d401369.webp)

RK3528・CN・PDF 66

[![RK3528A・RK3528/RK3528Aディスプレイとオーディオ:HDMI、CVBS、TSI、アナログレイアウト・PDF 63](/assets/rk3528-hardware-series/rk3528a-p63.webp)](/assets/rk3528-hardware-series/rk3528a-p63.webp)

RK3528A・CN・PDF 63

[![RK3528A・RK3528/RK3528Aディスプレイとオーディオ:HDMI、CVBS、TSI、アナログレイアウト・PDF 74](/assets/localized/figures/en/3ca15da5ba147a83f1fa.webp)](/assets/localized/figures/en/3ca15da5ba147a83f1fa.webp)

RK3528A・CN・PDF 74

[![RK3528A・RK3528/RK3528Aディスプレイとオーディオ:HDMI、CVBS、TSI、アナログレイアウト・PDF 64](/assets/localized/figures/en/af2f8fb98a570a78a421.webp)](/assets/localized/figures/en/af2f8fb98a570a78a421.webp)

RK3528A・CN・PDF 64

[![RK3528A・RK3528/RK3528Aディスプレイとオーディオ:HDMI、CVBS、TSI、アナログレイアウト・PDF 66](/assets/localized/figures/en/dd25e13cad974628b09f.webp)](/assets/localized/figures/en/dd25e13cad974628b09f.webp)

RK3528A・CN・PDF 66

## 開発・文書化 {#development-and-documentation}

独自のドキュメントからArmSoM製品を選択します。このシリーズは、ArmSoMがRK3528 / RK3528Aボードを提供すると主張していません。 既存のArmSoMボードのインターフェースとソフトウェア経験により、ワークフローを通知できますが、これらの電圧、ピン、PCBルールは変更できません。

- [ArmSoM](https://www.armsom.org/)・[ArmSoM Docs](https://docs.armsom.org/)
- [RK3528/RK3528A ハードウェア設計:9つの工学トピック](/ja/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528 / RK3528A USBとPCIe:共有PHYとチャンネルレビュー](/ja/articles/rk3528-rk3528a-usb-pcie-design/)
- [RK3528/RK3528A ネットワーキングと制御: RGMII、PHY、UART、I2C、PWM](/ja/articles/rk3528-rk3528a-ethernet-control-interfaces/)
