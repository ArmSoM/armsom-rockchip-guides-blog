---
title: 'Conception matérielle RK3588S : du circuit de référence à la carte porteuse CM7S'
description: Utilisez le guide matériel RK3588S V1.2 pour séparer les responsabilités des modules, des cartes porteuses et des produits complets.
excerpt: Utilisez le guide matériel RK3588S V1.2 pour séparer les responsabilités des modules, des cartes porteuses et des produits complets.
translation_key: rk3588s-cm7s-carrier-design
slug: rk3588s-cm7s-carrier-design
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- CM7s
- Sige7s
tags:
- Rockchip
- ArmSoM
- conception matérielle
image: /assets/hardware-design-series/rk3588s-cm7s-carrier-design-en.svg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Conception matérielle RK3588S : du circuit de référence à la carte porteuse CM7S

![Guide de lecture](/assets/hardware-design-series/rk3588s-cm7s-carrier-design-en.svg)

## Portée et sources {#scope-and-sources}

Il s'agit d'un guide d'ingénierie axé sur les tâches, et non d'une traduction page par page du PDF complet. Les exemples de sources ne sont pas des mesures ArmSoM. Vérifiez les tensions, les broches, le SDK/BSP et le noyau par rapport à la révision réelle de la carte.

**Rockchip:** `RK3588S Hardware Design Guide-V1.2-20231214.pdf` · V1.2 · §1–5

## Un module change la limite {#a-module-changes-the-boundary}

CM7s intègre une plate-forme de calcul RK3588S. Démarrer une carte porteuse avec ses broches, ses mécanismes, ses connecteurs et ses besoins en énergie, et non une copie de gros d'un schéma EVB. Les circuits d'échappement et de régulateur de DDR au niveau des puces expliquent le système; les travaux des cartes porteuses portent sur les fournitures périphériques, les connexions, la protection et le refroidissement de l'enceinte.

RK3588S et RK3588 n'exposent pas les interfaces identiques. Les définitions de pin RK3588S2 ne doivent pas remplacer silencieusement les définitions de RK3588S. Verrouillez le nom complet de la puce, la révision du module et la version du document.

## Attribuer trois niveaux de responsabilité {#assign-three-levels-of-responsibility}

| Niveau | Travaux principaux | Preuves |
| --- | --- | --- |
| Module | Processeur intégré, mémoire, démarrage et mise en œuvre de puissance | Schéma et révision de CM7s |
| carte porteuse | Signalisations, puissance périphérique, connecteurs et protection | Modules de sortie et de circuit porte-porte |
| Produit | Câbles, refroidissement, boîtier, CEM et charge de travail | Conception mécanique et plan de validation |

À la limite du module, vérifiez toujours les domaines de tension, réinitialisez et activez le timing, les broches inutilisées et le multiplexage. L'intégration ne supprime pas ces obligations.

## Valider les combinaisons de caméra et d'affichage {#validate-camera-and-display-combinations}

Commencez par un panneau ou un capteur particulier. Outre les voies vidéo, les bus de contrôle de réserve, les horloges, la remise à zéro et la puissance du rétroéclairage ou du capteur. Résolution d'enregistrement, fréquence d'image, configuration de la voie, câble et connecteur, puis correspondre à l'arborescence du pilote et du périphérique. Les comptages d'interface SoC n'établissent pas la concordance au niveau de la carte porteuse.

## Refroidissement par essai avec les interfaces actives {#test-cooling-with-the-interfaces-active}

L'IA, la vidéo, l'affichage et le stockage simultanés créent une charge différente d'un bureau sans fonction. Définir un chemin de chaleur vers le dissipateur, l'enceinte ou l'air, laissant un dégagement mécanique et isolant. Enregistrer les températures ambiantes et du système, le grottling et le débit d'application. Un pic court n'est pas une performance soutenue.

Sige7s ou une plateforme CM7s IO peut établir une base de référence d'application. Leurs connecteurs et leurs mécaniques diffèrent, de sorte que les résultats ne s'appliquent qu'à la configuration testée et doivent être revérifiés sur une carte porteuse personnalisé.

## Illustration source {#source-illustration}

[![Illustration de source — rk3588s](/assets/localized/figures/en/8a57a886df9f10d90566.webp)](/assets/localized/figures/en/8a57a886df9f10d90566.webp)

