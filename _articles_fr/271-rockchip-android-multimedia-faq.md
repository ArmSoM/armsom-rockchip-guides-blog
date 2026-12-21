---
title: 'FAQ multimédia Android Rockchip: codecs, performances et applications'
description: 'FAQ multimédia Android Rockchip: codecs, performances et applications'
excerpt: 'FAQ multimédia Android Rockchip: codecs, performances et applications'
translation_key: 271-rockchip-android-multimedia-faq
slug: 271-rockchip-android-multimedia-faq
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

Contenu technique complet du chinois RK-PC-YF-310 V1.0.2. La liste de Linux4.19/5.10; le corps couvre également Linux4.4 et Android7.1–12+ branches. -Toutes les puces de la source n'établissent pas de support pour chaque ArmSoM. Match SoC, SDK/BSP, composants du noyau et des médias; référence de la plate-forme seulement, sans test matériel. Aucun PDF en anglais n'est fourni, de sorte que toutes les traductions conservent les chiffres de source chinoise identifiés. Les spécifications/performances sont des valeurs de source, et non des mesures ArmSoM.

## 1 Médias généraux {#1-general-media}

### 1.1 Défaut de lecture {#11-playback-failure}

#### 1.1.1 Caractéristiques {#111-specifications}

Utilisez MediaInfo sur Windows/Linux pour inspecter codec, résolution, débit, type de balayage et profondeur de bits. Comparer la fiche technique/le repère de codec, les références nécessaires pour la capacité de puce; obtenir les données auprès du fournisseur si elles manquent.

![Source figure 1, page 3 (PDF chinois)](/docs/rockchip-android-multimedia-faq/images/pdf-p03-1.webp)

Source figure 1, page 3 (PDF chinois)

#### 1.1.2 Présentation des licences {#112-format-licensing}

La source dit que sa plateforme omet les formats audio mlp, ac3, eac3, dts, dsp, heaac et autres formats liés à Dolby, et vidéo divx, xvid, rmvb, vp6, vc1, svq et ISO Blu-ray pour des raisons de licence. Ceci décrit la source SDK, pas les conseils juridiques actuels.

### 1.2 Tableaux des capacités {#12-capability-tables}

Les valeurs de la source sont les suivantes. La charge de CPU/DDR peut réduire les performances réelles; ce ne sont pas des garanties de cohérence universelles.

#### 1.2.1 Décodage {#121-decoding}

|SoC|H264|H265|VP9|JPEG|
|---|---|---|---|---|
|RK3588|7680x4320@30f|7680x4320@60f|7680x4320@60f|1920x1080@280f|
|RK3576|4096x2304@60f|4096x2304@60f|4096x2304@60f|3840x2160@90f|
|RK3562|1920x1080@60f|4096x2304@30f|4096x2304@30f|1920x1080@60f|
|RK3528|4096x2304@30f|4096x2304@60f|4096x2304@60f|1920x1080@120f|
|RK356X|4096x2304@30f|4096x2304@60f|4096x2304@60f|1920x1080@80f|
|RK3399|4096x2304@30f|4096x2304@60f|4096x2304@60f|1920x1080@30f|
|RK3328|4096x2304@30f|4096x2304@60f|4096x2304@60f|1920x1080@30f|
|RK3288|3840x2160@30f|4096x2304@60f|N/A|1920x1080@30f|
|RK3358/PX5|4096x2160@25f|4096x2304@60f|N/A|1920x1080@30f|
|RK3326/PX30|1920x1080@60f|1920x1080@60f|N/A|1920x1080@30f|
|RK312X|1920x1080@60f|1920x1080@60f|N/A|1920x1080@30f|

Notes: RK3588 prend également en charge AVS2 7680x4320@60f et AV1 3840x2160@60f; RK3528 prend en charge AVS2 4096x2160@60f. RK3562 manque mpeg1/2/4, vp8 et h263; d'autres puces listées les supportent jusqu'à 1080P. La ligne de décodage RK3358/PX5 diffère de l'encodage RK3368/PX5; conservé pour vérification.

#### 1.2.2 Codage {#122-encoding}

