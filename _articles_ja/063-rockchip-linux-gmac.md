---
title: 'Rockchip Linux GMAC: 完全な PHY、MAC アドレス、PTP および TX/RX デバッグ ガイド'
description: GMAC/PHY ドライバー、DTS、レジスタ、MAC アドレス、ループバック、RGMII、LED、WOL、ジャンボ フレーム、PTP、障害分析をカバーする完全なリファレンス。
translation_key: 063-rockchip-linux-gmac
slug: 063-rockchip-linux-gmac
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- Rockchip
- GMAC
- イーサネット
- Linux
keywords: ArmSoM Rockchip GMAC イーサネット RGMII RMII PHY
excerpt: GMAC/PHY ドライバー、DTS、レジスタ、MAC アドレス、ループバック、RGMII、LED、WOL、ジャンボ フレーム、PTP、障害分析をカバーする完全なリファレンス。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux GMAC: 完全な PHY、MAC アドレス、PTP および TX/RX デバッグ ガイド

## ArmSoM の適用性 {#armsom-applicability}

これは Rockchip プラットフォームのリファレンスであり、ArmSoM ハードウェア テスト レポートではありません。適応するには、特定のボードのイーサネット インターフェイス、PHY、電源、リセット、IOMUX、基準クロック、およびターゲット SDK/BSP を確認する必要があります。すべての ArmSoM ボードでのサポートを確立するわけではありません。ハードウェア検証は実行されませんでした。すべてのソース ログ、スループット数値、タイミング結果はソースの例であり、ArmSoM の測定値ではありません。

このソースは、Linux 3.10 / 4.4 / 4.19 を搭載した Rockchip チップをカバーしています。 PDF はどちらも V1.0.0 で 12 ページです。中国語は中国語のオリジナルに従います。英語は英語の原文に従います。英語のテキスト全体をロシア語に翻訳します。中国語専用のハードウェア信号テスト セクションは、明確に帰属される補足として提供されます。どちらのソースにも技術的なイラストは含まれていません。

> ソースの警告: いくつかのクロック/RGMII 相互参照番号は矛盾しています。 Linux 3.10 のパスには、drivers/net ではなく driver/net と記載されています。 MTU 9000 と ping -s 9000 の関係については確認が必要です。 MDC/MDIO の切断と PC への直接接続に関するリンク診断の文言は曖昧です。それに基づいて MDC/MDIO ピンを PC のイーサネット ポートに配線しないでください。元の情報はレビューのために保存されます。

[編集メモ](/docs/rockchip-linux-gmac/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/)

## ソース製品の範囲 {#source-product-scope}

| チップセット | カーネルのバージョン |
| --- | --- |
| Rockchip | 3.10 / 4.4 / 4.19 |

<!-- source: EN PDF p3; unit 0 -->

## 1. . コードの場所 {#1---code-location}

<!-- source: EN PDF p3; unit 1 -->

主にイーサネット モジュールのハードウェア関連のドライバコードには、GMAC と PHY が含まれています。 PHY ドライバーは、一般的に普遍的な PHY ドライバーを使用します。特別なレジスタを変更する必要がある場合は、対応する PHY ドライバーを使用して、コードはドライバ/net/phy にあります。 さらに、RK322x/RK3328 は、内蔵 100M PHY チップが付属しています。

<!-- source: EN PDF p3; unit 2 -->

