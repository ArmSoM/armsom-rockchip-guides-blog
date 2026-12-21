---
title: 'Guide de la puce de roche HDMI RX: Capture RK3588, TIF/Camera, HDCP et dépannage'
description: Configurez RK3588 HDMI RX, mémoire réservée, audio, EDID, HDCP, CEC et intégration TIF/Camera; étudiez les défauts de signal et les problèmes de redémarrage en utilisant des commandes complètes, des journaux et des correctifs.
translation_key: 070-rockchip-hdmi-rx
slug: 070-rockchip-hdmi-rx
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: camera
products: []
tags:
- Rockchip
- Entrée HDMI
- Réception HDMI
- Android
- Linux
keywords: ArmSoM Rockchip HDMI EN RK3588 HDMI RX HDCP
excerpt: Configurez RK3588 HDMI RX, mémoire réservée, audio, EDID, HDCP, CEC et intégration TIF/Camera; étudiez les défauts de signal et les problèmes de redémarrage en utilisant des commandes complètes, des journaux et des correctifs.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide de la puce de roche HDMI RX: Capture RK3588, TIF/Camera, HDCP et dépannage

Il s'agit d'une référence de plate-forme Rockchip, et non d'un didacticiel testé sur le matériel ArmSoM. Les exemples, les journaux, les chiffres de latence et les demandes de support appartiennent au document original. Avant de les adapter à ArmSoM, vérifiez le SoC exact, le routage des entrées HDMI de la carte, la puce/le câblage du pont, les horloges et l'alimentation, le SDK/BSP, le noyau et Android HAL. La prise en charge de tous les conseils ne doit pas être déduite. Seul un PDF chinois a été fourni. L'anglais et le russe traduisent entièrement son corps technique, et les trois articles utilisent les figures originales chinoises ; le texte à l’intérieur des images n’a pas été représenté en anglais. Les commentaires sur le code et la langue source sont conservés. Aucune commande de flashage, d'enregistrement, d'autorisation ou SELinux n'a été exécutée.

Version technique source : V1.1.7. La HDMI RX native RK3588 couvre 4K60/4K30/1080P60/720P60, hotplug, enregistrement, EDID, HDCP 1.4/2.3 et CEC. RK3588S manque de ce bloc. Les exemples de HDMI à MIPI RK3576 n'impliquent pas la HDMI RX native.

