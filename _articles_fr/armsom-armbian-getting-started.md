---
title: 'ArmSoM × Armbian : du choix de l’image à votre premier projet Linux'
description: Choisissez une image Armbian pour ArmSoM, établissez une configuration de démarrage de référence et transformez un prototype Linux en projet facile à maintenir.
excerpt: Choisissez une image Armbian pour ArmSoM, établissez une configuration de démarrage de référence et transformez un prototype Linux en projet facile à maintenir.
translation_key: armsom-armbian-getting-started
slug: armsom-armbian-getting-started
lang: fr
date: '2026-11-03'
author: ArmSoM
category: linux
products:
- Sige5
- Sige7
- CM5
tags:
- Armabe
- Linux
- ArmSoM
- Rockchip
- Debian
- Ubuntu
image: /assets/armbian-series/workflow-en.svg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![ArmSoM × Armbian : du choix de l’image à votre premier projet Linux](/assets/armbian-series/workflow-en.svg)

*Processus de développement : correspondez au matériel et à l'image, puis validez l'application et la maintenance.*

Une carte de développement devient utile lorsque ses capacités de calcul et ses interfaces permettent de réaliser un projet reproductible. ArmSoM fournit le matériel et sa documentation ; Armbian propose des images Linux et des configurations de compilation pour plusieurs plateformes précises. C’est une piste pratique pour les développeurs habitués à Debian ou Ubuntu.

Ce guide s’adresse aux nouveaux utilisateurs d’ArmSoM et aux équipes préparant un poste de travail, un service domestique ou un prototype embarqué. Le parcours proposé est une méthode d’ingénierie, pas un rapport de test matériel. Consultez toujours la page actuelle correspondant exactement à la carte visée.

## 1. Comprendre les trois couches {#1-understand-the-three-layers}

Le système comporte trois couches. La carte fournit le calcul, l’alimentation et les connexions. Le logiciel de démarrage, le noyau et le Device Tree rendent le matériel accessible. L’espace utilisateur Linux héberge les applications, la gestion des paquets et les services. Armbian rassemble plusieurs de ces éléments dans un système téléchargeable ou reproductible. Ce n’est pas une image universelle pour toutes les cartes ARM : partager le même processeur ne rend pas les cartes porteuses interchangeables.

Les connaissances Linux s'accumulent dans tous les projets : commencer par gérer une carte sur SSH, puis ajouter des données, un tableau de bord web ou un service de fond. Configuration de l'application de contrôle de version et logique d'affaires tout en conservant l'adaptation matérielle spécifique à chaque modèle.

## 2. Trouvez la plateforme exacte {#2-find-the-exact-platform}

