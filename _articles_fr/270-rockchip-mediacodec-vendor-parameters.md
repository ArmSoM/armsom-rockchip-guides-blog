---
title: Paramètres du fournisseur de Rockchip Android MediaCodec
description: Paramètres du fournisseur de Rockchip Android MediaCodec
excerpt: Paramètres du fournisseur de Rockchip Android MediaCodec
translation_key: 270-rockchip-mediacodec-vendor-parameters
slug: 270-rockchip-mediacodec-vendor-parameters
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

Basé sur la source chinoise RK-SM-YF-E12 V1.0.0, cet article couvre toutes les extensions de décodeur et d'encodeur. La source utilise Codec2 sur Android 12 ou plus tard et liste Linux 4.19, 5.10 et 6.1; le tunnelage nécessite également le noyau ≥ 5.10. Sa déclaration --tous les chips-- décrit la plateforme, pas le support vérifié sur chaque ArmSoM. Correspondez au SoC, BSP Android, pilotes et interfaces. Aucune validation matérielle n'a été effectuée; les chiffres de performance sont des demandes de paiement. Le seul diagramme technique a déjà des étiquettes en anglais et est conservé dans les quatre langues.

## 1 Extensions de décoder {#1-decoder-extensions}

### 1.1 Décodage à faible latence {#11-low-latency-decoding}

Affiche rapidement pour une opération en temps réel en permettant un examen interne rapide du cadre et en ignorant l'ordre de référence. Cela convient à la coulée sensible à la latence et en streaming en direct. Le mode est -- une entrée, une sortie et est inadapté pour les flux d'images B : leurs références avant/arrière peuvent causer une sortie hors-commande.

```java
mediaFormat.setInteger("low-latency", 1);
```

```cpp
c2_info("enable lowLatency, enable mpp fast-out mode");
```

Le journal précédent confirme l'activation.

### 1.2 Tunnel multimédia {#12-multimedia-tunneling}

Le décodeur établit un tunnel direct pour le pilote d'affichage, contournant Android SurfaceFlinger. La lecture à haut débit/à haut taux d'images évite les frais généraux d'affichage-cadre et libère les ressources; la sortie à faible latence se synchronise directement au VOP. Voir [Tunnel multimédia Android](https://source.android.google.cn/docs/devices/tv/multimedia-tunneling?hl=zh-cn).

#### Configuration du lot {#patch-configuration}

Un noyau ≥ 5.10 est nécessaire. Activez d'abord `rkvtunnel` dans le tableau DTS:

```diff
diff --git a/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi b/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
index 8c1d0f37b8a3..8bd65c9ed85b 100644
--- a/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
@@ -846,6 +846,10 @@ &usbhost_dwc3_0 {
     status = "disabled";
 };
+&rkvtunnel {
+    status = "okay";
+};
+
 /* vp0 & vp3 are not used on this board */
 &vp0 {
     /delete-property/ rockchip,plane-mask;
```

Suivant déclarer la capacité de lecture en tunnel dans `media_codecs.xml`. Cet exemple de RK3588 AVC doit être adapté à la puce et au décodeur correspondants.

```diff
~/3_android_14/vendor/rockchip/common/vpu/etc$ git diff .
diff --git a/vpu/etc/media_codecs_c2_rk3588.xml b/vpu/etc/media_codecs_c2_rk3588.xml
index 28c1f947..d01da2d5 100644
--- a/vpu/etc/media_codecs_c2_rk3588.xml
+++ b/vpu/etc/media_codecs_c2_rk3588.xml
@@ -20,6 +20,7 @@
 </Settings>
 <Decoders>
     <MediaCodec name="c2.rk.avc.decoder" type="video/avc">
+        <Feature name="tunneled-playback" required="true"/>
         <Alias name="OMX.rk.video_decoder.avc" />
         <Limit name="size" min="64x64" max="7680x4320" />
         <Limit name="alignment" value="2x2" />
```

#### Demande {#application}

Les modes de synchronisation listés sont AUDIO_HW_SYNC, HW_AV_SYNC et REALTIME; les deux premiers dépendent du pilote de tuner système. L'implémentation décrite ne prend en charge que le rendu en temps réel : prioriser la latence et afficher chaque sortie décodée immédiatement. Pseudocode:

