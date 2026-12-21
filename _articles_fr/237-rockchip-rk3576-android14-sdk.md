---
title: Rockchip RK3576 Android 14 SDK Guide complet de développement
description: Rockchip RK3576 Android 14 SDK Complete Development Guide — V1.0.0, RKR4, GKI, ADB, DTS, FAQ
excerpt: Rockchip RK3576 Android 14 SDK Guide complet de développement
translation_key: 237-rockchip-rk3576-android14-sdk
slug: 237-rockchip-rk3576-android14-sdk
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- RK3576
- Android14
- SDK
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RK3576 Android 14 SDK Guide complet de développement

Référence de la plateforme ArmSoM : cet article présente le contenu technique complet du fabricant RK3576 Android 14 SDK V1.0.0 guide, pas une procédure de flashing ArmSoM validée matériellement. Vérifiez la mise en page SoC, schématique, DTS, SDK et stockage avant l'adaptation. Aucun essai matériel n'a été effectué; les captures d'écran source, les conseils de performance et les exemples ne sont pas des mesures ArmSoM. Sauvegarder avant de clignoter ou de modifier la partition. Les codes originaux et les exemples historiques sont conservés; les différences et les risques importants sont énumérés à la fin.

Les blocs de code sont des transcriptions source ligne par ligne qui conservent l'emballage PDF, les citations typographiques et les tirets. De longues commandes/pliquettes peuvent être enveloppées et ne doivent pas être collées aveuglément. Par exemple, l'appendice associe deux commandes de mise à jour-alternatives dans `--config javasudo`; vérifiez séparément `sudo update-alternatives --config java` et `sudo update-alternatives --config javac`. Linux_Upgrade_Tool_v2.26 dans la sortie d'aide est un ancien exemple; les exigences RK3576 spécifient au moins 2,30.

## Téléchargement et construction du SDK RK3576 Android 14 {#downloading-and-building-the-rk3576-android-14-sdk}

### Téléchargement du code source {#downloading-the-source-code}

#### Adresse de téléchargement {#download-address}

```text
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo
-u https://gerrit.rock-chips.com:8443/Android_U/manifests -b rk3576 -m
Android14.xml
```

Si vous demandez l'autorisation Express, l'adresse de téléchargement est la suivante :

```text
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo
-u https://gerrit.rock-chips.com:8443/Android_U/manifests -b rk3576 -m
Android14_Express.xml
```

#### Téléchargement du miroir du serveur {#download-server-mirroring}

```text
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo
-u https://gerrit.rock-chips.com:8443/Android_U/manifests -b rk3576 -m
Android14.xml --mirror
```

Si vous demandez l'autorisation Express, l'adresse de téléchargement est la suivante :

```text
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo
-u https://gerrit.rock-chips.com:8443/Android_U/manifests -b rk3576 -m
Android14_Express.xml --mirror
```

Remarque : repo est un script qui invoque git développé par Google en utilisant le script Python, et principalement utilisé pour télécharger, gérer la lib logiciel de projet Android. L'adresse de téléchargement est la suivante:

```text
git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo
```

Généralement, Rockchip contact FAE fournira le paquet initial compressé de la version correspondante SDK afin d'aider les clients à acquérir le code source SDK rapidement. Prenez Rockchip_Android14.0_SDK_RELEASE.tar.gz.* comme exemple, vous pouvez synchroniser le code source par la commande suivante après avoir obtenu le paquet initial :

```text
mkdir RK3576_Android14.0_SDK_RELEASE
cat RK3576_Android14.0_SDK_RELEASE.tar.gz* | tar -zx -C
RK3576_Android14.0_SDK_RELEASE
cd RK3576_Android14.0_SDK_RELEASE
.repo/repo/repo sync -l
.repo/repo/repo sync -c
```

### Configurez votre propre serveur de code repo {#set-up-your-own-repo-code-server}

#### Environnement {#environment}

Vous pouvez installer opensh-server pour la connexion à distance, git pour la gestion de projet, et porte-clés pour les outils de gestion de clé publique et privée.

```text
sudo apt-get install openssh-server git keychain
```

#### Mettre en place la gitolite {#set-up-gitolite}

##### Fonction côté serveur {#server-side-operation}

Prenez l'adresse du serveur : 10.10.10.206 comme exemple de description.

1. créer un compte git & #160;:

```text
sudo adduser --system --shell /bin/bash --group git
sudo passwd git
```

2. Se connecter au serveur en tant que compte «git»;

3. s'assurer que '~/.ssh/authorized_keys' est vide ou inexistant;

4. Copier la clé publique de l'administrateur du serveur sur '~/ yourname.pub';

5. Télécharger le code source gitolite;

```text
git clone https://github.com/sitaramc/gitolite.git
```

6. Créer un répertoire bin dans le répertoire utilisateur git;

```text
mkdir -p ~/bin
```

7. Veuillez exécuter les commandes suivantes pour installer gitolite, et la méthode d'installation est différente pour différentes versions. Veuillez consulter la documentation dans le code source:

```text
gitolite/install -to ~/bin
```

8. Définissez l'administrateur.

```text
~/bin/gitolite setup -pk YourName.pub
```

##### Opération côté client {#client-side-operation}

1. entrepôt de gestion gitolite clone du serveur;

```text
git clone ssh://git@10.10.10.206/gitolite-admin.git
```

2. Ajouter la clé publique de l'utilisateur au répertoire gitolite;

```text
cp username.pub keydir/username.pub
```

3. Ajouter un utilisateur administrateur.

```text
vi conf/gitolite.conf
@admin = admin1 admin2 admin3
repo gitolite-admin
RW+     =   @admin
```

#### Configuration du miroir de repo {#set-up-repo-mirror}

##### Fonction côté serveur {#server-side-operation-1}

1. Se connecter au serveur en tant que compte «git»;

2. Télécharger l'outil repo dans le répertoire racine;

```text
git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo
```

3. Créer un nouveau répertoire RK_Android14_mirror;

```text
mkdir RK_Android14_mirror
```

4. Entrez le répertoire RK_Android14_mirror;

```text
cd RK_Android14_mirror
```

5. Télécharger RK Android14 SDK miroir;

```text
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo
-u https://gerrit.rock-chips.com:8443/Android_U/manifests -b rk3576 -m
Android14.xml --mirror
```

6. Créer des permissions de groupe d'entrepôt.

```text
.repo/repo/repo list -n > android_u.conf
sed -i 's/^/@android_t = RK_Android14_mirror\/&/g' android_u.conf
```

##### Opération côté client {#client-side-operation-1}

1. Copier android_u.conf sur le serveur vers ·gitolite-admin/conf/· sur le côté client;

2. Ajouter les permissions de groupe.

```text
vi conf/android_u.conf
@usergroup = user1 user2 user3
repo @android_u
R   = @usergroup
RW+ = @admin
```

```text
vi conf/gitolite.conf
include "android_u.conf"
```

3. Créez votre propre nouvel entrepôt de manifestes.

```text
vi conf/android_u.conf
@android_u = Android_T/manifests_xxx
```

#### Opération côté client {#client-side-operation-2}

1. Télécharger l'entrepôt manifests_xxx côté client; Télécharger l'entrepôt manifests_xxx.git sur autre côté client

```text
git clone ssh://git@10.10.10.206/Android_u/manifests_xxx.git
```

2. Télécharger l'entrepôt original des manifestes côté client;

```text
git clone ssh://git@10.10.10.206/Android_U/manifests.git
```

3. Soumettre le fichier manifest.xml à l'entrepôt manifest_xxx nouvellement créé; Copier les fichiers ci-dessous les manifestes originaux à la manifests_xxx

```text
cd manifests_xxx
cp -rf manifests/*.xml manifests_xxx/
```

vérifier les fichiers de copie

```text
git status

 Android14.xml
 Android14_Express.xml
 default.xml
 include/rk3576_repository.xml
 include/rk_checkout_from_aosp.xml
 include/rk_modules_repository.xml
 remote.xml
 remove_u.xml
 remove_unused.xml
```

Engagements locaux

```text
git add -A
git commit -m "init xxx"
```

Poussez vers la branche distante

```text
git push origin master:master
```

4. Créez votre propre lien de téléchargement de code. Télécharger l'outil repo dans le répertoire racine

```text
git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo
```

Après avoir suivi les étapes ci-dessus, votre propre lien de téléchargement de code est le suivant:

```text
mkdir Android14
cd Android14
~/repo/repo init -u ssh://git@10.10.10.206/Android_U/manifests_xxx.git -m
Android14.xml
```

Vous pouvez compléter votre propre configuration de serveur de repo avec les étapes ci-dessus, et vous pouvez partager vos liens de serveur de code avec vos collègues pour travailler ensemble.

### Gestion du code {#code-management}

Après avoir configuré le serveur de code avec les étapes ci-dessus, la plupart des entrepôts de code utilisent les branches par défaut de RK. Si certains entrepôts doivent modifier leurs propres codes, vous pouvez vous référer aux étapes suivantes pour l'opération.

#### Changez vos propres branches de code {#switch-your-own-code-branches}

1. Entrez l'entrepôt de code qui doit être modifié, et nous prenons le répertoire du noyau comme exemple pour illustrer;

```text
cd kernel-6.1
```

2. Changer une branche locale;

```text
git checkout remotes/m/master -b xxx_branch
```

3. Pousser xxx_branch sur le serveur distant;

```text
git push rk29 xxx_branch:xxx_branch
```

Là-dedans, rk29 est distant, qui peut être complété automatiquement par la touche tab directement

4. Entrez le répertoire .repo/manifests et modifiez la branche qui est désignée par manifeste; Entrer le répertoire .repo/manifests, et vous pouvez trouver l'emplacement du manifeste correspondant à l'entrepôt du noyau par le noyau grep

```text
cd .repo/manifests
```

```text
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
-  <project path="kernel" name="rk/kernel" remote="rk29"
revision="refs/tags/android-14.0-mid-rkr1"/>
+  <project path="kernel" name="rk/kernel" remote="rk29" revision="xxx_branch"/>

   <project path="bootable/recovery/rkupdate"
name="platform/bootable/recovery/rk_update" remote="rk"
revision="refs/tags/android-14.0-mid-rkr1"/>
   <project path="bootable/recovery/rkutility"
name="platform/bootable/recovery/rk_utility" remote="rk"
revision="refs/tags/android-14.0-mid-rkr1"/>
```

5. Soumettre le manifeste modifié à la branche distante.

```text
git add include/rk_modules_repository.xml
git commit -m "change kernel branch on xxx_branch"
git push origin default:master
```

Après avoir soumis un manifeste, d'autres collègues peuvent synchroniser les codes du noyau de vos propres branches.

#### Modification du code soumise {#code-modification-submittal}

Après avoir commuté des branches selon les étapes ci-dessus, vous pouvez effectuer votre modification sur vos branches et les pousser directement vers le xxx_branch.

#### Synchroniser les codes RK {#synchronize-rk-codes}

1. Il est nécessaire de synchroniser les codes RK sur le côté serveur;

```text
cd RK_Android14_mirror
```

```text
.repo/repo/repo sync -c
```

2. Les manifestes que RK modifie sont combinés par côté client; Télécharger l'entrepôt original des manifestes de RK;

```text
git clone //10.10.10.206/wlq/test/manifests.git
```

