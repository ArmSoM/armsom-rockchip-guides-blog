---
title: 'Système d''alimentation A733: AXP318W, séquençage et chemins de charge'
description: 'Système d''alimentation A733: AXP318W, séquençage et chemins de charge — contraintes, paramètres et validation de circuits basés sur la source.'
excerpt: 'Système d''alimentation A733: AXP318W, séquençage et chemins de charge'
translation_key: a733-power-sequence-pmic-design
slug: a733-power-sequence-pmic-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products: []
tags:
- A733
- conception matérielle
- Allwinner
image: /assets/allwinner-hardware-series/a733-design-p19.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Système d'alimentation A733: AXP318W, séquençage et chemins de charge

Il s'agit d'un sujet de conception matérielle basé sur la source pour la référence de la plate-forme; aucun ArmSoM correspondant n'est confirmé. Les paramètres sont des références sources, pas des mesures ArmSoM. Vérifier la révision du silicium, PCB, SDK/BSP, noyau, firmware et spécifications périphériques avant la mise en œuvre.

La source A733 est une ébauche V0.9; les paramètres et le support logiciel peuvent changer. Ce n'est pas un engagement final en matière de production.

**Ébauche de conception V0.9 §2.1; PDF 17–41**

## Préserver l'arbre de puissance de référence {#preserve-the-reference-power-tree}

AXP318W fournit neuf DCDC, deux commutateurs et 29 DBO; DCDC2–9 utilisent COT. Ne pas réorganiser les rails préprogrammés ou réaffecter les alimentations DCXO/PLL partagées simplement parce que les tensions correspondent. VCC-RTC augmente d'abord et reste alimenté. Réinitialiser les versions après trois étapes d'approvisionnement stables; l'oscillateur principal démarre 6ms après la sortie de PMU_RESET. BOOT0 permet de DDR avec VDD18-LPDDR≥VCC-DRAM≥VCC09-VDD2L≥VCC-VDDQ. L'arrêt du logiciel diminue la réinitialisation et attend une ÉTAPE avant l'enlèvement de puissance. Un arrêt ou un retrait de batterie du 6s ne suit pas cette séquence.

## Rétroaction et stabilité {#feedback-and-stability}

DCDC2/3/4/5 retour à partir des broches de rétroaction SoC SYS/CPUB/GPU/CPUL. DCDC7 détecte le condensateur de charge SoC ou DRAM, pas directement au condensateur de sortie PMU. COT DCDC2–9 permet un 22μF au PMU; d'autres condensateurs en vrac appartiennent à la charge. Ajouter une capacité sans discrimination peut perturber la stabilité de la boucle. Gardez les entrées alimentées même pour les sorties DCDC/LDO inutilisées. Le chemin d'entrée SW1/SW2 G15/H15 doit porter au moins 2A. ALDO2/3/4 utiliser ALDO1 comme entrée pour PSRR; DLDO conserve l'entrée PS.

## Charges d'entrée, de charge et de transition {#input-charging-and-transient-loads}

Connectez HUSB311 VBUS au connecteur VBUS, et non VBUS-318. Un contournement DCIN–PS validé n'appartient qu'à la conception protégée du chargeur/OVP, jamais aveuglément à un système sans chargeur. La référence double type-C ne peut pas facturer simultanément les deux ports. Le port pseudo-CC USB2.0 ne négocie pas avec les adaptateurs PD; la puissance externe est ≤500mA par port et ≤1A total. AXP515 références 5V/2A; la conception AXP519 par défaut à PD 9V/2A, exigeant des seuils OVP appropriés. Mesurer les transitoires rétroéclairage/amplificateurs sur la protection de la batterie, le connecteur, le BMU et le PMU. La conception à deux cellules nécessite également une jauge AXP2602, avec IRQ au CPUS plutôt qu'un système IRQ.

## Référence du paramètre {#parameter-reference}

