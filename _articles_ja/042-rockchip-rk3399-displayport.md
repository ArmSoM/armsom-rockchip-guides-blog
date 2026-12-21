---
title: RK3399 DisplayPort 開発者ガイド:TCPM、EXTCON、HPD、PHY デバッグ
description: RK3399 DP機能、デバイスツリー構成、HPDパッチ、デバッグコマンド、PHYレジスタ例を完了します。
translation_key: 042-rockchip-rk3399-displayport
slug: 042-rockchip-rk3399-displayport
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- RK3399
- ディスプレイポート
- TCPM
- EXTCON
- PHY
keywords: ArmSoM RockchipRK3399 DisplayPort DPタイプC PHY
excerpt: RK3399 DP機能、デバイスツリー構成、HPDパッチ、デバッグコマンド、PHYレジスタ例を完了します。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RK3399 DisplayPort 開発者ガイド:TCPM、EXTCON、HPD、PHY デバッグ

これは、ソース記述されたLinuxカーネル4.4以降BSPのRockchip RK3399プラットフォームリファレンスです。 TCPMとEXTCONの設定は、各セクションで述べたカーネル範囲のみに適用されます。 これは、すべてのArmSoMボードのサポートを確立していません。実際のSoC、DP/Type-C配線、PDコントローラ、ファームウェア、デバイスツリー、BSPパッチを確認します。 いいえArmSoMハードウェア検証が行われました。 ログ、値、およびテストソースステートメントは、ソースステートメントまたはソースの生成物です。

