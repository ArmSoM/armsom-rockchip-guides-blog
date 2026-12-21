---
title: RK3588Sカメラ:CSI、D/C PHYおよびCIFの計画
description: RK3588Sカメラ:CSI、D/C PHY、CIFの計画。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588Sカメラ:CSI、D/C PHY、CIFの計画。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-camera-hardware-design
slug: rk3588s-camera-hardware-design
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
image: /assets/localized/figures/en/f7da2f3899a25d9831c4.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588Sカメラ:CSI、D/C PHYおよびCIFの計画

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.3.7.1–2.3.7.3;§3.4.10;§3.4.22

## 専用プランとコンボPHYを別々にプラン {#plan-dedicated-and-combo-phys-separately}

RK3588Sは1×4または2×2レーンをサポートする1つの専用DPHY RXを持っています。 専用DPHY基準レートは2.5Gbps/laneです。 コンボDPHYモードは、スキューの校正を欠くことがあり、1または2レーンを好む。 4車線の設計はT_lane0≥T_lane1≥T_lane2≥T_lane3を満たしなければなりません;≥1.5Gbps/laneで特に検討のタイミング。

## CIFレベルとシステム検証 {#cif-levels-and-system-validation}

CIF は VCCIO5/VCCIO6 に及びます; 供給は I2C の引きups を含むセンサー IO と、一致しなければなりません。 MIPI 配線は BSP センサー サポートを確立しません: ドライバー、デバイスツリー、ISP 構成はまだ必要です。 スタートは1つのストリームで、ターゲットマルチストリームモード、持続的な操作、フレームをドロップし、クロックの安定性と温度を検証します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| 専用 DPHY RX ソースレート | 2.5Gbps/車線 |
| DPHY ターゲット インピーダンス | 100Ω ±10%; フォールバック95Ω ±10% |
| DPHY ペア/クロックデータ不一致 | <6mil/<12mil> |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588Sカメラ:CSI、D/C PHY、CIF計画・2-100](/assets/localized/figures/en/f7da2f3899a25d9831c4.webp)](/assets/localized/figures/en/f7da2f3899a25d9831c4.webp)

中国語オリジナル・PDF 99・2-100

[![RK3588Sカメラ:CSI、D/C PHY、CIFの計画・2-102](/assets/localized/figures/en/08e8d6ef9762d1654e67.webp)](/assets/localized/figures/en/08e8d6ef9762d1654e67.webp)

中国語オリジナル・PDF 100・2-102

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S PCIe:車線、参照時計および供給](/ja/articles/rk3588s-pcie-hardware-design/)
- [RK3588S対RK3588S2:カメラPHYと互換性](/ja/articles/rk3588s-rk3588s2-hardware-differences/)
