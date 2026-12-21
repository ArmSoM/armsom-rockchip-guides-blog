---
title: 'Rockchip Android14 SDK: sources, construit, flashing et configuration'
description: 'Rockchip Android14 SDK: sources, construit, flashing et configuration'
excerpt: 'Rockchip Android14 SDK: sources, construit, flashing et configuration'
translation_key: 245-rockchip-android14-sdk
slug: 245-rockchip-android14-sdk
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

# Rockchip Android14 SDK: sources, construit, flashing et configuration

Source : Guide du développeur de Rockchip Android14.0 SDK, chinois RK-KF-YF-776 (58 pages) et anglais RK-KF-YF-777 (63 pages), tous deux V1.4.0. Le contenu technique chinois est la principale ligne; des informations et des conflits spécifiques à l'anglais sont notés à côté de celui-ci. Les énoncés de matériel/support source concernent les plateformes de développement de puces de roche, et non les tests ArmSoM. Les commandes sont conservées des exemples de documentation et n'ont pas été exécutées. Flashing, modifications de partition, fusion de programmation et de code de publication nécessitent un examen spécifique à la cible, des sauvegardes et une autorisation. Les liens historiques et les énoncés -lasters ne sont pas des vérifications de disponibilité actuelles.

## puces prises en charge {#supported-chips}

| Puce | Assistance | Sortie SDK |
| --- | --- | --- |
| RK3562 | Pris en charge | RKR1 |
| RK3568 | Pris en charge | RKR2 |
| RK3566 | Pris en charge | RKR2 |
| RK3326 | Pris en charge | RKR2 |
| PX30 | Pris en charge | RKR3 |
| RK3326-S | Pris en charge | RKR3 |
| PX30-S | Pris en charge | RKR3 |
| RK3588 | Pris en charge | RKR4 |
| RK3588S | Pris en charge | RKR4 |
| RK3399 | Pris en charge | RKR5 |

Les deux tableaux de support indiquent RK3326 comme RKR2, alors que la déclaration technique de l'historique des versions place RK3326/RK3326-S/PX30/PX30-S dans RKR3; l'incohérence est maintenue. RKR1 a ajouté RK3562, RKR2 RK3566/RK3568, RKR4 RK3588/RK3588S et RKR5 RK3399.

## Télécharger les sources SDK {#download-sdk-sources}

Initialisez le manifeste normal, ou le manifeste Express si vos permissions couvrent Express. Pour un miroir de serveur ajouter --mirror. repo est Google , l'enveloppeur Python autour de Git pour télécharger/manager des dépôts Android. Le contact technique Rockchip , peut fournir une archive initiale pour accélérer la caisse ; le décompresser, synchroniser localement, puis synchroniser la branche actuelle à distance.

```sh
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/manifests -b master -m Android14.xml
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/manifests -b master -m Android14_Express.xml
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/manifests -b master -m Android14.xml --mirror
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/manifests -b master -m Android14_Express.xml --mirror
```

```sh
git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo
mkdir Rockchip_Android14.0_SDK_RELEASE
cat Rockchip_Android14.0_SDK_RELEASE.tar.gz* | tar -zx -C Rockchip_Android14.0_SDK_RELEASE
cd Rockchip_Android14.0_SDK_RELEASE
.repo/repo/repo sync -l
.repo/repo/repo sync -c
```

## Serveur de repo propre: environnement et Gitolite {#own-repo-server-environment-and-gitolite}

Installez opensh-server pour la connexion à distance, git pour les dépôts et porte-clés pour la gestion des clés. L'adresse du serveur exemple est10.10.10.206. Créez un compte git dédié et connectez-vous comme il. La source exige que ses ~/.ssh/authorized_keys soient vides ou absents : ne pas effacer les touches d'accès d'un compte existant ; utilisez un nouveau compte dédié et examinez l'accès en premier. Copiez la clé publique de l'administrateur dans ~/YourName.pub, clone Gitolite, créez ~/bin, installez et créez l'administrateur. L'installation diffère selon la version Gitolite; consultez la documentation source correspondante.

```sh
sudo apt-get install openssh-server git keychain
sudo adduser --system --shell /bin/bash --group git
sudo passwd git
# Log in as git; copy the administrator public key to ~/YourName.pub
git clone https://github.com/sitaramc/gitolite.git
mkdir -p ~/bin
gitolite/install -to ~/bin
~/bin/gitolite setup -pk YourName.pub
```

Sur le client, clone gitolite-admin, copie chaque utilisateur , la clé publique dans keydir, puis éditer conf/gitolite.conf pour définir le groupe administrateur et lui accorder RW+ sur gitolite-admin.

```sh
git clone ssh://git@10.10.10.206/gitolite-admin.git
cp username.pub keydir/username.pub
vi conf/gitolite.conf
```

```text
@admin = admin1 admin2 admin3
repo gitolite-admin
    RW+ = @admin
```

## Créer le miroir du dépôt {#create-the-repository-mirror}

Serveur : connectez-vous comme git, téléchargez repo dans la racine de travail, créez/entrez RK_Android14_mirror, initialisez le miroir, puis générez les permissions du groupe de dépôt. Client : copiez android_u.conf dans gitolite-admin/conf/, ajoutez les permissions utilisateur/admin, incluez-le depuis gitolite.conf et enregistrez votre propre dépôt de manifeste. Chinese utilise @android_u et android_u.conf; l'anglais a plutôt @android_t dans sa commande sed et appelle le fichier copié android_r.conf. Ce sont des conflits de sources, pas des noms interchangeables.

```sh
git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo
mkdir RK_Android14_mirror
cd RK_Android14_mirror
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/manifests -b master -m Android14.xml --mirror
.repo/repo/repo list -n > android_u.conf
sed -i 's/^/@android_u = RK_Android14_mirror\/&/g' android_u.conf
```

```text
# conf/android_u.conf
@usergroup = user1 user2 user3
repo @android_u
    R = @usergroup
    RW+ = @admin

# conf/gitolite.conf
include "android_u.conf"

# additional source example in conf/android_u.conf
@android_u = Android_T/manifests_xxx
```

## Publier votre manifeste {#publish-your-manifest}

Sur un client, clonez les nouveaux et originaux dépôts de manifeste; copiez les fichiers de manifeste originaux dans manifests_xxx, inspectez l'état git, commit localement et push master. Puis créez Android14 et initialisez repo en utilisant votre propre lien serveur à partager avec vos collègues. Les exemples de sources mélangent Android_T, Android_u et Android_U, et la commande copie après cd manifests_xxx utilise des chemins qui doivent être vérifiés par rapport au répertoire de travail réel. Préserver des sous-répertoires tels que include/; la copie *.xml montrée seule ne les reproduit pas. Les exemples suivants sont des exemples sources, et non des commandes exécutées dans cette tâche.

```sh
git clone ssh://git@10.10.10.206/Android_u/manifests_xxx.git
git clone ssh://git@10.10.10.206/Android_U/manifests.git
cd manifests_xxx
cp -rf manifests/*.xml manifests_xxx/
git status
```

```text
Android14.xml
Android14_Express.xml
default.xml
include/rk3562_repository.xml
include/rk_checkout_from_aosp.xml
include/rk_modules_repository.xml
remote.xml
remove_u.xml
remove_unused.xml
```

```sh
git add -A
git commit -m "init xxx"
git push origin master:master
git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo
mkdir Android14
cd Android14
~/repo/repo init -u ssh://git@10.10.10.206/Android_U/manifests_xxx.git -m Android14.xml
```

## Les branches et les changements de code {#own-branches-and-code-changes}

La plupart des dépôts utilisent toujours les branches par défaut de RK. Pour en changer un, entrez son répertoire (kernel-6.1 ici), créez xxx_branch à partir de distants/m/master et poussez-le vers distant rk29 (Tab peut compléter le nom distant). Dans .repo/manifests, recherchez le noyau pour localiser son projet XML et remplacer sa révision par xxx_branch. Commettez/poussez le manifeste afin que les collègues synchronisent votre branche, puis procédez à des changements de produit sur cette branche et appuyez directement sur xxx_branch. Le chemin du noyau diff=s et la balise android-1s.0 sont des hypothèses historiques originales, non corrigées.

```sh
cd kernel-6.1
git checkout remotes/m/master -b xxx_branch
git push rk29 xxx_branch:xxx_branch
cd .repo/manifests
```

```diff
--- a/include/rk_modules_repository.xml
+++ b/include/rk_modules_repository.xml
@@ -10,7 +10,7 @@
<project path="hardware/rockchip/libgraphicpolicy"
name="rk/hardware/rk29/libgraphicpolicy" remote="rk"
revision="refs/tags/android-1s.0-mid-rkr1" />
<project path="hardware/rockchip/libhwjpeg" name="rk/hardware/rk29/libhwjpeg"
remote="rk" revision="refs/tags/android-14.0-mid-rkr1"/>
<project path="u-boot" name="rk/u-boot" remote="rk"
revision="refs/tags/android-14.0-mid-rkr1"/>
- <project path="kernel" name="rk/kernel" remote="rk29"
revision="refs/tags/android-14.0-mid-rkr1"/>
+ <project path="kernel" name="rk/kernel" remote="rk29" revision="xxx_branch"/>
<project path="bootable/recovery/rkupdate"
name="platform/bootable/recovery/rk_update" remote="rk"
revision="refs/tags/android-14.0-mid-rkr1"/>
<project path="bootable/recovery/rkutility"
name="platform/bootable/recovery/rk_utility" remote="rk"
revision="refs/tags/android-14.0-mid-rkr1"/>
```

```sh
git add include/rk_modules_repository.xml
git commit -m "change kernel branch on xxx_branch"
git push origin default:master
```

## Synchroniser les mises à jour RK {#synchronize-rk-updates}

Synchronisez d'abord le miroir sur le serveur. Sur le client, obtenir les manifestes originaux de RK , et les comparer avec manifests_xxx, fusionnant les mises à jour des balises et les ajouts/suppressions de dépôt. Examiner et pousser les manifestes qui en résultent; identifier les dépôts locaux. Dans chacun d'eux, inspectez la branche distante, créez une branche locale depuis votre télécommande, inspectez les balises RK, fusionnez la version prévue, résolvez tous les conflits, puis poussez vers votre branche de produit. Répéter pour chaque dépôt branché. L'échantillon nomme Android10/11 et déclare android-14.0-mid-rkr1 --latest - à ce moment-là ; cela ne remplace pas la portée de la version RKR5. La commande des télécommandes/m/xxx_branch affichée diffère de la commande des télécommandes/m/master : vérifier les réfs disponibles avant utilisation. Les sources du noyau6.1 vivent dans le noyau6.1/.

```sh
cd RK_Android14_mirror
.repo/repo/repo sync -c
git clone //10.10.10.206/wlq/test/manifests.git
```

```text
wlq@wlq:~/home1/test2/kernel-6.1$ git branch -av
* android-11.0-mid-rkr7 0bde59fad73a ARM: configs: rockchip_defconfig enable
ION_CMA_HEAP
xxx_branch 0bde59fad73a ARM: configs: rockchip_defconfig enable
ION_CMA_HEAP
remotes/m/master -> rk29/xxx_branch
remotes/rk29/xxx_branch 0bde59fad73a ARM: configs: rockchip_defconfig enable
ION_CMA_HEAP
```

```sh
git checkout remotes/m/xxx_branch -b local_xxx_branch
```

```text
wlq@wlq:~/home1/test2/kernel$ git tag | grep rkr
android-10.0-mid-rkr1
android-10.0-mid-rkr10
android-10.0-mid-rkr11
android-10.0-mid-rkr13
android-10.0-mid-rkr2
android-10.0-mid-rkr3
android-10.0-mid-rkr4
android-10.0-mid-rkr5
android-10.0-mid-rkr6
android-10.0-mid-rkr7
android-10.0-mid-rkr8
android-10.0-mid-rkr9
android-11.0-ebook-rkr1
android-11.0-ebook-rkr2
android-11.0-ebook-rkr3
android-11.0-ebook-rkr4
android-11.0-ebook-rkr5
android-11.0-ebook-rkr6
android-11.0-mid-rkr1
android-11.0-mid-rkr2
android-11.0-mid-rkr3
android-11.0-mid-rkr4
android-11.0-mid-rkr4.1
android-11.0-mid-rkr5
android-11.0-mid-rkr6
android-11.0-mid-rkr7
android-11.0-mid-rkr7-prev
android-11.0-mid-rkr8
android-14.0-mid-rkr1
```

```sh
git merge android-14.0-mid-rkr1
# Resolve any conflicts before pushing
git push rk29 local_xxx_branch:xxx_branch
```

## Objectifs du déjeuner {#lunch-targets}

Toutes les cibles ci-dessous sont Android14, GKI-activé par défaut et 64-bit-seulement. utilisateur est pour la production, userdebug pour le développement/débogage sauf lorsque la description source contredit le suffixe cible. GO/2GB et les notes matérielles sont conservées par rangée plutôt que déduites du nom.

