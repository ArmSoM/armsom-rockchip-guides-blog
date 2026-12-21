---
title: 'Débogage RK3576 EVB1 : récupération, interfaces partagées et contrôles CM5/Sige5'
description: Utilisez le manuel EVB1 pour comprendre le premier démarrage, le débogage en série, le téléchargement USB3, le partage PCIe/USB, la tension I2C et l'extension de la caméra.
excerpt: Utilisez le manuel EVB1 pour comprendre le premier démarrage, le débogage en série, le téléchargement USB3, le partage PCIe/USB, la tension I2C et l'extension de la caméra.
translation_key: rk3576-evb-interface-debugging
slug: rk3576-evb-interface-debugging
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- conception matérielle
- ArmSoM
image: /assets/hardware-reference-20261110/rk3576-evb-p12.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Ce guide axé sur les tâches explique la source avec les spécifications clés, les limitations et les chiffres originaux. Il ne s'agit pas d'une traduction page par page ou d'un manuel complet de pin/registrer. Les exemples de fournisseurs ne sont pas des mesures ArmSoM. Vérifiez la révision de la carte, schématique, SDK/BSP, noyau et les pilotes avant de les appliquer; aucune nouvelle validation matérielle n'a été effectuée pour cet article.

**Source principale:** `Rockchip_RK3576_EVB1_User_Guide_V1.0_CN.pdf` · PDF 53 pages.

## Identifier la révision de référence {#identify-the-reference-revision}

Le manuel cible `RK_EVB1_RK3576_LP4XD200P132SD6_V10_20231211YWQ_final`. Son tableau énumère 8GB LPDDR4x, 128GB UFS et eMMC N/A, avec un kit d'alimentation 12V/3A. Il s'agit de la configuration EVB1, pas de la configuration CM5 ou Sige5. Les deux produits ArmSoM utilisent RK3576, mais la migration nécessite leurs propres schémas et BSP.



[![RK3576 EVB1 schéma du système](/assets/hardware-reference-20261110/rk3576-evb-p12.webp)](/assets/hardware-reference-20261110/rk3576-evb-p12.webp)

*RK3576 EVB1 schéma système — figure originale chinoise; aucune figure anglaise correspondante n'a été trouvée dans ce lot. `Rockchip_RK3576_EVB1_User_Guide_V1.0_CN.pdf`, PDF p. 12.*



## Identifier les ports avant d'appliquer la puissance {#identify-ports-before-applying-power}

Le Type-C principal gère le téléchargement et le mode Alt DP; un autre Type-C est USB-UART Debug. Connectez le débogueur au PC, identifiez son port COM et utilisez le taux de baud de la source `1500000` (1,5M). Assurez-vous que le chemin série le supporte et capturez les journaux de réinitialiser.



