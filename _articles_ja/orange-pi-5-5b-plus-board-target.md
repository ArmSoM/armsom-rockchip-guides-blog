---
title: Orange Pi 5・5B・5 Plus の実機に合う OS イメージを選ぶ
description: Orange Pi 5 シリーズのモデル接尾辞は、デバイス ツリーと周辺機器のサポートに関連しています。
excerpt: Orange Pi 5 シリーズのモデル接尾辞は、デバイス ツリーと周辺機器のサポートに関連しています。 5 と 5B は RK3588S を使用し、5 Plus は RK3588 を使用します。イメージを選択するときは、物理モデルから公式のボードレベルの構成を探す必要があります。 ArmSoM 上でアプリケーションを再利用したい場合は、独自のボード タイプに応じてシステムを再選択する必要もあります。
translation_key: orange-pi-5-5b-plus-board-target
slug: orange-pi-5-5b-plus-board-target
lang: ja
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

5 と 5B は RK3588S を使用し、5 Plus は RK3588 を使用します。イメージを選択するときは、物理モデルから公式のボードレベルの構成を探す必要があります。 ArmSoM 上でアプリケーションを再利用したい場合は、独自のボード タイプに応じてシステムを再選択する必要もあります。

## まず、正式な構成名を比較します

Orange Pi ビルド リポジトリは、orangepi5、orangepi5b、および orangepi5plus の構成ファイルをそれぞれ提供します。ボード上のシルク スクリーン、構成名、イメージのリリース手順を揃えます。在庫のパッケージに「Orange Pi 5 シリーズ」とのみ記載されている場合は、保管する前に、前面と背面、インターフェイスの位置、リビジョン番号の写真を撮ることができます。

## 移行リストの書き方

カメラ アプリケーションを例に挙げると、認識モデルのソース ファイル、テスト画像、ビジネス プログラムはボード全体で保持できます。 CSI 接続、センサー ドライバー、モデル コンパイル ターゲットを検証し、出力を個別に表示します。それらを別の列に書き込むことで、システムが正常に起動した後に何が残っているかを確認できます。

## ログインで受付は終了しません

まず、正しいモデルの公式イメージを起動し、プロジェクトで使用されるネットワーク ポート、ストレージ、ディスプレイを確認してから、アプリケーションをデプロイします。候補が Sige7 の場合は、同じビジネス受け入れユースケースを持ち込み、ボードレベルの接続とミラーリング情報を置き換えるだけです。

## 3 つの公式建設目標を比較する方法

| 物理モデル | アプリケーションプロセッサ | 正式な構成名 |
| --- | --- | --- |
| Orange Pi 5 | RK3588S | orangepi5.conf |
| Orange Pi 5B | RK3588S | orangepi5b.conf |
| Orange Pi 5 Plus | RK3588 | orangepi5plus.conf |

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Orange Pi 5 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)
- [Orange Pi 5B 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Orange Pi 5 Plus 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [Orange Pi 5 Plus のボード レベルのデバイス ツリー](https://github.com/orangepi-xunlong/linux-orangepi/blob/orange-pi-6.1-rk35xx/arch/arm64/boot/dts/rockchip/rk3588-orangepi-5-plus.dts)

## 関連する記事

- [orangepi-build のカスタムイメージでアプリとボード固有の変更を見分ける](/ja/articles/orange-pi-build-board-file-diff/)
- [Orange Pi Zero 3 の画像認識を RKNN に移すとき、既存コードのどこを残せるか](/ja/articles/orange-pi-zero3-h618-rknn-decision/)
