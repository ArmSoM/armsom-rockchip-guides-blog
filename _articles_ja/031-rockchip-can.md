---
title: 'Rockchip CAN: ドライバー、デバイス ツリー、および SocketCAN ガイド'
description: '完全な Rockchip CAN ガイド: ドライバーの選択、DTS プロパティ、カーネル構成、SocketCAN コマンド、トラブルシューティング、およびビット タイミングの公式。'
translation_key: 031-rockchip-can
slug: 031-rockchip-can
lang: ja
date: '2026-10-15'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products:
- Sige7
- Sige5
- CM5
- AIM7
- AIM5
tags:
- CAN
- ソケットCAN
- デバイスツリー
- Rockchip
- RK3576
keywords: ArmSoMのRockchipはソケットCAN RK3576 RK3588装置木できます
excerpt: Rockchip CAN Developer Guide V1.3.0 からのドライバー、デバイス ツリー、SocketCAN テスト、およびビット タイミング リファレンス。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip CAN: ドライバー、デバイス ツリー、および SocketCAN ガイド

これはプラットフォームに関するリファレンスであり、すべての ArmSoM ボードが CAN コネクタを公開している、またはすぐに使用できるトランシーバーを備えているという主張ではありません。 Sige7/AIM7 は RK3588 を使用します。 Sige5/CM5/AIM5はRK3576を使用します。ボードの回路図、pinmux、トランシーバーの電源/スタンバイ配線、リリースされた BSP と正確に一致させてください。ソースには、RK3588 の場合はカーネル 5.10、RK3576 の場合は 6.1 がリストされています。特定の ArmSoM イメージを認定するものではありません。 ArmSoM ハードウェア テストは実行されませんでした。

ソースベースライン: *Rockchip CAN 開発者ガイド*、RK-KF-YF-C44、V1.3.0、2025-10-09。付属の中国語と英語のファイルはどちらも 9 ページで、独立した技術図は含まれていません。したがって、数値は抽出されませんでした。表紙/法律資料、対象読者、改訂履歴は意図的に省略されています。 [編集後記](/docs/rockchip-can/EDITORIAL-NOTES.md)。

## 1. . CAN ドライバー {#1-can-driver}

### 1.1 ドライバーファイル {#11-driver-files}

| SoC | ドライバーファイル |
| --- | --- |
| RV1126/RV1109 | `drivers/net/can/rockchip/rockchip_can.c` |
| RK3568/RK3588 | `drivers/net/can/rockchip/rk3568_can.c` |
| RK3562 | `drivers/net/can/rockchip/rk3562_can.c` |
| RK3576/RK3506/RV1126B | `drivers/net/can/rockchip/rk3576_can.c` |

### 1.2 DTS ノードの構成 {#12-dts-node-configuration}

```dts
interrupts = <GIC_SPI 100 IRQ_TYPE_LEVEL_HIGH>;

assigned-clocks = <&cru CLK_CAN>;
assigned-clock-rates = <200000000>;
clocks = <&cru CLK_CAN>, <&cru PCLK_CAN>;
clock-names = "baudclk", "apb_pclk";

&can {
    pinctrl-names = "default";
    pinctrl-0 = <&canm0_pins>;
    status = "okay";
};
```

変換が完了すると割り込みが生成されます。情報源では、信号の安定性を高めるために、レート 1 Mbit/s の 300 MHz CAN クロックを推奨しています。 1 Mbit/s 未満では 200 MHz で十分です。レートを正確に分割できるように、可能な限りターゲット レートの偶数倍を選択します。

互換性文字列は、RV1126/RV1109 の場合は `"rockchip,can-1.0"`、RK3568 の場合は `"rockchip,rk3568-can-2.0"`、RK3588 の場合は `"rockchip,can-2.0"`、RK3562 の場合は `"rockchip,rk3562-can"`、RK3576/RK3506 の場合は `"rockchip,rk3576-can"`、およびRV1126B用`"rockchip,rv1126b-can"`。

```dts
&can0 { rockchip,rx-max-data = <4>; };
&can0 { rockchip,auto-retx-cnt = <100>; };
&can0 {
    dmas = <&dmac0 20>;
    dma-names = "rx";
};
```