ソース: RockchipRK3399開発者ガイド DisplayPort、異なるカバーの日付で両方の言語でV1.0.0。 ソースの一貫性を保持します。 例を登録するボード固有のコマンドは検証されません。 [編集ノート](/docs/rockchip-rk3399-displayport/EDITORIAL-NOTES.md)。 [ArmSoMの文書](https://docs.armsom.org/)· [Rockchip](https://www.rock-chips.com/)

## 1. . RK3399プラットフォームDPの紹介 {#1-introduction-to-rk3399-platform-dp}

### 1.1 機能概要 {#11-functional-overview}

RK3399 DP インターフェイスの機能パラメータは以下の通りです。

| 機能 | RK3399 |
| --- | --- |
| バージョン | 1.2 |
| SST | サポート |
| MST | サポートされていません |
| DSC | サポートされていません |
| 最大解像度 | 4K@60Hz |
| メインリンクレーン | 1/2/4レーン |
| メインリンク速度 | 5.4/2.7/1.62 Gbps/レーン |
| AUX_CH | 1 M |
| カラーフォーマット | RGB/YUV444/YUV422 |
| 色の濃さ | 8/10ビット |
| Type-Cのサポート | サポート |
| I2S | サポート |
| SPDIF | サポート |

### 1.2 DP、VOP、PHYの接続関係 {#12-connection-relationship-between-dp-vop-and-phy}

DP、VOP、PHYの接続関係は以下のとおりです。

![源の技術的な図(EN、6)](/docs/rockchip-rk3399-displayport/assets/en-p6-1.webp)

RK3399 には VOPB と VOPL の二つの VOP があり、DP の入力元としてどちらかを選択できます。VOPB を選択した場合の最大対応解像度は 4096x2160@60Hz、VOPL の場合は 2650x1600@60Hz です。DP 出力先には UPHY0 と UPHY1 がありますが、一度に利用できるのは一方だけで、同時には使用できません。

### 1.3 コードパス {#13-code-path}

カーネルドライバーコード

```text
# Controller
drivers/gpu/drm/rockchip/cdn-dp-core.c
drivers/gpu/drm/rockchip/cdn-dp-core.h

drivers/gpu/drm/rockchip/cdn-dp-link-training.c
drivers/gpu/drm/rockchip/cdn-dp-reg.c
drivers/gpu/drm/rockchip/cdn-dp-reg.h
# PHY
drivers/phy/rockchip/phy-rockchip-typec.c
```

リファレンス DTS 構成

```text
arch/arm64/boot/dts/rockchip/rk3399-evb-ind.dtsi
```

### 1.4 ドライバーのロード {#14-driver-loading}

RK3399 DPは内部マイクロ制御回路を持っています。 DPが作動する前に、ファームウェアを最初に読み、次の場所に格納します。

```text
/lib/firmware/rockchip/dptx.bin
```

ドライバーが正常にロードされたかどうかは、次のログから確認できます。

```text
[  3.796582][ T9] rockchip-drm display-subsystem: bound fec00000.dp (ops
cdn_dp_component_ops)
```

## 2. . 機能構成 {#2-functional-configuration}

DP と USB3.0 は PHY (Type-C PHY) を共有します。インターフェイスによっては 2 つの設定モードがあります: 1 つは DP の Alt モード (Type-C) であり、もう 1 つは Legacy Mode (DP 標準ポート) です。

これら 2 つの方法では、ソフトウェア フローの違いは最小限です。 Type-C インターフェイスの場合、TCPM アーキテクチャに基づく PD チップ ドライバーは、コールバック関数を通じて PHY ドライバーおよび DP コントローラー ドライバーに HPD 情報を通知します。 DP 標準ポートの場合、仮想 PD ドライバーは、HPD ピンで検出された HPD 情報を PHY ドライバーと DP コントローラーに通知します。

Type-C PHY のレーンとピンのマッピングは次のとおりです。

| PHY レーン/モジュール ピン | Type-C レセプタクル ピン |
| --- | --- |
| レーン0 (tx_p/m_ln_0) | TX1+/TX1- (ピンA2/A3) |
| レーン1(tx_rx_p/m_ln_1) | RX1+/RX1- (ピンB11/B10) |
| レーン2(tx_rx_p/m_ln_2) | RX2+/RX2- (ピンA11/A10) |
| レーン3 (tx_p/m_ln_3) | TX2+/TX2- (ピンB2/B3) |

Type-C PHY 上の USB および DP レーンのマッピングは、DP Alt Mode (Normal) にリストされている C、D、E などのマッピングをサポートします。

| PHY レーン | C | D | E |
| --- | --- | --- | --- |
| 0 | ML2 | SSTX | ML2 |
| 1 | ML3 | SSRX | ML3 |
| 2 | ML0 | ML0 | ML0 |
| 3 | ML1 | ML1 | ML1 |

フリップマッピングは次のとおりです。

| PHY レーン | C | D | E |
| --- | --- | --- | --- |
| 0 | ML0 | ML0 | ML0 |
| 1 | ML1 | ML1 | ML1 |
| 2 | ML2 | SSTX | ML2 |
| 3 | ML3 | SSRX | ML3 |

さらに、Type-C のノーマル側とフリップ側の極性は PHY 自体によって制御されます。

### 2.1 DP Alt モード (Type-C) {#21-dp-alt-mode-type-c}

たとえば、UPHY0のみの使用を試みると、DPインターフェイスを有効にするための設定は次のとおりです。

```text
&cdn_dp {
   status = "okay";
   phys = <&tcphy0_dp>;

};
```

DP で使用される VOP を指定します。たとえば、次のように VOPB を指定します。

```text
&dp_in_vopb {
   status = "okay";
};


&dp_in_vopl {
   status = "disabled";
};
```

PHY を有効にする:

```text
&tcphy0 {
   status = "okay";
};
```

Linux カーネル 5.10 以降のカーネル バージョンでは、PD チップ ドライバーは TCPM アーキテクチャを使用し、HPD 情報を通知するコールバック関数を登録します。 Linux カーネル 4.19 以前のカーネル バージョンでは、PD チップは EXTCON メカニズムを使用して HPD 情報を通知します。これら 2 つの異なるメカニズムでは、DTS および PD チップ関連の構成に違いがあります。

#### 2.1.1 TCPM アーキテクチャ構成 {#211-tcpm-architecture-configuration}

たとえば、UPHY0のみの使用を取ると、Type-C PHY は以下のように有効化して構成する必要があります。

```text
&tcphy0 {
   status = "okay";

   /* DP related config */

   svid = <0xff01>;
   /* DP related config */

   orientation-switch;
   port {
      #address-cells = <1>;
      #size-cells = <0>;
      tcphy0_orientation_switch: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&usbc0_orien_sw>;
      };


      /* DP related config */
      tcphy_dp_altmode_switch: endpoint@1 {
         reg = <1>;
         remote-endpoint = <&dp_mode_sw>;
      };
      /* DP related config */
   };
};
```

上記の構成では次のようになります。

svid: DP の場合、0xff01 の固定値です。

tcphy_dp_altmode_switch:PDチップノードと一致させるために使用される。

Type-C インターフェイスは、Type-C CC 検出と PD ネゴシエーションを通じてレーンと HPD 状態を構成する必要があります。したがって、PD チップを構成することも必要です。

```text
usb_con: connector {
   compatible = "usb-c-connector";
   label = "USB-C";

   data-role = "dual";
   power-role = "dual";
   try-power-role = "sink";
   op-sink-microwatt = <1000000>;
   sink-pdos =
      <PDO_FIXED(5000, 2500, PDO_FIXED_USB_COMM)>;
   source-pdos =
      <PDO_FIXED(5000, 1500, PDO_FIXED_USB_COMM)>;

   /* DP related config */
   displayport = <&cdn_dp>;

   altmodes {

      #address-cells = <1>;
      #size-cells = <0>;

      altmode@0 {
         reg = <0>;
         svid = <0xff01>;
         vdo = <0xffffffff>;

      };
   };
   /* DP related config */

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         usbc0_orien_sw: endpoint {
           remote-endpoint = <&tcphy0_orientation_switch>;

         };
      };
      /* DP related config */
      port@1 {
         reg = <1>;
         dp_mode_sw: endpoint {
           remote-endpoint = <&tcphy_dp_altmode_switch>;
         };
      };
      /* DP related config */
   };
};
```

ディスプレイポートは DP ノードとして構成されます。

altmode@0 ノードでは、svid は 0xff01 として固定的に構成され、vdo は 0xffffffff として固定的に構成されます。

型C PHY ノードと一致させるために、dp_mode_sw が使われます。

注: 現在サポートされている PD チップは fusb302 と Hub311 です。 fusb302 のドライバーは /drivers/usb/typec/tcpm/fusb302.c にあり、hub311 のドライバーは /drivers/usb/typec/tcpm/tcpci_husb311.c にあります。

#### 2.1.2 EXTCON機構の構成 {#212-extcon-mechanism-configuration}

たとえば、UPHY0のみの使用を取ると、Type-C PHY は以下のように有効化して構成する必要があります。

```text
&tcphy0 {
   extcon = <&fusb0>;
   status = "okay";

};
```

DP コントローラーの構成:

```text
&cdn_dp {
   status = "okay";
   extcon = <&fusb0>;

   phys = <&tcphy0_dp>;
};
```

上記の構成では次のようになります。

extcon は PD チップ ノードへの参照です。

### 2.2 レガシーモード (DP 標準ポート) {#22-legacy-mode-dp-standard-port}

たとえば、UPHY0のみの使用を試みると、DPインターフェイスを有効にする設定は Type-C インターフェースと同じです。DP インターフェイスを有効にするための構成は次のとおりです。

```text
&cdn_dp {
   status = "okay";
   phys = <&tcphy0_dp>;

};
```

DP で使用される VOP を指定します。たとえば、次のように VOPB を指定します。

```text
&dp_in_vopb {
   status = "okay";
};


&dp_in_vopl {
   status = "disabled";
};
```

PHY を有効にする:

```text
&tcphy0 {
   status = "okay";
};
```

標準インターフェイスを使用する場合、Linux カーネル 5.10 以降のカーネル バージョンでは、HPD 情報を取得するために GPIO 割り込みが使用されます。 Linux Kernel 4.19 以前のカーネルバージョンでは、HPD 情報の通知に EXTCON メカニズムが使用されており、コールバック関数または EXTCON メカニズムを通じて HPD ピンの情報を通知するには、特定のパッチが必要です。

#### 2.2.1 DP レーン マッピング {#221-dp-lane-mapping}

Type-C PHY インターフェイスでは、PHY レーンと Type-C ピンの関係は次のとおりです。

| PHY レーン/モジュール ピン | Type-C レセプタクル ピン |
| --- | --- |
| レーン0 (tx_p/m_ln_0) | TX1+/TX1- (ピンA2/A3) |
| レーン1(tx_rx_p/m_ln_1) | RX1+/RX1- (ピンB11/B10) |
| レーン2(tx_rx_p/m_ln_2) | RX2+/RX2- (ピンA11/A10) |
| レーン3 (tx_p/m_ln_3) | TX2+/TX2- (ピンB2/B3) |

PHY レーンは、4 レーン マッピングと 2 レーン マッピングの 2 つの固定マッピング方法のみをサポートします。

4 レーンのマッピングは次のとおりです。

| PHY レーン | DPレーン |
| --- | --- |
| レーン0 | ML2 |
| レーン1 | ML3 |
| レーン2 | ML0 |
| レーン3 | ML1 |

2 レーンのマッピングは次のとおりです。

| PHY レーン | DPレーン |
| --- | --- |
| レーン2 | ML0 |
| レーン3 | ML1 |

#### 2.2.2 HPD 通知パッチ {#222-hpd-notification-patch}

Linux カーネル 4.19 以前のカーネル バージョンでは、EXTCON メカニズムを使用して HPD 情報を通知するため、次のパッチを適用する必要があります。

```text
diff --git a/drivers/extcon/Kconfig b/drivers/extcon/Kconfig
index de15bf55895b..90f5c9eb956c 100644
--- a/drivers/extcon/Kconfig

+++ b/drivers/extcon/Kconfig
@@ -158,4 +158,10 @@ config EXTCON_USBC_CROS_EC
       Say Y here to enable USB Type C cable detection extcon support when
       using Chrome OS EC based USB Type-C ports.
@@ -158,4 +158,10 @@ config EXTCON_USBC_CROS_EC
       Say Y here to enable USB Type C cable detection extcon support when
       using Chrome OS EC based USB Type-C ports.

+config EXTCON_PD_VIRTUAL
+     tristate "Rockchip Virtual PD EXTCON support"
+     depends on GPIOLIB
+     help
+       Say Y here to enable Rockchip Virtual PD extcon support.
+

 endif
diff --git a/drivers/extcon/Makefile b/drivers/extcon/Makefile
index 0888fdeded72..d8dd2b8647c9 100644
--- a/drivers/extcon/Makefile
+++ b/drivers/extcon/Makefile
@@ -22,3 +22,4 @@ obj-$(CONFIG_EXTCON_RT8973A) += extcon-rt8973a.o
 obj-$(CONFIG_EXTCON_SM5502) += extcon-sm5502.o
 obj-$(CONFIG_EXTCON_USB_GPIO) += extcon-usb-gpio.o
 obj-$(CONFIG_EXTCON_USBC_CROS_EC) += extcon-usbc-cros-ec.o
+obj-$(CONFIG_EXTCON_PD_VIRTUAL) += extcon-pd-virtual.o
diff --git a/drivers/extcon/extcon-pd-virtual.c b/drivers/extcon/extcon-pd-virtual.c
new file mode 100755

index 000000000000..94095beff9ff
--- /dev/null
+++ b/drivers/extcon/extcon-pd-virtual.c
@@ -0,0 +1,578 @@
+/*
+ * Copyright (c) 2024, Fuzhou Rockchip Electronics Co., Ltd
+ *
+ * This program is free software; you can redistribute it and/or modify it
+ * under the terms and conditions of the GNU General Public License,
+ * version 2, as published by the Free Software Foundation.
+ */
+
+#include <linux/init.h>

+#include <linux/kernel.h>
+#include <linux/module.h>
+#include <linux/platform_device.h>
+#include <linux/slab.h>
+#include <linux/extcon-provider.h>
+#include <linux/gpio.h>
+#include <linux/of_gpio.h>
+#include <linux/irq.h>
+#include <linux/interrupt.h>
+#include <linux/delay.h>
+
+struct virtual_pd {

+     struct extcon_dev *extcon;
+     struct gpio_desc *gpio_vbus_5v;
+     struct gpio_desc *gpio_hdmi_5v;
+     struct gpio_desc *gpio_irq;
+     struct device *dev;
+     bool flip;
+     bool usb_ss;
+     bool enable;
+     u8 mode;
+     int irq;
+     int enable_irq;
+     int plug_state;
+     struct work_struct work;
+     struct workqueue_struct *virtual_pd_wq;
+     spinlock_t irq_lock;
+     struct delayed_work irq_work;

+     int shake_lev;
+};
+
+static const unsigned int vpd_cable[] = {
+     EXTCON_USB,
+     EXTCON_USB_HOST,
+     EXTCON_USB_VBUS_EN,
+     EXTCON_CHG_USB_SDP,
+     EXTCON_CHG_USB_CDP,
+     EXTCON_CHG_USB_DCP,
+/*
+ FIXME: There's no real pd phy, control the charging is very

+ dangerous, just rely on the BC detection. We don't use slow
+ and fast.
+*/
+     EXTCON_CHG_USB_SLOW,
+     EXTCON_CHG_USB_FAST,
+     EXTCON_DISP_DP,
+     EXTCON_NONE,
+};
+
+enum vpd_mode {
+     VPD_DFP = 0,
+     VPD_UFP,
+     VPD_DP,

+     VPD_DP_UFP,
+};
+
+static void vpd_set_vbus_enable(struct virtual_pd *vpd, bool enable)
+{
+     extcon_set_state(vpd->extcon, EXTCON_USB_VBUS_EN, enable);
+     extcon_sync(vpd->extcon, EXTCON_USB_VBUS_EN);
+     if (vpd->gpio_vbus_5v)
+           gpiod_set_raw_value(vpd->gpio_vbus_5v, enable);
+}
+
+static void vpd_extcon_notify(struct virtual_pd *vpd, bool flip, bool usb_ss,

+                     bool dfp, bool ufp, bool dp)
+{
+     union extcon_property_value property;
+
+     property.intval = flip;
+     extcon_set_property(vpd->extcon, EXTCON_USB,
+                    EXTCON_PROP_USB_TYPEC_POLARITY, property);
+     extcon_set_property(vpd->extcon, EXTCON_USB_HOST,
+                    EXTCON_PROP_USB_TYPEC_POLARITY, property);
+     extcon_set_property(vpd->extcon, EXTCON_DISP_DP,
+                    EXTCON_PROP_USB_TYPEC_POLARITY, property);
+
+     property.intval = usb_ss;
+     extcon_set_property(vpd->extcon, EXTCON_USB,
+                    EXTCON_PROP_USB_SS, property);
+     extcon_set_property(vpd->extcon, EXTCON_USB_HOST,

+                    EXTCON_PROP_USB_SS, property);
+     extcon_set_property(vpd->extcon, EXTCON_DISP_DP,
+                    EXTCON_PROP_USB_SS, property);
+     extcon_set_state(vpd->extcon, EXTCON_USB, ufp);
+     extcon_set_state(vpd->extcon, EXTCON_USB_HOST, dfp);
+     extcon_set_state(vpd->extcon, EXTCON_DISP_DP, dp);
+     extcon_sync(vpd->extcon, EXTCON_USB);
+     extcon_sync(vpd->extcon, EXTCON_USB_HOST);
+     extcon_sync(vpd->extcon, EXTCON_DISP_DP);
+}
+
+static void vpd_extcon_notify_set(struct virtual_pd *vpd)

+{
+     bool flip = vpd->flip, usb_ss = vpd->usb_ss;
+     bool dfp = 0, ufp = 0, dp = 0;
+
+     switch (vpd->mode) {
+     case VPD_DFP:
+           dfp = 1;
+           break;
+     case VPD_DP:
+           dp = 1;
+           dfp = 1;
+           break;
+     case VPD_DP_UFP:

+           dp = 1;
+           ufp = 1;
+           break;
+     case VPD_UFP:
+           /* fall through */
+     default:
+           ufp = 1;
+           break;
+     }
+
+     vpd_set_vbus_enable(vpd, !ufp);
+     vpd_extcon_notify(vpd, flip, usb_ss, dfp, ufp, dp);

+}
+
+static void vpd_extcon_notify_clr(struct virtual_pd *vpd)
+{
+     vpd_set_vbus_enable(vpd, 0);
+     vpd_extcon_notify(vpd, vpd->flip, vpd->usb_ss, 0, 0, 0);
+}
+
+static ssize_t vpd_flip_show(struct device *dev,
+                    struct device_attribute *attr, char *buf)
+{
+     struct virtual_pd *vpd = dev_get_drvdata(dev);
+
+     return sprintf(buf, "%d\n", vpd->flip);
+}
+

+static ssize_t vpd_flip_store(struct device *dev,
+                     struct device_attribute *attr,
+                     const char *buf, size_t count)
+{
+     struct virtual_pd *vpd = dev_get_drvdata(dev);
+
+     if (vpd->enable)
+           goto out;
+
+     if (strncmp(buf, "1", 1) == 0)
+           vpd->flip = true;
+     else

+           vpd->flip = false;
+out:
+     return count;
+}
+static DEVICE_ATTR(flip, S_IWUSR | S_IRUSR, vpd_flip_show, vpd_flip_store);
+
+static ssize_t vpd_ss_show(struct device *dev,
+                   struct device_attribute *attr, char *buf)
+{
+     struct virtual_pd *vpd = dev_get_drvdata(dev);
+
+     return sprintf(buf, "%d\n", vpd->usb_ss);
+}

+
+static ssize_t vpd_ss_store(struct device *dev,
+                     struct device_attribute *attr,
+                     const char *buf, size_t count)
+{
+     struct virtual_pd *vpd = dev_get_drvdata(dev);
+
+     if (vpd->enable)
+           goto out;
+
+     if (strncmp(buf, "1", 1) == 0)
+           vpd->usb_ss = true;

+     else
+           vpd->usb_ss = false;
+out:
+     return count;
+}
+static DEVICE_ATTR(ss, S_IWUSR | S_IRUSR, vpd_ss_show, vpd_ss_store);
+
+static ssize_t vpd_mode_show(struct device *dev,
+                   struct device_attribute *attr, char *buf)
+{
+     struct virtual_pd *vpd = dev_get_drvdata(dev);
+
+     return sprintf(buf, "%d\n", vpd->mode);
+}
+
+static ssize_t vpd_mode_store(struct device *dev,

+                     struct device_attribute *attr,
+                     const char *buf, size_t count)
+{
+     struct virtual_pd *vpd = dev_get_drvdata(dev);
+
+     if (vpd->enable)
+           goto out;
+
+     if (strncmp(buf, "0", 1) == 0)
+           vpd->mode = VPD_DFP;
+     else if (strncmp(buf, "2", 1) == 0)
+           vpd->mode = VPD_DP;

+     else if (strncmp(buf, "3", 1) == 0)
+           vpd->mode = VPD_DP_UFP;
+     else
+           vpd->mode = VPD_UFP;
+out:
+     return count;
+}
+static DEVICE_ATTR(mode, S_IWUSR | S_IRUSR, vpd_mode_show, vpd_mode_store);
+
+static ssize_t vpd_enable_show(struct device *dev,
+                    struct device_attribute *attr, char *buf)
+{
+     struct virtual_pd *vpd = dev_get_drvdata(dev);

+
+     return sprintf(buf, "%d\n", vpd->enable);
+}
+
+static ssize_t vpd_enable_store(struct device *dev,
+                     struct device_attribute *attr,
+                     const char *buf, size_t count)
+{
+     struct virtual_pd *vpd = dev_get_drvdata(dev);
+
+     if (strncmp(buf, "1", 1) == 0) {
+           if (vpd->enable)

+                 goto out;
+           vpd->enable = true;
+           vpd_extcon_notify_set(vpd);
+     } else {
+           if (!vpd->enable)
+                 goto out;
+           vpd->enable = false;
+           vpd_extcon_notify_clr(vpd);
+     }
+out:
+     return count;
+}
+static DEVICE_ATTR(enable, S_IWUSR | S_IRUSR, vpd_enable_show, vpd_enable_store);
+
+static struct attribute *vpd_attributes[] = {
+     &dev_attr_flip.attr,

+     &dev_attr_ss.attr,
+     &dev_attr_mode.attr,
+     &dev_attr_enable.attr,
+     NULL
+};
+
+static const struct attribute_group vpd_attr_group = {
+     .attrs = vpd_attributes,
+};
+
+void vpd_irq_disable(struct virtual_pd *vpd)
+{

+     unsigned long irqflags = 0;
+
+     spin_lock_irqsave(&vpd->irq_lock, irqflags);
+     if (!vpd->enable_irq) {
+           disable_irq_nosync(vpd->irq);
+           vpd->enable_irq = 1;
+     } else {
+           dev_warn(vpd->dev, "irq have already disabled\n");
+     }
+     spin_unlock_irqrestore(&vpd->irq_lock, irqflags);
+}
+
+void vpd_irq_enable(struct virtual_pd *vpd)

+{
+     unsigned long irqflags = 0;
+
+     spin_lock_irqsave(&vpd->irq_lock, irqflags);
+     if (vpd->enable_irq) {
+           enable_irq(vpd->irq);
+           vpd->enable_irq = 0;
+     }
+     spin_unlock_irqrestore(&vpd->irq_lock, irqflags);
+}
+
+static void virtual_pd_work_func(struct work_struct *work)

+{
+     struct virtual_pd *vpd;
+
+     vpd = container_of(work, struct virtual_pd, work);
+     dev_info(vpd->dev, "%s %d =====>\n",__FUNCTION__,__LINE__);
+}
+
+static void extcon_pd_delay_irq_work(struct work_struct *work)
+{
+     struct virtual_pd *vpd =
+           container_of(work, struct virtual_pd, irq_work.work);
+     int lev;
+
+     lev = gpiod_get_raw_value(vpd->gpio_irq);
+
+     if(vpd->shake_lev != lev) {

+           vpd_irq_enable(vpd);
+           return;
+     }
+
+     switch(vpd->plug_state) {
+           case 1:
+                 if(lev==0) {
+                       vpd->enable = false;
+                       vpd_extcon_notify_clr(vpd);
+                       vpd->plug_state=0;
+                 }
+                 break;

+           case 0:
+                 if(lev==1) {
+                       vpd->enable = true;
+                       vpd_extcon_notify_set(vpd);
+                       vpd->plug_state=1;
+                 }
+                 break;
+           default:
+                 break;
+     }
+     vpd_irq_enable(vpd);
+}
+

+static irqreturn_t dp_det_irq_handler(int irq, void *dev_id)
+{
+     struct virtual_pd *vpd = dev_id;
+     int lev;
+
+     lev=gpiod_get_raw_value(vpd->gpio_irq);
+     vpd->shake_lev = lev;
+     schedule_delayed_work(&vpd->irq_work, msecs_to_jiffies(10));
+     vpd_irq_disable(vpd);
+     return IRQ_HANDLED;
+}
+

+static void vpd_extcon_init(struct virtual_pd *vpd)
+{
+     struct device *dev = vpd->dev;
+     u32 tmp = 0;
+     int ret = 0;
+
+     ret = device_property_read_u32(dev, "vpd,init-flip", &tmp);
+     if (ret < 0)
+           vpd->flip = 0;
+     else
+           vpd->flip = tmp;
+     dev_dbg(dev, "init-flip = %d\n", vpd->flip);
+
+     ret = device_property_read_u32(dev, "vpd,init-ss", &tmp);
+     if (ret < 0)
+           vpd->usb_ss = 0;

+     else
+           vpd->usb_ss = tmp;
+     dev_dbg(dev, "init-ss = %d\n", vpd->usb_ss);
+
+     ret = device_property_read_u32(dev, "vpd,init-mode", &tmp);
+     if (ret < 0)
+           vpd->mode = 0;
+     else
+           vpd->mode = tmp;
+     dev_dbg(dev, "init-mode = %d\n", vpd->flip);
+     if(gpiod_get_raw_value(vpd->gpio_irq)) {
+           vpd_extcon_notify_set(vpd);

+           vpd->plug_state=1;
+     }
+}
+
+static int vpd_extcon_probe(struct platform_device *pdev)
+{
+     struct virtual_pd *vpd;
+     struct device *dev = &pdev->dev;
+     int ret = 0;
+
+     dev_info(dev, "%s: %d start\n", __func__, __LINE__);
+
+     vpd = devm_kzalloc(dev, sizeof(*vpd), GFP_KERNEL);

+     if (!vpd)
+           return -ENOMEM;
+
+     vpd->dev = dev;
+     dev_set_drvdata(dev, vpd);
+     vpd->enable = 1;
+
+     vpd->extcon = devm_extcon_dev_allocate(dev, vpd_cable);
+     if (IS_ERR(vpd->extcon)) {
+           dev_err(dev, "allocat extcon failed\n");
+           return PTR_ERR(vpd->extcon);
+     }

+
+     ret = devm_extcon_dev_register(dev, vpd->extcon);
+     if (ret) {
+           dev_err(dev, "register extcon failed: %d\n", ret);
+           return ret;
+     }
+
+     vpd->gpio_vbus_5v = devm_gpiod_get_optional(dev,"vbus-5v",
+                                     GPIOD_OUT_LOW);
+     if (IS_ERR(vpd->gpio_vbus_5v)) {
+           dev_warn(dev, "maybe miss named GPIO for vbus-5v\n");
+           vpd->gpio_vbus_5v = NULL;
+     } else
+           gpiod_set_raw_value(vpd->gpio_vbus_5v, 0);
+
+     vpd->gpio_hdmi_5v = devm_gpiod_get_optional(dev,"hdmi-5v",

+                                     GPIOD_OUT_LOW);
+     if (IS_ERR(vpd->gpio_hdmi_5v)) {
+           dev_warn(dev, "maybe miss named GPIO for gpio_hdmi_5v\n");
+           vpd->gpio_hdmi_5v = NULL;
+     }
+
+     vpd->gpio_irq = devm_gpiod_get_optional(dev,"dp-det",
+                                     GPIOD_OUT_LOW);
+     if (IS_ERR(vpd->gpio_irq)) {
+           dev_warn(dev, "maybe miss named GPIO for dp-det\n");
+           vpd->gpio_irq = NULL;
+     }

+
+     ret = extcon_set_property_capability(vpd->extcon, EXTCON_USB,
+                                EXTCON_PROP_USB_TYPEC_POLARITY);
+     if (ret) {
+           dev_err(dev,
+                 "set USB property capability failed: %d\n", ret);
+           return ret;
+     }
+
+     ret = extcon_set_property_capability(vpd->extcon, EXTCON_USB_HOST,
+                                EXTCON_PROP_USB_TYPEC_POLARITY);
+     if (ret) {
+           dev_err(dev,

+                 "set USB_HOST property capability failed: %d\n",
+                 ret);
+           return ret;
+     }
+
+     ret = extcon_set_property_capability(vpd->extcon, EXTCON_DISP_DP,
+                                EXTCON_PROP_USB_TYPEC_POLARITY);
+     if (ret) {
+           dev_err(dev,
+                 "set DISP_DP property capability failed: %d\n",
+                 ret);
+           return ret;

+     }
+
+     ret = extcon_set_property_capability(vpd->extcon, EXTCON_USB,
+                                EXTCON_PROP_USB_SS);
+     if (ret) {
+           dev_err(dev,
+                 "set USB USB_SS property capability failed: %d\n",
+                 ret);
+           return ret;
+     }
+
+     ret = extcon_set_property_capability(vpd->extcon, EXTCON_USB_HOST,
+                                EXTCON_PROP_USB_SS);
+     if (ret) {
+           dev_err(dev,
+                 "set USB_HOST USB_SS property capability failed: %d\n",

+                 ret);
+           return ret;
+     }
+
+     ret = extcon_set_property_capability(vpd->extcon, EXTCON_DISP_DP,
+                                EXTCON_PROP_USB_SS);
+     if (ret) {
+           dev_err(dev,
+                 "set DISP_DP USB_SS property capability failed: %d\n",
+                 ret);
+           return ret;
+     }

+
+     ret = extcon_set_property_capability(vpd->extcon, EXTCON_CHG_USB_FAST,
+                                EXTCON_PROP_USB_TYPEC_POLARITY);
+     if (ret) {
+           dev_err(dev,
+                 "set USB_PD property capability failed: %d\n", ret);
+           return ret;
+     }
+
+     vpd_extcon_init(vpd);
+     INIT_DELAYED_WORK(&vpd->irq_work, extcon_pd_delay_irq_work);
+
+     vpd->irq=gpiod_to_irq(vpd->gpio_irq);

+     dev_info(dev, "%s %d =====>%d\n",__FUNCTION__,__LINE__,vpd->irq);
+     if (vpd->irq){
+           ret = devm_request_threaded_irq(dev,
+                                  vpd->irq,
+                                  NULL,
+                                  dp_det_irq_handler,
+                                  //IRQF_TRIGGER_HIGH | IRQF_ONESHOT,
+                                  IRQF_TRIGGER_FALLING | IRQF_TRIGGER_RISING |
+                                  IRQF_ONESHOT,
+                                  NULL,
+                                  vpd);
+     } else {

+           dev_err(dev,"gpio can not be irq !\n");
+     }
+
+     vpd->virtual_pd_wq = create_workqueue("virtual_pd_wq");
+     INIT_WORK(&vpd->work, virtual_pd_work_func);
+     ret = sysfs_create_group(&dev->kobj, &vpd_attr_group);
+     if (ret < 0)
+           dev_warn(dev, "attr group create failed\n");
+
+     dev_info(dev, "%s: %d sussess\n", __func__, __LINE__);
+
+     return 0;
+}
+
+static int vpd_extcon_remove(struct platform_device *pdev)
+{

+     return 0;
+}
+
+#ifdef CONFIG_PM_SLEEP
+static int vpd_extcon_suspend(struct device *dev)
+{
+     struct virtual_pd *vpd = dev_get_drvdata(dev);
+
+     int lev=0;
+     lev = gpiod_get_raw_value(vpd->gpio_irq);
+     cancel_delayed_work_sync(&vpd->irq_work);
+     vpd_irq_disable(vpd);

+     if (vpd->gpio_hdmi_5v)
+           gpiod_set_raw_value(vpd->gpio_hdmi_5v, 0);
+     return 0;
+}
+
+static int vpd_extcon_resume(struct device *dev)
+{
+     struct virtual_pd *vpd = dev_get_drvdata(dev);
+     if (vpd->gpio_hdmi_5v) {
+           gpiod_set_raw_value(vpd->gpio_hdmi_5v, 1);
+           msleep(800);
+     }
+     vpd_irq_enable(vpd);

+     return 0;
+}
+#endif
+
+static SIMPLE_DEV_PM_OPS(vpd_extcon_pm_ops,
+                 vpd_extcon_suspend, vpd_extcon_resume);
+
+static const struct of_device_id vpd_extcon_dt_match[] = {
+     { .compatible = "linux,extcon-pd-virtual", },
+     { /* sentinel */ }
+};
+MODULE_DEVICE_TABLE(of, usb_extcon_dt_match);

+
+static struct platform_driver vpd_extcon_driver = {
+     .probe      = vpd_extcon_probe,
+     .remove     = vpd_extcon_remove,
+     .driver     = {
+           .name = "extcon-pd-virtual",
+           .pm   = &vpd_extcon_pm_ops,
+           .of_match_table = vpd_extcon_dt_match,
+     },
+};
+
+static int __init __vpd_extcon_init(void)
+{
+          return platform_driver_register(&vpd_extcon_driver);
+}
+

+static void __exit __vpd_extcon_exit(void)
+{
+          platform_driver_unregister(&vpd_extcon_driver);
+}
+
+module_init(__vpd_extcon_init);
+module_exit(__vpd_extcon_exit);
+
+MODULE_LICENSE("GPL");
+MODULE_AUTHOR("rockchip");
+MODULE_DESCRIPTION("Virtual Typec-pd extcon driver");
```

上記のパッチに加えて、次のコンパイル オプションを有効にする必要があります。

```text
CONFIG_EXTCON_PD_VIRTUAL=y
```

#### 2.2.3 DTS 構成 {#223-dts-configuration}

ハードウェア設計が次の場合、UPHY0のみの使用を例にとらえ、以下の図にDPレーンマッピングが表示されます。

![出典技術図(EN、24)](/docs/rockchip-rk3399-displayport/assets/en-p24-1.webp)

![出典技術図(EN、25)](/docs/rockchip-rk3399-displayport/assets/en-p25-1.webp)

![出典技術図(EN、25)](/docs/rockchip-rk3399-displayport/assets/en-p25-2.webp)

2.2.3.1 カーネル 5.10 以降のバージョン

cdn-dp ノードの構成は次のとおりです。

```text
&cdn_dp {
   status = "okay";

   pinctrl-names = "default";
   pinctrl-0 = <&dp_hpd>;
   hpd-gpios = <&gpio4 RK_PD1 GPIO_ACTIVE_HIGH>;
   phys = <&tcphy0_dp>;
};
&pinctrl {
   ...

   dp {
      dp_hpd: dp-hpd {
         rockchip,pins = <4 RK_PD1 RK_FUNC_GPIO &pcfg_pull_down>;
      };
   };
   ...
};
```

PHY ノード構成:

```text
&tcphy0 {
   status = "okay";
   rockchip, dp-lane-mux = <2 3 0 1>;

}
```

ハードウェア設計が 2 レーン構成の場合は、PHY ノード構成を次のように変更します。

```text
&tcphy0 {
   status = "okay";
   rockchip, dp-lane-mux = <2 3>;

}
```

2.2.3.2 カーネル 4.19 以前のバージョン

仮想 EXTCON ドライバーの構成は次のとおりです。

```text
/ {
   vpd0: virtual-pd0 {
      compatible = "linux,extcon-pd-virtual";

      dp-det-gpios = <&gpio4 RK_PD1 GPIO_ACTIVE_HIGH>;
      /* 0: normal, 1: flip*/
      vpd,init-flip = <0>;
      /* 0: dfp, 1: ufp, 2: dp 3: dp/ufp */
      vpd,init-mode = <2>;
   };
};
```

上記の構成では次のようになります。

dp-det-gpios: HPD GPIO

vpd,init-flip: Type-C がフリップ マッピングであるかどうかを構成するために使用されます。 0 は通常のマッピング、1 はフリップ マッピングです。

vpd,init-mode: 現在の PHY 使用モードを設定するために使用されます。 0 と 1 は USB のみ、2 は DP のみ、3 は USB/DP 共有です。

DP コントローラー ノードの構成:

```text
&cdn_dp {
   status = "okay";
   extcon = <&vpd0>;

   phys = <&tcphy0_dp>;
};
```

ハードウェア設計が 2 レーン構成の場合、仮想 EXTCON ドライバー構成を次のように変更します。

```text
/ {
   vpd0: virtual-pd0 {

      compatible = "linux,extcon-pd-virtual";
      dp-det-gpios = <&gpio4 RK_PD1 GPIO_ACTIVE_HIGH>;
      /* 0: normal, 1: flip*/
      vpd,init-flip = <0>;
      /* 0: dfp, 1: ufp, 2: dp 3: dp/ufp */
      vpd,init-mode = <3>;
   };
};
```

### 2.3 DP ブートロゴ {#23-dp-boot-logo}

RK3399は起動時にUボットロゴをサポートしていません。

## 3. . 一般的なDEBUGメソッド {#3-common-debug-methods}

### 3.1 コネクタの状態を確認する {#31-checking-connector-status}

/sys/class/drm ディレクトリでは、ドライバーによって登録されたさまざまなカードを確認できます。次のリストでは、card0-DP-1 と Card0-DP-2 は DP ディスプレイ デバイスです。

```text
console:/ # ls /sys/class/drm
card0 card0-DP-1 card0-HDMI-A-1 card0-eDP-1 renderD128 version
```

Card0-DP-1 ディレクトリでは、次のコンテンツが利用可能です。

```text
console:/ # ls /sys/class/drm/card0-DP-1/
device dpms edid enabled modes power status subsystem uevent
```

有効ステータスを確認します。

```text
console:/ # cat /sys/class/drm/card0-DP-1/enabled
enabled
```

接続ステータスを確認します。

```text
console:/ # cat /sys/class/drm/card0-DP-1/status
connected
```

デバイスでサポートされている解像度のリスト:

```text
console:/ # cat /sys/class/drm/card0-DP-1/modes
2560x1440

2048x1280
2048x1152
1920x1200
2048x1080
1920x1080
1920x1080
1920x1080
1920x1080
1920x1080
1920x1080
1600x1200
1680x1050
1280x1024

1280x1024
1280x800
1152x864
1280x720
1280x720
1280x720
1024x768
1024x768
800x600
800x600
720x576
720x576

720x480
720x480
720x480
720x480
640x480
640x480
640x480
640x480
720x400
```

デバイスの EDID。次のコマンドを使用して保存できます。

```text
console:/ # cat /sys/class/drm/card0-DP-1/edid > /data/edid.bin
```

### 3.2 DP の強制有効化/無効化 {#32-force-enablingdisabling-dp}

```text
# Force disable DP
console:/ # echo off > /sys/class/drm/card0-DP-1/status
# Force enable DP

console:/ # echo on > /sys/class/drm/card0-DP-1/status
# Restore hotplug detection
console:/ # echo detect > /sys/class/drm/card0-DP-1/status
```

### 3.3 DPCD 読み取り/書き込み {#33-dpcd-readwrite}

DPCD は AUX_CH で読み書きします。読み取り/書き込みノードの実装は、以下にあります。

```text
/drivers/gpu/drm/drm_dp_aux_dev.c
```

この機能を使用する前に、関連するコンパイル オプションが設定されていることを確認してください。

```text
CONFIG_DRM_DP_AUX_CHARDEV=y
```

DPCD の読み取りは次のようになります。

```text
#if is followed by the aux node. When two DP interfaces are registered, there will be
/dev/drm_dp_aux0 and /dev/drm_dp_aux1.
#skip value is the starting address of the DPCD register.

#count value is the number of DPCD registers to be read.
dd if=/dev/drm_dp_aux0 bs=1 skip=$((0x00200)) count=2 status=none | od -tx1
#The following is the content of two DPCD registers starting at address 0x00200.
console:/ # dd if=/dev/drm_dp_aux1 bs=1 skip=$((0x00200)) count=2 status=none | od -tx1
0000000 01 00
0000002
```

DPCD レジスタへの書き込み:

```text
#echo is followed by the value to be written. The following example writes two hexadecimal
values, 0x0a and 0x80.

#of is followed by the aux node. When two DP interfaces are registered, there will be
/dev/drm_dp_aux0 and /dev/drm_dp_aux1.
#seek is the starting address of the DPCD register.
#count value is the number of DPCD registers to be written.
#The following command writes the values 0x0a and 0x80 to the two DPCD registers starting at
address 0x100.
echo -e -n "\x0a\x80" | dd of=/dev/drm_dp_aux0 bs=1 seek=$((0x100)) count=2 status=none
```

### 3.4 Type-C インターフェイスのデバッグ {#34-type-c-interface-debugging}

注: このセクションは、Linux カーネル 5.10 以降のバージョンにのみ適用されます。

Type-C インターフェイスの HPD 検出部分は PD チップによって完了され、この部分のソフトウェア フローは主に TCPM フレームワークによって完了されます。 TCPM 検出ログは次の方法で取得できます。

```text
rk3588_s:/ # ls -l /sys/kernel/debug/usb/
total 0
-r--r--r-- 1 root root 0 1970-01-01 00:00 devices

drwxr-xr-x 18 root root 0 1970-01-01 00:00 fc000000.usb
drwxr-xr-x 2 root root 0 1970-01-01 00:00 fc400000.usb
-r--r--r-- 1 root root 0 1970-01-01 00:00 fusb302-2-0022
drwxr-xr-x 4 root root 0 1970-01-01 00:00 ohci
-r--r--r-- 1 root root 0 1970-01-01 00:00 tcpm-2-0022
drwxr-xr-x 2 root root 0 2021-01-01 12:00 usbmon
drwxr-xr-x 2 root root 0 1970-01-01 00:00 uvcvideo
drwxr-xr-x 3 root root 0 1970-01-01 00:00 xhci
```

/sys/kernel/debug/usb/ ディレクトリには、fusb302-2-0022 および tcpm-2-0022 があります。 fusb302-2-0022 ノードは PD チップ用で、tcpm-2-0022 は TCPM フレームワーク ノード用です。 TCPM フレームワークのログを取得するコマンドは次のとおりです。

```text
cat /sys/kernel/debug/usb/tcpm-2-0022
```

注: tcpm-2-0022 では、中央の 2 は対応する i2c バス、最後の 0022 は PD チップの i2c アドレスです。

PDチップのログを取得するコマンドは以下のとおりです。

```text
cat /sys/kernel/debug/usb/fusb302-2-0022
```

注: fusb302-2-0022 では、中央の 2 が対応する i2c バス、最後の 0022 が PD チップの i2c アドレスです。上記のノードは fusb302 チップに対応しており、チップごとにノード名は異なります。

ログに加えて、他の情報も Type-C ノードで取得できます。 Type-C ノードへのパスは次のとおりです。

```text
console:/ # ls /sys/class/typec
port0 port0-partner
```

port0 は SoC 側の Type-C インターフェイスを表し、port0-partner は Type-C インターフェイス経由で接続した後の接続デバイスのノード ディレクトリを表します。

Type-C 接続の方向に関する情報:

```text
cat /sys/class/typec/port0/orientation
reverse
```

port0-partner の下には複数のディレクトリが存在する場合があります。 DP Alt モードに対応するディレクトリの場合、displayport サブディレクトリがあり、svid の値は 0xff01 になります。

```text
ls -l /sys/class/typec/port0-partner/port0-partner.0/
total 0
-r--r--r-- 1 root root 4096 2022-04-14 14:50 active

-r--r--r-- 1 root root 4096 2022-04-14 14:50 description
drwxr-xr-x 2 root root 0 2022-04-14 14:50 displayport
lrwxrwxrwx 1 root root 0 2022-04-14 14:50 driver ->
../../../../../../../../../bus/typec/drivers/typec_displayport
-r--r--r-- 1 root root 4096 2022-04-14 14:50 mode
drwxr-xr-x 2 root root 0 2022-04-14 14:50 mode1
lrwxrwxrwx 1 root root 0 2022-04-14 14:50 port -> ../../port0.0
drwxr-xr-x 2 root root 0 2022-04-14 14:50 power
lrwxrwxrwx 1 root root 0 2022-04-14 14:50 subsystem ->
../../../../../../../../../bus/typec
-r--r--r-- 1 root root 4096 2022-04-14 14:50 svid
-rw-r--r-- 1 root root 4096 2022-04-14 14:50 uevent
-r--r--r-- 1 root root 4096 2022-04-14 14:50 vdo
```

```text
cat /sys/class/typec/port0-partner/port0-partner.0/svid
ff01
```

現在のピン割り当て情報を取得します。

```text
cat /sys/class/typec/port0-partner/port0-partner.0/displayport/pin_assignment
C [D]

#The connected device supports C assignment and D assignment. The current configuration is D
assignment.
```

注: 上記は、TCPM フレームワークに基づく PD チップの情報取得について説明しています。組み合わせて使用​​するPDチップがTCPMフレームワークに準拠していない場合は、PDチップベンダーに関連情報を確認してください。

### 3.5 VOPステータスの確認 {#35-checking-vop-status}

VOP ステータスを確認するコマンドは次のとおりです。

```text
console:/ # cat /sys/kernel/debug/dri/0/summary
```

DPディスプレイをRK3399に接続すると、次のようになります。

```text
console:/ # cat /sys/kernel/debug/dri/0/summary
VOP [ff8f0000.vop]: ACTIVE
   Connector: DP-1

      bus_format[0]: Unknown
      overlay_mode[0] output_mode[0] color_space[0]
   Display mode: 2560x1440p60
      clk[241500] real_clk[241500] type[40] flag[9]
      H: 2560 2608 2640 2720
      V: 1440 1443 1448 1481

   win0-0: DISABLED
   win2-0: ACTIVE
      format: AB24 little-endian (0x34324241) SDR[0] color_space[0]
      csc: y2r[0] r2r[0] r2y[0] csc mode[0]
      zpos: 0
      src: pos[0x0] rect[2560x1440]
      dst: pos[0x0] rect[2560x1440]
      buf[0]: addr: 0x00000000f9228000 pitch: 10240 offset: 0
   win2-1: DISABLED
   win2-2: DISABLED
   win2-3: DISABLED
   post: sdr2hdr[0] hdr2sdr[0]

   pre : sdr2hdr[0]
   post CSC: r2y[0] y2r[0] CSC mode[1]
VOP [ff900000.vop]: DISABLED
```

VOP [ff8f0000.vop]: ACTIVE。ff8f0000.vop は VOPL で、ACTIVE は現在の VOP が有効であることを示します。

VOP [ff900000.vop]: DISABLED、ff900000.vop は VOPB で、DISABLED は現在の VOP が無効であることを示します。

コネクタ: DP-1 はインターフェース情報です。

表示モード: 2560x1440p60 は現在の出力解像度情報です。

winx-x: DISABLED/ACTIVE はレイヤー情報を表します。

### 3.6 DRM ログレベルの調整 {#36-adjusting-drm-log-level}

DRM には次の印刷レベル定義があります。必要に応じて、対応するログの出力を動的に有効にすることができます。

```text
enum drm_debug_category {
      DRM_UT_CORE      = 0x01,
      DRM_UT_DRIVER    = 0x02,

      DRM_UT_KMS       = 0x04,
      DRM_UT_PRIME     = 0x08,
      DRM_UT_ATOMIC    = 0x10,
      DRM_UT_VBL       = 0x20,
      DRM_UT_STATE     = 0x40,
      DRM_UT_LEASE     = 0x80,
      DRM_UT_DP        = 0x100,

      DRM_UT_DRMRES    = 0x200,
};
```

DP インターフェイス、特にコミット異常のトラブルシューティングを行う場合、最も一般的なアプローチは、次のように ATOMIC を有効にすることです。

```text
echo 0x10 > /sys/module/drm/parameters/debug
```

DPCD 読み取り/書き込みログを印刷する必要がある場合は、次のコマンドを入力します。

```text
echo 0x100 > /sys/module/drm/parameters/debug
```

## 4. . PHY信号調整 {#4-phy-signal-adjustment}

UPHY0とUPHY1のベースアドレスは以下の通りです。

```text
UPHY0 BASE: 0xff7c0000
UPHY1 BASE: 0xff800000
```

### 4.1 電圧振幅レジスタ {#41-voltage-amplitude-register}

電圧振幅レジスタはTX_TXCC_MGNFS_MULT_000です。 各レーンのレジスタオフセットは、

```text
lane0: 0x10140[7:0]
lane1: 0x10940[7:0]

lane2: 0x11140[7:0]
lane3: 0x11040[7:0]
```

レジスタの調整範囲は 0x00 ～ 0x36 です。レジスタ値が大きいほど、振幅は小さくなります。レジスタ値が小さいほど、振幅は大きくなります。

UPHY0 Lane0を例にとって、最大振幅を設定します。

```text
io -4 0xff7d0140 0x00
```

最小値を設定するには:

```text
io -4 0xff7d0140 0x36
```

### 4.2 プリエンファシスレジスタ {#42-pre-emphasis-register}

事前登録はTX_TXCC_CPOST_MULT_00です。各レーンのレジスタオフセットは以下の通りです。

```text
lane0: 0x10130[7:0]
lane1: 0x10930[7:0]
lane2: 0x11130[7:0]

lane3: 0x11930[7:0]
```

レジスタの調整範囲は 0x00 ～ 0xff です。レジスタ値が大きいほど、プリエンファシスも大きくなります。レジスタ値が小さいほど、プリエンファシスは大きくなります。

UPHY0 Lane0を例にとって、最大プリエンファシスの設定を行います。

```text
io -4 0xff7d0140 0xff
```

最小プリエンファシスを設定するには:

```text
io -4 0xff7d0140 0x00
```

### 4.3 ブーストレジスタ {#43-boost-register}

ブーストレジスタはTX_DIAG_TX_DRVです。各レーンのレジスタオフセットは以下の通りです。

```text
lane0: 0x10784[10:8]
lane1: 0x10f84[10:8]
lane2: 0x11784[10:8]

lane3: 0x11f84[10:8]
where bit[10] is the enable bit, and bit[9:8] is the configuration value.
```

ブースト機能を有効にする場合、レジスタ値が大きいほどブースト振幅も大きくなります。レジスタ値が小さいほど、ブースト振幅は小さくなります。

たとえば、UPHY0 Lane0 を呼び出して、後押し機能を無効にします。

```text
io -4 0xff7d0784 0x000
```

たとえば、UPHY0 Lane0 を呼び出すと、コンフィギュラブルな値は次のようになります。

```text
io -4 0xff7d0784 0x400
io -4 0xff7d0784 0x500

io -4 0xff7d0784 0x600
io -4 0xff7d0784 0x700
```

### 4.4 スケールレジスタ {#44-scale-register}

スケールレジスタはTX_TXCC_CAL_SCLR_MULTです。各レーンのレジスタオフセットは以下の通りです。

```text
lane0: 0x1011c[8:0]
lane1: 0x1091c[8:0]
lane2: 0x1111c[8:0]

lane3: 0x1191c[8:0]
where bit[8] is the direction bit, and bit[7:0] is the configuration value.
```

bit[8]=1 の場合、レジスタ値が大きいほど、電圧振幅に対する強化効果が大きくなります。設定範囲は 0x100 ～ 0x13c です。

UPHY0 Lane0を例にとって、最大機能強化を構成します。

```text
io -4 0xff7d011c 0x13c
```

最小限の拡張機能を構成するには、次の手順を実行します。

```text
io -4 0xff7d011c 0x100
```

ビット[8]=0の場合、レジスタ値が大きいほど、電圧振幅に対する減衰効果が大きくなります。設定範囲は 0x00 ～ 0x3c です。

UPHY0 Lane0を例にとって、最大減衰量を設定します。

```text
io -4 0xff7d011c 0x3c
```

最小減衰を設定するには:

```text
io -4 0xff7d011c 0x00
```

### 4.5 デバッグ方法 {#45-debugging-method}

デフォルト設定が要件を満たさない場合は、電圧振幅レジスタとプリエンファシス レジスタの調整を優先してください。

電圧振幅レジスタを調整しても電圧振幅要件を満たさない場合は、スケール レジスタを調整します。

プリエンファシス レジスタを調整してもプリエンファシス要件を満たさない場合は、ブースト レジスタを調整します。

注:RK3399は自動信号のテストを支えます。テスト条件があれば、関連するパッチサポートについてはFAEにお問い合わせください。

### 4.6 コード構成 {#46-code-configuration}

デフォルトのレジスタ構成は drivers/phy/rockchip/phy-rockchip-typec.c です。

電圧振幅レジスタとプリエンファシス レジスタは次のとおりです。

```text
static const struct phy_config tcphy_default_config[3][4] = {
      {{ .swing = 0x2a, .pe = 0x00 },
      { .swing = 0x1f, .pe = 0x15 },

      { .swing = 0x14, .pe = 0x22 },
      { .swing = 0x02, .pe = 0x2b } },

      {{ .swing = 0x21, .pe = 0x00 },
      { .swing = 0x12, .pe = 0x15 },
      { .swing = 0x02, .pe = 0x22 },
      { .swing = 0, .pe = 0 } },

      {{ .swing = 0x15, .pe = 0x00 },
      { .swing = 0x00, .pe = 0x15 },
      { .swing = 0, .pe = 0 },
      { .swing = 0, .pe = 0 } },

};
```

配列の行はスイングレベルに対応し、列は前方レベルに対応する。例えばスイングレベル=0と前方レベル=1の場合、対応するデータ要素はtcphy_default_config[0][1]です。

ブーストレジスタとスケールレジスタのデフォルト設定は、次の通り、rockchip_dp_phy_set_voltages関数にあります。

```text
if (dp->voltage[lane] == 2 && dp->pre[lane] == 0 && dp->link_rate != 540000) {
   writel(0x700, tcphy->base + TX_DIAG_TX_DRV(lane));
   writel(0x13c, tcphy->base + TX_TXCC_CAL_SCLR_MULT(lane));

} else {
   writel(0x128, tcphy->base + TX_TXCC_CAL_SCLR_MULT(lane));
   writel(0x0400, tcphy->base + TX_DIAG_TX_DRV(lane));
 }
```

注:RBR、HBR、HBR2 レートでは、スイングレベル = 2 およびプリエンファシスレベル = 0 未満の場合、ブーストレジスタとスケールレジスタのデフォルト設定に違いがあります。

## 5. .. よくある質問 {#5-faq}

### 5.1 I2C-over-AUX のサポート {#51-i2c-over-aux-support}

I2C-over-AUX は EDID の読み取りのみをサポートし、MCCS やその他の機能はサポートしません。

{% endraw %}
