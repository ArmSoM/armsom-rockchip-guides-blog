---
title: 'Guide de la plateforme RKNN3 V1.2.0: choix de déploiement RK182X, RK3572 et ArmSoM'
description: 'RKNN3 doit être évalué dans le cadre d''un système complet : où l''application fonctionne, quelle puce effectue une inférence, comment les données l''atteignent et comment une défaillance peut être reproduite.'
excerpt: 'RKNN3 doit être évalué dans le cadre d''un système complet : où l''application fonctionne, quelle puce effectue une inférence, comment les données l''atteignent et comment une défaillance peut être reproduite.'
translation_key: rknn3-v120-platform-guide
slug: rknn3-v120-platform-guide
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
image: /assets/rknn3-v120/rknn3-v120-platform-guide-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-platform-guide-en.webp
social_image_alt: 'Plateformes et déploiement : Identifier la cible → Choisir le rôle de déploiement → Pin versions logicielles → Mesurer une référence'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RKNN3 doit être évalué dans le cadre d'un système complet : où l'application fonctionne, quelle puce effectue une inférence, comment les données l'atteignent et comment une défaillance peut être reproduite. Pour un projet ArmSoM, un nouveau numéro SDK n'est pas une preuve que chaque NPU Rockchip peut l'utiliser.

> Il s'agit d'un guide original d'interprétation et de mise en oeuvre technique basé sur la documentation officielle. Ce workflow n'a pas été vérifié sur le matériel ArmSoM. Correspond à la puce cible, SDK, Runtime, pilote et firmware avant le déploiement.

[![Plateformes et déploiement : Identifier la cible → Choisir le rôle de déploiement → Pin versions logicielles → Mesurer une référence](/assets/rknn3-v120/rknn3-v120-platform-guide-en.webp)](/assets/rknn3-v120/rknn3-v120-platform-guide-en.svg)

*Exemple de flux de travail original ArmSoM; il ne représente pas les résultats des tests matériels. Ouvrez l'image pour sa version vectorisée.*

## Séparer les deux rôles du système {#separate-the-two-system-roles}

Les notes de sortie décrivent le déploiement du coprocesseur RK1820/RK1828 et le NPU intégré dans RK3572. La première nécessite un hôte et un chemin de communication fonctionnel; la seconde fonctionne sur la cible SoC. Les NPU intégrés RK3588/RK3576 utilisent Toolkit2. L'utilisation de ces puces comme hôtes pour un RK182X externe est une conception différente.

| Projet | Première décision |
| --- | --- |
| Utilisez un NPU de carte existant | Correspond à la puce, à la pile logicielle et à l'image |
| Ajouter un accélérateur à un hôte | Vérifier le câblage, l'alimentation électrique, le pilote et le transport |
| Évaluer RK3572 | Identifier la révision du conseil et SDK |

## Lire V1.2.0 en fonction des exigences du produit {#read-v120-through-product-requirements}

Cette version couvre le MoE, PagedAttention, séparément l'exportation de poids LoRA et les contraintes Grammar. Traiter ces données comme des directives d'évaluation, et non comme des substituts aux mesures de modèle, de mémoire et de temps de réponse.

Pour chaque mise à jour proposée, enregistrez le problème de produit qu'il aborde, les entrées dont il a besoin, le critère d'acceptation et la route de retour. Une fonctionnalité sans exigence d'application claire peut attendre. L'introduction de moins de variables facilite l'explication des échecs.

## Créer un enregistrement de version pour un projet ArmSoM {#create-a-version-record-for-an-armsom-project}

Révisions de cartes d'enregistrement et de supports, origine de l'image, noyau, Runtime, Toolkit, modèles de comptes de vérification et de versions test-data. Conserver les environnements de conversion et de périphérique comme des enregistrements séparés. Lorsque vous remplacez un hôte ou que vous retournez une image, cela permet de distinguer les changements de modèle des changements de bibliothèque et de matériel.

Un exemple officiel qui fonctionne avec succès est une base de données utile. La préparation du produit nécessite en outre des intrants représentatifs, un comportement de récupération, des contrôles thermiques et une exploitation soutenue.

## Utiliser les chiffres de performance pour la sélection {#use-performance-figures-for-selection}

