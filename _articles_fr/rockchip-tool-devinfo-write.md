---
title: 'RKDevInfoWriteTool: fourniture de numéros de série et de MAC contrôlés'
description: RKDevInfoWriteTool expose les champs SN, Wi-Fi, LAN, Bluetooth et autres champs d'information de périphériques.
excerpt: RKDevInfoWriteTool expose les champs SN, Wi-Fi, LAN, Bluetooth et autres champs d'information de périphériques.
translation_key: rockchip-tool-devinfo-write
slug: rockchip-tool-devinfo-write
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- Outil RKDevInfoWrite
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Outil RKDevInfoWrite](/assets/rockchip-tools/flows/devinfo-write-en.svg)

RKDevInfoWriteTool expose les champs SN, Wi-Fi, LAN, Bluetooth et autres champs d'information de périphériques. Son interface contient également des éléments liés à la sécurité; voir un champ ne prouve pas qu'une carte supporte cet élément. Traiter l'attribution d'identité et la fourniture de sécurité comme des fonctions de fabrication distinctes.

## Utiliser le paquet propre {#use-the-clean-package}

Le repack d'ArmSoM supprime les journaux historiques, la configuration sauvegardée et `DEVNAME.bin` ; les fichiers exécutables sont inchangés. Créez une nouvelle configuration de station. Les ressources linguistiques du paquet montrent les commandes Read, Write, Single, Loader, Test and Reboot, mais aucun PDF complet n'a été trouvé, donc le comportement exact de stockage côté périphérique doit venir du SDK assorti.

## Établir un registre des allocations {#establish-an-allocation-ledger}

Avant d'écrire, définir qui attribue les numéros de série et les adresses réseau, la plage autorisée et les vérifications en double. N'utilisez que les adresses MAC appropriées au produit. Gardez les identifiants des clients et les fichiers d'allocation privés. Ne pas réutiliser les valeurs d'exemple dans un lot de production.

## Valider un appareil {#validate-one-device}

Confirmer l'identité du conseil et le firmware, puis inspecter seulement les champs supportés par son BSP. Configurez la source/la portée prévue et n'activez que les champs d'écriture nécessaires. Utilisez un essai contrôlé à un seul appareil avant l'automatisation. Relisez où supporté et vérifiez l'identifiant à travers l'API OS ou de carte en cours d'exécution, puis redémarrez et vérifiez la persistance.

## Défauts de poignée délibérément {#handle-failures-deliberately}

Enregistrer les ID consommés, l'état du périphérique et le retour. Après un délai, réconciliez si la valeur a été effectivement écrite avant d'attribuer un remplacement. `ForceWrite`, effacement, RPMB et les commandes liées au verrouillage ne sont pas des corrections par défaut pour une panne SN ordinaire. Leur utilisation nécessite la procédure de carte/de sécurité correspondante. Aucun identifiant client ou clé sous licence ne sont inclus dans ce téléchargement.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/devinfo-write)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Fenêtres / 1.3.7 | `RKDevInfoWriteTool-v1.3.7-clean.zip` | `66a3a94142470356adc8c7e3a2b9ba2deee60fd3bb7bcbba9c196c2534eb6f3a` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- RKDevInfoWriteTool-v1.3.7.zip: English.ini, ressources de configuration UI et inventaire d'emballage

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Écrivain clé HDCP: fourniture de clés et de dispositifs de commande autorisés par le paquet](/fr/articles/rockchip-tool-hdcp-key-writer/)
- [RKPCBATool 1.2.1: configurer les tests fonctionnels et les vérifications de l'opérateur sur le tableau Linux](/fr/articles/rockchip-tool-pcba-tool/)
- [EfuseTool 1.42 : préparer une station de ravitaillement sécurisée de démarrage traçable](/fr/articles/rockchip-tool-efuse-tool/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
