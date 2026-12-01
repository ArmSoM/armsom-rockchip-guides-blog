---
title: Déploiement de Docker Linux Rockchip et constructions SDK
description: Déploiement de Docker Linux Rockchip et constructions SDK — V1.0.4
excerpt: Déploiement de Docker Linux Rockchip et constructions SDK
translation_key: 188-rockchip-linux-docker-deploy
slug: 188-rockchip-linux-docker-deploy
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

# Déploiement de Docker Linux Rockchip et constructions SDK

Référence de la plateforme ArmSoM basée sur les sources de Rockchip fournies en chinois et anglais. Correspondez individuellement au tableau, SoC, SDK/BSP, noyau et périphériques ; cela ne réclame pas de support pour chaque tableau ArmSoM. Les exemples de sources et les mesures ne sont pas des tests ArmSoM. Aucune commande ni aucun test matériel n'ont été exécutés.

La table d'applicabilité source indique ALL/ALL, mais Docker nécessite toujours les fonctionnalités du noyau décrit et la configuration de distribution.

Source et notes de risque: les deux V1.0.4, les sept chapitres retenus, pas de chiffres techniques autonomes. Suppression, mode privilégié, montages d'hôte et pousses d'image ne sont que des exemples sources, non exécutés. `safe.directory "*"` désactive cette vérification de la confiance de propriété pour tous les dépôts; il ne transfère pas la propriété de fichiers. Source §7.2 l'explique incorrectement; cela est retenu et signalé. Vérifier les chemins de confiance au lieu d'utiliser aveuglément la carte. `docker login -p` expose un mot de passe dans les arguments de commande ; les miroirs historiques ne sont pas vérifiés. La revendication source selon laquelle les changements sont perdus à la sortie doit distinguer le calque de conteneur enregistrable d'une image; la sortie ne supprime pas elle-même le calque.

## 1. Aperçu général {#1-overview}

Docker est un moteur à réservoir d'application open source. Les développeurs peuvent emballer des applications et des dépendances dans un conteneur léger et portable, puis les publier sur n'importe quel appareil Linux populaire, qui peut utiliser les ressources du système plus efficacement et assurer un environnement d'exploitation cohérent, pour réaliser la libération et le déploiement continus, et faciliter le portage, la maintenance et l'expansion à l'avenir. Les systèmes validés sont les suivants:

| Version de publication | Version Docker | Charger l'image | Construction de micrologiciels |
| --- | --- | --- | --- |
| ubuntu 22.04 | 24.0.5 | passe | passe |
| ubuntu 21.10 | 20.10.12 | passe | passe |
| ubuntu 21.04 | 20.10.7 | passe | passe |
| ubuntu 18.04 | 20.10.7 | passe | passe |
| Fedora35 | 20.10.12 | passe | NR(non exécuté) |

## 2. Installation {#2-installation}

### 2.1 Distributions basées sur Debian, telles que Debian, Ubuntu {#21-debian-based-distributions-such-as-debian-ubuntu}

```text
sudo apt-get install docker.io
```

### 2.2 Distributions basées sur Redhat, telles que Redhat, Fedora, CentOS {#22-redhat-based-distributions-such-as-redhat-fedora-centos}



```text
sudo yum install docker
sudo dnf install docker
```

## 3. Utilisation {#3-usage}

### 3.1 Créer une image avec un fichier Docker {#31-create-an-image-with-a-dockerfile}

```text
# $name:$tag Image name: tag name
# Dockfile is built based on the context, the built directory must contain Dockerfile
# $dockerfile specifies the Dockerfile name, it is PATH/Dockerfile by default
# $dockerfile_dir Dockerfile is located at PATH
sudo docker build -f $dockerfile -t $name:$tag $dockerfile_dir
```

### 3.2 Supprimer une image ou un conteneur {#32-delete-an-image-or-container}

```text
# $imageID
sudo docker rmi $imageID

# $containerID
sudo docker rm $containerID
```

### 3.3 Renommer Image ou conteneur {#33-rename-image-or-container}

```text
# $imageID: Image ID
# $name:$tag: image name:tag name
sudo docker tag $imageID $name:$tag

# $containerID container ID
# $name container name
sudo docker rename $containerID $name
```

### 3.4 Pour vérifier l'image ou le conteneur {#34-to-check-the-image-or-container}

```text
sudo docker image ls

sudo docker container ls
```

### 3.5 Exécuter l'environnement Docker {#35-run-docker-environment}

