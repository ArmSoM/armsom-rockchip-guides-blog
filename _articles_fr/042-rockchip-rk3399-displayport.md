---
title: 'Guide du développeur de RK3399 DisplayPort : Déboguage de TCPM, EXTCON, HPD et PHY'
description: Compléter les capacités RK3399 DP, la configuration de périphérique-tree, le patch HPD, les commandes de débogage et les exemples de registre PHY.
translation_key: 042-rockchip-rk3399-displayport
slug: 042-rockchip-rk3399-displayport
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- RK3399
- DisplayPort
- TCPM
- EXTCON
- PHY
keywords: ArmSoM Rockchip RK3399 DisplayPort DP Type-C PHY
excerpt: Compléter les capacités RK3399 DP, la configuration de périphérique-tree, le patch HPD, les commandes de débogage et les exemples de registre PHY.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide du développeur de RK3399 DisplayPort : Déboguage de TCPM, EXTCON, HPD et PHY

Il s'agit d'une référence de plateforme Rockchip RK3399 pour le noyau Linux 4.4 décrit par la source et les BSP ultérieurs. Les configurations TCPM et EXTCON s'appliquent uniquement aux gammes de noyaux indiquées dans chaque section. Elle n'établit pas de support sur chaque carte ArmSoM : vérifier le câblage SoC, DP/Type-C réel, contrôleur PD, firmware, arborescence des périphériques et patchs BSP. Aucune validation matérielle ArmSoM n'a été effectuée ; les journaux, valeurs et capacités de test sont des exemples de source ou des énoncés sources.