| Objectif | Puce | Matériel/configuration | Objectif de construction |
| --- | --- | --- | --- |
| Utilisateur rk3588_u | RK3588 | Conseil du développement | Production/utilisateur |
| rk3588_u-userdebug | RK3588 | Conseil du développement | Développement/userdebug |
| Utilisateur rk3588s_u | RK3588S | Conseil du développement | Production/utilisateur |
| rk3588s_u-userdebug | RK3588S | Conseil du développement | Développement/userdebug |
| Utilisateur rk3562_u | RK3562 | Conseil du développement | Production/utilisateur |
| rk3562_u-userdebug | RK3562 | Conseil du développement | Développement/userdebug |
| Utilisateur rk3562_ugo | RK3562 | 2GB, GO activé | Production/utilisateur |
| rk3562_ugo-userdebug | RK3562 | 2GB, GO activé | Développement/userdebug |
| Utilisateur rk3566_ugo | RK3566 | 2GB, GO activé | Production/utilisateur |
| rk3566_ugo-userdebug | RK3566 | 2GB, GO activé | Développement/userdebug |
| Utilisateur rk3566_u | RK3566 | Conseil du développement | Production/utilisateur |
| rk3566_u-userdebug | RK3566 | Conseil du développement | Développement/userdebug |
| Utilisateur rk3568_u | RK3568 | Conseil du développement | Production/utilisateur |
| rk3568_u-userdebug | RK3568 | Conseil du développement | Développement/userdebug |
| rk3326_ugo-userdebug | RK3326/RK3326-S | Conseil du développement | Développement/userdebug |
| Utilisateur rk3326_ugo | RK3326/RK3326-S | 2GB, GO activé | Production/utilisateur |
| rk3326_u-userdebug | RK3326/RK3326-S | Conseil du développement | Développement/userdebug |
| Utilisateur rk3326_u | RK3326/RK3326-S | Conseil de développement; GO activé dans le CN | Production/utilisateur |
| PX30_u-userdebug | PX30/PX30-S | Conseil du développement | Le CN dit utilisateur/production; EN dit utilisateurdebug/développement |
| Utilisateur PX30_u | PX30/PX30-S | Conseil du développement | Production/utilisateur |
| rk3399_u-userdebug | RK3399 | CN: Conseil industriel et excavateur; EN:Conseil de développement | CN:utilisateur/production; EN:utilisateurdebug/développement |
| Utilisateur rk3399_u | RK3399 | CN:conseil industriel et excavateur; EN:conseil de développement | Production/utilisateur |

Pour rk3326_ugo-userdebug, EN spécifie en outre 2GB et GO activés alors que CN ne décrit que l'EVB; pour rk3326_u-user, EN omet la déclaration compatible avec le CN GO. La prose matérielle de EN PX30 dit X30, bien que sa colonne de puce indique PX30. Ces différences ne sont pas silencieusement unifiées.

## Construction d ' un commandement unique {#one-command-build}

Réglez l'environnement et choisissez la plateforme avant de construire. Le CN utilise rk3588_u-userdebug; EN montre l'ancien rk3588_t-userdebug, conservé comme une version incorrecte.

```sh
source build/envsetup.sh
lunch rk3588_u-userdebug
./build.sh -UKAup
```

| Option | Signification |
| --- | --- |
| -U | Construire U-Boot |
| -C | Construire le noyau avec Clang |
| -K | Construire le noyau |
| -A | Construire Android |
| -p | IMAGE |
| -o | Construire le paquet OTA |
| -u | Construire update.img |
| -v | Variante utilisateur/utilisateurdebug Android |
| -d | Nom du DTS de noyau |
| -V | Construisez la version |
| -J | Construire des emplois |

## Commandes de construction de plate-forme {#platform-build-commands}

Chaque cellule Android est précédée de build/envsetup.sh;lunch dans la table source (la configuration du shell réelle ci-dessus utilise source). Les invocations normales d'un seul commandement/du noyau/U-Boot sont ./build.sh -AUCKu, ./build.sh -K et ./build.sh -U. RK3399 utilise ./make.sh rk3399 pour U-Boot. EN inclut également les lignes RK3588 et RK3588S absentes de la table de synthèse des commandes du CN.

| Puce | Tapez | Référence | Objectif du déjeuner | Construction complète | Noyau | U-Boot |
| --- | --- | --- | --- | --- | --- | --- |
| RK3588 | EVB (ajout EN) | rk3588-evb1-lp4-v10 | rk3588_u-userdebug | ./build.sh - AUCKU | ./build.sh -K | ./build.sh -U |
| RK3588S | Comprimé (ajout EN) | Comprimé | rk3588s_u-userdebug | ./build.sh - AUCKU | ./build.sh -K | ./build.sh -U |
| RK3562 | Conseil du développement | rk3562-evb1-lp4x-v10 | rk3562_u-userdebug | ./build.sh - AUCKU | ./build.sh -K | ./build.sh -U |
| RK3562 | Comprimé | Prototype | rk3562_ugo-userdebug | ./build.sh - AUCKU | ./build.sh -K | ./build.sh -U |
| RK3566 | Comprimé | Prototype | rk3566_ugo-userdebug | ./build.sh - AUCKU | ./build.sh -K | ./build.sh -U |
| RK3566 | Conseil du développement | EVB2-LP4X-V10 | rk3566_u-userdebug | ./build.sh - AUCKU | ./build.sh -K | ./build.sh -U |
| RK3568 | Conseil du développement | EVB1-DDR4-V10 | rk3568_u-userdebug | ./build.sh - AUCKU | ./build.sh -K | ./build.sh -U |
| RK3326/RK3326-S | Conseil du développement | EVB-V12 | rk3326_u-userdebug | ./build.sh - AUCKU | ./build.sh -K | ./build.sh -U |
| RK3326/RK3326-S | Prototype | Comprimé | rk3326_ugo-userdebug | ./build.sh - AUCKU | ./build.sh -K | ./build.sh -U |
| PX30/PX30-S | Conseil du développement | MINI EVB | PX30_u-userdebug | ./build.sh - AUCKU | ./build.sh -K | ./build.sh -U |
| RK3399 | BVE industrielle | rk3399-evb-ind-lpddr4-v13-android-avb | rk3399_u-userdebug | ./build.sh - AUCKU | ./build.sh -K | ./make.sh rk3399 |
| RK3399 | Excavateur | rk3399-sapphire-excavator-edp-avb | rk3399_u-userdebug | ./build.sh -AUCKu -d rk3399-sapphire-excavator-edp-avb | ./build.sh -K -d rk3399-sapphire-excavator-edp-avb | ./make.sh rk3399 |

## Constructions GKI et non GKI {#gki-and-non-gki-builds}

Le CN indique que RK3566/RK3568/RK3562 SDK par défaut est GKI et A/B; EN ne nomme que RK3562 dans ce paragraphe, bien que sa table de déjeuner permette GKI pour plus de puces. Définissez BOARD_BUILD_GKI=false pour désactiver GKI et automatiquement A/B; exemple patch suit. Les procédures GKI noyau/KO sont en RKDocs/android/Rockchip_Developer_Guide_Android14_GKI_CN.pdf.

```diff
wlq@sys2206:~/b0_A14_bringup/device/rockchip/rk3562$ git diff
diff --git a/rk3562_u/BoardConfig.mk b/rk3562_u/BoardConfig.mk
index dc9cc50..a6657dd 100644
--- a/rk3562_u/BoardConfig.mk
+++ b/rk3562_u/BoardConfig.mk
@@ -16,7 +16,7 @@
BUILD_WITH_GO_OPT := true
PRODUCT_KERNEL_DTS := rk3562-rk817-tablet-v10
CAMERA_SUPPORT_AUTOFOCUS := true
-BOARD_BUILD_GKI := true
+BOARD_BUILD_GKI := false
include device/rockchip/rk3562/BoardConfig.mk
DEVICE_IS_64BIT_ONLY := true
```

Les dispositions suivantes ne s'appliquent qu'aux non-GKI. Android14 kernel.img/resource.img sont à l'intérieur de boot.img et ne doivent pas être clignotés séparément. ./build.sh -AK reconstruise le noyau et Android; flash rockdev boot.img, mais la reconstruction Android est lente. Pour une compilation uniquement au noyau, remplacer kernel.img/resource.img dans un ancien boot.img correspondant. La prose RK3562 pointe vers Image-rk3562_u/boot.img, mais la commande source utilise Image-rk3562_t/boot.img; vérifier l'image/DTS de base réelle. Flashez le kernel-6.1/boot.img résultant pour démarrer après avoir importé parameter.txt, en évitant un mauvais décalage.

```sh
cd kernel-6.1
export PATH=../prebuilts/clang/host/linux-x86/clang-r487747c/bin:$PATH
alias msk='make CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 LLVM_IAS=1'
msk ARCH=arm64 rockchip_defconfig android-14.config rk356x.config && msk ARCH=arm64 BOOT_IMG=../rockdev/Image-rk3562_t/boot.img rk3562-evb1-lp4x-v10.img -j32
```

## Outils clignotants et fichiers de sortie {#flashing-tools-and-output-files}

![Interface source clignotant-outil](/docs/rockchip-android14-sdk/images/flash-tool-en.webp)

Interface source clignotant-outil - Figure source originale; page 18 (EN) PDF.

Android14 nécessite DriverAssistant V5.1.1. La source liste les Windows AndroidTool_Release_v3.28 et Linux_Upgrade_Tool_v2.30 et conseille de garder les outils synchronisés; ce sont des versions de documents, pas vérifiées versions actuelles. Une compilation complète génère le premier arbre ci-dessous; clignote le sous-ensemble dans le deuxième arbre, ou clignote update.img comme un paquet complet.

```text
RKTools/windows/AndroidTool/AndroidTool_Release_v3.28
RKTools/linux/Linux_Upgrade_Tool/Linux_Upgrade_Tool_v2.30
```

```text
rockdev/Image-rk3562_u/
├── boot-debug.img
├── boot.img
├── config.cfg
├── dtbo.img
├── MiniLoaderAll.bin
├── misc.img
├── parameter.txt
├── pcba_small_misc.img
├── pcba_whole_misc.img
├── recovery.img
├── resource.img
├── super.img
├── uboot.img
├── update.img
└── vbmeta.img
```

```text
rockdev/Image-rk3562_u/
├── boot.img
├── dtbo.img
├── MiniLoaderAll.bin
├── misc.img
├── parameter.txt
├── recovery.img
├── super.img
├── uboot.img
└── vbmeta.img
```

| Fichier | Signification |
| --- | --- |
| boot.img | disque dur, noyau, DTB |
| boot-debug.img | Permet des opérations racine sur le firmware utilisateur |
| dtbo.img | Couvertures de l'arbre de périphérique; voir la section DTBO |
| config.cfg | Importer dans l'outil flash pour afficher les éléments sélectionnés |
| MiniLoaderAll.bin | Chargeur de première étape |
| misc.img | drapeaux de démarrage de la récupération-wipe; entre la récupération après programmation |
| parameter.txt | Informations sur la partition |
| pcba_small_misc.img | Drapeaux PCBA; entre en mode PCBA simplifié |
| pcba_whole_misc.img | Drapeaux PCBA; entre en mode PCBA complet |
| recovery.img | ramdisk, noyau, DTB |
| super.img | NC:odm/product/vendor/system/system_ext; EN listes uniquement odm/vendor/system |
| trust.img | BL31/BL32; non généré ou clignoté sur RK3566/RK3568 |
| uboot.img | firmware U-Boot |
| vbmeta.img | métadonnées de vérification AVB |
| update.img | Ensemble complet d'images nécessaires pour clignoter |

La source indique que les produits certifiés GMS/EDLA Android14 doivent utiliser GKI; voir RKDocs/android/Rockchip_Developer_Guide_Android14_GKI_CN.pdf. Voici la source de l'énoncé de certification historique.

## partitions dynamiques, démarrage rapide et GSI {#dynamic-partitions-fastbootd-and-gsi}

Les nouveaux appareils de génération R utilisent des partitions dynamiques, remplaçant les partitions physiques distinctes/vendor/odm/product/system_ext; flash super.img. Pour flasher les images logiques individuellement de out/, utilisez fastbootd avec adb/fastboot suffisamment courant. Les outils d'accueil SDK sont RKTools/linux/Linux_adb_fastboot (Linux_x86) et RKTools/windows/adb_fastboot (Windows_x86). fastbootd affiche les informations de l'appareil; pour les partitions non dynamiques, entrez plutôt le chargeur de démarrage.

```sh
adb reboot fastboot
fastboot flash vendor vendor.img
fastboot flash system system.img
fastboot flash odm odm.img

# Non-dynamic partitions
adb reboot bootloader
```

![écran de périphérique fastbootd](/docs/rockchip-android14-sdk/images/fastbootd-en.webp)

écran de périphérique fastbootd - Figure source originale; PDF page 20 (EN).

GSI workflow: déverrouillez le périphérique si nécessaire, entrez fastbootd, flash GSI system.img plus le firmware misc.img, puis la récupération effectue une réinitialisation en usine. Déverrouillage, mise en clignotant et suppression optionnelle du produit peut détruire les données; sauvegarder d'abord et vérifier la cible. Les clients qui ont programmé une clé publique AVB doivent suivre le document de déverrouillage correspondant, sans supposer que la commande générique s'applique. Si l'espace est insuffisant, la source supprime en option la partition logique du produit avant que GSI ne clignote.

```sh
adb reboot bootloader
fastboot oem at-unlock-vboot
fastboot flash misc misc.img
fastboot reboot fastboot
# Optional; deletes the logical product partition
fastboot delete-logical-partition product
fastboot flash system system.img
fastboot reboot
```

