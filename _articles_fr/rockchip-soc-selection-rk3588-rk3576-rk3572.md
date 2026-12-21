---
title: 'Choisir un produit Rockchip SoC: neuf plateformes et la route vers un produit ArmSoM'
description: Comparez neuf plateformes Rockchip par calcul, logiciel d'IA, multimédia et contraintes d'interface, puis sélectionnez un ArmSoM ou un module pour l'évaluation.
excerpt: Comparez neuf plateformes Rockchip par calcul, logiciel d'IA, multimédia et contraintes d'interface, puis sélectionnez un ArmSoM ou un module pour l'évaluation.
translation_key: rockchip-soc-selection-rk3588-rk3576-rk3572
slug: rockchip-soc-selection-rk3588-rk3576-rk3572
lang: fr
date: '2026-11-17'
author: ArmSoM
category: production
products: []
reference_products:
- Sige7
- AIM7
- LM7
- CM5
- Sige5
tags:
- Rockchip
- RK3588
- RK3576
- RK3572
- RK3568
- SoC
- ArmSoM
content_type: platform-reference
evidence_label: Référence de la plateforme
image: /assets/engineering-guides-20261117/soc-selection-en.webp
social_image: /assets/engineering-guides-20261117/soc-selection-en.webp
social_image_alt: De la spécification SoC à un produit
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

**Choisir une plateforme Rockchip par le modèle complet, le pipeline vidéo et l'interface, puis comparer les spécifications du processeur ou TOPS.** Pour les projets ArmSoM, les plateformes RK3588 sont des candidats utiles pour le multimédia exigeant et l'expansion ; les plateformes RK3576 méritent une évaluation pour le calcul compact et l'IA intégrée. RK3572 nécessite une vérification séparée de sa pile NPU plus récente et de la disponibilité de la carte prévue.

Cet article transforme la comparaison de neuf puces fournie en guide de sélection technique. Les spécifications de silicone ne sont pas des promesses sur les caractéristiques de la carte ArmSoM. Aucune mesure tierce ne se présente comme nos tests, et les nœuds de processus, la consommation d'énergie, les taux d'horloge, la disponibilité et le cycle de vie ne sont pas déduits des numéros de modèle.

![De la spécification SoC à un produit](/assets/engineering-guides-20261117/soc-selection-en.svg)

## 1. Étroite la liste avec les exigences du processeur et de l'accélérateur {#1-narrow-the-list-with-cpu-and-accelerator-requirements}

| SoC | CPU | Famille GPU | Notation NPU déclarée |
| --- | --- | --- | --- |
| RK3588 | 4 × Cortex-A76 + 4 × Cortex-A55 | Mali-G610 | 6 TOPS |
| RK3576 | 4 × Cortex-A72 + 4 × Cortex-A53 | Mali-G52 | 6 TOPS* |
| RK3572 | 2 × Cortex-A73 + 6 × Cortex-A53 | Mali-G310 | 4 TOPS* |
| RK3562 | 4 × Cortex-A53 | Mali-G52 | 1 TOPS |
| RK3568 | 4 × Cortex-A55 | Mali-G52 | 1 TOPS |
| RK3566 | 4 × Cortex-A55 | Mali-G52 | 1 TOPS |
| RK3399 | 2 × Cortex-A72 + 4 × Cortex-A53 | Mali-T860 | — |
| RK3326 | 4 × Cortex-A35 | Mali-G31 | — |
| PX30 | 4 × Cortex-A35 | Mali-G31 | — |

L'astérisque conserve la qualification de calcul faible fournie pour RK3576 et RK3572. Il ne s'agit pas d'un classement de performance à conditions égales. Les familles GPU sont listées sans mélanger le support API de différentes versions de pilotes. Un tiret signifie qu'aucun NPU dédié n'est listé pour ces modèles; ** cela ne signifie pas que l'IA ne peut pas fonctionner sur leur CPU ou GPU**.

