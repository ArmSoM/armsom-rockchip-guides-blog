---
title: 'RK3588 NVR design de référence: 10 ports SATA, affichages et capture vidéo'
description: Comprendre la carte RK3588 NVR V1.0, l'extension SATA, les ponts d'affichage, la récupération et les limites d'interface pour les projets vidéo AIM7, Sige7 et LM7.
excerpt: Comprendre la carte RK3588 NVR V1.0, l'extension SATA, les ponts d'affichage, la récupération et les limites d'interface pour les projets vidéo AIM7, Sige7 et LM7.
translation_key: rk3588-nvr-reference-design
slug: rk3588-nvr-reference-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- conception matérielle
- ArmSoM
image: /assets/hardware-reference-20261110/rk3588-nvr-p12.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Ce guide axé sur les tâches explique la source avec les spécifications clés, les limitations et les chiffres originaux. Il ne s'agit pas d'une traduction page par page ou d'un manuel complet de pin/registrer. Les exemples de fournisseurs ne sont pas des mesures ArmSoM. Vérifiez la révision de la carte, schématique, SDK/BSP, noyau et les pilotes avant de les appliquer; aucune nouvelle validation matérielle n'a été effectuée pour cet article.

**Source principale:** `Rockchip_RK3588_NVR_User_Guide_V1.0_CN_20220421.pdf` · PDF 49 pages.

## Une carte de référence du fournisseur, pas une configuration de produit ArmSoM {#a-vendor-reference-board-not-an-armsom-product-configuration}

La source cible `RK_NVR_DEMO1_RK3588_LP4XD200P232SD8_V21_20211228.DSN`, avec RK3588, un RK806-1, 4GB LPDDR4x et 32GB eMMC. Son adaptateur par défaut est 12V/3A. Ces valeurs appartiennent à cette conception de référence, pas automatiquement à la mémoire, à la tension d'entrée ou au nombre de ports AIM7, Sige7 ou LM7.



[![Schéma du système NVR RK3588](/assets/hardware-reference-20261110/rk3588-nvr-p12.webp)](/assets/hardware-reference-20261110/rk3588-nvr-p12.webp)

*RK3588 NVR schéma système — chiffre original chinois; aucune figure anglaise correspondante n'a été trouvée dans ce lot. `Rockchip_RK3588_NVR_User_Guide_V1.0_CN_20220421.pdf`, PDF p. 12.*



## Carte du chemin derrière chaque connecteur {#map-the-path-behind-each-connector}

| Fonction | Mise en œuvre des sources | Contrôle de planification des produits |
| --- | --- | --- |
| SATA | 2 périphériques JMB575 s'étendent à 10 disques | Bande passante, pilotes, puissance du disque et écritures simultanées en amont |
| PCIe | PCIe3.0 x4; horloge de référence PI6C557-05BLE | Mode de périphérique, horloge, réinitialisation, carte et débit soutenu |
| Réseautage | 2 ports Gigabit RJ45 avec RTL8211F-CG | Attribution, perte et congestion de la captation/gestion |
| Appareil photo | 2×4-lane ou 4×2-lane MIPI DPHY RX à travers un connecteur 80pin | Connecteur, voies, moteurs et capteurs |
| Déboguer/télécharger | MINI Débogue USB; téléchargement de micrologiciel type C | Identifier les différents ports avant de se connecter |

Dix ports SATA sont créés par extension. Ce ne sont pas dix contrôleurs indépendants RK3588 SATA et n'établissent pas simultanément le débit de pointe pour dix disques. Le courant de démarrage et le refroidissement du disque ne peuvent pas être simplement pris en compte par l'adaptateur par défaut.



[![Tableau de référence NVR RK3588](/assets/localized/figures/en/814b19053a185327150b.webp)](/assets/localized/figures/en/814b19053a185327150b.webp)

*RK3588 NVR reference-board layout — Figure originale chinoise; aucun chiffre correspondant en anglais n'a été trouvé dans ce lot. `Rockchip_RK3588_NVR_User_Guide_V1.0_CN_20220421.pdf`, PDF p. 14.*



## Séparer le HDMI natif de la sortie pontée {#separate-native-hdmi-from-bridged-output}

