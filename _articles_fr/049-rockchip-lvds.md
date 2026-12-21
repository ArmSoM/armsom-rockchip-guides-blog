---
title: 'Rockchip LVDS : caractéristiques électriques, configuration et débogage à un/deux canaux'
description: Référence technique LVDS complète avec synchronisation JEIDA/VESA, plates-formes prises en charge, cinq scénarios d'affichage, configuration DTS et paramètres de tension.
translation_key: 049-rockchip-lvds
slug: 049-rockchip-lvds
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
products: []
tags:
- LVDS
- JEIDA
- VESA
- RK356X
- RK3288
keywords: ArmSoM Rockchip LVDS double LVDS JEIDA VESA DTS
excerpt: Référence technique LVDS complète avec synchronisation JEIDA/VESA, plates-formes prises en charge, cinq scénarios d'affichage, configuration DTS et paramètres de tension.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip LVDS : caractéristiques électriques, configuration et débogage à un/deux canaux

## Applicabilité d’ArmSoM {#armsom-applicability}

C'est une référence de plateforme Rockchip, pas un rapport de test matériel ArmSoM. Le tableau des produits sources couvre les produits RK3126, RK3128 et RK3288 (Linux 4.4), plus RK3326/PX30, RK3368 et RK356X (Linux 4.19 et suivants); le tableau de support énumère également les produits RK3562. L'adaptation nécessite la vérification des signaux LVDS exposés, le routage PHY/VP, le pilote SDK cible, le timing du panneau, les fournitures et le rétroéclairage. Ce n'est pas une affirmation que chaque ArmSoM supporte LVDS. Aucune validation matérielle n'a été effectuée.

Les PDF chinois et anglais sont tous deux V1.2.0, avec respectivement 22 et 24 pages. Le chinois suit la source chinoise ; L'anglais suit la source anglaise ; Le russe traduit le corps anglais complet. Les sections techniques correspondantes et les différences de source sont préservées. Le chinois utilise des chiffres originaux chinois, tandis que l'anglais et le russe utilisent des chiffres originaux anglais.

