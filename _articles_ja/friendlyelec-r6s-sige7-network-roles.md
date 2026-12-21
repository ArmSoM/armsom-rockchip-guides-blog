---
title: NanoPi R6S と ArmSoM Sige7 をゲートウェイに使うとき、3 番目の LAN ポートは何に役立つか
description: FriendlyELEC NanoPi R6S は、2 つの 2.5GbE ネットワーク ポートと 1 つのギガビット ネットワーク ポートを提供します。
excerpt: FriendlyELEC NanoPi R6S は、2 つの 2.5GbE ネットワーク ポートと 1 つのギガビット ネットワーク ポートを提供します。 Sige7 のデュアル 2.5GbE では、別のレイアウトが可能です。モデルを選択するときは、まず WAN、業務 LAN、保守ネットワークに応じて役割を割り当て、その後 3 番目の物理ポートが価値があるかどうかを判断します。
translation_key: friendlyelec-r6s-sige7-network-roles
slug: friendlyelec-r6s-sige7-network-roles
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

Sige7 のデュアル 2.5GbE では、別のレイアウトが可能です。モデルを選択するときは、まず WAN、業務 LAN、保守ネットワークに応じて役割を割り当て、その後 3 番目の物理ポートが価値があるかどうかを判断します。

## 保守シナリオからトポロジーを描画

業務ネットワークに影響を与えずにメンテナンスノートを接続する必要がある場合、独立した管理ポートにより現場での配線変更を軽減できます。キャビネット内に管理可能なスイッチがある場合は、管理とビジネスを異なる VLAN に分割することも検討できますが、スイッチとゲートウェイの両端の構成は一貫している必要があり、ローカルの回復方法は維持される必要があります。

## 2 つのデバイスがそれぞれ同じビジネスを実行します

端末にビジネス トラフィックの転送中にログをアップロードしてローカル ストレージを処理させ、各ポートの実際のネゴシエーション レート、エラー、遅延を記録します。回線速度の公称値から、ファイアウォール、キュー、共有ストレージを通過する実際のスループットは推定されません。

## 注文書はシステム境界に書き込まれます

ボード、スイッチ、ケーブル、管理ポートの配置、およびネットワークが切断されたときのメンテナンス作業をリストします。リモート サイトで最も困難な問題が担当者が到着した後のアクセスである場合、3 番目の物理ポートによってもたらされる価値は、操作手順を減らすことで説明できます。

## プロジェクトリソースごとの 2 つの候補の比較

| プロジェクト | フレンドリーELEC NanoPi R6S | ArmSoM Sige7 |
| --- | --- | --- |
| 有線ポート | 2 つの 2.5GbE と 1 つのギガビット | 2.5GbE 2 基 |
| 独立した管理パス | 3 番目の物理ポートを計画可能 | スイッチ VLAN またはローカル コンソールを評価する機能 |
| 受け入れのための重要なポイント | 3 ポートの役割とシャーシの注釈 | デュアルポートの負荷と管理の回復 |

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [FriendlyELEC NanoPi R6S マニュアル](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [ユーザー事例：Sige7 で構築するモジュール式ポータブル NAS「ArmSoMNAS」](https://blog.armsom.org/ja/articles/armsomnas-sige7-portable-nas/)

## 関連する記事

- [小型 NAS に NanoPi R6C と R6S のどちらを選ぶか、ストレージと LAN で比較する](/ja/articles/friendlyelec-r6c-r6s-storage-trade/)
- [NanoPi の LAN1 はどのインターフェースか、リンク変化から対応表を作る](/ja/articles/nanopi-lan-port-physical-map/)