`rx-max-data = <4>`は、古典的なCAN(RXバイトフィールドが8をサポート)に適しており、RX FIFOの深さを64で収穫します。 CAN FDフレームの場合、ソースは18(RXバイトサポート64)を使用し、14 FIFOフレームを収量します。 省略時に`auto-retx-cnt`のデフォルトは無制限に再試行します。 `1`から`0xffff`は、構成された境界線で再試行を停止します。 RX DMAはオプションです:DMAプロパティを削除して、それを回避します。 IMA 990-MA 設定はRV1126B-I-MA または CANMA または CANMA 機能をサポートしています。

### 1.3 カーネル構成 {#13-kernel-configuration}

**ネットワーク サポート → CAN バス サブシステム サポート → CAN デバイス ドライバー → Netlink サポート付きプラットフォーム CAN ドライバー** から Rockchip CAN コントローラーを有効にします。ソースは次のとおりです。

```text
CONFIG_CAN_RK3562=y
CONFIG_CAN_RK3576=y
```

関連する Kconfig 依存関係は `NET=y && CAN=y && CAN_DEV=y && ARCH_ROCKCHIP=y` です。

## 2. . CAN通信試験ツール {#2-can-communication-test-tools}

`canutils` は、`canconfig` (インターフェイス レート/モード)、`candump` (16 進数フレームの受信/印刷)、`canecho` (受信フレームの再送信)、`cansend` (フレームの送信)、および `cansequence` (増分値の送信/チェック) を提供します。完全な `iproute2` `ip` ユーティリティを使用します。BusyBox `ip` は CAN 操作をサポートしません。 Buildroot の場合、次を有効にします。

```text
BR2_PACKAGE_CAN_UTILS=y
BR2_PACKAGE_IPROUTE2=y
```

## 3. . 共通のコマンド・インタフェース {#3-common-command-interface}

```sh
# List devices
ifconfig -a

# Stop, configure 500 kbit/s, inspect, then start
ip link set can0 down
ip link set can0 type can bitrate 500000
ip -details -statistics link show can0
ip link set can0 up

# Standard data / remote frames
cansend can0 123#DEADBEEF
cansend can0 123#R

# Extended data / remote frames
cansend can0 00000123#12345678
cansend can0 00000123#R

# Receive
candump can0
```

## 4. . トラブルシューティング {#4-troubleshooting}

### 4.1 送受信ができない {#41-cannot-send-or-receive}

CAN の開始後にコントローラーのループバックを有効にします。実際の DTS CAN ベース アドレスを使用します。

```sh
io -4 0xfe580000 0x8415
```

`candump` が後続の `cansend` フレームをループバックで受信した場合、コントローラーは動作しています。次に、IOMUX、物理配線、120 オームの終端抵抗、およびトランシーバーを検査します。

### 4.2 断続的な障害 {#42-intermittent-failure}

実際に計算されたレートを確認し、不正確な場合は入力クロックを調整します。

```sh
ip -details -statistics link show can0
```

安定性を向上させるために、同じ CAN ネットワーク全体でサンプル ポイントの一貫性を保ちます。

## 5. .. ビットレートとサンプリングポイント計算 {#5-bit-rate-and-sampling-point-calculation}

ドライバーは入力クロックと要求されたレートから値を計算します。情報源が使用する CiA 推奨事項は次のとおりです。

```c
/* Use CiA recommended sample points */
if (bt->sample_point) {
    sample_point_nominal = bt->sample_point;
} else {
    if (bt->bitrate > 800000)
        sample_point_nominal = 750;
    else if (bt->bitrate > 500000)
        sample_point_nominal = 800;
    else
        sample_point_nominal = 875;
}
```

```text
BitRate = clk_can / (2 *(brq + 1) / ((tseg2 + 1) + (tseg1 + 1) + 1)
Sample = (1 + (tseg1 + 1)) / (1 + (tseg1 + 1) + (tseg2 + 1))
```

ターゲット SoC TRM の CAN `BITTIMING` レジスタで `brq`、`tseg1`、および `tseg2` を見つけます。 BSP を変更する前に、一致するカーネルと TRM に対して式と登録フィールド幅を確認してください。
{% endraw %}
