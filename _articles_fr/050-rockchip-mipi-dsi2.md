---
title: 'Guide de développement de la puce de roche MIPI DSI2: Panneaux, DSC, Protocole et Déboguage de Signal'
description: 'RK3576/RK3588 MIPI DSI2 référence complète: D/C-PHY, DSC/PPS, configuration de panneau, canaux simples/duels, formes d''onde du protocole, FAQs, correctif du pilote et paramètres de signal.'
translation_key: 050-rockchip-mipi-dsi2
slug: 050-rockchip-mipi-dsi2
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
products: []
tags:
- Rockchip
- RK3576
- RK3588
- MIP DSI2
excerpt: 'RK3576/RK3588 MIPI DSI2 référence complète: D/C-PHY, DSC/PPS, configuration de panneau, canaux simples/duels, formes d''onde du protocole, FAQs, correctif du pilote et paramètres de signal.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide de développement de la puce de roche MIPI DSI2: Panneaux, DSC, Protocole et Déboguage de Signal

Cette référence complète suit la source chinoise V2,3.0 de 74 pages, entièrement traduite en anglais et en russe. Aucun PDF correspondant n'a été fourni; les trois versions utilisent des chiffres chinois-PDF originaux, conservant leurs étiquettes intégrées. Il s'agit d'une référence de plate-forme ArmSoM. La source couvre le noyau RK3576 6.1 et le noyau RK3588 5.10/6.1. Vérifier le panneau, SDK/BSP, panneau, séquençage de puissance et câblage d'interface. Aucune validation matérielle au niveau du tableau n'a été effectuée; le support universel de la carte ArmSoM n'est pas revendiqué.

Les exemples, les formes d'onde et les mesures proviennent du document source et non des tests ArmSoM. Les écritures de registre, les changements de tension/synchronisation PHY et les correctifs peuvent perturber l'affichage ou le système ; aucune commande matérielle n'a été exécutée. Le code, les commentaires, les commandes et les paramètres conservent le texte source ; les conflits de sources ne sont pas corrigés silencieusement.

