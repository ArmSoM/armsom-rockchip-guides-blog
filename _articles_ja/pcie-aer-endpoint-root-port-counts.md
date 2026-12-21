---
title: PCIe のルートポートとエンドポイントの AER カウンターは足してよいか
description: リンクの問題を診断するときは、各観測点で二回の差を取り、何を数えたかを区別します。
excerpt: リンクの問題を診断するときは、各観測点で二回の差を取り、何を数えたかを区別します。
translation_key: pcie-aer-endpoint-root-port-counts
slug: pcie-aer-endpoint-root-port-counts
lang: ja
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: storage
products: []
tags:
- PCIe
- AER
- Linux
image: /assets/engineering-notes-d-20261208/pcie-aer-endpoint-root-port-counts-en.webp
social_image: /assets/engineering-notes-d-20261208/pcie-aer-endpoint-root-port-counts-en.webp
social_image_alt: 両方の増分は 3 で、同じエラー通知が双方に含まれる場合があります。
---

## 接続関係を記録する

lspci -t で対象エンドポイントと上流ルートポートを特定し、両方の PCI アドレスと同じ枝にある他の機器を控えます。Linux が統計を公開していれば、機器側の aer_dev_correctable とポート側の aer_rootport_total_err_cor を別々に読みます。

## 二つの差分を読む

例えば端点の Receiver Error が 2 から 5、ルートポートが受けた訂正可能エラー通知が 8 から 11 なら、差はいずれも 3 です。下流の報告が上流の受信数にも入ることがあります。足して六つの独立した障害とは判断できず、パケット損失率にも換算できません。

![両方の増分は 3 で、同じエラー通知が双方に含まれる場合があります。](/assets/engineering-notes-d-20261208/pcie-aer-endpoint-root-port-counts-en.webp)

*両方の増分は 3 で、同じエラー通知が双方に含まれる場合があります。*

```bash
lspci -t
ep=/sys/bus/pci/devices/0000:01:00.0
rp=/sys/bus/pci/devices/0000:00:01.0
cat "$ep/aer_dev_correctable"
cat "$rp/aer_rootport_total_err_cor"
```

## 調査範囲を狭める

同じ起動中に、同じ長さのアイドル区間と負荷区間を採取します。名前、アドレス、リンク速度と幅、同時刻のカーネルログをそろえます。ポート側だけ増えたら配下の全機器と通知元を確認します。ファイルがなければ値は不明として扱います。

個別のエラー名を残します。端点の Receiver Error とポート上の全訂正可能通知では対象が異なるため、引き算で報告漏れの数を求めることはできません。

**一つのルートポートの下に端点が二つある場合は？**

両方をアイドルにして基準値を取り、次に A だけ、続いて B だけに負荷をかけます。各区間の開始と終了で、ルートポートと両端点の値を記録します。A の区間だけで繰り返し増えるなら、その分岐とログから調べます。

## 技術資料と関連記事

- [Linux · PCIe AER](https://docs.kernel.org/PCI/pcieaer-howto.html)
- [Linux · AER counter ABI](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-bus-pci-devices-aer_stats)
- [RockchipPCIeパフォーマンス:DMA、バー、インタールプト、NVMeテストとバスチューニング](/ja/articles/111-rockchip-pcie-performance/)