DSU (Dynamic System Updates) est une autre méthode GSI prise en charge par la source, activée par défaut sur la plateforme Rockchip décrite. Il consomme une mémoire substantielle, donc la source conseille contre les appareils avec un DVD de 1 Go ou moins. Référence:https://source.android.com/devices/tech/ota/dynamic-system-updates. VTS a besoin de plus de la boot-debug.img compilée dans le démarrage; CTS-ON-GSI ne le fait pas. Pour tester l'utilisation de Google , GSI officiel se terminant par -signé.

## DTBO {#dtbo}

Android10+ prend en charge les superpositions de l'arbre de périphérique; flash dtbo.img pour la compatibilité entre les produits. Trouver/préciser PRODUCT_DTBO_TEMPLATE, puis ajouter/changer des nœuds. DTS doit contenir des alias ou des défauts de superposition. Le chemin d'échantillonnage source sort rk388; CN nomme rk3588_u alors qu'EN désigne rk3588_t. Préservez ces écarts de source et sélectionnez le modèle de produit réel.

```text
get_build_var PRODUCT_DTBO_TEMPLATE
# Source example
PRODUCT_DTBO_TEMPLATE := $(LOCAL_PATH)/dt-overlay.in
# CN illustrative path: device/rockchip/rk388/rk3588_u/dt-overlay.in
```

```dts
/dts-v1/;
/plugin/;
&chosen {
bootargs_ext = "androidboot.boot_devices=${_boot_device}";
};
&firmware_android {
vbmeta {
status = "disabled";
};
fstab {
status = "disabled";
};
};
&reboot_mode {
mode-bootloader = <0x5242C309>;
mode-charge = <0x5242C30B>;
mode-fastboot = <0x5242C303>;
mode-loader = <0x5242C301>;
mode-normal = <0x5242C300>;
mode-recovery = <0x5242C303>;
};
```

## paramètres de fstab et partition {#fstab-and-partition-parameters}

Trouver/préciser PRODUCT_FSTAB_TEMPLATE, puis éditer les montages de partition, swap_zram ou le système de fichiers de données. Android14 peut générer parameter.txt à partir d'un modèle/configuration; sans modèle configuré, il recherche le parameter.txt fourni. Pour contourner la génération, ajoutez parameter.txt au répertoire des périphériques de produits, par exemple device/rockchip/rk3326/rk3326_u/parameter.txt.

```text
get_build_var PRODUCT_FSTAB_TEMPLATE
PRODUCT_FSTAB_TEMPLATE := device/rockchip/common/scripts/fstab_tools/fstab.in
get_build_var PRODUCT_PARAMETER_TEMPLATE
PRODUCT_PARAMETER_TEMPLATE := device/rockchip/common/scripts/parameter_tools/parameter.in
BOARD_SUPER_PARTITION_SIZE := 2688548864
BOARD_DTBOIMG_PARTITION_SIZE := xxxx
BOARD_BOOTIMAGE_PARTITION_SIZE := xxxxx
BOARD_CACHEIMAGE_PARTITION_SIZE := xxxx
```

L'exemple de génération de paramètres autonomes suit. Pour une mise à niveau OTA de grande version, conservez la version précédente parameter.txt comme l'indique la source. Les tailles de placettes ci-dessus doivent être remplacées par des valeurs cibles révisées.

```sh
parameter_tools --input device/rockchip/common/scripts/parameter_tools/parameter.in --firmware-version 14.0 --machine-model rk3326 --manufacturer rockchip --machine rk3326_u --partition-list uboot_a:4096K,trust_a:4M,misc:4M,dtbo_a:4M,vbmeta_a:4M,boot_a:33554432,backup:300M,security:4M,cache:300M,metadata:4096,frp:512K,super:2G --output parameter_new.txt
```

Pour ajouter une partition, définissez BOARD_WITH_SPECIAL_PARTITIONS dans le produit BoardConfig.mk (par exemple baseparameter:1M, logo:16M), puis ajoutez-la dans RebuildParameter.mk.

```diff
device/rockchip/rk356x/rk3566_u/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -494,4 +494,11 @@ ifeq ($(strip $(BOARD_TWRP_ENABLE)), true)
+BOARD_WITH_SPECIAL_PARTITIONS := baseparameter:1M
```

```diff
device/rockchip/common/build/rockchip/RebuildParameter.mk
+ifneq ($(strip $(BOARD_WITH_SPECIAL_PARTITIONS)), )
+partition_list := $(partition_list),$(BOARD_WITH_SPECIAL_PARTITIONS)
+endif
```

## Ajouter une cible de déjeuner produit {#add-a-product-lunch-target}

Pour rk3562_new_u, ajoutez son makefile et les choix utilisateur/utilisateurdebug à device/rockchip/rk3562/AndroidProducts.mk. Créez un appareil/rockchip/rk3562/rk3562_new_u en copieant le produit rk3562_u existant, puis remplacez toutes les occurrences rk3562_u dans le nouveau répertoire par rk3562_new_u.

```diff
--- a/AndroidProducts.mk
+++ b/AndroidProducts.mk
@@ -17,10 +17,14 @@
PRODUCT_MAKEFILES := \
$(LOCAL_DIR)/rk3562_u/rk3562_u.mk \
+ $(LOCAL_DIR)/rk3562_new_u/rk3562_new_u.mk \
COMMON_LUNCH_CHOICES := \
rk3562_u-userdebug \
rk3562_u-user \
+ rk3562_new_u-userdebug \
+ rk3562_new_u-user \
```

## Références DTS de produits {#product-dts-references}

Choisissez une référence DTS selon la topologie puce, PMIC et matériel. Ce tableau de référence comprend RK3528 même si le tableau de support SDK ci-dessus ne l'énumère pas; une ligne de référence n'est pas une nouvelle revendication de support. La ligne de référence matérielle unique du RK3588-PMIC est rk3588-evb7-v11 dans le CN, mais rk3588-evb4-lp7-v10 dans la EN; les deux sont conservés. Notez également que le DTS industriel RK3399 ci-dessous omet v13 alors que la table de construction l'inclut.

| SoC | PMIC | Tapez | Modèle | DTS |
| --- | --- | --- | --- | --- |
| RK3588 | Double PICM:RK806 ×2 | Conseil du développement | RK3588 EVB1 | rk3588-evb1-lp4-v10 |
| RK3588 | PMIC unique:RK806+RK860 | Conseil du développement | Conception de référence matérielle RK3588 | CE:R12-92-FR-C |
| RK3588S | Double PICM:RK806 ×2 | Conseil du développement | RK3588S EVB1 | rk3588s-evb1-lp4x-v10 |
| RK3588S | PMIC unique:RK806+RK860 | Comprimé | Conception de référence du matériel de tablette | rk3588s-tablet-v11 |
| RK3588S | Double PICM:RK806 ×2 | Comprimé | Prototype | rk3588s-tablet-v10 |
| RK3588 | Un seul PICI:RK860 | Case BVB | RK3588_NVR_DEMO1_LP4X | rk3588-nvr-demo-v10-androïde |
| RK3566 | RK817 | Comprimé | Prototype | Tableau rk3566-rk817 |
| RK3566 | RK809 | Conseil du développement | RK3566 EVB2 | rk3566-evb2-lp4x-v10 |
| RK3566 | Discret | Conseil du développement | RK3566 BOX DEMO | rk3566-box-demo-v10 |
| RK3568 | RK809 | Conseil du développement | RK3568 EVB1 | rk3568-evb1-ddr4-v10 |
| RK3562 | RK817 | Conseil du développement | RK3562 EVB1 | rk3562-evb1-lp4x-v10 |
| RK3562 | RK809 | Conseil du développement | RK3562 EVB2 | rk3562-evb2-ddr4-v10 |
| RK3562 | RK817 | Comprimé | Prototype | rk3562-rk817-tablet-v10 |
| RK3528 | Discret | BOX | RK3528 EVB1 | rk3528-evb1-ddr4-v10 |
| RK3326 | RK817 | Conseil du développement | EVB | rk3326-evb-lp3-v10-avb |
| PX30 | RK809 | Conseil du développement | EVB | Les données sont disponibles sur le site Web de l'OMPI. |
| RK3326 | RK817 | Comprimé | Prototype | rk3326-863-lp3-v10-rkisp1 |
| RK3326 | RK809 | Voix de l'IA | EVB | rk3326-evb-ai-va-v12 |
| RK3399 | RK808 | Conseil du développement | Excavateur | rk3399-sapphire-excavator-edp-avb |
| RK3399 | RK809 | Conseil du développement | Conseil industriel | rk3399-evb-ind-lpddr4-android-avb |

## Notifications par lots {#patch-notifications}

Les correctifs importants sont publiés à https://redmine.rock-chips.com/projects/rockchip_patch/issues. Pour vous abonner, connectez-vous à l'aide d'un compte Redmine enregistré par Rockchip, ouvrez Mon compte, définissez des notifications par courriel pour toutes les notifications de projets sélectionnés, sélectionnez le projet de sortie de patch et Enregistrer. Les notifications arrivent ensuite à l'e-mail enregistré lorsque les correctifs sont publiés. Aucun abonnement ou changement de compte externe n'a été effectué ici.

![Ouvrir mon compte](/docs/rockchip-android14-sdk/images/redmine-account-en.webp)

Ouvrir mon compte - Figure source originale; PDF page 26 (EN).

![Sélectionner le champ de notification](/docs/rockchip-android14-sdk/images/redmine-notifications-en.webp)

Sélectionnez la portée de la notification - Figure source originale; PDF page 26 (EN).

![Sélectionnez le projet patch et enregistrez](/docs/rockchip-android14-sdk/images/redmine-project-en.webp)

Sélectionnez le projet patch et enregistrez - Chiffre source original; PDF page 27 (EN).

## Documentation et soutien périphérique {#documentation-and-peripheral-support}

La source fournit https://redmine.rockchip.com.cn/projects/fae/documents pour les listes de support de DDR/EMMC/NAND FLASH/WIFI/3G/CAMERA mises à jour en permanence. Les documents d'outil IQ de caméra et les documents SDK RKNN2 sont situés ci-dessous. L'arborescence RKDocs enregistre la documentation envoyée avec ce SDK; les noms de fichiers/suffixes de langue sont des identifiants sources, et non des revendications selon lesquelles un fichier anglais a été utilisé pour traduire cet article.

```text
external/camera_engine_rkaiq/rkisp2x_tuner/doc/
├── Rockchip_Color_Optimization_Guide_ISP2x_CN_v2.0.0.pdf
├── Rockchip_IQ_Tools_Guide_ISP2x_CN_v2.0.0.pdf
└── Rockchip_Tuning_Guide_ISP21_CN_v2.0.0.pdf
```

```text
hardware/rockchip/rknn-toolkit2/doc/
```

