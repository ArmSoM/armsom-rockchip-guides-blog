---
title: 'Pilote Rockchip VI : ISP, VICAP, capteurs et débogage de caméra'
description: Référence complète de la plate-forme V1.0.7 pour les pipelines de caméras Linux 4.19, les pilotes CIS/VCM/flash/lens, l'optimisation de la mémoire et de la latence, le débogage et les cinq appendices.
translation_key: 074-rockchip-vi-driver
slug: 074-rockchip-vi-driver
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: camera
products: []
tags:
- Rockchip
- VI
- ISP
- VICAP
- Appareil photo
- Linux
keywords: ArmSoM Rockchip VI ISP VICAP RK3568 RV1126 Caméra Linux
excerpt: Référence complète de la plate-forme V1.0.7 pour les pipelines de caméras Linux 4.19, les pilotes CIS/VCM/flash/lens, l'optimisation de la mémoire et de la latence, le débogage et les cinq appendices.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Pilote Rockchip VI : ISP, VICAP, capteurs et débogage de caméra

## Applicabilité d’ArmSoM et portée de la source {#armsom-applicability-and-source-scope}

Il s'agit d'une référence de plateforme Rockchip, et non d'un rapport de validation matérielle ArmSoM. Il décrit le module RKISP, le flux de travail global de la caméra et les API associées pour le débogage du pilote de caméra. La source fournie est **Rockchip_Driver_Guide_VI_EN_v1.0.7.pdf**, V1.0.7, 133 pages. Aucun PDF chinois correspondant n'a été fourni : le chinois et le russe sont des traductions complètes de cette source anglaise, et les trois éditions utilisent ses figures originales en anglais.

La table des produits de couverture nomme RV1126/RV1109 avec Linux 4.19 ; le tableau d'applicabilité suivant inclut également RK3566/RK3568. Les deux sont retenus ci-dessous. Cela n'établit pas la compatibilité avec chaque carte ArmSoM ou BSP. Avant l'adaptation, vérifiez le SoC exact, le SDK/BSP du fournisseur Linux 4.19, la topologie ISP/ISPP/VICAP, le connecteur de la caméra, le routage des voies, la puissance et les horloges du capteur/VCM/flash, la version DTS et IQ/AIQ. Aucun test matériel spécifique à la carte n'a été effectué. Toutes les mesures, journaux et commandes ci-dessous sont des exemples de sources, et non des résultats de tests ArmSoM.

> Les incohérences de source ne sont pas corrigées silencieusement : les tableaux de capacités des pages 6 et 13 du PDF ne sont pas d'accord sur la résolution maximale du RK356x ; plusieurs paragraphes indiquent RV1106 alors que la portée du produit indique RV1109. Les orthographes sources telles que hsync-acitve, pclk-ative, hieght et /dev/medio0 doivent être vérifiées par rapport au BSP cible. Suivez le compte rendu éditorial avant d’appliquer des exemples. La désactivation d'IOMMU et l'augmentation de l'horloge dans la section de latence sont des exemples d'optimisation de la source, et non des recommandations générales de production.

