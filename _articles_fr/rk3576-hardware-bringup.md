---
title: 'Mise en service du matériel RK3576 : système minimal et première mise sous tension'
description: Un chemin répétable à travers la puissance, les horloges, la réinitialisation, les supports de démarrage et l'accès de débogage, avec une frontière claire entre la conception SoC et une carte porteuse CM5.
excerpt: Un chemin répétable à travers la puissance, les horloges, la réinitialisation, les supports de démarrage et l'accès de débogage, avec une frontière claire entre la conception SoC et une carte porteuse CM5.
translation_key: rk3576-hardware-bringup
slug: rk3576-hardware-bringup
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
image: /assets/hardware-design-series/rk3576-hardware-bringup-en.svg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Mise en service du matériel RK3576 : système minimal et première mise sous tension

![Guide de lecture](/assets/hardware-design-series/rk3576-hardware-bringup-en.svg)

## Portée et sources {#scope-and-sources}

Il s'agit d'un guide d'ingénierie axé sur les tâches, et non d'une traduction page par page du PDF complet. Les exemples de sources ne sont pas des mesures ArmSoM. Vérifiez les tensions, les broches, le SDK/BSP et le noyau par rapport à la révision réelle de la carte.

**Rockchip :** `RK3576_Hardware_Design_Guide_V1.1_20240528_CN.pdf` · V1.1 · §2.1, §2–3

## Établir un système minimal {#establish-a-minimum-system}

La section 2.1 du guide de conception matérielle RK3576 V1.1 couvre les horloges, la remise à zéro, le démarrage, le JTAG, l'UART et la mémoire. Commencez par une configuration qui se boote à plusieurs reprises, fournit un journal de série et permet la récupération. Ajoutez des caméras, des écrans et des périphériques à grande vitesse un à la fois afin que les défaillances puissent être associées à un changement spécifique.

DDR, horloges et régulateurs font partie du système minimum d'un conseil SoC personnalisé. Avec CM5, commencez par l'interface du module et la documentation de la carte porteuse : les rails à puces internes ne sont pas des entrées d'alimentation du module. Sige5 peut établir une base d'application, mais ne valide pas la conception électrique d'une autre carte.

## Cinq vérifications avant d'accepter le premier démarrage {#five-checks-before-accepting-first-boot}

| Zone | Avant le pouvoir | Preuves à conserver |
| --- | --- | --- |
| Puissance | BOM, tension, polarité, shorts et limite de courant | Courant d'entrée, rails et transitoires de démarrage |
| Horloge | Cristal, réseau de chargement et routage | Fréquence et forme d'onde mesurée selon une méthode de sondage appropriée |
| Réinitialiser | Domaine d'approvisionnement, tire et réinitialise les sources | Calendrier de stabilisation et de remise en liberté du rail |
| Boot | Supports, résistances de configuration, Chargeur et révision du tableau | Journal complet de démarrage à travers le noyau |
| Débogues | UART, chemin de récupération et points d'essai | Bottes froides répétables, remise à zéro et récupération |

La section 2.1.1 décrit un circuit à l'heure principale utilisant un cristal externe 24MHz. Il n'informe pas les concepteurs de porte-avions CM5 de dupliquer ce circuit. Les niveaux de tension de réinitialisation et d'UART doivent également correspondre aux domaines de signal réels.

## Échec des échecs de démarrage {#narrow-down-startup-failures}

Pour un port série silencieux, vérifiez la tension de l'adaptateur, le sol, le TX/RX, le débit baud, la puissance et la réinitialisation avant de remplacer l'image. Si Loader fonctionne mais que le noyau ne fonctionne pas, vérifiez l'initialisation, le stockage, l'image et la compatibilité de périphérique-arbre. Une fois les bottes Linux, étudiez la puissance périphérique, épinglez le multiplexage, les horloges et les pilotes séparément.

Changer une variable à la fois. Enregistrez les révisions de schéma et de module, le total de contrôle d'image et les journaux. Une botte réussie est suivie de démarrages à froid répétés, récupération de la puissance et tests de charge; une botte n'est pas un test d'acceptation de production.

## Appliquer la méthode avec ArmSoM {#apply-the-method-with-armsom}

Établir une base de référence logicielle sur le tableau d'IO compagnon CM5 avant de passer à une carte porteuse personnalisé. Sur Sige5, enregistrez les modèles périphériques, les câbles et les conditions d'alimentation. Ce workflow est une liste de contrôle technique, pas une table de tension universelle ou un substitut à un examen spécifique au conseil.

## Illustration source {#source-illustration}

[![Graphique des sources — rk3576](/assets/hardware-design-series/rk3576-en.webp)](/assets/hardware-design-series/rk3576-en.webp)

Illustration conservée dans la langue du document anglais d’origine. Elle représente une conception de référence, pas le schéma d’une carte ArmSoM.

`RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf` · PDF p. 22.

## Produits et ressources de développement {#products-and-development-resources}

