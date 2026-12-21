---
title: 'Référence de développement de MPP Rockchip: Cadre multimédia, API Codec, Mémoire et débogage'
description: Référence complète de MPP V1.4.2 couvrant le cadre, MPI, gestion de la mémoire, décodage, encodage, tableaux de paramètres, démos, builds et FAQ avec des chiffres et des codes originaux.
translation_key: 089-rockchip-mpp
slug: 089-rockchip-mpp
lang: fr
date: '2026-10-21'
author: Rédaction ArmSoM · documentation source Rockchip
category: camera
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- Sige3
- Sige1
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- Rockchip
- MPP
- MPI
- Codec
- Linux
keywords: ArmSoM Rockchip MPP MPI H.264 H.265
excerpt: Référence complète de MPP V1.4.2 couvrant le cadre, MPI, gestion de la mémoire, décodage, encodage, tableaux de paramètres, démos, builds et FAQ avec des chiffres et des codes originaux.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Référence de développement de MPP Rockchip: Cadre multimédia, API Codec, Mémoire et débogage

## applicabilité et source de ArmSoM {#armsom-applicability-and-source}

C'est une référence de plateforme Rockchip, pas un rapport de test ArmSoM. La source est le guide de développement du PPM V1.4.2: 53 pages chinoises et 57 pages anglaises. Le chinois suit la source chinoise; l'anglais suit la source anglaise, entièrement traduite en russe et en allemand. Le chinois utilise des chiffres originaux chinois; l'anglais, le russe et l'allemand utilisent des chiffres originaux anglais. La liste source SoC, les environnements Android/Linux et la portée des fonctionnalités sont conservés ci-dessous, mais aucune combinaison SDK/BSP et noyau n'est spécifiée pour une carte ArmSoM particulière. Vérifier le matériel de codec, les pilotes du noyau, la version MPP, le support de format et l'environnement de construction. Tous les journaux, vitesses, taux d'images et chiffres de mémoire sont des exemples sources; aucun code n'a été exécuté et aucun test matériel n'a été effectué.

Avertissement éditorial : Ceci préserve les exemples sources, et non une correction exécutable vérifiée. La source contient des listes de plate-forme/formats contradictoires, des ponctuations suspectes enum et des descriptions de paramètres; examinez les notes rédactionnelles et le SDK réel avant de copier des commandes ou configuration.

[NOTES EDITORIELS](/docs/rockchip-mpp/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/)


<!-- source: EN PDF p6; unit 0 -->

## 1\. Introduction au PPM {#1-introduction-to-mpp}

<!-- source: EN PDF p6; unit 1 -->

### 1.1 Aperçu {#11-overview}

<!-- source: EN PDF p6; unit 2 -->

Media Process Platform (MPP) fourni par Rockchip est une plate-forme logicielle générale de traitement des médias pour la série Rockchip puce. Pour les applications, la plate-forme MPP protège le traitement complexe de niveau inférieur lié aux puces. Son but est de protéger les différences entre les différents puces et de fournir une interface de processus multimédia unifié (MPI) aux utilisateurs. Les fonctions assurées par le PPM sont les suivantes :

<!-- source: EN PDF p6; unit 3 -->

décodage vidéo

<!-- source: EN PDF p6; unit 4 -->

H.265/H.264/H.263/AV1/VP9/VP8/AVS2/AVS/AVS+ /MPEG-4/MPEG-2/MPEG-1/VC1/MJPEG

<!-- source: EN PDF p6; unit 5 -->

encodage vidéo

<!-- source: EN PDF p6; unit 6 -->

H.265/H.264/VP8/MJPEG

<!-- source: EN PDF p6; unit 7 -->

traitement vidéo

<!-- source: EN PDF p6; unit 8 -->

Copie vidéo, zoom, conversion de l'espace de couleur, désentrelacement vidéo sur le terrain (Deinterlace)

<!-- source: EN PDF p6; unit 9 -->

### 1.2 Cadre du système {#12-system-framework}

<!-- source: EN PDF p6; unit 10 -->

Le diagramme hiérarchique de la plate-forme MPP dans l'architecture système est présenté ci-dessous:

<!-- source: EN PDF p7; unit 11 -->

![Figure technique originale, anglais PDF page 7](/docs/rockchip-mpp/assets/en-p007-figure-01.webp)

<!-- source: EN PDF p7; unit 12 -->

Figure 1 Cadre du système PPM

<!-- source: EN PDF p7; unit 13 -->

Couche matérielle

<!-- source: EN PDF p7; unit 14 -->

La couche matérielle est le module d'accélérateur de matériel de codage et de décodage vidéo basé sur la plate-forme Rockchip, y compris vdpu, vepu, rkvdec, rkvenc et d'autres types d'accélérateurs matériels différents avec différentes fonctions.

<!-- source: EN PDF p7; unit 15 -->

Couche du pilote de noyau

<!-- source: EN PDF p7; unit 16 -->

Le pilote matériel de codec du noyau Linux contient le pilote de périphérique et le module MMU, mémoire, horloge, gestion de l'alimentation. Les plateformes prises en charge sont principalement Linux version 3.10, 4.4, 4.19, 5.10 et 6.1. Les bibliothèques MPP dépendent des pilotes du noyau.

<!-- source: EN PDF p7; unit 17 -->

Couche MPP

<!-- source: EN PDF p7; unit 18 -->

La couche MPP de l'espace utilisateur protège les différences entre les différents systèmes d'exploitation et les différentes plateformes de puces, et fournit une interface MPI unifiée pour les utilisateurs supérieurs. La couche MPP comprend le module MPI, le module OSAL, le module HAL, le décodeur vidéo / encodeur vidéo et le module de traitement vidéo.

<!-- source: EN PDF p7; unit 19 -->

Couche du système d'exploitation

<!-- source: EN PDF p7; unit 20 -->

Plates-formes d'exploitation de l'espace utilisateur MPP, distributions Linux telles que Android et Debian

<!-- source: EN PDF p7; unit 21 -->

Couche d'application

<!-- source: EN PDF p7; unit 22 -->

La couche MPP peut s'adapter à divers middlewares par MPI, tels que OpenMax, ffmpeg et gstreamer, ou être directement appelé par l'application supérieure des clients.

<!-- source: EN PDF p8; unit 23 -->

### 1.3 Plateforme supportée {#13-supported-platform}

<!-- source: EN PDF p8; unit 24 -->

#### 1.3.1 Plateforme logicielle {#131-software-platform}

<!-- source: EN PDF p8; unit 25 -->

MPP prend en charge l'exécution sur différentes versions des plateformes Android et des plates-formes Linux pures.

<!-- source: EN PDF p8; unit 26 -->

Il prend en charge les noyaux Linux Rockchip 3.10, 4.4, 4.19 et 5.10 avec le pilote de périphérique vcodec_service et la configuration DTS correspondante comme exigence.

<!-- source: EN PDF p8; unit 27 -->

#### 1.3.2 Plateforme matérielle {#132-hardware-platform}

<!-- source: EN PDF p8; unit 28 -->

Supporter différentes séries de plateformes de puces principales Rockchip:

<!-- source: EN PDF p8; unit 29 -->

Série RK3288, série RK3368, série RK3399, série RK3588

<!-- source: EN PDF p8; unit 30 -->

Série RK30xx, série RK312x, série RK322x, série RK332x

<!-- source: EN PDF p8; unit 31 -->

Série RV1109/ RV1126(Note: RV1107/RV1108 ne sera plus supportée progressivement)

<!-- source: EN PDF p8; unit 32 -->

### 1.4 Fonction supportée {#14-supported-function}

<!-- source: EN PDF p8; unit 33 -->

Il y a beaucoup de grandes différences lorsque la fonction d'encodage et de décodage de MPP est en cours sur les différentes plateformes de puces. Veuillez vous référer au Benchmark Multimedia de la puce correspondante.

<!-- source: EN PDF p8; unit 34 -->

### 1.5 Attentions {#15-attentions}

<!-- source: EN PDF p8; unit 35 -->

Si vous voulez comprendre rapidement l'utilisation et la démo MPP, veuillez consulter le chapitre 4 de l'instruction de démonstration MPP.

<!-- source: EN PDF p8; unit 36 -->

Si vous souhaitez compiler et utiliser le code MPP rapidement, veuillez consulter le chapitre 5 compilation et utiliser la bibliothèque MPP Pour plus de détails sur le concept et le principe de conception MPP, veuillez consulter readme.txt dans le répertoire racine du code MPP, les documents txt dans le répertoire doc et les annotations des fichiers d'en-tête.

<!-- source: EN PDF p8; unit 37 -->

## 2\. Instructions de conception d'interface {#2-interface-design-instruction}

<!-- source: EN PDF p8; unit 38 -->

Le présent chapitre décrit la structure des données qui sont directement exposées aux utilisateurs dans le processus d'utilisation du PMP et l'instruction d'utilisation des structures de données.

<!-- source: EN PDF p8; unit 39 -->

Parce que le codage vidéo, le décodage et le traitement vidéo doivent traiter un grand nombre d'interactions de données, y compris des données bitstream, des données d'image et des données mémoire, et aussi traiter des relations entre l'application supérieure et le pilote du noyau MPP conçu interface MPI pour l'interaction avec la couche supérieure. Ce chapitre explique la structure des données utilisée dans l'interface et le principe de conception des MPI.

<!-- source: EN PDF p9; unit 40 -->

### 2.1 Aperçu de la structure de l'interface {#21-interface-structure-overview}

<!-- source: EN PDF p9; unit 41 -->

La figure suivante montre les principales structures de données utilisées par l'interface MPI:

<!-- source: EN PDF p9; unit 42 -->

![Figure technique originale, anglais PDF page 9](/docs/rockchip-mpp/assets/en-p009-figure-01.webp)

<!-- source: EN PDF p9; unit 43 -->

Figure 2 Structure des données utilisées dans l'interface MPI

<!-- source: EN PDF p9; unit 44 -->

MppMem est l'encapsulation de la mémoire malloc dans la bibliothèque C.

<!-- source: EN PDF p9; unit 45 -->

MppBuffer est l'encapsulation de la mémoire dmabuf pour le matériel.

<!-- source: EN PDF p9; unit 46 -->

MppPacket est une encapsulation de tampon unidimensionnelle, qui peut être générée à partir de MppMem et MapBuffer. Il est principalement utilisé pour représenter les données bitstream.

<!-- source: EN PDF p9; unit 47 -->

MppFrame est une encapsulation de données de cadre bidimensionnelle, qui peut être générée à partir de MppMem et MapBuffer. Il est principalement utilisé pour représenter des données d'image.

<!-- source: EN PDF p9; unit 48 -->

En utilisant MppPacket et MapFrame, l'encodage et le décodage vidéo peuvent être réalisés simplement et efficacement.

<!-- source: EN PDF p9; unit 49 -->

En prenant le décodage vidéo par exemple, bitstream at entry side assigne l'adresse et la taille à MppPacket. Entrée par l'interface put_packet, puis obtenir l'image d'entrée MppFrame via l'interface get_frame au côté sortie. Il complète le processus de décodage vidéo le plus simple.

<!-- source: EN PDF p10; unit 50 -->

![Figure technique originale, anglais PDF page 10](/docs/rockchip-mpp/assets/en-p010-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
Input thread:

Allocate input stream memory;
Initialize MppPacket pkt;

While (!EOF) {
    Read file to pkt;
    Setup pkt valid length;
    Setup pkt EOS flag;

RESEND_PKT:
    ret = decode_put_packet(pkt);
    IF (ret == NOT_OK)
        Wait and goto RESEND_PKT;
}
Deinitialize pkt;
Release input stream memory;

Output thread:

MppFrame frm;

While (!EOS) {
    ret = decode_get_frame(&frm);
    IF (ret == OK && frm != NULL) {
        Write frm to file or display frm;
        Read EOS flag from frm;
        Release frm;
    }
}
```

<!-- source: EN PDF p10; unit 51 -->

Figure 3 Utiliser une interface simple pour réaliser le décodage vidéo

<!-- source: EN PDF p10; unit 52 -->

MppMeta et MPTask sont des interfaces de combinaison avancées pour les tâches d'entrée et de sortie qui peuvent supporter des modes d'utilisation complexes tels que les modes d'entrée et de sortie spécifiés. Il est utilisé occasionnellement.

<!-- source: EN PDF p10; unit 53 -->

Note : Les structures de données d'interface ci-dessus sont toutes référencées en utilisant la poignée de vide* afin de faciliter l'extension et la compatibilité vers l'avant. Les membres mentionnés dans ce paragraphe sont accessibles via des interfaces telles que mpp_xxx_set/get_xxx.

<!-- source: EN PDF p10; unit 54 -->

### 2.2 Structure de mémoire (MppBuffer) {#22-memory-structuremppbuffer}

<!-- source: EN PDF p10; unit 55 -->

MppBuffer est principalement utilisé pour décrire les blocs de mémoire pour le matériel. Il fournit des fonctions telles que l'attribution et la libération de blocs de mémoire, le compteur de référence augmente et diminue. Jusqu'à présent, les alcoators ion/drm sont supportés. Plusieurs paramètres importants sont énumérés comme suit:

<!-- source: EN PDF p10; unit 56 -->

| Nom du paramètre | Type de paramètre | Descriptif |
| --- | --- | --- |
| ptr | vide * | Représente l'adresse virtuelle du bloc mémoire. |
| taille | size_t | Représente la taille du bloc mémoire. |
| fd | int | Représente le gestionnaire de fichier utilisateur de bloc mémoire. |

<!-- source: EN PDF p10; unit 57 -->

Dans le processus de décodage, le tampon décodé doit généralement être recyclé dans un bassin tampon fixe. Pour réaliser ce comportement, MPP définit MppBufferGroup basé sur MppBuffer. Il y a deux façons de les utiliser comme suit :

<!-- source: EN PDF p11; unit 58 -->

![Figure technique originale, anglais PDF page 11](/docs/rockchip-mpp/assets/en-p011-figure-01.webp)

<!-- source: EN PDF p11; unit 59 -->

Figure 4 Utilisation normale de MppBuffer

<!-- source: EN PDF p11; unit 60 -->

Le pseudo code de procédure est représenté comme suit:

<!-- source: EN PDF p11; unit 61 -->

![Figure technique originale, anglais PDF page 11](/docs/rockchip-mpp/assets/en-p011-figure-02.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
MppBuffer normal usage

MppBufferGroup group = NULL;

// Acquire buffer pool and limit buffer size and buffer count
mpp_buffer_group_get_internal(&group, type);
mpp_buffer_group_limit_config(group, size, count);

// Configure buffer pool to decoder, let decoder get buffer from
// buffer pool to decode.
mpi->control(dec, MPP_DEC_SET_EXT_BUF_GROUP, group);

// Start decoding process
while (!end_of_decoding) {
    {   // MPP decoder behave is within brackets.
        // MPP decoder uses buffer data.
        MppBuffer buffer_in_mpp_decoder;
        // Decoder get buffer from buffer pool internally.
        mpp_buffer_get(group, &buffer_in_mpp_decoder);
        // Decode image data to buffer.
        ...
    }
    mpi->decode_get_frame(&frame);
    // Output MppBuffer to external user
    MppBuffer buffer_of_user = mpp_frame_get_buffer(frame);
    // Process to image pixel data
    ......
    // User release reference of MppBuffer and MppFrame
    mpp_buffer_put(buffer_of_user);
    mpp_frame_deinit(frame);
}

// Release buffer pool
mpp_buffer_group_put(group);
```

<!-- source: EN PDF p12; unit 62 -->

Cette méthode peut mettre en œuvre la sortie de décoder à copie zéro dans le processus de décodage (le cadre de sortie du décodeur est le même que le cadre de référence utilisé dans le décodeur). Mais il n'est pas facile de mettre en place un écran à copie zéro (le cadre de sortie du décodeur peut ne pas être affiché directement sur le côté de l'affichage). En même temps, les utilisateurs sont tenus de connaître l'espace mémoire requis par le décodeur.

<!-- source: EN PDF p12; unit 63 -->

Une autre façon d'utiliser MppBufferGroup est de l'utiliser comme gestionnaire de tampons uniquement pour gérer les tampons importés externes. Son utilisation est indiquée comme suit:

<!-- source: EN PDF p12; unit 64 -->

![Figure technique originale, anglais PDF page 12](/docs/rockchip-mpp/assets/en-p012-figure-01.webp)

<!-- source: EN PDF p12; unit 65 -->

Figure 5 Utilisation des importations externes de MppBuffer

<!-- source: EN PDF p12; unit 66 -->

Le pseudo code de procédure est représenté comme suit:

<!-- source: EN PDF p13; unit 67 -->

