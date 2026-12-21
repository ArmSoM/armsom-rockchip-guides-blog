---
title: A733時計と回復:26MHz、GPIOドメインとFEL
description: A733クロックと回復:26MHz、GPIOドメインとFEL — ソースベースの回路の制約、パラメータ、検証。
excerpt: A733時計と回復:26MHz、GPIOドメインとFEL
translation_key: a733-clock-gpio-recovery-design
slug: a733-clock-gpio-recovery-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products: []
tags:
- A733
- ハードウェア設計
- オールウィンター
image: /assets/localized/figures/en/d44620a8e2216917667f.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# A733時計と回復:26MHz、GPIOドメインとFEL

プラットフォーム参照用のソースコードベースのハードウェア設計トピックです。対応するArmSoMボードは確認できません。 パラメータは、ArmSoM測定ではなく、ソース参照です。 シリコンリビジョン、PCB、SDK/BSP、カーネル、ファームウェア、周辺仕様を実装前にチェックします。

A733 ソースは V0.9 ドラフトです。パラメーターとソフトウェアのサポートは変更される場合があります。 最終生産の約束ではありません。

**設計草案V0.9 §2.3、§2.10–2.11;PDF 45-54、80–83**

## H618 24MHz回路を再利用しないでください {#do-not-reuse-the-h618-24mhz-circuit}

このA733のドラフトは26MHzだけを仕様します。 AB37のfanoutは水晶頻度を等しく、調節しません:UFSのための≤10ppm、そうでなければ≤20ppm。 REFCLK-OUT では、WREQIN を 1kΩ で VCC-PC に引きます。それ以外の場合は WREQIN を接地し、REFCLK-OUT を開いたままにします。 水晶CLおよびPCBの麻薬からXOUTの抵抗を保ち、コンデンサーを選びて下さい。 地上CK-SEL0; CK-SEL1をVCC-RTCに470kΩで引っ張って下さい。 開放ドレイン32KFOUTは、周辺機器対応のプルアップが必要です。 精密なウェイクタイミングは外的な32.768kHzの水晶、参照の≤20ppmおよび安定した操作を-20から70°Cに使用します。

## ブートおよびダバッギングピン {#boot-and-debugging-pins}

高いJTAG-SELはソフトウェアPF/PBの選択、低い力PBを割り当てます。 長蛇なしでテストを開いたままにします。 低FELリクエストの点滅; FEL/GPADCキーで1nFを保持します。 AP-RESET/AP-NMIは、VCC-RTCに引き込まれたオープンドレインNMIで1nFを保持するそれぞれ1nFを保持します。 CPUX JTAG または UART を保ちましょう。PF デバッグ、PB UART0 ジャンパーのリザーブ、CPUS PL/PM テストポイントをスタンバイの問題に露出します。 UBOOT/FEL またはボリュームプラスパワー回復を保存します。 LRADCは、0.2Vキーの間隔と1%の分岐器を備えた0-1.286Vです。 GPADCは12ビット解像度、10ビット精度、0-AVCC範囲を別々に指定します。

## GPIOドメインとブートの副作用 {#gpio-domains-and-boot-side-effects}

PL/PM は CPUS ドメイン、参照 PL=3.3V および PM=1.8V の常時です。 ウェイク割込みとプルアップは、正しい動力を与えられたドメインに留まなければなりません。 PL0/1は、PMIC、充電器、タイプC制御バスで、内部4.7kΩと外部2.2kΩのプルアップを参照して、任意の周辺バスではありません。 PC/PF は、起動時にストレージプローブを放ち、アンプ、LED、センサーを直接制御してはならない。 プルアップはIOドメインをフォローします。 供給変更には、マッチングソフトウェアの電圧設定が必要です。これにより、バックフィードとスタンバイリー漏れを回避できます。


## 参照図 {#reference-figures}

これらは、元の中国図ラベルを保持するページキャプチャです。 マッチング英語のエディションが見つかりませんでした。中国語のオリジナルを4言語で使用しています。 テキストパラメータと手順はコピー可能であり、サポートチェックをキャプチャします。 ページの数字は、物理的なPDFページです。

[![A733時計と回復:26MHz、GPIOドメインとFEL・A733設計・PDF 49](/assets/localized/figures/en/d44620a8e2216917667f.webp)](/assets/localized/figures/en/d44620a8e2216917667f.webp)

[![A733時計と回復:26MHz、GPIOドメインとFEL・A733設計・PDF 50](/assets/localized/figures/en/43a2de481fc0118ced32.webp)](/assets/localized/figures/en/43a2de481fc0118ced32.webp)

[![A733時計と回復:26MHz、GPIOドメインとFEL・A733-design・PDF 81](/assets/localized/figures/en/458f289b012f20839093.webp)](/assets/localized/figures/en/458f289b012f20839093.webp)

## ArmSoMプラットフォームの選択 {#choosing-an-armsom-platform}

ArmSoM プロジェクトでは、公式製品やドキュメントからプラットフォームを選択し、プロセッサ、インターフェイス、ソフトウェアのサポートを新たに確認します。 A733/H618回路は、別のSoCに仮定して転送されません。

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## シリーズ読書 {#series-reading}

- [A733 パワーシステム: AXP318W、シーケンシングと充電パス](/ja/articles/a733-power-sequence-pmic-design/)
- [A733メモリ設計:LPDDR4/4X/5、eMMCおよびUFS](/ja/articles/a733-ddr-emmc-ufs-design/)
- [A733 ディスプレイとカメラ: 多重化、電源、入力橋](/ja/articles/a733-display-camera-interface-design/)
- [A733周辺機器:USB、PCIe、Wi-Fi、イーサネット、オーディオ](/ja/articles/a733-usb-pcie-network-audio-design/)
- [A733 信頼性:ESD、EMI、サージ、熱的レビュー](/ja/articles/a733-esd-emi-thermal-review/)
- [A733・シリーズ指数](/ja/articles/a733-hardware-design-series/)
