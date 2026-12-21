---
title: 'Sige5 / Sige7 avec Armbian: six projets Linux à construire'
description: Planifiez des projets de bureau, conteneur, stockage, automatisation et vision de bord sur Sige5 ou Sige7 avec un chemin de validation clair.
excerpt: Planifiez des projets de bureau, conteneur, stockage, automatisation et vision de bord sur Sige5 ou Sige7 avec un chemin de validation clair.
translation_key: sige5-sige7-armbian-projects
slug: sige5-sige7-armbian-projects
lang: fr
date: '2026-11-03'
author: ArmSoM
category: linux
products:
- Sige5
- Sige7
tags:
- Armabe
- Linux
- ArmSoM
- Rockchip
- Debian
- Ubuntu
image: /assets/rk3576/sige5.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![Sige5 / Sige7 avec Armbian: six projets Linux à construire](/assets/rk3576/sige5.webp)

*Image officielle du produit ArmSoM; les capacités illustrées de puce n'établissent pas un support complet d'accélération dans une image Armbian.*

Une fiche technique ne répond qu'à une partie de la question de sélection du jury. Commencez par ce que l'appareil doit se connecter, ce qu'il doit retenir, qui l'utilise et comment il récupère après l'échec. Sige5 et Sige7 offrent des plateformes complètes à simple carte; avec Armbian, vous pouvez développer un environnement Linux à partir d'un service utile.

Les six scénarios ci-dessous sont des propositions de développement, et non une liste d'applications testées ou de résultats de référence. Vérifiez les pilotes et les versions d'applications de votre image choisie indépendamment.

## 1. Démarrer avec les interfaces {#1-start-with-interfaces}

| Plateforme | Ancrages de sélection | Orientations à suivre pour évaluer |
|---|---|---|
| Sige5 | RK3576, double réseau Gigabit, extension NVMe | Acquisition de données, services de périphériques, développement quotidien de Linux |
| Sige7 | Extension de stockage RK3588, double 2.5GbE, PCIe 3.0 | Hôtes multiservices, prototypes de stockage à bande large supérieure |

