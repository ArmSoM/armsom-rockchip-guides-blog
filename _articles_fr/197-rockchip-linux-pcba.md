---
title: Guide de développement de test PCBA Linux Rockchip
description: Guide de développement de test PCBA Linux Rockchip — V1.2.0
excerpt: Guide de développement de test PCBA Linux Rockchip
translation_key: 197-rockchip-linux-pcba
slug: 197-rockchip-linux-pcba
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: system
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- PCBA
- Construire la racine
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide de développement de test PCBA Linux Rockchip

D'après le profil chinois/anglais RK-KF-YF-301 V1.2.0 (2025-12-13), en utilisant le chinois comme référence technique et en comparant ApplicationNote English V1.1.2 (2021-07-30). Tous les chapitres techniques, protocoles, paramètres, code et captures d'écran sont conservés, les flux hérités étant distingués. Cette référence de plate-forme ArmSoM nécessite de vérifier le tableau, SoC, SDK/BSP et les périphériques. Aucun test, flash ou commande de périphérique n'a été exécuté. Le flux de récupération utilise wipe_all pour formater les données utilisateur; il n'est pas simplement un redémarrage.

Tableau de produits source: RK3328, RK3326, RK3358, PX30, RK3229, PX3-SE, RK3399, RK3288 et autres plates-formes Linux; outil V1.7.

## 1. Outil d'essai PCBA {#1-pcba-test-tool}

### 1.1 Aperçu {#11-overview}

L'outil de test PCBA est utilisé pour identifier les caractéristiques du produit pendant la production rapidement, ou pour appeler la clé FCT (Test fonctionnel), afin d'améliorer l'efficacité de la production. L'outil de test PCBA est développé sous le système de fenêtre et ne prend en charge que le fonctionnement dans le système de fenêtre. Avec le programme de test côté appareil, il peut vérifier l'intégrité et la qualité des fonctions ou des composants sur lesquels il faut se concentrer. Les éléments de test actuels comprennent : test de carte SD, test Wi-Fi, test Bluetooth, test DDR, test MIC à anneaux, test hôte USB, test led, test de lecture, test d'enregistrement, test bouton, test PDM MIC, test de ligne audio en test, test SPDIF IN/OUT, etc., qui peut être étendu à l'avenir. Ces éléments d'essai comprennent des éléments d'essai automatiques et des éléments d'essai manuels, dans lesquels les tests de carte SD, Wi-Fi, Bluetooth, DDR, microphone à anneaux, USB sont des éléments d'essai automatiques; test de lumière led, test de lecture, test d'enregistrement, test de bouton, test PDM MIC, test de ligne audio en test, test SPDIF IN/OUT sont des éléments d'essai manuels. Les éléments d'essai automatiques ne nécessitent pas d'intervention manuelle. Lors de la fin de l'essai, le résultat de l'essai, y compris les éléments reçus ou échoués, sera signalé directement. Les éléments d'essai manuels doivent juger manuellement si l'élément d'essai est réussi ou non et donner le résultat (pass ou échec).

### 1.2 Installation de l ' outil d ' essai {#12-test-tool-installation}

Exécutez l'installation de l'outil PCBA PCBATool_Setup_xxxx.exe, lorsque cela sera réussi, il générera un programme exécutable et les fichiers de configuration connexes et d'autres programmes et fichiers de bibliothèque utilisés dans l'outil dans le répertoire spécifié.

![Guide du développeur de test PCBA Linux Rockchip — fr 6](/docs/rockchip-linux-pcba/assets/en-p006-figure-01.webp)

Figure 1-1 Installation de l'outil PCBA Note : Le répertoire -CamData est utilisé pour stocker les images à image unique capturées à des moments précis lors des essais de la caméra. Ces images sont enregistrées au format BMP. Actuellement inutilisé. Le répertoire -language : stocke le fichier de configuration de l'outil. Le répertoire -Log: stockez différents fichiers journaux pendant le processus de test d'outil pour faciliter le dépannage plus tard. Le --Config.ini: fichier de configuration d'outil qui enregistre les informations de configuration, la configuration de langue et d'autres informations de configuration de l'outil. Remarque : Si vous spécifiez un répertoire d'installation personnalisé, assurez-vous que le chemin utilise le nom anglais complet pour éviter le problème d'utilisation de l'outil ADB avec le chemin non anglais.

### 1.3 Introduction de l ' outil d ' essai {#13-test-tool-introduction}

La figure 1-2 montre l'interface principale de l'outil d'essai PCBA

![Guide de développement de test PCBA Linux Rockchip — fr 7](/assets/localized/figures/en/833cd136afb75f0e1ecf.webp)

Figure 1-2 Interface de l'outil PCBA Comme le montre la figure ci-dessus, l'outil PCBA comprenait principalement quatre parties. La partie 1 affiche les informations relatives au dispositif. Après le début des tests, il récupère le nom de l'appareil et l'adresse MAC. Les paramètres de test préconfigurés peuvent être chargés en sélectionnant des éléments de test. Voici les commandes pour configurer les éléments de test, les tests de démarrage/arrêt et la détermination manuelle des résultats de réussite/échec. La deuxième partie présente une liste des éléments d'essai, avec les catégories d'essais et les résultats. La troisième partie est la case de liste d'information pour chaque élément d'essai, qui indique l'avancement et les résultats de l'essai. La partie 4 affiche l'état de connexion du périphérique et les résultats de la réussite de test. Si l'outil détecte le périphérique disponible (reconnu comme un périphérique ADB), une icône de bouton vert est affichée; sinon, une icône de bouton orange est affichée. Les résultats des essais seront publiés dans ce domaine une fois terminés.

### 1.4 Configuration des éléments d ' essai {#14-test-items-configuration}

Cliquez sur le bouton -...- sur l'interface principale de l'outil pour charger des éléments de test ou appuyer sur la touche de raccourci F2 ouvrira la boîte de dialogue de chargement de l'élément de configuration, comme indiqué dans la figure 1-3. Sélectionnez le fichier JSON requis pour l'élément de configuration et cliquez sur le bouton Ouvrir. L'élément sélectionné apparaîtra ensuite dans la boîte de liste des éléments d'essai décrite à la partie 3 ci-dessus, en affichant le type d'essai spécifique basé sur le type d'essai défini (automatisé ou manuel) pour chaque élément d'essai. Un exemple de fichier JSON est montré à la figure 1-4.

```text
{
    "meta": {
        "version": "1.0",
        "author": "rockchip_dep3",
```

```text
    "description": "PCBA Motherboard Functional Testing Configuration",
    "needreboot": true
},

"test_groups": [
    {
        "test_item": "ddr_test",
        "test_bin_name": "echo_ddr_test",
        "name": "DDR Test",
        "test_type": "auto",
        "description": "",
        "enable": 0,
        "is_loop_test":false,
        "is_first": false,
        "is_last": false,
        "is_check_sn": false
    },

    {
        "test_item": "emmc_test",
        "test_bin_name": "echo_emmc_test",
        "name": "EMMC Test",
        "description":"",
        "test_type": "auto",
        "enable": 0,
        "is_loop_test":false,
        "is_first": false,
        "is_last": false,
        "is_check_sn": false
    },

    {
        "test_item": "rtc_test",
        "test_bin_name": "echo_rtc_test",
        "name": "RTC Test",
        "description":"",
        "test_type": "auto",
        "enable": 0,
        "is_loop_test":false,
        "is_first": false,
        "is_last": false,
        "is_check_sn": false
    },

    {
        "test_item": "wifi_test",
        "test_bin_name": "echo_wlan_test",
        "name": "WIFI Test",
        "description":"",
        "test_type": "auto",
        "enable": 0,
        "is_loop_test":false,
        "is_first": false,
        "is_last": false,
        "is_check_sn": false
    },
```

```text
{
    "test_item": "bt_test",
    "test_bin_name": "echo_bt_test",
    "name": "BT Test",
    "description":"",
    "test_type": "auto",
    "enable": 0,
    "is_loop_test":false,
    "is_first": false,
    "is_last": false,
    "is_check_sn": false
},

{
    "test_item": "camera_test",
    "test_bin_name": "echo_camera_test",
    "name": "Camera Test",
    "description":"",
    "test_type": "auto",
    "enable": 0,
    "is_loop_test":false,
    "is_first": false,
    "is_last": false,
    "is_check_sn": false
},

{
    "test_item": "usbhost_test",
    "test_bin_name": "echo_usbhost_test",
    "name": "U-disk Test",
    "description":"",
    "test_type": "auto",
    "enable": 0,
    "is_loop_test":false,
    "is_first": false,
    "is_last": false,
    "is_check_sn": false
},

{
    "test_item": "sdcard_test",
    "test_bin_name": "echo_sdcard_test",
    "name": "SD-card Test",
    "description":"",
    "test_type": "auto",
    "enable": 0,
    "is_loop_test":false,
    "is_first": false,
    "is_last": false,
    "is_check_sn": false
},

{
    "test_item": "audio_play_test",
    "test_bin_name": "echo_audio_play_test",
```

