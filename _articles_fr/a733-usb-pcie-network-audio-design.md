---
title: 'Périphériques A733: USB, PCIe, Wi-Fi, Ethernet et audio'
description: 'Périphériques A733: USB, PCIe, Wi-Fi, Ethernet et audio — contraintes, paramètres et validation de circuits basés sur la source.'
excerpt: 'Périphériques A733: USB, PCIe, Wi-Fi, Ethernet et audio'
translation_key: a733-usb-pcie-network-audio-design
slug: a733-usb-pcie-network-audio-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products: []
tags:
- A733
- conception matérielle
- Allwinner
image: /assets/localized/figures/en/ea8c8a90d1dce0f70cdd.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Périphériques A733: USB, PCIe, Wi-Fi, Ethernet et audio

Il s'agit d'un sujet de conception matérielle basé sur la source pour la référence de la plate-forme; aucun ArmSoM correspondant n'est confirmé. Les paramètres sont des références sources, pas des mesures ArmSoM. Vérifier la révision du silicium, PCB, SDK/BSP, noyau, firmware et spécifications périphériques avant la mise en œuvre.

La source A733 est une ébauche V0.9; les paramètres et le support logiciel peuvent changer. Ce n'est pas un engagement final en matière de production.

**Projet de conception V0.9 §2.7-2.9, §2.14, §2.16-2.17, §2.20-2.21; PDF 65-80, 96-97, 101-108**

## Contrôleurs USB et horloges PCIe {#usb-controllers-and-pcie-clocks}

USB0 /1 sont USB2.0; USB2 - U3 est le plus... 10Gbps USB3 .1 chemin. USB0 /2 support OTG, USB1 est uniquement hôte, et les utilisations clignotantes USB0. USB0 /1 réveil de soutien du sommeil; USB2 ne le fait pas. Type-C standard combine USB0 avec USB2 -U3. SuperSpeed peut utiliser COMB0 /1, par défaut COMB0 - Oui. Les numéros de contrôleur ne sont pas des générations protocolaires. USB2 Références de protection DP/DM <5pF, SuperSpeed <1pF; générique 90. USB2 l'itinéraire ne remplace pas le diagramme partagé à 95. PCIe est une voie, 2.0/3.0: 2.0 utilise l'horloge SoC plus le biais de fin de course; 3.0 recommande une horloge externe sans ce circuit de biais.

## Sans fil, Ethernet et capteurs {#wireless-ethernet-and-sensors}

Correspondez le SDIO Wi-Fi au PG et réveillez les interruptions au PM; la traction 1.8V 32KFOUT doit survivre en veille. Traverser le PCM DOUT/DIN, UART TX/RX et RTS/CTS; connecter les horloges du même nom et synchroniser. Réservez l'antenne π et effectuez des essais d'appariement/d'appariement sur une nouvelle carte. SDIO CLK utilise 33- ; D0–D3 pour la malencontreuse CLK < 500mil. GMAC nécessite un ventilateur externe de référence RTL8211F avec ventilateur SoC 25MHz en option; un RJ45 sans aimant nécessite un transformateur externe. Vérifier séparément le capteur VCC et IOVCC, éviter les conflits d'adresse et maintenir les capteurs de veille alimentés par des interruptions PL. Le GPS est un module externe qui nécessite 50 Écus RF, courant de démarrage et réinitialisation, et non un récepteur satellite intégré.

## L'audio commence par les chemins de retour et active les états {#audio-starts-with-return-paths-and-enable-states}

AC101 a deux ADC/deux DAC; AC101B a trois ADC/deux DAC et une bourre de bourrelet différente. Références AEC AC107. Tirez l'amplificateur non TWI EN bas contre les pops; les amplificateurs de haute puissance ne doivent pas charger PMU PS/DCIN. Les amplificateurs alimentés par batterie se connectent après la détection du courant. Le HPOUTFB au sol près de la prise casque; ne pas insérer de perles en L/R. Les amplificateurs externes sans jack ont encore besoin de rétroaction et de réseaux RC. Type-C analogique-audio commutation par défaut vers USB pour flashing et reste alimenté pour veille. Avec DP, la référence utilise BCT4690, pas incompatible WAS4766C. Valider la polarité de la farce et de la détection logicielle ensemble.


## Chiffres de référence {#reference-figures}

Ces captures de pages de référence conservent les étiquettes de figures chinoises originales. Aucune édition correspondante en anglais n'a été trouvée; les quatre langues utilisent les originaux chinois. Les paramètres et les étapes du texte restent copiables; capture la vérification de support. Les numéros de page sont des pages PDF physiques.

[![Périphériques A733 : USB, PCIe, Wi-Fi, Ethernet et audio · A733-design · PDF 67](/assets/localized/figures/en/ea8c8a90d1dce0f70cdd.webp)](/assets/localized/figures/en/ea8c8a90d1dce0f70cdd.webp)

[![Périphériques A733 : USB, PCIe, Wi-Fi, Ethernet et audio · A733-design · PDF 75](/assets/allwinner-hardware-series/a733-design-p75.webp)](/assets/allwinner-hardware-series/a733-design-p75.webp)

[![Périphériques A733 : USB, PCIe, Wi-Fi, Ethernet et audio · A733-design · PDF 106](/assets/localized/figures/en/350bc526da2f43936be3.webp)](/assets/localized/figures/en/350bc526da2f43936be3.webp)

[![Périphériques A733 : USB, PCIe, Wi-Fi, Ethernet et audio · A733-design · PDF 108](/assets/allwinner-hardware-series/a733-design-p108.webp)](/assets/allwinner-hardware-series/a733-design-p108.webp)

## Choisir une plateforme ArmSoM {#choosing-an-armsom-platform}

Pour un projet ArmSoM, sélectionnez une plateforme à travers des produits et de la documentation officiels, puis vérifiez le processeur, les interfaces et le support logiciel à nouveau. Les circuits A733/H618 ne sont pas transférés à un autre SoC par hypothèse.

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## Lecture de séries {#series-reading}

- [Système d'alimentation A733: AXP318W, séquençage et chemins de charge](/fr/articles/a733-power-sequence-pmic-design/)
- [Conception de mémoire A733: LPDDR4/4X/5, eMMC et UFS](/fr/articles/a733-ddr-emmc-ufs-design/)
- [A733 horloges et récupération: 26MHz, domaines GPIO et FEL](/fr/articles/a733-clock-gpio-recovery-design/)
- [A733 affichage et caméras : multiplexage, power and input bridges](/fr/articles/a733-display-camera-interface-design/)
- [Fondabilité A733: ESD, EMI, surtension et examen thermique](/fr/articles/a733-esd-emi-thermal-review/)
- [A733 · Indice de la série](/fr/articles/a733-hardware-design-series/)