Source : Rockchip RK3399 Developer Guide DisplayPort, V1.0.0 dans les deux langues, avec des dates de couverture différentes. Des incohérences de source sont conservées; les exemples de registre ne sont pas validés par des commandes spécifiques à la carte. [Notes de rédaction](/docs/rockchip-rk3399-displayport/EDITORIAL-NOTES.md). [Document ArmSoM](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. Introduction à la plate-forme DP RK3399 {#1-introduction-to-rk3399-platform-dp}

### 1.1 Aperçu fonctionnel {#11-functional-overview}

Les paramètres fonctionnels de l'interface RK3399 DP sont les suivants:

| Fonction | RK3399 |
| --- | --- |
| Version | 1.2 |
| SST | Assistance |
| MST | Non pris en charge |
| DSC | Non pris en charge |
| Résolution maximale | 4K à 60 Hz |
| Voies principales | 1/2/4 voies |
| Tarif du lien principal | 5,4/2,7/1.62 Gbps/voie |
| AUX_CH | 1 M |
| Format couleur | RGB/YUV444/YUV422 |
| Profondeur de couleur | 8/10 bits |
| Prise en charge de type C | Assistance |
| I2S | Assistance |
| SPDIF | Assistance |

### 1.2 Relation de connexion entre DP, VOP et PHY {#12-connection-relationship-between-dp-vop-and-phy}

La relation de connexion entre DP, VOP et PHY est la suivante :

![Chiffre technique de la source (EN, 6)](/docs/rockchip-rk3399-displayport/assets/en-p6-1.webp)

Le RK3399 possède 2 VOP : VOPB et VOPL. DP peut choisir l'un de ces VOP comme source d'entrée. Lorsque VOPB est sélectionné comme source d'entrée pour DP, la résolution maximale supportée est 4096x2160@60Hz. Lorsque VOPL est sélectionné comme source d'entrée, la résolution maximale supportée est 2650x1600@60Hz. La sortie de DP a 2 options : UPHY0 et UPHY1. Cependant, un seul d'entre eux peut être utilisé à la fois; ils ne peuvent pas être utilisés simultanément.

### 1.3 Chemin du code {#13-code-path}

Code du pilote du noyau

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

Configuration DTS de référence

```text
arch/arm64/boot/dts/rockchip/rk3399-evb-ind.dtsi
```

### 1.4 Chargement du pilote {#14-driver-loading}

Le RK3399 DP possède un micro-contrôleur interne. Avant que DP ne commence à fonctionner, il charge d'abord le firmware, qui est stocké à:

```text
/lib/firmware/rockchip/dptx.bin
```

Vous pouvez déterminer si le pilote a été chargé avec succès via le journal suivant :

```text
[  3.796582][ T9] rockchip-drm display-subsystem: bound fec00000.dp (ops
cdn_dp_component_ops)
```

## 2. Configuration fonctionnelle {#2-functional-configuration}

DP et USB3.0 partagent le PHY (Type-C PHY). Il y a 2 modes de configuration selon l'interface : l'un est le mode Alt DP (Type-C), et l'autre est le mode Legacy (port standard DP).

Pour ces 2 méthodes, les différences de flux logiciels sont minimes. Pour l'interface Type-C, le pilote de puce PD basé sur l'architecture TCPM informera le pilote PHY et le pilote du contrôleur DP des informations HPD via des fonctions de rappel. Pour le port standard DP, un pilote PD virtuel informera le pilote PHY et le contrôleur DP des informations HPD détectées sur la broche HPD.

Les mappages de voies et de broches sur le PHY de type C sont les suivants :

| Voies PHY/broches de module | Broches de prise de type C |
| --- | --- |
| Voie0 (tx_p/m_ln_0) | TX1+/TX1- (pins A2/A3) |
| Voie1 (tx_rx_p/m_ln_1) | RX1+/RX1- (pins B11/B10) |
| Voie2 (tx_rx_p/m_ln_2) | RX2+/RX2- (pins A11/A10) |
| Voie3 (tx_p/m_ln_3) | TX2+/TX2- (pins B2/B3) |

Le mappage des voies USB et DP sur le PHY Type-C prend en charge les mappages C, D, E, etc. répertoriés dans le mode DP Alt (Normal) :

| Voies PHY | C | D | E |
| --- | --- | --- | --- |
| 0 | ML2 | SSTX | ML2 |
| 1 | ML3 | SSRX | ML3 |
| 2 | ML0 | ML0 | ML0 |
| 3 | ML1 | ML1 | ML1 |

Le flip mappage est le suivant :

| Voies PHY | C | D | E |
| --- | --- | --- | --- |
| 0 | ML0 | ML0 | ML0 |
| 1 | ML1 | ML1 | ML1 |
| 2 | ML2 | SSTX | ML2 |
| 3 | ML3 | SSRX | ML3 |

De plus, la polarité des côtés normal et inversé de type C est contrôlée par le PHY lui-même.

### 2.1 Mode DP Alt (Type-C) {#21-dp-alt-mode-type-c}

En prenant l'utilisation de UPHY0 comme exemple, la configuration pour activer l'interface DP est la suivante:

```text
&cdn_dp {
   status = "okay";
   phys = <&tcphy0_dp>;

};
```

Spécifiez le VOP utilisé par DP, par exemple, en spécifiant VOPB comme suit :

```text
&dp_in_vopb {
   status = "okay";
};


&dp_in_vopl {
   status = "disabled";
};
```

Activer PHY :

```text
&tcphy0 {
   status = "okay";
};
```

Dans le noyau Linux 5.10 et les versions ultérieures du noyau, le pilote de la puce PD utilise l'architecture TCPM et enregistre les fonctions de rappel pour notifier les informations HPD. Dans le noyau Linux 4.19 et les versions antérieures du noyau, la puce PD utilise le mécanisme EXTCON pour notifier les informations HPD. Il existe des différences dans les configurations liées aux puces DTS et PD selon ces deux mécanismes différents.

#### 2.1.1 Configuration de l'architecture TCPM {#211-tcpm-architecture-configuration}

En prenant l'utilisation de UPHY0 uniquement comme exemple, le PHY de type C doit être activé et configuré comme suit:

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

Dans la configuration ci-dessus :

svid : Pour DP, il s'agit d'une valeur fixe de 0xff01.

tcphy_dp_altmode_switch: Utilisé pour correspondre au nœud de puce PD.

L'interface Type-C doit configurer la voie et l'état HPD par la détection de type-C CC et la négociation PD. Il est donc nécessaire de configurer la puce PD :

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

displayport est configuré comme nœud DP.

Dans le nœud altmode@0, svid est configuré de manière fixe comme 0xff01 et vdo est configuré de manière fixe comme 0xffffffff.

dp_mode_sw est utilisé pour correspondre au nœud PHY Type-C.

Remarque : les puces PD actuellement prises en charge sont fusb302 et hub311. Le pilote de fusb302 se trouve à /drivers/usb/typec/tcpm/fusb302.c et le pilote de hub311 se trouve à /drivers/usb/typec/tcpm/tcpci_husb311.c.

#### 2.1.2 Configuration du mécanisme EXTCON {#212-extcon-mechanism-configuration}

En prenant l'utilisation de UPHY0 uniquement comme exemple, le PHY de type C doit être activé et configuré comme suit:

```text
&tcphy0 {
   extcon = <&fusb0>;
   status = "okay";

};
```

Configuration du contrôleur DP :

```text
&cdn_dp {
   status = "okay";
   extcon = <&fusb0>;

   phys = <&tcphy0_dp>;
};
```

Dans la configuration ci-dessus :

extcon est la référence au nœud de la puce PD.

### 2.2 Mode hérité (port standard DP) {#22-legacy-mode-dp-standard-port}

En prenant l'utilisation de UPHY0 uniquement comme exemple, la configuration pour activer l'interface DP est la même que pour l'interface Type-C. La configuration pour activer l'interface DP est la suivante:

```text
&cdn_dp {
   status = "okay";
   phys = <&tcphy0_dp>;

};
```

Spécifiez le VOP utilisé par DP, par exemple, en spécifiant VOPB comme suit :

```text
&dp_in_vopb {
   status = "okay";
};


&dp_in_vopl {
   status = "disabled";
};
```

Activer PHY :

```text
&tcphy0 {
   status = "okay";
};
```

Lors de l'utilisation de l'interface standard, dans le noyau Linux 5.10 et les versions ultérieures du noyau, les interruptions GPIO sont utilisées pour obtenir des informations HPD. Dans le noyau Linux 4.19 et les versions antérieures du noyau, le mécanisme EXTCON est utilisé pour notifier les informations HPD, et un correctif spécifique est requis pour notifier les informations sur la broche HPD via des fonctions de rappel ou le mécanisme EXTCON.

#### 2.2.1 Cartographie des voies DP {#221-dp-lane-mapping}

Sur l'interface PHY de type C, la relation entre les voies PHY et les broches de type C est la suivante :

| Voies PHY/broches de module | Broches de prise de type C |
| --- | --- |
| Voie0 (tx_p/m_ln_0) | TX1+/TX1- (pins A2/A3) |
| Voie1 (tx_rx_p/m_ln_1) | RX1+/RX1- (pins B11/B10) |
| Voie2 (tx_rx_p/m_ln_2) | RX2+/RX2- (pins A11/A10) |
| Voie3 (tx_p/m_ln_3) | TX2+/TX2- (pins B2/B3) |

Les voies PHY ne prennent en charge que deux méthodes de cartographie fixes, à savoir la cartographie à 4 voies et la cartographie à 2 voies.

La cartographie à 4 voies est la suivante :

| Voies PHY | Voie DP |
| --- | --- |
| Voie0 | ML2 |
| Voie1 | ML3 |
| Voie2 | ML0 |
| Voie3 | ML1 |

La cartographie à 2 voies est la suivante :

| Voies PHY | Voie DP |
| --- | --- |
| Voie2 | ML0 |
| Voie3 | ML1 |

#### 2.2.2 Correctif de notification HPD {#222-hpd-notification-patch}

Dans le noyau Linux 4.19 et les versions antérieures du noyau, le mécanisme EXTCON est utilisé pour notifier les informations HPD et le correctif suivant doit être appliqué :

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

En plus du correctif ci-dessus, l'option de compilation suivante doit être activée :

```text
CONFIG_EXTCON_PD_VIRTUAL=y
```

#### 2.2.3 Configuration DTS {#223-dts-configuration}

En prenant comme exemple l'utilisation de UPHY0 seulement, si la conception matérielle est la suivante, la cartographie des voies DP est présentée dans la figure suivante:

![Chiffre technique de la source (EN, 24)](/docs/rockchip-rk3399-displayport/assets/en-p24-1.webp)

![Chiffre technique de la source (EN, 25)](/docs/rockchip-rk3399-displayport/assets/en-p25-1.webp)

![Chiffre technique de la source (EN, 25)](/docs/rockchip-rk3399-displayport/assets/en-p25-2.webp)

2.2.3.1 Noyau 5.10 et versions ultérieures

La configuration du nœud cdn-dp est la suivante :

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

Configuration du nœud PHY :

```text
&tcphy0 {
   status = "okay";
   rockchip, dp-lane-mux = <2 3 0 1>;

}
```

Si la conception matérielle est une configuration à 2 voies, modifiez la configuration du nœud PHY comme suit :

```text
&tcphy0 {
   status = "okay";
   rockchip, dp-lane-mux = <2 3>;

}
```

2.2.3.2 Noyau 4.19 et versions antérieures

La configuration du pilote virtuel EXTCON est la suivante :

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

Dans la configuration ci-dessus :

dp-det-gpios : le GPIO HPD

vpd,init-flip : utilisé pour configurer si le Type-C est en mappage inversé. 0 correspond au mappage normal et 1 au mappage inversé.

vpd,init-mode : utilisé pour configurer le mode d'utilisation PHY actuel. 0 et 1 sont pour USB uniquement, 2 pour DP uniquement et 3 pour le partage USB/DP.

Configuration du nœud du contrôleur DP :

```text
&cdn_dp {
   status = "okay";
   extcon = <&vpd0>;

   phys = <&tcphy0_dp>;
};
```

Si la conception matérielle est une configuration à 2 voies, modifiez la configuration du pilote EXTCON virtuel comme suit :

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

### 2.3 Logo de démarrage DP {#23-dp-boot-logo}

Le RK3399 ne supporte pas le logo U-Boot au démarrage.

## 3. Méthodes communes de DEBUG {#3-common-debug-methods}

### 3.1 Vérification de l'état du connecteur {#31-checking-connector-status}

Dans le répertoire /sys/class/drm, vous pouvez voir les différentes cartes enregistrées par le pilote. Dans la liste suivante, les cartes 0-DP-1 et 0-DP-2 sont des dispositifs d'affichage DP :

```text
console:/ # ls /sys/class/drm
card0 card0-DP-1 card0-HDMI-A-1 card0-eDP-1 renderD128 version
```

Dans le répertoire card0-DP-1, le contenu suivant est disponible :

```text
console:/ # ls /sys/class/drm/card0-DP-1/
device dpms edid enabled modes power status subsystem uevent
```

Vérifiez l'état d'activation :

```text
console:/ # cat /sys/class/drm/card0-DP-1/enabled
enabled
```

Vérifiez l'état de la connexion :

```text
console:/ # cat /sys/class/drm/card0-DP-1/status
connected
```

Liste des résolutions prises en charge pour l'appareil :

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

EDID de l'appareil, qui peut être enregistré à l'aide de la commande suivante :

```text
console:/ # cat /sys/class/drm/card0-DP-1/edid > /data/edid.bin
```

### 3.2 Forcer l'activation/la désactivation de DP {#32-force-enablingdisabling-dp}

```text
# Force disable DP
console:/ # echo off > /sys/class/drm/card0-DP-1/status
# Force enable DP

console:/ # echo on > /sys/class/drm/card0-DP-1/status
# Restore hotplug detection
console:/ # echo detect > /sys/class/drm/card0-DP-1/status
```

### 3.3 Lecture/écriture DPCD {#33-dpcd-readwrite}

DPCD est lu et écrit par AUX_CH. La mise en œuvre du nœud lecture/écriture se trouve à l'adresse suivante:

```text
/drivers/gpu/drm/drm_dp_aux_dev.c
```

Avant d'utiliser cette fonctionnalité, assurez-vous que les options de compilation pertinentes ont été configurées :

```text
CONFIG_DRM_DP_AUX_CHARDEV=y
```

La lecture du DPCD est la suivante :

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

Écriture dans les registres DPCD :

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

### 3.4 Débogage de l'interface de type C {#34-type-c-interface-debugging}

Remarque : Cette section s'applique uniquement au noyau Linux 5.10 et aux versions ultérieures.

La partie de détection HPD de l'interface Type-C est complétée par la puce PD, et le flux logiciel de cette partie est principalement complété par le cadre de TCPM. Le journal de détection du TCPM peut être obtenu de la manière suivante :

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

Dans le répertoire /sys/kernel/debug/usb/, vous pouvez voir fusb302-2-0022 et tcpm-2-0022. Le noeud fusb302-2-0022 est pour la puce PD, et tcpm-2-0022 est pour le nœud de cadre TCCM. La commande pour obtenir le journal de cadres de la TCPM est la suivante :

```text
cat /sys/kernel/debug/usb/tcpm-2-0022
```

Remarque : dans tcpm-2-0022, le 2 du milieu est le bus i2c correspondant et le dernier 0022 est l'adresse i2c de la puce PD.

La commande pour obtenir le journal de la puce PD est la suivante :

```text
cat /sys/kernel/debug/usb/fusb302-2-0022
```

Remarque : dans fusb302-2-0022, le 2 du milieu est le bus i2c correspondant, et le dernier 0022 est l'adresse i2c de la puce PD. Le nœud ci-dessus correspond à la puce fusb302, et le nom du nœud pour différentes puces varie.

En plus du journal, d'autres informations peuvent être obtenues sous le noeud de type C. Le chemin menant au nœud de type C est le suivant:

```text
console:/ # ls /sys/class/typec
port0 port0-partner
```

port0 représente l'interface Type-C côté SoC et port0-partner représente le répertoire de nœuds de l'appareil connecté après la connexion via l'interface Type-C.

Informations sur l'orientation de la connexion Type-C :

```text
cat /sys/class/typec/port0/orientation
reverse
```

Sous port0-partner, il peut y avoir plusieurs répertoires. Pour le répertoire correspondant au DP Alt Mode, il aura un sous-répertoire displayport, et la valeur de svid sera 0xff01.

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

Obtenez les informations actuelles sur l'affectation des broches :

```text
cat /sys/class/typec/port0-partner/port0-partner.0/displayport/pin_assignment
C [D]

#The connected device supports C assignment and D assignment. The current configuration is D
assignment.
```

Remarque : ce qui précède décrit l'acquisition d'informations de la puce PD basée sur le cadre TCPM. Si la puce PD utilisée en combinaison n'est pas basée sur le framework TCPM, veuillez confirmer les informations pertinentes auprès du fournisseur de puce PD.

### 3.5 Vérification de l'état de la VOP {#35-checking-vop-status}

La commande pour vérifier l'état du VOP est la suivante :

```text
console:/ # cat /sys/kernel/debug/dri/0/summary
```

Lors de la connexion d'un écran DP au RK3399, le résultat du chat est le suivant:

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

VOP [ff8f0000.vop] : ACTIF, où ff8f0000.vop est VOPL et ACTIVE indique que le VOP actuel est activé.

VOP [ff900000.vop] : DÉSACTIVÉ, où ff900000.vop est VOPB, et DÉSACTIVÉ indique que le VOP actuel est désactivé.

Connecteur : DP-1 correspond aux informations d'interface.

Mode d'affichage : 2560x1440p60 correspond aux informations de résolution de sortie actuelle.

winx-x : DISABLED/ACTIVE représente les informations de couche.

### 3.6 Ajustement du niveau de journalisation DRM {#36-adjusting-drm-log-level}

Le DRM comprend les définitions suivantes du niveau d'impression. Vous pouvez activer dynamiquement l'impression correspondante de journal au besoin :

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

Lors du dépannage de l'interface DP, en particulier pour les anomalies de validation, l'approche la plus courante consiste à activer ATOMIC, comme suit :

```text
echo 0x10 > /sys/module/drm/parameters/debug
```

Si vous devez imprimer le journal de lecture/écriture DPCD, entrez la commande suivante :

```text
echo 0x100 > /sys/module/drm/parameters/debug
```

## 4. Réglage du signal PHY {#4-phy-signal-adjustment}

Les adresses de base de UPHY0 et UPHY1 sont les suivantes:

```text
UPHY0 BASE: 0xff7c0000
UPHY1 BASE: 0xff800000
```

### 4.1 Registre d'amplitude de tension {#41-voltage-amplitude-register}

Le registre d'amplitude de tension est TX_TXCC_MGNFS_MULT_000. Les compensations de registre pour chaque voie sont les suivantes:

```text
lane0: 0x10140[7:0]
lane1: 0x10940[7:0]

lane2: 0x11140[7:0]
lane3: 0x11040[7:0]
```

La plage de réglage du registre est de 0x00 à 0x36. Plus la valeur du registre est grande, plus l'amplitude est petite ; plus la valeur du registre est petite, plus l'amplitude est grande.

Prendre UPHY0 Lane0 comme exemple, pour configurer l'amplitude maximale:

```text
io -4 0xff7d0140 0x00
```

Pour configurer la valeur minimale :

```text
io -4 0xff7d0140 0x36
```

### 4.2 Registre de préaccentuation {#42-pre-emphasis-register}

Le registre de pré-accentuation est TX_TXCC_CPOST_MULT_00. Les compensations de registre pour chaque voie sont les suivantes:

```text
lane0: 0x10130[7:0]
lane1: 0x10930[7:0]
lane2: 0x11130[7:0]

lane3: 0x11930[7:0]
```

La plage de réglage du registre est de 0x00 à 0xff. Plus la valeur du registre est grande, plus la préaccentuation est importante ; plus la valeur du registre est petite, plus la préaccentuation est grande.

En prenant UPHY0 Lane0 comme exemple, pour configurer la pré-accentuation maximale:

```text
io -4 0xff7d0140 0xff
```

Pour configurer la préaccentuation minimale :

```text
io -4 0xff7d0140 0x00
```

### 4.3 Registre Boost {#43-boost-register}

Le registre de boost est TX_DIAG_TX_DRV. Les compensations de registre pour chaque voie sont les suivantes:

```text
lane0: 0x10784[10:8]
lane1: 0x10f84[10:8]
lane2: 0x11784[10:8]

lane3: 0x11f84[10:8]
where bit[10] is the enable bit, and bit[9:8] is the configuration value.
```

Lors de l'activation de la fonction boost, plus la valeur du registre est grande, plus l'amplitude du boost est grande ; plus la valeur du registre est petite, plus l'amplitude de boost est petite.

Prendre UPHY0 Lane0 comme exemple, pour désactiver la fonction de boost:

```text
io -4 0xff7d0784 0x000
```

En prenant UPHY0 Lane0 comme exemple, pour activer boost, les valeurs configurables sont les suivantes:

```text
io -4 0xff7d0784 0x400
io -4 0xff7d0784 0x500

io -4 0xff7d0784 0x600
io -4 0xff7d0784 0x700
```

### 4.4 Registre de balance {#44-scale-register}

Le registre d'échelle est TX_TXCC_CAL_SCLR_MULT. Les compensations de registre pour chaque voie sont les suivantes:

```text
lane0: 0x1011c[8:0]
lane1: 0x1091c[8:0]
lane2: 0x1111c[8:0]

lane3: 0x1191c[8:0]
where bit[8] is the direction bit, and bit[7:0] is the configuration value.
```

Lorsque bit[8] = 1, plus la valeur du registre est grande, plus l'effet d'amélioration sur l'amplitude de tension est important. La plage de configuration va de 0x100 à 0x13c.

Prendre UPHY0 Lane0 comme exemple, pour configurer l'amélioration maximale:

```text
io -4 0xff7d011c 0x13c
```

Pour configurer l'amélioration minimale :

```text
io -4 0xff7d011c 0x100
```

Lorsque bit[8] = 0, plus la valeur du registre est grande, plus l'effet d'atténuation sur l'amplitude de tension est important. La plage de configuration va de 0x00 à 0x3c.

En prenant UPHY0 Lane0 comme exemple, pour configurer l'atténuation maximale:

```text
io -4 0xff7d011c 0x3c
```

Pour configurer l'atténuation minimale :

```text
io -4 0xff7d011c 0x00
```

### 4.5 Méthode de débogage {#45-debugging-method}

Lorsque la configuration par défaut ne répond pas aux exigences, réglez en priorité le registre d'amplitude de tension et le registre de préaccentuation.

Lorsque le réglage du registre d'amplitude de tension ne répond pas aux exigences d'amplitude de tension, ajustez alors le registre d'échelle.

Lorsque le réglage du registre de préaccentuation ne répond pas aux exigences de préaccentuation, ajustez alors le registre d'accentuation.

Remarque : Le RK3399 supporte les tests automatisés de signaux. S'il y a une exigence de test, veuillez contacter FAE pour le support correctif pertinent.

### 4.6 Configuration des codes {#46-code-configuration}

La configuration du registre par défaut est en drivers/phy/rockchip/phy-rockchip-typec.c.

Le registre d'amplitude de tension et le registre de préaccentuation sont les suivants :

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

Les lignes du tableau correspondent aux niveaux de swing, et les colonnes correspondent aux niveaux de pré-accentuation. Par exemple, pour le niveau de swing = 0 et le niveau de pré-accentuation = 1, l'élément de données correspondant est tcphy_default_config[0][1].

La configuration par défaut du registre de boost et du registre d'échelle est dans la fonction rockchip_dp_phy_set_voltages, comme suit:

```text
if (dp->voltage[lane] == 2 && dp->pre[lane] == 0 && dp->link_rate != 540000) {
   writel(0x700, tcphy->base + TX_DIAG_TX_DRV(lane));
   writel(0x13c, tcphy->base + TX_TXCC_CAL_SCLR_MULT(lane));

} else {
   writel(0x128, tcphy->base + TX_TXCC_CAL_SCLR_MULT(lane));
   writel(0x0400, tcphy->base + TX_DIAG_TX_DRV(lane));
 }
```

Note : Pour les taux RBR, HBR et HBR2, sous le niveau swing = 2 et le niveau pré-accentuation = 0, il y a des différences dans la configuration par défaut du registre de boost et du registre d'échelle.

## 5. FAQ {#5-faq}

### 5.1 Prise en charge I2C sur AUX {#51-i2c-over-aux-support}

I2C-over-AUX prend uniquement en charge la lecture EDID et ne prend pas en charge MCCS ou d'autres fonctions.

{% endraw %}
