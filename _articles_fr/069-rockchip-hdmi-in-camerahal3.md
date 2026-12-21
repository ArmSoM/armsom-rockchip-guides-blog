---
title: 'Rockchip HDMI IN avec CameraHAL3: Cordage, configuration et débogage RK628D'
description: Suivez le pilote RK628D et CameraHAL3 qui traversent les flux DTS, XML, EDID, APK et les journaux, avec des exemples de sources complètes pour évaluer une adaptation ArmSoM.
translation_key: 069-rockchip-hdmi-in-camerahal3
slug: 069-rockchip-hdmi-in-camerahal3
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: camera
products: []
tags:
- Rockchip
- Entrée HDMI
- CaméraHAL3
- Android
- Linux
keywords: ArmSoM Rockchip HDMI EN RK628D CameraHAL3
excerpt: Suivez le pilote RK628D et CameraHAL3 qui traversent les flux DTS, XML, EDID, APK et les journaux, avec des exemples de sources complètes pour évaluer une adaptation ArmSoM.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip HDMI IN avec CameraHAL3: Cordage, configuration et débogage RK628D

Il s'agit d'une référence de plate-forme Rockchip, et non d'un didacticiel testé sur le matériel ArmSoM. Les exemples, les journaux, les chiffres de latence et les demandes de support appartiennent au document original. Avant de les adapter à ArmSoM, vérifiez le SoC exact, le routage des entrées HDMI de la carte, la puce/le câblage du pont, les horloges et l'alimentation, le SDK/BSP, le noyau et Android HAL. La prise en charge de tous les conseils ne doit pas être déduite. Seul un PDF chinois a été fourni. L'anglais et le russe traduisent entièrement son corps technique, et les trois articles utilisent les figures originales chinoises ; le texte à l’intérieur des images n’a pas été représenté en anglais. Les commentaires sur le code et la langue source sont conservés. Aucune commande de flashage, d'enregistrement, d'autorisation ou SELinux n'a été exécutée.

Version technique source : V1.1.0. L'original utilise des résolutions RK628D et Android 9.0 et décrit hotplug et adaptative 4KP30, 1080P60, 720P60, 576P50 et 480P60. Le tableau enregistre la portée de la source, pas la validation de chaque combinaison.

| Plateforme de puces | Noyau | Android |
| --- | --- | --- |
| RK3288 / RK3326 / RK3368 / RK3399 / RK3566 / RK3568 | Linux 4.4 / 4.19 | 9.0 / 10.0 / 11.0 |