| Article | Référence des sources |
| --- | --- |
| Inducteurs DCDC1/6/7/8/9 | 1μH; 4A; charge ≤80 %; DCR <100m |
| Inducteurs DCDC2/3/4/5 | 0,33μH; 4A; charge ≤80%; DCR <100m |
| Seuil par défaut de la traînée sans batterie | 2.8V; configurable par logiciel |
| Référence de l'inducteur AXP519 | 2.2μH; ≥ 3,5A; charge ≤ 80 % de courant de saturation; DCR < 100m. |

## Chiffres de référence {#reference-figures}

Ces captures de pages de référence conservent les étiquettes de figures chinoises originales. Aucune édition correspondante en anglais n'a été trouvée; les quatre langues utilisent les originaux chinois. Les paramètres et les étapes du texte restent copiables; capture la vérification de support. Les numéros de page sont des pages PDF physiques.

[![Système d'alimentation A733 : AXP318W, séquençage et chemins de charge · A733-design · PDF 19](/assets/allwinner-hardware-series/a733-design-p19.webp)](/assets/allwinner-hardware-series/a733-design-p19.webp)

[![Système d'alimentation A733 : AXP318W, séquençage et chemins de charge · A733-design · PDF 24](/assets/localized/figures/en/8017de4b5a29c4d511d1.webp)](/assets/localized/figures/en/8017de4b5a29c4d511d1.webp)

[![Système d'alimentation A733 : AXP318W, séquençage et chemins de charge · A733-design · PDF 33](/assets/localized/figures/en/999ac3c2ff2d4cadb152.webp)](/assets/localized/figures/en/999ac3c2ff2d4cadb152.webp)

## Choisir une plateforme ArmSoM {#choosing-an-armsom-platform}

Pour un projet ArmSoM, sélectionnez une plateforme à travers des produits et de la documentation officiels, puis vérifiez le processeur, les interfaces et le support logiciel à nouveau. Les circuits A733/H618 ne sont pas transférés à un autre SoC par hypothèse.

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## Lecture de séries {#series-reading}

- [Conception de mémoire A733: LPDDR4/4X/5, eMMC et UFS](/fr/articles/a733-ddr-emmc-ufs-design/)
- [A733 horloges et récupération: 26MHz, domaines GPIO et FEL](/fr/articles/a733-clock-gpio-recovery-design/)
- [A733 affichage et caméras : multiplexage, power and input bridges](/fr/articles/a733-display-camera-interface-design/)
- [Périphériques A733: USB, PCIe, Wi-Fi, Ethernet et audio](/fr/articles/a733-usb-pcie-network-audio-design/)
- [Fondabilité A733: ESD, EMI, surtension et examen thermique](/fr/articles/a733-esd-emi-thermal-review/)
- [A733 · Indice de la série](/fr/articles/a733-hardware-design-series/)

<!-- editable-source-tables -->

## Annexe: Découplage côté SoC {#appendix-soc-side-decoupling}

V0.9 · PDF 53

La source dit - ou plus, conservé comme ≥. Vérifiez que DC-bias dérating, paquet et référence BOM ensemble; la capacité nominale totale ne remplace pas les pièces individuelles.

| Chemin de fer | Condensateurs inscrits | Réservé |
| --- | --- | --- |
| VDD-CPUB | 2 × ≥22µF; 1 × 10µF; 1 × 4.7µF; 3 × 2.2µF; 2 × 1µF | 1–2 × 100nF |
| VDD-CPUL | 2 × ≥22µF; 1 × 10µF; 1 × 4.7µF; 4 × 2.2µF; 4 × 1µF | — |
| VDD-GPU | 1 × ≥10µF; 4 × 2.2µF | 2–3 × 100nF |
| VDD-VE | 1 × ≥10µF; 1 × ≥4.7µF; 1 × 2.2µF; 1 × 1µF | 1–2 × 100nF |
| VDD-SYS | 2 × ≥22µF; 3 × 10µF; 2 × 4.7µF; 1 × 2.2µF; 3 × 1µF | 3–4 × 100nF |
| VCC-DRAM | 1 × ≥22µF; 1 × 10µF; 1 × 2.2µF; 4 × 1µF | 2–3 × 100nF |
