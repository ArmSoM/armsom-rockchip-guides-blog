---
title: 'Pilotes de capteur de caméra Rockchip: V4L2, démarrage rapide MCU, AOV et synchronisation'
description: 'Pilotes de capteur de caméra Rockchip: V4L2, MCU démarrage rapide, AOV et synchronisation — V1.1.0'
excerpt: 'Pilotes de capteur de caméra Rockchip: V4L2, démarrage rapide MCU, AOV et synchronisation'
translation_key: 182-rockchip-camera-driver
slug: 182-rockchip-camera-driver
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: camera
products: []
tags:
- ArmSoM
- Rockchip
- Appareil photo
- V4L2
- MCU
- AOV
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Contenu technique complet de la version chinoise. Il n'existe pas de PDF français; les traductions en anglais/RU/DE sont complètes. Les cinq chiffres proviennent de la source chinoise et conservent les étiquettes chinoises. Portée de la source: RV1109/RV1126 et RK356X Linux4.19; RK3588, RK3576, RV1106/RV1103, RV1106B/RV1103B Linux5.10; RV1126B Linux6.1. Référence de la plateforme ArmSoM uniquement: adapter les cartes, le module caméra, SDK/BSP, la puissance/IOMUX et les API du noyau individuellement. Pas de soutien universel. Les temps de démarrage et les pourcentages de défaillance sont des allégations de source, et non des mesures ArmSoM. Aucune commande matérielle exécutée.

> Questions de source : les signatures de la sonde, de l'enlèvement et de l'ioctl diffèrent entre les définitions et les tableaux; chacune est conservée. On ne peut pas deviner la duplication SC200AI_LGAIN, les orthographes denominato/Ctrol/intput et les références croisées incorrectes. La rotation verticale n'est pas de 180°. Section6.5 Pourcentages90 %/9%/1%, les limites de l'IPIM, les valeurs de l'œil/du sommeil/de la terminaison ne sont pas vérifiées. Ne pas appliquer directement -50.- au sol ; les ingénieurs en matériel doivent évaluer le PHY, la conception de référence et les spécifications réelles pour éviter les dommages. Restez dans les cotes, éteindre avant de se reconnecter, restaurer les changements temporaires power_off. Les modèles de test internes ne valident pas les pixels morts optiques.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

## 2. Préparation au débogage {#2-preparation-for-debugging}

Préparer les matériaux suivants avant de déboguer le pilote de caméra:

### 2.1 Vérifier les spécifications de l'hôte {#21-verify-host-specifications}

Vérifier la résolution maximale prise en charge de la plateforme hôte, la limite supérieure de fréquence d'entrée, le débit maximal par voie, le nombre de voies supporté et le type d'interface d'entrée pour ce capteur.

### 2.2 Fiche de données du capteur {#22-sensor-datasheet}

Obtenir la fiche technique du fabricant du capteur pour vérifier les tensions d'alimentation et le séquençage de l'alimentation en marche/arrêt; ID de puce pour la vérification de la sonde; temps d'exposition et réglage du gain et changement de la vitesse de l'image; support en mode esclave, câblage multicaméra et configuration de registre; support en mode test et HDR; et configuration miroir/dérapage.

### 2.3 Initialiser les paramètres du capteur {#23-sensor-initialize-settings}

Obtenir la liste de configuration du registre des capteurs, normalement auprès de son fabricant. Spécifiez la résolution, le taux d'image, le nombre de voies, le taux par voie, VTS, HTS, la largeur du bit et l'horloge principale. Préparer au moins des séquences de résolution standard; ajouter des séquences de binning/crop spéciales selon les besoins du projet. Exemple de SmartSens : cleaned_0x2b_SC530AI_27Minput_1080Mbps_2lane_10bit_1920x1080_60fps.ini. Son nom de fichier identifie le capteur SC530AI, MCLK 27Mhz fourni par l'hôte, le débit MIPI de capteur à hôte 1080Mbps par voie, 2 voies, 10bit, 1920x1080 (1080p) et le taux d'image 60pfs (orthographe source).

Le modèle suivant demande la configuration du fabricant du capteur; sélectionnez les rubriques appropriées au projet.

```text
sensor: XXXX
mclk: 24MHz/27Mhz/37.5Mhz
mode: raw8/raw10/raw12/raw16
output: 720p/1080p/1440p/... (resolution)
interface: mipi 1/2/4 Lane
frame rate: 30/60/120 fps
host: RK3588/RV1106/RV1103B/RV1126B/...
product: doorbell/doorbell/IPC/... (optional; source duplicates doorbell)
```

## 3. Développement des moteurs {#3-driver-development}

### 3.1 Code du pilote {#31-writing-driver-code}

Baser un nouveau pilote de capteur sur un capteur spécifié de la même manière dans le noyau/pilotes/média/i2c/ ou sur un modèle voisin du même fabricant. Les chapitres suivants utilisent SmartSens SC200AI pour expliquer le processus de développement de la plateforme RK.

#### 3.1.1 Paramètres importants du capteur {#311-important-sensor-parameters}

La structure du mode capteur définit des paramètres importants. Remplissez-les avec précision pour chaque résolution.

```text
struct XXXX_mode {
    u32 bus_fmt;    //输出像素格式
    u32 width;      //输出宽度
    u32 height;     //输出⾼度
    struct v4l2_fract max_fps; //最⼤输出帧率
    u32 hts_def;    //默认⾏总周期
    u32 vts_def;    //默认帧总周期
    u32 exp_def;    //默认曝光值
    u32 mipi_freq_idx;//链接频率索引值
    u32 bpp;        //每像素所⽤bit数
    const struct regval *reg_list; //寄存器列表
    u32 hdr_mode;   //宽动态模式
    u32 vc[PAD_MAX];//虚拟通道数组
};
```

Le tableau supported_modes stocke les structures de mode pour les résolutions supportées, traversées et appariées lors de l'initialisation de la sonde ou des modifications de résolution. Exemple SC200AI :

```text
static const struct sc200ai_mode supported_modes[] = {
    { // 1080p 30fps 线性配置参数
    .width = 1920,
    .height = 1080,
    .max_fps = {
        .numerator = 10000,
        .denominator = 300000,
    },
    .exp_def = 0x0080,
    .hts_def = 0x44C * 2,
    .vts_def = 0x0465,
    .bus_fmt = MEDIA_BUS_FMT_SBGGR10_1X10,
    .reg_list = sc200ai_linear_10_1920x1080_30fps_regs,
    .hdr_mode = NO_HDR,
    .bpp = 10,
    .mipi_freq_idx = 1,
    .vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_0,
},
{ // 540p 120fps 线性配置参数
    .width = 960,
    .height = 540,
    .max_fps = {
        .numerator = 10000,
        .denominator = 1200000,
    },
    .exp_def = 0x0080,
    .hts_def = 0x420,
    .vts_def = 0x249,
    .bus_fmt = MEDIA_BUS_FMT_SBGGR10_1X10,
    .reg_list = sc200ai_linear_10_960x540_120fps_regs,
    .hdr_mode = NO_HDR,
    .bpp = 10,
    .mipi_freq_idx = 0,
    .vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_0,
},
{ // 1080p 30fps 宽动态配置参数
    .width = 1920,
    .height = 1080,
    .max_fps = {
        .numerator = 10000,
        .denominator = 300000,
    },
    .exp_def = 0x0080,
    .hts_def = 0x44C * 2,
    .vts_def = 0x08CC,
    .bus_fmt = MEDIA_BUS_FMT_SBGGR10_1X10,
    .reg_list = sc200ai_hdr_10_1920x1080_regs,
    .hdr_mode = HDR_X2,
    .bpp = 10,
    .mipi_freq_idx = 1,
    .vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_1,
    .vc[PAD1] = V4L2_MBUS_CSI2_CHANNEL_0,//L->csi wr0
    .vc[PAD2] = V4L2_MBUS_CSI2_CHANNEL_1,
    .vc[PAD3] = V4L2_MBUS_CSI2_CHANNEL_1,//M->csi wr2
},
}
```

Paramètres:

bus_fmt est la disposition du pixel de sortie du capteur. La séquence du fournisseur spécifie habituellement la largeur du bit (p. ex. 10bit); BGGR indique l'ordre de Bayer. L'ordre incorrect de Bayer produit toujours une image, mais avec un casting de couleur.

largeur et hauteur sont les dimensions de sortie efficaces et les paramètres les plus importants, généralement plus petits que les hts et les vts.

max_fps est le taux d'image maximal du mode, denominato / numérateur (orthographe source); le numérateur est généralement inchangé. Pour exactement 30 images/s, le dénominateur est 300000.

exp_def est une exposition par défaut; hts_def est un total de points par ligne; vts_def est un total de lignes par cadre. Définissez tous les registres d'initialisation. La valeur incorrecte de vts_def affecte la vitesse de l'image.

global_reg_list contient des registres d'initialisation communs et peut être vide; reg_list est la séquence du registre des fournisseurs. hdr_mode sélectionne NO_HDR pour une opération linéaire ou HDR_X2/HDR_X3 pour une fusion HDR à deux/trois images.

Indices link_freq_idx link_freq_menu_items. Les fabricants donnent normalement des Mbps par voie; MIPI échantillonne les deux bords de l'horloge, donc la fréquence de l'horloge est la moitié du taux de transfert. La première séquence linéaire est 720Mbps, donc MIPI/link_freq est 360M. Une valeur incorrecte empêche facilement la capture; vérifiez-la à plusieurs reprises. bpp est bits par pixel.

Les lignes et les HDR diffèrent dans hdr_mode et le tableau de canaux virtuels vc. Ligne: hdr_mode = NO_HDR, vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_0. HDR: hdr_mode = HDR_X2/HDR_X3; vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_0; vc[PAD1] = V4L2_MBUS_CSI2_CHANNEL_0; vc[PAD2] = V4L2_MBUS_CSI2_CHANNEL_1; vc[PAD3] = V4L2_MBUS_CSI2_CHANNEL_1.

#### 3.1.2 Registres de capteurs importants {#312-important-sensor-registers}

Les registres importants suivants peuvent être utilisés pour le développement du pilote de capteurs; les détails varient selon le fabricant et le modèle.

##### 3.1.2.1 Chip id {#3121-chip-id}

L'identifiant de puce identifie chaque capteur lors du chargement du pilote. L'interface de la sonde la vérifie; la source traite un ID correct comme preuve de reconnaissance normale, de communication de lecture/écriture I2C et de tension d'alimentation.

```text
#define CHIP_ID                 0xcb1c
#define SC200AI_REG_CHIP_ID     0x3107
```

Certains capteurs n'ont pas d'identifiant de puce. Pour vérifier la reconnaissance et l'attachement, lisez un ou plusieurs registres en lecture seule et vérifiez leurs valeurs par défaut.

##### 3.1.2.2 Mode de contrôle {#3122-ctrol-mode}

Le registre de contrôle de démarrage/arrêt du flux est normalement écrit après que tous les autres registres de capteurs ont été programmés avec succès.

```text
#define SC200AI_REG_CTRL_MODE       0x0100
#define SC200AI_MODE_SW_STANDBY     0x0
#define SC200AI_MODE_STREAMING      BIT(0)
```

Ne pas configurer ce registre dans la séquence du registre. Les appels d'interface start/stop contrôlent ses écritures séparément.

##### 3.1.2.3 Exposition {#3123-exposure-reg}

Les registres de contrôle d'exposition peuvent différer entre les modes linéaire et HDR; consulter le manuel du capteur.

```text
#define SC200AI_REG_EXPOSURE_H      0x3e00  //⻓曝光最⾼位
#define SC200AI_REG_EXPOSURE_M      0x3e01  //⻓曝光中间位
#define SC200AI_REG_EXPOSURE_L      0x3e02  //⻓曝光最低位
#define SC200AI_REG_SEXPOSURE_H     0x3e22  //短曝光最⾼位
#define SC200AI_REG_SEXPOSURE_M     0x3e04  //短曝光中间位
#define SC200AI_REG_SEXPOSURE_L     0x3e05  //短曝光最低位
#define SC200AI_EXPOSURE_MIN        1       //最新曝光⾏，⼀般不改，除⾮sensor有最⼩曝光限制
#define SC200AI_EXPOSURE_STEP       1       //曝光步进，⼀般不⽤修改
```

Les registres d'exposition peuvent dépasser 16bits : par exemple, une valeur de 24bits a des octets élevés, moyens et bas et nécessite plusieurs écritures. L'exposition à une image longue ou courte peut nécessiter des écritures séparées. Les gains peuvent nécessiter des formules spécifiques : le gain analogique peut être linéaire ou basé sur une table; le gain numérique peut être un facteur de point flottant représenté en point fixe, comme Q8.8.

##### 3.1.2.4 Gains {#3124-gain-reg}

Les registres de gains contrôlent le gain analogique et numérique. Chacun peut avoir un gain grossier (généralement la partie entière) et un gain fin (généralement la partie fractionnelle).

Gain analogique amplifie la tension du capteur dans le domaine analogique avant l'ADC. Il affecte le bruit moins que le gain numérique, mais sa portée est limitée et le gain excessif augmente le bruit et la distorsion non linéaire. Registres : ANA_GAIN (coeurs), ANA_FINE_GAIN (fin).

Le gain numérique multiplie les valeurs numériques brutes, p. ex. 10bit/12bit, après l'ADC. Il est simple et flexible, mais amplifie le bruit et l'erreur de quantification, particulièrement le bruit coloré à faible lumière. Registres : DIG_GAIN (coeurs), DIG_FINE_GAIN (fin).

Le réglage du gain augmente la luminosité de la lumière basse; AE ajuste dynamiquement le gain et le temps d'exposition (chutter/ligne de compte) pour atteindre la luminosité cible; il contrôle l'image SNR et la plage dynamique.

```text
#define SC200AI_REG_DIG_GAIN        0x3e06  //数字主增益
#define SC200AI_REG_DIG_FINE_GAIN   0x3e07  //数组精增益
#define SC200AI_REG_ANA_GAIN        0x3e08  //模拟主增益
#define SC200AI_REG_ANA_FINE_GAIN   0x3e09  //模拟精增益
#define SC200AI_REG_SDIG_GAIN       0x3e10  //短帧的数字主增益
#define SC200AI_REG_SDIG_FINE_GAIN  0x3e11  //短帧的数组精增益
#define SC200AI_REG_SANA_GAIN       0x3e12  //短帧的模拟主增益
#define SC200AI_REG_SANA_FINE_GAIN  0x3e13  //短帧的模拟精增益
#define SC200AI_GAIN_MIN            0x0040  //增益最⼩值
#define SC200AI_GAIN_MAX            (54 * 32 * 64)       //53.975*31.75*64 增益最⼤值
#define SC200AI_GAIN_STEP           1   //增益步进
#define SC200AI_GAIN_DEFAULT        0x0800  //默认增益值
#define SC200AI_LGAIN               0   //⻓帧增益
#define SC200AI_SGAIN               1   //短帧增益
```

Dans le RAD, des gains distincts à long/à court terme peuvent être nécessaires. Les noms de source distinguent SC200AI_LGAIN et SC200AI_LGAIN; cet identifiant dupliqué est conservé en attendant la vérification.

##### 3.1.2.5 Détention de groupe {#3125-group-hold}

Groupe Hold synchronise l'exposition (shutter), le gain et d'autres mises à jour du capteur CMOS. Lors de la capture d'une image, les paramètres connexes tels que le gain analogique/numérique et le temps d'exposition à la ligne doivent demeurer cohérents pour éviter les rayures, une luminosité inégale ou des images partiellement sur-/sous-exposées. Ces paramètres sont écrits par des registres, dont les modifications prennent normalement effet à la limite de l'image/ligne suivante plutôt que immédiatement. La mise à jour pendant la capture peut laisser une partie de l'image en utilisant des valeurs anciennes et une autre partie de nouvelles valeurs, créant une limite visible ou une anomalie. Groupe Hold bloque le timing de mise à jour pour que tous les changements prennent effet ensemble à un instant spécifié.

```text
#define SC200AI_REG_GROUP_HOLD      0x3812 //group hold 控制寄存器
#define SC200AI_GROUP_HOLD_START    0x00  //开启Group Hold（冻结参数更新）即：Group Hold Start
#define SC200AI_GROUP_HOLD_END      0x30  //关闭Group Hold（释放参数更新)即：Group Hold End
```