Linux 3.10 GMAC ドライバー コード driver/net/ethernet/rockchip/gmac/*

<!-- source: EN PDF p3; unit 3 -->

3.10 以降のバージョンのその他のカーネル GMAC ドライバー コード。GMAC ドライバー コードの場所は次のとおりです。

<!-- source: EN PDF p3; unit 4 -->

ドライバー/ネット/イーサネット/stmicro/stmmac/*

<!-- source: EN PDF p3; unit 5 -->

RK 内部 EPHY ドライバー コード drivers/net/phy/rockchip.c

<!-- source: EN PDF p3; unit 6 -->

## 2. . ツイート {#2---dts}

<!-- source: EN PDF p3; unit 7 -->

DTS 構成とは、以下を指します。

<!-- source: EN PDF p3; unit 8 -->

Documentation/devicetree/bindings/net/rockchip-dwmac.txt

<!-- source: EN PDF p4; unit 9 -->

```text
gmac: ethernet@ff290000 {
      compatible = "rockchip,rk3288-gmac";
      reg = <0xff290000 0x10000>;

      interrupts = <GIC_SPI 27 IRQ_TYPE_LEVEL_HIGH>;
      interrupt-names = "macirq";
      rockchip,grf = <&grf>;
      clocks = <&cru SCLK_MAC>,
           <&cru SCLK_MAC_RX>, <&cru SCLK_MAC_TX>,
           <&cru SCLK_MACREF>, <&cru SCLK_MACREF_OUT>,
           <&cru ACLK_GMAC>, <&cru PCLK_GMAC>;
      clock-names = "stmmaceth",
           "mac_clk_rx", "mac_clk_tx",
           "clk_mac_ref", "clk_mac_refout",
           "aclk_mac", "pclk_mac";
      phy-mode = "rgmii";

      pinctrl-names = "default";
      pinctrl-0 = <&rgmii_pins /*&rmii_pins*/>;

      clock_in_out = "input";
      snps,reset-gpio = <&gpio4 7 0>;
      snps,reset-active-low;
      snps,reset-delays-us = <0 10000 1000000>;

      assigned-clocks = <&cru SCLK_MAC>;
      assigned-clock-parents = <&ext_gmac>;
      tx_delay = <0x30>;
      rx_delay = <0x10>;


      status = "ok";
};
```

<!-- source: EN PDF p4; unit 10 -->

ボードレベルの構成では、次の部分に注意する必要があります。

<!-- source: EN PDF p4; unit 11 -->

phy-mode: 主に RMII モードと RGMII モードに分かれます

<!-- source: EN PDF p4; unit 12 -->

snps,reset-gpio: PHY のハードウェア リセット ピン

<!-- source: EN PDF p4; unit 13 -->

snps,reset-Delays-us: PHY のリセット タイミング。3 回は PHY のさまざまなステージのリセット タイミングを表し、PHY ごとに異なります。 snps,reset-active-low 属性が使用されている場合、その 3 つの時間が、Reset ピンが High にプルされ、Low にプルされて、再び High にプルされる時間を表すことを意味します。 snps,reset-active-high 属性が使用されている場合は、その逆になります。

<!-- source: EN PDF p4; unit 14 -->

phy-supply: PHY の電源が常時供給方式の場合は設定する必要はありません。それ以外の場合は、対応するレギュレータを設定する必要があります

<!-- source: EN PDF p4; unit 15 -->

クロック構成: この文書の第 3 章を参照してください。

<!-- source: EN PDF p4; unit 16 -->

pinctrl: 設定は RGMII と RMII モードとクロックモードの異なるので、ピンが出力クロックピンの場合、このピンの駆動強度は一般的に異なります。例えば、RMII モードでは、ref_clock ピンがクロックを出力すると、駆動強度もより大きいように構成されます。

<!-- source: EN PDF p4; unit 17 -->

tx_delay/rx_delay: この属性は、RGMIIモードの構成が必要です。このドキュメントでは、RGMII Delaylineの第8章を参照してください。

<!-- source: EN PDF p5; unit 18 -->

異なるチップの異なるモードではさまざまな構成があるため、別のドキュメント Rockchip_Developer_Guide_Linux_GMAC_Mode_Configuration_EN.pdf を参照してください。

<!-- source: EN PDF p5; unit 19 -->

## 3. . PHY の登録読書および執筆をデバッグする {#3---debugging-phy-register-read-and-write}

<!-- source: EN PDF p5; unit 20 -->

ドライバーは、レコードの読み込みと書き込みのためのインターフェイスを提供し、現在では異なるカーネルバージョンのインタフェースの2セットがあります。パス: /sys/bus/mdio_bus/devices/stmmac-0:00 は、STmmac-0:00 は PHY アドレスが 0 であることを示しています。

<!-- source: EN PDF p5; unit 21 -->

### 3.1 リナックス 3.10 {#31---linux-310}

<!-- source: EN PDF p5; unit 22 -->

```text
/sys/bus/mdio_bus/devices/stmmac-0:00/phy_reg
/sys/bus/mdio_bus/devices/stmmac-0:00/phy_regValue
```

<!-- source: EN PDF p5; unit 23 -->

書く

<!-- source: EN PDF p5; unit 24 -->

たとえば、Reg0 に 0xabcd を書き込むと、

<!-- source: EN PDF p5; unit 25 -->

```text
echo 0x00 > /sys/bus/mdio_bus/devices/stmmac-0:00/phy_reg
echo 0xabcd > /sys/bus/mdio_bus/devices/stmmac-0:00/phy_regValue
```

<!-- source: EN PDF p5; unit 26 -->

読む

<!-- source: EN PDF p5; unit 27 -->

たとえば、Reg0 の値を読み取るには

<!-- source: EN PDF p5; unit 28 -->

```text
echo 0x00 > /sys/bus/mdio_bus/devices/stmmac-0:00/phy_reg
cat /sys/bus/mdio_bus/devices/stmmac-0:00/phy_regValue
```

<!-- source: EN PDF p5; unit 29 -->

### 3.2 他のバージョン {#32---other-versions}

<!-- source: EN PDF p5; unit 30 -->

```text
/sys/bus/mdio_bus/devices/stmmac-0:00/phy_registers
```

<!-- source: EN PDF p5; unit 31 -->

書く

<!-- source: EN PDF p5; unit 32 -->

たとえば、0xabcd を Reg0 に書き込むには:

<!-- source: EN PDF p5; unit 33 -->

```text
echo 0x00 0xabcd > /sys/bus/mdio_bus/devices/stmmac-0:00/phy_registers
```

<!-- source: EN PDF p5; unit 34 -->

読む

<!-- source: EN PDF p5; unit 35 -->

```text
cat /sys/bus/mdio_bus/devices/stmmac-0:00/phy_registers
```

<!-- source: EN PDF p5; unit 36 -->

このコマンドは 0 から 31 までのすべてのレジスタを読み取るため、対応するレジスタ値を表示できます。

<!-- source: EN PDF p6; unit 37 -->

## 4. . MACアドレス {#4---mac-address}

<!-- source: EN PDF p6; unit 38 -->

MACアドレスを読み込み、MACアドレスをDTB(ubootも書きます)内のMACアドレスを優先順位付けし、MACアドレスがIDBに焼却した。このアドレスが仕様に従えば、それが使用されます。それが順守されていないか、または焼却されていない場合は、ランダムに生成されたアドレスが使用されます(MACアドレスは再起動時に変更されます)。RK3399、RK3328/RK3228Hのバージョンでは、その後、VenCアドレスが生成されず、そのアドレスが再構成されていない場合、または、MACアドレスが再起動されることはありません。

<!-- source: EN PDF p6; unit 39 -->

MAC アドレス書き込みツールのリファレンス ドキュメント: Rockchip_User_Guide_RKDevInfoWriteTool_EN.pdf。

<!-- source: EN PDF p6; unit 40 -->

## 5. .. ループバックテスト {#5---loopback-testing}

<!-- source: EN PDF p6; unit 41 -->

ループバックテストは、主にMACとPHYのループバックを含むため、特定の詳細では、phy_lbおよびmac_lbノードの説明を提供する「Rockchip_Developer_Guide_Linux_GMAC_RGMII_Delayline_EN.pdf」のドキュメントを参照してください。

<!-- source: EN PDF p6; unit 42 -->

## 6. .. RGMII の遅延 {#6---rgmii-delayline}

<!-- source: EN PDF p6; unit 43 -->

RGMII インターフェイスは、RGMII タイミングを調整するための tx および rx 遅延線を提供します。適切な RGMII ディレイラインを取得するには、ドキュメント「Rockchip_Developer_Guide_Linux_GMAC_RGMII_Delayline_CN.pdf」を参照してください。

<!-- source: EN PDF p6; unit 44 -->

## 7. . LEDライト {#7---led-lights}

<!-- source: EN PDF p6; unit 45 -->

PHY は独自の LED 制御を持っています。以下は、RK3228 および RK3328 の macphy 構成です。他の外部 PHY については、それぞれのデータシートを参照してください。以下は、RK3228 と RK3328 の LED 構成です。

<!-- source: EN PDF p6; unit 46 -->

RK3228:パッチkernel_4.4_rk322x_phy_led_control.patchを適用する必要があります。

<!-- source: EN PDF p6; unit 47 -->

RK3328: dts の iomux の設定により、rx とリンクを操作して対応する pinctrl を設定します。

<!-- source: EN PDF p7; unit 48 -->

```text
phy: phy@0 {
      compatible = "ethernet-phy-id1234.d400", "ethernet-phy-ieee802.3-c22";
      reg = <0>;

      clocks = <&cru SCLK_MAC2PHY_OUT>;
      resets = <&cru SRST_MACPHY>;
      pinctrl-names = "default";
      pinctrl-0 = <&fephyled_rxm1 &fephyled_linkm1>;
      phy-is-integrated;
};
```

<!-- source: EN PDF p7; unit 49 -->

## 8. . ワルワ {#8---wol}

<!-- source: EN PDF p7; unit 50 -->

Wake On Lan 機能は、各 PHY の構成レジスタで異なります。 現在、パッチには RTL8211E/F と RTL8201F が組み込まれています。

<!-- source: EN PDF p7; unit 51 -->

## 9. . MAC への MAC の直接関係 {#9---mac-to-mac-direct-connection}

<!-- source: EN PDF p7; unit 52 -->

ドキュメント「Rockchip_Developer_Guide_Linux_MAC_TO_MAC_EN.pdf」を参照してください。

<!-- source: EN PDF p7; unit 53 -->

## 日 時 ジャンボ フレーム {#10---jumbo-frame}

<!-- source: EN PDF p7; unit 54 -->

RV1126/1109チップからスタートし、ジャンボフレーム9Kは9000に設定されるテストネットワークMTUを必要とする利用可能です。 以下は、テスト結果です。

<!-- source: EN PDF p7; unit 55 -->

```text
<pre>[root@Puma:/]# ping -s 9000 192.168.1.100
PING 192.168.1.100 (192.168.1.100) 9000(9028) bytes of data.

