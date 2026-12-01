---
title: RockchipLinux WDT:ドライバ、フィード、タイムアウト、カウンターのミューズ
description: RockchipLinux WDT:ドライバ、フィード、タイムアウト、カウンターパユース — V1.3.0 / V1.2.1
excerpt: RockchipLinux WDT:ドライバ、フィード、タイムアウト、カウンターのミューズ
translation_key: 172-rockchip-linux-wdt
slug: 172-rockchip-linux-wdt
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- WDT
- ウォッチドッグ
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipLinux WDT:ドライバ、フィード、タイムアウト、カウンターのミューズ

中国語 RK-KF-YF-078 V1.3.0 に基づくArmSoMプラットフォーム参照 (Linux 4.4/4.19/5.10/6.1)。 英語 V1.2.1 は、5.1.10 を経由してカーネルをリストします。 実際のボード、BSP、カーネルの設定を確認し、SoC/TRM に対して登録します。これは、ユニバーサルArmSoM サポートの要求ではありません。 英語版のみのRK356X GRF説明は以下に保持されます。 外部のソースには独立した技術的な数字が含まれています。 ハードウェアテストや例の実行は行いません。

ソースの洞窟: RK3506 devmem は、 io の `0xff288028` とは異なり、 `0x0xff288028` を使用します。 RK3588は`0x00010001`を一時停止し、`0x00100000`を再開し、両方のソースに異なるマスクを持っています。 値が保持され、実行のために支持されていない: TRM/actual BSP を最初にチェックします。 100MHz は、21秒(約21.47秒)の状態を直します。元の式は保持されます。クローズ/V/ノーウェイアウト動作は、実際のドライバ/カーネルに依存します。 書き込みを登録するか、フィードを停止すると、デバイスを再起動できます。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

## 1. . WDT ドライバー {#1-wdt-driver}

### 1.1 ドライバーファイル {#11-driver-file}

ドライバーの場所: `drivers/watchdog/dw_wdt.c`。

### 1.2 DTS ノードの構成 {#12-dts-node-configuration}

`Documentation/devicetree/bindings/watchdog/dw_wdt.txt` を参照してください。 関連するパラメータは:

`interrupts = <GIC_SPI 120 IRQ_TYPE_LEVEL_HIGH 0>;`

中断モードでは、割込みは最初にトリガーされます。リセット信号は別のタイムアウト期間後に続きます。

`clocks = <&cru PCLK_WDT>;`

この時計はWDTを駆動し、各カウント期間を決定します。

## 2. . WDT の使用 {#2-using-wdt}

以下に示す例のように、`/dev/watchdog`を介してwatchdogを制御するアプリケーションです。

```text
int main(void)
{
    int fd = open("/dev/watchdog", O_WRONLY);    // open starts watchdog
    int ret = 0;
    if (fd == -1) {
        perror("watchdog");
        exit(EXIT_FAILURE);
    }
    while (1) {
        ret = write(fd, "\0", 1);      // write feeds watchdog
        if (ret != 1) {
            ret = -1;
            break;
        }
        sleep(10);
    }
    close(fd);
    return ret;
}
```

`close()`について:

1. 通常、`close()`給餌停止とWatchdogがシステムを再起動した後に。 `echo A > /dev/watchdog`は、上方V以外の文字を書きます。 順序で open/write/close を実行します。 watchdog のタイムアウトは、システムが再起動します。

2. `close()` の前に `write(fd, "V", 1);` を呼び出す: 上書き V はカーネルの継続供給を継続するので、システムは自動的に再起動しません。 例:`echo V > /dev/watchdog`. ステップ1とは異なり、watchdogフレームワークは上方Vを検出し、カーネルタイマーを起動して、閉じた後に自動的にフィードします。

3. `CONFIG_WATCHDOG_NOWAYOUT` を有効にし、ステップ 2: を繰り返します。カーネルは供給し続けず、システムが再起動します。

## 3. . カーネルの設定 {#3-kernel-configuration}

```text
Symbol: WATCHDOG [=y]
Type  : boolean
Prompt: Watchdog Timer Support
    Location:
(1) -> Device Drivers
    Defined at drivers/watchdog/Kconfig:6
```

## 4. . よくある質問 {#4-frequently-asked-questions}

### 4.1 WDTは停止できません {#41-wdt-cannot-be-stopped}