```text
RKDocs/
├── android
│ ├── Android11 异显开发说明.zip
│ ├── audio
│ │ └── Rockchip_Developer_Guide_Android_Multi_Audio_CN.pdf
│ ├── bt
│ │ └── Rockchip_Introduction_Android9.0_BT_Configuration_CN.pdf
│ ├── patches
│ │ └── root
│ │ ├── android11_root.pdf
│ │ └── RootChecker.apk
│ ├── Rockchip_Android14_GKI_Developer_Guide_CN.pdf
│ ├── Rockchip_Android14_SDK_Developer_Guide_CN.pdf
│ ├── Rockchip_Android14_SDK_Developer_Guide_EN.pdf
│ ├── Rockchip_Android_Remote_key_Provisioning_Guide.pdf
│ ├── Rockchip_Developer_Guide_Android11_Optimization_CN.pdf
│ ├── Rockchip_Developer_Guide_Android_AB_System_Upgrading_CN.pdf
│ ├── Rockchip_Developer_Guide_Android_Recovery_CN.pdf
│ ├── Rockchip_Developer_Guide_Android_SELinux(Sepolicy)CN.pdf
│ ├── Rockchip_Developer_Guide_PCBA_Test_Tool_V1.3_CN&EN.pdf
│ ├── Rockchip_Firmware_Upgrade_Failed_Analyze_Method_CN.pdf
│ ├── Rockchip_Introduction_Android_Application_Preinstallation_CN&EN.pdf
│ ├── Rockchip_Introduction_Android_Boot_Video_CN.pdf
│ ├── Rockchip_Introduction_Android_BOX_Display_Framework_Configuration_CN.pdf
│ ├── Rockchip_Introduction_Android_Factory_Reset_Protection_CN&EN.pdf
│ ├── Rockchip_Introduction_Android_Log_System.pdf
│ ├── Rockchip_Introduction_Android_Performance_Mode_CN&EN.pdf
│ ├──Rockchip_Introduction_Android_Power_On_Off_Animation_and_Tone_Customization_CN&EN.pdf
│ ├── Rockchip_Introduction_Android_Samba_CN.pdf
│ ├── Rockchip_Introduction_Android_Widevine_Project_Start_Preparation_CN.pdf
│ ├── Rockchip_Introduction_Box_Media_Application_CN&EN.pdf
│ ├── Rockchip-Parameter-File-Format-Version1.4-CN.pdf
│ ├── Rockchip_User_Guide_Android_GMS_Configuration_CN.pdf
│ ├── Rockchip_User_Guide_Android_GMS_Configuration_EN.pdf
│ ├── Rockchip_User_Guide_Box_FactoryTestTool_V3.0_CN.pdf
│ ├── Rockchip_User_Guide_Dr.G_CN&EN.pdf
│ ├── Rockchip_User_Guide_Magisk_Installation_EN.pdf
│ ├── video
│ │ └── Rockchip_Android_Multimedia_FAQ_CN.pdf
│ └── wifi
│ ├── Rockchip_Introduction_REALTEK_WIFI_Driver_Porting_CN&EN.pdf
│ └── Rockchip_Introduction_WIFI_Configuration_CN&EN.pdf
└── common
├── Audio
│ ├── Rockchip_Developer_Guide_Android_EQ_DRC_CN.pdf
│ ├── Rockchip_Developer_Guide_Android_Multi_Audio_CN.pdf
│ ├──Rockchip_Developer_Guide_Audio_Call_3A_Algorithm_Integration_and_Parameter_Debugging_CN.pdf
│ ├── Rockchip_Developer_Guide_Audio_CN.pdf
│ └── Rockchip_Developer_Guide_RK817_RK809_Codec_CN.pdf
├── camera
│ ├── common
│ │ └── Camera_External_FAQ_v1.0 .pdf
│ ├── HAL1
│ │ ├── README_CN.txt
│ │ ├── README_EN.txt
│ │ ├── RK312x_Camera_User_Manual_v1.4(3288&3368).pdf
│ │ ├── RK_ISP10_Camera_User_Manual_v2.3.pdf
│ │ ├── RKISPV1_Camera_Module_AVL_v1.7.pdf
│ │ ├── Rockchip_Camera_AVL_v2.0_Package_20180515.7z
│ │ ├── Rockchip_Introduction_RKISPV1_Camera_Driver_Debugging_Method_CN.pdf
│ │ ├── Rockchip_Introduction_RKISPV1_Camera_FAQ_CN.pdf
│ │ ├── Rockchip SOFIA 3G-R_PMB8018(x3_C3230RK)Camera_Module_AVL_v1.6_20160226.pdf
│ │ └── Rockchip_Trouble_Shooting_Android_CameraHAL1_CN_EN.pdf
│ ├── HAL3
│ │ ├── camera_engine_rkisp_user_manual_v2.2.pdf
│ │ ├── camera_hal3_user_manual_v2.3.pdf
│ │ ├── README_CN.txt
│ │ ├── RKCIF_Driver_User_Manual_v1.0.pdf
│ │ ├── RKISP1_IQ_Parameters_User_Guide_v1.2.pdf
│ │ ├── RKISP_Driver_User_Manual_v1.3.pdf
│ │ ├── Rockchip_Color_Optimization_Guide_ISP
│ │ │ ├── ISP21
│ │ │ │ └── CN
│ │ │ │ └── Rockchip_Color_Optimization_Guide_ISP21_CN_v2.0.1.pdf
│ │ │ ├── ISP30
│ │ │ │ └── CN
│ │ │ │ └── Rockchip_Color_Optimization_Guide_ISP30_CN_v3.0.0.pdf
│ │ │ └── ISP32-lite
│ │ │ └── CN
│ │ │ └── Rockchip_Color_Optimization_Guide_ISP32_Lite_CN_v3.1.0.pdf
│ │ ├── Rockchip_Development_Guide_3A_ISP
│ │ │ └── ISP30
│ │ │ └── CN
│ │ │ └── Rockchip_Development_Guide_3A_ISP30_v1.1.0.pdf
│ │ ├── Rockchip_Development_Guide_ISP
│ │ │ ├── ISP21
│ │ │ │ └── CN
│ │ │ │ └── Rockchip_Development_Guide_ISP21_CN_v2.1.0.pdf
│ │ │ ├── ISP30
│ │ │ │ └── CN
│ │ │ │ └── Rockchip_Development_Guide_ISP30_CN_v1.2.3.pdf
│ │ │ └── ISP32-lite
│ │ │ └── CN
│ │ │ └── Rockchip_Development_Guide_ISP32_Lite_CN_v1.0.0.pdf
│ │ ├── Rockchip_Driver_Guide_VI
│ │ │ ├── CN
│ │ │ │ └── Rockchip_Driver_Guide_VI_CN_v1.1.4.pdf
│ │ │ └── EN
│ │ │ └── Rockchip_Driver_Guide_VI_EN_v1.0.7.pdf
│ │ ├── Rockchip_IQ_Tools_Guide_ISP
│ │ │ ├── ISP21
│ │ │ │ └── Rockchip_IQ_Tools_Guide_ISP2x_CN_v2.0.3.pdf
│ │ │ ├── ISP30
│ │ │ │ └── Rockchip_IQ_Tools_Guide_ISP21_ISP30_CN_v2.0.4.pdf
│ │ │ └── ISP32-lite
│ │ │ └── CN
│ │ │ └── Rockchip_IQ_Tools_Guide_v2.0.7_CN.pdf
│ │ ├── Rockchip_Trouble_Shooting_CameraHAL3_CN_EN.pdf
│ │ ├── Rockchip_Tuning_Guide_ISP
│ │ │ ├── ISP21
│ │ │ │ └── CN
│ │ │ │ └── Rockchip_Tuning_Guide_ISP21_CN_v2.1.0.pdf
│ │ │ ├── ISP30
│ │ │ │ └── CN
│ │ │ │ └── Rockchip_Tuning_Guide_ISP30_CN_v1.1.0.pdf
│ │ │ └── ISP32-lite
│ │ │ └── CN
│ │ │ └── Rockchip_Tuning_Guide_ISP32-lite_CN_v1.0.0.pdf
│ │ └── USB_UVC_Integrated_Cameras.pdf
│ ├── README.txt
│ └── vehicle
│ └── Rockchip_Android_Fast_Reverse_Image_System_Developer_Guide_CN_V1.0.3.pdf
├── Can
│ ├── Rockchip_Developer_Guide_Can_CN.pdf
│ └── Rockchip_Developer_Guide_CAN_FD_CN.pdf
├── CLK
│ ├── Rockchip_Developer_Guide_Clock_CN.pdf
│ ├── Rockchip_Developer_Guide_Gpio_Output_Clocks_CN.pdf
│ ├── Rockchip_Develop_Guide_Pll_Ssmod_Clock_CN.pdf
│ └── Rockchip_RK3399_Developer_Guide_Clock_CN.pdf
├── CRU
│ ├── Rockchip_Developer_Guide_Linux3.10_Clock_CN.pdf
│ ├── Rockchip_Developer_Guide_Linux4.4_4.19_Clock_CN.pdf
│ ├── Rockchip_Develop_Guide_Pll_Ssmod_Clock_CN.pdf
│ ├── Rockchip_RK3399_Developer_Guide_Clock_CN.pdf
│ └── Rockchip_RK3399_Developer_Guide_Linux4.4_Clock_CN.pdf
├── CRYPTO
│ ├── Rockchip_Developer_Guide_Crypto_HWRNG_CN.pdf
│ └── Rockchip_Developer_Guide_Crypto_HWRNG_EN.pdf
├── DDR
│ ├── DDR_bandwidth_statistics_tool
│ │ ├── rk-msch-probe-for-user-32bit
│ │ ├── rk-msch-probe-for-user-64bit
│ │ └── Rockchip_Introduction_DDR_Bandwidth_Tool_CN.pdf
│ ├── Rockchip-Developer-Guide-DDR-CN.pdf
│ ├── Rockchip-Developer-Guide-DDR-EN.pdf
│ ├── Rockchip-Developer-Guide-DDR-Problem-Solution-CN.pdf
│ ├── Rockchip-Developer-Guide-DDR-Problem-Solution-EN.pdf
│ ├── Rockchip-Developer-Guide-DDR-Verification-Process-CN.pdf
│ ├── Rockchip_Developer_Guide_DDR_Verification_Process_EN.pdf
│ ├── Rockchip_Developer_Guide_HAL_DDR_ECC_CN.pdf
│ └── Rockchip-User-Guide-DDR-DQ-Eye-Tool-CN.pdf
├── debug
│ ├── RK3399-LOG-EXPLANATION.pdf
│ ├── Rockchip_Developer_Guide_DS5_CN.pdf
│ ├── Rockchip_Quick_Start_Linux_Perf.pdf
│ ├── Rockchip_Quick_Start_Linux_Streamline.pdf
│ ├── Rockchip_Quick_Start_Linux_Systrace.pdf
│ ├── Rockchip_RK3399_JTAG_Configuration_CN.pdf
│ └── Rockchip_User_Guide_J-Link_CN.pdf
├── display
│ ├── Rockchip_BT656_TX_AND_BT1120_TX_Developer_Guide_CN.pdf
│ ├── Rockchip_Developer_Guide_Baseparameter_Format_Define_And_Use_CN.pdf
│ ├── Rockchip_Developer_Guide_DRM_Display_Driver_CN.pdf
│ ├── Rockchip_Developer_Guide_DRM_Panel_Porting_CN&EN.pdf
│ ├── Rockchip_Developer_Guide_DRM_Panel_Porting_CN.pdf
│ ├── Rockchip_Developer_Guide_Dual_Display_Rotation_Direction_Debugging_CN.pdf
│ ├── Rockchip_Developer_Guide_HDMI_Based_on_DRM_Framework_CN&EN.pdf
│ ├── Rockchip_Developer_Guide_HDMI-CEC_CN.pdf
│ ├── Rockchip_Developer_Guide_HDMI_CN.pdf
│ ├── Rockchip_Develop_Guide_DRM_Direct_Show_CN.pdf
│ ├── Rockchip_Display_Issues_FAQ_V1.1.pdf
│ ├── Rockchip_DRM_RK628_Porting_Guide_CN.pdf
│ ├── Rockchip FAQ DRM Hardware Composer V1.00-20181213.pdf
│ ├── Rockchip_Introduction_DisplayAdjust_APK_CN.pdf
│ ├── Rockchip_Introduction_DRM_Integration_Helper_CN.pdf
│ ├── Rockchip_RK3588_Developer_Guide_DisplayPort_CN.pdf
│ ├── Rockchip_RK3588_Developer_Guide_MIPI_DSI2_CN.pdf
│ ├── Rockchip_RK3588_Developer_Guide_Vsync_Adjust_CN.pdf
│ ├── Rockchip_RK3588_User_Guide_DP_CN.pdf
│ ├── Rockchip_RK3588_User_Guide_eDP_CN.pdf
│ └── Rockchip_Trouble_Shooting_Graphics
├── DVFS
│ ├── Rockchip_Developer_Guide_CPUFreq_CN.pdf
│ ├── Rockchip_Developer_Guide_CPUFreq_EN.pdf
│ ├── Rockchip_Developer_Guide_Devfreq_CN.pdf
│ ├── Rockchip_Developer_Guide_Devfreq_EN.pdf
│ ├── Rockchip_Developer_Guide_Linux4.4_CPUFreq_CN.pdf
│ └── Rockchip_Developer_Guide_Linux4.4_Devfreq_CN.pdf
├── Ebook
│ ├── Rockchip_RK3566_Introduction_EBOOK_Display_Mode_CN.pdf
│ └── Rockchip_RK3566_Introduction_EBOOK_Sleep_Mode_CN.pdf
├── GMAC
│ ├── Rockchip_Developer_Guide_Ethernet_CN.pdf
│ ├── Rockchip_Developer_Guide_Linux_GMAC_CN.pdf
│ ├── Rockchip_Developer_Guide_Linux_GMAC_Mode_Configuration_CN.pdf
│ ├── Rockchip_Developer_Guide_Linux_GMAC_RGMII_Delayline_CN.pdf
│ └── Rockchip_Developer_Guide_Linux_GMAC_RGMII_Delayline_EN.pdf
├── hdmi-in
│ ├── apk
│ │ ├── HdmiInDemo_based_on_CameraHal1_2020.06.11_v1.2.tar.gz
│ │ └── rkCamera2_based_on_CameraHal3_V1.3.tar.gz
│ ├── Rockchip_Developer_Guide_HDMI_IN_Based_On_CameraHal1_CN.pdf
│ ├── Rockchip_Developer_Guide_HDMI_IN_Based_On_CameraHal3_CN.pdf
│ └── Rockchip_Developer_Guide_HDMI_RX_CN.pdf
├── I2C
│ ├── Rockchip_Developer_Guide_I2C_CN.pdf
│ └── Rockchip_Developer_Guide_I2C_EN.pdf
├── IO-Domain
│ ├── Rockchip_Developer_Guide_Linux_IO_DOMAIN_CN.pdf
│ ├── Rockchip_PX30_Introduction_IO_Power_Domains_Configuration.pdf
│ ├── Rockchip_RK3288_Introduction_IO_Power_Domains_Configuration.pdf
│ ├── Rockchip_RK3326_Introduction_IO_Power_Domains_Configuration.pdf
│ ├── Rockchip_RK3399_Introduction_IO_Power_Domains_Configuration.pdf
│ ├── Rockchip_RK3399Pro_Introduction_IO_Power_Domains_Configuration.pdf
│ └── Rockchip_RK356X_Introduction_IO_Power_Domains_Configuration.pdf
├── IOMMU
│ ├── Rockchip_Developer_Guide_Linux_IOMMU_CN.pdf
│ └── Rockchip_Developer_Guide_Linux_IOMMU_EN.pdf
├── Leds
│ └── Rockchip_Introduction_Leds_GPIO_Configuration_for_Linux4.4_CN.pdf
├── MCU
│ ├── Rockchip_RK3399_Developer_Guide_MCU_CN.pdf
│ └── Rockchip_RK3399_Developer_Guide_MCU_EN.pdf
├── Memory
│ └── Rockchip_Developer_Guide_Linux_CMA_CN.pdf
├── MMC
│ ├── Rockchip_Developer_Guide_SD_Boot_CN.pdf
│ └── Rockchip_Developer_Guide_SDMMC_SDIO_eMMC_CN.pdf
├── mobile-net
│ ├── Rockchip_Introduction_3G_Data_Card_USB_File_Conversion_CN.pdf
│ ├── Rockchip_Introduction_3G_Dongle_Configuration_CN&EN.pdf
│ └── Rockchip_Introduction_4G_Module_Configuration_CN&EN.pdf
├── MPP
│ ├── Rockchip_Developer_Guide_MPP_CN.pdf
│ └── Rockchip_Developer_Guide_MPP_EN.pdf
├── NVM
│ ├── Rockchip_Application_Notes_Storage_CN.pdf
│ ├── Rockchip_Developer_FAQ_Storage_CN.pdf
│ ├── Rockchip_Developer_Guide_OTP_CN.pdf
│ ├── Rockchip_Developer_Guide_OTP_EN.pdf
│ ├── Rockchip_Developer_Guide_SATA_CN.pdf
│ ├── Rockchip_Introduction_Partition_CN.pdf
│ ├── Rockchip_Introduction_Partition_EN.pdf
│ └── Rockchip_RK356X_Developer_Guide_SATA_CN.pdf
├── PCie
│ ├── Rockchip-Developer-Guide-linux4.4-PCIe.pdf
│ ├── Rockchip_Developer_Guide_PCIe_CN.pdf
│ ├── Rockchip_PCIe_Virtualization_Developer_Guide_CN.pdf
│ └── Rockchip_RK3399_Developer_Guide_PCIe_CN.pdf
├── perf
│ ├── perf使用说明.pdf
│ ├── Rockchip_Developer_FAQ_FileSystem_CN.pdf
│ ├── Rockchip_Optimize_Tutorial_Linux_IO_CN.pdf
│ ├── Rockchip_Quick_Start_Linux_Performance_Analyse_CN.pdf
│ └── systrace使用说明.pdf
├── PIN-Ctrl
│ ├── Rockchip_Developer_Guide_Linux_Pinctrl_CN.pdf
│ └── Rockchip_Developer_Guide_Linux_Pinctrl_EN.pdf
├── PMIC
│ ├── Rockchip_Developer_Guide_FreeRTOS_PMIC_CHARGER_POWERKEY_CN.pdf
│ ├── Rockchip_Developer_Guide_Power_Discrete_DCDC_EN.pdf
│ ├── Rockchip_Developer_Guide_RK817_RK809_Fuel_Gauge_CN&EN.pdf
│ ├── Rockchip_RK805_Developer_Guide_CN.pdf
│ ├── Rockchip_RK806_Developer_Guide_CN.pdf
│ ├── Rockchip_RK808_Developer_Guide_CN.pdf
│ ├── Rockchip_RK809_Developer_Guide_CN.pdf
│ ├── Rockchip_RK816_Developer_Guide_CN.pdf
│ ├── Rockchip_RK817_Developer_Guide_CN.pdf
│ ├── Rockchip_RK818_Developer_Guide_CN.pdf
│ ├── Rockchip_RK818_RK816_Developer_Guide_Fuel_Gauge_CN.pdf
│ └── Rockchip_RK818_RK816_Introduction_Fuel_Gauge_Log_CN.pdf
├── power
│ ├── Rockchip_Developer_Guide_Power_Analysis_EN.pdf
│ └── Rockchip_Developer_Guide_Sleep_and_Resume_CN.pdf
├── PWM
│ ├── Rockchip_Developer_Guide_Linux_PWM_CN.pdf
│ ├── Rockchip_Developer_Guide_Linux_PWM_EN.pdf
│ └── Rockchip_Developer_Guide_PWM_IR_CN.pdf
├── RGA
│ ├── Rockchip_Developer_Guide_RGA_CN.pdf
│ ├── Rockchip_Developer_Guide_RGA_EN.pdf
│ ├── Rockchip_FAQ_RGA_CN.pdf
│ └── Rockchip_FAQ_RGA_EN.pdf
├── RK628
│ ├── Rockchip_RK628D_Application_Notes_CN.pdf
│ └── Rockchip_RK628D_For_All_Porting_Guide_CN.pdf
├── RKTools manuals
│ ├── RKIQTool_User_Manual_v1.5-CH.pdf
│ ├── RKIQTool_User_Manual_v1.5-EN.pdf
│ ├── RK_Platform_apache_tomcat_ota_Server_Setup_Introduction.rar
│ ├── Rockchip_Box_Factory_Test_Tool_V2.0.rar
│ ├── Rockchip_Developer_Guide_Linux_Nand_Flash_Open_Source_Solution_CN.pdf
│ ├── Rockchip_Introduction_Image_Upgrading_Failure_Analysis_CN.pdf
│ ├── Rockchip_Introduction_MP_Tool_Upgrading_and_Related_Issues_Debugging_CN.pdf
│ ├── Rockchip_Introduction_REPO_Mirror_Server_Build_and_Management_CN.pdf
│ ├── Rockchip_Introduction_Stresstest_for_VR_CN.pdf
│ ├── Rockchip_Introduction_WNpctool_Write_Tool_CN.pdf
│ ├── Rockchip_User_Guide_Box_Factory_Test_Tool_CN.pdf
│ ├── Rockchip_User_Guide_Keybox_Burning_EN.pdf
│ ├── Rockchip_User_Guide_KeyWrite_CN.pdf
│ ├── Rockchip_User_Guide_MP_Flashing_v1.2_CN.pdf
│ ├── Rockchip_User_Guide_Production_For_Firmware_Download_CN.pdf
│ ├── Rockchip_User_Guide_RKDevInfoWriteTool_CN.pdf
│ ├── Rockchip_User_Guide_RKDevInfoWriteTool_EN.pdf
│ ├── Rockchip_User_Guide_RK_Platform_MP_Upgrading_CN.pdf
│ ├── Rockchip_User_Manual_Android_Development_Tool_CN.pdf
│ ├── Rockchip_User_Manual_RKIQTool_CN.pdf
│ ├── Rockchip_User_Manual_RKIQTool_EN.pdf
│ ├── Rockchip_User_Manual_RKUpgrade_Dll_CN.pdf
│ └── SecureBootTool_UserManual.pdf
├── SARADC
│ ├── Rockchip_Developer_Guide_Linux_SARADC_CN.pdf
│ └── Rockchip_Developer_Guide_Linux_SARADC_EN.pdf
├── security
│ ├── patch
│ │ └── u-boot
│ │ └── 0001-avb-add-embedded-key.patch
│ ├── RK3399_Efuse_Operation_Instructions_V1.00_EN.pdf
│ ├── RK356X_SecurityBoot_And_AVB_instructions_CN.pdf
│ ├── RK356X_SecurityBoot_And_AVB_instructions_EN.pdf
│ ├── RK3588_SecurityBoot_And_AVB_instructions_CN.pdf
│ ├── RK3588_SecurityBoot_And_AVB_instructions_EN.pdf
│ ├── Rockchip_Developer_Guide_Crypto_HWRNG_CN.pdf
│ ├── Rockchip_Developer_Guide_Secure_Boot_Application_Note_EN.pdf
│ ├── Rockchip_Developer_Guide_Secure_Boot_for_UBoot_Next_Dev_CN.pdf
│ ├── Rockchip_Developer_Guide_Secure_Boot_for_UBoot_Next_Dev_EN.pdf
│ ├── Rockchip_Developer_Guide_TEE_SDK_CN.pdf
│ ├── Rockchip_RK3399_User_Guide_SecurityBoot_And_AVB_CN.pdf
│ └── Rockchip Vendor Storage Application Note.pdf
├── Sensors
│ └── Rockchip_Developer_Guide_Sensors_CN.pdf
├── SPI
│ ├── Rockchip_Developer_Guide_Linux_SPI_CN.pdf
│ └── Rockchip_Developer_Guide_Linux_SPI_EN.pdf
├── Thermal
│ ├── Rockchip_Developer_Guide_Thermal_CN.pdf
│ └── Rockchip_Developer_Guide_Thermal_EN.pdf
├── TRUST
│ ├── Rockchip_Developer_Guide_Trust_CN.pdf
│ ├── Rockchip_Developer_Guide_Trust_EN.pdf
│ └── Rockchip_RK3588_Developer_Guide_System_Suspend_CN.pdf
├── Tutorial
│ ├── RK3399-CPUINFO.pdf
│ ├── RK3399-LOG-EXPLANATION.pdf
│ ├── Rockchip_Developer_FAQ_FileSystem_CN.pdf
│ ├── Rockchip_Introduction_Browser_FAQ_CN.pdf
│ └── Rockchip_Trouble_Shooting_Firmware_Upgrade_Issue_CN.pdf
├── UART
│ ├── Rockchip-Developer-Guide-RT-Thread-UART.pdf
│ ├── Rockchip_Developer_Guide_UART_CN.pdf
│ ├── Rockchip_Developer_Guide_UART_EN.pdf
│ └── Rockchip_Developer_Guide_UART_FAQ_CN.pdf
├── u-boot
│ ├── Rockchip-Developer-Guide-Linux-AB-System.pdf
│ ├── Rockchip-Developer-Guide-Uboot-mmc-device-driver-analysis.pdf
│ └── Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdf
├── usb
│ ├── Rockchip_Developer_Guide_Linux_USB_Initialization_Log_Analysis_CN_V1.1.1.pdf
│ ├── Rockchip_Developer_Guide_Linux_USB_Performance_Analysis_CN_V1.1.1.pdf
│ ├── Rockchip_Developer_Guide_Linux_USB_PHY_CN.pdf
│ ├── Rockchip_Developer_Guide_USB_CN.pdf
│ ├── Rockchip_Developer_Guide_USB_EN.pdf
│ ├── Rockchip_Developer_Guide_USB_FFS_Test_Demo_CN.pdf
│ ├── Rockchip_Developer_Guide_USB_FFS_Test_Demo_CN_V1.2.1.pdf
│ ├── Rockchip_Developer_Guide_USB_Gadget_UAC_CN.pdf
│ ├── Rockchip_Developer_Guide_USB_Gadget_UAC_CN_V1.1.1.pdf
│ ├── Rockchip_Developer_Guide_USB_SQ_Test_CN.pdf
│ ├── Rockchip_Introduction_USB_SQ_Tool_CN.pdf
│ ├── Rockchip_RK3399_Developer_Guide_USB_CN.pdf
│ ├── Rockchip_RK356x_Developer_Guide_USB_CN.pdf
│ ├── Rockchip_RK356X_User_Guide_USB_CN.pdf
│ ├── Rockchip_RK3588_Developer_Guide_USB_CN.pdf
│ └── Rockchip_User_Guide_USB_PHY_Tuning_CN.pdf
└── watchdog
├── Rockchip_Developer_Guide_Linux_WDT_CN.pdf
└── Rockchip_Developer_Guide_Linux_WDT_EN.pdf
```