[Notes éditoriales](/docs/rockchip-vi-driver/EDITORIAL-NOTES.md) · [Documentation officielle ArmSoM](https://docs.armsom.org/) · [API de l'espace utilisateur multimédia Linux](https://www.kernel.org/doc/html/latest/userspace-api/media/index.html)

### Portée du produit d'origine (PDF page 1) {#original-product-scope-pdf-page-1}

| Nom de la puce | Version du noyau |
| --- | --- |
| RV1126/RV1109 | Linux 4.19 |

### Matrice d'applicabilité originale (PDF page 2) {#original-applicability-matrix-pdf-page-2}

| Plateforme | Noyau Linux 4.19 |
| --- | --- |
| RV1126 | Y |
| RV1109 | Y |
| RK3566 | Y |
| RK3568 | Y |


## VI différence de la puce {#vi-difference-of-the-chip}

<!-- Source: English PDF p6, table unit 1 -->

| SOC | VI. La propriété intellectuelle | VI Interface | Bayer CIS résolution max | Caractéristique |
| --- | --- | --- | --- | --- |
| RV1109 | ISP20 (FSI + ISPP): 1 VICAP Complète: 1 VICAP Lite: 1 | DPHIE MIPI: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 3072x2048 | Jusqu'à 3 cadres HDR |
| RK3566 | ISP21 Lite: 1 VICAP Complet: 1 | DPHIE MIPI: 2 x 2Lanes ou 1 x 4Lanes 2.5Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 4096x2304 | Pas de RPD |
| RK3568 | ISP21:1 VICAP Complète: 1 | DPHIE MIPI: 2 x 2Lanes ou 1 x 4Lanes 2.5Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 4096x2304 | Jusqu'à 2 cadres HDR |
| RV1126 | ISP20 (FSI + ISPP): 1 VICAP Complète: 1 VICAP Lite: 1 | DPHIE MIPI: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 4416x3312 | Jusqu'à 3 cadres HDR |

## Description du catalogue des pilotes de logiciels de caméra {#camera-software-driver-catalog-description}

Noyau Linux-4.19

- `arch/arm/boot/dts` — Fichier de configuration DTS

- `drivers/phy/rockchip`

- `drivers/phy/rockchip/phy-rockchip-mipi-rx.c` — pilote mipi dphy

- `drivers/phy/rockchip/phy-rockchip-csi2-dphy-common.h`

- `drivers/phy/rockchip/phy-rockchip-csi2-dphy-hw.c`

- `drivers/phy/rockchip/phy-rockchip-csi2-dphy.c`

- `drivers/media`

- `drivers/media/platform/rockchip/cif`

- `drivers/media/platform/rockchip/isp`

- `drivers/media/platform/rockchip/isp/dev` — Y compris la sonde, l'enregistrement asynchrone, l'horloge, le pipeline, le framework iommu et media/v4l2

- `drivers/media/platform/rockchip/isp/capture` — Y compris la configuration mp/sp/rawwr et vb2, traitement des interruptions de trame

- `drivers/media/platform/rockchip/isp/dmarx` — Y compris la configuration rawrd et vb2, le traitement des interruptions de trame

- `drivers/media/platform/rockchip/isp/isp_params` — Paramètres liés à 3A

- `drivers/media/platform/rockchip/isp/isp_stats` — Statistiques liées à 3A

- `drivers/media/platform/rockchip/isp/isp_mipi_luma` — statistiques de luminosité des données mipi

- `drivers/media/platform/rockchip/isp/regs` — Opérations de lecture et d'écriture liées au registre

- `drivers/media/platform/rockchip/isp/rkisp` — sous-développement du FAI et enregistrement de l'entité

- `drivers/media/platform/rockchip/isp/csi` — configuration du sous-développement csi et du mipi

- `drivers/media/platform/rockchip/isp/bridge` — pont interactif subdev, fai et ispp

- `drivers/media/platform/rockchip/ispp`

- `drivers/media/platform/rockchip/ispp/dev` — Y compris la sonde, l'enregistrement asynchrone, l'horloge, le pipeline, le framework iommu et media/v4l2

- `drivers/media/platform/rockchip/ispp/stream` — Y compris la configuration de 4 sorties vidéo et vb2, traitement des interruptions de trame

- `drivers/media/platform/rockchip/ispp/rkispp` — sous-développement ispp et enregistrement de l'entité

- `drivers/media/platform/rockchip/ispp/params` — Réglage des paramètres TNR/NR/SHP/FEC/ORB

- `drivers/media/platform/rockchip/ispp/stats` — Statistiques ORB

- `drivers/media/i2c`

- `drivers/media/i2c/os04a10.c` — pilote de système de communication par satellite (capteur d'image cmos)

## Lien entre le FSI et le VICAP {#link-relationship-between-isp-and-vicap}

Pour les plateformes RV1126/RV1109 et RK356X, VICAP et ISP sont deux IP de traitement d'image indépendantes. Si les images collectées par VICAP sont traitées par ISP, le sous-appareil v412 de l'interface correspondante de VICAP doit être généré au niveau du pilote pour relier au nœud correspondant au ISP. , Pour fournir les paramètres à utiliser pour le pilote ISP. Veuillez consulter le pilote RKISP pour la description du pilote ISP et le pilote RKVICAP pour la description du pilote VICAP. Le diagramme global des blocs des interfaces VICAP spécifiques et le lien ISP est le suivant:

![Figure 1 originale en anglais, page 7](/docs/rockchip-vi-driver/assets/en-p7-X177.webp)

*Figure 1 en anglais, page 7 en PDF*

## Pilote RKISP {#rkisp-driver}

### Brève description du cadre {#brief-description-of-the-framework}

Le pilote RKISP est principalement basé sur le cadre v4l2/media pour mettre en œuvre la configuration matérielle, interrompre le traitement, contrôler la rotation du tampon et contrôler l'alimentation en marche et en arrêt des sous-dispositifs (comme MIPI DPHY et capteur).

Le diagramme de bloc suivant décrit la topologie du pilote RKISP:

![Figure originale en anglais 2, page 8](/docs/rockchip-vi-driver/assets/en-p8-X184.jpg)

* Figure 2 en anglais, page 8 en PDF

<!-- Source: English PDF p9, table unit 41 -->

| Nom | Tapez | Descriptif |
| --- | --- | --- |
| rkisp_mainpath | v4l2_vdevcapture | Format: YUV, RAW Bayer; soutien: culture |
| rkisp_selfpath | v4l2_vdevcapture | Format: YUV, RGB; soutien: culture |
| Les données sont disponibles sur le site Web de l'OMPI. | v4l2_subdev | Blocs d'îlots internes; Support: source/pad de puits. Le format sur le pad d'évier est égal au format d'entrée du capteur, la taille égale à la taille d'entrée du capteur. Le format sur le pad de source doit être égal au format de sortie vdev si le format de sortie est brut, sinon il devrait être YUYV2X8. La taille doit être égale/moins que la taille du pad d'évier. |
| L'annexe I du règlement (CE) no 796/2008 est modifiée comme suit: | v42_vdevcapture | Image brute de provice luma |
| Statistiques | v4l2_vdevcapture | Fournir des informations statistiques couleur d'image. |
| rkisp-input-params | v4l2_vdevoutput | Accepter les paramètres pour AWB, BLC...... Blocs d'amélioration d'image. |
| rkisp_rawrd0_m | v4l2_vdevoutput | Image brute lue de DDR à ISP, généralement pour le cadre intermédiaire HDR |
| rkisp_rawrd1_l | v4l2_vdevoutput | Image brute lue de DDR à ISP, généralement utilisée pour le cadre long HDR |
| rkisp_rawrd2_s | v4l2_vdevoutput | Image brute lue de DDR à ISP, généralement pour le cadre court HDR |
| Le présent règlement entre en vigueur le jour suivant celui de sa publication au Journal officiel de l'Union européenne. | v4l2_subdev | Configuration de MIPI CSI |
| rkisp_rawwr0 | v4l2_vdevcapture | Image brute écrire au DDR à partir du capteur, en utilisant habituellement pour le cadre intermédiaire HDR |
| rkisp_rawwr1 | v4l2_vdevcapture | Image brute écrire sur le capteur DDR, généralement pour le cadre long HDR |
| rkisp_rawwr2 | v4l2_vdevcapture | Image brute écrire au DDR du capteur, généralement pour le cadre court HDR |
| rkisp_rawwr3 | v4l2_vdevcapture | Image brute écrire au DDR à partir du capteur |
| rocaille-mipi-dphy-rx | v4l2_subdev | Configurez MIPI-DPHY. |
| rkisp-bridge-ispp | v4l2_subdev | Le ISP produit une image Yuv vers ISPP |
| rkispp_input_image | v4l2_vdevoutput | Image Yuv lue de DDR vers ISPP |
| Les données sont disponibles sur le site Web de l'OMPI. | v4l2_subdev | Le format et la taille sur le évier sont égaux à la sortie ISP. La taille maximale du support est de 4416x3312, la taille min est de 66x258 |
| rkispp_m_bypass | Capture v4l2_vdev | Résolution complète et format yuv |
| rkispp_scale0 | Capture v4l2_vdev | Résolution complète ou à échelle et format yuv Portée :[1 8] rapport 3264 largeur max pour yuv422 2080 largeur max pour yuv420 |
| rkispp_scale1 | Capture v4l2_vdev | Résolution complète ou à échelle et format yuv Portée :[2 8] rapport 1280 largeur max |
| rkispp_scale2 | Capture v4l2_vdev | Résolution complète ou à échelle et format yuv Portée :[2 8] rapport 1280 largeur max |

### Description du mode HDR du ISP {#isp-hdr-mode-description}

RKISP2 prend en charge la réception du capteur MIPI pour produire le mode HDR 3 images ou 2 images, le matériel collecte les données vers DDR via 3 ou 2 dmatx, puis lit le ISP via 3 ou 2 dmarx, et le ISP effectue une synthèse de 3 ou 2 images, la chaîne d'entraînement. La route est la suivante :

![Figure originale anglaise 3, page 10](/docs/rockchip-vi-driver/assets/en-p10-X190.webp)

*Figure 3 originale en anglais, page PDF 10*

![Figure originale en anglais 4, page 10](/docs/rockchip-vi-driver/assets/en-p10-X191.webp)

*Figure 4 originale en anglais, page PDF 10*

Le sous-développeur CSI obtient les informations de sortie du pilote de capteur dans plusieurs formats de pad via get_fmt, qui correspond au pad source du CSI.

Veuillez vous référer à la configuration spécifique du pilote du capteur MIPI Étapes de migration du pilote

<!-- Source: English PDF p11, table unit 50 -->

| Nom | Nom | Descriptif |
| --- | --- | --- |
| Les données sont disponibles sur le site web de l'Agence. | Pad de capteur0 | Capteur de capture ISP vc0 (par défaut) sortie large et haut format, le mode linéaire couramment utilisé |
| rkisp_rawwr0 | Pad1 du capteur | Capteur de capture Rawwr0 vcX sortie large et haut format |
| rkisp_rawwr1 | Pad de capteur2 | Capteur de capture Rawwr1 vcX sortie large et haut format |
| rkisp_rawwr2 | Pad de capteur3 | Capteur de capture Rawwr2 vcX sortie large et haut format |
| rkisp_rawwr3 | Pad capteur4 | Capteur de capture Rawwr3 vcX sortie large et haut format |

## Pilote RKVICAP {#rkvicap-driver}

### Description du cadre {#frame-description}

Le pilote RKVICAP est principalement basé sur le framework v4l2/media pour implémenter la configuration matérielle, le traitement des interruptions, contrôler la rotation du tampon et contrôler la mise sous tension et hors tension des sous-périphériques (tels que le mipi dphy et le capteur).

Pour RV1126/RV1109, VICAP dispose de deux cœurs IP, dont l'un s'appelle VICAP FULL et l'autre VICAP LITE. VICAP FULL a trois interfaces : dvp/mipi/lvds, dvp peut fonctionner avec l'interface mipi ou lvds en même temps, mais mipi et lvds ne peuvent pas fonctionner en même temps, VICAP LITE n'a qu'une interface lvds, qui peut fonctionner avec l'interface VICAP FULL en même temps ; VICAP FULL dvp L'interface correspond à un nœud rkvicap_dvp, l'interface VICAP FULL mipi/lvds correspond à un nœud rkvicap_mipi_lvds, et le VICAP LITE correspond à un nœud rkvicap_lite_mipi_lvds. Chaque nœud peut être collecté indépendamment.

Pour la puce RK356X, VICAP n'a qu'un seul cœur et dispose de deux interfaces, dvp et mipi. L'interface dvp correspond à un nœud rkvicap_dvp, et l'interface mipi correspond à un nœud rkvicap_mipi_lvds (le même nom que le VICAP FULL du RV1126/RV1109), et chaque nœud peut être collecté indépendamment.

Afin de synchroniser les données collectées par VICAP avec le pilote du FAI, il est nécessaire de lier le nœud logique sditf généré par le pilote VICAP au périphérique de nœud virtuel généré par le FAI. L'interface DVP correspond au nœud rkvicap_dvp_sditf, l'interface mipi/lvds de VICAP FULL correspond au nœud rkvicap_mipi_lvds_sditf, et le VICAP LITE correspond à rkvicap_lite_sditf.

Veuillez vous référer à la méthode de lien dts spécifique de chaque interface d'enregistrement de périphérique CIS (DTS)

La figure suivante décrit la topologie du périphérique piloté par RKVICAP :

![Figure 5 originale en anglais, page 12](/docs/rockchip-vi-driver/assets/en-p12-X201.webp)

*Figure 5 originale en anglais, page PDF 12*

## Version de puce différente {#chip-version-different}

<!-- Source: English PDF p13, table unit 61 -->

| SOC | VI. La propriété intellectuelle | VI Interface | Bayer CIS résolution max | Caractéristique |
| --- | --- | --- | --- | --- |
| RV1109 | ISP20 (FSI + ISPP): 1 VICAP Complète: 1 VICAP Lite: 1 | DPHIE MIPI: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 3072x2048 | Jusqu'à 3 cadres HDR |
| RK3566 | ISP21 Lite: 1 VICAP Complet: 1 | DPHIE MIPI: 2 x 2Lanes ou 1 x 4Lanes 2.5Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 4096x3072 | Pas de RPD |
| RK3568 | ISP21:1 VICAP Complète: 1 | DPHIE MIPI: 2 x 2Lanes ou 1 x 4Lanes 2.5Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 4096x3072 | Jusqu'à 2 cadres HDR |
| RV1126 | ISP20 (FSI + ISPP): 1 VICAP Complète: 1 VICAP Lite: 1 | DPHIE MIPI: 2 x 4Lanes 2.5Gbps/Lane LVDS: 2 x 4Lanes 1.0Gbps/Lane DVP: BT601 / BT656 / BT1120 pclk: 150MHz | 4416x3312 | Jusqu'à 3 cadres HDR |

## Pilote CIS (capteur d'image cmos) {#cis-cmos-image-sensor-driver}

### Enregistrement des appareils CIS (DTS) {#cis-device-registration-dts}

#### Inscription unique {#single-registration}

##### Interface MIPI {#mipi-interface}

Pour les plateformes RV1126 et RV1106, il existe deux dphys physiques mipi csi2 standards indépendants et complets, correspondant à csi_dphy0 et csi_dphy1 sur dts (voir RV1126.dtsi), les caractéristiques sont les suivantes :

La voie de données maximale est de 4 voies ;

Le tarif maximum est de 2.5Gbps/voie ;

Pour la plateforme RK356X, il n'y a qu'un seul dphy physique standard mipi csi2 qui peut fonctionner en deux modes : mode complet et mode fractionné, qui peut être divisé en trois dphys logiques (voir rk3568.dtsi) : csi2_dphy0/csi2_dphy1/csi2_dphy2 (voir rk3568.dtsi). Les caractéristiques sont les suivantes:

#####  Mode complet {#full-mode}

Utiliser uniquement csi2_dphy0, csi2_dphy0 et csi2_dphy1/csi2_dphy2 s'excluent mutuellement et ne peuvent pas être utilisés en même temps ;

La voie de données maximale est de 4 voies ;

Le tarif maximum est de 2.5Gbps/voie ;

##### Mode partagé {#split-mode}

Utilisez uniquement csi2_dphy1 et csi2_dphy2, mutuellement exclusifs avec csi2_dphy0, et ne peuvent pas être utilisés en même temps ;

csi2_dphy1 et csi2_dphy2 peuvent être utilisés en même temps ;

La voie de données maximale de csi2_dphy1 et csi2_dphy2 est de 2 voies ;

csi2_dphy1 correspond à lane0/lane1 du dphy physique ;

csi2_dphy2 correspond à la voie2/voie3 du dphy physique ;

Tarif maximum 2.5Gbps/voie

Pour des cas d'utilisation spécifiques de DTS, consultez les exemples suivants.

##### Lien vers le ISP {#link-to-isp}

##### Plateforme RV1126/RV1106 {#rv1126rv1106-platform}

Prenons RV1126 isp et os04a10 comme exemples ci-dessous.

##### Relation de lien : capteur->csi_dphy->isp->ispp {#link-relationship-sensor-csi_dphy-isp-ispp}

arch/arm/boot/dts/RV1126-evb-v10.dtsi

##### Points de configuration {#configuration-points}

les data-lanes doivent spécifier le nombre de voies utilisées, sinon elles ne seront pas reconnues comme de type mipi ;

```text
  cam_ircut0: cam_ircut {
      status = "okay";
      compatible = "rockchip,ircut";
      ircut-open-gpios = <&gpio2 RK_PA7 GPIO_ACTIVE_HIGH>;
      ircut-close-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
      rockchip,camera-module-index = <1>;
      rockchip,camera-module-facing = "front";
  };
  os04a10: os04a10@36 {
      // Need to be consistent with the matching string in the driver
      compatible = "ovti,os04a10";
      reg = <0x36>;// sensor I2CDevice address, 7 bits
      clocks = <&cru CLK_MIPICSI_OUT>;// sensor clickinConfiguration
      clock-names = "xvclk";
      power-domains = <&power RV1126_PD_VI>;
      pinctrl-names = "rockchip,camera_default";
      pinctrl-0 = <&mipi_csi_clk0>;// pinctl Set up
      //power supply
      avdd-supply = <&vcc_avdd>;
      dovdd-supply = <&vcc_dovdd>;
      dvdd-supply = <&vcc_dvdd>;
      // power Pin assignment and effective level
      pwdn-gpios = <&gpio1 RK_PD4 GPIO_ACTIVE_HIGH>;
      // Module number, this number should not be repeated
      rockchip,camera-module-index = <1>;
      // Module orientation which are "back" and "front"
      rockchip,camera-module-facing = "front";
      // name of moudle
      rockchip,camera-module-name = "CMK-OT1607-FV1";
      // lens name
      rockchip,camera-module-lens-name = "M12-4IR-4MP-F16";
      //ir cut device
      ir-cut = <&cam_ircut0>;
      port {
          ucam_out0: endpoint {
              // mipi dphy port
              remote-endpoint = <&mipi_in_ucam0>;
              // number of mipi lane，1lane is <1>, 4lanei s <1 2 3 4>
              data-lanes = <1 2 3 4>;
          };
      };
   };
  &csi_dphy0 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_in_ucam0: endpoint@1 {
                  reg = <1>;
                  // The port name of the sensor
                  remote-endpoint = <&ucam_out0>;
                  // mipi lane number，1lane is <1>, 4lane is <1 2 3 4>
                  data-lanes = <1 2 3 4>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              csidphy0_out: endpoint@0 {
                  reg = <0>;
                  // name of isp port
                  remote-endpoint = <&isp_in>;
              };
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  // name of mipi dphy port
                  remote-endpoint = <&csidphy0_out>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp0_out: endpoint@1 {
                  reg = <1>;
                  // ispp port name, isp output to ispp
                  remote-endpoint = <&ispp0_in>;
              };
          };
      };
  };
  &rkispp {
      status = "okay";
  };
  &rkispp_vir0 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          Ispp0_in: endpoint@0 {
              reg = <0>;
              // isp port name, ispp input
              remote-endpoint = <&isp0_out>;
          };
      };
  };
```

##### Plateforme RK356X {#rk356x-platform}

Prenons rk3566 isp et gc8034 4lane comme exemples pour la description :

##### Relation de lien : sensor->csi2_dphy0->isp Points de configuration {#link-relationship-sensor-csi2_dphy0-isp-configuration-points}

Nécessité de configurer les voies de données Nécessité d'activer le nœud csi2_dphy_hw

```text
      /* full mode: lane0-3 */
      gc8034: gc8034@37 {
          //Need to be consistent with the matching string in the driver
          compatible = "galaxycore,gc8034";
          status = "okay";
          // sensor I2C device address, 7 bits
          reg = <0x37>;
          // sensor mclk Source configuration
          clocks = <&cru CLK_CIF_OUT>;
          clock-names = "xvclk";
          //sensor Related power domain enable
          power-domains = <&power RK3568_PD_VI>;
          //sensor mclk pinctl set up
          pinctrl-names = "default";
          pinctrl-0 = <&cif_clk>;
          // resetPin assignment and effective level
          reset-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_LOW>;
          // powerdownPin assignment and effective level
          pwdn-gpios = <&gpio4 RK_PB2 GPIO_ACTIVE_LOW>;
          // Module number, this number should not be repeated
          rockchip,camera-module-index = <0>;
          // Module orientation, there are "back" and "front"
          rockchip,camera-module-facing = "back";
          // moudle name
          rockchip,camera-module-name = "RK-CMK-8M-2-v1";
          // lens name
          rockchip,camera-module-lens-name = "CK8401";
          port {
              gc8034_out: endpoint {
                  // csi2 dphy port name
                  remote-endpoint = <&dphy0_in>;
                  // csi2 dphy lane number，1lane is <1>, 4lane is <1 2 3 4>
                  data-lanes = <1 2 3 4>;
              };
          };
      };
      &csi2_dphy_hw {
         status = "okay";
      };
      &csi2_dphy0 {
          //csi2_dphy0 is not used simultaneously with csi2_dphy1/csi2_dphy2, mutually exclusive
          status = "okay";
          /*
           * dphy0 only used for full mode,
           * full mode and split mode are mutually exclusive
           */
          ports {
              #address-cells = <1>;
              #size-cells = <0>;
              port@0 {
                  reg = <0>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  dphy0_in: endpoint@1 {
                      reg = <1>;
                      // The port name of the sensor
                      remote-endpoint = <&gc8034_out>;
                      // csi2 dphy lane number
                      data-lanes = <1 2 3 4>;
                  };
              };
              port@1 {
                  reg = <1>;
                  #address-cells = <1>;
                  #size-cells = <0>;
                  dphy0_out: endpoint@1 {
                      reg = <1>;
                      // The port name of the isp
                      remote-endpoint = <&isp0_in>;
                  };
              };
          };
      };
  &rkisp {
      status = "okay";
  };
  &rkisp_mmu {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      port {
          #address-cells = <1>;
          #size-cells = <0>;
          isp0_in: endpoint@0 {
              reg = <0>;
              // The port name of csi2 dphy
              remote-endpoint = <&dphy0_out>;
          };
      };
  };
```

##### Lien vers le VICAP {#link-to-vicap}

##### Plateforme RV1126/RV1109 {#rv1126rv1109-platform}

Prenons l'exemple de mipi os04a10 4lane link vicap :

##### Relation de lien : capteur->csi dphy->mipi csi host->vicap Points de configuration : {#link-relationship-sensor-csi-dphy-mipi-csi-host-vicap-configuration-points}

les data-lanes doivent spécifier le nombre de voies utilisées, sinon elles ne seront pas reconnues comme de type mipi ; dphy doit être lié au nœud hôte csi.

```text
  os04a10: os04a10@36 {
          // Need to be consistent with the matching string in the driver
          compatible = "ovti,os04a10";
          // sensor I2C device address, 7 bits
          reg = <0x36>;
          // sensor mclkSource configuration
          clocks = <&cru CLK_MIPICSI_OUT>;
          clock-names = "xvclk";
          //sensor Related power domain enable
          power-domains = <&power RV1126_PD_VI>;
          avdd-supply = <&vcc_avdd>;
          dovdd-supply = <&vcc_dovdd>;
          dvdd-supply = <&vcc_dvdd>;
          //sensor mclk pinctlset up
          pinctrl-names = "rockchip,camera_default";
          pinctrl-0 = <&mipicsi_clk0>;
          // powerdownPin assignment and effective level
          pwdn-gpios = <&gpio1 RK_PD4 GPIO_ACTIVE_HIGH>;
          // Module number, this number should not be repeated
          rockchip,camera-module-index = <1>;
          // Module orientation, there are "back" and "front"
          rockchip,camera-module-facing = "front";
          // module name
          rockchip,camera-module-name = "CMK-OT1607-FV1";
          // lens name
          rockchip,camera-module-lens-name = "M12-40IRC-4MP-F16";
          // ircut name
          ir-cut = <&cam_ircut0>;
          port {
              ucam_out0: endpoint {
                  // csi2 dphy port name
                  remote-endpoint = <&mipi_in_ucam0>;
                  // csi2 dphy lane number，1lane is <1>, 4lane is  <1 2 3 4>
                  data-lanes = <1 2 3 4>;
              };
          };
      };
  &csi_dphy0 {
      //csi2_dphy0 is not simultaneous use with csi2_dphy1/csi2_dphy2 , mutually exclusive
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_in_ucam0: endpoint@1 {
                  reg = <1>;
                  // The port name of the sensor
                  remote-endpoint = <&ucam_out0>;
                  // csi2 dphy lane number
                  data-lanes = <1 2 3 4>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              csidphy0_out: endpoint@0 {
                  reg = <0>;
                  // csi2 host port name
                  remote-endpoint = <&mipi_csi2_input>;
              };
          };
      };
  };
  &mipi_csi2 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_input: endpoint@1 {
                  reg = <1>;
                  // csi2 dphy port name
                  remote-endpoint = <&csidphy0_out>;
                  // csi2 host lane number
                  data-lanes = <1 2 3 4>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  // Port name on the vicap side
                  remote-endpoint = <&cif_mipi_in>;
                  // csi2 host lane number
                  data-lanes = <1 2 3 4>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          /* MIPI CSI-2 endpoint */
          cif_mipi_in: endpoint {
              // csi2 hostport name
              remote-endpoint = <&mipi_csi2_output>;
              // vicap lane number
              data-lanes = <1 2 3 4>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          /* sditf endpoint */
          mipi_lvds_sditf: endpoint {
              //isp Virtual device port name
              remote-endpoint = <&isp_in>;
              //mipi csi2 dphy lane number, consistent with sensor
              data-lanes = <1 2 3 4>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //Endpoint name of vicap sditf
                  remote-endpoint = <&mipi_lvds_sditf>;
              };
          };
      };
  };
```

##### Plateforme RK356X {#rk356x-platform-1}

Prenons l'exemple de gc5025 2lane reliant la voie2/la voie3 de rk3566 evb2 mipi csi2 dphy :

##### Relation de lien : capteur->csi2 dphy->mipi csi host->vicap Points de configuration {#link-relationship-sensor-csi2-dphy-mipi-csi-host-vicap-configuration-points}

les data-lanes doivent spécifier le nombre de voies utilisées, sinon elles ne seront pas reconnues comme de type mipi ; dphy doit être lié au nœud hôte csi ; Besoin d'activer le nœud hw csi2 dphy.

```text
  /* split mode: lane:2/3 */
  gc5025: gc5025@37 {
          status = "okay";
          // Need to be consistent with the matching string in the driver
          compatible = "galaxycore,gc5025";
          // sensor I2C device address, 7 bits
          reg = <0x37>;
          // sensor mclkSource configuration
          clocks = <&pmucru CLK_WIFI>;
          clock-names = "xvclk";
          //sensor mclk pinctlset up
          pinctrl-names = "default";
          pinctrl-0 = <&refclk_pins>;
          // resetPin assignment and effective level
          reset-gpios = <&gpio3 RK_PA5 GPIO_ACTIVE_LOW>;
          // powerdownPin assignment and effective level
          pwdn-gpios = <&gpio3 RK_PB0 GPIO_ACTIVE_LOW>;
          //sensor Related power domain enable
          power-domains = <&power RK3568_PD_VI>;
          /*power-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;*/
          // Module number, this number should not be repeated
          rockchip,camera-module-index = <1>;
          // Module orientation, there are "back" and "front"
          rockchip,camera-module-facing = "front";
          // module name
          rockchip,camera-module-name = "TongJu";
          // lens name
          rockchip,camera-module-lens-name = "CHT842-MD";
          port {
              gc5025_out: endpoint {
                  // csi2 dphy port name
                  remote-endpoint = <&dphy2_in>;
                  // csi2 dphy lane name，2lane is <1 2>, 4lane is <1 2 3 4>
                  data-lanes = <1 2>;
              };
          };
  };
   &csi2_dphy_hw {
          status = "okay";
   };
  &csi2_dphy2 {
      //csi2_dphy0 is not used simultaneously with csi2_dphy1/csi2_dphy2, mutually
  exclusivee;can be used in parallel with csi2_dphy1
      status = "okay";
      /*
       * dphy2 only used for split mode,
       * can be used  concurrently  with dphy1
       * full mode and split mode are mutually exclusive
       */
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_in: endpoint@1 {
                  reg = <1>;
                  // The port name of the sensor
                  remote-endpoint = <&gc5025_out>;
                  // csi2 dphy lane name
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_out: endpoint@1 {
                  reg = <1>;
                  // csi2 host port name
                  remote-endpoint = <&mipi_csi2_input>;
              };
          };
      };
  };
  &mipi_csi2 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_input: endpoint@1 {
                  reg = <1>;
                  // csi2 dphy port name
                  remote-endpoint = <&dphy2_out>;
                  // csi2 host lane number
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  // vicapport name
                  remote-endpoint = <&cif_mipi_in>;
                  // csi2 host lane number
                  data-lanes = <1 2>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          cif_mipi_in: endpoint {
              // csi2 hostport name
              remote-endpoint = <&mipi_csi2_output>;
              // vicap lane number
              data-lanes = <1 2>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          /* MIPI CSI-2 endpoint */
          mipi_lvds_sditf: endpoint {
              //isp Virtual device port name
              remote-endpoint = <&isp_in>;
              //mipi csi2 dphy lane number，consistent with sensor
              data-lanes = <1 2>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //vicap mipi sditf port name
                  remote-endpoint = <&mipi_lvds_sditf>;
              };
          };
      };
  };
```

##### Interface LVDS {#lvds-interface}

##### Lien vers le VICAP {#link-to-vicap-1}

##### Plateforme RV1126/RV1109 {#rv1126rv1109-platform-1}

Prenons l'exemple de imx327 4lane, la relation de lien est la suivante :

##### Relation de lien : capteur->csi dphy->vicap Points de configuration {#link-relationship-sensor-csi-dphy-vicap-configuration-points}

dphy n'a pas besoin de se connecter au nœud hôte CSI, sinon aucune donnée ne sera reçue ; les voies de données doivent spécifier le nombre spécifique de voies utilisées, sinon aucune donnée ne sera reçue ; Le type de bus doit être configuré sur 3, sinon il ne sera pas reconnu comme une interface LVDS, entraînant un échec d'établissement de la liaison ;

```text
  imx327: imx327@1a {
          // Need to be consistent with the matching string in the driver
          compatible = "sony,imx327";
          // sensor I2C device address, 7 bits
          reg = <0x1a>;
          // sensor mclkSource configuration
          clocks = <&cru CLK_MIPICSI_OUT>;
          clock-names = "xvclk";
          //sensor Related power domain enable
          power-domains = <&power RV1126_PD_VI>;
          avdd-supply = <&vcc_avdd>;
          dovdd-supply = <&vcc_dovdd>;
          dvdd-supply = <&vcc_dvdd>;
          //sensor mclk pinctlset up
          pinctrl-names = "default";
          pinctrl-0 = <&mipicsi_clk0>;
          // powerdownPin assignment and effective level
          pwdn-gpios = <&gpio3 RK_PA6 GPIO_ACTIVE_HIGH>;
          // resetPin assignment and effective level
          reset-gpios = <&gpio1 RK_PD5 GPIO_ACTIVE_HIGH>;
          // Module number, this number should not be repeated
          rockchip,camera-module-index = <1>;
          // Module orientation, there are "back" and "front"
          rockchip,camera-module-facing = "front";
          // module name
          rockchip,camera-module-name = "CMK-OT1607-FV1";
          // lens name
          rockchip,camera-module-lens-name = "M12-4IR-4MP-F16";
          // ircut name
          ir-cut = <&cam_ircut0>;
          port {
              ucam_out0: endpoint {
                  // csi2 dphy port name
                  remote-endpoint = <&mipi_in_ucam0>;
                  // lvds lane number，1lane is <1>, 4lane is <4>，must be specified
                  data-lanes = <4>;
                  // Type of lvds interface, must be specified
                  bus-type = <3>;
              };
          };
  };
  &csi_dphy0 {
      //csi2_dphy0 is not simultaneous use with csi2_dphy1/csi2_dphy2, mutually exclusive
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_in_ucam0: endpoint@1 {
                  reg = <1>;
                  // The port name of the sensor
                  remote-endpoint = <&ucam_out0>;
                  // lvds lane number，1lane is <1>, 4lane is <4>，must be specified
                  data-lanes = <4>;
                  // Type of lvds interface, must be specified
                  bus-type = <3>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              csidphy0_out: endpoint@0 {
                  reg = <0>;
                  // vicap liteport name
                  remote-endpoint = <&cif_lite_lvds_in>;
                  // lvds lane number，1lane is <1>, 4lane is <4>，must be specified
                  data-lanes = <4>;
                  // Type of lvds interface, must be specified
                  bus-type = <3>;
              };
          };
      };
  };
  &rkcif_lite_mipi_lvds {
      status = "okay";
      port {
          /* lvds endpoint */
          cif_lite_lvds_in: endpoint {
              // csi2 dphy port name
              remote-endpoint = <&csidphy0_out>;
              //csi2 dphy lvds lane name，1lane is <1>, 4lane is <4>，must be specified
              data-lanes = <4>;
              //Type of lvds interface, must be specified
              bus-type = <3>;
          };
      };
  };
  &rkcif_lite_sditf {
      status = "okay";
      port {
          /* lvds endpoint */
          lite_sditf: endpoint {
              //isp Virtual device port name
              remote-endpoint = <&isp_in>;
              //csi2 dphy lane number， consistent with sensor
              data-lanes = <4>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //lite vicap lvds sditf port name
                  remote-endpoint = <&lite_sditf>;
              };
          };
      };
  };
```

##### Interface DVP Lien vers VICAP {#dvp-interface-link-to-vicap}

Sur la plate-forme RV1126/RV1106/RK356X, la configuration dts de chaque interface associée de DVP est la même.

##### BT601 {#bt601}

Prenons l'exemple de ar0230 BT601, la relation de lien est la suivante :

##### Relation de lien : capteur->vicap Points de configuration {#link-relationship-sensor-vicap-configuration-points}

hsync-active/vsync-active doit être configuré pour l'enregistrement asynchrone du framework v4l2 afin d'identifier l'interface BT601, si elle n'est pas configurée, elle sera identifiée comme l'interface BT656 ; pclk-sample/bus-width est facultatif ; Dans l'interface g_mbus_config du pilote du capteur, la polarité valide du hsync-acitve/vsync-active/pclk-ative du capteur de courant doit être indiquée par le drapeau, sinon les données ne seront pas reçues ; pinctrl doit être cité afin d'effectuer l'iomux correspondant pour le gpio lié au BT601, sinon cela entraînera un échec de réception des données ;

L'exemple de code de l'interface g_mbus_config est le suivant :

```text
  static int ar0230_g_mbus_config(struct v4l2_subdev *sd,
                  struct v4l2_mbus_config *config)
  {
      config->type = V4L2_MBUS_PARALLEL;
      config->flags = V4L2_MBUS_HSYNC_ACTIVE_HIGH |
              V4L2_MBUS_VSYNC_ACTIVE_HIGH |
              V4L2_MBUS_PCLK_SAMPLE_FALLING;
      return 0;
  }
```

L'exemple de configuration DTS est le suivant :

```text
  ar0230: ar0230@10 {
          // Need to be consistent with the matching string in the driver
          compatible = "aptina,ar0230";
          // sensor I2C device address, 7 bits
          reg = <0x10>;
          // sensor mclkSource configuration
          clocks = <&cru CLK_CIF_OUT>;
          clock-names = "xvclk";
          //sensor Related power domain enable
          avdd-supply = <&vcc_avdd>;
          dovdd-supply = <&vcc_dovdd>;
          dvdd-supply = <&vcc_dvdd>;
          power-domains = <&power RV1126_PD_VI>;
          // powerdownPin assignment and effective level
          pwdn-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
          /*reset-gpios = <&gpio2 RK_PC5 GPIO_ACTIVE_HIGH>;*/
          //Configure dvp related data pins and clock pins
          pinctrl-names = "default";
          pinctrl-0 = <&cifm0_dvp_ctl>;
          // Module number, this number should not be repeated
          rockchip,camera-module-index = <0>;
          // Module orientation, there are "back" and "front"
          rockchip,camera-module-facing = "back";
          // module name
          rockchip,camera-module-name = "CMK-OT0836-PT2";
          // lens name
          rockchip,camera-module-lens-name = "YT-2929";
          port {
              cam_para_out1: endpoint {
                  remote-endpoint = <&cif_para_in>;
              };
          };
  };
  &rkcif_dvp {
      status = "okay";
      port {
          /* Parallel bus endpoint */
          cif_para_in: endpoint {
              //sensor port endpoint name
              remote-endpoint = <&cam_para_out1>;
              //Sensor configuration parameters
              bus-width = <12>;
              hsync-active = <1>;
              vsync-active = <1>;
              pclk-sample = <0>;
          };
      };
  };
  &rkcif_dvp_sditf {
      status = "okay";
      port {
          /* parallel endpoint */
          dvp_sditf: endpoint {
              //isp Virtual device port name
              remote-endpoint = <&isp_in>;
              //Sensor configuration parameters
              bus-width = <12>;
              hsync-active = <1>;
              vsync-active = <1>;
              pclk-sample = <0>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //dvp sditf port name
                  remote-endpoint = <&dvp_sditf>;
              };
          };
      };
  };
```

##### BT656/BT1120 {#bt656bt1120}

L'utilisation DTS du BT656/BT1120 est la même.

Prenons ava fpga bt1120 comme exemple, la relation de lien est la suivante :

##### Relation de lien : capteur->vicap Points de configuration {#link-relationship-sensor-vicap-configuration-points-1}

Ne configurez pas hsync-active/vsync-active, sinon le framework v4l2 le reconnaîtra comme BT601 lors de l'enregistrement asynchrone ;

pclk-sample/bus-width est facultatif ;

Dans l'interface g_mbus_config du driver du capteur, la polarité valide du pclk-ative du capteur de courant doit être indiquée par le drapeau, sinon les données ne seront pas reçues ;

L'interface querystd dans v4l2_subdev_video_ops doit être implémentée, indiquant que l'interface actuelle est une interface ATSC, sinon les données ne seront pas reçues ;

pinctrl doit être cité afin d'effectuer l'iomux correspondant pour le gpio lié à bt656/bt1120, sinon cela entraînera un échec de réception des données.

L'exemple de code de l'interface g_mbus_config est le suivant :

```text
  static int avafpga_g_mbus_config(struct v4l2_subdev *sd,
                  struct v4l2_mbus_config *config)
  {
      config->type = V4L2_MBUS_BT656;
      config->flags = V4L2_MBUS_PCLK_SAMPLE_RISING;
      return 0;
  }
```

Un exemple de l'interface querystd est le suivant :

```text
  static int avafpga_querystd(struct v4l2_subdev *sd, v4l2_std_id *std)
  {
      *std = V4L2_STD_ATSC;
      return 0;
  }
```

L'exemple de configuration dts est le suivant :

```text
  avafpga: avafpga@70 {
      // Need to be consistent with the matching string in the driver
      compatible = "ava,fpga";
      // sensor I2C device address, 7 bits
      reg = <0x10>;
      // sensor mclkSource configuration
      clocks = <&cru CLK_CIF_OUT>;
      clock-names = "xvclk";
      //sensor Related power domain enable
      avdd-supply = <&vcc_avdd>;
      dovdd-supply = <&vcc_dovdd>;
      dvdd-supply = <&vcc_dvdd>;
      // powerdownPin assignment and effective level
      power-domains = <&power RV1126_PD_VI>;
      pwdn-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
      /*reset-gpios = <&gpio2 RK_PC5 GPIO_ACTIVE_HIGH>;*/
      //Configure dvp related data pins and clock pins
      pinctrl-names = "default";
      pinctrl-0 = <&cifm0_dvp_ctl>;
      // Module number, this number should not be repeated
      rockchip,camera-module-index = <0>;
      // Module orientation, there are "back" and "front"
      rockchip,camera-module-facing = "back";
      // module name
      rockchip,camera-module-name = "CMK-OT0836-PT2";
      // lens name
      rockchip,camera-module-lens-name = "YT-2929";
      port {
          cam_para_out2: endpoint {
              remote-endpoint = <&cif_para_in>;
          };
      };
  };
  &rkcif_dvp {
      status = "okay";
      port {
          /* Parallel bus endpoint */
          cif_para_in: endpoint {
              //sensor port endpoint name
              remote-endpoint = <&cam_para_out2>;
              //Sensor configuration parameters，Optional
              bus-width = <16>;
              pclk-sample = <1>;
          };
      };
  };
  &rkcif_dvp_sditf {
      status = "okay";
      port {
          /* parallel endpoint */
          dvp_sditf: endpoint {
              //isp Virtual device port name
              remote-endpoint = <&isp_in>;
              bus-width = <16>;
              pclk-sample = <1>;
          };
      };
  };
  &rkisp {
      status = "okay";
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp_in: endpoint@0 {
                  reg = <0>;
                  //dvp sditf port name
                  remote-endpoint = <&dvp_sditf>;
              };
          };
      };
  };
```

#### Enregistrement multi-capteurs {#multi-sensor-registration}

Un seul FAI matériel virtualise plusieurs appareils et traite plusieurs données brutes de capteurs en multiplexage temporel.

##### Sur la relation de liaison de la plate-forme RV1126/RV1106, isp0->ispp0 et isp1->ispp1 sont une configuration fixe RV1126.dtsi Mipi dans isp ou cif dans isp est facultatif. {#on-the-rv1126rv1106-platform-link-relationship-isp0-ispp0-and-isp1-ispp1-are-fixed-configuration-rv1126dtsi-mipi-into-isp-or-cif-into-isp-is-optional}

E.g:

##### sensor0->csi_dphy0->csi2->vicap->isp0->ispp0 sensor1->csi_dphy1->isp1->ispp1 {#sensor0-csi_dphy0-csi2-vicap-isp0-ispp0-sensor1-csi_dphy1-isp1-ispp1}

Exemple de référence arch/arm/boot/dts/RV1109-evb-ddr3-v12-facial-gate.dts gc2053->csi_dphy0->csi2->cif->isp1->ispp1 ov2718->csi_dphy1->isp0->ispp0 La configuration suivante est très importante pour différentes résolutions

```dts
&rkispp { status = "okay"; /* the max input w h and fps of mulit sensor */ max-input = <2688 1520 30>;//Take the maximum width and height and frame rate of different sensors };
```

##### Sur la plateforme RK3566/RK3568 {#on-the-rk3566rk3568-platform}

E.g:

ov5695->dphy1->isp_vir0

gc5025->dphy2->csi2->vicap->isp_vir1

```text
  ov5695: ov5695@36 {
          status = "okay";
          ...
          port {
              ov5695_out: endpoint {
                  remote-endpoint = <&dphy1_in>;
                  data-lanes = <1 2>;
              };
          };
  };
  gc5025: gc5025@37 {
          status = "okay";
          ...
          port {
              gc5025_out: endpoint {
                  remote-endpoint = <&dphy2_in>;
                  data-lanes = <1 2>;
              };
          };
  };
   &csi2_dphy_hw {
          status = "okay";
   };
  &csi2_dphy1 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy1_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&ov5695_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy1_out: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&isp0_in>;
              };
          };
      };
  };
  &csi2_dphy2 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_in: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&gc5025_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              dphy2_out: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&mipi_csi2_input>;
              };
          };
      };
  };
  &mipi_csi2 {
      status = "okay";
      ports {
          #address-cells = <1>;
          #size-cells = <0>;
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_input: endpoint@1 {
                  reg = <1>;
                  remote-endpoint = <&dphy2_out>;
                  data-lanes = <1 2>;
              };
          };
          port@1 {
              reg = <1>;
              #address-cells = <1>;
              #size-cells = <0>;
              mipi_csi2_output: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&cif_mipi_in>;
                  data-lanes = <1 2>;
              };
          };
      };
  };
  &rkcif_mipi_lvds {
      status = "okay";
      port {
          cif_mipi_in: endpoint {
              remote-endpoint = <&mipi_csi2_output>;
              data-lanes = <1 2>;
          };
      };
  };
  &rkcif_mipi_lvds_sditf {
      status = "okay";
      port {
          mipi_lvds_sditf: endpoint {
              remote-endpoint = <&isp1_in>;
              data-lanes = <1 2>;
          };
      };
  };
  &rkisp {
      status = "okay";
      /* the max input w h and fps of mulit sensor */
      max-input = <2592 1944 30>;
  };
  &rkisp_vir0 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp0_in: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&dphy1_out>;
              };
          };
      };
  };
  &rkisp_vir1 {
      status = "okay";
      ports {
          port@0 {
              reg = <0>;
              #address-cells = <1>;
              #size-cells = <0>;
              isp1_in: endpoint@0 {
                  reg = <0>;
                  remote-endpoint = <&mipi_lvds_sditf>;
              };
          };
      };
  };
```

### Description du pilote CIS {#cis-driver-description}

Le capteur de caméra utilise I2C pour interagir avec l'hôte. Le pilote du capteur est actuellement implémenté conformément au pilote de périphérique I2C. Le pilote du capteur utilise également la méthode subdev v4l2 pour interagir avec le pilote hôte.

#### Brève description du type de données {#brief-description-of-data-type}

##### structure i2c_driver {#struct-i2c_driver}

[Description]

Définir les informations du pilote de périphérique i2c

[Définition]

```text
  struct i2c_driver {
      ……
      /* Standard driver model interfaces */
      int (*probe)(struct i2c_client *, const struct i2c_device_id *);
      int (*remove)(struct i2c_client *);
      ……
      struct device_driver driver;
      const struct i2c_device_id *id_table;
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p36, table unit 176 -->

| Nom du membre | Descriptif |
| --- | --- |
| @driver | Le pilote de modèle de périphérique contient principalement le nom du pilote et le of_match_table qui correspond au dispositif enregistré par DTS. Lorsque le champ compatible dans of_match_table correspond au champ compatible dans le fichier dts, la fonction .probe sera appelée |
| @id_table | Liste des périphériques I2C pris en charge par ce pilote Si le noyau n'utilise pas les périphériques enregistrés of_match_table et dts pour la correspondance, le noyau utilise cette table pour la correspondance |
| @probe | Rappel pour la liaison de périphérique |
| @supprimer | Rappel pour la dissociation de l'appareil |

[Exemple]

```text
  #if IS_ENABLED(CONFIG_OF)
  static const struct of_device_id os04a10_of_match[] = {
      { .compatible = "ovti,os04a10" },
      {},
  };
  MODULE_DEVICE_TABLE(of, os04a10_of_match);
  #endif
  static const struct i2c_device_id os04a10_match_id[] = {
      { "ovti,os04a10", 0 },
      { },
  };
  static struct i2c_driver os04a10_i2c_driver = {
      .driver = {
          .name = OS04A10_NAME,
          .pm = &os04a10_pm_ops,
          .of_match_table = of_match_ptr(os04a10_of_match),
      },
      .probe      = &os04a10_probe,
      .remove     = &os04a10_remove,
      .id_table   = os04a10_match_id,
  };
  static int __init sensor_mod_init(void)
  {
      return i2c_add_driver(&os04a10_i2c_driver);
  }
  static void __exit sensor_mod_exit(void)
  {
      i2c_del_driver(&os04a10_i2c_driver);
  }
  device_initcall_sync(sensor_mod_init);
  module_exit(sensor_mod_exit);
```

##### structure v4l2_subdev_ops {#struct-v4l2_subdev_ops}

[Description]

Définissez les rappels opérationnels pour les sous-développeurs.

[définition]

```text
  struct v4l2_subdev_ops {
      const struct v4l2_subdev_core_ops   *core;
      ……
      const struct v4l2_subdev_video_ops  *video;
      ……
      const struct v4l2_subdev_pad_ops    *pad;
  };
```

[Membre clé]

<!-- Source: English PDF p37, table unit 186 -->

| Nom du membre | Descriptif |
| --- | --- |
| .core | Définir les rappels des opérations principales pour les sous-développeurs |
| .vidéo | Rappels utilisés lorsque le périphérique v4l a été ouvert en mode vidéo. |
| .pad | opérations au niveau du pad v4l2-subdev |

[Exemple]

```text
  static const struct v4l2_subdev_ops os04a10_subdev_ops = {
      .core   = &os04a10_core_ops,
      .video  = &os04a10_video_ops,
      .pad    = &os04a10_pad_ops,
  };
```

##### structure v4l2_subdev_core_ops {#struct-v4l2_subdev_core_ops}

[Description]

Définissez les rappels des opérations principales pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_core_ops {
      ……
      int (*s_power)(struct v4l2_subdev *sd, int on);
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
          unsigned long arg);
  #endif
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p38, table unit 195 -->

| Nom du membre | Descriptif |
| --- | --- |
| .s_power | met le sous-appareil en mode économie d'énergie (en == 0) ou en mode fonctionnement normal (en == 1). |
| .ioctl | appelé à la fin du gestionnaire de syscall ioctl() au coeur V4L2.utilisé pour fournir un support pour les ioctls privés utilisés sur le pilote. |
| .compat_ioctl32 | appelé quand une application 32 bits utilise un noyau 64 bits, afin de corriger les données transmises depuis/vers l'espace utilisateur.afin de corriger les données transmises depuis/vers l'espace utilisateur. |

[Exemple]

```text
  static const struct v4l2_subdev_core_ops os04a10_core_ops = {
      .s_power = os04a10_s_power,
      .ioctl = os04a10_ioctl,
  #ifdef CONFIG_COMPAT
      .compat_ioctl32 = os04a10_compat_ioctl32,
  #endif
  };
```

##### À l'heure actuelle, l'ioctl privé suivant est utilisé pour réaliser la requête d'informations sur le module et le paramètre de requête d'informations OTP {#at-present-the-following-private-ioctl-is-used-to-realize-the-query-of-module-information-and-the-query-setting-of-otp-information}

<!-- Source: English PDF p39, table unit 199 -->

| Ioctl privé | descriptif |
| --- | --- |
| RKMODULE_GET_MODULE_INFO | Obtenez des informations sur le module, consultez la structure rkmodule_inf; |
| RKMODULE_AWB_CFG | Fonction de compensation du capteur de commutation pour AWB; si le module ne brûle pas la valeur AWB dorée, vous pouvez le définir ici; pour plus de détails, veuillez consulter rkmodule struct awb_cfg; |
| RKMODULE_LSC_CFG | Fonction de compensation du capteur de commutation pour LSC; référence à la structure rkmodule_lsc_cfg; |
| PREISP_CMD_SET_HDRAE_EXP | Contient l'exposition au HDR, la structure de référence détaillée preisp_hdrae_exp_s |
| RKMODULE_SET_HDR_CFG | Réglez le mode HDR pour basculer entre les modes normal et HDR. Nécessité de conduire pour s'adapter aux groupes d'informations de configuration normaux et HDR 2, veuillez consulter la structure rkmodule_hdr_cfg pour plus de détails |
| RKMODULE_GET_HDR_CFG | Pour obtenir le mode HDR actuel, veuillez consulter la structure rkmodule_hdr_cfg pour plus de détails. |
| RKMODULE_SET_CONVERSION_GAIN | Régler le gain de conversion du mode linéaire, comme le capteur imx347, os04a10 avec fonction gain de conversion, si le capteur ne supporte pas le gain de conversion, il peut ne pas être implémenté |

##### structure v4l2_subdev_video_ops {#struct-v4l2_subdev_video_ops}

[Description]

Rappels utilisés lorsque le périphérique v4l a été ouvert en mode vidéo.

[Définition]

```text
  struct v4l2_subdev_video_ops {
      ……
      int (*s_stream)(struct v4l2_subdev *sd, int enable);
      ……
      int (*g_frame_interval)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_frame_interval *interval);
      int (*g_mbus_config)(struct v4l2_subdev *sd,
                 struct v4l2_mbus_config *cfg);
   ……
  };
```

[Membre clé]

<!-- Source: English PDF p40, table unit 206 -->

| Nom du membre | Descriptif |
| --- | --- |
| .g_frame_interval | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_G_FRAME_INTERVAL |
| .s_stream | utilisé pour informer le pilote qu'un flux vidéo va démarrer ou s'est arrêté |
| .g_mbus_config | obtenir les configurations Mediabus prises en charge |

[Exemple]

```text
  static const struct v4l2_subdev_video_ops os04a10_video_ops = {
      .s_stream = os04a10_s_stream,
      .g_frame_interval = os04a10_g_frame_interval,
      .g_mbus_config = os04a10_g_mbus_config,
  };
```

##### structure v4l2_subdev_pad_ops {#struct-v4l2_subdev_pad_ops}

[Description]

opérations au niveau du pad v4l2-subdev

[Définition]

```text
  struct v4l2_subdev_pad_ops {
      ……
      int (*enum_mbus_code)(struct v4l2_subdev *sd,
                 struct v4l2_subdev_pad_config *cfg,
                 struct v4l2_subdev_mbus_code_enum *code);
      int (*enum_frame_size)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_frame_size_enum *fse);
      int (*get_fmt)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_format *format);
      int (*set_fmt)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_format *format);
      int (*enum_frame_interval)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_frame_interval_enum *fie);
      int (*get_selection)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_selection *sel);
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p41, table unit 215 -->

