---
title: 'Conception matérielle RK3588 : 30 sujets sur les circuits, le PCB et la validation'
description: Explorez les circuits, les contraintes de PCB et la validation du RK3588 avec les plateformes AIM7, Sige7 et LM7.
excerpt: Explorez les circuits, les contraintes de PCB et la validation du RK3588 avec les plateformes AIM7, Sige7 et LM7.
translation_key: rk3588-hardware-design-series
slug: rk3588-hardware-design-series
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- conception matérielle
- AIM7
- Sige7
- LM7
image: /assets/rk3588-hardware-series/rk3588-en-p26.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Conception matérielle RK3588 : 30 sujets sur les circuits, le PCB et la validation

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

## Voie de lecture {#reading-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

1. [RK3588 périphérique matériel AI: de la charge de travail à la validation](/fr/articles/rk3588-edge-ai-hardware-design/)
2. [Urbanismes RK3588: 24MHz, 32kHz et layout](/fr/articles/rk3588-clock-hardware-design/)
3. [RK3588 réinitialisation, chien de garde et protection thermique](/fr/articles/rk3588-reset-watchdog-hardware/)
4. [Botte et récupération RK3588 : Maskrom, JTAG et UART](/fr/articles/rk3588-boot-debug-hardware/)
5. [Râles RK3588: exigences de démarrage et PHYs inutilisés](/fr/articles/rk3588-power-rail-planning/)
6. [Séquençage de la puissance RK3588: RESETn et S0/S3](/fr/articles/rk3588-power-sequencing-design/)
7. [RK3588 et RK806: arbres à puissance PMI simple et double](/fr/articles/rk3588-rk806-pmic-design/)
8. [Circuits de DDR RK3588: LPDDR4/4X/5 et capacité](/fr/articles/rk3588-ddr-circuit-design/)
9. [Renvoi de DDR RK3588 : correspondance longueur/délai](/fr/articles/rk3588-ddr-pcb-routing/)
10. [RK3588 eMMC: horloge, pull-ups et strobe](/fr/articles/rk3588-emmc-hardware-design/)
11. [RK3588 Flash FSPI: démarrage, alimentation et correspondance](/fr/articles/rk3588-fspi-boot-hardware/)
12. [RK3588 SDMMC et SDIO Wi-Fi: commutation de tension et protection](/fr/articles/rk3588-sdmmc-sdio-wifi-design/)
13. [RK3588 USB et Type-C: contrôleurs, PHYs et récupération](/fr/articles/rk3588-usb-typec-hardware-design/)
14. [RK3588 SATA: trois contrôleurs et PHYs partagés](/fr/articles/rk3588-sata-hardware-design/)
15. [RK3588 PCIe: voies, horloges de référence et fournitures](/fr/articles/rk3588-pcie-hardware-design/)
16. [Caméralogies RK3588: CSI, D/C PHY et CIF](/fr/articles/rk3588-camera-hardware-design/)
17. [RK3588 HDMI RX: capture des niveaux d'entrée, CEC et DDC](/fr/articles/rk3588-hdmi-rx-hardware-design/)
18. [RK3588 HDMI TX: FRL, TMDS et circuits de compatibilité](/fr/articles/rk3588-hdmi-tx-hardware-design/)
19. [RK3588 MIPI affiche : intégration D-PHY, C-PHY et panneau](/fr/articles/rk3588-mipi-display-hardware/)
20. [RK3588 DP et eDP: PHYs, AUX et couplages partagés](/fr/articles/rk3588-dp-edp-hardware-design/)
21. [Matériel audio RK3588: tableaux I2S, PDM et microphone](/fr/articles/rk3588-audio-hardware-design/)
22. [RK3588 matériel Ethernet: GCAC, PHY et direction de l'horloge](/fr/articles/rk3588-gmac-hardware-design/)
23. [RK3588 GPIO et SARADC : domaines et entrées de boutons](/fr/articles/rk3588-gpio-saradc-hardware/)
24. [RK3588 UART, SPI, CAN, I2C et PWM attribution](/fr/articles/rk3588-serial-control-hardware/)
25. [RK3588 empilement et ventilateur: HDI versus trou traversant](/fr/articles/rk3588-pcb-stackup-fanout/)
26. [RK3588 PCB à haute vitesse: plaquettes et vias au-dessus de 8GT/s](/fr/articles/rk3588-high-speed-pcb-review/)
27. [RK3588 puissance PCB et PDN: cuivre, retourne et découplage](/fr/articles/rk3588-power-pcb-pdn-design/)
28. [RK3588 conception thermique: résistance de référence et validation du système](/fr/articles/rk3588-thermal-hardware-design/)
29. [RK3588 ESD et EMI: protection de l'interface et chemins de retour](/fr/articles/rk3588-esd-emi-hardware-design/)
30. [Assemblage et stockage RK3588 : reflow, MSL3 et enregistrements de cuisson](/fr/articles/rk3588-assembly-storage-design/)

## Utilisation des chiffres sources {#using-source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

- [ArmSoM AIM7](https://www.armsom.org/aim7)

- [ArmSoM Sige7](https://www.armsom.org/sige7)

- [ArmSoM LM7](https://www.armsom.org/lm7)
