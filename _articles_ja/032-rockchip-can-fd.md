---
title: 'Rockchip CAN FD: DTS、SocketCAN、BRS、および TDC ガイド'
description: 完全なRockchipはFDガイド:RK3576のドライバー、装置木、SocketCAN FDの命令、トラブルシューティング、ビットタイミングおよびループ遅れTDCの組み立て。
translation_key: 032-rockchip-can-fd
slug: 032-rockchip-can-fd
lang: ja
date: '2026-10-15'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products:
- Sige5
- CM5
- AIM5
tags:
- CANFD
- ソケットCAN
- RK3576
- BRS
- TDC
keywords: ArmSoMのRockchipはFD RK3576のソケットCAN BRS TDCできます
excerpt: RK3576はRockchipCAN FD開発者ガイドV1.3.0からのFDのドライバー、DTS、SocketCAN、BRSおよびTDCの参照をできます。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip CAN FD: DTS、SocketCAN、BRS、および TDC ガイド

これは、ソースサポートのRK3576 / RK3506 / RV1126B家族のためのプラットフォームリファレンスです。 ArmSoMではSige5、CM5およびAIM5 (RK3576)と関連しているかもしれませんが、それはボードレベルのCAN FDインターフェイスを確立しません。 回路図、トランシーバー、ピンマックス、終了、クロック、リリースされた6.1 BSPを確認します。 ArmSoM ハードウェアテストは行いません。

ソースベースライン: *Rockchip CAN FD 開発者ガイド*、RK-KF-YF-162、V1.3.0、2025-04-08。改訂履歴が別のページを占めるため、中国語のソースは 9 ページ、英語のソースは 11 ページあります。技術的な内容が揃っています。どちらにも独立した技術数値は含まれていません。表紙/法律資料、対象読者、改訂履歴は省略されています。 [編集後記](/docs/rockchip-can-fd/EDITORIAL-NOTES.md)。

## 1. . CAN FDドライバー {#1-can-fd-driver}

### 1.1 ドライバーファイルとDTS {#11-driver-file-and-dts}

```text
drivers/net/can/rockchip/rk3576_canfd.c
```

```dts
interrupts = <GIC_SPI 121 IRQ_TYPE_LEVEL_HIGH>;
clocks = <&cru CLK_CAN0>, <&cru HCLK_CAN0>;
clock-names = "baudclk", "apb_pclk";
resets = <&cru SRST_CAN0>, <&cru SRST_H_CAN0>;
reset-names = "can", "can-apb";

&can0 {
    assigned-clocks = <&cru CLK_CAN0>;
    assigned-clock-rates = <200000000>;
    pinctrl-names = "default";
    pinctrl-0 = <&can0m0_pins>;
    status = "okay";
};
```

変換完了後に割り込みが発生します。 Clock プロパティはクロックを切り替え、reset プロパティはバスをリセットします。 CAN-H/CAN-L IOMUX を CAN 機能用に構成します。

```dts
&can0 { rockchip,rx-max-data = <4>; };
&can0 { rockchip,auto-retx-cnt = <100>; };
&can0 {
    dmas = <&dmac0 20>;
    dma-names = "rx";
};
```

クラシック CAN フレームの場合、`<4>` は 8 個の RX バイト サポートを許可し、64 個の RX FIFO エントリを与えます。 CAN FD フレームは `<18>` (RX バイト サポート 64) を使用し、14 個の FIFO フレームを与えることができます。省略すると、TX の再試行は無制限になります。 `1` ～ `0xffff` は再試行を制限します。 RX DMA はオプションです。両方の DMA プロパティを削除して無効にします。

### 1.2 カーネルとテストツール {#12-kernel-and-test-tools}

```text
+CONFIG_CAN=y
+CONFIG_CANFD_RK3576=y
BR2_PACKAGE_CAN_UTILS=y
BR2_PACKAGE_IPROUTE2=y
```

`canutils` には、`canconfig`、`candump`、`canecho`、`cansend`、`cansequence` が含まれます。 BusyBox `ip` ではなく、完全な `iproute2` を使用してください。