[![Mise en page de l'interface RK3576 EVB1](/assets/localized/figures/en/1002bd9a0aab9fc17048.webp)](/assets/localized/figures/en/1002bd9a0aab9fc17048.webp)

*RK3576 EVB1 interface layout — chiffre chinois original; aucun chiffre anglais correspondant n'a été trouvé dans ce lot. `Rockchip_RK3576_EVB1_User_Guide_V1.0_CN.pdf`, PDF p. 14.*



## Chargeur, MASKROM et USB3 télécharger {#loader-maskrom-and-usb3-download}

1. Correspondez image, Loader, Paramètre et Uboot à la révision de stockage et de carte; sauvegardez les données.
2. Pour le tableau de référence MASKROM, connectez-vous au téléchargement Type-C, maintenez MASKROM, appliquez la puissance et activez l'interrupteur; relâchez après détection.
3. Pour le chargeur, maintenez Volume+(RECOVERY) pendant la mise en marche/réinitialisation et relâchez après détection. La source associe cette dernière à la faible valeur de `SARADC_IN1`.
4. La source nécessite l'outil v3.28 ou plus tard. Sa configuration USB3 en `config.ini` est inférieure; la prise en charge du périphérique détermine quand même si USB3 est sélectionné.

```ini
USB3_TRANSFER=TRUE
```

C'est un exemple source, pas un paramètre pour chaque version de logiciel. Consultez la documentation CM5/Sige5 pour les boutons, les fournitures et les ports de téléchargement plutôt que de copier la procédure 12V de l'EVB.

## Trois erreurs d'interface communes {#three-common-interface-mistakes}

**La forme du slot n'est pas la largeur du lien.** La source décrit un connecteur PCIex4, mais elle énumère 1 voie active et une relation alternative avec USB3.0 Host. Vérifiez l'alimentation, les voies, PHY et BSP avant de choisir une carte d'extension; ne pas déduire le débit x4 du connecteur.

**Un connecteur de caméra n'est pas un plug-and-play universel.** Le guide fournit des chemins DCPHY/DPHY, un connecteur 80pin et un exemple IMX415. La vue d'ensemble donne DCPHY en tant que trio 1×3 CPHY, avec des formulations différentes plus tard. Confirmer le mode en utilisant les informations de puces réelles et formelles plutôt que d'ajouter des comptes d'interface. Puissance, remise à zéro, horloge, I2C et le pilote doivent être d'accord.

**Le sillage USB dépend de la puissance matérielle.** Page 30 liste les changements de résistance en gardant l'hôte 5V, USB PHY et oscillateur fourni. Une propriété logicielle à elle seule ne garantit pas le réveil. Chaque référence de résistance appartient uniquement à la révision EVB nommée.



[![Arbre de puissance RK3576 EVB1](/assets/hardware-reference-20261110/rk3576-evb-p23.webp)](/assets/hardware-reference-20261110/rk3576-evb-p23.webp)

*RK3576 EVB1 arbre de puissance — figure originale chinoise; aucune figure anglaise correspondante n'a été trouvée dans ce lot. `Rockchip_RK3576_EVB1_User_Guide_V1.0_CN.pdf`, PDF p. 23.*



## Adresses et tensions I2C sélectionnées {#selected-i2c-addresses-and-voltages}

| Autocars EVB | Appareil | Adresse de source | Tension |
| --- | --- | --- | --- |
| I2C1_M0 | RK806S-5 | `0x23` | 1.8V |
| I2C2_M0 | HYM8563TS / HUSB311 | `0x51` / `0x4E` | 3.3V |
| I2C3_M0 | ES8388 / ES7202 | `0x11` / `0x30` | 1.8V |
| I2C4_M3 | CAM0 | `0x1A` | 1.8V |

Ces entrées sont sélectionnées dans p. 23. Les autres entrées de caméra, de touche et de MicArray incluent `TBD`; ne pas inventer d'adresses. Vérifiez les conflits, les alimentations de traction et la marche arrière pendant le sommeil avant d'ajouter des appareils.

## Liste de contrôle sur le débogage et la migration {#debugging-and-migration-checklist}

Le manuel désactive l'utilisation de JTAG avec une carte SD insérée, et marque également CAN comme partage avec la carte SD. La section ventilateur liste 12V/5V support, par défaut 12V, mais dit que EVB1 ne supporte pas encore le contrôle de vitesse du capteur. Un connecteur ne prouve pas le contrôle du ventilateur en boucle fermée.

Pour une image qui permet ADB, les vérifications de connexion de la source sont :

```sh
adb devices
adb shell
```

Valider l'approvisionnement, le téléchargement, la sortie série, le stockage, l'affichage, le réseautage et la caméra en séquence, puis la concordance et suspendre/résumer. Les porteurs CM5 et Sige5 utilisent leurs propres broches, stockage, micrologiciel et exigences de puissance. L'EVB fournit une méthode de dépannage.


## Produits et ressources de développement {#products-and-development-resources}

- **CM5** — [Produit](https://www.armsom.org/cm5) · [Documentation](https://docs.armsom.org/armsom-cm5)
- **Sige5** — [Produit](https://www.armsom.org/sige5) · [Documentation](https://docs.armsom.org/armsom-sige5)
