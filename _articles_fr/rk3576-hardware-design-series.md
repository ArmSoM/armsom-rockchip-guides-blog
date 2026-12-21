---
title: 'Conception matérielle RK3576 : 30 sujets sur les circuits, le PCB et la validation'
description: Un parcours en 30 sujets reliant la conception des schémas, la revue du PCB et la validation à la première mise sous tension.
excerpt: Un parcours en 30 sujets reliant la conception des schémas, la revue du PCB et la validation à la première mise sous tension.
translation_key: rk3576-hardware-design-series
slug: rk3576-hardware-design-series
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- conception matérielle
- CM5
- Sige5
image: /assets/rk3576-hardware-series/rk3576-en-p77.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Conception matérielle RK3576 : 30 sujets sur les circuits, le PCB et la validation

Un parcours en 30 sujets reliant la conception des schémas, la revue du PCB et la validation à la première mise sous tension.

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

## Par où commencer {#where-to-start}

Pour une première carte SoC, suivez l'ordre ci-dessous. Pour un support CM5, donnez la priorité au système minimum, au démarrage/débogage, au séquençage et à l'USB, puis revenez aux connecteurs de module et à la documentation de la carte IO. La conception DDR et PMIC interne explique les limites des modules et ne doit pas être dupliquée sur le support.

1. [RK3576 système minimum : de l'examen schématique au premier démarrage répétable](/fr/articles/rk3576-hardware-bringup/)
2. [RK3576 horloges de conception: 24MHz cristal, 32kHz horloges de garde et périphériques](/fr/articles/rk3576-clock-circuit-design/)
3. [Conception de réinitialisation RK3576 : NPOR, RK806S-5, chien de garde et arrêt thermique](/fr/articles/rk3576-reset-watchdog-design/)
4. [RK3576 conception de démarrage et de débogage : straps, Maskrom, UART et JTAG](/fr/articles/rk3576-boot-debug-design/)
5. [RK3576 rails et découplage : planification des approvisionnements CPU, GPU, NPU et LOGIC](/fr/articles/rk3576-power-domain-design/)
6. [RK3576 et RK806S-5 : sélection PMIC, broches de contrôle et retour](/fr/articles/rk3576-rk806s5-pmic-design/)
7. [RK3576 séquençage de l'alimentation et veille : réinitialisation, rails et chemins de réveil conservés](/fr/articles/rk3576-power-sequencing-standby/)
8. [Circuits DDR RK3576 et alimentation : LPDDR4, LPDDR4X et LPDDR5](/fr/articles/rk3576-ddr-circuit-power/)
9. [RK3576 Routage PCB DDR : impédance, longueur, chemins de retour et PDN](/fr/articles/rk3576-ddr-pcb-routing/)
10. [RK3576 Supplément matériel USB et Type-C : multiplexage, récupération et protection](/fr/articles/168-rockchip-rk3576-usb/)

## Utilisation de paramètres et de chiffres {#using-parameters-and-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

Chaque article conserve la portée, les qualifications de valeur typique et les divergences de source. Ne transformez pas les limites d'adressage en capacité de produit standard, les pics de référence en puissance de carte mesurée ou les interfaces optionnelles en connecteurs exposés. Enregistrez le SDK, la révision de la carte et les preuves de validation lors du passage de l'évaluation Sige5 à un produit CM5 personnalisé.

[ArmSoM CM5](https://www.armsom.org/cm5) · [ArmSoM Sige5](https://www.armsom.org/sige5)

## Sujets avancés : stockage, interfaces et fiabilité {#advanced-topics-storage-interfaces-and-reliability}

11. [Matériel eMMC RK3576 : fournitures, pull-ups et routage HS400](/fr/articles/rk3576-emmc-hardware-design/)
12. [RK3576 Matériel UFS : compatibilité des appareils, séquençage et routage différentiel](/fr/articles/rk3576-ufs-hardware-design/)
13. [RK3576 Matériel de démarrage FSPI : NOR/NAND, valeurs par défaut de tension et de sélection de puce](/fr/articles/rk3576-fspi-boot-hardware/)
14. [RK3576 Cartes SD et SDIO Wi-Fi : commutation de tension, alimentation et disposition RF](/fr/articles/rk3576-sdio-wifi-hardware/)
15. [RK3576 Conception PCIe : mode complexe racine, PHY partagés et alimentation des points de terminaison](/fr/articles/rk3576-pcie-hardware-design/)
16. [RK3576 Matériel SATA : partage PHY, couplage et alimentation du lecteur](/fr/articles/rk3576-sata-hardware-design/)
17. [RK3576 matériel de la caméra : regroupement CSI, modes DCPHY et séquençage d'alimentation](/fr/articles/rk3576-camera-hardware-design/)
18. [RK3576 Matériel d'affichage : MIPI, RVB, rétroéclairage et puissance tactile](/fr/articles/rk3576-display-panel-hardware/)
19. [RK3576 Matériel HDMI : FRL/TMDS, niveaux DDC et protection](/fr/articles/rk3576-hdmi-hardware-design/)
20. [Conception RK3576 DP/eDP : allocation PHY, écarts AUX et couplage](/fr/articles/rk3576-dp-edp-hardware-design/)
21. [RK3576 matériel audio : SAI, PDM, ASRC et disposition du microphone](/fr/articles/rk3576-audio-hardware-design/)
22. [RK3576 Matériel Ethernet : délai RGMII, horloges PHY et protection](/fr/articles/rk3576-gmac-hardware-design/)
23. [RK3576 GPIO et SARADC : domaines de tension, back-power et détection de clé](/fr/articles/rk3576-gpio-saradc-hardware/)
24. [RK3576 interfaces de contrôle : UART, I2C/I3C, SPI, CAN et PWM](/fr/articles/rk3576-industrial-control-interfaces/)
25. [RK3576 FlexBus et DSMC : FPGA, PSRAM et routage parallèle](/fr/articles/rk3576-flexbus-dsmc-hardware/)
26. [RK3576 Empilement et sortance de PCB : six/huit couches et BGA à pas mixte](/fr/articles/rk3576-pcb-stackup-fanout/)
27. [RK3576 interfaces haut débit : impédance, chemins de retour, stubs et revue des canaux](/fr/articles/rk3576-high-speed-interface-design/)
28. [PCB d'alimentation RK3576 et PDN : RK806S-5, boucles de rétroaction et de courant élevé](/fr/articles/rk3576-power-pcb-pdn-design/)
29. [RK3576 conception thermique : résistance thermique, conduction PCB et charges soutenues](/fr/articles/rk3576-thermal-hardware-design/)
30. [RK3576 ESD et EMI : décharge du connecteur, réinitialisation de l'immunité et revue de production](/fr/articles/rk3576-esd-emi-reliability-design/)