### 1.3 設定、送信、受信 {#13-configure-send-and-receive}

```sh
ifconfig -a
ip link set can0 down
ip link set can0 type can bitrate 1000000 dbitrate 3000000 fd on
ip -details link show can0
ip link set can0 up

# CAN FD standard and extended data frames
cansend can0 123##1DEADBEEF
cansend can0 00000123##1DEADBEEF
candump can0 &
```

最初のレートは調停セグメント (ここでは 1 Mbit/s) です。 `dbitrate` はデータセグメント (ここでは 3 Mbit/s) です。

### 1.4 一般的な CAN/CAN FD コマンド {#14-common-cancan-fd-commands}

```sh
ip link set can0 down
ip link set can0 type can bitrate 500000 sample-point 0.8 dbitrate 2000000 dsample-point 0.8 fd on
ip -details -statistics link show can0
ip link set can0 up
echo 4096 > /sys/class/net/can0/tx_queue_len
candump can0 &

# Classic CAN: extended, standard, remote-standard, remote-extended
cangen can0 -g 1 -e -I i -L i -D r
cangen can0 -g 1 -I i -L i -D r
cangen can0 -g 1 -R -I i -L i -D r
cangen can0 -g 1 -e -R -I i -L i -D r

# CAN FD without bitrate switching: extended then standard
cangen can0 -g 1 -e -f -I i -L i -D i
cangen can0 -g 1 -e -f -I r -L i -D r
cangen can0 -g 1 -f -I i -L i -D i
cangen can0 -g 1 -f -I r -L i -D r

# CAN FD BRS: extended then standard
cangen can0 -g 1 -e -f -b -I i -L i -D i
cangen can0 -g 1 -e -f -b -I r -L i -D r
cangen can0 -g 1 -f -b -I i -L i -D i
cangen can0 -g 1 -f -b -I r -L i -D r
```

## 2. . トラブルシューティング {#2-troubleshooting}

### 2.1 送受信ができない {#21-cannot-send-or-receive}

```sh
ip link set can0 down
ip link set can0 type can bitrate 500000 sample-point 0.8 dbitrate 2000000 dsample-point 0.8 fd on loopback on
ip -details -statistics link show can0
ip link set can0 up
echo 4096 > /sys/class/net/can0/tx_queue_len
candump can0 &
```

ループバックによって `candump` が送信されたフレームを受信できる場合は、IOMUX、配線、120 Ω 終端、およびトランシーバーを検査します。断続的な障害の場合は、`ip -details -statistics link show can0` を使用して実際のレートを確認し、ネットワーク全体でサンプル ポイントの一貫性を保ちます。

## 3. . ビットレートとサンプリングポイント {#3-bit-rate-and-sampling-point}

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

`brq`、`tseg1`、および `tseg2` はターゲット CAN `BITTIMING` レジスタにあります。一致する TRM/BSP のすべてのフィールド制限を確認します。

## 4. . 速度の変動およびTDC {#4-speed-variation-and-tdc}

情報源は、5 Mbit/s を超える速度は不安定になる可能性があると警告しています。 TDC を設定する前にループ遅延を測定します。

```sh
io -4 0x2ac00108 0x80
cansend 001#aaaaaaaa
io -4 0x2ac00110
```

`0x2ac00110` から読み取られた値がループ遅延です。次に、TDC を設定します。

```sh
io -4 0x2ac00108 0x19
```

`tdc_offset` を測定されたループ遅延の半分に設定し、`tdc_enable` を有効にします。ターゲットの TRM CANFD `RKCAN_FD_TDC` レジスタを参照し、`rk3576_canfd_set_bittiming()` の `tdc` 設定の最終値を実装します。可変速 CAN FD ネットワークではサンプリング ポイントの一貫性を維持しないと、BRS ビットの受信が失敗する可能性があります。

```sh
ip link set can0 type can bitrate 500000 sample-point 0.8 dbitrate 2000000 dsample-point 0.8 fd on
```
{% endraw %}
