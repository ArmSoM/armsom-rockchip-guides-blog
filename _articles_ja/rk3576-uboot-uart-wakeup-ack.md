---
title: RK3576 が電源オフ後に UART で応答しても起動しない理由
description: Sige5 や CM5 の設計では、まず受信側を特定します。低消費電力の MCU はメイン CPU を待機させたまま状態照会に応答できます。
excerpt: Sige5 や CM5 の設計では、まず受信側を特定します。低消費電力の MCU はメイン CPU を待機させたまま状態照会に応答できます。
translation_key: rk3576-uboot-uart-wakeup-ack
slug: rk3576-uboot-uart-wakeup-ack
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: linux
products:
- Sige5
- CM5
tags:
- RK3576
- U-Boot
- UART
image: /assets/fae-engineering-20261214/rk3576-uboot-uart-wakeup-ack-en.webp
social_image: /assets/fae-engineering-20261214/rk3576-uboot-uart-wakeup-ack-en.webp
social_image_alt: 受信、応答、起動の三つに分けてログを読みます。
---

## どの段階で待機しているか

コールドブートからログを取り、完全な電源断、U-Boot での待機、Linux のサスペンドを区別します。資料の RK3576 構成は Linux 6.1 または Android 14 向けで、MCU ファームウェア、BL31、U-Boot の対応が必要です。BSP のブランチとパッチを確認します。

## 受信端子まで電源を追う

UART0 または UART1 で選んだ端子からコネクタまでを追い、待機時の IO 電源を確認します。参考構成では GPIO0 の PMUIO を保持します。`VDD_LOGIC_S0` が供給する `SYS_SRAM` と `OSC_1V8` に関わる 24 MHz クロックも確認します。通常時の通信だけでは待機時の状態は分かりません。

```bash
grep -nEi 'MCU Version|cmdsize|acksize|wakeup\?|mmc' boot-uart.log
```

```text
index:0   cmdsize:10   acksize:8    wakeup? no
index:1   cmdsize:8    acksize:10   wakeup? yes
```

![受信、応答、起動の三つに分けてログを読みます。](/assets/fae-engineering-20261214/rk3576-uboot-uart-wakeup-ack-en.webp)

*受信、応答、起動の三つに分けてログを読みます。*

## 二つのコマンドを比較する

同じポートと通信速度で定義済みの状態照会、次に起動要求を送ります。番号ごとに `cmdsize`、`acksize`、`wakeup?` を確認します。照会に応答しても no なら待機が続きます。起動要求で yes の規則に一致し、続いてブートログが出るか調べます。

図の 2 行目は 8 バイトを想定しています。端末が ASCII 8 文字に CR と LF を加えると 10 バイトです。末尾を 16 進表示で確認します。起動時の一覧から分かるのは設定内容です。受信は応答と後続ログで確認します。

**一致後に eMMC で停止したら？**

最初の読み出しエラーを保存し、復帰時のストレージ電源とスリープモードに応じた `RKPM_SLP_FROM_UBOOT` を確認します。

## 技術資料と関連記事

- Rockchip Developer Guide U-Boot Wakeup V1.0.3 · RK-KF-YF-E07 · p. 2–5, 10–11, 16–17
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 ハードウェア資料](https://docs.armsom.org/armsom-sige5)
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 ハードウェア資料](https://docs.armsom.org/armsom-cm5)
- [RK3576システムサスペンド:パワーモード、DTSおよびウェイクアップ](/ja/articles/153-rockchip-rk3576-suspend/)
