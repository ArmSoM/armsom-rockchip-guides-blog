---
title: 'RK3568 Fiche technique V1.2 expliquée : interfaces, limites et projets ArmSoM Sige3'
description: Planifiez des projets de passerelle, d'affichage et de vision compacte avec CPU/NPU RK3568, médias, ressources PCIe/SATA/USB partagées et limites électriques, en utilisant Sige3 comme point de départ du développement.
excerpt: Planifiez des projets de passerelle, d'affichage et de vision compacte avec CPU/NPU RK3568, médias, ressources PCIe/SATA/USB partagées et limites électriques, en utilisant Sige3 comme point de départ du développement.
translation_key: rk3568-datasheet-v12
slug: rk3568-datasheet-v12
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige3
tags:
- RK3568
- conception matérielle
- ArmSoM
image: /assets/datasheet-series-20261110/rk3568-datasheet-p19.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Ce guide axé sur les tâches explique la source avec les spécifications clés, les limitations et les chiffres originaux. Il ne s'agit pas d'une traduction page par page ou d'un manuel complet de pin/registrer. Les exemples de fournisseurs ne sont pas des mesures ArmSoM. Vérifiez la révision de la carte, schématique, SDK/BSP, noyau et les pilotes avant de les appliquer; aucune nouvelle validation matérielle n'a été effectuée pour cet article.

**Source principale:** `Rockchip RK3568 Datasheet V1.2-20210601.pdf` · PDF 62 pages.

## Commencez par la charge de travail, puis attribuez les interfaces {#start-with-the-workload-then-allocate-interfaces}

RK3568 combine quatre cœurs Cortex-A55, des moteurs multimédia dédiés et un large ensemble d'interfaces intégrées. Allouer ensemble des ressources de réseautage, d'affichage, de stockage et d'inférence. Les documents ArmSoM identifient Sige3 comme une carte RK3568B2 ; cette ancienne fiche technique RK3568 V1.2 est une référence architecturale. Vérifiez la révision B2, la mémoire ajustée et les interfaces exposées à la documentation Sige3.



