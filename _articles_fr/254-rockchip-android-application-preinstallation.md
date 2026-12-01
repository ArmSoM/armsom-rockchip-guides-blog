---
title: Rockchip Android Application Préinstallation
description: Rockchip Android Application Préinstallation
excerpt: Rockchip Android Application Préinstallation
translation_key: 254-rockchip-android-application-preinstallation
slug: 254-rockchip-android-application-preinstallation
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- Rockchip
- ArmSoM
- Android
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Android Application Préinstallation

Remplir les pages techniques 6 à 7 du document bilingue RK-SM-YF-203 V1.2. La portée technique est Android 8.1 et plus tard avec une mise à jour Android Q: la portée de source historique nécessitant la vérification cible-BSP. Chinois/Anglais suivent leur texte respectif, avec l'espacement en anglais supprimé par extraction réparé; le russe/allemand sont des traductions complètes. Il n'existe pas d'images/tables techniques. Les dates de couverture, les avertissements, les contacts, l'audience et l'historique des révisions sont supprimés. Aucune commande, aucun flash ou test matériel n'a été effectué.

Audit : les trois comportements d'installation, les répertoires d'entrée et les répertoires de sortie restent dans leur ordre d'origine ; la correspondance page-split est jointe. Aucun chemin de script source n'a été fourni, donc aucun n'est deviné. La source pair $OUT/oem avec odm/odm.img; conservez ceci et vérifiez le SDK cible. La restriction systémique et la référence native d'intégration mk restent. Flashing peut effacer les données : utiliser des appareils autorisés, sauvegarder et vérifier l'image. Ce document n'accorde pas de droits de redistribution pour les APK tiers.

<!-- source:bilingual p6 unit:0 -->

## 1 Aperçu général {#1-overview}

<!-- source:bilingual p6 unit:1 -->

Android pré-installation d'application pré-installe des applications tierces préparées dans Android lors de la configuration d'un produit selon les exigences du fabricant.

<!-- source:bilingual p6 unit:2 -->

La préinstallation comprend:

<!-- source:bilingual p6 unit:3 -->

1. Installez des applications qui ne peuvent pas être désinstallées.

<!-- source:bilingual p6 unit:4 -->

2. Installez des applications qui peuvent être désinstallées en permanence.

<!-- source:bilingual p6 unit:5 -->

3. Installez des applications qui sont automatiquement restaurées après une remise à zéro d'usine si précédemment désinstallées.

<!-- source:bilingual p6 unit:6 -->

## 2 Fonction activer l'instruction {#2-function-enable-instruction}

<!-- source:bilingual p6 unit:7 -->

### 2.1 Configuration et utilisation {#21-configuration-and-usage}

<!-- source:bilingual p6 unit:8 -->

Après source, entrez la commande suivante pour trouver le répertoire de cibles correspondant, comme device/rockchip/rk3126c/.

<!-- source:bilingual p6 unit:9 -->

```text
get_build_var TARGET_DEVICE_DIR
```

<!-- source:bilingual p6 unit:10 -->

Le répertoire cible contient trois dossiers :

<!-- source:bilingual p6 unit:11 -->

```text
1. preinstall
2. preinstall_del_forever
3. preinstall_del
```

<!-- source:bilingual p6 unit:12 -->

Elles correspondent respectivement aux types de données de l'aperçu. Mettre les applications dans le dossier approprié. Préférez les noms de fichiers APK en anglais et évitez les espaces.

<!-- source:bilingual p6 unit:13 -->

Après une marque réussie, les dossiers correspondants sont générés sous $OUT/oem:

<!-- source:bilingual p6 unit:14 -->

```text
1. bundled_persist-app
2. bundled_uninstall_gone-app
3. bundled_uninstall_back-app
```

<!-- source:bilingual p6 unit:15 -->

Ces données correspondent également aux types décrits dans l'aperçu.

<!-- source:bilingual p7 unit:16 -->

Après avoir clignoté, le système installe automatiquement ces applications dans les répertoires correspondants.

<!-- source:bilingual p7 unit:17 -->

Note : la préinstallation des applications avec systemuid n'est pas prise en charge. Utilisez la méthode native Android pour écrire le fichier mk; voir l'intégration sous fournisseur/rochechip/common/apps/RkDeviceTest/.

<!-- source:bilingual p7 unit:18 -->

### 2.2 Résultat de compilation {#22-compiling-result}

<!-- source:bilingual p7 unit:19 -->

Après la compilation, les fichiers de configuration sont affichés sur la partition odm (OUT/oem/). Après les avoir ajoutés, assurez-vous que odm.img est clignoté pour qu'ils prennent effet.

{% endraw %}
