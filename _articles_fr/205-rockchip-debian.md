---
title: Guide du développeur Debian Rockchip
description: Guide du développeur Debian Rockchip — V1,8.0
excerpt: Guide du développeur Debian Rockchip
translation_key: 205-rockchip-debian
slug: 205-rockchip-debian
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: system
products: []
tags:
- ArmSoM
- Rockchip
- Debian
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide du développeur Debian Rockchip

Basé sur les sources de la Rockchip Debian V1.8.0 chinoise et anglaise (2024-09-20), conservant les 11 chapitres techniques, commandes, configurations, tableaux et figures originales. L'état de maintenance, la feuille de route, les chiffres de performance et les comptes par défaut sont des états de source historiques, et non des résultats d'essais ArmSoM ou de l'état actuel. Vérifiez le tableau, SoC, SDK/BSP, noyau et périphériques avant utilisation. Aucune commande source ou aucun test matériel n'a été exécuté.

Le PDF anglais place incorrectement plusieurs rubriques de FAQ et explications dans les boîtes de code et perd les échappatoires ou les arguments de shell. Les limites du code et la numérotation 9.1 à 9.30, y compris les sous-sections, sont rétablies par rapport au niveau de référence chinois; la dernière version anglaise 0,19/0,20/1/2 devient le 9.29/9.30/10/11. Orthographes sources `-no-sandbox` / `--no-sandbox`, `vvp8enc`, les différents ordres de padding et les valeurs de version ne sont pas silencieusement unifiés. Faibles références par défaut, racine sans mot de passe et bac à sable désactivé décrivent l'environnement de développement original, et non les recommandations de production.

| Version Debian | Plateforme | SoCs validés dans la source |
| --- | --- | --- |
| 12 | ARM | RK3588, RK3576, RK3568, RK3566, RK3562 |
| 11 | ARM | RK3588, RK3568, RK3566, RK3562, RK3399, RK3288 |
| 10 | ARM | RK3399PRO, PX30, RK3326, RK3288, RK3328, RK3126C |

<!-- source:en p6 unit:0 -->

## 1. Introduction à Debian {#1-introduction-to-debian}

<!-- source:en p6 unit:1 -->

### 1.1 Qu'est-ce que Debian {#11-what-is-debian}

<!-- source:en p6 unit:2 -->

Debian est un système d'exploitation Linux entièrement libre et open-source largement utilisé sur différents appareils. Les raisons pour choisir Debian sont les suivantes : Debian est un logiciel libre Debian est composé de logiciels libres et open-source et restera toujours 100% libre. Tout le monde est libre d'utiliser, de modifier et de distribuer. Vous pouvez construire un système Debian basé sur Rockchip pour le développement secondaire. Debian est un système d'exploitation stable et sécurisé basé sur Linux. Debian est un système d'exploitation largement utilisé sur différents appareils, y compris les ordinateurs portables, les ordinateurs de bureau et les serveurs. Depuis 1993, sa stabilité et sa fiabilité ont été bien accueillies par les utilisateurs. Nous fournissons des configurations par défaut raisonnables pour chaque logiciel. Les développeurs Debian s'efforcent de fournir des mises à jour de sécurité pour tous les paquets tout au long de leur cycle de vie. Debian a une large prise en charge matérielle. La plupart du matériel est pris en charge par le noyau Linux. Lorsque le logiciel libre ne fournit pas suffisamment de support, les pilotes de matériel propriétaire peuvent également être utilisés. Actuellement, des puces telles que Rockchip RK3588/RK3576/RK356X/RK3399/RK3288 ont été adaptées et prises en charge. Debian fournit des mises à jour en douceur. Debian est connue pour ses mises à jour faciles et fluides pendant son cycle de publication, y compris des mises à niveau faciles vers la prochaine version majeure. Rockchip a déjà été mis à niveau de Debian Stretch (9) vers Debian Buster (10), Bullseye (11) et Bookworm (12). Debian est le noyau et la base de nombreuses autres distributions.

<!-- source:en p7 unit:3 -->

De nombreuses distributions Linux populaires, comme Ubuntu, Knoppix, PureOS, SteamOS et Tails, ont choisi Debian comme base logicielle. Debian fournit tous les outils pour que chacun puisse étendre les paquets logiciels de l'archive Debian avec des paquets qui répondent à ses propres besoins. Le projet Debian est une communauté. Debian n'est pas seulement un système d'exploitation Linux. Le logiciel est produit par des centaines de bénévoles du monde entier. Même si vous n'êtes pas un programmeur ou un administrateur système, vous pouvez devenir membre de la communauté Debian.

<!-- source:en p7 unit:4 -->

### 1.2 Versions Debian prises en charge {#12-supported-debian-versions}

<!-- source:en p7 unit:5 -->

| Version | Architectures supportées | Fin de vie (estimation) | Situation actuelle |
| --- | --- | --- | --- |
| Debian 9 -Stretch | armhf et arm64 | 2022-06 | Entretien terminé |
| Debian 10 -Buster | armhf et arm64 | 2024-06 | En cours d'entretien |
| Debian 11 -Bullseye | armhf et arm64 | 2026-06 | En cours d'entretien |
| Debian 12 -Bookworm | armhf et arm64 | 2028-06 | Dans le développement |

<!-- source:en p7 unit:6 -->

De plus amples informations sur les versions de Debian Long Term Support sont disponibles sur le site officiel.

<!-- source:en p7 unit:7 -->

## 2. Démarrer rapidement avec Debian {#2-quick-start-with-debian}

<!-- source:en p7 unit:8 -->

### 2.1 Aménagement de l'environnement {#21-environment-setup}

<!-- source:en p7 unit:9 -->

Nous recommandons d'utiliser le système Ubuntu 22.04 pour la compilation. D'autres versions Linux peuvent nécessiter des ajustements correspondants aux paquets logiciels. Outre les exigences du système, il existe d'autres exigences matérielles et logicielles. Exigences matérielles : système 64 bits, espace disque supérieur à 40G. Si vous construisez plusieurs projets, vous aurez besoin d'un espace disque supplémentaire. Exigences du logiciel: système Ubuntu 22.04. Les commandes d'installation pour les paquets logiciels dont dépend la configuration de l'environnement SDK de compilation sont les suivantes:

<!-- source:en p7 unit:10 -->

```text
sudo apt-get update && sudo apt-get install git ssh make gcc libssl-dev liblz4-
tool expect expect-dev g++ patchelf chrpath gawk texinfo chrpath diffstat binfmt-
support qemu-user-static live-build bison flex fakeroot cmake gcc-multilib g++-
multilib unzip device-tree-compiler ncurses-dev libgucharmap-2-90-dev bzip2 expat
gpgv2 cpp-aarch64-linux-gnu libgmp-dev libmpc-dev bc python-is-python3 python2
```

<!-- source:en p8 unit:11 -->

Il est recommandé d'utiliser le système Ubuntu22.04 ou une version supérieure pour le développement. Si vous rencontrez des erreurs lors de la compilation, vous pouvez installer les paquets logiciels correspondants en fonction des messages d'erreur.

<!-- source:en p8 unit:12 -->

### 2.2 Obtenir le code source {#22-obtaining-the-source-code}

<!-- source:en p8 unit:13 -->

Obtenir le code source du SDK publié par le serveur de code de Rockchip, situé dans le répertoire du projet &lt;SDK&gt;/debian .

<!-- source:en p8 unit:14 -->

### 2.3 Compilation {#23-compilation}

<!-- source:en p8 unit:15 -->

Les paquets d'installation nécessaires pour la compilation Debian

<!-- source:en p8 unit:16 -->

```text
sudo dpkg -i debian/ubuntu-build-service/packages/*
sudo apt-get install -f

Note: The live-build_*.deb is sourced from
https://mirrors.ustc.edu.cn/debian/pool/main/l/live-build/
The debootstrap_*.deb is sourced from
https://mirrors.ustc.edu.cn/debian/pool/main/d/debootstrap/

Alternatively, you can install the dependency environment by:
sudo apt-get remove live-build
git clone https://salsa.debian.org/live-team/live-build.git --depth 1 -b
debian/1%20230131
cd live-build
rm -rf manpages/po/
sudo make install -j8
```

<!-- source:en p8 unit:17 -->

Compilation Debian Naviguez dans le projet SDK et compilez directement

<!-- source:en p8 unit:18 -->

```text
./build.sh debian
```

<!-- source:en p8 unit:19 -->

Ou entrez le répertoire Debian/ :

<!-- source:en p8 unit:20 -->

```text
cd debian/
```

<!-- source:en p8 unit:21 -->

Voir le répertoire courant readme.md.

<!-- source:en p9 unit:22 -->

## 3. Structure du répertoire Debian {#3-debian-directory-structure}

<!-- source:en p9 unit:23 -->

```text
debian
├── mk-base-debian.sh ##Retrieve Debian base packages and compile
├── mk-image.sh ##Package to generate ext4 firmware
├── mk-rootfs-<debian-version>.sh ##Adapt for Rockchip hardware acceleration
packages
├── mk-rootfs.sh  ##Point to specific Rootfs version, currently Bullseye and
Bookworm versions are available.
├── overlay ##Common configuration files for Rockchip platform adaptation
├── overlay-debug ##System frequently used debugging tools
├── overlay-firmware ##Storage for some device firmware, such as npu/dp, etc.
├── packages ##Contains precompiled packages for armhf/arm64 system adaptation
with hardware acceleration
├── packages-patches ##Precompiled packages with patches based on official
versions
├── readme.md ##Documentation guide
└── ubuntu-build-service ##Obtain Debian distribution from official sources, can
depend on packages and customize installation of related packages.
```

<!-- source:en p9 unit:24 -->

La structure du répertoire entier est réalisée par des scripts shell pour obtenir, construire, compiler et installer le système d'exploitation adapté aux paquets d'accélération matérielle Rockchip pour la distribution Debian Linux.

<!-- source:en p9 unit:25 -->

## 4. Guide d'utilisation de la construction en direct Debian {#4-debian-live-build-usage-guide}

<!-- source:en p9 unit:26 -->

Live build est une suite de scripts pour construire des images du système live. L'idée derrière la construction en direct est une boîte à outils qui utilise un répertoire de configuration pour automatiser et personnaliser complètement tous les aspects de la construction d'images en direct. Pour plus de instructions d'utilisation, consultez le manuel officiel du site Web Live. Dépôt source de paquets Debian (VCS: Git) dépôt source de paquets Debian en direct (en ligne)

<!-- source:en p9 unit:27 -->

### 4.1 Commandes connexes {#41-related-commands}

<!-- source:en p9 unit:28 -->

lb config Créez des répertoires auto et config ainsi que des fichiers de configuration connexes dans le répertoire courant, et exécutez le script auto/config. lb clean Exécutez le script auto/clean.

<!-- source:en p10 unit:29 -->

lb build Construisez l'image système en fonction de différents scripts de configuration dans le répertoire de configuration.

<!-- source:en p10 unit:30 -->

### 4.2 Configuration des sources de logiciels {#42-software-source-configuration}

<!-- source:en p10 unit:31 -->

Méthode 1

<!-- source:en p10 unit:32 -->

```text
lb config --mirror-bootstrap http://mirrors.ustc.edu.cn/debian --mirror-chroot-
security http://mirrors.ustc.edu.cn/debian-security/ --mirror-chroot-backports
http://mirrors.ustc.edu.cn/debian-backports/
```

<!-- source:en p10 unit:33 -->

chroot miroir : --mirror-chroot, par défaut, il utilise la valeur de --mirror-bootstrap ou crée un fichier config/archives/votre-repositoire.list.chroot avec l'adresse source. La source sera ajoutée au répertoire /etc/apt/sources.list.d/ du système en direct. Deuxième méthode

<!-- source:en p10 unit:34 -->

```text
lb config --mirror-binary http://mirrors.ustc.edu.cn/debian --mirror-binary-
security http://mirrors.ustc.edu.cn/debian-security/
```

<!-- source:en p10 unit:35 -->

Ou bien, créez un fichier config/archive/votre-répositoire.list.binary avec l'adresse source.

<!-- source:en p10 unit:36 -->

### 4.3 Personnalisation des paquets système {#43-customizing-system-packages}

<!-- source:en p10 unit:37 -->

Méthode One Placez la liste de paquets requise dans le répertoire personnalisation/package-lists et nommez-la XXX.list.chroot ou XXX.list.binary. Méthode 2 Utilisez l'option --package-lists "XXX" pour spécifier la liste de paquets sous /usr/share/live/build/package-lists/. Après l'exécution de la configuration lb, il générera quatre fichiers de configuration dans le répertoire config en fonction des paramètres de ce script : binaire, bootstrap, chroot et commun. lb build lit ces quatre fichiers de configuration, de sorte que vous pouvez également apporter des modifications spécifiques aux paramètres de ces quatre fichiers après la configuration lb. Dans auto/config, il y a des paramètres de configuration, par exemple :

<!-- source:en p11 unit:38 -->

```text
set -e

echo "I: create configuration"
export LB_BOOTSTRAP_INCLUDE="apt-transport-https gnupg"
lb config  --mirror-bootstrap "http://mirrors.ustc.edu.cn/debian"  --mirror-
chroot "http://mirrors.ustc.edu.cn/debian"  --mirror-chroot-security
"http://mirrors.ustc.edu.cn/debian-security"  --mirror-binary
"http://mirrors.ustc.edu.cn/debian"  --mirror-binary-security
"http://mirrors.ustc.edu.cn/debian-security"  --apt-indices false  --apt-
recommends false  --apt-secure false  --architectures arm64  --archive-areas
'main contrib non-free'  --backports false  --binary-filesystem ext4  --binary-
images tar  --bootappend-live "hostname=linaro-alip username=linaro"  --
bootloader "syslinux"  --bootstrap-qemu-arch arm64  --bootstrap-qemu-static
/usr/bin/qemu-aarch64-static  --cache false  --chroot-filesystem none  --
compression gzip  --debootstrap-options "--variant=minbase --include=apt-
transport-https,gnupg"  --distribution bullseye  --gzip-options '-9 --rsyncable'
--iso-publisher 'Linaro; http://www.linaro.org/; linaro-dev@lists.linaro.org'  --
iso-volume 'Linaro Bullseye $(date +%Y%m%d-%H:%M)'  --linux-flavours none  --
linux-packages none  --mode debian  --security true  --system normal  --updates
true
```

<!-- source:en p11 unit:39 -->

#### 4.3.1 Répertoire personnalisé {#431-custom-directory}

<!-- source:en p11 unit:40 -->