```java
// 1. get tunneled codec name
format.setFeatureEnabled(MediaCodecInfo.CodecCapabilities.FEATURE_TunneledPlayback, true);
MediaCodecList mcl = new MediaCodecList(MediaCodecList.ALL_CODECS);
String codecName = mcl.findDecoderForFormat(format);
// 2. start tunneled video playback
MediaCodec mCodec = MediaCodec.createByCodecName(codecName);
mCodec.configure(format, mSurface, null, 0);
mCodec.start();
while (!isEOS) {
    int inIndex = mCodec.dequeueInputBuffer(0);
    if (inIndex >= 0) {
        ByteBuffer buffer = mCodec.getInputBuffer(inIndex);
        int sampleSize = mExtractor.readSampleData(buffer, 0);
        if (sampleSize > 0) {
            mCodec.queueInputBuffer(inIndex, 0, sampleSize,
                mExtractor.getSampleTime(), 0);
            mExtractor.advance();
        } else {
            mCodec.queueInputBuffer(inIndex, 0, 0,
                0, MediaCodec.BUFFER_FLAG_END_OF_STREAM);
            isEOS = true;
        }
    }
}
mCodec.stop();
mCodec.release();
```

### 1.3 Ignorer les contrôles de continuité des séquences de trame H264 {#13-ignore-h264-frame-sequence-continuity-checks}

Les flux de conférences ou de surveillance en temps réel peuvent perdre des cadres ou des paquets. Par défaut, le POC discontinue marque l'ensemble des erreurs de GOP et rejette ses images d'erreur jusqu'à l'image clé suivante. Correction d'erreur matérielle peut parfois récupérer une perte légère, permettant de désactiver la vérification. Une grave perte continue de causer la corruption. La vérification POC est un comportement standard de décodage, donc c'est une option utilisateur explicite. Pour les bégaiements causés par une perte légère, utilisez le réglage ci-dessous et confirmez son log.

```cpp
mediaFormat.setInteger("vendor.disable-dpb-check.value", 1);
c2_info("disable poc discontinuous check");
```

## 2 Extensions d'encodeur {#2-encoder-extensions}

### 2.1 Codage évolutif temporal (CTVT) {#21-temporal-scalable-coding-tsvc}

SVC divise la vidéo en couches combinées pour différents niveaux de qualité, ajoutant des détails tels que la résolution ou la douceur de mouvement. Décoder la couche de base sur les réseaux pauvres et les couches d'amélioration sur les bons réseaux. Les erreurs peuvent être traitées en réduisant progressivement la résolution et le taux d'image; la source réclame une tolérance de 20 % de perte de paquets. Son énoncé selon lequel les couches inférieures utilisent des informations de couche supérieure pour la détection/correction d'erreurs est conservé comme description de source, et non vérifié indépendamment. SVC est utilisé dans la surveillance et la conférence, y compris Tencent Rooms et Microsoft Teams. Rockchip implémente TSVC avec 2–4 couches; l'exemple en sélectionne trois. Vérifier à travers les journaux ou le bitstream généré.

```cpp
mediaFormat->setString("ts-schema", "android.generic.3");
c2_info("setupTemporalLayers: layers %d", layerCount);
```

### 2.2 Plage de PQ {#22-qp-range}

Le QP varie de 1 à 51. Un QP inférieur améliore généralement la qualité à un débit supérieur; un QP plus élevé diminue les deux. Équilibrez la qualité et la taille du fichier. L'exemple utilise 10–40 pour les cadres I et 10–30 pour les cadres P; vérifier par log ou bitstream.

```cpp
mediaFormat->setInt32("video-qp-i-min", 10);
mediaFormat->setInt32("video-qp-i-max", 40);
mediaFormat->setInt32("video-qp-p-min", 10);
mediaFormat->setInt32("video-qp-p-max", 30);
c2_info("setupQp: qpInit %d i %d-%d p %d-%d", qpInit, iMin, iMax, pMin, pMax);
```

### 2.3 Rotation {#23-rotation}

Les angles supportés sont de 90, 180 et 270 degrés. Cet exemple fait tourner la sortie dans le sens des aiguilles d'une montre de 90 degrés; confirmez à travers le journal.

```cpp
mediaFormat->setInt32("rotation", 90);
c2_info("setupRotation: degrees %d", degrees);
```

### 2.4 Écaillage {#24-scaling}

Le matériel encodeur lui-même ne réalise pas cette mise à l'échelle. RGA préprocéde l'entrée, augmentant potentiellement légèrement le temps d'encodage. Exemple pour la sortie 720P :

```cpp
mediaFormat->setInt32("vendor.input-scalar.width", 1280);
mediaFormat->setInt32("vendor.input-scalar.height", 720);
c2_info("setupBaseCodec: coding %s w %d h %d hor %d ver %d",
        toStr_Coding(mCodingType), mSize->width, mSize->height, mHorStride,
        mVerStride);
```

### 2.5 Tranches multiples {#25-multiple-slices}

