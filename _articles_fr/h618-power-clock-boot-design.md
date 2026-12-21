---
title: 'Système minimum H618: AXP313A, 24MHz horloge et sélection de démarrage'
description: 'Système minimum H618: AXP313A, 24MHz sélection d''horloge et de démarrage — contraintes, paramètres et validation de circuits basés sur la source.'
excerpt: 'Système minimum H618: AXP313A, 24MHz horloge et sélection de démarrage'
translation_key: h618-power-clock-boot-design
slug: h618-power-clock-boot-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products: []
tags:
- H618
- conception matérielle
- Allwinner
image: /assets/localized/figures/en/a2ad81e0496f9ba4775b.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Système minimum H618: AXP313A, 24MHz horloge et sélection de démarrage

Il s'agit d'un sujet de conception matérielle basé sur la source pour la référence de la plate-forme; aucun ArmSoM correspondant n'est confirmé. Les paramètres sont des références sources, pas des mesures ArmSoM. Vérifier la révision du silicium, PCB, SDK/BSP, noyau, firmware et spécifications périphériques avant la mise en œuvre.

**Conception V1.0 §1.1–1.4, §2.1–2.3, §2.11; PDF 5–9, 14–15, 19**

## De BROM au système d'exploitation {#from-brom-to-the-operating-system}

Après remise à zéro, BROM initialise la puissance, les horloges, les bus, la remise à zéro et le stockage. Les informations d'initialisation pour UART et DRAM sont lues dans SRAM, suivi par Boot0, U-Boot et le système d'exploitation avec ses périphériques. Les diagnostics en série accessibles, les straps de démarrage et la récupération font partie du système minimum. JTAG-SEL a une traction interne: PG basse force; haute permet la sélection de logiciels PF/PG, par défaut vers PF. Tirez AP-RESET jusqu'à VCC-PLL et conservez sa protection RC et ESD.

## Puissance et séquençage {#power-and-sequencing}

La référence utilise un AXP313A préprogrammé. VDD-SYS suit VCC-PLL par 8ms; VCC-IO augmente avec VCC-PLL, et VCC-DRAM ne doit pas précéder VDD-DRAM. Réinitialisation interne et l'horloge 24MHz suivent des fournitures stables. La puissance du processeur est séparée pour DVFS; GPU et SYS partagent un rail qui ne doit pas être étalonné indépendamment de la tension. La référence utilise 22μF au régulateur et à la charge du processeur, deux 22μF près de SYS/GPU et au moins 10μF près de VCC-DRAM. Évaluer les approvisionnements distincts pour les charges Wi-Fi ou eMMC de haute puissance dépassant la cote LDO.

## Inconsistances dans l'horloge et la source {#clock-and-source-inconsistencies}

DCXO prend en charge uniquement 24MHz. La tolérance cristalline est ≤10ppm avec ventilateur Wi-Fi et ≤20ppm sinon. Monter 220nF sur DXLDO-OUT. Les condensateurs 18pF sont des exemples prototypes, pas des valeurs universelles; gardez DXIN/DXOUT en dessous de 400mil avec le blindage au sol. La source énumère la charge 1.6A SYS+GPU par rapport à la capacité 1.5A PMU : cela nécessite une clarification, et non une revendication de la tête de lit. Sa page de contenu indique V2.1 tandis que la couverture et l'enregistrement de révision disent V1.0; cette série identifie la source comme V1.0.

## Référence du paramètre {#parameter-reference}

| Article | Référence des sources |
| --- | --- |
| Milieu de démarrage; PC3/4/5/6 | MLC NAND / SLC NAND: 1/1/1/1; eMMC UTILISATEUR: 0/1/1/1; eMMC BOOT: 1/0/1; SPI_NOR: 1/1/0/1; SPI_NAND: 1/1/1/0 |
| Alimentation minimale du module | >=1.78V; 1.8V nominal ±1 % |

## Chiffres de référence {#reference-figures}

Ces captures de pages de référence conservent les étiquettes de figures chinoises originales. Aucune édition correspondante en anglais n'a été trouvée; les quatre langues utilisent les originaux chinois. Les paramètres et les étapes du texte restent copiables; capture la vérification de support. Les numéros de page sont des pages PDF physiques.

[![Système minimum H618: AXP313A, 24MHz sélection d'horloge et de démarrage · H618-design · PDF 6](/assets/localized/figures/en/a2ad81e0496f9ba4775b.webp)](/assets/localized/figures/en/a2ad81e0496f9ba4775b.webp)

[![Système minimum H618: AXP313A, 24MHz sélection d'horloge et de démarrage · H618-design · PDF 9](/assets/localized/figures/en/700bf5e96801797b600a.webp)](/assets/localized/figures/en/700bf5e96801797b600a.webp)

## Choisir une plateforme ArmSoM {#choosing-an-armsom-platform}

Pour un projet ArmSoM, sélectionnez une plateforme à travers des produits et de la documentation officiels, puis vérifiez le processeur, les interfaces et le support logiciel à nouveau. Les circuits A733/H618 ne sont pas transférés à un autre SoC par hypothèse.

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## Lecture de séries {#series-reading}

- [H618 DDR et eMMC : modèles, impédance et examen des PCB](/fr/articles/h618-dram-emmc-pcb-design/)
- [Interfaces H618: mise en page USB, HDMI, Ethernet et ESD](/fr/articles/h618-interfaces-esd-layout/)
- [H618 up et stabilité: programmation, DDR et isolement des défauts](/fr/articles/h618-bringup-stability-validation/)
- [H618 · Indice de série](/fr/articles/h618-hardware-design-series/)

<!-- editable-source-tables -->

## Annexe: tableau d'approvisionnement AXP313A source {#appendix-source-axp313a-supply-table}

Conception V1.0 · PDF 8

CPU/SYS utilisent - +5%, pas - ±5%, dans la source; le signe n'est pas corrigé silencieusement. Voir le conflit courant SYS+GPU ci-dessus. La valeur DRAM est un exemple DDR3, pas universel.

| Chemin de fer | Tension | Précision (source) | Ripple/bruit | Le pic du scénario | Capacité de PMU |
| --- | --- | --- | --- | --- | --- |
| CPU | 0.9V | 0.9V+5% | <90mV | 1.8A | 3A |
| SYS+GPU | 0.94V | 0.94V+5% | <90mV | 1.6A | 1.5A |
| DRAM | 1.5V | 1.5V±10% | <125mV | 1A | 2A |
| Module | 1.8V | 1.8V±1% | <30mV | 100mA | 300mA |
| IO normale | 3.3V | 3.3V±10% | <125mV | 200mA | 500mA |
