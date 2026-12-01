---
title: Rockchip Android Multi Audio Guide de développeurs
description: Guide de développeurs audio multi Android Rockchip — V1.0.0
excerpt: Rockchip Android Multi Audio Guide de développeurs
translation_key: 233-rockchip-android-multi-audio
slug: 233-rockchip-android-multi-audio
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
- Audio
- MultiAudio
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Android Multi Audio Guide de développeurs

Texte technique complet de la source chinoise RK-KF-YF-320 V1.0.0 (huit pages). Sa table d'applicabilité dit toutes les versions de puces/toutes les versions du noyau, Android 12: une portée historique, pas l'assurance de compatibilité actuelle. Il n'existe qu'une source chinoise, sans chiffres originaux anglais. La source ne contient pas de bitmaps ou de tables techniques ; tous les enregistrements de commit, les arbres de patch, les configurations, les exemples d'API et les journaux restent modifiables. Le contenu juridique/de contact, le public, la révision et le duplicata sont omis. Aucun exemple, correctifs ou tests matériels n'ont été exécutés.

Les numéros de source retenus : date de couverture précédant quelques dates de commit mai 2022 ; commentaires binaires pour PRIMARY=57 et SPDIF_1=89 ne sont pas en accord avec leurs valeurs décimales ; frameworks/avamedia manque du séparateur habituel de répertoire ; -3.1 , n'a pas de rubrique numérotée correspondante. Aucun hash, valeur de code ou date de commit n'est deviné. L'ordre des appels, les cartes et l'explication du chemin ont été déplacés du formatage de code gris dans la prose traduite. Les extraits de patch conservent l'emballage de la ligne source et ne sont pas vérifiés directement. MultiAudioTest et focusChangeHint = 3 changements de politique de routage/focus; examen du produit plutôt que de les traiter comme des défauts de production.

<!-- source:cn p2 unit:0 -->

## Historique {#background}

<!-- source:cn p2 unit:1 -->

Android mélange des flux audioTrack concurrents par défaut. Même avec plusieurs cartes son, aucune interface prête à l'emploi ne permet à chaque carte de produire simultanément différents sons; AudioPolicy sélectionne la carte la plus prioritaire dans le cadre de sa politique prédéfinie. Android définit plusieurs types d'appareils, mais son code existant ne peut pas distinguer plusieurs cartes du même type, comme plusieurs appareils HDMI. RK a développé MultiAudio pour mieux utiliser les cartes son disponibles et améliorer l'expérience utilisateur.

<!-- source:cn p2 unit:2 -->

## RK MultiAudio {#rk-multiaudio}

<!-- source:cn p2 unit:3 -->

MultiAudio prend en charge la détection de l'insertion/élimination de plusieurs connexions HDMI/DP.

<!-- source:cn p3 unit:4 -->

Il sépare les sorties PRIMARY/HDMI/SPDIF audio; sépare les sorties HDMI_0/HDMI_1/.../HDMI_N et DP_0/DP_1/.../DP_N sorties; sélectionne une carte pour les joueurs tiers par nom de paquet; et fournit des interfaces Java pour la sélection des cartes. Utilisez ces caractéristiques selon les besoins réels.

<!-- source:cn p3 unit:5 -->

### Code SDK requis {#required-sdk-code}

<!-- source:cn p3 unit:6 -->

système/média

<!-- source:cn p3 unit:7 -->

```text
commit 6c0705147c3f3e80d469096eead9bfd23dee7c69 (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Mon Nov 29 10:21:17 2021 +0800

    Audio: Add define for hdmi/hdmi_1/spdif/spdif_1

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I2862278abf20de0e51417564a5e6c15b2b32faed
```

<!-- source:cn p3 unit:8 -->

Cadres/v

<!-- source:cn p3 unit:9 -->

```text
commit d239c978d8b4edfbce0dbaad9a89f7460644b0a9 (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Wed Apr 27 11:20:27 2022 +0800

    MultiAudio: Add route for output of spdif/hdmi/spdif_1/hdmi_1

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I8c24e894682bdb44243d03d5df4f7acd148d307b
```

<!-- source:cn p3 unit:10 -->

cadres/bases

<!-- source:cn p3 unit:11 -->

```text
commit ab4cdd3f83534908b6523d006cf1edc1e33d5396 (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Wed Apr 27 10:48:57 2022 +0800

    Audio: add multiaudio support for tablet

    1. add support for hdmi_1/spdif_1
    2. add plug in/out uevent support for hdmi/hdmi_1/spdif/spdif_1
    3. fix volume ajust and save

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I7c09273791fe95c8853c70b9cd22cace424cc28b
```

<!-- source:cn p3 unit:12 -->

dispositif/puce/commun

<!-- source:cn p4 unit:13 -->

```text
commit eb55d8057b2505ba3adc640e65a23d026f1843e3 (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Mon Nov 29 10:13:49 2021 +0800

    add multiaudio support for tablet

    1. audio_policy: separate hdmi and spdif from primary
    2. audio_policy: add support for hdmi_1 and spdif_1
    3. automake for hdmi/spdif/hdmi_1/spdif_1 hal

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I8a5c7287d6abf14d90eea2ed6d4e8d762e0a667c
```

