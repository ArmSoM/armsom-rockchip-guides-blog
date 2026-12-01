---
title: 'ParamètreOutil 1.2: examiner les paramètres de partition Rockchip avant de clignoter'
description: Les paramètres de partition relient l'emballage d'image à l'endroit où les fichiers sont écrits sur le stockage. ParameterTool est fourni sous la forme de parameter_tool.exe avec configuration et une archive boot_merger imbriquée.
excerpt: Les paramètres de partition relient l'emballage d'image à l'endroit où les fichiers sont écrits sur le stockage. ParameterTool est fourni sous la forme de parameter_tool.exe avec configuration et une archive boot_merger imbriquée.
translation_key: rockchip-tool-parameter-tool
slug: rockchip-tool-parameter-tool
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- ParamètreOutil
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![ParamètreOutil](/assets/rockchip-tools/flows/parameter-tool-en.svg)

Les paramètres de partition relient l'emballage d'image à l'endroit où les fichiers sont écrits sur le stockage. ParameterTool est fourni sous la forme de `parameter_tool.exe` avec une configuration et une archive boot_merger imbriquée. Il n'y a pas de PDF autonome dans ce paquet, donc le workflow ci-dessous se concentre sur l'examen vérifiable des paramètres plutôt que sur les boutons d'interface utilisateur sans papiers.

## Commencez par la mise en page de travail du conseil {#start-from-the-boards-working-layout}

Copiez le fichier de paramètres SDK et conservez l'original. Enregistrez la capacité de stockage, l'ordre de partition, les noms, les offset, les tailles et toute partition allant du grown to end. Confirmez l'unité utilisée par le format de ce SDK avant de convertir des valeurs hexadécimales. Un nombre écrit en hexagone n'est pas automatiquement une adresse d'octet.

## Faire un changement cohérent {#make-one-coherent-change}

Pour chaque image agrandie, comparez sa taille finale générée avec la partition réservée, y compris les métadonnées de format. Vérifiez la capacité de démarrage et la capacité totale de l'appareil de la prochaine partition. Gardez les noms de partition synchronisés avec `package-file`, RKDevTool télécharger les lignes et tous les arguments de démarrage qui les concernent. Un produit A/B a besoin de noms de fentes cohérents et de logique de démarrage/mise à jour, et non pas simplement de duplication d'entrées.

## Valider le fichier enregistré {#validate-the-saved-file}

Comparez le texte du fichier modifié avec l'original, inspectez les modifications imprévues, puis régénérez et décompresser le firmware en utilisant son SDK adapté. Re-importer le paramètre résultant dans RKDevTool pour inspecter les lignes de téléchargement générées sans exécuter immédiatement un écriture. Testez la mise en page finale sur un dispositif de développement avec une voie de sauvegarde et de récupération.

## Mises en garde concernant l'emballage {#packaging-caveats}

Le ZIP boot_merger imbriqué est une autre copie de cet outil, et non un outil ou un manuel supplémentaire unique. Préservez-le dans le paquet source, mais ne présumez pas que son ancien format Loader correspond à un nouveau SoC. Cette archive ne fournit à elle seule aucune base pour la publication d'une table de partition universelle ArmSoM.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/parameter-tool)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Fenêtres / 1.2 | `ParameterTool_v1.2.zip` | `46e4cda5ca71bd12444fc75c517753fe0f3fda9db1ce3917d1a5a3f48e92a6f2` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- ParameterTool_v1.2.zip: parameter_tool.exe, config.json, imbriqué boot_merger_v1.32_win.zip; guide de stockage existant

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Guide d'application de stockage de puces de roche: Flash, flux de démarrage, partitions, programmation et stockage des fournisseurs](/fr/articles/099-rockchip-storage-application/)
- [RKDevTool télécharger et workflow: Chargeur, partitions et update.img](/fr/articles/rockchip-tool-rkdevtool/)
- [afptool et rkImageMaker: comprendre et paqueter Rockchip update.img](/fr/articles/rockchip-tool-firmware-pack-tools/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
