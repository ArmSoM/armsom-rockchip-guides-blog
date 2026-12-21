---
title: 'Guide complet du port d''affichage de puces de roche: RK3576 MST, RK3588 SST et débogage'
description: Arborescence complète des périphériques DP, SST/MST, Type-C, HPD, panneau, HDR/HDCP, source d'horloge, état DP et référence de bande passante.
translation_key: 040-rockchip-displayport
slug: 040-rockchip-displayport
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- RK3576
- RK3588
- DisplayPort
- MST
- SST
- Type-C
keywords: ArmSoM Rockchip RK3576 RK3588 DisplayPort DP MST SST
excerpt: Arborescence complète des périphériques DP, SST/MST, Type-C, HPD, panneau, HDR/HDCP, source d'horloge, état DP et référence de bande passante.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide complet du port d'affichage de puces de roche: RK3576 MST, RK3588 SST et débogage

Il s'agit d'une référence de plateforme Rockchip. La portée du produit source est RK3576 / Linux Kernel 6.1 et RK3588 / Linux Kernel 5.10 ou 6.1. Pour un projet ArmSoM, vérifiez chaque carte SoC, interfaces DP/Type-C exposées, contrôleur PD, câblage PHY, correctifs SDK/BSP et configuration du noyau. Cela ne signifie pas que chaque carte ArmSoM supporte chaque mode décrit. Aucun test matériel ArmSoM n'a été effectué; les journaux, les photos d'affichage et les valeurs de performance sont des exemples de source ou des énoncés de capacité.

Sources : le guide chinois Rockchip DisplayPort (couverture V1.3.0, table de révision V1.3.3) et anglais V1.2.1. Comme explicitement approuvé, le nouvel organisme chinois constitue la référence commune. En particulier, les sections détaillées sur les nœuds/configuration SST/MST §2.1–2.4, la source dclk §2.9 et le statut DP §3.10 sont traduites de la nouvelle source chinoise, non présentée comme existant dans l'ancienne édition anglaise. Le chinois utilise ses 17 figures originales ; L'anglais et le russe utilisent les 17 originaux PDF anglais correspondants. Aucun chiffre autonome supplémentaire n’a été trouvé pour les nouvelles explications. Le code et les commandes suivent la source chinoise la plus récente, les commentaires originaux étant conservés.

