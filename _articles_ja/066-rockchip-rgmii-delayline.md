---
title: 'Rockchip RGMII Delayline: Windows、rgmii-rxid、およびシグナルインテグリティをスキャン'
description: 完全な RGMII 遅延線手順、ループバック コマンド、DTS、ベンダー ストレージ、オシロスコープのタイミング、および PHY の選択。
translation_key: 066-rockchip-rgmii-delayline
slug: 066-rockchip-rgmii-delayline
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- RGMII
keywords: ArmSoM Rockchip Rockchip rgmii ディレイライン
excerpt: 完全な RGMII 遅延線手順、ループバック コマンド、DTS、ベンダー ストレージ、オシロスコープのタイミング、および PHY の選択。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RGMII Delayline: Windows、rgmii-rxid、およびシグナルインテグリティをスキャン

## ArmSoM の適用性とソース範囲 {#armsom-applicability-and-source-scope}

CN/EN V1.2.0 に基づく、ArmSoM システムを適応させるためのプラットフォーム リファレンス。ここでは、ボード、SDK/BSP、カーネル、または配線の組み合わせはハードウェア検証されていません。以下のソース範囲は、すべての ArmSoM ボードまたはカーネルがこれらの機能をサポートすると主張するものではありません。正確な SoC、ボード回路図、SDK/BSP、カーネル ドライバー、pinmux を確認してください。コマンド、パッチ、ログ、測定値はソース例であり、ArmSoM テスト結果ではありません。

中国の数字は中国語の PDF からのものです。英語/ロシア語の図は英語の PDF からのものです。

| ソースSoC | ソースカーネルスコープ |
| --- | --- |
| すべてのチップセット | すべてのバージョン |

Rockchip ギガビット イーサネットは RGMII を使用します。調整可能なTX/RX遅延線は、ハードウェア設計間の違いを補償します。このガイドでは、イーサネットのパフォーマンスに適したペアを見つけて、有効な遅延線ウィンドウを拡大するためにハードウェアを改善する方法について説明します。

