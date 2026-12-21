---
title: 現場データ収集用に NanoPi ゲートウェイと ArmSoM ボードを選び分ける
description: The factory needs a "small computer with a network", maybe to forward two network segments, or to connect to field instruments, cache data and upload it.前者はリンク数と転送に重点を置き、後者は物理バス、配線、安全なシャットダウンと回復もチェックします。
excerpt: The factory needs a "small computer with a network", maybe to forward two network segments, or to connect to field instruments, cache data and upload it.前者はリンク数と転送に重点を置き、後者は物理バス、配線、安全なシャットダウンと回復もチェックします。まず、配信タスクを実証可能なアクションに書き込むことから始めます。
translation_key: nanopi-router-or-sbc-acceptance
slug: nanopi-router-or-sbc-acceptance
lang: ja
date: '2026-12-03'
author: ArmSoM
category: industrial
products:
- Forge1
tags:
- FriendlyELEC
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

まず、配信タスクを実証可能なアクションに書き込むことから始めます。

## 実際のデータを使用して選択範囲を実行します

メーターを RS-485 経由でポーリングする必要があると仮定します。トランシーバー、終端、配線距離、およびソフトウェア プロトコルをリストし、候補ボードが必要なインターフェイスを直接提供するか、または外部アダプターが必要かどうかを確認します。ネットワーク転送を得意とするNanoPiと、オンサイト制御を得意とするForge1を同じタスクリストで比較できます。

## 3 つの障害の合格条件を設定します

メーターを切断すると、制限された速度でアドレスを再試行して報告します。ネットワークが切断されてもローカル キャッシュを継続します。再開する場合は、重複を避けて順番に送信してください。 3 つのシナリオに対して現実的な許容時間とデータ損失の制限を設定し、通常のデータのデモンストレーションを行うのではなく、1 つずつテストします。

## 購入者に機械全体の価格を確認させます

ボード、電源、シャーシ、端子、拡張モジュール、組み立ておよびメンテナンス時間をリストします。プロジェクトで隔離または特定の環境評価が必要な場合は、どの部分とどの証拠がそれを満たすかを特定します。最後に、渡されたタスクとコストに基づいてモデルを選択します。モデル名には特定の意味が与えられます。

## 調達問題を証拠として実装する

| 調達の問題 | 合格資料 |
| --- | --- |
| 港は十分ですか? | 上流、管理、計測用の完全な配線図 |
| オフラインにすると記録は失われますか? | 再送後の切断時間とシリアル番号の照合 |
| 現場で修理してもらえるのでしょうか？ | スタンバイマシンの復旧時間とリスト |
| キャビネットの設置に適していますか? | 配線、電気要件、および熱試験記録 |

## ボードの技術資料

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-forge1) · [Forge1 · 製品ページ](https://www.armsom.org/product-page/forge1)
- [FriendlyELEC NanoPi R6S マニュアル](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [ArmSoM Forge1 対 Raspberry Pi および Jetson Nano: 最初に産業用インターフェイスを選択する](https://blog.armsom.org/ja/articles/020-forge1-industrial-boundary/)

## 関連する記事

- [NanoPi R6S と ArmSoM Sige7 をゲートウェイに使うとき、3 番目の LAN ポートは何に役立つか](/ja/articles/friendlyelec-r6s-sige7-network-roles/)
- [Orange Pi のシリアル計測で通信復旧後の再送によるデータ重複を防ぐ](/ja/articles/orange-pi-serial-dashboard-offline-cache/)
