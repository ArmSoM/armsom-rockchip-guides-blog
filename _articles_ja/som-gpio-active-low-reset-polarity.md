---
title: GPIO の値は 1 なのに周辺機器がリセット中なのはなぜか
description: Linux の論理値とキャリア基板の RESET_N 測定点を対応付けます。
excerpt: Linux の論理値とキャリア基板の RESET_N 測定点を対応付けます。
translation_key: som-gpio-active-low-reset-polarity
slug: som-gpio-active-low-reset-polarity
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- GPIO
- SoM
- RESET_N
image: /assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp
social_image: /assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp
social_image_alt: アクティブ Low のリセット要求と解放に対応する端子レベル
---

## その 1 をどこで読んだか

ディスクリプター API の 1 は信号のアサートを意味します。active-low のリセットならドライバーがリセットを要求すると GPIO は Low になります。オシロの電圧、生の端子値、論理読み出し値を区別して記録します。

## 回路図を端から端までたどる

SoC 端子、インバーターやレベルシフター、周辺機器のリセット端子を確認します。基板リビジョンに対応するデバイスツリーの極性と照合します。両端で反転するなら中間回路を調べます。オープンドレインの解放時はプルアップとその電源にも注目します。

```bash
gpioinfo --version
gpioinfo --help
gpioinfo
```

![アクティブ Low のリセット要求と解放に対応する端子レベル](/assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp)

## 通常起動を観察する

gpioinfo でラインと所有者を確認し、通常起動時に周辺機器端でアサートと解放の時刻を測ります。解放が遅ければプルアップと電源シーケンスを調べます。ドライバーが使う線はそのままの状態で観測します。

オープンドレインのリセットが周辺機器の 1.8 V 電源にプルアップされていると、GPIO を解放しても電源の立ち上がりまでは端子が 0 V 付近に残ることがあります。電源とリセットを同時に観測すると順序が分かります。

## 技術資料と関連記事

- [Linux · GPIO Descriptor Consumer Interface](https://docs.kernel.org/driver-api/gpio/consumer.html)
- [libgpiod · gpioinfo](https://libgpiod.readthedocs.io/en/v2.3.1/gpioinfo.html)
- [Rockchip GPIO 開発者ガイド: カーネル、U-Boot、デバッグ、サスペンド、および割り込み](/ja/articles/068-rockchip-gpio/)
