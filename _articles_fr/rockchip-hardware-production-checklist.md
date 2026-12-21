---
title: 'Du prototype Rockchip à la production : exigences de fabrication et traçabilité des essais'
description: Comparer les références de processus RK3576 et RK3588 pour le reflow, les pochoirs, les ambiguïtés de stockage et les essais de production, en séparant l'assemblage à puce nue de l'intégration du module ArmSoM.
excerpt: Comparer les références de processus RK3576 et RK3588 pour le reflow, les pochoirs, les ambiguïtés de stockage et les essais de production, en séparant l'assemblage à puce nue de l'intégration du module ArmSoM.
translation_key: rockchip-hardware-production-checklist
slug: rockchip-hardware-production-checklist
lang: fr
date: '2026-11-09'
last_modified_at: '2026-12-01'
author: Rédaction ArmSoM
category: production
products:
- CM5
- CM7s
- AIM7
- LM7
- Sige7
tags:
- Rockchip
- ArmSoM
- conception matérielle
image: /assets/hardware-design-series/rockchip-hardware-production-checklist-en.svg
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Du prototype Rockchip à la production : exigences de fabrication et traçabilité des essais

![Guide de lecture](/assets/hardware-design-series/rockchip-hardware-production-checklist-en.svg)

## Portée et sources {#scope-and-sources}

Il s'agit d'un guide d'ingénierie axé sur les tâches, et non d'une traduction page par page du PDF complet. Les exemples de sources ne sont pas des mesures ArmSoM. Vérifiez les tensions, les broches, le SDK/BSP et le noyau par rapport à la révision réelle de la carte.

**Rockchip:** `RK3576_Production_Process_Requirements_V10_20240522_CN.pdf` · V1.0 · §1–3

## Refluoration séparée de la puce de l'ensemble du module {#separate-chip-reflow-from-module-assembly}

Un profil de reflow de puce s'applique à son contexte de paquet, pas automatiquement pour reflower un module complet CM5, CM7s ou AIM7. Les connecteurs, les matériaux thermiques et les boîtiers ont leurs propres exigences d'assemblage. Les modules réduisent la portée des travaux d'assemblage SoC, mais la qualité du support et du produit doit encore être contrôlée de façon indépendante.

## Ce que la source spécifie {#what-the-source-specifies}

La section 1.3 fournit des références aux ingénieurs de procédés pour valider la valeur par rapport au carton, au collage et à l'équipement, et non une recette de production non mesurée.

| Article | Référence des sources |
| --- | --- |
| Pâte | SAC305; fraction de flux 10%–11,5% |
| Piste montante | 1–2℃/s |
| Séparer à 150–180°C | 60–90s |
| Au-dessus de 220°C | 60–80s |
| Cumul | 245±5℃; 15–30s |
| Piste de chute | Recommandé ≤2°C/s |

La section 3.2.2 donne des ouvertures carrées arrondies avec r=0.05mm, côté 0.30–0.32mm et épaisseur de pochoir 0.1mm. Ceux-ci appartiennent au contexte RK3576, pas à tous les paquets.

## La formulation du stockage doit être clarifiée. {#storage-wording-needs-clarification}

La section 2.2 indique la LSM 3, ≤30°C/60%HR et recommande l'utilisation dans les 168 heures suivant l'ouverture, mais mentionne également une période de pré-rejet de six heures. La ligne de table MSL 1 indique -300°C/85%RH. Ce sont des énoncés de source dont les conditions ou valeurs ne sont pas encore réglées. Ne pas utiliser 300°C comme conseils de conservation ou jeter silencieusement six heures. Obtenir des précisions auprès du fournisseur et suivre l'étiquette du lot et les spécifications du procédé applicables.

## Documents pour l'usine {#documents-for-the-factory}

- Schémas, BOM, PCB, fichiers d'assemblage et de test.
- Compléter les numéros de module et de pièce périphérique, les révisions et les règles de substitution.
- Paramètres confirmés du processus, profils mesurés et manipulation des exceptions.
- Somme de contrôle des images, procédure de programmation, attribution des numéros de série et rapport des résultats.

