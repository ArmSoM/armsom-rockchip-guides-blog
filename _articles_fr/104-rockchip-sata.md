---
title: 'Guide de développement complet de la SATA Linux Rockchip : DTS, U-Boot, Limites de taux et FBS'
description: 'Guide complet de développement de la puce de roche Linux SATA: DTS, U-Boot, Rate Limits et FBS — RK-KF-YF-148 V2,4.0, RK3566/RK3568/RK3588/RK3576.'
translation_key: 104-rockchip-sata
slug: 104-rockchip-sata
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- SATA
- U-Boot
- FBS
- DTS
excerpt: 'Guide complet de développement de la puce de roche Linux SATA: DTS, U-Boot, Rate Limits et FBS — RK-KF-YF-148 V2,4.0, RK3566/RK3568/RK3588/RK3576.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide de développement complet de la SATA Linux Rockchip : DTS, U-Boot, Limites de taux et FBS

Cet article conserve le corps technique complet de la version chinoise/anglaise RK-KF-YF-148 V2,4.0 (pages chinoises 4–13; anglais 5–14). Portée de la source: RK356X/kernel 4.19; RK3588/RK3588S/RK356X/kernel 5.10; RK3576/kernel 6.1. Le corps fournit également la configuration du pilote du noyau 6.1 et des patchs U-Boot pour plusieurs plateformes. Le code suit les exemples chinois dans les quatre langues. Pour ArmSoM, vérifiez le routage réel de SATA, les PHYs partagés, la puissance, la puce d'extension PM, SDK/BSP, le noyau et la branche U-Boot. Il s'agit d'une référence de plateforme, sans performances ArmSoM, ni tests de sommeil ou de compatibilité patch. Aucune des sources n'a de chiffres techniques indépendants; tous les tableaux techniques sont modifiables.

