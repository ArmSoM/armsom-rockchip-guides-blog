---
title: RK3588S と RK3588S2：ハードウェア改版前の確認事項
description: 差分V1.0の注意を読んでください。 CSI RX PHYs、AN37/AN38およびソフトウェアマッピングは、ドロップインの互換性を想定するのではなく、マッピングします。
excerpt: 差分V1.0の注意を読んでください。 CSI RX PHYs、AN37/AN38およびソフトウェアマッピングは、ドロップインの互換性を想定するのではなく、マッピングします。
translation_key: rk3588s-rk3588s2-hardware-differences
slug: rk3588s-rk3588s2-hardware-differences
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- CM7s
tags:
- Rockchip
- ArmSoM
- ハードウェア設計
image: /assets/hardware-design-series/rk3588s-rk3588s2-hardware-differences-en.svg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3588S と RK3588S2：ハードウェア改版前の確認事項

![読書ガイド](/assets/hardware-design-series/rk3588s-rk3588s2-hardware-differences-en.svg)

## 範囲と情報源 {#scope-and-sources}

これはタスクに焦点を当てたエンジニアリング ガイドであり、完全な PDF をページごとに翻訳したものではありません。ソース例は ArmSoM 測定値ではありません。電圧、ピン、SDK/BSP、カーネルを実際のボード リビジョンと比較して確認してください。

**Rockchip:** `RK3588S与RK3588S2差异说明_V1.0_20231214_CN.pdf`・V1.0・§1–2

## カメラ PHY 組織変更 {#camera-phy-organization-changes}

章1は、MIPI D / C-PHY CSI_RXインターフェイスとRK3588S用の1つのDPHYインターフェイスを2つリストします。 RK3588S2は、この1つのD / C-PHYと2つのDPHYインターフェイスに変更します。 同じポートではなく、タイプや配置の変更です。

センサーのD-PHYまたはC-PHYモード、レーンの配置およびコネクターのマッピングを識別して下さい。 盲目にソフトウェアポート名を持たせません。 CM7s のドキュメントは、RK3588S を指しています。このノートは S2 製品に変えません。

## ピンとポート {#pins-and-ports}

| アイテム | RK3588S | RK3588S2 |
| --- | --- | --- |
| 元のD/C-PHY CSI_RX PORT0の位置 | D/C-PHY、1×4レーン | DPHY CSI_RX PORT0、1×4または2×2レーン |
| AN37/AN38 | GND | 新製品 MIPI_CSI0_CLK1P/MIPI_CSI0_CLK1N |
| ダイアグラム(D)/C-PHY CSI_RX PORT1 | 元のインターフェイス | 機能変更されないこと |
| 元の DPHY CSI_RX PORT0 の位置 | PORT0 | 名称変更 DPHY CSI_RX PORT1 |

グラウンドボールから時計機能への変更は、AN37/AN38で必須です。 ポート名だけから決定するのではなく、元のテーブルですべてのボールを見直します。

## 既存および新しいPCBは異なった場合です {#existing-and-new-pcbs-are-different-cases}

第2章 Rockchipの互換性パッチとインターフェイスリマッピングの呼び出しで、RK3588S2を既存のRK3588S PCBに取り付けます。 新しいS2設計は、ノートが最大5台のカメラを状態する新しい参照の設計を使用するべきです。

5つはCM7sのコネクターの約束か任意決断、フレームレートおよびISPのconcurrencyの証拠ではないです。 ノートはパッチファイル名、BSPコミット、またはコン通貨制限を完全供給しません。 プロジェクトソフトウェアバージョンに合った実装を入手してください。

## 受入チェックリストの修正 {#revision-acceptance-checklist}

1. チップマーキング、PCB、モジュールのリビジョンを特定します。
2. ボール、PHY、センサーモード、およびポピード接続を比較します。
3. 互換性のパッチ、デバイスツリーポート、クロック、リセットをチェックします。
4. 1つのカメラをテストして下さい、意図された組合せ、フレームの損失および回復を。
5. ハードウェアのリビジョンとイメージチェックサムを生産で記録します。

チップ交換やカメラコンロ試験は、この記事では行いません。

## ソースの図 {#source-illustration}