9008 bytes from 192.168.1.100: icmp_seq=1 ttl=64 time=0.784 ms
9008 bytes from 192.168.1.100: icmp_seq=2 ttl=64 time=0.675 ms
9008 bytes from 192.168.1.100: icmp_seq=3 ttl=64 time=0.666 ms
9008 bytes from 192.168.1.100: icmp_seq=4 ttl=64 time=0.656 ms
9008 bytes from 192.168.1.100: icmp_seq=5 ttl=64 time=0.677 ms
9008 bytes from 192.168.1.100: icmp_seq=6 ttl=64 time=0.637 ms
9008 bytes from 192.168.1.100: icmp_seq=7 ttl=64 time=0.641 ms
9008 bytes from 192.168.1.100: icmp_seq=8 ttl=64 time=0.692 ms
9008 bytes from 192.168.1.100: icmp_seq=9 ttl=64 time=0.656 ms
```

<!-- source: EN PDF p8; unit 56 -->

## 11.   PTP1588 {#11---ptp1588}

<!-- source: EN PDF p8; unit 57 -->

RV1126/1109チップから始めて、PTP1588がサポートされています。 以下はテスト結果です。

<!-- source: EN PDF p8; unit 58 -->

### 11.1 PCマスターとRKスレーブ {#111---pc-master-and-rk-slave}

<!-- source: EN PDF p8; unit 59 -->

```text
ubuntu@thinkpad: sudo ptp4l -i enp0s31f6 -m -H
ptp4l[1790161.443]: selected /dev/ptp0 as PTP clock