[Notes éditoriales](/docs/rockchip-hdmi-in-camerahal3/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. Code du pilote HDMI IN {#1-hdmi-in-driver-code}

### 1.1 Mise en œuvre de HDMI IN avec RK628D {#11-implementing-hdmi-in-with-rk628d}

![Schéma de bloc RK AP et RK628D — PDF chinois p. 4](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p4-1.webp)

Schéma de bloc RK AP et RK628D — PDF chinois p. 4

RK628D est un périphérique MFD avec pilote MFD et pilotes pour modules d'interface individuels. RK628D HDMI RX to MIPI CSI TX est utilisé pour HDMI IN: RK628D est traité comme un appareil similaire à une caméra, avec des pilotes mis en œuvre dans le cadre V4L2. Parce que cela diffère de l'affichage DRM framework, seuls les pilotes COMBRXPHY et COMBTXPHY sont réutilisés; contrôleur HDMI RX, Post Process et MIPI CSI TX sont réimplantés dans V4L2.

Code du pilote associé :

```text
drivers/mfd/rk628.c


drivers/gpu/drm/rockchip/rk628/rk628_combrxphy.c

drivers/gpu/drm/rockchip/rk628/rk628_combtxphy.c

drivers/media/i2c/rk628_csi.c
```

Configuration du noyau :

```text
CONFIG_MFD_RK628=y

CONFIG_VIDEO_RK628_CSI=y


CONFIG_DRM_ROCKCHIP_RK628=y
```

### 1.2 Implémentation de HDMI IN avec d'autres puces de pont {#12-implementing-hdmi-in-with-other-bridge-chips}

D'autres puces de pont n'utilisent pas un pilote MFD; elles implémentent les pilotes de périphériques I2C directement dans le cadre V4L2. Des exemples incluent TC358743, TC358749 et LT6911UXC.

Code du pilote associé :

```text
drivers/media/i2c/tc35874x.c


drivers/media/i2c/lt6911uxc.c
```

Configuration du noyau :

```text
CONFIG_VIDEO_TC35874X=y

CONFIG_VIDEO_LT6911UXC=y
```

## 2. Cadre vidéo HDMI IN {#2-hdmi-in-video-framework}

La vidéo HDMI IN présente RK628D comme un appareil de caméra MIPI SoC. Les données vidéo sont reçues par le biais de la caméra et affichées par l'APK. La gestion des prises chaudes HDMI IN et l'adaptation automatique à la résolution d'entrée sont ajoutées pour répondre aux exigences d'application HDMI IN.

### 2.1 Flux de travail HDMI IN APK {#21-hdmi-in-apk-workflow}

![Déroulement de l'APK — chinois PDF p. 6](/assets/localized/figures/en/6a092b74c452a0cdfb23.webp)

Déroulement de l'APK — chinois PDF p. 6

### 2.2 Architecture du pilote RK628D {#22-rk628d-driver-architecture}

Le pilote RK628D possède trois domaines principaux nécessitant une attention particulière : l'initialisation, la manipulation des interruptions de prise de courant et la gestion des interruptions de changement de résolution. Consultez les diagrammes de flux suivants.

![Flux de hotplug du pilote — PDF chinois p. 8](/assets/localized/figures/en/0ea578f6468dce01bbf2.webp)

Flux de hotplug du pilote — PDF chinois p. 8

![Flux d'initialisation du pilote — chinois PDF p. 8](/assets/localized/figures/en/0602354d8379f3a0b009.webp)

Flux d'initialisation du pilote — chinois PDF p. 8

![Flux de changement de résolution — chinois PDF p. 9](/assets/localized/figures/en/0861302c784db5e2cd69.webp)

Flux de changement de résolution — chinois PDF p. 9

## 3. Configuration {#3-configuration}

HDMI IN nécessite la mise à niveau du SDK vers au moins la version spécifiée et l'ajustement de la configuration de la carte pour qu'elle corresponde aux connexions matérielles réelles.

### 3.1 Exigences du code SDK {#31-sdk-code-requirements}

Remarque : les ID de validation peuvent différer.

Le noyau/code doit contenir les commits suivants :

```text
git log drivers/gpu/drm/rockchip/rk628/
```

![Historique des commits de DRM RK628 — PDF chinois p. 10](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p10-1.webp)

Historique des commits de DRM RK628 — PDF chinois p. 10

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
wendingxian@ubuntu:~/rk3288_9.0_int/kernel$ git log drivers/gpu/drm/rockchip/rk628/
commit 2420e34afd4dbd0045e13222165b159bb62df151
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Wed Apr 21 10:19:19 2021 +0800

    drm: rockchip: rk628: the combrxphy cable mode wait for clk to stabilize

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: I7502b8f71f4fcc376a925045adbe6148ebdc2d3f

commit 403cf034772cd268eb6554f577d98462c007a90f
Author: Shunqing Chen <csq@rock-chips.com>
Date:   Wed Apr 7 09:10:10 2021 +0800

    drm: rockchip: rk628: post_process: recalculate dst clock

    Signed-off-by: Shunqing Chen <csq@rock-chips.com>
    Change-Id: I93388ba499f0d74c5f5c549decc83f3225ae1b82

commit 71d16a0f377366d398af6b4f2ea7f53b4fbaf91b
Author: Guochun Huang <hero.huang@rock-chips.com>
Date:   Thu Jan 7 16:15:30 2021 +0800

    drm/rockchip/rk628: fix no_connector found when find_connector_by_bridge

    Change-Id: Id530565a1165957ffc1cb4604fe9a14fe7537ed5
    Signed-off-by: Guochun Huang <hero.huang@rock-chips.com>

commit 744285a44b5bdf864cad77dd18450c8ec0a1129e
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Mon Dec 14 15:25:19 2020 +0800

    drm: rockchip: rk628: add rk628 combrx-phy support for HDMIRX cable mode

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: I4c02fb6add7cce5fef8a52853c35f113b53040ff
```

```text
git log drivers/media/i2c/rk628_csi.c
```

![Le pilote CSI RK628 s'engage — chinois PDF p. 11](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p11-1.webp)

Le pilote CSI RK628 s'engage — chinois PDF p. 11

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
wendingxian@ubuntu:~/rk3288_9.0_int/kernel$ git log drivers/media/i2c/rk628_csi.c
commit 57edf24f52778f6eafad004bc70bd1f71525a28c (HEAD -> develop-4.4)
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Wed Apr 28 16:25:13 2021 +0800

    media: i2c: rk628csi: upgrade the driver version to v0.0.3

    Modify RK628_CSI_PIXEL_RATE_LOW to 400M.

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: I024a0c24f7e61e9314e9e6f24c78f24ec403e4e4

commit ed3d2ca11c2e0635b423d24977cdab6894e90400
Author: Shunhua Lan <lsh@rock-chips.com>
Date:   Sun Apr 25 18:48:28 2021 +0800

    media: i2c: rk628csi: fix mask for clkrate and fs audio align to 100

    Signed-off-by: Shunhua Lan <lsh@rock-chips.com>
    Change-Id: I15b290319463f1b41e6908e54caa99ef9c6db4f4

commit 2ac8d31dbbcfa7cd0b43d20834cd31341c6da7be
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Wed Apr 21 15:14:20 2021 +0800

    media: i2c: rk628csi: upgrade the driver version to v0.0.2

    1.The hpd effective level can be configured to be inverted, when the hpd
    output circuit is reversed.
```

Le code hardware/rockchip/camera/ doit contenir le commit suivant :

![Configurer CameraHAL commit — PDF chinois p. 11](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p11-2.webp)

Configurer CameraHAL commit — PDF chinois p. 11

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
commit 4bd9632ed59261e8fc43057b7545cedcde2d927a
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Tue Apr 27 21:16:59 2021 +0800

    Add rk628 configuration for each platform

    include:
    camera3_profiles_rk3288.xml
    camera3_profiles_rk3326.xml
    camera3_profiles_rk3368.xml
    camera3_profiles_rk3399.xml
    camera3_profiles_rk3399pro.xml
    camera3_profiles_rk356x.xml

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: I8d13feca46739df37f7f01e3a02014106ee8e48c
```

Le code device/rockchip/common/ doit contenir le commit suivant :

![Confirmation de la permission de l'appareil — PDF chinois p. 11](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p11-3.webp)

Confirmation de la permission de l'appareil — PDF chinois p. 11

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
commit 17112e1430b0f10a88b57c73ad19203e58f0eeff (HEAD -> mid_9.0, rk/rk
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Tue Apr 27 21:26:48 2021 +0800

    ueventd.rockchip.rc: modify the /dev/v4l-subdev* permission to 666

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: Id4848209fd983f7e525761f19c7f0420b9fee747
```

Le code RKDocs/common/ doit contenir le commit suivant :

![RKDocs APK s'engage — chinois PDF p. 12](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p12-1.webp)

RKDocs APK s'engage — chinois PDF p. 12

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
commit b1a130c7759b7f8588931acc82d5d9b88b38af45 (HEAD -> rk
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Fri May 7 17:27:12 2021 +0800

    add hdmi-in apk based on camerahal3

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: I0dc677d4e0f4bb39fc693bdea73a2eb8a4087935
```

### 3.2 Configuration de la carte {#32-board-configuration}

Le SDK comprend une configuration DTS pour le RK3288 RK628D EVB. Utilisez le fichier suivant comme référence :

```text
arch/arm/boot/dts/rk3288-evb-rk628-hdmi2csi-avb.dts
```

#### 3.2.1 Modules fonctionnels {#321-functional-modules}

RK628D HDMI IN nécessite COMBRXPHY, COMBTXPHY et CSI, ainsi activer ces modules individuellement dans DTS. Laisser d'autres modules non mentionnés à leurs valeurs par défaut rk628.dtsi; ils n'ont pas besoin d'être activés. En particulier, rk628_post_process, rk628_hdmi et rk628_hdmirx appartiennent à des chemins d'affichage RK628D et ne doivent pas être activés pour cette configuration HDMI IN.

```text
&rk628_combrxphy {
      status = "okay";
};


&rk628_combtxphy {
      status = "okay";
};

&rk628_csi {
      status = "okay";
...
```

#### 3.2.2 Connexions matérielles {#322-hardware-connections}

RK628D est un appareil I2C et doit être placé sous le bus I2C correspondant. Les paramètres de connexion principaux sont indiqués ci-dessous:

```text
&i2c1 {
      clock-frequency = <400000>;
      status = "okay";


      rk628: rk628@50 {
           reg = <0x50>;
           interrupt-parent = <&gpio7>;
           interrupts = <15 IRQ_TYPE_LEVEL_HIGH>;
           enable-gpios = <&gpio5 RK_PC2 GPIO_ACTIVE_HIGH>;
           reset-gpios = <&gpio7 RK_PB6 GPIO_ACTIVE_LOW>;
           status = "okay";
      };
};
```

reg: adresse I2C. L'adresse typique de la RK628D 7 bits est 0x50. Lors de l'utilisation de plusieurs appareils RK628D, le sangle GPIO peut changer d'adresse I2C, comme indiqué ci-dessous :

![I2C slave-address GPIO mapping — chinois PDF p. 13](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p13-1.webp)

I2C slave-address GPIO mapping — chinois PDF p. 13

L'adresse I2C comporte 7 bits : les quatre bits supérieurs identifient l'appareil (4b'1010) et les trois bits inférieurs forment l'adresse de l'appareil et peuvent être programmés via GPIO. L'adresse esclave typique est 7'b1010000. Le texte de l'image cite le tableau 5-1, mais sa légende indique le tableau 5-2 ; le mappage d’origine est conservé.

| Bit d'adresse | Nom du tampon | Paramètre GPIO |
| --- | --- | --- |
| cfg_slvadr[2] | IO_GPIO0a1 | GPIO0A_OE[1]=1’b1 |
| cfg_slvadr[1] | IO_GPIO0a0 | GPIO0A_OE[0]=1’b1 |
| cfg_slvadr[0] | IO_GPIO3b3 | GPIO3B_OE[2]=1’b1 |

interruption-parent / interruptions: GPIO connecté au signal d'interruption RK628D.

activ-gpios: contrôle de puissance RK628D GPIO; il peut être omis si la puissance est toujours fournie.

réinitialisation des gpios : contrôle de réinitialisation de RK628D GPIO.

Le module RK628_CSI nécessite également des paramètres de connexion matérielle, comme suit:

```text
&rk628_csi {
      status = "okay";
      /*

      * If the hpd output level is inverted on the circuit,
      * the following configuration needs to be enabled.
      */
      /* hpd-output-inverted; */
      plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
      power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
...
```

hpd-output-inverted : inverse la sortie HPD. Activez cette option si le circuit inverse le niveau de sortie HPD.

![Circuit HPD — chinois PDF p. 14](/assets/localized/figures/en/72bbece5154f7ecef299.webp)

Circuit HPD — chinois PDF p. 14

plugin-det-gpios : GPIO de détection de prise HDMI. Vérifiez si le circuit inverse le niveau et configurez correctement le niveau actif.

![Circuit de détection d'insertion — chinois PDF p. 14](/assets/localized/figures/en/dcba2c7185cb985127ba.webp)

Circuit de détection d'insertion — chinois PDF p. 14

power-gpios : GPIO de contrôle de puissance pour le domaine d'alimentation MIPI RX sur l'hôte Rockchip ; il peut être omis si l'alimentation est toujours fournie.

#### 3.2.3 Configuration DTS du pipeline de réception d'images {#323-dts-configuration-of-the-image-reception-pipeline}

Traitez les RK628D, TC35874x, LT6911 et les ponts similaires comme des appareils de type caméra. Comme les capteurs de caméra, ils ont besoin d'un pilote basé sur V4L2. Configurez le pipeline de données de la même manière qu'un capteur MIPI SoC.

Exemple RK3288: pipeline rk628 + isp1:

```text
&rk628_csi {
   status = "okay";
   /*

   * If the hpd output level is inverted on the circuit,
   * the following configuration needs to be enabled.
   */
   /* hpd-output-inverted; */
   plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
   power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
   rockchip,camera-module-index = <0>;
   rockchip,camera-module-facing = "back";
   rockchip,camera-module-name = "RK628-CSI";
   rockchip,camera-module-lens-name = "NC";

   port {

      hdmiin_out0: endpoint {
         remote-endpoint = <&mipi_in>;
         data-lanes = <1 2 3 4>;
      };
   };
};

&mipi_phy_rx0 {
   status = "okay";

   ports {
      #address-cells = <1>;

      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_in: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&hdmiin_out0>;
            data-lanes = <1 2 3 4>;
         };
      };


      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         dphy_rx_out: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&isp_mipi_in>;
         };
      };
   };

};

&rkisp1 {
   status = "okay";
   port {
      #address-cells = <1>;
      #size-cells = <0>;

      isp_mipi_in: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&dphy_rx_out>;
      };
   };

};

&isp_mmu {
```

```text
   rockchip,camera-module-lens-name = "NC";

   port {

      hdmiin_out0: endpoint {
         remote-endpoint = <&mipi_in>;
         data-lanes = <1 2 3 4>;
      };
   };
};

&mipi_phy_rx0 {
   status = "okay";

   ports {
      #address-cells = <1>;

      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_in: endpoint@1 {
           reg = <1>;
           remote-endpoint = <&hdmiin_out0>;
           data-lanes = <1 2 3 4>;
         };
      };


      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         dphy_rx_out: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&isp_mipi_in>;
         };
      };
   };

};

