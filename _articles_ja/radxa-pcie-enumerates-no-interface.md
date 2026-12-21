---
title: Radxa で PCIe ネットワークカードが lspci に出てもインターフェースがないとき
description: PCIe バスはデバイス ID を読み取ることができますが、これはリンクが部分的な列挙を完了したことを証明するだけです。
excerpt: PCIe バスはデバイス ID を読み取ることができますが、これはリンクが部分的な列挙を完了したことを証明するだけです。 Linux がネットワーク インターフェイスを生成するには、デバイスをサポートするドライバーも正常にバインドされ、初期化される必要があります。 ROCK または ArmSoM 拡張ネットワーク カードが表示されない場合は、まずデバイスとドライバーの証拠を 2 セット保持します。
translation_key: radxa-pcie-enumerates-no-interface
slug: radxa-pcie-enumerates-no-interface
lang: ja
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Linux がネットワーク インターフェイスを生成するには、デバイスをサポートするドライバーも正常にバインドされ、初期化される必要があります。 ROCK または ArmSoM 拡張ネットワーク カードが表示されない場合は、まずデバイスとドライバーの証拠を 2 セット保持します。

## バインディング関係をチェックする

lspci -nnk を使用して、デバイス ID とベンダー ID、候補カーネル モジュール、および使用される実際のドライバーを記録します。次に、ip -br link を使用して、異なる名前のインターフェイスが生成されているかどうかを確認します。ドライバーが見つからない場合は、現在のイメージのカーネル構成とモジュールのバージョンに基づいてトラブルシューティングを行ってください。バインドされている場合は、初期化ログとファームウェア要求を確認してください。

## 移動中のインターフェースのみを除外します

コンテナまたは仮想ネットワークを実行しているデバイスでは、インターフェイスが他のネットワーク名前空間に割り当てられている可能性があります。まずクリーンなシステム上の新しいネットワーク カードを特定し、次にビジネス構成を復元します。また、「インターフェイスなし」と「インターフェイスは存在するがネットワーク ケーブルが接続されていない」も区別します。

## 速度と長期安定性を確認

正常であることがわかっているケーブルとスイッチを接続し、ネゴシエートされたレート、エラー数、および長期的な送信結果を読み取ります。出荷時にボードのタイプ、ネットワーク カードのチップ ID、ドライバーおよびカーネルのバージョンを記録して、同じ名前の小売ネットワーク カードを後で交換するための基礎とします。

## PCIe ネットワーク カードとドライバーを確認してください

~~~sh
lspci -nnk
ip -br link
journalctl -k -b
~~~

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Radxa ROCK 5A の PCIe E Key インターフェイス](https://docs.radxa.com/en/rock5/rock5a/getting-started/interface-usage/pcie-e-key)
- [Linux カーネル PCI デバイス インターフェイス](https://docs.kernel.org/PCI/sysfs-pci.html)

## 関連する記事

- [Radxa ROCK 5A に合う M.2 E Key 無線モジュールの選び方](/ja/articles/radxa-rock5a-m2-e-key-wifi/)
- [NanoPi R5S の M.2 SSD をプロトコル・長さ・実装スペースから選ぶ](/ja/articles/friendlyelec-r5s-nvme-length-bus/)
