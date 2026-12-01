---
title: 'Essai de signal DP Rockchip: RK3576/RK3588 USBDP PHY Registres et réglage'
description: Référence complète dérivée de la source pour l'amplitude DP PHY, l'égalisation, la vitesse de balayage, SSC, AUX et la configuration du pilote, avec les tables de registres d'origine et les écarts de source.
translation_key: 041-rockchip-dp-si-test
slug: 041-rockchip-dp-si-test
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products:
- Sige5
- Sige7
tags:
- Rockchip
- DisplayPort
- RK3576
- RK3588
- PHY USBDP
keywords: ArmSoM Rockchip 瑞芯微 RK3576 RK3588 DP PHY SSC AUX intégrité du signal
excerpt: Référence complète dérivée de la source pour l'amplitude DP PHY, l'égalisation, la vitesse de balayage, SSC, AUX et la configuration du pilote, avec les tables de registres d'origine et les écarts de source.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Essai de signal DP Rockchip: RK3576/RK3588 USBDP PHY Registres et réglage

Cette référence complète est dérivée du guide de test de signal de Rockchip DP V1.0.0 (RK-KF-YF-C13), couvrant RK3576/RK3588 avec le Rockchip BSP sous Linux 5.10/6.1. La documentation officielle identifie RK3576 sur ArmSoM [Sige5](https://docs.armsom.org/armsom-sige5) et RK3588 sur [Sige7](https://docs.armsom.org/armsom-sige7). Ceci reste une référence de plate-forme : vérifier le routage du plateau, instance PHY, interface DP/Type-C, commit SDK/BSP, version du noyau et du pilote avant utilisation. Aucune validation matérielle de ArmSoM n'a été effectuée.

Seul le PDF chinois a été fourni (13 pages) ; L'anglais et le russe sont des traductions complètes de cette source. La source ne dispose pas de chiffres techniques indépendants. Toutes les tables de registre sont modifiables ; aucune figure originale anglaise n'est revendiquée. Les avis de couverture spécifiés, les coordonnées, le public visé et l'historique des révisions sont omis ; la version technique et le corps technique complet sont conservés.

**Vérifiez avant d'utiliser :** les exemples `io -4` écrivent directement des registres matériels ; ce ne sont pas des configurations de carte universelles. La source contient des commandes avec des espaces manquants et des largeurs de bits, décalages et en-têtes incohérents. Ceux-ci sont conservés à des fins de traçabilité. N'exécutez pas les lignes contestées en les copiant. Lisez les notes éditoriales ci-dessous et vérifiez d'abord par rapport au TRM/BSP.

## 1. Aperçu PHY de la DP {#1-dp-phy-overview}

RK3576 et RK3588 partagent le PHY USBDP entre DP et USB. Ce guide décrit le réglage du signal lorsque le PHY est utilisé pour DP. Les adresses de base sont énumérées ci-dessous; chaque adresse de registre est la base PHY sélectionnée plus son décalage de registre.

<!-- Source PDF page 4 -->

| PHY USBDP | Adresse de base PHY USBDP |
|---|---|
| RK3588 USBDP PHY0 | 0xfed88000 |
| RK3588 USBDP PHY1 | 0xfed98000 |
| RK3576 PHY USBDP | 0x2b018000 |

## 2. Réglage du signal DP {#2-dp-signal-tuning}

Les commandes source IO utilisent Lane0 de RK3588 PHY0. D'autres voies nécessitent des décalages différents; RK3588 PHY1 et RK3576 nécessitent différentes adresses de base (la source épele ici la dernière RK3756; voir les notes). Les enregistrements remplissent généralement plusieurs fonctions. Avant de combiner les ajustements, lisez la valeur courante, appliquez les nouveaux bits de réglage avec une opération OR comme décrit par la source, puis écrivez-en; autrement, les paramètres antérieurs peuvent être écrasés.

### 2.1 Contrôle d'amplitude DP {#21-dp-amplitude-control}

#### 2.1.1 Niveau de prise principale du pilote DP TX {#211-dp-tx-driver-main-tap-level}

La source recommande d'ajuster d'abord ce registre lors du réglage de la tension. Les décalages sont indiqués ci-dessous ; bit5 active le paramètre et la valeur par défaut est `0x0f`.

```text
lane0: 0x0810[5:0]
lane1: 0x1010[5:0]
lane2: 0x1810[5:0]
lane3: 0x2010[5:0]
```

Les plages de réglage et les commandes ci-dessous s'appliquent à la Voie0. Par exemple, l'adresse Lane1 est `0xfed89010` (`0xfed88810 + 0x800`).

<!-- Source PDF page 5 -->

| Amplitude | Commande [reg offset 0x0810, bit 5:0] |
|---|---|
| 4'b1010 : 1200mv (maximum) | io-4 0xfed88810 0x2a |
| 4'b1001: | io-4 0xfed88810 0x29 |
| 4'b1000: | io-4 0xfed888100x28 |
| 4'b0111: | io-4 0xfed88810 0x27 |
| 4'b0110 : | io-4 0xfed88810 0x26 |
| 4'b0101: | io-4 0xfed88810 0x25 |
| 4'b0100: | io-4 0xfed88810 0x24 |
| 4'b0011: | io-4 0xfed88810 0x23 |
| 4'b0010 : | io-4 0xfed88810 0x22 |
| 4'b0001: | io-4 0xfed88810 0x21 |
| 4'b0000 : 400 mV (min) | io-4 0xfed88810 0x20 |

#### 2.1.2 Contrôle du courant DP TX PMOS {#212-dp-tx-pmos-current-control}

Ajustez le registre de courant lorsque le réglage de la tension est insuffisant. Les bits d'activation sont des bits[1:0], avec la valeur par défaut `{0x1, 0xe7}`. Le tableau répertorie la plage de réglage.

```text
lane0: enable: 0x0818[1:0]; control: 0x081c[7:5]={3'b000 ~ 3'b111}
lane1: enable: 0x1018[1:0]; control: 0x101c[7:5]
lane2: enable: 0x1818[1:0]; control: 0x181c[7:5]
lane3: enable: 0x2018[1:0]; control: 0x201c[7:5]
```

<!-- Source PDF page 6 -->

| Amplitude | Commande [reg offset 0x081c, bit 7:5] |
|---|---|
| 3'b111: | io -4 0xfed88818 0x03 io -4 0xfed8881c 0xe5 |
| 3'b110: | io -4 0xfed88818 0x03 io -4 0xfed8881c 0xc5 |
| 3'b101: | io -4 0xfed88818 0x03 io -4 0xfed8881c 0x5 |
| 3'b100: | io -4 0xfed88818 0x03 io -4 0xfed8881c 0x85 |
| 3'b011 : | io -4 0xfed88818 0x03 io -4 0xfed8881c 0x65 |
| 3'b010 : | io -4 0xfed88818 0x03 io -4 0xfed8881c 0x45 |
| 4'b001: | io -4 0xfed88818 0x03 io -4 0xfed8881c 0x25 |
| 4'b000: | io -4 0xfed88818 0x03 io -4 0xfed8881c 0x05 |

### 2.2 Égalisation DP {#22-dp-equalization}

#### 2.2.1 Désaccentuation DP TX {#221-dp-tx-de-emphasis}

Les offsets sont affichés ci-dessous. Bit4 est le bit d'activation; la valeur par défaut est `0x0` ou 0 dB. Les niveaux et les recommandations de source suivent.

```text
lane0: 0x0814[4:0]
lane1: 0x1014[4:0]
lane2: 0x1814[4:0]
lane3: 0x2014[4:0]
```

<!-- Source PDF page 6 -->

| Niveau | Commande [reg offset 0x0814, bit 4:0] |
|---|---|
| 5'b10000: 0 dB | io-4 0xfed88814 0x10 |
| 5'b11011: -5 dB (Recommander d'utiliser au-dessus de la vitesse 5 Gbps) | io-4 0xfed88814 0x1b |
| 5'b10101: -2.8 dB (Recommander d'utiliser plus de vitesse 10 Gbps) | io-4 0xfed88814 0x15 |
| 5'b11001: -6,9 dB (Ne recommande pas d'utiliser) | io-4 0xfed88814 0x19 |