&rkisp1 {
   status = "okay";
   port {
      #address-cells = <1>;
      #size-cells = <0>;

      isp_mipi_in: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&dphy_rx_out>;
      };
   };

};

&isp_mmu {
   status = "okay";
};
```

Exemple RK356x: pipeline rk628 + isp2:

```text
&rk628_csi {
   status = "okay";

   /*
   * If the hpd output level is inverted on the circuit,
   * the following configuration needs to be enabled.
   */
   /* hpd-output-inverted; */
   plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
   power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
   rockchip,camera-module-index = <0>;
   rockchip,camera-module-facing = "back";
   rockchip,camera-module-name = "RK628-CSI";
   rockchip,camera-module-lens-name = "NC";

   port {

      hdmiin_out0: endpoint {
         remote-endpoint = <&mipi_in>;
         data-lanes = <1 2 3 4>;
      };
   };
};

&csi2_dphy_hw {
   status = "okay";
};

&csi2_dphy0 {

   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_in: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&hdmiin_out0>;

           data-lanes = <1 2 3 4>;
         };
      };
      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         csidphy0_out: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&isp0_in>;
         };
      };

   };
};

&rkisp {
   status = "okay";
};

&rkisp_mmu {
   status = "okay";
};

&rkisp_vir0 {

   status = "okay";

   port {
      #address-cells = <1>;
      #size-cells = <0>;

      isp0_in: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&csidphy0_out>;
      };
   };
};
```

Exemple RK356x: rk628 + pipeline vicap:

```text
&rk628_csi {
   status = "okay";

   /*
   * If the hpd output level is inverted on the circuit,
   * the following configuration needs to be enabled.
   */
   /* hpd-output-inverted; */
   plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
   power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
   rockchip,camera-module-index = <0>;
   rockchip,camera-module-facing = "back";
   rockchip,camera-module-name = "RK628-CSI";
   rockchip,camera-module-lens-name = "NC";

   port {

      hdmiin_out0: endpoint {
         remote-endpoint = <&mipi_in>;
         data-lanes = <1 2 3 4>;
      };
   };
};

&csi2_dphy_hw {
   status = "okay";
};
&csi2_dphy0 {
   status = "okay";


   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_in: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&hdmiin_out0>;

            data-lanes = <1 2 3 4>;
         };
      };
      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         csidphy0_out: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&mipi_csi2_input>;
            data-lanes = <1 2 3 4>;
         };

      };
   };
};

