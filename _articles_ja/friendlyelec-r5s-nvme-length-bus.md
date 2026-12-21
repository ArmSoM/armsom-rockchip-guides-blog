---
title: NanoPi R5S の M.2 SSD をプロトコル・長さ・実装スペースから選ぶ
description: M.2 はフォームファクター仕様の一部であり、スロットの写真のみに基づいてディスクが使用可能かどうかを判断することはできません。
excerpt: M.2 はフォームファクター仕様の一部であり、スロットの写真のみに基づいてディスクが使用可能かどうかを判断することはできません。 NanoPi R5S にストレージを追加する場合は、まずボードの対応するスロット プロトコルの改訂バージョン、サポートされるサイズ、固定位置を確認し、次にディスクの材質情報を確認します。 ArmSoM への移行には検討も必要です。
translation_key: friendlyelec-r5s-nvme-length-bus
slug: friendlyelec-r5s-nvme-length-bus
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

NanoPi R5S にストレージを追加する場合は、まずボードの対応するスロット プロトコルの改訂バージョン、サポートされるサイズ、固定位置を確認し、次にディスクの材質情報を確認します。 ArmSoM への移行には検討も必要です。

## M.2とNVMeを別々に入力します

互換性テーブルには、キーの位置、バスプロトコル、ディスクの長さ、ネジ穴、片面または両面、放熱マージンがそれぞれ書き込まれます。 M.2 SATA と PCIe NVMe は、見た目は似ていますが、コントローラーが異なります。ボード側の PCIe 機能によってもネゴシエーション結果が制限されるため、ディスク パッケージ上のシーケンシャル速度は参考値としてのみ使用できます。

## まず本人確認を行ってから、ビジネスをインストールしてください

既存の利用可能なシステムから開始し、PCIe とブロックデバイスのリストを読み取り、ディスクモデルとリンクステータスを確認します。新しいディスクにファイル システムがない場合、そのディスクは自動的に共有ディレクトリにはなりません。まず、操作するテストディスクの同一性を確認し、元の業務データの独立したバックアップを保管してください。

## シャットダウンと電源オンを再テストします

最終シャーシで典型的な読み取りおよび書き込み負荷を実行し、温度と異常を記録する。正常にシャットダウンして電源を切り、ディスクが安定して認識されることを確認します。ホット リスタートが表示され、コールド リスタートが時々表示されない場合は、電源とタイミングをさらにチェックする必要があります。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [FriendlyELEC NanoPi R5S マニュアル](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R5S)
- [Linux カーネル PCI デバイス インターフェイス](https://docs.kernel.org/PCI/sysfs-pci.html)

## 関連する記事

- [RK3588 で NVMe と SATA を併用できるか回路図から確かめる](/ja/articles/rk3588-combo-phy-concurrency/)
- [Radxa ROCK 5B を NVMe から起動するときの SPI ブートローダーの役割](/ja/articles/radxa-rock5b-spi-nvme-boot-chain/)
