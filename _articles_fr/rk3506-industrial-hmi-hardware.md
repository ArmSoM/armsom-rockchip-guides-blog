---
title: 'Matériel HMI industriel RK3506 : choisir une voie de développement CM1 ou Forge1'
description: Planifiez des affichages, des interfaces de réseau et de terrain tout en respectant la limite entre un guide familial et un produit RK3506J.
excerpt: Planifiez des affichages, des interfaces de réseau et de terrain tout en respectant la limite entre un guide familial et un produit RK3506J.
translation_key: rk3506-industrial-hmi-hardware
slug: rk3506-industrial-hmi-hardware
lang: fr
date: '2026-11-09'
last_modified_at: '2026-12-01'
author: Rédaction ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- Rockchip
- ArmSoM
- conception matérielle
image: /assets/hardware-design-series/rk3506-industrial-hmi-hardware-en.svg
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Matériel HMI industriel RK3506 : choisir une voie de développement CM1 ou Forge1

![Guide de lecture](/assets/hardware-design-series/rk3506-industrial-hmi-hardware-en.svg)

## Portée et sources {#scope-and-sources}

Il s'agit d'un guide d'ingénierie axé sur les tâches, et non d'une traduction page par page du PDF complet. Les exemples de sources ne sont pas des mesures ArmSoM. Vérifiez les tensions, les broches, le SDK/BSP et le noyau par rapport à la révision réelle de la carte.

**Chip de poche:** `RK3506 Hardware Design Guide_V1.0_20240904_CN.pdf` · V1.0 · §1–5

## Identifier d'abord le silicium et le carton {#identify-the-silicon-and-board-first}

La page 3 de PDF de V1.0 énumère explicitement RK3506G2 et RK3506B/J, donc J est inclus. Le stockage dans un répertoire B/G ne limite pas l'ensemble du guide à B/G. Les connexions Pinout, Power, DDR et board nécessitent toujours des vérifications spécifiques aux variantes.

CM1 convient aux interfaces et aux mécanismes personnalisés grâce à une approche modulaire; Forge1 fournit une plateforme d'application industrielle. Lister les exigences d'affichage, de contact, de réseautage, de communication sur le terrain, audio et de boîtier avant de choisir.

## Diviser les interfaces HMI {#divide-the-hmi-interfaces}

| Fonction | Revoir ensemble |
| --- | --- |
| Affichage et toucher | Interface vidéo, chronométrage, rétroéclairage, contrôleur tactile, pilote |
| Ethernet | Horloges MAC/PHY, puissance, réinitialisation, connecteur, isolement |
| Communication sur le terrain | Émetteur-récepteur, isolement, terminaison et échafaudage |
| Audio | Niveaux, boucles au sol, couplage bruit analogique/numérique |
| Entretien | Accès en série, programmation, identification de version, accès à l'enceinte |

Le chapitre 3 couvre séparément les systèmes MIPI, USB2.0, FlexBus, DSMC, RMII, le stockage et la conception audio des PCB. Ces chapitres ne signifient pas que chaque tableau expose chaque fonction.

## Disposition pour l'environnement opérationnel {#layout-for-the-operating-environment}

Examiner les connecteurs externes, les dispositifs de protection et les circuits sensibles comme des chemins complets. Les pièces ESD ont besoin de voies de retour appropriées; les câbles d'affichage, les régulateurs de commutation et les itinéraires audio doivent être placés de façon délibérée. Les chapitres 4 à 5 fournissent des données d'examen thermique et ESD/EMI, et non de certification des produits finis.

## Du prototype au déploiement {#from-prototype-to-deployment}

Valider chaque interface seule, puis combiner les mises à jour d'écran, le réseautage et l'acquisition de données sur le terrain. Enregistrez le temps de démarrage, la réponse, les erreurs de communication et la chaleur. Tester le démarrage et la récupération dans la plage d'alimentation spécifiée. Une étiquette industrielle non soutenue ne peut remplacer les essais.

Pour CM1, établir le logiciel et l'opération périphérique sur sa carte IO. Pour Forge1, vérifiez les interfaces déjà mises en place. Un carte porteuse personnalisé nécessite toujours sa propre fourniture, protection et validation de connecteur.

## Illustration source {#source-illustration}

[![Illustration des sources — rk3506](/assets/localized/figures/en/eeef761f533f9e46fd1a.webp)](/assets/localized/figures/en/eeef761f533f9e46fd1a.webp)

Original chinois; aucun chiffre correspondant en anglais n'a été trouvé dans les matériaux fournis. RK3506G EVB - - RK3506J / CM1 / Forge1. Conception de référence, pas un schéma de tableau ArmSoM.

`RK3506 Hardware Design Guide_V1.0_20240904_CN.pdf` · PDF p. 19.

## Produits et ressources de développement {#products-and-development-resources}

- **CM1** — [Page du produit](https://www.armsom.org/product-page/cm1) · [Documentation](https://docs.armsom.org/armsom-cm1)
- **Forge1** — [Page produit](https://www.armsom.org/armsom-forge1) · [Documentation](https://docs.armsom.org/armsom-forge1)

## Continuez cette série {#continue-this-series}

- [RK3576 apporte-up matérielle: système minimum et contrôles de première puissance](/fr/articles/rk3576-hardware-bringup/)
- [ArmSoM CM5 liste de contrôle de la carte porteuse : planification de l'alimentation, du démarrage et de l'interface](/fr/articles/019-cm5-carrier-production/)
- [Interfaces à grande vitesse RK3576 : plans de révision et PCB ensemble](/fr/articles/rk3576-high-speed-interface-design/)
- [Conception matérielle RK3588S: d'un circuit de référence à une carte porteuse CM7s](/fr/articles/rk3588s-cm7s-carrier-design/)
- [RK3588 edge-AI hardware: plan de puissance, de refroidissement et d'expansion ensemble](/fr/articles/rk3588-edge-ai-hardware-design/)
- [RK3588 examen des PCB à grande vitesse : empilement, impédance et routage](/fr/articles/rk3588-high-speed-pcb-review/)
- [variantes matérielles RK3308 : contrôle de compatibilité pour les projets audio P2 Pro](/fr/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S versus RK3588S2 : quoi vérifier avant une révision matérielle](/fr/articles/rk3588s-rk3588s2-hardware-differences/)
- [Prototype Rockchip vers la production : exigences du processus et enregistrements de tests](/fr/articles/rockchip-hardware-production-checklist/)


## Continuer la lecture {#continue-reading}

- [Série de conception matérielle RK3506](/fr/articles/rk3506-hardware-design-series/)
