---
title: 'DriverAssistant 5.13: installez les pilotes Rockusb et ADB sur Windows'
description: Une application clignotante ne peut pas communiquer avec une carte si Windows a lié le mauvais pilote.
excerpt: Une application clignotante ne peut pas communiquer avec une carte si Windows a lié le mauvais pilote.
translation_key: rockchip-tool-driver-assistant
slug: rockchip-tool-driver-assistant
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- ConducteurAssistant
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![ConducteurAssistant](/assets/rockchip-tools/flows/driver-assistant-en.svg)

Une application clignotante ne peut pas communiquer avec une carte si Windows a lié le mauvais pilote. DriverAssistant fournit l'installation et la suppression pour les pilotes USB Rockchip; c'est l'étape de préparation de l'hôte, pas un flasher de firmware.

## Utiliser le paquet complet {#use-the-complete-package}

Gardez les dossiers du pilote à côté de l'installateur. Le README fourni décrit la préinstallation du pilote et recommande de désinstaller un pilote plus âgé avant d'installer le nouveau paquet. Obtenez l'approbation de l'administrateur pour l'installation du pilote; ne pas désactiver la sécurité du système simplement pour forcer un pilote incompatible à charger.

L'historique README liste Windows XP, 7, 8 et 10, avec des variantes 32/64 bits. Cette liste n'établit pas le support ou la compatibilité de Windows 11 avec Windows sur bras. Vérifiez l'architecture du pilote et la signature sur l'hôte prévu.

## Séquence d'installation et de reconnaissance {#installation-and-recognition-sequence}

1. Enregistrer le pilote/fournisseur existant dans le Gestionnaire de périphériques avant de le modifier.
2. Supprimez l'ancien pilote Rockchip en suivant la procédure de remplacement du paquet, puis installez le paquet de pilote fourni.
3. Connectez une carte à travers son port de données USB documenté. Entrez le mode Loader ou Maskrom du tableau pour les opérations Rockusb.
4. Inspecter le Gestionnaire de périphériques pour détecter les erreurs de dénombrement; puis vérifier si RKDevTool ou `upgrade_tool ld` voit ce tableau.
5. Si vous utilisez ADB, démarrez un système d'exploitation avec ADB activé et autorisé. Un pilote Rockusb ne peut pas créer un service ADB à l'intérieur d'une image firmware.

## Résoudre le bon problème {#resolve-the-right-problem}

Un câble électrique ne devient jamais un câble de données après l'installation du pilote. Un périphérique manquant peut aussi signifier le mauvais connecteur, l'insuffisance de l'alimentation ou le mauvais mode de démarrage. Un périphérique listé par Windows mais absent de l'application appelle à vérifier la liaison du pilote et la version d'outil. Les problèmes d'autorisation ADB appartiennent à l'OS en cours d'exécution ; la récupération de Maskrom appartient au chemin de démarrage.

## Garder un poste de travail reproductible {#keep-a-reproducible-workstation}

Enregistrez la version d'installation, la construction et l'architecture de Windows, le contrôleur USB, le mode carte et le nom final du pilote. Testez une carte avant de connecter un moyeu plein de dispositifs. Ce guide est basé sur le paquet README; aucune installation du pilote Windows n'a été effectuée pendant la préparation.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/driver-assistant)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Fenêtres / 5.13 | `DriverAssitant_v5.13.zip` | `b2cabce5ab23551d8649c1201ef741fd73c8326044b78edac5439f013f034ff9` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- DriverAssitant_v5.13.zip: répertoires de pilotes Readme et emballés

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [RKDevTool télécharger et workflow: Chargeur, partitions et update.img](/fr/articles/rockchip-tool-rkdevtool/)
- [upgrade_tool téléchargement: ligne de commande Rockchip firmware workflow](/fr/articles/rockchip-tool-upgrade-tool/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
