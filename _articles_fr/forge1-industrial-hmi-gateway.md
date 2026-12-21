---
title: 'ArmSoM Forge1 : développer des passerelles industrielles, HMI et acquisition de données'
description: Utilisez la présentation de l'application RK3506 pour planifier les projets HMI, passerelle, interphone et contrôle Forge1 et CM1, avec vidéo logicielle, AMP, latence et limites de puissance.
excerpt: Utilisez la présentation de l'application RK3506 pour planifier les projets HMI, passerelle, interphone et contrôle Forge1 et CM1, avec vidéo logicielle, AMP, latence et limites de puissance.
translation_key: forge1-industrial-hmi-gateway
slug: forge1-industrial-hmi-gateway
lang: fr
date: '2026-11-02'
last_modified_at: '2026-12-01'
author: ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK3506J
- RK3506B
- CM1
- Forge1
- Rockchip
- ArmSoM
image: /assets/rk3506/forge1.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![Illustration originale — ArmSoM Forge1](/assets/rk3506/forge1.webp)

Le développement industriel commence par faire fonctionner les écrans, les équipements de communication et les logiciels d'application de manière fiable. ArmSoM Forge1 intègre RK3506J avec des interfaces communes pour HMI, passerelles et terminaux d'acquisition. Un produit personnalisé ultérieur peut être évalué autour de CM1.

## Ce que le conseil fournit {#what-the-board-provides}

Forge1 Specifications list 512MB DDR3L, 512MB NAND, double Fast Ethernet, MIPI DSI, USB2.0 Hôte et RS485/CAN ressources dans une carte 92×62mm. Les options de puissance sont DC 12V/1A ou Type-C 5V/2A; suivez le manuel de la carte pour obtenir des détails de connexion.

La description du logiciel énumère Buildroot, Linux 6.1, RT-Thread 4.1, AMP, Preempt-RT/Xenomai et LVGL. Cela décrit les ressources officielles, et non la preuve que chaque image téléchargeable permet tout simultanément. Confirmez l'image, la configuration du noyau et les exemples avant de tester.

## HMI qui sert l'équipement {#hmi-that-serves-the-equipment}

Construisez l'état, les paramètres, l'historique des alarmes et les pages de maintenance. Conduisez-les avec des données réelles sur l'équipement et mesurez la réponse tactile pendant la charge de communication. Découpler l'acquisition du rendu, la taille de mise à jour liée et éviter le décodage d'une grande image ou les écritures fréquentes perturbant l'interaction.

L'intégration d'affichage nécessite le timing des panneaux, des pilotes et un support tactile. Un moteur 2D n'accélère pas automatiquement une bibliothèque d'interface utilisateur ; vérifiez le moteur de rendu et le chemin du pilote.

## Une passerelle entre les périphériques de champ et les réseaux {#a-gateway-between-field-devices-and-networks}

Utilisez RS485 ou CAN pour la communication d'équipement et deux interfaces Ethernet pour les réseaux de terrain et en amont. Modbus et MQTT sont des options logicielles à évaluer, et non des déclarations que tous les protocoles expédient dans l'image de l'usine.

Définir les cycles de scrutin, les délais, les réticulations, les limites de tampon et la déduplication. Vérifier la terminaison, l'échouement, l'isolement, la protection contre les surtensions et les câbles. Les noms d'interface ne remplacent pas la validation complète du système EMC.

## Acquisition traçable {#traceable-acquisition}

Timestamp états, compte et alarmes, avec buffered offline et téléchargement périodique. Précisez le comportement lorsque le temps réseau n'est pas disponible, conservez les versions de configuration et testez une perte de puissance inattendue. Les entrées analogiques, thermocouples ou à haute tension nécessitent des circuits d'acquisition et d'isolation externes appropriés.

## Évaluer le comportement en temps réel {#evaluate-real-time-behaviour}

Linux, les correctifs en temps réel et AMP offrent différentes approches. Le support d'une architecture en temps réel ne garantit pas un temps de réponse dans le pire des cas. Exercer simultanément le réseautage, l'affichage et le stockage, enregistrer la distribution de latence et les valeurs maximales. Décidez si les boucles critiques ont besoin d'un contrôleur indépendant des exigences de chronométrage et de défaillance du système.

## Où Forge1 s'adapte {#where-forge1-fits}