|SoC|H264|H265|VP8|JPEG|
|---|---|---|---|---|
|RK3588|7680x4320@30f|7680x4320@30f|1920x1080@30f|3840x2160@30f|
|RK3576|3840x2160@60f|3840x2160@60f|N/A|3840x2160@160f|
|RK3562|1920x1080@30f|N/A|N/A|N/A|
|RK3528|1920x1080@60f|1920x1080@60f|N/A|3840x2160@30f|
|RK356X|1920x1080@60f|1920x1080@60f|1920x1080@30f|1920x1080@60f|
|RK3399|1920x1080@30f|N/A|1920x1080@30f|1920x1080@30f|
|RK3328|1920x1080@30f|1920x1080@30f|1920x1080@30f|1920x1080@30f|
|RK3288|1920x1080@30f|N/A|1920x1080@30f|1920x1080@30f|
|RK3368/PX5|1920x1080@30f|N/A|1920x1080@30f|1920x1080@30f|
|RK3326/PX30|1920x1080@30f|N/A|1920x1080@30f|1920x1080@30f|
|RK312X|1920x1080@30f|N/A|1920x1080@30f|1920x1080@30f|

### 1.3 Fréquence VPU {#13-vpu-frequency}

VPU est l'unité vidéo matérielle. L'augmentation du VPU/DRD peut aider les goulots d'étranglement, mais les horloges excessives affectent la stabilité; essai avant intégration. Référence de DDR: SDK RKDocs/common/DDR/Rockchip-Developer-Guide-DDR/.

#### 1.3.1 Demande {#131-query}

Utilisez le chat /d/clk/clk_summary et ces nœuds:

|SoC|h264_dec|h265_dec|vp9_dec|jpeg_dec|h264_enc|h265_enc|
|---|---|---|---|---|---|---|
|RK3588|rkvdec|rkvdec|rkvdec|jpeg_decoder|rkvenc|rkvenc|
|RK3576|rkvdec|rkvdec|rkvdec|JPEG|VÉPUS|VÉPUS|
|RK3562|rkvdec|rkvdec|rkvdec|jdec|rkvenc|×|
|RK3528|rkvdec|rkvdec|rkvdec|jpeg_decoder|rkvenc|rkvenc|
|RK356X|rkvdec|rkvdec|rkvdec|jdec|rkvenc|rkvenc|
|RK3399|VU|VU|VU|vcodec|vcodec|×|
|RK3328|rkvdec|rkvdec|rkvdec|vpu|h264|h265|
|RK3288|vcodec|chevv|×|×|vcodec|×|
|RK3368/PX5|vidéo|vidéo|×|vidéo|vidéo|×|
|RK3326/PX30|vpu|vpu|×|vpu|vpu|×|
|RK312X|VDPU|VDPU|×|VDPU|VDPU|×|

```sh
cat /d/clk/clk_summary | grep rkvdec // <aclk_rkvdec0> <aclk_rkvdec1>
cat /d/clk/clk_summary | grep vcodec // <aclk_vcodec>
cat /d/clk/clk_summary | grep h265 // <aclk_h265>
```

Ci-dessus: code RK3588 H264, code RK3288 H264, code RK3328 H265. Les annotations source // ne sont pas des commentaires shell; n'exécutent que des parties de commande.

#### 1.3.2 Changement {#132-change}

Exemple Linux4.4(Android7.1–9.0)500M; la fréquence par IP n'est pas prise en charge.

```diff
--- a/drivers/video/rockchip/vcodec/vcodec_service.c
+++ b/drivers/video/rockchip/vcodec/vcodec_service.c
@@ -2307,6 +2307,7 @@ static void vcodec_set_freq_default(struct vpu_service_info
*pservice,
{
enum VPU_FREQ curr = atomic_read(&pservice->freq_status);
+ reg->freq = VPU_FREQ_500M;
if (curr == reg->freq)
return;
```

Linux4.19/5.10(Android10+) utilise des nœuds DTSI ou temporaires. L'intro source indique RK3399 -.above4K-. mais le seuil est1920x1088=20888960, avec des virgules supplémentaires dans DTS. Préserver et vérifier par rapport à SDK. Les taux normaux s'appliquent en dessous du seuil, les taux avancés ci-dessus.

```dts
<rk3399.dtsi>
rkvdec: rkvdec@ff660000{
clock-names = "aclk_vcodec", "hclk_vcodec",
"clk_cabac", "clk_core",;
rockchip,normal-rates = <297000000>, <0>,
<297000000>, <297000000>, ;
rockchip,advanced-rates = <500000000>, <0>,
<500000000>, <500000000>;
rockchip,default-max-load = <2088960>; // 1920x1088
};
```

