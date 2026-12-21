---
title: Écran noir au démarrage d’un kiosque Chromium porté du Raspberry Pi au Sige5
description: Le navigateur peut être démarré en double-cliquant sur le bureau, mais l'écran est noir lorsque la tâche de démarrage est ajoutée.
excerpt: Le navigateur peut être démarré en double-cliquant sur le bureau, mais l'écran est noir lorsque la tâche de démarrage est ajoutée. La raison courante est qu'aucune session graphique n'est disponible au démarrage du programme. Lors de la transplantation de l'écran d'informations du Raspberry Pi, identifiez d'abord si l'image cible utilise Wayland ou X11, puis déterminez qui est responsable de la connexion, de l'ouverture du navigateur et de la restauration de la page.
translation_key: pi-kiosk-wayland-startup
slug: pi-kiosk-wayland-startup
lang: fr
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

La raison courante est qu'aucune session graphique n'est disponible au démarrage du programme. Lors de la transplantation de l'écran d'informations du Raspberry Pi, identifiez d'abord si l'image cible utilise Wayland ou X11, puis déterminez qui est responsable de la connexion, de l'ouverture du navigateur et de la restauration de la page.

## Afficher d'abord une page locale

Préparez une page HTML locale avec le nom du site et l'heure actuelle, en lançant le navigateur dans la session de bureau cible. S'il peut être affiché, cela prouve que le navigateur et le chemin d'affichage sont disponibles. S'il échoue après être revenu à la page distante, vous devez vérifier le DNS, l'heure du certificat ou l'heure de préparation du réseau.

## Évitez de vous fier à des délais fixes

Si le script de démarrage est défini sur « attendre dix secondes », il peut ne pas réussir à remplacer le stockage ou à déconnecter le réseau. Démarrez le navigateur après avoir laissé la session prête et préparez une invite locale si la page ne se charge pas. L'application s'exécute en tant qu'utilisateur ordinaire dédié et enregistre un répertoire de configuration de navigateur distinct qui peut être nettoyé.

## Prendre une défaillance sur site comme scénario d'acceptation

Déconnectez le réseau au démarrage, puis restaurez le réseau et observez s'il revient automatiquement au tableau de bord. Déconnectez et reconnectez le moniteur pour vérifier la position de la fenêtre et l'état du plein écran. La mise sous tension, la déconnexion du réseau et le changement d'écran sont traités séparément pour couvrir trois situations courantes sur site dans les magasins.

## Afficher les informations de session sur le terminal graphique local

~~~sh
printf '%s\n' "$XDG_SESSION_TYPE" "$WAYLAND_DISPLAY" "$DISPLAY"
~~~

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Configuration matérielle et système du Raspberry Pi](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [DRM KMS Multi Display Faire monter sur Rockchip RK3588 et RK3576](https://blog.armsom.org/fr/articles/007-drm-kms-multi-display/)

## Questions connexes

- [Affichage Orange Pi flou après un changement de téléviseur : vérifier l’EDID et le mode de sortie](/fr/articles/orange-pi-signage-edid-fallback/)
- [Conserver le rôle de chaque écran Radxa après un redémarrage](/fr/articles/radxa-dual-display-connector-identity/)