## Essai de stress {#stresstest}

Sur la calculatrice de l'appareil, entrez83991906= pour ouvrir StressTest et vérifier la stabilité du système. Les tests de module couvrent la caméra ouverte/fermer, capture et commutation de la caméra; Bluetooth allumé/arrêt; Wi-Fi activé/arrêt. ping/iperf sont des ajouts prévus, pas les fonctionnalités testées existantes. D'autres tests couvrent le mode avion, le basculement, la suspension/resume, la gravure vidéo, le redémarrage, la gravure en usine, l'échelle de fréquence ARM, l'échelle de fréquence GPU et l'échelle de fréquence DDR. Les tests de réinitialisation en usine détruisent les données utilisateur; utilisez un appareil de test et de sauvegarde dédiés. Ce sont des fonctions de test SDK disponibles, pas des tests exécutés par ArmSoM pour cet article.

## PCCA et DeviceTest {#pcba-and-devicetest}

PCBA identifie rapidement les défauts de fabrication. Les articles listés sont LCD, Wi-Fi, Bluetooth, DDR/EMMC, carte SD, USB HOST, clés et haut-parleur / casque Codec. Wi-Fi, DDR/EMMC et Ethernet sont automatiques; les clés, la carte SD, USB HOST et Codec sont manuelles. La source liste Ethernet dans le groupe automatique même si elle est absente de la liste des éléments précédente. Référence de configuration:RKDocs/android/Rockchip_Developer_Guide_PCBA_Test_Tool_CN&EN.pdf_V1.1_20171222.pdf.

DeviceTest vérifie les périphériques après assemblage complet. Entrez000.= dans la calculatrice. Sur la ligne de production, sélectionnez ESSAI CONTRÔLE pour tester les éléments sélectionnés de façon séquentielle; marquez le passage ou l'échec. Les articles rouges indiquent des défaillances; réparation basée sur les résultats. Pour une personnalisation, demandez au contact FAE le code source.

![Sélection/résultats de l'essai de l'appareil](/docs/rockchip-android14-sdk/images/devicetest-start-en.webp)

Sélection/résultats de l'essai de l'appareil - Figure source originale; page 36 (EN) en format PDF.

## Outils d'accueil {#host-tools}

![Outil de clignotant Windows](/docs/rockchip-android14-sdk/images/windows-tool-en.webp)

