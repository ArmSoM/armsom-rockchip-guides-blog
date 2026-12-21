---
title: RK3588Sのイーサネット ハードウェア:GMAC、PHYおよびクロック方向
description: RK3588Sのイーサネット ハードウェア:GMAC、PHYおよびクロック方向。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588Sのイーサネット ハードウェア:GMAC、PHYおよびクロック方向。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-gmac-hardware-design
slug: rk3588s-gmac-hardware-design
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- CM7s
- Sige7s
tags:
- RK3588S
- ハードウェア設計
- CM7s
- スカイプ7s
image: /assets/localized/figures/en/fa2416e5c1bf8ddcd498.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588Sのイーサネット ハードウェア:GMAC、PHYおよびクロック方向

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.3.10;3.4§.17

## VCCIO5の電圧点検が付いている1つのGMAC1、 {#one-gmac1-with-vccio5-voltage-checks}

RK3588S 露出する 1 GMAC1 外部RGMII/RMII PHY用 VCCIO5 W26 セレクト 1.8V/3.3V ;固定を保って下さい 1.8V W25の補助供給。 分離される ETH0 ソースのワーディングは、2番目のコントローラーを示すものではありません。 マッチする 50MHz MAC と PHY の RMII 入力/出力モードを 2 つのドライバーを避けるため。

## 遅延および終了を別々に検証 {#validate-delay-and-termination-separately}

SoCでTX上で0Ωをリザーブし、PHYと1.5〜1.8kΩ MDIOプルアップでRXで22Ω使用。 PHY内部遅延、PCB遅延、BSP構成を一緒に確認して、二重補償を回避します。 速度をテストして下さい、方向性方向の交通を支えましたり、間違いおよび回復をリセットして下さい。 RGMIIはねじれ止めの港ではなく、RJ45に直接接続できません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| RGMII インピーダンス | 50Ω±10% 単体 |
| TX/RXグループを時計に | <120mil> |
| トレイトの長さ | <5インチ |
| MDIOの引き込み | 1.5–1.8kΩ |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588Sのイーサネット ハードウェア:GMAC、PHYおよびクロック方向・ 2-139](/assets/localized/figures/en/fa2416e5c1bf8ddcd498.webp)](/assets/localized/figures/en/fa2416e5c1bf8ddcd498.webp)

中国語オリジナル・PDF 133・2-139

[![RK3588Sのイーサネット ハードウェア:GMAC、PHYおよびクロック方向・ 2-140](/assets/localized/figures/en/7dc3ee07d8e3751d65b6.webp)](/assets/localized/figures/en/7dc3ee07d8e3751d65b6.webp)

中国語オリジナル・PDF 135・2-140

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S オーディオハードウェア:I2S、PDM、マイク配列](/ja/articles/rk3588s-audio-hardware-design/)
- [RK3588S GPIOとSARADC:ドメインとボタン入力](/ja/articles/rk3588s-gpio-saradc-hardware/)
