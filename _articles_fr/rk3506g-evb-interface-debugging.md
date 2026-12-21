---
title: 'Débogage RK3506G EVB1 : affichage, limites d''intégration CAN et CM1/Forge1'
description: Revue RK3506G EVB1 boot, serial debug, options de stockage, I2C, RS485 et JTAG partage, en gardant les différences de produit RK3506J explicites.
excerpt: Revue RK3506G EVB1 boot, serial debug, options de stockage, I2C, RS485 et JTAG partage, en gardant les différences de produit RK3506J explicites.
translation_key: rk3506g-evb-interface-debugging
slug: rk3506g-evb-interface-debugging
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK3506G
- conception matérielle
- ArmSoM
image: /assets/hardware-reference-20261110/rk3506g-evb-p12.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Ce guide axé sur les tâches explique la source avec les spécifications clés, les limitations et les chiffres originaux. Il ne s'agit pas d'une traduction page par page ou d'un manuel complet de pin/registrer. Les exemples de fournisseurs ne sont pas des mesures ArmSoM. Vérifiez la révision de la carte, schématique, SDK/BSP, noyau et les pilotes avant de les appliquer; aucune nouvelle validation matérielle n'a été effectuée pour cet article.

**Source principale:** `Rockchip_RK3506G_EVB1_User_Guide_V1.0_20240719_CN.pdf` · PDF 40 pages.

## Séparer la référence G des produits J {#separate-the-g-reference-from-j-products}

Le manuel cible `RK_EVB1_RK3506G_V10_20240511Pana.brd`. Sa table donne 128MB DDR3L et en option eMMC; le kit dispose d'une alimentation 12V/3A et d'un panneau MIPI 1280×720. CM1 et Forge1 sont des produits RK3506J documentés. Ne pas transférer directement la mémoire, la température, l'alimentation ou les broches de la G EVB.



[![RK3506G EVB1 schéma du système](/assets/hardware-reference-20261110/rk3506g-evb-p12.webp)](/assets/hardware-reference-20261110/rk3506g-evb-p12.webp)

*RK3506G EVB1 schéma système — figure originale chinoise; aucune figure anglaise correspondante n'a été trouvée dans ce lot. `Rockchip_RK3506G_EVB1_User_Guide_V1.0_20240719_CN.pdf`, PDF p. 12.*



## Les pistes de développement sur le tableau de référence {#development-paths-on-the-reference-board}

| Chemin | Mise en œuvre des sources | Vérifier avant de se connecter |
| --- | --- | --- |
| HMI | Extension de 2 voies MIPI DSI et RGB | Calage du panneau, rétroéclairage, toucher et câble |
| Réseau d'équipements | 1 Fast Ethernet RJ45; deuxième FEPHY via 60pin | Extension PHY, puissance, multiplexage et pilote |
| Extension du contrôle | Part RGB/FLEXBUS/DSMC 60pin | Configuration de la résine et pinmux pour la fonction sélectionnée |
| Communication sur le terrain | CAN et RS485 | Émetteur-récepteur, terminaison, câblage et référence au sol |
| Audio | 1 haut-parleur, 2 MIC analogiques et codec embarqué | Routes, horloges et mélangeurs réels |
| USB | OTG0 Type-C pour téléchargement; OTG1 Type-A | Rôle, alimentation et pilote, non forme de connecteur |