```text
            "name": "Audio Playback Test",
            "description":"",
            "test_type": "manual",
            "enable": 0,
            "is_loop_test":false,
            "is_first": false,
            "is_last": false,
            "is_check_sn": false
        },

        {
            "test_item": "audio_record_test",
            "test_bin_name": "echo_audio_record_test",
            "name": "Recording Playback Test",
            "description":"",
            "test_type": "manual",
            "enable": 0,
            "is_loop_test":false,
            "is_first": false,
            "is_last": false,
            "is_check_sn": false
        },

        {
            "test_item": "key_test",
            "test_bin_name": "echo_key_test",
            "name": "Key Test",
            "description":"",
            "test_type": "manual",
            "enable": 1,
            "is_loop_test":false,
            "is_first": false,
            "is_last": false,
            "is_check_sn": false
        },
    },

    "mes_config": {
        "use_mes": false,
        "product":"RM1820SA0",
        "station":"FT1",
        "station_ip":"10.58.9.21",
        "note": "url_path1 use for actual production",
        "url_path1":
"http://rjiot.ruijie.com.cn/api/services/app/RuiJieATE/EquipmentUniversalPort",
        "note2": "url_path2 just use for test, don't use for production",
        "url_path2":
"http://10.60.5.223:8080/api/services/app/RuiJieATE/EquipmentUniversalPPort",
        "is_test": true,
        "ftp_server":"10.60.5.224",
        "ftp_port":"21",
        "username":"",
        "password":""

    }
}
```

Voici un exemple de fichier JSON, divisé en trois sections : meta : Attributs de base. Le champ de version contient des informations sur la version; l'auteur contient des informations sur l'auteur; la description contient une description détaillée du test; needreboot indique si un redémarrage est nécessaire après la fin du test. test_group : attributs d'élément de test. test_item identifie l'élément de test pour la reconnaissance du programme; test_bin_name spécifie le nom du programme exécutable exécuté sur le tableau de test, associé à l'application d'outil PC pour exécuter le test; le nom est le nom de l'élément de test; la description fournit une description détaillée de l'élément de test; test_type indique le type d'élément de test, actuellement manuel ou automatique. manuel désigne un élément de test manuel nécessitant une vérification manuelle de réussite/échec via le bouton d'interface principal de l'outil de test, alors que l'auto indique un élément de test automatisé où l'outil de test détermine et affiche automatiquement le statut de passe/échec; is_loop_test , is_first , is_last , is_check_sn sont des champs de test personnalisables. Réglé à faux pour non-utilisation. mes_config: paramètres du serveur MES. Champ de test personnalisable pour télécharger les résultats de test dans le cloud. Définir use_mes à false pour non-utilisation. Modifier au besoin pour le développement personnalisé. Les éléments de configuration publique actuellement pris en charge comprennent : test de carte SD, test de bouton, test Wi-Fi, test Bluetooth, test de lecture audio, test d'enregistrement audio, test d'hôte USB, test RTC, test de caméra, etc. D'autres tests publics seront ajoutés dans les mises à jour futures. Les éléments de configuration pris en charge pour la plate-forme RK3308 comprennent : test de carte SD, test Wi-Fi, test Bluetooth, test DDR, test de boucle de microphone, test d'hôte USB, test LED, test de lecture audio, test d'enregistrement audio, test par bouton, test micro PDM, test audio en ligne, test SPDIF IN/OUT, etc. Des éléments supplémentaires d'essai prolongés pourront être ajoutés à l'avenir. Les puces sur d'autres plateformes Rockchip peuvent être configurées avec des éléments de test correspondants en fonction des besoins et de la disponibilité du matériel de développement.

![Guide du développeur de test PCBA Linux Rockchip — fr 12](/assets/localized/figures/en/b4c005ea3cb6937f7f11.webp)

Dialogue de configuration des éléments d'essai de PCBA

![Guide du développeur de test PCBA Linux Rockchip — fr 13](/assets/localized/figures/en/92de8ba58e8d054e6d3d.webp)

Figure 1-4 Configuration de l'APBC terminée

#### 1.4.1 Éléments d ' essai {#141-test-items-introduction}

1. Test WiFi : Un élément de test automatisé. Lors des tests WiFi, l'appareil scanne automatiquement les points chauds WiFi à proximité et détermine le succès en fonction des résultats de l'analyse.

2. Test Bluetooth : Un élément de test automatisé. Sur les plates-formes anciennes, les tests Bluetooth ont d'abord impliqué la désactivation automatique des périphériques Bluetooth, puis la réactivation de Bluetooth et son activation après le chargement du firmware. Sur les plateformes plus récentes, cette étape de désactivation et de réactivation est omise (le firmware se charge automatiquement au démarrage). Le succès est alors déterminé par la possibilité d'activer l'interface de contrôle Bluetooth hci0 et par la présence d'une adresse matérielle Bluetooth.

3. Essai de DDR : élément d'essai automatique. Lors de l'essai du DDR, la capacité de DDR de l'appareil est automatiquement lue. La réussite est déterminée par la justesse de la lecture.

4. Essai EMMC : un élément d'essai automatisé. Lors du test EMMC, la capacité EMMC de l'appareil est automatiquement lue. Le succès est déterminé en fonction de la justesse de la lecture.

5. Essai du CCF : un élément d'essai automatisé. Lors de l'essai du CCF, le temps du système est fixé à une valeur fixe. Le processus est mis en sommeil pour une durée déterminée. Au réveil, le temps est lu pour vérifier si la différence de temps correspond à la valeur fixe. Si le test est cohérent, il réussit; sinon, il échoue.

6. Test de carte SD : Un élément de test automatisé. Lors de l'essai de la carte SD, un script de test s'exécute. Une carte SD est insérée et le test vérifie si le noeud de l'appareil existe. Si elle est présente, la carte SD est automatiquement montée dans un répertoire de fichiers spécifié, et sa capacité est enregistrée. Si aucun noeud de l'appareil n'est détecté dans les 60 secondes, une erreur est signalée et le test s'en sort automatiquement.

7. Test d'hôte USB : un élément de test automatisé. Lors du test de fonctionnalité USB Host, un script de test s'exécute. Insérez le périphérique hôte USB et vérifiez si le nœud du périphérique de test existe. Si le périphérique hôte est présent, il est automatiquement monté dans le répertoire de fichiers spécifié et la capacité du périphérique est enregistrée. Si aucun noeud de l'appareil n'est détecté dans les 60 secondes, une erreur est automatiquement signalée et le test s'en va.

8. CAMERA Test: Un élément d'essai automatisé. Lors du test CAMERA, le script de test v4l2_capture.sh fonctionne pour obtenir des appareils photo disponibles pour la capture de photos, en priorisant l'enregistrement au format JPG. Le succès est déterminé en utilisant photo_check.sh pour vérifier la justesse du format de photo enregistré.

9. Essai LED: élément d'essai manuel. Lors des essais LED, l'appareil affiche des lumières rouges dans le premier tour, des lumières vertes dans le deuxième tour, des lumières bleues dans le troisième tour, et une lumière blanche (combinant les trois couleurs) dans le quatrième tour. Une intervention manuelle est nécessaire pour déterminer si chaque lumière s'allume correctement ou si elle échoue. Cliquez sur le bouton Passer ou Échec pour passer à l'élément suivant.

10. Test de lecture audio : élément de test manuel. Lors des tests de lecture audio, l'appareil lit les données audio stockées dans un endroit désigné. Déterminer manuellement le succès ou l'échec des tests en fonction de la qualité audio. Cliquez sur le bouton Pass ou Fail pour passer au test suivant.

11. Essai d'enregistrement : élément d'essai manuel. Lors de l'essai de la fonction d'enregistrement, l'appareil enregistre en continu un segment audio capturé par le microphone actuel et rejoue le son enregistré à travers l'appareil. Le testeur doit déterminer le succès ou l'échec des tests en fonction de la qualité sonore jouée. Cliquez sur le bouton Pass ou Fail pour passer au test suivant.

12. Essai principal: élément d'essai manuel. Lors des tests, le testeur doit appuyer physiquement sur les clés. Si l'appareil détecte une touche, l'outil indiquera qu'une touche spécifique a été pressée. Si toutes les touches testables définies au niveau du tableau ont été pressées, l'outil affichera une notification contextuelle. Le fait de passer cette notification indique le succès du test; sinon, le test échoue. Les résultats des essais exigent un jugement manuel. Cliquez sur le bouton Passer ou Échec pour passer à l'élément suivant.

13. Essai PDM Mic : Test manuel pour vérifier la fonctionnalité de PDM Mic. Les opérateurs doivent déterminer le succès ou l'échec des tests en fonction de l'audio joué. Cliquez sur le bouton Pass ou Fail pour passer au test suivant.

14. Ligne audio dans l'essai: élément d'essai manuel. Après avoir inséré un appareil audio en ligne au niveau du plateau, la musique est jouée. Le testeur doit déterminer le succès ou l'échec des essais en fonction de la sortie sonore de l'enceinte. Cliquez sur le bouton Passer ou Échec pour passer à l'élément suivant.

15. Essai SPDIF IN/OUT: un élément d'essai manuel.

#### 1.4.2 Présentation du processus d'essai {#142-test-process-introduction}

