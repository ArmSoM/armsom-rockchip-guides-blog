---
title: 'Rockchip Linux ROS2: Docker Cross-Compilation, Intégration Buildroot et Dépannage'
description: 'Rockchip Linux ROS2: Docker Cross-Compilation, Intégration Buildroot et Dépannage — V1.1.1'
excerpt: 'Rockchip Linux ROS2: Docker Cross-Compilation, Intégration Buildroot et Dépannage'
translation_key: 175-rockchip-linux-ros2
slug: 175-rockchip-linux-ros2
lang: fr
date: '2026-10-24'
category: linux
author: Rédaction ArmSoM · documentation source Rockchip
products: []
tags:
- ArmSoM
- Rockchip
- ROS2
- Construire la racine
- Coq
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Préface technique (source p2) : Certains SDK Linux RK intègrent les constructions ROS1 ; ROS1 est hors de ce document. Voir buildroot/package/rockchip/ros et docs/. Pour ROS2, le SDK fournit des dépendances seulement, tandis que Docker construit ROS2, découplant ROS2 du SDK pour faciliter les mises à niveau et la maintenance. Les références ROS2 [1][2] offrent des images de Docker de compilation croisée bras/aarch64 telles que Dockerfile_ubuntu_arm64_prebuilt[2], mais ciblent uniquement Ubuntu18.04(bionic), sensiblement différentes des roofs RK. Les trois étapes sont : construire RK Linux SDK avec des dépendances telles que python3, blue, opencv et eigen; entrer Docker et construire ROS2 en utilisant Ubuntu, la chaîne d'outils croisée SDK et Sysroot; sortir Docker et reconditionner les rooffs SDK. La source rapporte des constructions rousses, galactiques, humbles et en fer. Son champ d'application est RK356x, RK3588 et d'autres puces arm64, indépendamment de la version du noyau; c'est la portée source, pas la validation matérielle ArmSoM.

# Rockchip Linux ROS2: Docker Cross-Compilation, Intégration Buildroot et Dépannage

Référence de la plate-forme: exemples CN/EN V1.1.1, RK Linux SDK/Buildraot, RK356x/RK3562. La compatibilité version et Python apparaissent ci-dessous; les rootfs 32 bits ne sont pas vérifiés/supportés dans la source. Vérifier le SDK, la chaîne d'outils et les roofs pour le panneau ArmSoM réel; aucune validation matérielle n'a été effectuée. Les temps de construction et les sorties sont des exemples de fournisseurs. Ni l'un ni l'autre PDF ne contient de chiffres techniques; tous les tableaux et codes sont modifiables.

Les ambiguïtés de source sont conservées : les deux commandes de conteneur de docker cp copient ros2-sources.tar.gz bien que les étapes ultérieures nécessitent ros2-build-scripts.tar.gz. Les noms build_ros2.sh/build-ros2.sh, pybind11_verdor et cross_compile.mimix/mimix versus cross-compile.mixin sont incohérents. Ce ne sont pas des scripts validés. Supprimer _FORTIFY_SOURCE est une proposition de dépannage source qui peut affaiblir les protections et nécessite un examen. Les opérations de programmation et d'échange changent le système; aucune n'a été exécutée. La source est préservée.

Explications de code-commentaire chinois : Dockerfiles crée des images ; les deux archives d'images sont des images préconçues ; les patchs linux-sdk contiennent des correctifs SDK potentiellement manquants ; MD5SUM vérifie les archives ; les scripts contiennent des scripts/patches de construction et les sources les dépendances source. Ajouter LTTNG_TOOLS manquant pour le fer; newgrp entre dans le groupe Docker; d'abord obtenir l'ID du conteneur; ne pas omettre ./ (annuaire courant); compilations réussies afficher l'invite de l'échantillon; remplir Docker TRY_RUN valeurs en utilisant les résultats de la carte; la commande roofs reconditionne l'image; strace affiche une recherche incorrecte sous sysroot de chaîne d'outils/$CMAKE_PREFIX_PATH.

