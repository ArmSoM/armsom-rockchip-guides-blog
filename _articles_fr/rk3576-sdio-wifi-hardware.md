---
title: 'Cartes SD RK3576 et Wi-Fi SDIO : commutation de tension, alimentation et mise en page RF'
description: 'Cartes SD RK3576 et Wi-Fi SDIO : commutation de tension, alimentation et mise en page RF. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'Cartes SD RK3576 et Wi-Fi SDIO : commutation de tension, alimentation et mise en page RF. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-sdio-wifi-hardware
slug: rk3576-sdio-wifi-hardware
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p82.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# Cartes SD RK3576 et Wi-Fi SDIO : commutation de tension, alimentation et mise en page RF

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.1; PCB SDMMC/SDIO; §3.5.25

## SDMMC0, compatible avec le démarrage, séparément de SDMMC1 {#separate-boot-capable-sdmmc0-from-sdmmc1}

Les deux contrôleurs prennent en charge les horloges SDIO 3.0/MMC 4.51 et SDR104 à quatre bits jusqu'à 200MHz. SDMMC0 utilise VCCIO1 et peut démarrer; SDMMC1 utilise VCCIO3 ou VCCIO4 et n'est pas un port de démarrage équivalent. L'approvisionnement en cartes reste à 3.3V. Négocié SD 3.0 change la tension d'IO, pas la fourniture de carte à 1.8V.

## Interrupteur et insertion de puissance {#power-switching-and-insertion}

La référence utilise 22 . sur D/CMD/CLK et 100 . sur DETN; la capacité de protection SD 3.0 doit être inférieure à 1 pF. L'analyse de démarrage soulève GPIO0_B6/PWREN, donc utilisez un contrôle de charge non inversé et fournir la décharge pour la réinsertion. DETN peut devenir une impédance élevée en faible puissance; déterminer si son arrachement externe nécessite une alimentation toujours en marche pour le sillage prévu.

## Wi-Fi a également besoin de la validation RF et du courant de pointe {#wi-fi-also-needs-rf-and-peak-current-validation}

Module de correspondance VDDIO, tension de l'horloge 32.768kHz et direction UART/PCM. Gardez le module loin des inducteurs de DDR, HDMI et de puissance. Route RF à 50 Écus sans branches et composants correspondants de réserve; l'antenne est libre après son fournisseur. Les fournitures de taille pour le courant de pointe réel du module, pas le courant moyen. Faites l'exercice Wi-Fi aux côtés des périphériques rapides à proximité et enregistrez le débit, les pertes, les déconnexions et le droop d'approvisionnement.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| SD Z | 50Ω ±10% |
| CLK -DONNEES | <120mil |
| Longueur du tracé | <4pouces |
| RF Z | 50Ω ±10% |
| SD3 ESD | <1pF |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Cartes SD RK3576 et Wi-Fi SDIO : commutation de tension, alimentation et mise en page RF · 2-57](/assets/rk3576-hardware-series-2/rk3576-en-p82.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p82.webp)

Original anglais · PDF 82 · 2-57

[![Cartes SD RK3576 et Wi-Fi SDIO : commutation de tension, alimentation et mise en page RF · 3-145](/assets/rk3576-hardware-series-2/rk3576-en-p250.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p250.webp)

Original anglais · PDF 250 · 3-145

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 Matériel de démarrage FSPI : NOR/NAND, valeurs par défaut de tension et de sélection de puce](/fr/articles/rk3576-fspi-boot-hardware/)
- [RK3576 Conception PCIe : mode complexe racine, PHY partagés et alimentation des points de terminaison](/fr/articles/rk3576-pcie-hardware-design/)