![Figure technique originale, anglais PDF page 13](/docs/rockchip-mpp/assets/en-p013-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
MppBuffer usage of import external buffer (Zero-copy display)

MppBufferGroup group = NULL;
MppBufferInfo info[16];

// Acquire the buffer pool.
mpp_buffer_group_get_external(&group, type);

// import extern buffer to the buffer pool
mpp_buffer_commit(group, &info[0]);
mpp_buffer_commit(group, &info[1]);
...
...

// Configure buffer pool to decoder let decoder get buffer to
// decode from buffer pool
mpi->control(dec, MPP_DEC_SET_EXT_BUF_GROUP, group);

// Start decoding procedural.
while (!end_of_decoding) {
    {   // MPP decoder behave is within brackets.
        // MPP decoder uses buffer data.
        MppBuffer buffer_in_mpp_decoder;
        // Decoder get buffer from buffer pool internally.
        mpp_buffer_get(group, &buffer_in_mpp_decoder);
        // Decode image data to buffer.
        ...
    }
    mpi->decode_get_frame(&frame);
    // Output MppBuffer to external user
    MppBuffer buffer_of_user = mpp_frame_get_buffer(frame);
    // Process to image pixel data
    ......
    // User release reference of MppBuffer and MppFrame
    mpp_buffer_put(buffer_of_user);
    mpp_frame_deinit(frame);
}

// Release buffer pool
mpp_buffer_group_put(group);
```

<!-- source: EN PDF p13; unit 68 -->

Cette procédure permet au décodeur d'utiliser un tampon externe, s'adapter au middleware comme OpenMax/ffmpeg/ gstreamer, facile à adapter à l'application supérieure de l'utilisateur. Il est également facile d'implémenter l'affichage à copie zéro.

<!-- source: EN PDF p13; unit 69 -->

### 2.3 Structure des flux d'eau (MppPacket) {#23-bitstream-structurempppacket}

<!-- source: EN PDF p13; unit 70 -->

MppPacket est principalement utilisé pour décrire les informations connexes des données en flux binaire unidimensionnel, en particulier l'emplacement et la longueur des données valides. Plusieurs paramètres importants de MppPacket sont énumérés ci-dessous:

<!-- source: EN PDF p14; unit 71 -->

| Nom du paramètre | Type de paramètre | Descriptif |
| --- | --- | --- |
| données | vide * | Représente l'adresse de début de l'espace tampon. |
| taille | size_t | Représente la taille de l'espace tampon. |
| pos | vide * | Représente l'adresse de début des données valides dans l'espace tampon. |
| longueur | size_t | Représente la longueur des données valides dans l'espace tampon. Si la longueur passe à 0 après l'appel decode_put_packet, le flux de paquets est consommé. |

<!-- source: EN PDF p14; unit 72 -->

Leur relation est présentée ci-dessous :

<!-- source: EN PDF p14; unit 73 -->

![Figure technique originale, anglais PDF page 14](/docs/rockchip-mpp/assets/en-p014-figure-01.webp)

<!-- source: EN PDF p14; unit 74 -->

Figure 6 Description des paramètres importants de MppPacket

<!-- source: EN PDF p14; unit 75 -->

Les autres paramètres de configuration de MppPacket sont énumérés comme suit:

<!-- source: EN PDF p14; unit 76 -->

| Nom du paramètre | Type de paramètre | Descriptif |
| --- | --- | --- |
| pts | RK_U64 | Représente l'heure d'affichage (temps d'exposition) |
| DTS | RK_U64 | Représente le timbre de l'heure de décodage (Temps de décodage) |
| EOS | RK_U32 | Représente fin de la fenêtre de flux (Fin de la fenêtre) |
| tampon | MppBuffer | Représente MppBuffer associé à MppPacket |
| drapeau | RK_U32 | Représente les bits de drapeau utilisés dans le MPP, y compris le drapeau suivant : #define MPP_PACKET_FLAG_EOS (0x00000001) #define MPP_PACKET_FLAG_EXTRA_DATA (0x00000002) #define MPP_PACKET_FLAG_INTERNAL (0x00000004) #define MPP_PACKET_FLAG_INTRA (0x00000008) |

<!-- source: EN PDF p14; unit 77 -->

MppPacket, en tant que structure décrivant la mémoire unidimensionnelle, doit être initialisée en utilisant la mémoire attribuée ou la mémoire MppBuffer. Il y a plusieurs situations lors de la publication de MppPacket:

<!-- source: EN PDF p14; unit 78 -->

Si l'adresse malloc externe est configurée à MppPacket, la mémoire ne sera pas libérée. Comme indiqué dans l'exemple suivant.

<!-- source: EN PDF p15; unit 79 -->

![Figure technique originale, anglais PDF page 15](/docs/rockchip-mpp/assets/en-p015-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
void *data = malloc(size);
MppPacket pkt = NULL;

mpp_packet_init(&pkt, data, size);
mpp_packet_deinit(&pkt); // <<-- NOT release data

free(data);
```

<!-- source: EN PDF p15; unit 80 -->

Si le package Mpp est généré par copy_init, la mémoire attribuée pendant le processus de copie sera libérée après la fin de la copie. Comme indiqué dans l'exemple suivant.

<!-- source: EN PDF p15; unit 81 -->

![Figure technique originale, anglais PDF page 15](/docs/rockchip-mpp/assets/en-p015-figure-02.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
void *data = malloc(size);
MppPacket pkt = NULL;
MppPacket pkt_copy = NULL;

mpp_packet_init(&pkt, data, size);
mpp_packet_copy_init(&pkt_copy, pkt);

mpp_packet_deinit(&pkt); // <<-- NOT release data
mpp_packet_deinit(&pkt_copy); // <<-- release allocated memory

free(data);
```

<!-- source: EN PDF p15; unit 82 -->

Si MppPacket est généré à partir de MppBuffer, MppBuffer est référencé au moment de la création de MppPacket et déréférencené au moment de la publication de MppPacket.

<!-- source: EN PDF p15; unit 83 -->

![Figure technique originale, anglais PDF page 15](/docs/rockchip-mpp/assets/en-p015-figure-03.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
MppBuffer buffer;
MppPacket pkt = NULL;

mpp_buffer_get(NULL, &buffer, size);

mpp_packet_init_with_buffer(&pkt, buffer); // <<-- Auto increase reference

mpp_packet_deinit(&pkt); // <<-- Auto decrease reference
mpp_buffer_put(buffer);
```

<!-- source: EN PDF p15; unit 84 -->

### 2.4 Structure de l'image (MppFrame) {#24-image-structuremppframe}

<!-- source: EN PDF p15; unit 85 -->

Le MppFrame est principalement utilisé pour définir les informations connexes du tampon d'image bidimensionnel, l'emplacement et la longueur des données valides. Plusieurs paramètres importants du MppFrame sont énumérés ci-dessous:

<!-- source: EN PDF p16; unit 86 -->

| Nom du paramètre | Type de paramètre | Descriptif |
| --- | --- | --- |
| largeur | RK_U32 | Représente le nombre de pixels dans la direction horizontale, en unités de pixels. |
| hauteur | RK_U32 | Représente le nombre de pixels dans la direction verticale, en unités de pixels. |
| hor_stride | RK_U32 | Représente la distance entre deux rangées adjacentes dans le sens vertical, en unités d'octets. |
| ver_stride | RK_U32 | Représente le nombre d'espacement des lignes entre les composantes de l'image, en unités de 1. |

<!-- source: EN PDF p16; unit 87 -->

![Figure technique originale, anglais PDF page 16](/docs/rockchip-mpp/assets/en-p016-figure-01.webp)

<!-- source: EN PDF p16; unit 88 -->

Figure 7 Description des paramètres importants du cadre Mpp

<!-- source: EN PDF p16; unit 89 -->

Les autres paramètres de configuration de MppFrame sont énumérés ci-dessous:

<!-- source: EN PDF p17; unit 90 -->

| Nom du paramètre | Type de paramètre | Descriptif |
| --- | --- | --- |
| mode | RK_U32 | Représente les propriétés du champ image data frame : |
| pts | RK_U64 | Représente l'heure d'affichage de l'image (Présent Timbre) |
| DTS | RK_U64 | Représente le timbre de décodage d'image (décodage du timbre de temps) |
| EOS | RK_U32 | Représente le drapeau de fin de flux d'image (Fin de flux) |
| errinfo | RK_U32 | Représente le drapeau d'erreur d'image, s'il y a erreur de décodage dans l'image. |
| Déjeune | RK_U32 | Représente la marque de rejet de l'image. Si la relation de référence du décodage d'image ne satisfait pas à l'exigence, l'image du cadre sera marquée comme devant être supprimée et non affichée. |
| buf_size | size_t | Représente la taille du tampon que l'image doit attribuer, qui est lié au format de l'image et au format des données décodées. |
| info_change | RK_U32 | Si vrai, il représente que le MppFrame actuel est une structure descriptive pour marquer les changements dans l'information bitstream, indiquant des changements sur la largeur, la hauteur, la marche ou le format de l'image. Les raisons possibles pour info_change sont les suivantes : 1. Changement de la largeur et de la hauteur de la séquence d'image. 2. Le format de séquence d'image change, par exemple de 8 à 10 bits. Une fois que info_change est généré, le pool de mémoire utilisé par le décodeur doit être réaffecté. |

<!-- source: EN PDF p17; unit 91 -->

![Figure technique originale, anglais PDF page 17](/docs/rockchip-mpp/assets/en-p017-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
/*
 * bit definition for mode flag in MppFrame
 */
/* progressive frame */
#define MPP_FRAME_FLAG_FRAME          (0x00000000)
/* top field only */
#define MPP_FRAME_FLAG_TOP_FIELD      (0x00000001)
/* bottom field only */
#define MPP_FRAME_FLAG_BOT_FIELD      (0x00000002)
/* paired field */
#define MPP_FRAME_FLAG_PAIRED_FIELD   (MPP_FRAME_FLAG_TOP_FIELD|MPP_FRAME_FLAG_BOT_FIELD)
/* paired field with field order of top first */
#define MPP_FRAME_FLAG_TOP_FIRST      (0x00000004)
/* paired field with field order of bottom first */
#define MPP_FRAME_FLAG_BOT_FIRST      (0x00000008)
/* paired field with unknown field order (MBAFF) */
#define MPP_FRAME_FLAG_DEINTERLACED    (MPP_FRAME_FLAG_TOP_FIRST|MPP_FRAME_FLAG_BOT_FIRST)
#define MPP_FRAME_FLAG_FIELD_ORDER_MASK (0x0000000C)
// for multi-view stream
#define MPP_FRAME_FLAG_VIEW_ID_MASK   (0x000000f0)
```

<!-- source: EN PDF p18; unit 92 -->

| Nom du paramètre | Type de paramètre | Descriptif |
| --- | --- | --- |
| FMt | MppFrameFormat | Représente l'espace de couleur d'image et l'arrangement de mémoire: |
| color_range | MppFrameColorRange | Représente la plage d'espace de couleur des données d'image: YUV gamme complète:0 ~ 255 (8bit) YUV gamme limite:16 ~ 235 (8bit) |
| tampon | MppBuffer | Représente le MppBuffer correspondant au MppFrame. |

<!-- source: EN PDF p18; unit 93 -->

![Figure technique originale, anglais PDF page 18](/docs/rockchip-mpp/assets/en-p018-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
typedef enum {
    MPP_FMT_YUV420SP       = MPP_FRAME_FMT_YUV,       /* YYYY... UV... (NV12)    */
    /*
     * A rockchip specific pixel format, without gap between pixel against
     * the P010_10LE/P010_10BE
     */
    MPP_FMT_YUV420SP_10BIT,
    MPP_FMT_YUV422SP,                                 /* YYYY... UVUV... (NV24)  */
    MPP_FMT_YUV422SP_10BIT,                            ///< Not part of ABI
    MPP_FMT_YUV420P,                                  /* YYYY... U...V... (I420) */
    MPP_FMT_YUV420SP_VU,                               /* YYYY... VUVUVU... (NV21) */
    MPP_FMT_YUV422P,                                  /* YYYY... UU...VV... (422P) */
    MPP_FMT_YUV422SP_VU,                               /* YYYY... VUVUVU... (NV42) */
    MPP_FMT_YUV422_YUYV,                               /* YUYVYUYV... (YUY2)      */
    MPP_FMT_YUV422_UYVY,                               /* UYVYUYVY... (UYVY)      */
    MPP_FMT_YUV400SP,                                  /* YYYY...                 */
    MPP_FMT_YUV440SP,                                  /* YYYY... UVUV...         */
    MPP_FMT_YUV411SP,                                  /* YYYY... UV...           */
    MPP_FMT_YUV444SP,                                  /* YYYY... UVUVUVUV...     */
    MPP_FMT_YUV_BUTT,
    MPP_FMT_RGB565        = MPP_FRAME_FMT_RGB,         /* 16-bit RGB              */
    MPP_FMT_BGR565,                                    /* 16-bit RGB              */
    MPP_FMT_RGB555,                                    /* 15-bit RGB              */
    MPP_FMT_BGR555,                                    /* 15-bit RGB              */
    MPP_FMT_RGB444,                                    /* 12-bit RGB              */
    MPP_FMT_BGR444,                                    /* 12-bit RGB              */
    MPP_FMT_RGB888,                                    /* 24-bit RGB              */
    MPP_FMT_BGR888,                                    /* 24-bit RGB              */
    MPP_FMT_RGB101010,                                 /* 30-bit RGB              */
    MPP_FMT_BGR101010,                                 /* 30-bit RGB              */
    MPP_FMT_ARGB8888,                                  /* 32-bit RGB              */
    MPP_FMT_ABGR8888,                                  /* 32-bit RGB              */
    MPP_FMT_RGB_BUTT,
    /* similar to I420, but Pixels are grouped in macroblocks of 8x4 size */
    MPP_FMT_YUV420_8Z4    = MPP_FRAME_FMT_COMPLEX,
    /* The end of these formats have a complex layout */
    MPP_FMT_COMPLEX_BUTT,
    MPP_FMT_BUTT         = MPP_FMT_COMPLEX_BUTT,
} ? end MppFrameFormat ? MppFrameFormat;
```

<!-- source: EN PDF p18; unit 94 -->

![Figure technique originale, anglais PDF page 18](/docs/rockchip-mpp/assets/en-p018-figure-02.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
/*
 * MPEG vs JPEG YUV range.
 */
typedef enum {
    MPP_FRAME_RANGE_UNSPECIFIED = 0,
    MPP_FRAME_RANGE_MPEG        = 1,    ///< the normal 219*2^(n-8) "MPEG" YUV ranges
    MPP_FRAME_RANGE_JPEG        = 2,    ///< the normal     2^n-1   "JPEG" YUV ranges
    MPP_FRAME_RANGE_NB,                ///< Not part of ABI
} MppFrameColorRange;
```

<!-- source: EN PDF p18; unit 95 -->

Pour le décodeur, le MppFrame est sa structure d'information de sortie. Les informations décodées (y compris les données pixel, pts, informations d'erreur et autres informations connexes) du bitstream doivent être portées à l'appelant dans la structure MppFrame. Les drapeaux PTS / DTS et EOS dans le MppFrame sont hérités de l'entrée correspondante MppPacket.

<!-- source: EN PDF p18; unit 96 -->

Pendant ce temps, une fois la résolution du flux d'entrée modifiée, le drapeau info_change dans MppFrame sera défini et l'événement info_change sera notifié à l'utilisateur qui est tenu de modifier le pool tampon.

<!-- source: EN PDF p18; unit 97 -->

### 2.5 Structure avancée des tâches (MppTask) {#25-advanced-task-structure-mpptask}

<!-- source: EN PDF p18; unit 98 -->

Lorsque l'interface entre MppPacket et MppFrame ne peut pas satisfaire aux exigences de l'utilisateur, il est nécessaire d'utiliser MppTask comme conteneur de données pour répondre aux exigences d'entrée et de sortie plus complexes. MppTask doit être utilisé conjointement avec l'interface pol/dequeuer/enqueue. Par rapport aux interfaces simples de processus telles que put_packet/get_frame, MppTask a un processus complexe et une faible efficacité, ce qui est le coût de satisfaire des exigences complexes.

<!-- source: EN PDF p19; unit 99 -->

![Figure technique originale, anglais PDF page 19](/docs/rockchip-mpp/assets/en-p019-figure-01.webp)

<!-- source: EN PDF p19; unit 100 -->

Figure 8 Utiliser MppTask pour l'entrée et la sortie

<!-- source: EN PDF p19; unit 101 -->

MppTask est une structure qui peut être étendue par la valeur de mot-clé (MppMetaKey) et supporte les exigences complexes de haut niveau en étendant les types de données supportés. Différentes données de mot-clé dans MppTask peuvent être consultées à l'aide de l'interface de la série mpp_task_meta_set/get_xxx.

<!-- source: EN PDF p19; unit 102 -->

![Figure technique originale, anglais PDF page 19](/docs/rockchip-mpp/assets/en-p019-figure-02.webp)

<!-- source: EN PDF p19; unit 103 -->

Figure 9 Types de données et types de mots clés pris en charge par MppTask

<!-- source: EN PDF p19; unit 104 -->

Dans l'utilisation pratique, nous devons obtenir MppTask du port d'entrée de MPP par l'interface de la commande. Configurer les données à MppTask via l'interface de série mpp_task_meta_set_xxx, puis en faire une demande à MPP pour le traitement. Le flux de travail du port de sortie de MPP est similaire. Mais il faut remplacer les interfaces série de mpp_task_meta_set_xxx par les interfaces série de mpp_task_meta_get_xxx pour obtenir des données de MppTask.

<!-- source: EN PDF p19; unit 105 -->

Actuellement, l'interface encodeur et l'interface de décodage MJPEG sont mises en œuvre avec MppTask.

<!-- source: EN PDF p20; unit 106 -->

### 2.6 Structure du contexte d'instance(MppCtx) {#26-instance-context-structuremppctx}

<!-- source: EN PDF p20; unit 107 -->

MppCtx est la poignée de contexte d'instance MPP fournie à l'utilisateur en tant que décodeur ou encodeur. L'utilisateur peut créer l'instance MppCtx et la structure MppApi par la fonction mpp_create, initialiser le type d'encodage ou de décodage et le format par la fonction mpp_init, puis accéder au contexte par la fonction decode_xxx/encode_xx ou par la fonction poll/dequeuer/enqueue. Enfin détruire par la fonction mpp_destroy à la fin de l'utilisation.

<!-- source: EN PDF p20; unit 108 -->

![Figure technique originale, anglais PDF page 20](/docs/rockchip-mpp/assets/en-p020-figure-01.webp)

<!-- source: EN PDF p20; unit 109 -->

Figure 10 Processus d'utilisation de MppCtx

<!-- source: EN PDF p20; unit 110 -->

### 2.7 Structure de l'API MppApi(MPI) {#27-api-structure-mppapimpi}

<!-- source: EN PDF p20; unit 111 -->

La structure MppApi encapsule l'API de MPP. L'utilisateur implémente la fonction de codec vidéo en utilisant le pointeur de fonction fourni dans la structure MppApi. La structure est présentée ci-après:

<!-- source: EN PDF p21; unit 112 -->

| Nom du paramètre | Type de paramètre | Descriptif |
| --- | --- | --- |
| taille | RK_U32 | Taille de la structure MppApi |
| version | RK_U32 | Version de structure MppApi |
| décodage | Pointeur de fonction | MPP_RET (*decode)(MppCtx ctx, MppPacket package, MppFrame *frame) Interface de décodage vidéo, entrée et sortie en même temps, utilisée seule. contexte d'instance ctx:MPP. paquet:Input bitstream frame:output image return value:0 is normal and non-zero is error code. |
| decode_put_packet | Pointeur de fonction | MPP_RET (*decode_put_packet)(MppCtx ctx, paquet MppPacket) Interface d'entrée de décodage vidéo, utilisée en conjonction avec decode_get_frame. ctx :Contexte d'instance MPP. paquet :Input bitstream retour valeur :0 est normale, indiquant que le flux a été traité par MPP; non-zéro est une erreur, et le flux n'a pas été traité, donc le flux doit être ressenti. |
| decode_get_frame | Pointeur de fonction | MPP_RET (*decode_get_frame)(MppCtx ctx, MppFrame *frame) Interface de sortie de décodage vidéo, utilisée en conjonction avec decode_put_packet. ctx :Contexte d'instance MPP. frame :output image return value :0 is normal, indiquant que l'acquisition du processus de sortie est normale, nous devons déterminer s'il y a une valeur du pointeur d'image ; non-zéro est le code d'erreur. |
| encode | Pointeur de fonction | MPP_RET (*encode)(MppCtx ctx, MppFrame frame, MppPacket *packet) Interface d'encodage vidéo, entrée et sortie en même temps, utilisée séparément. ctx :Contexte d'instance MPP. frame :input image package :output bitstream retour valeur:0 est normale, non-zéro est le code d'erreur. |
| encode_put_frame | Pointeur de fonction | MPP_RET (*encode_put_frame)(MppCtx ctx, MppFrame frame) Interface d'entrée encodage vidéo, utilisée en conjonction avec encode_get_packet. ctx :Contexte d'instance MPP. frame :input image return value :0 is normal and non-zero is error code. |

<!-- source: EN PDF p22; unit 113 -->

| Nom du paramètre | Type de paramètre | Descriptif |
| --- | --- | --- |
| encode_get_packet | Pointeur de fonction | MPP_RET (*encode_get_packet)(MppCtx ctx, MppPacket *packet) Interface de sortie encodable vidéo, utilisée en conjonction avec encode_put_frame. ctx :Contexte d'instance MPP. paquet :output bitstream retour valeur :0 est normale, non-zéro est le code d'erreur. |
| sondage | Pointeur de fonction | MPP_RET (*polll)(MppCtx ctx, MppPortType, MppPolType timeout) Interface de requête de port, utilisée pour vérifier si le port a des données disponibles pour la suite. ctx :Contexte d'instance MPP. type :Les types de port sont divisés en port d'entrée et port de sortie. timeout :Paramètre de désactivation de la demande, -1 bloque la requête, 0 ne bloque pas la requête, et la valeur positive est millisecondes de timeout. retour valeur :0 est normal, les données peuvent être récupérées, non-zéro est le code d'erreur. |
| Demande | Pointeur de fonction | MPP_RET (*dequeue)(MppCtx ctx, MppPortType, MppTask *task) L'interface de la tâche port est utilisée pour débrancher la structure MppTask du port. ctx :Contexte d'instance MPP. type :Les types de port sont divisés en port d'entrée et port de sortie. tâche :MppTask valeur de retour :0 est normal, non-zéro est le code d'erreur. |
| demande | Pointeur de fonction | MPP_RET (*enqueue)( MppCtx ctx, MppPortType, MppTask task) L'interface de port enqueue est utilisée pour alimenter le port dans la structure MppTask. ctx :MPP instance context. type :Les types de port sont divisés en port d'entrée et port de sortie. tâche :MppTask retour valeur:0 est normale, non-zéro est le code d'erreur. |
| réinitialiser | Pointeur de fonction | MPP_RET (*reset)(MppCtx ctx) L'interface de réinitialisation est utilisée pour réinitialiser l'état interne de MppCtx et l'a configuré à l'état initialisé disponible. REMARQUE : l'interface de réinitialisation est une interface synchrone bloquée. ctx :MPP instance context. return value :0 is normal, non-zero is error code. |

<!-- source: EN PDF p23; unit 114 -->

| Nom du paramètre | Type de paramètre | Descriptif |
| --- | --- | --- |
| contrôle | Pointeur de fonction | MPP_RET (*control)(MppCtx ctx, MpiCmd cmd, MppParam param) Interface de contrôle, une interface pour les opérations de contrôle supplémentaires aux instances MPP. ctx :Contexte d'instance MPP. cmd :Id de commande Mpi, représentant différents types de commandes de contrôle. param :Le paramètre de commande Mpi représente le paramètre supplémentaire de la commande de contrôle. |

<!-- source: EN PDF p23; unit 115 -->

## 3\. Instructions d'interface MPI {#3-mpi-interface-instructions}

<!-- source: EN PDF p23; unit 116 -->

Ce chapitre décrit le processus spécifique pour l'utilisation de l'interface MPI et quelques considérations sur l'utilisation. MPI (Media Process Interface) est l'interface fournie par MPP pour l'utilisateur. Il fournit des fonctions d'encodage et de décodage du matériel, ainsi que certaines fonctions connexes nécessaires. MPI est fourni aux utilisateurs par l'intermédiaire du pointeur de fonction dans la structure C. Les utilisateurs peuvent utiliser la structure de contexte MppCtx et MPI structure d'interface MppApi pour mettre en œuvre le décodeur et la fonction encodeur.

<!-- source: EN PDF p23; unit 117 -->

![Figure technique originale, anglais PDF page 23](/docs/rockchip-mpp/assets/en-p023-figure-01.webp)

<!-- source: EN PDF p23; unit 118 -->

Plage d'interfaces MPI de la figure 11

<!-- source: EN PDF p24; unit 119 -->

Comme le montre la figure ci-dessus mpp_create, mpp_init et mpp_destroy sont les interfaces de MppCtx en exploitation. L'interface mpp_create obtient également la structure d'interface MPI MppApi. Le processus réel d'encodage et de décodage est réalisé en appelant le pointeur de fonction dans la structure MppApi, c'est-à-dire la partie dans la case rouge de la figure ci-dessus. Les appels de fonction dans les boîtes rouges sont divisés en interface de processus de codec put/get_packet/frame et interfaces de contrôle et de réinitialisation connexes. La description de l'interface de codec est montrée ci-dessous, et ensuite quelques points clés dans le travail du codec sont expliqués.

<!-- source: EN PDF p24; unit 120 -->

### 3.1 Interface de flux de données de décoder {#31-decoder-data-flow-interface}

<!-- source: EN PDF p24; unit 121 -->

L'interface de décodeur fournit à l'utilisateur la fonction de flux d'entrée et d'image de sortie. Les fonctions d'interface sont la fonction decode_put_packet, la fonction decode_get_frame et la fonction de décodage dans la structure MppApi. Cet ensemble de fonctions fournit la prise en charge la plus simple du décodage.

<!-- source: EN PDF p24; unit 122 -->

#### 3.1.1 decode_put_packet {#311-decode_put_packet}

<!-- source: EN PDF p24; unit 123 -->

| Définition de l'interface | MPP_RET decode_put_packet(MppCtx ctx, paquet MppPacket) |
| --- | --- |
| Paramètres d'entrée | ctx:MPP instance de décoder,paquet:Données de flux de bits à saisir |
| Paramètres de retour | Code d'erreur d'exécution |
| Fonction | Paquet de données de flux d'entrée vers l'instance de décodeur MPP ctx. |

<!-- source: EN PDF p24; unit 124 -->

##### 3.1.1.1 Forme du flux de saisie {#3111-the-form-of-input-bit-stream}

<!-- source: EN PDF p24; unit 125 -->

L'entrée de MPP est un flux brut sans information encapsulée. Il existe deux formes d'entrée de flux brut:

<!-- source: EN PDF p24; unit 126 -->

1\. Données de la trame entière

<!-- source: EN PDF p24; unit 127 -->

Les données d'entrée ont été segmentées par frame, c'est-à-dire que chaque paquet de données MppPacket entrée à la fonction decode_put_packet contient déjà un seul et même cadre complet. Dans ce cas, MPP peut traiter directement le flux par paquet, qui est l'opération par défaut de MPP.

<!-- source: EN PDF p24; unit 128 -->

2\. Données de trame cassées

<!-- source: EN PDF p24; unit 129 -->

Les données d'entrée sont segmentées par longueur, et ensuite il ne peut pas juger si un paquet de données MppPacket est seulement un cadre complet ou non. MPP a besoin d'une opération de segmentation de cadre en interne. MPP peut également prendre en charge ces données d'image cassées. Mais il doit définir le drapeau need_split via la commande MPP_DEC_SET_PARSER_SPLIT_MODE de l'interface de contrôle avant mpp_init.

<!-- source: EN PDF p24; unit 130 -->

![Figure technique originale, anglais PDF page 24](/docs/rockchip-mpp/assets/en-p024-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
// NOTE: decoder split mode need to be set before init
RK_U32 need_split = 1;
mpi_cmd = MPP_DEC_SET_PARSER_SPLIT_MODE;
param = &need_split;
ret = mpi->control(ctx, mpi_cmd, param);
if (MPP_OK != ret) {
    mpp_err("mpi->control failed\n");
    goto MPP_TEST_OUT;
}
```

<!-- source: EN PDF p25; unit 131 -->

De cette façon, le MppPacket avec des données de cadre cassées qui entrent par decode_put_packet sera segmenté image par image à l'intérieur de MPP et traité de la même manière que les données de cadre entier.

<!-- source: EN PDF p25; unit 132 -->

Si ces deux situations sont mélangées, il y aura une erreur de décodage bitstream générée.

<!-- source: EN PDF p25; unit 133 -->

Le processus de données en trame entière est plus efficace, mais il doit être analysé et segmenté avant l'entrée. Le processus de données en trame cassée est simple à utiliser, mais son efficacité sera affectée.

<!-- source: EN PDF p25; unit 134 -->

Dans le cas de test mpi_dec_test, le mode par défaut est le mode image cassé. Dans Rockchip Android SDK, le mode image entier est utilisé. Les utilisateurs peuvent choisir selon leurs scénarios d'application et conditions de plate-forme.

<!-- source: EN PDF p25; unit 135 -->

##### 3.1.1.2 Consommation de flux de bits d'entrée {#3112-consumption-of-input-bit-stream}

<!-- source: EN PDF p25; unit 136 -->

La longueur de données valide de l'entrée MppPacket est -Length. Après l'entrée decode_put_packet, si le flux d'entrée est consommé avec succès, la valeur de retour de fonction est zéro (MPP_OK), et la longueur de MppPacket est effacée à zéro. Si le flux d'entrée n'a pas été traité, un code d'erreur non nul est retourné, et la longueur de MppPacket reste inchangée.

<!-- source: EN PDF p25; unit 137 -->

##### 3.1.1.3 Mode de fonctionnement de l'appel de fonction {#3113-working-mode-of-function-call}

<!-- source: EN PDF p25; unit 138 -->

La fonction decode_put_packet est d'entrer le bitstream brut dans l'instance MPP, mais dans certains cas l'instance MPP ne peut pas recevoir plus de données. À ce moment decode_put_packet fonctionne en mode non-bloquant et il retournera le code d'erreur directement. L'utilisateur obtient les codes d'erreur retournés et attend un certain temps, puis renvoye les données du flux pour éviter des frais supplémentaires.

<!-- source: EN PDF p25; unit 139 -->

##### 3.1.1.4 Nombre de paquets tampons maximums {#3114-the-number-of-maximum-buffered-packets}

<!-- source: EN PDF p25; unit 140 -->

Par défaut, l'instance MPP peut recevoir quatre paquets de flux d'entrée dans la file d'attente de traitement. Si le flux d'entrée est envoyé trop rapidement, un code d'erreur sera signalé et l'utilisateur devra attendre un moment et le renvoyer.

<!-- source: EN PDF p25; unit 141 -->

#### 3.1.2 decode_get_frame {#312-decode_get_frame}

<!-- source: EN PDF p25; unit 142 -->

| Définition de l'interface | MPP_RET decode_get_frame(MppCtx ctx, MppFrame *frame) |
| --- | --- |
| Paramètres d'entrée | ctx :MPP Cadre d'instance de décoder :Un pointeur pour obtenir des instances MppFrame. |
| Paramètres de retour | Code d'erreur d'exécution |
| fonction | Obtenez des informations de description de cadre de cadre décodé à partir de l'instance de décodeur MPP ctx. |

<!-- source: EN PDF p25; unit 143 -->

L'image décodée par MPP est décrite par la structure de MppFrame. La structure de MppFrame est également le canal pour l'instance de décodeur MPP pour afficher des informations. Les informations d'erreur de l'image et le changement d'info sont également sorties avec la structure de MppFrame.

<!-- source: EN PDF p26; unit 144 -->

Informations d'erreur de l'image de sortie

<!-- source: EN PDF p26; unit 145 -->

L'information d'erreur de l'image est errinfo, ce qui indique s'il y a une erreur dans le processus de décodage de cette image. Si errInfo n'est pas zéro, cela signifie qu'une erreur s'est produite lors du décodage du bitstream correspondant. L'image contient une erreur peut être supprimée.

<!-- source: EN PDF p26; unit 146 -->

Espace requis pour le décodage de l'image

<!-- source: EN PDF p26; unit 147 -->

Lors du décodage de l'image, le décodeur doit obtenir la mémoire des données pixel de l'image en sortie. L'utilisateur doit fournir un tampon avec la taille appropriée pour le décodeur. La taille de l'espace requise sera calculée en décodeur MPP selon différentes plateformes de puces et différents formats vidéo. L'espace de mémoire requis sera fourni à l'utilisateur par la variable membre buf_size de MppFrame. Les utilisateurs doivent attribuer la mémoire selon la valeur buf_size pour répondre à la demande de décodeur.

<!-- source: EN PDF p26; unit 148 -->

Changement de l'information sur l'image de sortie (changement d'information)

<!-- source: EN PDF p26; unit 149 -->

Lorsque les informations telles que la largeur, la hauteur, le format et la profondeur de bits pixel du bitstream sont changées, le décodeur sera signalé à l'utilisateur. L'utilisateur est tenu de mettre à jour le pool de mémoire utilisé par décodeur en mettant à jour le nouveau tampon mémoire du décodeur. Ceci implique le décodage de la procédure d'allocation et d'utilisation de la mémoire, qui sont décrits dans 3..2 Attribution de mémoire d'image et Mode interactif.

<!-- source: EN PDF p26; unit 150 -->

#### 3.1.3 décodeur {#313-decode}

<!-- source: EN PDF p26; unit 151 -->

La fonction de décodage est une combinaison de données decode_put_packet et decode_get_frame, fournissant à l'utilisateur un appel composite de deux fonctions. Sa logique interne est :

<!-- source: EN PDF p26; unit 152 -->

1\. Essayez d'acquérir une image de sortie;

<!-- source: EN PDF p26; unit 153 -->

2\. Si l'image de sortie est acquise avec succès, la fonction retournera;

<!-- source: EN PDF p26; unit 154 -->

3\. Si le bitstream a été envoyé avec succès, la fonction retournera;

<!-- source: EN PDF p26; unit 155 -->

4\. Envoyer le bitstream d'entrée;

<!-- source: EN PDF p26; unit 156 -->

5\. Vérifiez que le bitstream est envoyé avec succès ou non et retourne à l'étape 1;

<!-- source: EN PDF p26; unit 157 -->

Dans la vue utilisateur, la fonction de décodage essaie d'abord d'acquérir une image décodée. Si l'image décodée est obtenue, l'image décodée est retournée de préférence à l'appelant. S'il n'y a pas d'image décodée, le bitstream est envoyé, puis essayez à nouveau d'obtenir l'image décodée et de sortir.

<!-- source: EN PDF p26; unit 158 -->

### 3.2 Interface de contrôle du décoder {#32-decoder-control-interface}

<!-- source: EN PDF p26; unit 159 -->

#### 3.2.1 Contrôle {#321-control}

<!-- source: EN PDF p26; unit 160 -->

Le type d'énumération MpiCmd défini dans rk_mpi_cmd.h définit le mot de commande interface de contrôle.Les commandes de décodeur et de décodage sont indiquées comme suit :

<!-- source: EN PDF p27; unit 161 -->

![Figure technique originale, anglais PDF page 27](/docs/rockchip-mpp/assets/en-p027-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
MPP_DEC_CMD_BASE                 = CMD_MODULE_CODEC | CMD_CTX_ID_DEC,
MPP_DEC_SET_FRAME_INFO,          /* vpu api legacy control for buffer slot dimension init */
MPP_DEC_SET_EXT_BUF_GROUP,       /* IMPORTANT: set external buffer group to mpp decoder */
MPP_DEC_SET_INFO_CHANGE_READY,
MPP_DEC_SET_PRESENT_TIME_ORDER,  /* use input time order for output */
MPP_DEC_SET_PARSER_SPLIT_MODE,   /* Need to setup before init */
MPP_DEC_SET_PARSER_FAST_MODE,    /* Need to setup before init */
MPP_DEC_GET_STREAM_COUNT,
MPP_DEC_GET_VPUMEM_USED_COUNT,
MPP_DEC_SET_VC1_EXTRA_DATA,
MPP_DEC_SET_OUTPUT_FORMAT,
MPP_DEC_SET_DISABLE_ERROR,       /* When set it will disable sw/hw error (H.264 / H.265) */
MPP_DEC_SET_IMMEDIATE_OUT,
MPP_DEC_CMD_END,
```

<!-- source: EN PDF p27; unit 162 -->

MPP_DEC_SET_FRAME_INFO

<!-- source: EN PDF p27; unit 163 -->

Le paramètre de commande est MppFrame, qui est utilisé pour configurer les informations par défaut de largeur et de hauteur du décodeur. La structure MppFrame renvoyée va faire ressortir la taille du tampon d'image à attribuer du décodeur. Cette commande est habituellement appelée juste après mpp_init et avant decode_put_packet.

<!-- source: EN PDF p27; unit 164 -->

MPP_DEC_SET_EXT_BUF_GROUP

<!-- source: EN PDF p27; unit 165 -->

Le paramètre de commande est MppBufferGroup, qui est utilisé pour configurer le MppBufferGroup comme un pool tampon pour décoder. Cette commande est appelée à une position différente selon le mode d'attribution de la mémoire d'image.

<!-- source: EN PDF p27; unit 166 -->

MPP_DEC_SET_INFO_CHANGE_READY

<!-- source: EN PDF p27; unit 167 -->

Il n'y a pas de paramètre de commande pour cette commande. Il est utilisé pour marquer le MppBufferGroup du décodeur a terminé le traitement de réinitialisation de l'opération de changement d'info, et le décodeur peut continuer à décoder. Cette commande est appelée à une position différente selon le mode d'attribution de la mémoire d'image.

<!-- source: EN PDF p27; unit 168 -->

MPP_DEC_SET_PRESENT_TIME_ORDER

<!-- source: EN PDF p27; unit 169 -->

Le paramètre de commande est RK_U32*, qui est utilisé pour traiter la boîte de chronomètre spéciale bitstream.

<!-- source: EN PDF p27; unit 170 -->

MPP_DEC_SET_PARSER_SPLIT_MODE

<!-- source: EN PDF p27; unit 171 -->

Le paramètre de commande est RK_U32*, qui permet à l'analyseur de protocole dans le MPP de traiter la segmentation interne du cadre. Le mode d'entrée bitstream par défaut est le mode frame complet et suppose que l'entrée est segmentée par frame. Cette commande est appelée avant mpp_init.

<!-- source: EN PDF p27; unit 172 -->

MPP_DEC_SET_PARSER_FAST_MODE

<!-- source: EN PDF p27; unit 173 -->

Le paramètre de commande est RK_U32*, qui permet une analyse rapide du cadre dans MPP et améliore le parallélisme du matériel et du logiciel de décodeur. Cependant, l'effet secondaire est une certaine influence sur le drapeau de flux d'erreur, donc il est désactivé par défaut. Cette commande est appelée avant mpp_init.

<!-- source: EN PDF p27; unit 174 -->

MPP_DEC_GET_STREAM_COUT

<!-- source: EN PDF p27; unit 175 -->

Le paramètre de commande est RK_U32*. Il est appelé par des applications externes pour obtenir le nombre de paquets bitstream qui n'ont pas été traités. C'est une interface historique.

<!-- source: EN PDF p27; unit 176 -->

MPP_DEC_GET_VPUMEM_USED_COUT

<!-- source: EN PDF p27; unit 177 -->

Le paramètre de commande est RK_U32*. Il est appelé par des applications externes pour obtenir le nombre de MppBuffer utilisé par MPP. C'est une interface historique.

<!-- source: EN PDF p27; unit 178 -->

MPP_DEC_SET_VC1_EXTRA_DATA

<!-- source: EN PDF p27; unit 179 -->

Non encore mis en œuvre. C'est une interface historique.

<!-- source: EN PDF p27; unit 180 -->

MPP_DEC_SET_OUTPUT_FORMAT

<!-- source: EN PDF p28; unit 181 -->

Le paramètre de commande est MppFrameFormat. Il est appelé par des applications externes pour configurer le format d'image de sortie du décodeur JPEG. Il n'est pas utilisé par défaut.

<!-- source: EN PDF p28; unit 182 -->

MPP_DEC_SET_DISABLE_ERROR

<!-- source: EN PDF p28; unit 183 -->

Le paramètre commande est RK_U32*. Il est utilisé pour désactiver la gestion des erreurs du décodeur MPP. Une fois activé, le décodage MPP ignore le drapeau d'erreur du flux, affiche toutes les images décodables et ne marque aucune erreur dans la structure MppFrame de sortie. Cette commande est appelée avant decode_put_packet.

<!-- source: EN PDF p28; unit 184 -->

MPP_DEC_SET_IMMEDIATE_OUT

<!-- source: EN PDF p28; unit 185 -->

Le paramètre commande est RK_U32*. Il est utilisé pour activer le mode de sortie immédiate du décodeur H.264. Une fois activé, le décodeur H.264 ignore la discontinuité de séquence d'images causée par le nombre de l'image ou du nombre d'images, il suffit de sortir immédiatement l'image décodée en cours. Cette commande est appelée avant decode_put_packet.

<!-- source: EN PDF p28; unit 186 -->

MPP_DEC_SET_ENABLE_FAST_PLAY

<!-- source: EN PDF p28; unit 187 -->

Le paramètre de commande est FastPlayMode*. Il est utilisé pour activer le jeu rapide de H.264, sans attendre que dpb complet pour afficher le cadre. Si le cadre courant est décodé après le cadre I mais affiché avant le cadre I, la perte de cadre peut survenir. La commande est appelée avant decode_put_packet.

<!-- source: EN PDF p28; unit 188 -->

#### 3.2.2 Réinitialisation {#322-reset}

<!-- source: EN PDF p28; unit 189 -->

L'interface de réinitialisation est utilisée pour restaurer le décodeur dans l'état après une initialisation normale.

<!-- source: EN PDF p28; unit 190 -->

Lorsque l'utilisateur envoie le dernier paquet de MppPacket code stream, et place la marque EOS dans le décodeur, le décodeur entre dans l'état EOS après avoir traité le dernier paquet de données, et ne reçoit plus et traite plus le flux de code. Ce n'est qu'après la réinitialisation qu'il peut continuer à recevoir le nouveau flux de code.

<!-- source: EN PDF p28; unit 191 -->

### 3.3 Points clés de l'utilisation du décodeur {#33-key-points-on-decoder-usage}

<!-- source: EN PDF p28; unit 192 -->

Dans le processus d'utilisation du décodeur, il faut prêter attention à certains avis importants :

<!-- source: EN PDF p28; unit 193 -->

#### 3.3.1 Utilisation de la décoder simple/multifil {#331-decoder-singlemultithread-usage}

<!-- source: EN PDF p28; unit 194 -->

L'interface MPI du décodeur MPP est sans fil et peut être utilisée dans un environnement multifils. Le mode monofils est affiché dans la démo mpi_dec_test, et le mode multifils est affiché dans la démo mpi_dec_mt_test.

<!-- source: EN PDF p29; unit 195 -->

![Figure technique originale, anglais PDF page 29](/docs/rockchip-mpp/assets/en-p029-figure-01.webp)

<!-- source: EN PDF p29; unit 196 -->

![Figure technique originale, anglais PDF page 29](/docs/rockchip-mpp/assets/en-p029-figure-02.webp)

<!-- source: EN PDF p29; unit 197 -->

Figure 12 Utilisation de décodeurs à simple/multifil

<!-- source: EN PDF p29; unit 198 -->

#### 3.3.2 Affectation de la mémoire d'image et mode d'interaction utilisateur {#332-image-memory-allocation-and-user-interaction-mode}

<!-- source: EN PDF p29; unit 199 -->

Lorsque le décodeur décode l'image, il doit obtenir de l'espace mémoire pour écrire des données de pixel. Lorsque le décodage est terminé, l'espace mémoire doit être remis à l'utilisateur et remis au décodeur après que l'utilisateur a terminé son utilisation. Et tout l'espace Mémoire sera libéré quand le décodeur sera fermé. Dans cette procédure, l'interaction entre le décodeur et l'utilisateur peut être réalisée par copie zéro. Le décodeur MPP prend en charge trois modes d'attribution de mémoire et d'interaction utilisateur :

<!-- source: EN PDF p29; unit 200 -->

##### 3.3.2.1 Mode 1: Mode d'allocation interne pure {#3321-mode-1-pure-internal-allocation-mode}

<!-- source: EN PDF p29; unit 201 -->

La mémoire d'image est attribuée directement par le décodeur MPP. L'utilisateur obtient l'image de sortie du décodeur et la libère directement après utilisation.

<!-- source: EN PDF p30; unit 202 -->

![Figure technique originale, anglais PDF page 30](/docs/rockchip-mpp/assets/en-p030-figure-01.webp)

<!-- source: EN PDF p30; unit 203 -->

Figure 13 Schéma du mode d'attribution interne pur

<!-- source: EN PDF p30; unit 204 -->

De cette façon, l'utilisateur n'a pas besoin d'appeler la commande MPP_DEC_SET_EXT_BUF_GROUP de l'interface de contrôle du décodeur, et il suffit d'appeler directement la commande MPP_DEC_SET_INFO_CHANGE_READY de

<!-- source: EN PDF p30; unit 205 -->

l'interface de contrôle lorsque le décodeur signale le changement d'info. Le décodeur attribuera automatiquement la mémoire en interne et l'utilisateur doit libérer les données acquises de chaque image directement I.

<!-- source: EN PDF p30; unit 206 -->

![Figure technique originale, anglais PDF page 30](/docs/rockchip-mpp/assets/en-p030-figure-02.webp)

<!-- source: EN PDF p30; unit 207 -->

Figure 14 Débit de code de la mémoire d'image décodeur mode d'attribution interne pur

<!-- source: EN PDF p30; unit 208 -->

Avantages:

<!-- source: EN PDF p30; unit 209 -->

La procédure est simple. Une démo peut être configurée rapidement pour évaluer les performances du décodeur. Inconvénients:

<!-- source: EN PDF p30; unit 210 -->

1\. La mémoire est attribuée en interne du décodeur. Si la mémoire n'a pas été libérée lorsque le décodeur est détruit, il peut y avoir une fuite de mémoire ou un accident.

<!-- source: EN PDF p30; unit 211 -->

2\. Impossible de contrôler l'utilisation de la mémoire du décodeur. Le décodeur peut utiliser la mémoire sans restriction. Si le bitstream est entré rapidement et que l'utilisateur ne libère pas la mémoire d'image décodée dans le temps, le décodeur consommera rapidement toute la mémoire disponible.

<!-- source: EN PDF p30; unit 212 -->

3\. Pour obtenir l'affichage à copie zéro est difficile, parce que la mémoire est attribuée à partir du décodeur interne, et le système d'affichage de l'utilisateur peut ne pas être compatible.

<!-- source: EN PDF p30; unit 213 -->

##### 3.3.2.2 Mode 2: Mode d'allocation semi-interne {#3322-mode-2-semi-internal-allocation-mode}

<!-- source: EN PDF p30; unit 214 -->

Ce mode est le mode par défaut utilisé par la démo mpi_dec_test. L'utilisateur doit créer un groupe MppBuffer en fonction du buf_size du MppFrame retourné par le get_frame, et le configurer au décodeur via le MPP_DEC_SET_EXT_BUF_GROUP de l'interface de contrôle. Les utilisateurs peuvent limiter l'utilisation de la mémoire du décodeur via l'interface mpp_buffer_group_limit_config.

<!-- source: EN PDF p31; unit 215 -->

![Figure technique originale, anglais PDF page 31](/docs/rockchip-mpp/assets/en-p031-figure-01.webp)

<!-- source: EN PDF p31; unit 216 -->

Figure 15 Débit de travail du décodeur de mode d'attribution semi-interne

<!-- source: EN PDF p31; unit 217 -->

Avantages:

<!-- source: EN PDF p31; unit 218 -->

La procédure est simple, accessible, peut faire une certaine limitation sur l'utilisation de la mémoire. Inconvénients:

<!-- source: EN PDF p31; unit 219 -->

1\. La limitation de l'espace mémoire n'est pas précise. L'utilisation de la mémoire n'est pas fixée à 100% et fluctue.

<!-- source: EN PDF p31; unit 220 -->

2\. Il est également difficile d'obtenir un affichage de copie zéro

<!-- source: EN PDF p31; unit 221 -->

##### 3.3.2.3 Mode 3: Mode d'allocation externe pure {#3323-mode-3-pure-external-allocation-mode}

<!-- source: EN PDF p31; unit 222 -->

Dans ce décodeur de mode, il importe la poignée de fichier mémoire de l'allocateur externe (généralement dmabuf/ion/drm) de l'utilisateur en créant un mode externe vide MppBufferGroup. Sur la plate-forme Android, Mediaserver obtient la mémoire d'affichage de SurfaceFlinger par gralloc, commit la poignée de fichier obtenue par gralloc à MppBufferGroup, configure MppBufferGroup au décodeur à travers l'interface de contrôle MPP_DEC_SET_EXT_BUF_GROUP commande, et ensuite le décodeur MPP recyclera l'espace mémoire obtenu par gralloc

<!-- source: EN PDF p31; unit 223 -->

![Figure technique originale, anglais PDF page 31](/docs/rockchip-mpp/assets/en-p031-figure-02.webp)

<!-- source: EN PDF p31; unit 224 -->

Figure 16 Schéma du mode d'attribution externe pur

<!-- source: EN PDF p32; unit 225 -->

![Figure technique originale, anglais PDF page 32](/docs/rockchip-mpp/assets/en-p032-figure-01.webp)

<!-- source: EN PDF p32; unit 226 -->

Figure 17 Débit de travail du décodeur du mode d'attribution externe pur

<!-- source: EN PDF p32; unit 227 -->

Avantages:

<!-- source: EN PDF p32; unit 228 -->

Il est facile d'obtenir une copie zéro en utilisant directement la mémoire de l'écran externe. Inconvénients:

<!-- source: EN PDF p32; unit 229 -->

1\. Il est difficile de comprendre et d'utiliser.

<!-- source: EN PDF p32; unit 230 -->

2\. Le programme utilisateur doit être modifié. Certains flux de travail du programme utilisateur limite l'utilisation du mode d'allocation externe pure.

<!-- source: EN PDF p32; unit 231 -->

Note sur l'utilisation du mode de distribution externe pure:

<!-- source: EN PDF p32; unit 232 -->

1\. Si la mémoire d'image est créée avant que le décodeur ne soit créé, il devrait y avoir un moyen supplémentaire d'obtenir la taille de la mémoire d'image.

<!-- source: EN PDF p32; unit 233 -->

Méthode de calcul de l'espace de mémoire d'image générale YUV420 : données de pixel d'image hor_stride * ver_stride * 3 / 2 Informations complémentaires : hor_stride * ver_stride / 2

<!-- source: EN PDF p32; unit 234 -->

2\. Le nombre de blocs de mémoire doit tenir compte des exigences du décodage et de l'affichage. Si le nombre de blocs de mémoire est suffisant, le décodeur peut être bloqué.

<!-- source: EN PDF p32; unit 235 -->

Les protocoles H.264/H.265 avec plus de cadres de référence nécessitent 20 blocs de mémoire pour garantir le décodage. D'autres protocoles exigent 10 blocs de mémoire pour assurer le décodage.

<!-- source: EN PDF p32; unit 236 -->

3\. Si un changement d'info se produit pendant le processus de décodage bitstream, le MppBufferGroup existant doit être réinitialisé. Un nouveau tampon mémoire d'image devrait être engagé, et l'affichage externe doit être ajusté en conséquence.

<!-- source: EN PDF p33; unit 237 -->

### 3.4 Interface de flux de données de l'encodeur {#34-encoder-data-flow-interface}

<!-- source: EN PDF p33; unit 238 -->

L'interface encoder fournit à l'utilisateur la fonction d'entrée d'image et les fonctions de sortie bitstream. La fonction d'interface est la fonction encode_put_frame, la fonction encode_get_packet et la fonction encode dans la structure MppApi. Cet ensemble de fonctions fournit une prise en charge de codage simple, tandis que l'interface de contrôle fournit la possibilité de configurer l'encodeur.

<!-- source: EN PDF p33; unit 239 -->

#### 3.4.1 encode_put_frame {#341-encode_put_frame}

<!-- source: EN PDF p33; unit 240 -->

| Définition de l'interface | MPP_RET encode_put_frame(MppCtx ctx, cadre MppFrame) |
| --- | --- |
| Paramètres d'entrée | ctx:MPP instance de décodeur ,frame:Image données à entrer |
| Paramètres de retour | Code d'erreur de fonctionnement |
| Fonction | Données d'image du cadre d'entrée dans l'instance encodeur MPP spécifiée par ctx. |

<!-- source: EN PDF p33; unit 241 -->

##### 3.4.1.1 Mode de fonctionnement de la fonction {#3411-function-working-mode}

<!-- source: EN PDF p33; unit 242 -->

Puisque l'image d'entrée de l'encodeur est très grande dans le cas normal, si la copie d'image est effectuée, l'efficacité sera grandement réduite. Par conséquent, la fonction d'entrée de l'encodeur doit attendre que le matériel d'encodeur complète l'utilisation de la mémoire d'image d'entrée puis la fonction d'entrée peut revenir. L'image utilisée est retournée à l'appelant. Sur la base des considérations ci-dessus, la encode_put_frame est une fonction de blocage qui bloque l'appel jusqu'à ce que l'utilisation de l'image en entrée soit terminée. Dans une certaine mesure, les opérations logicielles et matérielles ne peuvent être parallèles et l'efficacité est réduite.

<!-- source: EN PDF p33; unit 243 -->

##### 3.4.1.2 Copie et zéro copie saisie {#3412-copy-and-zero-copy-input}

<!-- source: EN PDF p33; unit 244 -->

L'entrée de l'encodeur ne supporte pas l'espace alloué par le CPU. Si vous devez soutenir l'adresse attribuée par le CPU, vous devez allouer MppBuffer et copier les données. Cela aura une incidence considérable sur l'efficacité. L'encodeur préfère que la mémoire d'entrée soit sous forme de dmabuf/ion/drm, ce qui permet un codage à zéro avec un minimum de frais généraux.

<!-- source: EN PDF p34; unit 245 -->

#### 3.4.2 encode_get_packet {#342-encode_get_packet}

<!-- source: EN PDF p34; unit 246 -->

| Définition de l'interface | MPP_RET encode_get_packet(MppCtx ctx, MppPacket *packet) |
| --- | --- |
| Paramètres d'entrée | ctx:MPP instance de décodeur ,packet:Un pointeur pour obtenir une instance de MppPacket. |
| Paramètres de retour | Mode d'erreur d'exécution |
| Fonction | Les informations de description du paquet de l'encodage complété sont obtenues à partir de l'instance encodeur MPP spécifiée par ctx. |

<!-- source: EN PDF p34; unit 247 -->

##### 3.4.2.1 Informations en-tête et données d'image {#3421-header-information-and-image-data}

<!-- source: EN PDF p34; unit 248 -->

En prenant l'encodeur H.264 comme exemple, les données de sortie de l'encodeur sont divisées en deux parties : bitstream d'information d'en-tête (sps/pps) et bitstream de données d'image (S tranche I/P). Les informations d'en-tête doivent être obtenues par la commande MPP_ENC_GET_EXTRA_INFO de l'interface de contrôle, et les données d'image sont obtenues par l'intermédiaire de l'interface encode_get_packet. Le moment de l'acquisition des informations d'en-tête est après la commande de configuration du paramètre SET_RC_CFG/SET_PREP_CFG/SET_CODEC_CFG de l'interface de contrôle est terminée. Lorsque la commande de configuration des paramètres est appelée, l'encodeur mettra à jour chaque paramètre. Une fois la mise à jour terminée, les informations en-tête les plus récentes peuvent être obtenues en appelant

<!-- source: EN PDF p34; unit 249 -->

MPP_ENC_GET_EXTRA_INFO

<!-- source: EN PDF p34; unit 250 -->

##### 3.4.2.2 Format de sortie du flux d'encodeur H.264 {#3422-h264-encoder-output-stream-format}

<!-- source: EN PDF p34; unit 251 -->

Actuellement, le flux de sortie fixe matériel avec le code de départ de 00 00 01, de sorte que la fonction encode_get_packet obtient le flux de code avec le code de départ de 00 00 01. Si vous devez supprimer le code de départ, vous pouvez le copier avec l'adresse après le code de départ.

<!-- source: EN PDF p34; unit 252 -->

##### 3.4.2.3 Zéro copie des données du flux de code {#3423-zero-copy-of-code-stream-data}

<!-- source: EN PDF p34; unit 253 -->

Comme il n'y a aucun moyen de configurer le tampon de sortie lors de l'utilisation des interfaces encode_put_frame et encode_get_packet, une copie sera faite lors de l'utilisation de encode_get_packet. En général, le flux de sortie de l'encodeur n'est pas important en comparaison avec l'image d'entrée, et la copie des données du flux binaire est acceptable. Si vous devez utiliser une interface à copie zéro, vous devez utiliser l'interface enqueue/dequeue et la structure MppTask.

<!-- source: EN PDF p34; unit 254 -->

#### 3.4.3 Encoder {#343-encode}

<!-- source: EN PDF p34; unit 255 -->

Non encore mis en œuvre

<!-- source: EN PDF p35; unit 256 -->

### 3.5 Interface de contrôle de l'encodeur {#35-encoder-control-interface}

<!-- source: EN PDF p35; unit 257 -->

Les encodeurs et les décodeurs sont différents et exigent que les utilisateurs configurent certains paramètres. L'encodeur exige que l'utilisateur configure les informations de configuration de l'encodeur par l'intermédiaire de l'interface de contrôle avant de les encoder.

<!-- source: EN PDF p35; unit 258 -->

#### 3.5.1 Contrôle et MppEncCfg {#351-control-and-mppenccfg}

<!-- source: EN PDF p35; unit 259 -->

MPP recommande d'utiliser la structure encapsulée MppEncCfg pour configurer les informations d'encoder via la commande MPP_ENC_SET_CFG/MPP_ENC_GET_CFG de l'interface de contrôle.

<!-- source: EN PDF p35; unit 260 -->

En raison des options et paramètres configurables de l'encodeur, l'utilisation de structures fixes est sujette à des changements fréquents dans la structure de l'interface, ce qui entraîne l'incapacité d'assurer la compatibilité binaire de l'interface, la gestion compliquée des versions et une maintenance considérablement accrue.

<!-- source: EN PDF p35; unit 261 -->

Pour atténuer ce problème, MppEncCfg utilise (evit *) comme type et utilise &lt;string-value&gt; pour la configuration de la carte clé. L'interface de fonction est divisée en s32/u32/s64/u64/ptr/st, et les fonctions d'interface correspondantes sont divisées en deux groupes, comme suit:

<!-- source: EN PDF p35; unit 262 -->

```text
MPP_RET mpp_enc_cfg_set_s32(MppEncCfg cfg, const char *name, RK_S32 val);
MPP_RET mpp_enc_cfg_set_u32(MppEncCfg cfg, const char *name, RK_U32 val);
MPP_RET mpp_enc_cfg_set_s64(MppEncCfg cfg, const char *name, RK_S64 val);
MPP_RET mpp_enc_cfg_set_u64(MppEncCfg cfg, const char *name, RK_U64 val);
MPP_RET mpp_enc_cfg_set_ptr(MppEncCfg cfg, const char *name, void *val);
MPP_RET mpp_enc_cfg_set_st(MppEncCfg cfg, const char *name, void *val);

MPP_RET mpp_enc_cfg_get_s32(MppEncCfg cfg, const char *name, RK_S32 *val);
MPP_RET mpp_enc_cfg_get_u32(MppEncCfg cfg, const char *name, RK_U32 *val);
MPP_RET mpp_enc_cfg_get_s64(MppEncCfg cfg, const char *name, RK_S64 *val);
MPP_RET mpp_enc_cfg_get_u64(MppEncCfg cfg, const char *name, RK_U64 *val);
MPP_RET mpp_enc_cfg_get_ptr(MppEncCfg cfg, const char *name, void **val);
MPP_RET mpp_enc_cfg_get_st(MppEncCfg cfg, const char *name, void *val);
```

<!-- source: EN PDF p35; unit 263 -->

La chaîne de caractères est généralement définie par [type:parameter]. Les chaînes de caractères et types de paramètres supportés sont les suivants :

<!-- source: EN PDF p36; unit 264 -->

| Chaîne de paramètres | Interface | Type réel | Descriptif |
| --- | --- | --- | --- |
| rc:mode | S32 | MppEncRcMode | Indique le mode de contrôle de débit binaire, prend actuellement en charge CBR et VBR: CBR est constant Bit Rate, mode de débit binaire fixe.En mode de débit binaire fixe, le taux binaire cible joue un rôle décisif. VBR est le débit binaire variable, le mode débit binaire variable.En mode débit binaire variable, les débits binaires maximum et minimum jouent un rôle décisif. FIX_QP est un mode QP fixe, utilisé pour le débogage et l'évaluation des performances. |
| rc:bps_target | S32 | RK_S32 | Indique le taux de code cible en mode CBR. |
| rc:bps_max | S32 | RK_S32 | Indique le débit binaire le plus élevé en mode VBR. |
| rc:bps_min | S32 | RK_S32 | Indique le débit binaire le plus bas en mode VBR. |
| rc:fps_in_flex | S32 | RK_S32 | Bit d'affichage indiquant si le taux de trame d'entrée est variable. La valeur par défaut est 0. 0 signifie que le taux d'image en entrée est fixe et que la méthode de calcul du taux d'image est fps_in_num/fps_in_denom, ce qui peut indiquer le taux d'image fractionnaire. 1 signifie que le taux de trame d'entrée est variable. Dans le cas d'un taux d'encadrement variable, le taux d'encadrement n'est pas fixe et les règles correspondantes de calcul et d'attribution du taux de code sont calculées en fonction du temps réel. |
| rc:fps_in_flex | S32 | RK_S32 | Bit d'affichage indiquant si le taux de trame d'entrée est variable. La valeur par défaut est 0. 0 signifie que le taux d'image en entrée est fixe et que la méthode de calcul du taux d'image est fps_in_num/fps_in_denom, ce qui peut indiquer le taux d'image fractionnaire. 1 signifie que le taux de trame d'entrée est variable. Dans le cas d'un taux d'encadrement variable, le taux d'encadrement n'est pas fixe et les règles correspondantes de calcul et d'attribution du taux de code sont calculées en fonction du temps réel. |
| rc:fps_in_num | S32 | RK_S32 | Indique la partie numérateur de la valeur de notation du taux de l'image d'entrée, par exemple, 0 signifie la valeur par défaut de 30fps. |
| rc:fps_in_denom | S32 | RK_S32 | Indique la partie dénominateur de la valeur de fraction de taux de trame d'entrée. Si 0 est 1 |

<!-- source: EN PDF p36; unit 265 -->

![Figure technique originale, anglais PDF page 36](/docs/rockchip-mpp/assets/en-p036-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
typedef enum MppEncRcMode_e {
    MPP_ENC_RC_MODE_VBR,
    MPP_ENC_RC_MODE_CBR,
    MPP_ENC_RC_MODE_FIXQP,
    MPP_ENC_RC_MODE_AVBR,
    MPP_ENC_RC_MODE_BUTT
} MppEncRcMode;
```

<!-- source: EN PDF p37; unit 266 -->

| Chaîne de paramètres | Interface | Type réel | Descriptif |
| --- | --- | --- | --- |
| rc:fps_out_flex | S32 | RK_S32 | Marque indiquant si le taux de trame de sortie est variable. La valeur par défaut est 0. 0 signifie que le taux d'image de sortie est fixe et que la méthode de calcul du taux d'image est fps_out_num/fps_out_denom, ce qui peut indiquer le taux d'image fractionnaire. 1 signifie que le taux d'image de sortie est variable. Dans le cas d'un taux d'image variable, le taux d'image n'est pas fixe et le temps de sortie du flux de code correspondant est calculé en fonction du temps réel. |
| rc:fps_out_num | S32 | RK_S32 | Indique la partie numérateur du score de taux de l'image de sortie, comme 0 signifie 30fps par défaut. |
| rc:fps_out_denom | S32 | RK_S32 | Indique la partie dénominateur de la valeur de notation du taux de l'image de sortie. Si 0 est 1 |
| rc:gop |  | RK_S32 | Indique le groupe d'images, c'est-à-dire l'intervalle entre deux images I, la signification est la suivante. 0-indique qu'il n'y a qu'un seul cadre, les autres cadres sont des cadres P 1- signifie que toutes les images I 2- signifient la séquence est I P I P I P... 3- signifie que la séquence est I P I P P I P P... En général, gop est sélectionné comme un multiple entier du taux d'entrée du cadre. |
| rc:max_reenc_times | U32 | RK_U32 | Les temps maximums de recodage d'un cadre d'image. |
| prép: largeur | S32 | RK_S32 | Indique le nombre de pixels dans la direction horizontale de l'image d'entrée, en unités de pixels. |
| prép:hauteur | S32 | RK_S32 | Indique le nombre de pixels dans la direction verticale de l'image d'entrée, en unités de pixels. |
| prep:hor_stride | S32 | RK_S32 | Indique la distance entre deux lignes adjacentes dans la direction verticale de l'image d'entrée, en octets. |
| prep:ver_stride | S32 | RK_S32 | Indique le nombre de lignes entre les composantes d'image d'entrée et l'unité est 1. |

<!-- source: EN PDF p38; unit 267 -->

| Chaîne de paramètres | Interface | Type réel | Descriptif |
| --- | --- | --- | --- |
| prep:format | S32 | MppFrameFormat | Représente le format d'espace de couleur d'image d'entrée et la mise en page de la mémoire. |
| prep:color | S32 | Espace de couleur de la MppFrame | Représente la plage d'espace de couleur des données d'image en entrée. |
| Prép:range | S32 | MppFrameColorRange | Indique si l'image d'entrée est pleine ou limitée |
| Prép:rotation | S32 | MppEncRotationCfg | Représente l'attribut de rotation d'image en entrée, la valeur par défaut est 0, pas de rotation. |
| Prép:mirroring | S32 | RK_S32 | Indique l'attribut miroir de l'image d'entrée, la valeur par défaut n'est pas miroir. |

<!-- source: EN PDF p38; unit 268 -->

![Figure technique originale, anglais PDF page 38](/docs/rockchip-mpp/assets/en-p038-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
typedef enum {
    MPP_FMT_YUV420SP       = (MPP_FRAME_FMT_YUV + 0),  /* YYYY... UV... (NV12)       */
    /*
     * A rockchip specific pixel format, without gap between pixel against
     * the P010_10LE/P010_10BE
     */
    MPP_FMT_YUV420SP_10BIT = (MPP_FRAME_FMT_YUV + 1),
    MPP_FMT_YUV422SP       = (MPP_FRAME_FMT_YUV + 2),  /* YYYY... UVUV... (NV16)     */
    MPP_FMT_YUV422SP_10BIT = (MPP_FRAME_FMT_YUV + 3),  ///< Not part of ABI
    MPP_FMT_YUV420P        = (MPP_FRAME_FMT_YUV + 4),  /* YYYY... U...V... (I420)    */
    MPP_FMT_YUV420SP_VU    = (MPP_FRAME_FMT_YUV + 5),  /* YYYY... VUVUVU... (NV21)   */
    MPP_FMT_YUV422P        = (MPP_FRAME_FMT_YUV + 6),  /* YYYY... UUU...VVV... (422P) */
    MPP_FMT_YUV422SP_VU    = (MPP_FRAME_FMT_YUV + 7),  /* YYYY... VUVUVU... (NV61)   */
    MPP_FMT_YUV422_YUYV    = (MPP_FRAME_FMT_YUV + 8),  /* YUYVYUYV... (YUY2)        */
    MPP_FMT_YUV422_UYVY    = (MPP_FRAME_FMT_YUV + 9),  /* UYVYUYVY... (UYVY)        */
    MPP_FMT_YUV422_YVYU    = (MPP_FRAME_FMT_YUV + 10), /* YVYUYVYU... (YVYU)        */
    MPP_FMT_YUV422_VYUY    = (MPP_FRAME_FMT_YUV + 11), /* VYUYVYUY... (VYUY)        */
    MPP_FMT_YUV400         = (MPP_FRAME_FMT_YUV + 12), /* YYYY...                   */
    MPP_FMT_YUV440SP       = (MPP_FRAME_FMT_YUV + 13), /* YYYY... UVUV...           */
    MPP_FMT_YUV411SP       = (MPP_FRAME_FMT_YUV + 14), /* YYYY... UV...             */
    MPP_FMT_YUV444SP       = (MPP_FRAME_FMT_YUV + 15), /* YYYY... UVUVUVUV...       */
    MPP_FMT_YUV444P        = (MPP_FRAME_FMT_YUV + 16), /* YYYY... UUUU... VVVV...   */
    MPP_FMT_YUV_BUTT,

    MPP_FMT_RGB565         = (MPP_FRAME_FMT_RGB + 0),  /* 16-bit RGB */
    MPP_FMT_BGR565         = (MPP_FRAME_FMT_RGB + 1),  /* 16-bit RGB */
    MPP_FMT_RGB555         = (MPP_FRAME_FMT_RGB + 2),  /* 15-bit RGB */
    MPP_FMT_BGR555         = (MPP_FRAME_FMT_RGB + 3),  /* 15-bit RGB */
    MPP_FMT_RGB444         = (MPP_FRAME_FMT_RGB + 4),  /* 12-bit RGB */
    MPP_FMT_BGR444         = (MPP_FRAME_FMT_RGB + 5),  /* 12-bit RGB */
    MPP_FMT_RGB888         = (MPP_FRAME_FMT_RGB + 6),  /* 24-bit RGB */
    MPP_FMT_BGR888         = (MPP_FRAME_FMT_RGB + 7),  /* 24-bit RGB */
    MPP_FMT_RGB101010      = (MPP_FRAME_FMT_RGB + 8),  /* 30-bit RGB */
    MPP_FMT_BGR101010      = (MPP_FRAME_FMT_RGB + 9),  /* 30-bit RGB */
    MPP_FMT_ARGB8888       = (MPP_FRAME_FMT_RGB + 10), /* 32-bit RGB */
    MPP_FMT_ABGR8888       = (MPP_FRAME_FMT_RGB + 11), /* 32-bit RGB */
    MPP_FMT_BGRA8888       = (MPP_FRAME_FMT_RGB + 12), /* 32-bit RGB */
    MPP_FMT_RGBA8888       = (MPP_FRAME_FMT_RGB + 13), /* 32-bit RGB */
    MPP_FMT_RGB_BUTT,

    MPP_FMT_BUTT,
} MppFrameFormat;
```

<!-- source: EN PDF p38; unit 269 -->

![Figure technique originale, anglais PDF page 38](/docs/rockchip-mpp/assets/en-p038-figure-02.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
/*
 * MPEG vs JPEG YUV range.
 */
typedef enum {
    MPP_FRAME_RANGE_UNSPECIFIED = 0,
    MPP_FRAME_RANGE_MPEG        = 1,    ///< the normal 219*2^(n-8) "MPEG" YUV ranges
    MPP_FRAME_RANGE_JPEG        = 2,    ///< the normal     2^n-1   "JPEG" YUV ranges
    MPP_FRAME_RANGE_NB,                ///< Not part of ABI
} MppFrameColorRange;
```

<!-- source: EN PDF p38; unit 270 -->

![Figure technique originale, anglais PDF page 38](/docs/rockchip-mpp/assets/en-p038-figure-03.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
/*
 * input frame rotation parameter
 * 0 - disable rotation
 * 1 - 90 degree
 * 2 - 180 degree
 * 3 - 270 degree
 */
typedef enum MppEncRotationCfg_t {
    MPP_ENC_ROT_0,
    MPP_ENC_ROT_90,
    MPP_ENC_ROT_180,
    MPP_ENC_ROT_270,
    MPP_ENC_ROT_BUTT
} MppEncRotationCfg;
```

<!-- source: EN PDF p38; unit 271 -->

![Figure technique originale, anglais PDF page 38](/docs/rockchip-mpp/assets/en-p038-figure-04.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
/*
 * input frame mirroring parameter
 * 0 - disable mirroring
 * 1 - horizontal mirroring
 * 2 - vertical mirroring
 */
```

<!-- source: EN PDF p39; unit 272 -->

| Chaîne de paramètres | Interface | Type réel | Descriptif |
| --- | --- | --- | --- |
| codec:type | S32 | Type de codage Mpp | Indique le type de protocole correspondant à MppEncCodecCfg, qui doit être cohérent avec les paramètres de la fonction d'initialisation MppCtx mpp_init. |
| h264:stream_type | S32 | RK_S32 | Indique le type de format de flux H.264 d'entrée, et la valeur par défaut est 0. 0-indique le format de l'annexe B, c'est-à-dire le code de début 00 00 01 est ajouté. 1-indique un format sans code de démarrage. Actuellement, le format fixe interne est le format de l'annexe B |
| h264:profil | S32 | RK_S32 | Le paramètre profile_idc dans SPS: 66-indique le profil de base. 77-indique le profil principal. 100-indications haut de gamme. |
| h264:niveau | S32 | RK_S32 | Indique le paramètre level_idc dans SPS, où 10 représente le niveau 1.0:10/11/12/13 – qcif@15fps / cif@7,5fps / cif@15fps / cif@30fps 20/21/22 – cif@30fps / half-D1@25fps / D1@12.5fps 30/31/32 – D1@25fps / 720p@30fps / 720p@60fps 40/41/42 – 1080p@30fps / 1080p@30fps / 1080p@60fps 50/51/52 – 4K@30fps / 4K@30fps / 4K@60fps La configuration générale est le niveau 4.1 pour répondre aux exigences. |
| h264:cabac_en | S32 | RK_S32 | Représente le format d'encodage entropie utilisé par l'encodeur : 0 – CAVLC,Codage de longueur variable adaptative. 1 – CABAC, codage arithmétique adaptatif. |
| h264:cabac_idc | S32 | RK_S32 | La syntaxe cabac_init_idc dans le protocole est valide lorsque cabac_en est 1, et la valeur valide est 0~2. |
| H264:trans8x8 | S32 | RK_S32 | Indique le drapeau de conversion 8x8 dans la syntaxe du protocole. |

<!-- source: EN PDF p39; unit 273 -->

![Figure technique originale, anglais PDF page 39](/docs/rockchip-mpp/assets/en-p039-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
typedef enum {
    MPP_VIDEO_CodingUnused,                 /**< Value when coding is N/A */
    MPP_VIDEO_CodingAutoDetect,             /**< Autodetection of coding type */
    MPP_VIDEO_CodingMPEG2,                  /**< AKA: H.262 */
    MPP_VIDEO_CodingH263,                   /**< H.263 */
    MPP_VIDEO_CodingMPEG4,                  /**< MPEG-4 */
    MPP_VIDEO_CodingWMV,                    /**< Windows Media Video (WMV1,WMV2,WMV3)*/
    MPP_VIDEO_CodingRV,                     /**< all versions of Real Video */
    MPP_VIDEO_CodingAVC,                    /**< H.264/AVC */
    MPP_VIDEO_CodingMJPEG,                  /**< Motion JPEG */
    MPP_VIDEO_CodingVP8,                    /**< VP8 */
    MPP_VIDEO_CodingVP9,                    /**< VP9 */
    MPP_VIDEO_CodingVC1 = 0x01000000,       /**< Windows Media Video (WMV1,WMV2,WMV3)*/
    MPP_VIDEO_CodingFLV1,                   /**< Sorenson H.263 */
    MPP_VIDEO_CodingDIVX3,                  /**< DIVX3 */
    MPP_VIDEO_CodingVP6,
    MPP_VIDEO_CodingHEVC,                   /**< H.265/HEVC */
    MPP_VIDEO_CodingAVSPLUS,                /**< AVS+ */
    MPP_VIDEO_CodingAVS,                    /**< AVS profile=0x20 */
    MPP_VIDEO_CodingAVS2,                   /**< AVS2 */
    MPP_VIDEO_CodingAV1,                    /**< av1 */
    MPP_VIDEO_CodingKhronosExtensions = 0x6F000000, /**< Reserved region for introducing Khronos Standard Extensions */
    MPP_VIDEO_CodingVendorStartUnused = 0x7F000000, /**< Reserved region for introducing Vendor Extensions */
    MPP_VIDEO_CodingMax = 0x7FFFFFFF
} MppCodingType;
```

<!-- source: EN PDF p39; unit 274 -->

![Figure technique originale, anglais PDF page 39](/docs/rockchip-mpp/assets/en-p039-figure-02.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
typedef enum h264_profile_t {
    H264_PROFILE_FREXT_CAVLC444 = 44,  //!< YUV 4:4:4/14 "CAVLC 4:4:4"
    H264_PROFILE_BASELINE      = 66,  //!< YUV 4:2:0/8 "Baseline"
    H264_PROFILE_MAIN          = 77,  //!< YUV 4:2:0/8 "Main"
    H264_PROFILE_EXTENDED      = 88,  //!< YUV 4:2:0/8 "Extended"
    H264_PROFILE_HIGH          = 100, //!< YUV 4:2:0/8 "High"
    H264_PROFILE_HIGH10        = 110, //!< YUV 4:2:0/10 "High 10"
    H264_PROFILE_HIGH422       = 122, //!< YUV 4:2:2/10 "High 4:2:2"
    H264_PROFILE_HIGH444       = 244, //!< YUV 4:4:4/14 "High 4:4:4"
    H264_PROFILE_MVC_HIGH      = 118, //!< YUV 4:2:0/8 "Multiview High"
    H264_PROFILE_STEREO_HIGH   = 128  //!< YUV 4:2:0/8 "Stereo High"
} H264Profile;
```

<!-- source: EN PDF p40; unit 275 -->

|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
|  | Chaîne de paramètres | Interface | Type réel | Descriptif |  |
|  | h264:const_intra | S32 | RK_S32 | 0-à fermer, fixe fermer dans le profil de base/Main. |  |
|  | h264:scaling_list | S32 | RK_S32 | 1-pour activer, sélectionnable pour activer en profil élevé. |  |
|  | h264:cb_qp_offset | S32 | RK_S32 | Il indique que le mode constrained_intra_pred_mode active le drapeau dans la syntaxe du protocole. |  |
|  | h264:cr_qp_offset | S32 | RK_S32 | - C'est fini, c'est fini. |  |
|  | h264:dblk_disable | S32 | RK_S32 | Représente le mode scaling_list_matrix dans la syntaxe du protocole |  |
|  | h264:dblk_alpha | S32 | RK_S32 | Matrix 0-plat, matrice 1-par défaut. |  |
|  | h264:dblk_beta | S32 | RK_S32 | Indique la valeur deblock_offset_beta dans la syntaxe du protocole. |  |
|  | h264:qp_init | S32 | RK_S32 | La plage de validité est [-6, 6]. |  |
|  | h264:qp_max | S32 | RK_S32 | Indique la valeur initiale de QP. Ne le configurez pas dans des circonstances normales. |  |
|  | h264:qp_min | S32 | RK_S32 | Indique la valeur QP maximale, ne la configurez pas dans des circonstances normales. |  |
|  | h264:qp_max_i | S32 | RK_S32 | Indique la valeur minimale de QP, ne la configure pas dans des circonstances normales. |  |
|  | h264:qp_min_i | S32 | RK_S32 | Indique la valeur maximale de QP du cadre I. Ne le configurez pas dans des circonstances normales. |  |
|  | h264:qp_step | S32 | RK_S32 | Indique la valeur minimale de QP du cadre I. Ne le configurez pas dans des circonstances normales. |  |
|  | h265:profil | S32 | RK_S32 | Indique l'amplitude de changement QP au niveau du cadre entre deux cadres adjacents. |  |
|  | h265: niveau | S32 | RK_S32 | Le paramètre profile_idc dans le VPS: |  |
|  | h265:scaling_list | S32 | RK_S32 | Fixé à 1, profil principal |  |
|  | h265:cb_qp_offset | S32 | RK_S32 | Représente le paramètre level_idc dans VPS |  |
|  | h265:cr_qp_offset | S32 | RK_S32 | Représente le mode scaling_list_matrix dans la syntaxe du protocole |  |
|  | h265:dblk_disable | S32 | RK_S32 | Matrix 0-plat, matrice 1-par défaut. |  |
|  | h265:dblk_alpha | S32 | RK_S32 | Indique la valeur chroma_cb_qp_offset dans la syntaxe du protocole. |  |
|  | h265:dblk_beta | S32 | RK_S32 | La plage de validité est [12, 12]. |  |
|  | h265:qp_init | S32 | RK_S32 | Indique la valeur chroma_cr_qp_offset dans la syntaxe du protocole. |  |
|  | h265:qp_max | S32 | RK_S32 | La plage de validité est [12, 12]. |  |
|  | h265:qp_min | S32 | RK_S32 | Indique le drapeau deblock_disable dans la syntaxe du protocole, et la plage de validité est [0, 2]. |  |
|  |  |  |  |  |  |

<!-- source: EN PDF p41; unit 276 -->

| Chaîne de paramètres | Interface | Type réel | Descriptif |
| --- | --- | --- | --- |
| h265:qp_max_i | S32 | RK_S32 | 0 – le déblocage est activé. |
| h265:qp_min_i | S32 | RK_S32 | Indique la valeur minimale de QP du cadre I. Ne le configurez pas dans des circonstances normales. |
| h265:qp_step | S32 | RK_S32 | Indique l'amplitude de changement QP au niveau du cadre entre deux cadres adjacents. |
| h265:qp_delta_ip | S32 | RK_S32 | Indique la différence QP entre le cadre I et le cadre P précédent. |
| jpeg: quant | S32 | RK_S32 | Indique le niveau de paramètre de quantification utilisé par l'encodeur JPEG. L'encodeur a un total de 11 niveaux de tableaux de coefficients de quantification, de 0 à 10, et la qualité d'image est de mauvaise à bonne. |
| scindé:mode | U32 | MppEncSplitMode | Représente le mode de partage de tranche du protocole H.264/H.265 0– pas de partage. 1– BY_BYTE divise la tranche en fonction de la taille de la tranche. 2– BY_CTU divise la tranche en fonction du nombre de macroblocs ou de CTU. |
| Fendeur:arg | U32 | RK_U32 | Paramètres de coupe des tranches : En mode BY_BYTE, le paramètre indique la taille maximale de chaque tranche. En mode BY_CTU, le paramètre indique le nombre de macroblocs ou de CTU contenus dans chaque tranche. |

<!-- source: EN PDF p41; unit 277 -->

![Figure technique originale, anglais PDF page 41](/docs/rockchip-mpp/assets/en-p041-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
typedef enum MppEncSplitMode_e {
    MPP_ENC_SPLIT_NONE,
    MPP_ENC_SPLIT_BY_BYTE,
    MPP_ENC_SPLIT_BY_CTU,
} MppEncSplitMode;
```

<!-- source: EN PDF p41; unit 278 -->

D'autres chaînes et paramètres seront développés plus tard.

<!-- source: EN PDF p41; unit 279 -->

#### 3.5.2 Contrôler d'autres commandes {#352-control-other-commands}

<!-- source: EN PDF p41; unit 280 -->

Le type d'énumération MpiCmd défini dans le fichier rk_mpi_cmd.h définit le mot de commande interface de contrôle, où les commandes liées à l'encodeur et au processus d'encodage sont les suivantes:

<!-- source: EN PDF p42; unit 281 -->

![Figure technique originale, anglais PDF page 42](/docs/rockchip-mpp/assets/en-p042-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
MPP_ENC_CMD_BASE              = CMD_MODULE_CODEC | CMD_CTX_ID_ENC,
/* basic encoder setup control */
MPP_ENC_SET_CFG,              /* set MppEncCfg structure */
MPP_ENC_GET_CFG,              /* get MppEncCfg structure */
MPP_ENC_SET_PREP_CFG,         /* deprecated set MppEncPrepCfg structure, use MPP_ENC_SET_CFG instead */
MPP_ENC_GET_PREP_CFG,         /* deprecated get MppEncPrepCfg structure, use MPP_ENC_GET_CFG instead */
MPP_ENC_SET_RC_CFG,           /* deprecated set MppEncRcCfg structure, use MPP_ENC_SET_CFG instead */
MPP_ENC_GET_RC_CFG,           /* deprecated get MppEncRcCfg structure, use MPP_ENC_GET_CFG instead */
MPP_ENC_SET_CODEC_CFG,        /* deprecated set MppEncCodecCfg structure, use MPP_ENC_SET_CFG instead */
MPP_ENC_GET_CODEC_CFG,        /* deprecated get MppEncCodecCfg structure, use MPP_ENC_GET_CFG instead */
/* runtime encoder setup control */
MPP_ENC_SET_IDR_FRAME,        /* next frame will be encoded as intra frame */
MPP_ENC_SET_OSD_LEGACY_0,     /* deprecated */
MPP_ENC_SET_OSD_LEGACY_1,     /* deprecated */
MPP_ENC_SET_OSD_LEGACY_2,     /* deprecated */
MPP_ENC_GET_HDR_SYNC,         /* get vps / sps / pps which has better sync behavior parameter is MppPacket */
MPP_ENC_GET_EXTRA_INFO,       /* deprecated */
MPP_ENC_SET_SEI_CFG,          /* SEI: Supplement Enhancement Information, parameter is MppSeiMode */
MPP_ENC_GET_SEI_DATA,         /* SEI: Supplement Enhancement Information, parameter is MppPacket */
MPP_ENC_PRE_ALLOC_BUFF,       /* allocate buffers before encoding */
MPP_ENC_SET_QP_RANGE,         /* used for adjusting qp range, the parameter can be 1 or 2 */
MPP_ENC_SET_ROI_CFG,          /* set MppEncROICfg structure */
MPP_ENC_SET_CTU_QP,           /* for H265 Encoder,set CTU's size and QP */
```

<!-- source: EN PDF p42; unit 282 -->

Les commandes de MPP_ENC_CMD_BASE à MPP_ENC_CMD_END sont les commandes d'interface de commande de l'encodeur. Parmi elles, la commande de configuration MPP_ENC_SET/GET_CFG a été introduite comme commande de configuration de base en 3.5.1. Le reste des commandes est brièvement décrit ci-dessous, où les commandes sont liées au matériel de l'encodeur et seulement une partie du support matériel.

<!-- source: EN PDF p42; unit 283 -->

Actuellement, le matériel encodeur supporté par MPP est divisé en séries vepu et rkvenc. La série vepu prend en charge l'encodage H.264, vp8 et jpeg encodage, et est équipée dans la plupart des puces RK. La série rkvenc prend en charge uniquement l'encodage H.264, et n'est actuellement disponible que sur le SoC RV1109/RV1126, qui supporte plus de fonctions d'encodage que la série vepu.

<!-- source: EN PDF p42; unit 284 -->

Description sommaire de certaines commandes CMD :

<!-- source: EN PDF p42; unit 285 -->

MPP_ENC_SET_PREP_CFG/ MPP_ENC_GET_PREP_CFG MPP_ENC_SET_RC_CFG/ MPP_ENC_GET_RC_CFG MPP_ENC_SET_CODEC_CFG/ MPP_ENC_GET_CODEC_CFG

<!-- source: EN PDF p42; unit 286 -->

Les commandes obsolètes, réservées à la compatibilité vers l'avant, ne sont pas utilisées.

<!-- source: EN PDF p42; unit 287 -->

MPP_ENC_SET_IDR_FRAME

<!-- source: EN PDF p42; unit 288 -->

Il n'y a pas de paramètre de commande. Il est utilisé pour demander le cadre IDR à l'encodeur. Après que l'encodeur reçoit la requête, il code le cadre suivant pour être un cadre IDR. Tout le matériel prend en charge.

<!-- source: EN PDF p42; unit 289 -->

MPP_ENC_SET_OSD_LEGACY_0 MPP_ENC_SET_OSD_LEGACY_1 MPP_ENC_SET_OSD_LEGACY_2

<!-- source: EN PDF p42; unit 290 -->

Les commandes obsolètes, réservées à la compatibilité vers l'avant, ne sont pas utilisées.

<!-- source: EN PDF p42; unit 291 -->

MPP_ENC_GET_HDR_SYNC/ MPP_ENC_GET_EXTRA_INFO

<!-- source: EN PDF p42; unit 292 -->

La commande utilisée pour obtenir séparément les données d'en-tête de flux. MPP_ENC_GET_EXTRA_INFO est une commande ancienne et n'est pas recommandée.

<!-- source: EN PDF p42; unit 293 -->

Le paramètre d'entrée de MPP_ENC_GET_HDR_SYNC est MppPacket, qui exige des utilisateurs externes qu'ils allouent de l'espace et l'encapsulent sous la forme de MppPacket puis contrôlent l'encodeur. Lorsque l'interface de contrôle revient, la copie des données est terminée et le thread est sûr. Le timing de l'appel est après la configuration de base de l'encodeur est terminé. L'utilisateur doit libérer manuellement le paramètre d'entrée précédemment attribué.MPP_ENC_GET_EXTRA_INFO est MppPacket* et le MppPacket interne de l'encodeur sera obtenu pour l'accès. Le timing de l'appel est après la configuration de base de l'encodeur est terminé. Il faut noter que le MppPacket obtenu ici est l'espace interne du MPP et n'a pas besoin d'être libéré par l'utilisateur.

<!-- source: EN PDF p43; unit 294 -->

Dans le cas d'un multifiltrage, la commande MppPacket obtenue par la commande MPP_ENC_GET_EXTRA_INFO peut être modifiée par d'autres commandes lors de la lecture, de sorte que cette commande n'est pas sans danger et n'est utilisée que pour la compatibilité avec l'ancien vpu_api. Ne l'utilisez plus.

<!-- source: EN PDF p43; unit 295 -->

MPP_ENC_SET_SEI_CFG/MPP_ENC_GET_SEI_DATA

<!-- source: EN PDF p43; unit 296 -->

Les commandes obsolètes, réservées à la compatibilité vers l'avant, ne sont pas utilisées.

<!-- source: EN PDF p43; unit 297 -->

MPP_ENC_PRE_ALLOC_BUFF/MPP_ENC_SET_QP_RANGE/MPP_ENC_SET_ROI_CFG/ MPP_ENC_SET_CTU_QP

<!-- source: EN PDF p43; unit 298 -->

Les commandes obsolètes, réservées à la compatibilité vers l'avant, ne sont pas utilisées.

<!-- source: EN PDF p43; unit 299 -->

MPP_ENC_GET_RC_API_ALL

<!-- source: EN PDF p43; unit 300 -->

Obtenez les informations API de la stratégie de contrôle des taux actuellement supportée par MPP, entrez le pointeur RcApiQueryAll* et remplissez le contenu de la structure lors du retour.

<!-- source: EN PDF p43; unit 301 -->

MPP_ENC_GET_RC_API_BY_TYPE

<!-- source: EN PDF p43; unit 302 -->

Obtenez les informations API de toutes les stratégies de contrôle de vitesse du type MppCodingType spécifié, entrez le pointeur RcApiQueryType* et spécifiez MppCodingType, et le contenu de la structure sera rempli une fois retourné.

<!-- source: EN PDF p43; unit 303 -->

MPP_ENC_SET_RC_API_CFG

<!-- source: EN PDF p43; unit 304 -->

Enregistrez l'API de stratégie de contrôle de vitesse externe et entrez le pointeur RcImplApi*. Le pointeur de fonction dans cette structure définit le comportement du module de stratégie de contrôle de vitesse. La stratégie de contrôle de vitesse après l'enregistrement peut être interrogée et activée.

<!-- source: EN PDF p43; unit 305 -->

MPP_ENC_GET_RC_API_CURRENT

<!-- source: EN PDF p43; unit 306 -->

Retourner les informations API de la stratégie de contrôle des taux actuellement utilisée, entrer le pointeur RcApiBrief* et le contenu de la structure sera rempli lors du retour.

<!-- source: EN PDF p43; unit 307 -->

MPP_ENC_SET_RC_API_CURRENT

<!-- source: EN PDF p43; unit 308 -->

Activer l'API de stratégie de contrôle de vitesse du nom spécifié, entrer le pointeur RcApiBrief*, l'encodeur va rechercher l'API de stratégie de contrôle de vitesse du nom de chaîne spécifié dans RcApiBrief et l'activer comme stratégie de contrôle de vitesse actuelle.

<!-- source: EN PDF p43; unit 309 -->

MPP_ENC_SET_HEADER_MODE/MPP_ENC_GET_HEADER_MODE

<!-- source: EN PDF p43; unit 310 -->

Configurer et obtenir la méthode de sortie de l'information de débogage SEI de l'encodeur H.264/H.265. Le commutateur de débogage sera remplacé par des variables d'environnement à l'avenir. Ne pas utiliser

<!-- source: EN PDF p43; unit 311 -->

MPP_ENC_SET_SPLIT/ MPP_ENC_GET_SPLIT

<!-- source: EN PDF p43; unit 312 -->

Configurer et obtenir les informations de configuration de tranche de l'encodeur H.264/H265, qui a été remplacé par splited:mode et splited:arg dans MppEncCfg, ne pas utiliser.

<!-- source: EN PDF p43; unit 313 -->

MPP_ENC_SET_REF_CFG

<!-- source: EN PDF p43; unit 314 -->

Configurez le mode de référence avancé de l'encodeur. Par défaut, aucune configuration n'est requise. Il est utilisé lorsque les modes de relation de référence à long terme et de référence à court terme doivent être configurés. Il est utilisé pour configurer un mode de relation de référence spécial. C'est une interface avancée pour être plus documentée.

<!-- source: EN PDF p43; unit 315 -->

MPP_ENC_SET_OSD_PLT_CFG

<!-- source: EN PDF p44; unit 316 -->

Le paramètre de commande est MppEncOSDPlt, qui est utilisé pour configurer la palette OSD du matériel de la série rkvenc. Utilisé pour configurer la palette OSD du matériel de la série rkvenc, le paramètre de commande est MppEncOSDPlt.Il n'est habituellement configuré qu'une seule fois au début de l'encodage et le processus complet d'encodage utilise une palette uniforme. Seule la série RV1109/RV1126 prend en charge.

<!-- source: EN PDF p44; unit 317 -->

MPP_ENC_GET_OSD_PLT_CFG

<!-- source: EN PDF p44; unit 318 -->

utilisé pour obtenir séparément les données d'en-tête de flux de code. Parmi elles, MPP_ENC_GET_EXTRA_INFO est une commande ancienne et n'est pas recommandée pour l'utilisation.

<!-- source: EN PDF p44; unit 319 -->

MPP_ENC_SET_OSD_DATA_CFG

<!-- source: EN PDF p44; unit 320 -->

Le paramètre de commande est MppEncOSDData, qui est utilisé pour configurer les données OSD du matériel de la série rkvenc.Utilisé pour configurer les données OSD du matériel de la série rkvenc, le paramètre de commande est MppEncOSDData.Il doit être configuré à chaque cadre et doit être reconfiguré après que chaque cadre soit encodé.Cette commande est remplacée par KEY_OSD_DATA dans MppMeta avec MppFrame et n'est plus utilisée.

<!-- source: EN PDF p44; unit 321 -->

### 3.6 Points clés de l'utilisation du codeur {#36-key-points-on-encoder-usage}

<!-- source: EN PDF p44; unit 322 -->

#### 3.6.1 Largeur et hauteur de l'image et de la marche d'entrée {#361-width-and-height-of-input-image-and-stride}

<!-- source: EN PDF p44; unit 323 -->

La configuration de largeur et de hauteur de l'image d'entrée de l'encodeur doit être compatible avec la disposition des données d'image dans la mémoire. En prenant comme exemple le codage de l'image YUV420 de 1920x1080, en se référant à la description des paramètres importants de la figure 7 MppFrame, on suppose qu'il y a deux cas comme suit :

<!-- source: EN PDF p44; unit 324 -->

![Figure technique originale, anglais PDF page 44](/docs/rockchip-mpp/assets/en-p044-figure-01.webp)

<!-- source: EN PDF p45; unit 325 -->

![Figure technique originale, anglais PDF page 45](/docs/rockchip-mpp/assets/en-p045-figure-01.webp)

<!-- source: EN PDF p45; unit 326 -->

Figure 18 Disposition de la mémoire du cadre d'entrée de l'encodeur

<!-- source: EN PDF p45; unit 327 -->

Cas gauche : la largeur de la composante luminance est 1920, la hauteur est 1080, les données de luminance et les données de chrominance ne sont pas directement connectées, il y a 8 lignes blanches au milieu.

<!-- source: EN PDF p45; unit 328 -->

Dans ce cas, la marche horizontale est 1920 et la marche verticale est 1088. L'application doit allouer de l'espace et écrire des données de la taille de 1920*1088*3\/2. Utilisez la configuration de la largeur 1920, la hauteur 1080, la marche horizontale 1920 et la marche verticale 1088. Autrement dit, l'encodage peut être effectué normalement.

<!-- source: EN PDF p45; unit 329 -->

Cas droit : La largeur du composant de luminance est 1920 et la hauteur est 1080. Les données de luminance et les données de chrominance sont directement connectées, et il n'y a pas de ligne blanche au milieu.

<!-- source: EN PDF p45; unit 330 -->

Dans ce cas, la marche horizontale est 1920 et la marche verticale est 1080, mais parce que l'encodeur accède aux données à 16 alignement, la partie chroma sera lue lors de la lecture des données de bord inférieur de la luminosité, et le bord inférieur du chroma sera lue. Les données seront lues hors des données chroma, et l'utilisateur doit fournir un espace supplémentaire. L'espace ici est 1920*1080*3\/2+1920*4 rembourrage pour s'assurer que l'encodeur n'a pas accès à l'espace non alloué.

<!-- source: EN PDF p45; unit 331 -->

#### 3.6.2 Méthode d'entrée et d'expansion des informations de contrôle de l'encodeur {#362-encoder-control-information-input-method-and-expansion}

<!-- source: EN PDF p45; unit 332 -->

Il y a deux façons d'entrer les informations de contrôle de l'encodeur :

<!-- source: EN PDF p45; unit 333 -->

L'un est l'information de contrôle global, comme la configuration du taux de code, la configuration de largeur et de hauteur, etc., qui affecte l'ensemble du processus d'encodeur et d'encodage; l'autre est l'information temporaire de contrôle, comme l'information de configuration OSD par image, l'information de données utilisateur, etc., n'agit que sur le processus d'encodage d'un seul cadre.

<!-- source: EN PDF p45; unit 334 -->

Le premier type d'information de contrôle est principalement configuré par l'interface de contrôle, et le second type d'information de contrôle est principalement configuré par l'interface MppMeta portée par le MppFrame.

<!-- source: EN PDF p45; unit 335 -->

L'expansion future des informations de contrôle suivra ces deux règles.

<!-- source: EN PDF p46; unit 336 -->

#### 3.6.3 Processus d'entrée et de sortie de l'encodeur {#363-encoder-input-and-output-process}

<!-- source: EN PDF p46; unit 337 -->

Actuellement, l'interface d'entrée par défaut de l'encodeur ne prend en charge que les appels de blocage, et l'interface de sortie prend en charge les appels de non-blocage et de blocage. La valeur par défaut est les appels non-bloquants. Il peut y avoir un défaut d'obtention des données. Vous devez faire attention à elle en cours d'utilisation.

<!-- source: EN PDF p46; unit 338 -->

#### 3.6.4 Mécanisme de contrôle de la stratégie de taux personnalisé {#364-plug-in-custom-rate-control-strategy-mechanism}

<!-- source: EN PDF p46; unit 339 -->

MPP prend en charge les utilisateurs pour définir leur propre stratégie de contrôle de vitesse. L'interface de la stratégie de contrôle de vitesse RcImplApi définit plusieurs fonctions de crochet sur le flux de traitement d'encodage, qui sont utilisées pour insérer des méthodes de traitement définies par l'utilisateur dans des liens désignés. Pour une utilisation spécifique, veuillez vous référer à la mise en œuvre de la stratégie de contrôle de code H.264/H.265 par défaut (structure default_h264e/default_h265e).

<!-- source: EN PDF p46; unit 340 -->

Le mécanisme de contrôle du code est réservé dans le MPP, et l'interface et le processus ne sont pas stables. Il est prévisible que de nombreux ajustements seront apportés à l'avenir. Il est seulement recommandé aux utilisateurs qui ont la capacité de lire et de comprendre le code et de continuer à maintenir et mettre à jour ce mécanisme. Les utilisateurs généraux ne sont pas recommandés pour une utilisation.

<!-- source: EN PDF p46; unit 341 -->

## 4\. Description de la démo MPP {#4-mpp-demo-description}

<!-- source: EN PDF p46; unit 342 -->

Le programme de démonstration de MPP change rapidement. Les descriptions suivantes sont à titre indicatif seulement. Les résultats d'exploitation réels seront soumis à la pratique. L'environnement d'exploitation de Demo est basé sur la plate-forme Android 32bit.

<!-- source: EN PDF p46; unit 343 -->

### 4.1 Démo décoder {#41-decoder-demo}

<!-- source: EN PDF p46; unit 344 -->

La démo décodeur est le programme de la série mpi_dec_test, y compris le mpi_dec_test à simple filetage utilisant les interfaces decode_put_packet et decode_get_frame, le mpi_dec_mt_test multifilé et le mpi_dec_multi_test multi instance.

<!-- source: EN PDF p46; unit 345 -->

Voici un exemple d'utilisation de mpi_dec_test sur la plate-forme Android. Premier lancement direct de mpi_dec_test, le document d'aide peut être imprimé dans le journal, comme indiqué ci-dessous:

<!-- source: EN PDF p47; unit 346 -->

![Figure technique originale, anglais PDF page 47](/docs/rockchip-mpp/assets/en-p047-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
--------- beginning of main
08-16 05:00:51.320  2150  2150 I mpi_dec_utils: usage: mpi_dec_test [options]
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -i    input_file   input bitstream file
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -o    output_file  output decoded frame file
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -w    width        the width of input bitstream
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -h    height       the height of input bitstream
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -t    type         input stream coding type
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -f    format       output frame format type
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -n    frame_number max output frame number
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -s    instance_nb  number of instances
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -v    trace option q - quiet f - show fps
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -slt  slt file     slt verify data file
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -help help         show help
08-16 05:00:51.321  2150  2150 I mpi      : mpp coding type support list:
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: mpeg2         id 2
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: mpeg4         id 4
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: h.263         id 3
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: h.264/AVC     id 7
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: h.265/HEVC    id 16777220
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: vp8           id 9
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: VP9           id 10
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: avs+          id 16777221
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: avs2          id 16777223
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: jpeg          id 8
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: av1           id 16777224
08-16 05:00:51.321  2150  2150 I mpi      : type: enc id 1 coding: h.264/AVC     id 7
08-16 05:00:51.322  2150  2150 I mpi      : type: enc id 1 coding: jpeg          id 8
08-16 05:00:51.322  2150  2150 I mpi      : type: enc id 1 coding: h265          id 16777220
08-16 05:00:51.322  2150  2150 I mpi      : type: enc id 1 coding: vp8           id 9
```

<!-- source: EN PDF p47; unit 347 -->

Le document d'aide peut être divisé en deux parties : les descriptions des paramètres de commande de mpi_dec_test et la description du type de codage pris en charge du fichier bitstream d'entrée.

<!-- source: EN PDF p47; unit 348 -->

Les descriptions des paramètres de commande comme suit.

<!-- source: EN PDF p47; unit 349 -->

| paramètre de commande | description |
| --- | --- |
| -i | fichier bitstream d'entrée |
| -o | sortie du fichier d'image décodé |
| -w | largeur du flux binaire d'entrée, en pixels |
| -h | hauteur du flux binaire d'entrée, en pixels |
| -t | type de codage bitstream d'entrée |
| -f | format de sortie, NV12 par défaut |
| -n | Numéro de cadre de sortie max. Si le bitstream d'entrée est trop long, seules les premières images n peuvent être décodées. |
| -s | nombre d'instances, 1 par défaut |
| -v | option trace: q - calme; f - afficher fps |
| -C'est pas vrai. | slt vérifier le fichier de données correspondant au cadre décodé de sortie |
| - Aide | montrer de l'aide |

<!-- source: EN PDF p48; unit 350 -->

Dans les paramètres de commande de mpi_dec_test, le fichier d'entrée (i), le type de codage (t) est un paramètre obligatoire. D'autres paramètres tels que le fichier de sortie (o), la largeur d'image (w) la hauteur d'image (h), le numéro de cadre décodé (n), etc. sont des paramètres optionnels avec moins d'effet.

<!-- source: EN PDF p48; unit 351 -->

Dans le paramètre de commande de mpi_dec_test, slt vérifie que le fichier de données convertit les données du cadre de sortie en code de contrôle de redondance cyclique correspondant (voir utils/utils.c). La taille du fichier slt est souvent seulement quelques kB. Dans le test de slt de la puce, la comparaison du fichier de trame de sortie est convertie en comparaison du fichier slt, qui peut considérablement raccourcir le cycle de test.

<!-- source: EN PDF p48; unit 352 -->

L'impression suivante montre le format d'encodage supporté par la bibliothèque MPP. Elle prend en charge MPEG2/4, H.263/4/5, et VP8/9 décodage. Le nombre après l'id est la valeur du paramètre après l'élément -t correspondant au format. Les valeurs du paramètre sont dérivées de la définition de OMX. Les valeurs des paramètres du format de HEVC et AVS sont très différentes des autres valeurs des paramètres du format, vous devez donc faire attention.

<!-- source: EN PDF p48; unit 353 -->

Prenez 30 cadres de ocrean.h264 sous /data/ comme exemple pour introduire la démo et la sortie. La commande est :

<!-- source: EN PDF p48; unit 354 -->

```text
mpi_dec_test -t 7 -i /data/ocrean.h264 -n 30
```

<!-- source: EN PDF p48; unit 355 -->

où -t 7 indique H.264 flux de code, -i indique le fichier d'entrée, et -n 30 indique le décodage de 30 images. Si tout est normal, le résultat suivant sera obtenu:

<!-- source: EN PDF p48; unit 356 -->

![Figure technique originale, anglais PDF page 48](/docs/rockchip-mpp/assets/en-p048-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
08-17 11:58:03.511  2801  2801 I mpi_dec_utils: input file /data/ocrean.h264 size 38052414
08-17 11:58:03.512  2801  2801 I mpi_dec_utils: cmd parse result:
08-17 11:58:03.512  2801  2801 I mpi_dec_utils: input  file name: /data/ocrean.h264
08-17 11:58:03.512  2801  2801 I mpi_dec_utils: output file name:
08-17 11:58:03.512  2801  2801 I mpi_dec_utils: width      :    0
08-17 11:58:03.512  2801  2801 I mpi_dec_utils: height     :    0
08-17 11:58:03.512  2801  2801 I mpi_dec_utils: type       :    7
08-17 11:58:03.512  2801  2801 I mpi_dec_utils: max frames :   30
08-17 11:58:03.512  2801  2801 I mpi_dec_test: mpi_dec_test start
08-17 11:58:03.512  2801  2801 I mpp_info: mpp version: 6cc173d1 author: Ding Wei    2022-08-29 [hal_avsd]: Fix crash on avsd ref err path
08-17 11:58:03.512  2801  2801 I mpi_dec_test: 0xf1c40730 mpi_dec_test decoder test start w 0 h 0 type 7
08-17 11:58:03.538  2801  2805 I mpi_dec_test: 0xf1c40730 decode_get_frame get info changed found
08-17 11:58:03.538  2801  2805 I mpi_dec_test: 0xf1c40730 decoder require buffer w:h [1920:1088] stride [1920:1088] buf_size 4177920
08-17 11:58:03.538  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 0
08-17 11:58:03.585  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 1
08-17 11:58:03.585  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 2
08-17 11:58:03.585  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 3
08-17 11:58:03.585  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 4
08-17 11:58:03.586  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 5
08-17 11:58:03.601  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 6
08-17 11:58:03.608  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 7
08-17 11:58:03.616  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 8
08-17 11:58:03.624  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 9
08-17 11:58:03.640  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 10
08-17 11:58:03.647  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 11
08-17 11:58:03.655  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 12
08-17 11:58:03.664  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 13
08-17 11:58:03.673  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 14
08-17 11:58:03.681  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 15
08-17 11:58:03.689  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 16
08-17 11:58:03.698  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 17
08-17 11:58:03.698  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 18
08-17 11:58:03.706  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 19
08-17 11:58:03.713  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 20
08-17 11:58:03.726  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 21
08-17 11:58:03.726  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 22
08-17 11:58:03.734  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 23
08-17 11:58:03.742  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 24
08-17 11:58:03.749  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 25
08-17 11:58:03.756  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 26
08-17 11:58:03.764  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 27
08-17 11:58:03.771  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 28
08-17 11:58:03.778  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 29
08-17 11:58:03.778  2801  2801 I mpi_dec_test: decode 30 frames time 263 ms delay 69 ms fps 113.99
08-17 11:58:03.781  2801  2801 I mpi_dec_test: test success max memory 19.92 MB
```

<!-- source: EN PDF p48; unit 357 -->

Les renseignements imprimés contiennent les renseignements de version de la bibliothèque du PPM :

<!-- source: EN PDF p48; unit 358 -->

```text
I mpp_info: mpp version: 6cc173d1 author: Ding Wei 2022-08-29 [hal_avsd]: Fix crash on avsd
ref err path
```

<!-- source: EN PDF p49; unit 359 -->

```text
I mpi_dec_test: 0xeebc01c0 decode_get_frame get info changed found
```

<!-- source: EN PDF p49; unit 360 -->

L'impression mpi_dec_test indique que le décodeur MPP a signalé un événement de changement d'information.

<!-- source: EN PDF p49; unit 361 -->

```text
I mpi_dec_test: 0xeebc01c0 decoder require buffer w:h [1920:1080] stride [1920:1088]
buf_size 4177920
```

<!-- source: EN PDF p49; unit 362 -->

L'impression mpi_dec_test indique que la condition de mémoire d'image demandée par le décodeur MPP.

<!-- source: EN PDF p49; unit 363 -->

```text
I mpi_dec_test: 0xf1c40730 decode get frame 0
```

<!-- source: EN PDF p49; unit 364 -->

L'impression mpi_dec_test indique que le décodeur décode et produit normalement des images.

<!-- source: EN PDF p49; unit 365 -->

```text
I mpi_dec_test: decode 30 frames time 263ms delay 69ms fps 113.99
```

<!-- source: EN PDF p49; unit 366 -->

L'impression mpi_dec_test indique que le décodeur utilise 263ms pour décoder 30 images, le premier délai de la trame 69ms, fps est de 113.99.

<!-- source: EN PDF p49; unit 367 -->

```text
I mpi_dec_test: test success max memory 19.92 MB
```

<!-- source: EN PDF p49; unit 368 -->

L'impression mpi_dec_test indique que la mémoire maximale du décodage est 19.92 MB.

<!-- source: EN PDF p49; unit 369 -->

Consultez le code source de démonstration de décodeur détaillé de test/mpi_dec_test.c.

<!-- source: EN PDF p49; unit 370 -->

### 4.2 Démo encodeur {#42-encoder-demo}

<!-- source: EN PDF p49; unit 371 -->

La démo encoder est le programme de la série mpi_enc_test, y compris mpi_enc_test à simple filetage et mpi_enc_multi_test à instance multiple.

<!-- source: EN PDF p49; unit 372 -->

Prenez mpi_enc_test sur la plate-forme Android comme exemple. Première sortie mpi_enc_test directement, la sortie est montrée ci-dessous:

<!-- source: EN PDF p50; unit 373 -->

![Figure technique originale, anglais PDF page 50](/docs/rockchip-mpp/assets/en-p050-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: usage: mpi_enc_test [options]
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -i       input_file    input frame file
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -o       output_file   output encoded bitstream file
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -w       width         the width of input picture
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -h       height        the height of input picture
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -hstride hor_stride    the horizontal stride of input picture
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -vstride ver_stride    the vertical stride of input picture
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -f       format        the format of input picture
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -t       type          output stream coding type
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -tsrc    source type   input file source coding type
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -n       max frame number max encoding frame number
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -g       gop reference mode gop_mode:gop_len:vi_len
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -rc      rate control mode set rc_mode
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -bps     bps target:min:max set target/min/max bps and rc_mode
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -fps     in/output fps set input and output frame rate
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -q       quality control set qp_init/min/max/min_i/max_i
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -s       instance_nb   number of instances
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -v       trace option  q - quiet f - show fps
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -l       loop count    looping times for each frame
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -ini     ini file      encoder extra ini config file
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -slt     slt file      slt verify data file
08-16 10:41:16.339  2526  2526 I mpi      : mpp coding type support list:
08-16 10:41:16.339  2526  2526 I mpi      : type: dec id 0 coding: mpeg2         id 2
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: mpeg4         id 4
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: h.263         id 3
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: h.264/AVC     id 7
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: h.265/HEVC    id 16777220
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: vp8           id 9
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: VP9           id 10
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: avs+          id 16777221
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: avs2          id 16777223
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: jpeg          id 8
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: av1           id 16777224
08-16 10:41:16.340  2526  2526 I mpi      : type: enc id 1 coding: h.264/AVC     id 7
08-16 10:41:16.340  2526  2526 I mpi      : type: enc id 1 coding: jpeg          id 8
08-16 10:41:16.340  2526  2526 I mpi      : type: enc id 1 coding: h265          id 16777220
08-16 10:41:16.340  2526  2526 I mpi      : type: enc id 1 coding: vp8           id 9
08-16 10:41:16.340  2526  2526 I mpi      : mpp color support list:
08-16 10:41:16.340  2526  2526 I mpi      : color: id 0     0x00000 YUV420SP,         NV12
08-16 10:41:16.340  2526  2526 I mpi      : color: id 1     0x00001 YUV420SP-10bit
08-16 10:41:16.340  2526  2526 I mpi      : color: id 2     0x00002 YUV422SP,         NV24
08-16 10:41:16.340  2526  2526 I mpi      : color: id 3     0x00003 YUV422SP-10bit
08-16 10:41:16.340  2526  2526 I mpi      : color: id 4     0x00004 YUV420P,          I420
08-16 10:41:16.340  2526  2526 I mpi      : color: id 5     0x00005 YUV420SP,         NV21
08-16 10:41:16.340  2526  2526 I mpi      : color: id 6     0x00006 YUV422P,          422P
08-16 10:41:16.340  2526  2526 I mpi      : color: id 7     0x00007 YUV422SP,         NV42
08-16 10:41:16.340  2526  2526 I mpi      : color: id 8     0x00008 YUV422-YUYV,      YUY2
08-16 10:41:16.340  2526  2526 I mpi      : color: id 10    0x0000a YUV422-UYVY,      UYVY
08-16 10:41:16.340  2526  2526 I mpi      : color: id 12    0x0000c YUV400-Y8,        Y800
08-16 10:41:16.340  2526  2526 I mpi      : color: id 15    0x0000f YUV444SP
08-16 10:41:16.340  2526  2526 I mpi      : color: id 16    0x00010 YUV444P
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65536 0x10000 RGB565
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65537 0x10001 BGR565
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65538 0x10002 RGB555
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65539 0x10003 BGR555
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65542 0x10006 RGB888
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65543 0x10007 BGR888
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65546 0x1000a ARGB8888
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65547 0x1000b ABGR8888
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65548 0x1000c BGRA8888
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65549 0x1000d RGBA8888
```

<!-- source: EN PDF p50; unit 374 -->

Le document d'aide peut être divisé en trois parties:

<!-- source: EN PDF p50; unit 375 -->

(1) Descriptions des paramètres de commande mpi_enc_test;

<!-- source: EN PDF p50; unit 376 -->

(2) la description du type de codage du fichier bitstream codé en sortie;

<!-- source: EN PDF p50; unit 377 -->

(3) la description du format de l'image d'entrée.

<!-- source: EN PDF p50; unit 378 -->

Les descriptions des paramètres de commande comme suit.

<!-- source: EN PDF p51; unit 379 -->

| paramètre de commande | description |
| --- | --- |
| -i | fichier image d'entrée |
| -o | sortie encodée bitstream |
| -w | largeur du flux binaire d'entrée, en pixels |
| -h | hauteur du flux binaire d'entrée, en pixels |
| -Hstride | la trajectoire horizontale de l'image d'entrée, en octet |
| -Vstride | la trajectoire verticale de l'image d'entrée, en 1 |
| -f | le format de l'image d'entrée, NV12 par défaut |
| -t | type de codage du flux de sortie |
| -Tsrc | type de codage source de fichier d'entrée, utilisé uniquement dans le test de performance du codec (voir mpi_rc2_test.c) |
| -n | numéro de cadre max. Si le bitstream d'entrée est trop long, seules les premières images n peuvent être décodées. |
| -g | mode de référence gop |
| -C | ensemble rc_mode, 0:vbr 1:cbr 2:fixqp 3:avbr |
| -Bps | régler le débit binaire |
| -Fps | définir le taux d'entrée et de sortie, 30 par défaut. Ce paramètre de commande décrit seulement la relation proportionnelle entre le taux d'en-tête et le taux d'en-tête de sortie, qui est lié au taux réel d'en-tête. |
| -qc | définir le contrôle de la qualité |
| -s | nombre d'instances, 1 par défaut |
| -v | option trace: q - calme; f - afficher fps |
| -ini | fichier de configuration supplémentaire encoder ini (pas encore en vigueur) |
| -C'est pas vrai. | slt vérifier le fichier de données correspondant à la sortie encodée bitstream |

<!-- source: EN PDF p51; unit 380 -->

Les paramètres de commande mpi_enc_test, la largeur d'image (w), la hauteur d'image (h) et le type de codage (t) sont des paramètres de configuration obligatoires, tandis que d'autres paramètres tels que le fichier d'entrée (i), le fichier de sortie (o), le numéro d'image d'encodage (n) et le format de l'image(f) d'entrée sont des paramètres facultatifs. Si aucun fichier d'entrée n'est spécifié, mpi_enc_test générera une image de barre de couleurs par défaut pour l'encodage.

<!-- source: EN PDF p51; unit 381 -->

Les paramètres de commande mpi_enc_test offrent des schémas diversifiés de contrôle du débit binaire, permettant aux utilisateurs de contrôler le débit binaire du flux de sortie par le mode de contrôle du débit binaire et le paramètre de contrainte du débit binaire. Le mode de contrôle du débit binaire est divisé en mode variable (VBR), en mode fixe (CBR), en mode à débit binaire ajusté (FIXQP) et en mode adaptatif (AVBR), le mode par défaut étant VBR; le paramètre de contrainte du débit binaire fournit une référence pour configurer les limites du débit binaire au sein de MPP.

<!-- source: EN PDF p52; unit 382 -->

Le format pour le contrôle de la vitesse d'entrée/sortie (fps) dans les paramètres de commande mpi_enc_test est :

<!-- source: EN PDF p52; unit 383 -->

```text
-fps fps_in_num:fps_in_den:fps_in_flex/fps_out_num:fps_out_den:fps_out_flex
```

<!-- source: EN PDF p52; unit 384 -->

où in/out représente entrée/sortie, num représente le numérateur, den représente le dénominateur, et flex étant 0 indique la vitesse d'image fixe et 1 indique la vitesse d'image variable. La valeur par défaut num et den pour entrée et sortie sont respectivement 30 et 1, indiquant une vitesse d'image d'entrée/sortie par défaut de 30. Ce paramètre de commande indique seulement la relation proportionnelle entre la vitesse d'image d'entrée et la vitesse d'image de sortie, et est indépendant de la vitesse réelle d'image.

<!-- source: EN PDF p52; unit 385 -->

Dans les paramètres de commande mpi_enc_test, le contrôle de la qualité n'entre en vigueur que lorsque le format de flux de sortie est H.264, H.265, VP8 ou JPEG. Le format de commande est :

<!-- source: EN PDF p52; unit 386 -->

```text
-qc qp_init/min/max/min_i/max_i
```

<!-- source: EN PDF p52; unit 387 -->

où qp représente les paramètres de qualité, init représente la valeur initiale, min représente la valeur minimale, max représente la valeur maximale; le suffixe i indique la valeur maximale des frames I si non spécifiés, représentant les frames B et P.

<!-- source: EN PDF p52; unit 388 -->

Dans les paramètres de commande mpi_enc_test, si l'option de journalisation (v) est définie à q, la journalisation MPP sera désactivée; si elle est définie à f, le taux moyen et le taux courant de l'image seront imprimés une fois par seconde.

<!-- source: EN PDF p52; unit 389 -->

Les formats d'espace de couleur d'image sont divisés en YUV et RGB. MPP prend en charge plusieurs formats (f), avec différentes valeurs de paramètre correspondant à différentes mises en page; il est intéressant de noter qu'il y a des différences significatives entre les valeurs de paramètre de format YUV et RGB.

<!-- source: EN PDF p52; unit 390 -->

En prenant comme exemple l'encodage de ocrean.yuv sous le répertoire /data avec 30 images, la démo et la sortie correspondantes sont décrites. La commande en cours d'exécution est :

<!-- source: EN PDF p52; unit 391 -->

```text
mpi_enc_test -w 1920 -h 1080 -t 7 -i /data/ocrean.yuv -o /data/out.h264 -n 30
```

<!-- source: EN PDF p52; unit 392 -->

Si tout est normal, le résultat suivant sera obtenu:

<!-- source: EN PDF p53; unit 393 -->

![Figure technique originale, anglais PDF page 53](/docs/rockchip-mpp/assets/en-p053-figure-01.webp)

Transcription du code/log de la figure (texte source conservé; pas une revendication de disponibilité exécutable):

```text
08-17 11:54:12.841  2790  2790 I mpi_enc_utils: cmd parse result:
08-17 11:54:12.841  2790  2790 I mpi_enc_utils: input  file name: /data/ocrean.yuv
08-17 11:54:12.841  2790  2790 I mpi_enc_utils: output file name: /data/out.h264
08-17 11:54:12.841  2790  2790 I mpi_enc_utils: width     : 1920
08-17 11:54:12.841  2790  2790 I mpi_enc_utils: height    : 1080
08-17 11:54:12.841  2790  2790 I mpi_enc_utils: format    :    0
08-17 11:54:12.841  2790  2790 I mpi_enc_utils: type      :    7
08-17 11:54:12.842  2790  2791 I mpi_enc_test: mpi_enc_test start
08-17 11:54:12.844  2790  2791 I mpp_info: mpp version: 6cc173d1 author: Ding Wei    2022-08-29 [hal_avsd]: Fix crash on avsd ref err path
08-17 11:54:12.844  2790  2791 I mpi_enc_test: 0xe9a806d0 encoder test start w 1920 h 1080 type 7
08-17 11:54:12.846  2790  2792 I mpp_enc : MPP_ENC_SET_RC_CFG bps 7776000 [486000 : 8262000] fps [30:30] gop 60
08-17 11:54:12.846  2790  2792 I h264e_api_v2: MPP_ENC_SET_PREP_CFG w:h [1920:1080] stride [1920:1080]
08-17 11:54:12.846  2790  2792 I mpp_enc : send header for set cfg change input/format/color
08-17 11:54:12.846  2790  2792 I mpp_enc : mode vbr bps [486000:7776000:8262000] fps fix [30/1] -> fix [30/1] gop i [60] v [0]
08-17 11:54:12.867  2790  2791 I mpi_enc_test: chn 0 encoded frame 0  size 218616 qp 11
08-17 11:54:12.878  2790  2791 I mpi_enc_test: chn 0 encoded frame 1  size 53379  qp 16
08-17 11:54:12.889  2790  2791 I mpi_enc_test: chn 0 encoded frame 2  size 44736  qp 18
08-17 11:54:12.899  2790  2791 I mpi_enc_test: chn 0 encoded frame 3  size 46086  qp 19
08-17 11:54:12.910  2790  2791 I mpi_enc_test: chn 0 encoded frame 4  size 49246  qp 19
08-17 11:54:12.921  2790  2791 I mpi_enc_test: chn 0 encoded frame 5  size 44351  qp 21
08-17 11:54:12.932  2790  2791 I mpi_enc_test: chn 0 encoded frame 6  size 45968  qp 21
08-17 11:54:12.945  2790  2791 I mpi_enc_test: chn 0 encoded frame 7  size 39819  qp 22
08-17 11:54:12.956  2790  2791 I mpi_enc_test: chn 0 encoded frame 8  size 40786  qp 22
08-17 11:54:12.968  2790  2791 I mpi_enc_test: chn 0 encoded frame 9  size 29039  qp 22
08-17 11:54:12.993  2790  2791 I mpi_enc_test: chn 0 encoded frame 10 size 30438  qp 23
08-17 11:54:13.017  2790  2791 I mpi_enc_test: chn 0 encoded frame 11 size 38220  qp 23
08-17 11:54:13.042  2790  2791 I mpi_enc_test: chn 0 encoded frame 12 size 35324  qp 24
08-17 11:54:13.068  2790  2791 I mpi_enc_test: chn 0 encoded frame 13 size 36299  qp 24
08-17 11:54:13.093  2790  2791 I mpi_enc_test: chn 0 encoded frame 14 size 36672  qp 24
08-17 11:54:13.120  2790  2791 I mpi_enc_test: chn 0 encoded frame 15 size 36288  qp 25
08-17 11:54:13.147  2790  2791 I mpi_enc_test: chn 0 encoded frame 16 size 30886  qp 26
08-17 11:54:13.173  2790  2791 I mpi_enc_test: chn 0 encoded frame 17 size 31390  qp 25
08-17 11:54:13.199  2790  2791 I mpi_enc_test: chn 0 encoded frame 18 size 32035  qp 26
08-17 11:54:13.223  2790  2791 I mpi_enc_test: chn 0 encoded frame 19 size 30808  qp 26
08-17 11:54:13.248  2790  2791 I mpi_enc_test: chn 0 encoded frame 20 size 32234  qp 26
08-17 11:54:13.272  2790  2791 I mpi_enc_test: chn 0 encoded frame 21 size 31154  qp 26
08-17 11:54:13.297  2790  2791 I mpi_enc_test: chn 0 encoded frame 22 size 30745  qp 26
08-17 11:54:13.323  2790  2791 I mpi_enc_test: chn 0 encoded frame 23 size 32082  qp 26
08-17 11:54:13.349  2790  2791 I mpi_enc_test: chn 0 encoded frame 24 size 31948  qp 26
08-17 11:54:13.374  2790  2791 I mpi_enc_test: chn 0 encoded frame 25 size 27847  qp 27
08-17 11:54:13.400  2790  2791 I mpi_enc_test: chn 0 encoded frame 26 size 31434  qp 27
08-17 11:54:13.427  2790  2791 I mpi_enc_test: chn 0 encoded frame 27 size 31533  qp 27
08-17 11:54:13.453  2790  2791 I mpi_enc_test: chn 0 encoded frame 28 size 31289  qp 27
08-17 11:54:13.478  2790  2791 I mpi_enc_test: chn 0 encoded frame 29 size 32659  qp 27
08-17 11:54:13.480  2790  2790 I mpi_enc_test: chn 0 encode 30 frames time 628 ms delay 4 ms fps 47.72 bps 10265048
08-17 11:54:13.481  2790  2790 I mpi_enc_test: mpi_enc_test average frame rate 47.72
```

<!-- source: EN PDF p53; unit 394 -->

L'introduction de la log liée à la démo de décodeur a été omise.

<!-- source: EN PDF p53; unit 395 -->

```text
I mpp_enc: MPP_ENC_SET_RC_CFG bps 7776000 [486000:8262000] fps [30:30] gop 60
```

<!-- source: EN PDF p53; unit 396 -->

Paramètres de contrôle par défaut du débit pour l'encodeur, avec un débit cible de 7.8 Mbps, un débit de référence inférieur de 0.5 Mbps et un débit de référence supérieur de 8.3 Mbps. Le taux d'entrée et de sortie par défaut est de 30 et la taille par défaut de GOP est de 60.

<!-- source: EN PDF p53; unit 397 -->

```text
I mpi_enc_test: chn 0 encoded frame 0 size 218616 qp 11
```

<!-- source: EN PDF p53; unit 398 -->

L'impression mpi_enc_test indique que l'encodeur est encodé normalement. La taille du flux de bits mono-frame de sortie est de 0,2 M, et le paramètre qualité est de 11.

<!-- source: EN PDF p53; unit 399 -->

```text
I mpi_enc_test: chn 0 encode 30 frames time 628 ms delay 4 ms fps 47.72 bps 10265048
```

<!-- source: EN PDF p53; unit 400 -->

L'impression mpi_enc_test indique que l'encodeur a codé 30 images dans 628 ms, avec un retard de 4 ms pour la première image. Le taux d'image est de 47,72 fps, et le débit est de 10.2 Mbps.

<!-- source: EN PDF p53; unit 401 -->

```text
I mpi_enc_test: mpi_enc_test average frame rate 47.72
```

<!-- source: EN PDF p53; unit 402 -->

L'impression mpi_enc_test indique que le taux moyen d'image de l'encodeur est de 47,72 fps.

<!-- source: EN PDF p53; unit 403 -->

Les paramètres de contrôle de l'encodeur peuvent également être configurés à travers des variables d'environnement. Dans l'environnement Android, la commande pour configurer les variables d'environnement est:

<!-- source: EN PDF p54; unit 404 -->

```text
setprop <control parameter> value
```

<!-- source: EN PDF p54; unit 405 -->

Dans l'environnement Linux, la commande pour configurer les variables d'environnement est :

<!-- source: EN PDF p54; unit 406 -->

```text
export <control parameter>=value
```

<!-- source: EN PDF p54; unit 407 -->

Les descriptions correspondantes sont les suivantes:

<!-- source: EN PDF p55; unit 408 -->

| Paramètres de contrôle | Tapez | Descriptif |
| --- | --- | --- |
| constraint_set | RK_U32 | Seulement efficace pour H.264 bitstream, correspondant à la constraint_set0_flag à constraint_set5_flag dans la syntaxe. Le drapeau forcé force_flag et le paramètre de contrainte forcée constraint_force sont stockés dans le format : &#124; 00 &#124; force_flag &#124; 00 &#124; constraint_force &#124; Seuls les 6 bits inférieurs sont valides, correspondant à constraint_set5_flag à constraint_set0_flag. Lorsque force_flag est 1, le constraint_set correspondant est configuré vers l'encodeur. |
| split_mode | RK_U32 | Mode de fractionnement de l'encodeur. 0: Pas de partage. 1: divise la tranche en fonction de la taille de la tranche. 2: divise la tranche en fonction du nombre de macroblocs ou de CTU. |
| split_arg | RK_U32 | split_arg prend effet seulement lorsque l'encodeur split_mode est activé. Lorsque par octet, ce paramètre est la limite d'octet pour chaque tranche; lorsque par CTU, ce paramètre est la limite de CTU pour chaque tranche. |
| split_out | RK_U32 | Mode de sortie fractionné, en vigueur uniquement lorsque le mode de division encodeur est activé. 1: Mode de sortie à faible retard; 2: Mode de sortie d'information du segment. En mode de sortie à faible retard, l'encodeur produit chaque tranche avec un faible retard; en mode de sortie d'information segment, l'encodeur encapsule l'information segment pour chaque tranche. |
| sei_mode | RK_U32 | Mode d'écriture SEI. 0: Pas d'écriture SEI; 1: Mode d'écriture séquentiel; 2: Mode d'écriture de cadre. En mode écriture séquentiel, il n'y a qu'un seul SEI pour chaque GOP; sous mode écriture frame, SEI sera également ajouté avant chaque cadre si les informations SEI changent. |
| gop_mode | RK_U32 | mode de référence gop. Si la variable d'environnement gop_mode n'est pas configurée, elle sera configurée selon le paramètre de commande; sinon, elle sera configurée selon la variable d'environnement. |
| osd_enable | RK_U32 | Activer la palette OSD. |
| osd_mode | RK_U32 | Mode de palette OSD, efficace seulement après avoir activé la palette OSD. 0: Configuration par défaut; 1: Configuration définie par l'utilisateur. |
| roi_enable | RK_U32 | Activer les tests ROI et utiliser la configuration par défaut de la plate-forme roi_type. |
| roi_type | RK_U32 | Configuration forcée de roi_type. |
| user_data_enable | RK_U32 | Activer les données utilisateur. |

<!-- source: EN PDF p55; unit 409 -->

Le code spécifique de la démo encoder peut être trouvé dans test/mpi_enc_test.c, mais la démo encoder actuelle utilise le mode interface enqueue/dequeue, qui sera modifié plus tard.

<!-- source: EN PDF p56; unit 410 -->

### 4.3 Services publics {#43-utilities}

<!-- source: EN PDF p56; unit 411 -->

MPP fournit certains programmes d'outils pour les tests unitaires, qui peuvent tester le matériel et la plate-forme logicielle et la bibliothèque MPP elle-même.

<!-- source: EN PDF p56; unit 412 -->

mpp_info_test

<!-- source: EN PDF p56; unit 413 -->

Utilisé pour lire et imprimer les informations de la version de la bibliothèque MPP. Lors de la restauration du problème, vous pouvez joindre les informations imprimées.

<!-- source: EN PDF p56; unit 414 -->

mpp_buffer_test

<!-- source: EN PDF p56; unit 415 -->

Utilisé pour vérifier si l'allocateur de mémoire du noyau est normal ou non.

<!-- source: EN PDF p56; unit 416 -->

mpp_mem_test

<!-- source: EN PDF p56; unit 417 -->

Utilisé pour vérifier si l'allocateur de mémoire de la bibliothèque C est normal ou non.

<!-- source: EN PDF p56; unit 418 -->

mpp_runtime_test

<!-- source: EN PDF p56; unit 419 -->

Utilisé pour vérifier si certains environnements matériels et logiciels sont normaux.

<!-- source: EN PDF p56; unit 420 -->

mpp_platform_test

<!-- source: EN PDF p56; unit 421 -->

Utilisé pour lire et tester si les informations de la plateforme de puce sont normales.

<!-- source: EN PDF p56; unit 422 -->

## 5\. La bibliothèque MPP compile et utilise {#5-mpp-library-compiling-and-use}

<!-- source: EN PDF p56; unit 423 -->

### 5.1 Télécharger le code source {#51-download-source-code}

<!-- source: EN PDF p56; unit 424 -->

Le code source MPP est publié à l'adresse officielle: https://github.com/rockchip-linux/mpp

<!-- source: EN PDF p56; unit 425 -->

La branche de la mainlevée est la branche de la mainlevée, la branche du développement est la branche du développement et la branche du développement par défaut.

<!-- source: EN PDF p56; unit 426 -->

La commande de téléchargement: git clone https://github.com/rockchip-linux/mpp.git

<!-- source: EN PDF p56; unit 427 -->

### 5.2 Compilation {#52-compiling}

<!-- source: EN PDF p56; unit 428 -->

Le script de compilation de code source MPP est cmake. Il dépend de la version ci-dessus 2.8.12. Il est recommandé d'utiliser la version 3.x. cmake-3.28 vérification de la version passée. L'utilisation de la version haute de l'outil cmake peut générer plus d'avertissements.

<!-- source: EN PDF p57; unit 429 -->

#### 5.2.1 Compilation croisée de la plate-forme Android {#521-android-platform-cross-compiling}

<!-- source: EN PDF p57; unit 430 -->

Compiler la bibliothèque Android nécessite l'environnement ndk, et le script par défaut est compilé en utilisant android- ndk-r16b. Les deux android-ndk-r16b et android-ndk-r25c sont vérifiés. Le premier s'applique aux sdks ci-dessous android 14, et le second s'applique aux sdks ci-dessus android 14.

<!-- source: EN PDF p57; unit 431 -->

Prenez le r16b ndk par exemple:

<!-- source: EN PDF p57; unit 432 -->

Le chemin de téléchargement pour r16b ndk se trouve dans le fichier build/android/ndk_links.md du répertoire source.

<!-- source: EN PDF p57; unit 433 -->

Décompresser le ndk téléchargé vers /home/pub/ndk/android-ndk-r16b, ou modifier manuellement le chemin variable ANDROID_NDK du script env_setup.sh dans le répertoire build/android/.

<!-- source: EN PDF p57; unit 434 -->

Allez dans le répertoire build/android/arm/, lancez le script make-Android.bash pour générer le Makefile pour compilation, et lancez make –j16 pour compiler.

<!-- source: EN PDF p57; unit 435 -->

#### 5.2.2 Compilation de la plate-forme Unix/Linux {#522-unixlinux-platform-compiling}

<!-- source: EN PDF p57; unit 436 -->

Configurez d'abord la chaîne d'outils dans le fichier arm.linux.cross.cmake dans le répertoire build/linux/arm/, puis lancez le script make-Makefiles.bash pour générer le Makefile via cmake, et enfin lancez make -j16 pour compiler.

<!-- source: EN PDF p57; unit 437 -->

MPP prend également en charge la compilation directement sur Debian en cours d'exécution sur le tableau de développement.

<!-- source: EN PDF p57; unit 438 -->

## 6\. Foire aux questions {#6-frequently-asked-questions}

<!-- source: EN PDF p57; unit 439 -->

Q : erreur de compilation Aarch64, l'erreur est une référence non définie à `system_property_get`.

<!-- source: EN PDF p57; unit 440 -->

R: C'est un problème avec google 64bit ndk. Certaines définitions de symboles ne figurent pas dans libc.so. Pour le problème, voir:

<!-- source: EN PDF p57; unit 441 -->

[http://stackoverflow.com/questions/28413530/api-to-get-android-system-properties-is-removed-in-arm64-platforms](http://stackoverflow.com/questions/28413530/api-to-get-android-system-properties-is-removed-in-arm64-platforms)

<!-- source: EN PDF p57; unit 442 -->

Solution : MPP a placé le libc.so correspondant dans le répertoire build/android/aarch64/fix/, copiez la bibliothèque dans le chemin path_to_ndk/platforms/android-21/arch-arm64/usr/lib/. Il vous suffit de recompiler.

<!-- source: EN PDF p57; unit 443 -->

Q: Lors de l'exécution, le journal du noyau suivant sera imprimé, y a-t-il un problème?

<!-- source: EN PDF p57; unit 444 -->

vpu_service_ioctl:1844: erreur: unknow vpu service ioctl cmd 40086c01

<!-- source: EN PDF p57; unit 445 -->

R: Pas de problème, mpp a certaines dépendances sur le pilote du noyau, le pilote du noyau a différentes versions de l'interface, mpp fera plusieurs tentatives. Si elle échoue, il va essayer une autre interface. Cette impression est imprimée lorsque la tentative échoue et ne sera imprimée qu'une seule fois. Cette impression peut être ignorée.

<!-- source: EN PDF p57; unit 446 -->

Q: Comment analyser le problème de l'opération anormale MPP?

<!-- source: EN PDF p57; unit 447 -->

R: D'abord analyser le journal des erreurs. S'il y a un journal qui ne permet pas d'ouvrir le périphérique du noyau, vous devez analyser si le fichier de configuration du périphérique matériel du codec vidéo de la plate-forme du noyau est disponible, puis soumettre le problème à redmine. Après analyse du problème d'environnement d'exploitation, analyser l'opération MPP Problème interne.

{% endraw %}
