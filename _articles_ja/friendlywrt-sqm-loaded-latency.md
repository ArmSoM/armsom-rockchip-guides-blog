---
title: FriendlyWrt の SQM で最大速度が下がっても通話が安定する理由
description: アップロード キューがいっぱいになると、高いスループットが持続するため、音声パケットの待ち時間が長くなりすぎる可能性があります。
excerpt: アップロード キューがいっぱいになると、高いスループットが持続するため、音声パケットの待ち時間が長くなりすぎる可能性があります。 SQM の目標の 1 つは、負荷がかかった状態でのキュー遅延を制御することです。 NanoPi ゲートウェイを有効にする価値があるかどうかを評価するには、無負荷時と全負荷時の遅延の両方を測定し、CPU 全体がシェーピング作業を処理できるかどうかを測定する必要があります。
translation_key: friendlywrt-sqm-loaded-latency
slug: friendlywrt-sqm-loaded-latency
lang: ja
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

SQM の目標の 1 つは、負荷がかかった状態でのキュー遅延を制御することです。 NanoPi ゲートウェイを有効にする価値があるかどうかを評価するには、無負荷時と全負荷時の遅延の両方を測定し、CPU 全体がシェーピング作業を処理できるかどうかを測定する必要があります。

## 固定測定パス

制御可能なテスト エンドポイントを選択し、バックグラウンド送信がない場合の往復遅延を記録し、アップロードとダウンロードの負荷をそれぞれ作成します。同じエンドポイントとレートで繰り返し、遅延分布、ジッター、音声エクスペリエンスを比較します。外部速度テストのランキングを 1 回確認しただけでは、リモートの混雑を排除することは困難です。

## 測定レートから開始点を設定します

使用する SQM ドキュメントと回線タイプに応じてシェーピング レートを設定し、プロトコル オーバーヘッドに注意して徐々に調整します。アップロードのボトルネックがオペレーター側にある場合、シェーピングの場所とレートは、キューをローカルで制御可能な場所に移動できるかどうかに影響します。 CPU が飽和状態になると、新たなボトルネックが発生する可能性もあります。

## ユーザーのニーズに基づいて構成を決定します

ビデオ会議プロジェクトでは、低遅延のために少量のピーク帯域幅を犠牲にしても構わない場合があります。夜間バックアップでは、完了時間をより重視します。 2 つの状態のベースライン データと特定のキュー設定は保持され、NanoPi または ArmSoM ハードウェアを後で交換して公平に再テストすることができます。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [OpenWrt intelligent queue management](https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm)
- [FriendlyELEC NanoPi R6S マニュアル](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [SQM Scripts official project](https://github.com/tohojo/sqm-scripts)

## 関連する記事

- [NanoPi のデュアル WAN でケーブルを抜く試験の次に確認すべきこと](/ja/articles/nanopi-dual-wan-upstream-health/)
- [NanoPi R4S でルーターと監視を併用する際のメモリの見極め方](/ja/articles/friendlyelec-r4s-service-memory-sizing/)
