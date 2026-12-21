---
title: RK3576 UFSハードウェア:デバイス互換性、シーケンシング、差動ルーティング
description: RK3576 UFSハードウェア:デバイス互換性、シーケンシング、差動ルーティング。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
excerpt: RK3576 UFSハードウェア:デバイス互換性、シーケンシング、差動ルーティング。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
translation_key: rk3576-ufs-hardware-design
slug: rk3576-ufs-hardware-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p42.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 UFSハードウェア:デバイス互換性、シーケンシング、差動ルーティング

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf**・§2.1.9;UFS PCB

## デバイスリビジョンは動作モードではありません {#a-device-revision-is-not-an-operating-mode}

RK3576 コントローラーはそれぞれ 5.8Gbps までの 2 つの車線が付いている UFS 2.0 です。 ガイドは、互換性のあるUFS 2.0/2.1/2.2/3.0/3.1デバイスをリストし、UFS 4.0を除外します。 新規メモリデバイスは、ホストをUFS 3.x速度にアップグレードしません。 レーン率はファイル転送のスループットではありません。

## 選択したデバイス用のサプライを再チェック {#recheck-supplies-for-the-selected-device}

RSTNおよびREFCLKは1.2Vを使用します;UFSが使用されるときVCCIO7はまた1.2Vです。 VCCQ/VCCQ2/VCCは、1.2/1.8/3.3V for UFS 2.0、NC/1.8/3.3V、1.2/NC/2.5、または3.3V for 3.0/3.1 の実際の部分の対象となります。 ガイドシーケンスAVDD0V85→AVDD1V8→VCCIO7→VCCQ2→VCCQ;装置VCCはVCCIO7に続きます。 たとえば、機械的にコピーすることで、不在なレールを接続しないでください。

## 差分リンクと回復テスト {#differential-link-and-recovery-tests}

直接TX/RXを接続して下さい。 SoCでREFCLKで0Ωを使用し、デバイスでコンデンサを予約し、RSTNを1nFの規定で直接接続します。 連続した地上参照を保存し、REFCLK のリターンパスを検査します。, 参照ステッチ経由距離 25mil 以内. パワーサイクル、低電力の回復と持続的な書き込みをテストします。 ストレージドライバを交換する前にシーケンスを調査します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| ツディフ | 100Ω ±10% |
| 対外ミスマッチ | <6mil> |
| 対面ミスマッチ | <100mil> |
| トレイトの長さ | <4inch の |
| エアギャップ | ≥4W;他の≥5W |
| カウントで推奨 | ≤2 |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576 UFSハードウェア:デバイス互換性、シーケンシングと差動ルーティング・2-22](/assets/rk3576-hardware-series-2/rk3576-en-p42.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p42.webp)

オリジナル・PDF 42・2-22

[![RK3576 UFSハードウェア:デバイス互換性、シーケンシングと差動ルーティング・2-23](/assets/rk3576-hardware-series-2/rk3576-en-p43.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p43.webp)

オリジナル・PDF 43・2-23

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 eMMC ハードウェア: 電源、プルアップ、HS400 配線](/ja/articles/rk3576-emmc-hardware-design/)
- [RK3576 FSPI ブート ハードウェア: NOR/NAND、電圧およびチップセレクトのデフォルト](/ja/articles/rk3576-fspi-boot-hardware/)
