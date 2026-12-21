---
title: RockchipSDMMC、SDIO、eMMC:完全なDTS、モード切換えおよび両立性ガイド
description: ストレージインターフェイス構成、動的クロック制御、52 mmc_testケース、電源および波形診断、JTAGおよび漏れの完全なV1.4.0カバレッジ。
translation_key: 088-rockchip-sdmmc-sdio-emmc
slug: 088-rockchip-sdmmc-sdio-emmc
lang: ja
date: '2026-10-21'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- SDMMC
- SDIO
- eMMC
keywords: ArmSoMRockchipSDMMC SDIO eMMC DTS mmc_test
excerpt: ストレージインターフェイス構成、動的クロック制御、52 mmc_testケース、電源および波形診断、JTAGおよび漏れの完全なV1.4.0カバレッジ。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipSDMMC、SDIO、eMMC:完全なDTS、モード切換えおよび両立性ガイド

ArmSoM 適応のためのプラットフォーム リファレンスであり、すべてのボードがすべての機能をサポートすると主張するものではありません。出典: Rockchip_Developer_Guide_SDMMC_SDIO_eMMC_CN.pdf (22 ページ) およびその英語版 (25 ページ)、両方とも V1.4.0、RK-KF-YF-121。中国語は中国の情報源に従います。英語は英語のソースに従います。ロシア語とドイツ語は英語を完全に翻訳していますが、相違点は現地で確認されています。中国語では中国の出典の数字を使用します。他の版は英語の PDF 原本を使用します。英語の PDF 自体には、オシロスコープの図に中国語の注釈が含まれています。これらは翻訳されたグラフィックとしては表示されていません。正確な ArmSoM ボード、SoC、SDK/BSP、カーネル、DTS、IO 電圧、ストレージ デバイス、WiFi 配線を確認してください。ハードウェア検証は実行されませんでした。ログ、周波数、波形はソースの例であり、ArmSoM の測定値ではありません。

> 安全性: ソース手順には、状態変更、ドライバーのバインド解除、書き込み/消去テスト、フォーマット、fsck 修復が含まれます。データを破壊する可能性があります。バックアップされ、確実に識別された専用テスト カード上でのみ評価し、システム ディスクや実稼働デバイス上で盲目的に評価しないでください。これらの操作は編集中に実行されませんでした。

| チップセット | カーネルのバージョン |
| --- | --- |
| 全シリーズ (ソース範囲。すべての ArmSoM サポートを主張するものではありません) | 4.4, 4.19, 5.10, 6.1 |

[ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel) · [編集メモ](/docs/rockchip-sdmmc-sdio-emmc/EDITORIAL-NOTES.md)

<!-- Source EN PDF p.5; unit 0 -->

## 1. . DTS の設定 {#1-dts-configuration}

<!-- Source EN PDF p.5; unit 1 -->

### 1.1 SDMMC DTS 構成ガイド {#11-sdmmc-dts-configuration-guide}

<!-- Source EN PDF p.5; unit 2 -->

(1) `max-frequency = <150000000>;`

<!-- Source EN PDF p.5; unit 3 -->

この構成では、SD カードの動作周波数を設定します。 150MHzに設定されていますが、SDカードのモードによっては調整が必要な場合があります。実際の動作周波数とモジュールの関係は関連するソフトウェアによって処理されるため、ユーザーはこの部分を気にする必要はありません。最大値は 150MHz を超えません。

<!-- Source EN PDF p.5; unit 4 -->

(2) `supports-sd;`

<!-- Source EN PDF p.5; unit 5 -->

この構成では、スロットが SD カード機能として識別されますが、これは必須の追加です。これがないとSDカードを初期化できません。カーネル 4.19 以降、この構成は使用されなくなり、代わりに、このカード スロットが SDIO と MMC をサポートしておらず、SD 機能専用であることを示すために、`no-sdio` と `no-mmc` の組み合わせが使用されることに注意してください。

<!-- Source EN PDF p.5; unit 6 -->

(3) `bus-width = <4>;`

<!-- Source EN PDF p.5; unit 7 -->

この構成により、SD カードに必要なバス幅が特定されます。 SD カードは最大 4 回線モードをサポートし、設定されていない場合はデフォルトで 1 回線モードになります。さらに、値 1 と 4 のみがサポートされます。他の値を設定すると不正とみなされ、1 ライン モードの使用が強制されます。

<!-- Source EN PDF p.5; unit 8 -->

(4) `cap-mmc-highspeed; cap-sd-highspeed;`

<!-- Source EN PDF p.5; unit 9 -->

これらの構成は、スロットが高速 SD カードをサポートしていることを示しています。構成されていない場合は、高速 SD カードがサポートされていないことを意味します。

<!-- Source EN PDF p.5; unit 10 -->

(5) SD3.0 の使用法の構成

<!-- Source EN PDF p.5; unit 11 -->

まず、チップがSD3.0モードをサポートし、SDMMCコントローラのvqmmcルートのIO電源を設定し、次のSD3.0スピードモードを追加します。

<!-- Source EN PDF p.5; unit 12 -->

| モード | 最大周波数（発生値） | 注意事項 |
| --- | --- | --- |
| sd-uhs-sdr12 | 24M |  |
| sd-uhs-sdr25 | 50M |  |
| sd-uhs-sdr50 | 100M |  |
| sd-uhs-ddr50 | 50M | デュアルエッジサンプリング |
| sd-uhs-sdr104 | 208M |  |

<!-- Source EN PDF p.5; unit 13 -->

(6) SD カードデバイス用の 3V3 電源の設定

<!-- Source EN PDF p.5; unit 14 -->

ハードウェアがSDカードのデフォルト電源制御ピンとしてチップのSDMMCコントローラーのパワーコントロールピンを使用する場合:sdmmc_pwrenは、sdmmc_pwrenの機能ピンとしてピンクセルを設定し、sdmmcノードのデフォルトピンクセルで参照する必要があります。例えば、RK312Xを例に使用します。

<!-- Source EN PDF p.6; unit 15 -->

```text
sdmmc_pwren: sdmmc-pwren {
    rockchip,pins = <1 RK_PB6 1 &pcfg_pull_default>;
};
pinctrl-0 = <&sdmmc_pwr &sdmmc_clk &sdmmc_cmd &sdmmc_bus4>;
```

<!-- Source EN PDF p.6; unit 16 -->

ハードウェアが別の GPIO を SD カード デバイスの 3V3 電源制御ピンとして使用する場合、それを使用するレギュレーターとして定義し、sdmmc ノード内の vmmc-supply で参照する必要があります。次に例を示します。

<!-- Source EN PDF p.6; unit 17 -->

```text
sdmmc_pwr: sdmmc-pwr {
    rockchip,pins = <7 11 RK_FUNC_GPIO &pcfg_pull_none>;
};
vcc_sd: sdmmc-regulator {
    compatible = "regulator-fixed";
    gpio = <&gpio7 11 GPIO_ACTIVE_LOW>;
    pinctrl-names = "default";
    pinctrl-0 = <&sdmmc_pwr>;
    regulator-name = "vcc_sd";
    regulator-min-microvolt = <3300000>;
    regulator-max-microvolt = <3300000>;
    startup-delay-us = <100000>;
    vin-supply = <&vcc_io>;
};
&sdmmc {
    vmmc-supply = <&vcc_sd>;
};
```

<!-- Source EN PDF p.6; unit 18 -->