```text
# Run Docker environment
# --privileged: privileged mode
# -it: means enabling interactive mode, /bin/bash: means interactive mode
# -v $host_dir:$docker_dir: maps the host directory into Docker
# -p $host_port:$docker_port: maps the host port into Docker
# -u $docker_user: specifies to use the user in Docker to log in
# -w $cwd_dir: switches to the path inside the container
# -d --detach: set background running mode

# Run the specified image
sudo docker run --privileged -it -u $docker_user -v $host_dir:$docker_dir $imageID /bin/bash

# Run the specified container
sudo docker exec -it -w $cwd_dir $containerID /bin/bash
```

### 3.6 Gestion de l'image {#36-image-management}

```text
# Login to dockerhub account
sudo docker login -u $username -p $password

# Pull the dockerhub image
sudo docker image pull $imageID

# Push image to dockerhub
sudo docker image push $username/$imagename

# Export local image (tar archive file)
sudo docker image save $name:$tag -o ${dockerimage.tar}

# Import local image (tar archive file)
sudo docker image load -i ${dockerimage.tar}

# Change the local immage and commit
# -m commit information
# -a the author of the commit
# $containerID: the container ID which is changed
# $new_name:$new_tag: commited image name tag
sudo docker commit -m $commit_message -a $author $containerID $new_name:$new_tag
```

## 4. Comment construire SDK avec Docker {#4-how-to-build-sdk-with-docker}

### 4.1 Construire une image Docker {#41-build-docker-image}

#### 4.1.1 Construire en utilisant Dockerfile {#411-build-by-using-dockerfile}

```text
# Refer to the Dockerfile provided by this document
# Suppose Dockerfile is in /home/docker/Dockerfile
cd /home/docker
sudo docker build -t docker_rk:latest .
```

#### 4.1.2 Utiliser l'image fournie {#412-use-the-provided-image}

L'image Docker est disponible chez Docker.

### 4.2 Construire SDK en utilisant Docker {#42-build-sdk-by-using-docker}

```text
# Suppose the SDK is located at /home/user/sdk
# Maps the SDK to the Docker image and enter the image
sudo docker run --privileged -it -u rk -v /home/user/sdk:/home/rk/sdk docker_rk:latest /bin/bash

# Switch to the path in Docker, the compilation method can be check through build.sh -h
cd /home/rk/sdk
./build.sh -h
```

### 4.3 Mettre à jour l'image Docker {#43-update-docker-image}

```text
# After exiting the Docker image, all modifications except the mapping directory will not be saved. If you want to save the corresponding modifications, the Docker image needs to be updated
# Supports the container instantiated by this image is rk@ecbbcdc7e5ca:/$
# Follow the command below to update the Docker image
sudo docker commit -m "update" ecbbcdc7e5ca docker_rk:latest
```

## 5. Comment exécuter Docker dans la plateforme Rockchip {#5-how-to-run-docker-in-rockchip-platform}

### 5.1 Configment du noyau {#51-kernel-config}

Pour exécuter Docker, vous avez besoin du noyau pour activer le support de cgroups, namespace, netfilter, superlayfs et d'autres fonctions, assurez-vous que la configuration que vous utilisez a satisfait aux exigences de docker en cours d'exécution. L'hôte peut être vérifié par le script /usr/share/docker.io/contrib/check-config.sh , ou obtenu par check-config.sh si elle n'est pas déjà disponible sur le système. En même temps, nous fournissons une configuration générale de docker, qui peut être configurée avec la commande suivante:

```text
make ARCH=arm64 rockchip_linux_defconfig rockchip_linux_docker.config
```

### 5.2 Configuration de buildroot {#52-buildroot-config}

Buildroot n'autorise pas par défaut les configurations liées à docker, si vous avez besoin de fonctions liées à docker, vous pouvez activer les configurations suivantes :

```text
BR2_PACKAGE_CGROUPFS_MOUNT=y
BR2_PACKAGE_DOCKER_ENGINE=y
BR2_PACKAGE_DOCKER_ENGINE_EXPERIMENTAL=y
BR2_PACKAGE_DOCKER_ENGINE_STATIC_CLIENT=y
BR2_PACKAGE_DOCKER_ENGINE_DRIVER_BTRFS=y
BR2_PACKAGE_DOCKER_ENGINE_DRIVER_DEVICEMAPPER=y
BR2_PACKAGE_DOCKER_ENGINE_DRIVER_VFS=y
```

### 5.3 Configuration Debian {#53-debian-config}