Étape 1: Après avoir correctement installé l'outil de test PCBA, lancez l'outil. Si une icône de bouton vert apparaît dans le coin inférieur droit, elle indique que l'outil a scanné avec succès le périphérique ADB connecté au PC. Si la connexion de l'appareil échoue, une icône orange apparaît dans le coin inférieur droit, indiquant que l'appareil n'est pas disponible actuellement. Étape2: Cliquez sur le bouton [... ] à côté de [Load Test Items] sur l'interface principale ou appuyez sur la touche de raccourci F2. Ceci ouvrira la boîte de dialogue de chargement des éléments de configuration. Sélectionnez le fichier JSON requis pour les éléments de configuration, puis cliquez sur le bouton [Ouvrir]. La boîte de liste de test dans la fenêtre principale de l'outil affichera les éléments de test à venir.

Étape 3 : Après avoir cliqué sur le bouton [Démarrer l'essai], tous les éléments de test automatisés et le premier élément de test manuel seront testés simultanément. Les éléments de test automatisés ne nécessitent pas de cliquer sur [Pass] ou [Fail]. Comme le montrent les figures 1 à 5 ci-dessous.

![Guide de développement de test PCBA Linux Rockchip — fr 15](/assets/localized/figures/en/6739bd2010eee9603665.webp)

Figure 1-5 Essais de démarrage de PCBA Étape4 : les essais manuels sont des essais à un seul élément. Une fois chaque test terminé, vous devez cliquer sur [pass] ou [ne pas passer] pour terminer l'élément de test actuel, puis entrer l'élément suivant. Sauf le test de bouton, dans lequel le nom détaillé du bouton sera affiché dans la fenêtre d'invite d'information (nécessite d'être spécifié par le programme de l'appareil). Une fois le test terminé, une fenêtre vous invite, et d'autres éléments de test doivent être jugés manuellement pour réussir ou non.

![Guide de développement de test PCBA Linux Rockchip — fr 16](/assets/localized/figures/en/d24dcc2ed71f1b310eba.webp)

Figure 1-6 Essai au bouton PCBA

#### 1.4.3 Appareil photo d'essai (section de la légitude en anglais; retiré du chinois V1.2.0) {#143-camera-test-item-legacy-english-section-removed-from-chinese-v120}

Le test de caméra est un élément spécial, donc il sera introduit dans les détails ici. En raison des différences entre les plates-formes, les essais de caméras sont supportés différemment selon les plates-formes. L'outil de test PCBA a déjà évalué cet élément en fonction de la situation de la plate-forme. Si la plate-forme actuelle ne supporte pas l'élément de test de la caméra, le bouton -Camera Test-de-la-Camera du côté droit de l'interface de l'outil sera grisé et invalide. Cette section peut être ignorée; si elle est prise en charge, le bouton s'affiche normalement.

![Guide de développement de test PCBA Linux Rockchip — fr 16](/docs/rockchip-linux-pcba/assets/en-p016-figure-02.webp)

La variable Dev_Plateform dans le fichier Config.ini fournit la définition de plate-forme. Si la variable n'est pas attribuée, le bouton -Camera test-- est affiché normalement, mais appuyer sur le bouton peut entraîner une erreur due à une plate-forme non prise en charge, et la fonction n'est pas disponible. Il va décrire les programmes de bin associés sont utilisés dans le test de la caméra: V4l2_test: utilisé pour capturer un cadre de données du flux de la caméra et écrire dans un fichier. Le code source correspondant est dans le répertoire ./external/rk_pcba_test/camera_api. nv12_to_bmp_main: il est utilisé pour convertir le fichier de format de données nv12 enregistré par le programme de bin V4l2_test en format bmp pour l'affichage des outils PCBA sur PC. Il faut qu'il travaille avec la bibliothèque statique libyuv. Le code source correspondant est dans ./externe/libyuv .

#### 1.4.4 Redémarrage des éléments {#144-reboot-items}

Le fichier de configuration contient des paramètres de méta-type, où l'option needreboot contrôle si un redémarrage est nécessaire.

```text
"meta": {
    "version": "1.0",
    "author": "rockchip_dep3",
    "description": "PCBA Motherboard Functional Testing Configuration",
    "needreboot": true
},
```

Système double rootfs, comme le système A/B, system_a est utilisé pour mettre à jour pcba_rootfs.img, system_b est utilisé pour mettre à jour par défaut le firmware normal du système img. Lorsque cette option est sélectionnée, si tous les éléments de test configurés sont passés, elle redémarrera dans le système normal. Par contre, d'autres plates-formes à système unique entrent toujours dans le système de fichiers rootfs pour les tests PCBA après le redémarrage.

### 1.5 Guide du développement {#15-further-development-guide}

Il est plus facile que si l'outil de test PCBA doit faire plus de développement pour étendre les éléments de test: vous devez seulement ajouter vos propres éléments de test sur l'outil de test PCBA selon les étapes suivantes.

#### 1.5.1 Introduction au processus de développement {#151-development-process-introduction}

Installez l'environnement de développement logiciel VS2022 (choisir l'option de développement de bureau C++ par défaut et assurez-vous que l'outil C++ MFC sous les outils de construction v143 est coché), comme le montre la figure 1-8.

![Guide du développeur de test PCBA Linux Rockchip — fr 17](/docs/rockchip-linux-pcba/assets/en-p017-figure-01.webp)

Figure 1-8 Environnement de développement d'applications PCCA Desktop Ouvrez le projet de code source, ajoutez un nouvel élément de test dans la boîte de dialogue IDD_SETTING_DIALOG dans les vues des ressources, ajoutez un contrôle CheckBox et renommez l'ID et la légende.

Ajouter une variable de chaîne d'éléments de test et sélectionner une variable booléenne dans le fichier d'en-tête SettingBase.h. Défini dans la classe CIniSettingBase :

![Guide du développeur de test PCBA Linux Rockchip — fr 18](/docs/rockchip-linux-pcba/assets/en-p018-figure-01.webp)

![Guide du développeur de test PCBA Linux Rockchip — fr 18](/docs/rockchip-linux-pcba/assets/en-p018-figure-02.webp)

Figure 1-8 Ajouter une variable de chaîne d'éléments de test et si vous sélectionnez une variable booléenne L'attribution d'initialisation de ces deux variables est ajoutée à l'interface LoadToolSetting dans le fichier de code source SettingBase.cpp. Veuillez vous référer à l'attribution d'autres variables de l'élément de test.

![Guide du développeur de test PCBA Linux Rockchip — fr 18](/docs/rockchip-linux-pcba/assets/en-p018-figure-03.webp)

![Guide du développeur de test PCBA Linux Rockchip — fr 18](/docs/rockchip-linux-pcba/assets/en-p018-figure-04.webp)

Figure 1-9 Initialisation Attribution de variables Ajoutez le nom de l'élément de test et indiquez si celui-ci est configuré par défaut dans le fichier Config.ini. Prenez l'élément de test de la carte SD comme exemple, comme le montre la figure 1-8. SdcardName est le nom variable de l'élément de test de la carte SD, echo_sdcard_test est le nom du programme de bin exécuté sur le tableau. La variable SdcardTest indique l'état de sélection par défaut, 0 signifie non sélectionné par défaut et 1 signifie sélectionné par défaut. Les valeurs de ces deux variables seront analysées dans le code.

![Guide du développeur de test PCBA Linux Rockchip — fr 18](/docs/rockchip-linux-pcba/assets/en-p018-figure-05.webp)

Figure 1-10 Variable PCBA config.ini Les caractères chinois et anglais des éléments de test correspondants sont ajoutés au fichier de configuration de langue Chinese.ini /English.ini pour afficher dans l'interface du logiciel. Prenez également l'élément de test de carte SD comme exemple : Ajoutez l'affichage chinois à l'élément de test en fonction du numéro d'identification de l'élément de test nouvellement ajouté. [DIALOG_129] : 129 indique l'identifiant de la ressource de dialogue IDD_SETTING_DIALOG. BUTTON_1010: 1010 indique l'ID de la ressource de l'élément de test de carte SD, le contenu après le signe égal va afficher le nom - - Carte SD - sur l'interface du logiciel. Remarque:

L'ID de la ressource se trouve dans le projet VS : ouvrez resource.h pour obtenir le numéro d'ID d'une boîte de dialogue ou d'une case à cocher spécifique. La echo_sdcard_test est compatible avec la valeur de la variable SdcardName dans config.ini . Le contenu après le signe égal est la chaîne affichée sur la boîte de liste des éléments de test de l'interface du logiciel.

![Guide du développeur de test PCBA Linux Rockchip — fr 19](/docs/rockchip-linux-pcba/assets/en-p019-figure-01.webp)

![Guide du développeur de test PCBA Linux Rockchip — fr 19](/docs/rockchip-linux-pcba/assets/en-p019-figure-02.webp)

Figure 1-11 PCBA Chinese.ini Variable PcbaTest.cpp fichier source et PcbaTest.h : ajouter des interfaces de test pour les nouveaux éléments de test.

![Guide du développeur de test PCBA Linux Rockchip — fr 19](/docs/rockchip-linux-pcba/assets/en-p019-figure-03.webp)

![Guide du développeur de test PCBA Linux Rockchip — fr 19](/docs/rockchip-linux-pcba/assets/en-p019-figure-04.webp)

Figure 1-12 Ajouter des interfaces de test pour le nouveau fichier de code source IPSearchDlg.cpp : L'interface initTestCase ajoute le code pour sélectionner le nouvel élément de test, veuillez consulter d'autres codes de l'élément de test. Par exemple:

```text
if (m_Configs.bCpuTest) {
TestCase.TestName = m_Configs.strCpuTest;
TestCase.bAuto = true;
TestCase.bTestLoop = true;
TestCase.nTestStatus = TEST_UNDO;
m_TestCaseList.push_back(TestCase);
}
```

L'interface DoTestItem ajoute le code pour sélectionner et exécuter le nouveau code d'élément de test, veuillez vous référer à d'autres codes d'élément de test. Par exemple:

```text
else if (strTestName.compare(m_Configs.strCpuTest) == 0)
{
 ret = m_DevTest.CpuTest(m_TestSocket, wstr2str(strTestName));
}
```

Note: La structure du scénario est définie comme suit:

![Guide du développeur de test PCBA Linux Rockchip — fr 20](/docs/rockchip-linux-pcba/assets/en-p020-figure-01.webp)

Figure 1-13 Définition détaillée de la structure de l'élément d'essai Dans le code source de ConfigDlg.cpp : Ajouter l'état sélectionné pour obtenir l'élément d'essai dans la case BOOL CConfigDlg::OnInitDialog() . Par exemple:

```text
((CButton*)GetDlgItem(IDC_CHECK_CPU))->SetCheck(m_Configs.bCpuTest  ?BST_CHECKED:
BST_UNCHECKED);
```

Ajouter le code d'installation pour l'état de sélection par défaut de l'élément de test dans Void CConfigDlg::OnBnClickedBtnOk() . Par exemple:

```text
m_Configs.bCpuTest       = (((CButton*)GetDlgItem(IDC_CHECK_CPU))->GetCheck() ==
BST_CHECKED);
```

À ce stade, les nouveaux éléments d'essai sont terminés après compilation sans erreur. Exécutez l'outil, le débogage et la trace du point d'arrêt sous le mode DEBUG pour localiser rapidement si le nouveau code d'élément de test fonctionne normalement.

#### 1.5.2 Paqueter et relâcher l'outil {#152-package-and-release-the-tool}

Installer Inno Setup Inno Setup est un logiciel exécutable gratuit sous les fenêtres qui est petit et simple. Adresse de téléchargement du logiciel: inno adresse de téléchargement de configuration. PCBATool_package

PCBATool_package est le répertoire où les outils de paquet sont stockés. Le programme exécutable PCBA et le fichier de configuration ini à publier après une compilation réussie, les fichiers de configuration de langue pris en charge et la bibliothèque dynamique dll de l'outil utilisée par l'outil sont stockés dans ce répertoire. Ouvrez pcbatool_setup.iss qui est le fichier de configuration de la configuration Inno Setup. Après avoir modifié les informations nécessaires de l'APP, exécutez -Run. Après avoir fonctionné correctement, il générera des fichiers d'installation emballés dans le même répertoire de sortie de niveau du répertoire PCBATool_package. Et il exécutera le processus d'installation en même temps, si vous n'avez pas besoin d'installer, cliquez sur le bouton d'annulation; si nécessaire, exécutez le processus d'installation.

![Guide de développement de test PCBA Linux Rockchip — fr 21](/assets/localized/figures/en/05c951919c1442106444.webp)

Figure 1-14 Liste du répertoire PCBATool_package

![Guide de développement de test PCBA Linux Rockchip — fr 21](/docs/rockchip-linux-pcba/assets/en-p021-figure-02.webp)

Figure 1-15 Détails du compilateur de configuration d'information Modifier l'outil empaquetable

### 1.6 Code source Obtenir {#16-source-code-obtaining}

Si vous avez besoin de développer l'outil de test PCBA, le code source peut être obtenu auprès de notre FAE. Adresse du code source:

```text
git clone ssh://10.10.10.29:29418/linux/rk_pcba_tool
```

## 2. Guide de conception de logiciels PCCA {#2-pcba-software-design-guide}

### 2.1 Schéma de la conception des blocs {#21-design-block-diagram}

![Guide de développement de test PCBA Linux Rockchip — fr 22](/docs/rockchip-linux-pcba/assets/en-p022-figure-01.webp)

Figure 2-1 Variables du diagramme de calcul des blocs de PCBA

1. L'outil de test communique avec l'appareil par le protocole ADB.

2. Chaque programme d'essai est un processus indépendant et ne s'affecte pas mutuellement.

### 2.2 Processus de conception {#22-design-process}

![Guide de développement de test PCBA Linux Rockchip — fr 23](/docs/rockchip-linux-pcba/assets/en-p023-figure-01.webp)

Figure 2-2 Variables du diagramme de débit d'essai de PCBA

### 2.3 Format de commande et de protocole de l'APFC {#23-pcba-command-and-protocol-format}

PC et périphérique communiquent par une prise sur ADB. Commande & #160;:

```text
Command:<TYPE><TEST_ITEM><CMD><MSG>
Response:<TYPE><TEST_ITEM><RES><MSG><STATUS><RESULT><ERR_CODE>
```

### 2-1 Commande {#2-1-command}

| Champ/valeur | Signification |
| --- | --- |
| `TYPE` | Type (en-tête de source sorts TPYE) |
| `TEST_ITEM` | Nom de l'essai |
| `CMD` | Commande d'exécution |
| `MSG` | Données supplémentaires |

### 2-2 Réponse {#2-2-response}

| Champ/valeur | Signification |
| --- | --- |
| `TYPE` | Type (en-tête de source sorts TPYE) |
| `TEST_ITEM` | Nom de l'essai |
| `RES` | Commande de réponse |
| `MSG` | Données supplémentaires |
| `STATUS` | État |
| `RESULT` | Résultat de l ' essai |
| `ERR_CODE` | Code d'erreur |

### 2-3 TYPE {#2-3-type}

| Champ/valeur | Signification |
| --- | --- |
| `CMD` | PC envoie la commande au périphérique |
| `RES` | Le périphérique répond au PC |

### 2-4 TEST_ITEM {#2-4-test_item}

| Champ/valeur | Signification |
| --- | --- |
| `KEY_test` | Test spécifique; le nom doit correspondre à son exécutable; extensible |
| `SDCard_test` | Test spécifique; le nom doit correspondre à son exécutable; extensible |
| `AUDIO_test` | Test spécifique; le nom doit correspondre à son exécutable; extensible |
| `HDMI_test` | Test spécifique; le nom doit correspondre à son exécutable; extensible |
| `CAMERA_test` | Test spécifique; le nom doit correspondre à son exécutable; extensible |
| `USB_HOST_test` | Test spécifique; le nom doit correspondre à son exécutable; extensible |
| `LED_test` | Test spécifique; le nom doit correspondre à son exécutable; extensible |
| `...` | Test spécifique; le nom doit correspondre à son exécutable; extensible |

### 2-5 CMD/RES {#2-5-cmdres}

| Champ/valeur | Signification |
| --- | --- |
| `ENTER` | Entrez le mode test, sans élément test |
| `EXIT` | Mode d'essai de sortie, sans élément d'essai |
| `START` | Essai de démarrage |
| `SAVE` | Enregistrer le résultat du test |
| `QUERY` | État des essais de demande |

### 2-6 MSG {#2-6-msg}

| Champ/valeur | Signification |
| --- | --- |
| `msg` | Données envoyées en commande ou renvoyées en réponse; omettre en cas d'absence |

### 2-7 ÉTAT {#2-7-status}

| Champ/valeur | Signification |
| --- | --- |
| `ACK` | Réponse réussie; le périphérique doit répondre à chaque commande PC |
| `NAK` | Réponse non résolue |

### 2-8 RÉSULTATS {#2-8-result}

| Champ/valeur | Signification |
| --- | --- |
| `TESTING` | Essais |
| `PASS` | Passé |
| `FAIL` | Échec |
| `VERIFY` | Essai terminé; confirmation du résultat |
| `PRESS` | Test de bouton seulement: touche enfoncée |

### 2-9 ERR_CODE {#2-9-err_code}

| Champ/valeur | Signification |
| --- | --- |
| `err_code` | Raison de la défaillance; 0x01–0xFF; omis lors du succès |

1. Saisissez le mode test pcba Entrez le mode test:{"TYPE":"CMD", "CMD":"INTER"} Entrez la réponse du mode test: Correct: {"TYPE":"RES", "RES":"INTER", "STATUT":"ACK"} Faux: {"TYPE":"RES", "RES":"INTER", "STATUT":"NAK", "ERR_CODE":"err_code"}

2. Mode de test de sortie pcba Mode de test de sortie pcba: {"TYPE":"CMD", "CMD":"EXIT"} Mode de test de sortie: {"TYPE":"RES", "CMD":"EXIT", "STATUT":"ACK"}

{"TYPE":"RES", "RES": "EXIT", "STATUT":"NAK", "ERR_CODE": "err_code"}

3. Prenez l'élément de test bouton comme exemple: d'autres éléments de test sont similaires. TEST_ITEM ":"KEY-TEST", "CMD":"START"} Saisissez la réponse en mode test: {"TYPE":"RES", " TEST_ITEM ":"KEY-TEST", "RES": "START", "STATUT": "ACK"} {"TYPE": "RES", " TEST_ITEM ":"KEY-TEST", "RES": "START", "STATUT": "NAK", " ERR_CODE":"err_code"}

4. Statut du test de demande {"TYPE":"CMD", "TEST_ITEM":"test_item", "CMD": "QUERY" } Réponse à l'état de la demande: Réponse d'erreur: {"TYPE":"RES", "TEST_ITEM":"test_item", "RES": "QUERY", "MSG":"msg", "STATUS":"NAK", "ERR_CODE":"err_code"} Dans l'essai: {"TYPE":"RES", "TEST_ITEM":"test_item", "RES": "QUERY", "MSG":"msg", "STATUS": "ACK", "RESULT": "TESTING"} Test Pass: {"TYPE":"RES", "TEST_ITEM":"test_item", "RES": "QUERY", "MSG":"msg", "STATUS": "ACK", "RESULT": "PASS"} Confirmation du résultat du test: {"TYPE":"RES", "TEST_ITEM":"test_item", "RES": "QUERY", "MSG":"msg", "STATUT":"ACK", "RESULTU": "VERIFY"} Essai échoué: {"TYPE":"RES", "TEST_ITEM": "test_item", "RES": "QUERY", "MSG":"msg", "STATUS": "ACK", "RESULTU": "FAIL", "ERR_CODE":"err_code"} Un bouton est appuyé sur: {"TYPE":"RES", "TEST_ITEM":"key_test", "RES":"QUERY", "MSG":"msg", "STATUS":"ACK", "RESULT":"PRESS"} (cette réponse est seulement pour les tests de boutons)

## 3. Cadre de référence pour les essais de PCBA {#3-code-framework-for-pcba-testing}

### 3.1 Cadre de codes {#31-code-framework}

Le code de test PCBA est un programme binaire de certains éléments de test exécutés sur l'appareil et peut être exécuté séparément. Le programme de test est situé dans le répertoire source du projet /extenal/rk-pcba- test, et la structure est montrée comme suit:

```text
├── audio_test.h
├── bt_test.h
├── cJSON
│   ├── cJSON.c
│   └── cJSON.h
├── CMakeLists.txt
├── common.c
├── common.h
├── cpu_test.h
```

```text
├── ddr_test.h
├── echo_audio_linein_test.c
├── echo_audio_play_test.c
├── echo_audio_record_test.c
├── echo_audio_test.c
├── echo_auto_test.c
├── echo_bt_test.c
├── echo_camera_test.c
├── echo_cpu_test.c
├── echo_ddr_test.c
├── echo_discovery.c
├── echo_emmc_test.c
├── echo_ir_test.c
├── echo_key_test.c
├── echo_led_test.c
├── echo_pcbatest_server.c
├── echo_ringmic_pdm_test.c
├── echo_ringmic_test.c
├── echo_rotary_test.c
├── echo_rtc_test.c
├── echo_sdcard_test.c
├── echo_touchpad_test.c
├── echo_usbhost_test.c
├── echo_wlan_test.c
├── emmc_test.h
├── key_test.h
├── led_test.h
├── LICENSE
├── mic_test_Linux
│   ├── Makefile
│   ├── record_test.c
│   ├── record_test.h
│   ├── vibrate_test.c
│   └── vibrate_test.h
├── pcba_minui
│   ├── audio_play_test.c
│   ├── audio_play_test.h
│   ├── audio_record_test.c
│   ├── audio_record_test.h
│   ├── bt_test.c
│   ├── bt_test.h
│   ├── common.h
│   ├── ddr_test.c
│   ├── ddr_test.h
│   ├── debug.h
│   ├── emmc_test.c
│   ├── emmc_test.h
│   ├── key_test.c
│   ├── key_test.h
│   ├── Language
│   │   ├── language_cn.h
│   │   ├── language_en.h
│   │   └── language.h
│   ├── list.h
│   ├── minui
│   │   ├── Android.mk
```

```text
│   │   ├── events.c
│   │   ├── font_10x18.h
│   │   ├── graphics_adf.c
│   │   ├── graphics.c
│   │   ├── graphics_drm.c
│   │   ├── graphics_fbdev.c
│   │   ├── graphics.h
│   │   ├── minui.h
│   │   ├── mkfont.c
│   │   └── resources.c
│   ├── minzip
│   │   ├── Android.mk
│   │   ├── Bits.h
│   │   ├── DirUtil.c
│   │   ├── DirUtil.h
│   │   ├── Hash.c
│   │   ├── Hash.h
│   │   ├── inline_magic.h
│   │   ├── Inlines.c
│   │   ├── Log.h
│   │   ├── SysUtil.c
│   │   ├── SysUtil.h
│   │   ├── Zip.c
│   │   └── Zip.h
│   ├── mtdutils
│   │   ├── Android.mk
│   │   ├── flash_image.c
│   │   ├── mounts.c
│   │   ├── mounts.h
│   │   ├── mtdutils.c
│   │   ├── mtdutils.h
│   │   ├── rk29.c
│   │   └── rk29.h
│   ├── pcba_core.c
│   ├── recovery_ui.h
│   ├── res
│   │   └── udisktester.sh
│   ├── rtc_test.c
│   ├── rtc_test.h
│   ├── safe_iop.c
│   ├── safe_iop.h
│   ├── screen_test.c
│   ├── screen_test.h
│   ├── screen_ui.h
│   ├── script.c
│   ├── script.h
│   ├── script_parser.c
│   ├── script_parser.h
│   ├── sdcard_test.c
│   ├── sdcard_test.h
│   ├── strlcat.c
│   ├── strlcpy.c
│   ├── test_case.h
│   ├── touch_test.c
│   ├── udisk_test.c
│   ├── udisk_test.h
```

```text
│   ├── ui.c
│   ├── wlan_test.c
│   └── wlan_test.h
├── pcbatest_server.h
├── rk_pcba_test
│   ├── audio_test_start.wav
│   ├── font.png
│   ├── fw_bcm4339a0_ag.bin
│   ├── photo_check.sh
│   ├── rectest_400hz.wav
│   ├── sdcard_test.sh
│   ├── switch_inoutput.sh
│   ├── test_config.cfg
│   ├── usbhost_test.sh
│   ├── v4l2_capture.sh
│   ├── vibration.wav
│   └── wifi.sh
├── rk_pcba_test_led.h
├── rtc_test.h
├── tinyalsa
│   ├── asoundlib.h
│   ├── pcm.c
│   ├── tinycap.c
│   └── tinyplay.c
└── wlan_test.h
```

### 3.2 Cadre de référence Introduction {#32-code-framework-introduction}

Lorsqu'un appareil est en essai PCBA, le périphérique est utilisé comme serveur dans TCP, et le PC est utilisé comme client; l'interaction entre le périphérique et le PC est principalement montrée dans le code echo_pcbatest_server.c. Le processus d'interaction entre l'appareil et le PC dans echo_pcbatest_server.c est illustré par la figure suivante:

![Guide de développement de test PCBA Linux Rockchip — fr 30](/docs/rockchip-linux-pcba/assets/en-p030-figure-01.webp)

Figure 3-1 Cadre du code d'essai sur le côté de l'appareil PCBA

### 3.3 Production de micrologiciels {#33-firmware-generation}

À l'heure actuelle, le programme de tests PCBA peut être compilé de deux façons. L'un d'eux est de générer un firmware roofs séparément par configuration de test PCBA, et de télécharger dans la partition rootfs séparément. Une fois le système démarré, il entrera directement dans l'environnement de test PCBA. Pour l'instant, la connexion connectera l'appareil à un PC, et l'outil de test PCBA peut être utilisé pour tester. L'autre façon est d'intégrer le programme de test PCBA dans le mode de récupération pour tester, et écrire la commande spéciale de test PCBA dans le misc pour démarrer le programme de test PCBA. Une fois le test terminé, la commande de test PCBA dans le misc est effacée et le système entrera dans le système normal après le redémarrage. Les deux moyens présentent des avantages et des inconvénients. Lorsque la mémoire est limitée, vous pouvez choisir la première. L'inconvénient est que vous devez télécharger la partition rootfs deux fois, télécharger le firmware du test PCBA à la fois, puis télécharger le firmware système normal après avoir terminé. Lorsque la mémoire est suffisante, vous pouvez choisir la deuxième voie, et le test est

redémarré automatiquement pour entrer dans le système normal après le test est terminé et pas besoin de télécharger le firmware à nouveau.

#### 3.3.1 Générer séparément le micrologiciel roof {#331-generate-rootfs-firmware-separately}

1. Fichier de configuration PCBA (Buildraot) Dans le répertoire buildroot/configs/, si le fichier de configuration PCBA correspondant de la plate-forme cible rockchip_rkxxxx_pcba.defconfig (où xxx représente le modèle spécifique de plateforme de puce RK) n'est pas trouvé, vous pouvez créer un nouveau fichier de configuration PCBA en utilisant un fichier de déconfig système roofs fonctionnel du répertoire buildroot/configs/ comme modèle de base. Intégrer tous les modules fonctionnels PCBA et les paramètres de configuration nécessaires pour tester ce nouveau fichier. Configurations critiques Le fichier rockchip_rkxxxx_pcba.defconfig doit comprendre les configurations de base suivantes :

```text
#include "base/pcba.config"
```

Recommandations de configuration: En fonction des exigences d'essai réelles, ajouter les configurations de module fonctionnelle correspondantes pour décofig . Prendre la plate-forme RK3328 comme exemple, si le support est nécessaire pour les éléments de test suivants : test de fonctionnalité Wi-Fi, test de fonctionnalité Bluetooth, test de fonctionnalité caméra, test de lecture audio, test d'enregistrement audio, test de clé USB, puis ajouter les éléments de configuration ou fichiers de configuration suivants dans le fichier de configuration, comme indiqué ci-dessous :

```text
#include "fs/vfat.config"
#include "multimedia/audio.config"
#include "multimedia/camera.config"
#include "multimedia/gst/audio.config"
#include "multimedia/gst/camera.config"
#include "multimedia/gst/rtsp.config"
#include "multimedia/gst/video.config"
#include "multimedia/mpp.config"
#include "wifibt/bt.config"
#include "wifibt/wireless.config"
```

![Guide du développeur de test PCBA Linux Rockchip — fr 32](/docs/rockchip-linux-pcba/assets/en-p032-figure-01.webp)

Figure 3-2 Configuration spécifique de PCBA dans le système de fichiers racine

2. Vérifier l'environnement buildroot make Confirmer l'existence du répertoire buildroot/package/rockchip/rockchip-pcba/, qui doit contenir les fichiers de configuration Config.in et rockchip-pcba.mk pour garantir un environnement de construction complet.

3. Compilez avec buildroot pcba Après avoir préparé les fichiers de configuration, exécutez l'initialisation d'environnement dans le répertoire racine SDK :

```text
source envsetup.sh
```

Sélectionnez ensuite le numéro de la combinaison de configuration PCBA correspondant pour la plateforme puce dans le menu de déjeuner généré automatiquement, et exécutez la commande compilation:

```text
make rockchip-pcba
```

Mise à jour des notes de compilation : Si vous modifiez le code source PCBA ou les éléments de configuration connexes, exécutez la commande suivante pour effectuer une reconstruction complète :

```text
make rockchip-pcba-dirclean
make rockchip-pcba-rebuild
```

4. Générer le firmware rootfs.img Ajouter la configuration suivante au fichier de configuration de niveau de carte rockchip_rkxxxx_evb_defconfig :

```text
RK_BUILDROOT_BASE_CFG="rkxxxx_pcba"
```

Ensuite exécutez la commande compilation :

```text
./build.sh buildroot
```

Cela générera rootfs.img . Remarque:

1. Vous devez modifier le fichier buildroot/package/rockchip/partinit/partinit.mk et supprimer les données utilisateur ln -s . Ce lien souple lie les données utilisateur au répertoire de données, ce qui fait que le programme de test pcba est écrasé par la partition des données utilisateur. Si vous avez besoin de ce lien, vous devez modifier le fichier mk de pcab et installer le programme de test pcba dans un autre répertoire.

2. Si l'invite d'erreur suivante est rencontrée lors de la compilation:

```text
processing option: pcba
Skipping build_pcba for missing configs:  RK_CFG_PCBA.
```

Cela signifie que l'appareil / puce de roche /. Le fichier de configuration de niveau de carte Boardconfig.mk doit être modifié en même temps. Ajouter un élément RK_ CFG_ PCBA à la configuration spécifique de la plate-forme, comme la plate-forme rk3308, comme suit :

```text
export RK_CFG_PCBA=rockchip_rk3308_pcba
```

Comme pour d'autres plateformes, ajouter rockchip_ rkxxxx_ PCBA suffit.

#### 3.3.2 Compiler en récupération {#332-compile-into-recovery}

Afin de faciliter l'essai et la finition de PCBA test en clignotant firmware une seule fois et la machine peut être redémarrée pour entrer dans le système normal après le test est terminé. Le programme d'essai PCBA peut être intégré au mode de récupération pour les essais. Si vous devez mettre à jour la partition misc pour la première fois (il y a une commande spéciale pour entrer le test PCBA dans la partition misc), démarrez le test PCBA, les commandes détaillées sont indiquées dans la figure 3-7, le contenu misc.img peut être modifié par l'UE ou un autre éditeur de hexagones. Le programme de test PCBA de RK3308 EVB est compilé comme suit : Le fichier de configuration PCBA détaillé est illustré à la figure 3-3 ci-dessous. Le fichier de configuration se trouve dans le répertoire racine /buildroot/configs/rockchip/pcba_test.config.

![Guide du développeur de test PCBA Linux Rockchip — fr 34](/docs/rockchip-linux-pcba/assets/en-p034-figure-01.webp)

Figure 3-3 Configurations PCBA détaillées dans la récupération Note : Les éléments de cette configuration peuvent être adaptés uniquement au projet de plateforme RK3308, si c'est une autre plate-forme, certaines des configurations peuvent être ajoutées ou supprimées en fonction des besoins de la plate-forme, afin d'adapter la configuration matérielle et logicielle de la plate-forme. Configuration de récupération: (récupérer le répertoire de configuration: buildroot/configs/rockchip_rk3308_recovery_defconfig )

![Guide du développeur de test PCBA Linux Rockchip — fr 34](/docs/rockchip-linux-pcba/assets/en-p034-figure-02.webp)

Figure 3-4 Configuration détaillée de la récupération Comme le montre la figure ci-dessus, la configuration détaillée de PCBA est incluse dans le fichier de configuration de la récupération. Exécuter dans le répertoire racine du projet :

```text
./build.sh recovery
```

Le fichier exécutable après compilation est affiché ci-dessous:

![Guide du développeur de test PCBA Linux Rockchip — fr 34](/docs/rockchip-linux-pcba/assets/en-p034-figure-03.webp)

Figure 3-5 Résultats de compilation du code d'essai PCBA

En raison de la conception du matériel, les clients doivent modifier le code d'élément de test dans l'exteral/rk_pcba_test selon votre propre configuration de niveau de carte. Le code fourni dans le SDK n'est adapté que pour les cartes RK EVB, et certains codes d'éléments de test peuvent ne pas être adaptés à un matériel personnalisé. Si vous modifiez le code de test PCBA de l'appareil, veuillez exécuter la commande suivante dans le répertoire racine du projet SDK après avoir modifié le code:

```text
make pcba-rebuild
```

Ensuite, exécutez la récupération ./build.sh , générera ecovery.img dans le répertoire ./buildroot/output/rockchip_rk3308_recovery/images/ : Exécutez la commande suivante dans le répertoire racine :

```text
./mkfirmware.sh
```

Pour générer tous les firmwares de partition sous le répertoire root root root dedev/ . Télécharger le firmware recovery.img dans la partition de récupération. Les méthodes de compilation des PCBA d'autres plateformes se réfèrent aux documents de chaque plateforme. Remarque:

1. Le fstab dans le répertoire racine /buildroot/board/rockchip/rk3308/fs-overlay-pcba/etc n'est pas nécessaire, pour lequel le fstab généré par partinit sera écrasé, ce qui cause une anomalie du mode de récupération.

```text
~/3308/buildroot/board/rockchip/rk3308/fs-overlay-pcba/etc $ ls
asound.conf  init.d  inittab  profile.d
```

2. Le fichier buildroot/package/rockchip/partinit/partinit.mk doit être modifié et les données utilisateur doivent être supprimées, ce lien souple reliera les données utilisateur au répertoire de données, ce qui entraînera l'écrasement du programme de test pcba par la partition utilisateur. Si vous avez besoin de ce lien, vous devez modifier le fichier pck mk et installer le programme de test pcba dans d'autres répertoires.

3. Vous devez modifier buildroot/package/rockchip/pcba/Config.in et pcba.mk comme suit:

![Guide du développeur de test PCBA Linux Rockchip — fr 35](/docs/rockchip-linux-pcba/assets/en-p035-figure-01.webp)

Figure 3-6 Modification de la configuration et du fichier Makefile de pcba

La modification supprime le lien mou du répertoire de données aux données utilisateur dans le mode de récupération, sinon elle affectera la fonction de lecture audio pendant le démarrage du système normal. Recréer le répertoire de données et copier le programme binaire généré dans le répertoire de données utilisateur vers le répertoire de données.

4. La PCBA est testée en récupération. La partition misc doit être téléchargée avec la commande de test misc.img og pcba.

5. Comme le montre la figure 3-7, le format de commande de pcba dans le misc:

![Guide de développement de test PCBA Linux Rockchip — fr 36](/docs/rockchip-linux-pcba/assets/en-p036-figure-01.webp)

Figure 3-7 Format de commande pour le test PCBA en misc.img

5. La fin de l'outil de test PCBA doit configurer -needreboot--: true dans le fichier JSON. Il enverra des informations de redémarrage à l'appareil après que le test aura été terminé et réussi. Après réception du message, l'appareil va effacer la commande factory_pcba_test dans la partition misc et la réinitialiser à la commande wipe_all qui est utilisée pour formater la partition utilisateur ( partition d'utilisateur) dans le mode de récupération suivant et entrer dans le système normal.Ci-dessous est la configuration --meta--y contenant -needreboot-y.