(7) SD カードのホットスワップ検出ピンの設定

<!-- Source EN PDF p.6; unit 19 -->

検出ピンがチップのSDMMCコントローラーのsdmmc_cdピンに直接接続されている場合は、単にピンを機能ピンとして構成し、sdmmcノードのデフォルトピンクセルで参照してください。

<!-- Source EN PDF p.6; unit 20 -->

検出ピンが別の GPIO を使用する場合は、sdmmc ノード内の cd-gpios を使用して構成する必要があります。次に例を示します。

<!-- Source EN PDF p.6; unit 21 -->

`cd-gpios = <&gpio4 24 GPIO_ACTIVE_LOW>;`

<!-- Source EN PDF p.6; unit 22 -->

GPIO 検出ピンが使用されているが、反転検出方法が必要な場合 (つまり、SD カードが挿入されているときに検出ピンが High である場合)、次を追加します。

<!-- Source EN PDF p.6; unit 23 -->

`cd-inverted;`

<!-- Source EN PDF p.6; unit 24 -->

### 1.2 SDIO DTS 構成ガイド {#12-sdio-dts-configuration-guide}

<!-- Source EN PDF p.6; unit 25 -->

(1) `max-frequency = <150000000>;`

<!-- Source EN PDF p.6; unit 26 -->

この項目は、150MHz を上回らない最高の動作周波数で SD カード構成と同じです。 SDIO2.0 デバイスが接続されている場合、50MHz の最大と自動的に互換性があり、SDIO3.0 デバイスが接続されている場合は、150MHz までサポートします。

<!-- Source EN PDF p.7; unit 27 -->

(2) `supports-SDIO;`

<!-- Source EN PDF p.7; unit 28 -->

この設定では、このスロットが SDIO 機能として識別されます。これは必須の追加です。そうしないと、SDIO ペリフェラルを初期化できません。 4.19 カーネル以降、この構成は使用されなくなり、このカード スロットが SDMMC と MMC をサポートしておらず、SDIO 機能専用であることを示すために、`no-sd` と `no-mmc` の組み合わせが使用されることに注意してください。

<!-- Source EN PDF p.7; unit 29 -->

(3) `bus-width = <4>;`

<!-- Source EN PDF p.7; unit 30 -->

この構成は SD カードの機能と同じです。

<!-- Source EN PDF p.7; unit 31 -->

(4) `cap-sd-highspeed;`

<!-- Source EN PDF p.7; unit 32 -->

この構成は、SD カードの機能と同じであり、SDIO ペリフェラルとして、高速 SDIO ペリフェラルであるかどうかも区別されます。

<!-- Source EN PDF p.7; unit 33 -->

(5) `cap-sdio-irq;`

<!-- Source EN PDF p.7; unit 34 -->

この設定は、SDIO ペリフェラル (通常は WiFi) が SDIO 割り込みをサポートするかどうかを示します。ペリフェラルが OOB 割り込みである場合は、この項目を含めないでください。サポートされている割り込みの種類については、WiFi の製造元に問い合わせて確認してください。

<!-- Source EN PDF p.7; unit 35 -->

(6) `keep-power-in-suspend;`

<!-- Source EN PDF p.7; unit 36 -->

この設定は、スリープ電源オフがサポートされているかどうかを示し、このオプションはデフォルトで追加する必要があります。 WiFi には通常、ディープ ウェイクアップ要件があります。

> 情報源の矛盾: CN p.6 にはサスペンド中に電力を維持するように明示的に記載されていますが、EN p.7 には「スリープ電源オフ」と記載されています。元の英語の表現は上記のままです。実際の BSP に対してプロパティを検証します。

<!-- Source EN PDF p.7; unit 37 -->

(7) `mmc-pwrseq = <&sdio_pwrseq>;`

<!-- Source EN PDF p.7; unit 38 -->

この項目は SDIO 周辺機器 (通常は WiFi) の電源制御であり、必須の項目です。そうでないと、WiFi に電源が投入され、動作することができません。以下の例を参照してください。クリスタル クロックとリセット イネーブル GPIO の選択は、実際のボード レベルのハードウェア要件に従って構成する必要があります。

<!-- Source EN PDF p.7; unit 39 -->

```text
sdio_pwrseq:sdio-pwrseq {
        compatible ="mmc-pwrseq-simple";
        clocks = <&rk808 1>;
        clock-names ="ext_clock";
        pinctrl-names ="default";
        pinctrl-0 =<&wifi_enable_h>;
        /*
        * On the module itself this is one of these (depending
        * on the actual card populated):
        * - SDIO_RESET_L_WL_REG_ON
        * - PDN (power down when low)
        */
        reset-gpios = <&gpio0 10GPIO_ACTIVE_LOW>; /* GPIO0_B2 */
};
```

<!-- Source EN PDF p.7; unit 40 -->

(8) `non-removable;`

<!-- Source EN PDF p.7; unit 41 -->

この項目は、スロットが取り外し不可能なデバイスであり、SDIO デバイスに必要な追加であることを示します。

<!-- Source EN PDF p.7; unit 42 -->

(9) `num-slots = <4>;`

<!-- Source EN PDF p.7; unit 43 -->

この項目はSDカードの構成と同じです。

<!-- Source EN PDF p.8; unit 44 -->

(10) `sd-uhs-sdr104;`

<!-- Source EN PDF p.8; unit 45 -->

この設定は、SDIOデバイスがSDIO3.0モードをサポートするかどうかを決定します。 前提条件は、WiFiのIO電圧が1.8vであるということです。

<!-- Source EN PDF p.8; unit 46 -->

### 1.3 eMMCのDTS構成 {#13-emmcs-dts-configuration}

<!-- Source EN PDF p.8; unit 47 -->

(1) `max-frequency = <150000000>;`

<!-- Source EN PDF p.8; unit 48 -->

この設定は、150MHzを上回らない最大動作周波数でSDカード構成と同じです。 eMMC高速モードで動作する場合、50MHzの互換性に自動的に下方に移動し、eMMC HS200モードで動作する場合は、150MHzまで対応します。

<!-- Source EN PDF p.8; unit 49 -->

(2) `supports-emmc;`

<!-- Source EN PDF p.8; unit 50 -->

この設定では、このスロットが eMMC 機能として識別され、これは必須の追加です。これがないと、eMMC ペリフェラルを初期化できません。 4.19 カーネル以降、この設定は使用されなくなり、代わりに、このカード スロットが eMMC 機能専用の SDMMC および SDIO をサポートしていないことを示すために、`no-sd` と `no-sdio` の組み合わせが使用されることに注意してください。

<!-- Source EN PDF p.8; unit 51 -->

(3) `bus-width = <4>;`

<!-- Source EN PDF p.8; unit 52 -->

この構成は SD カードの機能と同じです。

<!-- Source EN PDF p.8; unit 53 -->

(4) `mmc-ddr-1_8v;`

<!-- Source EN PDF p.8; unit 54 -->

この構成は、50MDDR モードのサポートを示します。

<!-- Source EN PDF p.8; unit 55 -->

(5) `mmc-hs200-1_8v;`

<!-- Source EN PDF p.8; unit 56 -->

この設定は、HS200モードのサポートを示します。

<!-- Source EN PDF p.8; unit 57 -->

(6) `mmc-hs400-1_8v; mmc-hs400-enhanced-strobe`

<!-- Source EN PDF p.8; unit 58 -->