La page de produit officielle [RK3562](https://www.rock-chips.com/a/en/products/RK35_Series/2024/0626/1983.html) et [RK3572 introduction](https://www.rock-chips.com/a/cn/news/rockchip/2026/0518/2168.html) fournissent des références de base de la plate-forme. Le déploiement dépend toujours de la couverture de l'opérateur, de la précision de la quantification, de l'utilisation de la mémoire et de la latence de bout en bout.

### Les projets AI ont besoin de plus qu'une comparaison TOPS {#ai-projects-need-more-than-a-tops-comparison}

Fixer la résolution d'entrée, la révision du modèle, la quantification, la taille des lots et le taux d'image cible. Mesurer séparément le prétraitement, l'inférence et le posttraitement. Les systèmes multicaméras entraînent également des coûts de décodage, de conversion de couleurs et de copie mémoire : un noyau à inférence rapide ne prouve pas un pipeline vidéo rapide.

Les NPU intégrés de RK3588 et RK3576 utilisent RKNN2; RK3572 utilise RKNN3. Un accélérateur externe RK182X introduit un autre chemin de déploiement. Les outils de conversion, les fichiers modèles et l'exécution doivent correspondre; voir le [Guide ArmSoM RKNN2/RKNN3](/fr/articles/rockchip-npu-rknn2-rknn3-getting-started/).

## 2. Construisez une liste restreinte autour des contraintes d'application {#2-build-a-shortlist-around-application-constraints}

| Projet | Candidats à évaluer | Contrôles requis |
| --- | --- | --- |
| Multiples flux de vision, affichages complexes, expansion substantielle | RK3588; Sige7, AIM7, LM7 | Limites de codec et de concordance, débit de stockage, refroidissement et routage de la carte porteuse |
| Terminaux intelligents, passerelles de bord, AI compacte | RK3576; CM5, Sige5 | Précision du modèle, interfaces exposées et cible Android/Linux image |
| Solde coûts/fonctions sur une nouvelle plateforme | RK3572 | Intégration RKNN3, maturité BSP, plans de gestion et de production |
| Portails, contrôles et conceptions établies | RK3568 / RK3566 | Ne pas prendre des broches ou des interfaces identiques |
| Affichages plus simples ou terminaux intégrés | RK3562 | Interfaces d'affichage natives; inclure le coût du pont et du pilote si l'IDHD est nécessaire |
| Mise à niveau et entretien existants des appareils | RK3399 / RK3326 / PX30 | Les actifs logiciels, la pression de mémoire, les mises à jour de sécurité et l'approvisionnement réel |

Il s'agit d'un ordre de présélection, pas d'un graphique de référence. Une recommandation axée sur l'entretien n'est pas une annonce de fin de vie. Les avantages de la refonte doivent justifier les coûts de migration, de certification et de régression lorsqu'une plate-forme logicielle existante fonctionne bien.

## 3. Diviser un maximum multimédia en cinq questions {#3-split-a-multimedia-maximum-into-five-questions}

1. **Codec:** H.264, H.265, VP9 et AV1 ont des limites de résolution, de frame-rate et de profil différentes. Un maximum de manchettes ne s'applique pas à chaque format.
2. **Format pixel:** Peut-on passer correctement la mise en page de la couche et du tampon par la profondeur des bits, YUV420/422/444, par ISP, RGA, MPP et l'affichage?
3. **Concurrence:** Les caméras, encodeurs et écrans requis peuvent-ils fonctionner ensemble dans les limites de la bande passante et des ressources d'affichage?
4. **Connection physique:** Vérifiez les combinaisons HDMI/eDP/DP, les voies MIPI, le multiplexage de type C et les connecteurs réels.
5. **Target OS:** Valider séparément les pilotes Linux et Android, les composants de l'espace utilisateur, le réglage des caméras et les cadres d'application.

La [documentation du codec vidéo ArmSoM](https://docs.armsom.org/advanced-manual/rockchip-video-codec) peut informer un plan de test. Sa présence n'établit pas qu'une charge de travail particulière a été transférée simultanément.

## 4. Prendre la mémoire, le réseautage et le stockage jusqu'au niveau de la carte {#4-take-memory-networking-and-storage-down-to-board-level}

La limite d'adresse en silicium n'est pas une option RAM purchasable. Poids budgétaires, activations, entrées, sorties, tampons vidéo et salle de tête du système d'exploitation pour l'inférence. Pour les charges de travail du NAS, inclure les écritures soutenues, le réseau, le comportement et la température du système de fichiers.

| Raccourci fréquent | Que faire pour établir |
| --- | --- |
| Deux MAC signifient deux ports réseau utilisables | PHYs, modes d'interface, connecteurs, pilotes et vitesse de la carte |
| PCIe, SATA et les comptes USB peuvent être ajoutés | Partage Combo-PHY, attribution des voies et restrictions d'utilisation simultanée |
| UFS support signifie qu'un conseil peut accepter UFS | Pads, puissance, soutien de démarrage et le BOM réel |
| Un contrôleur CAN se connecte directement au bus | Émetteurs-récepteurs, isolation, terminaison et arbre de dispositifs |
| Un module expose automatiquement chaque interface SoC | Module de sortie, routage du support, niveaux de tension et logiciels |

Pour un module comme CM5, maintenez des listes d'interfaces de modules et de porteurs séparées. Pour une carte Sige complète, commencez par son schéma et ses connecteurs. Ne jamais combler une lacune de spécification en utilisant les fonctionnalités d'une autre puce.

## 5. Conservez un dossier de sélection évaluable {#5-keep-a-reviewable-selection-record}

La comparaison fournie énumère ces éditions de fiches techniques. Ils sont **le fondement déclaré de l'auteur source**, pas une allégation que chaque édition énumérée a été obtenue et cochée page par page ici. Les mémoires officiels d'autres révisions servent de contre-vérifications, et non de remplacements silencieux.

| Modèle | Édition répertoriée dans la source fournie |
| --- | --- |
| RK3588 | V1.8 · 20240821 |
| RK3576 | V1.3 · 20240826 |
| RK3572 | V1.0 · 20260324 |
| RK3562 | V2.0 · 20241104 |
| RK3568 / RK3568B2 | V2.1 · 20240621 |
| RK3566 | V1.4 · 20240621 |
| RK3399 | V1.8 · 20180529 |
| RK3326 | V1.4 · 20190110 |
| PX30 | V1.2 · 20190110 |

Enregistrez le suffixe de puce complet, la révision du tableau, la configuration RAM/stockage, la révision schématique, la version SDK, le commit du noyau, NPU Runtime, la charge de travail, les résultats et les éléments non résolus. En particulier, conserver les distinctions entre RK3568B2 et RK3568, et entre RK3588 et RK3588S.

## 6. Passer d'une liste restreinte à un prototype ArmSoM {#6-move-from-a-shortlist-to-an-armsom-prototype}

Valider un véritable pipeline commercial sur un conseil de développement avant de choisir un module et une carte porteuse. Utilisez vos propres données pour la vision, le panneau cible pour l'affichage et un trafic soutenu pour le stockage. Inclure la chaussure froide, la récupération de la perte de puissance, les longs essais et la régression de mise à niveau plutôt que de qualifier un design d'une démo réussie.

Écrivez la conclusion comme les contraintes rencontrées et les lacunes restantes, pas une puce gagnante universelle. Références: [article de neuf puces fourni](https://mp.weixin.qq.com/s/Li61_e6BUuoQ_YPQWkJuKg), le matériel officiel lié ci-dessus et la documentation ArmSoM pertinente.

## Produits et lectures complémentaires {#products-and-further-reading}

Commencez une évaluation de ArmSoM avec le RK3588 -sur base [Sige7](https://www.armsom.org/sige7), [AIM7](https://www.armsom.org/aim7) ou [ LM7](https://www.armsom.org/lm7) ou RK3576 - basée sur [ CM5](https://www.armsom.org/cm5) et [Sige5](https://www.armsom.org/sige5) . Vérifiez les interfaces et les images disponibles dans le [Sige7](https://docs.armsom.org/armsom-sige7), [CM5](https://docs.armsom.org/armsom-cm5) et [Sige5](https://docs.armsom.org/armsom-sige5) documentation. Ces liens soutiennent la sélection des produits; ils ne certifient pas toutes les combinaisons SDK discutées ici.
