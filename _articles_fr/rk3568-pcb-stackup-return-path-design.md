---
title: 'Conception de PCB RK3568 : empilement, écoulement d''échappement et chemins de retour'
description: 'Conception de PCB RK3568: empilement, écoulement d''échappement et chemins de retour — Circuits basés sur la source, contraintes d''interface, limites de PCB et de validation.'
translation_key: rk3568-pcb-stackup-return-path-design
slug: rk3568-pcb-stackup-return-path-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige3
tags:
- RK3568
- conception matérielle
- PCB
image: /assets/localized/figures/en/2a4b543f2cd1aa1d3d5f.webp
excerpt: 'Conception de PCB RK3568: empilement, écoulement d''échappement et chemins de retour — Circuits basés sur la source, contraintes d''interface, limites de PCB et de validation.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Conception de PCB RK3568 : empilement, écoulement d'échappement et chemins de retour

Cette série réorganise le Guide de conception du matériel RK3568 V1.1 (chinois, 2021-06-08) et le Guide de conception des PCB à grande vitesse V1.0.0 (anglais, 2021-04-12) autour de questions d'ingénierie. ArmSoM [Sige3](https://www.armsom.org/sige3) utilise RK3568B2. Sa [documentation de tableau](https://docs.armsom.org/armsom-sige3) fournit une référence de produit pour étudier et évaluer ces sujets de conception. Les circuits de référence SoC ne décrivent pas tous les circuits Sige3 ni l'interface exposée. Confirmer les combinaisons SDK/BSP, noyau, révision de silicium, micrologiciel et périphérique. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**CN V1.1 §3.1-3.2 · EN PCB V1.0.0 §1.1-1.26**

## Un empilement de référence n'est pas un ordre de fabrication {#a-reference-stackup-is-not-a-fabrication-order}

Le guide chinois illustre quatre et six couches. L'exemple à six couches est TOP–GND–POWER–Signal–GND–Bottom; l'épaisseur 1.6mm et le cuivre 1oz sont des conditions de référence. Les diélectriques, le cuivre et la laminage affectent l'impédance, donc recalculez la largeur/la vitesse avec le manufacturier contre l'impédance et la tolérance de la cible. Un exemple de quatre couches ne garantit pas que chaque configuration périphérique répondra aux exigences en matière de signal et de chaleur sur quatre couches.

## Laisser le courant et les canaux au sol pendant l'évasion {#leave-power-and-ground-channels-during-escape}

Les deux rangées de boules extérieures utilisent une échappatoire 4mil de référence. Organisez régulièrement les vias internes; la source suggère un vide par ligne après chaque deux à quatre lignes pour préserver les canaux planes. Lorsque les signaux à grande vitesse changent de plan de référence, placez le sol de couture à proximité; la distance de référence différentielle est < 30mil. Conserver les traces à grande vitesse ≥ 40mil des bords du plan et compenser l'inadéquation près de là où elle se produit.

## Utiliser le guide anglais comme source de contrainte séparée {#use-the-english-guide-as-a-separate-constraint-source}

Le document anglais de 45 pages ajoute USB, SATA, PCIe, affichage, stockage, RGMII et règles de routage DDR; ce n'est pas une traduction du guide chinois de 199 pages. Préserver les unités, les limites strictes par rapport à inclusivement, et les recommandations par rapport aux minima. Les tableaux de commande DDR, données, contrôle et CEC dépendent de la topologie; une règle de longueur de bus ne peut pas les remplacer. La signature devrait comprendre des contraintes, des exceptions et des enregistrements de simulation.

## Examiner la disposition de l'alimentation ainsi que les connecteurs {#review-power-layout-as-well-as-connectors}

Les chemins de retour, les boucles de commutation PMIC, la rétroaction SoC et le cuivre à courant élevé affectent tous la stabilité. Gardez les modules Wi-Fi loin des interférences DDR/HDMI/USB/affichage. L'alimentation de l'antenne est une référence 50-., courte et sans branche; la largeur de référence VBAT est >40mil. Validation complète SI/PI et radio en utilisant la mise en place, la fabrication, les câbles et l'enceinte. Les largeurs de ligne source ne sont pas des valeurs d'impédance universelles pour chaque stratifié.

## Paramètres et contraintes de la source {#source-parameters-and-constraints}

| Article | Référence des sources |
| --- | --- |
| Exemple de 6 couches | TOP–GND–POWER–Signal–GND–Bottom |
| Échappement de la balle extérieure | 4mil référence |
| Signal via → GND via | < 30mil référence |
| Signal → bord du plan | ≥ 40mil de référence |

## Chiffres des sources {#source-figures}

Les captures d'écran de la page source conservent les étiquettes et le contexte des circuits; les tableaux de texte et de paramètres des articles restent modifiables. Aucune édition en anglais du guide principal chinois n'a été fournie, de sorte que ses chiffres restent en chinois dans les quatre langues. Les images du guide des PCB anglais sont étiquetées en conséquence. Les références de page sont des pages PDF physiques.

[![Conception de PCB RK3568: empilage, évasion et chemins de retour — Guide matériel chinois, PDF 137](/assets/localized/figures/en/2a4b543f2cd1aa1d3d5f.webp)](/assets/localized/figures/en/2a4b543f2cd1aa1d3d5f.webp)

Guide matériel chinois · PDF 137

[![Conception de PCB RK3568: empilement, évasion et chemins de retour — Guide matériel chinois, PDF 138](/assets/localized/figures/en/cb2be08f0bda97dd66b6.webp)](/assets/localized/figures/en/cb2be08f0bda97dd66b6.webp)

Guide matériel chinois · PDF 138

[![Conception de PCB RK3568: empilement, évasion et chemins de retour — Guide matériel chinois, PDF 141](/assets/localized/figures/en/4774ab7c28f6392e77f3.webp)](/assets/localized/figures/en/4774ab7c28f6392e77f3.webp)

Guide matériel chinois · PDF 141

## Autres ressources de lecture et de développement {#further-reading-and-development-resources}

- [RK3568 conception matérielle: 10 circuits, PCB et sujets de production](/fr/articles/rk3568-hardware-design-series/)
- [RK3568 audio et contrôle: I2S, UART, SPI, CAN et I2C](/fr/articles/rk3568-audio-control-interfaces-hardware/)
- [RK3568 examen de la production: conception thermique, ESD, montage et stockage](/fr/articles/rk3568-thermal-esd-assembly-hardware/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