> Les numéros de source retenus sont les suivants : `status = <okay>;`, le devis de clôture en caractères bouclés et le point 6 du paragraphe 2. Ces données ne sont pas validées, directement compilables. Le partage PHY et le routage alternatif des cartes dépendent du SoC/board spécifique ; -Utiliser -Utiliser -Utiliser ne signifie pas que tous les contrôleurs d'un système sont exclusifs. L'accès à la liaison de correspondance n'est pas vérifié. Aucun arrêt, sommeil, pilote ou exemple de registre n'a été exécuté.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerne Linux Rockchip](https://github.com/rockchip-linux/kernel)

## 1. Ressources pour puces {#1-chip-resources}

RK3566

| Ressources | Mode | Extension de la puce MP | PHY partagé | Remarques |
| --- | --- | --- | --- | --- |
| SATA1 | 6G/3G/1.5G | Prise en charge (5 disques) | USB-QSGMII |  |
| SATA2 | 6G/3G/1.5G | Prise en charge (5 disques) | PCIÉEQSGMII |  |

RK3568

| Ressources | Taux | Extension de la puce MP | PHY partagé | Remarques |
| --- | --- | --- | --- | --- |
| SATA0 | 6G/3G/1.5G | Prise en charge (5 disques) | USB |  |
| SATA1 | 6G/3G/1.5G | Prise en charge (5 disques) | USB-QSGMII |  |
| SATA2 | 6G/3G/1.5G | Prise en charge (5 disques) | PCIÉEQSGMII |  |

RK3588S

| Ressources | Mode | Extension de la puce MP | PHY partagé | Remarques |
| --- | --- | --- | --- | --- |
| SATA0 | 6G/3G/1.5G | Prise en charge (5 disques) | PCIE |  |
| SATA2 | 6G/3G/1.5G | Prise en charge (5 disques) | PCIÉ-USB |  |

RK3588

| Ressources | Taux | Extension de la puce MP | PHY partagé | Remarques |
| --- | --- | --- | --- | --- |
| SATA0 | 6G/3G/1.5G | Prise en charge (5 disques) | PCIE |  |
| SATA1 | 6G/3G/1.5G | Prise en charge (5 disques) | PCIE |  |
| SATA2 | 6G/3G/1.5G | Prise en charge (5 disques) | PCIÉ-USB |  |

RK3576

| Ressources | Taux | Extension de la puce MP | PHY partagé | Remarques |
| --- | --- | --- | --- | --- |
| SATA0 | 6G/3G/1.5G | Prise en charge (5 disques) | PCIE |  |
| SATA1 | 6G/3G/1.5G | Prise en charge (5 disques) | PCIÉ-USB |  |

## 2. Configuration DTS {#2-dts-configuration}

RK3566

| Ressources | Configuration de référence | Noeud du contrôleur | Noeud PHY |
| --- | --- | --- | --- |
| SATA1 | rk3568.dtsi | Sata1 | combphy1_usq |
| SATA2 | rk3568.dtsi | Sata2 | combphy2_psq |

RK3568

| Ressources | Configuration de référence | Noeud du contrôleur | Noeud PHY |
| --- | --- | --- | --- |
| SATA0 | rk3568.dtsi | Sata0 | combphy0_us |
| SATA1 | rk3568.dtsi | Sata1 | combphy1_usq |
| SATA2 | rk3568.dtsi | Sata2 | combphy2_psq |

RK3588

| Ressources | Configuration de référence | Noeud du contrôleur | Noeud PHY |
| --- | --- | --- | --- |
| SATA0 | rk3588s.dtsi | Sata0 | combphy0_ps |
| SATA1 | rk3588.dtsi | Sata1 | combphy1_ps |
| SATA2 | rk3588s.dtsi | Sata2 | combphy2_psu |

RK3588s

| Ressources | Configuration de référence | Noeud du contrôleur | Noeud PHY |
| --- | --- | --- | --- |
| SATA0 | rk3588s.dtsi | Sata0 | combphy0_ps |
| SATA2 | rk3588s.dtsi | Sata2 | combphy2_psu |

RK3576

| Ressources | Configuration de référence | Noeud du contrôleur | Noeud PHY |
| --- | --- | --- | --- |
| SATA0 | rk3576.dtsi | Sata0 | combphy0_ps |
| SATA1 | rk3576.dtsi | Sata1 | combphy1_psu |

1. `compatible = "rockchip,rk-ahci", "snps,dwc-ahci";` Configuration par défaut requise; pilote correspondant: `drivers/ata/ahci_platform.c`.

2. `phy-names = "sata-phy“;`

Requis et ne doit pas être modifié : le pilote AHCI utilise le nom « sata-phy , pour localiser le nœud combphy correspondant.

3. `status = <okay>;` Requis : activez le nœud de contrôle SATA et son noeud phy correspondant.

4. `assigned-clock-rates = <100000000>;` Requis : les fréquences d'horloges de référence disponibles sont 24000000, 25000000 et 100000000; 100000000 est recommandé.

5. `pinctrl-0 = <&sata_pm_reset>;`

```text
sata_pm_reset: sata-pm-reset {
    rockchip,pins = <4 RK_PD2 RK_FUNC_GPIO &pcfg_output_high>;
};

&combphy1_usq {
    pinctrl-names = "default";
    pinctrl-0 = <&sata_pm_reset>;
};
```

Optionnel : lorsqu'une puce PM externe élargit les ports SATA, il peut être nécessaire d'utiliser un GPIO pour réinitialiser la puce PM. Voir les paramètres en rk3568-nvr-demo-v10.dtsi.

6. `pinctrl-0 = <&sata2_pins>;`

```text
&sata0 {
    pinctrl-names = "default";
    pinctrl-0 = <&sata0_pins>;
};

&sata1 {
    pinctrl-names = "default";
    pinctrl-0 = <&sata1_pins>;
};

&sata2 {
    pinctrl-names = "default";
    pinctrl-0 = <&sata2_pins>;
};
```

Optionnel : ajouter la configuration pinctrl au nœud de commande sata correspondant pour activer la LED SATA ACT.

6. `dma-coherent;` Optionnel : RK3576 prend en charge la cohérence du cache, activée par défaut dans le SDK et configurable dans DTS. Ce paramètre ne doit pas être configuré sur d'autres plateformes. Le numéro d'article dupliqué est de la source.

## 3. configuration de menuconfig {#3-menuconfig-configuration}

Activez les options suivantes pour utiliser correctement les fonctions SATA.

Pour les amandes 4.19 et 5.10:

```text
CONFIG_ATA=y
CONFIG_SATA_AHCI=y
CONFIG_SATA_AHCI_PLATFORM=y
CONFIG_PHY_ROCKCHIP_NANENG_COMBO_PHY=y
```

Pour le noyau 6.1:

```text
CONFIG_ATA=y
CONFIG_SATA_AHCI=y
CONFIG_AHCI_DWC=y
CONFIG_PHY_ROCKCHIP_NANENG_COMBO_PHY=y
```

## 4. Soutien SATA en U-Boot {#4-sata-support-in-u-boot}

### 4.1 Changements au SRD {#41-dts-changes}

Activer le combphy et le contrôleur sata dans DTS, ainsi que les nœuds php_grf et pipe_phyx_grf référencés. Voici un exemple de configuration RK3588 SATA0.

```text
diff --git a/arch/arm/dts/rk3588-u-boot.dtsi b/arch/arm/dts/rk3588-u-boot.dtsi
index 3fe8054aac..29cb50e122 100644
--- a/arch/arm/dts/rk3588-u-boot.dtsi
+++ b/arch/arm/dts/rk3588-u-boot.dtsi
@@ -192,6 +192,16 @@
        status = "okay";
 };

+&sata0 {
+       u-boot,dm-pre-reloc;
+       status = "okay";
+};
+
+&combphy0_ps {
+       u-boot,dm-pre-reloc;
+       status = "okay";
+};
+
 /* Support SPL-PINCTRL:
  * 1. ioc
  * 2. pinctrl(sdmmc)
```

### 4.2 Compilation {#42-compilation}

RK356x utilise rk3568-sata.config. Commande de construction & #160;:

```text
./make.sh rk3568-sata
```

RK3588(s) utilise rk3588-sata.config. Commande de construction & #160;:

```text
./make.sh rk3588-sata
```

## 5. Foire aux questions {#5-frequently-asked-questions}

### 5.1 Le firmware PM peut-il être téléchargé par SATA? {#51-can-pm-firmware-be-downloaded-through-sata}

RK356X et RK3588 télécharger tous deux le firmware de support pour JMB575. Lien source patch: [JMB575 firmware download patch](https://redmine.rock-chips.com/documents/108) (disponibilité et accès non vérifié).

### 5.2 Comment les performances de SATA sont-elles testées? {#52-how-is-sata-performance-tested}

Voir RK-KF-YF-138, Rockchip_RK3568_Reference_SATA_Performance_CN.

### 5.3 Pourquoi le SDK par défaut ne détecte-t-il pas le périphérique SATA? {#53-why-does-the-default-sdk-not-detect-the-sata-device}

Cas logiciel 1: la mise à jour de uboot uniquement dans la première version SDK peut causer ce problème. Mettez à jour le pilote phy du noyau aussi bien.

```text
commit b3f78165e536d35b2337063093bb33a018ff518d
Author: Shawn Lin <shawn.lin@rock-chips.com>
Date:   Wed Dec 23 16:17:31 2020 +0800

    phy: rockchip: naneng-combphy: Reset phy if not being used

    Change-Id: Ia62481ebf5aa5684c359fd00a3933bb02e2caaff
    Signed-off-by: Shawn Lin <shawn.lin@rock-chips.com>
```

Cas logiciel 2: SATA et PCIE sont mutuellement exclusifs; désactiver PCIE dans DTS. Cas matériel: SATA et PCIE sont mutuellement exclusifs. Une mise en page prenant en charge les deux options peut affecter les signaux; supprimer la branche de trace de PCIE.

### 5.4 Comment SATA est-il limité à 1,5G ou 3G? {#54-how-is-sata-limited-to-15g-or-3g}

Le pilote PHY prend en charge 6G par défaut. Modifiez-le pour limiter le taux de PHY maximum. Les correctifs de référence pour différentes plateformes suivent. RK356X: limite à 1.5G.

```text
diff --git a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
index 08445c1890eb..3df0e0e05ab4 100644
--- a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
+++ b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
@@ -604,7 +604,7 @@ static const struct rockchip_combphy_grfcfg rk3568_combphy_grfcfgs = {
        .con2_for_sata          = { 0x0008, 15, 0, 0x00, 0x80c3 },
        .con3_for_sata          = { 0x000c, 15, 0, 0x00, 0x4407 },
        /* pipe-grf */
-       .pipe_con0_for_sata     = { 0x0000, 15, 0, 0x00, 0x2220 },
+       .pipe_con0_for_sata     = { 0x0000, 15, 0, 0x00, 0x0000 },
        .pipe_sgmii_mac_sel     = { 0x0040, 1, 1, 0x00, 0x01 },
        .pipe_xpcs_phy_ready    = { 0x0040, 2, 2, 0x00, 0x01 },
        .u3otg0_port_en         = { 0x0104, 15, 0, 0x0181, 0x1100 },
```

RK356X: limite à 3G.

```text
diff --git a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
index 08445c1890eb..3df0e0e05ab4 100644
--- a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
+++ b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
@@ -604,7 +604,7 @@ static const struct rockchip_combphy_grfcfg rk3568_combphy_grfcfgs = {
        .con2_for_sata          = { 0x0008, 15, 0, 0x00, 0x80c3 },
        .con3_for_sata          = { 0x000c, 15, 0, 0x00, 0x4407 },
        /* pipe-grf */
-       .pipe_con0_for_sata     = { 0x0000, 15, 0, 0x00, 0x2220 },
+       .pipe_con0_for_sata     = { 0x0000, 15, 0, 0x00, 0x1110 },
        .pipe_sgmii_mac_sel     = { 0x0040, 1, 1, 0x00, 0x01 },
        .pipe_xpcs_phy_ready    = { 0x0040, 2, 2, 0x00, 0x01 },
        .u3otg0_port_en         = { 0x0104, 15, 0, 0x0181, 0x1100 },
```

RK3588(S): limite à 1,5G.

```text
diff --git a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
index 6f7aa8ebc292..062116ad09e8 100644
--- a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
+++ b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
@@ -868,8 +868,8 @@ static const struct rockchip_combphy_grfcfg rk3588_combphy_grfcfgs = {
        .con2_for_sata          = { 0x0008, 15, 0, 0x00, 0x80c1 },
        .con3_for_sata          = { 0x000c, 15, 0, 0x00, 0x0407 },
        /* pipe-grf */

-       .pipe_con0_for_sata     = { 0x0000, 11, 5, 0x00, 0x22 },
-       .pipe_con1_for_sata     = { 0x0004, 2, 0, 0x00, 0x2 },

+       .pipe_con0_for_sata     = { 0x0000, 11, 5, 0x00, 0x00 },
+       .pipe_con1_for_sata     = { 0x0004, 2, 0, 0x00, 0x0 },
         };

 static const struct clk_bulk_data rk3588_clks[] = {
```

RK3588(S): limite à 3G.

```text
diff --git a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
index 6f7aa8ebc292..062116ad09e8 100644
--- a/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
+++ b/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c
@@ -868,8 +868,8 @@ static const struct rockchip_combphy_grfcfg rk3588_combphy_grfcfgs = {
        .con2_for_sata          = { 0x0008, 15, 0, 0x00, 0x80c1 },
        .con3_for_sata          = { 0x000c, 15, 0, 0x00, 0x0407 },
        /* pipe-grf */

-       .pipe_con0_for_sata     = { 0x0000, 11, 5, 0x00, 0x22 },
-       .pipe_con1_for_sata     = { 0x0004, 2, 0, 0x00, 0x2 },

+       .pipe_con0_for_sata     = { 0x0000, 11, 5, 0x00, 0x11 },
+       .pipe_con1_for_sata     = { 0x0004, 2, 0, 0x00, 0x1 },
         };

 static const struct clk_bulk_data rk3588_clks[] = {
```

### 5.5 Comment FBS est-il activé sur RK356X ? {#55-how-is-fbs-enabled-on-rk356x}

Lorsque vous utilisez une puce PM externe, FBS peut améliorer les performances de lecture/écriture.

Pour le noyau 4.19 et le noyau 5.10, appliquer le patch suivant et changer le nœud dtsi sata en `compatible = "rockchip,rk-ahci", "snps,dwc-ahci";`.

```text
diff --git a/drivers/ata/ahci_platform.c b/drivers/ata/ahci_platform.c
index 3aab2e3d57f3..1825b33cc274 100644
--- a/drivers/ata/ahci_platform.c
+++ b/drivers/ata/ahci_platform.c
@@ -62,6 +62,9 @@ static int ahci_probe(struct platform_device *pdev)
        if (of_device_is_compatible(dev->of_node, "hisilicon,hisi-ahci"))
                hpriv->flags |= AHCI_HFLAG_NO_FBS | AHCI_HFLAG_NO_NCQ;

+       if (of_device_is_compatible(dev->of_node, "rockchip,rk-ahci"))
+               hpriv->flags |= AHCI_HFLAG_YES_FBS;
+
        port = acpi_device_get_match_data(dev);
        if (!port)
                port = &ahci_port_info;
@@ -88,6 +91,7 @@ static const struct of_device_id ahci_of_match[] = {
        { .compatible = "snps,dwc-ahci", },
        { .compatible = "hisilicon,hisi-ahci", },
        { .compatible = "cavium,octeon-7130-ahci", },
+       { .compatible = "rockchip,rk-ahci", },
        {},
 };
```

Le noyau 6.1 utilise un pilote différent; implémentez cela par l'intermédiaire des patchs U-Boot suivants. RK356X Patch U-Boot:

```text
diff --git a/arch/arm/mach-rockchip/rk3568/rk3568.c b/arch/arm/mach-rockchip/rk3568/rk3568.c
index 3b33322a6c7..89e0eb3ca5a 100644
--- a/arch/arm/mach-rockchip/rk3568/rk3568.c
+++ b/arch/arm/mach-rockchip/rk3568/rk3568.c
@@ -61,6 +61,13 @@ DECLARE_GLOBAL_DATA_PTR;

 #define EBC_PRIORITY_REG       (0xfe158008)

+#define SATA0_BASE_ADDR                        0xfc000000
+#define SATA1_BASE_ADDR                        0xfc400000
+#define SATA2_BASE_ADDR                        0xfc800000
+#define SATA_PI                                0xC
+#define SATA_PORT_CMD                  0x118
+#define SATA_FBS_ENABLE                        BIT(22)
+
 enum {
        /* PMU_GRF_GPIO0C_IOMUX_L */
        GPIO0C1_SHIFT           = 4,
@@ -945,6 +952,15 @@ int arch_cpu_init(void)
        writel((0x77771111), GRF_BASE + GRF_GPIO1C_IOMUX_L);
        writel((0x07770111), GRF_BASE + GRF_GPIO1C_IOMUX_H);
 #endif
+       /*
+        * Set SATA FBSCP and PORTS_IMPL for kernel drivers
+        */
+       writel(SATA_FBS_ENABLE, SATA0_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA0_BASE_ADDR + SATA_PI);
+       writel(SATA_FBS_ENABLE, SATA1_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA1_BASE_ADDR + SATA_PI);
+       writel(SATA_FBS_ENABLE, SATA2_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA2_BASE_ADDR + SATA_PI);
 #endif

        return 0;
```

Patch U-Boot RK3576 :

```text
diff --git a/arch/arm/mach-rockchip/rk3576/rk3576.c b/arch/arm/mach-rockchip/rk3576/rk3576.c
index c664c743f36..5758af56b13 100644
--- a/arch/arm/mach-rockchip/rk3576/rk3576.c
+++ b/arch/arm/mach-rockchip/rk3576/rk3576.c
@@ -94,6 +94,12 @@ DECLARE_GLOBAL_DATA_PTR;
 #define PMU1_CRU_GATE_CON03    0x080C
 #define PMU1_CRU_SOFTRST_CON03 0x0a0C

+#define SATA0_BASE_ADDR                        0x2a240000
+#define SATA1_BASE_ADDR                        0x2a250000
+#define SATA_PI                                0xC
+#define SATA_PORT_CMD                  0x118
+#define SATA_FBS_ENABLE                        BIT(22)
+
 #ifdef CONFIG_ARM64
 #include <asm/armv8/mmu.h>

@@ -400,6 +406,14 @@ int arch_cpu_init(void)
         * Module: GMAC0/1, MMU0/1(PCIe, SATA, USB3)
         */
        writel(0xffffff00, SYS_SGRF_BASE + SYS_SGRF_SOC_CON20);
+#else
+       /*
+        * Set SATA FBSCP and PORTS_IMPL for kernel drivers
+        */
+       writel(SATA_FBS_ENABLE, SATA0_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA0_BASE_ADDR + SATA_PI);
+       writel(SATA_FBS_ENABLE, SATA1_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA1_BASE_ADDR + SATA_PI);
 #endif

 #if defined(CONFIG_ROCKCHIP_EMMC_IOMUX)
```

Patch U-Boot RK3588 :

```text
diff --git a/arch/arm/mach-rockchip/rk3588/rk3588.c b/arch/arm/mach-rockchip/rk3588/rk3588.c
index e42a1aef996..986bf56519b 100644
--- a/arch/arm/mach-rockchip/rk3588/rk3588.c
+++ b/arch/arm/mach-rockchip/rk3588/rk3588.c
@@ -102,6 +102,13 @@ DECLARE_GLOBAL_DATA_PTR;
 #define MMU600PHP_TCU_PRIORITY_REG     0xfdf3a808
 #define QOS_PRIORITY_LEVEL(h, l)       ((((h) & 7) << 8) | ((l) & 7))

+#define SATA0_BASE_ADDR                        0xfe210000
+#define SATA1_BASE_ADDR                        0xfe220000
+#define SATA2_BASE_ADDR                        0xfe230000
+#define SATA_PI                                0xC
+#define SATA_PORT_CMD                  0x118
+#define SATA_FBS_ENABLE                        BIT(22)
+
 #ifdef CONFIG_ARM64
 #include <asm/armv8/mmu.h>

@@ -1067,6 +1074,16 @@ int arch_cpu_init(void)
         */
        writel(QOS_PRIORITY_LEVEL(4, 4), MMU600PHP_TBU_PRIORITY_REG);
        writel(QOS_PRIORITY_LEVEL(4, 4), MMU600PHP_TCU_PRIORITY_REG);
+
+       /*
+        * Set SATA FBSCP and PORTS_IMPL for kernel drivers
+        */
+       writel(SATA_FBS_ENABLE, SATA0_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA0_BASE_ADDR + SATA_PI);
+       writel(SATA_FBS_ENABLE, SATA1_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA1_BASE_ADDR + SATA_PI);
+       writel(SATA_FBS_ENABLE, SATA2_BASE_ADDR + SATA_PORT_CMD);
+       writel(1, SATA2_BASE_ADDR + SATA_PI);
 #endif

        /* Select usb otg0 phy status to 0 that make rockusb can work at high-speed */
```

### 5.6 Comment un disque est-il mis en veille ou endormi? {#56-how-is-a-disk-put-into-standby-or-sleep}

Pendant l'arrêt, placer le disque en veille ou dormir pour éviter les dommages de l'enlèvement brutal de la puissance. Après les commandes ci-dessous, il peut prendre 10 secondes pour que le disque arrête de tourner et entre en veille ou dort. L'accès le réveille encore. Pendant l'arrêt, démonter le disque avant d'exécuter la commande pour empêcher que le système ne lit ou n'écrit.

```text
待机： busybox hdparm -y /dev/block/sda
休眠： busybox hdparm -Y /dev/block/sda
```

{% endraw %}
