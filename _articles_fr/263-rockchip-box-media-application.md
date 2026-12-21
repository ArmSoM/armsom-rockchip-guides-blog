---
title: 'Rockchip Box Media Center: lecture, DLNA et gestion de fichiers'
description: 'Rockchip Box Media Center: lecture, DLNA et gestion de fichiers — Android / Rockchip'
excerpt: 'Rockchip Box Media Center: lecture, DLNA et gestion de fichiers — Android / Rockchip'
translation_key: 263-rockchip-box-media-application
slug: 263-rockchip-box-media-application
lang: fr
date: '2026-10-30'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Référence de la plateforme pour les développeurs ArmSoM. Source: RK-SM-YF-502 couverture 2.0.1 / tableau de révision 2.0.0. Faites correspondre le SoC, Android SDK/BSP, la configuration du noyau et les outils de fournisseur à votre carte avant l'utilisation; la source n'établit pas de support pour une carte ArmSoM spécifique ou la libération du noyau. Aucune validation matérielle ArmSoM n'a été effectuée. Les exemples et les captures d'écran proviennent de la source, et non des résultats des tests ArmSoM.

## Portée de la source et écart bilingue {#source-scope-and-bilingual-discrepancy}

La version 2.0.1 est un PDF combiné chinois/anglais pour Rockchip Box Media Center sur les plateformes RK avec Android 7.0 ou plus tard; aucune version du noyau n'est spécifiée. Il fournit un ensemble de capture d'écran partagée unique, certains avec le texte d'interface chinois. Les quatre langues utilisent ces images originales, et non un ensemble d'anglais séparé. La couverture indique 2.0.1 alors que la table de révision se termine à 2.0.0.

** Conflit de la DLNA :** Le chinois p7 nécessite `ro.config.low_ram = false` et `persist.sys.dlna.enable = true` pour le démarrage automatique. Anglais p8 dit `ro.config.low_ram = true`, mais son article suivant détaillé dit `true` empêche le démarrage, en accord avec chinois. Nous suivons la Chine `false` tout en préservant ce conflit. Vérifiez la mise en œuvre réelle du SDK.

## 1 Aperçu général {#1-overview}

Media Center est une application Box TV intégrant la découverte de stockage interne, cartes SD, lecteurs USB, disques durs portables, Samba/NFS, DLNA/UPnP et autres appareils, avec la navigation de fichiers, la lecture vidéo/musique, la visualisation d'images et l'installation APK. Configurations paysagères supportées:

- `[size:1280x720 density:160]`
- `[size:1280x720 density:213]`
- `[size:1920x1080 density:213]`
- `[size:1920x1080 density:320]`

Le code source diffère par plate-forme; demander le code correspondant par l'intermédiaire de Rockchip Redmine/FAE.

### 1.1 Écran d'accueil et fonctionnement de base {#11-home-screen-and-basic-operation}

