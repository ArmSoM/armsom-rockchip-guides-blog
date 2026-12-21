---
title: RK3588S UART、SPI、CAN、I2C、PWMの割り当て
description: RK3588S UART、SPI、CAN、I2C、PWMの割り当て。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588S UART、SPI、CAN、I2C、PWMの割り当て。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-serial-control-hardware
slug: rk3588s-serial-control-hardware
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
image: /assets/localized/figures/en/9188ec454aa0b143771d.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S UART、SPI、CAN、I2C、PWMの割り当て

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.3.11–2.3.15

## ミックスしないでください。 {#do-not-mix-mux-groups}

UART、SPI、CAN、I2C の M0/M1/M2 の場所は、追加の独立したコントローラーではなく、mux の選択です。 サポートされているシグナルグループを選択し、供給ドメインを確認します。 SPI2はPMICにデフォルトで割り当てられ、気にしないでよいです。 外部トランシーバーが必要です。 SoC TX/RXは差動バス線ではありません。

## 各周辺プロトコルを検証 {#validate-each-peripheral-protocol}

I2Cプルアップリファレンスは2.2kΩです。実際の値はバスの負荷と電圧に依存します。 HDMI DDC専用 V1.2は、CAN FD クレームではなく、1Mbps で CAN2.0B を指しています。 UART baud/flow 制御、SPI モード/チップ選択、I2C エッジおよび CAN トランシーバーレベルを確認し、測定レコードを保持し、スリープおよびリセットします。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| UART/一般SPI | 10 / 5コントローラー |
| CAN ソーススコープ | 3つのコントローラー;CAN2.0B;1Mbps |
| I2C 参照 | 400Kbit/sまで;2.2kΩの引き込み |
| PWMのソースカウント | 4つのコントローラー×4チャネル |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S UART、SPI、CAN、I2C、PWMの割り当て・2-147](/assets/localized/figures/en/9188ec454aa0b143771d.webp)](/assets/localized/figures/en/9188ec454aa0b143771d.webp)

中国語オリジナル・PDF 145・2-147

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S GPIOとSARADC:ドメインとボタン入力](/ja/articles/rk3588s-gpio-saradc-hardware/)
- [RK3588S スタッキングとファンアウト:HDI 対ルーホール](/ja/articles/rk3588s-pcb-stackup-fanout/)
