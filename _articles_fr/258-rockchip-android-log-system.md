---
title: 'Rockchip Android Log System: Exceptions, Gestion de la panique et des journaux'
description: 'Rockchip Android Log System: Exceptions, Gestion de la panique et des journaux'
excerpt: 'Rockchip Android Log System: Exceptions, Gestion de la panique et des journaux'
translation_key: 258-rockchip-android-log-system
slug: 258-rockchip-android-log-system
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
- journal
- panique
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Android Log System: Exceptions, Gestion de la panique et des journaux

Référence de la plateforme ArmSomM : contenu technique complet de la puce de roche 8 pages Android LOG System Introduction. Son nom de fichier n'a pas de suffixe de langue, mais le texte est chinois; il n'y a pas de source anglaise séparée. Les traductions en anglais, en russe et en allemand sont complètes, en utilisant les quatre captures d'écran originales annotées par les Chinois avec des instructions localisées. La couverture indique V1.1.0 alors que la dernière version technique interne est v1.2.0; cette différence est conservée et le corps réel est utilisé. Le tableau ci-dessous indique la portée de la source, et non le support vérifié pour chaque panneau ArmSoM.

| Produit | Noyau |
| --- | --- |
| ALL | linux-5.10 |

## Aperçu du système RK LOG {#rk-log-system-overview}

RK Log est un système de logage déclenché par des événements conçu pour répondre aux besoins suivants.

1. Il fonctionne dans les constructions utilisateur. Pour éviter une archivage excessive, des journaux d'exception sont générés lorsqu'une exception se produit; les enregistrements de démarrage sont décrits séparément ci-dessous.

2. Après une panique et un redémarrage du noyau, il enregistre les informations du noyau depuis la panique précédente.

3. Une fois Android a commencé, il capture des journaux pour Android exceptions telles que le crash du système, ANR, chien de garde, lowmem et pierre tombale.

4. Tous les journaux sont stockés dans `/data/user_de/0/com.android.shell/files/bugreports`. Récupérer par adb ou copier-les sur une clé USB ou une carte SD. Pour la copie USB/SD, utilisez l'application native Android Files. Activer les options de développeur d'abord, puis suivre les captures d'écran originales ci-dessous.

Étape 1: Ouvrez les paramètres et sélectionnez Stockage.

![Étape 1: Ouvrez les paramètres et sélectionnez Stockage.](/assets/localized/figures/en/b7d1c306bb5e9000b543.webp)

Étape 2: Dans Stockage, sélectionnez Documents et autres pour parcourir les documents.

![Étape 2: Dans Stockage, sélectionnez Documents et autres pour parcourir les documents.](/assets/localized/figures/en/80d9fb4d5eead9043c4c.webp)

Étape 3 : Dans Documents, appuyez sur le bouton de menu supérieur gauche ou glissez de gauche à droite pour ouvrir le menu.

![Étape 3 : Dans Documents, appuyez sur le bouton de menu supérieur gauche ou glissez de gauche à droite pour ouvrir le menu.](/assets/localized/figures/en/0f4a891fcb29fbfe8aa7.webp)

Étape 4: sélectionnez les rapports de bogue pour lister les journaux capturés. Le gestionnaire de fichiers peut les copier ou les supprimer. Vérifier si les journaux nécessaires sont exportés avec succès avant de les supprimer.

![Étape 4: sélectionnez les rapports de bogue pour lister les journaux capturés. Le gestionnaire de fichiers peut les copier ou les supprimer. Vérifier si les journaux nécessaires sont exportés avec succès avant de les supprimer.](/docs/rockchip-android-log-system/assets/unspecified-p006-figure-01.webp)

5. Le lien symbolique `bugreports` dans le répertoire racine pointe vers `/data/user_de/0/com.android.shell/files/bugreports`, de sorte que les fichiers peuvent être récupérés directement via `/bugreports/`:

```text
rk3588_s:/ $ ls bugreports -l
lrw-r--r-- 1 root root 50 2022-09-16 07:36 bugreports -> /data/user_de/0/com.android.shell/files/bugreports
```

## Guide d'utilisation {#usage-guide}

Chaque exception produit un fichier ZIP dont le nom commence par une date. Triez par temps pour trouver les journaux les plus récents déclenchés, par exemple :

```text
rk3588_s:/ $ ls bugreports/
2023-03-14-10-04-27-SYSTEM_BOOT.zip  2023-03-14-10-04-30-TOMBSTONE.zip
2023-03-14-10-04-34-TOMBSTONE.zip  2023-03-14-10-04-39-system_app_crash.zip
```

### Démarrer et redémarrer Android {#boot-and-android-restart}

Un journal de démarrage est généré lorsque le périphérique démarre :

```text
rk3588_s:/ $ ls bugreports/
2023-03-14-10-04-27-SYSTEM_BOOT.zip
```

Les fichiers datés après ce fichier appartiennent à la session de démarrage actuelle. Si Android redémarre, un fichier contenant SYSTEM_RESTART dans son nom est généré:

```text
rk3588_s:/ $ ls bugreports/
2023-03-14-09-12-03-SYSTEM_RESTART.zip
```

Ces noms de fichiers identifient quand le système a démarré et quand Android a redémarré.

### Redémarrage et pendaison du noyau {#kernel-reboot-and-hangs}

Pour le noyau, le focus est en train de redémarrer et de se accrocher. Avec les valeurs par défaut de RK décrites dans la source, seules certaines situations, telles que les défauts de segment, provoquent une panique et redémarrent ; le verrouillage dur, le verrouillage souple ou le décrochage rcu peuvent laisser le système accroché. Si une connexion série est disponible, utilisez l'outil fiq à travers lui pour collecter plus de journaux. Sinon, la source recommande de permettre les options suivantes pour redémarrer et collecter des journaux :