Ce sont des attributs matériels, pas des garanties de débit sous Armbian. Le stockage, le refroidissement, les logiciels et le paramètre distant affectent les résultats. Voir les pages de produits [Sige5](https://www.armsom.org/sige5) et [Sige7](https://www.armsom.org/sige7); confirmer la mémoire, le stockage et les accessoires de la variante achetée.

Armbian a des entrées séparées [Sige5](https://armbian.com/boards/armsom-sige5) et [Sige7](https://armbian.com/boards/armsom-sige7). Les formes similaires de carte ne rendent pas les images interchangeables. Les entrées ont actuellement le statut de communauté; l'introduction compagnon couvre la sélection d'image et le premier démarrage.


![ArmSoM Sige7](/assets/rk3588/sige7.webp)

*Image officielle du produit ArmSoM; les capacités illustrées de puce n'établissent pas un support complet d'accélération dans une image Armbian.*

## 2. Projet un : un bureau dédié au développement Linux {#2-project-one-a-dedicated-linux-development-desktop}

Garder un éditeur, un terminal, une commande Git et des outils série sur une seule carte réduit la nécessité de déplacer un projet entre les machines. Envisagez des exercices d'enseignement, des petits outils, le débogage en réseau ou un terminal de développement dédié.

Commencez par un seul écran, clavier et souris. Valider la connexion, le mode d'affichage, l'audio et le réseau avant d'installer l'éditeur réel. Vérifiez les paquets correspondant à l'architecture cible. Un bureau de travail ne prouve pas la vidéo accélérée du navigateur, 3D ou toutes les API graphiques. Valider une tâche réelle : éditer un projet, le construire, connecter un périphérique externe et reprendre le travail après avoir à nouveau connecté.

## 3. Projet 2 : services de conteneurs locaux {#3-project-two-local-container-services}

Un tableau de bord, un site de documentation de projet ou un service de messagerie est un exercice de déploiement gérable. Lancez une application d'abord, puis décidez si les conteneurs aident. Les conteneurs séparent les dépendances mais ne remplacent pas les pilotes du noyau hôte ; leurs images doivent supporter l'architecture CPU cible.

Conserver les données persistantes indépendamment de la durée de vie du contenant. Configurer la rotation du journal, les limites des ressources et les contrôles de santé. Expose seulement les ports nécessaires, initialement sur le réseau local, et garder les interfaces de gestion hors de l'Internet public. Redémarrage de la carte d'essai, sortie de service anormale, stockage complet et restauration de sauvegarde. Recréer un conteneur sans récupérer ses données n'est pas un plan de récupération complet.

## 4. Projet trois : une bibliothèque de fichiers personnels et un nœud de sauvegarde {#4-project-three-a-personal-file-library-and-backup-node}

Les photos de famille, les archives de projet ou le partage de petites équipes font un objectif de départ plus utile que la bande passante maximale. Confirmez la détection du disque et les chemins de montage avant de sélectionner un service de fichiers. Utilisez des identifiants de disque stables afin qu'un nom d'appareil modifié ne redirige pas les écrits.

Séparer le disque système, les données d'application et les copies de sauvegarde. Un partage réseau n'est pas une sauvegarde, et plusieurs lecteurs ne remplacent pas une copie hors ligne ou hors site. Exercer de grands fichiers, de nombreux petits fichiers, des clients concurrents et des contrôles d'intégrité après la récupération de puissance interrompue. Les interfaces Sige7 peuvent éclairer la sélection, mais les taux de liaison nominale ne sont pas des résultats de transfert mesurés.

## 5. Projet 4 : une console d'automatisation et IoT {#5-project-four-an-automation-and-iot-console}

La collecte des valeurs du capteur, l'affichage des messages d'état et de relais fournit un projet qui peut se développer progressivement. Acquisition, messagerie, règles et présentation distinctes. Connectez le flux en utilisant une entrée simulée avant de fixer le matériel réel.

Pour les liens GPIO, I2C et série, vérifiez les broches, niveaux, multiplexage et pilotes. UART n'est pas RS485; les interfaces de champ ont souvent besoin d'émetteurs et d'isolement. Les coordonnateurs radio USB ont également besoin d'un pilote de chipset correspondant. Valider le comportement sûr hors ligne, la prévention des commandes dupliquées après la reconnexion et la détection des données expirées lorsque les horloges ne sont pas d'accord.

## 6. Projet 5 : un laboratoire de réseautage et d'exploitation {#6-project-five-a-networking-and-operations-lab}

Deux ports Ethernet peuvent aider à créer un laboratoire isolé pour le routage, la surveillance et la gestion à distance. Préserver un chemin de gestion indépendant, enregistrer les noms d'interface et modifier la configuration progressivement. Une console locale doit rester disponible pour la récupération.

Ces vérifications non destructives n'autorisent pas le routage ou la configuration d'un pare-feu :

```sh
ip -br link
ip route
ss -lnt
lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS
df -h
```

Ne copiez pas une configuration expérimentale directement dans un réseau de bureaux. Vérifier les conflits d'adresses, les liens perdus, la persistance après le redémarrage et les autorisations de gestion plutôt que de s'arrêter à l'accès Internet.

## 7. Projet 6 : un prototype de vision de bord {#7-project-six-an-edge-vision-prototype}

Développer l'acquisition, le prétraitement, l'inférence et la présentation en tant qu'étapes distinctes. Établir une base de référence de précision avec les fichiers d'image avant de connecter une caméra. Reproductible des résultats avant de poursuivre le taux d'image; cela expose si l'acquisition, le modèle ou l'affichage est le goulot d'étranglement.

Un NPU dans le processeur ne signifie pas qu'une application l'utilise automatiquement après avoir installé Armbian. Le pilote de noyau, le runtime RKNN, la version modèle-conversion et l'intégration d'application doivent correspondre. Les caméras, les ISP et les codecs vidéo ont leurs propres conditions de support. Enregistrer la latence, la précision, l'utilisation du processeur, la température et les cadres de chute au fil du temps. TOPS ne remplace pas les mesures d'application. Un chemin de référence CPU peut aider à diagnostiquer une pile d'accélération incomplète.

## 8. Construire une table d'acceptation {#8-build-an-acceptance-table}

| Étape | Preuves à conserver |
|---|---|
| Démarrage de base | Révision matérielle, image, noyau et configuration de puissance |
| Fonction | Entrée réelle, production prévue, défaillance et étapes de récupération |
| Longue durée | Tendances de mémoire, croissance du log, température et erreurs |
| Entretien | Restaurer le test, avant/après la comparaison, méthode de retour |

Faire un scénario récupérable avant de combiner les services. Le bureau plus stockage ou acquisition plus messagerie a besoin d'un autre test pour la contestation des ressources. La documentation ArmSoM et les entrées de construction Armbian fournissent un point de départ ; la validation d'application détermine la forme de votre projet.

## 9. Produits et ressources de mise en œuvre {#9-products-and-implementation-resources}

- [Produit et configurations Sige5](https://www.armsom.org/sige5) · [Documentation du logiciel](https://docs.armsom.org/armsom-sige5)
- [Produit et configurations Sige7](https://www.armsom.org/sige7) · [Documentation du logiciel](https://docs.armsom.org/armsom-sige7)
- [Documentation d'armbian](https://docs.armbian.com/): vérifiez les instructions d'installation et de logiciel par rapport à l'image actuelle.

## Continuez cette série {#continue-this-series}

- [ArmSoM × Armbian: de la sélection d'images à votre premier projet Linux](/fr/articles/armsom-armbian-getting-started/)
- [CM5 avec Armbian: du prototype de module de calcul à un appareil Linux personnalisé](/fr/articles/cm5-armbian-custom-device/)