Forge1 convient à une interface de carte précoce et validation d'application; CM1 convient à une carte porteuse personnalisé ultérieur. La gamme de produits -40 à 85°C documentée par la carte ne s'applique pas automatiquement à un produit complet avec un affichage. La page officielle contient les spécifications NAND et le libellé de démarrage eMMC : cette série suit la spécification NAND et laisse la vérification réelle des paramètres de démarrage à la révision livrée.

L'illustration officielle de l'interface marque 92×60mm, tandis que le tableau des spécifications indique 92×62mm. Cette différence est maintenue : utiliser le dessin mécanique révisé livré pour les boîtiers et le montage, et non les dimensions tirées d'une image promotionnelle.

## Prolongez le plan avec la présentation de l'application RK3506 {#extend-the-plan-with-the-rk3506-application-presentation}

Ce supplément utilise le `RK3506 产品应用方案介绍_V1.2.2_20240903(1).pdf` de 34 pages. Sa couverture est datée du 2024.08.29, différente du nom du fichier; les deux identifient le même fichier fourni. Ce qui suit est un guide de projet éditorial, et non une reproduction ArmSoM des références des fournisseurs.

La page 12 distingue RK3506G2, RK3506B et RK3506J. G2 a intégré 128MB DDR3L, tandis que B/J utilise un DDR externe, avec J positionné pour les températures industrielles. Les informations officielles Forge1 et CM1 identifient les connexions RK3506J; les connexions G2 et EVB ne doivent pas être transférées directement à ces produits.