| Nom du membre | Descriptif |
| --- | --- |
| . enum_mbus_code | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_ENUM_MBUS_CODE. |
| . enum_frame_size | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_ENUM_FRAME_SIZE. |
| .s_fmt | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_S_FMT. |
| .g_fmt | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_G_FMT |
| .enum_frame_interval | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_ENUM_FRAME_INTERVAL(). |
| .get_selection | rappel pour le code du gestionnaire ioctl VIDIOC_SUBDEV_G_SELECTION(). |

[Exemple]

```text
  static const struct v4l2_subdev_pad_ops os04a10_pad_ops = {
      .enum_mbus_code = os04a10_enum_mbus_code,
      .enum_frame_size = os04a10_enum_frame_sizes,
      .enum_frame_interval = os04a10_enum_frame_interval,
      .get_fmt = os04a10_get_fmt,
      .set_fmt = os04a10_set_fmt,
  };
```

##### structure v4l2_ctrl_ops {#struct-v4l2_ctrl_ops}

[Description]

Les opérations de contrôle que le pilote doit assurer.

[Définition]

```text
  struct v4l2_ctrl_ops {
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

[Membre clé]

<!-- Source: English PDF p41, table unit 224 -->

| Nom du membre | Descriptif |
| --- | --- |
| .s_ctrl | définit réellement la nouvelle valeur de contrôle. |

[Exemple]

```text
  static const struct v4l2_ctrl_ops os04a10_ctrl_ops = {
      .s_ctrl = os04a10_set_ctrl,
  };
```

Le pilote RKISP nécessite l'utilisation de contrôles utilisateur fournis par le framework. Le pilote du capteur de caméra doit implémenter les fonctions de contrôle suivantes, reportez-vous à la liste de contrôles 1 du pilote CIS V4L2.

##### structure xxxx_mode {#struct-xxxx_mode}

[Description]

Le capteur peut prendre en charge les informations de chaque mode.

Cette structure est souvent visible dans le pilote du capteur, bien qu'elle ne soit pas requise par la norme v4l2.

[Définition]

```text
  struct xxxx_mode {
      u32 bus_fmt;
      u32 width;
      u32 height;
      struct v4l2_fract max_fps;
      u32 hts_def;
      u32 vts_def;
      u32 exp_def;
      const struct regval *reg_list;
      u32 hdr_mode;
      u32 vc[PAD_MAX];
  };
```

[Membre clé]

<!-- Source: English PDF p42, table unit 235 -->

| Nom du membre | Descriptif |
| --- | --- |
| .bus_fmt | Format de sortie du capteur, référence table MEDIA_BUS_FMT |
| .largeur | La largeur d'image effective, qui doit être compatible avec la sortie de largeur du capteur actuellement configuré |
| .hauteur | La hauteur d'image effective, qui doit être compatible avec la sortie en hauteur du capteur actuellement configuré |
| .max_fps | Image FPS, le dénominateur/numérateur est fps |
| hts_def | HTS par défaut, qui correspond à la largeur effective de l'image + HBLANK |
| vts_def | VTS par défaut, qui est la hauteur effective de l'image + VBLANK |
| exp_def | Temps d'exposition par défaut |
| *reg_list | Liste d'inscription |
| .hdr_mode | Mode de travail du capteur, mode linéaire de support, synthèse à deux images HDR, synthèse à trois images HDR |
| .vc[PAD_MAX] | Configurer le canal MIPI VC |

[Exemple]

```text
   enum os04a10_max_pad {
      PAD0, /* link to isp */
      PAD1, /* link to csi rawwr0 | hdr x2:L x3:M */
      PAD2, /* link to csi rawwr1 | hdr    x3:L */
      PAD3, /* link to csi rawwr2 | hdr x2:M x3:S */
      PAD_MAX,
  };
  static const struct os04a10_mode supported_modes[] = {
      {
          .bus_fmt = MEDIA_BUS_FMT_SBGGR12_1X12,
          .width = 2688,
          .height = 1520,
          .max_fps = {
              .numerator = 10000,
              .denominator = 300372,
          },
          .exp_def = 0x0240,
          .hts_def = 0x05c4 * 2,
          .vts_def = 0x0984,
          .reg_list = os04a10_linear12bit_2688x1520_regs,
          .hdr_mode = NO_HDR,
          .vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_0,
      }, {
          .bus_fmt = MEDIA_BUS_FMT_SBGGR12_1X12,
          .width = 2688,
          .height = 1520,
          .max_fps = {
              .numerator = 10000,
              .denominator = 225000,
          },
          .exp_def = 0x0240,
          .hts_def = 0x05c4 * 2,
          .vts_def = 0x0658,
          .reg_list = os04a10_hdr12bit_2688x1520_regs,
          .hdr_mode = HDR_X2,
          .vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_1,
          .vc[PAD1] = V4L2_MBUS_CSI2_CHANNEL_0,//L->csi wr0
          .vc[PAD2] = V4L2_MBUS_CSI2_CHANNEL_1,
          .vc[PAD3] = V4L2_MBUS_CSI2_CHANNEL_1,//M->csi wr2
      },
  };
```

##### structure v4l2_mbus_framefmt {#struct-v4l2_mbus_framefmt}

[Description]

format de trame sur le bus multimédia

[Définition]

```text
  struct v4l2_mbus_framefmt {
      __u32           width;
      __u32           height;
      __u32           code;
      __u32           field;
      __u32           colorspace;
      __u16           ycbcr_enc;
      __u16           quantization;
      __u16           xfer_func;
      __u16           reserved[11];
  };
```

[Membre clé]

<!-- Source: English PDF p44, table unit 245 -->

| Nom du membre | Descriptif |
| --- | --- |
| largeur | Largeur du cadre |
| hauteur | Hauteur du cadre |
| coder | Référence à la table MEDIA_BUS_FMT |
| champ | V4L2_FIELD_NONE: Mode de sortie du cadre V4L2_FIELD_INTERLACED: Mode de sortie du champ |

[Exemple]

##### structure rkmodule_base_inf {#struct-rkmodule_base_inf}

[Description]

Informations de base sur le module, la couche supérieure utilise ces informations pour correspondre au QI

[Définition]

```text
  struct rkmodule_base_inf {
      char sensor[RKMODULE_NAME_LEN];
      char module[RKMODULE_NAME_LEN];
      char lens[RKMODULE_NAME_LEN];
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p44, table unit 253 -->

| Nom du membre | Descriptif |
| --- | --- |
| capteur | nom du capteur, obtenu à partir du pilote du capteur |
| modules | nom du module, obtenu à partir de la configuration DTS, soumis aux données du module |
| lentille | Nom de l'objectif, obtenu à partir de la configuration DTS, soumis aux données du module |

[Exemple]

##### structure rkmodule_fac_inf {#struct-rkmodule_fac_inf}

[Description]

Informations d'usine du module OTP

[Définition]

```text
  struct rkmodule_fac_inf {
      __u32 flag;
      char module[RKMODULE_NAME_LEN];
      char lens[RKMODULE_NAME_LEN];
      __u32 year;
      __u32 month;
      __u32 day;
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p45, table unit 261 -->

| Nom du membre | Descriptif |
| --- | --- |
| drapeau | Si les informations du groupe sont valides ou non |
| modules | nom du module, obtenir le numéro de l'OTP, obtenir le nom du module à partir du numéro |
| lentille | Nom de l'objectif, obtenez le numéro d'OTP, obtenez le nom de l'objectif à partir du numéro |
| année | Année de production, comme 12 pour 2012 |
| mois | Mois de production |
| jour | Date de fabrication |

[Exemple]

##### structure rkmodule_awb_inf {#struct-rkmodule_awb_inf}

[Description]

Informations de mesure du module OTP awb

[Définition]

```text
  struct rkmodule_awb_inf {
      __u32 flag;
      __u32 r_value;
      __u32 b_value;
      __u32 gr_value;
      __u32 gb_value;
      __u32 golden_r_value;
      __u32 golden_b_value;
      __u32 golden_gr_value;
      __u32 golden_gb_value;
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p46, table unit 269 -->

| Nom du membre | Descriptif |
| --- | --- |
| drapeau | Si les informations du groupe sont valides ou non |
| r_value | Informations de mesure AWB R du module actuel |
| b_value | Informations de mesure AWB B du module actuel |
| gr_value | Informations de mesure AWB GR du module actuel |
| gb_value | Informations de mesure AWB GB du module actuel |
| golden_r_value | Informations de mesure AWB R d'un module type, si ce n'est pas programmé, réglé à 0 |
| golden_b_value | Informations de mesure AWB B d'un module type, si ce n'est pas programmé, réglé à 0 |
| golden_gr_value | Informations de mesure AWB GR d'un module type, si elle n'est pas programmée, réglé à 0 |
| golden_gb_value | Informations de mesure AWB GB d'un module type, si elle n'est pas programmée, réglé à 0 |

[Exemple]

##### structure rkmodule_lsc_inf {#struct-rkmodule_lsc_inf}

[Description]

Informations de mesure du module OTP lsc

[Définition]

```text
  struct rkmodule_lsc_inf {
      __u32 flag;
      __u16 lsc_w;
      __u16 lsc_h;
      __u16 decimal_bits;
      __u16 lsc_r[RKMODULE_LSCDATA_LEN];
      __u16 lsc_b[RKMODULE_LSCDATA_LEN];
      __u16 lsc_gr[RKMODULE_LSCDATA_LEN];
      __u16 lsc_gb[RKMODULE_LSCDATA_LEN];
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p47, table unit 277 -->

| Nom du membre | Descriptif |
| --- | --- |
| drapeau | Si les informations du groupe sont valides ou non |
| lsc_w | La largeur réelle de la table lsc |
| lsc_h | hauteur réelle de la table lsc |
| decimal_bits | Le nombre de décimales des informations de mesure lsc, si elles ne sont pas disponibles, le fixe à 0 |
| lsc_r | informations de mesure lsc r |
| lsc_b | informations de mesure lsc b |
| lsc_gr | informations sur la mesure lsc gr |
| lsc_gb | informations de mesure lsc gb |

[Exemple]

##### structure rkmodule_af_inf {#struct-rkmodule_af_inf}

[Description]

Module OTP af informations de mesure

[Définition]

```text
  struct rkmodule_af_inf {
      __u32 flag; // Whether this group of information is a valid flag
      __u32 vcm_start; // vcm start current
      __u32 vcm_end; // vcm termination current
      __u32 vcm_dir; // vcm measurement direction
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p47, table unit 285 -->

| Nom du membre | Descriptif |
| --- | --- |
| drapeau | Si les informations du groupe sont valides ou non |
| vcm_start | vcm démarrer le courant |
| vcm_end | courant de fin vcm |
| vcm_dir | direction de détermination du vcm |

[Exemple]

##### structure rkmodule_inf {#struct-rkmodule_inf}

[Description]

Informations sur les modules

[Définition]

```text
  struct rkmodule_inf {
      struct rkmodule_base_inf base;
      struct rkmodule_fac_inf fac;
      struct rkmodule_awb_inf awb;
      struct rkmodule_lsc_inf lsc;
      struct rkmodule_af_inf af;
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p48, table unit 293 -->

| Nom du membre | Descriptif |
| --- | --- |
| base | Informations de base sur les modules |
| fac | Informations sur l'usine du module OTP |
| awb | Informations de mesure du module OTP awb |
| lsc | Informations de mesure du module OTP lsc |
| un | Module OTP af informations de mesure |

[Exemple]

##### structure rkmodule_awb_cfg {#struct-rkmodule_awb_cfg}

[Description]

Informations de configuration du module OTP awb

[Définition]

```text
  struct rkmodule_awb_cfg {
      __u32 enable;
      __u32 golden_r_value;
      __u32 golden_b_value;
      __u32 golden_gr_value;
      __u32 golden_gb_value;
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p48, table unit 301 -->

| Nom du membre | Descriptif |
| --- | --- |
| activer | Identifie si la correction awb est activée |
| golden_r_value | Informations de mesure AWB R d'un module typique |
| golden_b_value | Informations de mesure AWB B d'un module typique |
| golden_gr_value | Informations de mesure AWB GR d'un module typique |
| golden_gb_value | Informations de mesure AWB GB d'un module typique |

[Exemple]

##### structure rkmodule_lsc_cfg {#struct-rkmodule_lsc_cfg}

[Description]

Informations de configuration du module OTP lsc

[Définition]

```text
  struct rkmodule_lsc_cfg {
      __u32 enable;
  } __attribute__ ((packed));
```

[Membre clé]

<!-- Source: English PDF p49, table unit 309 -->

| Nom du membre | Descriptif |
| --- | --- |
| activer | Identifie si la correction lsc est activée |

[Exemple]

##### structure rkmodule_hdr_cfg {#struct-rkmodule_hdr_cfg}

[Description]

informations de configuration hdr

[Définition]

```text
  struct rkmodule_hdr_cfg {
      __u32 hdr_mode;
      struct rkmodule_hdr_esp esp;
  } __attribute__ ((packed));
  struct rkmodule_hdr_esp {
      enum hdr_esp_mode mode;
      union {
          struct {
              __u32 padnum;
              __u32 padpix;
          } lcnt;
          struct {
              __u32 efpix;
              __u32 obpix;
          } idcd;
      } val;
  };
```

[Membre clé]

<!-- Source: English PDF p50, table unit 317 -->

| Nom du membre | Descriptif |
| --- | --- |
| hdr_mode | NO_HDR=0 //mode normal HDR_X2=5 //hdr 2 mode image HDR_X3=6 //hdr 3 mode image |
| structure rkmodule_hdr_esp | mode spécial hdr |
| enum hdr_esp_mode | HDR_NORMAL_VC=0 //Normal mode de canal virtuel HDR_LINE_CNT=1 //mode de compteur de ligne (AR0239) HDR_ID_CODE=2 //mode de code d'identification(IMX327) |

[Exemple]

##### structure preisp_hdrae_exp_s {#struct-preisp_hdrae_exp_s}

[Description]

Paramètres d'exposition au HDR

[Définition]

```text
  struct preisp_hdrae_exp_s {
      unsigned int long_exp_reg;
      unsigned int long_gain_reg;
      unsigned int middle_exp_reg;
      unsigned int middle_gain_reg;
      unsigned int short_exp_reg;
      unsigned int short_gain_reg;
      unsigned int long_exp_val;
      unsigned int long_gain_val;
      unsigned int middle_exp_val;
      unsigned int middle_gain_val;
      unsigned int short_exp_val;
      unsigned int short_gain_val;
      unsigned char long_cg_mode;
      unsigned char middle_cg_mode;
      unsigned char short_cg_mode;
  };
```

[Membre clé]

<!-- Source: English PDF p51, table unit 325 -->

| Nom du membre | Descriptif |
| --- | --- |
| long_exp_reg | Valeur du registre de l'exposition à long terme |
| long_gain_reg | Valeur du registre de gain de cadre long |
| middle_exp_reg | Valeur du registre d'exposition à l'image moyenne |
| middle_gain_reg; | Valeur du registre de gain de cadre intermédiaire |
| short_exp_reg | Valeur du registre de l'exposition à la base de données |
| short_gain_reg | Valeur du registre des gains de cadre court |
| long_cg_mode | Gain de conversion à long cadre, 0 LCG, 1 HCG |
| middle_cg_mode | gain de conversion du cadre intermédiaire, 0 LCG, 1 HCG |
| short_cg_mode | Gain de conversion de cadre court, 0 LCG, 1 HCG |

[Description]

Dans la structure preisp_hdrae_exp_s, vous devez seulement prêter attention à plusieurs paramètres décrits par [claviers clés]. La formule pour convertir des valeurs d'exposition et de gain en registres est en iq xml. Veuillez vous référer à la description du format iq xml pour une conversion spécifique. Le gain de conversion nécessite que le capteur lui-même supporte cette fonction. Si ne pas prendre en charge le gain de conversion, vous n'avez pas besoin de prêter attention au paramètre de conversion, Pour HDR2X, vous devez définir les paramètres d'image moyenne et d'image courte passés dans le registre des paramètres d'exposition correspondant aux deux cadres de sortie du capteur.

[Exemple]

#### Description sommaire de l'API {#api-brief-description}

##### xxxx_set_fmt {#xxxx_set_fmt}

[description]

Réglez le format de sortie du capteur.

[grammaire]

```text
  static int xxxx_set_fmt(struct v4l2_subdev *sd,
                          struct v4l2_subdev_pad_config *cfg,
                          struct v4l2_subdev_format *fmt)
```

[paramètre]

<!-- Source: English PDF p51, table unit 337 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| *cfg | pointeur de structure d'information de la table subdev | entrée |
| *fmt | Pointeur de structure format bus multimédia niveau Pad | Entrée |

[valeur de retour]

<!-- Source: English PDF p52, table unit 339 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### xxxx_get_fmt {#xxxx_get_fmt}

[description]

Obtenez le format de sortie du capteur.

[grammaire]

```text
  static int xxxx_get_fmt(struct v4l2_subdev *sd,
                          struct v4l2_subdev_pad_config *cfg,
                          struct v4l2_subdev_format *fmt)
```

[paramètre]

<!-- Source: English PDF p52, table unit 346 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| *cfg | pointeur de structure d'information de la table subdev | entrée |
| *fmt | Pointeur de structure format bus multimédia niveau Pad | Sortie |

[valeur de retour]

<!-- Source: English PDF p52, table unit 348 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

référence au tableau MEDIA_BUS_FMT

##### xxxx_enum_mbus_code {#xxxx_enum_mbus_code}

[description]

Énumérer le format de sortie du bus.

[grammaire]

```text
  static int xxxx_enum_mbus_code(struct v4l2_subdev *sd,
                                 struct v4l2_subdev_pad_config *cfg,
                                 struct v4l2_subdev_mbus_code_enum *code)
```

[paramètre]

<!-- Source: English PDF p53, table unit 356 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| *cfg | pointeur de structure d'information de la table subdev | entrée |
| *code | format de bus média pointeur de structure de dénombrement | sortie |

[valeur de retour]

<!-- Source: English PDF p53, table unit 358 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

Le tableau suivant résume le format correspondant de différents types d'images, se référer à MEDIA_BUS_FMT 表

##### xxxx_enum_frame_sizes {#xxxx_enum_frame_sizes}

[description]

Énumérer la taille de sortie du capteur.

[grammaire]

```text
  static int xxxx_enum_frame_sizes(struct v4l2_subdev *sd,
                              struct v4l2_subdev_pad_config *cfg,
                              struct v4l2_subdev_frame_size_enum *fse)
```

[paramètre]

<!-- Source: English PDF p53, table unit 366 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| *cfg | pointeur de structure d'information de la table subdev | entrée |
| *fs | média bus structure structure pointeur | sortie |

[valeur de retour]

<!-- Source: English PDF p53, table unit 368 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### xxxx_g_frame_interval {#xxxx_g_frame_interval}

[description]

Obtenez la sortie du capteur fps.

[grammaire]

```text
  static int xxxx_g_frame_interval(struct v4l2_subdev *sd,
                                   struct v4l2_subdev_frame_interval *fi)
```

[paramètre]

<!-- Source: English PDF p54, table unit 375 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| *fi | pointeur de structure de fréquence d'images au niveau du pad | sortie |

[valeur de retour]

<!-- Source: English PDF p54, table unit 377 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### xxxx_s_stream {#xxxx_s_stream}

[description]

Définissez l’entrée et la sortie du flux.

[grammaire]

```text
  static int xxxx_s_stream(struct v4l2_subdev *sd, int on)
```

[paramètre]

<!-- Source: English PDF p54, table unit 384 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| sur | 1 : Démarrer la sortie du flux ; 0 : Arrêter la sortie du flux | Entrée |

[valeur de retour]

<!-- Source: English PDF p54, table unit 386 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### xxxx_runtime_resume {#xxxx_runtime_resume}

[description]

La fonction de rappel lorsque le capteur est allumé.

[grammaire]

```text
  static int xxxx_runtime_resume(struct device *dev)
```

[paramètre]

<!-- Source: English PDF p55, table unit 393 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *développeur | pointeur de structure de périphérique | entrée |

[valeur de retour]

<!-- Source: English PDF p55, table unit 395 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### xxxx_runtime_suspend {#xxxx_runtime_suspend}

[description]

La fonction de rappel lorsque le capteur est éteint.

[grammaire]

```text
  static int xxxx_runtime_suspend(struct device *dev)
```

[paramètre]

<!-- Source: English PDF p55, table unit 402 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *développeur | pointeur de structure de périphérique | entrée |

[valeur de retour]

<!-- Source: English PDF p55, table unit 404 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### xxxx_set_ctrl {#xxxx_set_ctrl}

[description]

Définissez la valeur de chaque contrôle.

[grammaire]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p56, table unit 411 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure v4l2_ctrl | entrée |

[valeur de retour]

<!-- Source: English PDF p56, table unit 413 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### xxx_enum_frame_interval {#xxx_enum_frame_interval}

[description]

Énumérez les paramètres d’intervalle de trame pris en charge par le capteur.

[grammaire]

```text
  static int xxxx_enum_frame_interval(struct v4l2_subdev *sd,
                      struct v4l2_subdev_pad_config *cfg,
                      struct v4l2_subdev_frame_interval_enum *fie)
```

[paramètre]

<!-- Source: English PDF p56, table unit 420 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | Instance de sous-appareil | Entrée |
| *cfg | paramètres de configuration des pads | entrée |
| *fie | Paramètre d'intervalle de trame | Sortie |

[valeur de retour]

<!-- Source: English PDF p56, table unit 422 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### xxxx_g_mbus_config {#xxxx_g_mbus_config}

[description]

Obtenez la configuration de bus prise en charge. Par exemple, lorsque MIPI est utilisé, lorsque le capteur prend en charge plusieurs modes de transmission MIPI, les paramètres peuvent être téléchargés en fonction du mode MIPI actuellement utilisé par le capteur.

[grammaire]

```text
  static int xxxx_g_mbus_config(struct v4l2_subdev *sd,
                  struct v4l2_mbus_config *config)
```

[paramètre]

<!-- Source: English PDF p57, table unit 429 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *configuration | Paramètres de configuration du bus | Sortie |

[valeur de retour]

<!-- Source: English PDF p57, table unit 431 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### xxxx_get_selection {#xxxx_get_selection}

[description]

Configurez les paramètres de recadrage. La largeur de l'entrée ISP nécessite un alignement de 16 et la hauteur un alignement de 8. Pour la résolution de sortie du capteur qui ne correspond pas à l'alignement ou si la résolution de sortie du capteur n'est pas une résolution standard, cette fonction peut être implémentée pour recadrer la résolution isp d'entrée.

[grammaire]

```text
  static int xxxx_get_selection(struct v4l2_subdev *sd,
  struct v4l2_subdev_pad_config *cfg,
  struct v4l2_subdev_selection *sel)
```

[paramètre]

<!-- Source: English PDF p57, table unit 438 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | Instance de sous-appareil | Entrée |
| *cfg | paramètres de configuration des pads | entrée |
| *sél. | Paramètres de coupe | Sortie |

[valeur de retour]

<!-- Source: English PDF p57, table unit 440 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

#### Piloter les étapes de migration {#drive-migration-steps}

##### 1. Implémentez la partie pilote de sous-périphérique I2C standard. {#1-implement-the-standard-i2c-sub-device-driver-part}

1.1 Implémentez les membres suivants selon les instructions de la struct i2c_driver :

struct pilote.nom

struct pilote.pm

pilote de structure. of_match_table

fonction de la sonde

supprimer la fonction

1.2 Description détaillée de la mise en œuvre de la fonction sonde : 1). L'acquisition de ressources d'équipement CIS consiste principalement à analyser les ressources définies dans le fichier DTS, se référer à l'enregistrement des appareils CIS (DTS).

1.1) Définition de ressource privée RK, la méthode de nommage est la suivante: rockchip, camera-module-xxx, cette partie de la ressource sera téléchargée sur le camera_engine en mode utilisateur par le pilote pour déterminer la correspondance des paramètres d'effet IQ;

1.2) Définition des ressources en matériel du SIC, les pilotes de référence liés au RK comprennent généralement les éléments suivants :

<!-- Source: English PDF p58, table unit 452 -->

| Nom du membre | Descriptif |
| --- | --- |
| Horloge de référence du dispositif SIC | La solution d'oscillateur de cristal externe indépendant n'a pas besoin d'être obtenue. La conception de référence RK utilise généralement l'horloge de sortie AP. Cette solution doit être obtenue, et le nom général est xvclk |
| Contrôle de l'appareil CIS GPIO | Par exemple : Pin de resst, Pin de Powerdown |
| Alimentation électrique de contrôle de l'équipement du SIC | Selon la conception matérielle réelle, obtenir des ressources de contrôle de l'énergie logicielles correspondantes, comme gpio, régulateur |

1.3) Vérification du numéro d'identification du dispositif de SIC. Après avoir obtenu les ressources nécessaires par les étapes ci-dessus, il est recommandé que le pilote lise le numéro d'identification du périphérique pour vérifier l'exactitude du matériel. Bien sûr, cette étape n'est pas nécessaire.

1.4) Initialisation du matériel de la CEI v412 et des entités médiatiques;

v4l2 sous-appareil: v4l2_i2c_subdev_init, RK CIS driver exige que subdev ait son propre nœud de périphérique pour le mode utilisateur rk_aiq pour accéder, et réaliser le contrôle d'exposition à travers ce noeud de périphérique;

entité média: media_entity_init

2\. Se référer aux instructions de structure v4l2_subdev_ops pour mettre en œuvre le pilote de sous-dispositif v412, qui implémente principalement les 3 membres suivants:

```text
  struct v4l2_subdev_core_ops
  struct v4l2_subdev_video_ops
  struct v4l2_subdev_pad_ops
```

2.1 Voir la structure v4l2_subdev_core_ops pour expliquer l'implémentation de sa fonction callback, qui implémente principalement les callbacks suivants :

```text
.s_power.ioctl
.compat_ioctl32
```

Les commandes de contrôle privé RK mises en œuvre principalement par ioctl impliquent:

<!-- Source: English PDF p59, table unit 464 -->

| Nom du membre | Descriptif |
| --- | --- |
| RKMODULE_GET_MODULE_INFO | Les informations du module définies par le fichier DTS (nom du module, etc.), télécharger camera_engine via cette commande |
| RKMODULE_AWB_CFG | Lorsque les informations du module OTP sont activées, le camera_engine transmet la valeur d'étalonnage AWB typique du module par cette commande, et le pilote CIS est responsable de la comparaison avec la valeur d'étalonnage AWB du module actuel, puis génère la valeur R/B Gain et la met au module CIS MWB; |
| RKMODULE_LSC_CFG | Lorsque les informations du module OTP sont activées, camera_engine contrôle la valeur d'étalonnage LSC à activer par cette commande; |
| PREISP_CMD_SET_HDRAE_EXP | Consultez ce document pour plus de détails sur les paramètres d'exposition HDR struct preisp_hdrae_exp_s |
| RKMODULE_SET_HDR_CFG | Réglez le mode HDR, peut réaliser normal et commutateur HDR, besoin de conduire pour adapter HDR et 2 ensembles normaux d'informations de configuration, s'il vous plaît se référer à ce document pour les détails struct rkmodule_hdr_cfg |
| RKMODULE_GET_HDR_CFG | Obtenez le mode HDR actuel et référez-vous à ce document struct rkmodule_hdr_cfg |
| RKMODULE_SET_CONVERSION_GAIN | Régler le gain de conversion du mode linéaire, comme le capteur imx347, os04a10 avec fonction de gain de conversion, gain de conversion élevé peut obtenir un meilleur rapport signal-bruit sous faible illumination, si le capteur ne supporte pas gain de conversion, il peut ne pas être réalisé |