```sh
echo 500000000 > /proc/mpp_service/rkvdec/aclk
echo 500000000 > /proc/mpp_service/rkvdec/clk_core
echo 500000000 > /proc/mpp_service/rkvdec/clk_cabac
```

### 1.4 Capturer l'entrée/sortie {#14-capture-inputoutput}

Enregistrer les données pour isoler les images corrompues/vertes. Applications MediaCodec enregistrer l'entrée encoder/decoder avant queueInputBuffer; lire la sortie encodée après dequeueOutputBuffer, et décoder la sortie seulement sans Surface. Préparer le répertoire framework, puis sélectionner par version:

```sh
setenforce 0
mkdir /data/video/
```

Codec2 Android12+:

```sh
setprop vendor.dump.c2.log 0x000000f0
```

Android11 et OMX antérieurs:

```sh
// 解码 dec_in*.bin
setprop vendor.omx.vdec.debug 0x01000000
setprop record_omx_dec_in 1
// 编码 enc_in*.bin enc_out*.bin
setprop vendor.omx.venc.debug 0x03000000
setprop record_omx_enc_in 1
setprop record_omx_enc_out 1
```

Si /data/video/ reste vide, utilisez les commutateurs de bibliothèque de niveau inférieur:

```sh
setenforce 0
mkdir /data/video/
setprop mpp_dump_in /data/video/mpp_dec_in.bin
setprop mpp_dump_out /data/video/mpp_dec_out.bin
setprop vendor.mpp_dump_in /data/video/mpp_dec_in.bin
setprop vendor.mpp_dump_out /data/video/mpp_dec_out.bin
setprop mpp_debug 0x600 && setprop vendor.mpp_debug 0x600
```

### 1.5 Flux concomitants {#15-concurrent-streams}

Convertir RK3399 H264 4096x2304@30fps en1080P@30fps:

```text
(4096x2304x30) / (1920x1088x30) = 4.5
```

Tourner à 4; les frais généraux augmentent avec le nombre de cours d'eau. La source revendique4 dans toutes les conditions en utilisant des matériaux à débit élevé extrême, mais la charge du système est toujours importante; il ne s'agit pas d'une garantie ArmSoM. rkvdec sur RK3588/RK356X/RK3399/RK3328 peut dépasser l'estimation pour les H264/H265/VP9 ordinaires, p.ex. RK3399 peut atteindre8. Évaluer(1)l'heure de la période de temps du noyau,(2)les horloges VPU/DDR,(3)les modifications VPU par1.3,(4)Tayonnage DDR.

```sh
echo 0x0100 > /sys/module/rk_vcodec/parameters/mpp_dev_debug
cat /proc/kmsg
```

Au-dessus de4.19/5.10(Android10+); pour4.4(Android7.1-9):

```sh
echo 0x0100 > /sys/module/rk_vcodec/parameters/debug
cat /proc/kmsg
```

Huit flux de 30fps permettent1000/(8*30) -4.16ms; ignorant les pertes de pipeline, cible de moins de 4ms/frame. Si elle est insuffisante, évaluer la salle de tête de l'horloge et procéder à un nouveau test.

```sh
/* VPU 频率 */
$ cat /d/clk/clk_summary | grep vdu <aclk_vdu> rk3399
$ cat /d/clk/clk_summary | grep rkvdec <aclk_rkvdec> rk3588\rk3328\rk356x
/* DDR 频率 */
$ cat /sys/class/devfreq/dmc/cur_freq
```

```sh
echo performance > /sys/class/devfreq/dmc/governor
```

### 1.6 CPU élevé {#16-high-cpu}

Les lectures/écritures consomment aussi le CPU. Processus étroit→fil→fonction. Exécuter adb shell buspeedbox top; source com.quectel.quecencdectester utilise47,8%. Inspecter les threads; les threads d'application nécessitent une analyse d'application, les threads framework vont à Redmine. La source de codecLooper multistream domine le processeur.

```sh
adb shell busybox top
top -H -p $(pidof com.quectel.quecencdectester)
```

![Source figure 1, page 9 (PDF chinois)](/docs/rockchip-android-multimedia-faq/images/pdf-p09-2.webp)

Source figure 1, page 9 (PDF chinois)