- **CM5** — [Page du produit](https://www.armsom.org/cm5) · [Documentation](https://docs.armsom.org/armsom-cm5)
- **Sige5** — [Page de produit](https://www.armsom.org/sige5) · [Documentation](https://docs.armsom.org/armsom-sige5)

## Continuez cette série {#continue-this-series}

- [ArmSoM CM5 liste de contrôle de la carte porteuse : planification de l'alimentation, du démarrage et de l'interface](/fr/articles/019-cm5-carrier-production/)
- [Interfaces à grande vitesse RK3576 : plans de révision et PCB ensemble](/fr/articles/rk3576-high-speed-interface-design/)
- [Conception matérielle RK3588S: d'un circuit de référence à une carte porteuse CM7s](/fr/articles/rk3588s-cm7s-carrier-design/)
- [RK3588 edge-AI hardware: plan de puissance, de refroidissement et d'expansion ensemble](/fr/articles/rk3588-edge-ai-hardware-design/)
- [RK3588 examen des PCB à grande vitesse : empilement, impédance et routage](/fr/articles/rk3588-high-speed-pcb-review/)
- [RK3506 matériel HMI industriel : choisir un chemin de développement CM1 ou Forge1](/fr/articles/rk3506-industrial-hmi-hardware/)
- [variantes matérielles RK3308 : contrôle de compatibilité pour les projets audio P2 Pro](/fr/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S versus RK3588S2 : quoi vérifier avant une révision matérielle](/fr/articles/rk3588s-rk3588s2-hardware-differences/)
- [Prototype Rockchip vers la production : exigences du processus et enregistrements de tests](/fr/articles/rockchip-hardware-production-checklist/)


<!-- rk3576-hardware-v11-deep-20261109 -->

## Système minimum RK3576 : de la revue schématique au premier démarrage répétable {#rk3576-minimum-system-from-schematic-review-to-repeatable-first-boot}

Un système minimal doit être mis à froid à plusieurs reprises, fournir des registres complets et permettre la récupération. Établir la puissance, les horloges, la remise à zéro, le DDR, le stockage de démarrage et l'accès de débogage avant d'ajouter des écrans, des caméras et des périphériques à grande vitesse. Les éléments suivants élargissent le flux de travail actuel avec des contraintes spécifiques de conception-guide.

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1–2.2

## Séparer les panneaux SoC des supports de modules {#separate-soc-boards-from-module-carriers}

Une carte RK3576 personnalisée nécessite un rail interne, un DDR et un PPIC. Un porte-avions CM5 suit la définition de l'alimentation, des connecteurs et du signal du module; n'applique jamais une tension interne du rail SoC à une broche de module supposée. Sige5 fournit un logiciel/base périphérique, et non une validation électrique d'un autre PCB.

## Localiser l'étape de démarrage défaillante {#locate-the-failing-boot-stage}

Sans sortie UART, contrôlez le sol, la tension, TX/RX, le réglage par défaut de 1500000bps, 24MHz et RESET_L. Si Loader signale une défaillance d'initialisation DDR, vérifiez la partie mémoire, le modèle de mise en page et le firmware DDR. Après le démarrage du noyau, étudier l'arborescence des périphériques, les fournitures, les horloges et le multiplexage des broches. Changez une variable à la fois et conservez les journaux échoués.

## Reproductible pour la validation {#make-validation-reproducible}

Enregistrez les révisions PCB/BOM, le total de contrôle d'image, le firmware Chargeur/DDR, SDK/BSP, le noyau, l'alimentation en entrée et les périphériques. Enregistrer les formes d'onde d'alimentation/reset en utilisant des points de référence cohérents; exercice démarrage à froid, redémarrage logiciel, puissance interrompue et téléchargement de récupération. Ces tests n'ont pas été effectués ici sur le matériel ArmSoM, et aucun nombre de répétitions universelles n'est prescrit.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Valeur ou montant net | Note de réexamen |
| --- | --- | --- |
| Horloge principale | 24MHz | Vérifier le cristal et la charge; les condensateurs de référence ne sont pas universels |
| Réinitialiser la publication | ≥1ms | Après le dernier rail se dépose; distinct de la largeur de l'impulsion |
| Accès au rétablissement | USB2_OTG0_DP/DM + VBUSDET | Réservez même pour un produit uniquement hôte |
| Adresse/données de DDR | DQ/CA | Pas d'échange arbitraire; suivez la définition du modèle et de la mémoire |

## Circuits et figures de référence {#reference-circuits-and-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 référence de conception-guide · 1-2 / 1-3](/assets/rk3576-hardware-series/rk3576-en-p22.webp)](/assets/rk3576-hardware-series/rk3576-en-p22.webp)

Original anglais · PDF 22 · 1-2 / 1-3

## Produits ArmSoM et trajectoire de développement {#armsom-products-and-development-path}

CM5 apporte le calcul intégré à un support personnalisé; Sige5 prend en charge l'évaluation initiale Linux et périphérique. La capacité d'interface SoC ne signifie pas que les deux produits l'exposent. Vérifiez les connecteurs, la révision du tableau et l'image du système avant d'acheter ou de mettre en page.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Ordre de lecture des séries {#series-reading-order}

- [Série de conception matérielle RK3576: du système minimum au DDR et à l'USB](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 horloges de conception: 24MHz cristal, 32kHz horloges de garde et périphériques](/fr/articles/rk3576-clock-circuit-design/)
- [Conception de réinitialisation RK3576 : NPOR, RK806S-5, chien de garde et arrêt thermique](/fr/articles/rk3576-reset-watchdog-design/)
- [RK3576 conception de démarrage et de débogage : straps, Maskrom, UART et JTAG](/fr/articles/rk3576-boot-debug-design/)
- [RK3576 rails et découplage : planification des approvisionnements CPU, GPU, NPU et LOGIC](/fr/articles/rk3576-power-domain-design/)
- [RK3576 et RK806S-5 : sélection PMIC, broches de contrôle et retour](/fr/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 séquençage de l'alimentation et veille : réinitialisation, rails et chemins de réveil conservés](/fr/articles/rk3576-power-sequencing-standby/)
- [Circuits DDR RK3576 et alimentation : LPDDR4, LPDDR4X et LPDDR5](/fr/articles/rk3576-ddr-circuit-power/)
- [RK3576 Routage PCB DDR : impédance, longueur, chemins de retour et PDN](/fr/articles/rk3576-ddr-pcb-routing/)
- [RK3576 Supplément matériel USB et Type-C : multiplexage, récupération et protection](/fr/articles/168-rockchip-rk3576-usb/)