#### 2.2.2 Niveau de pré-déclenchement DP TX {#222-dp-tx-preshoot-level}

Bit6 active le réglage ; la valeur par défaut est `0x0`. Ce registre est partagé avec le contrôle de courant TX PMOS. Les commandes s'appliquent à Lane0 ; ajustez les décalages pour les autres voies, par exemple `0xfed89018` pour Lane1 (`0xfed88818 + 0x800`).

```text
lane0: 0x0818[6:2]
lane1: 0x1018[6:2]
lane2: 0x1818[6:2]
lane3: 0x2018[6:2]
```

<!-- Source PDF page 7 -->

| Niveau | Commande [reg offset 0x0818, bit 6:2] |
|---|---|
| 5'b1000000: 0 dB (par défaut, Recommander d'utiliser sur la vitesse 5 Gbps) | io-4 0xfed88818 0x40 |
| 5'b1011000: -1,6 dB (Recommander d'utiliser plus de vitesse 10 Gbps) | io-4 0xfed88818 0x58 |
| 5'b11001: -6,9 dB (Ne recommande pas d'utiliser) | io-4 0xfed88818 0x64 |

### 2.3 Taux de balayage DP TX {#23-dp-tx-slew-rate}

#### 2.3.1 Contrôle plus rapide de la vitesse de balayage {#231-faster-slew-rate-control}

