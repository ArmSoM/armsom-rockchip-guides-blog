---
title: "Rockchip Driver Assistant est installé, pourquoi RKDevTool ne détecte-t-il pas la carte ?"
description: "Le Gestionnaire de périphériques et le journal SetupAPI permettent de distinguer un défaut de détection USB, un problème de pilote et un mode de démarrage inadapté."
excerpt: "Le Gestionnaire de périphériques et le journal SetupAPI permettent de distinguer un défaut de détection USB, un problème de pilote et un mode de démarrage inadapté."
translation_key: "rockusb-windows-setupapi-log"
slug: "rockusb-windows-setupapi-log"
lang: "fr"
date: "2026-12-08"
author: "ArmSoM"
category: "linux"
products: []
tags: ["Rockusb", "Windows", "RKDevTool", "SetupAPI"]
image: "/assets/guides-20261208/rockusb-en.webp"
social_image: "/assets/guides-20261208/rockusb-en.webp"
social_image_alt: "Installation du pilote et identification de la carte"
---

Si la liste de RKDevTool reste vide, vérifiez trois points avant toute écriture. Windows a-t-il vu un nouveau périphérique USB ? Quel pilote lui a-t-il associé ? La carte est-elle dans le mode de téléchargement attendu ? Branchez une seule carte et notez l’heure du branchement.

![Installation du pilote et identification de la carte](/assets/guides-20261208/rockusb-en.webp)

## Suivre un branchement dans le Gestionnaire de périphériques

Choisissez **Affichage → Périphériques par connexion**. Reliez directement au PC le port de téléchargement indiqué dans le manuel, avec un câble de données déjà testé. Ouvrez les propriétés du nouveau périphérique, relevez son état et copiez son identifiant matériel dans l’onglet Détails. Le nom affiché dépend du pilote et de la langue de Windows.

| Observation au branchement | Vérification suivante |
| --- | --- |
| Aucun changement dans l’arborescence | Vérifier l’alimentation et le port choisi, puis essayer le câble avec un appareil qui fonctionne. |
| Périphérique inconnu ou symbole d’avertissement | Relever le code d’état et retrouver ce branchement dans le journal d’installation. |
| Une interface Android ADB apparaît | Android présente sa configuration USB courante. Passer en mode Loader selon le manuel de la carte et observer la nouvelle détection. |
| RKDevTool affiche Loader ou Maskrom | La carte est identifiée. Si une erreur survient ensuite, examiner l’image et le support de destination. |

## Retrouver le choix du pilote dans le journal

Exécutez cette commande dans PowerShell. Recherchez l’identifiant matériel relevé, puis le bloc dont l’horodatage correspond au branchement.

```powershell
notepad "$env:windir\inf\setupapi.dev.log"
```

Conservez l’instance du périphérique, le fichier INF retenu et le résultat de l’installation. Windows peut réutiliser un pilote existant sans ouvrir de nouvelle section dans le journal. Dans ce cas, consultez son fournisseur et sa version dans l’onglet Pilote. En l’absence de correspondance, vérifiez l’architecture et la signature du paquet. Si le pilote est correctement associé, essayez un port USB direct avant de le réinstaller. [Documentation Microsoft sur SetupAPI](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/setupapi-device-installation-log-entries)

Pour le support, indiquez la révision de la carte, le connecteur, la méthode d’entrée en mode Loader et les états affichés par Windows et RKDevTool lors du même essai. Une autre personne pourra reproduire le diagnostic sans écrire dans la mémoire de la carte. [Répertoire des pilotes ArmSoM](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/driver-assistant) · [Guide d’installation de Driver Assistant](/fr/articles/rockchip-tool-driver-assistant/)