これらの2つの構成は、HS400モードとHS400ESモードのサポートを示しています。 特定のチップサポートの詳細については、チップ仕様を参照してください。

<!-- Source EN PDF p.8; unit 59 -->

(7) `non-removable;`

<!-- Source EN PDF p.8; unit 60 -->

この項目は、スロットが取り外し不可能なデバイス用であることを示します。これは必須の追加です。

<!-- Source EN PDF p.8; unit 61 -->

## 2. . 頻度およびモード切換え {#2-frequency-and-mode-switching}

<!-- Source EN PDF p.8; unit 62 -->

(1) モードの切り替えは、前述の DTS 構成の関連項目を使用して実現できます。

<!-- Source EN PDF p.8; unit 63 -->

(2) ファームウェアを変更せずにモードを切り替えたい場合は、動的切り替え方法を採用できます。

<!-- Source EN PDF p.8-9; unit 64 -->

ソースには、カーネル 6.1 にはデフォルトでこれらのコミットが含まれていると記載されています。他のプラットフォームではそれらを適用する必要があります。

```text
commit 0c11160a3c03bcf41fd1217d5e44e68ff078c54b
Author: Shawn Lin <shawn.lin@rock-chips.com>
Date: Tue Nov 5 18:05:50 2024 +0800
    mmc: debugfs: Allow more host caps to be modified
    Change-Id: I2d5df7bc95eaa4a380b5107364aff8df3a759788
commit 478cdcd25cba8be5cfcf56b503b0e070f5aef245
Author: Vincent Whitchurch <vincent.whitchurch@axis.com>
Date: Fri Sep 29 09:45:09 2023 +0200
    UPSTREAM: mmc: debugfs: Allow host caps to be modified
    Change-Id: I6ea2fc093234785e05d05128556c60ef42da02a4
commit a5a3ea5e45d09cff84c04b515b5b71d4dd76524e
Author: Vincent Whitchurch <vincent.whitchurch@axis.com>
Date: Fri Sep 29 09:45:08 2023 +0200
    UPSTREAM: mmc: core: Always reselect card type
    Change-Id: Ie80514ade3b267901818f477d74d91cf7c13e103
```

<!-- Source EN PDF p.9; unit 66 -->

### 2.1 SD/SDIO の動的切り替え {#21-sdsdio-dynamic-switching}

<!-- Source EN PDF p.9; unit 67 -->

(1) DTS は、サポートされる最大レート モードに従って設定します。特定の TF カードを例として、ログから変更する MMC デバイス ID とアドレスを特定します。

<!-- Source EN PDF p.9; unit 68 -->

```text
[ 5.739929] mmc_host mmc1: Bus speed (slot 0) = 400000Hz (slot req 400000Hz, actual 400000HZ div = 0)
[ 5.941037] mmc_host mmc1: Bus speed (slot 0) = 198000000Hz (slot req 200000000Hz, actual 198000000HZ div = 0)
[ 5.941682] dwmmc_rockchip 2a310000.mmc: Successfully tuned phase to 90
[ 5.941705] mmc1: new ultra high speed SDR104 SDHC card at address aaaa
[ 5.943229] mmcblk1: mmc1:aaaa SC32G 29.7 GiB
```

<!-- Source EN PDF p.9; unit 69 -->

次の 3 つの情報を取得できます。

<!-- Source EN PDF p.9; unit 70 -->

MMC デバイス ID は 1、つまり mmc1 です。

<!-- Source EN PDF p.9; unit 71 -->

TF カードのアドレスは aaaa で、パスの組み合わせは mmc1:aaaa です。

<!-- Source EN PDF p.9; unit 72 -->

現在の動作モードは sdr104 モード、周波数は 198MHz

<!-- Source EN PDF p.9; unit 73 -->

(2) このデバイスは mmc1 なので、`cd /sys/kernel/debug/mmc1` を実行して、対応するディレクトリに入ります。 mmc0 の場合は、mmc0 ディレクトリを入力します。以下同様です。

<!-- Source EN PDF p.9; unit 74 -->

(3) 現在のモードで周波数を100MHzに切り替えたい場合は、`echo 100000000 > clock`コマンドなどを使用します。

<!-- Source EN PDF p.9; unit 75 -->

```text
root@rk3576-buildroot:/sys/kernel/debug/mmc1# echo 100000000 > clock
[ 86.451685] mmc_host mmc1: Bus speed (slot 0) = 100000000Hz (slot req 100000000Hz, actual 100000000HZ div = 0)
```

<!-- Source EN PDF p.9; unit 76 -->

(4) 高速モードに切り替えます。デフォルトの周波数は 50MHz です。

<!-- Source EN PDF p.10; unit 77 -->

```text
#Execute the following commands in the sys/kernel/debug/mmc1 directory:
echo $(($(cat caps) | (1 << 7))) > caps
echo on > /sys/bus/mmc/devices/mmc1\:aaaa/power/control
echo auto > /sys/bus/mmc/devices/mmc1\:aaaa/power/control
echo $(($(cat caps) & ~(1 << 19))) > caps
echo on > /sys/bus/mmc/devices/mmc1\:aaaa/power/control
#You can see the switch has occurred
[ 78.304578] mmc_host mmc1: Bus speed (slot 0) = 400000Hz (slot req 400000Hz, actual 400000HZ div = 0)
[ 78.501126] mmc_host mmc1: Bus speed (slot 0) = 50000000Hz (slot req 50000000Hz, actual 50000000HZ div = 0)
#Execute the following command to confirm the switch was successful
grep timing ios
timing spec: 2 (sd high-speed) #High speed mode now
```

<!-- Source EN PDF p.10; unit 78 -->

(5) デフォルトの周波数 25MHz を使用して、デフォルトの速度モードに切り替えます。

<!-- Source EN PDF p.10; unit 79 -->

```text
#Execute the following commands in the sys/kernel/debug/mmc1 directory:
echo $(($(cat caps) | (1 << 7))) > caps
echo on > /sys/bus/mmc/devices/mmc1\:aaaa/power/control
echo auto > /sys/bus/mmc/devices/mmc1\:aaaa/power/control
echo $(($(cat caps) & ~(1 << 2))) > caps
echo on > /sys/bus/mmc/devices/mmc1\:aaaa/power/control
#You can see the switch has occurred
[ 287.590885] mmc_host mmc1: Bus speed (slot 0) = 400000Hz (slot req 400000Hz, actual 400000HZ div = 0)
[ 287.784531] mmc_host mmc1: Bus speed (slot 0) = 25000000Hz (slot req 25000000Hz, actual 25000000HZ div = 0)
#Execute the following command to confirm the switch was successful
grep timing ios
timing spec: 0 (legacy) #Default speed mode now
```

<!-- Source EN PDF p.10; unit 80 -->

### 2.2 eMMCの動的切換え {#22-dynamic-switching-of-emmc}

<!-- Source EN PDF p.10; unit 81 -->

(1) DTS は、サポートされている速度モードの最大の値に従って構成されます。 MMC デバイス ID とアドレスをログから変更し、たとえば RK3588 eMMC を 取ります。

<!-- Source EN PDF p.10; unit 82 -->

```text
[ 2.260445] mmc0: Command Queue Engine enabled
[ 2.260458] mmc0: new HS400 Enhanced strobe MMC card at address 0001
[ 2.260740] mmcblk0: mmc0:0001 BJTD4R 29.1 GiB
```

<!-- Source EN PDF p.10; unit 83 -->