![Source figure 2, page 9 (PDF chinois)](/docs/rockchip-android-multimedia-faq/images/pdf-p09-3.webp)

Source figure 2, page 9 (PDF chinois)

Android Studio TraceView/Systrace sont des options; la source utilise SDK simpleperf pour les fonctions. Enregistrer PID1349 pour 10secondes, puis rapporter:

```sh
simpleperf record -o /sdcard/perf.data -g -p 1349 --duration 10
simpleperf report -i /sdcard/perf.data -g caller > /sdcard/perfdata
```

![Source figure 1, page 10 (PDF chinois)](/docs/rockchip-android-multimedia-faq/images/pdf-p10-4.webp)

Source figure 1, page 10 (PDF chinois)

Source CodecLooper utilise15,31%, principalement libyuv::X420ToI420. BufferMode copie la sortie DMA de l'application, qui ne peut pas la consommer directement. L'article2.5 remplace la copie du CPU par RGA. Appliquer la même analyse ailleurs.

### 1.7 Fuites de mémoire {#17-memory-leaks}

La mémoire disponible se rétrécit jusqu'à ce que OOM/reboot. Comparez meminfo avant/après; le processus en constante croissance RSS/PSS suggère une fuite.

```sh
dumpsys meminfo
showmap $(pidof xxx)
```

les listes de cartes de la carte; les RSS/PSS sont inK . dmabuf utilise l'ion/DRM/ dmaBufferHeap pour décoder/afficher la copie zéro; vérifier l'attribution/libérer à l'initialisation, la destruction et l'information-changement. malloc vient d'alloc/malloc et prend en charge Malloc Debug. /dmabuf indique DMA; malloc ou anon:scudo indique malloc.

![Source figure 1, page 11 (PDF chinois)](/docs/rockchip-android-multimedia-faq/images/pdf-p11-5.webp)

Source figure 1, page 11 (PDF chinois)

Malloc Debug diagnostique les fuites natives, la corruption et les libertés; voir bionic/libc/malloc_debug/README.md. Exemple myTest :

```sh
adb shell stop
adb shell setprop libc.debug.malloc.program myTest
adb shell setprop libc.debug.malloc.options backtrace
adb shell start
#开始测试复现问题...
kill -9 $(pidof myTest)
```

Snapshot source /data/local/tmp/backtrace_heap.3302.txt utilise PID3302, tandis que l'exemple d'analyse utilise3378; utilisez le fichier réel. $(OUT) est la notation source; vérifiez le contexte d'exécution. Corriger la fuite des piles out_heap.

```sh
python development/scripts/native_heapdump_viewer.py --symbols $(OUT)/symbols backtrace_heap.3378.txt > out_heap.txt
```

### 1.8 Démo hardware JPEG {#18-hardware-jpeg-demo}

Native MediaCodec manque JPEG; utiliser matériel/puce/libhwjpeg enveloppant MPP JPEG. MpiJpegEncoder encodes,MpiJpegDécoder des décodages, y compris l'implémentation d'images/MJPEG. src, les en-têtes inclus, les exemples de test; voir readme.txt.

## 2 Questions relatives au codec {#2-codec-issues}

### 2.1 Synchronisation entre brouillage et A-V {#21-stuttera-v-sync}

Collectez displayFPS et le temps de la trame du noyau :

```sh
setprop debug.sf.fps 1
logcat -c ;logcat | grep mFps
```

Les commandes de synchronisation du noyau en1.5:4.19/5.10 utilisent mpp_dev_debug,4.4 utilise debug.

1. Vérifier le décodage du matériel : les applications peuvent utiliser un logiciel. Vérifiez le format Logcat/les spécifications et les paramètres du lecteur. Les journaux de synchronisation du noyau du matériel indiquent le décodage du matériel; l'absence suggère un logiciel dans le flux de travail source.
2. Décodage/affichage séparé: pour les sources supportées, moins de 33ms à30fps ou 16ms à60fps avec des points bégaiements d'abord à la composition.
3. Vérifiez l'affichage rafraîchissement: DTS incorrect réduit l'efficacité de HWC; typiquement60fps:

```text

```

```text
clock-frequency = (hactive + hback-porch + hfront-porch + hsync-len) * (vactive + vback-porch + vfrontporch + vsync-len) * fps
```