WDTには、対応するストップコントロールレジスタはありません。クロックを解除したり、ソフトリセットを適用することで停止することができます。 チップの中には、時計/リセット操作は安全な環境に制限されています。 外部GRFレジスタによるWDTを停止する間接的にサポートされるSoCsの新規化。 サポートされている SoC は一時停止機能セクションにリストされています。

### 4.2 WDT解像度 {#42-wdt-resolution}

WDTは、隣接するレベルと大きな数の差で16レベルしか提供していません。 細かい数値カウントは利用できません。

```text
0000: 0x0000ffff
0001: 0x0001ffff
0010: 0x0003ffff
0011: 0x0007ffff
0100: 0x000fffff
0101: 0x001fffff
0110: 0x003fffff
0111: 0x007fffff
1000: 0x00ffffff
1001: 0x01ffffff
1010: 0x03ffffff
1011: 0x07ffffff
1100: 0x0fffffff
1101: 0x1fffffff
1110: 0x3fffffff
1111: 0x7fffffff
```

100 MHz WDTクロックでは、ソースは`0x7fffffff / 100MHz = 21 seconds`の最大タイムアウトを提供します。 長いタイムアウトが必要な場合は、対応するWDTクロックを調整します。

### 4.3 カウンターをパサード {#43-pausing-the-counter}

Rockchipの`io`またはBusyBox `devmem`は、カウントを一時停止し再開することができます。 これらの2つのカーネルオプションを設定します。 有効:

```text
CONFIG_DEVMEM
```

無効:

```text
CONFIG_STRICT_DEVMEM
```

外部WDTレジスタは、次のアドレスが指定されます。 関連するチップ TRM の GRF 章を参照してください。

| チップ | パーユース | おすすめ商品 |
| --- | --- | --- |
| RK356X | io -4 0xfdc60504 0x00100010 または 忙しいbox devmem 0xfdc60504 32 0x00100010 | io -4 0xfdc60504 0x00100000 または busybox devmem 0xfdc60504 32 0x00100000 |
| RK3588 | io -4 0xfd58c000 0x00010001 または 忙しいbox devmem 0xfd58c000 32 0x00010001 | io -4 0xfd58c000 0x00100000 または busybox devmem 0xfd58c000 32 0x00100000 |
| RV1126B | io -4 0x20c10000 0x04000400 または 忙しいbox devmem 0x2010000c 32 0x04000400 | io -4 0x20c10000 0x04000000 または busybox devmem 0x2010000c 32 0x04000000 |
| RV1103B | io -4 0x20150008 0x00020002 または 忙しいbox devmem 0x20150008 32 0x00020002 | io -4 0x20150008 0x00020000か、または忙しい箱のdevmem 0x20150008 32 0x00020000 |
| RK3506 wdt0の特長 | io -4 0xff288028 0x1 または 忙しいbox devmem 0x0xff288028 32 0x1 | io -4 0xff288028 0x0 または 忙しいbox devmem 0x0xff288028 32 0x0 |
| RK3506 wdt1の特長 | io -4 0xff288028 0x4 または 忙しいbox devmem 0x0xff288028 32 0x4 | io -4 0xff288028 0x0 または 忙しいbox devmem 0x0xff288028 32 0x0 |
| RK2118 | io -4 0x50210028 0x10001 または 忙しいbox のdevmem 0x50210028 32 0x10001 | io -4 0x50210028 0x10000 または busybox devmem 0x50210028 32 0x10000 |
| RK3576 | io -4 0x2600a010 0x400040 または 忙しいbox devmem 0x2600a010 32 0x400040 | io -4 0x2600a010 0x400000 または busybox devmem 0x2600a010 32 0x400000 |
| RK3528 | io -4 0xff380000 0x00100010 または 忙しいbox devmem 0xff380000 32 0x00100010 | io -4 0xff380000 0x00100000 または busybox devmem 0xff380000 32 0x00100000 |

ソースによると、このテーブルにリストされていないチップは、パユースをサポートしていません。

英語 V1.2.1 §4.3 は `0xfdc60504` が SYS_GRF の登録者 GRF_SOC_CON1 である: 書き込み 1 から bit4 のポーズ数と書き込み 0 はそれを再開します。 16 ビットは書き込みマスクビットです。 中国語の新人テーブルは、この詳細を拡張しません。英語のソースから保持されます。

{% endraw %}