2.2 Se référer à la structure v4l2_subdev_video_ops pour expliquer la réalisation de sa fonction callback, qui réalise principalement les fonctions callback suivantes :

<!-- Source: English PDF p60, table unit 466 -->

| Nom du membre | Descriptif |
| --- | --- |
| .s_stream | La fonction pour changer le flux de données. Pour mipi clk est un mode continu, le flux de données doit être ouvert dans cette fonction de callback. Si le flux de données est ouvert à l'avance, le statut de LP MIPI ne sera pas reconnu |
| .g_frame_interval | Obtenez les paramètres de l'intervalle d'images (taux d'images) |
| .g_mbus_config | Obtenez la configuration du bus. Pour l'interface MIPI, si le pilote du capteur prend en charge différentes configurations de voies ou prend en charge HDR, cette interface retourne la configuration MIPI en mode de travail du capteur actuel |

2.3 Se référer à la structure v4l2_subdev_pad_ops pour expliquer la réalisation de sa fonction callback, principalement pour réaliser les fonctions callback suivantes :

<!-- Source: English PDF p60, table unit 468 -->

| Nom du membre | Descriptif |
| --- | --- |
| .enum_mbus_code | Énumérer les formats de données pris en charge par le pilote actuel du SIC |
| .enum_frame_size | Énumérer les résolutions appuyées par le pilote actuel de la CEI |
| .get_fmt | Le pilote RKISP obtient la sortie de format de données par CIS par ce callback, qui doit être réalisé; pour la définition de type de données sortie par capteur Bayer brut, capteur SOC yuv et capteur BW brut, veuillez consulter le tableau MEDIA_BUS_FMT pour le mode de sortie sur le terrain Support, consultez la définition de struct v4l2_mbus_framefmt; |
| .set_fmt | Définir le format de données de sortie et la résolution du pilote CIS, qui doit être réalisé |
| .enum_frame_interval | Énumérer l'intervalle de trame supporté par le capteur, y compris la résolution |
| .get_selection | Configurer les paramètres de recadrage, la largeur de l'entrée ISP nécessite 16 alignements et la hauteur 8 alignements |

2.4 Se référer à la description de la structure v4l2_ctrl_ops à mettre en œuvre, principalement mettre en œuvre les callbacks suivants

<!-- Source: English PDF p60, table unit 470 -->

| Nom du membre | Descriptif |
| --- | --- |
| .s_ctrl | Le pilote RKISP et camera_engine réalisent le contrôle d'exposition CIS en définissant différentes commandes; |

Consultez la liste des commandes V4L2 du pilote CIS pour mettre en œuvre chaque ID de contrôle. Les ID suivants appartiennent à la catégorie d'acquisition d'informations, et cette partie de l'implémentation est mise en œuvre conformément aux contrôles standard de menu entier;

<!-- Source: English PDF p61, table unit 472 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_LINK_FREQ | Voir la définition standard de la liste de commandes du pilote V4L2 de inCIS, actuellement le pilote RKISP obtient la fréquence de bus MIPI selon cette commande; |
| V4L2_CID_PIXEL_RATE | Pour le bus MIPI: pixel_rate = link_freq * 2 * nr_of_lanes / bits_per_sample |
| V4L2_CID_HBLANK | Voir la définition standard inCIS pilote V4L2-commandes liste |
| V4L2_CID_VBLANK | Reportez-vous à la définition standard dans la liste des commandes du pilote CIS V4L2. |

RK camera_engine obtiendra les informations nécessaires pour calculer l'exposition via la commande ci-dessus, et la formule impliquée est la suivante :

##### Formule {#formula}

```text
line_time = HTS / PIXEL_RATE;
PIXEL_RATE = HTS * VTS * FPS
HTS = sensor_width_out + HBLANK;
VTS = sensor_height_out + VBLANK;
```

Parmi eux, les identifiants suivants appartiennent à la catégorie de contrôle, et RK camera_engine contrôle CIS via ce type de commande

<!-- Source: English PDF p61, table unit 480 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_VBLANK | Régler VBLANK, puis ajuster le taux d'image et le temps d'exposition max; |
| V4L2_CID_EXPOSURE | Régler le temps d'exposition, unité : nombre de lignes d'exposition |
| V4L2_CID_ANALOGUE_GAIN | Définir le gain d'exposition, en fait le gain total = gain analogique* gain numérique; Unité: gain valeur du registre |

##### 3. Le pilote de la CEI ne définit pas les informations relatives à l'interface des données matérielles. La relation de connexion entre le périphérique CIS et AP est reflétée par le port du nœud de périphérique DTS. Voir l'enregistrement des instruments du SIC Description des renseignements sur le port. 4. Liste des pilotes de référence du SIC {#3-cis-driver-does-not-involve-the-definition-of-hardware-data-interface-information-the-interface-connection-relationship-between-cis-device-and-ap-is-reflected-by-the-port-of-the-dts-device-node-refer-to-cis-device-registration-dts--description-of-port-information-4-cis-reference-driver-list}

## Lecteur VCM {#vcm-drive}

### Enregistrement du périphérique VCM (DTS) {#vcm-device-registration-dts}

##### Description des paramètres privés du pilote RK VCM : {#rk-vcm-driver-private-parameter-description}

<!-- Source: English PDF p62, table unit 485 -->

| Nom | Descriptif |
| --- | --- |
| Début du courant | VCM peut simplement conduire l'objectif du module pour se déplacer de l'extrémité la plus proche de la course mobile de l'objectif du module (module lointain focus). Pour l'instant, la valeur de courant de sortie du pilote VCM ic est définie comme étant le courant de démarrage |
| Courant nominal | VCM pousse la lentille du module à l'extrémité de la course mobile de la lentille du module (le module est presque focalisé), à ce moment la valeur du courant de sortie du pilote VCM est définie comme le courant nominal |
| Mode de sortie courant VCM | L'oscillation se produit pendant le mouvement de la MCV. Les changements de sortie du courant du pilote VCM doivent tenir compte de la période d'oscillation de vcm pour minimiser l'oscillation. Le mode de sortie détermine le temps nécessaire pour que le courant de sortie change en valeur cible; |

```text
  vm149c: vm149c@0c { // vcm driver configuration, this set up is required when supporting AF
      compatible = "silicon touch,vm149c";
      status = "okay";
      reg = <0x0c>;
      rockchip,vcm-start-current = <0>;// Starting current of the motor
      rockchip,vcm-rated-current = <100>; // Motor rated current
      rockchip,vcm-step-mode = <4>; // Current output mode of motor drive IC
      rockchip,camera-module-index = <0>; // Module number
      rockchip,camera-module-facing = "back"; // Module orientation, there are "back" and "front"
  };
  ov13850: ov13850@10 {
      ......
      lens-focus = <&vm149c>; // vcm driver set up, need to have this set up when supporting AF
      ......
  };
```

### Description du pilote VCM {#vcm-driver-description}

#### Brève description du type de données {#brief-description-of-data-type-1}

##### structure i2c_driver {#struct-i2c_driver-1}

[Description]

Définir les informations du pilote de périphérique i2c

[Définition]

```text
  struct i2c_driver {
      ……
      /* Standard driver model interfaces */
      int (*probe)(struct i2c_client *, const struct i2c_device_id *);
      int (*remove)(struct i2c_client *);
      ……
      struct device_driver driver;
      const struct i2c_device_id *id_table;
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p63, table unit 495 -->

| Nom du membre | Descriptif |
| --- | --- |
| @driver | Le pilote de modèle de périphérique contient principalement le nom du pilote et le of_match_table qui correspond au dispositif enregistré par DTS. Lorsque le champ compatible dans of_match_table correspond au champ compatible dans le fichier dts, la fonction .probe sera appelée |
| @id_table | Liste des périphériques I2C pris en charge par ce pilote Si le noyau n'utilise pas les périphériques enregistrés of_match_table et dts pour la correspondance, le noyau utilise cette table pour la correspondance |
| @probe | Rappel pour la liaison de périphérique |
| @supprimer | Rappel pour la dissociation de l'appareil |

[Exemple]

```text
  static const struct i2c_device_id vm149c_id_table[] = {
      { VM149C_NAME, 0 },
      { { 0 } }
  };
  MODULE_DEVICE_TABLE(i2c, vm149c_id_table);
  static const struct of_device_id vm149c_of_table[] = {
      { .compatible = "silicon touch,vm149c" },
      { { 0 } }
  };
  MODULE_DEVICE_TABLE(of, vm149c_of_table);
  static const struct dev_pm_ops vm149c_pm_ops = {
      SET_SYSTEM_SLEEP_PM_OPS(vm149c_vcm_suspend, vm149c_vcm_resume)
      SET_RUNTIME_PM_OPS(vm149c_vcm_suspend, vm149c_vcm_resume, NULL)
  };
  static struct i2c_driver vm149c_i2c_driver = {
      .driver = {
          .name = VM149C_NAME,
          .pm = &vm149c_pm_ops,
          .of_match_table = vm149c_of_table,
      },
      .probe = &vm149c_probe,
      .remove = &vm149c_remove,
      .id_table = vm149c_id_table,
  };
  module_i2c_driver(vm149c_i2c_driver);
```

##### structure v4l2_subdev_core_ops {#struct-v4l2_subdev_core_ops-1}

[Description]

Définissez les rappels des opérations principales pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
                             unsigned long arg);
  #endif
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p64, table unit 504 -->

| Nom du membre | Descriptif |
| --- | --- |
| .ioctl | appelé à la fin du gestionnaire de syscall ioctl() au coeur V4L2.utilisé pour fournir un support pour les ioctls privés utilisés sur le pilote. |
| .compat_ioctl32 | appelé quand une application 32 bits utilise un noyau 64 bits, afin de corriger les données transmises depuis/vers l'espace utilisateur.afin de corriger les données transmises depuis/vers l'espace utilisateur. |

[Exemple]

```text
  static const struct v4l2_subdev_core_ops vm149c_core_ops = {
      .ioctl = vm149c_ioctl,
  #ifdef CONFIG_COMPAT
      .compat_ioctl32 = vm149c_compat_ioctl32
  #endif
  };
```

À l'heure actuelle, l'ioctl privé suivant est utilisé pour interroger les informations temporelles du mouvement du moteur.

```text
RK_VIDIOC_VCM_TIMEINFO
```

##### structure v4l2_ctrl_ops {#struct-v4l2_ctrl_ops-1}

[Description]

Les opérations de contrôle que le pilote doit assurer.

[Définition]

```text
  struct v4l2_ctrl_ops {
     int (*g_volatile_ctrl)(struct v4l2_ctrl *ctrl);
     int (*try_ctrl)(struct v4l2_ctrl *ctrl);
     int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

[Membre clé]

<!-- Source: English PDF p65, table unit 515 -->

| Nom du membre | Descriptif |
| --- | --- |
| .g_volatile_ctrl | Obtenez une nouvelle valeur pour ce contrôle. Généralement, seulement pour les commandes volatiles (et habituellement en lecture seule), comme un contrôle qui retourne la force du signal courant qui change en continu. |
| .s_ctrl | En fait, définissez la nouvelle valeur de contrôle. s_ctrl est obligatoire. Le ctrl-&gt;handler- &gt;lock est maintenu lorsque ces opérations sont appelées, de sorte que personne d'autre ne peut accéder aux contrôles détenus par ce gestionnaire. |

[Exemple]

```text
  static const struct v4l2_ctrl_ops vm149c_vcm_ctrl_ops = {
      .g_volatile_ctrl = vm149c_get_ctrl,
      .s_ctrl = vm149c_set_ctrl,
  };
```

vm149c_get_ctrl et vm149c_set_ctrl prennent en charge les contrôles suivants

```text
V4L2_CID_FOCUS_ABSOLUTE
```

#### Description sommaire de l'API {#api-brief-description-1}

##### xxxx_get_ctrl {#xxxx_get_ctrl}

[description]

Obtenez la position de déplacement du moteur.

[grammaire]

```text
  static int xxxx_get_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p65, table unit 527 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | sortie |

[valeur de retour]

<!-- Source: English PDF p66, table unit 529 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### xxxx_set_ctrl {#xxxx_set_ctrl-1}

[description]

Réglez la position de déplacement du moteur.

[grammaire]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p66, table unit 536 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | entrée |

[valeur de retour]

<!-- Source: English PDF p66, table unit 538 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

```text
xxxx_ioctl xxxx_compat_ioctl
```

[description]

La fonction de réalisation de l'ioctl personnalisé comprend principalement l'obtention des informations temporelles sur le mouvement du moteur,

Implémentation d'un RK_VIDIOC_COMPAT_VCM_TIMEINFO personnalisé.

[grammaire]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[paramètre]

<!-- Source: English PDF p66, table unit 546 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| cmd | commande ioctl | entrée |
| *argument/argument | Pointeur de paramètre | Sortie |

[valeur de retour]

<!-- Source: English PDF p67, table unit 548 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

#### Piloter les étapes de migration {#drive-migration-steps-1}

##### 1. Implémentez la partie pilote de sous-périphérique i2c standard. {#1-implement-the-standard-i2c-sub-device-driver-part-1}

1.1 D'après la description de la struct i2c_driver, les parties suivantes sont principalement réalisées :

struct pilote.nom

struct pilote.pm

pilote de structure. of_match_table

fonction de la sonde

supprimer la fonction

1.2 Description détaillée de la mise en œuvre de la fonction sonde :

1\. L'acquisition de ressources en matériel de MV, principalement pour obtenir des ressources de SRD, fait référence à l'enregistrement d'appareils de MV (STM)

1.1) Définition des ressources privées RK, méthodes de dénomination telles que rockchip, camera-module-xxx, principalement pour fournir les paramètres d'équipement et l'équipement de caméra correspondant.

1.2) Définition des paramètres VCM, méthodes de dénomination telles que rockchip, vcm-xxx, principalement liées aux paramètres matériels, courant de démarrage, courant nominal, mode de mouvement, les paramètres sont liés à la plage et à la vitesse de mouvement du moteur.

2\. Initialisation du périphérique VCM v4l2 et de l'entité multimédia.

v4l2 sous-appareil: v4l2_i2c_subdev_init, le pilote VCM RK exige que subdev ait son propre nœud de périphérique pour que camera_engine puisse accéder à ce nœud de périphérique et réaliser le contrôle de la mise au point;

entité média : media_entity_init ;

3\. L'algorithme RK AF définit le paramètre de position de la course mobile totale de la lentille du module comme [0,64. La plage de variation correspondante de la course mobile totale de la lentille du module sur le courant d'entraînement VCM est [de démarrage, courant nominal]. Il est recommandé de mettre en place la relation de conversion entre ces deux fonctions;

##### 2. Mettre en œuvre le pilote de sous-dispositif v412, qui met principalement en œuvre les 2 membres suivants: {#2-implement-the-v4l2-sub-device-driver-which-mainly-implements-the-following-2-members}

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 Reportez-vous à v4l2_subdev_core_ops pour expliquer l'implémentation de la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
.ioctl.compat_ioctl32
```

Ce rappel implémente principalement les commandes de contrôle privé RK, impliquant :

<!-- Source: English PDF p68, table unit 572 -->

| Nom du membre | Descriptif |
| --- | --- |
| RK_VIDIOC_VCM_TIMEINFO | camera_engine utilise cette commande pour obtenir le temps nécessaire au mouvement de l'objectif, et juge quand l'objectif s'arrête et si la période d'exposition à l'image CIS chevauche la période de mouvement de l'objectif en fonction de cette commande; temps de mouvement de l'objectif et distance de mouvement de l'objectif, pilote VCM ic Le mode de sortie actuel est lié. |

2.2 Référez-vous à la description de v4l2_ctrl_ops pour implémenter la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
.g_volatile_ctrl.s_ctrl
```

.g_volatile_ctrl et .s_ctrl implémentent les commandes suivantes avec le contrôle standard v412 :

<!-- Source: English PDF p68, table unit 576 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | camera_engine utilise cette commande pour définir et obtenir la position absolue de l'objectif. Dans l'algorithme RK AF, le paramètre de position de toute la course mobile de l'objectif est défini comme [0,64. |

## Pilote FlashLight {#flashlight-driver}

### Enregistrement des dispositifs légers (DTS) {#flashlight-device-registration-dts}

##### SGM378 Référence DTS: {#sgm378-dts-reference}

```text
  &i2c1 {
      ...
      sgm3784: sgm3784@30 {//Flash equipment
          #address-cells = <1>;
          #size-cells = <0>;
          compatible = "sgmicro,gsm3784";
          reg = <0x30>;
          rockchip,camera-module-index = <0>;//The flash corresponds to the camera module number
          rockchip,camera-module-facing = "back";//The flash corresponds to the orientation of the camera module
          enable-gpio = <&gpio2 RK_PB4 GPIO_ACTIVE_HIGH>;//enable gpio
          strobe-gpio = <&gpio1 RK_PA3 GPIO_ACTIVE_HIGH>;//flash trigger gpio
          status = "okay";
          sgm3784_led0: led@0 {//led0 device information
              reg = <0x0>;//index
              led-max-microamp = <299200>;//Torch mode maximum current
              flash-max-microamp = <1122000>;//flash mode maximum current
              flash-max-timeout-us = <1600000>;//maximum flash time
          };
          sgm3784_led1: led@1 {//led1 device information
              reg = <0x1>;//index
              led-max-microamp = <299200>;//Torch mode maximum current
              flash-max-microamp = <1122000>;//flash mode maximum current
              flash-max-timeout-us = <1600000>;//maximum flash time
          };
      };
      ...
      ov13850: ov13850@10 {
          ...
          flash-leds = <&sgm3784_led0 &sgm3784_led1>;//The flash device is hooked to the camera
          ...
      };
      ...
  }
```

##### GPIO, référence des dts de contrôle de la MIP: {#gpio-pwm-control-dts-reference}

```text
  flash_ir: flash-ir {
          status = "okay";
          compatible = "led,rgb13h";
          label = "pwm-flash-ir";
          led-max-microamp = <20000>;
          flash-max-microamp = <20000>;
          flash-max-timeout-us = <1000000>;
          pwms=<&pwm3 0 25000 0>;
          //enable-gpio = <&gpio0 RK_PA1 GPIO_ACTIVE_HIGH>;
          rockchip,camera-module-index = <1>;
          rockchip,camera-module-facing = "front";
  };
  &i2c1 {
      imx415: imx415@1a {
          ...
          flash-leds = <&flash_ir>;
          ...
      }
  }
```

##### Remarque : {#note}

1\. Le logiciel doit distinguer le flux de traitement selon le type de lumière de remplissage. Si c'est une lumière de remplissage infrarouge, les dts remplir l'étiquette de nœud de lumière doit avoir le mot ir pour identifier le type de matériel, et le champ ir de la lumière de remplissage led peut être supprimé.

2\. Pour ce circuit matériel à une seule broche, il y a deux situations, l'une est de fixer la luminosité, utiliser directement le contrôle gpio. L'autre est la luminosité contrôlable, en utilisant pwm, régler la luminosité en ajustant le cycle de service, dts pwms ou activ-gpio, choisir l'une des deux configurations.

### Description du pilote de FLASHLight {#flashlight-driver-description}

#### Brève description du type de données {#brief-description-of-data-type-2}

##### structure i2c_driver {#struct-i2c_driver-2}

[Description]

Définir les informations du pilote de périphérique i2c

[Définition]

```text
  struct i2c_driver {
      ……
      /* Standard driver model interfaces */
      int (*probe)(struct i2c_client *, const struct i2c_device_id *);
      int (*remove)(struct i2c_client *);
      ……
      struct device_driver driver;
      const struct i2c_device_id *id_table;
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p70, table unit 597 -->

| Nom du membre | Descriptif |
| --- | --- |
| @driver | Le pilote de modèle de périphérique contient principalement le nom du pilote et le of_match_table qui correspond au dispositif enregistré par DTS. Lorsque le champ compatible dans of_match_table correspond au champ compatible dans le fichier dts, la fonction .probe sera appelée |
| @id_table | Liste des périphériques I2C pris en charge par ce pilote Si le noyau n'utilise pas les périphériques enregistrés of_match_table et dts pour la correspondance, le noyau utilise cette table pour la correspondance |
| @probe | Rappel pour la liaison de périphérique |
| @supprimer | Rappel pour la dissociation de l'appareil |

[Exemple]

```text
  static const struct i2c_device_id sgm3784_id_table[] = {
      { SGM3784_NAME, 0 },
      { { 0 } }
  };
  MODULE_DEVICE_TABLE(i2c, sgm3784_id_table);
  static const struct of_device_id sgm3784_of_table[] = {
      { .compatible = "sgmicro,sgm3784" },
      { { 0 } }
  };
  MODULE_DEVICE_TABLE(of, sgm3784_of_table);
  static const struct dev_pm_ops sgm3784_pm_ops = {
      SET_RUNTIME_PM_OPS(sgm3784_runtime_suspend, sgm3784_runtime_resume, NULL)
  };
  static struct i2c_driver sgm3784_i2c_driver = {
      .driver = {
          .name = sgm3784_NAME,
          .pm = &sgm3784_pm_ops,
          .of_match_table = sgm3784_of_table,
      },
      .probe = &sgm3784_probe,
      .remove = &sgm3784_remove,
      .id_table = sgm3784_id_table,
  };
  module_i2c_driver(vm149c_i2c_driver);
```

##### structure v4l2_subdev_core_ops {#struct-v4l2_subdev_core_ops-2}

[Description]

Définissez les rappels des opérations principales pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
               unsigned long arg);
  #endif
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p71, table unit 607 -->

| Nom du membre | Descriptif |
| --- | --- |
| .ioctl | appelé à la fin du gestionnaire de syscall ioctl() au coeur V4L2.utilisé pour fournir un support pour les ioctls privés utilisés sur le pilote. |
| .compat_ioctl32 | appelé quand une application 32 bits utilise un noyau 64 bits, afin de corriger les données transmises depuis/vers l'espace utilisateur.afin de corriger les données transmises depuis/vers l'espace utilisateur. |

[Exemple]

```text
  static const struct v4l2_subdev_core_ops sgm3784_core_ops = {
      .ioctl = sgm3784_ioctl,
  #ifdef CONFIG_COMPAT
      .compat_ioctl32 = sgm3784_compat_ioctl32
  #endif
  };
```

Actuellement, l'ioctl privé suivant est utilisé pour interroger les informations de temps d'éclairage flash.

```text
RK_VIDIOC_FLASH_TIMEINFO
```

##### structure v4l2_ctrl_ops {#struct-v4l2_ctrl_ops-2}

[Description]

Les opérations de contrôle que le pilote doit assurer.

[Définition]

```text
  struct v4l2_ctrl_ops {
      int (*g_volatile_ctrl)(struct v4l2_ctrl *ctrl);
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

[Membre clé]

<!-- Source: English PDF p72, table unit 618 -->

| Nom du membre | Descriptif |
| --- | --- |
| .g_volatile_ctrl | Obtenez une nouvelle valeur pour ce contrôle. Généralement, seulement pour les commandes volatiles (et habituellement en lecture seule), comme un contrôle qui retourne la force du signal courant qui change en continu. |
| .s_ctrl | En fait, définissez la nouvelle valeur de contrôle. s_ctrl est obligatoire. Le ctrl-&gt;handler- &gt;lock est maintenu lorsque ces opérations sont appelées, de sorte que personne d'autre ne peut accéder aux contrôles détenus par ce gestionnaire. |

[Exemple]

```text
  static const struct v4l2_ctrl_ops sgm3784_ctrl_ops[LED_MAX] = {
      [LED0] = {
          .g_volatile_ctrl = sgm3784_led0_get_ctrl,
          .s_ctrl = sgm3784_led0_set_ctrl,
      },
      [LED1] = {
          .g_volatile_ctrl = sgm3784_led1_get_ctrl,
          .s_ctrl = sgm3784_led1_set_ctrl,
      }
  };
```

#### Description sommaire de l'API {#api-brief-description-2}

##### xxxx_set_ctrl {#xxxx_set_ctrl-2}

[description]

Réglez le mode flash, l'heure d'arrêt du temps courant et flash.

[grammaire]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p72, table unit 628 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | entrée |

[valeur de retour]

<!-- Source: English PDF p72, table unit 630 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### xxxx_get_ctrl {#xxxx_get_ctrl-1}

[description]

Obtenez l'état de défaut flash.

[grammaire]

```text
  static int xxxx_get_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p73, table unit 637 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | sortie |

[valeur de retour]

<!-- Source: English PDF p73, table unit 639 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

```text
xxxx_ioctl xxxx_compat_ioctl
```

[description]

La fonction de mise en œuvre de l'ioctl personnalisé comprend principalement l'obtention des informations de temps de la lumière flash,

Implémentation d'un RK_VIDIOC_COMPAT_FLASH_TIMEINFO personnalisé.

[grammaire]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[paramètre]

<!-- Source: English PDF p73, table unit 647 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| cmd | commande ioctl | entrée |
| *argument/argument | Pointeur de paramètre | Sortie |

[valeur de retour]

<!-- Source: English PDF p73, table unit 649 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

#### Piloter les étapes de migration {#drive-migration-steps-2}

Pour les gpio ordinaires pour contrôler directement les leds, veuillez consulter kernel/drivers/leds/leds-rgb13h.c et kernel/Documentation/devicetree/bindings/leds/leds-rgb13h.txt

Le pilote de lampe de poche IC peut être transplanté comme suit

##### 1. Implémentez la partie pilote de sous-périphérique i2c standard. {#1-implement-the-standard-i2c-sub-device-driver-part-2}

1.1 D'après la description de la struct i2c_driver, les parties suivantes sont principalement réalisées :

struct pilote.nom

struct pilote.pm

pilote de structure. of_match_table

fonction de la sonde

supprimer la fonction

1.2 Description détaillée de la mise en œuvre de la fonction sonde :

1\. L'acquisition de ressources pour les appareils de poche, principalement pour obtenir des ressources DTS, se réfère à l'enregistrement des appareils FLASHLIGHT (DTS);

1.1) Définition des ressources privées RK, méthodes de dénomination telles que rockchip, camera-module-xxx, principalement pour fournir les paramètres d'équipement et l'équipement de caméra correspondant.

2\. Nom du périphérique Flash :

Pour le flash à double led, utilisez led0 et led1 pour distinguer les noms de périphérique.

```text
  /* NOTE: to distinguish between two led
   * name: led0 meet the main led
   * name: led1 meet the secondary led
   */
  snprintf(sd->name, sizeof(sd->name),
           "m%02d_%s_%s_led%d %s",
           flash->module_index, facing,
           SGM3784_NAME, i, dev_name(sd->dev));
```

3\. Initialisation de l'appareil FLASH v4l2 et de l'entité multimédia.

v4l2 sous-appareil: v4l2_i2c_subdev_init, le pilote de lampe de poche RK exige que subdev ait son propre nœud de périphérique pour que le mode utilisateur camera_engine puisse accéder, et réalise le contrôle led à travers ce noeud de périphérique;

entité média : media_entity_init ;

##### 2. Mettre en œuvre le pilote de sous-dispositif v412, qui met principalement en œuvre les 2 membres suivants: {#2-implement-the-v4l2-sub-device-driver-which-mainly-implements-the-following-2-members-1}

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 Reportez-vous à v4l2_subdev_core_ops pour expliquer l'implémentation de la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
.ioctl.compat_ioctl32
```

Ce rappel implémente principalement les commandes de contrôle privé RK, impliquant :

<!-- Source: English PDF p75, table unit 676 -->

| Nom du membre | Descriptif |
| --- | --- |
| RK_VIDIOC_FLASH_TIMEINFO | camera_engine utilise cette commande pour obtenir le moment où la LED est allumée, puis juge si le temps d'exposition de cadre CIS est après le flash. |

2.2 Référez-vous à la description de v4l2_ctrl_ops pour implémenter la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
.g_volatile_ctrl.s_ctrl
```

.g_volatile_ctrl et .s_ctrl implémentent les commandes suivantes avec le contrôle standard v412 :

<!-- Source: English PDF p75, table unit 680 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_FLASH_FAULT | Obtenez des informations sur les défauts flash |
| V4L2_CID_FLASH_LED_MODE | Régler le mode LED V4L2_FLASH_LED_MODE_NONE V4L2_FLASH_LED_MODE_TORCH V4L2_FLASH_LED_MODE_FLASH |
| V4L2_CID_FLASH_STROBE | Contrôlez la lampe de poche allumée |
| V4L2_CID_FLASH_STROBE_STOP | Clignotant de contrôle |
| V4L2_CID_FLASH_TIMEOUT | Régler le temps de lumière continu maximum du mode flash |
| V4L2_CID_FLASH_INTENSITY | Définir le courant du mode flash |
| V4L2_CID_FLASH_TORCH_INTENSITY | Définir le courant du mode de torche |

## pilote P-IRIS FOCUS ZOOM {#focus-zoom-p-iris-driver}

Le lecteur ici se réfère à la focalisation automatique (FOCUS), au zoom (ZOOM) et à l'iris automatique (P-IRIS) commandé par un moteur à pas. En raison de la même méthode de commande de moteur à pas et des facteurs de conception matérielle, les trois lecteurs de fonction sont intégrés dans un seul lecteur. Selon la puce du pilote utilisée, comme une puce contrôlée par SPI, le pilote peut être emballé dans un sous-appareil de cadre SPI. Ce chapitre décrit la structure des données, le cadre et les précautions que le pilote doit mettre en œuvre autour des puces de pilote MP6507 et MS41908.

### Enregistrement de périphérique MP6507(DTS) {#mp6507-device-registrationdts}

```text
  mp6507: mp6507 {
      status = "okay";
      compatible = "monolithicpower,mp6507";
      #pwm-cells = <3>;
      pwms = <&pwm6 0 25000 0>,
             <&pwm10 0 25000 0>,
             <&pwm9 0 25000 0>,
             <&pwm8 0 25000 0>;
      pwm-names = "ain1","ain2","bin1","bin2";
      rockchip,camera-module-index = <1>;
      rockchip,camera-module-facing = "front";
      iris_en-gpios  = <&gpio0 RK_PC2 GPIO_ACTIVE_HIGH>;
      focus_en-gpios  = <&gpio0 RK_PC3 GPIO_ACTIVE_HIGH>;
      zoom_en-gpios  = <&gpio0 RK_PC0 GPIO_ACTIVE_HIGH>;
      iris-step-max = <80>;
      focus-step-max = <7500>;
      zoom-step-max = <7500>;
      iris-start-up-speed = <1200>;
      focus-start-up-speed = <1200>;
      focus-max-speed = <2500>;
      zoom-start-up-speed = <1200>;
      zoom-max-speed = <2500>;
      focus-first-speed-step = <8>;
      zoom-first-speed-step = <8>;
      focus-speed-up-table = < 1176 1181 1188 1196
                               1206 1217 1231 1246
                               1265 1286 1309 1336
                               1365 1396 1429 1464
                               1500 1535 1570 1603
                               1634 1663 1690 1713
                               1734 1753 1768 1782
                               1793 1803 1811 1818>;
      focus-speed-down-table = < 1796 1788 1779 1768
                                 1756 1743 1728 1712
                                 1694 1674 1653 1630
                                 1605 1580 1554 1527
                                 1500 1472 1445 1419
                                 1394 1369 1346 1325
                                 1305 1287 1271 1256
                                 1243 1231 1220 1211
                                 1203 1195 1189 1184
                                 1179 1175>;
      zoom-speed-up-table = < 1198 1205 1212 1220
                              1228 1238 1249 1260
                              1272 1285 1299 1313
                              1328 1343 1359 1375
                              1390 1406 1421 1436
                              1450 1464 1477 1489
                              1500 1511 1521 1529
                              1537 1544 1551>;
      zoom-speed-down-table = < 1547 1540 1531 1522
                                1511 1499 1487 1473
                                1458 1443 1426 1409
                                1392 1375 1357 1340
                                1323 1306 1291 1276
                                1262 1250 1238 1227
                                1218 1209 1202 1195
                                1189 1184 1179 1175
                                1171 1168>;
  };
  &i2c1 {
      imx334: imx334@1a {
          ...
          lens-focus = <&mp6507>;
          ...
      }
  }
  &pwm6 {
      status = "okay";
      pinctrl-names = "active";
      pinctrl-0 = <&pwm6m1_pins_pull_up>;
  };
  &pwm8 {
      status = "okay";
      pinctrl-names = "active";
      pinctrl-0 = <&pwm8m1_pins_pull_down>;
      center-aligned;
  };
  &pwm9 {
      status = "okay";
      pinctrl-names = "active";
      pinctrl-0 = <&pwm9m1_pins_pull_down>;
      center-aligned;
  };
  &pwm10 {
      status = "okay";
      pinctrl-names = "active";
      pinctrl-0 = <&pwm10m1_pins_pull_down>;
  };
```

##### Description de la définition privée RK: {#rk-private-definition-description}

<!-- Source: English PDF p78, table unit 688 -->

| Nom du membre | Descriptif |
| --- | --- |
| puce de roche, caméra- module-index | appareil photo numéro de série, caméra de champ |
| puce à roche, caméra-face au module | caméra d'orientation, caméra de réglage du champ |
| iris_en-gpios | IRIS permet GPIO |
| focus_en-gpios | mise au point active GPIO |
| zoom_en-gpios | zoomer en activant GPIO |
| puce de roche,iris- pas-max | Le moteur à pas P-IRIS déplace le nombre maximal de pas |
| puce de roche, focus- pas-max | Le nombre maximum d'étapes que le moteur stepper focalise peut déplacer |
| zoom-étape- max | Le nombre maximal d'étapes que le moteur de zoom stepper peut déplacer |
| vitesse de démarrage de l'iris | Vitesse de démarrage du moteur pas à pas utilisé par IRIS |
| mise au point-démarrage-vitesse | Vitesse de démarrage du moteur pas à pas utilisé par focus |
| vitesse de mise au point maximale | La vitesse maximale de fonctionnement du moteur pas à pas utilisé par focus |
| zoom-démarrage-vitesse | Vitesse de démarrage du moteur à pas utilisé par le zoom |
| zoom-max-vitesse | La vitesse maximale de fonctionnement du moteur à pas utilisé par zoom |
| focus-premier-étape-vitesse | Le nombre d'étapes à laquelle la vitesse de mise au point commence et le nombre d'étapes est augmenté proportionnellement dans l'intervalle d'accélération suivant, de sorte que le temps de fonctionnement de chaque étape de vitesse soit le plus proche possible du même |
| zoom-première vitesse-étape | Le nombre d'étapes à la vitesse de démarrage du zoom et le nombre d'étapes sont augmentés proportionnellement dans l'intervalle d'accélération suivant, de sorte que le temps de fonctionnement de chaque étape de vitesse soit aussi proche que possible de la même |
| tachymètre-vitesse-haute | La courbe d'accélération de focus utilise la méthode de recherche de table, ajuste les paramètres pour générer la courbe d'accélération et configure la courbe d'accélération trapézoïdale générée ou la table de données de courbe d'accélération en forme de S. Si vous ne configurez pas ou ne configurez pas une seule donnée, appuyez simplement sur La vitesse de départ tourne à une vitesse constante; la valeur minimale de la courbe d'accélération ne dépasse pas la vitesse de départ maximale du moteur, et la valeur maximale ne dépasse pas la vitesse de fonctionnement maximale du moteur passeur. |
| taraud-vitesse-descente | La courbe de décélération au point focal, la valeur maximale de la courbe de décélération doit être inférieure à la valeur maximale de la courbe d'accélération; si la courbe d'accélération est invalide, la courbe de décélération est également invalide et l'ensemble du processus court à une vitesse constante à la vitesse de départ; s'il n'y a pas de courbe de décélération configurée, la courbe de décélération est décélérée. |
| zoom-vitesse-up-table | zoom accélération courbe adopte la méthode de recherche de table, ajuste les paramètres pour générer la courbe d'accélération, et configure la courbe d'accélération trapézoïdale générée ou la table de données de courbe d'accélération en forme de S. Si vous ne configurez pas ou ne configurez pas une seule donnée, appuyez directement sur La vitesse de départ tourne à une vitesse constante; la valeur minimale de la courbe d'accélération ne dépasse pas la vitesse de démarrage maximale du moteur et la valeur maximale ne dépasse pas la vitesse de fonctionnement maximale du moteur pas à pas. |
| zoom-vitesse-descente | La courbe de décélération est obtenue symétriquement à partir de la courbe d'accélération. |

#### Brève description du type de données {#brief-description-of-data-type-3}

##### structure platform_driver {#struct-platform_driver}

[Description]

Définir les informations du pilote de périphérique de la plate-forme

[Définition]

```text
  struct platform_driver {
          int (*probe)(struct platform_device *);
          int (*remove)(struct platform_device *);
          void (*shutdown)(struct platform_device *);
          int (*suspend)(struct platform_device *, pm_message_t state);
          int (*resume)(struct platform_device *);
          struct device_driver driver;
          const struct platform_device_id *id_table;
          bool prevent_deferred_probe;
  };
```

[Membre clé]

<!-- Source: English PDF p80, table unit 698 -->

| Nom du membre | Descriptif |
| --- | --- |
| @driver | Le pilote struct device_driver contient principalement le nom du pilote et of_match_table pour la correspondance avec les périphériques enregistrés par DTS. Lorsque le champ compatible dans of_match_table correspond au champ compatible dans le fichier dts, la fonction .probe sera appelée |
| @id_table | Si le noyau n'utilise pas of_match_table et dts les équipements enregistrés pour la correspondance, le noyau utilise la table pour la correspondance |
| @probe | Rappel pour la liaison de périphérique |
| @supprimer | Rappel pour la dissociation de l'appareil |

[Exemple]

```text
  #if defined(CONFIG_OF)
  static const struct of_device_id motor_dev_of_match[] = {
      { .compatible = "monolithicpower,mp6507", },
      {},
  };
  #endif
  static struct platform_driver motor_dev_driver = {
      .driver = {
          .name = DRIVER_NAME,
          .owner = THIS_MODULE,
          .of_match_table = of_match_ptr(motor_dev_of_match),
      },
      .probe = motor_dev_probe,
      .remove = motor_dev_remove,
  };
  module_platform_driver(motor_dev_driver);
```

##### structure v4l2_subdev_core_ops {#struct-v4l2_subdev_core_ops-3}

[Description]

Définissez les rappels des opérations principales pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
               unsigned long arg);
  #endif
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p81, table unit 707 -->

