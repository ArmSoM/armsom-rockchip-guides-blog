---
title: SGMII と 1000BASE-X の設定が違っても ping が通るのはなぜか
description: MAC と PHY の間のシリアル区間とインバンド状態の解釈を両端から確認します。
excerpt: MAC と PHY の間のシリアル区間とインバンド状態の解釈を両端から確認します。
translation_key: sgmii-1000base-x-inband-status
slug: sgmii-1000base-x-inband-status
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: storage
products: []
tags:
- SGMII
- 1000BASE-X
- PCS
image: /assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp
social_image: /assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp
social_image_alt: 同じシンボルレートでも制御ワードの解釈が異なる二つの PCS モード
---

## 調べる区間を図に書く

SoC の MAC、PCS、外付け PHY、ケーブルを回路図で区別します。千兆モードの両方式は 1.25 GBd、8b/10b で動作することがあります。銅線側が 1 Gb/s と表示されても、ホスト側の方式までは分かりません。

## 制御ワードの意味を比べる

SGMII は PHY から MAC へリンク、速度、デュプレックスなどの状態を通知します。1000BASE-X の交渉フィールドはデュプレックスやポーズ能力などを表し、意味付けが異なります。解釈が違っても一部のパケットは届き、状態表示やフロー制御だけが食い違う場合があります。

```bash
ip -br link
ethtool eth0
ip -s link show dev eth0
```

![同じシンボルレートでも制御ワードの解釈が異なる二つの PCS モード](/assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp)

## 両端の記録をそろえる

部品型番、接続方式、インバンド設定、対向側の交渉結果を控えます。対応する条件でリンクを切り替え、前後の MAC と PHY の状態・カウンターを照合します。あるポートの ethtool 出力と内部 PCS の設定は別々に確認します。

ドライバーが `ethtool -S eth0` に対応していれば、リンク状態の変化前後でカウンターを保存し、増分を比較します。名称はドライバーに依存するので、そのカウンターが MAC、PCS、PHY のどこに属するかを確認します。

## 技術資料と関連記事

- [Linux · PHY Abstraction Layer](https://docs.kernel.org/networking/phy.html)
- [Linux · phylink](https://docs.kernel.org/networking/sfp-phylink.html)
- [Rockchip GMAC モード構成: RGMII、RMII、SGMII、および QSGMII](/ja/articles/065-rockchip-gmac-mode-configuration/)
