---
title: 'Débogage et interfaces de l''EVB RK3568 : de la récupération à l''évaluation Sige3'
description: Revue RK3568 EVB puissance, Chargeur/Maskrom, 1.5M de débogage série, commutateurs audio, SATA et partage d'affichage avant d'appliquer la méthode à Sige3.
excerpt: Revue RK3568 EVB puissance, Chargeur/Maskrom, 1.5M de débogage série, commutateurs audio, SATA et partage d'affichage avant d'appliquer la méthode à Sige3.
translation_key: rk3568-evb-interface-debugging
slug: rk3568-evb-interface-debugging
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige3
tags:
- RK3568
- conception matérielle
- ArmSoM
image: /assets/hardware-reference-20261110/rk3568-evb-p11.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Ce guide axé sur les tâches explique la source avec les spécifications clés, les limitations et les chiffres originaux. Il ne s'agit pas d'une traduction page par page ou d'un manuel complet de pin/registrer. Les exemples de fournisseurs ne sont pas des mesures ArmSoM. Vérifiez la révision de la carte, schématique, SDK/BSP, noyau et les pilotes avant de les appliquer; aucune nouvelle validation matérielle n'a été effectuée pour cet article.

**Source principale:** `Rockchip_RK3568_EVB_User_Guide_V1.0_CN.pdf` · PDF 43 pages.

## Séparer la configuration de référence de Sige3 {#separate-the-reference-configuration-from-sige3}

Le manuel cible `RK_EVB1_RK3568_DDR4P216SD6_V10_20200908`: RK809-5 gestion de l'alimentation, 2GB DDR4, 32GB eMMC et un adaptateur kit 12V/2A. Sige3 est documenté sous la forme de RK3568B2. Confirmez sa mémoire, son entrée d'alimentation, ses connecteurs et son micrologiciel à partir de sa propre documentation produit.



[![Connexions du système EVB RK3568](/assets/hardware-reference-20261110/rk3568-evb-p11.webp)](/assets/hardware-reference-20261110/rk3568-evb-p11.webp)

*RK3568 Connexions système EVB — Chiffre original chinois; aucun chiffre correspondant en anglais n'a été trouvé dans ce lot. `Rockchip_RK3568_EVB_User_Guide_V1.0_CN.pdf`, PDF p. 11.*



## Comptes rendus de la première session de débogage {#records-for-the-first-debug-session}

Révision et connexions du tableau de photographie; outil d'enregistrement, d'image et de téléchargement. Connectez USB Debug au PC et identifiez COM. La source utilise UART2 par FT232RL à `1500000` (1,5M), avec RTS/CTS non coché. Pour la sortie garbled, vérifier le taux, le port, le câblage et la tension avant de conclure que le démarrage a échoué.



[![Mise en page de l'interface avant de RK3568 EVB](/assets/hardware-reference-20261110/rk3568-evb-p13.webp)](/assets/hardware-reference-20261110/rk3568-evb-p13.webp)

*RK3568 EVB avant la disposition de l'interface — Figure originale chinoise; aucune figure anglaise correspondante n'a été trouvée dans ce lot. `Rockchip_RK3568_EVB_User_Guide_V1.0_CN.pdf`, PDF p. 13.*



## Chargeur versus Maskrom {#loader-versus-maskrom}

La procédure Loader relie USB3.0 OTG, détient RECOVER pendant la mise en marche/restauration et les sorties après détection. La source décrit la faible valeur de `SARADC_VIN0` comme étant la condition d'entrée. Le bouton de référence MASKROM provoque une défaillance du démarrage de eMMC; le manuel décrit un état de sol de `eMMC_D0`, mais utilise la procédure documentée de bouton pour la révision réelle plutôt que de raccourcir les cartes arbitraires.

Après détection, sélectionnez la fonction Loader, Paramètre, Uboot et d'autres images correspondantes, en arrière avant d'écrire. L'exemple du pilote est sous `SDK\RKTools\windows\Release_DriverAssitant`. L'orthographe `Rcovery` de la source est conservée comme un problème éditorial, pas utilisé pour deviner le nom de fichier firmware réel.

Si l'image active ADB, vérifiez la connexion après le démarrage :

```sh
adb devices
adb shell
```

La sortie série couvre le démarrage précoce; ADB nécessite un système et un service en cours d'exécution. L'autre n'est pas remplacé.

## Examiner les interfaces partagées dans le matériel et les logiciels {#review-shared-interfaces-in-hardware-and-software}

| Fonction | Description de la source | Vérifier |
| --- | --- | --- |
| Appareil photo | 1×4-lane ou 2×2-lane MIPI CSI | Pilote, horloge, alimentation, réinitialisation et connecteur |
| Affichage | DSI/LVDS MIPI, deuxième MIPI, HDMI, eDP/VGA | eDP/VGA sélection et options de population, pas seulement le nombre de connecteurs |
| Expansion | Ressources CIF/EBC/RGMII/BT656 partagées | Résisteurs et pinmux au §3.19 |
| PCIe | PCIe3.0, 2 voies, mode RC | Carte, horloge de référence, réinitialisation, approvisionnement et négociation |
| SATA | Connexions de données et de puissance séparées | Par défaut, le chemin 12V n'est pas peuplé, comme ci-dessous |

Page 41 nécessite une puissance SATA 12V séparée. La disposition pour alimenter les disques du système 12V est non connectée par défaut, avec FB8301 identifié comme position de configuration. Il s'agit d'une option de montage EVB, pas d'une instruction de modification Sige3. Un câble SATA connecté n'établit pas la puissance du disque.

## Silencieux audio peut être un problème de routage {#silent-audio-may-be-a-routing-issue}

À la p. 36, S7000 positions 1-8 et 2-7 ON avec 3-6 et 4-5 OFF sélectionner le chemin normal MIC; les inverser sélectionne haut-parleur boucleback. S1900/S1901 sélectionnera également le chemin I2S1. Ces commutateurs changent le routage analogique/numérique, de sorte que le volume logiciel n'est qu'une cause possible.

Valider la capture, la lecture et le loopback séparément avant le duplex complet. Conservez la configuration schématique, l'état de commutation et le mélangeur ensemble. Ces références de composants ne s'appliquent qu'à cette EVB, et non à Sige3.

## I2C est plus qu'une liste d'adresses {#i2c-is-more-than-an-address-list}

Page 21 liste RK809-5 à `0X20` et TCS4525 à `0X1C` sur I2C0, tous deux 3.3V; la caméra I2C4 est 1.8V avec une adresse non spécifiée. Plusieurs adresses d'extension sont `TBD`. Confirmer le domaine d'approvisionnement et les pull-ups avant d'ajouter des périphériques plutôt que de vérifier les conflits d'adresses seuls.

## Appliquer la méthode à Sige3 {#apply-the-method-to-sige3}

Réutiliser la puissance de commande → série → téléchargement → stockage → interface unique → chargement simultané, mais la remplir avec des pins Sige3, stockage, arborescence de périphériques et des versions d'images. Ajouter des essais de charge thermique soutenue, de perte de puissance et de suspension/resume. L'en-tête RK3399 gauche sur la source pp. 17–18 est une erreur de modèle, et non un changement au sujet du guide RK3568.


## Produits et ressources de développement {#products-and-development-resources}

- **Sige3** — [Produit](https://www.armsom.org/sige3) · [Documentation](https://docs.armsom.org/armsom-sige3)


## Pour en savoir plus {#further-reading}

- [Ressources et sélection RK3568](/fr/articles/rk3568-datasheet-v12/)