![Figure 1: Écran d'accueil du Centre des médias](/docs/rockchip-box-media-application/images/p006-01.webp)

*Figure 1: Écran d'accueil du Centre des médias — source partagée en chinois/anglais PDF; capture d'écran originale, p. 6.*

L'écran d'accueil liste les stockages locaux (interne, carte SD, clé USB, disque portable), les appareils Samba/NFS et LAN-découverts DLNA UPnP. Chacun a des catégories pour les fichiers, vidéo, musique, images et autres. La souris qui traîne dans les quatre directions est supportée.

1. Up/down sélectionne un périphérique.
2. Gauche/droite sélectionne sa catégorie de médias; confirme l'ouvre.
3. Menu ouvre la figure 2 pour ajouter NFS/Samba, rafraîchir le réseau DLNA ou tous les appareils, et configurer le nom d'affichage DLNA, activer l'état et d'autres paramètres.

![Figure 2: menu d'accueil](/docs/rockchip-box-media-application/images/p007-01.webp)

*Figure 2 : menu d'accueil — PDF source chinoise/anglaise partagée; capture d'écran originale, p. 7.*

### 1.2 Propriétés du système {#12-system-properties}

Suivant la condition chinoise, le démarrage automatique de DLNA nécessite `ro.config.low_ram = false` et `persist.sys.dlna.enable = true`.

- `ro.config.low_ram`: propriété à faible mémoire; `true` empêche le démarrage automatique. Activer manuellement DLNA via Menu → DLNA Setting.
- `persist.sys.dlna.enable` : si vous voulez démarrer Media Center DLNA au démarrage; par défaut `false`.

## 2 modules multimédias {#2-multimedia-modules}

Media Center scanne et classifie automatiquement les fichiers. Vidéo, Image et Audio ouvrent leurs catégories; Fichier préserve la structure du répertoire de l'appareil. La gestion des dispositifs réseau et l'ANDN sont incluses. Les six modules suivent.

### 2.1 Lecture vidéo {#21-video-playback}

![Figure 3: Lecteur vidéo](/docs/rockchip-box-media-application/images/p009-01.webp)

*Figure 3: lecteur vidéo — source chinoise/anglaise partagée PDF; capture d'écran originale, p. 9.*

Sélectionnez une vidéo dans Fichier ou Vidéo et confirmez. Par défaut : plein écran, boucle et stéréo. Un clic gauche de la souris clique aussi sur jouer/pause.

1. Confirmez les pauses/jouets.
2. Une presse droite/gauche saute en avant/retour **10 secondes**.
3. Maintenez à droite/à gauche pour aller plus vite/remonter.
4. Le menu ouvre les commandes en bas. PIP n'apparaît que si la fonctionnalité PIP du système est activée.

![Figure 4: menu vidéo](/docs/rockchip-box-media-application/images/p010-01.webp)

*Figure 4: menu vidéo — PDF source chinois/anglais partagé; capture d'écran originale, p. 10.*

Chercher sélectionne une position de lecture exacte (figure 5).

![Figure 5: Chercher](/docs/rockchip-box-media-application/images/p010-02.webp)

*Figure 5: Chercher — Source chinoise/anglaise partagée PDF; capture d'écran originale, p. 10.*

Le réglage comprend l'échelle d'affichage, la sélection des canaux, le mode de lecture, les sous-titres, les pistes audio et le mode 3D.

![Figure 6: Paramètres vidéo](/docs/rockchip-box-media-application/images/p011-01.webp)

*Figure 6 : Paramètres vidéo — Source chinoise/anglaise partagée PDF; capture d'écran originale, p. 11.*

PIP joue dans l'image en image, permettant à d'autres applications de fonctionner après avoir quitté Media Center. Tenez à la maison pour montrer les tâches récentes et centre PIP. Vous pouvez ensuite restaurer l'écran complet, fermer le PIP ou le faire pause.

![Figure 7: Lecture PIP](/assets/localized/figures/en/034c8def3cc9b1d8f878.webp)

*Figure 7 : Lecture PIP — Source partagée en chinois/anglais PDF; capture d'écran originale, p. 11.*

![Figure 8: Contrôles PIP](/docs/rockchip-box-media-application/images/p012-01.webp)

*Figure 8 : Contrôles PIP — Source partagée chinois/anglais PDF; capture d'écran originale, p. 12.*

### 2.2 DLNA {#22-dlna}

RK DLNA est un composant multi-écrans avec trois types de dispositifs:

- **DMS (Digital Media Server):** stocke/part des médias pour DMP et DMR en réseau.
- **DMP (Digital Media Player):** découvre et obtient du contenu DMS ou M-DMS, fournissant lecture, rendu et contrôle.
- **DMR (Digital Media Renderer):** après configuration par un autre appareil, joue le contenu DMS/M-DMS. Contrairement au DMP, il exige le contrôle du DMC (Digital Media Controller) pour récupérer le contenu du DMS.

Pour maintenir la compatibilité et éviter les interférences DLNA tierces, RK DLNA est intégré séparément dans Media Center pour une intégration rapide des produits. Activez-le à partir de DLNA Media Center ou de l'application de guide DLNA. Dans l'état du service `Opened`, les applications DLNA téléphone/PC peuvent lancer et effectuer des opérations connexes. Si elle n'est pas disponible, suivre le guide de coulée original de la figure 9.

![Figure 9: Guide de l'ADND](/docs/rockchip-box-media-application/images/p013-01.webp)

*Figure 9 : Guide de l'ALDN — Source partagée en chinois/anglais PDF; capture d'écran originale, p. 13.*

### 2.3 Lecture de musique {#23-music-playback}

![Figure 10: Lecteur de musique](/assets/localized/figures/en/be852f969d50d483d381.webp)

*Figure 10 : lecteur de musique — source chinoise/anglaise partagée PDF; capture d'écran originale, p. 14.*

Sélectionnez la musique dans Fichier ou Musique et confirmez; boucle est par défaut. La gauche montre l'art de l'album, le nom du fichier, l'artiste et l'album; la droite est la playlist; les commandes et les paroles sont ci-dessous.

1. Haut / bas sélectionne la musique. Bien que la boîte de sélection soit visible, confirmez que la piste commence; après qu'elle ait disparu, confirmez que la piste actuelle est en pause/reprise.
2. Gauche/droite : règle la position de lecture.
3. Le menu ouvre la figure 11. Mode de lecture définit le mode de lecture; Image définit l'arrière-plan.

![Figure 11 : menu musique](/docs/rockchip-box-media-application/images/p015-01.webp)

*Figure 11 : menu musical — source chinoise/anglaise partagée PDF; capture d'écran originale, p. 15.*

### 2.4 Images et affichage 4K {#24-pictures-and-4k-display}

Sélectionnez une image dans Fichier ou Image et confirmez. Par défaut : avance automatique toutes les **5 secondes**, transition de fade et musique de fond activée.

![Figure 12 : Affichage de l'image](/docs/rockchip-box-media-application/images/p016-01.webp)

*Figure 12 : affichage d'image — source chinoise/anglaise partagée PDF; capture d'écran originale, p. 16.*

1. Confirmez le jeu automatique des toggles.
2. Le menu ouvre le menu image en bas.

![Figure 13 : menu image](/docs/rockchip-box-media-application/images/p016-02.webp)

*Figure 13 : menu image — PDF source chinoise/anglaise partagée; capture d'écran originale, p. 16.*

Zoom In/Out ouvre les commandes de zoom. Configuration ouvre la figure 14 pour définir le mode de transition, l'intervalle et la visibilité de détail d'image. La musique ouvre une boîte de dialogue pour activer/désactiver la musique de fond pendant la lecture d'image.

![Figure 14 : Paramètres de l'image](/docs/rockchip-box-media-application/images/p017-01.webp)

*Figure 14 : paramètres de l'image — source chinoise/anglaise partagée PDF; capture d'écran originale, p. 17.*

La source spécifie le support image 4K sur les plateformes SDK Android 7.0+ avec Media Center **3.5.4 ou plus**et un écran externe**4K**. Il s'agit d'une déclaration de capacité source, pas de vérification de toutes les images ArmSoM.

### 2.5 Installation APK {#25-apk-installation}

![Figure 15: Installation de l'APK](/docs/rockchip-box-media-application/images/p018-01.webp)

*Figure 15: Installation APK — Source partagée chinois/anglais PDF; capture d'écran originale, p. 18.*

Démarrez Media Center, sélectionnez un APK dans Fichier et confirmez pour ouvrir l'installateur. Si elle échoue, vérifiez si les autorisations de l'application sont activées.

### 2.6 Gestion des périphériques et des fichiers {#26-device-and-file-management}

Gérer le stockage local (disques internes, SD, USB et portables), les périphériques/fichiers DLNA UPN/NFS et LAN découverts. Samba et NFS doivent être ajoutés et montés manuellement; l'exemple de Samba suit.

![Figure 16: ajouter un périphérique réseau](/docs/rockchip-box-media-application/images/p019-01.webp)

*Figure 16 : ajouter un périphérique réseau — source chinoise/anglaise partagée PDF; capture d'écran originale, p. 19.*

Choisissez Ajouter un périphérique Samba et entrez l'adresse réseau, le nom d'utilisateur et le mot de passe à monter. La figure 17 montre le succès.

![Figure 17: Monté à Samba](/docs/rockchip-box-media-application/images/p019-02.webp)

*Figure 17: Samba monté — source partagée chinois/anglais PDF; capture d'écran originale, p. 19.*

Pour supprimer un périphérique réseau, choisissez supprimer les périphériques et sélectionnez-le dans la boîte de dialogue.

![Figure 18: supprimer le périphérique réseau](/docs/rockchip-box-media-application/images/p020-01.webp)

*Figure 18: supprimer l'appareil réseau — source chinoise/anglaise partagée PDF; capture d'écran originale, p. 20.*

![Figure 19: vue du répertoire](/docs/rockchip-box-media-application/images/p020-02.webp)

*Figure 19: vue de répertoire — Source chinoise/anglaise partagée PDF; capture d'écran originale, p. 20.*

Depuis l’écran d’accueil, sélectionnez File pour un périphérique et confirmez pour ouvrir son répertoire. Menu affiche le menu de la figure 20 : copie, suppression, déplacement, renommage, tri, recherche de fichiers et une fonction appelée « 蓝牙分析 / bluetooth analysis » dans les sources. Les versions chinoise et anglaise utilisent ce terme sans l’expliquer ; il n’est donc pas renommé ici en partage Bluetooth.

![Figure 20: Opérations de fichiers](/docs/rockchip-box-media-application/images/p021-01.webp)

*Figure 20 : Opérations de fichiers — Source chinoise/anglaise partagée PDF; capture d'écran originale, p. 21.*

La liste suit la structure du répertoire, les dossiers d'abord et les fichiers ensuite. Up/down sélectionne un élément. Aperçu et détails à droite dépendent de son type.

![Figure 21 : aperçu du dossier](/docs/rockchip-box-media-application/images/p021-02.webp)

*Figure 21: aperçu du dossier — Source chinoise/anglaise partagée PDF; capture d'écran originale, p. 21.*

![Figure 22: Aperçu vidéo](/docs/rockchip-box-media-application/images/p021-03.webp)

*Figure 22: aperçu vidéo — Source chinoise/anglaise partagée PDF; capture d'écran originale, p. 21.*

1. **Folder:** icône du dossier, nom et nombre de fichiers/dossiers pour enfants. Confirmez les charges de ses enfants dans la même page. L'anglais seulement dit le nombre de sous-dossiers; le chinois comprend des fichiers et des dossiers, conservés ici.
2. **Vidéo:** miniature si disponible, autrement par défaut icône vidéo. Détails: nom du fichier, taille, type, durée, dernière modification. Confirmez le démarrage de la lecture vidéo.

![Figure 23: Aperçu de la musique](/docs/rockchip-box-media-application/images/p022-01.webp)

*Figure 23: aperçu musical — Source chinoise/anglaise partagée PDF; capture d'écran originale, p. 22.*

![Figure 24: aperçu de l'image](/docs/rockchip-box-media-application/images/p022-02.webp)

*Figure 24: aperçu de l'image — Source chinoise/anglaise partagée PDF; capture d'écran originale, p. 22.*

3. **Musique:** album art si disponible, autrement par défaut icône de musique. Les détails ressemblent à une vidéo. Confirmez que la musique commence.
4. **Photo :** miniature si disponible, autrement icône d'image par défaut. Lignes détaillées: nom du fichier, taille, type, dernière modification, description. Confirmer ouvre la navigation de l'image.

![Figure 25: Aperçu de l'APK](/docs/rockchip-box-media-application/images/p023-01.webp)

*Figure 25: Aperçu APK — Source chinoise/anglaise partagée PDF; capture d'écran originale, p. 23.*

![Figure 26: autres types de fichiers](/docs/rockchip-box-media-application/images/p023-02.webp)

*Figure 26: autres types de fichiers — source chinoise/anglaise partagée PDF; capture d'écran originale, p. 23.*

5. **APK:** icône du paquet si disponible, sinon par défaut APK icône. Détail des lignes: nom du fichier, taille, dernière modification. Confirmer l'installation du système APK.
6. **Autres types :** icône de marque-question; nom du fichier, taille et dernière modification. Confirmez qu'il n'y a aucune action.

Documentation officielle connexe: [ArmSoM](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

{% endraw %}
