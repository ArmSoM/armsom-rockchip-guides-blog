---
title: 'RK3528 Fiche technique V1.0: projets Linux légers et multimédia avec ArmSoM Sige1'
description: Comprendre le processeur RK3528, la vidéo, l'affichage, le stockage et les compromis USB/PCIe, avec un plan d'évaluation pratique Sige1.
excerpt: Comprendre le processeur RK3528, la vidéo, l'affichage, le stockage et les compromis USB/PCIe, avec un plan d'évaluation pratique Sige1.
translation_key: rk3528-datasheet-v10
slug: rk3528-datasheet-v10
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige1
tags:
- RK3528
- conception matérielle
- ArmSoM
image: /assets/datasheet-series-20261110/rk3528-datasheet-p14.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Ce guide axé sur les tâches explique la source avec les spécifications clés, les limitations et les chiffres originaux. Il ne s'agit pas d'une traduction page par page ou d'un manuel complet de pin/registrer. Les exemples de fournisseurs ne sont pas des mesures ArmSoM. Vérifiez la révision de la carte, schématique, SDK/BSP, noyau et les pilotes avant de les appliquer; aucune nouvelle validation matérielle n'a été effectuée pour cet article.

**Source principale:** `Rockchip RK3528 Datasheet V1.0-20230522.pdf` · PDF 28 pages.

## Ce que RK3528 est destiné à faire {#what-rk3528-is-intended-to-do}

La fiche technique V1.0 positionne RK3528 pour les équipements IPTV, OTT et multimédia. Quatre cœurs Cortex-A53 exécutent des applications et des réseaux tout en débloquant des blocs de traitement vidéo et graphique. ArmSoM confirme RK3528 pour Sige1, un point de départ utile pour l'évaluation des logiciels. Un diagramme de blocs de puces n'est pas une liste des connecteurs montés sur Sige1.



[![Schéma de bloc du fournisseur RK3528](/assets/datasheet-series-20261110/rk3528-datasheet-p14.webp)](/assets/datasheet-series-20261110/rk3528-datasheet-p14.webp)

*RK3528 diagramme de bloc du fournisseur — figure originale en anglais. `Rockchip RK3528 Datasheet V1.0-20230522.pdf`, PDF p. 14.*



## Spécifications et leurs limites {#specifications-and-their-boundaries}

| Article | Source | Vérification de sélection |
| --- | --- | --- |
| CPU / GPU | 4× Cortex-A53; Mali-450; OpenGL ES 1.1/2.0, OpenVG 1.1 | Ceci n'établit pas la compatibilité avec les applications modernes de Vulkan |
| Mémoire | 32 bits; DDR3(L)/LPDDR3/DDR4/LPDDR4(4X); adresse 4GB | La capacité et le type effectifs dépendent de la structure |
| eMMC | eMMC 5.1, HS400, CMD Queue | Capacité de contrôleur n'est pas soutenue vitesse d'écriture flash |
| Décoder | H.264/H.265/AVS2 jusqu'à 4K×2K@60fps | Format de correspondance, profil, profondeur de bit et chemin du lecteur |
| Encodage | H.264/H.265 jusqu'à 1920×1080@60fps; codage JPEG | Vérifier séparément l'entrée de la caméra et le support du pilote |
| Affichage | HDMI 2.0b; CVBS 480i/576i; HDR10, HLG, Vivid HDR | Valider le moniteur, le format couleur, la bande passante et le logiciel ensemble |
| Réseau | Gigabit MAC plus ressources MAC/PHY Ethernet rapide | Suivez les connecteurs et schémas Sige1 |

Cette fiche technique ne fournit aucune base pour une réclamation NPU. Sige1 ne devrait donc pas être présenté ici comme une plateforme accélérée RKNN NPU. L'exécution d'un algorithme sur le processeur est différente de l'accélération NPU dédiée.

## Choix entre les ressources USB et PCIe {#choosing-between-usb-and-pcie-resources}

La note à la page suivante. 13 donne deux combinaisons : `1× USB2 Host + 1× USB2 OTG + PCIe` ou `1× USB2 Host + 1× USB3.0`. Ne budgétisez pas USB3 et PCIe comme ressources simultanées indépendantes. Pour une caméra USB, un disque externe ou un contrôleur d'extension, vérifiez d'abord le routage et la configuration BSP PHY seconde.