La source décrit les macroblocs (MB) comme l'unité de codage minimale H264/H265 : les MB consécutifs forment une tranche produisant une NALU. Par défaut, un cadre occupe une tranche. Une tranche tient tout ou partie d'un cadre et peut être divisée par un nombre de MB ou des octets cumulatifs. Chacun ajoute son propre en-tête, donc la division plus fine augmente le débit. Vérifiez cette terminologie macrobloc par rapport à la norme de codec actuelle.

Les utilisations comprennent : (1) les limites de MTU, comme les paquets de 1500 octets; (2) l'encodage simultané de tranche sur des encodeurs multicore tels que RK3588; (3) les régions de correction plus petites et le coût inférieur sous perte de réseau. Le fractionnement par octets est supporté par défaut :

```cpp
mediaFormat->setInt32("vendor.slice-size.value", 1500);
c2_info("setupSliceSize: slice-size %d", c2Size->value);
```

### 2.6 Reencodage des cadres surdimensionnés {#26-re-encoding-oversized-frames}

Les grands cadres pèsent sur le réseau; cette option lisse le débit, mais plus de rétoirs peuvent augmenter le temps par cadre. La source dit -au plus trois retries - mais utilise `1500` dans le code. Ce conflit est préservé; vérifiez le SDK plutôt que de le traiter comme un réglage à trois essais vérifié.

```cpp
mediaFormat->setInt32("vendor.reenc-times.value", 1500);
c2_info("setupReencTimes: reenc-times %d", reencTime->value);
```

### 2.7 Codage intelligent sur RK3576/RK3588 {#27-smart-encoding-on-rk3576rk3588}

Conçu pour économiser la bande passante et améliorer la qualité:

- 1.0 adapte la quantification en utilisant la complexité inter/intra-cadre, la part de ROI et le débit minimal/maximum.
- 2.0 ajoute des statistiques plus riches et un contrôle de vitesse plus stable pour les scènes statiques, faiblement texturées.
- 3.0 utilise les réseaux neuronaux pour identifier les rapports d'intérêt et améliorer la qualité.

La source limite la prise en charge de RK3576/RK3588. Les paramètres MediaCodec exposent 1.0 et 2.0; les améliorations de débit revendiquées sont 21%+, 855%+ et 90%+ pour les scènes de grande motion, de petite émotion et statique. Ce ne sont pas des mesures ArmSoM. L'exemple donne la priorité à la qualité dans les scènes de mouvement.

```cpp
mediaFormat->setInt32("vendor.super-encoding-mode.value", 1);
// 设置值：
// 1 ===== 普通运动场景，画质优先，追求更高的 psnr 和 vmaf 值
// 2 ===== 普通运动场景，码率优先，追求更高的视频压缩率
// 3 ===== IPC 相对静止场景，画质优先，追求更高的 psnr 和 vmaf 值
// 4 ===== IPC 相对静止场景，码率优先，追求更高的视频压缩率
c2_info("setupSuperMode: setup super mode %d", superMode);
```

Modes 1/2 prioriser la qualité/bitrate pour le mouvement ordinaire; modes 3/4 prioriser la qualité/bitrate pour les scènes de CIB relativement statiques. La priorité de qualité cible des objectifs plus élevés de RPFP/AFVM; la priorité de débit cible une compression accrue.

### 2.8 Certification du protocole Microsoft MVCT {#28-microsoft-mvct-protocol-certification}

![Architecture d'extension MVCT (figure anglaise dans le PDF chinois)](/docs/rockchip-mediacodec-vendor-parameters/images/pdf-p08-1.webp)

Architecture d'extension MVCT (figure anglaise dans le PDF chinois)

MVCT (Microsoft Codec Validation Tool) est la partie codec-protocole de la certification Teams, couvrant TSVC, cadres de référence longs/courts, QP par image, plusieurs tranches et bitrate/résolution dynamique. La certification est exigeante et longue, avec des exigences multimédias, de caméra et audio:

1. MVCT: implémenter des extensions, ajouter des informations NAL préfixes codées et passer la suite complète.
2. VCT: codecs et affichages concomitants test de stress tout en maintenant des performances normales, l'utilisation du processeur et la consommation de mémoire.
3. Certification du matériel: audio, caméras, optique et matériel connexe.

La source indique que RK3588, RK3399 et PX30 prennent en charge les protocoles et les dispositifs Teams pertinents, avec RK3588 inclus parmi les puces domestiques recommandées par Microsoft. Ceci ne certifie pas un produit ArmSoM. La source l'épelle également MCVT ; son lien d'outil est conservé.

[Outil d'essai de la MVCT (lien source)](https://install.appcenter.ms/orgs/ic3-media-platform/apps/microsoft-codec-validation-tool-mcvt/distribution_groups/external%20partners) · [Documentation ArmSoM](https://docs.armsom.org/)

{% endraw %}
