---
title: 'Puissance et DDR RK3308: rails, variantes de secours et S'
description: 'Puissance et DDR RK3308: rails, variantes de secours et S. Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.'
excerpt: Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
translation_key: rk3308-power-ddr-hardware-design
slug: rk3308-power-ddr-hardware-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- P2pro
tags:
- RK3308
- conception matérielle
- ArmSoM
image: /assets/localized/figures/en/fd38e082e1b92bb7e1d3.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Puissance et DDR RK3308: rails, variantes de secours et S

Basé sur le guide de conception de matériel RK3308 V1.0 (2018-09-14), avec la note de compatibilité 2023 V1.1 utilisée pour identifier les limites des variantes. P2 Pro utilise RK3308B-S; la référence historique ne remplace pas sa conception de carte. Cet article n'est pas une traduction page par page. Les valeurs de source ne sont pas des mesures ArmSoM. Vérifiez les interfaces réelles, SDK/BSP, noyau et firmware pour la révision du tableau.

**RK3308硬件设计指南_V1.0_20180914.pdf** · §2.1.6; §2.2; compatibilité V1.1

## Le DDR et la puissance dépendent de la variante {#ddr-and-power-depend-on-the-variant}

Le RK3308 d'origine prend en charge DDR3/DDR3L/DDR2/LPDDR2 sur un canal 16bit, jusqu'à 512MB; RK3308G intègre 64MB DDR2. LPDDR2 exige que 1.8V se lève avant ou avec 1.2V. Le guide énumère jusqu'à 800MHz pour DDR3/3L et 533MHz pour DDR2/LPDDR2. Ce sont des références de plate-forme historiques, pas la mémoire installée ou la fréquence DDR de P2 Pro.

## Gardez distincte l'alimentation du processeur et les chemins analogiques des étoiles {#keep-cpu-supply-and-analog-star-paths-distinct}

L'ancienne référence discrète utilise quatre dollars et un OAL. Le CPU VDD_CORE prend en charge DVFS; en remplaçant son argent, le guide recommande 1,5–2A capacité et une référence de rétroaction 0.6V sans changements arbitraires de réseau PWM. VDD_LOG et VDD_1V0 sont couplés à travers une perle, qui n'autorise pas la fusion de puissance CPU. Routez la 3.3V analogique à partir de la source de dollars et la 1.8V analogique à partir de la source LDO à faible bruit en tant que branches étoiles séparées vers le codec, évitant ainsi le courant de charge Wi-Fi dans ces chemins. PMIC_SLEEP sépare les domaines toujours en marche et commutable; ne pas désactiver l'alimentation PLL avec le processeur.

## Examiner les références anciennes en fonction des différences plus récentes {#review-old-references-against-the-newer-differences}

Le schéma RK816-3 2018 nécessite un cristal externe 32.768kHz. Sonde CLK32K : toucher le cristal avec une sonde ordinaire peut arrêter l'oscillation. La note de compatibilité 2023 distingue RK816B-3 pour GF de RK816B-6 pour SMIC S, ainsi que les changements d'alimentation et de force de commande; sélectionner par le suffixe complet. Les anciennes mesures du courant EVB utilisaient la bande passante oscilloscope CPU 1.3GHz, DDR 589MHz, 20MHz et une charge de travail audio/Wi-Fi spécifiée, et non des conditions P2 Pro. Valider le démarrage, les transitions de tension, le bruit audio et le CV, en conservant les conditions de révision et de mesure du tableau.

## RK3308 EVB pic courant et conditions d'essai {#rk3308-evb-peak-current-and-test-conditions}

| Montant net | Tension / V | Courant maximal / mA |
| --- | --- | --- |
| VDD_CORE | 0.95–1.34 | 1055 |
| VDD_LOG | 1.04 | 204 |
| VDD_1V0 | 1.04 | 9.8 |
| VCC_DDR | 1.5 | 289 |
| VCC_1V8 | 1.8 | 83.8 |
| VCC_IO (y compris le WiFi) | 3.3 | 709 |

Source: tableau 2-9, PDF31. Fournisseur RK3308 EVB, CPU jusqu'à 1.3GHz, DDR fixé à 589MHz, bande passante oscilloscope limitée à 20MHz. Les cas incluent le stresstest mémoire et un algorithme de surveillance de six micros avec de la musique en ligne simultanée sur WiFi. La source appelle les données de référence seulement. Ne pas transférer directement le courant de l'ancien VEB, la tension DDR ou la fréquence maximale vers P2 Pro RK3308B-S : d'abord vérifier le composant exact, la conception de puissance, les logiciels et la charge de travail.

## Chiffres de sources et pages de revue {#source-figures-and-review-pages}

Seuls les originaux chinois sont disponibles dans ce lot. Les quatre langues utilisent les mêmes images sources, conservant le contexte des figures; les étiquettes d'images ne sont pas traduites. La prose est modifiable. Les numéros de page sont des pages PDF physiques.

[![Puissance et DDR RK3308 : rails, variantes de veille et de S · PDF 19](/assets/localized/figures/en/fd38e082e1b92bb7e1d3.webp)](/assets/localized/figures/en/fd38e082e1b92bb7e1d3.webp)

PDF 19

[![Puissance et DDR RK3308 : rails, variantes de veille et S · PDF 22](/assets/localized/figures/en/b7d45fe279bbd4fa9d01.webp)](/assets/localized/figures/en/b7d45fe279bbd4fa9d01.webp)

PDF 22

[![RK3308 puissance et DDR: rails, versions de veille et S · PDF 25](/assets/localized/figures/en/f27e8b62b883a0e1fc47.webp)](/assets/localized/figures/en/f27e8b62b883a0e1fc47.webp)

PDF 25

[![RK3308 puissance et DDR: rails, variantes de veille et S · PDF 27](/assets/localized/figures/en/a8f7bbe42a5b601e0abc.webp)](/assets/localized/figures/en/a8f7bbe42a5b601e0abc.webp)

PDF 27

[![RK3308 puissance et DDR: rails, variantes de veille et S · PDF 29](/assets/localized/figures/en/8871130bc5e39bc66653.webp)](/assets/localized/figures/en/8871130bc5e39bc66653.webp)

PDF 29

## Produits ArmSoM et documentation {#armsom-products-and-documentation}

- [ArmSoM P2 Pro](https://www.armsom.org/product-page/p2pro) · [P2 Pro Docs](https://docs.armsom.org/armsom-p2pro)

## Continuer la lecture {#continue-reading}

- [Contenu de la série](/fr/articles/rk3308-hardware-design-series/)
- [Support et stockage RK3308: horloges, FLASH_SEL et récupération](/fr/articles/rk3308-clock-boot-storage-design/)
- [Rayons de microphone RK3308 : analogique, I2S, PDM et loopback](/fr/articles/rk3308-audio-array-hardware-design/)
- [RK3308 périphériques: USB, RMII, affichage et débogage](/fr/articles/rk3308-usb-network-peripheral-design/)
- [RK3308 examen thermique, ESD et de production](/fr/articles/rk3308-thermal-esd-production-design/)