La section PCIe2.1 mentionne également la révision 3.0 de la spécification de base, mais énumère les taux à une seule voie de 2,5/5.0Gbps. Cette différence est maintenue; elle n'est pas interprétée comme un support pour 8.0Gbps PCIe Gen3.

## Trois directions de projet Sige1 {#three-sige1-project-directions}

**Plaque numérique et terminaux d'information:** sélectionner des supports représentatifs, vérifier le décodage matériel, la composition sous-titrée, la rotation et la synchronisation audio/vidéo. Ensuite, testez la lecture hors ligne, mettez à jour le retour et la récupération programmée. La résolution maximale de décodeur ne garantit pas des animations de navigateur complexes sans heurts dans la même application.

**Services locaux de médias et de services légers :** évaluer le partage de fichiers, un tableau de bord ou une gestion de lecture. Mesurer séparément les frais généraux de réseautage, de stockage et de protocole. Définir le comportement pour un disque complet, les fichiers corrompus et la perte de puissance. Un résultat de vitesse de transfert n'est pas une preuve de fiabilité à long terme.

**Communication et éducation des appareils :** utiliser uniquement les interfaces documentées comme exposées sur le tableau. Vérifiez la tension et le multiplexage avant de connecter les périphériques. Inclure la gestion de service, la rotation des journaux, les chiens de garde et la mise à jour de sorte que l'appareil Linux reste maintenu.

## Conserver les conditions avec les allégations des médias {#keep-the-conditions-with-media-claims}

La prise en charge d'un codec n'implique pas chaque profil, bit profondeur et conteneur. Enregistrez les propriétés multimédias, la version du lecteur, le dispositif de décodage, la charge CPU, les images perdues, la température et la durée de lecture ensemble. Pour l'encodage, examinez également le contrôle des débits, la latence et la qualité d'image.

La section HDMI donne littéralement une bande passante de `10.2bps`, incompatible avec son contexte. Cet article ne fournit pas silencieusement une unité manquante et ne tire pas de cette phrase la capacité de sortie. Consultez les spécifications officielles mises à jour et le mode de sortie sélectionné.

## Contrôles de puissance, de température et de révision {#power-temperature-and-revision-checks}

Plusieurs limites électriques sont `TBD`, avec des champs de température `NA`; le chapitre thermique exige séparément une température de jonction inférieure à 125°C. Les valeurs manquantes ne sont pas en fonctionnement sans restriction, et la température de jonction n'est pas la température ambiante. Sélectionnez l'alimentation requise de la carte et validez le refroidissement sous charge soutenue avant de finaliser l'enceinte.

Enregistrez les versions de révision, image, noyau et pilote Sige1, puis testez l'affichage, le réseautage et le stockage individuellement et simultanément. Les articles de conception matérielle RK3528 existants couvrent les schémas et les règles PCB; ce guide transforme la feuille de données en questions de sélection et de vérification.


## Produits et ressources de développement {#products-and-development-resources}

- **Sige1** — [Produit](https://www.armsom.org/sige1) · [Documentation](https://docs.armsom.org/armsom-sige1)

<!-- datasheet-series-20261110 -->

## Série de fiches techniques et PDF original {#datasheet-series-and-original-pdf}

- [RK3528 aperçu](/fr/articles/rk3528-datasheet-v10/)
- [Architecture RK3528 : mémoire, vidéo 4K et PHYs partagés](/fr/articles/rk3528-architecture-memory-media/)
- [Paquet et broches RK3528: toutes les assignations de 401 boules](/fr/articles/rk3528-package-pin-reference/)
- [RK3528 guide électrique et thermique: alimentation, I/O et résistance thermique](/fr/articles/rk3528-electrical-power-thermal/)
- [Télécharger le PDF complet original](/assets/datasheet-series-20261110/Rockchip-RK3528-Datasheet-V1.0-20230522.pdf)


<!-- datasheet-related-20261110 -->
## Autres fiches techniques de puces {#other-chip-datasheets}

Ces liens supportent la lecture de la plate-forme croisée; les conditions électriques et les broches ne sont pas interchangeables.

- [RK3506B](/fr/articles/rk3506b-datasheet-v10/)
- [RK3576](/fr/articles/rk3576-datasheet-v10/)
- [RK3588](/fr/articles/rk3588-datasheet-v14/)
- [RK3568](/fr/articles/rk3568-datasheet-v12/)
- [RK730](/fr/articles/rk730-audio-codec-design/)
