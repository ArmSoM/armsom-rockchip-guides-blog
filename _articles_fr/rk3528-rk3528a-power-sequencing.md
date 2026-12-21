---
title: 'Conception de puissance RK3528 / RK3528A: rails discrets, séquençage et contrôles de charge'
description: 'RK3528 / RK3528A conception de puissance: rails discrets, séquençage et contrôles de charge. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
excerpt: 'RK3528 / RK3528A conception de puissance: rails discrets, séquençage et contrôles de charge. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
translation_key: rk3528-rk3528a-power-sequencing
slug: rk3528-rk3528a-power-sequencing
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige1
tags:
- RK3528
- RK3528A
- conception matérielle
image: /assets/localized/figures/en/fc2a27e566328cd7a7d8.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Conception de puissance RK3528 / RK3528A: rails discrets, séquençage et contrôles de charge

Ce sujet d'ingénierie est basé sur les guides matériels chinois RK3528 V1.0 (2023-05-25) et RK3528A V1.0 (2023-07-12) ; il ne s'agit pas d'une traduction textuelle des deux PDF. Les chapitres examinés sont étroitement alignés, ce qui n'établit pas la compatibilité des puces d'entrée. Le [document officiel de la carte Sige1](https://docs.armsom.org/armsom-sige1) identifie RK3528 dans ArmSoM [Sige1](https://www.armsom.org/sige1), fournissant un produit pour évaluer les applications connexes. Ceci ne permet pas d'identifier Sige1 comme une carte RK3528A ou d'établir l'interchangeabilité des puces. Les circuits de référence SoC ne sont pas le schéma Sige1. Confirmer les pins, le paquet, BSP/SDK, le noyau et la révision de la carte pour le produit réel. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**§2.2; PDF 37–49; §3.3.2**

## Commencez par un inventaire de domaine de puissance {#start-with-a-power-domain-inventory}

Les guides distinguent PLL, logique, CPU, GPU, DDR, IO et les fournitures PHY analogiques. VCCIO0–4 accepte 1.8V ou 3.3V avec détection de tension matérielle; PMUIO est un domaine à tension fixe. Cela ne permet pas de mélanger des tensions périphériques dans un domaine. Énumérez chaque alimentation périphérique, chaque état de traction, de remise à zéro et d'alimentation pour identifier les chemins de secours lorsqu'un appareil externe commence en premier.

## Stabiliser les fournitures avant de libérer la réinitialisation {#stabilize-supplies-before-releasing-reset}

Au sein d'un module, faire monter la tension avant de fournir une tension plus élevée et une tension égale. Tenez RESETn pendant au moins 10ms après la stabilisation du rail final. À l'arrêt, affirmez RESETn d'abord, puis retirez les rails. L'exemple source regroupe 0.9V, 1.8V, 3.3V, DDR et réinitialiser; vérifier les dépendances réelles des régulateurs discrets par rapport aux figures 2-41 à 2-43. Un domaine marqué en option lors de la mise en marche initiale n'autorise pas la tension arbitraire sur ses broches externes.

## Un régulateur discret est plus qu'une cote actuelle {#a-discrete-regulator-is-more-than-a-current-rating}

La référence fusionne GPU_DVDD avec LOGIC_DVDD pour enregistrer un convertisseur; les modifications nécessitent un examen de la charge dynamique, de la chute de tension et du logiciel DVFS. La valeur de référence du processeur est 0.9V par défaut et le courant de pointe peut dépasser 1,5A. Les guides nécessitent plus de 30μF de découplage total pour chaque CPU et rail LOGIC, placés à proximité de la puce avec les chemins de courant de référence conservés. Le PCIe2.0/USB3 Combo PHY a encore besoin d'énergie lorsqu'il est inutilisé en raison de dépendances internes de PLL. Mesurer les étapes de charge et le séquençage à la puce, pas seulement la sortie du régulateur.

## Paramètres de référence {#reference-parameters}

| Article | Valeur de la source |
| --- | --- |
| Réinitialiser la tenue | ≥10ms |
| Référence CPU par défaut | 0.9V |
| CPU / découplage total LOGIQUE | >30μF chacune |
| Référence de la courbe de vitesse | <80mV |

## Tableau d'alimentation de la première puissance {#first-power-up-supply-table}

Tableau 2-9, page 39. L'alimentation facultative s'applique à la condition de première mise en marche indiquée, et non au fonctionnement de ce module. Examiner séparément la suspension et l'arrêt.