ptp4l[1790161.443]: port 1: INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[1790161.443]: port 0: INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[1790168.489]: port 1: LISTENING to MASTER on ANNOUNCE_RECEIPT_TIMEOUT_EXPIRES
ptp4l[1790168.489]: selected local clock 54e1ad.fffe.dfa454 as best master
ptp4l[1790168.490]: assuming the grand master role
```

<!-- source: EN PDF p8; unit 60 -->

```text
[root@Puma:/]# ptp4l -i eth0 -m -H -s
ptp4l[39.868]: selected /dev/ptp0 as PTP clock

[  39.871092] rk_gmac-dwmac ffc40000.ethernet eth0: stmmac_hwtstamp_set config flags:0x0,
tx_type:0x1, rx_filter:0xc
[  39.872029] stmmac_hwtstamp_set, value: 0x17e03
ptp4l[39.870]: port 1: INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[39.871]: port 0: INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[41.251]: port 1: new foreign master 54e1ad.fffe.dfa454-1
[  43.817340] rk_gmac-dwmac ffc40000.ethernet eth0: stmmac_hwtstamp_set config flags:0x0,
tx_type:0x1, rx_filter:0xc
[  43.818262] stmmac_hwtstamp_set, value: 0x17e03
ptp4l[45.251]: selected best master clock 54e1ad.fffe.dfa454
ptp4l[45.251]: port 1: LISTENING to UNCALIBRATED on RS_SLAVE
ptp4l[49.251]: master offset -1608 s0 freq +0 path delay 5691
ptp4l[50.251]: master offset -5579 s0 freq +0 path delay 9435

