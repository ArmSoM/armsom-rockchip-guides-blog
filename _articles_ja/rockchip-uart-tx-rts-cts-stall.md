---
title: UART で受信はできても送信できないときの RTS、CTS とフロー制御
description: Sige3 で送信キューにデータを入れても TX が動かない場合、相手が送信を許可しているかを先に調べます。
excerpt: Sige3 で送信キューにデータを入れても TX が動かない場合、相手が送信を許可しているかを先に調べます。
translation_key: rockchip-uart-tx-rts-cts-stall
slug: rockchip-uart-tx-rts-cts-stall
lang: ja
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- UART
- RTS
- CTS
image: /assets/fae-engineering-20261218/rockchip-uart-tx-rts-cts-stall-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-uart-tx-rts-cts-stall-en.webp
social_image_alt: 相互に送信を許可するために制御線を交差接続します。
---

## 信号の向きを確認する

自機の TX は相手の RX、自機の CTS は相手の RTS に接続します。逆方向、共通 GND、論理電圧も確認します。TX と RX だけのモジュールは CTS を返せません。両端の設定を仕様に合わせ、信号線を電源に直結しないでください。

## 端子設定とソフト設定を分ける

デバイスツリーで RTS と CTS を割り当て、アプリが termios の `CRTSCTS` を有効にします。`/dev/ttyS4` はコンソールと競合しない実際のポートに置き換えます。初期化後の `stty` で `crtscts` の前にマイナスがあれば無効です。

```bash
dev=/dev/ttyS4
stty -F "$dev" -a
cat /proc/cmdline
cat /proc/tty/driver/serial
```

![相互に送信を許可するために制御線を交差接続します。](/assets/fae-engineering-20261218/rockchip-uart-tx-rts-cts-stall-en.webp)

*相互に送信を許可するために制御線を交差接続します。*

## 送信許可が戻る瞬間を見る

相手機器で受信を一時停止して再開し、CTS と TX を記録します。資料の例は Low で送信許可です。送信中の 1 バイトが完了してから止まる場合があります。再開しない場合はキュー、端子グループ、レベル変換器の方向を調べます。

ポートを開くと制御線が変化する場合があります。リセットに関係する場合は別のプロセスで開かずに、動作中のアプリ内で設定を読み取ります。

**再起動で設定が戻るのはなぜですか？**

アプリがポートを開くたびに設定を書き換える場合があります。設定直後に値を読み戻します。Linux 4.4 と 4.19 の例は使用中の BSP と照合してください。

## 技術資料と関連記事

- Rockchip · UART Developer Guide V1.3.0 · RK-KF-YF-088 · p. 4, 7, 12–13
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 ハードウェア資料](https://docs.armsom.org/armsom-sige3)
- [RockchipLinux UART:シリアルポート、コンソール、DMA、フローコントロール](/ja/articles/155-rockchip-linux-uart/)
- [Linux · CRTSCTS](https://man7.org/linux/man-pages/man3/termios.3.html)
