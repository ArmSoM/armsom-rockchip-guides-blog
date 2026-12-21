---
title: 'Rockchip octobre 2026: sécurité MPP, stabilité RK3572 et mises à jour Linux 6.1'
description: Six enregistrements de patch couvrant les CVE MPP, DDR, USB, Flash, DVFS et noyau, avec des contrôles d'applicabilité et des guides de régression pour les projets ArmSoM.
excerpt: Six enregistrements de patch couvrant les CVE MPP, DDR, USB, Flash, DVFS et noyau, avec des contrôles d'applicabilité et des guides de régression pour les projets ArmSoM.
translation_key: rockchip-2026-october-patch-brief
slug: rockchip-2026-october-patch-brief
lang: fr
date: '2026-11-06'
author: ArmSoM
category: linux
tags:
- Rockchip
- BSP
- Linux6.1
- MPP
- RK3572
- RK3308
- CVE
image: /assets/localized/figures/en/90f86adb77ab45348c74.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Cette liste de patchs Rockchip d'octobre 2026 couvre la sécurité du lecteur vidéo, la configuration DDR RK3572 et fréquence/tension, RK3308 USB, le stockage Linux 6.1 et la maintenance de sécurité du noyau. Pour un projet ArmSoM, l'étape suivante utile est de faire correspondre chaque enregistrement à la puce, SDK/BSP et le logiciel de base avant de planifier l'intégration et la validation.

Ce mémoire combine la liste originale des six entrées avec les descriptions, l'historique et les listes d'annexes vérifiées dans la Redmine authentifiée Rockchip sur **2026-11-06**. **Ce n'est pas un catalogue mensuel complet ou une confirmation que toutes les images ArmSoM incluent les corrections.** Les dates dans le tableau conservent les dates de début du bulletin original; les dates de début de publication, les dates de pièce jointe et les mises à jour ultérieures sont distinguées ci-dessous. Les résultats des tests de fournisseurs sont attribués à leur source. Les recommandations techniques n'ont pas été validées par ArmSoM pour cet article.

## 1. Les six dossiers {#1-the-six-records}