Lors de cet examen, le catalogue des fournisseurs liste les produits Sige1, Sige3, Sige5, Sige7, AIM7 IO, CM5 IO, CM5 CM4 IO, CM7s IO, W3 et Forge1. Ce sont des entrées plate-forme/porteur, pas des images interchangeables. [Vérifiez le catalogue actuel](https://armbian.com/vendors/armsom).

Les mentions portent l'étiquette communautaire. Les règles d'Armbian ne donnent pas aux images communautaires les engagements de test et de maintenance du support standard; les corrections du projet ne sont pas garanties. Un téléchargement disponible, un démarrage réussi et un support périphérique complet sont des constatations distinctes. [Définitions de soutien](https://docs.armbian.com/contribute/board-support-rules/).

## 3. Sélectionnez pour la tâche, pas le plus grand numéro de version {#3-select-for-the-task-not-the-largest-version-number}

| Question | Effet sur la décision |
|---|---|
| Vous avez besoin d'un écran local ? | Bureau pour l'interaction; CLI pour les services sans tête |
| Quelle est la demande essentielle? | Vérifier l'architecture, les dépendances et la distribution |
| Caméra, NPU ou accélération vidéo ? | Vérifier séparément l'interface du pilote, de l'exécution et de l'application |
| Une installation longue durée ? | Planifier les mises à jour, sauvegarde et récupération |
| Quel carte porteuse et quel matériel réviser? | Sélectionnez l'image de la carte correspondante |

Fournisseur, courant et bord décrivent les chemins de développement du noyau plutôt que les niveaux de performance. Minimal contre Bureau est un autre choix indépendant. Armbian décrit les images de bord et de roulement comme des options de test, pas des choix de production. Consultez le [guide image](https://docs.armbian.com/getting-started/choosing-an-image/) et conservez le nom complet du fichier image et de la branche utilisés pour votre essai.

## 4. Télécharger, écrire et démarrer {#4-download-write-and-boot}

Préparer un approvisionnement qui répond aux exigences de la Commission, un stockage fiable et une voie de récupération. Obtenez l'image et les informations de vérification à partir de la page du tableau correspondant. Écrivez-le en utilisant Armbian Imager ou l'outil documenté. L'écriture écrase le support sélectionné : confirme son nom et sa capacité et sauvegarde des données existantes. Copier le fichier image sur une partition ordinaire n'est pas la même opération.

Gardez la première botte simple : puissance, support de botte, réseau filaire et, si nécessaire, un écran ou un adaptateur série au niveau électrique correct. Suivez la configuration du compte de l'image actuelle plutôt que les vieux tutoriels de mots de passe fixes. Établir le démarrage de base avant d'ajouter des caméras ou des moyeux USB. Voir le [processus de démarrage officiel](https://docs.armbian.com/getting-started/).

## 5. Enregistrer une base de données système {#5-save-a-system-baseline}

Ces commandes inspectent le système; elles n'exercent pas tous les périphériques et ne produisent pas de référence. Supprimer les noms d'hôte et les adresses qui n'ont pas besoin d'être publics avant de partager la sortie.

```sh
cat /etc/os-release
uname -r
uname -m
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
ip -br address
systemctl --failed
```

Gardez les résultats avec la révision matérielle, l'approvisionnement, le modèle de stockage et le nom du fichier image. Quand quelque chose échoue, demandez ce qui a changé depuis la dernière course de travail avant de tout réinstaller. Une commande manquante peut refléter une différence de paquet ou init-system ; elle n'établit pas de faute matérielle.

## 6. Achèvement d'un petit projet {#6-complete-one-small-project}

Un premier exercice utile est une page de statut de périphérique accessible uniquement sur le réseau local. Afficher un état de température ou d'application, son temps de mise à jour et de service redémarre. Première utilisation d'entrée simulée pour valider la page et la journalisation. Ensuite, connectez un vrai capteur après avoir vérifié les niveaux électriques et les pilotes. Enfin gérer la perte de réseau, les échantillons invalides et redémarrer la récupération.

Cela sépare les défauts matériels, d'application et de réseau. Expandez-vous plus tard dans un nœud MQTT, console d'automatisation ou service de fichiers. Définir un objectif mesurable – comme éviter les enregistrements dupliqués après la reconnexion – au lieu d'installer de nombreux services à la fois.

## 7. Rendre le maintien {#7-make-it-maintainable}

Sauvegarder les données de l'application séparément de l'image OS, limiter la croissance du journal et enregistrer les dépendances. Avant de mettre à jour un système sans surveillance, testez le démarrage, le réseau et les périphériques essentiels sur support de rechange ou sur un appareil de test. Disposer un chemin de récupération et une fenêtre de maintenance ; ignorer indéfiniment les mises à jour de sécurité n'est pas une stratégie de contrôle de version.

Pour un écran noir, distinguer la sortie de bureau manquante de la panne de démarrage en utilisant le réseau ou l'accès série. Enquêter sur la puissance et les médias pour les réinitialisations répétées. Pour un périphérique unique défaillant, examinez ses journaux, la configuration de l'arbre-appareil et la pile de logiciels. Un rapport communautaire utile comprend des étapes reproductibles, la révision du matériel et des journaux ciblés.

## 8. Choisissez la prochaine plateforme {#8-choose-the-next-platform}

Pour un prototype avec affichage, mise en réseau et stockage accessibles, explorez [Sige5](https://www.armsom.org/sige5) ou [Sige7](https://www.armsom.org/sige7). Pour un module de calcul dans votre propre support, explorez [CM5](https://www.armsom.org/cm5). Choisissez le matériel et l'image ensemble, validez les interfaces essentielles, puis ajoutez la complexité.

## Continuez cette série {#continue-this-series}

- [Sige5 / Sige7 avec Armbian: six projets Linux à construire](/fr/articles/sige5-sige7-armbian-projects/)
- [CM5 avec Armbian: du prototype de module de calcul à un appareil Linux personnalisé](/fr/articles/cm5-armbian-custom-device/)
