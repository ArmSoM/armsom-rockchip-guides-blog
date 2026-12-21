---
title: Peut-on conserver l’écran DSI d’une carte porteuse Raspberry Pi CM4 avec un ArmSoM CM5 ?
description: Un écran tactile industriel est souvent plus difficile à remplacer que le module de calcul qui le pilote.
excerpt: Un écran tactile industriel est souvent plus difficile à remplacer que le module de calcul qui le pilote. Si vous disposez déjà d’une carte porteuse Raspberry Pi CM4, de la dalle et de sa nappe, suivez les signaux DSI utilisés sur le schéma. Faites-les correspondre au connecteur de l’ArmSoM CM5 pour repérer les liaisons manquantes avant de commander un prototype.
translation_key: pi-cm4-carrier-dsi-audit
slug: pi-cm4-carrier-dsi-audit
lang: fr
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- CM5
tags:
- Raspberry Pi
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Si vous disposez déjà d’une carte porteuse Raspberry Pi CM4, de la dalle et de sa nappe, suivez les signaux DSI utilisés sur le schéma. Faites-les correspondre au connecteur de l’ArmSoM CM5 pour repérer les liaisons manquantes avant de commander un prototype.

## Vérifier le connecteur depuis l'écran

Copiez le numéro de matériau précis, le numéro de canal, l'alimentation électrique, la réinitialisation et le contrôle du rétroéclairage de l'écran dans un tableau. Remplissez le nom du réseau, le numéro de broche du connecteur et la fonction côté module sur le diagramme schématique de la carte de support, un par un. Même si le câble peut être branché, vous devez toujours vérifier le bus I²C et la broche d'interruption utilisée par le toucher.

## Diviser l'éclairage en trois éléments d'acceptation

Vérifiez que le pilote est bien associé à la dalle. Affichez des aplats pour contrôler l’orientation, les couleurs et les bords, puis calibrez les coordonnées tactiles. Si seul le rétroéclairage s’allume, examinez l’initialisation de la dalle et la liaison vidéo. Une réaction du capteur capacitif confirme uniquement le fonctionnement du tactile.

## Ce qu'il faut laisser avant d'acheter

Enregistrez le numéro de révision vérifié de la carte de support, le numéro de matériau de l'écran, le sens du câblage et la version du miroir. Même si la carte support tierce est nominalement adaptée au CM4, elle doit être confirmée selon cette combinaison. La prochaine fois que vous changerez de fournisseur d'écran, vous pourrez revérifier uniquement les liens modifiés.

## Quatre lignes de dossiers pour examen par le conseil du transporteur

| Signal | Éléments de contrôle côté carte support | Acceptation de l'installation |
| --- | --- | --- |
| Horloge et données DSI | Contrôleur et nombre de canaux | Affichage stable des barres de couleurs |
| Alimentation et réinitialisation du panneau | Tension et niveau efficace | Initialisation normale après démarrage à froid |
| Rétroéclairage | Modes d'activation et de variation | La luminosité peut être ajustée et sans scintillement |
| Touchez | I²C et broche d'interruption | Les coordonnées des quatre coins sont correctes |

## Documentation de la carte et références

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-cm5) · [CM5 · Fiche produit](https://www.armsom.org/cm5)
- [Documentation du module informatique Raspberry Pi et de la carte support](https://www.raspberrypi.com/documentation/computers/compute-module.html)
- [ArmSoM CM5 comme alternative aux Raspberry Pi CM4/CM5 : choix et migration](https://blog.armsom.org/fr/articles/cm5-raspberry-pi-cm4-cm5-alternative/)
- [Description officielle de l'interface d'affichage CM du Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/compute-module/cmio-display.adoc)

## Questions connexes

- [Terminal tactile Raspberry Pi : écran DSI ou HDMI avec tactile USB ?](/fr/articles/pi-dsi-hdmi-field-panel-choice/)
- [Dans quel sens brancher la nappe DSI Radxa ? Vérifier les contacts aux deux extrémités](/fr/articles/radxa-display-fpc-cable-orientation/)
