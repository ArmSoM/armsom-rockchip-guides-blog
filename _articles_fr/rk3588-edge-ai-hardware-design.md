---
title: 'Matériel RK3588 pour l’IA embarquée : concevoir ensemble alimentation, refroidissement et extensions'
description: Transformez un prototype d'IA en produit testable en utilisant le guide matériel RK3588 comme cadre d'examen.
excerpt: Transformez un prototype d'IA en produit testable en utilisant le guide matériel RK3588 comme cadre d'examen.
translation_key: rk3588-edge-ai-hardware-design
slug: rk3588-edge-ai-hardware-design
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- Rockchip
- ArmSoM
- conception matérielle
image: /assets/hardware-design-series/rk3588-edge-ai-hardware-design-en.svg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Matériel RK3588 pour l’IA embarquée : concevoir ensemble alimentation, refroidissement et extensions

![Guide de lecture](/assets/hardware-design-series/rk3588-edge-ai-hardware-design-en.svg)

## Portée et sources {#scope-and-sources}

Il s'agit d'un guide d'ingénierie axé sur les tâches, et non d'une traduction page par page du PDF complet. Les exemples de sources ne sont pas des mesures ArmSoM. Vérifiez les tensions, les broches, le SDK/BSP et le noyau par rapport à la révision réelle de la carte.

**Rockchip:** `RK3588 Hardware Design Guide-CN-V1.3-20230213.pdf` · V1.3 · §2–5

## Définir la charge d'application en premier {#define-the-application-load-first}

Un périphérique de bord fonctionne plus qu'un modèle. La capture, le prétraitement, l'inférence, l'affichage, le réseautage et le stockage des NPU sont en concurrence pour les ressources. Spécifiez le nombre d'entrées, la résolution, la latence, la durée d'exploitation et la température ambiante avant de sélectionner le matériel. Les scénarios ci-dessous sont des exemples de planification, et non des repères ArmSoM.

Le guide V1.3 couvre les schémas du chapitre 2, la conception thermique, du chapitre 4, et l'EDD/EMI, du chapitre 5. Les valeurs EVB et les simulations thermiques du fournisseur ne sont pas des résultats mesurés pour AIM7, Sige7 ou LM7.

## Traduire les charges de travail en tests {#translate-workloads-into-tests}

| Scénario | Principales ressources | Observer |
| --- | --- | --- |
| Contrôle visuel | Caméra, mémoire, NPU, réseau | Cadres décalés, latence de bout en bout, transitoires d'approvisionnement |
| Terminal multimédia | Décoder, afficher, audio, toucher | Combinaisons d'affichage, température, stabilité à long terme |
| Dispositif d'acquisition | Réseau, stockage, OI externe | Rédigé, perte de puissance et récupération |

Budgetz la carte, les pics de démarrage périphérique et les pertes de conversion; vérifiez la chute de tension du câble et du connecteur. La puissance du transformateur typique n'est pas une qualification complète d'alimentation. Ne mélangez pas les nombres de différentes topologies de régulateur.

## Le refroidissement appartient à la conception mécanique {#cooling-belongs-in-mechanical-design}

Définir le chemin entre la source de chaleur et le dissipateur, l'enceinte et l'environnement. Vérifier le matériau d'interface, la pression, l'isolation et le débit d'air. Un boîtier fermé diffère d'un banc ouvert. Log température ambiante et puce, fréquence, latence d'inférence et perte de cadre au fil du temps plutôt que de présenter un résultat de pointe.

Les journaux de groftling montrent si la protection est active. La chute de la performance nécessite de vérifier le transfert de chaleur et la puissance; la protection invalidante n'est pas une voie saine vers une meilleure référence.

## Choisissez un chemin de développement ArmSoM {#choose-an-armsom-development-path}

Évaluer AIM7, Sige7 et LM7 en fonction de leurs mécanismes et interfaces documentés. Prouvez le modèle, le pipeline vidéo et les périphériques avant de geler l'enceinte ou le support. Une migration Jetson nécessite une évaluation séparée des dépendances de l'UDA et du déploiement de modèles; des facteurs de forme semblables n'établissent pas la compatibilité des logiciels.

Le transfert devrait comprendre la configuration de l'interface, les versions BSP et modèle, les câbles et les enregistrements à charge soutenue. Les revendications ne devraient s'appliquer qu'à la configuration effectivement testée.