| Numéro | Sujet de la liste fournie | Niveau indiqué | Module | Mise à jour |
| --- | --- | --- | --- | --- |
| [#659509](https://redmine.rock-chips.com/issues/659509) | Correction de sécurité pour l'interface ioctl du pilote MPP `/dev/mpp_service` | Mise à jour obligatoire | Vidéo | 2026-10-29 |
| [#659505](https://redmine.rock-chips.com/issues/659505) | RK3572: fixer des accroches intermittentes lors des changements de fréquence DDR dans les scénarios de transfert Ethernet GMAC1 | Mise à jour obligatoire | DDR | 2026-10-29 |
| [#418557](https://redmine.rock-chips.com/issues/418557) | Ajouter l'applicabilité au SDK Linux 6.1 de RK3308 pour RK3308B-S & RK3308H-S Stabilité USB et compatibilité | Mise à jour au besoin | USB | 2026-10-29 |
| [#658098](https://redmine.rock-chips.com/issues/658098) | noyau 6.1: Amélioration des performances de l'écriture aléatoire de la CMDQ SDHCI | Mise à jour obligatoire | Flash | 2026-10-22 |
| [#657883](https://redmine.rock-chips.com/issues/657883) | Mise à jour du tableau de fréquence/tension RK3572 | Mise à jour obligatoire | DVFS | 2026-10-21 |
| [#541139](https://redmine.rock-chips.com/issues/541139) | Mise à jour mensuelle du patch de sécurité CVE du noyau Rockchip | Mise à jour au besoin | CVE | 2026-10-13 |

-La liste source de la liste est la classification de la base de données ** applicable**, pas la permission d'installer le même patch sur chaque carte Rockchip. --Au besoin, il faut encore une évaluation de l'applicabilité et de la sécurité.

## 2. MPP : les 17 correctifs originaux sont devenus 19 {#2-mpp-the-original-17-fixes-have-become-19}

[#659509](https://redmine.rock-chips.com/issues/659509) concerne `drivers/video/rockchip/mpp/` sur `kernel: develop-6.1`. Le problème identifie les lectures/écritures hors connexion, l'utilisation après libre (UAF)/double-libre, les écritures arbitraires du noyau et la divulgation d'informations entre processus par l'accès ioctl à `/dev/mpp_service`. Il n'établit pas de chemin d'attaque à distance ni ne fournit un identifiant CVE ou un score CVSS.

La description originale énumère 17 corrections. **L'historique 2026-11-04 en ajoute deux, portant le total actuel à 19**: `4e950a32a45f7` corrige l'accès hors-de-lients dans `mpp_check_req()`; `531cdbdcfe94` corrige un contrôle offset trop strict dans fd traduire. Seul le 17 original est donc insuffisant. Choisir seulement les deux ajouts sans examen de dépendance n'est pas non plus un plan d'intégration complet.

Les modifications couvrent les limites d'entrée, les durées de vie de session/DMA, la confusion de type et les permissions de procfs. Le problème dit que le comportement normal de l'espace utilisateur reste inchangé alors que les entrées non valides sont rejetées avec `-EINVAL` / `-EOPNOTSUPP`. Rockchip rapporte que Jenkins a réussi à construire sans nouveaux avertissements au-delà des précédents. C'est une preuve de construction, pas un résultat complet de régression de la charge de travail vidéo ArmSoM.

Les SDKs classés comprennent plusieurs branches de RK3576, RK3588 et RK3566/3568 Linux 6.1 et Android. Correspond au pilote réel et au BSP plutôt que de compter sur la liste des puces. L'historique supprime explicitement RK3572/RK3572S de ce numéro; leur présence ailleurs dans le bulletin ne les affecte pas ici. Pour les projets familiaux CM5/Sige5 et RK3588, vérifiez le BSP correspondant. Mettre à jour la bibliothèque MPP de l'espace utilisateur ne peut pas prouver que le noyau est présent.

La régression recommandée couvre les charges de travail réelles d'encodage/décodage, de démarrage/arrêt, de sortie/redémarrage du processus, de longs essais et d'outils de diagnostic qui dépendent des procfs. Ce sont des recommandations techniques.

## 3. RK3572: coordonnées BL31 V1.15 et mise à jour de la tension-table {#3-rk3572-coordinate-bl31-v115-and-the-voltage-table-update}

[#659505](https://redmine.rock-chips.com/issues/659505) identifie un conflit entre les voies d'accès pendant les transitions de trafic GMAC1 et de fréquence DDR sur RK3572/RK3572S, ce qui pourrait causer un pendage d'écran noir et de système. La correction est en `rkbin: master` et nécessite **BL31 V1.15 ou plus**, avec Change-Id `I34c7b43db47b2fa8c763154969c2f79c9140adde`. Les pièces jointes énumèrent le correctif de mise à jour V1.15 et `rk3572_bl31_v1.15.elf`. Rockchip signale une opération d'essai normale sans matrice de durée ou de charge de travail.

[#657883](https://redmine.rock-chips.com/issues/657883) cible `kernel: develop-6.12` et `rkbin: master`. Certaines puces ne possèdent pas une marge de stabilité suffisante avec les anciennes tables de fréquence/tension. Les pièces jointes énumérées couvrent les POP CPU/GPU/NPU, les POP DMC, les paramètres d'approvisionnement et le support devfreq/OPP ISP, plus BL31 V1.14. Le champ de test dit --pass; il ne fournit pas d'améliorations de puissance ou de performance.

**Ne pas dévaloriser le firmware qui satisfait à la solution GMAC1 simplement parce que la première question de tension-table comprend V1.14.** Demandez au mainteneur BSP de confirmer une combinaison compatible V1.15-ou-nouvelle contenant les modifications requises. Ne mélangez pas arbitrairement les versions noyau, périphérique-tree et firmware. Le code de pièce jointe n'a pas été examiné pour cet article, et les noms de fichiers n'établissent pas de valeurs de tension ni de dépendances complètes.

Les SDKs classés incluent RK3572 Linux 6.12 et plusieurs SDK Android. Pour ArmSoM-S [RK3572 plan de plate-forme](/fr/articles/rockchip-rk3572-armsom-zero-preview/), les contrôles recommandés couvrent le trafic GMAC1 soutenu, les transitions de charge, l'échelle DDR, les démarrages à froid et les conditions de température avec les journaux de série. Un test de débit court ne permet pas de déterminer qu'une suspension intermittente est fixée.

## 4. USB RK3308: Octobre ajoute un paquet spécifique à Linux 6.1 {#4-rk3308-usb-october-adds-a-linux-61-specific-package}

[#418557](https://redmine.rock-chips.com/issues/418557) est un problème de longue date datant de 2023. Il décrit les problèmes de stabilité et de compatibilité USB après un fonctionnement prolongé sur RK3308B-S/RK3308H-S. Le logiciel vérifie l'état de la ligne DP/DM et ajuste les niveaux anormaux pour permettre une poignée de main à grande vitesse réussie. Le test enregistré est passé sur un RK3308B-S EVB, pas un ArmSoM P2 Pro.

Le **2026-10-29**, le numéro a ajouté `RK3308B-S&RK3308H-S_USB_Compatible_Linux6.1_SDK_Patch_V1.0.0_20261013.zip` et RK3308 Linux 6.1 applicabilité SDK. Le 13 octobre dans le nom du fichier et le 29 octobre comme date de téléchargement sont des champs distincts. Les anciens champs description/dépôts renvoient encore à Linux 4.4, tandis que l'historique couvre également Linux 5.10. Ne pas appliquer un ancien colis à 6.1 sur cette base.

Le bulletin indique ce -- comme nécessaire ; le champ de mise à jour de la page de détail est vide. Nous conservons la classification des bulletins et notons la différence. Les mises à jour antérieures concernent les événements de déconnectation OTG gadget, l'initialisation de la connexion chaude et la suspension/resume HOST; sélectionnez le paquet pour le SDK réel.

[Documentation P2 Pro](https://docs.armsom.org/armsom-p2pro) identifie RK3308B-S, ce qui rend cette information pertinente pour l'examen, mais l'intégration dépend de l'image, de la branche et des corrections existantes. Les tests suggérés couvrent le dénombrement, la prise à chaud répétée, le transfert continu, la suspension/resume et les notifications de déconnexion de gadget avec les périphériques réels.

## 5. SDHCI et CVE: lire correctement le benchmark et le mois {#5-sdhci-and-cves-read-the-benchmark-and-month-correctly}

[#658098](https://redmine.rock-chips.com/issues/658098) cible `rk/kernel: develop-6.1-android14` et `develop-6.1`, avec changement d'id `I5f8cfd9d62228e62fd0ad71d7b69698d80b21f80`. Certains appareils eMMC ne retournent qu'une seule requête SLOT par CMDQ, ce qui rend un long intervalle de scrutin préjudiciable aux écritures aléatoires. La correction réduit cet intervalle.

Rockchip rapporte les résultats de RK3576 de **160 MB/s à 200 MB/s**pour certains appareils multi-couleurs eMMC et**19 MB/s à 70 MB/s** pour les appareils sans prise en charge multi-couleurs. Ce sont des résultats spécifiques du fournisseur, pas des mesures ArmSoM ou des garanties pour tous les périphériques de stockage. Une configuration d'essai complète est absente. La date du bulletin est 2026-10-22, alors que les dates de début et de pièce jointe sont 2025-09-10 : l'inclusion en octobre ne signifie pas la première étape en octobre.

[#541139](https://redmine.rock-chips.com/issues/541139) tient des listes mensuelles de CVE pour `kernel: 4.19/5.10/6.1/6.12`. Markdown pièces jointes carte CVEs pour commits et patch liens. **La dernière pièce jointe visible lors de cette vérification est `2026-09.md`, téléchargée 2026-10-13, et non `2026-10.md`.** Son commentaire historique dit août, en conflit avec le nom du fichier. Nous conservons le nom du fichier et signalons l'inadéquation plutôt que de choisir silencieusement un mois. Le module screenshot , c'est CVE ; la page de détail, c'est le composant système.

La pièce jointe environ 575 KB CVE n'a pas été vérifiée par entrée pour cet article. Nous ne prétendons pas que chaque CVE affecte ArmSoM ou assimile cette liste au problème MPP. Évaluer le code, la configuration, les fonctionnalités exposées et les backports individuellement. - Au besoin, les corrections de sécurité applicables ne peuvent être ignorées.

## 6. Conservez un enregistrement de mise à jour traçable {#6-keep-a-traceable-update-record}

Révision du tableau d'enregistrement et du matériel, SoC, nom et somme d'images, branche SDK/BSP, version du noyau, source de patch et identifiant de commit, résultats de test et image de récupération. Ces commandes ne lisent que les informations du système en cours d'exécution ; **leur sortie ne prouve pas qu'une correction de sécurité est présente** :

```sh
uname -a
cat /etc/os-release
cat /proc/device-tree/model
```

Certains systèmes manquent de `/etc/os-release` ou du nœud périphérique; `model` peut n'avoir aucune nouvelle ligne de piste. Deux images avec la même chaîne de version du noyau peuvent contenir différents backports. Consulter les dossiers de construction et les directives du responsable.

Utiliser la séquence : établir l'applicabilité, obtenir des correctifs et des dépendances correspondants, intégrer sur les dispositifs de test, exécuter la régression d'application, puis déployer en étapes avec retour disponible. Fournir les numéros de référence et de numéro lors de la communication avec ArmSoM aide à identifier l'image ou la mise à jour BSP pertinente. Les boutons de contact de cette page sont disponibles pour les demandes de renseignements; aucune date de livraison fixe n'est implicite pour un modèle.

## Liste des sources et notes de lecture {#source-list-and-reading-notes}

![Fourni octobre 2026 Liste de patchs Rockchip avec six numéros, sujets, niveaux, modules et dates](/assets/localized/figures/en/90f86adb77ab45348c74.webp)

L'image originale reste en chinois, avec une table copiable dans chaque langue. Les six liens de question mènent aux documents officiels vérifiés; les détails et les pièces jointes peuvent nécessiter l'accès à Redmine. Cet examen a porté sur les descriptions, l'historique et les noms des pièces jointes, et non sur les audits de codes patch linéaires, l'exécution de patchs ou l'application/essai matériel. Obtenez des paquets par le canal officiel pour le SDK correspondant; cet article ne les héberge pas.
