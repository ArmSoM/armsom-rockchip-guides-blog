---
title: Guide du développeur de buildroot Rockchip
description: Guide du développeur de buildroot Rockchip — V1.0.0
excerpt: Guide du développeur de buildroot Rockchip
translation_key: 204-rockchip-buildroot
slug: 204-rockchip-buildroot
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Construire la racine
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide du développeur de buildroot Rockchip

Référence de la plateforme ArmSoM, source V1.0.0. Cela couvre le SDK personnalisé Rockchip Buildroot, pas une garantie des mêmes extensions en amont Buildroot/Weston ou chaque ArmSoM. Correspondez au matériel actuel de SoC, de board, SDK/BSP, noyau, affichage et entrée; la source ne liste pas une version du noyau. Les exemples ne sont pas des mesures ArmSoM; aucune commande ni aucun test matériel n'ont été exécutés.

Les deux sources sont V1.0.0; les 16 chapitres sont conservés. ZH utilise trois chiffres chinois; EN/RU/DE utilise trois chiffres anglais. Les dates SDK par rapport aux années Buildroot dans le tableau de soutien semblent incohérentes et sont conservées. La valeur de l'instruction unique de la norme §4.1 uClibc est la formulation de source historique; vérifiez le SDK réel. L'exemple d'exportation §6 manque un signe d'assignation égale ; il est conservé comme un problème source, et non comme une commande prête à courir. §8 mélange foo-barboo et foo-bar_boo ; §14.7 contient la sortie:eDP-1::ropate180 avec un double côlon. Préserver et vérifier par rapport à l'analyseur réel.

Buildroot automatise la compilation croisée d'un système Linux intégré complet. Rockchip intègre les paramètres de puce BSP, les configurations d'accélération matérielle et les paquets de tiers personnalisés pour le développement secondaire. Ce qui suit est la matrice de soutien source, et non un engagement de soutien ArmSoM.

| Version Buildroot | Date de sortie du SDK (source) | Chips vérifiés par la source |
| --- | --- | --- |
| 2021.11 | 2018-06-20 | RK3588, RK356X, RK3399, RK3326/PX30/RK3358, RK3308, RK3399, RK3288, RK312X, RK3036 |
| 2018.02 | 2022-01-15 | RK356X, RK3399, RK3326/PX30/RK3358, RK3308, RK3399, RK3288, RK312X, RK3036, RK3399PRO, RK1808, RK1806, RV1126/RV1109, RK3328 |

## 1. Mécanisme de téléchargement du paquetage de la troisième partie Buildroot {#1-buildroot-third-party-package-download-mechanism}

Le SDK intègre le mécanisme de téléchargement de paquets tiers Buildroot pour garantir des téléchargements efficaces pour les clients. Un mécanisme plus souple a été adopté, qui ajoute un répertoire d'archives basé sur des paquets originaux dl, pré-stockage de tiers. Si vous ne pouvez pas vous connecter à Google, il passera à l'utilisation du miroir domestique kgithub, et prioriser le téléchargement à partir de la source spécifiée dans le script mk. Si cela échoue, il tentera la source miroir configurée dans le script mk et defconfig, et finalement recourra à la source de sauvegarde officielle. Dans l'arbre officiel, la plupart des codes sources sont obtenus à l'aide de wget; seule une petite partie est par leurs dépôts git, mercurial ou svn respectifs.

## 2. Définition des variables d'environnement {#2-setting-environment-variables}

Dans le répertoire SDK :

```text
source buildroot/envsetup.sh <config_name>
```

config_name peut être listé avec la source buildroot/envsetup.sh pour sélectionner la plateforme spécifique à la compilation.

## 3. Modules et systèmes de compilation {#3-compilation-modules-and-systems}

Choisissez une plateforme de compilation appropriée, puis vous pouvez compiler chaque paquet, qui se compose principalement de trois parties : config, build et install. Les étapes détaillées sont les suivantes. Saisissez le répertoire buildroot : Exécutez la création de &lt;package&gt; pour construire et installer un paquet et ses dépendances. Pour les paquets qui dépendent de Buildroot, il y a beaucoup de cibles spéciales de make qui peuvent être appelées indépendamment. Comme ça :

```text
make <package>-<target>
```

| Commande/cible | Descriptif |
| --- | --- |
| Source | Obtenez le code source (téléchargez tarball, les dépôts de sources clones, etc.) |
| dépend | Construire et installer toutes les dépendances nécessaires à la construction du logiciel |
| extrait | Placez le code source dans le répertoire de compilation de paquets (extract tarball, code source de copie, etc.) |
| patch | Appliquer les correctifs, le cas échéant |
| configurer | Exécutez la commande configurer, le cas échéant |
| construire | Exécuter la commande compilation |
| installation-réglage | Paquet cible : Effectuer l'installation nécessaire du paquet dans le répertoire de mise en scène |
| installer | Paquet cible : Exécuter les deux commandes d'installation précédentes Paquet hôte : Exécuter l'installation du paquet dans le répertoire hôte |

En outre, il existe d'autres objectifs utiles

| commande/cible | Descriptif |
| --- | --- |
| de l'exposition | Afficher les dépendances nécessaires pour construire le paquet logiciel |
| propres | Exécutez la commande Clean du paquet, peut également désinstaller le logiciel à partir des répertoires cible et de mise en scène; notez que cela n'est pas implémenté pour tous les paquets |
| dirclean | Supprimer le répertoire complet de compilation de paquets |
| reconstruction | Ré-exécutez la commande compilation |
| reconfigurer | Ré-exécutez la commande de configuration |

Par exemple, pour construire, configurer, installer et reconstruire les modifications du paquet d'essai de puces de roche:

```text
### Compile package
buildroot$ make rockchip-test-configure
buildroot$ make rockchip-test-build
buildroot$ make rockchip-test-install

### Rebuild package
buildroot$ make rockchip-test-reconfigure
buildroot$ make rockchip-test-rebuild
buildroot$ make rockchip-test-reinstall

### Clean package
buildroot$ make rockchip-test-dirclean
```

Si vous devez modifier la configuration, vous pouvez exécuter make menuconfig , par exemple:

```text
buildroot$ make menuconfig
```

Dans l'outil de configuration, vous trouverez de l'aide pertinente décrivant le but de chaque entrée de menu. Une fois l'outil terminé, il générera un fichier .config contenant la description de configuration. Ce fichier sera utilisé par le Makefile pour effectuer les tâches requises. Puis, exécutez la commande make. Pour construire le système Buildroot, il suffit d'exécuter make .

```text
buildroot$ make
```

Enregistrer dans le fichier de configuration rootfs `buildroot$ make update-defconfig` La sortie de la compilation Buildroot se trouve dans le répertoire de sortie, qui contient plusieurs sous-répertoires :

- images : le répertoire de stockage de toutes les images (systèmes de fichiers, tels que ext2/4, squashfs, cpio, et autres images format).
- build: Tous les composants sont compilés (ceci inclut les outils nécessaires pour fonctionner sur l'hôte Buildroot et les paquets compilés pour la cible). Le répertoire build/ contient un sous-répertoire pour chaque composant.
- mise en scène : La hiérarchie est similaire à la hiérarchie du système de fichiers racine. Ce répertoire contient le paquet d'installation de la chaîne d'outils de compilation croisée et tous les paquets d'espaces utilisateur sélectionnés pour la cible. Cependant, ce répertoire n'est pas destiné à devenir le système de fichiers racine de la cible : il contient de nombreux fichiers de développement, des binaires non triés et des bibliothèques, qui sont également très grands pour les systèmes embarqués. Ces fichiers de développement sont utilisés pour fournir les bibliothèques de compilation et autres bibliothèques requises par les dépendances cibles.
- cible: Il contient presque le système de fichiers racine complet pour le
- cible : tout ce qui est nécessaire est présent (Buildraot ne peut pas les créer parce que Buildraot ne fonctionne pas en tant que racine et ne veut pas fonctionner en tant que racine). En outre, il n'a pas les permissions correctes (par exemple, le setuid pour le binaire de la boîte à tâches). Par conséquent, ce répertoire ne doit pas être utilisé pour votre cible. Vous devriez plutôt utiliser une des images construites dans le répertoire images/. Si vous devez monter une image externe dans le système de fichiers racine avec NFS, vous devez générer l'image dans le répertoire images/ en tant qu'utilisateur racine. Par rapport à la mise en place/, cible/ contient seulement les fichiers et bibliothèques nécessaires pour exécuter les applications cibles sélectionnées: les fichiers de développement (fichier d'en-tête) n'existent pas, et les binaires sont dépouillés.
- host: Contient l'installation d'outils compilés pour l'hôte, qui sont nécessaires à la bonne exécution de Buildroot, y compris la chaîne d'outils de compilation croisée.

## 4. Chaîne d'outils de compilation croisée {#4-cross-compilation-toolchain}

Buildroot propose différentes solutions pour la construction de chaînes d'outils de compilation croisée : le moteur interne de chaîne d'outils, appelé la chaîne d'outils Buildroot dans l'interface de configuration.

Le moteur de chaîne d'outils externe, appelé la chaîne d'outils externe dans l'interface de configuration.

```text
$ make menuconfig
  -> Toolchain
  │       -> Toolchain type (<choice> [=y])
```

Le SDK par défaut pour utiliser la chaîne d'outils interne.

### 4.1 Dos de la chaîne d'outils interne {#41-internal-toolchain-backend}

Le moteur de chaîne d'outils interne est un moteur intégré qui construit une chaîne d'outils de compilation croisée avant la construction, qui est utilisé pour les applications spatiales et les bibliothèques dans le système intégré cible. Ce moteur de référence est le moteur historique de Buildroot et se limite à l'utilisation de la bibliothèque uClibc C (c.-à-d. que les bibliothèques glibc et eglibc C ne sont pas supportées par ce moteur de référence). Pour des solutions utilisant glibc ou eglibc, voir le moteur de chaîne d'outils externe et le moteur de chaîne d'outils croisé). Avantages: Bonne compatibilité avec Buildroot Fast, construit seulement ce qui est nécessaire Inconvénients: Nécessite la reconstruction de la chaîne d'outils pendant un processus propre, ce qui prend du temps. Considérez l'utilisation du moteur de chaîne d'outils externe si vous voulez réduire votre temps de construction. Limité à la bibliothèque uClibc C.

### 4.2 Dos de la chaîne d'outils externe {#42-external-toolchain-backend}

Le moteur de chaîne d'outils externe permet l'utilisation des chaînes d'outils préconstruites existantes. Buildroot peut reconnaître plusieurs chaînes d'outils communes (Linaro d'ARM, Sourcery CodeBench, x86, x86-64, PowerPC, MIPS et SuperH, Blackfin toolchain d'ADI, Xilinx pour Microblaze toolchain, etc.) et peut les télécharger automatiquement, ou il peut pointer vers une chaîne d'outils personnalisée qui peut être téléchargée ou installée localement. Avantages: Permet l'utilisation de chaînes d'outils bien connues et éprouvées. Évite le temps de construction de la chaîne d'outils de compilation croisée, qui est généralement très important dans le temps de construction global du système Linux intégré. Non limité à uClibc: les chaînes d'outils glibc et eglibc sont prises en charge. Inconvénients : Si votre chaîne d'outils externe préconstruit présente des défauts, il peut être difficile d'obtenir une solution du fournisseur de la chaîne d'outils à moins que vous ne construisiez la chaîne d'outils externe avec une chaîne d'outils croisée. Le répertoire SDK est livré avec une compilation croisée intégrée. Lorsque la chaîne d'outils externe de Buildroot utilise une compilation croisée préconstruite dans le répertoire SDK préconstruits, il est comme suit:

