---
title: 'Série de conception matérielle H618: circuits à validation'
description: 'Série de conception matérielle H618: circuits à validation — contraintes, paramètres et validations de circuits basés sur la source.'
excerpt: 'Série de conception matérielle H618: circuits à validation'
translation_key: h618-hardware-design-series
slug: h618-hardware-design-series
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products: []
tags:
- H618
- conception matérielle
- Allwinner
image: /assets/allwinner-hardware-series/h618-design-p6.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Série de conception matérielle H618: circuits à validation

Il s'agit d'un sujet de conception matérielle basé sur la source pour la référence de la plate-forme; aucun ArmSoM correspondant n'est confirmé. Les paramètres sont des références sources, pas des mesures ArmSoM. Vérifier la révision du silicium, PCB, SDK/BSP, noyau, firmware et spécifications périphériques avant la mise en œuvre.

## Ordre de lecture {#reading-order}

1. [Système minimum H618: AXP313A, 24MHz sélection d'horloge et de démarrage](/fr/articles/h618-power-clock-boot-design/)
2. [H618 DDR et eMMC : modèles, impédance et examen des PCB](/fr/articles/h618-dram-emmc-pcb-design/)
3. [Interfaces H618: mise en page USB, HDMI, Ethernet et ESD](/fr/articles/h618-interfaces-esd-layout/)
4. [H618 up et stabilité: programmation, DDR et isolement des défauts](/fr/articles/h618-bringup-stability-validation/)

## Champ d'application de la rédaction {#editorial-scope}

La série réorganise la source autour des questions d'ingénierie avec des paramètres copiables, des contraintes et des figures de référence. Ce n'est pas une traduction mot à mot du PDF complet; pas tous les pin table, net schématique ou de design de composants sont transcrits, et il ne remplace pas les fichiers de conception formels.

## Choisir une plateforme ArmSoM {#choosing-an-armsom-platform}

Pour un projet ArmSoM, sélectionnez une plateforme à travers des produits et de la documentation officiels, puis vérifiez le processeur, les interfaces et le support logiciel à nouveau. Les circuits A733/H618 ne sont pas transférés à un autre SoC par hypothèse.

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)
