---
title: 'Lecture du rapport de test matériel RK3588 : puissance, DDR et validation d''interface'
description: Transformez les 23 groupes de test du rapport des fournisseurs RK3588 en un plan d'examen et de mesure pour les projets AIM7, Sige7 et LM7.
excerpt: Transformez les 23 groupes de test du rapport des fournisseurs RK3588 en un plan d'examen et de mesure pour les projets AIM7, Sige7 et LM7.
translation_key: rk3588-hardware-test-report
slug: rk3588-hardware-test-report
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- conception matérielle
- ArmSoM
image: /assets/localized/figures/en/61b2f9c8eb7249aa504e.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Ce guide axé sur les tâches explique la source avec les spécifications clés, les limitations et les chiffres originaux. Il ne s'agit pas d'une traduction page par page ou d'un manuel complet de pin/registrer. Les exemples de fournisseurs ne sont pas des mesures ArmSoM. Vérifiez la révision de la carte, schématique, SDK/BSP, noyau et les pilotes avant de les appliquer; aucune nouvelle validation matérielle n'a été effectuée pour cet article.

**Source principale:** `RK3588_HW_Test_Report_Summary V1.3_20230215.pdf` · PDF 51 pages.

## Une méthode de référence, pas l'approbation de votre conseil {#a-reference-method-not-approval-for-your-board}

Le rapport de 51 pages contient 23 groupes couvrant la puissance, DDR, stockage, vidéo, réseau et audio. Il aide à définir les mesures, à maintenir les conditions et à étudier le comportement marginal. AIM7, Sige7 et LM7 sont des produits RK3588 documentés, mais différents cartes porteuses, interfaces, refroidissement et fournitures ont besoin de leurs propres résultats.

Le nom du fichier indique V1.3_20230215, tandis que la couverture dit toujours V1.2_20220829. Le tableau de révision ajoute V1.3 et une mise à jour RGMII à la p. 44. Ce guide suit le fichier réel et conserve cette divergence de version.

## Organiser les 23 groupes {#organize-the-23-groups}

| Numéros de sources | Groupes d'essai | Conditions et éléments de preuve à conserver |
| --- | --- | --- |
| 01–03 | Alimentation en circuit, séquence de puissance, consommation | Charge, environnement, rails, points d'essai, sondes, déclencheurs et limite de mesure |
| 04–06 | LPDDR4, LPDDR5, eMMC | Dispositif/BOM, initialisation DDR, fréquence, température, timing et E/S durables |
| 07–09 | PCIe3.0, PCIe2.0, SATA3.0 | Mode de liaison, voies, câbles/adaptateurs, forme des yeux/ondes et circulation soutenue |
| 10–12 | HDMI TX, type C DP, eDP | Mode de sortie, voies, affichage/charge, connecteurs et appareils |
| 13–16 | MIP D/C PHY, MIPI DPHY, USB3.0, USB2.0 | Vitesse, direction, mode, charge, câble et point d'essai |
| 17–20 | RGMII, SDMMC, SPDIF, UART | Tension, fréquence, direction, chronométrage et conditions d'erreur |
| 21–23 | I2S, PDM, I2C | Horloge, débit d'échantillon/bus, charge, tractions et bords |

Commencez par la puissance et le démarrage, puis la stabilité de la mémoire, les interfaces individuelles et enfin les limites de charge et de température simultanées. L'accès à un bureau, l'établissement d'un lien réseau ou la lecture d'une vidéo ne couvrent pas ce plan.



[![Essai et conditions de livraison du fournisseur](/assets/localized/figures/en/61b2f9c8eb7249aa504e.webp)](/assets/localized/figures/en/61b2f9c8eb7249aa504e.webp)

*Vendeur - test et conditions de livraison — chiffre original chinois; aucun chiffre correspondant anglais n'a été trouvé dans ce lot. `RK3588_HW_Test_Report_Summary V1.3_20230215.pdf`, PDF p. 6.*



## Les mesures de ripelle nécessitent une configuration définie {#ripple-measurements-require-a-defined-setup}

Page 6 utilise un RK3588 EVB, 24°C ambiante, maximum TSADC 75°C et Antutu 8.4.3/contrassapptest. Il enregistre également la persistance, 50 , et la bande passante désactivée limite. Ces paramètres décrivent cette configuration de mesure, et non une méthode de connexion universelle. Avant d'utiliser une entrée 50-., vérifier que la sonde et l'accouplement ne chargent pas le rail de manière inappropriée.

Enregistrez la longueur du plomb au sol, le point d'essai, la bande passante, l'onduleur de crête à crête, la tension moyenne et les répétitions. Les charges d'arrêt et d'éclatement peuvent produire des résultats différents. Une capture d'écran sans conditions de charge est difficile à reproduire.



