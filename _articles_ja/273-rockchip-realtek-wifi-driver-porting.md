---
title: 'Realtek Wi-Fi ドライバーを Rockchip に移植: RTL8723CS'
description: 'Realtek Wi-Fi ドライバーを Rockchip に移植: RTL8723CS'
excerpt: 'Realtek Wi-Fi ドライバーを Rockchip に移植: RTL8723CS'
translation_key: 273-rockchip-realtek-wifi-driver-porting
slug: 273-rockchip-realtek-wifi-driver-porting
lang: ja
date: '2026-10-30'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- アンドロイド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

この記事では、バイリンガルソースRK-SM-YF-210 V1.0の技術的な体をカバーしています。 RTL8723CS と Rockchip BSP カーネルインターフェイスを使用します。 ソースはカーネルバージョンを指定しません。WIFI_HALの要件は、Android 8.0以降に適用されます。 ArmSoM では、このプラットフォームのリファレンスです。実際のワイヤレスモジュール、SoC、BSP、カーネルインターフェイスを確認してください。 ハードウェア検証は行いません。 中国語UIを含む単一のバイリンガルPDFから図が来ます。別の英語の数字は存在しません。

## 1 目的 {#1-purpose}

開発者がRealtek Wi-FiドライバをRockchipに移植するのを支援します。 以下はrtl8723csです。

## 2 ドライバーの変更 {#2-driver-changes}

### 2.1 ドライバをカーネルに追加する {#21-add-the-driver-to-the-kernel}

一般的なディレクトリは、`drivers/net/wireless/rockchip_wlan/`です。 `Makefile` に追加:

```make
obj-$(CONFIG_RTL8723CS) += rtl8723cs/
```

同じディレクトリに `Kconfig` に追加します。

```kconfig
source "drivers/net/wireless/rockchip_wlan/rtl8723cs/Kconfig"
```

ドライバーパッケージを`rtl8723cs`に名前を変更し、`drivers/net/wireless/rockchip_wlan/rtl8723cs`に置きます。

### 2.2 ドライバーの Makefile を修正 {#22-modify-the-driver-makefile}

Realtek ドライバーは PC にデフォルト設定します。 Rockchipへの切り替え: `CONFIG_PLATFORM_I386_PC = y` を `n` に変更し、 `CONFIG_PLATFORM_ARM_RK3188 = n` を `y` に切り替えます。 Rockchipは`.ko`ドライバを使用します。モジュール名を`8723cs`に変更します。

```make
ifeq ($(CONFIG_PLATFORM_ARM_RK3188), y)
EXTRA_CFLAGS+= -DCONFIG_LITTLE_ENDIAN -DCONFIG_PLATFORM_ANDROID -DCONFIG_PLATFORM_ROCKCHIPS
……
#EXTRA_CFLAGS += -DRTW_ENABLE_WIFI_CONTROL_FUNC //注意这个要注释掉 Need to comment this out
……
MODULE_NAME := 8723cs
Endif
```

ソースの抜粋には、`Endif`で楕円と端が含まれているので、ここに保持されます。 実際のGNU のクローズキーワード、`endif`を下げて下さい。 `RTW_ENABLE_WIFI_CONTROL_FUNC`ラインをコメントアウトします。 Android 8.0以降では、`CONFIG_RTW_WIFI_HAL = n`を`CONFIG_RTW_WIFI_HAL = y`に変更することもできます。

### 2.3 エントリー関数の修正 {#23-modify-entry-functions}

一般的なRealtekエントリは、`rtw_drv_entry`です: USBは、`os_dep/linux/usb_intf.c`、SDIOは`os_dep/linux/sdio_intf.c`を使用し、PCIeは`os_dep/linux/pci_intf.c`を使用しています。

1. `static int __init rtw_drv_entry(void)`を`static int rtw_drv_entry(void)`に変更。
2. `static void __exit rtw_drv_halt(void)`を`static void rtw_drv_halt(void)`に変更。
3. `module_init(rtw_drv_entry);`と`module_exit(rtw_drv_halt);`のコメントを受け付けていません。
4. Rockchip エントリーのラッパーを追加します。

![変更前のエントリー関数(バイリンガルソース)](/docs/rockchip-realtek-wifi-driver-porting/images/pdf-p07-1.webp)

変更前のエントリー関数(バイリンガルソース)

![変更後のエントリーラッパー(ログラインはソースの右に既にクリップされています)](/docs/rockchip-realtek-wifi-driver-porting/images/pdf-p08-2.webp)

変更後のエントリーラッパー(ログラインはソースの右に既にクリップされています)