Original chinois; aucun chiffre correspondant en anglais n'a été trouvé dans les matériaux fournis. Conception de référence, pas un schéma de tableau ArmSoM.

`RK3588S Hardware Design Guide-V1.2-20231214.pdf` · PDF p. 17.

## Produits et ressources de développement {#products-and-development-resources}

- **CM7s** — [Page du produit](https://www.armsom.org/cm7s) · [Documentation](https://docs.armsom.org/armsom-cm7s)
- **Sige7s** — [Page produit](https://www.armsom.org/sige7s) · [Documentation](https://docs.armsom.org/armsom-sige7s)

## Continuez cette série {#continue-this-series}

- [RK3576 apporte-up matérielle: système minimum et contrôles de première puissance](/fr/articles/rk3576-hardware-bringup/)
- [ArmSoM CM5 liste de contrôle de la carte porteuse : planification de l'alimentation, du démarrage et de l'interface](/fr/articles/019-cm5-carrier-production/)
- [Interfaces à grande vitesse RK3576 : plans de révision et PCB ensemble](/fr/articles/rk3576-high-speed-interface-design/)
- [RK3588 edge-AI hardware: plan de puissance, de refroidissement et d'expansion ensemble](/fr/articles/rk3588-edge-ai-hardware-design/)
- [RK3588 examen des PCB à grande vitesse : empilement, impédance et routage](/fr/articles/rk3588-high-speed-pcb-review/)
- [RK3506 matériel HMI industriel : choisir un chemin de développement CM1 ou Forge1](/fr/articles/rk3506-industrial-hmi-hardware/)
- [variantes matérielles RK3308 : contrôle de compatibilité pour les projets audio P2 Pro](/fr/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S versus RK3588S2 : quoi vérifier avant une révision matérielle](/fr/articles/rk3588s-rk3588s2-hardware-differences/)
- [Prototype Rockchip vers la production : exigences du processus et enregistrements de tests](/fr/articles/rockchip-hardware-production-checklist/)


<!-- rk3588s-hardware-v12-20261109 -->

## Conception de porte-avions RK3588S et CM7S : ressources et validation {#rk3588s-and-cm7s-carrier-design-resources-and-validation}

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §1.2-1.5; §2.2.5.3

## Séparer les panneaux SoC des supports de modules {#separate-soc-boards-from-module-carriers}

Le diagramme de la tablette est une référence SoC, et non une liste de connecteurs pour CM7S ou Sige7S. CM7S intègre le noyau de calcul; démarrez la conception du support à partir de ses définitions de connecteurs. Sige7S offre un point de départ pour l'évaluation logicielle, d'affichage et périphérique. Listez les caméras, formats vidéo, inférence, trafic réseau et charges de stockage, puis vérifiez les broches, les PHY, la puissance et BSP.

## Essai en étapes {#test-in-stages}

Vérifiez le démarrage à froid, UART et récupération, puis les périphériques individuels et finalement combiné charge soutenue. Le tableau 2-12 indique des cas de contrainte de module séparés à la température de jonction 100°C sur une carte nue sans dissipateur, enregistrés après 15 minutes de fonctionnement stable. Leur somme n'est pas mesurée par la puissance du système ArmSoM. Enregistrez les minima, la température, les horloges, les cadres et les erreurs.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Essai de la source | 100°C; 15 min; pas de dissipateur de chaleur |
| Exemple de CPU BIG0/BIG1 | 0.980V; 4.00A chacun |
| Exemple GPU | 0.850V; 6.50A |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![Conception de porte-avions RK3588S et CM7S : ressources et validation · 1-1](/assets/localized/figures/en/7c94cb64d79d9e982eda.webp)](/assets/localized/figures/en/7c94cb64d79d9e982eda.webp)

Original chinois · PDF 17 · 1-1

[![Conception de porte-avions RK3588S et CM7S : ressources et validation · 1-4](/assets/localized/figures/en/38c908acd0dfb6373e98.webp)](/assets/localized/figures/en/38c908acd0dfb6373e98.webp)

Original chinois · PDF 20 · 1-4

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [Urbanismes RK3588S: 24MHz, 32kHz et layout](/fr/articles/rk3588s-clock-hardware-design/)
