---
title: Rockchip が起動ロゴで止まったときシリアルログから停止段階を特定する
description: 同じ静的ブート イメージが複数のブート ステージをカバーする場合があります。
excerpt: 同じ静的ブート イメージが複数のブート ステージをカバーする場合があります。画像を変更した後、Rockchip ボードがロゴ画面で停止したら、まず電源投入時からの完全なシリアル ポート レコードを保存し、最後の識別可能な情報にマークを付けます。これは、静止写真が表示された場合にブートローダーを変更するよりも効果的です。
translation_key: rockchip-bootchain-stage-evidence
slug: rockchip-bootchain-stage-evidence
lang: ja
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- CM5
tags:
- Rockchip
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

画像を変更した後、Rockchip ボードがロゴ画面で停止したら、まず電源投入時からの完全なシリアル ポート レコードを保存し、最後の識別可能な情報にマークを付けます。これは、静止写真が表示された場合にブートローダーを変更するよりも効果的です。

## 3 つのジャンクションを特定します

最も早いロードとメモリの初期化、U-Boot のスタートアップ構成の読み取り、カーネルのルート ファイル システムのマウントには、それぞれ異なる証拠が必要です。カーネル検出ストレージがすでに表示されている場合は、まずルート パーティション ID とドライバーを確認してください。全く出力がない場合でも、レベル、ボーレート、配線を確認してください。

## 開始条件を 1 つだけ変更します

入手可能な元のメディアを保管し、同じ電源とシリアル ポート ラインを使用して、メーカーがリリースした完全なイメージをテストして、正確なボード タイプを確認します。ボードのリビジョン番号、ブート メディア、およびイメージ検証値を記録します。異なるプラットフォーム上でロードするコンポーネントのファイル名が似ている場合でも、リリースの組み合わせに従ってアクセスする必要があります。

## 質問用紙には何を添付しますか?

完全なコールド スタート ログ、最終成功マイルストーン、失敗した構成、および制御構成が添付されています。最後の行だけが傍受されると、以前に発生したクロック、ストレージ、またはデバイス ツリーのアラームが見逃される可能性があり、保守者がそれらを再現することが困難になります。

## ボードの技術資料

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-cm5) · [CM5 · 製品ページ](https://www.armsom.org/cm5)
- [Rockchip ブート ファームウェアとツール](https://github.com/rockchip-linux/rkbin)
- [ArmSoM × Armbian：イメージ選択から最初の Linux プロジェクトへ](https://blog.armsom.org/ja/articles/armsom-armbian-getting-started/)

## 関連する記事

- [SD カード交換後の Orange Pi が rootfs を見つけられないときのログの読み方](/ja/articles/orange-pi-sd-boot-rootfs-panic/)
- [Radxa ROCK 5B を NVMe から起動するときの SPI ブートローダーの役割](/ja/articles/radxa-rock5b-spi-nvme-boot-chain/)