&mipi_csi2 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {

         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_csi2_input: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&csidphy0_out>;
            data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;

         #address-cells = <1>;
         #size-cells = <0>;
```

```text
&csi2_dphy0 {
   status = "okay";


   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_in: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&hdmiin_out0>;

           data-lanes = <1 2 3 4>;
         };
      };
      port@1 {
         reg = <1>;
         #address-cells = <1>;
         #size-cells = <0>;

         csidphy0_out: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&mipi_csi2_input>;
           data-lanes = <1 2 3 4>;
         };

      };
   };
};

&mipi_csi2 {
   status = "okay";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {

         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         mipi_csi2_input: endpoint@1 {
           reg = <1>;
           remote-endpoint = <&csidphy0_out>;
           data-lanes = <1 2 3 4>;
         };
      };

      port@1 {
         reg = <1>;

         #address-cells = <1>;
         #size-cells = <0>;
         mipi_csi2_output: endpoint@0 {
           reg = <0>;
           remote-endpoint = <&cif_mipi_in>;

           data-lanes = <1 2 3 4>;
         };
      };
   };
};

&rkcif {
   status = "okay";
};

&rkcif_mipi_lvds {
   status = "okay";


   port {
      cif_mipi_in: endpoint {
         remote-endpoint = <&mipi_csi2_output>;
         data-lanes = <1 2 3 4>;
      };
   };
};

&rkcif_mmu {
   status = "okay";
};
```

### 3.3 Configuration camera3_profiles.xml {#33-camera3_profilesxml-configuration}

camera3_profiles.xml correspond au fichier spécifique à la plate-forme du SDK :

```text
hardware/rockchip/camera/etc/camera/camera3_profiles_rk3xxx.xml
```

Les principales considérations de configuration sont répertoriées ci-dessous. Reportez-vous à la procédure de configuration du capteur SoC pour plus de détails.

name : doit correspondre au nom du pilote et est sensible à la casse.

moduleId: doit correspondre à l'index configuré dans le DTS du pilote.

![Profil de la caméra XML — PDF chinois p. 19](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p19-1.webp)

Profil de la caméra XML — PDF chinois p. 19

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
</Profiles>
<Profiles cameraId="0" name="rk628-csi" moduleId="m00">
    <Supported_hardware>
        <hwType value="SUPPORTED_HW_RKISP1"/>
```

![Index des modules DTS — PDF chinois p. 20](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p20-1.webp)

Index des modules DTS — PDF chinois p. 20

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
&rk628_csi {
    status = "okay";
    /*
     * If the hpd output level is inverted on the circuit,
     * the following configuration needs to be enabled.
     */
    /* hpd-output-inverted; */
    plugin-det-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
    power-gpios = <&gpio0 17 GPIO_ACTIVE_HIGH>;
    rockchip,camera-module-index = <0>;
    rockchip,camera-module-facing = "back";
    rockchip,camera-module-name = "RK628-CSI";
    rockchip,camera-module-lens-name = "NC";
```

scaler.availableStreamConfigurations / scaler.availableMinFrameDurations / scaler.availableStallDurations : configure correctement les résolutions prises en charge par le pilote et les intervalles minimums d'images. Lors de l'ajout d'une nouvelle résolution au pilote, ajoutez sa configuration ici aussi.

![Résolutions XML et durées d'image — PDF chinois p. 20](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p20-2.webp)

Résolutions XML et durées d'image — PDF chinois p. 20

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
<scaler.availableStreamConfigurations value="BLOB,3840x2160,OUTPUT,
    BLOB,1920x1080,OUTPUT,
    BLOB,1280x720,OUTPUT,
    BLOB,720x576,OUTPUT,
    BLOB,720x480,OUTPUT,
    YCbCr_420_888,3840x2160,OUTPUT,
    YCbCr_420_888,1920x1080,OUTPUT,
    YCbCr_420_888,1280x720,OUTPUT,
    YCbCr_420_888,720x576,OUTPUT,
    YCbCr_420_888,720x480,OUTPUT,
    IMPLEMENTATION_DEFINED,3840x2160,OUTPUT,
    IMPLEMENTATION_DEFINED,1920x1080,OUTPUT,
    IMPLEMENTATION_DEFINED,1280x720,OUTPUT,
    IMPLEMENTATION_DEFINED,720x576,OUTPUT,
    IMPLEMENTATION_DEFINED,720x480,OUTPUT" />
<scaler.availableMinFrameDurations value="BLOB,3840x2160,33333333,
    BLOB,1920x1080,16666667,
    BLOB,1280x720,16666667,
    BLOB,720x576,20000000,
    BLOB,720x480,16666667,
    YCbCr_420_888,3840x2160,33333333,
    YCbCr_420_888,1920x1080,16666667,
    YCbCr_420_888,1280x720,16666667,
    YCbCr_420_888,720x576,20000000,
    YCbCr_420_888,720x480,16666667,
    IMPLEMENTATION_DEFINED,3840x2160,33333333,
    IMPLEMENTATION_DEFINED,1920x1080,16666667,
    IMPLEMENTATION_DEFINED,1280x720,16666667,
    IMPLEMENTATION_DEFINED,720x576,20000000,
    IMPLEMENTATION_DEFINED,720x480,16666667"/>
<scaler.availableStallDurations value="BLOB,3840x2160,33333333,
    BLOB,1920x1080,16666667,
    BLOB,1280x720,16666667,
    BLOB,720x576,20000000,
    BLOB,720x480,16666667"/>
```

orientation du capteur : angle de rotation de l'image ; les valeurs prises en charge sont 0, 90, 180 et 270.

![Orientation du capteur XML — PDF chinois p. 21](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p21-1.webp)

Orientation du capteur XML — PDF chinois p. 21

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
<sensor.maxAnalogSensitivity value="2400"/>
<sensor.orientation value="0"/>
<sensor.profileHueSatMapDimensions value="0,0,0"/>
```

### 3.4 Capacités de réception des différentes plateformes {#34-reception-capabilities-of-different-platforms}

Les capacités maximales de réception d'images diffèrent parce que les performances du ISP/VICAP varient selon les plateformes. Voir le tableau des sources ci-après :

| Plateforme de puces | Récepteur | Résolution maximale prise en charge |
| --- | --- | --- |
| RK3288/RK3326/RK3368 | FAI | 1920x1080P60 |
| RK3399 | FAI | 3840x2160P30 (overclocking du ISP requis) |
| RK3566/RK3568 | vicap/fai | 3840x2160P30 |

#### 3.4.1 Configuration de l'overclocking ISP sur RK3399 {#341-configuring-isp-overclocking-on-rk3399}

Configurez PLL_NPLL à 650M :

```text
--- a/arch/arm64/boot/dts/rockchip/rk3399-vop-clk-set.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3399-vop-clk-set.dtsi

@@ -148,7 +148,7 @@
                  <50000000>, <100000000>,
                  <75000000>, <75000000>,
                  <816000000>, <816000000>,
-                 <600000000>, <200000000>,
+                 <650000000>, <200000000>,
                  <800000000>, <150000000>,
                  <75000000>, <37500000>,
                  <300000000>, <100000000>,
```

Changer la fréquence maximale de ISP RK3399 prise en charge à 650M:

```text
--- a/drivers/media/platform/rockchip/isp1/dev.c
+++ b/drivers/media/platform/rockchip/isp1/dev.c
@@ -757,7 +757,7 @@ static const unsigned int rk3368_isp_clk_rate[] = {


 /* isp clock adjustment table (MHz) */
 static const unsigned int rk3399_isp_clk_rate[] = {
-     300, 400, 600
+     300, 400, 650
 };

 static struct isp_irqs_data rk1808_isp_irqs[] = {
```

Configurez la fréquence du ISP dans le pilote de puce de pont :

```text
#define RK628_CSI_PIXEL_RATE_HIGH 600000000
...


static int rk628_csi_set_fmt(struct v4l2_subdev *sd,
           struct v4l2_subdev_pad_config *cfg,
           struct v4l2_subdev_format *format)
{
...
      if ((mode->width == 3840) && (mode->height == 2160)) {
           v4l2_dbg(1, debug, sd,
                 "%s res wxh:%dx%d, link freq:%llu, pixrate:%u\n",
                 __func__, mode->width, mode->height,
                 link_freq_menu_items[1], RK628_CSI_PIXEL_RATE_HIGH);
           __v4l2_ctrl_s_ctrl(csi->link_freq, 1);
           __v4l2_ctrl_s_ctrl_int64(csi->pixel_rate,

                 RK628_CSI_PIXEL_RATE_HIGH);
      }
...
}
```

Le pilote ISP ajoute une marge de 25% à la fréquence configurée, ce qui permet de définir une valeur RK628_CSI_PIXEL_RATE_HIGH appropriée dans le pilote.

```text
drivers/media/platform/rockchip/isp1/dev.c


static int __isp_pipeline_s_isp_clk(struct rkisp1_pipeline *p)
{
...
      ctrl = v4l2_ctrl_find(sd->ctrl_handler, V4L2_CID_PIXEL_RATE);
      if (!ctrl) {
           v4l2_warn(sd, "No pixel rate control in subdev\n");
           return -EPIPE;
      }

      /* calculate data rate */
      data_rate = v4l2_ctrl_g_ctrl_int64(ctrl) *
              dev->isp_sdev.in_fmt.bus_width;
      data_rate >>= 3;

      do_div(data_rate, 1000 * 1000);

      /* increase 25% margin */
      data_rate += data_rate >> 2;
...
}
```

#### 3.4.2 Configuration du ISP pour utiliser la mémoire CMA {#342-configuring-isp-to-use-cma-memory}

Lorsque vous recevez des images HDMI IN sur certaines plateformes, la charge réelle du système peut causer une bande passante insuffisante, ce qui entraîne une chute des images ou une réception MIPI anormale. Un exemple de journal d'erreurs suit :

```text
[ 228.999567] rkisp1: MIPI mis error: 0x00800000
[ 228.999925] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 228.999976] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:

CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 229.000081] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:
CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 229.000187] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:
CIF_ISP_PIC_SIZE_ERROR (0x00000001)
[ 229.000294] rkisp1: CIF_ISP_PIC_SIZE_ERROR (0x00000001)rkisp1:
CIF_ISP_PIC_SIZE_ERROR (0x00000001)
```

Augmenter la fréquence de DDR dans ce cas. Si cela ne vous aide pas, réservez la mémoire CMA pour le FSI afin d'atténuer le problème :

Réserve 128 MB de mémoire CMA dans rockchip_defconfig:

```text
CONFIG_CMA=y
CONFIG_CMA_SIZE_MBYTES=128
```

Désactivez le ISP IOMMU dans DTS pour que le ISP utilise la mémoire CMA :

```text
&isp_mmu {
      status = "disabled";

};
```

### 3.5 Configuration EDID {#35-edid-configuration}

RK628D prend en charge l'EDID configurable. L'EDID dans le pilote source prend en charge les résolutions suivantes:

3840x2160P30, 1920x1080P60, 1920x1080P30, 1280x720P60, 720x576P50, 720x480P60.

Pour modifier les résolutions prises en charge, modifiez l'EDID directement dans le code du pilote :

```text
drivers/media/i2c/rk628_csi.c

