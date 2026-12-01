---
title: Compilation croisée de Docker Debian
description: Compilation croisée de Docker Debian — V1.2.1
excerpt: Compilation croisée de Docker Debian
translation_key: 187-rockchip-debian-docker
slug: 187-rockchip-debian-docker
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Compilation croisée de Docker Debian

Référence de la plateforme ArmSoM basée sur les sources de Rockchip fournies en chinois et anglais. Correspondez individuellement au tableau, SoC, SDK/BSP, noyau et périphériques ; cela ne réclame pas de support pour chaque tableau ArmSoM. Les exemples de sources et les mesures ne sont pas des tests ArmSoM. Aucune commande ni aucun test matériel n'ont été exécutés.

Construisez des paquets Debian multi-architecture deb sur un PC Ubuntu; la table de paquets conserve les versions sources historiques.

Notes de source: les deux originaux sont V1.2.1; tous les chapitres techniques sont conservés, sans chiffres techniques autonomes. Les détenteurs chinois sont `<package_dir>`/`<pkg_dev>`; l'anglais utilise `<package dir>`/`<package-name>`, conservé séparément, avec RU/DE suivant l'anglais. Un détenteur de place contenant de l'espace n'est pas un chemin exécutable. L'exemple chinois utilise `rockchip 。` et un côlon rapide de la largeur totale; ces anomalies de source restent, non revendiquées exécutables. Seuls les enveloppes de mise en page comme `dpkg-buildpackage` sont rejoints. Les anciennes versions Ubuntu, les noms de paquets et -lasters se réfèrent à la période source. La portabilité des conteneurs dépend toujours de l'architecture, du noyau et des appareils.

| Forfait | Version | OS |
| --- | --- | --- |
| gnmark2 | 2021.02 | Debian |
| gst-plugins-base | 1.14.4/1.18.5 | Debian |
| gstreamer-rochette | 1.14.4 | Debian |
| libdrm | 2.4.97/2.4.104 | Debian |
| libdrm-curseur | 1.4.0 | Debian |
| libmali | 1.9.0 | Debian |
| Mpp | 1.5.0 | Debian |
| Libv4l-rkmpp | 1.5.0 | Debian |
| ouvert | 3.6.1 | Debian |
| Pcmanfm | 1.2.5 | Debian |
| Les | 2.1.0/2.2.0 | Debian |
| La Commission a décidé de ne pas modifier la décision d'ouvrir la procédure. | 2.2.0 | Debian |
| Les | 5.0 | Debian |
| xserveur | 1.20.4/1.20.11 | Debian |
| wifibt | 1.0.0 | Debian |
| rktoolkit | 1.0.0 | Debian |

## 1. Le Docker de la puce à roche {#1-rockchip-docker}

Docker est un outil conçu pour faciliter la création, le déploiement et l'exécution d'applications en utilisant des conteneurs. Les conteneurs permettent à un développeur de mettre en place une application avec toutes les pièces dont il a besoin, comme les bibliothèques et autres dépendances, et de l'envoyer en un seul paquet. Ce faisant, grâce au conteneur, le développeur peut être assuré que l'application fonctionnera sur n'importe quelle autre machine Linux, indépendamment des réglages personnalisés que cette machine pourrait avoir qui pourraient différer de la machine utilisée pour écrire et tester le code. D'une certaine manière, Docker est un peu comme une machine virtuelle. Mais contrairement à une machine virtuelle, plutôt que de créer un système d'exploitation virtuel entier, Docker permet aux applications d'utiliser le même noyau Linux que le système sur lequel elles sont en cours d'exécution et exige seulement que les applications soient envoyées avec des choses qui ne sont pas déjà en cours d'exécution sur l'ordinateur hôte. Cela donne un bond en avant de la performance et réduit la taille de l'application. Et surtout, Docker est open source. Cela signifie que tout le monde peut contribuer à Docker et l'étendre pour répondre à leurs propres besoins s'ils ont besoin de fonctionnalités supplémentaires qui ne sont pas disponibles hors de la boîte. Veuillez consulter le site Web suivant pour Rockchip Docker: docker-rockchip.

## 2. Exigences en matière de système d'exploitation {#2-os-requirements}

