---
title: RK3588S FSPIフラッシュ:ブート、供給および一致
description: RK3588S FSPIフラッシュ:起動、供給および一致。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588S FSPIフラッシュ:起動、供給および一致。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-fspi-boot-hardware
slug: rk3588s-fspi-boot-hardware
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
image: /assets/localized/figures/en/23822ffb467533cdddb0.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S FSPIフラッシュ:ブート、供給および一致

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.1.9;§2.1.4;3.4§3.4.15

## 起動ロールとドメインの選択 {#select-boot-role-and-domain}

FSPIは、SSDシステムをロードする前にPCIe初期化を含む早期起動コードを提供できます。 選択した mux グループでは、IO ドメインを決定し、Flash は同じ供給をそのドメインとして使用しなければなりません。 パッケージの互換性は、交換性を確立しません。部品サポート、容量、積込み機、プログラミング手順を確認します。

## テストと回復オプションを保ちましょう {#keep-test-and-recovery-options}

テーブル2-6は、SoCおよび直接CSでCLKのD2/D3、0Ωの10kΩのプルアップを準備します。 配置、長さ、スタートアップを一緒に見直し、コールドブートとフルバックの比較を繰り返します。 生成のためのUSBの回復を節約するため、破損したフラッシュはサービスを停止しません。

## ソース マックの矛盾 {#source-mux-inconsistency}

PDF ページ 42 は FSPI_M0 と FSPI_M2 だけをリストしますが、3 つの供給ドメインについて言及します。 ブートテキストは FSPI_M1 にも言及しています。 第三のユーザビリティ・インタフェースは、この設定では確立しません。 実際のEMMCIO/VCCIO5ピンテーブル、起動ファームウェア、TRMに対して、ルーティングを選択する前にチェックしてください。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| D2 / D3 | 予備10kΩの引き |
| CLK | SoCでの0Ω |
| ソリューション | 選択されたFSPI IOドメインと同じレール |
| PCBのインピーダンス/長さ | 50Ω ±10%/<4in |
| クロックデータ不一致 | <200mil> |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S FSPI フラッシュ: ブート, 供給とマッチング · 2-23](/assets/localized/figures/en/23822ffb467533cdddb0.webp)](/assets/localized/figures/en/23822ffb467533cdddb0.webp)

中国語オリジナル・PDF 42・2-23

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S eMMC:時計、プルアップ、ストロボ](/ja/articles/rk3588s-emmc-hardware-design/)
- [RK3588S SDMMCおよびSDIO Wi-Fi:電圧切替と保護](/ja/articles/rk3588s-sdmmc-sdio-wifi-design/)
