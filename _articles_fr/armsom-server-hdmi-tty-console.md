---
title: 'Console locale ArmSoM Server : connectez-vous à Linux avec HDMI et un clavier USB'
description: 'Explorez l''accès HDMI TTY avec la démo ArmSoM Server : Ubuntu Server / Debian 12, première connexion, vérifications de réseau et dépannage sur place, avec vidéo originale.'
excerpt: 'Explorez l''accès HDMI TTY avec la démo ArmSoM Server : Ubuntu Server / Debian 12, première connexion, vérifications de réseau et dépannage sur place, avec vidéo originale.'
translation_key: armsom-server-hdmi-tty-console
slug: armsom-server-hdmi-tty-console
lang: fr
date: '2026-11-12'
author: Rédaction ArmSoM
category: projects
products: []
tags:
- ArmSoM
- Linux
- Serveur
- Debian 12
- Serveur Ubuntu
- TTY
- HDMI
image: /assets/armsom-server-hdmi-tty-console/cover.jpg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Vous venez de clignoter une image du serveur, mais le réseau n'est pas configuré et vous ne connaissez pas encore l'adresse IP du forum. Comment vous connectez-vous ? Cette démonstration ArmSoM offre une voie directe : **connectez un écran HDMI et un clavier USB, connectez-vous au TTY local et commencez à utiliser Linux.**

Basé sur l'article et les images fournis par ArmSoM, ce guide introduit l'accès local à la console pour les images Ubuntu Server / Debian 12. Le terminal filmé montre explicitement Debian 12; le matériel d'accompagnement décrit également Ubuntu Server. Vérifiez les notes de téléchargement de produits pertinentes pour les tableaux pris en charge, les versions d'image et les comptes par défaut.

![Couverture originale chinoise pour la démonstration locale ArmSoM Server TTY](/assets/armsom-server-hdmi-tty-console/cover.jpg)

## Que montre la vidéo de démarrage à terminal ? {#what-does-the-boot-to-terminal-video-show}

<video controls playsinline preload="metadata" width="1920" height="1080" poster="/assets/armsom-server-hdmi-tty-console/cover.jpg" style="display:block;width:100%;height:auto;aspect-ratio:16/9;margin:1.5rem auto;background:#101820" aria-label="ArmSoM Server local console: log in to Linux with HDMI and a USB keyboard">
  <source src="/assets/armsom-server-hdmi-tty-console/demo.mp4" type="video/mp4">
  <a href="/assets/armsom-server-hdmi-tty-console/demo.mp4">Télécharger ou jouer la démonstration originale</a>
</video>

*Démonstration originale, environ 20 secondes, en conservant ses étiquettes chinoises à l'écran. Il affiche les informations de démarrage HDMI, le démarrage du service et une invitation Shell après la connexion à Debian 12.*

Le texte sur l'écran vous permet de suivre les progrès du système. Une fois l'invite de connexion affichée, entrez un compte et un mot de passe avec le clavier pour atteindre la Shell locale. La vidéo montre également la marque ArmSoM, la version système et les informations sur l'état.

Pour la première fois, cela signifie que vous pouvez inspecter le système, trouver son adresse réseau et le configurer avant d'établir SSH. La séquence est éditée : sa durée de 20 secondes n'est pas un point de repère. Les valeurs de charge, de température et de temps sur l'écran sont simplement l'état indiqué dans cet enregistrement.

## TTY local, SSH ou un bureau ? {#local-tty-ssh-or-a-desktop}

Ici, TTY signifie une console de texte locale à partir de laquelle vous pouvez exécuter des commandes Linux après votre connexion. `tty1` identifie la console virtuelle utilisée dans la démonstration; d'autres images peuvent utiliser une configuration de console différente.

| Méthode | Exigences | Tâches utiles |
| --- | --- | --- |
| TTY local avec clavier HDMI et USB | Une sortie d'affichage supportant l'image et une connexion locale, ainsi que des interfaces de carte appropriées | Première connexion, vérification du réseau et inspection du journal sur place |
| SSH | Réseau accessible, service SSH disponible et compte valide | Maintenance à distance, déploiement et administration courante |
| Bureau graphique | Un bureau installé et des pilotes d'affichage de travail | Applications et outils graphiques |

Un bureau n'est pas nécessaire pour exécuter des commandes locales. Inversement, un ATS ne fournit pas automatiquement de navigateur ou de fenêtres graphiques. Pour un aperçu de la caméra fenêtrée, sélectionnez une image avec l'environnement graphique requis.