```text
"meta": {
    "version": "1.0",
    "author": "rockchip_dep3",
    "description": "PCBA Motherboard Functional Testing Configuration",
    "needreboot": true
},
```

6. Modifier echo_pcbatest_server.c. Lorsque le test est réussi, préparez-vous à redémarrer l'appareil. L'interface exit_pcba_test_mode comme indiqué ci-dessous, ajouter le jugement du mode de récupération et réinitialiser la commande d'usine (écrire la commande wipe_all en misc), prêt à redémarrer puis entrer dans le mode de récupération pour formater la partition utilisateur et entrer dans le système normal.

![Guide de développement de test PCBA Linux Rockchip — fr 36](/docs/rockchip-linux-pcba/assets/en-p036-figure-02.webp)

Figure 3-9 Modification de la echo_pcbatest_server.c

7. Problèmes qui peuvent se poser lors de l ' essai d ' enregistrement

Si le test d'enregistrement PCBA comporte plus de 2 canaux, par exemple, utilisez la commande suivante pour enregistrer :

```text
arecord -Dhw:0,0 -f S16_LE -r 48000 -c 4 /tmp/record.wav
```

L'enregistrement à 4 canaux a été utilisé ici, mais le résultat peut être seulement 2 canaux de données. Lorsque ce cas se produit, vérifiez la configuration dans Buildroot/configs/rockchip/audio.config . BR2_PACKAGE_PULSEAUDIO=y et BR2_PACKAGE_PULSEAUDIO_DAEMON=y doivent être désactivés.