Docker peut être installé directement sur Debian. Il convient de noter que Debian utilise iptables-nft par défaut, et que docker utilise iptables-legacy par défaut, de sorte que vous devez configurer iptables pour utiliser la version du passé, qui peut être commutée par la commande suivante:

```text
# Using iptables-legacy
update-alternatives --set iptables /usr/sbin/iptables-legacy
update-alternatives --set ip6tables /usr/sbin/ip6tables-legacy

# Using iptables-nft
update-alternatives --set iptables /usr/sbin/iptables-nft
update-alternatives --set ip6tables /usr/sbin/ip6tables-nft
```

## 6. Référence Dockerfile {#6-dockerfile-reference}

```text
FROM ubuntu:22.04
RUN \
# use mirror sources
echo "deb http://mirrors.ustc.edu.cn/ubuntu/ jammy main restricted universe multiverse\n\
deb http://mirrors.ustc.edu.cn/ubuntu/ jammy-security main restricted universe multiverse\n\
deb http://mirrors.ustc.edu.cn/ubuntu/ jammy-updates main restricted universe multiverse\n\
deb http://mirrors.ustc.edu.cn/ubuntu/ jammy-backports main restricted universe multiverse" \
> /etc/apt/sources.list \
# install packages
&& DEBIAN_FRONTEND=noninteractive apt-get update -y \
&& DEBIAN_FRONTEND=noninteractive apt-get upgrade -y \
&& DEBIAN_FRONTEND=noninteractive apt-get install -y \
bc binfmt-support bison bsdmainutils build-essential chrpath cmake cpio curl device-tree-compiler diffstat \
expat expect fdisk file flex gawk git iputils-ping libegl1-mesa libelf-dev libgmp-dev libgucharmap-2-90-dev \
liblz4-tool libmpc-dev libncurses-dev libsdl1.2-dev libssl-dev locales live-build mesa-common-dev net-tools \
patchelf python2 python2-dev python3 python-is-python3 python3-git python3-jinja2 python3-pexpect python3-pip \
python3-pyelftools python3-subunit qemu-user-static repo rsync ssh strace swig vim socat sudo texinfo time tree \
unzip wget \
# add user in docker
&& useradd -c 'rk user' -m -d /home/rk -s /bin/bash rk && usermod -a -G sudo rk \
&& sed -i -e '/\%sudo\tALL=(ALL:ALL) ALL/ c \%sudo ALL=(ALL) NOPASSWD: ALL' /etc/sudoers \
&& echo "docker image build complete"
# delete useless package and cache if need
#&& apt-get autoclean && apt-get autoremove && rm -rf /var/lib/apt/lists/*
```

## 7. FAQ {#7-faq}

### 7.1 Erreur lors de la configuration de l'image: Obtenez Https:......Lire: Réinitialisation de connexion par les pairs {#71-error-pulling-image-configuration-get-httpsread-connection-reset-by-peer}



Le réseau actuel ne peut pas accéder au dépôt officiel d'images du site Web Docker. Vous pouvez résoudre ce problème en configurant le dépôt d'images Docker. Veuillez consulter les modifications suivantes :

```text
# Add the following content to /etc/docker/daemon.json
{
   "registry-mirrors": ["https://docker.mirrors.ustc.edu.cn/"]
}
```

### 7.2 Erreur.GitError: ...... rev-parse: fatal: détecté propriété douteuse dans le dépôt à {#72-errorgiterror--rev-parse-fatal-detected-dubious-ownership-in-repository-at}



Habituellement, la propriété du dépôt appartient à l'utilisateur hôte qui télécharge actuellement le dépôt, lors de la compilation dans Docker, parce que l'utilisateur dans l'environnement Docker n'a pas la propriété du dépôt, il déclenchera une erreur de compilation, vous pouvez modifier le droit de transfert de tous les dépôts par la commande suivante. Lorsqu'un utilisateur de Docker est propriétaire du dépôt, l'utilisateur hôte perd également la permission du dépôt en raison du transfert de la permission.

```text
git config --global --add safe.directory "*"
```

## Liens de référence des sources {#source-reference-links}

[ArmSoM Docs](https://docs.armsom.org/)

[https://git-scm.com/docs/git-config#Documentation/git-config.txt-safedirectory](https://git-scm.com/docs/git-config#Documentation/git-config.txt-safedirectory)

[https://console.zbox.filez.com/l/boc1y7](https://console.zbox.filez.com/l/boc1y7)

[https://github.com/moby/moby/blob/master/contrib/check-config.sh](https://github.com/moby/moby/blob/master/contrib/check-config.sh)

{% endraw %}