[Documentation ArmSoM](https://docs.armsom.org/) · [Documentation ROS2](https://docs.ros.org/)

## 1. Versions de ROS2 {#1-versions-of-ros2}

Rockchip Linux SDK est construit sur la base du système Buildroot, et la chaîne d'outils et les paquets logiciels sont continuellement mis à jour aux versions les plus récentes. Par conséquent, le dernier SDK peut rencontrer certains bogues lors de la compilation de ROS2. Pour les méthodes de compilation que nous avons fournies, nous essayons de corriger la version autant que possible: Version corrigée du code source ROS2, le télécharger à partir du githup ROS2, et assurez-vous que le numéro de version de chaque paquet logiciel Les numéros de version de chaque version ROS2 sont les suivants:

| Version de la version ROS2 | Numéro de la version | Lien |
| --- | --- | --- |
| rousseur | ros2-release-foxy-20230620 | https://github.com/ros2/ros2/releases/tag/release-foxy-20230620 |
| Galactique | ros2-release-galactique-20221209 | https://github.com/ros2/ros2/releases/tag/release-galactic-20221209 |
| humble | ros2-libérer-humble-20230724 | https://github.com/ros2/ros2/releases/tag/release-humble-20230724 |
| fer | ros2-release-fer-20230912 | https://github.com/ros2/ros2/releases/tag/release-iron-20230912 |

Les versions RK Linux SDK qui ont été construites avec succès:

| Linux SDKBuildrootVersion | PythonVersion | Correspondance avec l'image Docker | Remarques |
| --- | --- | --- | --- |
| linux-5.10-stan-rkr1 | Python 3,10.5 | construction de jammy-ros2 | Nécessité d'ajouter un correctif ros2_dep.config |
| linux-4.19-gen-rkr3 | Python 3,8.6 | focal-ros2-construction | Nécessité de mettre à jour et d'activer les paquets patch liés à lttng:lttng-tools(2.12.3), lttng-libust(2.12.3), liburcu(0.13.0) doit être mis à jour |

Note : Les versions Python dans Docker host et Target roofs doivent être cohérentes Non vérifiées pour les systèmes 32 bits

## 2. Fichiers et instructions de construction à Docker {#2-files-and-instructions-of-building-in-docker}

Les correctifs, les images Docker et le code source décrits dans cette section peuvent être téléchargés à partir de l'adresse suivante:

```text
https://console.zbox.filez.com/l/iJBMWZ
```

```text
tree
.
├── docker-focal-python38
│   └── rosdep.Dockerfile     # 制作Docker Image的Dockerfile
├── docker-jammy-python310
│   └── rosdep.Dockerfile     # 制作Docker Image的Dockerfile
├── focal-ros2-build.tar.gz   # 根据Dockerfile制作好的Docker Image
├── jammy-ros2-build.tar.gz   # 根据Dockerfile制作好的Docker Image
├── linux-sdk-patches
│   └── buildroot             # RK Linux SDK不同发布版本有可能会缺少的补丁
│       ├── 0001-package-add-libasio.patch
│       └── 0002-configs-rockchip-add-ros2-build-dependencies.patch
├── MD5SUM.txt                # 各压缩包的MD5SUM检验码
├── ros2-build-scripts.tar.gz # 编译脚本及补丁
└── ros2-sources.tar.gz       # ROS2及其部分依赖库的源码包
```

Dans le répertoire Buildroot de RK Linux SDK, vérifiez s'il y a un fichier ros2_dep.config,

```text
ls buildroot/configs/rockchip/ros2_dep.config
buildroot/configs/rockchip/ros2_dep.config

# 如该ros2_dep.config中缺少：LTTNG_TOOLS，⼿动加上（ROS2 iron有依赖）
tail -f buildroot/configs/rockchip/ros2_dep.config
# Required by ros2-iron tracetools; With LTTNG foxy/galactic/humble will build tracetools too.
BR2_PACKAGE_LTTNG_TOOLS=y
BR2_PACKAGE_LTTNG_LIBUST=y
```

Si ce fichier n'existe pas, vous devez ajouter les 2 correctifs suivants dans le répertoire Buildroot

```text
0001-package-add-libasio.patch
0002-configs-rockchip-add-ros2-build-dependencies.patch
```

Vérifier si les outils lttng (2.12.3), lttng-libust(2.12.3), liburcu (0.13.0) satisfont aux exigences de la version

## 3. Dépendances du bâtiment ROS2 {#3-dependencies-of-building-ros2}

Dans le projet Buildroot de RK Linux SDK, ros2_dep.config fournit les paquets de dépendance nécessaires pour construire et exécuter ROS2, qui doivent être ajoutés et construits à rootfs. Par exemple, ajouter ros2_dep.config à rockchip_rk356x_robot_defconfig :

```text
git diff
--- a/configs/rockchip_rk356x_robot_defconfig
+++ b/configs/rockchip_rk356x_robot_defconfig
@@ -10,6 +10,7 @@
 #include "wifi.config"
 #include "debug.config"
 #include "bt.config"
+#include "ros2_dep.config"
 BR2_TARGET_GENERIC_HOSTNAME="rk356x_robot"
 BR2_TARGET_GENERIC_ISSUE="Welcome to RK356X Buildroot For Robot"
 BR2_ROOTFS_OVERLAY:="board/rockchip/common/robot/base board/rockchip/common/wifi"
```

Une fois que les roofs sont entièrement construits, vous pouvez continuer les étapes suivantes.

## 4. Linux (Ubuntu) Préparation de l'environnement PC {#4-linux-ubuntu-pc-environment-preparation}

Installez le programme Docker dans un PC Ubuntu :

```text
sudo apt install docker.io
sudo usermod -aG docker $USER
newgrp docker  # 登录到docker⽤⼾组
```

### 4.1 Importer l'image Docker {#41-import-docker-image}

Vérifiez d'abord la version Python construite par RK Linux SDK, par exemple :

```text
./buildroot/output/rockchip_rk3562_robot/host/bin/python --version
Python 3.10.5
```

Selon le numéro de version Python, correspondez à l'image Docker correspondante:

| Version Python | Correspondance avec l'image Docker |
| --- | --- |
| Python 3,10.5 | construction de jammy-ros2 |
| Python 3,8.6 | focal-ros2-construction |

Sélectionnez jammy-ros2-build, importer et entrer Docker Container:

```text
gunzip jammy-ros2-build.tar.gz
docker image load -i jammy-ros2-build.tar
docker run -it --mount type=bind,source=/home/zsq/29/linux-sdk/buildroot/output/rockchip_rk3562_robot/,target=/buildroot jammy-ros2-build
```

source= doit être modifiée au chemin absolu du répertoire de sortie construit par le SDK Linux correspondant Après avoir entré Container, l'utilisateur par défaut est constructeur et le mot de passe par défaut est : rockchip

### 4.2 Copier le paquet de code source et de scripts de compilation {#42-copy-the-compilation-script-and-source-code-package}

Utilisez la commande docker container cp pour copier les fichiers requis:

```text
# ⾸先查找已登录的container ID
docker container ls
CONTAINER ID   IMAGE              COMMAND       CREATED          STATUS
PORTS     NAMES
c519d9d668f9   jammy-ros2-build   "/bin/bash"   15 minutes ago   Up 15 minutes
          pedantic_feynman

docker container cp ros2-sources.tar.gz c519d9d668f9:/tmp/
docker container cp ros2-sources.tar.gz c519d9d668f9:/tmp/
```

Dans le Conteneur, décompresser :

```text
builder@c519d9d668f9:/opt/ros$ ls /tmp/
ros2-build-scripts.tar.gz  ros2-sources.tar.gz

builder@c519d9d668f9:/opt/ros$ tar zxf /tmp/ros2-build-scripts.tar.gz -C /
builder@c519d9d668f9:/opt/ros$ tar zxf /tmp/ros2-sources.tar.gz -C /

builder@c519d9d668f9:/opt/ros$ ls
cross-compile  foxy  galactic  humble  iron
```

### 4.3 Modifier le numéro de version Python dans le Script {#43-modify-the-python-version-number-in-the-script}

Vérifiez /opt/ros/cross-compile/cross-compile.mixin et build_ros2.sh , et changez le numéro de version Python en numéro de version correspondant au SDK Linux RK, par exemple : 310 est changé à 38, où 310 représente la version Python 3.10, et ainsi de suite.

3.10 modifié à 3,8

### 4.4 (facultatif) Construire ROS2 dans Docker {#44-optional-build-ros2-in-docker}

Si vous voulez faire une image Docker dès le début, vous pouvez utiliser le rosdep.Dockerfile fourni par RK:

```text
docker build -t jammy-ros2-build -f rosdep.Dockerfile ./  # "./"不要少拷⻉了，表⽰当前⽬录
```

### 4.5 (facultatif) Télécharger le code source {#45-optional-download-source-code}

Si vous devez télécharger le code source d'autres versions vous-même, après avoir entré Docker, vous pouvez utiliser vcs-import :

```text
cd /opt/ros/foxy
mkdir src
vcs-import -w 10 --retry 10 --skip-existing --recursive src < ros2-release-foxy-20230620/ros2.repos
```

## 5. Construire ROS2 {#5-build-ros2}

Double vérification : RK Linux SDK a été ajouté avec ros2_dep.config , et rootfs a été entièrement construit et passé. La Docker Image sélectionnée correspond au Python compilé par RK Linux SDK Sélectionnez la version requise ROS2 et exécutez les commandes suivantes en séquence :

```text
ls /opt/ros
cross-compile  foxy  galactic  humble  iron
cd /opt/ros/iron
./prepare-source.sh
./build-ros2.sh
# 编译成功后，应有类似提⽰:
...
Summary: 317 packages finished [15min 37s]
...
build ros quit & cleanup
```

Note : Les fichiers cibles compilés sont situés dans le répertoire /buildroot/target/opt/ros. Le processus de compilation intermédiaire est stocké dans le répertoire /buildroot/build/ros. Une compilation réussie est indiquée si build_ros2.sh n'entraîne aucune erreur. Cependant, certains paquets ne peuvent pas être compilés ou exécutés dans l'environnement Buildroot SDK, comme : rviz, qui s'appuie sur X11/desktop. Si vous avez besoin de cette fonctionnalité, utilisez l'image Ubuntu bras directement au lieu de Buildroot. tortuesim, qui compte sur l'interface utilisateur pour afficher. Pour exclure la compilation d'un paquet particulier, créez un fichier COLCON_IGNORE dans le chemin src correspondant. Par exemple, touchez src/ros/ros_tutorials/turtlesim/COLCON_IGNORE .

### Résultats fastrtps TRY_RUN invite: {#results-fastrtps-try_run-prompt}

shastrtps TRY_RUN invite:

```text
--- stderr: fastrtps
CMake Error: TRY_RUN() invoked in cross-compiling mode, please set the following
cache variables appropriately:
   SM_RUN_RESULT (advanced)
   SM_RUN_RESULT__TRYRUN_OUTPUT (advanced)
For details see /buildroot/build/ros/fastrtps/TryRunResults.cmake
```

Vous devez suivre les instructions pour mettre l'application sur le tableau et l'exécuter, et remplir les résultats selon les instructions. Par exemple:

```text
root@rk3562-buildroot:/# /tmp/cmTC_4f573-SM_RUN_RESULT
PTHREAD_RWLOCK_PREFER_READER_NP

# 根据上述执⾏结果，在docker中填⼊结果：
cat /buildroot/build/ros/fastrtps/TryRunResults.cmake
....
set( SM_RUN_RESULT
     "0"
     CACHE STRING "PTHREAD_RWLOCK_PREFER_READER_NP" FORCE)

set( SM_RUN_RESULT__TRYRUN_OUTPUT
     "0"
     CACHE STRING "PTHREAD_RWLOCK_PREFER_READER_NP" FORCE)
```

rosbag2_cpp TRY_RUN invite :

```text
--- stderr: rosbag2_cpp
CMake Error: TRY_RUN() invoked in cross-compiling mode, please set the following
cache variables appropriately:
   HAVE_SANITIZERS_EXITCODE (advanced)
   HAVE_SANITIZERS_EXITCODE__TRYRUN_OUTPUT (advanced)
For details see /buildroot/build/ros/rosbag2_cpp/TryRunResults.cmake
```

Comme ci-dessus, vous devez suivre les instructions pour mettre l'application sur le tableau et l'exécuter, et remplir les résultats selon les instructions. Par exemple:

```text
  set( HAVE_SANITIZERS_EXITCODE
       "127"
       CACHE STRING "error while loading shared libraries: liblsan.so.0: cannot open shared object file: No such file or directory" FORCE)

  set( HAVE_SANITIZERS_EXITCODE__TRYRUN_OUTPUT
       "127"
       CACHE STRING "error while loading shared libraries: liblsan.so.0: cannot open shared object file: No such file or directory" FORCE)
```

### 5.2 Construisez un paquet ROS2 et une application séparément {#52-build-a-ros2-package-and-application-separately}

Utiliser le paramètre de compilation de colcon --packages-select <pacage_name> pour construire un paquet séparément. Veuillez consulter la compilation de colcon --help pour plus de détails.

## 6. Paquet roofs et Exécuter ROS2 {#6-package-rootfs-and-run-ros2}

Lorsque vous terminez la compilation ROS2 ci-dessus, entrez le sdk buildroot et re-emballez les rootfs. ROS2 est installé dans le répertoire /opt/ros.

```text
cd /data/linux-sdk/rk3562
./build.sh rootfs   # 重新打包rootfs.img
```

Après avoir clignoté rootfs.img, entrez le tableau rk3562 EVB et exécutez Hello World Demo:

```text
# cd /opt/ros/
# export COLCON_CURRENT_PREFIX=/opt/ros
# export ROS_HOME=/userdata/
# source ./local_setup.sh
# ros2 pkg list
# ros2 pkg executables

# ros2 run demo_nodes_cpp listener &
# ros2 run demo_nodes_cpp talker
[INFO] [1501839280.834017748] [talker]: Publishing: 'Hello World: 1'
[INFO] [1501839280.839280957] [listener]: I heard: [Hello World: 1]
[INFO] [1501839281.831636015] [talker]: Publishing: 'Hello World: 2'
[INFO] [1501839281.835092640] [listener]: I heard: [Hello World: 2]
[INFO] [1501839282.831618532] [talker]: Publishing: 'Hello World: 3'
[INFO] [1501839282.835336782] [listener]: I heard: [Hello World: 3]

# ros2 run demo_nodes_py listener &
# ros2 run demo_nodes_py talker
```

## 7. Bugs de compilation communs qui ont été corrigés {#7-common-compilation-bugs-that-have-been-fixed}

### 7.1 Mémoire insuffisante de l'hôte de compilation {#71-insufficient-memory-of-compilation-host}

L'espace d'échange peut être activé, comme zram:

```text
sudo -i su
# modprobe zram
# echo 12G > /sys/block/zram0/disksize
# echo 6G > /sys/block/zram0/mem_limit
# mkswap /dev/zram0
# swapon  /dev/zram0
# free -h
              total        used        free      shared  buff/cache   available
Mem:           14Gi       3.9Gi       5.5Gi        27Mi       5.4Gi        10Gi
Swap:          11Gi       2.7Gi       9.3Gi
```

### 7.2 Signaler `GLIBCXX_3.4.30' non trouvé lors de la course sur le tableau {#72-reports-glibcxx_3430-not-found-when-running-on-the-board}

```text
root@rk3562-buildroot:/opt/ros-foxy# ros2 run demo_nodes_cpp talker
/opt/ros-foxy/lib/demo_nodes_cpp/talker: /lib/libstdc++.so.6: version
`GLIBCXX_3.4.30' not found (required by /opt/ros-foxy/lib/librclcpp.so)
/opt/ros-foxy/lib/demo_nodes_cpp/talker: /lib/libstdc++.so.6: version
`GLIBCXX_3.4.30' not found (required by /opt/ros-foxy/lib/libspdlog.so.1)
```

Comme il existe de nombreuses versions de RK Linux SDK et que la version de la chaîne d'outils est constamment mise à jour, il est nécessaire d'utiliser l'outil de connexion de Linux SDK pour compiler Roofs pour compiler ROS2.

### 7.3 Il y a une bibliothèque dynamique x86_64 dans le résultat de compilation {#73-there-is-x86_64-dynamic-library-in-the-compilation-result}

```text
ls /opt/ros/lib/python3.10/site-packages/rclpy/_rclpy_pybind11.cpython-310-x86_64-linux-gnu.so
```

Il y a en effet quelques problèmes connus avec pybind11 dans un environnement de compilation croisée : Le python est le fichier exécutable du côté HOST, de sorte qu'une série de paramètres sont également générés sur la base du côté HOST, comme :

```text
PYTHON_MODULE_EXTENSION:INTERNAL=.cpython-310-x86_64-linux-gnu.so
```

Dans le nouveau code de pybind11/tools/FindPythonLibsNew.cmake , il est recommandé que si c'est Cross Compling, vous puissiez ajouter manuellement des paramètres python externes. Sur la base de ceci,

1. Modifier pybind11 dans src/ros2/pybind11_vendor pour passer à v2.10.2

2. Et définissez les 2 paramètres suivants dans pybind11_verdor/CMakeLists.txt pour spécifier le PYTHON_MODULE_EXTENSION détaillé:

```text
     list(APPEND extra_cmake_args "-DPYBIND11_PYTHONLIBS_OVERWRITE=OFF")
     list(APPEND extra_cmake_args "-DPYTHON_MODULE_EXTENSION=.cpython-310-aarch64-linux-gnu.so")
```

3. Dans le cas de la cross-compile.mixin, il faut également déclarer:

```text
- "-DPYBIND11_PYTHONLIBS_OVERWRITE=OFF"
- "-DPYTHON_MODULE_EXTENSION=.cpython-310-aarch64-linux-gnu.so"
```

Après les modifications ci-dessus, on a encore constaté que lorsque rclpy a été compilé, le PYTHON_MODULE_EXTENSION obtenu dans le CMakeCache.txt pointait toujours vers "x86_64", mais quand il a été compilé pour la deuxième fois, il serait modifié à l'aarch64 attendu. La raison en est :

1. Dans pybind11/tools/pybind11NewTools.cmake , si PYBIND11_PYTHON_EXECUTABLE_LAST n'a pas été configuré ou si sa valeur a été modifiée, PYTHON_MODULE_EXTENSION sera effacée directement

```text
    76 if(NOT ${_Python}_EXECUTABLE STREQUAL PYBIND11_PYTHON_EXECUTABLE_LAST)
    77   # Detect changes to the Python version/binary in subsequent CMake runs, and refresh config if needed
    78   unset(PYTHON_IS_DEBUG CACHE)
    79   unset(PYTHON_MODULE_EXTENSION CACHE)
    80   set(PYBIND11_PYTHON_EXECUTABLE_LAST
    81       "${${_Python}_EXECUTABLE}"
    82       CACHE INTERNAL "Python executable during the last CMake run")
    83 endif()
```

2. Il y a un cas similaire dans le numéro #236 de pybind11

3. Solution : Modifier pybind11 : Si PYBIND11_PYTHONLIBS_OVERWRITE = "OFF", les paramètres ci-dessus ne seront pas réinitialisés :

```text
   commit f7f1f2a927dd785d109833e411325de4c248719f (HEAD -> v2.10.2-fix)
   Author: cross-build for rk-linux-sdk <cross-build@rk-linux-sdk.com>
   Date:   Fri Sep 22 08:24:58 2023 +0000

       Do not override the PYTHON_MODULE_EXTENSION if cross building

       As suggested in tools/FindPythonLibsNew.cmake,
PYBIND11_PYTHONLIBS_OVERWRITE is a flag to indicate that we set python variables
manually when cross building.

       In this case, do not override variables if PYBIND11_PYTHON_EXECUTABLE_LAST
changed or is empty.

   diff --git a/tools/pybind11NewTools.cmake b/tools/pybind11NewTools.cmake
   index 7d7424a7..91980dad 100644
   --- a/tools/pybind11NewTools.cmake
   +++ b/tools/pybind11NewTools.cmake
   @@ -73,7 +73,7 @@ if(NOT DEFINED ${_Python}_EXECUTABLE)

    endif()

   -if(NOT ${_Python}_EXECUTABLE STREQUAL PYBIND11_PYTHON_EXECUTABLE_LAST)
   +if(NOT ${_Python}_EXECUTABLE STREQUAL PYBIND11_PYTHON_EXECUTABLE_LAST AND NOT PYBIND11_PYTHONLIBS_OVERWRITE STREQUAL "OFF")
      # Detect changes to the Python version/binary in subsequent CMake runs, and refresh config if needed
      unset(PYTHON_IS_DEBUG CACHE)
      unset(PYTHON_MODULE_EXTENSION CACHE)
```

### 7.4 Le projet google_benchmark manque le fichier d'en-tête des limites {#74-the-google_benchmark-project-is-missing-the-limits-header-file}

Lors de la compilation de renard, l'erreur suivante sera signalée:

```text
In file included from /buildroot/build/ros/google_benchmark_vendor/benchmark-1.5.2-prefix/src/benchmark-1.5.2/src/benchmark_register.cc:15:
/buildroot/build/ros/google_benchmark_vendor/benchmark-1.5.2-prefix/src/benchmark-1.5.2/src/benchmark_register.h: In function ‘typename
std::vector<T>::iterator benchmark::internal::AddPowers(std::vector<T>*, T, T,
int)’:
/buildroot/build/ros/google_benchmark_vendor/benchmark-1.5.2-prefix/src/benchmark-1.5.2/src/benchmark_register.h:22:30: error:
‘numeric_limits’ is not a member of ‘std’
   22 |   static const T kmax = std::numeric_limits<T>::max();
      |                              ^~~~~~~~~~~~~~
```

La raison est le manque de fichiers d'en-tête:

```text
/buildroot/build/ros/google_benchmark_vendor/benchmark-1.5.2-prefix/src/benchmark-1.5.2/src/benchmark_register.h

#include <limits>
```

Cette modification a été corrigée dans la version plus récente de ROS2; le paquet patch est également inclus

### 7.5 _FORTIFY_SOURCE est défini dans la chaîne d'outils SDK Linux {#75-_fortify_source-is-defined-in-the-linux-sdk-tool-chain}

```text
--- stderr: mimick_vendor
Cloning into 'mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039'...
fatal: unable to access 'https://github.com/ros2/Mimick.git/': gnutls_handshake()
failed: Error in the pull function.
Cloning into 'mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039'...
HEAD is now at f171450 Add armv7l as a 32-bit ARM architecture. (#16)
In file included from /opt/aarch64-buildroot-linux-gnu_sdk-buildroot/aarch64-buildroot-linux-gnu/sysroot/usr/include/errno.h:25,
                 from /buildroot/build/ros/mimick_vendor/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039-prefix/src/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039/include/mimick/mock.h:27,
                 from /buildroot/build/ros/mimick_vendor/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039-prefix/src/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039/include/mimick/mimick.h:401,
                 from /buildroot/build/ros/mimick_vendor/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039-prefix/src/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039/sample/strdup/test.c:1:
/opt/aarch64-buildroot-linux-gnu_sdk-buildroot/aarch64-buildroot-linux-gnu/sysroot/usr/include/features.h:412:4: error: #warning _FORTIFY_SOURCE
requires compiling with optimization (-O) [-Werror=cpp]
  412 | #  warning _FORTIFY_SOURCE requires compiling with optimization (-O)
      |    ^~~~~~~
cc1: all warnings being treated as errors
make[5]: *** [sample/strdup/CMakeFiles/strdup_test.dir/build.make:63:
sample/strdup/CMakeFiles/strdup_test.dir/test.c.o] Error 1
make[4]: *** [CMakeFiles/Makefile2:302:
sample/strdup/CMakeFiles/strdup_test.dir/all] Error 2
make[4]: *** Waiting for unfinished jobs....
In file included from /opt/aarch64-buildroot-linux-gnu_sdk-buildroot/aarch64-buildroot-linux-gnu/sysroot/usr/include/errno.h:25,
                 from /buildroot/build/ros/mimick_vendor/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039-prefix/src/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039/include/mimick/mock.h:27,
                 from /buildroot/build/ros/mimick_vendor/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039-prefix/src/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039/include/mimick/mimick.h:401,
                 from /buildroot/build/ros/mimick_vendor/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039-prefix/src/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039/test/test.c:1:
/opt/aarch64-buildroot-linux-gnu_sdk-buildroot/aarch64-buildroot-linux-gnu/sysroot/usr/include/features.h:412:4: error: #warning _FORTIFY_SOURCE
requires compiling with optimization (-O) [-Werror=cpp]
  412 | #  warning _FORTIFY_SOURCE requires compiling with optimization (-O)
      |    ^~~~~~~
cc1: all warnings being treated as errors
```

L'erreur n'est signalée que lorsque la chaîne d'outils -DCMAKE_TOOLCHAIN_FILE="/opt/aarch64-buildroot-linux-gnu_sdk-buildroot/share/buildroot/toolchainfile.cmake" est spécifiée, et que le cmake définit _FORTIFY_SOURCE CMAKE_TOOLCHAIN_FILE peut être laissé non spécifié, ou supprimer _FORTIFY_SOURCE

### 7.6 Impossible de trouver exlibConfig.cmake dans CMake {#76-cannot-find-exlibconfigcmake-in-cmake}

Compiler ament_cmake_vendor_package indique que l'exlib ne peut pas être trouvé, mais en fait la bibliothèque exlib est spécifiée correctement.

```text
root@db4be0cd3eca:/buildroot/build/ros/ament_cmake_vendor_package/test# make
[ 33%] Built target exlib_bad
[ 66%] Built target exlib_good
[ 71%] Performing configure step for 'depender'
loading initial cache file
/buildroot/build/ros/ament_cmake_vendor_package/test/depender-config.cmake
CMake Error at CMakeLists.txt:4 (find_package):
  By not providing "Findexlib.cmake" in CMAKE_MODULE_PATH this project has
  asked CMake to find a package configuration file provided by "exlib", but
  CMake did not find one.

  Could not find a package configuration file provided by "exlib" with any of
  the following names:

    exlibConfig.cmake
    exlib-config.cmake

  Add the installation prefix of "exlib" to CMAKE_PREFIX_PATH or set
  "exlib_DIR" to a directory containing one of the above files.  If "exlib"
  provides a separate development package or SDK, be sure it has been
  installed.

# strace make  可以看到：
[pid 458018] newfstatat(AT_FDCWD, "/opt/aarch64-buildroot-linux-gnu_sdk-buildroot/aarch64-buildroot-linux-gnu/sysroot/buildroot/build/ros/ament_cmake_vendor_package/test/exlib_bad-prefix/install", 0x7ffca495cf50, 0) = -1 ENOENT (No such file or directory)

# ：
# grep CMAKE_PREFIX_PATH depender-config.cmake
set(CMAKE_PREFIX_PATH [=[/buildroot/build/ros/ament_cmake_vendor_package/test/exlib_bad-prefix/install;/buildroot/build/ros/ament_cmake_vendor_package/test/exlib_good-prefix/install;/buildroot/build/ros/ament_cmake_vendor_package/test/depender-prefix/install]=] CACHE INTERNAL "")

它去找了Toolchain⽬录下的sysroot/$CMAKE_PREFIX_PATH，所以找不到。
```

Le réglage CMAKE_PREFIX_PATH est correct et c'est un chemin contenant la bibliothèque exlib Grâce à la make strace, vous pouvez voir que le chemin réellement trouvé par la chaîne d'outils est incorrect, et /opt/aarch64-buildroot-linux-gnu_sdk-buildroot/aarch64-buildroot-linux-gnu/sysroot/ est ajouté. Raison : Le paramètre --cmake-args -DCMAKE_TOOLCHAIN_FILE="/opt/aarch64- buildroot-linux-gnu_sdk-buildroot/share/buildroot/toolchainfile.cmake" est spécifié dans la commande colcon. Ce réglage est différent de la variable environnement d'exportation et de la chaîne d'outils de compilation définie dans mimix, ce qui conduit à ce problème.

### 7,7 pkg-config n'est pas trouvé {#77-pkg-config-is-not-found}

```text
Starting >>> tracetools
--- stderr: tracetools
CMake Error at /usr/share/cmake-3.22/Modules/FindPackageHandleStandardArgs.cmake:230(message):
  Could NOT find PkgConfig (missing: PKG_CONFIG_EXECUTABLE)
      Reason given by package: The command
      "/usr/bin/pkg-config" --version
      failed with output:
      stderr:
        /usr/bin/pkg-config: symbol lookup error: /usr/bin/pkg-config: undefined
symbol: pkgconf_cross_personality_deinit
      result:
  127
Call Stack (most recent call first):
  /usr/share/cmake-3.22/Modules/FindPackageHandleStandardArgs.cmake:594
(_FPHSA_FAILURE_MESSAGE)
  /usr/share/cmake-3.22/Modules/FindPkgConfig.cmake:99
(find_package_handle_standard_args)
  CMakeLists.txt:35 (find_package)
```

Premièrement, pkgconf (et non pkg-config) doit être installé dans le bac à dos, qui sera utilisé par pkg_check_modules() en cmake. Si pkgconf est également compilé dans le SDK Linux, host-pkgconf sera également compilé. Parce qu'il est différent de la version pkgconf de docker, lorsque vous recherchez la bibliothèque dynamique pkgconf.so, l'hôte pkgconf.so compilé par buildroot est trouvé, donc il échoue.

### 7.8 PKG_CONFIG_PATH doit être réglé {#78-pkg_config_path-needs-to-be-set}

Lors de la compilation src/ros2/ros2_tracing/tracetools/ , spécifie dans le CMakeLists.txt:

```text
pkg_check_modules(LTTNG REQUIRED lttng-ust)
```

Erreur de compilation :

```text
Starting >>> tracetools
--- stderr: tracetools
CMake Error at /usr/share/cmake-3.22/Modules/FindPkgConfig.cmake:611 (message):
  A required package was not found
Call Stack (most recent call first):
  /usr/share/cmake-3.22/Modules/FindPkgConfig.cmake:833
(_pkg_check_modules_internal)
  CMakeLists.txt:36 (pkg_check_modules)
```

En utilisant strace -f pour capturer les journaux, il a été constaté que la recherche n'a pas eu lieu dans le sysroot du SDK Linux, ce qui a entraîné une erreur. La variable d'environnement doit être définie : export PKG_CONFIG_PATH=/buildroot/host/aarch64-buildroot-linux-gnu/sysroot/usr/lib/pkgconfig Dans un autre cas, pkg-config a trouvé lttng dans Docker au lieu de la cible, ce qui entraîne l'erreur suivante :

```text
Starting >>> tracetools
--- stderr: tracetools
/usr/lib/gcc-cross/aarch64-linux-gnu/11/../../../../aarch64-linux-gnu/bin/ld:
cannot find -llttng-ust-common: No such file or directory
collect2: error: ld returned 1 exit status
gmake[2]: *** [CMakeFiles/tracetools.dir/build.make:129: libtracetools.so] Error
1
gmake[1]: *** [CMakeFiles/Makefile2:161: CMakeFiles/tracetools.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:146: all] Error 2
---
Failed   <<< tracetools [4.72s, exited with code 2]
```

Comme l'intng détecté dans Docker a une version différente de celle de Buildroot, La déclaration de l'ancien ttng-ust.pc doit être liée à lttng-ust-common. Cependant, la bibliothèque commune lttng-ust est manquante dans Buildroot. De même, la variable d'environnement doit être définie : export PKG_CONFIG_PATH=/buildroot/host/aarch64-buildroot-linux-gnu/sysroot/usr/lib/pkgconfig . Ce paramètre a déjà été spécifié dans le script de compilation. Il n'est pas nécessaire d'installer le paquet lttng dans Docker.

### 7.9 Réglage CMAKE_INCLUDE_PATH est nécessaire {#79-setting-cmake_include_path-is-required}

```text
Starting >>> orocos_kdl_vendor
--- stderr: orocos_kdl_vendor
Cloning into 'orocos_kdl-507de66'...
done.
HEAD is now at 507de66 Fix CMake warning on Windows (#392)
Submodule 'python_orocos_kdl/pybind11' (https://github.com/pybind/pybind11.git)
registered for path 'python_orocos_kdl/pybind11'
Cloning into '/buildroot/build/ros/orocos_kdl_vendor/orocos_kdl-507de66-prefix/src/orocos_kdl-507de66/python_orocos_kdl/pybind11'...
CMake Error: The following variables are used in this project, but they are set
to NOTFOUND.
Please set them or make sure they are set and tested correctly in the CMake
files:
EIGEN3_INCLUDE_DIR (ADVANCED)
```

Parce que les chemins de fichiers inclus générés lors du processus de compilation SDK Linux doivent être spécifiés séparément, sinon cmake ne peut pas les localiser, comme indiqué ci-dessous:

```text
export CMAKE_INCLUDE_PATH='/buildroot/host/aarch64-buildroot-linux-gnu/sysroot/usr/include/'
```

Ce paramètre a été spécifié dans le script de compilation

### 7.10 En-tête/bibliothèque malsaine utilisée en compilation croisée {#710-unsafe-headerlibrary-used-in-cross-compilation}

```text
--- stderr: action_msgs
aarch64-buildroot-linux-gnu-gcc: WARNING: unsafe header/library path used in
cross-compilation: '-isystem' '/usr/local/lib/python3.10/dist-packages/numpy/core/include'
```

Pendant la compilation croisée, Python utilise le /usr/bin/python de l'hôte. Lorsque numpy/numpyconfig.h ne peut pas être trouvé, la méthode suivante pour obtenir le répertoire include ne peut pas obtenir avec précision le chemin du tableau cible :

```text
# Check if numpy is in the include path
find_file(_numpy_h numpy/numpyconfig.h
  PATHS ${PythonExtra_INCLUDE_DIRS}
)

if(APPLE OR WIN32 OR NOT _numpy_h)
  # add include directory for numpy headers
  set(_python_code
    "import numpy"
    "print(numpy.get_include())"
  )
```

Après avoir précisé que le chemin de recherche est défini par PythonExtra_INCLUDE_DIRS , la définition de trouver le paramètre dans pybind11 est de PYTHON_INCLUDE_DIR. Comme il est cross-compiling, cette valeur peut être préréglée dans le fichier cross_compile.mimix. Ce paramètre a déjà été spécifié dans le script de compilation et plusieurs répertoires peuvent être spécifiés

## 8. Domaines à améliorer {#8-areas-for-improvement}

### 8.1 Suppression des fichiers d'installation inutiles {#81-removal-of-unnecessary-installation-files}

Par exemple, cmake, fichiers d'en-tête, bibliothèques statiques, etc., qui peuvent être installés dans le répertoire sysroot.

### 8.2 Les rooffs arm32 bits du SDK Linux ne supportent pas encore la compilation ROS2 {#82-the-arm32-bit-rootfs-in-the-linux-sdk-does-not-yet-support-ros2-compilation}

## 9. Indice de référence {#9-reference-index}

1. https://docs.ros.org/en/foxy/Guides/Cross-compilation.html

2. https://github.com/ros-tooling/cross_compile.git

3. https://docs.ros.org/en/foxy/Releases.html

{% endraw %}