Les valeurs par défaut sont `{0xe7, 0x60}`. Enregistrez les décalages pour activer le réglage et contrôler le suivi de la force d'entraînement.

```text
lane0: enable: 0x081c[1:0]={2'b11}; strength: 0x0820[5:3]={3'b111 ~ 3'b000}
lane1: enable: 0x101c[1:0]; strength: 0x1020[5:3]
lane2: enable: 0x181c[1:0]; strength: 0x1820[5:3]
lane3: enable: 0x201c[1:0]; strength: 0x2020[5:3]
```

La plage de réglage et les commandes IO suivantes s'appliquent à Lane0. D'autres voies nécessitent des décalages différents, par exemple `0xfed8901c` pour Lane1 (`0xfed8881c + 0x800`).

<!-- Source PDF page 8 -->

| Amplitude | Commande [reg offset 0x081c, bit 7:5] |
|---|---|
| 3'b111: | io -4 0xfed8881c 0xe7 io -4 0xfed88820 0x78 |
| 3'b110: | io -4 0xfed8881c 0xe7 io -4 0xfed888200x70 |
| 3'b101: | io -4 0xfed8881c 0xe7 io -4 0xfed88820 0x68 |
| 3'b100: | io -4 0xfed8881c 0xe7 io -4 0xfed88820 0x60 |
| 3'b011 : | io -4 0xfed8881c 0xe7 io -4 0xfed88820 0x58 |
| 3'b010 : | io -4 0xfed8881c 0xe7 io -4 0xfed88820 0x50 |
| 4'b001: | io -4 0xfed8881c 0xe7 io -4 0xfed88820 0x48 |
| 4'b000: | io -4 0xfed8881c 0xe7 io -4 0xfed88820 0x40 |

#### 2.3.2 Contrôle de vitesse de balayage plus lent {#232-slower-slew-rate-control}

Les valeurs par défaut sont `{0xe7, 0x60}`. Enregistrez les décalages pour activer le réglage et contrôler le suivi de la force d'entraînement.

```text
lane0: enable: 0x081c[1:0]={2'b10}; strength: 0x0820[5:3]={3'b111 ~ 3'b000}
lane1: enable: 0x101c[1:0]; strength: 0x1020[5:3]
lane2: enable: 0x181c[1:0]; strength: 0x1820[5:3]
lane3: enable: 0x201c[1:0]; strength: 0x2020[5:3]
```

La plage de réglage et les commandes IO suivantes s'appliquent à Lane0. D'autres voies nécessitent des décalages différents, par exemple `0xfed8901c` pour Lane1 (`0xfed8881c + 0x800`).

Remarque : ce registre est partagé avec le contrôle de courant TX PMOS.

<!-- Source PDF page 9 -->

| Amplitude | Commande [reg offset 0x081c, bit 7:5] |
|---|---|
| 3'b111: | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x78 |
| 3'b110: | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x70 |
| 3'b101: | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x68 |
| 3'b100: | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x60 |
| 3'b011 : | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x58 |
| 3'b010 : | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x50 |
| 4'b001: | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x48 |
| 4'b000: | io -4 0xfed8881c 0xe6 io -4 0xfed88820 0x40 |

### 2.4 Contrôle DP TX SSC {#24-dp-tx-ssc-control}

