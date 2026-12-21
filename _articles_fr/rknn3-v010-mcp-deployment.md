---
title: 'RKNN3 MCP: rendre le travail de déploiement revisible et récupérable'
description: Le langage naturel peut faciliter l'utilisation des outils, mais la livraison d'ingénierie nécessite toujours un plan traçable, des intrants et des critères d'acceptation.
excerpt: Le langage naturel peut faciliter l'utilisation des outils, mais la livraison d'ingénierie nécessite toujours un plan traçable, des intrants et des critères d'acceptation.
translation_key: rknn3-v010-mcp-deployment
slug: rknn3-v010-mcp-deployment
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
- V0.1.0
image: /assets/rknn3-v120/rknn3-v010-mcp-deployment-en.webp
social_image: /assets/rknn3-v120/rknn3-v010-mcp-deployment-en.webp
social_image_alt: 'Examen du déploiement du PGC : Définir la tâche et l''accès → Examiner le plan → Enregistrer les opérations locales → Accepter les artefacts et les résultats'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Le langage naturel peut faciliter l'utilisation des outils, mais la livraison d'ingénierie nécessite toujours un plan traçable, des intrants et des critères d'acceptation. Traiter RKNN3 MCP comme une assistance au flux de travail plutôt que d'accepter -déploiement réussi comme une preuve suffisante.

> Il s'agit d'un guide original d'interprétation et de mise en oeuvre technique basé sur la documentation officielle. Ce workflow n'a pas été vérifié sur le matériel ArmSoM. Correspond à la puce cible, SDK, Runtime, pilote et firmware avant le déploiement.

[![Examen du déploiement du PGC : Définir la tâche et l'accès → Examiner le plan → Enregistrer les opérations locales → Accepter les artefacts et les résultats](/assets/rknn3-v120/rknn3-v010-mcp-deployment-en.webp)](/assets/rknn3-v120/rknn3-v010-mcp-deployment-en.svg)

*Exemple de flux de travail original ArmSoM; il ne représente pas les résultats des tests matériels. Ouvrez l'image pour sa version vectorisée.*

## Séparer le service de l'exécuteur {#separate-the-service-from-the-executor}

Le guide V0.1.0 attribue les connaissances, la planification, les vérifications des paramètres et la gestion de l'état des tâches au serveur MCP. Le traitement des modèles et les opérations de la Commission passent par l'agent client dans l'environnement local ou de travail-serveur. Le guide indique que le serveur MCP ne lit pas directement les fichiers clients ou n'exécute pas les programmes clients.

Évaluer le service et ce que les outils de l'Agent envoient, lisent et exécutent. Une limite côté serveur ne prouve pas que le flux complet de travail ne peut jamais transmettre de données.

## Donnez à l'agent une tâche concrète {#give-the-agent-a-concrete-task}

Ce modèle d'exigences rédactionnelles n'exécute pas de commandes :

```text
Target chip and board revision:
SDK, Runtime and firmware versions:
Model path and checksum:
Input shapes and preprocessing:
Required output and quality threshold:
Allowed directories and device access:
Actions requiring human approval:
Evidence required for completion:
```

Des objectifs et des limites clairs aident à exposer des modèles non soutenus, des dépendances manquantes et un accès inutile avant l'exécution.

## Utiliser des points de contrôle vérifiables {#use-reviewable-checkpoints}

| Étape | Révision |
| --- | --- |
| Analyse | Modèle, plateforme et environnement |
| Planification | Changements et artefacts prévus |
| Exécution | Commandes, journaux, valeurs de retour et fichiers |
| Vérification | Précision, résultats de l'appareil et travail restant |
| Remise | Emplacements, versions et procédure de récupération |

Un appel à outils complété n'est pas un projet terminé. La création de fichiers, la conversion réussie, l'exécution de périphérique et l'acceptation d'application sont des résultats différents.

## Comprendre l'accès avant de se connecter {#understand-access-before-connecting}

Le paramètre documenté est `https://rknn-mcp.rock-chips.com/mcp`, en utilisant Streamable HTTP. Cet article ne se connecte pas à lui, ne configure pas un Agent, ne télécharge pas un modèle ou n'autorise pas l'accès aux appareils.

Préparer des outils assortis et commencer par une tâche d'analyse de modèle limitée. Informations de connexion de la carte d'approvisionnement seulement lorsque le travail sélectionné a réellement besoin de validation de l'appareil.

## Faire en sorte que le recouvrement soit fondé sur des éléments probants {#make-recovery-evidence-based}

Préserver la dernière étape réussie, les comptes de vérification des artefacts, les dossiers environnementaux et les questions non résolues. Vérifier ces enregistrements avant de reprendre au lieu de réutiliser les résultats inexistants. Pour un projet ArmSoM, le comportement reproductible de l'appareil et les critères d'application déterminent l'acceptation, et non pas seulement l'étape finale de l'automatisation.

## Planifier un projet basé sur ArmSoM {#plan-an-armsom-based-project}

Si une carte ArmSoM est considérée comme l'hôte de l'application, commencez par les informations sur le produit pour [Sige7](https://www.armsom.org/sige7), [Sige5](https://www.armsom.org/sige5) et [CM5](https://www.armsom.org/cm5). Vérifiez les interfaces, la puissance, l'image OS et les pilotes pour la révision réelle du tableau et du support. Ce sont des références de sélection d'hôte, pas une revendication de compatibilité plug-and-play pour les modules RK182X. Les NPU intégrés dans RK3588 / RK3576 utilisent la pile RKNN Toolkit2 correspondante; sélectionner un de ces hôtes ne déplace pas son NPU interne vers RKNN3.

Documentation liée à l'interface et au module: [RK182X M.2](/fr/articles/rk182x-m2-module-guide/) · [RK182X SO-DIMM](/fr/articles/rk182x-sodimm-module-datasheet/) · [RK3572 Fiche technique V1.0](/fr/articles/rk3572-datasheet-v10/)

## Documentation officielle et version {#official-documentation-and-version}

Basé sur un instantané officiel du dépôt `141883c8e11b0`, vérifié le 2026-11-14. Consultez la source pour obtenir des interfaces, des paramètres et des restrictions complets. Cet article ne remplace pas le manuel ou la reproduction du PDF complet.

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/09_RKNN3_MCP_QuickStart_V0.1.0.pdf">Anglais officiel PDF (V0.1.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/09_RKNN3_MCP_%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8_V0.1.0.pdf">PDF officiel chinois (V0.1.0)</a>
- [Tous les documents officiels](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## Ordre de lecture {#reading-order}

- [Présentation de la série](/fr/articles/rknn3-v120-platform-guide/)
- Précédent: [Exportation de RKNN3 MoE: valider les experts routés avant le modèle complet](/fr/articles/rknn3-v120-moe-export/)