## Illustration source {#source-illustration}

[![Graphique des sources — rk3588](/assets/hardware-design-series/rk3588-en.webp)](/assets/hardware-design-series/rk3588-en.webp)

Illustration conservée dans la langue du document anglais d’origine. Elle représente une conception de référence, pas le schéma d’une carte ArmSoM.

`RK3588 hardware design guide-EN-V1.3-20230213.pdf` · PDF p. 25.

## Produits et ressources de développement {#products-and-development-resources}

- **AIM7** — [Page du produit](https://www.armsom.org/aim7) · [Documentation](https://docs.armsom.org/armsom-aim7)
- **Sige7** — [Page produit](https://www.armsom.org/sige7) · [Documentation](https://docs.armsom.org/armsom-sige7)
- **LM7** — [Page du produit](https://www.armsom.org/lm7) · [Documentation](https://docs.armsom.org/armsom-lm7)

## Continuez cette série {#continue-this-series}

- [RK3576 apporte-up matérielle: système minimum et contrôles de première puissance](/fr/articles/rk3576-hardware-bringup/)
- [ArmSoM CM5 liste de contrôle de la carte porteuse : planification de l'alimentation, du démarrage et de l'interface](/fr/articles/019-cm5-carrier-production/)
- [Interfaces à grande vitesse RK3576 : plans de révision et PCB ensemble](/fr/articles/rk3576-high-speed-interface-design/)
- [Conception matérielle RK3588S: d'un circuit de référence à une carte porteuse CM7s](/fr/articles/rk3588s-cm7s-carrier-design/)
- [RK3588 examen des PCB à grande vitesse : empilement, impédance et routage](/fr/articles/rk3588-high-speed-pcb-review/)
- [RK3506 matériel HMI industriel : choisir un chemin de développement CM1 ou Forge1](/fr/articles/rk3506-industrial-hmi-hardware/)
- [variantes matérielles RK3308 : contrôle de compatibilité pour les projets audio P2 Pro](/fr/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S versus RK3588S2 : quoi vérifier avant une révision matérielle](/fr/articles/rk3588s-rk3588s2-hardware-differences/)
- [Prototype Rockchip vers la production : exigences du processus et enregistrements de tests](/fr/articles/rockchip-hardware-production-checklist/)


<!-- rk3588-hardware-v13-20261109 -->

## Matériel AI de bord RK3588 : de la charge de travail à la validation {#rk3588-edge-ai-hardware-from-workload-to-validation}

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §1.3; §2.2.5.3; §4

## Attribuer les ressources d'abord {#allocate-resources-first}

NVR, vision et multi-affichage des systèmes partagent la mémoire, le stockage, le réseautage et la puissance. Le diagramme NVR est une référence SoC, et non une liste d'interfaces pour AIM7, Sige7 ou LM7. Spécifiez les caméras, formats vidéo, tâches d'inférence, trafic et écrit avant d'assigner des contrôleurs, des PHY, des broches et des fournitures. Résoudre le multiplexage PCIe/SATA/USB avant la conception de la carte porteuse.

## Essai en étapes {#test-in-stages}

Vérifiez le démarrage à froid, UART et récupération, puis les périphériques individuels et finalement combiné charge soutenue. Le tableau 2-12 indique des cas de contrainte de module séparés à la température de jonction 100°C sur une carte nue sans dissipateur, enregistrés après 15 minutes de fonctionnement stable. Leur somme n'est pas mesurée par la puissance du système ArmSoM. Enregistrez les minima, la température, les horloges, les cadres et les erreurs.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Essai de la source | 100°C; 15 min; pas de dissipateur de chaleur |
| Exemple de CPU BIG0/BIG1 | 0.980V; 4.00A chacun |
| Exemple GPU | 0.850V; 6.50A |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Matériel AI de bord RK3588 : de la charge de travail à la validation · 1-3](/assets/rk3588-hardware-series/rk3588-en-p26.webp)](/assets/rk3588-hardware-series/rk3588-en-p26.webp)

Original anglais · PDF 26 · 1-3

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [Urbanismes RK3588: 24MHz, 32kHz et layout](/fr/articles/rk3588-clock-hardware-design/)