#### 2.4.1 Déviation de modulation PLL SSC {#241-pll-ssc-modulation-deviation}

La valeur par défaut est `0x19` ; les décalages pour chaque taux et la plage de réglage suivent.

```text
RBR: 0x03F0[5:0]
HBR: 0x03F4[5:0]
HBR2: 0x03F8[5:0]
HBR3: 0x03FC[5:0]
```

<!-- Source PDF page 9 -->

| Niveau | Commande [reg offset 0x03F0, bit5:0] |
|---|---|
| 6'b000000: | io-4 0xfed883f0 0x00 |
| 6'b000001: | io-4 0xfed883f0 0x01 |
| ... | ... |
| 4'b111110: | io-4 0xfed883f0 0x3e |
| 4'b111111: | io-4 0xfed883f0 0x3f |

#### 2.4.2 Fréquence de modulation PLL SSC {#242-pll-ssc-modulation-frequency}

La valeur par défaut est `0x0f`, tandis que HBR3 est par défaut `0x3c`. HBR3 nécessite un décalage de gauche par deux bits. La liste de décalage source diffère de la table de commande; les deux sont conservés ci-dessous et nécessitent une vérification avant utilisation.

```text
RBR: 0x0404[4:0]
HBR: 0x0408[4:0]
HBR2: 0x040c[4:0]
HBR3: 0x0410[6:2] (default=0x3c)
```

<!-- Source PDF page 10 -->

| Niveau | Commande [reg offset 0x0400, bit4:0] |
|---|---|
| 5'b00000: | io -4 0xfed88400 0x00 (HBR3:io -4 0xfed88410 0x00) |
| 5'b00001: | io -4 0xfed88400 0x01 (HBR3:io -4 0xfed88410 0x04) |
| ... | ... |
| 5'b11110: | io -4 0xfed88400 0x1e (HBR3:io -4 0xfed88410 0x38) |
| 5'b11111: | io -4 0xfed88400 0x1f (HBR3:io -4 0xfed88410 0x3c) |

### 2.5 Contrôle d'amplitude DP TX AUX {#25-dp-tx-aux-amplitude-control}

La valeur par défaut est `0x36` ; la plage de réglage suit.

```text
aux swing: 0x0024[6:3]
```

<!-- Source PDF page 11 -->

| Niveau | Commande [ reg offset 0x0024, bit6:3] (bit[2:0] = 0x6(par défaut)) |
|---|---|
| 4'b0000: 0 mVpp | io-4 0xfed88024 0x06 |
| 4'b0001: | io-4 0xfed88024 0x0e |
| 4'b0010: | io-4 0xfed88024 0x16 |
| 4'b0011: | io-4 0xfed88024 0x1e |
| 4'b0100: | io-4 0xfed88024 0x26 |
| 4'b0101: | io-4 0xfed88024 0x2e |
| 4'b0110: | io-4 0xfed88024 0x36 |
| 4'b0111: 390 mVpp | io-4 0xfed88024 0x3e |
| 4'b1000: | io-4 0xfed88024 0x46 |
| 4'b1001: | io-4 0xfed88024 0x4e |
| 4'b1010: | io-4 0xfed88024 0x56 |
| 4'b1011: | io-4 0xfed88024 0x5e |
| 4'b1100: | io-4 0xfed88024 0x66 |
| 4'b1101: | io-4 0xfed88024 0x6e |
| 4'b1110: | io-4 0xfed88024 0x76 |
| 4'b1111: 880 mVpp | io-4 0xfed88024 0x7e |

## 3. Réglage des paramètres de configuration du pilote {#3-adjusting-driver-configuration-parameters}

Pilote de noyau: `drivers/phy/rockchip/phy-rockchip-usbdp.c`. Pilote U-Boot: `drivers/phy/phy-rockchip-usbdp.c`. Les registres de contrôle de la balançoire et de la pré-accentuation sont représentés par :

```text
struct dp_tx_drv_ctrl {
    u32 trsv_reg0204;
    u32 trsv_reg0205;
    u32 trsv_reg0206;
    u32 trsv_reg0207;
};
```

Enregistrez les décalages pour chaque suivi de voie. La source répète `trsv_reg0206` dans les deux derniers titres ; ceci est conservé et documenté dans les notes.

<!-- Source PDF page 12 -->

