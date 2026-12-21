---
title: RK3576のイーサネット ハードウェア:RGMIIの遅れ、PHYの時計および保護
description: RK3576のイーサネット ハードウェア:RGMIIの遅れ、PHYの時計および保護。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
excerpt: RK3576のイーサネット ハードウェア:RGMIIの遅れ、PHYの時計および保護。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
translation_key: rk3576-gmac-hardware-design
slug: rk3576-gmac-hardware-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p149.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576のイーサネット ハードウェア:RGMIIの遅れ、PHYの時計および保護

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.10

## MACは外部のPHYを必要とします {#the-mac-requires-an-external-phy}

RGMII 10/100/1000Mbps または RMII 10/100Mbps PHYs に接続します。 GMAC0 M0/M1はVCCIO5/VCCIO4を使用します;GMAC1 M0/M1はVCCIO4/VCCIO3を使用します。 インターフェイスごとの1つの完全なmuxのグループを選んで下さい。 ガイドは、実際のPHYがそれをサポートする信号品質のために1.8Vを好む、。

## 時計の方向および遅れを一度置きて下さい {#set-clock-direction-and-delay-once}

RMII 50MHzは、MACまたはPHYから来ているかもしれません。スキーマチックにマッチします。どちらもドライブしないでください。 RGMII リファレンスは、MAC と RX タイミングを PHY に割り当てます。RTL8211F/FI は 2ns RXCLK 遅延を有効にします。 PHY を変更した後、内部遅延やデバイスツリーを再度チェックして、二重遅延を回避します。 SoCでTX 0Ωをリザーブし、PSHとMDIOプルアップ1.5〜1.8kΩでRX 22Ωを使用してください。

## コネクタ・サイドのデザインも重要 {#connector-side-design-also-matters}

ガイドは、RTL8211F / FIのリセット用に3.3Vを近接100nFで指定します。 1.8V RGMIIからリセット電圧を差し込みません。 トランスセンターのPHYベンダーをフォローして、ラッチオリエンテーション用のRJ45ピンマッピングを検証します。 速度、同時ポート、長いケーブル、再起動、ウェイクをテストし、リンクLEDを見るのではなくパケットエラーをカウントします。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| RMII リファレンス | 50MHz |
| PHY結晶例 | 25MHz、±20ppm |
| MDIOの引き込み | 1.5–1.8kΩ |
| RXシリーズ | PHYの22Ω |
| RTL8211F/FI RX遅延例 | 2ns |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576のイーサネット ハードウェア:RGMIIの遅れ、PHYの時計および保護2-144](/assets/rk3576-hardware-series-2/rk3576-en-p149.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p149.webp)

オリジナル・PDF 149・2-144

[![RK3576のイーサネット ハードウェア:RGMIIの遅れ、PHYの時計および保護 · 2-149](/assets/rk3576-hardware-series-2/rk3576-en-p151.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p151.webp)

オリジナル・PDF 151・2-149

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 オーディオ ハードウェア: SAI、PDM、ASRC およびマイク レイアウト](/ja/articles/rk3576-audio-hardware-design/)
- [RK3576 GPIO および SARADC: 電圧ドメイン、バックパワーおよびキー センシング](/ja/articles/rk3576-gpio-saradc-hardware/)
