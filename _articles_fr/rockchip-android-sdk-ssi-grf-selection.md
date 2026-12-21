---
title: 'Choisir un SDK Android Rockchip: SDKs complets, SSI et GRF expliqué'
description: Comprendre la livraison système/vendor Android, lire une matrice de version source, identifier les images installées et définir un plan reproductible d'acceptation de mise à niveau ArmSoM.
excerpt: Comprendre la livraison système/vendor Android, lire une matrice de version source, identifier les images installées et définir un plan reproductible d'acceptation de mise à niveau ArmSoM.
translation_key: rockchip-android-sdk-ssi-grf-selection
slug: rockchip-android-sdk-ssi-grf-selection
lang: fr
date: '2026-11-17'
author: ArmSoM
category: android
products: []
reference_products:
- Sige7
- AIM7
- LM7
- CM5
- Sige5
tags:
- Android
- SDK
- SSI
- GRF
- RK3588
- RK3576
- RK3572
content_type: platform-reference
evidence_label: Référence de la plateforme
image: /assets/engineering-guides-20261117/android-sdk-en.webp
social_image: /assets/engineering-guides-20261117/android-sdk-en.webp
social_image_alt: 'Mises à niveau Android : identifier le modèle de livraison'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

**Si vous demandez quelle version Android une puce Rockchip peut fonctionner, demandez aussi si la livraison est un SDK complet ou livré séparément système et composants matériels.** Un numéro de version Android n'identifie pas la mise en page source, construire point d'entrée, base du fournisseur ou procédure de mise à niveau.

Ce guide prend en charge la sélection et la livraison de projets ArmSoM Android. La matrice ci-dessous est un instantané fourni par des tiers, pas une liste de téléchargement d'images ArmSoM, une liste de certification GMS ou un engagement actuel du fabricant. La documentation de la carte, les notes de libération SDK et les résultats des tests régissent un produit réel.

![Mises à niveau Android : identifier le modèle de livraison](/assets/engineering-guides-20261117/android-sdk-en.svg)

## 1. Trois termes à différents niveaux {#1-three-terms-at-different-levels}

| Durée | Définition technique | Ce que cela ne signifie pas |
| --- | --- | --- |
| SDK complet | Une livraison fournit les intrants du système et du matériel | Chaque conseil fonctionne sans intégration |
| SSI | Image du système partagé | Tout fournisseur peut être associé à n'importe quel système |
| GRF | Exigences de Google Geler, concernant les exigences des fournisseurs gelés | Un fichier firmware qui remplace tous les pilotes |

SSI permet la réutilisation du système sur les appareils compatibles, tandis que le système, system_ext, produit et fournisseur/odm conservent l'interface et les contraintes de compatibilité. [AOSP SSI](https://source.android.com/docs/core/architecture/partitions/shared-system-image)

Les ingénieurs BSP se concentrent sur les HAL, VINTF, le noyau et les ressources de la carte. Les équipes d'application se concentrent sur le comportement du cadre, les autorisations, les changements ABI et API. Les constructions séparées ne suppriment pas la nécessité de régresser les deux côtés ensemble.

## 2. Lire la matrice de version comme un instantané source {#2-read-the-version-matrix-as-a-source-snapshot}

Les éléments suivants conservent les gammes de puces fournies comme pistes pour trouver des paquets de libération. La source est datée du **2026-11-06**. Toutes les branches correspondantes n'ont pas été obtenues et construites ici; les combinaisons Android 16/17 ne sont pas présentées comme support vérifié. Un tiret signifie qu'il n'est pas énuméré, qu'il n'est pas impossible de le faire.

| Famille des puces | Source: Versions Android en SDKs complets | Source: version Android avec SSI + GRF |
| --- | --- | --- |
| RK3572 / RK3572S | 16 | 17 |
| RK3576 | 14, 15 | 16, 17 |
| RK3588 / RK3588S | 12–15 | 16, 17 |
| RK3568 / RK3566 | 11–15 | 16, 17 |
| RK3562 | 13–15 | 16, 17 |
| RK3399 | 6–15 | 16, 17 |
| RK3399PRO | 8, 9 | — |
| RK3326 / RK3326-S | 8–15 | 16, 17 |
| PX30 / PX30-S | 8–15 | 16, 17 |
| RK3368 | 5–11 | — |
| RK3288W | 5–12 | — |
| RK3126C | 8–10 | — |
| RK312X | 5–7 | — |
| PX5 | 6, 8 | — |
| PX3SE | 7 | — |

Une plage ne permet pas d'établir chaque libération mineure, carte ou périphérique. La table Android par version séparée de la source mentionne également RK3528 en dehors de cette liste de puces ; cette incohérence n'est pas utilisée pour ajouter une promesse de support. Obtenir le manifeste exact, les notes de relâchement et l'image du produit avant d'acheter ou de mettre à niveau.

## 3. Vérifier les différences de branche Android 16/17 {#3-verify-android-1617-branch-differences}

La source décrit Android 16 pour RK3572 comme un SDK complet et plusieurs autres plateformes comme SSI jumelé avec Android 14 fournisseur. Cela décrit les livraisons étudiées; il ne peut pas être déduit de la version principale Android seul. Les noms tels que `rk3572_a16-*`, `ssi_16_arm64`, `rkbuild` et `build.sh -M / -T` doivent être vérifiés dans le SDK réel.

