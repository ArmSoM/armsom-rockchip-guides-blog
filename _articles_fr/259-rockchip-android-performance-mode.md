---
title: Configuration du mode de performance Android Rockchip
description: Configurez les noms de paquets package_performance.xml et activez les valeurs, avec des instructions complètes d'élaboration et de sortie et la différence de source odm/oem.img.
excerpt: Configurez les noms de paquets package_performance.xml et activez les valeurs, avec des instructions complètes d'élaboration et de sortie et la différence de source odm/oem.img.
translation_key: 259-rockchip-android-performance-mode
slug: 259-rockchip-android-performance-mode
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Référence de la plateforme ArmSoM basée sur le document bilingue RK-SM-YF-204 V1.1. La source indique Android 8.1 et plus tard, avec V1.1 mis à jour pour Android Q; il s'agit d'une portée SDK historique, pas de support assurance pour chaque nouvelle version ou ArmSoM board. Aucune carte validée, SoC ou version du noyau n'est spécifiée. Vérifiez si le BSP Android réel implémente `package_performance.xml`. Aucun essai de matériel, de puissance ou de performance n'a été effectué; permettre un mode pour une application particulière n'est pas en soi un résultat mesuré. La source n'a pas d'illustrations techniques; le code de configuration reste copiable.

## 1. Aperçu général {#1-overview}

Ce document décrit comment accélérer et améliorer les performances pour des applications particulières, comme Antutu.

## 2. Méthode de démarrage rapide {#2-quick-start-method}

### 2.1 Activer et désactiver {#21-enable-and-disable}

Configurez `package_performance.xml` sous `device/rockchip/rk3xxx/` et ajoutez le nom de paquet nécessitant un mode performance à son nœud. La source donne le formulaire de commande suivant pour obtenir le nom du paquet. `file_path.apk` est le détenteur de la source; vérifiez le chemin réel avant d'utiliser:

```shell
aapt dump badging (file_path.apk)
```

La source a des modèles de placeholder chinois et anglais équivalents. Cette édition utilise l'original anglais; les valeurs descriptives ne sont pas des paramètres déployables:

```xml
<app package="the package name" mode="whether to enable the speedup, 1 means enable, 0 means disable"/>
```

Définissez `package` dans le nom du paquet d'applications. `mode="1"` permet l'accélération et `mode="0"` la désactive. La source utilise Antutu comme exemple :

```xml
<app package="com.antutu.ABenchMark" mode="1"/>
<app package="com.antutu.benchmark.full" mode="1"/>
```

Le fichier est emballé dans l'image du firmware pendant la compilation.

### 2.2 Résultat de compilation {#22-compiling-result}

Après la compilation, le fichier de configuration est affiché sur la partition `odm` (`$OUT/odm/etc/`). Les deux langages sources vous indiquent de flasher `oem.img` après l'avoir ajouté pour que la configuration prenne effet.

> Numéro éditorial : le chemin `odm` et le nom de fichier `oem.img` coexistent dans les deux langues sources ; ce dernier n'est pas changé en `odm.img`. Vérifier les règles d'emballage SDK cible et la cartographie de partition réelle. Aucun flash n'a été effectué.

Fond d'outillage officiel : [Android SDK Build Tools](https://developer.android.com/tools/releases/build-tools). Cela ne permet pas de vérifier l'efficacité ou la mise en œuvre du mode de performance dans un PSF Rockchip.

{% endraw %}