| Plateforme de puces | Noyau | Android |
| --- | --- | --- |
| RK3588 (RK3588S n'a pas de HDMI RX) | Linux 5.10 | 12.0 |

[Notes éditoriales](/docs/rockchip-hdmi-rx/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. Aperçu HDMI IN {#1-hdmi-in-overview}

### 1.1 Fonctionnalités HDMI RX {#11-hdmi-rx-features}

HDMI 1.4b/2.0 RX : jusqu'à 4K à 60 ips

Formats pris en charge: RGB888/YUV420/YUV422/YUV444, 8 bits

Horloge pixel : jusqu'à 600MHz

HDCP1.4/2.3

Moteur matériel CEC

Configuration E-EDID

S/PDIF : sortie 2 canaux

I2S : sortie 2/4/6/8 canaux

Note: RK3588S ne contient pas de module HDMI RX.

### 1.2 Schéma fonctionnel de l'entrée HDMI {#12-hdmi-in-block-diagram}

![Architecture HDMI RX — PDF chinois p. 5](/docs/rockchip-hdmi-rx/assets/cn-p5-1.webp)

Architecture HDMI RX — PDF chinois p. 5

Selon l'application, HDMI RX peut être intégré au framework TIF ou Camera. TIF offre une latence de transfert d'image plus faible ; Camera expose les API Camera standard, simplifiant l’enregistrement et l’intégration avec les algorithmes de traitement d’image en aval.

## 2. Configuration du code de pilote HDMI RX et du DTS {#2-hdmi-rx-driver-code-and-dts-configuration}

### 2.1 Exigences de la version du SDK {#21-sdk-version-requirements}

Le soutien de l'IN HDMI peut continuer à évoluer. La source recommande de mettre à jour le SDK pour le rendre disponible. Interroger la version SDK comme suit :

```text
rk3588_s:/ # getprop | grep rksdk
[ro.rksdk.version]: [ANDROID12_RKR9]
```

### 2.2 Code du pilote et configuration du noyau {#22-driver-code-and-kernel-configuration}

Code du pilote :

```text
drivers/media/platform/rockchip/hdmirx/
```

Configuration du noyau :

```text
CONFIG_VIDEO_ROCKCHIP_HDMIRX=y
```

### 2.3 Configuration DTS {#23-dts-configuration}

Consultez la configuration RK3588 EVB1 DTS dans le SDK :

```text
arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
```

#### 2.3.1 Contrôleur HDMI RX {#231-hdmi-rx-controller}

```text
/* Should work with at least 128MB cma reserved above. */
&hdmirx_ctrler {
   status = "okay";


   /* Effective level used to trigger HPD: 0-low, 1-high */
   hpd-trigger-level = <1>;
   hdmirx-det-gpios = <&gpio2 RK_PB5 GPIO_ACTIVE_LOW>;
   pinctrl-names = "default";
   pinctrl-0 = <&hdmim1_rx &hdmirx_det>;
};

hdmi {
   hdmirx_det: hdmirx-det {
      rockchip,pins = <2 RK_PB5 RK_FUNC_GPIO &pcfg_pull_up>;
   };

};
```

Les paramètres de la carte doivent correspondre aux connexions réelles du circuit :

niveau hpd-trigger: niveau actif qui déclenche HPD. `<1>` signifie que la broche de contrôle RK3588 et le HPD HDMI-port ont le même niveau; `<0>` signifie des niveaux opposés.

![Circuit de commande HPD — PDF chinois p. 7](/assets/localized/figures/en/e4b1bb4e68e734b8b902.webp)

Circuit de commande HPD — PDF chinois p. 7

hdmirx-det-gpios : broche de détection de prise HDMI. Configurez le GPIO et le niveau actif en fonction du matériel. Pour un fonctionnement actif-bas, configurez un pull-up interne dans pinctrl.

![Circuit de détection d'insertion HDMI — PDF chinois p. 7](/docs/rockchip-hdmi-rx/assets/cn-p7-2.webp)

Circuit de détection d'insertion HDMI — PDF chinois p. 7

#### 2.3.2 Mémoire réservée {#232-reserved-memory}

RK3588 HDMI RX peut utiliser uniquement la mémoire contiguë physique. Réserve au moins 128 MB de la mémoire CMA; pour l'augmenter, changez la taille de la mémoire réservée dans DTS:

Note : ce calcul suppose 3840x2160, RGB888 et quatre tampons rotatifs.

```text
/* If hdmirx node is disabled, delete the reserved-memory node here. */
reserved-memory {
   #address-cells = <2>;

   #size-cells = <2>;
   ranges;

   /* Reserve 128MB memory for hdmirx-controller@fdee0000 */
   cma {
      compatible = "shared-dma-pool";
      reusable;
      /* Start address: 256 * 0x100000, Length: 128 * 0x100000 */
      reg = <0x0 (256 * 0x100000) 0x0 (128 * 0x100000)>;
      linux,cma-default;
   };
};
```

#### 2.3.3 Configuration audio {#233-audio-configuration}

Ajoutez la configuration de la carte son à DTS :

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
b/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
index 4aa6a8ce9364..84c9c51d3b7f 100644

--- a/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
@@ -47,6 +47,26 @@ play-pause-key {
           };
      };
+     hdmiin_dc: hdmiin-dc {
+          compatible = "rockchip,dummy-codec";
+          #sound-dai-cells = <0>;
+     };
+
+     hdmiin-sound {
+          compatible = "simple-audio-card";

+          simple-audio-card,format = "i2s";
+          simple-audio-card,name = "rockchip,hdmiin";
+          simple-audio-card,bitclock-master = <&dailink0_master>;
+          simple-audio-card,frame-master = <&dailink0_master>;
+          status = "okay";
+          simple-audio-card,cpu {
+                sound-dai = <&i2s7_8ch>;
+          };
+          dailink0_master: simple-audio-card,codec {
+                sound-dai = <&hdmiin_dc>;
+          };
+     };
+

      pcie20_avdd0v85: pcie20-avdd0v85 {
           compatible = "regulator-fixed";
           regulator-name = "pcie20_avdd0v85";
@@ -460,6 +480,10 @@ &i2s6_8ch {
      status = "okay";
 };
+&i2s7_8ch {
+     status = "okay";
+};
+
```

Spécifiez les informations de la carte son HDMIIN dans le HAL :

```text
diff --git a/tinyalsa_hal/audio_hw.c b/tinyalsa_hal/audio_hw.c
index ea97bee..509d140 100644

--- a/tinyalsa_hal/audio_hw.c
+++ b/tinyalsa_hal/audio_hw.c
@@ -362,6 +362,7 @@ struct dev_proc_info HDMI_IN_NAME[] =
 {
   {"realtekrt5651co", "tc358749x-audio"},
+  {"rockchiphdmiin", NULL},
   {NULL, NULL}, /* Note! Must end with NULL, else will cause crash */
 };
```

Le SDK par défaut décrit dans la source inclut déjà ces paramètres. Si le nom de la carte son est modifié, ajoutez les informations correspondantes au tableau HDMI_IN_NAME de HAL.

#### 2.3.4 Configuration HDCP {#234-hdcp-configuration}

RK3588 possède deux contrôleurs HDCP2.3, hdcp0 et hdcp1. La source indique que chacun a trois ports et énumère les attributions suivantes:

hdcp0: DPTX0 et DPTX1

hdcp1: HDMIRX, HDMITX0 et HDMITX1

Activer hdcp1 si HDMIRX nécessite HDCP2.3.

Support HDCP1.4 uniquement :

```text
&hdmirx_ctrler {
   status = "okay";

   hdcp1x-enable;
};
```

Activez HDCP2.3 comme suit. L'activer fournit également la compatibilité HDCP1.4 par défaut:

```text
&hdcp1 {
   status = "okay";
};


&hdmirx_ctrler {
   status = "okay";
   hdcp2x-enable;
};
```

#### 2.3.5 Configuration CEC {#235-cec-configuration}

```text
&hdmirx_ctrler {
   status = "okay";
   cec-enable;

};
```

### 2.4 Configuration EDID {#24-edid-configuration}

RK3588 prend en charge l'EDID configurable. L'EDID dans le pilote source comprend les résolutions suivantes:

```text
3840x2160P60、3840x2160P50、3840x2160P30、3840x2160P25、3840x2160P24、
1920x1080P60、1920x1080P50、1920x1080P30、1920x1080i60、1920x1080i50、
1600x900P60、1440x900P60、1280x800P60、

1280x720P60、1280x720P50、1024x768P60、
720x576P50、720x480P60、720x576i50、720x480i60、
800x600P60、640x480P60
```

Les formats d'entrée pris en charge incluent :

```text
RGB888、YUV420、YUV422、YUV444
```

La source fournit deux groupes EDID sélectionnables par les applications de couche supérieure :

edid_init_data_340M: résolutions avec horloge pixel inférieure à 340M, principalement des résolutions HDMI1.4, y compris 4K60 YUV420.

edid_init_data_600M: résolutions avec horloge pixel 594M, supportant 4K60 YUV422/YUV444/RGB888.

Pour les exigences EDID personnalisées, modifiez le tableau correspondant directement dans le pilote :

drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c

```text
static u8 edid_init_data_340M[] = {
   0x00, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00,
   0x49, 0x70, 0x88, 0x35, 0x01, 0x00, 0x00, 0x00,

   0x2D, 0x1F, 0x01, 0x03, 0x80, 0x78, 0x44, 0x78,
   ...
};

static u8 edid_init_data_600M[] = {
   0x00, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00,
   0x49, 0x70, 0x88, 0x35, 0x01, 0x00, 0x00, 0x00,
   0x2D, 0x1F, 0x01, 0x03, 0x80, 0x78, 0x44, 0x78,
   ...
};
```

Vous pouvez également configurer EDID de manière dynamique via l'interface ioctl du nœud vidéo :

```text
static const struct v4l2_ioctl_ops hdmirx_v4l2_ioctl_ops = {
   ...

   .vidioc_g_edid = hdmirx_get_edid,
   .vidioc_s_edid = hdmirx_set_edid,
   ...
};
```

EDID peut être modifié avec un éditeur EDID puis remplacé dans le pilote. La source suggère d'obtenir un éditeur graphique EDID séparément.

## 3. Architecture vidéo HDMI IN {#3-hdmi-in-video-architecture}

### 3.1 Flux de travail vidéo HDMI IN {#31-hdmi-in-video-workflow}

![APK flux ouvert/ferme — chinois PDF p. 12](/assets/localized/figures/en/98a52d8f790f107a36c8.webp)

APK flux ouvert/ferme — chinois PDF p. 12

### 3.2 Architecture principale du pilote HDMI RX {#32-main-hdmi-rx-driver-architecture}

Faites une attention particulière aux interruptions suivantes et aux gestionnaires delayed_work :

hdmirx_5v_det_irq_handler: Interruption de détection 5 V déclenchée par le HDMIIRX_DET_L GPIO, utilisé pour détecter l'insertion et la suppression HDMI.

hdmirx_hdmi_irq_handler: Interruption du contrôleur RX HDMI, principalement utilisé lors de l'initialisation/configuration et de la surveillance du changement de signal HDMI.

hdmirx_dma_irq_handler: interruption HDMI RX DMA, principalement utilisée pour la rotation du tampon lors de l'aperçu de l'image.

hdmirx_delayed_work_hotplug: delayed_work associé à l'interruption de la détection 5 V; configure HDMI RX en réponse aux événements de prise chaude.

hdmirx_delayed_work_res_change : reconfigure le contrôleur et attend le verrouillage du signal lorsque le contrôleur HDMI RX détecte une interruption de changement de signal.

Flux de changement de résolution :

![Flux de changement de résolution — chinois PDF p. 13](/assets/localized/figures/en/70eae6c8e641aa2f2a88.webp)

Flux de changement de résolution — chinois PDF p. 13

Flux de branchement à chaud :

![Flux de prise chaude — PDF chinois p. 14](/assets/localized/figures/en/6b9f4305e54a0f029fbd.webp)

Flux de prise chaude — PDF chinois p. 14

### 3.3 Rotation du tampon d'image {#33-image-buffer-rotation}

![Rotation image-buffer — Chinois PDF p. 15](/docs/rockchip-hdmi-rx/assets/cn-p15-1.webp)

Rotation image-buffer — Chinois PDF p. 15

QBuf / DQBuf : les utilisateurs soumettent des tampons gratuits via QBuf et récupèrent des tampons remplis de données d'image via DQBuf.

Line flag irq : une interruption est générée après un nombre configuré de lignes, indiqué dans la source comme largeur/2, ou une demi-trame. Le gestionnaire d'interruption met à jour le tampon. Une adresse de tampon physique écrite sur HDMI RX ne prend pas effet immédiatement, mais lors de la prochaine vsync. Étant donné que vblank est court, la mise à jour peut être trop tardive et la trame suivante pourrait écraser la trame précédente ; le tampon est donc mis à jour à l'avance. La formulation largeur/2 de la source est conservée pour vérification.

DMA irq au ralenti : l'interruption DMA-idle est équivalente à une interruption en fin de cadre. Elle se produit après qu'une image a été transférée ; le tampon est ajouté à la liste vb_done, en attente d'une récupération par DQBuf.

Stream on: démarre la diffusion en continu, en utilisant initialement curr_buf.

Stream off : après que l'utilisateur a demandé le streaming, le pilote attend une interruption avant d'arrêter le flux, puis renvoie tous les tampons.

### 3.4 Latence de transfert d'image {#34-image-transfer-latency}

La source rapporte une latence d'environ 20 à 30 ms avec TIF et affichage accéléré. Il ne s'agit pas d'une mesure ArmSoM.

La source rapporte une latence d'affichage d'environ 100 à 120 ms avec le framework Camera. Il ne s'agit pas d'une mesure ArmSoM.

## 4. HDMI EN HDCP {#4-hdmi-in-hdcp}

Les clés HDCP1.4 et HDCP2.3 doivent être achetées séparément par le canal officiel de licence HDCP; RK3588 ne contient pas de clés HDCP intégrées, selon la source.

### 4.1 HDCP1.4 {#41-hdcp14}

#### 4.1.1 Configuration DTS {#411-dts-configuration}

Reportez-vous à la section de configuration HDCP et définissez hdcp1x-enable;.

#### 4.1.2 Touches de programmation {#412-programming-keys}

Obtenez l'outil de fractionnement et de conversion de clés à partir du SDK :

```text
RKTools/windows/Rockchip_HdcpKey_Writer_V1.0.1.7z 工具包下面有 KeyConvertor key 的拆
分和转换工具，更新到   KeyConvertor-V2.0.5 可以拆分成一个bin文件只有一个key.
```

Obtenez l'outil de programmation de clés à partir du SDK :

```text
RKTools/windows/Rockchip_HdcpKey_Writer_V1.0.1.7z
```

Extrayez d'abord les clés requises du fichier de clés d'origine avec l'outil de fractionnement/conversion, puis convertissez les clés extraites en un fichier de programmation .skf.

Si vous n'utilisez pas l'outil de programmation Rockchip, divisez les clés afin que chaque fichier contienne une clé. Entrez 1 dans le champ Clés par fichier de l'outil et extrayez les fichiers ; la conversion en .skf n'est pas nécessaire.

![Outil de conversion de clé HDCP — PDF chinois p. 16](/assets/localized/figures/en/eae4c0b90f6adbae7599.webp)

Outil de conversion de clé HDCP — PDF chinois p. 16

Dans l'outil de programmation, sélectionnez hdcp1.4Hdmirx et RK3588. RK3588 ajoute le chiffrement AES pour les clés HDCP1.4, de sorte que Do AES est optionnel: sans elle seulement le chiffrement SEED est utilisé; avec elle AES est appliqué sur le dessus de SEED. La source décrit cela comme plus sécurisé. Importer le fichier .skf et cliquer sur Ecrire pour programmer la clé.

Remarque : après avoir programmé une touche, l'outil passe automatiquement à la touche suivante.

![Configuration de programmation HDCP 1.4 — PDF chinois p. 17](/assets/localized/figures/en/5a2bc2f83317f545a9cd.webp)

Configuration de programmation HDCP 1.4 — PDF chinois p. 17

Structure de la clé HDCP1.4:

```text
一个HDCP 1.4 KEY有308 Bytes，分别如下：
8 Bytes KSV: 5 Bytes KSV + 3 Bytes 0x0组成;
280 Bytes DPK;

20 Bytes SHA.
```

#### 4.1.3 Vérification de l'état HDCP1.4 {#413-checking-hdcp14-status}

```text
cat /sys/class/misc/hdmirx_hdcp/status


HDCP Disable: hdcp1.4 没使能
HDCP1.4: Authenticated start: 认证过程中
HDCP1.4: Authenticated success: 认证成功
HDCP1.4: Authenticated failed: 认证失败
HDCP1.4: Unknown status: 未知状态
```

### 4.2 HDCP2.3 {#42-hdcp23}

L'outil de firmware HDCP2.3 est fourni séparément dans le flux de travail source. Obtenez le paquet d'outils HDCP2.3 en premier via Redmine.

#### 4.2.1 Configuration DTS {#421-dts-configuration}

Reportez-vous à la section de configuration HDCP et définissez hdcp2x-enable ;.

#### 4.2.2 Packaging du firmware et démarrage du service {#422-packaging-firmware-and-starting-the-service}

Extracter WC_HDCP2_BASE_ESM_Firmware dans Linux. Copier hdcp_receivers.bin dans sa racine et ses outils/annuaires. Si HDMITX est également nécessaire, copier hdcp_transmitter.bin dans les mêmes répertoires.

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_receivers.bin .

cp ../hdcp_receivers.bin tools/
```

Exécutez build_rockchip_fw.sh pour empaqueter le firmware et les clés RX :

```text
DWC_HDCP2_BASE_ESM_Firmware$ ./build_rockchip_fw.sh
```

Le processus d'empaquetage demande les entrées suivantes :

(1) Sélectionnez le type de firmware : 1 -build firmware pour HDMIRX et HDMITX. La source nomme le fichier généré ./firmware/hdpc2_hdmi.fw ici; les instructions suivantes utilisent hdcp2_hdmi.fw. Vérifier cette divergence de nom de fichier.

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP

Choose the fw type: 1
```

(2) Indiquez le nombre de clés RX à créer, par exemple 10 ou 100. Les clés individuelles sont générées sous fw_hdcp_receivers_*.bin sous ./rxkeys/hdcpkeys?-?/. Lorsque vous utilisez un outil de programmation personnalisé, ces fichiers .bin peuvent être programmés directement.

```text
Create Rx Key Number:
10
......

Create 10 keys to tools/rxkeys/hdcpkeys1-10/
```

(3) Pour l'outil de programmation Rockchip, regroupez les clés dans un fichier .skf sous ./rxkeys/hdcpkeys?-?/. Sinon répondez n.

```text
Do want to pack these keys to .skf file? [y/n]:
y


10 file packed to ./rxkeys/hdcpkeys1-10/hdcprxkeys1-10.skf
```

Programmation des clés RX HDCP2.3 :

(1) Placez hdcp2_hdmi.fw dans le périphérique/rockchip/rk3588/. La compilation copie le fichier au fournisseur/au logiciel/hdcp2_hdmi.fw.

(2) Dans RKDevInfoTool.exe sélectionnez HDCP2X_HDMIRX et importez le programme généré hdcprxkeys1-10.skf. en mode Chargeur. Après chaque clé, l'outil passe automatiquement à la suivante et attend.

(3) Les clés HDCP2.3 ne nécessitent pas de chiffrement AES dans ce workflow. Sélectionnez uniquement RK3588 et hdcp2x hdmirx.

![Configuration de programmation HDCP 2.3 — PDF chinois p. 19](/assets/localized/figures/en/72b2fd93cd922a008e9c.webp)

Configuration de programmation HDCP 2.3 — PDF chinois p. 19

Service hdcp2_rx_tx

Le service se charge automatiquement au démarrage. Si l'authentification échoue, inspectez les journaux avec `logcat | grep HDCP2`.

#### 4.2.3 Vérification de l'état HDCP2.3 {#423-checking-hdcp23-status}

```text
cat /sys/class/misc/hdmirx_hdcp/status

HDCP Disable: HDCP没使能

HDCP2.3: Authenticated success: 认证成功
HDCP2.3: Authenticated failed: 认证失败
HDCP2.3: No dectypted: 源端没有开启HDCP2.x
```

### 4.3 Programmation des clés HDCP {#43-programming-hdcp-keys}

(1) Utilisez les outils de programmation de Rockchip depuis RKTools/windows/ dans le SDK.

(2) Vous pouvez également développer une application de programmation de clés à l'aide du libhdcp.so de Rockchip. L'application appelle ses interfaces pour chiffrer les clés et les écrire dans le stockage du fournisseur. Cette bibliothèque n'est pas incluse dans le SDK par défaut décrit par la source ; demandez-le via Redmine.

libhdcp.so fournit les interfaces suivantes :

```text
enum HDCP_KEY_ID {
   HDCP1X_KEY_HDMITX_RK33 = 0,
   HDCP1X_KEY_HDMITX_RK3588,

   HDCP1X_KEY_HDMIRX_RK3588,
   HDCP1X_KEY_HDMIRX_RK628,
   HDCP1X_KEY_DP_RK3588,
   HDCP2X_KEY_HDMIRX_RK3588,
};
/*
 * Encrypt the key, but is not written to vendor

 *
 * id: HDCP KEY type
 * keyin: HDCP1.x 308 Byte raw Key, HDCP2.x 1000 Byte Key
 * keyin_size: HDCP1.x 308, HDCP2.x 1000
 * keyout: The encrypted key
 * keyout_size: HDCP1.x 314, HDCP2.x 1000
 */
int hdcp_key_process(enum HDCP_KEY_ID id, uint8_t *keyin, int keyin_size, uint8_t
*keyout, int keyout_size);

/*
 * Encrypt key and write it to vendor

 *
 * id: HDCP KEY type
 * keyin: HDCP1.x 308 Byte raw Key, HDCP2.x 1000 Byte Key
 * keyin_size: HDCP1.x 308, HDCP2.x 1000
 */
int hdcp_key_process_and_write(enum HDCP_KEY_ID id, uint8_t *keyin, int
keyin_size);

/*
 * Write key to vendor
 *
 * id: HDCP KEY type
 * key: HDCP1.x 308 Byte raw Key, HDCP2.x 1000 Byte Key

 * size: key size
 */
int hdcp_key_write(enum HDCP_KEY_ID id, uint8_t *key, int size);

/*
 * Read key from vendor
 *
 * id: HDCP KEY type
 * key: HDCP1.x 308 Byte raw Key, HDCP2.x 1000 Byte Key
 * len: key length
 */
int hdcp_key_read(enum HDCP_KEY_ID id, uint8_t *key, int *len);
```

## 5. HDMI EN CE {#5-hdmi-in-cec}

Apportez les modifications suivantes dans périphérique/rockchip/common :

TX: ro.hdmi.device_type=4 (Playback; la source l'épelle Playerback).

RX: ro.hdmi.device_type=0 (TV).

```text
diff --git a/device.mk b/device.mk
index d600bf1..a5e9ae3 100644
--- a/device.mk
+++ b/device.mk
@@ -699,10 +699,10 @@ endif
 endif


 # hdmi cec
-ifneq ($(filter atv box, $(strip $(TARGET_BOARD_PLATFORM_PRODUCT))), )
+ifneq ($(filter atv box tablet, $(strip $(TARGET_BOARD_PLATFORM_PRODUCT))), )
 PRODUCT_COPY_FILES += \

frameworks/native/data/etc/android.hardware.hdmi.cec.xml:$(TARGET_COPY_OUT_VENDOR
)/etc/permissions/android.hardware.hdmi.cec.xml
-PRODUCT_PROPERTY_OVERRIDES += ro.hdmi.device_type=4
+PRODUCT_PROPERTY_OVERRIDES += ro.hdmi.device_type=0
 PRODUCT_PACKAGES += \
      hdmi_cec.$(TARGET_BOARD_PLATFORM)


+DEVICE_MANIFEST_FILE +=
device/rockchip/common/manifests/android.hardware.tv.cec@1.0-service.xml
 # HDMI CEC HAL
 PRODUCT_PACKAGES += \
diff --git a/manifests/android.hardware.tv.cec@1.0-service.xml
b/manifests/android.hardware.tv.cec@1.0-service.xml
new file mode 100644
index 00000000..5afa59d7
--- /dev/null
+++ b/manifests/android.hardware.tv.cec@1.0-service.xml
@@ -0,0 +1,11 @@
+<manifest version="1.0" type="device">

+  <hal format="hidl">
+     <name>android.hardware.tv.cec</name>
+     <transport>hwbinder</transport>
+     <version>1.0</version>
+     <interface>
+        <name>IHdmiCec</name>
+        <instance>default</instance>
+     </interface>
+  </hal>
+</manifest>
```

## 6. Adapter le HDMI IN APK {#6-adapting-the-hdmi-in-apk}

### 6.1 Chemins sources de l'APK {#61-apk-source-paths}

paquets/apps/TV/partner_support/échantillons: fournit le service de données TV source, interagissant avec le HAL et prévisualiser APK à travers le cadre. Il fonctionne comme un service caché au démarrage et n'a pas d'icône de lanceur.

paquets/apps/rkCamera2: prévisualiser APK interagissant avec le service TV-source à travers le cadre. Son nom de lanceur est HdmiIn. Les développeurs de produits le remplacent généralement par leur propre prévisualisation APK.

hardware/rockchip/tv_input: code HAL qui échange des commandes avec le pilote pour les événements de flux en marche/arrêt, les événements de plug chaud et les changements de résolution.

HDMI IN est désactivé dans le code SDK par défaut décrit par la source. Définir la propriété suivante pour l'activer et construire les modules connexes, y compris les APK ci-dessus:

```text
vim device/rockchip/rk3588/BoardConfig.mk
BOARD_HDMI_IN_SUPPORT := true
```

Activer BOARD_HDMI_IN_SUPPORT configure defender.hwc.enable_sideband_stream_2_mode par défaut. La source imprime sa valeur en l (lettre L en minuscule); vérifier la valeur prévue par rapport à la configuration de construction. Après le démarrage, utilisez getprop pour vérifier qu'elle a été définie.

### 6.2 Aperçu HdmiIn APK {#62-hdmiin-preview-apk}

MainActivity utilise l'aperçu TIF, réutilise des parties du cadre d'entrée TV d'Android et prend en charge les chemins HDMI vers MIPI et HDMI RX. Un APK d’aperçu personnalisé doit utiliser le widget TvView standard. Pour la configuration du pilote HDMI vers MIPI, reportez-vous au guide du développeur de la puce de pont Android 12+ HDMIIN référencé par la source.

```text
String INPUT_ID =
"com.example.partnersupportsampletvinput/.SampleTvInputService/HW0";
Uri channelUri = TvContract.buildChannelUriForPassthroughInput(INPUT_ID);

//tvinput.hdmiin.type取值0为HDMI RX，1为HDMI TO MIPI。需在tune之前设置，不设置默认为HDMI
RX
//SystemProperties.set("tvinput.hdmiin.type", "1");
tvView.tune(INPUT_ID, channelUri);
```

Important : les produits HDMI-to-MIPI mais pas de HDMI RX, tels que RK3576 ou RK3588 avec HDMI RX désactivés dans DTS, doivent configurer tvinput.hdmiin.type. Sinon TIF affiche un écran noir et ne peut pas prévisualiser HDMI-to-MIPI. Exemple RK3576 :

```text
device/rockchip/rk3576/device.mk
PRODUCT_PROPERTY_OVERRIDES += \

   tvinput.hdmiin.type=1
```

Pour l'aperçu TIF, activez vtunnel et seller.hwc.enable_sideband_stream_2_mode. Le DTS suivant permet vtunnel sur le RK3588 EVB1 par défaut; ajustez DTS pour d'autres produits.

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
b/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
index a10dad37f9cf..b3dd3a8bbb19 100644

--- a/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
@@ -275,6 +275,10 @@ &dp1_in_vp2 {
      status = "okay";
 };

+&rkvtunnel {
+     status = "okay";
+};
+
 /*
 * mipi_dcphy0 needs to be enabled

 * when dsi0 is enabled
diff --git a/arch/arm64/boot/dts/rockchip/rk3588.dtsi
b/arch/arm64/boot/dts/rockchip/rk3588.dtsi
index fa4a7e35099e..e3acf575aefd 100644

--- a/arch/arm64/boot/dts/rockchip/rk3588.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588.dtsi
@@ -8,6 +8,10 @@
 #include "rk3588-vccio3-pinctrl.dtsi"

 / {
+     rkvtunnel: rkvtunnel {
+           compatible = "rockchip,video-tunnel";
+           status = "disabled";
+     };
      aliases {
           dp0 = &dp0;

           dp1 = &dp1;
diff --git a/arch/arm64/configs/rockchip_defconfig
b/arch/arm64/configs/rockchip_defconfig
index c742a4cc4fe5..039173d51bbe 100644
--- a/arch/arm64/configs/rockchip_defconfig
+++ b/arch/arm64/configs/rockchip_defconfig
@@ -684,6 +684,7 @@ CONFIG_ROCKCHIP_MPP_IEP2=y
 CONFIG_ROCKCHIP_MPP_JPGDEC=y
 CONFIG_ROCKCHIP_MPP_AV1DEC=y
 CONFIG_ROCKCHIP_MPP_VDPP=y
+CONFIG_ROCKCHIP_VIDEO_TUNNEL=y
 CONFIG_SOUND=y
 CONFIG_SND=y

 CONFIG_SND_DYNAMIC_MINORS=y
```

Important : le TIF nécessite cinq tampons rotatifs. Pour 3840x2160 BGR888, RGB888 ou NV24, la taille théorique de la CMA est 3840 * 2160 * 3 * 5 = 121500KB - 119M. Puisque le système peut également consommer la CMA et la fragmentation peut se produire, allouer plus, par exemple 256M. Voir la section 2.3.2 pour augmenter la mémoire réservée.

Dans l'exemple suivant, logcat signale cma : Mémoire insuffisante et la lecture des tampons CMA alloués en affiche moins de cinq. Cela indique une mémoire CMA réservée insuffisante.

```text
rk3588_u:/ # cat /d/dma_buf/bufinfo | grep cma
24883200   00000002   00080007    00000002    cma  00000416

   cma
24883200   00000002   00080007    00000002    cma  00000415
   cma
24883200   00000002   00080007    00000002    cma  00000414
   cma
24883200   00000002   00080007    00000002    cma  00000413
   cma
rk3588_u:/ #

W tv_input_Sideband: dequeueBuffer 259 do allocateBuffer
I android.hardware.graphics.allocator-V1-service: alloc_format: FMT:0x113,MOD:0
I android.hardware.graphics.allocator-V1-service: mali_gralloc_adjust_dimensions:
alloc_format=FMT:0x113,MOD:0 usage=0x11000000a0000833 alloc_width=3840,

alloc_height=2160
D cma  : __cma_alloc(cma 00000000a43238b2, count 6075, align 8)
E cma  : __cma_alloc: cma: alloc failed, req-size: 6075 pages, ret: -12
I cma  : number of available pages:
1@543+1@575+4@588+2@598+2@606+2@638+2@1694+2@1726+2@1758+2@1766+2@1774+2@1782+2@1
790+2@1798+2@1806+2@1814+2@1822+2@1830+2@1838+2@1846+2@1854+2@1862+2@1870+2@1878+

2@1886+2@1894+2@1902+2@1910+2@1918+2@1926+2@1934+2@1942+2@1950+2@1958+2@1966+2@19
74+2@1982+2@1990+2@1998+2@2006+2@2014+2@2022+2@2030+2@2038+2@2046+2@2054+2@2062+2
@2070+2@2078+2@2086+2@2094+2@2102+2@2110+2@2118+2@2126+2@2134+2@2142+2@2150+2@215
8+2@2166+2@2174+2@2182+114@2190+69@8379+69@14523+69@20667+5957@26811=> 6402 free
of 32768 total pages
D cma  : __cma_alloc(): returned 0000000000000000
E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: cma: Out of memory
E DMABUFHEAPS: No ion heap of name cma exists
E DMABUFHEAPS: No ion heap of name cma exists
E android.hardware.graphics.allocator-V1-service: libdmabufheap allocation failed
for cma heap
E android.hardware.graphics.allocator-V1-service: buffer allocation failed: Out

of memory
E android.hardware.graphics.allocator-V1-service: buffer allocation failed: Out
of memory
E GraphicBufferAllocator: Failed to allocate (3840 x 2160) layerCount 1 format 40
usage 11000000a0000833: 1
```

RockchipCamera2 utilise l'aperçu de caméra et prend en charge à la fois HDMI-to-MIPI et HDMI RX. Normalement, l'icône de l'application lance MainActivity. Pour utiliser le pipeline Camera, activez d'abord le support de la caméra HDMI IN avec la propriété suivante :

```text
vim device/rockchip/rk3588/BoardConfig.mk
CAMERA_SUPPORT_HDMI := true
```

Définissez également persist.sys.hdmiinmode sur 2. En appuyant sur HdmiIn, vous lancez RockchipCamera2 pour un aperçu basé sur la caméra. L'application Appareil photo du système peut également être utilisée.

### 6.3 Aperçu TIF par rapport à l'appareil photo {#63-tif-versus-camera-preview}

|  | TIF | Appareil photo |
| --- | --- | --- |
| Avantages | Faible latence | L'application peut obtenir des données de prévisualisation pour le post-traitement |
| Inconvénients | Pas de rotation de l'écran, d'écran partagé, d'image dans l'image ou d'affichage indépendant ; l'application ne peut pas obtenir de tampons de prévisualisation ; captures d'écran de capture d'écran non prises en charge | Latence plus élevée que TIF |

(1) TIF ne prend pas en charge l'image dans la photo. Passez à l'appareil pour l'utiliser. Dans l'exemple MainActivity TIF, appuyez n'importe où et sélectionnez PIP dans la boîte de dialogue pour passer à l'appareil photo dans la photo. CAMERA_SUPPORT_HDMI := true doit déjà activer le chemin d'aperçu de l'appareil.

(2) TIF prend en charge l'enregistrement et les captures d'écran via des écrans virtuels créés avec le MediaProjectionManager standard de Google. La commande screenrecord est également prise en charge.

Pour ces fonctionnalités d'enregistrement/capture d'écran, ou de mise en miroir sur un PC via ADB, configurez la propriété suivante :

```text
vim device/rockchip/rk3588/device.mk
PRODUCT_PROPERTY_OVERRIDES += debug.sf.enable_hwc_vds=true
```

Si le répertoire du produit sous périphérique a été remplacé, appliquez le paramètre dans le répertoire de ce produit. Après le démarrage, exécutez `getprop debug.sf.enable_hwc_vds` via ADB et vérifiez qu'il renvoie vrai. (3) TIF ne prend pas en charge les captures d'écran utilisant la capture d'écran ADB, y compris les captures d'écran de raccourci volume plus puissance. Utilisez la méthode d'affichage virtuel MediaProjectionManager décrite au point (2).

## 7. Débogueur {#7-driver-debugging}

### 7.1 Obtention des outils de débogage {#71-obtaining-debugging-tools}

Le débogage nécessite v412-ctl. Le SDK décrit par la source l'inclut automatiquement lors de la construction du firmware; son répertoire SDK est:

```text
hardware/rockchip/camera/etc/tools/
```

### 7.2 Exemples de commandes de débogage {#72-debugging-command-examples}

Activer la journalisation du débogage lors du diagnostic des problèmes ; voir la section journalisation.

#### 7.2.1 Liste des nœuds vidéo HDMIRX {#721-listing-hdmirx-video-nodes}

```text
grep -H hdmirx /sys/class/video4linux/video*/name
```

#### 7.2.2 Trouver le périphérique rk_hdmirx {#722-finding-the-rk_hdmirx-device}

Utilisez v4l2-ctl -d pour sélectionner un noeud vidéo et -D pour afficher ses informations. Vérifiez le nom du pilote pour identifier le périphérique rk_hdmirx.

```text
rk3588_s:/ # v4l2-ctl -d /dev/video17 -D
Driver Info:

      Driver name : rk_hdmirx
      Card type   : rk_hdmirx
      Bus info    : fdee0000.hdmirx-controller
      Driver version : 5.10.66
      Capabilities : 0x84201000
           Video Capture Multiplanar
           Streaming
           Extended Pix Format
           Device Capabilities
      Device Caps : 0x04201000
           Video Capture Multiplanar
           Streaming
Extended Pix Format
```

#### 7.2.3 Récupération des horaires de pilote stockés {#723-retrieving-stored-driver-timings}

Récupérez les horaires stockés lorsque l'appareil s'est verrouillé sur le signal :

```text
rk3588_s:/ # v4l2-ctl -d /dev/video17 --get-dv-timings
DV timings:

      Active width: 3840
      Active height: 2160
      Total width: 4400
      Total height: 2250
      Frame format: progressive
      Polarities: -vsync -hsync
      Pixelclock: 594024000 Hz (60.00 frames per second)
      Horizontal frontporch: 172
      Horizontal sync: 92
      Horizontal backporch: 296
      Vertical frontporch: 8
      Vertical sync: 10
      Vertical backporch: 72

      Standards:
      Flags:
```

#### 7.2.4 Interrogation des timings en temps réel {#724-querying-timings-in-real-time}

Lisez les timings directement à partir des registres HDMI RX :

```text
rk3588_s:/ # v4l2-ctl -d /dev/video17 --query-dv-timings
      Active width: 3840
      Active height: 2160

      Total width: 4400
      Total height: 2250
      Frame format: progressive
      Polarities: -vsync -hsync
      Pixelclock: 594024000 Hz (60.00 frames per second)
      Horizontal frontporch: 172
      Horizontal sync: 92
      Horizontal backporch: 296
      Vertical frontporch: 8
      Vertical sync: 10
      Vertical backporch: 72
      Standards:

      Flags:
```

Lorsque query-dv-timings s'exécute avec le niveau de débogage 2, dmesg affiche les timings détaillés, le format de pixel, la profondeur de couleur et les informations d'horloge TMDS, comme dans l'exemple suivant :

```text
[16750.029542][ T2247] fdee0000.hdmirx-controller: hdmirx_get_pix_fmt: pix_fmt:
YUV422
[16750.029581][ T2247] fdee0000.hdmirx-controller: hdmirx_get_colordepth:

color_depth: 24, reg_val:4
[16750.029592][ T2247] fdee0000.hdmirx-controller: get timings from dma
[16750.029602][ T2247] fdee0000.hdmirx-controller: act:3840x2160,
total:4400x2250, fps:60, pixclk:594024000
[16750.029610][ T2247] fdee0000.hdmirx-controller: hfp:172, hs:92, hbp:296,
vfp:8, vs:10, vbp:72
[16750.029618][ T2247] fdee0000.hdmirx-controller: tmds_clk:594024000
[16750.029626][ T2247] fdee0000.hdmirx-controller: interlace:0, fmt:1, vic:127,
color:24, mode:hdmi
[16750.029633][ T2247] fdee0000.hdmirx-controller: deframer_st:0x11
[16750.029643][ T2247] fdee0000.hdmirx-controller: query_dv_timings:
3840x2160p60.00 (4400x2250)
```

#### 7.2.5 Interrogation de la résolution et du format d'image {#725-querying-resolution-and-image-format}

Recherchez la résolution et le format d'image actuels :

```text
rk3588_s:/ # v4l2-ctl -d /dev/video17 --get-fmt-video
Format Video Capture Multiplanar:

      Width/Height : 3840/2160
      Pixel Format : 'NV16'
      Field        : None
      Number of planes : 1
      Flags        : premultiplied-alpha, 000000fe
      Colorspace   : Unknown (1025fcdc)
      Transfer Function : Unknown (00000020)
      YCbCr Encoding : Unknown (000000ff)
      Quantization : Default
      Plane 0      :
        Bytes per Line : 3840
        Size Image : 16588800
```

#### 7.2.6 Démarrage du flux d'images {#726-starting-the-image-stream}

Démarrez la diffusion avec le nœud vidéo, la résolution et le format de pixels corrects pour la configuration réelle :

```text
v4l2-ctl --verbose -d /dev/video17 \
--set-fmt-video=width=3840,height=2160,pixelformat='NV16' \
--stream-mmap=4
```

Carte de format: RGB888 -&gt; 'RGB3', YUV422 -&gt; 'NV16', YUV420 -&gt; 'NV12', YUV444 -&gt; 'NV24'.

#### 7.2.7 Capturer un fichier image {#727-capturing-an-image-file}

Enregistrez un fichier image sur l'appareil, récupérez-le sur un PC avec adb pull et inspectez-le à l'aide d'un outil tel que 7yuv ou YUView :

```text
v4l2-ctl --verbose -d /dev/video17 \
--set-fmt-video=width=3840,height=2160,pixelformat='NV16' \
--stream-mmap=4 --stream-skip=3 \

--stream-to=/data/4k60_nv16.yuv \
--stream-count=5 --stream-poll
```

#### 7.2.8 Journal de diffusion normal {#728-normal-streaming-log}

Si la réception fonctionne normalement, le journal indique le taux d'image. Exemple de source:

```text
VIDIOC_QUERYCAP: ok
VIDIOC_G_FMT: ok
VIDIOC_S_FMT: ok

Format Video Capture Multiplanar:
      Width/Height : 3840/2160
      Pixel Format : 'NV16'
      Field        : None
      Number of planes : 1
      Flags        : premultiplied-alpha, 000000fe
      Colorspace   : Unknown (1025fcdc)
      Transfer Function : Unknown (00000020)
      YCbCr Encoding : Unknown (000000ff)
      Quantization : Default
      Plane 0      :
        Bytes per Line : 3840
        Size Image : 16588800

VIDIOC_REQBUFS: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok
VIDIOC_QUERYBUF: ok
VIDIOC_QBUF: ok
VIDIOC_STREAMON: ok
idx: 0 seq: 0 bytesused: 16588800 ts: 103.172405

idx: 1 seq: 1 bytesused: 16588800 ts: 103.189072 delta: 16.667 ms
idx: 2 seq: 2 bytesused: 16588800 ts: 103.205738 delta: 16.666 ms
idx: 3 seq: 3 bytesused: 16588800 ts: 103.222404 delta: 16.666 ms
idx: 0 seq: 4 bytesused: 16588800 ts: 103.239070 delta: 16.666 ms fps: 60.00
idx: 1 seq: 5 bytesused: 16588800 ts: 103.255736 delta: 16.666 ms fps: 60.00
idx: 2 seq: 6 bytesused: 16588800 ts: 103.272402 delta: 16.666 ms fps: 60.00
```

## 8. Dépannage {#8-troubleshooting}

### 8.1 Activation de la journalisation {#81-enabling-logging}

Définissez le niveau de débogage du pilote HDMI RX de 0 à 3 avec la commande suivante :

```text
echo 2 > /sys/module/rockchip_hdmirx/parameters/debug
dmesg -n 8
```

Pour les journaux de démarrage et de démarrage, la source recommande de modifier le code et de reconstruire/clasher les composants du noyau pertinents. Patch de référence:

```text
diff --git a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
index c763a9558169..bd7f3effb45a 100644

--- a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
+++ b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
@@ -34,7 +34,7 @@
 #include "rk_hdmirx_cec.h"

static struct class *hdmirx_class;
-static int debug;
+static int debug = 2;
 module_param(debug, int, 0644);
 MODULE_PARM_DESC(debug, "debug level (0-3)");

diff --git a/include/media/v4l2-common.h b/include/media/v4l2-common.h
index 1cc0c5ba16b3..e74f3a85f0b8 100644

--- a/include/media/v4l2-common.h
+++ b/include/media/v4l2-common.h
@@ -75,7 +75,7 @@
 #define v4l2_dbg(level, debug, dev, fmt, arg...)   \
      do {                                          \
           if (debug >= (level))                    \
-                v4l2_printk(KERN_DEBUG, dev, fmt , ## arg); \
+                v4l2_printk(KERN_INFO, dev, fmt , ## arg); \
      } while (0)
```

Remarque : le niveau de débogage 3 est généralement déconseillé car il génère une grande quantité de résultats.

### 8.2 Lecture et écriture de registres avec io {#82-reading-and-writing-registers-with-io}

L'outil io peut accéder aux registres HDMI RX. Activer la configuration du noyau suivante :

```text
CONFIG_DEVMEM=y
```

Exemple de requête de registre utilisant io :

```text
// 通过以下命令可查看io使用帮忙：
io -h


rk3588_s:/ # io -4 -l 0xc 0xfdee0594
fdee0594: 0000000f 80008000 00008000
```

### 8.3 Interrogation de l'état HDMI RX {#83-querying-hdmi-rx-status}

Interrogez l'état actuel du HDMI RX, y compris le verrouillage du signal, le format d'image, les horaires et l'horloge des pixels :

```text
rk3588_s:/ # cat /d/hdmirx/status
status: plugin

Clk-Ch:Lock Ch0:Lock   Ch1:Lock    Ch2:Lock
Ch0-Err:0  Ch1-Err:0   Ch2-Err:0
Color Format: YUV422         Store Format: YUV422 (8 bit)
Mode: 3840x2160p60 (4400x2250) hfp:172 hs:92 hbp:296 vfp:8 vs:10
vbp:72
Pixel Clk: 594024000
```

Interroger les registres du contrôleur HDMI RX :

```text
rk3588_s:/ # cat /d/hdmirx/ctrl

--------------------hdmirx ctrl--------------------

00000000: 48515258 30313130 6c753031 01000310
00000010: Reserved 31353138 30333039 32303231
00000020: WO...... 00211f01 198b7b25
00000040: WO...... 00001001 00000000
00000050: 00000001
...
---------------------------------------------------
```

Interroger les registres HDMI RX PHY :

```text
rk3588_s:/ # cat /d/hdmirx/phy

--------------------hdmirx phy---------------------

0000004f: 01000000
0000100f: 01000000
0000110f: 01000000
0000120f: 01000000
0000130f: 01000000
0000104a: 01002600
...
---------------------------------------------------
```

Interrogez les informations de la couche d'affichage :

```text
rk3588_s:/ # cat /d/dri/0/summary
Video Port0: DISABLED
Video Port1: DISABLED
Video Port2: DISABLED
Video Port3: ACTIVE
   Connector: DSI-1

      bus_format[100a]: RGB888_1X24
      overlay_mode[0] output_mode[0] color_space[0], eotf:0
   Display mode: 1080x1920p60
      clk[132000] real_clk[132000] type[48] flag[a]
      H: 1080 1095 1099 1129
      V: 1920 1935 1937 1952
   Esmart3-win0: ACTIVE //HDMI-IN预览图层
      win_id: 11
      format: RG24 little-endian (0x34324752) SDR[0] color_space[0]
glb_alpha[0xff]
      rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
      csc: y2r[0] r2y[0] csc mode[0]

      zpos: 0
      src: pos[0, 0] rect[1920 x 1080]
      dst: pos[0, 0] rect[1080 x 1920]
      buf[0]: addr: 0x00000000f070a000 pitch: 5760 offset: 0
   Cluster3-win0: ACTIVE
      win_id: 6
      format: AB24 little-endian (0x34324241)[AFBC] SDR[0] color_space[0]
glb_alpha[0xff]
      rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
      csc: y2r[0] r2y[0] csc mode[0]
      zpos: 1
      src: pos[0, 0] rect[1080 x 1920]
      dst: pos[0, 0] rect[1080 x 1920]

      buf[0]: addr: 0x00000000ef903000 pitch: 4352 offset: 0
```

### 8.4 Le signal HDMI IN ne se verrouille pas {#84-hdmi-in-signal-does-not-lock}

Exemple de journal lorsque HDMI IN ne peut pas se verrouiller :

```text
[ 285.949990][ T191] fdee0000.hdmirx-controller:
hdmirx_wait_lock_and_get_timing signal not lock, tmds_clk_ratio:0
```

Étapes du diagnostic :

Mesurez HDMIIRX_DET_L et vérifiez que son niveau correspond à la conception du circuit et change lorsque HDMI est inséré ou supprimé.

Au connecteur HDMI, vérifiez que HDMI_RX_HPD_PORT monte lorsque HDMI est inséré et tombe quand il est enlevé.

Avec HDMI connecté, utilisez un oscilloscope pour vérifier la sortie TMDS normale.

Vérifiez le journal pour obtenir une communication SCDC réussie. La source indique que tmds_clk_ratio doit être 1 lorsque l'horloge de pixel dépasse 340M. Si la source produit 4K60 à l'horloge de pixel 594M mais que le journal montre tmds_clk_ratio:0, la communication SCDC a échoué. Inspectez la communication HDMI DDC ou essayez de débrancher/rebrancher.

Statut du registre des requêtes :

```text
console:/ # io -4 0xfdee0050
fdee0150: 00000001 // bit0：1表示HPD拉高，0表示HPD拉低


// 0x0594：bit[3:0]表示scdc_ch2locked、scdc_ch1locked、scdc_ch0locked、
scdc_clockdetected；
// 0x0598：bit[31]:scdc_err_det1_valid，bit[15]:scdc_err_det0_valid，低bit为误码数量
统计；
// 0x059c：bit[31]:scdc_erdet_lane0_valid，bit[15]:scdc_err_det2_valid，低bit为误码
数量统计；
console:/ # io -4 -l 0xc 0xfdee0594
fdee0594: 0000000f 80008000 00008000 // 正常锁定时的值
```

Si un périphérique ne se verrouille que par intermittence après un branchement à chaud, essayez d'augmenter le délai d'attente du verrouillage pour déterminer si le verrouillage peut être effectué.

```text
diff --git a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
index 39e4e15a6e17..a612fe30bda4 100644

--- a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
+++ b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
@@ -1264,7 +1264,7 @@ static int hdmirx_wait_lock_and_get_timing(struct
rk_hdmirx_dev *hdmirx_dev)
      u32 mu_status, scdc_status, dma_st10, cmu_st;
      struct v4l2_device *v4l2_dev = &hdmirx_dev->v4l2_dev;

-     for (i = 0; i < 300; i++) {
+     for (i = 0; i < 600; i++) {
           mu_status = hdmirx_readl(hdmirx_dev, MAINUNIT_STATUS);
           scdc_status = hdmirx_readl(hdmirx_dev, SCDC_REGBANK_STATUS3);
           dma_st10 = hdmirx_readl(hdmirx_dev, DMA_STATUS10);
@@ -1283,7 +1283,7 @@ static int hdmirx_wait_lock_and_get_timing(struct

rk_hdmirx_dev *hdmirx_dev)
           hdmirx_tmds_clk_ratio_config(hdmirx_dev);
      }

-     if (i == 300) {
+     if (i == 600) {
           v4l2_err(v4l2_dev, "%s signal not lock, tmds_clk_ratio:%d\n",
                       __func__, hdmirx_dev->tmds_clk_ratio);
           v4l2_err(v4l2_dev, "%s mu_st:%#x, scdc_st:%#x, dma_st10:%#x\n",
```

Si un périphérique ne parvient souvent pas à se verrouiller après un changement de résolution, essayez d'ajouter un délai avant d'augmenter HPD et vérifiez si cela aide.

```text
diff --git a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
index 8183485a6e4c..27b900e90501 100644

--- a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
+++ b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
@@ -2768,6 +2768,7 @@ static void hdmirx_delayed_work_res_change(struct
work_struct *work)
           hdmirx_submodule_init(hdmirx_dev);
           hdmirx_update_bits(hdmirx_dev, SCDC_CONFIG, POWERPROVIDED,
                             POWERPROVIDED);
+          msleep(300);
           hdmirx_hpd_ctrl(hdmirx_dev, true);
           hdmirx_phy_config(hdmirx_dev);
           hdmirx_audio_setup(hdmirx_dev);
```

Certains générateurs ou sources de signaux peuvent avoir une mauvaise qualité de signal. HDMI RX détecte ensuite les erreurs élevées sur les canaux individuels et ne peut pas verrouiller. Lire les registres 0xfdee0594–0xfdee059c pour vérifier les erreurs :

```text
rk3588_s:/ # io -4 -l 0xc 0xfdee0594
fdee0594: 0000000f 80008000 00008000 //正常数值


rk3588_s:/ # io -4 -l 0xc 0xfdee0594
fdee0594: 0000000f 804c8001 00008aff //检测到误码，分别对应ch1、ch0、ch2统计的误
码总数
```

Si des erreurs sur un canal empêchent le verrouillage, la source indique la manière suivante pour désactiver la vérification d'erreur interne du pilote afin d'améliorer la compatibilité. Il s'agit d'une solution de diagnostic et non d'une preuve que le signal répond aux spécifications.

```text
diff --git a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c

index 606a08cd00505..6236196991c2a 100755
--- a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
+++ b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
@@ -1416,11 +1416,7 @@ static void hdmirx_controller_init(struct rk_hdmirx_dev
*hdmirx_dev)
                   CED_GBCHECKEN_QST |
                   CED_CTRLCHECKEN_QST |
                   CED_CHLOCKMAXER_QST_MASK,
-                  CED_VIDDATACHECKEN_QST|
-                  // CED_DATAISCHECKEN_QST |
-                  CED_GBCHECKEN_QST |
-                  CED_CTRLCHECKEN_QST |

-                  CED_CHLOCKMAXER_QST(0x10));
+                  0);
 }

 static void hdmirx_format_change(struct rk_hdmirx_dev *hdmirx_dev)
```

### 8.5 Aucune image ou écran noir {#85-no-image-or-black-screen}

Les problèmes d'absence d'image HDMI IN se répartissent en deux catégories : les défauts de pilote et les défauts de couche supérieure/d'application. Ce qui suit est une séquence de diagnostic de base.

Contrôles du pilote :

(1) Vérifiez le journal du noyau pour le verrouillage du signal et la résolution correcte. Si un commutateur est utilisé, vérifiez qu'il se verrouille également et sort normalement. Voir l'exemple de journal de connexion à chaud.

(2) Vérifiez si chaque chaîne est verrouillée et si la résolution correspond à la source : `cat /d/hdmirx/status`.

(3) Utilisez des journaux ou des registres pour vérifier le streaming. La source fait référence au bit1 de la valeur lue par `io -4 0xfdee4414` comme indiquant un flux normal ; Vérifiez l'état exact du bit par rapport au pilote.

(4) Définissez le niveau de journalisation 3 et vérifiez les données de trame ; une entrée de journal est imprimée chaque demi-image.

Contrôles de couche supérieure :

(1) Date d'exécution pour enregistrer l'heure approximative du problème.

(2) Inspectez les calques d'affichage avec `cat /d/dri/0/summary`.

(3) Exécutez `dumpsys SurfaceFlinger`.

(4) Enregistrez la sortie logcat.

(5) Après avoir confirmé le streaming et la couche d'affichage à l'étape (2), capturez une image avec la commande suivante :

```text
android12：
rm -rf data/system/dumpimage

mkdir data/system/dumpimage
chmod 777 data/system/dumpimage
setprop vendor.hdmiin.debug.dump 1
setprop vendor.hdmiin.debug.dumpnum 5
1s后立⻢
setprop vendor.hdmiin.debug.dumpnum 0
2s后立⻢
setprop vendor.hdmiin.debug.dump 0

android13：
rm -rf data/system/dumpimage
mkdir data/system/dumpimage
chmod 777 data/system/dumpimage

setprop vendor.tvinput.debug.dump 1
setprop vendor.tvinput.debug.dumpnum 10
半s后立⻢
setprop vendor.tvinput.debug.dumpnum 0
等个2s后
setprop vendor.tvinput.debug.dump 0
```

Recherchez les fichiers sous data/system/dumpimage, archivez ce répertoire et fournissez l'archive pour le diagnostic. Si aucun fichier n'apparaît, SELinux peut en être responsable. La source suggère setenforce 0 suivi de la répétition de la commande ; utilisez un tel test en mode permissif uniquement dans un environnement de débogage contrôlé, et non comme configuration de sécurité de production.

(6) Préservez l'état de défaillance, évitez les actions non liées et fournissez les informations ci-dessus. Si l'assistance ne peut pas être contactée rapidement et que l'appareil ne peut pas rester dans cet état, la commande d'urgence suivante capture 10 secondes d'informations. Exécutez-le uniquement après avoir enregistré les informations précédentes, en particulier logcat : il exécute logcat -c et supprime les journaux précédents. La source conseille d'éviter cette étape sauf si cela est nécessaire et de contacter d'abord l'assistance.

```text
setprop vendor.tvinput.debug.level 3
logcat -c
logcat

抓10s
setprop vendor.tvinput.debug.level 0
```

Cas spécial : les images en streaming et capturées sont normales, mais l'affichage est noir. AVMUTE peut être actif. Diagnose avec les commandes suivantes :

(1) Vérifiez le bit d'état AVMUTE :

```text
io -4 0xfdee4458 //bit25 avmute statue
io -4 0xfdee1030 //bit 0 GCP Set_AVMUTE bit4 GCP Clear_AVMUTE
```

(2) Changez la couleur AVMUTE pour la vérifier ; la valeur par défaut est noire :

```text
io -4 0xfdee0430 0xff00 //设置RGB格式avmute为红色,yuv格式为其他颜色，若变色说明是
avmute导致。
```

Certaines pages Web ou publicités utilisent le cryptage HDCP. Si le récepteur n'active pas HDCP, AVMUTE peut en résulter.

### 8.6 Signal instable et perte de verrouillage {#86-unstable-signal-and-loss-of-lock}

Certaines sources peuvent clignoter en noir par intermittence pendant l'aperçu, ou les journaux peuvent afficher à plusieurs reprises des tentatives de verrouillage/résolution suivies d'un échec de diffusion. La source le rapporte avec des générateurs de signaux, des boîtiers TV et des lecteurs DVD. Les causes possibles suivent ; voir l'exemple de journal de perte de verrouillage.

La source chiffre avec HDCP alors que le récepteur n'a pas activé HDCP, empêchant ainsi le verrouillage.

Les sources courantes cryptées HDCP incluent les ordinateurs Apple, les lecteurs DVD et les téléviseurs.

Des câbles de mauvaise qualité ou trop longs, ou des connecteurs desserrés, peuvent rendre le signal HDMI du SoC non conforme.

Remplacez le câble et testez la stabilité pour déterminer si seuls des câbles particuliers sont défaillants.

Une force d'entraînement excessive ou un balancement sur un commutateur en amont peut provoquer des réflexions sur les traces du PCB.

Ajustez la force d'entraînement, l'oscillation et la terminaison du commutateur, le cas échéant, en coordination avec le fournisseur du commutateur.

Des paramètres d'interruption trop sensibles peuvent déclencher une déconnexion/une nouvelle tentative lorsqu'un changement de signal est détecté.

Fermez l'aperçu et inspectez quelle interruption est déclenchée, puis vérifiez si sa désactivation modifie le comportement. La source recommande un débogage coordonné via Redmine.

La sortie source peut être instable pendant un intervalle initial.

Ajoutez un délai et signalez la résolution uniquement une fois le signal stabilisé.

```text
diff --git a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
index a69f8f6bd577..ede8d91f06dc 100644

--- a/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
+++ b/drivers/media/platform/rockchip/hdmirx/rk_hdmirx.c
@@ -1674,7 +1675,7 @@ static int hdmirx_wait_lock_and_get_timing(struct
rk_hdmirx_dev *hdmirx_dev)
      }

      hdmirx_reset_dma(hdmirx_dev);
-     usleep_range(200*1000, 200*1010);
+     usleep_range(500*1000, 500*1010);
      hdmirx_format_change(hdmirx_dev);

      return 0;
```

### 8.7 Le changement de résolution source échoue {#87-source-resolution-change-fails}

La source rapporte cela sur les ordinateurs Apple, les cartes graphiques NVIDIA et certains ordinateurs portables utilisant des systèmes d'exploitation chinois. Lors d'un changement de résolution, le pilote abaisse puis relève normalement le HPD pour se reconnecter. Le périphérique source peut interpréter cela comme une suppression du récepteur et annuler la modification. Configurez HPD en tant que GPIO afin qu'il reste élevé tout au long du changement de résolution.

Demander le correctif correspondant par l'intermédiaire de Redmine: rk3588_hdmirx_config_hpd_as_gpio_config_scdc_pwr_asap_230513.patch.

### 8.8 Mesure TMDSCLK incorrecte {#88-incorrect-tmdsclk-measurement}

Ceci est généralement signalé pour une entrée RVB 4K @ 60 : la source fournit TMDSCLK à 594 M, mais le pilote mesure 148,5 M, produisant des fréquences d'images et d'échantillonnage audio incorrectes. Consultez le journal des erreurs TMDSCLK.

Demander le correctif via Redmine: rk3588_a12_hdmirx_patch_fps_err_0714.patch.

### 8.9 Clignote noir dans les scénarios de sources spéciales {#89-black-flashes-in-special-source-scenarios}

L'ouverture de certaines pages Web, comme Youku ou le blagli orthographique de la source, ou le redimensionnement des fenêtres peuvent modifier le signal ou augmenter les erreurs, provoquant indirectement des interruptions ou une perte de verrouillage.

(1) Une interruption déclenche la reconnexion : fermez l'aperçu pour identifier l'interruption dans les journaux et vérifiez si la désactivation de cette interruption résout le problème. La source recommande de soumettre un problème avec Redmine.

(2) Des erreurs accrues entraînent une perte de verrouillage : désactivez la vérification des erreurs comme décrit dans la section "Le signal ne se verrouille pas".

## 9. Grumes typiques {#9-typical-logs}

Définissez généralement le niveau de débogage 2 pour obtenir la sortie dmesg appropriée, ou modifiez le code comme décrit dans la section de journalisation.

### 9.1 Journal de connexion à chaud {#91-hot-plug-log}

```text
// 检测到拔出动作
[29830.165185][ T2655] fdee0000.hdmirx-controller: hdmirx_delayed_work_hotplug:
plugin:0

// 关闭中断
[29830.165203][ T2655] fdee0000.hdmirx-controller: hdmirx_interrupts_setup:
disable
// 拉低HPD
[29830.165211][ T2655] fdee0000.hdmirx-controller: hdmirx_hpd_ctrl: disable,
hpd_trigger_level:1
[29830.177109][ T598] fdee0000.hdmirx-controller: hdmirx_query_dv_timings port
has no link!
...
// 检测到插入动作
[29843.128833][ T2655] fdee0000.hdmirx-controller: hdmirx_delayed_work_hotplug:
plugin:1

// 拉高hpd
[29843.139653][ T2655] fdee0000.hdmirx-controller: hdmirx_hpd_ctrl: enable,
hpd_trigger_level:1
...
[29843.247796][ T2655] fdee0000.hdmirx-controller: wait_reg_bit_status: i:0,
time: 10ms
[29843.286353][ T2655] fdee0000.hdmirx-controller: wait_reg_bit_status: i:38,
time: 50ms
[29843.286373][ T2655] rk_hdmirx fdee0000.hdmirx-controller:
hdmirx_audio_interrupts_setup: 1
// HDMI信号锁定
[29843.703996][ T2655] fdee0000.hdmirx-controller:
hdmirx_wait_lock_and_get_timing signal lock ok, i:54!

...
// 图像格式
[30098.978794][ T2655] fdee0000.hdmirx-controller: hdmirx_get_pix_fmt: pix_fmt:
YUV422
[30098.978803][ T2655] fdee0000.hdmirx-controller: hdmirx_get_colordepth:
color_depth: 24, reg_val:4
// 详细分辨率timing
[30098.978813][ T2655] fdee0000.hdmirx-controller: get timings from ctrl
[30098.978819][ T2655] fdee0000.hdmirx-controller: act:1920x1080,
total:2200x1125, fps:60, pixclk:148500000
[30098.978825][ T2655] fdee0000.hdmirx-controller: hfp:84, hs:48, hbp:148, vfp:4,
vs:5, vbp:36

// TMDS CLK
[30098.978829][ T2655] fdee0000.hdmirx-controller: tmds_clk:148500000
[30098.978835][ T2655] fdee0000.hdmirx-controller: interlace:0, fmt:1, vic:127,
color:24, mode:hdmi
[30098.978840][ T2655] fdee0000.hdmirx-controller: deframer_st:0x11
...
// 上报分辨率变化事件
[30099.023034][ T2655] fdee0000.hdmirx-controller: hdmirx_format_change: New
format: 1920x1080p60.00 (2200x1125)
[30099.023039][ T2655] fdee0000.hdmirx-controller: hdmirx_format_change: queue
res_chg_event
```

### 9.2 Journal des changements de résolution {#92-resolution-change-log}

```text
// 信号变化，检测到数据误码中断
[ 312.662740][ C4] fdee0000.hdmirx-controller: avpunit_0_int_handler:
avp0_st:0x700000

[ 312.662750][ C4] fdee0000.hdmirx-controller: mu2_st:0x2
// TMDS信号变化中断
[ 312.662756][ C4] fdee0000.hdmirx-controller: mainunit_2_int_handler:
TMDSVALID_STABLE_CHG
[ 312.662760][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq
[ 312.688916][ T196] fdee0000.hdmirx-controller: hdmirx_delayed_work_audio: no
supported fs(0), cur_state 0
[ 312.688928][ T196] rk_hdmirx fdee0000.hdmirx-controller: audio off
// 进入切换分辨率流程，当前HDMI状态为插入
[ 312.723309][ T196] fdee0000.hdmirx-controller:
hdmirx_delayed_work_res_change: plugin:1

[ 312.723316][ T196] fdee0000.hdmirx-controller: hdmirx_interrupts_setup:
disable
[ 312.724986][ C4] fdee0000.hdmirx-controller: mu0_st:0x4000000
[ 312.724991][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq
// 相关配置完成后拉高HPD
[ 312.725000][ T196] fdee0000.hdmirx-controller: hdmirx_hpd_ctrl: enable,
hpd_trigger_level:1
...
// 信号锁定
fdee0000.hdmirx-controller: hdmirx_wait_lock_and_get_timing signal lock ok, i:2!
...
// 获取新的分辨率，图像格式等

[ 312.849040][ T196] fdee0000.hdmirx-controller: hdmirx_get_pix_fmt: pix_fmt:
YUV420
[ 312.849049][ T196] fdee0000.hdmirx-controller: hdmirx_get_colordepth:
color_depth: 24, reg_val:4
[ 312.849056][ T196] fdee0000.hdmirx-controller: get timings from ctrl
[ 312.849060][ T196] fdee0000.hdmirx-controller: act:3840x2160,
total:4400x2250, fps:60, pixclk:296996000
[ 312.849064][ T196] fdee0000.hdmirx-controller: hfp:84, hs:48, hbp:148, vfp:8,
vs:10, vbp:72
[ 312.849067][ T196] fdee0000.hdmirx-controller: tmds_clk:296996000
[ 312.849070][ T196] fdee0000.hdmirx-controller: interlace:0, fmt:3, vic:127,
color:24, mode:hdmi
```

### 9.3 Journal des erreurs de déverrouillage du signal {#93-signal-unlocked-error-log}

```text
// 信号未锁定
[ 285.949990][ T191] fdee0000.hdmirx-controller:
hdmirx_wait_lock_and_get_timing signal not lock, tmds_clk_ratio:0

[ 285.950011][ T191] fdee0000.hdmirx-controller:
hdmirx_wait_lock_and_get_timing mu_st:0x0, scdc_st:0x0, dma_st10:0x10
...
// 读取到错误的分辨率
[ 257.222739][ T193] fdee0000.hdmirx-controller: get timings from dma
[ 257.222744][ T193] fdee0000.hdmirx-controller: act:39024x0, total:17732x1,
fps:8375, pixclk:148500000
[ 257.222749][ T193] fdee0000.hdmirx-controller: hfp:4294904560, hs:184,
hbp:41260, vfp:1, vs:0, vbp:0
[ 257.222753][ T193] fdee0000.hdmirx-controller: tmds_clk:148500000
[ 257.222758][ T193] fdee0000.hdmirx-controller: interlace:0, fmt:0, vic:127,
color:24, mode:dvi

// 连续读取到错误分辨率
[ 257.254994][ T193] fdee0000.hdmirx-controller: hdmirx_try_to_get_timings: res
not stable!
```

### 9.4 Journal d'activation/désactivation du flux du pilote {#94-driver-stream-onoff-log}

```text
// 开流使能dma，获取到30帧数据打印
[ 2360.096789][ T473] fdee0000.hdmirx-controller: hdmirx_start_streaming:
start_stream cur_buf y_addr:0x10700000, uv_addr:0x10700000

[ 2360.096813][ T473] fdee0000.hdmirx-controller: hdmirx_start_streaming: enable
dma
[ 2360.689582][ T205] fdee0000.hdmirx-controller: rcv frames
...
// 关流
[ 2475.818301][ T473] fdee0000.hdmirx-controller: stream start stopping
[ 2475.818575][ T205] fdee0000.hdmirx-controller: hdmirx_dma_irq_handler: stop
stream!
[ 2475.818613][ T473] fdee0000.hdmirx-controller: stream stopping finished
```

### 9.5 Sortie de flux HDMI IN {#95-hdmi-in-stream-output}

```text
// 查看数据流打印需要将log等级开到3，每隔半帧打印一句log，打印如下：
[ 2778.207227][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080

[ 2778.215891][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.223889][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080
[ 2778.232559][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.240557][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080
[ 2778.249222][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.257226][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080
[ 2778.265887][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.273887][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080
[ 2778.282557][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
```

### 9.6 Journal des erreurs de déverrouillage du signal {#96-signal-unlocked-error-log}

```text
// 信号未锁定
[ 285.949990][ T191] fdee0000.hdmirx-controller:
hdmirx_wait_lock_and_get_timing signal not lock, tmds_clk_ratio:0

[ 285.950011][ T191] fdee0000.hdmirx-controller:
hdmirx_wait_lock_and_get_timing mu_st:0x0, scdc_st:0x0, dma_st10:0x10
...
// 读取到错误的分辨率
[ 257.222739][ T193] fdee0000.hdmirx-controller: get timings from dma
[ 257.222744][ T193] fdee0000.hdmirx-controller: act:39024x0, total:17732x1,
fps:8375, pixclk:148500000
[ 257.222749][ T193] fdee0000.hdmirx-controller: hfp:4294904560, hs:184,
hbp:41260, vfp:1, vs:0, vbp:0
[ 257.222753][ T193] fdee0000.hdmirx-controller: tmds_clk:148500000
[ 257.222758][ T193] fdee0000.hdmirx-controller: interlace:0, fmt:0, vic:127,
color:24, mode:dvi

// 连续读取到错误分辨率
[ 257.254994][ T193] fdee0000.hdmirx-controller: hdmirx_try_to_get_timings: res
not stable!
```

### 9.7 Perte du verrouillage après un verrouillage réussi {#97-loss-of-lock-after-successful-locking}

```text
// 驱动开流
[140.628993][ T1525] fdee0000.hdmirx-controller: hdmirx_start_streaming:
start_stream cur_buf y_addr:0x10b00000, uv_addr:0x10b00000

[140.629009][ T1525] fdee0000.hdmirx-controller: hdmirx_start_streaming: enable
dma
[140.632067][ T198] fdee0000.hdmirx-controller: line_flag_int_handler: last have
no dma_idle_irq
[141.223426][ T198] fdee0000.hdmirx-controller: rcv frames
// 预览3s后检测到信号变化
[144.955132][ C4] fdee0000.hdmirx-controller: mu0_st:0xc0000000
[144.955142][ C4] fdee0000.hdmirx-controller: mu2_st:0x2
[144.955173][ C4] fdee0000.hdmirx-controller: mainunit_2_int_handler:
TMDSVALID_STABLE_CHG
[144.955179][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler: en_fiq
[144.958942][ T1525] fdee0000.hdmirx-controller: stream start stopping
...

// 锁定后报TMDSVALID_STABLE_CHG、TMDSQPCLK_LOCKED_CHG、TMDSQPCLK_OFF_CHG、AVP1中断
[ 176.865529][ T55] fdee0000.hdmirx-controller: hdmirx_format_change: New
format: 1920x1200p59.99 (2592x1242)
[ 176.873290][ T55] fdee0000.hdmirx-controller: hdmirx_format_change: queue
res_chg_event
[ 176.873311][ T55] fdee0000.hdmirx-controller: hdmirx_set_ddr_store_fmt:
pix_fmt: RGB888, DMA_CONFIG1:0x12000001
[ 176.873317][ T55] fdee0000.hdmirx-controller: hdmirx_interrupts_setup:
enable
[ 176.873355][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler: hdmi
irq not handled!
[ 176.873358][ C4] fdee0000.hdmirx-controller: avp0:0x0, avp1:0x0, mu0:0x0,
mu2:0x0, pk0:0x800, pk2:0x0, scdc:0x0
[ 177.389362][ C4] fdee0000.hdmirx-controller: avpunit_0_int_handler:

avp0_st:0x200000
[ 177.389378][ C4] fdee0000.hdmirx-controller: mu2_st:0x2
[ 177.389397][ C4] fdee0000.hdmirx-controller: mainunit_2_int_handler:
TMDSVALID_STABLE_CHG
[ 177.389403][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq
[ 177.390164][ C4] fdee0000.hdmirx-controller: mu0_st:0x10
[ 177.390185][ C4] fdee0000.hdmirx-controller: mainunit_0_int_handler:
TMDSQPCLK_LOCKED_CHG
[ 177.390189][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq
[ 177.392165][ C4] fdee0000.hdmirx-controller: mu0_st:0x10

[ 177.392185][ C4] fdee0000.hdmirx-controller: mainunit_0_int_handler:
TMDSQPCLK_OFF_CHG
[ 177.392190][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq
[ 177.393391][ C4] fdee0000.hdmirx-controller: mu2_st:0x2
[ 177.393410][ C4] fdee0000.hdmirx-controller: mainunit_2_int_handler:
TMDSVALID_STABLE_CHG
[ 177.393415][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq
[ 177.397433][ C4] fdee0000.hdmirx-controller: avpunit_1_int_handler:
avp1_st:0x40000000
[ 177.397445][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq

[ 177.397994][ C4] fdee0000.hdmirx-controller: avpunit_1_int_handler:
avp1_st:0x80000000
[ 177.398002][ C4] fdee0000.hdmirx-controller: hdmirx_hdmi_irq_handler:
en_fiq
```

### 9.8 Erreur de mesure TMDSCLK {#98-tmdsclk-measurement-error}

```text
// 源端实际输入4k@60 实际tmdsclk为594M
[147.366197][ T192] fdee0000.hdmirx-controller: get timings from ctrl
[147.366201][ T192] fdee0000.hdmirx-controller: act:3840x2160, total:4400x2250,

fps:16, pixclk:153864000
[147.366206][ T192] fdee0000.hdmirx-controller: hfp:176, hs:88, hbp:296, vfp:8,
vs:10, vbp:72
[147.366210][ T192] fdee0000.hdmirx-controller: tmds_clk:153864000,
pix_clk:153864000
[147.366214][ T192] fdee0000.hdmirx-controller: interlace:0, fmt:0, vic:0,
color:24, mode:hdmi
...
// 由于tmdsclk统计错误导致音频采样率错误
[152.555134][ T187] rk_hdmirx fdee0000.hdmirx-controller:
hdmirx_delayed_work_audio: audio underflow and overflow 0x3000000, with fs
invalid 12400
[152.555191][ T187] rk_hdmirx fdee0000.hdmirx-controller: hdmirx_audio_fifo_init
[152.758428][ T192] rk_hdmirx fdee0000.hdmirx-controller:
hdmirx_delayed_work_audio: audio underflow and overflow 0x3000000, with fs
invalid 12400

[152.758458][ T192] rk_hdmirx fdee0000.hdmirx-controller: hdmirx_audio_fifo_init
[152.965070][ T192] rk_hdmirx fdee0000.hdmirx-controller:
hdmirx_delayed_work_audio: audio underflow and overflow 0x3000000, with fs
invalid 12400
[152.965093][ T192] rk_hdmirx fdee0000.hdmirx-controller: hdmirx_audio_fifo_init
```

### 9.9 Redémarrages lors d'un branchement à chaud ou d'un changement de résolution {#99-reboots-on-hot-plug-or-resolution-change}

Erreur de pointeur nul et redémarrage après débranchement :

```text
[ 453.482730][ T819] fdee0000.hdmirx-controller: hdmirx_set_fmt: req(3840,
2160), out(3840, 2160), fmt:0x33524742

[ 453.482745][ T819] fdee0000.hdmirx-controller: hdmirx_get_content_type:
Graphics
[ 453.482752][ T819] fdee0000.hdmirx-controller: hdmirx_get_pix_fmt: pix_fmt:
RGB888
[ 453.987489][ T819] fdee0000.hdmirx-controller: C-Plane 0 size: 24883200,
Total imagesize: 24883200
[ 453.987524][ T819] fdee0000.hdmirx-controller: hdmirx_set_fmt: req(3840,
2160), out(3840, 2160), fmt:0x33524742
[ 453.987539][ T819] fdee0000.hdmirx-controller: hdmirx_get_content_type:
Graphics
[ 453.987545][ T819] fdee0000.hdmirx-controller: hdmirx_get_pix_fmt: pix_fmt:
RGB888
[ 454.111292][ C3] hrtimer: interrupt took 15194002 ns

[ 454.144120][ T3686] Unable to handle kernel paging request at virtual address
ffffffc0c684007d
DDR 73dffea49e typ 23/09/20-14:18:32,fwver: v1.14
LPDDR4X, 2112MHz
channel[0] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB
channel[1] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB
channel[2] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB

[ 4088.362084][T31719] Unable to handle kernel paging request at virtual address
0000000200000077
[ 4088.364060][ T268] dw-hdcp fde70000.hdcp: hdcp reset
[ 4088.366597][T31719] Mem abort info:

[ 4088.366599][T31719] ESR = 0x96000005
[ 4088.366601][T31719] EC = 0x25: DABT (current EL), IL = 32 bits
[ 4088.366602][T31719] SET = 0, FnV = 0
[ 4088.366604][T31719] EA = 0, S1PTW = 0
[ 4088.366604][T31719] Data abort info:
[ 4088.366606][T31719] ISV = 0, ISS = 0x00000005
[ 4088.366607][T31719] CM = 0, WnR = 0
[ 4088.366609][T31719] user pgtable: 4k pages, 39-bit VAs, pgdp=000000010318c000
[ 4088.366614][T31719] [0000000200000077] pgd=0000000000000000
[ 4088.367094][ T580] Unable to handle kernel write to read-only memory at
virtual address ffffffc008105928
[ 4088.367373][T31719] , p4d=0000000000000000
[ 4088.367375][ C1] ------------[ cut here ]------------
[ 4088.367386][ C1] WARNING: CPU: 1 PID: 0 at kernel/workqueue.c:1660
queue_delayed_work_on+0xb4/0x114
```

Interruption liée à HDMIRX suivie d'un redémarrage après débranchement :

```text
[ 417.412262][ T827] fdee0000.hdmirx-controller: C-Plane 0 size: 24883200,
Total imagesize: 24883200

[ 417.412293][ T827] fdee0000.hdmirx-controller: hdmirx_set_fmt: req(3840,
2160), out(3840, 2160), fmt:0x33524742
[ 417.412308][ T827] fdee0000.hdmirx-controller: hdmirx_get_content_type:
Graphics
[ 417.412314][ T827] fdee0000.hdmirx-controller: hdmirx_get_pix_fmt: pix_fmt:
RGB888
[ 417.666427][ C4] fdee0000.hdmirx-controller: mu0_st:0xc0000000
[ 417.666443][ C4] fdee0000.hdmirx-controller: hdmirx_interrupts_setup:
disable
[ 417.666468][ C4] fdee0000.hdmirx-controller: mainunit_2_int_handler:
TMDSVALID_STABLE_CHG
[ 417.666581][ T3437] ------------[ cut here ]------------
DDR 73dffea49e typ 23/09/20-14:18:32,fwver: v1.14

LPDDR4X, 2112MHz
channel[0] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB
channel[1] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB
channel[2] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB
```

Redémarrez lorsque la diffusion démarre après l'insertion :

```text
[  31.300604][ T556] fdee0000.hdmirx-controller: hdmirx_get_color_range:
color_range: limit
[  31.300662][ T556] fdee0000.hdmirx-controller: hdmirx_get_color_space: video

standard: xvYCC601
[  31.316905][ T556] fdee0000.hdmirx-controller: hdmirx_start_streaming:
start_stream cur_buf y_addr:0x10900000, uv_addr:0x10900000
[  31.316924][ T556] fdee0000.hdmirx-controller: hdmirx_start_streaming: enable
dma
[ 417.666581][ T3437] ------------[ cut here ]------------
DDR 73dffea49e typ 23/09/20-14:18:32,fwver: v1.14
LPDDR4X, 2112MHz
channel[0] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB
channel[1] BW=16 Col=10 Bk=8 CS0 Row=16 CS1 Row=16 CS=2 Die BW=16 Size=2048MB
```

Écran noir ou vert après insertion ; débrancher/rebrancher ou changer de source ne restaure pas l’image.

La source signale certaines entrées provoquant un défaut HDMIRX sans défaut de bus. DMA ne parvient alors pas à transférer les données, produisant un écran noir. Définissez le niveau de journalisation 3 et vérifiez si les interruptions liées au DMA alternent normalement. L'absence de dma_idle_irq est également révélatrice de ce problème.

Journal normal :

```text
[ 2778.207227][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080
[ 2778.215891][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.223889][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080

[ 2778.232559][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.240557][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x80, st13:1080
[ 2778.249222][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
```

Journal anormal :

```text
[ 2778.215891][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.232559][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540

[ 2778.249222][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.265887][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
[ 2778.282557][ T205] fdee0000.hdmirx-controller: dma_irq st1:0x100, st13:540
```

## 10. Patches pour les problèmes de redémarrage {#10-patches-for-reboot-problems}

Mettre à jour le SDK peut réduire la probabilité de reboots liés au HDMIRX selon la source; il ne prétend pas les éliminer. Le code soumis est inclus dans les versions suivantes:

| Version du SDK | noyau |
| --- | --- |
| android-12.0-mid-rkr14 | 5.10 |
| android-13.0-mid-rkr6 | 5.10 |
| android-14.0-mid-rkr1 | 6.1 |
| Linux-5.10-gen-rkr5 | 5.10 |

Remarque : NVR-sdk-v1.7 n'inclut pas les derniers correctifs de redémarrage décrits par la source ; ils doivent être fournis séparément.

Si le SDK n'a pas été mis à niveau vers l'une des versions répertoriées, appliquez les correctifs distincts référencés par la source : https://redmine.rock-chips.com/documents/130.

noyau-5.10

Méthode 1 : conservez vos propres modifications, appliquez les correctifs correspondants à l'aide de git am, puis restaurez vos modifications manuellement.

Méthode 2 : remplacez les sources du pilote sous ../hdmirx/, appliquez les correctifs 0009, 0010 et 0022, puis restaurez vos propres modifications. Il s'agit de la procédure de mise à niveau de la source, et non d'une action effectuée lors de la préparation de cet article.

rkbin

La source mentionne rk3588_bl31_v1.41.elf et nécessite une version au moins après v1.39, puis nomme rk3588_bl31_v1.39.elf comme référence. Le libellé inclusif/exclusif est incohérent; vérifier la version requise BL31 pour le SDK réel plutôt que de deviner.

Vérifiez la version dans : `vim rkbin/RKTRUST/RK3588TRUST.ini`.

La source recommande généralement la version 1.42, qui traite également d'autres problèmes DDR ; bulletin de mise à jour : https://redmine.rock-chips.com/issues/441328.

Mettre à jour la version correspondante de ddr_bin avec BL31.

Après avoir mis à jour BL31 et clignotant U-Boot, inspecter le journal de démarrage pour confirmer le remplacement. La source donne l'horodatage de construction suivant pour v1.42:

```text
INFO: Preloader serial: 2
NOTICE: BL31: v2.3():v2.3-639-g87bcc5dfe:derrick.huang
NOTICE: BL31: Built : 18:06:16, Sep 9 2023
```

Après avoir appliqué les correctifs, vérifiez que les fonctions importantes suivantes correspondent :

Configuration des interruptions :

```text
static void hdmirx_interrupts_setup(struct rk_hdmirx_dev *hdmirx_dev, bool en)
{

   struct v4l2_bt_timings *bt = &hdmirx_dev->timings.bt;

   v4l2_dbg(1, debug, &hdmirx_dev->v4l2_dev, "%s: %sable\n",
         __func__, en ? "en" : "dis");

   if (en && bt->pixelclock > 590000000 && hdmirx_dev->pix_fmt != HDMIRX_YUV420)
{
      hdmirx_update_bits(hdmirx_dev, VMON_CONTROL,
              VMON_IRQ_THR_MASK, VMON_IRQ_THR_MASK);
      hdmirx_update_bits(hdmirx_dev, VMON_CONTROL2,
              VMON_IRQ_VERTICAL_MASK |
              VMON_IRQ_HORIZONAL_MASK,
              VMON_IRQ_VERTICAL_SEL(0x1f) |

              VMON_IRQ_HORIZONAL_SEL(0x1f));
      hdmirx_update_bits(hdmirx_dev, DEFRAMER_CONFIG0,
              VS_REMAPFILTER_EN_QST |
              VS_FILTER_ORDER_QST_MASK |
              HS_FILTER_ORDER_QST_MASK,
              VS_REMAPFILTER_EN_QST |
              VS_FILTER_ORDER_QST(0x3) |
              HS_FILTER_ORDER_QST(0x0));
   } else {
      hdmirx_update_bits(hdmirx_dev, VMON_CONTROL,
              VMON_IRQ_THR_MASK, 0);
      hdmirx_update_bits(hdmirx_dev, VMON_CONTROL2,

              VMON_IRQ_VERTICAL_MASK |
              VMON_IRQ_HORIZONAL_MASK,
              VMON_IRQ_VERTICAL_SEL(0x1f) |
              VMON_IRQ_HORIZONAL_SEL(0x0));
      hdmirx_update_bits(hdmirx_dev, DEFRAMER_CONFIG0,
              HS_FILTER_ORDER_QST_MASK,
              HS_FILTER_ORDER_QST(0x3));
   }
```

En streaming :

```text
static int hdmirx_start_streaming(struct vb2_queue *queue, unsigned int count)
{
   ...

   touch_flag = (hdmirx_dev->bound_cpu << 1) | 0x1;
   sip_hdmirx_config(HDMIRX_AUTO_TOUCH_EN, 0, touch_flag, 100);
   ...
   sip_hdmirx_config(HDMIRX_INFO_NOTIFY, 0, DMA_CONFIG6, HDMIRX_DMA_EN);
   ...
}
```

Modifications spéciales

Certains clients ont signalé une probabilité de redémarrage plus élevée dans les chemins à travers des commutateurs ou des ponts tels que DP-à-HDMI. L'analyse nécessite l'intervention du fournisseur de pont. La source identifie Lontium LT8641 (interrupteur) et LT8711 (DP2HDMI) comme ayant des optimisations pour les scénarios de prise chaude RK3588; consultez le fournisseur pour le firmware correspondant et testez-le. Ce sont des rapports sources, pas des résultats de validation ArmSoM.

{% endraw %}