##### 3.1.2.6 Modèle d ' essai {#3126-test-pattern}

Un registre de modèles d'essai sélectionne un mode CMOS/CCD qui produit des modèles générés en interne au lieu d'images optiques réelles. Cette image synthétique supporte les tests, le débogage et la vérification. Les motifs typiques sont les barres de couleur, les gradients, les tableaux de vérification, le rouge/vert/bleu/noir/blanc, les grilles et le bruit de motif fixe (FPN).

###### 3.1.2.6.1 Application de modèles d ' essai {#31261-test-pattern-applications}

1. Vérification/débogage du capteur. Les modèles de test vérifient rapidement la sortie des données d'image du capteur, le mode d'exploitation/de traitement des données MIPI CSI-2, la résolution et le format RAW/RGB/YUV, et corrigent la réception/traitement par le FSI ou les modules en aval. Par exemple, après la première alimentation du capteur peut être vérifié sans vraie lentille ou source lumineuse.

Si des barres de couleur ou des dégradés apparaissent sur l'outil d'affichage/debugging après avoir activé le motif, le capteur et le chemin de données fonctionnent essentiellement.

2. Débogage et validation de l'algorithme des FSI. Les modèles d'essai vérifient les blocs de Demosaic, 3A, Gamma, CSC, Sharpening et autres; comparent le traitement sous différentes entrées; et vérifient la reproduction des couleurs, la luminosité, le contraste et la suppression du bruit. Les entrées connues et contrôlables conviennent à l'analyse quantitative et à l'accordage. Une entrée rouge solide doit rester rouge, exposant des problèmes de balance blanche/corrections de couleur; les gradients testent les gammas, la plage dynamique et la cartographie des tons.

3. Débogage/étalonnage des modules de caméra. Pendant la production/étalonnage, les modèles vérifient le model de lentille + capteur + chemin de données ISP, simulent les tests AF/AE/AWB et fournissent des contrôles fonctionnels de base sans véritable éclairage.

4. Isolation par défaut. Pour les castings de couleurs, corruption, rayures ou sortie tout-noir/tout-blanc, activez le motif. Un motif normal suggère une optique (lentille sale/pas de lumière) ou une entrée en vrai-scène; un motif anormal suggère un capteur, MIPI, ISP ou puissance. Ainsi, il sépare les problèmes de liaison optique des problèmes électriques/de traitement des données.

5. Essais en usine. La source énumère les vérifications automatisées des sorties de capteurs, les vérifications du nombre de morts/du nombre de pixels chauds et du bruit fixe, ainsi que la validation de l'intégrité des données, de la précision des couleurs et de la portée dynamique.

###### 3.1.2.6.2 Types communs de modèles d ' essai {#31262-common-test-pattern-types}

| Schéma d'essai | Descriptif | Utilisation |
| --- | --- | --- |
| Couleur solide | Image entière d'une couleur: rouge/vert/bleu/noir/blanc | Chaînes de couleurs, pixels défectueux |
| Barres de couleurs | Barres de couleur de style TV: combinaisons rouge/vert/bleu/noir/blanc | Sortie couleur, traitement ISP |
| Gradient | Transition lisse en noir-blanc ou RGB | Gamma, gamme dynamique, cartographie tonale |
| Tableau de vérification | Alternant carrés noirs/blancs | Aiguïté, traitement des bords, compression |
| Déplacement du modèle | Changement de configurations supporté par certains capteurs | Délai, tampons, latence |
| Modèle aléatoire / bruit | Bruit simulé | Algorithmes de surpression sonore |
| Corridor/Grid | Grille de lignes croisées | distorsion géométrique, alignement |

```text
#define SC200AI_REG_TEST_PATTERN        0x4501 //测试图案控制寄存器
#define SC200AI_TEST_PATTERN_BIT_MASK   BIT(3) //测试图案开启掩码
```

##### 3.1.2.7 VTS {#3127-vts}

Les systèmes HTS et VTS sont des paramètres clés de synchronisation dans les capteurs d'images CMOS (CIS) et les modules de caméra. VTS signifie Vertical Total Time ou Vertical Total Lines: le total des lignes/temps pour un cadre complet, y compris les lignes actives et les lignes de vide. Habituellement exprimée en lignes, elle peut être convertie en temps (par exemple ms) selon la vitesse d'image et le VTS. Il comprend:

1. Lignes actives: lignes réelles de données d'images, par exemple 1080 pour 1920x1080.

2. VSYNC (synchronisation verticale)

3. Blanchiment vertical / porche avant / porche arrière pour le changement de cadre et le traitement interne. VTS = lignes actives + lignes de vidange verticales. Rapport entre le HTS/VTS et la résolution et la vitesse d'image:

1. Calcul du taux de la structure (FPS). Formule clé:

`FPS = PCLK / (HTS × VTS)`

PCLK est l'horloge Pixel, normalement en MHz ou en Hz, représentant les cycles pixel-horloge transmis par seconde.

HTS est le cycle total d'horloge par ligne (durée de la ligne); VTS est le nombre total de lignes par cadre. Ensemble, ils déterminent le taux de trame. Augmenter le SPF en réduisant le défrichement VTS/vertical ou en augmentant le PCLK. Pour réduire le SPF, par exemple pour une exposition plus longue à faible luminosité, augmenter le STM ou réduire le PCLK. Principales différences entre les STS et les STM:

| Article | HTS (total horizontal) | VTS (total vertical) |
| --- | --- | --- |
| Direction | Horizontale, à l'intérieur d'une ligne | Vertical, dans un cadre |
| Signification | Nombre total d'horloges par ligne, pixels actifs + blanc | Total des lignes par cadre, actif + effacement |
| Comprend | pixels actifs + HSYNC + blanchage horizontal | Lignes actives + VSYNC + effacement vertical |
| Effets | Fréquence de la ligne, temps de transfert des données | Taux de la structure, durée de la structure |
| Taux de couverture | FPS = PCLK / (HTS × VTS) | L'augmentation des STM diminue la FPF; elle diminue |
| Unité | Cycles d'horloges/d'horloges à pixel | Lignes |
| Configuration typique | Registres de timing des lignes de capteurs | Registres de calage des cadres de capteurs |

```text
#define SC200AI_REG_VTS_H       0x320e
#define SC200AI_REG_VTS_L       0x320f
```

##### 3.1.2.8 Miroir/dépliant {#3128-mirror--flip}

Miroir/Flip enregistre l'orientation du capteur-sortie: transformations géométriques gauche/droite ou haut/bas.

1. Le miroir inverse horizontalement à gauche et à droite le long de X, comme un miroir. Réglez le morceau miroir/horizontal Flip lorsque l'installation horizontale ou l'orientation de la lentille inverse l'image.

2. Flip verticalement échange haut et bas le long de Y. La source compare cela avec la rotation d'une photo de 180° ou la vision vers le bas à partir d'un plafond; cette analogie est conservée mais une réflexion verticale seule n'est pas une rotation de 180°. Fonction du capteur:

Réglez le Bit Flip/Vertical Flip pour une réflexion verticale, généralement pour un capteur vers le bas ou pour correspondre à l'orientation de l'affichage. Effets combinés miroir/dérapant:

| Réglage | Effet | Apparence |
| --- | --- | --- |
| Pas de miroir / pas de glissade | Normal | Direction de visionnement normale (par défaut) |
| Miroir | Inversion gauche/droite | Comme un miroir |
| Flip | Inversion du sommet/du bas | Photo en face-à-face |
| Miroir + Flip | Réflexion horizontale + verticale = rotation de 180° | Toutes directions inversées; regards tournés 180° |

La plupart des capteurs CMOS, y compris Sony, OmniVision, SmartSens, GalaxyCore et Onsemi, configurent Mirror/Flip à travers les registres.

```text
#define SC200AI_FLIP_MIRROR_REG     0x3221 // 镜像翻转控制寄存器

#define SC200AI_FETCH_MIRROR(VAL, ENABLE)   (ENABLE ? VAL | 0x06 : VAL & 0xf9)//设置镜像
#define SC200AI_FETCH_FLIP(VAL, ENABLE)     (ENABLE ? VAL | 0x60 : VAL & 0x9f)//设置翻转
```

3. Régler miroir/déplier avec v4l2-ctl

```text
// /dev/v4l-subdev2节点对应 Sensor ⼦设备节点。参考5.4 章节
v4l2-ctl --set-ctrl=horizontal_flip=1 -d /dev/v4l-subdev2  # 启⽤⽔平镜像
v4l2-ctl --set-ctrl=horizontal_flip=0 -d /dev/v4l-subdev2  # 禁⽤⽔平镜像

v4l2-ctl --set-ctrl=vertical_flip=1 -d /dev/v4l-subdev2    # 启⽤垂直翻转
v4l2-ctl --set-ctrl=vertical_flip=0  -d /dev/v4l-subdev2   # 禁⽤垂直翻转

v4l2-ctl --set-ctrl=horizontal_flip=1 --set-ctrl=vertical_flip=1 -d /dev/v4l-subdev2
 # 同时启⽤镜像和翻转
v4l2-ctl --set-ctrl=horizontal_flip=0 --set-ctrl=vertical_flip=0  -d /dev/v4l-subdev2#
同时禁⽤镜像和翻转
```

### 3.2 Cadre de conduite {#32-driver-framework}

Le capteur de la caméra communique avec l'hôte sur I2C. Son pilote est implémenté comme un pilote de périphérique I2C et utilise V4L2 subdev pour interagir avec le pilote hôte.

#### 3.2.1 Types de données {#321-data-types}

##### 3.2.1.1 Structure i2c_driver {#3211-struct-i2c_driver}

Description: Informations sur le pilote de périphérique I2C. Définition:

```text
struct i2c_driver {
    ...

    /* Standard driver model interfaces */
    int (*probe)(struct i2c_client *client, const struct i2c_device_id *id);
    int (*remove)(struct i2c_client *client);
    ...
    struct device_driver driver;
    const struct i2c_device_id *id_table;
    ...
};
```

Membres clés :

| État | Type de données | Descriptif |
| --- | --- | --- |
| sonde | (struct i2c_client *) | Fonction de probation du périphérique, appelée lorsque le pilote correspond à un périphérique |
| supprimer | vide (*)(struct i2c_client *) | Fonction de nettoyage des dispositifs |
| pilote | structure device_driver | Structure du pilote de base ; .probe est appelé lorsque compatible dans of_match_table correspond compatible dans le fichier DTS |
| id_table | struct. i2c_device_id * | Table de correspondance des périphériques; si le noyau ne correspond pas avec les périphériques enregistrés of_match_table et DTS, il utilise cette table |

Exemple :

```text
#if IS_ENABLED(CONFIG_OF)
static const struct of_device_id sc200ai_of_match[] = {
    { .compatible = "smartsens,sc200ai" },
    {},
};
MODULE_DEVICE_TABLE(of, sc200ai_of_match);
#endif

static const struct i2c_device_id sc200ai_match_id[] = {
    { "smartsens,sc200ai", 0 },
    { },
};

static struct i2c_driver sc200ai_i2c_driver = {
    .driver = {
        .name = SC200AI_NAME,
        .pm = &sc200ai_pm_ops,
        .of_match_table = of_match_ptr(sc200ai_of_match),
    },
    .probe      = &sc200ai_probe,
    .remove     = &sc200ai_remove,
    .id_table   = sc200ai_match_id,
};

static int __init sensor_mod_init(void)
{
    return i2c_add_driver(&sc200ai_i2c_driver);
}

static void __exit sensor_mod_exit(void)
{
    i2c_del_driver(&sc200ai_i2c_driver);
}
```

##### 3.2.1.2 Structure v4l2_subdev_ops {#3212-struct-v4l2_subdev_ops}

Description: struct v4l2_subdev_ops est la structure d'exploitation de sous-dispositifs V4L2, définissant des interfaces pour le matériel comme les capteurs, les FSI et les décodeurs. Définition:

```text
struct v4l2_subdev_ops {
    const struct v4l2_subdev_core_ops   *core;
    const struct v4l2_subdev_video_ops  *video;
    const struct v4l2_subdev_pad_ops    *pad;
    ...
};
```

Membres clés :

