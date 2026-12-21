---
title: 'RKNN3 Toolkit Lite: Inférence Python et propriété asynchrone des ressources'
description: Python peut connecter l'inférence aux caméras, files d'attente et prototypes, mais une API de niveau supérieur ne supprime pas les préoccupations de mémoire de périphérique, de tâche asynchrone ou d'état de session.
excerpt: Python peut connecter l'inférence aux caméras, files d'attente et prototypes, mais une API de niveau supérieur ne supprime pas les préoccupations de mémoire de périphérique, de tâche asynchrone ou d'état de session.
translation_key: rknn3-v120-lite-python-inference
slug: rknn3-v120-lite-python-inference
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
image: /assets/rknn3-v120/rknn3-v120-lite-python-inference-en.webp
social_image: /assets/rknn3-v120/rknn3-v120-lite-python-inference-en.webp
social_image_alt: 'Python sur la cible : Charger des artefacts correspondants → Inspecter les attributs tensor → Soumettre et attendre l''achèvement → Lire les résultats et la version'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Python peut connecter l'inférence aux caméras, files d'attente et prototypes, mais une API de niveau supérieur ne supprime pas les préoccupations de mémoire de périphérique, de tâche asynchrone ou d'état de session. Établir un comportement à demande unique avant d'introduire la concurrence.

> Il s'agit d'un guide original d'interprétation et de mise en oeuvre technique basé sur la documentation officielle. Ce workflow n'a pas été vérifié sur le matériel ArmSoM. Correspond à la puce cible, SDK, Runtime, pilote et firmware avant le déploiement.

[![Python sur la cible : Charger des artefacts correspondants → Inspecter les attributs tensor → Soumettre et attendre l'achèvement → Lire les résultats et la version](/assets/rknn3-v120/rknn3-v120-lite-python-inference-en.webp)](/assets/rknn3-v120/rknn3-v120-lite-python-inference-en.svg)

*Exemple de flux de travail original ArmSoM; il ne représente pas les résultats des tests matériels. Ouvrez l'image pour sa version vectorisée.*

## Modèles convertis pour les parcours de lite {#lite-runs-converted-models}

La référence V1.2.0 décrit `RKNN3Lite` comme une interface Python pour exécuter des modèles convertis avec un Runtime correspondant. Il s'adresse à l'inférence synchrone et asynchrone, aux attributs tensor, aux sessions LLM, aux callbacks et aux durées de vie de la mémoire. La conversion appartient à Toolkit.

L'importation d'un paquet de conversion sur un ordinateur de développement n'établit pas un environnement prêt pour les appareils. Vérifier séparément le paquet Python, les bibliothèques partagées et l'identité de construction de modèles.

## Valider les entrées à la limite de l'application {#validate-inputs-at-the-application-boundary}

Vérifiez les dimensions, le type, la disposition et la signification de lot lorsque les données entrent dans l'application. Chaque entrée peut cacher un changement en amont et retarder la défaillance jusqu'à l'inférence.

| Limite | Vérification recommandée |
| --- | --- |
| Entrée de l'application | Format, dimensions, valeurs manquantes et origine |
| Entrée du modèle | Attributs de tension, prétraitement et contigüité |
| Sortie du modèle | Nombre, structure et résultats non valides |
| Produit des activités | Seuils, coordonnées et analyse de texte |

Gardez une entrée hors ligne connue-bonne pour séparer la caméra, le décodeur et le comportement de réseau de l'exécution du modèle.

## Soumettre une tâche ne signifie pas qu’elle est terminée {#submission-is-not-completion}

L'interface comprend `inference_async`. Une soumission retournée est distincte du calcul terminé : utilisez le contrat d'attente documenté avant de lire les résultats ou de récupérer les objets utilisés par la tâche. Les rappels ont également besoin de durées de vie définies.

Pour un bassin tampon, suivre chaque emplacement comme libre, en vol ou prêt à lire. N'autorisez que les transitions valides. Décidez explicitement si une file d'attente complète tombe, bloque ou rejette le travail plutôt que d'accumuler des demandes indéfiniment.

## Carte des conversations d'affaires vers les sessions {#map-business-conversations-to-sessions}

Maintenir une relation explicite entre les conversations d'application et les sessions de Runtime. Définir le nettoyage pour l'annulation, les délais et le départ de l'utilisateur. D'autres demandes entre deux conversations et vérifier que les objets état et callback ne se croisent pas. La réutilisation de la mémoire et la réutilisation de session nécessitent des vérifications distinctes.

## Tester au-delà du prototype réussi {#test-beyond-the-successful-prototype}

Ajouter des entrées vides, des dimensions erronées, l'annulation et la création de tâches répétées. Observez la récupération, le retour de mémoire et le comportement de la prochaine demande. Aucune mesure de l'appareil n'est demandée ici. Une intégration d'hôte ArmSoM nécessite toujours la validation de l'accélérateur, de l'image et de l'exécution.

## Planifier un projet basé sur ArmSoM {#plan-an-armsom-based-project}

Si une carte ArmSoM est considérée comme l'hôte de l'application, commencez par les informations sur le produit pour [Sige7](https://www.armsom.org/sige7), [Sige5](https://www.armsom.org/sige5) et [CM5](https://www.armsom.org/cm5). Vérifiez les interfaces, la puissance, l'image OS et les pilotes pour la révision réelle du tableau et du support. Ce sont des références de sélection d'hôte, pas une revendication de compatibilité plug-and-play pour les modules RK182X. Les NPU intégrés dans RK3588 / RK3576 utilisent la pile RKNN Toolkit2 correspondante; sélectionner un de ces hôtes ne déplace pas son NPU interne vers RKNN3.

Documentation liée à l'interface et au module: [RK182X M.2](/fr/articles/rk182x-m2-module-guide/) · [RK182X SO-DIMM](/fr/articles/rk182x-sodimm-module-datasheet/) · [RK3572 Fiche technique V1.0](/fr/articles/rk3572-datasheet-v10/)

## Documentation officielle et version {#official-documentation-and-version}

Basé sur un instantané officiel du dépôt `141883c8e11b0`, vérifié le 2026-11-14. Consultez la source pour obtenir des interfaces, des paramètres et des restrictions complets. Cet article ne remplace pas le manuel ou la reproduction du PDF complet.

- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/04_RKNN3_Toolkit_Lite_Python_API_Reference_V1.2.0.pdf">PDF officiel en anglais (V1.2.0)</a>
- <a href="https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/CN/04_RKNN3_Toolkit_Lite_Python_API_%E5%8F%82%E8%80%83_V1.2.0.pdf">PDF officiel chinois (V1.2.0)</a>
- [Tous les documents officiels](https://github.com/airockchip/rknn3-toolkit/tree/main/doc)

## Ordre de lecture {#reading-order}

- [Présentation de la série](/fr/articles/rknn3-v120-platform-guide/)
- Précédent: [RKNN3 Toolkit Python: rendre les scripts de conversion de modèle traçables](/fr/articles/rknn3-v120-toolkit-python-workflow/)
- Suivant : [RKNN3 C Durée de vie : contexte, modèle, session et mémoire](/fr/articles/rknn3-v120-runtime-c-lifecycle/)