| Nom du membre | Descriptif |
| --- | --- |
| .ioctl | appelé à la fin du gestionnaire de syscall ioctl() au coeur V4L2.utilisé pour fournir un support pour les ioctls privés utilisés sur le pilote. |
| .compat_ioctl32 | appelé quand une application 32 bits utilise un noyau 64 bits, afin de corriger les données transmises depuis/vers l'espace utilisateur.afin de corriger les données transmises depuis/vers l'espace utilisateur. |

[Exemple]

```text
  static const struct v4l2_subdev_core_ops motor_core_ops = {
      .ioctl = motor_ioctl,
  };
  static const struct v4l2_subdev_ops motor_subdev_ops = {
      .core   = &motor_core_ops,
  };
```

##### structure v4l2_ctrl_ops {#struct-v4l2_ctrl_ops-3}

[Description]

Les opérations de contrôle que le pilote doit assurer.

[Définition]

```text
  struct v4l2_ctrl_ops {
      int (*g_volatile_ctrl)(struct v4l2_ctrl *ctrl);
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

[Membre clé]

<!-- Source: English PDF p81, table unit 716 -->

| Nom du membre | Descriptif |
| --- | --- |
| .g_volatile_ctrl | Obtenez une nouvelle valeur pour ce contrôle. Généralement, seulement pour les commandes volatiles (et habituellement en lecture seule), comme un contrôle qui retourne la force du signal courant qui change en continu. |
| .s_ctrl | En fait, définissez la nouvelle valeur de contrôle. s_ctrl est obligatoire. Le ctrl-&gt;handler- &gt;lock est maintenu lorsque ces opérations sont appelées, de sorte que personne d'autre ne peut accéder aux contrôles détenus par ce gestionnaire. |

[Exemple]

```text
  static const struct v4l2_ctrl_ops motor_ctrl_ops = {
      .s_ctrl = motor_s_ctrl,
  };
```

#### Description sommaire de l'API {#api-brief-description-3}

##### xxxx_set_ctrl {#xxxx_set_ctrl-3}

[description]

Appelez la norme v4l2_control pour définir la position de mise au point, de zoom et d'ouverture P.

Les commandes standard v412 suivantes sont mises en œuvre :

<!-- Source: English PDF p82, table unit 724 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | Contrôlez le focus, 0 signifie la plus petite longueur focale, limpide et rapprochée |
| V4L2_CID_ZOOM_ABSOLUTE | Contrôler le facteur de zoom, 0 signifie que le facteur de zoom est le plus petit et le champ de vision le plus grand |
| V4L2_CID_IRIS_ABSOLUTE | Contrôler la taille de l'ouverture P, 0 signifie que l'ouverture est fermée |

[grammaire]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p82, table unit 728 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | entrée |

[valeur de retour]

<!-- Source: English PDF p82, table unit 730 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

##### xxxx_get_ctrl {#xxxx_get_ctrl-2}

[description]

Appelez v4l2_control standard pour obtenir la position actuelle de mise au point, zoom et ouverture P.

Les commandes standard v412 suivantes sont mises en œuvre :

<!-- Source: English PDF p82, table unit 735 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | Contrôlez le focus, 0 signifie la plus petite longueur focale, limpide et rapprochée |
| V4L2_CID_ZOOM_ABSOLUTE | Contrôler le facteur de zoom, 0 signifie que le facteur de zoom est le plus petit et le champ de vision le plus grand |
| V4L2_CID_IRIS_ABSOLUTE | Contrôler la taille de l'ouverture P, 0 signifie que l'ouverture est fermée |

[grammaire]

```text
  static int xxxx_get_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p83, table unit 739 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | sortie |

[valeur de retour]

<!-- Source: English PDF p83, table unit 741 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

```text
xxxx_ioctl xxxx_compat_ioctl
```

[description]

La fonction de réalisation de l'ioctl personnalisé comprend principalement les informations sur le temps d'obtention de focus, zoom et ouverture P (temps tampon de début et de fin de mouvement). Comme la lentille utilisée n'a pas de dispositif de positionnement, il est nécessaire de remettre à zéro la position du moteur de la lentille si nécessaire.

##### Personnalisation mise en œuvre : {#implemented-customization}

<!-- Source: English PDF p83, table unit 746 -->

| Nom du membre | Descriptif |
| --- | --- |
| RK_VIDIOC_VCM_TIMEINFO | Information sur le temps de focalisation, utilisée pour confirmer si le cadre actuel est le cadre efficace après focalisation |
| RK_VIDIOC_ZOOM_TIMEINFO | Informations sur le temps de zoom, utilisées pour confirmer si le cadre actuel est le cadre efficace après zoom |
| RK_VIDIOC_IRIS_TIMEINFO | Informations sur le temps de l'ouverture, utilisées pour confirmer si le cadre actuel est le cadre effectif après réglage de l'ouverture |
| RK_VIDIOC_FOCUS_CORRECTION | Correction de la position de focalisation (remise) |
| RK_VIDIOC_ZOOM_CORRECTION | Correction de la position du zoom (remise) |
| RK_VIDIOC_IRIS_CORRECTION | Correction de la position de l'iris (remise en fonction) |

[grammaire]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[paramètre]

<!-- Source: English PDF p84, table unit 750 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| cmd | commande ioctl | entrée |
| *argument/argument | Pointeur de paramètre | Sortie |

[valeur de retour]

<!-- Source: English PDF p84, table unit 752 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

#### Piloter les étapes de migration {#drive-migration-steps-3}

Pour les puces de pilote contrôlées par SPI, vous pouvez utiliser le cadre SPI pour la transplantation de pilote de périphérique. Le pilote de référence RK utilise MP6507 , utilise directement pwm pour la sortie de la forme d'onde de contrôle, et utilise MP6507 pour l'amplification de puissance, donc le cadre de la plate-forme est directement transplanté. Référence du pilote: / kernel/drivers/media/i2c/mp6507.c

Les étapes de migration sont les suivantes:

##### 1. Mettre en œuvre la partie standard du pilote de sous-dispositif de plate-forme. {#1-implement-the-standard-platform-sub-device-driver-part}

1.1 D'après la description de la struct platform_driver, les parties suivantes sont principalement réalisées :

struct pilote.nom

pilote de structure. of_match_table

fonction de la sonde

supprimer la fonction

1.2 Description détaillée de la mise en œuvre de la fonction sonde :

1\. L'acquisition de ressources en matériel, principalement pour obtenir des ressources DTS, fait référence à l'enregistrement d'appareils MP6507 (DTS);

1.1) Définition des ressources privées RK, méthodes de dénomination telles que rockchip, camera-module-xxx, principalement pour fournir les paramètres d'équipement et l'équipement de caméra correspondant.

1.2) Obtenir la configuration pwm. Selon la méthode de contrôle du moteur, la différence de phase de phase AB est de 90 degrés. Cela peut être réalisé en alignant le centre du réglage PWM de la phase B. Configurer le centre-aligné au noeud dts pwm. Pour plus de détails, enregistrement seeMP6507 de périphérique(DTS);

![Figure originale en anglais 6, page 85](/docs/rockchip-vi-driver/assets/en-p85-X457.webp)

* Figure 6 en anglais, page 85 en PDF*

Séquence d'excitation; rotation de l'arbre de sortie CW.

| Phase/étape | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| A | + | + | − | − |
| A̅ | − | − | + | + |
| B | − | + | + | − |
| B̅ | + | − | − | + |

1.3) Pour obtenir la broche d'activation, MP6507 doit utiliser 4 PWMs pour générer des formes d'onde de commande de moteur pas à pas. En raison du matériel limité PWM, les moteurs stepper focus, zoom et P iris utilisent chacun un pilote MP6507 pour conduire, donc utilisez gpio pour activer Il peut correspondre au pilote MP6507, de manière à réaliser le multiplexage de temps PWM. Bien sûr, cela présente également un inconvénient. Un seul moteur pas à pas peut être actionné en même temps, et les deux autres moteurs pas à pas doivent attendre la fin de l'opération précédente pour continuer à fonctionner; 1.4) Obtenir des contraintes et des ressources liées au matériel, telles que la marche maximale, la vitesse maximale de démarrage, la vitesse maximale de fonctionnement, les données de courbe d'accélération de chaque moteur;

2\. hrtimer_init, initialisation du minuteur, pwm utilise le mode continu, chronomètre est nécessaire, après avoir atteint le nombre spécifié de formes d'onde pwm de sortie, le minuteur interrompre ferme pwm, et le processus d'accélération doit également entrer le timing après le nombre spécifié de formes d'onde L'appareil interrompt pour modifier la fréquence pwm, afin de réaliser l'accélération du moteur pas à pas;

3\. init_completion, le mécanisme de synchronisation est réalisé par achèvement, et le prochain fonctionnement moteur ne peut être effectué qu'après la fin du précédent fonctionnement du mouvement moteur;

4\. Initialisation de l'appareil v4l2 et de l'entité multimédia.

v412 sous-appareil: v4l2_i2c_subdev_init, le pilote exige que subdev ait son propre nœud de périphérique pour que rkaiq puisse accéder au mode utilisateur et réalise le contrôle du moteur à travers ce noeud de périphérique;

entité média : media_entity_init ;

5\. Nom du périphérique Flash :

```text
  snprintf(sd->name, sizeof(sd->name), "m%02d_%s_%s",
           motor->module_index, facing,
           DRIVER_NAME);
```

##### 2. Mettre en œuvre le pilote de sous-dispositif v412, qui met principalement en œuvre les 2 membres suivants: {#2-implement-the-v4l2-sub-device-driver-which-mainly-implements-the-following-2-members-2}

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 Reportez-vous à v4l2_subdev_core_ops pour expliquer l'implémentation de la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
  .ioctl
  .compat_ioctl32
```

Ce rappel implémente principalement les commandes de contrôle privé RK, impliquant :

<!-- Source: English PDF p86, table unit 783 -->

| Nom du membre | Descriptif |
| --- | --- |
| RK_VIDIOC_VCM_TIMEINFO | Information sur le temps de focalisation, utilisée pour confirmer si le cadre actuel est le cadre efficace après focalisation |
| RK_VIDIOC_ZOOM_TIMEINFO | Informations sur le temps de zoom, utilisées pour confirmer si le cadre actuel est le cadre efficace après zoom |
| RK_VIDIOC_IRIS_TIMEINFO | Informations sur le temps de l'ouverture, utilisées pour confirmer si le cadre actuel est le cadre effectif après réglage de l'ouverture |
| RK_VIDIOC_FOCUS_CORRECTION | Correction de la position de focalisation (remise) |
| RK_VIDIOC_ZOOM_CORRECTION | Correction de la position du zoom (remise) |
| RK_VIDIOC_IRIS_CORRECTION | Correction de la position de l'iris (remise en fonction) |

2.2 Référez-vous à la description de v4l2_ctrl_ops pour implémenter la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
.g_volatile_ctrl
.s_ctrl
```

.g_volatile_ctrl et .s_ctrl implémentent les commandes suivantes avec le contrôle standard v412 :

<!-- Source: English PDF p86, table unit 788 -->

| Nom du paramètre | Descriptif |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | Contrôlez le focus, 0 signifie la plus petite longueur focale, limpide et rapprochée |
| V4L2_CID_ZOOM_ABSOLUTE | Contrôler le facteur de zoom, 0 signifie que le facteur de zoom est le plus petit et le champ de vision le plus grand |
| V4L2_CID_IRIS_ABSOLUTE | Contrôler la taille de l'ouverture P, 0 signifie que l'ouverture est fermée** |

##### 3. Référence pour la courbe d'accélération du moteur à pas: {#3-reference-for-stepping-motor-acceleration-curve}

3.1 Courbe trapézoïdale Vous pouvez simplement accélérer et ralentir à intervalles et vitesses égaux, comme le montre la figure.

![Figure originale en anglais 7, page 86](/docs/rockchip-vi-driver/assets/en-p86-X460.webp)

* Figure originale anglaise 7, page 86 en format PDF*

3.2 Courbe en S

Si l'accélération trapézoïdale n'est pas idéale, vous pouvez considérer l'accélération en forme de S, vous pouvez vous référer à la formule suivante : Vitesse = Vmin + ((Vmax-Vmin) / (1 + exp(-fac * (i-Num) / Num)); parmi eux, Vmin se réfère à la vitesse de démarrage du moteur Vmax se réfère à la vitesse cible du moteur fac est le coefficient de courbe, généralement dans la plage de 4 ~6, plus la valeur, le centre de la courbe i est le nombre de segments de vitesse, s'il est divisé en 32 segments pour accélérer, la valeur est 0~31 Num est la moitié du nombre de segments de vitesse. Si elle est divisée en 32 segments, num est 16

![Figure originale en anglais 8, page 87](/docs/rockchip-vi-driver/assets/en-p87-X463.webp)

* Figure 8, version originale anglaise, page 87*

### Enregistrement de périphérique MS41908(DTS) {#ms41908-device-registrationdts}

Parce que certains objectifs support PIRIS, FOCUS, ZOOM, ZOOM1 ou une combinaison de fonctions DC-IRIS, FOCUS, ZOOM, MS41908 est faite en PIRIS, FOCUS, ZOOM, ZOOM1, DC-IRIS configurable, et peut être chargé et conduit plusieurs fois pour obtenir multiple La combinaison de puces de pilote va causer des dts plus compliqués. Veuillez lire attentivement la description de chaque paramètre.

```text
  &spi0 {
      status = "okay";
      pinctrl-names = "default";
      pinctrl-0 = <&spi0m0_clk &spi0m0_cs0n &spi0m0_miso &spi0m0_mosi>;
      //If pinctrl is not configured, confirm whether the default pinctrl is the actual pin group
      assigned-clocks = <&pmucru CLK_SPI0>;
      assigned-clock-rates = <100000000>;
      ms41908: ms41908@00 {
          status = "okay";
          compatible = "relmon,ms41908";
          reg = <0>;
          pinctrl-names = "default";
          focus-start-up-speed = <800>;
          zoom-start-up-speed = <800>;
          focus-step-max = <3160>;
          zoom-step-max = <1520>;
          focus-backlash = <18>;
          vd_fz-period-us = <10000>;
          vd_fz-gpios = <&gpio3 RK_PC6 GPIO_ACTIVE_HIGH>;
          rockchip,camera-module-index = <1>;
          rockchip,camera-module-facing = "front";
          use-focus;
          use-zoom;
          focus-used-pin = "cd";
          zoom-used-pin = "ab";
      };
  };
  &i2c1 {
      imx335: imx335@1a{
          ...
          lens-focus = <&ms41908>;
          //Multiple device registration，lens-focus = <&ms41908_0 &ms41908_1>;
          ...
      };
  };
```

#### Description de base: {#basic-description}

<!-- Source: English PDF p88, table unit 800 -->

| Nom du membre | descriptif |
| --- | --- |
| pinctrl-0 | Définition de la broche SPI, selon la configuration réelle de la broche, la broche peut être cartographiée à la fonction spi ag. pinctrl-0 = &lt;&amp;spi0m0_clk &amp;spi0m0_cs0n &amp;spi0m0_miso &amp;spi0m0_mosi&gt;; |
| Nombre d ' heures attribuées | Configuration de l'horloge SPI, il est recommandé de configurer à 100MHz |
| reg | reg = &lt;0&gt;; pour utiliser cs0 reg = &lt;1&gt;; pour utiliser cs1 |
| puce de roche, caméra- module-index | Numéro de série de la caméra, le champ correspondant à la caméra |
| puce de roche, caméra- face au module | Orientation de la caméra, caméra de réglage du champ |
| réinitialiser-gpios | La broche de réinitialisation de ms41908 ne peut pas être configurée lorsque le matériel est réparé et retiré |
| vd_fz-période-us | La période de signal d'impulsion requise pour la mise à jour du registre de l'entraînement à marche. Le signal d'impulsion des deux moteurs à pas est le même. Le temps de fonctionnement du moteur dépasse la période vd causera un décalage, et le moteur s'assurera que le temps de cycle de mouvement unique du moteur est dans la période vd |

#### Description du système FOCUS: {#focus-description}

<!-- Source: English PDF p89, table unit 802 -->

| Nom du membre | descriptif |
| --- | --- |
| utilisation-focus | Indique s'il faut utiliser la fonction de focus |
| focus-bouteille utilisée | Chaque puce ms41908 peut conduire deux moteurs à pas, les groupes de broches correspondants sont appelés "ab" et "cd", selon la configuration réelle de connexion matérielle |
| focus- backlash | L'erreur causée par l'écart de vitesse, le nombre d'étapes à compenser lorsque la direction du moteur change et les données obtenues selon l'essai réel de la lentille |
| focus- start-up- vitesse | La vitesse de départ du moteur à pas, en PPS |
| focus- étape-max | La plage de mouvement efficace du moteur, l'unité est le nombre d'étapes |
| focus- ppw | Régler ms41908 sortie pwm de série, 0-255, plus la valeur, plus la capacité d'entraînement est forte, ajuster en fonction de la charge moteur |
| focus- phmode | Définir ms41908 sortie PWM waveform correction phase, généralement pas configuré, il dépend de la situation |
| focalisation- micro | Définissez le nombre de microétapes, divisé en 64, 128, 256 subdivisions, la valeur par défaut est 256 subdivisions |
| focalisation- distance de retour | La courbe de mise au point doit aller dans la même direction pour que la position soit précise. Par exemple, la position actuelle est 100. Si vous voulez remonter à 90, vous devez retourner à 80 et puis à 90. La position est exacte. Le paramètre configuré ici est le nombre d'étapes pour plusieurs rappels. |
| focus-1-2phase- excitation | Le mode moteur par défaut est excitation de phase 2-2, ce paramètre peut être configuré en utilisant une excitation de phase 1-2, par exemple focus-1-2phase-excitation; |
| focus-dir- verso | Si la direction du mouvement moteur actuel est opposée à la courbe de mise au point réelle, ce paramètre peut être configuré pour inverser la direction du mouvement moteur, par exemple focus-dir-opposite; |