|  | trsv_reg0204 | trsv_reg0205 | trsv_reg0206 | trsv_reg0206 |
|---|---|---|---|---|
| voie0 | 0x0810 | 0x0814 | 0x0818 | 0x081C |
| voie1 | 0x1010 | 0x1014 | 0x1018 | 0x101C |
| voie 2 | 0x1810 | 0x1814 | 0x1818 | 0x181C |
| voie 3 | 0x2010 | 0x2014 | 0x2018 | 0x201C |

Les taux de liaison DP ont quatre niveaux : RBR, HBR, HBR2 et HBR3. Les tableaux suivants configurent swing et pré-accentuation. Pour un connecteur DP standard:

<!-- Source PDF page 12 -->

|  | Configuration RK3576 | Configuration RK3588 |
|---|---|---|
| RBR | rk3588_dp_tx_drv_ctrl_rbr_hbr_typec | rk3588_dp_tx_drv_ctrl_rbr_hbr |
| HBR | rk3588_dp_tx_drv_ctrl_rbr_hbr_typec | rk3588_dp_tx_drv_ctrl_rbr_hbr |
| HBR2 | rk3588_dp_tx_drv_ctrl_hbr2 | rk3588_dp_tx_drv_ctrl_hbr2 |
| HBR3 | rk3588_dp_tx_drv_ctrl_hbr3 | rk3588_dp_tx_drv_ctrl_hbr3 |

Pour la sortie Type-C :

<!-- Source PDF page 12 -->

|  | Configuration RK3576 | Configuration RK3588 |
|---|---|---|
| RBR | rk3588_dp_tx_drv_ctrl_rbr_hbr_typec | rk3588_dp_tx_drv_ctrl_rbr_hbr_typec |
| HBR | rk3588_dp_tx_drv_ctrl_rbr_hbr_typec | rk3588_dp_tx_drv_ctrl_rbr_hbr_typec |
| HBR2 | rk3588_dp_tx_drv_ctrl_hbr2 | rk3588_dp_tx_drv_ctrl_hbr2 |
| HBR3 | rk3588_dp_tx_drv_ctrl_hbr3 | rk3588_dp_tx_drv_ctrl_hbr3 |

Chaque tableau est 4×4 et stocke les paramètres d'enregistrement pour les combinaisons de niveaux de swing et de pré-accentuation. SSC est configuré dans :

```text
static const struct reg_sequence rk3588_udphy_24m_refclk_cfg[] = {
    ......
    {0x03f0, 0x0a}, {0x03f4, 0x07},
    {0x03f8, 0x07}, {0x03fc, 0x0c},
    {0x0404, 0x12}, {0x0408, 0x1a},
    {0x040c, 0x1a}, {0x0410, 0x3f},
    ......
};
```

L'amplitude AUX est configurée dans :

```text
static const struct reg_sequence rk3588_udphy_init_sequence[] = {
    ......
    {0x0024, 0x6e},
};
```

## Notes éditoriales et limitations d'utilisation {#editorial-notes-and-usage-limitations}

La source écrit `RK3756` en §2 malgré l'identification de RK3576 ailleurs. Les formulaires Bit-width tels que `4'b001`, `4'b111110` et `5'b1000000`, ainsi que la cartographie entre les niveaux de prédépannage et les valeurs de registre, restent en attente de vérification. Les titres de table de taux de vellement indiquent `0x081c, bit 7:5`, alors que le texte énumère `0x0820[5:3]`. Pour la fréquence de modulation SSC, l'offset RBR est listé comme `0x0404` mais les commandes utilisent `0xfed88400`; les valeurs supérieures HBR3 apparaissent également incompatibles avec l'instruction de déplacement bibite. Ne pas deviner les corrections.

L'inspection visuelle confirme que la page 5 imprime `io -4 0xfed888100x28` et la page 8 imprime `io -4 0xfed888200x70` sans espaces de séparation des arguments. Il s'agit de défauts sources, et non de défauts d'extraction, et sont conservés plutôt que présentés sous forme de commandes exécutables. Les écritures dans les registres peuvent affecter le fonctionnement DP/USB actif ; vérifier les masques, les bits partagés et l'état du pilote dans un environnement de test récupérable. [Relevé éditorial détaillé](/docs/rockchip-dp-si-test/EDITORIAL-NOTES.md).
