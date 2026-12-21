---
title: Pourquoi Windows conserve-t-il l’ancien pilote après la mise à jour de Rockchip Driver Assistant ?
description: Vérifiez le fichier INF associé à la carte connectée. Windows compare les rangs, puis départage les ex æquo selon la date et la version.
excerpt: Vérifiez le fichier INF associé à la carte connectée. Windows compare les rangs, puis départage les ex æquo selon la date et la version.
translation_key: rockusb-windows-driver-rank-inf
slug: rockusb-windows-driver-rank-inf
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- RockUSB
- Windows
- PnPUtil
image: /assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp
social_image: /assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp
social_image_alt: Dans cet exemple, le paquet le plus ancien a le rang numérique le plus bas et l’emporte.
---

## Isoler une instance

Gardez la carte dans le même mode de téléchargement. Dans le Gestionnaire de périphériques, copiez le chemin d’instance sous Détails. Collez-le à l’invite du terminal administrateur sous Windows 10 version 2004 ou ultérieure. La première liste recense les paquets tiers, la seconde les pilotes correspondant à cette instance.

```powershell
pnputil /enum-drivers
$id = Read-Host 'Device instance path'
pnputil /enum-devices /instanceid "$id" /drivers
```

## Lire les deux numéros OEM

Prenons `oem14.inf` et `oem37.inf`. Le second est plus récent, mais la valeur numérique du rang du premier est inférieure. Windows retient le premier. Les rangs du schéma sont simplifiés. Gardez toutes les valeurs hexadécimales dans le relevé.

![Dans cet exemple, le paquet le plus ancien a le rang numérique le plus bas et l’emporte.](/assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp)

*Dans cet exemple, le paquet le plus ancien a le rang numérique le plus bas et l’emporte.*

## Confirmer le pilote actif

Notez le fournisseur, la date et la version de l’onglet Pilote, puis le nom INF sous Détails, à côté du chemin d’instance. Si le nouveau pilote manque parmi les candidats, vérifiez ses identifiants matériels, l’architecture et le mode de la carte.

Vérifiez dans l’ordre la présence du fichier INF dans le magasin, sa correspondance avec l’instance puis son rang. Consultez le journal d’installation pour le premier point et les identifiants matériels pour le deuxième. Testez ensuite la détection dans RKDevTool.

**Deux PC ont-ils le même `oem14.inf` ?**

Windows attribue ce numéro localement. Entre deux postes, comparez le nom INF d’origine, le fournisseur, la date et la version. Gardez le relevé d’un poste fonctionnel comme témoin.

## Documentation et articles associés

- [Rockchip Driver Assistant est installé, pourquoi RKDevTool ne détecte-t-il pas la carte ?](/fr/articles/rockusb-windows-setupapi-log/)
- [DriverAssistant 5.13: installez les pilotes Rockusb et ADB sur Windows](/fr/articles/rockchip-tool-driver-assistant/)
- [Microsoft · Driver selection](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/overview-of-the-driver-selection-process)
- [Microsoft · PnPUtil](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)
