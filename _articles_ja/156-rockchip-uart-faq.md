---
title: 'Rockchip UARTのよくある質問: ボードレート、ピン、インタールプト、DMAおよびブート診断'
description: 'Rockchip UARTのよくある質問: ボードレート、ピン、インタールプト、DMAおよびブート診断'
excerpt: 'Rockchip UARTのよくある質問: ボードレート、ピン、インタールプト、DMAおよびブート診断'
translation_key: 156-rockchip-uart-faq
slug: 156-rockchip-uart-faq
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

# Rockchip UARTのよくある質問: ボードレート、ピン、インタールプト、DMAおよびブート診断

中国語V1.1.0の13章の完全翻訳。 ソースは、カーネル3.10、4.4、4.19、RK3568レジスタの例で、RockchipLinuxプラットフォームをカバーしています。 中国語、英語、ロシア語、ドイツ語の翻訳は中国語のみで、英語の原文は存在しません。

ArmSoMプラットフォーム参照のみ:ボードSOC、SDK/BSP、カーネルドライバ、DTSピンマック、電圧レベル、外部回路を確認します。 ユニバーサルボードのサポートは主張されていません。 ソースにスタンドアローンの技術的な図が発生しません。すべてのコード、ログ、構成はコピー可能なテキストのままです。 ソースコードの記述はArmSoM測定ではありません。 レジスタ、フラッシュ、その他のハードウェアコマンドを実行していません。

