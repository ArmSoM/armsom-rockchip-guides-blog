---
title: RK3588 で 2 系統の RKNN 推論を動かすときに片方の処理待ちを見つける
description: ２台のカメラがＲｏｃｋｃｈｉｐ ＮＰＵを共有する場合、合計ＦＰＳを見るだけで、１台のカメラが長期間スケジュールできないという状況が隠蔽される。
excerpt: ２台のカメラがＲｏｃｋｃｈｉｐ ＮＰＵを共有する場合、合計ＦＰＳを見るだけで、１台のカメラが長期間スケジュールできないという状況が隠蔽される。同時実行コンテキストまたはコア割り当てを考慮する前に、2 つの固定ビデオと同じターゲット フレーム レートをベースラインとします。コア設定の値は、現在のランタイム ライブラリとチップのサポート範囲によって異なります。
translation_key: rockchip-rk3588-npu-two-stream-fairness
slug: rockchip-rk3588-npu-two-stream-fairness
lang: ja
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

同時実行コンテキストまたはコア割り当てを考慮する前に、2 つの固定ビデオと同じターゲット フレーム レートをベースラインとします。コア設定の値は、現在のランタイム ライブラリとチップのサポート範囲によって異なります。

## 個別会計

入力数、実際に推論に入力されたフレーム数、完了数、キュー待機数、およびエンドツーエンドの待ち時間がパスごとに保存されます。チャネル A が継続的に 25 FPS を達成し、チャネル B が 5 FPS しか達成しない場合、合計 30 FPS は元のダッシュボードの目標を満たしている可能性がありますが、各チャネルの 15 FPS というビジネス制約を満たすことはできません。

## 入力バイアスの除去

2 つのビデオの入力ソースを交換し、各チャンネルを 1 回実行します。常にビデオをフォローしている場合は、まず解像度、デコード、ターゲットの数を確認する必要があります。速度が常にチャネル番号に従う場合は、タスクの分散、ロックの粒度、および結果の集計方法を確認してください。

## 受け入れがすべての道を守りましょう

2 つのチャネルが同時に開始され、1 つのチャネルが切断されて再接続され、1 つのチャネルが突然複雑な状況に遭遇した場合の最悪のチャネルのパフォーマンスを記録します。各チャネルの最小完了率と遅延の上限について合意した後、合計スループットを使用して、さまざまなスケジューリング ソリューションを比較します。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## 関連する記事

- [Rockchip NPU が 30 FPS でも表示が遅れる理由](/ja/articles/rockchip-npu-fps-latency-queue/)
- [Orange Pi の 2 台のカメラが同じ瞬間を撮っているか測る](/ja/articles/orange-pi-two-camera-time-pairing/)
