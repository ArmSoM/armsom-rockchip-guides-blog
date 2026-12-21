---
title: 'Outil de test d''usine Rockchip Box : configuration fonctionnelle, vieillissante et numéro de série'
description: 'Outil de test d''usine Rockchip Box : configuration fonctionnelle, vieillissante et numéro de série'
excerpt: 'Outil de test d''usine Rockchip Box : configuration fonctionnelle, vieillissante et numéro de série'
translation_key: 266-rockchip-box-factory-test-tool
slug: 266-rockchip-box-factory-test-tool
lang: fr
date: '2026-10-30'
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

Cet article conserve le corps technique de RK-YH-YF-501, Instructions pour l'outil d'essai d'usine V3.0. La source enregistre la compatibilité avec Android 4.4 et plus tard et Android Q support, mais son entrée calculatrice se réfère à V4.0; cette différence est conservée. Pour ArmSoM, il s'agit d'une référence de plateforme Rockchip Android SDK: vérifier le tableau, SoC, BSP, outils et versions du noyau. Le comportement LED, clé et Framework nécessite une adaptation du produit; aucun test matériel ArmSoM n'a été effectué. Les trois chiffres proviennent du PDF chinois; aucun chiffre anglais distinct n'a été fourni. Voir la [documentation officielle ArmSoM](https://docs.armsom.org/).

## 1 Aperçu général {#1-overview}

L'outil contrôle les appareils de production et la stabilité du vieillissement à long terme. Un lecteur USB ou SDCard déclenche le test d'un PCCA ou d'un périphérique complet utilisant un firmware complet. Les tests fonctionnels couvrent WIFI, BT, LAN, SD, USB, HDMI, son de gauche / droite, clés, LED et CVBS. Les tests de vieillissement couvrent Cpu, Vpu, Gpu et Mémoire.

## 2 Essais fonctionnels {#2-functional-tests}

### 2.1 Aperçu de l'interface {#21-interface-preview}