| Répertoire | Descriptif |
| --- | --- |
| préconstruits/gcc/linux-x86/aarch64/gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu | Bras gcc 10.3.1 Boîte à outils 64 bits |
| Préconstruits/gcc/linux-x86/arm/gcc-arm-10.3-2021.07-x86_64-arm-none-linux-gnueabihf | Bras gcc 10.3.1 Chaîne à outils 32 bits |

La chaîne d'outils peut être téléchargée à partir du disque Baidu Cloud comme suit : Toolchain Download Si le SDK doit construire un module ou une application tierce, un environnement de compilation croisée doit être configuré. Par exemple, les outils de compilation croisée pour RK3562 sont situés dans le répertoire buildroot/output/rockchip_rk3562/host/usr. Le répertoire bin/ des outils et le répertoire aarch64-buildroot-linux-gnu/bin/ doivent être définis comme variables d'environnement. Exécutez le script pour configurer automatiquement les variables d'environnement dans le répertoire de haut niveau :

```text
source buildroot/envsetup.sh rockchip_rk3562
```

Saisissez la commande pour afficher :

```text
cd buildroot/output/rockchip_rk3562/host/usr/bin
./aarch64-linux-gcc --version
```

À ce stade, les informations suivantes seront imprimées:

```text
aarch64-linux-gcc.br_real (Buildroot) 12.3.0
```

