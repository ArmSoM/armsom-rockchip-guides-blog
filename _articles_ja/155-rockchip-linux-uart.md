---
title: RockchipLinux UART:シリアルポート、コンソール、DMA、フローコントロール
description: RockchipLinux UART:シリアルポート、コンソール、DMA、フローコントロール
excerpt: RockchipLinux UART:シリアルポート、コンソール、DMA、フローコントロール
translation_key: 155-rockchip-linux-uart
slug: 155-rockchip-linux-uart
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- UART
- Linux
- DMA
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipLinux UART:シリアルポート、コンソール、DMA、フローコントロール

中国語V1.5.0と英語V1.5.1から完全に交差チェック。 英語版のリビジョンは、ドキュメント ID のみを変更します。比較では、追加の技術的なチャプターやコマンドパラメーターが表示されないことがあります。 版の違いは、追加を発明することなく記録されます。 テクニカルスコープ:Linuxカーネル3.10、4.4以降は4.19/RK3568例を含むプラットフォーム。

ArmSoMプラットフォーム参照のみ:ボードSOC、SDK/BSP、カーネルドライバ、DTSピンマック、電圧レベル、外部回路を確認します。 ユニバーサルボードのサポートは主張されていません。 ソースにスタンドアローンの技術的な図が発生しません。すべてのコード、ログ、構成はコピー可能なテキストのままです。 ソースコードの記述はArmSoM測定ではありません。 レジスタ、フラッシュ、その他のハードウェアコマンドを実行していません。