```text
buildroot/configs$ git diff rockchip
diff --git a/configs/rockchip/audio.config b/configs/rockchip/audio.config
index 8cf1207..f23cb5a 100644
--- a/configs/rockchip/audio.config
+++ b/configs/rockchip/audio.config
@@ -8,8 +8,8 @@ BR2_PACKAGE_ALSA_UTILS_ALSACONF=y
 BR2_PACKAGE_ALSA_UTILS_AMIXER=y
 BR2_PACKAGE_ALSA_UTILS_APLAY=y
 BR2_PACKAGE_LIBMAD=y
-BR2_PACKAGE_PULSEAUDIO=y
-BR2_PACKAGE_PULSEAUDIO_DAEMON=y
+#BR2_PACKAGE_PULSEAUDIO=y
+#BR2_PACKAGE_PULSEAUDIO_DAEMON=y

 # Copy alas configs
 BR2_PACKAGE_ALSA_CONFIG=y
```

## 4. Essai PCBA avec écran {#4-pcba-test-with-screen}

Certaines plateformes RK supportent l'affichage avec un écran. Par conséquent, pour les tests PCBA sans ordinateurs, vous pouvez afficher directement les éléments de test PCBA et les résultats de test à l'écran tout comme Android PCBA test exécuté sur d'autres plates-formes de RK. Cette section présentera le test PCBA dans ce cas. Il faudra prendre la plate-forme PX3-SE comme exemple pour décrire le test PCBA sous Linux avec écran dans les détails. En raison des différences de plate-forme, les utilisateurs doivent ajuster les configurations correspondantes en fonction de leurs propres plates-formes.

