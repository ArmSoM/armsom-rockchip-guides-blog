---
title: 小型 NAS に NanoPi R6C と R6S のどちらを選ぶか、ストレージと LAN で比較する
description: NanoPi R6C と R6S は両方ともエッジ ゲートウェイの候補としてリストされることがよくあります。
excerpt: NanoPi R6C と R6S は両方ともエッジ ゲートウェイの候補としてリストされることがよくあります。 R6C にはオンボード M.2 NVMe、2.5GbE 1 つ、ギガビット ネットワーク ポート 1 つが搭載されており、R6S には 2.5GbE 2 つとギガビット ネットワーク ポート 1 つが備わっています。データが保存される場所と、それがルーティングとディスク交換の両方を担当するかどうかを説明することによってのみ、どちらかを選択した理由、または ArmSoM Sige7 に切り替えた理由を説明できます。
translation_key: friendlyelec-r6c-r6s-storage-trade
slug: friendlyelec-r6c-r6s-storage-trade
lang: ja
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

R6C にはオンボード M.2 NVMe、2.5GbE 1 つ、ギガビット ネットワーク ポート 1 つが搭載されており、R6S には 2.5GbE 2 つとギガビット ネットワーク ポート 1 つが備わっています。データが保存される場所と、それがルーティングとディスク交換の両方を担当するかどうかを説明することによってのみ、どちらかを選択した理由、または ArmSoM Sige7 に切り替えた理由を説明できます。

## 完全なデータ パスから比較

2 つの公式マニュアルを比較し、クライアント、スイッチ、ボード側のネットワーク ポート、ストレージ インターフェイス、およびハードディスクを描画します。 R6C はオンボード M.2 NVMe ソリューションを中心に検討できますが、R6S の複数のネットワーク ポートはネットワーク領域での分業を検討するのに適しています。外部ディスクを接続する場合は、ブリッジボックスと電源も含めてください。

## 互いに干渉する 2 つのタスクを設計する

1 人のクライアントに大きなファイルをバックアップさせ、もう 1 人のクライアントに写真を閲覧させ、カタログの応答を記録させます。デバイスがルーターとしても機能する場合は、転送遅延とディスク タスクが同時に悪化するかどうかを観察します。単一ファイルのレプリケーションでは、この種の混合負荷を処理できません。

## 修理費もお見逃しなく

ディスクを分解するためにマザーボードを取り外す必要があるかどうか、システムディスクが損傷した場合でもデータを読み取ることができるかどうか、およびスペアディスクの共有を復元する手順を確認します。シャーシ、冷却、および回復の訓練を予算に織り込み、それを実際の Sige7 構成と比較します。

## R6C と R6S の間のハードウェアのトレードオフ

| エントリ | NanoPi R6C | NanoPi R6S |
| --- | --- | --- |
| 正式にリストされたイーサネット | 2.5GbE 1 ポートとギガビット Ethernet 1 ポート | 2.5GbE 2 ポートとギガビット Ethernet 1 ポート |
| 設計時に最初に確認してください | オンボード M.2 NVMe および固定ディスク容量 | 必要な 3 番目のネットワーク セグメントとデータ ディスク アクセス |
| 共有承認 | ディスクの交換と共有の復元 | ネットワークとストレージが同時にサービスを提供 |

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [FriendlyELEC NanoPi R6C マニュアル](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6C)
- [FriendlyELEC NanoPi R6S マニュアル](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)

## 関連する記事

- [Raspberry Pi 5 と ArmSoM Sige7 で考える、2 ドライブ NAS の配線](/ja/articles/pi5-sige7-nas-wiring/)
- [NanoPi R5S の M.2 SSD をプロトコル・長さ・実装スペースから選ぶ](/ja/articles/friendlyelec-r5s-nvme-length-bus/)