Contrôles séparés de l'approvisionnement, démarrage, fonction d'interface et tests de charge soutenue. Utiliser les résultats de la construction pilote pour établir des critères de libération; une démonstration de bureau n'est pas l'acceptation de l'usine. Conserver les dossiers d'examen et de retest après les changements au processus ou aux composantes.

## Illustration source {#source-illustration}

[![Graphique des sources — production](/assets/localized/figures/en/c970b520b90854bb7042.webp)](/assets/localized/figures/en/c970b520b90854bb7042.webp)

Original chinois; aucun chiffre correspondant en anglais n'a été trouvé dans les matériaux fournis. Conception de référence, pas un schéma de tableau ArmSoM.

`RK3576_Production_Process_Requirements_V10_20240522_CN.pdf` · PDF p. 7.

## Ajouter la référence de processus RK3588 sans fusionner les plateformes {#add-the-rk3588-process-reference-without-merging-platforms}

Ce supplément utilise le corps technique de la `RK3588 Production Process Requirements V1.0_20230215.pdf` de huit pages. Il prolonge le guide RK3576 tout en gardant les valeurs de chaque plateforme séparées. Ce sont des références de processus-révision, pas l'autorisation automatique de reflow complet des modules ArmSoM ou une recette d'assemblage universelle.

| Paramètre | Référence RK3576 existante | Ajout de la référence RK3588 |
| --- | --- | --- |
| Alliage de pâte/fraction de flux | SAC305; 10%–11.5% | SAC305; 10%–11.5% |
| Piste montante | 1–2℃/s | 1–2℃/s |
| Séparer à 150–180°C | 60–90s | 60–120s |
| Au-dessus de 220°C | 60–80s | 60–90s |
| Cumul | 245±5℃; 15–30s | 245±5℃; 15–30s |
| Piste de chute | Recommandé ≤2°C/s | Recommandé ≤2°C/s |
| Épaisseur du sténicule | 0.1mm | 0.1–0.12mm |

Trempage, temps au-dessus du liquide et épaisseur du pochoir diffèrent. Choisir les intervalles les plus larges créerait une règle que ni l'une ni l'autre source ne donne pour chaque dispositif Rockchip.



[![Illustration de profil de reflux du fournisseur RK3588](/assets/localized/figures/en/7d3a06c15dd5dd8e7cee.webp)](/assets/localized/figures/en/7d3a06c15dd5dd8e7cee.webp)

*RK3588 fournisseur reflow-profile illustration — chiffre original chinois; aucun chiffre correspondant en anglais n'a été trouvé dans ce lot. `RK3588 Production Process Requirements V1.0_20230215.pdf`, PDF p. 6.*



## Valider le profil sur l'assemblage réel {#validate-the-profile-on-the-actual-assembly}

La source RK3588 donne également une réfrigération à 2-10°C et un réchauffement à 3-4h. L'exécution doit respecter la spécification du lot de pâte et le processus approuvé. Enregistrer les réglages du four, la vitesse du convoyeur, les emplacements des thermocouples et le profil mesuré. Les points de consigne des fours ne sont pas des températures de soudure-joint.

Ensemble, poids en cuivre, épaisseur de la carte, densité et chauffage thermique de masse. Les projets pilotes devraient évaluer les défauts et la cohérence, retenir les travaux de retravail, les réacheminements répétés et les enregistrements de lots. Un profil de tableau de référence n'enlève pas la validation d'un PCB différent.

## Conserver l'ambiguïté de formulation du pochoir {#retain-the-stencil-wording-ambiguity}



[![Illustration originale de pochoir-ouverture RK3588](/assets/localized/figures/en/17fbb0e2adb1f2f05738.webp)](/assets/localized/figures/en/17fbb0e2adb1f2f05738.webp)

*RK3588 illustration originale pochoir-ouverture — figure originale chinoise; aucune figure anglaise correspondante n'a été trouvée dans ce lot. `RK3588 Production Process Requirements V1.0_20230215.pdf`, PDF p. 8.*