##### Description de l'optocoupleur: {#optocoupler-description}

<!-- Source: English PDF p90, table unit 804 -->

| Nom du membre | descriptif |
| --- | --- |
| centre d'intérêt | La broche C de l'optocoupler est utilisée pour détecter la transition de niveau. Le point de jonction de la transition de niveau est le point d'origine de l'optocoupleur |
| focus- pia | La broche A de l'optocoupleur conduit la photodiode. Lorsque l'optocoupleur est étalonné, il faut la tirer et la retirer pendant le fonctionnement normal, sinon la photodiode affectera l'imagerie. |
| focus- tarte | Lorsque le matériel est conçu, il peut être directement mis à la terre. S'il est conçu pour être contrôlé par gpio, il doit configurer la broche pour être de bas niveau. |
| focus- min-pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |
| focus- min-pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |

Remarque : L'objectif sans positionnement de l'optocoupleur n'a pas besoin de configurer les paramètres de l'optocoupleur.

#### Description de ZOOM: {#zoom-description}

<!-- Source: English PDF p91, table unit 807 -->

| Nom du membre | descriptif |
| --- | --- |
| utilisation-zoom | Indique s'il faut utiliser la fonction de zoom |
| zoom- broche utilisée | Chaque puce ms41908 peut conduire deux moteurs à pas, les groupes de broches correspondants sont appelés "ab" et "cd", selon la configuration réelle de connexion matérielle |
| zoom- rétro-slash | L'erreur causée par l'écart de vitesse, le nombre d'étapes à compenser lorsque la direction du moteur change et les données obtenues selon l'essai |
| zoom- démarrage- vitesse | La vitesse de départ du moteur à pas, en PPS |
| zoom- pas-max | La plage de mouvement efficace du moteur, l'unité est le nombre d'étapes |
| zoom- ppw | Régler ms41908 sortie pwm de série, 0-255, plus la valeur, plus la capacité d'entraînement est forte, ajuster en fonction de la charge moteur |
| zoom- phmode | Définir ms41908 sortie PWM waveform correction phase, généralement pas configuré, il dépend de la situation |
| zoom- micro | Définissez le nombre de microétapes, divisé en 64, 128, 256 subdivisions, la valeur par défaut est 256 subdivisions |
| zoom-1-2phase- excitation | Le mode moteur par défaut est excitation de phase 2-2, ce paramètre peut être configuré en utilisant une excitation de phase 1-2, par exemple zoom-1-2phase-excitation; |
| zoom-dir- en face | Si la direction actuelle du mouvement moteur est opposée à la courbe de mise au point réelle, ce paramètre peut être configuré pour inverser la direction du mouvement moteur, par exemple zoom-dir-opposite; |

##### Description de l'optocoupleur: {#optocoupler-description-1}

<!-- Source: English PDF p91, table unit 809 -->

| Nom du membre | descriptif |
| --- | --- |
| zoom- pic | La broche C de l'optocoupler est utilisée pour détecter la transition de niveau. Le point de jonction de la transition de niveau est le point d'origine de l'optocoupleur |
| zoom- min-pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |
| zoom- min-pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |

Remarque : L'objectif sans positionnement de l'optocoupleur n'a pas besoin de configurer les paramètres de l'optocoupleur.

#### Description de ZOOM1: {#zoom1-description}

<!-- Source: English PDF p92, table unit 812 -->

| Nom du membre | descriptif |
| --- | --- |
| utilisation- zoom1 | Indique s'il faut utiliser la fonction de zoom1, certains objectifs supportent le contrôle de 2 zooms |
| zoom1- broche utilisée | Chaque puce ms41908 peut conduire deux moteurs à pas, les groupes de broches correspondants sont appelés "ab" et "cd", selon la configuration réelle de connexion matérielle |
| zoom1- rétro-slash | L'erreur causée par l'écart de vitesse, le nombre d'étapes à compenser lorsque la direction du moteur change et les données obtenues selon l'essai |
| zoom1- démarrage- vitesse | La vitesse de départ du moteur à pas, en PPS |
| zoom1- pas-max | La plage de mouvement efficace du moteur, l'unité est le nombre d'étapes |
| zoom1- ppw | Régler ms41908 sortie pwm de série, 0-255, plus la valeur, plus la capacité d'entraînement est forte, ajuster en fonction de la charge moteur |
| zoom1- phmode | Définir ms41908 sortie PWM waveform correction phase, généralement pas configuré, il dépend de la situation |
| zoom1- micro | Définissez le nombre de microétapes, divisé en 64, 128, 256 subdivisions, la valeur par défaut est 256 subdivisions |
| zoom1-1- 2phase- excitation | Le mode d'excitation moteur par défaut est excitation de phase 2-2, ce paramètre peut être configuré en utilisant une excitation de phase 1-2, par exemple zoom1-1-2phase-excitation; |
| zoom1- dir- opposé | Si la direction du mouvement moteur actuel est opposée à la courbe de mise au point réelle, ce paramètre peut être configuré pour inverser la direction du mouvement moteur ag. zoom1-dir-opposite; |

##### Description de l'optocoupleur: {#optocoupler-description-2}

<!-- Source: English PDF p93, table unit 814 -->

| Nom du membre | descriptif |
| --- | --- |
| zoom1- photo | La broche C de l'optocoupler est utilisée pour détecter la transition de niveau. Le point de jonction de la transition de niveau est le point d'origine de l'optocoupleur |
| zoom1- pia | La broche A de l'optocoupleur conduit la photodiode. Lorsque l'optocoupleur est étalonné, il faut la tirer et la retirer pendant le fonctionnement normal, sinon la photodiode affectera l'imagerie. |
| zoom1- tarte | Lorsque le matériel est conçu, il peut être directement mis à la terre. S'il est conçu pour être contrôlé par gpio, il doit configurer la broche pour être de bas niveau. |
| zoom1- min-pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |
| zoom1- min-pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |

Remarque : L'objectif sans positionnement de l'optocoupleur n'a pas besoin de configurer les paramètres de l'optocoupleur.

#### Description de PIRIS: {#piris-description}

<!-- Source: English PDF p94, table unit 817 -->

| Nom du membre | descriptif |
| --- | --- |
| utilisation-p-iris | Indique s'il faut utiliser la fonction de P-IRIS |
| piris- broches usagées | Chaque puce ms41908 peut conduire deux moteurs à pas, les groupes de broches correspondants sont appelés "ab" et "cd", selon la configuration réelle de connexion matérielle |
| piris- antislash | L'erreur causée par l'écart de vitesse, le nombre d'étapes à compenser lorsque la direction du moteur change et les données obtenues selon l'essai réel de la lentille |
| Piris-démarrage-vitesse | La vitesse de départ du moteur à pas, en PPS |
| piris- pas-max | La plage de mouvement efficace du moteur, l'unité est le nombre d'étapes |
| Piris-ppw | Régler ms41908 sortie pwm de série, 0-255, plus la valeur, plus la capacité d'entraînement est forte, ajuster en fonction de la charge moteur |
| piris-Phmode | Définir ms41908 sortie PWM waveform correction phase, généralement pas configuré, il dépend de la situation |
| Piris-micro | Définissez le nombre de microétapes, divisé en 64, 128, 256 subdivisions, la valeur par défaut est 256 subdivisions |
| excitation en 2 phases | Le mode d'excitation moteur par défaut est excitation de phase 2-2, ce paramètre peut être configuré en utilisant une excitation de phase 1-2, par exemple piris-1-2phase-excitation; |
| piris-dir... en face | Si la direction du mouvement moteur actuel est opposée à la courbe de mise au point réelle, ce paramètre peut être configuré pour inverser la direction du mouvement moteur, ag. piris-dir-opposite; |

##### Description de l'optocoupleur: {#optocoupler-description-3}

<!-- Source: English PDF p95, table unit 819 -->

| Nom du membre | descriptif |
| --- | --- |
| Piris-pic | La broche C de l'optocoupler est utilisée pour détecter la transition de niveau. Le point de jonction de la transition de niveau est le point d'origine de l'optocoupleur |
| Piris-pia | La broche A de l'optocoupleur conduit la photodiode. Lorsque l'optocoupleur est étalonné, il faut la tirer et la retirer pendant le fonctionnement normal, sinon la photodiode affectera l'imagerie. |
| piris-pie | Lorsque le matériel est conçu, il peut être directement mis à la terre. S'il est conçu pour être contrôlé par gpio, il doit configurer la broche pour être de bas niveau. |
| Piris- min-pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |
| Piris- min-pos | Le nombre d'étapes à gauche et à droite de l'origine de l'optocoupleur doit être mesuré, puis rempli en dts, qui peut être plus grand que le nombre réel |

Remarque : L'objectif sans positionnement de l'optocoupleur n'a pas besoin de configurer les paramètres de l'optocoupleur.

#### Description du DCIRIS: {#dciris-description}

<!-- Source: English PDF p95, table unit 822 -->

| Nom du membre | descriptif |
| --- | --- |
| utilisation-dc- iris | Indique s'il faut utiliser la fonction de DC-IRIS |
| vd_iris- gpios | Pin d'impulsion synchrone pour les registres liés à l'ouverture DC pour prendre effet |
| dc-iris- réservé- polarité | Réglage de la polarité d'ouverture DC, si 0 signifie que l'ouverture est entièrement ouverte, vous pouvez définir cette propriété pour inverser |
| dc-iris- max-log | La plage de valeurs cible de l'iris DC est 0~1023, la plage effective réelle peut être relativement petite, ce paramètre peut être configuré pour limiter la plage effective |

#### Brève description du type de données {#brief-description-of-data-type-4}

##### structure spi_driver {#struct-spi_driver}

[Description]

Définir les informations du pilote de périphérique de la plate-forme

[Définition]

```text
  struct spi_driver {
          int (*probe)(struct spi_device *spi);
          int (*remove)(struct spi_device *spi);
          struct device_driver driver;
          const struct spi_device_id *id_table;
  };
```

[Membre clé]

<!-- Source: English PDF p96, table unit 830 -->

| Nom du membre | descriptif |
| --- | --- |
| @driver | Le pilote struct device_driver contient principalement le nom du pilote et of_match_table pour la correspondance avec les périphériques enregistrés par DTS. Lorsque le champ compatible dans of_match_table correspond au champ compatible dans le fichier dts, la fonction .probe sera appelée |
| @id_table | Si le noyau n'utilise pas of_match_table et dts les équipements enregistrés pour la correspondance, le noyau utilise la table pour la correspondance |
| @probe | Rappel pour la liaison de périphérique |
| @supprimer | Rappel pour la dissociation de l'appareil |

[Exemple]

```text
  static const struct spi_device_id motor_match_id[] = {
      {"relmon,ms41908", 0 },
      { }
  };
  static struct spi_driver motor_dev_driver = {
      .driver = {
          .name = DRIVER_NAME,
          .of_match_table = of_match_ptr(motor_dev_of_match),
      },
      .probe      = &motor_dev_probe,
      .remove     = &motor_dev_remove,
      .id_table   = motor_match_id,
  };
```

##### structure v4l2_subdev_core_ops {#struct-v4l2_subdev_core_ops-4}

[Description]

Définissez les rappels des opérations principales pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
               unsigned long arg);
  #endif
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p97, table unit 839 -->

| Nom du membre | descriptif |
| --- | --- |
| .ioctl | appelé à la fin du gestionnaire de syscall ioctl() au coeur V4L2.utilisé pour fournir un support pour les ioctls privés utilisés sur le pilote. |
| .compat_ioctl32 | appelé quand une application 32 bits utilise un noyau 64 bits, afin de corriger les données transmises depuis/vers l'espace utilisateur.afin de corriger les données transmises depuis/vers l'espace utilisateur. |

[Exemple]

```text
  static const struct v4l2_subdev_core_ops motor_core_ops = {
      .ioctl = motor_ioctl,
  };
  static const struct v4l2_subdev_ops motor_subdev_ops = {
      .core   = &motor_core_ops,
  };
```

##### structure v4l2_ctrl_ops {#struct-v4l2_ctrl_ops-4}

[Description]

Les opérations de contrôle que le pilote doit assurer.

[Définition]

```text
  struct v4l2_ctrl_ops {
      int (*g_volatile_ctrl)(struct v4l2_ctrl *ctrl);
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

[Membre clé]

<!-- Source: English PDF p97, table unit 848 -->

| Nom du membre | descriptif |
| --- | --- |
| .g_volatile_ctrl | Obtenez une nouvelle valeur pour ce contrôle. Généralement, seulement pertinent pour les commandes volatiles (et habituellement en lecture seule), comme un contrôle qui retourne la force du signal courant qui change continuellement. |
| .s_ctrl | En fait, définissez la nouvelle valeur de contrôle. s_ctrl est obligatoire. Le ctrl-&gt;handler- &gt;lock est maintenu lorsque ces opérations sont appelées, de sorte que personne d'autre ne peut accéder aux contrôles détenus par ce gestionnaire. |

[Exemple]

```text
  static const struct v4l2_ctrl_ops motor_ctrl_ops = {
      .s_ctrl = motor_s_ctrl,
  };
```

#### Description sommaire de l'API {#api-brief-description-4}

##### xxxx_set_ctrl {#xxxx_set_ctrl-4}

[description]

Appeler v4l2_control standard pour définir la mise au point, le zoom, la position d'ouverture P

Le pilote implémente les commandes standard v4l2 suivantes :

<!-- Source: English PDF p98, table unit 856 -->

| Nom du paramètre | Descriptif |
| --- | --- |
| V4L2_CID_FOCUS_ABSOLUTE | Contrôler la focale, 0 signifie la longueur focale minimale, claire près |
| V4L2_CID_ZOOM_ABSOLUTE | Contrôler le facteur de zoom, 0 signifie que le facteur de zoom est le plus petit et l'angle de vue le plus grand |
| V4L2_CID_IRIS_ABSOLUTE | Contrôler la taille de l'ouverture, 0 signifie que l'ouverture est fermée |
| V4L2_CID_ZOOM_CONTINUOUS | Contrôler le zoom du facteur de zoom1, utilisé lorsque plusieurs groupes de zoom sont contrôlés |

[grammaire]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p98, table unit 860 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | entrée |

```text
xxxx_ioctl xxxx_compat_ioctl
```

[description]

La fonction de réalisation de l'ioctl personnalisé comprend principalement les informations sur le temps d'obtention de focus, zoom et ouverture P (temps tampon de début et de fin de mouvement). Comme la lentille utilisée n'a pas de dispositif de positionnement, il est nécessaire de remettre à zéro la position du moteur de la lentille si nécessaire.

##### Le pilote implémente des commandes personnalisées: {#the-driver-implements-custom-commands}

<!-- Source: English PDF p99, table unit 865 -->

| Nom du paramètre | Descriptif |
| --- | --- |
| RK_VIDIOC_VCM_TIMEINFO | Information sur le temps de focalisation, utilisée pour confirmer si le cadre actuel est le cadre efficace après focalisation |
| RK_VIDIOC_ZOOM_TIMEINFO | Informations sur le temps de zoom, utilisées pour confirmer si le cadre actuel est le cadre efficace après le zoom est terminé |
| RK_VIDIOC_IRIS_TIMEINFO | Les informations temporelles de l'ouverture, utilisées pour confirmer si le cadre actuel est le cadre effectif après le réglage de l'ouverture P |
| RK_VIDIOC_ZOOM1_TIMEINFO | Lorsqu'il y a plusieurs groupes de zoom, l'information sur le temps de zoom1 sert à confirmer si le cadre actuel est le cadre efficace après le zoom. |
| RK_VIDIOC_IRIS_CORRECTION | Réinitialisation de la position d'ouverture, ne fonctionne que sur P-IRIS |
| RK_VIDIOC_FOCUS_CORRECTION | Réinitialisation de la position focale |
| RK_VIDIOC_ZOOM_CORRECTION | Redéfinir la position de zoom |
| RK_VIDIOC_ZOOM1_CORRECTION | Double zoom, deuxième groupe de zoom position réinitialise |
| RK_VIDIOC_FOCUS_SET_POSITION | Régler la position de mise au point |
| RK_VIDIOC_ZOOM_SET_POSITION | Définir les paramètres de focus suivants et réaliser le zoom multi-étapes et le lien de focus selon la courbe de zoom |

Remarque :

1\. Afin de résoudre le problème de l'inexactitude de la position absolue du moteur causée par l'écart de vitesse, en fixant une direction comme direction positive et l'autre comme direction négative, la position initiale du rapport est coincée dans la direction positive. Lorsque le moteur va dans la direction négative, il doit aller plus que le rapport. Le nombre d'étapes de dégagement est n, puis le nombre d'étapes dans la direction positive est n, de sorte que le train peut rester coincé dans la direction positive, qui est appelée callback. Le callback assure l'exactitude de la position absolue. Cependant, le nombre d'étapes de rappel est plus grand que l'écart de vitesse. Lors de la mise au point manuelle ou automatique, si vous déplacez dans la direction négative pour plusieurs fois, le callback continu donnera aux gens la sensation de jitters, de sorte que vous ne pouvez pas callback chaque fois que vous bougez dans la direction négative. Les nouvelles interfaces RK_VIDIOC_FOCUS_SET_POSITION et RK_VIDIOC_ZOOM_SET_POSITION sont déterminées par l'algorithme af s'il faut rappeler. Les commandes standard v4l2 V4L2_CID_FOCUS_ABSOLUTE et V4L2_CID_ZOOM_ABSOLUTE ne rappellent pas et ne sont utilisées qu'en mode manuel. RK_VIDIOC_ZOOM_SET_POSITION contient des paramètres de focus et zoom. Le focus est réglé synchronement pendant le processus de zoom pour rendre l'image excessivement naturelle.

2\. Afin de résoudre l'écart de vitesse au début, en configurant le focus-backlash, en marchant dans la direction négative, prendre plus de mesures de l'écart de vitesse pour compenser l'écart de vitesse. Cependant, en raison de la différence individuelle de l'écart de vitesse de la lentille, il y a une erreur dans l'étalonnage et la charge de travail de calibrage est grande, donc ce paramètre est rejeté. Le lecteur conserve sa conception, et il peut encore être utilisé si la précision de position du moteur n'est pas élevée.

[grammaire]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[paramètre]

<!-- Source: English PDF p100, table unit 874 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| cmd | commande ioctl | entrée |
| *argument/argument | Pointeur de paramètre | sortie |

[valeur de retour]

<!-- Source: English PDF p100, table unit 876 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

#### Piloter les étapes de migration {#drive-migration-steps-4}

Pour les puces de pilote contrôlées par SPI, vous pouvez utiliser le cadre SPI pour la migration des pilotes de périphérique, MS41908 comme référence. Référence du pilote: / kernel/drivers/media/spi/ms41908.c

Les étapes de migration sont les suivantes:

##### 1.Mise en œuvre de la partie standard du pilote sous-appareil spi. {#1implement-the-standard-spi-sub-device-driver-part}

1.1 Selon la description de la structure spi_driver, les parties suivantes sont principalement réalisées:

struct pilote.nom

pilote de structure. of_match_table

fonction de la sonde

supprimer la fonction

1.2 Description détaillée de la mise en œuvre de la fonction de sonde:

1) Acquisition de ressources d'équipement, principalement pour obtenir des ressources DTS, référence MS41908 enregistrement de périphérique(DTS);

1.1) Définition des ressources privées RK, méthodes de dénomination telles que rockchip, camera-module-xxx, principalement pour fournir les paramètres d'équipement et l'équipement de caméra correspondant.

1.2) Obtenir les paramètres de configuration liés au moteur, qui sont définis en fonction des exigences de la puce et essayer de rendre les paramètres liés au mouvement du moteur configurable.

2\. hrtimer_init, initialisation Timer, ms41908 utilise le signal vd comme signal de déclenchement. Le minuteur est utilisé pour fixer la période de chaque vd, ce qui est pratique pour le fonctionnement. Le registre de ms41908 prend effet après le signal vd. Chaque fois que la valeur du registre doit être modifiée, il peut être avancé avant le signal vd. Registre de configuration. Il convient de noter que la vitesse de mouvement et le nombre d'étapes de mouvement configurées par le registre doivent être dans la plage de la période vd, et le nombre d'étapes qui dépassent la période vd sera perdu.

3)init_completion,Le mécanisme de synchronisation est réalisé par achèvement. Pour le même moteur, la prochaine opération ne peut être effectuée qu'après la dernière opération.

4\. Initialisation de l'appareil v4l2 et de l'entité média

v412 sous-appareil: v4l2_i2c_subdev_init, le pilote exige que subdev ait son propre nœud de périphérique pour que rkaiq puisse accéder au mode utilisateur et réalise le contrôle du moteur à travers ce noeud de périphérique;

entité média : media_entity_init ;

5\. Nom du périphérique & #160;:

```text
  snprintf(sd->name, sizeof(sd->name), "m%02d_%s_%s",
           motor->module_index, facing,
           DRIVER_NAME);
```

##### 2.Mise en œuvre v412 sous-pilote de dispositif, principalement mettre en œuvre les 2 membres suivants: {#2implement-v4l2-sub-device-driver-mainly-implement-the-following-2-members}

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 Se référer aux instructions v4l2_subdev_core_ops pour implémenter la fonction callback, principalement implémenter les fonctions callback suivantes :

```text
  .ioctl
  .compat_ioctl32
```

2.2 Consultez les instructions v4l2_ctrl_ops pour implémenter la fonction callback, principalement pour implémenter les fonctions callback suivantes :

```text
.g_volatile_ctrl
.s_ctrl
```

## Lecteur DC-IRIS {#dc-iris-drive}

Par rapport à P-IRIS, DC-IRIS ne peut pas connaître avec précision la taille de l'ouverture d'ouverture. En général, la scène est entièrement ouverte par défaut. Lorsque l'exposition est ajustée au minimum, l'image est encore surexposée, puis entre dans le réglage de l'ouverture. Lorsque l'exposition est réglée au maximum, l'image est toujours sous exposition, entrez le réglage de l'ouverture. Le moteur DC-IRIS est un moteur DC, qui tamponne la vitesse de réglage du moteur par la rétroaction négative du dispositif Hall. Pour le moteur, tant que le moteur est commandé par un PWM, lorsque le cycle de travail du PWM est inférieur à 20%, l'iris se ferme lentement jusqu'à ce qu'il soit complètement fermé. Plus le cycle de service est petit, plus l'iris se ferme rapidement; lorsque le cycle de service est supérieur à L'ouverture de 40% s'ouvre lentement, plus le cycle de service est grand, plus la vitesse d'ouverture est rapide; l'ouverture dans la plage de 20% ~ 40% est en état de cale. Les 20 % et 40 % ne sont pas des valeurs fixes, qui sont liées à la fréquence de pwm et à la précision des appareils matériels réels. pilote de référence: / kernel/drivers/media/i2c/hall-dc-motor.c

### Enregistrement des appareils DC-IRIS (DTS) {#dc-iris-device-registration-dts}

```text
  hal_dc_motor: hal_dc_motor{
          status = "okay";
          compatible = "rockchip,hall-dc";
          pwms = <&pwm6 0 2500 0>;
          rockchip,camera-module-index = <1>;
          rockchip,camera-module-facing = "front";
  };
  &pwm6 {
          status = "okay";
          pinctrl-names = "active";
          pinctrl-0 = <&pwm6m0_pins_pull_down>;
  };
  &i2c1 {
      imx334: imx334@1a {
          ...
          lens-focus = <&hal_dc_motor>;
          ...
      }
  }
```

#### Brève description du type de données {#brief-description-of-data-type-5}

##### structure platform_driver {#struct-platform_driver-1}

[Description]

Définir les informations du pilote de périphérique de la plate-forme

[Définition]

```text
  struct platform_driver {
          int (*probe)(struct platform_device *);
          int (*remove)(struct platform_device *);
          void (*shutdown)(struct platform_device *);
          int (*suspend)(struct platform_device *, pm_message_t state);
          int (*resume)(struct platform_device *);
          struct device_driver driver;
          const struct platform_device_id *id_table;
          bool prevent_deferred_probe;
  };
```

[Membre clé]

<!-- Source: English PDF p103, table unit 917 -->

| Nom du membre | Descriptif |
| --- | --- |
| @driver | Le pilote struct device_driver contient principalement le nom du pilote et of_match_table pour la correspondance avec les périphériques enregistrés par DTS. Lorsque le champ compatible dans of_match_table correspond au champ compatible dans le fichier dts, la fonction .probe sera appelée |
| @id_table | Si le noyau n'utilise pas of_match_table et dts les équipements enregistrés pour la correspondance, le noyau utilise la table pour la correspondance |
| @probe | Rappel pour la liaison de périphérique |
| @supprimer | Rappel pour la dissociation de l'appareil |

[Exemple]

```text
  #if defined(CONFIG_OF)
  static const struct of_device_id motor_dev_of_match[] = {
      { .compatible = "rockchip,hall-dc", },
      {},
  };
  #endif
  static struct platform_driver motor_dev_driver = {
      .driver = {
          .name = DRIVER_NAME,
          .owner = THIS_MODULE,
          .of_match_table = of_match_ptr(motor_dev_of_match),
      },
      .probe = motor_dev_probe,
      .remove = motor_dev_remove,
  };
  module_platform_driver(motor_dev_driver);
```

##### structure v4l2_subdev_core_ops {#struct-v4l2_subdev_core_ops-5}

[Description]

Définissez les rappels des opérations principales pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
               unsigned long arg);
  #endif
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p104, table unit 926 -->

| Nom du membre | Descriptif |
| --- | --- |
| .ioctl | appelé à la fin du gestionnaire de syscall ioctl() au coeur V4L2.utilisé pour fournir un support pour les ioctls privés utilisés sur le pilote. |
| .compat_ioctl32 | appelé quand une application 32 bits utilise un noyau 64 bits, afin de corriger les données transmises depuis/vers l'espace utilisateur.afin de corriger les données transmises depuis/vers l'espace utilisateur. |

[Exemple]

```text
  static const struct v4l2_subdev_core_ops motor_core_ops = {
      .ioctl = motor_ioctl,
  };
  static const struct v4l2_subdev_ops motor_subdev_ops = {
      .core   = &motor_core_ops,
  };
```

##### structure v4l2_ctrl_ops {#struct-v4l2_ctrl_ops-5}

[Description]

Les opérations de contrôle que le pilote doit assurer.

[Définition]

```text
  struct v4l2_ctrl_ops {
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

[Membre clé]

<!-- Source: English PDF p104, table unit 935 -->

| Nom du membre | Descriptif |
| --- | --- |
| .s_ctrl | En fait, définissez la nouvelle valeur de contrôle. s_ctrl est obligatoire. Le ctrl-&gt;handler-&gt;lock est maintenu lorsque ces opérations sont appelées, de sorte que personne d'autre ne peut accéder aux contrôles détenus par ce gestionnaire. |

[Exemple]

```text
  static const struct v4l2_ctrl_ops motor_ctrl_ops = {
      .s_ctrl = motor_s_ctrl,
  };
```

#### Description sommaire de l'API {#api-brief-description-5}

##### xxxx_set_ctrl {#xxxx_set_ctrl-5}

[description]

Appelez la position standard v4l2_control iris, l'iris DC ne peut pas connaître la position spécifique de l'iris, la valeur définie ici est le rapport de droits de pwm.

Les commandes standard v412 suivantes sont mises en œuvre :

<!-- Source: English PDF p105, table unit 943 -->

| Nom du paramètre | Descriptif |
| --- | --- |
| V4L2_CID_IRIS_ABSOLUTE | Réglez le cycle de fonctionnement du pwm qui commande l'iris, plage (0 ~ 100) |

[grammaire]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p105, table unit 947 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | entrée |

[valeur de retour]

<!-- Source: English PDF p105, table unit 949 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

```text
xxxx_ioctl xxxx_compat_ioctl
```

[description]

Actuellement, il n'y a pas de définition privée à mettre en œuvre et l'enregistrement du cadre v412 est nécessaire pour mettre en oeuvre des fonctions vides.

[grammaire]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[paramètre]

<!-- Source: English PDF p105, table unit 956 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| cmd | commande ioctl | entrée |
| *argument/argument | Pointeur de paramètre | Sortie |

[valeur de retour]

<!-- Source: English PDF p105, table unit 958 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

#### Piloter les étapes de migration {#drive-migration-steps-5}

Référence du pilote: /kernel/drivers/media/i2c/hall-dc-motor.c

Les étapes de migration sont les suivantes:

##### 1. Mettre en œuvre la partie standard du pilote de sous-dispositif de plate-forme. {#1-implement-the-standard-platform-sub-device-driver-part-1}

1.1 D'après la description de la struct platform_driver, les parties suivantes sont principalement réalisées :

struct pilote.nom

pilote de structure. of_match_table

fonction de la sonde

supprimer la fonction

1.2 Description détaillée de la mise en œuvre de la fonction sonde :

1\. l'acquisition de ressources d'appareils, principalement pour obtenir des ressources DTS, se réfère à l'enregistrement DC-IRIS des appareils (DTS);

1.1) Définition de ressources privées RK, méthodes de nommage telles que la puce à roche, caméra-module-xxx, principalement pour fournir des paramètres d'équipement et de l'équipement de caméra à correspondre. À 1.2) Pour obtenir des ressources pwm, veillez à savoir si le noeud pwm est activé.

