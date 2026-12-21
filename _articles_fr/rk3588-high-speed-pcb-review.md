---
title: 'Revue du PCB haut débit RK3588 : empilage, impédance et routage'
description: Utilisez le chapitre 3 du guide V1.3 pour structurer une revue de l'ensemble du canal et de ses plans de référence.
excerpt: Utilisez le chapitre 3 du guide V1.3 pour structurer une revue de l'ensemble du canal et de ses plans de référence.
translation_key: rk3588-high-speed-pcb-review
slug: rk3588-high-speed-pcb-review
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
image: /assets/hardware-design-series/rk3588-high-speed-pcb-review-en.svg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Revue du PCB haut débit RK3588 : empilage, impédance et routage

![Guide de lecture](/assets/hardware-design-series/rk3588-high-speed-pcb-review-en.svg)

## Portée et sources {#scope-and-sources}

Il s'agit d'un guide d'ingénierie axé sur les tâches, et non d'une traduction page par page du PDF complet. Les exemples de sources ne sont pas des mesures ArmSoM. Vérifiez les tensions, les broches, le SDK/BSP et le noyau par rapport à la révision réelle de la carte.

**Rockchip:** `RK3588 Hardware Design Guide-CN-V1.3-20230213.pdf` · V1.3 · §2–5

## Fixez les hypothèses de fabrication {#fix-the-manufacturing-assumptions}

Un empilement est plus qu'un comptage de couches. L'épaisseur diélectrique, le matériau, le cuivre et les tolérances déterminent l'impédance et la perte. Convenir des cibles d'interface, des couches de référence et de la géométrie des traces avec le manufacturier, puis les enregistrer comme des contraintes. Copier la largeur de trace d'un panneau de référence ne reproduit pas son impédance.

La source couvre le cumul et l'échappement au §3.1, le routage général au §3.2, les signaux à 8GT/s et plus au §3.3, et les règles spécifiques à l'interface au §3.4. Les limites numériques exigent toujours la section pertinente.

## Trois transitions de canaux souvent manquées {#three-frequently-missed-channel-transitions}

1. **Pads BGA et connecteurs :** la capacité locale change l'impédance ; le traitement de référence-plan nécessite l'empreinte réelle et le cumul.
2. **Vias et changements de couche :** examiner les talons et les transitions de courant de retour plutôt que le signal via seul.
3. **Couplage et pièces de protection :** fonction électrique et discontinuité du tampon. L'ajout de la protection ESD ne préserve pas automatiquement la marge à grande vitesse.

Le guide traite également des effets de la cuvette. Leur dépendance à l'égard du matériau et de la géométrie ne peut être résolue simplement en ajoutant une compensation de longueur à l'extrémité de la ligne.

## Examiner les produits livrables {#review-deliverables}

| Vérifier | Preuves |
| --- | --- |
| Continuité des références | Inspection sur les routes critiques |
| Impédance et longueur | Valeurs confirmées par le fabricant, limites et marge spécifiques au mode |
| Vias et connecteurs | Nombre, position, pièces et modèles |
| Pistes de puissance et de retour | Boucles de découplage, connexions au sol et au bouclier |
| Testabilité | Méthodes d'accès qui ne perturbent pas matériellement le canal |

Évitez les branches longues d'essai non évaluées. Ne créez pas de couplages et de méandres inutiles simplement pour obtenir une longueur égale.

## Passer des règles aux mesures {#move-from-rules-to-measurements}

La RDC ne vérifie que les règles encodées; elle ne peut pas démontrer la marge de canal. Planifiez des vérifications, un dénombrement ou une formation de l'intégrité du signal, un fonctionnement à taux cible et des transferts soutenus à l'aide de câbles et d'enceintes réels. Si la vitesse basse fonctionne mais que la vitesse élevée échoue, examinez le canal, l'approvisionnement et le logiciel séparément.

Un carte porteuse n'est qu'une partie du canal d'un module ArmSoM. De même, les essais d'application réussis sur Sige7 ne certifient pas un autre PCB.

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
- [RK3588 edge-AI hardware: plan de puissance, de refroidissement et d'expansion ensemble](/fr/articles/rk3588-edge-ai-hardware-design/)
- [RK3506 matériel HMI industriel : choisir un chemin de développement CM1 ou Forge1](/fr/articles/rk3506-industrial-hmi-hardware/)
- [variantes matérielles RK3308 : contrôle de compatibilité pour les projets audio P2 Pro](/fr/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S versus RK3588S2 : quoi vérifier avant une révision matérielle](/fr/articles/rk3588s-rk3588s2-hardware-differences/)
- [Prototype Rockchip vers la production : exigences du processus et enregistrements de tests](/fr/articles/rockchip-hardware-production-checklist/)


<!-- rk3588-hardware-v13-20261109 -->

## RK3588 PCB à haute vitesse: plaquettes et vias au-dessus de 8GT/s {#rk3588-high-speed-pcb-pads-and-vias-above-8gts}

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §3.2; §3.3

## Identifier les taux applicables {#identify-the-applicable-rates}

La section 3.3 adresse des liens tels que DP1.4 8.1Gbps, HDMI2.1 12Gbps et PCIe3 8GT/s. Les tampons BGA pertinents à ces vitesses utilisent la référence L2 qui est vide avec R=10mil; il ne s'agit pas d'une exigence pour enlever le sol sous chaque signal. Réévaluer les liaisons à taux réduit et les autres empilements au lieu d'appliquer une règle à l'ensemble des PCB.

## Préserver les chemins de retour après avoir annulé {#preserve-return-paths-after-voiding}

Si L2 est enlevé sous un condensateur, L3 doit fournir du sol; si L2/L3 est enlevé, L4 doit fournir du sol, avec des points de terre à proximité. Les dimensions s'appliquent à la pile et aux pièces EVB. Les traces à grande vitesse pertinentes plus de 1,5 po nécessitent une attention particulière, par exemple en virage incliné. Évaluer le module complet/la carte porteuse/le canal de connexion par simulation ou mesure.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Référence BGA vide | R=10mil; les liens applicables ≥8GT/s |
| Examen du verre-tissage | 8GT/s et longueur > 1,5 po |
| Exemple d'angle | 10°–35° |
| Référence par rayons | Forage 0.1mm; pad 0.2mm |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 PCB à haute vitesse: tampons et vias au-dessus de 8GT/s · 3-36](/assets/rk3588-hardware-series/rk3588-en-p204.webp)](/assets/rk3588-hardware-series/rk3588-en-p204.webp)

Original anglais · PDF 204 · 3-36

[![RK3588 PCB à haute vitesse: tampons et vias au-dessus de 8GT/s · 3-40](/assets/rk3588-hardware-series/rk3588-en-p206.webp)](/assets/rk3588-hardware-series/rk3588-en-p206.webp)

Original anglais · PDF 206 · 3-40

[![RK3588 PCB à haute vitesse: plaquettes et vias au-dessus de 8GT/s · 3-41](/assets/rk3588-hardware-series/rk3588-en-p207.webp)](/assets/rk3588-hardware-series/rk3588-en-p207.webp)

Original anglais · PDF 207 · 3-41

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 empilement et ventilateur: HDI versus trou traversant](/fr/articles/rk3588-pcb-stackup-fanout/)
- [RK3588 puissance PCB et PDN: cuivre, retourne et découplage](/fr/articles/rk3588-power-pcb-pdn-design/)
