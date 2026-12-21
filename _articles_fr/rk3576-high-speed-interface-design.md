---
title: 'Interfaces haut débit du RK3576 : examiner ensemble le schéma et le PCB'
description: Construisez une revue d'interface autour du partage des ressources, de la puissance et du canal de signal complet plutôt qu'une seule règle de longueur de trace.
excerpt: Construisez une revue d'interface autour du partage des ressources, de la puissance et du canal de signal complet plutôt qu'une seule règle de longueur de trace.
translation_key: rk3576-high-speed-interface-design
slug: rk3576-high-speed-interface-design
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- CM5
- Sige5
tags:
- Rockchip
- ArmSoM
- conception matérielle
image: /assets/hardware-design-series/rk3576-high-speed-interface-design-en.svg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Interfaces haut débit du RK3576 : examiner ensemble le schéma et le PCB

![Guide de lecture](/assets/hardware-design-series/rk3576-high-speed-interface-design-en.svg)

## Portée et sources {#scope-and-sources}

Il s'agit d'un guide d'ingénierie axé sur les tâches, et non d'une traduction page par page du PDF complet. Les exemples de sources ne sont pas des mesures ArmSoM. Vérifiez les tensions, les broches, le SDK/BSP et le noyau par rapport à la révision réelle de la carte.

**Rockchip :** `RK3576_Hardware_Design_Guide_V1.1_20240528_CN.pdf` · V1.1 · §2.1, §2–3

## Définir le paramètre réel {#define-the-real-endpoint}

La source couvre les circuits d'interface au §2.3, les signaux à 8GT/s et plus au §3.4 et les instructions de PCB spécifiques au module au §3.5. Commencez par le périphérique, le mode d'exploitation, le connecteur et le câble. Les ressources présentées dans un diagramme de puce ne sont pas nécessairement toutes exposées ou disponibles simultanément sur un module.

Lister le partage de PHY, les bus de contrôle, les fournitures et les dépendances logicielles pour les caméras, les écrans, le stockage et le réseautage. Vérifiez les broches de module CM5 ou la révision réelle du panneau Sige5 avant d'affecter les ressources.

## Revoir le schéma et la disposition ensemble {#review-the-schematic-and-layout-together}

| Zone | Examen schématique | Examen de la structure |
| --- | --- | --- |
| Chaîne différentielle | Direction, accouplement et protection | Impédance, plans de référence, vias et discontinuités de la pad |
| Contrôle périphérique | Réinitialiser, activer, bus et domaines de tension | Séparation et points d ' essai accessibles |
| Connecteur | Partie exacte, broches et connexion de bouclier | Empreinte, chemin de retour et orientation |
| Puissance | Courant maximal et séquençage | Découplage, boucles de courant et chemin de chaleur |

Le guide traite des tampons BGA, des effets de la température du verre, des vias différentiels, des condensateurs d'accouplement, des pièces ESD et des tampons de connecteur. L'annulation du plan de référence local concerne des parasites spécifiques; il n'est pas permis de diviser le sol sous des itinéraires arbitraires à grande vitesse.

## Budgetr la chaîne complète {#budget-the-complete-channel}

Inclure les traces de module, les connecteurs, le support, le câble et les PCB périphériques. L'appariement de longueur n'est qu'une contrainte : les talons, les changements de référence et la capacité de protection peuvent également réduire la marge. Obtenir des limites numériques à partir du mode d'interface pertinent et du calcul de la pile du manufacturier, et non à partir d'un bus non relié.

## Fermer la boucle de validation {#close-the-validation-loop}

Tester chaque interface au rythme prévu, puis tester les interfaces adjacentes et la concordance d'application. Les défaillances sous charge combinée nécessitent également une étude des transitoires de puissance, de la chaleur, de la bande passante et des pilotes. Enregistrez les câbles, les périphériques, les BSP et les révisions de carte. La réduction de la vitesse peut aider à diagnostiquer, mais ne satisfait pas à l'exigence initiale de vitesse. Revalider le canal réel lors du déplacement d'un prototype CM5 ou Sige5 dans un produit personnalisé.

## Illustration source {#source-illustration}

[![Graphique des sources — rk3576](/assets/hardware-design-series/rk3576-en.webp)](/assets/hardware-design-series/rk3576-en.webp)

Illustration conservée dans la langue du document anglais d’origine. Elle représente une conception de référence, pas le schéma d’une carte ArmSoM.

`RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf` · PDF p. 22.

## Produits et ressources de développement {#products-and-development-resources}

