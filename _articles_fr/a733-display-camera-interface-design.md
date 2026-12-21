---
title: 'A733 affichage et caméras: multiplexage, power and input bridges'
description: 'A733 affichage et caméras: multiplexage, ponts d''alimentation et d''entrée — contraintes de circuit basées sur la source, paramètres et validation.'
excerpt: 'A733 affichage et caméras: multiplexage, power and input bridges'
translation_key: a733-display-camera-interface-design
slug: a733-display-camera-interface-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products: []
tags:
- A733
- conception matérielle
- Allwinner
image: /assets/localized/figures/en/a09b9ed8c670824b87eb.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# A733 affichage et caméras: multiplexage, power and input bridges

Il s'agit d'un sujet de conception matérielle basé sur la source pour la référence de la plate-forme; aucun ArmSoM correspondant n'est confirmé. Les paramètres sont des références sources, pas des mesures ArmSoM. Vérifier la révision du silicium, PCB, SDK/BSP, noyau, firmware et spécifications périphériques avant la mise en œuvre.

La source A733 est une ébauche V0.9; les paramètres et le support logiciel peuvent changer. Ce n'est pas un engagement final en matière de production.

**Projet de conception V0.9 §2.12–2.15, §2.18–2.19; PDF 83–100, 102–106**

## Commencez par une carte de ressources d'affichage {#start-with-a-display-resource-map}

Deux interfaces MIPI-DSI à quatre voies peuvent se combiner en huit voies; seul DSI0 possède un DSC. Quatre ensembles de données LVDS ont chacun quatre voies de données : un seul lien 1366×768@60Hz, un double lien 1920×1080@60Hz. Les spans RGB888 PD/PB; D0/1/8/9/16/17 sont des signaux 3.3V dans un autre domaine. LVDS horloge PD6/PD7 diffère de l'horloge DSI PD4/PD5; la similitude des connecteurs n'établit pas la compatibilité. SPI incell utilise SPI1, mais les panneaux et les fournitures varient. Le rétroéclairage PWM est au-dessus de 20kHz, référence 30–50kHz; évaluez les transitoires à panneaux lumineux avec la conception de puissance.

## Partage DP et USB COMB0 {#dp-and-usb-share-comb0}

DP/eDP ne sort que par COMB0. Le mode à quatre voies exclut USB3; le mode à deux voies peut coexister. Ne pas promettre le type-C DP-OUT plus un panneau eDP séparé. L'inversion interne de la voie est prise en charge, mais l'échange P/N doit s'appliquer uniformément à toutes les paires différentielles; l'ordre de référence correspond au SDK. DP-REXT est 3,01k., 1%; eDP utilise un couplage 100-100nF, avec une référence 95- . pour le type-C partagé USB3/DP. Conserver les rails requis à l'alimentation même s'ils ne sont pas utilisés. HDMI OUT 2.0 atteint 4K60; son 0.8V/1.8V reste alimenté, REXT est 1,62k.

## Caméras et entrée vidéo externe {#cameras-and-external-video-input}

Les MCSIA/B offrent chacune quatre voies et le MCSIC deux, 2Gbps/lane de référence maximum, alternativement NCSI. La réaffectation de la caméra nécessite des modifications logicielles. Utilisez 33 Φ près du SoC MCLK et réservez la capacité près du connecteur. Gardez AVDD-CSI propre et séparé; partage des fournitures de focus/numérique dépend de la séquence, de la tension et du courant. Conserver les pull-ups TWI et éviter les dispositifs partagés sans lien avec eux ou les adresses de capteurs simultanées contradictoires. A733 n'a pas d'entrée HDMI native; le guide utilise un pont CSI avec un maximum de référence HDMI1.4. DP input utilise également un LT7911D externe, et non un récepteur natif. La prose appelle sa sortie MIPI DSI en se référant à CAMERA: vérifier la direction du protocole avec la documentation de pont.


## Chiffres de référence {#reference-figures}

Ces captures de pages de référence conservent les étiquettes de figures chinoises originales. Aucune édition correspondante en anglais n'a été trouvée; les quatre langues utilisent les originaux chinois. Les paramètres et les étapes du texte restent copiables; capture la vérification de support. Les numéros de page sont des pages PDF physiques.

