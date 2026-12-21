---
title: 'Serveur RKLLM3 : un chemin échelonné de l''inférence locale aux API d''application'
description: Après qu'un modèle fonctionne localement, les applications ont souvent besoin d'une API.
excerpt: Après qu'un modèle fonctionne localement, les applications ont souvent besoin d'une API.
translation_key: rknn3-v120-rkllm-server
slug: rknn3-v120-rkllm-server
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
image: /assets/rknn3-v120/rknn3-v120-rkllm-server-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-rkllm-server-en.webp
social_image_alt: 'Service modèle : Valider le paquet modèle → Démarrer un service local → Vérifier une demande → Intégrer et surveiller'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Après qu'un modèle fonctionne localement, les applications ont souvent besoin d'une API. Le service ajoute des files d'attente, l'état de conversation, l'annulation, les délais et le contrôle d'accès. Un port ouvert n'est pas un déploiement complet.

> Il s'agit d'un guide original d'interprétation et de mise en oeuvre technique basé sur la documentation officielle. Ce workflow n'a pas été vérifié sur le matériel ArmSoM. Correspond à la puce cible, SDK, Runtime, pilote et firmware avant le déploiement.

[![Service modèle : Valider le paquet modèle → Démarrer un service local → Vérifier une demande → Intégrer et surveiller](/assets/rknn3-v120/rknn3-v120-rkllm-server-en.webp)](/assets/rknn3-v120/rknn3-v120-rkllm-server-en.svg)

*Exemple de flux de travail original ArmSoM; il ne représente pas les résultats des tests matériels. Ouvrez l'image pour sa version vectorisée.*

## La compatibilité a une portée définie {#compatibility-has-a-defined-scope}

RKLLM3 Server V1.2.0 fournit une interface de chat compatible OpenAI et des documents `/health`, `/v1/models` et `/v1/chat/completions`. Il couvre également l'entrée multimodale, LoRA, cache, Grammar et plusieurs cartes. Des modèles et paramètres spécifiques doivent encore être validés.

Les clients ne devraient compter que sur des champs et des comportements testés. Vérifiez le streaming, les réponses d'erreur, les conditions d'arrêt et la préséance des paramètres au lieu de supposer que le comportement entier d'un autre service se transfère sans changement.

## Commencez par des vérifications de service minimales {#start-with-minimal-service-checks}

Si un service est déjà à l'écoute sur le port 8080, ces vérifications éditoriales sont en lecture seule :

```bash
curl --fail --max-time 10 http://127.0.0.1:8080/health
curl --fail --max-time 10 http://127.0.0.1:8080/v1/models
```

Utilisez l'adresse et le port configurés. La santé ne prouve pas la justesse de la réponse; suivre avec des demandes fixes qui vérifient la structure et la qualité de la production. Aucun service d'inférence n'a été mis en place pendant la préparation de cet article.

## Valider quatre calques {#validate-four-layers}

| Calque | Preuves |
| --- | --- |
| Modèle | Compléter les artefacts et corriger les entrées/sorties |
| Services | Registres de démarrage, de santé et d'échec |
| Protocole | Champs, streaming, timeouts et erreurs |
| Demande | Qualité de réponse, degré de convergence et récupération |

Identifier explicitement toute couche non vérifiée afin que l'intégration d'application ne dépende pas du comportement inexpliqué en dessous de lui.

## Essai de sortie multimodale et structurée séparément {#test-multimodal-and-structured-output-separately}

Construisez des tests de format, de taille et de type de contenu pour l'entrée image ou audio. Pour la sortie JSON, validez le sens ainsi que la structure : un objet valide peut toujours contenir une réponse incorrecte. Si un modèle demande un appel d'outil, la couche d'affaires doit contrôler l'exécution réelle.

Commencez par un modèle, une demande et une entrée courte. Augmenter le contexte, la concordance et les combinaisons de modèles seulement après que le comportement de base est stable, surveiller le temps de file d'attente et la mémoire de pointe.

## Définir le transfert d'intégration ArmSoM {#define-the-armsom-integration-handover}

Enregistrer les adresses de liaison, les points d'entrée d'authentification, la logarithme, le comportement de redémarrage et les versions de package de modèles. Appliquer les exigences d'accès réseau de l'application avant d'exposer le service. C'est un guide d'architecture et d'acceptation, pas une promesse de performance pour un ArmSoM.

## Planifier un projet basé sur ArmSoM {#plan-an-armsom-based-project}

Si une carte ArmSoM est considérée comme l'hôte de l'application, commencez par les informations sur le produit pour [Sige7](https://www.armsom.org/sige7), [Sige5](https://www.armsom.org/sige5) et [CM5](https://www.armsom.org/cm5). Vérifiez les interfaces, la puissance, l'image OS et les pilotes pour la révision réelle du tableau et du support. Ce sont des références de sélection d'hôte, pas une revendication de compatibilité plug-and-play pour les modules RK182X. Les NPU intégrés dans RK3588 / RK3576 utilisent la pile RKNN Toolkit2 correspondante; sélectionner un de ces hôtes ne déplace pas son NPU interne vers RKNN3.

Documentation liée à l'interface et au module: [RK182X M.2](/fr/articles/rk182x-m2-module-guide/) · [RK182X SO-DIMM](/fr/articles/rk182x-sodimm-module-datasheet/) · [RK3572 Fiche technique V1.0](/fr/articles/rk3572-datasheet-v10/)

## Documentation officielle et version {#official-documentation-and-version}

Basé sur un instantané officiel du dépôt `141883c8e11b0`, vérifié le 2026-11-14. Consultez la source pour obtenir des interfaces, des paramètres et des restrictions complets. Cet article ne remplace pas le manuel ou la reproduction du PDF complet.

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/06_RKLLM3_Server_User_Guide_V1.2.0.pdf">PDF officiel en anglais (V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/06_RKLLM3_Server_%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97_V1.2.0.pdf">PDF officiel chinois (V1.2.0)</a>
- [Tous les documents officiels](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## Ordre de lecture {#reading-order}

- [Présentation de la série](/fr/articles/rknn3-v120-platform-guide/)
- Précédent: [RKNN3 C Durée de vie: contexte, modèle, session et mémoire](/fr/articles/rknn3-v120-runtime-c-lifecycle/)
- Suivant : [L'opérateur RKNN3 vérifie : pourquoi un nom supporté n'est pas suffisant](/fr/articles/rknn3-v120-operator-audit/)
