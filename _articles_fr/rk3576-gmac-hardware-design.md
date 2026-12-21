---
title: 'Matériel Ethernet RK3576: retard RGMII, horloges PHY et protection'
description: 'Matériel Ethernet RK3576 : retard RGMII, horloges PHY et protection. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'Matériel Ethernet RK3576 : retard RGMII, horloges PHY et protection. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-gmac-hardware-design
slug: rk3576-gmac-hardware-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p149.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# Matériel Ethernet RK3576: retard RGMII, horloges PHY et protection

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.10

## La MAC nécessite un PHY externe {#the-mac-requires-an-external-phy}

Deux GCAC se connectent aux RGMII 10/100/1000Mbps ou RMII 10/100Mbps PHYs. GMAC0 M0/M1 utilise VCCIO5/VCCIO4; GMAC1 M0/M1 utilise VCCIO4/VCCIO3. Sélectionnez un groupe de mux complet par interface. Le guide préfère 1.8V pour la qualité du signal, à condition que le PHY le supporte.

## Réglez la direction et le délai de l'horloge une fois {#set-clock-direction-and-delay-once}

RMII 50MHz peut provenir de MAC ou PHY, correspondant au schéma; les deux ne doivent pas le conduire. La référence RGMII attribue le timing TX à MAC et RX à PHY; RTL8211F/FI permet un retard de 2ns RXCLK. Revérifier les retards internes et l'arborescence des appareils après avoir changé de PHY pour éviter un double retard. Réserve TX 0. - à SoC, utilisez RX 22. - à PHY et MDIO 1,5–1,8k.

## Le design côté connecteur est également important {#connector-side-design-also-matters}

Le guide spécifie 3.3V pour la réinitialisation RTL8211F/FI avec 100nF à proximité; ne pas déduire de tension de réinitialisation de 1.8V RGMII. Suivez le fournisseur PHY pour les robinets centraux du transformateur et vérifiez la cartographie des broches RJ45 pour l'orientation des serrures. Vitesses de test, ports concurrents, câbles longs, redémarrage et réveil, compte des erreurs de paquets plutôt que seulement regarder les LEDs de lien.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Référence RMII | 50MHz |
| Exemple de cristal PHY | 25MHz, ±20ppm |
| Déploiement de MDIO | 1.5–1.8kΩ |
| Série RX | 22 - à PHY |
| Exemple de retard RTL8211F/FI RX | 2ns |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Matériel Ethernet RK3576 : délai RGMII, horloges PHY et protection · 2-144](/assets/rk3576-hardware-series-2/rk3576-en-p149.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p149.webp)

Original anglais · PDF 149 · 2-144

[![Matériel Ethernet RK3576 : retard RGMII, horloges PHY et protection · 2-149](/assets/rk3576-hardware-series-2/rk3576-en-p151.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p151.webp)

Original anglais · PDF 151 · 2-149

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 matériel audio : SAI, PDM, ASRC et disposition du microphone](/fr/articles/rk3576-audio-hardware-design/)
- [RK3576 GPIO et SARADC : domaines de tension, back-power et détection de clé](/fr/articles/rk3576-gpio-saradc-hardware/)
