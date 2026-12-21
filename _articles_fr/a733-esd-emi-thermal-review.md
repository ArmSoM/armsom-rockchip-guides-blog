---
title: 'A733 fiabilité: ESD, EMI, surtension et examen thermique'
description: 'A733 fiabilité: ESD, EMI, surtension et examen thermique — contraintes, paramètres et validation des circuits basés sur la source.'
excerpt: 'A733 fiabilité: ESD, EMI, surtension et examen thermique'
translation_key: a733-esd-emi-thermal-review
slug: a733-esd-emi-thermal-review
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products: []
tags:
- A733
- conception matérielle
- Allwinner
image: /assets/localized/figures/en/b07b694f47cce402d723.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# A733 fiabilité: ESD, EMI, surtension et examen thermique

Il s'agit d'un sujet de conception matérielle basé sur la source pour la référence de la plate-forme; aucun ArmSoM correspondant n'est confirmé. Les paramètres sont des références sources, pas des mesures ArmSoM. Vérifier la révision du silicium, PCB, SDK/BSP, noyau, firmware et spécifications périphériques avant la mise en œuvre.

La source A733 est une ébauche V0.9; les paramètres et le support logiciel peuvent changer. Ce n'est pas un engagement final en matière de production.

**Ébauche de conception V0.9 §3–6; PDF 110–116**

## ESD est plus qu'un TVS près d'un port {#esd-is-more-than-a-tvs-near-a-port}

Protégez les circuits d'écouteurs, USB, TF, microphone et boutons. Réserver la résistance de série sur les broches de détection; SoC reset conserve sa fixation 1nF. Ne pas étendre les goupilles d'ESSAI sensibles inutilisées en longues goupilles. Mettre la protection du tableau de fille sur le tableau de fille et décharger localement pour afficher le métal à travers la mousse conductrice au lieu de faire passer l'EDS par le FPC. Réserver plusieurs coussinets de sol exposés d'au moins 25mm2 autour des deux faces de PCB, par l'intermédiaire du sol en continu. Les réinitialisations d'affichage, de toucher et de caméra et les chiens de garde sont des stratégies de récupération, et non une preuve de qualification ESD.

## Commencez le travail EMI avec un inventaire d'horloge {#start-emi-work-with-a-clock-inventory}

Rouler les horloges rapides sur les couches intérieures avec des dispositions RC source, des références continues et un blindage. Revoir l'espacement différentiel lorsque le blindage est peu pratique. Évitez les composants/traces sous les câbles; bouclierz efficacement les longues flexions et les panneaux de protection au sol. Des fils de haut-parleurs. La table d'horloge source supporte le diagnostic, pas les changements arbitraires à la fréquence de DDR/affichage ou de diffusion du spectre lorsqu'un pic spectral apparaît. Ces changements nécessitent une validation de stabilité. Lorsque USB et BMU partagent DP/DM, placez des résistances de branche BMU près de la fourche pour contrôler les talons.

## Limites de surpression et d'acceptation thermique {#surge-and-thermal-acceptance-boundaries}

Choisissez TVS Vrwm au-dessus de la tension de fonctionnement normale la plus élevée, la tension résiduelle serrée au-dessous de la tolérance transitoire du dispositif et la puissance/courant qui couvre la surtension cible. Placez-le à l'entrée; sélectionnez les seuils de charge rapide OVP contre la sortie d'adaptateur la plus élevée. La tension nominale TVS seule est insuffisante. Mesurer la température du produit réel et loger le throttling CPU/DDR ou l'arrêt du noyau avec des changements de performance. DVFS ne remplace pas un chemin thermique. Sections 3.2 et 6 références guides séparés PCB et thermique sans données complètes de routage ou de résistance thermique; cet article ne peut établir la qualification ou la certification thermique.

## Référence du paramètre {#parameter-reference}

| Article | Référence des sources |
| --- | --- |
| Source: Références des horloges EMI | TWI 400kHz; SDIO 50/100/150MHz; LCD 33/49,5/74.25MHz; CSI MCLK 24/37.25/74.5MHz; HDMI 27/74.25/148.5/145/594MHz |

## Chiffres de référence {#reference-figures}

Ces captures de pages de référence conservent les étiquettes de figures chinoises originales. Aucune édition correspondante en anglais n'a été trouvée; les quatre langues utilisent les originaux chinois. Les paramètres et les étapes du texte restent copiables; capture la vérification de support. Les numéros de page sont des pages PDF physiques.

[![Fiabilité A733: ESD, EMI, surtension et examen thermique · A733-design · PDF 113](/assets/localized/figures/en/b07b694f47cce402d723.webp)](/assets/localized/figures/en/b07b694f47cce402d723.webp)

[![Fiabilité A733: ESD, EMI, surtension et examen thermique · Conception A733 · PDF 115](/assets/localized/figures/en/5d109eb2a531c5b91a18.webp)](/assets/localized/figures/en/5d109eb2a531c5b91a18.webp)

## Choisir une plateforme ArmSoM {#choosing-an-armsom-platform}

Pour un projet ArmSoM, sélectionnez une plateforme à travers des produits et de la documentation officiels, puis vérifiez le processeur, les interfaces et le support logiciel à nouveau. Les circuits A733/H618 ne sont pas transférés à un autre SoC par hypothèse.

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## Lecture de séries {#series-reading}

- [Système d'alimentation A733: AXP318W, séquençage et chemins de charge](/fr/articles/a733-power-sequence-pmic-design/)
- [Conception de mémoire A733: LPDDR4/4X/5, eMMC et UFS](/fr/articles/a733-ddr-emmc-ufs-design/)
- [A733 horloges et récupération: 26MHz, domaines GPIO et FEL](/fr/articles/a733-clock-gpio-recovery-design/)
- [A733 affichage et caméras : multiplexage, power and input bridges](/fr/articles/a733-display-camera-interface-design/)
- [Périphériques A733: USB, PCIe, Wi-Fi, Ethernet et audio](/fr/articles/a733-usb-pcie-network-audio-design/)
- [A733 · Indice de la série](/fr/articles/a733-hardware-design-series/)
