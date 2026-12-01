---
title: 'Rockchip Android libhwjpeg: Codage et décodage JPEG'
description: API matérielles JPEG, décodage synchrone et asynchrone, propriété de dmaBuffer et exemples de sources complets.
excerpt: API matérielles JPEG, décodage synchrone et asynchrone, propriété de dmaBuffer et exemples de sources complets.
translation_key: 269-rockchip-android-libhwjpeg
slug: 269-rockchip-android-libhwjpeg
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

## Applicabilité et source {#applicability-and-source}

Cette référence de plate-forme conserve RK-SM-YF-E10 V1.0.0, le document d'interface de la puce de roche chinoise Android Libhwjpeg. La source liste Linux 4.19 et 5.10 et dit -All chips ; que le libellé est une revendication source, pas une confirmation pour chaque ArmSoM. Confirmez que votre BSP Android inclut les implémentations et en-têtes MPP/libhwjpeg correspondants. Aucun matériel ArmSoM ou exécution de code n'a été testé pour cet article. Aucun PDF en anglais ni chiffres techniques n'ont été fournis.

| Portée de la puce source | Version en noyau |
| --- | --- |
| Tous les puces (formulation de la source; vérification de l'applicabilité des PSF) | Linux-4.19, Linux-5.10 |

## 1 Aperçu général {#1-overview}

La bibliothèque libhwjpeg prend en charge le codage et le décodage du matériel JPEG sur les plateformes Rockchip en écrivant la logique JPEG dans MPP (Media Process Platform). `MpiJpegEncoder` enveloppe le codage matériel; `MpiJpegDecoder` enveloppe le décodage matériel des images ou des flux MJPEG. Les répertoires de projets sont:

- `inc`: en-têtes libhwjpeg.
- `src`: implémentation.
- `test`: exemples de test.

Le projet utilise des fichiers de construction `bp` et peut être construit directement dans l'environnement SDK Android.

## 2 MpiJpegDécodeur {#2-mpijpegdecoder}

`MpiJpegDecoder` enveloppe le décodeur matériel JPEG de la plate-forme et accepte les images JPG ou les flux MJPEG, avec décodage synchrone et asynchrone.

```cpp
decodePacket(char* data, size_t size, OutputFrame_t *frameOut);
decodeFile(const char *inputFile, const char *outputFile);
```

`decodePacket` et `decodeFile` sont synchrones : ils bloquent jusqu'à ce que la sortie décodée soit disponible. `OutputFrame_t` enveloppe le cadre de sortie, y compris la largeur, la hauteur, l'adresse physique et l'adresse virtuelle.

```cpp
sendpacket(char* data, size_t size);
getoutframe(OutputFrame_t *frameOut);
```

`sendpacket` et `getoutframe` coopèrent pour le décodage asynchrone. Démarrer deux threads d'application : l'un envoie des entrées par `sendpacket`, l'autre récupère des sorties asynchrones par `getoutframe`.

### Notes de décoder {#decoder-notes}

1. La sortie par défaut est RAW NV12.
2. La sortie YUV décodée par le matériel est alignée par défaut. Avant l'affichage, recadrer l'image réelle en utilisant le tampon , largeur et hauteur virtuelles ; sinon des bordures vertes peuvent apparaître. libhwjpeg fournit une recadrage interne à travers la propriété ci-dessous.
3. Les tampons `OutFrame` enveloppent la sortie dmaBuffers et sont réutilisés en interne. Après avoir affiché un cadre décodé, relâchez-le avec `deinitOutputFrame`.
4. La production utilise normalement un bassin tampon rotatif attribué à l'interne. Un fichier externe dmaBuffer fd est également accepté par `OutputFrame_t->outputPhyAddr` dans les arguments `decodePacket`.

```sh
setprop hwjpeg_dec_debug 0x10
```

### Exemple de décoder {#decoder-example}

```cpp
MpiJpegDecoder decoder;
MpiJpegDecoder::OutputFrame_t frameOut;

memset(&frameOut, 0, sizeof(frameOut));

err = decoder.prepareDecoder();
if (!err) {
    ALOGE("failed to prepare JPEG decoder");
    goto cleanUp;
}

err = decoder.decodePacket(data, size, &frameOut);
if (!err) {
    ALOGE("failed to decode packet");
    goto cleanUp;
}

/* TODO - Get diaplay for the frameOut.
 * - frame address: frameOut.MemVirAddr
 * - frame size: frameOut.OutputSize */

/* output buffer count within limits, so release frame buffer if one
frame has been display successfully. */
decoder.deinitOutputFrame(&frameOut);

decoder.flushBuffer();
```

## 3 encodeur MpiJpeg {#3-mpijpegencoder}

`MpiJpegEncoder` enveloppe le codage matériel JPEG. Ses principales interfaces suivent.

```cpp
encodeFrame(char *data, OutputPacket_t *packetOut);
encodeFile(const char *inputFile, const char *outputFile);
```

`encodeFrame` et `encodeFile` codent synchronement et bloquent. `OutputPacket_t` enveloppe la sortie codée et ses informations d'adresse mémoire.

```cpp
encode(EncInInfo *inInfo, EncOutInfo *outInfo);
```

L'interface `encode` est conçue pour cameraHal. Il accepte les entrées et sorties dmaBuffer fds fournies par l'appelant. Sa sortie JPEG contient une vignette codée, un en-tête EXIF APP1 et des informations connexes.

Les tampons `OutputPacket_t` sont réutilisés en interne. Une fois l'encodage terminé, relâchez la sortie avec `deinitOutputPacket`.

### Exemple d'encodeur {#encoder-example}

```cpp
MpiJpegEncoder encoder;
MpiJpegEncoder::OutputPacket_t pktOut;

memset(&pktOut, 0, sizeof(pktOut));

err = encoder.prepareEncoder();
if (!err) {
    ALOGE("failed to prepare JPEG encoder");
    goto cleanUp;
}

err = encoder.updateEncodeCfg(
    720 /*width*/, 1080 /*height*/, MpiJpegEncoder::INPUT_FMT_YUV420SP);
if (!err) {
    ALOGE("failed to update encode config");
    goto cleanUp;
}

err = encoder.encodeFrame(data, &pktOut);
if (!err) {
    ALOGE("failed to encode packet");
    goto cleanUp;
}

/* TODO - Get diaplay for the PacketOut.
 * - Pakcet address: pktOut.data
 * - Pakcet size: pktOut.size */

/* output buffer count within limits, so release frame buffer if one
frame has been display successful. */
encoder.deinitOutputPacket(&pktOut);

encoder.flushBuffer();
```

## Problèmes de source à vérifier {#source-issues-to-verify}

Les deux exemples conservent les tests `if (!err)` et `goto cleanUp`, même si la convention de retour et l'étiquette de nettoyage ne sont pas définis dans l'extrait. Ce sont des extraits de source, pas des programmes autonomes complets. Les caractères de commentaires `diaplay` et `Pakcet` sont conservés. Vérifier l'utilisation de `OutputFrame_t->outputPhyAddr` pour transporter un fd contre l'en-tête SDK réel; ne pas déduire la sémantique de champ uniquement à partir de son nom.

Référence officielle: [Rockchip MPP](https://github.com/rockchip-linux/mpp), [document ArmSoM](https://docs.armsom.org/).

{% endraw %}