次の 3 つの情報を取得できます。

<!-- Source EN PDF p.10; unit 84 -->

MMC デバイス ID は 0、つまり mmc0 です。

<!-- Source EN PDF p.10; unit 85 -->

eMMC デバイスアドレスは 0001 で、パスの組み合わせは mmc0:0001 です。

<!-- Source EN PDF p.11; unit 86 -->

現在の動作モードは、HS400モードで、プラットフォームeMMCのデフォルト周波数198MHz

<!-- Source EN PDF p.11; unit 87 -->

(2) このデバイスは mmc0 なので、`cd /sys/kernel/debug/mmc0` を実行して、対応するディレクトリに入ります。 mmc1 の場合は、mmc1 ディレクトリに入ります。以下同様です。

<!-- Source EN PDF p.11; unit 88 -->

(3) 現在のモード内で周波数を切り替えたい場合は、`echo 100000000 > clock` コマンドなどを使用します。

<!-- Source EN PDF p.11; unit 89 -->

```text
# First confirm the default frequency and mode
root@rk3588-buildroot:/sys/kernel/debug/mmc0# grep clock ios
clock: 200000000 Hz actual clock: 198000000 Hz #Default 198MHz
root@rk3588-buildroot:/sys/kernel/debug/mmc0# grep timing ios
timing spec: 10 (mmc HS400 enhanced strobe) #HS400es mode
# Begin frequency switching
root@rk3588-buildroot:/sys/kernel/debug/mmc0# echo 100000000 > clock
root@rk3588-buildroot:/sys/kernel/debug/mmc0# grep clock ios
clock: 100000000 Hz actual clock: 100000000 Hz #Switched to 100MHz
root@rk3588-buildroot:/sys/kernel/debug/mmc0# grep timing ios
timing spec: 10 (mmc HS400 enhanced strobe) #Still HS400es mode
```

<!-- Source EN PDF p.11; unit 90 -->

(4) HS200モードに切り替え、198MHzのデフォルト周波数です。

<!-- Source EN PDF p.11; unit 91 -->

```text
# Execute the following commands in the sys/kernel/debug/mmc0 directory:
echo $(($(cat caps) | (1 << 7))) > caps
echo on > /sys/bus/mmc/devices/mmc0:0001/power/control
echo auto > /sys/bus/mmc/devices/mmc0:0001/power/control
echo $(($(cat caps2) & ~(1 << 15))) > caps2
echo on > /sys/bus/mmc/devices/mmc0:0001/power/control
# Execute the following command to confirm the switch was successful
grep timing ios
timing spec: 9 (mmc HS200) #HS200 mode now
```

<!-- Source EN PDF p.11; unit 92 -->

(5) 高速モードに切り替えます。デフォルトの周波数は 50MHz です。

<!-- Source EN PDF p.11; unit 93 -->

```text
# Execute the following commands in the sys/kernel/debug/mmc0 directory:
echo $(($(cat caps) | (1 << 7))) > caps
echo on > /sys/bus/mmc/devices/mmc0:0001/power/control
echo auto > /sys/bus/mmc/devices/mmc0:0001/power/control
echo $(($(cat caps) & ~(1 << 1))) > caps
echo on > /sys/bus/mmc/devices/mmc0:0001/power/control
# Execute the following command to confirm the switch was successful
grep timing ios
timing spec: 1 (mmc high-speed) #High speed mode now
```

<!-- Source EN PDF p.12; unit 94 -->

### 2.3 追加情報 {#23-additional-information}

<!-- Source EN PDF p.12; unit 95 -->

周波数とモード切り替えに加えて、線幅の切り替え(複数の線幅の下方切替は、モードの自動下位を引き起こす可能性があります)、CMD23サポートスイッチ、CQEおよびDCMDスイッチもサポートされています。 mmc0:0001デバイスを例に挙げます。

<!-- Source EN PDF p.12; unit 96 -->

```text
# Execute the following commands in sequence in the sys/kernel/debug/mmc0 directory:
echo $(($(cat caps) | (1 << 7))) > caps
echo on > /sys/bus/mmc/devices/mmc0\:0001/power/control
echo auto > /sys/bus/mmc/devices/mmc0\:0001/power/control
# Select the following switching configurations as needed
echo $(($(cat caps) & ~(1 << 6))) > caps # Remove 8-bit support
echo $(($(cat caps) | (1 << 6))) > caps # Add 8-bit support
echo $(($(cat caps) & ~(1 << 0))) > caps # Remove 4-bit support
echo $(($(cat caps) | (1 << 0))) > caps # Add 4-bit support
echo $(($(cat caps) & ~(1 << 30))) > caps # Remove cmd23 support
echo $(($(cat caps) | (1 << 30))) > caps # Add cmd23 support
echo $(($(cat caps) & ~(1 << 30))) > caps # Remove cmd23 support
echo $(($(cat caps) | (1 << 30))) > caps # Add cmd23 support
echo $(($(cat caps2) & ~(1 << 23))) > caps2 # Remove cqe support
echo $(($(cat caps2) | (1 << 23))) > caps2 # Add cqe support
echo $(($(cat caps2) & ~(1 << 24))) > caps2 # Remove cqe dcmd support
echo $(($(cat caps2) | (1 << 24))) > caps2 # Add cqe dcmd support
# Execute this again
echo on > /sys/bus/mmc/devices/mmc0\:0001/power/control
# Confirm ios information, check the output results
cat ios
```

<!-- Source EN PDF p.12; unit 97 -->

caps および caps2 によってサポートされるビット情報は、カーネル include/linux/mmc/host.h ファイルで照会できます。現在サポートされている caps と caps2 は次のとおりです。

<!-- Source EN PDF p.12; unit 98 -->

| キャップ | キャップ2 |
| --- | --- |
| MMC_CAP_AGGRESSIVE_PM | MMC_CAP2_HS400_1_8V |
| MMC_CAP_SD_HIGHSPEED | MMC_CAP2_HS400_1_2V |
| MMC_CAP_MMC_HIGHSPEED | MMC_CAP2_HS400_ES |
| MMC_CAP_UHS | MMC_CAP2_HS200_1_8V_SDR |
| MMC_CAP_DDR | MMC_CAP2_HS200_1_2V_SDR |
| MMC_CAP_4_BIT_DATA | MMC_CAP2_CQE |
| MMC_CAP_8_BIT_DATA | MMC_CAP2_CQE_DCMD |
| MMC_CAP_CMD23 |  |

<!-- Source EN PDF p.13; unit 99 -->

プロジェクトに追加の構成が必要な場合は、前述の `commit`` 0c11160a3c03bcf41fd1217d5e44e68ff078c54b ` の送信に従って、それらを自分で追加できます。

<!-- Source EN PDF p.13; unit 100 -->

## 3. . MMCテストの両立性のテスト {#3-mmc-test-compatibility-testing}

<!-- Source EN PDF p.13; unit 101 -->

SD カードに依存する製品は、SD カード固有の互換性テストに統合することをお勧めします。

<!-- Source EN PDF p.13; unit 102 -->

### 3.1 カーネル構成の確認 {#31-kernel-configuration-confirmation}

<!-- Source EN PDF p.13; unit 103 -->

`CONFIG_MMC_TEST=y` が有効になっていることを確認します。

```text
Device Drivers -->
   <*> MMC/SD/SDIO card support -->
   [*] MMC host test driver
```