[Notes éditoriales](/docs/rockchip-lvds/EDITORIAL-NOTES.md) · [Documents ArmSoM](https://docs.armsom.org/)

> Différences de source : la ligne 4 du tableau de scénarios donne deux noms LVDS0, tandis que le diagramme et la configuration ultérieurs utilisent LVDS0/LVDS1. Les valeurs de table originales sont conservées pour vérification. L'exemple de vopl RK3288 manque d'un point-virgule final; il n'a pas été réparé silencieusement.

## Versions du produit source {#source-product-versions}

| SoC | Linux |
| --- | --- |
| RK3126 | 4.4 |
| RK3128 | 4.4 |
| RK3288 | 4.4 |
| RK3326/PX30 | 4.19 et versions ultérieures |
| RK3368 | 4.19 et versions ultérieures |
| RK356X | 4.19 et versions ultérieures |

## 1. Concepts de base {#1-basic-concepts}

LVDS (Low Voltage Differential Signaling) est une technologie de transmission de signaux différentiels basse tension utilisée pour transmettre des signaux dans la communication de données série à grande vitesse. Il est largement appliqué dans des domaines tels que l'affichage, la transmission d'images et la communication de données.

LVDS est une technologie de transmission de signaux de couche physique qui définit les caractéristiques électriques et les normes d'interface. Les organisations VESA et JEIDA précisent les méthodes de transmission du LVDS sur la liaison de données. Selon la quantité de données transmises et la séquence de transmission, elles peuvent être divisées en JEIDA-18 , JEIDA-24 , VESA-24 , etc.

Pour LVDS, 7 bits de données peuvent être transmis en un cycle d'horloge. Ce qui suit présente brièvement les horaires de divers formats LVDS courants.

1\. JEIDA-18

```text
Slot     0    1     2     3     4     5    6
       __________                _________________
Clock         \_______________________/

       ______ ______ ______ ______ ______ ______ ______
DATA0 ><__G0__><__R5__><__R4__><__R3__><__R2__><__R1__><__R0__><
DATA1 ><__B1__><__B0__><__G5__><__G4__><__G3__><__G2__><__G1__><
DATA2 ><_CTL2_><_CTL1_><_CTL0_><__B5__><__B4__><__B3__><__B2__><
```

2\. JEIDA-24

```text
Slot     0    1     2     3     4     5    6
      ___________                _________________
Clock         \_______________________/

      ______ ______ ______ ______ ______ ______ ______
DATA0 ><__G2__><__R7__><__R6__><__R5__><__R4__><__R3__><__R2__><
DATA1 ><__B3__><__B2__><__G7__><__G6__><__G5__><__G4__><__G3__><
DATA2 ><_CTL2_><_CTL1_><_CTL0_><__B7__><__B6__><__B5__><__B4__><
DATA3 ><_CTL3_><__B1__><__B0__><__G1__><__G0__><__R1__><__R0__><
```

3\. VESA-24

```text
Slot     0    1     2     3     4     5    6
      ___________                _________________

Clock         \_______________________/
       ______ ______ ______ ______ ______ ______ ______
DATA0 ><__G0__><__R5__><__R4__><__R3__><__R2__><__R1__><__R0__><
DATA1 ><__B1__><__B0__><__G5__><__G4__><__G3__><__G2__><__G1__><
DATA2 ><_CTL2_><_CTL1_><_CTL0_><__B5__><__B4__><__B3__><__B2__><
DATA3 ><_CTL3_><__B7__><__B6__><__G7__><__G6__><__R7__><__R6__><
```

Parmi eux, CTL2 est le signal d'activation DE, CTL1 est le signal de synchronisation de champ VSYNC et CTL0 est le signal de synchronisation de ligne HSYNC. CTL3 est un signal réservé à des fins supplémentaires et peut généralement être ignoré.

Dans le nœud de panneau de DTS, le format LVDS à adopter peut être spécifié via l'attribut bus-format, et les relations correspondantes sont les suivantes :

MEDIA_BUS_FMT_RGB666_1X7X3_SPWG : jeida-18

MEDIA_BUS_FMT_RGB888_1X7X4_JEIDA : jeida -24

MEDIA_BUS_FMT_RGB888_1X7X4_SPWG : Vesa-24

## 2. Caractéristiques électriques {#2-electrical-characteristics}

![Chiffre technique source — PDF 5](/docs/rockchip-lvds/assets/en-p5-X49.webp)

Le circuit de mise en œuvre typique du pilote LVDS est illustré dans la figure ci-dessus. Il s’agit essentiellement d’un circuit amplificateur différentiel piloté par une source de courant constant.

Premièrement, il faut tenir compte des caractéristiques de sortie en courant continu. Pour un circuit d'amplificateur différentiel idéal, la tension Vcm en mode commun peut être exprimée sous la forme suivante:

`V_cm = (U_a + U_b) / 2`

où U_a est la tension continue de A à sol dans la figure, et U_b est la tension continue de B à sol dans la figure.

Pour un circuit d'amplificateur différentiel idéal, on considère que U_a = U_b, c'est-à-dire qu'il n'y a pas de différence de tension entre la résistance 100 Φ à l'extrémité de réception, ce qui montre la caractéristique de l'isolement DC.

Ensuite, considérez les caractéristiques de sortie AC. Le petit signal AC u_ab généré aux deux extrémités de l'AB produit une chute de tension des deux côtés de la résistance 100 Φ à l'extrémité réceptrice, montrant la caractéristique du passage AC.

Une exigence courante consiste à ajuster la force motrice du LVDS. En prenant comme exemple l'amélioration de la force motrice, il existe diverses méthodes de mise en œuvre, telles que l'augmentation du courant de la source de courant constant et l'augmentation de la résistance de charge.

L'analyse ci-dessus est du point de vue de l'analyse des circuits. Dans les applications pratiques, certains PHY LVDS fournissent des configurations supplémentaires pour compléter ces opérations. Par exemple, la force de conduite du LVDS peut être augmentée en augmentant la tension différentielle u_ab (plus la différence de tension est élevée, plus le courant est grand).

Dans les applications pratiques, l’impact de la ligne de transmission doit également être pris en compte. L'optimisation de la capacité et de la résistance sur la ligne différentielle (en les rendant plus petites) peut également améliorer dans une certaine mesure la force motrice du LVDS.

## 3. Appui à la plate-forme {#3-platform-support}

| Plateforme | Support LVDS0 | Support LVDS1 |
| --- | --- | --- |
| RK3568 | Y | Y |
| RK3567 | Y | Y |
| RK3566 | Y | N |
| RK3562 | Y | N |
| RK3368 | Y | N |
| RK3326 / PX30 | Y | N |
| RK3288 | Y | Y |
| RK3128 | Y | N |
| RK3126 | Y | N |

## 4. Aperçu du scénario de demande {#4-application-scenario-overview}

Selon différents scénarios d'utilisation, l'utilisation de LVDS peut être résumée dans le tableau suivant :

| Non. | Panneaux | Interfaces LVDS | Attribution du port vidéo | Résolution maximale | Descriptif | Configuration de référence |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | LVDS0 / LVDS1 | VP1 → LVDS0/1; VP2 → LVDS0/1 | 1280x800 | Panneau LVDS à un seul canal | rk3567-evb2-lp4x-v10-single-channel-lvds.dts rk3568-evb1-ddr4-v10-single-channel-lvds.dts |
| 2 | 1 | LVDS0 + LVDS1 | VP1 → LVDS0 + LVDS1; VP2 → LVDS0 + LVDS1 | 1920x1080 | Double LVDS, LVDS double canal | rk3567-evb2-lp4x-v10-dual-channel-lvds.dts |
| 3 | 2 | LVDS0 + LVDS1 | VP1 → LVDS0, VP2 → LVDS1; VP2 → LVDS0, VP1 → LVDS1 | 1280x800 par panneau | Deux VPs, reliés chacun à un seul panneau LVDS | rk3567-evb2-lp4x-v10-two-vp-two-separate-single-channel-lvds.dts rk3568-evb1-ddr4-v10-two-vp-two-separate-single-channel-lvds.dts |
| 4 | 2 | LVDS0 + LVDS1 | VP1 → LVDS0, VP1 → LVDS0; VP2 → LVDS0, VP2 → LVDS0 | 1280x800 par panneau | Un VP, deux panneaux LVDS à un seul canal, affichant chacun la moitié du contenu VP | rk3567-evb2-lp4x-v10-one-vp-two-single-channel-lvds.dts rk3568-evb1-ddr4-v10-one-vp-two-single-channel-lvds.dts |
| 5 | 2 | LVDS0 + LVDS1 | VP1 → LVDS0 + LVDS1; VP2 → LVDS0 + LVDS1 | 1280x800 par panneau | Un VP, deux panneaux LVDS monocanal, tous deux affichant un contenu identique (miroir de connecteur) | Voir la section correspondante dans cet article |

Les effets réels de ces 5 scénarios sont présentés dans la figure suivante :

![Chiffre technique source — PDF 9](/docs/rockchip-lvds/assets/en-p9-X66.jpg)

Pour RK356X, la relation d'allocation entre le port vidéo et le LVDS est représentée dans la figure suivante :

![Chiffre technique source — PDF 10](/docs/rockchip-lvds/assets/en-p10-X69.webp)

## 5. Exemples de configuration de LVDS pour différents scénarios {#5-lvds-configuration-examples-for-different-scenarios}

Dans cette section, des exemples de configuration de différents SDVL seront introduits. Bien qu'il existe différentes combinaisons de sorties LVDS, il ne faut en fait prendre en considération que les deux points suivants:

Qu'il s'agisse de LVDS double canal, c'est-à-dire Dual LVDS.

À quel VP correspond le LVDS réel.

Pour le double LVDS, deux nœuds LVDS doivent être activés et l'attribut double canal doit être ajouté au noeud LVDS0 pour indiquer que le double LVDS est utilisé.

```text
&lvds0 {
   status = "okay";

   dual-channel;
};
```

En outre, il est nécessaire de confirmer à quel VP correspond le SDVV. Pour les deux LVDS, LVDS0 et LVDS1 utilisent VP1 ou les deux utilisent VP2 comme sortie. Pour les autres cas, la configuration est effectuée selon le scénario spécifique:

```text
/*
 * Example 1: Two VPs are respectively connected to a single-channel LVDS panel

 * VP1 -> LVDS0, VP2 -> LVDS1
 */
&lvds0_in_vp1 {
   status = "okay";
};

&lvds1_in_vp2 {
   status = "okay";
};

/*
 * Example 2: Two VPs are respectively connected to a single-channel LVDS panel (in reverse
order)

 * VP2 -> LVDS0, VP1 -> LVDS1
 */
&lvds0_in_vp2 {
   status = "okay";
};

&lvds1_in_vp1 {
   status = "okay";
};
```

### 5.1 Configuration LVDS monocanal {#51-single-channel-lvds-configuration}

Lors de la configuration du LVDS monocanal, les paramètres suivants doivent être confirmés :

La synchronisation du panneau, le format de sortie, la broche d'activation correspondante et la broche de rétroéclairage PWM

Indique s'il faut sortir de LVDS0 ou LVDS1

Indique s'il faut sortir de VP1 ou VP2 vers LVDS

Pour les SDVL à canaux simples sur RK356X, il existe 4 relations d'attribution entre les SDVL et les PV, comme le montre la figure suivante :

![Chiffre technique source — PDF 12](/docs/rockchip-lvds/assets/en-p12-X81.webp)

En prenant comme exemple la sortie de VP1 en sortie de LVDS0, voici quelques brèves introductions du processus de configuration DTS :

1\. Définir le noeud du panneau, configurer le calendrier du panneau, le format de sortie, Activer et les broches rétro-éclairage, et associer le panneau au nœud LVDS:

```text
panel {
   compatible = "simple-panel";

   backlight = <&backlight>;
   power-supply = <&vcc3v3_lcd0_n>;
   enable-delay-ms = <20>;
   prepare-delay-ms = <20>;
   unprepare-delay-ms = <20>;
   disable-delay-ms = <20>;
   bus-format = <MEDIA_BUS_FMT_RGB666_1X7X3_SPWG>;
   width-mm = <217>;
   height-mm = <136>;

   display-timings {
      native-mode = <&timing0>;
      timing0: timing0 {

         clock-frequency = <67000000>;
         hactive = <800>;
         vactive = <1280>;
         hback-porch = <60>;
         hfront-porch = <60>;

         vback-porch = <4>;
         vfront-porch = <2>;
         hsync-len = <8>;
         vsync-len = <8>;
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
         panel_in_lvds0: endpoint {
           remote-endpoint = <&lvds0_out_panel>;
         };
      };
   };
};
```

2\. Activer le nœud LVDS correspondant et l'associer au noeud du panneau :

```text
&lvds0 {
   status = "okay";
   ports {

      port@1 {
         reg = <1>;
         lvds0_out_panel: endpoint {
           remote-endpoint = <&panel_in_lvds0>;
         };
      };
   };
};
```

3\. Spécifiez sur quel VP le LVDS est sortie:

```text
&lvds0_in_vp1 {
   status = "okay";

 };
```

### 5.2 Configuration double LVDS (LVDS double canal) {#52-dual-lvds-dual-channel-lvds-configuration}

La configuration de cette section s'applique à RK356X.

1\. Ajouter l'attribut dual-channel au nœud lvds de LVDS0 pour indiquer que Dual LVDS est utilisé.

```text
&lvds0 {
   status = "okay";
   dual-channel;


   ports {
      port@1 {
         reg = <1>;
         lvds0_out_panel: endpoint {
           remote-endpoint = <&panel_in_lvds0>;
         };
      };
   };
};
```

2\. Spécifiez la méthode d'attribution du port vidéo. Pour Dual LVDS sur RK356X, il peut être sélectionné pour être affiché sur VP1 ou VP2. La figure suivante montre toutes les méthodes d'allocation possibles.

![Chiffre technique source — PDF 14](/docs/rockchip-lvds/assets/en-p14-X88.webp)

L'exemple suivant montre la sortie en utilisant VP1, c'est-à-dire la méthode 1 de la figure :

```text
&lvds0_in_vp1 {
   status = "okay";
};


&lvds1_in_vp1 {
   status = "okay";
};

&lvds1_in_vp2 {
   status = "disabled";
};
```

3\. Spécifiez l'ordre de sortie des canaux LVDS:

```text
panel {
   /* ... Relevant panel parameters are filled in here */


   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         dual-lvds-odd-pixels; /* Output odd pixels */
         panel_in_lvds0: endpoint {
           remote-endpoint = <&lvds0_out_panel>;
         };
      };
      port@1 {
         reg = <1>;
         dual-lvds-even-pixels; /* Output even pixels */

         panel_in_lvds1: endpoint {
           remote-endpoint = <&lvds1_out_panel>;
         };
      };
   };
};
```

Dans cet exemple, LVDS0 produit des pixels doubles, c'est-à-dire des pixels impairs; LVDS1 produit des pixels doubles, c'est-à-dire des pixels. En pratique, l'ordre des deux peut être échangé au besoin.

### 5.3 Configuration double des SDVL (SDVL à double canal) applicable à RK3288 {#53-dual-lvds-dual-channel-lvds-configuration-applicable-to-rk3288}

Cette section s'applique à RK3288.

1\. Ajoutez l'attribut dual-channel au nœud lvds pour indiquer que Dual LVDS est utilisé.

```text
&lvds {
   status = "okay";
   dual-channel;


   ports {
      port@1 {
         reg = <1>;
         lvds0_out_panel: endpoint {
           remote-endpoint = <&panel_in_lvds0>;
         };
      };
   };
};
```

2\. Spécifiez sur quel VOP le LVDS est émis, qui peut être vopb ou vopl.

```text
/* Output on vopb */
&lvds_in_vopb {

   status = "okay";
};

/* Or, output on vopl */
&lvds_in_vopl {
   status = "okay";
}
```

3\. Spécifiez l'ordre de sortie des canaux LVDS. Pour RK3288, l'attribut rockchip,data-swap peut être ajouté au nœud lvds pour échanger l'ordre de sortie:

```text
&lvds {
   rockchip,data-swap;

};
```

### 5.4 Configuration pour deux VP connectés chacun à un panneau LVDS monocanal indépendant {#54-configuration-for-two-vps-each-connected-to-an-independent-single-channel-lvds-panel}

Dans ce cas, il suffit de configurer chaque LVDS monocanal en fonction de la configuration LVDS monocanal.

Dans ce cas, ne définissez pas l'attribut double canal, sinon il sera reconnu comme Dual LVDS.

Dans la pratique, la méthode d'attribution du port vidéo doit être précisée. Il existe deux méthodes possibles d'attribution, comme le montre la figure suivante :

![Chiffre technique source — PDF 17](/docs/rockchip-lvds/assets/en-p17-X100.webp)

Les exemples DTS suivants correspondent respectivement à la méthode 1 et à la méthode 2 dans la figure :

```text
/*
 * VP1 -> LVDS0, VP2 -> LVDS1

 */
&lvds0_in_vp1 {
   status = "okay";
};

&lvds1_in_vp2 {
   status = "okay";
};

/*
 * Or, VP2 -> LVDS0, VP1 -> LVDS1
 */
&lvds0_in_vp2 {

   status = "okay";
};

&lvds1_in_vp1 {
   status = "okay";
};
```

### 5.5 Configuration pour un VP connecté à deux panneaux LVDS monocanal {#55-configuration-for-one-vp-connected-to-two-single-channel-lvds-panels}

Dans ce scénario, un VP est connecté à deux panneaux LVDS monocanal, et chaque panneau affiche la moitié du contenu du VP.

Il convient de noter que dans ce cas, il est actuellement mis en œuvre comme extension de la double SDVL. Par conséquent, sa méthode de configuration est similaire à celle de Dual LVDS:

1\. Ajouter l'attribut dual-channel au nœud lvds de LVDS0.

```text
&lvds0 {
   status = "okay";
   dual-channel;


   ports {
      port@1 {
         reg = <1>;
         lvds0_out_panel: endpoint {
           remote-endpoint = <&panel_in_lvds0>;
         };
      };
   };
};
```

2\. Spécifiez la méthode d'attribution du port vidéo. Pour le scénario d'un VP connecté à deux panneaux LVDS à un seul canal sur RK356X, il peut être sélectionné pour être affiché sur VP1 ou VP2. Les méthodes d'allocation possibles sont indiquées dans la figure suivante.

![Chiffre technique source — PDF 19](/docs/rockchip-lvds/assets/en-p19-X106.webp)

L'exemple suivant montre la sortie en utilisant VP1, c'est-à-dire la méthode 1 de la figure :

```text
&lvds0_in_vp1 {
   status = "okay";

};

&lvds1_in_vp1 {
   status = "okay";
};

&lvds1_in_vp2 {
   status = "disabled";
};
```

3\. Spécifiez l'ordre de sortie des canaux LVDS:

```text
panel {
   /*... Relevant panel parameters are filled in here */


   ports {
      #address-cells = <1>;
      #size-cells = <0>;
      port@0 {
         reg = <0>;
         dual-lvds-left-pixels; /* Output the left-half content */
         panel_in_lvds0: endpoint {

           remote-endpoint = <&lvds0_out_panel>;
         };
      };
      port@1 {
         reg = <1>;
         dual-lvds-right-pixels; /* Output the right-half content */
         panel_in_lvds1: endpoint {
           remote-endpoint = <&lvds1_out_panel>;
         };
      };
   };
};
```

Dans l'implémentation actuelle, nous avons en outre défini les attributs dual-lvds-left-pixels et dual-lvds-right-pixels pour distinguer l'ordre de sortie. Il peut être modifié selon les besoins en utilisation pratique.

### 5.6 Configuration pour un VP connecté à deux panneaux LVDS monocanal (connecteur miroir) {#56-configuration-for-one-vp-connected-to-two-single-channel-lvds-panels-connector-mirror}

Dans ce scénario, un VP est connecté à deux panneaux LVDS monocanal, et chaque panneau a les mêmes paramètres de synchronisation et affiche exactement le même contenu.

Pour la configuration du timing de chaque panneau, il peut se référer à la configuration LVDS monocanal.

En termes de méthode d'allocation du port vidéo et du LVDS, il peut être spécifié pour la sortie de VP1 ou VP2:

![Chiffre technique source — PDF 21](/docs/rockchip-lvds/assets/en-p21-X112.webp)

```text
/* Output using VP1 */
&lvds0_in_vp1 {
   status = "okay";

};

&lvds1_in_vp1 {
   status = "okay";
};

/* Or, output using VP2 */
&lvds0_in_vp2 {
   status = "okay";
};

&lvds1_in_vp2 {

   status = "okay";
};
```

## 6. Méthode de débogage LVDS {#6-lvds-debugging-method}

À l'aide du nœud récapitulatif de VOP, les informations actuelles du connecteur LVDS peuvent être consultées :

```text
cat /sys/kernel/debug/dri/0/summary
```

Lorsque Dual LVDS est activé et que le pilote a été chargé avec succès, le nœud de connecteur nommé LVDS-DUAL s'affichera :

![Chiffre technique source — PDF 22](/docs/rockchip-lvds/assets/en-p22-X115.webp)

Notez que pour le scénario dans lequel un VP est connecté à deux panneaux LVDS monocanal et chaque panneau affiche la moitié du contenu du VP, il sera également affiché en tant que LVDS-DUAL.

Lorsque deux panneaux LVDS monocanal sont utilisés, différents nœuds de connecteur LVDS peuvent être vus :

![Chiffre technique source — PDF 23](/docs/rockchip-lvds/assets/en-p23-X120.webp)

À l'heure actuelle, le vice-président auquel le connecteur LVDS est alloué dépend de la configuration spécifique.

## 7. FAQ {#7-faq}

### 7.1 Pas de sortie sur le canal LVDS1 {#71-no-output-on-lvds1-channel}

Tout d'abord, vérifiez les informations de sortie du résumé VOP pour vous assurer que LVDS1 a été correctement activé. S'il n'y a toujours pas de sortie, essayez de mettre à jour le chargeur.

### 7.2 Sortie de contenu flou/irrité par Dual LVDS {#72-blurredjagged-content-output-by-dual-lvds}

Il est possible que les sorties de LVDS0 et LVDS1 soient inversées. Vous pouvez essayer d'échanger les positions des attributs dual-lvds-odd-pixels et dual-lvds-even-pixels dans la configuration DTS.

### 7.3 Le contenu affiché est en noir/blanc {#73-display-content-is-blackwhite}

Vérifiez la connexion matérielle et si les sorties de la broche de rétroéclairage et de la broche d'activation sont correctes.

### 7.4 Modifier la tension en mode commun/différentiel LVDS {#74-modify-lvds-common-modedifferential-mode-voltage}

Pour RK356X, modifiez les attributs DTS correspondant à la PHY :

Parmi eux, inno, lvds-vcom est la tension de mode commun et inno, lvds-vod est la tension de mode différentiel.

Les tensions en mode commun de RK356X sont les suivantes:

1000 mV

950 mV (valeur par défaut)

900 mV

850 mV

Les tensions différentielles de RK356X sont les suivantes:

400 mV

350 mV (valeur par défaut)

300 mV

250 mV

```text
&video_phy0 {
      inno,lvds-vcom = <1000>; /* 1000mV */
      inno,lvds-vod = <400>; /* 400mV */

};
```

{% endraw %}

