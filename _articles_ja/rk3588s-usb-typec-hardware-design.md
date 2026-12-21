---
title: 'RK3588S USB およびタイプ C: コントローラー、PHYs および回復'
description: 'RK3588S USB およびタイプ C: コントローラー、PHYs および回復。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。'
excerpt: 'RK3588S USB およびタイプ C: コントローラー、PHYs および回復。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。'
translation_key: rk3588s-usb-typec-hardware-design
slug: rk3588s-usb-typec-hardware-design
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
image: /assets/localized/figures/en/566ee6e0b8c26ed6a786.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S USB およびタイプ C: コントローラー、PHYs および回復

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.3.4;§3.4.8-3.4.9

## ポートからコント ローラーを分離 {#separate-controllers-from-ports}

RK3588Sは1つのUSB3 OTG、1つのUSB3 HOSTおよび2つのUSB2のHOSTのコントローラーを持っています。 スタンドアローンUSB3 HOSTはUSB2を欠いており、完全なポートのためにUSB2 HOSTとペアでなければなりません。 USB2 OTG0のダウンロードとVBUSDETを予約します。 USB3/DPの配分、プラグのオリエンテーションおよび外的なCCのコントローラーを一緒に見直して下さい。

## 電源ロールとフルチャネルを検証 {#validate-power-roles-and-the-full-channel}

USB3 HOST2はSATA/PCIeでリソースを共有します。同時に3つすべてをカウントしません。 VBUS のソース/シンク ロール、バックパワー保護、コネクタ、ケーブルを確認します。 USB2回復を検証し、USB3の列挙、持続的な転送、ホットプラグ、およびType-Cの方向の両方。 キャリアの長さの予算はモジュールおよびコネクターを含んでいます。

## 2つのESDの容量の限界 {#two-esd-capacitance-limits}

ページの回路テキスト90は、PCBページ221が≤0.2pFを仕様している間、≤0.33pFを 指定します。 ソースの限界を目に見える保ち、検証のパッド、コネクターおよび装置の麻薬を含むコンポーネントの検討のための厳密な≤0.12pFの予算を使用して下さい。 これは、選択した部分が既に修飾されていないと主張するものではありません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| USB2の差動 | 90Ω ±10%; 対外 <20mil |
| USB3の差動 | 90Ω ±10%; 対外 <6mil |
| USB3の長さ/ビアス | <6in; 推奨 ≤2 |
| USB3 ESDのキャパシタンス | カートンのサイズ:≤2pF |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S USBとタイプC:コントローラ、PHY、回復・2-72](/assets/localized/figures/en/566ee6e0b8c26ed6a786.webp)](/assets/localized/figures/en/566ee6e0b8c26ed6a786.webp)

中国語オリジナル・PDF 83・2-72

[![RK3588S USBとタイプC:コントローラ、PHY、回復・2-80](/assets/localized/figures/en/1ff5caab5b1bcd075086.webp)](/assets/localized/figures/en/1ff5caab5b1bcd075086.webp)

中国語オリジナル・PDF 86・2-80

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S SDMMCおよびSDIO Wi-Fi:電圧切替と保護](/ja/articles/rk3588s-sdmmc-sdio-wifi-design/)
- [RK3588S SATA: 3つのコントローラーと共有PHY](/ja/articles/rk3588s-sata-hardware-design/)