### 4.1 Code d ' essai {#41-test-code}

Tous les codes de test PCBA et d'affichage à l'écran sont situés dans le répertoire externe/rk_pcba_test. Le code de test PCBA pour la plate-forme Linux hérite de l'approche de test de la plate-forme Android, en utilisant le fichier de configuration rk_pcba_test/test_config.cfg pour spécifier quels éléments de test doivent être exécutés et affichés. Pour plus de détails sur un élément d'essai spécifique, veuillez consulter les exemples de configuration du module d'essai dans test_config.cfg . Les utilisateurs qui souhaitent ajouter des éléments de test personnalisés peuvent également utiliser un cas de test du répertoire rk_pcba_test/pcba_minui comme modèle pour

étendre et écrire leur propre code d'article de test. Après l'achèvement, n'oubliez pas de l'ajouter à cMakeList.txt pour l'inclure dans la construction.

### 4.2 Compilation et configuration Introduction {#42-compilation-and-configuration-introduction}

Fichiers de configuration du paquet PCBA sous Buildroot: buildroot/package/rockchip/rockchip-pcba/Config.in fichier:

```text
config BR2_PACKAGE_PCBA
    bool "Rockchip pcba test"
    help
      Rockchip pcba test.

if BR2_PACKAGE_PCBA

config BR2_PACKAGE_PCBA_SCREEN
    bool "pcba with screen"
    select BR2_PACKAGE_LIBDRM
    select BR2_PACKAGE_LIBPNG
    select BR2_PACKAGE_LIBPTHREAD_STUBS
    select BR2_PACKAGE_LIBZIP
    help
      Enable screen support for PCBA testing.
      Note: This will automatically enable the required graphics
      libraries (libdrm, libpng, libzip) and threading support.

endif
```

