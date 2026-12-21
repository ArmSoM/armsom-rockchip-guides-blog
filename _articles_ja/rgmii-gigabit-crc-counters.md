---
title: "RK3568 の RGMII はギガビットでリンクするのにパケットが落ちる。どちらの CRC を見るか"
description: "MAC や PHY の遅延設定を変える前に、同じ転送中に両端の受信カウンターがどれだけ増えたかを比較します。"
excerpt: "MAC や PHY の遅延設定を変える前に、同じ転送中に両端の受信カウンターがどれだけ増えたかを比較します。"
translation_key: "rgmii-gigabit-crc-counters"
slug: "rgmii-gigabit-crc-counters"
lang: "ja"
date: "2026-12-08"
author: "ArmSoM"
category: "interfaces"
products: []
tags: ["RK3568", "RGMII", "Ethernet", "PHY"]
image: "/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp"
social_image: "/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp"
social_image_alt: "Rockchip RGMII 資料の TXC/TXD タイミング波形例"
---

RK3568 の Ethernet ポートが 1000 Mb/s 全二重を示していても、大きなファイルの転送が滞る場合があります。リンク速度は PHY と対向機器が合意した通信モードです。負荷時の品質は、同じ転送中にそれぞれの受信側で増えたエラー数から調べます。

## 同じ時間帯の差分を測る

テスト網の対向機器を固定します。`ip -br link` で使用するインターフェースを特定し、以下の `eth0` を置き換えます。既知のファイル転送または通常の帯域試験の前後で出力を保存し、方向、所要時間、リンク速度、対向ポートのカウンターを記録します。

```bash
ethtool eth0
ip -s link show dev eth0
ethtool -S eth0 | grep -Ei 'crc|fcs|align|drop|miss|fifo'
```

カウンター名と提供項目はドライバーによって違います。`rx_crc_errors` が表示されない場合は、その名前の統計が提供されていません。全出力を残してドライバーの定義を確認します。再起動やドライバーのリセットでカウンターが初期化されると差分は使えません。 [Linux ネットワーク統計](https://docs.kernel.org/networking/statistics.html)

## どちらで増えたかに応じて試験を選ぶ

| 増えた項目 | 次の確認 |
| --- | --- |
| ボードの受信 CRC | 正常確認済みの短いケーブルと別の対向ポートに替え、同じ方向で試験する。 |
| ボード送信時に対向ポートの受信 FCS | 対向側の記録を保存し、同じポートで別のボードを試す。 |
| CRC は変わらずソフトウェアのドロップやキューあふれが増える | CPU、キュー、バッファサイズ、負荷を確認する。 |
| ギガビット時または温度上昇後だけエラーが出る | 電源とケーブルを固定して再現し、タイミングと信号品質を確認する。 |

## RGMII の遅延をどこで加えるかを確認する

![Rockchip RGMII 資料の TXC/TXD タイミング波形例](/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp)

MAC、PHY、基板配線のクロック経路を方向別にたどります。PHY のストラップとレジスター、Linux の `phy-mode`、Rockchip MAC の遅延設定を確認します。`rgmii-id`、`rgmii-rxid`、`rgmii-txid` は PHY 側の遅延の担当方向が異なります。実際のドライバーがどう実装しているかを確認してください。元の設定を保存し、基板向けの手順で遅延の有効範囲を調べ、同じ負荷と温度条件で再試験します。 [Linux カーネルの PHY 資料](https://docs.kernel.org/networking/phy.html) · [Rockchip RGMII 遅延範囲の測定例](/ja/articles/066-rockchip-rgmii-delayline/)