以下は、可視コードを記述します。 `DRIVERVERSION`を含む2つのログラインは、元の画像でクリップされます。コメントは、欠落文字を発明することなく識別します。 スクリーンショットで元の関数体が崩壊するので、これは完全なソースファイルではありません。

```c
#include <linux/rfkill-wlan.h>
extern int get_wifi_chip_type(void);
extern int rockchip_wifi_power(int on);
extern int rockchip_wifi_set_carddetect(int val);

int rockchip_wifi_init_module_rtkwifi(void)
{
#ifdef CONFIG_WIFI_LOAD_DRIVER_WHEN_KERNEL_BOOTUP
    int type = get_wifi_chip_type();
    if (type < WIFI_AP6XXX_SERIES || type == WIFI_ESP8089) return 0;
#endif
    printk("\n");
    printk("=======================================================\n");
    printk("==== Launching Wi-Fi driver! (Powered by Rockchip) ====\n");
    printk("=======================================================\n");
    /* Source log line clipped after DRIVERVERSION; see original figure. */
    rockchip_wifi_power(1);
    rockchip_wifi_set_carddetect(1);
    return rtw_drv_entry();
}

void rockchip_wifi_exit_module_rtkwifi(void)
{
#ifdef CONFIG_WIFI_LOAD_DRIVER_WHEN_KERNEL_BOOTUP
    int type = get_wifi_chip_type();
    if (type < WIFI_AP6XXX_SERIES || type == WIFI_ESP8089) return;
#endif
    printk("\n");
    printk("=======================================================\n");
    printk("==== Dislaunching Wi-Fi driver! (Powered by Rockchip) ====\n");
    printk("=======================================================\n");
    /* Source log line clipped after DRIVERVERSION; see original figure. */
    rtw_drv_halt();
    rockchip_wifi_set_carddetect(0);
    rockchip_wifi_power(0);
}
#ifdef CONFIG_WIFI_BUILD_MODULE
module_init(rockchip_wifi_init_module_rtkwifi);
module_exit(rockchip_wifi_exit_module_rtkwifi);
#else
#ifdef CONFIG_WIFI_LOAD_DRIVER_WHEN_KERNEL_BOOTUP
late_initcall(rockchip_wifi_init_module_rtkwifi);
module_exit(rockchip_wifi_exit_module_rtkwifi);
#else
EXPORT_SYMBOL(rockchip_wifi_init_module_rtkwifi);
EXPORT_SYMBOL(rockchip_wifi_exit_module_rtkwifi);
#endif
#endif
//module_init(rtw_drv_entry);
//module_exit(rtw_drv_halt);
```

### 2.4 RockchipMACアドレス対応(オプション) {#24-rockchip-mac-address-support-optional}

プロジェクトの必要があれば、`rtl8723cs/core/rtw_ieee80211.c`: `#include <linux/rfkill-wlan.h>` の `rockchip_wifi_mac_addr(mac)` のサポートを `void rtw_macaddr_cfg(u8 *out, const u8 *hw_mac_addr)` で加えて下さい。

![MACアドレス変更](/docs/rockchip-realtek-wifi-driver-porting/images/pdf-p09-3.webp)

MACアドレス変更

```c
/* Use the mac address stored in the Efuse */
if (hw_mac_addr) {
    _rtw_memcpy(mac, hw_mac_addr, ETH_ALEN);
}
if (!rockchip_wifi_mac_addr(mac)) {
    printk("Get mac address from flash:[%02x:%02x:%02x:%02x:%02x:%02x]\n", mac[0], mac[1],
        mac[2], mac[3], mac[4], mac[5]);
}
```

### 2.5 WOWLAN対応(オプション) {#25-wowlan-support-optional}

必要に応じてプロジェクトを切り替える `CONFIG_WOWLAN = n` とりあえず `CONFIG_GPIO_WAKEUP = n` に へ へ へ `y` ドライバー `Makefile` . . . アクセサリー `rockchip_wifi_get_oob_irq()` サポート `platform/platform_ops.c`:

![ウェイク割込みの変更](/docs/rockchip-realtek-wifi-driver-porting/images/pdf-p10-4.webp)

ウェイク割込みの変更

```c
#include <linux/rfkill-wlan.h>
extern unsigned int oob_irq;
int platform_wifi_power_on(void)
{
    int ret = 0;
    oob_irq = rockchip_wifi_get_oob_irq();
    return ret;
}
```

## リファレンス {#reference}

[公式ArmSoMのドキュメント](https://docs.armsom.org/)、RK-SM-YF-210 V1.0、PDFページ5〜10。

{% endraw %}
