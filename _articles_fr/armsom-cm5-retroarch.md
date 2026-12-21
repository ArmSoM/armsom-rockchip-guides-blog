---
title: 'RetroArch sur ArmSoM CM5 : créer une borne de jeu rétro avec le RK3576'
description: Découvrez Falling, GBAtris et Snake sur le kit ArmSoM CM5 sous Debian 12, avec une démonstration matérielle et un guide de compilation de RetroArch depuis les sources du projet.
excerpt: Découvrez Falling, GBAtris et Snake sur le kit ArmSoM CM5 sous Debian 12, avec une démonstration matérielle et un guide de compilation de RetroArch depuis les sources du projet.
translation_key: armsom-cm5-retroarch
slug: armsom-cm5-retroarch
lang: fr
date: 2026-10-27
author: ArmSoM
category: projects
products:
- CM5
tags:
- ArmSoM
- CM5
- RK3576
- Rétro-Archim
- Debian
- Linux
- libretro
image: /assets/localized/figures/en/a7bbf7433fb6d2a619ef.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Branchez un écran, ouvrez RetroArch et appuyez sur une touche de direction : les graphismes en pixels s’affichent sur le système ArmSoM CM5. Pour ce projet, nous avons réalisé une démonstration de jeu rétro sur un kit CM5 avec un bureau Debian 12 natif. Nous avons essayé Falling, GBAtris et Snake et présentons la compilation depuis les sources pour les développeurs souhaitant reproduire cette configuration.

