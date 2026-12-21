---
title: 'Affichages et caméras RK3572: HDMI, eDP, MIPI et correspondance de tension'
description: RK3572 Voies CSI, puissance de la caméra, multiplexage HDMI/eDP, traduction de niveau, contrôle de panneau et contrôles PCB.
excerpt: RK3572 Voies CSI, puissance de la caméra, multiplexage HDMI/eDP, traduction de niveau, contrôle de panneau et contrôles PCB.
translation_key: rk3572-display-camera-design
slug: rk3572-display-camera-design
lang: fr
author: Rédaction ArmSoM
category: production
products: []
tags:
- RK3572
- conception matérielle
- ArmSoM
date: '2026-11-19'
last_modified_at: '2026-12-01'
image: /assets/rk3572-hardware-20261119/guide-en-2-98.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## Applicabilité {#applicability}

Ce guide prend en charge la conception et l'évaluation de panneaux RK3572 pour le projet ArmSoM Zero5. Il utilise le guide de conception du matériel RK3572 V1.1 et le paquet matériel fourni. Les interfaces SoC ne sont pas nécessairement exposées sur une carte. Les configurations finales Zero5, les systèmes d'exploitation et les versions du noyau doivent être vérifiés en fonction de la documentation pour la révision matérielle spécifique. Aucune mesure matérielle ArmSoM n'a été effectuée pour cet article.

L'affichage et la conception de la caméra RK3572 commencent par le débit du pixel, les chemins VOP/ISP, le multiplexage PHY et les niveaux de tension. Un connecteur qui s'adapte physiquement ne permet pas d'établir la résolution, le taux de trame, la voie, la séquence de puissance ou la compatibilité du pilote. Les entrées et sorties de la caméra sont examinées séparément ci-dessous pour prendre en charge les vérifications schématiques.

## 1. Deux groupes CSI à quatre voies et modes de répartition {#1-two-four-lane-csi-groups-and-split-modes}

RK3572 fournit deux groupes MIPI D-PHY CSI RX, D-PHY 1.2 à 2,5 Gbit/s/lane. Chaque groupe à quatre voies peut se diviser en deux interfaces à deux voies telles que tracées, chacune avec sa paire d'horloges correspondante. Cela ne permet pas d'attribuer arbitrairement quatre voies de données à quatre capteurs.

| Ressources de données | Interface de partage |
|---|---|
| CSI0 D0/D1 | CSI0 D0/D1 + CLK0 |
| CSI0 D2/D3 | CSI1 D0/D1 + CLK1 |
| CSI2 D0/D1 | CSI2 D0/D1 + CLK2 |
| CSI2 D2/D3 | CSI3 D0/D1 + CLK3 |

[![Répartition des voies CSI0/CSI1](/assets/rk3572-hardware-20261119/guide-en-2-95.webp)](/assets/rk3572-hardware-20261119/guide-en-2-95.webp)

*CSI0/CSI1 répartition des voies*

[![Répartition des voies CSI2/CSI3](/assets/rk3572-hardware-20261119/guide-en-2-96.webp)](/assets/rk3572-hardware-20261119/guide-en-2-96.webp)

*CSI2/CSI3 répartition des voies*

## 2. Puissance du capteur, MCLK et I2C {#2-sensor-power-mclk-and-i2c}

La référence de la caméra utilise des rails 1.8 V, 1.2 V et 2.8 V, mais un capteur peut nécessiter 1.5 V ou 1.8 V DVDD; sa feuille de données contrôle ce choix. Évaluer le DC/DC pour un rail de base supérieur à 100 mA. Correspondez à DOVDD aux niveaux SoC VCCIO2/VCCIO4 et I2C. Deux capteurs avec la même adresse I2C ont besoin d'autobus séparés ou d'un système de gestion d'adresses validé.

Séparer le 2.8 V d'une puissance analogique ou l'isoler avec une perle ferrite, en plaçant le découplage près du connecteur. Les valeurs par défaut de PWDN et RESET doivent empêcher le démarrage involontaire; le condensateur RESET de référence est 100 nF. Confirmer la fréquence, le niveau et la séquence d'alimentation du module sélectionné. La séquence guide , n'est pas universelle à toutes les caméras.

## 3. Largeurs d'entrée parallèles et commande des données {#3-parallel-input-widths-and-data-ordering}

CIF supporte BT.601 RAW 8/10/12-bit et 8-bit YCbCr422, BT.656 8-bit et BT.1120 16-bit câblage. Un alignement faible utilise des données[0:n−1], des données d'alignement élevé[16−n:15]. Match BT.1120 Y/C commande à la source; la largeur égale du bus ne garantit pas la commande par octet. La référence utilise 22 Φ près de la source pour l'entrée d'horloge et près de la SoC pour la sortie d'horloge; valider l'amortissement et ESD sur les liaisons de bord à bord.