2\. Initialisation de l'appareil v4l2 et de l'entité multimédia.

v412 sous-appareil: v4l2_i2c_subdev_init, le pilote exige que subdev ait son propre nœud de périphérique pour que rkaiq puisse accéder au mode utilisateur et réalise le contrôle du moteur à travers ce noeud de périphérique;

entité média : media_entity_init ;

3\. Nom du périphérique Flash :

```text
  snprintf(sd->name, sizeof(sd->name), "m%02d_%s_%s",
           motor->module_index, facing,
           DRIVER_NAME);
```

##### 2. Mettre en œuvre le pilote de sous-dispositif v412, qui met principalement en œuvre les 2 membres suivants: {#2-implement-the-v4l2-sub-device-driver-which-mainly-implements-the-following-2-members-3}

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 Reportez-vous à v4l2_subdev_core_ops pour expliquer l'implémentation de la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
  ioctl
  .compat_ioctl32
```

Le callback n'a pas besoin actuellement d'implémenter des commandes spécifiques, mais en tant que sous-dispositif de v412, la fonction opération doit être implémentée, donc une fonction vide est implémentée ici.

2.2 Référez-vous à la description de v4l2_ctrl_ops pour implémenter la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
.g_volatile_ctrl.s_ctrl
```

.g_volatile_ctrl et .s_ctrl implémentent les commandes suivantes avec le contrôle standard v412 :

<!-- Source: English PDF p107, table unit 985 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_IRIS_ABSOLUTE | Réglez le cycle de fonctionnement du pwm qui commande l'iris, plage (0 ~ 100) |

## pilote RK-IRCUT {#rk-ircut-driver}

L'IRCUT est commandé par deux fils. Une alimentation de 3,5v ~6v est appliquée aux deux fils. L'IRCUT peut être commuté en inversant les pôles positifs et négatifs de l'alimentation IRCUT et en respectant le temps de puissance de 100ms±10%. Le pilote contrôle la direction de sortie du courant du pilote moteur à travers deux gpio. Les commandes gpio sont ouvertes (ligne rouge) et proches (ligne noire). Le courant se déplace d'ouvert à fermé, qui est le filtre coupe infrarouge, fonctionnant pendant la journée; le courant se déplace de près à ouvert, qui est une feuille de verre blanc et fonctionne la nuit.

### Enregistrement des appareils RK-IRCUT (DTS) {#rk-ircut-device-registration-dts}

```text
  cam_ircut0: cam_ircut {
          status = "okay";
          compatible = "rockchip,ircut";
          ircut-open-gpios = <&gpio2 RK_PA7 GPIO_ACTIVE_HIGH>;
          ircut-close-gpios  = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
          rockchip,camera-module-index = <1>;
          rockchip,camera-module-facing = "front";
  };
  &i2c1 {
      imx334: imx334@1a {
          ...
          ir-cut = <&cam_ircut0>;
          ...
      }
  }
```

#### Brève description du type de données {#brief-description-of-data-type-6}

##### structure platform_driver {#struct-platform_driver-2}

[Description]

Définir les informations du pilote de périphérique de la plate-forme

[Définition]

```text
  struct platform_driver {
          int (*probe)(struct platform_device *);
          int (*remove)(struct platform_device *);
          void (*shutdown)(struct platform_device *);
          int (*suspend)(struct platform_device *, pm_message_t state);
          int (*resume)(struct platform_device *);
          struct device_driver driver;
          const struct platform_device_id *id_table;
          bool prevent_deferred_probe;
  };
```

[Membre clé]

<!-- Source: English PDF p108, table unit 997 -->

| Nom du membre | Descriptif |
| --- | --- |
| @driver | Le pilote struct device_driver contient principalement le nom du pilote et of_match_table pour la correspondance avec les périphériques enregistrés par DTS. Lorsque le champ compatible dans of_match_table correspond au champ compatible dans le fichier dts, la fonction .probe sera appelée |
| @id_table | Si le noyau n'utilise pas of_match_table et dts les équipements enregistrés pour la correspondance, le noyau utilise la table pour la correspondance |
| @probe | Rappel pour la liaison de périphérique |
| @supprimer | Rappel pour la dissociation de l'appareil |

[Exemple]

```text
  #if defined(CONFIG_OF)
  static const struct of_device_id ircut_of_match[] = {
      { .compatible = "rockchip,ircut", },
      {},
  };
  #endif
  static struct platform_driver ircut_driver = {
      .driver = {
          .name = RK_IRCUT_NAME,
          .of_match_table = of_match_ptr(ircut_of_match),
      },
      .probe = ircut_probe,
      .remove = ircut_drv_remove,
  };
  module_platform_driver(ircut_driver);
```

##### structure v4l2_subdev_core_ops {#struct-v4l2_subdev_core_ops-6}

[Description]

Définissez les rappels des opérations principales pour les sous-développeurs.

[Définition]

```text
  struct v4l2_subdev_core_ops {
      ……
      long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
  #ifdef CONFIG_COMPAT
      long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
               unsigned long arg);
  #endif
      ……
  };
```

[Membre clé]

<!-- Source: English PDF p109, table unit 1006 -->

| Nom du membre | Descriptif |
| --- | --- |
| .ioctl | appelé à la fin du gestionnaire de syscall ioctl() au coeur V4L2.utilisé pour fournir un support pour les ioctls privés utilisés sur le pilote. |
| .compat_ioctl32 | appelé quand une application 32 bits utilise un noyau 64 bits, afin de corriger les données transmises depuis/vers l'espace utilisateur.afin de corriger les données transmises depuis/vers l'espace utilisateur. |

[Exemple]

```text
  static const struct v4l2_subdev_core_ops ircut_core_ops = {
      .ioctl = ircut_ioctl,
  };
  static const struct v4l2_subdev_ops ircut_subdev_ops = {
      .core   = &ircut_core_ops,
  };
```

##### structure v4l2_ctrl_ops {#struct-v4l2_ctrl_ops-6}

[Description]

Les opérations de contrôle que le pilote doit assurer.

[Définition]

```text
  struct v4l2_ctrl_ops {
      int (*s_ctrl)(struct v4l2_ctrl *ctrl);
  };
```

[Membre clé]

<!-- Source: English PDF p110, table unit 1015 -->

| Nom du membre | Descriptif |
| --- | --- |
| .s_ctrl | En fait, définissez la nouvelle valeur de contrôle. s_ctrl est obligatoire. Le ctrl-&gt;handler-&gt;lock est maintenu lorsque ces opérations sont appelées, de sorte que personne d'autre ne peut accéder aux contrôles détenus par ce gestionnaire. |

[Exemple]

```text
  static const struct v4l2_ctrl_ops ircut_ctrl_ops = {
      .s_ctrl = ircut_s_ctrl,
  };
```

#### Description sommaire de l'API {#api-brief-description-6}

##### xxxx_set_ctrl {#xxxx_set_ctrl-6}

[description]

Appelez la norme v4l2_control pour changer IRCUT.

Les commandes standard v412 suivantes sont mises en œuvre :

<!-- Source: English PDF p110, table unit 1023 -->

| Nom du paramètre | Descriptif |
| --- | --- |
| V4L2_CID_BAND_STOP_FILTER | 0 est l'état CLOSE, la lumière infrarouge peut entrer; 3 est l'état OUVERT, la lumière infrarouge ne peut pas entrer; |

[grammaire]

```text
  static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

[paramètre]

<!-- Source: English PDF p110, table unit 1027 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *ctrl | pointeur de structure de contrôle v4l2 | entrée |

[valeur de retour]

<!-- Source: English PDF p110, table unit 1029 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

```text
xxxx_ioctl xxxx_compat_ioctl
```

[description]

Actuellement, il n'y a pas de définition privée à mettre en œuvre et l'enregistrement du cadre v412 est nécessaire pour mettre en oeuvre des fonctions vides.

[grammaire]

```text
  static int xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
  static long xxxx_compat_ioctl32(struct v4l2_subdev *sd, unsigned int cmd,
  unsigned long arg)
```

[paramètre]

<!-- Source: English PDF p111, table unit 1036 -->

| Nom du paramètre | Descriptif | Entrée et sortie |
| --- | --- | --- |
| *sd | v412 pointeur de structure sous-dev | entrée |
| cmd | commande ioctl | entrée |
| *argument/argument | Pointeur de paramètre | Sortie |

[valeur de retour]

<!-- Source: English PDF p111, table unit 1038 -->

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Pas 0 | Échec |

#### Piloter les étapes de migration {#drive-migration-steps-6}

Référence du pilote: /kernel/drivers/media/i2c/rk_ircut.c

Les étapes de migration sont les suivantes:

##### 1. Mettre en œuvre la partie standard du pilote de sous-dispositif de plate-forme. {#1-implement-the-standard-platform-sub-device-driver-part-2}

1.1 D'après la description de la struct platform_driver, les parties suivantes sont principalement réalisées :

struct pilote.nom

pilote de structure. of_match_table

fonction de la sonde

supprimer la fonction

1.2 Description détaillée de la mise en œuvre de la fonction sonde :

1\. L'acquisition de ressources en matériel, principalement pour obtenir des ressources du SRD, fait référence à l'enregistrement du matériel RK-IRCUT (SRD);

1.1) Définition des ressources privées RK, méthodes de dénomination telles que rockchip, camera-module-xxx, principalement pour fournir les paramètres d'équipement et l'équipement de caméra correspondant.

1.2) Obtenir des ressources gpio ouvertes et étroites;

2\. init_completion, le mécanisme de synchronisation est réalisé par achèvement. Puisqu'il faut environ 100ms pour changer l'IRCUT, le mécanisme de synchronisation de l'achèvement est nécessaire pour s'assurer que le dernier commutateur IRCUT a été terminé avant que l'opération puisse être effectuée à nouveau;

3\. Créer une file d'attente de travail et placer l'opération de commutation sur la file d'attente de travail pour éviter le blocage à long terme;

4\. Initialisation de l'appareil v4l2 et de l'entité multimédia.

v412 sous-appareil: v4l2_i2c_subdev_init, le pilote exige que subdev ait son propre nœud de périphérique pour que rkaiq puisse accéder, et contrôle IRCUT à travers ce noeud de périphérique;

entité média : media_entity_init ;

```text
  sd->entity.function = MEDIA_ENT_F_LENS;
  sd->entity.flags = 1;//flag is fixed to 1, used to distinguish other sub-devices of MEDIA_ENT_F_LENS type
```

5\. Nom du périphérique & #160;:

```text
  snprintf(sd->name, sizeof(sd->name), "m%02d_%s_%s",
           ircut->module_index, facing,
           RK_IRCUT_NAME);
```

##### 2. Mettre en œuvre le pilote de sous-dispositif v412, qui met principalement en œuvre les 2 membres suivants: {#2-implement-the-v4l2-sub-device-driver-which-mainly-implements-the-following-2-members-4}

```text
  struct v4l2_subdev_core_ops
  struct v4l2_ctrl_ops
```

2.1 Reportez-vous à v4l2_subdev_core_ops pour expliquer l'implémentation de la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
  .ioctl
  .compat_ioctl32
```

Ce callback n'a pas besoin actuellement d'implémenter des commandes privées, mais l'enregistrement du cadre v412 l'exige, donc une fonction vide est implémentée et le contenu de la fonction peut être complété en fonction des besoins à l'avenir.

2.2 Référez-vous à la description de v4l2_ctrl_ops pour implémenter la fonction de rappel, qui implémente principalement les fonctions de rappel suivantes :

```text
.s_ctrl
```

.s_ctrl implémente les commandes suivantes avec le contrôle standard v4l2 :

<!-- Source: English PDF p112, table unit 1072 -->

| Nom du membre | Descriptif |
| --- | --- |
| V4L2_CID_BAND_STOP_FILTER | 0 est l'état CLOSE, la lumière infrarouge peut entrer; 3 est l'état OUVERT, la lumière infrarouge ne peut pas entrer; |

## outil media-ctl v4l2-ctl {#media-ctl-v4l2-ctl-tool}

L'outil media-ctl fonctionne à travers des dispositifs multimédias tels que /dev/medio0. Il gère le format, la taille et le lien de chaque noeud dans la topologie des médias.

L'outil v4l2-ctl est pour les appareils vidéo tels que /dev/video0 et /dev/video1. Il effectue une série d'opérations telles que set_fmt, reqbuf, qbuf, dqbuf, stream_on, stream_off, etc. sur l'appareil vidéo.

Pour une utilisation spécifique, veuillez consulter les informations d'aide de la commande. Voici quelques utilisations courantes.

1\. Topologie d'impression

```text
  media-ctl -p -d /dev/media0
```

Remarque : Il y a beaucoup de nœuds périphériques dans isp2, et les nœuds media0/media1/media2 peuvent exister. Vous devez énumérer et afficher les informations de périphérique un par un.

2\. Lien

```text
  media-ctl -l'"rkisp-isp-subdev":2->"rkisp-bridge-ispp":0[0]'
  media-ctl -l'"rkisp-isp-subdev":2->"rkisp_mainpath":0[1]'
```

Note : Déconnectez le chemin d'ispp, link to main_path, saisissez l'image brute de main_path, media- ctl ne précise pas le périphérique, la valeur par défaut est /dev/media0 périphérique, vous devez confirmer quel périphérique rkisp-isp-subdev est accroché sur le noeud, il est généralement /dev/media1.

3\. Modifier fmt/size

```text
  media-ctl -d /dev/media0 \
  --set-v4l2'"ov5695 7-0036":0[fmt:SBGGR10_1X10/640x480]'
```

Remarque : Vous devez confirmer quel périphérique multimédia le nœud de l'appareil photo (ov5695 7-0036) est monté.

4\. Réglez fmt et saisissez le cadre

```text
  v4l2-ctl -d /dev/video0 \
  --set-fmt-video=width=720,height=480,pixelformat=NV12 \
  --stream-mmap=3 \
  --stream-skip=3 \
  --stream-to=/tmp/cif.out \
  --stream-count=1 \
  --stream-poll
```

5\. Régler l'exposition, le gain et les autres contrôles

```text
  v4l2-ctl -d /dev/video3 --set-ctrl'exposure=1216,analogue_gain=10'
```

Remarque : Le pilote isp appellera la commande de contrôle du sous-appareil de l'appareil photo, de sorte que le périphérique spécifié comme vidéo3 (main_path ou self_path) peut être réglé à l'exposition, vicap n'appellera pas la commande de contrôle du sous-appareil de l'appareil photo, et le réglage de la commande directement sur le nœud d'acquisition échouera. La bonne façon est de trouver le noeud de périphérique de l'appareil photo est /dev/v4l-subdevX et de configurer directement le nœud terminal.

## RV1109/RV1126 Memory Optimization Guide {#rv1109rv1126-memory-optimization-guide}

```text
MIPI -> DDR_1 -> ISP -> DDR_2 -> ISPP(TNR) -> DDR_3 -> ISPP(NR&Sharp) -> DDR_4 -> ISPP(FEC) -> DDR_5
```

1\. DDR_1: Vicap données brutes est écrit à ddr, ou isp mipi données brutes est écrit à ddr, et isp lit les données brutes de ddr pour le traitement

Mémoire occupée: buf_cnt * buf_size * N, (N = 1: mode linéaire, 2: hdr2 mode frame 3: hdr3 mode frame).

buf_size: ALIGN(largeur * bpp / 8, 256) * hauteur; //bpp est la largeur du bit, brut8 brut10 ou brut12

buf_cnt : 4 par défaut, définir le code de bibliothèque aiq hwi/isp20/CamHwIsp20.h, 3 au moins.

```text
#define ISP_TX_BUF_NUM 4
#define VIPCAP_TX_BUF_NUM 4
```

2\. DDR_2: isp fbc yuv420 et les données de gain sont écrites à ddr, et ispp lit à partir de ddr pour le traitement

Mémoire occupée: buf_size * buf_cnt

```text
buf_size: ALIGN(width, 64) * ALIGN(height, 128) / 16 + ALIGN(width, 16) * ALIGN(hieght, 16) * 1.5625
```

buf_cnt: 4 bufs en mode tnr 3to1, 3 bufs en mode 2to1, le mode est configuré en iq xml

3\. DDR_3: ispp tnr fbc yuv420 et obtenir des données écrites à ddr, ispp NR&Sharp lit et traite à nouveau depuis ddr

Mémoire occupée: buf_size * buf_cnt

```text
buf_size: ALIGN(width, 64) * ALIGN(height, 128) / 16 + ALIGN(width, 16) * ALIGN(hieght, 16) * 1.5625
```

buf_cnt: 2, qui est le plus petit

4\. DDR_4: ispp NR&Sharp yuyv data est écrit à ddr, et ispp fec est lu à partir de ddr pour

Mémoire occupée : buf_size * buf_cnt (la fonction féc n'est pas ouverte et n'occupe pas de mémoire)

```text
buf_size: width * height * 2
```

buf_cnt: 2, qui est le plus petit

5\. DDR_5: tampon image de sortie 4 canaux ispp, la taille du tampon est calculée en fonction de la résolution, du format et de la valeur de buf_cnt définie par l'utilisateur

La buf_cnt ci-dessus est l'endroit où la mémoire peut être configurée de manière optimale

isp cma mémoire de taille réservée, peut configurer plus de mémoire et obtenir la taille réelle après l'application de caméra en cours d'exécution.

```text
  isp_reserved: isp {
      compatible = "shared-dma-pool";
      inactive;
      reusable;
      size = <0x10000000>;//256M and need 4M align
  };
  enable cma debug
  +++ b/arch/arm/configs/rv1126_defconfig
  @@ -62,6 +62,8 @@ CONFIG_IOSCHED_BFQ=y
   CONFIG_KSM=y
   CONFIG_DEFAULT_MMAP_MIN_ADDR=32768
   CONFIG_CMA=y
  +CONFIG_CMA_DEBUG=y
  +CONFIG_CMA_DEBUGFS=y
  one page is 4K, 26091 page is 104364K and need 4M align, so config 104M to
  isp_reserved
  [root@RV1126_RV1109:/sys/kernel/debug/cma/cma-isp@0]# ls
  alloc  base_pfn  bitmap  count free  maxchunk order_per_bit  used
  [root@RV1126_RV1109:/sys/kernel/debug/cma/cma-isp@0]# cat used
  26091
```

## Guide d'optimisation des délais RV1109/RV1126 {#rv1109rv1126-delay-optimization-guide}

##### 1 .Config vicap ligne d'attente {#1config-vicap-wait-line}

config wait-line to vicap node on dts, tel que la hauteur est 1520, et wait-line est 760, le tampon est sortie à l'avance sur l'isp après la moitié de l'image est recueillie. Ajustez la ligne d'attente en fonction de la vitesse à laquelle l'isp lit le tampon.

```text
&rkcif_mipi_lvds {
      wait-line = <760>;
};
```

Il peut également être configuré par la commande suivante, qui prend en charge la configuration dynamique

```text
  echo 1000 > /sys/devices/platform/rkcif_mipi_lvds/wait_line
```

Note : La configuration de la ligne d'attente est trop petite, l'isp accède trop tôt à la mémoire tampon, et certaines données n'ont pas encore été collectées. La partie du tampon qui n'a pas recueilli les données est tamponnée par l'image précédente. Lorsque l'écran change radicalement, la fin de l'image sera anormale, montrant un état fractionné. Vous devez sélectionner la ligne d'attente appropriée en fonction du test réel.

##### 2 .config ligne d'attente isp {#2config-isp-wait-line}

config wait-line to isp node on dts, tel que height is 1520, and wait-line is 760, that the image is processed to line 760 output to ispp. Ajustez la ligne d'attente en fonction du temps de traitement des FSI et du temps de traitement ISPP.

```text
&rkisp_vir0 {
      wait-line = <760>;
};
```

Configurer également /sys/module/video_rkisp/parameters/wait_line pour debug,configurer avant ISP vidéo open.

NOTE : La configuration de la ligne d'attente est trop petite et la vitesse de traitement ISPP est plus rapide que ISP, en raison de l'utilisation du format de compression FBC, situation de maintien. Fonction de mouvement et multi-capteurs ne supportent pas cela.

##### 3 .config ispp wait-line pour quatre flux de sortie {#3config-ispp-wait-line-for-four-streams-output}

config wait-line to ispp node on dts, tel que height is 1520, and wait-line is 896, that the image is processed to line 896 output to the backend. Ajustez la ligne d'attente en fonction du temps de traitement ISPP (nr ou fec) et du temps de traitement du backend.

```text
&rkispp_vir0 {
     status = "okay";
     wait-line = <896>;
};
```

Config /sys/module/video_rkispp/parameters/wait_line pour debug,config avant ischp video open.

Remarque : La configuration de la ligne d'attente est trop petite, et la vitesse de traitement du back-end est plus rapide que ISPP, le traitement de l'image back-end sera anormale. Le multi-sensor n'est pas pris en charge.

##### 4 ,Améliorer la vitesse de traitement du matériel {#4improve-hardware-processing-speed}

1) Améliorer l'information

drivers/media/platform/rockchip/isp/hw.c

```text
static const struct isp_clk_info rv1126_isp_clk_rate[] = {
{
.clk_rate = 20,
.refer_data = 0,
}, {
.clk_rate = 600,
.refer_data = 1920, //width
}, {
.clk_rate = 600,
.refer_data = 2688,
}, {
.clk_rate = 600,
.refer_data = 3072,
}, {
.clk_rate = 600,
.refer_data = 3840,
}
};
```

drivers/media/platform/rockchip/ispp/hw.c

```text
static const struct ispp_clk_info rv1126_ispp_clk_rate[] = {
{
.clk_rate = 150,
.refer_data = 0,
}, {
.clk_rate = 500,
.refer_data = 1920 //width
}, {
.clk_rate = 500,
.refer_data = 2688,
}, {
.clk_rate = 500,
.refer_data = 3072,
}, {
.clk_rate = 500,
.refer_data = 3840,
}
};
```

2) Désactiver l'iommu et utiliser la mémoire réservée

```text
   &rkisp_mmu {          status = "disabled";    };
  &rkisp {
        memory-region = <&isp_reserved>;
  };
  &rkispp_mmu {          status = "disabled";   };
  &rkispp {
        memory-region = <&isp_reserved>;
  };
```

## FAQ {#faq}

### Comment obtenir le numéro de version du pilote {#how-to-get-the-driver-version-number}

Obtenu du journal de démarrage du noyau

```text
  rkisp ffb50000.rkisp: rkisp driver version: v00.01.00
  rkispp ffb60000.rkispp: rkispp driver version: v00.01.00
```

Obtenu par

```text
  cat /sys/module/video_rkisp/parameters/version
  cat /sys/module/video_rkispp/parameters/version
```

### Comment juger l'état de chargement du pilote RKISP {#how-to-judge-the-rkisp-driver-loading-status}

Si le pilote RKISP est chargé avec succès, les périphériques vidéo et multimédia seront présents dans le répertoire /dev/. Il peut y avoir plusieurs périphériques /dev/video dans le système, et le nœud vidéo enregistré par RKISP peut être interrogé par /sys.

```text
  localhost ~ # grep'' /sys/class/video4linux/video*/name
```

Vous pouvez également utiliser la commande media-ctl pour imprimer la topologie pour vérifier si le pipeline est normal.

Déterminer si le pilote de caméra est chargé avec succès. Lorsque toutes les caméras sont enregistrées, le noyau va imprimer le journal suivant.

```text
  localhost ~ # dmesg | grep Async
  [0.682982] RKISP: Async subdev notifier completed
```

Si vous constatez que le noyau n'a pas la ligne de log du sous-devant d'Async, veuillez d'abord vérifier si le capteur a des erreurs liées et si la communication I2C est réussie.

### Comment saisir les données RAW et YUV produites par le SIC {#how-to-capture-raw-and-yuv-data-output-by-cis}

Une fois le développement du pilote terminé, vous pouvez directement le pilote à travers la commande standard v4l2-ctl pour obtenir les données de sortie du CIS. Vous pouvez vous référer à l'aide d'utilisation v4l2-ctl:https://www.mankier.com/1/v4l2-ctl

##### Exemple : {#example}

```text
  v4l2-ctl -d /dev/video0  --set-fmt-video=width=1920,height=1080,pixelformat=RG10 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

-d: Spécifier le nom de l'appareil

--set-fmt-video:Fixez la résolution, qui doit être compatible avec la résolution de sortie du capteur. La résolution actuelle du capteur peut être visualisée par media-ctl -p -d /dev/mediaX.

pixelformat:Format de données d'output, tel que BG12=NV12.

--stream-mmap:mmap numéro de tampon.

--stream-count:Le nombre de cadres capturés, plusieurs cadres existent également dans le même fichier.

--stream-to: Spécifiez le chemin de stockage.

--stream-skip:Le nombre de cadres a sauté.

#### Liste des équipements d'appui {#list-of-equipment-support}

##### RV1109/RV1126 {#rv1109rv1126}

<!-- Source: English PDF p119, table unit 1185 -->

| dispositif | interface | format | Nom du noeud du périphérique | Produit brut | Produit YUV |
| --- | --- | --- | --- | --- | --- |
| VICAP | DVP | RAW | vidéo0~video3 | non compacts bruts | Non, je ne sais pas. |
| VICAP | MIPI/LVDS | RAW | vidéo0~video3 | Produit brut compact non compact | Non, je ne sais pas. |
| VICAP | DVP / MIPI / LVDS | YUV | vidéo0~video3 | Non, je ne sais pas. | nv12 nv16 |
| ISP | DVP / MIPI / LVDS | RAW | rkisp_rawwr0 rkisp_rawwr1 rkisp_rawwr2 rkisp_rawwr3 | Produit brut compact non compact | Non, je ne sais pas. |
| ISP | MIPI / LVDS | YUV | rkisp_mainpath | non compacts bruts | nv12 nv16 |
| ISPP | Lire seulement ddr | YUV | rkispp_m_bypass rkispp_scale0 rkispp_scale1 rkispp_scale2 | Non, je ne sais pas. | nv12 nv16 |

##### RK356X {#rk356x}

<!-- Source: English PDF p119, table unit 1187 -->

| dispositif | interface | format | Nom du noeud du périphérique | Produit brut | Produit YUV |
| --- | --- | --- | --- | --- | --- |
| VICAP | DVP | RAW | vidéo0~video3 | non compacts bruts | Non, je ne sais pas. |
| VICAP | MIPI/LVDS | RAW | vidéo0~video3 | Produit brut compact non compact | Non, je ne sais pas. |
| VICAP | DVP / MIPI / LVDS | YUV | vidéo0~video3 | Non, je ne sais pas. | nv12 nv16 |
| ISP | DVP / MIPI / LVDS | RAW | rkisp_rawwr0 rkisp_rawwr1 rkisp_rawwr2 rkisp_rawwr3 | Produit brut compact non compact | Non, je ne sais pas. |
| ISP | MIPI / LVDS | YUV | rkisp_mainpath | non compacts bruts | nv12 nv16 |

Remarque :

1\. Commande de requête de nom de périphérique: media-ctl -p -d /dev/mediaX (X se réfère à 0, 1, 2, 3...)

#### Format de stockage des données brutes {#raw-data-storage-format}

##### Format de stockage non compact RAW {#non-compact-storage-format-raw}

Le type non compact désigne le stockage de données brutes10 et brutes12 par le capteur en 16 bits, alignés sur des bits élevés. En ce qui concerne l'arrangement de stockage des données brutes12 dans la mémoire, en prenant comme exemple un segment de mémoire à 4 octets, la méthode de stockage des données est la suivante:

![Figure 9 originale en anglais, page 120](/docs/rockchip-vi-driver/assets/en-p120-X579.webp)

* Figure 9 de l'original, PDF page 120*

##### Format de stockage compact RAW {#compact-storage-format-raw}

En ce qui concerne l'arrangement de stockage des données brutes12 dans la mémoire, en prenant comme exemple un segment de mémoire à 4 octets, la méthode de stockage des données est la suivante:

![Figure 10 originale anglaise, PDF page 120](/docs/rockchip-vi-driver/assets/en-p120-X580.webp)

* Figure 10, version originale anglaise, page 120*

##### Rappel important : {#important-reminder}

Dispositif de route principale ISP, lorsque les données d'entrée sont Raw10, Raw12, la sortie unifiée est le format de stockage non compact RAW de Raw12

#### Cas d'utilisation de référence: {#reference-use-case}

##### Production de VICAP {#vicap-output-raw}

1=La valeur par défaut est compacte. Vous pouvez passer entre des formats compacts et non compacts en utilisant les commandes suivantes :

```text
      echo 0 > /sys/devices/platform/rkcif_mipi_lvds/compact_test
