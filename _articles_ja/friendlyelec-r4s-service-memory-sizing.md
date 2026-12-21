---
title: NanoPi R4S でルーターと監視を併用する際のメモリの見極め方
description: データパケットの転送、トラフィック履歴の記録、監視ウェブページの実行は、メモリとストレージにさまざまな負荷をかけます。
excerpt: データパケットの転送、トラフィック履歴の記録、監視ウェブページの実行は、メモリとストレージにさまざまな負荷をかけます。 NanoPi R4S または ArmSoM でハイブリッド サービスを評価する場合は、まずデバイスの特定のメモリ構成、ログ保持期間、接続サイズに注目し、次に「インストールできるプラグインの数」について検討します。
translation_key: friendlyelec-r4s-service-memory-sizing
slug: friendlyelec-r4s-service-memory-sizing
lang: ja
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Sige5
tags:
- FriendlyELEC
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

NanoPi R4S または ArmSoM でハイブリッド サービスを評価する場合は、まずデバイスの特定のメモリ構成、ログ保持期間、接続サイズに注目し、次に「インストールできるプラグインの数」について検討します。

## 3つの瞬間の状態を把握する

起動後、ビジネスのピーク後、および長期稼働後に、MemAvailable、プロセス メモリ、およびカーネル ログをそれぞれ記録します。 Linux はキャッシュに空きメモリを使用します。空き値が低いだけでは、空き値が不足しているかどうかを判断することはできません。ロード終了後にメモリを回復できるかどうか、および再利用圧力があるかどうかに注意してください。

## プラグインを 1 つずつ追加していきます

まず純粋なルーティング ベースラインを検証し、次にインジケーターの収集を有効にし、最後に履歴クエリとグラフィック ページを有効にします。同じビジネス トラフィックを使用して、管理ページの読み込み、転送遅延、メモリのピークを比較します。長期履歴クエリのみがスタックしている場合は、最初にサンプリングと保持の戦略を調整します。

## サービスをいつ廃止するかを決定する

ゲートウェイのメモリが不足すると、サイト全体に影響が及びます。可観測性の負荷変動が転送負荷よりはるかに大きい場合は、長期ストレージを別のデバイスに移動して、ゲートウェイが短期間のバッファリングのみを保持し、購入時に 2 つの容量部分が別々に計算されるようにすることができます。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [FriendlyELEC NanoPi R4S マニュアル](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R4S)
- [Linux カーネル プレッシャー インジケーター PSI](https://docs.kernel.org/accounting/psi.html)

## 関連する記事

- [Rockchip のビルドが次第に遅くなる原因を温度・メモリ・ストレージで切り分ける](/ja/articles/rockchip-build-slowdown-thermal-io/)
- [FriendlyWrt の SQM で最大速度が下がっても通話が安定する理由](/ja/articles/friendlywrt-sqm-loaded-latency/)