[![Diagramme d'application de RK3506](/assets/hardware-reference-20261110/rk3506-applications-p05.webp)](/assets/hardware-reference-20261110/rk3506-applications-p05.webp)

*RK3506 schéma d'application — Figure originale chinoise; aucune figure anglaise correspondante n'a été trouvée dans ce lot. `RK3506 产品应用方案介绍_V1.2.2_20240903(1).pdf`, PDF p. 5.*



## Transformer six cas d'utilisation en tâches d'ingénierie {#turn-six-use-cases-into-engineering-tasks}

| Demande de financement | Premier objectif mesurable | Travaux d'intégration restants |
| --- | --- | --- |
| Contrôle de l'appareillage | Réglages, alarmes et récupération de configuration après perte de puissance | pilote de panneau, certification, politique de sommeil et de sillage |
| POS portatif | Entrée du code à barres aux côtés de l'interface utilisateur entreprise | Caméra/scanner, gestion de la batterie et exigences de sécurité |
| Construction d'une interphone | Appel audio/vidéo, chemin d'écho et reconnection | Algorithmes audio, caméra, réseau et conception de haut-parleurs |
| Contrôle des PLC | Mesures reproductibles du temps de cycle et des jitters | pilote en temps réel, isolement des tâches, gestion des défaillances et bus de campagne |
| HMI industriel | Toucher, redessiner et acquérir ensemble | Calendrier des réunions, rétroéclairage, immunité d'interférence et budget de l'assurance-chômage |
| Portail industriel | Prise en charge locale, transfert et maintenance à distance | Protocoles, isolement, journaux et mise à jour retour |

Ce sont des directions de développement, pas des applications garanties dans l'image Forge1 par défaut. Forge1 supporte l'évaluation au niveau du plateau; un produit nécessitant des connecteurs, des dimensions ou des interfaces industrielles personnalisées peut alors évaluer un support CM1.



[![Schéma d'application de contrôle RK3506](/assets/localized/figures/en/ad1b1ddeb3a5402b1a4c.webp)](/assets/localized/figures/en/ad1b1ddeb3a5402b1a4c.webp)

*RK3506 diagramme d'application de contrôle — Figure originale chinoise; aucune figure anglaise correspondante n'a été trouvée dans ce lot. `RK3506 产品应用方案介绍_V1.2.2_20240903(1).pdf`, PDF p. 6.*



## Logiciel vidéo et UI partager les ressources CPU {#software-video-and-ui-share-cpu-resources}

Page 19 liste le décodage logiciel H.264/MJPEG à des taux de référence de 720P 30FPS ou 480P 60FPS, montrant explicitement l'utilisation de 90% de deux carottes Cortex-A7. Ce n'est pas une revendication de décodeur dédié à la basse-couverture. Exercer simultanément le décodage, l'échelle, l'interface utilisateur, la communication et l'audio, l'enregistrement du taux de trame et la latence tactile.

La présentation énumère le noyau Linux 6.1, RT-Thread 4.1, LVGL et l'accélération RGA, plus les partitions différentielles OTA, A/B et démarrage rapide. La disponibilité dépend du SDK, de l'image et de la configuration. Sa démonstration --boot en 3 secondes n'est pas une garantie pour une application utilisateur.

## Comparer les résultats en temps réel dans des conditions de correspondance {#compare-real-time-results-under-matching-conditions}



[![Exemple d'allocation des tâches RK3506 AMP](/assets/localized/figures/en/9f4a9aecef9f4b9b8f61.webp)](/assets/localized/figures/en/9f4a9aecef9f4b9b8f61.webp)

*RK3506 exemple d'attribution de tâches AMP — Chiffre original chinois; aucune figure anglaise correspondante n'a été trouvée dans ce lot. `RK3506 产品应用方案介绍_V1.2.2_20240903(1).pdf`, PDF p. 22.*



La page 22 montre les arrangements AMP y compris `2× Cortex-A7 Linux + 1× Cortex-A7 RTOS + Cortex-M0 HAL`, avec RPMsg. Cela peut séparer le réseau/UI des tâches réactives, mais la mémoire partagée, la propriété périphérique et la récupération d'échecs ont encore besoin de conception.

La latence chargée de 62µs Preempt-RT approximativement sur p. 23 utilise le test cyclique sur un noyau isolé, charge de la force-ng, CPU 1300MHz et DDR3 800MHz. La page 24 donne séparément une référence d'EtherCAT de 90µs lors d'un cycle 1ms. La réponse `<5us` interrompre à la p. 22 est une autre métrique; ces valeurs ne peuvent être combinées en une garantie en temps réel.

## Soc, carte et puissance périphérique séparés {#separate-soc-board-and-peripheral-power}



[![Conditions de charge et limites de mesure du fournisseur](/assets/localized/figures/en/dc41c83c51af98e6012a.webp)](/assets/localized/figures/en/dc41c83c51af98e6012a.webp)

* Conditions de puissance de charge et limites de mesure du moteur — Chiffre original chinois; aucun chiffre correspondant en anglais n'a été trouvé dans ce lot. `RK3506 产品应用方案介绍_V1.2.2_20240903(1).pdf`, PDF p. 29.*



Dans les conditions ambiantes du CPU 1.6GHz, DDR 800MHz et 25°C, p. 29 rapporte une puissance de 640mW SoC et une élévation de température de 17°C. Sa table d'entrée 12V donne séparément une indication de 2936.38mW. Les limites de mesure diffèrent : 640mW ne doit pas être annoncé comme puissance totale de la carte Forge1.

De même, p. Les chiffres de 28's 109mW IDLE, 200mW et 30mW/8mW sont affichés, Wi-Fi et état d'alimentation logique. Fournitures de taille, refroidissement et batteries à partir de mesures de pointe et de système entier moyen, y compris l'écran, le réseau, USB et les adaptateurs.

## Passer de la démonstration à un produit livrable {#move-from-demonstration-to-a-deliverable-product}

Utilisez un enregistrement d'acceptation pour chaque candidat : révision du tableau/image, temps de démarrage, mémoire de pointe, perte de paquets, réponse UI, température, récupération de perte de puissance et retour à jour. Valider les logiciels et les interfaces sur Forge1 avant de choisir un porte-avions CM1 personnalisé. Laisser des fonctionnalités non confirmées explicitement non validées.


## Produits et ressources de développement {#products-and-development-resources}

- **Forge1** — [Produit](https://www.armsom.org/forge1) · [Documentation](https://docs.armsom.org/armsom-forge1)
- **CM1** — [Produit](https://www.armsom.org/cm1) · [Documentation](https://docs.armsom.org/armsom-cm1)


## Pour en savoir plus {#further-reading}

- [Interfaces RK3506G EVB et débogage](/fr/articles/rk3506g-evb-interface-debugging/)
- [RK730 conception audio](/fr/articles/rk730-audio-codec-design/)

## Articles connexes et ressources officielles {#related-articles-and-official-resources}

- [RK3506J expliqué: équipements HMI industriels et connectés](/fr/articles/rk3506j-chip-guide/)
- [ArmSoM CM1: un module RK3506J pour votre terminal industriel](/fr/articles/cm1-rk3506j-industrial-module/)
- [RK3506B Fiche technique V1.0: téléchargement, architecture, broches et conception électrique](/fr/articles/rk3506b-datasheet-v10/)
- [Rockchip RK3506](https://www.rock-chips.com/a/cn/product/RK35xilie/2025/1208/2125.html)
- [ArmSoM CM1](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://docs.armsom.org/armsom-forge1)
- [ArmSoM](https://www.armsom.org/)
