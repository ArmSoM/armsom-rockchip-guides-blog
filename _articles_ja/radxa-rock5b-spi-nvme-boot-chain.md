---
title: Radxa ROCK 5B を NVMe から起動するときの SPI ブートローダーの役割
description: Radxaによって公式に説明されたROCK 5B独立NVMeブートソリューションでは、SPI NORがブートプログラムを保存し、SSDがシステムを保存します。
excerpt: Radxaによって公式に説明されたROCK 5B独立NVMeブートソリューションでは、SPI NORがブートプログラムを保存し、SSDがシステムを保存します。 SSD に適切なイメージを書き込むことは、話の一部にすぎません。 「NVMeから起動できない」と判断する場合は、まずブートチェーンがどこで停止しているかを見つける必要があります。
translation_key: radxa-rock5b-spi-nvme-boot-chain
slug: radxa-rock5b-spi-nvme-boot-chain
lang: ja
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

SSD に適切なイメージを書き込むことは、話の一部にすぎません。 「NVMeから起動できない」と判断する場合は、まずブートチェーンがどこで停止しているかを見つける必要があります。

## シリアルポートに 2 つの質問に答えてもらいましょう

コールド ブートして、初期ブートが表示されるかどうか、および NVMe デバイスを検出できるかどうかを確認します。 SD カードを使用して Linux に入った後に SSD が表示される場合は、このオペレーティング環境がそれにアクセスできることを意味します。これは、SPI のブートローダーがこのディスクから起動できることを証明するものではありません。

## 各段落の出典をマークします

ブート プログラムのバージョン、カーネル ソース、ルート パーティションの場所、および正確なディスク モデルを記録します。カードは起動できるがカードを取り外すことができない場合は、まずブート プログラムがカードから借用されているか、ルート パーティションもカードから取得されているかを確認してください。スタートアップ プログラムを交換する前に、製造元の説明書と利用可能なリカバリ メディアを保管しておく必要があります。

## この経験を伝える方法

同じブート チェーン図は他の RK3588 ボードにも描画できますが、SPI 構成、ツール、およびイメージは対応する製造元から取得する必要があります。 Sige7 がどのソリューションを使用するかは、独自のボード タイプの起動手順に従って検証する必要があります。

## カードの挿入とカードの取り出しは別々に記録されます

| テストステータス | 最も有益な事実 |
| --- | --- |
| カードのコールド スタート | ブートの提供者とルート パーティションの出所 |
| NVMe コールド ブートのみをインストールする | 早期ブートでディスクを見つけることができますか? |
| Linux が実行中です | 現在のシステムはどの NVMe を列挙できますか? |
| 停電復旧 | やはり所定の組み合わせから開始するかどうか |

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Radxa ROCK 5B 公式FAQ](https://docs.radxa.com/en/rock5/rock5b/faq)
- [Rockchip ブート ファームウェアとツール](https://github.com/rockchip-linux/rkbin)

## 関連する記事

- [SD から SSD に複製した Orange Pi が実際に使っているルートディスクを調べる](/ja/articles/orange-pi-cloned-ssd-root-uuid/)
- [Radxa ROCK 5B が SD から起動しないときの Maskrom と Loader の見分け方](/ja/articles/radxa-maskrom-loader-enumeration/)
