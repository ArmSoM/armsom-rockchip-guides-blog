---
title: RK3576 DDR PCBのrouting:インピーダンス、長さ、リターン パスおよびPDN
description: 検証済みのPCBテンプレートから始めて、DDRファームウェアと一致させます。 一致の長さは1つの条件だけです:参照の平面、リターン・パスによって、インピーダンス、クロストークおよび力インピーダンスは共同証拠金を定める。 以下は§3.5.3です。
excerpt: 検証済みのPCBテンプレートから始めて、DDRファームウェアと一致させます。 一致の長さは1つの条件だけです:参照の平面、リターン・パスによって、インピーダンス、クロストークおよび力インピーダンスは共同証拠金を定める。 以下は§3.5.3です。
translation_key: rk3576-ddr-pcb-routing
slug: rk3576-ddr-pcb-routing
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
image: /assets/rk3576-hardware-series/rk3576-en-p228.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# RK3576 DDR PCBのrouting:インピーダンス、長さ、リターン パスおよびPDN

検証済みのPCBテンプレートから始めて、DDRファームウェアと一致させます。 一致の長さは1つの条件だけです:参照の平面、リターン・パスによって、インピーダンス、クロストークおよび力インピーダンスは共同証拠金を定める。 以下は§3.5.3です。

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf**・§3.5.3;表3-18/3-19

## 連続リターンパスを最初に確立して下さい {#establish-continuous-return-paths-first}

SoC や DRAM の下のテンプレート GND を経由して削除しないでください。 シグナル・ビア・センターの25mil以内に、参照面を繋ぐことで少なくとも1つのGNDを提供します。 干渉信号と地面をクラスタリングではなく介入する。 少なくとも1つの連続GND平面を保ち、その端から少なくとも12milを追跡します。 余分serpentineの長さは割れたリターン道を修理しません。

## 一緒に長さ、間隔およびビアを考慮して下さい {#consider-length-spacing-and-vias-together}

W は、固定のミル値ではなく、実際のトレース幅を意味します。 蛇口内部の間隔はS≥3Wであるべきで、パッドによって少なくとも8milに跡を保って下さい。 マッチングの伝搬遅延で含め、差異的な不トラペアの不一致≤5milを保持します。 ステッチDQS/CLK/WCLKの間隔の地上の監視≤400mil。 製造と非機能パッド除去を同意します。

## PDN ターゲットおよび受諾 {#pdn-targets-and-acceptance}

LPDDR4X VDD2/VDDQおよびLPDDR5 VDD2Hの100kHz–1MHz、1–30MHzおよび30-100MHzの横断インピーダンスの限界のため、0.03/0.04Ωです。 LPDDR5 VDD2Lは0.07/0.07/0.08Ωを使用します。 参照のdecouplingを保ち、実際のコンデンサー モデルを確かめて下さい。 中国語導入版は「4266bps」と英語で「4266Mbps」と書かれています。このユニットの不透明度は記録され、保証された製品レートに変換されていません。 シミュレーション、実際のDDRファームウェア、コールドスタート、ロード安定性で検証します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | 価値または純 | レビューノート |
| --- | --- | --- |
| DQ/DM シングルエンド | LPDDR5:40Ω±10%; LPDDR4/4X:45Ω±10% | 実際の積み重ねのための幅を計算して下さい |
| CA/制御 | 50Ω±10% | 差分ペア 90Ω±10% |
| バイト内ミスマッチ | ≤90mil | DQ/DM の相対 DQS/WCLK |
| アドレス/制御ミスマッチ | ≤90mil | CLK への相対的な |
| 時計にストロボ | DQS/WCLK ↔ CLK ≤230mil | 遅延による含める |
| トレイトの間隔 | ≥2W;DQ↔DQS/WCLK、CLK:好まれる≥3W | 重要なグループ:2Wの最低、好まれる3W |

## 参照回路および図 {#reference-circuits-and-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576の設計ガイドの参照・3-112/3113](/assets/rk3576-hardware-series/rk3576-en-p228.webp)](/assets/rk3576-hardware-series/rk3576-en-p228.webp)

オリジナル・PDF 228・3112・3113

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
- [RK3576 電源シーケンスとスタンバイ: リセット、保持レールおよびウェイク パス](/ja/articles/rk3576-power-sequencing-standby/)
- [RK3576 DDR 回路と電源: LPDDR4、LPDDR4X、および LPDDR5](/ja/articles/rk3576-ddr-circuit-power/)
- [RK3576 USB および Type-C ハードウェア補足: 多重化、回復、保護](/ja/articles/168-rockchip-rk3576-usb/)
