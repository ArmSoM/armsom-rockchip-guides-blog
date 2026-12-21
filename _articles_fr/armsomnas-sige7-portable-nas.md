---
title: 'Retour d’expérience : ArmSoMNAS, un NAS portable modulaire basé sur Sige7'
description: Un projet de la communauté UberNAS associe ArmSoM Sige7, une extension double NVMe, un onduleur, un écran OLED et Armbian/OpenMediaVault dans deux prototypes de NAS portable, compact et entièrement équipé.
excerpt: 'D’un petit SBC au stockage réseau portable : découvrez les modules de stockage, de batterie et d’affichage du projet utilisateur ArmSoMNAS.'
translation_key: armsomnas-sige7-portable-nas
slug: armsomnas-sige7-portable-nas
lang: fr
date: '2026-11-11'
author: Rédaction ArmSoM
category: projects
products:
- Sige7
tags:
- Les armes à feu
- Sige7
- RK3588
- NAS
- NVMe
- Armabe
- OpenMediaVault
- Histoire de l'utilisateur
image: /assets/armsomnas-case/compact-desktop.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Le stockage portable ne se limite pas à un disque branché à un ordinateur. Les développeurs de la communauté UberNAS souhaitaient un petit NAS transportable, capable de partager des fichiers sur le réseau et d’accueillir au besoin des modules de batterie et d’affichage. Ils ont choisi ArmSoM Sige7 comme plateforme de calcul, avec une extension double NVMe, un onduleur et un écran OLED dans un prototype modulaire.

Ce retour d’expérience s’appuie sur les documents fournis par le projet et utilise le nom **ArmSoMNAS**. Il porte sur la conception basée sur Sige7. Les modules et les photographies appartiennent au projet utilisateur ; il ne s’agit pas d’accessoires fournis de série avec Sige7.

