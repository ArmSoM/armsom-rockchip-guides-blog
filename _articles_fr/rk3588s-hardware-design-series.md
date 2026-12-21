---
title: 'Conception matérielle RK3588S : 30 sujets sur les circuits, le PCB et la validation'
description: Explorez les circuits, les contraintes de PCB et la validation du RK3588S avec CM7S et Sige7S.
excerpt: Explorez les circuits, les contraintes de PCB et la validation du RK3588S avec CM7S et Sige7S.
translation_key: rk3588s-hardware-design-series
slug: rk3588s-hardware-design-series
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- CM7s
- Sige7s
tags:
- RK3588S
- conception matérielle
- CM7s
- Sige7s
image: /assets/rk3588s-hardware-series/rk3588s-cn-p17.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Conception matérielle RK3588S : 30 sujets sur les circuits, le PCB et la validation

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

## Voie de lecture {#reading-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

1. [RK3588S et CM7S conception de support: ressources et validation](/fr/articles/rk3588s-cm7s-carrier-design/)
2. [Urbanismes RK3588S: 24MHz, 32kHz et layout](/fr/articles/rk3588s-clock-hardware-design/)
3. [RK3588S réinitialisation, chien de garde et protection thermique](/fr/articles/rk3588s-reset-watchdog-hardware/)
4. [Botte et récupération RK3588S : Maskrom, JTAG et UART](/fr/articles/rk3588s-boot-debug-hardware/)
5. [Râles RK3588S: exigences de démarrage et PHYs inutilisés](/fr/articles/rk3588s-power-rail-planning/)
6. [Séquençage de la puissance RK3588S: RESETn et S0/S3](/fr/articles/rk3588s-power-sequencing-design/)
7. [RK3588S et RK806: arbres à puissance PMI simple et double](/fr/articles/rk3588s-rk806-pmic-design/)
8. [Circuits de DDR RK3588S: LPDDR4/4X/5 et capacité](/fr/articles/rk3588s-ddr-circuit-design/)
9. [Renvoi de DDR RK3588S : correspondance longueur/délai](/fr/articles/rk3588s-ddr-pcb-routing/)
10. [RK3588S eMMC: horloge, pull-ups et strobe](/fr/articles/rk3588s-emmc-hardware-design/)
11. [RK3588S Flash FSPI: démarrage, alimentation et correspondance](/fr/articles/rk3588s-fspi-boot-hardware/)
12. [RK3588S SDMMC et SDIO Wi-Fi: commutation de tension et protection](/fr/articles/rk3588s-sdmmc-sdio-wifi-design/)
13. [RK3588S USB et Type-C: contrôleurs, PHYs et récupération](/fr/articles/rk3588s-usb-typec-hardware-design/)
14. [RK3588S SATA: trois contrôleurs et PHYs partagés](/fr/articles/rk3588s-sata-hardware-design/)
15. [RK3588S PCIe: voies, horloges de référence et fournitures](/fr/articles/rk3588s-pcie-hardware-design/)
16. [Caméralogies RK3588S: CSI, D/C PHY et CIF](/fr/articles/rk3588s-camera-hardware-design/)
17. [RK3588S versus RK3588S2: PHYs de la caméra et compatibilité](/fr/articles/rk3588s-rk3588s2-hardware-differences/)
18. [RK3588S HDMI TX: FRL, TMDS et circuits de compatibilité](/fr/articles/rk3588s-hdmi-tx-hardware-design/)
19. [RK3588S MIPI affiche : intégration D-PHY, C-PHY et panneau](/fr/articles/rk3588s-mipi-display-hardware/)
20. [RK3588S DP et eDP: PHYs, AUX et couplages partagés](/fr/articles/rk3588s-dp-edp-hardware-design/)
21. [Matériel audio RK3588S: tableaux I2S, PDM et microphone](/fr/articles/rk3588s-audio-hardware-design/)
22. [RK3588S matériel Ethernet: GCAC, PHY et direction de l'horloge](/fr/articles/rk3588s-gmac-hardware-design/)
23. [RK3588S GPIO et SARADC : domaines et entrées de boutons](/fr/articles/rk3588s-gpio-saradc-hardware/)
24. [RK3588S UART, SPI, CAN, I2C et PWM attribution](/fr/articles/rk3588s-serial-control-hardware/)
25. [RK3588S empilement et ventilateur: HDI versus trou traversant](/fr/articles/rk3588s-pcb-stackup-fanout/)
26. [RK3588S PCB à haute vitesse: plaquettes et vias au-dessus de 8GT/s](/fr/articles/rk3588s-high-speed-pcb-review/)
27. [RK3588S puissance PCB et PDN: cuivre, retourne et découplage](/fr/articles/rk3588s-power-pcb-pdn-design/)
28. [RK3588S conception thermique: résistance de référence et validation du système](/fr/articles/rk3588s-thermal-hardware-design/)
29. [RK3588S ESD et EMI: protection de l'interface et chemins de retour](/fr/articles/rk3588s-esd-emi-hardware-design/)
30. [Assemblage et stockage RK3588S : reflow, MSL3 et enregistrements de cuisson](/fr/articles/rk3588s-assembly-storage-design/)

## Utilisation des chiffres sources {#using-source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

- [ArmSoM CM7S](https://www.armsom.org/cm7s)

- [ArmSoM Sige7S](https://www.armsom.org/sige7s)