La formule vfrontporch diffère de la commune vfront-porch; vérifier la liaison. Avec le rafraîchissement correct, vérifiez la rotation, trop de couches de surface et des formats non pris en charge. Recueillir des registres de composition/HWC pour les ingénieurs:

```sh
dumpsys SurfaceFlinger
adb shell "setprop sys.hwc.log 51"
adb shell "logcat -c ;logcat" > hwc
```

La citation de fermeture bouclée source est restaurée dans ASCII.4)Pour les journaux de trames d'erreur, vérifiez la perte de cadre d'entrée. Dump per1.4(source incorrectement dit chapitre4); H264 outils:eye/Vega H264 Analyzer,H265:HEVCAlyzer. Vérifiez l'aperçu et POC; si l'entrée est valide mais que le décodage matériel échoue, soumettez la source et le Logcat complet.

![Source figure 1, page 13 (PDF chinois)](/docs/rockchip-android-multimedia-faq/images/pdf-p13-6.webp)

Source figure 1, page 13 (PDF chinois)

### 2.2 Enregistrement flou/mosaïque {#22-blurredmosaic-recording}

La compression perdue perd les données originales. La qualité locale faible concerne souvent toQP1–51; plus petite signifie une qualité supérieure. Sans limites QP, débit supérieur généralement lowersQP.

1. Inspecter par frameQP avec l'eseye/Vega; exemple source16–29. Les blocs supérieurs à 40 peuvent brouiller; le débit/la stratégie de l'écoute. NormalQP avec mosaïques nécessite une capture d'entrée.
2. Pas de tableau de débit universel: la cible réelle ≥ avec highQP peut signifier la cible trop faible – augmenter. Réel<cible avec highQP:check BITRATE_MODE_VBR. Cible réelle bien au-dessus de la cible: essentiellement tuneQP.

![Figure 1, page 14 (PDF chinois)](/docs/rockchip-android-multimedia-faq/images/pdf-p14-7.webp)

Figure 1, page 14 (PDF chinois)

3. Essayez un profil élevé au lieu de la référence; CABAC améliore la compression/qualité à débit égal. Android12+ supportsQP limites, Max .40 peut aider; qp-i-min est I minimum, qp-p-max maximum P. Les limites peuvent dépasser le débit de débit; la sortie du moniteur. Android11 et modifyMPP.

```cpp
format->setInt32("video-qp-i-min", 10);
format->setInt32("video-qp-i-max", 40);
format->setInt32("video-qp-p-min", 10);
format->setInt32("video-qp-p-max", 40);
```

```diff
diff --git a/mpp/legacy/vpu_api_legacy.cpp b/mpp/legacy/vpu_api_legacy.cpp
index 33d08ccb..b937f0bc 100644
--- a/mpp/legacy/vpu_api_legacy.cpp
+++ b/mpp/legacy/vpu_api_legacy.cpp
@@ -173,9 +173,9 @@ static MPP_RET vpu_api_set_enc_cfg(MppCtx mpp_ctx, MppApi
*mpi, MppEncCfg enc_cf
mpp_enc_cfg_set_s32(enc_cfg, "h264:cabac_idc", 0);
mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_init", is_fix_qp ? qp : -1);
mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_min", is_fix_qp ? qp : 10);
- mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_max", is_fix_qp ? qp : 51);
+ mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_max", is_fix_qp ? qp : 40);
mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_min_i", 10);
- mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_max_i", 51);
+ mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_max_i", 40);
mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_step", 4);
mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_delta_ip", 3);
} break;
```

### 2.3 Dépassement du débit de MediaCodec {#23-mediacodec-bitrate-overshoot}

A partir d'Android12, une cible de 1080P de 1Mbps peut produire plus de 4Mbps parce que mediaformatshaping corrige unreasonableQP/bitrate. VQApply utilise la largeur, hauteur, bpp et cible, en général augmenter le taux au-dessus de largeur×hight×bpp. Désactivez la configuration avec la propriété ou modifiez ses cadres/av par défaut.

```text
D VQApply : minquality/target bitrate raised from 1258291 to 4727808 bps
```

```sh
setprop debug.stagefright.enableshaping 0
```

