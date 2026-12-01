---
title: Déploiement du serveur miroir Rockchip Repo
description: Déploiement du serveur miroir Rockchip Repo — V1.0.0
excerpt: Déploiement du serveur miroir Rockchip Repo
translation_key: 209-rockchip-repo-mirror-server
slug: 209-rockchip-repo-mirror-server
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Gitolite
- SDK
- Repo
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Déploiement du serveur miroir Rockchip Repo

ArmSoM référence de développement-de flux de travail de RK-YH-YF-A00 V1.0.0 (chinois/anglais, 6/7 pages), couvrant la configuration Gitolite et les miroirs SDK. La table d'applicabilité source indique le chipset ALL et le noyau ALL; il s'agit de gestion côté hôte, pas d'une revendication matérielle pour chaque tableau. L'accès SDK existant, les droits Git/Repo/SSH et l'administration de serveur sont des conditions préalables. Cet article ne donne pas accès au serveur Rockchip. Aucun compte, permission, synchronisation de code ou commandes n'ont été exécutés.

Les sources correspondent; les cinq chapitres et la FAQ sont conservés. Il n'y a pas de chiffres techniques. RW+, RW et R = @all sont des exemples de permission source; examinez la portée d'accès réelle avant l'utilisation de production. credential.helper store enregistre les identifiants dans le texte clair sur disque. La suggestion de source est conservée pour la traçabilité, non recommandée aveuglément sur les hôtes partagés ou méfiants.

## 1. Configuration d'un serveur Gitolite {#1-setup-a-gitolite-server}

Créer un compte Gitolite

```text
sudo adduser git
sudo usermod -G sudo -a git
```

Télécharger et installer Gitolite

```text
su git
git clone https://github.com/sitaramc/gitolite
mkdir $HOME/bin
./gitolite/install -to $HOME/bin
```

Ajouter la permission de l'administrateur Il doit y avoir deux clés dans le répertoire ~/.ssh de l'utilisateur git : touche RK : Utilisé pour synchroniser le code depuis le serveur RK. Clé Gitolite : Utilisée pour la gestion des droits de code Gitolite. Le nom de la clé publique est recommandé pour être sous la forme de $username.pub afin de faciliter la gestion des permissions.

```text
./bin/gitolite setup -pk ~/.ssh/$username.pub
```

## 2. Synchroniser le dépôt serveur RK {#2-synchronize-rk-server-repository}

### 2.1 Synchronisation du code serveur RK Gitolite {#21-rk-gitolite-server-code-synchronization}

Ce qui suit utilise rk3326_linux5.10_release.xml comme exemple pour illustrer comment synchroniser le code.

```text
# Code sync should work under repositories
cd repositories

# Sync rk3326_linux5.10_release.xml SDK
repo init --mirror --repo-url ssh://git@www.rockchip.com.cn/repo/rk/tools/repo \
-u ssh://git@www.rockchip.com.cn/linux/rockchip/platform/manifests \
-b linux -m rk3326_linux5.10_release.xml
# Sync the code
.repo/repo/repo sync -c

# Generate a list of SDK projects
.repo/repo/repo list -n > project.list
```

### 2.2 Synchronisation du code serveur RK Gerrit {#22-rk-gerrit-server-code-synchronization}

Ce qui suit utilise rk3562_linux_release.xml comme exemple pour illustrer comment synchroniser le code.

```text
# Code sync should work under repositories
cd repositories

# Sync rk3562_linux_release.xml SDK
repo init --mirror --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo \
-u https://gerrit.rock-chips.com:8443/linux/rockchip/platform/manifests \
-b rk3562 -m rk3562_linux_release.xml
# Sync the code
.repo/repo/repo sync -c

# Generate a list of SDK projects
.repo/repo/repo list -n > project.list
```

## 3. Gestion des autorisations Gitolite {#3-gitolite-permission-management}

Le serveur Gitolite gère le dépôt par gitolite-admin et l'utilisateur administrateur peut télécharger le dépôt par ssh://git@$HostIP/gitolite-admin , où $HostIP est l'IP du serveur Gitolite. La structure du dépôt est la suivante :

```text
.
├── conf
│   └── gitolite.conf     # A profile that records the repository and user permissions
└── keydir                # The public key that needs to open the authority needs to be added to this path
    ├──  git.pub          # public key of git
    └──  test.pub         # public key of test
```

Ajouter la liste des dépôts RK à Gitolite, avec les groupes groupe1, groupe2, et l'utilisateur git et test.

```text
# Preprocess the contents of project.list and add to gitolite.conf
sed -i 's/^/@linux\ =\ &/' project.list
echo "" >> ./conf/gitolite.conf
cat project.list >> ./conf/gitolite.conf
echo "" >> ./conf/gitolite.conf

# Adds the following at the end of gitolite.conf
@group1 = git
@group2 = test

repo @linux
        RW+ = @group1
        RW  = @group2
        R   = @all
```

## 4. Télécharger le code depuis le serveur Mirror {#4-download-code-from-mirror-server}

Après avoir complété les étapes ci-dessus, vous pouvez télécharger le SDK via le serveur Gitolite. Il convient de noter que l'adresse du dépôt téléchargée doit être modifiée selon le serveur Gitolite, généralement, le répertoire des dépôts est le répertoire racine de tous les dépôts, comme rk3326_linux5.10_release.xml SDK, qui peut être téléchargé à l'adresse suivante:

```text
repo init --repo-url ssh://git@$HostIP/repo \
-u ssh://git@$HostIP/rockchip/platform/manifests \
-b linux -m rk3326_linux5.10_release.xml
```

## 5. FAQ {#5-faq}

### 5.1 repo sync demande à plusieurs reprises un mot de passe {#51-repo-sync-repeatedly-asks-for-a-password}

Cela n'arrive que lorsque vous synchronisez le code du serveur Gerrit, et vous pouvez configurer git config --global credential.helper store pour activer l'entrée automatique du mot de passe.

[Source de gitolite](https://github.com/sitaramc/gitolite)

[ArmSoM Docs](https://docs.armsom.org/)

{% endraw %}
