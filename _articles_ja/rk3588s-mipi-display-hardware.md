---
title: 'RK3588S MIPI ディスプレイ: D-PHY、C-PHY、パネルの統合'
description: 'RK3588S MIPI ディスプレイ: D-PHY、C-PHY、パネルの統合。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。'
excerpt: 'RK3588S MIPI ディスプレイ: D-PHY、C-PHY、パネルの統合。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。'
translation_key: rk3588s-mipi-display-hardware
slug: rk3588s-mipi-display-hardware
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
image: /assets/localized/figures/en/b61be9491fa540a07f51.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S MIPI ディスプレイ: D-PHY、C-PHY、パネルの統合

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.3.8.2;3.4§.10;3.4§3.4§3.4.21

## 設計車線およびtriosは別に分けます {#design-lanes-and-trios-separately}

2つのD/CコンボPHYsは、D-PHYまたはC-PHYの3つのA / B / Cトリオスに4つの2線のデータレーンを提供します。 同じ PHY の TX と RX は、D-PHY または C-PHY の両方を混合モードではなく使用しなければなりません。 配線前のパネルプロトコル、レーン/トライオカウントとタイミングをチェックします。

## 速度データ以上のパネル {#a-panel-needs-more-than-high-speed-data}

バックライトの電源を一致させて下さい、I2Cに有効になり、調整し、接触して下さいおよび中断された電圧および順序を移して下さい。 D-PHY の差動および C-PHY の単一エンドのインピーダンスは別の DRC の規則を要求します。 実際のBSPでパネルの初期化を検証し、明るさの遷移、スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/セーブ表示。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| D-PHY の源率 | 4.5Gbps/車線 |
| C-PHY の源率 | 5.7Gbps/trioの |
| C-PHYインピーダンス | 50Ω±10% 単体 |
| C-PHYイントラトリオ/インタートリオ | <6mil/<100mil> |
| C-PHYの長さ | <5インチ |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S MIPIディスプレイ:D-PHY、C-PHY、パネルの統合・2-124](/assets/localized/figures/en/b61be9491fa540a07f51.webp)](/assets/localized/figures/en/b61be9491fa540a07f51.webp)

中国語オリジナル・PDF 115・2-124

[![RK3588S MIPIディスプレイ:D-PHY、C-PHY、パネルの統合・ 3-121](/assets/localized/figures/en/44c7e83c19c217171802.webp)](/assets/localized/figures/en/44c7e83c19c217171802.webp)

中国語オリジナル・PDF 222・3-121

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S HDMI TX:FRL,TMDS,互換性回路](/ja/articles/rk3588s-hdmi-tx-hardware-design/)
- [RK3588S DPとeDP:共有PHY、AUXとカップリング](/ja/articles/rk3588s-dp-edp-hardware-design/)
