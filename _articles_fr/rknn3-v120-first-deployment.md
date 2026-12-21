---
title: 'Premier déploiement de RKNN3 : des contrôles d''environnement à l''inférence reproductible'
description: 'Un premier déploiement devrait avoir un objectif précis: obtenir une sortie vérifiable pour une entrée connue avec des logiciels et des moyens de transport identifiés.'
excerpt: 'Un premier déploiement devrait avoir un objectif précis: obtenir une sortie vérifiable pour une entrée connue avec des logiciels et des moyens de transport identifiés.'
translation_key: rknn3-v120-first-deployment
slug: rknn3-v120-first-deployment
lang: fr
date: '2026-11-14'
author: ArmSoM
category: ai
products: []
reference_products:
- Sige7
- Sige5
- CM5
tags:
- RKNN3
- RK182X
- RK3572
- Rockchip
- ArmSoM
- V1.2.0
image: /assets/rknn3-v120/rknn3-v120-first-deployment-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-first-deployment-en.webp
social_image_alt: 'Premier déploiement : Vérifier l''environnement → Vérifier la connexion → Lancer un modèle de base → Enregistrer les entrées et sorties'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Un premier déploiement devrait avoir un objectif précis: obtenir une sortie vérifiable pour une entrée connue avec des logiciels et des moyens de transport identifiés. Établir ce chemin minimal avant d'ajouter des caméras, des conteneurs, des services commerciaux ou plusieurs modèles.

> Il s'agit d'un guide original d'interprétation et de mise en oeuvre technique basé sur la documentation officielle. Ce workflow n'a pas été vérifié sur le matériel ArmSoM. Correspond à la puce cible, SDK, Runtime, pilote et firmware avant le déploiement.

[![Premier déploiement : Vérifier l'environnement → Vérifier la connexion → Lancer un modèle de base → Enregistrer les entrées et sorties](/assets/rknn3-v120/rknn3-v120-first-deployment-en.webp)](/assets/rknn3-v120/rknn3-v120-first-deployment-en.svg)

*Exemple de flux de travail original ArmSoM; il ne représente pas les résultats des tests matériels. Ouvrez l'image pour sa version vectorisée.*

## Identifier trois emplacements {#identify-three-locations}

Enregistrez l'ordinateur de conversion, l'hôte exécutant l'application et la puce faisant l'inférence. Dans un système coprocesseur, ceux-ci ne doivent pas être le même périphérique. -Linux ou -Windows est insuffisant : inclure la version OS, l'architecture CPU, Python ABI et les emplacements de bibliothèque.

Le guide de démarrage rapide sépare les chemins RK182X et RK3572 et distingue les hôtes de tableaux de développement des hôtes PC. Ses instructions macOS USB-host ne permettent pas d'établir le support pour l'évaluation du tableau Toolkit. Vérifiez la limite de capacité de la boîte à outils macOS séparément dans sa référence API.

## Préparer un transfert de reproductibilité {#prepare-a-reproducibility-handover}

| Article | Preuves à préserver |
| --- | --- |
| Identité du périphérique | Révision du tableau, du matériel et de la puce cible |
| Identité du logiciel | Source d'image, paquets et montants de vérification du modèle |
| Connexion | Résultat du port, du câble et du dénombrement |
| Correctivité | Entrée fixe et résultat attendu |
| Récupération | Défaut de fonctionnement et procédure de récupération |

Un autre ingénieur devrait pouvoir reproduire le résultat de cet enregistrement. -Il a fonctionné hier , ne peut pas distinguer un câble modifié d'une image, modèle ou environnement Python modifié.

## Enregistrer l'environnement avant l'installation {#record-the-environment-before-installation}

Ces commandes éditoriales ne rapportent que l'environnement Python sélectionné; elles n'installent pas de logiciel ou ne se connectent pas à une carte:

```bash
python -c "import sys, platform; print(sys.executable); print(sys.version); print(platform.platform()); print(platform.machine())"
python -m pip --version
python -m pip check
```

Enregistrer la sortie, puis sélectionner les paquets correspondant à l'architecture réelle, Python et la version. Les noms de paquets similaires ne sont pas une preuve de compatibilité. Évitez de combiner des chaînes d'outils non liées dans un environnement qui a accumulé des dépendances au fil du temps.

## Ajouter un calque à la fois {#add-one-layer-at-a-time}

Vérifiez la puissance et le dénombrement, puis les services de communication, puis l'exemple officiel correspondant. Remplacer ses entrées seulement après que cette base de données réussit. Préservez les journaux de la couche défaillante au lieu de changer simultanément le Runtime, le modèle et le câble.

Lors de l'ajout d'une caméra, enregistrez un cadre et comparez-le avec une entrée hors ligne. Lors de l'ajout d'un service réseau, commencez par une seule demande. Cela sépare les problèmes de format d'entrée des problèmes d'exécution et de programmation.

## Préserver plus qu'une capture d'écran réussie {#preserve-more-than-a-successful-screenshot}

Conservez les commandes, le répertoire de travail, les entrées, les sorties et les journaux. Distinguer le comportement de premier chargement à partir des exécutions suivantes et répéter après le redémarrage du processus. L'opération reproductible est la condition préalable à une optimisation utile. Cet article ne signale pas les tests de compatibilité matérielle avec les flashs, les inférences de périphériques ou ArmSoM.

## Planifier un projet basé sur ArmSoM {#plan-an-armsom-based-project}

Si une carte ArmSoM est considérée comme l'hôte de l'application, commencez par les informations sur le produit pour [Sige7](https://www.armsom.org/sige7), [Sige5](https://www.armsom.org/sige5) et [CM5](https://www.armsom.org/cm5). Vérifiez les interfaces, la puissance, l'image OS et les pilotes pour la révision réelle du tableau et du support. Ce sont des références de sélection d'hôte, pas une revendication de compatibilité plug-and-play pour les modules RK182X. Les NPU intégrés dans RK3588 / RK3576 utilisent la pile RKNN Toolkit2 correspondante; sélectionner un de ces hôtes ne déplace pas son NPU interne vers RKNN3.

Documentation liée à l'interface et au module: [RK182X M.2](/fr/articles/rk182x-m2-module-guide/) · [RK182X SO-DIMM](/fr/articles/rk182x-sodimm-module-datasheet/) · [RK3572 Fiche technique V1.0](/fr/articles/rk3572-datasheet-v10/)

## Documentation officielle et version {#official-documentation-and-version}

Basé sur un instantané officiel du dépôt `141883c8e11b0`, vérifié le 2026-11-14. Consultez la source pour obtenir des interfaces, des paramètres et des restrictions complets. Cet article ne remplace pas le manuel ou la reproduction du PDF complet.

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/01_RKNN3_SDK_QuickStart_V1.2.0.pdf">PDF officiel en anglais (V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/01_RKNN3_SDK_%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8_V1.2.0.pdf">PDF officiel chinois (V1.2.0)</a>
- [Tous les documents officiels](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## Ordre de lecture {#reading-order}

- [Présentation de la série](/fr/articles/rknn3-v120-platform-guide/)
- Suivant: [Validation des modèles RKNN3: précision, latence et mémoire dans un plan d'acceptation](/fr/articles/rknn3-v120-accuracy-performance/)