```diff
+CONFIG_BOOTPARAM_HUNG_TASK_PANIC=y
+CONFIG_BOOTPARAM_SOFTLOCKUP_PANIC=y
+CONFIG_BOOTPARAM_HARDLOCKUP_PANIC=y
+CONFIG_BOOTPARAM_RCU_STALL_PANIC=y
```

Les correctifs et SDK décrits par la source n'autorisent ces options que par défaut dans les compilations utilisateur. Pour les activer dans une compilation userdebug, ajoutez les options pertinentes à `arch/arm64/configs/rockchip_defconfig`. Exemple d'exception capturée :

```text
rk3588_s:/ $ ls bugreports/
2022-09-24-09-58-10-kernel_panic.zip
```

Cette archive contient le journal de panique détaillé du noyau.

### Types d'exceptions Android {#android-exception-types}

| Exception | Signification |
| --- | --- |
| TOMBSTONE | Crash de couches autochtones |
| system_server_crash | Crash de service système |
| system_server_anr | Service système ANR |
| system_server_lowmem | Faible mémoire |
| system_server_watchdog | Exception pour chien de garde system_server |
| SYSTEM_RESTART | redémarrage Android |
| system_app_crash | Système app force fermer |
| system_app_anr | App système ANR |
| system_server_wtf | Erreur de cadre sévère Android; wtf signifie Qu'est-ce qu'une terrible défaillance |
| data_app_anr | ANR dans une application installée par l'utilisateur |
| data_app_crash | Crash dans une application installée par l'utilisateur |
| data_app_wtf | wtf dans une application installée par l'utilisateur |

Les contrôles de propriété `persist.sys.rklog.level` qui exceptions sont saisis. Une valeur de 0 désactive les journaux d'exception Android-couche, ne laissant que les journaux d'exception de panique du noyau. La valeur par défaut est 7. Les définitions suivantes sont données :

```c
enum {
    DROPBOX_SYSTEM_SERVER_CRASH = 1,
    DROPBOX_SYSTEM_SERVER_ANR = 2,
    DROPBOX_SYSTEM_SERVER_LOWMEM = 3,
    DROPBOX_SYSTEM_SERVER_WATCHDOG = 4,
    DROPBOX_SYSTEM_RESTART = 5,
    DROPBOX_SYSTEM_APP_CRASH = 6,
    DROPBOX_SYSTEM_APP_ANR = 7,
    DROPBOX_SYSTEM_SERVER_WTF = 8,
    DROPBOX_SYSTEM_APP_WTF = 9,
    DROPBOX_DATA_APP_ANR = 10,
    DROPBOX_DATA_APP_CRASH =11,
    DROPBOX_DATA_APP_WTF = 12,
    DROPBOX_MAX_ENTRY,
};
```

`persist.sys.rklog.level=7` permet DROPBOX_SYSTEM_APP_ANR et les entrées précédentes dans la boîte de dépôt du dénombrement : un seuil ordonné, pas un bitmask. La pierre tombe par défaut à moins que `persist.sys.rklog.level=0`. Le dénombrement contient également DROPBOX_SYSTEM_APP_WTF=9, non énuméré séparément dans la prose source; sa définition est conservée. Le type d'exception est inclus dans le nom du fichier journal, par exemple:

```text
2022-09-24-09-58-17-SYSTEM_BOOT.zip     2022-09-24-09-58-10-kernel_panic.zip
2022-09-24-09-55-10-system_app_crash.zip   2022-09-24-09-58-24-system_app_crash.zip
2022-09-24-09-55-16-system_app_crash.zip   2022-09-24-10-01-24-system_app_crash.zip
```

### Limite de stockage et nettoyage {#storage-limit-and-cleanup}

Les journaux résident dans `/data/user_de/0/com.android.shell/files/bugreports`. La source limite la taille des fichiers produits par ce système de logarithme à environ 300M. Configurez-le en utilisant `dumpstate.max_log_size`, en M; 200 signifie 200M. Modifier la propriété par défaut dans `frameworks/native/cmds/dumpstate/dumpstate.rc`. Les plus anciens journaux sont supprimés lorsque la limite est dépassée. Filtrer les journaux par la date dans leurs noms de fichiers. La source recommande de nettoyer le répertoire après avoir récupéré les journaux nécessaires; d'abord vérifier que les fichiers exportés sont complets et conserver toute sauvegarde requise.

### Dédoublement répété à l'exception {#repeated-exception-deduplication}

Pour éviter les logs excessifs d'une exception récurrente, le système vérifie si la même exception est survenue depuis le démarrage actuel. Si oui, il attend 5 minutes avant de générer une autre log. Par exemple, des erreurs identiques répétées de system_server_wtf pointant vers le même emplacement ne produisent qu'un seul log en 5 minutes.

## Portée et précautions {#scope-and-precautions}

Ces comportements et par défaut appartiennent au SDK source/patchs et linux-5.10, pas tous les firmware Android ou ArmSoM. Les options panoramiques transforment certaines accroches en reboots, affectant la disponibilité et potentiellement perdant des données non enregistrées; valider contre le noyau correspondant. Le premier signe `+` dans le bloc de configuration a ajouté des lignes de patch, pas une partie des noms d'option. Les journaux peuvent contenir des identifiants d'appareil, des données d'application et d'autres informations sensibles; les examiner et les protéger avant d'exporter ou de partager. Aucun changement de configuration, injection de défauts, suppression de fichiers ou tests matériels n'a été effectué.

[Rockchip](https://www.rock-chips.com/) · [ArmSoM](https://docs.armsom.org/)

{% endraw %}