[Notes éditoriales](/docs/rockchip-displayport/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. Introduction au port d'affichage Rockchip {#1-introduction-to-rockchip-displayport}

### 1.1 Caractéristiques {#11-features}

Les fonctionnalités des interfaces PD Rockchip RK3576 et RK3588 sont énumérées ci-dessous :

| Fonction | RK3576 | RK3588 |
| --- | --- | --- |
| Version | 1.4a | 1.4a |
| SST | Pris en charge | Pris en charge |
| MST | Pris en charge | Non pris en charge |
| DSC | Non pris en charge | Non pris en charge |
| Résolution maximale | 4K à 120 Hz | 8K à 30 Hz |
| Voies du lien principal | 1/2/4 voies | 1/2/4 voies |
| Tarif du lien principal | 8,1/5,4/2,7/1.62 Gbps/voie | 8,1/5,4/2,7/1.62 Gbps/voie |
| AUX_CH | 1 M | 1 M |
| Format couleur | RGB/YUV444/YUV422/YUV420 | RGB/YUV444/YUV422/YUV420 |
| Profondeur de couleur | 8/10 bits (6 bits uniquement pour RVB) | 8/10 bits (6 bits uniquement pour RVB) |
| Afficher le mode partagé | Pris en charge | Pris en charge |
| HDCP | HDCP2.2/HDCP1.3 | HDCP2.2/HDCP1.3 |
| Prise en charge de type C | Mode alternatif DP | Mode alternatif DP |
| I2S | Pris en charge | Pris en charge |
| SPDIF | Pris en charge | Pris en charge |
| HDR | Pris en charge | Pris en charge |
| DP double mode (DP++) | Non pris en charge | Non pris en charge |

Remarque :

1. La source indique que RK3576 et RK3528 sont rétrocompatibles avec DP1.2.

RK3576 n'a qu'une interface DP physique, mais accepte en interne trois flux d'affichage en mode MST. Ces derniers sont appelés Stream-0, Stream-1 et Stream-2 pour les distinguer des interfaces physiques. Les capacités maximales de chaque flux sont les suivantes:

| Canal de flux DP | Largeur maximale | Hauteur maximale | Horloge maximale des pixels |
| --- | --- | --- | --- |
| Flux-0 | 4096 | 4096 | 1188MHz |
| Flux-1 | 2560 | 2560 | 300MHz |
| Flux-2 | 1920 | 1920 | 150MHz |

### 1.2 Connexions entre DP et VOP {#12-connections-between-dp-and-vop}

RK3576 dispose de trois ports vidéo VOP et d'un contrôleur DP. En mode MST, le contrôleur DP peut recevoir jusqu'à trois flux d'affichage de VOP. Chaque Stream-0/1/2 peut recevoir des données de Video Port0/1/2. Le mode SST utilise seulement Stream-0; le mode MST peut utiliser Stream-0/1/2.

![Connexions VOP et DP de RK3576](/docs/rockchip-displayport/assets/en-p6-1.webp)

RK3588 dispose de quatre ports vidéo VOP et de deux contrôleurs DP. Seul le port vidéo 0/1/2 peut être placé sur DP0/1, comme indiqué ci-dessous.

![Connexions VOP et double-DP RK3588](/docs/rockchip-displayport/assets/en-p7-1.webp)

Les deux interfaces RK3588 DP ne prennent pas en charge MST et n'acceptent que Stream-0 en interne. Sur les plateformes sans MST, un port vidéo sort donc par défaut vers le Stream-0 de l'interface DP.

### 1.3 Sortie DP {#13-dp-output}

Selon l'application, la sortie DP peut utiliser un connecteur Type-C, un connecteur DP standard ou une autre puce pont/convertisseur.

![Options d'interface sortie DP](/docs/rockchip-displayport/assets/en-p8-1.webp)

En mode MST RK3576 peut connecter jusqu'à trois moniteurs, en utilisant une chaîne de moniteurs MST :

![Chaîne de surveillance MST](/docs/rockchip-displayport/assets/en-p8-2.webp)

Seul le dernier moniteur de la connexion en série peut être un moniteur SST ; tous les moniteurs précédents doivent prendre en charge MST.

Vous pouvez également vous connecter via un HUB MST :

![Connexions MST HUB](/docs/rockchip-displayport/assets/en-p9-1.webp)

Lorsqu'un HUB MST est utilisé, les moniteurs DP connectés peuvent être des moniteurs SST ou MST.

### 1.4 Chemins du code source {#14-source-code-paths}

Code du pilote U-Boot :

```text
drivers/video/drm/dw-dp.c
drivers/phy/phy-rockchip-usbdp.c
```

Code du pilote du noyau :

```text
drivers/gpu/drm/rockchip/dw-dp.c
drivers/phy/rockchip/phy-rockchip-usbdp.c
```

Configuration de référence de RK3576 DTS:

```text
arch/arm64/boot/dts/rockchip/rk3576-evb1.dtsi
arch/arm64/boot/dts/rockchip/rk3576-test2.dtsi
```

Configuration de référence de RK3588 DTS:

```text
arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
arch/arm64/boot/dts/rockchip/rk3588-evb2-lp4.dtsi

arch/arm64/boot/dts/rockchip/rk3588-evb3-lp5.dtsi
arch/arm64/boot/dts/rockchip/rk3588-nvr-demo.dtsi
```

### 1.5 Chargement du pilote {#15-driver-loading}

Le journal suivant indique si le chargement du pilote est terminé :

```text
RK3576:
 [1.991964] rockchip-drm display-subsystem: bound 27e40000.dp (ops 0xffffffc0094a1570) //DP
驱动加载完成

RK3588:
 [2.472282] rockchip-drm display-subsystem: bound fde50000.dp (ops dw_dp_component_ops)
//DP0 驱动加载完成
 [2.472319] rockchip-drm display-subsystem: bound fde60000.dp (ops dw_dp_component_ops)
//DP1 驱动加载完成
```

## 2. Configuration fonctionnelle {#2-functional-configuration}

La structure de base des nœuds DTS diffère entre les plates-formes DP prenant en charge MST et les plates-formes prenant en charge uniquement SST.

### 2.1 Configuration du nœud SST {#21-sst-node-configuration}

Sur les plateformes SST comme RK3588, un contrôleur DP ne prend en charge qu'une seule sortie DP. Un seul nœud d'enfant de ports suffit pour décrire les chemins d'affichage disponibles pour cette sortie:

```text
dp0: dp@fde50000 {
   compatible = "rockchip,rk3588-dp";

   ...

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;
         dp0_in_vp0: endpoint@0 {
           reg = <0>;

           remote-endpoint = <&vp0_out_dp0>;
           status = "disabled";
         };

         dp0_in_vp1: endpoint@1 {
           reg = <1>;
           remote-endpoint = <&vp1_out_dp0>;
           status = "disabled";
         };

         dp0_in_vp2: endpoint@2 {
           reg = <2>;

           remote-endpoint = <&vp2_out_dp0>;
           status = "disabled";
         };
      };
   ...
   };
};
```

### 2.2 Configuration du nœud MST {#22-mst-node-configuration}

Sur les plateformes compatibles MST comme RK3576, un contrôleur DP prend en charge trois flux d'affichage. Un seul nœud de ports ne peut décrire les chemins de plusieurs canaux DP, de sorte que plusieurs nœuds enfants sont nécessaires:

```text
dp: dp@27e40000 {
   compatible = "rockchip,rk3576-dp";

   ...
   dp0: dp0 {
      status = "disabled";

      ports {
         #address-cells = <1>;
         #size-cells = <0>;

         port@0 {
           reg = <0>;
           #address-cells = <1>;
           #size-cells = <0>;


           dp0_in_vp0: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&vp0_out_dp0>;
              status = "disabled";
           };

           dp0_in_vp1: endpoint@1 {
              reg = <1>;
            remote-endpoint = <&vp1_out_dp0>;
            status = "disabled";
         };


         dp0_in_vp2: endpoint@2 {
            reg = <2>;
            remote-endpoint = <&vp2_out_dp0>;
            status = "disabled";
         };
      };
   };
};

dp1: dp1 {
   status = "disabled";


   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         #address-cells = <1>;
         #size-cells = <0>;

         dp1_in_vp0: endpoint@0 {
            reg = <0>;
            remote-endpoint = <&vp0_out_dp1>;

            status = "disabled";
         };

         dp1_in_vp1: endpoint@1 {
            reg = <1>;
            remote-endpoint = <&vp1_out_dp1>;
            status = "disabled";
         };

         dp1_in_vp2: endpoint@2 {
            reg = <2>;
            remote-endpoint = <&vp2_out_dp1>;

            status = "disabled";
         };
      };
   };
};

dp2: dp2 {
   status = "disabled";

   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
           reg = <0>;
           #address-cells = <1>;
           #size-cells = <0>;


           dp2_in_vp0: endpoint@0 {
              reg = <0>;
              remote-endpoint = <&vp0_out_dp2>;
              status = "disabled";
           };

           dp2_in_vp1: endpoint@1 {
              reg = <1>;
              remote-endpoint = <&vp1_out_dp2>;
              status = "disabled";
           };


           dp2_in_vp2: endpoint@2 {
              reg = <2>;
              remote-endpoint = <&vp2_out_dp2>;
              status = "disabled";
           };
         };
      };
   };
};
```

Les nœuds enfants dp0/1/2 décrivent respectivement les chemins d'affichage pris en charge par Stream-0/1/2.

Par rapport à la configuration DTS uniquement SST, une plate-forme MST dispose d'un niveau supplémentaire de nœuds enfants de canal DP.

### 2.3 Activation de DP {#23-enabling-dp}

DP et USB3.0 partagent un PHY. La configuration de la voie PHY dépend du type de sortie C ou non C.

#### 2.3.1 Mode DP Alt (Type-C) {#231-dp-alt-mode-type-c}

Le mode Alt DisplayPort communique avec le moniteur via la machine d'état PD (Power Delivery) pour cartographier les voies et transmettre les informations HPD. Le diagramme suivant montre l'entrée en mode DP via PD et le transfert des informations HPD avec les commandes d'attention.

![Entrée de la DP dans le mode Alt DP et la notification HPD](/docs/rockchip-displayport/assets/en-p14-1.webp)

2.3.1.1 Configuration du contrôleur SST

Pour les plateformes SST comme RK3588 :

```text
&dp0 {
   status = "okay";
};


&dp0_in_vp2 {
   status = "okay";
};
```

Cet exemple permet DP0 et le lie au port vidéo VOP2. Il ne s'agit que d'une configuration de référence. Dans un design réel, activez DP0 ou DP1 au besoin et liez-le au port vidéo requis (0/1/2).

2.3.1.2 Configuration du contrôleur MST

Pour les plateformes compatibles avec MST telles que RK3576:

```text
&dp {
   status = "okay";
};


&dp0 {
   status = "okay";
};

&dp0_in_vp2 {
   status = "okay";
};
```

Une plate-forme compatible MST doit activer le nœud du périphérique DP, le canal de flux DP souhaité et le port vidéo VOP lié à ce canal. Cet exemple active Stream-0 et le lie au port vidéo VOP2.

Sur les plates-formes compatibles MST, le mode SST utilise toujours DP Stream-0. Par conséquent, dp0 doit être activé ; configurez dp1 et dp2 en fonction de l'utilisation réelle.

2.3.1.3 Configuration physique

La configuration PHY est la même pour les plates-formes avec et sans MST. L'exemple suivant utilise le code phy0 usbdp RK3588 :

```text
&usbdp_phy0 {
   status = "okay";

   orientation-switch;
   /* DP related config */
   svid = <0xff01>;
   sbu1-dc-gpios = <&gpio4 RK_PA6 GPIO_ACTIVE_HIGH>;
   sbu2-dc-gpios = <&gpio4 RK_PA7 GPIO_ACTIVE_HIGH>;
   /* DP related config */

   port {
      #address-cells = <1>;
      #size-cells = <0>;
      usbdp_phy0_orientation_switch: endpoint@0 {
         reg = <0>;
         remote-endpoint = <&usbc0_orien_sw>;

      };

      /* DP related config */
      usbdp_phy0_dp_altmode_mux: endpoint@1 {
         reg = <1>;
         remote-endpoint = <&dp_altmode_mux>;
      };
      /* DP related config */
   };
};
```

`sbu1-dc-gpios` et `sbu2-dc-gpios` :

Les SBU1 et SBU2 de type C sont multiplexés avec DP AUX_CH. En orientation normale, AUX_CH_P utilise SBU1 et AUX_CH_N utilise SBU2 (la source épelle ce SUB2). En orientation inverse, AUX_CH_P utilise SBU2 et AUX_CH_N utilise SBU1. DP nécessite que AUX_CH_P soit tiré vers le bas et AUX_CH_N vers le haut. Le mappage change avec l'orientation du connecteur. Rockchip utilise deux GPIO pour contrôler les états pull-up/pull-down de SBU1 et SBU2 : sbu1-dc-gpios et sbu2-dc-gpios dans DTS. Configurez ces GPIO selon le schéma, tel que TYPEC0_SBU1_DC et TYPEC0_SBU2_DC indiqué ci-dessous. Le pilote PHY ajuste leurs niveaux de sortie pour correspondre à l'orientation actuelle.

![Circuit de traction et de traction SBU1/SBU2](/docs/rockchip-displayport/assets/en-p16-1.webp)

`svid`:

Pour DP, la valeur fixe est 0xff01.

2.3.1.4 Configuration du contrôleur PD

Type-C configure les voies et l'état HPD par la détection CC et la négociation PD. Configurez également le contrôleur PD :

```text
&i2c2 {
   status = "okay";


   usbc0: fusb302@22 {
      compatible = "fcs,fusb302";
      reg = <0x22>;
interrupt-parent = <&gpio3>;
interrupts = <RK_PB4 IRQ_TYPE_LEVEL_LOW>;
pinctrl-names = "default";

pinctrl-0 = <&usbc0_int>;
vbus-supply = <&vbus5v0_typec>;
status = "okay";

ports {
   #address-cells = <1>;
   #size-cells = <0>;

   port@0 {
      reg = <0>;
      usbc0_role_sw: endpoint@0 {
         remote-endpoint = <&dwc3_0_role_switch>;

      };
   };
};

usb_con: connector {
   compatible = "usb-c-connector";
   label = "USB-C";
   data-role = "dual";
   power-role = "dual";
   try-power-role = "sink";
   op-sink-microwatt = <1000000>;
   sink-pdos =
      <PDO_FIXED(5000, 1000, PDO_FIXED_USB_COMM)>;

   source-pdos =
      <PDO_FIXED(5000, 3000, PDO_FIXED_USB_COMM)>;

   /* DP related config */
   altmodes {
      #address-cells = <1>;
      #size-cells = <0>;

      altmode@0 {
         reg = <0>;
         svid = <0xff01>;
         vdo = <0xffffffff>;

      };
   };
   /* DP related config */

   ports {
      #address-cells = <1>;
      #size-cells = <0>;

      port@0 {
         reg = <0>;
         usbc0_orien_sw: endpoint {
            remote-endpoint = <&usbdp_phy0_orientation_switch>;
         };
           };

           /* DP related config */

           port@1 {
              reg = <1>;
              dp_altmode_mux: endpoint {
                 remote-endpoint = <&usbdp_phy0_dp_altmode_mux>;
              };
           };
           /* DP related config */
         };
      };
   };
};
```

En altmode@0, svid est fixé à 0xff01 et vdo à 0xffffffff.

La source répertorie fusb302 et hub311 comme puces PD prises en charge. Leurs pilotes sont respectivement /drivers/usb/typec/tcpm/fusb302.c et /drivers/usb/typec/tcpm/tcpci_husb311.c.

#### 2.3.2 Mode DP hérité {#232-dp-legacy-mode}

Pour les sorties non-Type-C, que ce soit via un connecteur DP standard ou un autre convertisseur, la procédure de configuration est essentiellement la même et nécessite une broche HPD. Utilisez soit la broche DP_HPD dédiée avec sa configuration IOMUX soit un GPIO ordinaire pour la détection.

2.3.2.1 Configuration HPD en mode SST

Pour les plateformes sans MST telles que RK3588, configurer la broche DP_HPD dédiée comme suit:

```text
&dp1 {
   pinctrl-0 = <&dp1m2_pins>;
   pinctrl-names = "default";

   status = "okay";
};

&dp1_in_vp2 {
   status = "okay";
};
```

Pour utiliser un GPIO ordinaire pour la détection HPD :

```text
&dp1 {
   pinctrl-names = "default";

   pinctrl-0 = <&dp1_hpd>;
   hpd-gpios = <&gpio1 RK_PB5 GPIO_ACTIVE_HIGH>;
   status = "okay";
};
&dp1_in_vp2 {
   status = "okay";
};


&pinctrl {
   dp {
      dp1_hpd: dp1-hpd {
         rockchip,pins = <1 RK_PB5 RK_FUNC_GPIO &pcfg_pull_down>;
      };
   };
};
```

2.3.2.2 Configuration du HPD en mode MST

Pour les plateformes compatibles avec MST telles que RK3576, configurer la broche DP_HPD dédiée comme suit:

```text
&dp {
   pinctrl-0 = <&dp1m2_pins>;
   pinctrl-names = "default";

   status = "okay";
};

&dp0 {
   status = "okay";
};

&dp0_in_vp2 {
   status = "okay";
};
```

Pour utiliser un GPIO ordinaire pour la détection HPD :

```text
&dp {
   pinctrl-names = "default";
   pinctrl-0 = <&dp_hpd>;

   hpd-gpios = <&gpio1 RK_PB5 GPIO_ACTIVE_HIGH>;
   status = "okay";
};

&dp0 {
   status = "okay";
};

&dp0_in_vp2 {
   status = "okay";
};


&pinctrl {
   dp {
      dp_hpd: dp-hpd {
         rockchip,pins = <1 RK_PB5 RK_FUNC_GPIO &pcfg_pull_down>;
      };
   };
};
```

Dans les deux configurations, HPD appartient à l'ensemble de l'interface DP et est configuré sur le nœud de l'appareil.

2.3.2.3 Configuration physique

DP et USB 3.0 partagent un PHY. Avec une sortie DP non-Type-C, DTS doit spécifier quelles voies PHY sont attribuées à DP et leur ordre. DP peut utiliser deux ou quatre voies PHY.

Les numéros de voie physique PHY correspondent aux broches comme suit :

| Nom de la broche | SSRX1 | SSTX1 | SSRX2 | SSTX2 |
| --- | --- | --- | --- | --- |
| Voie PHY | 0 | 1 | 2 | 3 |

Pour quatre voies DP, utilisez la propriété DTS suivante :

```text
rockchip,dp-lane-mux = <x x x x>；
```

Pour deux voies DP, utilisez :

```text
rockchip,dp-lane-mux = <x x>；
```

L'index désigne la voie DP et la valeur désigne la voie PHY.

Pour les matériels à deux ou quatre voies, la conception utilise normalement OPTION1 ou OPTION2 ci-dessous.

![Cartographie de la voie de PHY OPTION1/OPTION2](/docs/rockchip-displayport/assets/en-p20-1.webp)

Transcription modifiable du tableau de mappage des broches ci-dessus :

| Nom de la broche | Fonction Type-C | DP x4 Voie OPTION1 | DP x4 Voie OPTION2 | USB30 HOST + DP x2 Lane OPTION1 | USB30 HOST + DP x2 Lane OPTION2 |
| --- | --- | --- | --- | --- | --- |
| TYPEC0_SBU1/DP0_AUXP | TYPEC0_SBU1 | DP0_AUXP | DP0_AUXP | DP0_AUXP | DP0_AUXP |
| TYPEC0_SBU2/DP0_AUXN | TYPEC0_SBU2 | DP0_AUXN | DP0_AUXN | DP0_AUXN | DP0_AUXN |
| TYPEC0_SSRX1P/DP0_TX0P | TYPEC0_SSRX1P | DP0_TX0P | DP0_TX2P | TYPEC0_SSRX1P | DP0_TX0P |
| TYPEC0_SSRX1N/DP0_TX0N | TYPEC0_SSRX1N | DP0_TX0N | DP0_TX2N | TYPEC0_SSRX1N | DP0_TX0N |
| TYPEC0_SSTX1P/DP0_TX1P | TYPEC0_SSTX1P | DP0_TX1P | DP0_TX3P | TYPEC0_SSTX1P | DP0_TX1P |
| TYPEC0_SSTX1N/DP0_TX1N | TYPEC0_SSTX1N | DP0_TX1N | DP0_TX3N | TYPEC0_SSTX1N | DP0_TX1N |
| TYPEC0_SSRX2P/DP0_TX2P | TYPEC0_SSRX2P | DP0_TX2P | DP0_TX0P | DP0_TX2P | TYPEC0_SSRX2P |
| TYPEC0_SSRX2N/DP0_TX2N | TYPEC0_SSRX2N | DP0_TX2N | DP0_TX0N | DP0_TX2N | TYPEC0_SSRX2N |
| TYPEC0_SSTX2P/DP0_TX3P | TYPEC0_SSTX2P | DP0_TX3P | DP0_TX1P | DP0_TX3P | TYPEC0_SSTX2P |
| TYPEC0_SSTX2N/DP0_TX3N | TYPEC0_SSTX2N | DP0_TX3N | DP0_TX1N | DP0_TX3N | TYPEC0_SSTX2N |
| TYPEC0_USB20_OTG_DP | TYPEC0_USB20_OTG_DP |  |  | TYPEC0_USB20_OTG_DP | TYPEC0_USB20_OTG_DP |
| TYPEC0_USB20_OTG_DM | TYPEC0_USB20_OTG_DM |  |  | TYPEC0_USB20_OTG_DM | TYPEC0_USB20_OTG_DM |

PDD à quatre voies, cartographie OPTION1 :

| Voie DP | Voie PHY | Nom de la broche |
| --- | --- | --- |
| 0 | 0 | SSRX1 |
| 1 | 1 | SSTX1 |
| 2 | 2 | SSRX2 |
| 3 | 3 | SSTX2 |

La voie DP désigne le numéro de la voie DP.

Configuration DTS :

```text
&usbdp_phy1 {
   rockchip,dp-lane-mux = <0 1 2 3>;
   status = "okay";

};
```

PDD à quatre voies, cartographie OPTION2 :

| Voie DP | Voie PHY | Nom de la broche |
| --- | --- | --- |
| 0 | 2 | SSRX2 |
| 1 | 3 | SSTX2 |
| 2 | 0 | SSRX1 |
| 3 | 1 | SSTX1 |

La voie DP désigne le numéro de la voie DP.

Configuration DTS :

```text
&usbdp_phy1 {
   rockchip,dp-lane-mux = <2 3 0 1>;
   status = "okay";

};
```

DP à deux voies, cartographie OPTION1 :

| Voie DP | Voie PHY | Nom de la broche |
| --- | --- | --- |
| 0 | 2 | SSRX2 |
| 1 | 3 | SSTX2 |

Configuration DP à deux voies :

```text
&usbdp_phy1 {
   rockchip,dp-lane-mux = <2 3>;
   status = "okay";

};
```

DP à deux voies, cartographie OPTION2 :

| Voie DP | Voie PHY | Nom de la broche |
| --- | --- | --- |
| 0 | 0 | SSRX1 |
| 1 | 1 | SSTX1 |

Configuration DP à deux voies :

```text
&usbdp_phy1 {
   rockchip,dp-lane-mux = <0 1>;
   status = "okay";

};
```

### 2.4 Connexion d'un panneau à DP {#24-connecting-a-panel-to-dp}

Lorsque DP se connecte à un panneau eDP, les fonctionnalités spécifiques de eDP telles que PSR, Multi-SST et ALPM ne sont pas prises en charge. Utilisez la configuration du panneau suivante comme référence et adaptez-le au matériel réel.

#### 2.4.1 Configuration du panneau en mode SST {#241-panel-configuration-in-sst-mode}

Configuration pour les plateformes SST comme RK3588 :

```text
/ {
   ...
   panel-edp {

      compatible = "simple-panel";
      backlight = <&backlight>;
      power-supply = <&vcc3v3_lcd_edp>;
      prepare-delay-ms = <120>;
      enable-delay-ms = <120>;
      unprepare-delay-ms = <120>;
      disable-delay-ms = <120>;
      width-mm = <120>;
      height-mm = <160>;

      panel-timing {
         clock-frequency = <200000000>;
         hactive = <1536>;

         vactive = <2048>;
         hfront-porch = <12>;
         hsync-len = <16>;
         hback-porch = <48>;
         vfront-porch = <8>;
         vsync-len = <4>;
         vback-porch = <8>;
         hsync-active = <0>;
         vsync-active = <0>;
         de-active = <0>;
         pixelclk-active = <0>;
      };


      port {
         panel_in_edp: endpoint {
           remote-endpoint = <&dp0_out>;
         };
      };
   };
   ...

};

&dp0 {
   force-hpd;
   status = "okay";
};

&dp0_in_vp2 {
   status = "okay";
};

&dp0_out {

   remote-endpoint = <&panel_in_edp>;
};

&usbdp_phy0 {
   rockchip,dp-lane-mux = <0 1 2 3>;
   status = "okay";
};
```

#### 2.4.2 Configuration du panneau sur les plates-formes compatibles MST {#242-panel-configuration-on-mst-capable-platforms}

Configuration de référence pour les plateformes compatibles avec MST telles que RK3576:

```text
/ {
   ...

   panel-edp {
      compatible = "simple-panel";
      backlight = <&backlight>;
      power-supply = <&vcc3v3_lcd_edp>;
      prepare-delay-ms = <120>;
      enable-delay-ms = <120>;
      unprepare-delay-ms = <120>;
      disable-delay-ms = <120>;
      width-mm = <120>;
      height-mm = <160>;

      panel-timing {
         clock-frequency = <200000000>;

         hactive = <1536>;
         vactive = <2048>;
         hfront-porch = <12>;
         hsync-len = <16>;
         hback-porch = <48>;
         vfront-porch = <8>;
         vsync-len = <4>;
         vback-porch = <8>;
         hsync-active = <0>;
         vsync-active = <0>;
         de-active = <0>;
         pixelclk-active = <0>;

      };

      port {
         panel_in_edp: endpoint {
           remote-endpoint = <&dp0_out_panel>;
         };
      };
   };
   ...
};

&dp {

   force-hpd;
   status = "okay";
};

&dp0 {
   status = "okay";

   ports {
      port@1 {
         reg = <1>;

         dp0_out_panel: endpoint {
           remote-endpoint = <&panel_in_edp>;

         };
      };
   };
};

&dp0_in_vp2 {
   status = "okay";
};

&usbdp_phy {
   rockchip,dp-lane-mux = <0 1 2 3>;
   status = "okay";

};
```

Dans les configurations SST et MST, force-hpd décrit HPD pour l'ensemble de l'interface DP et appartient au nœud du périphérique. La configuration du chemin d'affichage est spécifique au flux DP ; Les plateformes MST doivent modifier le nœud enfant correspondant.

Sur les plates-formes compatibles MST, la connexion d'un panneau ne prend actuellement en charge que le mode SST. Par conséquent, le chemin d'affichage doit utiliser Stream-0, représenté par dp0.

La source décrit force-hpd sur dp0 comme faisant le pilote traiter le panneau eDP comme toujours connecté. Cette propriété est optionnelle : vérifier si le panneau expose HPD et si l'affirmation HPD et l'accès AUX ont des exigences de commande. Si l'accès AUX doit suivre l'affirmation HPD, ne pas configurer force-hpd : sinon, AUX peut être accédé avant que HPD soit élevé et échoue. Si une broche HPD est nécessaire, suivez la configuration DP Legacy Mode HPD ci-dessus (la référence de la section de la source « 1.2.1 » est vide).

panel-timing spécifie le timing pris en charge. Configurez-le si le panneau n'a pas d'EDID ou si le timing lu à partir de l'EDID est inexact. Sinon, le timing peut être obtenu directement à partir d'EDID.

Configurez le séquencement d'alimentation et le rétroéclairage en fonction de la conception du panneau et de la carte.

### Logo de démarrage 2.5 DP {#25-dp-boot-logo}

Avec le support boot-logo configuré, un moniteur attaché avant power-on peut afficher le logo pendant U-Boot. Sinon, l'image de l'application ne devient visible qu'après le démarrage du système. Ajouter la configuration suivante:

```text
&route_dp0 {
   status = "okay";

   connect = <&vp2_out_dp0>;
};
```

Ici, la propriété de connexion relie DP au port 2 VOP pendant U-Boot. La configuration DTSI doit donc permettre que l'obligation:

```text
&dp0_in_vp2 {
   status = "okay";
};
```

Remarques :

1. La source ne prend pas en charge un logo de démarrage DP sur Type-C.

2. Sur les plates-formes compatibles MST, le logo de démarrage est pris en charge uniquement en mode SST.

### 2.6 Mode divisé par connecteur DP {#26-dp-connector-split-mode}

En mode de partage de connecteurs, une image est divisée en moitiés égales gauche et droite, transmises par DP0 et DP1 respectivement. Dans ce diagramme DP0 est la moitié gauche et DP1 la moitié droite.

![Affichage du connecteur DP fractionné](/docs/rockchip-displayport/assets/en-p26-1.webp)

Configuration :

```text
&dp0 {
   split-mode;
   status = "okay";

};

&dp0_in_vp2 {
   status = "okay";
};

&dp1 {
   status = "okay";
};
```

Ajouter le mode fendue au nœud de la moitié gauche du DP et le lier au port vidéo de sortie. Dans cet exemple, DP0 est à gauche et DP1 à droite. Les deux interfaces DP sont traitées comme un seul connecteur. Il est connecté et affiche une image seulement lorsque DP0 et DP1 sont attachés; la déconnexion fait soit le connecteur combiné déconnecté et arrête la sortie. Les deux sorties PDD utilisent le même timing, de sorte que deux moniteurs identiques sont recommandés.

Le modetest de l'espace utilisateur ou le nœud d'état DRM (`cat /sys/kernel/debug/dri/0/state`) affiche un seul connecteur DP.

Pour afficher un logo U-Boot en mode fractionnement, par exemple avec DP0 comme moitié gauche, ajouter :

```text
&route_dp0 {
   split-mode;
   status = "okay";

   connect = <&vp2_out_dp0>;
};

&route_dp1 {
   status = "disabled";
}
```

RK3576 n'a qu'une seule interface DP et ne supporte pas cette forme de mode de partage de connecteurs. La source indique que la fonctionnalité spécifique à un mode fractionné de RK3576 sera documentée plus tard; contactez Rockchip si cette fonctionnalité est requise. Il s'agit d'un énoncé source, pas d'une garantie de support actuelle.

### 2.7 HDR {#27-hdr}

HDR est pris en charge par défaut en mode SST sans configuration de pilote. Le HDR en mode MST n'est pas pris en charge dans l'implémentation décrite dans la source.

### 2.8 HDCP {#28-hdcp}

Le pilote DP implémente HDCP via DRM. L'espace utilisateur doit appeler les interfaces DRM pour utiliser HDCP.

HDCP1.3 est supporté par le pilote DP par défaut sans configuration supplémentaire. Pour la programmation de clé HDCP, voir Rockchip_RK3588_Developer_Guide_HDCP_CN.

HDCP2.2 utilise un contrôleur HDCP2 séparé pour l'authentification. Pour activer ce contrôleur nécessite une configuration DTS.

Sur RK3588, DP0/DP1 se connecte à HDCP0 :

![RK3588 HDCP0 et DP0/DP1](/docs/rockchip-displayport/assets/en-p27-1.webp)

Activer ces nœuds pour DP HDCP2.2 :

```text
&hdcp0 {
   status = "okay";

};
```

Sur RK3576, DP se connecte à HDCP1 :

![RK3576 DP et HDCP1](/docs/rockchip-displayport/assets/en-p28-1.webp)

Activer ces nœuds pour DP HDCP2.2 :

```text
&hdcp1 {
   status = "okay";

};
```

Outre la configuration du pilote, HDCP2.2 nécessite de permettre l'application HDCP2.2 et de générer un micrologiciel pour le contrôleur HDCP. Voir Rockchip_RK3588_Developer_Guide_HDCP_CN.

### 2.9 Configuration des sources dclk {#29-dclk-source-configuration}

DisplayPort drive couramment des moniteurs qui prennent en charge plusieurs résolutions avec différentes horloges pixel. Pour fournir dclk précis au port vidéo VOP lié à chaque horloge pixel, la source dclk utilise normalement une PLL exclusivement disponible pour VOP, comme RK3588 V0PLL ou RK3576 VPLL. Si la GPLL par défaut est utilisée, les résolutions dont dclk ne peut pas être obtenu par division entière peuvent avoir des horloges inexactes et être filtrées.

#### 2.9.1 Source de la cclk RK3576 {#291-rk3576-dclk-source}

Sur RK3576, /arch/arm64/boot/dts/rockchip/rk3576-evb.dtsi définit par défaut la source de dclk de VP0 vers VPLL :

```text
&vp0 {
      assigned-clocks = <&cru DCLK_VP0_SRC>;

      assigned-clock-parents = <&cru PLL_VPLL>;
};
```

Si DP est lié à VP0, sa source de dclk est VPLL, ce qui permet la division de fréquence requise. Si DP doit utiliser un autre VP, par exemple VP1, utilisez cette configuration :

```text
&vp0 {
      /delete-property/ assigned-clocks;
      /delete-property/ assigned-clock-parents;

};

&vp1 {
      assigned-clocks = <&cru DCLK_VP1_SRC>;
      assigned-clock-parents = <&cru PLL_VPLL>;
};
```

Cela supprime la configuration de dclk-source de VP0 et l'ajoute à VP1.

#### 2.9.2 Source de la cclk RK3588 {#292-rk3588-dclk-source}

Sur RK3588, /arch/arm64/boot/dts/rockchip/rk3588s.dtsi définit par défaut la source de dclk de VP2 à V0PLL :

```text
vp2: port@2 {
......
      assigned-clocks = <&cru DCLK_VOP2_SRC>;

      assigned-clock-parents = <&cru PLL_V0PLL>;
};
```

Si DP est lié à VP2, sa source de dclk est V0PLL, ce qui permet la division de fréquence requise. Si DP doit utiliser un autre VP, par exemple VP1, utilisez :

```text
&vp2 {
      /delete-property/ assigned-clocks;
      /delete-property/ assigned-clock-parents;

};

&vp1 {
      assigned-clocks = <&cru DCLK_VP1_SRC>;
      assigned-clock-parents = <&cru PLL_V0PLL>;
};
```

RK3588 possède DP0 et DP1. Si les deux sont utilisés simultanément et liés à différents VPs, par exemple DP0 à VP0 et DP1 à VP1, seul un des VP0 et VP1 peut utiliser V0PLL comme source de dclk. Sinon, les configurations d'horloges VP interfèrent entre elles et causent des erreurs d'affichage.

## 3. Méthodes courantes de débogage {#3-common-debugging-methods}

### 3.1 Vérification de l'état du connecteur {#31-checking-connector-status}

Le répertoire /sys/class/drm répertorie les cartes enregistrées par le pilote. Dans la sortie suivante, card0-DP-1 et card0-DP-2 sont des périphériques d'affichage DP.

```text
rk3588_s:/ # ls /sys/class/drm/
card0    card0-DP-2 card0-HDMI-A-1 card0-Writeback-1 renderD128 version

card0-DP-1 card0-DSI-1 card0-HDMI-A-2 card1 renderD129
```

Par exemple, card0-DP-1 contient :

```text
rk3588_s:/ # ls /sys/class/drm/card0-DP-1/
device dpms edid enabled modes power status subsystem uevent
```

activé : vérifiez si l'interface est activée :

```text
rk3588_s:/ # cat /sys/class/drm/card0-DP-1/enabled
disabled
```

status : vérifiez l’état de la connexion :

```text
rk3588_s:/ # cat /sys/class/drm/card0-DP-1/status
disconnected
```

modes : listez les résolutions prises en charge par l'appareil :

```text
rk3588_s:/ # cat /sys/class/drm/card0-DP-1/modes
1440x900
1280x1024

1280x1024
1280x960
1152x864
1024x768
1024x768
832x624
800x600
800x600
640x480
640x480
720x400
```

edid : enregistrez l'EDID de l'appareil avec :

```text
rk3588_s:/ # cat /sys/class/drm/card0-DP-1/edid > /data/edid.bin
```

### 3.2 Forcer l'activation ou la désactivation de DP {#32-forcing-dp-on-or-off}

```text
#强制禁⽤ DP
rk3588_s:/ # echo off > /sys/class/drm/card0-DP-1/status
#强制使能 DP

rk3588_s:/ # echo on > /sys/class/drm/card0-DP-1/status
#恢复热插拔检测
rk3588_s:/ # echo detect > /sys/class/drm/card0-DP-1/status
```

### 3.3 Lecture et écriture de DPCD {#33-reading-and-writing-dpcd}

Le DPCD est accessible par AUX_CH. Le nœud de lecture/écriture est mis en œuvre dans:

```text
/drivers/gpu/drm/drm_dp_aux_dev.c
```

Avant d'utiliser cette fonction, vérifiez que l'option de build requise est activée :

```text
CONFIG_DRM_DP_AUX_CHARDEV=y
```

Lecture du DPCD :

```text
#if 后⾯为 aux 节点，当注册两个 DP 接⼝时，会有 /dev/drm_dp_aux0 和 /dev/drm_dp_aux1
#skip 值为起始的 DPCD 寄存器地址
#count 值为要读取的 DPCD 寄存器的数量

dd if=/dev/drm_dp_aux0 bs=1 skip=$((0x00200)) count=2 status=none | od -tx1
#如下为读取地址为  0x00200 开始的 2 个 DPCD 寄存器的内容
rk3588_s:/ # dd if=/dev/drm_dp_aux1 bs=1 skip=$((0x00200)) count=2 status=none | od -tx1
0000000 01 00
0000002
```

Écriture des registres DPCD :

```text
#echo 后为要写⼊的值, 如下为需要写⼊两个  16 进制的值，分别为 0x0a, 0x80
#of 后⾯为 aux 节点，当注册两个 DP 接⼝时，会有 /dev/drm_dp_aux0 和 /dev/drm_dp_aux1

#seek 后为起始的 DPCD 寄存器地址
#count 值为要写⼊的 DPCD 寄存器的数量
#如下指令为把  0x0a 和 0x80 两个值写⼊ 0x100 起始的两个 DPCD 寄存器处
echo -e -n "\x0a\x80" | dd of=/dev/drm_dp_aux0 bs=1 seek=$((0x100)) count=2 status=none
```

### 3.4 Débogage de type C {#34-type-c-debugging}

Le contrôleur PD détecte le type-C HPD; le flux logiciel est principalement géré par TCPM. Obtenir le journal de détection de l'EPTC comme suit :

```text
rk3588_s:/ # ls -l /sys/kernel/debug/usb/
total 0
-r--r--r-- 1 root root 0 1970-01-01 00:00 devices

drwxr-xr-x 18 root root 0 1970-01-01 00:00 fc000000.usb
drwxr-xr-x 2 root root 0 1970-01-01 00:00 fc400000.usb
-r--r--r-- 1 root root 0 1970-01-01 00:00 fusb302-2-0022
drwxr-xr-x 4 root root 0 1970-01-01 00:00 ohci
-r--r--r-- 1 root root 0 1970-01-01 00:00 tcpm-2-0022
drwxr-xr-x 2 root root 0 1970-01-01 00:00 usbmon
drwxr-xr-x 2 root root 0 2021-01-01 12:00 uvcvideo
drwxr-xr-x 3 root root 0 1970-01-01 00:00 xhci
```

Dans /sys/kernel/debug/usb/, fusb302-2-0022 est le noeud de contrôle PD et tcpm-2-0022 est le nœud TCPM. Lire le journal de l'EPTC avec :

```text
cat /sys/kernel/debug/usb/tcpm-2-0022
```

Dans tcpm-2-0022, 2 désigne le bus i2c et 0022 l'adresse i2c du contrôleur PD.

Lisez le journal du contrôleur PD avec :

```text
cat /sys/kernel/debug/usb/fusb302-2-0022
```

Dans fusb302-2-0022, 2 désigne le bus i2c et 0022 l'adresse du contrôleur PD. Ce nœud correspond à fusb302 ; d'autres contrôleurs ont des noms de nœuds différents.

Outre les journaux, des informations supplémentaires sont disponibles sous le nœud Type-C :

```text
console:/ # ls /sys/class/typec
port0 port0-partner
```

port0 représente l'interface Type-C côté SoC ; port0-partner est le répertoire du périphérique connecté via cette interface.

Orientation de la connexion de type C :

```text
cat /sys/class/typec/port0/orientation
reverse
```

Il peut y avoir plusieurs répertoires sous port0-partner. Le répertoire DP Alt Mode contient un sous-répertoire displayport et son svid est égal à 0xff01.

```text
ls -l /sys/class/typec/port0-partner/port0-partner.0/
total 0

-r--r--r-- 1 root root 4096 2022-04-14 14:50 active
-r--r--r-- 1 root root 4096 2022-04-14 14:50 description
drwxr-xr-x 2 root root 0 2022-04-14 14:50 displayport
lrwxrwxrwx 1 root root 0 2022-04-14 14:50 driver ->
../../../../../../../../../bus/typec/drivers/typec_displayport
-r--r--r-- 1 root root 4096 2022-04-14 14:50 mode
drwxr-xr-x 2 root root 0 2022-04-14 14:50 mode1
lrwxrwxrwx 1 root root 0 2022-04-14 14:50 port -> ../../port0.0
drwxr-xr-x 2 root root 0 2022-04-14 14:50 power
lrwxrwxrwx 1 root root 0 2022-04-14 14:50 subsystem ->

../../../../../../../../../bus/typec
-r--r--r-- 1 root root 4096 2022-04-14 14:50 svid
-rw-r--r-- 1 root root 4096 2022-04-14 14:50 uevent
-r--r--r-- 1 root root 4096 2022-04-14 14:50 vdo
```

```text
cat /sys/class/typec/port0-partner/port0-partner.0/svid
ff01
```

Lisez l'affectation actuelle des broches :

```text
cat /sys/class/typec/port0-partner/port0-partner.0/displayport/pin_assignment
C [D]
#当前连接的设备⽀出  C assignment 和 D assignment, ⽬前配置的是 D assignment
```

Ces procédures s'appliquent aux contrôleurs PD utilisant TCPM. Pour un contrôleur PD non basé sur TCPM, confirmez les informations sur les interfaces auprès de son fournisseur.

### 3.5 Lecture des registres DP {#35-reading-dp-registers}

RK3588 DP enregistre:

```text
#dp0 控制器
cat /sys/kernel/debug/regmap/fde50000.dp/registers
#usbdp phy0

cmn_reg0000 - cmn_reg015D:
io -4 -r -l 1400 0xfed88000
trsv_reg0200 - trsv_reg03C3:
io -4 -r -l 1808 0xfed88800
trsv_reg0400 - trsv_reg0435:
io -4 -r -l 212 0xfed89000
trsv_reg0600 - trsv_reg07C3:
io -4 -r -l 1808 0xfed89800
trsv_reg0800 - trsv_reg0835:
io -4 -r -l 212 0xfed8A000
#dp1 控制器
cat /sys/kernel/debug/regmap/fde60000.dp/registers
#usbdp phy1

cmn_reg0000 - cmn_reg015D:
io -4 -r -l 1400 0xfed98000
trsv_reg0200 - trsv_reg03C3:
io -4 -r -l 1808 0xfed98800
trsv_reg0400 - trsv_reg0435:
io -4 -r -l 212 0xfed99000
trsv_reg0600 - trsv_reg07C3:
io -4 -r -l 1808 0xfed99800
trsv_reg0800 - trsv_reg0835:
io -4 -r -l 212 0xfed9A000
# vo0_grf
cat /sys/kernel/debug/regmap/dummy-syscon@fd5a6000/registers
```

RK3576 DP enregistre:

```text
#dp 控制器
cat /sys/kernel/debug/regmap/27e40000.dp/registers
#usbdp phy

cmn_reg0000 - cmn_reg015D:
io -4 -r -l 1400 0x2b018000
trsv_reg0200 - trsv_reg03C3:
io -4 -r -l 1808 0x2b018800
trsv_reg0400 - trsv_reg0435:
io -4 -r -l 212 0x2b019000
trsv_reg0600 - trsv_reg07C3:
io -4 -r -l 1808 0x2b019800
trsv_reg0800 - trsv_reg0835:
io -4 -r -l 212 0x2b01a000
# vo1_grf
cat /sys/kernel/debug/regmap/dummy-syscon@0x0000000026036000/registers
```

Les registres PHY ne peuvent être vidés que lorsqu'un moniteur DP est connecté et s'affiche normalement.

### 3.6 Vérification de l'état du VOP {#36-checking-vop-status}

Interrogez le statut VOP avec :

```text
cat /sys/kernel/debug/dri/0/summary
```

Le statut VOP résultant est indiqué ci-dessous :

![Exemple de statut VOP source](/docs/rockchip-displayport/assets/en-p33-1.webp)

Port vidéo : état actuel du port vidéo.

Connecteur : l'interface de sortie actuellement connectée au port vidéo.

Mode d'affichage : le timing de sortie actuel du port vidéo.

Clusterx-winx (Esmartx-winx) : informations sur les couches.

Dans le noyau 6.1 et versions ultérieures, le résultat est :

```text
root@linaro-alip:/# cat /sys/kernel/debug/dri/0/summary
Video Port0: ACTIVE

   Connector:DP-2 Encoder: DP-MST 0
      bus_format[100a]: RGB888_1X24
      overlay_mode[0] output_mode[f] SDR[0] color-encoding[BT.709] color-range[Limited]
   Display mode: 1280x720p60
      clk[74250] real_clk[74250] type[0] flag[5]
      H: 1280 1390 1430 1650
      V: 720 725 730 750
   Esmart0-win0: ACTIVE
      win_id: 0
      format: XR24 little-endian (0x34325258) pixel_blend_mode[0] glb_alpha[0xff]
      color: SDR[0] color-encoding[BT.601] color-range[Limited]
      rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
      csc: y2r[0] r2y[0] csc mode[0]

      zpos: 0
      src: pos[0, 0] rect[1280 x 720]
      dst: pos[0, 0] rect[1280 x 720]
      buf[0]: addr: 0x0000000001017000 pitch: 5120 offset: 0
Video Port1: ACTIVE
   Connector:DP-5 Encoder: DP-MST 1
      bus_format[100a]: RGB888_1X24
      overlay_mode[0] output_mode[f] SDR[0] color-encoding[BT.709] color-range[Limited]
   Display mode: 1280x720p60
      clk[74250] real_clk[74250] type[0] flag[5]
      H: 1280 1390 1430 1650
      V: 720 725 730 750

   Esmart1-win0: ACTIVE
      win_id: 1
      format: XR24 little-endian (0x34325258) pixel_blend_mode[0] glb_alpha[0xff]
      color: SDR[0] color-encoding[BT.601] color-range[Limited]
      rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
      csc: y2r[0] r2y[0] csc mode[0]
      zpos: 1
      src: pos[0, 0] rect[1280 x 720]
      dst: pos[0, 0] rect[1280 x 720]
      buf[0]: addr: 0x00000000001e1000 pitch: 5120 offset: 0
Video Port2: ACTIVE
   Connector:DP-6 Encoder: DP-MST 2
      bus_format[100a]: RGB888_1X24

      overlay_mode[0] output_mode[f] SDR[0] color-encoding[BT.709] color-range[Limited]
   Display mode: 1280x720p60
      clk[74250] real_clk[74250] type[0] flag[5]
      H: 1280 1390 1430 1650
      V: 720 725 730 750
   Esmart2-win0: ACTIVE
win_id: 2
format: XR24 little-endian (0x34325258) pixel_blend_mode[0] glb_alpha[0xff]
color: SDR[0] color-encoding[BT.601] color-range[Limited]

rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
csc: y2r[0] r2y[0] csc mode[0]
zpos: 2
src: pos[0, 0] rect[1280 x 720]
dst: pos[0, 0] rect[1280 x 720]
buf[0]: addr: 0x00000000015e2000 pitch: 5120 offset: 0
```

Le résumé inclut désormais également des informations sur l'encodeur.

RK3576 enregistre un encodeur SST et trois encodeurs MST. Les trois encodeurs MST correspondent aux flux d'affichage DP comme suit:

```text
DP-MST 0 --> Stream-0
DP-MST 1 --> Stream-1

DP-MST 2 --> Stream-2
```

Un encodeur MST indique que DP fonctionne en mode MST. Un connecteur DP lié à un codeur TMDS-xxx indique le mode SST. Par exemple:

```text
root@linaro-alip:/# cat /sys/kernel/debug/dri/0/summary
Video Port0: ACTIVE
   Connector:DP-1 Encoder: TMDS-184

      bus_format[1018]: RGB101010_1X30
      overlay_mode[0] output_mode[f] SDR[0] color-encoding[BT.709] color-range[Limited]
   Display mode: 1280x720p60
      clk[74250] real_clk[74250] type[0] flag[5]
      H: 1280 1390 1430 1650
      V: 720 725 730 750
   Esmart0-win0: ACTIVE
      win_id: 0
      format: XR24 little-endian (0x34325258) pixel_blend_mode[0] glb_alpha[0xff]
      color: SDR[0] color-encoding[BT.601] color-range[Limited]
      rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
      csc: y2r[0] r2y[0] csc mode[0]

      zpos: 0
      src: pos[0, 0] rect[1280 x 720]
      dst: pos[0, 0] rect[1280 x 720]
      buf[0]: addr: 0x000000000090f000 pitch: 5120 offset: 0
Video Port1: DISABLED
Video Port2: DISABLED
```

### 3.7 Vérification des horloges d'affichage {#37-checking-display-clocks}

Lisez l'arborescence complète de l'horloge :

```text
cat /sys/kernel/debug/clk/clk_summary
```

Lire l'horloge du DP AUX 16M :

```text
cat /sys/kernel/debug/clk/clk_summary | grep -e "clk_aux16m_"
```

Lire le dclk VOP :

```text
cat /sys/kernel/debug/clk/clk_summary | grep -e "dclk"
```

### 3.8 Ajustement des niveaux de journalisation DRM {#38-adjusting-drm-log-levels}

DRM définit les catégories de logage suivantes. Activer dynamiquement les catégories requises :

```text
enum drm_debug_category {
      /**
      * @DRM_UT_CORE: Used in the generic drm code: drm_ioctl.c, drm_mm.c,

      * drm_memory.c, ...
      */
      DRM_UT_CORE      = 0x01,
      /**
      * @DRM_UT_DRIVER: Used in the vendor specific part of the driver: i915,
      * radeon, ... macro.
      */
      DRM_UT_DRIVER    = 0x02,
      /**
      * @DRM_UT_KMS: Used in the modesetting code.
      */
      DRM_UT_KMS       = 0x04,
      /**

      * @DRM_UT_PRIME: Used in the prime code.
      */
      DRM_UT_PRIME     = 0x08,
      /**
      * @DRM_UT_ATOMIC: Used in the atomic code.
      */
      DRM_UT_ATOMIC    = 0x10,
      /**
      * @DRM_UT_VBL: Used for verbose debug message in the vblank code.
      */
      DRM_UT_VBL       = 0x20,
      /**

      * @DRM_UT_STATE: Used for verbose atomic state debugging.
      */
      DRM_UT_STATE     = 0x40,
      /**
      * @DRM_UT_LEASE: Used in the lease code.
      */
      DRM_UT_LEASE     = 0x80,
      /**
      * @DRM_UT_DP: Used in the DP code.
      */
      DRM_UT_DP        = 0x100,
      /**
      * @DRM_UT_DRMRES: Used in the drm managed resources code.

      */
      DRM_UT_DRMRES    = 0x200,
};
```

Pour le débogage DP, en particulier les échecs de validation, la journalisation ATOMIC est couramment utilisée :

```text
echo 0x10 > /sys/module/drm/parameters/debug
```

Pour la journalisation de lecture/écriture DPCD, exécutez :

```text
echo 0x100 > /sys/module/drm/parameters/debug
```

### 3.9 Journalisation du débogage du pilote DP {#39-dp-driver-debug-logging}

Le pilote DP utilise drm_dbg_dp pour les messages de débogage. Activer la logage dynamique DP avec :

```text
echo 0x100 > /sys/module/drm/parameters/debug
```

### 3.10 Lecture de l'état DP {#310-reading-dp-status}

Lire l'état DP avec :

```text
cat /sys/kernel/debug/dri/0/dw-dp0/dp_status
```

dw-dp0 identifie l'interface physique DP. RK3576 possède une interface physique DP, donc utilisez dw-dp0. RK3588 en a deux, représentés par dw-dp0 et dw-dp1.

Sur RK3576 avec sortie DP normale, la commande produit :

```text
HPD:
      force hpd: no
      gpio hpd: no

      usbdp hpd: no
      hpd status: plug
AUX: normal
LINK:
      link lanes: 4
      link rate: 5400 MHz
      ssc: enable
      cr done:yes
      eq done:yes
DP mode: SST
DP Stream0: active
      Video Info:
            video enable: yes
            video format: RGB_10BIT

            scan mode: process
            hactive: 3840 hfp: 176   hsync: 88   hblank: 560  hsync
pol: 1
            vactive: 2160 vfp: 8     vsync: 10   vblank: 90   vsync
pol: 1
      MSA Info:
            misc0 : 0x40
            misc1 : 0x00
            Pixel Encoding/Colorimetry format: RGB
            Color Depth: 10 bpc
      SDP Bank00 Info:
            vertical ctrl: no

            horizontal ctrl: no
      SDP Bank01 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank02 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank03 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank04 Info:
            vertical ctrl: no
            horizontal ctrl: no

      SDP Bank05 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank06 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank07 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank08 Info:
            vertical ctrl: no
            horizontal ctrl: no

      SDP Bank09 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank10 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank11 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank12 Info:
            vertical ctrl: no
            horizontal ctrl: no
      SDP Bank13 Info:
     vertical ctrl: no
     horizontal ctrl: no
SDP Bank14 Info:

     vertical ctrl: no
     horizontal ctrl: no
SDP Bank15 Info:
     vertical ctrl: no
     horizontal ctrl: no
```

#### 3.10.1 État du HPD {#3101-hpd-status}

Les informations HPD incluent le type et l'état du HPD :

force hpd : oui signifie que force-hpd est configuré dans DTS.

gpio hpd : oui signifie qu'un GPIO ordinaire est configuré comme broche HPD dans DTS.

usbdp hpd : oui signifie que l'état HPD Type-C est transmis au pilote DP via TCPM.

statut hpd : plug signifie que HPD est affirmé ; débrancher signifie que HPD n'est pas affirmé.

#### 3.10.2 État AUX {#3102-aux-status}

AUX : normal indique un accès AUX normal ; incorrect indique une erreur d’accès AUX.

#### 3.10.3 État du LIEN {#3103-link-status}

La section LIEN décrit le lien après la formation :

voies de liaison : le nombre de voies sélectionné après l'entraînement, soit 1, 2 ou 4.

taux de liaison : le taux sélectionné après la formation : 1620MHz, 2700MHz, 5400MHz ou 8100MHz.

ssc : activer signifie que SSC est activé ; désactiver signifie qu'il est désactivé.

cr done : oui signifie que la phase de récupération d'horloge de la formation de lien est réussie.

eq done : oui signifie que la phase d'égalisation des canaux de la formation des liens est réussie.

#### 3.10.4 État du mode DP {#3104-dp-mode-status}

Mode DP : SST ou MST indique le mode de transport DP actuel.

#### 3.10.5 État du flux DP {#3105-dp-stream-status}

Une interface SST uniquement contient des informations pour un flux DP ; une interface compatible MST contient des informations pour plusieurs flux.

DP Streamx : actif signifie que ce flux DP est activé.

Video Info décrit la configuration actuelle de la sortie du contrôleur DP :

activation vidéo : oui, affiche l'image fournie par VOP ; no génère le modèle de contrôleur DP généré en continu.

format vidéo décrit la profondeur de couleur et le format. Par exemple, RGB_10BIT signifie RGB données avec la profondeur 10 bits.

mode scan : la source épelle le processus de valeur progressive ; entrelacé indique une numérisation entrelacée.

hactive, hfp, hsync, hblank, hsync pol, vatctive, vfp, vsync, vblank et vsync pol décrivent le timing actuel de l'analyse de sortie. L’orthographe source vatctive est conservée.

MSA Info communique la configuration du flux DP de sortie à DPRX :

misc0 : données misc0 brutes et non décodées.

misc1 : la source décrit cela comme des données misc0 brutes et non décodées ; le nom de champ incohérent est conservé pour examen.

Le format Pixel Encoding/Colorimetry décrit la colorimétrie et la plage. RVB signifie gamme complète RVB ; CEA RVB signifie plage limitée RVB.

Les options YUV comprennent YCBCR 422 BT601, YCBCR 422 BT709, YCBCR 444 BT601 et YCBCR 444 BT709; ces options utilisent une plage limitée. La source indique YUV420, BT2020 ou YUV une plage limitée nécessite VSC SDP, auquel cas ce champ montre utiliser VSC SDP.

La profondeur de couleur décrit la profondeur de couleur transmise ; la source répertorie 6 bpc, 8 bpc et 12 bpc. Si les informations de couleur sont envoyées avec VSC SDP, elles indiquent l'utilisation de VSC SDP.

SDP Bankx Info indique si SDP Bankx est utilisé pour transmettre des paquets SDP :

ctrl vertical : oui signifie que le SDP de cette banque est transmis pendant vblank ; non, cela ne signifie pas qu'il n'est pas transmis pendant vblank.

ctrl horizontal : oui signifie transmission pendant hblank ; non signifie pas de transmission pendant hblank.

en-tête : en-tête de paquet SDP ; décodez-le selon la spécification DP.

charge utile : charge utile SDP ; décodez-le selon la spécification DP.

Les informations suivantes font partie du flux DP pour 4K60Hz transmis dans YUV420:

```text
DP mode: SST
DP Stream0: active
      Video Info:

           video enable: yes
           video format: YCBCR420_8BIT
           scan mode: process
           hactive: 3840 hfp: 178   hsync: 88   hblank: 560   hsync
pol: 1
           vactive: 2160 vfp: 8     vsync: 10   vblank: 90    vsync
pol: 1
      MSA Info:
           misc0 : 0x20
           misc1 : 0x40

           Pixel Encoding/Colorimetry format: use VSC SDP
           Color Depth: use VSC SDP
      SDP Bank00 Info:
           vertical ctrl: no
           horizontal ctrl: no
      SDP Bank01 Info:
           vertical ctrl: yes
           horizontal ctrl: no
           header: 00 07 05 13
           payload: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 31 81 00 00 00 00
00 00 00 00 00 00 00 00 00 00
```

Pour YUV420, le format Pixel Encoding/Colorimétrie et le format Color Depth montrent utilisent VSC SDP. SDP Bank01 Info montre que SDP Bank01 transmet VSC SDP pendant vblank.

### 3.11 Lecture des informations DP MST {#311-reading-dp-mst-information}

Lisez les informations DP MST avec :

```text
cat /sys/kernel/debug/dri/0/dw-dp0/dp_mst_info
```

dw-dp0 indique l'interface physique DP. RK3576 n'en a qu'un et utilise dw-dp0. RK3588 ne supporte pas DP MST et n'utilise pas ce noeud.

Avec trois sorties MST RK3576 s'affichent normalement, la commande retourne :

```text
root@linaro-alip:/# cat /sys/kernel/debug/dri/0/dw-dp0/dp_mst_info
      mstb - [000000003a17fc25]: num_ports: 4
      port 3 - [00000000099bbb63] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/1, fec:

false, conn: 00000000c74ff83b
      port 2 - [00000000505d66cf] (output - MST BRANCHING): ddps: 1, ldps: 0, sdp: 0/0,
fec: true, conn: 00000000b57a2623
           mstb - [0000000090afd0f3]: num_ports: 3
           port 1 - [00000000072aa867] (output - NONE): ddps: 0, ldps: 0, sdp: 0/0,
fec: false, conn: 000000005ba2b268
           port 8 - [0000000046d78f33] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/2,
fec: true, conn: 000000002668a7af
           port 0 - [00000000a70f650f] (input - NONE): ddps: 1, ldps: 0, sdp: 0/0, fec:
false, conn: 0000000000000000
      port 1 - [000000003fd2f64a] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/1, fec:
false, conn: 000000005ff7f122

      port 0 - [00000000c8a5769d] (input - NONE): ddps: 1, ldps: 0, sdp: 0/0, fec: false,
conn: 0000000000000000

*** Atomic state info ***
payload_mask: 7, max_payloads: 3, start_slot: 1, pbn_div: 60
| idx | port | vcpi | slots | pbn | dsc | sink name |
   1     1    1 06 - 10 266 N          U27U2D
   2     8    2 11 - 15 266 N      DELL U2723QE

   3     3    3 01 - 05 266 N         U28E590

*** DPCD Info ***
dpcd: 14 1e c4 81 01 11 01 83 2a 3f 04 00 00 00 84
faux/mst: 00 01
mst ctrl: 07
branch oui: 90cc24 devid: SYNAS revision: hw: 1.0 sw: 5.5
payload table: 03 03 03 03 03 03 01 01 01 01 01 02 02 02 02 02 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00

*** Connector path info ***

connector name | connector path
DP-2        mst:185-1
DP-3        mst:185-2
DP-6        mst:185-3
DP-5        mst:185-2-8
DP-7        mst:185-2-1
```

#### 3.11.1 Informations sur le port MST {#3111-mst-port-info}

La première partie décrit la topologie de connexion des appareils.

```text
      mstb - [000000003a17fc25]: num_ports: 4
      port 3 - [00000000099bbb63] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/1, fec:
false, conn: 00000000c74ff83b

      port 2 - [00000000505d66cf] (output - MST BRANCHING): ddps: 1, ldps: 0, sdp: 0/0,
fec: true, conn: 00000000b57a2623
           mstb - [0000000090afd0f3]: num_ports: 3
           port 1 - [00000000072aa867] (output - NONE): ddps: 0, ldps: 0, sdp: 0/0,
fec: false, conn: 000000005ba2b268
           port 8 - [0000000046d78f33] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/2,
fec: true, conn: 000000002668a7af
           port 0 - [00000000a70f650f] (input - NONE): ddps: 1, ldps: 0, sdp: 0/0, fec:
false, conn: 0000000000000000
      port 1 - [000000003fd2f64a] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/1, fec:
false, conn: 000000005ff7f122
      port 0 - [00000000c8a5769d] (input - NONE): ddps: 1, ldps: 0, sdp: 0/0, fec: false,
conn: 0000000000000000
```

Comme décrit dans la section sortie DP (la source cite la section 1.1.3), RK3576 MST nécessite un moniteur MST HUB ou MST. Chaque port d'entrée et de sortie a un numéro indépendant. Le HUB suivant a une entrée et trois sorties; la source appelle par erreur les sorties des deux groupes.

![Numérotation du port physique de MST HUB](/docs/rockchip-displayport/assets/en-p39-1.webp)

Ce sont des ports physiques qui se connectent à des appareils externes. DP attribue les numéros de ports physiques 0 à 7 avec des numéros de port d'entrée inférieurs aux numéros de port de sortie. Un HUB MST commence normalement à numéroter à 0. Ce HUB a quatre ports: Port0 est en entrée, Port1/2/3 sont des sorties. Port2 se connecte à un moniteur SST, produisant cette topologie:

```text
      mstb - [00000000c8269fca]: num_ports: 4
      port 3 - [0000000007690f7c] (output - NONE): ddps: 0, ldps: 0, sdp: 0/0, fec: false,
conn: 00000000d0584c6f

      port 2 - [00000000812cc57a] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/1, fec:
false, conn: 000000001ef4a070
      port 1 - [00000000efb170aa] (output - NONE): ddps: 0, ldps: 0, sdp: 0/0, fec: false,
conn: 000000001455081f
      port 0 - [000000005aa73543] (input - NONE): ddps: 1, ldps: 0, sdp: 0/0, fec: false,
conn: 0000000000000000
```

Un moniteur MST possède normalement une entrée DP et une sortie DP, comme indiqué ci-dessous ; la source répète « entrée » pour les deux.

![Ports MST de moniteur physique et logique](/docs/rockchip-displayport/assets/en-p40-1.webp)

Ici Port0 est l'entrée, Port1 la sortie, et Port8 une sortie de moniteur interne. Ces ports internes sont des ports logiques, numérotés 8-15. Sans moniteur supplémentaire en chaîne de maisy, la topologie est:

```text
      mstb - [0000000019f71241]: num_ports: 3
      port 1 - [0000000095fb1fc0] (output - NONE): ddps: 0, ldps: 0, sdp: 0/0, fec: false,
conn: 000000004d03ffa2

      port 8 - [00000000a66da753] (output - SST SINK): ddps: 1, ldps: 0, sdp: 1/2, fec:
true, conn: 000000009a417589
      port 0 - [000000009a0122a8] (input - NONE): ddps: 1, ldps: 0, sdp: 0/0, fec: false,
conn: 0000000000000000
```

#### 3.11.2 Informations sur l'état atomique {#3112-atomic-state-info}

En mode MST, le paquet DP de base est le paquet de transport multi-flux (MTP). Il contient 64 symboles de lien, également appelés plages horaires, numérotés de 0 à 63. Le créneau horaire 0 est MTPH ; les emplacements restants transportent des données de flux d'affichage. Le format MTP est indiqué ci-dessous.

![MTP paquets et créneaux horaires](/docs/rockchip-displayport/assets/en-p41-1.webp)

Dans les informations de charge utile ci-dessous, le port est le numéro de port du périphérique MST, vcpi le numéro du flux d'affichage, les créneaux horaires occupés par ce flux, pbn son allocation de bande passante et le nom du récepteur est le nom du moniteur.

```text
| idx | port | vcpi | slots | pbn | dsc | sink name |
   1     1    1 06 - 10 266 N          U27U2D
   2     8    2 11 - 15 266 N      DELL U2723QE

   3     3    3 01 - 05 266 N         U28E590
```

#### 3.11.3 Informations DPCD {#3113-dpcd-info}

Cette section contient les données DPCD. Portez une attention particulière au tableau de charge utile, qui enregistre l'attribution détaillée des créneaux horaires.

```text
*** DPCD Info ***
dpcd: 14 1e c4 81 01 11 01 83 2a 3f 04 00 00 00 84
faux/mst: 00 01

mst ctrl: 07
branch oui: 90cc24 devid: SYNAS revision: hw: 1.0 sw: 5.5
payload table: 03 03 03 03 03 03 01 01 01 01 01 02 02 02 02 02 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00
```

#### 3.11.4 Informations sur le chemin du connecteur {#3114-connector-path-info}

le nom du connecteur est le connecteur DP enregistré dynamiquement ; le chemin du connecteur est son chemin correspondant. La source les orthographe mal comme connecor et connecotr.

```text
*** Connector path info ***
connector name | connector path

DP-2        mst:185-1
DP-3        mst:185-2
DP-6        mst:185-3
DP-5        mst:185-2-8
DP-7        mst:185-2-1
```

## 4. FAQ {#4-faq}

### 4.1 Aucun affichage ou affichage anormal après connexion DP {#41-no-display-or-abnormal-display-after-connecting-dp}

Vérifiez d’abord le journal suivant :

```text
[  14.857002] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] Update mode to
1920x1080p60, type: 10(if:200) for vp2 dclk: 148500000
[  14.857149] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] dclk_out2 div: 2

dclk_core2 div: 2
[  14.857868] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] set dclk_vop2 to
148500000, get 148500000
[  14.872406] dw-dp fde50000.dp: full-training link: 2 lanes at 5400 MHz
[  14.893269] dw-dp fde50000.dp: clock recovery succeeded
[  14.899797] dw-dp fde50000.dp: channel equalization succeeded
```

#### 4.1.1 La formation sur la liaison DP a réussi {#411-dp-link-training-succeeded}

Ce journal signifie que la connexion DP a été détectée, que la formation de liaison a été réussie et que la sortie d'image a commencé. Un affichage blanc ou anormal peut avoir les causes suivantes :

(1) Division dclk inexacte

Le journal suivant demande 25.175MHz dclk mais reçoit 20MHz. Pour ce problème d'allocation d'horloge, collectez le journal complet et le journal de l'arbre d'horloge pour une analyse plus approfondie.

```text
[ 268.733803] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_disable] Crtc atomic disable
vp2
[ 268.759178] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] Update mode to

640x480p60, type: 10(if:200) for vp2 dclk: 25175000
[ 268.759447] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] dclk_out2 div: 2
dclk_core2 div: 2
[ 268.759665] rockchip_rk3588_pll_set_rate: Invalid rate : 25175000 for pll clk pll_v0pll
[ 268.759715] rockchip-vop2 fdd90000.vop: [drm:vop2_crtc_atomic_enable] set dclk_vop2 to
25175000, get 20000000
[ 268.775591] dw-dp fde50000.dp: full-training link: 4 lanes at 2700 MHz
[ 268.790059] dw-dp fde50000.dp: clock recovery succeeded
[ 268.795376] dw-dp fde50000.dp: channel equalization succeeded
```

(2) Aucune couche allouée

Si l'espace utilisateur n'a pas alloué de couche, exécutez `cat /sys/kernel/debug/dri/0/summary`. Si la sortie ne contient aucune information sur la couche, comme indiqué ci-dessous, étudiez plus en détail l'espace utilisateur.

```text
rk3588_s:/ # cat /sys/kernel/debug/dri/0/summary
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
```

#### 4.1.2 DP connecté {#412-dp-connected}

Si le journal au début de cette section est absent, lisez d'abord l'état de la connexion DP :

```text
cat /sys/class/drm/card0-DP-1/status
```

Si DP est connecté, recherchez les erreurs dans le journal et étudiez-les d'abord. Si aucune erreur n'est enregistrée, activez la journalisation DRM ATOMIC et reproduisez le problème. Vérifiez si la validation atomique drm revient prématurément en raison de l'échec d'une étape de vérification atomique.

#### 4.1.3 DP déconnecté {#413-dp-disconnected}

Pour un port DP standard, vérifiez la configuration HPD et les connexions matérielles. Pour le type C, utilisez l’analyse des échecs de connexion ci-dessous.

### 4.2 Échec de la connexion de type C {#42-type-c-connection-failure}

Ici, la défaillance de connexion Type-C signifie une erreur pendant l'étape CC ou PD. D'abord obtenir le statut de connexion DP:

```text
cat /sys/class/drm/card0-DP-1/status
```

Lorsque la connexion échoue, l'état est déconnecté.

Lisez le journal TCPM via son nœud de débogage :

```text
cat /sys/kernel/debug/usb/tcpm-2-0022
```

Une connexion normale produit le journal suivant :

```text
[  25.026952] AMS DISCOVER_IDENTITY start
[  25.026967] PD TX, header: 0x176f

[  25.035314] PD TX complete, status: 0
[  25.042866] PD RX, header: 0x524f [1]
[  25.042880] Rx VDM cmd 0xff00a041 type 1 cmd 1 len 5
[  25.042894] AMS DISCOVER_IDENTITY finished
[  25.042898] cc:=4
[  25.052343] Identity: 04e8:a020.0212
[  25.052364] AMS DISCOVER_SVIDS start
[  25.052372] PD TX, header: 0x196f
[  25.061314] PD TX complete, status: 0
[  25.067667] PD RX, header: 0x344f [1]
[  25.067680] Rx VDM cmd 0xff00a042 type 1 cmd 2 len 3
[  25.067695] AMS DISCOVER_SVIDS finished
[  25.067705] cc:=4

[  25.077097] SVID 1: 0xff01
[  25.077114] SVID 2: 0x4e8
[  25.077129] AMS DISCOVER_MODES start
[  25.077135] PD TX, header: 0x1b6f
[  25.086092] PD TX complete, status: 0
[  25.092224] PD RX, header: 0x264f [1]
[  25.092237] Rx VDM cmd 0xff01a043 type 1 cmd 3 len 2

[  25.092252] AMS DISCOVER_MODES finished
[  25.092256] cc:=4
[  25.101432] Alternate mode 0: SVID 0xff01, VDO 1: 0x00000c05
[  25.101517] AMS DISCOVER_MODES start
[  25.101526] PD TX, header: 0x1d6f
[  25.109717] PD TX complete, status: 0
[  25.114919] PD RX, header: 0x284f [1]
[  25.114937] Rx VDM cmd 0x4e8a043 type 1 cmd 3 len 2
[  25.114951] AMS DISCOVER_MODES finished
[  25.114956] cc:=4
[  25.124604] Alternate mode 1: SVID 0x04e8, VDO 1: 0x00000001
[  25.125676] AMS DFP_TO_UFP_ENTER_MODE start

[  25.125686] PD TX, header: 0x1f6f
[  25.134560] PD TX complete, status: 0
[  25.137903] PD RX, header: 0x1a4f [1]
[  25.137917] Rx VDM cmd 0xff01a144 type 1 cmd 4 len 1
[  25.137930] AMS DFP_TO_UFP_ENTER_MODE finished
[  25.137936] cc:=4
[  25.145828] AMS STRUCTURED_VDMS start
[  25.145836] PD TX, header: 0x216f
[  25.154942] PD TX complete, status: 0
[  25.161111] PD RX, header: 0x2c4f [1]
[  25.161125] Rx VDM cmd 0xff01a150 type 1 cmd 16 len 2 //STATUS UPDATE
[  25.161138] AMS STRUCTURED_VDMS finished
[  25.161142] cc:=4

[  25.171888] AMS STRUCTURED_VDMS start
[  25.171911] PD TX, header: 0x236f
[  25.182016] PD TX complete, status: 0
[  25.185550] PD RX, header: 0x1e4f [1]
[  25.185563] Rx VDM cmd 0xff01a151 type 1 cmd 17 len 1 //CONFIGURATION
[  25.185577] AMS STRUCTURED_VDMS finished
[  25.185581] cc:=4
[  26.392673] PD RX, header: 0x204f [1]
[  26.392687] Rx VDM cmd 0xff018106 type 0 cmd 6 len 2 //ATTENTION
```

Une séquence normale complète échange les commandes DISCOVER_IDENTITY, DISCOVER_MODES, DFP_TO_UFP_ENTER_MODE, STATUS UPDATE, CONFIGURATION et ATTENTION. Si ces échanges sont absents, la négociation PD est anormale.

Si cette séquence échoue, la source suggère de tester avec une vitesse I2C de contrôleur PD plus élevée. Si le problème persiste, fournissez les journaux complets du TCPM et du contrôleur PD pour une analyse plus approfondie.

### 4.3 Défaut de AUX_CH {#43-aux_ch-failure}

Les défaillances AUX_CH provoquent des pannes de lecture/écriture DPCD et de lecture EDID. Le journal peut contenir:

```text
[ 1368.952182] dw-dp fde50000.dp: failed to probe DP link: -110
```

En cas de doute, activez ce commutateur de journal de débogage DRM :

```text
echo 0x100 > /sys/module/drm/parameters/debug
```

Lire le journal d'accès DPCD en utilisant dmesg. Les accès normaux ont ret égal à 0 (les fautes d'orthographe de la source DPCD en DPCP):

```text
[ 6329.554538] rockchip-drm display-subsystem: [drm:drm_dp_dpcd_probe] fde50000.dp: 0x00000
AUX -> (ret= 1) 12

[ 6329.554939] rockchip-drm display-subsystem: [drm:drm_dp_dpcd_read] fde50000.dp: 0x00000
AUX -> (ret= 15) 12 14 c2 81 01 01 01 81 02 02 06 00 00 00 81
[ 6329.555383] rockchip-drm display-subsystem: [drm:drm_dp_dpcd_probe] fde50000.dp: 0x00000
AUX -> (ret= 1) 12
```

Pour une erreur AUX_CH, ret contient la valeur de type erreur :

```text
[  31.116976] rockchip-drm display-subsystem: [drm:drm_dp_dpcd_probe] fde50000.dp: 0x00000
AUX -> (ret=-110)
```

Les causes possibles incluent :

#### 4.3.1 Horloge aux16m incorrecte {#431-incorrect-aux16m-clock}

Le parent aux16m est GPLL, normalement configuré en 1188MHz. Le taux par défaut aux16m est indiqué ci-dessous:

```text
root@RK3588:/# cat /sys/kernel/debug/clk/clk_summary | grep "aux16m"
       clk_aux16m_1        1      2     0   15840000     0    0
50000

       clk_aux16m_0        1      2     0   15840000     0    0
50000
```

Si GPLL n'est pas 1188MHz et que aux16m n'est pas non plus par défaut, vérifiez les modifications du SDK dans /drivers/clk/rockchip/ ou d'un parent VOP DCLK reconfiguré.

#### 4.3.2 Flux anormal de mise sous/hors tension du PHY {#432-abnormal-phy-power-onoff-flow}

Cela se produit généralement lorsque USB et Type-C partagent un PHY. Si le Type-C fonctionne dans une orientation mais échoue dans l'autre, l'USB PHY peut ne pas s'être fermé lors du débranchement, empêchant la réinitialisation lors de la prochaine insertion. Ajoutez des journaux pour vérifier la mise sous/hors tension du PHY pendant l'insertion/le retrait USB et la réinitialisation du PHY après avoir inversé le connecteur. Le correctif suivant illustre la journalisation.

```text
diff --git a/drivers/phy/rockchip/phy-rockchip-usbdp.c b/drivers/phy/rockchip/phy-rockchip-usbdp.c

index c6fc4a2aa558..6b35e12f40aa 100644
--- a/drivers/phy/rockchip/phy-rockchip-usbdp.c
+++ b/drivers/phy/rockchip/phy-rockchip-usbdp.c
@@ -823,6 +823,7 @@ static int udphy_power_on(struct rockchip_udphy *udphy, u8 mode)
 {
      int ret;


+     dev_info(udphy->dev, "%s status:%x, mode:%x\n", __func__, udphy->status, mode);
      if (!(udphy->mode & mode)) {
            dev_info(udphy->dev, "mode 0x%02x is not support\n", mode);
            return 0;
@@ -859,6 +860,7 @@ static int udphy_power_off(struct rockchip_udphy *udphy, u8 mode)
 {
      int ret;

+     dev_info(udphy->dev, "%s status:%x, mode:%x\n", __func__, udphy->status, mode);
      if (!(udphy->mode & mode)) {
            dev_info(udphy->dev, "mode 0x%02x is not support\n", mode);
            return 0;

@@ -883,6 +885,7 @@ static int rockchip_dp_phy_power_on(struct phy *phy)
      struct rockchip_udphy *udphy = phy_get_drvdata(phy);
      int ret, dp_lanes;

+     dev_info(udphy->dev, "%s\n", __func__);
      mutex_lock(&udphy->mutex);

      dp_lanes = udphy_dplane_get(udphy);
@@ -914,6 +917,7 @@ static int rockchip_dp_phy_power_off(struct phy *phy)
      struct rockchip_udphy *udphy = phy_get_drvdata(phy);
      int ret;

+     dev_info(udphy->dev, "%s\n", __func__);

      mutex_lock(&udphy->mutex);
      ret = udphy_dplane_enable(udphy, 0);
      if (ret)
@@ -1028,6 +1032,7 @@ static int rockchip_u3phy_init(struct phy *phy)
      struct rockchip_udphy *udphy = phy_get_drvdata(phy);
      int ret = 0;

+     dev_info(udphy->dev, "%s\n", __func__);
      mutex_lock(&udphy->mutex);
      /* DP only or high-speed, disable U3 port */
      if (!(udphy->mode & UDPHY_MODE_USB) || udphy->hs) {
@@ -1047,6 +1052,7 @@ static int rockchip_u3phy_exit(struct phy *phy)

      struct rockchip_udphy *udphy = phy_get_drvdata(phy);
      int ret = 0;

+     dev_info(udphy->dev, "%s\n", __func__);
      mutex_lock(&udphy->mutex);
      /* DP only or high-speed */
      if (!(udphy->mode & UDPHY_MODE_USB) || udphy->hs)
@@ -1363,6 +1369,7 @@ static int rk3588_udphy_init(struct rockchip_udphy *udphy)
      const struct rockchip_udphy_cfg *cfg = udphy->cfgs;
      int ret;

+     dev_info(udphy->dev, "%s\n", __func__);
      /* enable rx lfps for usb */
if (udphy->mode & UDPHY_MODE_USB)
     grfreg_write(udphy->udphygrf, &cfg->grfcfg.rx_lfps, true);
```

#### 4.3.3 Défaillance de l'adaptateur bimode DP {#433-dp-dual-mode-adapter-failure}

Le double mode DP nécessite un port DP pour prendre en charge à la fois la sortie DP et la transmission HDMI TMDS, AUX prenant en charge à la fois DP AUX et DDC (I2C).

RK3588 DP ne supporte pas le mode DP bimode. La connexion d'un câble bimode peut causer des erreurs AUX_CH, généralement avec des câbles ou convertisseurs standard-DP-HDMI. Si AUX_CH échoue avec un tel câble et que le câble supporte une version HDMI inférieure à 2.0, il peut s'agir d'un adaptateur bimode. La source recommande d'essayer un adaptateur supportant HDMI 2.0 ou plus tard; vérifier la conception réelle du convertisseur actif plutôt que de supposer que l'étiquette de la version seule garantit la compatibilité.

#### 4.3.4 Interférence des signaux {#434-signal-interference}

Cela se produit souvent avec les connexions directes de type C lorsque les signaux USB DP/DM interfèrent avec DP AUX. À titre de diagnostic matériel, déconnectez l'USB DP/DM et voyez si le problème se reproduit. Les solutions décrites par la source sont un câble Type-C de meilleure qualité avec un blindage inter-signal approprié, ou n'utilisant pas USB DP/DM pour les données.

#### 4.3.5 Panne matérielle {#435-hardware-failure}

Vérifiez d'abord le chemin matériel, la transmission différentielle de signal AUX et les joints de soudure. Vérifiez ensuite que le circuit périphérique AUX_CH respecte les spécifications DP. Si une puce de convertisseur est utilisée, vérifiez d'abord son circuit environnant.

### 4.4 Configuration de la sortie 4K 120 Hz {#44-configuring-4k-120hz-output}

RK3588 VOP ACLK par défaut à 500M. La sortie haute pixel-clock telle que 4K 120Hz peut dépasser ses performances et produire l'erreur d'affichage suivante:

![Photo source d'une erreur d'affichage à haute pixel-horloge](/docs/rockchip-displayport/assets/en-p48-1.webp)

Pour ce problème, la source augmente VOP ACLK à 800 M :

```text
&vop {
   assigned-clocks = <&cru ACLK_VOP>;

   assigned-clock-rates = <800000000>;
};
```

Lisez VOP ACLK avec :

```text
cat /sys/kernel/debug/clk/clk_summary | grep "aclk_vop"
```

### 4.5 Calcul de la bande passante DP {#45-dp-bandwidth-calculation}

#### 4.5.1 Bande passante SST {#451-sst-bandwidth}

Calculez la bande passante requise par voie DP en utilisant :

```text
bandwidth_per_lane = pixel_clk * bit_per_pixel * 1.25 / lane_count
```

bit_per_pixel est le nombre de bits par pixel, 1,25 est le facteur d'encodage PHY et lane_count est le nombre de voies disponibles. Le bandwidth_per_lane est le taux minimum requis par voie. Si le taux de voie actuel est plus faible, le pilote DP filtre le mode d'affichage avec cette horloge pixel.

Pour les adaptateurs ou les stations d'accueil, vérifiez que leur débit et leur nombre de voies répondent aux exigences de bande passante. Sinon, utilisez un adaptateur ou une station d'accueil avec un débit plus élevé et/ou plus de voies.

Par exemple, un quai à deux voies jusqu'à 5.4 Gbps/lane doit fournir la bande passante suivante par voie pour 4K@60Hz, 594MHz pixel horloge et RGB888 :

```text
bandwidth_per_lane = 594 * 24 * 1.25 / 2 = 8.91 Gbps/lane > 5.4 Gbps/lane
```

Ce dock ne peut pas afficher 4K@60Hz RGB888 à une horloge 594MHz pixel. Utilisez un dock à quatre voies pour augmenter la bande passante PHY disponible, ou la sortie YUV420 pour réduire la bande passante requise.

#### 4.5.2 Bande passante MST {#452-mst-bandwidth}

MST utilise la même formule de bande passante par flux et par voie que SST. Cependant, les flux combinés doivent rester dans la bande passante de la liaison, et l'en-tête MTPH consomme également de la bande passante.

Pour la liaison maximale de RK3576 de quatre voies à 8.1Gbps:

Un MTP dispose de 64 créneaux horaires, dont un occupé par MTPH, donc la bande passante maximale de la charge utile par voie est :

```text
bandwidth_per_lane_max = 8.1 * 63 / 64 = 7.97 Gbps
```

Pour 4096x2160@60Hz, une horloge 594MHz pixel et RGB888, bande passante par voie est :

```text
bandwidth_per_lane = 594 * 24 * 1.25 / 4 = 4.46 Gbps
```

Pour 2560x1440@60Hz, une horloge 297MHz pixel et RGB888, la source donne la formule suivante. Son numérateur dit toujours 594 ; cette incohérence est préservée, non corrigée silencieusement.

```text
bandwidth_per_lane = 594 * 24 * 1.25 / 4 = 2.23 Gbps
```

Pour 1920x1080@60Hz, une horloge 148.5MHz pixel et RGB888, la source donne la formule suivante. Encore une fois son numérateur dit 594 plutôt que l'horloge indiquée pixel.

```text
bandwidth_per_lane = 594 * 24 * 1.25 / 4 = 1.12 Gbps
```

Avec la liaison à quatre voies maximum de RK3576 8.1Gbps et les flux simultanés de 4096x2160@60Hz, 2560x1440@60Hz et 1920x1080@60Hz, la source totalise la bande passante par voie comme suit :

```text
bandwidth_per_lane_total = 4.46 + 2.23 + 1.12 = 7.81 Gbps < 7.97 Gbps
```

La source identifie cela comme la capacité maximale de trois sorties de RK3576 en mode MST.

### 4.6 Limites temporelles DP {#46-dp-timing-limits}

Pour les résolutions non standard, un porche trop court peut empêcher l’affichage. Le pilote DP décrit nécessite un HBP d'au moins 16 et un HSYNC d'au moins 9. Les valeurs inférieures à ces minimums sont élevées au minimum pris en charge.

### 4.7 Limites du MST {#47-mst-limitations}

#### 4.7.1 Limites de capacité {#471-capability-limits}

Capacités maximales de chaque flux DP RK3576:

| Canal de flux DP | Largeur maximale | Hauteur maximale | Horloge maximale des pixels |
| --- | --- | --- | --- |
| Flux-0 | 4096 | 2160 | 1188MHz |
| Flux-1 | 2560 | 1440 | 300MHz |
| Flux-2 | 1920 | 1080 | 150MHz |

Capacités maximales de chaque port vidéo VOP RK3576 :

| Port vidéo VOP | Largeur maximale | Hauteur maximale | Horloge maximale des pixels |
| --- | --- | --- | --- |
| Port vidéo 0 | 4096 | 2160 | 1200MHz |
| Port vidéo 1 | 2560 | 1600 | 300MHz |
| Port vidéo 2 | 1920 | 1080 | 150MHz |

Pour trois écrans indépendants à leurs résolutions maximales supportées, la source recommande Video Port0 -> DP Stream-0, Video Port1 -> DP Stream-1 et Video Port2 -> DP Stream-2, en fonction des limites VOP et DP. Configuration DTS:

```text
&dp0 {
   status = "okay";
};


&dp0_in_vp0 {
   status = "okay";
};

&dp0_in_vp1 {
   status = "disabled";
};

&dp0_in_vp2 {
   status = "disabled";
};


&dp1 {
   status = "okay";
};

&dp1_in_vp0 {
   status = "disabled";
};
&dp1_in_vp1 {
   status = "okay";
};


&dp1_in_vp2 {
   status = "disabled";
};

&dp2 {
   status = "okay";
};

&dp2_in_vp0 {
   status = "disabled";
};


&dp2_in_vp1 {
   status = "disabled";
};

&dp2_in_vp2 {
   status = "okay";
};
```

Pour trois affichages miroirs à travers RK3576 MST, le maximum est 1920x1080@60Hz. Les chemins recommandés sont le port vidéo2 -> DP Stream-0, le port vidéo2 -> DP Stream-1 et le port vidéo2 -> DP Stream-2 :

```text
&dp0 {
   status = "okay";

};

&dp0_in_vp0 {
   status = "disabled";
};

&dp0_in_vp1 {
   status = "disabled";
};

&dp0_in_vp2 {
   status = "okay";
};


&dp1 {
   status = "okay";
};

&dp1_in_vp0 {
   status = "disabled";
};

&dp1_in_vp1 {
   status = "disabled";
};


&dp1_in_vp2 {
   status = "okay";
};

&dp2 {
   status = "okay";
};

&dp2_in_vp0 {
   status = "disabled";
};


&dp2_in_vp1 {
   status = "disabled";
};

&dp2_in_vp2 {
   status = "okay";
};
```

#### 4.7.2 Filtrage de résolution {#472-resolution-filtering}

Dans Linux DRM, les connecteurs MST sont enregistrés dynamiquement, tandis que DP Stream-0/1/2 sont enregistrés comme trois Encodeurs. Lorsqu'un connecteur est attaché, on ne sait pas encore quel Encoder il utilisera. Dans la configuration d'affichage indépendant ci-dessus, une résolution est filtrée seulement si aucun des trois flux ne la supporte :

![Schéma de filtrage de résolution MST](/docs/rockchip-displayport/assets/en-p53-1.webp)

Étant donné que les flux DP et les ports vidéo VOP ont des capacités différentes, certaines résolutions ne peuvent pas être émises sur des chemins particuliers. Par exemple, 3840x2160@60Hz ne peut pas s'afficher normalement sur Video Port2 -> DP Stream-2.

L'espace utilisateur doit donc limiter les résolutions pour le chemin d'affichage sélectionné, ou la résolution maximale de l'écran connecté ne doit pas dépasser la capacité de DP Stream-2.

{% endraw %}