| Type de membre | Structure | Fonction | Matériel applicable |
| --- | --- | --- | --- |
| Opérations de base | struct v4l2_subdev_core_ops *core | Contrôle de base (puissance/interruption/logage, etc.) | Tous les sous-appareils |
| Contrôle du flux vidéo | Const struct v4l2_subdev_video_ops *video | Paramètres du flux vidéo (taux d'image/format/HDR, etc.) | Capteur/ISP/encodeur |
| Contrôle des paillasses | struct v4l2_subdev_pad_ops *pad | Format du pixel/résolution/configuration de la couche (critique) | Capteur/ISP/récepteur MIPI-CSI |

Exemple :

```text
static const struct v4l2_subdev_ops sc200ai_subdev_ops = {
    .core   = &sc200ai_core_ops,
    .video  = &sc200ai_video_ops,
    .pad    = &sc200ai_pad_ops,
};
```

##### 3.2.1.3 Structure v4l2_subdev_core_ops {#3213-struct-v4l2_subdev_core_ops}

Description: opérations mettant en œuvre des fonctions de commande centrale dans un pilote de sous-dispositif V4L2. Définition:

```text
struct v4l2_subdev_core_ops {
    ...
    long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
#ifdef CONFIG_COMPAT
    long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
                   unsigned long arg);
#endif
    int (*s_power)(struct v4l2_subdev *sd, int on);
    ...
};
```

Membres clés :

| Fonction des membres | Prototype | Fonction | Implémentation typique du capteur RK |
| --- | --- | --- | --- |
| s_power | (struct v4l2_subdev *sd, int on) | État de la puissance de commande: allumage/arrêt de l'alimentation du dispositif | Contrôler les séquences au niveau des broches PWDN/RESET et le timing de la puissance du PICM (sur=1 puissances en haut; sur=0 puissances en bas) |
| compat_ioctl32 | long (*compat_ioctl32)(struct v4l2_subdev *sd, non signé int cmd, non signé arg) |  | Mettre en œuvre des fonctionnalités privées pour les applications 32 bits sur un noyau 64 bits, en traitant les données transférées de/à l'espace utilisateur |
| ioctl | (struct v4l2_subdev *sd, non signé int cmd, vide *arg) | Poignez les commandes personnalisées privées (commandes V4L2 non standard) | Mettre en œuvre des fonctionnalités spécifiques et répondre aux appels système ioctl |

Exemple :

```text
static const struct v4l2_subdev_core_ops sc200ai_core_ops = {
    .s_power = sc200ai_s_power,
    .ioctl = sc200ai_ioctl,
#ifdef CONFIG_COMPAT
    .compat_ioctl32 = sc200ai_compat_ioctl32,
#endif
};c
```

Les commandes privées suivantes de ioctl requête informations module et requête / configurer les informations OTP.

| Ioctl privé | Descriptif |
| --- | --- |
| RKMODULE_GET_MODULE_INFO | Obtenir les informations du module |
| PREISP_CMD_SET_HDRAE_EXP | Régler l'exposition au HDR |
| RKMODULE_SET_HDR_CFG | Régler le mode HDR; changer de normale/linéaire et HDR. Le pilote doit prendre en charge les deux ensembles de configuration |
| RKMODULE_GET_HDR_CFG | Obtenir le mode HDR actuel |
| RKMODULE_SET_CONVERSION_GAIN | Définir le gain de conversion en mode linéaire, supporté par exemple par imx347/os04a10; optionnel si le capteur manque de |

##### 3.2.1.4 Structure v4l2_subdev_video_ops {#3214-struct-v4l2_subdev_video_ops}

Description: Interface de contrôle des dispositifs vidéo. Définition:

```text
struct v4l2_subdev_video_ops {
    ...
    int (*s_stream)(struct v4l2_subdev *sd, int enable);
    int (*g_frame_interval)(struct v4l2_subdev *sd,
                struct v4l2_subdev_frame_interval *interval);
    int (*s_frame_interval)(struct v4l2_subdev *sd,
                struct v4l2_subdev_frame_interval *interval);
    ...

};
```

Membres clés :

| État | Descriptif |
| --- | --- |
| .g_frame_interval | Callback pour VIDIOC_SUBDEV_G_FRAME_INTERVAL ioctl |
| .s_stream | Interface clé informant le pilote pour démarrer/arrêter la diffusion vidéo |
| .s_frame_interval | Changer dynamiquement la vitesse de trame du capteur/intervalle; callback de réglage du cœur |

Exemple :

```text
static const struct v4l2_subdev_video_ops sc200ai_video_ops = {
    .s_stream = sc200ai_s_stream,
    .g_frame_interval = sc200ai_g_frame_interval,
    .s_frame_interval = sc200ai_s_frame_interval,
};
```

##### 3.2.1.5 struct v4l2_subdev_pad_ops {#3215-struct-v4l2_subdev_pad_ops}

Description: callbacks pour la négociation pixel-format sous-device, le recadrage, l'échelle et la mise en page du cadre. Dans les pilotes de capteur RK, c'est l'interface clé configurant le capteur → ISP → pipeline de mémoire. Définition:

```text
struct v4l2_subdev_pad_ops {
    ...
    int (*enum_mbus_code)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_mbus_code_enum *code);
    int (*enum_frame_size)(struct v4l2_subdev *sd,
                   struct v4l2_subdev_pad_config *cfg,
                   struct v4l2_subdev_frame_size_enum *fse);
    int (*enum_frame_interval)(struct v4l2_subdev *sd,
                   struct v4l2_subdev_pad_config *cfg,
                   struct v4l2_subdev_frame_interval_enum *fie);
    int (*get_fmt)(struct v4l2_subdev *sd,
               struct v4l2_subdev_pad_config *cfg,
               struct v4l2_subdev_format *format);
    int (*set_fmt)(struct v4l2_subdev *sd,
               struct v4l2_subdev_pad_config *cfg,
               struct v4l2_subdev_format *format);
    int (*get_selection)(struct v4l2_subdev *sd,
                 struct v4l2_subdev_pad_config *cfg,
                 struct v4l2_subdev_selection *sel);
    int (*set_selection)(struct v4l2_subdev *sd,
                 struct v4l2_subdev_pad_config *cfg,
                 struct v4l2_subdev_selection *sel);
    int (*get_edid)(struct v4l2_subdev *sd, struct v4l2_edid *edid);
    int (*set_edid)(struct v4l2_subdev *sd, struct v4l2_edid *edid);
    int (*dv_timings_cap)(struct v4l2_subdev *sd,
                  struct v4l2_dv_timings_cap *cap);
    int (*enum_dv_timings)(struct v4l2_subdev *sd,
                   struct v4l2_enum_dv_timings *timings);
    ...

    int (*get_mbus_config)(struct v4l2_subdev *sd, unsigned int pad,
                   struct v4l2_mbus_config *config);
    int (*set_mbus_config)(struct v4l2_subdev *sd, unsigned int pad,
                   struct v4l2_mbus_config *config);
};
```

Membres clés :

| État | Descriptif |
| --- | --- |
| enum_mbus_code | Énumérer les formats de pixels media-bus; capteur de rapport RAW/YUV, p.ex. MEDIA_BUS_FMT_SRGGB10_1X10. |
| get_fmt | Obtenez la résolution/format pixel actuel, par exemple. 1920x1080@SRGGB10. |
| set_fmt | Définir le format de résolution/pixel; fonction la plus importante. Configurer par exemple 1920x1080 et NV12; affecte le flux MIPI. |
| enum_frame_size | Énumérer les résolutions pour un format de pixel, par exemple. 640x480/1280x720 pour UYVY. |
| enum_frame_interval | Énumérer les taux de cadre pour le format/résolution; faire rapport sur les résolutions/taux en mode actuel. |
| get_selection | Obtenez des régions de culture/échelle (zone de lecture/écriture, taille de sortie); zoom numérique ou petite région de faible puissance. |
| set_selection | Définir les régions de culture/échelle; utiliser une région de 1080p en avant-première. |
| get_edid/set_edid | Poignez les données d'identification d'affichage étendu; les récepteurs HDMI, habituellement ignorés par les pilotes de capteurs. |
| dv_timings_cap | Obtenez des standards de chronométrage numérique-vidéo; HDMITX/RX seulement. |
| enum_dv_timings | Énumérer les chronométrages numériques-vidéo; HDMITX/RX seulement. |
| get_mbus_config | Obtenir la configuration media-bus, par exemple. MIPI D-PHY; compte de voie de rapport V4L2_MBUS_CSI2_4LANE et mode horloge V4L2_MBUS_CSI2_CONTINUOUS_CLOCK. |
| set_mbus_config | Configuration du bus; changement dynamique du MIPI, p.ex. 2-lane/4-lane. |

Exemple :

```text
static const struct v4l2_subdev_pad_ops sc200ai_pad_ops = {
    .enum_mbus_code = sc200ai_enum_mbus_code,
    .enum_frame_size = sc200ai_enum_frame_sizes,
    .enum_frame_interval = sc200ai_enum_frame_interval,
    .get_fmt = sc200ai_get_fmt,
    .set_fmt = sc200ai_set_fmt,
    .get_mbus_config = sc200ai_g_mbus_config,
};
```

##### 3.2.2.6 Structure v4l2_ctrl_ops {#3216-struct-v4l2_ctrl_ops}

Description: struct v4l2_ctrl_ops est le cadre de contrôle V4L2 de l'opération de base pour contrôler dynamiquement l'exposition, gain, balance blanche et autres paramètres de capteur. Sur Rockchip, il fournit une interface standard pour les demandes de configuration d'applications, reliant les commandes de l'espace utilisateur aux opérations d'enregistrement matériel. Définition:

```text
struct v4l2_ctrl_ops {
    ...
    int (*s_ctrl)(struct v4l2_ctrl *ctrl);
};
```

Membres clés :

| État | Fonction | Mise en œuvre typique de Rockchip |
| --- | --- | --- |
| s_ctrl | Régler la valeur de contrôle (le plus important) | Écrire des valeurs de l'espace utilisateur dans les registres matériels, p.ex. exposition/gain |

Exemple :

```text
static int sc200ai_set_ctrl(struct v4l2_ctrl *ctrl)
{
    struct sc200ai *sc200ai = container_of(ctrl->handler,
                           struct sc200ai, ctrl_handler);
    struct i2c_client *client = sc200ai->client;

    ...

    if (!pm_runtime_get_if_in_use(&client->dev))
        return 0;

    switch (ctrl->id) {
    case V4L2_CID_EXPOSURE:
        dev_dbg(&client->dev, "set exposure value 0x%x\n", ctrl->val);
        ...
        break;
    case V4L2_CID_ANALOGUE_GAIN:
        dev_dbg(&client->dev, "set gain value 0x%x\n", ctrl->val);
        ...
        break;
    case V4L2_CID_VBLANK:
        dev_dbg(&client->dev, "set blank value 0x%x\n", ctrl->val);
        ...
        break;
    case V4L2_CID_TEST_PATTERN:
        ...
        break;
    case V4L2_CID_HFLIP:
        ...
        break;
    case V4L2_CID_VFLIP:
        ...
        break;
    default:
        dev_warn(&client->dev, "%s Unhandled id:0x%x, val:0x%x\n",
             __func__, ctrl->id, ctrl->val);
        break;
    }

    pm_runtime_put(&client->dev);

    return ret;
}

static const struct v4l2_ctrl_ops sc200ai_ctrl_ops = {
    .s_ctrl = sc200ai_set_ctrl,
};
```

#### 3.2.2 API {#322-apis}

##### 3.2.2.1 xxxx_set_fmt {#3221-xxxx_set_fmt}

Description: définir le format de sortie du capteur. Un pilote peut supporter plusieurs résolutions ; set_fmt passe la résolution demandée et le pilote trouve la correspondance la plus proche. La commutation linéaire/HDR n'utilise pas cette fonction mais une commande privée ioctl. Le changement de configuration nécessite des résolutions égales en mode linéaire et HDR. Syntaxe :

```text
static int xxxx_set_fmt(struct v4l2_subdev *sd,
                        struct v4l2_subdev_pad_config *cfg,
                        struct v4l2_subdev_format *fmt)
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *sd | Pointeur vers la structure du sous-dev v4l2 | Entrée |
| *cfg | Pointeur vers la structure d'information du tampon subdev | Entrée |
| *fmt | Pointeur vers la structure de format de bus multimédia de niveau Pad | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

Note: le noyau 6.1 remplace la structure v4l2_subdev_pad_config *cfg par la structure v4l2_subdev_state *sd_state.

##### 3.2.2.2 xxxx_get_fmt {#3222-xxxx_get_fmt}

Description: obtenir le format de sortie du capteur actuel. struct xxx_mode peut contenir plusieurs résolutions; l'initialisation sélectionne une, ou set_fmt change. get_fmt confirme la configuration actuelle. Avant RK3588, fmt-&gt;reserved[0] signale également le canal virtuel de l'appareil, permettant à ce paramètre de spécifier le canal au lieu de la valeur par défaut. RK3588 et plus tard utiliser ioctl RKMODULE_GET_CHANNEL_INFO pour obtenir des informations sur les canaux. Syntaxe :

```text
static int xxxx_get_fmt(struct v4l2_subdev *sd,
                        struct v4l2_subdev_pad_config *cfg,
                        struct v4l2_subdev_format *fmt)
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *sd | Pointeur vers la structure du sous-dev v4l2 | Entrée |
| *cfg | Pointeur vers la structure d'information du tampon subdev | Entrée |
| *fmt | Pointeur vers la structure de format de bus multimédia de niveau Pad | Sortie |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

Note: le noyau 6.1 remplace la structure v4l2_subdev_pad_config *cfg par la structure v4l2_subdev_state *sd_state.

##### 3.2.2.3 xxxx_enum_mbus_code {#3223-xxxx_enum_mbus_code}

description: énumérer les formats de bus de sortie de capteur. Une variable xxx_mode de structure statique contient des résolutions prises en charge ; retournez le format de bus énuméré à partir de ses entrées. Syntaxe :

```text
static int xxxx_enum_m bus_code(struct v4l2_subdev *sd,
                                struct v4l2_subdev_pad_config *cfg,
                                struct v4l2_subdev_mbus_code_enum *code)
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *sd | Pointeur vers la structure du sous-dev v4l2 | Entrée |
| *cfg | Pointeur vers la structure d'information du tampon subdev | Entrée |
| *code | Pointeur vers média format de dénombrement structure | Produit c (orthographe de la source) |

Valeurs de retour:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *sd | Pointeur vers la structure du sous-dev v4l2 | Entrée |
| *cfg | Pointeur vers la structure d'information du tampon subdev | Entrée |
| *code | Pointeur vers média format de dénombrement structure | Sortie |

Note: le noyau 6.1 remplace la structure v4l2_subdev_pad_config *cfg par la structure v4l2_subdev_state *sd_state.

##### 3.2.2.4 xxxx_enum_frame_sizes {#3224-xxxx_enum_frame_sizes}

description: énumérer les tailles de sortie des capteurs. Une variable statique xxx_mode contient des résolutions prises en charge ; retournez les tailles énumérées de ses entrées. Syntaxe :

```text
static int xxxx_enum_frame_sizes(struct v4l2_subdev *sd,
                                struct v4l2_subdev_pad_config *cfg,
                                struct v4l2_subdev_frame_size_enum *fse)
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *sd | Pointeur vers la structure du sous-dev v4l2 | Entrée |
| *cfg | Pointeur vers la structure d'information du tampon subdev | Entrée |
| *fs | Pointeur vers media structure de la taille du cadre de bus | Sortie |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

Note: le noyau 6.1 remplace la structure v4l2_subdev_pad_config *cfg par la structure v4l2_subdev_state *sd_state.

##### 3.2.2.5 xxxx_g_frame_interval {#3225-xxxx_g_frame_interval}

Description: obtenir l'intervalle de sortie du capteur. La configuration statique xxx_mode de structure spécifie le taux maximum d'images. Le pilote réduit le taux d'image en augmentant vblank. Pour rapporter le taux réel de l'image, convertissez en utilisant vblank par défaut et courant, puis retournez l'intervalle mis à jour à l'application. Syntaxe :

```text
static int xxxx_g_frame_interval(struct v4l2_subdev *sd,
                                struct v4l2_subdev_frame_interval *fi)
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *sd | Pointeur vers la structure du sous-dev v4l2 | Entrée |
| *fi | Structure de la fréquence des armatures pointeur à niveau de pad | Sortie |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

##### 3.2.2.6 xxxx_s_stream {#3226-xxxx_s_stream}

Description: configurez entrée/sortie de flux. L'argument sur le bouton sélectionne start_stream ou stop_stream. start_stream programme le tableau de registre d'initialisation, initialise les paramètres d'exposition et permet la diffusion des données; stop_stream écrit des registres de flux. Syntaxe :

```text
static int xxxx_s_stream(struct v4l2_subdev *sd, int on)
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *sd | Pointeur vers la structure du sous-dev v4l2 | Entrée |
| sur | 1: sortie du flux de démarrage; 0: arrêt | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

##### 3.2.2.7 xxxx_runtime_resume {#3227-xxxx_runtime_resume}

description: rappel de l'alimentation du capteur. La mise en marche de l'alimentation permet à d'autres capteurs-pilotes ou pilotes supérieurs de l'alimenter avec pm_runtime_get_sync. Syntaxe :

```text
static int xxxx_runtime_resume(struct device *dev)
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Pointeur vers la structure du dispositif | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

##### 3.2.2.8 xxxx_runtime_suspend {#3228-xxxx_runtime_suspend}

description: Callback de capteur à activation réduite. D'autres codes de capteur ou pilotes supérieurs invoquent l'arrêt par pm_runtime_put. Syntaxe :

```text
static int xxxx_runtime_suspend(struct device *dev)
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Pointeur vers la structure du dispositif | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

##### 3.2.2.9 xxxx_set_ctrl {#3229-xxxx_set_ctrl}

Description: définissez les valeurs de contrôle V4L2. Enregistrez ce callback pour les commandes de contrôle V4L2 ; les paramètres d'application changent puis configurez le capteur à travers lui. Mettre en oeuvre les contrôles décrits à la section 3.2.2.6, struct v4l2_ctrl_ops. Syntaxe :

```text
static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *ctrl | Pointeur vers la structure v4l2_ctrl | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

##### 3.2.2.10 xxx_enum_frame_interval {#32210-xxx_enum_frame_interval}

Description: énumérer les intervalles de trame pris en charge par les capteurs à partir des résolutions de la variable statique xxx_mode de structure. Ceci est généralement d'une utilisation limitée; le réglage réel du taux de la trame utilise toujours vblank. Syntaxe :

```text
static int xxxx_enum_frame_interval(struct v4l2_subdev *sd,
                                    struct v4l2_subdev_pad_config *cfg,
                                    struct v4l2_subdev_frame_interval_enum *fie)
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *sd | Instance de sous-dévice | Entrée |
| *cfg | Configuration de la plaquette | Entrée |
| *fie | Paramètres d'intervalle de trame | Sortie |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

Note: le noyau 6.1 remplace la structure v4l2_subdev_pad_config *cfg par la structure v4l2_subdev_state *sd_state.

##### 3.2.2.11 xxxx_g_mbus_config {#32211-xxxx_g_mbus_config}

Description: Configuration du bus supportée. Les types de bus comprennent le parallèle, le MIPI et le LVDS; le parallèle comprend le BT601/BT656/BT1120 et le MIPI comprend le DPHY/CPHY. Le contrôleur lit les paramètres actuels du bus de capteur pour déterminer le mode de capture. Pour les capteurs avec plusieurs modes MIPI, reportez les paramètres pour le mode actif. Syntaxe :

```text
static int xxxx_g_m bus_config(struct v4l2_subdev *sd,
                                struct v4l2_m bus_config *config)
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *configuration | Configuration du bus | Produit c (orthographe de la source) |

Valeurs de retour:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *configuration | Configuration du bus | Sortie |

##### 3.2.2.12 xxxx_get_selection {#32212-xxxx_get_selection}

Description: configurer le recadrage. La largeur d'entrée des FSI doit correspondre à 16 et la hauteur à 8. Implémenter cette fonction aux sorties de capteurs de culture qui ne sont pas alignées ou utiliser une résolution non standard avant l'entrée du FSI. Syntaxe :

```text
static int xxxx_get_selection(struct v4l2_subdev *sd,
                             struct v4l2_subdev_pad_config *cfg,
                             struct v4l2_subdev_selection *sel)
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *sd | Instance de sous-dévice | Entrée |
| *cfg | Configuration de la plaquette | Entrée |
| *sél. | Paramètres de la culture | Sortie |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

Note: le noyau 6.1 remplace la structure v4l2_subdev_pad_config *cfg par la structure v4l2_subdev_state *sd_state.

##### 3.2.2.13 xxxx_ioctl {#32213-xxxx_ioctl}

Description: implémenter des commandes privées ioctl. Syntaxe :

```text
static long xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *sd | Instance de sous-dévice | Entrée |
| cmd | Valeur de commande privée (source : valeur de nommage) | Entrée |
| * arg | Paramètres passés | Entrée/sortie |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro |  |

### 3.3 Procédure de portage du pilote {#33-driver-porting-procedure}

#### 3.3.1 Sous-appareillage de la norme I2C {#331-standard-i2c-subdevice-driver}

1. Implémentez ces membres i2c_driver de structure : driver.name de structure, driver.pm de structure, driver de structure.of_match_table, sonde et supprimer. Noter la différence de valeur de retour entre le noyau 5.10 et 6.1.

2. :: Mise en œuvre de la sonde: obtenir des ressources de la CEI, principalement en analysant les STM. Les ressources privées RK utilisent des noms rockchip,camera-module-xxx et sont transmises à l'espace utilisateur camera_engine pour sélectionner les paramètres IQ correspondants. Les facteurs de référence RK définissent normalement ces ressources de la CEI:

| État | Descriptif |
| --- | --- |
| Horloge de référence du CEI | Aucune ressource n'est nécessaire pour un cristal indépendant. Les modèles de référence RK utilisent généralement une horloge de sortie AP, habituellement nommée xvclk, qui doit être obtenue. |
| Contrôle de la CEI GPIO | Par exemple Resst (orthographe source) et Pins Powerdown. |
| Ressources énergétiques de la CEI | Acquérir des ressources de contrôle de puissance logicielles correspondant au matériel, p.ex. gpio ou régulateur. |

Après avoir acquis des ressources, il est recommandé de lire l'ID du périphérique CIS pour vérifier le matériel, mais il est facultatif. Initialiser l'appareil CIS V4L2 et l'entité multimédia. Utilisez v4l2_i2c_subdev_init pour le sous-appareil. RK nécessite un nœud de périphérique sous-dev dédié pour le contrôle d'exposition rk_aiq. Initialiser l'entité média avec media_entity_init.

#### 3.3.2 Sous-pilote V4L2 {#332-v4l2-subdevice-driver}

Mettre en œuvre principalement ces trois membres :

```text
struct v4l2_subdev_core_ops
struct v4l2_subdev_video_ops
struct v4l2_subdev_pad_ops
```

1. Mettre en œuvre les callbacks décrits par struct v4l2_subdev_core_ops. s_power alimente le capteur en marche/arrêt. Pour les tableaux de registres longs, séparer les registres communs et les programmer après l'alimentation; laisser s_stream définir uniquement des registres spécifiques à la résolution pour la commutation de vitesse. Implémenter également .compat_ioctl32 et .ioctl; ioctl fournit des contrôles privés RK comprenant:

| État | Descriptif |
| --- | --- |
| RKMODULE_GET_MODULE_INFO | Passez les informations du module DTS, par exemple le nom du module, à camera_engine pour la correspondance. |
| RKMODULE_AWB_CFG | Avec le module OTP activé, camera_engine passe l'étalonnage AWB typique. Le pilote du CIS compare l'étalonnage du module de courant AWB et calcule le gain R/B pour le CIS MWB. |
| RKMODULE_LSC_CFG | Avec OTP activé, camera_engine permet l'application de l'étalonnage LSC. |
| PREISP_CMD_SET_HDRAE_EXP | Paramètres d'exposition HDR |
| RKMODULE_SET_HDR_CFG | Commutateur HDR/normal; le pilote prend en charge les deux ensembles de configuration. |
| RKMODULE_GET_HDR_CFG | Obtenir le mode HDR actuel |
| RKMODULE_SET_CONVERSION_GAIN | Définir le gain de conversion linéaire, p.ex. imx347/os04a10. Un gain de conversion élevé améliore le SNR faible luminosité. En option sans support de capteur. |
| RKMODULE_SET_QUICK_STREAM | Régler les registres de flux en marche/arrêt pour une remise à zéro anormale, le démarrage multicaméra synchronisé (voir mécanisme de synchronisation), démarrage rapide et AOV. |
| RKMODULE_GET_CHANNEL_INFO | Obtenez des informations sur les canaux. Par défaut vicap id0–id3 map to vc0–vc3; personnalisez pour l'acquisition SPD/EBD. Avant RK3588, get_fmt récupère toujours les canaux. |
| RKMODULE_GET_SYNC_MODE, RKMODULE_SET_SYNC_MODE | Mode de synchronisation Get/set; voir synchronisation multicaméra. |

2. Consultez la structure v4l2_subdev_core_ops (référence source) et implémentez les callbacks suivants :

| État | Descriptif |
| --- | --- |
| .s_stream | Démarrer/arrêter la diffusion. Avec MIPI CLK continu, démarrez à l'intérieur de ce callback; un démarrage plus précoce empêche de détecter l'état MIPI LP. |
| .g_frame_interval | Obtenir l'intervalle d'image/taux d'image |
| .g_mbus_config | Obtenez la configuration du bus. Avec des nombres de voies multiples ou HDR, rapportez les paramètres MIPI du mode capteur actif. |

3. Reportez-vous à la structure v4l2_subdev_pad_ops et implémentez ces callbacks :

| État | Descriptif |
| --- | --- |
| .enum_mbus_code | Énumérer les formats supportés; voir xxxx_enum_mbus_code. |
| .enum_frame_size | Énumérer les résolutions; voir xxxx_enum_frame_sizes. |
| .get_fmt | Requis : RKISP lit ici le format de sortie CIS. Voir MEDIA_BUS_FMT pour Bayer cru, SoC YUV et BW cru; struct v4l2_mbus_framefmt pour sortie sur le terrain; implémentation xxxx_get_fmt. |
| .set_fmt | Requis : définir le format/résolution de CIS; xxxx_set_fmt. |
| .enum_frame_interval | Énumérer les intervalles de trame, y compris la résolution; xxx_enum_frame_interval. |
| .get_selection | Culture: largeur du FSI alignée à16, hauteur à8; xxxx_get_selection. |

4. Reportez-vous à la structure v4l2_ctrl_ops et implémentez ces callbacks :

| État | Descriptif |
| --- | --- |
| .s_ctrl | Le pilote RKISP et camera_engine utilisent différentes commandes pour contrôler l'exposition à la CIS. |

Les ID suivants fournissent des informations et sont mis en œuvre comme des contrôles de menu entier standard:

| État | Descriptif |
| --- | --- |
| V4L2_CID_LINK_FREQ | Voir la définition standard dans la liste des commandes CIS V4L2; RKISP l'utilise pour obtenir la fréquence de bus MIPI. |
| V4L2_CID_PIXEL_RATE | MIPI: pixel_rate = link_freq * 2 * nr_of_lanes / bits_per_sample |
| V4L2_CID_HBLANK | Voir la définition standard des contrôles CIS V4L2. |
| V4L2_CID_VBLANK | Voir la définition standard des contrôles CIS V4L2. |

RK camera_engine obtient les informations nécessaires pour calculer l'exposition par l'intermédiaire de ces commandes. Formules connexes:

line_time = HTS / PIXEL_RATE;

```text
PIXEL_RATE = HTS * VTS * FPS
```

HTS = sensor_width_out + HBLANK;

```text
VTS = sensor_height_out + VBLANK;
```

Les ID suivants sont des commandes par lesquelles RK camera_engine configure le CIS :

| État | Descriptif |
| --- | --- |
| V4L2_CID_VBLANK | Ajuster VBLANK, ce qui permet de fixer la vitesse et le temps d'exposition maximal. |
| V4L2_CID_EXPOSURE | Régler le temps d'exposition dans les lignes d'exposition. |
| V4L2_CID_ANALOGUE_GAIN | Définir le gain d'exposition; gain total en fait = gain analogique* gain numérique, en unités de registre des gains. |
| V4L2_CID_HFLIP | Miroir horizontal; ISP manque de miroir, utiliser capteur. |
| V4L2_CID_VFLIP | Miroir vertical; ISP manque de miroir, utiliser un capteur. |
| V4L2_CID_TEST_PATTERN | Modèle de test facultatif pour le débogage, selon les besoins. |

5. Prescriptions relatives au pilote HDR. Exposition linéaire/gain utiliser des contrôles V4L2 standard. HDR passe plutôt les paramètres par PREISP_CMD_SET_HDRAE_EXP; V4L2_CID_EXPOSURE et V4L2_CID_ANALOGUE_GAIN ne sont pas utilisés. La commande privée doit mettre en cache les paramètres. Après que start_stream écrit le tableau d'initialisation, réécrire l'exposition initiale pour écraser ses valeurs par défaut afin que le premier cadre corresponde aux paramètres d'exposition et AE converge rapidement. Ne pas inclure les registres stream-enable dans le tableau d'initialisation ; configurer les avant que start_stream retourne, pour la même cohérence de premier cadre. Les capteurs HDR doivent mettre en œuvre RKMODULE_SET_HDR_CFG/RKMODULE_GET_HDR_CFG pour l'interaction capteur/contrôleur HDR/LINEAR et le changement de mode correct.

### 3.4 Changements apportés au fichier Makefile {#34-makefile-changes}

Ajouter la compilation du nouveau capteur dans le noyau/pilotes/média/i2c/Makefile. Exemple SC200AI :

```text
......
obj-$(CONFIG_VIDEO_SC200AI) += sc200ai.o
......
```

Les entrées de groupe par fabricant et les noms des capteurs de tri alphabétiquement.

### 3.5 Modifications de Kconfig {#35-kconfig-changes}

Ajouter la configuration et la description du nouveau capteur dans le noyau/pilotes/média/i2c/Kconfig. Exemple SC200AI :

```text
config VIDEO_SC200AI
    tristate "SmartSens SC200AI sensor support"
    depends on I2C && VIDEO_V4L2
    select MEDIA_CONTROLLER
    select VIDEO_V4L2_SUBDEV_API
    select V4L2_FWNODE
    help
      This is a Video4Linux2 sensor driver for the SmartSens
      SC200AI camera.
```

Les entrées de groupe par fabricant et les noms des capteurs de tri alphabétiquement.

## 4. Démarrage rapide {#4-fast-boot}

### 4.1 Concept {#41-concept}

Le démarrage rapide du capteur minimise la puissance, l'initialisation et le temps nécessaire à la sortie d'image valide pour les systèmes à démarrage rapide, à faible latence et en temps réel. Les systèmes embarqués, de consommation, d'automobile et de vision industrielle peuvent nécessiter une capture immédiate, une sortie dans &lt;100ms/300ms, un réveil rapide de l'économie d'énergie, un changement de caméra/démarrage synchronisé rapide ou des appels/surveillance en temps réel. La startup traditionnelle peut prendre des centaines de millisecondes ou plus d'une seconde, y compris:

1. Puissance

2. Stabilisation interne des LPL/horaire

3. Initialisation du registre

4. Stabilisation en circuit analogique

5. Établissement du calendrier des lignes/cadres

6. Premier cadre valide. Démarrage rapide optimise le séquençage interne, saute l'initialisation inutile ou préconfigure les registres de clés pour atteindre la sortie valide plus tôt. Comparaison type de la durée de démarrage:

| Mode démarrage | Temps typique pour l'image | Utilisation |
| --- | --- | --- |
| Boot normal | 300ms ~ 1000ms | Applications ordinaires sans calendrier strict de démarrage |
| Rapide | 10ms ~ 200ms | Capture rapide, prévisualisation en temps réel, faible latence |
| Réveille-toi de faible puissance depuis Standby | 10ms ~ 50ms | Récupération rapide de l'économie d'énergie, mieux avec Fast Boot |

RK RV1103, RV1103B/RV1106B, RV1126B et les hôtes associés contiennent un noyau de MCU RISC-V haute performance. Certaines parties de ISP AE/AWB fonctionnent dessus, aidant à l'initialisation de la caméra ARM/ISP et à la convergence rapide de l'image. Alors que Linux démarre après la mise en marche, le MCU converge simultanément avec AE et détermine le mode jour/nuit. Lorsque le pilote ISP du noyau enregistre, le capteur utilise les paramètres d'exposition et d'image calculés par MCU pour produire un premier cadre valide de qualité largement convergente. Débit de base:

![Chiffre technique de source chinoise](/assets/localized/figures/en/e5dc69166c87849421fd.webp)

Convergence rapide d'images assistée par MCU :

![Chiffre technique de source chinoise](/assets/localized/figures/en/a24e3a152f92e27a7717.webp)

Débit d'entrée de flux au stade ARM:

![Chiffre technique de source chinoise](/assets/localized/figures/en/864bf4211554cc1c5b99.webp)

### 4.2 Changements de pilote {#42-driver-changes}

#### 4.2.1 pilote de noyau {#421-kernel-driver}

1. Inclure ces deux en-têtes :

```text
#include "../platform/rockchip/isp/rkisp_tb_helper.h"
#include "cam-tb-setup.h"
```

2. Ajouter is_thunderboot à la structure du capteur pour identifier le mode de démarrage rapide.

```text
struct sc200ai {
    ......
    bool            is_thunderboot;
    ......
};
```

Dans la sonde, vérifiez CONFIG_VIDEO_ROCKCHIP_THUNDER_BOOT_ISP. Lorsque le noyau est activé, is_thunderboot est vrai.

```text
sc200ai->is_thunderboot = IS_ENABLED(CONFIG_VIDEO_ROCKCHIP_THUNDER_BOOT_ISP);
```

3. Interfaces de démarrage/arrêt du flux

```text
static int __sc200ai_start_stream(struct sc200ai *sc200ai)
{
    int ret = 0;
    ......
    if (!sc200ai->is_thunderboot) { //⾮快启，写⼊完整寄存器配置
        ret = sc200ai_write_array(sc200ai->client, sc200ai->cur_mode->reg_list);
        if (ret)
            return ret;
        ......
    }

    if (sc200ai->sync_mode == NO_SYNC_MODE)//否则，配置起流
        ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                     SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);
    return ret;
}

