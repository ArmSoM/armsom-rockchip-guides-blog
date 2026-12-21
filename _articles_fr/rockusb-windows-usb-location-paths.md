---
title: Deux cartes Rockchip portent le même nom sous Windows. Comment retrouver leur port USB ?
description: Cartographiez les prises avec une seule carte avant d’ajouter une seconde cible RockUSB.
excerpt: Cartographiez les prises avec une seule carte avant d’ajouter une seconde cible RockUSB.
translation_key: rockusb-windows-usb-location-paths
slug: rockusb-windows-usb-location-paths
lang: fr
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- RockUSB
- Windows
- USB
image: /assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp
social_image: /assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp
social_image_alt: Deux prises du même hôte, avec des chemins illustratifs se terminant par USB(1) et USB(2).
---

## Repérer une prise

Deux cartes dans le même mode de téléchargement peuvent utiliser le même pilote et le même nom. Branchez uniquement le poste A. Dans les propriétés du Gestionnaire de périphériques, onglet Détails, relevez le chemin d’instance et les chemins d’emplacement. Le premier désigne une instance énumérée ; les seconds situent l’appareil dans l’arbre du PC.

## Déplacer la même carte

En l’absence de toute écriture, déplacez la carte de A vers B et relevez de nouveau les propriétés. Les terminaisons USB(1) et USB(2) illustrent le principe. Conservez les chemins complets sur votre poste. Branchez la seconde carte en A, puis associez chaque instance présente à sa prise.

![Deux prises du même hôte, avec des chemins illustratifs se terminant par USB(1) et USB(2).](/assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp)

*Deux prises du même hôte, avec des chemins illustratifs se terminant par USB(1) et USB(2).*

```powershell
Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -like 'USB*' } |
    Select-Object FriendlyName, InstanceId
$id = Read-Host 'InstanceId'
(Get-PnpDeviceProperty -InstanceId $id -KeyName 'DEVPKEY_Device_LocationPaths').Data
```

## Documenter le banc

Notez le PC, le concentrateur, la prise, l’instance et la référence physique de la carte. Vérifiez la correspondance après un changement de station d’accueil. Un changement de mode peut provoquer une nouvelle énumération. Si l’outil affiche seulement des numéros de cible, vérifiez leur sens avec une seule carte.

Confiez la table à un collègue pour qu’il identifie A. Débranchez-la au repos et vérifiez l’entrée disparue. En cas d’écart, regardez si le premier relevé portait sur une autre fonction du même périphérique USB.

**Que doit-on observer en intervertissant deux cartes ?**

Arrêtez les transferts, puis échangez les cartes étiquetées A et B. Si le chemin complet reste associé au port alors que l’étiquette suit la carte, sélectionnez le poste par son chemin et relevez le numéro sur la carte. Refaites le contrôle après un changement de concentrateur.

## Sources et lectures complémentaires

- [Microsoft · DEVPKEY_Device_LocationPaths](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/devpkey-device-locationpaths)
- [Microsoft · Get-PnpDeviceProperty](https://learn.microsoft.com/en-us/powershell/module/pnpdevice/get-pnpdeviceproperty?view=windowsserver2025-ps)
- [Rockchip Driver Assistant est installé, pourquoi RKDevTool ne détecte-t-il pas la carte ?](/fr/articles/rockusb-windows-setupapi-log/)