- **CM5** — [Page du produit](https://www.armsom.org/cm5) · [Documentation](https://docs.armsom.org/armsom-cm5)
- **Sige5** — [Page de produit](https://www.armsom.org/sige5) · [Documentation](https://docs.armsom.org/armsom-sige5)

## Continuez cette série {#continue-this-series}

- [RK3576 apporte-up matérielle: système minimum et contrôles de première puissance](/fr/articles/rk3576-hardware-bringup/)
- [ArmSoM CM5 liste de contrôle de la carte porteuse : planification de l'alimentation, du démarrage et de l'interface](/fr/articles/019-cm5-carrier-production/)
- [Conception matérielle RK3588S: d'un circuit de référence à une carte porteuse CM7s](/fr/articles/rk3588s-cm7s-carrier-design/)
- [RK3588 edge-AI hardware: plan de puissance, de refroidissement et d'expansion ensemble](/fr/articles/rk3588-edge-ai-hardware-design/)
- [RK3588 examen des PCB à grande vitesse : empilement, impédance et routage](/fr/articles/rk3588-high-speed-pcb-review/)
- [RK3506 matériel HMI industriel : choisir un chemin de développement CM1 ou Forge1](/fr/articles/rk3506-industrial-hmi-hardware/)
- [variantes matérielles RK3308 : contrôle de compatibilité pour les projets audio P2 Pro](/fr/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S versus RK3588S2 : quoi vérifier avant une révision matérielle](/fr/articles/rk3588s-rk3588s2-hardware-differences/)
- [Prototype Rockchip vers la production : exigences du processus et enregistrements de tests](/fr/articles/rockchip-hardware-production-checklist/)


<!-- rk3576-hardware-v11-rest-20261109 -->

## Interfaces à grande vitesse RK3576 : impédance, chemins de retour, talons et révision des canaux {#rk3576-high-speed-interfaces-impedance-return-paths-stubs-and-channel-review}

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §3.3–3.4

## Les paires différentielles ne partagent pas toutes une seule règle {#differential-pairs-do-not-all-share-one-rule}

Les valeurs de référence comprennent les données PCIe 85, PCIe REFCLK 100, eDP 90 et DP 100 ou DP 95. Définir les contraintes par classe nette plutôt que de régler chaque paire à 100. Longueur comprend vias et paquets. L'appariement intra-paire et l'appariement entre paires sont des contraintes distinctes. W signifie largeur de trace et espacement signifie aération, non distance centrale.

## La continuité du retour est plus importante que des moyens bien précis {#return-continuity-matters-more-than-neat-meanders}

Ne pas croiser les espaces de référence du plan; le guidage générique maintient des signaux rapides au moins 40mil à partir d'un bord du plan. Ajouter le sol à proximité vias à la modification de calque. Les points d'essai, les connecteurs et les tampons de composants créent des goujons ou des discontinuités. Le relief local sous de grands coussinets nécessite une géométrie de référence et une simulation, et non l'enlèvement du sol sous toute la paire. Le guide demande une évaluation SI de via stubs de plus de 12mil.

## Connectez les examens de schéma et de disposition {#connect-schematic-and-layout-reviews}

Placer l'amortissement selon la direction de source de l'interface spécifique, et non selon une règle générique d'étiquetage TX/RX. Placer l'EDS à l'entrée avec un court chemin de décharge. Document SoC, paquet, PCB, protection, connecteur, câble et récepteur en tant que canal; calculer l'impédance, simuler au besoin et tester le prototype. Cela étend l'article à grande vitesse existant sans en retirer le contenu original.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Distance de bord du plan de référence | ≥ 40mil |
| Seuil d'évaluation par voie de stub | >12mil |
| Distance de référence de la résistance à l'horloge | ≤ 400mil |
| Données / PCI REFCLK | 85Ω / 100Ω |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Interfaces à grande vitesse RK3576 : impédance, chemins de retour, talons et révision des canaux · 3-18](/assets/rk3576-hardware-series-2/rk3576-en-p180.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p180.webp)

Original anglais · PDF 180 · 3-18

[![Interfaces haute vitesse RK3576 : impédance, chemins de retour, talons et révision des canaux · 3-29](/assets/rk3576-hardware-series-2/rk3576-en-p184.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p184.webp)

Original anglais · PDF 184 · 3-29

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 Empilement et sortance de PCB : six/huit couches et BGA à pas mixte](/fr/articles/rk3576-pcb-stackup-fanout/)
- [PCB d'alimentation RK3576 et PDN : RK806S-5, boucles de rétroaction et de courant élevé](/fr/articles/rk3576-power-pcb-pdn-design/)