static int __sc200ai_stop_stream(struct sc200ai *sc200ai)
{
    int ret = 0;
    sc200ai->has_init_exp = false;

    if (sc200ai->is_thunderboot) {
        sc200ai->is_first_streamoff = true;
        pm_runtime_put(&sc200ai->client->dev);
    }
    ......

    ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                 SC200AI_REG_VALUE_08BIT, SC200AI_MODE_SW_STANDBY);
    return ret;
}
```

#### 4.2.2 pilote MCU {#422-mcu-driver}

Reportez-vous au portage caméra-pilote.

### 4.3 Configuration de démarrage rapide MCU {#43-mcu-fast-boot-configuration}

#### 4.3.1 Cadre de conduite {#431-driver-framework}

Les sections suivantes utilisent SmartSens SC450AI comme exemple de développement de capteurs-pilotes MCU sur RK.

##### 4.3.1.1 Types de données {#4311-data-types}

###### 4.3.1.1.1 Structure rk_camera_ops {#43111-struct-rk_camera_ops}

Description: struct rk_camera_ops définit les interfaces d'exploitation caméra-appareils. Définition:

```text
struct rk_camera_ops {
    ret_err_t (*init)(struct rk_camera_device *dev);  // 初始化相机设备
    ret_err_t (*open)(struct rk_camera_device *dev, rt_uint16_t oflag);  // 打开相机设备
    ret_err_t (*close)(struct rk_camera_device *dev);  // 关闭相机设备
    ret_err_t (*control)(struct rk_camera_device *dev, int cmd, void *args);  // 控制相机设备
};
```

Membres:

| État | Descriptif |
| --- | --- |
| init | Initialiser l'appareil |
| ouvert | Ouvrir le périphérique |
| fermer | Fermer l'appareil |
| contrôle | Dispositif de commande |

Exemple :

```text
struct rk_camera_ops rk_sc450ai_ops =
{
    rk_sc450ai_init,
    rk_sc450ai_open,
    NULL,
    rk_sc450ai_control
};
```

###### 4.3.1.1.2 struct xxx_mode {#43112-struct-xxx_mode}

Description: informations sur les modes de capteur supportés; ajouter des membres au besoin. Définition:

```text
struct xxxx_mode
{
    struct v4l2_fract max_fps;
    uint16_t bus_fmt;
    uint16_t width;
    uint16_t height;
    uint16_t hts_def;
    uint16_t vts_def;
    uint16_t exp_def;
    uint32_t xvclk;
    uint32_t link_freq;
#ifndef REG_LIST_CONVERSION_DEBUG
    const uint8_t *reg_list;
#else
    const struct sc450ai_sensor_reg *reg_list;
#endif
    const int reg_list_size;
    uint8_t hdr_mode;
} __attribute__((__packed__));
```

Membres:

| État | Descriptif |
| --- | --- |
| .max_fps | Taux de trame: dénominateur/numérateur = fps |
| .bus_fmt | Format de sortie du capteur |
| .largeur | Largeur active; doit correspondre à la largeur de sortie du capteur de courant. |
| .hauteur | Hauteur active; doit correspondre à la hauteur de sortie du capteur de courant. |
| .hts_def | Par défaut HTS = largeur active + HBLANK |
| .vts_def | VTS par défaut = hauteur active + VBLANK |
| .exp_def | Temps d'exposition par défaut |
| - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! ! | Horloge externe de capteur/MCLK |
| .link_freq | Fréquence de prélèvement MIPI_DPHY en MHz, moitié du débit MIPI |
| *reg_list | Liste d'inscription |
| .reg_list_size | Taille du tableau d'enregistrement |
| .hdr_mode | Mode HDR linéaire, à deux images ou à trois images |

Exemple :

```text
static const struct sc450ai_mode supported_modes_4lane[] =
{
    {
        .bus_fmt = MEDIA_BUS_FMT_SBGGR10_1X10,
        .width = 1344,
        .height = 760,
        .max_fps = {
            .numerator = 10000,
            .denominator = 1200000,
        },
        .exp_def = 0x80,
        .hts_def = 0x03a8,
        .vts_def = 0x030c,
        .xvclk = 27000000,
        .link_freq = 360000000,
        .reg_list = g_sc450ai_1344x760_4lane_120fps_reg_table,
        .reg_list_size = ARRAY_SIZE(g_sc450ai_1344x760_4lane_120fps_reg_table),
        .hdr_mode = NO_HDR,
    },
    {/* */}，
}
```

###### 4.3.1.1.3 Structure xxx_dev {#43113-struct-xxx_dev}

Description: structure principale de l'appareil photo contenant des pointeurs de configuration, d'état et de fonctionnement. Configuration dans rk_xxx_init. Définition:

```text
struct xxx_dev
{
    struct rk_camera_device parent;
    char name[RK_CAMERA_DEVICE_NAME_SIZE];
    uint8_t time_valid_delay;
    uint8_t gain_valid_delay;
    char i2c_name[RK_CAMERA_I2C_NAME_SIZE];
    struct rt_i2c_bus_device *i2c_bus;
    uint8_t i2c_addr;
    uint8_t flip;
    struct rt_mutex mutex_lock;
    struct rk_camera_exp_val init_exp;
    uint8_t modes_num;
    const struct sc450ai_mode *supported_modes;
    const struct sc450ai_mode *cur_mode;
    const struct sc450ai_mode *pdst_mode;
    struct sc450ai_mode dst_mode;
    bool has_init_exp;
    bool streaming;
};
```

Membres:

| État | Descriptif |
| --- | --- |
| parent | Appareil parent de la caméra |
| Nom[RK_CAMERA_DEVICE_NAME_SIZE] | Nom de la caméra |
| time_valid_delay | Le temps d'exposition prend effet dans l'image N + time_valid_delay |
| gain_valid_delay | Gain prend effet dans l'image N + gain_valid_delay |
| i2c_name[RK_CAMERA_I2C_NAME_SIZE] | Nom du bus I2C |
| *i2c_bus | Appareil de bus I2C |
| i2c_addr | Adresse I2C |
| Flip | Réglage du Flip/miroir |
| mutex_lock | Mutex |
| init_exp | Exposition initiale |
| modes_num | Nombre de configurations d'initialisation |
| *supported_modes | Liste de modes correspondant au nombre de voies //todo (source) |
| *cur_mode | Paramètres actuels du mode |
| *dst_mode | Paramètres du mode cible |
| has_init_exp | Si l'exposition initiale a été établie |
| Diffusion | Indique si l'appareil est en streaming |

##### 4.3.1.2 API {#4312-apis}

###### 4.3.1.2.1 rk_xxx_control {#43121-rk_xxx_control}

Description: commandes de contrôle générique de l'interface de réception de périphériques-commandes d'applications/ISP. Syntaxe :

```text
ret_err_t rk_sc450ai_control(struct rk_camera_device *dev,
                             dt_cmd_t cmd,
                             void *args);
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Descripteur de périphérique caméra | Entrée |
| cmd | Commande de contrôle de la caméra | Entrée |
| *argues | Paramètres de commande | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

