---
title: Raspberry Pi 5 と ArmSoM Sige7 で考える、2 ドライブ NAS の配線
description: システム ディスク、データ ディスク、有線ネットワークを同時に接続するには、購入リストにアダプター ボード、電源コード、および固定具を含める必要があります。
excerpt: システム ディスク、データ ディスク、有線ネットワークを同時に接続するには、購入リストにアダプター ボード、電源コード、および固定具を含める必要があります。 Raspberry Pi 5 の PCIe 拡張パスは、Sige7 ボードの M.2 インターフェイスとは異なり、2 つの構成のシャーシスペース、ケーブル接続、およびメンテナンス要件も変わります。
translation_key: pi5-sige7-nas-wiring
slug: pi5-sige7-nas-wiring
lang: ja
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Raspberry Pi 5 の PCIe 拡張パスは、Sige7 ボードの M.2 インターフェイスとは異なり、2 つの構成のシャーシスペース、ケーブル接続、およびメンテナンス要件も変わります。

## 3 つのパスに沿って棚卸を行う

ブート メディアから CPU、データ ディスクからホスト、ネットワーク ポートからスイッチまでのパスを描画します。図上の USB ブリッジ、PCIe アダプター ボード、共有アップリンク ポートを丸で囲みます。 2 つのディスクが同じ USB ハブを通過する場合、それぞれが単一ディスクのテストを実行できたとしても、同時に動作する二重ディスクのテストを補う必要があります。

## 無視されやすい帯域幅アカウント

ギガビット ネットワークを例にとると、1 Gbit/s を 8 で割った値は 125 MB/s です。実際のファイル転送にもプロトコルのオーバーヘッドがかかります。ギガビット クライアントが 1 つしかない場合は、より高速なディスクに追加料金を支払うかどうかを決定する前に、ネットワークと小さなファイルへのアクセスを考慮してください。デュアルクライアントまたはローカルのディスク間レプリケーションは、別の実験です。

## ディスクを交換するためのスペースを残しておきます

ディスク ラックを個別に分解できるかどうか、停電後に元のデータ ボリュームを特定できるかどうか、システム ディスクが損傷した後に構成を復元する方法を判断します。 ArmSoMNAS の Sige7 ケースは、マシン全体のレイアウトを観察するのに適しており、最終的なスループットは独自のディスク、電源、ネットワークを使用して測定する必要があります。

## ダブルディスクNASは購入時別途価格となります。

| パーツ | Raspberry Pi 5 ソリューション | ArmSoM Sige7 ソリューション |
| --- | --- | --- |
| システムとスタートアップ | 明示的なブートメディアとコストの計算 | 選択したイメージがサポートするブートメディアを確認します |
| 最初の NVMe | PCIe アダプター ボードとケーブルが含まれます | オンボードの M.2 ディスクの長さと固定具を確認してください |
| 2枚目のプレート | ブリッジボックスと電源を確認してください | 実際に利用可能なポートと電源を確認する |
| シャーシ | HATとハードディスクのクリア高さを確認する | トレイの背面と底板との隙間を確認してください |

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Raspberry Pi 5 製品仕様](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [ユーザー事例：Sige7 で構築するモジュール式ポータブル NAS「ArmSoMNAS」](https://blog.armsom.org/ja/articles/armsomnas-sige7-portable-nas/)

## 関連する記事

- [小型 NAS に NanoPi R6C と R6S のどちらを選ぶか、ストレージと LAN で比較する](/ja/articles/friendlyelec-r6c-r6s-storage-trade/)
- [Orange Pi NAS で写真一覧だけ遅いとき Sige7 への移行前に測ること](/ja/articles/orange-pi-smb-fast-big-slow-small/)