[![Exemple de séquence de puissance de la NVR DEMO RK3588](/assets/hardware-reference-20261110/rk3588-test-p07.webp)](/assets/hardware-reference-20261110/rk3588-test-p07.webp)

*RK3588 NVR DEMO exemple de séquence de puissance — Chiffre chinois original; aucune figure anglaise correspondante n'a été trouvée dans ce lot. `RK3588_HW_Test_Report_Summary V1.3_20230215.pdf`, PDF p. 7.*



## Le démarrage réussi n'établit pas le séquençage correct {#successful-boot-does-not-establish-correct-sequencing}

La p. 7 exemple de séquence utilise un RK3588 NVR DEMO avec un RK806-1. Cartez ces signaux sur votre arbre de puissance, activez, réinitialisez et référez-vous. Vérifiez le démarrage à froid, redémarrage rapide, sous-tension et suppression lente de la puissance. Les retards par exemple ne sont pas des chronométrages AIM7, Sige7 ou LM7 par défaut.

La p. 12 Le résumé de la consommation se réfère séparément à `RK3588 Power Consumption Test Report V1.1_20220829_CN`. Le présent article ne tire pas une cote d'adaptation de la carte de ce résumé seulement. Le courant périphérique de démarrage, la perte de conversion et le refroidissement font partie du budget.

## Accepter séparément la fonction, la qualité et la stabilité du signal {#accept-function-signal-quality-and-stability-separately}

Le dénombrement des appareils ne démontre qu'une partie d'un lien de travail. Pour PCIe/SATA/USB, vérifiez le taux négocié, les déclassements, les erreurs et le débit après stabilisation thermique. Pour les affichages, vérifiez le format du pixel, le taux de rafraîchissement, le jitter et le récepteur. Les résultats du DDR doivent identifier la mémoire, le routage et l'initialisation réelles.

Les appareils et les modes d'interface LPDDR4/LPDDR5 testés n'impliquent pas des pièces identiques dans chaque produit ArmSoM. Une modification de mémoire, de support, de connecteur ou de câble nécessite une réévaluation des tests affectés; les anciennes captures d'écran ne peuvent pas qualifier de nouveau matériel.



[![Tableau d'essai et note de la MRII originale](/assets/hardware-reference-20261110/rk3588-test-p44.webp)](/assets/hardware-reference-20261110/rk3588-test-p44.webp)

*Tableau d'essai original RGMII et note - Figure originale chinoise; aucun chiffre correspondant en anglais n'a été trouvé dans ce lot. `RK3588_HW_Test_Report_Summary V1.3_20230215.pdf`, PDF p. 44.*



## RGMII illustre la propriété du signal {#rgmii-illustrates-signal-ownership}

La page 44 identifie `tR_RXC/tF_RXC` comme étant originaire de la RTL8211 PHY externe. Cela distingue la source du signal; cela ne justifie pas d'ignorer l'horloge arrivant au SoC pendant la validation du système. Identifier l'émetteur, le récepteur, la configuration du retard et le point de sonde avant d'attribuer une défaillance de chronométrage.

## Preuve minimale pour un dossier d'essai utile {#minimum-evidence-for-a-useful-test-record}

Gardez la révision de bord/porteur, BOM, image/kernel, température ambiante, équipement/étalonnage, diagramme de connexion, charge, base d'acceptation, résultats bruts et conclusion de nouveau test. Des références de fournisseurs séparées, des cibles de projet et des mesures sur votre carte. Ajouter des étapes reproductibles à chaque échec.

Sige7 peut fournir un point de départ pour l'évaluation de l'application/périphérique. Les projets AIM7 ou LM7 doivent inclure leur support, leurs connexions et leur refroidissement dans le même enregistrement. Le choix du produit suit la forme et les interfaces du système, et non l'existence de ce rapport de fournisseur.


## Produits et ressources de développement {#products-and-development-resources}

- **AIM7** — [Produit](https://www.armsom.org/aim7) · [Documentation](https://docs.armsom.org/armsom-aim7)
- **Sige7** — [Produit](https://www.armsom.org/sige7) · [Documentation](https://docs.armsom.org/armsom-sige7)
- **LM7** — [Produit](https://www.armsom.org/lm7) · [Documentation](https://docs.armsom.org/armsom-lm7)


## Pour en savoir plus {#further-reading}

- [RK3588 NVR reference design](/fr/articles/rk3588-nvr-reference-design/)
- [Processus de production et liste de contrôle](/fr/articles/rockchip-hardware-production-checklist/)