[![ソースイラスト — s2](/assets/localized/figures/en/8730ca95ff6a48827127.webp)](/assets/localized/figures/en/8730ca95ff6a48827127.webp)

中国語オリジナル、英語の数字が付属の素材にマッチしない 参照設計、ArmSoM板の回路図ではない。

`RK3588S与RK3588S2差异说明_V1.0_20231214_CN.pdf`・PDF p. 6. ..

## 製品と開発リソース {#products-and-development-resources}

- **CM7s** — [製品ページ](https://www.armsom.org/cm7s)・[ドキュメント](https://docs.armsom.org/armsom-cm7s)

## このシリーズを続ける {#continue-this-series}

- [RK3576 ハードウェアの立ち上げ: 最小システムと最初の電源チェック](/ja/articles/rk3576-hardware-bringup/)
- [ArmSoM CM5 キャリアボードチェックリスト:電源、起動およびインターフェイスの計画](/ja/articles/019-cm5-carrier-production/)
- [RK3576高速インターフェース:回路図とPCBを一緒にレビュー](/ja/articles/rk3576-high-speed-interface-design/)
- [RK3588S ハードウェア設計:参考回路から CM7s キャリアへ](/ja/articles/rk3588s-cm7s-carrier-design/)
- [RK3588 エッジAI ハードウェア: 計画電力、冷却、拡張を一緒に](/ja/articles/rk3588-edge-ai-hardware-design/)
- [RK3588高速PCBレビュー:スタックアップ、インピーダンス、ルーティング](/ja/articles/rk3588-high-speed-pcb-review/)
- [RK3506 工業用 HMI ハードウェア: CM1 または Forge1 開発パスの選択](/ja/articles/rk3506-industrial-hmi-hardware/)
- [RK3308 ハードウェアのバリアント: P2 Pro 音声プロジェクトの互換性チェック](/ja/articles/rk3308-hardware-variant-compatibility/)
- [Rockchip プロトタイプから量産まで: プロセス要件とテスト記録](/ja/articles/rockchip-hardware-production-checklist/)


<!-- rk3588s-hardware-v12-20261109 -->

## RK3588S 対 RK3588S2: カメラ PHYs と互換性 {#rk3588s-versus-rk3588s2-camera-phys-and-compatibility}

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§1.3–1.4

## カメラの入力は主要な区別です {#camera-input-is-the-main-distinction}

RK3588Sに2つのD/Cのコンボの受信機および1人の熱心なDPHYの受信機があります;RK3588S2に1つのD/Cのコンボおよび2人の熱心なDPHYの受信機があります。 ガイドは最大4台まで5台のカメラを描いています。 これらは、ArmSoM BSPがあらゆる組み合わせをサポートするコネクタカウントや証拠ではなく、参照の組み合わせです。

## ピンとソフトウェアのチェック {#recheck-pins-and-software}

表1-1はRK3588S GNDからRK3588S2カメラクロックにAN37とAN38を変更します。 既存のS設計でS2を使用した場合の互換性パッチのガイド呼び出し。無条件下落互換性はありません。 チップのマーキング、ボードリビジョン、実際のネット、センサー、SDKをチェックし、キャプチャとスリープを検証します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| RK3588S RXの特長 | 2×D/Cコンボ+ 1×DPHY |
| RK3588S2 RXの特長 | 1×D/Cコンボ+2×DPHY |
| 変更された球 | AN37 / AN38 |
| ソースカメラの組み合わせ | RK3588S: ≤4; RK3588S2: ≤5 |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S 対 RK3588S2: カメラの PHYs と互換性 · 1-2](/assets/localized/figures/en/20e86657453d343a49fe.webp)](/assets/localized/figures/en/20e86657453d343a49fe.webp)

中国語オリジナル・PDF 18・1-2

[![RK3588S 対 RK3588S2: カメラの PHYs と互換性 · 1-3](/assets/localized/figures/en/3bb2b80602aff74e6c23.webp)](/assets/localized/figures/en/3bb2b80602aff74e6c23.webp)

中国語オリジナル・PDF 19・1-3

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588Sカメラ:CSI、D/C PHY、CIF計画](/ja/articles/rk3588s-camera-hardware-design/)
- [RK3588S HDMI TX:FRL,TMDS,互換性回路](/ja/articles/rk3588s-hdmi-tx-hardware-design/)