> 直接アクセスを登録し、時計の変更やコンソールを無効にすると、通信を解除したり、デバッグアクセスを削除したり、ブートを防ぐことができます。 チップ TRM/BSP に対して検証します。他のチップでは RK3568 アドレスを再使用しないでください。 ソースは、115200 を 2.1 の結晶/PLL 境界として使用しますが、1.5M で 2.2.3; この矛盾は未解決のままであり、普遍的なドライバールールではありません。 RS232サポートのソースステートメントは、SOCピンがRS232電圧を許容しないことを意味していません。 物理的なレベルとトランシーバーを確認します。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipカーネル](https://github.com/rockchip-linux/kernel)

## 1. . 利用条件 {#1-usage}

### 1.1 関連文書 {#11-related-documents}

このFAQを使用する前に、UARTの機能、使用、デバッグを理解するためにRockchip_Developer_Guide_UBoot_Nextdev_CN(RockchipU-ボットUART開発)のUARTチャプターとRockchip_Developer_Guide_UART_CN(RockchipU-Boot UART開発)をお読みください。 同じ症状は、アプリケーションやハードウェア/ソフトウェアプラットフォームに応じて異なるソリューションを必要とする場合があります。 ソースは、RockchipSDKのUART伝送と受信を基本とした状態です。 古いSDKでは、現在のSDKソースを取得し、UARTドライバを比較します。 支援が必要な場合は、RockchipRedmineを通じてFAEにお問い合わせください。

### 1.2 ブートのログ {#12-boot-logs}

UARTの問題が発生した場所を特定し、ターゲット診断が可能な各ブートステージの特異的なメッセージ。 Rockchip開発ボードの電源オンまたはリセット後、典型的なRK356xログと注目すべきメッセージは以下の通りです。

```text
DDR Version <version information>        # DDR阶段(TPL阶段)打印
...
U-Boot SPL board init                    # Miniloader阶段(SPL阶段)打印
U-Boot SPL <version information>
...
INFO:    Preloader serial: 2             # Trust阶段(BL31阶段)打印
NOTICE:  BL31: <version information>
NOTICE:  BL31: Built : <version information>
...
I/TC: Rockchip release version: 1.0      # OP-TEE阶段(BL32阶段)打印
I/TC: OP-TEE version: <version information>
...
U-Boot <version information>             # U-Boot阶段打印
Model: Rockchip RK3568 Evaluation Board
PreSerial: 2, raw, 0xfe660000
DRAM:  2 GiB
Sysmem: init
...
Starting kernel ...
[    0.000000] Booting Linux             # Linux Kernel earlycon打印
[    0.000000] Linux version <version information>
[    0.000000] Machine model: Rockchip RK3568 EVB2 LP4X V10 Board
[    0.000000] earlycon: uart8250 at MMIO32 0x00000000fe660000
[    0.000000] bootconsole [uart8250] enabled
...
[    0.193783] console [ttyFIQ0] enabled # 切换到fiq_debugger打印
[    0.194484] bootconsole [uart8250] disabled
...
[    0.411356] Serial: 8250/16550 driver # 普通UART初始化
[    0.412586] fe650000.serial: ttyS1 at MMIO 0xfe650000 (irq = 67, base_baud = 1500000) is a 16550A
[    0.413461] fe690000.serial: ttyS5 at MMIO 0xfe690000 (irq = 68, base_baud = 1500000) is a 16550A
```

### 1.3 ioコマンド {#13-the-io-command}

Rockchipプラットフォームには、直接レジスタの読み込みと書き込みを行うための io コマンドが通常含まれています。 外部のAndroid SDKでは、ソースが外部に存在します。 以下は、一般的なデバッグ操作を実証するために、RK3568 UART5_M0を使用しています。 コントローラレジスタにアクセスする前に、UART5 pclk を有効にする必要があります。 適切なCRUレジスタをTRMで設定するか、次のコマンドを使用します。

```text
echo 1 > /sys/kernel/debug/clk/pclk_uart5/clk_enable_count
```

UART5のコントローラーの登録を読んで下さい:

```text
io -4 -l 0x100 0xFE690000
```

UART5が正常に動作できるように、UART5 のスクリュックを有効にします。

```text
cat /sys/kernel/debug/clk/clk_summary | grep uart5    # UART5相关时钟
cat /sys/kernel/debug/clk/sclk_uart5/clk_rate         # UART5工作时钟频率
echo 24000000 > /sys/kernel/debug/clk/sclk_uart5/clk_rate
cat /sys/kernel/debug/clk/sclk_uart5/clk_enable_count # UART5工作时钟状态
echo 1 > /sys/kernel/debug/clk/sclk_uart5/clk_enable_count
```

意図したピンに達するように、UART5_M0 IOMUX を検証します。 TRMのGRFチャプターでレジスタを探します。

```text
io -4 0xFDC60310    # uart5_iomux_sel,选择iomux group 0 或 group 1
fdc60310:  00000000 # bit 0为0,说明UART5_M0配置正确
io -4 0xFDC60020    # gpio2a1_sel和gpio2a2_sel,rx和tx的GPIO function
fdc60020:  00001331 # bit 7:4和bit 11:8均为3,说明UART5_M0 RX和TX配置正确
```

UART5 の構成は 115200 ボードの基本的な伝達そして受信のために直接登録します:

```text
io -4 0xFE690088 0x00000007 # SRR寄存器,对UART和FIFO进行reset
io -4 0xFE690010 0x00000010 # MCR寄存器,将UART配置成loopback模式
io -4 0xFE69000C 0x00000080 # LCR寄存器,div_lat_access置1
io -4 0xFE690000 0x0000000D # DLL寄存器,配置波特率分频系数
io -4 0xFE690004 0x00000000 # DLH寄存器,配置波特率分频系数
io -4 0xFE69000C 0x00000003 # LCR寄存器,div_lat_access清0和配置UART协议参数
io -4 0xFE690010 0x00000000 # MCR寄存器,将UART配置成一般模式
io -4 0xFE690004 0x00000001 # IER寄存器,打开接收中断
io -4 0xFE690008 0x00000041 # FCR寄存器,打开FIFO,FIFO触发阈值配置为1/4
io -4 0xFE69009C            # SRT寄存器,读写RX FIFO触发阈值
io -4 0xFE6900A0            # STET寄存器,读写TX FIFO触发阈值
io -4 0xFE690000 0x00000055 # THR寄存器,发送“U”,0x55
io -4 0xFE690000            # RBR寄存器,上位机发送“U”,读取到0x55
```

DLLとDLHの設定前に、LCRビット7(div_lat_access)を1に設定します。 以前は、MCRビット4(ループバック)を1に設定して、UARTをループバックモードに配置します。 それ以外の場合、DLL/DLH が構成されている間 RX の外部干渉は UART を忙しい状態に置くことができ、LCR ビット 7 が 0 にクリアされ、エラーを引き起こします。

### 1.4 他の出力を抑制して下さい {#14-suppress-other-output}

デバッグ中に、他の出力を抑制します。

```text
su
echo 0 > /proc/sysrq-trigger
```

## 2. . ボードレート {#2-baud-rate}

与えられたバウド率での操作は、主にUART内部ディバイダーとCRUクロックディビジョン戦略に依存します。 内部ディバイダーはDLL/DLHによって制御されます。 CRU作業時計は通常、uart_sclkと呼ばれ、バウドレートへの16:1の関係を持っている必要があります。 精度のために、115200、460800、921600、1.5M、3Mまたは4Mなどの一般的なレートを使用してください。 Rockchipは標準外レートを保証するものではありません。 フレームワークの追加の標準レートについては、include/uapi/asm-generic/termbits.hを参照してください。 RockchipUART IPは、最大4Mまでの安定した動作をサポートしており、より高い速度は保証されず、UTAフレームワークの変更を必要としています。 uart_sclk バックエンド sign_off 制約は通常 100MHz です。特別なアプリケーションでも 6M ボードを超えてはいけません。 SDKが古い場合は、RockchipにUARTソースを更新してください。

### 2.1 時計事業部 {#21-clock-division}

Linuxカーネル4.19の場合、これらのドライバファイルと関数を調べます。

```text
drivers/tty/serial/8250/8250_dw.c    # dw8250_set_termios
drivers/clk/clk-fractional-divider.c # clk_fd_set_rate
drivers/clk/rockchip/clk.c           # rockchip_fractional_approximation
```

dw8250_set_termios でん drivers/tty/serial/8250/8250_dw.c 115200までのレートで24Mクリスタルを選択し、115200を超えるCRU制御PLLを選択します。 特別料金については、CRU分裂は大きなエラーが発生する可能性があります。クロックを2回リクエストすると、次のことができます。 sclk_rate = baud_rate x 16 x 2 の x ジッタを削減するために、CRUの僅かな分裂剤は20時間の関係の制約を持っています。 UARTは独自の内部ディバイダーを持ち、この制限を外すと、一般的な信号要件を満たすことができます。 おすすめ CLK_FRAC_DIVIDER_NO_LIMIT でん rockchip_fractional_approximation でん drivers/clk/rockchip/clk.c . . . 古いSDKはパッチを欠いているものもあります。RockchipFAEから入手してください。

### 2.2 ケース {#22-cases}

#### 2.2.1 不正なボード測定 {#221-incorrect-baud-measurement}

常に、診断時にバウドレートを測定するためにオシロスコープを使用します。キャプチャされたUART TX波形のみが実際のレートを与えます。 ロジックアナライザーまたはUSB-UART測定は信頼性が低い場合があります。 比較3つの値:TXで測定されたバウドレート、報告されたUARTの作業クロック周波数、および分岐戦略からの理論的な作業クロック周波数。 報告された時計が正しいが、測定された小屋が間違っている場合は、測定手順を確認してください。 計算された入力クロックが異なる場合、クロックディビジョン戦略を変更したり、別の不正レートを試したりします。

#### 2.2.2 使用中のエラー、再起動後の正常 {#222-errors-during-use-normal-after-reboot}

老化テストなどの長時間の動作が現れた場合、ディバイダー戦略で選択したソースを確認してください。 CRU PLL ソースの場合、失敗前後の PLL 設定を比較します。 UART は動作クロックに依存します。中断/再開または周波数のスケーリングは、実際の PLL 周波数を変更し、送信中にバウドを変更することができます。

#### 2.2.3 故障スイッチ高から低バウド {#223-failure-switching-from-high-to-low-baud}

低音から高音域に切り替えるが、逆に失敗すると、UARTクロックがCRUと水晶のソース間で正しくスイッチすることを確認してください。 Rockchipは、通常、24MHzクリスタルを使用しています。 16:1の関係で、1.5Mを超えるレートは、CRU PLLを使用する1.5M以上の結晶と速度を使用します。 報告されたUARTクロック情報を比較し、問題が見つけられる前に、問題の後に。

## 3. . ピン 多重交換 {#3-pin-multiplexing}

UART信号は、通常、複数のIOMUXグループを持っています。 設定と、失敗時に、GRFレジスタの設定をioで読み戻します。GPIOピン機能は、マルチプレックスモジュール間でUART関数を選択する必要があります。uart_iomux_selは、コントローラーの目的グループ全体を選択しなければなりません。 GRF の pinctrl コードは通常設定が含まれていますが、手動で追加され、Rockchip はグループが完全で正しいことを保証することができません。実際のレジスタ値を確認してください。

### 3.1 ケース {#31-cases}

#### 3.1.1 TX は複数の IOMUX グループで動作するが、RX は動作しない {#311-tx-works-on-multiple-iomux-groups-rx-does-not}

IOMUXはピン利用率を高め、UARTコントローラー1台は1グループだけ選択できます。 RX による成功したグループ切り替えを確認します。 UART M0とM1のTXピンは選択スイッチがないため、両方のピン関数がUARTに設定されている場合に両方のデータを出力できます。 RXには選択スイッチがあるので、RXピンは同時にUARTデータを受信できません。

#### 3.1.2 UART は別のモジュールが有効になった後失敗します {#312-uart-fails-after-another-module-is-enabled}

他のモジュールは、共有された IOMUX レジスタを再構成し、 UART 転送を破損させる可能性があります。 一般的な競合には、PWMのバックライト、SDMMCブートストレージ、JTAG(強制的なjtagは無効にする必要があります)が含まれます。 コンソールUARTピン機能を共有するモジュールに特に注意を払ってください。 競合の破損したコンソール出力。 影響を受けたピンの IOMUX 関数はこれを診断するために登録します。

## 4. . ピンレベル {#4-pin-levels}

UART ピンのレベルの通信障害が強い。 TX と RX は、内部プルアップを通常使用しています。一部の古い Rockchip プラットフォーム RX は、デフォルトのプル設定を保持している間にプルアップされます。 カーネル DTS の RX/TX レベル構成、チップデータシートに対して I/O ドメイン設定 (1v8 または 3v0) を直接測定し、正しい電圧で RX/TX が高まるかどうかを直接測定します。 ハードウェアサポートのためのRockchipのハードウェアエンジニアに連絡して下さい。

### 4.1 ケース {#41-cases}

#### 4.1.1 PCBの設計間違い {#411-pcb-design-errors}

ソフトウェア設定が正しい場合は、PCBを検査します。ただし、RX / TXトレースや、タイドハイ/ロートをトレースするのは限られていません。 CTSで外部強制的に高流量でフロー制御を有効にしました。 不一致周辺レベル、誤った電圧または欠落漏れ防止。

#### 4.1.2 ハードウェア設計は破片の変形に一致しません {#412-hardware-design-does-not-match-chip-variant}

Rockchipの家族には、サフィックスによって識別される異種が含まれています。 参照ハードウェア設計に使用するチップマニュアルが、配置されたバリアントにマッチすることを確認します。 そのような問題を調査するとき、RockchipEVBのテストを繰り返し、ピンレベルを検査します。

#### 4.1.3 周辺TXはホストRXの低い引きません {#413-peripheral-tx-cannot-pull-host-rx-low}

周辺機器TXがホストRXを低く引き出すことができない場合は、他のGPIOピンを低く引っ張るかどうかを最初にチェックします。 ホストと周辺機器と周辺機器のレベルのシフトコンポーネントを検査し、周辺機器が十分な駆動強度を持っているかどうかを確認します。

## 5. .. インタールプト {#5-interrupts}

UART 割込みには TX と RX が含まれている。 コントローラーは一般的に FIFO を使用するため、FREF の設定で割込みを解析する。 主演:IERは割込み可能。 0x80 PTIME(プログラム可能なTHREインタールプモードを有効にする)は、TX FIFOのしきい値で初期にTHRIをトリガーすることにより、中断駆動送信を改善し、次の転送の準備を行います。 0x08 MSI (Modem Status Interrupt) は、UARTモデムによってトリガーされた4つの優先順位です。関連するレジスタはMCR / MSRです。 0x04 RLSI(受信線ステータス中断)は、最も優先順位が高く、オーバーラン/パーリティ/フラミングエラー、ブレイク割込みおよびアドレス受信割込みをカバーしています。関連するレジスタはLCR / LSRです。 0x02 THRI(トランジターホールディング登録中断)、第三優先、PTIMEがオフの場合、TX FIFOが空の場合、またはPTIMEがオンになっている場合、閾値の下にある/降下に達した場合。 0x01 RDI(受信データ中断)、RXデータが到達/終了したときに2番目の優先順位、またはRX FIFOのデータを持っているときのタイムアウトに、または、新しいデータは4文字の時間に到着しません。 IIR は、トリガーのサブインタールプを識別します。 IER が有効になっている4種類に加えて、スピー 検出 インサートは5番目、最低優先タイプです。

FCRは、RX/TX FIFOのしきい値と関連する設定を制御するFIFO制御レジスタです。

### 5.1 ケース {#51-cases}

#### 5.1.1 受信中断しきい値 {#511-receive-interrupt-threshold}

FCRのRX FIFOトリガーレベルは重要である。 RockchipRX FIFOは、一般的に64または32バイトであり、4つのレベルをサポートしています:2'b00:FIFOの1文字; 2'b01:FIFO 1/4フル; 2'b10:FIFO 1/2フル; 2'b11:FIFO 2フル以下。 閾値のプロセスがデータを受信したのを遅らせますが、割込みでCPUを消費します。 デフォルトは、通常半満です。 UART_FCR_R_TRIG_10 の serial8250_do_set_termios() を drivers/tty/serial/8250/8250_port.c に変更します。 受信エラーの場合、2'b00 を試して、受信した文字が中断をトリガーします。

## 6. .. ダイバーシティ {#6-dma}

Rockchip は、通常 PL330 DMA を使用します。一部のチップは DW を使用します。 チップ TRM を確認してください。 他には述べていない、このセクションではPL330に懸念しています。 可変長UARTデータには、特別なPL330戦略が必要です。 DMA のデフォルトでは、バースト長 1 でモードを破棄します。各バイトはリクエストをトリガーします。 以下はPL330特性です。 デフォルトの UART 割込みモード FIFO しきい値 2'b10 (半額 FIFO) はこの DMA の設定に一致しませんので、FCR が 2'b00 (一バイト) に変更されることを確認してください。割込みセクションを参照してください。 効率性を向上させるために、両端はデータを厳密にバーストの長さに整列し、最終的なパケットをパディングすることができます。 破裂長は、UART FIFOのしきい値に一致しなければなりません。 DMA 受信時、バースト長としきい値が 1 バイトを超える場合、最後のパケットはパッドを入れられず、タイムアウト機構により CPU 割込みでパケットが受けられます。 CPU および DMA 受信は、データ損失を危険にさらす、競争します。 DW DMAは、この問題はありませんが、コントローラーの設定を一貫して保つために同じスキームを使用します。 DMA 操作中は、転送の開始/終了位置と DMA コントローラーが次の転送を開始する前に状態を有効にします。

### 6.1 ケース {#61-cases}

#### 6.1.1 DMA の構成はカーネル間で異なっています {#611-dma-configuration-differs-between-kernels}

OS のアップグレード後、DTS DMA の設定をブラインドで再利用することで、カーネルバージョンが異なるため問題が発生する可能性があります。 例えば、カーネル4.4は周辺機器のreq型バーストを使用し、カーネル4.19では、Arm、pl330-periph-burstをバーストモードに使用します。

#### 6.1.2 断続的な DMA 受信損失の高い詐欺 {#612-intermittent-dma-reception-loss-at-high-baud}

高速度で、DMA RXは円周オーバーフローバッファを使用します。 小さなバッファは、未読のデータを書き上る可能性があり、断続的な損失を引き起こす可能性があります。 drivers/tty/serial/8250/8250_dma.cでserial8250_request_dmaでrx_sizeを増加させよう; 1 PAGE_SIZEは4kです。

## 7. . ハードウェアフロー制御 {#7-hardware-flow-control}

1.5M ボードで、または大きいデータ量のためにハードウェア自動フロー制御(四線式 UART)を使用します。 RTS/CTS を追加することで、DMA 単独でより伝送信頼性が向上します。 RockchipUARTでソフトウェアフロー制御は使用しないでください。

### 7.1 ケース {#71-cases}

#### 7.1.1 フロー制御を有効にした後は送信できません {#711-cannot-send-after-enabling-flow-control}

ハードウェアの問題は、通常です。 PCBの設計エラーや障害がCTSを高く強制するか、またはピアRTSが高/低に切り替えることができないかを確認し、接続後にローカルCTSの高い状態を保持するかどうかを確認してください。

## 8. . 受信エラー {#8-reception-errors}

受信障害とは、データや破損したデータがないことを意味します。 ハードウェア:内部RXのプルアップ、外的な電圧/current、破片ピン レベルを確かめ、よりよいUSBシリアル ケーブル/アダプターを試みて下さい。 ドライバー: io を使用して IER の割り込みを無効にし、受信テストを実行し、保持されたデータに対して RFL を検査します。 FCR RX のしきい値が要件を満たしているかどうかを確認してください。 アプリケーション: UART FIFO からデータを削除することを確認します。他のプログラムでは同じ UART を使用しず、報告/処理は RX のしきい値と一致し、受信バッファは十分に大きいです。

古いSDKについては、更新されたUARTソースのRockchip FAEにお問い合わせください。 セクションをよく読んで、Rockchip_Developer_Guide_UART_CNのデバッグ方法と組み合わせてください。

### 8.1 ケース {#81-cases}

#### 8.1.1 ピア伝送が適切でない {#811-incorrect-peer-transmission}

障害がローカルの受信であるか、または不正確なピア伝送であるかどうかを決定します。, oscilloscope または USB-UART アダプターを使用して. チェックがローカルの受信を正しく表示している場合は、相手の送信されたデータを慎重に確認します。

#### 8.1.2 大型受付はセグメント化 {#812-large-receptions-are-segmented}

割込み転送モードを使用して、FCRのFIFO閾値を確認してください。 UART は、IIR ID を読み取り、別々のプロセス/レポート 4'b0100 (RX しきい値) と 4'b1100 (RX タイムアウト) を読み込みます。 レポートロジックがアプリケーション要件を満たしているかどうかを確認します。 max_count は、カーネル 3.10 では、drivers/tty/serial/rk_serial.c の receive_chars で、カーネル 4.4/4.19 では、drivers/tty/serial/8250/8250_port.c の serial8250_rx_chars と一致しなければなりません。

#### 8.1.3 遅延したアプリケーションが読み込まれる {#813-delayed-application-reads}

Linuxカーネルはリアルタイムシステムではありません。 UART は、Work Queue を介してアプリケーションにデータを報告します。ブロックされたキューは読み込みを遅らせることができます。 カーネル 3.10 では、UART フレームワークは、このパッチで、より応答性を高めるための中断ベースのレポートを提供しています。

```text
diff --git a/drivers/tty/serial/rk_serial.c b/drivers/tty/serial/rk_serial.c
index 9870873c1200..ff81be78a53a 100644
--- a/drivers/tty/serial/rk_serial.c
+++ b/drivers/tty/serial/rk_serial.c
@@ -2074,6 +2074,9 @@ static int serial_rk_probe(struct platform_device *pdev)
        up->port.uartclk = 24000000;
 #endif

+       /* update recv data quickly instead of workqueue */
+       up->port.flags |= UPF_LOW_LATENCY;
```

Kernel 4.4と4.19はUARTフレームワークでWork Queueのレポートのみをサポートしました。 厳密な実時間条件のためのRTOSを使用して下さい。

## 9. . 周辺機器やコントローラー {#9-peripherals-and-other-controllers}

Bluetooth、WIFI、NFC またはその他のコントローラーの場合、まず、どのエンドポイントが失敗するかを決定します。 デバイスプロトコルアナライザまたは2つのUSB-UARTアダプタを使用して、ホストRX / TXでトラフィックをキャプチャします。 ホストが失敗した場合、ローカルに調査する。そうしないとデバイスサプライヤーで動作します。 パターンの誤差バイトの位置、数、値を分析します。 特別な条件下でUARTに書き込むプロセスから、特に初期段階の出力がコンソールUARTを通常のポートに変換したときに余分なバイトが来るかもしれません。 データの欠落については、別のモジュール/プロセスが消費されたか、UARTが正しく設定されているかどうかを確認してください。 DMA では、DMA セクションに従って設定を確認します。

### 9.1 ケース {#91-cases}

#### 9.1.1 Bluetooth 転送エラー {#911-bluetooth-transfer-errors}

1.5M ボード以上の大きなデータボリュームで Bluetooth の場合、ハードウェアフロー制御で 4 ワイヤー Bluetooth を選択します。 長時間のテストが行われたソースレポートでは、ヘッドセット/スピーカーを使用する場合でも、DMAでも2線のBluetoothで再生が停止する様子が示されています。 ボトルネックはBluetoothモジュールを中心にあるので、ホスト側最適化は解決できません。 最初にサプライヤーのファームウェアを確認し、OSのアップグレードとともに更新します。 ホスト診断用のピンレベルとIOMUXセクションを使用します。 4線式Bluetoothでは、RTS ピンクセルは Bluetooth ノードで切り替えられます。CTS ピンクセルは UART ノードで切り替えられます。 これにより、サスペンス/再開戦略が進み、ウェイクアップ時の受信安定性が向上します。 2線式 DMA Bluetooth は、リングバッファが欠落しているか警告する可能性があります。実際のユースケースの DMA バッファを構成します。

#### 9.1.2 RS485エラー {#912-rs485-errors}

RockchipUARTがRS485をサポートし、RS232のみをサポートするものではありません。 そのため、RS485 には外部コンバーターが必要です。 RS485が失敗したら、ハードウェア回路と信号レベルを調べます。

## 日 時 コンソール出力 {#10-console-output}

Rockchipコンソール出力は、fiq_debuggerを使用します。 FIQ は、グローバル割込みを無効にしているため、出力先のメモリにデータが書かれています。 CONFIG_RK_CONSOLE_THREAD=y を有効にします。 コード/設定のRockchip_Developer_Guide_UART_CNを参照。古いSDK用のRockchip FAEから更新されたfiq_debuggerソースを入手してください。 すべてのステージは同じバウドレートを使用する必要があります。 出力を無効にするか、別のUARTに移動するセクションを参照してください。 大量のデータを印刷する際に、ネジ込み式バッファをドライバーに拡大する FIFO_SIZE をドライバーに増加させます。

### 10.1 ケース {#101-cases}

#### 10.1.1 シェルは多くのコンソールテストコマンドでハングアップ {#1011-shell-hangs-under-many-console-test-commands}

コンソールを通して多くのコマンドを送信して、自動応力テスト中に一般的に発生します。 Android シェルはハングできます。代わりに BusyBox ベースのシェルまたは bash を使用します。

#### 10.1.2 運送リターンと新改行 {#1012-carriage-return-and-newline}

コンソール出力は、キャリッジリターン`\r`(0x0D)と、特に新しい`\n`(0x0A)をよく処理します。 UARTがターミナルに改行を出すと、一般的にはキャリッジリターンを差し込みます。 ASCII UARTトラフィックをチェックする際に、0x0Dと0x0Aに特に注意を払う。

## 11.11.11 サスペンド、ウェイクアップ、パワー消費量 {#11-suspend-wake-up-and-power-consumption}

RockchipUART中断/漏洩を信頼して実施 カーネルにウェイクアップソースを追加して、UARTは一時停止時にウェイクアップソースとしてアクティブのままに。 UART のウェイクアップの問題を信頼とカーネルの両方で診断します。 信頼ファームウェアをSDKバージョンにアップデートし、問題が解決しない場合は、Rockchip信託エンジニアにお問い合わせください。 厳格なサスペンドパワー制限のために、CRUフラクショナルディバイダーの消費電力を回避するために、ウェイクアップUART作業時計としてクリスタルを使用します。

## 日 時 すべての出力を無効にするか、別のUARTに移動します {#12-disable-all-output-or-move-it-to-another-uart}

UART出力は、通常、DDR、Miniloader、TF-A(Trusted Firmware-A)、OP-TEE、U-Boot、Kernelに及ぶ。 ステージマーカーのブートログセクションを参照してください。 すべての出力を無効にするか、別のUARTに移動する方法は2つあります。

特別なファームウェアを、無効またはリダイレクトされた印刷で使用してください。初期のRockchipプラットフォームは、この方法だけをサポートしているため、Rockchipから特別初期段階のファームウェアをリクエストします。 あるいは、パラメータの渡る: DDR Loader UART 出力パラメータの変更は初期段階を通して有効になります。カーネルは別途変更する必要があります。 パラメータの渡るは現在、主なスキームです。 古いSDKは、初期の段階では欠くことがあります。サポートのためにRockchipに連絡してください。

### 12.1 DDR の積込み機の変更 {#121-ddr-loader-changes}

DDR Loader の出力を無効化またはリダイレクトするには、rkbin/tools/ddrbin_param.txt の UART パラメータを変更します。

```text
uart id=         # UART控制器id,配置为0xf为关闭打印
uart iomux=      # 复用的IOMUX引脚
uart baudrate=   # 115200 or 1500000
```

詳細はddrbin_tool_user_guide.txtをご覧ください。 変更後、ddr.bin を次のコマンドで再生し、SDK が使用する実際の ddr.bin ファイル名を置換します。

```text
./ddrbin_tool ddrbin_param.txt path/to/ddr.bin
```

### 12.2 Uボットの変更 {#122-u-boot-changes}

U-Boot出力を無効にするには、メニュー設定でCONFIG_DISABLE_CONSOLEを有効にして、保存します。

```text
console  --->
    disable console in&out
```

U-Boot出力リダイレクトはパラメータの渡渡しと追加変更を必要としません。 board_init_f_init_serial() が arch/arm/mach-rockchip/board.c でパーシングを実施

### 12.3 カーネルの変更 {#123-kernel-changes}

#### 12.3.1 カーネル出力を無効にする {#1231-disable-kernel-output}

メニュー設定でCONFIG_SERIAL_8250_CONSOLEを無効にします。

```text
Device Drivers  --->
    Character devices  --->
        Serial drivers  --->
            [ ] Console on 8250/16550 and compatible serial port
```

同様の DTS の設定を見つけて UART ベースアドレスとコンソールパラメーターを削除します。

```text
chosen: chosen {
    bootargs = "earlycon=uart8250,mmio";
}
```

コマンドで、シリアルIDを0xffffffffにセットし、UARTピンミュークスの設定を削除します。 有効な fiq-debugger ノードを保持します。システムには、通常起動する fiq-debugger フローが必要です。

```text
fiq-debugger {
    compatible = "rockchip,fiq-debugger";
    rockchip,serial-id = <0xffffffff>;
    rockchip,wake-irq = <0>;
    /* If enable uart uses irq instead of fiq */
    rockchip,irq-mode-enable = <1>;
    rockchip,baudrate = <1500000>;  /* Only 115200 and 1500000 */
    interrupts = <GIC_SPI 252 IRQ_TYPE_LEVEL_LOW>;
    status = "okay";
    };
```

#### 12.3.2 カーネル出力の移動 {#1232-move-kernel-output}

例えば、UART2からUART3にカーネル出力を移動するには、同様のDTS設定を見つけて、UART2ベースアドレスをUART3と置き換えます。

```text
chosen: chosen {
    bootargs = "earlycon=uart8250,mmio32,0xfe670000 console=ttyFIQ0";
}
```

シリアルIDを3に設定し、UART3ピンミュークスの設定を変更します。 また、コンソール出力に使われる通常のUART3ノードを無効化します。

```text
fiq-debugger {
    compatible = "rockchip,fiq-debugger";
    rockchip,serial-id = <3>;
    rockchip,wake-irq = <0>;
    /* If enable uart uses irq instead of fiq */
    rockchip,irq-mode-enable = <1>;
    rockchip,baudrate = <1500000>;  /* Only 115200 and 1500000 */
    interrupts = <GIC_SPI 252 IRQ_TYPE_LEVEL_LOW>;
    pinctrl-names = "default";
    pinctrl-0 = <&uart3m0_xfer>;
    status = "okay";
    };
```

#### 12.3.3 コンソールを通常のUARTとして再利用する {#1233-reuse-console-uart-as-a-normal-uart}

コンソールUARTを無効化または移動した後、UARTが通常のポートとして再有効。 DTS では、コンソールを無効化/移動し、UART を解放し、通常の UART ノードを有効にします。

### 12.4 Android の変更 {#124-android-changes}

アンドロイドの回復は、コンソールを使用して停止する必要があります。, それ以外の場合は、工場出荷時リセットハング. android/device/rockchip/common/recovery/etc/init.rc のコンソールをコメントアウトします。

```text
service recovery /sbin/recovery
    #console
    seclabel u:r:recovery:s0
```

### 12.5 ケース {#125-cases}

#### 12.5.1 コンソールを通常のUARTに変換する問題 {#1251-problems-after-converting-console-to-normal-uart}

変換されたコンソールが UART に失敗した場合は、別の UART でテストを繰り返します。 他のUARTが動作する場合、ソースに直接UART出力を無効にするRockchipから特別なファームウェアを入手してから診断を続けます。 DDR周波数変更などの特殊な初期段階操作は、コンソール使用から変換されたUART上のデータをインサートまたは損失する場合があります。

## 日 時 その他の問題 {#13-other-issues}

### 13.1 ケース {#131-cases}

#### 13.1.1 カーネルは、いくつかのホストツールで起動できません {#1311-kernel-fails-to-boot-with-some-host-tools}

MobaXterm や Putty などのホストシリアルツールは、デフォルトで Xon/Xoff ソフトウェアフロー制御を有効にします。 起動時に、DDR周波数変更などの操作は、ホストが受信バッファを上回る出力を生成することができます。 ソフトウェアフロー制御は、Xoff (Control+S) を UART RX に繰り返し送信します。 Rockchip起動時に、Control+S は U-Boot Debug モードをトリガーし、通常の起動を防止します。 ソースは、ソフトウェアフロー制御が信頼性が低いため、このデフォルトは不適切と判断し、Rockchipプラットフォームでは使用されていません。 ホストツールの設定をこの場合にチェックします。

#### 13.1.2 UARTデバイス番号の変更 {#1312-change-uart-device-numbers}

UARTデバイス番号を変更するには、例えばttyS3とttyS4を交換し、DTSを以下のように変更します。

```text
aliases {
    serial3 = &uart4;
    serial4 = &uart3;
}
```

コンソールUARTと普通のUARTデバイス番号を交換するには、tty_line_name()をdrivers/tty/tty_io.cで直接変更し、数値を変更するためのテストを行います。

{% endraw %}
