---
title: 'RK3576 et RK806S-5: sélection des PMIC, broches de commande et rétroaction'
description: Le même paquet ne garantit pas le même comportement de démarrage. RK806S-5 a un séquençage fixe pour RK3576 et ne peut pas être simplement remplacé par RK806-2. Confirmer la partie exacte, la configuration OTP et le circuit de référence avant d'examiner les composants externes.
excerpt: Le même paquet ne garantit pas le même comportement de démarrage. RK806S-5 a un séquençage fixe pour RK3576 et ne peut pas être simplement remplacé par RK806-2. Confirmer la partie exacte, la configuration OTP et le circuit de référence avant d'examiner les composants externes.
translation_key: rk3576-rk806s5-pmic-design
slug: rk3576-rk806s5-pmic-design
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
image: /assets/rk3576-hardware-series/rk3576-en-p72.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# RK3576 et RK806S-5: sélection des PMIC, broches de commande et rétroaction

Le même paquet ne garantit pas le même comportement de démarrage. RK806S-5 a un séquençage fixe pour RK3576 et ne peut pas être simplement remplacé par RK806-2. Confirmer la partie exacte, la configuration OTP et le circuit de référence avant d'examiner les composants externes.

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.2.3–2.2.4

## Voies de communication et voies d'entrée {#communication-and-input-rails}

La référence utilise I2C avec CS connecté à VCCA au démarrage. VCCA (Pin21) doit être l'alimentation la plus élevée, ou au-dessus de Vmax −0.3V, et monter avant ou avec les autres entrées. PLDO6 fournit des IO de communication et doit correspondre au domaine AP. La plage d'entrées de PMIC de 2.7–5.5V ne remplace pas les conditions de démarrage : la description VDC nécessite également une VCCA/VCC1/VCC2 supérieure à 3.0V.

## La commande de puissance et la remise à zéro sont ensemble {#power-control-and-reset-belong-together}

Le seuil de VDC est 0.8V; la recommandation de conception est supérieure à 1V et ne dépasse pas VCCA. Le maintenir haut peut empêcher l'arrêt normal; valider le circuit de démarrage automatique RC source. PWRON a environ 45k-. par défaut à 20ms bas pour le démarrage et 6s pour l'arrêt forcé, configurable au 6/8/10/12s. Après la hausse de EXT_EN, VCCA/VCC1/VCC2 doit dépasser 3V dans 100ms. Conserver la capacité totale de RESETB ≤0,3μF.

## Rétroaction et divergence de source non résolue {#feedback-and-an-unresolved-source-discrepancy}

La sélection FB contre VOUT dépend du BUCK et du OTP; ne reconnectez pas tous les canaux de manière uniforme. L'exemple de diviseur externe est Vout=(R1/R2+1)×0.5V, avec des résistances de 10k-. La figure 2-49 montre 0,22μH pour BUCK1–4 alors que la prose indique 0,24μH. Les deux sont conservés ici; résoudre la sélection en utilisant la référence actuelle BOM, les spécifications du CMI et la confirmation du fournisseur. La rétroaction sur les COT exige une présentation conjointe et un examen des ondulations.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Valeur ou montant net | Note de réexamen |
| --- | --- | --- |
| Entrée/emballage | 2.7–5.5V; QFN68 7×7mm | Spécification de la puce, pas d'entrée de carte |
| Evaluations de la taille du bâtiment | 1:6.5A; 2–4:5A; 5–10:3A | La puissance maximale n'est pas maintenue |
| Interface par défaut | I2C / CS→VCCA | Correspond aux niveaux OTP, AP et configuration de démarrage |

## Circuits et figures de référence {#reference-circuits-and-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 référence de conception-guide · 2-49](/assets/rk3576-hardware-series/rk3576-en-p72.webp)](/assets/rk3576-hardware-series/rk3576-en-p72.webp)

Original anglais · PDF 72 · 2-49

[![RK3576 référence de conception-guide · 2-50](/assets/rk3576-hardware-series/rk3576-en-p73.webp)](/assets/rk3576-hardware-series/rk3576-en-p73.webp)

Original anglais · PDF 73 · 2-50

## Produits ArmSoM et trajectoire de développement {#armsom-products-and-development-path}

CM5 apporte le calcul intégré à un support personnalisé; Sige5 prend en charge l'évaluation initiale Linux et périphérique. La capacité d'interface SoC ne signifie pas que les deux produits l'exposent. Vérifiez les connecteurs, la révision du tableau et l'image du système avant d'acheter ou de mettre en page.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Ordre de lecture des séries {#series-reading-order}

- [Série de conception matérielle RK3576: du système minimum au DDR et à l'USB](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 système minimum : de l'examen schématique au premier démarrage répétable](/fr/articles/rk3576-hardware-bringup/)
- [RK3576 horloges de conception: 24MHz cristal, 32kHz horloges de garde et périphériques](/fr/articles/rk3576-clock-circuit-design/)
- [Conception de réinitialisation RK3576 : NPOR, RK806S-5, chien de garde et arrêt thermique](/fr/articles/rk3576-reset-watchdog-design/)
- [RK3576 conception de démarrage et de débogage : straps, Maskrom, UART et JTAG](/fr/articles/rk3576-boot-debug-design/)
- [RK3576 rails et découplage : planification des approvisionnements CPU, GPU, NPU et LOGIC](/fr/articles/rk3576-power-domain-design/)
- [RK3576 séquençage de l'alimentation et veille : réinitialisation, rails et chemins de réveil conservés](/fr/articles/rk3576-power-sequencing-standby/)
- [Circuits DDR RK3576 et alimentation : LPDDR4, LPDDR4X et LPDDR5](/fr/articles/rk3576-ddr-circuit-power/)
- [RK3576 Routage PCB DDR : impédance, longueur, chemins de retour et PDN](/fr/articles/rk3576-ddr-pcb-routing/)
- [RK3576 Supplément matériel USB et Type-C : multiplexage, récupération et protection](/fr/articles/168-rockchip-rk3576-usb/)