ptp4l[51.251]: master offset -4831 s2 freq +748 path delay 9435
ptp4l[51.251]: port 1: UNCALIBRATED to SLAVE on MASTER_CLOCK_SELECTED
ptp4l[52.251]: master offset 12189 s2 freq +12937 path delay 7563
ptp4l[53.251]: master offset 14413 s2 freq +18818 path delay 8287
ptp4l[54.251]: master offset 10712 s2 freq +19441 path delay 8861
ptp4l[55.251]: master offset 7185 s2 freq +19127 path delay 8861
ptp4l[56.251]: master offset 3234 s2 freq +17332 path delay 9435
ptp4l[57.251]: master offset 1787 s2 freq +16855 path delay 9454
ptp4l[58.251]: master offset 785 s2 freq +16389 path delay 9454
ptp4l[59.251]: master offset 89 s2 freq +15928 path delay 9473
ptp4l[60.251]: master offset 31 s2 freq +15897 path delay 9454
ptp4l[61.251]: master offset -71 s2 freq +15804 path delay 9454

ptp4l[62.251]: master offset -100 s2 freq +15754 path delay 9406
ptp4l[63.251]: master offset -27 s2 freq +15797 path delay 9406
ptp4l[64.251]: master offset -69 s2 freq +15747 path delay 9395
ptp4l[65.251]: master offset 29 s2 freq +15824 path delay 9395
ptp4l[66.251]: master offset -73 s2 freq +15731 path delay 9395
ptp4l[67.251]: master offset 32 s2 freq +15814 path delay 9388
ptp4l[68.251]: master offset -20 s2 freq +15772 path delay 9388
ptp4l[69.251]: master offset -104 s2 freq +15682 path delay 9395
ptp4l[70.251]: master offset -56 s2 freq +15699 path delay 9395
ptp4l[71.251]: master offset 24 s2 freq +15762 path delay 9388
ptp4l[72.251]: master offset 11 s2 freq +15756 path delay 9395
```

<!-- source: EN PDF p9; unit 61 -->

<!-- source: EN PDF p9; unit 62 -->

### 11.2 RK マスターと PC スレーブ {#112---rk-master-and-pc-slave}

<!-- source: EN PDF p9; unit 63 -->

```text
[root@Puma:/]# ptp4l -i eth0 -m -H
ptp4l[15.668]: selected /dev/ptp0 as PTP clock
ptp4l[15.670]: port 1: INITIALIZING to LISTENING on INIT_COMPLETE

ptp4l[15.670]: port 0: INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[22.120]: port 1: LISTENING to MASTER on ANNOUNCE_RECEIPT_TIMEOUT_EXPIRES
ptp4l[22.120]: selected local clock aadc46.fffe.5da6d9 as best master
ptp4l[22.121]: assuming the grand master role
```

<!-- source: EN PDF p9; unit 64 -->

```text
ubuntu@thinkpad: sudo ptp4l -i enp0s31f6 -m -H -s
ptp4l[1879661.603]: selected /dev/ptp0 as PTP clock

