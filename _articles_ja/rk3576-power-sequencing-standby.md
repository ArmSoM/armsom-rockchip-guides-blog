---
title: 'RK3576 の電力シーケンシングおよびスタンバイ: リセット、保持された柵およびウェイク・パス'
description: 「低電圧第一」は、個々のPHY要件を置き換えることができません。 各レールの依存関係をマップし、コールドスタート、シャットダウン、各スタンバイ/スリープ設定を別々に見直します。
excerpt: 「低電圧第一」は、個々のPHY要件を置き換えることができません。 各レールの依存関係をマップし、コールドスタート、シャットダウン、各スタンバイ/スリープ設定を別々に見直します。
translation_key: rk3576-power-sequencing-standby
slug: rk3576-power-sequencing-standby
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- ハードウェア設計
- CM5
- Sige5
image: /assets/rk3576-hardware-series/rk3576-en-p78.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# RK3576 の電力シーケンシングおよびスタンバイ: リセット、保持された柵およびウェイク・パス

「低電圧第一」は、個々のPHY要件を置き換えることができません。 各レールの依存関係をマップし、コールドスタート、シャットダウン、各スタンバイ/スリープ設定を別々に見直します。

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.2.1; §2.2.4

## 配列例外とリセットリリース {#sequence-exceptions-and-reset-release}

DDRPHYはDVDD→CKE_VDDQ→VDDQ/CK_VDDQに続いて下さい;USB2は0.75→1.8→3.3V、UFSおよびUSB3/DP 0.85→1.8Vに続きます。 MIPIDCPHYには、特殊な低電圧→1.8→1.2Vシーケンスが搭載されています。数値的な昇順ではありません。 最後のレールが安定した後、RESET_Lを少なくとも1msでリリースします。 ガイドは、外部デバイス要件に応じて、実用的な5-200ms遅延を提案します。

## 保持された柵は波の源によって決まります {#retained-rails-depend-on-the-wake-source}

最小スタンバイは、DDRPHY_CKE_VDDQ、PMU_LOGIC_DVDD0V75、PMUIO0_VCC1V8、PMUIO1_VCC、主にPMUIO割込み式ウェイクを使用しています。 USB HID の心配はまた発振器および USB2 PHY の供給を要求します。 VCCIO0-7 を介した中断は対応する IO、LOGIC および LOGIC_MEM を必要とします。 レールリストは、全ての製品に最低限のレールリストを適用できません。

## GPIO保持とシャットダウンテスト {#gpio-retention-and-shutdown-tests}

Wi-Fi の例では、まず WIFI_REG_ON_H/BT_REG_ON_H を駆動し、周辺電力とIOを保持しながら、関連する主要なロジック/振動子の供給を除去する前に GPIO 保持を有効にします。 任意のBSPが実装されていることを証明しません。 シャッター前に RESET_L をアサートします。 GPIO3.3V–PMUIO0_1.8VおよびUSB3.3V–USB1.8Vの相違はガイドの2Vの限界内のあります。 電源残っている周辺機器から、電源を切る

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | 価値または純 | レビューノート |
| --- | --- | --- |
| リセットする最終レール | ≥1ms | 実用的な参照5-200ms |
| ファーストシャットダウンステップ | RESET_L = 低い | ドメインルールごとにレールを外します |
| PMICシーケンス | RK806S-5 | 固定構成;RK806-2無し |

## 参照回路および図 {#reference-circuits-and-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576の設計ガイドの参照・ 2-54](/assets/rk3576-hardware-series/rk3576-en-p78.webp)](/assets/rk3576-hardware-series/rk3576-en-p78.webp)

オリジナル・PDF 78・2-54

[![RK3576の設計ガイドの参照・2-26/2-27](/assets/rk3576-hardware-series/rk3576-en-p58.webp)](/assets/rk3576-hardware-series/rk3576-en-p58.webp)

オリジナル・PDF 58・2-26・2-27

## ArmSoM製品開発パス {#armsom-products-and-development-path}

CM5は、カスタムキャリアに統合コンピューティングをもたらします。 Sige5は、初期のLinuxと周辺評価をサポートしています。 SoCインターフェース機能では製品が露出するわけではありません。 購入やレイアウト前にコネクタ、ボードリビジョン、システムイメージをチェックします。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## シリーズ読書注文 {#series-reading-order}

- [RK3576 ハードウェア設計シリーズ:最小システムから DDR および USB](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 最小システム: 回路図のレビューから再現可能な最初のブートまで](/ja/articles/rk3576-hardware-bringup/)
- [RK3576時計設計:24MHzクリスタル、32kHzスタンバイと周辺クロック](/ja/articles/rk3576-clock-circuit-design/)
- [RK3576 リセット設計: NPOR、RK806S-5、ウォッチドッグおよびサーマルシャットダウン](/ja/articles/rk3576-reset-watchdog-design/)
- [RK3576 ブートおよびデバッグの設計: ストラップ、Maskrom、UART および JTAG](/ja/articles/rk3576-boot-debug-design/)
- [RK3576 レールとデカップリング: CPU、GPU、NPU、および LOGIC の供給計画](/ja/articles/rk3576-power-domain-design/)
- [RK3576およびRK806S-5: PMICの選択、制御ピンおよびフィードバック](/ja/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 DDR 回路と電源: LPDDR4、LPDDR4X、および LPDDR5](/ja/articles/rk3576-ddr-circuit-power/)
- [RK3576 DDR PCB 配線: インピーダンス、長さ、リターン パス、および PDN](/ja/articles/rk3576-ddr-pcb-routing/)
- [RK3576 USB および Type-C ハードウェア補足: 多重化、回復、保護](/ja/articles/168-rockchip-rk3576-usb/)
