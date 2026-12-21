---
title: 'Concevoir une carte porteuse ArmSoM CM5 : du prototype Raspberry Pi au produit'
description: Une liste de vérification pour les cartes porteuses CM5, couvrant l’intégrité du signal, la thermique, l’alimentation et la gestion des révisions.
translation_key: 019-cm5-carrier-production
slug: cm5-carrier-production
date: 2026-10-14
author: Rédaction ArmSoM
category: production
products:
- CM5
tags:
- CM5
- RK3576
- carte porteuse
- production
keywords: ArmSoM CM5 conception porteuse, production RK3576
last_modified_at: '2026-12-01'
lang: fr
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Concevoir une carte porteuse ArmSoM CM5 : du prototype Raspberry Pi au produit

![Chemin de production CM5](/assets/019-cm5-production.svg)

Le CM5 est un module de calcul de 55 × 40 mm équipé du RK3576. Il peut raccourcir le développement d’un produit, mais la carte porteuse doit encore répondre aux exigences de séquencement des alimentations, de routage haut débit, de connectique, de dissipation thermique et de test en fabrication.

## Ordre de mise en service {#bring-up-order}

Commencez par les rails d’alimentation et la console série. Ajoutez une interface haut débit à la fois, puis validez USB, PCIe, caméra, écran et Ethernet sous charge. Conservez une carte des broches révisée ; ne copiez pas un schéma Raspberry Pi uniquement par le nom du signal.

```bash
uname -a
cat /proc/device-tree/model
dmesg | grep -iE 'pcie|usb|dwc3|eth|drm'
```

ArmSoM signale un problème concernant la broche 21 du CM5 v1.2, corrigé dans la révision v1.3. Le dossier de production doit donc figer la révision du module et prévoir un test de la liaison concernée.

## Pourquoi ce n’est pas un remplacement direct {#why-it-is-not-a-drop-in}

Le module fournit les ressources de calcul du RK3576 et les interfaces CSI, PCIe et USB documentées. La carte porteuse personnalisée détermine toutefois la connectique et le comportement électrique réels. Les hypothèses de conception d’une carte porteuse Jetson Nano, les dépendances CUDA et les outils de démarrage ne sont pas directement transposables.

## Références {#references}