Pour installer Docker, vous avez besoin d'une des versions Ubuntu 64 bits suivantes : Jammy 22.04 (LTS) Focal 20.04 (LTS) Bionic 18.04 (LTS) Xenial 16.04 (LTS) Trusty 14.04 (LTS) Note : le fichier docker est utilisé par défaut pour arm64 Socs. Ce qui suit est utilisé pour les socs arm32: cp dockerfile-32 dockerfile

### 2.1 Installer Docker {#21-install-docker}

Utilisez cette commande pour installer la dernière version de Docker(remplacez Docker avec docker.io dans ubuntu 14.04):

```text
sudo apt-get install docker qemu-user-static binfmt-support
```

Démarrer et exécuter Docker diamon:

```text
sudo service docker start
```

Construisez l'image Docker par dockerfile :

```text
sudo docker build -t rockchip .
```

Maintenant, vous obtenez une image Docker nommée "rockchip" qui inclut un environnement de compilation multi-archs Debian.

### 2.2 Construire l'application {#22-build-application}

Saisissez le shell de docker & #160;:

```text
sudo docker run -it -v <package dir>:/home/rk/packages rockchip /bin/bash
```

Début de la construction: Pour les socs 32 bits du bras:

```text
cd /home/rk/packages/<package-name>
DEB_BUILD_OPTIONS=nocheck dpkg-buildpackage -rfakeroot -b -d -uc -us -aarmhf
ls ../ | grep *.deb
```

Pour les socs 64 bits du bras:

```text
cd /home/rk/packages/<package-name>
DEB_BUILD_OPTIONS=nocheck dpkg-buildpackage -rfakeroot -b -d -uc -us -aarm64
ls ../ | grep *.deb
```

### 2.3 Modifier l'image {#23-modify-image}

Si vous souhaitez modifier votre image Docker, veuillez ouvrir un shell par la commande ci-dessous :

```text
sudo docker run -it rockchip /bin/bash
```

Après la sortie du conteneur, vous devez utiliser la commande ci-dessous pour enregistrer vos modifications.

```text
sudo docker commit  <container_id> rockchip
```

## 3. Autres {#3-others}

Pour plus d'informations sur les dockers, veuillez consulter le lien ci-dessous: https://docs.docker.com

## 4. Exemples {#4-examples}

Comment générer le libmali-bifrost-g52-g2p0-x11_1.9-1_arm64.deb sur libmali

```text
~/work/docker/docker-rockchip$sudo service docker start
~/work/docker/docker-rockchip$sudo docker build -t rockchip .
~/work/docker/docker-rockchip$sudo docker run -it -v /home/wxt/work:/home/rk/packages rockchip /bin/bash
rk@2888134f9c12:/$ cd /home/rk/packages/docker/libmali
rk@2888134f9c12:~/packages/docker/libmali$ DEB_BUILD_OPTIONS=nocheck dpkg-buildpackage -rfakeroot -b -d -uc -us -aarm64
```

Les étapes ci-dessus obtiendront les debs pour ~/packages/docker/ Rockchip avaient téléchargé un code source pour construire et générer les paquets de deb glmark2 libmali mpp rga rkwifbt gstreamer-rockchip

## Liens de référence des sources {#source-reference-links}

[ArmSoM Docs](https://docs.armsom.org/)

[https://github.com/docker/docker](https://github.com/docker/docker)

[https://opensource.com/resources/what-open-source](https://opensource.com/resources/what-open-source)

[https://github.com/Fruit-Pi/docker-rockchip](https://github.com/Fruit-Pi/docker-rockchip)

[https://docs.docker.com/](https://docs.docker.com/)

[https://salsa.debian.org/games-team/glmark2](https://salsa.debian.org/games-team/glmark2)

[https://github.com/Fruit-Pi/libmali](https://github.com/Fruit-Pi/libmali)

[https://github.com/Fruit-Pi/mpp](https://github.com/Fruit-Pi/mpp)

[https://github.com/Fruit-Pi/linux-rga](https://github.com/Fruit-Pi/linux-rga)

[https://github.com/Fruit-Pi/rkwifibt](https://github.com/Fruit-Pi/rkwifibt)

[https://github.com/Fruit-Pi/gstreamer-rockchip](https://github.com/Fruit-Pi/gstreamer-rockchip)

{% endraw %}