Les pages 45 à 47 décrivent MIPI par IT6161 à HDMI1.4b, DP par IT6563FN à HDMI2.0 et deux sorties HDMI2.1. Aperçu de la p. 12 indique trois sorties HDMI, tandis que p. 13 énumère un HDMI1.4, un HDMI2.0 et deux HDMI2.1. L'écart demeure enregistré. Cet article suit des voies individuelles sans prétendre que quatre sorties fonctionnent simultanément dans des modes arbitraires.

Pour un terminal mural ou multi-affichage, list resolution, rafraîchissement, format couleur et source pour chaque sortie. Vérifiez le contrôleur d'affichage, le pont, le connecteur et le BSP ensemble. La capacité d'interface maximale n'est pas une matrice de concordance complète.

## Budget du pipeline de la caméra à l'enregistrement {#budget-the-pipeline-from-camera-to-recording}

Divisez le système en capture, décodage/traitement d'image, inférence optionnelle, encode, écriture de disque et affichage local. Enregistrer le nombre de flux, débit, tampon, latence et récupération à chaque étape. Les caméras réseau et la capture MIPI brute utilisent différentes bandes passantes et chemins logiciels.

Les tests de stockage doivent couvrir l'enregistrement circulaire, les disques complets, les disques retirés/échecs, la perte soudaine de puissance et la récupération d'index. En cas d'E/S simultanée, conserver le débit total et le flux le plus lent, et non pas seulement un simple point de repère. La politique RAID/filesystem est un choix ultérieur de conception système, pas de fonctionnalité déjà fournie par ce manuel EVB.

## Préserver la configuration avant la récupération ou le programmation {#preserve-configuration-before-recovery-or-flashing}

L'exemple de pilote Windows est `DriverAssitant_v5.1.1`. Pour le mode Loader, la source se connecte à Type-C sur le PC, détient RECOUVERY pendant la mise en marche/reset et le libère après détection de Loader. MASKROM utilise son bouton correspondant et la détection d'outils confirmée. Loader, Parameter, Uboot et d'autres fichiers doivent former un ensemble de correspondance pour le tableau et le stockage; sauvegardez les données d'abord.

Il s'agit de procédures de tableau de référence. Ne transférez pas ses broches ADC, la méthode d'étape 12V ou de raccourci sur les cartes ArmSoM. Un plan de récupération de production nécessite un port de téléchargement accessible, des journaux série et des enregistrements de version.

## Vérifier I2C et tension avant l'expansion {#check-i2c-and-voltage-before-expansion}

La page 23 énumère ES8311 sur I2C3 à `0x18`, 1.8V; FUSB302BMPX sur I2C6 à `0x22`, 3.3V; et HYM8563TS sur I2C6 à `0x51`, 3.3V. IT6161 apparaît sous le nom de `0x98`; ce guide ne suppose pas qu'il s'agit d'une adresse Linux 7 bits. Vérifier la convention, le multiplexage, les domaines de tension et les pull-ups avant de connecter une extension.

La page finale conserve le libellé -RK3588S EVB-- à partir d'un modèle. Il ne modifie pas l'identité RK3588 de ce modèle NVR.

## Réduire la portée du développement avec ArmSoM {#reduce-development-scope-with-armsom}

Sige7 fournit un point de départ complet de l'application; AIM7 et LM7 supportent l'évaluation de différentes approches module/carte porteuse. Confirmer les interfaces et les logiciels réels avant de choisir l'extension de stockage, les entrées vidéo et le refroidissement. Ce guide ne revendique pas dix connecteurs SATA ou un logiciel NVR par défaut sur ces produits.


## Produits et ressources de développement {#products-and-development-resources}

- **AIM7** — [Produit](https://www.armsom.org/aim7) · [Documentation](https://docs.armsom.org/armsom-aim7)
- **Sige7** — [Produit](https://www.armsom.org/sige7) · [Documentation](https://docs.armsom.org/armsom-sige7)
- **LM7** — [Produit](https://www.armsom.org/lm7) · [Documentation](https://docs.armsom.org/armsom-lm7)


## Pour en savoir plus {#further-reading}

- [Validation matérielle RK3588](/fr/articles/rk3588-hardware-test-report/)
