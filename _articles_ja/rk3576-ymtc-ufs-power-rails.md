---
title: "RK3576 用の YMUS9B2TE3A2C1 と YMUS9B4TF2D1C1 は置換できるか。UFS の電源を比較する"
description: "どちらも 256 GB の YMTC 製品ですが、Rockchip の採用部品表では UFS のバージョンと電源電圧が異なります。"
excerpt: "どちらも 256 GB の YMTC 製品ですが、Rockchip の採用部品表では UFS のバージョンと電源電圧が異なります。"
translation_key: "rk3576-ymtc-ufs-power-rails"
slug: "rk3576-ymtc-ufs-power-rails"
lang: "ja"
date: "2026-12-08"
author: "ArmSoM"
category: "storage"
products: []
tags: ["RK3576", "UFS", "YMTC", "AVL"]
image: "/assets/guides-20261208/ymtc-ufs-rails.webp"
social_image: "/assets/guides-20261208/ymtc-ufs-rails.webp"
social_image_alt: "YMTC 製 UFS 2 品種の VCC、VCCQ、VCCQ2 の比較"
---

「YMTC 製の 256 GB UFS」だけでは代替採用の可否を判断できません。Rockchip の UFS Approved Vendor List V1.04 では、RK3576 の表に **YMUS9B2TE3A2C1** と **YMUS9B4TF2D1C1** が載っています。承認前に、まず各電源の列を見比べます。

| AVL の項目 | YMUS9B2TE3A2C1 | YMUS9B4TF2D1C1 |
| --- | --- | --- |
| 容量と構成 | 256 GB、512 Gb TLC × 4 | 256 GB、512 Gb TLC × 4 |
| UFS バージョン | 2.2 | 3.1 |
| VCC | 3.3 V | 2.5 V |
| VCCQ / VCCQ2 | — / 1.8 V | 1.2 V / — |
| 温度欄 / RK3576 の評価 | −25 ～ 85 °C / T/A | −25 ～ 85 °C / T/A |

ダッシュは元の表に電圧の記載がない欄です。各ボール端子の機能と電源の接続方法は、完全な型番に対応するデータシートで確認します。T/A は Rockchip によるプラットフォーム評価です。手元の基板の配線や電源が合うかは別に確認する必要があります。 [UFS 一覧と評価記号](/ja/articles/030-rockchip-ufs-avl/)

![YMTC 製 UFS 2 品種の VCC、VCCQ、VCCQ2 の比較](/assets/guides-20261208/ymtc-ufs-rails.webp)

## 発注型番から回路図まで照合する

両部品の正式な発注型番、パッケージ図、データシートの版を入手します。各 UFS 電源ネットをレギュレーターまでたどり、電圧範囲、投入順、接続先のボールを確認します。端子ピッチ、信号割り当て、差動配線も照合します。電源や PCB の変更を伴う場合は、製造・修理時に識別できる基板リビジョンを割り当てます。

## 採用予定のソフトウェアでサンプルを評価する

起動ファームウェアとカーネルの版、認識容量、取得できたリンク情報を記録します。電源投入時とウォームリブートを比較し、消去可能なデータで読み書きと復旧を試し、最初のエラーログを保存します。標準の ArmSoM CM5 には eMMC の実装仕様があります。SoC の UFS リストをモジュールのアップグレードに流用する前に、CM5 の資料を確認してください。 [ArmSoM CM5 資料](https://docs.armsom.org/armsom-cm5)