<!-- source:cn p4 unit:14 -->

fournisseur/puce/commun

<!-- source:cn p4 unit:15 -->

```text
commit efacda0a974fad003eb5d9e08de44642c49a7d8f (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Thu Apr 28 11:28:49 2022 +0800

    vpu: librkmultiaudio: add init version

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I2d3a4973f964c7c8379fa281dedde7bf7b05f3a9
```

<!-- source:cn p4 unit:16 -->

matériel/interfaces

<!-- source:cn p4 unit:17 -->

```text
commit 6d6bdc031705c0560d20bac28ae3cfd758763bc8 (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Wed Apr 27 11:15:20 2022 +0800

    Audio: Add spdif/hdmi/hdmi_1/spdif_1 in devicefactory

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I65802c82f85133cd4a10a78149210bba6f7ca986
```

<!-- source:cn p4 unit:18 -->

matériel/puce à roche/audio

<!-- source:cn p4 unit:19 -->

```text
commit 0ea8e9bb709a7cd576bfe585b60f97b9b250001f (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Thu May 12 16:09:57 2022 +0800

    [MultiAudio]: Add multiaudio support for tablet sdk

    Separating HDMI0/HDMI1/DP0/DP1 to their own hal modules so that they
    can work independently at the same time

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I519802684fb09602954bfdea115a3de891667859
```

<!-- source:cn p4 unit:20 -->

construire/faire

<!-- source:cn p5 unit:21 -->

```text
commit 0a3eb78a77087fffbc3a3e0e45f005661efcf4b1 (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Wed May 11 09:58:00 2022 +0800

    envsetup: Add BOARD_SUPPORT_MULTIAUDIO env definitions

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I2adc1b3fc79ff88eb9a4284a4956f1e341c2e7cf
```

<!-- source:cn p5 unit:22 -->

La source indique que ce code a été fusionné dans le RK Android 12 SDK. Synchronisez le code et vérifiez que les commits ci-dessus sont présents.

<!-- source:cn p5 unit:23 -->

### Patches {#patches}

<!-- source:cn p5 unit:24 -->

Si la synchronisation du code est peu pratique, appliquez les correctifs ci-dessous dans leurs répertoires correspondants.

<!-- source:cn p5 unit:25 -->

```text
➜  patch tree
.
├── build
│   └── make
│       └── 0001-envsetup-Add-BOARD_SUPPORT_MULTIAUDIO-env-definition.patch
├── device
│   └── rockchip
│       └── common
│           └── 0001-add-multiaudio-support-for-tablet.patch
├── frameworks
│   ├── av
│   │   └── 0001-MultiAudio-Add-route-for-output-of-spdif-hdmi-spdif_.patch
│   └── base
│       └── 0001-Audio-add-multiaudio-support-for-tablet.patch
├── hardware
│   ├── interfaces
│   │   └── 0001-Audio-Add-spdif-hdmi-hdmi_1-spdif_1-in-devicefactory.patch
│   └── rockchip
│       └── audio
│           └── 0001-MultiAudio-Add-multiaudio-support-for-tablet-sdk.patch
├── system
│   └── media
│       └── 0001-Audio-Add-define-for-hdmi-hdmi_1-spdif-spdif_1.patch
└── vendor
    └── rockchip
        └── common
            └── 0001-vpu-librkmultiaudio-add-init-version.patch
```

<!-- source:cn p5 unit:26 -->

### Construisez le commutateur {#build-switch}

<!-- source:cn p5 unit:27 -->

MultiAudio est activé par défaut dans le SDK. Désactiver en changeant BOARD_SUPPORT_MULTIAUDIO dans le périphérique/rockchip/common.

<!-- source:cn p5 unit:28 -->

```text
diff --git a/BoardConfig.mk b/BoardConfig.mk
index 0ddef35..858698f 100755
--- a/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -412,7 +412,7 @@ BOARD_USER_FAKETOUCH ?= true
 endif

 ifeq ($(TARGET_BOARD_PLATFORM_PRODUCT), tablet)
-BOARD_SUPPORT_MULTIAUDIO ?= true
+BOARD_SUPPORT_MULTIAUDIO ?= false
 endif

 #for Camera autofocus support
```

<!-- source:cn p6 unit:30 -->

### Invocation et essais {#invocation-and-testing}

<!-- source:cn p6 unit:31 -->

La sélection des cartes son est contrôlée par AudioSessionId:

<!-- source:cn p6 unit:32 -->

```text
typedef enum {
    PRIMARY        = 57,//1110001
    HDMI           = 65,//1000001 //hdmi0
    SPDIF          = 73,//1001001 //dp0
    HDMI_1         = 81,//1010001 //hdmi1
    SPDIF_1        = 89,//1111001 //dp1
}multi_audio_device_t;
```

<!-- source:cn p6 unit:33 -->

Appeler l'interface Java

<!-- source:cn p6 unit:34 -->

