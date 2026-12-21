---
title: Orange Pi のシリアル計測で通信復旧後の再送によるデータ重複を防ぐ
description: Orange Pi コレクターが ArmSoM Forge1 に移行されると、多くの場合、シリアル ポート プロトコルの保持が容易になります。
excerpt: Orange Pi コレクターが ArmSoM Forge1 に移行されると、多くの場合、シリアル ポート プロトコルの保持が容易になります。難しいのは、ネットワークが切断された後に履歴曲線を復元する方法です。まず各サンプリング レコードの一意の識別子を決定し、次にローカル キューとサーバー側の確認を設計して、重複ポイントやセグメントの欠落を回避します。
translation_key: orange-pi-serial-dashboard-offline-cache
slug: orange-pi-serial-dashboard-offline-cache
lang: ja
date: '2026-12-03'
author: ArmSoM
category: industrial
products:
- Forge1
tags:
- Orange Pi
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

難しいのは、ネットワークが切断された後に履歴曲線を復元する方法です。まず各サンプリング レコードの一意の識別子を決定し、次にローカル キューとサーバー側の確認を設計して、重複ポイントやセグメントの欠落を回避します。

## サンプルの同一性を経過時間に依存しないようにする

機器番号、サンプリングシーケンス番号、収集時間を記録します。デバイスに初めて電源を入れたときに時刻が調整されていない場合、タイムスタンプがジャンプする可能性があります。 「同じ時間は重複を意味する」に単純に依存すると、有効なデータが失われます。また、シリアル番号が再起動後にどのように継続されるか、またセッション ID を組み合わせることで区別できることも明確にする必要があります。

## Simulate the most repeatable moments

サーバーはレコードのバッチを書き込みましたが、意図的に確認をコレクターに送り返しません。コレクターは回復後に同じバッチを再試行します。サーバーは一意の識別子に基づいて重複を識別する必要があり、ローカル キューは明確な確認を受信した後にのみ対応するレコードをリサイクルする必要があります。

## ストレージ制限を計算します

容量は、各レコードの実際のディスク サイズ、サンプリング周波数、最長切断時間に基づいて見積もられ、インデックス オーバーヘッドが確保されます。受付中に、送信側とサーバーのレコード数を比較し、ネットワークが切断される前後の最初と最後のシリアル番号をランダムにチェックして、曲線の連続性の証拠を確認します。

## ボードの技術資料

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-forge1) · [Forge1 · 製品ページ](https://www.armsom.org/product-page/forge1)
- [Orange Pi公式システム構築倉庫](https://github.com/orangepi-xunlong/orangepi-build)
- [SQLite トランザクション セマンティクス](https://www.sqlite.org/lang_transaction.html)

## 関連する記事

- [Rockchip 端末のログが eMMC に書き込む 1 日の量を見積もる](/ja/articles/rockchip-emmc-log-write-budget/)
- [FriendlyELEC ゲートウェイの DHCP をオフィスネットワークから分離して試す](/ja/articles/friendlywrt-dhcp-second-router-isolated-test/)
