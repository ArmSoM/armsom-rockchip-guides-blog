---
title: 'Conception de la mémoire A733: LPDDR4/4X/5, eMMC et UFS'
description: 'Conception de la mémoire A733: LPDDR4/4X/5, eMMC et UFS — Contraintes, paramètres et validation des circuits basés sur les sources.'
excerpt: 'Conception de la mémoire A733: LPDDR4/4X/5, eMMC et UFS'
translation_key: a733-ddr-emmc-ufs-design
slug: a733-ddr-emmc-ufs-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products: []
tags:
- A733
- conception matérielle
- Allwinner
image: /assets/localized/figures/en/e7434ad6bbc713df60e2.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Conception de la mémoire A733: LPDDR4/4X/5, eMMC et UFS

Il s'agit d'un sujet de conception matérielle basé sur la source pour la référence de la plate-forme; aucun ArmSoM correspondant n'est confirmé. Les paramètres sont des références sources, pas des mesures ArmSoM. Vérifier la révision du silicium, PCB, SDK/BSP, noyau, firmware et spécifications périphériques avant la mise en œuvre.

La source A733 est une ébauche V0.9; les paramètres et le support logiciel peuvent changer. Ce n'est pas un engagement final en matière de production.

**Ébauche de conception V0.9 §2.2, §2.4-2.6; PDF 41–44, 55–65**

## Les tensions de DDR égales ne rendent pas les rails interchangeables {#equal-ddr-voltages-do-not-make-rails-interchangeable}

Choisissez le type, la puce sélectionne et la largeur avant de sélectionner un modèle correspondant schématique / PCB; conservez les designateurs de référence. Impédance différentielle est 85.50. SoC SZQ utilise une traction de 120, 1%; la référence côté appareil est 240, 1% à VCC-VDDQ, sous réserve de la mémoire réelle. GPADC plus PH16 fixe sélectionne 16 ensembles DRAM_PARA numérotés 0–15. La réutilisation ultérieure de GPIO doit tenir compte des straps de démarrage. Conserver les empreintes du condensateur et les dispositions de débogage jusqu'à ce que la validation permette des changements.

## eMMC et SD ont des contraintes différentes {#emmc-and-sd-have-different-constraints}

HS200/HS400 nécessite 1.8V VCCQ et PC avec démarrage monotonique. HS400 à 200MHz recommande <1000mil; la section générale permet séparément <2000mil et ≤300mil d'inadéquation à CLK. Ne remplacez pas la limite générale par le mode plus rapide. Utilisez 33 . à l'horloge SoC, 50 . SD3.0 a besoin des deux fournitures 3.3V/1.8V pour la commutation interne. Capacité de chasse à l'horloge ≤15pF; TVS ≤5pF pour SD3.0 et <35pF pour SD2.0; conserver 1k- Les plateaux de cartes en métal ont besoin d'un démarrage souple; ne remplacez pas la protection de l'approvisionnement par une simple liaison 0.

## La production d'UFS correspond avant le câblage {#match-ufs-generation-before-wiring-power}

L'interface a deux voies, jusqu'à 11.6Gbps/lane dans le brouillon; UFS3.1 est limité à la fonctionnalité de stockage. UFS2.0/2.2 utilise VCCQ2=1.8V et VCC=3.3V; 3.0/3.1 utilise VCCQ=1.2V et VCC=2.5V par défaut, en option 3.3V. Configurez les sorties DC8SET et PMIC ensemble. TX se connecte à DIN et RX à DOUT. RST cible 1.2V, nécessitant un diviseur pour la conception 1.8V IO. Bouclier l'horloge fournie par SoC sans talons. Approvisionnement en ondulation <5%, traces >30mil et au moins capacité 600mA. Les signaux UFS non utilisés peuvent flotter, mais les fournitures nécessaires restent alimentées.

## Référence du paramètre {#parameter-reference}

| Article | Référence des sources |
| --- | --- |
| Domaine de l'approvisionnement | LPDDR4 / LPDDR4X / LPDDR5 |
| VCC-DRAM: DCDC7 | 1.1V / 1.1V / 1.05V |
| VCC-DRAML: DCDC6 | 0.8V / 0.6V / 0.5V |
| Appareil VCC-VDDQ | DCDC7 1.1V / DCDC6 0.6V / DCDC6 0.5V |
| LPDDR5 VDD2L | ELDO1 0.9V |
| Appareil / SoC 1.8V | CLDO1 / CLDO3 |

## Chiffres de référence {#reference-figures}

Ces captures de pages de référence conservent les étiquettes de figures chinoises originales. Aucune édition correspondante en anglais n'a été trouvée; les quatre langues utilisent les originaux chinois. Les paramètres et les étapes du texte restent copiables; capture la vérification de support. Les numéros de page sont des pages PDF physiques.

[![Conception de mémoire A733 : LPDDR4/4X/5, eMMC et UFS · A733-design · PDF 43](/assets/localized/figures/en/e7434ad6bbc713df60e2.webp)](/assets/localized/figures/en/e7434ad6bbc713df60e2.webp)

[![A733 conception de mémoire: LPDDR4/4X/5, eMMC et UFS · A733 conception · PDF 44](/assets/localized/figures/en/c46c547d0cd0aa3949b9.webp)](/assets/localized/figures/en/c46c547d0cd0aa3949b9.webp)

[![A733 conception de mémoire: LPDDR4/4X/5, eMMC et UFS · A733 conception · PDF 64](/assets/allwinner-hardware-series/a733-design-p64.webp)](/assets/allwinner-hardware-series/a733-design-p64.webp)

## Choisir une plateforme ArmSoM {#choosing-an-armsom-platform}

Pour un projet ArmSoM, sélectionnez une plateforme à travers des produits et de la documentation officiels, puis vérifiez le processeur, les interfaces et le support logiciel à nouveau. Les circuits A733/H618 ne sont pas transférés à un autre SoC par hypothèse.

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## Lecture de séries {#series-reading}

- [Système d'alimentation A733: AXP318W, séquençage et chemins de charge](/fr/articles/a733-power-sequence-pmic-design/)
- [A733 horloges et récupération: 26MHz, domaines GPIO et FEL](/fr/articles/a733-clock-gpio-recovery-design/)
- [A733 affichage et caméras : multiplexage, power and input bridges](/fr/articles/a733-display-camera-interface-design/)
- [Périphériques A733: USB, PCIe, Wi-Fi, Ethernet et audio](/fr/articles/a733-usb-pcie-network-audio-design/)
- [Fondabilité A733: ESD, EMI, surtension et examen thermique](/fr/articles/a733-esd-emi-thermal-review/)
- [A733 · Indice de la série](/fr/articles/a733-hardware-design-series/)