Les chiffres des fournisseurs peuvent identifier les candidats; votre charge de travail doit établir le niveau de référence de l'acceptation. Correction des données d'entrée, prétraitement, longueur de sortie, degré de concordance et durée d'exécution. Enregistrez la latence de queue, la mémoire de pointe et le taux d'erreur ainsi que le débit. Une seule valeur de pointe ne peut pas montrer si le travail s'accumule en utilisation continue.

## Suivez la série en étapes {#follow-the-series-in-stages}

Commencez par le déploiement, puis la précision et la performance. Choisissez Toolkit Lite ou C Durée selon l'application, et ajoutez service, contrôles de l'opérateur, MoE ou MCP au besoin. Préserver les entrées et les résultats reproductibles à chaque étape, de sorte que les optimisations ultérieures ont une comparaison significative.

## Planifier un projet basé sur ArmSoM {#plan-an-armsom-based-project}

Si une carte ArmSoM est considérée comme l'hôte de l'application, commencez par les informations sur le produit pour [Sige7](https://www.armsom.org/sige7), [Sige5](https://www.armsom.org/sige5) et [CM5](https://www.armsom.org/cm5). Vérifiez les interfaces, la puissance, l'image OS et les pilotes pour la révision réelle du tableau et du support. Ce sont des références de sélection d'hôte, pas une revendication de compatibilité plug-and-play pour les modules RK182X. Les NPU intégrés dans RK3588 / RK3576 utilisent la pile RKNN Toolkit2 correspondante; sélectionner un de ces hôtes ne déplace pas son NPU interne vers RKNN3.

Documentation liée à l'interface et au module: [RK182X M.2](/fr/articles/rk182x-m2-module-guide/) · [RK182X SO-DIMM](/fr/articles/rk182x-sodimm-module-datasheet/) · [RK3572 Fiche technique V1.0](/fr/articles/rk3572-datasheet-v10/)

## Documentation officielle et version {#official-documentation-and-version}

Basé sur un instantané officiel du dépôt `141883c8e11b0`, vérifié le 2026-11-14. Consultez la source pour obtenir des interfaces, des paramètres et des restrictions complets. Cet article ne remplace pas le manuel ou la reproduction du PDF complet.

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/00_RKNN3_SDK_Release_Notes_V1.2.0.pdf">PDF officiel en anglais (V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/00_RKNN3_SDK_%E5%8F%91%E5%B8%83%E8%AF%B4%E6%98%8E_V1.2.0.pdf">PDF officiel chinois (V1.2.0)</a>
- [Tous les documents officiels](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## Ordre de lecture {#reading-order}

| # | Thème |
| --- | --- |
| 01 | Guide de la plateforme RKNN3 V1.2.0: choix de déploiement RK182X, RK3572 et ArmSoM |
| 02 | [RKNN3 premier déploiement: des vérifications environnementales à l'inférence reproductible](/fr/articles/rknn3-v120-first-deployment/) |
| 03 | [Validation des modèles RKNN3 : précision, latence et mémoire dans un plan d'acceptation](/fr/articles/rknn3-v120-accuracy-performance/) |
| 04 | [RKNN3 Toolkit Python: rendre les scripts de conversion de modèle traçables](/fr/articles/rknn3-v120-toolkit-python-workflow/) |
| 05 | [RKNN3 Toolkit Lite: Inférence de Python et propriété asynchrone des ressources](/fr/articles/rknn3-v120-lite-python-inference/) |
| 06 | [RKNN3 C Durée de vie : contexte, modèle, session et mémoire](/fr/articles/rknn3-v120-runtime-c-lifecycle/) |
| 07 | [RKLLM3 Server: un chemin échelonné de l'inférence locale vers les API d'application](/fr/articles/rknn3-v120-rkllm-server/) |
| 08 | [L'opérateur RKNN3 vérifie : pourquoi un nom pris en charge ne suffit pas](/fr/articles/rknn3-v120-operator-audit/) |
| 09 | [Exportation de RKNN3 MoE : valider les experts routés avant le modèle complet](/fr/articles/rknn3-v120-moe-export/) |
| 10 | [RKNN3 MCP: rendre le travail de déploiement revisible et récupérable](/fr/articles/rknn3-v010-mcp-deployment/) |