Exemple :

```text
ret_err_t rk_sc450ai_control(struct rk_camera_device *dev,
                             dt_cmd_t cmd,
                             void *args)
{
    ...
    switch (cmd)
    {
    case RK_DEVICE_CTRL_DEVICE_INIT:
    {
        ret = rk_sc450ai_init(dev);
    }
    break;
    ...
    default:
        sc450ai_dbg("exit CMD %d\n", cmd);
        break;
    }

    return ret;
}
```

###### 4.3.1.2.2 rk_xxx_init {#43122-rk_xxx_init}

Description: le contrôleur obtient les paramètres actuels du bus caméra par l'intermédiaire de cette interface pour déterminer le mode de capture. Syntaxe :

```text
ret_err_t rk_xxx_init(struct rk_camera_device *dev);
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Descripteur de périphérique caméra | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

###### 4.3.1.2.3 xxx_stream_on {#43123-xxx_stream_on}

Description: enregistrement d'initialisation de la caméra de programme; RT_USING_CAM_STREAM_ON_LATE détermine s'il faut activer le streaming tôt. Syntaxe :

```text
static void xxx_stream_on(struct xxx_dev *dev);
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Descripteur de périphérique caméra | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

###### 4.3.1.2.4 xxx_stream_off {#43124-xxx_stream_off}

description: arrêter la diffusion de la caméra. Syntaxe :

```text
static void xxx_stream_off(struct xxx_dev *dev);
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Descripteur de périphérique caméra | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

###### 4.3.1.2.5 rk_xxx_get_expinf {#43125-rk_xxx_get_expinf}

Description: obtenir des informations sur l'exposition de la caméra. Syntaxe :

```text
static ret_err_t rk_xxx_get_expinf(struct xxx_dev *dev, struct rk_camera_exp_info *exp);
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Descripteur de périphérique caméra | Entrée |
| *exp | Paramètres d'exposition à la caméra | Sortie |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

###### 4.3.1.2.6 rk_xxx_set_expval {#43126-rk_xxx_set_expval}

Description: Réglez le temps d'exposition et gagnez. Syntaxe :

```text
static ret_err_t rk_xxx_set_expval(struct xxx_dev *dev, struct rk_camera_exp_val *exp);
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Descripteur de périphérique caméra | Entrée |
| *exp | Paramètres d'exposition à la caméra | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

###### 4.3.1.2.7 rk_xxx_set_vts {#43127-rk_xxx_set_vts}

description: Réglez la caméra VTS. Syntaxe :

```text
static ret_err_t rk_xxx_set_vts(struct xxx_dev *dev, uint32_t dst_vts);
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Descripteur de périphérique caméra | Entrée |
| dst_vts | Cible VTS | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

###### 4.3.1.2.8 rk_xxx_get_intput_fmt {#43128-rk_xxx_get_intput_fmt}

Description: obtenir le format de sortie de l'appareil photo actuel. struct xxx_mode peut contenir plusieurs résolutions; l'initialisation en choisit une. Après que set_intput_fmt l'ait commuté, get_intput_fmt confirme le format actif. Syntaxe :

```text
static ret_err_t rk_xxx_get_intput_fmt(struct xxx_dev *dev, struct rk_camera_mbus_framefmt
*mbus_fmt);
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Descripteur de périphérique caméra | Entrée |
| *mbus_fmt | Format de sortie de la caméra | Sortie |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

###### 4.3.1.2.9 rk_xxx_set_intput_fmt {#43129-rk_xxx_set_intput_fmt}

Description: définir le format de sortie de la caméra et les paramètres de capture du contrôleur. Syntaxe :

```text
static ret_err_t rk_xxx_set_intput_fmt(struct xxx_dev *dev, struct rk_camera_mbus_framefmt
*mbus_fmt);
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Descripteur de périphérique caméra | Entrée |
| *mbus_fmt | Format de sortie de la caméra | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

###### 4.3.1.2.10 rk_xxx_match_dst_config {#431210-rk_xxx_match_dst_config}

Description: traverser supported_modes pour le format de résolution/sortie cible. Vérifiez si le taux d'image est réduit et ajustez la cible VTS si oui. Syntaxe :

```text
static ret_err_t rk_xxx_match_dst_config(struct xxx_dev *dev, struct rk_camera_dst_config
*dst_config);
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Descripteur de périphérique caméra | Entrée |
| *dst_config | Format de sortie cible | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

###### 4.3.1.2.11 rk_xxx_set_flip_mirror {#431211-rk_xxx_set_flip_mirror}

description: ensemble de la caméra flip/miroir. Syntaxe :

```text
static ret_err_t rk_xxx_set_flip_mirror(struct xxx_dev *dev, uint32_t flip)
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Descripteur de périphérique caméra | Entrée |
| Flip | 0: ni l'un ni l'autre; 1: Flip seulement; 2: Miroir seulement; 3: les deux | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

###### 4.3.1.2.12 xxx_stream_on_late {#431212-xxx_stream_on_late}

Description: Réglez l'exposition initiale, le miroir et le flip, puis commencez à diffuser la caméra. Syntaxe :

```text
static void xxx_stream_on_late(struct xxx_dev *dev);
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Descripteur de périphérique caméra | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

###### 4.3.1.2.13 xxx_quick_stream {#431213-xxx_quick_stream}

Description: activer/désactiver la diffusion de la caméra. Syntaxe :

```text
static void xxx_quick_stream(struct xxx_dev *dev, int on);
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Descripteur de périphérique caméra | Entrée |
| sur | 1: sortie du flux de démarrage; 0: arrêt | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

###### 4.3.1.2.14 rk_camera_xxx_init {#431214-rk_camera_xxx_init}

Description: Enregistrer le capteur I2C, suivant la séquence de mise en marche dans sa fiche technique. Syntaxe :

```text
int rk_xxx_check_sensor_id(struct xxx_dev *dev)
```

Paramètres:

| Paramètre | Descriptif | Direction |
| --- | --- | --- |
| *développeur | Descripteur de périphérique caméra | Entrée |

Valeurs de retour:

| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut |

#### 4.3.2 Porter le pilote de la caméra {#432-porting-the-camera-driver}

Baser un nouveau pilote sur un capteur de même type en rt-thread/bsp/rockchip/camera/ ou sur un modèle voisin du même fabricant.

##### 4.3.2.1 Ajouter des options de construction {#4321-add-build-options}

Faites ces ajouts dans rt-thread/bsp/rockchip/common/drivers/Kconfig.

```text
@@ -506,6 +506,8 @@ menu "supported camera"
        bool "Enable GC2053"
    config RT_USING_F37
        bool "Enable F37"
    config RT_USING_SC230AI
        bool "Enable SC230AI"
+   config RT_USING_SC450AI
+       bool "Enable SC450AI"
    config RT_USING_SC850SL
        bool "Enable SC850SL"
```

##### 4.3.2.2 Conversion des séquences de registres {#4322-register-sequence-conversion}

Les pilotes de capteur MCU à démarrage rapide initialisent par l'écriture continue d'I2C. Les séquences des fournisseurs sont généralement non continues et doivent être converties par script en format driver-write continu.

###### 4.3.2.2.1 Étapes de conversion {#43221-conversion-steps}

1. Formater la séquence d'initialisation selon &lt;sdk&gt;/sysdrv/source/mcu/project/scripts/camera_reg_convert/reg.txt.

2. Remplacer le contenu de &lt;sdk&gt;/sysdrv/source/mcu/project/scripts/camera_reg_convert/reg.txt par la séquence.

3. Convertir avec cette commande :

```text
cd <sdk>/sysdrv/source/mcu/project/scripts/camera_reg_convert/
python2 reg_conver.py
```

4. Copier la sortie convertie sur la séquence de registre du capteur-pilote correspondante. Exemple :

```text
/*
 * Xclk 27Mhz
 * max_framerate 30fps
 * mipi_datarate per lane 720Mbps, 4lane
 * full resolution
 */
static const uint8_t g_sc450ai_2688x1520_4lane_30fps_reg_table[] =
{
    0x3, 0x01, 0x00, 0x00,
    0x3, 0x36, 0xe9, 0x80,
    0x3, 0x36, 0xf9, 0x80,
    0x3, 0x30, 0x1c, 0x78,
    0x3, 0x30, 0x1f, 0x01,
    0x3, 0x30, 0x2e, 0x00,
    0xa, 0x32, 0x08, 0x0a, 0x80, 0x05, 0xf0, 0x02, 0xee, 0x06, 0x18,
    0x4, 0x32, 0x14, 0x11, 0x11,
    0x8,
};
```

Format d'écriture continue : la colonne 1 est le nombre d'octets de données I2C par écriture; les colonnes 2 à 3 sont l'adresse du registre; les colonnes 4 à n sont des valeurs consécutives du registre. La dernière ligne donne le nombre total d'écritures I2C. Ne pas activer le streaming dans la séquence ; activez-le séparément dans xxx_stream_on_late.

##### 4.3.2.3 Fonctions de base {#4323-basic-functions}

Implémenter toutes les fonctions rk_camera_ops, y compris toutes les commandes de rk_xxx_control, et implémenter rk_camera_xxx_init.

#### 4.3.3 Configuration des cartes MCU {#433-mcu-board-configuration}

##### 4.3.3.1 Enregistrement du système d ' enregistrement des systèmes de communication de l ' information (SIS) (capteur d ' image CMOS) {#4331-cis-cmos-image-sensor-registration}

###### 4.3.3.1.1 Structure gpio_desc {#43311-struct-gpio_desc}

Définition:

```text
struct gpio_desc
{
    uint32_t gpio_pin;
    struct GPIO_REG *gpio_group;
};
```

###### 4.3.3.1.2 camera_board_desc {#43312-camera_board_desc}

Description: configuration du capteur associée au matériel de carte. Définition:

```text
struct camera_board_desc
{
    struct gpio_desc rst_gpio;
    struct gpio_desc pwdn_gpio;
    struct gpio_desc pwren_gpio;
    eCLOCK_Name mclk_id;
    uint32_t mclk_out_gate_id;
    char isp_subdev_name[RK_CAMERA_DEVICE_NAME_SIZE];
    char i2c_bus[RK_CAMERA_I2C_NAME_SIZE];
    uint8_t i2c_addr;
    uint8_t time_valid_delay;
    uint8_t gain_valid_delay;
    uint8_t mode_id;
    uint32_t width;
    uint32_t height;
    uint32_t pixelcode;
    uint32_t maxfps;
    uint32_t lanes;
    uint32_t hdr_mode;
    uint32_t dst_width;
    uint32_t dst_height;
    uint32_t dst_pixelcode;
    uint32_t dst_maxfps;
    uint32_t dst_hdr_mode;
    bool rst_active;
    bool pwdn_active;
    bool pwren_active;
};
```