モジュールとして構成されている場合は、起動後に `insmod mmc_test.ko` を実行します。

<!-- Source EN PDF p.13; unit 104 -->

### 3.2 使用法 {#32-usage}

<!-- Source EN PDF p.13; unit 105 -->

(1) すべての mmc デバイスをリストします。

```text
ls /sys/bus/mmc/devices/
```

(2) テストデバイス (SD カードなど) を特定し、ログからその結合パスを取得します。

```text
mmc1:aaaa
```

(3) mmcblk ドライバから SD カードを取り外します。

```text
echo 'mmc1:aaaa' > /sys/bus/mmc/drivers/mmcblk/unbind
```

(4)SDカードをmmc_testに結合しました。

```text
echo 'mmc1:aaaa' > /sys/bus/mmc/drivers/mmc_test/bind
```

(5) 以下のログが表示されるはずです。

```text
mmc_test mmc1:aaaa: Card claimed for testing.
```

(6) 利用可能なテストケースを確認します。

```text
cat /sys/kernel/debug/mmc1/mmc1:aaaa/testlist
```

(7) 必要に応じてテスト番号 N を選択します。以下の完全なテストの説明を参照してください。

```text
echo N > /sys/kernel/debug/mmc1/mmc1:aaaa/test
```

<!-- Source EN PDF p.14; unit 106 -->

### 3.3 出力結果 {#33-output-results}

<!-- Source EN PDF p.14; unit 107 -->

| 出力 | 意味 |
| --- | --- |
| mmc1: 結果: OK | テストが完了しました |
| mmc1: 結果: 失敗しました | テストが失敗しました |
| mmc1: 結果: 未サポート (ホストによる) | サポートされていないコントローラー構成 |
| mmc1: 結果: 未サポート (カードによる) | サポートされていないカード |

<!-- Source EN PDF p.15; unit 108 -->

### 3.4 テストの説明 {#34-test-description}

<!-- Source EN PDF p.15; unit 109 -->

元の英語のテスト名は、テストリストの出力と正確に比較するために保持されます。

| N | 元のテスト名 | 説明 |
| --- | --- | --- |
| 0 | すべてのテストを実行する | すべてのテストを実行する |
| 1 | 基本書き込み (データ検証なし) | データ検証を行わない書き込みテスト |
| 2 | 基本読み取り (データ検証なし) | データ検証なしの読み取りテスト |
| 3 | 基本書き込み（データベリファイあり） | データ検証を伴う書き込みテスト |
| 4 | 基本読み取り（データ検証付き） | データ検証を伴う読み取りテスト |
| 5 | マルチブロック書き込み | マルチブロック書き込み |
| 6 | マルチブロック読み取り | マルチブロック読み取り |
| 7 | 2 の累乗ブロック書き込み | パワーブロック書き込みも可能 |
| 8 | 2 の累乗ブロック読み取り | パワーブロック読み取りでも |
| 9 | 奇妙なサイズのブロック書き込み | さまざまな奇数ブロックサイズの書き込み |
| 10 | 奇妙なサイズのブロック読み取り | さまざまな奇数ブロック サイズの読み取り |
| 11 | 不正なアライメント書き込み | 不整列アドレスの単一ブロック書き込み |
| 12 | 不正なアライメント読み取り | 不整列アドレスの単一ブロック読み取り |
| 13 | 不正にアライメントされたマルチブロック書き込み | 不整列アドレスのマルチブロック書き込み |
| 14 | 不正にアライメントされたマルチブロック読み取り | 不整列アドレスのマルチブロック読み取り |
| 15 | 書き込み時にxfer_sizeをプロパー(起動障害) | マルチブロック書き込みに単一ブロック転送コマンドを使用するなど、意図的に間違った転送タイプを作成する |
| 16 | 読み出し(スタート失敗)でxfer_sizeをプロパー | マルチブロック読み取りに単一ブロック転送コマンドを使用するなど、意図的に間違った転送タイプを作成する |
| 17 | 書き込み時にxfer_sizeをプロパー(途中故障) | 15と同じですが、マルチブロック転送の途中で書き込みエラーを挿入します。 |
| 18 | 読み出し(途中故障)でxfer_sizeをプロパー | 16 と同じですが、マルチブロック転送の途中で読み取りエラーを挿入します。 |
| 19 | ハイメム書き込み | ハイメモリページを使用して単一ブロック書き込みデータを実行 |
| 20 | ハイメム読み取り | ハイメモリページを使用して単一ブロック読み取りデータを実行 |

<!-- Source EN PDF p.16; unit 110 -->

元の英語のテスト名は、テストリストの出力と正確に比較するために保持されます。

| N | 元のテスト名 | 説明 |
| --- | --- | --- |
| 21 | マルチブロック highmem 書き込み | ハイメモリページを使用してマルチブロック書き込みデータを実行 |
| 22 | マルチブロックの highmem 読み取り | ハイメモリページを使用してマルチブロック読み取りデータを実行 |
| 23 | 最良の場合の読み取りパフォーマンス | sg モードなしで 512K シーケンシャル読み取り、連続アドレスを実行 |
| 24 | 最良の場合の書き込みパフォーマンス | sg モードなしで 512K シーケンシャル書き込み、連続アドレスを実行 |
| 25 | 分散したページに対する最良の場合の読み取りパフォーマンス | 512K シーケンシャル読み取りを実行し、sg モードを有効にする |
| 26 | 分散したページからの最良の場合の書き込みパフォーマンス | 512K シーケンシャル書き込みを実行し、sg モードを有効にします。 CN p.14 では代わりに読むことが説明されています。 |
| 27 | 転送サイズ別の単一読み取りパフォーマンス | 単一ブロック読み取りパフォーマンス |
| 28 | 転送サイズ別の単一書き込みパフォーマンス | 単一ブロック書き込みパフォーマンス |
| 29 | 転送サイズ別のシングルトリムパフォーマンス | 単一ブロック消去のパフォーマンス |
| 30 | 転送サイズ別の連続読み取り性能 | 連続読み取りパフォーマンス |
| 31 | 転送サイズ別の連続書き込み性能 | 連続書き込みパフォーマンス |
| 32 | 転送サイズ別の連続トリム性能 | 連続消去性能 |
| 33 | 転送サイズごとのランダム読み取りパフォーマンス | ランダム読み取りパフォーマンス |
| 34 | 転送サイズごとのランダム書き込みパフォーマンス | ランダム書き込みパフォーマンス |
| 35 | 分散したページへの大規模な順次読み取り | sgモードを使用した大規模連続読み取りテスト |
| 36 | 分散したページからの大規模なシーケンシャル書き込み | sgモードを使用した大規模連続書き込みテスト |
| 37 | ブロッキング要求 4K から 4MB までの書き込みパフォーマンス | 4K から 4MB までのさまざまな転送長でブロッキング書き込みパフォーマンスをテストする |

<!-- Source EN PDF p.17; unit 111 -->

元の英語のテスト名は、テストリストの出力と正確に比較するために保持されます。

