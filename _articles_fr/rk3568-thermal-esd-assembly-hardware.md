---
title: 'RK3568 examen de la production: conception thermique, ESD, montage et stockage'
description: 'RK3568 examen de production: conception thermique, ESD, montage et stockage — circuits basés sur la source, contraintes d''interface, limites de PCB et de validation.'
translation_key: rk3568-thermal-esd-assembly-hardware
slug: rk3568-thermal-esd-assembly-hardware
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
image: /assets/localized/figures/en/cf26b76c5584278ee111.webp
excerpt: 'RK3568 examen de production: conception thermique, ESD, montage et stockage — circuits basés sur la source, contraintes d''interface, limites de PCB et de validation.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3568 examen de la production: conception thermique, ESD, montage et stockage

Cette série réorganise le Guide de conception du matériel RK3568 V1.1 (chinois, 2021-06-08) et le Guide de conception des PCB à grande vitesse V1.0.0 (anglais, 2021-04-12) autour de questions d'ingénierie. ArmSoM [Sige3](https://www.armsom.org/sige3) utilise RK3568B2. Sa [documentation de tableau](https://docs.armsom.org/armsom-sige3) fournit une référence de produit pour étudier et évaluer ces sujets de conception. Les circuits de référence SoC ne décrivent pas tous les circuits Sige3 ni l'interface exposée. Confirmer les combinaisons SDK/BSP, noyau, révision de silicium, micrologiciel et périphérique. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**CN V1.1 §4–7 · PDF 190-199**

## Les résultats thermiques appartiennent à des conditions spécifiques {#thermal-results-belong-to-specific-conditions}

La simulation source utilise FCBGA636, 19×19mm, 0.65mm pitch sur un 114.3×101.6mm, 1.6mm-épaisseur, quatre couches EVB PCB sans dissipateur thermique. Il ne s'agit pas d'une garantie de température de jonction pour une carte porteuse ou un boîtier arbitraire. La vérification visuelle du tableau 4-1 donne φJA=15.925°C/W, γJB=10.813°C/W et ΦJC=0.487°C/W. Il s'agit de références de simulation de fournisseurs, et non de mesures de ce projet.

## La conception thermique s'étend au-delà de la SoC {#thermal-design-extends-beyond-the-soc}

Le guide recommande 20–50mm entre SoC et RK809-5, du cuivre et du sol adéquats vias, et d'éviter les sources de chaleur concentrées. Le cuivre à fort courant doit porter sa charge. Testez le produit fermé sous la vraie CPU/GPU/NPU, la vidéo et la concurrence IO, l'enregistrement des conditions ambiantes, le firmware, la fréquence et le throttling. Mesurer les PMIC, les inducteurs et l'alimentation en rétroéclairage ainsi que les capteurs SoC.

## L ' EDD dépend des voies de retour {#esd-depends-on-return-paths}

Placez une protection près des connecteurs externes ou des points d'entrée de décharge et conservez les voies de retour surface-sol. Évitez les coupures de signal à travers les zones de sol de connecteur. La source nécessite une remise à zéro sensible, une horloge et des filets d'interruption au moins 5mm des bords de la carte; gardez nPOR 100nF près de la broche avec un court chemin de terre. L'enfermement, les boucliers, les connecteurs et la mise à la terre de l'alimentation déterminent le débit de décharge ensemble. Le guide ne remplace pas les essais EMC/ESD du système.

## Gérer MSL3 avant de re-déploier {#manage-msl3-before-reflow}

La source classe RK3568 comme MSL3, avec une référence d'exposition accumulée de 168 heures à ≤30°C/60%RH. Le stockage sous vide est indiqué comme ≤40°C, <90%RH, jusqu'à 12 mois, sous réserve de l'étiquetage de l'emballage. Les temps de ré-cuisson distinguent l'épaisseur du colis ≤1.4mm et la durée de vie supérieure ou inférieure à 72h; ne mélangez pas les temps pour 125°C, 90°C et 40°C. La ligne source MSL1 contient --300°C; cette erreur apparente est enregistrée et n'est pas une instruction de stockage.

## Paramètres et contraintes de la source {#source-parameters-and-constraints}

| Article | Référence des sources |
| --- | --- |
| Durée de vie du sol MSL3 | 168h à ≤30°C /60%RH |
| Épaisseur du colis | ≤1.4mm |
| Re-cuir 125°C +10/−0°C | >72h: 9h; ≤72h: 7h |
| Re-cuir 90°C +8/−0°C | >72h: 33h; ≤72h: 23h |
| Re-cuir 40°C +5/−0°C | >72h: 13d; ≤72h: 9d |

## Chiffres des sources {#source-figures}

Les captures d'écran de la page source conservent les étiquettes et le contexte des circuits; les tableaux de texte et de paramètres des articles restent modifiables. Aucune édition en anglais du guide principal chinois n'a été fournie, de sorte que ses chiffres restent en chinois dans les quatre langues. Les images du guide des PCB anglais sont étiquetées en conséquence. Les références de page sont des pages PDF physiques.

[![RK3568 examen de production: conception thermique, ESD, montage et stockage — Guide matériel chinois, PDF 190](/assets/localized/figures/en/cf26b76c5584278ee111.webp)](/assets/localized/figures/en/cf26b76c5584278ee111.webp)

Guide matériel chinois · PDF 190

[![RK3568 examen de la production: conception thermique, ESD, montage et stockage — Guide matériel chinois, PDF 195](/assets/localized/figures/en/47267b7be6084de8cb64.webp)](/assets/localized/figures/en/47267b7be6084de8cb64.webp)

Guide matériel chinois · PDF 195

[![RK3568 examen de la production: conception thermique, ESD, montage et stockage — Guide matériel chinois, PDF 198](/assets/localized/figures/en/ee0c81b8ca11f6ca0b89.webp)](/assets/localized/figures/en/ee0c81b8ca11f6ca0b89.webp)

Guide matériel chinois · PDF 198

## Autres ressources de lecture et de développement {#further-reading-and-development-resources}

- [RK3568 conception matérielle: 10 circuits, PCB et sujets de production](/fr/articles/rk3568-hardware-design-series/)
- [RK3568 Conception PCB: empilage, écoulement d'échappement et chemins de retour](/fr/articles/rk3568-pcb-stackup-return-path-design/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
