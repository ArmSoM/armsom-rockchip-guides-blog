---
title: 'Rockchip RV Series ACodec : Guide complet de configuration, de capture et de lecture'
description: 'Référence complète RV ACodec : Arbre de périphériques, contrôles de gain, commandes de test numériques en boucle et Rockit pour RV1106/RV1103, variantes B et RV1126B/RV1126BP.'
translation_key: 024-rockchip-rv-acodec
slug: 024-rockchip-rv-acodec
lang: fr
date: '2026-10-15'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
products: []
tags:
- RV1106
- RV1103
- RV1106B
- RV1103B
- RV1126B
- RV1126BP
- ACodec
- Rockit
keywords: 'Rockchip RV Series ACodec : Guide complet de configuration, de capture et de lecture, Linux, Rockchip, audio, ALSA, ASoC'
excerpt: 'Référence complète RV ACodec : Arbre de périphériques, contrôles de gain, commandes de test numériques en boucle et Rockit pour RV1106/RV1103, variantes B et RV1126B/RV1126BP.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip RV Series ACodec : Guide complet de configuration, de capture et de lecture

<style>.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:24px auto}.article-content table{font-size:14px}.article-content th{min-width:90px}</style>

Cet article est une référence audio Rockchip RV dans la bibliothèque technique ArmSoM. Il couvre l'ACodec interne dans RV1106/RV1103, RV1106B/RV1103B et RV1126B/RV1126BP. Les deux premiers groupes utilisent la base de référence du noyau 5.10 documentée; RV1126B/RV1126BP utilise 6.1. Ce n'est pas un guide de configuration interne pour Sige7 / AIM7 (RK3588) ou Sige5 / CM5 / AIM5 (RK3576): ne copiez pas ses commandes DTS, GPIO ou mélangeur sur ces cartes. Aucune carte de RV ArmSoM correspondante n'a été vérifiée ici. Pour un design RV personnalisé, utilisez sa carte son exacte SoC, SDK, schématique et énumérée. Les spécifications de la source et les exemples de test ne sont pas des mesures ArmSoM.

Source : Rockchip_Developer_Guide_Linux_RV_Series_ACodec_EN.pdf, V1.6.0. Les chapitres techniques sont conservés ; les déclarations de couverture, le public visé et l’historique des révisions sont omis. Voir les [notes éditoriales](/docs/rockchip-rv-acodec/EDITORIAL-NOTES.md) pour les corrections et les problèmes non résolus.