[編集メモ](/docs/rockchip-rgmii-delayline/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source EN PDF p.5, unit 0 -->

## 1. . RGMIIの遅延を取得する方法 {#1-how-to-get-rgmii-delayline}

<!-- Source EN PDF p.5, unit 1 -->

プロジェクトがギガビット イーサネットを備え、RGMII インターフェイスを使用している場合は、ハードウェアに違いがある限り、遅延線構成をリセットする必要があります。設定された遅延線の値がプロジェクトのハードウェアと一致しない場合、ギガビット イーサネットのパフォーマンスや通常のネットワーク機能にさえ影響を与えるためです。

<!-- Source EN PDF p.5, unit 2 -->

### 1.1 コードの確認 {#11-checking-code}

<!-- Source EN PDF p.5, unit 3 -->

実装コードはすべて drivers/net/ethernet/stmicro/stmmac/dwmac-rk-tool.c ファイル内にあるので、移植にも便利です。プロジェクトにコードのこの部分が含まれていない場合は、Redmine でパッチをリクエストしてください。Redmine には kernel-4.4 および kernel-3.10 バージョンがあり、kernel-4.4 以降の他のバージョンではサポートされているはずです。

<!-- Source EN PDF p.5, unit 4 -->

Kernel-4.4 パッチ:Rockchip_RGMII_Delayline_Kernel4.4.tar.gz カーネル-4.4 のパフォーマンスが最適化され、現在のコードに基づいてパッチコードが生成されます。コンパイルできない問題がある場合は、最初にカーネル4.4_stmmac_optimize_output_performances_20191119.zip をパッチ化してみてください。

<!-- Source EN PDF p.5, unit 5 -->

Kernel-3.10パッチ:Rockchip_RGMII_Delayline_Kernel3.10.tar.gz

<!-- Source EN PDF p.5, unit 6 -->

### 1.2 ノードの確認 {#12-checking-node}

<!-- Source EN PDF p.5, unit 7 -->

前のステップでコードが確認されコンパイルされた後、複数のsysfsノードが生成されます。生成されていない場合、パッチの問題があります。たとえばRK3399をとると、ディレクトリ/sys/devices/platform/fe300000.ethernetのノードを見ることができます。

<!-- Source EN PDF p.5, unit 8 -->

![RGMII の遅延 sysfs ノード — ソース EN PDF p.5](/docs/rockchip-rgmii-delayline/assets/en-p05-figure1.webp)

*RGMII 遅延線 sysfs ノード — ソース EN PDF p.5.*

画像からのコピー可能な技術的抜粋。切り取られたエッジ テキストとグラフィック スキャン行は推測されません。完全なソース画像は上に残ります。

```text
rk3399_all:/ # ls -l /sys/devices/platform/fe300000.ethernet/
total 0
lrwxrwxrwx 1 root root    0 2013-01-18 20:21 driver -> ../../../bus/platform/drivers/rk_gmac-dwmac
-rw-r--r-- 1 root root 4096 2013-01-18 20:21 driver_override
--w------- 1 root root 4096 2013-01-18 20:21 mac_lb
drwxr-xr-x 3 root root    0 2013-01-18 08:50 mdio_bus
-r--r--r-- 1 root root 4096 2013-01-18 20:21 modalias
drwxr-xr-x 3 root root    0 2013-01-18 08:50 net
lrwxrwxrwx 1 root root    0 2013-01-18 20:21 of_node -> ../../../firmware/devicetree/base/ethernet@fe300000
--w------- 1 root root 4096 2013-01-18 20:21 phy_lb
--w------- 1 root root 4096 2013-01-18 20:21 phy_lb_scan
drwxr-xr-x 2 root root    0 2013-01-18 08:50 power
-rw-r--r-- 1 root root 4096 2013-01-18 20:21 rgmii_delayline
lrwxrwxrwx 1 root root    0 2013-01-18 20:21 subsystem -> ../../../bus/platform
-rw-r--r-- 1 root root 4096 2013-01-18 08:50 uevent
```

<!-- Source EN PDF p.5, unit 9 -->

### 1.3 使用法 {#13-usage}

<!-- Source EN PDF p.5, unit 10 -->

RTL8211E phy を使用している場合は、テスト前にネットワークケーブルを外す必要があります。

<!-- Source EN PDF p.6, unit 11 -->

#### 1.3.1 スキャン遅延ウィンドウ {#131-scanning-delayline-window}

<!-- Source EN PDF p.6, unit 12 -->

phy_lb_scanノードをスキャンすると、ウィンドウが取得され、このウィンドウの中央に座標が取得され、ギガビット速度1000でスキャンする必要があります。

<!-- Source EN PDF p.6, unit 13 -->

```text
echo 1000 > phy_lb_scan
```

<!-- Source EN PDF p.6, unit 14 -->

横軸は TX 方向のディレイライン (座標範囲 `<0x00, 0x7f>`) を表し、縦軸は RX 方向のディレイラインを表します (座標範囲も `<0x00, 0x7f>`)。 「O」は、ポイントの座標が正常である可能性があることを示し、他のすべての空白はループバックが失敗したことを示します。 RK3399 を例に挙げると、ギガビット スキャン コマンドを使用して、空白スペースのある行または列を破棄すると、長方形のウィンドウが得られ、中心点の座標を取得できます。縦軸の RX 座標は印刷されていますが、横軸の座標は画面幅の関係で印刷されません。これは表示されません。RX(0xXX): of: から始めて手動で見つける必要があります。

<!-- Source EN PDF p.6, unit 15 -->

![TX/RX ループバックスキャンウィンドウ — ソース EN PDF p.6](/docs/rockchip-rgmii-delayline/assets/en-p06-figure1.webp)

*TX/RX ループバック スキャン ウィンドウ — 出典 JP PDF p.6.*

<!-- Source EN PDF p.6, unit 16 -->

そして、座標の中心点はスキャン ウィンドウの後に出力されます。

<!-- Source EN PDF p.6, unit 17 -->

![遅延スキャンセンターの座標 — ソース EN PDF p.6](/docs/rockchip-rgmii-delayline/assets/en-p06-figure2.webp)

*ディレイラインのスキャン中心座標 — ソース EN PDF p.6.*

画像からのコピー可能な技術的抜粋。切り取られたエッジ テキストとグラフィック スキャン行は推測されません。完全なソース画像は上に残ります。

```text
[42055.560261] RX(0x7d):
[42055.711729] RX(0x7e):
[42055.857406] RX(0x7f):
[42056.002810]
[42056.002810] Find suitable tx_delay = 0x2e, rx_delay = 0x0f
```

<!-- Source EN PDF p.6, unit 18 -->

この画像でテストされたRK3399ボードのハードウェア信号はあまり良くないので、ウィンドウは非常に大きくありません。同様に、RGMII 100Mはウィンドウを得ることができます。 Echo 100 > phy_lb_scanは100Mウィンドウが非常に大きいことを見ることができます。ほぼすべての座標を占有するので、100Mは信号のギガビットとして要求されることはありません。

<!-- Source EN PDF p.7, unit 19 -->

#### 1.3.2 スキャン結果のテスト {#132-testing-scanned-result}

<!-- Source EN PDF p.7, unit 20 -->

次に、スキャンした値をコマンドでrgmii_delaylineノードに構成し、この設定の下のTX/RXデータ伝送がphy_lbノードテストで正常であるかをテストします。少なくともこのテストは最初にパスを必要とします。

<!-- Source EN PDF p.7, unit 21 -->

```text
echo (tx delayline) (rx delayline) > rgmii_delayline
cat rgmii_delayline
echo 1000 > phy_lb
```

<!-- Source EN PDF p.7, unit 22 -->

![設定された遅延とPHYループバック結果 — ソースEN PDF p.7](/docs/rockchip-rgmii-delayline/assets/en-p07-figure1.webp)

*設定された遅延線と PHY ループバックの結果 — ソース EN PDF p.7.*

画像からのコピー可能な技術的抜粋。切り取られたエッジ テキストとグラフィック スキャン行は推測されません。完全なソース画像は上に残ります。

```text
[42265.031754] Set rgmii delayline tx: 0x2e, rx: 0xf
rk3399_all:/sys/devices/platform/fe300000.ethernet # cat rgmii_delayline
tx delayline: 0x2e, rx delayline: 0xf
rk3399_all:/sys/devices/platform/fe300000.ethernet # echo 1000 > phy_lb
[42270.042819] PHY loopback speed set to 1000
[42270.738739] PHY loopback: PASS
```

<!-- Source EN PDF p.7, unit 23 -->

試験パスの後、各々のdtsにディレイラインを埋めます。 tx_delay = `<0x2e>`; そして rx_delay = `<0x0f>`;、ファームウェアを再焼くと、pingまたはiperf性能テストをテストし続けます。一般的にこのステップにテストは十分です。

<!-- Source EN PDF p.7, unit 24 -->

```text
&gmac {
        phy-supply = <&vcc_lan>;
        clock_in_out = "output";
        assigned-clocks = <&cru SCLK_MAC>, <&cru SCLK_RMII_SRC>;
        assigned-clock-parents = <&cru PLL_NPLL>, <&cru SCLK_MAC>;
        assigned-clock-rates = <0>, <125000000>;
        phy-mode = "rgmii";
        pinctrl-names = "default";
        pinctrl-0 = <&rgmii_pins>;
        snps,reset-gpio = <&gpio3 RK_PB7 GPIO_ACTIVE_LOW>;
        snps,reset-active-low;
        snps,reset-delays-us = <0 10000 50000>;
        tx_delay = <0x2e>;
        rx_delay = <0x0f>;
        status = "okay";
};
```

<!-- Source EN PDF p.7, unit 25 -->

#### 1.3.3 自動スキャン {#133-auto-scanning}

<!-- Source EN PDF p.7, unit 26 -->

遅延値のセットがすべてのハードウェアに適応できない場合、理由はハードウェアが不足している可能性があり、冗長性が悪い小さなウィンドウであってもよい。 自動機能スキャンをオンにして、メニューコンフィグでCONFIG_DWMAC_RK_AUTO_DELAYLINEを開くことができます。 小さなウィンドウの問題が解決しない場合は、このマクロを開くと問題は完全に解決しません。 一般的に言えば、このマクロを開く必要はありません。

<!-- Source EN PDF p.7, unit 27 -->

```text
Device Drivers →
    Network device support →
        Ethernet driver support →
            [*] Auto search rgmii delayline
```

<!-- Source EN PDF p.8, unit 28 -->

この関数は最初の起動時にのみ検出を行い、検出後に遅延線の値をベンダーのストレージに保存します。後続の各ブートでは、ベンダー ストレージから値を直接取得し、dts 構成をオーバーライドします。ベンダー ストレージが消去された後のみ、次回の起動後に操作が 1 回実行されます。

<!-- Source EN PDF p.8, unit 29 -->

最初の起動時のログ出力:

<!-- Source EN PDF p.8, unit 30 -->

```text
[ 23.532138] Find suitable tx_delay = 0x2f, rx_delay = 0x10
```

<!-- Source EN PDF p.8, unit 31 -->

次回の起動用にログを出力します。

<!-- Source EN PDF p.8, unit 32 -->

```text
[ 23.092358] damac rk read rgmii dl from vendor tx: 0x2f, rx: 0x10
```

<!-- Source EN PDF p.8, unit 33 -->

### 1.4 rgmii-rxid モード {#14-rgmii-rxid-mode}

<!-- Source EN PDF p.8, unit 34 -->

ハードウェアが、RTL8211F などの PHY の RX 遅延を有効にした場合:

<!-- Source EN PDF p.8, unit 35 -->

![PHY内部RX / TX遅延選択 — ソースEN PDF p.8](/docs/rockchip-rgmii-delayline/assets/en-p08-figure1.webp)

*PHY 内部 RX/TX 遅延選択 — ソース JP PDF p.8.*

<!-- Source EN PDF p.8, unit 36 -->

GMAC の RX 遅延をオフにする必要があり、dts コンフィギュレーション モードは「rgmii-rxid」になります。次に例を示します。

<!-- Source EN PDF p.8, unit 37 -->

```text
&gmac0 {
    /* Use rgmii-rxid mode to disable rx delay inside Soc */
    phy-mode = "rgmii-rxid";
    clock_in_out = "output";
    ......
}；
```

<!-- Source EN PDF p.8, unit 38 -->

上記の方法をスキャンして、以下を取得します。

<!-- Source EN PDF p.8, unit 39 -->

![rgmii-rxidモードのTXのみスキャン — ソースEN PDF p.8](/docs/rockchip-rgmii-delayline/assets/en-p08-figure2.webp)

*rgmii-rxid モードでの TX のみのスキャン — ソース EN PDF p.8.*

画像からのコピー可能な技術的抜粋。切り取られたエッジ テキストとグラフィック スキャン行は推測されません。完全なソース画像は上に残ります。

```text
# echo 1000 > phy_lb_scan
[ 429.089639] Delayline scan speed set to 1000
[ 429.560194] dwmac4: Master AXI performs any burst length
[ 429.859831] Find available tx_delay = 0x43, rx_delay = disable
[ 430.104205] dwmac4: Master AXI performs any burst length
[ 430.104254] rk_gmac-dwmac fe1b0000.ethernet eth1: No Safety Features support found
[ 430.104282] rk_gmac-dwmac fe1b0000.ethernet eth1: IEEE 1588-2008 Advanced Timestamp supported
[ 430.104718] rk_gmac-dwmac fe1b0000.ethernet eth1: registered PTP clock
[ 430.104758] rk_gmac-dwmac fe1b0000.ethernet eth1: configuring for phy/rgmii-rxid link mode
```

<!-- Source EN PDF p.8, unit 40 -->

今回は、RXの遅延がPHYハードウェアによって固定されるため、通常は2nsでは、RXの遅延はスキャンされません。TXの遅延がスキャンされた後、最も適した遅延が得られます。dts gmacノードにある「tx_delay」プロパティに記入し、rx_delayをオフにするコメントをオンにします。

<!-- Source EN PDF p.9, unit 41 -->

```text
&gmac0 {
    /* Use rgmii-rxid mode to disable rx delay inside Soc */
    phy-mode = "rgmii-rxid";
    clock_in_out = "output";
    ......
    tx_delay = <0x43>;
    /* rx_delay = <0x42>; */
    phy-handle = <&rgmii_phy>;
    status = "okay";
}；
```

<!-- Source EN PDF p.9, unit 42 -->

## 2. . ハーウェアチェック {#2-hareware-checking}

<!-- Source EN PDF p.9, unit 43 -->

### 2.1 RGMII のタイミング詳細のテスト {#21-test-rgmii-timing-specifics}

<!-- Source EN PDF p.9, unit 44 -->

最新の RGMII プロトコルによれば、次のタイミング要件を満たす必要があります。ボードのコンプライアンスをテストしてください。テストについて何も知らない場合、またはテストするオシロスコープを持っていない場合は、Redmine にリクエストを行ってください。

<!-- Source EN PDF p.9, unit 45 -->

![RGMIIのタイミングの要件とノート — ソースEN PDF p.9](/docs/rockchip-rgmii-delayline/assets/en-p09-figure1.webp)

*RGMII のタイミング要件と注意事項 — 出典 EN PDF p.9.*

| シンボル | パラメータ | 分 | 典型的な | マックス | 単位 |
| --- | --- | --- | --- | --- | --- |
| ツキューT | トランスミッターにおけるデータとクロック間の出力スキュー、注 1 | -500 | 0 | 500 | ps |
| ツキューR | レシーバにおけるデータとクロックの入力スキュー、注 1 | 1 | 1.8 | 2.6 | ns |
| セットアップT | トランスミッターでのデータからクロックへの出力セットアップ、統合遅延、注 4 | 1.2 | 2.0 |  | ns |
| ホールドT | トランスミッタでの Clock-to-Data 出力ホールド、統合遅延、注 4 | 1.2 | 2.0 |  | ns |
| セットアップR | レシーバーでのデータクロック入力セットアップ、統合遅延、注 4 | 1.0 | 2.0 |  | ns |
| ソルドR | レシーバーでのデータクロック入力セットアップ、統合遅延、注 4 (ソースリピートセットアップ) | 1.0 | 2.0 |  | ns |
| Tcyc | クロックサイクル期間、注2 | 7.2 | 8 | 8.8 | ns |
| Duty_G | ギガビットデューティサイクル、注3 | 45 | 50 | 55 | % |
| Duty_T | 10/100T デューティ サイクル、注 3 | 40 | 50 | 60 | % |
| Tr / Tf | 立ち上がり/立ち下がり時間 (20 ～ 80%) |  |  | .75 | ns |

注 1: RGMII 2.0 より前では、PCB 配線では、対応するクロックに 1.5 ns を超え、2.0 ns 未満の遅延を追加する必要があります。 10/100 の場合、最大値は指定されていません。

注 2: 10 Mbps および 100 Mbps では、Tcyc はそれぞれ 400 ns ±40 ns および 40 ns ±4 ns にスケールされます。

注 3: デューティ サイクルは、最小値が尊重され、低速の 3 Tcyc を超えて継続しない限り、速度変更中または受信パケット クロック ドメインへの移行中に伸縮する可能性があります。

注 4: TsetupT/TholdT は、RGMII-ID と呼ばれる、トランスミッターの内部 TXC/RXC 遅延を許可します。デバイスは、準拠を維持しながら、オプションでこれを有効/無効にすることができます。 TholdR パラメータの説明は、画像のセットアップを繰り返しています。サイレントに書き換えられるわけではありません。

<!-- Source EN PDF p.9, unit 46 -->

例えば、ギガビットでCLKの信号品質を確認するには、受信終了に近い信号の波形を測定する必要があります(送信終了時に測定しないでください。送信終了時の信号反射は深刻であり、実際の信号品質を反映することはできません)。 信号 MAC_CLK、TX_CLK、RX_CLK を測定して下さい、義務周期、広さおよび上昇および落下時間に焦点を合わせるべきです、測定のオシロスコープおよび調査の帯域幅は 125M の 5 回以上でなければなりません。 シングルエンドプローブの場合、グラウンドループはできるだけ短くする必要があります。 差動プローブを使用して、45%〜55%のデューティサイクルを制御するのが最善です。 試験環境が正常である場合、信号は正弦波の代わりに四角波であるべきです。 一般的に、顧客自己テストは、基本的に誤って50%のデューティサイクルで正弦波です。

<!-- Source EN PDF p.10, unit 47 -->

#### 2.1.1 RX_CLK/MAC_CLK {#211-rx_clkmac_clk}

<!-- Source EN PDF p.10, unit 48 -->

MAC_CLK または RXCLK は PHY によって提供されます。 受信した CLK 測定信号の完全性が欠陥を持っている場合、一般的に PHY 側で調整するレジスタはありません。ハードウェアによってのみ調整される場合があります。 送信端に高周波インダクタンスを文字列して、エッジを遅すぎる(帯域幅は、通常のインダクタンスを使用できない場合のみ利用可能です)、およびデューティ比を使用して、電圧を変換することにより、アンパク率を削減することができます。

<!-- Source EN PDF p.10, unit 49 -->

#### 2.1.2 TX_CLK {#212-tx_clk}

<!-- Source EN PDF p.10, unit 50 -->

TX_CLKに問題がある場合、エッジは遅すぎると、IOドライブの強度が最大に調整されている場合は、IOドライブの強さがIOドライブの強さが調整されているかどうかをチェックするために、IOを介して対応するレジスタを読み取り、oscilloscopeで接続することができます。同時に、IOコマンドを介してドライブの強度を直接調整して波形の変更を観察できます。 ドライバーを調整することで改善が明らかでないと、文字列の高周波インダクタンスを試したり、シリーズ22ohm抵抗値を変更したり、増加したりすることができます。デューティサイクルが仕様内ではない場合、MAC_CLKからTX_CLKバイパスがない場合、MAC_CLK広さを分割することによりTX_CLKデューティーサイクルを調整することができます、分割された値は100オームで、地面の抵抗値はレイアウトによって異なります、異なるボードには異なる値があります、あなたはあなたがあなた oscilloscopeが義務周期が条件を満たしていることを観察するまで100から、調整できます。 上記の方法が重要でないと、IOは現在使用しているのは3.3Vです。 PHYとRKプラットフォームの両方が1.8V IOをサポートしている場合、IO電力を1.8Vに変更し、1.8V IO信号インジケータが3.3Vよりも強力であるため、信号の完全性を観察することができます。 1.8V IOをお勧めします。

<!-- Source EN PDF p.10, unit 51 -->

## 3. . よくある質問 {#3-faq}

<!-- Source EN PDF p.10, unit 52 -->

### 3.1 スキャンウィンドウのサイズ {#31-scanning-window-size}

<!-- Source EN PDF p.10, unit 53 -->

ウィンドウが大きいほど良好であり、ハードウェア信号が良好で冗長性が高いことを示していると考えられます。ウィンドウをスキャンできない場合、またはスキャンされたウィンドウが小さすぎる場合は、一般にハードウェアに問題があります。ハードウェアのセクションを参照してください。

<!-- Source EN PDF p.10, unit 54 -->

### 3.2 PHY の選択 {#32-phy-selection}

<!-- Source EN PDF p.10, unit 55 -->

RGMII に準拠している限り、PHY の選択に特別な要件はありません。ただし、注意すべき点が 2 つあります。

<!-- Source EN PDF p.10, unit 56 -->

プロジェクトのRTL8211EギガビットPHYを使用する予定がある場合は、上記のセクション2.1で説明した理由のために、RTL8211Fまたは他のPHYに変更することをお勧めします。

<!-- Source EN PDF p.10, unit 57 -->

使用している PHY にループバック機能がない場合は、次の方法を参照してディレイラインを取得してください。

<!-- Source EN PDF p.11, unit 58 -->

オシロスコープの測定信号に基づいて PHY をデバッグできます。帯域幅が 125M を超え、帯域幅の 5 倍のオシロスコープを使用して、PHY 端近くの TXC と TXD 間の位相差を測定します。の範囲で位相を調整します。

<!-- Source EN PDF p.11, unit 59 -->

1.5ns〜2ns IOコマンド(仕様は1〜2.6 nsは一定の量で残される)、TXは大丈夫です。そして、その理由は、ループバックが使用されていないため、RXがSoC内で遅延するので、それは唯一のスループットの助けを借りて判断することができます。 tx_delayレジスタが決定されたとき、まずrx_delayを0x10にセットします。 変更後、iferto0x5を続けてください。 IO がレジスタを記述した後、スループットが 900M を超えることが測定されたときに、2 つのステップで絞り込み、最大 900M までのレジスタ間隔を見つけ、中間値を取り、dts に設定します。

<!-- Source EN PDF p.11, unit 60 -->

TXC&TXD位相波形図：

<!-- Source EN PDF p.11, unit 61 -->

![TXC/TXD 相測定波形 — ソース EN PDF p.11](/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp)

*TXC/TXD 位相測定波形 — ソース EN PDF p.11.*

{% endraw %}
