---
title: 'Affichage Orange Pi flou après un changement de téléviseur : vérifier l’EDID et le mode de sortie'
description: Le même ensemble de pages Web est net sur un écran d'ordinateur, mais flou lorsqu'il est connecté à un téléviseur.
excerpt: Le même ensemble de pages Web est net sur un écran d'ordinateur, mais flou lorsqu'il est connecté à un téléviseur. Cela peut être dû à des changements dans le mode de sortie, le zoom du téléviseur ou le rapport du navigateur. Comparez d'abord le mode lu par Orange Pi et le timing réel utilisé par l'écran, puis modifiez la taille de la police de la page Web. Ce test peut être utilisé lors du déploiement sur le tableau de bord ArmSoM.
translation_key: orange-pi-signage-edid-fallback
slug: orange-pi-signage-edid-fallback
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

Cela peut être dû à des changements dans le mode de sortie, le zoom du téléviseur ou le rapport du navigateur. Comparez d'abord le mode lu par Orange Pi et le timing réel utilisé par l'écran, puis modifiez la taille de la police de la page Web. Ce test peut être utilisé lors du déploiement sur le tableau de bord ArmSoM.

## Enregistrer un écran de référence

Préparez une grille à lignes fines, une bordure à un seul pixel et un texte de taille de police réelle, et affichez-les respectivement sur deux écrans. Affichez l'état du connecteur DRM, les modes sélectionnables et le mode de sortie actuel du bureau. Ce n’est pas parce que le connecteur est répertorié comme 1080p que le bureau produit actuellement 1080p.

## Découvrez qui a effectué le détartrage

Si l'une des quatre bordures de l'écran est coupée, vérifiez le mode overscan ou image du téléviseur. Lorsque la bordure est intacte mais que le texte est flou, comparez le zoom du bureau, le zoom du navigateur et la résolution native du panneau. Lors du passage par l'adaptateur intermédiaire, effectuez une autre comparaison de connexion directe.

## Intégrer la séquence de coupure de courant dans l'acceptation

Ouvrez d'abord l'écran, puis ouvrez le tableau, ouvrez d'abord le tableau, puis ouvrez l'écran une fois chacun, et enregistrez le mode renégocié. Lorsque le centre commercial sera rétabli après une panne de courant unifiée, les deux appareils ne seront pas prêts en même temps. Tester cette séquence est plus proche de la scène que d'actualiser à plusieurs reprises la page Web.

## Afficher l'interface DRM et la liste des modes

~~~sh
ls /sys/class/drm/
cat /sys/class/drm/card*-*/status
~~~

## Documentation de la carte et références

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige5) · [Sige5 · Fiche produit](https://www.armsom.org/sige5)
- [Configuration officielle au niveau de la carte Orange Pi 5 Plus](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [DRM KMS Multi Display Faire monter sur Rockchip RK3588 et RK3576](https://blog.armsom.org/fr/articles/007-drm-kms-multi-display/)

## Questions connexes

- [Écran noir au démarrage d’un kiosque Chromium porté du Raspberry Pi au Sige5](/fr/articles/pi-kiosk-wayland-startup/)
- [Conserver le rôle de chaque écran Radxa après un redémarrage](/fr/articles/radxa-dual-display-connector-identity/)
