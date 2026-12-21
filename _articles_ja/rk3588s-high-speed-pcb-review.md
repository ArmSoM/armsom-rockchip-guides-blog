---
title: RK3588S高速PCB:パッドと8GT /秒を超えるビア
description: RK3588S高速PCB:パッドと8GT /秒を超えるビア。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588S高速PCB:パッドと8GT /秒を超えるビア。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-high-speed-pcb-review
slug: rk3588s-high-speed-pcb-review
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
image: /assets/localized/figures/en/00b18f5666304d1a8e79.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S高速PCB:パッドと8GT /秒を超えるビア

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§3.2–3.3

## 実際の高速リンクを特定する {#identify-the-actual-fast-links}

表3-1は8.1GbpsおよびHDMI2.1でDP1.4を12Gbps.1リストします。 RK3588 PCIe3.0 ルールは、PCIe3.0 を RK3588S に追加しません。 温度範囲:20°C〜10°C〜35°C ドリル半径による参照は0.1mmおよびパッドの半径0.2mmです;別の積み重ねのための再度シミュレートして下さい。

## 無効化後の戻りパスを保存します {#preserve-return-paths-after-voiding}

L2がコンデンサーの下で取り除かれる場合、L3は地面を提供しなければなりません;L2/L3が取除かれると、L4は近くの地上のステッチと地面を、提供しなければなりません。 EVBスタックや部品に寸法を合わせます。 関連する高速トレースは1.5inよりも長い必要性のガラス編みの注意、例えば角度のルーティング。 シミュレーションや測定でモジュール/キャリア/コネクターチャネルを全値評価。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| ガラス織レビュー | 8GT/s および長さ >1.5in |
| 角度例 | 10°–35° |
| 放射状による参照 | ドリル0.1mm;パッド0.2mm |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S高速PCB:パッドと8GT /秒を超えるビア、3-30](/assets/localized/figures/en/00b18f5666304d1a8e79.webp)](/assets/localized/figures/en/00b18f5666304d1a8e79.webp)

中国語オリジナル・PDF 163・3-30

[![RK3588S高速PCB:パッドと8GT /秒を超えるビアス・3-34](/assets/localized/figures/en/c83be9b8ae7e66ba7be9.webp)](/assets/localized/figures/en/c83be9b8ae7e66ba7be9.webp)

中国語オリジナル・PDF 165・3-34

[![RK3588S高速PCB:パッドと8GT /秒を超えるバイス・3-36](/assets/localized/figures/en/b78d566d01b36b422b06.webp)](/assets/localized/figures/en/b78d566d01b36b422b06.webp)

中国語オリジナル・PDF 166・3-36

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S スタッキングとファンアウト:HDI 対ルーホール](/ja/articles/rk3588s-pcb-stackup-fanout/)
- [RK3588S 電源基板と PDN: 銅、リターン、デカップリング](/ja/articles/rk3588s-power-pcb-pdn-design/)
