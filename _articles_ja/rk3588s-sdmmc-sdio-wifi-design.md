---
title: RK3588S SDMMCおよびSDIO Wi-Fi:電圧切換えおよび保護
description: RK3588S SDMMCおよびSDIO Wi-Fi:電圧切換えおよび保護。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588S SDMMCおよびSDIO Wi-Fi:電圧切換えおよび保護。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-sdmmc-sdio-wifi-design
slug: rk3588s-sdmmc-sdio-wifi-design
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
image: /assets/localized/figures/en/067f59a3622b0f70ffab.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S SDMMCおよびSDIO Wi-Fi:電圧切換えおよび保護

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.3.1;3.4§.13–3.4.14;§3.4.19

## IO電圧からの分離されたカード力 {#separate-card-power-from-io-voltage}

SDカードVDDは3.3Vです。 VCCIO2をSD3.0の交渉の後で1.8Vに転換することは1.8Vにカード力を変えるという意味ではありません。 SDMMC/JTAG ブート選択も SDMMC_DET に依存します。 参照は、ソケットの近くでデータ/CMD/CLK、DETおよびデカップリングの100Ωの22Ωを使用して下さい。

## Wi-Fi は、時計と RF のレビューも必要です。 {#wi-fi-also-needs-clock-and-rf-review}

モジュール IO、UART/PCM の方向および 32.768kHz の広さを点検して下さい; アンテナ π の一致を予約して下さい。 モジュールの水晶ローディングを選んで下さい;ガイドはWi-Fiのための10ppm部屋温度の許容を与えます。 SD3.0 保護キャパシタンスは <1pF である必要があります、従ってESD の付加は任意にバスを荷を積む必要はなかったです。 接続、スループット、スリープ/スリープ/スリープ/パワーサイクルをテストします。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| SDカードVDD | 3.3V |
| SD3.0 ESDの容量 | <1pF> |
| SD2.0のみESDリファレンス | ≤9pF |
| データ/CMD/CLK;DET | 22Ω; 100Ω |
| PCBのインピーダンス/長さ | 50Ω ±10%/<4in |
| クロックデータ不一致 | <120mil> |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S SDMMCおよびSDIO Wi-Fi:電圧切替および保護 · 2-66](/assets/localized/figures/en/067f59a3622b0f70ffab.webp)](/assets/localized/figures/en/067f59a3622b0f70ffab.webp)

中国語オリジナル・PDF 78・2-66

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S FSPI フラッシュ: 起動, 供給とマッチング](/ja/articles/rk3588s-fspi-boot-hardware/)
- [RK3588S USBとタイプC:コントローラ、PHY、回復](/ja/articles/rk3588s-usb-typec-hardware-design/)