Description de la fonction: Rockchip PCBA Intégration du programme de test Dépendances conditionnelles: Lorsque BR2_PACKAGE_PCBA_SCREEN est activé, les paquets de dépendance suivants sont automatiquement sélectionnés: - BR2_PACKAGE_LIBDRM : Direct Rendering Manager graphics library - BR2_PACKAGE_LIBPNG : PNG image processing library - BR2_PACKAGE_LIBPTHREAD_STUBS : POSIX thread compatibility library - BR2_PACKAGE_LIBZIP : ZIP compressed file processing library Explication pour buildroot/package/rockchip/rockchip-pcba/rockchip-pcba.mk :

```text
################################################################################
#
# rockchip-pcba project
#
################################################################################

ROCKCHIP_PCBA_SITE = $(TOPDIR)/../external/rk_pcba_test
ROCKCHIP_PCBA_SITE_METHOD = local

ifeq ($(BR2_PACKAGE_PCBA_SCREEN),y)
ROCKCHIP_PCBA_CONF_OPTS = -DROCKCHIP_PCBA_WITH_UI=ON
```

```text
ROCKCHIP_PCBA_DEPENDENCIES = zlib libpthread-stubs libpng libdrm
endif

define ROCKCHIP_PCBA_INSTALL_TARGET_CMDS
    $(INSTALL) -d -m 0755 $(TARGET_DIR)/data
    $(INSTALL) -D -m 0755 $(@D)/rk_pcba_test/* $(TARGET_DIR)/data
endef

$(eval $(cmake-package))
```

Ce fichier .mk définit les macros de configuration PCBA correspondantes en fonction des configurations de la plate-forme spécifiées dans le répertoire configs. Explication : Si un test PCBA équipé d'un écran est configuré (c.-à-d. BR2_PACKAGE_PCBA_SCREEN=y), la configuration PCBA définit PCBA_WITH_UI . Il définit également les dépendances des bibliothèques connexes : zlib, libpthread-stubs, libpng et libdrm. Note : PCBA_CONF_OPTS et PCBA_DEPENDENCIES représentent la syntaxe spécifique aux fichiers mk. Si votre plateforme actuelle nécessite une prise en charge pour les tests PCBA équipés d'écran, ajoutez les définitions de votre plateforme en suivant l'approche utilisée pour les autres plateformes dans ce fichier rockchip-pcba.mk. Le fichier .mk définit la macro de configuration PCBA correspondante en fonction de la définition de la configuration de la plate-forme dans le fichier de configuration dans les configurations.

```text
ifeq ($(BR2_PACKAGE_PX3SE),y)
ifeq ($(BR2_PACKAGE_PCBA_SCREEN),y)
PCBA_CONF_OPTS = -DPCBA_WITH_UI=ON
PCBA_DEPENDENCIES = zlib libpthread-stubs libpng libdrm
endif
PCBA_CONF_OPTS += -DPCBA_PX3SE=ON
endif
```

Note : si la plate-forme PX3-SE est définie, c'est-à-dire BR2_PACKAGE_PX3SE=y , et que le test PCBA avec écran est configuré, c'est-à-dire BR2_PACKAGE_PCBA_SCREEN=y , l'élément de configuration de PCBA définit PCBA_WITH_UI , et définit les bibliothèques dépendantes zlib libpthread-stubs libpng libdrm en même temps. Tant que la plate-forme PX3-SE est définie, les éléments de configuration définiront la macro PCBA_PX3SE. Note : PCBA_CONF_OPTS et PCBA_DEPENDENCIES sont une syntaxe unique dans le fichier mk. Si votre plateforme doit supporter le test PCBA avec écran, suivez la définition d'autres plateformes dans le fichier pcba.mk et ajoutez la définition de votre plateforme. Les configurations clés des configs/rockchip_px3se_pcba_defconfig sont les suivantes:

```text
#include "base/pcba.config"
......
BR2_PACKAGE_PX3SE=y
BR2_PACKAGE_PCBA_SCREEN=y
......
```

### 4.3 Exécution {#43-execution}

Veuillez consulter board/rockchip/px3se/fs-overlay-pcba/data/RkLunch.sh