ptp4l[1879661.603]: port 1: INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[1879661.603]: port 0: INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[1879662.249]: port 1: new foreign master aadc46.fffe.5da6d9-1
ptp4l[1879665.849]: selected best master clock aadc46.fffe.5da6d9
ptp4l[1879665.849]: port 1: LISTENING to UNCALIBRATED on RS_SLAVE
ptp4l[1879667.649]: master offset 49 s0 freq -9515 path delay 9364
ptp4l[1879668.549]: master offset 128 s2 freq -9436 path delay 9338
ptp4l[1879668.549]: port 1: UNCALIBRATED to SLAVE on MASTER_CLOCK_SELECTED
ptp4l[1879669.449]: master offset 256 s2 freq -9180 path delay 9338
ptp4l[1879670.349]: master offset -230 s2 freq -9589 path delay 9338
ptp4l[1879671.249]: master offset -399 s2 freq -9827 path delay 9360
ptp4l[1879672.149]: master offset 142 s2 freq -9406 path delay 9360
ptp4l[1879673.049]: master offset 232 s2 freq -9273 path delay 9347

ptp4l[1879673.949]: master offset -303 s2 freq -9739 path delay 9347
ptp4l[1879674.849]: master offset -267 s2 freq -9794 path delay 9338
ptp4l[1879675.749]: master offset 327 s2 freq -9280 path delay 9335
ptp4l[1879676.649]: master offset 405 s2 freq -9104 path delay 9335
ptp4l[1879677.549]: master offset -156 s2 freq -9543 path delay 9335
ptp4l[1879678.449]: master offset -178 s2 freq -9612 path delay 9335
ptp4l[1879679.349]: master offset -100 s2 freq -9587 path delay 9335
ptp4l[1879680.249]: master offset -73 s2 freq -9590 path delay 9335
ptp4l[1879681.149]: master offset -79 s2 freq -9618 path delay 9344
ptp4l[1879682.049]: master offset -76 s2 freq -9639 path delay 9344
ptp4l[1879682.949]: master offset -59 s2 freq -9645 path delay 9329
ptp4l[1879683.849]: master offset -31 s2 freq -9634 path delay 9329
ptp4l[1879684.750]: master offset 22 s2 freq -9591 path delay 9329