```diff
diff --git a/media/libstagefright/MediaCodec.cpp
b/media/libstagefright/MediaCodec.cpp
index 382324a91c..dd1dfa062f 100644
--- a/media/libstagefright/MediaCodec.cpp
+++ b/media/libstagefright/MediaCodec.cpp
@@ -2054,7 +2054,7 @@ status_t
MediaCodec::setOnFirstTunnelFrameReadyNotification(const sp<AMessage> &
* MediaFormat Shaping forward declarations
* including the property name we use for control.
*/
-static int enableMediaFormatShapingDefault = 1;
+static int enableMediaFormatShapingDefault = 0;
static const char enableMediaFormatShapingProperty[] =
"debug.stagefright.enableshaping";
static void mapFormat(AString componentName, const sp<AMessage> &format, const
char *kind,
bool reverse);
```

### 2.4 Défaut d ' initialisation du codec {#24-codec-initialization-failure}

Pendant la lecture, l'enregistrement, la capture d'écran ou la photographie, mpp hal xxx init échoué signifie généralement un noeud DTS désactivé. jpegd identifie le décodage JPEG; vdpu est le nœud à inspecter. Vérifiez /proc/mpp_service et consultez rk3588-evb.dtsi ou rk3399-android.dtsi.

```text

```

```sh
ls -al /proc/mpp_service/
```

```dts
&mpp_srv {
status = "okay";
};
&vdpu {
status = "okay";
};
```

```text
E hal_h264e_vepu541: hal_h264e_vepu541_init mpp_dev_init failed. ret: -1
E mpp_enc_hal: mpp_enc_hal_init hal hal_h264e init failed ret -1
E mpp_enc_hal: mpp_enc_hal_init could not found coding type 7
```

h264e identifie la défaillance de l'encodage H.264; active vepu:

```dts
&mpp_srv {
status = "okay";
};
&vepu {
status = "okay";
};
```

### 2.5 Efficacité du mode tampon {#25-buffermode-efficiency}

Sans Surface, l'application a besoin de tampons de sortie mais le framework dmaBuffer ne peut pas lui être remis directement : une copie CPU supplémentaire augmente le temps d'exécution et l'utilisation du processeur, en particulier sous la charge existante. SurfaceMode passe directement dmaBuffer entre décoder/afficher, en fournissant une copie zéro. Le remplacement de la copie CPU par RGA peut réduire le temps de chargement et de traitement; voir [418670](https://redmine.rock-chips.com/issues/418670).

## 3 Questions relatives à la demande {#3-application-issues}

### 3.1 Décodage matériel des défauts de Kodi/biblii {#31-kodibilibili-misses-hardware-decoding}

Sur Android12+,ijkmedia sélectionne les noms matériels commençant par OMX., manquant Codec2 c2.rk.avc.decoder. Un alias temporaire OMX.c2.rk.avc.decoder fournit la compatibilité. Les applications personnalisées peuvent également être affectées; inspecter les journaux IJKMEDIA. En fin de compte, corrigez la sélection ijkmedia; la source indique que le patch temporaire n'est pas intégré dans la version. Voir [396998](https://redmine.rock-chips.com/issues/396998).

### 3.2 Défaillance de la vue Web/bord blanc {#32-webview-failurewhite-edge}

AFBC sur RK3566/3568/3588/3528 ajoute quatre rangées supérieures à 1080P. ImageReader/NdkImageReader doit honorer la récolte après avoir acquis des tampons de surface ou un bord blanc apparaît. Premièrement, la vérification par défaut d'origine zéro rejette le tampon; supprimer son retour dans frameworks/av:

```text
E NdkImageReader: Crop left top corner [0, 4] not at origin
```

```diff
diff --git a/media/ndk/NdkImageReader.cpp b/media/ndk/NdkImageReader.cpp
index 067c8f4ae5..6df40cc975 100644
--- a/media/ndk/NdkImageReader.cpp
+++ b/media/ndk/NdkImageReader.cpp
@@ -455,7 +455,7 @@ AImageReader::acquireImageLocked(/*out*/AImage** image,
/*out*/int* acquireFence
Point lt = buffer->mCrop.leftTop();
if (lt.x != 0 || lt.y != 0) {
ALOGE("Crop left top corner [%d, %d] not at origin", lt.x, lt.y);
- return AMEDIA_ERROR_UNKNOWN;
+ // return AMEDIA_ERROR_UNKNOWN;
}
```

