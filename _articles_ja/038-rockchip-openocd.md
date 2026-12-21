---
title: 'Rockchip GNU MCU Eclipse OpenOCD: JTAG、Linux、およびベアメタルの完全なデバッグ ガイド'
description: OpenOCD のセットアップ、接続、基本および高度なデバッグ、CPU ロックアップ、RT スレッド、Linux ステッピング、ベアメタル、および KGDB に関する完全なソース由来のガイド。
translation_key: 038-rockchip-openocd
slug: 038-rockchip-openocd
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- Rockchip
- OpenOCD
- JTAG
- GDB
- KGDB
- Linux
keywords: ArmSoM Rockchip OpenOCD Eclipse JTAG SWD GDB KGDB Linux ベアメタル
excerpt: OpenOCD のセットアップ、接続、基本および高度なデバッグ、CPU ロックアップ、RT スレッド、Linux ステッピング、ベアメタル、および KGDB に関する完全なソース由来のガイド。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Rockchip GNU MCU Eclipse OpenOCD: JTAG、Linux、およびベアメタルの完全なデバッグ ガイド

GNU MCU Eclipse OpenOCD V2.0.0 (RK-KF-YF-91) のこの完全な適応には、6 つの技術的な章、コマンド、ログ、例、および 53 の技術的なスクリーンショットがすべて保持されています。中国語の PDF (41 ページ) のみが提供されました。英語とロシア語は完全な翻訳です。すべての言語で、ローカライズされたキャプションと代替テキストを含む中国語 PDF のオリジナルの図が使用されます。ソース コード、コマンド、ログ内のコメントは保持されます。英語のオリジナルの数字は主張されていません。

