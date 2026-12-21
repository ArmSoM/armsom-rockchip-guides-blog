---
title: Rockchip UART の高速受信で欠落と読み取り遅延を見分ける
description: Forge1 のゲートウェイが半フレームしか受け取れなくても、次の読み取り結果まで残します。1 回の受信長だけでは欠落を判定できません。
excerpt: Forge1 のゲートウェイが半フレームしか受け取れなくても、次の読み取り結果まで残します。1 回の受信長だけでは欠落を判定できません。
translation_key: rockchip-uart-rx-burst-loss
slug: rockchip-uart-rx-burst-loss
lang: ja
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Forge1
tags:
- UART
- 8N1
- FIFO
image: /assets/fae-engineering-20261218/rockchip-uart-rx-burst-loss-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-uart-rx-burst-loss-en.webp
social_image_alt: 2 回の短い読み取りを合わせると連番がそろいます。
---

## テストフレームに連番を付ける

未使用の通信ポートから連番、長さ、チェックサム付きのフレームを送り、送信ログ、RX 端子の波形、解析前の生データを比較します。末尾の未完成部分を次回に持ち越し、規定の長さで組み立てます。同じポートを読む別のプロセスがないことも確認します。

## 停止中の到着量を見積もる

8N1 の連続送信では 1 バイトに 10 ビット必要です。1.5 Mbaud でログ書き込みが 20 ms 続くと約 3000 バイトが到着します。複数のバッファで受けるため、この値だけで FIFO の深さは決まりません。例では 2 回分を連結すると全番号がそろいます。

```text
8N1         1 + 8 + 1 = 10 bit
115200      11520 B/s × 0.020 s = 230.4 B
1500000    150000 B/s × 0.020 s = 3000 B

TX          40  41  42  43  44
RX          40  41  42  43  44
read #1     40  41
read #2             42  43  44
```

![2 回の短い読み取りを合わせると連番がそろいます。](/assets/fae-engineering-20261218/rockchip-uart-rx-burst-loss-en.webp)

*2 回の短い読み取りを合わせると連番がそろいます。*

## どこで最初に欠けるか

RX ですでに欠けていれば送信側と配線を調べます。生データで初めて欠けるなら試験前後のオーバーラン数と競合する読み手を確認します。生データが完全なら区切りを変えて解析器に再入力します。

統計を取得できる環境では試験前後の `/proc/tty/driver/serial` を保存し、対象ポートの rx、oe、fe の増分を比べます。項目がない場合はエラーなしとは判断せず、波形と生ログを残します。

**低速で改善すればバッファ不足ですか？**

信号の余裕も変わります。元の速度でディスク書き込みを別スレッドに移し、欠番と最長読み取り間隔を比較します。

## 技術資料と関連記事

- Rockchip · UART FAQ V1.0.0 · RK-PC-YF-164 · p. 10–13
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 ハードウェア資料](https://docs.armsom.org/armsom-forge1)
- [Rockchip UARTのよくある質問: ボードレート、ピン、インタールプト、DMAおよびブート診断](/ja/articles/156-rockchip-uart-faq/)
- [Linux · termios(3)](https://man7.org/linux/man-pages/man3/termios.3.html)
