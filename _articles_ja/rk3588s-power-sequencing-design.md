---
title: 'RK3588S の電力シーケンシング: リセットおよび S0/S3'
description: 'RK3588S の電力シーケンシング: リセットと S0/S3. RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。'
excerpt: 'RK3588S の電力シーケンシング: リセットと S0/S3. RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。'
translation_key: rk3588s-power-sequencing-design
slug: rk3588s-power-sequencing-design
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
image: /assets/rk3588s-hardware-series/rk3588s-cn-p72.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S の電力シーケンシング: リセットおよび S0/S3

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.1.10.3;§2.2.1.2–2.2.1.3

## 明示的なシーケンスは優先的に取ります {#explicit-sequences-take-priority}

電圧優先の優先原則は、MIPI_D/C_PHY_VDD → 1.8V → 1.2Vなどの明示的な注文を置き換えません。 特定の電力ツリーを使用して、数値ソートではなく、特定の電力ツリーを使用します。 最終レールが固定された状態での修理中に再設定された≥1msを解放して下さい。 シャッターダウンでは、電源を外す前にリセットを主張します。

## 睡眠と後能力をテスト {#test-sleep-and-back-powering}

ドメインの固定1.8Vと選択可能な電圧ピンはS0またはS3の両方に所属しなければなりません。 USB、HDMI、外部コントローラーからバックアップパワーを点検し、冷間スタート、温暖なリセット、睡眠およびシャットダウンを測定します。 モジュールキャリアはモジュールの入力に従い、内部 SoC の供給を調節するのではなく条件を可能にします。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| リセットリリース | 最終的な柵の馬小屋の後の≥1ms |
| パワーダウン | リセットロー → 供給オフ |
| MIPI D/C リファレンス | 対決 → 1.8V → 1.2V |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S の電力シーケンシング: リセットおよび S0/S3 · 2-60](/assets/rk3588s-hardware-series/rk3588s-cn-p72.webp)](/assets/rk3588s-hardware-series/rk3588s-cn-p72.webp)

中国語オリジナル・PDF 72・2-60

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S レール: 起動要件と未使用 PHYs](/ja/articles/rk3588s-power-rail-planning/)
- [RK3588S と RK806: シングルとデュアル PMIC のパワーツリー](/ja/articles/rk3588s-rk806-pmic-design/)