これは、Rockchip がカスタマイズした古いデバッグ ツールのプラットフォーム リファレンスです。ソースには RK3588、RK3568、RK3566、RK3399、RK3288、RK3368、RK3326、PX30、RK3308、RV1108、RV1126/RV1109/RV1106、RK2108、RK2206、RISCV がリストされていますが、カーネル バージョンはそのままです。列が空白。これは、現在のすべての BSP または ArmSoM ボードとの互換性を確立するものではありません。 ArmSoM [Sige7](https://docs.armsom.org/armsom-sige7) 上の RK3588 の場合でも、JTAG/SWD ルーティング、IOMUX、電圧レベル、アダプター、チップ スクリプト、シンボル、SDK/BSP、カーネル バージョンを確認してください。 ArmSoM ハードウェア検証は実行されていません。

ソースの製品バージョン テーブル (空のカーネル バージョンは保持されます):

| チップ | カーネルのバージョン |
|---|---|
| RK3588 | |
| RK3568 | |
| RK3566 | |
| RK3399 | |
| RK3288 | |
| RK3368 | |
| RK3326 | |
| PX30 | |
| RK3308 | |
| RV1108 | |
| RV1126/RV1109/RV1106 | |
| RK2108 | |
| RK2206 | |
| RISCV | |

注: 以下のソフトウェア バージョン、パッケージ ソース、およびパスはソース環境に属するものであり、現在のインストール推奨事項ではありません。デバッグにより、CPU が停止し、メモリが変更され、KGDB がトリガーされる可能性があります。認可された回復可能なテストデバイスのみを使用してください。この記事では、これらのコマンドはいずれも実行されませんでした。ソースのタイミング、ログ、障害は ArmSoM の測定値ではありません。

## 1. . プロフィール {#1-overview}

デバッグアーキテクチャは`Eclipse CDT + GNU MCU Eclipse OpenOCD + Eclipse + GDB + OpenOCD + ftdi/jlink + SoC`です。 CDTはC / C++開発ツールです。 GNU MCU Eclipse OpenOCDは、GDBとOpenOCDでCDTを接続するオープンソースプラグインです。 Eclipseはプラグインを統合します。 ARM DS-5は、Eclipseに基づいています。 GDBはGNUデバッガです。 OpenOCDはSWD / JTAGアダプターとARMやRISCVを含むアーキテクチャをサポートしています。 ソースは、FT232H USB-SWD-JWD-JTAGアダプタを使用するか、安定したアダプターと説明しています。

## 2. . オペレーティングシステム環境 {#2-operating-system-environment}

### 2.1 ウィンドウ {#21-windows}

#### 2.1.1 パッケージ openocd_eclipse.zip {#211-package-openocd_eclipsezip}

アーカイブを解凍し、ルート ディレクトリに入り、`Eclipse_for_OpenOCD V1.0.exe` を実行します。 RK ディレクトリでは、`eclipse-workspace` が事前構成されたワークスペースです。 `example` には例が含まれています。 `tools` には、GDB、JDK、および関連ツールが含まれています。 `实战视频` にはクイックスタートビデオが含まれています。 `OpenOCD` には OpenOCD ファイルが含まれています。 `SVD` (CMSIS システム ビュー記述形式) はレジスタ表示をサポートします。 `doc` にはヘルプ ドキュメントが含まれています。

#### 2.1.2 JREのインストール {#212-installing-jre}

Eclipse には JRE が必要です。ソースインストーラーは`RK\tools\jdk_8.0.1310.11_64.exe`です。

#### 2.1.3 Windows Telnetの有効化 {#213-enabling-windows-telnet}

Telnet は OpenOCD コマンド モードへのアクセスを提供します。場所は Windows のバージョンによって異なります。ソースのスクリーンショットは Windows 10 を示しています。

![Windows 10のTelnetの顧客をEnabling](/docs/rockchip-openocd/assets/cn-p07-figure1.webp)

![Windows 10のTelnetの顧客をEnabling](/docs/rockchip-openocd/assets/cn-p07-figure2.webp)

### 2.2 64 ビット Ubuntu {#22-64-bit-ubuntu}

#### 2.2.1 パッケージ openocd_eclipse.tar.gz {#221-package-openocd_eclipsetargz}

```text
 tar -xzvf openocd_eclipse.tar.gz
```

解凍したルートディレクトリに入り、`eclipse`を実行します。 RK には、デフォルトの `eclipse-workspace`、`example`、`OpenOCD`、`SVD` にレジスタの説明、`tools` に GDB などのツール、`doc` にヘルプ、`实战视频` にクイックスタートビデオが含まれています。

#### 2.2.2 依存関係のインストール {#222-installing-dependencies}

Eclipse には JRE が必要です。ソースには、バージョン 8 は必須ではないことが記載されています。

```text
 sudo add-apt-repository ppa:openjdk-r/ppa
 sudo apt-get update
 sudo apt-get install openjdk-8-jre 这⾥不⼀定要8
```

OpenOCD には libusb と libftdi が必要です。

```text
 sudo apt-get install libusb-1.0-0-dev
 sudo apt-get install libftdi-dev
```

USB デバイスのルールをコピーします。

```text
 sudo cp RK/OpenOCD/drivers/99-openocd.rules /etc/udev/rules.d/
 sudo cp RK/OpenOCD/drivers/60-openocd.rules /etc/udev/rules.d/
```

オープンソースの Capstone 逆アセンブリ ツールをインストールします。ソースは、Ubuntu 16.04 および 18.04 でのテストが成功したと報告しています。これらは現在のシステムまたは ArmSoM ハードウェアのテストではありません。

```text
 sudo apt-get install libcapstone-dev
```

## 3. . クイックスタート {#3-quick-start}

Ubuntu と Windows の UI は本質的に同じです。ソースは主に Windows を示しています。

### 3.1 ハードウェア接続 {#31-hardware-connections}

#### 3.1.1 標準 ARM 20 ピン JTAG ヘッダー {#311-standard-arm-20-pin-jtag-header}

![ARM 20ピンJTAG接続](/docs/rockchip-openocd/assets/cn-p09-figure1.webp)

#### 3.1.2 TF-to-JTAG アダプターボード {#312-tf-to-jtag-adapter-board}

![TF-to-JTAG接続](/docs/rockchip-openocd/assets/cn-p10-figure1.webp)

ソース配線イメージには TMS、TCK、および GND というラベルが付けられ、RK アーキテクチャ チップの場合は SWD、RISC-V チップの場合は JTAG が示されています。これは、図に示されているツール/チップのセットアップを説明するものであり、ターゲット ボードの回路図の確認に代わるものではありません。

#### 3.1.3 UART2/JTAGの多重化 {#313-uart2jtag-multiplexing}

![UART2/JTAG 多重接続](/docs/rockchip-openocd/assets/cn-p10-figure2.webp)

### 3.2 ソフトウェア接続 {#32-software-connection}

#### 3.2.1 ランチャーの実行 {#321-running-the-launcher}

`Eclipse_for_OpenOCD V1.0.exe` を実行します。

![Eclipse スタートアップとワークスペース](/docs/rockchip-openocd/assets/cn-p11-figure1.webp)

#### 3.2.2 チップ構成のインポート (オプション) {#322-importing-chip-configurations-optional}

通常のパッケージにはすでにチップ構成が含まれています。構成が更新、変更、または追加されたときに、示されているようにそれらをインポートします。

![チップ構成インポートエントリ](/docs/rockchip-openocd/assets/cn-p11-figure2.webp)

![チップ構成の選択とインポート](/docs/rockchip-openocd/assets/cn-p12-figure1.webp)

![チップ構成の選択とインポート](/docs/rockchip-openocd/assets/cn-p12-figure2.webp)

#### 3.2.3 対象チップの選択 {#323-selecting-the-target-chip}

![接続するチップを選択](/docs/rockchip-openocd/assets/cn-p13-figure1.webp)

![デバッグ構成のチップを選択し、接続](/docs/rockchip-openocd/assets/cn-p13-figure2.webp)

#### 3.2.4 接続成功 {#324-successful-connection}

以下は、CPU を停止した後の接続の成功を示しています。

![接続とCPU停止後のデバッグビューを完了](/docs/rockchip-openocd/assets/cn-p14-figure1.webp)

#### 3.2.5 接続の失敗 {#325-connection-failures}

##### 3.2.5.1 JTAGアダプターが検出されない {#3251-jtag-adapter-not-detected}

アダプタードライバとハードウェアを確認します。 `Rockchip_Developer_Guide_FT232H_USB2JTAG.pdf`を参照してください。 ソースOpenOCDビルドは、自動的にFT232H、FT2232HおよびJ-Linkアダプタを検出します。

![JTAGアダプター検出失敗ログ](/docs/rockchip-openocd/assets/cn-p14-figure2.webp)

##### 3.2.5.2 チップが検出されない {#3252-chip-not-detected}

ピンの接触と JTAG IOMUX が有効かどうかを確認します。必要に応じて TCK を減らします。次のメッセージは、ハードウェア/JTAG 検出は機能しているが、チップの状態が正しくないため、デバッグを続行できないことを意味します。

```text
the connection is ok, but the cpu is in incorrect state
```

これら 2 つのメッセージは、配線、IOMUX、またはピン接触の問題を示しています。

```text
please check hardware, make sure swd/jtag iomux is correct, and the pins connection is ok
please check hardware, the swdio(tms) pin is low level
```

![接続またはSWDIO/TMSレベルのエラー](/docs/rockchip-openocd/assets/cn-p15-figure1.webp)

以下のログが表示された場合は、JTAG レートを下げて再試行してください。

```text
Please, adapter speed 1000 set clk 1MHz to try again
```

## 4. . 基本的なデバッグ {#4-basic-debugging}

### 4.1 SWD/JTAG 速度の調整 {#41-adjusting-swdjtag-speed}

ハードウェアの制限によって通信が妨げられる場合は、TCK をたとえば 1000 KHz に下げます。ソースの最大値は 30000 KHz で、推奨値は 15000 KHz または 7500 KHz です。実際の適合性はボードの接続とアダプターによって異なります。

![SWD/JTAG速度の設定](/docs/rockchip-openocd/assets/cn-p15-figure2.webp)

### 4.2 静的シンボルのロード {#42-static-symbol-loading}

接続する前にこれを設定します。静的にロードできるシンボル テーブルは 1 つだけです。

![静的シンボルテーブル構成](/docs/rockchip-openocd/assets/cn-p16-figure1.webp)

### 4.3 動的シンボルのロード {#43-dynamic-symbol-loading}

Debugger Console は GDB コマンドを受け入れます。 `add-symbol-file` を使用して複数のシンボルテーブルをロードします。次のロード Linux、BL31、TPL、SPL、U-Boot はそれぞれそれぞれに読み込まれます。 Windows のバックスラッシュをフォワードスラッシュで置き換えます。 読み込み後、コールスタックが表示される前に 1 つのステップを実行します。

```text
 加载linux符号表：add-symbol-file G:/vmlinux
 加载bl31符号表：add-symbol-file T:/work/uboot/u-boot/bl31.elf

 加载tpl符号表：add-symbol-file T:/work/uboot/u-boot/tpl/u-boot-tpl
 加载spl符号表：add-symbol-file T:/work/uboot/u-boot/spl/u-boot-spl
 加载uboot符号表：add-symbol-file T:/work/uboot/u-boot/u-boot
```

![Debugger Console でシンボルをロードする](/docs/rockchip-openocd/assets/cn-p16-figure2.webp)

### 4.4 ソースパスの設定 {#44-setting-source-paths}

方法 1 では、ソース ルックアップ インターフェイスを使用します。方法 2 では、2 つのソース スクリーンショットに示されているように、デバッグ構成を使用します。

![ソースパスの設定方法2つ](/docs/rockchip-openocd/assets/cn-p17-figure1.webp)

![ソースパスの設定方法2つ](/docs/rockchip-openocd/assets/cn-p17-figure2.webp)

### 4.5 逆アセンブリの表示 {#45-viewing-disassembly}

コールスタック関数、選択したアドレス、または名前付き関数を逆アセンブルします。関数を検索するには、インポートされたシンボルが必要です。

![アドレスや機能による分解](/docs/rockchip-openocd/assets/cn-p18-figure1.webp)

![アドレスや機能による分解](/docs/rockchip-openocd/assets/cn-p18-figure2.webp)

### 4.6 ローカル変数の表示 {#46-viewing-local-variables}

![コールスタック関数のローカル変数](/docs/rockchip-openocd/assets/cn-p19-figure1.webp)

### 4.7 グローバル変数の表示 {#47-viewing-global-variables}

[式] で、[新しい式の追加] を選択し、グローバル変数名を入力します。ポインタ式も入力できます。

![グローバルな表現力を追加する](/docs/rockchip-openocd/assets/cn-p19-figure2.webp)

![変数やポインター式でデータを閲覧する](/docs/rockchip-openocd/assets/cn-p20-figure1.webp)

![変数やポインター式でデータを閲覧する](/docs/rockchip-openocd/assets/cn-p20-figure2.webp)

### 4.8 シングルステップ {#48-single-stepping}

![単一ステップのツールバーおよび制御](/docs/rockchip-openocd/assets/cn-p21-figure1.webp)

### 4.9 ブレークポイントの設定 {#49-setting-breakpoints}

ソースコードまたは逆アセンブリウィンドウにブレークポイントを設定します。

![ソースコードのブレイクポイントの設定](/docs/rockchip-openocd/assets/cn-p21-figure2.webp)

![Disassembly でブレイクポイントを設定する](/docs/rockchip-openocd/assets/cn-p22-figure1.webp)

### 4.10 メモリの表示 {#410-viewing-memory}

ソース メモリ ブラウザは 32 ビット アドレスでのみ正しく動作し、64 ビット アドレスでは問題が発生します。 64 ビット アドレスの場合は、`mdw`、`mww`、`smdw`、`smww`、`io` および関連コマンドで OpenOCD コマンド モードを使用します。

![メモリブラウザでメモリを表示](/docs/rockchip-openocd/assets/cn-p22-figure2.webp)

## 5. .. 高度なデバッグ {#5-advanced-debugging}

### 5.1 グループを登録する {#51-register-groups}

グループ化すると、大規模なレジスタ セットの検査が容易になります。

![会員登録グループ構成と表示](/docs/rockchip-openocd/assets/cn-p23-figure1.webp)

![会員登録グループ構成と表示](/assets/localized/figures/en/c576dbd94528c761d559.webp)

### 5.2 CPUの選択 {#52-selecting-a-cpu}

![ターゲットCPUの選択](/docs/rockchip-openocd/assets/cn-p24-figure1.webp)

### 5.3 安全なデバッグ {#53-secure-debugging}

製品でセキュリティ ポリシーが有効になっている場合、JTAG デバッグには認証されたキーが必要です。これは、セキュリティ ポリシーのバイパスではなく、認証エントリ ポイントについて説明します。

![セキュアなデバッグキー構成](/docs/rockchip-openocd/assets/cn-p24-figure2.webp)

### 5.4 コマンドターミナルでの OpenOCD {#54-openocd-in-a-command-terminal}

cmd で OpenOCD を開いてヘルプを表示します。その他のコマンドについては、[OpenOCD ユーザーズガイド](https://openocd.org/doc/html/General-Commands.html#General-Commands) を参照してください。ソース ビルドでは、`openocd.exe -r` がチップに接続されます。

![OpenOCD コマンドラインヘルプ](/docs/rockchip-openocd/assets/cn-p25-figure1.webp)

```text
  http://openocd.org/doc/html/General-Commands.html#General-Commands
```

別の cmd ウィンドウを開いて、`telnet localhost 4444` を実行します。あるいは、図に示すように SecureCRT を使用して Telnet セッションを確立します。

![ローカルテルネット接続からcmd](/docs/rockchip-openocd/assets/cn-p26-figure1.webp)

![ローカルテルネット接続からcmd](/docs/rockchip-openocd/assets/cn-p26-figure2.webp)

![SecureCRT を使用した Telnet 接続](/docs/rockchip-openocd/assets/cn-p27-figure1.webp)

![SecureCRT を使用した Telnet 接続](/assets/localized/figures/en/36c5a5225544cdc8b3aa.webp)

![SecureCRT で CPU を点検・切り替え](/docs/rockchip-openocd/assets/cn-p28-figure1.webp)

### 5.5 Eclipse の OpenOCD コマンド モード {#55-openocd-command-mode-in-eclipse}

UI では公開されにくい情報や操作については、ローカル端末を開いて「`telnet localhost 4444`」と入力してください。コマンドが使用できない場合は、§2.1.3 に従って Windows Telnet を有効にします。

![Eclipse ローカル端末と OpenOCD コマンドモード](/docs/rockchip-openocd/assets/cn-p28-figure2.webp)

![Eclipseターミナルで出力されるOpenOCDコマンド](/docs/rockchip-openocd/assets/cn-p29-figure1.webp)

### 5.6 視覚的なペリフェラルレジスタビュー {#56-visual-peripheral-register-view}

接続する前に SVD ファイルを選択し、次に示すようにレジスタを検査します。

![SVD周辺登録ファイルとビジュアルビュー](/docs/rockchip-openocd/assets/cn-p29-figure2.webp)

![SVD周辺登録ファイルとビジュアルビュー](/docs/rockchip-openocd/assets/cn-p29-figure3.webp)

### 5.7 視覚的なシステム制御レジスタビュー {#57-visual-system-control-register-view}

このビューでも、接続する前に SVD ファイルを選択してください。

![システム制御レジスタSVDとビュー](/docs/rockchip-openocd/assets/cn-p30-figure1.webp)

![システム制御レジスタSVDとビュー](/docs/rockchip-openocd/assets/cn-p30-figure2.webp)

### 5.8 メモリをファイルにエクスポートする {#58-exporting-memory-to-a-file}

仮想アドレスと物理アドレスの構文とソースの例は次のとおりです。 `p:`は物理アドレスを示します。転送速度はソースの例です。

```text
dump_image filename [p:]address size
```

```text
 dump_image filename [p:]address size
 虚拟地址访问：

 > dump_image dd.bin 0xffffff8009a63c80 65536
 dumped 65536 bytes in 0.113187s (565.436 KiB/s)
 物理地址访问：
 > dump_image dd.bin p:0x01c63c80 65536
 dumped 65536 bytes in 0.094566s (676.776 KiB/s)
```

### 5.9 ファイルをメモリにインポートする {#59-importing-a-file-into-memory}

```text
load_image filename [p:]address ['bin'|'ihex'|'elf'|'s19'] [min_address] [max_length]
```

```text
 load_image filename [p:]address ['bin'|'ihex'|'elf'|'s19'] [min_address]
 [max_length]
 虚拟地址访问：

 > load_image dd.bin 0xffffff8009a63c80 bin
 65536 bytes written at address 0xffffff8009a63c80
 downloaded 65536 bytes in 0.055928s (1144.328 KiB/s)
 物理地址访问：
 > load_image dd.bin p:0x01c63c80 bin
 65536 bytes written at address 0x01c63c80
 downloaded 65536 bytes in 0.056400s (1134.752 KiB/s)
```

### 5.10 ファイルとメモリの比較 {#510-comparing-a-file-with-memory}

`verify_image` は仮想アドレス アクセスのみをサポートします。

```text
verify_image filename [offset [type]]
```

```text
 verify_image filename [offset [type]]
 只⽀持虚拟地址访问：
 > verify_image dd.bin 0xffffff8009a63c80

 verified 65536 bytes in 0.066775s (958.443 KiB/s)
```

これら 3 つのコマンドには、仮想アドレスと物理アドレスが関係します。ソースは、マスククロム、TPL、SPL、U-Boot、および ATF でそれらを同一のものとして扱うため、そこでは仮想アドレス アクセスで十分です。 Linux ではそれらは異なります。物理アドレスの前に `p:` を付けます。 `dd.bin` などの相対ファイル名は、OpenOCD の作業ディレクトリで解決されます。実際のマッピングは依然としてターゲットの実行時の状態に依存します。

## 6. .. 実用的なシナリオ {#6-practical-scenarios}

### 6.1 CPU ロックアップの調査 {#61-investigating-cpu-lockups}

冷凍ディスプレイ、ブラックスクリーン、応答しないシリアルコンソールまたはカーネルエラーは、1つ以上の指示でCPUがスタックしていることを示すことができます。 ソース例は、RK3399ブートロックアップです:ログ停止、シリアルコンソールは応答しなくなり、表示は更新されません。 完全なソースログは続きます。

```text
 [  7.441882] type=1400 audit(1501952314.540:9): avc: denied { setattr } for
 pid=1 comm="init" name="mmcblk1p13" dev="tmpfs" ino=15288 scontext=u:r:init:s0
 tcontext=u:object_r:block_device:s0 tclass=lnk_file permissive=1

 [  7.455950] init: Service 'exec 2 (/system/bin/vdc)' (pid 252) exited with
 status 0
 rk3399_all:/ $ [ 7.589883] random: nonblocking pool is initialized
 [  8.078474] init: Starting service 'bootanim'...
 [  8.261358] read channel() error: -110
 [  15.245727] BUG: spinlock lockup suspected on CPU#2, adbd/251
```

```text
 $ ./src/openocd.exe -r rk3399
 Open On-Chip Debugger 0.10.0+dev-01555-g6ad367fa3-dirty (2021-08-04-17:44)

 Licensed under GNU GPL v2
 For bug reports, read
       http://openocd.org/doc/doxygen/bugs.html
 中间省掉很多log
 Info : clock speed 2000 kHz
 Info : SWD DPIDR 0x5ba02477
 Info : cpu0: hardware has 6 breakpoints, 4 watchpoints
 Info : cpu1: hardware has 6 breakpoints, 4 watchpoints
 Info : cpu2: hardware has 6 breakpoints, 4 watchpoints
 Info : cpu3: hardware has 6 breakpoints, 4 watchpoints
 Info : cpu4: hardware has 6 breakpoints, 4 watchpoints
 Info : cpu5: hardware has 6 breakpoints, 4 watchpoints

 Info : starting gdb server for cpu0 on 3333
 Info : Listening on port 3333 for gdb connections
 Info : starting gdb server for cpu1 on 3334
 Info : Listening on port 3334 for gdb connections
 Info : starting gdb server for cpu2 on 3335
 Info : Listening on port 3335 for gdb connections
 Info : starting gdb server for cpu3 on 3336
 Info : Listening on port 3336 for gdb connections
 Info : starting gdb server for cpu4 on 3337
 Info : Listening on port 3337 for gdb connections
 Info : starting gdb server for cpu5 on 3338
 Info : Listening on port 3338 for gdb connections
```

別のターミナルを開いて `telnet localhost 4444` を実行します。 `cpu_block` は関連するコマンドをリストします。 `l` は CPU の状態をリストし、`dump_pc` は PC を繰り返しサンプリングし、`halt` は CPU の停止を試み、失敗した場合は `fhalt` が試行されます。強制停止が成功したら、`core_reg64`/`core_reg32` を検査します。ソースは、この状態ではメモリにアクセスできないことを警告しています。

```text
 另外再打开⼀个cmd窗⼝，输⼊telnet localhost 4444 进⼊命令⾏调试


 Open On-Chip Debugger
 > cpu_block 查看针对cpu卡死问题，有哪些命令可以⽤
 l 查看cpu状态
 dump_pc 多次打印pc指针
 halt 停住cpu
 if halt fail, try fhalt 强制cpu进⼊debug 状态
 if fhalt success, try core_reg64 or core_reg32, but you can't access memory
 > l
    TargetName    Type    Endian TapName    State
 -- ------------------ ---------- ------ ------------------ ------------
  0 ahb           mem_ap  little RK3399.cpu running
  1 apb           mem_ap  little RK3399.cpu running
  2* cpu0         aarch64 little RK3399.cpu running

  3 cpu1          aarch64 little RK3399.cpu running
  4 cpu2          aarch64 little RK3399.cpu running
  5 cpu3          aarch64 little RK3399.cpu running
  6 cpu4          aarch64 little RK3399.cpu running
  7 cpu5          aarch64 little RK3399.cpu running

 > dump_pc
 1
 cpu0 pc:0xffffff8008143a88
 cpu1 pc:0xffffff8008143a5c
 cpu2 pc:0xffffff8008081078
 cpu3 pc:0xffffff8008081078
 cpu4 pc:0xffffff80081133c8
 cpu5 pc:0xffffff800808248c
 2
 cpu0 pc:0xffffff8008143a88
 cpu1 pc:0xffffff8008143a5c
 cpu2 pc:0xffffff8008081078

 cpu3 pc:0xffffff8008081078
 cpu4 pc:0xffffff80081133c8
 cpu5 pc:0xffffff800808248c
 3
 cpu0 pc:0xffffff8008143a88
 cpu1 pc:0xffffff8008143a5c
 cpu2 pc:0xffffff8008081078
 cpu3 pc:0xffffff8008081078
 cpu4 pc:0xffffff80081133c8
 cpu5 pc:0xffffff800808248c
 4
 cpu0 pc:0xffffff8008143a88
 cpu1 pc:0xffffff8008143a5c

 cpu2 pc:0xffffff8008081078
 cpu3 pc:0xffffff8008081078
 cpu4 pc:0xffffff80081133c8
 cpu5 pc:0xffffff800808248c
 5
 cpu0 pc:0xffffff8008143a88
 cpu1 pc:0xffffff8008143a5c
 cpu2 pc:0xffffff8008081078
 cpu3 pc:0xffffff8008081078
 cpu4 pc:0xffffff80081133c8
 cpu5 pc:0xffffff800808248c 经过5次打印，发现6个cpu的pc指针都没变，那么很可能是卡死了


 > halt
 Timeout waiting for target cpu0 halt 第⼀次尝试停cpu0失败

 > fhalt
 cpu0 fail to force entry to debug state; prsr:00000001 第⼆次尝试停cpu0失败，这时只能
 根据打印出来的pc指针来查问题了

 > l cpu1

 > halt
 Timeout waiting for target cpu1 halt

 > fhalt

 cpu1 fail to force entry to debug state; prsr:00000001
 > l cpu2
 > halt
 Timeout waiting for target cpu2 halt

 > fhalt

 cpu2 success to force entry to debug state; prsr:00000011 终于可以停住cpu2

 > core_reg64 可以打印cpu通⽤寄存器，以便进⼀步分析
 x0 (/64): 0xffffffc00a3d7e00
 x1 (/64): 0xffffff8008081028
 x2 (/64): 0x0000000000000000
 x3 (/64): 0x00000040edbb6000
 x4 (/64): 0x0100000000000000
 x5 (/64): 0x000000000d8031bf
 x6 (/64): 0x000000000000126a
 x7 (/64): 0xffffff8008141ee0
 x8 (/64): 0x0000000000000000

 x9 (/64): 0x0000000000000000
 x10 (/64): 0x00000000000012b0
 x11 (/64): 0x000000000000000f
 x12 (/64): 0x0000000100000000
 x13 (/64): 0x0000000000000001
 x14 (/64): 0x0000000000000000
 x15 (/64): 0x0000000000000000
 x16 (/64): 0xffffff80080b8b28
 x17 (/64): 0x0000007cf3aeee00
 x18 (/64): 0x0000000000000000
 x19 (/64): 0x000000000000001e
 x20 (/64): 0x0000008000000000
 x21 (/64): 0xffffff80094e7990

 x22 (/64): 0xffffff8009357ea0
 x23 (/64): 0xffffffc00a3d7e00
 x24 (/64): 0x0000000000000001
 x25 (/64): 0xffffffc0f6ed4060
 x26 (/64): 0xffffffc0f6ed8050
 x27 (/64): 0x0000000000ed9234
 x28 (/64): 0xffffffc00a3cad00
 x29 (/64): 0xffffffc0f6ed8000
 x30 (/64): 0xffffff8008083230
 sp (/64): 0xffffffc0f6ed8000
 pc (/64): 0xffffff800808107c


 > mrs SCTLR_EL1 也可以读system control寄存器
 Cannot reach EL 0, SPSR corrupted?
 SCTLR_EL1:0x34d5d91d

 > mrs SCTLR_EL2
 Cannot reach EL 0, SPSR corrupted?
 SCTLR_EL2:0x30c50830

 > mrs SCTLR_EL3
 Cannot reach EL 0, SPSR corrupted?
 SCTLR_EL3:0x00cd383f
```

この例では、6 つの CPU すべてが 5 つのサンプルにわたって同じ PC を保持しており、ロックアップが示唆されています。強制停止は、CPU0/CPU1 では失敗しますが、CPU2 では成功します。 `core_reg64` は汎用レジスタを出力し、`mrs SCTLR_EL1/EL2/EL3` はシステム制御レジスタを読み取ります。 `objdump.exe -d vmlinux | less` を実行して、PC で関数と命令を見つけます。ソースは CPU2 を `dsb sy`、アドレス `0xffffff800808107c` にマークします。

```text
 执⾏objdump.exe -d vmlinux | less，反汇编查看pc指针所处的函数和指令

 ffffff8008081028 <gic_handle_irq>:
 ffffff8008081028: a9bc7bfd   stp   x29, x30, [sp, #-64]!
 ffffff800808102c: 910003fd   mov   x29, sp
 ffffff8008081030: a9025bf5   stp   x21, x22, [sp, #32]

 ffffff8008081034: d00096b6   adrp  x22, ffffff8009357000
 <event_hash+0x288>
 ffffff8008081038: a90363f7   stp   x23, x24, [sp, #48]
 ffffff800808103c: d000a335   adrp  x21, ffffff80094e7000
 <event_class_drv_config+0x40>
 ffffff8008081040: aa0003f7   mov   x23, x0
 ffffff8008081044: 913a82d6   add   x22, x22, #0xea0
 ffffff8008081048: 912642b5   add   x21, x21, #0x990
 ffffff800808104c: a90153f3   stp   x19, x20, [sp, #16]
 ffffff8008081050: 52800038   mov   w24, #0x1
 // #1
 ffffff8008081054: d503201f   nop

 ffffff8008081058: 14000008   b     ffffff8008081078
 <gic_handle_irq+0x50>
 ffffff800808105c: 71003e7f   cmp   w19, #0xf
 ffffff8008081060: 540007e8   b.hi  ffffff800808115c
 <gic_handle_irq+0x134> // b.pmore
 ffffff8008081064: 92407e60   and   x0, x19, #0xffffffff
 ffffff8008081068: d518cc20   msr   s3_0_c12_c12_1, x0
 ffffff800808106c: d5033fdf   isb
 ffffff8008081070: d503201f   nop
 ffffff8008081074: 14000035   b     ffffff8008081148
 <gic_handle_irq+0x120>
 ffffff8008081078: d538cc13   mrs   x19, s3_0_c12_c12_0
 *ffffff800808107c: d5033f9f   dsb  sy   cpu2卡死在这个位置

 ffffff8008081080: 51004260   sub   w0, w19, #0x10
 ffffff8008081084: 2a1303f4   mov   w20, w19
 ffffff8008081088: 710fac1f   cmp   w0, #0x3eb
 ffffff800808108c: 54000089   b.ls  ffffff800808109c
 <gic_handle_irq+0x74> // b.plast
 ffffff8008081090: 5283ffe0   mov   w0, #0x1fff
 // #8191
 ffffff8008081094: 6b00027f   cmp   w19, w0
 ffffff8008081098: 54fffe29   b.ls  ffffff800808105c
 <gic_handle_irq+0x34> // b.plast
```

原因が不明な場合は、分析のためにこれらのコマンド ログを Rockchip のエンジニアに提供することを情報源は推奨しています。

### 6.2 RT スレッドのデバッグ {#62-rt-thread-debugging}

デフォルトでは、スレッドは 1 つだけ表示されます。複数のスレッドを表示するには、次を追加します。

```text
 -c "cpu0 configure -rtos RT_Thread"
```

![RT-Thread のマルチスレッド・デバッグ構成](/docs/rockchip-openocd/assets/cn-p36-figure1.webp)

### 6.3 シングルステップ Linux {#63-single-stepping-linux}

シリアル ポートの問題が除外された後、カーネル ブートでログが生成されない場合は、ブート初期のエラーを調査してください。以下では、実行を一時停止するための自己ループを挿入します。これらは意図的にブートをブロックするため、運用イメージに残してはなりません。

#### 6.3.1 シングルコアカーネルステージ {#631-single-core-kernel-stage}

`linux5.10/init/main.c` を変更します。 `b .` の後の命令を右クリックし、[行に移動] を選択してループをスキップし、シングルステップします。

```text
 linux5.10/init/main.c
 asmlinkage __visible void __init __no_sanitize_address start_kernel(void)

 {
    char *command_line;
    char *after_dashes;
    asm volatile("b .");
  ...
  }
```

![b . ループを単一ステップにスキップする](/docs/rockchip-openocd/assets/cn-p37-figure1.webp)

#### 6.3.2 マルチコアカーネルステージ {#632-multicore-kernel-stage}

`linux5.10/kernel/cpu.c`を変更します:

```text
 linux5.10/kernel/cpu.c
 void bringup_nonboot_cpus(unsigned int setup_max_cpus)

 {
    unsigned int cpu;

    for_each_present_cpu(cpu) {
       if (num_online_cpus() >= setup_max_cpus)
          break;
       if (!cpu_online(cpu))
          cpu_up(cpu, CPUHP_ONLINE);
    }
    asm volatile("b .");
 }
```

![マルチコアのブートステージをシングルステップ](/docs/rockchip-openocd/assets/cn-p37-figure2.webp)

### 6.4 ベアメタルのデバッグ {#64-bare-metal-debugging}

#### 6.4.1 プロジェクトの作成 {#641-creating-a-project}

標準の Eclipse ワークフローを使用してプロジェクトを作成し、コンパイラ オプションとクロスコンパイラを構成します。

![ベアメタルプロジェクト用のコンパイラとクロスコンピラーのセットアップ](/docs/rockchip-openocd/assets/cn-p38-figure1.webp)

#### 6.4.2 ファームウェアのロードと実行 {#642-loading-and-running-firmware}

まずターゲット チップの構成をコピーし、次にデバッグ用にコピーを変更します。

![編集前のチップデバッグ設定をコピーする](/docs/rockchip-openocd/assets/cn-p38-figure2.webp)

![チップ構成のコピーとファームウェアの読み込み設定](/docs/rockchip-openocd/assets/cn-p39-figure1.webp)

### 6.5 KGDBの使用 {#65-using-kgdb}

#### 6.5.1 目的 {#651-purpose}

ドライバーのデバッグと、無効なポインター障害後の完全なコールスタックのバックトレースには、KGDB を使用します。 JTAG ではなくシリアル経由で通信します。

#### 6.5.2 KGDB の有効化 {#652-enabling-kgdb}

ソースの menuconfig 設定を適用します。 `panic timeout` を `0` に設定すると、リブートの代わりに Die イベントが KGDB に入ります。あるいは、`echo 0 > /sys/module/kernel/parameters/panic` を使用してください。

```text
 Device Drivers --->
   Character devices --->
     [*]  Virtual terminal

         [*]   Enable character translations in console (NEW)
         [*]   Support for console on virtual terminal (NEW)
 -> Kernel hacking
  -> Generic Kernel Debugging Instruments
    [*] KGDB: kernel debugger --->
     --- KGDB: kernel debugger
     [*]  KGDB: use kprobe blocklist to prohibit unsafe breakpoints (NEW)
     <*>  KGDB: use kgdb over the serial console (NEW)

 Kernel hacking --->
   Debug Oops, Lockups and Hangs --->
    (0) panic timeout 这个要配成0，出现die时才会进⼊kgdb

  或者echo 0 > /sys/module/kernel/parameters/panic 将panic timeout时间设为0，即
 不reboot
```

カーネル構成の例は `arch/arm64/boot/dts/rockchip/rk3588-android.dtsi` にあります。

```text
 arch/arm64/boot/dts/rockchip/rk3588-android.dtsi
 chosen {
    bootargs = "kgdboc_earlycon kgdboc=ttyFIQ0,1500000";

 };
```

ソースは `echo g > /proc/sysrq-trigger` でアクティベーションをチェックします。ログはリモート デバッガーを待機して終了します。

```text
 echo g > /proc/sysrq-trigger

 [  1.385017][ T0] kgdboc: No suitable earlycon yet, will try later

 [  1.385069][ T0] earlycon: uart8250 at MMIO32 0x00000000feb50000
 (options '')
 [  1.390726][ T0] printk: bootconsole [uart8250] enabled
 [  2.956193][ T0] kgdboc: Going to register kgdb with earlycon 'uart'
 [  2.956196][ T0] KGDB: Registered I/O driver kgdboc_earlycon
 [  3.092139][ T1] Unable to handle kernel NULL pointer dereference at
 virtual address 000000000000007f
 [  3.093010][ T1] Mem abort info:
 [  3.093329][ T1] ESR = 0x96000005
 [  3.093672][ T1] EC = 0x25: DABT (current EL), IL = 32 bits
 [  3.094219][ T1] SET = 0, FnV = 0
 [  3.094561][ T1] EA = 0, S1PTW = 0
 [  3.094912][ T1] Data abort info:

 [  3.095238][ T1] ISV = 0, ISS = 0x00000005
 [  3.095651][ T1] CM = 0, WnR = 0
 [  3.095987][ T1] [000000000000007f] user address but active_mm is
 swapper
 [  3.096633][ T1] Internal error: Oops: 96000005 [#1] PREEMPT SMP
 [  3.097206][ T1] KGDB: Waiting for remote debugger
```

#### 6.5.3 KGDBの設定 {#653-kgdb-configuration}

![KGDBリモートデバッグ接続設定](/docs/rockchip-openocd/assets/cn-p40-figure1.webp)

### 6.6 32 ビット モードでの AArch64 のデバッグ {#66-debugging-aarch64-in-32-bit-mode}

```text
-c "cpu0 aarch64_32 "
```

![AArch64 32ビットモードオプション](/docs/rockchip-openocd/assets/cn-p41-figure1.webp)

## 編集および環境に関するメモ {#editorial-and-environment-notes}

カバーのバージョン日付は一部のログのタイムスタンプと異なり、チップ リストではソフトウェア バージョンが確立されません。 `-r`、`cpu_block`、`fhalt`、`core_reg64`、`aarch64_32` などのコマンドは、Rockchip のカスタマイズされた OpenOCD に依存する可能性があり、アップストリーム ビルドでは保証されません。 JRE 8、古い Ubuntu/PPA のリファレンスとパスは歴史的な例であり、現在のインストール可能性を主張するものではありません。すべてのソース数値は保持されます。追加の UI パラメータは古いツールを参照します。ライセンス、必要な帰属、ログ/コード内の元のコメントは、カバー通知とともに削除されませんでした。 [編集記録全文](/docs/rockchip-openocd/EDITORIAL-NOTES.md)。