| N | 元のテスト名 | 説明 |
| --- | --- | --- |
| 38 | ノンブロッキング要求 4k から 4MB での書き込みパフォーマンス | 4K から 4MB までのさまざまな転送長でノンブロッキング書き込みパフォーマンスをテストします |
| 39 | ブロッキング要求 4K から 4MB までの読み取りパフォーマンス | 4K から 4MB までのさまざまな転送長でブロッキング読み取りパフォーマンスをテストする |
| 40 | ノンブロッキング要求 4k から 4MB での読み取りパフォーマンス | 4K から 4MB までのさまざまな転送長でノンブロッキング読み取りパフォーマンスをテストします |
| 41 | 書き込みパフォーマンス ブロッキング要求 1 ～ 512 sg elems | 1 ～ 512 sg 要素を使用してブロッキング書き込みパフォーマンスをテストする |
| 42 | 書き込みパフォーマンスのノンブロッキング要求 1 ～ 512 sg elems | 1 ～ 512 sg 要素を使用してノンブロッキング書き込みパフォーマンスをテストします |
| 43 | 読み取りパフォーマンス ブロッキング要求 1 ～ 512 sg 要素 | 1 ～ 512 sg 要素を使用してブロッキング読み取りパフォーマンスをテストする |
| 44 | 読み取りパフォーマンスのノンブロッキング要求 1 ～ 512 sg elems | 1 ～ 512 sg 要素を使用してノンブロッキング読み取りパフォーマンスをテストします。 CN p.15 に代わりに書くことが記載されています。 |
| 45 | リセットテスト | テスト項目をリセットする |
| 46 | 読み込み中のコマンド - ブロック数の設定なし (CMD23) | 読み込まれたときにさまざまなコマンドを送信(非CMD23メソッド) |
| 47 | 書き込み中のコマンド - 設定ブロックカウントなし (CMD23) | 書き込み中にさまざまなコマンドを送信(非CMD23メソッド) |
| 48 | 読み込み中のコマンド - セットブロックカウント(CMD23)を使用する | 読み込まれたときにさまざまなコマンドを送信 (CMD23メソッド) |
| 49 | 書き込み中のコマンド - セットブロックカウント(CMD23)を使用する | 書き込み中にさまざまなコマンドを送信(CMD23メソッド) |
| 50 | ブロック解除されていない読み込み中のコマンド - Set Block Count (CMD23) を使用します。 | ブロック解除されていない読み込み中にさまざまなコマンドを送信 (CMD23メソッド) |
| 51 | ブロック解除以外の書き込み中のコマンド - Set Block Count (CMD23) を使用する | ブロック解除以外の書き込み中にさまざまなコマンドを送信(CMD23メソッド) |

<!-- Source EN PDF p.18; unit 112 -->

## 4. . 一般的な問題のトラブルシューティング {#4-troubleshooting-common-issues}

<!-- Source EN PDF p.18; unit 113 -->

### 4.1 ハードウェア問題の分析 {#41-hardware-issue-analysis}

<!-- Source EN PDF p.18; unit 114 -->

(1)SDカード

<!-- Source EN PDF p.18; unit 115 -->

![元のSDカード ルーティングおよび検出ピン](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p018-X101.webp)

*オリジナルの SD カードのルーティングおよび検出ピン — 元の図の出典: EN PDF p.18.*

<!-- Source EN PDF p.18; unit 116 -->

左から右に次のとおりです。

<!-- Source EN PDF p.18; unit 117 -->

DET ----の検出ピン

<!-- Source EN PDF p.18; unit 118 -->

DATA1 ----のデータ ライン

<!-- Source EN PDF p.18; unit 119 -->

DATA0

<!-- Source EN PDF p.18; unit 120 -->

GND

<!-- Source EN PDF p.18; unit 121 -->

CLK ----クロック

<!-- Source EN PDF p.18; unit 122 -->

VCC_SD ---- SDカード電源

<!-- Source EN PDF p.18; unit 123 -->

VCCIO_SD ----のデータ ラインIOの電源

<!-- Source EN PDF p.18; unit 124 -->

CMD ----コマンドライン

<!-- Source EN PDF p.18; unit 125 -->

DATA3

<!-- Source EN PDF p.18; unit 126 -->

DATA2

<!-- Source EN PDF p.18; unit 127 -->

DET/CLK/GND を除き、他の DATA0 ～ 3/VCC_SD/VCCIO_SD/CMD はすべて約 3.3v である必要があり、最小値は 3v を下回ってはなりません。 DET ピンは挿入されると Low になり、取り外されると High になります。 DATA0 ～ 3/CMD の電圧は VCCIO_SD によって供給されるため、DATA0 ～ 3/CMD は VCCIO_SD と一致する必要があり、VCC_SD と VCCIO_SD も一致する必要があります (注: SD 3.0 では VCCIO_SD が 1.8v である必要があります)。

<!-- Source EN PDF p.18; unit 128 -->

VCC_SD/VCCIO_SDの電源が長期供給の場合、カードを差し込み、削除したときにVCC_SDとVCCIO_SDが崩壊しないようにしてください。

<!-- Source EN PDF p.18; unit 129 -->

(2) SDIO

<!-- Source EN PDF p.19; unit 130 -->

![元のSDIOデータおよび命令回路](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p019-X108.webp)

*オリジナルの SDIO データおよびコマンド回路 — 元の図の出典: EN PDF p.19.*

<!-- Source EN PDF p.19; unit 131 -->

![元のWiFi IOの供給および制御回路](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p019-X109.webp)

*オリジナルの WiFi IO 供給および制御回路 — 元の図の出典: EN PDF p.19.*

<!-- Source EN PDF p.19; unit 132 -->

![元のWiFiの発振器および供給の回路](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p019-X110.webp)

*オリジナルの WiFi 発振器と電源回路 — 元の図の出典: EN PDF p.19.*

<!-- Source EN PDF p.19; unit 133 -->

まず、ハードウェアを見てみましょう。主要な部品はすべて緑色の四角内にあります。

<!-- Source EN PDF p.19; unit 134 -->

WIFI_D0~3:データ ライン、普通高く、電圧はVCCIO_WLの電圧によって決まります;

<!-- Source EN PDF p.19; unit 135 -->

WIFI_CMD: コマンドライン、通常高、電圧は VCCIO_WL の電圧に依存します。

<!-- Source EN PDF p.19; unit 136 -->

WIFI_CLK:時計、通常低電圧はVCCIO_WLの電圧に依存します。

<!-- Source EN PDF p.19; unit 137 -->

VBAT_WL:WIFIモジュールの電源、常に高い、電源は3.3vを印刷する必要があります;

<!-- Source EN PDF p.19-20; unit 138 -->

VCCIO_WL:データ/CMD/CLK の IO 電源は 3.3 か 1.8v である場合もありますが、SDIO3.0 は 1.8v でなければなりません;

<!-- Source EN PDF p.20; unit 140 -->

WIFI_REG_ON: 3.3v は、通常動作するとき、WiFi がオフにすると 0v ;

<!-- Source EN PDF p.20; unit 141 -->

2 つの水晶発振器: 32K および 26M/37.4M、正常に動作している場合、どちらも波形出力を持ちます。

<!-- Source EN PDF p.20; unit 142 -->

(3) eMMC

<!-- Source EN PDF p.20; unit 143 -->

![元のeMMCの回路および供給](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p020-X113.webp)

※オリジナルeMMCの回路と供給 — オリジナルフィギュアソース: EN PDF p.20.*

<!-- Source EN PDF p.20; unit 144 -->

eMMCの有効な電圧組合せ:

<!-- Source EN PDF p.20; unit 145 -->

![元のeMMCの電圧組合せのテーブル](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p020-X114.webp)

※オリジナルeMMCの電圧コンビネーションテーブル — オリジナルフィギュアソース: EN PDF p.20.*

