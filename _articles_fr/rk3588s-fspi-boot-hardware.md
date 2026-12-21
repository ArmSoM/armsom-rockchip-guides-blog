---
title: 'Flash FSPI RK3588S: démarrage, fourniture et correspondance'
description: 'Flash FSPI RK3588S: démarrage, fourniture et correspondance. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'Flash FSPI RK3588S: démarrage, fourniture et correspondance. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-fspi-boot-hardware
slug: rk3588s-fspi-boot-hardware
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- CM7s
- Sige7s
tags:
- RK3588S
- conception matérielle
- CM7s
- Sige7s
image: /assets/localized/figures/en/23822ffb467533cdddb0.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# Flash FSPI RK3588S: démarrage, fourniture et correspondance

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.1.9; §2.1.4; §3.4.15

## Sélectionnez le rôle et le domaine de démarrage {#select-boot-role-and-domain}

FSPI peut fournir un code de démarrage précoce, y compris l'initialisation PCIe avant de charger un système SSD. Le groupe mux sélectionné détermine le domaine IO, et Flash doit utiliser la même source que ce domaine. La compatibilité des paquets ne permet pas à elle seule d'établir l'interchangeabilité : vérifier le support de la pièce, la capacité, la chargeuse et la procédure de programmation.

## Conserver les options de test et de récupération {#keep-test-and-recovery-options}

Tableau 2-6 Réserves 10k-. , en D2/D3, 0- dans CLK au SoC et CS direct. Revoir le placement, la longueur et le démarrage ensemble, puis répéter la mise à froid et la comparaison complète de lecture-retour. Préserver la récupération USB pour la production si corrompu Flash n'empêche pas le service.

## Source: incohérence des données {#source-mux-inconsistency}

PDF page 42 liste uniquement FSPI_M0 et FSPI_M2 mais mentionne trois domaines d'approvisionnement; le texte de démarrage mentionne également FSPI_M1. Ceci n'établit pas une troisième interface utilisable. Vérifiez M0/M2 par rapport aux tables de broches EMMCIO/VCCIO5, au firmware de démarrage et au TRM avant de sélectionner le routage.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| D2 / D3 | Réserve 10k- |
| CLK | 0-0 à SoC |
| Fourniture | Même rail que le domaine IO de FSPI sélectionné |
| Impédance/longueur des PCB | 50 χ 10 % / < 4 po |
| Interchangement de données d'horloge | <200mil |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![Flash FSPI RK3588S: démarrage, fourniture et correspondance · 2-23](/assets/localized/figures/en/23822ffb467533cdddb0.webp)](/assets/localized/figures/en/23822ffb467533cdddb0.webp)

Original chinois · PDF 42 · 2-23

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S eMMC: horloge, pull-ups et strobe](/fr/articles/rk3588s-emmc-hardware-design/)
- [RK3588S SDMMC et SDIO Wi-Fi: commutation de tension et protection](/fr/articles/rk3588s-sdmmc-sdio-wifi-design/)