[![A733 affichage et caméras : multiplexage, alimentation et ponts d'entrée · A733-design · PDF 84](/assets/localized/figures/en/a09b9ed8c670824b87eb.webp)](/assets/localized/figures/en/a09b9ed8c670824b87eb.webp)

[![A733 affichage et caméras : multiplexage, power and input bridges · A733-design · PDF 89](/assets/localized/figures/en/fd5b9818c71325a6d9ff.webp)](/assets/localized/figures/en/fd5b9818c71325a6d9ff.webp)

[![A733 affichage et caméras : multiplexage, alimentation et ponts d'entrée · A733-design · PDF 98](/assets/localized/figures/en/4315b6ab2d0328b526aa.webp)](/assets/localized/figures/en/4315b6ab2d0328b526aa.webp)

## Choisir une plateforme ArmSoM {#choosing-an-armsom-platform}

Pour un projet ArmSoM, sélectionnez une plateforme à travers des produits et de la documentation officiels, puis vérifiez le processeur, les interfaces et le support logiciel à nouveau. Les circuits A733/H618 ne sont pas transférés à un autre SoC par hypothèse.

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## Lecture de séries {#series-reading}

- [Système d'alimentation A733: AXP318W, séquençage et chemins de charge](/fr/articles/a733-power-sequence-pmic-design/)
- [Conception de mémoire A733: LPDDR4/4X/5, eMMC et UFS](/fr/articles/a733-ddr-emmc-ufs-design/)
- [A733 horloges et récupération: 26MHz, domaines GPIO et FEL](/fr/articles/a733-clock-gpio-recovery-design/)
- [Périphériques A733: USB, PCIe, Wi-Fi, Ethernet et audio](/fr/articles/a733-usb-pcie-network-audio-design/)
- [Fondabilité A733: ESD, EMI, surtension et examen thermique](/fr/articles/a733-esd-emi-thermal-review/)
- [A733 · Indice de la série](/fr/articles/a733-hardware-design-series/)

<!-- editable-source-tables -->

## Annexe : cartographie complète des broches du MCSI {#appendix-complete-mcsi-pin-mapping}

V0.9 · Tableau 2-6 · PDF 98

| CSI | Pad | 2 voies | 4 voies |
| --- | --- | --- | --- |
| MCSI-A | PK0 | MCSIA_D0N | MCSIA_D0N |
| MCSI-A | PK1 | MCSIA_D0P | MCSIA_D0P |
| MCSI-A | PK2 | MCSIA_D1N | MCSIA_D1N |
| MCSI-A | PK3 | MCSIA_D1P | MCSIA_D1P |
| MCSI-A | PK4 | MCSIA_CKN | MCSIA_CKN |
| MCSI-A | PK5 | MCSIA_CKP | MCSIA_CKP |
| MCSI-A | PK6 | \ | MCSIA_D2N |
| MCSI-A | PK7 | \ | MCSIA_D2P |
| MCSI-A | PK8 | \ | MCSIA_D3N |
| MCSI-A | PK9 | \ | MCSIA_D3P |
| MCSI-B | PK10 | MCSIB_D0N | MCSIB_D0N |
| MCSI-B | PK11 | MCSIB_D0P | MCSIB_D0P |
| MCSI-B | PK12 | MCSIB_D1N | MCSIB_D1N |
| MCSI-B | PK13 | MCSIB_D1P | MCSIB_D1P |
| MCSI-B | PK14 | MCSIB_CKN | MCSIB_CKN |
| MCSI-B | PK15 | MCSIB_CKP | MCSIB_CKP |
| MCSI-B | PK16 | \ | MCSIB_D2N |
| MCSI-B | PK17 | \ | MCSIB_D2P |
| MCSI-B | PK18 | \ | MCSIB_D3N |
| MCSI-B | PK19 | \ | MCSIB_D3P |
| MCSI-C | PK20 | MCSIC_D0N | — |
| MCSI-C | PK21 | MCSIC_D0P | — |
| MCSI-C | PK22 | MCSIC_D1N | — |
| MCSI-C | PK23 | MCSIC_D1P | — |
| MCSI-C | PK24 | MCSIC_CKN | — |
| MCSI-C | PK25 | MCSIC_CKP | — |