```

Parmi eux, 0 signifie type non compact, 1 signifie type compact; pour les appareils qui utilisent plusieurs canaux en même temps, la commande peut être modifiée pour:

```text
      echo 0 0 0 0 > /sys/devices/platform/rkcif_mipi_lvds/compact_test
```

les nombres après écho correspondent aux types de stockage des données des canaux vc0, vc1, vc2 et vc3 à leur tour.

2 , vidéo0~3 correspondent à vc0~vc3.

Commande 3-

```text
  v4l2-ctl -d /dev/video0  --set-fmt-video=width=1920,height=1080,pixelformat=RG10 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

##### Sortie de maipath ISP non-compact Raw {#isp-maipath-output-non-compact-raw}

1=Vous devez capturer l'image du sentier principal. La liaison de sortie par défaut de l'isp est rkisp- bridge-ispp. Vous devez passer au chemin principal selon la commande suivante:

```text
      media-ctl -l '"rkisp-isp-subdev":2->"rkisp-bridge-ispp":0[0]'
      media-ctl -l '"rkisp-isp-subdev":2->"rkisp_mainpath":0[1]'
```

Remarque : Si -d n'est pas utilisé, le noeud media0 est utilisé par défaut. Si rkisp-isp-subdev n'est pas dans media0, vous devez spécifier -d au nœud multimédia où il est situé.

Le 0 derrière « rkisp-bridge-ispp » signifie pad0, évier et instructions détaillées pour consulter les documents connexes v412.

2\. Le format de sortie isp est par défaut YUYV8_2X8; basculez vers Bayer RAW en utilisant la commande suivante:

```text
      media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":2[fmt:SBGGR12_1X12/2688x1520]'
```

Note : Le noeud rkisp-isp-subdev n'est pas nécessairement dans media0, -d spécifie le périphérique, vous devez confirmer quel noeud rkisp-isp-subdev est dans.

Le 2 derrière "rkisp-isp-subdev" signifie pad2, source, pour des instructions détaillées, veuillez consulter les documents liés à v412.

Après la modification, vous devez utiliser media-ctl -p -d /dev/mediaX (X=0,1,2,...) pour vérifier si la modification prend effet, et les données brutes saisies après qu'elle prenne effet sont les données brutes originales.

Commande 3-

```text
  v4l2-ctl -d /dev/video0  --set-fmt-video=width=1920,height=1080,pixelformat=RG10 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

##### VU de sortie VICAP: {#vicap-output-yuv}

Seules les données d'entrée sont en format YUV. Si l'entrée est en format RAW, vicap ne peut pas afficher le format YUV.

```text
  v4l2-ctl -d /dev/video0  --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

##### Sortie de l'ISP YUV : {#isp-output-yuv}

```text
  v4l2-ctl -d /dev/video5  --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-count=1 --stream-to=/tmp/cap.raw  --stream-skip=2
```

Remarque :

1\. Pour isp, vous pouvez saisir mainpath ou autopathe, video5 n'est qu'un exemple, veuillez définir en fonction des paramètres réels. 2. Lorsque les données d'entrée ISP sont brutes, le ISP peut convertir les données brutes en données YUV, qui comprend également diverses opérations de traitement d'image. De telles opérations de traitement d'image nécessitent RK AIQ pour contrôler les différents modules de traitement d'image du ISP. Les commandes actuelles ne sont que Dans la partie flux de données, les paramètres du module de traitement d'image adoptent les valeurs par défaut du pilote et l'effet image est généralement dans un état anormal.

##### Sortie ISPP YUV: {#ispp-output-yuv}

La source de données d'entrée ispp rkisp-bridge-ispp;

Les liaisons rkisp_mainpath, rkisp_selfpath et rkispp_input_image doivent être fermées.

rkisp-isp-subdev pad2: format source doit être fmt:YUYV8_2X8,

isp est lié à ispp par défaut, la commande de référence est la suivante,

```text
  media-ctl -l '"rkisp-isp-subdev":2->"rkisp_mainpath":0[0]'
  media-ctl -l '"rkisp-isp-subdev":2->"rkisp_selfpath":0[0]'
  media-ctl -l '"rkisp-isp-subdev":2->"rkisp-bridge-ispp":0[1]'
  media-ctl -d /dev/media1 -l '"rkispp_input_image":0->"rkispp-subdev":0[1]'
  v4l2-ctl -d /dev/video13 \
  --set-fmt-video=width=2688,height=1520,pixelformat=NV12 \
  --stream-mmap=3 --stream-to=/tmp/nv12.out --stream-count=20 --stram-poll
```

Note : Le nom du périphérique -d peut sélectionner les nœuds suivants selon les exigences de la capture d'écran, et les noms de noeuds correspondants peuvent être consultés via media-ctl -p -d /dev/mediaX.

<!-- Source: English PDF p122, table unit 1235 -->

| Noeud | Capacité de production |
| --- | --- |
| rkispp_m_bypass | Résolution complète et format yuv |
| rkispp_scale0 | Résolution complète ou à échelle et gamme yuv formatScale:[1 8] rapport, largeur maximale 3264 |
| rkispp_scale1 | Résolution complète ou à l'échelle et gamme Yuv formatScale:[2 8] rapport, largeur max 1280 |
| rkispp_scale2 | Résolution complète ou à l'échelle et gamme Yuv formatScale:[2 8] rapport, largeur max 1280 |

### Comment changer la résolution de sortie du pilote CIS {#how-to-switch-cis-driver-output-resolution}

1=Pour le pilote du capteur qui prend en charge plusieurs résolutions, lorsque vous devez capturer les données brutes d'une autre résolution, vous pouvez changer la résolution actuellement utilisée par le capteur avec la commande suivante:

```text
  media-ctl -d /dev/media0 --set-v4l2 '"m01_f_os04a10 1-0036-1":0[fmt:SBGGR12_1X12/2688x1520]'
```

Note : m01_f_os04a10 1-0036-1 est le nom du nœud du capteur, suivi du format requis, à condition que la configuration du format soit prise en charge dans le pilote du capteur

2 . Pour vicap, vous devez seulement définir le nœud du capteur, et pour l'isp, vous devez aussi définir le format d'entrée et de sortie de l'isp. La commande de référence est la suivante :

```text
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":0[fmt:SBGGR12_1X12/2688x1520]'
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":0[crop:(0,0)/2688x1520]'
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":2[fmt:SBGGR12_1X12/2688x1520]'
  media-ctl -d /dev/media0 --set-v4l2 '"rkisp-isp-subdev":2[crop:(0,0)/2688x1520]'
```

### Comment définir les paramètres d'exposition du SIC {#how-to-set-the-exposure-parameters-of-cis}

1 .Trouver le nom du nœud du capteur à travers media-ctl -p -d /dev/mediaX, le format du nom du noeud est /dev/v4l-subdevX, la commande de référence est la suivante:

```text
  v4l2-ctl -d /dev/v4l-subdev4 --set-ctrl 'exposure=1216,analogue_gain=10'
```

Peut également être défini séparément:

```text
  v4l2-ctl -d /dev/v4l-subdev4 --set-ctrl exposure=1216
  v4l2-ctl -d /dev/v4l-subdev4 --set-ctrl analogue_gain=10
```

2 .L'exposition maximale est limitée par le capteur vts. La limite maximale peut être vts-4 ou vts-10. Différents capteurs sont limités selon le manuel du capteur. En supposant que le taux d'image actuel soit de 30fps et que le temps d'exposition maximal soit 33.3ms, si vous voulez définir l'exposition de 40ms, vous devez augmenter les vts pour définir l'exposition de 40ms. Il peut être converti proportionnellement, vts_30fps * 30fps = vts_25fps * 25fps, de façon à convertir les vts correspondants 25fps (vts-hauteur) est vblank, définissez le vblank converti au pilote du capteur pour définir une exposition plus grande, la référence de commande est la suivante:

vts est la longueur du cadre, y compris les lignes valides et les lignes de videment

```text
  v4l2-ctl -d /dev/v4l-subdev4 --set-ctrl vertical_blanking=200
```

### Comment prendre en charge les caméras en noir et blanc {#how-to-support-black-and-white-cameras}

Le pilote CIS doit changer le format de sortie du capteur noir et blanc pour l'un des trois formats suivants.

```text
  MEDIA_BUS_FMT_Y8_1X8 (sensor 8bit output)
  MEDIA_BUS_FMT_Y10_1X10 (sensor 10bit output)
  MEDIA_BUS_FMT_Y12_1X12 (sensor 12bit output)
```

Le format ci-dessus est retourné dans les fonctions xxxx_get_fmt et xxxx_enum_mbus_code.

Le pilote RKISP fera des réglages spéciaux pour ces trois formats pour soutenir l'acquisition d'images en noir et blanc.

De plus, si le calque d'application doit obtenir des images au format Y8, SP Path ne peut être utilisé que parce que seul SP Path peut supporter la sortie de format Y8.

### Comment soutenir la synthèse de champ impair et pair {#how-to-support-odd-and-even-field-synthesis}

Le pilote RKISP prend en charge la fonction de synthèse impair et même sur le terrain, les exigences de restriction:

1\. Interface MIPI: Prise en charge du nombre de nombres de trames de sortie (à partir des paquets courts de début et de fin de cadre), le pilote RKISP utilise ceci pour juger de la parité du champ courant;

2\. Interface BT656 : prend en charge la sortie standard SAV/EAV, c'est-à-dire bit6 est l'information de drapeau de champ impair et même, et le pilote RKISP utilise cette option pour déterminer la parité du champ courant;

3\. Le nœud de périphérique vidéo RKISP1_selfpath du pilote RKISP a cette fonction, mais d'autres nœuds de périphérique vidéo n'ont pas cette fonction. Si le calque app appelle par erreur d'autres nœuds de périphérique, le pilote lance le message d'erreur suivant:

```text
"Only selfpath support interlaced"
```

Les informations RKISP_selfpath peuvent être consultées avec media-ctl -p:

```text
  entity 3: rkisp_selfpath (1 pad, 1 link)
       type Node subtype V4L flags 0
        device node name /dev/video1
      pad0: Sink
         <- "rkisp-isp-subdev":2 [ENABLED]
```

##### Le pilote du dispositif est mis en œuvre comme suit: {#the-device-driver-is-implemented-as-follows}

Le format du pilote de périphérique.field doit être configuré sur V4L2_FIELD_INTERLACED, ce qui signifie que le format de sortie du périphérique actuel est un champ impair et même, c'est-à-dire que le format format format.field est retourné dans la fonction xxxx_get_fmt. Peut se référer au pilote driver/media/i2c/tc35874x.c;

### Comment voir les informations de débogage {#how-to-view-debug-information}

1\. Vérifiez les informations du pipeline multimédia, ceci correspond à la configuration de la caméra dts

```text
  media-ctl -p -d /dev/mediaX (X = 0, 1, 2 ..)
```

2\. Visualisez les informations proc, c'est le pré-isp/ispp état unique et l'information d'entrée et de sortie du cadre, vous pouvez cat plusieurs fois

```text
  cat /proc/rkisp*
```

3\. Visualisez les informations de débogage du pilote, définissez le niveau de débogage pour les nœuds isp et ispp, plus la valeur de niveau est grande, plus les informations sont nombreuses.

```text
  echo n> /sys/module/video_rkisp/parameters/debug (n = 0, 1, 2, 3; 0 is off)
  echo n> /sys/module/video_rkispp/parameters/debug
  echo 8 > /proc/sys/kernel/printk
```

4\. Vérifiez les informations du registre et retirez le fichier reg

Pour RV1109/RV1126

```text
      io -4 -l 0x10000 0xffb50000> /tmp/isp.reg
      io -4 -l 0x1000 0xffb60000> /tmp/ispp.reg
```

Pour RK3566/RK3568

```text
      io -4 -l 0x10000 0xfdff0000> /tmp/isp.reg
```

5\. Étapes à suivre pour fournir des renseignements sur le débogage

1\. Lieu de problème 1->2->4->3 2. Reproduire le problème 3->Démarrer->Reproduit->1->2->4

6, description des informations relatives au projet

```text
  [root@RV1126_RV1109:/]# cat /proc/rkisp*
  rkisp-vir0 Version:v01.06.00
  clk_isp    400000000
  aclk_isp   500000000
  hclk_isp   250000000
  Interrupt  Cnt:7521 ErrCnt:0
  Input      rkcif_mipi_lvds Format:SBGGR10_1X10 Size:2688x1520@30fps Offset(0,0)
  Isp Read   mode:frame2 (frame:1522 rate:33ms idle time:10ms) cnt(total:1522
  X1:1503 X2:18 X3:-1)
  Output     rkispp0 Format:FBC420 Size:2688x1520 (frame:1522 rate:32ms)
  DPCC0      ON(0x5)
  DPCC1      ON(0x5)
  DPCC2      ON(0x5)
  BLS        ON(0x1)
  SDG        OFF(0x80446197)
  LSC        ON(0x1)
  AWBGAIN    ON(0x80446197) (gain: 0x01110111, 0x028a0202)
  DEBAYER    ON(0x7000111)
  CCM        ON(0x80000001)
  GAMMA_OUT  ON(0x80000001)
  CPROC      ON(0xf)
  IE         OFF(0x0) (effect: BLACKWHITE)
  WDR        OFF(0x30cf0)
  HDRTMO     ON(0xa4f05a27)
  HDRMGE     ON(0x80000005)
  RAWNR      ON(0x80100001)
  GIC        OFF(0x0)
  DHAZ       ON(0x80101119)
  3DLUT      OFF(0x2)
  GAIN       ON(0x80010111)
  LDCH       OFF(0x0)
  CSM        FULL(0x80446197)
  SIAF       OFF(0x0)
  SIAWB      OFF(0x0)
  YUVAE      ON(0x400100f3)
  SIHST      ON(0x38000107)
  RAWAF      ON(0x7)
  RAWAWB     ON(0x776887)
  RAWAE0     ON(0x40000003)
  RAWAE1     ON(0x400000f5)
  RAWAE2     ON(0x400000f5)
  RAWAE3     ON(0x400000f5)
  RAWHIST0   ON(0x40000501)
  RAWHIST1   ON(0x60000501)
  RAWHIST2   ON(0x60000501)
  RAWHIST3   ON(0x60000501)
  Monitor    OFF Cnt:0
```

clk_isp: fréquence d'horloge isp

Interrupt: Comprend l'interruption mipi, l'interruption de chaque module dans l'isp, les données sont incrémentées, indiquant qu'il y a des données dans l'isp, ErrCnt erreur interrompre les informations statistiques

Entrée : source d'entrée, format d'entrée, résolution et information sur les cultures

Isp read: mode: un ou hdr2/3, frame: numéro de séquence, taux: intervalle d'image, inactif/travail: état de travail isp, temps: temps de travail matériel isp, cnt: nombre de lecture du total, d'une fois, de deux fois, de trois fois

Sortie: Objet de sortie, format de sortie, résolution, frame: numéro de séquence, taux: intervalle d'images

Autre: État de commutation de chaque module d'isp

Surveillance : détection et remise à zéro des anomalies

```text
  [root@RV1126_RV1109:/]# cat /proc/rkisp*
  rkispp-vir0 Version:v01.06.00
  clk_ispp   350000000
  aclk_ispp  500000000
  hclk_ispp  250000000
  Interrupt  Cnt:79532 ErrCnt:0
  Input      rkisp0 Format:FBC420 Size:2688x1520 (frame:26510 rate:32ms
  delay:13ms)
  Output     rkispp_m_bypass Format:NV12 Size:2688x1520 (frame:26509 rate:32ms
  delay:30ms)
  TNR        ON(0xf00000f) (mode: 3to1) (global gain: disable) (frame:26510
  time:8ms idle) CNT:0x0 STATE:0x1e000000
  NR         ON(0x57) (external gain: enable) (frame:26510 time:6ms working)
  0x5f0:0x19 0x5f4:0x780f
  SHARP      ON(0x19) (YNR input filter: ON) (local ratio: OFF) 0x630:0x19
  FEC        OFF(0x2) (frame:0 time:0ms idle) 0xc90:0x0
  ORB        OFF(0x0)
  Monitor    ON Cnt:0
```

clk_ispp: fréquence d'horloge ispp

Interruption : interruption du traitement dans ispp, augmentation des données indique qu'il y a des données entrantes dans ispp, ErrCnt statistiques d'interruption d'erreur

Entrée : Source d'entrée, format d'entrée, résolution, frame : numéro de séquence, taux : intervalle d'image, délai : temps d'exécution - temps d'exécution mipi

Sortie: Objet de sortie, format de sortie, résolution, frame: numéro de séquence, taux: intervalle d'image, délai: temps d'image de sortie - temps d'image de mipi, se rapportent également au tampon d'image de sortie

Autre: Etat de commutation de chaque module d'ispp, frame: numéro de séquence, heure: temps de travail matériel du module, inactif/travail: état de travail du module

Surveillance : détection et remise à zéro des anomalies

```text
  [root@RV1126_RV1109:/]# cat /proc/rkcif_mipi_lvds
  Driver Version:v00.01.0a
  Work Mode:ping pong
  Monitor Mode:idle
  aclk_cif:500000000
  hclk_cif:250000000
  dclk_cif:297000000
  Input Info:
          src subdev:m01_f_os04a10 1-0036-1
          interface:mipi csi2
          lanes:4
          vc channel: 0 1
          hdr mode: hdr_x2
          format:SBGGR10_1X10/2688x1520@30
          crop.bounds:(0, 0)/2688x1520
  Output Info:
          format:BG10/2688x1520(0,0)
          compact:enable
          frame amount:264
          early:10 ms
          single readout:30 ms
          total readout:30 ms
          rate:33 ms
          fps:30
          irq statistics:
                          total:515
                          csi over flow:0
                          csi bandwidth lack:0
                          all err count:0
                          frame dma end:515
```

Mode de travail: Après rv1109, ping pong est utilisé par défaut, et ping pong mode est recommandé.

Mode moniteur : mode moniteur. Après l'activation du mode moniteur, si Mipi détecte une anomalie, réinitialisez le vicap.

Info-entrées: Résumé des données d'entrées

src subdev: Dispositif d'entrée, désigne généralement le capteur, y compris l'orientation de la caméra, le numéro d'index, le nom du périphérique, bus i2c, adresse d'esclave 7bit et autres informations

interface: Interface physique de données, mipi, lvds, dvp, etc.

canal vc : Le canal vc utilisé se réfère au canal virtuel de transmission multicanaux sur le protocole mipi.

mode hdr: Le mode de fonctionnement du capteur est divisé en normal, hdr_x2, hdr_x3.

format: type de données d'entrée

crop.bounds:Les paramètres de rognement peuvent être configurés dans le pilote du capteur .get_selection, de manière à riduler correctement les données de la source d'entrée.

Informations sur les produits: résumé des informations sur les produits

format: Type de données de sortie

compact : La sortie compacte par défaut, veuillez consulter les chapitres suivants pour les définitions connexes : Comment saisir la sortie de données RAW et YUV par CIS

Montant de la base de données:

tôt: dans le mode réveil, après le wait_line les données de ligne sont collectées, le tampon est envoyé à l'isp pour traitement à l'avance. Le mode par défaut est d'envoyer l'isp pour traitement après la collecte complète du cadre. Le temps de l'installation est déjà très tôt le temps optimal pour que l'on envoie l'isp au tampon avant que le cadre complet ne soit recueilli. Les instructions de configuration du mode de réveil sont dans: RV1109/RV1126 Guide d'optimisation des délais

lecture unique: en mode hdr, le temps de transmission d'un seul cadre est le temps de transmission d'un cadre long.

lecture totale: en mode hdr, la différence de temps entre le début de la transmission à long cadre et la fin de la transmission à court cadre est la durée de transmission originale d'un cadre composite.

taux: temps d'intervalle de la trame

fps: Taux de trame

Statistiques de l'Irlande: information interrompue

total: Le nombre total d'interruptions, y compris la fin de cadre et l'erreur

csi sur le débit: Nombre d'interruptions pour le débordement

manque de bande passante csi: Nombre d'interruptions de bande passante manquante

frame dma end: Le nombre d'interruptions de fin de cadre, ce nombre d'interruptions est égal au nombre de trames sorties par le capteur à partir du début du flux.

## Appendice A Liste des commandes du pilote V4L2 du SIC {#appendix-a-cis-driver-v4l2-controls-list}

<!-- Source: English PDF p129, table unit 1327 -->

| CID | descriptif |
| --- | --- |
| V4L2_CID_VBLANK | Blanchiment vertical. La période de repos après chaque image pendant laquelle aucune donnée d'image n'est produite. L'unité de brouillage vertical est une ligne. Chaque ligne a une longueur de largeur d'image plus un blancage horizontal au taux de pixel défini par le contrôle V4L2_CID_PIXEL_RATE dans le même sous-appareil. |
| V4L2_CID_HBLANK | Blanchiment horizontal. La période de repos après chaque ligne de données d'image pendant laquelle aucune donnée d'image n'est produite. L'unité de brouillage horizontal est pixels. |
| V4L2_CID_EXPOSURE | Détermine le temps d'exposition du capteur de la caméra. Le temps d'exposition est limité par l'intervalle de trame. |
| V4L2_CID_ANALOGUE_GAIN | Le gain analogique est un gain qui affecte tous les composants de couleur de la matrice pixel. L'opération gain est effectuée dans le domaine analogique avant conversion A/D. |
| V4L2_CID_PIXEL_RATE | Taux de pixel dans les tampons source du sous-dev. Ce contrôle est en lecture seule et son unité est pixels / seconde. Ex bus mipi: pixel_rate = link_freq * 2 * nr_of_lanes / bits_per_sample |
| V4L2_CID_LINK_FREQ | Fréquence des bus de données. Avec le code pixel du bus média, type de bus (cycles d'horloge par échantillon), la fréquence de bus de données définit la vitesse de pixel (V4L2_CID_PIXEL_RATE) dans le tableau pixel (ou peut-être ailleurs, si l'appareil n'est pas un capteur d'image). Le taux de trame peut être calculé à partir de l'horloge pixel, de la largeur et de la hauteur de l'image et du blancage horizontal et vertical. Bien que le contrôle de la vitesse des pixels puisse être défini ailleurs que dans le sous-dev contenant le tableau des pixels, la vitesse de l'image ne peut pas être obtenue à partir de ces informations. Ceci est dû au fait que seulement sur le tableau pixel, on peut supposer que l'information de suppression verticale et horizontale est exacte : aucun autre effacement n'est autorisé dans le tableau pixel. La sélection du taux de trame est effectuée en sélectionnant le blancage horizontal et vertical souhaité. L'unité de ce contrôle est Hz. |

## Annexe B Tableau MEDIA_BUS_FMT {#appendix-b-media_bus_fmt-table}

<!-- Source: English PDF p130, table unit 1329 -->

| Type de capteur CIS | Format de sortie du capteur |
| --- | --- |
| La MAU de Bayer | MEDIA_BUS_FMT_SBGGR10_1X10 MEDIA_BUS_FMT_SRGGB10_1X10 MEDIA_BUS_FMT_SGBRG10_1X10 MEDIA_BUS_FMT_SGRBG10_1X10 MEDIA_BUS_FMT_SRGGB12_1X12 MEDIA_BUS_FMT_SBGGR12_1X12 MEDIA_BUS_FMT_SGBRG12_1X12 MEDIA_BUS_FMT_SGRBG12_1X12 MEDIA_BUS_FMT_SRGGB8_1X8 MEDIA_BUS_FMT_SBGGR8_1X8 MEDIA_BUS_FMT_SGBRG8_1X8 MEDIA_BUS_FMT_SGRBG8_1X8 |
| YUV | MEDIA_BUS_FMT_YUYV8_2X8 MEDIA_BUS_FMT_YVYU8_2X8 MEDIA_BUS_FMT_UYVY8_2X8 MEDIA_BUS_FMT_VYUY8_2X8 MEDIA_BUS_FMT_YUYV10_2X10 MEDIA_BUS_FMT_YVYU10_2X10 MEDIA_BUS_FMT_UYVY10_2X10 MEDIA_BUS_FMT_VYUY10_2X10 MEDIA_BUS_FMT_YUYV12_2X12 MEDIA_BUS_FMT_YVYU12_2X12 MEDIA_BUS_FMT_UYVY12_2X12 MEDIA_BUS_FMT_VYUY12_2X12 |
| Seul Y (noir et blanc) est un capteur brut de poids corporel | MEDIA_BUS_FMT_Y8_1X8 MEDIA_BUS_FMT_Y10_1X10 MEDIA_BUS_FMT_Y12_1X12 |

## Annexe C Liste de références du SIC {#appendix-c-cis-reference-driver-list}

<!-- Source: English PDF p131, table unit 1331 -->

| Interface de données du SIC | Type de données de sortie du SIC | Cadre/champ | Moteur de référence |
| --- | --- | --- | --- |
| MIPI | La MAU de Bayer | cadre | 0.3M ov7750.c gc0403.c 1.2M ov9750.c jx-h65.c 2M ov2685.c ov2680.c ov2735.c gc2385.c gc2355.c gc2053.c sc2239.c sc210iot.c 4M gc4c33.c 5M ov5695.c ov5648.c ov5670.c gc5024.c gc5025.c gc5035.c 8M ov8858.c imx378.c imx317.c imx219.c gc8034.c 13M ov13850.c imx258.c |
| MIPI | Bayer brut | cadre | 2M imx307.c imx327.c gc2093.c ov02k10 ov2718.c sc200ai.c sc2310.c jx-f37.c 4M ov4689.c os04a10.c imx347.c sc4238.c 5M imx335.c 8M imx334.c imx415.c |
| MIPI | YUV | cadre | 2M gc2145.c |
| MIPI | RAW BW | cadre | 0.3M ov7251.c 1M ov9281.c 1.3M sc132gs.c |
| MIPI | YUV | champ | tc35874x.c |
| ITU.BT601 | La MAU de Bayer |  | 2M imx323.c ar0230.c |
| ITU.BT601 | YUV |  | 0.3M gc0329.c gc0312.c gc032a.c 2M gc2145.c gc2155.c gc2035.c bf3925.c |
| ITU.BT601 | RAW BW |  |  |
| ITU.BT656 | La MAU de Bayer |  | 2M imx323(Peut être pris en charge) |

## Annexe D Liste des pilotes de référence VCM {#appendix-d-vcm-driver-ic-reference-driver-list}

##### Moteur de référence {#reference-drive}

vm149c.c

dw9714.c

fp5510.c

## Annexe E Liste des pilotes de référence du témoin de lumière éclair {#appendix-e-flash-light-driver-ic-reference-driver-list}

##### Moteur de référence {#reference-drive-1}

sgm3784.c

leds-rgb13h.c (contrôle GPIO)

{% endraw %}