[![Mise en page de l'interface RK3506G EVB1](/assets/localized/figures/en/403248eb99b7bf940fbb.webp)](/assets/localized/figures/en/403248eb99b7bf940fbb.webp)

*RK3506G EVB1 interface layout — chiffre chinois original; aucun chiffre anglais correspondant n'a été trouvé dans ce lot. `Rockchip_RK3506G_EVB1_User_Guide_V1.0_20240719_CN.pdf`, PDF p. 14.*



## Établir d'abord le téléchargement et l'accès en série {#establish-download-and-serial-access-first}

La source utilise l'outil de téléchargement v3.28 ou ultérieur. Entrez le mode approprié avec MaskROM ou V+(RECOVERY), validez la détection et sélectionnez les fichiers correspondants Loader, Paramètre, Uboot et autres. Loader utilise un faible `SARADC_IN1`. Suivez les instructions de l'approvisionnement/bouton de la carte et sauvegardez-la avant d'écrire.

Debug Type-C est USB-UART à `1500000` (1,5M) baud, distinct du téléchargement OTG0. Gardez les journaux de l'alimentation à l'espace utilisateur. Vérifiez l'alimentation, les câbles et les ports avant d'étudier les défauts du noyau. Une image compatible avec la BAD peut également utiliser :

```sh
adb devices
adb shell
```

## En option, eMMC est un choix de population {#optional-emmc-is-a-population-choice}

La page 27 ne donne ce tableau de modification que pour le tableau de référence nommé :

| Montant net | Direction du saut à la source |
| --- | --- |
| eMMC_CLKOUT | `R1614→R1644` |
| eMMC_CMD | `R1615→R1639` |
| eMMC_D0 | `R1616→R1640` |
| eMMC_D1 | `R1617→R1641` |
| eMMC_D2 | `R1645→R1642` |
| eMMC_D3 | `R1146→R1143` |

La numérotation de la dernière rangée diffère des lignes précédentes; elle est conservée, et non pas changée silencieusement en R16xx. Vérifier le schéma, la BOM, la procédure de montage et la configuration du chargeur/partition avant modification. Ce n'est pas une instruction pour modifier CM1 ou Forge1 à ces positions.

## I2C, résiliation et JTAG ont des conditions {#i2c-termination-and-jtag-have-conditions}

I2C0 héberge HYM8563TS à `0x51` et ES8388 à `0x11`, tous deux 3.3V. Touch utilise I2C2 à `0x28/0x29`, 3.3V. La section audio de cette EVB ne peut donc pas servir automatiquement de documentation de câblage RK730.

RS485 fournit un commutateur de terminaison 120. Activez-le selon la topologie complète du bus, pas inconditionnellement à chaque nœud. Vérifiez le câblage CAN/RS485 et les alimentations contre le circuit avec la puissance enlevée.

JTAG_M0 partage les ressources Wi-Fi SDIO; le manuel nécessite la configuration correspondante du commutateur. Les deux en-têtes JTAG échangent des positions TMS/TCK : M0 est GND, TMS, TCK, VCC; M1 est GND, TCK, TMS, VCC. La forme identique de l'en-tête est insuffisante pour la connexion.

## Questions de source et migration vers les produits {#source-issues-and-migration-to-products}

La table Wi-Fi imprime `1T21` alors que la vue d'ensemble indique 1T1R. La dernière page conserve un en-tête RK3576 et marque une figure UART JTAG. Ces incohérences sont enregistrées, et non des capacités matérielles supplémentaires.

Forge1 peut être évalué pour HMI, passerelles et interfaces; CM1 pour une carte porteuse personnalisé. Reconstruisez la liste de contrôle pour les versions de mémoire, de support de démarrage, d'alimentation, d'affichage, de bus et de logiciel. Effectuer des tests d'interface individuelle et de récupération avant de combiner l'interface utilisateur, le réseautage, le stockage et la charge sur le terrain, puis évaluer la température et la stabilité à long terme.


## Produits et ressources de développement {#products-and-development-resources}

- **CM1** — [Produit](https://www.armsom.org/cm1) · [Documentation](https://docs.armsom.org/armsom-cm1)
- **Forge1** — [Produit](https://www.armsom.org/forge1) · [Documentation](https://docs.armsom.org/armsom-forge1)


## Pour en savoir plus {#further-reading}

- [Planification de l'application Forge1](/fr/articles/forge1-industrial-hmi-gateway/)
- [Codec audio RK730](/fr/articles/rk730-audio-codec-design/)
