---
title: 'Rockchip eDP Guide complet du développeur : panneaux, formation de liaison, PSR et débogage des signaux'
description: Architecture complète eDP, DTS, EDID timement, PSR, configuration à double canal, commandes de débogage et correctifs diagnostiques AUX/link-training.
translation_key: 045-rockchip-edp
slug: 045-rockchip-edp
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- eDP
- RK3288
- RK3399
- RK3568
- RK3588
- RK3576
- PSR
keywords: ArmSoM Rockchip eDP Panel Link Training PSR RK3576 RK3588
excerpt: Architecture complète eDP, DTS, EDID timement, PSR, configuration à double canal, commandes de débogage et correctifs diagnostiques AUX/link-training.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip eDP Guide complet du développeur : panneaux, formation de liaison, PSR et débogage des signaux

Il s'agit d'une référence de plateforme Rockchip eDP. Le tableau des produits sources répertorie RK3288/RK3399 avec le noyau Linux 4.4 ou version ultérieure, RK356x avec 4.19 ou version ultérieure, RK3588 avec 5.10 ou version ultérieure et RK3576 avec 6.1 ou version ultérieure. Pour un projet ArmSoM, vérifiez le SoC réel de la carte, l'interface eDP exposée, l'alimentation/le rétroéclairage du panneau, le câblage HPD/PHY, le SDK/BSP et les correctifs du noyau. Les capacités du SoC n'établissent pas de support sur chaque carte. Aucune validation matérielle ArmSoM n'a été effectuée ; le chiffre 470mW PSR, les journaux et les photos d'affichage sont des exemples de sources, et non des mesures ArmSoM.

Source : Rockchip eDP Interface Developer Guide, V2,3.0 dans les deux langues. Le chinois suit la source chinoise; l'anglais et le russe suivent la source anglaise, conservant les mêmes chapitres techniques. Les chiffres chinois proviennent du PDF chinois; les chiffres anglais et russe proviennent du PDF anglais. Les incohérences de source, y compris la table de taux RK3399 par rapport à l'exemple de bande passante, sont enregistrées sans changer silencieusement les adresses ou les constantes de configuration.

