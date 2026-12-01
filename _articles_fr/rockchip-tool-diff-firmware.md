---
title: 'Linux_Diff_Firmware: construire un paquet différentiel Rockchip OTA'
description: Une mise à jour différentielle décrit les changements d'un firmware ancien spécifique à un nouveau firmware spécifique.
excerpt: Une mise à jour différentielle décrit les changements d'un firmware ancien spécifique à un nouveau firmware spécifique.
translation_key: rockchip-tool-diff-firmware
slug: rockchip-tool-diff-firmware
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- Linux_Diff_Firmware
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Linux_Diff_Firmware](/assets/rockchip-tools/flows/diff-firmware-en.svg)

Une mise à jour différentielle décrit les changements d'un firmware ancien spécifique à un nouveau firmware spécifique. Il peut réduire la charge utile transférée, mais le résultat dépend des images réelles; aucun taux de réduction fixe n'est promis.

## Établir le niveau de référence {#establish-the-baseline}

Conservez des copies immuables et des hachages de `old.img` et `new.img`. L'appareil déployé doit exécuter l'ancienne ligne de base prévue. Confirmer le même produit, la mise en page de stockage et le mécanisme de mise à jour supporté; un petit delta ne rend pas le firmware non lié compatible.

## Prérequis et invocation de l ' hôte {#host-prerequisites-and-invocation}

Le script fourni vérifie `bsdiff`, `rkImageMaker`, `afptool` et `md5sum`. Il détecte les Squashfs et ext4 et crée des répertoires temporaires OLD/NEW/DIFF sous son propre répertoire. Travaillez sur des copies avec suffisamment d'espace libre pour les images déballées et les données générées.

```text
./mk-diff-ota.sh old.img new.img diff.img
```

L'ordre des arguments est ancien, nouveau, sortie. Passez en revue la cartographie de puce du script par rapport au SDK cible. Son support A/B est marqué TODO; ne supposez pas que le paquet supporte un déploiement A/B moderne juste parce que les noms de partition existent.

## Procédure d'acceptation {#acceptance-procedure}

Tout d'abord, confirmez que les deux images complètes démarrent indépendamment sur le tableau de test. Ensuite, testez le delta à partir de l'ancien niveau de référence exact et vérifiez la version finale du système, les fichiers et les services essentiels. Tester une mise à jour incorrecte et interrompue selon la conception de récupération supportée du produit. Gardez l'image de récupération complète disponible.

## Dépannage {#troubleshooting}

Un système de fichiers non pris en charge nécessite un chemin d'emballage supporté, pas le renommer. Les utilitaires manquants nécessitent l'installation des dépendances correspondantes de l'hôte. Les erreurs de référence doivent être corrigées du processus de libération. Préserver les journaux et l'état de sortie; ne jamais inscrire un delta généré comme une mise à niveau réussie du champ avant la vérification de l'appareil.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/diff-firmware)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Linux / instantané du répertoire | `linux-diff-firmware-directory-snapshot.zip` | `e13711865267ea4ee1f71c048d356bc5dff2de0f24e3d1b71dcd4cfb159b45b9` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- Utilitaires Linux_Diff_Firmware/mk-diff-ota.sh et emballages groupés

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [afptool et rkImageMaker: comprendre et paqueter Rockchip update.img](/fr/articles/rockchip-tool-firmware-pack-tools/)
- [Product Firmware Flashing de production de puces de roche: USB, SD, programmeurs et dépannage](/fr/articles/147-rockchip-firmware-production/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