Membres:

| État | Descriptif |
| --- | --- |
| rst_gpio | Pin de réinitialisation du matériel; suivez gpio_desc |
| pwdn_gpio | Pin de faible puissance; suivre gpio_desc |
| pwren_gpio | Pin d'alimentation; suivre gpio_desc |
| mclk_id | 0 sélectionne mclk0; 1 sélectionne mclk1 |
| isp_subdev_name | Capteur principal de FSI: RK_ISP_MAIN_SUBDEV_NAME; aide: RK_ISP_ASSIST_SUBDEV_NAME |
| i2c_bus | Sélectionner le bus du capteur I2C |
| i2c_addr | Adresse du capteur 7 bits I2C |
| time_valid_delay | Cadres avant la prise d'effet du temps d'exposition |
| gain_valid_delay | Cadres avant prise d'effet du gain |
| mode_id | Sélectionnez la résolution du capteur selon camera.h |
| largeur | MCU largeur d'image petite |
| hauteur | MCU petite hauteur d'image |
| pixelcode | Format de l'image de petite taille MCU |
| Nombre maximal de places | FPS maximum pour toutes les configurations d'initialisation de petites images |
| voies | Nombre de voies de détection |
| hdr_mode | Petite image HDR (NO_HDR: 0 HDR_X2: 5 HDR_X3: 6) |
| dst_width | MCU largeur d'image |
| dst_height | Hauteur de l'image de grande taille MCU |
| dst_pixelcode | Format de l'image grand format MCU |
| dst_maxfps | FPS maximum pour toutes les configurations d'initialisation de grandes images |
| dst_hdr_mode | HDR à grande image (NO_HDR: 0 HDR_X2: 5 HDR_X3: 6) |
| rst_active | Niveau actif de remise en fonction du matériel |
| pwdn_active | Niveau actif de faible puissance |
| pwren_active | Niveau actif |

###### 4.3.3.1.3 cif_hw_config {#43313-cif_hw_config}

data_lanes: nombre de voies de détection. Connexions Capteur/csi_dphy/csi_host:

| Caméscope principal – câblage DPHY | dphy1.facile | dphy2.facile | csi_host_0.enable | csi_host_1.enable |
| --- | --- | --- | --- | --- |
| voie0 &lt; - &gt; MIPI_CSI_RX_D0N/P | 1 | 0 | 1 | 0 |
| Voie1 &lt; - &gt; MIPI_CSI_RX_D1N/P | 1 | 0 | 1 | 0 |
| Voie2 &lt; - &gt; MIPI_CSI_RX_D2N/P | 0 | 1 | 0 | 1 |
| Voie3 &lt; - &gt; MIPI_CSI_RX_D3N/P | 0 | 1 | 0 | 1 |

###### 4.3.3.1.4 Enregistrement à caméra unique {#43314-single-camera-registration}

Exemple :

```text
const struct camera_board_desc camera_sc450ai =
{
    .i2c_addr = 0x30,
    .rst_gpio =
    {
        .gpio_pin = GPIO_PIN_A7,
        .gpio_group = GPIO4,
    },
    .pwdn_gpio =
    {
        .gpio_pin = GPIO_PIN_A2,
        .gpio_group = GPIO4,
    },
    .time_valid_delay = 2,
    .gain_valid_delay = 2,
    .width = 1344,
    .height = 760,
    .maxfps = 120,
    .lanes = 4,
    .pixelcode = MEDIA_BUS_FMT_SBGGR10_1X10,
    .hdr_mode = NO_HDR,
    .dst_width = 2688,
    .dst_height = 1520,
    .dst_maxfps = 60,
    .dst_pixelcode = MEDIA_BUS_FMT_SBGGR10_1X10,
    .dst_hdr_mode = NO_HDR,
    .isp_subdev_name = RK_ISP_MAIN_SUBDEV_NAME,
    .i2c_bus = "i2c3",
    .rst_active = 0,
    .pwdn_active = 1,
    .mclk_id = CLK_MIPI0_OUT2IO,
    .mclk_out_gate_id = CLK_MIPI0_OUT2IO_GATE,
};
void cif_hw_config(void)
{
    struct dphy_board_desc *csi2_dphy = (struct dphy_board_desc *)&csi2_dphy_board;
    struct csi2_board_desc *csi_host_0 = (struct csi2_board_desc *)&csi2_host0_board;
    struct vicap_board_desc *vicap = (struct vicap_board_desc *)&vicap_board;
    csi2_dphy->enable = true;
    csi2_dphy->csi2_dphy1.enable = true;
    csi2_dphy->csi2_dphy1.csi_host_idx = 0;
    csi2_dphy->csi2_dphy1.isp_subdev_name = RK_ISP_MAIN_SUBDEV_NAME;

    csi_host_0->enable = true;

    vicap->enable = true;
}
```

#### 4.3.4 Ajouter une configuration de carte {#434-add-a-board-configuration}

1. Mettre en œuvre camera_board_desc et cif_hw_config dans bsp/rockchip/xxx_mcu/board/xxx/board.c. Voir l'enregistrement de la CEI.

2. Ajouter la configuration IOMUX périphérique dans bsp/rockchip/xxx_mcu/board/xxx/iomux.c selon le schéma.

## 5. Nouvelles fonctionnalités {#5-new-features}

### 5.1 AOV {#51-aov}

AOV (Always On Video) utilise des cycles de veille/éveil pour l'enregistrement continu à faible fréquence de 24 heures. La détection AI, les événements PIR ou Wi-Fi peuvent le ramener à un taux d'image normal.

#### 5.1.1 Scénarios {#511-scenarios}

Trois scénarios : taux normal d'images pour l'aperçu à distance, les événements PIR ou la détection de personnes, nécessitant l'enregistrement/réseautage ; taux bas d'images AOV en ralenti avec une batterie suffisante, enregistrement du flux principal et maintien en vie Wi-Fi/4G ; maintien en vie de faible puissance en ralenti avec une batterie basse, alimentation en courant du SoC pendant que Wi-Fi/4G reste en vie.

![Chiffre technique de source chinoise](/assets/localized/figures/en/0eec9b0e9e4369e29905.webp)

#### 5.1.2 Flux de travail {#512-workflow}

![Chiffre technique de source chinoise](/assets/localized/figures/en/58f57044b8e4bf6bb629.webp)

#### 5.1.3 Concepts {#513-concepts}

AOV utilise un capteur de veille, qui peut être endormi ou remis à zéro pour une puissance inférieure. Le sommeil arrête les données d'image, réduit la puissance et conserve les registres. SC200AI a deux méthodes d'entrée dans le sommeil:

1. Tirer sur PWDN bas; I2C lit/écrit sont indisponibles.

2. Écrivez 0 au registre de contrôle du flux; I2C reste disponible. Le mode de réinitialisation arrête les données d'image, réduit la puissance et réinitialise tous les registres. SC200AI possède deux méthodes de réinitialisation :

1. Tirez XSHUTDN bas; I2C n'est pas disponible.

2. Écrire 1 dans le registre d'activation de réinitialisation du logiciel; réinitialiser dure 150ns.

##### 5.1.3.1 Matériel de réserve {#5131-hardware-standby}

Le matériel de secours tire le PWDN bas pour mettre le capteur dans un sommeil de faible puissance; I2C ne peut pas être lu/écrit. Pour SC200AI ajouter la puce rock, la caméra-module-stb = &lt;1&gt; au nœud du capteur DTS. La valeur 1 permet le support matériel-standby; 0 signifie non supporté.

```text
sc200ai: sc200ai@30 {
    compatible = "smartsens,sc200ai";
    status = "okay";
    reg = <0x30>;
    ...
    rockchip,camera-module-stb = <1>;
    port {
        sc200ai_out: endpoint {
            remote-endpoint = <&csi_dphy_input1>;
            data-lanes = <1 2>;
        };
    };
};
```

Parcourez cette propriété dans la sonde et entreposez le support sc200ai-&gt;standby_hw. Si supporté, ioctl RKMODULE_SET_QUICK_STREAM pilote PWDN GPIO selon l'état du flux. Sleep/wake émet des commandes V4L2 ioctl pour réinitialiser les registres d'exposition/gain. Référence du pilote:

La source renvoie à -4.2.4 Mise en œuvre du pilote, échantillon de matériel en attente.

##### 5.1.3.2 Soutien logiciel {#5132-software-standby}

Après le réveil, le logiciel standby réécrit la configuration complète du registre des capteurs. Dans le capteur ioctl RKMODULE_SET_QUICK_STREAM, il définit directement le registre du flux. Les références sources -4.2.4 Mise en œuvre du pilote, échantillon de logiciels en attente.

#### 5.1.4 Mise en œuvre du moteur {#514-driver-implementation}

Code de référence du matériel:

```text
static long sc200ai_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
{
    ......
    switch (cmd) {
    case RKMODULE_SET_QUICK_STREAM:
            stream = *((u32 *)arg);

            if (sc200ai->standby_hw) { // hardware standby
                if (stream) {
                    if (!IS_ERR(sc200ai->pwdn_gpio))
                        gpiod_set_value_cansleep(sc200ai->pwdn_gpio, 1);
                    // Make sure __v4l2_ctrl_handler_setup can be called correctly
                    sc200ai->is_standby = false;
                    ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                        SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_ON);

                    #if IS_REACHABLE(CONFIG_VIDEO_CAM_SLEEP_WAKEUP)
                    if (__v4l2_ctrl_handler_setup(&sc200ai->ctrl_handler))
                        dev_err(&sc200ai->client->dev, "__v4l2_ctrl_handler_setup fail!");
                    if (sc200ai->cur_mode->hdr_mode != NO_HDR) {
                        if (sc200ai->cam_sw_inf) {
                            ret = sc200ai_ioctl(&sc200ai->subdev,
                                        PREISP_CMD_SET_HDRAE_EXP,
                                        &sc200ai->cam_sw_inf->hdr_ae);
                            if (ret) {
                                dev_err(&sc200ai->client->dev,
                                    "init exp fail in hdr mode\n");
                                return ret;
                            }
                        }
                    }
                    #endif

                    ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                        SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);

                    dev_info(&sc200ai->client->dev, "quickstream, streaming on: exit hw
standby mode\n");
                } else {
                    ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                        SC200AI_REG_VALUE_08BIT, SC200AI_MODE_SW_STANDBY);

                    ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                        SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_OFF);

                    if (!IS_ERR(sc200ai->pwdn_gpio))
                        gpiod_set_value_cansleep(sc200ai->pwdn_gpio, 0);

                    dev_info(&sc200ai->client->dev, "quickstream, streaming off: enter hw
standby mode\n");
                    sc200ai->is_standby = true;
                }
            }
        ......
}
```

Mise en œuvre de la référence en attente de logiciels:

```text
static long sc200ai_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
{
    ......
    switch (cmd) {
    case RKMODULE_SET_QUICK_STREAM:
            stream = *((u32 *)arg);
            ......
            else {  // software standby
            if (stream) {
                ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_ON);

                ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);
                dev_info(&sc200ai->client->dev, "quickstream, streaming on: exit soft
standby mode\n");
            } else {
                ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_SW_STANDBY);

                ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_OFF);
                dev_info(&sc200ai->client->dev, "quickstream, streaming off: enter soft
standby mode\n");
            }
        }

        break;
        ......
    }
```

#### 5.1.5 Références {#515-references}

Pour le développement de l'AOV, voir Rockchip_Trouble_Shooting_Linux5.10_Camera_CN.pdf et Rockchip_RV1106_Developer_Guide_Linux_AOV_CN.pdf.

### 5.2 Synchronisation (maître/esclave) {#52-synchronization-masterslave}

Un capteur est généralement un simple Maître. Deux capteurs ou plus nécessitant une configuration en mode de contrôle, normalement maître/esclave, selon le cas. Les applications suivantes nécessitent une exposition/sortie simultanée avec un alignement temporel strict:

| État | Descriptif |
| --- | --- |
| Vision 3D / jumelle / stéréo | Synchronisation obligatoire; autrement, profondeur incorrecte. |
| Coutures multicaméra / panorama | Synchronisation de la trame pour un alignement précis. |
| Vision de la machine / inspection industrielle | Échantillonnage synchronisé entre points de vue. |
| Conduite autonome / ADAS | La synchronisation temporelle est essentielle. |
| Vidéoconférence / caméras multiples | Synchronisation stricte généralement inutile, mais améliore l'expérience. |

Une méthode courante est un signal FSYNC/EFSYNC/TRIGGER/SYNC_IN global. L'hôte SoC déclenche tous les capteurs ensemble pour démarrer l'exposition/lecture simultanément, en alignant tous les flux d'images dans le temps.

#### 5.2.1 Mode de détection de l'esclave {#521-sensor-slave-mode}

Le mode Esclave signifie un capteur externe MCU/SoC/DSP qui permet de communiquer, de régler et de transférer les données par des horloges, des signaux de synchronisation et des commandes I2C/MIPI. Le capteur réagit au lieu de déclencher une communication/d'un timing. Dans un système multicapteurs, un SoC/FPGA envoie FSYNC à tous les capteurs simultanément; ils commencent l'exposition ou la lecture de cadre ensemble pour l'appariement des horodatages et du contenu synchronisé.

| État | Descriptif |
| --- | --- |
| FSYNC (cadre SYNC) | Entrée cadre-sync : le signal numérique externe, normalement GPIO/CMOS, indique à plusieurs capteurs de commencer l'exposition/lecture ensemble. |
| EFSYNC (cadre externe SYNC) | Synchronisation externe du cadre, nom du fabricant varie. Comme FSYNC : l'hôte envoie, tous les capteurs d'esclaves reçoivent et agissent de manière synchrone. |
| TRIGGER / SYNC_IN / STROBE | Autres noms de capteurs pour les entrées de synchronisation de déclenchement externe. |

La synchronisation multicaméra RK configure actuellement un Maître et les autres comme esclaves. Après la fin du cadre Master, l'arrivée de FSYNC/EFSYNC externe commence l'exposition/lecture des capteurs d'esclaves ensemble pour l'alignement temporel.

#### 5.2.2 Mise en œuvre du moteur {#522-driver-implementation}

1. Obtenez les paramètres de registre maître/esclave de la fiche technique ou du fabricant FAE.

```text
/* sync mode regs */
static __maybe_unused const struct regval sc200ai_interal_sync_master_start_regs[] = {
    {0x300a, 0x24}, //sync as output PAD
    {0x3032, 0xa0},
    {0x3222, 0x00}, //master mode
    {0x3216, 0x00},
    {0x3217, 0x04},
    {REG_NULL, 0x00},
};

static __maybe_unused const struct regval sc200ai_interal_sync_master_stop_regs[] = {
    {REG_NULL, 0x00},
};

static __maybe_unused const struct regval sc200ai_interal_sync_slaver_start_regs[] = {
    {0x3222, 0x02}, //slave mode
    {0x3230, 0x00},
    {0x3231, 0x04}, //Rows Before Read
    {0x3224, 0x82}, //fsync trigger
    {REG_NULL, 0x00},
};

static __maybe_unused const struct regval sc200ai_interal_sync_slaver_stop_regs[] = {
    {REG_NULL, 0x00},
};
```

2. Ajouter des variables en mode synchronisation

```text
struct sc200ai {
    ......
    enum rkmodule_sync_mode sync_mode;
    ......
};
```

Définition commune du mode de synchronisation:

```text
/*
 * sensor exposure sync mode
 */
enum rkmodule_sync_mode {
    NO_SYNC_MODE = 0,
    EXTERNAL_MASTER_MODE,
    INTERNAL_MASTER_MODE,
    SLAVE_MODE,
    SOFT_SYNC_MODE,
};
```

Parse les propriétés de synchronisation dans le nœud du capteur DTS pour déterminer son mode actif.