Les répertoires personnalisés et leurs fichiers doivent être placés sous le répertoire correspondant include dans config/ . config/binary_local-includes (avec le répertoire racine de l'image générée comme racine) config/chroot_local-includes (avec le répertoire racine du système cible comme racine)

<!-- source:en p11 unit:41 -->

#### 4.3.2 HÔTELS {#432-hooks}

<!-- source:en p11 unit:42 -->

Une fois chaque phase de live-build terminée, les scripts dans la configuration/ crochet correspondants sont exécutés. config/binary_local-hooks config/chroot_local-hooks De nouvelles versions de live-build obtiendront des correctifs à partir des répertoires live/normal.

<!-- source:en p11 unit:43 -->

```text
customization/hooks/live/
├── 0001-setup_user_linaro.binary
├── 0002-add_linaro_to_groups.binary
├── 0003-check_sudoers_for_admin.binary
├── 0021-silence-systemd.binary
├── 0022-disable-systemd-services.binary
├── 0023-lightdm-autologin.binary
└── 0098-resolvconf.binary
```

<!-- source:en p12 unit:44 -->

## 5. Introduction aux paquets précompilés Debian {#5-introduction-to-debian-precompiled-packages}

<!-- source:en p12 unit:45 -->

```text
packages/
├── arm64/armhf
│   ├── blueman
│   ├── cheese
│   ├── chromium
│   ├── glmark2
│   ├── gst-plugins-bad1.0
│   ├── gst-plugins-base1.0
│   ├── gst-plugins-good1.0
│   ├── gst-plugins-ugly1.0
│   ├── gstreamer
│   ├── gst-rkmpp
│   ├── libdrm
│   ├── libdrm-cursor
│   ├── libmali
│   ├── libv4l
│   ├── mpp
│   ├── openbox
│   ├── pcmanfm
│   ├── pipewire
│   ├── rga
│   ├── rga2
│   ├── rkaiq
│   ├── rkisp
│   ├── rknpu2
│   ├── rktoolkit
│   ├── rkwifibt
│   ├── wayland
│   ├── weston
│   ├── wireplumber
│   └── xserver
```

<!-- source:en p12 unit:46 -->

### 5.1 Homme bleu {#51-blueman}

<!-- source:en p12 unit:47 -->

Blueman est un gestionnaire Bluetooth GTK+. Blueman peut gérer efficacement l'API BlueZ et simplifier les tâches de gestion Bluetooth suivantes, telles que : Connexions commutées pour 3G/EDGE/GPRS Connecter/créer des réseaux Bluetooth Connecter des périphériques d'entrée Connecter des périphériques audio Envoyer, recevoir et parcourir des fichiers via OBEX (Object Exchange) Raccordement Les paquets précompilés sont les suivants :

<!-- source:en p13 unit:48 -->

```text
blueman/
├── blueman_2.3.5-2_arm64.deb
└── blueman-dbgsym_2.3.5-2_arm64.deb

packages-patches/blueman/
├── 0001-Blueman-Fix-DisplayPasskey-for-Keyboard.patch
└── 0002-Don-t-turn-off-the-bt-power.patch
```

<!-- source:en p13 unit:49 -->

Rockchip a mis à jour le logiciel Blueman, principalement pour résoudre les problèmes rencontrés par les appareils Bluetooth (comme les claviers et les haut-parleurs) pendant les processus de sommeil et de réveil. De plus, de nombreux logiciels Bluetooth et Wi-Fi tiers tentent de contrôler l'état de puissance des modules matériels à travers l'interface /dev/rfkill. Cependant, la plateforme Rockchip utilise des pilotes non standard fournis par le fournisseur, qui nécessitent généralement des étapes d'initialisation spécifiques et peuvent ne pas fonctionner correctement après avoir été réalimentés. Par conséquent, les scripts du SDK sont responsables de gérer de manière indépendante la puissance et les processus d'initialisation des modules Wi-Fi et Bluetooth afin d'éviter les interférences avec des logiciels tiers.

<!-- source:en p13 unit:50 -->

### 5.2 Plateforme de processus médiatique (PMP) {#52-media-process-platform-mpp}

<!-- source:en p13 unit:51 -->

Rockchip fournit une plate-forme logicielle de traitement des médias connue sous le nom de Media Process Platform (MPP), qui est une plate-forme logicielle de traitement des médias d'usage général applicable à la série Rockchip puce. Cette plateforme permet de résumer la complexité du traitement de faible niveau lié aux puces à partir du logiciel d'application, dans le but de masquer les différences entre les différentes puces et de fournir aux utilisateurs une interface de traitement des médias vidéo unifiée (Interface de processus multimédia, abrégée en MPI). Les fonctionnalités fournies par MPP comprennent: Vidéo-décodeur H.265 / H.264 / H.263 / VP9 / VP8 / MPEG-4 / MPEG-2 / MPEG-1 / VC1 / MJPEG / AV1 Video Encoding H.265 / H.264 / VP8 / MJPEG Video Processing Copie vidéo, mise à l'échelle, conversion d'espace de couleur, désentrelacement vidéo de champ (Désentrelacement) Si vous rencontrez des problèmes qui nécessitent un débogage, vous pouvez obtenir des informations plus détaillées sur le journal en permettant les commutateurs de journal suivants :

<!-- source:en p13 unit:52 -->

```text
export mpi_debug=1
export mpp_debug=1
export h264d_debug=1
export mpp_buffer_debug=2
```

<!-- source:en p13 unit:53 -->

Veuillez noter que par défaut, les journaux MPP ne sont pas directement affichés sur le terminal. Si vous souhaitez afficher les journaux dans le terminal, veuillez définir :

<!-- source:en p13 unit:54 -->

```text
export mpp_syslog_perror=1
```

<!-- source:en p13 unit:55 -->

Les commutateurs de débogage pour différentes versions du noyau sont les suivants : Pour les noyaux 4.19/5.10/6.1 (Linux 4.19 et plus) :

<!-- source:en p14 unit:56 -->

```text
echo 0x100 > /sys/module/rk_vcodec/parameters/mpp_dev_debug
cat /proc/kmsg
```

<!-- source:en p14 unit:57 -->

Pour 4.4 amandes (Linux 4.4):

<!-- source:en p14 unit:58 -->

```text
echo 0x100 > /sys/module/rk_vcodec/parameters/debug
cat /proc/kmsg
```

<!-- source:en p14 unit:59 -->

Après avoir exécuté les commandes ci-dessus, vous pourrez voir le temps d'exécution du noyau encodage et décodage à cadre unique, ce qui est très utile pour l'évaluation des performances ou l'analyse des problèmes liés au bégaiement et à la douceur. Par exemple, les renseignements sur le journal peuvent apparaître comme suit :

<!-- source:en p14 unit:60 -->

```text
rk_vcodec: fdf80200.rkvdec:0 session 2269:34 time: 14870 us hw 5430 us
rk_vcodec: fdf80200.rkvdec:0 session 2269:34 time: 13157 us hw 4132 us
rk_vcodec: fdf80200.rkvdec:0 session 2269:34 time: 12976 us hw 4098 us
rk_vcodec: fdf80200.rkvdec:0 session 2269:34 time: 11295 us hw 4070 us
...
```

<!-- source:en p14 unit:61 -->

Pour plus d'informations, veuillez consulter la documentation de développement MPP dans le répertoire &lt;SDK&gt;/docs/Linux/Multimedia du SDK. Les paquets précompilés intégrés à Debian sont les suivants :

<!-- source:en p14 unit:62 -->

```text
mpp/
├── librockchip-mpp-dev_1.5.0-1_arm64.deb
├── librockchip-mpp1-dbgsym_1.5.0-1_arm64.deb
├── librockchip-mpp1_1.5.0-1_arm64.deb
├── librockchip-vpu0-dbgsym_1.5.0-1_arm64.deb
├── librockchip-vpu0_1.5.0-1_arm64.deb
├── rockchip-mpp-demos-dbgsym_1.5.0-1_arm64.deb
└── rockchip-mpp-demos_1.5.0-1_arm64.deb
```

<!-- source:en p14 unit:63 -->

Dans le système Debian, MPP peut être intégré au cadre Rockit autodéveloppé de Rockchip et aux cadres multimédias tiers tels que GStreamer, fournissant une prise en charge du traitement multimédia robuste. Remarque : En raison des restrictions de droits d'auteur et de licences commerciales, le SDK Linux officiel ne fournit pas de support pour FFmpeg.

<!-- source:en p14 unit:64 -->

### 5.3 libv4l {#53-libv4l}

<!-- source:en p14 unit:65 -->

Un plugin v4l2 pour interfaçage du navigateur Chrome avec mpp pour mettre en œuvre le décodage matériel. Paquets précompilés:

<!-- source:en p14 unit:66 -->

```text
libv4l/
...
├── libv4l-0_1.22.1-5_arm64.deb
├── libv4l-0-dbgsym_1.22.1-5_arm64.deb
├── libv4l2rds0_1.22.1-5_arm64.deb
├── libv4l2rds0-dbgsym_1.22.1-5_arm64.deb
├── libv4lconvert0_1.22.1-5_arm64.deb
```

<!-- source:en p15 unit:67 -->

```text
├── libv4lconvert0-dbgsym_1.22.1-5_arm64.deb
├── libv4l-dev_1.22.1-5_arm64.deb
├── libv4l-rkmpp_1.5.1-1.1_arm64.deb
├── libv4l-rkmpp-dbgsym_1.5.1-1.1_arm64.deb
├── v4l-utils_1.22.1-5_arm64.deb
└── v4l-utils-dbgsym_1.22.1-5_arm64.deb
```

<!-- source:en p15 unit:68 -->

Le paquet tiers v4l-utils nécessite les correctifs suivants:

<!-- source:en p15 unit:69 -->

```text
├── 0001-libv4l2-Support-mmap-to-libv4l-plugin.patch
├── 0002-libv4l-mplane-Filter-out-multiplane-formats.patch
├── 0003-libv4l-add-V4L2_MEMORY_DMABUF-memory-support.patch
├── 0004-libv4l-mplane-plugin-add-exbuf_ioctl-for-dmabuf.patch
├── 0005-video-max-frame-change-from-32-to-64.patch
├── 0006-Support-builtin-v4l-plugins.patch
├── 0007-libv4l-Disallow-conversion-by-default.patch
```

<!-- source:en p15 unit:70 -->

Ensuite, compilez libv4l-rkmpp, le plugin pour libv4l pour l'interface avec mpp.

<!-- source:en p15 unit:71 -->

### 5.4 Chromium {#54-chromium}

<!-- source:en p15 unit:72 -->

Le navigateur Chrome intégré dans Debian est compilé sur la base du Yocto.

<!-- source:en p15 unit:73 -->

```text
chromium/
└── chromium-x11_126.0.6478.126_arm64/armhf.deb
```

<!-- source:en p15 unit:74 -->

Le navigateur Chrome prend en charge une variété de formats vidéo, y compris H264, VP8, VP9, AV1, etc. A partir de la version 105, il a ajouté le support pour le format vidéo H265. Actuellement, dans le système Debian, le décodage du matériel vidéo Chrome a été intégré, mis en œuvre par une version personnalisée du plugin Chrome, V4L2 et le décodage du matériel efficace MPP. La personnalisation du chrome implique principalement les modifications suivantes : Modifier Chrome pour activer le support v4l2 vda, ainsi que les correctifs associés Ajouter v4l2 mpp plugin Les inconvénients sont : a. Le décodage ne prend en charge que vp8, h264, h265, vp9, av1 b. Le codage ne prend en charge que vp8 et h264 c. Nécessite une modification de la compilation de Chrome (pour compléter le processus de compilation du Yocto) Nous fournissons actuellement des patchs Chrome wayland, supportant des systèmes comme Yocto, buildroot, etc. Version chrome root@linaro-alip:~# chrome --version Chrome 126.0.6478.126 stable

```text
root@linaro-alip:~# chromium --version
Chromium 126.0.6478.126 stable
```

<!-- source:en p16 unit:75 -->

### 5,5 glmark2 {#55-glmark2}

<!-- source:en p16 unit:76 -->

```text
glmark2/
├── glmark2-data_2023.01+dfsg-1_all.deb
├── glmark2-drm-dbgsym_2023.01+dfsg-1_arm64.deb
├── glmark2-drm_2023.01+dfsg-1_arm64.deb
├── glmark2-es2-drm-dbgsym_2023.01+dfsg-1_arm64.deb
├── glmark2-es2-drm_2023.01+dfsg-1_arm64.deb
├── glmark2-es2-wayland-dbgsym_2023.01+dfsg-1_arm64.deb
├── glmark2-es2-wayland_2023.01+dfsg-1_arm64.deb
├── glmark2-es2-x11-dbgsym_2023.01+dfsg-1_arm64.deb
├── glmark2-es2-x11_2023.01+dfsg-1_arm64.deb
├── glmark2-wayland-dbgsym_2023.01+dfsg-1_arm64.deb
├── glmark2-wayland_2023.01+dfsg-1_arm64.deb
├── glmark2-x11-dbgsym_2023.01+dfsg-1_arm64.deb
└── glmark2-x11_2023.01+dfsg-1_arm64.deb
```

<!-- source:en p16 unit:77 -->

Glmark2 est un outil d'étalonnage open-source pour OpenGL 2.0 et ES 2.0, généralement utilisé pour l'étalonnage des GPU. Le code open-source Glmark2 a été intégré dans Debian pour des tests spécifiques,

<!-- source:en p16 unit:78 -->

```text
usr/local/bin/test_glmark2_*.sh
├── test_glmark2_fullscreen.sh  ### Full screen test
├── test_glmark2_normal.sh ### Default display resolution test at 800x600
├── test_glmark2_offscreen.sh ### Screenless test

root@linaro-alip:~# test_glmark2_normal.sh
arm_release_ver: g24p0-00eac0, rk_so_ver: 3
=======================================================
    glmark2 2023.01
=======================================================
    OpenGL Information
    GL_VENDOR:      ARM
    GL_RENDERER:    Mali-G610
    GL_VERSION:     OpenGL ES 3.2 v1.g24p0-
00eac0.98fbd14bd397c6bd1b57c689f07cf638
    Surface Config: buf=24 r=8 g=8 b=8 a=0 depth=24 stencil=0 samples=0
    Surface Size:   1080x1920 fullscreen
=======================================================
[build] use-vbo=false:
---
```

<!-- source:en p16 unit:79 -->

Pour plus de méthodes d'utilisation, vérifiez l'aide.

<!-- source:en p16 unit:80 -->

```text
root@linaro-alip:~# glmark2-es2 --help
A benchmark for Open GL (ES) 2.0

Options:
  -b, --benchmark BENCH  A benchmark or options to run: '(scene)?(:opt1=val1)*'
                         (the option can be used multiple times)
  -f, --benchmark-file F Load benchmarks to run from a file containing a
                         list of benchmark descriptions (one per line)
```

<!-- source:en p17 unit:81 -->

```text
(the option can be used multiple times)
    --validate         Run a quick output validation test instead of
                       running the benchmarks
    --data-path PATH   Path to glmark2 models, shaders and textures
                       Default: /usr/share/glmark2
    --frame-end METHOD How to end a frame [default,none,swap,finish,readpixels]
    --off-screen       Render to an off-screen surface
    --visual-config C  The visual configuration to use for the rendering
                       target: 'red=R:green=G:blue=B:alpha=A:buffer=BUF'.
                       The parameters may be defined in any order, and any
                       omitted parameters assume a default value of '1'
    --reuse-context    Use a single context for all scenes
                       (by default, each scene gets its own context)
-s, --size WxH         Size of the output window (default: 800x600)
    --fullscreen       Run in fullscreen mode (equivalent to --size -1x-1)
-l, --list-scenes      Display information about the available scenes
                       and their options
    --show-all-options Show all scene option values used for benchmarks
                       (only explicitly set options are shown by default)
    --run-forever      Run indefinitely, looping from the last benchmark
                       back to the first
    --annotate         Annotate the benchmarks with on-screen information
                       (same as -b :show-fps=true:title=#info#)
-d, --debug            Display debug messages
-h, --help             Display help
```

<!-- source:en p17 unit:82 -->

### 5,6 gst-rkmpp {#56-gst-rkmpp}

<!-- source:en p17 unit:83 -->

GStreamer-Rockchip est un intergiciel audio et vidéo basé sur GStreamer adapté à la plateforme Rockchip, principalement en interface avec l'interface mpp. Les paquets précompilés de GStreamer-Rockchip sont les suivants:

<!-- source:en p17 unit:84 -->

```text
gst-rkmpp/
├── gstreamer1.0-rockchip1-dbgsym_1.14-4_arm64.deb
└── gstreamer1.0-rockchip1_1.14-4_arm64.deb
```

<!-- source:en p17 unit:85 -->

### 5.7 GStreamer {#57-gstreamer}

<!-- source:en p17 unit:86 -->

GStreamer comprend le cadre de base et les composantes de base. Le patch GStreamer 1.22.0 ajoute DMABUF dans la mémoire du système, ce qui peut rendre les opérations de mémoire connexes plus flexibles et efficaces, et résoudre le problème de la lecture en boucle vidéo se coinçant. Les correctifs pertinents sont les suivants:

<!-- source:en p17 unit:87 -->

```text
├── 0001-filesrc-Fix-stopping-race-in-pull-mode.patch
├── 0002-HACK-gstpad-Add-1-sec-timeout-for-activation.patch
├── 0003-HACK-caps-Consider-dmabuf-subset-of-system-memory.patch
├── 0004-gst-launch-Fix-random-hang-when-EOS.patch
```

<!-- source:en p18 unit:88 -->

### 5.8 gst-plugins-base1.0 {#58-gst-plugins-base10}

<!-- source:en p18 unit:89 -->

La base gst1-plugins fait partie du projet GStreamer, fournissant un ensemble de plugins fondamentaux pour soutenir diverses fonctions de traitement des médias. Basé sur la version officielle de la base gst-plugins de GStreamer, il améliore les performances, la compatibilité et la fonctionnalité des plugins de base de GStreamer en optimisant des aspects tels que le décodage, la lecture, le rendu vidéo, la gestion de l'interface utilisateur et le support du format de fichier. Les principales modifications sont les suivantes : Supprimé la limitation selon laquelle certains décodeurs émettent uniquement le signal drainé dans le conteneur de niveau supérieur. Amélioration du comportement de la playbin et de la playbin2, y compris la gestion des signaux finaux, l'évitement du tampon au premier bout, la résolution des problèmes d'impasse et l'amélioration des transitions vidéo. Ajout du support pour le rendu DMABUF, en particulier dans le plugin xvimagesink. Prise en charge de l'utilisation de Rockchip RGA 2D accélération dans le convertisseur vidéo. Permet l'importation directe de DMABUF dans le plugin gl, même si EGLImage ne peut pas être utilisé. Prise en charge de l'utilisation prioritaire de DirectDmabufExternal dans le téléchargeur OpenGL. Ajout de la prise en charge de formats vidéo spécifiques, tels que NV12_10LE40. Permet de désactiver les décorations de fenêtre dans xvimagesink. Paramètres appliqués de la position de la fenêtre de niveau supérieur. Ignoré exposer les événements redessinent lorsque la vidéo n'est pas prête. Ajout de la prise en charge des récepteurs audio et vidéo préférés. Correction de l'erreur dans le calcul du débit binaire d'ADPCM au format de fichier RIFF. Autorisé à désactiver QoS (Qualité du service) par défaut. Prise en charge de nouveaux formats vidéo NV16_10LE40. Les correctifs liés à la base 1.0-1.22.0 de gst-plugins sont les suivants:

<!-- source:en p18 unit:90 -->

```text
gst1-plugins-base
├── 0001-Revert-decodebin-only-emit-drained-signal-when-top-c.patch
├── 0002-playbin2-send-one-about-to-finish-per-group.patch
├── 0003-playbin-do-not-drain-on-first-EOS.patch
├── 0004-playbin2-Fix-deadlock-when-hooking-about-to-finish-s.patch
├── 0005-playbin3-Fix-Qt-videoplayer-cannot-change-video-stat.patch
├── 0006-playbin2-Add-preferred-audio-video-sink.patch
├── 0007-HACK-xvimagesink-Support-dma-buffer-rendering.patch
├── 0008-video-converter-Support-rockchip-RGA-2D-accel.patch
├── 0009-HACK-gl-egl-allow-direct-dmabuf-import-when-unable-t.patch
├── 0010-glupload-dmabuf-prefer-DirectDmabufExternal-uploader.patch
├── 0011-videoconvert-Support-preferred-formats.patch
├── 0012-glupload-Support-NV12_10LE40-and-NV12-NV12_10LE40-NV.patch
├── 0013-xvimagesink-Defer-prepare-window-when-getting-zero-w.patch
├── 0014-riff-Fix-bps-caculation-error-for-ADPCM.patch
├── 0015-xvimagesink-Allow-disabling-decorations.patch
├── 0016-xvimagesink-Apply-toplevel-window-s-position.patch
├── 0017-xvimagesink-Ignore-expose-redraw-when-video-not-read.patch
```

<!-- source:en p19 unit:91 -->

```text
├── 0018-gl-x11-Honor-render-rectangle-for-toplevel-window.patch
├── 0019-gl-wayland-Honor-render-rectangle-for-toplevel-windo.patch
├── 0020-gl-x11-Allow-disabling-decorations-for-toplevel-wind.patch
├── 0021-gst-libs-Support-NV16_10LE40.patch
├── 0022-videodecoder-Allow-disabling-QoS-by-default.patch
```

<!-- source:en p19 unit:92 -->

### 5,9 gst-plugins-bad1.0 {#59-gst-plugins-bad10}

<!-- source:en p19 unit:93 -->

Les correctifs du répertoire gst1-plugins-bad1.0 se concentrent principalement sur une série d'améliorations et de corrections pour le greffon avancé GStreamer, couvrant divers aspects tels que le traitement vidéo, le traitement audio, la gestion des fenêtres, l'optimisation des performances et l'amélioration de la compatibilité. Les principales modifications sont les suivantes : Correction de l'erreur de lecture de l'UIV dans l'analyseur H.265. Correction de la fuite de mémoire potentielle des flux VC1 dans des conditions spécifiques. Support pour diviser l'analyseur vidéo MPEG en images individuelles. Compatibilité et fonctionnalité améliorées avec les gestionnaires de fenêtres Wayland et KMS (Kernel Mode Setting), y compris la prise en charge de la position de la fenêtre, la hiérarchie, la transparence, le mode de remplissage, le mode de synchronisation et d'autres propriétés. Correction de plusieurs problèmes avec les fenêtres Wayland pendant la préparation, l'affichage et l'écran complet. Optimisé la logique du démultiplexeur MPEG-TS pour la gestion des grands groupes PCR à grande distance. Correction de la question potentielle de la double fermeture des poignées de ressources partagées pour les fenêtres KMS sous certaines conditions. Ajout de la prise en charge de NV12_10LE40, NV16_10LE40 et d'autres formats vidéo. Support pour ignorer les flux PCR corrompus. Optimisations spécifiques pour la plateforme Rockchip, y compris l'utilisation de pilotes Rockchip et le support pour HDR. Améliorations pour le gestionnaire de fenêtres KMS, notamment en évitant la sélection de connecteurs déconnectés, et prise en charge des propriétés de mise à l'échelle et de plein écran dans le réglage du mode. Permet l'utilisation de l'analyseur JPEG lors de l'analyse de l'auto-insertion binaire. Support pour l'utilisation de DMABUF dans les fenêtres Wayland. Support pour des pointeurs vidéo et tactiles transparents. Sur la base de la version officielle de gst-plugins-bad, des plugins supplémentaires tels que kmssink et waylandsink ont été ajoutés pour s'adapter à certaines fonctionnalités et à certaines solutions de problèmes de la plateforme Rockchip. Les correctifs pour gst-plugins-bad1.0-1.22.0 sont les suivants:

<!-- source:en p19 unit:94 -->

```text
gst1-plugins-bad
├── 0001-h265parser-Fix-read-vui-error.patch
├── 0002-interim-fix-vc1-stream-may-memory-leak-when-pending.patch
├── 0003-waylandsink-release-frame-callback-when-finalizing.patch
├── 0004-kmssink-Support-render-rectangle-for-plane.patch
├── 0005-kmssink-Request-window-handle.patch
├── 0006-waylandsink-Support-place-below-above.patch
├── 0007-waylandsink-Enable-changing-window-handle.patch
```

<!-- source:en p20 unit:95 -->

```text
├── 0008-kmssink-Support-setting-plane-zpos.patch
├── 0009-waylandsink-Support-setting-toplevel-window-position.patch
├── 0010-HACK-gstmpegvideoparse-Split-every-picture.patch
├── 0011-mpegtsdemux-Create-new-PCR-group-for-big-gap.patch
├── 0012-gstjpegparse-Allow-parsebin-to-use-it-for-autopluggi.patch
├── 0013-waylandsink-Drop-frame-when-window-not-ready.patch
├── 0014-waylandsink-Fix-random-crash.patch
├── 0015-camerabin2-Support-setting-default-filters.patch
├── 0016-waylandsink-Defer-prepare-window-when-getting-zero-w.patch
├── 0017-mpegts-Support-ignoring-broken-PCR-streams-by-defaul.patch
├── 0018-waylandsink-Fix-crash-when-setting-fullscreen-proper.patch
├── 0019-waylandsink-Support-window-layer-property.patch
├── 0020-waylandsink-Support-window-alpha-property.patch
├── 0021-waylandsink-Support-window-fill-mode-property.patch
├── 0022-HACK-kmssink-Open-drm-devnode-directly.patch
├── 0023-waylandsink-Use-create_immed-to-create-dmabuf.patch
├── 0024-waylandsink-Support-frame-sync-mode.patch
├── 0025-kmssink-Support-NV12_10LE40-and-NV12-NV12_10LE40-NV1.patch
├── 0026-waylandsink-Support-NV12_10LE40-and-NV12-NV12_10LE40.patch
├── 0027-waylandsink-Use-the-correct-video-info-to-access-all.patch
├── 0028-waylandsink-Prefer-to-use-waylandsink.patch
├── 0029-kmssink-Avoid-double-closing-shared-gem-handle.patch
├── 0030-kmssink-Support-ignoring-aspect-ratio.patch
├── 0031-kmssink-Support-setting-prefered-frame-syncing-mode.patch
├── 0032-waylandsink-Support-pointer-and-touch.patch
├── 0033-waylandsink-Parse-video-size-in-propose_allocation.patch
├── 0034-waylandsink-Wait-10s-for-toplevel-window-s-configure.patch
├── 0035-waylandsink-Fix-buffer-size-error-when-video-cropped.patch
├── 0036-HACK-waylandsink-Set-size-in-wl_subsurface_set_posit.patch
├── 0037-waylandsink-Support-transparent-video.patch
├── 0038-kmssink-Improve-monitor-and-plane-selection.patch
├── 0039-kmssink-Support-scaling-in-modesetting.patch
├── 0040-kmssink-Support-fullscreen-prop.patch
├── 0041-av1parser-Don-t-consider-unknown-metadata-OBUs-a-bit.patch
├── 0042-kmssink-Avoid-src-size-overflow.patch
├── 0043-waylandsink-Support-force-trying-dmabuf.patch
├── 0044-kmssink-Support-NV16_10LE40.patch
```

<!-- source:en p20 unit:96 -->

### 5.10 gst-plugins-good1.0 {#510-gst-plugins-good10}

<!-- source:en p20 unit:97 -->

Les patchs dans le répertoire gst1-plugins-good1.0 traitent principalement de l'adaptation du plugin "good" de GStreamer pour v4l2, rga, et d'autres plugins pour accueillir certaines fonctionnalités et résoudre les problèmes sur la plateforme Rockchip. Les principales modifications sont les suivantes : Ajout de la prise en charge des accélérateurs RGA 2D Rockchip pour le traitement vidéo à bascule. Prise en charge pour la configuration du périphérique vidéo par défaut. Filtrer les sources vidéo Rockchip non disponibles. Prise en charge pour la résolution maximale de capture vidéo. Augmentation de la limite VIDEO_MAX_FRAME pour prendre en charge plus de tampons de cadre. Prise en charge pour le réglage du nombre minimum de tampons pour V4L2. Prise en charge de la configuration du partage de tampons.

<!-- source:en p21 unit:98 -->

Support pour contourner le nettoyage du cache tampon pour améliorer les performances de la source V4L2. Les correctifs pour gst-plugins-good1.0-1.22.0 sont les suivants:

<!-- source:en p21 unit:99 -->

```text
gst1-plugins-good/
├── 0001-qtdemux-don-t-skip-the-stream-duration-longer-than-3.patch
├── 0002-HACK-flacparse-Handle-metadata-127.patch
├── 0003-autodetect-Add-preferred-for-autovideosink-autoaudio.patch
├── 0004-v4l2-Support-preferred-formats.patch
├── 0005-video-flip-Support-Rockchip-RGA-2D-accel.patch
├── 0006-v4l2src-Support-setting-default-device.patch
├── 0007-v4l2src-Filter-out-unavailable-RK-sources.patch
├── 0008-v4l2src-Support-setting-max-resolution.patch
├── 0009-matroska-demux-parse-Disable-QoS-lace-skipping-by-de.patch
├── 0010-v4l2-Increase-VIDEO_MAX_FRAME-to-64.patch
├── 0011-v4l2-Support-setting-v4l2-min-buffers.patch
├── 0012-v4l2-Support-disabling-buffer-sharing.patch
```

<!-- source:en p21 unit:100 -->

### 5.11 libdrm {#511-libdrm}

<!-- source:en p21 unit:101 -->

Basé sur la version officielle de LIBDRM, les principales modifications sont les suivantes : Par défaut, ouvrez le périphérique Rockchip DRM. Par défaut, contourner l'API DRM d'authentification, comme drmGetBusid, drmSetBusid, drmGetMagic, drmAuthMagic, drmSetInterfaceVersion, drmSetMaster, drmDropMaster. LIBDRM est un intergiciel multi-pilotes qui permet aux applications espace utilisateur (par exemple, comme pilotes Mesa et 2D) de communiquer avec le noyau via le protocole DRI. Voir le diagramme de structure de la MRD suivant :

<!-- source:en p22 unit:102 -->

![libdrm](/docs/rockchip-debian/assets/en-p022-figure-01.webp)

<!-- source:en p22 unit:103 -->

Les paquets libdrm précompilés sont les suivants:

<!-- source:en p22 unit:104 -->

```text
libdrm
├── libdrm2_2.4.114-1_arm64.deb
├── libdrm2-dbgsym_2.4.114-1_arm64.deb
├── libdrm-common_2.4.114-1_all.deb
├── libdrm-dev_2.4.114-1_arm64.deb
├── libdrm-tests_2.4.114-1_arm64.deb
└── libdrm-tests-dbgsym_2.4.114-1_arm64.deb
```

<!-- source:en p22 unit:105 -->

Les graphes sont les suivants:

<!-- source:en p22 unit:106 -->

```text
├── 0001-tests-meson.build-disable-nouveau-tests-for-static-b.patch
├── 0002-modetest-Speed-up-dumping-info.patch
├── 0003-HACK-Open-Rockchip-drm-device-by-default.patch
├── 0004-HACK-Bypass-auth-APIs-by-default.patch
```

<!-- source:en p22 unit:107 -->

### 5.12 curseur libdrm {#512-libdrm-cursor}

<!-- source:en p22 unit:108 -->

Ce paquet est principalement utilisé pour les problèmes avec seulement les couches AFBC sur RK3566/RK3568, avec trois fonctionnalités principales : Le vap n'a pas de couche de souris, supportant l'utilisation de superposition comme couche de souris. Prise en charge de l'affichage des calques superposés au format AFBC. Manipulation de situations anormales où la souris dépasse les limites.

<!-- source:en p23 unit:109 -->

Les caractéristiques de configuration du drm-curseur sont les suivantes:

<!-- source:en p23 unit:110 -->

```text
$cat /etc/drm-cursor.conf

# Configure file for libdrm-cursor.
#
#debug=
# log-file=
# hide=1 # hide cursors
# atomic=0 # disable atomic drm API
# max-fps=60
# allow-overlay=1 # allowing overlay planes
# prefer-afbc=0 # prefer plane with AFBC modifier supported
# num-surfaces=8 # num of egl surfaces to avoid edge moving corruption
# prefer-plane=65
# prefer-planes=61,65
# crtc-blocklist=64,83
```

<!-- source:en p23 unit:111 -->

Le journal par défaut est situé à /var/log/drm-cursor.log Les paquets précompilés de libdrm-cursor sont les suivants :

<!-- source:en p23 unit:112 -->

```text
libdrm-cursor/
├── libdrm-cursor-dbgsym_1.4.1-1_arm64.deb
├── libdrm-cursor-dev_1.4.1-1_arm64.deb
└── libdrm-cursor_1.4.1-1_arm64.deb
```

<!-- source:en p23 unit:113 -->

### 5.13 libmali {#513-libmali}

<!-- source:en p23 unit:114 -->

libmali est le kit de développement logiciel pour la série ARM Mali GPU. Rockchip fournit une série de paquets libmali précompilés pour simplifier le processus de développement. Mali GPU est une plateforme d'accélération graphique qui respecte les standards ouverts, prenant en charge le rendu graphique 2D et 3D ainsi que l'informatique générale sur le GPU (GPGPPU). Le support GPU sous le système Rockchip Linux comprend les API suivantes : OpenGL ES 1.1, 2.0, 3.2 Vulkan 1.0, 1.1 OpenCL 2.0 Note : Bien qu'OpenGL ES soit pris en charge, l'API OpenGL n'est pas prise en charge. Le nom des paquets logiciels suit cette règle : modèle GPU - version logicielle - version matérielle (si différenciée, comme r1p0 pour distinguer entre RK3288 et RK3288w) - options de compilation. En ce qui concerne les options de compilation, veuillez noter les points suivants : La version sans suffixe est x11-gbm, où GBM est un mécanisme de gestion de mémoire basé sur la configuration DRM, adapté aux programmes EGLFS, et ne dépend pas des services d'affichage X11 ou Wayland. Les versions Wayland et Wayland-gbm sont utilisées pour l'environnement d'affichage Wayland.

<!-- source:en p24 unit:115 -->

La version factice est principalement utilisée pour l'environnement de développement multimédia rockit. Différentes plateformes de puces peuvent supporter différents types d'API, et des informations spécifiques doivent être renvoyées aux manuels de puces respectifs.

<!-- source:en p24 unit:116 -->

```text
libmali/
├── libmali-valhall-g610-g13p0-dummy-dbgsym_1.9-1_arm64.deb
├── libmali-valhall-g610-g13p0-dummy_1.9-1_arm64.deb
├── libmali-valhall-g610-g13p0-gbm-dbgsym_1.9-1_arm64.deb
├── libmali-valhall-g610-g13p0-gbm_1.9-1_arm64.deb
├── libmali-valhall-g610-g13p0-wayland-gbm-dbgsym_1.9-1_arm64.deb
├── libmali-valhall-g610-g13p0-wayland-gbm_1.9-1_arm64.deb
├── libmali-valhall-g610-g13p0-x11-gbm-dbgsym_1.9-1_arm64.deb
├── libmali-valhall-g610-g13p0-x11-gbm_1.9-1_arm64.deb
...
```

<!-- source:en p24 unit:117 -->

### 5.14 RGA {#514-rga}

<!-- source:en p24 unit:118 -->

Rockchip RGA est une unité d'accélération graphique 2D. Il accélère les opérations graphiques 2D, comme le dessin point/ligne, l'échelle d'image, la rotation, les bitmaps, la composition d'image, etc. Les paquets précompilés sont les suivants : Parmi eux : RGA est adapté pour le noyau RK 4.4 et d'autres versions plus anciennes, correspondant principalement à la branche im2d du dépôt linux-rga. RGA2 est adapté pour le noyau RK 4.19, 5.10, 6.1 et d'autres versions plus récentes, correspondant principalement à la branche multi_rga_im2d_api du dépôt linux-rga.

<!-- source:en p24 unit:119 -->

```text
rga/
├── librga-dev_2.1.0-1_arm64.deb
├── librga2-deb
└── librga2_2.1.0-1_arm64.deb

rga2
├── librga2_2.2.0-1_arm64.deb
├── librga2-dbgsym_2.2.0-1_arm64.deb
└── librga-dev_2.2.0-1_arm64.deb
```

<!-- source:en p24 unit:120 -->

### 5.15 Boîte ouverte {#515-openbox}

<!-- source:en p24 unit:121 -->

Openbox est un gestionnaire de fenêtres X11 léger. Des améliorations ont été apportées à la version officielle du gestionnaire de fenêtres Openbox, en ajoutant un support pour le mouvement des contours et en limitant l'intervalle de mouvement.

<!-- source:en p25 unit:122 -->

```text
Modify /home/linaro/.config/openbox/lxde-rc.xml to wireframe, change the
drawContents content:
<drawContents>yes</drawContents> to <drawContents>no</drawContents>

Set moveInterval to limit the interval of window movement:
<moveInterval>50</moveInterval>
```

<!-- source:en p25 unit:123 -->

Pour plus de détails, reportez-vous au paquet précompilé Openbox comme suit:

<!-- source:en p25 unit:124 -->

```text
openbox/
└── openbox_3.6.1-10_arm64.deb
```

<!-- source:en p25 unit:125 -->

### 5.16 pcmanfm {#516-pcmanfm}

<!-- source:en p25 unit:126 -->

est un gestionnaire de fichiers léger, principalement utilisé pour les environnements de bureau légers, comme LXDE (Lightweight X11 Desktop Environment). Il ajoute un soutien pour les contours basés sur la version officielle. Les paquets précompilés sont les suivants:

<!-- source:en p25 unit:127 -->

```text
pcmanfm/
├── pcmanfm_1.3.2-1_arm64.deb
└── pcmanfm-dbgsym_1.3.2-1_arm64.deb
```

<!-- source:en p25 unit:128 -->

### 5.17 Fils de tuyauterie {#517-pipewire}

<!-- source:en p25 unit:129 -->

Pipewire est un cadre de service multimédia open-source conçu pour fournir des pipelines audio et vidéo flexibles et à faible latence pour les systèmes Linux modernes. Il est destiné à remplacer les cadres multimédias anciens tels que PulseAudio et le kit de connexion audio JACK, offrant une solution plus moderne et efficace. La mise à jour du paquet Pipewire est principalement due au problème d'enregistrement sonore dans la version officielle de Debian 12, pour les détails se référer au bogue officiel. Les paquets précompilés sont les suivants:

<!-- source:en p25 unit:130 -->

```text
pipewire/
└── libspa-0.2-modules_0.3.65-3+deb12u1_arm64.deb
```

<!-- source:en p25 unit:131 -->

### 5.18 Bois de construction {#518-wireplumber}

<!-- source:en p25 unit:132 -->

WirePlumber est un outil de routage audio et vidéo open source construit sur le framework PipeWire. Il fournit un système de pipeline flexible pour le traitement des flux audio et vidéo. Les modifications de version officielle visent principalement à adapter la fonction de commutation automatique du son. Les paquets précompilés sont les suivants:

<!-- source:en p26 unit:133 -->

```text
wireplumber/
├── gir1.2-wp-0.4_0.4.13-1_arm64.deb
├── libwireplumber-0.4-0_0.4.13-1_arm64.deb
├── libwireplumber-0.4-0-dbgsym_0.4.13-1_arm64.deb
├── libwireplumber-0.4-dev_0.4.13-1_arm64.deb
├── wireplumber_0.4.13-1_arm64.deb
├── wireplumber-dbgsym_0.4.13-1_arm64.deb
└── wireplumber-doc_0.4.13-1_all.deb
```

<!-- source:en p26 unit:134 -->

### 5.19 Qualité d'image automatique Rockchip {#519-rockchip-automatic-image-quality}

<!-- source:en p26 unit:135 -->

Nom complet Rockchip Qualité d'image automatique, ajuste automatiquement le processeur de signal d'image. Implémente principalement les effets Camera 3A, adaptés aux puces ISP2.x, telles que RK3588, RK3576, RK356X et autres puces. Les paquets précompilés sont les suivants:

<!-- source:en p26 unit:136 -->

```text
rkaiq/
├── camera_engine_rkaiq_rk3562_arm64.deb ##Suitable for RK3562 series chips
├── camera_engine_rkaiq_rk3568_arm64.deb ##Suitable for RK3566/RK3568 series
chips
├── camera_engine_rkaiq_rk3576_arm64.deb ##Suitable for RK3576 series chips
└── camera_engine_rkaiq_rk3588_arm64.deb ##Suitable for RK3588 series chips
```

<!-- source:en p26 unit:137 -->

### 5.20 rkisp {#520-rkisp}

<!-- source:en p26 unit:138 -->

Nom complet Rockchip Image Signal Processor, un processeur de signal d'image. Il réalise principalement des effets Camera 3A et est adapté pour les puces ISP1.X, telles que RK3288, RK3399, RK3326, PX30, etc. Le paquet précompilé est le suivant:

<!-- source:en p26 unit:139 -->

```text
rkisp/
└──  camera_engine_rkisp_v2.3.0_arm64.deb
```

<!-- source:en p26 unit:140 -->

### 5.21 rknpu2 {#521-rknpu2}

<!-- source:en p26 unit:141 -->

Nom complet Rockchip Neural Processing Unit, unité de traitement de réseau neuronal. RKNPU, les utilisateurs doivent d'abord lancer l'outil RKNN-Toolkit2 sur l'ordinateur pour convertir le modèle formé en modèle de format RKNN, puis utiliser l'API C ou Python de RKNN pour le déploiement sur la carte de développement. La pile logicielle RKNN peut aider les utilisateurs à déployer rapidement des modèles d'IA sur des puces Rockchip. Actuellement, il peut être utilisé sur des puces telles que RK356X, RK3576, RK3588, etc. Le paquet d'intégration est le suivant:

<!-- source:en p26 unit:142 -->

```text
rknpu2/
└── rknpu2.tar
```

<!-- source:en p27 unit:143 -->

### 5,22 rkwifibt {#522-rkwifibt}

<!-- source:en p27 unit:144 -->

Modules WIFI-BT débogués basés sur la plateforme Rockchip, qui comprend firmware, outils, fichiers de configuration, etc. Les paquets précompilés sont les suivants:

<!-- source:en p27 unit:145 -->

```text
rkwifibt/
├── rkwifibt-broadcom-firmware_1.0.0-1_arm64.deb
├── rkwifibt-dev-tools-dbgsym_1.0.0-1_arm64.deb
└── rkwifibt-dev-tools_1.0.0-1_arm64.deb
```

<!-- source:en p27 unit:146 -->

### 5.23 rktoolkit {#523-rktoolkit}

<!-- source:en p27 unit:147 -->

rktoolkit est une boîte à outils spécialisée pour Rockchip, comprenant des outils tels que io/update/vendor_storage/modetest/stressapptest/memtester/vendor_storage , etc.: Les paquets précompilés sont les suivants:

<!-- source:en p27 unit:148 -->

```text
rktoolkit/
├── rktoolkit_1.0.0-1_arm64.deb
└── rktoolkit-dbgsym_1.0.0-1_arm64.deb
```

<!-- source:en p27 unit:149 -->

### 5.24 Serveur X {#524-x-server}

<!-- source:en p27 unit:150 -->

Le serveur X est un terme abrégé pour le serveur d'interface graphique du système Linux. Les environnements de bureau Linux communs tels que XFCE, KDE et GNOME sont tous pris en charge par le serveur X. Actuellement, Debian utilise l'environnement de bureau léger LXDE/XFCE. Voici une comparaison des différents environnements de bureau et gestionnaires de fenêtres disponibles pour Linux:

<!-- source:en p28 unit:151 -->

| Gestionnaire d'environnement de bureau/de window | Utilisation de la mémoire | Utilisation du processeur | Tapez |
| --- | --- | --- | --- |
| KDE 4.6 | 363MB | 4% | Environnement bureautique |
| Unité | 271MB | 14% | Environnement bureautique |
| GNOME 3 | 193MB | 10% | Environnement bureautique |
| GNOME 2.x | 191MB | 1% | Environnement bureautique |
| XFCE 4.8 | 144MB | 10% | Environnement bureautique |
| LXDE | 85MB | 10% | Environnement bureautique |
| IceWM | 85MB | 2% | Environnement bureautique |
| Lumières (norme E17) | 72MB | 1% | Gestionnaire de fenêtres |
| Fluxbox | 69MB | 1% | Gestionnaire de fenêtres |
| Ouvrir une boîte | 60MB | 1% | Gestionnaire de fenêtres |
| JWM | 58MB | 1% | Gestionnaire de fenêtres |

<!-- source:en p28 unit:152 -->

Rockchip fournit les fonctionnalités améliorées suivantes pour X Server : Carte graphique spécifiée : Permet aux utilisateurs de spécifier manuellement une carte graphique ou des graphiques intégrés. Dans la section OutputClass, les dispositifs utilisant le pilote « rockchip » sont désignés comme étant le principal GPU pour prévenir les anomalies d'affichage causées par le dénombrement automatique. Accélération matérielle: supporte les modes d'accélération glamour et exa. Glamor utilise le GPU pour la composition de rendu, tandis que exa utilise le matériel RGA 2D Rockchip pour la composition de rendu (exa est commenté par défaut et doit être décommenté pour l'utiliser). Ces paramètres sont généralement configurés dans le fichier /etc/X11/xorg.conf.d/20-modesetting.conf. Prévention des déchirures : En réglant FlipFB sur "toujours", la prévention des déchirures est toujours activée pour éviter les déchirures à l'écran, mais cela peut entraîner une perte de performance pouvant atteindre 50%. Optimisation des performances : l'option MaxFlipRate commentée peut être utilisée pour limiter le taux de rafraîchissement et les cadres abandonnés pour réduire la perte de performance. Désactiver l'EDID :

<!-- source:en p29 unit:153 -->

Le paramètre NoEDID à « vrai » désactive l'EDID, qui est généralement utilisé lorsque l'information EDID du moniteur est inexacte. Correction Gamma : Activer l'utilisationGammaLUT permet d'utiliser une table de recherche de correction Gamma (LUT) pour améliorer l'affichage des couleurs. Taille de l'écran virtuel : L'option de taille virtuelle commentée peut être utilisée pour définir la taille de l'écran virtuel, qui est mise à l'échelle par le matériel VOP. Tableau physique : L'option de tableau commenté peut être utilisée pour régler le rembourrage de l'écran physique afin de régler les zones vides autour des bords de l'écran. Paramètres de l'écran et du moniteur : Un écran et un moniteur par défaut sont définis, les associant aux appareils précédemment définis, et en définissant le mode de rotation par défaut à "normal". Les utilisateurs peuvent régler l'écran à la normale (normale), à gauche (gauche), à droite (droite) et à d'autres modes de rotation par l'option Rotation dans le fichier de configuration. Le fichier de configuration spécifique est le suivant:

<!-- source:en p29 unit:154 -->

```text
### Use Rockchip DRM driver
Section "OutputClass"
    Identifier  "RockchipDRM"
    MatchDriver "rockchip"
    Option      "PrimaryGPU"     "yes"
EndSection

Section "Device"
    Identifier  "Rockchip Graphics"
    Driver      "modesetting"

### Use Rockchip RGA 2D HW accel
#    Option      "AccelMethod"    "exa"

### Use GPU HW accel
    Option      "AccelMethod"    "glamor"

    Option      "DRI"            "2"

### Set to "always" to avoid tearing, could lead to up 50% performance loss
    Option      "FlipFB"         "always"

### Limit flip rate and drop frames for "FlipFB" to reduce performance lost
#    Option      "MaxFlipRate"    "60"

    Option      "NoEDID"         "true"
    Option      "UseGammaLUT"    "true"

### Set virtual screen size (scaled by VOP hardware)
#    Option "VirtualSize" "DSI-1:600x1080"
```

<!-- source:en p30 unit:155 -->

```text
### Set physical display paddings <top,bottom,left,right>
#    Option "Padding" "DSI-1:180,300,300,540"

EndSection

Section "Screen"
    Identifier  "Default Screen"
    Device      "Rockchip Graphics"
    Monitor     "Default Monitor"
EndSection

### Valid values for rotation are "normal", "left", "right"
Section "Monitor"
    Identifier  "Default Monitor"
    Option      "Rotate"         "normal"
EndSection
```

<!-- source:en p30 unit:156 -->

Les paquets précompilés sont les suivants:

<!-- source:en p30 unit:157 -->

```text
Debian10 xserver/
├── xserver-common_1.20.4-1+deb10u3_all.deb
├── xserver-xorg-core-dbgsym_1.20.4-1+deb10u3_arm64.deb
├── xserver-xorg-core_1.20.4-1+deb10u3_arm64.deb
├── xserver-xorg-dev_1.20.4-1+deb10u3_arm64.deb
├── xserver-xorg-legacy-dbgsym_1.20.4-1+deb10u3_arm64.deb
└── xserver-xorg-legacy_1.20.4-1+deb10u3_arm64.deb

Debian11 xserver/
├── xserver-common_1.20.11-1_all.deb
├── xserver-xorg-core-dbgsym_1.20.11-1_arm64.deb
├── xserver-xorg-core_1.20.11-1_arm64.deb
├── xserver-xorg-dev_1.20.11-1_arm64.deb
├── xserver-xorg-legacy-dbgsym_1.20.11-1_arm64.deb
└── xserver-xorg-legacy_1.20.11-1_arm64.deb

Debian12 xserver/
├── xserver-common_21.1.7-3_all.deb
├── xserver-xorg-core-dbgsym_21.1.7-3_arm64.deb
├── xserver-xorg-core_21.1.7-3_arm64.deb
├── xserver-xorg-dev_21.1.7-3_arm64.deb
├── xserver-xorg-legacy-dbgsym_21.1.7-3_arm64.deb
└── xserver-xorg-legacy_21.1.7-3_arm64.deb
```

<!-- source:en p30 unit:158 -->

Le journal de démarrage est situé à /var/log/Xorg* . La version spécifique de Xserver peut être confirmée par la méthode suivante:

<!-- source:en p30 unit:159 -->

```text
root@linaro-alip:~# cat /var/log/Xorg.0.log |grep "X.Org X Server"
X.Org X Server 1.20.11
```

<!-- source:en p30 unit:160 -->

Les modifications correspondantes de Rockchip peuvent être confirmées par la méthode suivante:

<!-- source:en p31 unit:161 -->

```text
root@linaro-alip:~# cat /var/log/Xorg.0.log |grep xorg-server
[    26.786] xorg-server f805fe554 modesetting: Filter out invalid format
modifiers (https://www.debian.org/support)
```

<!-- source:en p31 unit:162 -->

### 5,25 Weston {#525-weston}

<!-- source:en p31 unit:163 -->

Weston est une implémentation de référence basée sur le protocole Wayland, un serveur d'affichage open-source. Les modifications basées sur la version officielle sont les suivantes : Gestion dynamique de l'état de l'écran (résolution, rotation, puissance allumée/arrêtée, gel, position) Taille configurable de la souris, la souris native est trop petite sur les écrans haute résolution Icônes de bureau Partage efficace de l'écran VNC Mode miroir Support pour le niveau utilisateur virtuel VT Support pour les écrans recadrés Animation de démarrage Les paquets précompilés sont les suivants :

<!-- source:en p31 unit:164 -->

```text
weston/
├── libweston-10-0_10.0.1-1_arm64.deb
├── libweston-10-0-dbgsym_10.0.1-1_arm64.deb
├── libweston-10-dev_10.0.1-1_arm64.deb
├── weston_10.0.1-1_arm64.deb
└── weston-dbgsym_10.0.1-1_arm64.deb
```

<!-- source:en p31 unit:165 -->

### 5.26 Pays du Wayland {#526-wayland}

<!-- source:en p31 unit:166 -->

Wayland est un nouveau protocole d'affichage open-source qui offre une alternative avancée au système traditionnel X Window (généralement connu sous le nom de X11). Basé sur la dernière version officielle, nous avons mis en œuvre des améliorations fonctionnelles clés, y compris le support pour wayland-egl et l'ajout de la fonctionnalité d'attente de socket dans les clients de Wayland. Les paquets précompilés sont les suivants:

<!-- source:en p31 unit:167 -->

```text
wayland
├── libwayland-bin_1.21.0-1_arm64.deb
├── libwayland-client0_1.21.0-1_arm64.deb
├── libwayland-cursor0_1.21.0-1_arm64.deb
├── libwayland-dev_1.21.0-1_arm64.deb
├── libwayland-egl1_1.21.0-1_arm64.deb
├── libwayland-egl-backend-dev_1.21.0-1_arm64.deb
└── libwayland-server0_1.21.0-1_arm64.deb
```

<!-- source:en p32 unit:168 -->

## 6. Compétences de base pour le développement Debian {#6-basic-skills-for-debian-development}

<!-- source:en p32 unit:169 -->

### 6.1 Restructuration des paquets Debian {#61-restructuring-debian-packages}

<!-- source:en p32 unit:170 -->

Les étapes de modification et de reconditionnement des paquets tiers Debian sont les suivantes : apt-get build-dep &lt;pkg&gt; ## Installer les dépendances de construction apt source &lt;pkg&gt; ## Télécharger le code source du paquet &lt;pkg&gt; Créer git et appliquer des patchs dpkg-buildpackage -b -uc -us -d ## Recompiler et recompiler Par exemple : Modifier le paquet Xserver, modifier et recompiler le deb, la méthode est la suivante Note pour confirmer que /etc/apt/sources.list a activé deb-src, et aussi mettre à jour le source avec apt update

<!-- source:en p32 unit:171 -->

```text
- Install build dependencies
`apt-get build-dep xorg-server-source`

- Download Xorg-xserver source code
`apt source xorg-server-source`

- Create git and apply patches
$ cd xorg-server_*
$ git init && git add .
$ git commit -s "xxxxx"

- Start compiling and packaging deb
dpkg-buildpackage -b -uc -us -d
```

<!-- source:en p32 unit:172 -->

### 6.2 Construction de Debian Docker {#62-debian-docker-construction}

<!-- source:en p32 unit:173 -->

Supporte la construction de code source lié à la compilation Docker à travers un environnement PC et l'emballe dans deb pour une intégration facile dans le système. Pour une référence spécifique, voir &lt;SDK&gt;/docs/en/Linux/Docker/Rockchip_Developer_Guide_Debian_Docker_EN.pdf

<!-- source:en p32 unit:174 -->

### 6.3 Gestion de partition Debian {#63-debian-partition-management}

<!-- source:en p32 unit:175 -->

Le système Debian prend en charge la gestion de partitions telles que la vérification, la redimensionnement et la montage rootfs/oem/userdata au moment du démarrage. Un service lié à redimensionner-all.service est ajouté au système, prenant en charge la fonction de redimensionnement pour les partitions de différents formats.

<!-- source:en p33 unit:176 -->

Le service système est situé à /lib/systemd/system/resize-all.service et les principaux fichiers exécutables sont /usr/bin/resize-helper et /usr/bin/disk-helper . Le journal de débogage est dans /var/log/resize-all.log , par exemple:

<!-- source:en p33 unit:177 -->

```text
root@linaro-alip:~# cat /var/log/resize-all.log
Start resizing all internal mounted partitions
Log saved to /var/log/resize-all.log
[19]: Handling /dev/sda8 /userdata ext4 rw,relatime,stripe=128
[18]: Handling /dev/sda7 /oem ext4 rw,relatime
[0]: Handling /dev/sda6 / ext4 rw,relatime
[19]: Already resized /dev/sda8(ext4)
[18]: Already resized /dev/sda7(ext4)
[0]: Already resized /dev/sda6(ext4)
```

<!-- source:en p33 unit:178 -->

En ce qui concerne le montage de partitions, la racine normale du noyau cmdline=PARTUUID=614e0000-0000 sera montée sur le répertoire racine par rootfs, et oem/userdata est écrit dans /etc/fstab où systemd gérera le montage pendant le démarrage.

<!-- source:en p33 unit:179 -->

```text
root@linaro-alip:/# cat /etc/fstab
/* <file system> <mount point>   <type>  <options>       <dump>  <pass> */
proc    /proc   proc    defaults        0 0
devtmpfs        /dev    devtmpfs        defaults        0 0
devpts  /dev/pts        devpts  mode=0620,ptmxmode=0666,gid=5   0 0
tmpfs   /dev/shm        tmpfs   nosuid,nodev,noexec     0 0
sysfs   /sys    sysfs   defaults        0 0
debugfs /sys/kernel/debug       debugfs defaults        0 0
pstore  /sys/fs/pstore  pstore  defaults      0 0
PARTLABEL=oem   /oem    ext4    defaults      0 2
PARTLABEL=userdata      /userdata       ext4  defaults  0 2

File system: Device name or UUID, or the path of a network file system (NFS).
Mount point: The mount point of the file system, such as / or /mnt/mydrive.
File system type: Such as ext4, ntfs, swap, etc.
Mount options: Options used when mounting, such as defaults, ro (read-only),
noatime, etc. Multiple options are separated by commas.
dump: This field is used for the dump command, usually set to 0, indicating no
backup is needed.
pass: This field is used for the fsck command, the number indicates the order of
fsck checking. The root file system is usually 1, other file systems are 2, set
to 0 means no check.
```

<!-- source:en p33 unit:180 -->

### 6.4 Solutions d'adaptation graphique Debian {#64-debian-graphical-adaptation-solutions}

<!-- source:en p33 unit:181 -->

Actuellement, l'architecture d'affichage prend principalement en charge X11 et Wayland, les principales combinaisons étant les suivantes : Combinaison d'adaptation par défaut pour les systèmes X11 :

<!-- source:en p33 unit:182 -->

```text
xfce4/lxde + xserver + lightdm
```

<!-- source:en p33 unit:183 -->

Combinaison d'adaptation par défaut pour les systèmes WAYLAND:

<!-- source:en p34 unit:184 -->

```text
Weston+Wayland or gnome + Wayland + gdm3
```

<!-- source:en p34 unit:185 -->

#### 6.4.1 Plan d'adaptation de l'architecture d'affichage {#641-display-architecture-adaptation-plan}

<!-- source:en p34 unit:186 -->

Le jumelage actuel de X11/Xserver est avec des environnements de bureau légers comme LXDE/XFCE, et le gestionnaire de bureau utilise lightdm. GNOME, en tant qu'environnement de bureau courant, fonctionne principalement en conjonction avec le protocole WAYLAND d'affichage du serveur et est configuré par le gestionnaire de bureau gdm3. Pour tester les programmes de démonstration liés à WAYLAND, on peut passer à l'environnement de bureau Weston, qui est le même que le système de bureau construit par Buildroot ou Yocto dans le SDK.

<!-- source:en p34 unit:187 -->

#### 6.4.2 Solutions d'adaptation pour la gestion des fenêtres {#642-window-management-adaptation-solutions}

<!-- source:en p34 unit:188 -->

Openbox Le projet Openbox est un gestionnaire de fenêtres rapide, léger et hautement extensible qui répond parfaitement aux normes. La série Openbox 3 est un gestionnaire de fenêtres complètement nouveau qui n'hérite aucun code d'un logiciel similaire précédent, bien qu'il ressemble encore à Blackbox (le code de la série Openbox 2 est basé sur Blackbox 0.65). Openbox peut être utilisé comme environnement d'exploitation autonome, et il peut également être utilisé comme gestionnaire de fenêtres pour remplacer le gestionnaire de fenêtres par défaut d'environnements de bureau comme KDE et Gnome. KWin KWin est un gestionnaire de fenêtres dans le système X Window. Il fait partie de l'environnement KDesktop (KDE), bien qu'il puisse être utilisé autonome ou avec d'autres environnements de bureau. Dans KDE 4, KWIN a ajouté le support pour le mode de constitution et OpenGL. Xfwm Xfwm4 est le gestionnaire de fenêtres natif de Xfce4. Il utilise un moteur à thème simple et flexible basé sur des pixels qui utilise des images au format .xpm. Xfwm4 utilise également un fichier texte pour configurer d'autres options. En outre, vous pouvez choisir les couleurs de thème gtk.

<!-- source:en p34 unit:189 -->

#### 6.4.3 Plan d'adaptation de l'environnement des bureaux {#643-desktop-environment-adaptation-plan}

<!-- source:en p34 unit:190 -->

GNOME GNOME 3, comme nouvelle version de GNOME, a des changements significatifs par rapport à GNOME 2.x. GNOME 3 est relativement intuitif, et vous pouvez cliquer sur "Activités" dans le coin supérieur gauche ou glisser pour voir les applications, les partitions d'espace de travail, etc. Actuellement, les versions de distribution comme Debian utilisent GNOME 3 comme environnement de bureau par défaut. KDE KDE a un "menu de démarrage" comme Windows avec une interface magnifique. De nombreuses versions de distribution, telles que OpenSUSE, PCLinuxOS et Mandriva, utilisent KDE comme environnement de bureau par défaut.

<!-- source:en p35 unit:191 -->

XFCE Il consomme moins de ressources que GNOME et KDE. Convient pour les bureaux légers. Similaire à l'environnement de l'interface Windows. LXDE LXDE est également l'un des quatre environnements de bureau principaux, un bureau léger qui consomme moins de ressources.

<!-- source:en p35 unit:192 -->

#### 6.4.4 Solution d'adaptation au chrome {#644-chromium-adaptation-solution}

<!-- source:en p35 unit:193 -->

Le navigateur Chrome prend en charge une variété de formats vidéo, y compris H264, VP8, VP9, AV1, etc. A partir de la version 105, il a ajouté le support pour le format vidéo H265. Actuellement, dans le système Debian, le décodage du matériel vidéo Chrome a été intégré, grâce à une version personnalisée du plugin Chrome, V4L2 et un décodage du matériel efficace MPP. Les principales modifications du chrome personnalisé sont les suivantes: Modifier Chrome pour activer le support v4l2 vda, ainsi que les correctifs associés Ajouter v4l2 mpp plugin Les inconvénients sont: a. Le décodage ne prend en charge que vp8, h264, h265, vp9, av1 b. Le codage ne prend en charge que vp8 et h264 c. Nécessite une modification de la compilation de Chrome (processus de compilation complet par le biais du Yocto) Nous fournissons actuellement des patchs Chrome Wayland, qui prennent en charge des systèmes tels que Yocto et Buildronot. Le processus général consiste à activer V4L2 VDA/VEA dans Chrome, en créant un nœud virtuel v4l2 au démarrage, et les opérations de Chrome sur le périphérique virtuel intercepté par v4l-utils vers le plugin v4l- rkmpp, en le convertissant en un appel vers l'interface mpp.

<!-- source:en p35 unit:194 -->

##### 6.4.4.1 Version {#6441-version}

<!-- source:en p35 unit:195 -->

```text
root@linaro-alip:~# chromium --version
Chromium 126.0.6478.126 stable
```

<!-- source:en p35 unit:196 -->

##### 6.4.4.2 Comment procéder à l ' essai {#6442-how-to-test}

<!-- source:en p35 unit:197 -->

Utilisez la commande suivante pour effectuer le test:

<!-- source:en p35 unit:198 -->

```text
chromium --no-sandbox file:///usr/local/test.mp4
```

<!-- source:en p35 unit:199 -->

Le script de test spécifique est situé à /rockchip-test/chromium/test_chromium_with_video.sh

<!-- source:en p36 unit:200 -->

```text
root@linaro-alip:~# /rockchip-test/chromium/test_chromium_with_video.sh
mpp[3048]: mpp_info: mpp version: 48962a10 author: Hongjin Li    2024-09-19
fix[avsd]: Fix attach dev error issue
[   73.431901] rk_vcodec: 27b00100.rkvdec:0 session 3129:1 time: 2893 us hw 2681
us
[   73.434160] rk_vcodec: 27b00100.rkvdec:0 session 3129:1 time: 2169 us hw 1935
us
[   73.437078] rk_vcodec: 27b00100.rkvdec:0 session 3129:1 time: 1500 us hw 1400
us
[   73.440013] rk_vcodec: 27b00100.rkvdec:0 session 3129:1 time: 1526 us hw 1497
us
[   73.441579] rk_vcodec: 27b00100.rkvdec:0 session 3129:1 time: 1345 us hw 1314
us
...
```

<!-- source:en p36 unit:201 -->

Linux4.19/5.10/6.1+ peut vérifier si le décodage matériel est invoqué avec la commande suivante :

<!-- source:en p36 unit:202 -->

```text
export mpp_syslog_perror=1
echo 0x100 > /sys/module/rk_vcodec/parameters/mpp_dev_debug
```

<!-- source:en p36 unit:203 -->

Linux4.4 peut vérifier si le décodage matériel est invoqué avec la commande suivante :

<!-- source:en p36 unit:204 -->

```text
export mpp_syslog_perror=1
echo 0x4 > /sys/module/rk_vcodec/parameters/debug
```

<!-- source:en p36 unit:205 -->

##### 6.4.4.3 Comment déboguer {#6443-how-to-debug}

<!-- source:en p36 unit:206 -->

Si vous rencontrez des problèmes, allumez les commutateurs suivants pour obtenir plus de journaux pour débogage.

<!-- source:en p36 unit:207 -->

```text
export mpi_debug=1
export mpp_debug=1
export h264d_debug=1
```

<!-- source:en p36 unit:208 -->

Vous pouvez vérifier le taux d'utilisation du GPU pour déterminer si l'accélération matérielle est utilisée :

<!-- source:en p36 unit:209 -->

```text
cat /sys/devices/platform/*gpu/utilisation
```

<!-- source:en p36 unit:210 -->

Si l'accélération ou le décodage matériel n'est pas utilisé, vous devez analyser les raisons en détail, comme les problèmes liés à GPU, les problèmes d'adaptation libv4l ou d'autres problèmes liés à la permission. Par exemple, créez des nœuds périphériques associés dans /etc/init.d/rockchip.sh

<!-- source:en p37 unit:211 -->

```text
/* Create dummy video node for chromium V4L2 VDA/VEA with rkmpp plugin */
echo dec > /dev/video-dec0
echo enc > /dev/video-enc0
chmod 660 /dev/video-*
chown root.video /dev/video-*

/* The chromium using fixed pathes for libv4l2.so */
ln -rsf /usr/lib/*/libv4l2.so /usr/lib/
[ -e /usr/lib/aarch64-linux-gnu/ ] && ln -Tsf lib /usr/lib64
```

<!-- source:en p37 unit:212 -->

En outre, gérer les permissions des nœuds du noyau associés dans /etc/udev/rules.d/99-rockchip- permissions.rules , comme ci-dessous:

<!-- source:en p37 unit:213 -->

```text
ACTION=="remove", GOTO="permissions_end"

/* VPU devices */
KERNEL=="avsd", MODE="0660", GROUP="video"
KERNEL=="vepu", MODE="0660", GROUP="video"
KERNEL=="h265e", MODE="0660", GROUP="video"
KERNEL=="rkvdec", MODE="0660", GROUP="video"
KERNEL=="rkvenc", MODE="0660", GROUP="video"
KERNEL=="mpp_service", MODE="0660", GROUP="video"
KERNEL=="vpu[_-]service", MODE="0660", GROUP="video"
KERNEL=="hevc[_-]service", MODE="0660", GROUP="video"

/* RGA device */
KERNEL=="rga", MODE="0660", GROUP="video"

/* MALI devices (/dev/mali for mali400) */
KERNEL=="mali*", MODE="0660", GROUP="video"
```

<!-- source:en p37 unit:214 -->

##### 6.4.4.4 Essais de performance {#6444-performance-testing}

<!-- source:en p37 unit:215 -->

Par défaut, l'affichage utilise le mode accélération GPU, et le processus général de décodage du matériel vidéo est que Chrome permet V4L2 VDA/VEA. Au démarrage, un nœud virtuel V4L2 est créé, et les opérations de Chrome sur le périphérique virtuel sont interceptées par v4l-utils vers le plugin v4l-rkmpp, qui est ensuite converti en un appel vers l'interface mpp. Les navigateurs de test de page web communs comprennent les suivants : ARES-6 ARES-6 mesure le temps d'exécution des dernières fonctionnalités JavaScript, et les navigateurs qui démarrent rapidement et fonctionnent en douceur ont un avantage. Basemark Web 3.0 Basemark Web 3.0 est un outil de référence complet pour la performance du navigateur Web qui teste la capacité de votre navigateur à exécuter des applications Web, en mesurant les performances réelles du client pour détecter les goulets d'étranglement du navigateur. JetStream 2

<!-- source:en p38 unit:216 -->

JetStream 2 est une suite de référence JavaScript et WebAssembly axée sur les applications web les plus avancées. Navigateurs qui démarrent rapidement, exécutez le code rapidement et exécutez en douceur marquer plus haut. MotionMark 1.2 MotionMark est un point de repère graphique qui mesure la capacité d'un navigateur à animer des scènes complexes aux taux d'images cibles. Octane Octane est un modèle de référence de performance JavaScript qui a été déprécié. Il peut en effet mesurer les performances du moteur JS, mais il ne reflète pas avec précision l'optimisation du moteur JS pour les applications web modernes. Les optimisations faites pour Octane manquent souvent d'impact sur les pages web du monde réel, et dans certains cas, ces optimisations peuvent ralentir les sites Web du monde réel. Speedomètre 2.1 Le Speedomètre est un point de repère du navigateur qui mesure la réactivité des applications web. Il utilise des applications web de démonstration pour simuler les actions de l'utilisateur, comme ajouter des éléments à faire. Comparé à Octane, le Speedomètre reflète plus précisément l'optimisation du moteur JS pour les applications web modernes.

<!-- source:en p38 unit:217 -->

##### 6.4.4.5 Acquisition de renseignements supplémentaires {#6445-additional-information-acquisition}

<!-- source:en p38 unit:218 -->

Pour plus d'informations sur le chrome, vous pouvez entrer chrome://about dans l'URL.

<!-- source:en p38 unit:219 -->

```text
List of Chrome URLs
chrome://about
...
chrome://flags
chrome://gcm-internals
chrome://gpu
chrome://help
chrome://histograms
chrome://history
chrome://indexeddb-internals
chrome://inspect
chrome://interstitials
chrome://invalidations
chrome://settings
chrome://version
chrome://webrtc-internals
chrome://webrtc-logs
List of chrome://internals pages
chrome://internals/web-app

For Debug
The following pages are for debugging purposes only. Because they crash or hang
the renderer, they're not linked directly; you can type them into the address bar
if you need them.

chrome://badcastcrash/
chrome://memory-exhaust/
```

<!-- source:en p39 unit:220 -->

```text
chrome://memory-pressure-critical/
chrome://memory-pressure-moderate/
...
chrome://quit/
chrome://restart/
```

<!-- source:en p39 unit:221 -->

#### 6.4.5 Système d'adaptation du givre Debian {#645-debian-panfrost-adaptation-scheme}

<!-- source:en p39 unit:222 -->

Se référer à l'adaptation officielle de Debian Panfrost

<!-- source:en p39 unit:223 -->

### 6.5 Solution d'adaptation audio-vidéo Debian {#65-debian-audio-video-adaptation-solution}

<!-- source:en p39 unit:224 -->

Introduction au processus général d'encodage et de décodage vidéo sur la plateforme Rockchip

<!-- source:en p39 unit:225 -->

```text
vpu_service  -->  mpp --> GStreamer/rockit --> app
vpu_service: Driver
mpp: The video encoding and decoding middleware on the Rockchip platform, refer
to the mpp documentation for details
GStreamer/rockit: Interface with app and other components
```

<!-- source:en p39 unit:226 -->

Actuellement, sur le système Debian, GStreamer est principalement utilisé pour l'interface avec les composants app et encodage/décodage. Les fonctions de codage et de décodage peuvent également être testées directement par l'intermédiaire des interfaces de test fournies par mpp (comme mpi_dec_test\mpi_enc_test...) référence de code source mpp &lt;SDK&gt;/external/mpp/ Référence de démonstration de test: &lt;SDK&gt;/external/mpp/test Voir la documentation spécifique du SDK Rockchip_Developer_Guide_MPP_CN.pdf

<!-- source:en p39 unit:227 -->

#### 6.5.1 Adaptation du chemin de l'audio Pulseaudio {#651-audio-pulseaudio-path-adaptation}

<!-- source:en p39 unit:228 -->

Par défaut, l'audio utilise pulsaudio, et il est généralement suffisant pour configurer /etc/pulse/default.pa . Actuellement, le SDK prend en charge l'adaptation des codecs ES8388 et RK809.

<!-- source:en p39 unit:229 -->

```text
+set-default-source alsa_input.platform-es8388-
sound.HiFi__hw_rockchipes8388__source
+set-default-sink alsa_output.platform-es8388-sound.HiFi__hw_rockchipes8388__sink
+set-default-source alsa_input.platform-rk809-
sound.HiFi__hw_rockchiprk809__source
+set-default-sink alsa_output.platform-rk809-sound.HiFi__hw_rockchiprk809__sink
```

<!-- source:en p39 unit:230 -->

Si vous devez ajouter une prise en charge pour plus de codecs, obtenez les informations pertinentes par les commandes suivantes:

<!-- source:en p39 unit:231 -->

```text
pactl list sinks short
pactl list sources short
```

<!-- source:en p40 unit:232 -->

Pour plus d'informations, reportez-vous aux documents officiels de Debian PulseAudio et &lt;SDK&gt;/docs/Common/AUDIO/Rockchip_Developer_Guide_PulseAudio_EN.pdf .

<!-- source:en p40 unit:233 -->

#### 6.5.2 Adaptation des PPM et des VPU {#652-mpp-and-vpu-adaptation}

<!-- source:en p40 unit:234 -->

Par défaut, MPP est précompilé en deb et intégré dans

<!-- source:en p40 unit:235 -->

```text
/usr/lib/aarch64-linux-gnu/librockchip_mpp.so
/usr/lib/aarch64-linux-gnu/librockchip_mpp.so.0
/usr/lib/aarch64-linux-gnu/librockchip_mpp.so.1
```

<!-- source:en p40 unit:236 -->

Assurez-vous également que le noyau possède des nœuds /dev/mpp_service associés. Pour une référence spécifique, voir &lt;SDK&gt;/docs/Linux/Multimedia/Rockchip_Developer_Guide_MPP_EN.pdf

<!-- source:en p40 unit:237 -->

#### 6.5.3 Adaptation des GStreamer {#653-gstreamer-adaptation}

<!-- source:en p40 unit:238 -->

Pour une référence spécifique, voir &lt;SDK&gt;/docs/Linux/Multimedia/Rockchip_User_Guide_Linux_Gstreamer_EN.pdf

<!-- source:en p40 unit:239 -->

#### 6.5.4 Adaptation des roches {#654-rockit-adaptation}

<!-- source:en p40 unit:240 -->

Voir &lt;SDK&gt;/docs/Linux/Multimedia/Rockchip_User_Guide_Linux_Rockit_EN.pdf

<!-- source:en p40 unit:241 -->

### 6.6 Solution d'adaptation du réseau Debian {#66-debian-network-adaptation-solution}

<!-- source:en p40 unit:242 -->

#### 6.6.1 Adaptation du RKWIFIBT {#661-rkwifibt-adaptation}

<!-- source:en p40 unit:243 -->

Voir &lt;SDK&gt;/docs/Linux/Wifibt/Rockchip_Developer_Guide_Linux_WIFI_BT_EN.pdf

<!-- source:en p40 unit:244 -->

### 6.7 Solution d'adaptation de la webcam Debian {#67-debian-webcam-adaptation-solution}

<!-- source:en p40 unit:245 -->

L'application webcam du système par défaut est cheese, qui appelle GStreamer->mpp->vpu pour réaliser l'encodage et le décodage sur la plateforme Rockchip. Si le fromage n'est pas nécessaire, GStreamer est également intégré pour appeler directement la caméra USB et s'adapter aux effets 3A de Rockchip pour la caméra MIPI/CSI. Par exemple, le script de test est le suivant :

<!-- source:en p40 unit:246 -->

```text
/rockchip-test$ tree -L 1 camera/
camera/
├── camera_rkaiq_test.sh
├── camera_rkisp_test.sh
├── camera_stresstest.sh
├── camera_test.sh
└── camera_usb_test.sh
```

<!-- source:en p41 unit:247 -->

#### 6.7.1 Adaptation des fromages {#671-cheese-adaptation}

<!-- source:en p41 unit:248 -->

Cheese est une application de caméra utilisée dans le système Debian, offrant des fonctionnalités intéressantes telles que l'application d'effets en temps réel, la prise de photos et l'enregistrement de vidéos. Cheese supporte presque tous les types courants de caméras, y compris les caméras intégrées et USB. Voici quelques caractéristiques de Cheese: Effets en temps réel: Cheese vous permet d'appliquer des effets en temps réel lors de la prise de photos ou de vidéos. Ces effets comprennent le noir et le blanc, la bande dessinée, le fisheye, la peinture à l'huile, etc. Prise de photos et enregistrement de vidéos : Cheese vous permet d'utiliser l'appareil photo pour prendre des photos et enregistrer des vidéos, et prend en charge différentes résolutions et formats vidéo. Enregistrement automatique : Cheese peut enregistrer automatiquement les photos que vous prenez et les vidéos que vous enregistrez. Vous pouvez également sélectionner manuellement l'emplacement de sauvegarde et le nom du fichier. Aperçu vidéo : Cheese fournit un aperçu vidéo en temps réel, ce qui vous permet de prévisualiser l'effet avant la prise de vue. Compatibilité: Cheese prend en charge presque tous les types communs de caméras, y compris les caméras intégrées et USB. Pour adapter l'application fromage, aborder les questions connexes suivantes.

<!-- source:en p41 unit:249 -->

##### 6.7.1.1 Fromage impossible à obtenir un nœud d'appareil valide {#6711-cheese-unable-to-acquire-valid-device-node}

<!-- source:en p41 unit:250 -->

Cheese recherche par défaut des appareils valides avec des noms liés à la vidéo*, et les informations réelles sur le nom de l'appareil pour Rockchip ISP sont les suivantes (y compris rkisp_mainpath, rkisp_selfpath, etc.).

<!-- source:en p41 unit:251 -->

```text
root@rk3568:~# grep '' /sys/class/video4linux/video*/name
/sys/class/video4linux/video0/name:rkisp_mainpath
/sys/class/video4linux/video1/name:rkisp_selfpath
/sys/class/video4linux/video2/name:rkisp_rawwr0
/sys/class/video4linux/video3/name:rkisp_rawwr2
/sys/class/video4linux/video4/name:rkisp_rawwr3
/sys/class/video4linux/video5/name:rkisp_rawrd0_m
/sys/class/video4linux/video6/name:rkisp_rawrd2_s
/sys/class/video4linux/video7/name:rkisp-statistics
/sys/class/video4linux/video8/name:rkisp-input-param
```

<!-- source:en p41 unit:252 -->

Actuellement résolu par filtrage via le plugin GStreamer v4l2. Définir les variables d'environnement pertinentes dans /etc/profile.d/gst.sh :

<!-- source:en p41 unit:253 -->

```text
# Default device for v4l2src
export GST_V4L2SRC_DEFAULT_DEVICE=/dev/video-camera0

# Available RK devices for v4l2src
export GST_V4L2SRC_RK_DEVICES=_mainpath_selfpath:_bypass:_scale
```

<!-- source:en p42 unit:254 -->

##### 6.7.1.2 Problème de perte de cadre avec caméra haute résolution dans le fromage {#6712-frame-loss-issue-with-high-resolution-camera-in-cheese}

<!-- source:en p42 unit:255 -->

Quand Cheese ouvre l'imx415, le capteur mipi subit une perte de cadre, montrant les phénomènes suivants :

<!-- source:en p42 unit:256 -->

```text
root@linaro-alip:/# cheese -d rkisp_mainpath

[  488.510646] rkisp0-vir0: MIPI drop frame
[  488.544222] rkisp0-vir0: MIPI drop frame
[  488.577718] rkisp0-vir0: MIPI drop frame
[  488.611408] rkisp0-vir0: MIPI drop frame
[  488.644975] rkisp0-vir0: MIPI drop frame
[  488.678581] rkisp0-vir0: MIPI drop frame

Output     rkisp_mainpath Format:UYVY Size:4672x3504
```

<!-- source:en p42 unit:257 -->

La taille obtenue à partir de l'appareil est de 4672x3504, ce qui dépasse la gamme supportée par notre matériel. Actuellement, la sortie maximale du mp d'ISP est limitée à 3840x2160 par le plugin Gstreamer v4l2. Définir les variables d'environnement pertinentes dans /etc/profile.d/gst.sh :

<!-- source:en p42 unit:258 -->

```text
# Max resolution for v4l2src
export GST_V4L2SRC_MAX_RESOLUTION=3840x2160
```

<!-- source:en p42 unit:259 -->

##### 6.7.1.3 Exceptions concernant le format dans l'acquisition de fromage {#6713-format-exceptions-in-cheese-acquisition}

<!-- source:en p42 unit:260 -->

Certains formats ne sont pas pris en charge dans le pilote ISP, par exemple, bien que le pilote ISP du noyau indique le support de certains formats, il peut encore y avoir certains formats qui ne sont pas supportés. Par exemple:

<!-- source:en p42 unit:261 -->

```text
root@linaro-alip:~# v4l2-ctl --list-formats-ext -d /dev/video8
ioctl: VIDIOC_ENUM_FMT
        Type: Video Capture Multiplanar

        [0]: 'UYVY' (UYVY 4:2:2)
                Size: Stepwise 32x16 - 4672x3504 with step 8/8
        [1]: '422P' (Planar YUV 4:2:2)
                Size: Stepwise 32x16 - 4672x3504 with step 8/8
        [2]: 'NV16' (Y/CbCr 4:2:2)
                Size: Stepwise 32x16 - 4672x3504 with step 8/8
...
```

<!-- source:en p42 unit:262 -->

Actuellement, des formats tels que NV12 et NV16 sont testés et jugés normaux, mais le format I420 affiche anormalement le contenu, et il peut y avoir de nombreux formats non pris en charge. Les premières applications Windows priorisent souvent les formats RGB, et si le pilote ISP signale le support pour les formats RGB mais n'en fait pas, il causera de nombreuses applications à un dysfonctionnement.

<!-- source:en p43 unit:263 -->

Solution : Actuellement, les formats préférés sont sélectionnés à travers les variables d'environnement Gstreamer v412. Définir les variables d'environnement pertinentes dans /etc/profile.d/gst.sh :

<!-- source:en p43 unit:264 -->

```text
# Preferred formats for videoconvert
export GST_VIDEO_CONVERT_PREFERRED_FORMAT=NV12:NV16:I420:YUY2
```

<!-- source:en p43 unit:265 -->

##### 6.7.1.4 Gel d'enregistrement des fromages {#6714-cheese-recording-freeze-issue}

<!-- source:en p43 unit:266 -->

Chez Cheese, le logiciel à code dur vp8enc est utilisé, mais il peut causer un dysfonctionnement et un gel de pulsaudio natif. Solution: Actuellement, le support du logiciel vp8enc est ajouté par GStreamer et pulsaudio est mis à jour. Définir les variables d'environnement pertinentes dans /etc/profile.d/gst.sh :

<!-- source:en p43 unit:267 -->

```text
export GST_MPP_VP8ENC_FAKE_VP8ENC=1
```

<!-- source:en p43 unit:268 -->

##### 6.7.1.5 Utilisation de mpp pour le codage vidéo fromage {#6715-using-mpp-for-cheese-video-recording-encoding}

<!-- source:en p43 unit:269 -->

Cheese par défaut pour utiliser le logiciel vvp8enc encoder, qui a de mauvaises performances. La modification par défaut est la suivante : Forcez l'utilisation du matériel mppvp8enc encodant dans Rockchip mpp.

<!-- source:en p43 unit:270 -->

```text
--- a/libcheese/cheese-camera.c
+++ b/libcheese/cheese-camera.c
@@ -442,7 +442,7 @@ cheese_camera_set_video_recording (CheeseCamera *camera,
GError **error)
   gboolean res;
   /* Check if we can use global preset for vp8enc. */
-  video_enc = gst_element_factory_make ("vp8enc", "vp8enc");
+  video_enc = gst_element_factory_make ("mppvp8enc", "vp8enc");
   video_preset = (gchar *) &CHEESE_VIDEO_ENC_PRESET;
   res = gst_preset_load_preset (GST_PRESET (video_enc), video_preset);
```

<!-- source:en p43 unit:271 -->

Vous pouvez confirmer de cette façon:

<!-- source:en p43 unit:272 -->

```text
root@linaro-alip:/# gst-inspect-1.0 |grep vp8
vpx:  vp8dec: On2 VP8 Decoder
vpx:  vp8enc: On2 VP8 Encoder
rtp:  rtpvp8depay: RTP VP8 depayloader
rtp:  rtpvp8pay: RTP VP8 payloader
rockchipmpp:  mppvp8enc: Rockchip Mpp VP8 Encoder
```

<!-- source:en p43 unit:273 -->

Ci-dessous est le statut de support d'encodage pour puces Rockchip. Tableau des caractéristiques de la capacité de codage

<!-- source:en p44 unit:274 -->

| Nom de la puce | H264 | H265 | VP8 |
| --- | --- | --- | --- |
| RK3588 | 7680x4320@30f | 7680x4320@30f | 1920x1088@30f |
| RK3566/RK3568 | 1920x1088@60f | 1920x1088@60f | N/A |
| RK3562 | 1920x1088@60f | N/A | N/A |
| RK3399 | 1920x1088@30f | N/A | 1920x1088@30f |
| RK3328 | 1920x1088@30f | 1920x1088@30f | 1920x1088@30f |
| RK3288 | 1920x1088@30f | N/A | 1920x1088@30f |
| RK3326 | 1920x1088@30f | N/A | 1920x1088@30f |
| PX30 | 1920x1088@30f | N/A | 1920x1088@30f |
| RK312X | 1920x1088@30f | N/A | 1920x1088@30f |

<!-- source:en p44 unit:275 -->

##### 6.7.1.6 Comment changer le chemin de stockage des images et des vidéos de fromage {#6716-how-to-change-the-storage-path-for-cheese-images-and-videos}

<!-- source:en p44 unit:276 -->

Le chemin de stockage par défaut pour les images ou les vidéos est dans le répertoire ~/.gnome2/cheese . Si vous devez changer le chemin, suivez les étapes suivantes pour le modifier :

<!-- source:en p44 unit:277 -->

```text
cat << EOF >~/.config/user-dirs.dirs
> #!/bin/bash
> XDG_DESKTOP_DIR="$HOME/Desktop"
> XDG_DOWNLOAD_DIR="$HOME/Downloads"
> XDG_TEMPLATES_DIR="$HOME/Templates"
> XDG_PUBLICSHARE_DIR="$HOME/Public"
> XDG_DOCUMENTS_DIR="$HOME/Documents"
> XDG_MUSIC_DIR="$HOME/Music"
> XDG_PICTURES_DIR="$HOME/Pictures"
> XDG_VIDEOS_DIR="$HOME/Videos"
> EOF
```

<!-- source:en p44 unit:278 -->

Où XDG_VIDEOS_DIR est le chemin vidéo, et XDG_PICTURES_DIR est le chemin image.

<!-- source:en p44 unit:279 -->

#### 6.7.2 Adaptation du RKISP {#672-rkisp-adaptation}

<!-- source:en p44 unit:280 -->

Prend en charge ISP1.X principalement applicable aux puces telles que RK3399/RK3288/PX30/RK3326

<!-- source:en p44 unit:281 -->

```text
rkisp/
└── camera_engine_rkisp-v2.2.0_arm64.deb
```

<!-- source:en p45 unit:282 -->

#### 6.7.3 Adaptation du RKAIQ {#673-rkaiq-adaptation}

<!-- source:en p45 unit:283 -->

Prend en charge différentes versions de ISP21/30/32-Lite, principalement applicable à RK3566/RK3568/RK3588/RK3562 et autres puces

<!-- source:en p45 unit:284 -->

```text
rkaiq/
├── camera_engine_rkaiq_rk3562_arm64.deb
├── camera_engine_rkaiq_rk3568_arm64.deb
└── camera_engine_rkaiq_rk3588_arm64.deb
```

<!-- source:en p45 unit:285 -->

##### 6.7.3.1 Déboguement RKAIQ {#6731-rkaiq-debugging}

<!-- source:en p45 unit:286 -->

Confirmer la version rkaiq et les journaux associés

<!-- source:en p45 unit:287 -->

```text
root@linaro-alip:/# cat /var/log/syslog |grep rkaiq
...
Jun 18 17:37:50 linaro-alip rkaiq: ************************** VERSION INFOS
**************************
Jun 18 17:37:50 linaro-alip rkaiq: version release date: 2023-10-07
Jun 18 17:37:50 linaro-alip rkaiq:          AIQ:       AIQ v5.0x4.0
Jun 18 17:37:50 linaro-alip rkaiq:    IQ PARSER:       Calib
v1.4.8,magicCode:1170944
Jun 18 17:37:50 linaro-alip rkaiq: ************************ VERSION INFOS END
************************
```

<!-- source:en p45 unit:288 -->

Vérifiez si le service rkaiq fonctionne root@linaro-alip:/# ps aux &#124;grep rkaiq root 2339 0.0 0,4 163020 8076 ? Sl 17:37 0:00 /usr/bin/rkaiq_3A_server racine 2340 0,0 0,0 8508 1240 ? S 17:37 0:00 logger -t rkaiq root 2699 0.0 0.0 6264 604 ttyFIQ0 S+ 17:42 0:00 grep rkaiq Kernel Déboguage du FSI Écho 3 > /sys/module/video_rkisp/paramètres/debug echo 3 > /sys/module/video_rkcif/paramètres/debug rkaiq Déboguage Log Module EA Log : echo 0x1ff4 > /tmp/.rkaiq_log AWB Module Log: echo 0x2ff4 > /tmp/.rkaiq_log AF Module Log: echo 0x4ff4 > /tmp/.rkaiq_log HDR Module Log: echo 0x20ff3 > /tmp/.rkaiq_log NR Module Log: echo 0x40ff4 > /tmp/.rkaiq_log

```text
root@linaro-alip:/# ps aux |grep rkaiq
root 2339 0.0 0.4 163020 8076 ? Sl 17:37 0:00 /usr/bin/rkaiq_3A_server
root 2340 0.0 0.0 8508 1240 ? S 17:37 0:00 logger -t rkaiq
root 2699 0.0 0.0 6264 604 ttyFIQ0 S+ 17:42 0:00 grep rkaiq
echo 3 > /sys/module/video_rkisp/parameters/debug
echo 3 > /sys/module/video_rkcif/parameters/debug
# AE
echo 0x1ff4 > /tmp/.rkaiq_log
# AWB
echo 0x2ff4 > /tmp/.rkaiq_log
# AF
echo 0x4ff4 > /tmp/.rkaiq_log
# HDR
echo 0x20ff3 > /tmp/.rkaiq_log
# NR
echo 0x40ff4 > /tmp/.rkaiq_log
```

<!-- source:en p46 unit:289 -->

Déhaze Log: echo 0x2000ff3 > /tmp/.rkaiq_log Sharp Log: echo 0x80000ff4 > /tmp/.rkaiq_log CAMHW Log: echo 0x4000000ff4 > /tmp/.rkaiq_log Check Device Node Information

```text
# Dehaze
echo 0x2000ff3 > /tmp/.rkaiq_log
# Sharp
echo 0x80000ff4 > /tmp/.rkaiq_log
# CAMHW
echo 0x4000000ff4 > /tmp/.rkaiq_log
```

<!-- source:en p46 unit:290 -->

```text
root@linaro-alip:/# grep '' /sys/class/video4linux/video*/name
/sys/class/video4linux/video0/name:stream_cif_mipi_id0
/sys/class/video4linux/video1/name:stream_cif_mipi_id1
/sys/class/video4linux/video2/name:stream_cif_mipi_id2
/sys/class/video4linux/video3/name:stream_cif_mipi_id3
/sys/class/video4linux/video4/name:rkcif_scale_ch0
/sys/class/video4linux/video5/name:rkcif_scale_ch1
/sys/class/video4linux/video6/name:rkcif_scale_ch2
/sys/class/video4linux/video7/name:rkcif_scale_ch3
/sys/class/video4linux/video8/name:rkcif_tools_id0
/sys/class/video4linux/video9/name:rkcif_tools_id1
/sys/class/video4linux/video10/name:rkcif_tools_id2
...
```

<!-- source:en p46 unit:291 -->

### 6.8 Solution d'adaptation de gestion de l'énergie Debian {#68-debian-power-management-adaptation-solution}

<!-- source:en p46 unit:292 -->

#### 6.8.1 Adaptation à la gestion de l'énergie {#681-power-management-adaptation}

<!-- source:en p46 unit:293 -->

La gestion de l'alimentation sur Debian est assez complexe, avec différents systèmes ayant plusieurs chemins de secours, tels que : le bouton de veille power-key.sh que nous avons ajouté (pm-utils ou écriture directe des nœuds), pm-utils commande standby (écriture des noeuds après exécution des scripts de crochet). La veille automatique dans la gestion de l'alimentation des systèmes de bureau tels que xfce4, mat, gnome, etc., est généralement priorisée avec systemd, suivie par consolekit ou pm-utils systemd (en écriture directe des nœuds). Ici, nous priorisons uniformément en laissant par défaut systemd utiliser pm-utils pour implémenter le processus de veille et de réveil. Le superposition/etc/Powermanager de Debian a intégré les fichiers de configuration par défaut.

<!-- source:en p46 unit:294 -->

```text
├── 01npu
├── 02npu
├── 03wifibt
├── 04wifibt
├── power-key.conf
├── power-key.sh
├── triggerhappy
└── triggerhappy.service
```

<!-- source:en p46 unit:295 -->

Vous pouvez vérifier que etc/init.d/rockchip.sh a un traitement spécial pour la gestion de l'énergie. Surtout pour les pièces NPU et RKWIFIBT, et aussi ajouter le traitement de bouton d'alimentation.

<!-- source:en p46 unit:296 -->

```text
# support power management
```

<!-- source:en p47 unit:297 -->

```text
if [ -e "/usr/sbin/pm-suspend" -a -e /etc/Powermanager ] ;
then
    mv /etc/Powermanager/power-key.sh /usr/bin/
    mv /etc/Powermanager/power-key.conf /etc/triggerhappy/triggers.d/
    if [[ "$CHIPNAME" == "rk3399pro" ]];
    then
        mv /etc/Powermanager/01npu /usr/lib/pm-utils/sleep.d/
        mv /etc/Powermanager/02npu /lib/systemd/system-sleep/
    fi
    mv /etc/Powermanager/03wifibt /usr/lib/pm-utils/sleep.d/
    mv /etc/Powermanager/04wifibt /lib/systemd/system-sleep/
    mv /etc/Powermanager/triggerhappy /etc/init.d/triggerhappy

    rm /etc/Powermanager -rf
    service triggerhappy restart
fi
```

<!-- source:en p47 unit:298 -->

S'il y a d'autres modules spéciaux qui nécessitent un traitement de réveil, ils peuvent être placés dans les deux répertoires de configuration suivants.

<!-- source:en p47 unit:299 -->

```text
/usr/lib/pm-utils/sleep.d/ and  /lib/systemd/system-sleep/
```

<!-- source:en p47 unit:300 -->

Pour les essais de veille et de réveil, voir /rockchip-test/suspend_resume/suspend_resume.sh . Pour une manipulation spécifique du sommeil et de la veille liée à d'autres puces, vous pouvez consulter le document de développement &lt;SDK&gt;/docs/en/Common/TRUST/Rockchip_RK3588_Developer_Guide_System_Suspend_EN.pdf .

<!-- source:en p47 unit:301 -->

#### 6.8.2 Configuration de la gestion de l'énergie {#682-power-management-configuration}

<!-- source:en p47 unit:302 -->

Cette section traite principalement de la configuration de gestion de l'énergie de xxce4, qui implique principalement des configurations DPMS et des configurations liées au veille du sommeil. La configuration spécifique est décrite comme suit:

<!-- source:en p47 unit:303 -->

```text
#/etc/xdg/xfce4/xfconf/xfce-perchannel-xml/xfce4-power-manager.xml

<channel name="xfce4-power-manager" version="1.0">
  <property name="xfce4-power-manager" type="empty">
    <!-- Let other power manager(e.g. trigger-happy) handle power key -->
    <property name="power-button-action" type="uint" value="0"/>

    <!-- Disable DPMS(auto screen-off) by default -->
    <property name="dpms-enabled" type="bool" value="false"/>
    <property name="blank-on-ac" type="int" value="0"/>

    <!-- Disable Screen lock by default -->
    <property name="lock-screen-suspend-hibernate" type="bool" value="false"/>
  </property>
</channel>
```

<!-- source:en p48 unit:304 -->

### 6.9 Plan d'adaptation de Debian AI {#69-debian-ai-adaptation-plan}

<!-- source:en p48 unit:305 -->

Plate-forme Rockchip Adaptation NPU, RKNPU principalement utilisé pour la conversion de modèles, inférence de modèles, fonctions d'évaluation de performances de modèles, etc.

<!-- source:en p48 unit:306 -->

#### 6.9.1 Adaptation du RKNPU {#691-rknpu-adaptation}

<!-- source:en p48 unit:307 -->

Principalement utilisé pour les puces telles que RK3568/RK3566/RK3588

<!-- source:en p48 unit:308 -->

```text
rknpu2/
└── rknpu2.tar
```

<!-- source:en p48 unit:309 -->

#### 6.9.2 Essais RKNN {#692-rknn-testing}

<!-- source:en p48 unit:310 -->

Comprend principalement les essais de calibrage/de contrainte/démo-réduction de fréquence NPU

<!-- source:en p48 unit:311 -->

```text
/rockchip-test/npu2/
├── npu_freq_scaling.sh
├── npu_stress_test.sh
├── npu_test.sh
├── rknn_demo.sh
└── rknn_stress_test
```

<!-- source:en p48 unit:312 -->

### 6.10 Solution de mise à niveau du firmware Debian {#610-debian-firmware-upgrade-solution}

<!-- source:en p48 unit:313 -->

Les méthodes de mise à niveau du firmware Debian sont principalement les suivantes : Mise à jour USB carte SD ou clé USB Mise à jour de démarrage Mise à jour Burner Mise à jour OTA Parmi eux, les mises à jour OTA sont divisées en mises à jour de récupération (y compris Loader, Paramètre, autres partitions, partitions définies par le client), mises à jour de partition A/B et mises à niveau différentielles. Pour plus de détails, voir &lt;SDK&gt;/docs/en/Linux/Recovery/Rockchip_Developer_Guide_Linux_Upgrade_EN.pdf

<!-- source:en p49 unit:314 -->

### 6.11 Solution de démarrage sécurisé Debian {#611-debian-secure-boot-solution}

<!-- source:en p49 unit:315 -->

#### 6.11.1 Démarrage sécurisé {#6111-secure-boot}

<!-- source:en p49 unit:316 -->

Secure Boot est principalement divisé en méthodes AVB et FIT, avec le support suivant pour chaque puce:

<!-- source:en p49 unit:317 -->

| Nom de la puce | Méthode de vérification du noyau | Version du noyau | Milieu de stockage |
| --- | --- | --- | --- |
| RK3399/RK3288 | AVB | 4.4 | eFuse |
| RK3308/RK3328/RK3326/PX30/RK3358 | AVB | 4.4 | OTP |
| RK3588/RK3562/RK3566/RK3568 | FIT | 5.10 | OTP |

<!-- source:en p49 unit:318 -->

Pour plus de détails, voir &lt;SDK&gt;/docs/en/Linux/Security/Rockchip_Developer_Guide_Linux_Secure_Boot_EN.pdf

<!-- source:en p49 unit:319 -->

### 6.12 Solution d'adaptation Debian Touch {#612-debian-touch-adaptation-solution}

<!-- source:en p49 unit:320 -->

La configuration du serveur X doit être configurée, les paramètres liés au maxix ou le test avec la ligne de commande pour voir

<!-- source:en p49 unit:321 -->

### 6.13 Solution d'adaptation de périphérique USB Debian {#613-debian-usb-device-adaptation-solution}

<!-- source:en p49 unit:322 -->

Actuellement, l'appui aux services liés à l'usbdevice a été ajouté à des fonctions de soutien telles que l'usb adb/acm/hid/mtp/ntb/rndis/uac1/uac2/ums/uvc. Le service système est situé à /lib/systemd/system/usbdevice.service , avec l'exécutable principal étant /usr/bin/usbdevice . Les fonctions liées à l'USB peuvent être configurées via /etc/profile.d/usbdevice.sh , par exemple:

<!-- source:en p49 unit:323 -->

```text
#!/bin/sh

# The env variables below can be overridden

# option: adb acm hid mtp ntb rndis uac1 uac2 ums uvc
export USB_FUNCS="adb"

export UMS_FILE=/userdata/ums_shared.img
export UMS_SIZE=256M
export UMS_FSTYPE=vfat
export UMS_MOUNT=0
export UMS_MOUNTPOINT=/mnt/ums
export UMS_RO=0
```

<!-- source:en p50 unit:324 -->

Les journaux de débogage sont situés à /tmp/usbdevice.log , et les fonctions USB prises en charge peuvent être vérifiées dans le fichier de configuration /tmp/.usbdevice .

<!-- source:en p50 unit:325 -->

### 6.14 Solution d'adaptation des capteurs Debian {#614-debian-sensor-adaptation-solution}

<!-- source:en p50 unit:326 -->

gsensor/ensor.. Installez le paquet lm-sensors

<!-- source:en p50 unit:327 -->

```text
sudo apt-get install lm-sensors
```

<!-- source:en p50 unit:328 -->

Détecter les capteurs sur le système

<!-- source:en p50 unit:329 -->

```text
sudo sensors-detect
```

<!-- source:en p50 unit:330 -->

Cela permettra de scanner votre système pour détecter les capteurs et vous inciter à activer le support pour chaque type de capteur. Suivez les instructions pour activer le support des capteurs que vous souhaitez utiliser. Essaie l'installation

<!-- source:en p50 unit:331 -->

```text
sensors
```

<!-- source:en p50 unit:332 -->

### 6.15 Informations sur le système Debian {#615-debian-system-information}

<!-- source:en p50 unit:333 -->

#### 6.15.1 Numéro de version Debian spécifique {#6151-specific-debian-version-number}

<!-- source:en p50 unit:334 -->

```text
root@linaro-alip:~# cat /etc/debian_version
11.8
```

<!-- source:en p50 unit:335 -->

#### 6.15.2 Informations sur les versions Debian {#6152-debian-version-information}

<!-- source:en p50 unit:336 -->

```text
root@linaro-alip:~# cat /etc/os-release
PRETTY_NAME="Debian GNU/Linux 11 (bullseye)"
NAME="Debian GNU/Linux"
VERSION_ID="11"
VERSION="11 (bullseye)"
VERSION_CODENAME=bullseye
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
BUILD_INFO="root@pc April 27, 2022 Wednesday 11:49:33 CST"
```

<!-- source:en p51 unit:337 -->

#### 6.15.3 Informations matérielles du système Debian {#6153-hardware-information-of-debian-system}

<!-- source:en p51 unit:338 -->

```text
root@linaro-alip:~# hardinfo  -r
Computer
 Summary
 Operating System
 Kernel Modules
 Boots
 Languages
 Filesystems
 Display
 Environment Variables
 Development
 Users
 Groups
...
```

<!-- source:en p51 unit:339 -->

#### 6.15.4 Informations sur le registre du système Debian {#6154-debian-system-log-information}

<!-- source:en p51 unit:340 -->

```text
/info/
├── clk_summary -> /sys/kernel/debug/clk/clk_summary
├── cmdline -> /proc/cmdline
├── cpuinfo -> /proc/cpuinfo
├── device-tree -> /proc/device-tree
├── diskstats -> /proc/diskstats
├── dma_buf -> /sys/kernel/debug/dma_buf
├── dri -> /sys/kernel/debug/dri
├── fstab -> /etc/fstab
├── gpio -> /sys/kernel/debug/gpio
├── interrupts -> /proc/interrupts
├── iomem -> /proc/iomem
├── kallsyms -> /proc/kallsyms
├── log -> /var/log
├── meminfo -> /proc/meminfo
├── mountall.log -> /tmp/mountall.log
├── os-release -> /etc/os-release
├── partitions -> /proc/partitions
├── pinctrl -> /sys/kernel/debug/pinctrl/
├── rkcif-mipi-lvds -> /proc/rkcif-mipi-lvds
├── rk_dmabuf -> /proc/rk_dmabuf
├── rkisp0-vir0 -> /proc/rkisp0-vir0
├── slabinfo -> /proc/slabinfo
├── softirqs -> /proc/softirqs
├── version -> /proc/version
└── wakeup_sources -> /sys/kernel/debug/wakeup_sources

...
```

<!-- source:en p52 unit:341 -->

### 6.16 Découpe Debian {#616-debian-trimming}

<!-- source:en p52 unit:342 -->

La distribution Debian nécessite de plus en plus d'espace disque avec l'ajout de nouvelles fonctionnalités dans chaque version. Ici, nous nous concentrons sur la finition de composants pour la version de bureau sur la plateforme de bras Rockchip. Pour tailler le firmware, vous pouvez couper:

<!-- source:en p52 unit:343 -->

```text
debian/ubuntu-build-service/bullseye-desktop-arm64/customization/package-
lists/linaro.list.chroot
```

<!-- source:en p52 unit:344 -->

Nouveaux paquets ajoutés dans le script shell rockchip

<!-- source:en p52 unit:345 -->

```text
mk-rootfs-buster.sh
```

<!-- source:en p52 unit:346 -->

En outre, les éléments suivants peuvent être retirés du firmware : Le paquet mesa libgl1-mesa-dri, dans /usr/lib/*/dri/, ne retenir que kms_swrast_dri.so et swrast_dri.so, car d'autres ne sont pas utilisés. Le paquet linux-firmware (si présent), dans /usr/lib/firmware, ne conserve que le firmware que vous utilisez (les clients n'en ont généralement pas besoin). paquets, ne conserve que les paquets mali x11 correspondant à votre puce. var/cache De plus, lors de la création de l'image, vous pouvez également ajuster la taille du fichier image dd à l'intérieur de mk-image.sh, par exemple:

<!-- source:en p52 unit:347 -->

```text
truncate -s 2500M rootfs.img
mkfs.ext4 -d binary rootfs.img
```

<!-- source:en p52 unit:348 -->

L'utilisation principale de l'espace du système est la suivante:

<!-- source:en p52 unit:349 -->

```text
root@pc:/# du -sh */
120M    bin/
22M boot/
12K dev/
10M etc/
20K home/
1.6G    lib/
4.0K    media/
4.0K    mnt/
4.0K    opt/
4.0K    proc/
36M rockchip-test/
28K root/
44K run/
26M sbin/
4.0K    srv/
4.0K    sys/
18M system/
```

<!-- source:en p53 unit:350 -->

```text
4.0K    tmp/
1.3G    usr/
73M var/
8.0K    vendor/
```

<!-- source:en p53 unit:351 -->

Vous pouvez également voir l'espace occupé par les paquets installés dans le système de la manière suivante:

<!-- source:en p53 unit:352 -->

```text
dpkg-query -Wf '${Installed-size}K\t${Package}\t${Status}\n' | grep -w installed
| column -t|sort -h
```

<!-- source:en p53 unit:353 -->

### 6.17 Essai Debian {#617-debian-testing}

<!-- source:en p53 unit:354 -->

Intégration du script de test de stress Rockchip Le rockchip_test intègre des tests de fonctionnalité, de stress et de performance.

<!-- source:en p53 unit:355 -->

```text
root@linaro-alip:~# /rockchip-test/rockchip_test.sh

cpu test:             1 (cpufreq stresstest)
ddr test:             2 (memtester & stressapptest)
gpu test:             3 (use glmark2)
npu test:             4 (npu2:rk3588)
auto reboot test:     5 (reboot tests)
suspend_resume test:  6 (suspend & resume)
nand power lost test: 7 (S5 stress tests)
flash stress test:    8 (flash tests)
audio test:           9 (audio tests)
recovery test:        10 (default wipe all)
bluetooth test:       11 (bluetooth on&off test)
wifi test:            12 (wifi on&off test)
ethernet test:        13 (ethernet tests)
camera test:          14 (use rkaiq_demo)
video test:           15 (use gstreamer-wayland and app_demo)
chromium test:        16 (chromium with video hardware acceleration)
hardware information:  17 (to get the hardware information)

*****************************************************
please input your test module:
```

<!-- source:en p53 unit:356 -->

### 6.18 Outils de débogage pour Debian {#618-debugging-tools-for-debian}

<!-- source:en p53 unit:357 -->

#### 6.18.1 Outils de la BAD {#6181-adb-tools}

<!-- source:en p53 unit:358 -->

##### 6.18.1.1 Aperçu de la BAD {#61811-overview-of-adb}

<!-- source:en p53 unit:359 -->

Exécution du shell de l'appareil (ligne de commande) Gestion de la cartographie de port pour les émulateurs ou les appareils Téléchargement/téléchargement des fichiers entre l'ordinateur et l'appareil

<!-- source:en p54 unit:360 -->

Installation de logiciels locaux sur les périphériques Debian ADB est un programme de "serveur-client", où le client se réfère principalement au PC, et le serveur est la machine physique ou virtuelle du périphérique Debian. Selon la façon dont le PC se connecte au périphérique Debian, ADB peut être divisé en deux catégories : Réseau ADB : L'hôte se connecte au périphérique STB via un réseau câblé/sans fil (même réseau local) USB ADB : L'hôte se connecte au périphérique STB via un câble USB

<!-- source:en p54 unit:361 -->

##### 6.18.1.2 Instructions d'utilisation USB ADB {#61812-usb-adb-usage-instructions}

<!-- source:en p54 unit:362 -->

Limitations de l'utilisation d'USB ADB comprennent : Seulement prend en charge les ports USB OTG Ne prend pas en charge plusieurs clients utilisant simultanément Seulement prend en charge la connexion hôte à un périphérique, ne supporte pas la connexion à plusieurs périphériques Les étapes de connexion sont les suivantes : Pour tester si la connexion est réussie, exécutez la commande "adb devices". Si le numéro de série de la machine est affiché, il indique une connexion réussie.

<!-- source:en p54 unit:363 -->

#### 6.18.2 Analyser les performances de la botte avec l'analyse systèmed {#6182-analyzing-boot-performance-with-systemd-analyze}

<!-- source:en p54 unit:364 -->

systemd-analyse est un outil d'analyse des performances de démarrage, utilisé pour analyser le temps consommé par les services pendant le démarrage. Affiche le temps consommé par chaque étape d'initialisation

<!-- source:en p54 unit:365 -->

```text
root@linaro-alip:/# systemd-analyze time
Startup finished in 1.523s (kernel) + 3.833s (userspace) = 5.357s
graphical.target reached after 3.810s in userspace
```

<!-- source:en p54 unit:366 -->

Énumérer le temps d'initialisation de toutes les unités

<!-- source:en p54 unit:367 -->

```text
root@linaro-alip:/# systemd-analyze blame

1.680s rkwifibt.service
1.368s keyboard-setup.service
1.148s console-setup.service
 588ms blueman-mechanism.service
 557ms dev-mmcblk0p6.device
 495ms usbdevice.service
 319ms udisks2.service
 287ms resize-all.service
 283ms systemd-udev-trigger.service
 246ms systemd-journal-flush.service
 203ms user@0.service
 198ms user@1000.service
 196ms NetworkManager.service
 185ms nginx.service
 185ms systemd-rfkill.service
```

<!-- source:en p55 unit:368 -->

```text
184ms systemd-journald.service
...
```

<!-- source:en p55 unit:369 -->

#### 6.18.3 Outil de réglage des performances {#6183-performance-tuning-tool}

<!-- source:en p55 unit:370 -->

Outil de réglage des performances, l'utilisation est la suivante:

<!-- source:en p55 unit:371 -->

```text
apt install -fy linux-perf-5.10

root@linaro-alip:/# perf

 usage: perf [--version] [--help] [OPTIONS] COMMAND [ARGS]

 The most commonly used perf commands are:
   annotate        Read perf.data (created by perf record) and display annotated
code
   archive         Create archive with object files with build-ids found in
perf.data file
   bench           General framework for benchmark suites
   buildid-cache   Manage build-id cache.
   buildid-list    List the buildids in a perf.data file
   c2c             Shared Data C2C/HITM Analyzer.
   config          Get and set variables in a configuration file.
   data            Data file related processing
   diff            Read perf.data files and display the differential profile
   evlist          List the event names in a perf.data file
   ftrace          simple wrapper for kernel's ftrace functionality
   inject          Filter to augment the events stream with additional
information
   kallsyms        Searches running kernel for symbols
   kmem            Tool to trace/measure kernel memory properties
   kvm             Tool to trace/measure kvm guest os
   list            List all symbolic event types
   lock            Analyze lock events
   mem             Profile memory accesses
   record          Run a command and record its profile into perf.data
   report          Read perf.data (created by perf record) and display the
profile
   sched           Tool to trace/measure scheduler properties (latencies)
   script          Read perf.data (created by perf record) and display trace
output
   stat            Run a command and gather performance counter statistics
   test            Runs sanity tests.
   timechart       Tool to visualize total system behavior during a workload
   top             System profiling tool.
   version         display the version of perf binary
   probe           Define new dynamic tracepoints
   trace           strace inspired tool
```

<!-- source:en p56 unit:372 -->

## 7. Mises à jour de sécurité Debian {#7-debian-security-updates}

<!-- source:en p56 unit:373 -->

Référence des mises à jour de sécurité Debian comme suit : Sécurité Debian De plus, vous pouvez utiliser APT pour obtenir facilement les dernières mises à jour de sécurité. Pour vous assurer que votre système d'exploitation Debian reçoit les dernières mises à jour de sécurité, veuillez ajouter la ligne suivante à votre fichier /etc/apt/sources.list:

<!-- source:en p56 unit:374 -->

```text
deb http://security.debian.org/debian-security bookworm-security main contrib
non-free non-free-firmware
```

<!-- source:en p56 unit:375 -->

Après avoir enregistré les modifications, veuillez exécuter les deux commandes suivantes pour télécharger et installer les mises à jour de sécurité:

<!-- source:en p56 unit:376 -->

```text
apt-get update && apt-get upgrade
```

<!-- source:en p56 unit:377 -->

Si vous trouvez un problème de sécurité dans vos paquets ou dans ceux de quelqu'un d'autre, veuillez contacter l'équipe de sécurité par l'intermédiaire de l'adresse e-mail team@security.debian.org . Ils suivent les problèmes de sécurité existants, peuvent aider les responsables à résoudre les problèmes de sécurité ou à les résoudre eux-mêmes, et sont responsables d'envoyer des avis de sécurité et de maintenir security.debian.org. Dernières alertes La page suivante est une brève archive des alertes de sécurité publiées sur la liste de diffusion debian-security-announce.

<!-- source:en p56 unit:378 -->

```text
[2023/08/07] DSA-5471-1 libhtmlcleaner-java security update
[2023/08/06] DSA-5470-1 python-werkzeug security update
[2023/08/05] DSA-5469-1 thunderbird security update
[2023/08/05] DSA-5468-1 webkit2gtk security update
[2023/08/04] DSA-5467-1 chromium security update
[2023/08/04] DSA-5466-1 ntpsec security update
[2023/08/03] DSA-5465-1 python-django security update
[2023/08/03] DSA-5464-1 firefox-esr security update
[2023/07/30] DSA-5463-1 thunderbird security update
[2023/07/30] DSA-5462-1 linux security update
[2023/07/30] DSA-5461-1 linux security update
[2023/07/26] DSA-5460-1 curl security update
[2023/07/25] DSA-5459-1 amd64-microcode security update
[2023/07/25] DSA-5458-1 openjdk-17 security update
[2023/07/22] DSA-5457-1 webkit2gtk security update
[2023/07/20] DSA-5456-1 chromium security update
[2023/07/17] DSA-5455-1 iperf3 security update
[2023/07/16] DSA-5454-1 kanboard security update
[2023/07/16] DSA-5453-1 linux security update
[2023/07/14] DSA-5452-1 gpac security update
[2023/07/09] DSA-5451-1 thunderbird security update
```

<!-- source:en p57 unit:379 -->

## 8. Carte routière Debian {#8-debian-roadmap}

<!-- source:en p57 unit:380 -->

Actuellement, les versions officielles de Debian prises en charge par RK vont de l'étirement (9) à la tordeuse (12), avec la principale mise à jour sur Bullseye (11).

<!-- source:en p57 unit:381 -->

| Version | Publication de Debian | SDK libéré | ÉTAT DE L'ÉLÉMENT |
| --- | --- | --- | --- |
| Étirement (9) | 2017-06-17 | 2018-06-20 | 2022-07-01 |
| Boussole (10) | 2019-07-06 | 2020-12-11 | 2024-06-30 |
| Oiseau jaune (11) | 2021-08-14 | 2022-01-15 | ~ 2026 |
| Vers de livre (12) | 2023-06-10 | 2023 Q4 | ~ 2028 |

<!-- source:en p57 unit:382 -->

Les versions LTS de Debian sont mises à jour tous les deux ans. Pour une référence spécifique, veuillez consulter les informations officielles de la publication Debian: Debian-Release

<!-- source:en p57 unit:383 -->

## 9. FAQ Debian {#9-debian-faq}

<!-- source:en p57 unit:384 -->

Cette section traite principalement des questions courantes concernant Debian GNU/Linux sur la plateforme Rockchip, avec d'autres références disponibles dans la FAQ officielle de Debian.

<!-- source:en p57 unit:385 -->

### 9.1 Questions relatives à la rencontre de « noexec ou nodev » {#91-encountering-noexec-or-nodev-issues}

<!-- source:en p57 unit:386 -->

```text
noexec or nodev issue /usr/share/debootstrap/functions: line 1450:
..../rootfs/ubuntu-build-service/buster-desktop-arm64/chroot/test-dev-null:
Permission denied E: Cannot install into target '/rootfs/ubuntu-build-
service/buster-desktop-arm64/chroot' mounted with noexec or nodev
```

<!-- source:en p57 unit:387 -->

Résolution :

<!-- source:en p57 unit:388 -->

```text
mount -o remount,exec,dev xxx
```

<!-- source:en p57 unit:389 -->

(Où xxx est le chemin du répertoire du projet, puis recompiler)

<!-- source:en p57 unit:390 -->

De plus, si vous rencontrez d'autres exceptions à la compilation, il faut d'abord exclure l'utilisation d'un type de système de fichiers qui est ext2/ext4.

<!-- source:en p57 unit:391 -->

### 9.2 Problèmes avec la téléchargement de "Base Debian" {#92-issues-with-downloading-base-debian}

<!-- source:en p57 unit:392 -->

En raison de la nécessité d'accéder à des sites Web étrangers pour compiler Base Debian, et les échecs fréquents de téléchargement lors de l'accès à des sites Web étrangers à partir de Chine: Debian utilise la construction en direct, et la source miroir peut être changée comme suit:

<!-- source:en p58 unit:393 -->

```text
32位系统：

+++ b/ubuntu-build-service/{buster/bullseye}-desktop-armhf/configure
@@ -11,6 +11,11 @@ set -e
 echo "I: create configuration"
 export LB_BOOTSTRAP_INCLUDE="apt-transport-https gnupg"
 lb config \
+ --mirror-bootstrap "http://mirrors.ustc.edu.cn/debian" \
+ --mirror-chroot "http://mirrors.ustc.edu.cn/debian" \
+ --mirror-chroot-security "http://mirrors.ustc.edu.cn/debian-security" \
+ --mirror-binary "http://mirrors.ustc.edu.cn/debian" \
+ --mirror-binary-security "http://mirrors.ustc.edu.cn/debian-security" \
  --apt-indices false \
  --apt-recommends false \
  --apt-secure false \

  64位系统：
  --- a/ubuntu-build-service/{buster/bullseye}-desktop-arm64/configure
+++ b/ubuntu-build-service/{buster/bullseye}-desktop-arm64/configure
@@ -11,6 +11,11 @@ set -e
 echo "I: create configuration"
 export LB_BOOTSTRAP_INCLUDE="apt-transport-https gnupg"
 lb config \
+ --mirror-bootstrap "http://mirrors.ustc.edu.cn/debian" \
+ --mirror-chroot "http://mirrors.ustc.edu.cn/debian" \
+ --mirror-chroot-security "http://mirrors.ustc.edu.cn/debian-security" \
+ --mirror-binary "http://mirrors.ustc.edu.cn/debian" \
+ --mirror-binary-security "http://mirrors.ustc.edu.cn/debian-security" \
  --apt-indices false \
```

<!-- source:en p58 unit:394 -->

```text
--apt-recommends false \
--apt-secure false \
```

<!-- source:en p58 unit:395 -->

Si d'autres problèmes réseau empêchent les téléchargements de paquets, il y a des paquets précompilés partagés sur [Baidu Cloud Disk](https://eyun.baidu.com/s/3bqwrvo7). Placez-les dans le répertoire actuel et passez à l'étape suivante directement.

<!-- source:en p58 unit:396 -->

### 9.3 Erreur de montage /dev en raison d'opérations anormales {#93-error-mounting-dev-due-to-abnormal-operations}

<!-- source:en p58 unit:397 -->

Par exemple, rencontrer un problème comme "la commande de passe-sask ou ne pas en utiliser une"

<!-- source:en p58 unit:398 -->

La cause peut être des opérations anormales fréquentes pendant le processus de compilation (CTRL+C), conduisant à l'erreur mentionnée ci-dessus. Il peut être fixé par la méthode suivante:

<!-- source:en p58 unit:399 -->

```text
sudo -S umount /dev
```

<!-- source:en p58 unit:400 -->

### 9.4 Problèmes avec les erreurs de déclenchement de plusieurs montages dans /dev {#94-issues-with-multiple-mounts-causing-errors-in-dev}

<!-- source:en p58 unit:401 -->

Par exemple, rencontrer une erreur comme <code>sudo: unable to allocate pty: No such device</code>.

<!-- source:en p58 unit:402 -->

La cause peut être due à plusieurs montages pendant le processus de compilation, conduisant à l'erreur mentionnée ci-dessus. Il peut être corrigé en suivant ces étapes:

<!-- source:en p58 unit:403 -->

```text
ssh <⽤⼾名>@<IP地址> -T sudo -S umount /dev -l
```

<!-- source:en p59 unit:404 -->

### 9.5 Comment voir l'information du système {#95-how-to-view-system-information}

<!-- source:en p59 unit:405 -->

#### 9.5.1 Comment vérifier la version Debian du système {#951-how-to-check-the-debian-version-of-the-system}

<!-- source:en p59 unit:406 -->

```text
root@linaro-alip:~# cat /etc/debian_version
11.1
```

<!-- source:en p59 unit:407 -->

#### 9.5.2 Comment vérifier si Debian utilise X11 ou Wayland {#952-how-to-check-if-debian-is-using-x11-or-wayland}

<!-- source:en p59 unit:408 -->

Sur un système X11:

<!-- source:en p59 unit:409 -->

```text
$ echo $XDG_SESSION_TYPE
x11
```

<!-- source:en p59 unit:410 -->

Sur un système Wayland:

<!-- source:en p59 unit:411 -->

```text
$ echo $XDG_SESSION_TYPE
wayland
```

<!-- source:en p59 unit:412 -->

#### 9.5.3 Comment vérifier l'état de la partition du système {#953-how-to-check-system-partition-status}

<!-- source:en p59 unit:413 -->

```text
root@linaro-alip:~# parted -l

Model: MMC BJTD4R (sd/mmc)
Disk /dev/mmcblk0: 31.3GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags:

Number  Start   End     Size    File system  Name      Flags
 1      8389kB  12.6MB  4194kB               uboot
 2      12.6MB  16.8MB  4194kB               misc
 3      16.8MB  83.9MB  67.1MB               boot
 4      83.9MB  218MB   134MB                recovery
 5      218MB   252MB   33.6MB               backup
 6      252MB   15.3GB  15.0GB  ext4         rootfs
 7      15.3GB  15.4GB  134MB   ext2         oem
 8      15.6GB  31.3GB  15.6GB  ext2         userdata
```

<!-- source:en p59 unit:414 -->

#### 9.5.4 Exception pour service de SSH {#954-ssh-service-exception}

<!-- source:en p59 unit:415 -->

Il s'agit d'un problème existant dans les versions Debian10 ou précédentes. Ajouter les éléments suivants à /etc/rc.local:

<!-- source:en p60 unit:416 -->

```text
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.
# Generate the SSH keys if non-existent
if [ ! -f /etc/ssh/ssh_host_rsa_key ]
then
    # else ssh service start in dpkg-reconfigure will fail
    systemctl stop ssh.socket||true
    dpkg-reconfigure openssh-server
fi

exit 0
```

<!-- source:en p60 unit:417 -->

### 9.6 Défaut de compilation du paquet Debian11 de base {#96-debian11-base-package-compilation-failure}

<!-- source:en p60 unit:418 -->

La rencontre d'erreurs similaires à celles suivantes:

<!-- source:en p60 unit:419 -->

```text
W: Failure trying to run:  /sbin/ldconfig
W: See //debootstrap/debootstrap.log for details
```

<!-- source:en p60 unit:420 -->

La principale exigence est que la version du noyau du PC doit être 5.10+, ce qui est un bogue présent dans les anciennes versions de QEMU. Il y a deux solutions principales : La version noyau du PC doit répondre à la condition de 5.10+. Vérifiez la version du noyau PC

<!-- source:en p60 unit:421 -->

```text
cat /proc/version
Linux version 5.13.0-39-generic
```

<!-- source:en p60 unit:422 -->

Mettre à jour l'unité de gestion du système.

<!-- source:en p61 unit:423 -->

### 9.7 Méthode d'extraction, de modification et de re-emballage des paquets Debian deb {#97-method-for-extracting-modifying-and-re-packaging-debian-deb-packages}

<!-- source:en p61 unit:424 -->

Si vous souhaitez modifier et reconditionner un paquet de déb existant, suivez les étapes suivantes :

<!-- source:en p61 unit:425 -->

```text
# Extract the package files into the extract directory
dpkg -X xxx.deb extract/

# Extract the package control information into extract/DEBIAN/
dpkg -e xxx.deb extract/DEBIAN/

# Modify the file XXX

# Repackage the modified content to generate a deb package
dpkg-deb -b extract/ .
```

<!-- source:en p61 unit:426 -->

### 9.8 Comment ajouter une partition d'échange dans Debian {#98-how-to-add-a-swap-partition-in-debian}

<!-- source:en p61 unit:427 -->

Lorsque la mémoire physique du système est insuffisante, vous pouvez augmenter la partition de mémoire virtuelle de swap dans Debian pour l'utiliser en exécutant des programmes actuellement. Par exemple, créez une mémoire virtuelle 2G. Créer un fichier de swap

<!-- source:en p61 unit:428 -->

```text
cd /opt
mkdir swap
dd if=/dev/zero of=swapfile bs=1024 count=2000000
# count represents the size, which is 2G here.
```

<!-- source:en p61 unit:429 -->

Convertir le fichier en un fichier de swap

<!-- source:en p61 unit:430 -->

```text
sudo mkswap swapfile
```

<!-- source:en p61 unit:431 -->

Activer le fichier de swap

<!-- source:en p61 unit:432 -->

```text
swapon /opt/swapfile

To deactivate:
swapoff /opt/swapfile
```

<!-- source:en p61 unit:433 -->

Pour le monter automatiquement après le démarrage, vous pouvez l'ajouter au fichier /etc/fstab par exemple: /opt/swapfile swap par défaut 0 0 Vérifier si elle prend effet

<!-- source:en p62 unit:434 -->

```text
root@linaro-alip:/opt# free -h
               total        used        free      shared  buff/cache   available
Memory:      1.9Gi       390Mi        91Mi        75Mi       1.5Gi       1.4Gi
Swap:       1.9Gi          0B       1.9Gi
```

<!-- source:en p62 unit:435 -->

### 9.9 Première mise à jour du système sur Debian mai Trigger Display Service Redémarrage {#99-first-system-update-on-debian-may-trigger-display-service-restart}

<!-- source:en p62 unit:436 -->

Pour la compatibilité avec les différentes puces, Debian générale installera différents paquets différentiels tels que libmali isp lorsque /etc/init.d/rockchip.sh sera exécuté pour la première fois, en fonction de la puce. Après l'installation, le service d'affichage sera redémarré. Pour les projets autonomes, cette différence peut être gérée pendant le processus de création d'images.

<!-- source:en p62 unit:437 -->

### 9.10 Problèmes liés à l'invocation libGL liée à dri.so dans Debian {#910-issues-with-libgl-related-driso-invocation-in-debian}

<!-- source:en p62 unit:438 -->

L'explication est la suivante : EGL est une extension d'OpenGL pour la plateforme ARM ciblant le système x window, qui correspond fonctionnellement à la bibliothèque glx sur x86. Puisque Xorg utilise le modelage Driver, qui charge par défaut libglx.so (désactivation de glx peut causer le non-démarrage de certaines applications qui détectent l'environnement glix), libglx.so recherche des bibliothèques dri implementation dans le système. Cependant, l'accélération Xorg 2D est directement basée sur DRM et ne met pas en œuvre la bibliothèque dri, de sorte que pendant le démarrage, libglx.so signalera l'erreur suivante.

<!-- source:en p62 unit:439 -->

```text
AIGLX error: dlopen of /usr/lib/aarch64-linux-gnu/dri/rockchip_dri.so failed
```

<!-- source:en p62 unit:440 -->

Cela n'a pas d'incidence sur le fonctionnement du système et n'a pas besoin d'être traité. Pour la même raison, certaines applications peuvent signaler les erreurs suivantes au démarrage, qui n'ont pas besoin d'être traitées et n'affecteront pas le fonctionnement de l'application.

<!-- source:en p62 unit:441 -->

```text
libGL error: unable to load driver: rockchip_dri.so
libGL error: driver pointer missing
libGL error: failed to load driver: rockchip
```

<!-- source:en p62 unit:442 -->

### 9.11 Comment confirmer que le calque de souris matérielle est actif dans Debian {#911-how-to-confirm-hardware-mouse-layer-is-active-in-debian}

<!-- source:en p62 unit:443 -->

La configuration du noyau dts est configurée Logs comme suit:

<!-- source:en p63 unit:444 -->

```text
root@linaro-alip:~# dmesg |grep cursor
[    2.062561] rockchip-vop2 fe040000.vop: [drm:vop2_bind] Cluster1-win0 as
cursor plane for vp0
[    2.062669] rockchip-vop2 fe040000.vop: [drm:vop2_bind] Cluster0-win0 as
cursor plane for vp1
```

<!-- source:en p63 unit:445 -->

modetest pour vérifier si la couche est signalée

<!-- source:en p63 unit:446 -->

```text
102     0       0       0,0             0,0     0               0x00000002
  formats: XR30 AR30 XB30 AB30 XR24 AR24 XB24 AB24 RG24 BG24 RG16 BG16 YU08 YU10
YUYV Y210
  props:
        8 type:
                flags: immutable enum
                enums: Overlay=0 Primary=1 Cursor=2
                value: 2
```

<!-- source:en p63 unit:447 -->

Vérifiez si le résumé appelle la couche matérielle de la souris root@linaro-alip:~# cat /sys/kernel/debug/dri/0/summary &#124;grep 64 x 64 Si les deux étapes 1/2 sont présentes, et s'il y a encore des problèmes, alors vérifiez /var/log/drm-cursor.log pour toute anomalie.

<!-- source:en p63 unit:448 -->

### 9.12 Problèmes de taille de log dans Debian {#912-log-size-issues-in-debian}

<!-- source:en p63 unit:449 -->

Debian fournit un logrotate spécifiquement pour la gestion des fichiers journaux. Logrostat est conçu pour simplifier la gestion des fichiers journaux pour les systèmes qui génèrent de nombreux fichiers journaux. Logrostat prend en charge la rotation automatique, la compression, la suppression et l'envoi d'e-mails liés au journal. Logrostat peut être défini pour fonctionner quotidiennement, hebdomadairement, mensuellement, ou lorsque la taille du fichier journal atteint une certaine valeur. En général, le logrotate est mis en place comme un travail de cron quotidien.

<!-- source:en p63 unit:450 -->

```text
apt install -fy logrotate cron
```

<!-- source:en p63 unit:451 -->

### 9.13 Problèmes liés à la configuration de cibles multi-utilisateurs dans Debian {#913-issues-with-multi-user-target-setup-in-debian}

<!-- source:en p63 unit:452 -->

Au démarrage du système, le processus systemd tente d'initier /lib/systemd/system/default.target (généralement un lien symbolique vers "graphical.target" pour les systèmes d'interface graphique). Vous pouvez obtenir le statut avec la commande suivante :

<!-- source:en p63 unit:453 -->

```text
systemctl get-default
graphical.target
```

<!-- source:en p63 unit:454 -->

Configuration du mode multi-utilisateur (système de ligne de commande)

<!-- source:en p63 unit:455 -->

```text
systemctl set-default multi-user.target
```

<!-- source:en p63 unit:456 -->

Après le redémarrage, l'interface est coincée sur le logo, incapable d'entrer dans le système.

<!-- source:en p64 unit:457 -->

La séquence de démarrage du système normal est sysinit->multi-utilisateur->graphique . Si défini sur multi-user.target , cela signifie que l'interface graphique n'a pas démarré. A ce stade, VT2 (l'interaction terminale doit être activée), ce qui signifie que le noyau doit permettre les deux macros suivantes:

<!-- source:en p64 unit:458 -->

```text
CONFIG_FRAMEBUFFER_CONSOLE=y
CONFIG_VT=y
```

<!-- source:en p64 unit:459 -->

### 9.14 Nom d'utilisateur et mot de passe Debian {#914-debian-username-and-password}

<!-- source:en p64 unit:460 -->

Le nom d'utilisateur et le mot de passe par défaut du système sont: <code>linaro</code> et <code>linaro</code>, respectivement. Les <code>root</code> compte peut être connecté sans mot de passe, et vous pouvez passer à lui par la ligne de commande avec <code>sudo su</code>.

<!-- source:en p64 unit:461 -->

### 9.15 Exception à double-clic pour l'icône de bureau XFCE de Debian {#915-debian-xfce-desktop-icon-double-click-exception}

<!-- source:en p64 unit:462 -->

Le bureau XFCE a un bug natif qui peut être contourné en vérifiant <code>Settings--- &gt;Desktop---&gt;Icons</code> et sélection <code>Single-click to activate items</code>.

<!-- source:en p64 unit:463 -->

### 9.16 Le navigateur Chrome aura le drapeau de la ligne de commande : --no-sandbox {#916-chromium-browser-will-have-command-line-flag-no-sandbox}

<!-- source:en p64 unit:464 -->

Sauf si vous utilisez une accélération non matérielle, la version officielle du navigateur natif. Sinon, les versions de navigateur personnalisées doivent être démarrées avec le <code>-no-sandbox</code> paramètre, car sandbox est la gestion de permission, contrôle l'accès de fichier, sans sandbox pour permettre l'accès aux nœuds matériels, pour atteindre une accélération difficile.

<!-- source:en p64 unit:465 -->

### 9.17 Configuration de la prise en charge de l'extension DRI2 dans le système Debian X11 {#917-setting-up-dri2-extension-support-in-debian-system-x11}

<!-- source:en p64 unit:466 -->

Les glmark2-es2 du SDK et de la bibliothèque Mali GPU envoient l'affichage via l'interface dri2.

<!-- source:en p64 unit:467 -->

Pour les détails spécifiques de l'implémentation, vous pouvez consulter le code pertinent du serveur x: ./hw/xfree86/drivers/modesetting/dri2.c ms_dri2_get_msc ms_dri2_schedule_wait_msc

<!-- source:en p64 unit:468 -->

Vous pouvez confirmer si DRI2 est pris en charge par Xserver via le journal suivant:

<!-- source:en p64 unit:469 -->

```text
root@linaro-alip:/# grep -i dri2 /var/log/Xorg.0.log
[    47.696] (II) modeset(0): [DRI2] Setup complete
[    47.699] (II) modeset(0): [DRI2]   DRI driver: rockchip
[    47.712] (II) modeset(0): [DRI2]   VDPAU driver: rockchip
[    48.502] (II) Initializing extension DRI2
```

<!-- source:en p64 unit:470 -->

Voici un extrait de code de test pour DRI2 nommé dri2-test.c

<!-- source:en p64 unit:471 -->

```text
#include <stdlib.h>
#include <stdio.h>
```

<!-- source:en p65 unit:472 -->

```text
#include <xcb/xcb.h>
#include <xcb/dri2.h>
#include <X11/Xlib.h>
#include <X11/Xlib-xcb.h>

int main(void)
{
    xcb_connection_t *c;
    xcb_dri2_connect_cookie_t cookie;
    xcb_dri2_connect_reply_t *reply;
    Display *display = XOpenDisplay(NULL);
    Window window = DefaultRootWindow(display);
    c = XGetXCBConnection(display);
    cookie = xcb_dri2_connect(c, window, XCB_DRI2_DRIVER_TYPE_DRI);
    reply = xcb_dri2_connect_reply(c, cookie, 0);
    printf("%s[%d] device(%s)\n", __func__, __LINE__,
xcb_dri2_connect_device_name (reply));
    c = xcb_connect(NULL, NULL);
    xcb_screen_t *screen = xcb_setup_roots_iterator(xcb_get_setup(c)).data;
    cookie = xcb_dri2_connect(c, screen->root, XCB_DRI2_DRIVER_TYPE_DRI);
    reply = xcb_dri2_connect_reply(c, cookie, 0);
    printf("%s[%d] device(%s)\n", __func__, __LINE__,
xcb_dri2_connect_device_name (reply));
    return 0;
}
```

<!-- source:en p65 unit:473 -->

Compiler et tester:

<!-- source:en p65 unit:474 -->

```text
$ gcc dri2-test.c -lxcb -lxcb-dri2 -lX11 -lX11-xcb -o dri2-test
$ ./dri2-test
main[21] device(/dev/dri/card0)
main[27] device(/dev/dri/card0)
```

<!-- source:en p65 unit:475 -->

### 9.18 Installation de la chaîne d'outils GCC sur Debian {#918-installing-gcc-toolchain-on-debian}

<!-- source:en p65 unit:476 -->

Exécutez les commandes suivantes pour installer :

<!-- source:en p65 unit:477 -->

```text
apt update && apt install -y build-essential manpages-dev
```

<!-- source:en p65 unit:478 -->

Après installation, confirmer la version GCC:

<!-- source:en p66 unit:479 -->

```text
root@linaro-alip:/# gcc -v
Using built-in specs.
COLLECT_GCC=gcc
COLLECT_LTO_WRAPPER=/usr/lib/gcc/aarch64-linux-gnu/10/lto-wrapper
Target: aarch64-linux-gnu
Configured with: ../src/configure -v --with-pkgversion='Debian 10.2.1-6' --with-
bugurl=file:///usr/share/doc/gcc-10/README.Bugs --enable-
languages=c,ada,c++,go,d,fortranx
Thread model: posix
Supported LTO compression algorithms: zlib zstd
gcc version 10.2.1 20210110 (Debian 10.2.1-6)
```

<!-- source:en p66 unit:480 -->

### 9.19 Installation Debian de paquets sans achèvement automatique {#919-debian-installation-of-packages-without-auto--completion}

<!-- source:en p66 unit:481 -->

C'est une opération courante pour les systèmes Linux, où toutes les grandes distributions Linux nécessitent l'installation manuelle du paquet bash-complètement. Pour des opérations spécifiques, veuillez consulter Baidu pour obtenir des détails, qui comprennent généralement :

<!-- source:en p66 unit:482 -->

```text
sudo apt-get install bash-completion
source /etc/bash_completion
```

<!-- source:en p66 unit:483 -->

### 9.20 Prise en charge de l'extension DRI3 dans le système Debian X11 {#920-supporting-dri3-extension-in-debian-x11-system}

<!-- source:en p66 unit:484 -->

L'extension DRI3 fait partie de X11 et offre une meilleure prise en charge du rendu direct. Dans les systèmes Debian, DRI3 est généralement activé par défaut. Comme il s'agit d'un protocole de bas niveau, il n'est généralement pas exécuté directement sans appels externes. Pour utiliser l'extension DRI3 dans les applications, vous devez vous référer à la documentation pertinente de DRI3 et écrire du code pour appeler les interfaces correspondantes. Par exemple, vous pouvez utiliser les interfaces DRI3 fournies par la bibliothèque XCB (X protocol C-language Binding). Voici les étapes à suivre pour installer et afficher ces interfaces dans le système Debian : Installer la bibliothèque de développement XCB DRI3 Utilisez la commande suivante pour installer la bibliothèque de développement libxcb-dri3 :

<!-- source:en p66 unit:485 -->

```text
sudo apt-get install libxcb-dri3-dev
```

<!-- source:en p66 unit:486 -->

Cela installera les bibliothèques et les fichiers d'en-tête nécessaires pour que vous puissiez utiliser les fonctionnalités liées à DRI3 dans vos applications. Afficher les interfaces DRI3

<!-- source:en p67 unit:487 -->

Pour voir la définition et les fonctions disponibles de l'interface DRI3, vous pouvez consulter le fichier d'en-tête dri3.h :

<!-- source:en p67 unit:488 -->

```text
vi /usr/include/xcb/dri3.h
```

<!-- source:en p67 unit:489 -->

Ce fichier contient l'implémentation spécifique de l'interface DRI3, qui peut vous aider à comprendre comment utiliser l'extension DRI3 dans vos applications. En suivant ces étapes, vous pouvez commencer à utiliser l'extension DRI3 dans le système Debian pour développer ou améliorer vos applications graphiques. N'oubliez pas de consulter la documentation officielle de XCB et DRI3 lors de l'écriture des applications pour assurer une utilisation correcte et efficace de ces interfaces.

<!-- source:en p67 unit:490 -->

### 9.21 Comment configurer le système à démarrer en mode ligne de commande {#921-how-to-set-up-the-system-to-boot-into-command-line-mode}

<!-- source:en p67 unit:491 -->

Approche générale : Désinstaller xserver Activer CONFIG_FRAMEBUFFER_CONSOLE, CONFIG_DRM_FBDEV_EMULATION, CONFIG_VT, CONFIG_VT_CONSOLE dans le noyau

<!-- source:en p67 unit:492 -->

### 9.22 Comment configurer la rotation de l'écran {#922-how-to-configure-screen-rotation}

<!-- source:en p67 unit:493 -->

Voir /etc/X11/xorg.conf.d/20-modesetting.conf

<!-- source:en p67 unit:494 -->

```text
...
Section "Screen"
    Identifier  "Default Screen"
    Device      "Rockchip Graphics"
    Monitor     "Default Monitor"
    DefaultDepth        24
    SubSection "Display"
            Depth       24
            Modes       "1024x600"
    EndSubSection
EndSection

### Valid values for rotation are "normal", "left", "right"
Section "Monitor"
    Identifier  "HDMI-A-1"
    Option      "Rotate" "inverted"
    Option      "Position" "0x0"
EndSection
Section "Monitor"
    Identifier  "DSI-1"
    Option      "Rotate" "left"
    Option      "Position" "0x0"
```

<!-- source:en p68 unit:495 -->

```text
EndSection
```

<!-- source:en p68 unit:496 -->

### 9.23 Mise en œuvre de la fonctionnalité d'écran non noir dans Debian {#923-implementing-non-black-screen-feature-in-debian}

<!-- source:en p68 unit:497 -->

L'écran noir se produit du démarrage du service X à l'affichage des applications de bureau (la consommation de temps dans l'application de bureau elle-même). Si vous souhaitez maintenir le logo pendant cette période, vous pouvez l'ajouter de la manière suivante : Avant d'exécuter Xorg.wrap dans /usr/bin/X , ajoutez :

<!-- source:en p68 unit:498 -->

```text
export XSERVER_FREEZE_DISPLAY=/.freeze_xserver
touch $XSERVER_FREEZE_DISPLAY
$(sleep 6; rm $XSERVER_FREEZE_DISPLAY)&
```

<!-- source:en p68 unit:499 -->

Geler pendant 6 secondes, puis afficher le bureau. La durée du gel peut être raisonnablement modifiée en fonction des exigences spécifiques du produit.

<!-- source:en p68 unit:500 -->

```text
{
        export XSERVER_FREEZE_DISPLAY=/.freeze_xserver
        touch $XSERVER_FREEZE_DISPLAY
        while sleep .5; do
                pgrep panel && break # Wait for the status bar service
        done
        sleep 2 # Wait for the status bar to be drawn
        rm $XSERVER_FREEZE_DISPLAY
}&
```

<!-- source:en p68 unit:501 -->

### 9.24 Comment supprimer l'affichage de pointeur de souris de bureau sur le système Debian {#924-how-to-remove-desktop-mouse-pointer-display-on-debian-system}

<!-- source:en p68 unit:502 -->

Le mécanisme natif est conçu de cette façon, principalement pour accueillir des applications qui ne supportent pas le toucher, car le Xserver convertira de force l'événement premier contact en un événement de souris. Si vous souhaitez contourner cette option, vous pouvez essayer les trois méthodes suivantes : Utilisez un thème de souris transparent (pour des détails, veuillez rechercher en ligne) Modifier le code source de hw/xfree86/drivers/modesetting/drmmode_display.c, supprimer les appels à drmModeSetCursor et drmModeMoveCursor Si le SDK inclut la bibliothèque drm-cursor, modifier /etc/drm-cursor.conf, ajouter hide=1

<!-- source:en p69 unit:503 -->

### 9.25 Étapes pour compiler et transférer le dépôt rkaiq/rkisp dans Debian {#925-steps-for-compiling-and-porting-rkaiqrkisp-repository-in-debian}

<!-- source:en p69 unit:504 -->

Comment bien faire le port de la fonctionnalité rkaiq/rkisp, qui est normalement débogée dans Buildroot, vers Debian ?

<!-- source:en p69 unit:505 -->

#### 9.25.1 Aperçu des étapes {#9251-overview-of-steps}

<!-- source:en p69 unit:506 -->

Par exemple, la puce RK3588 peut passer à une version inférieure de GCC et GLIBC pour générer un port vers un système tiers. Étape 1 : Modifier la configuration de Buildroot pour prendre en charge GCC 8

<!-- source:en p69 unit:507 -->

```text
diff --git a/configs/rockchip/chips/rk3588.config
b/configs/rockchip/chips/rk3588.config
index f806813a6e..affb5e71ad 100644
--- a/configs/rockchip/chips/rk3588.config
+++ b/configs/rockchip/chips/rk3588.config
@@ -1,4 +1,4 @@
-BR2_cortex_a76_a55=y
+BR2_cortex_a72_a53=y
 BR2_PACKAGE_RK3588=y
 BR2_ROOTFS_OVERLAY+="board/rockchip/rk3588/fs-overlay/"
 BR2_TARGET_GENERIC_HOSTNAME="rk3588"
diff --git a/package/gcc/Config.in.host b/package/gcc/Config.in.host
index 7556e1ece6..c917823f57 100644
--- a/package/gcc/Config.in.host
+++ b/package/gcc/Config.in.host
@@ -17,7 +17,6 @@ config BR2_GCC_VERSION_ARC
 config BR2_GCC_VERSION_8_X
    bool "gcc 8.x"
-   depends on !BR2_ARCH_NEEDS_GCC_AT_LEAST_9
    # ARC HS48 rel 31 only supported by gcc arc fork.
    depends on !BR2_archs4x_rel31
    select BR2_TOOLCHAIN_GCC_AT_LEAST_8
```

<!-- source:en p69 unit:508 -->

Étape 2 : Définir la configuration Buildroot pour utiliser GCC 8 et GLIBC 2.28 par défaut pour la compilation.

<!-- source:en p69 unit:509 -->

```text
buildroot#cat configs/rockchip_rk3588_glibc2.28_defconfig

#include "../rockchip_rk3588_defconfig"
BR2_GCC_VERSION_8_X=y
BR2_PACKAGE_GLIBC_2_28=y
```

<!-- source:en p69 unit:510 -->

Troisième étape : Utilisez Buildroot pour compiler avec la configuration correspondante. Configurez l'environnement Buildroot et compilez le module caméra-moteur-rkaiq.

<!-- source:en p70 unit:511 -->

```text
<SDK>#source buildroot/envsetup.sh rockchip_rk3588_glibc2.28
<SDK>## cd buildroot
buildroot# make camera-engine-rkaiq
```

<!-- source:en p70 unit:512 -->

Après compilation, portez les fichiers générés (par exemple, <code>output/rockchip_rk3588_glibc2.28/build/camera-engine-rkaiq-1.0/camera-engine- rkaiq-1.0.tar</code>) au système Debian.

<!-- source:en p70 unit:513 -->

### 9.26 Comment télécharger les paquets de déb hors ligne dans Debian {#926-how-to-download-offline-deb-packages-in-debian}

<!-- source:en p70 unit:514 -->

```text
root@linaro-alip:/# apt-get download <package name>
```

<!-- source:en p70 unit:515 -->

### 9.27 Comment vérifier la version de glibc dans Debian {#927-how-to-check-the-version-of-glibc-in-debian}

<!-- source:en p70 unit:516 -->

```text
root@linaro-alip:/# ldd --version
ldd (Debian GLIBC 2.31-13+deb11u7) 2.31

# /lib/libc.so.6
GNU C Library (GNU libc) stable release version 2.35.
```

<!-- source:en p70 unit:517 -->

### 9.28 Prise en charge du système Debian pour le fractionnement d'écran {#928-debian-system-support-for-screen-splitting}

<!-- source:en p70 unit:518 -->

L'écran du client est un écran fractionné physique avec une résolution de 3840x2160 divisé en 3840x720. La résolution de sortie sous-jacente doit être 3840x2160 pour éclairer l'écran, mais l'écran éclairé affiche seulement la partie 720, avec une autre résolution 1440 au bas que la souris peut faire défiler dans mais ne l'affiche pas.

<!-- source:en p70 unit:519 -->

Le dernier xserver a ajouté le support de rembourrage.

<!-- source:en p70 unit:520 -->

Méthode de configuration:

<!-- source:en p70 unit:521 -->

```text
+++ b/overlay/etc/X11/xorg.conf.d/20-modesetting.conf
@ -2,6 +2,9 @ Section "Device"
Identifier "Rockchip Graphics"
Driver "modesetting"

+ Option "VirtualSize" "LVDS-1:3840x720"
+ Option "Padding" "LVDS-1:0,1440,0,0"
```

<!-- source:en p71 unit:522 -->

/etc/X11/xorg.conf.d/20-modesetting.conf doit être modifié selon la méthode ci-dessus. VirtualSize est configuré pour la résolution que l'application veut voir, et Padding est configuré selon l'ordre des pixels coupés de haut en bas et de gauche à droite. Si le texte de l'écran n'est pas clair, l'ordre de padding peut être modifié en : gauche en haut à droite en bas Option "VirtualSize" "DSI-1:1920x316" Option "Padding" "DSI-1:0,00,764" La souris se déplace relativement et ne nécessite normalement pas de modifications particulières. S'il y a un ratio ou un décalage de position, vous pouvez essayer de passer à une souris logicielle (configuration de kernel dts pour supprimer la couche de souris, ou configurer SWcursor dans le conf de modelage de couche supérieure). Rechercher la suppression du curseur dans dts du noyau, similaire à:

<!-- source:en p71 unit:523 -->

```text
kernel/arch/arm64/boot/dts/rockchip# ag cursor
rk3566-evb2-lp4x-v10-linux.dts
12:     cursor-win-id = <ROCKCHIP_VOP2_CLUSTER0>;
```

<!-- source:en p71 unit:524 -->

Ou:

<!-- source:en p71 unit:525 -->

```text
--- a/overlay/etc/X11/xorg.conf.d/20-modesetting.conf
+++ b/overlay/etc/X11/xorg.conf.d/20-modesetting.conf
@@ -2,6 +2,8 @@ Section "Device"
     Identifier  "Rockchip Graphics"
     Driver      "modesetting"

+    Option      "SWcursor"       "TRUE"
```

<!-- source:en p71 unit:526 -->

### 9.29 Fonction d'écran de verrouillage de bureau Debian XFCE4 {#929-debian-xfce4-desktop-lock-screen-feature-ineffective}

<!-- source:en p71 unit:527 -->

La fonction de verrouillage du bureau XFCE dans le coin supérieur droit nécessite l'installation du paquet de verrouillage.

<!-- source:en p71 unit:528 -->

```text
sudo apt install -y light-locker
```

<!-- source:en p71 unit:529 -->

### 9.30 Compilation des problèmes Debian pour Ubuntu 24.04 sur PC {#930-compiling-debian-issues-for-ubuntu-2404-on-pc}

<!-- source:en p71 unit:530 -->

Si vous rencontrez des problèmes avec /sbin/ldconfig qui ne s'exécutent pas, cela peut être dû à une configuration incorrecte de l'environnement QEMU. Pour résoudre ce problème, veuillez remplacer le répertoire QEMU exécutable dans le répertoire de l'appareil/rockchip/common/tools/x86_64/qemu-aarch64-static, puis redémarrer votre système. Avant de faire le remplacement, assurez-vous que vous

<!-- source:en p72 unit:531 -->

ont sauvegardé les fichiers pertinents. Notez que, à partir de maintenant, les versions de QEMU après V8.1.1 ont des problèmes de compatibilité avec l'ancienne version de ldconfig. Pour plus de détails, voir le rapport de bogue officiel #2072564.

<!-- source:en p72 unit:532 -->

## 10. Logiciels et informations de licence libres tiers Debian {#10-debian-third-party-open-source-software-and-license-information}

<!-- source:en p72 unit:533 -->

Les informations Debian open source sont expliquées ici, se référer au site officiel de la loi

<!-- source:en p72 unit:534 -->

## 11. Références Debian {#11-debian-references}

<!-- source:en p72 unit:535 -->

Se référer aux paquets officiels stables de Debian

### Indice des liens sources {#source-link-index}

- [https://wiki.debian.org/LTS](https://wiki.debian.org/LTS)

- [https://salsa.debian.org/live-team/live-build](https://salsa.debian.org/live-team/live-build)

- [https://live-team.pages.debian.net/live-manual/](https://live-team.pages.debian.net/live-manual/)

- [https://packages.debian.org/buster/git-core](https://packages.debian.org/buster/git-core)

- [https://salsa.debian.org/live-team/live-build.git](https://salsa.debian.org/live-team/live-build.git)

- [https://salsa.debian.org/games-team/glmark2](https://salsa.debian.org/games-team/glmark2)

- [https://openbox.org/help/Contents#rc.xml](https://openbox.org/help/Contents#rc.xml)

- [https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/3463](https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/3463)

- [https://salsa.debian.org/public](https://salsa.debian.org/public)

- [https://baike.baidu.com/item/%E7%AA%97%E5%8F%A3%E7%AE%A1%E7%90%86%E5%99%A8](https://baike.baidu.com/item/%E7%AA%97%E5%8F%A3%E7%AE%A1%E7%90%86%E5%99%A8)

- [https://baike.baidu.com/item/X%20Window](https://baike.baidu.com/item/X%20Window)

- [https://baike.baidu.com/item/%E6%A1%8C%E9%9D%A2%E7%8E%AF%E5%A2%83](https://baike.baidu.com/item/%E6%A1%8C%E9%9D%A2%E7%8E%AF%E5%A2%83)

- [https://baike.baidu.com/item/KDE](https://baike.baidu.com/item/KDE)

- [https://baike.baidu.com/item/OpenGL](https://baike.baidu.com/item/OpenGL)

- [https://browserbench.org/ARES-6/](https://browserbench.org/ARES-6/)

- [https://web.basemark.com/](https://web.basemark.com/)

- [https://browserbench.org/JetStream/](https://browserbench.org/JetStream/)

- [https://browserbench.org/MotionMark1.2/](https://browserbench.org/MotionMark1.2/)

- [https://chromium.github.io/octane/](https://chromium.github.io/octane/)

- [https://browserbench.org/Speedometer2.1/](https://browserbench.org/Speedometer2.1/)

- [https://wiki.debian.org/PanfrostLima](https://wiki.debian.org/PanfrostLima)

- [https://wiki.debian.org/PulseAudio/](https://wiki.debian.org/PulseAudio/)

- [https://www.debian.org/security/](https://www.debian.org/security/)

- [https://wiki.debian.org/DebianReleases](https://wiki.debian.org/DebianReleases)

- [https://www.debian.org/doc/manuals/debian-faq/index.en.html](https://www.debian.org/doc/manuals/debian-faq/index.en.html)

- [https://launchpad.net/~canonical-server/+archive/ubuntu/server-backports](https://launchpad.net/~canonical-server/+archive/ubuntu/server-backports)

- [https://bugs.launchpad.net/ubuntu/+source/qemu/+bug/2072564](https://bugs.launchpad.net/ubuntu/+source/qemu/+bug/2072564)

- [https://www.debian.org/legal/](https://www.debian.org/legal/)

- [https://www.debian.org/doc/devel-manuals#debmake-doc](https://www.debian.org/doc/devel-manuals#debmake-doc)

- [https://packages.debian.org/stable/allpackages](https://packages.debian.org/stable/allpackages)

{% endraw %}