static u8 edid_init_data[] = {

      0x00, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00,
      0x52, 0x62, 0x01, 0x88, 0x00, 0x88, 0x88, 0x88,
      0x1C, 0x15, 0x01, 0x03, 0x80, 0x00, 0x00, 0x78,
      0x0A, 0x0D, 0xC9, 0xA0, 0x57, 0x47, 0x98, 0x27,
      0x12, 0x48, 0x4C, 0x00, 0x00, 0x00, 0x01, 0x01,
      0x01, 0x01, 0x01, 0x01, 0x01, 0x01, 0x01, 0x01,
      0x01, 0x01, 0x01, 0x01, 0x01, 0x01, 0x02, 0x3A,
      0x80, 0x18, 0x71, 0x38, 0x2D, 0x40, 0x58, 0x2C,
      0x45, 0x00, 0xC4, 0x8E, 0x21, 0x00, 0x00, 0x1E,
      0x01, 0x1D, 0x00, 0x72, 0x51, 0xD0, 0x1E, 0x20,
      0x6E, 0x28, 0x55, 0x00, 0xC4, 0x8E, 0x21, 0x00,
      0x00, 0x1E, 0x00, 0x00, 0x00, 0xFC, 0x00, 0x54,
      0x37, 0x34, 0x39, 0x2D, 0x66, 0x48, 0x44, 0x37,

      0x32, 0x30, 0x0A, 0x20, 0x00, 0x00, 0x00, 0xFD,
      0x00, 0x14, 0x78, 0x01, 0xFF, 0x1D, 0x00, 0x0A,
      0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0x01, 0x7B,

      0x02, 0x03, 0x1A, 0x71, 0x47, 0x5F, 0x90, 0x22,
   0x04, 0x11, 0x02, 0x01, 0x23, 0x09, 0x07, 0x01,
...
```

## 4. Adapter le HDMI IN APK {#4-adapting-the-hdmi-in-apk}

### 4.1 Obtention et compilation de la source APK {#41-obtaining-and-compiling-the-apk-source}

La source de l'APK est fournie dans le répertoire du SDK :

```text
RKDocs/common/hdmi-in/apk/rkCamera2_based_on_CameraHal3_V1.3.tar.gz
```

Copiez et extrayez la source dans :

```text
packages/apps/
```

Pour RK3288, apportez des modifications semblables à celles qui sont indiquées dans le fichier dispositif/puce/rk3288/ pour inclure le rkCamera2 APK dans la construction:

```text
diff --git a/device.mk b/device.mk
index 6667b5c..96f08f1 100644
--- a/device.mk

+++ b/device.mk
@@ -17,7 +17,8 @@
 PRODUCT_PACKAGES += \
   memtrack.$(TARGET_BOARD_PLATFORM) \
   WallpaperPicker \
-  Launcher3
+  Launcher3 \
+  rkCamera2

 #$_rbox_$_modify_$_zhengyang: add displayd
 PRODUCT_PACKAGES += \
```

### 4.2 Adaptation de la source APK {#42-adapting-the-apk-source}

L'APK accède au nœud périphérique RK628D en utilisant ioctl pour obtenir l'état de connexion actuel et la résolution. Le noeud périphérique RK628D peut différer entre les pipelines isp1, isp2 et vicap. Mettez à jour la source APK pour la configuration réelle. Les exemples de commande-débogage expliquent comment identifier le nœud.

```text
rkCamera2/jni/native.cpp
```

![Exemple C++ ouvert — PDF chinois p. 25](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p25-1.webp)

Exemple C++ ouvert — PDF chinois p. 25

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
static void openDevice(JNIEnv *env, jobject thiz)
{
    (void)*env;
    (void)thiz;

    char video_name[64];
    memset(video_name, 0, sizeof(video_name));
    strcat(video_name, "/dev/v4l-subdev2");

    camFd = open(video_name, O_RDWR);
    if (camFd < 0) {
        LOGE("open %s failed,erro=%s",video_name,strerror(errno));
    } else {
        LOGD("open %s success,fd=%d",video_name,camFd);
    }
}
```

Le code permettant de récupérer l'état et la résolution actuels de la connexion est présenté ci-dessous :

![C++ requête signal/format — PDF chinois p. 25](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p25-2.webp)

C++ requête signal/format — PDF chinois p. 25

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
static void getDeviceFormat(int *format)
{
    struct v4l2_control control;
    memset(&control, 0, sizeof(struct v4l2_control));
    control.id = V4L2_CID_DV_RX_POWER_PRESENT;
    int err = ioctl(camFd, VIDIOC_G_CTRL, &control);
    if (err < 0) {
        LOGV("Set POWER_PRESENT failed ,%d(%s)", errno, strerror(errno));
    }

    unsigned int noSignalAndSync = 0;
    ioctl(camFd, VIDIOC_G_INPUT, &noSignalAndSync);
    LOGV("noSignalAndSync ? %s",noSignalAndSync?"YES":"NO");

    struct v4l2_dv_timings dv_timings;
    memset(&dv_timings, 0, sizeof(struct v4l2_dv_timings));
    err = ioctl(camFd, VIDIOC_SUBDEV_QUERY_DV_TIMINGS, &dv_timings);
    if (err < 0) {
        LOGV("Set VIDIOC_SUBDEV_QUERY_DV_TIMINGS failed ,%d(%s)", errno, strerror(errno));
    }

    format[0] = dv_timings.bt.width;
    format[1] = dv_timings.bt.height;
    format[2] = control.value && !noSignalAndSync;
}
```

Étant donné que l'APK accède à un nœud de périphérique, la source demande de vérifier si SELinux est désactivé, à l'aide de getenforce. La capture d'écran montre le passage en mode permissif. Il s'agit d'une procédure de débogage des sources et non d'une recommandation de désactiver la protection en production.

![Exemple de débogage de SELinux — PDF chinois p. 25](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p25-3.webp)

Exemple de débogage de SELinux — PDF chinois p. 25

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
rk3288:/ # getenforce
Enforcing
rk3288:/ # setenforce 0
rk3288:/ #
rk3288:/ # getenforce
Permissive
```

### 4.3 Préparation avant le débogage de l'APK {#43-preparation-before-apk-debugging}

D'abord le débogage complet du pilote, comme décrit dans la section de débogage du pilote. Vérifiez ensuite que le périphérique de la caméra est correctement enregistré avec CameraHal en utilisant la commande suivante. Si l'enregistrement est incorrect, inspectez camera3_profiles.xml comme décrit dans sa section de configuration.

![État du service de caméra — chinois PDF p. 26](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p26-1.webp)

État du service de caméra — chinois PDF p. 26

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
rk3288:/ #
rk3288:/ # dumpsys media.camera

== Service global info: ==

Number of camera devices: 1
Number of normal camera devices: 1
    Device 0 maps to "0"
Active Camera Clients:
[]
Allowed user IDs: 0

== Camera service events log (most recent at top): ==
  04-08 11:08:31 : USER_SWITCH previous allowed user IDs: <None>, current allowed user IDs: 0
  01-18 08:50:15 : ADD device 0, reason: (Device status changed from 0 to 1)
  01-18 08:50:15 : ADD device 0, reason: (Device added)
```

## 5. Débogueur {#5-driver-debugging}

Déboguer le pilote comme pour un capteur SoC. La source se réfère au document Redmine suivant pour plus d'informations:

https://redmine.rock-chips.com/documents/53

### 5.1 Obtention des outils de débogage {#51-obtaining-debugging-tools}

Les outils media-ctl et v412-ctl sont nécessaires. Le SDK décrit dans la source les copie automatiquement dans le firmware pendant la compilation; ils sont stockés sous:

```text
hardware/rockchip/camera/etc/tools/
```

Pour les anciennes versions du SDK, obtenez-les auprès de Redmine :

https://redmine.rock-chips.com/documents/104

Utilisez adb push pour copier media-ctl et v4l2-ctl dans /vendor/bin/ sur l'appareil.

### 5.2 Exemples de commandes de débogage {#52-debugging-command-examples}

L'exemple suivant utilise RK3288 + RK628D pour recevoir 1920x1080P. Ajustez les commandes pour correspondre à la configuration réelle.

Inspectez la topologie du pipeline :

Exécutez la commande pour inspecter la topologie du nœud multimédia. Selon la plateforme et le pipeline, le nœud peut être /dev/media0 ou /dev/media1.

```text
media-ctl -d /dev/media0 –p
```

L'extrait RK628D ci-dessous identifie son appareil comme /dev/v4l-subdev2 et la résolution HDMI IN détectée comme 1920x1080.

```text
...
- entity 8: m00_b_rk628-csi rk628-csi (1 pad, 1 link)
         type V4L2 subdev subtype Sensor

         device node name /dev/v4l-subdev2
      pad0: Source
           [fmt:UYVY2X8/1920x1080]
           -> "rockchip-mipi-dphy-rx":0 [ENABLED]
...
```

Configurez les liens de pipeline :

Après la réinitialisation et le démarrage, les liens sont activés par défaut. L'ouverture puis la sortie de HDMI IN APK les déconnectent. Reconnectez-vous uniquement lorsque [ENABLED] est absent de la sortie de topologie.

```text
media-ctl -d /dev/media0 -l \
'"m00_b_rk628-csi rk628-csi":0->"rockchip-mipi-dphy-rx":0 [1]'

media-ctl -d /dev/media0 -l \
'"rockchip-mipi-dphy-rx":1->"rkisp1-isp-subdev":0 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-input-params":0->"rkisp1-isp-subdev":1 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-isp-subdev":2->"rkisp1_mainpath":0 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-isp-subdev":2->"rkisp1_selfpath":0 [1]'
media-ctl -d /dev/media0 -l '"rkisp1-isp-subdev":3->"rkisp1-statistics":0 [1]'
```

Configurer la résolution :

```text
media-ctl -d /dev/media0 \
--set-v4l2 '"rkisp1-isp-subdev":0[fmt:UYVY2X8/1920x1080]'
media-ctl -d /dev/media0 \

--set-v4l2 '"rkisp1-isp-subdev":0[crop:(0,0)/1920x1080]'
media-ctl -d /dev/media0 \
--set-v4l2 '"rkisp1-isp-subdev":2[fmt:UYVY2X8/1920x1080]'
media-ctl -d /dev/media0 \
--set-v4l2 '"rkisp1-isp-subdev":2[crop:(0,0)/1920x1080]'
```

Acquérir le flux d'images :

Inspectez la configuration résultante :

```text
media-ctl -d /dev/media0 –p
```

Acquérir le flux d'images :

```text
v4l2-ctl --verbose -d /dev/video0 \
--set-fmt-video=width=1920,height=1080,pixelformat='NV12' \
--stream-mmap=4 \

--set-selection=target=crop,flags=0,top=0,left=0,width=1920,height=1080
```

Capturez un fichier image YUV ; utilisez adb pull pour le récupérer et inspectez-le avec un outil tel que 7yuv :

```text
v4l2-ctl --verbose -d /dev/video0 \
--set-fmt-video=width=1920,height=1080,pixelformat='NV12' \
--stream-mmap=4 --stream-skip=5 --stream-count=10 \

--stream-to=/data/rk628_1920x1080.yuv --stream-poll
```

Si la réception fonctionne normalement, la sortie indique le taux d'image. Exemple de journal :

```text
VIDIOC_QUERYCAP: ok
VIDIOC_G_FMT: ok
VIDIOC_S_FMT: ok

Format Video Capture Multiplanar:
      Width/Height : 1920/1080
      Pixel Format : 'NV12'
      Field        : None
      Number of planes : 1
      Flags        :
      Colorspace   : Default
      Transfer Function : Default
      YCbCr Encoding : Default
      Quantization : Full Range
      Plane 0      :
        Bytes per Line : 1920
        Size Image : 3110400

VIDIOC_G_SELECTION: ok
VIDIOC_S_SELECTION: ok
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
idx: 0 seq: 0 bytesused: 3110400 ts: 131.560377
idx: 1 seq: 1 bytesused: 3110400 ts: 131.577023 delta: 16.646 ms
idx: 2 seq: 2 bytesused: 3110400 ts: 131.593697 delta: 16.674 ms
idx: 3 seq: 3 bytesused: 3110400 ts: 131.610363 delta: 16.666 ms
idx: 0 seq: 4 bytesused: 3110400 ts: 131.627033 delta: 16.670 ms fps: 60.01
idx: 1 seq: 5 bytesused: 3110400 ts: 131.643721 delta: 16.688 ms fps: 59.99
idx: 2 seq: 6 bytesused: 3110400 ts: 131.660390 delta: 16.669 ms fps: 59.99
idx: 3 seq: 7 bytesused: 3110400 ts: 131.677058 delta: 16.668 ms fps: 59.99
```

## 6. Dépannage {#6-troubleshooting}

### 6.1 Activation de la journalisation {#61-enabling-logging}

Activer la connexion RK628D avec la commande suivante, puis obtenir le journal du noyau. La source épele la commande log demsg; vérifier dmesg sur le système cible.

```text
echo 1 > /sys/module/rk628_csi/parameters/debug
```

Pour capturer les journaux de la mise sous tension et du démarrage, la source recommande de modifier le code et de reconstruire et flasher les composants pertinents du noyau :

```text
diff --git a/drivers/media/i2c/rk628_csi.c b/drivers/media/i2c/rk628_csi.c
index c763a9558169..bd7f3effb45a 100644
--- a/drivers/media/i2c/rk628_csi.c

+++ b/drivers/media/i2c/rk628_csi.c
@@ -34,7 +34,7 @@
 #include <video/videomode.h>
 #include "rk628_csi.h"

-static int debug;
+static int debug = 1;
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

### 6.2 Lecture et écriture des registres {#62-reading-and-writing-registers}

Les nœuds de débogueurs-registres RK628 sont affichés ci-dessous. Dans cet exemple, RK628 est connecté à I2C1 à l'adresse 0x51.

```text
rk3288:/ # ls -l /d/regmap/
total 0
drwxr-xr-x 2 root root 0 1970-01-01 00:00 0-001b

drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-combrxphy
drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-combtxphy
drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-cru
drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-csi
drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-grf
drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-hdmirx
drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-key_map
drwxr-xr-x 2 root root 0 1970-01-01 00:00 1-0051-rk628-pinctrl
drwxr-xr-x 2 root root 0 1970-01-01 00:00 2-001a
drwxr-xr-x 2 root root 0 1970-01-01 00:00 ff890000.i2s

drwxr-xr-x 2 root root 0 1970-01-01 00:00 ff96c000.video-phy
```

Les nœuds d'enregistrement sont en lecture seule par défaut. Pour activer l'écriture de registre, la source donne la modification suivante:

```text
diff --git a/drivers/base/regmap/regmap-debugfs.c b/drivers/base/regmap/regmap-
debugfs.c
index 3f0a7e262d69..b819645edd84 100644

--- a/drivers/base/regmap/regmap-debugfs.c
+++ b/drivers/base/regmap/regmap-debugfs.c
@@ -259,7 +259,7 @@ static ssize_t regmap_map_read_file(struct file *file, char
__user *user_buf,
                         count, ppos);
 }

-#undef REGMAP_ALLOW_WRITE_DEBUGFS
+#define REGMAP_ALLOW_WRITE_DEBUGFS
 #ifdef REGMAP_ALLOW_WRITE_DEBUGFS
 /*
 * This can be dangerous especially when we have clients such as
```

Lire les registres :

```text
rk3288:/ # cat /d/regmap/1-0051-cru/registers
c0000: 00001063

c0004: 00001442
c0008: 00000000
c000c: 00000007
c0010: 00007f00
c0020: 00006010
c0024: 00000581
c0028: 00ef348b
c002c: 00000007
c0030: 00007f00
...
```

Écrivez un registre :

```text
rk3288:/ # echo 0x000 0xffffffff > /d/regmap/1-0051-grf/registers
```

### 6.3 Erreurs du périphérique MFD {#63-mfd-device-errors}

RK628D est un appareil MFD. Immédiatement après le démarrage, les dispositifs pour enfants tels que COMBRXPHY peuvent ne pas sonder avec -517 parce que le parent n'a pas fini de sonder. Ils sont à nouveau sondés, donc ces erreurs initiales sont inoffensives si la sonde différée réussit par la suite.

![Log de sonde MFD — chinois PDF p. 31](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p31-1.webp)

Log de sonde MFD — chinois PDF p. 31

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
0.950153] rk3x-i2c ff650000.i2c: Initialized RK3xxx I2C bus at e15c6000
0.951507] rk628 1-0051: GPIO lookup for consumer enable
0.951550] rk628 1-0051: using device tree for GPIO lookup
0.951677] rk628 1-0051: GPIO lookup for consumer reset
0.951696] rk628 1-0051: using device tree for GPIO lookup
0.998162] rk628-pinctrl rk628-pinctrl: bank->clk get error -517
0.998958] rk628-combrxphy rk628-combrxphy: failed to get pclk: -517
1.007020] rk628-hdmi rk628-hdmi: could not find pctldev for node /i2c@ff