```text
static int sc200ai_probe(struct i2c_client *client,
             const struct i2c_device_id *id)
    ......
    ret = of_property_read_string(node, RKMODULE_CAMERA_SYNC_MODE,
                      &sync_mode_name);
    if (ret) {
        sc200ai->sync_mode = NO_SYNC_MODE;
        dev_err(dev, "could not get sync mode!\n");
    } else {
        if (strcmp(sync_mode_name, RKMODULE_EXTERNAL_MASTER_MODE) == 0) {
            sc200ai->sync_mode = EXTERNAL_MASTER_MODE;
            dev_info(dev, "sync_mode = [EXTERNAL_MASTER_MODE]\n");
        } else if (strcmp(sync_mode_name, RKMODULE_INTERNAL_MASTER_MODE) == 0) {
            sc200ai->sync_mode = INTERNAL_MASTER_MODE;
            dev_info(dev, "sync_mode = [INTERNAL_MASTER_MODE]\n");
        } else if (strcmp(sync_mode_name, RKMODULE_SLAVE_MODE) == 0) {
            sc200ai->sync_mode = SLAVE_MODE;
            dev_info(dev, "sync_mode = [SLAVE_MODE]\n");
        } else if (strcmp(sync_mode_name, RKMODULE_SOFT_SYNC_MODE) == 0) {
            sc200ai->sync_mode = SOFT_SYNC_MODE;
            dev_info(dev, "sync_mode = [SOFT_SYNC_MODE]\n");
        } else {
            dev_info(dev, "sync_mode = [NO_SYNC_MODE]\n");
        }
    }
    ......
```

macros connexes:

```text
#define RKMODULE_CAMERA_SYNC_MODE       "rockchip,camera-module-sync-mode"
#define RKMODULE_INTERNAL_MASTER_MODE   "internal_master"
#define RKMODULE_EXTERNAL_MASTER_MODE   "external_master"
#define RKMODULE_SLAVE_MODE             "slave"
#define RKMODULE_SOFT_SYNC_MODE         "soft_sync"
```

3. Au démarrage du flux, programmez différents registres selon le mode de synchronisation du capteur.

```text
static int __sc200ai_start_stream(struct sc200ai *sc200ai)
{
    int ret = 0;
    ......
    if (!sc200ai->is_thunderboot) {
        ret = sc200ai_write_array(sc200ai->client, sc200ai->cur_mode->reg_list);
        if (ret)
            return ret;

        ......

        if (sc200ai->sync_mode == INTERNAL_MASTER_MODE ||
            sc200ai->sync_mode == SOFT_SYNC_MODE) {
            ret |= sc200ai_write_array(sc200ai->client,
                           sc200ai_interal_sync_master_start_regs);
        } else if (sc200ai->sync_mode == EXTERNAL_MASTER_MODE) {
            ret |= sc200ai_write_array(sc200ai->client,
                           sc200ai_interal_sync_slaver_start_regs);
        } else if (sc200ai->sync_mode == SLAVE_MODE) {
            ret |= sc200ai_write_array(sc200ai->client,
                           sc200ai_interal_sync_slaver_start_regs);
        }
        if (ret) {
            dev_err(&sc200ai->client->dev,
                "write sync regs failed\n");
            return ret;
        }
    }

    if (sc200ai->sync_mode == NO_SYNC_MODE)
        ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                     SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);
    return ret;
}
```

4. Régler/obtenir le mode de synchronisation en RKAIQ. Si DTS ne configure pas la synchronisation des capteurs, les interfaces RKAIQ peuvent configurer la synchronisation multicaméra via ioctl.

```text
static long sc200ai_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
{
    ......
    case RKMODULE_GET_SYNC_MODE:
        sync_mode = (u32 *)arg;
        *sync_mode = sc200ai->sync_mode;
        break;
    case RKMODULE_SET_SYNC_MODE:
        sync_mode = (u32 *)arg;
        if (sync_mode) {
            sc200ai->sync_mode = *sync_mode;
            dev_info(&sc200ai->client->dev, "set sync mode is: %s\n",
                 ((*sync_mode == EXTERNAL_MASTER_MODE) ||
                  (*sync_mode == SLAVE_MODE)) ? "secondary" : "primary");
        } else {
            dev_info(&sc200ai->client->dev, "set sync mode is: NO_SYNC_MODE\n");
        }
        break;
    ......
}
```

### 5.3 Contrôle éclair {#53-flash-control}

Le pilote du capteur peut contrôler les unités flash PWM ou GPIO. Configurez correctement les paramètres pertinents pour le contrôle de la couche d'application.

#### 5.3.1 Mise en œuvre du moteur {#531-driver-implementation}

1. En-tête

```text
#include "light_ctl.h"
```

2. Ajouter des variables de contrôle

```text
struct xxxx {
    ......
    bool                    enable_light_ctl;
    struct rk_light_param   light_param;
    ......
}；
```

3. Poignée ioctl RKCIS_CMD_FLASH_LIGHT_CTRL

```text
static long xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
    ......
    struct rk_light_param *light_param;
    ......
    case RKCIS_CMD_FLASH_LIGHT_CTRL:
        dev_info(&mis5001->client->dev, "set flash light param\n");
        light_param = (struct rk_light_param *)arg;
        if (light_param->light_enable) {
            memcpy(&mis5001->light_param, light_param, sizeof(struct rk_light_param));
            mis5001->enable_light_ctl = true;
        } else {
            mis5001->enable_light_ctl = false;
        }
        ret = light_ctl_write(mis5001->module_index, light_param);
        break;

    ......
};

static long xxxx_compat_ioctl32(struct v4l2_subdev *sd,
                   unsigned int cmd, unsigned long arg)
{
        ......
        struct rk_light_param *light_param;
        ......
        switch (cmd) {
        ......
        case RKCIS_CMD_FLASH_LIGHT_CTRL:
            light_param = kzalloc(sizeof(*light_param), GFP_KERNEL);
            if (!light_param) {
                ret = -ENOMEM;
                return ret;
            }

            ret = copy_from_user(light_param, up, sizeof(*light_param));
            if (!ret)
                ret = mis5001_ioctl(sd, cmd, light_param);
            else
                ret = -EFAULT;
            kfree(light_param);
            break;
        }
        .....
}
```

#### 5.3.2 Références {#532-references}

Voir la section 7.2, Contrôle éclairage-éclairage, dans Rockchip_Trouble_Shooting_Linux5.10_Camera_CN.pdf pour les détails de mise en œuvre.

### 5.4 Commutation de résolution {#54-resolution-switching}

Les applications peuvent utiliser différentes résolutions de capteurs dans différents scénarios. Le pilote répond aux commandes de la couche supérieure pour changer de résolution.

#### 5.4.1 Mise en œuvre du moteur {#541-driver-implementation}

Code de référence:

```text
static int sc200ai_set_setting(struct sc200ai *sc200ai, struct rk_sensor_setting *setting)
{
    int i = 0;
    int cur_fps = 0;
    s64 h_blank, vblank_def;
    u64 pixel_rate = 0;
    const struct sc200ai_mode *mode = NULL;
    const struct sc200ai_mode *match = NULL;

    dev_info(&sc200ai->client->dev,
        "sensor setting: %d x %d, fps:%d fmt:%d, mode:%d\n",
        setting->width, setting->height,
        setting->fps, setting->fmt, setting->mode);

    for (i = 0; i < ARRAY_SIZE(supported_modes); i++) {
        mode = &supported_modes[i];
        if (mode->width == setting->width &&
            mode->height == setting->height &&
            mode->hdr_mode == setting->mode &&
            mode->bus_fmt == setting->fmt) {
            cur_fps = DIV_ROUND_CLOSEST(mode->max_fps.denominator, mode->max_fps.numerator);
            if (cur_fps == setting->fps) {
                match = mode;
                break;
            }
        }
    }

    if (match) {
        dev_info(&sc200ai->client->dev, "-----%s: match the support mode, mode idx:%d-----
\n",
            __func__, i);
        sc200ai->cur_mode = mode;

        h_blank = mode->hts_def - mode->width;
        __v4l2_ctrl_modify_range(sc200ai->hblank, h_blank,
                     h_blank, 1, h_blank);
        vblank_def = mode->vts_def - mode->height;
        __v4l2_ctrl_modify_range(sc200ai->vblank, vblank_def,
                     SC200AI_VTS_MAX - mode->height,
                     1, vblank_def);
        __v4l2_ctrl_s_ctrl(sc200ai->link_freq, mode->mipi_freq_idx);
        pixel_rate = (u32)link_freq_menu_items[mode->mipi_freq_idx] /
                 mode->bpp * 2 * SC200AI_LANES;
        __v4l2_ctrl_s_ctrl_int64(sc200ai->pixel_rate, pixel_rate);
        dev_info(&sc200ai->client->dev, "freq_idx:%d pixel_rate:%lld\n",
            mode->mipi_freq_idx, pixel_rate);
        sc200ai->cur_vts = mode->vts_def;
        sc200ai->cur_fps = mode->max_fps;

        dev_info(&sc200ai->client->dev, "hts_def:%d cur_vts:%d cur_fps:%d\n",
            mode->hts_def, mode->vts_def,
            sc200ai->cur_fps.denominator / sc200ai->cur_fps.numerator);
    } else {
        dev_err(&sc200ai->client->dev, "couldn't match the support modes\n");
        return -EINVAL;
    }

    return 0;
}

static long sc200ai_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
    ......
    struct rk_sensor_setting *setting;
    ......

    switch (cmd) {
    ......
    case RKCIS_CMD_SELECT_SETTING:
        setting = (struct rk_sensor_setting *)arg;
        ret = sc200ai_set_setting(sc200ai, setting);
        break;

    ......
    }
}
```

### 5.5 Prise en charge des configurations de voies multiples {#55-supporting-multiple-lane-configurations}

La plate-forme hôte, le comptage des capteurs, les performances et le câblage peuvent nécessiter des séquences de registres pour différents comptages de voies. Le pilote supporte cette compatibilité.

#### 5.5.1 Mise en œuvre du moteur {#551-driver-implementation}

Code de référence:

```text
// 4 Lane 寄存器配置⽀持列表
static const struct sc450ai_mode supported_modes_4lane[] = {
    {
        ...
    },
    {
        ...
    },
};
// 2 Lane 寄存器配置⽀持列表
static const struct sc450ai_mode supported_modes_2lane[] = {
    {
        ...
    },
    {
        ...
    },
}
static int sc450ai_probe(struct i2c_client *client,
             const struct i2c_device_id *id)
{
    struct device_node *node = dev->of_node;
    struct device_node *endpoint;
    ......
    endpoint = of_graph_get_next_endpoint(dev->of_node, NULL);
    if (!endpoint) {
        dev_err(dev, "Failed to get endpoint\n");
        return -EINVAL;
    }
    ret = v4l2_fwnode_endpoint_parse(of_fwnode_handle(endpoint),
        &sc450ai->bus_cfg);
    of_node_put(endpoint);
    if (ret) {
        dev_err(dev, "Failed to get bus config\n");
        return -EINVAL;
    }

    // 根据dts配置的lane数选择不同的寄存器⽀持列表数组
    if (sc450ai->bus_cfg.bus.mipi_csi2.num_data_lanes == 4) {
        sc450ai->supported_modes = supported_modes_4lane;
        sc450ai->cfg_num = ARRAY_SIZE(supported_modes_4lane);
        dev_info(dev, "detect sc450ai lane: %d\n",
             sc450ai->bus_cfg.bus.mipi_csi2.num_data_lanes);
    } else {
        sc450ai->supported_modes = supported_modes_2lane;
        sc450ai->cfg_num = ARRAY_SIZE(supported_modes_2lane);
        dev_info(dev, "detect sc450ai lane: %d\n",
             sc450ai->bus_cfg.bus.mipi_csi2.num_data_lanes);
    }
    ......
}
```

Pour 2Lane/4Lane supported_modes, la sonde analyse le nombre de voies DTS dans bus_cfg.bus.mipi_csi2.num_data_lanes et initialise la liste de modes correspondante et le nombre cfg_num.

### 5.6 Autres {#56-other}

## 6. Dépannage {#6-troubleshooting}

### 6.1 Défaut de détection non reconnu, de sonde ou d'I2C {#61-sensor-unrecognized-probe-or-i2c-failure}

La source attribue un ID de capteur non reconnu aux exigences de la séquence de mise en marche plutôt qu'au RKISP/RKCIF. Vérifiez dans cet ordre:

1. Corriger l'ID d'esclave 7 bits I2C, pas une valeur de 8 bits.

2. Sortie MCLK et amplitude correcte; normalement 24Mhz, parfois 27Mhz.

3. Séquence de mise en marche requise: avdd, dovdd et dvdd dans les spécifications de la feuille de données, la configuration correcte PWDN/RESET GPIO.

#### 6.1.1 La MCLK/VDD ne peut pas être mesurée {#611-mclkvdd-cannot-be-measured}

Les pilotes n'autorisent normalement MCLK/power qu'au besoin, les laissant en dehors après le démarrage. Pour le débogage, la source suggère de commenter temporairement power_off() afin que la puissance reste sur pour la mesure. Vérifiez la bande passante de l'oscilloscope; il est recommandé d'au moins 48M.

1. Activer MCLK incorrectement : se référer à drivers/media/i2c/ov5695.c.

2. GPIO occupé par un autre module : les journaux du noyau rapportent normalement cela. La commande io peut inspecter les paramètres du registre pin-ctrl.

#### 6.1.2 Vérifier le séquençage de la puissance du capteur {#612-verify-sensor-power-up-sequencing}

Utilisez un oscilloscope pour vérifier chaque séquence de l'approvisionnement et les retards par rapport à la feuille de données. Certains capteurs, par exemple ov5695, n'ont pas besoin de commander et d'utiliser regulator_bulk. D'autres, par exemple : ov2685.c, besoin de régulateurs individuels commandés tels que avdd_regulator et dovdd_regulator. Choisissez selon les exigences réelles.

### 6.2 Valeurs par défaut exp_def, hts_def et vts_def {#62-default-exp_def-hts_def-and-vts_def-values}

Demandez au fabricant du capteur si possible. Sinon, localisez les registres dans la fiche technique et lisez leurs valeurs d'initialisation à partir de la liste des registres. Exemple SC200AI :

```text
#define SC200AI_REG_VTS_H       0x320e
#define SC200AI_REG_VTS_L       0x320f
...
static const struct regval sc200ai_linear_10_1920x1080_30fps_regs[] = {
    ...
    //HTS=1100*2=2200
    {0x320c, 0x04},
    {0x320d, 0x4c},
    //VTS=1125
    {0x320e, 0x04},
    {0x320f, 0x65},
    ...
};

static const struct sc200ai_mode supported_modes[] = {
    {
        .width = 1920,
        .height = 1080,
        .max_fps = {
            .numerator = 10000,
            .denominator = 300000,
        },
        .exp_def = 0x0080,  // exp曝光默认值，⼀般应⼩于vts默认值，最⼤vts_def - 8 (曝光⾏，具体减去
多少，参考 Sensor ⼿册，可能4/8/10)
        .hts_def = 0x44C * 2,// hts默认值填写对应寄存器列表中给出的默认值(可乘倍数)
        .vts_def = 0x0465,  // vts默认值填对应寄存器列表中给出的默认值
        ...
    },
    ...
};
```

### 6.3 Valeurs link_freq et pixel_rate {#63-link_freq-and-pixel_rate-values}

link_freq est la fréquence réelle de l'horloge MIPI, non pas la MCLK 24M mais la MIPI dn/dp clk. Préférez les informations du fabricant ou les paramètres de la fiche technique. En général, la valeur réelle n'est pas inférieure au résultat suivant en Hz:

```text
link_freq = width * height * fps * bits_per_pixel / lanes / 2
```

Si link_freq est inconnu, mesurez avec un oscilloscope. pixel_rate est un pixels transféré par seconde; après avoir déterminé link_freq, calculez-le comme suit:

```text
pclk = link_freq * 2 * lanes / bits_per_pixel
```

### 6.4 Quand un capteur est-il opérationnel? {#64-when-is-a-sensor-operational}

Vérifier d'abord l'identification du capteur et l'opération de lecture/écriture I2C. media-ctl -p -d /dev/media0 doit montrer le nom, la résolution et d'autres informations du capteur:

```text
# media-ctl -p -d /dev/media0 | tail -n 30
                -> "rkcif_tools_id2":0 []
        pad11: Source
                -> "stream_cif_mipi_id0":0 []
                -> "stream_cif_mipi_id1":0 []
                -> "stream_cif_mipi_id2":0 []
                -> "stream_cif_mipi_id3":0 []
                -> "rkcif_scale_ch0":0 []
                -> "rkcif_scale_ch1":0 []
                -> "rkcif_scale_ch2":0 []
                -> "rkcif_scale_ch3":0 []
                -> "rkcif_tools_id0":0 []
                -> "rkcif_tools_id1":0 []
                -> "rkcif_tools_id2":0 [ENABLED]

- entity 58: rockchip-csi2-dphy0 (2 pads, 2 links)
             type V4L2 subdev subtype Unknown flags 0
             device node name /dev/v4l-subdev1
        pad0: Sink
                [fmt:SBGGR10_1X10/1920x1080@10000/300000 field:none]
                <- "m00_b_sc200ai 4-0030":0 [ENABLED]
        pad1: Source
                -> "rockchip-mipi-csi2":0 [ENABLED]

- entity 63: m00_b_sc200ai 4-0030 (1 pad, 1 link)
             type V4L2 subdev subtype Sensor flags 0
             device node name /dev/v4l-subdev2
        pad0: Source
                [fmt:SBGGR10_1X10/1920x1080@10000/300000 field:none]
                -> "rockchip-csi2-dphy0":0 [ENABLED]
```

Si les supports-ctl/v4l2-ctl n'étaient pas emballés, utilisez dmesg pour inspecter la détection réussie des capteurs dans les registres du noyau. Pendant la capture, MIPI doit afficher des données sans erreurs MIPI/ISP et l'application doit recevoir des images.

### 6.5 Rationalisation des erreurs CRC/CEC {#65-streaming-with-crcecc-errors}

#### 6.5.1 Identifier la source d'erreur et les détails du journal {#651-identify-error-source-and-log-details}

Rechercher les journaux dmesg/kernel précisément pour ERR1, ERR2, CRC, ECC, mipi, csi2 et phy. Les pilotes CSI/PHY Rockchip impriment normalement les états détaillés du registre sur les erreurs. Enregistrer les codes d'erreur ERR1/ERR2 et les numéros VC (canal virtuel). Log typique:

```text
[  126.741234] rockchip-mipi-csi2 feaa0000.csi2-dphy: ERR1: 0x00000040 (ECC Error,
VC1), FIFO overflow? Check timings!
[  126.741259] rockchip-mipi-csi2 feaa0000.csi2-dphy: ERR2: 0x00000010 (CRC Error,
VC0)
```

Types d'erreurs : ERR1 (CSIS_ERR1) indique souvent des erreurs de protocole telles que des vérifications ECC, format de cadre ou en-tête de paquets. ERR2 (CSIS_ERR2) indique souvent des erreurs de transport : erreurs de dépassement, de délai ou de code de synchronisation du récepteur FIFO. Erreur CRC signifie erreur de vérification de paquet/bit flips. ECC Erreur signifie détection/correction d'erreur d'en-tête échouée, généralement plus grave et pointant vers la couche physique. Le dépassement est le débordement du FIFO récepteur, habituellement un décalage de temps.

#### 6.5.2 Configuration du logiciel (pilote/DTS) {#652-software-configuration-driverdts}

Réglage du capteur de correspondance: le pilote HTS (Total Largeur) et VTS (Total Hauteur) doivent correspondre à la configuration du récepteur SoC CSI2-DPHY. Un défaut de concordance peut causer un débordement de FIFO (dépassement de ERR2). Vérifier avec :

```text
media-ctl -p -d /dev/mediaX  # 查看 Entity 之间的链路和当前格式
v4l2-ctl -d /dev/v4l-subdevY --get-fmt-video # 查看 Sensor 输出格式
v4l2-ctl -d /dev/v4l-subdevZ --get-fmt-video # 查看 CSI-DPHY 输⼊格式
```

Conserver le débit de sortie MIPI du capteur dans le maximum SoC CSI-DPHY; la source énumère environ 2.5Gbps/lane pour RK3566 et RK3588. Le numéro de capteur MIPI VC (par exemple 0/1 doit correspondre à csi2_dphy ou rkcif_mipi_lvds dans DTS; la source associe des erreurs de correspondance avec les erreurs CRC. Vérifier le nœud csi2_dphy:

```text
csi2_dphy_hw: csi2-dphy@fedc0000 {
    compatible = "rockchip,rk3588-csi2-dphy-hw";
    clocks = ...; // 时钟配置必须正确
    resets = ...;
    rockchip,hw = <&csi2_dphy0>; // 硬件版本
};
csi2_dphy0: csi2-dphy0 {
    compatible = "rockchip,rk3568-csi2-dphy";
    phys = <&mipi_dphy0>; // 指向正确的PHY
    phy-names = "dphy";
    ports {
        port@0 {
            reg = <0>;
            #address-cells = <1>;
            #size-cells = <0>;
            // 关键点: CSI 接收 VC 设置
            endpoint {
                remote-endpoint = <&sensor_out>;
                data-lanes = <1 2 3 4>; // Lane数量必须匹配Sensor
                virtual-channel-index = <0>; // 必须等于Sensor输出VC
            };
        };
    };
};
```

Vérifiez l'horloge/puissance : correcte, sans conflit, les fréquences MIPI DPHY et CSI2 Host Controller. DOVDD/AVDD/DVDD doit rester dans les spécifications; mesurer l'ondulation &lt;50mV avec un oscilloscope.

#### 6.5.3 Lien matériel (demandes de fonds pour plus de 90 % de problèmes physiques) {#653-hardware-link-source-claims-over-90-physical-layer-problems}

Connexions physiques : replacez et verrouillez le FPC, puis testez un remplacement connu. Inspecter les contacts pour l'oxydation/contamination et nettoyer avec le nettoyant électronique de précision. La source spécifie l'impédance différentielle 100-±10%; les câbles pauvres sont une cause courante.

L'intégrité du signal nécessite un analyseur d'oscilloscope/protocole. Mesurez chaque alimentation de capteur, en particulier 1.2V/1.8V DVDD, pour le bruit &lt;50mV pk-pk. Aux points d'essai CLK+/CLK- et DATA+/DATA-, la source donne: hauteur des yeux ≥100mV, largeur des yeux ≥0.4 UI et bords clairs monotoniques (les yeux fermés/brûlés sont critiques); vitesse de déplacement 1,5–4V/ns selon la version D-PHY; dépassement/ring &lt;20% Vdiff pp; bruit en mode commun &lt;100mV; décalage de données à heures &lt;0.3 UI. Essayez un taux MIPI bas comme 500Mbps et voyez si les erreurs disparaissent.

Vérifiez MCLK, habituellement 24MHz/27MHz: stabilité de fréquence ±50ppm, phase jitter &lt;50ps RMS. Utilisez des câbles blindés et minimisez les boucles au sol de la sonde. La source donne la carte de capteur à l'impédance sol de SoC-board &lt;1↓. Éloignez-vous des circuits haute fréquence Wi-Fi/DC-DC, des moteurs et des champs magnétiques puissants.

#### 6.5.4 Validation/débogage du système {#654-system-validationdebugging}

Vérifiez l'ordre/le nombre de voies dans le DTS contre le câblage physique, en particulier l'inversion de la polarité des voies et les réglages de la polarité des voies. Réduire la production à par exemple. 320x240 @10fps; les erreurs de disparition suggèrent des limites de qualité de bande passante/signale. Activer la barre de couleur/tableau de vérification interne pour contourner la capture analogique et tester directement MIPI. Activez rkisp_3A_server dans /etc/init.d/ pour les journaux RK détaillés des ISP. Surveillez avec v4l2-ctl:

```text
v4l2-ctl -d /dev/video0 --stream-mmap --stream-count=100 --stream-skip=100
```

Température: la haute température dégrade la qualité du signal. Observer si le taux d'erreur augmente avec la température (exemple de source: &gt;85°C ambiante).

#### 6.5.5 Stratégies de dépannage d'urgence {#655-emergency-troubleshooting-strategies}

1. Réduire le taux MIPI d'abord, à &lt;1.5Gbps/lane pour les tests.

2. Essayez seulement une voie.

3. Enlever les périphériques non liés et réduire les horloges CPU/GPU pour isoler l'interférence.

4. Remplacer le module capteur, le carter central ou la carte mère, surtout si l'impédance des PCB est suspecte.

#### 6.5.6 Mesures correctives typiques {#656-typical-corrective-measures}

Problèmes de couches physiques (source : 90%) : remplacer par un câble MIPI de haute qualité 100-±5% ; raccourcir les traces différentielles de PCB, les enlever par des talons et augmenter l'espacement des paires ; la source suggère également une terminaison de 50- Problèmes logiciels (source: 9%): correspondent précisément VTS, HTS et Pixel Clock; corrigent la cartographie de l'index/lane VC; mettent à jour le pilote/firmware, en particulier le micrologiciel MIPI PHY.

Défauts de conception matérielle (source : 1%) : redessiner la distribution d'énergie et ajouter le filtrage LDO; utiliser un tampon cristal/horloge haute précision; améliorer la protection ESD/Sélection TVS.

#### 6.5.7 Indice du capteur {#657-sensor-index}

Définir rockchip,camera-module-index dans DTS. librkaiq et rockit préfèrent l'indice de capteur comme indice de périphérique; le réglage tool_server trouve également des appareils de cette façon. Outils sans une -d explicite d'utilisation 0. Index recommandés: caméra unique 0; deux caméras 0/1; plusieurs 0/1/2/3...

## 7. Documents de référence {#7-reference-documents}

L'écriture du pilote de capteur n'est qu'une étape. Pour la configuration de la plateforme DTS, les produits de démarrage rapide/AOV ou les problèmes d'affichage-sortie, consultez :

1. Rockchip_Driver_Guide_VI_CN.pdf, dernière version: v1.2.0

2. Démarrage rapide de Rockchip pour Camera.pdf, dernière version: v1.0.0

3. Rockchip_Trouble_Shooting_Linux5.10_Camera_CN.pdf

4. Rockchip_Developer_Guide_Linux_AOV_CN.pdf

## 8. Annexes {#8-appendices}

### 8.1 Commandes CIS V4L2 {#81-cis-v4l2-controls}

| État | Descriptif |
| --- | --- |
| V4L2_CID_VBLANK | Effacement vertical : période de ralenti après chaque cadre sans données d'image. Unité: lignes. Chaque ligne est la largeur d'image plus le blindage horizontal à V4L2_CID_PIXEL_RATE dans le même sous-appareil. |

| État | Descriptif |
| --- | --- |
| V4L2_CID_HBLANK | Blanchiment horizontal : période de ralenti après chaque ligne de données image sans sortie. Unité: pixels. |
| V4L2_CID_EXPOSURE | Temps d'exposition du capteur, limité par l'intervalle de trame. |
| V4L2_CID_ANALOGUE_GAIN | Gain affectant tous les composants de couleur de la matrice pixel, appliqué dans le domaine analogique avant conversion A/D. |
| V4L2_CID_PIXEL_RATE | Taux de pixel en lecture seule aux tampons source subdev, pixels/seconde. Exemple MIPI : pixel_rate = link_freq * 2 * nr_of_lanes / bits_per_sample |
| V4L2_CID_LINK_FREQ | Fréquence des bus de données en Hz. Avec le code pixel media-bus et le type de bus (horloges/échantillon), il définit V4L2_CID_PIXEL_RATE dans le tableau pixel ou ailleurs pour les non-capteurs. La vitesse de la trame suit l'horloge pixel, la largeur/hauteur de l'image et le blancage horizontal/vertical. Un contrôle de taux de pixel en dehors du sous-dev de pixel-array est insuffisant pour calculer le taux d'image : seulement au tableau sont des valeurs de blancage exactes, car aucun autre blancage n'est autorisé là. Sélectionnez le taux de trame à travers le nettoyage horizontal/vertical souhaité. |

### 8.2 Liste MEDIA_BUS_FMT {#82-media_bus_fmt-list}

| Type de capteur CIS | Format de sortie du capteur |
| --- | --- |
| La MAU de Bayer | MEDIA_BUS_FMT_SBGGR10_1X10 MEDIA_BUS_FMT_SRGGB10_1X10 MEDIA_BUS_FMT_SGBRG10_1X10 MEDIA_BUS_FMT_SGRBG10_1X10 MEDIA_BUS_FMT_SRGGB12_1X12 MEDIA_BUS_FMT_SBGGR12_1X12 MEDIA_BUS_FMT_SGBRG12_1X12 MEDIA_BUS_FMT_SGRBG12_1X12 MEDIA_BUS_FMT_SRGGB8_1X8 MEDIA_BUS_FMT_SBGGR8_1X8 MEDIA_BUS_FMT_SGBRG8_1X8 MEDIA_BUS_FMT_SGRBG8_1X8 |
| YUV | MEDIA_BUS_FMT_YUYV8_2X8 MEDIA_BUS_FMT_YVYU8_2X8 MEDIA_BUS_FMT_UYVY8_2X8 MEDIA_BUS_FMT_VYUY8_2X8 MEDIA_BUS_FMT_YUYV10_2X10 MEDIA_BUS_FMT_YVYU10_2X10 MEDIA_BUS_FMT_UYVY10_2X10 MEDIA_BUS_FMT_VYUY10_2X10 MEDIA_BUS_FMT_YUYV12_2X12 MEDIA_BUS_FMT_YVYU12_2X12 MEDIA_BUS_FMT_UYVY12_2X12 MEDIA_BUS_FMT_VYUY12_2X12 |
| Seulement Y (monochrome), capteur BW brut | MEDIA_BUS_FMT_Y8_1X8 MEDIA_BUS_FMT_Y10_1X10 MEDIA_BUS_FMT_Y12_1X12 |

### 8.3 Pilotes de référence de la caméra {#83-camera-reference-drivers}

| Interface de données du SIC | Type de données de sortie du SIC | Cadre/champ | pilotes de référence |
| --- | --- | --- | --- |
| MIPI | La MAU de Bayer | cadre | 0.3M ov7750.c gc0403.c 0.9M jx_h62.c jx_h63p 1.2M ov9750.c jx-h65.c mia1321.c 2M jx_f37.c mis20s1.c mis2031.c ov2685.c ov2680.c ov2735.c ov02g10.c ov02b10.c gc2385.c gc2355.c gc2053.c gc2093.c sc2232.c sc2239.c sc223a.c sc2310.c sc2336.c sc2336p.c sc230ai.c sc231hai.c sc235hai.c sc210iot.c sp250a.c 4M gc4c33.c jx_k04.c jx_k17.c mis4001.c mis40c1.c mis40h1.c ov4686.c ov4688.c ov4689.c os04c10.c os04a10.c sc401ai.c sc4236.c sc450ai.c sc485sl.c imx347.c 5M mis5001.c os05a20.c ov5695.c ov5648.c ov5670.c gc5024.c gc5025.c gc5035.c hm5040.c sc5239.c hynix_hi556.c 8M ar0822.c gc8613.c mis8001.c ov8858.c os08a10.c os08a20.c sc8220.c sc830ai.c sc835hai.c sc850sl.c imx378.c imx317.c imx219.c gc8034.c hynix_hi846.c s5kgm1sp.c s5k4h7yx.c 13M ov13850.c ov13b10.c imx258.c ov12d2q.c |
| MIPI | Bayer brut | cadre | 2M imx307.c imx327.c imx462.c gc2093.c ov02k10.c ov2718.c sc200ai.c sc2310.c jx-f37.c 4M ov4689.c os04a10.c imx347.c imx464.c sc4238.c 5M imx335.c os05a20.c sc500ai.c 8M imx334.c imx415.c |
| MIPI | YUV | cadre | 2M gc2145.c |
| MIPI | RAW BW | cadre | 0.3M ov7251.c 1M ov9281.c 1.3M sc132gs.c |
| MIPI | YUV | champ | tc35874x.c |
| ITU.BT60 | La MAU de Bayer |  | 2M imx323.c ar0230.c |
| ITU.BT601 | YUV |  | 0.3M gc0329.c gc0312.c gc032a.c 2M gc2145.c gc2155.c gc2035.c bf3925.c |
| ITU.BT601 | RAW BW |  | 0.3M sc031gs.c 1.3M sc032gs.c |
| ITU.BT656 | La MAU de Bayer |  | 2M imx323.c (peut être pris en charge) |

{% endraw %}
