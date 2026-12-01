---
title: 'EfuseTool 1.42 : préparer une station de ravitaillement sécurisée pour les démarrages traçables'
description: EfuseTool est associé à la rédaction d'informations de sécurité comme un hash à clé publique. L'état eFuse/OTP peut être irréversible.
excerpt: EfuseTool est associé à la rédaction d'informations de sécurité comme un hash à clé publique. L'état eFuse/OTP peut être irréversible.
translation_key: rockchip-tool-efuse-tool
slug: rockchip-tool-efuse-tool
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- Outil d'Efuse
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Outil d'Efuse](/assets/rockchip-tools/flows/efuse-tool-en.svg)

EfuseTool est associé à la rédaction d'informations de sécurité comme un hash à clé publique. L'état eFuse/OTP peut être irréversible. Il ne devrait être utilisé que dans le cadre d'une procédure de provisionnement spécifique à la carte, et non comme une alternative à un flasher ordinaire de récupération.

## Ce que le paquet documente en fait {#what-the-package-actually-documents}

Les notes de révision 1.42 ajoutent le support 356X; les entrées antérieures corrigent les problèmes de hash-clé publique pour RK3288/RK3399 et RK3229P. Cette histoire n'établit pas de soutien pour chaque nouvelle SoC. Aucun PDF complet autonome n'a été trouvé dans ce paquet; la ressource linguistique expose le chargement du firmware, les ID de périphérique, l'état par appareil et les erreurs clé-hash write/read/compare.

## Préparer la station {#prepare-the-station}

Examiner le firmware approuvé et l'identité à clé publique inscrite avant de connecter les appareils. Enregistrez les versions du micrologiciel et du chargeur, la version de l'outil, la topologie USB et la révision du panneau cible. Étiquetez chaque port USB physique sur l'ID affiché par l'outil, comme ses demandes d'aide incluses. Valider le processus sur un échantillon d'ingénierie désigné en premier.

## Contrôler l'étape irréversible {#control-the-irreversible-step}

Continuer à signer, à vérifier la signature et à fournir des dispositifs de fusible en tant que points d'approbation distincts dans la procédure de fabrication. Ne pas déduire une adresse d'enregistrement sûre ou la longueur de la clé d'une autre puce. Le logiciel de confirmation de l'UI est non signé.

## Enregistrer les résultats par appareil {#record-outcomes-per-device}

Préserver l'identité de l'appareil, l'empreinte digitale de la clé prévue, l'état de fonctionnement et le résultat de démarrage/recovery subséquent. Une réessayer doit rendre compte de l'état actuel de l'appareil. Ne jamais répéter aveuglément les provisions après un délai. La terminologie fournie par l'UI est la preuve des étapes disponibles, et non une procédure de clic-par-clic universelle vérifiée; aucun fusible n'a été programmé pour ce guide.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/efuse-tool)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Fenêtres / 1.42 | `EfuseTool_v1.42.zip` | `abb81d072ad6a7cec31d7a7c5a3f72d9bfe57544ee4d8715e4c031b4bd780fc9` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- EfuseTool_v1.42.zip: revision.txt et Language/English.ini

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [rk_sign_tool et sign_tool: préparer et vérifier le firmware Rockchip signé](/fr/articles/rockchip-tool-rk-sign-tool/)
- [SecureBootTool 1.85: comprendre un flux de travail historique de démarrage sécurisé Rockchip](/fr/articles/rockchip-tool-secureboot-tool/)
- [Guide d'application de démarrage sécurisé de la puce de roche complète : signature, eFuse, OTP et vérification](/fr/articles/105-rockchip-secure-boot/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
