---
title: どの LAN ポートが送信中？ iperf3 で Rockchip GMAC を切り分ける
description: 2 ポートの Sige5 や Sige7 では、まず実際の経路を確かめます。基板を iperf3 クライアントに固定し、逆方向オプションだけを変えて 2 回測ります。
excerpt: 2 ポートの Sige5 や Sige7 では、まず実際の経路を確かめます。基板を iperf3 クライアントに固定し、逆方向オプションだけを変えて 2 回測ります。
translation_key: rockchip-gmac-iperf3-tx-rx-signal-quality
slug: rockchip-gmac-iperf3-tx-rx-signal-quality
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products:
- Sige5
- Sige7
tags:
- GMAC
- iperf3
- RGMII
image: /assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp
social_image: /assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp
social_image_alt: 矢印は主データの向きです。信号品質は別に測ります。
---

## ケーブルから制御回路まで追う

対象ポートを 1 個ずつ接続し、相手、ケーブル、スイッチ経路を固定します。経路、デバイス名、リンク速度、ドライバを調べ、例のアドレスと `eth0` を置き換えます。回路図で外部 RGMII PHY を使う GMAC と独立 NIC を区別します。測定点が異なります。

```bash
ip route get 192.0.2.10
ethtool -i eth0
ethtool eth0
ip -s link show dev eth0
```

## データを送る側を確認する

PC でサーバーを起動します。通常は基板が主データを送信し、`-R` では受信します。各測定の前後で両端のパケット、エラー、破棄数の差を記録します。TCP の確認応答は逆方向に流れるため両側のバイト数が増えます。

**PC**

```bash
iperf3 -s
```

**ArmSoM**

```bash
ip -s link show dev eth0
iperf3 -c 192.0.2.10 -i 1 -t 30
ip -s link show dev eth0
iperf3 -c 192.0.2.10 -i 1 -t 30 -R
ip -s link show dev eth0
```

![矢印は主データの向きです。信号品質は別に測ります。](/assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp)

*矢印は主データの向きです。信号品質は別に測ります。*

## 次にどこを測るか

送信だけ遅い場合は良品ケーブルを試し、CPU、キュー、相手の受信カウンタを見ます。RGMII なら PHY へは TXC/TXD、逆は RXC/RXD です。再現性を確かめてから PHY 別の電気試験に進みます。

両方が eth1 を通っているのに `eth0` を記録すると、破棄数がゼロでも対象の状態は分かりません。経路表示の dev でポート、src でローカルアドレスを確認します。

**速度が十分なら信号品質も合格？**

その負荷での性能は分かります。電気評価には速度に応じた PHY 試験モード、治具、測定記録が必要です。

## 技術資料と関連記事

- Rockchip Developer Guide GMAC Ethernet SQ Test V1.0.0 · RK-KF-YF-130 · p. 4–5, 9–12
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 ハードウェア資料](https://docs.armsom.org/armsom-sige5)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 ハードウェア資料](https://docs.armsom.org/armsom-sige7)
- [Rockchip Linux GMAC: 完全な PHY、MAC アドレス、PTP および TX/RX デバッグ ガイド](/ja/articles/063-rockchip-linux-gmac/)
- [ESnet · iperf3](https://software.es.net/iperf/invoking.html)
