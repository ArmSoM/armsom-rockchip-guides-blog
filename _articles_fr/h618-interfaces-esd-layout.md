---
title: 'Interfaces H618: USB, HDMI, Ethernet et ESD'
description: 'Interfaces H618: USB, HDMI, Ethernet et ESD — Contraintes de circuit basées sur la source, paramètres et validation.'
excerpt: 'Interfaces H618: USB, HDMI, Ethernet et ESD'
translation_key: h618-interfaces-esd-layout
slug: h618-interfaces-esd-layout
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products: []
tags:
- H618
- conception matérielle
- Allwinner
image: /assets/localized/figures/en/bd039eecac4e61889b73.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Interfaces H618: USB, HDMI, Ethernet et ESD

Il s'agit d'un sujet de conception matérielle basé sur la source pour la référence de la plate-forme; aucun ArmSoM correspondant n'est confirmé. Les paramètres sont des références sources, pas des mesures ArmSoM. Vérifier la révision du silicium, PCB, SDK/BSP, noyau, firmware et spécifications périphériques avant la mise en œuvre.

**Conception V1.0 §1.7–1.13, §2.6–2.15; PDF 10–13, 17–21; liste de contrôle des PCB V1.0**

## Interfaces USB et écran {#usb-and-display-interfaces}

USB0 prend en charge OTG/flashing; USB1 et USB3 sont des hôtes. Le port numéro 3 ne signifie pas USB3.0. Tirez sur la limite de courant pour activer le bas par défaut et ne l'activer que pour la puissance de l'hôte. La même page source spécifie à la fois ≤4pF et ≤0,3pF pour la capacité TVS; clarifie les filets prévus plutôt que de choisir une limite universelle arbitraire. HDMI inclut le déplacement de niveau IIC/CEC; utilisez un schottky à faible goutte sur 5V pour éviter les retours et éviter de tomber sous 4.75V. CVBS est une sortie courante utilisant un shunt 0805 75.

## Réseautage, Wi-Fi et audio {#networking-wi-fi-and-audio}

Condensateurs Ethernet haute tension sont au moins 1206 et 2kV, avec des résistances 0805 75. ; interdire les traces et le cuivre sous le transformateur. Le guide exige une séparation de >50mil haute/faible tension alors que la liste de vérification indique au moins 2mm : conserver l'élément d'examen plus strict et vérifier l'enceinte. Correspondez à l'IO Wi-Fi à PG; la référence de l'horloge SDIO est 33. Le réveil Bluetooth nécessite une alimentation adaptée et toujours en service. RF est 50., de préférence <6cm, >3mm depuis le bord, sans branches ni changement de couche, avec le sol via chaque 0,5–1mm. Audio AVCC est ≥25mil; VRA1/2 ≥10mil et ≤300mil; séparer LINEOUT du bruit de DDR.

## Revoir ensemble l'EDD et les chemins thermiques {#review-esd-and-thermal-paths-together}

Conserver au moins une couche de sol continue. Placer la protection au connecteur, en amont du circuit interne, avec au moins trois vias de sol. RESET/NMI/Clock stay ≥5mm du bord et ≥10mil du bord du cuivre broyé; CPU/DDR/cristaux stay ≥20mm des ports métalliques exposés, envisager autrement le blindage. La réinitialisation SoC utilise une référence 1nF; la réinitialisation périphérique utilise 1–100nF, des règles non interchangeables. Plans de puissance de rappel par au moins 3H par rapport au sol. La chaleur centrale via les trous 10-12mil et 30-40mil de hauteur; distribuer les sources de chaleur et utiliser l'espacement de référence de >2cm PMU/SoC. Des essais thermiques et EMC de produits entiers restent nécessaires.

## Référence du paramètre {#parameter-reference}

| Article | Référence des sources |
| --- | --- |
| routage USB | 90.00; longueur <4000mil; par voie ≤2; clairance >10mil |
| routage HDMI | 90–100.; paire intra-minute <10mil; paire inter-minute <100mil; longueur <3000mil |
| Routement de la carte SD | 50.0; données à CLC < 500mil; résistance CLK dans les 300mil de SoC |

## Chiffres de référence {#reference-figures}

Ces captures de pages de référence conservent les étiquettes de figures chinoises originales. Aucune édition correspondante en anglais n'a été trouvée; les quatre langues utilisent les originaux chinois. Les paramètres et les étapes du texte restent copiables; capture la vérification de support. Les numéros de page sont des pages PDF physiques.

[![Interfaces H618 : mise en page USB, HDMI, Ethernet et ESD · Conception H618 · PDF 12](/assets/localized/figures/en/bd039eecac4e61889b73.webp)](/assets/localized/figures/en/bd039eecac4e61889b73.webp)

[![Interfaces H618 : mise en page USB, HDMI, Ethernet et ESD · Conception H618 · PDF 21](/assets/localized/figures/en/fe32f8d4bc74c00f805d.webp)](/assets/localized/figures/en/fe32f8d4bc74c00f805d.webp)

## Choisir une plateforme ArmSoM {#choosing-an-armsom-platform}

Pour un projet ArmSoM, sélectionnez une plateforme à travers des produits et de la documentation officiels, puis vérifiez le processeur, les interfaces et le support logiciel à nouveau. Les circuits A733/H618 ne sont pas transférés à un autre SoC par hypothèse.

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## Lecture de séries {#series-reading}

- [Système minimum H618: AXP313A, 24MHz sélection d'horloge et de démarrage](/fr/articles/h618-power-clock-boot-design/)
- [H618 DDR et eMMC : modèles, impédance et examen des PCB](/fr/articles/h618-dram-emmc-pcb-design/)
- [H618 up et stabilité: programmation, DDR et isolement des défauts](/fr/articles/h618-bringup-stability-validation/)
- [H618 · Indice de série](/fr/articles/h618-hardware-design-series/)
