---
title: 'Guide complet du développeur Rockchip HDMI : DRM, PHY, HDCP, Android et dépannage'
description: 'Guide complet du développeur Rockchip HDMI : DRM, PHY, HDCP, Android et dépannage'
translation_key: 047-rockchip-hdmi
slug: 047-rockchip-hdmi
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
products: []
tags:
- HDMI
- Rockchip
- DRM
- HDCP
- RK3588
- RK3576
keywords: ArmSoM Rockchip HDMI DRM PHY HDCP Android RK3588 RK3576
excerpt: 'Guide complet du développeur Rockchip HDMI : DRM, PHY, HDCP, Android et dépannage'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide complet du développeur Rockchip HDMI : DRM, PHY, HDCP, Android et dépannage

Il s'agit d'une référence de plateforme Rockchip HDMI basée sur le chinois V1.2.0 PDF (50 pages); aucun original en anglais n'a été fourni. L'anglais et le russe sont des traductions complètes, et toutes les langues utilisent les chiffres en chinois PDF avec texte alt localisé. Le tableau source liste RK322X/RK3328/RK3368/RK3399/RK3288/RK3528/RK356X/RK3588 et Linux 6.1/5.10/4.19/4.4; le corps discute également de RK3576. Ce tableau groupé ne permet pas d'établir chaque combinaison SoC/kernel. Avant d'utiliser ArmSoM, vérifier l'acheminement et la disponibilité des connecteurs HDMI, SDK/BSP, pilote de noyau, PHY et Android/HWC. Aucune validation matérielle ArmSoM n'a été effectuée. La mesure de 50kHz I2C, les performances de l'interface utilisateur 4K, les journaux et les diagnostics de certification appartiennent à la source, et non aux tests ArmSoM.