| VCC / VCCQ | 1.1 V–1.3 V | 1.70 V–1.95 V | 2.7 V–3.6 V |
| --- | --- | --- | --- |
| 2.7 V–3.6 V | 有効 | 有効 | 有効 (1) |
| 1.7 V–1.95 V | 有効 | 有効 | 無効です |

注1:HS200 または HS400 デバイスで VCCQ (I/O) 3.3 V の範囲はサポートされていません。

<!-- Source EN PDF p.20; unit 146 -->

VCC_FLASHはVCCに相当します;

<!-- Source EN PDF p.20; unit 147 -->

VCC_IOはVCCQに相当します;

<!-- Source EN PDF p.20; unit 148 -->

eMMC_CMD/DATA0~7/VCC_IOの電圧が一貫していることを確認します(1.8か3.3v);

<!-- Source EN PDF p.20; unit 149 -->

VCC_FLASH/VCC_IOの電圧が、電源オン、操作、睡眠中、または、および、急流状態に陥らないことを確実にします。

<!-- Source EN PDF p.20; unit 150 -->

可能であれば、clk、cmd、data の波形品質を測定して、波形が正常であることを確認します。

<!-- Source EN PDF p.20; unit 151 -->

### 4.2 波形解析 {#42-waveform-analysis}

<!-- Source EN PDF p.20; unit 152 -->

下図はモードでSDカードを認識した場合の波形タイミングチャートです（sdio、emmcも同様）。

<!-- Source EN PDF p.21; unit 153 -->

SD カードを識別する方法の簡単な説明: コントローラーは 48clk を送信し、48 ビット データを SD カードに伝送します。SD カードは 48clk と 48 ビット データでコントローラーに応答する必要があります。以下の図に示すように:

<!-- Source EN PDF p.21; unit 154 -->

![元のコマンドと応答のタイミング](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p021-X118.webp)

*元のコマンドと応答のタイミング — 元の図出典:EN PDF p.21.*

<!-- Source EN PDF p.21; unit 155 -->

![オリジナルホストコマンドとカードレスポンスオシロスコープキャプチャ](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p021-X119.webp)

*元のホスト コマンドおよびカード応答オシロスコープ キャプチャ — 元の図の出典: EN PDF p.21.*

<!-- Source EN PDF p.21; unit 156 -->

緑: SDMMC_CLK

<!-- Source EN PDF p.21; unit 157 -->

黄色: SDMMC_CMD: SDMMC_CMDはアイドル時に高いレベルで残っています。

<!-- Source EN PDF p.21; unit 158 -->

コントローラーによって送信された波形: 最初の 2 つのレベルに 1 つが High と 1 つが Low がある場合、それはコントローラーによって送信されたコマンドを示します。

<!-- Source EN PDF p.21; unit 159 -->

SD カードからの波形応答: 最初の 2 つのレベルに 2 つの連続したロー レベルがある場合、カード側が応答したことを示します。

<!-- Source EN PDF p.21; unit 160 -->

次に、コントローラーと応答には通常 48 ビットのデータが含まれるため、48 clk で完全なパッケージが構成されます。確認する必要があるのは、コントローラーがコマンドパッケージを送信した後、SD カード側が応答するかどうかです。

<!-- Source EN PDF p.21; unit 161 -->

### 4.3 ログ分析 {#43-log-analysis}

<!-- Source EN PDF p.21; unit 162 -->

(1) SDカードLOGを正しく認識する

<!-- Source EN PDF p.22; unit 163 -->

```text
[ 293.194013] mmc1: new high speed SDXC card at address 59b4
[ 293.198185] mmcblk1: mmc1:59b4 00000 59.6 GiB
[ 293.204351] mmcblk1: p1
```

<!-- Source EN PDF p.22; unit 164 -->

このような出力がカーネルに表示された場合は、SD カードが正しく識別され、使用可能なパーティション p1 があることを示します。

<!-- Source EN PDF p.22; unit 165 -->

SD カード デバイスがユーザー インターフェイスに表示されない場合、または使用できない場合は、vold などのユーザー空間ディスク デーモンのトラブルシューティングを行ってください。

<!-- Source EN PDF p.22; unit 166 -->

さらに、パーティションが使用可能かどうかを手動で確認します

<!-- Source EN PDF p.22; unit 167 -->

```text
mount -t vfat /dev/block/mmcblk1p1 /mnt
```

<!-- Source EN PDF p.22; unit 168 -->

または

<!-- Source EN PDF p.22; unit 169 -->

```text
mount -t vfat /dev/block/mmcblk1 /mnt
```

<!-- Source EN PDF p.22; unit 170 -->

次に、mnt ディレクトリに移動して、SD カードにファイルがあるかどうかを確認します。

<!-- Source EN PDF p.22; unit 171 -->

(2) 起動時にカードを読み取らないが、実行時にホットスワップすると正常に動作する: 電源の問題である可能性が高い

<!-- Source EN PDF p.22; unit 172 -->

例えば、すべての電源を切断し、HDMIが差し込まれるときにVCC_SDカードへの漏れがあるか、外部電源でテストする。

<!-- Source EN PDF p.22; unit 173 -->

(3) マウントの失敗:

<!-- Source EN PDF p.22; unit 174 -->

(1)のLOGを確認したのに、次のマウント失敗LOGを参照した場合

<!-- Source EN PDF p.22; unit 175 -->

```text
[ 2229.405694] FAT-fs (mmcblk1p1): bogus number of reserved sectors
[ 2229.405751] FAT-fs (mmcblk1p1): Can't find a valid FAT filesystem
```

<!-- Source EN PDF p.22; unit 176 -->

SDカードをFAT32ファイルシステムにフォーマットしてください。

<!-- Source EN PDF p.22; unit 177 -->

または NTFS: menuconfig を作成して NTFS ファイル システムのサポートを選択します。

<!-- Source EN PDF p.22; unit 178 -->

(4) 確率的な非認識:

<!-- Source EN PDF p.22; unit 179 -->

```text
mmc1: new high speed SD card at address b368
mmcblk1: mmc1:b368 SMI 486 MiB
[mmc1] Data transmission error !!!! MINTSTS: [0x00002000]
dwmmc_rockchip ff0c0000.rksdmmc: data FIFO error (status=00002000)
mmcblk1: error -110 sending status command, retrying
need_retune:0,brq->retune_retry_done:0.
```

<!-- Source EN PDF p.22; unit 180 -->

周波数を下げてカード検出遅延を増やし、電力の安定性を高めます。周波数の低減が正常に機能する場合は、ハードウェアのレイアウトを確認してください。

<!-- Source EN PDF p.22; unit 181 -->

```text
&sdmmc {
    card-detect-delay = <1200>;
}
```

<!-- Source EN PDF p.23; unit 182 -->

(5) TF カードがマウントされていますが、TF カードのディレクトリにアクセスできません。カードのファイル システムに問題があるようですが、Windows ではカードにアクセスできます。

<!-- Source EN PDF p.23; unit 183 -->

fsck を使用して TF カードを修復してみてください。

<!-- Source EN PDF p.23; unit 184 -->

(6) ハードウェアの問題、IO 電圧異常

<!-- Source EN PDF p.23; unit 185 -->