| Module | Pins d'approvisionnement | Exigences relatives à la première mise en marche |
| --- | --- | --- |
| PLL | PMU_PLL_AVDD0V9, PMU_PLL_AVDD1V8 | Obligatoire |
| PMU_DVDD | PMU_LOGIC_DVDD | Obligatoire |
| DDR PLL | DDR_PLL_AVDD1V8 | Obligatoire |
| DDR VDDQ | DDR VDDQ | Obligatoire |
| DDR VDDQL | DDR VDDQL | Obligatoire |
| CPU | CPU_DVDD | Peut être déalimenté au premier démarrage |
| GPU | GPU_DVDD | Peut être déalimenté au premier démarrage |
| LOGIC | LOGIC_DVDD | Obligatoire |
| IO | VCCIO0_VCC, VCCIO2_VCC, VCCIO3_VCC, VCCIO4_VCC | Peut être déalimenté au premier démarrage |
| PMUIO | PMUIO_VCC3V3 | Obligatoire |
| EMMCIO | VCCIO1_VCC | Obligatoire |
| USB2.0 PHY | USB20_DVDD0V9, USB20_AVDD1V8, USB20_AVDD3V3 | Obligatoire |
| PCIe2.0 / USB3 Combo PHY | PCIE20_USB30_AVDD0V9, PCIE20_USB30_AVDD1V8 | Obligatoire |
| SARADC | SARADC_AVDD1V8 | Obligatoire |
| OTP | OTP_VCC1V8 | Obligatoire |
| HDMI TX PHY | HDMI_TX_DVDD0V9, HDMI_TX0_AVDD1V8 | Peut être déalimenté au premier démarrage |
| PHY DE L'ACODEC | ACODEC_AVDD1V8 | Peut être déalimenté au premier démarrage |
| PHY VDAC | VDAC_AVDD1V8 | Peut être déalimenté au premier démarrage |
| FEPHY | FEPHY_AVDD0V9, FEPHY_AVDD1V8, FEPHY_AVDD3V3 | Peut être déalimenté au premier démarrage |

### PLL {#pll}

| Chemin de fer | Courant de pointe de référence | Exigences de référence pour les systèmes de climatisation |
| --- | --- | --- |
| PMU_PLL_AVDD0V9 | 10mA | <20mV |
| PMU_PLL_AVDD1V8 | 10mA | <50mV |
| DDR_PLL_AVDD1V8 | 5mA | <50mV |


## Illustrations et lieux de provenance {#source-illustrations-and-locations}

Aucun original anglais correspondant n'a été fourni. Les quatre langues utilisent les chiffres PDF chinois ci-dessous, étiquetés séparément par puce et page physique; les images RK3528 ne sont pas présentées sous forme d'images RK3528A.

[![RK3528 · RK3528 / RK3528A conception de puissance: rails discrets, séquençage et contrôles de charge · PDF 48](/assets/localized/figures/en/fc2a27e566328cd7a7d8.webp)](/assets/localized/figures/en/fc2a27e566328cd7a7d8.webp)

RK3528 · CN · PDF 48

[![RK3528 · RK3528 / RK3528A conception de puissance: rails discrets, séquençage et contrôles de charge · PDF 49](/assets/localized/figures/en/56e9527911a793524e2c.webp)](/assets/localized/figures/en/56e9527911a793524e2c.webp)

RK3528 · CN · PDF 49

[![RK3528 · RK3528 / RK3528A conception de puissance: rails discrets, séquençage et contrôles de charge · PDF 41](/assets/localized/figures/en/378a9b3926ccec9ab85a.webp)](/assets/localized/figures/en/378a9b3926ccec9ab85a.webp)

RK3528 · CN · PDF 41

[![RK3528 · RK3528 / RK3528A conception de puissance: rails discrets, séquençage et contrôles de charge · PDF 43](/assets/localized/figures/en/02641122d6b48bb6e5b7.webp)](/assets/localized/figures/en/02641122d6b48bb6e5b7.webp)

RK3528 · CN · PDF 43

[![RK3528A · RK3528 / RK3528A conception de puissance: rails discrets, séquençage et contrôles de charge · PDF 48](/assets/localized/figures/en/a7896686e9f7a71b851c.webp)](/assets/localized/figures/en/a7896686e9f7a71b851c.webp)

RK3528A · CN · PDF 48

[![RK3528A · RK3528 / RK3528A conception de puissance: rails discrets, séquençage et contrôles de charge · PDF 49](/assets/localized/figures/en/f1fd106282e9c9e64595.webp)](/assets/localized/figures/en/f1fd106282e9c9e64595.webp)

RK3528A · CN · PDF 49

[![RK3528A · RK3528 / RK3528A conception de puissance: rails discrets, séquençage et contrôles de charge · PDF 41](/assets/localized/figures/en/078317b732ec901a968e.webp)](/assets/localized/figures/en/078317b732ec901a968e.webp)

RK3528A · CN · PDF 41

[![RK3528A · RK3528 / RK3528A conception de puissance: rails discrets, séquençage et contrôles de charge · PDF 43](/assets/localized/figures/en/7d7649f37a29db142299.webp)](/assets/localized/figures/en/7d7649f37a29db142299.webp)

RK3528A · CN · PDF 43

## Élaboration et documentation {#development-and-documentation}

Choisissez les produits ArmSoM dans leur propre documentation; cette série ne prétend pas qu'ArmSoM offre une carte RK3528/RK3528A. L'expérience d'interface et de logiciel des cartes ArmSoM existantes peut informer votre workflow, mais ne rend pas ces règles tension, pin ou PCB interchangeables.

- [ArmSoM](https://www.armsom.org/) · [ArmSoM Docs](https://docs.armsom.org/)
- [RK3528 / RK3528A conception matérielle: neuf sujets techniques](/fr/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528 / RK3528A démarrage et débogage: horloges, réinitialisation, Maskrom et UART](/fr/articles/rk3528-rk3528a-boot-clock-debug/)
- [RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB](/fr/articles/rk3528-rk3528a-ddr-circuit-routing/)