Outil de flashage Windows - Figure source originale; page PDF 37 (EN).

| Outil/objectif | Paquet source/localisation |
| --- | --- |
| USB ADB et les pilotes clignotants | RKTools/fenêtres/DriverAssitant_v5.1.1.zip |
| Fenêtres clignotant | RKTools/fenêtres/AndroidTool/AndroidTool_Release_v3.28.zip |
| Clignotement Linux | RKTools/linux/Linux_Upgrade_Tool/Linux_Upgrade_Tool_v2.30.zip |
| Mise à jour SD/boot/PCBA médias | RKTools/fenêtres/SDDiskTool_v1.74.zip |
| Écrire les identifiants de périphérique; décompresser/installer, exécuter en tant qu'administrateur | RKTools/fenêtres/RKDevInfoWriteTool-1.3.0.7z |
| Raccordement DDR/essai de solidificateur | RKTools/windows/Rockchip_Platform_DDR_Test_Tool_V1.38_Release_Annoucement_CN.7z RKTools/windows/Rockchip_Platform_DDR_Test_Tool_V1.38_Release_Annoucement_FR.7z |
| programmation d'effus:RK3288W/RK3368/RK3399 | RKTools/fenêtres/efuse_v1.37.rar |
| firmware de signature efuse/OTP | RKTools/fenêtres/SecureBootTool_v1.94.zip |
| Brillant de lot d'usine | RKTools/fenêtres/FactoryTool-1.72.9.7z |
| Paquet de données utilisateur préconstruit | Outils/fenêtres/OemTool_v1.3.rar |
| Réglage de l'image de l'appareil photo ISP | external/camera_engine_rkaiq/rkisp2x_tuner |

Manuel d'identification-outil:RKDocs/common/RKTools manuals/Rockchip_User_Guide_RKDevInfoWriteTool_CN.pdf. opérations d'efuse/OTP peut être irréversible: vérifier la puce exacte, les clés et le plan de programmation avant utilisation. L'exemple d'aide Linux ci-dessous est de v2.26 bien que le paquet listé soit v2.30; conservez ses noms de commande/options, y compris le typo source BlokcLen. Aucune action d'effacement, d'écriture ou de fusible n'a été exécutée.

```text
Linux_Upgrade_Tool_v2.26$ sudo ./upgrade_tool -h
Program Data in /home/wlq/.config/upgrade_tool
---------------------Tool Usage ---------------------
Help: H
Quit: Q
Version: V
Clear Screen: CS
------------------Upgrade Command ------------------
ChooseDevice: CD
ListDevice: LD
SwitchDevice: SD
UpgradeFirmware: UF <Firmware> [-noreset]
UpgradeLoader: UL <Loader> [-noreset]
DownloadImage: DI <-p|-b|-k|-s|-r|-m|-u|-t|-re image>
DownloadBoot: DB <Loader>
EraseFlash: EF <Loader|firmware> [DirectLBA]
PartitionList: PL
WriteSN: SN <serial number>
ReadSN: RSN
----------------Professional Command -----------------
TestDevice: TD
ResetDevice: RD [subcode]
ResetPipe: RP [pipe]
ReadCapability: RCB
ReadFlashID: RID
ReadFlashInfo: RFI
ReadChipInfo: RCI
ReadSector: RS <BeginSec> <SectorLen> [-decode] [File]
WriteSector: WS <BeginSec> <File>
ReadLBA: RL <BeginSec> <SectorLen> [File]
WriteLBA: WL <BeginSec> <File>
EraseLBA: EL <BeginSec> <EraseCount>
EraseBlock: EB <CS> <BeginBlock> <BlokcLen> [--Force]
-------------------------------------------------------
```

## Connexion et commandes ADB {#adb-connection-and-commands}

ADB (Android Debug Bridge) exploite des appareils ou des émulateurs réels : accès shell, cartographie de port, téléchargement/téléchargement de fichiers et installation APK. La source décrit PC comme client et périphérique/émulateur comme serveur; elle distingue réseau ADB par réseau LAN filaire/sans fil (CN dit explicitement le même LAN) et USB ADB. Ses instructions USB sont limitées au port OTG, à un client et à un périphérique ; ce sont les restrictions d'environnement document, et non une déclaration générale sur chaque implémentation ADB. Démarrer Android, activer Paramètres → Options de développement → connecté à l'ordinateur et le débogage USB, connecter PC à USB OTG, exécuter adb shell, puis adb périphériques; un numéro de série confirme la connexion.

| Fonctionnement | Syntaxe/exemple | Signification |
| --- | --- | --- |
| Liste des dispositifs | Dispositifs adb | Retourne série ou IP:port et état |
| Installer/réinstaller | adb installer &lt;apk-path&gt; adb installer "F:\WishTV\WishTV.apk" adb installer -r "F:\WishTV\WishTV.apk" | Installer un APK local; -r réinstalle |
| Désinstaller | adb désinstaller &lt;package&gt; adb désinstaller com.wishtv | Retrait complet de l'emballage |
| Supprimer le fichier APK | adb shell rm &lt;filepath&gt; adb shell rm "system/app/WishTV.apk" | Supprime le fichier de périphérique nommé; exemple destructeur |
| shell du périphérique | coque adb | Saisissez la ligne de commande périphérique/émulateur |
| Envoi | adb push &lt;local-path&gt; &lt;remote-path&gt; adb push "F:\WishTV\WishTV.apk" "system/app" | Copier le fichier/dossier local vers l'appareil; EN omet les opérandes syntaxiques |
| Télécharger | spirateur d'adb &lt;remote-path&gt; &lt;local-path&gt; système d'attraction d'adb/app/Contacts.apk F:\ | Copier le fichier/dossier du périphérique vers PC |
| Rapport de bogue | rapport de bogue adb | Comprend les dumpsys, le dumpstate et le logcat |
| Propriétés du système | adb shell getprop | Informations sur le système de contrôle |

Les citations/desshes typographiques dans les commandes PDF sont normalisées en guillemets et tirets ASCII. Les écritures racine/système dépendent des permissions réelles du firmware; les exemples ne donnent pas d'autorité ou promettent des partitions système en écriture.

## Logcat {#logcat}

