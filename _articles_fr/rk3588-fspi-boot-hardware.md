---
title: 'Flash FSPI RK3588: démarrage, fourniture et correspondance'
description: 'Flash FSPI RK3588: démarrage, fourniture et correspondance. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'Flash FSPI RK3588: démarrage, fourniture et correspondance. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-fspi-boot-hardware
slug: rk3588-fspi-boot-hardware
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- conception matérielle
- AIM7
- Sige7
- LM7
image: /assets/rk3588-hardware-series/rk3588-en-p47.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# Flash FSPI RK3588: démarrage, fourniture et correspondance

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.1.9; §2.1.4; §3.4.17

## Sélectionnez le rôle et le domaine de démarrage {#select-boot-role-and-domain}

FSPI peut fournir un code de démarrage précoce, y compris l'initialisation PCIe avant de charger un système SSD. Le groupe mux sélectionné détermine le domaine IO, et Flash doit utiliser la même source que ce domaine. La compatibilité des paquets ne permet pas à elle seule d'établir l'interchangeabilité : vérifier le support de la pièce, la capacité, la chargeuse et la procédure de programmation.

## Conserver les options de test et de récupération {#keep-test-and-recovery-options}

Tableau 2-6 Réserves 10k-. , en D2/D3, 0- dans CLK au SoC et CS direct. Revoir le placement, la longueur et le démarrage ensemble, puis répéter la mise à froid et la comparaison complète de lecture-retour. Préserver la récupération USB pour la production si corrompu Flash n'empêche pas le service.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| D2 / D3 | Réserve 10k- |
| CLK | 0-0 à SoC |
| Fourniture | Même rail que le domaine IO de FSPI sélectionné |
| Impédance/longueur des PCB | 50 χ 10 % / < 4 po |
| Interchangement de données d'horloge | <200mil |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Flash FSPI RK3588: démarrage, fourniture et correspondance · 2-23](/assets/rk3588-hardware-series/rk3588-en-p47.webp)](/assets/rk3588-hardware-series/rk3588-en-p47.webp)

Original anglais · PDF 47 · 2-23

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 eMMC: horloge, pull-ups et strobe](/fr/articles/rk3588-emmc-hardware-design/)
- [RK3588 SDMMC et SDIO Wi-Fi: commutation de tension et protection](/fr/articles/rk3588-sdmmc-sdio-wifi-design/)