[![Informations sur le terminal local Debian 12 et le système ArmSoM dans l'enregistrement](/assets/armsom-server-hdmi-tty-console/demo-still.webp)](/assets/armsom-server-hdmi-tty-console/demo-still.webp)

*Debian 12 console locale dans l'enregistrement original. Les valeurs du noyau, du compte et du statut appartiennent à cette démonstration, plutôt qu'à chaque tableau ou image.*

## Que faire pour préparer le premier login {#what-to-prepare-for-the-first-login}

- Une image officielle du serveur ArmSoM correspondant au tableau et prenant en charge une console locale HDMI.
- Supports de démarrage préparés selon les instructions de ce produit.
- Un écran HDMI et un câble adapté, connecté à un port d'affichage-sortie.
- Un clavier connecté à un port USB Host et l'alimentation électrique correcte.

Vérifiez l'entrée de l'écran et le câble avant de démarrer. Utilisez le compte documenté pour votre image. Les caractères de mot de passe restent normalement invisibles dans un terminal Linux. Après la première connexion, changez les identifiants par défaut comme requis pour votre déploiement.

Continuer avec les [Ressources d'image ArmSoM](https://docs.armsom.org/getting-start/cloud-disk) et [guide de démarrage et de connexion](https://docs.armsom.org/getting-start/startup). Un nom de fichier contenant Ubuntu ou Debian n'établit pas la compatibilité avec chaque produit.

## Commencez par quelques vérifications en lecture seule {#start-with-a-few-read-only-checks}

Voici des exemples généraux d'inspection Linux, pas de sortie de référence capturée. Faites-les monter individuellement sur le tableau. La disponibilité dépend des outils installés; `systemctl` s'applique aux systèmes utilisant un système.

```bash
cat /etc/os-release
uname -r
tty
ip -br address
df -h
free -h
systemctl --failed --no-pager
```

| Vérifier | Ce que ça te dit |
| --- | --- |
| Distribution et amande | Les versions réelles du logiciel à correspondre à la documentation |
| Terminal actuel | Indique si cette session est sur un ATS local |
| Adresses réseau | Indique si une adresse est disponible pour un accès à distance ultérieur |
| Stockage et mémoire | Capacité de base et état des ressources |
| Services échoués | Problèmes de démarrage pouvant nécessiter une inspection du registre |

Une fois que vous connaissez l'adresse réseau réelle, configurer l'accès à distance en utilisant les instructions officielles. Vous pouvez initialiser l'appareil localement, puis passer à la maintenance à distance, sans faire dépendre la première connexion d'une configuration réseau déjà en cours d'exécution.

## Trois situations où cela aide {#three-situations-where-this-helps}

**Démarrage initial sur le workbench.** Observer le démarrage, vérifier les versions logicielles, le stockage et le réseautage, puis déployer l'application. Pour l'enseignement, mettez le terminal sur un grand écran et expliquez les commandes au fur et à mesure qu'elles s'exécutent.

**Configuration initiale sur un site de projet.** Un appareil qui n'a pas encore rejoint le réseau cible peut encore être inspecté localement. Lors d'un changement de réseau, la console locale vous aide également à continuer la configuration si la connectivité à distance est perdue.

**Dépannage de service sur place.** Si le système démarre toujours et que sa console locale fonctionne, connectez-vous pour inspecter les services et les journaux. Les défaillances avant l'initialisation de l'affichage ou avant que le système atteigne un état de connexion utilisable peuvent encore nécessiter un débogage sériel. HDMI TTY ne remplace pas tous les outils de diagnostic de bas niveau.

## Si aucune invite de connexion n'apparaît {#if-no-login-prompt-appears}

Vérifiez d'abord l'alimentation, l'entrée de moniteur et la direction du port HDMI, puis vérifiez le panneau, l'image et les supports de démarrage. Si le texte système apparaît mais qu'il n'y a pas d'invite de connexion utilisable, vérifiez la configuration de la console de cette image. Si l'entrée du clavier échoue, confirmez que le clavier est connecté à un port USB Host.

Les images de serveur et de bureau peuvent se comporter différemment, donc cela ne suffit pas à établir une faute matérielle. Lors de la prise en contact avec le support, inclure le modèle de carte, le nom du fichier image, afficher la connexion et les erreurs visibles.

## Faire de l'accès local une partie de votre workflow de développement {#make-local-access-part-of-your-development-workflow}

Un ATS local rend la première connexion et le travail sur place plus direct. Lors de la sélection du matériel, considérez l'affichage, USB, le réseau et les interfaces d'application ensemble, puis choisissez une image correspondante.

- [Explorer les plates-formes de développement ArmSoM](https://www.armsom.org/)
- [Explorer AIM7 et AIM-IO](https://www.armsom.org/aim7) – vérifier l'image du serveur et le support du support du support avant l'achat ou le déploiement
- [Ressources d'images et téléchargements](https://docs.armsom.org/getting-start/cloud-disk)
- [Démarrage, connexion et accès à distance](https://docs.armsom.org/getting-start/startup)
- [De l'accès terminal au développement de la vision : le boîtier à quatre caméras AIM7](/fr/articles/armsom-aim7-four-camera-preview/)

Pour la sélection d'images ou de plateformes, contactez [sales@ArmSoM.org](mailto:sales@armsom.org) avec le modèle de tableau, les exigences d'interface graphique et le flux de travail prévu sur place.