1.008377] rk3x-i2c ff140000.i2c: Initialized RK3xxx I2C bus at e15c8000
1.009677] rk3x-i2c ff660000.i2c: Initialized RK3xxx I2C bus at e15ca000
1.010690] rk628-csi rk628-csi: could not find pctldev for node /i2c@ff14
```

### 6.4 Erreurs de détection Clk {#64-clk-det-errors}

Si COMBRXPHY ne détecte pas de signal, une détection incorrecte du plug-up HDMI ou du niveau actif HPD peut empêcher la source de sortir le HDMI normalement. Vérifiez plugin-det-gpios et hpd-output-inverted sous rk628_csi; le niveau HPD peut également être mesuré avec un multimètre.

Les erreurs déclenchent plusieurs tentatives, jusqu'à 2 tentatives. Si le fonctionnement redevient normal après une nouvelle tentative, la source considère le signal comme normal.

![Registre de ré-essai de détection d'horloge — PDF chinois p. 31](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p31-2.webp)

Registre de ré-essai de détection d'horloge — PDF chinois p. 31

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
0_b_rk628-csi rk628-csi: tx_5v_power_present hdp det gpio val:0x1!
628-combrxphy rk628-combrxphy: rk628_combrxphy_power_on
628-combrxphy rk628-combrxphy: clk det over cnt:10, reg_0x6654:0x501f000
628-combrxphy rk628-combrxphy: clock detected failed, cfg resistance manual!
628-combrxphy rk628-combrxphy: error,clock error!
hy phy-rk628-combrxphy.4: phy poweron failed --> -22
0_b_rk628-csi rk628-csi: hdmi rxphy power on failed
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:1
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:2
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:3
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:4
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:5
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:6
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:7
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:8
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:9
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:10
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:11
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:12
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:13
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:14
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup read wxh:0x0, total:0x0, SCDC_REGS1:0x0, cnt:15
0_b_rk628-csi rk628-csi: rk628_hdmirx_phy_setup hdmi rxphy lock failed, retry:0
628-combrxphy rk628-combrxphy: rk628_combrxphy_power_on
628-combrxphy rk628-combrxphy: clock detected!
```