[Notes éditoriales](/docs/rockchip-hdmi/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. HDMI sur les plateformes Rockchip {#1-hdmi-on-rockchip-platforms}

Les capacités HDMI sur les différentes plates-formes Rockchip sont répertoriées ci-dessous :

| Caractéristique | RK3288 | RK3368 | RK322X | RK3328 | RK3399 | RK3528 | RK356X | RK3588 | RK3576 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Résolution de sortie maximale | 3840x2160p60 | 4096x2160p60 | 4096x2160p60 | 4096x2160p60 | 4096x2160p60 | 4096x2160p60 | 4096x2160p60 | 7680x4320p60 | 4096x2160p120 |
| Mode entrelacé | N | N | Y | Y | Y | Y | Y | Y | Y |
| Formats couleur à 4K60/50Hz | RGB YCbCr444 YCbCr422 YCbCr420(RK3288W seulement) | YCbCr420 | YCbCr420 | YCbCr420 | RVB YCbCr444 YCbCr422 YCbCr420 | RVB YCbCr444 YCbCr422 YCbCr420 | RVB YCbCr444 YCbCr422 YCbCr420 | RVB YCbCr444 YCbCr420 | RVB YCbCr444 YCbCr422 YCbCr420 |
| Profondeur de 10 bits prise en charge | Y | N | Y | Y | Y | Y | Y | Y | Y |
| Version HDMI | HDMI 2.0 | HDMI 2.0 | HDMI 2.0 | HDMI 2.0 | HDMI 2.0 | HDMI 2.0 | HDMI 2.0 | HDMI 2.1 | HDMI 2.1 |

DRM :

Le DRM (gestionnaire des soumissions directes) est une composante de l'IDR (infrastructure des soumissions directes). Les noyaux Linux 4.4 et plus tard utilisent DRM. Les chemins de pilotes HDMI sont:

```text
kernel/drivers/gpu/drm/rockchip/dw_hdmi-Rockchip.c
kernel/drivers/gpu/drm/rockchip/inno_hdmi.c

kernel/drivers/gpu/drm/bridge/synopsys/
```

## 2. HDMI dans le cadre de la gestion des risques {#2-hdmi-in-the-drm-framework}

### 2.1 Configuration du logiciel HDMI {#21-hdmi-software-configuration}

#### 2.1.1 Activation du HDMI {#211-enabling-hdmi}

Pour activer HDMI, ajoutez :

```text
&hdmi {
   status = "okay";

};
```

#### 2.1.2 Lier un VOP {#212-binding-a-vop}

Sur les plateformes Rockchip, les données d'image pour les interfaces d'affichage telles que HDMI, DP et CVBS proviennent du VOP :

![Chiffre technique de la source chinoise, p. 5](/docs/rockchip-hdmi/assets/cn-p5-1.webp)

Les plateformes avec deux VOP, comme RK3288 et RK3399, fournissent VOPB (4K) et VOPL (2K seulement). Ils peuvent être liés à deux interfaces d'affichage et leurs attributions peuvent être échangées. Chaque interface d'affichage peut se lier à un seul VOP :

![Chiffre technique de la source chinoise, p. 6](/docs/rockchip-hdmi/assets/cn-p6-1.webp)

Activer le nœud d'affichage dans DTS permet à la fois les ports VOPB et VOPL pour cette interface. Désactivez le port VOP inutilisé. Par exemple, lorsque vous liez le HDMI au VOPB, ajoutez :

```text
&hdmi_in_vopl {
   status = "disabled";
};
```

À l'inverse, lors de la liaison HDMI à VOPL, ajoutez :

```text
&hdmi_in_vopb {
   status = "disabled";
};
```

Cette étape est inutile sur les plateformes ne disposant que d’un seul VOP.

Depuis VOP2 vers l'avant, une plate-forme possède un VOP contenant plusieurs sorties VP (Video Port) plutôt que plusieurs VOP.

Les chemins RK356X VOP-to-HDMI sont indiqués ci-dessous:

![Chiffre technique de la source chinoise, p. 6](/docs/rockchip-hdmi/assets/cn-p6-2.webp)

HDMI peut se lier à VP0 ou VP1. VP0 est recommandé pour une sortie 4K :

```text
&hdmi_in_vp0 {
   status = "okay";
};


&hdmi_in_vp1 {
   status = "disabled";
};
```

Les chemins RK3588 VOP-to-HDMI sont indiqués ci-dessous:

![Chiffre technique de la source chinoise, p. 7](/docs/rockchip-hdmi/assets/cn-p7-1.webp)

RK3588 a deux instances HDMITX avec des performances identiques. Chacun peut se lier à VP0, VP1 ou VP2.

Si la sortie jusqu'à 4K est suffisante, lier respectivement HDMI0 et HDMI1 à VP0 et VP1:

```text
&hdmi0_in_vp0 {
   status = "okay";
};


&hdmi0_in_vp1 {
   status = "disabled";
};

&hdmi0_in_vp2 {
   status = "disabled";
};

&hdmi1_in_vp1 {
   status = "okay";
};
&hdmi1_in_vp0 {
   status = "disabled";
};


&hdmi1_in_vp2 {
   status = "disabled";
};
```

La sortie 8K sur RK3588 nécessite de combiner VP0 et VP1. Dans DTS, lier l'interface HDMI produisant 8K à VP0. Exemple HDMI0:

```text
&hdmi0_in_vp0 {
   status = "okay";
};


&hdmi0_in_vp1 {
   status = "disabled";
};

&hdmi0_in_vp2 {
   status = "disabled";
};
```

Réglez également VOP ACLK sur 800M. La source fait référence au §3.1.4 (une référence croisée obsolète ; la configuration de l'horloge est au §2.1.4).

RK3588 HDMI et eDP partagent un COMBPHY. Pour HDMI0 et eDP0, hdptxphy_hdmi0 est le nœud HDMI PHY et hdptxphy0 est le noeud eDP PHY dans DTS:

```text
hdptxphy0: phy@fed60000 {
   compatible = "rockchip,rk3588-hdptx-phy";

   reg = <0x0 0xfed60000 0x0 0x2000>;
   clocks = <&cru CLK_USB2PHY_HDPTXRXPHY_REF>, <&cru PCLK_HDPTX0>;
   clock-names = "ref", "apb";
   resets = <&cru SRST_P_HDPTX0>, <&cru SRST_HDPTX0_INIT>,
      <&cru SRST_HDPTX0_CMN>, <&cru SRST_HDPTX0_LANE>;
   reset-names = "apb", "init", "cmn", "lane";
   rockchip,grf = <&hdptxphy0_grf>;
   #phy-cells = <0>;
   status = "disabled";
};

hdptxphy_hdmi0: hdmiphy@fed60000 {
   compatible = "rockchip,rk3588-hdptx-phy-hdmi";

   reg = <0x0 0xfed60000 0x0 0x2000>;
   clocks = <&cru CLK_USB2PHY_HDPTXRXPHY_REF>, <&cru PCLK_HDPTX0>;
   clock-names = "ref", "apb";
   clock-output-names = "clk_hdmiphy_pixel0";
   #clock-cells = <0>;
   resets = <&cru SRST_HDPTX0>, <&cru SRST_P_HDPTX0>,
      <&cru SRST_HDPTX0_INIT>, <&cru SRST_HDPTX0_CMN>,
      <&cru SRST_HDPTX0_LANE>, <&cru SRST_HDPTX0_ROPLL>,
      <&cru SRST_HDPTX0_LCPLL>;
   reset-names = "phy", "apb", "init", "cmn", "lane", "ropll",
          "lcpll";
   rockchip,grf = <&hdptxphy0_grf>;
   #phy-cells = <0>;
   status = "disabled";
};
```

Par conséquent, lorsque vous utilisez HDMI, désactivez les eDP et eDP PHY correspondants. Exemple HDMI0 :

```text
&hdmi0 {
   status = "okay";
};


&hdptxphy_hdmi0 {
   status = "okay";
};

&edp0 {
   status = "disabled";
};

&hdptxphy0 {
   status = "disabled";
};
```

#### 2.1.3 Activation du logo de démarrage {#213-enabling-the-boot-logo}

Si le logo U-Boot est désactivé, le noyau ne peut pas afficher le logo de démarrage non plus; une image n'apparaît qu'après que les boots et applications du système commencent à s'afficher. Activer route_hdmi dans DTS pour activer le logo U-Boot :

```text
&route_hdmi {
   status = "okay";

};
```

Sur les plates-formes double VOP, le VOP spécifié par connect ci-dessous doit correspondre au VOP lié à HDMI, sinon une corruption de l'image peut se produire. La source fait référence au §3.1.2 ; la section contraignante correspondante ici est le §2.1.2.

```text
route_hdmi: route-hdmi {
   status = "disabled";
   logo,uboot = "logo.bmp";

   logo,kernel = "logo_kernel.bmp";
   logo,mode = "center";
   charge_logo,mode = "center";
   connect = <&vopb_out_hdmi>;
};
```

#### 2.1.4 Liaison de VOP dclk à une PLL {#214-binding-vop-dclk-to-a-pll}

Spécifiez une source d'horloge PLL pour la dclk de la VOP/VP liée à HDMI. RK322X, RK3328 et RK3528 HDMI sont liés à des instances VOP/VP fixes et utilisent toujours la HDMI PHY PLL comme source dclk, donc aucune configuration n'est nécessaire.

##### 2.1.4.1 Raccordement PLL sur RK3288 {#2141-pll-binding-on-rk3288}

RK3288 VOPB/VOPL dclk peut utiliser GPLL ou CPLL. Ni PLL ne supporte la division fractionnelle, de sorte que RK3288 HDMI ne peut produire que des résolutions standard dérivées par division entière de 594M, telles que 4K60, 1080P60 et 720P60. Exemple : VOPB dclk sur GPLL et VOPL dclk sur CPLL :

```text
&vopb {
      assigned-clocks = <&cru DCLK_VOP0>;
      assigned-clock-parents = <&cru PLL_GPLL>;

};

&vopl {
      assigned-clocks = <&cru DCLK_VOP1>;
      assigned-clock-parents = <&cru PLL_CPLL>;
};
```

##### 2.1.4.2 Raccordement PLL sur RK3399 {#2142-pll-binding-on-rk3399}

Sur RK3399, lier la crasse du VOP HDMI à VPLL. Pour les affichages doubles, lier l'autre VOP dclk à la CPLL. Cela permet des fréquences dclk arbitraires et des résolutions indépendantes. Configuration lorsque HDMI est lié à VOPB:

```text
&vopb {
   assigned-clocks = <&cru DCLK_VOP0_DIV>;
   assigned-clock-parents = <&cru PLL_VPLL>;

};
&vopl {
   assigned-clocks = <&cru DCLK_VOP1_DIV>;
   assigned-clock-parents = <&cru PLL_CPLL>;
}；
```

Lorsque HDMI est lié à VOPL :

```text
&vopb {
   assigned-clocks = <&cru DCLK_VOP0_DIV>;

   assigned-clock-parents = <&cru PLL_CPLL>;
};
&vopl {
   assigned-clocks = <&cru DCLK_VOP1_DIV>;
   assigned-clock-parents = <&cru PLL_VPLL>;
};
```

##### 2.1.4.3 Raccordement PLL sur RK356X {#2143-pll-binding-on-rk356x}

Sur RK356X, la crasse du VP liée à HDMI doit utiliser HPLL. Exemple VP0 :

```text
&vop {
      status = "okay";
      assigned-clocks = <&cru DCLK_VOP0>;

      assigned-clock-parents = <&pmucru PLL_HPLL>;
};
```

##### 2.1.4.4 Raccordement PLL sur RK3588/RK3576 {#2144-pll-binding-on-rk3588rk3576}

Pour la sortie RK3588 au-dessus de 4K60, définissez VOP ACLK à 800MHz:

```text
&vop {
      assigned-clocks = <&cru ACLK_VOP>;
      assigned-clock-rates = <800000000>;

      status = "okay";
};
```

RK3576 VOP ACLK n'a pas besoin de configuration dédiée.

RK3588 HDMI0/1 peut se lier à VP0/1/2, comme décrit au paragraphe 2.1.2. Leurs sources de dclk peuvent être GPLL, HDMI0 PHY PLL, HDMI1 PHY PLL ou V0PLL.

Pour les politiques et restrictions d'allocation, voir §10.11 de Rockchip_Developer_Guide_DRM_Display_Driver_CN.pdf.

Pour prendre en charge les résolutions non standard sur RK3588/RK3576, utilisez la PHY PLL comme source de dclk VOP.

Configuration de DTS RK3588 :

```text
&display_subsystem {
   clocks = <&hdptxphy_hdmi_clk0>, <&hdptxphy_hdmi_clk1>;

   clock-names = "hdmi0_phy_pll", "hdmi1_phy_pll";
};

&hdptxphy_hdmi_clk0 {
   status = "okay";
};

&hdptxphy_hdmi_clk1 {
   status = "okay";
};
```

Configuration de DTS RK3576 :

```text
&display_subsystem {
   clocks = <&hdptxphy_hdmi>;
   clock-names = "hdmi0_phy_pll";

};
```

Lancer le chat /sys/kernel/debug/clk/clk_summary pour vérifier que les attributions d'horloge DTS sont entrées en vigueur.

Par exemple, lorsque VP0 dclk est lié à HDMI0 PHY PLL, dclk_vop0 apparaît sous clk_hdmiphy_pixel0 dans l'arborescence des horloges :

```text
xin24m                    26    28     0   24000000     0
  0 50000
  clk_usbdpphy_mipidcpphy_ref 2  2     0   24000000     0

  0 50000
  clk_usb2phy_hdptxrxphy_ref 11 11     0   24000000     0
  0 50000
    clk_hdmiphy_pixel0    2      3     0  594000000     0
  0 50000
      dclk_vop0           2      4     0  594000000     0
  0 50000
```

#### 2.1.5 Activer le HDCP sur RK3288/RK3399/RK3528/RK356X {#215-enabling-hdcp-on-rk3288rk3399rk3528rk356x}

##### 2.1.5.1 Activation de HDCP 1.4 {#2151-enabling-hdcp-14}

```text
&hdmi {
   hdcp1x-enable = <1>;

}
```

Après avoir activé HDCP 1.4, provisionnez la clé correspondante avec l'outil dans le répertoire SDK RKTools. L'outil peut varier selon les versions d'Android ; consulter le FAE et l'outil README. Les clients doivent obtenir eux-mêmes la clé auprès de Digital Content Protection LLC.

Le nœud suivant active ou désactive HDCP :

```text
echo 1 > /sys/class/misc/hdmi_hdcp1x/enable
```

1 active HDCP ; 0 le désactive.

Après avoir activé HDCP, vérifiez le fonctionnement à l'aide des méthodes suivantes :

Lisez l'état HDCP à partir du nœud suivant :

```text
cat /sys/class/misc/hdmi_hdcp1x/status
```

Les valeurs d'état signifient :

| valeur du nœud d'état | Descriptif |
| --- | --- |
| hdcp désactiver | HDCP désactivé. |
| hdcp_auth_start | L'authentification HDCP a démarré. |
| hdcp_auth_success | L'authentification a réussi ; la transmission vidéo cryptée démarre. |
| hdcp_auth_fail | L'authentification HDCP a échoué |

Testez un téléviseur sans prise en charge HDCP 1.4 et un autre avec prise en charge. La source considère que HDCP est opérationnel si son activation produit un écran rose sur le téléviseur non pris en charge alors que le téléviseur pris en charge s'affiche normalement.

##### 2.1.5.2 Activation de HDCP 2.2 {#2152-enabling-hdcp-22}

RK3288/RK3399/RK3528/RK356X prend en charge le HDCP 2.2 sous DRM. HDCP 1.4 doit d'abord fonctionner correctement. Activer le HDCP 2.2 comme suit:

Obtenez l'outil d'empaquetage de clés HDCP 2.2 et le package de correctifs auprès du FAE. Emballez la clé et appliquez les correctifs en suivant le fichier README.

Reconstruisez et flashez l'image, puis activez ou désactivez HDCP 2.2 via :

```text
echo 1 > /sys/class/misc/hdcp2_node/enable
```

Après l'avoir activé, vérifiez HDCP 2.2 en utilisant les méthodes suivantes :

Testez un téléviseur sans prise en charge HDCP 2.2 et un autre avec prise en charge. La source considère HDCP opérationnel si son activation produit un écran blanc sur le téléviseur non pris en charge et une sortie normale sur le téléviseur pris en charge.

Lisez l'état HDCP 2.2 à partir de :

```text
cat /sys/class/misc/hdcp2_node/status
```

| valeur d'état | Descriptif |
| --- | --- |
| réussite de l'authentification hdcp2 | L'authentification a réussi. |
| pas d'activation hdcp2 | HDCP 2.2 désactivé. |
| hdcp2 pas d'authentification | HDMI déconnecté ou l'appareil ne prend pas en charge HDCP 2.2. |
| pas déjà réussi l'authentification | L'authentification a échoué. |

Si l'authentification échoue, téléchargez le fichier journal suivant dans le système de suivi des problèmes Redmine décrit par la source :

```text
/cache/hdcp_tx0.log
```

Vous pouvez également capturer les journaux avec :

```text
logcat -s HDMI_HDCP2
dmesg | grep hdcp
```

#### 2.1.6 Activer le HDCP sur RK3588/RK3576 {#216-enabling-hdcp-on-rk3588rk3576}

RK3588/RK3576 prend en charge le HDCP 1.4/2.3. Activer soit via l'interface DRM HDCP ; l'activation de la commande des propriétés DRM et l'état de rapport. Obtenir la démo hdcptest.c par le contact commercial du fournisseur. modetest peut être utilisé lors du débogage.

Chemin d'accès source le plus modeste pour Android :

```text
external/libdrm/tests/modetest/
```

Sur Linux, utilisez le modetest construit par Buildroot. Après la construction de roofs, son chemin source est:

```text
buildroot/output/rockchip_rk3588/build/libdrm-2.4.115/testst/modetest/
```

Les tests HDCP avec modetest utilisent ces propriétés :

```text
Content Protection:
           flags: enum
           enums: Undesired=0 Desired=1 Enabled=2

           value: 2

Undesired：关闭hdcp
Desired：开启hdcp
Enabled：hdcp已经开启并认证成功

hdcp_encrypted:
           flags: range
           values: 0 2
           value: 2

hdcp认证等级：
   0：hdcp未认证。

   1：hdcp1.4。
   2：hdcp2.3。
```

Utilisez modetest -w pour activer ou désactiver le HDCP. Exemple :

```text
modetest -w 423:"Content Protection":1
------->开启hdcp，优先2.3，若电视不⽀持2.3或2.3认证失败，⾃动切换到1.4。


modetest -w 423:"Content Protection":0
------->关闭hdcp。
```

423 est l'identifiant du connecteur HDMI. Interroger avec modetest -c:

```text
rk3588_s:/ # modetest -c
trying to open device 'i915'...failed
trying to open device 'amdgpu'...failed

trying to open device 'radeon'...failed
trying to open device 'nouveau'...failed
trying to open device 'vmwgfx'...failed
trying to open device 'omapdrm'...failed
trying to open device 'exynos'...failed
trying to open device 'tilcdc'...failed
trying to open device 'msm'...failed
trying to open device 'sti'...failed
trying to open device 'tegra'...failed
trying to open device 'imx-drm'...failed
trying to open device 'rockchip'...done
Connectors:
id    encoder status   name        size (mm)  modes encoders

423   422  connected   HDMI-A-1    0x0        6     422
 modes:
      name refresh (Hz) hdisp hss hse htot vdisp vss vse vtot)
 1920x1080 60 1920 2008 2052 2200 1080 1084 1089 1125 148500 flags: phsync,
pvsync; type: preferred
 1920x1080 50 1920 2448 2492 2640 1080 1084 1089 1125 148500 flags: phsync,

pvsync; type: driver
 1280x720 60 1280 1390 1430 1650 720 725 730 750 74250 flags: phsync, pvsync;
type: driver
 1280x720 50 1280 1720 1760 1980 720 725 730 750 74250 flags: phsync, pvsync;
type: driver
 720x576 50 720 732 796 864 576 581 586 625 27000 flags: nhsync, nvsync; type:
driver
 720x480 60 720 736 798 858 480 489 495 525 27000 flags: nhsync, nvsync; type:
driver
```

Pour des instructions détaillées, voir Rockchip_RK3588_Developer_Guide_HDCP_CN.pdf.

#### 2.1.7 Configuration de la vitesse du DDC I2C {#217-configuring-ddc-i2c-speed}

Si les lectures EDID échouent lors du branchement/débranchement HDMI, essayez de réduire la vitesse du DDC I2C.

```text
[ 163.026743] dwhdmi-rockchip fdea0000.hdmi: i2c read time out!
[ 163.130075] dwhdmi-rockchip fdea0000.hdmi: i2c read time out!
[ 163.233407] dwhdmi-rockchip fdea0000.hdmi: i2c read time out!

[ 163.336741] dwhdmi-rockchip fdea0000.hdmi: i2c read time out!
[ 163.440074] dwhdmi-rockchip fdea0000.hdmi: i2c read time out!
[ 163.440110] dwhdmi-rockchip fdea0000.hdmi: failed to get edid
```

La vitesse I2C est ajustée selon les durées haute et basse de l'horloge. La configuration suivante correspond à 50kHz mesuré dans l'environnement source, pas sur le matériel ArmSoM.

```text
&hdmi {
   ddc-i2c-scl-high-time-ns = <9625>;

   ddc-i2c-scl-low-time-ns = <10000>;
}
```

Échellez les deux valeurs proportionnellement pour changer la vitesse. Par exemple, pour 100kHz:

```text
&hdmi {
   ddc-i2c-scl-high-time-ns = <4812>;
   ddc-i2c-scl-low-time-ns = <5000>;

}
```

#### 2.1.8 Configuration de la force du signal HDMI {#218-configuring-hdmi-signal-strength}

Différents routages de PCB peuvent nécessiter différentes puissances de disque. Un ajustement peut être utile lors de l'enquête sur des problèmes de compatibilité du téléviseur.

##### 2.1.8.1 Configuration du signal sur RK322X/RK3328/RK3528/RK356X {#2181-signal-configuration-on-rk322xrk3328rk3528rk356x}

###### 2.1.8.1.1 Configuration du signal RK322X {#21811-rk322x-signal-configuration}

Configurez la force du signal HDMI RK322X en utilisant la propriété DTS rockchip,phy-table. Format:

```text
rockchip,phy-table =
     <165000000 0xaa 0x00 0x44 0x44 0x00 0x00 0x00

             0x00 0x00 0x00 0x00 0x00 0x00 0x00>,
     <340000000 0xaa 0x15 0x6a 0xaa 0x00 0x00 0x00
             0x00 0x00 0x00 0x00 0x00 0x00 0x00>,
     <594000000 0xaa 0x15 0x7a 0xaa 0x00 0x00 0x00
             0x00 0x00 0x00 0x00 0x00 0x00 0x00>;
```

En utilisant la ligne 340000000 ci-dessus comme exemple :

| Paramètre | Descriptif |
| --- | --- |
| 340000000 | Horloge TMDS maximale pour cette ligne. La source indique également que cela s'applique en dessous de 165MHz, contredisant la valeur de 34 000 000 ; les deux sont conservés en attendant leur vérification. |
| 0xaa | vitesse de montée de la voie de données 0 : bit[1:0] vitesse de montée de la voie de données 1 : bit[3:2] vitesse de montée de la voie de données 2 : bit[5:4] vitesse de montée de la voie d'horloge : bit[7:6] vitesse de montée : ajuste le temps de montée/descente ; des valeurs plus élevées le raccourcissent. |
| 0x15 | préaccentuation de la voie de données0 : bit[1:0] préaccentuation de la voie de données1 : bit[3:2] préaccentuation de la voie de données2 : bit[5:4] préaccentuation : des valeurs plus élevées augmentent la préaccentuation. |
| 0x6a | swing de la voie de données2 : bit[3:0] swing de la voie d'horloge : bit[7:4] swing : des valeurs plus grandes augmentent l'amplitude. |
| 0xaa | swing de la voie de données0 : bit[3:0] swing de la voie de données1 : bit[7:4] swing : des valeurs plus grandes augmentent l'amplitude. |
| Toutes les valeurs zéro suivantes | Inutilisé |

###### 2.1.8.1.2 Configuration du signal RK3328 {#21812-rk3328-signal-configuration}

Configurez la force du signal HDMI RK3328 en utilisant la propriété DTS rockchip,phy-table. Format:

```text
rockchip,phy-table =
     <165000000 0x07 0x0a 0x0a 0x0a 0x00 0x00 0x08
             0x08 0x08 0x00 0xac 0xcc 0xcc 0xcc>,

     <340000000 0x0b 0x0d 0x0d 0x0d 0x07 0x15 0x08
             0x08 0x08 0x3f 0xac 0xcc 0xcd 0xdd>,
     <594000000 0x10 0x1a 0x1a 0x1a 0x07 0x15 0x08
             0x08 0x08 0x00 0xac 0xcc 0xcc 0xcc>;
```

En utilisant la ligne 340000000 ci-dessus comme exemple :

| Paramètre | Descriptif |
| --- | --- |
| 340000000 | Horloge TMDS maximale pour cette ligne. La source indique également que cela s'applique en dessous de 165MHz, contredisant la valeur de 34 000 000 ; les deux sont conservés en attendant leur vérification. |
| 0x0b | oscillation de la voie d'horloge : des valeurs plus élevées augmentent l'amplitude. |
| 0x0d | data lane2 swing swing : des valeurs plus élevées augmentent l'amplitude. |
| 0x0d | data lane1 swing swing : des valeurs plus élevées augmentent l'amplitude. |
| 0x0d | data lane0 swing swing : des valeurs plus élevées augmentent l'amplitude. |
| 0x07 | mode de préaccentuation de la voie de données 0 : bit[0] mode de préaccentuation de la voie de données 1 : bit[1] mode de préaccentuation de la voie de données 2 : bit[2] mode de préaccentuation : 0 - mode complet 1 - mode demi |
| 0x15 | niveau de préaccentuation de la voie de données 0 : bit[1:0] niveau de préaccentuation de la voie de données 1 : bit[3:2] niveau de préaccentuation de la voie de données 2 : bit[5:4] niveau de préaccentuation : des valeurs plus élevées augmentent la force ; zéro le désactive. |
| 0x08 | swing de préaccentuation de la voie de données 2 : swing de préaccentuation bit[4:0] : des valeurs plus grandes augmentent l'amplitude. |
| 0x08 | swing de préaccentuation de la voie de données 1 : swing de préaccentuation bit[4:0] : des valeurs plus élevées augmentent l'amplitude. |
| 0x08 | swing de préaccentuation de la voie de données0 : swing de préaccentuation bit[4:0] : des valeurs plus grandes augmentent l'amplitude. |
| 0x3f | Porte de chemin de pilote de préaccentuation de la voie de données 0 : bit [0], porte de chemin de pilote de préaccentuation principale : bit [1] Porte de chemin de pilote de préaccentuation de la voie de données 1 : bit [2], porte de chemin de pilote de préaccentuation de la voie de données : bit [3] Porte de chemin de pilote de préaccentuation de la voie de données 2 : bit [4], porte de chemin de pilote principal : bit [5] Porte de chemin de pilote de préaccentuation de voie d'horloge : bit [6], porte de chemin de pilote principal : bit [7] Écrivez 1 pour activer le chemin. |
| 0xac | deuxième porte de retard de préaccentuation de la voie de données 2 : bit [0], première porte de retard de préaccentuation : bit [1] deuxième porte de retard du pilote principal de la voie de données 2 : bit [2], première porte de retard du pilote principal : bit [3] deuxième porte de retard de préaccentuation de la voie d'horloge : bit [4], première porte de retard de préaccentuation : bit [5] deuxième porte de retard du pilote principal de la voie d'horloge : bit [6], première porte de retard du pilote principal : bit [7] Écrivez 1 pour activer le retard. |

| Paramètre | Descriptif |
| --- | --- |
| 0xcc | voie de données 0 deuxième porte de retard de préaccentuation : bit [0], première porte de retard de préaccentuation : bit [1] voie de données 0 deuxième porte de retard du pilote principal : bit [2], première porte de retard du pilote principal : bit [3] voie de données 1 deuxième porte de retard de préaccentuation : bit [4], première porte de retard de préaccentuation : bit [5] voie de données 1 deuxième porte de retard du pilote principal : bit [6], première porte de retard du pilote principal : bit [7] Écrivez 1 pour activer retard. |
| 0xcd | temps de retard de la voie de données 2 : bit[3:0] temps de retard de la voie d'horloge : bit[7:4] temps de retard : des valeurs plus élevées augmentent le délai. |
| 0xjd | Temps de retard de la voie de données0 : bit[3:0] Temps de retard de la voie de données1 : bit[7:4] Temps de retard : des valeurs plus élevées augmentent le délai. |

###### 2.1.8.1.3 Configuration du signal RK3528 {#21813-rk3528-signal-configuration}

Configurez la force du signal HDMI RK3528 en utilisant la propriété DTS rockchip,phy-table. Format:

```text
rockchip,phy-table =
     <165000000 0x03 0x04 0x0c 0x12 0x00 0x00 0x00

             0x00 0x00 0x00 0x00 0x00 0x00 0x00>,
     <340000000 0x03 0x04 0x0c 0x12 0x00 0x00 0x00
             0x00 0x00 0x00 0x00 0x00 0x00 0x00>,
     <594000000 0x02 0x08 0x0d 0x18 0x00 0x00 0x00
             0x00 0x00 0x00 0x00 0x00 0x00 0x00>;
```

En utilisant la ligne 340000000 ci-dessus comme exemple :

| Paramètre | Descriptif |
| --- | --- |
| 340000000 | Horloge TMDS maximale pour cette ligne. La source indique également que cela s'applique en dessous de 165MHz, contredisant la valeur de 34 000 000 ; les deux sont conservés en attendant leur vérification. |
| 0x03 | Contrôle de polarisation de courant de voie d'horloge : 0x00:320uA 0x0f:920uA étapes de 40uA |
| 0x04 | Contrôle de polarisation du courant de la voie de données : 0x00:320uA 0x0f:920uA, pas de 40uA |
| 0x0c | swing de voie d'horloge : swing bit[4:0] : des valeurs plus grandes augmentent l'amplitude. |
| 0x12 | oscillation de la voie de données : bit[4:0] Seuil de détection d'événement ESD : bit[7:5] oscillation : des valeurs plus élevées augmentent l'amplitude. Seuil de détection des événements ESD : des valeurs plus élevées augmentent le seuil. |
| 0x00 | Préaccentuation du pré-curseur : bit[2:0] Préaccentuation du post-curseur : bit[7:4] préaccentuation : des valeurs plus élevées augmentent la force ; zéro le désactive. |
| Toutes les valeurs zéro suivantes | Inutilisé |

##### 2.1.8.2 Configuration du signal sur RK3288/RK3368/RK3399/RK356X {#2182-signal-configuration-on-rk3288rk3368rk3399rk356x}

Configurez la résistance du signal HDMI sur RK3288/RK3368/RK3399/RK356X par le puce de roche DTS, tableau physique. Format:

`<PIXELCLOCK PHY_CKSYMTXCTRL PHY_TXTERM PHY_VLEVCTRL>`.

PIXELCLOCK est la fréquence d'horloge de pixel maximale couverte par cette ligne.

PHY_CKSYMTXCTRL (registre 0x09) ajuste la pré-accentuation HDMI et la pente de bord. L'augmentation de la pré-accentuation ou du boostage des sloops augmente la pente de montée/de chute des données et réduit le temps de transition:

Bit[0] : activation de l'HORLOGE. Bit[3:1] : préaccentuation des DONNÉES. Bit[4:5] : boost de boucle de données (notation de plage de bits source conservée).

PHY_TXTERM (registre 0x19) ajuste la résistance de terminaison.

Bit[0:2] : une valeur plus grande donne une plus grande résistance de terminaison.

PHY_VLEVCTRL (registre 0x0e) ajuste l'amplitude du signal HDMI. Bit[0:4] contrôle l'amplitude tmds_clk +/-; une valeur inférieure donne une amplitude plus grande. Bit[5:9] contrôle l'amplitude tmds_data +/- avec la même relation inverse.

Exemple :

```text
&hdmi {
rockchip,phy-table =
   <74250000 0x8009 0x0004 0x0272>,

   <165000000 0x802b 0x0004 0x0209>,
   <297000000 0x8039 0x0005 0x028d>,
   <594000000 0x8039 0x0000 0x019d>,
   <000000000 0x0000 0x0000 0x0000>;
};
```

La ligne <74250000 0x8009 0x0004 0x0272> s'applique aux horloges pixel jusqu'à 74.25MHz (720p): PHY_CKSYMTXCTRL=0x8009, PHY_TXTERM=0x0004 et PHY_VLEVCTRL=0x0272. Après l'avoir modifiée, inspecter les valeurs de registre avec le chat /sys/kernel/debug/dw-hdmi/phy pour confirmer le changement.

#### 2.1.9 Ajout de résolutions spéciales {#219-adding-special-resolutions}

##### 2.1.9.1 Ajout de définitions de synchronisation {#2191-adding-timing-definitions}

DRM prend déjà en charge la plupart des chronométrages, mais certaines résolutions spéciales, par exemple les écrans HDMI tournants, peuvent manquer. Ajouter les entrées à drm_dmt_modes dans kernel/drivers/gpu/drm/drm_edid.c:

```text
/* 0x58 - 4096x2160@59.94Hz RB */
{ DRM_MODE("4096x2160", DRM_MODE_TYPE_DRIVER, 556188, 4096, 4104,

     4136, 4176, 0, 2160, 2208, 2216, 2222, 0,
     DRM_MODE_FLAG_PHSYNC | DRM_MODE_FLAG_NVSYNC) },
```

| Paramètre | Descriptif |
| --- | --- |
| "4096x2160" | nom du mode : hdisplay x vdisplay |
| DRM_MODE_TYPE_DRIVER | type de mode: set DRM_MODE_TYPE_DRIVER |
| 556188 | Horloge pixel |
| 4096 | Pixels actifs horizontaux |
| 4104 | Démarrage de la synchronisation horizontale |
| 4136 | Fin de la synchronisation horizontale |
| 4176 | Nombre total de pixels par ligne |
| 0 | hskew, normalement 0 |
| 2160 | Lignes actives par image |
| 2208 | Démarrage de la synchronisation verticale |
| 2216 | Fin de la synchronisation verticale |
| 2222 | Nombre total de lignes par image |
| 0 | vscan, normalement 0 |
| vactualiser | Afficher la fréquence d'images |
| DRM_MODE_FLAG_PHSYNC \| DRM_MODE_FLAG_NVSYNC | polarité hsync/vsync ; les indicateurs sont : DRM_MODE_FLAG_PHSYNC (1&lt;&lt;0) DRM_MODE_FLAG_NHSYNC (1&lt;&lt;1) DRM_MODE_FLAG_PVSYNC (1&lt;&lt;2) DRM_MODE_FLAG_NVSYNC (1&lt;&lt;3) DRM_MODE_FLAG_INTERLACE (1&lt;&lt;4) |

Le tableau ci-dessus décrit chaque paramètre. La source fait référence au §3.2.4 pour les définitions de synchronisation ; cette référence ne correspond pas à la numérotation de cette édition et nécessite une vérification.

##### 2.1.9.2 Ajout de paramètres PLL sur RK322X/RK3328/RK3528 {#2192-adding-pll-settings-on-rk322xrk3328rk3528}

L'ajout de résolutions spéciales sur RK322X/RK3328/RK3528 nécessite également des réglages HDMI-PHY-PLL. La source se réfère au paragraphe 2.1.5.2 pour leur calcul; cette section concerne maintenant le HDCP, donc la référence croisée n'est pas résolue.

Lors de l'ajout d'une configuration PHY sous DRM, ajouter une ligne à la table PRE-PLL pre_pll_cfg_table. La table POST-PLL post_pll_cfg_table couvre déjà toutes les résolutions prises en charge par PHY et n'a pas besoin de ligne supplémentaire. Chemin :

```text
kernel/drivers/phy/rockchip/phy-Rockchip-inno-hdmi-phy.c
```

```text
static const struct pre_pll_config pre_pll_cfg_table[] = {
   { 27000000, 27000000, 1, 90, 3, 2, 2, 10, 3, 3, 4, 0, 0},
   { 27000000, 33750000, 1, 90, 1, 3, 3, 10, 3, 3, 4, 0, 0},
   { 40000000, 40000000, 1, 80, 2, 2, 2, 12, 2, 2, 2, 0, 0},
   { 40000000, 50000000, 1, 100, 2, 2, 2, 1, 0, 0, 15, 0, 0},
   { 59341000, 59341000, 1, 98, 3, 1, 2, 1, 3, 3, 4, 0, 0xE6AE6B},

   { 59400000, 59400000, 1, 99, 3, 1, 1, 1, 3, 3, 4, 0, 0},
   { 59341000, 74176250, 1, 98, 0, 3, 3, 1, 3, 3, 4, 0, 0xE6AE6B},
   { 59400000, 74250000, 1, 99, 1, 2, 2, 1, 3, 3, 4, 0, 0},
   { 65000000, 65000000, 1, 130, 2, 2, 2, 1, 0, 0, 12, 0, 0},
   { 65000000, 81250000, 3, 325, 0, 3, 3, 1, 0, 0, 10, 0, 0},
   { 71000000, 71000000, 3, 284, 0, 3, 3, 1, 0, 0, 8, 0, 0},
   { 71000000, 88750000, 3, 355, 0, 3, 3, 1, 0, 0, 10, 0, 0},
   { 74176000, 74176000, 1, 98, 1, 2, 2, 1, 2, 3, 4, 0, 0xE6AE6B},
   { 74250000, 74250000, 1, 99, 1, 2, 2, 1, 2, 3, 4, 0, 0},
   { 74176000, 92720000, 4, 494, 1, 2, 2, 1, 3, 3, 4, 0, 0x816817},
   { 74250000, 92812500, 4, 495, 1, 2, 2, 1, 3, 3, 4, 0, 0},
   { 83500000, 83500000, 2, 167, 2, 1, 1, 1, 0, 0, 6, 0, 0},

   { 83500000, 104375000, 1, 104, 2, 1, 1, 1, 1, 0, 5, 0, 0x600000},
   { 85750000, 85750000, 3, 343, 0, 3, 3, 1, 0, 0, 8, 0, 0},
   { 88750000, 88750000, 3, 355, 0, 3, 3, 1, 0, 0, 8, 0, 0},
   { 88750000, 110937500, 1, 110, 2, 1, 1, 1, 1, 0, 5, 0, 0xF00000},
   {108000000, 108000000, 1, 90, 3, 0, 0, 1, 0, 0, 5, 0, 0},
   {108000000, 135000000, 1, 90, 0, 2, 2, 1, 0, 0, 5, 0, 0},
   {119000000, 119000000, 1, 119, 2, 1, 1, 1, 0, 0, 6, 0, 0},
   {119000000, 148750000, 1, 99, 0, 2, 2, 1, 0, 0, 5, 0, 0x2AAAAA},
   {148352000, 148352000, 1, 98, 1, 1, 1, 1, 2, 2, 2, 0, 0xE6AE6B},
   {148500000, 148500000, 1, 99, 1, 1, 1, 1, 2, 2, 2, 0, 0},
   {148352000, 185440000, 4, 494, 0, 2, 2, 1, 3, 2, 2, 0, 0x816817},
   {148500000, 185625000, 4, 495, 0, 2, 2, 1, 3, 2, 2, 0, 0},
   {162000000, 162000000, 1, 108, 0, 2, 2, 1, 0, 0, 4, 0, 0},

   {162000000, 202500000, 1, 135, 0, 2, 2, 1, 0, 0, 5, 0, 0},
   {296703000, 296703000, 1, 98, 0, 1, 1, 1, 0, 2, 2, 0, 0xE6AE6B},
   {297000000, 297000000, 1, 99, 0, 1, 1, 1, 0, 2, 2, 0, 0},
   {296703000, 370878750, 4, 494, 1, 2, 0, 1, 3, 1, 1, 0, 0x816817},
   {297000000, 371250000, 4, 495, 1, 2, 0, 1, 3, 1, 1, 0, 0},
   {593407000, 296703500, 1, 98, 0, 1, 1, 1, 0, 2, 1, 0, 0xE6AE6B},
   {594000000, 297000000, 1, 99, 0, 1, 1, 1, 0, 2, 1, 0, 0},
   {593407000, 370879375, 4, 494, 1, 2, 0, 1, 3, 1, 1, 1, 0x816817},
   {594000000, 371250000, 4, 495, 1, 2, 0, 1, 3, 1, 1, 1, 0},
   {593407000, 593407000, 1, 98, 0, 2, 0, 1, 0, 1, 1, 0, 0xE6AE6B},
   {594000000, 594000000, 1, 99, 0, 2, 0, 1, 0, 1, 1, 0, 0},
   {    ~0UL,  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0}

};

static const struct post_pll_config post_pll_cfg_table[] = {
   {33750000, 1, 40, 8, 1},
   {33750000, 1, 80, 8, 2},
   {33750000, 1, 10, 2, 4},
   {74250000, 1, 40, 8, 1},
   {74250000, 18, 80, 8, 2},
   {74250000, 1, 20, 4, 8},
   {148500000, 2, 40, 4, 3},
   {148500000, 1, 10, 2, 8},
   {297000000, 4, 40, 2, 3},
   {297000000, 2, 20, 2, 8},

   {594000000, 8, 40, 1, 3},
   {594000000, 4, 20, 1, 8},
   {    ~0UL, 0, 0, 0, 0}
};
```

Les définitions de struct pre_pll_config et struct post_pll_config suivent. Sous Linux 4.4/4.19, ils séparent effectivement la structure ext_pll_config_tab de Linux 3.10.

```text
struct pre_pll_config {
   unsigned long pixclock;

   unsigned long tmdsclock;
   u8 prediv;
   u16 fbdiv;
   u8 tmds_div_a;
   u8 tmds_div_b;
   u8 tmds_div_c;
   u8 pclk_div_a;
   u8 pclk_div_b;
   u8 pclk_div_c;
   u8 pclk_div_d;
   u8 vco_div_5_en;
   u32 fracdiv;
};


struct post_pll_config {
   unsigned long tmdsclock;
   u8 prediv;
   u16 fbdiv;
   u8 postdiv;
   u8 version;
};
```

Paramètres pre_pll_config :

| Paramètre | Descriptif |
| --- | --- |
| horloge pixel | Horloge pixel du mode de sortie HDMI |
| tmdsclock | Horloge TMDS du mode de sortie HDMI |
| prédiv | pré-pll-pré-diviseur |
| fbdiv | pré-pll-feedback-divider |
| tmds_div_a | tmds-dividera |
| tmds_div_b | tmds-dividerb |
| tmds_div_c | tmds-dividerc |
| pclk_div_a | diviseur pclk |
| pclk_div_b | pclk-diviseurb |
| pclk_div_c | pclk-dividerc |
| pclk_div_d | diviseur-pclk |
| vco_div_5_en | Indique si pin_hd20_pclk est directement fourni par VCO / 5; utilisé pour des horloges spécifiques |
| fracdiv | diviseur de rétroaction fractionnaire pré-pll |

Paramètres post_pll_config :

| Paramètre | Descriptif |
| --- | --- |
| tmdsclock | Horloge TMDS du mode de sortie HDMI |
| prédiv | post-pll-pré-diviseur |
| fbdiv | diviseur de commentaires post-pll |
| post-div | post-pll-post-diviseur |
| version | Révision de puces : choisissez POST-PLL par horloge et révision. 1: RK322X et début RK322XH échantillons au TMDS &lt;=74.25MHz. 2: production RK322XH au TMDS &lt;=74.25MHz. 3: RK322X/RK322XH au TMDS >74.25MHz, en utilisant des paramètres identiques. 4: quelque RK322X pièces sont instables au POST VCO=1080MHz mais stables au 270MHz et nécessitent une manipulation séparée. 8: RK3528 paramètres spécifiques. |

Pour TMDS CLOCK=74.25MHz sur la production de silicium RK3328, sélectionnez les paramètres POST-PLL comme suit :

(1) Trouver l'intervalle CLOCK TMDS dans post_pll_cfg_table. À 74.25MHz, 33.75MHz < TMDS CLOCK <= 74.25MHz sélectionne ces deux rubriques :

```text
{74250000, 1, 40, 8, 1},
{74250000, 18, 80, 8, 2},
```

(2) Sélectionnez par la révision de puce. Pour la production RK3328 avec TMDS CLOCK <= 74.25MHz, choisissez version=2, donnant:

```text
{74250000, 18, 80, 8, 2},
```

(3) Les valeurs finales sont prediv=18, fbdiv=80 et postdiv=8. Dans le pilote Linux 3.10, celles-ci correspondent à ppll_nd, ppll_nf et ppll_no dans la structure ext_pll_config_tab. Comme c'est la production RK3328 et TMDS CLOCK <= 74.25MHz, ajoutez l'entrée à RK322XH_V1_PLL_TABLE.

##### 2.1.9.3 Ajout de paramètres PLL sur RK3288/RK3368/RK3399/RK356X {#2193-adding-pll-settings-on-rk3288rk3368rk3399rk356x}

Les paramètres HDMI-PHY-PLL pour RK3288/RK3368/RK3399/RK356X sont stockés dans rockchip_mpll_cfg et rockchip_mpll_cfg_420 :

```text
static const struct dw_hdmi_mpll_config rockchip_mpll_cfg[] = {
   {

      30666000, {
         { 0x00b3, 0x0000 },
         { 0x2153, 0x0000 },
         { 0x40f3, 0x0000 },
      },
   }, {
      36800000, {
         { 0x00b3, 0x0000 },
         { 0x2153, 0x0000 },
         { 0x40a2, 0x0001 },
      },
   }, {

      46000000, {
         { 0x00b3, 0x0000 },
         { 0x2142, 0x0001 },
         { 0x40a2, 0x0001 },
      },
   }, {
```

Chemin :

```text
kernel/drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c
```

rockchip_mpll_cfg configure RGB/YUV444/YUV422; rockchip_mpll_cfg_420 configure YUV420.

Définition de dw_hdmi_mpll_config:

```text
struct dw_hdmi_mpll_config {
      unsigned long mpixelclock;

      struct {
           u16 cpce;
           u16 gmp;
      } res[DW_HDMI_RES_MAX];
};
```

Descriptions des paramètres :

| Paramètre | Descriptif |
| --- | --- |
| horloge mpixel | Horloge pixel |
| cpce | Valeur d'enregistrement OPMODE_PLLCFG |
| gmp | Valeur du registre PLLGMPCTRL |

Utiliser la première entrée rockchip_mpll_cfg comme exemple :

```text
static const struct dw_hdmi_mpll_config rockchip_mpll_cfg[] = {
   {
      30666000, {

         { 0x00b3, 0x0000 },
         { 0x2153, 0x0000 },
         { 0x40f3, 0x0000 },
      },
   }, {
```

Le pilote HDMI vérifie d'abord si le format de couleur est YUV420. Si oui, il sélectionne rockchip_mpll_cfg_420; sinon il sélectionne rockchip_mpll_cfg. 3066000 signifie que l'entrée s'applique aux horloges pixel à ou au-dessous de 3066000. {0x00b3, 0x0000}, {0x2153, 0x0000} et {0x40f3, 0x0000} correspondent respectivement à 8-, 10 et 12 bits ; l'implémentation source ne prend en charge que les modes 8- et 10 bits.

Les valeurs de paramètres nécessitent la fiche technique PHY. Pour ajouter les paramètres HDMI-PHY-PLL, fournir l'horloge pixel requise à la FAE, puis ajouter la configuration fournie à rockchip_mpll_cfg ou rockchip_mpll_cfg_420 selon les règles ci-dessus.

##### 2.19.4 Ajout de paramètres PLL sur RK3588/RK3576 {#2194-adding-pll-settings-on-rk3588rk3576}

Les pilotes RK3588/RK3576 calculent automatiquement les fréquences PLL; l'ajout d'une résolution n'a pas besoin d'une configuration PLL séparée.

Voir §2.1.4 pour l'allocation PLL.

#### 2.1.10 Activation du son {#2110-enabling-audio}

Sur RK3368 et RK3288, la carte son HDMI et le codec sont partagés par défaut. Vérifier cette configuration :

```text
&hdmi_analog_sound {
      status = "okay";

}
```

Sur RK3399, HDMI et DP partagent la carte son :

```text
&hdmi_dp_sound {
         status = "okay";

};
```

### 2.2 Configuration du cadre d'affichage Android {#22-android-display-framework-configuration}

Rockchip ajoute des propriétés système au cadre d'affichage Android pour configurer les affichages en fonction des exigences du produit.

#### 2.2.1 Interfaces d'affichage primaire et secondaire {#221-primary-and-secondary-display-interfaces}

| Propriété | Fonction |
| --- | --- |
| sys.hwc.device.primary supplier.hwc.device.primary (utilisé après Android 9.0) | Attribuer une interface d'affichage principale |
| sys.hwc.device.extend seller.hwc.device.extend (utilisé après Android 9.0) | Attribuer une interface d'affichage secondaire |

Ajoutez ces deux propriétés à system.prop dans le répertoire de configuration du produit, par exemple :

```text
device/rockchip/rk3368/rk3368_box/system.prop
```

Par défaut, lorsque ces propriétés sont désactivées, les interfaces sans prise en charge de hotplug, comme CVBS/MIPI/LVDS, deviennent des interfaces HDMI/DP primaires et hotpluggables. En général, chaque rôle a une interface. Par exemple, RK3399 BOX SDK par défaut est utilisé pour les interfaces HDMI primaires et DP secondaires.

```text
sys.hwc.device.primary=HDMI-A
sys.hwc.device.extend=DP
```

Après Android 9.0, les propriétés deviennent :

```text
vendor.hwc.device.primary=HDMI-A
vendor.hwc.device.extend=DP
```

Lorsque plusieurs interfaces sont assignées à un rôle primaire ou secondaire, les appareils hotpluggable prennent la priorité. Par exemple, la configuration par défaut de SDK RK3368 BOX est :

```text
sys.hwc.device.primary=HDMI-A,TV
```

Après Android 9.0, les propriétés deviennent :

```text
vendor.hwc.device.primary=HDMI-A,TV
```

Avec HDMI connecté, l'écran primaire utilise HDMI; avec lui déconnecté, il utilise CVBS. Parce que la résolution primaire du tampon d'image ne peut pas changer dynamiquement, définissez-la explicitement lorsque deux ou plusieurs interfaces servent de primaire. Les noms d'interface sont définis dans hardware/rockchip/hwcomposer/drmresources.cpp :

```text
struct type_name connector_type_names[] = {
   { DRM_MODE_CONNECTOR_Unknown, "unknown" },//未知接⼝
   { DRM_MODE_CONNECTOR_VGA, "VGA" }, //VGA

   { DRM_MODE_CONNECTOR_DVII, "DVI-I" },//DVI，暂不⽀持
   { DRM_MODE_CONNECTOR_DVID, "DVI-D" },//DVI，暂不⽀持
   { DRM_MODE_CONNECTOR_DVIA, "DVI-A" },//DVI，暂不⽀持
   { DRM_MODE_CONNECTOR_Composite, "composite" },//不⽀持
   { DRM_MODE_CONNECTOR_SVIDEO, "s-video" },//S端⼦

   { DRM_MODE_CONNECTOR_LVDS, "LVDS" },//LVDS
   { DRM_MODE_CONNECTOR_Component, "component" },//分量信号YPbPr
   { DRM_MODE_CONNECTOR_9PinDIN, "9-pin DIN" },//不⽀持
   { DRM_MODE_CONNECTOR_DisplayPort, "DP" },//DP
   { DRM_MODE_CONNECTOR_HDMIA, "HDMI-A" },//HDMI A型⼝
   { DRM_MODE_CONNECTOR_HDMIB, "HDMI-B" },//HDMI B型⼝，不⽀持
   { DRM_MODE_CONNECTOR_TV, "TV" },// CVBS
   { DRM_MODE_CONNECTOR_eDP, "eDP" },//EDP
   { DRM_MODE_CONNECTOR_VIRTUAL, "Virtual" },//不⽀持
   { DRM_MODE_CONNECTOR_DSI, "DSI" },//MIPI
};
```

#### 2.2.2 Interrogation des interfaces principale et secondaire {#222-querying-primary-and-secondary-interfaces}

Ces propriétés en lecture seule renvoient respectivement les noms des interfaces de sortie principale et secondaire :

| Propriété | Fonction |
| --- | --- |
| sys.hwc.device.main supplier.hwc.device.main (utilisé après Android 9.0) | Interface de sortie principale de requête |
| sys.hwc.device.aux seller.hwc.device.main (utilisé après Android 9.0) | Interface de sortie secondaire de requête |

#### 2.2.3 Résolution du framebuffer {#223-framebuffer-resolution}

La résolution de tampons de trame est la résolution utilisée pour dessiner l'interface utilisateur, et non la résolution de sortie HDMI. Lorsqu'ils diffèrent, l'échelle est appliquée. Configurer la résolution du tampon de cadre avec :

```text
persist.sys.framebuffer.main=1920x1080
```

Après Android 9.0, les propriétés deviennent :

```text
persist.vendor.framebuffer.main=1920x1080
```

#### 2.2.4 Filtrage de résolution {#224-resolution-filtering}

La liste de résolution initiale peut être inutilement importante. Le module SDK HWC le filtre donc à l'aide d'une licenselist:

```text
device/rockchip/common/resolution_white.xml
```

HWC filtre la liste initiale en utilisant ce fichier de configuration avant de le passer vers le haut. Chaque bloc de résolution dans le XML définit une résolution autorisée. Les champs sont :

| Champ | Descriptif |
| --- | --- |
| horloge | Horloge pixel |
| affichage HD | Pixels actifs horizontaux |
| hsync_start | Démarrage de la synchronisation horizontale |
| hsync_end | Fin de la synchronisation horizontale |
| htotal | Nombre total de pixels par ligne |
| hinclinaison | Inclinaison horizontale, normalement 0 |
| affichage virtuel | Lignes actives par image |
| vsync_start | Démarrage de la synchronisation verticale |
| vsync_end | Fin de la synchronisation verticale |
| vtotal | Nombre total de lignes par image |
| vscan | Valeur de numérisation d'image, normalement 0 |
| vactualiser | Afficher la fréquence d'images |
| drapeaux | Définitions des indicateurs : DRM_MODE_FLAG_PHSYNC (1&lt;&lt;0) DRM_MODE_FLAG_NHSYNC (1&lt;&lt;1) DRM_MODE_FLAG_PVSYNC (1&lt;&lt;2) DRM_MODE_FLAG_NVSYNC (1&lt;&lt;3) DRM_MODE_FLAG_INTERLACE (1&lt;&lt;4) |
| victime | VIC défini par HDMI ; utiliser 0 si non défini |

Les définitions de timing sont illustrées ci-dessous :

![Chiffre technique de la source chinoise, p. 31](/docs/rockchip-hdmi/assets/cn-p31-1.webp)

#### 2.2.5 Options de paramètres HDMI {#225-hdmi-settings-options}

L'application Paramètres système peut modifier la résolution HDMI et d'autres propriétés via son interface utilisateur.

Android 7.x affiche les paramètres HDMI par défaut. Pour Android 8.x et plus tard, ajoutez cette propriété dans le répertoire des produits sous l'appareil:

```text
BOARD_SHOW_HDMI_SETTING := true
```

Par défaut, l'interface utilisateur affiche uniquement les paramètres d'affichage secondaires. Pour modifier cela, modifiez HdmiSettings.java dans le paquet/applications/Settings :

```text
int value = SystemProperties.getInt("persist.hdmi.ui.state", ???);
```

Remplacer ??? avec 0 pour l’interface utilisateur de l’écran secondaire, 1 pour l’interface utilisateur de l’écran principal ou 2 pour les deux.

### 2.3 Méthodes de débogage courantes {#23-common-debugging-methods}

#### 2.3.1 Inspection du statut VOP {#231-inspecting-vop-status}

Inspectez le statut de VOP avec :

```text
cat /sys/kenrel/debug/dri/0/summary
```

![Chiffre technique de la source chinoise, p. 32](/docs/rockchip-hdmi/assets/cn-p32-1.webp)

Le log ci-dessus est la sortie source d'un RK3399 connecté à HDMI. Il fournit trois types d'information:

Statut VOP : VOPB est activé et VOPL est désactivé.

État du connecteur: VOPB alimente HDMI. bus_format=0x2025 signifie YUV444 8 bits; output_mode=0x0f signifie que le bus de sortie VOP utilise ROCKCHIP_OUT_MODE_AAAA, sortie 1920x1080P60. Les valeurs communes bus_format sont définies dans le noyau uapi/linux/media-bus-format.h:

```text
#define MEDIA_BUS_FMT_RGB888_1X24  0x100a //RGB888
#define MEDIA_BUS_FMT_RGB101010_1X30 0x1018 //RGB101010
#define MEDIA_BUS_FMT_YUV8_1X24    0x2025 //YUV444 8bit

#define MEDIA_BUS_FMT_YUV10_1X30   0x2016 //YUV444 10bit
#define MEDIA_BUS_FMT_UYYVYY8_0_5X24 0x2026 //YUV420 8bit
#define MEDIA_BUS_FMT_UYYVYY10_0_5X30 0x2027 //YUV420 10bit
```

Les valeurs communes output_mode sont définies dans drivers/gpu/drm/rockchip/rockchip_drm_vop.h:

```text
#define ROCKCHIP_OUT_MODE_P888 0
#define ROCKCHIP_OUT_MODE_P666 1
#define ROCKCHIP_OUT_MODE_P565 2

#define ROCKCHIP_OUT_MODE_S888 8
#define ROCKCHIP_OUT_MODE_S888_DUMMY 12
#define ROCKCHIP_OUT_MODE_YUV420 14
/* for use special outface */
#define ROCKCHIP_OUT_MODE_AAAA 15
```

Configuration des calques : win0 et win2 sont activés. win2 utilise un tampon ARGB de 29x37, une fenêtre de destination 29x37 et une coordonnée en haut à gauche (385 543). win0 utilise un tampon NV12 de 3840x2160, une fenêtre de destination 1920x1080 et une coordonnée en haut à gauche (0,0).

#### 2.3.2 Inspection de l'état du connecteur {#232-inspecting-connector-status}

/sys/class/drm liste les périphériques graphiques enregistrés par le pilote. L'exemple de répertoire RK3399 BOX ci-dessous contient carte0-HDMI-A-1 et carte0-DP-1, représentant HDMI et DP.

![Chiffre technique de la source chinoise, p. 33](/docs/rockchip-hdmi/assets/cn-p33-1.webp)

Par exemple, card0-HDMI-A-1 contient :

Activé : activer l'état.

Statut : état de la connexion.

Mode : résolution de sortie actuelle.

Modes : résolutions prises en charge par le périphérique connecté.

Format audio : formats audio pris en charge par l'appareil connecté.

Edid : EDID du périphérique connecté ; enregistrez-le avec cat edid > /data/edid.bin.

#### 2.3.3 Inspection du fonctionnement HDMI {#233-inspecting-hdmi-operation}

Le fonctionnement HDMI peut être inspecté si le commit suivant est présent :

```text
commit eaca91814449199b1e6ad0b9fe0bba2215497c97
Author: Zheng Yang <zhengyang@rock-chips.com>

Date: Mon Nov 27 16:56:21 2017 +0800

      drm: bridge: dw-hdmi: add hdmi status debugfs node
```

Lisez l'état actuel de la sortie HDMI avec :

```text
cat /sys/kernel/debug/dw-hdmi/status
```

![Chiffre technique de la source chinoise, p. 33](/docs/rockchip-hdmi/assets/cn-p33-2.webp)

![Chiffre technique de la source chinoise, p. 34](/docs/rockchip-hdmi/assets/cn-p34-1.webp)

L'état de la sortie HDMI signale l'état PHY. Des détails supplémentaires n'apparaissent que lorsque le PHY est activé.

Pixel Clk est l'horloge des pixels de sortie actuelle.

TMDS Clk est le débit de caractères HDMI actuel.

Le format de couleur est RGB, YUV444, YUV422 ou YUV420.

La profondeur de couleur est de 8 bits, 10 bits, 12 bits ou 16 bits.

Coloriméry identifie la norme de couleur: UIT.BT601, UIT.BIT709 ou UIT.BT2020 (orthographes de la source conservées).

EOTF identifie la fonction de transfert électro-optique HDR :

| EOTF | Signification |
| --- | --- |
| Non pris en charge | HDMI ne peut pas envoyer d'informations HDR |
| Non défini | Indéfini |
| Désactivé | Aucune information HDR envoyée |
| SDR | Courbe DTS |
| ST2084 | ST2084 EOTF |
| HLG | HLG EOTF |

(x0,00), (x1,y1), (x2,y2), (blanc x,blanc y), lum max, min lum, cll max et maxfall sont des valeurs statiques de descripteur HDR. Les états sources qu'ils apparaissent uniquement pour les valeurs EOTF SDR, ST2084 ou HLG.

Lire les registres du contrôleur HDMI avec :

```text
cat /sys/kenrel/debug/dw-hdmi/ctrl
```

Les registres peuvent également être modifiés. Pour écrire 0xF8 pour enregistrer 0x1000:

```text
echo 1000 f8 > /sys/kenrel/debug/dw-hdmi/ctrl
```

Sur RK3288/RK3368/RK3399, lire les registres HDMI PHY avec:

```text
cat /sys/kenrel/debug/dw-hdmi/phy
```

PHY écrit sont similaires à ceux du contrôleur écrit. Pour écrire 0x8002 pour enregistrer 0x06 :

```text
echo 06 8002 > /sys/kenrel/debug/dw-hdmi/phy
```

#### 2.3.4 Inspection de l'état HDMI CEC {#234-inspecting-hdmi-cec-status}

Lisez l'état HDMI CEC avec :

```text
cat /sys/kernel/debug/cec/cec0/status
```

![Chiffre technique de la source chinoise, p. 35](/docs/rockchip-hdmi/assets/cn-p35-1.webp)

La sortie ci-dessus signifie :

configuré : indique si l'adaptateur CEC est configuré ; 1=oui, 0=non.

configuration : si la configuration est en cours ; 1=en cours, 0=terminé ou non commencé.

phys_addr: adresse physique de la CEC; f.f.f. signifie qu'aucune adresse physique n'a été obtenue.

nombre de LA : nombre d'adresses logiques, généralement 1 et rarement 2.

Le masque LA représente les adresses logiques liées (1 << logical_address). Par exemple, 0x0010 décalé de droite par 4 devient 1, indiquant l'adresse 4; 0x0800 décalé de droite par 11 devient 1, indiquant l'adresse 11. 0x0000 signifie qu'aucune n'est liée.

a un suiveur CEC signifie que les messages CEC reçus sont gérés par l'espace utilisateur. en mode passthrough signifie que le noyau ne gère pas les messages principaux CEC mais les transmet tous à l'espace utilisateur.

les transmissions en attente correspondent au nombre de messages CEC en attente d'envoi.

#### 2.3.5 Forcer l'activation ou la désactivation du HDMI {#235-forcing-hdmi-on-or-off}

Forcer l'activation du HDMI :

```text
echo on > /sys/class/drm/card0-HDMI-A-1/status
```

Forcer la désactivation du HDMI :

```text
echo off > /sys/class/drm/card0-HDMI-A-1/status
```

Restaurer la détection du hotplug :

```text
echo detect > /sys/class/drm/card0-HDMI-A-1/status
```

#### 2.3.6 Définition de la résolution à partir de la ligne de commande {#236-setting-resolution-from-the-command-line}

La résolution Android peut être modifiée en définissant les propriétés à partir de la ligne de commande. La modification de la résolution dans Paramètres met également à jour les propriétés correspondantes, comme expliqué ci-dessous.

##### 2.3.6.1 Résolution sur Android 7.x et 8.x {#2361-resolution-on-android-7x-and-8x}

| Propriété | Descriptif |
| --- | --- |
| persist.sys.resolution.main | Définissez la résolution principale en utilisant son timing ; référence source §3.2.4 (ici §2.2.4). |
| persist.sys.resolution.aux | Définissez la résolution secondaire en utilisant son timing ; référence source §3.2.4 (ici §2.2.4). |
| sys.display.timeline | Actualisez la chronologie d'affichage ; incrémenter de un pour chaque nouvelle résolution. |

Définir la résolution primaire/secondaire par persistent.sys.resolution.main et persister.sys.resolution.aux. Après chaque changement, incrémentez sys.display.timeline par 1 et déclenchez une mise à jour de l'interface utilisateur, comme déplacer la souris, pour l'appliquer. Exemples:

Définir 4K60 :

```text
setprop persist.sys.resolution.main 3840x2160@60-3840-4016-4104-4400-2160-2168-2178-2250-5
setprop sys.display.timeline 1
```

Définir 1080p60 :

```text
setprop persist.sys.resolution.main 1920x1080@60-1920-2008-2052-2200-1080-1084-1089-1125-5
setprop sys.display.timeline 2
```

Ensemble 720P60 :

```text
setprop persist.sys.resolution.main 1280x720@60.00-1390-1430-1650-725-730-750-5

setprop sys.display.timeline 3
```

Ensemble 480P60 :

```text
setprop persist.sys.resolution.main 720x480@59.94-736-798-858-489-495-525-a
setprop sys.display.timeline 4
```

##### 2.3.6.2 Résolution sur Android 9.0 et versions ultérieures {#2362-resolution-on-android-90-and-later}

Les anciennes et nouvelles versions d'Android 9.0 utilisent des propriétés de résolution différentes, selon la version de HWC. Les nouveaux SDK Android 9.0 et les versions ultérieures d'Android utilisent les nouvelles propriétés.

```text
commit 6f772a162893dd0242b6644fa32166e1ac15b2c0
Author: libin <bin.li@rock-chips.com>
Date: Wed May 12 15:00:05 2021 +0800


   DrmConnector : Add UpdateDisplayMode function

   In order to adapt to the three-screen version.

   The hwc switching resolution will be in accordance with
the following priority:
 1.persist.vendor.resolution.<Connector-type>-<Connector-ID>
 2.persist.vendor.resolution.main(aux)

 3.baseparameter(if exist)
 4.use "Auto"

Version: 1.1.137

Signed-off-by: libin <bin.li@rock-chips.com>
Change-Id: I73e216047ed5423929d7a091572d717c4ffdf50c
```

HWC contenant le commit ci-dessus utilise les nouvelles propriétés :

| Propriété | Descriptif |
| --- | --- |
| persist.vendor.resolution.HDMI-A-0 | Définir la résolution HDMI0; utiliser HDMI-A-1 pour HDMI1. La valeur est sa chronologie; référence source §3.2.4 (ici §2.2.4). |
| fournisseur.display.timeline | Actualisez la chronologie d'affichage ; incrémenter de un pour chaque nouvelle résolution. |

Sans le changement ci-dessus, HWC utilise les anciennes propriétés :

| Propriété | Descriptif |
| --- | --- |
| persist.vendor.resolution.main | Définissez la résolution principale en utilisant son timing ; référence source §3.2.4 (ici §2.2.4). |
| persist.vendor.resolution.aux | Définissez la résolution secondaire en utilisant son timing ; référence source §3.2.4 (ici §2.2.4). |
| fournisseur.display.timeline | Actualisez la chronologie d'affichage ; incrémenter de un pour chaque nouvelle résolution. |

Définir la résolution primaire/secondaire par persil.vendor.resolution.main et persil.vendor.resolution.aux. Après chaque changement, incrémenter fournisseur.display.timeline par 1 et déclencher une mise à jour de l'interface utilisateur, par exemple en déplaçant la souris. Exemples:

Définir 4K60 :

```text
setprop persist.vendor.resolution.main 3840x2160@60-3840-4016-4104-4400-2160-2168-2178-2250-5

setprop vendor.display.timeline 1
```

Définir 1080p60 :

```text
setprop persist.vendor.resolution.main 1920x1080@60-1920-2008-2052-2200-1080-1084-1089-1125-5

setprop vendor.display.timeline 2
```

Ensemble 720P60 :

```text
setprop persist.vendor.resolution.main 1280x720@60.00-1390-1430-1650-725-730-750-5
setprop vendor.display.timeline 3
```

Ensemble 480P60 :

```text
setprop persist.vendor.resolution.main 720x480@59.94-736-798-858-489-495-525-
a
setprop vendor.display.timeline 4
```

#### 2.3.7 Définition de la couleur à partir de la ligne de commande {#237-setting-color-from-the-command-line}

La sortie couleur Android peut être configurée via les propriétés de ligne de commande. Changer la couleur dans les paramètres met également à jour ces propriétés, comme expliqué ci-dessous.

##### 2.3.7.1 Couleur sur Android 7.x et 8.x {#2371-color-on-android-7x-and-8x}

| Propriété | Descriptif |
| --- | --- |
| persist.sys.color.main | Définir la couleur primaire comme format-profondeur, p.ex. RGB-8bit pour RGB avec des composants 8bit (24bit RGB). Formats: RGB, YCBCR444, YCBCR422, YCBCR420. Profondeurs: 8bit, 10bit. |
| persist.sys.color.aux | Définir la couleur secondaire ; les paramètres correspondent au primaire. |
| sys.display.timeline | Actualisez la chronologie d'affichage ; incrémenter de un pour chaque nouvelle résolution. |

Définir la couleur primaire/secondaire en utilisant persistent.sys.color.main et persister.sys.color.aux. Increment sys.display.timeline par 1 après chaque changement, puis déclencher une mise à jour de l'interface utilisateur, comme déplacer la souris. Exemple :

```text
setprop persist.sys.color.main RGB-8bit
setprop sys.display.timeline 1
```

Réglez la sortie sur RVB avec une profondeur de composante de 8 bits (RVB 24 bits).

##### 2.3.7.2 Couleur sur Android 9.0 et versions ultérieures {#2372-color-on-android-90-and-later}

Comme pour les paramètres de résolution du §2.3.6.2 (la source indique le §3.3.6.2), les anciennes et les nouvelles versions d'Android utilisent des propriétés de couleur différentes.

```text
commit 6f772a162893dd0242b6644fa32166e1ac15b2c0
Author: libin <bin.li@rock-chips.com>

Date: Wed May 12 15:00:05 2021 +0800

   DrmConnector : Add UpdateDisplayMode function

   In order to adapt to the three-screen version.
The hwc switching resolution will be in accordance with
the following priority:

 1.persist.vendor.resolution.<Connector-type>-<Connector-ID>
 2.persist.vendor.resolution.main(aux)
 3.baseparameter(if exist)
 4.use "Auto"

Version: 1.1.137

Signed-off-by: libin <bin.li@rock-chips.com>
Change-Id: I73e216047ed5423929d7a091572d717c4ffdf50c
```

HWC contenant le commit ci-dessus utilise les nouvelles propriétés :

| Propriété | Descriptif |
| --- | --- |
| persist.vendor.color.HDMI-A-0 | Définir la couleur HDMI0; utiliser HDMI-A-1 pour HDMI1. Format: profondeur de couleur, p.ex. RGB-8bit pour RGB avec des composants 8 bits (24 bits RGB). Formats: RGB, YCBCR444, YCBCR422, YCBCR420. Profondeurs: 8bit, 10bit. |
| fournisseur.display.timeline | Actualisez la chronologie d'affichage ; incrémenter de un pour chaque nouvelle résolution. |

Sans le changement ci-dessus, HWC utilise les anciennes propriétés :

| Propriété | Descriptif |
| --- | --- |
| persist.vendor.color.main | Définir la couleur primaire comme format-profondeur, p.ex. RGB-8bit pour RGB avec des composants 8bit (24bit RGB). Formats: RGB, YCBCR444, YCBCR422, YCBCR420. Profondeurs: 8bit, 10bit. |
| persist.vendor.color.aux | Définir la couleur secondaire ; les paramètres correspondent au primaire. |
| fournisseur.display.timeline | Actualisez la chronologie d'affichage ; incrémenter de un pour chaque nouvelle résolution. |

Définir la couleur primaire/secondaire en utilisant persistent.vendor.color.main et persister.vendor.color.aux. Après chaque changement, incrémenter fournisseur.display.timeline par 1 et déclencher une mise à jour de l'interface utilisateur, comme déplacer la souris. Exemple :

```text
setprop persist.vendor.color.main RGB-8bit
setprop vendor.display.timeline 1
```

Définissez la sortie RVB avec une profondeur de composant de 8 bits (RVB 24 bits).

#### 2.3.8 Paramètres de surbalayage {#238-overscan-settings}

Les différences entre les téléviseurs peuvent entraîner une extension de l'image au-delà de l'écran ou laisser des bordures noires. Ajustez la mise à l’échelle du surbalayage pour corriger cela.

Sur Android, le surbalayage peut être modifié via les propriétés de la ligne de commande ou les paramètres. Les paramètres mettent également à jour les propriétés correspondantes, comme décrit ci-dessous.

##### 2.3.8.1 Surbalayage sur Android 7.x et 8.x {#2381-overscan-on-android-7x-and-8x}

| Propriété | Descriptif |
| --- | --- |
| persist.sys.overscan.main | Définir le surbalayage principal. Format : overscan à gauche, en haut, à droite, en bas. Ceux-ci spécifient les valeurs de surbalayage gauche, supérieur, droit et inférieur. Minimum=1 ; le maximum est persist.sys.overscan.max, ou 100 s’il n’est pas défini. |
| persist.sys.overscan.aux | Définir le surbalayage secondaire ; les paramètres correspondent au primaire. |

Exemple :

```text
setprop persist.sys.overscan.main "overscan 70,70,70,70"
```

Réglez le surbalayage sur 70 dans les quatre directions.

##### 2.3.8.2 Overscan sur Android 9.0 et versions ultérieures {#2382-overscan-on-android-90-and-later}

Sélectionnez les propriétés en fonction de la version Android, comme au §2.3.6.2 (référence source : §3.3.6.2).

Nouvelles propriétés :

| Propriété | Descriptif |
| --- | --- |
| persist.vendor.overscan.HDMI-A-0 | Définir HDMI0 overscan (la source dit couleur); utiliser HDMI-A-1 pour HDMI1. Format: overscan gauche, haut, droit, bas. Ils spécifient les valeurs de gauche, haut, droit et bas overscan. Minimum=1; maximum is persist.vendor.overscan.max, ou 100 si non défini. |

Propriétés anciennes :

| Propriété | Descriptif |
| --- | --- |
| persist.vendor.overscan.main | Définir le surbalayage principal. Format : overscan à gauche, en haut, à droite, en bas. Ceux-ci spécifient les valeurs de surbalayage gauche, supérieur, droit et inférieur. Minimum=1 ; le maximum est persist.vendor.overscan.max, ou 100 s’il n’est pas défini. |
| persist.vendor.overscan.aux | Définir le surbalayage secondaire ; les paramètres correspondent au primaire. |

Exemple :

```text
setprop persist.vendor.overscan.main "overscan 70,70,70,70"
```

Réglez le surbalayage sur 70 dans les quatre directions.

#### 2.3.9 Luminosité, contraste, saturation et teinte {#239-brightness-contrast-saturation-and-hue}

Android prend en charge ces paramètres via les propriétés et les paramètres de ligne de commande. Les paramètres mettent à jour les propriétés correspondantes, comme expliqué ci-dessous.

##### 2.3.9.1 Luminosité, contraste, saturation et teinte sur Android 7.x et 8.x {#2391-brightness-contrast-saturation-and-hue-on-android-7x-and-8x}

| BCSH | Gamme | Descriptif |
| --- | --- | --- |
| Luminosité | Entier 0 à 100, par défaut 50 | persist.sys.brightness.main persist.sys.brightness.aux |
| Contraste | Entier 0 à 100, par défaut 50 | persist.sys.contrast.main persist.sys.contrast.aux |
| Saturation | Entier 0 à 100, par défaut 50 | persist.sys.saturation.main persist.sys.saturation.aux |
| Teinte | Entier 0 à 100, par défaut 50 | persist.sys.hue.main persist.sys.hue.aux |

Exemple :

```text
setprop persist.sys.brightness.main 70
setprop vendor.display.timeline 1
```

Définissez la luminosité de l’écran principal via persist.sys.brightness.main. Après chaque modification, incrémentez supplier.display.timeline de 1 et déclenchez une mise à jour de l'interface utilisateur, par exemple en déplaçant la souris. La propriété du fournisseur de la source dans cette section Android plus ancienne est conservée en attendant la vérification.

##### 2.3.9.2 Luminosité, contraste, saturation et teinte sur Android 9.0 et versions ultérieures {#2392-brightness-contrast-saturation-and-hue-on-android-90-and-later}

Sélectionnez les propriétés en fonction de la version Android, comme au §2.3.6.2 (référence source : §3.3.6.2).

Nouvelles propriétés :

| BCSH | Gamme | Descriptif |
| --- | --- | --- |
| Luminosité | Entier 0 à 100, par défaut 50 | persist.vendor.brightness.HDMI-A-0 |
| Contraste | Entier 0 à 100, par défaut 50 | persist.vendor.contrast.HDMI-A-0 |
| Saturation | Entier 0 à 100, par défaut 50 | persist.vendor.saturation.HDMI-A-0 |
| Teinte | Entier 0 à 100, par défaut 50 | persist.vendor.hue.HDMI-A-0 |

Propriétés anciennes :

| BCSH | Gamme | Descriptif |
| --- | --- | --- |
| Luminosité | Entier 0 à 100, par défaut 50 | persist.vendor.brightness.main persist.vendor.brightness.aux |
| Contraste | Entier 0 à 100, par défaut 50 | persist.vendor.contrast.main persist.vendor.contrast.aux |
| Saturation | Entier 0 à 100, par défaut 50 | persist.vendor.saturation.main persist.vendor.saturation.aux |
| Teinte | Entier 0 à 100, par défaut 50 | persist.vendor.hue.main persist.vendor.hue.aux |

Exemple :

```text
setprop persist.vendor.brightness.main 70
setprop sys.display.timeline 1
```

Définissez la luminosité de l'écran principal à l'aide de persist.vendor.brightness.main, incrémentez supplier.display.timeline de 1 après chaque modification, puis déclenchez une mise à jour de l'interface utilisateur, par exemple en déplaçant la souris.

### 2.4 Dépannage {#24-troubleshooting}

#### 2.4.1 Aucun signal, format non pris en charge, image instable ou points/lignes colorés après une connexion ou un changement de résolution {#241-no-signal-unsupported-format-unstable-picture-or-colored-dotslines-after-connection-or-resolution-changes}

(1) Vérifiez la résolution HDMI actuelle (§2.3.2 ; référence source §3.3.2).

(2) Réduisez la résolution HDMI et vérifiez si le téléviseur affiche normalement (§2.3.6 ; référence source §3.3.6).

(3) Essayez un câble HDMI en bon état.

(4) Si les étapes 2 ou 3 restaurent l'image, la compatibilité des signaux physiques est généralement impliquée. Inspectez le matériel et mesurez les signaux HDMI pour une analyse plus approfondie.

(5) Si les signaux HDMI ne satisfont pas aux exigences, ajustez les paramètres HDMI PHY (§2.1.8 ; la source fait référence au §3.1.7).

#### 2.4.2 Aucun signal ou format non pris en charge pendant la lecture vidéo {#242-no-signal-or-unsupported-format-during-video-playback}

Vérifiez si le noyau DTS permet la mise à l'échelle de la fréquence DDR liée à la vidéo. Si tel est le cas, définissez auto-freq-en = <0> ; pour désactiver la mise à l'échelle automatique pour ce test de diagnostic.

```text
dmc: dmc {
     compatible = "rockchip,rk3328-dmc";

     devfreq-events = <&dfi>;
     clocks = <&cru SCLK_DDRCLK>;
     clock-names = "dmc_clk";
     operating-points-v2 = <&dmc_opp_table>;
     ddr_timing = <&ddr_timing>;
     upthreshold = <40>;
     downdifferential = <20>;
     system-status-freq = <
           /*system status   freq(KHz)*/
           SYS_STATUS_NORMAL 786000
           SYS_STATUS_REBOOT 786000
           SYS_STATUS_SUSPEND 786000
           SYS_STATUS_VIDEO_1080P 786000

           SYS_STATUS_VIDEO_4K 786000
           SYS_STATUS_VIDEO_4K_10B 933000
           SYS_STATUS_PERFORMANCE 933000
           SYS_STATUS_BOOST  933000
     >;
     auto-min-freq = <786000>;
     auto-freq-en = <0>;
     #cooling-cells = <2>;
     status = "disabled";
```

#### 2.4.3 Pas de signal, écran noir ou corruption sur certains téléviseurs {#243-no-signal-black-screen-or-corruption-on-some-tvs}

(1) Vérifiez la résolution HDMI actuelle (§2.3.2 ; référence source §3.3.2).

(2) Réduisez la résolution HDMI et vérifiez l’affichage (§2.3.6 ; référence source §3.3.6).

(3) Essayez un câble HDMI en bon état.

(4) La récupération après l'étape 2 ou 3 indique généralement une compatibilité du signal physique HDMI. Inspectez le matériel et testez les signaux HDMI.

(5) Si les signaux ne répondent pas aux exigences, ajustez les paramètres HDMI PHY (§2.1.8 ; référence source §3.1.7).

(6) Si les signaux HDMI répondent aux exigences, essayez de modifier ces valeurs de registre :

```text
kernel\drivers\gpu\drm\bridge\synopsys\dw-hdmi.c
/* HDMI Initialization Step B.4 */
static void dw_hdmi_enable_video_path(struct dw_hdmi *hdmi)
{

   /* control period minimum duration */
   hdmi_writeb(hdmi, 12, HDMI_FC_CTRLDUR);
```

Augmentez graduellement HDMI_FC_CTRLDUR, jusqu'à 223, et vérifiez si l'affichage normal revient.

#### 2.4.4 Résolution par défaut en cas d'échec des lectures EDID {#244-default-resolution-when-edid-reads-fail}

```text
Commit 727e0fe68d8f422698f4e257cb7c04f90b8692c0
Author: xuhuicong xhc@rock-chips.com

Date: Tue Sep 26 17:32:56 2017 +0800
drm/edid: output common tv resolution and hdmi mode if no read the correct edid
Change-Id: Ib7379340e8c1d59382553d21b60165fe5fb371e8
Signed-off-by: xuhuicong xhc@rock-chips.com
```

Avec le commit ci-dessus, changez def_modes en CIV requis. Dans l'exemple ci-dessous, 4 correspond à 720P60.

```text
kernel\drivers\gpu\drm\bridge\synopsys\dw-hdmi.c
```

```text
static int dw_hdmi_connector_get_modes(struct drm_connector *connector)
{
   struct dw_hdmi *hdmi = container_of(connector, struct dw_hdmi,

                  connector);
   struct edid *edid;
   struct drm_display_mode *mode;
   const u8 def_modes[6] = {4, 16, 31, 19, 17, 2};
   struct drm_display_info *info = &connector->display_info;
```

#### 2.4.5 Forcer une résolution de sortie spécifique {#245-forcing-a-specific-output-resolution}

Pour ignorer les restrictions EDID et forcer une résolution sur RK3288/RK3368/RK3399/RK356X, vérifiez que cette commit:

```text
commit b318f175080ca98173d75fcf436beeee64092303
Author: Algea Cao <algea.cao@rock-chips.com>
Date: Fri Nov 17 09:55:52 2023 +0800


   drm/bridge: synopsys: Support hdmi force output

   Support hdmi output specific resolution and color format
   regardless of whether hdmi is connected.

   Signed-off-by: Algea Cao <algea.cao@rock-chips.com>
   Change-Id: I228a74d128aa818166f589798897729473d97610
```

Sur RK3588/RK3576, vérifiez pour ce commit:

```text
commit ed5631fa515a297b45cef5a1330b516f56e113dc
Author: Algea Cao <algea.cao@rock-chips.com>

Date: Thu Dec 28 10:16:17 2023 +0800

   drm/bridge: dw-hdmi-qp: Support hdmi force output

   Support hdmi output specific resolution and color format
   regardless of whether hdmi is connected.

   Signed-off-by: Algea Cao <algea.cao@rock-chips.com>
   Change-Id: I3f18aeb04427846e06b6a4397a4c6df77bbbcab2
```

Avec ces commits, configurez la résolution et le format de couleur requis directement dans DTS :

```text
&hdmi {
      status = "okay";

      force-output;
      force-bus-format = <MEDIA_BUS_FMT_RGB888_1X24>;
      force_timing {
           clock-frequency = <594000000>;
           hactive = <3840>;
           vactive = <2160>;
           hback-porch = <296>;
           hfront-porch = <176>;
           vback-porch = <72>;
           vfront-porch = <8>;
           hsync-len = <88>;
           vsync-len = <10>;
           hsync-active = <1>;

           vsync-active = <1>;
           de-active = <0>;
           pixelclk-active = <0>;
      };
};
```

(1) sortie forcée : indicateur forçant la sortie HDMI.

(2) force-bus-format : force le format de couleur spécifié.

(3) force_timing: forcez le timing de résolution spécifié.

Si ces commits sont absents, appliquez les modifications suivantes :

![Chiffre technique de la source chinoise, p. 46](/docs/rockchip-hdmi/assets/cn-p46-1.webp)

Transcription du code source lisible. La capture d'écran elle-même est recadrée ; ce n'est pas un correctif applicable complet.

```text
diff --git a/drivers/gpu/drm/bridge/synopsys/dw-hdmi.c b/drivers/gpu/drm/bridge/synopsys/dw-hdmi.c
index 5ed021b..9a7f18c 100644
--- a/drivers/gpu/drm/bridge/synopsys/dw-hdmi.c
+++ b/drivers/gpu/drm/bridge/synopsys/dw-hdmi.c
@@ -2497,7 +2497,7 @@ static int dw_hdmi_connector_get_modes(struct drm_connector *connector)
                                             connector);
        struct edid *edid;
        struct drm_display_mode *mode;
-       const u8 def_modes[6] = {4, 16, 31, 19, 17, 2};
+       const u8 def_modes[6] = {107, 16, 31, 19, 17, 2};
        struct hdr_static_metadata *metadata =
                        &connector->display_info.hdmi.hdr_panel_metadata;
        int i, ret = 0;
@@ -2506,6 +2506,7 @@ static int dw_hdmi_connector_get_modes(struct drm_connector *connector)
                return 0;

        edid = drm_get_edid(connector, hdmi->ddc);
+       edid = NULL;
        if (edid) {
                dev_dbg(hdmi->dev, "got edid: width[%d] x height[%d]\n",
                        edid->width_cm, edid->height_cm);
diff --git a/drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c b/drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c
index bdc96cd4..6653dfa 100644
--- a/drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c
+++ b/drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c
@@ -488,10 +488,12 @@ dw_hdmi_rockchip_mode_valid(struct drm_connector *connector,
         * If sink max TMDS Clock < 340MHz, we should check the mode pixel
         * clock > 340MHz is YCbCr420 or not.
         */
+#if 0
        if (mode->clock > 340000 &&
            connector->display_info.max_tmds_clock < 340000 &&
            !drm_mode_is_420(&connector->display_info, mode))
                return MODE_BAD;
+#endif

        if (!encoder) {
```

(1) Définissez le premier élément de tableau def_mode à la résolution VIC souhaitée.

(2) Définir edid = NULL; forcer le chemin d'échec EDID et utiliser def_modes indépendamment de la lecture d'EDID.

(3) Pour le 4K forcé, commentez également le code indiqué dans la figure pour supprimer la restriction 4K.

Lorsque vous forcez des résolutions HDMI 2.0 supérieures à 4K30 ou des modes supérieurs, vérifiez si le récepteur nécessite une communication SCDC. Si tel est le cas, HDMI DDC doit fonctionner. La sortie forcée ne prend pas en charge le hotplug HDMI.

#### 2.4.6 Aucun affichage HDMI lors de la récupération {#246-no-hdmi-display-in-recovery}

La récupération ne prend en charge ni les doubles affichages ni le hotplug. Pour la sortie HDMI, ajoutez le changement ci-dessous s'il est absent et démarrez avec HDMI déjà connecté.

![Chiffre technique de la source chinoise, p. 46](/docs/rockchip-hdmi/assets/cn-p46-2.webp)

Transcription du code source lisible. La capture d'écran elle-même est recadrée ; ce n'est pas un correctif applicable complet.

```text
diff --git a/minui/graphics_drm.cpp b/minui/graphics_drm.cpp
index 03e33b7..f4d5fc7 100644
--- a/minui/graphics_drm.cpp
+++ b/minui/graphics_drm.cpp
@@ -295,6 +295,7 @@ static drmModeConnector *find_main_monitor(int fd, drmModeRes *resources,
    int modes;
    /* Look for LVDS/eDP/DSI connectors. Those are the main screens. */
    unsigned kConnectorPriority[] = {
+       DRM_MODE_CONNECTOR_HDMIA,
        DRM_MODE_CONNECTOR_LVDS,
        DRM_MODE_CONNECTOR_eDP,
        DRM_MODE_CONNECTOR_DSI,
```

#### 2.4.7 Les paramètres ne peuvent pas modifier la résolution HDMI {#247-settings-cannot-change-hdmi-resolution}

(1) Vérifiez l'affectation primaire/secondaire et la configuration des paramètres (§2.2.1 et §2.2.5 ; références sources §3.2.1 et §3.2.5).

(2) Vérifier les propriétés de résolution (§2.3.6 ; référence source §3.3.6).

(3) Android 9.x et plus tard nécessitent RkOutputManager. Mettre à jour le code RK3399 pour ce commit :

![Chiffre technique de la source chinoise, p. 47](/docs/rockchip-hdmi/assets/cn-p47-1.webp)

Transcription du code source lisible. La capture d'écran elle-même est recadrée ; ce n'est pas un correctif applicable complet.

```text
commit 3550c7dd16aea55c67b58e45d42301d94216f665
Author: Wh <wanghang@rock-chips.com>
Date:   Wed Apr 3 15:56:06 2019 +0800

    rk3399: mid add hdmi config

    Change-Id: I0705b537f9fe110bb06ae6390caaa8886f8d36a6
    Signed-off-by: wh <wanghang@rock-chips.com>

wh@ubuntu:~/3399_9.0/device/rockchip/rk3399$
```

(4) D'autres plateformes Android 9.0 ont besoin du correctif correspondant. Après avoir exécuté les commandes source et lunch du projet, lancez get_build_var DEVICE_MANIFEST_FILE pour identifier le manifeste actif. Si elle imprime device/rockchip/common/manifest.xml, ajoutez ce qui suit à ce fichier :

```text
<hal format="hidl">
   <name>rockchip.hardware.outputmanager</name>
   <transport>hwbinder</transport>

   <version>1.0</version>
   <interface>
      <name>IRkOutputManager</name>
      <instance>default</instance>
   </interface>
</hal>
```

#### 2.4.8 Bande passante DDR insuffisante {#248-insufficient-ddr-bandwidth}

Pour le scintillement ou les lignes vertes clignotantes à haute résolution telle que 4K, vérifiez le journal du noyau pour :

```text
[drm:vop_isr] ERROR POST_BUF_EMPTY irq err
```

Ce journal indique une bande passante de DDR insuffisante. Voir §9.7 de Rockchip_RK3399_Developer_Guide_Android7.1_Logiciel_CN&EN.pdf.

#### 2.4.9 Problèmes d'interface utilisateur 4K {#249-4k-ui-issues}

(1) Une interface utilisateur 4K est-elle nécessaire ?

La source déconseille l'interface utilisateur 4K en raison de l'utilisation des ressources et signale une limite d'environ 4K25 Hz dans son environnement. Ce n'est pas une référence ArmSoM. Une interface utilisateur 4K n'est pas nécessaire simplement pour lire des vidéos 4K ou afficher des images 4K : le lecteur et la visionneuse d'images par défaut prennent en charge ces utilisations.

(2) Comment l'interface utilisateur 4K est-elle configurée ?

Réglez la résolution du framebuffer sur 4K comme au §2.2.3 (référence source §3.2.3).

(3) Scintillement après avoir activé l'interface utilisateur 4K : étudiez la bande passante DDR. La source fait référence au §3.4.10 ; la section de dépannage de bande passante ici est le §2.4.8.

#### 2.4.10 Aucune résolution 4K dans la liste des paramètres HDMI {#2410-no-4k-resolution-in-the-hdmi-settings-list}

(1) Vérifiez que le téléviseur prend en charge la 4K.

(2) Vérifiez si la liste des modes HDMI du noyau contient 4K :

```text
cat /sys/class/drm/card0-HDMI-A-1/modes
```

(3) Dans la négative, vérifiez que le HDMI se lie à VOPB sur RK3288/RK3399 double-VOP. Le téléviseur ne peut pas supporter YUV420 pour 4K50/60, dépassant les capacités de la plateforme; voir le tableau de résolution maximale du chapitre 1.

(4) Si le noyau répertorie 4K mais pas les paramètres, vérifiez la liste autorisée de résolution (§2.2.4 ; référence source §3.2.4).

#### 2.4.11 Pas de mode 8K dans les paramètres HDMI RK3588 {#2411-no-8k-mode-in-rk3588-hdmi-settings}

(1) Vérifiez si le téléviseur utilise le mode HDMI 2.1 ou le mode jeu. La plupart des téléviseurs 8K nécessitent une sélection manuelle avant d'exposer les modes 8K.

(2) Vérifiez VOP ACLK=800MHz (§2.1.4.4 ; référence source §3.1.5).

#### 2.4.12 Sortie de la viscosité ou anormale à 8K/4K120 sur RK3588/RK3576 {#2412-flicker-or-abnormal-output-at-8k4k120-on-rk3588rk3576}

(1) Vérifiez le câble HDMI. La source nécessite un câble HDMI 2.1 pour les modes HDMI 2.1.

(2) Fournir des schémas HDMI et des dessins de PCB au support matériel Rockchip pour examen.

(3) Organisez des tests SI avec un laboratoire externe ou demandez des tests au laboratoire de matériel Rockchip via le contact commercial.

#### 2.4.13 Remplir une demande de certification HDMI {#2413-completing-an-hdmi-certification-application}

Les organismes de certification HDMI fournissent normalement un formulaire de demande, généralement un classeur Excel.

Inspectez d’abord les onglets de la feuille de calcul en bas, par exemple :

![Chiffre technique de la source chinoise, p. 48](/docs/rockchip-hdmi/assets/cn-p48-1.webp)

Chaque fonction HDMI nécessite des informations dans sa feuille respective. Les fonctions non prises en charge n'ont pas besoin de remplir leurs feuilles. Les feuilles communes sont les suivantes:

Généralement obligatoire et contient des informations de base sur l'appareil : le compte d'entrée/sortie HDMI et le support HDCP/CEC. Ces réponses déterminent quelles feuilles sont nécessaires. Par exemple, HDMI_input_count=0 signifie qu'aucune entrée HDMI n'est nécessaire, donc Sink CDF est inutile.

![Chiffre technique de la source chinoise, p. 49](/docs/rockchip-hdmi/assets/cn-p49-1.webp)

La source CDF est requise pour les appareils dotés de sorties HDMI, dont le décompte est saisi dans Général. Il demande généralement les résolutions de sortie, les formats de couleurs et les fonctionnalités associées pris en charge.

![Chiffre technique de la source chinoise, p. 49](/docs/rockchip-hdmi/assets/cn-p49-2.webp)

Sink CDF est requis pour les appareils dotés d’entrées HDMI. Il demande normalement les résolutions d'entrée, les formats de couleurs et les informations EDID pris en charge.

Le répéteur CDF est requis si l'appareil agit comme un répéteur HDMI. La source note que les solutions Rockchip n'utilisent généralement pas cette forme de produit.

Chaque feuille contient habituellement plusieurs tableaux, complétés comme des tableaux Excel ordinaires. Exemple : la table vidéo dans Source CDF :

![Chiffre technique de la source chinoise, p. 50](/docs/rockchip-hdmi/assets/cn-p50-1.webp)

Complétez chaque champ selon le périphérique réel. Pour Source_HDMI_YCbCr ci-dessus, les colonnes identifient le champ, sa description, les valeurs autorisées et la réponse du candidat. Il demande si HDMI peut sortir YCbCr. Sélectionnez Y si supporté, sinon N.

Le formulaire contient trop de champs pour être décrit individuellement ici. Posez des questions sur des champs spécifiques dans le tracker Redmine du fournisseur.

{% endraw %}