![Interface d'essai fonctionnel, source chinoise p. 6.](/assets/localized/figures/en/73324c48a2f225386c22.webp)

Interface d'essai fonctionnel, source chinoise p. 6.

### 2.2 Configuration {#22-configuration}

Créer `Factory_Test.ini`. Définissez un élément `activated` à `0` pour le désactiver ou `1` pour l'activer. Chaque élément prend en charge le raccourci de réessai `test_key` : `test_key = 1` signifie appuyer sur la touche de télécommande 1 réteste les éléments échoués. Les paramètres et les commentaires de source ci-dessous sont conservés, y compris les slashs répétés.

```ini
[WIFI]
activated = 1 //是否启用该测试项，1：开启， 0：禁用
wifi_ap = zhangwen //测试使用的 Wifi Ap 名称
password = //Wifi Ap 密码
connect = 1 //是否连接 wifi 测试，1：连接 AP, 0：不连接
db_start = -30 //信号强度范围
db_end = -70 //信号强度范围

[BT]
activated = 1 //是否启用该测试项，1：开启， 0：禁用
bt_name = //配置指定蓝牙名称，默认为空

[LAN]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
[SD]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
[USB]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
[HDMI]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
[CHNL]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
[LED]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
[REST]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
[CVBS]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
```

Paramètres WIFI : `wifi_ap` est le nom AP, `password` est son mot de passe et `connect = 1` se connecte à l'AP alors que `0` ne le fait pas. `db_start` et `db_end` définissent la plage de résistance au signal. BT `bt_name` spécifie un nom de périphérique Bluetooth et par défaut vide. `CHNL` est un audio de gauche/droite; `REST` est le nom de la section source pour les tests RESET.

### 2.3 Chiffrer la configuration {#23-encrypt-the-configuration}

Exécutez `EncryptTool` dans le répertoire `EncryptTool`, cliquez sur Chiffrer et sélectionnez `Factory_Test.ini`. L'outil crée `Factory_Test_Signed.bin` dans le même répertoire ; le renommer en `Factory_Test.bin`.

![EncrypterTool, source chinoise p. 8.](/assets/localized/figures/en/013e1d85290c0491827e.webp)

EncrypterTool, source chinoise p. 8.

### 2.4 Début des essais fonctionnels {#24-start-functional-testing}

Copier `Factory_Test.bin` à la racine du lecteur SDCard ou USB. L'insérer dans l'appareil démarre automatiquement les tests fonctionnels.

### 2.5 Comportement d ' essai {#25-test-behavior}

| Article | Décision et notes |
|---|---|
| Wifi | Recherche automatique de l'AP configuré, se connecte si configuré, détermine et affiche le résultat; les raisons de défaillance apparaissent dans les remarques. |
| Bluetooth | Recherche automatique des périphériques Bluetooth. Si un nom est configuré, il faut trouver le périphérique; sinon, tout périphérique Bluetooth découvert passe. L'interface affiche le résultat. |
| Lan | Obtient automatiquement une adresse IP pour déterminer et afficher le résultat. |
| SDCard | Vérifie automatiquement les lectures/écritures de fichiers et affiche le résultat. |
| USB | Vérification automatique des lectures/écritures de fichiers; remarques liste des résultats individuels lorsque plusieurs ports USB existent. |
| HDMI | Inspectez manuellement la vidéo automatiquement jouée. Lecture normale sans lignes égarées ou autres défauts passe. Source par défaut : `/sdcard/Aging_Test_Video.mp4`. |
| CVBS | Vérifiez manuellement que la commutation automatique vers CVBS éteint l'écran HDMI et s'affiche sur l'écran CVBS. |
| CHNL | Écouter manuellement : voix masculine sur la voix gauche et voix féminine sur la voix droite. |
| LED | Observez manuellement les clignotements réguliers de LED. Ceci est spécifique au produit : ajoutez un nœud de commande LED du noyau ou définissez le nouveau chemin de nœud dans `persist.sys.leds_path`. |
| RESET | Tenez RESET à l'arrière du tableau. Un passe rejette le dialogue et affiche le succès. Une cartographie clé spécifique à un produit est nécessaire. |

L'adresse Mac affichée est par défaut à l'adresse Ethernet.

## 3 Tests de vieillissement {#3-aging-tests}

### 3.1 Aperçu de l'interface {#31-interface-preview}

![Interface test-vieillissement, source chinoise p. 11.](/docs/rockchip-box-factory-test-tool/images/cn-p011-1.webp)

Interface test-vieillissement, source chinoise p. 11.

### 3.2 Configuration {#32-configuration}

Créer `Aging_Test.ini`. Le verrouillage commande si les essais fonctionnels doivent passer en premier. Pour la production de volume, intégrer des vidéos dans le firmware sous `system/usr/` ou `/sdcard/` pour éviter de les copier sur de nombreux lecteurs USB ou SDCards.

Le corps dit V4.0 et plus tard peut ouvrir l'écran vieillissant en entrant `000.=` dans la calculatrice Android. Ceci diffère de la housse V3.0; vérifier l'outil réel. Les vidéos doivent déjà exister ou le vieillissement du VPU ne peut pas commencer. Les deux par défaut sont `/sdcard/Aging_Test_Video.mp4` et `/sdcard/Aging_Test_Video_Float.mp4`; les sources sous `system/usr/` ont priorité.

```ini
[FactoryTest]
required = 0 ////是否必须要通过功能测试后，才能进行老化测试。
///// 1：必须通过功能测试， 0：不必通过功能测试
```

`required = 1` nécessite un test fonctionnel; `0` ne le fait pas.

### 3.3 Chiffrer la configuration {#33-encrypt-the-configuration}

Suivez la procédure de cryptage d'essai fonctionnel; le fichier final est `Aging_Test.bin`.

### 3.4 Début du vieillissement {#34-start-aging}

Placez `Aging_Test.bin` dans la racine SDCard/USB-drive et insérez-la pour démarrer automatiquement. Les LED rouges et vertes clignotent ensemble pendant le démarrage. Six secondes après la sortie d'un programme anormal, les deux restent allumés; sur les erreurs de test, les deux s'éteignent. Ces états LED nécessitent une configuration spécifique au produit.

### 3.5 Vieillissement des sorties {#35-exit-aging}

Pour éviter les sorties accidentelles de télécommande, appuyez sur HOME pour revenir au bureau. Ce n'est pas générique et nécessite de faire correspondre les changements au Cadre SDK.

## 4 Disposition des numéros de série {#4-serial-number-provisioning}

### 4.1 Configuration {#41-configuration}

Créer `SN_Test.ini`. `adb_enable = 1` active ADB; `0` la désactive.

```ini
[ADB]
adb_enable = 1 //开启或关闭 ADB 1：开启，0：关闭
```

### 4.2 Chiffrer la configuration {#42-encrypt-the-configuration}

Utilisez la procédure de cryptage d'essai fonctionnel pour produire `SN_Test.bin`.

### 4.3 Activer la fourniture de fournitures {#43-enable-provisioning}

Placez `SN_Test.bin` dans la racine SDCard/USB-drive. L'insérer permet automatiquement la création d'un outil externe d'écriture de numéro de série. Un autre outil écrit le numéro; cette opération permet uniquement ADB et peut être personnalisée.

**Si les trois fichiers de configuration partagent un seul lecteur USB, seuls les tests fonctionnels commencent par défaut.**

{% endraw %}