```text
MediaPlayer mp = new MediaPlayer();
mp.setAudioSessionId(audioSessionId);
mp.setDataSource(...);
```

<!-- source:cn p6 unit:34note -->

Appelez setAudioSessionId avant setDataSource. Sélection de la sortie: 57 = haut-parleur, 65 = hdmi, 73 = dp, 81 = hdmi_1, 89 = dp_1.

<!-- source:cn p6 unit:35 -->

Sélection par nom de paquet app: les correctifs incluent les cas de test. Pour tester, activez MultiAudioTest sous frameworks/av.

<!-- source:cn p6 unit:36 -->

```text
diff --git a/media/libaudioclient/include/media/AudioTrack.h
b/media/libaudioclient/include/media/AudioTrack.h
index 53b0be725e..b46a941fe3 100644
--- a/media/libaudioclient/include/media/AudioTrack.h
+++ b/media/libaudioclient/include/media/AudioTrack.h
@@ -35,7 +35,7 @@
 #include "android/media/IAudioTrack.h"
 #include "android/media/IAudioTrackCallback.h"

-#define MultiAudioTest 0
+#define MultiAudioTest 1
 namespace android {

 using content::AttributionSourceState;
```

<!-- source:cn p7 unit:37 -->

RockVideoPlayer et gallery3d sont construits. Installez également le tiers mxplayer et l'application multi-affichage ; leurs installateurs sont inclus dans le paquet patch. Le boîtier de test relie les applications aux cartes : RockVideoPlayer vidéo audio utilise hdmi, gallery3d utilise hdmi_1, et mxplayer utilise haut-parleur. Ils peuvent jouer simultanément.

<!-- source:cn p7 unit:38note -->

La source localise cette implémentation à frameworks/avmedia/libaudioclient/AudioTrack.cpp. Adaptez le code à vos exigences.

<!-- source:cn p7 unit:38 -->

```text
#if MultiAudioTest
            String8 tmp = String8(mPackageName);
            if (strstr(tmp.string(), "RockVideoPlayer")) {
                sessionid = (audio_session_t)65;
            } else if (strstr(tmp.string(), "gallery3d")) {
                sessionid = (audio_session_t)81;
            } else if (strstr(tmp.string(), "mxtech")) {
                sessionid = (audio_session_t)57;
            }
#endif
```

<!-- source:cn p7 unit:40 -->

Utilisez multi-affichage pour placer des applications sur différents écrans. Définissez la propriété suivante pour que la souris puisse se déplacer entre les écrans et contrôler la lecture.

<!-- source:cn p7 unit:41 -->

```text
setprop sys.mouse.presentation 1
```

<!-- source:cn p7 unit:42 -->

Android audio focus peut interrompre la lecture lorsque plusieurs applications jouent de la vidéo sur plusieurs écrans. Appliquer les frameworks/base patch suivants:

<!-- source:cn p7 unit:43 -->

```text
diff --git
a/services/core/java/com/android/server/audio/MediaFocusControl.java
b/services/core/java/com/android/server/audio/MediaFocusControl.java
index 9548ada14b8e..d82eb3311aeb 100644
--- a/services/core/java/com/android/server/audio/MediaFocusControl.java
+++ b/services/core/java/com/android/server/audio/MediaFocusControl.java
@@ -899,6 +899,7 @@ public class MediaFocusControl implements
PlayerFocusEnforcer {
                     + " flags=0x" + Integer.toHexString(flags)
                     + " sdk=" + sdk))
                 .printLog(TAG));
+        focusChangeHint = 3;
         // we need a valid binder callback for clients
         if (!cb.pingBinder()) {
             Log.e(TAG, " AudioFocus DOA client for requestAudioFocus(),
aborting.");
```

<!-- source:cn p7 unit:44 -->

## Déboguement {#debugging}

<!-- source:cn p7 unit:45 -->

### Liste des cartes son {#list-sound-cards}

<!-- source:cn p8 unit:46 -->

```text
cat proc/asound/cards
```

<!-- source:cn p8 unit:47 -->

```text
rk3588_s:/ # cat proc/asound/cards

 0 [rockchipes8388 ]: rockchip-es8388 - rockchip-es8388
                      rockchip-es8388
 1 [rockchiphdmiin ]: rockchip_hdmiin - rockchip,hdmiin
                      rockchip,hdmiin
 2 [rockchiphdmi0  ]: rockchip-hdmi0 - rockchip-hdmi0
                      rockchip-hdmi0
 3 [rockchiphdmi1  ]: rockchip-hdmi1 - rockchip-hdmi1
                      rockchip-hdmi1
```

<!-- source:cn p8 unit:48 -->

### Essai du pilote {#test-the-driver}

<!-- source:cn p8 unit:49 -->

Pour tester RK3588 hdmi0, appelé section 3.1 dans la source, obtenir un fichier WAV et exécuter:

<!-- source:cn p8 unit:50 -->

```text
tinyplay xxx.wav -D 2 -d 0
```

<!-- source:cn p8 unit:51 -->

Le son normal indique que le pilote de la carte son hdmi0 fonctionne.

{% endraw %}