[Notes éditoriales](/docs/rockchip-edp/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. Aperçu général {#1-overview}

Ce document présente principalement les fonctionnalités de base, le flux de travail et le guide d'analyse des problèmes courants liés à l'interface d'affichage eDP des processeurs de la plateforme Rockchip. L'objectif est de permettre aux ingénieurs de mieux comprendre le cadre du pilote d'affichage de l'interface eDP et l'interface matérielle de la plate-forme Rockchip, et de localiser, optimiser et résoudre rapidement les problèmes grâce à l'analyse des problèmes courants.

## 2. Introduction de base eDP {#2-edp-basic-introduction}

### 2.1 Cadre d'affichage DRM {#21-drm-display-framework}

Le processus d'interaction entre les applications et le pilote DRM via libdrm est le suivant :

![Chiffre technique de la source (EN, 6)](/docs/rockchip-edp/assets/en-p6-1.webp)

### 2.2 Cadre du système d'interface eDP {#22-edp-interface-system-framework}

La figure suivante est un diagramme typique de bloc d'application de eDP:

![Chiffre technique de la source (EN, 7)](/docs/rockchip-edp/assets/en-p7-1.webp)

Le protocole eDP est une extension du protocole DP (Display Port) dans le sens d'applications intégrées et a été largement utilisé dans les domaines de produits tels que les ordinateurs portables, les tablettes et les téléphones mobiles.

L'interface matérielle eDP se compose principalement de Main-Link, AUX CH et HPD, qui réalisent ensemble les fonctions interactives entre eDP Source et Sink.

Main-Link : composé de 1/2/4 paires de signaux différentiels, utilisés pour transmettre des flux de données vidéo et audio

eDP v1.3 prend en charge RBR 1.62G/HBR 2.7G/HBR2 5.4G bps/lane, tandis que eDP v1.4 ajoute R216 2.16G/R24 2.43G/R324 3.24G/R432 4.32G bps/lane quatre vitesses recommandées.

AUX CH : Une paire de chemins de transmission de données différentielles semi-duplex, utilisés pour l'échange d'informations de configuration entre les périphériques source et récepteur, telles que la lecture et l'écriture DPCD et l'analyse EDID, avec un taux de transmission de 1 Mbps.

HPD : à l'extrémité source, il s'agit généralement d'une seule broche dotée d'une fonctionnalité de détection de branchement à chaud, utilisée pour détecter l'état de connexion du périphérique Sink et répondre à ses requêtes IRQ HDP.

Lorsque le périphérique Sink passe de l'état déconnecté à l'état connecté, la broche HPD doit passer du niveau bas au niveau haut.

HPD peut refléter l'état de fonctionnement du périphérique Sink. Lorsque HPD est élevé, cela indique généralement que l'évier est prêt à être affiché normalement. Il est recommandé de connecter les broches HPD aux deux extrémités de la source et du récepteur pendant la phase de conception matérielle.

### 2.3 Formation de liaison eDP {#23-edp-link-training}

![Chiffre technique de la source (EN, 8)](/docs/rockchip-edp/assets/en-p8-1.webp)

Comme le montre la figure ci-dessus, le processus de Link Training est le suivant :

1 : Une fois le dissipateur sous tension, il envoie un signal d'impulsion HPD Plug à la source ;

2-3 : La source lit le DPCD du récepteur pour déterminer les fonctionnalités prises en charge du récepteur ;

4-5 : La source lit l'EDID du récepteur pour déterminer les informations de synchronisation d'affichage prises en charge par le récepteur ;

6: La Source écrit la configuration Link dans le DPCD, comme les MAX_LINK_RATE typiques et MAX_LANE_COUNT;

7 : La source lance la formation de liaison et le récepteur effectue la récupération et l'égalisation de l'horloge ;

8-9 : La source lit le DPCD pour obtenir le statut de lien afin de déterminer le résultat de la formation de lien. Si elle échoue, elle recule à l'étape 7;

10 : Une fois la formation de liaison réussie, la source envoie les données MSA et le récepteur analyse la configuration du flux vidéo et récupère l'horloge du flux ;

11 : La Source transmet le flux de données vidéo.

## 3. Introduction à la plateforme Rockchip eDP {#3-introduction-to-rockchip-platform-edp}

### 3.1 Points forts des fonctionnalités {#31-feature-highlights}

| Caractéristique | RK3288 | RK3399 | RK3568 | RK3588 | RK3576 |
| --- | --- | --- | --- | --- | --- |
| Version eDP | v1.3 | v1.3 | v1.3 | v1.3 | v1.3 |
| Mode DP | Non pris en charge | Non pris en charge | Non pris en charge | v1.2 | v1.2 |
| Résolution maximale | 2560x1600 à 60 Hz | 2560x1600 à 60 Hz | 2560x1600 à 60 Hz | 3840x2160 à 60 Hz | 3840x2160 à 60 Hz |
| Voies principales | 1/2/4 voies | 1/2/4 voies | 1/2/4 voies | 1/2/4 voies | 1/2/4 voies |
| Tarif du lien principal | 2,7/1.62 Gbps/voie | 2,7/1.62 Gbps/voie | 2,7/1.62 Gbps/voie | 5,4/4,32/3,24/2,7/2,43/2,16/1.62 Gbps/voie | 5,4/4,32/3,24/2,7/2,43/2,16/1.62 Gbps/voie |
| AUX_CH | 1 M | 1 M | 1 M | 1 M | 1 M |
| Format couleur | RGB | RGB | RGB | RGB/YUV444/YUV422 | RGB/YUV444/YUV422 |
| Profondeur de couleur | 8 bpc | 8 bpc | 8 bpc | 8/10 bpc (6 bpc uniquement pour RVB) | 8/10 bits (6 bpc uniquement pour RVB) |
| ASSR | Pris en charge | Pris en charge | Pris en charge | Pris en charge | Pris en charge |
| I2S | Non pris en charge | Non pris en charge | Non pris en charge | Pris en charge | Pris en charge |
| SPDIF | Non pris en charge | Non pris en charge | Non pris en charge | Pris en charge | Pris en charge |
| PSR | Non pris en charge | Non pris en charge | Non pris en charge | Pris en charge | Pris en charge |
| Mode de partage d'affichage | Non pris en charge | Non pris en charge | Non pris en charge | Pris en charge | Pris en charge |

### 3.2 Connexion eDP avec VOP {#32-edp-connection-with-vop}

Pour plus d'informations, reportez-vous au document "Rockchip_Developer_Guide_DRM_Display_Driver_CN" dans la section "Stratégie d'affichage de la plate-forme VOP2".

### 3.3 Fichiers du pilote {#33-driver-files}

Pilotes U-Boot :

```text
/* Controller */
drivers/video/drm/analogix_dp.c
drivers/video/drm/analogix_dp.h

drivers/video/drm/analogix_dp_reg.c

/* PHY */
/* RK3568 */
drivers/phy/phy-rockchip-naneng-edp.c
/* RK3588/RK3576 */
drivers/phy/phy-rockchip-samsung-hdptx.c

/* Panel */
drivers/video/drm/rockchip_panel.c
```

Pilotes du noyau :

```text
/* Controller */
drivers/gpu/drm/bridge/analogix/analogix_dp_core.c

drivers/gpu/drm/bridge/analogix/analogix_dp_core.h
drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c
drivers/gpu/drm/bridge/analogix/analogix_dp_reg.h
drivers/gpu/drm/rockchip/analogix_dp-rockchip.c
include/drm/bridge/analogix_dp.h

/* PHY */
/* RK3568 */
drivers/phy/rockchip/phy-rockchip-naneng-edp.c
/* RK3588/RK3576 */
drivers/phy/rockchip/phy-rockchip-samsung-hdptx.c

/* Panel */

drivers/gpu/drm/panel/panel-simple.c
```

Pour RK3288/RK3399 eDP PHY, il n'y a pas de pilote séparé; le pilote Analogix DP Controller inclut les opérations de configuration liées à PHY.

## 4. Configuration du logiciel {#4-software-configuration}

### 4.1 Activation des modules {#41-module-enable}

#### 4.1.1 Configuration DTS du contrôleur {#411-controller-dts-configuration}

La configuration DTS du contrôleur eDP dépend du type de dispositif d'affichage connecté, en distinguant les scénarios Panel (écran) et Monitor (affichage). Le texte suivant utilisera la sortie eDP0 sur la plate-forme RK3588 comme exemple d'illustration.

4.1.1.1 Configuration du HPD

Bien que le protocole eDP spécifie la fonctionnalité HPD comme option, le niveau de HPD est une base importante pour déterminer l'état de fonctionnement du dispositif Sink, et il est recommandé d'envisager la configuration de la fonctionnalité HPD pendant la phase de conception matérielle.

S'il y a une anomalie à l'extrémité de l'écran, HPD peut avertir le contrôle maître pour éviter des problèmes.

La configuration de HPD peut réduire efficacement les anomalies d'affichage causées par une configuration de synchronisation déraisonnable, telles que les erreurs AUX et les échecs de Link Training.

Si la conception matérielle ne prend pas en charge la fonctionnalité HDP, la configuration Force HPD doit être activée ; pour les conceptions nécessitant HDP, la plate-forme Rockchip peut prendre en charge les méthodes Function Pin HPD et GPIO HPD :

Forcer le HPD

```text
&edp0 {
 force-hpd;
};
```

Broche de fonction HPD :

```text
&edp0 {
 pinctrl-names = "default";
 pinctrl-0 = <&hdmim0_tx0_hpd>;

};
```

Les configurations pinctrl des broches de fonction HPD pour diverses plates-formes sont les suivantes et doivent être confirmées conformément au schéma de conception matérielle spécifique.

|  | Configuration Pinctrl |
| --- | --- |
| RK3288 | edp_hpd (GPIO7_B3) |
| RK3399 | edp_hpd (GPIO4_C7) |
| RK3568 | edpdpm0_pins (GPIO4_C4) \| edpdpm1_pins (GPIO0_C2) |
| RK3588 | hdmim0_tx0_hpd (GPIO1_A5) \| hdmim0_tx1_hpd (GPIO1_A6) \| hdmim1_tx0_hpd (GPIO3_D4) \| hdmim1_tx1_hpd (GPIO3_B7) |
| RK3576 | edp_txm0_pins (GPIO4_C1) \| edp_txm1_pins (GPIO0_B6) |

HPD GPIO :

N'importe quel GPIO peut être choisi pour implémenter la fonction HPD.

```text
&edp0 {
 pinctrl-names = "default";
 pinctrl-0 = <&edp0_hpd>;

 hpd-gpios = <&gpio1 RK_PA5 GPIO_ACTIVE_HIGH>;
};

&pinctrl {
 edp {
   edp0_hpd: edp0-hpd {
    rockchip,pins = <1 RK_PA5 0 &pcfg_pull_none>;
   };
 };
};
```

S'il existe une anomalie où le pilote identifie à tort l'état comme Connecté lorsque les périphériques source et récepteur ne sont pas connectés par un câble, le GPIO correspondant peut être configuré sous forme de menu déroulant pour améliorer la stabilité.

```text
&pinctrl {
 edp {
   edp0_hpd: edp0-hpd {

    rockchip,pins = <1 RK_PA5 0 &pcfg_pull_down>;
   };
 };
};
```

4.1.1.2 Scénario du panneau

```text
&edp0 {
   status = "okay";
   pinctrl-names = "default";

   pinctrl-0 = <&hdmim0_tx0_hpd>;

   ports {
      port@1 {
         reg = <1>;

         edp_out_panel: endpoint {
           remote-endpoint = <&panel_in_edp>;
         };
      };
   };
};
```

4.1.1.3 Scénario de surveillance

L'interface eDP de la plate-forme RK3588/RK3576 peut prendre en charge le mode DP. Lorsqu'il est utilisé comme DP, il est nécessaire de configurer HPD (voir Configuration DTS -HPD).

Voir DTS arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4-v10-hdmi2dp.dts (raison de désignation : puisque HDMI et eDP PHY sont des combinaisons, cette carte convertit directement la prise HDMI en une prise DP pour utiliser eDP comme DP) :

```text
&edp1 {
   pinctrl-names = "default";
   pinctrl-0 = <&hdmim0_tx1_hpd>;

   status = "okay";
};
```

#### 4.1.2 Configuration du DTS physique {#412-phy-dts-configuration}

Pour RK3568/RK3588/RK3576, la configuration PHY DTS est requise, alors que RK3288/RK3399 n'en a pas besoin.

```text
/* RK3568 */
&edp_phy {
      status = "okay";

};

/* RK3588/RK3576 */
&hdptxphy0 {
     status = "okay";
};

&hdptxphy_hdmi0 {
     status = "disabled";
};
```

Sur RK3588 et RK3576, les interfaces eDP et HDMI sont Combo sur le PHY. Lorsque vous utilisez eDP, assurez-vous que les nœuds HDMI PHY correspondants hdptxphy_hdmi0/hdptxphy_hdmi1 sont désactivés.

Sur RK3588 et RK3576, le eDP PHY peut prendre en charge la configuration de Link Training Table pour remplacer les valeurs par défaut, utilisées pour optimiser la qualité du signal et ajuster les indicateurs de diagramme oculaire, etc.

```text
&hdptxphy0 {
      /* Single Vdiff Training Table (optional) */
      training-table = /bits/ 8 <

         /* voltage swing 0, pre-emphasis 0->3 */
         0x0d 0x0a 0x04 0x06 0x00 0x04
         0x0d 0x0a 0x04 0x06 0x00 0x04
         0x0d 0x0a 0x04 0x06 0x00 0x04
         0x0d 0x0a 0x04 0x06 0x00 0x04
         /* voltage swing 1, pre-emphasis 0->2 */
         0x0d 0x0a 0x04 0x06 0x00 0x04
         0x0d 0x0a 0x04 0x06 0x00 0x04
         0x0d 0x0a 0x04 0x06 0x00 0x04
         /* voltage swing 2, pre-emphasis 0->1 */
         0x0d 0x0a 0x04 0x06 0x00 0x04
         0x0d 0x0a 0x04 0x06 0x00 0x04

         /* voltage swing 3, pre-emphasis 0 */
         0x0d 0x0a 0x04 0x06 0x00 0x04
      >;
      status = "okay";
};
```

RK3588 et RK3576 eDP supportent le signal différentiel de la voie P/N Swap fonctionnalité, qui peut être utilisé dans les scénarios de conception matérielle où les signaux P/N de la voie entre Source et Sink sont inversés. La configuration de référence est la suivante:

```text
&hdptxphy0 {
      /* swap lane1 P/N */

      lane-polarity-invert = <0 1 0 0>;
      status = "okay";
};
```

#### 4.1.3 Configuration DTS du panneau {#413-panel-dts-configuration}

Dans le scénario du panneau, le réglage de l'affichage de eDP est transmis par le pilote du panneau. Le pilote utilisé pour le panneau eDP sur la plateforme Rockchip est drivers/gpu/drm/panel/panel-simple.c.

Pour Kernel-5.10 et supérieur, reportez-vous à la documentation sur Documentation/devicetree/bindings/display/panel/panel-simple.yaml.

Pour le noyau-4.19 et les documents ci-dessous, voir la documentation à Documentation/devicetree/bindings/display/panel/simple-panel.txt.

eDP nécessite que la sortie de Panel Timing s’affiche normalement. Pour des informations relatives à la synchronisation, reportez-vous à la section « Description de la synchronisation de numérisation » dans le document « Rockchip_Developer_Guide_DRM_Display_Driver_CN.pdf ».

Les méthodes pour obtenir le timing du panneau comprennent :

Obtention par lecture EDID (méthode recommandée)

Obtention à partir du tableau Spécifications de synchronisation du signal dans la fiche technique du panneau

Contacter le fabricant de l'écran pour obtenir la synchronisation du panneau

Remarque : Pour certains écrans, l'EDID peut être endommagé et illisible. Dans de tels cas, il est suggéré d’obtenir le timing à partir d’autres méthodes.

Il existe deux manières de configurer DTS :

Ne pas configurer le nœud Timing, obtenir le Timing via EDID et sortir (configuration recommandée)

Configuration du nœud Timing, sortie via le Timing fixe configuré

Exigences HPD et délais :

Si vous utilisez la méthode sans configurer le nœud de synchronisation, il est nécessaire de connecter HPD dans la conception matérielle pour éviter les problèmes causés par des anomalies de synchronisation.

Pour la méthode de configuration du nœud Timing, il est également recommandé de connecter HPD

Si HPD n'est pas connecté, il est nécessaire de configurer prepare-delay-ms (contrôle l'intervalle entre la mise sous tension du VCC et le premier accès AUX) pour répondre aux exigences de synchronisation de mise sous tension du panneau.

4.1.3.1 Configuration avec EDID DTS

En prenant le RK3588S EVB1 comme exemple, le DTS correspondant pour le noyau-6.1 est situé à arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi.

```text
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

   port {
      panel_in_edp: endpoint {
         remote-endpoint = <&edp_out_panel>;
      };
   };

};
```

La configuration du pwms pour le nœud de rétroéclairage doit être modifiée en fonction des connexions matérielles réelles, en garantissant que le rétroéclairage est correctement éclairé avant d'afficher les images.

Pour plus de détails, veuillez consulter le document de référence du module PWM Rockchip_Developer_Guide_Linux_PWM_CN.

La configuration de l'alimentation concerne l'alimentation du panneau.

Pour les scénarios dans lesquels le récepteur est anormal, la mise sous et hors tension forcée du panneau ou du pont pour réinitialiser l'appareil est une méthode courante. Assurez-vous que l'alimentation électrique du panneau peut être contrôlée par le contrôleur principal pour la mise sous et hors tension.

Enable-gpios/reset-gpios est utilisé pour la configuration des broches d'activation/réinitialisation du panneau, qui doivent être modifiées en fonction de la conception réelle du circuit matériel.

(Facultatif) La broche d'activation est généralement utilisée pour activer l'alimentation côté écran, et la configuration GPIO dépend de la conception spécifique du circuit d'alimentation.

(Facultatif) La broche de réinitialisation est généralement directement retirée du côté de l'écran et les conditions de déclenchement de la fonction de réinitialisation sont spécifiées dans la fiche technique. La configuration gpio dépend de la conception spécifique du circuit de réinitialisation.

La configuration du délai en ms doit répondre aux exigences de synchronisation pour la mise sous/hors tension et la réinitialisation, comme spécifié dans la fiche technique du panneau.

(Facultatif) activate-delay-ms/disable-delay-ms est utilisé pour le contrôle du retard après l'activation ou avant la désactivation de la broche d'activation.

(Facultatif) reset-delay-ms est utilisé pour le contrôle du retard après avoir activé la broche de réinitialisation.

(Facultatif) prepare-delay-ms/unprepare-delay-ms est utilisé pour le contrôle du délai après la mise sous tension ou avant la mise hors tension de l'alimentation.

(L'explication suivante sur delay-ms est extraite de Documentation/devicetree/bindings/display/panel/panel-simple.yaml)

```text
......
 prepare-delay-ms:
   description: |

    the time (in milliseconds) that it takes for the panel to
    become ready and start receiving video data
 enable-delay-ms:
   description: |
    the time (in milliseconds) that it takes for the panel to
    display the first valid frame after starting to receive
    video data
 disable-delay-ms:
   description: |
    the time (in milliseconds) that it takes for the panel to
    turn the display off (no content is visible)
 unprepare-delay-ms:

   description: |
    the time (in milliseconds) that it takes for the panel
    to power itself down completely
 reset-delay-ms:
   description: |
    the time (in milliseconds) that it takes for the panel to
    reset itself completely
 init-delay-ms:
   description: |
    the time (in milliseconds) that it takes for the panel to
    send init command sequence after reset deassert
......
```

4.1.3.2 Configuration DTS à synchronisation fixe

Avantages de la synchronisation du panneau fixe DTS :

Les interfaces ne lisent plus les informations EDID, évitant ainsi les exceptions causées par des erreurs de lecture EDID.

Les paramètres de synchronisation peuvent être ajustés en fonction des besoins, évitant ainsi les problèmes nécessitant un alignement des pixels ou une division de fréquence spéciale de l'horloge.

Inconvénients de la synchronisation du panneau fixe DTS :

Si la configuration de synchronisation ne répond pas aux exigences du panneau, cela entraînera un échec de formation ou un affichage anormal.

Pour les cas particuliers de certains panneaux, tels que les données EDID désordonnées, les fréquences d'horloge spéciales et la nécessité d'ajuster les paramètres de synchronisation, nous pouvons corriger la configuration du Timing DTS.

La description de la structure display_timing et de ses variables par le cadre DRM se trouve dans include/video/display_timing.h, avec un exemple comme suit:

```text
/*
 * Single "mode" entry. This describes one set of signal timings a display can
 * have in one setting. This struct can later be converted to struct videomode

 * (see include/video/videomode.h). As each timing_entry can be defined as a
 * range, one struct display_timing may become multiple struct videomodes.
 *
 * Example: hsync active high, vsync active low
 *
 *            Active Video
 * Video ______________________XXXXXXXXXXXXXXXXXXXXXXX____________________
 *  |<- sync ->|<- back ->|<----- active ----->|<- front ->|<- sync..
 *  |    |  porch |        |  porch |
 *
 * HSync _|¯¯¯¯¯¯¯¯¯¯¯|___________________________________________|¯¯¯¯¯¯¯¯¯
 *
 * VSync ¯|__________|¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯|_________

 */
struct display_timing {
   struct timing_entry pixelclock;

   struct timing_entry hactive; /* hor. active video */
   struct timing_entry hfront_porch; /* hor. front porch */
   struct timing_entry hback_porch; /* hor. back porch */
   struct timing_entry hsync_len; /* hor. sync len */

   struct timing_entry vactive; /* ver. active video */
   struct timing_entry vfront_porch; /* ver. front porch */
   struct timing_entry vback_porch; /* ver. back porch */

   struct timing_entry vsync_len; /* ver. sync len */

   enum display_flags flags; /* display flags */
};
```

Pour la méthode de calcul des paramètres de base du Timing, reportez-vous à ce qui suit :

htotal = hsync_len + hback_porch + hactif + hfront_porch

hsync_start = hfront_porch + hactive

hsync_end = htotal - hback_porch = hsync_len + hactif + hfront_porch

vtotal = vsync_len + vback_porch + actif + vfront_porch

vsync_start = vfront_porch + vactive

vsync_end = vtotal - vback_porch = vsync_len + actif + vfront_porch

Après avoir obtenu le timing, il est configuré dans le nœud du panneau, et les paramètres de timing seront reconnus et remplis dans la structure display_timing correspondante par le cadre DRM, avec la référence de configuration comme suit:

```text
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

         remote-endpoint = <&edp_out_panel>;
      };
   };
};
```

La valeur de la propriété fréquence d'horloge déterminera la fréquence d'images générée par VOP, et le calcul nécessite les attributs de synchronisation htotal et vtotal du cadre DRM.

Pour les cas particuliers de fréquence d'horloge qui ne peut pas être divisée, vous pouvez essayer de remettre à zéro la valeur numérique et de la conserver dans l'unité MHz pour les tests.

Le calcul du taux d'image peut se référer à la mise en œuvre de la fonction drm_mode_vrefresh() dans drivers/gpu/drm/drm_modes.c, avec le taux d'image indiqué comme fr, la formule de calcul est:

```text
fr = clock / (htotal * vtotal)
```

```text
/**
 * drm_mode_vrefresh - get the vrefresh of a mode

 * @mode: mode
 *
 * Returns:
 * @modes's vrefresh rate in Hz, rounded to the nearest integer. Calculates the
 * value first if it is not yet set.
 */
int drm_mode_vrefresh(const struct drm_display_mode *mode)
{
   unsigned int num, den;


   if (mode->htotal == 0 || mode->vtotal == 0)
      return 0;

   num = mode->clock;
   den = mode->htotal * mode->vtotal;

   if (mode->flags & DRM_MODE_FLAG_INTERLACE)
      num *= 2;
   if (mode->flags & DRM_MODE_FLAG_DBLSCAN)
      den *= 2;
   if (mode->vscan > 1)
      den *= mode->vscan;


   return DIV_ROUND_CLOSEST_ULL(mul_u32_u32(num, 1000), den);
}
EXPORT_SYMBOL(drm_mode_vrefresh);
```

Les propriétés hsync-active/vsync-active/de-active/pixelclk-active détermineront la polarité des signaux de synchronisation hsync/vsync/den et pixelclk (les définitions macro se réfèrent à la section display_flags ci-dessous)

hsync-active = <0>; Indique DISPLAY_FLAGS_HSYNC_LOW, ce qui signifie que le signal HSYNC est faible actif; sinon, c'est DISPLAY_FLAGS_HSYNC_HIGH, ce qui signifie que le signal HSYNC est très actif.

vsync-active = <0>; Indique DISPLAY_FLAGS_VSYNC_LOW, ce qui signifie que le signal VSYNC est faible actif; sinon, il est DISPLAY_FLAGS_VSYNC_HIGH, ce qui signifie que le signal VSYNC est élevé actif.

désactivé = <0> ;

Indique DISPLAY_FLAGS_DE_LOW, ce qui signifie que le signal DEN est faible actif; sinon, c'est DISPLAY_FLAGS_DE_HIGH, ce qui signifie que le signal DEN est élevé actif.

pixelclk-active = <0>; Indique DISPLAY_FLAGS_PIXDATA_NEGEDGE, ce qui signifie que le signal DATA est valide sur le bord de chute de l'horloge; sinon, il est DISPLAY_FLAGS_PIXDATA_POSEDGE, ce qui signifie que le signal DATA est valable sur le bord montant de l'horloge.

4.1.3.2.1 Réécriture du timing via EDID

S'il n'y a aucun nœud de synchronisation configuré dans le nœud du panneau DTS (reportez-vous à la section 4.1.3.1 pour un exemple d'utilisation de la configuration EDID DTS), l'action par défaut consiste à utiliser le canal AUX pour lire les informations EDID du panneau.

Après avoir connecté l'écran, les informations suivantes seront imprimées sur le port série U-Boot :

```text
#Old version code prints other EDID information
Maximum visible display size: 26 cm x 17 cm
Power management features: no active off, no suspend, no standby

Established timings:
Standard timings:
2400x1600 59 Hz (detailed)
Monitor name: LQ123P1JX31
Detailed mode clock 252750 kHz, flags[a]
H: 2400 2448 2480 2560
V: 1600 1603 1613 1646
bus_format: 1009
```

```text
#New version does not print other EDID information
edp@fded0000: detailed mode clock 148500 kHz, flags[5]
   H: 1920 2008 2052 2200

   V: 1080 1084 1089 1125
bus_format: 100a
```

Il est crucial de confirmer que la déclaration suivante n'apparaît pas dans le journal U-Boot ; si c'est le cas, cela indique que le nœud du panneau DTS correspondant est toujours configuré avec Timing, et l'interface ne lira pas les informations EDID :

```text
Using display timing dts
```

A partir des informations ci-dessus, nous pouvons obtenir :

fréquence d'horloge = 252750 kHz

hactive = 2400 hsync_start = 2448 hsync_end = 2480 htotal = 2560

Vactive = 1600 vsync_start = 1603 vsync_end = 1613 vtotal = 1646

drapeaux = 0xa

Correspondant au hsync-active/vsync-active/de-active/pixelclk-active du noeud Timing et à d'autres display_flags.

La définition de display_flags est détaillée dans include/video/display_timing.h:

```text
enum display_flags {
   DISPLAY_FLAGS_HSYNC_LOW = BIT(0),
   DISPLAY_FLAGS_HSYNC_HIGH = BIT(1),

   DISPLAY_FLAGS_VSYNC_LOW = BIT(2),
   DISPLAY_FLAGS_VSYNC_HIGH = BIT(3),

   /* data enable flag */
   DISPLAY_FLAGS_DE_LOW = BIT(4),
   DISPLAY_FLAGS_DE_HIGH = BIT(5),
   /* drive data on pos. edge */
   DISPLAY_FLAGS_PIXDATA_POSEDGE = BIT(6),
   /* drive data on neg. edge */
   DISPLAY_FLAGS_PIXDATA_NEGEDGE = BIT(7),
   DISPLAY_FLAGS_INTERLACED = BIT(8),
   DISPLAY_FLAGS_DOUBLESCAN = BIT(9),
   DISPLAY_FLAGS_DOUBLECLK = BIT(10),
   /* drive sync on pos. edge */
   DISPLAY_FLAGS_SYNC_POSEDGE = BIT(11),

   /* drive sync on neg. edge */
   DISPLAY_FLAGS_SYNC_NEGEDGE = BIT(12),
};
```

bus_format = 1009

Fait référence au format de couleur actuellement utilisé, les détails sont en include/uapi/linux/media-bus-format.h

```text
/* RGB - next is 0x1024 */
#define MEDIA_BUS_FMT_RGB444_1X12 0x1016

#define MEDIA_BUS_FMT_RGB444_2X8_PADHI_BE 0x1001
#define MEDIA_BUS_FMT_RGB444_2X8_PADHI_LE 0x1002
#define MEDIA_BUS_FMT_RGB555_2X8_PADHI_BE 0x1003
#define MEDIA_BUS_FMT_RGB555_2X8_PADHI_LE 0x1004
#define MEDIA_BUS_FMT_RGB565_1X16 0x1017
#define MEDIA_BUS_FMT_BGR565_2X8_BE 0x1005
#define MEDIA_BUS_FMT_BGR565_2X8_LE 0x1006
#define MEDIA_BUS_FMT_RGB565_2X8_BE 0x1007
#define MEDIA_BUS_FMT_RGB565_2X8_LE 0x1008
#define MEDIA_BUS_FMT_RGB666_1X18 0x1009
#define MEDIA_BUS_FMT_RBG888_1X24 0x100e
#define MEDIA_BUS_FMT_RGB666_1X24_CPADHI 0x1015
#define MEDIA_BUS_FMT_RGB666_1X7X3_SPWG 0x1010

#define MEDIA_BUS_FMT_BGR888_1X24 0x1013
#define MEDIA_BUS_FMT_BGR888_3X8 0x101b
#define MEDIA_BUS_FMT_GBR888_1X24 0x1014
#define MEDIA_BUS_FMT_RGB888_1X24 0x100a
#define MEDIA_BUS_FMT_RGB888_2X12_BE 0x100b
#define MEDIA_BUS_FMT_RGB888_2X12_LE 0x100c
#define MEDIA_BUS_FMT_RGB888_3X8 0x101c
#define MEDIA_BUS_FMT_RGB888_3X8_DELTA 0x101d
#define MEDIA_BUS_FMT_RGB888_1X7X4_SPWG 0x1011
#define MEDIA_BUS_FMT_RGB888_1X7X4_JEIDA 0x1012
```

4.1.3.2.2 Basé sur le calcul de la fiche technique

La figure suivante est extraite de l'exemple de fiche technique correspondante du panneau DTS "lg,lp079qx1-sp0v" :

![Chiffre technique de la source (EN, 22)](/docs/rockchip-edp/assets/en-p22-1.webp)

Transcription modifiable du tableau de timing ci-dessus (les notes vierges restent vierges) :

| Article | Descriptif | Symbole | Min. | Typ. | Max. | Unité | Remarque |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DCLK | Fréquence | fCLK | - | 200.02 | - | MHz |  |
| Hsync | Actif | tWHA | - | 1536 | - | tCLK |  |
| Hsync | Période | tHP | - | 1612 | - | tCLK |  |
| Hsync | Largeur-Active | tWH | - | 16 | - | tCLK |  |
| Vsync | Actif | tWVA | - | 2048 | - | tHP |  |
| Vsync | Période | tVP | - | 2068 | - | tHP |  |
| Vsync | Largeur-Active | tWV | - | 4 | - | tHP |  |
| Activation des données | Porche arrière horizontal | tHBP | - | 48 | - | tCLK |  |
| Activation des données | Porche horizontal | tHFP | - | 12 | - | tCLK |  |
| Activation des données | Porche arrière vertical | tVBP | - | 8 | - | tHP |  |
| Activation des données | Porche vertical | tVFP | - | 8 | - | tHP |  |

Selon la configuration de la fiche technique du panneau, les utilisateurs peuvent effectuer un réglage précis dans les plages de seuils supérieur et inférieur spécifiées dans la fiche technique en fonction des exigences spécifiques de l'application.

Se référer aux paramètres de timing calculés fixés dans le nœud de timing du panneau eDP comme mentionné ci-dessus, et la sortie selon le timing spécifié.

### 4.2 Configuration des fonctionnalités {#42-feature-configuration}

#### 4.2.1 Mode d'autotest du panneau {#421-panel-self-test-mode}

Ce mode est généralement utilisé pendant la phase de débogage du Panel. Si le panneau s'affiche anormalement mais s'affiche normalement lorsque le mode d'auto-test du panneau est activé, cela indique que l'extrémité récepteur fonctionne correctement et que le problème doit être confirmé depuis l'extrémité source. Pour plus de détails, consultez Problèmes courants et méthodes d’analyse.

En prenant RK3588S EVB1 arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi comme exemple, le DTS doit ajouter la propriété panneau auto-test au nœud edp :

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi b/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
index 8c1d0f37b8a3..e58dd8aae2ee 100644

--- a/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
@@ -262,6 +262,7 @@ &dp0_sound{
 };

 &edp0 {
+     panel-self-test;
      force-hpd;
      status = "okay";
```

Pour le panneau "lg,lp079qx1-sp0v", le mode Panel Self-Test est un basculement dynamique entre les deux images suivantes :

![Chiffre technique de la source (EN, 23)](/docs/rockchip-edp/assets/en-p23-1.webp)

![Chiffre technique de la source (EN, 24)](/docs/rockchip-edp/assets/en-p24-1.webp)

#### 4.2.2 Mode d'autotest du contrôleur {#422-controller-self-test-mode}

Ce mode est généralement utilisé pendant la phase de débogage du panneau. Si un écran s'affiche anormalement mais s'affiche normalement après avoir activé le mode Auto-Test du Contrôleur, il indique que la chaîne d'affichage du contrôleur eDP - > PHY -> Le panneau est normal. L'analyse doit être effectuée en amont de la chaîne d'affichage, en particulier sur le VOP. Pour l'analyse liée au VOP, vous pouvez vous référer au document Rockchip_Developer_Guide_DRM_Display_Driver_CN.

En prenant l'exemple de RK3588S EVB1 arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi, dans le DTS, le noeud edp doit ajouter la propriété analogiquex, compatible vidéo-bist :

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi b/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi

index 8c1d0f37b8a3..07a9de32f910 100644
--- a/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi
@@ -262,6 +262,7 @@ &dp0_sound{
 };

 &edp0 {
+     analogix,video-bist-enable;
      force-hpd;
      status = "okay";
```

Le mode auto-test du contrôleur eDP affiche l'image suivante par défaut :

![Chiffre technique de la source (EN, 25)](/docs/rockchip-edp/assets/en-p25-1.webp)

#### 4.2.3 Mode PSR {#423-psr-mode}

PSR (Panel Self-Refrash), introduit dans eDP v1.3, est une fonctionnalité optionnelle pour la Source et Sink. Elle ne peut être activée correctement que lorsque la Source et Sink terminent la prise en charge de cette fonctionnalité.

Une fois la fonction PSR activée, lors de scénarios d'affichage statique (par exemple, affichage d'un bureau Android statique), les modules VOP et eDP dans le pipeline d'affichage (VOP -> eDP -> Panel) entreront automatiquement dans un état de faible consommation. Cela réduit efficacement la consommation électrique globale du système. Dans la configuration DTS Kernel-6.1 arch/arm64/boot/dts/rockchip/rk3576-evb1-v10-edp-NE160QAM-NX1.dts, pour un seul écran connecté via eDP -> Panel (NE160QAM-NX1) affichant un bureau statique, l'activation du PSR a donné une réduction moyenne mesurée de la puissance du système d'environ 470mW.

```text
commit 303b0de1b8fd9f33a8cbfa935e0885c53fe9f78c
Author: Damon Ding <damon.ding@rock-chips.com>

Date: Wed Jul 16 14:22:21 2025 +0800

   drm/bridge: analogix_dp: Add &analogix_dp_plat_data.disable_psr to check whether to
disable PSR

   First of all, since the PSR feature can help to reduce the power
   consumption, the Source device, which can support PSR function,
should enable PSR if the PSR capability of Sink device is detected
rather than depending on the user to add 'support-psr' DTS property
manually.


Different platforms that use the same Analogix DP bridge driver may
have different methods for parsing the PSR capability. Therefore, add
a new flag &analogix_dp_plat_data.disable_psr to disable PSR forcely,
which set in the platform side, should be more reasonable.

If the user truly does not want to enable PSR function or the Panel
has something wrong with it, the property 'rockchip,disable-psr' will
be helpful.

Fixes: 9622f2d0f10a ("drm/bridge: analogix_dp: disable PSR feature by default")
Change-Id: Id2fce34857df80de5a1ec97f342709a6e2840ed4

Signed-off-by: Damon Ding <damon.ding@rock-chips.com>
```

Pour la version Kernel qui contient le commit ci-dessus, le pilote d'interface eDP vérifie le support PSR de Sink via le registre DPCD (adresse DP_PSR_SUPPORTat 0x70). Si le Sink prend en charge la fonction, le pilote activera automatiquement la fonctionnalité PSR à la fin de Source. Si vous rencontrez une situation où le DPCD (DP_PSR_SUPPORT) du Sink se lit comme étant un 1 support, mais où la fonction PSR fonctionne anormalement, il est recommandé de confirmer davantage l'état actuel du support PSR avec le fabricant du panneau. En tant que solution de rechange, vous pouvez désactiver de force la fonction PSR en configurant la puce de roche, la propriété-psr disable sous l'edpnode dans l'arborescence des périphériques.

```text
&edp {
   rockchip,disable-psr;

};
```

Si ce commit n'est pas inclus, vous devez activer manuellement la fonction PSR en configurant la propriété support-psr sous le nœud edp :

```text
&edp {
   support-psr;
};
```

#### 4.2.4 Mode connecteur divisé {#424-connector-split-mode}

La fonction de partage de connecteurs fournie par VOP2 est une technologie similaire au mode MIPI Dual Channel, qui permet de diviser la sortie d'un seul port vidéo en deux horizontalement pour conduire deux interfaces identiques/différentes compatibles avec le timing (pour plus de détails, voir la section "Connector-split" du document "Rockchip_Developer_Guide_DRM_Display_Driver_CN").

En prenant comme exemple le double scénario eDP Connector-split, les scénarios d'application sont les suivants:

1. Un seul VP permet de piloter deux écrans eDP compatibles avec le temps.

2. Les deux écrans eDP affichent respectivement les images à gauche et à droite.

3. Le cadre DRM n'enregistre qu'un seul connecteur, et la couche d'application ne peut que requêter le périphérique eDP0.

![Chiffre technique de la source (EN, 27)](/docs/rockchip-edp/assets/en-p27-1.webp)

L'exemple de configuration DTS est Kernel-6.1 arch/arm64/boot/dts/rockchip/rk3588-vehicle-serdes-display-v20.dtsi, avec les configurations clés suivantes :

edp0 et edp1 doivent être sorties sur le même VP, ce qui correspond à activer simultanément edp0_in_vp1 et edp1_in_vp1 dans l'instance.

L'interface affichée à gauche dans la fonction Connector-split doit ajouter la propriété rockchip,split-mode.

```text
&edp0 {
   rockchip,split-mode;
   force-hpd;

   status = "okay";

   ports {
      port@1 {
         reg = <1>;

         edp0_out_i2c5_bu18tl82: endpoint {
           remote-endpoint = <&i2c5_bu18tl82_in_edp0>;
         };
      };
   };
};


&edp0_in_vp0 {
   status = "disabled";
};

&edp0_in_vp1 {
   status = "okay";
};

&edp0_in_vp2 {
   status = "disabled";
};


&edp1 {
   force-hpd;
   status = "okay";

   ports {
      port@1 {
         reg = <1>;

         edp1_out_i2c7_bu18tl82: endpoint {

           remote-endpoint = <&i2c7_bu18tl82_in_edp1>;
         };
      };
   };
};

&edp1_in_vp0 {
   status = "disabled";
};

&edp1_in_vp1 {
   status = "okay";

};

&edp1_in_vp2 {
   status = "disabled";
};
```

#### 4.2.5 Mode double canal {#425-dual-channel-mode}

La fonction Connector-split mappe généralement une seule interface pilotée par VP à deux écrans/moniteurs, tandis que pour les scénarios dans lesquels deux interfaces identiques pilotent un seul écran/moniteur, la propriété rockchip, dual-channel de l'interface d'affichage gauche doit être activée.

![Chiffre technique de la source (EN, 28)](/docs/rockchip-edp/assets/en-p28-1.webp)

Le mode Dual-channel peut être compris comme un sous-ensemble de la fonction Connector-split, partageant le même mécanisme de mise en œuvre. La différence réside dans le fait que lorsque le connecteur gauche est mappé, le timing doit être configuré pour correspondre au timing de sortie réel du VP, alors que lorsque la propriété de mode partagé est activée, elle est configurée pour être la moitié du timing réel du VP.

En prenant comme exemple un module de panneau eDP de 8 voies 3840x2160@144Hz, la cartographie des données requise par la feuille de données est la suivante:

| Zone | Voie | Flux de données |
| --- | --- | --- |
| Gauche | Voie 0 | Pixels 1,5,9, ...... ,1913,1917 |
|  | Voie 1 | Pixels 2,6,10, ...... ,1914,1918 |
|  | Voie 2 | Pixels 3,7,11, ...... ,1915,1919 |
|  | Voie 3 | Pixels 4,8,12, ...... ,1916,1920 |
| À droite | Voie 4 | Pixels 1921,1925,1929, ...... ,3833,3837 |
|  | Voie 5 | Pixels 1922,1926,1930, ...... ,3834,3838 |
|  | Voie 6 | Pixels 1923,1927,1931, ...... ,3835,3839 |
|  | Voie 7 | Pixels 1924,1928,1932, ...... ,3836,3840 |

Le RK3588 prend en charge un seul eDP à 4 voies pour 3840x2160@60Hz, et 8 voies pour 3840x2160@144Hz peuvent être réalisées par la fonction Dual-channel. Un exemple de DTS est situé à arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4-v10-edp-8lanes-M280DCA.dts, avec les configurations de clés comme suit:

edp0 et edp1 doivent sortir à partir du même VP, ce qui permet à la fois edp0_in_vp0 et edp1_in_vp0 dans l'instance d'exemple.

La propriété rockchip,dual-channel doit être ajoutée à l'interface de l'écran de gauche dans la fonction Dual-channel.

```text
/ {
   panel-edp {
      compatible = "simple-panel";

      backlight = <&backlight>;
      power-supply = <&vcc3v3_edp>;
      enable-gpios = <&gpio4 RK_PC1 GPIO_ACTIVE_HIGH>;
      prepare-delay-ms = <120>;
      enable-delay-ms = <120>;
      unprepare-delay-ms = <120>;
      disable-delay-ms = <120>;

      display-timings {
         native-mode = <&timing_4kp144>;
         timing_4kp144: timing0 {
           clock-frequency = <1360800000>;

           hactive = <3840>;
           vactive = <2160>;
           hfront-porch = <160>;
           hsync-len = <40>;
           hback-porch = <160>;
           vfront-porch = <40>;
           vsync-len = <10>;
           vback-porch = <40>;
           hsync-active = <0>;
           vsync-active = <0>;
            de-active = <0>;
            pixelclk-active = <0>;
         };


         timing_4kp120: timing1 {
            clock-frequency = <1188000000>;
            hactive = <3840>;
            vactive = <2160>;
            hfront-porch = <240>;
            hsync-len = <80>;
            hback-porch = <240>;
            vfront-porch = <40>;
            vsync-len = <10>;
            vback-porch = <40>;
            hsync-active = <0>;

            vsync-active = <0>;
            de-active = <0>;
            pixelclk-active = <0>;
         };
      };

      ports {
         #address-cells = <1>;
         #size-cells = <0>;

         port@0 {
            reg = <0>;
            panel_in_edp0: endpoint {

               remote-endpoint = <&edp0_out_panel>;
            };
         };

         port@1 {
            reg = <1>;
            panel_in_edp1: endpoint {
               remote-endpoint = <&edp1_out_panel>;
            };
         };
      };
   };

};

&edp0 {
   force-hpd;
   status = "okay";
   dual-channel;

   ports {
      port@1 {
         reg = <1>;

         edp0_out_panel: endpoint {
            remote-endpoint = <&panel_in_edp>;
         };
      };
   };

};

&edp0 {
   force-hpd;
   rockchip,dual-channel;
   rockchip,data-swap;
   status = "okay";

   ports {
      port@1 {
         reg = <1>;


         edp0_out_panel: endpoint {
            remote-endpoint = <&panel_in_edp0>;
         };
      };
   };
};

&edp0_in_vp0 {
   status = "okay";
};

&edp0_in_vp1 {
   status = "disabled";

};

&edp0_in_vp2 {
   status = "disabled";
};

&edp1 {
   force-hpd;
   status = "okay";

   ports {
      port@1 {

         reg = <1>;

         edp1_out_panel: endpoint {
            remote-endpoint = <&panel_in_edp1>;
         };
      };
   };
};

&edp1_in_vp0 {
   status = "okay";
};
&edp1_in_vp1 {
   status = "disabled";
};


&edp1_in_vp2 {
   status = "disabled";
};
```

## 5. Techniques courantes de débogage {#5-common-debugging-techniques}

### 5.1 Vérifier l'état du connecteur DRM {#51-check-drm-connector-status}

En prenant RK3588S EVB1 comme exemple, se référer au fichier DTS correspondant situé à arch/arm64/boot/dts/rockchip/rk3588s-evb1-lp4x.dtsi.

Sous Linux, vous pouvez voir les périphériques DRM enregistrés dans le répertoire /sys/class/drm. Comme indiqué dans les journaux ci-dessous, card0 représente le périphérique Display-Soussystem pour la plateforme Rockchip, tandis que card0-DP-1 et card0-eDP-1 correspondent respectivement au périphérique d'interface DP et eDP.

```text
console:/ # cat /sys/class/drm/
card0-DP-1/   card0-eDP-1/   card1/        renderD129/
card0-Writeback-1/ card0/    renderD128/   version
```

En prenant comme exemple la carte0-eDP-1, son répertoire contient le contenu suivant:

```text
console:/ # ls /sys/class/drm/card0-eDP-1/
device dpms edid enabled modes power status subsystem uevent
```

dpms : l'état d'alimentation de l'appareil.

```text
console:/ # cat /sys/class/drm/card0-eDP-1/dpms
On
```

edid : informations EDID obtenues à partir du périphérique Sink.

Il peut être analysé à l'aide de la commande edid-decode :

```text
console:/ # edid-decode /sys/class/drm/card0-eDP-1/edid
edid-decode (hex):


00 ff ff ff ff ff ff 00 16 83 00 00 00 00 00 00
04 17 01 00 a5 10 0c 78 06 ef 05 a3 54 4c 99 26
0f 50 54 00 00 00 01 01 01 01 01 01 01 01 01 01
01 01 01 01 01 01 ea 4e 00 4c 60 00 14 80 0c 10
84 00 78 a0 00 00 00 18 00 00 00 10 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 fe 00 4c
50 30 37 39 51 58 31 2d 53 50 30 56 00 00 00 fc
00 43 6f 6c 6f 72 20 4c 43 44 0a 20 20 20 00 3f

----------------

Block 0, Base EDID:
 EDID Structure Version & Revision: 1.0
 Vendor & Product Identification:
   Manufacturer: ETC
   Model: 0
   Made in: week 4 of 2013
 Basic Display Parameters & Features:
   Digital display
   Maximum image size: 16 cm x 12 cm
   Gamma: 2.20
   Monochrome or grayscale display
   Default (sRGB) color space is primary color space

   First detailed timing is the preferred timing
 Color Characteristics:
   Red : 0.6396, 0.3300
   Green: 0.2998, 0.6005
   Blue : 0.1484, 0.0585
   White: 0.3134, 0.3291
 Established Timings I & II: none
 Standard Timings: none
 Detailed Timing Descriptors:
   DTD 1: 1536x2048 60.600861 Hz 3:4 125.323 kHz 202.020000 MHz (120
mm x 160 mm)
            Hfront 12 Hsync 16 Hback 48 Hpol N
            Vfront 8 Vsync 4 Vback 8 Vpol N

   Dummy Descriptor:
   Alphanumeric Data String: 'LP079QX1-SP0V'
   Display Product Name: 'Color LCD'
Checksum: 0x3f
```

Si l'outil edid-decode n'est pas pris en charge dans le SDK actuel, vous pouvez l'enregistrer sous forme de fichier binaire, puis l'analyser :

```text
cat /sys/class/drm/card0-eDP-1/edid > /data/edid.bin
```

L'EDID du Panel "lg,lp079qx1-sp0v" analysé via le site Web https://hverkuil.home.xs4all.nl/edid-decode/edid-decode.html donne les résultats suivants :

```text
edid-decode (hex):

00 ff ff ff ff ff ff 00 16 83 00 00 00 00 00 00

04 17 01 00 a5 10 0c 78 06 ef 05 a3 54 4c 99 26
0f 50 54 00 00 00 01 01 01 01 01 01 01 01 01 01
01 01 01 01 01 01 ea 4e 00 4c 60 00 14 80 0c 10
84 00 78 a0 00 00 00 18 00 00 00 10 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 fe 00 4c
50 30 37 39 51 58 31 2d 53 50 30 56 00 00 00 fc
00 43 6f 6c 6f 72 20 4c 43 44 0a 20 20 20 00 3f

----------------
Block 0, Base EDID:
  EDID Structure Version & Revision: 1.0
  Vendor & Product Identification:

   Manufacturer: ETC
   Model: 0
   Made in: week 4 of 2013
  Basic Display Parameters & Features:
   Digital display
   Maximum image size: 16 cm x 12 cm
   Gamma: 2.20
   Monochrome or grayscale display
   Default (sRGB) color space is primary color space
   First detailed timing is the preferred timing
  Color Characteristics:
   Red : 0.6396, 0.3300

   Green: 0.2998, 0.6005
   Blue : 0.1484, 0.0585
   White: 0.3134, 0.3291
  Established Timings I & II: none
  Standard Timings: none
  Detailed Timing Descriptors:
   DTD 1: 1536x2048 60.600861 Hz 3:4 125.323 kHz 202.020000 MHz (120
mm x 160 mm)
             Hfront 12 Hsync 16 Hback 48 Hpol N
             Vfront 8 Vsync 4 Vback 8 Vpol N
   Dummy Descriptor:
   Alphanumeric Data String: 'LP079QX1-SP0V'
   Display Product Name: 'Color LCD'

Checksum: 0x3f

----------------
Preferred Video Timing if only Block 0 is parsed:
  DTD 1: 1536x2048 60.600861 Hz 3:4 125.323 kHz 202.020000 MHz (120
mm x 160 mm)
             Hfront 12 Hsync 16 Hback 48 Hpol N
             Vfront 8 Vsync 4 Vback 8 Vpol N

----------------
Native Video Resolution:
  1536x2048


----------------
edid-decode SHA: dc3a7b9f5453 2025-04-29 13:26:06

Warnings:

Block 0, Base EDID:
  EDID Structure Version & Revision: EDID 1.0 is deprecated, do not use.

Failures:

Block 0, Base EDID:
 Basic Display Parameters & Features: Digital Video Interface Standard set to
reserved value 0x25.
 Basic Display Parameters & Features: sRGB is signaled, but the chromaticities

do not match.
 Detailed Timing Descriptor #1: Mismatch of image size 120x160 mm vs display
size 160x120 mm.
 Display Descriptor #2: Has descriptor blocks other than detailed timings.
 Display Descriptor #3: Has descriptor blocks other than detailed timings.
 Display Descriptor #4: Has descriptor blocks other than detailed timings.
EDID:
 Base EDID: The DTD max image size is 120x160mm, which is larger than the
display size 160.0x120.0mm.

EDID conformity: FAIL
```

activé : l'état activé de l'appareil.

```text
console:/ # cat /sys/class/drm/card0-eDP-1/enabled
enabled
```

modes : la liste des résolutions prises en charge.

```text
console:/ # cat /sys/class/drm/card0-eDP-1/modes
1536x2048
```

status : L’état de connexion de l’appareil.

```text
cat /sys/class/drm/card0-eDP-1/status
connected
```

### 5.2 Affichage des registres du contrôleur/PHY {#52-viewing-controllerphy-registers}

Les adresses de base du contrôleur/PHY pour diverses plateformes eDP sont les suivantes:

|  | RK3288 | RK3399 | RK3568 | RK3588 | RK3576 |
| --- | --- | --- | --- | --- | --- |
| Contrôleur | 0xff970000 | 0xff970000 | 0xfe0c0000 | 0xfdec0000/0xfded0000 | 0x27dc0000 |
| PHY | 0xff970600 | 0xff970600 | 0xfdcb0000 | 0xfed60000/0xfed70000 | 0x2b000000 |

Instruction pour le déverrouillage des registres de contrôleur (en utilisant RK3576 comme exemple) :

```text
io -4 -l 0x400 0x27dc0000
```

Les instructions pour vider les registres PHY varient selon la plate-forme :

RK3288/RK3399

```text
io -4 -l 0x200 0xff970600
```

RK3568

```text
io -4 -l 0x100 0xfdcb0000
```

RK3588/RK3576

```text
cat /sys/kernel/debug/regmap/2b000000.phy/registers
```

### 5.3 Vérification de l'état de la VOP {#53-checking-vop-status}

Pour plus de détails, consultez la section « Dumping the Current Display Status » du document « Rockchip_Developer_Guide_DRM_Display_Driver_CN ».

### 5.4 Affichage de la configuration de l'horloge {#54-viewing-clock-configuration}

Pour plus d'informations, reportez-vous à la section « Affichage de l'horloge d'affichage en cours » du document « Rockchip_Developer_Guide_DRM_Display_Driver_CN ».

### 5.5 Interrupteur forcé eDP {#55-forced-switch-edp}

En prenant la plate-forme RK3576 comme exemple, le chemin d'affichage eDP peut être activé ou désactivé de force en utilisant le nœud d'état introduit dans "Vérifier l'état du connecteur DRM":

```text
console:/ # echo off > /sys/class/drm/card0-eDP-1/status
console:/ # [ 480.579852][ T333] rockchip-vop2 27d00000.vop:

[drm:vop2_crtc_atomic_disable] Crtc atomic disable vp1
[ 480.589443][ T333] [WLAN_RFKILL]: wlan_early_suspend :enter
......
console:/ # echo on > /sys/class/drm/card0-eDP-1/status
console:/ # [ 503.199908][ T333] [WLAN_RFKILL]: wlan_late_resume :enter
[ 503.199952][ T333] rockchip-vop2 27d00000.vop: [drm:vop2_crtc_atomic_enable] Update mode
to 1536x2048p60, type: 14(if:eDP0, flag:0x0) for vp1 dclk: 200000000
[ 503.200223][ T333] rockchip-vop2 27d00000.vop: [drm:vop2_crtc_atomic_enable] set
dclk_vp1 to 200000000, get 200000000
```

### 5.6 Lecture et écriture du DPCD {#56-reading-and-writing-dpcd}

La lecture et l'écriture DPCD est implémentée par drm_dp_aux_dev, et les détails du pilote peuvent être trouvés dans /drivers/gpu/drm/drm_dp_aux_dev.c.

Après avoir activé l'option de configuration CONFIG_DRM_DP_AUX_CHARDEV, DPCD peut être lu et écrit avec les commandes suivantes :

Lecture des valeurs de 16 registres DPCD commençant à l'adresse 0x00000

```text
console:/ # dd if=/dev/drm_dp_aux0 bs=1 skip=$((0x00000)) count=16 status=none | od -tx1
0000000 11 06 84 41 00 00 01 c0 02 00 00 00 0f 03 00 00
0000020
```

Si : Spécifie le nœud aux. Lorsque deux interfaces eDP sont enregistrées, il y aura deux nœuds /dev/drm_dp_aux0 et /dev/drm_dp_aux1 disponibles pour utilisation.

sauter : configure l'adresse de départ des registres DPCD.

count : configure le nombre de registres DPCD à lire.

Ecrire les valeurs 0x0a et 0x80 dans deux registres DPCD commençant à 0x100

```text
console:/ # echo -e -n "\x0a\x80" | dd of=/dev/drm_dp_aux0 bs=1 seek=$((0x100)) count=2
status=none
```

de: Spécifie le nœud aux. Lorsque deux interfaces eDP sont enregistrées, il y aura deux nœuds /dev/drm_dp_aux0 et /dev/drm_dp_aux1 disponibles pour utilisation.

seek : configure l’adresse de départ des registres DPCD.

count : configure le nombre de registres DPCD à écrire.

### 5.7 Ajustement des catégories de journaux DRM {#57-adjusting-drm-log-categories}

Pour une explication de l'interprétation par DRM des niveaux du journal de débogage, voir drivers/gpu/drm/drm_print.c

```text
/*
 * __drm_debug: Enable debug output.
 * Bitmask of DRM_UT_x. See include/drm/drm_print.h for details.

 */
unsigned long __drm_debug;
EXPORT_SYMBOL(__drm_debug);

MODULE_PARM_DESC(debug, "Enable debug output, where each bit enables a debug category.\n"
"\t\tBit 0 (0x01) will enable CORE messages (drm core code)\n"
"\t\tBit 1 (0x02) will enable DRIVER messages (drm controller code)\n"
"\t\tBit 2 (0x04) will enable KMS messages (modesetting code)\n"
"\t\tBit 3 (0x08) will enable PRIME messages (prime code)\n"
"\t\tBit 4 (0x10) will enable ATOMIC messages (atomic code)\n"
"\t\tBit 5 (0x20) will enable VBL messages (vblank code)\n"
"\t\tBit 7 (0x80) will enable LEASE messages (leasing code)\n"

"\t\tBit 8 (0x100) will enable DP messages (displayport code)");
```

Vous pouvez ajuster les catégories de DRM Log au besoin. Si vous voulez afficher les impressions liées à la lecture/écriture de DPCD, entrez la commande suivante :

```text
echo 0x100 > /sys/module/drm/parameters/debug
```

Vous pouvez également modifier directement la valeur de la variable __drm_debug susmentionnée (note : cette méthode n'est pas applicable aux SDK de la version GKI) :

```text
diff --git a/drivers/gpu/drm/drm_print.c b/drivers/gpu/drm/drm_print.c
index 5b93c11895bb..8da96cde8308 100644
--- a/drivers/gpu/drm/drm_print.c

+++ b/drivers/gpu/drm/drm_print.c
@@ -39,7 +39,7 @@
 * __drm_debug: Enable debug output.
 * Bitmask of DRM_UT_x. See include/drm/drm_print.h for details.
 */
-unsigned long __drm_debug;
+unsigned long __drm_debug = 0x100;
 EXPORT_SYMBOL(__drm_debug);
```

## 6. Foire aux questions {#6-frequently-asked-questions}

### 6.1 Méthode de calcul de la bande passante {#61-bandwidth-calculation-method}

Calculez la bande passante que chaque voie de eDP doit supporter sous un mode d'affichage spécifié, en utilisant la formule suivante :

```text
bandwidth_per_lane = pixel_clk * bit_per_pixel * 1.25 / lane_count
```

Ici, bit_per_pixel représente le nombre de bits par pixel, 1,25 est l'efficacité d'encodage des données pour les voies comme stipulé par le protocole eDP, et lane_count est le nombre de voies disponibles. Le résultat calculé, bandwith_per_lane, est la bande passante minimale requise par la voie. Si le taux de Lane actuel est inférieur à la bande passante minimale requise, le mode d'affichage clk correspondant sera filtré par le pilote eDP.

Par exemple, pour un écran à 2 voies, une résolution de 2K@60Hz et un pixel clk de 297MHz, utilisant le format RGB888 nécessite une bande passante minimale par voie de :

```text
bandwidth_per_lane = 297 * 24 * 1.25 / 2 = 4.46 Gbps/lane
```

Reportez-vous à l'introduction dans les fonctionnalités pour déterminer que les plateformes RK3399/RK3588/RK3576 peuvent prendre en charge cet écran, alors que RK3288/RK3568 ne le prend pas en charge.

### 6.2 Problèmes de précision DCLK {#62-dclk-accuracy-issues}

Au cours de l'étape U-Boot, confirmer s'il y a une divergence entre le DCLK prévu et le DCLK réel en examinant le journal suivant (en utilisant RK3588S EVB1 comme exemple):

```text
edp@fdec0000: detailed mode clock 200000 kHz, flags[a] //expected dclk rate
   H: 1536 1548 1564 1612
   V: 2048 2056 2060 2068

bus_format: 100e
VOP update mode to: 1536x2048p60, type: eDP0 for VP2
VP2 set crtc_clock to 200000KHz         //actual dclk rate
```

Lors de l'étape Kernel, la confirmation se fait en exécutant la commande cat /sys/kernel/debug/dri/0/summary :

```text
console:/ # cat /sys/kernel/debug/dri/0/summary
Video Port1: DISABLED
Video Port2: ACTIVE

   Connector:eDP-1 Encoder: TMDS-463
      bus_format[100a]: RGB888_1X24
      overlay_mode[0] output_mode[f] SDR[0] color-encoding[BT.709] color-range[Full]
   Display mode: 1536x2048p60
      dclk[200000 kHz] real_dclk[200000 kHz] aclk[500000 kHz] type[48] flag[a]
//dclk[expected] real_dclk[actual]
      H: 1536 1548 1564 1612
      V: 2048 2056 2060 2068
      Fixed H: 1536 1548 1564 1612
      Fixed V: 2048 2056 2060 2068
   Cluster2-win0: ACTIVE
      win_id: 4
      format: AB24 little-endian (0x34324241)_AFBC-16x16 pixel_blend_mode[0]

glb_alpha[0xff]
      color: SDR[0] color-encoding[BT.709] color-range[Full]
      rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
      csc: y2r[0] r2y[0] csc mode[0]
      zpos: 0
      src: pos[0, 0] rect[1536 x 2048]
      dst: pos[0, 0] rect[1536 x 2048]
      buf[0]: addr: 0x00000000f16bb000 pitch: 6144 offset: 0
```

S ' il y a une différence entre la valeur réelle de la DCLK et la valeur prévue, d ' abord confirmer si la DCLK effectivement attribuée satisfait aux prescriptions conformément à la fiche technique du Comité. Si elle satisfait aux exigences de la fiche technique, affiche normalement et le taux d'encadrement est comme prévu, l'écart peut être ignoré:

Les panneaux eDP ont généralement une certaine tolérance pour Pixel Clock, et peuvent s'afficher normalement et maintenir le taux d'image dans une certaine plage d'erreurs.

La LPL de chaque plateforme de puce est limitée et ne peut garantir une répartition précise de DCLK pour chaque module. En principe, la "division de fréquence la plus proche" est assurée, pour plus de détails voir le document Rockchip_Developer_Guide_Clock_CN.

Si le fabricant de l'écran a confirmé que le panneau est très sensible à la précision de l'horloge Pixel et que des anomalies d'affichage sont survenues en raison de la divergence entre la DCLK réelle et la valeur attendue, veuillez consulter la section VOP Platform DCLK Clock du document Rockchip_Developer_Guide_DRM_Display_Driver_CN pour configurer la DCLK VOP/VP correspondante en une PLL exclusive pour assurer la précision.

### 6.3 Analyse et résolution des erreurs AUX {#63-aux-error-analysis-and-resolution}

```text
/* DEMO1 */
[  11.591242] Rockchip-dp fe0c0000.edp: AUX CH error occurred: 0x2 (1)
[  11.592663] Rockchip-dp fe0c0000.edp: AUX CH error occurred: 0x2 (1)

[  11.594057] Rockchip-dp fe0c0000.edp: AUX CH error occurred: 0x2 (1)
/* DEMO2 */
console:/ # dmesg | grep edp
[ 3.236549] Rockchip-dp fdec0000.edp: failed to read max link rate
[ 3.260422] Rockchip-dp fdec0000.edp: failed to read max link rate
[ 3.284163] Rockchip-dp fdec0000.edp: failed to read max link rate
```

Vérifiez et confirmez les aspects suivants :

#### 6.3.1 Vérifier la configuration PHY {#631-check-phy-configuration}

Se référer à la configuration PHY DTS, assurez-vous que les nœuds PHY correspondant à eDP0/eDP1 sont correctement activés.

#### 6.3.2 Configuration du panneau de contrôle {#632-check-panel-configuration}

Reportez-vous à Configuration du Panel DTS pour vous assurer que toutes les configurations du Panel DTS sont conformes aux exigences de la fiche technique.

De plus, vérifier que la configuration de la puissance satisfait aux exigences du panneau (les exigences spécifiques se rapportent à la fiche de données du panneau), comme indiqué dans le document Rockchip_Developer_Guide_Linux_IO_DOMAIN_CN.

Il est important de noter qu'il est recommandé que l'alimentation du panneau soit contrôlée par le contrôleur principal, ce qui permet des solutions de réinitialisation dans des cas exceptionnels.

#### 6.3.3 Confirmer l'état du HPD et la séquence de mise sous tension {#633-confirm-hpd-status-and-power-on-sequence}

Assurez-vous de la méthode de configuration de HPD (voir Configuration HPD), choisissez-en une parmi Force HPD, Function Pin HPD et GPIO HPD.

Forcer le HPD

En mode Force HPD, puisqu'il n'y a pas de signal HPD pour notifier l'état prêt de l'extrémité récepteur à l'extrémité source, il peut y avoir des situations où la séquence de mise sous tension ne répond pas aux exigences de la fiche technique.

La configuration de la synchronisation doit se référer à la section Configuration DTS du panneau pour confirmer les paramètres activer-delay-ms/reset-delay-ms/prepare-delay-ms/unprepare-delay-ms/disable-delay-ms à l'aide d'un oscilloscope.

![Chiffre technique de la source (EN, 41)](/docs/rockchip-edp/assets/en-p41-1.webp)

Pour les cas où toutes les exigences de synchronisation sont remplies selon la fiche technique mais où il y a encore des erreurs AUX, vous pouvez étendre de manière appropriée T3 (comme indiqué sur la figure, dépassant même le ≤ 200 requis), c'est-à-dire, préparation-délai-ms, pour garantir que l'extrémité du récepteur est prête avant que la source n'initie la communication AUX, comme :

```text
&panel {
   prepare-delay-ms = <500>;
}
```

GPIO HPD

En mode GPIO HPD, en plus des contrôles de séquence de puissance susmentionnés, il est également nécessaire de confirmer si le NIP HPD désigné est occupé par d'autres modules. Vous pouvez utiliser la commande cat /d/gpio pour confirmer :

```text
console:/ # cat /d/gpio
gpiochip1: GPIOs 32-63, parent: platform/ff730000.gpio1, gpio1:
 gpio-33 (            |?              ) out lo

 gpio-34 (            |int-n          ) in hi
 gpio-45 (            |enable         ) out lo
 gpio-46 (            |vsel           ) out lo
 gpio-49 (            |vsel           ) out lo
 gpio-50 (            |vbus-5v        ) out lo
 gpio-55 (            |reset          ) out lo
... ...
gpiochip5: GPIOs 511-511, parent: platform/rk805-pinctrl, rk817-gpio, can sleep:
```

De plus, GPIO HPD peut également garantir une reconnaissance stable du signal HPD via la configuration déroulante des broches, reportez-vous à la configuration HPD.

#### 6.3.4 Vérifier la conception du matériel AUX {#634-check-aux-hardware-design}

Confirmer si les pôles positifs et négatifs des lignes différentielles AUX sont inversés. Si la conception du matériel a été inversée en raison de la surveillance, veuillez consulter les modifications suivantes :

U-Boot :

```text
diff --git a/drivers/video/drm/analogix_dp_reg.c b/drivers/video/drm/analogix_dp_reg.c
index 292a5076705..373189e9157 100644

--- a/drivers/video/drm/analogix_dp_reg.c
+++ b/drivers/video/drm/analogix_dp_reg.c
@@ -1241,7 +1241,7 @@ ssize_t analogix_dp_aux_transfer(struct drm_dp_aux *aux, struct
drm_dp_aux_msg *
      }

      /* Enable AUX CH operation */
-     reg = AUX_EN;
+     reg = AUX_EN | 0x4;

      /* Zero-sized messages specify address-only transactions. */
      if (msg->size < 1)
```

Noyau :

```text
diff --git a/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c b/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c
index 810b5a2f6041..2dbde10033c5 100644

--- a/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c
+++ b/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c
@@ -1202,7 +1202,7 @@ ssize_t analogix_dp_transfer(struct analogix_dp_device *dp,
      }

      /* Enable AUX CH operation */
-     reg = AUX_EN;
+     reg = AUX_EN | 0x4;

      /* Zero-sized messages specify address-only transactions. */
      if (msg->size < 1)
```

Pour les versions eDP v1.2 et supérieures de la conception matérielle de lien AUX, les résistances de traction et de retrait sur les lignes différentielles AUX doivent être supprimées. S'il y a encore des exceptions d'erreur AUX, vous pouvez essayer de réduire la capacité de série des lignes de signal AUX.

### 6.4 Analyse des erreurs et solutions pour la formation des liens {#64-error-analysis-and-solutions-for-link-training}

Les erreurs de formation de lien eDP sont les suivantes :

```text
# Link Training CR(Clock Recovery) phase failure
[ 1410.198900][ T318] rockchip-dp fdec0000.edp: CR Max reached (0,3,0)

[ 1410.202213][ T318] rockchip-dp fdec0000.edp: LT CR failed!
[ 1410.202227][ T318] rockchip-dp fdec0000.edp: eDP link training failed (-5)
[ 1410.202238][ T318] rockchip-dp fdec0000.edp: unable to do link train, ret=-5

# Link Training EQ(Channel Equalization) phase failure
[ 6673.100385][ T318] rockchip-dp fdec0000.edp: EQ Max loop
[ 6673.101511][ T318] rockchip-dp fdec0000.edp: LT EQ failed!
[ 6673.101515][ T318] rockchip-dp fdec0000.edp: eDP link training failed (-5)
[ 6673.101517][ T318] rockchip-dp fdec0000.edp: unable to do link train, ret=-5
[ 6673.101522][ T318] [drm:analogix_dp_bridge_atomic_enable] ERROR dp commit error, ret = -5
[ 6673.101533][ T318] rockchip-dp fdec0000.edp: failed to set bridge, retry: 0
```

Le code de boucle principal pour la formation de liaison eDP est approximativement comme suit, avec des variations entre les différentes versions:

```text
while (!retval && !training_finished) {
   switch (dp->link_train.lt_state) {

      case START:
         retval = analogix_dp_link_start(dp);
         if (retval)
           dev_err(dp->dev, "LT link start failed!\n");
         break;
      case CLOCK_RECOVERY:
         retval = analogix_dp_process_clock_recovery(dp);
         if (retval)
           dev_err(dp->dev, "LT CR failed!\n");
         break;
      case EQUALIZER_TRAINING:
         retval = analogix_dp_process_equalizer_training(dp);

         if (retval)
           dev_err(dp->dev, "LT EQ failed!\n");
         break;
      case FINISHED:
         training_finished = 1;
         break;
      case FAILED:
         return -EREMOTEIO;
   }
}
```

La formation de liaison eDP peut être divisée en trois étapes dans le pilote : START, CLOCK_RECOVERY et EQUALIZER_TRAINING :

START : Initialisation des paramètres de démarrage de l’entraînement.

CLOCK_RECOVERY: Recovery de l'horloge de lien.

EQUALIZER_TRAINING: Équilibration des liens.

La phase où Link Training échoue peut être déterminée à partir du journal.

#### 6.4.1 Confirmer la prise en charge du protocole du panneau {#641-confirm-panel-protocol-support}

Comparer la prise en charge du protocole pour l'interface eDP sur les plateformes RK comme décrit dans la section Caractéristiques fonctionnelles avec la version du protocole indiquée dans la feuille de données du panneau eDP. La version du protocole supportée par l'interface eDP doit être supérieure ou égale à la version du protocole du panneau.

#### 6.4.2 Vérification de la conception matérielle du lien principal {#642-checking-main-link-hardware-design}

Assurez-vous que chaque voie de lien principal a une correspondance individuelle aux extrémités Source et Sink. S'il y a une erreur dans la conception du matériel, veuillez consulter les ajustements suivants pour modifier la correspondance de Lanes :

```text
&edp0 {
   data-lanes = <3 2 1 0>;

};
```

Vérifiez que la conception matérielle du Main Link est conforme aux spécifications. Consultez le guide officiel de conception matérielle de la plate-forme RK, par exemple le « Guide de conception matérielle du matériel Rockchip RK3576 » pour RK3576.

#### 6.4.3 Vérification de la conformité du câble d'écran et de l'interface sur le matériel {#643-checking-the-screen-cable-and-interface-on-hardware-for-compliance}

Les spécifications et normes relatives aux câbles et interfaces de blindage doivent être confirmées auprès du fabricant de l'écran. Les exigences courantes incluent :

La longueur du câble de l'écran ne doit pas dépasser 30 cm

Le câble d'écran doit avoir une conception de blindage sur le matériel

La connexion entre le câble de l'écran et l'interface doit être correcte et stable

#### 6.4.4 Confirmation de l'état du HPD et de la séquence de mise sous tension {#644-confirming-hpd-status-and-power-up-sequence}

Comme mentionné précédemment dans « Confirmation de l'état du HPD et de la séquence de mise sous tension ».

#### 6.4.5 Modifier la configuration de la préaccentuation et de l'oscillation de tension {#645-modify-pre-emphasis-and-voltage-swing-configuration}

Les configurations PE (pré-accenthèse, pré-accenthèse) et VS (Voltage Swing, voltage swing) sont des facteurs importants qui affectent la qualité des signaux eDP. La combinaison de leurs configurations est la suivante:

| Niveau d'oscillation de tension | Niveau 0 de pré-accentuation Vdiff_pre_pp | Niveau 1 de pré-accentuation Vdiff_pre_pp | Niveau 2 de pré-accentuation Vdiff_pre_pp | Niveau 3 de pré-accentuation Vdiff_pre_pp |
| --- | --- | --- | --- | --- |
| 0 | Obligatoire | Obligatoire | Obligatoire | Facultatif |
| 1 | Obligatoire | Obligatoire | Obligatoire | Non autorisé |
| 2 | Obligatoire | Obligatoire | Non autorisé | Non autorisé |
| 3 | Facultatif | Non autorisé | Non autorisé | Non autorisé |

6.4.5.1 Modifier la configuration initiale

Le protocole eDP spécifie la configuration initiale comme PE Level 0/ VS Level 0. Différentes combinaisons peuvent être tentées en modifiant la configuration initiale PE/VS suivante, avec les paramètres définis comme suit:

```text
# define DP_TRAIN_MAX_SWING_REACHED (1 << 2)
# define DP_TRAIN_VOLTAGE_SWING_LEVEL_0 (0 << 0)
# define DP_TRAIN_VOLTAGE_SWING_LEVEL_1 (1 << 0)

# define DP_TRAIN_VOLTAGE_SWING_LEVEL_2 (2 << 0)
# define DP_TRAIN_VOLTAGE_SWING_LEVEL_3 (3 << 0)

# define DP_TRAIN_PRE_EMPHASIS_MASK (3 << 3)
# define DP_TRAIN_PRE_EMPH_LEVEL_0 (0 << 3)
# define DP_TRAIN_PRE_EMPH_LEVEL_1 (1 << 3)
# define DP_TRAIN_PRE_EMPH_LEVEL_2 (2 << 3)
# define DP_TRAIN_PRE_EMPH_LEVEL_3 (3 << 3)
```

Modification de la référence Uboot comme suit :

```text
diff --git a/drivers/video/drm/analogix_dp.c b/drivers/video/drm/analogix_dp.c
index c4b50018baa..0afb116104f 100644
--- a/drivers/video/drm/analogix_dp.c

+++ b/drivers/video/drm/analogix_dp.c
@@ -240,8 +240,8 @@ static int analogix_dp_link_start(struct analogix_dp_device *dp)
      /* Set TX voltage-swing and pre-emphasis to minimum */
      for (lane = 0; lane < lane_count; lane++)
           dp->link_train.training_lane[lane] =
-                      DP_TRAIN_VOLTAGE_SWING_LEVEL_0 |
-                      DP_TRAIN_PRE_EMPH_LEVEL_0;
+                      DP_TRAIN_VOLTAGE_SWING_LEVEL_2 |
+                      DP_TRAIN_PRE_EMPH_LEVEL_1;
      analogix_dp_set_lane_link_training(dp);

      /* Set training pattern 1 */

@@ -254,8 +254,8 @@ static int analogix_dp_link_start(struct analogix_dp_device *dp)
           return retval;

      for (lane = 0; lane < lane_count; lane++)
-          buf[lane] = DP_TRAIN_PRE_EMPH_LEVEL_0 |
-                   DP_TRAIN_VOLTAGE_SWING_LEVEL_0;
+          buf[lane] = DP_TRAIN_PRE_EMPH_LEVEL_1 |
+                   DP_TRAIN_VOLTAGE_SWING_LEVEL_2;

      retval = drm_dp_dpcd_write(&dp->aux, DP_TRAINING_LANE0_SET, buf,
                         lane_count);
```

Modification de la référence du noyau comme suit :

```text
diff --git a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c

index 4015073bbb39..10407e67c95f 100644
--- a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
+++ b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
@@ -435,8 +435,8 @@ static int analogix_dp_link_start(struct analogix_dp_device *dp)
      /* Set TX voltage-swing and pre-emphasis to minimum */
      for (lane = 0; lane < lane_count; lane++)
           dp->link_train.training_lane[lane] =
-                            DP_TRAIN_VOLTAGE_SWING_LEVEL_0 |
-                            DP_TRAIN_PRE_EMPH_LEVEL_0;
+                            DP_TRAIN_VOLTAGE_SWING_LEVEL_2 |
+                            DP_TRAIN_PRE_EMPH_LEVEL_1;
      analogix_dp_set_lane_link_training(dp);


      /* Set training pattern 1 */
@@ -450,8 +450,8 @@ static int analogix_dp_link_start(struct analogix_dp_device *dp)
           return retval;

      for (lane = 0; lane < lane_count; lane++)
-          buf[lane] = DP_TRAIN_PRE_EMPH_LEVEL_0 |
-                   DP_TRAIN_VOLTAGE_SWING_LEVEL_0;
+          buf[lane] = DP_TRAIN_PRE_EMPH_LEVEL_2 |
+                   DP_TRAIN_VOLTAGE_SWING_LEVEL_1;


      retval = drm_dp_dpcd_write(&dp->aux, DP_TRAINING_LANE0_SET, buf,
                         lane_count);
```

6.4.5.2 Ajouter des paramètres pour l'impression

Il convient de noter que si la formation initiale de Link échoue après avoir défini les paramètres Voltage_swing et Pré-accentuation, la prochaine série de formation de Link sera basée sur les paramètres recommandés par le Groupe. Vous pouvez vous référer à ce qui suit pour ajouter l'impression afin de déterminer les paramètres suivants pour les paramètres de pré-accentuation et de oscillation de tension. La référence Uboot est la suivante:

```text
diff --git a/drivers/video/drm/analogix_dp_reg.c b/drivers/video/drm/analogix_dp_reg.c
index d2cb10cc0e..c96495f5e9 100644
--- a/drivers/video/drm/analogix_dp_reg.c

+++ b/drivers/video/drm/analogix_dp_reg.c
@@ -1002,6 +1002,7 @@ void analogix_dp_set_lane_link_training(struct analogix_dp_device *dp)
               DP_TRAIN_PRE_EMPHASIS_SHIFT;
           phy_cfg.dp.voltage[lane] = vs;
           phy_cfg.dp.pre[lane] = pe;
+          printf("[Link Training] vs = %d pe = %d\n", vs, pe);
      }

      phy_cfg.dp.lanes = dp->link_train.lane_count;
```

La référence du noyau est la suivante :

```text
diff --git a/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c b/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c
index 42d1cbe28b40..ea5657770cfb 100644

--- a/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c
+++ b/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c
@@ -733,10 +733,14 @@ void analogix_dp_set_lane_link_training(struct analogix_dp_device *dp)
      u8 lane;
      int ret;

-     for (lane = 0; lane < dp->link_train.lane_count; lane++)
+     for (lane = 0; lane < dp->link_train.lane_count; lane++) {
           analogix_dp_write(dp,
                         ANALOGIX_DP_LN0_LINK_TRAINING_CTL + 4 * lane,
                         dp->link_train.training_lane[lane]);
+          printk("[Link Training] vs = %d pe = %d\n",

+                       (dp->link_train.training_lane[lane] &
DP_TRAIN_VOLTAGE_SWING_MASK) >> DP_TRAIN_VOLTAGE_SWING_SHIFT,
+                       (dp->link_train.training_lane[lane] &
DP_TRAIN_PRE_EMPHASIS_MASK) >> DP_TRAIN_PRE_EMPHASIS_SHIFT);
+     }
if (dp->phy) {
     union phy_configure_opts phy_cfg;
```

#### 6.4.6 Tentative de réduction de vitesse {#646-attempting-to-reduce-speed}

Pour plus de détails sur les méthodes de calcul de bande passante, reportez-vous à la section précédente Méthode de calcul de bande passante.

Lorsque la bande passante est suffisante, des tentatives peuvent être faites pour réduire le débit de liaison, en référence à la configuration DTS, comme suit :

```text
&edp {
   force-hpd;

   status = "okay";
   ports {
      port@1 {
         reg = <1>;
         edp_out: endpoint {
           link-frequencies = <2700000000>;
           remote-endpoint = <&panel_in>;
         };
      };
   };
};
```

Alternativement, en spécifiant de force le Link Rate dans le pilote, les définitions de la macro Link Rate sont les suivantes :

```text
# define DP_LINK_BW_1_62  0x06
# define DP_LINK_BW_2_7 0x0a
# define DP_LINK_BW_5_4 0x14

# define DP_LINK_BW_8_1 0x1e
```

Modification de la référence U-Boot :

```text
diff --git a/drivers/video/drm/analogix_dp.c b/drivers/video/drm/analogix_dp.c
index c4b50018baa..35daf949017 100644

--- a/drivers/video/drm/analogix_dp.c
+++ b/drivers/video/drm/analogix_dp.c
@@ -665,6 +665,7 @@ static int analogix_dp_get_max_rx_bandwidth(struct analogix_dp_device
*dp,

           *bandwidth = data;
      }
+     *bandwidth = DP_LINK_BW_1_62;

      return 0;
 }
```

Modification de la référence du noyau :

```text
diff --git a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
index 4015073bbb39..f70898e0319e 100644

--- a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
+++ b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
@@ -851,6 +851,7 @@ static int analogix_dp_get_max_rx_bandwidth(struct analogix_dp_device
*dp,

           *bandwidth = data;
      }
+     *bandwidth = DP_LINK_BW_1_62;

      return 0;
 }
```

#### 6.4.7 Augmenter le nombre de tentatives pendant la phase CR/EQ {#647-increase-the-retry-count-during-the-creq-phase}

Dans le protocole eDP, le nombre maximum de pièces de rechange pendant la phase CR/EQ est de 5, mais certains affichages spécifiques peuvent nécessiter plus de pièces de rechange pour assurer le succès de la formation Link.

La modification de la référence U-Boot est la suivante :

```text
diff --git a/drivers/video/drm/analogix_dp.h b/drivers/video/drm/analogix_dp.h
index c6cb113190e..f9312f7391d 100644
--- a/drivers/video/drm/analogix_dp.h

+++ b/drivers/video/drm/analogix_dp.h
@@ -460,9 +460,9 @@
 /* ANALOGIX_DP_LINK_POLICY */
 #define ALTERNATE_SR_ENABLE       (0x1 << 7)

-#define DP_TIMEOUT_LOOP_COUNT 100
-#define MAX_CR_LOOP 5
-#define MAX_EQ_LOOP 5
+#define DP_TIMEOUT_LOOP_COUNT 200
+#define MAX_CR_LOOP 10
+#define MAX_EQ_LOOP 10

 /* I2C EDID Chip ID, Slave Address */

 #define I2C_EDID_DEVICE_ADDR      0x50
```

La modification de la référence du noyau est la suivante :

```text
diff --git a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.h b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.h
index 879a56eab2b7..8d493a0f76d1 100644

--- a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.h
+++ b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.h
@@ -13,9 +13,9 @@
 #include <drm/drm_crtc.h>
 #include <drm/drm_bridge.h>
-#define DP_TIMEOUT_LOOP_COUNT 100
-#define MAX_CR_LOOP 5

-#define MAX_EQ_LOOP 5
+#define DP_TIMEOUT_LOOP_COUNT 200
+#define MAX_CR_LOOP 10
+#define MAX_EQ_LOOP 10
 #define MAX_PLL_LOCK_LOOP 5

 /* Training takes 22ms if AUX channel comm fails. Use this as retry interval */
```

#### 6.4.8 Ajout d'opérations du panneau de réinitialisation {#648-adding-reset-panel-operations}

Les modifications de référence U-Boot sont les suivantes :

```text
diff --git a/drivers/video/drm/analogix_dp.c b/drivers/video/drm/analogix_dp.c
index c4b50018baa..91ff3fa2ae6 100644
--- a/drivers/video/drm/analogix_dp.c

+++ b/drivers/video/drm/analogix_dp.c
@@ -715,6 +715,12 @@ static int analogix_dp_init_training(struct analogix_dp_device *dp,
      /* All DP analog module power up */
      analogix_dp_set_analog_power_down(dp, POWER_ALL, 0);

+     if (dp->connector.panel->funcs->unprepare)
+          dp->connector.panel->funcs->unprepare(dp->connector.panel);
+
+     if (dp->connector.panel->funcs->prepare)
+          dp->connector.panel->funcs->prepare(dp->connector.panel);
+
      return 0;

 }
```

Les modifications de référence du noyau sont les suivantes :

```text
diff --git a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
index 4015073bbb39..4dfc04a6ccae 100644

--- a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
+++ b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
@@ -910,6 +910,11 @@ static int analogix_dp_full_link_train(struct analogix_dp_device *dp,
      /* All DP analog module power up */
      analogix_dp_set_analog_power_down(dp, POWER_ALL, 0);

+     if (dp->plat_data->panel) {
+          analogix_dp_panel_unprepare(dp);
+          analogix_dp_panel_prepare(dp);
+     }
+
      dp->link_train.lt_state = START;
/* Process here */
```

#### 6.4.9 Tentative de sortie forcée {#649-attempting-forced-output}

Si les méthodes ci-dessus ne parviennent pas à effectuer correctement Link Training, vous pouvez également essayer une sortie forcée pour confirmer le problème.

La modification de la référence U-Boot est la suivante :

```text
diff --git a/drivers/video/drm/analogix_dp.c b/drivers/video/drm/analogix_dp.c
index c4b50018baa..5cf45165698 100644

--- a/drivers/video/drm/analogix_dp.c
+++ b/drivers/video/drm/analogix_dp.c
@@ -1035,6 +1035,7 @@ static int analogix_dp_connector_enable(struct rockchip_connector
*conn,
      u32 fmt_id;
      u32 val;
      int ret;
+     int i;

      drm_mode_copy(&video->mode, &conn_state->mode);

@@ -1097,8 +1098,11 @@ static int analogix_dp_connector_enable(struct rockchip_connector
*conn,

      ret = analogix_dp_set_link_train(dp, dp->video_info.max_lane_count,
                              dp->video_info.max_link_rate);
      if (ret) {
-          dev_err(dp->dev, "unable to do link train\n");
-          return ret;
+          dev_err(dp->dev, "unable to do link train, using default strength\n");
+          for (i = 0; i < dp->link_train.lane_count; i++) {
+                dp->link_train.training_lane[i] = DP_TRAIN_VOLTAGE_SWING_LEVEL_0 |
DP_TRAIN_PRE_EMPH_LEVEL_0;
+          }
+          analogix_dp_set_lane_link_training(dp);
      }


      ret = analogix_dp_enable_scramble(dp, 1);
```

La modification de la référence du noyau est la suivante :

```text
diff --git a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
index 4015073bbb39..b97cd40ef205 100644

--- a/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
+++ b/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c
@@ -1341,6 +1341,7 @@ static int analogix_dp_commit(struct analogix_dp_device *dp)
 {
      struct video_info *video = &dp->video_info;
      int ret;
+     int i;
      ret = drm_dp_read_dpcd_caps(&dp->aux, dp->dpcd);
      if (ret < 0) {

@@ -1362,8 +1363,10 @@ static int analogix_dp_commit(struct analogix_dp_device *dp)

      ret = analogix_dp_train_link(dp);
      if (ret) {
-          dev_err(dp->dev, "unable to do link train, ret=%d\n", ret);
-          return ret;
+          dev_err(dp->dev, "unable to do link train, using default strength\n");
+          for (i = 0; i < dp->link_train.lane_count; i++)
+                dp->link_train.training_lane[i] = DP_TRAIN_VOLTAGE_SWING_LEVEL_0 |
DP_TRAIN_PRE_EMPH_LEVEL_0;
+          analogix_dp_set_lane_link_training(dp);
      }


      ret = analogix_dp_enable_scramble(dp, 1);
```

Note: La méthode de sortie forcée ci-dessus ne respecte pas la spécification du protocole eDP. Si l'écran peut être allumé, il peut encore y avoir des dangers cachés. Il est recommandé de contacter le fabricant de l'écran pour une analyse plus approfondie.

### 6.5 Analyse et solutions des anomalies d'affichage (formation réussie) {#65-display-anomalies-training-successful-analysis-and-solutions}

Si Link Training a réussi et que l'écran reste noir ou présente des anomalies, veuillez essayer les méthodes de DEBUG suivantes dans l'ordre.

#### 6.5.1 Activer le mode d'autotest {#651-enable-self-test-mode}

Pour plus de détails, reportez-vous aux sections Mode d'auto-test du panneau et Mode d'auto-test du contrôleur.

#### 6.5.2 Confirmer si le statut VOP répond aux attentes {#652-confirm-if-the-vop-status-meets-expectations}

Pour plus de détails, reportez-vous à la section « Vérifier l'état de VOP » ci-dessus.

#### 6.5.3 Vérifier si la configuration de l'horloge répond aux attentes {#653-verify-if-the-clock-configuration-meets-expectations}

Reportez-vous à la section précédente « Afficher la configuration de l'horloge ».

### 6.6 Comment optimiser la qualité du signal {#66-how-to-optimize-signal-quality}

#### 6.6.1 Optimisation de la configuration du niveau PE/VS {#661-optimizing-pevs-level-configuration}

Pour plus de détails, reportez-vous à la section « Modification de la configuration PE/VS ».

#### 6.6.2 Activation de la fonctionnalité SSC {#662-enabling-ssc-feature}

SSC (Spread Spectrum Clocking) peut réduire les interférences électromagnétiques (EMI) et atténuer l'impact du bruit de l'alimentation électrique, optimisant ainsi l'intégrité du signal.

La plate-forme RK permettra cette fonctionnalité par défaut lorsque Sink end prend en charge la fonctionnalité SSC. La fonction de détection de la fonction SSC est la suivante, et vous pouvez ajouter des impressions pour vérifier si elle est prise en charge:

```text
bool analogix_dp_ssc_supported(struct analogix_dp_device *dp)
{
   /* Check if SSC is supported by both sides */

   return dp->plat_data->ssc && dp->link_train.ssc;
}
```

Si vous devez activer de force la fonctionnalité SSC, laissez simplement la fonction ci-dessus renvoyer True. Uboot et Kernel doivent être modifiés simultanément.

{% endraw %}