Si la chaîne d'outils externe nécessite la chaîne d'outils intégrée au SDK, les configurations pertinentes de configs/rockchip/toolchain/* peuvent être intégrées.

## 5. Utilisation de ccache Buildroot {#5-using-ccache-buildroot}

Par défaut, la compilation SDK de Buildroot a activé ccache, qui est un cache compilateur. Le cache est situé à $HOME/.buildroot-ccache . Si vous voulez supprimer le cache, supprimez simplement ce répertoire. Vous pouvez également obtenir des informations statistiques sur le cache (sa taille, son nombre de coups, ses erreurs, etc.) en exécutant make ccache-stats .

## 6. Emplacement du téléchargement de paquets {#6-package-download-location}

Les différents tarballs téléchargés par Buildroot sont situés dans BR2_DL_DIR, qui est le répertoire dl par défaut. Préréglage du paquet dl peut améliorer l'efficacité de compilation et résoudre certains problèmes avec les erreurs de téléchargement de paquets tiers. L'emplacement de téléchargement SDK peut être spécifié en définissant la variable d'environnement BUILDROOT_DL_DIR.

```text
$ export BUILDROOT_DL_DIR <shared download location>
```

Ajouter la ligne à ~/.bashrc pour définir la variable d'environnement.

L'emplacement du téléchargement peut également être défini dans le fichier .config par l'option BR2_DL_DIR. Cette valeur sera dépassée par la variable d'environnement BUILDROOT_DL_DIR.

## 7. Comment ajouter de nouveaux progiciels dans Buildroot {#7-how-to-add-new-software-packages-in-buildroot}

Comment intégrer de nouveaux progiciels (bibliothèques ou applications d'espace utilisateur) dans Buildroot. Veuillez consulter les paquets connexes dans buildroot/package/rockchip/* pour ajouter de nouveaux paquets.

### 7.1 Créer un répertoire pour votre logiciel dans le répertoire de paquets {#71-create-a-directory-for-your-software-in-the-package-directory}

Par exemple, paquet/puce

### 7.2 Dossier de configuration {#72-configin-file}

Ensuite, créez un fichier Config.in qui contiendra les descriptions d'options liées à notre logiciel de puces de roche qui sont utilisées et affichées dans l'outil de configuration. Il devrait essentiellement comprendre:

```text
menuconfig BR2_PACKAGE_ROCKCHIP
        bool "Rockchip Platform"

if BR2_PACKAGE_ROCKCHIP

config BR2_PACKAGE_ROCKCHIP_HAS_ISP1
        bool
        help
         Has Rockchip ISP1
```

### 7.3 Fichiers .mk {#73-mk-files}

C'est la partie la plus difficile. Créer un fichier nommé rockchip.mk. Il décrit comment télécharger, configurer, construire, installer, etc. Selon le type de paquet, les fichiers .mk doivent être écrits de différentes manières, en utilisant différentes infrastructures : Makefile pour les paquets logiciels généraux (pas en utilisant des outils automatisés ou CMake) : Ces fichiers sont basés sur une infrastructure similaire à celle utilisée pour les paquets basés sur des outils automatisés, mais nécessitent plus de travail de la part des développeurs. Ils précisent les configurations, compilations, installations et nettoyage du colis. Cette infrastructure doit être utilisée

pour tous les paquets qui n'utilisent pas d'outils automatisés comme système de construction. À l'avenir, d'autres systèmes d'infrastructure spécialisés pourraient être écrits pour d'autres constructions. Makefile pour les logiciels basés sur des outils automatisés (autoconf, automake, etc.): Nous fournissons une infrastructure spécialisée pour ces paquets car les outils automatisés sont un système de construction très commun. Cette infrastructure doit être utilisée pour les nouveaux progiciels qui s'appuient sur eux en utilisant les outils automatisés du système de construction. Makefile pour les logiciels basés sur CMake: Nous fournissons une infrastructure dédiée à ces paquets car CMake est un système de construction de plus en plus commun avec un comportement standardisé. Cette infrastructure doit être utilisée pour les nouveaux progiciels qui dépendent de CMake.

## 8. Relations entre le nom du paquet, les éléments de configuration - Nom et la variable Makefile {#8-relationships-between-package-name-configuration-items-name-and-makefile-variable}

Dans Buildroot, il y a des relations : le nom du paquet, qui est le nom du répertoire du paquet (et le nom du fichier *.mk); le nom des éléments de configuration est déclaré dans le fichier Config.in; le préfixe variable Makefile. Les règles suivantes doivent être utilisées pour maintenir la cohérence entre ces éléments : Le répertoire de paquets et le nom *mk sont le nom du paquet lui-même (p. ex. paquet/foo- bar_boo/foo-bar_boo.mk); Le nom de cible est le nom du paquet lui-même (p. ex. foo-barboo); Les éléments de configuration sont le nom du paquet dans le capital '-' caractères remplacés par '' et préfixés par BR2_PACKAGE (p. ex. BR2_PACKAGE_FOO_BAR_BOO); Le suffixe de variable .mk commence par le nom du paquet capital comme préfixe, '-' caractères remplacés par '_'(par exemple, FOO_BAR_BOO_VERSION).

## 9. Comment ajouter un logiciel de GitHub {#9-how-to-add-a-software-package-from-github}

Les logiciels gérés sur GitHub n'ont généralement pas de lien de téléchargement pour le paquet publié. Cependant, il est possible de télécharger directement le logiciel du dépôt GitHub.

```text
FOO_VERSION = v1.0 # tag or (abbreviated) commit ID
FOO_SITE = http://github.com/<user>/<package>/tarball/$(FOO_VERSION)
```

Remarque

• FOO_VERSION peut être soit une balise, soit un identifiant de commit.

• Le nom de tarball généré par GitHub correspond à la valeur par défaut de Buildroot (par exemple foo-1234567.tar.gz), donc il n'est pas nécessaire de le spécifier dans le fichier .mk.

• Lorsque vous utilisez un identifiant de commit comme version, généralement, les 7 premiers caractères du SHA1 sont suffisants.

## 10. Développement de modules personnalisés {#10-custom-module-development}

Consultez les commutateurs de configuration de &lt;SDK&gt;/buildroot/configs/rockchip* pour le développement personnalisé de chaque module.

```text
buildroot$ tree -L 2 configs/rockchip/
configs/rockchip/
├── base  # General base packages
│   ├── base.config
│   ├── common.config
│   ├── kernel.config
│   ├── recovery.config
│   └── tiny.config
├── benchmark.config # Benchmark scoring test tools
├── chips # Chip-related configurations
│   ├── rk3036_arm.config
│   ├── rk3036.config
│   ├── rk312x_arm.config
│   ├── rk312x.config
│   ├── rk3288_arm.config
│   ├── rk3288.config
│   ├── rk3308_aarch64.config
│   ├── rk3308_arm.config
│   ├── rk3308.config
│   ├── rk3326_aarch64.config
│   ├── rk3326_arm.config
│   ├── rk3326.config
│   ├── rk3399_aarch64.config
│   ├── rk3399_arm.config
│   ├── rk3399.config
│   ├── rk3399pro_aarch64.config
│   ├── rk3399pro_arm.config
│   ├── rk3399pro.config
│   ├── rk3399pro_npu_aarch64.config
│   ├── rk3399pro_npu_arm.config
│   ├── rk3399pro_npu.config
│   ├── rk3528_aarch64.config
│   ├── rk3528.config
│   ├── rk3562_aarch64.config
│   ├── rk3562_arm.config
│   ├── rk3562.config
│   ├── rk3566_rk3568_aarch64.config
│   ├── rk3566_rk3568_arm.config
│   ├── rk3566_rk3568.config
│   ├── rk3588_aarch64.config
│   ├── rk3588_arm.config
│   └── rk3588.config
├── chromium.config # Chromium browser
├── debug.config # Debug tool configuration
├── electric.config # Electric power configuration
├── font # Font configuration
│   ├── chinese.config
│   └── font.config
├── fs # File system format configuration
│   ├── e2fs.config
│   ├── exfat.config
│   ├── ntfs.config
│   ├── ubifs.config
│   └── vfat.config
├── gdb.config # GDB debugging
├── gpu # GPU configuration
│   └── gpu.config
├── libcamera.config # libcamera configuration
├── locale
│   ├── chinese.config
│   └── locale.config
├── multimedia # Multimedia configuration
│   ├── audio.config
│   ├── camera.config
│   ├── gst
│   ├── mpp.config
│   └── rockit.config
├── npu2.config # NPU configuration
├── powermanager.config # Power management configuration
├── rknn_demo.conf
├── tee_aarch64_v2.config
├── test.config
├── toolchain # Toolchain configuration
│   ├── arm_10_aarch64.config
│   ├── arm_10_armhf.config
│   └── arm_8_armhf.config
├── weston.config # Weston configuration
├── wifibt # RKWIFIBT network configuration
│   ├── bt.config
│   ├── network.config
│   └── wireless.config
└── x11.config # X11 configuration
...
```

## 11. Applications bureautiques {#11-desktop-applications}

Buildroot utilise Weston DRM basé sur le protocole Wayland comme moteur d'affichage par défaut. Comme indiqué dans la figure suivante:

![Figure technique de source anglaise](/docs/rockchip-buildroot/assets/en-p013-figure-01.webp)

Ces applications Weston offrent quelques options de configuration de base pour les barres d'état, les arrière-plans, tels que le navigateur Chrome, Terminal, configuration des lanceurs, prévisualisation de la caméra, vidéo multicanaux, GPU, souris et autres démos. Pour plus de démos, elles peuvent être ajoutées via la configuration dans /etc/xdg/weston/weston.ini.d/*. Pour plus d'informations sur la configuration et l'utilisation des paramètres de Weston, consultez Weston Development. Remarque : Les cadres de l'assurance-chômage de tiers peuvent comporter le risque d'infraction sans autorisation commerciale. Si vous utilisez Buildroot QT/Enlightenment/Minigui/LVGL, ou d'autres cadres d'interface utilisateur sur la plateforme Rockchip, une autorisation et un soutien technique de tiers sont requis, étant donné que Rockchip ne fournit officiellement aucun soutien technique et maintenance connexe.

### 11.1 Demandes de Weston {#111-weston-applications}

Applications relatives aux clients Weston utilisés sur Wayland:

```text
/usr/bin/#
├── weston-calibrator
├── weston-clickdot
├── weston-cliptest
├── weston-confine
├── weston-content_protection
├── weston-debug
├── weston-dnd
├── weston-editor
├── weston-eventdemo
├── weston-flower
├── weston-fullscreen
├── weston-image
├── weston-multi-resource
├── weston-presentation-shm
├── weston-resizor
├── weston-scaler
├── weston-screenshooter
├── weston-simple-damage
├── weston-simple-dmabuf-egl
├── weston-simple-dmabuf-v4l
├── weston-simple-egl
├── weston-simple-shm
├── weston-simple-touch
├── weston-smoke
├── weston-stacking
├── weston-subsurfaces
├── weston-tablet
├── weston-terminal
├── weston-touch-calibrator
├── weston-transformed
```

### 11.2 Application de bureau pour les lumières {#112-enlightenment-desktop-application}

Activez simplement les configurations pertinentes comme suit:

```text
BR2_PACKAGE_EFL=y
BR2_PACKAGE_LUAJIT=y
BR2_PACKAGE_EFL_GSTREAMER1=y
BR2_PACKAGE_ENLIGHTENMENT=y
BR2_PACKAGE_EFL_WAYLAND=y
```

L'interface de fonctionnement est affichée dans l'image suivante :

![Figure technique de source anglaise](/docs/rockchip-buildroot/assets/en-p014-figure-01.webp)

### 11.3 Application de bureau LVGL {#113-lvgl-desktop-application}

Les configurations correspondantes peuvent être activées comme suit:

```text
BR2_PACKAGE_LVGL=y
BR2_PACKAGE_LVGL_COLOR_DEPTH=32
BR2_PACKAGE_LV_DRIVERS=y
BR2_PACKAGE_LV_DRIVERS_USE_DRM=y
BR2_PACKAGE_LVGL_DEMO=y
BR2_PACKAGE_RK_DEMO=y
BR2_PACKAGE_LVGL_DEMO_USE_DRM=y
BR2_PACKAGE_FREETYPE=y
```

![Figure technique de source anglaise](/docs/rockchip-buildroot/assets/en-p015-figure-01.webp)

## 12. Le Conseil de sécurité Utilisateur et mot de passe {#12-user-and-password}

Utilisateur: root Password: rockchip

## 13. Développement de Weston {#13-weston-development}

Weston est la référence officielle du protocole d'affichage libre Wayland, et le service d'affichage du SDK de Rockchip Buildroot est par défaut utilisé pour utiliser le moteur de drm Weston.

### 13.1 Modes de configuration {#131-configuration-ways}

Il existe plusieurs façons de configurer Weston dans Buildroot SDK : a. Paramètres de démarrage Ce sont les paramètres portés par la commande lors du démarrage de Weston, comme weston --tty=2 . Il est situé dans /etc/init.d/S49weston, et l'emplacement correspondant dans le code SDK est: buildroot/package/weston/S49weston. b. Fichier de configuration weston.ini

Les fichiers .ini situés dans /etc/xdg/weston/weston.ini et /etc/xdg/weston/weston.ini.d/ . L'emplacement correspondant dans le code SDK est, par exemple: buildroot/board/rockchip/common/base/etc/xdg/weston/weston.ini . Référence:https://fossies.org/linux/weston/man/weston.ini.man c. Variables d'environnement spéciales Ces types de variables d'environnement sont généralement définis dans /etc/profile.d/weston.sh , et l'emplacement correspondant dans le code SDK est : buildroot/package/weston/weston.sh . d. Fichier de configuration dynamique Pour la fonction drm backend display, Weston in Buildroot SDK fournit un certain support de configuration dynamique. Le chemin par défaut est /tmp/.weston_drm.conf , qui peut être spécifié par la variable d'environnement WESTON_DRM_CONFIG . e. Règles Udev Certaines configurations de périphériques d'entrée dans Weston doivent être effectuées par le biais des règles udev.

## 14. Configuration spécifique {#14-specific-configuration}

### 14.1 Identification de l'écran {#141-screen-identification}

Weston distingue les dispositifs d'écran en utilisant le nom de sortie (tête). Vous pouvez obtenir des renseignements spécifiques dans le registre des démarrages de Weston :

```text
# weston&
[02:11:29.746] DRM: head 'DSI-1' found ...
```

### 14.2 Style et taille de la souris {#142-mouse-style-and-size}

Weston prend en charge le réglage du style et de la taille de la souris dans la section shell du fichier de configuration weston.ini, comme suit:

```text
# /etc/xdg/weston/weston.ini

[shell]
cursor-theme=whiteglass # Buildroot SDK supports comix/obsidian/xcursor/xcursor-transparent mouse theme packages
cursor-size=24
```

### 14.3 Configuration de la barre d'état {#143-status-bar-configuration}

Weston prend en charge la configuration de la couleur d'arrière-plan, de la position et de l'échelle de la barre d'état dans la section shell du fichier de configuration weston.ini, et la configuration des programmes de démarrage rapide dans la section lanceur, comme:

```text
# /etc/xdg/weston/weston.ini

[shell]
panel-color=0x90ff0000
# Color format is ARGB8888

panel-position=bottom
# top|bottom|left|right|none, none means disabled

panel-scale=4
# 4x scaling

[launcher]
icon=/usr/share/icons/gnome/24x24/apps/utilities-terminal.png
# Icon path

path=/usr/bin/gnome-terminal
# Shortcut launch command
```

### 14.4 Configuration du contexte {#144-background-configuration}

Weston prend en charge la configuration des motifs et des couleurs dans la section shell du fichier de configuration weston.ini, ainsi que la configuration des programmes de démarrage rapide dans la section de lancement de bureau, comme:

```text
# /etc/xdg/weston/weston.ini

[shell]
background-image=/usr/share/backgrounds/gnome/Aqua.jpg
# Absolute path of the background pattern (wallpaper)

background-type=tile
# scale|scale-crop|tile

background-color=0xff002244
# Color format is ARGB8888, takes effect when no background pattern is set

[desktop-launcher]
icon=/usr/share/icons/hicolor/256x256/apps/chromium.png
# Icon path

path=/usr/bin/chromium www.baidu.com
# Shortcut launch command
displayname=chromium
# Display name
```

### 14.5 Configuration de l'écran de veille et de verrouillage {#145-standby-and-lock-screen-configuration}

La durée de veille au ralenti pour Weston peut être configurée dans les paramètres de démarrage ou dans la section centrale du fichier weston.ini, comme suit:

```text
# /etc/init.d/S49weston
start_weston()
{
  /usr/bin/weston --idle-time=0&  # 0 means no standby, unit is seconds
}
```

Ou:

```text
# /etc/xdg/weston/weston.ini

[core]
idle-time=10
```

L'écran de verrouillage pour Weston peut être configuré dans la section shell du fichier weston.ini, comme suit :

```text
# /etc/xdg/weston/weston.ini

[shell]
locking=false
# Disable lock screen

lockscreen-icon=/usr/share/icons/gnome/256x256/actions/lock.png
# Unlock button image

lockscreen=/usr/share/backgrounds/gnome/Garden.jpg
# Lock screen background
```

### 14.6 Configuration du format de couleur d'affichage {#146-display-color-format-configuration}

Le format d'affichage par défaut pour Weston dans Buildroot SDK est ARGB8888. Pour certaines plateformes à faible performance, il peut être configuré comme RGB565 dans la section centrale de weston.ini, comme suit:

```text
# /etc/xdg/weston/weston.ini

[core]
gbm-format=rgb565
# xrgb8888|argb8888|rgb565|xrgb2101010
```

Le format d'affichage de chaque écran peut également être configuré individuellement dans la section de sortie de weston.ini, comme suit:

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

gbm-format=rgb565
# xrgb8888|argb8888|rgb565|xrgb2101010
```

### 14.7 Configuration de l'orientation de l'écran {#147-screen-orientation-configuration}

L'orientation de l'écran de Weston peut être configurée dans la section de sortie de weston.ini, comme suit:

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

transform=rotate-90
# normal|rotate-90|rotate-180|rotate-270|flipped|flipped-90|flipped-180|flipped-270
```

Si une configuration d'orientation dynamique de l'écran est requise, elle peut être configurée à travers un fichier de configuration dynamique, comme suit:

```text
echo "output:all:rotate90" > /tmp/.weston_drm.conf # Rotate all screens by 90 degrees
echo "output:eDP-1::rotate180" > /tmp/.weston_drm.conf # Rotate eDP-1 by 180 degrees
```

### 14.8 Configuration de résolution et d'échelle {#148-resolution-and-scaling-configuration}

La résolution d'écran et l'échelle pour Weston peuvent être configurées dans la section de sortie du fichier weston.ini, comme suit :

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

mode=1280x800
# Must be a valid resolution supported by the screen

scale=2
# Must be an integer multiple, support applications to achieve scaling
```

Si vous devez passer à une résolution spécifique (la résolution physique restant inchangée), vous pouvez configurer la taille de tous les écrans à travers la variable d'environnement WESTON_DRM_VIRTUAL_SIZE comme suit :

```text
# /etc/profile.d/weston.sh
export WESTON_DRM_VIRTUAL_SIZE=1024x768
```

Si vous avez besoin de configurer dynamiquement la résolution et l'échelle, vous pouvez utiliser un fichier de configuration dynamique, comme suit:

```text
echo "output:HDMI-A-1:mode=800x600" > /tmp/.weston_drm.conf # Change the resolution of HDMI-A-1 to 800x600
echo "output:eDP-1:rect=<10,20,410,620>" > /tmp/.weston_drm.conf # Display eDP-1 at position (10,20), scaled to a size of 400x600
echo "output:HDMI-A-1:size=1920x1080" > /tmp/.weston_drm.conf # Scale HDMI-A-1 to 1080p, with the physical resolution unchanged
```

Lors de l'échelle, si le module d'affichage VOP matériel ne supporte pas l'échelle, il est nécessaire de se fier à RGA pour le traitement.

### 14.9 Ecran de gel {#149-freeze-screen}

Pendant le démarrage de Weston, il y a une brève transition du logo de démarrage à l'affichage de l'interface utilisateur où l'écran devient noir. Si vous devez empêcher l'écran de devenir noir, vous pouvez rapidement geler le contenu de l'écran Weston avec les méthodes suivantes : Utilisez le paramètre --warm-up personnalisé pour commencer à afficher après le démarrage de l'interface utilisateur.

```text
# /etc/init.d/S49weston
start_weston()
{
  /usr/bin/weston --warm-up&
}
```

Ou

```text
# /etc/init.d/S49weston
start_weston()
{
  export WESTON_FREEZE_DISPLAY=/tmp/.weston_freeze # Set special configuration file path
  touch /tmp/.weston_freeze # Freeze display
  /usr/bin/weston&
  sleep 1 && rm /tmp/.weston_freeze& # Unfreeze after 1 second
}
```

Ou

```text
# /etc/init.d/S49weston
start_weston()
{
  echo "output:all:freeze" > /tmp/.weston_drm.conf # Freeze display
  /usr/bin/weston&
  ...
  sleep 1 && echo "output:all:unfreeze" > /tmp/.weston_drm.conf& # Unfreeze after 1 second
}
```

### 14.10 Configuration de l'état de l'écran {#1410-screen-status-configuration}

Le cadre DRM prend en charge la configuration de l'état de l'écran :

```text
echo on > /sys/class/drm/card0-HDMI-A-1/status # Force HDMI-A-1 to be in the connected state
# on|off|detect, detect for hot-plug
```

Pour une configuration plus spécifique de l'état de l'écran dynamique, vous pouvez utiliser des fichiers de configuration dynamique, tels que:

```text
echo "output:DSI-1:off" > /tmp/.weston_drm.conf # Turn off DSI (without unplugging)
echo "output:HDMI-A-1:freeze" > /tmp/.weston_drm.conf # Freeze HDMI-A-1
echo "output:eDP-1:on" > /tmp/.weston_drm.conf # Turn on eDP
echo "compositor:state:off" > /tmp/.weston_drm.conf # Suspend display
echo "compositor:state:sleep" > /tmp/.weston_drm.conf # Suspend display, wake up with touch screen
echo "compositor:state:freeze" > /tmp/.weston_drm.conf # Freeze display
echo "compositor:state:on" > /tmp/.weston_drm.conf # Wake up display
```

### 14.11 Gestion multiécrans {#1411-multi-screen-management}

Le Weston dans Buildroot SDK prend en charge l'affichage miroir multi-écrans, l'affichage de prolongation multi-écrans, la configuration de la position de l'écran et les fonctions de connexion à chaud. Pour l'affichage miroir, si le module d'affichage VOP matériel ne supporte pas l'échelle, il essaierait d'utiliser RGA pour le traitement. Les configurations connexes sont définies par des variables d'environnement, comme:

```text
# /etc/profile.d/weston.sh
export WESTON_DRM_PRIMARY=HDMI-A-1 # Specify HDMI-A-1 as primary monitor
export WESTON_DRM_SINGLE_HEAD=1 # Force using single monitor
export WESTON_DRM_MIRROR=1 # In mirror mode (multi-screen with the same display), without setting this environment variable will be with different display
export WESTON_DRM_KEEP_RATIO=1 # In mirror mode, scaling maintains the aspect ratio, without setting this variable will be full screen by force
export WESTON_DRM_HEAD_MODE=primary # Only enable primary monitor
export WESTON_DRM_HEAD_MODE=internal # Only enable internal monitors
export WESTON_DRM_HEAD_MODE=external # Only enable external monitors
export WESTON_DRM_HEAD_MODE=external-dual # Enable all monitors, and prefer the external ones
export WESTON_DRM_HEAD_FALLBACK=1 # Fallback to any available monitor when none matched
export WESTON_DRM_MASTER=1 # Allow disabling unused monitors

export WESTON_OUTPUT_FLOW=horizontal # Laying outputs horizontally by default
export WESTON_OUTPUT_FLOW=vertical # Laying outputs vertically by default
export WESTON_OUTPUT_FLOW=same-as # Laying outputs at (0,0) by default
```

Il prend également en charge la désactivation d'écrans spécifiques individuellement dans la section de sortie de weston.ini:

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

mode=off
# off|current|preferred|<WIDTHxHEIGHT@RATE>
```

Des fichiers de configuration dynamiques peuvent également être utilisés, comme:

```text
echo "output:HDMI-A-1:pos=100,200" > /tmp/.weston_drm.conf # Set HDMI display position
echo "output:HDMI-A-1:prefer" > /tmp/.weston_drm.conf # Set applications to default display on HDMI
echo "output:HDMI-A-1:primary" > /tmp/.weston_drm.conf # Set HDMI as the primary display
```

### 14.12 Configuration des dispositifs d'entrée {#1412-configuration-of-input-devices}

Le service Weston nécessite au moins un appareil d'entrée par défaut. S'il n'y a pas de périphérique d'entrée, les paramètres spéciaux dans la section centrale de weston.ini sont nécessaires :

```text
# /etc/xdg/weston/weston.ini

[core]
require-input=false
```

S'il y a plusieurs écrans dans Weston, vous pouvez lier les périphériques d'entrée aux écrans via les règles de l'udev env WL_OUTPUT, comme :

```text
# /lib/udev/rules.d/99-goodix-ts.rules
ATTRS{name}=="goodix-ts", ENV{WL_OUTPUT}="HDMI-A-1"
```

Ou configurer WL_SEAT :

```text
# /lib/udev/rules.d/99-goodix-ts.rules
ATTRS{name}=="goodix-ts", ENV{WL_SEAT}="seat1"
```

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

seat=seat1
```

Ou par des fichiers de configuration dynamiques, comme:

```text
echo "output:HDMI-A-1:input=*" > /tmp/.weston_drm.conf # Match all devices
echo "output:HDMI-A-1:input=" > /tmp/.weston_drm.conf # Disable input
echo "output:HDMI-A-1:input=event6" > /tmp/.weston_drm.conf
echo "output:HDMI-A-1:input=goodix*" > /tmp/.weston_drm.conf
echo "output:HDMI-A-1:input=goodix-ts" > /tmp/.weston_drm.conf
```

L'identifiant du fournisseur, l'identifiant du produit et le nom de l'appareil d'entrée peuvent être obtenus par l'outil evtest, comme:

```text
# evtest /dev/input/event8 | head -3
Input driver version is 1.0.1
Input device ID: bus 0x18 vendor 0xdead product 0xbeef version 0x28bb
Input device name: "goodix-ts"
```

### 14.13 Étalonnage de l'écran tactile {#1413-touchscreen-calibration}

Si Weston a besoin d'un calibrage par écran tactile, il peut être effectué à travers la variable d'environnement WESTON_TOUCH_CALIBRATION, comme suit:

```text
# /etc/profile.d/weston.sh
export WESTON_TOUCH_CALIBRATION="1.013788 0.0 -0.061495 0.0 1.332709 -0.276154"
```

Il peut aussi être configuré à l'aide des règles udev, comme indiqué ci-dessous :

```text
# /lib/udev/rules.d/99-goodix-ts.rules
ATTRS{name}=="goodix-ts", ENV{LIBINPUT_CALIBRATION_MATRIX}="1.013788 0.0 -0.061495 0.0 1.332709 -0.276154"
```

Les paramètres d'étalonnage peuvent être obtenus à l'aide de l'outil d'étalonnage Weston : étalonnage weston. Après avoir lancé l'outil, il génère un certain nombre de points aléatoires. Une fois cliqués en séquence, les paramètres d'étalonnage sont produits comme suit : Valeurs finales d'étalonnage : 1.013788 0,0 -0.061495 0,0

1.332709 -0.276154 Un autre outil d'étalonnage fourni par Weston peut également être utilisé : étalonnage weston-touch. Il faut donc la configurer comme suit:

```text
# /etc/xdg/weston/weston.ini

[libinput]
touchscreen_calibrator=true
calibration_helper=/bin/weston-calibration-helper.sh
```

### 14.14 Configuration sur la plate-forme sans GPU {#1414-configuration-on-the-platform-without-gpu}

Le Weston dans le SDK utilise GPU pour rendre l'accélération par défaut. Pour les plateformes sans GPU ou GPU n'est pas assez puissant, Rockchip RGA 2D accélération peut également être utilisé à la place. La configuration détaillée nécessite d'activer BR2_PACKAGE_LINUX_RGA et BR2_PACKAGE_WESTON_DEFAULT_PIXMAN dans le SDK Buildroot.

### 14.15 Configuration du module AFBC de l'ARM {#1415-arm-afbc-modifier-configuration}

Lorsque la puce prend en charge AFBC, Weston dans le SDK prend en charge l'utilisation du format de compression AFBC basé sur GPU pour l'affichage. Configuration spécifique:

```text
# /etc/profile.d/weston.sh
# export WESTON_DISABLE_ATOMIC=1
export WESTON_ALLOW_GBM_MODIFIERS=1
```

### 14.16 Réduire la résolution de l'assurance-chômage {#1416-reduce-ui-resolution}

Lorsque les performances de l'interface utilisateur ou la bande passante DDR sont insuffisantes, vous pouvez réduire la résolution de l'interface utilisateur. Configuration spécifique:

```text
echo "output:HDMI-A-1:down-scale=0.5" >> /tmp/.weston_drm.conf # UI scaling by 0.5x
```

Pour plus de détails, vous pouvez consulter la documentation de développement de Weston &lt;SDK&gt;/docs/cn/Linux/Graphics/Rockchip_Developer_Guide_Buildroot_Weston_CN.pdf .

## 15. Fonction de capture d'écran {#15-screenshot-function}

```text
buildroot:/# killall weston
buildroot:/# weston --debug&
buildroot:/# weston-screenshooter
```

Cela capture l'écran actuel.

## 16. Support pour l'affichage chinois {#16-support-for-chinese-display}

Configuration pour Weston comme suit:

```text
$ cat /etc/xdg/weston/weston.ini
[terminal]
font=Source Han Sans CN Medium
font-size=14
term=xterm-256color
```

Importer le Chinese.config à partir des configs de buildroot/rockchip/locale/ ou activer les configurations suivantes:

```text
BR2_TOOLCHAIN_GLIBC_GCONV_LIBS_COPY=y
BR2_PACKAGE_BUSYBOX_UNICODE=y
# BR2_ENABLE_LOCALE_PURGE is not set
BR2_GENERATE_LOCALE="zh_CN.UTF-8"
```

Définition des variables environnementales dans buildroot:

```text
root@rk3588:/# cat /etc/profile.d/lang.sh
export LANG=zh_CN.utf8
```

Les commits associés dans buildroot sont les suivants:

```text
buildroot$ git log --oneline
c476944fee configs: locale.config: Disable BR2_ENABLE_LOCALE_PURGE
f9654d67c8 localedef: Sync with 2018 SDK
2cbb75a54c coreutils: Support bypassing Unicode when printing
15340338dc busybox: Support bypassing Unicode when printing
5e9b8ba00c configs: rockchip: Add locale.config
863eed048e busybox: Support enabling unicode

device/rockchip$ git log --oneline
5c42211 post-rootfs.sh: Support setting LANG environment
```

## Différences de sources et suppléments {#source-differences-and-supplements}

Chinois §3 dit explicitement cible/ manque de fichiers périphériques `/dev/`; l'anglais omet cette phrase. Le chinois décrit la construction/comme tous les composants sauf la chaîne d'outils de compilation croisée, tandis que l'anglais dit tous les composants. Les deux déclarations sont enregistrées sans supposer ce qui s'applique à un SDK donné. Chinois §7 sort le chemin de paquet `builroot/package/rockchip/*`; l'anglais a `buildroot/package/rockchip/*`. L'anglais §8 omet le soulignement dans sa prose de remplacement-caractère; chinois et l'exemple utilisent `_`. Vérifier le SDK réel.

[Toolchain / 工具链 / Toolchain / Toolchain](https://eyun.baidu.com/s/3smN9fml)

[ArmSoM Docs](https://docs.armsom.org/)

[Référence de la source Weston](https://fossies.org/linux/weston/man/weston.ini.man)

{% endraw %}