Les manifestes (d'origine RK) et le manifests_xxx (votre) sont comparés aux outils de contraste pour combiner les différentes parties que RK modifie à vos propres entrepôts (modifier principalement l'étiquette, ajouter et retirer l'entrepôt, etc.) Après comparaison et confirmation, la modification sera poussée au manifests_xxx. Vous pouvez également confirmer quels entrepôts sont modifiés dans cette étape, et dans la prochaine étape vous combinerez les entrepôts modifiés.

3. Les répertoires commutés des branches par vous-mêmes doivent pousser la fusion que RK modifie à vos propres branches manuellement. Prenons le noyau comme exemple : Vérifiez les branches distantes pointues à l'heure actuelle

```text
wlq@wlq:~/home1/test2/kernel-6.1$ git branch -av
* android-11.0-mid-rkr7   0bde59fad73a ARM: configs: rockchip_defconfig enable
ION_CMA_HEAP
  xxx_branch              0bde59fad73a ARM: configs: rockchip_defconfig enable
ION_CMA_HEAP
  remotes/m/master        -> rk29/xxx_branch
  remotes/rk29/xxx_branch 0bde59fad73a ARM: configs: rockchip_defconfig enable
ION_CMA_HEAP
```

Vous pouvez trouver que la branche pointée à l'heure actuelle est : distants/m/master -> rk29/xxx_branch Créez une branche locale (switchez depuis votre propre branche distante)

```text
git checkout remotes/m/xxx_branch -b local_xxx_branch
```

Consultez la dernière TAG publiée actuellement par RK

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

Vous pouvez trouver la dernière balise de Android14 est actuellement android- 14.0-mid-rkr1 combiner android-1.4.0-mid-rkr1 à la branche locale

```text
git merge android-14.0-mid-rkr1
```

Vérifiez s'il y a un conflit. En cas de conflit, résoudre le conflit d'abord. Vous pouvez exécuter l'étape suivante quand il n'y a pas de conflit. Poussez les codes qui ont été combinés à la branche distante

```text
git push rk29 local_xxx_branch:xxx_branch
```

Les autres répertoires peuvent être combinés et soumis de cette manière

#### description du chemin de code du noyau {#kernel-code-path-description}

Android14 prend en charge la version 6.1 du noyau, code source du noyau dans le répertoire du noyau-6.1,

#### Compilation de codes {#code-compiling}

##### Déjeuner Description {#lunch-item-description}

| repas | le plus petit adapté | autre description |
| --- | --- | --- |
| Utilisateur rk3576_u | RK3576 | Convient pour les produits Android 14, compatible avec le matériel de carte de développement RK3576, compilé comme version utilisateur, utilisé en production, système Android prend en charge 64-bit et 32-bit |
| rk3576_u-userdebug | RK3576 | Convient pour les produits Android 14, matériel adapté pour RK3576 carte de développement, compilé comme version debug utilisateur, utilisé pour le développement et le débogage, système Android prend en charge 64-bit et 32-bit |

##### Une commande de compilation de clé {#one-key-compiling-command}

```text
./build.sh -UKAup
（ WHERE: -U = build uboot
       -C = build kernel with Clang
       -K = build kernel
       -A = build android
       -p = will build packaging in IMAGE
       -o = build OTA package
       -u = build update.img
       -v = build android with 'user' or 'userdebug'
       -d = huild kernel dts name
       -V = build version
       -J = build jobs
   ------------you can use according to the requirement, no need to record
uboot/kernel compiling commands------------------
 ）

============================================================
Please remember to set the environment variable before using the one key
compiling command, and select the platform to be compiled, for example:
source build/envsetup.sh
lunch rk3588_t-userdebug
============================================================
```

#### Compilation du résumé de la commande {#compiling-command-summary}

| Soc | type | Modèle de référence | Android | une clé compilant | compilation du noyau | compilation uboot |
| --- | --- | --- | --- | --- | --- | --- |
| RK3576 | EVB | rk3576-evb1-v10 | build/envsetup.sh;lunch rk3576_u-userdebug | ./build.sh - AUCKU | ./build.sh -K | ./build.sh -U |

#### GKI {#gki}

Pour activer la fonctionnalité GKI (Générique Kernel Image) sur la plate-forme RK3576, suivez les étapes suivantes :

```text
wlq@sys2206:~/b0_A14_bringup/device/rockchip/rk3576$ git diff
diff --git a/rk3576_u/BoardConfig.mk b/rk3576_u/BoardConfig.mk
index eb52fb6..f59df62 100755
--- a/rk3576_u/BoardConfig.mk
+++ b/rk3576_u/BoardConfig.mk
```

```text
@@ -14,7 +14,7 @@
 # limitations under the License.
 #
 BUILD_WITH_GO_OPT := false
-BOARD_BUILD_GKI := false
+BOARD_BUILD_GKI := true

 BOARD_GRAVITY_SENSOR_SUPPORT := true
```

Après BOARD_BUILD_GKI := false, la fonction AB se ferme automatiquement. Veuillez vous référer au document sur les détails de l'ICG: RKDocs/android/-Rockchip_Developer_Guide_Android14_GKI_CN

#### Autres instructions de compilation {#other-compiling-instruction}

##### Android14.0 ne peut pas directement flasher kernel.img et resource.img {#android140-cannot-directly-flash-kernelimg-and-resourceimg}

La compilation suivante n'est applicable qu'aux non-GKI. Pour GKI, veuillez vous référer au document RKDocs/android/-Rockchip_Developer_Guide_Android14_GKI_CN. Les kernel.img et resource.img d'Android 14.0 sont inclus dans le boot.img. Pour compiler le noyau, utilisez la commande build.sh -AK. Après compilation, gravez le boot.img sous rockdev. Ce processus implique de recompiler Android, donc le temps de compilation sera relativement long. Il est recommandé d'utiliser la méthode suivante pour compiler le noyau séparément. Compiler le noyau séparément pour générer boot.img Principe de compilation : Remplacer les kernel.img et resource.img compilés dans le répertoire du noyau par l'ancien boot.img. En prenant le prototype RK3576 comme exemple, remplacez les boot.img et DTS correspondants lors de la compilation. Ici, BOOT_IMG=../rockdev/Image-rk3576_u/boot.img spécifie le chemin de l'ancien boot.img. La commande est la suivante : Exporter le cang vers l'environnement

```text
cd kernel-6.1
export PATH=../prebuilts/clang/host/linux-x86/clang-r487747c/bin:$PATH
alias msk='make CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 LLVM_IAS=1'
```

```text
rk3576:
msk ARCH=arm64 rockchip_defconfig android-14.config rk3576.config && msk
ARCH=arm64 BOOT_IMG=../rockdev/Image-rk3576_u/boot.img rk3576-evb1-v10.img -j32
```

Vous pouvez flasher boot.img sous le catalogue du noyau-6.1 directement à la position de démarrage de la machine après la compilation, et s'il vous plaît charger la table de partition(parameter.txt) lors de la clignote, de peur de clignoter au mauvais endroit.

#### Image clignotante {#image-flashing}

##### Outil clignotant d'image {#image-flashing-tool}

Android14 nécessite de mettre à jour le pilote USB DriverAssistant à la version V5.1.1. Vous pouvez consulter le chapitre de l'instruction d'outil pour faire la mise à jour. Outil de flashage Windows: L'outil de gravure du firmware pour la plate-forme RK3576 sur Windows nécessite l'utilisation de la version

3.28 ou plus.

```text
RKTools/windows/AndroidTool/AndroidTool_Release_v3.28
```

![Figure technique originale 1](/docs/rockchip-rk3576-android14-sdk/assets/en-p014-figure-01.webp)

Outil de programmation Linux : le firmware clignotant sur la plate-forme RK3576 nécessite la version 2.30 ou ultérieure de l'outil de mise à niveau Linux. Emplacement de l'outil : `RKTools/linux/Linux_Upgrade_Tool/Linux_Upgrade_Tool_v2.30`.

Le chapitre de l'instruction d'outil contient plus de détails.

##### Instructions pour l'image {#image-instruction}

Après la compilation complète, il générera les fichiers suivants:

```text
rockdev/Image-rk3576_u/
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

Il suffit de flasher les fichiers suivants:

```text
rockdev/Image-rk3576_u/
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

ou vous pouvez directement flasher update.img

##### Instructions pour l'image {#image-instruction-1}

| Image | Instruction |
| --- | --- |
| boot.img | y compris ramdis ,kernel ,dtb |
| boot-debug.img | la différence entre boot.img et boot-debug.img est que l'image de l'utilisateur peut flasher cette boot.img pour faire une opération racine |
| dtbo.img | Les superpositions de l'arbre des périphériques se réfèrent à l'instruction du chapitre dtbo plus tard |
| config.cfg | le fichier de configuration de l'outil flash, vous pouvez charger directement les options nécessaires pour être clignoté pour l'outil flash |
| MiniLoaderAll.bin | y compris le chargeur de premier niveau |
| misc.img | y compris les informations de symbole de démarrage de la récupération-wipe, après avoir clignoté il entrera la récupération |
| parameter.txt | y compris les informations sur la partition |
| pcba_small_misc.img | y compris les informations de symbole de démarrage pcba, après avoir clignoté il entrera dans le mode pcba simple |
| pcba_whole_misc.img | y compris les informations de symbole de démarrage pcba, après avoir clignoté il entrera en mode pcba complet |
| recovery.img | y compris les râles de récupération |
| super.img | y compris le contenu des partitions système odm- |
| trust.img | y compris BL31 -BL32 qui ne sont pas générés pour RK3566/RK3568, aucun besoin de flash |
| uboot.img | y compris l'image uboot |
| vbmeta.img | y compris les informations de vérification avb, utilisées pour la vérification AVB |
| update.img | y compris les fichiers img ci-dessus à clignoter, peut être utilisé pour l'outil pour flasher directement le paquet entier de l'image |

#### Image générique du noyau (GKI) {#generic-kernel-imagegki}

Tous les produits Android 14 qui certifient GMS et EDLA sont obligés d'utiliser GKI pour le noyau, veuillez vous référer au document de configuration et de compilation de GKI: RKDocs/android/Rockchip_Developer_Guide_Android14_GKI_CN.pdf

#### Utiliser fastboot pour flasher la partition dynamique {#use-fastboot-to-flash-dynamic-partition}

Le nouvel appareil avec R supporte la partition dynamique, et supprime déjà les partitions system/vendor/odm/product/system_ext. S'il vous plaît flash super.img. Utiliser fastbootd peut flasher système/vendor/odm seul. La version de adb et fastboot devrait être la dernière. SDK fournit le paquet d'outils compilé:

```text
RKTools/linux/Linux_adb_fastboot (Linux_x86 version)
RKTools/windows/adb_fastboot (Windows_x86 version)
```

Utilisez la commande pour flasher la partition dynamique :

```text
adb reboot fastboot
fastboot flash vendor vendor.img
fastboot flash system system.img
fastboot flash odm odm.img
```

Remarque : Après avoir entré en mode fastbootd, les informations relatives de l'appareil seront affichées sur l'écran, comme indiqué ci-dessous :

![Figure technique originale 2](/docs/rockchip-rk3576-android14-sdk/assets/en-p016-figure-01.webp)

Remarque: veuillez entrer bootloader lors de l'utilisation de fastboot dans la partition non-dynamique:

```text
adb reboot bootloader
```

La façon de flasher GSI:

Une fois le périphérique déverrouillé, entrez fastbootd, il suffit de flasher system.img de GSI et misc.img de l'image, et après avoir clignoté il entrera récupération pour faire réinitialiser l'usine. Joindre le processus complet de programmation comme suit:

1. Redémarrer vers le chargeur de démarrage, verrouiller->déverrouiller l'appareil :

```text
adb reboot bootloader
fastboot oem at-unlock-vboot ## for the customers already flashing avb public
key, please refer to the corresponding document to unlock.
```

2. Réinitialisez le réglage de l'usine, redémarrez vers Fastbootd:

```text
fastboot flash misc misc.img
fastboot reboot fastboot  ## now it will enter fastbootd
```

3. Démarrer à flash GSI

```text
fastboot delete-logical-partition product  ## (optional) for the device with
small partition space, you can execute this command to delete product partition
first and then flash GSI
fastboot flash system system.img
fastboot reboot  ## after flashing successfully, reboot the device
```

Utilisez DSU(Dynamic System Updates) pour flasher GSI, et la plate-forme actuelle Rockchip prend déjà en charge DSU par défaut. Comme cette fonction nécessite une mémoire importante, il n'est pas recommandé d'utiliser sur l'appareil avec un DDR 1G ou moins. Pour les instructions et l'utilisation de DSU, veuillez vous référer au site officiel d'Android: https://source.android.com/devices/tech/ota/dynamic-system-updates Note 1: lors du test VTS, besoin de flasher la boot-debug.img compilée pour démarrer la partition. Note 2: lors de l'essai CTS-ON-GSI, pas besoin d'éclairer boot-debug.img. Note 3: Veuillez utiliser l'image GSI terminée par -signée par Google pour tester.

### Fonction DTBO {#dtbo-function}

Android 10.0 et plus de versions prennent en charge la fonction Device Tree Overlays, qui nécessite de flasher dtbo.img pendant le développement, et est compatible avec plusieurs produits. La méthode de modification:

1. Trouver (ou spécifier) le fichier modèle:

```text
get_build_var PRODUCT_DTBO_TEMPLATE
```

Par exemple :

```text
PRODUCT_DTBO_TEMPLATE := $(LOCAL_PATH)/dt-
overlay.in(device/rockchip/rk576/rk3576_u/dt-overlay.in)
```

2. Ajouter ou modifier le noeud requis : Par exemple :

```text
/dts-v1/;
/plugin/;
```

```text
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

Remarque : Il doit y avoir un alias dans les dts lors de l'utilisation de dtbo, sinon il ne peut pas superposer avec succès

### Modifier le fichier fstab {#modify-fstab-file}

1. Amende (ou spécifiez) le fichier modèle:

```text
get_build_var PRODUCT_FSTAB_TEMPLATE
```

Par exemple :

```text
PRODUCT_FSTAB_TEMPLATE := device/rockchip/common/scripts/fstab_tools/fstab.in
```

2. Modifier: ajouter le montage de partition, modifier le paramètre swap_zram, modifier le format de partition de données et ainsi de suite

### Modifier parameter.txt {#modify-parametertxt}

Android 14 ajoute l'outil qui peut générer parameter.txt, et le support pour compiler parameter.txt selon les paramètres de configuration. S'il n'y a pas de fichier de gabarit de configuration, il trouvera et ajoutera le fichier parameter.txt modifié.

1. Trouver (ou spécifier) le fichier modèle:

```text
get_build_var PRODUCT_PARAMETER_TEMPLATE
```

Par exemple :

```text
PRODUCT_PARAMETER_TEMPLATE :=
device/rockchip/common/scripts/parameter_tools/parameter.in
```

2. Configuration de la dimension de la partition (exemple ci-dessous):

```text
BOARD_SUPER_PARTITION_SIZE := 2688548864
BOARD_DTBOIMG_PARTITION_SIZE := xxxx
BOARD_BOOTIMAGE_PARTITION_SIZE := xxxxx
BOARD_CACHEIMAGE_PARTITION_SIZE := xxxx
```

3. Ne pas utiliser l'outil de génération de paramètres : Il suffit d'ajouter un fichier parameter.txt à votre répertoire de périphériques : Par exemple :

```text
device/rockchip/rk3576/rk3576_u/parameter.txt
```

4. Utilisez seulement l'outil pour générer parameter.txt(exemple comme ci-dessous):

```text
parameter_tools --input
device/rockchip/common/scripts/parameter_tools/parameter.in --firmware-version
14.0 --machine-model rk3576 --manufacturer rockchip --machine rk3576_u --
partition-list
uboot_a:4096K,trust_a:4M,misc:4M,dtbo_a:4M,vbmeta_a:4M,boot_a:33554432,backup:30
0M,security:4M,cache:300M,metadata:4096,frp:512K,super:2G --output
parameter_new.txt
```

Remarque : Si vous avez besoin de mettre à niveau la version en gros via OTA, veuillez utiliser directement parameter.txt de la version précédente

5. Ajouter une nouvelle partition Prendre l'ajout de baseparameter par exemple : Donner une définition dans le BoardConfig.mk du produit :BOARD_WITH_SPECIAL_PARTITIONS comme : BOARD_WITH_SPECIAL_PARTITIONS := baseparameter:1M,logo:16M

```text
device/rockchip/rk3576/rk3576_u/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -494,4 +494,11 @@ ifeq ($(strip $(BOARD_TWRP_ENABLE)), true)
+BOARD_WITH_SPECIAL_PARTITIONS := baseparameter:1M
```

Ajouter BOARD_WITH_SPECIAL_PARTITIONS à RebuildParameter.mk

```text
device/rockchip/common/build/rockchip/RebuildParameter.mk
+ifneq ($(strip $(BOARD_WITH_SPECIAL_PARTITIONS)), )
+partition_list := $(partition_list),$(BOARD_WITH_SPECIAL_PARTITIONS)
+endif
```

### Configuration commune Android {#android-common-configuration}

#### Créer un déjeuner produit {#create-product-lunch}

Voici les étapes pour créer un nouveau produit nommé "rk3576_new_u" basé sur la plateforme RK3576:

1. Naviguez dans le répertoire de périphérique/rockchip/rk3576.

2. Créez un nouveau répertoire nommé rk3576_new_u sous le répertoire de périphérique/rockchip/rk3576.

3. Consultez le répertoire de produits rk3576_u existant sous la rubrique périphérique/rockchip/rk3576. Vous pouvez commencer par copier le répertoire rk3576_u et le renommer en rk3576_new_u. Vous pouvez utiliser la commande suivante pour copier le répertoire :

```text
cp -r rk3576_u rk3576_new_u
```

4. Une fois que vous avez copié le répertoire, naviguez dans le répertoire rk3576_new_u.

5. Remplacer toutes les occurrences de la chaîne rk3576_u par rk3576_new_u dans les fichiers du répertoire rk3576_new_u. Vous pouvez utiliser des outils comme sed ou modifier manuellement les fichiers pour effectuer les modifications. Par exemple, vous pouvez utiliser la commande sed comme ceci :

```text
sed -i 's/rk3576_u/rk3576_new_u/g' *
```

Cette commande remplacera toutes les occurrences de rk3576_u par rk3576_new_u dans tous les fichiers du répertoire rk3576_new_u.

6. Une fois les modifications apportées, votre nouveau répertoire de produits rk3576_new_u est prêt pour une personnalisation et un développement plus poussés.

### Enseignement des dts de noyau {#kernel-dts-instruction}

#### Créer de nouveaux dts de produit {#create-new-product-dts}

Vous pouvez sélectionner les dts correspondants selon la configuration dans le tableau suivant comme référence pour créer de nouveaux dts de produit.

| Soc | PMIC | Tapez | Modèle | DTS |
| --- | --- | --- | --- | --- |
| RK3576 | RK806 | EVB | RK3576 EVB1 | rk3576-evb1-v10 |
| RK3576 | RK806 | EVB | RK3576 EVB1 + RK628 | rk3576-evb1-v10-rk628-hdmi2csi |

### Libération par lots {#patch-release}

Le système Redmine va libérer quelques correctifs importants de temps en temps, le lien est comme suit:

```text
https://redmine.rock-chips.com/projects/rockchip_patch/issues
```

Vous pouvez vous abonner pour recevoir une notification de sortie de patch en temps réel de la manière suivante : Étape 1: Connectez-vous à redmine system Connectez-vous à redmine system avec compte redmine enregistré avec Rockchip.

Étape 2: accéder à mon compte

![Figure technique originale 3](/docs/rockchip-rk3576-android14-sdk/assets/en-p021-figure-01.webp)

Étape 3 : Sélectionnez un type de notification par courriel Dans la figure suivante, sélectionnez le menu déroulant de notification par courriel pour recevoir toutes les notifications pour les éléments sélectionnés

![Figure technique originale 4](/docs/rockchip-rk3576-android14-sdk/assets/en-p021-figure-02.webp)

Étape 4: Sélectionnez le projet Vérifiez l'élément de sortie du patch comme indiqué ci-dessous et cliquez sur Enregistrer

![Figure technique 5](/docs/rockchip-rk3576-android14-sdk/assets/en-p021-figure-03.webp)

Fait: Après un abonnement réussi, Rockchip peut recevoir des notifications par courriel lorsque les correctifs sont publiés par l'intermédiaire de l'adresse e-mail enregistrée sur redmine.

### Enseignement des documents {#document-instruction}

#### Liste périphérique de soutien {#peripheral-support-list}

Les listes de soutien DDR/EMMC/NAND FLASH/WIFI/3G/CAMERA maintiennent la mise à jour dans Redmine, par le lien suivant:

```text
https://redmine.rockchip.com.cn/projects/fae/documents
```

#### Document d'outil de la caméra IQ {#camera-iq-tool-document}

```text
external/camera_engine_rkaiq/rkisp2x_tuner/doc/
├── Rockchip_Color_Optimization_Guide_ISP2x_CN_v2.0.0.pdf
├── Rockchip_IQ_Tools_Guide_ISP2x_CN_v2.0.0.pdf
└── Rockchip_Tuning_Guide_ISP21_CN_v2.0.0.pdf
```

#### rknn-toolkit2 développant SDK et document {#rknn-toolkit2-developing-sdk-and-document}

```text
hardware/rockchip/rknn-toolkit2/doc/
```

#### RKDocs Instruction {#rkdocs-instruction}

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
│ ├──
Rockchip_Introduction_Android_Power_On_Off_Animation_and_Tone_Customization_CN&EN.pdf
│ ├── Rockchip_Introduction_Android_Samba_CN.pdf
│ ├── Rockchip_Introduction_Android_Widevine_Project_Start_Preparation_CN.pdf
│ ├── Rockchip_Introduction_Box_Media_Application_CN&EN.pdf
│ ├── Rockchip-Parameter-File-Format-Version1.4-CN.pdf
```

```text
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
│ ├──
Rockchip_Developer_Guide_Audio_Call_3A_Algorithm_Integration_and_Parameter_Debugging_CN.pdf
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
```

```text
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
```

```text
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
```

```text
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
```

```text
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
```

```text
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
```

```text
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

### Utilisation des outils {#tool-usage}

#### Essai de stress {#stresstest}

Utilisez l'outil Stresstest pour effectuer le test de contrainte pour les différentes fonctions sur les appareils cibles pour s'assurer que l'ensemble du système fonctionne de manière stable. SDK peut lancer l'application StressTest et effectuer un test de contrainte de différentes fonctions en entrant le code -83991906=- dans la calculatrice. Les éléments d'essai de l'outil Stresstest comprennent principalement:

##### Module {#module-related}

Test de contrainte de la caméra: y compris la caméra marche/arrêt, la caméra prenant la photo et l'interrupteur de la caméra. Test de contrainte Bluetooth : incluant Bluetooth en marche/arrêt. Essai de résistance Wi-Fi: y compris le système Wi-Fi activé/arrêt (planifier d'ajouter le test de ping et le test d'iperf).

##### Autres modules {#non-module-related}

Essai en mode vol en marche/arrêt

Essai de résistance en suspension et de reprise Vidéo en cours Test de contrainte en rappel Test de résistance en récupération Test de résistance en ARM Test de mise à l'échelle des fréquences en GPU Test de mise à l'échelle des fréquences en DDR

#### Outil d'essai PCBA {#pcba-test-tool}

L'outil de test PCBA est utilisé pour identifier rapidement les caractéristiques des bons et des mauvais produits pendant la production afin d'améliorer l'efficacité de la production. Les éléments de test actuels comprennent le panneau (LCD), le sans fil (Wi-Fi), Bluetooth, la mémoire DDR/EMMC, la carte SD, USB HOST, la clé, l'écouteur haut-parleur (Codec). Ces éléments d'essai comprennent les éléments d'essai automatique et manuel. Réseau sans fil, DDR/EMMC, Ethernet sont des éléments de test automatiques, tandis que clé, carte SD, hôte USB, Codec sont des éléments de test manuels. Pour la configuration et l'utilisation détaillées de la fonction PCBA, veuillez consulter :

```text
RKDocs\android\Rockchip_Developer_Guide_PCBA_Test_Tool_CN&EN.pdf_V1.1_20171222.p
df。
```

#### Essai de périphérique {#devicetest}

DeviceTest est utilisé pour l'ensemble de l'essai de l'appareil en usine, qui vérifie principalement si les composants périphériques fonctionnent normalement après assemblage. SDK entrera DeviceTest en entrant le code ==== dans la calculatrice, comme indiqué ci-dessous :

![Figure technique originale 6](/docs/rockchip-rk3576-android14-sdk/assets/en-p030-figure-01.webp)

En usine, vous pouvez tester le périphérique correspondant selon cette interface. Cliquez sur «EST CHECKED» pour tester les éléments un par un. Si vous réussissez, cliquez sur passer, si vous échouez, cliquez sur échoué, le résultat final s'affichera sur l'écran, comme indiqué ci-dessous. Rouge signifie élément échoué, d'autres sont réussis, et l'usine peut réparer en conséquence sur la base du résultat du test. En outre, si les clients ont besoin de personnaliser l'outil, veuillez contacter FAE pour demander le code source correspondant.

#### Driver USB {#usb-driver}

Le paquet d'installation du pilote USB Rockchip comprend le pilote flashing ADB et image

```text
RKTools\windows\DriverAssitant_v5.1.1.zip
```

#### Outil clignotant de développement {#development-flashing-tool}

##### Version Windows {#windows-version}

RKTools/windows/AndroidTool/AndroidTool_Release_v3.28.zip La version de l'outil mettra à jour le temps par temps, s'il vous plaît synchroniser et mettre à jour dans le temps.

![Figure technique originale 7](/docs/rockchip-rk3576-android14-sdk/assets/en-p031-figure-01.webp)

##### Version Linux {#linux-version}

RKTools/linux/Linux_Upgrade_Tool/Linux_Upgrade_Tool_v2.30.zip

```text
Linux_Upgrade_Tool_v2.26$ sudo ./upgrade_tool -h
Program Data in /home/wlq/.config/upgrade_tool

---------------------Tool Usage ---------------------
Help:             H
Quit:             Q
Version:          V
Clear Screen:     CS
------------------Upgrade Command ------------------
ChooseDevice:           CD
ListDevice:                 LD
SwitchDevice:           SD
UpgradeFirmware:        UF <Firmware> [-noreset]
UpgradeLoader:          UL <Loader> [-noreset]
DownloadImage:          DI <-p|-b|-k|-s|-r|-m|-u|-t|-re image>
DownloadBoot:           DB <Loader>
EraseFlash:             EF <Loader|firmware> [DirectLBA]
PartitionList:          PL
WriteSN:                SN <serial number>
ReadSN:             RSN
----------------Professional Command -----------------
TestDevice:             TD
```

```text
ResetDevice:            RD [subcode]
ResetPipe:              RP [pipe]
ReadCapability:         RCB
ReadFlashID:            RID
ReadFlashInfo:          RFI
ReadChipInfo:           RCI
ReadSector:             RS  <BeginSec> <SectorLen> [-decode] [File]
WriteSector:            WS  <BeginSec> <File>
ReadLBA:                RL  <BeginSec> <SectorLen> [File]
WriteLBA:               WL  <BeginSec> <File>
EraseLBA:               EL  <BeginSec> <EraseCount>
EraseBlock:             EB <CS> <BeginBlock> <BlokcLen> [--Force]
-------------------------------------------------------
```

#### Outil pour mettre en œuvre la mise à jour et le démarrage du SD {#tool-to-implement-sd-upgrading-and-boot}

Il est utilisé pour mettre en œuvre la mise à jour de carte SD, le démarrage de carte SD, la carte SD PCBA test.

```text
RKTools\windows\SDDiskTool_v1.74.zip
```

#### Outil d'écriture SN {#write-sn-tool}

RKTools\windows\RKDevInfoWriteTool-1.3.0.7z Installez après déziper RKDevInfoWriteTool-1.3.0.7z Utilisez l'identifiant d'administration pour ouvrir le logiciel

Pour obtenir les instructions concernant l'outil, veuillez consulter :

```text
RKDocs\common\RKTools manuals\Rockchip_User_Guide_RKDevInfoWriteTool_CN.pdf
```

#### Outil d'essai de soudage DDR {#ddr-welding-test-tool}

Il est utilisé pour tester la conncection matérielle DDR, dépannage des problèmes matériels tels que la soudure virtuelle.

```text
RKTools\windows\Rockchip_Platform_DDR_Test_Tool_V1.38_Release_Annoucement_CN.7z
RKTools\windows\Rockchip_Platform_DDR_Test_Tool_V1.38_Release_Annoucement_EN.7z
```

#### outil de flashage d'efuse {#efuse-flashing-tool}

Il est utilisé pour flash effuse, adapté aux plateformes RK3288W/RK3368/RK3399.

```text
RKTools\windows\efuse_v1.37.rar
```

#### outil de signe efuse/otp {#efuseotp-sign-tool}

Il est utilisé pour signer l'efuse/otp de l'image.

```text
RKTools\windows\SecureBootTool_v1.94.zip
```

#### Outil de flashage d'image de production en usine {#factory-production-image-flashing-tool}

Il est utilisé pour flasher d'image en usine.

```text
RKTools\windows\FactoryTool-1.72.9.7z
```

#### outil préconstruit de données de partition de données utilisateur {#userdata-partition-data-prebuilt-tool}

C'est l'outil utilisé pour créer un paquet de données préconstruits pour la partition des données utilisateur.

```text
RKTools\windows\OemTool_v1.3.rar
```

#### Outil de caméra IQ {#camera-iq-tool}

Il est utilisé pour débogage des effets d'image ISP.

```text
external/camera_engine_rkaiq/rkisp2x_tuner
```

### Débogage du système {#system-debugging}

#### Outil de la BAD {#adb-tool}

#### Aperçu {#overview}

ADB (Android Debug Bridge) est un outil dans Android SDK qui peut être utilisé pour fonctionner et gérer le simulateur Android ou le véritable appareil Android. Les fonctions comprennent principalement : Exécuter le shell de périphérique (ligne de commande) Gérer la cartographie de port du simulateur ou du périphérique Télécharger/télécharger des fichiers entre l'ordinateur et le périphérique Installer l'apk local au simulateur ou au périphérique Android ADB est un programme -client – serveur. Habituellement, le client est PC et le serveur est le dispositif ou simulateur Android réel. L'ADB peut être divisé en deux catégories selon la façon dont PC se connecte à l'appareil Android: Réseau ADB: PC se connecte à l'appareil STB par câble / réseau sans fil. USB ADB: PC se connecte au périphérique STB par câble USB.

##### Utilisation de l'adb USB {#usb-adb-usage}

L'utilisation de l'adb USB a les limitations suivantes : Prise en charge seulement port USB OTG Ne prend pas en charge plusieurs clients en même temps (comme la fenêtre cmd, l'éclipse, etc.) Support hôte se connecte à un seul appareil mais pas plusieurs appareils Les étapes de connexion sont comme ci-dessous:

1=Le périphérique qui exécute déjà le système Android, paramètre -> option développeur -> se connecter à l'ordinateur, activer le commutateur de débogage USB.

2 .PC se connecte au périphérique port USB otg uniquement par câble USB, puis l'ordinateur se connecte avec le périphérique Android par la commande ci-dessous:

```text
adb shell
```

3 , Exécutez la commande , les périphériques , pour voir si la connexion est réussie ou non. Si le numéro de série du périphérique apparaît, la connexion est réussie.

#### Élaboration de commandes couramment utilisées par la BAD {#adb-commonly-used-command-elaboration}

(1) Vérifier la situation de l'appareil Vérifiez l'appareil ou le simulateur Android connecté à l'ordinateur :

```text
adb devices
```

Le résultat de retour est le numéro de série ou IP et le numéro de port, l'état du périphérique Android connecté au PC. (2)Installer APK Installer le fichier apk spécifique sur le périphérique:

```text
adb install <apk file path>
```

Par exemple :

```text
adb install “F:\WishTV\WishTV.apk”
```

Réinstaller l'application & #160;:

```text
adb install –r “F:\WishTV\WishTV.apk”
```

(3) Désinstaller APK Désinstaller complètement :

```text
adb uninstall <package>
```

Par exemple :

```text
adb uninstall com.wishtv
```

(4)Utilisez rm pour supprimer le fichier apk :

```text
adb shell rm <filepath>
```

Par exemple :

```text
adb shell rm “system/app/WishTV.apk”
```

Note: supprimer le fichier -WishTV.apk-de-le-fichier dans le répertoire de --system/app-. (5)Entrer le shell du périphérique et du simulateur Entrée l'environnement du shell du périphérique ou du simulateur:

```text
adb shell
```

(6)Téléchargez le fichier sur l'appareil depuis PC Utilisez la commande push pour télécharger n'importe quel fichier ou dossier depuis PC vers l'appareil. En général, chemin local signifie l'ordinateur et chemin distant signifie le périphérique à carte unique connecté à ADB. adb push Par exemple :

```text
adb push “F:\WishTV\WishTV.apk” “system/app”
```

Note: télécharger le fichier local -WishTV.apk-de-le-fichier dans le répertoire --system/app- du système Android. (7)Télécharger le fichier depuis l'appareil vers l'ordinateur Utilisez la commande Tirer peut télécharger le fichier ou le dossier depuis l'appareil vers l'ordinateur local.

```text
adb pull <remote path> <local path>
```

Par exemple :

```text
adb pull system/app/Contacts.apk F:\
```

Note: télécharger le fichier ou le dossier à partir du répertoire -system/app-de système Android vers le répertoire local -F:\-de. (8)Vérifier le rapport de bogue Exécuter la commande adb bugreport peut vérifier tout le rapport de message d'erreur généré par le système. La commande affichera toutes les informations du système Android sur les dumpsys, dumpstate et logcat. (9)Vérifiez les informations du système de périphérique Les commandes spécifiques dans le shell adb pour vérifier les informations du système de périphérique.

```text
adb shell getprop
```

#### Outil Logcat {#logcat-tool}

Le système de logcat Android fournit la fonction d'enregistrer et de vérifier les informations de débogage du système. Les logcats sont tous enregistrés à partir de différents logiciels et de certains tampons système. Le tampon peut être vérifié et utilisé par Logcat. Logcat est la fonction la plus couramment utilisée par le programme de débogage. La fonction affiche l'état d'exécution du programme principalement en imprimant logcat. Comme la quantité de logcat est très importante, il faut effectuer des opérations de filtrage et autres.

##### Utilisation de la commande Logcat {#logcat-command-usage}

Utilisez la commande logcat pour vérifier le contenu du tampon logcat système : Le format de base :

```text
[adb] logcat [<option>] [<filter-spec>]
```

Par exemple :

```text
adb shell
logcat
```

#### La méthode de filtre logcat couramment utilisée {#the-commonly-used-logcat-filter-method}

Plusieurs façons de contrôler la sortie logcat : Contrôlez la priorité de sortie logcat Par exemple :

```text
adb shell
logcat *:W
```

Remarque : indiquez les informations du logcat avec priorité d'avertissement ou plus. Contrôler l'étiquette et la priorité de sortie du logcat Par exemple :

```text
adb shell
logcat ActivityManager:I MyApp:D *:S
```

Note: prendre en charge toutes les informations logcat, sauf celles avec l'étiquette de -ActivityManager et la priorité de -Info-ci-dessus, l'étiquette de -MyApp-ci-dessus et la priorité de -Debug-ci-dessus. Seulement le logcat avec l'étiquette spécifique Par exemple :

```text
adb shell
logcat WishTV:* *:S
```

ou

```text
adb shell
logcat –s WishTV
```

Note : ne affiche que le logcat avec l'étiquette de WishTV. Seulement afficher le logcat avec la priorité spécifique et l'étiquette Par exemple :

```text
adb shell
logcat WishTV:I *:S
```

Note : ne affiche que le logcat avec priorité de I et étiquette de WishTV.

#### Outil Procrank {#procrank-tool}

Procrank est un outil de débogage avec Android, en cours d'exécution dans l'environnement shell de l'appareil, utilisé pour afficher l'instantané mémoire du processus afin d'observer efficacement l'état d'utilisation de la mémoire du processus. Inclure les informations de mémoire suivantes : VSS : Taille de la mémoire de jeu virtuel La taille de la mémoire utilisée par le virtuel (y compris la mémoire utilisée par la lib partagée) RSS :Taille de la mémoire de jeu résident La taille de la mémoire physique réellement utilisée (y compris la mémoire utilisée par la lib partagée) PSS :Taille de la mémoire de jeu proportionnelle La taille de la mémoire physique réellement utilisée (alloquer la mémoire utilisée par la lib partagée en proportion) USS :Unique Taille de la mémoire physique utilisée exclusivement par le processus (sans inclure la mémoire utilisée par la lib partagée) Note : La taille USS représente la taille de la mémoire utilisée uniquement par le processus, et elle sera complètement récupérée après que le processus est tué. VSS/RSS inclut la mémoire utilisée par la lib partagée, il n'est donc pas utile de vérifier l'état de la mémoire du processus unique. PSS est le statut de mémoire partagée utilisé par le processus unique spécifique après que la mémoire partagée soit répartie en proportion.

##### Utiliser procrank {#use-procrank}

Assurez-vous que le terminal a l'autorité racine avant d'exécuter procrank su Le format de commande:

```text
procrank [ -W ] [ -v | -r | -p | -u | -h ]
```

Les instructions de commande couramment utilisées : -v:order by VSS -r:order by RSS -p:order by PSS -u:order by USS -R:convert to order by increasing[decreasing] method -w:only display the statistique count of working set -W:reset the statistique count of working set -h:help Par exemple : Extraire l'instantané de la mémoire :

```text
procrank
```

Sortie de l'instantané de mémoire dans l'ordre décroissant VSS:

```text
procrank –v
```

Procrank est sortie dans l'ordre PSS par défaut.

##### Rechercher les informations spécifiques du contenu {#search-the-specific-content-information}

Utilisez le format de commande ci-dessous pour afficher l'état de mémoire du processus spécifique:

```text
procrank | grep [cmdline | PID]
```

cmdline signifie le nom de l'application cible, PID signifie le processus d'application cible. Sortie de l'état de mémoire utilisé par le processus systemUI :

```text
procrank | grep “com.android.systemui”
```

ou:

```text
procrank  | grep 3396
```

##### Tracez l'état de la mémoire du processus {#trace-the-process-memory-status}

Analysez s'il y a fuite de mémoire dans le processus en traçant l'état d'utilisation de la mémoire. Utilisez le script pour afficher en continu l'instantané de mémoire du processus, et comparez avec le segment USS pour voir s'il y a fuite de mémoire dans ce processus. Par exemple : affiche l'utilisation de la mémoire d'application du processus nommé com.android.systemui pour voir s'il y a fuite :

1 Écriture du script test.sh

```text
#!/bin/bash
while true;do
adb shell procrank | grep “com.android.systemui”
sleep 1
done
```

2 . Après vous être connecté au périphérique par l'outil adb, lancez le script : ./test.sh

#### Outil Dumpsys {#dumpsys-tool}

Dumpsys tool est un outil de débogage dans le système Android, fonctionnant dans l'environnement shell de l'appareil, et fournit les informations sur l'état du service exécuté dans le système. Le service en cours d'exécution signifie le processus de service dans le mécanisme de reliure Android. Les conditions pour que dumpsys affiche l'impression :

1 .Imprimez seulement les services déjà chargés à ServiceManager.

2 .Si la fonction dump dans le code de service n'est pas implémentée, il n'y aura pas de sortie d'information.

##### Utiliser Dumpsys {#use-dumpsys}

Afficher l'aide Dumpsys Fonction: sortie dympsys aide informations.

```text
dumpsys  -help
```

Consultez la liste de services de Dumpsys Function: affichez toutes les informations de service imprimables de dumpsys, développeur peut prêter attention aux noms de services nécessaires pour débogage.

```text
dumpsys  -l
```

Extraire l'information spécifique sur le service Fonction: Extraire l'information spécifique sur le service dump. Format: dumpsys [servicename] Par exemple: exécuter la commande ci-dessous peut afficher les informations de service de SurfaceFlinger:

```text
dumpsys SurfaceFlinger
```

Extraire les renseignements sur le service et le processus de demande. Fonction : Extraire les renseignements sur le service et le processus de demande. Format: dumpsys [nom de service] [nom de l'application] Par exemple: exécutez la commande ci-dessous pour afficher les informations de mémoire du service nommé meminfo et le processus nommé com.android.systemui:

```text
dumpsys meminfo com.android.systemui
```

Remarque : le nom du service est sensible à la casse et doit entrer le nom complet du service.

#### Dernière fonction de log {#last-log-enable}

Ajouter les deux nœuds suivants dans le fichier dts

```text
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

```text
- Check last log in the device
130|root@rk3399:/sys/fs/pstore # ls
dmesg-ramoops-0   Log saved after last kernel panic
pmsg-ramoops-0    Log of last user space, android log
ftrace-ramoops-0    Print function trace during some period
console-ramoops-0  kernel log when last_log was enabled last time, but only save
the log with higher priority than default log level
```

Utilisation :

```text
cat dmesg-ramoops-0
cat console-ramoops-0
logcat -L （pmsg-ramoops-0） pull out by logcat and parse
cat ftrace-ramoops-0
```

#### Mode FIQ {#fiq-mode}

Vous pouvez entrer la commande fiq via le port série pour vérifier l'état du système lorsque le périphérique s'écrase ou se bloque. La commande spécifique est la suivante :

```text
127|console:/ $ fiq
debug>  help
FIQ Debugger commands:
 pc            PC status
 regs          Register dump
 allregs       Extended Register dump
 bt            Stack trace
 reboot [<c>]  Reboot with command <c>
 reset [<c>]   Hard reset with command <c>
 irqs          Interupt status
 kmsg          Kernel log
 version       Kernel version
 sleep         Allow sleep while in FIQ
 nosleep       Disable sleep while in FIQ
 console       Switch terminal to console
 cpu           Current CPU
 cpu <number>  Switch to CPU<number>
 ps            Process list
 sysrq         sysrq options
 sysrq <param> Execute sysrq with <param>
```

## Questions communes {#common-issues}

### Qu'est-ce que la version actuelle du noyau et la version u-boot ? {#what-is-current-kernel-version-and-u-boot-version}

Android 14.0 utilise la version 6.1 du noyau et la prochaine branche U-Boot.

### Comment acquérir la version de sortie correspondante de RK pour SDK actuel {#how-to-acquire-the-corresponding-rk-release-version-for-current-sdk}

Rockchip Android14.0 SDK inclut le code source AOSP et le code modifié RK. Les libs modifiées par RK sont impliquées dans xml sous le répertoire .repo/manifests/include , tandis que les libs par défaut d'AOSP sont dans .repo/manifests/default.xml -

```text
vim .repo/manifests/include/rk_checkout_from_aosp.xml
<project groups="pdk" name="platform/build" path="build/make" remote="rk"
revision="refs/tags/android-14.0-mid-rkr1">
```

La version RK est android-14.0-mid-rkr1 AOSP

```text
vim .repo/manifests/default.xml
<default revision="refs/tags/android-14.0.0_r11"...>
```

signifie que la version OASP est android-14.0.0_r11 Il suffit de fournir les informations ci-dessus deux versions lorsque nécessaire. Vous pouvez directement acquérir des informations de tags via la commande suivante pour une lib unique :

```text
kernel-6.1$ git tag
android-14.0-mid-rkr1
```

La version RK est incrémentale avec le format de android-14.0-mid-rkrxx, donc la dernière étiquette actuelle est android-14.0-mid-rkr1

### Comment confirmer si SDK local est déjà mis à jour à la dernière version de SDK publiée par RK {#how-to-confirm-if-local-sdk-is-already-updated-to-the-latest-sdk-version-released-by-rk}

Lorsque RK SDK est publié, les informations de commit correspondant à la version seront soumises sous le répertoire .repo/manifests/commit/. Les clients peuvent confirmer si SDK est complètement mis à jour ou non en comparant avec les informations de commit. Les opérations spécifiques sont les suivantes : Première confirmation de la version RK de SDK selon l'instruction de "Comment acquérir la version RK correspondante pour SDK courant". Ci-dessous, prenez la version RKR6 comme exemple à introduire. Utilisez la commande suivante pour enregistrer les informations de commit local

```text
.repo/repo/repo manifest -r -o release_manifest_rkr1_local.xml
```

La comparaison de .repo/manifests/commit/commit_release_rkr1.xml avec release_manifest_rkr1_local.xml peut confirmer si le code SDK est complètement mis à jour ou non, alors que .repo/manifests/commit/commit_release_rkr1.xml est l'information de commit publiée avec la version RKR6.

### Remplacer uboot et image logo du noyau {#replace-uboot-and-kernel-logo-picture}

uboot et le logo du noyau sont la première et la deuxième image de logo affichée pendant le démarrage, et ils peuvent être modifiés selon les exigences du produit. fichier source du logo uboot: kernel-6.1/logo.bmp fichier source du logo du noyau: kernel-6.1/logo_kernel.bmp Si besoin de modifier l'image, utilisez simplement le bmp avec le même nom pour remplacer, et recompilez le noyau. Le fichier compilé est en boot.img. Remarque : La taille de l'image de logo ne prend actuellement en charge que 8M avec 8, 16, 24, 32bit bmp format.

### Comment modifier le système Android pour prendre en charge 64 bits seulement {#how-to-modify-android-system-to-support-64-bit-only}

Les produits Android 14 certifiant GMS et EDLA doivent être configurés pour prendre en charge uniquement le système 64 bits, pas 32 bits pour réduire l'utilisation de la mémoire. La modification détaillée est la suivante :(prendre rk3562_ugo comme exemple) Modifier la configuration correspondante dans le BoardConfig.mk du répertoire produit, comme suit :

```text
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

### Alimentation hors charge et précharge de batterie faible {#power-off-charging-and-low-battery-precharging}

L'alimentation hors charge et la précharge de batterie basse peuvent être configurées en dt, comme indiqué ci-dessous:

```text
charge-animation {
                compatible = "rockchip,uboot-charge";
                rockchip,uboot-charge-on = <1>;
                rockchip,android-charge-on = <0>;
                rockchip,uboot-low-power-voltage = <3400>;
                rockchip,screen-on-voltage = <3500>;
                status = "okay";
        };
```

Note: rockchip, uboot-charge-on: uboot power off charge est mutuellement exclusive avec android power off charge rockchip, android-charge-on: android power off charge est mutuellement exclusive avec uboot power off charge rockchip, uboot-low-power-tension: configurer la tension pour la précharge de batterie basse au démarrage, il peut être configuré en fonction de la véritable exigence rockchip, écran-sur-tension: configurer la tension pour la précharge de batterie basse pour éclairer le panneau, il peut être configuré en fonction de la exigence réelle

### Pack logo de chargement Uboot et remplacer {#uboot-charging-logo-package-and-replace}

En chargeant le chemin du logo, vous pouvez directement remplacer par le fichier avec le même nom, et le format doit être le même que le fichier original.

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

Si la charge uboot est activée, mais qu'il n'y a pas de logo de chargement déplacé, peut-être est-ce parce que l'image n'est pas emballée dans resource.img. Vous pouvez faire le paquetage par la commande suivante :

```text
cd u-boot
./scripts/pack_resource.sh ../kernel-6.1/resource.img
cp resource.img ../kernel/resource.img
```

Après l'exécution de la commande ci-dessus, le logo de chargement uboot sera emballé dans le répertoire resource.img du noyau. Il faut maintenant reconditionner resource.img dans boot.img. Vous pouvez exécuter ./mkiamge.sh dans le répertoire racine android, puis flasher boot.img sous rockdev/.

### Configuration HDMI IN {#hdmi-in-configuration}

hdmi dans la fonction est désactivé dans SDK par défaut. Si nécessaire, utiliser comme suit:

```text
vim device/rockchip/rk3588/BoardConfig.mk
+BOARD_HDMI_IN_SUPPORT := true
```

### Configuration de RM310 4G {#rm310-4g-configuration}

La fonction 4G est désactivée dans SDK par défaut. Si nécessaire, utiliser comme suit:

```text
vim device/rockchip/common/BoardConfig.mk
#for rk 4g modem
-BOARD_HAS_RK_4G_MODEM ?= false
+BOARD_HAS_RK_4G_MODEM ?= true
```

### Configuration de la politique de sommeil WIFI {#wifi-sleep-policy-configuration}

La politique de sommeil WIFI est de garder le sommeil connecté, si vous devez déconnecter le sommeil, veuillez consulter les points suivants:

```text
---
a/rk3566_rgo/overlay/frameworks/base/packages/SettingsProvider/res/values/defaul
ts.xml
+++
b/rk3566_rgo/overlay/frameworks/base/packages/SettingsProvider/res/values/defaul
ts.xml
@@ -24,5 +24,5 @@
        You can configure persist.wifi.sleep.delay.ms to delay closing wifi.
        The default is 15 minutes, 0 means that the wifi is turned off
        immediately after the screen is off. -->
-    <integer name="def_wifi_sleep_policy">2</integer>
+    <integer name="def_wifi_sleep_policy">0</integer>
      </resources>
```

### Configuration de la rotation de récupération {#recovery-rotation-configuration}

Soutien Rotation de récupération avec 0/90/180/270 degré. Désactivé par défaut(c'est-à-dire faire pivoter 0 degré). La configuration de rotation est décrite comme suit:

```text
vim device/rockchip/common/BoardConfig.mk
#0:   ROTATION_NONE rotate 0 degree
#90:  ROTATION_RIGHT rotate 90 degrees
#180: ROTATION_DOWN rotate 180 degrees
#270: ROTATION_LEFT rotate 270 degrees
# For Recovery Rotation
TARGET_RECOVERY_DEFAULT_ROTATION ?= ROTATION_NONE
```

### Rotation de surface Android {#android-surface-rotation}

Pour la rotation d'affichage du système Android, vous pouvez modifier la configuration suivante avec les paramètres 0/90/180/270

```text
# For Surface Flinger Rotation
SF_PRIMARY_DISPLAY_ORIENTATION ?= 0
```

### Remplacer une certaine télécommande du code source AOSP {#replace-some-remote-of-aosp-source-code}

La vitesse de téléchargement du code de sortie RK par le client est relativement lente. Vous pouvez changer la télécommande d'AOSP en source miroir domestique, ou Google source miroir pour les clients étrangers, pour améliorer la vitesse de téléchargement. La méthode détaillée est décrite comme suit: Après exécution repo init (ou décompaging base package), modifier .repo/manifests/remote.xml. Changer la prise distante de AOSP

```text
< remote name="aosp" fetch="./" review="https://10.10.10.29" />
```

Pour les clients domestiques: (ici nous prenons Tsinghua université miroir source comme exemple. Vous pouvez changer à une autre source de miroir domestique)

```text
< remote name="aosp" fetch="https://aosp.tuna.tsinghua.edu.cn" />;
```

pour les clients étrangers: (source Google miroir)

```text
< remote name="aosp" fetch="https://android.googlesource.com" />
```

### optimisation des performances de lecture et d'écriture de la zone de données {#data-area-read-and-write-performance-optimization}

Pour les appareils avec batteries, il est conseillé d'ajouter «fsync_mode=nobarrier» au paramètre de montage de la partition de données de fstab pour améliorer les taux de lecture/écriture et les performances de stockage. Ce paramètre peut causer des dommages aux données sur les appareils sans piles. Il n'est donc pas recommandé d'ajouter ce paramètre aux dispositifs sans piles. Les correctifs modifiés sont les suivants:

```text
cd device/rockchip/common

diff --git a/scripts/fstab_tools/fstab.in b/scripts/fstab_tools/fstab.in
index 2ec6c265..c890cc84 100755
--- a/scripts/fstab_tools/fstab.in
+++ b/scripts/fstab_tools/fstab.in
@@ -23,6 +23,6 @@ ${_block_prefix}odm     /odm      ext4 ro,barrier=1
${_flags},first_stage_mount
 # For sdmmc
 /devices/platform/${_sdmmc_device}/mmc_host*        auto  auto    defaults
   voldmanaged=sdcard1:auto
 #  Full disk encryption has less effect on rk3326, so default to enable this.
-/dev/block/by-name/userdata /data f2fs
noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065
latemount,wait,check,fileencryption=aes-256-xts:aes-256-
cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quo
ta,formattable,reservedsize=128M,checkpoint=fs
+/dev/block/by-name/userdata /data f2fs
noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065,fsync_mode=nobarrier
latemount,wait,check,fileencryption=aes-256-xts:aes-256-
cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quo
ta,formattable,reservedsize=128M,checkpoint=fs
 # for ext4
 #/dev/block/by-name/userdata    /data      ext4
discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1
latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M
,checkpoint=block
diff --git a/scripts/fstab_tools/fstab_go.in b/scripts/fstab_tools/fstab_go.in
index 582557f2..05c7653c 100755
```

```text
--- a/scripts/fstab_tools/fstab_go.in
+++ b/scripts/fstab_tools/fstab_go.in
@@ -17,6 +17,6 @@ ${_block_prefix}odm     /odm      ext4 ro,barrier=1
${_flags},first_stage_mount
 # For sdmmc
 /devices/platform/${_sdmmc_device}/mmc_host*        auto  auto    defaults
   voldmanaged=sdcard1:auto
 #  Full disk encryption has less effect on rk3326, so default to enable this.
-/dev/block/by-name/userdata /data f2fs
noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065
latemount,wait,check,fileencryption=aes-256-xts:aes-256-
cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quo
ta,formattable,reservedsize=128M,checkpoint=fs
+/dev/block/by-name/userdata /data f2fs
noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065i,fsync_mode=nobarrie
r latemount,wait,check,fileencryption=aes-256-xts:aes-256-
cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quo
ta,formattable,reservedsize=128M,checkpoint=fs
 # for ext4
 #/dev/block/by-name/userdata    /data      ext4
discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1
latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M
,checkpoint=block
```

### Changer le système de fichiers de partitions de données utilisateur en EXT4 {#change-userdata-partition-file-system-to-ext4}

Le système de fichiers par défaut de partition de données est f2fs. Recommander de changer le système de partition de données de fichier à ext4 pour le produit sans batterie, car il peut réduire le risque de perte de données après une baisse anormale de puissance. La méthode de modification est la suivante : Prenez rk3566_r comme exemple :

```text
device/rockchip/common$ git diff
diff --git a/scripts/fstab_tools/fstab.in b/scripts/fstab_tools/fstab.in
index 6e78b00..a658332 100755
--- a/scripts/fstab_tools/fstab.in
+++ b/scripts/fstab_tools/fstab.in
@@ -20,6 +20,6 @@ ${_block_prefix}system_ext /system_ext  ext4 ro,barrier=1
${_flags},first_stage_
 # For sdmmc
 /devices/platform/${_sdmmc_device}/mmc_host*        auto  auto    defaults
   voldmanaged=sdcard1:auto
 #  Full disk encryption has less effect on rk3326, so default to enable this.
-/dev/block/by-name/userdata /data f2fs
noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065
latemount,wait,check,fileencryption=aes-256-xts:aes-256-
cts:v2+inlinecrypt_optimized,quota,formattable,reservedsize=128M,checkpoint=fs
+#/dev/block/by-name/userdata /data f2fs
noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065
latemount,wait,check,fileencryption=aes-256-xts:aes-256-
cts:v2+inlinecrypt_optimized,quota,formattable,reservedsize=128M,checkpoint=fs
 # for ext4
-#/dev/block/by-name/userdata    /data      ext4
discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1
latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M
,checkpoint=block
```

```text
+/dev/block/by-name/userdata    /data      ext4
discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1
latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M
,checkpoint=block
```

```text
device/rockchip/rk356x$ git diff
diff --git a/rk3566_r/recovery.fstab b/rk3566_r/recovery.fstab
index 7532217..cf789ac 100755
--- a/rk3566_r/recovery.fstab
+++ b/rk3566_r/recovery.fstab
@@ -7,7 +7,7 @@
 /dev/block/by-name/odm                   /odm                 ext4
defaults                  defaults
 /dev/block/by-name/cache                 /cache               ext4
defaults                  defaults
 /dev/block/by-name/metadata              /metadata            ext4
defaults                  defaults
-/dev/block/by-name/userdata              /data                f2fs
defaults                  defaults
+/dev/block/by-name/userdata              /data                ext4
defaults                  defaults
 /dev/block/by-name/cust                  /cust                ext4
defaults                  defaults
 /dev/block/by-name/custom                /custom              ext4
defaults                  defaults
 /dev/block/by-name/radical_update        /radical_update      ext4
defaults                  defaults
```

### Modifier la puissance d'animation et les tons {#modify-power-onoff-animation-and-tones}

Document de référence:

```text
RKDocs\android\Rockchip_Introduction_Android_Power_On_Off_Animation_and_Tone_Cus
tomization_CN&EN.pdf
```

### Configuration du mode de fonctionnement de l'APP {#app-performance-mode-setting}

Configurez le fichier : package_performance.xml dans périphérique/rockchip/rk3xxx/. Ajouter les noms de paquets qui doivent utiliser le mode performance dans le nœud:(utilisez aapt dump badging (file_path.apk) pour acquérir le nom de paquet)

```text
< app package="package name" mode="whether to enable the acceleration, 1 for
enable, 0 for disable"/>
```

Prenons l'exemple de l'antutu comme suit:

```text
< app package="com.antutu.ABenchMark"mode="1"/>
< app package="com.antutu.benchmark.full"mode="1"\/>
< app package="com.antutu.benchmark.full"mode="1"\/>
```

Il va emballer le fichier dans l'image lors de la compilation.

### Méthode de débogage des questions liées au GPU {#debugging-method-of-gpu-related-issues}

Vous pouvez faire le débogage initial pour les questions se référant aux documents suivants.

```text
RKDocs\android\Rockchip_User_Guide_Dr.G_CN&EN.pdf
```

### Enseignement du BTP et de l'efuse {#otp-and-efuse-instruction}

Chipset de support OTP RK3326 PX30 RK3566 RK3568 RK3588 RK3568S Chipset de support EFUSE RK3288 RK3368 RK3399 Référez-vous au document pour la signature d'image et le flash d'otp/efuse :

```text
RKDocs\common\security\Rockchip-Secure-Boot-Application-Note-V1.9.pdf
```

### Comment juger du code si OTP/EFUSE de l'appareil est déjà clignoté ou non {#how-to-judge-from-the-code-whether-otpefuse-of-the-device-is-already-flashed-or-not}

L'état de l'OTP/EFUSE sera transmis par le noyau cmdline et fusible.programmé en cmdline est utilisé pour marquer l'état de l'OTP/EFUSE. Les détails sont les suivants: "fuse.programd=1": le paquet image logiciel est déjà signé par secure-boot et efuse/otp du périphérique matériel est déjà clignoté. "fuse.programd=0": le paquet image logiciel est déjà signé par secure-boot mais efuse/otp du périphérique matériel n'est pas clignoté. il n'y a pas de fusible.programmé en cmdline: le paquet image logiciel n'est pas signé par secure-boot (Miniloader) ne pas tramsmit), ou Miniloader est trop vieux pour supporter la transmission.

### Activer/désactiver les selinux {#enabledisable-selinux}

Se référer à la modification suivante, faux pour désactiver, vrai pour activer

```text
device/rockchip/common$
--- a/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -67,7 +67,7 @@ endif

 # Enable android verified boot 2.0
 BOARD_AVB_ENABLE ?= false
-BOARD_SELINUX_ENFORCING ?= false
+BOARD_SELINUX_ENFORCING ?= true
```

### Avertissement -Il y a un problème interne avec votre appareil.-- s'affiche après le démarrage {#warning-theres-an-internal-problem-with-your-device-pops-up-after-boot-up}

Il y a deux raisons de faire apparaître l'avertissement :

1. Incassance d'image, les empreintes digitales du système/boot/vendor ne sont pas cohérentes.

2. Le périphérique est activé avec une configuration qui supporte le débogage IO. Ce problème peut être résolu en utilisant la commande précédente compilant le noyau dans la documentation.

3. Pour les projets avec débogage IO, quelles que soient les deux raisons ci-dessus, veuillez fusionner les correctifs suivants directement pour éliminer l'avertissement:

```text
diff --git
a/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
b/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
index 595c340..d4e495a 100644
---
a/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
+++
b/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
@@ -6555,7 +6555,7 @@ public class ActivityTaskManagerService extends
IActivityTaskManager.Stub {
                 } catch (RemoteException e) {
                 }

-                if (!Build.isBuildConsistent()) {
+                if (0 && !Build.isBuildConsistent()) {
                     Slog.e(TAG, "Build fingerprint is not consistent, warning
user");
                     mUiHandler.post(() -> {
                         if (mShowDialogs) {
```

### Comment activer les options de réglage pour Ethernet dans les paramètres {#how-to-enable-the-setting-options-for-ethernet-in-settings}

Il n'y a pas d'option par défaut de réglage Ethernet dans les paramètres du système. Si Ethernet est nécessaire dans le projet, il peut être activé comme suit:

```text
  --- a/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -146,3 +146,6 @@ endif
 ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
 DEVICE_MANIFEST_FILE :=
device/rockchip/$(TARGET_BOARD_PLATFORM)/manifest_ab.xml
 endif

+# for ethernet
+BOARD_HS_ETHERNET := true
```

### A propos de AVB et de la sécurité {#about-avb-and-security-boot}

Pour les instructions et configurations liées au démarrage de sécurité AVB et de sécurité, vous pouvez consulter le document

```text
RKDocs/common/security/RK356X_SecurityBoot_And_AVB_instructions_CN.pdf
```

### Impossible d'utiliser les commandes IO {#cannot-use-io-commands}

Les commandes IO comptent sur DEVMEM qui est désactivé par défaut, de sorte qu'il n'est pas en mesure d'utiliser IO par défaut. Si vous avez besoin d'utiliser des commandes IO pour débogage, vous pouvez modifier comme suit:

```text
wlq@ubuntu:~/rk3562_Android14.0/$ vim mkcombinedroot/configs/android-14.config
```

Pour les produts GO, il faut modifier :

```text
wlq@ubuntu:~/rk3562_Android14.0$ vim mkcombinedroot/configs/android-14-go.config
```

supprimer la ligne suivante:

```text
# CONFIG_DEVMEM is not set
```

Si vous voulez compiler Android, vous devez également modifier le code suivant

```text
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
diff --git a/u/android-6.1/android-base.config b/u/android-6.1/android-
base.config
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

### Les règles de commande SN {#the-sn-command-rules}

Le SN doit commencer par une lettre et ne pas dépasser 14 octets.

### Échec sur LZ4 lors de la compilation du noyau {#failer-about-lz4-when-kernel-compiling}

le noyau compilant le journal de défaillance comme:

![Figure technique originale 8](/docs/rockchip-rk3576-android14-sdk/assets/en-p050-figure-01.webp)

problème: la version LZ4 du système est trop basse, et la version 1.8.3 ou supérieure est requise

```text
wlq@ubuntu:~$ lz4 -v
*** LZ4 command line interface 64-bits v1.8.3, by Yann Collet ***
refusing to read from a console
```

solution: copiez le LZ4 compilé par Android pour remplacer le LZ4 du système

```text
sudo cp out/host/linux-x86/bin/lz4 /usr/bin/lz4
```

### Fonction Android Samba {#android-samba-function}

fichier de référence

```text
RKDocs/android/Rockchip_Introduction_Android_Samba_CN.pdf
```

### Démarreur NFS {#nfs-boot}

Consultez les documents et correctifs :

```text
RKDocs/android/patches/customized_functions/nfs_boot_patch_v1.1.0.zip
```

### Mettre à jour RK3528 DDR 4BIT Chargeur {#update-rk3528-ddr-4bit-loader}

```text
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

### Affichage et toucher multi-écrans {#multi-screen-display-and-touch}

Document référencé

```text
RKDocs\android\patches\customized_functions/Android11异显开发说明.zip
```

### Sons différents d'écran {#different-screen-different-sound}

Document référencé

```text
RKDocs/android/patches/customized_functions/Dual_Audio_v1.0.zip
```

## ANNEXE A Configuration de l'environnement de compilation et de développement {#appendix-a-compiling-and-development-environment-setup}

### Initialisation d'un environnement de construction {#initializing-a-build-environment}

Cette section décrit comment configurer votre environnement de travail local pour construire les fichiers source Android. Vous devez utiliser Linux ou Mac OS; construire sous Windows n'est pas actuellement pris en charge. Pour un aperçu de l'ensemble du processus de révision et de mise à jour de code, voir Vie d'un patch. Note : Toutes les commandes de ce site sont précédées d'un signe dollar ($) pour les différencier de la sortie ou des entrées dans les fichiers. Vous pouvez utiliser le Click pour copier la fonction en haut à droite de chaque boîte de commande pour copier toutes les lignes sans les signes dollar ou triple-cliquez sur chaque ligne pour copier individuellement sans le signe dollar.

### Choisir une branche {#choosing-a-branch}

Certaines exigences pour l'environnement de construction sont déterminées par la version du code source que vous prévoyez compiler. Pour une liste complète des branches disponibles, voir Build Numbers. Vous pouvez également choisir de télécharger et de construire le dernier code source (appelé master), auquel cas vous n'aurez qu'à omettre la spécification de branche lorsque vous initialiserez le dépôt. Après avoir sélectionné une branche, suivez les instructions ci-dessous pour configurer votre environnement de construction.

### Configuration d'un environnement de construction Linux {#setting-up-a-linux-build-environment}

Ces instructions s'appliquent à toutes les branches, y compris le capitaine. La construction Android est régulièrement testée en interne sur les versions récentes d'Ubuntu LTS (14.04) et de Debian testing. La plupart des autres distributions devraient disposer des outils de construction nécessaires. Pour Gingerbread (2.3.x) et les versions plus récentes, y compris la branche maître, un environnement 64 bits est nécessaire. Les versions plus anciennes peuvent être compilées sur des systèmes 32 bits. Remarque : Voir la liste complète des exigences matérielles et logicielles, puis suivre les instructions détaillées pour Ubuntu et Mac OS ci-dessous.

### Installation du JDK {#installing-the-jdk}

La branche principale d'Android dans le projet Android Open Source (AOSP) est livré avec des versions préconstruites d'OpenJDK ci-dessous préconstruits/jdk/ donc aucune installation supplémentaire n'est nécessaire. Les anciennes versions d'Android nécessitent une installation séparée du JDK. Sur Ubuntu, utilisez OpenJDK. Voir les exigences JDK pour des versions précises et les sections ci-dessous pour des instructions. Pour Ubuntu >= 15.04 Exécutez ce qui suit :

```text
sudo apt-get update
sudo apt-get install openjdk-8-jdk
```

Pour Ubuntu LTS 14.04 Il n'y a pas de paquets compatibles OpenJDK 8 pour Ubuntu 14.04. Les paquets Ubuntu 15.04 OpenJDK 8 ont été utilisés avec succès avec Ubuntu 14.04. Les versions de paquets plus récentes (p. ex. celles pour 15.10, 16.04) ne fonctionnaient pas sur 14.04 en utilisant les instructions ci-dessous.

1. Téléchargez les paquets .deb pour l'architecture 64 bits à partir de old-releases.ubuntu.com:

```text
openjdk-8-jre-headless_8u45-b14-1_amd64.deb with SHA256
0f5aba8db39088283b51e00054813063173a4d8809f70033976f83e214ab56c0
openjdk-8-jre_8u45-b14-1_amd64.deb with SHA256
9ef76c4562d39432b69baf6c18f199707c5c56a5b4566847df908b7d74e15849
openjdk-8-jdk_8u45-b14-1_amd64.deb with SHA256
6e47215cf6205aa829e6a0a64985075bd29d1f428a4006a80c9db371c2fc3c4c
```

2. En option, confirmez les montants de contrôle des fichiers téléchargés sur la chaîne SHA256 listée avec chaque paquet ci-dessus. Par exemple, avec l'outil sha256sum:

```text
sha256sum {downloaded.deb file}
```

3. Installez les paquets & #160;:

```text
sudo apt-get update
```

Exécutez dpkg pour chacun des fichiers .deb que vous avez téléchargés. Il peut produire des erreurs en raison de dépendances manquantes:

```text
sudo dpkg -i {downloaded.deb file}
```

Pour corriger les dépendances manquantes :

```text
sudo apt-get -f install
```

Mettre à jour la version Java par défaut - optionnel En option, pour les versions Ubuntu ci-dessus mettre à jour la version Java par défaut en exécutant:

```text
sudo update-alternatives --config javasudo update-alternatives --config javac
```

Remarque : Si, lors d'une compilation, vous rencontrez des erreurs de version pour Java, consultez la version Java incorrecte pour les causes et les solutions probables. Installation des paquets requis (Ubuntu 14.04) Vous aurez besoin d'une version 64 bits d'Ubuntu. Ubuntu 14.04 est recommandé.

```text
sudo apt-get install git-core gnupg flex bison gperf build-essential zip curl
zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-
core-dev libx11-dev lib32z-dev ccache libgl1-mesa-dev libxml2-utils xsltproc
unzip python-pyelftools python3-pyelftools device-tree-compiler libfdt-dev
libfdt1
```

Remarque : Pour utiliser les outils SELinux pour l'analyse des politiques, installez également le paquet python-networkx. Remarque : Si vous utilisez LDAP et que vous voulez exécuter des tests ART, installez également le paquet libnss-sss:i386.

### Configuration de l'accès USB {#configuring-usb-access}

Sous les systèmes GNU/linux (et plus particulièrement sous les systèmes Ubuntu), les utilisateurs réguliers ne peuvent pas accéder directement aux périphériques USB par défaut. Le système doit être configuré pour permettre un tel accès. L'approche recommandée est de créer un fichier /etc/udev/rules.d/51-android.rules (en tant qu'utilisateur racine) et de copier les lignes suivantes dans celui-ci. doit être remplacé par le nom d'utilisateur réel de l'utilisateur qui est autorisé à accéder aux téléphones par USB.

```text
# adb protocol on passion (Rockchip products)
SUBSYSTEM=="usb", ATTR{idVendor}=="2207", ATTR{idProduct}=="0010", MODE="0600",
OWNER="<username>"
```

Ces nouvelles règles prennent effet la prochaine fois qu'un appareil est branché. Il pourrait donc être nécessaire de débrancher l'appareil et de le rebrancher dans l'ordinateur. On sait que cela fonctionne sur Ubuntu Hardy Heron (8.04.x LTS) et Lucid Lynx (10.04.x LTS). D'autres versions d'Ubuntu ou d'autres variantes de GNU/linux pourraient nécessiter des configurations différentes. Références : http://source.android.com/source/initializing.html

## ANNEXE B SSH enseignement sur l'exploitation à clé publique {#appendix-b-ssh-public-key-operation-instruction}

### ANNEXE B-1 Génération de clés publiques SSH {#appendix-b-1-ssh-public-key-generation}

Utilisez la commande suivante pour générer :

```text
ssh-keygen -t rsa -C "user@host"
```

Veuillez remplacer user@host par votre adresse e-mail.

![Figure technique originale 9](/docs/rockchip-rk3576-android14-sdk/assets/en-p054-figure-01.webp)

Il générera le fichier clé dans votre répertoire après que la commande a été exécutée avec succès.

![Figure technique originale 10](/docs/rockchip-rk3576-android14-sdk/assets/en-p054-figure-02.webp)

Veuillez garder soigneusement le fichier à clé privée id_rsa et le mot de passe générés, et envoyer id_rsa.pub à SDK version serveur administrateur par courriel.

### ANNEXE B-2 Utiliser la chaîne-clés pour gérer la clé {#appendix-b-2-use-key-chain-to-manage-the-key}

Vous recommandez d'utiliser la simple porte-clés outil pour gérer la clé. L'utilisation détaillée est la suivante:

1. Installer le logiciel de porte-clés :

```text
$sudo aptitude install keychain
```

2. Configurer pour utiliser la clé :

```text
$vim ~/.bashrc
```

Ajouter la commande suivante :

```text
eval `keychain --eval ~/.ssh/id_rsa`
```

Parmi eux, id_rsa est le nom du fichier de la clé privée. Connectez-vous à nouveau dans la console après avoir configuré comme ci-dessus, et il vous invite à saisir le mot de passe. Il suffit d'entrer le mot de passe utilisé pour générer la clé s'il y en a une. En outre, évitez d'utiliser un utilisateur de sudo ou root à moins que vous ne sachiez clairement comment traiter,

sinon, cela causera des problèmes d'autorité et de gestion.

### ANNEXE B-3 Plusieurs appareils utilisent la même clé publique ssh {#appendix-b-3-multiple-devices-use-the-same-ssh-public-key}

Afin de pouvoir utiliser sur différents appareils, vous pouvez copier le fichier clé privé ssh id_rsa vers le périphérique cible -.ssh/id_rsa. Ci-dessous, une indication apparaîtra si vous utilisez la mauvaise clé privée. Veuillez remplacer par la bonne clé privée.

![Figure technique originale 11](/docs/rockchip-rk3576-android14-sdk/assets/en-p055-figure-01.webp)

Après avoir ajouté la bonne clé privée, vous pouvez utiliser git pour cloner le code, montré comme suit l'image:

![Figure technique originale 12](/docs/rockchip-rk3576-android14-sdk/assets/en-p055-figure-02.png)

Une erreur ci-dessous peut survenir lors de l'ajout de la clé privée ssh :

```text
Agent admitted failture to sign using the key
```

Introduisez la commande suivante sur console peut la corriger.

```text
ssh-add ~/.ssh/id_rsa
```

### ANNEXE B-4 Commuter différentes clés publiques ssh sur un appareil {#appendix-b-4-switch-different-ssh-public-keys-on-one-device}

Vous pouvez vous référer au document ssh_config pour configurer ssh.

```text
~$ man ssh_config
```

![Figure technique originale 13](/docs/rockchip-rk3576-android14-sdk/assets/en-p056-figure-01.webp)

Utilisez les commandes suivantes pour configurer ssh pour l'utilisateur actuel.

```text
~$ cp /etc/ssh/ssh_config ~/.ssh/config
~$ vi .ssh/config
```

Comme l'image ci-dessous, identifiez un autre fichier ssh répertoire .ssh1/id_rsa , comme clé privée de certificat. De cette façon, vous pouvez changer de clés.

![Figure technique originale 14](/docs/rockchip-rk3576-android14-sdk/assets/en-p056-figure-02.webp)

### ANNEXE B-5 Gestion des principales autorités {#appendix-b-5-key-authority-management}

Le serveur peut surveiller en temps réel la clé spécifique, les temps de téléchargement, l'IP et d'autres informations. Si un cas anormal est trouvé, il interdira l'autorité de téléchargement de la clé correspondante. Veuillez garder soigneusement le fichier de clé privée. NE PAS ré-autoriser le produit au tiers.

### ANNEXE B-6 Instructions pour la demande d'autorisation Git {#appendix-b-6-git-authority-application-instruction}

Générer la clé publique comme décrit ci-dessus et demander par le canal d'autorisation SDK éditeur , pour la permission de téléchargement de code. Soumettre seulement la clé publique, jamais la clé privée ou la phrase de passe.

## Différences de source et contrôles avant utilisation {#source-differences-and-checks-before-use}

Les deux sources sont V1.0.0, dans le contexte de sortie d'Android 14 RKR4. Le document chinois 789 contient 53 pages; le document anglais 790 en contient 57. L'organisme technique, la FAQ et les annexes A/B sont conservés. Le chinois utilise des chiffres de source chinoise; l'anglais, le russe et l'allemand utilisent des chiffres de source anglaise, les étiquettes originales de l'interface utilisateur n'étant pas modifiées.

- Les exemples chinois de synchronisation/merge utilisent `android-14.0-mid-rkr4`; l'anglais utilise toujours `android-14.0-mid-rkr1`, avec une sortie de tag-history différente. La commande chinoise RKR4 est fournie ci-dessous. Les FAQ plus tard mélangent les descriptions et noms de fichiers RKR1/RKR6; ces exemples ne justifient pas le mélange des versions SDK.
- Les descriptions de déjeuner chinois spécifient par défaut DTS `rk3576-evb1-v10.dts`, omis en anglais. L'aide de construction chinoise se termine avec `lunch rk3576_u-userdebug`; l'anglais conserve `lunch rk3588_t-userdebug` sans lien de parenté. L'exemple combiné chinois est `./build.sh -UKAup`; le tableau utilise séparément `./build.sh -AUCKu`. Vérifiez les options sensibles aux cas par rapport au script de sortie.
- Chinois dit explicitement que GKI est désactivé par défaut ; son patch change de `BOARD_BUILD_GKI := false` en `true` et permet à GKI d'activer automatiquement A/B. L'anglais a le même patch, mais décrit ensuite les faux invalidants A/B. Faux n'est pas le réglage d'activation. Chinese super.img comprend odm, fournisseur, système, produit et system_ext; liste anglaise seulement les trois premiers. Vérifiez la configuration réelle de la partition du produit.
- Pour supprimer le support 32 bits, les correctifs chinois `rk3576_u/BoardConfig.mk`; l'anglais conserve `rk3562_ugo/BoardConfig.mk` et `rk3562-rk817-tablet-v10`. L'exemple original est conservé et le patch chinois RK3576 est fourni ci-dessous. Ne pas appliquer les chemins RK3562 aveuglément sur RK3576.
- L'anglais ajoute RK3568S à la liste de support historique OTP. Aucune des deux listes ne définit le support RK3576. L'exception trust.img RK3566/RK3568 n'est pas non plus une revendication RK3576. ramdis est l'orthographe source; la ligne boot-debug.img appelle ambiguëment l'image - - cette boot.img : vérifier l'image de débogue réelle.
- `logcat ActivityManager:I MyApp:D *:S` admet uniquement ces balises aux priorités spécifiées ou supérieures et les autres silences ; il n'exclut pas ces balises. `WishTV:I` inclut I et les priorités supérieures, pas moi seul. Les descriptions ADB d'un seul client/hôte unique sont le modèle d'utilisation source, et non une limite de protocole universelle.
- Source `mkiamge.sh`, Android_T/Android_U, `@android_t`/`@android_u` et les anciennes étiquettes de branche peuvent être des exemples inexistants. Vérifiez le SDK réel; les identifiants n'ont pas été réécrits en silence. La suppression d'un avertissement de compatibilité ne résout pas les images incompatibles.
- Annexe A Ubuntu 14.04, OpenJDK 8 et les instructions de maître sont des matériaux historiques en amont, pas les recommandations actuelles d'environnement Android 14. Suivez le corps du SDK et les exigences de libération réelles. F2FS `fsync_mode=nobarrier` risque de perdre des données sur une panne d'alimentation même avec une batterie; EXT4 n'est pas non plus une garantie absolue de perte d'énergie.
- Flashing, repartitionnement et réinitialisation en usine peuvent effacer les données. Sauvegarder et confirmer le tableau, les images et la table de partition. Les écritures OTP/eFuse peuvent être irréversibles. La copie à clé privée SSH, authorized_keys et les exemples de permission sont uniquement pour les environnements autorisés : n'effacez pas les fichiers d'autorisation existants ou ne divulguez pas de clés/mots de passe privés. Soumettre seulement la clé publique pour l'autorisation de téléchargement.


### Supplément chinois de base: fusion RKR4 et configuration 64 bits RK3576 {#chinese-baseline-supplement-rkr4-merge-and-rk3576-64-bit-configuration}

```text
git merge android-14.0-mid-rkr4
```

```diff
diff --git a/rk3576_u/BoardConfig.mk b/rk3576_u/BoardConfig.mk
index c06433e..dc9cc50 100644
--- a/rk3576_u/BoardConfig.mk
+++ b/rk3576_u/BoardConfig.mk
@@ -18,3 +18,11 @@ PRODUCT_KERNEL_DTS := rk3576-evb1-v10
 CAMERA_SUPPORT_AUTOFOCUS := true
 BOARD_BUILD_GKI := true
 include device/rockchip/rk3576/rk3576_u/BoardConfig.mk
+
+DEVICE_IS_64BIT_ONLY := true
+
+TARGET_2ND_ARCH :=
+TARGET_2ND_ARCH_VARIANT :=
+TARGET_2ND_CPU_ABI :=
+TARGET_2ND_CPU_ABI2 :=
+TARGET_2ND_CPU_VARIANT :=
```

Documentation officielle: [Rockchip](https://www.rock-chips.com/) · [Android](https://source.android.com/) · [ArmSoM](https://docs.armsom.org/).

{% endraw %}