### 6.5 Déterminer si HDMI RX fonctionne normalement {#65-determining-whether-hdmi-rx-works-normally}

Une fois COMBRXPHY verrouillé normalement, le contrôleur HDMI RX peut analyser les timings. Ces délais sont calculés, de sorte que de petits écarts, généralement d'une unité, peuvent survenir. Se référer aux documents standards du CEA pour les définitions détaillées des délais.

![Registre de chronologie HDMI normal — PDF chinois p. 31](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p31-3.webp)

Registre de chronologie HDMI normal — PDF chinois p. 31

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
m00_b_rk628-csi rk628-csi: cnt_num:1000, tmds_cnt:3000, hs_cnt:15, vs_cnt:3667, hofs:192
m00_b_rk628-csi rk628-csi: SCDC_REGS1:0xffff0f00, act:1920x1080, total:2200x1125, fps:60,
m00_b_rk628-csi rk628-csi: hfp:88, hs:45, hbp:147, vfp:4, vs:5, vbp:36, interlace:0
m00_b_rk628-csi rk628-csi: rk628-csi_s_dv_timings: 1920x1080p60.0 (2200x1125)
m00_b_rk628-csi rk628-csi: enable_stream: disable
```

### 6.6 Erreurs d'autorisation d'ouverture de sous-appareil {#66-open-subdevice-permission-errors}

![Registre des erreurs de permission de périphérique — PDF chinois p. 32](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p32-1.webp)

Registre des erreurs de permission de périphérique — PDF chinois p. 32

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
D JNI     : JNI CAMERA CALL init
I HdmiInput-native: JNI OnLoad
I HdmiInput-native: Apk Version: V1.2
E HdmiInput-native: openDevice(91): open /dev/v4l-subdev2 failed,erro=Permission denied
D RockchipCamera2: remove take pic button
D RockchipCamera2: recreatTextureview
D RockchipCamera2: textureView remove
D RockchipCamera2: onResume
```

