---
title: 'H618 DDR et eMMC : modèles, impédance et examen des PCB'
description: 'H618 DDR et eMMC: modèles, impédance et PCB examen — contraintes, paramètres et validation de circuits basés sur la source.'
excerpt: 'H618 DDR et eMMC : modèles, impédance et examen des PCB'
translation_key: h618-dram-emmc-pcb-design
slug: h618-dram-emmc-pcb-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products: []
tags:
- H618
- conception matérielle
- Allwinner
image: /assets/localized/figures/en/06e838e3ca268dff118d.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# H618 DDR et eMMC : modèles, impédance et examen des PCB

Il s'agit d'un sujet de conception matérielle basé sur la source pour la référence de la plate-forme; aucun ArmSoM correspondant n'est confirmé. Les paramètres sont des références sources, pas des mesures ArmSoM. Vérifier la révision du silicium, PCB, SDK/BSP, noyau, firmware et spécifications périphériques avant la mise en œuvre.

**Conception V1.0 §1.5 à 1.6, §2.1 à 2.5; PDF 9-10, 14-16; liste de contrôle des PCB V1.0**

## Correction de la configuration de la mémoire d'abord {#fix-the-memory-configuration-first}

Le guide énumère DDR4, DDR3/3L, LPDDR3 et LPDDR4, un seul canal 32 bits, deux puces sélectionnées et jusqu'à 4GB. Correspondez au modèle à la partie et au firmware réels. La source spécifie 240-, 1% de retraits aux broches SoC et DRAM ZQ. Lors de l'échange de groupes de données 8 bits, échangez également le DQM associé et le DQS différentiel. La référence à quatre couches utilise 4/4mil top escape et 8/16mil inner-row vias; les modifications de la carte-épaisseur doivent préserver la géométrie de référence du modèle.

## Routes de retour et de routage du DDR {#ddr-routing-and-return-paths}

Signal de référence supérieur continu GND; signal de référence inférieur continu VCC-DRAM. CK/DQS sont différentiels de 100, avec 90 , permis pour l'acheminement intérieur sur la conception à quatre couches; la liste de contrôle indique séparément 100 ± 10 %, donc résoudre ceci par rapport au modèle sélectionné. Conserver les signaux différentiels 4W d'autres filets, les traces à un seul bout 50.- avec espacement 2W et Vref plus loin que 4W. L'exemple par vol utilise 2,2pF sur l'horloge SoC et 100. au plus loin. Au-dessus de quatre dispositifs CK/CS utilisent un Tee, tandis que l'adresse/le contrôle restent en mode volant. Donnez à chaque découpleur une alimentation et un sol via et prioriser les petits condensateurs près des goupilles.

## eMMC a besoin de plus que la longueur {#emmc-needs-more-than-length-matching}

Utiliser 33 Φ dans les CLK et 10 k φ de la DMC à la CCP-PC. Fournir le domaine SoC GPIO et eMMC VCCQ du même rail. Ne jamais connecter NC/RFU pour faciliter le routage. Le texte mentionne des broches eMMC5.0 à la terre sans liste complète de broches : consultez la feuille de données de l'appareil. Le routage est ≤2000mil, D0–D7/DS en décalage avec CLK ≤300mil, 50-X et ≥2W espacement; écran CLK/DS ou fournir ≥3W. La largeur du VCC/VCCQ est ≥12mil, avec au moins deux vias à des changements de couche. Préférez point à point pour les chaînes à grande vitesse; les chaînes à double couche se terminent à eMMC et minimisent les branches.


## Chiffres de référence {#reference-figures}

Ces captures de pages de référence conservent les étiquettes de figures chinoises originales. Aucune édition correspondante en anglais n'a été trouvée; les quatre langues utilisent les originaux chinois. Les paramètres et les étapes du texte restent copiables; capture la vérification de support. Les numéros de page sont des pages PDF physiques.

[![H618 DDR et eMMC : modèles, impédance et révision des PCB · Conception H618 · PDF 14](/assets/localized/figures/en/06e838e3ca268dff118d.webp)](/assets/localized/figures/en/06e838e3ca268dff118d.webp)

[![H618 DDR et eMMC : modèles, impédance et révision des PCB · Conception H618 · PDF 15](/assets/localized/figures/en/0558d80da1c681e75540.webp)](/assets/localized/figures/en/0558d80da1c681e75540.webp)

## Choisir une plateforme ArmSoM {#choosing-an-armsom-platform}

Pour un projet ArmSoM, sélectionnez une plateforme à travers des produits et de la documentation officiels, puis vérifiez le processeur, les interfaces et le support logiciel à nouveau. Les circuits A733/H618 ne sont pas transférés à un autre SoC par hypothèse.

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## Lecture de séries {#series-reading}

- [Système minimum H618: AXP313A, 24MHz sélection d'horloge et de démarrage](/fr/articles/h618-power-clock-boot-design/)
- [Interfaces H618: mise en page USB, HDMI, Ethernet et ESD](/fr/articles/h618-interfaces-esd-layout/)
- [H618 up et stabilité: programmation, DDR et isolement des défauts](/fr/articles/h618-bringup-stability-validation/)
- [H618 · Indice de série](/fr/articles/h618-hardware-design-series/)
