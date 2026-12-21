---
title: 'Orange Pi affiche llvmpipe : déterminer où s’exécute réellement OpenGL'
description: « Bureau actif » et « application utilisant le GPU » sont deux choses différentes.
excerpt: « Bureau actif » et « application utilisant le GPU » sont deux choses différentes. Le llvmpipe de Mesa est un rastériseur logiciel. Si l'application cible nécessite à l'origine un GPU, vous devez d'abord confirmer à quelle session et à quelle API graphique appartient le moteur de rendu de lecture. La fenêtre de transfert SSH et le bureau local peuvent emprunter des chemins différents.
translation_key: orange-pi-desktop-llvmpipe-diagnosis
slug: orange-pi-desktop-llvmpipe-diagnosis
lang: fr
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Le llvmpipe de Mesa est un rastériseur logiciel. Si l'application cible nécessite à l'origine un GPU, vous devez d'abord confirmer à quelle session et à quelle API graphique appartient le moteur de rendu de lecture. La fenêtre de transfert SSH et le bureau local peuvent emprunter des chemins différents.

## Collectés dans l'environnement réel de l'application

Documentez si l'application utilise OpenGL, OpenGL ES ou Vulkan et si elle s'exécute sur X11, Wayland ou en affichage direct. Vérifiez le fournisseur et le moteur de rendu signalés par l'outil correspondant dans la même session. L'exécution de glxinfo uniquement à partir d'un terminal distant peut détecter un contexte différent de celui de l'application en direct.

## Vérifier le noyau et l'espace utilisateur

Vérifiez si le pilote GPU est chargé avec succès, si l'utilisateur de l'application peut utiliser le nœud de rendu correspondant et vérifiez la bibliothèque graphique prenant en charge l'image. Le conteneur doit également vérifier si le nœud et la bibliothèque sont transmis. Vérifiez d'abord avec un petit exemple graphique de la version finale, puis revenez au rendu métier complet.

## Acceptation avec de vraies images

Sélectionnez l'image ou l'animation la plus lente de l'application et enregistrez la durée de l'image et l'utilisation du processeur. Après avoir changé le chemin de rendu, vous devez toujours comparer la couleur et l'exactitude. Pour Orange Pi et Sige5, le type de carte et l'image sont enregistrés séparément, et les résultats des deux ensembles de piles graphiques ne peuvent pas être rassemblés.

## Afficher le moteur de rendu dans une session de bureau réelle

~~~sh
glxinfo -B
~~~

Cette commande est destinée au contexte GLX ; L'EGL ou Vulkan natif de Wayland doit être basé sur le diagnostic de l'API correspondante.

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Document du pilote Mesa llvmpipe](https://docs.mesa3d.org/drivers/llvmpipe.html)
- [Entrepôt de construction du système officiel Orange Pi](https://github.com/orangepi-xunlong/orangepi-build)

## Questions connexes

- [Écran noir au démarrage d’un kiosque Chromium porté du Raspberry Pi au Sige5](/fr/articles/pi-kiosk-wayland-startup/)
- [Une vidéo 4K est fluide sur Orange Pi, l’autre saccade : comparer les flux](/fr/articles/orange-pi-4k-codec-profile-limit/)