Page 8 décrit une ouverture carrée avec des coins arrondis `r=0.05mm`, puis appelle la taille un -0.325diamètre=0.325~0.35mm, avec l'épaisseur 0,1–0.12mm pochoir. Le carré par rapport au diamètre est ambigu. Ce guide ne le transforme pas silencieusement en longueur latérale. Confirmer les données de production avec le fournisseur et le fabricant de pochoirs en fonction des spécifications formelles du colis/procédé.

## La manipulation de l'humidité et la cuisson sont conditionnelles {#moisture-handling-and-baking-are-conditional}

La page 7 énumère MSL 3, ≤30°C/60%HR et 168h après ouverture, tout en mentionnant également 6h avant le reflow. La table MSL 1 imprime `≤300℃/85%RH`. Ne pas utiliser 300°C comme conseils de stockage; la relation entre 168h et 6h doit également être clarifiée.

La même page donne `125±5℃ for 8–12h` après exposition à l'humidité et stockage sec sous `<20%RH`. Ces éléments décrivent le contexte de la source de puces nues. Elles ne doivent pas être appliquées directement sur les modules contenant des connecteurs, batteries, adhésifs ou autres parties en plastique. Suivre l'étiquette de l'emballage, l'état d'humidité du lot et le procédé approuvé, en conservant les registres d'ouverture, d'exposition et de cuisson.

## Les modules ont encore besoin de traçabilité de la production {#modules-still-need-production-traceability}

AIM7 ou LM7 modifie la portée de l'assemblage sur mesure, mais ne supprime pas les exigences de connecteur, de soudure, de carte porteuse et de système. Relier chaque numéro de série au matériel/BOM, au firmware checksum, au résultat de programmation, à l'approvisionnement, au DDR/stockage, au réseau/affichage et aux essais thermiques. Les défaillances devraient être traçables à un lot et reproductibles.

L'ajout RK3588 reste distinct des valeurs antérieures de RK3576 et du libellé non résolu. Aucun essai de production-ligne n'a été effectué pour cette mise à jour.

## Produits et ressources de développement {#products-and-development-resources}

- **CM5** — [Page du produit](https://www.armsom.org/cm5) · [Documentation](https://docs.armsom.org/armsom-cm5)
- **CM7s** — [Page du produit](https://www.armsom.org/cm7s) · [Documentation](https://docs.armsom.org/armsom-cm7s)
- **AIM7** — [Page du produit](https://www.armsom.org/aim7) · [Documentation](https://docs.armsom.org/armsom-aim7)
- **LM7** — [Produit](https://www.armsom.org/lm7) · [Documentation](https://docs.armsom.org/armsom-lm7)
- **Sige7** — [Produit](https://www.armsom.org/sige7) · [Documentation](https://docs.armsom.org/armsom-sige7)

## Continuez cette série {#continue-this-series}

- [RK3576 apporte-up matérielle: système minimum et contrôles de première puissance](/fr/articles/rk3576-hardware-bringup/)
- [ArmSoM CM5 liste de contrôle de la carte porteuse : planification de l'alimentation, du démarrage et de l'interface](/fr/articles/019-cm5-carrier-production/)
- [Interfaces à grande vitesse RK3576 : plans de révision et PCB ensemble](/fr/articles/rk3576-high-speed-interface-design/)
- [Conception matérielle RK3588S: d'un circuit de référence à une carte porteuse CM7s](/fr/articles/rk3588s-cm7s-carrier-design/)
- [RK3588 edge-AI hardware: plan de puissance, de refroidissement et d'expansion ensemble](/fr/articles/rk3588-edge-ai-hardware-design/)
- [RK3588 examen des PCB à grande vitesse : empilement, impédance et routage](/fr/articles/rk3588-high-speed-pcb-review/)
- [RK3506 matériel HMI industriel : choisir un chemin de développement CM1 ou Forge1](/fr/articles/rk3506-industrial-hmi-hardware/)
- [variantes matérielles RK3308 : contrôle de compatibilité pour les projets audio P2 Pro](/fr/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S versus RK3588S2 : quoi vérifier avant une révision matérielle](/fr/articles/rk3588s-rk3588s2-hardware-differences/)