![Captures d'écran de Falling, GBAtris et Snake capturées sur ArmSoM CM5](/assets/localized/figures/en/a7bbf7433fb6d2a619ef.webp)

*De gauche à droite : chute, GBAtris et serpent. Les captures d'écran originales ont été agrandies en utilisant une échelle de voisinage la plus proche et disposées en un composite pour préserver les bords des pixel. Les dimensions composites ne sont pas la résolution de rendu de jeux.*

## Regardez la démonstration CM5 {#watch-the-cm5-demonstration}

<video controls playsinline preload="metadata" width="1080" height="1920" style="display:block;width:100%;height:auto;max-width:420px;aspect-ratio:9/16;margin:1.5rem auto;background:#101820" aria-label="ArmSoM CM5 RetroArch demonstration in English, portrait format">
  <source src="/assets/cm5-retroarch/retroarch-en-portrait.mp4" type="video/mp4">
  Votre navigateur ne prend pas en charge la vidéo intégrée.
</video>

* Vidéo portrait anglaise. Utilisez les commandes du lecteur pour le jouer ou entrez en plein écran.*

La démonstration utilise un écran HDMI et un clavier USB. Falling, GBAtris et Snake représentent respectivement les contenus de NES, GBA et GB. Le fonctionnement de base, les commandes du clavier, l'arrêt, et les états d'enregistrement et de chargement ont été vérifiés.

Déplacez le personnage en tombant, faites tourner et déposer des blocs dans GBAtris, et dirigez-vous vers la nourriture dans Snake. La même façade relie la sélection de contenu, le gameplay, la pause et la reprise en une seule expérience.

Ces résultats concernent uniquement le système, les cœurs et les contenus utilisés pour cette démonstration. Ils ne garantissent pas la compatibilité avec tous les jeux et ne constituent pas un test de fréquence d’images soutenue ou de stabilité à long terme.

## Comment RetroArchi relie différents cœurs {#how-retroarch-connects-different-cores}

RetroArch est une interface multiplateforme ouverte qui fournit une interface partagée pour les émulateurs, les moteurs de jeu et les joueurs multimédias. Il charge différents cœurs de libretro pour exécuter le contenu correspondant : la façade gère les menus, l'entrée, l'audio et la vidéo, tandis que chaque noyau gère l'émulation de plate-forme ou l'exécution de contenu. Les joueurs peuvent sélectionner des jeux, configurer les commandes et utiliser des fonctionnalités telles que les états d'enregistrement où le noyau sélectionné les supporte.

Pour les passionnés, une interface commune facilite l'organisation d'une bibliothèque de jeux. Pour les développeurs, les cœurs open source et modulaire permettent de créer des expériences interactives sur mesure autour des appareils Linux. Ce projet utilise le frontend RetroArch et les noyaux Nestopia et mGBA pour apporter le logiciel communautaire au kit de développement CM5.

![Illustration du menu XMB depuis le RETRAArchime en amont](/assets/cm5-retroarch/retroarch-xmb-readme.webp)

*RetroArchim XMB illustration de menu depuis le README en amont, pas une capture d'écran de cette démonstration CM5.*

## Un module compact pour les projets pratiques {#a-compact-module-for-hands-on-projects}

ArmSoM CM5 intègre le Rockchip RK3576, mémoire et stockage embarqué sur un module de calcul 55 × 40 mm. Avec un support, il peut devenir un kit de développement de jeux de bureau. L'ajout de vos propres boutons, affichage et boîtier ouvre également des projets tels qu'une armoire miniature ou un terminal interactif dédié.

![ArmSoM CM5 module de calcul image produit](/assets/cm5-retroarch/armsom-cm5-product.webp)

*Image de produit de la documentation officielle ArmSoM. Le module de calcul nécessite une carte porteuse, une alimentation électrique et des périphériques.*

RK3576 comprend quatre cœurs Cortex-A72 et quatre cœurs Cortex-A53, avec des vitesses d'horloge maximales de 2.2 GHz et 1.8 GHz respectivement, plus un Mali-G52 MC3 GPU. Consultez la [documentation officielle du produit ArmSoM CM5](https://docs.armsom.org/armsom-cm5) et votre révision matérielle pour connaître les spécifications applicables.

Ce projet a permis d'activer un chemin graphique OpenGL ES 3.2, avec une sortie d'affichage HDMI et une entrée de clavier USB. Les spécifications matérielles constituent une base pour le développement, mais le gameplay réel dépend du système, du pilote graphique, du noyau, du contenu et de la configuration. Les spécifications du transformateur ne permettent pas à elles seules d'établir la compatibilité.

## De la lecture à la construction depuis la source {#from-playing-to-building-from-source}

En plus d'essayer les applications, nous avons compilé RetroArchim 1.22.2 à partir d'une source amont non modifiée dans l'environnement natif Debian 12 sur CM5, l'avons installé et vérifié que Falling a fonctionné. Les cœurs testés provenaient de paquets Debian.

Deux champs de validation doivent être distingués : les contrôles à trois jeux décrivent les résultats de démonstration ; le contrôle de fonctionnement après la construction de la source amont couvre spécifiquement la chute. Ce dernier ne doit pas être généralisé à chaque noyau ou jeu.

Le tutoriel de construction est maintenant dans le dépôt de documentation libretro. Les développeurs peuvent le suivre pour préparer l'environnement, compiler et vérifier le résultat, puis partager les problèmes et les améliorations avec la communauté.

[Lire le tutoriel RétroArchim du bâtiment sur ArmSoM CM5](https://github.com/libretro/docs/blob/master/docs/guides/armsom-cm5.md)

![ArmSoM CM5 construire un tutoriel dans le dépôt de docs libretro](/assets/cm5-retroarch/github-cm5-tutorial.png)

*Shot d'écran Tutoriel fourni dans le package multimédia. Pour les instructions actuelles, consultez le document lié.*

![Dépôt source de RetroArchim en amont](/assets/cm5-retroarch/github-retroarch-source.png)

*Le dépôt RetroArchih en amont fournit des détails de mise en œuvre, des instructions de construction et des mises à jour de projet.*

## Démarrez votre propre projet CM5 {#start-your-own-cm5-project}

Pour construire une démonstration similaire, commencez par un kit de développement CM5, une alimentation adaptée, un écran HDMI et un clavier USB. Reprodez l'environnement de base en utilisant le tutoriel, puis explorez les périphériques d'entrée, les carottes et votre propre conception d'interface étape par étape.

- [Voir la page produit ArmSoM CM5](https://www.armsom.org/cm5)
- [Explorer le matériel et les ressources ArmSoM CM5](https://docs.armsom.org/armsom-cm5)
- [Suivez le tutoriel de construction de RetroArchi pour CM5](https://github.com/libretro/docs/blob/master/docs/guides/armsom-cm5.md)
- [Visitez le dépôt source RetroArchi en amont](https://github.com/libretro/RetroArch)
- [Lire la documentation officielle Libretro](https://docs.libretro.com/)
- [En savoir plus sur la conception de la carte porteuse CM5](/fr/articles/019-cm5-carrier-production/)

Cette démonstration utilise des jeux open-source. Les jeux, les bases, les captures d'écran de projet et d'autres documents conservent leurs conditions respectives de propriété et de licence, qui doivent être respectées lors de leur utilisation ou de leur distribution. Les résultats de l'exécution dans cet article proviennent de ce projet.S records et ne promettent pas la compatibilité avec d'autres images système, versions centrales ou jeux commerciaux.