[![Schéma de bloc du fournisseur RK3568](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)

*RK3568 diagramme de bloc fournisseur — figure originale en anglais. `Rockchip RK3568 Datasheet V1.2-20210601.pdf`, PDF p. 19.*



## Spécifications qui guident la conception {#specifications-that-guide-the-design}

| Bloc | Spécification de la source | Incidences sur la conception |
| --- | --- | --- |
| CPU | 4× Cortex-A55; ARMv8; Neon et TrustZone | Application budgétaire, communication et programmation des médias séparément |
| NPU | Jusqu'à 1 TOPS; INT8/INT16/FP16/BFP16 | Vérifier les opérateurs, la quantification et le support de la chaîne d'outils; TOPS ne prédit pas le taux d'images |
| GPU | Mali-G52 1-Core-2EE; OpenGL ES 1.1/2.0/3.2, OpenCL 2.0, Vulkan 1.1 | Les API disponibles dépendent de l'image et du pilote |
| Mémoire | 32 bits; DDR3/DDR3L/DDR4/LPDDR3/LPDDR4/LPDDR4X; jusqu'à l'adresse 8GB | Les types de mémoire sont des alternatives; la limite d'adresse n'est pas la capacité adaptée d'une carte |
| Vidéo | H.264/H.265 décodage jusqu'à 4096×2304@60fps; encodage à 1920×1080@60fps | Les limites de codec n'établissent pas de débit simultané multi-stream |
| Appareil photo | CSI MIPI en 1×4-lane ou 2×2-lane; jusqu'à 2.5Gbps par voie | Capteur de correspondance, connecteur, horloge, puissance et pilote |
| Ethernet | 2 MAC; Gigabit RGMII ou RMII Ethernet rapide | Un MAC a encore besoin d'un PHY, de magnétiques et d'un routage approprié |

Les fréquences maximales CPU/GPU restent `TBD` en PDF p. 56. Une fréquence annoncée pour un autre produit ne doit pas être insérée comme conclusion de cette fiche technique. Certaines fonctionnalités dépendent également de la configuration des produits et de l'octroi de licences par des tiers.

## SATA, USB et PCIe ne sont pas des totaux additifs {#sata-usb-and-pcie-are-not-additive-totals}

Les pages 16 à 17 définissent trois ressources multi-PHY. Dessinez les chemins qui doivent fonctionner simultanément avant de choisir un panneau ou de concevoir un support.

| Ressources | Fonctions de remplacement dans cette ressource |
| --- | --- |
| Multi-PHY0 | USB3.0 OTG / SATA0 |
| Multi-PHY1 | USB3.0 Hôte / SATA1 / QSGMII/SGMII |
| Multi-PHY2 | PCIe2.1 / SATA2 / QSGMII/SGMII |
| PCIe3.0 PHY séparé | 2 voies; disposition du régulateur en 1×x2 ou 2×x1 |

Une conception nécessitant une USB rapide, un disque de données SATA et une extension PCIe doivent vérifier la connexion physique de chaque chemin et son mode PHY de périphérique. Une interface existante dans la puce ne signifie pas que chaque combinaison est exposée sur Sige3.

## Trois instructions utiles pour l'application {#three-useful-application-directions}

**Porte-entrée du matériel et services légers.** Acquisition séparée, conversion de protocole, buffering et interface de gestion. Valider la perte de paquets, la récupération de puissance-perte de stockage et soutenu écrit avant de faire fonctionner plusieurs services ensemble. Sélectionnez les émetteurs-récepteurs de bus de champ et l'isolement pour l'installation.

**Les écrans d'information et les terminaux d'opérateurs.** HDMI, MIPI DSI, LVDS, eDP, RGB et EBC offrent plusieurs voies d'affichage. La source liste trois affichages simultanés, mais LVDS n'est pas disponible en mode double-MIPI. La résolution seule est insuffisante : contrôle du timing, du toucher, de la rotation, des plans et du moteur de rendu.

**Vision des bords de la pièce.** Capture, redimensionnement, conversion des couleurs, inférence NPU et déclaration en tant que pipeline. Une exportation réussie du côté du PC ne prouve pas que chaque opérateur accélère sur le tableau. Mesurer la latence de bout en bout, le repli du CPU et les cadres laissés tomber plutôt qu'une seule étape de déduction.

## Limites électriques et thermiques {#electrical-and-thermal-boundaries}

La page 56 exige que la configuration GPIO corresponde à l'approvisionnement réel. Une forme de connecteur correspondante ne rend pas interchangeables les signaux 1.8V et 3.3V. La source énumère le fonctionnement ambiant de 0 à 80 °C; son chapitre thermique exige une température de jonction inférieure à 125 °C. Les températures ambiantes et les températures de jonction sont différentes et ne permettent pas d'établir une classification industrielle pour le produit assemblé.

Les chiffres de résistance thermique utilisent des conditions de référence/de référence spécifiées par le PCB. Avec un boîtier, une carte d'expansion et un tampon thermique, mesurez la charge de travail la plus chaude et grittez à nouveau. Inclure les périphériques USB, le stockage et l'affichage dans le budget de puissance.

## Une évaluation reproductible Sige3 {#a-reproducible-sige3-evaluation}

Enregistrez la révision du tableau, le somme de contrôle d'image, le noyau, l'arborescence des périphériques, les versions du pilote et de l'application. Testez le démarrage à froid, les interfaces individuelles, la charge combinée, le fonctionnement après stabilisation thermique et la récupération inattendue de la perte de puissance. Sige3 est un point de départ du développement de RK3568B2; ses résultats ne qualifient pas automatiquement une carte RK3568 différente.


## Produits et ressources de développement {#products-and-development-resources}

- **Sige3** — [Produit](https://www.armsom.org/sige3) · [Documentation](https://docs.armsom.org/armsom-sige3)


## Pour en savoir plus {#further-reading}



<!-- datasheet-series-20261110 -->

## Série de fiches techniques et PDF original {#datasheet-series-and-original-pdf}

- [RK3568 aperçu](/fr/articles/rk3568-datasheet-v12/)
- [Paquet et broches RK3568: toutes les 636 assignations de boules](/fr/articles/rk3568-package-pin-reference/)
- [Architecture RK3568 : DDR, affichages et PHYs partagés](/fr/articles/rk3568-architecture-phy-resource-planning/)
- [RK3568 guide électrique et thermique: alimentation, I/O et résistance thermique](/fr/articles/rk3568-electrical-power-thermal/)
- [Télécharger le PDF complet original](/assets/datasheet-series-20261110/Rockchip-RK3568-Datasheet-V1.2-20210601.pdf)


<!-- datasheet-related-20261110 -->
## Autres fiches techniques de puces {#other-chip-datasheets}

Ces liens supportent la lecture de la plate-forme croisée; les conditions électriques et les broches ne sont pas interchangeables.

- [RK3506B](/fr/articles/rk3506b-datasheet-v10/)
- [RK3576](/fr/articles/rk3576-datasheet-v10/)
- [RK3588](/fr/articles/rk3588-datasheet-v14/)
- [RK3528](/fr/articles/rk3528-datasheet-v10/)
- [RK730](/fr/articles/rk730-audio-codec-design/)