Le bord peut rester après avoir enlevé le contrôle. Les lecteurs locaux contrôlent la culture source; WebView obtient GraphicBuffer par getHardwareBuffer et doit gérer la culture dans le code de l'application. Le cadre ne peut pas le corriger actuellement. Désactiver FBC au coût de performance possible. Android11/plus récent:matériel/puce à roche/omx_il:

```diff
diff --git a/osal/Rockchip_OSAL_Android.cpp b/osal/Rockchip_OSAL_Android.cpp
index 5950cd0..ac599cf 100755
--- a/osal/Rockchip_OSAL_Android.cpp
+++ b/osal/Rockchip_OSAL_Android.cpp
@@ -317,6 +317,7 @@ OMX_BOOL Rockchip_OSAL_Check_Use_FBCMode(OMX_VIDEO_CODINGTYPE
codecId, int32_t d
OMX_U32 pValue;
OMX_U32 width, height;
+ return OMX_FALSE;
if (pPort->bufferProcessType != BUFFER_SHARE) {
return OMX_FALSE;
}
```

Android12+:vendor/rockchip/hardware/interfaces/codec2:

```diff
diff --git a/component/osal/C2RKChipCapDef.cpp
b/component/osal/C2RKChipCapDef.cpp
index 78659ab..b66fb31 100644
--- a/component/osal/C2RKChipCapDef.cpp
+++ b/component/osal/C2RKChipCapDef.cpp
@@ -297,6 +297,7 @@ uint32_t C2RKChipCapDef::getGrallocVersion() {
uint32_t C2RKChipCapDef::getFbcOutputMode(MppCodingType codecId) {
uint32_t fbcMode = 0;
+ return 0;
for (int i = 0; i < mChipCapInfo->fbcCapNum; i++) {
if (mChipCapInfo->fbcCaps[i].codecId == codecId) {
```

### 3.3 Crash d'endurance-jouage iQiyi {#33-iqiyi-endurance-playback-crash}