[ArmSoM Docs](https://docs.armsom.org/) · [Sige7](https://docs.armsom.org/armsom-sige7) · [Sige5](https://docs.armsom.org/armsom-sige5) · [CM5](https://docs.armsom.org/armsom-cm5)

<!-- source-page: 4; block: en-0000 -->

## 1. Aperçu général {#1-overview}

<!-- source-page: 4; block: en-0001 -->

### 1.1 Présentation des fonctions {#11-function-introduction}

<!-- source-page: 4; block: en-0002 -->

L'ACodec mentionné ici est le module audio IP intégré dans les SoCs de RV1106/RV1103/RV1106B/RV1103B. Il peut être utilisé pour connecter un microphone analogique externe et transmettre l'enregistrement du signal externe au CPU par conversion analogique-numérique. Le CPU peut également convertir le signal numérique local PCM par conversion numérique-analogique et le lire.

<!-- source-page: 4; block: en-0003 -->

L'IP ACodec contenu dans RV1106 et RV1103 est exactement la même, y compris 2 ADC et 1 DAC. Le SOC RV1106B/RV1103B a été lancé en 2024, et l'IP interne ACodec est exactement la même. Comparé à RV1106/RV1103, son ACodec a supprimé un ADC et est 1 ADC et 1 DAC. Lors de l'exploitation d'ACodec, vous rencontrerez généralement le scénario de récupération de configuration de canal, qui sera expliqué en détail plus tard dans le document.

<!-- source-page: 4; block: en-0004 -->

Le RV1126B/RV1126BP, sorti en 2025, supporte deux ADC de faible puissance et haute performance, ce qui les rend adaptés aux scénarios de prise vocale mono et bimicrophone. ADC0 prend en charge la technologie AOA (Always On Audio) permettant un enregistrement et un réveil continus ultra-faible en mode veille. Pour des instructions détaillées, reportez-vous à la section module AOA dans la documentation SDK, «Rockchip Developer Guide Linux AOV CN.pdf» ou «Rockchip Developer Guide Linux AOV EN.pdf».

<!-- source-page: 4; block: en-0005 -->

## 2. Introduction de l'ACodec {#2-acodec-introduction}

<!-- source-page: 4; block: en-0006 -->

### 2.1 Fonctionnalités d'ACodec {#21-acodec-features}

<!-- source-page: 4; block: en-0007 -->

Les caractéristiques de base de RV1106/RV1103/RV1106B/RV1103B ACodec sont les suivantes:

<!-- source-page: 4; block: en-0008 -->

DAC 24 bits avec SNR de 93 dB (pondéré A)

<!-- source-page: 4; block: en-0009 -->

Prise en charge de la sortie ligne 600Ω

<!-- source-page: 4; block: en-0010 -->

Faible consommation : 2.5mA pour la lecture

<!-- source-page: 4; block: en-0011 -->

CAN 24 bits avec SNR de 92 dB (pondéré A)

<!-- source-page: 4; block: en-0012 -->

Prise en charge d'une entrée de microphone ou de ligne différentielle et asymétrique

<!-- source-page: 4; block: en-0013 -->

Faible consommation : 5mA pour l'enregistrement stéréo

<!-- source-page: 4; block: en-0014 -->

Contrôle automatique du niveau (ALC) pour un enregistrement audio fluide

<!-- source-page: 4; block: en-0015 -->

Faible consommation : moins de 0.05mA en veille

<!-- source-page: 4; block: en-0016 -->

Gains analogiques d'entrée et de sortie programmables

<!-- source-page: 4; block: en-0017 -->

Filtre d'interpolation et de décimation numérique intégré

<!-- source-page: 4; block: en-0018 -->

Taux d'échantillonnage de 8kHz/12kHz/16kHz/24kHz/32kHz/44,1 KHz/48 KHz/96 KHz

<!-- source-page: 5; block: en-0019 -->

Alimentation 1.8V pour l'analogique et alimentation 0.9V pour le numérique

<!-- source-page: 5; block: en-0020 -->

Les caractéristiques de base du RV1126B/RV1126BP ACodec sont les suivantes:

<!-- source-page: 5; block: en-0021 -->

Prise en charge de l'interface esclave du bus APB

<!-- source-page: 5; block: en-0022 -->

Prise en charge du gain analogique entre 0 et 48 dB avec 3 dB/pas

<!-- source-page: 5; block: en-0023 -->

Prise en charge d'un SNR de 96 dB

<!-- source-page: 5; block: en-0024 -->

Prise en charge de l'ADC en mode différentiel/monomode/pseudo-différentiel à 1 canal

<!-- source-page: 5; block: en-0025 -->

Prise en charge des modes maître et esclave I2S/PCM

<!-- source-page: 5; block: en-0026 -->

Prise en charge du transfert de données audio série en mode normal, justifié à gauche et à droite I2S

<!-- source-page: 5; block: en-0027 -->

Prise en charge du transfert de données audio série en mode PCM early, late1, late2, late3

<!-- source-page: 5; block: en-0028 -->

Prise en charge du premier transfert de données audio série MSB ou LSB

<!-- source-page: 5; block: en-0029 -->

Prise en charge d'une résolution d'échantillon de 16 à 32 bits

<!-- source-page: 5; block: en-0030 -->

Taux d'échantillonnage pris en charge : 8kHz, 16kHz, 32kHz, 64kHz, 128kHz, 11.025kHz, 22.05kHz, 44.1kHz, 88.2kHz, 176.4kHz, 12kHz, 24kHz, 48kHz, 96kHz, 192kHz

<!-- source-page: 5; block: en-0031 -->

La bande passante des filtres est de 0,45625 * FS

<!-- source-page: 5; block: en-0032 -->

Prise en charge de l'ondulation de la bande passante à +/-0,1 dB

<!-- source-page: 5; block: en-0033 -->

La bande d'arrêt des filtres est de 0,5 * FS

<!-- source-page: 5; block: en-0034 -->

Prise en charge de l'atténuation de la bande d'arrêt d'au moins 60 dB

<!-- source-page: 5; block: en-0035 -->

Prise en charge du contrôle du volume Audio numérique ADC

<!-- source-page: 5; block: en-0036 -->

Prise en charge du gain de volume négatif programmable et du gain de volume positif

<!-- source-page: 6; block: en-0037 -->

### 2.2 Schéma fonctionnel ACodec {#22-acodec-block-diagram}

<!-- source-page: 6; block: en-0038 -->

![Graphique de blocs ACodec 2.2 (p. 6)](/docs/rockchip-rv-acodec/assets/en-p006-fig01.webp)

<!-- source-page: 6; block: en-0039 -->

RV1106/RV1103 ACodec Diagramme de bloc

<!-- source-page: 6; block: en-0040 -->

On peut trouver dans le diagramme de blocs que RV1106 et RV1103 prennent en charge 2 entrées ADC (pour l'enregistrement) et 1 sortie DAC (pour la lecture). Il est important de noter que en mode différentiel, RV1106 peut supporter un maximum de 2 microphones, tandis que RV1103, en mode différentiel, ne prend en charge que la connexion d'un microphone. En mode mono-extrémité, RV1106 et RV1103 peuvent prendre en charge un maximum de 2 microphones chacun.

<!-- source-page: 7; block: en-0041 -->

![Graphique de blocs ACodec 2.2 (p. 7)](/docs/rockchip-rv-acodec/assets/en-p007-fig01.webp)

<!-- source-page: 7; block: en-0042 -->

RV1106B/RV1103B ACodec Diagramme de bloc

<!-- source-page: 7; block: en-0043 -->

L'ACodec RV1106B/RV1103B supprime un ADC en termes de fonction et prend en charge une entrée ADC (capture) et une sortie DAC (playback). Cependant, l'entrée ADC maintient toujours les deux modes d'accès d'entrée différentielle ou d'entrée à un seul bout.

<!-- source-page: 7; block: en-0044 -->

Le RV1126B/RV1126BP prend en charge par défaut deux ADC de faible puissance et haute performance, et les deux prennent en charge les entrées différentielles par défaut. Le diagramme de bloc est le suivant:

<!-- source-page: 8; block: en-0045 -->

![Graphique de blocs ACodec 2.2 (p. 8)](/docs/rockchip-rv-acodec/assets/en-p008-fig01.webp)

<!-- source-page: 8; block: en-0046 -->

RV1126B/RV1126BP ACodec Diagramme de bloc

<!-- source-page: 8; block: en-0047 -->

Par conséquent, selon l’ID SoC, les principales différences entre les accès ACodec MIC suivants sont :

<!-- source-page: 8; block: en-0048 -->

| Identifiant SoC | Nombre maximum de MIC en mode asymétrique | Nombre maximum de MIC en mode différentiel |
| --- | --- | --- |
| RV1106 | 2 | 2 |
| RV1103 | 2 | 1 |
| RV1106B/RV1103B | 1 | 1 |
| RV1126B/RV1126BP | 2 | 2 |

<!-- source-page: 8; block: en-0049 -->

Pour les méthodes de connexion MIC typiques, veuillez vous référer aux dessins RK EVB et au guide de référence de conception matérielle.

<!-- source-page: 8; block: en-0050 -->

## 3. Configuration du logiciel ACodec {#3-acodec-software-configuration}

<!-- source-page: 8; block: en-0051 -->

### 3.1 Configuration du noyau ACodec de RV1106/RV1103 {#31-rv1106rv1103-acodec-kernel-configuration}

<!-- source-page: 8; block: en-0052 -->

En prenant comme exemple le code du SDK Rockchip kernel-5.10, vous pouvez vous référer au fichier dtsi suivant :

<!-- source-page: 8; block: en-0053 -->

```text
arch/arm/boot/dts/rv1106-evb-v10.dtsi
```

<!-- source-page: 9; block: en-0054 -->

Premièrement, définissez un nœud acodec_sound qui décrit certaines informations de base de la carte son et renvoie au DAI (Digital Audio Interface) i2s0_8ch du côté contrôleur et à l'acodec DAI du côté périphérique:

<!-- source-page: 9; block: en-0055 -->

```text
    acodec_sound: acodec-sound {
        compatible = "simple-audio-card";
        simple-audio-card,name = "rv1106-acodec";
        simple-audio-card,format = "i2s";
        simple-audio-card,mclk-fs = <256>;
        simple-audio-card,cpu {
            sound-dai = <&i2s0_8ch>;
        };
        simple-audio-card,codec {
            sound-dai = <&acodec>;
        };
    };
```

<!-- source-page: 9; block: en-0056 -->

Activer I2S0 :

<!-- source-page: 9; block: en-0057 -->

```text
&i2s0_8ch {
    #sound-dai-cells = <0>;
    status = "okay";
};
```

<!-- source-page: 9; block: en-0058 -->

Activez ACodec et définissez la broche GPIO qui contrôle l'amplificateur de puissance externe :

<!-- source-page: 9; block: en-0059 -->

```text
&acodec {
    #sound-dai-cells = <0>;
    pa-ctl-gpios = <&gpio1 RK_PA1 GPIO_ACTIVE_HIGH>;
    status = "okay";
};
```

<!-- source-page: 9; block: en-0060 -->

Dans l'exemple ci-dessus, l'I2S0 à l'intérieur de RV1106/RV1103 peut être lié à ACodec.

<!-- source-page: 9; block: en-0061 -->

Il est à noter qu'il n'y a qu'un seul contrôleur I2S à l'intérieur de RV1106/RV1103, qui est I2S0. Si l'ACodec interne est activé, I2S0 sera occupé à ce moment-là, et il est connecté à ACodec par les fils de tête internes SoC. Par conséquent, dans ce scénario, les broches connectées à l'IO externe par I2S0 ne seront pas disponibles.

<!-- source-page: 9; block: en-0062 -->

### 3.2 Configuration du noyau ACodec RV1106B/RV1103B {#32-rv1106brv1103b-acodec-kernel-configuration}

<!-- source-page: 9; block: en-0063 -->

La configuration de RV1106B/RV1103B ACodec peut se référer à

<!-- source-page: 9; block: en-0064 -->

```text
arch/arm/boot/dts/rv1103b-evb.dtsi
    acodec_sound: acodec-sound {
        compatible = "simple-audio-card";
        simple-audio-card,name = "rv1103b-acodec";
        simple-audio-card,format = "i2s";
        simple-audio-card,mclk-fs = <256>;
        simple-audio-card,cpu {
            sound-dai = <&sai>;
        };
        simple-audio-card,codec {
            sound-dai = <&acodec>;
        };
    };
```

<!-- source-page: 10; block: en-0066 -->

On peut voir que le contrôleur d'interface audio numérique de RV1106B/RV1103B a été mis à niveau de I2S à SAI, qui doit être activé:

<!-- source-page: 10; block: en-0067 -->

```text
&sai {
    status = "okay";
};
```

<!-- source-page: 10; block: en-0068 -->

Vous devez également activer le nœud acodec :

<!-- source-page: 10; block: en-0069 -->

```text
&acodec {
    pa-ctl-gpios = <&gpio0 RK_PA3 GPIO_ACTIVE_HIGH>;
    status = "okay";
};
```

<!-- source-page: 10; block: en-0070 -->

### 3.3 Configuration du niveau d'utilisateur RV1106/RV1103 ACodec {#33-rv1106rv1103-acodec-user-level-configuration}

<!-- source-page: 10; block: en-0071 -->

Habituellement, nous pouvons utiliser l'outil commun et faisant autorité de minusculemix pour obtenir et définir les informations de nœud de contrôle que le codec expose à la couche utilisateur. Cependant, comme l'outil de minuscules mélanges a été recadré dans le SDK, rockit intègre l'outil rk_mpi_amix_test qui est équivalent à minuscules mélanges et peut être utilisé pour lister toutes les informations de contenu:

<!-- source-page: 10; block: en-0072 -->

```text
# rk_mpi_amix_test --list_contents
cmd parse result:
sound control id      : 0
control name          : (null)
control value         : (null)
list controls         : 0
list contents         : 1
Number of controls: 26
ctl     type    num     name                                    value
0       ENUM    1       I2STDM Digital Loopback Mode            , DisabledMode1Mode2Mode2 Swap
1       INT     1       ADC MIC Left Gain                       2 (range 0->3)
2       INT     1       ADC MIC Right Gain                      2 (range 0->3)
3       INT     1       ADC ALC Left Volume                     6 (range 0->31)
4       INT     1       ADC ALC Right Volume                    6 (range 0->31)
5       INT     1       ADC Digital Left Volume                 195 (range 0->255)
6       INT     1       ADC Digital Right Volume                195 (range 0->255)
7       ENUM    1       ADC HPF Cut-off                         , OffOn
8       INT     1       ALC AGC Left Volume                     12 (range 0->31)
9       INT     1       ALC AGC Right Volume                    12 (range 0->31)
10      INT     1       ALC AGC Left Max Volume                 7 (range 0->7)
11      INT     1       ALC AGC Right Max Volume                7 (range 0->7)
12      INT     1       ALC AGC Left Min Volume                 0 (range 0->7)
13      INT     1       ALC AGC Right Min Volume                0 (range 0->7)
14      ENUM    1       ALC AGC Left Switch                     , OffOn
15      ENUM    1       ALC AGC Right Switch                    , OffOn
16      ENUM    1       AGC Left Approximate Sample Rate        , 96KHz48KHz44.1KHz32KHz24KHz16KHz12KHz8KHz
17      ENUM    1       AGC Right Approximate Sample Rate       , 96KHz48KHz44.1KHz32KHz24KHz16KHz12KHz8KHz
18      ENUM    1       ADC Mode                                , DiffadcLSingadcLDiffadcRSingadcRSingadcLRDiffadcLR
19      ENUM    1       ADC MICBIAS Voltage VREFx0_8VREFx0_825VREFx0_85VREFx0_875, VREFx0_9VREFx0_925VREFx0_95VREFx0_975
20      ENUM    1       ADC Main MICBIAS                        Off, On
21      ENUM    1       ADC MIC Left Switch                     , WorkMute
22      ENUM    1       ADC MIC Right Switch                    , WorkMute
23      INT     1       DAC LINEOUT Volume                      26 (range 0->30)
24      INT     1       DAC HPMIX Volume                        1 (range 0->2)
25      ENUM    1       DAC Control Manually                    , NoneOffOn
```

<!-- source-page: 11; block: en-0074 -->

Il existe de nombreux nœuds, et nous allons présenter ici quelques informations sur les nœuds couramment utilisées :

<!-- source-page: 11; block: en-0075 -->

```text
0       ENUM    1       I2STDM Digital Loopback Mode            , DisabledMode1Mode2Mode2 Swap
```

<!-- source-page: 11; block: en-0076 -->

Ce noeud est en fait le nœud de contrôle exposé aux utilisateurs par I2S0, mais il est étroitement lié à ACodec. Il indique si le contrôleur I2STDM fonctionne en mode récupération. Dans l'information du noeud:

<!-- source-page: 11; block: en-0077 -->

Désactivé : état par défaut, le mode de récupération est désactivé

<!-- source-page: 11; block: en-0078 -->

Mode1 : convient aux scénarios d'utilisation 4 canaux. Les canaux 1 à 2 sont des données de capture MIC et les canaux 3 à 4 sont des données de récupération.

<!-- source-page: 11; block: en-0079 -->

Mode2 : convient aux scénarios d'utilisation 2 canaux. Le canal gauche contient les données du micro et le canal droit correspond aux données de lecture du canal droit.

<!-- source-page: 11; block: en-0080 -->

Mode2 Swap: adapté aux scénarios d'utilisation de 2ch. Le canal gauche est les données de récupération du canal gauche joué, et le canal droit est les données de collecte MIC. Mode2 Ordre de swap et mode2 des canaux sont opposés

<!-- source-page: 11; block: en-0081 -->

Par conséquent, si Mode2 et Mode2 Swap lisent des données 2 canaux, il est préférable d'effectuer un MIX logiciel avant d'envoyer les données à ACodec DAC, afin que le signal de référence de récupération soit plus proche du signal du chemin d'écho réel.

<!-- source-page: 11; block: en-0082 -->

Remarques : l'élément sélectionné affiché en style tinymix est ajouté avec une virgule "," à gauche. Par exemple, l'affichage « , Désactivé » signifie que l'état « Désactivé » est actuellement sélectionné, et ainsi de suite.

<!-- source-page: 12; block: en-0083 -->

```text
1       INT     1       ADC MIC Left Gain                       2 (range 0->3)
2       INT     1       ADC MIC Right Gain                      2 (range 0->3)
```

<!-- source-page: 12; block: en-0084 -->

ACodec ADC Boost Gain est le volume analogique de codec. La plage de valeurs valables est 1 ~ 3:

<!-- source-page: 12; block: en-0085 -->

vol 0 : désactivé et non recommandé

<!-- source-page: 12; block: en-0086 -->

tome 1 : 0dB

<!-- source-page: 12; block: en-0087 -->

tome 2 : 20 dB

<!-- source-page: 12; block: en-0088 -->

tome 3 : 12dB

<!-- source-page: 12; block: en-0089 -->

```text
3       INT     1       ADC ALC Left Volume                     6 (range 0->31)
4       INT     1       ADC ALC Right Volume                    6 (range 0->31)
```

<!-- source-page: 12; block: en-0090 -->

ACodec ADC ALC PGA Gain est le volume analogique de codec. La plage de valeurs est de 0~31:

<!-- source-page: 12; block: en-0091 -->

min : -9 dB (vol : 0)

<!-- source-page: 12; block: en-0092 -->

max : +37,5dB (vol : 31)

<!-- source-page: 12; block: en-0093 -->

pas : +1,5dB

<!-- source-page: 12; block: en-0094 -->

emplacement : 0dB (vol : 6)

<!-- source-page: 12; block: en-0095 -->

```text
5       INT     1       ADC Digital Left Volume                 195 (range 0->255)
6       INT     1       ADC Digital Right Volume                195 (range 0->255)
```

<!-- source-page: 12; block: en-0096 -->

ACodec ADC Digital Gain est le volume numérique de codec. La plage de valeurs est 0~255:

<!-- source-page: 12; block: en-0097 -->

min : -97,5 dB (vol : 0)

<!-- source-page: 12; block: en-0098 -->

max : +30dB (vol : 255)

<!-- source-page: 12; block: en-0099 -->

pas : +0,5dB

<!-- source-page: 12; block: en-0100 -->

emplacement : 0dB (vol : 195)

<!-- source-page: 12; block: en-0101 -->

```text
18      ENUM    1       ADC Mode                                , DiffadcLSingadcLDiffadcRSingadcRSingadcLRDiffadcLR
```

<!-- source-page: 12; block: en-0102 -->

« Diff » est l'abréviation de « Differential » ; "Sing" est l'abréviation de "Single-end". Utilisé pour configurer l'ACodec ADC pour qu'il fonctionne en mode différentiel ou asymétrique. La valeur par défaut est le mode différentiel « Diff ». Et afin de minimiser au maximum la consommation d'énergie, l'ADC active uniquement le canal gauche L. Par conséquent, « DiffadcL » est la préférence par défaut.

<!-- source-page: 12; block: en-0103 -->

Il convient de noter qu'en raison de l'orientation différente des puces, RV1103 ne supporte pas le ramassage à deux canaux en mode différentiel, c'est-à-dire qu'il ne supporte pas l'option « DiffadcLR ».

<!-- source-page: 12; block: en-0104 -->

```text
23      INT     1       DAC LINEOUT Volume                      26 (range 0->30)
```

<!-- source-page: 12; block: en-0105 -->

ACodec DAC Lineout Gain, la plage de valeurs du volume est de 0 à 30 :

<!-- source-page: 12; block: en-0106 -->

min : -39 dB (vol : 0)

<!-- source-page: 12; block: en-0107 -->

max : +6dB (volume : 30)

<!-- source-page: 13; block: en-0108 -->

pas : +1,5dB

<!-- source-page: 13; block: en-0109 -->

emplacement : 0dB (vol : 26)

<!-- source-page: 13; block: en-0110 -->

```text
24      INT     1       DAC HPMIX Volume                        1 (range 0->2)
```

<!-- source-page: 13; block: en-0111 -->

ACodec DAC HPMIX Gain, qui est le gain de préampli de Lineout, n'est généralement pas défini. La plage de valeurs de la valeur en volume est en fait 1 et 2:

<!-- source-page: 13; block: en-0112 -->

vol 0 : désactivé et non recommandé

<!-- source-page: 13; block: en-0113 -->

tome 1 : 0dB

<!-- source-page: 13; block: en-0114 -->

tome 2 : 6dB

<!-- source-page: 13; block: en-0115 -->

```text
25      ENUM    1       DAC Control Manually                    , NoneOffOn
```

<!-- source-page: 13; block: en-0116 -->

Les développeurs utilisent généralement le cadre multimédia avec le flux AO est toujours activé (toujours activé la carte son). En arrêtant la lecture, ils doivent simplement s'éteindre rapidement et sur le PA périphérique. Par conséquent, un nœud "Contrôle DAC manuellement" est ajouté ici:

<!-- source-page: 13; block: en-0117 -->

Aucun : État par défaut, le cadre multimédia doit être réellement fermé et AO Stream doit être activé pour contrôler l'activation et la mise hors tension de la carte son.

<!-- source-page: 13; block: en-0118 -->

Désactivé : lorsque l'AO Stream est toujours activé, vous pouvez simplement éteindre manuellement le périphérique PA pour rendre la lecture du haut-parleur silencieuse.

<!-- source-page: 13; block: en-0119 -->

On : Lorsque l'AO Stream est toujours activé et que l'état précédent est Off, vous pouvez rallumer manuellement le périphérique PA pour reprendre la lecture du haut-parleur.

<!-- source-page: 13; block: en-0120 -->

Les éléments ci-dessus sont des nœuds de contrôle de codec couramment utilisés par les développeurs pendant le processus de développement. Pour les autres options, vous pouvez vous référer au nom et aux options du contrôle et les configurer et les ajuster en fonction du projet spécifique.

<!-- source-page: 13; block: en-0121 -->

### 3.4 Configuration du niveau d'utilisateur de RV1106B/RV1103B ACodec {#34-rv1106brv1103b-acodec-user-level-configuration}

<!-- source-page: 13; block: en-0122 -->

Nous pouvons également utiliser rk_mpi_amix_test pour lister les nœuds de contrôle liés à RV1106B/RV1103B ACodec:

<!-- source-page: 13; block: en-0123 -->

```text
# rk_mpi_amix_test --list_contents
cmd parse result:
sound control id      : 0
control name          : (null)
control value         : (null)
list controls         : 0
list contents         : 1
Number of controls: 54
ctl     type    num     name                                    value
0       ENUM    1       SAI Transmit Start Mode Sel             , StandaloneChained
1       ENUM    1       SAI Receive Start Mode Sel              , StandaloneChained
2       ENUM    1       SAI Transmit SDOx Select                , AutoSDOx1SDOx2SDOx3SDOx4
3       ENUM    1       SAI Receive SDIx Select                 , AutoSDIx1SDIx2SDIx3SDIx4
4       INT     1       SAI Receive Mono Slot Select            0 (range 0->128)
5       ENUM    1       SAI Receive Mono Switch                 , DisableEnable
6       ENUM    1       SAI Transmit Mono Switch                , DisableEnable
7       ENUM    1       SAI SDI3 Loopback I2S LR Channel Sel    , L:MIC R:LPL:LP R:MIC
8       ENUM    1       SAI SDI2 Loopback I2S LR Channel Sel    , L:MIC R:LPL:LP R:MIC
9       ENUM    1       SAI SDI1 Loopback I2S LR Channel Sel    , L:MIC R:LPL:LP R:MIC
10      ENUM    1       SAI SDI0 Loopback I2S LR Channel Sel    , L:MIC R:LPL:LP R:MIC
11      ENUM    1       SAI SDI3 Loopback I2S LR Switch         , DisableEnable
12      ENUM    1       SAI SDI2 Loopback I2S LR Switch         , DisableEnable
13      ENUM    1       SAI SDI1 Loopback I2S LR Switch         , DisableEnable
14      ENUM    1       SAI SDI0 Loopback I2S LR Switch         , DisableEnable
15      ENUM    1       SAI SDI3 Loopback Src Select            , From SDO0From SDO1From SDO2From SDO3
16      ENUM    1       SAI SDI2 Loopback Src Select            , From SDO0From SDO1From SDO2From SDO3
17      ENUM    1       SAI SDI1 Loopback Src Select            , From SDO0From SDO1From SDO2From SDO3
18      ENUM    1       SAI SDI0 Loopback Src Select            , From SDO0From SDO1From SDO2From SDO3
19      ENUM    1       SAI SDI3 Loopback Switch                , DisableEnable
20      ENUM    1       SAI SDI2 Loopback Switch                , DisableEnable
21      ENUM    1       SAI SDI1 Loopback Switch                , DisableEnable
22      ENUM    1       SAI SDI0 Loopback Switch                , DisableEnable
23      ENUM    1       SAI Sync Out Switch                     , From CRUFrom IO
24      ENUM    1       SAI Sync In Switch                      , From IOFrom Sync Port
25      ENUM    1       SAI Receive PATH3 Source Select         From SDI0From SDI1From SDI2, From SDI3
26      ENUM    1       SAI Receive PATH2 Source Select         From SDI0From SDI1, From SDI2From SDI3
27      ENUM    1       SAI Receive PATH1 Source Select         From SDI0, From SDI1From SDI2From SDI3
28      ENUM    1       SAI Receive PATH0 Source Select         , From SDI0From SDI1From SDI2From SDI3
29      ENUM    1       SAI Transmit SDO3 Source Select         From PATH0From PATH1From PATH2, From PATH3
30      ENUM    1       SAI Transmit SDO2 Source Select         From PATH0From PATH1, From PATH2From PATH3
31      ENUM    1       SAI Transmit SDO1 Source Select         From PATH0, From PATH1From PATH2From PATH3
32      ENUM    1       SAI Transmit SDO0 Source Select         , From PATH0From PATH1From PATH2From PATH3
33      BOOL    1       SAI Clk Auto Switch                     Off
34      INT     1       SAI PCM Read Wait Time MS               0 (range 0->10000)
35      INT     1       SAI PCM Write Wait Time MS              0 (range 0->10000)
36      INT     1       ADC MIC Left Gain                       2 (range 0->3)
37      INT     1       ADC ALC Left Volume                     6 (range 0->31)
38      INT     1       ADC Digital Left Volume                 195 (range 0->255)
39      ENUM    1       ADC HPF Cut-off                         , OffOn
40      INT     1       ALC AGC Left Volume                     12 (range 0->31)
41      INT     1       ALC AGC Left Max Volume                 7 (range 0->7)
42      INT     1       ALC AGC Left Min Volume                 0 (range 0->7)
43      ENUM    1       ALC AGC Left Switch                     , OffOn
44      ENUM    1       AGC Left Approximate Sample Rate        , 96KHz48KHz44.1KHz32KHz24KHz16KHz12KHz8KHz
45      ENUM    1       ADC Mode                                , DiffadcLSingadcLDiffadcRSingadcRSingadcLRDiffadcLR
46      ENUM    1       ADC MICBIAS Voltage VREFx0_8VREFx0_825VREFx0_85VREFx0_875, VREFx0_9VREFx0_925VREFx0_95VREFx0_975
47      ENUM    1       ADC Main MICBIAS                        Off, On
48      ENUM    1       ADC MIC Left Switch                     , WorkMute
49      INT     1       DAC LINEOUT Volume                      26 (range 0->30)
50      INT     1       DAC HPMIX Volume                        1 (range 0->2)
51      ENUM    1       DAC Control Manually                    , NoneOffOn
52      ENUM    1       DAC VCM Manually                        , NoneOffOn
53      ENUM    1       Audio Mux Select                        , Path0Path1Path2Path3Path4Path5
```

<!-- source-page: 15; block: en-0126 -->

Comme vous pouvez le voir, puisque l'ACodec RV1106B/RV1103B n'a qu'une seule entrée ADC, la partie ADC "Right" est supprimée par rapport à la RV1106/RV1103, ne laissant que la partie "Left", et la configuration fonctionnelle est exactement la même que celle de la RV1106/RV1103. Une nouvelle fonction "Audio Mux Select" est ajoutée pour le contrôleur SAI afin de connecter la fonction interne ACodec et la fonction externe de commutation de canal IO:

<!-- source-page: 15; block: en-0127 -->

```text
53      ENUM    1       Audio Mux Select                        , Path0Path1Path2Path3Path4Path5
```

<!-- source-page: 15; block: en-0128 -->

Il existe 6 états de contrôle de chemin pour la commutation de canal :

<!-- source-page: 15; block: en-0129 -->

Path0 : Play : sortie uniquement à partir de ACodec Lineout ; Enregistrement : entrée uniquement depuis ACodec Mic (par défaut)

<!-- source-page: 15; block: en-0130 -->

Path1 : Lecture : Sortie uniquement à partir de ACodec Lineout ; Enregistrement : entrée uniquement depuis SAI SDI IO

<!-- source-page: 15; block: en-0131 -->

Path2 : Lecture : Sortie de ACodec Lineout et SAI SDO IO en même temps ; Enregistrement : entrée uniquement depuis ACodec Mic

<!-- source-page: 15; block: en-0132 -->

Path3 : Lecture : Sortie de ACodec Lineout et SAI SDO IO en même temps ; Enregistrement : entrée uniquement depuis SAI SDI IO

<!-- source-page: 15; block: en-0133 -->

Path4 : Lecture : Sortie uniquement depuis SAI SDO IO ; Enregistrement : entrée uniquement depuis ACodec Mic

<!-- source-page: 15; block: en-0134 -->

Path5 : Lecture : Sortie uniquement depuis SAI SDO IO ; Enregistrement : entrée uniquement depuis SAI SDI IO (à des fins de test uniquement, généralement non utilisé)

<!-- source-page: 15; block: en-0135 -->

En outre, grâce à la mise à niveau du contrôleur SAI, le RV1106/RV1103 original La partie I2S est très différente de la SAI actuelle, mais nous nous concentrons principalement sur la configuration liée au retour numérique RV1106B/RV1103B. Puisque RV1103B/RV1106B ACodec n'a qu'une seule entrée ADC, la Voie de données liée à l'entrée SAI est seulement la partie SDI0:

<!-- source-page: 15; block: en-0136 -->

```text
10      ENUM    1       SAI SDI0 Loopback I2S LR Channel Sel    , L:MIC R:LPL:LP R:MIC
```

<!-- source-page: 15; block: en-0137 -->

L:MIC R:LP: SAI SDI0 Sélection de canaux gauche et droit pour le mode loopback: canal gauche est MIC, canal droit est loopback

<!-- source-page: 15; block: en-0138 -->

L:LP R:MIC: SAI SDI0 Sélection de canaux gauche et droit pour le mode loopback: canal droit est MIC, canal gauche est loopback

<!-- source-page: 15; block: en-0139 -->

```text
14      ENUM    1       SAI SDI0 Loopback I2S LR Switch         , DisableEnable
```

<!-- source-page: 16; block: en-0140 -->

SAI SDI0 Le commutateur de sélection des canaux gauche et droit du mode acquisition est désactivé par défaut et reste en mode transmission de données. Activez-le lorsque l'acquisition numérique est nécessaire.

<!-- source-page: 16; block: en-0141 -->

```text
18      ENUM    1       SAI SDI0 Loopback Src Select            , From SDO0From SDO1From SDO2From SDO3
```

<!-- source-page: 16; block: en-0142 -->

Indique la sélection des données de sortie de référence Lane après que SAI SDI0 commence l'acquisition numérique. Depuis RV1106B/RV1103B ACodec prend uniquement en charge l'enregistrement et la lecture mono, seul SDO0 est pris en charge comme référence ici. Gardez l'état par défaut.

<!-- source-page: 16; block: en-0143 -->

```text
22      ENUM    1       SAI SDI0 Loopback Switch                , DisableEnable
```

<!-- source-page: 16; block: en-0144 -->

Interrupteur de récupération numérique de SAI SDI0 Lane. Il est désactivé par défaut et peut être activé lorsque la récupération est nécessaire.

<!-- source-page: 16; block: en-0145 -->

En résumé, si vous souhaitez configurer entièrement la récupération unique d'un seul MIC, vous pouvez la configurer selon la commande suivante :

<!-- source-page: 16; block: en-0146 -->

```text
rk_mpi_amix_test --control "SAI SDI0 Loopback I2S LR Channel Sel" --value "L:MIC R:LP"
rk_mpi_amix_test --control "SAI SDI0 Loopback Src Select" --value "From SDO0"
rk_mpi_amix_test --control "SAI SDI0 Loopback I2S LR Switch" --value "Enable"
rk_mpi_amix_test --control "SAI SDI0 Loopback Switch" --value "Enable"
```

<!-- source-page: 16; block: en-0147 -->

Puisque les registres "SAI SDI0 Loopback I2S LR Channel Sel" et "SAI SDI0 Loopback Src Select" maintiennent l'état requis après la mise en marche, la commande de configuration permettant l'acquisition numérique peut généralement être omise comme suit:

<!-- source-page: 16; block: en-0148 -->

```text
rk_mpi_amix_test --control "SAI SDI0 Loopback I2S LR Switch" --value "Enable"
rk_mpi_amix_test --control "SAI SDI0 Loopback Switch" --value "Enable"
```

<!-- source-page: 16; block: en-0149 -->

RV1106B/RV1103B Exemple de capture à 2 canaux, le canal gauche est MIC et le canal droit est loopback :

<!-- source-page: 16; block: en-0150 -->

![Illustration technique de la source : 3.4 RV1106B/RV1103B ACodec Configuration du niveau utilisateur (p. 16)](/docs/rockchip-rv-acodec/assets/en-p016-fig01.webp)

<!-- source-page: 16; block: en-0151 -->

### 3.5 Configuration de niveau utilisateur de RV1126B/RV1126BP ACodec {#35-rv1126brv1126bp-acodec-user-level-configuration}

<!-- source-page: 16; block: en-0152 -->

Actuellement, le dernier code du noyau SDK permet ADC0 et ADC1 par défaut :

<!-- source-page: 17; block: en-0153 -->

```text
commit b69407b9ad1232f35ae108fd8755d962fcdeda84
Author: Xing Zheng <zhengxing@rock-chips.com>
Date:   Tue Jul 1 18:44:24 2025 +0800
    arm64: dts: rockchip: rv1126b-evb: enable both acodec_pmu and acodec for 4ch capture by
default
```

<!-- source-page: 17; block: en-0154 -->

Vous pouvez vous référer au correctif suivant via le code d'ingénierie pour confirmer s'il est activé :

<!-- source-page: 17; block: en-0155 -->

```text
diff --git a/arch/arm64/boot/dts/rockchip/rv1126b-evb2-v10.dtsi b/arch/arm64/boot/dts/rockchip/rv1126b-evb2-v10.dtsi
index 1ca72d41c5ab..cf6b5788ea5e 100644
--- a/arch/arm64/boot/dts/rockchip/rv1126b-evb2-v10.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rv1126b-evb2-v10.dtsi
@@ -445,7 +445,6 @@ &rtc {
 };
 &sai2 {
-       rockchip,sai-rx-route = <1 0 2 3>;
        status = "okay";
        /delete-property/ pinctrl-names;
        /delete-property/ pinctrl-0;
diff --git a/arch/arm64/boot/dts/rockchip/rv1126b-evb.dtsi b/arch/arm64/boot/dts/rockchip/rv1126b-evb.dtsi
index eb3879ca4c5f..8ca9b5b9a32c 100644
--- a/arch/arm64/boot/dts/rockchip/rv1126b-evb.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rv1126b-evb.dtsi
@@ -20,7 +20,7 @@ acodec_sound: acodec-sound {
                rockchip,format = "i2s";
                rockchip,mclk-fs-mapping = <256 1024>;
                rockchip,cpu = <&sai2>;
-               rockchip,codec = <&audio_codec>, <&acdcdig_dsm>;
+               rockchip,codec = <&audio_codec_pmu>, <&audio_codec>, <&acdcdig_dsm>;
        };
        adc-keys {
diff --git a/arch/arm64/boot/dts/rockchip/rv1126b-evb1-v10.dtsi b/arch/arm64/boot/dts/rockchip/rv1126b-evb1-v10.dtsi
index 31faaa3ad88b..da82560304cd 100644
--- a/arch/arm64/boot/dts/rockchip/rv1126b-evb1-v10.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rv1126b-evb1-v10.dtsi
@@ -132,6 +132,10 @@ &acodec_sound {
        status = "okay";
 };
+&audio_codec_pmu {
+       status = "okay";
+};
+
 &audio_codec {
        status = "okay";
 };
```

<!-- source-page: 18; block: en-0157 -->

Par conséquent, le contenu d’une carte son par défaut ressemble généralement à ceci :

<!-- source-page: 18; block: en-0158 -->

```text
# rk_mpi_amix_test --list_contents 1
cmd parse result:
sound control id      : 0
control name          : (null)
control value         : (null)
list controls         : 0
list contents         : 1
ctl     type    num     name                            value
0       BOOL    1       Headphone Switch                1
1       BOOL    1       ACodec ADC Switch               0
2       INTE    1       ACodec Digital Gain Volume      0(0->127)
3       ENUM    1       ACodec HPF Cutoff               ,"3.79Hz" "60Hz" "243Hz" "493Hz"
4       BOOL    1       ACodec HPF Switch               0
5       INTE    1       ACodec PGA Gain Volume          16(0->31)
6       BOOL    1       ACodec_LP ADC Switch            0
7       INTE    1       ACodec_LP Digital Gain Volume   0(0->127)
8       ENUM    1       ACodec_LP HPF Cutoff            ,"3.79Hz" "60Hz" "243Hz" "493Hz"
9       BOOL    1       ACodec_LP HPF Switch            0
10      INTE    1       ACodec_LP PGA Gain Volume       16(0->31)
11      INTE    2       DAC Digital Volume              255(0->510) 255(0->510)
12      ENUM    1       DAC HPF Cutoff                  ,"80Hz" "100Hz" "120Hz" "140Hz"
13      BOOL    1       DAC HPF Switch                  0
14      BOOL    1       Headset Mic Switch              1
15      BOOL    1       Main Mic Switch                 1
16      ENUM    1       Power Amplifier                 ,"Off" "On"
17      BOOL    1       SAI2 Clk Auto Switch            0
18      INTE    1       SAI2 Receive Mono Slot Select   0(0->128)
19      ENUM    1       SAI2 Receive Mono Switch        ,"Disable" "Enable"
20      ENUM    1       SAI2 Receive PATH0 Source Sele  ,"From SDI0" "From SDI1" "From SDI2" "From SDI3"
21      ENUM    1       SAI2 Receive PATH1 Source Sele  "From SDI0" ,"From SDI1" "From SDI2" "From SDI3"
22      ENUM    1       SAI2 Receive PATH2 Source Sele  "From SDI0" "From SDI1" ,"From SDI2" "From SDI3"
23      ENUM    1       SAI2 Receive PATH3 Source Sele  "From SDI0" "From SDI1" "From SDI2" ,"From SDI3"
24      ENUM    1       SAI2 Receive SDIx Select        ,"Auto" "SDIx1" "SDIx2" "SDIx3" "SDIx4"
25      ENUM    1       SAI2 Receive Start Mode Sel     ,"Standalone" "Chained"
26      ENUM    1       SAI2 SDI0 Loopback I2S LR Chan  ,"L:MIC R:LP" "L:LP R:MIC"
27      ENUM    1       SAI2 SDI0 Loopback I2S LR Swit  ,"Disable" "Enable"
28      ENUM    1       SAI2 SDI0 Loopback Src Select   ,"From SDO0" "From SDO1" "From SDO2" "From SDO3"
29      ENUM    1       SAI2 SDI0 Loopback Switch       ,"Disable" "Enable"
30      ENUM    1       SAI2 SDI1 Loopback I2S LR Chan  ,"L:MIC R:LP" "L:LP R:MIC"
31      ENUM    1       SAI2 SDI1 Loopback I2S LR Swit  ,"Disable" "Enable"
32      ENUM    1       SAI2 SDI1 Loopback Src Select   ,"From SDO0" "From SDO1" "From SDO2" "From SDO3"
33      ENUM    1       SAI2 SDI1 Loopback Switch       ,"Disable" "Enable"
34      ENUM    1       SAI2 SDI2 Loopback I2S LR Chan  ,"L:MIC R:LP" "L:LP R:MIC"
35      ENUM    1       SAI2 SDI2 Loopback I2S LR Swit  ,"Disable" "Enable"
36      ENUM    1       SAI2 SDI2 Loopback Src Select   ,"From SDO0" "From SDO1" "From SDO2" "From SDO3"
37      ENUM    1       SAI2 SDI2 Loopback Switch       ,"Disable" "Enable"
38      ENUM    1       SAI2 SDI3 Loopback I2S LR Chan  ,"L:MIC R:LP" "L:LP R:MIC"
39      ENUM    1       SAI2 SDI3 Loopback I2S LR Swit  ,"Disable" "Enable"
40      ENUM    1       SAI2 SDI3 Loopback Src Select   ,"From SDO0" "From SDO1" "From SDO2" "From SDO3"
41      ENUM    1       SAI2 SDI3 Loopback Switch       ,"Disable" "Enable"
42      ENUM    1       SAI2 Sync In Switch             ,"From IO" "From Sync Port"
43      ENUM    1       SAI2 Sync Out Switch            ,"From CRU" "From IO"
44      ENUM    1       SAI2 Transmit Mono Switch       ,"Disable" "Enable"
45      ENUM    1       SAI2 Transmit SDO0 Source Sele  ,"From PATH0" "From PATH1" "From PATH2" "From PATH3"
46      ENUM    1       SAI2 Transmit SDO1 Source Sele  "From PATH0" ,"From PATH1" "From PATH2" "From PATH3"
47      ENUM    1       SAI2 Transmit SDO2 Source Sele  "From PATH0" "From PATH1" ,"From PATH2" "From PATH3"
48      ENUM    1       SAI2 Transmit SDO3 Source Sele  "From PATH0" "From PATH1" "From PATH2" ,"From PATH3"
49      ENUM    1       SAI2 Transmit SDOx Select       ,"Auto" "SDOx1" "SDOx2" "SDOx3" "SDOx4"
50      ENUM    1       SAI2 Transmit Start Mode Sel    ,"Standalone" "Chained"
51      BOOL    1       Speaker Switch                  1
52      BOOL    1       hp switch                       0
53      BOOL    1       spk switch                      0
54      INTE    1       SAI2 PCM Read Wait Time MS      0(0->10000)
55      INTE    1       SAI2 PCM Write Wait Time MS     0(0->10000)
```

<!-- source-page: 19; block: en-0160 -->

Puisque les RV1126B ADC0 et ADC1 occupent chacune une ligne de données I2S, SDI0 et SDI1, respectivement, chaque ligne SDI reçoit deux canaux identiques de données lors de l'enregistrement. Par exemple, les canaux gauche et droit de SDI0 sont connectés aux données MIC0 de ADC0, et les canaux gauche et droit de SDI1 sont connectés aux données MIC1 de ADC1.

<!-- source-page: 19; block: en-0161 -->

Par conséquent, qu'il s'agisse d'un microphone simple ou double, il est recommandé d'activer la fonction de capture sur SDI0 et SDI1:

<!-- source-page: 19; block: en-0162 -->

```text
rk_mpi_amix_test --control 'SAI2 SDI0 Loopback I2S LR Switch' --value 'Enable'
rk_mpi_amix_test --control 'SAI2 SDI0 Loopback Switch' --value 'Enable'
rk_mpi_amix_test --control 'SAI2 SDI1 Loopback I2S LR Switch' --value 'Enable'
rk_mpi_amix_test --control 'SAI2 SDI1 Loopback Switch' --value 'Enable'
```

<!-- source-page: 19; block: en-0163 -->

Ainsi, les données audio numériques lues par défaut via SAI2 SDO0 peuvent être directement obtenues à partir du canal de droite de SDI0 et SDI1.

<!-- source-page: 19; block: en-0164 -->

Pour un scénario de capture audio commun à 2 canaux mic + 1 canal, le RV1126B utilise par défaut l'architecture alsa-lib complète et prend en charge la configuration asound.conf (à noter que asound.conf doit être placé dans le répertoire /etc):

<!-- source-page: 19; block: en-0165 -->

```text
# Copyright (c) 2025 Rockchip Electronics Co. Ltd.
# Author: Xing Zheng <zhengxing@rock-chips.com>
pcm.!default {
    type asym
    playback.pcm "play_plug"
    capture.pcm "capt_softvol"
}
ctl.!default {
    type hw
    card 0
}
# ---------- Capture ----------
pcm.cap_multi {
    type multi
    slaves.a.pcm "hw:0,0"
    slaves.a.channels 4
    bindings.0.slave a
    bindings.0.channel 0
    bindings.1.slave a
    bindings.1.channel 2
    bindings.2.slave a
    bindings.2.channel 1
}
pcm.capt_plug {
    type plug
    slave.pcm "cap_multi"
}
pcm.capt_softvol {
    type softvol
    slave.pcm "capt_plug"
    control.name "Master Capture Volume"
    control.card 0
    min_dB -51.0
    max_dB 0.0
    resolution 101
}
# ---------- Playback ----------
pcm.play_softvol {
    type softvol
    slave.pcm "hw:0,0"
    control.name "Master Playback Volume"
    control.card 0
    min_dB -51.0
    max_dB 0.0
    resolution 101
}
pcm.play_plug {
    type plug
    slave.pcm "play_softvol"
}
```

<!-- source-page: 21; block: en-0168 -->

Ensuite, reportez-vous à test_mpi_ai.cpp côté application et modifiez-le comme suit pour ajuster les bitmaps de disposition de Rec 2ch et Ref 1ch respectivement pendant l'enregistrement à 3 canaux :

<!-- source-page: 21; block: en-0169 -->

```text
diff --git a/src/tests/rt_mpi/mod/test_mpi_ai.cpp b/src/tests/rt_mpi/mod/test_mpi_ai.cpp
index 682467c03..798907c0d 100644
--- a/src/tests/rt_mpi/mod/test_mpi_ai.cpp
+++ b/src/tests/rt_mpi/mod/test_mpi_ai.cpp
@@ -757,9 +760,13 @@ RK_S32 test_init_ai_vqe(TEST_AI_CTX_S *params) {
     stAiVqeConfig.s32WorkSampleRate = params->s32SampleRate;
     stAiVqeConfig.s32FrameSample = params->s32SampleRate * params->s32VqeGapMs / 1000;
+    /* FIXME: for capture with more channel */
     if (params->s32DeviceChannel == 4) {
         stAiVqeConfig.s64RefChannelType = 0x0c;
         stAiVqeConfig.s64RecChannelType = 0x03;
+    } else if (params->s32DeviceChannel == 3) {
+        stAiVqeConfig.s64RefChannelType = 0x04;
+        stAiVqeConfig.s64RecChannelType = 0x03;
     } else {
         stAiVqeConfig.s64RefChannelType = 0x02;
         stAiVqeConfig.s64RecChannelType = 0x01;
```

<!-- source-page: 21; block: en-0170 -->

Utilisez l'enregistrement rk_mpi_ai_test 3ch et spécifiez le noeud d'entrée comme "défaut" pour sound_card_name:

<!-- source-page: 21; block: en-0171 -->

```text
export rt_dump_skv_inout=true
rk_mpi_ai_test --sound_card_name=default --device_rate 8000 --device_ch 3 --out_rate 8000 --out_ch 1 --output /tmp --vqe_enable 1 --vqe_cfg /tmp/config_aivqe.json
```

<!-- source-page: 21; block: en-0172 -->

L'arrangement prévu des données MIC0/MIC1/Loopback0 est le suivant. Les diagrammes suivants sont les diagrammes de domaine temps et fréquence de ces trois canaux:

<!-- source-page: 21; block: en-0173 -->

![Illustration technique de la source : 3.5 RV1126B/RV1126BP ACodec Configuration du niveau utilisateur (p. 21)](/docs/rockchip-rv-acodec/assets/en-p021-fig01.webp)

<!-- source-page: 22; block: en-0174 -->

## 4. Commandes d'essai ACodec couramment utilisées {#4-acodec-commonly-used-test-commands}

<!-- source-page: 22; block: en-0175 -->

Puisque l'environnement d'exploitation RV1106/RV1103/RV1106B/RV1103B est généralement basé sur le framework rockit, voici une combinaison d'exemples de base et de commandes rockit.

<!-- source-page: 22; block: en-0176 -->

### 4.1 Commandes de test de lecture couramment utilisées {#41-commonly-used-playback-test-commands}

<!-- source-page: 22; block: en-0177 -->

Ce qui suit utilise un PCM avec un taux d'échantillonnage de 16kHz/2ch/16bit comme source sonore de lecture. La commande rk_mpi_ao_test gère une profondeur de 16 bits par défaut. dans lequel les paramètres « device_rate=16000 » et « input_rate=16000 » sont identiques, indiquant que la fonction de rééchantillonnage n'a pas besoin d'être activée ; le paramètre "input_ch=2" doit correspondre à la source sonore originale 2ch :

<!-- source-page: 22; block: en-0178 -->

```text
rk_mpi_ao_test -i /tmp/sine_16k_500_1000_0dbfs.wav --sound_card_name=hw:0,0 --device_ch=2 --device_rate=16000 --input_rate=16000 --input_ch=2
```

<!-- source-page: 22; block: en-0179 -->

Le fichier sine_16k_500_1000_0dbfs.wav peut être téléchargé à partir de : https://redmine.rock-chips.com/attachments/2297743.

<!-- source-page: 22; block: en-0180 -->

Pour plus d'informations sur l'utilisation des paramètres de commande, veuillez vous référer aux documents relatifs à "MPI" dans le répertoire du projet SDK Rockit et aux cas de test pertinents dans le répertoire d'exemples mpi.

<!-- source-page: 22; block: en-0181 -->

### 4.2 Commandes de test de capture couramment utilisées {#42-commonly-used-capture-test-commands}

<!-- source-page: 22; block: en-0182 -->

Ce qui suit utilise un enregistrement au format PCM avec un taux d'échantillonnage de 16kHz/2ch/16bit. La commande rk_mpi_ai_test traite également une profondeur de 16 bits par défaut. dans lequel les paramètres « device_rate=16000 » et « input_rate=16000 » sont identiques, indiquant que la fonction de rééchantillonnage n'a pas besoin d'être activée ; les paramètres "device_ch=2" et "input_ch=2" sont les mêmes, indiquant que le traitement du canal n'est pas requis. Les données générées par l'enregistrement sont le fichier cap_out.pcm dans le répertoire /tmp.

<!-- source-page: 22; block: en-0183 -->

```text
rk_mpi_ai_test --sound_card_name=hw:0,0 --device_rate=16000 --device_ch=2 --out_rate=16000 --out_ch=2 --output=/tmp
```

<!-- source-page: 22; block: en-0184 -->

Pour plus d'informations sur l'utilisation des paramètres de commande, veuillez vous référer au chapitre « Étapes de débogage AO/AI » dans « Rockchip_Developer_Guide_MPI_FAQ.pdf ».

{% endraw %}
