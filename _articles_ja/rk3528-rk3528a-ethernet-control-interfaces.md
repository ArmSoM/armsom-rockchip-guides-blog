---
title: 'RK3528/RK3528A のネットワーキングおよび制御: RGMII、PHY、UART、I2CおよびPWM'
description: 'RK3528/RK3528A のネットワーキングおよび制御: RGMII、PHY、UART、I2CおよびPWM。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。'
excerpt: 'RK3528/RK3528A のネットワーキングおよび制御: RGMII、PHY、UART、I2CおよびPWM。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。'
translation_key: rk3528-rk3528a-ethernet-control-interfaces
slug: rk3528-rk3528a-ethernet-control-interfaces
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
image: /assets/rk3528-hardware-series/rk3528-p76.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3528/RK3528A のネットワーキングおよび制御: RGMII、PHY、UART、I2CおよびPWM

このエンジニアリングトピックは、中国RK3528 V1.0(2023-05-25)とRK3528A V1.0(2023-07-12)のハードウェアガイドに基づいています。 PDFの逐次翻訳ではありません。 議論された章は、ドロップインチップの互換性を確立しない密接に整列されます。 オフィシャル[Sige1ボードのドキュメンテーション](https://docs.armsom.org/armsom-sige1)は、ArmSoM [Sige1](https://www.armsom.org/sige1)でRK3528を識別し、関連するアプリケーションを評価する製品を提供します。 これは、RK3528AボードとしてSige1を識別したり、チップの交換性を確立しません。 SoC 参照回路は Sige1 の回路図ではありません。 実際の製品にピン、パッケージ、BSP/SDK、カーネル、ボードリビジョンを確認します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**§2.3.8–2.3.13; PDF 75–87、147–148**

## 統合高速イーサネットと外部PHYは別々のパスです {#integrated-fast-ethernet-and-external-phys-are-separate-paths}

ガイドは、GMAC、1つのEMACおよび統合されたFEPHYをリストします。 FEPHY は MDI を磁気および RJ45 に接続します; REXT は 6.04kΩ、1% の破片の近くで、予約された 0Ω の差動シリーズの位置が保持されます。 GMACはVCCIO3の10/100/1000Mbps RGMIIか10/100Mbps RMIIを支えます。 外部の PHY の場合、IO 電圧、リセット、ストラップ、トランスセンターがタップするかどうかを検証します。 RJ45タブアップ/タブダウンの変更ピンの注文: シンボルとフットプリントを一緒に検査します。

## 時計方向と遅延をペアとして設定 {#configure-clock-direction-and-delay-as-a-pair}

リファレンスは、MACとRXCLK-to-dataの遅延をPHYに割り当てます。RK631は、例で2ns RXの遅延を可能にします。 PHYを交換する際には、両端に同じ遅延を差し込みます。 RMIIは、50MHz入力/出力のアレンジを提供しています。 50MHzバスリファレンスで動作クロックを動作させるPHYの25MHzを混同しないでください。 MDIOは外部1.5〜1.8kΩのプルアップをIO供給に要求し、PHYリセットで100nFを追加します。 RGMII PCB の参照は 50Ω±10%、TX および RX のデータです <120mil 内の自身の時計に一致しました、長さ <6in。

## IOドメインとmuxグループによる制御バスの割り当て {#allocate-control-buses-by-io-domain-and-mux-group}

8つのUARTs、8 I2Csの2つの汎用SPIおよび8までのPWMは同時ピンの可用性を保証するものではありません。 UART TX/RXは1つのMxグループを使用する必要があります。 UART7テーブルは、M1/M2を1列にリストしますが、電圧ドメインの列でM0/M1が、実装前のPinOutに対して解決します。 SPI0はVCCIO4およびSPI1にVCCIO0に属します。 I2Cは、バスキャパシタンスに対してチェックされた参考2.2kΩ外付けプルアップで400Kbit/sまで対応しています。 PWM3/PWM7はIRを受け入れます;ガイドのデフォルトは38kHzです。 アンテナから受信機を離れた保ち、LEDライトを指示し、出力電圧に一致させます。

## 参照パラメータ {#reference-parameters}

| アイテム | ソース値 |
| --- | --- |
| 統合型PHY REXT | 6.04kΩ ±1% |
| MDIOの引き込み | 1.5–1.8kΩ |
| I2C率参照 | ≤400Kbit/s |
| I2C プルアップリファレンス | 2.2kΩ |

## 制御インターフェイスのmuxおよび供給テーブル {#control-interface-mux-and-supply-tables}

表2-24、第2-25、2-27、2-29および第2-31のPDFページ82-86。 すべてのインターフェイス行が保持されます。アスタリスクはUART7ソースの競合をマークします。 識別子は、印刷されたPMUIO0のHDMI_TX_I2Cを含む変更されません。

### UART {#uart}

| インターフェース | Mux グループ: 供給ドメイン |
| --- | --- |
| UART0 | M0: VCCIO0; M1: VCCIO1 |
| UART1 | M0: VCCIO4; M1: VCCIO4 |
| UART2 | M0: VCCIO3; M1: VCCIO0 |
| UART3 | M0: VCCIO4; M1: VCCIO4 |
| UART4 | VCCIO2 |
| UART5 | M0: VCCIO0; M1: VCCIO1 |
| UART6 | M0: VCCIO3; M1: VCCIO3 |
| UART7 | M1/M2 ↔ M0: VCCIO3; M1: VCCIO0 * |

### UART RTSN/CTSN(ユーアール・ RTSN) {#uart-rtsn--ctsn}

| インターフェース | Mux グループ: 供給ドメイン |
| --- | --- |
| UART0_RTSN / UART0_CTSN | -- |
| UART1_RTSN / UART1_CTSN | VCCIO4 |
| UART2_RTSN / UART2_CTSN | M0: VCCIO3; M1: VCCIO0 |
| UART3_RTSN / UART3_CTSN | VCCIO4 |
| UART4_RTSN / UART4_CTSN | VCCIO2 |
| UART5_RTSN / UART5_CTSN | M0: VCCIO0; M1: VCCIO1 |
| UART6_RTSN / UART6_CTSN | VCCIO3 |
| UART7_RTSN / UART7_CTSN | M0: VCCIO3; M1: VCCIO0 |

### SPI {#spi}

| インターフェース | Mux グループ: 供給ドメイン |
| --- | --- |
| SPI0 | VCCIO4 |
| SPI1 | VCCIO0 |

### I2C {#i2c}

| インターフェース | Mux グループ: 供給ドメイン |
| --- | --- |
| I2C0 | M0: VCCIO4; M1: VCCIO4 |
| I2C1 | M0: VCCIO4; M1: VCCIO4 |
| I2C2 | M1: VCCIO0 |
| I2C3 | M0: VCCIO0; M1: VCCIO3 |
| I2C4 | VCCIO2 |
| I2C5 | M0: VCCIO0; M1: VCCIO1 |
| I2C6 | M0: VCCIO3; M1: VCCIO1 |
| I2C7 | VCCIO2 |
| HDMI_TX_I2C | PMUIO0 |

### PWM {#pwm}

| インターフェース | Mux グループ: 供給ドメイン |
| --- | --- |
| PWM0 | M0: VCCIO4; M1: VCCIO0 |
| PWM1 | M0: VCCIO4; M1: VCCIO0 |
| PWM2 | M0: VCCIO4; M1: VCCIO0 |
| PWM3 | M0: VCCIO4; M1: VCCIO2 |
| PWM4 | M0: VCCIO4; M1: VCCIO0 |
| PWM5 | M0: VCCIO4; M1: VCCIO3 |
| PWM6 | M0: VCCIO4; M1: VCCIO0; M2: VCCIO3 |
| PWM7 | M0: VCCIO4; M1: VCCIO0 |


## ソースイラストと場所 {#source-illustrations-and-locations}

対応する英語の原本は供給されません。 中国語PDFは、以下の4つの言語で、チップと物理的なページごとにラベルを付けて使用しています。 RK3528の画像はRK3528Aイメージとして提示されていません。

[![RK3528・RK3528 / RK3528Aネットワークと制御: RGMII、PHY、UART、I2C、PWM・PDF 76](/assets/rk3528-hardware-series/rk3528-p76.webp)](/assets/rk3528-hardware-series/rk3528-p76.webp)

RK3528・CN・PDF 76

[![RK3528・RK3528 / RK3528Aネットワークと制御: RGMII、PHY、UART、I2C、PWM・PDF 79](/assets/localized/figures/en/10930c7f1953660f2c91.webp)](/assets/localized/figures/en/10930c7f1953660f2c91.webp)

RK3528・CN・PDF 79

[![RK3528・RK3528 / RK3528Aネットワークと制御: RGMII、PHY、UART、I2C、PWM・PDF 78](/assets/localized/figures/en/502a27838b6cd247b31a.webp)](/assets/localized/figures/en/502a27838b6cd247b31a.webp)

RK3528・CN・PDF 78

[![RK3528・RK3528/RK3528A ネットワーキングと制御: RGMII、PHY、UART、I2C、PWM・PDF 80](/assets/localized/figures/en/69a83b93a17d94154872.webp)](/assets/localized/figures/en/69a83b93a17d94154872.webp)

RK3528・CN・PDF 80

[![RK3528A・RK3528 / RK3528Aネットワークと制御: RGMII、PHY、UART、I2C、PWM・PDF 76](/assets/localized/figures/en/dab7714bb304a78cf6a8.webp)](/assets/localized/figures/en/dab7714bb304a78cf6a8.webp)

RK3528A・CN・PDF 76

[![RK3528A・RK3528 / RK3528Aネットワークと制御: RGMII、PHY、UART、I2C、PWM・PDF 79](/assets/localized/figures/en/cd8c51a535f0e61d56a8.webp)](/assets/localized/figures/en/cd8c51a535f0e61d56a8.webp)

RK3528A・CN・PDF 79

[![RK3528A・RK3528 / RK3528Aネットワークと制御: RGMII、PHY、UART、I2C、PWM・PDF 78](/assets/localized/figures/en/02eec563a527afea2ffd.webp)](/assets/localized/figures/en/02eec563a527afea2ffd.webp)

RK3528A・CN・PDF 78

[![RK3528A・RK3528/RK3528A ネットワーキングと制御: RGMII、PHY、UART、I2C、PWM・PDF 80](/assets/localized/figures/en/6e7b8a869639cf489824.webp)](/assets/localized/figures/en/6e7b8a869639cf489824.webp)

RK3528A・CN・PDF 80

## 開発・文書化 {#development-and-documentation}

独自のドキュメントからArmSoM製品を選択します。このシリーズは、ArmSoMがRK3528 / RK3528Aボードを提供すると主張していません。 既存のArmSoMボードのインターフェースとソフトウェア経験により、ワークフローを通知できますが、これらの電圧、ピン、PCBルールは変更できません。

- [ArmSoM](https://www.armsom.org/)・[ArmSoM Docs](https://docs.armsom.org/)
- [RK3528/RK3528A ハードウェア設計:9つの工学トピック](/ja/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528/RK3528A ディスプレイとオーディオ:HDMI、CVBS、TSI、アナログレイアウト](/ja/articles/rk3528-rk3528a-display-audio-design/)
- [RK3528/RK3528A PCBレビュー: スタックアップ、ファンアウト、パスと保護](/ja/articles/rk3528-rk3528a-pcb-stackup-signal-integrity/)