ptp4l[1879685.650]: master offset -9 s2 freq -9615 path delay 9337
ptp4l[1879686.550]: master offset -31 s2 freq -9640 path delay 9337
ptp4l[1879687.450]: master offset -3 s2 freq -9621 path delay 9337
ptp4l[1879688.350]: master offset -15 s2 freq -9634 path delay 9351
```

## 中国ソースの補足: ハードウェア信号テスト {#chinese-source-supplement-hardware-signal-testing}

このセクションは中国語版 V1.0.0、p9、第 12 章に記載されていますが、英語版には記載されていません。 Rockchip ハードウェア エンジニアリングによって発行された、RMII/RGMII および PHY アイ ダイアグラム テストをカバーする信号テスト ドキュメントを参照してください: `瑞芯硬件部100base-t测试指南-V1.1.doc` および `瑞芯硬件部1000base-t测试指南_V1.0.doc`。元のファイル名は追跡可能にするために保持されます。次の英語の章は元の番号 12 を維持しています (中国語の章: 第 13 章)。

<!-- source: EN PDF p10; unit 65 -->

## 日 時 問題解析 {#12---problem-analysis}

<!-- source: EN PDF p10; unit 66 -->

### 12.1 DMA の初期化に失敗しました {#121---dma-initialization-failed}

<!-- source: EN PDF p10; unit 67 -->

GMAC ドライバーのブート ログに「DMA エンジンの初期化に失敗しました」と表示された場合は、GMAC の動作クロックに問題があると考えられます。まず、クロック ピンにクロックがあるかどうか、クロック周波数と振幅が正常かどうかを測定する必要があります。確認すべき主な点は次のとおりです。

<!-- source: EN PDF p10; unit 68 -->

IOMUX エラー。クロック ピン レジスタ値が正しいかどうかを確認してください。

<!-- source: EN PDF p10; unit 69 -->

クロックの方向と構成がハードウェアと一致しません。このドキュメントの第 4 章のクロック設定を参照してください。

<!-- source: EN PDF p10; unit 70 -->

クロック ツリーと CRU レジスタをチェックして、クロック周波数とクロックが有効になっているかどうかを確認します。

<!-- source: EN PDF p10; unit 71 -->

### 12.2 PHY の初期化の失敗 {#122---phy-initialization-failure}

<!-- source: EN PDF p10; unit 72 -->

GMAC ドライバーのブート ログに「PHY が見つかりません」または「PHY に接続できません」などのメッセージが表示される場合は、PHY が検出されていないことを示します。ドライバーはまず MDIO を通じて PHY の ID を読み取ります。 MDC および MDIO の波形を測定して、それらが正常であるかどうかを確認することができます。このバスは I2C に似ていますが、MDC 周波数が 2.5M 未満であるという要件があります。一般に、PHY が見つからない理由はいくつかあります。

<!-- source: EN PDF p10; unit 73 -->

MDC/MDIO IOMUX レジスタ値が正しいかどうかを確認します。

<!-- source: EN PDF p10; unit 74 -->

PHYの電源が正常か確認してください。

<!-- source: EN PDF p10; unit 75 -->

リセット IO 構成が正しくありません。

<!-- source: EN PDF p10; unit 76 -->

リセット IO タイミングが PHY データシートの要件を満たしていません。 PHY が異なれば、タイミング要件も異なります。特定の構成については、このドキュメントの DTS セクションを参照してください。

<!-- source: EN PDF p10; unit 77 -->

MDIO/MDC 波形が異常かどうかをテストします。MDC クロック周波数は以下である必要があります。

<!-- source: EN PDF p10; unit 78 -->

2.5M.

<!-- source: EN PDF p10; unit 79 -->

### 12.3 リンクの問題 {#123---link-issues}

<!-- source: EN PDF p10; unit 80 -->

リンクの問題が発生した場合は、MDC/MDIO をメイン コントローラーから取り外し、コンピューターに直接接続して、コンピューター側で同じ問題が継続するかどうかを確認することで、ソフトウェアの干渉を除外する除外方法を適用できます。これにより、ハードウェアの影響の調査に集中できるようになります。まず、TXN/P と RXN/P にリンク波形があるかどうかをテストします。

<!-- source: EN PDF p10; unit 81 -->

リンク アップ/リンク ダウンが継続的に発生する場合は、PHY が誤ったデータを受信したことが考えられます。

<!-- source: EN PDF p10; unit 82 -->

EEE モードでは、不適切な遅延線構成で送信された波形により、連続的なリンクのアップ/ダウンが発生する可能性があります。

<!-- source: EN PDF p10; unit 83 -->

PHY へのクロック供給が不適切な場合も、この問題が発生する可能性があります。

<!-- source: EN PDF p11; unit 84 -->

### 12.4 データの不整合 {#124---data-inconsistency}

<!-- source: EN PDF p11; unit 85 -->

まず、TX の問題なのか RX の問題なのか、あるいは両方に問題があるのかを確認します。

<!-- source: EN PDF p11; unit 86 -->

#### 12.4.1 送信 {#1241---tx}

<!-- source: EN PDF p11; unit 87 -->

ifconfig -a を使用して、eth0 インターフェイスの TX パケットが継続的に増加しているかどうかを確認してください。 0 の場合、ネットワーク ケーブルがリンクされていないことを示すことができます。ノードを調べることで、ネットワーク ケーブルが接続されているかどうかを判断できます。キャリア 1 はリンクを示しますが、 0 はリンクを下回っています。例えば、RK3328:

<!-- source: EN PDF p11; unit 88 -->

```text
console:/ # cat /sys/devices/platform/ff550000.ethernet/net/eth0/carrier
1
```

<!-- source: EN PDF p11; unit 89 -->

```text
eth0   Link encap:Ethernet HWaddr 16:21:8d:d9:67:0b Driver rk_gmac-dwmac
       inet6 addr: fe80::c43d:3e5d:533:b7ea/64 Scope: Link

       UP BROADCAST RUNNING MULTICAST MTU:1500 Metric:1
       RX packets:0 errors:0 dropped:0 overruns:0 frame:0
       TX packets:19 errors:0 dropped:0 overruns:0 carrier:0
       collisions:0 txqueuelen:1000
       RX bytes:0 TX bytes:2848
       Interrupt:45
