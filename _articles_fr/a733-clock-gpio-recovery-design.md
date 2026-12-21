---
title: 'A733 horloges et récupération: 26MHz, domaines GPIO et FEL'
description: 'A733 horloges et récupération: 26MHz, domaines GPIO et FEL — Contraintes, paramètres et validation de circuits basés sur la source.'
excerpt: 'A733 horloges et récupération: 26MHz, domaines GPIO et FEL'
translation_key: a733-clock-gpio-recovery-design
slug: a733-clock-gpio-recovery-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products: []
tags:
- A733
- conception matérielle
- Allwinner
image: /assets/localized/figures/en/d44620a8e2216917667f.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# A733 horloges et récupération: 26MHz, domaines GPIO et FEL

Il s'agit d'un sujet de conception matérielle basé sur la source pour la référence de la plate-forme; aucun ArmSoM correspondant n'est confirmé. Les paramètres sont des références sources, pas des mesures ArmSoM. Vérifier la révision du silicium, PCB, SDK/BSP, noyau, firmware et spécifications périphériques avant la mise en œuvre.

La source A733 est une ébauche V0.9; les paramètres et le support logiciel peuvent changer. Ce n'est pas un engagement final en matière de production.

**Projet de conception V0.9 §2.3, §2.10–2.11; PDF 45–54, 80–83**

## Ne réutiliser pas le circuit H618 24MHz {#do-not-reuse-the-h618-24mhz-circuit}

Ce projet A733 spécifie 26MHz seulement. AB37 fanout est égal à la fréquence cristalline et n'est pas réglable: ≤10ppm pour UFS, sinon ≤20ppm. Avec REFCLK-OUT, tirer WREQIN vers VCC-PC en passant par 1k. Sinon, poser WREQIN et laisser REFCLK-OUT ouvert. Conserver la résistance XOUT et sélectionner les condensateurs à partir de cristaux CL et PCB parasites. CK-SEL0 au sol; tirer CK-SEL1 vers VCC-RTC jusqu'à 470k. 32KFOUT à égout ouvert a besoin d'une traction compatible avec les périphériques. Un chronométrage précis de la veille utilise un cristal externe 32.768kHz, référence ≤20ppm et fonctionnement stable de -20 à 70°C.

## Pins de démarrage et de débogage {#boot-and-debugging-pins}

La sélection de logiciels PF/PB est autorisée par JTAG-SEL; PB est peu puissant. Laisser le test ouvert sans long talon. Faibles demandes FEL clignotant; conserver 1nF sur les touches FEL/GPADC. AP-RESET/AP-NMI conservent chacun 1nF, le NMI à drainage ouvert étant tiré sur VCC-RTC. Gardez CPUX JTAG ou UART; préférez le débogage PF, réservez les pulls PB UART0 et exposez les points d'essai CPUS PL/PM pour les questions de disponibilité. Préserver la récupération UBOOT/FEL ou volume-plus-POWER. LRADC est 0–1.286V avec espacement des touches >0.2V et diviseurs de 1%; GPADC spécifie séparément la résolution 12 bits, la précision 10 bits et la plage 0–AVCC.

## Domaines GPIO et effets secondaires de démarrage {#gpio-domains-and-boot-side-effects}

PL/PM sont toujours des domaines CPUS, référence PL=3.3V et PM=1.8V. Les interruptions de réveil et les pull-ups doivent rester dans le domaine correctement alimenté. PL0/1 est le bus de commande PICIC, chargeur et type-C, avec des pull-up internes de 4.7k. PC/PF émet des sondes de stockage pendant le démarrage et ne doit pas contrôler directement les amplificateurs, les LED ou les capteurs. Les pull-ups suivent leur domaine IO; les modifications de l'alimentation nécessitent une configuration de tension correspondant au logiciel pour éviter les fuites de courant et de secours.


## Chiffres de référence {#reference-figures}

Ces captures de pages de référence conservent les étiquettes de figures chinoises originales. Aucune édition correspondante en anglais n'a été trouvée; les quatre langues utilisent les originaux chinois. Les paramètres et les étapes du texte restent copiables; capture la vérification de support. Les numéros de page sont des pages PDF physiques.

[![A733 horloges et récupération: 26MHz, domaines GPIO et FEL · A733-design · PDF 49](/assets/localized/figures/en/d44620a8e2216917667f.webp)](/assets/localized/figures/en/d44620a8e2216917667f.webp)

[![A733 horloges et récupération: 26MHz, domaines GPIO et FEL · A733-design · PDF 50](/assets/localized/figures/en/43a2de481fc0118ced32.webp)](/assets/localized/figures/en/43a2de481fc0118ced32.webp)

[![A733 horloges et récupération: 26MHz, domaines GPIO et FEL · A733-design · PDF 81](/assets/localized/figures/en/458f289b012f20839093.webp)](/assets/localized/figures/en/458f289b012f20839093.webp)

## Choisir une plateforme ArmSoM {#choosing-an-armsom-platform}

Pour un projet ArmSoM, sélectionnez une plateforme à travers des produits et de la documentation officiels, puis vérifiez le processeur, les interfaces et le support logiciel à nouveau. Les circuits A733/H618 ne sont pas transférés à un autre SoC par hypothèse.

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## Lecture de séries {#series-reading}

- [Système d'alimentation A733: AXP318W, séquençage et chemins de charge](/fr/articles/a733-power-sequence-pmic-design/)
- [Conception de mémoire A733: LPDDR4/4X/5, eMMC et UFS](/fr/articles/a733-ddr-emmc-ufs-design/)
- [A733 affichage et caméras : multiplexage, power and input bridges](/fr/articles/a733-display-camera-interface-design/)
- [Périphériques A733: USB, PCIe, Wi-Fi, Ethernet et audio](/fr/articles/a733-usb-pcie-network-audio-design/)
- [Fondabilité A733: ESD, EMI, surtension et examen thermique](/fr/articles/a733-esd-emi-thermal-review/)
- [A733 · Indice de la série](/fr/articles/a733-hardware-design-series/)
