---
title: RK3588S HDMI TX:FRL、TMDSおよび互換性回路
description: RK3588S HDMI TX:FRL、TMDSおよび互換性回路。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588S HDMI TX:FRL、TMDSおよび互換性回路。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-hdmi-tx-hardware-design
slug: rk3588s-hdmi-tx-hardware-design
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
image: /assets/localized/figures/en/7d46f292ae2b09098913.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S HDMI TX:FRL、TMDSおよび互換性回路

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.3.8.1;§3.4.6

## FRLとTMDSは異なる回路の状態を必要とします {#frl-and-tmds-need-different-circuit-states}

HDMI2.1はFRLを使用し、HDMI2.0と互換性がより早くTMDSを利用しています。 参照は220nFのカップリングおよびスイッチ バイアスを持っています;TMDSは受信機の偏差と590Ωを使用します。 MOS オフステートの動作とパラシティックキャパシタンスの問題。 作業画像は、制御回路を除去する正当化しません。 共有HDMI/eDP PHYsは、同時使用を制約します。

## 制御と高速パスを検証 {#validate-control-and-high-speed-paths}

REXTは8.2kΩ、1%です。 DDCは5Vの翻訳を必要とします。TX CECのリファレンスは27kΩを使用し、オフステートの漏洩に対する分離を使用します。 コネクター ピン 18 は 4.8–5.3V でなければなりません。 HDMI2.1 ESDの容量は0.2pFを超過しなければならなかった。 ホットプラグ、電源接続、複数のディスプレイ/ケーブルをテストします。 歴史のないサポートの不備なメモは、すべての現在のBSPではなく、このソースバージョンを記述します。

## 590Ω vs 499Ωは未解決のまま {#590ω-versus-499ω-remains-unresolved}

TMDS テキスト 108 ページとレイアウト 220 で 590Ω を指定し、表 2-24 は 114 は 499Ω と言います。 静かにそれらを再構成しないでください。 BOMを解放する前に、実際の参照回路図、PHY構成およびベンダーのガイダンスを確認します。 HDMI/eDPコンボ1個、残留TX1ラベルは2番目のインタフェースを確立しません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| TXカップリング/バイアスリファレンス | 220nF;590Ω (PDF108/220) 対 499Ω (PDF114) |
| REXT | 8.2kΩ ±1% |
| PCBの差動/長さ | 100Ω ±10%/<4in |
| ビアス/エアギャップ | 好まれる いいえ ビアス/≥7×の跡の幅 |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S HDMI TX:FRL、TMDS、互換性回路・2-112](/assets/localized/figures/en/7d46f292ae2b09098913.webp)](/assets/localized/figures/en/7d46f292ae2b09098913.webp)

中国語オリジナル・PDF 108・2-112

[![RK3588S HDMI TX:FRL、TMDS、互換性回路・2-119](/assets/localized/figures/en/162a13751e943b77b4ef.webp)](/assets/localized/figures/en/162a13751e943b77b4ef.webp)

中国語オリジナル・PDF 112・2-119

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S対RK3588S2:カメラPHYと互換性](/ja/articles/rk3588s-rk3588s2-hardware-differences/)
- [RK3588S MIPI ディスプレイ: D-PHY, C-PHY, パネルの統合](/ja/articles/rk3588s-mipi-display-hardware/)