```

<!-- source: EN PDF p11; unit 90 -->

TX パケットが継続的に増加していると仮定すると、TX データが GMAC から送信されていることを示します。

<!-- source: EN PDF p11; unit 91 -->

ボード カードを PC と同じローカル エリア ネットワークに接続し、パケット キャプチャ ツール (Wireshark など) を使用して PC 側でパケットをキャプチャしながら、ボード カードから PC に ping を送信します。ボード カードからデータがキャプチャされた場合は、TX データが通過していることを示します。そうでない場合は、リンク内のどこで TX 異常が発生したかを確認し、GMAC の TX クロックと TX データの波形をテストして、MAC または PHY が問題であるかどうかを除外する必要があります。 MAC は次の観点から確認できます。

<!-- source: EN PDF p11; unit 92 -->

TX クロック/TX データの iomux を確認する

<!-- source: EN PDF p11; unit 93 -->

TXCクロックが正しいかどうか

<!-- source: EN PDF p11; unit 94 -->

RGMII モードで、Tx Delayline 設定が正しいかどうか

<!-- source: EN PDF p11; unit 95 -->

PHY 側は、PHY の TXN/P 信号をテストして、PHY がデータを送信しているかどうかを確認することもできます。 PHY が異なると構成が異なる場合があるため、それぞれのデータシートを参照する必要があります。

<!-- source: EN PDF p11; unit 96 -->

#### 12.4.2 RX {#1242---rx}

<!-- source: EN PDF p11; unit 97 -->

上記のトラブルシューティングで TX の問題ではないことが確認されたら、RX のトラブルシューティングに重点を置きます。ネットワーク ケーブルを接続し、ifconfig - a を通じて eth0 インターフェイスの RX パケットが継続的に増加しているかどうかを確認します。 0 の場合は、GMAC RX がデータを受信して​​いないことを示します。

<!-- source: EN PDF p12; unit 98 -->

```text
eth0   Link encap:Ethernet HWaddr 16:21:8d:d9:67:0b Driver rk_gmac-dwmac
       inet6 addr: fe80::c43d:3e5d:533:b7ea/64 Scope: Link
       UP BROADCAST RUNNING MULTICAST MTU:1500 Metric:1

       RX packets:341 errors:0 dropped:0 overruns:0 frame:0
       TX packets:26 errors:0 dropped:0 overruns:0 carrier:0
       collisions:0 txqueuelen:1000
       RX bytes:48928 TX bytes:3741
       Interrupt:355
```

<!-- source: EN PDF p12; unit 99 -->

同様に、PHY の RXN/P および GMAC の RX クロック/RX データをテストして、MAC の問題であるか PHY の問題であるかを除外することができます。 MAC は次の観点から確認できます。

<!-- source: EN PDF p12; unit 100 -->

RXクロック/RXデータのiomuxを確認する

<!-- source: EN PDF p12; unit 101 -->

RXCクロックが正しいかどうか

<!-- source: EN PDF p12; unit 102 -->

RGMII Tx Delayline 設定が正しいかどうか

<!-- source: EN PDF p12; unit 103 -->

RGMII モードの場合に Rx Delayline 設定が正しいかどうか

<!-- source: EN PDF p12; unit 104 -->

TX パケットが増加し続けているにもかかわらず、イーサネットが依然として正常に通信していない場合は、次の理由が考えられます。

<!-- source: EN PDF p12; unit 105 -->

RMII モードでは、MAC と PHY の基準クロックが異なります

<!-- source: EN PDF p12; unit 106 -->

PHY モード構成が正しくありません。たとえば、ハードウェアが MII モードで構成されています。

<!-- source: EN PDF p12; unit 107 -->

### 12.5 TX queue0 タイムアウト {#125---tx-queue0-timeout}

<!-- source: EN PDF p12; unit 108 -->

TX が送信できないのは、通常、コントローラーの例外が原因であると考えられます。これらのコントローラー例外は、次の理由による可能性があります。

<!-- source: EN PDF p12; unit 109 -->

クロックの問題: クロック構成が正しいかどうかを確認してください。このドキュメントの第 3 章を参照してください。

<!-- source: EN PDF p12; unit 110 -->

PHY タイミングの問題: PHY のリセット タイミングが正しくないと、PHY から提供されるクロックが正しくなくなります。

<!-- source: EN PDF p12; unit 111 -->

PHY ハードウェアの問題: 競合検出が発生し、データ送信が妨げられます。

<!-- source: EN PDF p12; unit 112 -->

ロジック電圧が低すぎます。

{% endraw %}