- [Documentation CM5](https://docs.armsom.org/armsom-cm5)
- [Carte porteuse CM5-IO](https://docs.armsom.org/armsom-cm5-io)
- [RK3576 aperçu](https://docs.armsom.org/blog/rk3576-sbc)

## Vérifications avant publication {#pre-publication-check}

- [ ] Geler la révision du module et la carte des broches.
- [ ] Attribuez clairement les responsabilités de validation de l’intégrité du signal, de la thermique et de la CEM.
- [ ] Testez la récupération et la programmation en usine sur la carte porteuse.

<!-- hardware-design-series expansion -->

![Guide de lecture](/assets/hardware-design-series/cm5-carrier-production-en.svg)

## Portée et sources {#scope-and-sources}

Il s'agit d'un guide d'ingénierie axé sur les tâches, et non d'une traduction page par page du PDF complet. Les exemples de sources ne sont pas des mesures ArmSoM. Vérifiez les tensions, les broches, le SDK/BSP et le noyau par rapport à la révision réelle de la carte.

**Rockchip :** `RK3576_Hardware_Design_Guide_V1.1_20240528_CN.pdf` · V1.1 · §2.1, §2–3

## Attribuer des signaux avant de placer des connecteurs {#allocate-signals-before-placing-connectors}

Pour chaque exigence, consignez la fonction, le signal, la broche du module, le domaine d’alimentation, la configuration logicielle et la méthode de test. Une caméra nécessite des signaux de commande, une horloge, une réinitialisation et une alimentation en plus des données CSI. Un écran nécessite aussi la gestion du tactile, du rétroéclairage et des séquences d’alimentation. Une connectique de même forme ne garantit pas la compatibilité électrique.

Le guide RK3576 définit les contraintes du SoC, la documentation CM5 définit le périmètre du module et le schéma de la carte porteuse définit les connexions. Ne dupliquez pas les circuits DDR ou d’alimentation du cœur déjà présents sur le module. Une migration depuis Raspberry Pi exige de vérifier le brochage, l’alimentation, la mécanique, les pilotes et les images système ; la seule similitude du format ne permet pas de conclure à un remplacement direct.

## Quatre livrables de conception {#four-design-deliverables}

| Livrable | Question à laquelle il doit répondre |
| --- | --- |
| Affectation des broches | Y a-t-il des conflits de multiplexeur, une mauvaise utilisation des broches réservées ou une inadéquation de tension ? |
| Bilan de puissance | Les charges de pointe et le démarrage des modules et des périphériques sont-ils couverts ? |
| Contraintes PCB | Quelle impédance, budget de longueur, plan de référence et connecteur s'appliquent à chaque interface ? |
| Matrice de tests | Comment le démarrage, la récupération, la chaleur, la simultanéité et la perte de puissance seront-ils testés ? |

Les chapitres 2 et 3 du document source structurent la revue de conception, mais les valeurs doivent correspondre à l’interface et à sa topologie. N’attribuez pas tout le budget du canal de la carte de référence à la carte porteuse : le module, le connecteur carte à carte et le câble en consomment également une partie.

## Conception de la récupération dans l'enceinte {#design-recovery-into-the-enclosure}

Avant de figer la mécanique, prévoyez l’accès série, les commandes de récupération et les contacts de programmation. Le produit assemblé doit conserver une procédure de récupération maîtrisée. Validez d’abord l’image sur un module et une carte IO connus comme fonctionnels, puis utilisez le même module, la même image et les mêmes périphériques sur la nouvelle carte porteuse.

Après le premier démarrage, testez séparément le branchement à chaud USB, le stockage, les changements d’affichage et les caméras, puis combinez-les dans une charge représentative. Conservez les échecs observés, les conditions d’alimentation et la température ambiante, et pas seulement les captures d’écran des essais réussis.

## Passer du prototype à la production pilote {#move-from-prototype-to-pilot-production}

Figez la révision du module, la nomenclature, les références des connecteurs, l’empilage du PCB et l’image système. Enregistrez le numéro de série et les résultats de chaque unité. Vérifiez séparément le démarrage, le fonctionnement des interfaces et la stabilité sous charge prolongée. Réévaluez les essais concernés après tout changement de révision du module ou de périphérique.

En intégrant le calcul et la mémoire, le CM5 permet de concentrer le projet sur ses interfaces, son boîtier et son application. Cela ne garantit pas la compatibilité avec toutes les cartes porteuses tierces, et cet article ne constitue pas une validation matérielle.

## Illustration source {#source-illustration}

[![Graphique des sources — rk3576](/assets/hardware-design-series/rk3576-en.webp)](/assets/hardware-design-series/rk3576-en.webp)

Illustration conservée dans la langue du document anglais d’origine. Elle représente une conception de référence, pas le schéma d’une carte ArmSoM.

`RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf` · PDF p. 22.

## Produits et ressources de développement {#products-and-development-resources}

- **CM5** — [Page du produit](https://www.armsom.org/cm5) · [Documentation](https://docs.armsom.org/armsom-cm5)

## Continuez cette série {#continue-this-series}

- [RK3576 apporte-up matérielle: système minimum et contrôles de première puissance](/fr/articles/rk3576-hardware-bringup/)
- [Interfaces à grande vitesse RK3576 : plans de révision et PCB ensemble](/fr/articles/rk3576-high-speed-interface-design/)
- [Conception matérielle RK3588S: d'un circuit de référence à une carte porteuse CM7s](/fr/articles/rk3588s-cm7s-carrier-design/)
- [RK3588 edge-AI hardware: plan de puissance, de refroidissement et d'expansion ensemble](/fr/articles/rk3588-edge-ai-hardware-design/)
- [RK3588 examen des PCB à grande vitesse : empilement, impédance et routage](/fr/articles/rk3588-high-speed-pcb-review/)
- [RK3506 matériel HMI industriel : choisir un chemin de développement CM1 ou Forge1](/fr/articles/rk3506-industrial-hmi-hardware/)
- [variantes matérielles RK3308 : contrôle de compatibilité pour les projets audio P2 Pro](/fr/articles/rk3308-hardware-variant-compatibility/)
- [RK3588S versus RK3588S2 : quoi vérifier avant une révision matérielle](/fr/articles/rk3588s-rk3588s2-hardware-differences/)
- [Prototype Rockchip vers la production : exigences du processus et enregistrements de tests](/fr/articles/rockchip-hardware-production-checklist/)