[![Le prototype compact dans une configuration de bureau, photographié par l'équipe du projet.](/assets/armsomnas-case/compact-desktop.webp)](/assets/armsomnas-case/compact-desktop.webp)

*Le prototype compact dans une configuration de bureau, photographié par l'équipe du projet.*

## De cinq disques SATA à un design NVMe plus petit {#from-five-sata-drives-to-a-smaller-nvme-design}

L'équipe a développé un NAS mobile autour de RK3568 avec cinq positions de stockage M.2 SATA. Pour la prochaine conception, ils voulaient un boîtier plus petit, un stockage NVMe et une connectivité 2.5GbE. Les deux ports 2,5GbE de Sige7 et le connecteur arrière M.2 PCIe 3.0 x4 étaient au centre de ce choix.

À partir d'un SBC compact, l'équipe peut organiser le stockage, la puissance et la conception de l'enceinte sans développer de zéro une carte processeur. Leurs efforts pourraient aller dans le module à double entraînement, la portabilité et l'assemblage.

## Une fondation informatique et de connectivité {#a-computing-and-connectivity-foundation}

La [documentation officielle Sige7](https://docs.armsom.org/armsom-sige7) confirme RK3588, dual 2.5GbE et M.2 PCIe 3.0 x4. Pour ce projet, leur valeur est de faire de l'informatique, du réseautage et de la connectivité de stockage une plate-forme compacte.

| Partie | Rôle dans le projet |
| --- | --- |
| Tableau Sige7 | Exécute des services Linux et de stockage de réseau |
| Double 2,5 GbE | Prise en charge de la conception du partage câblé et des connexions réseau |
| M.2 PCIe 3.0 x4 | Connecte le module Twin NVMe personnalisé du projet |
| Boîtier modulaire | Accommode les combinaisons avec ou sans UPS et affichage |

Les spécifications d'interface ne sont pas des repères de transfert de fichiers. Le matériel ne contient pas de résultats durables de lecture/écriture, de concordance ou d'agrégation des liens, de sorte que le débit doit être mesuré sur le système complet.

## Twin NVMe fait du stockage un module séparé {#twin-nvme-makes-storage-a-separate-module}

Twin NVMe est un PCB d'expansion avec deux fentes M.2 NVMe, connecté à l'interface M.2 à l'arrière de Sige7. Le traitement du stockage comme module permet d'affiner la sélection SSD, la hauteur de montage et le refroidissement.

[![prototype Twin NVMe avec un SSD installé et une seconde fente visible.](/assets/armsomnas-case/twin-nvme-module.webp)](/assets/armsomnas-case/twin-nvme-module.webp)

*Twin NVMe prototype avec un SSD installé et une deuxième fente visible.*

La source décrit RAID 0 et RAID 1 comme des options de stockage, mais ne publie pas la topologie PCIe du panneau d'extension, la largeur de la liaison par disque ou une liste complète de compatibilité. Deux emplacements ne doivent pas être lus comme deux liens x4 indépendants. La reproduction commence par la révision du module, le pilote, le SSD et les exigences d'image système.

RAID 0 fournit le striping et l'utilisation de la capacité sans redondance de faute mono-drive. RAID 1 miroirs données pour améliorer la disponibilité après un disque échoue. Ni ne remplace une sauvegarde indépendante et récupérable de fichiers importants.

## Un UPS pour une utilisation loin d'une alimentation fixe {#a-ups-for-use-away-from-a-fixed-power-supply}

L'UPS utilise deux cellules LiFePO4 dans le facteur de forme 18650 et un contrôleur de batterie intelligent basé sur RP2040, avec communication USB HID. La source écrit -RPi 2040; cet article utilise le nom de puce conventionnel, sous réserve de confirmation par rapport à la documentation du module.

[![Module UPS et supports de batterie à partir du matériel fourni pour le projet.](/assets/armsomnas-case/ups-module.webp)](/assets/armsomnas-case/ups-module.webp)

*Pièces de module et de batterie UPS du matériel fourni pour le projet.*

L'auteur signale qu'il y a environ 1,5 heure de fonctionnement sans restreindre le stockage ou l'activité du réseau. La capacité de la batterie, les modèles SSD, la charge de travail et les conditions de coupure ne sont pas spécifiés. C'est la description du prototype par l'auteur, pas une garantie d'exécution standard ArmSoM.

Une prochaine révision devrait valider ensemble le transfert de puissance, le rapport de batterie et l'arrêt à faible batterie. Le support USB HID ne permet pas à lui seul d'établir que le chemin d'arrêt complet a été mis en œuvre.

## OLED et boutons apportent statut à l'appareil {#oled-and-buttons-bring-status-to-the-device}

Le module d'affichage combine un OLED avec deux boutons définis par le logiciel. Sur un NAS sans moniteur fixe, cela fournit un endroit pour le statut local et une interaction simple.

[![OLED et module à deux boutons au-dessus des connecteurs réseau et USB.](/assets/armsomnas-case/oled-buttons.webp)](/assets/armsomnas-case/oled-buttons.webp)

* Module OLED et deux boutons au-dessus des connecteurs réseau et USB.*

Adresse réseau, état de la batterie et état de stockage sont des directions d'interface utiles. Ce sont des suggestions de développement : le matériel fourni ne liste pas toutes les pages d'affichage ou les actions de bouton mises en œuvre.

## Deux configurations, une approche modulaire {#two-configurations-one-modular-approach}

Sige7 plus Twin NVMe forme le prototype de stockage de bureau plus petit. Ajouter les UPS, OLED et boutons crée un système mobile plus entièrement équipé. Les utilisateurs peuvent sélectionner les modules qui correspondent à leur tâche au lieu de toujours porter chaque composant.

[![Réseau, USB et panneau d'affichage du prototype entièrement équipé.](/assets/armsomnas-case/assembled-front.webp)](/assets/armsomnas-case/assembled-front.webp)

*Réseau, USB et panneau d'affichage du prototype entièrement équipé.*
[![L'autre panneau de connecteur et l'enceinte du prototype entièrement équipé.](/assets/armsomnas-case/assembled-rear.webp)](/assets/armsomnas-case/assembled-rear.webp)

*L'autre panneau de connecteur et l'enceinte du prototype entièrement équipé.*

Le prototype utilise un boîtier en aluminium ailé. Le cas décrit le refroidissement passif et mentionne également le refroidissement actif comme option de configuration. Les exigences du ventilateur dépendent des SSD, de la charge soutenue, de la température ambiante et de la conception de l'enceinte; aucun essai thermique ne couvre ces conditions.

[![Prototype et câbles dans un étui, illustrant le format portable.](/assets/armsomnas-case/travel-kit.webp)](/assets/armsomnas-case/travel-kit.webp)

*Prototype et câbles dans un étui, illustrant le format portable.*

Le format invite à poursuivre les travaux sur le partage de fichiers de voyage, l'archivage des médias, les démonstrations sur le terrain et les petites labos. Ce sont des idées de demande, et non des preuves de déploiements terminés.

## Armbian et OpenMediaVault fournissent la base de logiciels {#armbian-and-openmediavault-provide-the-software-base}

Le projet utilise Armbian comme base Linux et OpenMediaVault pour la gestion du NAS. La page [Armbian Sige7](https://armbian.com/boards/armsom-sige7) actuelle offre des images et identifie le support communautaire. Les versions de distribution, noyau et OpenMediaVault du prototype ne sont pas précisées ; enregistrez-les et suivez la documentation correspondante lors de la reproduction de la configuration.

[OpenMediaVault](https://www.openmediavault.org/) fournit une gestion de stockage et de partage sur le Web. Apporter des disques, des services et un statut dans une interface aide à transformer une carte Linux en un NAS gérable. L'intégration RAID, UPS et les fonctionnalités supplémentaires dépendent toujours de la version et de la configuration.

[![Capture d'écran de référence OpenMediaVault fournie avec le boîtier. Ses multiples entraînements, capacités, températures et temps d'arrêt ne sont pas des mesures de ce prototype à double entraînement.](/assets/armsomnas-case/omv-reference-dashboard.webp)](/assets/armsomnas-case/omv-reference-dashboard.webp)

*OpenMediaVault result results screenshot fourni avec le boîtier. Ses multiples entraînements, capacités, températures et temps d'arrêt ne sont pas des mesures de ce prototype à double entraînement.*

## Développement avec la communauté {#developing-with-the-community}

L'auteur décrit comment le partage de travaux portables-NAS a amené plus d'amateurs à UberNAS News et UberNAS Community. Les discussions sur l'utilisation du matériel, des logiciels et des labos donnent aux développeurs la rétroaction des personnes qui peuvent utiliser leurs conceptions.

ArmSoMNAS illustre un chemin pratique : Sige7 fournit la base informatique et de connectivité, l'utilisateur développe des modules de stockage, de puissance et d'interaction, et Linux logiciel et l'expérience communautaire les aident à les rassembler.

## Lancez votre propre projet ArmSomNAS {#start-your-own-armsomnas-project}

Décidez combien de disques vous avez besoin, si l'opération loin de l'alimentation du secteur compte, et comment les sauvegardes fonctionneront. Sélectionnez ensuite le panneau, le module de stockage, le système d'alimentation et l'enceinte. Valider le dénombrement du lecteur, copie soutenue, température, transfert de puissance et récupération. C'est une histoire utilisateur, pas un schéma complet, BOM ou un script d'installation reproductible pour le matériel d'extension.

- [Explorer le brasSoM Sige7](https://www.armsom.org/sige7)
- [Lire la documentation matérielle et de développement de Sige7](https://docs.armsom.org/armsom-sige7)
- [Rechercher des images de Armbian pour Sige7](https://armbian.com/boards/armsom-sige7)
- [Explorer OpenMediaVault](https://www.openmediavault.org/)
- [Visitez la communauté UberNAS, liée dans le matériau source](https://t.me/UberNasCommunity)

Le cas et les photographies proviennent de documents communautaires UberNAS fournis par l'utilisateur. Les marques originales de l'enceinte et le contenu du tableau de bord sont conservés. Aucun nouveau matériel ArmSoM n'a été testé et le prototype n'est pas présenté comme un kit standard actuellement en vente.