La source énumère ces exigences des fournisseurs Android 17, conservées **pour la traçabilité seulement**:

| Plateforme | SDK fournisseur | Source libération minimale | Sortie SSI |
| --- | --- | --- | --- |
| RK3572 | Android 16 | RKR5+ | RKR1 / RKR2 |
| RK3588 / RK3576 | Android 14 | RKR9+ | RKR1 / RKR2 |
| RK3568 / RK3566 / RK3562 / RK3399 / RK3326 / PX30 | Android 14 | RKR10+ | RKR2 |

Niveau API Android et niveau API fournisseur ne sont pas interchangeables systèmes de numérotation. AOSP spécifie des identifiants séparés de congélation d'interface fournisseur-API. [AOSP API flags](https://source.android.com/docs/core/architecture/api-flags)

## 4. Inspectez le dispositif, puis épinglez la source {#4-inspect-the-device-then-pin-the-source}

```bash
adb shell getprop ro.build.fingerprint
adb shell getprop ro.vendor.build.fingerprint
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.sdk
adb shell getprop ro.product.first_api_level
adb shell getprop ro.board.first_api_level
adb shell getprop ro.board.api_level
adb shell getprop ro.vendor.api_level
adb shell getprop ro.board.api_frozen
adb shell uname -a
```

Enregistrer une propriété vide comme indisponible plutôt que de remplacer la version Android système. `ro.build.version.release` identifie la version système, et non l'origine du fournisseur. Conserver les empreintes digitales, la version du noyau, les hachages d'image et la révision du tableau.

Inspectez un SDK que vous possédez déjà depuis sa racine:

```bash
repo manifest -r -o manifest-pinned.xml
find device/rockchip -name AndroidProducts.mk -o -name BoardConfig.mk
rg -n 'ssi_16_arm64|rk3572_a16|GRF|VINTF|PRODUCT_SHIPPING_API_LEVEL' \
  device/rockchip build.sh
rg -n 'getopts|rkbuild|merge|vendor|system' build.sh
```

`repo manifest` écrit un enregistrement de révision local. Ces commandes ne construisent ni ne flashent. Un chemin manquant indique une disposition différente de la branche : trouvez d'abord ses instructions de sortie. Ne jamais supposer que les cibles de déjeuner d'un autre SDK ou les options `build.sh` s'appliquent.

## 5. Diviser le travail entre les deux voies de développement {#5-divide-work-across-the-two-development-paths}

| Travail | Contrôles côté système | Contrôles du côté matériel |
| --- | --- | --- |
| Mise à jour de l'application | Autorisations, limites de fond, API framework, WebView | Comportement de la caméra, des médias et du capteur HAL |
| Nouveau carte porteuse | Drapeaux de caractéristiques et configuration du produit | DTS, puissance, horloges, affichage, toucher et réseau |
| Assemblage d'images | Contenu de la partition, signature, ATO et retour | compatibilité boot/vendor/odm, VINTF et noyau |
| Entretien | Mises à jour de sécurité et dépendances des applications | Corrections BSP, firmware, pilotes et mises à jour des fournisseurs |

SSI peut réduire la maintenance dupliquée seulement lorsque la limite de compatibilité est maintenue. Remplacer `system.img` seul n'est pas une mise à niveau de plate-forme terminée. Désactiver AVB, SELinux ou les vérifications d'interface pour obtenir un démarrage n'est pas accepté.

## 6. Acceptation pour un projet ArmSoM {#6-acceptance-for-an-armsom-project}

Établir la base de référence de l'application sur une image de travail connue pour CM5/Sige5 ou Sige7/AIM7/LM7 avant d'évaluer une nouvelle combinaison SDK. Au-delà de la mise en marche, l'affichage et le toucher de couverture, la reconnexion réseau, les caméras, audio/vidéo, NPU, stockage, suspension/résume et OTA. Choisir des tests de compatibilité qui correspondent aux exigences du produit; réussir des tests et obtenir une certification commerciale sont des résultats différents.

Livrez un manifeste épinglé, des options de construction, un appariement système/vendeur/boot, un plan de signature et de retour, des résultats et des fonctionnalités non supportées. Cela transforme le support Android en une livraison reproductible plutôt qu'une réclamation de numéro de libération.

Sources : l'enquête [suppliée SDK/GRF](https://mp.weixin.qq.com/s/_M3UC7uYivdxHesFIhAVTw) et les références au POSA ci-dessus. Continuer avec [Android CA maintenance](/fr/articles/android-ca-trust-store-emudhra-audit/) et [VendorStorage integration](/fr/articles/rockchip-vendor-storage-android-aidl-guide/).

## Produits et lectures complémentaires {#products-and-further-reading}

Commencez une évaluation de ArmSoM avec le RK3588 -sur base [Sige7](https://www.armsom.org/sige7), [AIM7](https://www.armsom.org/aim7) ou [ LM7](https://www.armsom.org/lm7) ou RK3576 - basée sur [ CM5](https://www.armsom.org/cm5) et [Sige5](https://www.armsom.org/sige5) . Vérifiez les interfaces et les images disponibles dans le [Sige7](https://docs.armsom.org/armsom-sige7), [CM5](https://docs.armsom.org/armsom-cm5) et [Sige5](https://docs.armsom.org/armsom-sige5) documentation. Ces liens soutiennent la sélection des produits; ils ne certifient pas toutes les combinaisons SDK discutées ici.
