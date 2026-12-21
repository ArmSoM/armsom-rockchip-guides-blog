---
title: 'RKNN3 C Durée de fonctionnement : durée de vie des contextes, modèles, sessions et mémoires'
description: L'intégration C/C++ à long terme nécessite un contrôle explicite des ressources.
excerpt: L'intégration C/C++ à long terme nécessite un contrôle explicite des ressources.
translation_key: rknn3-v120-runtime-c-lifecycle
slug: rknn3-v120-runtime-c-lifecycle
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
image: /assets/rknn3-v120/rknn3-v120-runtime-c-lifecycle-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-runtime-c-lifecycle-en.webp
social_image_alt: 'C Cycle de vie d''exécution : Créer le contexte → Charger et initialiser le modèle → Exécuter et synchroniser → Relâcher par dépendance'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

L'intégration C/C++ à long terme nécessite un contrôle explicite des ressources. Savoir quand un objet peut être libéré est aussi important que savoir lancer l'inférence. Modélisez le temps d'exécution comme des ressources dépendantes plutôt que de mémoriser une séquence d'appels.

> Il s'agit d'un guide original d'interprétation et de mise en oeuvre technique basé sur la documentation officielle. Ce workflow n'a pas été vérifié sur le matériel ArmSoM. Correspond à la puce cible, SDK, Runtime, pilote et firmware avant le déploiement.

[![C Cycle de vie d'exécution : Créer le contexte → Charger et initialiser le modèle → Exécuter et synchroniser → Relâcher par dépendance](/assets/rknn3-v120/rknn3-v120-runtime-c-lifecycle-en.webp)](/assets/rknn3-v120/rknn3-v120-runtime-c-lifecycle-en.svg)

*Exemple de flux de travail original ArmSoM; il ne représente pas les résultats des tests matériels. Ouvrez l'image pour sa version vectorisée.*

## Distinction des objets {#distinguish-the-objects}

La référence V1.2.0 sépare la création de contexte, le chargement de modèle, l'initialisation de modèle et les sessions LLM. Les noms pertinents sont `rknn3_init`, `rknn3_load_model_from_path`, `rknn3_model_init` et `rknn3_destroy`. La mémoire cacheable a également un contrat de synchronisation via `rknn3_mem_sync`.

Ce n'est pas un programme compilable. Les structures de paramètres, les restrictions de plate-forme et les codes de retour doivent correspondre aux en-têtes et à la bibliothèque installés.

## Donner à chaque ressource un propriétaire {#give-every-resource-an-owner}

| Ressources | Question à résoudre |
| --- | --- |
| Contexte | Qui crée et détruit enfin ? |
| Modèle | Comment les fichiers, les poids et l'initialisation échoués sont-ils gérés? |
| Séance | Que se passe-t-il au moment de la fin, de l'annulation et de la réutilisation? |
| Bouffer | Qui l'attribue, y accède et la reprend? |
| Rappel | L'état référencé survive-t-il à l'invocation finale ? |

Lors de l'examen, la création de paires avec un chemin de publication explicite. Discutez séparément du succès, de l'initialisation partielle et de l'arrêt.

## Faire apparaître les dépendances dans le nettoyage {#make-dependencies-visible-in-cleanup}

Arrêtez d'accepter le travail, de rendre compte des tâches actives, puis relâchez les ressources dépendantes. Un objet référencé par un éventuel callback ne peut pas encore être détruit. Les programmes multithreaded ont également besoin d'un propriétaire d'arrêt désigné pour empêcher les chemins d'erreur concurrents de libérer la même ressource.

Un enveloppeur C++ propriétaire peut organiser le nettoyage, mais son calendrier de destructeur ne satisfait pas automatiquement les exigences de finition asynchrone de l'appareil. Représenter séparément l'achèvement des travaux.

## La mémoire partagée nécessite toujours une coordination {#shared-memory-still-requires-coordination}

La visibilité, la mise en page et la propriété sont des préoccupations différentes. Pour des résultats intermittents incorrects, examinez les écritures CPU, les lectures de périphérique, la synchronisation de sortie et la consommation CPU ainsi que la précision du modèle. Un délai fixe n'est pas un substitut fiable à une gestion correcte de l'État.

## Rendre les défaillances récupérables et diagnosticables {#make-failures-recoverable-and-diagnosable}

Enregistrez l'étape d'opération, la valeur de retour, l'identité du modèle, l'identité de l'appareil et l'ID de la demande. Les journaux ne doivent pas contenir de données opérationnelles complètes, mais devraient identifier un cas d'essai reproductible. Après l'échec, vérifiez qu'une initialisation subséquente fonctionne toujours.

Cette discussion d'intégration ne prétend pas être compilée ou exécutée avec le code C côté périphérique, ni être directement compatible avec une carte ArmSoM particulière.

## Planifier un projet basé sur ArmSoM {#plan-an-armsom-based-project}

Si une carte ArmSoM est considérée comme l'hôte de l'application, commencez par les informations sur le produit pour [Sige7](https://www.armsom.org/sige7), [Sige5](https://www.armsom.org/sige5) et [CM5](https://www.armsom.org/cm5). Vérifiez les interfaces, la puissance, l'image OS et les pilotes pour la révision réelle du tableau et du support. Ce sont des références de sélection d'hôte, pas une revendication de compatibilité plug-and-play pour les modules RK182X. Les NPU intégrés dans RK3588 / RK3576 utilisent la pile RKNN Toolkit2 correspondante; sélectionner un de ces hôtes ne déplace pas son NPU interne vers RKNN3.

Documentation liée à l'interface et au module: [RK182X M.2](/fr/articles/rk182x-m2-module-guide/) · [RK182X SO-DIMM](/fr/articles/rk182x-sodimm-module-datasheet/) · [RK3572 Fiche technique V1.0](/fr/articles/rk3572-datasheet-v10/)

## Documentation officielle et version {#official-documentation-and-version}

Basé sur un instantané officiel du dépôt `141883c8e11b0`, vérifié le 2026-11-14. Consultez la source pour obtenir des interfaces, des paramètres et des restrictions complets. Cet article ne remplace pas le manuel ou la reproduction du PDF complet.

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/05_RKNN3_Runtime_C_API_Reference_V1.2.0.pdf">PDF officiel en anglais (V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/05_RKNN3_Runtime_C_API_%E5%8F%82%E8%80%83_V1.2.0.pdf">PDF officiel chinois (V1.2.0)</a>
- [Tous les documents officiels](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## Ordre de lecture {#reading-order}

- [Présentation de la série](/fr/articles/rknn3-v120-platform-guide/)
- Précédent: [RKNN3 Toolkit Lite: Inférence de Python et propriété asynchrone des ressources](/fr/articles/rknn3-v120-lite-python-inference/)
- Suivant : [RKLLM3 Server : un chemin échelonné de l'inférence locale aux API d'application](/fr/articles/rknn3-v120-rkllm-server/)
