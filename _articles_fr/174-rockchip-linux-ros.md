---
title: 'Rockchip ROS Linux: Compilation, intégration et exécution d''applications'
description: 'Rockchip ROS Linux: Compilation, intégration et exécution d''applications Buildroot — V1.0.2'
excerpt: 'Rockchip ROS Linux: Compilation, intégration et exécution d''applications'
translation_key: 174-rockchip-linux-ros
slug: 174-rockchip-linux-ros
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ROS
- Construire la racine
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip ROS Linux: Compilation, intégration et exécution d'applications

Référence de la plateforme basée sur des sources V1.0.2 chinoises/anglaises décrivant ROS dans Rockchip Linux SDK. Portée de la source : RK3XXX, noyau 4.4; RK3308 est l'exemple. Vérifier le véritable ArmSoM SoC, SDK/BSP et le noyau ; la prise en charge de chaque tableau n'est pas implicite. Les sorties sont des exemples sources, et non des mesures ArmSoM. La source n'a pas de chiffres techniques; aucun n'est inventé.

Différences de source : la page 5 diff anglaise a un préfixe `@@ -46,6 +46,7 @@ source` supplémentaire. Les quatre langues utilisent la diff complète chinoise tout en enregistrant la différence. La sortie de construction est rootfs.squashfs; le texte clignotant dit rootfs.img en chinois et Rootfs.img en anglais. Ne pas supposer l'interchangeabilité; vérifiez l'artefact SDK réel. Les lignes d'aide Config.in ne sont pas indentées dans la source et sont conservées comme exemples de source; vérifiez la syntaxe Kconfig avant l'utilisation. Aucune commande build, flash ou runtime exécutée.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

## 1. Aperçu général {#1-overview}

Rockchip Linux SDK intégré ROS qui fournit une gamme de bibliothèques et d'outils pour aider les développeurs de logiciels à créer des applications robotiques. Version ROS qui Rockchip intégré sont Indigo et cinétique.

## 2. Construire {#2-build}

Il y a deux configurations par défaut de ros_indigo.config et ros_kinetic.config sous le répertoire buildroot/configs/rockchip. Avant de construire rootfs, ajoutez ros_xxx.config à la configuration correspondant à rootfs. Prenez le SDK Linux RK3308 comme exemple. D'autres sont similaires, modifier buildroot/configs/rockchip_rk3308_release_defconfig:

```text
diff --git a/configs/rockchip_rk3308_release_defconfig b/configs/rockchip_rk3308_release_defconfig
index f905f16..a2afac1 100644
--- a/configs/rockchip_rk3308_release_defconfig
+++ b/configs/rockchip_rk3308_release_defconfig
@@ -135,3 +135,4 @@ BR2_TARGET_ROOTFS_SQUASHFS=y
 # BR2_TARGET_ROOTFS_TAR is not set
 BR2_PACKAGE_HOST_MKE2IMG=y
 BR2_PACKAGE_HOST_VBOOT_UTILS=y
+#include "ros_indigo.config"
```

Et ensuite lancez ./build.sh . Ou d'abord sélectionner le rockchip_rk3308_release correspondant à la source envsetup.sh, puis lancer make . La compilation pour la première fois prendra quelques heures. Une fois la compilation terminée, buildroot/output/rockchip_rk3308_release/images/rootfs.squashfs qui est le firmware rootfs sera généré.

## 3. Ajouter le nouveau code ROS {#3-add-the-new-ros-code}

Il y a un ros_sample fourni: https://github.com/DZain/ROS_Sample.git Mettez le projet à l'extérieur, et renommez-le à beginner_tutorials. Puis ajoutez les fichiers et modifications suivants dans buildroot:

1. vi buildroot/package/rockchip/ros/beginner_tutorials/Config.in , ajouter le contenu suivant:

```text
config BR2_PACKAGE_BEGINNER_TUTORIALS
bool "beginner tutorials"
select BR2_PACKAGE_ROSCPP
select BR2_PACKAGE_ROSPY
select BR2_PACKAGE_STD_MSGS
select BR2_PACKAGE_GENMSG
help
beginner tutorials
```

L'option de sélection dans la Config dépend des dépendances du projet.

2. vi buildroot/package/rockchip/ros/beginner_tutorials/beginner_tutorials.mk

```text
BEGINNER_TUTORIALS_VERSION = 1.0.0
BEGINNER_TUTORIALS_SITE_METHOD = local
BEGINNER_TUTORIALS_SITE = $(TOPDIR)/../external/beginner_tutorials

BEGINNER_TUTORIALS_DEPENDENCIES = roscpp rospy std-msgs genmsg

${eval ${catkin-package}}
```

3. Ajouter beginner_tutorials à buildroot :

```text
diff --git a/package/rockchip/ros/Config.in b/package/rockchip/ros/Config.in
index e26003aa9f..cb6f6c18e6 100644
--- a/package/rockchip/ros/Config.in
+++ b/package/rockchip/ros/Config.in
@@ -46,6 +46,7 @@ source "package/rockchip/ros/cmake_modules/Config.in"
 source "package/rockchip/ros/rospack/Config.in"
 source "package/rockchip/ros/orocos_kinematics_dynamics/Config.in"
 source "package/rockchip/ros/image-common/Config.in"
+source "package/rockchip/ros/beginner_tutorials/Config.in"
 source "package/rockchip/ros/bond-core/Config.in"
 source "package/rockchip/ros/nodelet-core/Config.in"
```

4. Construire Exécuter la source envsetup.sh dans le répertoire racine SDK, sélectionnez rockchip_rk3308_release (Si vous l'avez déjà exécuté, ne devez pas l'exécuter à nouveau). Configurer make menuconfig , utiliser le menu de recherche d'ouverture '/', rechercher BEGINNER_TUTORIALS (à l'étape 1, défini dans Config.in), et sélectionner. Enregistrer la configuration. Construisez avec make. (Ou utilisez directement beginner_tutorials. Reconstruire en utilisant la marque beginner_tutorials-dirclean && make beginner_tutorials )

## 4. Clignote {#4-flashing}

Veuillez consulter les documents de sortie de Rockchip Linux SDK pour des instructions sur la façon de flasher le firmware. Il n'entrera pas dans les détails ici. Il suffit de télécharger le Rootfs.img généré par le bâtiment ROS vers la partition rootfs correspondante.

## 5. Courez {#5-run}

Les étapes à suivre pour exécuter le ROS sont les suivantes:

1. Configurer les variables d'environnement

```text
source /opt/ros/indigo/setup.sh
```

2. Exécuter le roscore

```text
roscore &
```

3. Exécutez le code Prenez le beginner_tutorials comme exemple :

```text
rosrun beginner_tutorials talker
```

Résultat de la course:

```text
[ INFO] [1501923947.458788791]: hello world 0
[ INFO] [1501923947.558904332]: hello world 1
[ INFO] [1501923947.658774958]: hello world 2
[ INFO] [1501923947.758644458]: hello world 3
[ INFO] [1501923947.858779666]: hello world 4
[ INFO] [1501923947.958779291]: hello world 5
```

(Le code beginner_tutorials est une paire de programmes, "talker" est utilisé pour envoyer et "listener" est utilisé pour écouter, ouvrir le seul orateur, nombre s'accumulera continuellement, et il n'y a pas de phénomène lors de l'ouverture de l'auditeur seul, mais lorsque le parleur est ouvert en même temps, deux programmes numéro impression simultanément)

{% endraw %}