## 4. Sorties VOP et multiplexage HDMI/eDP {#4-vop-outputs-and-hdmiedp-multiplexing}

[![VOP et carte d'interface](/assets/rk3572-hardware-20261119/guide-en-2-98.webp)](/assets/rk3572-hardware-20261119/guide-en-2-98.webp)

*VOP et carte d'interface avec l'affichage*

HDMI et eDP partagent un PHY Combo et ne sont pas deux sorties simultanées indépendantes. La fiche technique V1.1 spécifie VideoPort1 comme étant 2048×1080@60, 8 bits, tandis que le guide matériel donne un exemple de 2560×1600@60 seconde diffusion. Cette divergence empêche de promettre que la combinaison due-display maximale soit possible. Vérifiez séparément la bande passante des liens, les limites VOP et les modes BSP. Ces interfaces n'établissent pas non plus le mode Alt DP Type-C.

## 5. HDMI: REXT, couplage et biais TMDS {#5-hdmi-rext-coupling-and-tmds-bias}

[![Résistance de référence REXT HDMI](/assets/rk3572-hardware-20261119/guide-en-2-100.webp)](/assets/rk3572-hardware-20261119/guide-en-2-100.webp)

*Résistance de référence REXT HDMI*

[![Raccord différentiel HDMI](/assets/rk3572-hardware-20261119/guide-en-2-101.webp)](/assets/rk3572-hardware-20261119/guide-en-2-101.webp)

*Causes différentielles de l'IMDTS*

[![Circuit de biais et de commutation TMDS](/assets/rk3572-hardware-20261119/guide-en-2-102.webp)](/assets/rk3572-hardware-20261119/guide-en-2-102.webp)

* Circuit de biais et de commutation de la MTD*

Utilisez 8,2 k., 1 % de REXT à la terre près des condensateurs SoC et 220 nF de série, de préférence 0201, sur les canaux différentiels. Les appareils MOS contrôlent le réseau de biais TMDS 590 ↓, avec différents états pour FRL et TMDS. Une connexion particulière RK628F TMDS ne remplace pas une conception générale de connecteur HDMI externe, qui nécessite également des contrôles de fuite et de conformité hors-état. Les modes de protocole FRL énumérés dans le guide ne sont pas la preuve que ce SoC supporte chaque mode; suivez la limite RK3572 PHY et BSP.

## 6. Correspondance de tension HDMI-pin {#6-hdmi-control-pin-voltage-matching}

[![Référence de l'isolement CCE](/assets/rk3572-hardware-20261119/guide-en-2-107.webp)](/assets/rk3572-hardware-20261119/guide-en-2-107.webp)

*Référence de la CCE pour l'isolement*

[![Traduction au niveau DDC](/assets/rk3572-hardware-20261119/guide-en-2-108.webp)](/assets/rk3572-hardware-20261119/guide-en-2-108.webp)

* Traduction au niveau du CDD*

Correspondez HPD au domaine VCCIO6 ou PMUIO1 sélectionné. La CEC utilise 3.3 V et une traction de 27 k.; les fuites et la capacité de sortie de l'isolant-MOS affectent les formes de veille et d'onde. Le DDC externe est le 5 V, qui ne rend pas les broches SoC tolérantes 5 V : conservez le traducteur de niveau de référence et vérifiez la fuite inverse des dispositifs tels que D5601. La broche HDMI 18 nécessite un découplage de 4,8–5.3 V avec la référence 1 μF. Vérifiez la capacité ESD à ≤0.2 pF pour les signaux rapides et ≤1 pF pour les autres lignes.

## 7. eDP, DSI et contrôle de panneau {#7-edp-dsi-and-panel-control}

[![Raccordement à courant alternatif à liaison principale eDP](/assets/rk3572-hardware-20261119/guide-en-2-110.webp)](/assets/rk3572-hardware-20261119/guide-en-2-110.webp)

*Raccordement secteur eDP à liaison principale*

[![Connexion de référence eDP AUX](/assets/rk3572-hardware-20261119/guide-en-2-111.webp)](/assets/rk3572-hardware-20261119/guide-en-2-111.webp)

*eDP connection de référence aux AUX*

eDP 1.3 supporte les voies 1/2/4 à 1,62/2,7/5,4 Gbit/s, avec 1 Mbit/s AUX; ne pas échanger arbitrairement les voies. La section de circuit spécifie 100 nF pour la liaison principale et AUX, avec des retraits optionnels de 100 k. AuxP et AUXN vers 3.3 V comme le requiert le panneau. La section PCB énumère plutôt le couplage 220 nF. Ce conflit 100/220 nF est conservé, et non résolu silencieusement; confirmez les dernières directives du fournisseur et les exigences du panneau avant la fabrication.

MIPI DSI fournit quatre voies de sortie; initialisation, fournitures, RESET et rétroéclairage suivent le panneau sélectionné. Utilisez des résistances à 1% rétroéclairage et des retraits par défaut sur EN/PWM pour éviter les flashs de démarrage. Vérifiez la tension de traction et l'adresse de contact-I2C séparément. Les modes d'affichage parallèles RGB, BT.1120 et MCU nécessitent leur OIMUX sélectionné et ne peuvent pas partager les broches occupées avec d'autres périphériques. Ne présumez pas que vous avez relu sur l'interface d'affichage MCU.

## 8. Contraintes imposées par les PCB et acceptation du système {#8-pcb-constraints-and-system-acceptance}

| Article | MIPI | HDMI | eDP |
|---|---|---|---|
| Impédance différentielle | 100 Ω ±10% | 100 Ω ±10% | 90 Ω ±10% |
| Poignée intra-paire | <1 ps/ 6 mil | <1 ps/ 6 mil | <1 ps/ 6 mil |
| Longueur | <6 en | <4 en | <6 en |
| Voies de signalisation | ≤4 | Éviter autant que possible | ≤2 |
| Espacement des paires | ≥ 4W; min 3W | ≥7W | ≥4W |

Vérifiez séparément l'angle de l'horloge à l'échelle des données MIPI à <2 ps/12 mil et l'intervalle entre les paires HDMI à <80 ps/480 mil. Il s'agit de contraintes de routage source, et non de facteurs de conversion de temps à longueur universels. Tester la résolution de la cible, le taux d'image, la profondeur de couleur, la prise chaude, la récupération de l'écran blanc, le rétroéclairage, le toucher, la perte de cadre de caméra et les charges simultanées. Enregistrer les résultats à flux unique et multi-stream avec les câbles, les modèles de panneaux/capteurs et BSP. Un affichage de travail ne valide pas chaque combinaison.

## Produits ArmSoM et prochaines étapes {#armsom-products-and-next-steps}

Pour un produit compact RK3572, commencez par le plan de facteur de forme zéro ArmSoM. Vous trouverez la liste des interfaces d'affichage, de stockage, de réseau et de puissance dont vous avez besoin. L'article de planification n'est pas une spécification de modèle publiée ou un schéma final. Utilisez le catalogue officiel des produits et Docs lors de la sélection d'une plateforme disponible et de la vérification de ses interfaces.

- [RK3572 / ArmSoM Zero product plan](/fr/articles/rockchip-rk3572-armsom-zero-preview/)
- [ArmSoM](https://www.armsom.org/category/all-products) · [ArmSoM Docs](https://docs.armsom.org/)

## Chemin de lecture dans cette série {#reading-path-through-this-series}

- [RK3572 fiche technique V1.1: spécifications, interfaces et modifications de révision](/fr/articles/rk3572-datasheet-v10/)
- [RK3572 conception matérielle: de la sélection de référence à la validation de premier plan](/fr/articles/rk3572-hardware-design-series/)
- [Système minimum RK3572 : horloge 24 MHz, réinitialisation, démarrage et up UART](/fr/articles/rk3572-minimum-system-bringup/)
- [RK3572 : domaines, options RK806-5 et double-PMIC](/fr/articles/rk3572-power-domains-pmic/)
- [Conception de la DDR RK3572: circuits LPDDR4X et LPDDR5 et contraintes en matière de PCB](/fr/articles/rk3572-ddr-circuit-pcb/)
- [Configuration DDRBIN RK3572 : modèles, sélection ADC et profils multiples](/fr/articles/rk3572-ddrbin-adc-configuration/)
- [RK3572 stockage et démarrage: câblage et alimentation eMMC, UFS et FSPI](/fr/articles/rk3572-storage-boot-design/)
- [RK3572 USB et Type-C: programmation, rôles et détection de puissance](/fr/articles/rk3572-usb-typec-power-design/)
- [RK3572 PCIe et SATA: multiplexage, horloges et routage Combo PHY](/fr/articles/rk3572-high-speed-interface-design/)
- [RK3572 affiche et caméras: HDMI, eDP, MIPI et correspondance de tension](/fr/articles/rk3572-display-camera-design/)