> 直接アクセスを登録し、時計の変更やコンソールを無効にすると、通信を解除したり、デバッグアクセスを削除したり、ブートを防ぐことができます。 チップ TRM/BSP に対して検証します。他のチップでは RK3568 アドレスを再使用しないでください。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipカーネル](https://github.com/rockchip-linux/kernel)

## 1. . 仕様 {#1-features}

RockchipUART(ユニバーサル非同期レシーバー/トランジター)は、16550Aシリアルポート規格に基づく。 完全なモジュールは、以下の機能をサポートしています:サポート5、6、7、8ビットのデータ。 サポート1、1.5、2ビットはビットを停止します。 チェックやマークチェック、スペースチェックをサポートしていません。 FIFOを受信し、FIFOを送信サポート, 一般的に 32 バイトまたは 64 バイト. 最長4Mのボーレートをサポートし、バウド率の実際のサポートは、チップクロック周波数分裂戦略の協力を必要とします。 割込み転送モードとDMA転送モードをサポート。 ハードウェア自動フロー制御、RTS+CTS対応 実際のチップでUARTがサポートする機能は、チップマニュアルのUART章の説明を受けており、一部のUART機能が適切に調整されます。

## 2. . 通常のシリアルポートとして {#2-as-a-normal-serial-port}

### 2.1 ドライバーパス {#21-driver-path}

Linuxカーネル 3.10 では、以下のドライバファイルを使用します。

```text
drivers/tty/serial/rk_serial.c
```

Linuxカーネル4.4とLinuxカーネル4.19では、8250シリアルポートユニバーサルドライバが使用されます。 以下は、主要なドライバファイルです。

```text
drivers/tty/serial/8250/8250_core.c     # 8250串口驱动核心
drivers/tty/serial/8250/8250_dw.c       # Synopsis DesignWare 8250串口驱动
drivers/tty/serial/8250/8250_dma.c      # 8250串口DMA驱动
drivers/tty/serial/8250/8250_port.c     # 8250串口端口操作
drivers/tty/serial/8250/8250_early.c    # 8250串口early console驱动
```

### 2.2 メニュー設定 {#22-menuconfig-configuration}

Linuxカーネルの異なるバージョンでは、UART関連のメニュー設定は、次のパスオプションにあります。 オプションの説明は非常に詳細であり、ここで展開されません。

```text
Device Drivers  --->
    Character devices  --->
        Serial drivers  --->
```

RockchipSDKで提供されるUARTデフォルト設定を使用することをお勧めします。

### 2.3 dts の設定 {#23-dts-configuration}

異なるLinuxカーネルバージョンでは、UART DTSの設定は、この典型的なパターンに従います。 たとえば、RK3568 は Linux カーネル 4.19 で rk3568.dtsi を使用します。

```text
uart1: serial@fe650000 {
    compatible = "rockchip,rk3568-uart", "snps,dw-apb-uart";
    reg = <0x0 0xfe650000 0x0 0x100>;
    interrupts = <GIC_SPI 117 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&cru SCLK_UART1>, <&cru PCLK_UART1>;
    clock-names = "baudclk", "apb_pclk";
    reg-shift = <2>;
    reg-io-width = <4>;
    dmas = <&dmac0 2>, <&dmac0 3>;
    dma-names = "tx", "rx";
    pinctrl-names = "default";
    pinctrl-0 = <&uart1m0_xfer>;
    status = "disabled";
};
```

UARTのボードレベルのdts設定の次のパラメータのみが変更可能です: dma-names: "tx" tx dma "rx" rx dma "!tx" 無効なtx dma "!rx" Disable rx dma pinctrl-0: &uart1m0_xfer Configure txと rxピンを iomuxグループ 0 0 として構成します。 &uart1m1_xferは、iomuxグループ1&uart1m0_ctsnおよび&uart1m0_rtsnとして、txとrxピンを構成するハードウェア自動フロー制御ctsとrtsピンをiomuxグループ0&uart1m1_ctsnおよび&uart1m1_rtsn構成ハードウェア自動フロー制御ctsとrtsピンをiomuxグループ1ステータスとして構成します。 "okay" たとえば "disabled" Disable を有効にします。RK3568 UART1 をオンにし、dma をオンにし、tx、rx、cts、rts iomux の UART1 のハードウェア自動フロー制御は、ボードレベルの dts の設定をグループ 0 で回した。

```text
&uart1 {
    dma-names = "tx", "rx";
    pinctrl-names = "default";
    pinctrl-0 = <&uart1m0_xfer &uart1m0_ctsn &uart1m0_rtsn>;
    status = "okay";
};
```

パラメータのハードウェア自動フロー制御の動作がrtsとctsピンのiomuxの設定だけであることに注意する必要があります。 ハードウェア自動フロー制御を可能にする実際の動作はUARTドライバにあります。 ハードウェア自動フロー制御を使わなくても、rtsとctsピンのコンフィギュレーションは削除できます。

### 2.4 ボードレート構成 {#24-baud-rate-configuration}

UART のボード率 = 働くクロック源/内部周波数分岐係数/16. 作業クロックソースが24Mクリスタル発振器によって直接提供されると、UARTは必要なバウド率を得るために内部周波数係数を使用します。 PLL周波数分割によるCRUモジュールによって作業クロックソースが供給されると、UARTバウドレートは、作業クロックソースの1/16です。 UARTが実際に設定できるバウドレートと、このバウドレートに基づくデータ伝送の安定性は、主にUART作業時計部門戦略によってソフトウェアで決定されます。 現時点では、UARTドライバーは、設定されたバウドレートに応じて、必要な作業クロック周波数を自動的に取得します。 UARTの作業クロック周波数は、次のコマンドでqueriedすることができます。

```text
cat /sys/kernel/debug/clk/clk_summary | grep uart
```

Rockchip UARTは、一般的に使用されるボードレートの安定的なサポートを保証します 115200, 460800, 921600, 1500000, 3000000, 4000000, など 特殊なバウドレートについては、作業クロック周波数分裂戦略を変更してサポートする必要があります。

### 2.5 DMA の使用 {#25-use-dma}

UART は、データ量が大きいときだけ CPU の負荷を減らすことのより明らかな効果を作り出す DMA の移動モードを使用します。 通常の状況下では、割込み転送モードと比較して、DMA転送モードを使用してUARTは必ずしもデータ伝送速度を増加させません。 一方、CPU性能は今非常に高く、伝送ボトルネックは周辺機器にあります。 一方、DMA を始めて、余分なリソースを消費する必要があります。UART データは不確実な長さの特徴を持っているので、DMA 伝送効率が低下します。 そのため、一般的な割込み伝送モードをデフォルトで使用することをお勧めします。次の印刷は以下になります。

```text
failed to request DMA, use interrupt mode
```

DMA チャネルリソースがタイトなシナリオでは、TX DMA 送信をオフにすることを検討することができます。次のプリントが表示されます。

```text
got rx dma channels only
```

### 2.6 ハードウェア自動フロー制御を使用する {#26-use-hardware-automatic-flow-control}

UART がハードウェア自動フロー制御を使用する場合は、UART ドライバーがハードウェア自動フロー制御機能を有効にし、cts と rts フロー制御ピンの iomux が dts で切り替えられていることを確実にする必要があります。 ハードウェア自動フロー制御を高域(1.5M ボード率以上)と大容量のシナリオで使用することをお勧めします。つまり、4線の UART を使用します。

### 2.7 シリアルポートを使用してシステムを目覚めさせます {#27-use-serial-port-to-wake-up-the-system}

シリアルポートのウェイクアップ機能は、システムがスタンバイにあるときにシリアルポートをオープンし、シリアルポートの中断をウェイクアップソースとして設定することです。 使用するときは、dts に次のパラメーターを追加する必要があります。

```text
&uart1 {
    wakeup-source;
};
```

シリアルポートウェイクアップシステムは、信頼のファームウェアを同時に変更する必要があることに注意してください。サポートについては、Rockchipにお問い合わせください。

### 2.8 デバイス登録 {#28-device-registration}

dts で UART を有効にすると、システム起動ログに次の対応するプリントが表示されるので、デバイスが正常に登録されたことを示します。

```text
fe650000.serial: ttyS1 at MMIO 0xfe650000 (irq = 67, base_baud = 1500000) is a
16550A
```

通常のシリアルデバイスは、dtsのエイリアスに応じてシリアルポートを数え、ttySxデバイスとして登録します。 dts のエイリアスは以下の通りです。

```text
aliases {
    serial0 = &uart0;
    serial1 = &uart1;
    serial2 = &uart2;
    serial3 = &uart3;
    ......
```

ttyS1 に uart3 を登録する必要がある場合は、次の変更を行うことができます。

```text
aliases {
    serial0 = &uart0;
    serial1 = &uart3;
    serial2 = &uart2;
    serial3 = &uart1;
    ......
```

## 3. . コンソールとして {#3-as-a-console}

### 3.1 ドライバーパス {#31-driver-path}

RockchipUARTはコンソールとして使用され、fiq_debuggerプロセスを使用します。 Rockchip SDK は、uart2 を ttyFIQ0 デバイスとして構成します。 以下のドライバファイルを使用します。

```text
drivers/staging/android/fiq_debugger/fiq_debugger.c # 驱动文件
drivers/soc/rockchip/rk_fiq_debugger.c              # kernel 4.4及之后的平台实现
arch/arm/mach-rockchip/rk_fiq_debugger.c            # kernel 3.10平台实现
```

### 3.2 メニュー設定 {#32-menuconfig-configuration}

Linuxカーネルの異なるバージョンでは、fiq_debugger に関連するメニュー構成は、次のパスオプションにあります。

```text
Device Drivers  --->
    [*] Staging drivers  --->
        Android  --->
```

RockchipSDKのデフォルト設定を使用することをお勧めします。

### 3.3 dts の設定 {#33-dts-configuration}

Linuxカーネル 4.19 RK3568 を例にとり、dts の fiq_debugger ノード構成は以下の通りです。 fiq_debugger と通常のシリアルポートは相互に排他的であるため、対応する通常のシリアルポート uart ノードは fiq_debugger ノードが有効になった後に無効化する必要があります。

```text
chosen: chosen {
    bootargs = "earlycon=uart8250,mmio32,0xfe660000 console=ttyFIQ0";
};

fiq-debugger {
    compatible = "rockchip,fiq-debugger";
    rockchip,serial-id = <2>;
    rockchip,wake-irq = <0>;
    /* If enable uart uses irq instead of fiq */
    rockchip,irq-mode-enable = <1>;
    rockchip,baudrate = <1500000>;  /* Only 115200 and 1500000 */
    interrupts = <GIC_SPI 252 IRQ_TYPE_LEVEL_LOW>;
    pinctrl-names = "default";
    pinctrl-0 = <&uart2m0_xfer>;
    status = "okay";
};

&uart2 {
    status = "disabled";
};
```

いくつかのパラメータは、ロックチップ、シリアルID: UART番号が使用されます。 シリアル ID を異なる UART に変更すると、fiq_debugger デバイスは ttyFIQ0 デバイスとして登録されます。ロックチップ、irq-mode-enable: irq 割り込みを使用する 1 に構成し、0 に fiq 割込みを使用するようにします。割込み: 補助割込み設定は、デフォルトを維持します。

### 3.4 parameter.txtの設定 {#34-parametertxt-configuration}

Linuxカーネル 3.10 と Linux カーネル 4.4 を使用する場合は、parameter.txt ファイルのコンソールの次の特定のコマンドがあることを確認してください。

```text
CMDLINE: console=ttyFIQ0 androidboot.console=ttyFIQ0
```

## 4. . ドライバーデバッグ {#4-driver-debugging}

Rockchip UART デバッグは、Rockchip FAE から入手できるテストプログラム ts_uart.uart、2つのテストファイル send_0x55 および send_00_ff を提供します。 開発ボードの実行可能なパスに、adbツールを通してテストプログラムを配置します。 たとえば、データパスに次の場所を置きます。

```text
adb root
adb remount
adb push ts_uart.uart /data
adb push send_0x55 /data
adb push send_00_ff /data
```

開発ボードのテストプログラムの権限を変更します。

```text
su
chmod +x /data/ts_uart.uart
```

プログラムヘルプを取得するには、次のコマンドを使用します。

```text
console:/ # ./data/ts_uart.uart

 Use the following format to run the HS-UART TEST PROGRAM
 ts_uart v1.1
 For sending data:
 ./ts_uart <tx_rx(s/r)> <file_name> <baudrate> <flow_control(0/1)> <max_delay(0-
100)> <random_size(0/1)>
 tx_rx : send data from file (s) or receive data (r) to put in file
 file_name : file name to send data from or place data in
 baudrate : baud rate used for TX/RX
 flow_control : enables (1) or disables (0) Hardware flow control using RTS/CTS
lines
 max_delay : defines delay in seconds between each data burst when sending.
Choose 0 for continuous stream.
 random_size : enables (1) or disables (0) random size data bursts when sending.
Choose 0 for max size.
 max_delay and random_size are useful for sleep/wakeup over UART testing. ONLY
meaningful when sending data
 Examples:
 Sending data (no delays)
 ts_uart s init.rc 1500000 0 0 0 /dev/ttyS0
 loop back mode:
 ts_uart m init.rc 1500000 0 0 0 /dev/ttyS0
 receive, data must be 0x55
 ts_uart r init.rc 1500000 0 0 0 /dev/ttyS0
```

### 4.1 データ送信のテスト {#41-test-sending-data}

試験で送信されるコマンドは、send_0x55とsend_00_ffが送信するファイルです。

```text
./data/ts_uart.uart s ./data/send_0x55 1500000 0 0 0 /dev/ttyS1
./data/ts_uart.uart s ./data/send_00_ff 1500000 0 0 0 /dev/ttyS1
```

成功する伝送は、USBからUARTボードにPCに接続でき、PC上のシリアルポートデバッグツールが確認に使用できます。

### 4.2 データ受信のテスト {#42-test-receiving-data}

試験で受けたコマンドは、以下のとおりです。receive_0x55は受信したファイルです。

```text
./data/ts_uart.uart r ./data/receive_0x55 1500000 0 0 0 /dev/ttyS1
```

パソコン側のシリアルポートデバッグツールを使用してデータを送信できます。 試験プログラムが自動的にU(0x55)が正しく受信されていることを検出します。 他の文字が検出された場合、16進数のASCIIコード値が印刷されます。 受付が正しいか確認することができます。

### 4.3 内部ループバックをテストして下さい {#43-test-internal-loopback}

テストのコマンドループバックは、次のようになります。

```text
./data/ts_uart.uart m ./data/send_00_ff 1500000 0 0 0 /dev/ttyS1
```

Ctrl+Cを押してテストを止め、次のようにエンドログを観察できます。 送信されたデータと受信したデータを一貫性のあるかを比較します。

```text
Sending data from file to port...
send:1172, receive:1172 total:1172 # 收发数据一致,测试成功
send:3441, receive:3537 total:3441 # 收发数据不一致,测试失败
```

試験が失敗した場合、現在のシリアルポートやその他のプログラムに同じシリアルポートを同時に使用している問題があることを意味しています。 シリアルポートを開くプログラムが確認するために、次のコマンドを実行できます。

```text
lsof | grep ttyS1
```

### 4.4 テストフロー制御 {#44-test-flow-control}

CTSをテストするには、まずCTSピンレベルを手動で引き込み、次のコマンドを使用してデータを送信します。

```text
./data/ts_uart.uart s ./data/send_0x55 1500000 1 0 0 /dev/ttyS1
```

CTSレベルが高まると、データの送信がブロックされます。 CTSレベルを低レベルに解除すると、ブロックされたデータは送信されます。 RTSをテストするには、RTSピンレベルが正常にプルアップし、ダウンできるかどうかを測定することで確認します。

{% endraw %}