```text
Workqueue: kmmcd mmc_rescan
[<c0013e24>] (unwind_backtrace+0x0/0xe0) from [<c001172c>] (show_stack+0x10/0x14)
[<c001172c>] (show_stack+0x10/0x14) from [<c04fa444>] (dw_mci_set_ios+0x9c/0x21c)
[<c04fa444>] (dw_mci_set_ios+0x9c/0x21c) from [<c04e7748>] (mmc_set_chip_select+0x18/0x1c)
[<c04e7748>] (mmc_set_chip_select+0x18/0x1c) from [<c04ebd5c>] (mmc_go_idle+0x94/0xc4)
[<c04ebd5c>] (mmc_go_idle+0x94/0xc4) from [<c0748d80>] (mmc_rescan_try_freq+0x54/0xd0)
[<c0748d80>] (mmc_rescan_try_freq+0x54/0xd0) from [<c04e85d0>] (mmc_rescan+0x2c4/0x390)
[<c04e85d0>] (mmc_rescan+0x2c4/0x390) from [<c004d738>] (process_one_work+0x29c/0x458)
[<c004d738>] (process_one_work+0x29c/0x458) from [<c004da88>] (worker_thread+0x194/0x2d4)
[<c004da88>] (worker_thread+0x194/0x2d4) from [<c0052fb4>] (kthread+0xa0/0xac)
[<c0052fb4>] (kthread+0xa0/0xac) from [<c000da98>] (ret_from_fork+0x14/0x3c)
1409..dw_mci_set_ios: wait for unbusy timeout....... STATUS = 0x306 [mmc1]
```

<!-- Source EN PDF p.23; unit 186 -->

CMDラインとデータが高レベルの電圧であるかを確認してください。 IO電圧が低すぎるかどうかを確認し、IO電圧とパワードメイン構成が一貫しているかどうかを確認します。 SDIOインターフェースである場合は、VCCIO_WL電圧、VBAT_WL、WIFI_REG_ON、および水晶発振器が正常かどうかをトラブルシューティングすることをお勧めします。 また、長時間の配線を試みて、波動を低下させ、品質が低下するかどうかをトラブルシューティングします。

<!-- Source EN PDF p.23; unit 187 -->

### 4.4 その他の問題 {#44-other-issues}

<!-- Source EN PDF p.23; unit 188 -->

(1) SD カードは 1 線式モードでは正常に動作しますが、4 線式モードではエラーを報告します

> CN p.20 のコンテキスト: この問題は、U-Boot で発生すると明示的に説明されています。英語の見出しにはその文脈がありません。

<!-- Source EN PDF p.23; unit 189 -->

ほとんどの SOC の SD カードは JTAG と回線を共有しており、カードが挿入されていない場合、SOC は自動的に IO を JTAG 機能に切り替えます。

<!-- Source EN PDF p.23; unit 190 -->

EVB リファレンス ボードは SOC 要件に従って設計されており、SD DET のロー レベルはカードの挿入を示します。一部の顧客は、カード挿入用の SD DET ハイレベルを設計するために回路図を変更し、SOC が判断を誤って IO を JTAG 機能に切り替える可能性があります。

<!-- Source EN PDF p.23; unit 191 -->

ソリューション:対応するチップGRFレジスタ定義を探して、JTAG IOの自動切り替えをオフにするために無効にforce_jtagを設定してください。

<!-- Source EN PDF p.23; unit 192 -->

RV1126 の参照コード:

<!-- Source EN PDF p.23-24; unit 193 -->

```text
diff --git a/arch/arm/mach-rockchip/rv1126/rv1126.c b/arch/arm/mach-rockchip/rv1126/rv1126.c
index 311310d3f2..29b694df9c 100644
--- a/arch/arm/mach-rockchip/rv1126/rv1126.c
+++ b/arch/arm/mach-rockchip/rv1126/rv1126.c
@@ -544,6 +544,9 @@ void board_debug_uart_init(void)
 #ifndef CONFIG_TPL_BUILD
 int arch_cpu_init(void)
 {
+ struct rv1126_grf * const grf = (void *)GRF_BASE;
+
+ writel(0x00100000, &grf->iofunc_con3);
        /*
         * CONFIG_DM_RAMDISK: for ramboot that without SPL.
         */
```

<!-- Source EN PDF p.24; unit 195 -->

(2) SDカードの液漏れによるカード動作異常

<!-- Source EN PDF p.24; unit 196 -->

SDモジュールのIO電源が制御不能であるとき、3V3電源が提供される前にカードが差し込まれる場合、漏れはIOから発生し、SDカードの3V3電源の半レベルの電圧を引き起こします。これにより、一部のカードにスラブ異常が発生する可能性があるため、プラットフォームの互換性が悪いと宣言されます。 漏れの問題を解決するために、ドライバはSDカードがインサートされたときにプルダウンするSDカードIOを設定し、ディスクリークを解放し、SDV3V3V電源が電源を解除され、SDV3V3V3V3V電源が電源を回復する可能性があります。 電源がSDカードが電源が無効になるか、SDカードがSDカードが無効になっているか、SDカードがSDカードが、SDカードが無効にするか、SDカードがSDカードがSDカードが検出され、SDカードが解除されるとSDカードがSDカードがSDカードがSDカードが解除されると電源が解除されると、SDカードが解除されます。 SDカードの互換性の高い要件を持つ顧客は、SDKカーネルのdrivers/mmc/host/dw_mmc.cファイルには「mmc: dw_mmc: ノーマルとアイドルのピンクサー制御を追加」という投稿が含まれていることを確認し、独自のDTSノードを修正し、必要なクラック、cmd、およびデータラインでボードの実際の使用に応じて構成されるべきピクサーモードを追加します。

<!-- Source EN PDF p.24-25; unit 197 -->

```text
--- a/arch/arm/boot/dts/rv1126-evb-v10.dtsi
+++ b/arch/arm/boot/dts/rv1126-evb-v10.dtsi
    wireless_wlan: wireless-wlan {
@@ -104,9 +99,14 @@ sdmmc_pwren: sdmmc-pwren {
            rockchip,pins = <0 RK_PA1 RK_FUNC_GPIO &pcfg_pull_none>;
        };
+ sdmmc0_idle_pins: sdmmc-idle-pins {
+ rockchip,pins =
+ <3 RK_PA2 RK_FUNC_GPIO &pcfg_pull_down>,
+ <3 RK_PA3 RK_FUNC_GPIO &pcfg_pull_down>,
+ <3 RK_PA4 RK_FUNC_GPIO &pcfg_pull_down>,
+ <3 RK_PA5 RK_FUNC_GPIO &pcfg_pull_down>,
+ <3 RK_PA6 RK_FUNC_GPIO &pcfg_pull_down>,
+ <3 RK_PA7 RK_FUNC_GPIO &pcfg_pull_down>;
+ };
    };
@@ -140,21 +140,18 @@ &sdio {
 };
 &sdmmc {
    max-frequency = <200000000>;
    no-sdio;
    no-mmc;
    bus-width = <4>;
    cap-mmc-highspeed;
    cap-sd-highspeed;
    disable-wp;
- pinctrl-names = "default";
+ pinctrl-names = "normal", "idle";
    pinctrl-0 = <&sdmmc0_clk &sdmmc0_cmd &sdmmc0_det &sdmmc0_bus4>;
+ pinctrl-1 = <&sdmmc0_idle_gpios &sdmmc0_det>;
    vmmc-supply = <&vcc3v3_sd>;
    vqmmc-supply = <&vccio_sd>;
    status = "okay";
 };
```

{% endraw %}