```text
#! /bin/sh
if [ -f "pcba-core" ]; then
pcba-core &
fi

echo_pcbatest_server &
echo_auto_test echo_wlan_test &
echo_auto_test echo_bt_test &
echo_auto_test echo_ddr_test &
echo_auto_test echo_emmc_test &
echo_auto_test echo_rtc_test &

board/rockchip/px3se/fs-overlay-pcba/etc/init.d/S98_lunch_init
source /etc/profile.d/RkEnv.sh

case "$1" in
  start)
        source /data/RkLunch.sh
        printf "insmod vcodec service...\n"
        insmod /system/etc/firmware/vcodec_service.ko
        ;;
  stop)
        printf "stop finished\n"
        ;;
  *)
        echo "Usage: $0 {start|stop}"
        exit 1
        ;;
esac
exit 0
```

Mettez RkLunch.sh dans le script d'initialisation du démarrage pour exécuter pcba-core et d'autres éléments de test de démarrage en arrière-plan après le démarrage.

## 5. Annexe {#5-appendix}

### 5.1 Résumé des erreurs courantes {#51-summary-of-common-errors}

#### 5.1.1 Erreur d'ouverture de l'outil PCBA {#511-opening-pcba-tool-error}

Comme le montre la figure 5-1, l'erreur suivante -Initialize RKupdate dll échoué est déclenchée lorsque l'outil est ouvert.

![Guide de développement de test PCBA Linux Rockchip — fr 41](/docs/rockchip-linux-pcba/assets/en-p041-figure-01.webp)

Figure 5-1 Ouverture de l'outil PCBA Analyse d'erreur : Cette erreur est causée par une mauvaise configuration du chemin du fichier lors de l'installation de l'outil. Solution : Comme indiqué dans la figure ci-dessous, dans le répertoire d'installation d'outils, ouvrez config.ini et modifiez le chemin LogPath et TestPath comme répertoire d'installation d'outils en cours. Par exemple, le chemin d'installation de l'outil est dans le répertoire D:\ROCKCHIP\PCBATool. Définir LogPath= D:\ROCKCHIP\PCBAToo\Log\ Définir TestPath=D:\ROCKCHIP\PCBAToo\test\

![Guide de développement de test PCBA Linux Rockchip — fr 41](/docs/rockchip-linux-pcba/assets/en-p041-figure-02.webp)

Figure 5-2 fichier de configuration pcba config.ini

#### 5.1.2 Échec avant Adb {#512-adb-forward-fail}

Comme le montre la figure 5-3, l'outil invite -adb à faire une défaillance en avant -après avoir ouvert l'outil :

![Guide de développement de test PCBA Linux Rockchip — fr 42](/docs/rockchip-linux-pcba/assets/en-p042-figure-01.webp)

Figure 5-3 Adb Forward Fail Analysis: La raison de ce problème peut être que la BAD reconnaît plusieurs appareils, ce qui fait que l'outil ne démarre pas correctement le programme de la BAD pour démarrer le service. Solution : Ouvrez une fenêtre de commande sur PC, et cd vers le chemin d'installation de l'outil adb sur la fenêtre CMD. Exécuter la commande -devices adb pour vérifier s'il y a plusieurs périphériques connectés. S'il y a plusieurs appareils connectés au PC, débranchez d'autres appareils pour résoudre ces problèmes. Ou tuez le service de la pub et rouvrez-le. Exécuter la commande suivante en ligne de commande CMD :

```text
adb kill-server
adb start-server
```

Essaie encore plus tard.

#### 5.1.3 Impossible de connecter le périphérique sous la fenêtre 10 {#513-unable-to-connect-device-under-window-10}

Si vous lancez l'outil de test PCBA sous la fenêtre 10, vous pouvez rencontrer un périphérique ADB qui n'est pas correctement connecté à l'appareil. La raison de ce problème est le programme est incompatibilité avec le système. La solution est que essayer d'ouvrir le programme de test en utilisant le mode de compatibilité win7. Cliquez-droit sur l'icône de l'outil --&gt; Propriétés --&gt; Compatibilité Tab --&gt; -Désactiver ce programme en mode compatibilité.

![Guide de développement de test PCBA Linux Rockchip — fr 43](/docs/rockchip-linux-pcba/assets/en-p043-figure-01.webp)

Figure 5-4 Impossible de connecter correctement l'appareil sous le système Win 10

#### 5.1.4 Échec de la mise en ligne du fichier {#514-upload-file-fail}

Si la boîte de dialogue -upload fall, c'est parce que le programme de service de test echo_pcbatest_server du PCBA ne fonctionne pas avec succès sur le système actuel, ce qui fait que l'outil essaie de pousser un binaire de la BAD locale vers le périphérique, mais il n'y a pas de fichier dans le répertoire "test" du répertoire local d'installation des outils, donc cette boîte de dialogue d'erreur sera rapportée. Solution : veuillez vérifier la configuration de l'appareil pour s'assurer que :

1. Il y a --echo_pcbatest_server-- et d'autres programmes de bin d'éléments de test sont tous dans le répertoire /data du périphérique;

2. Le programme de service et les éléments de test automatiques liés aux essais PCBA sont mis en place avec succès avec le système.

## Réconciliation de base en chinois, en anglais et à partir de sources plus anciennes {#chinese-baseline-english-and-older-source-reconciliation}

- Les deux sources principales sont V1.2.0, outil V1.7. ApplicationNote est V1.1.2, outil V1.6. La nouvelle source ajoute les descriptions EMMC, RTC et CAMERA automatiques, JSON meta/test_group/mes_config et VS2022 avec v143 MFC. L'ancien flux de travail utilise VS2008 SP1 et la sélection de la case à cocher enregistrée dans config.ini pour le chargement automatique du prochain lancement. Ce sont des générations séparées.
- L'anglais conserve l'ancien bouton-photo 1.4.3, supprimé en chinois; le redémarrage chinois est 1.4.3. Il est conservé ici comme matériel anglais historique. Dev_Plateform, V4l2_test et nv12_to_bmp_main concernent cet ancien bouton. Le nouveau test automatique de la caméra utilise v4l2_capture.sh et photo_check.sh. CamData est conservé mais inutilisé.
- L'ancienne case à cocher de redémarrage a été désactivée par défaut et protégée par un mot de passe fixe accessible à FAE; le réglage plus récent est JSON needreboot. L'exemple system_a/system_b A/B est une mise en page source, et non une mise en page universelle ArmSoM.
- De nouvelles constructions autonomes utilisent faire rockchip-pcba, rockchip-pcba-dirclean, rockchip-pcba-rebuild et ./build.sh buildroot. Les anciennes commandes étaient faites pcba, font pcba-dirclean, font pcba-rebuild et ./build.sh pcba. Old RK3308 sorties sous buildroot/output/rockchip_rk3308_pcba/images/ incluent rootfs.cpio, rootfs.cpio.gz, rootfs.ext2 et rootfs.squashfs; sélectionnez l'image de rootfs complète appropriée pour le système de fichiers, pas simplement pcba.img.
- L'ancien workflow de superposition nécessite BR2_ROOTFS_OVERLAY et BR2_PACKAGE_PCBA. Si la carte/rockchip/rkxxxx/fs-overlay-pcba est absente, adapter une copie RK3308. data/RkLunch.sh est inclus dans etc/init.d/S98_lunch_init pour démarrer le service de test au démarrage. Ne présumez pas que ces anciens chemins correspondent au SDK actuel.
- La récupération chinoise modifie la cible buildroot/package/rockchip/rockchip-pcba/{Config.in,rockchip-pcba.mk}; l'anglais conserve pcba/{Config.in,pcba.mk}. Le chinois nomme correctement recovery.img et rockdev/; les empreintes anglaises ecovery.img et roquettedev/. Le chinois est la référence pour ces différences.
- Le chapitre 4 de l'anglais conserve les anciennes macros PX3-SE parallèlement à la configuration générique mise à jour. Les macros conditionnelles historiques comprennent PCBA_PX3SE, PCBA_3308 et PCBA_3229GVA. L'ancien exemple de microphone-anneau PX3-SE construit echo_ringmic_test.c et relie rk_pcba_test/libmictest.so. Cela ne permet pas d'établir un soutien aux conseils arbitraires.
- Les en-têtes de protocole épelent TPYE alors que JSON utilise TYPE. La réponse EXIT réussie utilise la DMC plutôt que les SER dans la source. KEY_test, KEY-TEST et key_test diffèrent; vérifier l'implémentation. VERIFY est décrit comme la fin des essais dans le tableau et la confirmation des résultats dans l'exemple. Neuf tables de protocole ont été reconstruites sans l'extracteur PDF.
- Le texte de chargement appelle la partie 3 de la liste de test, tandis que l'aperçu de l'interface l'appelle partie 2. Les adresses de réseau privé, le serveur MES et les champs de compte ne sont que des exemples sources et n'ont pas été consultés. La table de produits chinois épele RK3358; ce qui est conservé plutôt que changé silencieusement en RK3588. Vérifiez les identifiants et le support de la plateforme contre le SDK.

Les exemples de Bluetooth chinois identifient RK3229GVA, PX3-SE et RK3308 comme des plates-formes plus anciennes qui font fonctionner la puissance Bluetooth; RK3328, RK3326, RK3358 et PX30 sont des exemples plus récents qui chargent le firmware au démarrage sans ce cycle. Ce sont des exemples spécifiques à la source.

{% endraw %}