Android enregistre les informations de débogage logiciel/système dans les tampons; logcat les affiche. Une grande sortie nécessite des filtres. Syntaxe:[adb] logcat [<option>] [<filter-spec>- Oui. Lancez un shell adb, puis logcat. *:W montre un avertissement ou plus haut. ActivitéManager:I MyApp:D *:S garde ActivityManager info-ou-higher et MyApp debug-ou-higher tout en éteignant d'autres balises. Les deux PDF décrivent incorrectement cela comme excluant ces balises ; la commande elle-même est préservée et sa signification de filtre réelle clarifiée. WishTV:* *:S ou -s WishTV se limite à WishTV; WishTV:I *:S utilise son seuil d'information, pas seulement une priorité exacte.

```sh
adb shell
logcat
logcat *:W
logcat ActivityManager:I MyApp:D *:S
logcat WishTV:* *:S
logcat -s WishTV
logcat WishTV:I *:S
```

## Procrank instantanés de mémoire {#procrank-memory-snapshots}

Procrank fonctionne dans le shell du périphérique pour inspecter la mémoire du processus. USS appartient exclusivement au processus et est récupéré quand il meurt; VSS/RSS incluent des bibliothèques partagées, de sorte que la source met en garde contre de les utiliser seuls pour un seul processus , la propriété. Le SSP répartit proportionnellement la mémoire partagée. Obtenir racine avec su avant procrank. Tri par défaut est PSS; -v trie VSS descendant.

| métrique | Signification |
| --- | --- |
| VSS | Taille de la configuration virtuelle, allocation virtuelle incluant bibliothèques partagées |
| RSS | Taille de la série résidente, mémoire physique résidente incluant bibliothèques partagées |
| PSS | Taille de l'ensemble proportionnel, mémoire partagée répartie proportionnellement |
| USS | Taille de l'ensemble unique, mémoire physique exclusive excluant les bibliothèques partagées |

| Option | Signification |
| --- | --- |
| -v | VSS |
| -r | RSS |
| -p | PSS |
| -u | USS |
| -R | Tri ascendant/descendant inverse |
| -w | Statistiques de la série de travail uniquement |
| -W | Réinitialiser les statistiques des groupes de travail |
| -h | Aide |

```sh
su
procrank [ -W ] [ -v | -r | -p | -u | -h ]
procrank
procrank -v
procrank | grep [cmdline | PID]
procrank | grep "com.android.systemui"
procrank | grep 3396
```

cmdline est un nom de demande; PID est son identifiant de processus. Pour étudier une fuite possible, photographier le processus à plusieurs reprises et comparer USS au fil du temps. Après avoir connecté ADB, exécutez ./test.sh avec ce script; une tendance est une preuve diagnostique, et non pas en soi une preuve de fuite.

```sh
#!/bin/bash
while true;do
    adb shell procrank | grep "com.android.systemui"
    sleep 1
done
```

## Crèches {#dumpsys}

Dumpsys fonctionne dans le shell de périphérique et rapporte les services Android Binder. Il imprime uniquement les services déjà enregistrés dans ServiceManager, et seulement si leur implémentation du dump existe. Utilisez -help pour l'aide, -l pour lister les services, un nom de service complet sensible aux cas pour son dump, et ajoutez un nom d'application où supporté.

```sh
dumpsys -help
dumpsys -l
dumpsys [servicename]
dumpsys SurfaceFlinger
dumpsys [servicename] [application-name]
dumpsys meminfo com.android.systemui
```

## Dernières journaux et FIQ {#last-logs-and-fiq}

Ajouter les deux nœuds DTS de ramoops ci-dessous. Inspect /sys/fs/pstore: dmesg-ramoops-0 enregistre la panique du dernier noyau; pmsg-ramoops-0 détient les journaux Android/userspace précédents; ftrace-ramoops-0 trace la fonction; console-ramoops-0 est le journal de démarrage précédent, en conservant des messages au-dessus du seuil par défaut de niveau de log. Utilisez logcat -L pour extraire/parse pmsg.

```dts
ramoops_mem: ramoops_mem {
reg = <0x0 0x110000 0x0 0xf0000>;
reg-names = "ramoops_mem";
};
ramoops {
compatible = "ramoops";
record-size = <0x0 0x20000>;
console-size = <0x0 0x80000>;
ftrace-size = <0x0 0x00000>;
pmsg-size = <0x0 0x50000>;
memory-region = <&ramoops_mem>;
};
```

```sh
cd /sys/fs/pstore
ls
cat dmesg-ramoops-0
cat console-ramoops-0
logcat -L
cat ftrace-ramoops-0
```

Lorsque le périphérique s'écrase ou s'accroche, entrez fiq sur sa console série pour inspecter l'état du système, puis aidez les commandes. redémarrez/réinitialisez l'état du périphérique; utilisez délibérément.

```text
127|console:/ $ fiq
debug> help
FIQ Debugger commands:
pc PC status
regs Register dump
allregs Extended Register dump
bt Stack trace
reboot [<c>] Reboot with command <c>
reset [<c>] Hard reset with command <c>
irqs Interupt status
kmsg Kernel log
version Kernel version
sleep Allow sleep while in FIQ
nosleep Disable sleep while in FIQ
console Switch terminal to console
cpu Current CPU
cpu <number> Switch to CPU<number>
ps Process list
sysrq sysrq options
sysrq <param> Execute sysrq with <param>
```

## FAQ : versions et synchronisation {#faq-versions-and-synchronization}

Android14.0 utilise le noyau6.1 et U-Boot next-dev. Les sources SDK combinent les modifications AOSP et RK : les dépôts RK sont décrits par XML sous .repo/manifests/include, les dépôts AOSP par défaut par .repo/manifests/default.xml. Lisez la révision du projet RK et la révision par défaut de l'AOSP et reportez les deux; les exemples sources sont android-14.0-mid-rkr1 et android-14.0.0_r11. La balise git d'un dépôt énumère les balises de libération, incrémentant android-14.0-mid-rkrxx. La dernière RKR1 de l'exemple est historique, et non pas actuelle.

```text
vim .repo/manifests/include/rk_checkout_from_aosp.xml
<project groups="pdk" name="platform/build" path="build/make" remote="rk" revision="refs/tags/android-14.0-mid-rkr1">
vim .repo/manifests/default.xml
<default revision="refs/tags/android-14.0.0_r11"...>
# In kernel-6.1
git tag
# example result: android-14.0-mid-rkr1
```

Pour vérifier l'exhaustivité, exportez un manifeste local épinglé et comparez-le avec le manifeste de validation de la libération correspondant sous .repo/manifests/commit/. Le CN introduit RKR1, EN introduit RKR6, mais les deux noms de fichiers sont rkr1 et décrivent ensuite la référence comme RKR6. Cette inadéquation est préservée : comparez la libération réelle prévue, et non les étiquettes mixtes.

```sh
.repo/repo/repo manifest -r -o release_manifest_rkr1_local.xml
# Compare with .repo/manifests/commit/commit_release_rkr1.xml
```

## Logos de démarrage et 64 bits seulement {#boot-logos-and-64-bit-only-builds}

Les logos U-Boot et noyau sont les premières/secondes images au démarrage : kernel-6.1/logo.bmp et logo_kernel.bmp. Remplacer par le même nom BMP et reconstruire le noyau; emballé dans boot.img. La source prend en charge BMP under8MB,8/16/24/32-bit. Il indique que les produits Android14 GMS/EDLA doivent être uniquement 64 bits, réduisant l'utilisation de la mémoire; l'exemple rk3562_ugo BoardConfig.mk suit.

```diff
diff --git a/rk3562_ugo/BoardConfig.mk b/rk3562_ugo/BoardConfig.mk
index c06433e..dc9cc50 100644
--- a/rk3562_ugo/BoardConfig.mk
+++ b/rk3562_ugo/BoardConfig.mk
@@ -18,3 +18,11 @@ PRODUCT_KERNEL_DTS := rk3562-rk817-tablet-v10
CAMERA_SUPPORT_AUTOFOCUS := true
BOARD_BUILD_GKI := true
include device/rockchip/rk3562/BoardConfig.mk
+
+DEVICE_IS_64BIT_ONLY := true
+
+TARGET_2ND_ARCH :=
+TARGET_2ND_ARCH_VARIANT :=
+TARGET_2ND_CPU_ABI :=
+TARGET_2ND_CPU_ABI2 :=
+TARGET_2ND_CPU_VARIANT :=
```

## Charger et charger des images {#charging-and-charging-pictures}

Configurez la charge d'arrêt et la précharge à faible batterie dans DTS. uboot-charge-on et android-charge-on sont mutuellement exclusifs. uboot-low-power-tension est le seuil à démarrer après la précharge; screen-on-tension est le seuil d'affichage; sélectionnez les valeurs pour le produit. Remplacer les BMP de charge par des fichiers du même nom/même format. Si la charge est activée mais que les images sont absentes, les emballer dans resource.img, puis reconditionner boot.img et flash rockdev/boot.img. La source mélange les répertoires et sorts noyau-6.1 et noyau ./mkiamge.sh; conservé comme défauts source, donc vérifier les noms de chemins/scripts réels avant l'exécution.

```dts
charge-animation {
compatible = "rockchip,uboot-charge";
rockchip,uboot-charge-on = <1>;
rockchip,android-charge-on = <0>;
rockchip,uboot-low-power-voltage = <3400>;
rockchip,screen-on-voltage = <3500>;
status = "okay";
};
```

```text
u-boot/tools/images/
├── battery_0.bmp
├── battery_1.bmp
├── battery_2.bmp
├── battery_3.bmp
├── battery_4.bmp
├── battery_5.bmp
└── battery_fail.bmp
```

```sh
cd u-boot
./scripts/pack_resource.sh ../kernel-6.1/resource.img
cp resource.img ../kernel/resource.img
# Source spelling, executed from Android root:
./mkiamge.sh
```

## Entrée HDMI, modem, Wi-Fi et rotation {#hdmi-input-modem-wi-fi-and-rotation}

HDMI IN et RM3104G sont désactivés par défaut ; activez les paramètres de BoardConfig correspondants ci-dessous. Par défaut, le Wi-Fi reste connecté pendant le sommeil. Pour vous déconnecter, changez def_wifi_sleep_policy de2 à0 dans la superposition source rk3566_rgo. persistent.wifi.sleep.delay.ms retarde l'arrêt, par défaut15minutes;0 désactive le Wi-Fi immédiatement après l'arrêt de l'écran. Le chemin de l'argo est une cible source historique, pas une cible Android14 déduite ici.

```make
# device/rockchip/rk3588/BoardConfig.mk
BOARD_HDMI_IN_SUPPORT := true
# device/rockchip/common/BoardConfig.mk
BOARD_HAS_RK_4G_MODEM ?= true
```

```diff
--- a/rk3566_rgo/overlay/frameworks/base/packages/SettingsProvider/res/values/defaults.xml
+++ b/rk3566_rgo/overlay/frameworks/base/packages/SettingsProvider/res/values/defaults.xml
@@ -24,5 +24,5 @@
You can configure persist.wifi.sleep.delay.ms to delay closing wifi.
The default is 15 minutes, 0 means that the wifi is turned off
immediately after the screen is off. -->
- <integer name="def_wifi_sleep_policy">2</integer>
+ <integer name="def_wifi_sleep_policy">0</integer>
</resources>
```

Supports de rotation de récupération0/90/180/70°, par défaut0. Dans device/rockchip/common/BoardConfig.mk, utiliser ROTATION_NONE/ROTATION_RIGHT/ROTATION_DOWN/ROTATION_LEFT respectivement. L'orientation de l'affichage SurfaceFlinger accepte également0/90/180/270.

```make
TARGET_RECOVERY_DEFAULT_ROTATION ?= ROTATION_NONE
SF_PRIMARY_DISPLAY_ORIENTATION ?= 0
```

## Rétroviseurs à distance AOSP {#aosp-remote-mirrors}

Après avoir repo init ou décompresser l'archive de base, changez l'URL de l'aosp fetch dans .repo/manifests/remote.xml pour améliorer la vitesse de téléchargement le cas échéant : Tsinghua est l'exemple domestique source, Google son exemple outre-mer. La valeur originale est fetch./" review="https://10.10.10.29". Le PDF écrit -< distant=" et un point-virgule; le XML ci-dessous supprime ces défauts de formatage. La disponibilité et l'autorisation doivent être vérifiées séparément.

```xml
<remote name="aosp" fetch="./" review="https://10.10.10.29" />
<!-- Alternative A -->
<remote name="aosp" fetch="https://aosp.tuna.tsinghua.edu.cn" />
<!-- Alternative B -->
<remote name="aosp" fetch="https://android.googlesource.com" />
```

## Performance des données et EXT4 {#data-performance-and-ext4}

La source recommande fsync_mode=nobarrier sur les produits alimentés par batterie pour un stockage plus rapide et met en garde contre elle sans batterie car une perte de puissance inattendue peut corrompre les données. Une batterie n'élimine pas tous les risques de perte de puissance; valide la conception de puissance et les sauvegardes réelles. Les patchs fstab.in et fstab_go.in sont conservés. Ce dernier contient du resgid=1065i, une typo source apparente : ne l'appliquez pas aveuglément. L'emballage de la ligne PDF est rejoindré, mais ce littéral est conservé et signalé.

```diff
cd device/rockchip/common
diff --git a/scripts/fstab_tools/fstab.in b/scripts/fstab_tools/fstab.in
index 2ec6c265..c890cc84 100755
--- a/scripts/fstab_tools/fstab.in
+++ b/scripts/fstab_tools/fstab.in
@@ -23,6 +23,6 @@ ${_block_prefix}odm /odm ext4 ro,barrier=1 ${_flags},first_stage_mount
# For sdmmc
/devices/platform/${_sdmmc_device}/mmc_host* auto auto defaults voldmanaged=sdcard1:auto
# Full disk encryption has less effect on rk3326, so default to enable this.
-/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065 latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quota,formattable,reservedsize=128M,checkpoint=fs
+/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065,fsync_mode=nobarrier latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quota,formattable,reservedsize=128M,checkpoint=fs
# for ext4
#/dev/block/by-name/userdata /data ext4 discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1 latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M,checkpoint=block
diff --git a/scripts/fstab_tools/fstab_go.in b/scripts/fstab_tools/fstab_go.in
index 582557f2..05c7653c 100755
--- a/scripts/fstab_tools/fstab_go.in
+++ b/scripts/fstab_tools/fstab_go.in
@@ -17,6 +17,6 @@ ${_block_prefix}odm /odm ext4 ro,barrier=1 ${_flags},first_stage_mount
# For sdmmc
/devices/platform/${_sdmmc_device}/mmc_host* auto auto defaults voldmanaged=sdcard1:auto
# Full disk encryption has less effect on rk3326, so default to enable this.
-/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065 latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quota,formattable,reservedsize=128M,checkpoint=fs
+/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065i,fsync_mode=nobarrier latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quota,formattable,reservedsize=128M,checkpoint=fs
# for ext4
#/dev/block/by-name/userdata /data ext4 discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1 latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M,checkpoint=block
```

données par défaut à f2fs. La source propose EXT4 pour les produits sans batterie afin de réduire la probabilité de perte de données anormale de puissance, et non de garantir l'immunité. Son exemple rk3566_r change à la fois le modèle fstab Android et la récupération.fstab; conversion du système de fichiers peut nécessiter un reformatage, donc sauvegarder et planifier la migration. Le contexte de diff se termine dans first_stage_, déjà incomplet dans la source; ne pas inventer le texte manquant.

```diff
device/rockchip/common$ git diff
diff --git a/scripts/fstab_tools/fstab.in b/scripts/fstab_tools/fstab.in
index 6e78b00..a658332 100755
--- a/scripts/fstab_tools/fstab.in
+++ b/scripts/fstab_tools/fstab.in
@@ -20,6 +20,6 @@ ${_block_prefix}system_ext /system_ext ext4 ro,barrier=1 ${_flags},first_stage_
# For sdmmc
/devices/platform/${_sdmmc_device}/mmc_host* auto auto defaults voldmanaged=sdcard1:auto
# Full disk encryption has less effect on rk3326, so default to enable this.
-/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065 latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,quota,formattable,reservedsize=128M,checkpoint=fs
+#/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065 latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,quota,formattable,reservedsize=128M,checkpoint=fs
# for ext4
-#/dev/block/by-name/userdata /data ext4 discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1 latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M,checkpoint=block
+/dev/block/by-name/userdata /data ext4 discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1 latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M,checkpoint=block
device/rockchip/rk356x$ git diff
diff --git a/rk3566_r/recovery.fstab b/rk3566_r/recovery.fstab
index 7532217..cf789ac 100755
--- a/rk3566_r/recovery.fstab
+++ b/rk3566_r/recovery.fstab
@@ -7,7 +7,7 @@
/dev/block/by-name/odm /odm ext4 defaults defaults
/dev/block/by-name/cache /cache ext4 defaults defaults
/dev/block/by-name/metadata /metadata ext4 defaults defaults
-/dev/block/by-name/userdata /data f2fs defaults defaults
+/dev/block/by-name/userdata /data ext4 defaults defaults
/dev/block/by-name/cust /cust ext4 defaults defaults
/dev/block/by-name/custom /custom ext4 defaults defaults
/dev/block/by-name/radical_update /radical_update ext4 defaults defaults
```

## Animation, performance de l'application et diagnostic GPU {#animation-app-performance-and-gpu-diagnosis}

Pour l'animation et les tonalités de démarrage/de chute, voir RKDocs/android/Rockchip_Introduction_Android_Power_On_Off_Animation_and_Tone_Customization_CN&EN.pdf. Les paquets en mode Performance vont dans device/rockchip/rk3xxx/package_performance.xml; obtenir des noms avec le badging dump aapt (file_path.apk). mode1 permet l'accélération,0 le désactive; le fichier est emballé dans le firmware. Les extraits d'antitu originaux ci-dessous contiennent des espacements XML mal formés/slashs et une ligne de paquet complet en double; conservés pour traçabilité, pas un fichier XML prêt. Pour le dépannage initial du GPU, voir RKDocs/android/Rockchip_User_Guide_Dr.G_CN&EN.pdf.

```text
< app package="com.antutu.ABenchMark"mode="1"/>
< app package="com.antutu.benchmark.full"mode="1"\/>
< app package="com.antutu.benchmark.full"mode="1"\/>
```

## OTP/effusé et état programmé {#otpefuse-and-programmed-status}

| Tapez | Liste des puces sources |
| --- | --- |
| OTP | RK3326, PX30, RK3566, RK3568, RK3588 |
| EFUSE | RK3288, RK3368, RK3399 |

EN liste également RK3568S pour OTP; CN ne le fait pas. Préserver cette différence littérale comme une source non vérifiée plutôt que de la changer silencieusement en une autre puce. Référence de signature/programmation du firmware:RKDocs/common/security/Rockchip-Secure-Boot-Application-Note-V1.9.pdf. Kernel cmdline fuse.programed transmet l'état:1 signifie firmware signé de démarrage sécurisé et matériel programmé;0 signifie firmware signé mais matériel non programmé. En cas d'absence, le micrologiciel peut être désigné (Miniloader ne passe pas), ou Miniloader peut être trop vieux. L'absence seule ne prouve pas que le matériel n'est pas programmé.

## SELinux et avertissement de cohérence de démarrage {#selinux-and-startup-consistency-warning}

BOARD_SELINUX_ENFORCING=false désactive l'application; true l'autorise. La désactivation de l'application affaiblit la protection et n'est pas une recommandation par défaut de production. L'avertissement de démarrage -problème interne - est composé de deux causes : des empreintes système/boot/vendor mal appariées, ou une configuration IO-debug. Utilisez la compilation du noyau normal documentée pour supprimer la configuration de déboguement des IO lorsque cela est inutile. La source donne également un correctif pour masquer l'avertissement des projets de déboguement des OI; cela ne corrige pas les firmwares incohérents. Son expression Java si (0 && ...) est invalide Java et est conservée uniquement comme défaut source, pas comme patch de travail. Correction de l'inadéquation sous-jacente et examen de tout changement de débogage seulement.

```diff
device/rockchip/common$
--- a/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -67,7 +67,7 @@ endif
# Enable android verified boot 2.0
BOARD_AVB_ENABLE ?= false
-BOARD_SELINUX_ENFORCING ?= false
+BOARD_SELINUX_ENFORCING ?= true
```

```diff
diff --git a/services/core/java/com/android/server/wm/ActivityTaskManagerService.java b/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
index 595c340..d4e495a 100644
--- a/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
+++ b/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
@@ -6555,7 +6555,7 @@ public class ActivityTaskManagerService extends
IActivityTaskManager.Stub {
} catch (RemoteException e) {
}
- if (!Build.isBuildConsistent()) {
+ if (0 && !Build.isBuildConsistent()) {
Slog.e(TAG, "Build fingerprint is not consistent, warning user");
mUiHandler.post(() -> {
if (mShowDialogs) {
```

## Paramètres Ethernet, débogage AVB et IO {#ethernet-settings-avb-and-io-debugging}

Les paramètres Ethernet sont absents par défaut; ajouter BOARD_HS_ETHERNET=true comme ci-dessous. Procédures AVB/de démarrage de sécurité:RKDocs/common/security/RK356X_SecurityBoot_And_AVB_instructions_CN.pdf. IO dépend de DEVMEM, désactivé par défaut. Pour une construction de débogage contrôlée supprimer --# CONFIG_DEVMEM n'est pas set--de-mkcombinedroot/configs/android-14.config ou android-14-go.config pour GO; les constructions Android ont également besoin des deux patchs noyau/configs ci-dessous. L'accès direct à la mémoire physique affaiblit l'isolement; ne permettent pas indifféremment la production.

```diff
--- a/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -146,3 +146,6 @@ endif
ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
DEVICE_MANIFEST_FILE := device/rockchip/$(TARGET_BOARD_PLATFORM)/manifest_ab.xml
endif
+# for ethernet
+BOARD_HS_ETHERNET := true
```

```diff
cd rk3562_Android14.0/kernel/configs
diff --git a/android-6.1/android-base.config b/android-6.1/android-base.config
index 5de76f0..6dcdf86 100644
--- a/android-6.1/android-base.config
+++ b/android-6.1/android-base.config
@@ -2,7 +2,6 @@
# CONFIG_ANDROID_LOW_MEMORY_KILLER is not set
# CONFIG_ANDROID_PARANOID_NETWORK is not set
# CONFIG_BPFILTER is not set
-# CONFIG_DEVMEM is not set
# CONFIG_FHANDLE is not set
# CONFIG_FW_CACHE is not set
# CONFIG_IP6_NF_NAT is not set
wlq@sys2206:~/rk3562_Android14.0/kernel/configs$ git diff
diff --git a/u/android-6.1/android-base.config b/u/android-6.1/android-base.config
index 29b9e98..c1b21cf 100644
--- a/u/android-6.1/android-base.config
+++ b/u/android-6.1/android-base.config
@@ -2,7 +2,6 @@
# CONFIG_ANDROID_LOW_MEMORY_KILLER is not set
# CONFIG_ANDROID_PARANOID_NETWORK is not set
# CONFIG_BPFILTER is not set
-# CONFIG_DEVMEM is not set
# CONFIG_FHANDLE is not set
# CONFIG_FW_CACHE is not set
# CONFIG_IP6_NF_NAT is not set
```

## SN, LZ4 et fonctionnalités supplémentaires {#sn-lz4-and-additional-features}

SN doit commencer par une lettre et être au plus14octets. Une erreur LZ4 de compilation du noyau peut signifier que l'hôte LZ4 est trop vieux; source nécessite1.8.3+. Vérifiez lz4 -v. Il propose d'écraser /usr/bin/lz4 avec le binaire construit par Android; cela modifie un outil géré par système, donc examiner la compatibilité et préserver les options de récupération avant de l'appliquer. La sortie de version source dit aussi -refuser de lire depuis une console.

![Erreur de construction de LZ4](/docs/rockchip-android14-sdk/images/lz4-error-en.webp)

Erreur de construction de LZ4 - Figure source originale; page 56 (EN) en format PDF.

```text
wlq@ubuntu:~$ lz4 -v
*** LZ4 command line interface 64-bits v1.8.3, by Yann Collet ***
refusing to read from a console
```

```sh
sudo cp out/host/linux-x86/bin/lz4 /usr/bin/lz4
```

| Caractéristique | Référence |
| --- | --- |
| Samba | RKDocs/android/Rockchip_Introduction_Android_Samba_CN.pdf |
| Démarreur NFS | RKDocs/android/patches/customized_functions/nfs_boot_patch_v1.1.0.zip |
| Affichages/touches indépendants | RKDocs/android/patches/customized_functions/Android11异显开发说明.zip |
| Affichage audio indépendant | RKDocs/android/patches/customized_functions/Dual_Audio_v1.0.zip |

RK3528 DDR4BIT exemple de chargeur PCB ne change que FlashData à la variante4BIT ci-dessous. Sa présence n'ajoute pas RK3528 à la table de puces supportée par SDK.

```diff
diff --git a/RKBOOT/RK3528MINIALL.ini b/RKBOOT/RK3528MINIALL.ini
index a7e3779..6a952cf 100644
--- a/RKBOOT/RK3528MINIALL.ini
+++ b/RKBOOT/RK3528MINIALL.ini
@@ -14,7 +14,7 @@ Path1=bin/rk35/rk3528_usbplug_v1.03.bin
NUM=2
LOADER1=FlashData
LOADER2=FlashBoot
-FlashData=bin/rk35/rk3528_ddr_1056MHz_v1.05.bin
+FlashData=bin/rk35/rk3528_ddr_1056MHz_4BIT_PCB_v1.05.bin
```

## Annexe A : Environnement historique de construction {#appendix-a-historical-build-environment}

Cette annexe est reproduite à partir d'un ancien guide de l'environnement du POSA et reste en anglais même dans le PDF chinois. Ses énoncés Ubuntu14.04/15.04, JDK8 et Mac sont historiques, non validés Android14 besoins d'hôte; le guide GKI nécessite séparément Ubuntu20.04+. Ne traitez pas les anciennes instructions de paquet comme une recommandation d'installation courante. La source dit Linux ou Mac OS, pas Windows, et les références -Life d'un Patch-- pour review/update workflow. Ses signes dollar distinguent les invites des commandes; web -Cliquer pour copier -/triple-click instructions sont copiées source guidance UI, pas les fonctionnalités de cet article.

Choisissez une branche source d'abord parce que les exigences environnementales dépendent de elle; -Les numéros de construction listent les branches. Le téléchargement principal de la source omet une spécification de branche. Ses instructions Linux prétendent être applicables à toutes les branches/master et aux tests internes historiques sur Ubuntu LTS14.04 et les tests Debian; d'autres distributions peuvent fournir les outils. Gingerbread2.3.x et plus récent nécessitent un environnement 64 bits, les anciennes versions pourraient utiliser32 bits. Il fait référence à -Requirements pour toutes les exigences matérielles/logiciels et la configuration Ubuntu/Mac. AOSP master comprend OpenJDK préconstruit sous prebuilts/jdk/; les branches plus anciennes ont besoin d'une installation OpenJDK séparée et de la correspondance --Requirements JDK.

Pour Ubuntu≥15.04, les commandes historiques installent OpenJDK8. Pour14.04 la source dit que les paquets OpenJDK8 supportés étaient indisponibles, mais15.04 paquets ont fonctionné, contrairement à15.10/16.04 paquets utilisant cette procédure. Téléchargez ces fichiers .deb 64 bits depuis old-releases.ubuntu.com et comparez SHA256; aucun téléchargement n'a été effectué ici.

```sh
sudo apt-get update
sudo apt-get install openjdk-8-jdk
```

| Forfait | SHA256 |
| --- | --- |
| ouvertjdk-8-jre-headless_8u45-b14-1_amd64.deb | 0f5aba8db39088283b51e00054813063173a4d8809f70033976f83e214ab56c0 |
| ouvertjdk-8-jre_8u45-b14-1_amd64.deb | 9ef76c4562d39432b69baf6c18f199707c5c56a5b4566847df908b7d74e15849 |
| ouvertjdk-8-jdk_8u45-b14-1_amd64.deb | 6e47215cf6205aa829e6a0a64985075bd29d1f428a4006a80c9db371c2fc3c4c |

Exécutez dpkg séparément pour chaque paquet téléchargé; les erreurs de dépendance manquantes sont réparées avec apt-get -f install. Sélectionne par défaut java/javac avec des mises à jour alternatives. Le PDF concaténe les deux commandes; elles sont séparées ci-dessous. Pour construire des erreurs de version Java, il fait référence à -Wrong Java version.

```sh
sha256sum {downloaded.deb file}
sudo apt-get update
sudo dpkg -i {downloaded.deb file}
sudo apt-get -f install
sudo update-alternatives --config java
sudo update-alternatives --config javac
```

Historique64-bit Ubuntu14.04 liste de dépendances suit. Le CN comprend également libssl-dev, liblz4-tool et python-dev, absents de EN. L'analyse de la politique de SELinux nécessite en outre python-networkx; les utilisateurs de LDAP exécutant des tests ART hôte ont besoin de libnss-sss:i386.

```sh
sudo apt-get install git-core gnupg flex bison gperf build-essential zip curl zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z-dev ccache libgl1-mesa-dev libxml2-utils xsltproc unzip python-pyelftools python3-pyelftools device-tree-compiler libfdt-dev libfdt1 libssl-dev liblz4-tool python-dev
```

La règle historique GNU/Linux USB accorde un accès utilisateur régulier nommé. Comme root create /etc/udev/rules.d/51-android.rules et remplace <username> avec l'utilisateur autorisé, puis reconnectez l'appareil pour que les règles s'appliquent. Il a été rapporté pour travailler sur Ubuntu8.04.x/10.04.x; d'autres versions peuvent avoir besoin de configuration différente. Référence:http://source.android.com/source/initializing.html.

```text
# adb protocol on passion (Rockchip products)
SUBSYSTEM=="usb", ATTR{idVendor}=="2207", ATTR{idProduct}=="0010", MODE="0600", OWNER="<username>"
```

## Annexe B: Clés SSH {#appendix-b-ssh-keys}

B-1 : générer une clé RSA, remplaçant user@host par votre email. Gardez id_rsa et sa phrase de passe privée; envoyez seulement id_rsa.pub à l'administrateur du serveur de version SDK. Les captures d'écran sont des exemples originaux, pas des clés générées pour cette tâche.

```sh
ssh-keygen -t rsa -C "user@host"
```

![Exemple de génération de clés RSA](/docs/rockchip-android14-sdk/images/keygen-en.webp)

Exemple de génération de clés RSA - Figure source originale; PDF page 60 (EN).

![Généré des noms de fichiers clés](/docs/rockchip-android14-sdk/images/public-key-en.webp)

Noms de clés générés - Figure source originale; page 60 (EN) PDF.

B-2: installez le porte-clés et ajoutez sa ligne d'évaluation à ~/.bashrc. Re-connecter et entrer la phrase de passe de génération clé si une seule existe. id_rsa nomme le fichier à clé privée. Évitez le sudo/root pour l'utilisation courante des clés à moins que vous ne compreniez les différences de propriété et d'agent qui en résultent.

```sh
sudo aptitude install keychain
vim ~/.bashrc
# Add to ~/.bashrc:
eval `keychain --eval ~/.ssh/id_rsa`
```

B-3 : la source décrit l'utilisation de la même identité sur plusieurs machines autorisées en copiant en toute sécurité id_rsa à ~/.ssh/id_rsa sur la cible. Cela étend le même titre de compétence privé; ne jamais l'envoyer à des tiers ou à des machines non fiables. Une mauvaise clé privée produit l'échec d'authentification montré; l'identité correcte permet le clonage. Pour l'erreur source -Agent a admis la défaillance à signer en utilisant la clé , lancez ssh-add ~/.ssh/id_rsa.

![Erreur d'identité/d'authentification erronée](/docs/rockchip-android14-sdk/images/wrong-key-en.webp)

Erreur d'identité/d'authentification erronée - Figure source originale; page 61 (EN) en format PDF.

![Clone avec la bonne identité](/docs/rockchip-android14-sdk/images/clone-success-en.webp)

Clone avec la bonne identité - Figure source originale; PDF page 61 (EN).

```sh
ssh-add ~/.ssh/id_rsa
```

B-4: consulter l'homme ssh_config. Le système source copie ssh_config à ~/.ssh/config puis le modifie pour utiliser ~/.ssh1/id_rsa comme IdentityFile, changement d'identité. Préserver toute configuration utilisateur existante avant d'adapter cet exemple; copier dessus écraserait les paramètres.

```text
man ssh_config
cp /etc/ssh/ssh_config ~/.ssh/config
vi .ssh/config
# Relevant ssh_config directive:
IdentityFile ~/.ssh1/id_rsa
```

![Manuel ssh_config](/docs/rockchip-android14-sdk/images/ssh-manual-en.webp)

Manuel ssh_config - Figure source originale; PDF page 62 (EN).

![Fichier d'identité alternatif](/docs/rockchip-android14-sdk/images/ssh-config-en.webp)

Fichier d'identité alternatif - Figure source originale; PDF page 62 (EN).

B-5: le serveur peut surveiller les nombres/IP de téléchargement par clé et désactiver les privilèges de téléchargement sur une utilisation anormale. Protégez la clé privée et ne la réautorisez pas à des tiers. B-6: générer la clé publique comme ci-dessus et envoyer le fichier à clé publique à fae@rock-chips.com pour demander un accès au téléchargement SDK. Aucun courriel, aucune génération de clés ou demande d'accès n'a été effectué ici.

{% endraw %}
