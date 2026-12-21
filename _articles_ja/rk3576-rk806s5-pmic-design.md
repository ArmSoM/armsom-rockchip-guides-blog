---
title: 'RK3576およびRK806S-5: PMICの選択、制御ピンおよびフィードバック'
description: 同じパッケージは、同じ起動動作を保証するものではありません。 RK806S-5はRK3576の固定シーケンスを備えており、RK806-2では単純に交換できません。 外部コンポーネントを見直して、正確な部品、OTP 構成、参照回路を確認します。
excerpt: 同じパッケージは、同じ起動動作を保証するものではありません。 RK806S-5はRK3576の固定シーケンスを備えており、RK806-2では単純に交換できません。 外部コンポーネントを見直して、正確な部品、OTP 構成、参照回路を確認します。
translation_key: rk3576-rk806s5-pmic-design
slug: rk3576-rk806s5-pmic-design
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
image: /assets/rk3576-hardware-series/rk3576-en-p72.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# RK3576およびRK806S-5: PMICの選択、制御ピンおよびフィードバック

同じパッケージは、同じ起動動作を保証するものではありません。 RK806S-5はRK3576の固定シーケンスを備えており、RK806-2では単純に交換できません。 外部コンポーネントを見直して、正確な部品、OTP 構成、参照回路を確認します。

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.2.3–2.2.4

## コミュニケーションおよび入力柵 {#communication-and-input-rails}

参照は、起動時にVCCAに接続されたCSでI2Cを使用します。 VCCA(Pin21)は、Vmax-0.3Vの上で、または他の入力の前にまたは上昇しなければなりません。 PLDO6は通信IOを供給し、APドメインに一致しなければなりません。 2.7-5.5VのPMIC入力範囲は起動条件を取り替えません:VDC記述はまた3.0Vの上のVCCA/VCC1/VCC2を必要とします。

## パワーコントロールとリセットが一体化 {#power-control-and-reset-belong-together}

VDCのしきい値は0.8Vです;設計勧告は1Vの上であり、VCCAより高くありません。 保持すると、通常のシャットダウンが防止されます。 ソースRCの自動起動回路を検証します。 PWRONには、起動時に20msにデフォルトで、強制シャットダウンの場合は6s、6/8/10/12sまで設定可能。 EXT_ENが上昇した後、VCCA/VCC1/VCC2は100msの3Vを超過しなければなりません。 保存して下さい 総容量≤0.3μFを保って下さい。

## フィードバックと未解決のソースの不備 {#feedback-and-an-unresolved-source-discrepancy}

FB 対 VOUT 選択は特定の BUCK および OTP に依存します。全てのチャネルを均一に再接続しないでください。 外部ディバイダーの例はVout=(R1/R2+1)×0.5Vで、10kΩから1MΩまでの抵抗器があります。 図2-49は、プロスが0.24μHと述べている間、BUCK1–4のための0.22μHを示しています。 どちらもここに保持されます。現在の参照 BOM、PMIC 仕様、ベンダーの確認を使用して選択を解決します。 COTのフィードバックは、ジョイントレイアウトとリップルレビューが必要です。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | 価値または純 | レビューノート |
| --- | --- | --- |
| 入力/パッケージ | 2.7–5.5V; QFN68 7×7mm | 破片の指定、板入力無し |
| BUCKの評価 | 1:6.5A; 2–4:5A; 5–10:3A | 設計負荷を持続させない最大定格 |
| デフォルトインターフェイス | I2C/CS→VCCA(イチオ) | OTP、AP レベル、スタートアップ構成の一致 |

## 参照回路および図 {#reference-circuits-and-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576の設計ガイドの参照・-49](/assets/rk3576-hardware-series/rk3576-en-p72.webp)](/assets/rk3576-hardware-series/rk3576-en-p72.webp)

英語オリジナル・PDF 72・2-49

[![RK3576の設計ガイドの参照・2-50](/assets/rk3576-hardware-series/rk3576-en-p73.webp)](/assets/rk3576-hardware-series/rk3576-en-p73.webp)

オリジナル・PDF 73・2-50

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
- [RK3576 電源シーケンスとスタンバイ: リセット、保持レールおよびウェイク パス](/ja/articles/rk3576-power-sequencing-standby/)
- [RK3576 DDR 回路と電源: LPDDR4、LPDDR4X、および LPDDR5](/ja/articles/rk3576-ddr-circuit-power/)
- [RK3576 DDR PCB 配線: インピーダンス、長さ、リターン パス、および PDN](/ja/articles/rk3576-ddr-pcb-routing/)
- [RK3576 USB および Type-C ハードウェア補足: 多重化、回復、保護](/ja/articles/168-rockchip-rk3576-usb/)