[Notes éditoriales](/docs/rockchip-mipi-dsi2/EDITORIAL-NOTES.md) · [ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source CN PDF p.6, block 0 -->

## 1. Présentation {#1-introduction}

<!-- Source CN PDF p.6, block 1 -->

DSI-2 appartient à l'ensemble des protocoles de communication définis par la MIPI Alliance. DWC-MIPI-DSI2 est un noyau de contrôleur numérique qui implémente toutes les fonctions de protocole définies dans la spécification MIPI-DSI2. Il prend en charge les interfaces physiques D-PHY et C-PHY et deux chemins de données Display Stream Compresse (DSC).

<!-- Source CN PDF p.6, block 2 -->

![Chiffre technique source — PDF 6](/docs/rockchip-mipi-dsi2/assets/cn-p06-figure1.webp)

<!-- Source CN PDF p.6, block 3 -->

## 2. Caractéristiques MIPI-DSI2 {#2-mipi-dsi2-features}

<!-- Source CN PDF p.6, block 4 -->

1\. Spécifications MIPI® Alliance pour l'interface série 2 (DSI-2) Version 1.1

<!-- Source CN PDF p.6, block 5 -->

2\. Spécifications MIPI® Alliance pour le jeu de commandes d'affichage (DCS) Version 1.4

<!-- Source CN PDF p.6, block 6 -->

3\. Spécifications de l'Alliance MIPI® pour D-PHY v2.0

<!-- Source CN PDF p.6, block 7 -->

4\. Spécifications de l'Alliance MIPI® pour C-PHY v1.1

<!-- Source CN PDF p.6, block 8 -->

5\. Quatre voies de données sur D-PHY et trois trios de données sur C-PHY

<!-- Source CN PDF p.6, block 9 -->

6\. Communication bidirectionnelle et mode d'évacuation à travers la voie de données 0

<!-- Source CN PDF p.6, block 10 -->

7\. Modes d'horloge continue et non continue en mode D-PHY et en mode d'horloge non continue en mode C-PHY

<!-- Source CN PDF p.6, block 11 -->

8\. Fin de la transmission du paquet (EoTp)

<!-- Source CN PDF p.6, block 12 -->

9\. Écrasement

<!-- Source CN PDF p.6, block 13 -->

10\. VESA DSC 1.1/1.2a

<!-- Source CN PDF p.6, block 14 -->

11\. Jusqu'à 4.5 Gbps par voie en D-PHY

<!-- Source CN PDF p.6, block 15 -->

12\. Jusqu'à 2,0 g/sps par trio en C-PHY

<!-- Source CN PDF p.7, block 16 -->

## 3. Différences entre les interfaces DSI RK3576 et RK3588 {#3-differences-between-the-rk3576-and-rk3588-dsi-interfaces}

<!-- Source CN PDF p.7, block 17 -->

| Caractéristique | RK3576 | RK3588 |
|---|---|---|
| Double canal | Non pris en charge | Pris en charge |
| Résolution maximale | 2560x1600 à 60 Hz | 4096x2304 à 60 Hz |
| Voies de données | 1/2/4 voies | 1/2/4/8 voies |
| Taux maximal de voie | D-PHY: 2.5Gbps/lane C-PHY: 1,7 Gps/lane | D-PHY: 4.5Gbps/lane C-PHY: 2.0Gps/lane |
| Format couleur | RGB | RGB |
| Profondeur de couleur maximale | 10 bit | 10 bit |
| DSC | Non pris en charge | Prend en charge VESA DSC 1.1/1.2a |
| C-PHY | Pris en charge | Pris en charge |

<!-- Source CN PDF p.7, block 18 -->

## 4. Différences entre l'hôte MIPI DSI-2 et l'hôte MIPI DSI {#4-differences-between-mipi-dsi-2-host-and-mipi-dsi-host}

<!-- Source CN PDF p.7, block 19 -->

MIPI DSI-2 prend en charge toutes les fonctions du protocole MIPI DSI et prend en outre en charge MIPI C-PHY.

<!-- Source CN PDF p.7, block 20 -->

![Chiffre technique source — PDF 7](/assets/localized/figures/en/b770af64c02422c119fb.webp)

Transcription modifiable de la figure originale :

| DSI | D-PHY 1.01 | D-PHY 1.1 | D-PHY 1.2 | D-PHY 2.0 | C-PHY 1.0 |
|---|---|---|---|---|---|
| DSI 1.0 | Oui | Oui | Oui | Oui | Non |
| DSI 1.1 | Oui | Oui | Oui | Oui | Non |
| DSI 1.2 | Oui | Oui | Oui | Oui | Non |
| DSI 1.3 | Oui | Oui | Oui | Oui | Non |
| DSI-2 1.0 | Oui | Oui | Oui | Oui | Oui |

<!-- Source CN PDF p.7, block 21 -->

## 5. Différences entre les DPHY MIPI {#5-mipi-dphy-differences}

<!-- Source CN PDF p.7, block 22 -->

La version MIPI DPHY RK3588 diffère des plateformes précédentes et prend en charge la bande passante jusqu'à 4.5 Gbps.

<!-- Source CN PDF p.8, block 23 -->

![Chiffre technique source — PDF 8](/docs/rockchip-mipi-dsi2/assets/cn-p08-figure1.webp)

<!-- Source CN PDF p.8, block 24 -->

## 6. Demandes {#6-applications}

<!-- Source CN PDF p.8, block 25 -->

MIPI DSI utilise une signalisation différentielle pour réduire le nombre de broches et la complexité de la conception matérielle tout en conservant une bonne compatibilité matérielle. L'IP basé sur MIPI DSI présente également une faible consommation d'énergie et de faibles EMI.

<!-- Source CN PDF p.8, block 26 -->

La figure suivante illustre ses domaines d'application.

<!-- Source CN PDF p.8, block 27 -->

![Chiffre technique source — PDF 8](/assets/localized/figures/en/d61db0456e0da6b96483.webp)

<!-- Source CN PDF p.8, block 28 -->

## 7. Code du pilote {#7-driver-code}

<!-- Source CN PDF p.8, block 29 -->

### 7.1 U-Boot {#71-u-boot}

<!-- Source CN PDF p.8, block 30 -->

#### 7.1.1 Emplacement du pilote {#711-driver-location}

<!-- Source CN PDF p.9, block 31 -->

```text
drivers/video/drm/dw_mipi_dsi2.c
drivers/video/drm/samsung_mipi_dcphy.c
```

<!-- Source CN PDF p.9, block 32 -->

#### 7.1.2 Configuration du pilote {#712-driver-configuration}

<!-- Source CN PDF p.9, block 33 -->

```text
CONFIG_DRM_ROCKCHIP_DW_MIPI_DSI2=y
CONFIG_DRM_ROCKCHIP_SAMSUNG_MIPI_DCPHY=y
```

<!-- Source CN PDF p.9, block 34 -->

### 7.2 Noyau {#72-kernel}

<!-- Source CN PDF p.9, block 35 -->

#### 7.2.1 Emplacement du pilote {#721-driver-location}

<!-- Source CN PDF p.9, block 36 -->

```text
MIPI DSI-2 host controller:
drivers/gpu/drm/rockchip/dw-mipi-dsi2-rockchip.c
MIPI DCPHY:
drivers/phy/rockchip/phy-rockchip-samsung-dcphy.c
```

<!-- Source CN PDF p.9, block 37 -->

#### 7.2.2 Configuration du pilote {#722-driver-configuration}

<!-- Source CN PDF p.9, block 38 -->

```text
cONFIG_ROCKCHIP_DW_MIPI_DSI=y
CONFIG_PHY_ROCKCHIP_SAMSUNG_DCPHY=y
```

<!-- Source CN PDF p.9, block 39 -->

#### 7.2.3 Arborescences des appareils de référence {#723-reference-device-trees}

<!-- Source CN PDF p.9, block 40 -->

Chemins DTS :

<!-- Source CN PDF p.9, block 41 -->

```text
arch/arm64/boot/dts/rockchip/rk3588-evb.dtsi
arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
arch/arm64/boot/dts/rockchip/rk3588-evb2-lp4.dtsi
arch/arm64/boot/dts/rockchip/rk3588-evb3-lp5.dtsi
arch/arm64/boot/dts/rockchip/rk3588-evb4-lp4.dtsi
arch/arm64/boot/dts/rockchip/rk3588s-evb.dtsi
arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
arch/arm64/boot/dts/rockchip/rk3588s-evb2-lp5.dtsi
arch/arm64/boot/dts/rockchip/rk3588s-evb4-lp4x.dtsi
```

<!-- Source CN PDF p.9, block 42 -->

Scénarios de configuration DTS :

<!-- Source CN PDF p.10, block 43 -->

```text
rk3588-evb1: dsi0->dphy->1080p_panel && dsi1->dphy->1080p_panel;
rk3588-evb2: dsi1->dphy->1080p_panel;
rk3588-evb3: dsi0->dphy->1080p_panel && dsi1->cphy->cphy_panel;
rk3588-evb4: dsi0->dphy->1080p_panel;
rk3588s-evb1: dsi0->dphy->1080p_panel && dsi1->dphy->cmd_no_dsc_panel;
rk3588s-evb2: dsi0->cphy->cphy_panel & dsi1->dphy->1080p_panel;
rk3588s-evb4: dsi0->dphy->1080p_panel && dsi1->dphy->cmd_dsc_panel;
```

<!-- Source CN PDF p.10, block 44 -->

## 8. Configuration du contrôleur et du panneau DSI {#8-dsi-controller-and-panel-configuration}

<!-- Source CN PDF p.10, block 45 -->

### 8.1 Configuration DTS {#81-dts-configuration}

<!-- Source CN PDF p.10, block 46 -->

```text
&dsi0 {
    status = "okay";
    //rockchip,lane-rate = <1000>;
    //auto-calculation-mode;
    //disable-hold-mode;
    //support-psr;
};
&dsi0_panel {
    status = "okay";
    compatible = "simple-panel-dsi";
    reg = <0>;
    power-supply = <&vcc3v3_lcd_n>;
    backlight = <&backlight>;
    reset-gpios = <&gpio2 RK_PB4 GPIO_ACTIVE_LOW>;
    reset-delay-ms = <10>;
    enable-delay-ms = <10>;
    prepare-delay-ms = <10>;
    unprepare-delay-ms = <10>;
    disable-delay-ms = <60>;
    dsi,flags = <(MIPI_DSI_MODE_VIDEO | MIPI_DSI_MODE_VIDEO_BURST |
        MIPI_DSI_MODE_LPM | MIPI_DSI_MODE_EOT_PACKET)>;
    dsi,format = <MIPI_DSI_FMT_RGB888>;
    dsi,lanes = <4>;
    //phy-c-option;
    //compressed-data;
    //slice-width = <720>;
    //slice-height = <65>;
    //version-major = <1>;
    //version-minor = <1>;
    panel-init-sequence = [
        ...
        05 78 01 11
        05 00 01 29
    ];
    panel-exit-sequence = [
        05 00 01 28
        05 00 01 10
    ];
    disp_timings0: display-timings {
        native-mode = <&dsi0_timing0>;
        dsi0_timing0: timing0 {
            clock-frequency = <132000000>;
            hactive = <1080>;
            vactive = <1920>;
            hfront-porch = <15>;
            hsync-len = <4>;
            hback-porch = <30>;
            vfront-porch = <15>;
            vsync-len = <2>;
            vback-porch = <15>;
            hsync-active = <0>;
            vsync-active = <0>;
            de-active = <0>;
            pixelclk-active = <0>;
        };
    };
};
```

<!-- Source CN PDF p.11, block 48 -->

### 8.2 Détails de configuration {#82-configuration-details}

<!-- Source CN PDF p.11, block 49 -->

#### 8.2.1 Configuration générale {#821-general-configuration}

<!-- Source CN PDF p.11, block 50 -->

| Propriété | Descriptif | Valeur |
|---|---|---|
| Chip, vitesse de la voie | Spécifier manuellement le taux de voie MIPI | Unités supportées : D-PHY : Mbps/lane ou Kbps/lane C-PHY : Msps/lane ou Ksps/lane Pour 800Mbps : puce à roche, taux de lane = &lt;800&gt;; ou puce à roche, taux de lane = &lt;800000&gt;; |
| calcul automatique | Activer le mode de calcul automatique | Chaîne de type booléen (libellé source) |
| désactiver le mode maintien | Autoriser les mises à jour de trame sans configurer TE | Chaîne de type booléen (libellé source) |
| support-psr | Activer le PSR | Chaîne de type booléen (libellé source) |
| compatible | compatible | panneau-simple-dsi |
| alimentation | Alimentation du panneau [en option] | Référence au régulateur associé |
| rétroéclairage | Rétroéclairage | Référence du rétroéclairage |
| activer-gpios | GPIO activé par le panneau [facultatif] | Référence GPIO |
| réinitialiser-gpios | GPIO à réinitialisation du panneau | Référence GPIO |
| remise à zéro-relais-ms | retard de séquence du panneau | Voir les spécifications du panneau |
| activ-delay-ms | retard de séquence du panneau | Voir les spécifications du panneau |
| préparation-relais-ms | retard de séquence du panneau | Voir les spécifications du panneau |
| non préparables-relais-ms | retard de séquence du panneau | Voir les spécifications du panneau |
| désactive-relais-ms | retard de séquence du panneau | Voir les spécifications du panneau |
| DSI,flags | Mode d'exploitation DSI2 | mode cmd: MIPI_DSI_MODE_LPM \| MIPI_DSI_MODE_EOT_PACKET |
| DSI,flags | Mode d'exploitation DSI2 | mode vidéo: MIPI_DSI_MODE_VIDEO \ , MIPI_DSI_MODE_VIDEO_BURST \ , MIPI_DSI_MODE_LPM \ , MIPI_DSI_MODE_EOT_PACKET |
| dsi,formater | Format des données en pixels | MIPI_DSI_FMT_RGB888 |
| dsi,formater | Format des données en pixels | MIPI_DSI_FMT_RGB666 |
| dsi,formater | Format des données en pixels | MIPI_DSI_FMT_RGB666_PACKED |
| dsi,formater | Format des données en pixels | MIPI_DSI_FMT_RGB565 |
| dsi, voies | Nombre de voies de données MIPI | 1/2/3 trios [cphy] |
| dsi, voies | Nombre de voies de données MIPI | 6 trios [CPHY double canal] |
| dsi, voies | Nombre de voies de données MIPI | 1/2/3/4 voies [dphy] |
| dsi, voies | Nombre de voies de données MIPI | 8 voies [DPHY double canal] |
| option phy-c | Panneau C-PHY [option] | Chaîne de type booléen (libellé source) |
| données compressées | Panneau avec DSC [en option] | Chaîne de type booléen (libellé source) |
| largeur de tranche | Largeur de tranche DSC [facultatif] | Voir les spécifications du panneau |
| hauteur de tranche | Hauteur de tranche DSC [facultatif] | Voir les spécifications du panneau |
| version majeure | Version DSC [facultatif] | Voir les spécifications du panneau |
| version mineure | Version DSC [facultatif] | Voir les spécifications du panneau |
| séquence d'initialisation du panneau | Séquence d'initialisation du panneau | [hex] data_type delay_ms payload_lenth charge utile |
| séquence de sortie du panneau | Séquence de coupure de courant du panneau | [hex] data_type delay_ms payload_lenth charge utile |
| synchronisation d'affichage | Synchronisation du panneau | Voir les spécifications du panneau |

<!-- Source CN PDF p.13, block 53 -->

#### 8.2.2 Synchronisation d'affichage {#822-display-timing}

<!-- Source CN PDF p.13, block 54 -->

![Chiffre technique source — PDF 13](/docs/rockchip-mipi-dsi2/assets/cn-p13-figure1.webp)

<!-- Source CN PDF p.13, block 55 -->

#### 8.2.3 dsi,drapeaux {#823-dsiflags}

<!-- Source CN PDF p.13, block 56 -->

##### 8.2.3.1 Type d'horloge {#8231-clock-type}

<!-- Source CN PDF p.13, block 57 -->

La section 5.6.1, Exigences d'horloge, de la spécification MIPI DSI indique que chaque émetteur et récepteur DSI doit prendre en charge un fonctionnement d'horloge continu sur la voie d'horloge et peut éventuellement prendre en charge un fonctionnement non continu. Les exigences périphériques déterminent donc si la voie d'horloge fonctionne de manière continue ou non continue dans une application d'affichage.

<!-- Source CN PDF p.13, block 58 -->

Par défaut, la voie d'horloge MIPI DPHY fonctionne en continu, un comportement pris en charge à la fois par le maître et l'esclave dans un système d'affichage DSI. Si le périphérique s'appuie sur l'horloge hôte, la voie d'horloge doit fonctionner en continu, comme illustré ci-dessous.

<!-- Source CN PDF p.14, block 59 -->

![Chiffre technique source — PDF 14](/docs/rockchip-mipi-dsi2/assets/cn-p14-figure1.webp)

<!-- Source CN PDF p.14, block 60 -->

Lorsqu'il est important d'économiser de l'énergie, en particulier pendant la transmission, le mode d'horloge non continue évite le gaspillage d'énergie lorsque le transfert de données n'est pas nécessaire. Ajoutez MIPI_DSI_CLOCK_NON_CONTINUOUS à dsi,flags pour configurer la voie d'horloge MIPI DPHY pour un fonctionnement non continu, comme illustré ci-dessous.

<!-- Source CN PDF p.14, block 61 -->

![Chiffre technique source — PDF 14](/docs/rockchip-mipi-dsi2/assets/cn-p14-figure2.webp)

<!-- Source CN PDF p.14, block 62 -->

##### 8.2.3.2 Eotp {#8232-eotp}

<!-- Source CN PDF p.14, block 63 -->

La spécification DSI V1.0 et antérieure ne supporte pas Eotp. Les dispositifs conformes aux spécifications plus récentes que V1.0 doivent supporter la génération et la détection d'Eotp. La source décrit ici la version DSI RK3588/RK3576 comme V2.0. Pour l'interopérabilité avec les anciens appareils, l'hôte doit pouvoir activer ou désactiver la génération et la détection. En fin de compte, l'opportunité d'activer Eotp dépend du support du panneau.

<!-- Source CN PDF p.14, block 64 -->

Eotp est un court paquet indiquant la fin de la transmission à haut débit sur la liaison de données. Son objectif principal est d’améliorer la robustesse des communications à haut débit ; DSI n'a donc pas besoin d'envoyer Eotp en mode LP.

<!-- Source CN PDF p.15, block 65 -->

Contrairement aux autres paquets DSI, Eotp a un format fixe :

<!-- Source CN PDF p.15, block 66 -->

```text
Data Type = DI [5:0] = 0b001000
Virtual Channel = DI [7:6] = 0b00
Payload Data [15:0] = 0x0F0F
ECC [7:0] = 0x01
```

<!-- Source CN PDF p.15, block 67 -->

Appendissant MIPI_DSI_MODE_EOT_PACKET à dsi, les drapeaux contrôlent si le SoC MIPI DSI TX envoie Eotp en mode haute vitesse. La forme d'onde suivante capture Eotp en mode HSDT.

<!-- Source CN PDF p.15, block 68 -->

![Chiffre technique source — PDF 15](/docs/rockchip-mipi-dsi2/assets/cn-p15-figure1.webp)

<!-- Source CN PDF p.15, block 69 -->

##### 8.2.3.3 BLANK_HS_EN {#8233-blank_hs_en}

<!-- Source CN PDF p.15, block 70 -->

Sur une voie de données, une ligne contient généralement deux intervalles de suppression LP11, comme indiqué ci-dessous.

<!-- Source CN PDF p.15, block 71 -->

![Chiffre technique source — PDF 15](/docs/rockchip-mipi-dsi2/assets/cn-p15-figure2.webp)

<!-- Source CN PDF p.16, block 72 -->

Certains modules d'affichage ou puces de pont MIPI externes ne supportent pas deux intervalles LP-11 pendant Hblank. Appendez BLK_HFP_HS_EN ou BLK_HBP_HS_EN à dsi, les drapeaux de sorte que HFP ou HBP reste en mode haute vitesse.

<!-- Source CN PDF p.16, block 73 -->

![Chiffre technique source — PDF 16](/docs/rockchip-mipi-dsi2/assets/cn-p16-figure1.webp)

<!-- Source CN PDF p.16, block 74 -->

#### 8.2.4 Séquence de mise sous tension du panneau {#824-panel-power-on-sequence}

<!-- Source CN PDF p.16, block 75 -->

![Chiffre technique source — PDF 16](/docs/rockchip-mipi-dsi2/assets/cn-p16-figure2.webp)

<!-- Source CN PDF p.17, block 76 -->

#### 8.2.5 Séquence de mise hors tension du panneau {#825-panel-power-off-sequence}

<!-- Source CN PDF p.17, block 77 -->

![Chiffre technique source — PDF 17](/docs/rockchip-mipi-dsi2/assets/cn-p17-figure1.webp)

<!-- Source CN PDF p.17, block 78 -->

#### 8.2.6 Types de données courants de séquence d'initialisation {#826-common-initialization-sequence-data-types}

<!-- Source CN PDF p.17, block 79 -->

| Type de données | Descriptif | Taille du paquet |
|---|---|---|
| 0x03 | Générique Short WRITE, aucun paramètre | Court |
| 0x13 | Générique Short WRITE, 1 paramètre | Court |
| 0x23 | Générique Short WRITE, 2 paramètres | Court |
| 0x29 | ÉCRIRE long générique | Longue |
| 0x05 | DCS Short WRITE, aucun paramètre | Court |
| 0x15 | DCS Short WRITE, 1 paramètre | Court |
| 0x07 | DCS Short WRITE, 1 paramètre, DSC EN | Court |
| 0x0a | DCS longue écriture, PPS, 128 octets | Longue |

<!-- Source CN PDF p.18, block 80 -->

## 9. Calendrier pour le mode vidéo DSI {#9-timing-for-dsi-video-mode}

<!-- Source CN PDF p.18, block 81 -->

![Chiffre technique source — PDF 18](/docs/rockchip-mipi-dsi2/assets/cn-p18-figure1.webp)

<!-- Source CN PDF p.18, block 82 -->

## 10. Bande passante {#10-bandwidth}

<!-- Source CN PDF p.18, block 83 -->

Le pilote MIPI DSI calcule automatiquement la bande passante pour chaque mode d'exploitation en utilisant les formules suivantes. Pendant le débogage, utiliser la puce à roche, lane-rate dans le noeud DTS dsi pour affiner le résultat. Les unités peuvent être Kbps/Mbps pour D-PHY ou Ksps/Msps pour C-PHY. Les exemples suivants montrent que RK3588 MIPI DSI DPHY peut prendre en charge 4K@60 sans DSC, alors que CPHY dépasse légèrement sa bande passante maximale.

<!-- Source CN PDF p.19, block 84 -->

![Chiffre technique source — PDF 19](/docs/rockchip-mipi-dsi2/assets/cn-p19-figure1.webp)

Transcription modifiable de la figure originale :

| Paramètre | Valeur |
|---|---|
| Résolution | 3840x2160 |
| hact / hfp / hsync / hbp | 3840 / 176 / 88 / 296 |
| vide / vfp / vsync / vbp | 2160 / 8 / 10 / 72 |
| bpp / voies | 24 / 4 |

```text
Htotal = hact + hfp + hsync + hbp = 4400
Vtotal = vact + vfp + vsync + vbp = 2250
Pixel-CLK = Htotal * Vtotal * framerate = 4400 * 2250 * 60
D-PHY Video Burst: BW = Htotal * Vtotal * framerate * BPP * 10 / lanes / 9
= 4400 * 2250 * 60 * 24 * 10 / 4 / 9 = 3.96 Gbps
D-PHY Non Burst Sync Pulse/Event: BW = Htotal * Vtotal * framerate * BPP / lanes
= 4400 * 2250 * 60 * 24 / 4 = 3.57 Gbps
C-PHY Video Burst: BW = Htotal * Vtotal * framerate * BPP * 10 / lanes / 9 / 2.28
= 4450 * 2250 * 60 * 24 * 10 / 3 / 9 / 2.28 = 2.32 Gbps
C-PHY Non Burst Sync Pulse/Event: BW = Htotal * Vtotal * framerate * BPP / lanes / 2.28
= 4450 * 2250 * 60 * 24 / 3 / 2.28 = 2.11 Gbps
```

Les substitutions C-PHY originales utilisent 4450 plutôt que Htotal=4400. Leur unité de résultat est le Gbps, tandis que le texte utilise Gsps pour C-PHY. Les deux divergences sont préservées ; ce ne sont ni des résultats mesurés ni des calculs corrigés.

<!-- Source CN PDF p.19, block 85 -->

## 11. DSC {#11-dsc}

<!-- Source CN PDF p.19, block 86 -->

DSC signifie Display Stream Compresse. Le diagramme suivant montre un système DSC complet fonctionnant en temps réel. Les pixels non compressés entrent dans l'encodeur en ordre raster-scan; son bitstream de sortie traverse le lien d'affichage vers le décodeur en temps réel. Le décodeur reconstitue les pixels vidéo et les envoie au module d'affichage. L'image décodée a le même format de données que l'image entrant dans l'encodeur. RK3588 dispose de deux encodeurs DSC, permettant la transmission de contenu haute résolution à faible bande passante et faible latence et permettant à MIPI DSI de conduire des écrans à haute résolution.

<!-- Source CN PDF p.19, block 87 -->

![Chiffre technique source — PDF 19](/docs/rockchip-mipi-dsi2/assets/cn-p19-figure2.webp)

<!-- Source CN PDF p.19, block 88 -->

### 11.1 Tranche {#111-slice}

<!-- Source CN PDF p.19, block 89 -->

Pour accélérer l'encodage et réduire la distorsion de compression, DSC divise chaque image en tranches codées simultanément. Il peut prendre en charge 1, 2, 4, 8 tranches ou plus. L'unité est tranches/ligne : une ligne signifie une ligne de pixels raster-scan. La largeur et la hauteur des tranches peuvent également varier. Les exemples en haut à droite et en bas à droite ci-dessous contiennent tous deux quatre tranches par ligne, mais l'exemple du haut utilise de longues bandes et l'exemple du bas des rectangles plus courts. La géométrie des tranches dépend du nombre de tranches pris en charge par les implémentations DSC source et récepteur et de leurs taux de compression/décompression. RK3588 DSC0 prend en charge jusqu'à 8 tranches et DSC1 jusqu'à 2 tranches.

<!-- Source CN PDF p.20, block 90 -->

![Chiffre technique source — PDF 20](/docs/rockchip-mipi-dsi2/assets/cn-p20-figure1.webp)

<!-- Source CN PDF p.20, block 91 -->

Pour déterminer si RK3588 DSC supporte une résolution particulière et le nombre de tranches, utilisez les formules suivantes :

<!-- Source CN PDF p.20, block 92 -->

```text
DSC_8K: active_slice_num * slice_width <= 960 * 8
DSC_4K: active_slice_num * slice_width <= 2048 * 2
```

<!-- Source CN PDF p.20, block 93 -->

### 11.2 Codage DSC {#112-dsc-encoding}

<!-- Source CN PDF p.20, block 94 -->

Avant la compression, la source et le récepteur se mettent d'accord sur un nombre de tranches pris en charge et divisent l'image en régions de grille égales. Pour une image 3840x2160, si les deux appareils prennent en charge 8 tranches, elle peut être divisée en quatre colonnes et deux lignes. Si l'encodeur DSC dispose de quatre cœurs de compression parallèles indépendants, les huit tranches affichées à gauche peuvent être organisées en quatre groupes et compressées simultanément, transmettant du contenu 4K avec une faible bande passante et une faible latence.

<!-- Source CN PDF p.20, block 95 -->

![Chiffre technique source — PDF 20](/docs/rockchip-mipi-dsi2/assets/cn-p20-figure2.webp)

<!-- Source CN PDF p.21, block 96 -->

### 11.3 Bande passante DSC {#113-dsc-bandwidth}

<!-- Source CN PDF p.21, block 97 -->

Pour 4Kp60, le tableau suivant compare la bande passante MIPI D/C-PHY avant et après l'activation du DSC. DSC peut réduire la bande passante de la liaison entre un tiers et la moitié des besoins non compressés.

<!-- Source CN PDF p.21, block 98 -->

![Chiffre technique source — PDF 21](/assets/localized/figures/en/74d8e14f53ef9a7f31bf.webp)

Transcription modifiable de la figure originale :

| 3840x2160 / 60 Hz | RVB 24 bits | DSC 8 bits RVB |
|---|---|---|
| Rafale vidéo D-PHY | 3.96 x 4 Gbps | 1.32 x 4 Gbps |
| Rafale vidéo C-PHY | 2,32 x 3 GPS | 0,774 x 3 Gps |

<!-- Source CN PDF p.21, block 99 -->

Les formes d'onde source suivantes ont été mesurées lorsque RK3588 MIPI DSI a conduit un module d'affichage 1440x3120p60, 4 voies avec DSC, en utilisant la bande passante originale et un tiers de cette bande passante respectivement.

<!-- Source CN PDF p.21, block 100 -->

![Chiffre technique source — PDF 21](/docs/rockchip-mipi-dsi2/assets/cn-p21-figure2.webp)

<!-- Source CN PDF p.21, block 101 -->

### 11.4 SPA {#114-pps}

<!-- Source CN PDF p.21, block 102 -->

Le PPS est de 128 octets. Le tableau suivant décrit les renseignements importants requis par le système DSC :

<!-- Source CN PDF p.21, block 103 -->

1\. Version DSC;

<!-- Source CN PDF p.21, block 104 -->

2\. CCP avant compression DSC;

<!-- Source CN PDF p.21, block 105 -->

3\. BPP après compression DSC;

<!-- Source CN PDF p.21, block 106 -->

4\. largeur et hauteur d'entrée d'origine avant compression;

<!-- Source CN PDF p.21, block 107 -->

5\. Largeur et hauteur de tranche DSC.

<!-- Source CN PDF p.22, block 108 -->

![Chiffre technique source — PDF 22](/docs/rockchip-mipi-dsi2/assets/cn-p22-figure1.webp)

Transcription modifiable de la figure originale :

Exemple de PPS : 1600 × 2560, tranche 40. Les données suivantes transcrit tous les champs entièrement visibles et PA1–PA31; les octets PPS suivants absents de la figure source ne sont pas déduits.

| Champ | décembre | Hex |
| --- | --- | --- |
| force_reg_dsc_version_major[3:0] | 1 | 1 |
| force_reg_dsc_version_minor[3:0] | 1 | 1 |
| force_reg_pps_identifier[7:0] | 0 | 00 |
| force_reg_bits_per_component[3:0] | 8 | 8 |
| force_reg_linebuf_depth[3:0] | 9 | 9 |
| force_reg_block_pred_enable | 1 | 1 |
| force_reg_convert_rgb | 1 | 1 |
| force_reg_simple_422 | 0 | 0 |
| force_reg_vbr_enable | 0 | 0 |
| force_reg_bits_per_pixel[9:0] | 128 | 80 |
| force_reg_pic_height[15:0] | 2560 | 0A00 |
| force_reg_pic_width[15:0] | 1600 | 0640 |
| force_reg_slice_height[15:0] | 40 | 28 |
| force_reg_slice_width[15:0] | 1600 | 0640 |
| force_reg_chunk_size[15:0] | 1600 | 0640 |
| force_reg_initial_xmit_delay[9:0] | 512 | 0200 |
| force_reg_initial_dec_delay[15:0] | 1057 | 0421 |
| force_reg_initial_scale_value[5:0] | 32 | 0020 |
| force_reg_scale_inc_interval[15:0] | 1488 | 05D0 |
| force_reg_scale_dec_interval[11:0] | 22 | 0016 |
| force_reg_first_line_bpg_offset[4:0] | 12 | 0C |
| force_reg_nfl_bpg_offset[15:0] | 631 | 0277 |
| force_reg_slice_bpg_offset[15:0] | 218 | 00DA |
| force_reg_initial_offset[15:0] | 6144 | 1800 |
| force_reg_final_offset[15:0] | 4320 | 10E0 |
| force_reg_flatness_min_qp[4:0] | 3 | 03 |
| force_reg_flatness_max_qp[4:0] | 12 | 0C |

| PA | Hex | PPS |
| --- | --- | --- |
| PA1 | 11 | PPS1 |
| PA2 | 00 | PPS2 |
| PA3 | 00 | PPS3 |
| PA4 | 89 | PPS4 |
| PA5 | 30 | PPS5 |
| PA6 | 80 | PPS6 |
| PA7 | 0A | PPS7 |
| PA8 | 00 | PPS8 |
| PA9 | 06 | PPS9 |
| PA10 | 40 | PPS10 |
| PA11 | 00 | PPS11 |
| PA12 | 28 | PPS12 |
| PA13 | 06 | PPS13 |
| PA14 | 40 | PPS14 |
| PA15 | 06 | PPS15 |
| PA16 | 40 | PPS16 |
| PA17 | 02 | PPS17 |
| PA18 | 00 | PPS18 |
| PA19 | 04 | PPS19 |
| PA20 | 21 | PPS20 |
| PA21 | 00 | PPS21 |
| PA22 | 20 | PPS22 |
| PA23 | 05 | PPS23 |
| PA24 | D0 | PPS24 |
| PA25 | 00 | PPS25 |
| PA26 | 16 | PPS26 |
| PA27 | 00 | PPS27 |
| PA28 | 0C | PPS28 |
| PA29 | 02 | PPS29 |
| PA30 | 77 | PPS30 |
| PA31 | 00 | PPS31 |

<!-- Source CN PDF p.22, block 109 -->

### 11.5 Exemples {#115-examples}

<!-- Source CN PDF p.22, block 110 -->

#### 11.5.1 Quand activer DSC {#1151-when-to-enable-dsc}

<!-- Source CN PDF p.22, block 111 -->

Les paramètres de module d'affichage suivants fournis par le client illustrent quand DSC peut être activé dans un projet d'affichage MIPI DSI :

<!-- Source CN PDF p.22, block 112 -->

1\. Le module dispose d'une interface DPHY avec 4 voies de données, prenant en charge jusqu'à 1Gbps/lane;

<!-- Source CN PDF p.22, block 113 -->

2\. Il utilise le mode Video Burst; bande passante originale: 1.866Gbps, RGB 24 bits, 60 images/s;

<!-- Source CN PDF p.22, block 114 -->

3\. Il supporte DSC avec 1 tranche;

<!-- Source CN PDF p.22, block 115 -->

4\. Son taux cible est de 676Mbps/voie.

<!-- Source CN PDF p.23, block 116 -->

![Chiffre technique source — PDF 23](/docs/rockchip-mipi-dsi2/assets/cn-p23-figure1.webp)

Transcription modifiable de la figure originale :

| Paramètre | Valeur |
|---|---|
| Fréquence d'images | 60 Hz |
| Horloge pixel | 84.5 MHz |
| Voie MIPI | 1 port * 4 voies |
| Vitesse MIPI | 676 M sps |
| HSW / HBP / HACT / HFP | 20 / 40 / 1600 / 118 |
| VSW / VBP / VACT / VFP | 4 / 18 / 2560 / 60 |

<!-- Source CN PDF p.23, block 117 -->

#### 11.5.2 Activation du DSC pour MIPI double canal {#1152-enabling-dsc-for-dual-channel-mipi}

<!-- Source CN PDF p.23, block 118 -->

Le diagramme suivant montre le chemin d'affichage dans une conception client utilisant un module d'affichage double MIPI 2560 x 2560p120 avec DSC.

<!-- Source CN PDF p.23, block 119 -->

![Chiffre technique source — PDF 23](/docs/rockchip-mipi-dsi2/assets/cn-p23-figure2.webp)

<!-- Source CN PDF p.24, block 120 -->

## 12. Le Conseil de sécurité Afficher l'itinéraire {#12-display-route}

<!-- Source CN PDF p.24, block 121 -->

![Chiffre technique source — PDF 24](/docs/rockchip-mipi-dsi2/assets/cn-p24-figure1.webp)

<!-- Source CN PDF p.24, block 122 -->

### 12.1 MIPI avec DSC {#121-mipi-with-dsc}

<!-- Source CN PDF p.24, block 123 -->

![Chiffre technique source — PDF 24](/docs/rockchip-mipi-dsi2/assets/cn-p24-figure2.webp)

<!-- Source CN PDF p.25, block 124 -->

### 12.2 MIPI avec contournement DSC {#122-mipi-with-dsc-bypass}

<!-- Source CN PDF p.25, block 125 -->

![Chiffre technique source — PDF 25](/docs/rockchip-mipi-dsi2/assets/cn-p25-figure1.webp)

<!-- Source CN PDF p.25, block 126 -->

### 12.3 Configuration DTS {#123-dts-configuration}

<!-- Source CN PDF p.25, block 127 -->

Exemple : DSI0 attaché à VP3 :

<!-- Source CN PDF p.25, block 128 -->

```text
&dsi0_in_vp2 {
    status = "disabled";
};
&dsi0_in_vp3 {
    status = "okay";
};
```

<!-- Source CN PDF p.25, block 129 -->

Exemple : DSI1 attaché à VP2 :

<!-- Source CN PDF p.25, block 130 -->

```text
&dsi1_in_vp2 {
    status = "okay";
};
&dsi1_in_vp3 {
    status = "disabled";
};
```

<!-- Source CN PDF p.26, block 131 -->

## 13. Logo de démarrage {#13-boot-logo}

<!-- Source CN PDF p.26, block 132 -->

### 13.1 route_dsi0 {#131-route_dsi0}

<!-- Source CN PDF p.26, block 133 -->

Par exemple, vp3->dsi0 ou vp3->dsc0->dsi0 :

<!-- Source CN PDF p.26, block 134 -->

```text
&route_dsi0 {
    status = "okay";
    connect = <&vp3_out_dsi0>;
};
```

<!-- Source CN PDF p.26, block 135 -->

### 13.2 route_dsi1 {#132-route_dsi1}

<!-- Source CN PDF p.26, block 136 -->

Par exemple, vp2->dsi1 ou vp2->dsc1->dsi1 :

<!-- Source CN PDF p.26, block 137 -->

```text
&route_dsi1 {
    status = "okay";
    connect = <&vp2_out_dsi1>;
};
```

<!-- Source CN PDF p.26, block 138 -->

### 13.3 route_dsi0 && route_dsi1 {#133-route_dsi0--route_dsi1}

<!-- Source CN PDF p.26, block 139 -->

Par exemple, (vp3->dsi0 ou vp3->dsc0->dsi0) && (vp2->dsi1 ou vp2->dsc1->dsi1) :

<!-- Source CN PDF p.26, block 140 -->

```text
&route_dsi0 {
    status = "okay";
    connect = <&vp3_out_dsi0>;
};
&route_dsi1 {
    status = "okay";
    connect = <&vp2_out_dsi1>;
};
```

<!-- Source CN PDF p.26, block 141 -->

## 14. DSI HÔTE {#14-dsi-host}

<!-- Source CN PDF p.26, block 142 -->

DSI prend en charge les modes de calcul manuel et automatique. Le pilote est par défaut manuel ; les utilisateurs peuvent choisir le calcul automatique, qui présente les caractéristiques suivantes.

<!-- Source CN PDF p.26, block 143 -->

L'hôte extrait automatiquement toutes les informations nécessaires et les paramètres de synchronisation des interfaces IPI et PPI pour satisfaire le calendrier des images en mode vidéo. Auto-Calcul offre ces avantages:

<!-- Source CN PDF p.27, block 144 -->

Aucun ensemble de registres ne doit être configuré par l'utilisateur.

<!-- Source CN PDF p.27, block 145 -->

Cela simplifie la configuration et réduit le risque de comportement inattendu du contrôleur.

<!-- Source CN PDF p.27, block 146 -->

Il permet aux trames IPI de changer dynamiquement pendant que le contrôleur adapte ses trames de sortie.

<!-- Source CN PDF p.27, block 147 -->

Dans les exemples suivants, les ports relient l'interface d'affichage au panneau. Consultez ce document pour obtenir des détails de configuration :

<!-- Source CN PDF p.27, block 148 -->

```text
Documentation/devicetree/bindings/graph.txt
```

<!-- Source CN PDF p.27, block 149 -->

### 14.1 DSI unique {#141-single-dsi}

<!-- Source CN PDF p.27, block 150 -->

![Chiffre technique source — PDF 27](/docs/rockchip-mipi-dsi2/assets/cn-p27-figure1.webp)

<!-- Source CN PDF p.27, block 151 -->

#### 14.1.1 DSI0 {#1411-dsi0}

<!-- Source CN PDF p.27, block 152 -->

```text
&dsi0 {
    status = "okay";
    //rockchip,lane-rate = <1000>;
    //auto-calculation-mode;
    //disable-hold-mode;
    //support-psr;
    dsi0_panel: panel@0 {
        status = "okay";
        compatible = "simple-panel-dsi";
        ...
        ports {
            #address-cells = <1>;
            #size-cells = <0>;
            port@0 {
                reg = <0>;
                panel_in_dsi: endpoint {
                    remote-endpoint = <&dsi_out_panel>;
                };
            };
        };
    };
    ports {
        #address-cells = <1>;
        #size-cells = <0>;
        port@1 {
            reg = <1>;
            dsi_out_panel: endpoint {
                remote-endpoint = <&panel_in_dsi>;
            };
        };
    };
};
&mipi_dcphy0 {
    status = "okay";
};
```

<!-- Source CN PDF p.28, block 154 -->

#### 14.1.2 DSI1 {#1412-dsi1}

<!-- Source CN PDF p.28, block 155 -->

```text
&dsi1 {
    status = "okay";
    //rockchip,lane-rate = <1000>;
    //auto-calculation-mode;
    //disable-hold-mode;
    //support-psr;
    dsi1_panel: panel@0 {
        status = "okay";
        compatible = "simple-panel-dsi";
        ...
        ports {
            #address-cells = <1>;
            #size-cells = <0>;
            port@0 {
                reg = <0>;
                panel_in_dsi1: endpoint {
                    remote-endpoint = <&dsi1_out_panel>;
                };
            };
        };
    };
    ports {
        #address-cells = <1>;
        #size-cells = <0>;
        port@1 {
            reg = <1>;
            dsi1_out_panel: endpoint {
                remote-endpoint = <&panel_in_dsi1>;
            };
        };
    };
};
&mipi_dcphy1 {
    status = "okay";
};
```

<!-- Source CN PDF p.29, block 157 -->

### 14.2 DSI double canal {#142-dual-channel-dsi}

<!-- Source CN PDF p.29, block 158 -->

MODE1:

<!-- Source CN PDF p.29, block 159 -->

![Chiffre technique source — PDF 29](/docs/rockchip-mipi-dsi2/assets/cn-p29-figure1.webp)

<!-- Source CN PDF p.29, block 160 -->

MODE2:

<!-- Source CN PDF p.29, block 161 -->

![Chiffre technique source — PDF 29](/docs/rockchip-mipi-dsi2/assets/cn-p29-figure2.webp)

<!-- Source CN PDF p.29, block 162 -->

Pour un fonctionnement double canal, notez les propriétés mises en surbrillance : rockchip,dual-channel = `<&dsi1>` et dsi,lanes = `<8>` ; pour un panneau DPHY. Réglez le nombre de voies sur 6 pour un panneau CPHY. Les exemples DTS complets de la source suivent.

<!-- Source CN PDF p.29, block 163 -->

```text
&dsi0 {
    status = "okay";
    rockchip,dual-channel = <&dsi1>;
    //auto-calculation-mode;
    //disable-hold-mode;
    //support-psr;
    dsi0_panel {
        status = "okay";
        compatible = "simple-panel-dsi";
        dsi,lanes = <8>;
        ...
        display-timings {
            native-mode = <&timing0>;
            timing0: timing0 {
                clock-frequency = <260000000>;
                hactive = <1440>;
                vactive = <2560>;
                hfront-porch = <150>;
                hsync-len = <30>;
                hback-porch = <60>;
                vfront-porch = <8>;
                vsync-len = <4>;
                vback-porch = <4>;
                hsync-active = <0>;
                vsync-active = <0>;
                de-active = <0>;
                pixelclk-active = <0>;
            };
        };
        ports {
            #address-cells = <1>;
            #size-cells = <0>;
            port@0 {
                reg = <0>;
                panel_in_dsi0: endpoint {
                    remote-endpoint = <&dsi0_out_panel>;
                };
            };
        };
    };
    ports {
        #address-cells = <1>;
        #size-cells = <0>;
        port@1 {
            reg = <1>;
            dsi0_out_panel: endpoint {
                remote-endpoint = <&panel_in_dsi0>;
            };
        };
    };
};
&dsi1 {
    status = "okay";
};
&mipi_dcphy0 {
    status = "okay";
};
&mipi_dcphy1 {
    status = "okay";
};
```

<!-- Source CN PDF p.31, block 167 -->

### 14.3 DSI double liaison {#143-dual-link-dsi}

<!-- Source CN PDF p.31, block 168 -->

![Chiffre technique source — PDF 31](/docs/rockchip-mipi-dsi2/assets/cn-p31-figure1.webp)

<!-- Source CN PDF p.31, block 169 -->

```text
&dsi0 {
    status = "okay";
    //rockchip,lane-rate = <1000>;
    //auto-calculation-mode;
    //disable-hold-mode;
    //support-psr;
    dsi0_panel: panel@0 {
        status = "okay";
        compatible = "simple-panel-dsi";
        ...
        ports {
            #address-cells = <1>;
            #size-cells = <0>;
            port@0 {
                reg = <0>;
                panel_in_dsi: endpoint {
                    remote-endpoint = <&dsi_out_panel>;
                };
            };
        };
    };
    ports {
        #address-cells = <1>;
        #size-cells = <0>;
        port@1 {
            reg = <1>;
            dsi_out_panel: endpoint {
                remote-endpoint = <&panel_in_dsi>;
            };
        };
    };
};
&dsi1 {
    status = "okay";
    //rockchip,lane-rate = <1000>;
    //auto-calculation-mode;
    //disable-hold-mode;
    //support-psr;
    dsi1_panel: panel@0 {
        status = "okay";
        compatible = "simple-panel-dsi";
        ...
        ports {
            #address-cells = <1>;
            #size-cells = <0>;
            port@0 {
                reg = <0>;
                panel_in_dsi1: endpoint {
                    remote-endpoint = <&dsi1_out_panel>;
                };
            };
        };
    };
    ports {
        #address-cells = <1>;
        #size-cells = <0>;
        port@1 {
            reg = <1>;
            dsi1_out_panel: endpoint {
                remote-endpoint = <&panel_in_dsi1>;
            };
        };
    };
};
&mipi_dcphy0 {
    status = "okay";
};
&mipi_dcphy1 {
    status = "okay";
};
```

<!-- Source CN PDF p.33, block 173 -->

### 14.4 Scénarios d'application DSI {#144-dsi-application-scenarios}

<!-- Source CN PDF p.33, block 174 -->

#### 14.4.1 Conception DSI + SerDer {#1441-dsi--serder-design}

<!-- Source CN PDF p.33, block 175 -->

![Chiffre technique source — PDF 33](/docs/rockchip-mipi-dsi2/assets/cn-p33-figure1.webp)

<!-- Source CN PDF p.33, block 176 -->

#### 14.4.2 Composition multi-affichage {#1442-multi-display-composition}

<!-- Source CN PDF p.33, block 177 -->

![Chiffre technique source — PDF 33](/docs/rockchip-mipi-dsi2/assets/cn-p33-figure2.webp)

<!-- Source CN PDF p.34, block 178 -->

## 15. D-PHY {#15-dc-phy}

<!-- Source CN PDF p.34, block 179 -->

La configuration par défaut utilise D-PHY. Comme expliqué dans la section de configuration du panneau, le réglage suivant sélectionne C-PHY:

<!-- Source CN PDF p.34, block 180 -->

```text
dsi0_panel: panel@0 {
    ...
    phy-c-option;
    ...
};
```

<!-- Source CN PDF p.34, block 181 -->

### 15.1 D-PHY {#151-d-phy}

<!-- Source CN PDF p.34, block 182 -->

![Chiffre technique source — PDF 34](/docs/rockchip-mipi-dsi2/assets/cn-p34-figure1.webp)

<!-- Source CN PDF p.34, block 183 -->

1\. Jusqu'à 4.5 Gbps par voie dans D-PHY;

<!-- Source CN PDF p.34, block 184 -->

2\. Un port D-PHY peut comporter jusqu'à 4 voies, chacune comprenant deux fils différentiels;

<!-- Source CN PDF p.34, block 185 -->

3\. D désigne le chiffre romain 500. Initialement, D-PHY avait un débit de données maximum de 1G (DDR) et une horloge correspondante 500MHz. Les taux D-PHY modernes dépassent ces valeurs, donc D n’a plus cette signification.

<!-- Source CN PDF p.35, block 186 -->

### 15.2 C-PHY {#152-c-phy}

<!-- Source CN PDF p.35, block 187 -->

![Chiffre technique source — PDF 35](/docs/rockchip-mipi-dsi2/assets/cn-p35-figure1.webp)

<!-- Source CN PDF p.35, block 188 -->

1\. Jusqu'à 2,0 g/sps par trio dans C-PHY;

<!-- Source CN PDF p.35, block 189 -->

2\. Un port C-PHY a jusqu'à 3 voies, chacune composée d'un trio à trois fils (la source épele ce -tree-wire-trios);

<!-- Source CN PDF p.35, block 190 -->

3\. C-PHY n'a pas de voie d'horloge séparée; son horloge est intégrée dans le calendrier de communication;

<!-- Source CN PDF p.35, block 191 -->

4\. C signifie Channel-limited : le nombre de canaux est limité à 3. C-PHY dispose de 3 voies, chacune utilisant une transmission à trois fils.

<!-- Source CN PDF p.35, block 192 -->

## 16. Changement de taux de trame dynamique {#16-dynamic-frame-rate-switching}

<!-- Source CN PDF p.35, block 193 -->

MIPI DSI prend en charge la commutation dynamique et transparente du taux de trame, par exemple entre 120fps et 60fps. Pour plus de détails, reportez-vous à Rockchip_RK3588_Developer_Guide_Vsync_Adjust_CN.

<!-- Source CN PDF p.35, block 194 -->

![Chiffre technique source — PDF 35](/docs/rockchip-mipi-dsi2/assets/cn-p35-figure2.webp)

<!-- Source CN PDF p.36, block 195 -->

## 17. PSR {#17-psr}

<!-- Source CN PDF p.36, block 196 -->

Lorsque MIPI DSI fonctionne en mode COMMANDE et que le panneau contient du GRAM, la sortie DSI de l'hôte peut être désactivée lors de l'affichage d'un cadre statique pour réduire la consommation d'énergie. Le panneau continue d'actualiser cette image depuis GRAM. Chaque fois qu'une nouvelle image modifie le contenu affiché, l'hôte doit activer la sortie et actualiser la GRAM du panneau pour mettre à jour l'affichage.

<!-- Source CN PDF p.36, block 197 -->

![Chiffre technique source — PDF 36](/docs/rockchip-mipi-dsi2/assets/cn-p36-figure1.webp)

<!-- Source CN PDF p.36, block 198 -->

## 18. Analyse du protocole {#18-protocol-analysis}

<!-- Source CN PDF p.36, block 199 -->

### 18.1 Définitions des couches DSI {#181-dsi-layer-definitions}

<!-- Source CN PDF p.36, block 200 -->

![Chiffre technique source — PDF 36](/assets/localized/figures/en/de47cf16672255ec1806.webp)

<!-- Source CN PDF p.37, block 201 -->

### 18.2 Option D {#182-d-option}

<!-- Source CN PDF p.37, block 202 -->

#### 18.2.1 États des voies et niveaux de lignes {#1821-lane-states-and-line-levels}

<!-- Source CN PDF p.37, block 203 -->

![Chiffre technique source — PDF 37](/assets/localized/figures/en/a01dafd21e7353037ab2.webp)

<!-- Source CN PDF p.37, block 204 -->

Le tableau suivant répertorie tous les états de voie qui peuvent se produire pendant le fonctionnement normal du DPHY.

<!-- Source CN PDF p.37, block 205 -->

![Chiffre technique source — PDF 37](/docs/rockchip-mipi-dsi2/assets/cn-p37-figure2.webp)

Transcription modifiable de la figure originale :

| État | Ligne Dp | Ligne DN | HS rafale | Contrôle LP | LP Évasion |
|---|---|---|---|---|---|
| HS-0 | HS Faible | HS élevé | Différentiel-0 | N/A (1) | N/A (1) |
| HS-1 | HS élevé | HS Faible | Différentiel-1 | N/A (1) | N/A (1) |
| LP-00 | LP bas | LP bas | N/A | Pont | Espace |
| LP-01 | LP bas | LP élevé | N/A | HS-Rqst | Marque-0 |
| LP-10 | LP élevé | LP bas | N/A | LP-Rqst | Marque-1 |
| LP-11 | LP élevé | LP élevé | N/A | Arrêter | N/A (2) |

(1) Pendant la transmission à grande vitesse, les récepteurs de faible puissance observent LP-00. (2) LP-11 pendant le mode Escape ramène la ligne à l'arrêt (mode de contrôle LP-11).

<!-- Source CN PDF p.38, block 206 -->

#### 18.2.2 Diagramme de flux de fonctionnement global {#1822-global-operation-flow-diagram}

<!-- Source CN PDF p.38, block 207 -->

![Chiffre technique source — PDF 38](/docs/rockchip-mipi-dsi2/assets/cn-p38-figure1.webp)

<!-- Source CN PDF p.38, block 208 -->

Une voie de données DSI peut entrer dans les trois modes suivants :

<!-- Source CN PDF p.38, block 209 -->

1\. Mode d'évasion (seulement Dp0/Dn0 fonctionne dans ce mode);

<!-- Source CN PDF p.38, block 210 -->

2\. Demande de redressement d'autobus (seulement Dp0/Dn0 fonctionne dans ce mode);

<!-- Source CN PDF p.38, block 211 -->

3\. Transmission de données à grande vitesse.

<!-- Source CN PDF p.38, block 212 -->

Ces modes et leurs séquences d'entrée sont définis ci-dessous.

<!-- Source CN PDF p.38, block 213 -->

![Chiffre technique source — PDF 38](/docs/rockchip-mipi-dsi2/assets/cn-p38-figure2.webp)

Transcription modifiable de la figure originale :

| Mode | Entrée | Quitter |
|---|---|---|
| Mode Évasion | LP-11 → LP-10 → LP-00 → LP-01 → LP-00 | LP-00 → LP-10 → LP-11 (Marque-1) |
| Transmission de données à grande vitesse | LP-11 → LP-01 → LP-00 → HS-0 | (HS-0 ou HS-1) → LP-11 |
| Demande de rotation d'autobus | LP-11 → LP-10 → LP-00 → LP-10 → LP-00 | Salut-Z |

<!-- Source CN PDF p.38, block 214 -->

##### 18.2.2.1 Modes d'échappement {#18221-escape-modes}

<!-- Source CN PDF p.38, block 215 -->

Alors que les voies de données fonctionnent en mode LP, la voie de données 0 est utilisée pour le mode Échap. Il entre en mode Échap par LP-11->LP-10->LP-00->LP-01->LP-00 et sort par LP-00->LP-10->LP-11.

<!-- Source CN PDF p.39, block 216 -->

![Figure technique source — PDF 39](/docs/rockchip-mipi-dsi2/assets/cn-p39-figure1.webp)

<!-- Source CN PDF p.39, block 217 -->

###### 18.2.2.1.1 Commandes d'échappement {#182211-escape-commands}

<!-- Source CN PDF p.39, block 218 -->

Une fois que la voie de données entre en mode Échapper, l'émetteur envoie une commande d'échappement de 8 bits indiquant l'action demandée. Les commandes sont répertoriées ci-dessous.

<!-- Source CN PDF p.39, block 219 -->

![Figure technique source — PDF 39](/docs/rockchip-mipi-dsi2/assets/cn-p39-figure2.webp)

Transcription modifiable de la figure originale :

| Commande d'échappement | Tapez | Premier → dernier bit transmis | Dn | D0 |
|---|---|---|---|---|
| Transmission de données à faible consommation | Mode | 1110 0001 b | - | X |
| Mode consommation ultra faible | Mode | 0001 1110 b | X | X |
| Indéfini-1 (1) | Mode | 1001 1111 b | - | - |
| Indéfini-2 (1) | Mode | 1101 1110 b | - | - |
| Réinitialisation des applications à distance | Déclencheur | 0110 0010 b | - | X |
| Reconnaître | Déclencheur | 0010 0001 b | - | X |
| Inconnu-5 (1) | Déclencheur | 1010 0000 b | - | - |

(1) Cette commande Escape n'est pas implémentée sur le module d'affichage. n = 1 ; X = pris en charge ; -=non pris en charge.

<!-- Source CN PDF p.39, block 220 -->

###### 18.2.2.1.2 LPDT {#182212-lpdt}

<!-- Source CN PDF p.39, block 221 -->

Une fois que la voie est passée en mode Escape et a envoyé la séquence de transmission de données à faible consommation (LPDT) au module d'affichage, le SoC MIPI DSI TX peut envoyer des données en mode LPDT. C'est généralement ainsi que les séquences d'initialisation sont téléchargées sur les modules d'affichage MIPI.

<!-- Source CN PDF p.40, block 222 -->

![Chiffre technique source — PDF 40](/docs/rockchip-mipi-dsi2/assets/cn-p40-figure1.webp)

<!-- Source CN PDF p.40, block 223 -->

La capture d'oscilloscope suivante montre LPDT.

<!-- Source CN PDF p.40, block 224 -->

![Chiffre technique source — PDF 40](/docs/rockchip-mipi-dsi2/assets/cn-p40-figure2.webp)

<!-- Source CN PDF p.41, block 225 -->

###### 18.2.2.1.3 ULPS {#182213-ulps}

<!-- Source CN PDF p.41, block 226 -->

![Chiffre technique source — PDF 41](/docs/rockchip-mipi-dsi2/assets/cn-p41-figure1.webp)

<!-- Source CN PDF p.41, block 227 -->

##### 18.2.2.2 HSDT {#18222-hsdt}

<!-- Source CN PDF p.41, block 228 -->

Lorsque la voie d'horloge DPHY fonctionne en mode horloge à grande vitesse, le module d'affichage peut entrer dans la transmission de données à grande vitesse. Toutes les voies de données entrent simultanément dans ce mode, mais ne doivent pas le quitter simultanément. La séquence d'entrée est:

<!-- Source CN PDF p.41, block 229 -->

LP-11 -> LP-01 -> LP-00 -> HS-0 -> SoT(0001_1101).

<!-- Source CN PDF p.41, block 230 -->

```text
1. Start: LP-11
2. HS-Request: LP-01
3. HS-Settle: LP-00 -> HS-0 (RX: Lane Termination Enable)
4. Rx Synchronization: SoT(0001_1101)
5. End: High-Speed Data Transmission (HSDT) - Ready to receive High-Speed Data Load
```

<!-- Source CN PDF p.41, block 231 -->

Pour quitter la transmission de données à grande vitesse, inversez l'état différentiel immédiatement après la dernière donnée de charge utile et maintenez cet état pour Ths-trail.

<!-- Source CN PDF p.41, block 232 -->

![Chiffre technique source — PDF 41](/docs/rockchip-mipi-dsi2/assets/cn-p41-figure2.webp)

<!-- Source CN PDF p.41, block 233 -->

La capture d'oscilloscope suivante montre HSDT.

<!-- Source CN PDF p.42, block 234 -->

![Chiffre technique source — PDF 42](/docs/rockchip-mipi-dsi2/assets/cn-p42-figure1.webp)

<!-- Source CN PDF p.42, block 235 -->

##### 18.2.2.3 BTA {#18223-bta}

<!-- Source CN PDF p.42, block 236 -->

Pour obtenir des informations du module d'affichage, la première voie de données SoC DPHY effectue une rotation du bus. La procédure est indiquée ci-dessous.

<!-- Source CN PDF p.42, block 237 -->

![Chiffre technique source — PDF 42](/docs/rockchip-mipi-dsi2/assets/cn-p42-figure2.webp)

Transcription modifiable de la figure originale :

Procédure BTA : le MCU démarre à LP-11 et demande un retournement avec LP-11 → LP-10 → LP-00 → LP-10 → LP-00. Il attend que le module pilote D0P/N, puis arrête de parcourir ces voies (High-Z). Le module entre dans Stop via LP-00 → LP-10 → LP-11.

<!-- Source CN PDF p.42, block 238 -->

La capture d'oscilloscope suivante montre BTA lors de la lecture à partir du module d'affichage pendant HSDT.

<!-- Source CN PDF p.43, block 239 -->

![Chiffre technique source — PDF 43](/docs/rockchip-mipi-dsi2/assets/cn-p43-figure1.webp)

<!-- Source CN PDF p.43, block 240 -->

#### 18.2.3 Politique endian {#1823-endian-policy}

<!-- Source CN PDF p.43, block 241 -->

Dans la transmission de données LP et HS, les données sont regroupées en paquets longs et courts et envoyées au module d'affichage.

<!-- Source CN PDF p.43, block 242 -->

##### 18.2.3.1 SPa {#18231-spa}

<!-- Source CN PDF p.43, block 243 -->

![Chiffre technique source — PDF 43](/docs/rockchip-mipi-dsi2/assets/cn-p43-figure2.webp)

<!-- Source CN PDF p.43, block 244 -->

Exemple :

<!-- Source CN PDF p.43, block 245 -->

![Chiffre technique source — PDF 43](/docs/rockchip-mipi-dsi2/assets/cn-p43-figure3.webp)

<!-- Source CN PDF p.44, block 246 -->

###### 18.2.3.1.1 LPDT-SPa {#182311-lpdt-spa}

<!-- Source CN PDF p.44, block 247 -->

La capture d'oscilloscope suivante montre le SPa ci-dessus envoyé au module d'affichage en mode LPDT.

<!-- Source CN PDF p.44, block 248 -->

![Chiffre technique source — PDF 44](/docs/rockchip-mipi-dsi2/assets/cn-p44-figure1.webp)

<!-- Source CN PDF p.44, block 249 -->

###### 18.2.3.1.2 HSDT-SPa {#182312-hsdt-spa}

<!-- Source CN PDF p.44, block 250 -->

La capture d'oscilloscope suivante montre le SPa ci-dessus envoyé au module d'affichage en mode HSDT.

<!-- Source CN PDF p.44, block 251 -->

![Chiffre technique source — PDF 44](/docs/rockchip-mipi-dsi2/assets/cn-p44-figure2.webp)

<!-- Source CN PDF p.45, block 252 -->

##### 18.2.3.2 LPa {#18232-lpa}

<!-- Source CN PDF p.45, block 253 -->

![Chiffre technique source — PDF 45](/docs/rockchip-mipi-dsi2/assets/cn-p45-figure1.webp)

<!-- Source CN PDF p.45, block 254 -->

Exemple :

<!-- Source CN PDF p.45, block 255 -->

![Chiffre technique source — PDF 45](/docs/rockchip-mipi-dsi2/assets/cn-p45-figure2.webp)

<!-- Source CN PDF p.46, block 256 -->

###### 18.2.3.2.1 LPDT-LPa {#182321-lpdt-lpa}

<!-- Source CN PDF p.46, block 257 -->

La capture d'oscilloscope suivante montre le LPa ci-dessus envoyé au module d'affichage en mode LPDT.

<!-- Source CN PDF p.46, block 258 -->

![Chiffre technique source — PDF 46](/docs/rockchip-mipi-dsi2/assets/cn-p46-figure1.webp)

<!-- Source CN PDF p.46, block 259 -->

###### 18.2.3.2.2 HSDT-LPa {#182322-hsdt-lpa}

<!-- Source CN PDF p.46, block 260 -->

La capture d'oscilloscope suivante montre le LPa ci-dessus envoyé au module d'affichage en mode HSDT.

<!-- Source CN PDF p.46, block 261 -->

![Chiffre technique source — PDF 46](/docs/rockchip-mipi-dsi2/assets/cn-p46-figure2.webp)

<!-- Source CN PDF p.46, block 262 -->

##### 18.2.3.3 DI {#18233-di}

<!-- Source CN PDF p.46, block 263 -->

SPa et LPa contiennent toutes deux l'identification de données (DI), qui détermine si un paquet est long ou court. DI appartient à l'en-tête du paquet et se compose de deux parties:

<!-- Source CN PDF p.47, block 264 -->

![Chiffre technique source — PDF 47](/docs/rockchip-mipi-dsi2/assets/cn-p47-figure1.webp)

Transcription modifiable de la figure originale :

| Champ DI | Morceaux | Largeur |
|---|---|---|
| VC (canal virtuel) | DI[7:6] | 2 |
| DT (type de données) | DI[5:0] | 6 |

<!-- Source CN PDF p.47, block 265 -->

La plupart des types de données actuellement définis par le protocole MIPI sont répertoriés ci-dessous.

<!-- Source CN PDF p.48, block 266 -->

![Chiffre technique source — PDF 48](/docs/rockchip-mipi-dsi2/assets/cn-p48-figure1.webp)

Transcription modifiable de la figure originale :

| Type de données (hexadécimal) | Binaire | Descriptif | Taille du paquet |
| --- | --- | --- | --- |
| 0x01 | 00 0001 | Événement de synchronisation : V Démarrage de la synchronisation | Court |
| 0x11 | 01 0001 | Événement de synchronisation : V Fin de la synchronisation | Court |
| 0x21 | 10 0001 | Événement de synchronisation : H Démarrage de la synchronisation | Court |
| 0x31 | 11 0001 | Événement de synchronisation : H Fin de la synchronisation | Court |
| 0x07 | 00 0111 | Commande du mode de compression | Court |
| 0x08 | 00 1000 | Fin de paquet de transmission (EoTp) | Court |
| 0x02 | 00 0010 | Commande de désactivation du mode couleur (CM) | Court |
| 0x12 | 01 0010 | Mode couleur (CM) sur commande | Court |
| 0x22 | 10 0010 | Arrêter la commande périphérique | Court |
| 0x32 | 11 0010 | Activer la commande périphérique | Court |
| 0x03 | 00 0011 | Générique Short WRITE, aucun paramètre | Court |
| 0x13 | 01 0011 | Générique Short WRITE, 1 paramètre | Court |
| 0x23 | 10 0011 | Générique Short WRITE, 2 paramètres | Court |
| 0x04 | 00 0100 | READ générique, aucun paramètre | Court |
| 0x14 | 01 0100 | READ générique, 1 paramètre | Court |
| 0x24 | 10 0100 | READ générique, 2 paramètres | Court |
| 0x05 | 00 0101 | DCS Short WRITE, aucun paramètre | Court |
| 0x15 | 01 0101 | DCS Short WRITE, 1 paramètre | Court |
| 0x06 | 00 0110 | DCS READ, aucun paramètre | Court |
| 0x16 | 01 0110 | Exécuter la file d'attente | Court |
| 0x37 | 11 0111 | Définir la taille maximale du paquet de retour | Court |
| 0x27 | 10 0111 | Commande du mode de brouillage | Court |
| 0x09 | 00 1001 | Paquet nul, aucune donnée | Longue |
| 0x19 | 01 1001 | Paquet masqué, aucune donnée | Longue |
| 0x29 | 10 1001 | Écriture longue générique | Longue |
| 0x39 | 11 1001 | Paquet de commande DCS Write/write_LUT | Longue |
| 0x0A | 00 1010 | Ensemble de paramètres d'image | Longue |
| 0x0B | 00 1011 | Flux de pixels compressé | Longue |
| 0x0C | 00 1100 | Flux de pixels faiblement compacté, YCbCr 20 bits, format 4:2:2 | Longue |

<!-- Source CN PDF p.49, block 267 -->

#### 18.2.4 Synchronisation de l'interface en mode vidéo {#1824-video-mode-interface-timing}

<!-- Source CN PDF p.49, block 268 -->

##### 18.2.4.1 Synchronisation de l'affichage vertical (mode vidéo) {#18241-vertical-display-timing-video-mode}

<!-- Source CN PDF p.49, block 269 -->

![Chiffre technique source — PDF 49](/docs/rockchip-mipi-dsi2/assets/cn-p49-figure1.webp)

<!-- Source CN PDF p.49, block 270 -->

##### 18.2.4.2 Synchronisation de l'affichage horizontal (mode vidéo) {#18242-horizontal-display-timing-video-mode}

<!-- Source CN PDF p.49, block 271 -->

![Chiffre technique source — PDF 49](/docs/rockchip-mipi-dsi2/assets/cn-p49-figure2.webp)

<!-- Source CN PDF p.50, block 272 -->

##### 18.2.4.3 Mode sans rafale avec impulsions de synchronisation {#18243-non-burst-mode-with-sync-pulses}

<!-- Source CN PDF p.50, block 273 -->

![Chiffre technique source — PDF 50](/docs/rockchip-mipi-dsi2/assets/cn-p50-figure1.webp)

<!-- Source CN PDF p.50, block 274 -->

La capture d'oscilloscope suivante montre le fonctionnement d'impulsion de synchronisation sans rafale.

<!-- Source CN PDF p.50, block 275 -->

![Chiffre technique source — PDF 50](/docs/rockchip-mipi-dsi2/assets/cn-p50-figure2.webp)

<!-- Source CN PDF p.51, block 276 -->

##### 18.2.4.4 Mode rafale {#18244-burst-mode}

<!-- Source CN PDF p.51, block 277 -->

![Chiffre technique source — PDF 51](/docs/rockchip-mipi-dsi2/assets/cn-p51-figure1.webp)

<!-- Source CN PDF p.51, block 278 -->

La capture d'oscilloscope suivante montre le fonctionnement de la rafale vidéo.

<!-- Source CN PDF p.51, block 279 -->

![Chiffre technique source — PDF 51](/docs/rockchip-mipi-dsi2/assets/cn-p51-figure2.webp)

<!-- Source CN PDF p.52, block 280 -->

## 19. Questions communes {#19-common-issues}

<!-- Source CN PDF p.52, block 281 -->

### 19.1 Inspection des informations de synchronisation et de connecteur de VOP {#191-inspecting-vop-timing-and-connector-information}

<!-- Source CN PDF p.52, block 282 -->

```text
console:/ # cat /d/dri/0/summary
Video Port0: DISABLED
Video Port1: DISABLED
Video Port2: DISABLED
Video Port3: ACTIVE
    Connector: DSI-2
        bus_format[100a]: RGB888_1X24
        overlay_mode[0] output_mode[0] color_space[0]
    Display mode: 1080x1920p60
        clk[132000] real_clk[132000] type[48] flag[a]
        H: 1080 1095 1099 1129
        V: 1920 1935 1937 1952
    Cluster3-win0: ACTIVE
        win_id: 6
        format: AB24 little-endian (0x34324241) SDR[0] color_space[0] glb_alpha[0xff]
        rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
        csc: y2r[0] r2y[0] csc mode[0]
        zpos: 0
        src: pos[0, 0] rect[1080 x 1920]
        dst: pos[0, 0] rect[1080 x 1920]
        buf[0]: addr: 0x000000000376e000 pitch: 4352 offset: 0
```

<!-- Source CN PDF p.52, block 283 -->

### 19.2 Inspection de l'arbre d'horloge DSI2 {#192-inspecting-the-dsi2-clock-tree}

<!-- Source CN PDF p.52, block 284 -->

Lorsque MIPI fonctionne sans DSC, son interface transfère 4 pixels par cycle d'horloge. Les horloges doivent satisfaire:

<!-- Source CN PDF p.52, block 285 -->

video_timing_pixel_rate / 4 = mipi_pixel_clock × K = dclk_out × K = dclk_core

<!-- Source CN PDF p.52, block 286 -->

Lorsque MIPI fonctionne avec DSC, les horloges doivent satisfaire :

<!-- Source CN PDF p.52, block 287 -->

mipi_pixel_clock = cds_clk / 2

<!-- Source CN PDF p.52, block 288 -->

Remarque : K = 1 par défaut ; K = 2 pour le mode d'affichage MIPI double canal.

<!-- Source CN PDF p.52, block 289 -->

```text
console:/ # cat /d/clk/clk_summary | grep vop
    clk_vop_pmu 0 0 0 24000000 0 0 50000
          dclk_vop3 1 2 0 33000000 0 0 50000
          dclk_vop1_src 0 1 0 594000000 0 0 50000
             dclk_vop1 0 1 0 594000000 0 0 50000
          dclk_vop0_src 0 1 0 594000000 0 0 50000
             dclk_vop0 0 1 0 594000000 0 0 50000
             aclk_vop_low_root 1 1 0 396000000 0 0 50000
             hclk_vop_root 2 4 0 198000000 0 0 50000
                hclk_vop 1 3 0 198000000 0 0 50000
          aclk_vop_root 1 1 0 500000000 0 0 50000
             aclk_vop_doby 0 0 0 500000000 0 0 50000
             aclk_vop_sub_src 1 1 0 500000000 0 0 50000
                aclk_vop 1 4 0 500000000 0 0 50000
             pclk_vop_root 3 5 0 100000000 0 0 50000
          dclk_vop2_src 1 1 0 148500000 0 0 50000
             dclk_vop2 1 2 0 148500000 0 0 50000
console:/ # cat /d/clk/clk_summary | grep dsi
                pclk_dsihost1 1 2 0 100000000 0 0 50000
                pclk_dsihost0 1 2 0 100000000 0 0 50000
    clk_dsihost1 1 2 0 351000000 0 0 50000
    clk_dsihost0 1 2 0 351000000 0 0 50000
console:/ # cat /d/clk/clk_summary | grep mipi
          mipi1_clk_src 0 0 0 33000000 0 0 50000
             mipi1_pixclk 0 0 0 33000000 0 0 50000
          mipi0_clk_src 0 0 0 148500000 0 0 50000
             mipi0_pixclk 0 0 0 148500000 0 0 50000
    clk_usbdpphy_mipidcpphy_ref 5 5 0 24000000 0 0 50000
    clk_mipi_camaraout_m4 0 0 0 24000000 0 0 50000
    clk_mipi_camaraout_m3 0 0 0 24000000 0 0 50000
    clk_mipi_camaraout_m2 0 0 0 24000000 0 0 50000
    clk_mipi_camaraout_m0 0 0 0 24000000 0 0 50000
          clk_mipi_camaraout_m1 0 0 0 37125000 0 0 50000
                pclk_mipi_dcphy1 1 1 0 100000000 0 0 50000
                pclk_mipi_dcphy0 1 1 0 100000000 0 0 50000
console:/ #
```

<!-- Source CN PDF p.53, block 291 -->

### 19.3 Inspection du débit de voie DSI configuré {#193-inspecting-the-configured-dsi-lane-rate}

<!-- Source CN PDF p.53, block 292 -->

Il y a deux façons de spécifier le taux de voie DSI. L'un est le calcul automatique du pilote:

<!-- Source CN PDF p.53, block 293 -->

```text
dmesg | grep dsi
[ 77.369812] dw-mipi-dsi2 fde20000.dsi: [drm:dw_mipi_dsi2_encoder_enable] final DSI-Link
bandwidth: 879 x 4 Mbps
```

<!-- Source CN PDF p.53, block 294 -->

L'autre consiste à le spécifier manuellement avec cette propriété :

<!-- Source CN PDF p.53, block 295 -->

```text
&dsi0 {
    ...
    rockchip,lane-rate = <1000>;
    ...
}
```

<!-- Source CN PDF p.54, block 296 -->

### 19.4 MIPI DSI2 HOST n'a pas de fonction de barre de couleur interne; utilisez des barres de couleur VOP2 avec ces commandes {#194-mipi-dsi2-host-has-no-internal-color-bar-function-use-vop2-color-bars-with-these-commands}

<!-- Source CN PDF p.54, block 297 -->

Sélectionnez la commande appropriée pour l'itinéraire d'affichage :

<!-- Source CN PDF p.54, block 298 -->

#### 19.4.1 RK3588 {#1941-rk3588}

<!-- Source CN PDF p.54, block 299 -->

```text
vp0:
io -4 0xfdd90c08 0x1 && io -4 0xfdd90000 0xffffffff
vp1:
io -4 0xfdd90d08 0x1 && io -4 0xfdd90000 0xffffffff
vp2:
io -4 0xfdd90e08 0x1 && io -4 0xfdd90000 0xffffffff
vp3:
io -4 0xfdd90f08 0x1 && io -4 0xfdd90000 0xffffffff
```

<!-- Source CN PDF p.54, block 300 -->

#### 19.4.2 RK3576 {#1942-rk3576}

<!-- Source CN PDF p.54, block 301 -->

```text
vp0:
io -4 0x27d00c08 0x1 && io -4 0x27d00000 0xffffffff
vp1:
io -4 0x27d00d08 0x1 && io -4 0x27d00000 0xffffffff
vp2:
io -4 0x27d00e08 0x1 && io -4 0x27d00000 0xffffffff
```

<!-- Source CN PDF p.54, block 302 -->

### 19.5 Vérification de la communication MIPI DSI2–panel lorsque la sortie de l'affichage est anormale {#195-checking-mipi-dsi2panel-communication-when-display-output-is-abnormal}

<!-- Source CN PDF p.54, block 303 -->

U-Boot :

<!-- Source CN PDF p.54, block 304 -->

```text
--- a/drivers/video/drm/rockchip_panel.c
+++ b/drivers/video/drm/rockchip_panel.c
@@ -260,6 +260,7 @@ static void panel_simple_prepare(struct rockchip_panel *panel)
    struct rockchip_panel_priv *priv = dev_get_priv(panel->dev);
    struct mipi_dsi_device *dsi = dev_get_parent_platdata(panel->dev);
    int ret;
+ u8 mode;
    if (priv->prepared)
        return;
@@ -285,6 +286,8 @@ static void panel_simple_prepare(struct rockchip_panel *panel)
    if (plat->delay.init)
        mdelay(plat->delay.init);
+ mipi_dsi_dcs_get_power_mode(dsi, &mode);
+ printf("===>mode: 0x%x\n", mode);
    if (plat->on_cmds) {
        if (priv->cmd_type == CMD_TYPE_SPI)
            ret = rockchip_panel_send_spi_cmds(panel->state,
@@ -298,6 +301,8 @@ static void panel_simple_prepare(struct rockchip_panel *panel)
            printf("failed to send on cmds: %d\n", ret);
    }
+ mipi_dsi_dcs_get_power_mode(dsi, &mode);
+ printf("===>mode: 0x%x\n", mode);
    priv->prepared = true;
 }
```

<!-- Source CN PDF p.55, block 306 -->

Noyau :

<!-- Source CN PDF p.55, block 307 -->

```text
--- a/drivers/gpu/drm/panel/panel-simple.c
+++ b/drivers/gpu/drm/panel/panel-simple.c
@@ -506,6 +506,7 @@ static int panel_simple_prepare(struct drm_panel *panel)
    unsigned int delay;
    int err;
    int hpd_asserted;
+ u8 mode;
    if (p->prepared)
        return 0;
@@ -554,6 +555,8 @@ static int panel_simple_prepare(struct drm_panel *panel)
        }
    }
+ mipi_dsi_dcs_get_power_mode(p->dsi, &mode);
+ printk("===>mode: 0x%x\n", mode);
    if (p->desc->init_seq)
        if (p->dsi)
            panel_simple_xfer_dsi_cmd_seq(p, p->desc->init_seq);
@@ -561,6 +564,9 @@ static int panel_simple_prepare(struct drm_panel *panel)
    if (p->desc->delay.init)
        msleep(p->desc->delay.init);
+ mipi_dsi_dcs_get_power_mode(p->dsi, &mode);
+ printk("===>mode: 0x%x\n", mode);
+
    p->prepared = true;
    return 0;
```

<!-- Source CN PDF p.55, block 308 -->

La communication normale produit les messages suivants. Sinon, vérifiez le calendrier du panneau et assurez-vous qu'il est prêt :

<!-- Source CN PDF p.56, block 309 -->

```text
===> mode: 0x8
===> mode: 0x9c
```

<!-- Source CN PDF p.56, block 310 -->

#### 19.5.1 Deux formes d'onde de lecture get_power_mode {#1951-two-get_power_mode-readback-waveforms}

<!-- Source CN PDF p.56, block 311 -->

##### 19.5.1.1 Réponse normale du panneau 0x08 (0x11 et 0x29 non envoyés) {#19511-normal-panel-response-0x08-0x11-and-0x29-not-sent}

<!-- Source CN PDF p.56, block 312 -->

![Chiffre technique source — PDF 56](/docs/rockchip-mipi-dsi2/assets/cn-p56-figure1.webp)

<!-- Source CN PDF p.57, block 313 -->

##### 19.5.1.2 Réponse normale du panneau 0x9c (0x11 et 0x29 déjà envoyés) {#19512-normal-panel-response-0x9c-0x11-and-0x29-already-sent}

<!-- Source CN PDF p.57, block 314 -->

![Chiffre technique source — PDF 57](/docs/rockchip-mipi-dsi2/assets/cn-p57-figure1.webp)

<!-- Source CN PDF p.57, block 315 -->

### 19.6 Le pilote DRM ne se lie pas {#196-drm-driver-does-not-bind}

<!-- Source CN PDF p.57, block 316 -->

Utilisez cette commande pour vérifier si un composant n'a pas réussi à se lier. Par exemple, un DP PHY désactivé peut empêcher DP de se lier :

<!-- Source CN PDF p.57, block 317 -->

```text
/sys/kernel/debug/device_component/display-subsystem <
master name status
-------------------------------------------------------------
display-subsystem bound
device name status
-------------------------------------------------------------
fdd90000.vop bound
fde20000.dsi bound
fde30000.dsi bound
fde50000.dp bound
```

<!-- Source CN PDF p.57, block 318 -->

### 19.7 Défaillance de la sonde du pilote de rétroéclairage {#197-backlight-driver-probe-failure}

<!-- Source CN PDF p.57, block 319 -->

```text
console:/ # dmesg | grep backlight
[ 3.164274] pwm-backlight: probe of backlight failed with error -16
```

<!-- Source CN PDF p.58, block 320 -->

### 19.8 Configuration de TE pour un module d'affichage en mode commande {#198-configuring-te-for-a-command-mode-display-module}

<!-- Source CN PDF p.58, block 321 -->

Pour éviter le déchirement, le taux de rafraîchissement du contrôleur d'affichage doit correspondre au taux auquel le module d'affichage lit les images de GRAM. RK3588 et RK3576 ne prennent en charge que les retours TE externes du module d'affichage.

<!-- Source CN PDF p.58, block 322 -->

#### 19.8.1 Matériel TE {#1981-hardware-te}

<!-- Source CN PDF p.58, block 323 -->

MIPI DSI possède des broches dédiées qui peuvent être multiplexées en tant que TE.

<!-- Source CN PDF p.58, block 324 -->

```text
&dsi0 {
    ...
    /* 显示模组TE信号连接到MIPI_TE0 */
    pinctrl-names = "default";
    pinctrl-0 = <&mipi_te0>;
    ...
};
&dsi1 {
    ...
    /* 显示模组TE信号连接到MIPI_TE1，only RK3588 support dsi1 */
    pinctrl-names = "default";
    pinctrl-0 = <&mipi_te1>;
    ...
};
```

<!-- Source CN PDF p.58, block 325 -->

#### 19.8.2 Logiciel TE {#1982-software-te}

<!-- Source CN PDF p.58, block 326 -->

Si la broche matérielle TE est utilisée pour une autre fonction, un autre GPIO libre peut servir d'entrée et notifier le système d'affichage des interruptions TE.

<!-- Source CN PDF p.58, block 327 -->

```text
&dsi0 {
    status = "okay";
    te-gpios = <&gpio0 RK_PC4 GPIO_ACTIVE_LOW>;
    pinctrl-names = "default";
    pinctrl-0 = <&lcd_te_gpio>;
};
```

<!-- Source CN PDF p.58, block 328 -->

La capture suivante montre le taux de champ de données MIPI DSI correspondant à la fréquence TE du module d'affichage :

<!-- Source CN PDF p.59, block 329 -->

![Chiffre technique source — PDF 59](/docs/rockchip-mipi-dsi2/assets/cn-p59-figure1.webp)

<!-- Source CN PDF p.59, block 330 -->

### 19.9 Inversion de l'ordre maître/esclave pour MIPI double canal {#199-reversing-masterslave-order-for-dual-channel-mipi}

<!-- Source CN PDF p.59, block 331 -->

Si les deux ports MIPI sont inversés dans la conception matérielle, corrigez leur ordre dans le logiciel avec cette configuration :

<!-- Source CN PDF p.59, block 332 -->

```text
&dsi0 {
    ...
    rockchip,data-swap;
    rockchip,dual-channel = <&dsi1>;
    ...
};
&dsi1 {
    status = "okay";
};
```

<!-- Source CN PDF p.59, block 333 -->

### 19.10 Nœuds de débogage {#1910-debug-nodes}

<!-- Source CN PDF p.59, block 334 -->

Les essais MIPI DSI peuvent nécessiter un réglage du signal. Les chemins de débogage-node pertinents sont:

<!-- Source CN PDF p.59, block 335 -->

```text
dcphy0：
cd /sys/devices/platform/feda0000.phy/
dcphy1：
cd /sys/devices/platform/fedb0000.phy/
```

<!-- Source CN PDF p.60, block 336 -->

#### 19.10.1 Mise à jour {#19101-patch}

<!-- Source CN PDF p.60, block 337 -->

```diff
diff --git a/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.c b/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.c
index cd6b615228d9..26bb1d030d08 100644
--- a/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.c
+++ b/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.c
@@ -219,6 +219,25 @@
 #define RX_S0D3_DESKEW_CON4 (0xF50)
 #define RX_S0D3_ADI_STAT0 (0XFEC)
 #define MIPI_DCPHY_MAX_REGISGER RX_S0D3_ADI_STAT0
+#define REG_400M_MASK GENMASK(6, 4)
+#define REG_400M(x) UPDATE(x, 6, 4)
+#define REG_645M_MASK GENMASK(2, 0)
+#define REG_645M(x) UPDATE(x, 2, 0)
+
+#define BIAS_CON4 0x0010
+#define I_MUX_SEL_MASK GENMASK(6, 5)
+#define I_MUX_SEL(x) UPDATE(x, 6, 5)
+#define CAP_PEAKING_MASK GENMASK(14, 8)
+#define RES_UP_MASK GENMASK(7, 4)
+#define RES_UP(x) UPDATE(x, 7, 4)
+#define RES_DN_MASK GENMASK(3, 0)
+#define RES_DN(x) UPDATE(x, 3, 0)
+#define T_HS_ZERO_MASK GENMASK(15, 8)
+#define T_HS_PREPARE_MASK GENMASK(7, 0)
+#define T_HS_EXIT_MASK GENMASK(15, 8)
+#define T_HS_TRAIL_MASK GENMASK(7, 0)
+#define T_TA_GET_MASK GENMASK(7, 4)
+#define T_TA_GO_MASK GENMASK(3, 0)
 struct samsung_mipi_dphy_timing {
    unsigned int max_lane_mbps;
@@ -1780,10 +1799,10 @@ static struct v4l2_subdev *get_remote_sensor(struct v4l2_subdev *sd);
 static int samsung_mipi_dcphy_power_on(struct phy *phy)
 {
    struct samsung_mipi_dcphy *samsung = phy_get_drvdata(phy);
- enum phy_mode mode = phy_get_mode(phy);
    int on = 0;
    struct v4l2_subdev *sensor_sd = NULL;
+ samsung->mode = phy_get_mode(phy);
    pm_runtime_get_sync(samsung->dev);
    reset_control_assert(samsung->apb_rst);
    udelay(1);
@@ -1801,7 +1820,7 @@ static int samsung_mipi_dcphy_power_on(struct phy *phy)
                     RKMODULE_SET_QUICK_STREAM, &on);
    }
- switch (mode) {
+ switch (samsung->mode) {
    case PHY_MODE_MIPI_DPHY:
        samsung_mipi_dphy_power_on(samsung);
        break;
@@ -2381,6 +2400,467 @@ static const struct regmap_config samsung_mipi_dcphy_regmap_config = {
    .max_register = MIPI_DCPHY_MAX_REGISGER,
 };
+static ssize_t
+reg_645m_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int level;
+
+ regmap_read(samsung->regmap, BIAS_CON2, &val);
+ level = (val & REG_645M_MASK) >> 4;
+
+ return sprintf(buf, "%d\n", level);
+
+}
+
+static ssize_t
+reg_645m_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+
+ if (val > 7)
+ val = 7;
+
+ regmap_update_bits(samsung->regmap, BIAS_CON2, REG_645M_MASK, REG_645M(val));
+
+ return count;
+}
+static DEVICE_ATTR_RW(reg_645m);
+
+static ssize_t
+reg_400m_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int level;
+
+ regmap_read(samsung->regmap, BIAS_CON2, &val);
+ level = (val & REG_400M_MASK) >> 4;
+
+ return sprintf(buf, "%d\n", level);
+
+}
+
+static ssize_t
+reg_400m_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+
+ if (val > 7)
+ val = 7;
+
+ regmap_update_bits(samsung->regmap, BIAS_CON2, REG_400M_MASK, REG_400M(val));
+
+ return count;
+}
+static DEVICE_ATTR_RW(reg_400m);
+
+static ssize_t
+cap_peaking_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int level;
+
+ regmap_read(samsung->regmap, COMBO_MD0_ANA_CON0, &val);
+ level = (val & CAP_PEAKING_MASK) >> 12;
+
+ return sprintf(buf, "%d\n", level);
+
+}
+
+static ssize_t
+cap_peaking_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+
+ if (val > 7)
+ val = 7;
+
+ regmap_update_bits(samsung->regmap, DPHY_MC_ANA_CON0, CAP_PEAKING_MASK,
+ EDGE_CON_DIR(samsung->mode == PHY_MODE_MIPI_DPHY ? 0 : 1) |
+ EDGE_CON(val) | EDGE_CON_EN);
+ regmap_update_bits(samsung->regmap, COMBO_MD0_ANA_CON0, CAP_PEAKING_MASK,
+ EDGE_CON_DIR(samsung->mode == PHY_MODE_MIPI_DPHY ? 0 : 1) |
+ EDGE_CON(val) | EDGE_CON_EN);
+ regmap_update_bits(samsung->regmap, COMBO_MD1_ANA_CON0, CAP_PEAKING_MASK,
+ EDGE_CON_DIR(samsung->mode == PHY_MODE_MIPI_DPHY ? 0 : 1) |
+ EDGE_CON(val) | EDGE_CON_EN);
+ regmap_update_bits(samsung->regmap, COMBO_MD2_ANA_CON0, CAP_PEAKING_MASK,
+ EDGE_CON_DIR(samsung->mode == PHY_MODE_MIPI_DPHY ? 0 : 1) |
+ EDGE_CON(val) | EDGE_CON_EN);
+ regmap_update_bits(samsung->regmap, DPHY_MD3_ANA_CON0, CAP_PEAKING_MASK,
+ EDGE_CON_DIR(samsung->mode == PHY_MODE_MIPI_DPHY ? 0 : 1) |
+ EDGE_CON(val) | EDGE_CON_EN);
+
+ return count;
+}
+static DEVICE_ATTR_RW(cap_peaking);
+
+static ssize_t
+res_up_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int level;
+
+ regmap_read(samsung->regmap, COMBO_MD0_ANA_CON0, &val);
+ level = (val & RES_UP_MASK) >> 4;
+
+ return sprintf(buf, "%d\n", level);
+
+}
+
+static ssize_t
+res_up_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+
+ if (val > 15)
+ val = 15;
+
+ regmap_update_bits(samsung->regmap, DPHY_MC_ANA_CON0, RES_UP_MASK, RES_UP(val));
+ regmap_update_bits(samsung->regmap, COMBO_MD0_ANA_CON0, RES_UP_MASK, RES_UP(val));
+ regmap_update_bits(samsung->regmap, COMBO_MD1_ANA_CON0, RES_UP_MASK, RES_UP(val));
+ regmap_update_bits(samsung->regmap, COMBO_MD2_ANA_CON0, RES_UP_MASK, RES_UP(val));
+ regmap_update_bits(samsung->regmap, DPHY_MD3_ANA_CON0, RES_UP_MASK, RES_UP(val));
+
+ return count;
+}
+static DEVICE_ATTR_RW(res_up);
+
+static ssize_t
+res_dn_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int level;
+
+ regmap_read(samsung->regmap, COMBO_MD0_ANA_CON0, &val);
+ level = (val & RES_DN_MASK);
+
+ return sprintf(buf, "%d\n", level);
+
+}
+
+static ssize_t
+res_dn_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+
+ if (val > 15)
+ val = 15;
+
+ regmap_update_bits(samsung->regmap, DPHY_MC_ANA_CON0, RES_DN_MASK, RES_DN(val));
+ regmap_update_bits(samsung->regmap, COMBO_MD0_ANA_CON0, RES_DN_MASK, RES_DN(val));
+ regmap_update_bits(samsung->regmap, COMBO_MD1_ANA_CON0, RES_DN_MASK, RES_DN(val));
+ regmap_update_bits(samsung->regmap, COMBO_MD2_ANA_CON0, RES_DN_MASK, RES_DN(val));
+ regmap_update_bits(samsung->regmap, DPHY_MD3_ANA_CON0, RES_DN_MASK, RES_DN(val));
+
+ return count;
+}
+static DEVICE_ATTR_RW(res_dn);
+
+static ssize_t
+output_voltage_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int level;
+
+ regmap_read(samsung->regmap, BIAS_CON4, &val);
+ level = (val & I_MUX_SEL_MASK) >> 5;
+
+ return sprintf(buf, "%d\n", level);
+
+}
+
+static ssize_t
+output_voltage_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+
+ if (val > 3)
+ val = 3;
+
+ regmap_update_bits(samsung->regmap, BIAS_CON4,
+ I_MUX_SEL_MASK, I_MUX_SEL(val));
+
+ return count;
+}
+static DEVICE_ATTR_RW(output_voltage);
+
+static ssize_t
+hs_exit_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int hs_exit;
+
+ regmap_read(samsung->regmap, COMBO_MD0_TIME_CON2, &val);
+ hs_exit = (val & GENMASK(15, 8)) >> 8;
+
+ return sprintf(buf, "%d\n", hs_exit);
+
+}
+
+static ssize_t hs_exit_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+ unsigned long hs_exit;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+ hs_exit = T_HS_EXIT(val);
+ regmap_update_bits(samsung->regmap, COMBO_MD0_TIME_CON2, T_HS_EXIT_MASK, hs_exit);
+ regmap_update_bits(samsung->regmap, COMBO_MD1_TIME_CON2, T_HS_EXIT_MASK, hs_exit);
+ regmap_update_bits(samsung->regmap, COMBO_MD2_TIME_CON2, T_HS_EXIT_MASK, hs_exit);
+
+ if (!samsung->c_option) {
+ regmap_update_bits(samsung->regmap, DPHY_MC_TIME_CON2, T_HS_EXIT_MASK, hs_exit);
+ regmap_update_bits(samsung->regmap, DPHY_MD3_TIME_CON2, T_HS_EXIT_MASK, hs_exit);
+ }
+
+ return count;
+}
+static DEVICE_ATTR_RW(hs_exit);
+
+static ssize_t
+hs_trail_or_post_3_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int hs_trail;
+
+ regmap_read(samsung->regmap, COMBO_MD0_TIME_CON2, &val);
+ hs_trail = val & GENMASK(7, 0);
+
+ return sprintf(buf, "%d\n", hs_trail);
+
+}
+
+static ssize_t hs_trail_or_post_3_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+ unsigned long hs_trail;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+ hs_trail = T_HS_TRAIL(val);
+ regmap_update_bits(samsung->regmap, COMBO_MD0_TIME_CON2, T_HS_TRAIL_MASK, hs_trail);
+ regmap_update_bits(samsung->regmap, COMBO_MD1_TIME_CON2, T_HS_TRAIL_MASK, hs_trail);
+ regmap_update_bits(samsung->regmap, COMBO_MD2_TIME_CON2, T_HS_TRAIL_MASK, hs_trail);
+
+ if (!samsung->c_option) {
+ regmap_update_bits(samsung->regmap, DPHY_MC_TIME_CON2, T_HS_TRAIL_MASK, hs_trail);
+ regmap_update_bits(samsung->regmap, DPHY_MD3_TIME_CON2, T_HS_TRAIL_MASK, hs_trail);
+ }
+
+ return count;
+}
+static DEVICE_ATTR_RW(hs_trail_or_post_3);
+
+static ssize_t
+hs_zero_or_prebegin_3_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int hs_zero;
+
+ regmap_read(samsung->regmap, COMBO_MD0_TIME_CON1, &val);
+ hs_zero = (val & GENMASK(15, 8)) >> 8;
+
+ return sprintf(buf, "%d\n", hs_zero);
+
+}
+
+static ssize_t hs_zero_or_prebegin_3_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+ unsigned long hs_zero;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+ hs_zero = T_HS_ZERO(val);
+ regmap_update_bits(samsung->regmap, COMBO_MD0_TIME_CON1,
+ T_HS_ZERO_MASK, hs_zero);
+ regmap_update_bits(samsung->regmap, COMBO_MD1_TIME_CON1,
+ T_HS_ZERO_MASK, hs_zero);
+ regmap_update_bits(samsung->regmap, COMBO_MD2_TIME_CON1,
+ T_HS_ZERO_MASK, hs_zero);
+
+ if (!samsung->c_option) {
+ regmap_update_bits(samsung->regmap, DPHY_MC_TIME_CON1,
+ T_HS_ZERO_MASK, hs_zero);
+ regmap_update_bits(samsung->regmap, DPHY_MD3_TIME_CON1,
+ T_HS_ZERO_MASK, hs_zero);
+ }
+
+ return count;
+}
+static DEVICE_ATTR_RW(hs_zero_or_prebegin_3);
+
+static ssize_t
+hs_prepare_or_prepare_3_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int hs_prepare;
+
+ regmap_read(samsung->regmap, COMBO_MD0_TIME_CON1, &val);
+ hs_prepare = val & GENMASK(7, 0);
+
+ return sprintf(buf, "%d\n", hs_prepare);
+}
+
+static ssize_t hs_prepare_or_prepare_3_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+ unsigned long hs_prepare;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+ hs_prepare = T_HS_PREPARE(val);
+ regmap_update_bits(samsung->regmap, COMBO_MD0_TIME_CON1,
+ T_HS_PREPARE_MASK, hs_prepare);
+ regmap_update_bits(samsung->regmap, COMBO_MD1_TIME_CON1,
+ T_HS_PREPARE_MASK, hs_prepare);
+ regmap_update_bits(samsung->regmap, COMBO_MD2_TIME_CON1,
+ T_HS_PREPARE_MASK, hs_prepare);
+
+ if (!samsung->c_option) {
+ regmap_update_bits(samsung->regmap, DPHY_MC_TIME_CON1,
+ T_HS_PREPARE_MASK, hs_prepare);
+ regmap_update_bits(samsung->regmap, DPHY_MD3_TIME_CON1,
+ T_HS_PREPARE_MASK, hs_prepare);
+ }
+
+ return count;
+}
+static DEVICE_ATTR_RW(hs_prepare_or_prepare_3);
+
+static ssize_t
+lpx_show(struct device *device, struct device_attribute *attr, char *buf)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned int val;
+ unsigned int lpx;
+
+ regmap_read(samsung->regmap, COMBO_MD0_TIME_CON0, &val);
+ lpx = (val & GENMASK(11, 4)) >> 4;
+
+ return sprintf(buf, "%d\n", lpx);
+
+}
+
+static ssize_t lpx_store(struct device *device, struct device_attribute *attr,
+ const char *buf, size_t count)
+{
+ struct samsung_mipi_dcphy *samsung = dev_get_drvdata(device);
+ unsigned long val;
+ unsigned long lpx = 0;
+
+ if (kstrtoul(buf, 10, &val))
+ return -EINVAL;
+
+ lpx |= T_LPX(val);
+ /* T_LP_EXIT_SKEW/T_LP_ENTRY_SKEW unconfig */
+ regmap_write(samsung->regmap, COMBO_MD0_TIME_CON0, lpx);
+ regmap_write(samsung->regmap, COMBO_MD1_TIME_CON0, lpx);
+ regmap_write(samsung->regmap, COMBO_MD2_TIME_CON0, lpx);
+
+ if (!samsung->c_option) {
+ regmap_write(samsung->regmap, DPHY_MC_TIME_CON0, lpx);
+ regmap_write(samsung->regmap, DPHY_MD3_TIME_CON0, lpx);
+ }
+
+ return count;
+}
+static DEVICE_ATTR_RW(lpx);
+
+static struct attribute *samsung_mipi_dcphy_cts_attrs[] = {
+ &dev_attr_lpx.attr,
+ &dev_attr_hs_prepare_or_prepare_3.attr,
+ &dev_attr_hs_zero_or_prebegin_3.attr,
+ &dev_attr_hs_trail_or_post_3.attr,
+ &dev_attr_hs_exit.attr,
+ &dev_attr_output_voltage.attr,
+ &dev_attr_res_up.attr,
+ &dev_attr_res_dn.attr,
+ &dev_attr_cap_peaking.attr,
+ &dev_attr_reg_400m.attr,
+ &dev_attr_reg_645m.attr,
+ NULL
+};
+
+static const struct attribute_group samsung_mipi_dcphy_cts_attr_group = {
+ .attrs = samsung_mipi_dcphy_cts_attrs,
+};
+
+static int samsung_mipi_dcphy_cts_sysfs_add(struct samsung_mipi_dcphy *samsung)
+{
+ struct device *dev = samsung->dev;
+ int ret;
+
+ ret = sysfs_create_group(&dev->kobj, &samsung_mipi_dcphy_cts_attr_group);
+ if (ret) {
+ dev_err(dev, "failed to register sysfs. err: %d\n", ret);
+ return ret;
+ };
+
+ return 0;
+}
+
+
 static int samsung_mipi_dcphy_probe(struct platform_device *pdev)
 {
    struct device *dev = &pdev->dev;
@@ -2474,6 +2954,7 @@ static int samsung_mipi_dcphy_probe(struct platform_device *pdev)
    samsung->stream_off = samsung_dcphy_rx_stream_off;
    mutex_init(&samsung->mutex);
    pm_runtime_enable(dev);
+ samsung_mipi_dcphy_cts_sysfs_add(samsung);
    return 0;
 }
diff --git a/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.h b/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.h
index b5e827d7cfc1..a53356c0eed6 100644
--- a/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.h
+++ b/drivers/phy/rockchip/phy-rockchip-samsung-dcphy.h
@@ -48,6 +48,7 @@ struct samsung_mipi_dcphy {
    struct clk *pclk;
    struct regmap *regmap;
    struct regmap *grf_regmap;
+ int mode;
    struct reset_control *m_phy_rst;
    struct reset_control *s_phy_rst;
    struct reset_control *apb_rst;
```

<!-- Source CN PDF p.70, block 357 -->

#### 19.10.2 Force d'entraînement {#19102-drive-strength}

<!-- Source CN PDF p.70, block 358 -->

##### 19.10.2.1 Broche de sélection de tension de sortie (400mV/200mV/530mV) {#191021-output-voltage-selection-pin-400mv200mv530mv}

<!-- Source CN PDF p.70, block 359 -->

```text
echo level > output_voltage
```

<!-- Source CN PDF p.70, block 360 -->

Paramètres par défaut du pilote :

<!-- Source CN PDF p.70, block 361 -->

1\. D-PHY: 2'b00

<!-- Source CN PDF p.70, block 362 -->

2\. C-PHY: 2'b10

<!-- Source CN PDF p.70, block 363 -->

Référence de niveau :

<!-- Source CN PDF p.70, block 364 -->

1\. 2b'00 : 400mV

<!-- Source CN PDF p.70, block 365 -->

2\. 2b'01 : 200mV

<!-- Source CN PDF p.70, block 366 -->

3\. 2b'10 : 530mV

<!-- Source CN PDF p.70, block 367 -->

4\. 2b'11 : 530mV

<!-- Source CN PDF p.70, block 368 -->

##### 19.10.2.2 Tension de mode commun BP {#191022-lp-common-mode-voltage}

<!-- Source CN PDF p.70, block 369 -->

```text
echo level > reg_645m
```

<!-- Source CN PDF p.70, block 370 -->

Référence de niveau :

<!-- Source CN PDF p.70, block 371 -->

Tension de référence de la broche de commande de la fonction LP : 645mV

<!-- Source CN PDF p.71, block 372 -->

1\. 3'b000: 605mV

<!-- Source CN PDF p.71, block 373 -->

2\. 3'b001: 625mV

<!-- Source CN PDF p.71, block 374 -->

3\. 3'b010: 635mV

<!-- Source CN PDF p.71, block 375 -->

4\. 3'b011: 645mV

<!-- Source CN PDF p.71, block 376 -->

5\. 3'b100: 655mV

<!-- Source CN PDF p.71, block 377 -->

6\. 3'b101: 665mV

<!-- Source CN PDF p.71, block 378 -->

7\. 3'b110: 685mV

<!-- Source CN PDF p.71, block 379 -->

8\. 3'b111: 725mV

<!-- Source CN PDF p.71, block 380 -->

##### 19.10.2.3 Tension de mode commun HS {#191023-hs-common-mode-voltage}

<!-- Source CN PDF p.71, block 381 -->

```text
echo level > reg_400m
```

<!-- Source CN PDF p.71, block 382 -->

Référence de niveau :

<!-- Source CN PDF p.71, block 383 -->

1\. 3'b000: 380mV / 230mV

<!-- Source CN PDF p.71, block 384 -->

2\. 3'b001: 390mV / 220mV

<!-- Source CN PDF p.71, block 385 -->

3\. 3'b010: 400mV / 210mV

<!-- Source CN PDF p.71, block 386 -->

4\. 3'b011: 410mV / 200mV

<!-- Source CN PDF p.71, block 387 -->

5\. 3'b100: 420mV / 190mV

<!-- Source CN PDF p.71, block 388 -->

6\. 3'b101: 430mV / 180mV

<!-- Source CN PDF p.71, block 389 -->

7\. 3'b110: 440mV / 170mV

<!-- Source CN PDF p.71, block 390 -->

8\. 3'b111: 450mV / 160mV

<!-- Source CN PDF p.71, block 391 -->

##### 19.10.2.4 Tension en mode différentiel HS {#191024-hs-differential-mode-voltage}

<!-- Source CN PDF p.71, block 392 -->

La tension différentielle à grande vitesse est déterminée conjointement par les résistances pull-up et pull-down configurables ci-dessous :

<!-- Source CN PDF p.71, block 393 -->

VREG correspond à la tension en mode commun (champ d'enregistrement REG_400M).

<!-- Source CN PDF p.71, block 394 -->

###### 19.10.2.4.1 Contrôle de la résistance de rappel du pilote haute vitesse {#1910241-high-speed-driver-pull-up-resistor-control}

<!-- Source CN PDF p.71, block 395 -->

```text
echo level > res_up
```

<!-- Source CN PDF p.71, block 396 -->

Référence de niveau :

<!-- Source CN PDF p.71, block 397 -->

1\. 4'b0000: 43 ohm

<!-- Source CN PDF p.71, block 398 -->

2\. 4'b0001: 46 ohm

<!-- Source CN PDF p.71, block 399 -->

3\. 4'b0010: 49 ohm

<!-- Source CN PDF p.71, block 400 -->

4\. 4'b0011: 52 ohm

<!-- Source CN PDF p.72, block 401 -->

5\. 4'b0100: 56 ohm

<!-- Source CN PDF p.72, block 402 -->

6\. 4'b0101: 60 ohm

<!-- Source CN PDF p.72, block 403 -->

7\. 4'b0110: 66 ohm

<!-- Source CN PDF p.72, block 404 -->

8\. 4'b0111: 73 ohm

<!-- Source CN PDF p.72, block 405 -->

9\. 4'b1000: 30 ohm

<!-- Source CN PDF p.72, block 406 -->

10\. 4'b1001: 31,2 ohm

<!-- Source CN PDF p.72, block 407 -->

11\. 4'b1010: 32,5 ohm

<!-- Source CN PDF p.72, block 408 -->

12\. 4'b1011: 34 ohm

<!-- Source CN PDF p.72, block 409 -->

13\. 4'b1100: 35.5 ohm

<!-- Source CN PDF p.72, block 410 -->

14\. 4'b1101: 37 ohm

<!-- Source CN PDF p.72, block 411 -->

15\. 4'b1110: 39 ohm

<!-- Source CN PDF p.72, block 412 -->

16\. 4'b1111: 41 ohm

<!-- Source CN PDF p.72, block 413 -->

###### 19.10.2.4.2 Contrôle de la résistance pull-down du driver haute vitesse {#1910242-high-speed-driver-pull-down-resistor-control}

<!-- Source CN PDF p.72, block 414 -->

```text
echo level > res_dn
```

<!-- Source CN PDF p.72, block 415 -->

Référence de niveau :

<!-- Source CN PDF p.72, block 416 -->

1\. 4'b0000: 43 ohm

<!-- Source CN PDF p.72, block 417 -->

2\. 4'b0001: 46 ohm

<!-- Source CN PDF p.72, block 418 -->

3\. 4'b0010: 49 ohm

<!-- Source CN PDF p.72, block 419 -->

4\. 4'b0011: 52 ohm

<!-- Source CN PDF p.72, block 420 -->

5\. 4'b0100: 56 ohm

<!-- Source CN PDF p.72, block 421 -->

6\. 4'b0101: 60 ohm

<!-- Source CN PDF p.72, block 422 -->

7\. 4'b0110: 66 ohm

<!-- Source CN PDF p.72, block 423 -->

8\. 4'b0111: 73 ohm

<!-- Source CN PDF p.72, block 424 -->

9\. 4'b1000: 30 ohm

<!-- Source CN PDF p.72, block 425 -->

10\. 4'b1001: 31,2 ohm

<!-- Source CN PDF p.72, block 426 -->

11\. 4'b1010: 32,5 ohm

<!-- Source CN PDF p.72, block 427 -->

12\. 4'b1011: 34 ohm

<!-- Source CN PDF p.72, block 428 -->

13\. 4'b1100: 35.5 ohm

<!-- Source CN PDF p.72, block 429 -->

14\. 4'b1101: 37 ohm

<!-- Source CN PDF p.72, block 430 -->

15\. 4'b1110: 39 ohm

<!-- Source CN PDF p.72, block 431 -->

16\. 4'b1111: 41 ohm

<!-- Source CN PDF p.73, block 432 -->

##### 19.10.2.5 Plafond {#191025-cap-peaking}

<!-- Source CN PDF p.73, block 433 -->

![Chiffre technique source — PDF 73](/docs/rockchip-mipi-dsi2/assets/cn-p73-figure1.webp)

Transcription modifiable de la figure originale :

Registre associé : `M%_COMBO_MD#_ANA_CON0`, décalage `0x0708`, plage `[31:0]`, D-PHY par défaut `0x0000_7333`, C-PHY par défaut `0x0000_1188`.

| Champ | Gamme | Balise d'accès | Balise RTL | D-PHY | C-PHY |
| --- | --- | --- | --- | --- | --- |
| RESERVED0 | [31:16] | RWI | RWI | 0x0 | 0x0 |
| RESERVED1 | [15] | R/W |  | 0x0 | 0x0 |
| EDGE_CON | [14:12] | R/W |  | 0x7 | 0x1 |
| RESERVED2 | [11:10] | R/W |  | 0x0 | 0x0 |
| EDGE_CON_DIR | [9] | R/W |  | 0x1 | 0x0 |
| EDGE_CON_EN | [8] | R/W |  | 0x1 | 0x1 |
| RES_UP | [7:4] | R/W |  | 0x3 | 0x8 |
| RES_DN | [3:0] | R/W |  | 0x3 | 0x8 |

Note source : tous les `M%_COMBO_MD#_ANA_CON0`, `M%_DPHY_MD#_ANA_CON0` et `M%_DPHY_MC_ANA_CON0` doivent utiliser le même paramètre. Le diagramme conceptuel de gauche montre le courant, l'intensité EL, le temps, l'effet de pointe et l'effet de balayage de la porteuse.

<!-- Source CN PDF p.73, block 434 -->

![Chiffre technique source — PDF 73](/docs/rockchip-mipi-dsi2/assets/cn-p73-figure2.webp)

Transcription modifiable de la figure originale :

| Champ | Valeur | Signification |
| --- | --- | --- |
| EDGE_CON | 3'b111 | Capuchon haute résistance |
| EDGE_CON | 3'b011 | Cap-peaking de résistance moyenne |
| EDGE_CON | 3'b001 | Capuchon à faible résistance |
| EDGE_CON | 3'b000 | Arrêt, indépendant de EDGE_CON_EN/EDGE_CON_DIR |
| EDGE_CON_DIR | 1'b0 | D-PHY vers l'arrière (transition plus lente) ; C-PHY avant (transition plus rapide) |
| EDGE_CON_DIR | 1'b1 | D-PHY avant (transition plus rapide) ; C-PHY vers l'arrière (transition plus lente) |
| EDGE_CON_EN | 1'b0 | Désactivé |
| EDGE_CON_EN | 1'b1 | Activé |

`EDGE_CON` utilise le codage du thermomètre. `RES_UP` et `RES_DN` contrôlent la résistance de traction vers le haut/vers le bas à grande vitesse ; des codes égaux ont une résistance égale. Le tableau conserve les valeurs de la figure source, qui diffèrent des valeurs du corps 43/46/49/52/56/60/66 ohm à certains niveaux. Ils ne se réconcilient pas en silence.

| RES_UP / RES_DN | ohm | Par défaut |
| --- | --- | --- |
| 4'b0000 | 42 |  |
| 4'b0001 | 44 |  |
| 4'b0010 | 46 |  |
| 4'b0011 | 49 | D-PHY |
| 4'b0100 | 52 |  |
| 4'b0101 | 58 |  |
| 4'b0110 | 64 |  |
| 4'b0111 | 73 |  |
| 4'b1000 | 30 | C-PHY |
| 4'b1001 | 31.2 |  |
| 4'b1010 | 32.5 |  |
| 4'b1011 | 34 |  |
| 4'b1100 | 35.5 |  |
| 4'b1101 | 37 |  |
| 4'b1110 | 39 |  |
| 4'b1111 | 41 |  |

<!-- Source CN PDF p.73, block 435 -->

```text
echo level > cap_peaking
level: 0~7
```

<!-- Source CN PDF p.73, block 436 -->

#### 19.10.3 Synchronisation des signaux {#19103-signal-timing}

<!-- Source CN PDF p.73, block 437 -->

Les paramètres du signal dans les rectangles rouges ci-dessous peuvent tous être ajustés.

<!-- Source CN PDF p.73, block 438 -->

![Chiffre technique source — PDF 73](/docs/rockchip-mipi-dsi2/assets/cn-p73-figure3.webp)

<!-- Source CN PDF p.74, block 439 -->

![Chiffre technique source — PDF 74](/docs/rockchip-mipi-dsi2/assets/cn-p74-figure1.webp)

<!-- Source CN PDF p.74, block 440 -->

Ajustez les valeurs du nombre de signaux par rapport à leurs valeurs de relecture, par exemple Tlpx :

<!-- Source CN PDF p.74, block 441 -->

```text
cat lpx
```

<!-- Source CN PDF p.74, block 442 -->

##### 19.10.3.1 Tlpx {#191031-tlpx}

<!-- Source CN PDF p.74, block 443 -->

```text
echo count > lpx
```

<!-- Source CN PDF p.74, block 444 -->

##### 19.10.3.2 Ths_prepare_or_prepare_3 {#191032-ths_prepare_or_prepare_3}

<!-- Source CN PDF p.74, block 445 -->

```text
echo count > hs_prepare_or_prepare_3
```

<!-- Source CN PDF p.74, block 446 -->

##### 19.10.3.3 Ths_zero_or_prebegin_3 {#191033-ths_zero_or_prebegin_3}

<!-- Source CN PDF p.74, block 447 -->

```text
echo count > hs_zero_or_prebegin_3
```

<!-- Source CN PDF p.74, block 448 -->

##### 19.10.3.4 Ths_trail_or_post_3 {#191034-ths_trail_or_post_3}

<!-- Source CN PDF p.74, block 449 -->

```text
echo count > hs_trail_or_post_3
```

<!-- Source CN PDF p.74, block 450 -->

##### 19.10.3.5 Ths_exit {#191035-ths_exit}

<!-- Source CN PDF p.74, block 451 -->

```text
echo count > hs_exit
```

{% endraw %}

