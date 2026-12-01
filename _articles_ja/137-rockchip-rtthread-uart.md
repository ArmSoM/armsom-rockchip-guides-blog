---
title: Rockchip RT-Thread UART:シリアルポート、セリオテストとコンソール
description: Rockchip RT-Thread UART:シリアルポート、セリオテストとコンソール — V1.2.0、lts-v3.1.x / lts-v4.1.x
excerpt: Rockchip RT-Thread UART:シリアルポート、セリオテストとコンソール
translation_key: 137-rockchip-rtthread-uart
slug: 137-rockchip-rtthread-uart
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- RTスレッド
- UART
- 用語集
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RT-Thread UART:シリアルポート、セリオテストとコンソール

中国RK-KF-YF-90 V1.2.0、ページ5–7からの完全な技術的なテキスト。 ソース製品表は、RT-Thread lts-v3.1.x/master と lts-v4.1.x/master で、例えば、ロックチップのパスを使用します。 「すべて」は、すべてのArmSoMボードのサポートが確認されません。 プラットフォーム参照: SoC/BSP、UARTピン、電圧、クロックツリー、コンソールの所有権を確認します。 Linux のシリアル ドライバー ガイドではありません。 スタンドアローンの数字がない場合、中国製のみが存在します。すべてのコードは4つの言語で保持されます。 シリアルやハードウェアのテストは実行できません。

> ソース構成は、UART0 と UART2 を選択し、list_device は uart0-uart7 をリストします。これらは別の例で、1 つの構成がすべてのデバイスを作成するという証拠ではありません。 4M/オプション 8M の制限と 1.5M を超えるテストの必要性が保持されます。ソースは、正確な 1.5Mary を指定しません。

[ArmSoM Docs](https://docs.armsom.org/)・[RT-Thread](https://github.com/RT-Thread/rt-thread)

## 1. . Rockchip UARTの特徴 {#1-rockchip-uart-features}

UART(ユニバーサル非同期レシーバー/トランジター):

- 16550A対応
- 一部のポートは、自動ハードウェアフロー制御をサポートしています。 他の人はそうではありません。 データシートを参照してください。
- 中断モードとDMA転送モード。
- 最大4Mのバウド。一部のサポート8M。データシートを参照してください。
- チップは、ハードウェアRS485をサポートし、データシートを参照してください。

## 2. . ソフトバンク {#2-software}

### 2.1 ソースパス {#21-source-paths}

シリアルフレームワーク: serial.c はデバイスドライバです。 posix_termios.c は Linux tty と同様の設定を提供します。

```text
components/drivers/include/drivers/serial.h
components/drivers/serial/serial.c 设备驱动
components/libc/termios/posix_termios.c 类似linux的tty配置
components/libc/termios/posix_termios.h
```

シリアル・ドライバーの適応層:

```text
bsp/rockchip-pisces/drivers/drv_uart.c
bsp/rockchip-pisces/drivers/drv_uart.h
```

シリアルテストコマンド: ユーザアプリケーションはこのドライバの例に従うことができます。

```text
bsp/rockchip-common/tests/termios_test.c
```

### 2.2 構成 {#22-configuration}

シリアルポートの設定を有効にします。 /dev/uart0...9 デバイスが生成されます。

```text
RT-Thread rockchip RKxxxx drivers  --->
    [*] Enable UART
    [*]   Enable UART0
    [ ]   Enable UART1
    [*]   Enable UART2
    [ ]   Enable UART3
    [ ]   Enable UART4
    [ ]   Enable UART5
    [ ]   Enable UART6
    [ ]   Enable UART7
    [ ]   Enable UART8
    [ ]   Enable UART9
```

生成されたシリアルデバイスを以下にリストします。

```text
msh >list_device
device         type         ref count
------ -------------------- ----------
uart7  Character Device     0
uart6  Character Device     0
uart5  Character Device     0
uart4  Character Device     2
uart3  Character Device     0
uart2  Character Device     0
uart1  Character Device     0
uart0  Character Device     0
```

### 2.3 シリアルポートテスト {#23-serial-port-tests}

シリアルテストプログラムを有効にします。

```text
lts-v3.1.x:
RT-Thread Components  --->
    Device virtual file system  --->
        [*] Using device virtual file system
        -*- Using devfs for device objects
    POSIX layer and C standard library  --->
        [*] Enable termios feature

RT-Thread bsp test case  --->
    RT-Thread Common Test case  --->
        [*] Enable BSP Common TEST
            [*]   Enable BSP Common UART TEST

lts-v4.1.x:
RT-Thread Components  --->
    [*] DFS: device virtual file system  --->
        [*]   Using devfs for device objects
    C/C++ and POSIX layer  --->
        POSIX (Portable Operating System Interface) layer  --->
           [*] Enable POSIX file system and I/O
               [*]   Enable I/O Multiplexing select() <sys/select.h>
               [*]   Enable Terminal I/O <termios.h>

RT-Thread bsp test case  --->
    RT-Thread Common Test case  --->
        [*] Enable BSP Common TEST
            [*]   Enable BSP Common UART TEST
```

受信、送信、受信、および外部ループバックのコマンドをテストします。

```text
receive data:
termtest r /dev/uart4 115200
send data:
termtest s /dev/uart4 115200
receive then send:
termtest t /dev/uart4 115200
externel loopback:
termtest l /dev/uart4 115200
```

### 2.4 ボーレートサポート {#24-baud-rate-support}

1.5M未満のレートがサポートされています。1.5Mを超える料金は、CLKクロックツリーに依存しているため、実際のテストが必要です。

### 2.5コンソール構成 {#25-console-configuration}

```text
RT-Thread Kernel  --->
    Kernel Device Object  --->
    [*] Using console for rt_kprintf
        (128) the buffer size for console log printf
        (uart2) the device name for console
```

{% endraw %}