Sur Android10+, lesads peuvent définir MediaPlayer Surface tard:BufferMode devient SurfaceChange, exigeant de nouveaux tampons et la libération des anciens. Les références non nulles conservent les anciens tampons DMA, entraînant lowmem et des accidents. Confirmer un nombre sans cesse croissant de tampons DMA attachés au VPU. Le lot [423914](https://redmine.rock-chips.com/issues/423914).

```sh
cat /d/dma_buf/bufinfo
```

### 3.4 Défaut de vignette en direct {#34-live-thumbnail-failure}

MediaMetadataRetriever échoue pendant la lecture car les vignettes sont désactivées pour enregistrer la bande passante et empêcher le travail de fond dérangeant la lecture au premier plan. Android12+ expose la propriété ci-dessous, également utilisable dans les fichiers de prop système. Les versions antérieures nécessitent une bibliothèque mise à jour via le canal d'ingénierie Redmine.

```text
MediaMetadataRetrieverJNI( 1574): getFrameAtTime: videoFrame is a NULL pointer
```

```sh
setprop rt_retriever_enable 1
```

### 3.5 Erreur d'enregistrement/RGA vert RK356X {#35-rk356x-green-recordingrga-error}

```text
E/rga_mm ( 0): RGA_MMU unsupported Memory larger than 4G!
E/rga_mm ( 0): scheduler core[4] unsupported mm_flag[0x0]!
E/rga_mm ( 0): rga_mm_map_buffer map dma_buf error!
E/rga_mm ( 0): job buffer map failed!
E/rga_mm ( 0): src channel map job buffer failed!
E/rga_mm ( 0): failed to map buffer
```

RGA2 seulement adresses32bits, donc les tampons doivent être en dessous de4G. RK356X besoin d'encodage des tampons alignés;Codec utilise le prétraitement RGA. src/dst ci-dessus4G échoue;Gralloc les répartit finalement.

1. Allocate dst avec GraphicBufferAllocator et GRALLOC_USAGE_WITHIN_4G.
2. src vient de Surface, le producteur BufferQueue;Codec est consommateur. L'utilisation des consommateurs a une incidence sur l'attribution des producteurs. GRALLOC_USAGE_HW_VIDEO_ENCODER identifie l'encodage matériel;Gralloc doit attribuer ci-dessous4G lorsque cette utilisation et RK356X s'appliquent. Voir [425094](https://redmine.rock-chips.com/issues/425094).

### 3.6 Désactiver les formats multimédias {#36-disable-media-formats}

MediaPlayer peut exclure les formats par configuration. La prose nomme RK3588 avec VC1/VP9 et AAC/MP3 désactivés, mais le patch cible RK3566/RK3567/RK3568;vérifier le SDK réel. La déclaration de droit d'auteur VP9 régionale source n'est pas traitée comme une décision juridique. Modifier l'appareil/la puce de roche/commune:

```diff
diff --git a/rt_video_config.xml b/rt_video_config.xml
index 067b81a8..46ec980b 100644
--- a/rt_video_config.xml
+++ b/rt_video_config.xml
@@ -224,6 +224,7 @@
<chip name="RK3566,RK3567,RK3568">
<include
name="mpeg1,mpeg2,mpeg4,vp8,h264_8k_10bit_high422,hevc_8k_10bit"/>
<include name="vp9_4k_10bit"/>
+ <forbid name="vc1,vp9"/>
</chip>
<chip name="RK3528">
diff --git a/rt_audio_config.xml b/rt_audio_config.xml
index 182e2a83..af645673 100644
--- a/rt_audio_config.xml
+++ b/rt_audio_config.xml
@@ -34,4 +34,10 @@
<formats>
</formats>
</bitstream>
+ <forbid>
+ <formats>
+ <format>AAC</format>
+ <format>MP3</format>
+ </formats>
+ </forbid>
</sound>
```

Pour la mise à jour de vérification /system/etc/rt_audio_config.xml et rt_video_config.xml, redémarrez la lecture. Autres exclusions sélectionnables :

```text
Video: mpeg1, mpeg2, h263, mpeg4, wmv1, wmv2, wmv3, h264, vp8, vp9, hevc, vc1, avs, avs+, avs2, flv1, av1
Audio: AAC, APE, MP3, WMALOSSLESS, WMAPRO, WMAV1, WMAV2, ADPCM_IMA_QT, VORBIS, PCM_S16LE, PCM_S24LE, FLAC, MP1, MP2, AMR_WB, AMR_NB
```

### 3.7 Lecture de la caméra4K Reddish {#37-reddish-camera4k-playback}

Les enregistrements Camera/CameraRecorder4K peuvent sembler redish/vivid car Android par défaut est BT2020 par résolution lorsque colorAspect est absent, et les appareils compatibles HDR puis enableHDR. La source décrit la vivacité comme un gain d'affichage. Si non désiré, changez la valeur par défaut de toBT709 dans frameworks/av setDefaultCodecColorAspectsIfNeeded; le seuil exact est dans le code:

```diff
diff --git a/media/libstagefright/foundation/ColorUtils.cpp
b/media/libstagefright/foundation/ColorUtils.cpp
index fa722b5572..f253b68780 100644
--- a/media/libstagefright/foundation/ColorUtils.cpp
+++ b/media/libstagefright/foundation/ColorUtils.cpp
@@ -377,8 +377,8 @@ void ColorUtils::setDefaultCodecColorAspectsIfNeeded(
// Default to BT2020, BT709 or BT601 based on size. Allow 2.35:1 aspect
ratio. Limit BT601
// to PAL or smaller, BT2020 to 4K or larger, leaving BT709 for all
resolutions in between.
if (width >= 3840 || height >= 3840 || width * (int64_t)height >= 3840 *
1634) {
- primaries = ColorAspects::PrimariesBT2020;
- coeffs = ColorAspects::MatrixBT2020;
+ primaries = ColorAspects::PrimariesBT709_5;
+ coeffs = ColorAspects::MatrixBT709_5;
} else if ((width <= 720 && height > 480 && height <= 576)
|| (height <= 720 && width > 480 && width <= 576)) {
primaries = ColorAspects::PrimariesBT601_6_625;
```

### 3.8 Cadre noir entre les vidéos {#38-black-frame-between-videos}

Le mode par défaut de l'image fixe conserve le cadre final précédent jusqu'au premier cadre suivant. Le mode Black-frame injecte un cadre noir Surface lorsque la lecture se termine. Les applications Android MediaPlayer peuvent activer cette propriété ou l'inclure dans les fichiers d'extension système.

```sh
setprop media.rockit.video.black_frame 1
```

## Références {#references}

[Documentation ArmSoM](https://docs.armsom.org/). Les liens Redmine sont des références de patch source et peuvent nécessiter une connexion autorisée; les patchs n'ont pas été obtenus ou validés ici.

{% endraw %}