Vérifiez si /dev/v4l-subdev* possède les 666 permissions spécifiées par la source. Interroger à partir du shell de l'appareil:

```text
rk3288:/ # cat /vendor/ueventd.rc | grep subdev
/dev/v4l-subdev*   0666 media   camera
```

Le SDK décrit dans la source inclut déjà ce commit. S'il est absent, utilisez le changement suivant dans device/rockchip/common/ comme référence. Les autorisations étendues sur les appareils nécessitent un examen de sécurité avant une utilisation en production.

![patch d'autorisation ueventd — PDF chinois p. 32](/docs/rockchip-hdmi-in-camerahal3/assets/cn-p32-2.webp)

patch d'autorisation ueventd — PDF chinois p. 32

Transcription du code de capture d'écran visible (la source est une capture d'écran partielle ; le contenu recadré n'est pas inventé) :

```text
wendingxian@ubuntu:~/rk3288_9.0_int/device/rockchip/common$ git show
commit 17112e1430b0f10a88b57c73ad19203e58f0eeff (HEAD -> mid_9.0, rk/rk/rk33/mid/9.0/develop)
Author: Dingxian Wen <shawn.wen@rock-chips.com>
Date:   Tue Apr 27 21:26:48 2021 +0800

    ueventd.rockchip.rc: modify the /dev/v4l-subdev* permission to 666

    Signed-off-by: Dingxian Wen <shawn.wen@rock-chips.com>
    Change-Id: Id4848209fd983f7e525761f19c7f0420b9fee747

diff --git a/ueventd.rockchip.rc b/ueventd.rockchip.rc
index 1914490b..52935d49 100755
--- a/ueventd.rockchip.rc
+++ b/ueventd.rockchip.rc
@@ -178,7 +178,7 @@
 /dev/ovr0                0664   system     system

 #for rk_isp1
-/dev/v4l-subdev*         0660   media      camera
+/dev/v4l-subdev*         0666   media      camera

 /dev/video0         0660   media      camera
 /dev/video1         0660   media      camera
```

{% endraw %}
