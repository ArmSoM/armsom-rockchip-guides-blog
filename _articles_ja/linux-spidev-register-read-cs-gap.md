---
title: Linux SPI でチップ ID が 0xFF になるときの CS 波形の読み方
description: Sige7 に接続したセンサーに正しいコマンドを送っても、全ビットが 1 になることがあります。固定 ID を読み、通信の区切りとサンプリングの問題を切り分けます。
excerpt: Sige7 に接続したセンサーに正しいコマンドを送っても、全ビットが 1 になることがあります。固定 ID を読み、通信の区切りとサンプリングの問題を切り分けます。
translation_key: linux-spidev-register-read-cs-gap
slug: linux-spidev-register-read-cs-gap
lang: ja
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Sige7
- CM5
tags:
- SPI
- spidev
- CS
image: /assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp
social_image: /assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp
social_image_alt: 命令から応答に移る間も CS を有効に保ちます。
---

## 仕様書から期待波形を描く

ここでは CS が Low で有効になり、1 バイトの命令の直後にダミークロックなしで 1 バイトの応答が返ると仮定します。CS の立ち下がりでトリガーし、CS、SCLK、MOSI、MISO を記録します。16 クロックが一つの Low 区間に収まるか確認します。命令、モード、待ち時間はセンサーごとに異なります。

## 二つの転送をまとめる

Linux の spidev は別々の `write()` と `read()` の間で CS を解除します。この時点で命令を破棄するセンサーもあります。下の関数は速度、モード、8 ビット幅を設定済みのファイル記述子を使います。`cs_change` を 0 に保ち、`SPI_IOC_MESSAGE(2)` に二つの転送を渡します。

```c
#include <linux/spi/spidev.h>
#include <stdint.h>
#include <sys/ioctl.h>

int read_id(int fd, uint8_t cmd, uint8_t *id)
{
    struct spi_ioc_transfer x[2] = {0};
    x[0].tx_buf = (uintptr_t)&cmd;
    x[0].len = 1;
    x[1].rx_buf = (uintptr_t)id;
    x[1].len = 1;
    int n = ioctl(fd, SPI_IOC_MESSAGE(2), x);
    return n == 2 ? 0 : -1;
}
```

![命令から応答に移る間も CS を有効に保ちます。](/assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp)

*命令から応答に移る間も CS を有効に保ちます。*

## 8 クロック目と 9 クロック目の間を見る

同じ周波数で再測定し、短い High パルスが消えて ID が一致したら波形を保存します。MISO が High のままなら電源、選択先、読み出しビットを確認します。低速でのみ改善するときはサンプリングの余裕を測ります。

ダミークロックが 8 個必要なら、仕様で指定された 1 バイトを送る転送を間に挿入し、`SPI_IOC_MESSAGE(3)` を使います。CS 有効期間は 24 クロックになり、成功判定も 3 バイトに変更します。

**戻り値が 2 なら成功ですか？**

転送バイト数だけが分かります。変動するリビジョンビットをマスクし、固定ビットを仕様書と照合します。

## 技術資料と関連記事

- Rockchip · Linux SPI V3.8.0 · RK-KF-YF-020 · p. 6, 9–10, 18
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 ハードウェア資料](https://docs.armsom.org/armsom-sige7)
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 ハードウェア資料](https://docs.armsom.org/armsom-cm5)
- [RockchipLinux SPI開発者ガイド: マスター/スレーブ、ドライバーとパフォーマンス](/ja/articles/144-rockchip-linux-spi/)
- [Linux · SPI userspace API](https://docs.kernel.org/spi/spidev.html)
