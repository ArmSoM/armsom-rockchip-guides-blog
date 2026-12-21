---
title: 'RK3576 SATAハードウェア: PHY共有、カップリングおよびドライブ力'
description: 'RK3576 SATAハードウェア: PHY共有、カップリングおよびドライブ力。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。'
excerpt: 'RK3576 SATAハードウェア: PHY共有、カップリングおよびドライブ力。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。'
translation_key: rk3576-sata-hardware-design
slug: rk3576-sata-hardware-design
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- ハードウェア設計
- CM5
- Sige5
image: /assets/rk3576-hardware-series-2/rk3576-en-p96.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 SATAハードウェア: PHY共有、カップリングおよびドライブ力

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf**・§2.3.5;SATA PCB

## SATAコントローラーはドライブ接続が完全ではありません {#a-sata-controller-is-not-a-complete-drive-connection}

SATA 3.1 コントローラーは 1.5/3/6Gbps をサポートしました。 ガイドは、ソフトウェア、デバイス、帯域幅検証の対象で、5つのデバイスに対してポートマルチプラのサポートをリストします。 SATA0はPCIe0とPHY0を共有します;SATA1はPCIe1/USB3 OTG1とPHY1を共有します。 駆動力、回転電流、コネクタはSATA信号から分離します。

## PCIe RX配線をコピーしない {#do-not-copy-pcie-rx-wiring}

SATA リファレンスは、TX と RX の 10nF カップリングを好みに 0201 を使用します。 eSATAの保護キャパシタンスはほとんどの0.4pFにあります。 CPDET/MPSWIT/CPPOD は、ポートの2つの独立したセットではなく、選択可能な共有制御です。 ACTLED IOの電圧および外的なドライブ回路を点検して下さい。

## ケーブルおよび最悪の箱の供給の状態を含んで下さい {#include-cables-and-worst-case-supply-conditions}

プレパー100Ω差動ルーティング スタッキングが防止するところ、ガイドは90Ω±10%の条件付きフロアを与えます。ケーブル/レシーバー全体パスを評価します。 地面を、限界のビアス保存し、コネクターの近くの保護を置いて下さい。 スピンアップ供給ドロップを測定しながら、冷間ブート、同時駆動、持続書き込みと回復をテストします。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| レート | 1.5 / 3 / 6Gbps |
| TX + RX AC の | 10nFの |
| 対外ミスマッチ | <6mil> |
| トレイトの長さ | <6inch の |
| エアギャップ | ≥4W |
| カウントで推奨 | ≤2 |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576 SATAハードウェア: PHY共有、カップリングおよびドライブ力・2-85](/assets/rk3576-hardware-series-2/rk3576-en-p96.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p96.webp)

オリジナル・PDF 96・2-85

[![RK3576 SATAハードウェア: PHY共有、カップリングおよびドライブ力・2-86](/assets/rk3576-hardware-series-2/rk3576-en-p97.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p97.webp)

オリジナル・PDF 97・2-86

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 PCIe 設計: ルートコンプレックス モード、共有 PHY、エンドポイント電源](/ja/articles/rk3576-pcie-hardware-design/)
- [RK3576 カメラ ハードウェア: CSI グループ化、DCPHY モードおよび電源シーケンス](/ja/articles/rk3576-camera-hardware-design/)
