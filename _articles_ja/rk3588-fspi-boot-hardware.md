---
title: RK3588 FSPIフラッシュ:ブート、供給および一致
description: RK3588 FSPIフラッシュ:起動、供給および一致。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588 FSPIフラッシュ:起動、供給および一致。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-fspi-boot-hardware
slug: rk3588-fspi-boot-hardware
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- ハードウェア設計
- AIM7
- Sige7
- LM7
image: /assets/rk3588-hardware-series/rk3588-en-p47.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 FSPIフラッシュ:ブート、供給および一致

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.1.9;§2.1.4;§3.4.17

## 起動ロールとドメインの選択 {#select-boot-role-and-domain}

FSPIは、SSDシステムをロードする前にPCIe初期化を含む早期起動コードを提供できます。 選択した mux グループでは、IO ドメインを決定し、Flash は同じ供給をそのドメインとして使用しなければなりません。 パッケージの互換性は、交換性を確立しません。部品サポート、容量、積込み機、プログラミング手順を確認します。

## テストと回復オプションを保ちましょう {#keep-test-and-recovery-options}

テーブル2-6は、SoCおよび直接CSでCLKのD2/D3、0Ωの10kΩのプルアップを準備します。 配置、長さ、スタートアップを一緒に見直し、コールドブートとフルバックの比較を繰り返します。 生成のためのUSBの回復を節約するため、破損したフラッシュはサービスを停止しません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| D2 / D3 | 予備10kΩの引き |
| CLK | SoCでの0Ω |
| ソリューション | 選択されたFSPI IOドメインと同じレール |
| PCBのインピーダンス/長さ | 50Ω ±10%/<4in |
| クロックデータ不一致 | <200mil> |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 FSPI フラッシュ: ブート, 供給とマッチング · 2-23](/assets/rk3588-hardware-series/rk3588-en-p47.webp)](/assets/rk3588-hardware-series/rk3588-en-p47.webp)

英語オリジナル・PDF 47・2-23

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 eMMC:時計、プルアップ、ストロボ](/ja/articles/rk3588-emmc-hardware-design/)
- [RK3588 SDMMCおよびSDIO Wi-Fi:電圧切替と保護](/ja/articles/rk3588-sdmmc-sdio-wifi-design/)
