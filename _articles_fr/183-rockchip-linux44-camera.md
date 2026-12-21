---
title: 'Rockchip Linux 4.4 Caméra: V4L2, ISP, 3A et applications'
description: 'Rockchip Linux 4.4 Caméra: V4L2, ISP, 3A et Applications · V2.0.0'
excerpt: 'Rockchip Linux 4.4 Caméra: V4L2, ISP, 3A et applications'
translation_key: 183-rockchip-linux44-camera
slug: 183-rockchip-linux44-camera
lang: fr
date: '2026-10-24'
category: camera
tags:
- ArmSoM
- Rockchip
- Appareil photo
- ISP
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}



Référence de la plate-forme: fournisseur V2.0.0, RK3399, RK3326/PX30, RK3288, RK312x/PX3SE, RK180x; Linux 4.4. Les pilotes de caméras, l'intégration des capteurs, la capture et le débogage sont traités dans les chapitres techniques complets ci-dessous. Les combinaisons spécifiques ArmSoM board/BSP/SDK/kernel sont non vérifiées : plans de vérification, interfaces, puissance/heures, pilotes et fichiers IQ. Les exemples et les mesures sont des documents de fournisseurs, et non des tests ArmSoM; aucune commande matérielle n'a été exécutée. ZH utilise des chiffres originaux chinois; EN/RU/DE utiliser des originaux anglais.



Préface technique : ce guide couvre la structure du pilote ISP/CIF, le développement/portage des capteurs, le débogage de la couche supérieure, les API d'application et l'intégration 3A. Les pilotes ciblent l'interface V4L2 et fournissent des interfaces pour le portage et les applications; une connaissance des outils et des concepts V4L2 est nécessaire.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)



| SoC | Noyau | ISP | CIF |
| --- | --- | --- | --- |
| RK3399 | 4.4 | 2 | — |
| RK3326/PX30 | 4.4 | 1 | 1 |
| RK3288 | 4.4 | 1 | 1 |
| RK312x/PX3SE | 4.4 | — | 1 |
| RK180x | 4.4 | 1 | 1 |



<!-- en PDF p.4; unit 0 -->

## 1. Introduction et acronymes de la version historique {#1-historical-version-introduction-and-acronyms}

<!-- en PDF p.4; unit 1 -->

### 1.1 Acronymes {#11-acronyms}

<!-- en PDF p.4; unit 2 -->

3A, désigne les algorithmes de focalisation automatique (AF), d'exposition automatique (AE) et de balance automatique blanche (AWB), ou la bibliothèque algorithms.so. Async Sub Device, se réfère à V4L2 sous la structure du contrôleur de médias, comme le capteur, MIPI DPHY. Bayer Raw, ou Raw Bayer, représente le format de cadre de données de sortie RGGB, BGGR, GBRG, GRBG de l'appareil (capteur ou ISP). Buildroot, se réfère à une série de bases de SDKs Linux sur Buildroot publié par Rockchip. Caméra, se réfère à un système complet composé de VIP ou ISP dans le chipset Rockchip et son capteur connecté, et leurs pilotes dans ce document. CIF, module VIP de puces RK qui est utilisé pour recevoir les données du capteur et les enregistrer en mémoire. Utilisé uniquement pour transférer des données, pas de fonction ISP. DVP, est une interface de transfert de données parallèle, est l'abréviation du port vidéo numérique. Entité, se réfère à chaque nœud sous le cadre du contrôleur des médias. FCC ou FourCC, soit les codes de quatre caractères (FCC), et il se réfère au format d'image représenté par 4 caractères dans le noyau Linux. Pour plus de détails, voir le chapitre FourCC. HSYNC, désigne le signal de synchronisation de ligne de l'interface DVP. ISP, Traitement des signaux d'image, utilisé pour recevoir et traiter les images. Il se réfère à la fois au matériel et au pilote ISP en général. IOMMU, Unité de gestion de la mémoire d'entrée-sortie, dans ce document, il signifie module iohmu dans les puces Rockchip, il est utilisé pour cartographier physiquement des pages de mémoire fragmentées en mémoire contiguë visible de cif ou d'isp. Il fait référence à la fois au matériel et au pilote IOMMU en général. IQ, Qualité d'image, dans ce document, il se réfère à l'IQ xml débogé par Bayer Raw Camera. Il est utilisé pour la tonnerie 3A. Media Controller, un cadre multimédia pour le noyau Linux, principalement utilisé pour la gestion de la topologie. MIPI, se réfère au protocole MIPI en général dans ce document. MIPI-DPHY fait référence au protocole MIPI-DPHY, ou au contrôleur qui respecte le protocole MIPI-DPHY des puces Rockchip dans ce document. MP, Main Path, désigne un nœud de sortie de Rockchip ISP, qui peut produire des images en résolution complète et généralement utilisé pour prendre des photos et capturer des images brutes. PCLK est la sortie de l'horloge Pixel du capteur. Pipeline désigne le lien formé par l'interconnexion de chaque entité dans le contrôleur des médias dans ce document. RKCIF, désigne le nom du pilote de CIF. RKISP1, se réfère au nom du pilote ISP.

<!-- en PDF p.5; unit 3 -->

SP, Self Path, désigne un noeud de sortie de Rockchip ISP, qui ne peut que générer une résolution 1080p. Espace utilisateur, c'est-à-dire espace utilisateur Linux (relatif à l'espace noyau Linux). V4L2, Video4Linux2, le module de traitement vidéo du noyau Linux. VIP se réfère au processeur d'entrée vidéo dans les puces Rockchip, il a été utilisé comme un pseudo pour CIF. VSYNC, signal de synchronisation de champ de l'interface DVP.

<!-- en PDF p.5; unit 4 -->

### 1.2 Versions historiques des pilotes FSI et CIF {#12-historical-versions-of-isp-and-cif-drivers}

<!-- en PDF p.5; unit 5 -->

Les pilotes RKISP1 et RKCIF décrits dans ce document sont basés sur Media Controller, V4L2 Framework, VB2 et le capteur est enregistré comme un sous-appareil Asynchrone. Leurs codes sont situés dans les répertoires drivers/media/platform/rockchip/isp1/ et drivers/media/platform/rockchip/cif/, respectivement; le code de capteur est situé dans le répertoire drivers/media/i2c. Les versions précédentes ne sont plus mises à jour en permanence ou ne sont plus prises en charge. Les détails sont les suivants:

<!-- en PDF p.5; unit 6 -->

| Nom du lecteur | Tapez | Noyau | Indique si le champ d'application du présent article | Lieu du code |
| --- | --- | --- | --- | --- |
| RKISP1 | ISP | 4.4 | Oui | drivers/media/plateforme/puce/isp1 |
| RKCIF | CIF | 4.4 | Oui | drivers/media/plateforme/puce/cif |
| RK-ISP10 | ISP | 4.4 | Non | drivers/media/plateforme/rk-isp10/ |
| CAMSYS RK | CIF | 4.4 | Non | drivers/médias/vidéo |

<!-- en PDF p.5; unit 7 -->

### 1.3 FAQ Documents {#13-faq-documents}

<!-- en PDF p.5; unit 8 -->

Le document FAQ nommé "Rockchip_Trouble_Shooting_Linux4.4_Camera_CN" qui est généralement situé dans le même répertoire que ce document est recommandé pour les clients débogant capteur plus rapidement et plus commodément.

<!-- en PDF p.5; unit 9 -->

## 2. Développement et portage des pilotes de capteurs {#2-sensor-driver-development-and-porting}

<!-- en PDF p.5; unit 10 -->

Les pilotes de capteurs sont situés dans le répertoire des pilotes/médias/i2c. Notez que les pilotes de capteur décrits dans ce chapitre sont avec l'attribut Media Controller, de sorte que les pilotes dans le répertoire drivers/media/i2c/soc_camera ne sont pas applicables. Le pilote de capteur et le pilote RKCIF ou RKISP1 sont indépendants dans la plus grande mesure, les deux sont enregistrés asynchronement, et la relation de connexion est déclarée par le point d'extrémité distant en dts. Par conséquent, le pilote de capteur décrit dans le présent chapitre s'applique à la fois à RKCIF et à RKISP1.

<!-- en PDF p.6; unit 11 -->

Dans la structure du contrôleur multimédia, le capteur est généralement utilisé comme sous-appareil et relié au pilote Rkcif, Rkisp1 ou Mipi Dphy via Pad. Ce chapitre introduit principalement le code du pilote du capteur, la configuration des dts et la façon de déboguer lors du portage d'un pilote du capteur. Ce chapitre résume le développement et le portage du pilote de capteur en 5 parties, Ecrivez la séquence de puissance sur la feuille de données, y compris vdd, réinitialisation, updown, clk, etc. Configurez le registre des capteurs pour obtenir la résolution et le format requis. Ecrivez les fonctions de callback nécessaires à la structure v4l2_subdev_ops, y compris généralement set_fmt, get_fmt, s_stream, s_power. Ajout du contrôleur v4l2 pour le réglage comme fps, exposition, gain, modèle de test. Écrivez la fonction de sonde() et ajoutez le code d'initialisation Media Control et Sub Device. Comme bonne habitude, après avoir complété le codage du pilote, vous devez également ajouter la documentation correspondante. Vous pouvez consulter Documentation/devicetree/bindings/media/i2c/. De cette façon, les dts de niveau de la carte peuvent être configurés rapidement selon ce document. En général, dans les dts de niveau de la carte, les éléments suivants sont nécessaires pour la référence du pilote du capteur : Configurer le clk et l'io mux corrects. Réglez le régulateur et le gpio requis pour la séquence de marche en marche selon le schéma. Ajouter le sous-noeud de port pour établir la connexion avec cif ou ISP. Ce chapitre prend les ov5695 et ov2685 comme exemples pour analyser le pilote de capteur.

<!-- en PDF p.6; unit 12 -->

### 2.1 Séquence de l'alimentation électrique {#21-power-on-sequence}

<!-- en PDF p.6; unit 13 -->

Différents capteurs ont des exigences différentes en matière de séquence de puissance. Par exemple, la plupart des capteurs OV ne sont pas nécessairement assortis de délais stricts. Tant que les états mclk, vdd, reset et powerdown sont corrects, la communication I2C peut être effectuée correctement et les images peuvent être sorties sans se soucier de la séquence et du retard de l'électricité. Cependant, il existe encore quelques capteurs qui ont des exigences très strictes en matière de puissance. Par exemple, OV2685 doit être alimenté en suivant strictement la séquence. Dans la fiche technique fournie par le fabricant du capteur, il existe généralement un diagramme de séquence alimenté, qui doit être configuré seulement dans l'ordre. Prenons drivers/media/i2c/ov5695.c comme exemple, où __ov5695_power_on() est utilisé pour alimenter le capteur. Le code est le suivant (avec suppressions).

<!-- en PDF p.6; unit 14 -->

```text
static int __ov5695_power_on(struct ov5695 *ov5695)
{
  int ret;
  u32 delay_us;
  struct device *dev = &ov5695->client->dev;

  ret = clk_set_rate(ov5695->xvclk, OV5695_XVCLK_FREQ);

  if (clk_get_rate(ov5695->xvclk) != OV5695_XVCLK_FREQ)
   dev_warn(dev, "xvclk mismatched, modes are based on 24MHz\n");
  ret = clk_prepare_enable(ov5695->xvclk);
```

<!-- en PDF p.7; unit 15 -->

```text
  if (!IS_ERR(ov5695->reset_gpio))
   gpiod_set_value_cansleep(ov5695->reset_gpio, 1);

  ret = regulator_bulk_enable(OV5695_NUM_SUPPLIES, ov5695->supplies);

  if (!IS_ERR(ov5695->reset_gpio))
   gpiod_set_value_cansleep(ov5695->reset_gpio, 0);

  if (!IS_ERR(ov5695->pwdn_gpio))
   gpiod_set_value_cansleep(ov5695->pwdn_gpio, 1);

  /* 8192 cycles prior to first SCCB transaction */
  delay_us = ov5695_cal_delay(8192);
  usleep_range(delay_us, delay_us * 2);

  return 0;
}
```

<!-- en PDF p.7; unit 16 -->

La séquence de puissance de OV5695 est brièvement décrite comme suit, Fournissez xvclk (c'est-à-dire mclk) en premier. Ensuite, activez la broche de réinitialisation. Puissance sur vdd de chaque canal. Le regulator_bulk est utilisé ici, car vdd, vodd et avdd n'ont pas d'ordre strict. Si vous devez traiter séparément les exigences strictes entre vdd, veuillez consulter le code de conduite OV2685. Réglez la broche de remise à zéro et de réduction de puissance du capteur pour travailler l'état. Réinitialisation ou activation, peut être l'un d'entre eux est nécessaire. Configurer en fonction des besoins réels du paquet de capteurs et du schéma matériel. Enfin, selon les exigences de temps de l'ov5695, 8192 cycles clk doivent être retardés avant la mise en marche. Notez que bien que de nombreux capteurs puissent fonctionner normalement sans se alimenter comme le demande la fiche technique, il est incontestable que le plus fiable à opérer selon la séquence recommandée par les fournisseurs. De même, il y aura une séquence de réduction de puissance dans la feuille de données, qui doit également être mise en œuvre au besoin.

<!-- en PDF p.7; unit 17 -->

#### 2.1.1 Vérifier si la séquence de puissance est correcte {#211-check-whether-the-power-on-sequence-is-correct}

<!-- en PDF p.7; unit 18 -->

Dans l'étape .probe(), il va essayer de lire l'id de puce, comme ov5695_check_sensor_id() de ov5695. Si l'identifiant de puce peut être lu correctement, on considère généralement que la séquence d'alimentation est correcte et que le capteur peut effectuer la communication i2c normalement.

<!-- en PDF p.8; unit 19 -->

### 2.2 Liste des registres d'initialisation des capteurs {#22-sensor-initialization-register-list}

<!-- en PDF p.8; unit 20 -->

OV5695 et OV2685 définissent tous deux la structure ov5695_mode et la structure ov2685_mode , qui sont utilisés pour représenter différents modes d'initialisation des capteurs, c'est-à-dire, le capteur peut produire des images de différentes résolutions, différents fps, etc. Le mode peut inclure la résolution, le code Mbus, fps, liste d'initialisation de registre, etc. Enregistrez la liste d'initialisation, veuillez remplir comme elle a été fournie par le fournisseur directement. Il convient de noter que la liste se termine par REG_NULL à la fin. Notez que REG_NULL ne doit pas entrer en conflit avec l'adresse du registre.

<!-- en PDF p.8; unit 21 -->

### 2.3 Fonction de rappel v4l2_subdev_ops {#23-the-v4l2_subdev_ops-callback-function}

<!-- en PDF p.8; unit 22 -->

La fonction de rappel v4l2_subdev_ops est le cœur du contrôle logique dans le pilote du capteur. La fonction callback inclut des interfaces riches, veuillez vérifier le code du noyau include/media/v4l2- subdev.h pour plus de détails. Il est recommandé que le pilote du capteur inclue au moins les fonctions de rappel suivantes. .open(), il appellera la fonction .open() lors de l'ouverture du nœud /dev/v4l-subdev? via Userspace. Lorsque la couche d'application doit régler séparément le contrôle du capteur, .open() doit être implémenté. .s_power(), y compris l'alimentation en marche et l'alimentation en marche. .s_stream(), c'est-à-dire le réglage du flux. Y compris le courant sur et le flux hors. Configurez généralement le registre ici pour le faire afficher. .enum_mbus_code(), énumérez le mbus_code pris en charge par le pilote. .enum_frame_size(), énumérez les résolutions prises en charge par le pilote. .get_fmt(), retourne le format/dimension sélectionné par le capteur courant. Si .get_fmt() manque, vous ne pouvez pas trouver le format actuellement configuré de l'entité du capteur par l'outil media-ctl. .set_fmt(), définir le format/la taille du capteur. Dans les callbacks ci-dessus, les valeurs .s_power() et .s_stream() seront plus compliquées. Dans le code de pilote ov5695, pm_runtime est utilisé pour gérer la puissance. Utilisez v4l2_ctrl_handler_setup() dans .s_stream() pour configurer les informations de contrôle en fait (le contrôle v4l2 peut être mis à jour lorsque le capteur est éteint) et écrivez au registre.

<!-- en PDF p.8; unit 23 -->

### 2.4 Contrôleur V412 {#24-v4l2-controller}

<!-- en PDF p.8; unit 24 -->

Il est nécessaire d'implémenter la fonction de contrôleur v412 pour mettre à jour l'exposition, le gain et le nettoyage dynamique, en particulier pour le capteur RAW BYAYER. Les capteurs généraux de Bayer Raw sont requis. Dans le code de pilote OV5695, ov5695_initialize_controls(), utilisé pour déclarer les commandes supportées et définir la valeur maximale et minimale. struct v4l2_ctrl_ops, spécifie la fonction de rappel ov5695_set_ctrl(), application peut définir la valeur de chaque commande par cette fonction.

<!-- en PDF p.9; unit 25 -->

### 2.5 Fonction de son et registration Entité média et v412 {#25-probe-function-and-registration-media-entity-and-v4l2}

<!-- en PDF p.9; unit 26 -->

Sous-dev

<!-- en PDF p.9; unit 27 -->

Dans la fonction de sonde, d'abord, analyse dts pour obtenir des informations telles que régulateur, gpio, clk, etc. pour alimenter le capteur et l'éteindre. Ensuite, enregistrez les informations de contrôleurs des entités multimédias, v4l2 subdev et v4l2. Notez que l'enregistrement de v4l2 subdev est asynchrone. Plusieurs fonctions clés sont les suivantes. v4l2_i2c_subdev_init(), enregistré sous la forme d'un sous-dev v4l2, callback est fourni dans le paramètre. ov5695_initialize_controls(), initialisez les commandes v412. media_entity_init(), enregistré comme une entité multimédia, OV5695 n'a qu'une seule sortie appelée Source Pad. v4l2_async_register_subdev(), déclare que le capteur doit être enregistré asynchronement. Cet appel est nécessaire, car RKISP1 et RKCIF enregistrent le sous-appareil de manière asynchrone.

<!-- en PDF p.9; unit 28 -->

### Exemple de 2,6 dts : Capteur MIPI {#26-dts-example-mipi-sensor}

<!-- en PDF p.9; unit 29 -->

Selon la conception matérielle, la clé est de configurer pinctl (iomux), clk, gpio, port distant. L'exemple suivant est le nœud dts OV5695 dans rk3326-evb-lp3-v10-linux.dts.

<!-- en PDF p.9; unit 30 -->

```text
ov5695: ov5695@36 {
  compatible = "ovti,ov5695";
  reg = <0x36>;

  clocks = <&cru SCLK_CIF_OUT>;
  clock-names = "xvclk";

  avdd-supply = <&vcc2v8_dvp>;
  dovdd-supply = <&vcc1v8_dvp>;
  dvdd-supply = <&vdd1v5_dvp>;

  /*reset-gpios = <&gpio2 14 GPIO_ACTIVE_HIGH>;*/
  pwdn-gpios = <&gpio2 14 GPIO_ACTIVE_HIGH>;

  rockchip,camera-module-index = <0>;
  rockchip,camera-module-facing = "back";
  rockchip,camera-module-name = "TongJu";
  rockchip,camera-module-lens-name = "CHT842-MD";

  port {
   ucam_out: endpoint {
     remote-endpoint = <&mipi_in_ucam>;
     data-lanes = <1 2>;
   };
  };
};
```

<!-- en PDF p.10; unit 31 -->

Remarque : pinctrl, initialiser la pin iomux nécessaire, cet exemple inclut l'initialisation de la pin de réinitialisation et clk iomux. horloge, spécifier le nom comme xvclk (le pilote lit l'horloge nommée xvclk ), c'est-à-dire, 24M horloge. vdd alimentation, OV5695 besoin de trois alimentations. Le sous-noeud de port définit un paramètre qui déclare une connexion à mipi_in_wcam. De même, les données-lanes wcam_out. data-lanes de mipi dphy spécifient que OV5695 utilise deux voies. Dans le nœud wcam_out, les voies de données doivent correspondre à celui-ci.

<!-- en PDF p.10; unit 32 -->

### 2.7 dts Exemple : Capteur DVP {#27-dts-example-dvp-sensor}

<!-- en PDF p.10; unit 33 -->

Par rapport au capteur Mipi, il n'a pas de données de configuration des dts du capteur DVP, le point d'arrivée est connecté au cif, et les parties restantes sont les mêmes. Prenons par exemple le gc2155 dans arch/arm64/boot/dts/rockchip/rk3326-evb-lp3-v10-linux.dts, dans le nœud dts de gc2155, le point de fin de ligne distante pointe vers cif_in. Il n'y a pas besoin de configurer le paramètre data-lanes.

<!-- en PDF p.10; unit 34 -->

### 2.8 Déboguement des capteurs {#28-sensor-debugging}

<!-- en PDF p.10; unit 35 -->

Après avoir complété le portage du pilote de capteur, vous devez vérifier si cela fonctionne normalement. Si vous rencontrez des problèmes lors du processus de débogage, veuillez d'abord dépanner les problèmes selon le document FAQ.

<!-- en PDF p.10; unit 36 -->

#### 2.8.1 Si le capteur est enregistré avec succès {#281-whether-the-sensor-is-registered-successfully}

<!-- en PDF p.10; unit 37 -->

Le premier point clé pour le débogage du capteur est si i2c peut communiquer avec succès et vérifier l'identifiant de la puce est correct ou non. Si c'est correct, indiquer qu'il n'y a pas de problème avec la séquence de marche. Le journal correspondant sera généralement imprimé dans le pilote. Les journaux de différents capteurs ne sont pas les mêmes, il ne prendra pas d'exemples ici. Deuxièmement, vérifiez la topologie media-ctl pour voir si le capteur est déjà enregistré comme une entité. Si oui, le capteur a été enregistré avec succès.

<!-- en PDF p.10; unit 38 -->

#### 2.8.2 Y a-t-il une sortie de Capturer des outils d'image {#282-is-there-any-output-from-capture-image-tools}

<!-- en PDF p.10; unit 39 -->

S'il vous plaît capturer des images à travers des outils de capture tels que v4l2-ctl , gstreamer , app de caméra, etc.

<!-- en PDF p.11; unit 40 -->

#### 2.8.3 Vérifier si le contrôle est efficace {#283-check-whether-the-control-is-effective}

<!-- en PDF p.11; unit 41 -->

Utilisez v4l2-ctl pour définir les paramètres pertinents, tels que gain, exposition, effacement, et générer des images pour vérifier si les commandes du capteur sont efficaces. Par exemple, augmenter le gain ou l'exposition si la luminosité de l'image augmente; augmenter le blancage si le taux d'image diminue.

<!-- en PDF p.11; unit 42 -->

## 3. Outils de débogage et commandes couramment utilisées {#3-debugging-tools-and-commonly-used-commands}

<!-- en PDF p.11; unit 43 -->

Ce chapitre présente principalement les outils de capture couramment utilisés. Comme la plupart des commandes sont relativement longues, afin de lire plus amical, le caractère d'échappement \ est utilisé pour diviser une ligne de commandes en plusieurs lignes. Les utilisateurs peuvent copier et coller directement lors de l'utilisation, mais si les utilisateurs mettent des commandes sur une ligne, veuillez supprimer le caractère d'échappement \ .

<!-- en PDF p.11; unit 44 -->

### 3.1 V4L-utils {#31-v4l-utils}

<!-- en PDF p.11; unit 45 -->

Dans les SDK Linux publiés par Rockchip, le paquet v4l-utils a été intégré par défaut. Les utilisateurs peuvent activer ou désactiver le paquet v4l-utils via l'interrupteur de buildroot.

<!-- en PDF p.11; unit 46 -->

```text
# grep -rn LIBV4L_UTILS - buildroot/configs/rockchip/camera.config
BR2_PACKAGE_LIBV4L_UTILS=y
```

<!-- en PDF p.11; unit 47 -->

Les utilisateurs peuvent également obtenir le code source pour le bâtiment sur le site officiel de www.linuxtv.org. Le paquet v4l-utils peut être installé directement via l'outil apt sous Ubuntu system, comme suit:

<!-- en PDF p.11; unit 48 -->

```text
# sudo apt-get install v4l-utils
```

<!-- en PDF p.11; unit 49 -->

### 3.2 Utiliser media-ctl pour obtenir la topologie {#32-use-media-ctl-to-get-topology}

<!-- en PDF p.11; unit 50 -->

Le media-ctl est un outil dans le paquet v4l-utils. Il est principalement utilisé pour vérifier et configurer les informations de chaque entité de Media Framework, comme le format, la culture, l'activation de lien, etc. Cet outil peut étendre les fonctions de la caméra de manière plus flexible. Pour les cas d'applications régulières, les utilisateurs n'ont pas besoin de configurer des informations spécifiques de l'entité, utilisez simplement la valeur par défaut.

<!-- en PDF p.11; unit 51 -->

#### 3.2.1 Topologie de l'affichage {#321-display-topology}

<!-- en PDF p.11; unit 52 -->

La commande suivante est utilisée pour afficher la topologie. Remarque : Lorsque cif et isp sont activés, ou qu'il y a plusieurs isotopes activés, ou que la caméra USB est insérée, il peut y avoir plusieurs périphériques multimédias, tels que /dev/media0, /dev/media1, /dev/media2.

<!-- en PDF p.12; unit 53 -->

```text
# media-ctl -p -d /dev/media0
```

<!-- en PDF p.12; unit 54 -->

La principale préoccupation des développeurs est de trouver l'entité de capteur. Si l'entité du capteur n'est pas trouvée, cela signifie qu'il y a un problème d'enregistrement du capteur. Veuillez vérifier par le document FAQ. Par exemple, après avoir connecté une caméra ov5695 à une carte SDK RK3326, vous pouvez voir la sortie suivante (avec suppression).

<!-- en PDF p.12; unit 55 -->

```text
# media-ctl -p -d /dev/media1
- entity 9: m00_b_ov5695 2-0036 (1 pad, 1 link)
     type V4L2 subdev subtype Sensor flags 0
     device node name /dev/v4l-subdev2
   pad0: Source
       [fmt:SBGGR10_1X10/2592x1944@10000/300000 field:none]
       -> "rockchip-mipi-dphy-rx":0 [ENABLED,DYNAMIC]
```

<!-- en PDF p.12; unit 56 -->

Vous pouvez voir à partir des informations de l'entité ov5695 : Le nom complet de l'entité est : m00_b_ov5695 2-0036 . Il s'agit d'un capteur sous-dev V4L2 (sous-dispositif). Son nœud correspondant est /dev/v4l-subdev2 , les applications (comme v4l2-ctl) peuvent l'ouvrir et le configurer. Il n'a qu'un seul noeud de sortie ( Source ), c'est-à-dire pad0 . Son format de sortie est [fmt:SBGGR10_1X10/2592x1944@10000/300000 field:none] , où SBGGR10_1X10 est l'abréviation d'un mbus-code, la section suivante listera le mbus-code commun. Son pad0 source est lié à ( -&gt; ) pad0 de "rockchip-mipi-dphy-rx" , et son statut actuel est ENABLED . DYNAMIQUE signifie que le statut peut être changé en DISABLED. Si le même FSI ou CIF est connecté à deux capteurs en même temps, un seul d'entre eux est ENABLED, comme indiqué dans l'exemple suivant (avec suppression).

<!-- en PDF p.12; unit 57 -->

```text
[root@rk3326_64:/]# media-ctl -p -d /dev/media1
-entity 9: irs16x5c 1-003d (1 pad, 1 link)
     type V4L2 subdev subtype Sensor flags 0
     device node name /dev/v4l-subdev2
   pad0: Source
       [fmt:SBGGR12_1X12/224x1557@10000/300000 field:none]
       -> "rockchip-mipi-dphy-rx":0 [ENABLED,DYNAMIC]

-entity 10: irs16x5c 2-003d (1 pad, 1 link)
      type V4L2 subdev subtype Sensor flags 0
      device node name /dev/v4l-subdev3
   pad0: Source
       [fmt:SBGGR12_1X12/224x1557@10000/300000 field:none]
       -> "rockchip-mipi-dphy-rx":0 [DYNAMIC]
```

<!-- en PDF p.12; unit 58 -->

Dans l'exemple ci-dessus:

<!-- en PDF p.13; unit 59 -->

Les deux capteurs irs16x5c ont tous deux reçu "rockchip-mipi-dphy-rx":0, mais seule l'entité 9 est ENABLED. Vous devez changer de capteur seulement lorsque le lien entier cesse de fonctionner, c'est-à-dire : vous ne pouvez pas modifier la configuration de chaque entité dans le pipeline pendant le processus de capture.

<!-- en PDF p.13; unit 60 -->

#### 3.2.2 Capteur de commutation {#322-switch-sensor}

<!-- en PDF p.13; unit 61 -->

Si plusieurs capteurs sont connectés, vous pouvez les changer avec les commandes suivantes.

<!-- en PDF p.13; unit 62 -->

```text
# media-ctl -d /dev/media0 \
  -l '"ov5695 7-0036":0->"rockchip-sy-mipi-dphy":0[0]'
# media-ctl -d /dev/media0 \
  -l '"ov2685 7-003c":0->"rockchip-sy-mipi-dphy":0[1]'
```

<!-- en PDF p.13; unit 63 -->

Le format de commande est media-ctl -l'"nom de l'entité":pad-&gt;"nom de l'entité":pad[Status]'. L'ensemble du lien doit utiliser des guillemets uniques en raison de caractères spéciaux : &gt; [ ]. Le nom de l'entité doit utiliser des guillemets doubles car il y a des espaces entre les deux. Le statut peut être 0 ou 1 pour indiquer Active ou In-Active.

<!-- en PDF p.13; unit 64 -->

#### 3.2.3 Modifier le format et la taille de l'entité {#323-modify-the-format-and-sze-of-entity}

<!-- en PDF p.13; unit 65 -->

Premier exemple : OV5695 prend en charge la sortie de résolution multiple, il est 2592x1944 par défaut. Maintenant, changez la résolution de sortie en 1920x1080.

<!-- en PDF p.13; unit 66 -->

```text
# media-ctl -d /dev/media1 \
  --set-v4l2 '"m00_b_ov5695 2-0036":0[fmt:SBGGR10_1X10/1920x1080]'
```

<!-- en PDF p.13; unit 67 -->

Après avoir modifié la sortie de OV5695, la taille de rkisp1-isp-subdev et la culture du périphérique vidéo doivent être modifiées en conséquence. Parce que la taille de l'étape suivante ne peut pas être supérieure à la taille de l'étape précédente.

<!-- en PDF p.13; unit 68 -->

```text
# media-ctl -d /dev/media1 \
  --set-v4l2 '"rkisp1-isp-subdev":0[fmt:SBGGR10_1X10/1920x1080]'
# media-ctl -d /dev/media1 \
  --set-v4l2 '"rkisp1-isp-subdev":0[crop:(0,0)/1920x1080]'
# media-ctl -d /dev/media1 \
  --set-v4l2 '"rkisp1-isp-subdev":2[crop:(0,0)/1920x1080]'
# v4l2-ctl -d /dev/video1 \
  --set-selection=target=crop,top=0,left=0,width=1920,height=1080
```

<!-- en PDF p.13; unit 69 -->

Deuxième exemple : pour les capteurs de baier brut, rkisp1 produit le format yuv par défaut, et la fmt de rkisp1-isp-subdev est changée en fmt de capteur, de sorte que le noeud MP peut produire des images brutes.

<!-- en PDF p.13; unit 70 -->

```text
# media-ctl -d /dev/media1 \
  --set-v4l2 '"rkisp1-isp-subdev":2[fmt:SBGGR10/2592x1944]'
```

<!-- en PDF p.13; unit 71 -->

Dans l'exemple ci-dessus, il y a quelques points à noter:

<!-- en PDF p.14; unit 72 -->

Faites attention aux caractères spéciaux, vous devez utiliser des guillemets simples ou doubles. N'ajoutez pas ou ne supprimez pas d'espaces dans les guillemets. Veuillez utiliser media-ctl --help pour voir l'aide plus détaillée.

<!-- en PDF p.14; unit 73 -->

#### 3.2.4 Formats de codes mbus couramment utilisés {#324-commonly-used-mbus-code-formats}

<!-- en PDF p.14; unit 74 -->

Le code Mbus est court pour les codes Pixel de bus multimédia, qui décrit le format utilisé pour la transmission sur le bus physique, comme le format d'image transmis par capteur à l'aide de mipi dphy, ou le format transmis entre sous-modules au sein du FSI. Il est notamment nécessaire de distinguer le code Mbus de FourCC. Ce dernier se réfère au format d'image stocké dans Mémoire. Le code Mbus est défini dans include/uapi/linux/media-bus-format.h du noyau. Le tableau suivant énumère plusieurs codes Mbus couramment utilisés dans ce document.

<!-- en PDF p.14; unit 75 -->

| Macros définis dans le noyau | Abréviation de code Mubs | Tapez | Bpp | Largeur du bus | Échantillons |
| --- | --- | --- | --- | --- | --- |
| MEDIA_BUS_FMT_SBGGR8_1X8 | SBGGR8_1X8 | Bayer cru | 8 | 8 | 1 |
| MEDIA_BUS_FMT_SRGGB8_1X8 | SRGGB8_1X8 | Bayer cru | 8 | 8 | 1 |
| MEDIA_BUS_FMT_SBGGR10_1X10 | SBGGR10_1X10 | Bayer cru | 10 | 10 | 1 |
| MEDIA_BUS_FMT_SRGGB10_1X10 | SRGGB10_1X10 | Bayer cru | 10 | 10 | 1 |
| MEDIA_BUS_FMT_SBGGR12_1X12 | SBGGR12_1X12 | Bayer cru | 12 | 12 | 1 |
| MEDIA_BUS_FMT_SRGGB12_1X12 | SRGGB12_1X12 | Bayer cru | 12 | 12 | 1 |
| MEDIA_BUS_FMT_YUYV8_2X8 | YVYU8_2X8 | YUV 422 | 16 | 8 | 2 |
| MEDIA_BUS_FMT_UYUV8_2X8 | UYUV8_2X8 | YUV 422 | 16 | 8 | 2 |
| MEDIA_BUS_FMT_Y8_1X8 | Y8_1X8 | YUV GREY | 8 | 8 | 1 |
| MEDIA_BUS_FMT_RGB888_1X24 | RGB888_1X24 | RGB 888 | 24 | 24 | 1 |

<!-- en PDF p.14; unit 76 -->

Le média-ctl peut lister les codes mbus supportés.

<!-- en PDF p.14; unit 77 -->

```text
# media-ctl --known-mbus-fmts
```

<!-- en PDF p.15; unit 78 -->

#### 3.2.5 Trouver des appareils vidéo {#325-find-video-devices}

<!-- en PDF p.15; unit 79 -->

Il y a plusieurs entités dans la topologie, certaines sont des sous-appareils et d'autres des appareils vidéo. Le nœud de périphérique correspondant au premier est /dev/v4l-subdev, et le second correspond à /dev/video. Dans le cas de plusieurs appareils vidéo, les utilisateurs sont les plus préoccupés par le périphérique qui peut produire des images.

<!-- en PDF p.15; unit 80 -->

```text
# media-ctl -d /dev/media1 -e "rkisp1_selfpath"
/dev/video2
# media-ctl -d /dev/media1 -e "rkisp1_mainpath"
/dev/video1
```

<!-- en PDF p.15; unit 81 -->

Les deux commandes ci-dessus affichent le chemin de périphérique des nœuds SP et MP de RKISP1 dans le lien /dev/media1 respectivement. RKISP1 possède deux périphériques de sortie vidéo, qui peuvent tous deux produire des images. Il est similaire à RKCIF:

<!-- en PDF p.15; unit 82 -->

```text
# media-ctl -d /dev/media0 -e "stream_cif"
/dev/video0
```

<!-- en PDF p.15; unit 83 -->

La commande ci-dessus montre le chemin du périphérique vidéo RKCIF dans le lien /dev/media0. RKCIF n'a qu'un seul nœud de sortie vidéo.

<!-- en PDF p.15; unit 84 -->

```text
# v4l2-ctl -d /dev/video1 --all
```

<!-- en PDF p.15; unit 85 -->

La commande ci-dessus affiche certains paramètres principaux de /dev/video1, tels que les commandes raw, fmt, v4l2, etc.

<!-- en PDF p.15; unit 86 -->

### 3.3 Capturer des images par v4l2-ctl {#33-capture-pictures-by-v4l2-ctl}

<!-- en PDF p.15; unit 87 -->

Le fonctionnement de l'outil Media-ctl est via des dispositifs multimédias tels que /dev/medio0, et il gère le format, la taille et le lien de chaque noeud dans la topologie des médias. L'outil V4l2-ctl est pour les appareils vidéo tels que /dev/video0 et /dev/video1. Il effectue une série d'opérations telles que set_fmt, reqbuf, qbuf, dqbuf, stream_on, stream_off, etc. sur des appareils vidéo. Ce document utilise principalement v412-ctl pour collecter des données de trame, définir l'exposition, le gain, VTS, etc. v4l2_control. Il est recommandé de lire d'abord le fichier d'aide de v4l2-ctl. Le document d'aide a un contenu riche et est divisé en plusieurs parties. Ce que nous devrions faire plus attention à ce sont la diffusion et vidcap. Le résumé du fichier d'aide est le suivant :

<!-- en PDF p.15; unit 88 -->

```text
# v4l2-ctl --help
```

<!-- en PDF p.15; unit 89 -->

Pour vérifier le document d'aide complet comme suit, avec un contenu riche relativement.

<!-- en PDF p.15; unit 90 -->

```text
# v4l2-ctl --help-all
```

<!-- en PDF p.15; unit 91 -->

Pour vérifier les paramètres liés au streaming comme suit.

<!-- en PDF p.16; unit 92 -->

```text
# v4l2-ctl --help-streaming
```

<!-- en PDF p.16; unit 93 -->

Pour vérifier les paramètres liés à vidcap comme suit. Il comprend principalement get-fmt, set-fmt, etc.

<!-- en PDF p.16; unit 94 -->

```text
# v4l2-ctl --help-vidcap
```

<!-- en PDF p.16; unit 95 -->

#### 3.3.1 Capturer les cadres par v4l2-ctl {#331-capture-frames-by-v4l2-ctl}

<!-- en PDF p.16; unit 96 -->

Exemple 1: capturez une image de la sortie de données NV12 par RKCIF et enregistrez-la dans /tmp/nv12.bin avec une résolution de 640x480. Avant de sauvegarder les données, jetez les 3 premiers frames (c'est-à-dire, bien que les 3 premiers frames soient retournés dans l'espace utilisateur, ils ne sont pas enregistrés dans le fichier).

<!-- en PDF p.16; unit 97 -->

```text
# v4l2-ctl -d /dev/video0 \
  --set-fmt-video=width=640,height=480,pixelformat=NV12 \
  --stream-mmap=3 \
  --stream-skip=3 \
  --stream-to=/tmp/nv12.bin \
  --stream-count=1 \
  --stream-poll
```

<!-- en PDF p.16; unit 98 -->

Exemple 2: capturez 10 images de la sortie de données NV12 par RKISP et enregistrez-la sur /tmp/nv12.bin avec une résolution de 1920x1080.

<!-- en PDF p.16; unit 99 -->

```text
# v4l2-ctl -d /dev/video1 \
  --set-selection=target=crop,top=0,left=0,width=1920,height=1080
  --set-fmt-video=width=1920,height=1080,pixelformat=NV12 \
  --stream-mmap=3 \
  --stream-to=/tmp/nv12.bin \
  --stream-count=10 \
  --stream-poll
```

<!-- en PDF p.16; unit 100 -->

Note des paramètres : -d, spécifiez l'objet d'opération comme périphérique /dev/video0. --sélection-set, spécifiez aux images d'entrée de crop. Surtout lorsque la taille de l'étape précédente de RKISP1 change, assurez-vous que la sélection n'est pas plus grande que la taille de sortie de l'étape précédente. La courbe de RKCIF est définie par le paramètre --set-crop. --set-fmt-video, spécifie la largeur et la hauteur et pxielformat (représentés par FourCC). NV12 est le pixelformat représenté par FourCC. --stream-mmap, spécifiez le type de tampon comme mmap, c'est-à-dire un tampon physiquement continu ou iommu mappé attribué par le noyau. --stream-skip, spécifiez pour jeter (non enregistrer dans le fichier) les 3 premiers cadres. --stream-to, spécifiez le chemin de fichier pour enregistrer les données du cadre. --stream-count, spécifie le nombre de cadres capturés, excluant le nombre de déchets par --stream-skip. --stream-poll, cette option indique que v4l2-ctl utilise des IO asynchrones, c'est-à-dire qu'il faut utiliser « sélectionner » pour attendre que les données du cadre soient complètes avant dqbuf pour s'assurer que dqbuf n'est pas bloqué. Sinon, dqbuf bloquera jusqu'à ce qu'un cadre de données arrive.

<!-- en PDF p.17; unit 101 -->

#### 3.3.2 Régler les commandes comme exposition et gain {#332-set-controls-like-exposure-and-gain}

<!-- en PDF p.17; unit 102 -->

Si le pilote du capteur met en œuvre le contrôle v4l2, v4l2-ctl peut être utilisé pour définir l'exposition, le gain, etc. avant de capturer des images. RKCIF ou RKISP héritera du contrôle du sous-appareil, de sorte que vous pouvez voir le contrôle v412 du capteur via /dev/video3. Les paramètres pertinents de OV5695 sur le périphérique SDK RK3326 sont les suivants : exposition, gain, effacement, test_pattern, etc.

<!-- en PDF p.17; unit 103 -->

```text
# v4l2-ctl -d /dev/video1 -l

User Controls

    exposure 0x00980911 (int) : min=4 max=2228 step=1 default=1104 value=1104
      gain 0x00980913 (int) : min=0 max=16383 step=1 default=1024 value=1024

Image Source Controls

vertical_blanking 0x009e0901 (int) : min=1152 max=31687 step=1 default=1152 value=1152
  analogue_gain 0x009e0903 (int) : min=16 max=248 step=1 default=248 value=248

Image Processing Controls

   test_pattern 0x009f0903 (menu): min=0 max=4 default=0 value=0
```

<!-- en PDF p.17; unit 104 -->

Ces contrôles peuvent être modifiés par v4l2-ctl. Par exemple, modifier l'exposition et analogue_gain comme suit.

<!-- en PDF p.17; unit 105 -->

```text
# v4l2-ctl -d /dev/video3 --set-ctrl'exposure=1216,analogue_gain=10'
```

<!-- en PDF p.17; unit 106 -->

#### 3.3.3 Capturer des images brutes {#333-capture-raw-images}

<!-- en PDF p.17; unit 107 -->

Le nœud MP de RKISP1 peut capturer des images brutes. À l'heure actuelle, le FSI est dans l'état de dérivation et ne met pas en concordance les données. Par exemple, capturez la sortie de données Raw Bayer du capteur OV5695. Le format est SBGGR10_1X10 et la taille est 2592x1944.

<!-- en PDF p.17; unit 108 -->

```text
# media-ctl -d /dev/media0 \
  --set-v4l2 '"ov5695 7-0036":0[fmt:SBGGR10_1X10/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":0[fmt:SBGGR10_1X10/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":0[crop:(0,0)/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":2[fmt:SBGGR10_1X10/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":2[crop:(0,0)/2592x1944]'
# v4l2-ctl -d /dev/video4 \
  --set-ctrl 'exposure=1216,analogue_gain=10' \
```

<!-- en PDF p.18; unit 109 -->

```text
--set-selection=target=crop,top=0,left=0,width=2592,height=1944 \
--set-fmt-video=width=2592,height=1944,pixelformat=BG10 \
--stream-mmap=3 \
--stream-to=/tmp/mp.raw.out \
--stream-count=1 \
--stream-poll
```

<!-- en PDF p.18; unit 110 -->

Note : Media-ctl dans la ligne 4 sets isp-subdev format de sortie pour être cohérent avec le capteur. Les lignes 3 et 5 fixent la taille de la culture et du capteur comme étant la même, c'est-à-dire qu'il n'y a pas de culture. Dans la ligne 6, si l'image est trop sombre, vous pouvez ajuster l'expo ou gagner pour augmenter la luminosité en option. Et le pilote de capteur doit mettre en œuvre le contrôle v412. Dans la ligne 7 et la ligne 8, v4l2-ctl définit la sélection sans recadrage et le format de sortie pixel FourCC est BG10. Il convient de noter que bien que ISP ne traite pas les images brutes, il remplit toujours les bits bas de 10bit données avec 0 dans 16bit. Quelle que soit l'entrée du capteur 10bit ou 12bit, la couche supérieure finale est 16bit par pixel. Ajouter le symbole PGM à l'en-tête du fichier Bayer Raw, et il sera converti en images pgm qui peuvent être directement ouverts et visualisés dans Ubuntu. Ajoutez trois lignes d'en-tête PGM. Par exemple, convertir des images brutes en format pgm :

<!-- en PDF p.18; unit 111 -->

```text
# cat > /tmp/raw.pgm << EOF
P5
2592 1944
65535
EOF

# cat /tmp/mp.raw.out >> /tmp/raw.pgm
```

<!-- en PDF p.18; unit 112 -->

Note : La ligne 2, P5 est l'identificateur fixe. La ligne 3 indique la résolution des images brutes, c'est-à-dire la longueur et la largeur, séparées par un caractère d'espace. La ligne 4 indique la profondeur, 65535 est 16bit. Si elle est de 8bit, le changer en 255 en conséquence. Ligne 7, ajouter les données brutes à la fin de l'en-tête de fichier pgm. Notez qu'il n'y a que trois lignes dans l'en-tête pgm, ne pas ajouter de lignes blanches supplémentaires.

<!-- en PDF p.18; unit 113 -->

#### 3.3.4 Formats de FourCC couramment utilisés {#334-commonly-used-fourcc-formats}

<!-- en PDF p.18; unit 114 -->

FourCC est court pour quatre codes de caractères, qui utilise 4 caractères (soit 32 bits) pour nommer le format d'image. Dans Linux Kernel, la macro définition est la suivante:

<!-- en PDF p.18; unit 115 -->

```text
#define v4l2_fourcc(a,b,c,d) \
  (((__u32)(a)<<0)|((__u32)(b)<<8)|((__u32)(c)<<16)|((__u32)(d)<<24))
```

<!-- en PDF p.19; unit 116 -->

Le format défini par FourCC est le format dans lequel les images et les vidéos sont stockées dans la mémoire. Il convient de distinguer cette dernière de la mbus-code. Plusieurs formats couramment utilisés dans ce document sont énumérés ci-dessous. Pour une définition plus détaillée, veuillez vous référer à videodev2.h du code du noyau.

<!-- en PDF p.19; unit 117 -->

| Macro défini dans le noyau | Quatre |
| --- | --- |
| V4L2_PIX_FMT_NV12 | NV12 |
| V4L2_PIX_FMT_NV21 | NV21 |
| V4L2_PIX_FMT_NV16 | NV16 |
| V4L2_PIX_FMT_NV61 | NV61 |
| V4L2_PIX_FMT_NV12M | NM12 |
| V4L2_PIX_FMT_YUYV | YUYV |
| V4L2_PIX_FMT_YUV420 | YU12 |
| V4L2_PIX_FMT_SBGGR10 | BG10 |
| V4L2_PIX_FMT_SGBRG10 | GB10 |
| V4L2_PIX_FMT_SGRBG10 | BA10 |
| V4L2_PIX_FMT_SRGGB10 | RG10 |
| V4L2_PIX_FMT_GREY | GREY |

<!-- en PDF p.19; unit 118 -->

### 3.4 Affichage des images YUV par mplayer en Ubuntu {#34-display-yuv-images-by-mplayer-in-ubuntu}

<!-- en PDF p.19; unit 119 -->

Certaines commandes de la section précédente capturent les données du cadre et les sauvegardent sous forme de fichier, qui peut être analysé par mplayer dans l'environnement Ubuntu. Le mplayer peut être installé via apt comme suit.

<!-- en PDF p.19; unit 120 -->

```text
# sudo apt-get install mplayer
```

<!-- en PDF p.19; unit 121 -->

Jouez à des images NV12 de 640x480 comme suit.

<!-- en PDF p.19; unit 122 -->

```text
# W=640; H=480; mplayer /tmp/nv12.bin -loop 0 -demuxer rawvideo -fps 30 \
  -rawvideo w=${W}:h=${H}:size=$((${W}*${H}*3/2)):format=NV12
```

<!-- en PDF p.19; unit 123 -->

Jouez à des images YUYV de 640x480, comme suit.

<!-- en PDF p.19; unit 124 -->

```text
# W=640; H=480; mplayer /tmp/yuyv.bin -loop 0 -demuxer rawvideo -fps 30 \
  -rawvideo w=${W}:h=${H}:size=$((${W}*${H}*2)):format=YUY2
```

<!-- en PDF p.19; unit 125 -->

Dans l'exemple ci-dessus : W et H sont des variables, spécifiez la largeur et la hauteur pour faciliter la référence ultérieure.

<!-- en PDF p.20; unit 126 -->

fps spécifie le taux de lecture. Si fps est 1, alors un cadre sera joué en 1 seconde. size se réfère à la taille de chaque cadre. format se réfère au format, mplayer -rawvideo format=help peut afficher tous les formats supportés. Dans Windows, des outils tels que 7yuv peuvent être utilisés pour analyser des images.

<!-- en PDF p.20; unit 127 -->

### 3.5 Utilisation de GStreamer {#35-gstreamer-usage}

<!-- en PDF p.20; unit 128 -->

Dans les SDK Linux publiés par Rockchip, vous pouvez utiliser GStreamer pour prévisualiser les images et l'encodage de l'appareil photo. Le plugin v4l2src peut être utilisé pour obtenir des images à partir d'un périphérique vidéo. Par défaut, rkisp_3A_server va également commencer à tunner, de sorte que des images avec une luminosité et une couleur normales peuvent être obtenues.

<!-- en PDF p.20; unit 129 -->

#### 3.5.1 Affichage des images avec GStreamer {#351-display-images-with-gstreamer}

<!-- en PDF p.20; unit 130 -->

La commande suivante affichera les images de la caméra à l'écran.

<!-- en PDF p.20; unit 131 -->

```text
# export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib/gstreamer-1.0
# export XDG_RUNTIME_DIR=/tmp/.xdg
# gst-launch-1.0 v4l2src device=/dev/video1 ! \
  video/x-raw,format=NV12,width=2592,height=1944,framerate=30/1 ! kmssink
```

<!-- en PDF p.20; unit 132 -->

#### 3.5.2 Encodage de vidéos et d'images avec GStreamer {#352-videos-and-images-encoding-with-gstreamer}

<!-- en PDF p.20; unit 133 -->

Les SDK Linux ont également un codage matériel. Les commandes suivantes peuvent encoder et enregistrer le flux de données de la caméra dans un fichier.

<!-- en PDF p.20; unit 134 -->

```text
# gst-launch-1.0 v4l2src device=/dev/video1 num-buffers=100 ! \
  video/x-raw,format=NV12,width=1920,height=1088,framerate=30/1 ! \
  videoconvert ! mpph264enc ! h264parse ! mp4mux ! \
  filesink location=/tmp/h264.mp4
```

<!-- en PDF p.20; unit 135 -->

```text
# gst-launch-1.0 -v v4l2src device=/dev/video1 num-buffers=10 ! \
  video/x-raw,format=NV12,width=1920,height=1080 ! mppjpegenc ! \
  multifilesink location=/tmp/test%05d.jpg
```

<!-- en PDF p.20; unit 136 -->

Note: mppjpegenc et mpph264enc encoder sont encodage matériel fourni par le plugin rockchipmpp. L'encodeur mpp a besoin d'une hauteur avec 16 alignement, donc le noyau doit inclure ce patch: fea937b015e7 media: rockchip: isp1/cif: set height alignement to 16 in queue_setup .

<!-- en PDF p.21; unit 137 -->

### 3.6 Débogue des tableaux sans écran {#36-boards-debugging-without-screen}

<!-- en PDF p.21; unit 138 -->

Les SDK Linux Rockchip fournissent librkuvc.so, par cette interface, les cartes peuvent être utilisées comme une caméra uvc et se connecter à un PC via un câble USB OTG. Dans le chapitre du développement de la demande, des codes d'exemple sont donnés à titre de référence.

<!-- en PDF p.21; unit 139 -->

### 3.7 Allumez le commutateur de débogage {#37-turn-on-debugging-switch}

<!-- en PDF p.21; unit 140 -->

Les deux pilotes RKISP1 ou RKCIF contiennent des logs v4l2_dbg() qui peuvent être activés par des commandes, comme suit.

<!-- en PDF p.21; unit 141 -->

```text
# echo 1 > /sys/module/video_rkcif/parameters/debug
```

<!-- en PDF p.21; unit 142 -->

Ou

<!-- en PDF p.21; unit 143 -->

```text
# echo 1 > /sys/module/video_rkisp1/parameters/debug
```

<!-- en PDF p.21; unit 144 -->

En outre, VB2 et V4L2 ont également des commutateurs de débogage. Ouvrir le journal de VB2 comme suit.

<!-- en PDF p.21; unit 145 -->

```text
# echo 7 > /sys/module/videobuf2_core/parameters/debug
```

<!-- en PDF p.21; unit 146 -->

Le journal VB2 comprend principalement la rotation du tampon, comme les changements de statut de reqbuf, qbuf, dqbuf et buffer. Il est à noter que le commutateur de module vb2 est un commutateur général, et d'autres journaux connexes qui utilisent vb2 (comme VPU/ISP, etc.) vont également activer la sortie. Ouvrez le journal de v4l2, comme l'appel ioctl. La commande suivante va ouvrir tous les journaux liés à v4l2.

<!-- en PDF p.21; unit 147 -->

```text
# echo 0x1f > /sys/class/video4linux/video0/dev_debug
```

<!-- en PDF p.21; unit 148 -->

Vous pouvez également ouvrir seulement une petite partie de log. La macro de noyau suivante définit quel journal sera activé par chaque bit. Il suffit d'allumer le morceau correspondant au journal requis. Ces macros sont définies dans le fichier d'en-tête du noyau include/media/v4l2-ioctl.h .

<!-- en PDF p.21; unit 149 -->

```text
/* Just log the ioctl name + error code */
#define V4L2_DEV_DEBUG_IOCTL     0x01
/* Log the ioctl name arguments + error code */
#define V4L2_DEV_DEBUG_IOCTL_ARG   0x02
/* Log the file operations open, release, mmap and get_unmapped_area */
#define V4L2_DEV_DEBUG_FOP      0x04
/* Log the read and write file operations and the VIDIOC_(D)QBUF ioctls */
#define V4L2_DEV_DEBUG_STREAMING   0x08
/* Log poll() */
#define V4L2_DEV_DEBUG_POLL      0x10
```

<!-- en PDF p.22; unit 150 -->

## 4. 3A Méthode d'intégration {#4-3a-integration-method}

<!-- en PDF p.22; unit 151 -->

Le contenu de cette section ne s'applique qu'à RKISP1. RKCIF est sans fonction ISP et ne nécessite pas de 3A. Pour soutenir la 3A, plusieurs façons ont été ajoutées dans la version précédente pour la soutenir, comme : Fournir le lien du programme d'application de la bibliothèque librkisp.so. Ecrivez des plug-ins rkisp, rkv4l2src gstreamer pour prendre en charge GStreamer. Cependant, les moyens ci-dessus sont gênants pour les applications et ne s'adapte pas efficacement aux programmes existants, tels que VLC et Chrome navigateurs. Après l'ajout du pilote RKISP1 v0.1.5 et de la version camera_engine_rkisp v2.2.0, le processus rkisp_3A_server a été ajouté, ce qui déclenchera et terminera automatiquement le tunning 3A. De cette façon, l'application n'a plus besoin de la bibliothèque 3A librkisp.so, mais est uniquement responsable du flux de données. Le plug-in v4l2src de GStreamer peut être utilisé directement, des outils open source comme vlc peuvent également être utilisés directement et des images 3A normales peuvent être obtenues.

<!-- en PDF p.22; unit 152 -->

### 4.1 rkisp_3A_server {#41-rkisp_3a_server}

<!-- en PDF p.22; unit 153 -->

Y compris le pilote RKISP1 de Kernel, camera_engine_rkisp et les scripts de démarrage associés. Si vous avez mis à jour le dernier SDK Linux Rockchip, 3A est déjà intégré par défaut, y compris les trois parties principales suivantes : La version du pilote de RKISP1 est v0.1.5 ou versions ultérieures. Le numéro de version est défini dans : kernel/drivers/media/platform/rockchip/isp1/version.h Le paquet camera_engine_rkisp est mis à jour en v2.2.0 ou plus tard. Le chemin est en externe/camera_engine_rkisp . Le chemin du script de construction et du script auto-démarrage camera_engine_rkisp sont dans: buildroot/package/rockchip/camera_engine_rkisp Le fichier construit par camera_engine_rkisp est le suivant:

<!-- en PDF p.22; unit 154 -->

```text
/usr/bin/rkisp_3A_server
/usr/lib/librkisp.so
/usr/lib/librkisp_api.so
/usr/lib/rkisp/
      ├── ae
      │ └── librkisp_aec.so
      ├── af
      │ └── librkisp_af.so
      └── awb
        └── librkisp_awb.so
/etc/iqfiles/
/etc/init.d/S40rkisp_3A
```

<!-- en PDF p.22; unit 155 -->

Remarque :

<!-- en PDF p.23; unit 156 -->

rkisp_3A_server, est un fichier exécutable, responsable de la surveillance et du démarrage de 3A tunning selon les besoins librkisp.so, qui implémente l'interface principale de 3A, et appelle les bibliothèques de liens aec, af, awb respectivement. Ce dernier n'est pas le répertoire iqfiles open source, stockant les paramètres iq et les fichiers xml des capteurs S40rkisp_3A est le script de démarrage de rkisp_3A_server afin qu'il puisse être démarré avec boot Sauf en cas de démarrage différent, l'autre logique du système Debian fournie par Rockchip est la même que les SDK Linux.

<!-- en PDF p.23; unit 157 -->

### 4.2 Activer le journal rkisp_3A_server {#42-enable-rkisp_3a_server-log}

<!-- en PDF p.23; unit 158 -->

Activer le journal en déclarant des variables d'environnement, par exemple, ouvrir le journal AEC comme suit :

<!-- en PDF p.23; unit 159 -->

```text
# export persist_camera_engine_log=0x40
```

<!-- en PDF p.23; unit 160 -->

Ajoutez la ligne ci-dessus à /etc/init.d/S40rkisp_3A, le journal sera enregistré dans /var/log/messages. S'il y a beaucoup de journaux, le fichier de messages sera divisé en plusieurs fichiers, tels que /var/log/messages.0 et /var/log/messages.1. Lorsque les utilisateurs emballent les journaux, n'oubliez pas de les emballer.

<!-- en PDF p.23; unit 161 -->

```text
# tar zcvf /tmp/camera-log.tar.gz /var/log/messages*
```

<!-- en PDF p.23; unit 162 -->

Les journaux peuvent être ouverts selon les modules comme suit,

<!-- en PDF p.23; unit 163 -->

```text
bits: 31-28 27-24 23-20 19-16 15-12 11-8 7-4 3-0
module: [u]  [u]  [xcore] [ISP] [AF] [AWB] [AEC] [NO]
   *[u] means unused now.
each module log has following ascending levels:
   0: error
   1: warning
   2: info
   3: verbose
   4: debug
   5: low1
   6-7: unused, now the same as debug
```

<!-- en PDF p.23; unit 164 -->

Attention particulière : si les utilisateurs doivent démarrer rkisp_3A_server dans le terminal et ouvrir le journal, il est recommandé de rediriger les journaux vers un fichier, car les journaux sont trop grands, ils ne peuvent pas être directement imprimés sur un périphérique lent (comme un port série, sortie par défaut du shell).

<!-- en PDF p.23; unit 165 -->

```text
# /etc/init.d/S40rkisp_3A stop
# export persist_camera_engine_log=0x40
# /usr/bin/rkisp_3A_server --mmedia=/dev/media0 > /tmp/log 2>&1
```

<!-- en PDF p.23; unit 166 -->

Comme indiqué ci-dessus, d'abord le service stop, définissez les variables d'environnement, puis exécutez manuellement la commande pour démarrer rkisp_3A_server, et redirigez les journaux vers /tmp/log file.

<!-- en PDF p.24; unit 167 -->

![Chiffre technique source · EN PDF p.24](/docs/rockchip-linux44-camera/assets/en-p024-vector-01.webp)

### 4.3 Fonction d'accélération de chargement XML {#43-xml-loading-acceleration-function}

<!-- en PDF p.24; unit 168 -->

Pour certains produits qui doivent démarrer et afficher les images plus rapidement, nous fournissons l'accélération de chargement xml. En ouvrant la macro définition

<!-- en PDF p.24; unit 169 -->

```text
# make menuconfig

│ │ --- Rockchip BSP packages                    │ │
│ │ [*] Rockchip Camera Engine for linux               │ │
│ │ [*] Rockchip Camera Engine 3A service run in booting       │ │
│ │   Specify a directory to store xml speed up bin (disabled) ---> │ │
│ │ ()  Rockchip Camera Engine IQ xml file             │ │
```

<!-- en PDF p.24; unit 170 -->

Selon si rootfs est enregistrable, sélectionnez l'option Spécifier un répertoire pour stocker xml accélérer la bin .

<!-- en PDF p.24; unit 171 -->

```text
│ │       (X) disabled             │ │
│ │       ( ) /etc/iqfiles-db          │ │
│ │       ( ) /userdata/iqfiles-db        │ │
```

<!-- en PDF p.24; unit 172 -->

Si rootfs est lu seulement, vous ne pouvez choisir /userdata/iqfiles-db . Cette option spécifie un répertoire pour stocker la bin xml, et le système de fichiers où il est situé doit être enregistrable.

<!-- en PDF p.24; unit 173 -->

### 4.4 Séquence d'exécution de rkisp_3A_server {#44-execution-sequence-of-rkisp_3a_server}

<!-- en PDF p.24; unit 174 -->

Le schéma suivant montre le diagramme de séquence de rkisp_3A_server.

<!-- en PDF p.24; unit 175 -->

userspace_app kernel_rkisp1_driver rkisp_3A_server 3A_Tunning_Thread commence à capturer des images

<!-- en PDF p.24; unit 176 -->

Transposition des séquences : démarrage de la capture → RAW nécessite 3A → démarrage du fil d'accord → démarrage du fil → message/timeout reprend la capture ; sortie continue de l'image et réglage ; fin de la capture → sortie → fin de la mise en accord → fin de la mise en accord → fin de la capture du message/timeout.

<!-- en PDF p.24; unit 177 -->

Prêt à quitter le thread de tuning Sortie Tunning a terminé Recevoir le message de tuning thread ou timeout, terminer la capture des images

<!-- en PDF p.24; unit 178 -->

userspace_app kernel_rkisp1_driver rkisp_3A_server 3A_Tunning_Thread

<!-- en PDF p.25; unit 179 -->

## 5. Développement des applications {#5-applications-development}

<!-- en PDF p.25; unit 180 -->

En plus de capturer et de prévisualiser directement les images via v4l2-ctl, GStreamer, VLC, etc., les utilisateurs peuvent également écrire des programmes basés sur l'interface V4L2 pour capturer les images et les traiter. Les applications peuvent également lier la bibliothèque librkisp.so en soi pour obtenir des informations d'image plus riches, comme : Contrôler manuellement le temps d'exposition et le gain. Régler le poids d'exposition et le dosage ponctuel pour une certaine zone. Obtenir des statistiques de luminosité, comme la luminosité moyenne de chaque zone, l'histogramme de l'image entière. Contrôlez le maximum de fps et gagnez pour améliorer la qualité de l'image. Toutes les fonctions ci-dessus peuvent être obtenues après que les applications sont liées à librkisp.so. Par conséquent, le processus rkisp_3A_server doit être arrêté en premier, et l'initialisation et le démarrage 3A sont complétés par des applications.

<!-- en PDF p.25; unit 181 -->

```text
# /etc/init.d/S40rkisp_3A stop
```

<!-- en PDF p.25; unit 182 -->

Ou supprimer directement S40rkisp_3A.

<!-- en PDF p.25; unit 183 -->

```text
# rm /etc/init.d/S40rkisp_3A
```

<!-- en PDF p.25; unit 184 -->

### 5.1 Utilisation de l'interface librkisp_api.so {#51-librkisp_apiso-interface-usage}

<!-- en PDF p.25; unit 185 -->

Afin de l'utiliser plus rapidement, camera_engine_rkisp fournit l'interface rkisp_api, qui est intégrée dans librkisp_api.so et peut être appelée directement. Il peut également être utilisé comme référence. Sa déclaration API principale est dans le fichier d'en-tête rkisp_api.h. Le premier exemple, ouvrez et obtenez une image 1920x1080.

<!-- en PDF p.25; unit 186 -->

```text
int test_capture_mmap_quick()
{
  const struct rkisp_api_ctx *ctx;
  const struct rkisp_api_buf *buf;
  int count = 10;

  ctx = rkisp_open_device("/dev/video1", 0);
  if (ctx == NULL)
   return -1;

  rkisp_set_fmt(ctx, 1920, 1080, ctx->fcc);

  if (rkisp_start_capture(ctx))
   return -1;

  do {
   buf = rkisp_get_frame(ctx, 0);
```

<!-- en PDF p.26; unit 187 -->

```text
   /* Deal with the buffer */

   rkisp_put_frame(ctx, buf);
  } while (count--);

  rkisp_stop_capture(ctx);
  rkisp_close_device(ctx);

  return 0;
}
```

<!-- en PDF p.26; unit 188 -->

Dans le code ci-dessus, rkisp_3A_server doit encore être utilisé pour le tunning 3A. Si les applications veulent obtenir plus d'informations liées à 3A, il suffit de modifier le paramètre quand ouvert:

<!-- en PDF p.26; unit 189 -->

```text
ctx = rkisp_open_device("/dev/video1", 1);
```

<!-- en PDF p.26; unit 190 -->

Le buf obtenu contiendra plus d'informations statistiques. Le deuxième exemple, modifier la résolution du capteur, par exemple, modifier la résolution de sortie par défaut de ov5695 à 1920x1080.

<!-- en PDF p.26; unit 191 -->

```text
const struct rkisp_api_ctx *ctx;

ctx = rkisp_open_device("/dev/video1", 0);
if (ctx == NULL)
  return -1;
rkisp_set_sensor_fmt(ctx, 1920, 1080, MEDIA_BUS_FMT_SBGGR10_1X10);
```

<!-- en PDF p.26; unit 192 -->

### 5.2 Partager la mémoire par tampon DMA {#52-share-memory-by-dma-buffer}

<!-- en PDF p.26; unit 193 -->

Partager Buffer entre plusieurs modules peut réduire la copie mémoire et améliorer l'efficacité. DMA Buffer est une méthode détaillée. DMA Buffer peut partager la mémoire entre caméra, RGA (module de traitement d'image), DRM (affichage) et MPP (codage). Par défaut, rkisp_api utilise mmap pour attribuer la mémoire du noyau. Il peut exporter la mémoire vers l'espace utilisateur et l'utiliser comme tampon DMA pour d'autres modules. Inversement, il peut également accepter les tampons DMA d'autres modules et écrire directement à la cible Buffer lorsque Kernel collecte des cadres de données, afin d'éviter une copie. Le premier exemple, utilisez MMAP pour exporter DMA Buffer vers d'autres modules.

<!-- en PDF p.26; unit 194 -->

```text
const struct rkisp_api_ctx *ctx;
const struct rkisp_api_buf *buf;

ctx = rkisp_open_device("/dev/video1", 0);
if (ctx == NULL || rkisp_start_capture(ctx))
  return -1;

rkisp_get_frame(ctx, 0);
printf("size: %d, dmabuf fd: %d\n", buf->size, buf->fd);
```

<!-- en PDF p.27; unit 195 -->

Dans l'exemple ci-dessus, buf-&gt;fd est le descripteur de tampon DMA, qui peut être utilisé directement par d'autres modules. Mais vous devez faire attention à cela : Avant que le tampon ne soit utilisé, rkisp_put_frame() ne peut pas être appelé. Après avoir utilisé le tampon, n'oubliez pas d'appeler rkisp_put_frame(). Le deuxième exemple : en utilisant DMA Buffer d'autres modules, les données de la caméra collectées par le noyau sont directement remplies dans la cible Buffer.

<!-- en PDF p.27; unit 196 -->

```text
int test_capture_ext_dmabuf()
{
  ctx = rkisp_open_device("/dev/video1", 0);
  if (ctx == NULL)
   return -1;

  for (i = 0, ret = 0; i < buf_count; i++) {
   if (drmGetBuffer(dev.drm_fd, width, height, FORMAT, &buf[i]))
     goto out;
   dmabuf_fd[i] = buf[i].dmabuf_fd;
  }
  rkisp_set_fmt(ctx, width, height, ctx->fcc);
  rkisp_set_buf(ctx, buf_count, dmabuf_fd, buf[0].size);

  if (rkisp_start_capture(ctx))
   goto out;

  buf = rkisp_get_frame(ctx, 0);
  printf("The ext buf fd is: %d\n", buf->fd);
  rkisp_put_frame(ctx, buf);

  rkisp_stop_capture(ctx);

out:
  while (--i >= 0)
   drmPutBuffer(dev.drm_fd, &buf[i]);

  rkisp_close_device(ctx);
}
```

<!-- en PDF p.27; unit 197 -->

Dans l'exemple ci-dessus, rkisp_set_buf() donne directement DRM DMA Buffer à la caméra pour utilisation, et Buffer est alloué par l'interface drm. Ici, nous introduisons principalement l'utilisation de l'interface rkisp_api. Les fonctions telles que drmGetBuffer() et drmPutBuffer() ne seront pas listées dans les détails.

<!-- en PDF p.27; unit 198 -->

### 5.3 Poids d'exposition de la zone définie {#53-set-area-exposure-weight}

<!-- en PDF p.27; unit 199 -->

Dans certains cas particuliers, l'exposition globale par défaut ne peut pas obtenir le meilleur effet. Les utilisateurs peuvent changer la zone clé de mesure et augmenter la valeur de poids de cette zone pour obtenir la meilleure luminosité de la zone. Bien sûr, d'autres zones peuvent être surexposées ou sombres à ce moment. Par exemple, les deux cas suivants : Reconnaissance faciale sous rétroéclairage. Lorsqu'il n'y a pas de HDR, le rétroéclairage rend la surface du visage plus sombre et n'est pas une reconnaissance bénéfique; à ce moment-là, après la détection de la surface du visage, le poids de la zone peut être augmenté pour rendre le visage plus clair.

<!-- en PDF p.28; unit 200 -->

Le balayeur reconnaît les objets au sol. À ce moment, la partie inférieure de l'image est concernée par l'application, et en raison de la différence de réflexion de l'objet, la luminosité des parties supérieure et inférieure est souvent différente; à ce moment, le poids de mesure de la partie inférieure de l'image peut être augmenté. Par exemple, appelez l'interface de réglage du poids :

<!-- en PDF p.28; unit 201 -->

```text
unsigned char weights[] = {
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
};
rkisp_set_expo_weights(ctx, weights, 81);
```

<!-- en PDF p.28; unit 202 -->

Dans l'exemple ci-dessus, un tableau 9x9 est défini, et la plage de valeurs de chaque élément est [1, 31] correspondant à 81 régions de l'image. Plus la valeur est grande, plus le poids de la région est important.

<!-- en PDF p.28; unit 203 -->

### 5.4 Simuler à une caméra UVC par librkuvc.so {#54-simulate-to-an-uvc-camera-by-librkuvcso}

<!-- en PDF p.28; unit 204 -->

Les SDK Linux Rockchip intègrent la bibliothèque librkuvc.so, dont le code source est situé dans externe/uvc_app . Après avoir obtenu des images de caméra, il peut être compressé et transmis au PC via librkuvc.so. Par exemple, appelez librkuvc.so :

<!-- en PDF p.28; unit 205 -->

```text
#include "uvc_control.h"
#include "uvc_video.h"

int test_uvc_mmap()
{
  const struct rkisp_api_ctx *ctx;
  const struct rkisp_api_buf *buf;
  uint32_t flags = 0;
  int extra_cnt = 0;

  ctx = rkisp_open_device("/dev/video1", 0);

  if (ctx == NULL)
   return -1;

  if (rkisp_set_fmt(ctx, 640, 480, V4L2_PIX_FMT_NV12))
   return -1;

  if (rkisp_start_capture(ctx))
   return -1;
```

<!-- en PDF p.29; unit 206 -->

```text
  flags = UVC_CONTROL_LOOP_ONCE;
  uvc_control_run(flags);

  do {
   buf = rkisp_get_frame(ctx, 0);
   extra_cnt++;
   uvc_read_camera_buffer(buf->buf, buf->fd, buf->size, &extra_cnt, sizeof(extra_cnt));

   rkisp_put_frame(ctx, buf);
  } while (1);

  uvc_control_join(flags);

  rkisp_stop_capture(ctx);
  rkisp_close_device(ctx);

  return 0;
}
```

<!-- en PDF p.29; unit 207 -->

Dans l'exemple ci-dessus, la mémoire est attribuée par le pilote de caméra et le tampon DMA est donné à l'encodage UVC.

<!-- en PDF p.29; unit 208 -->

```text
# GCC=buildroot/output/rockchip_rk3326_64/host/bin/aarch64-buildroot-linux-gnu-gcc
# SYSROOT=buildroot/output/rockchip_rk3326_64/staging
# ENGINE=external/camera_engine_rkisp
# $GCC --sysroot=$SYSROOT camera_uvc.c \
   -L$ENGINE/build/lib/ -lrkisp -lrkisp_api \
   -L $SYSROOT/usr/lib/ -lrkuvc \
   -I $SYSROOT/usr/include/uvc/ \
   -I./ \
   -o camera_uvc
```

<!-- en PDF p.29; unit 209 -->

Configurez et copiez camera_uvc dans le répertoire /usr/bin, et appelez-le sur le tableau de développement comme suit:

<!-- en PDF p.29; unit 210 -->

```text
# /usr/bin/uvc_MJPEG.sh
# /usr/bin/camera_uvc
```

<!-- en PDF p.29; unit 211 -->

Quelques points à noter : uvc_MJPEG.sh n'a besoin d'être initialisé qu'une fois le démarrage. Support des résolutions de 640x480, 1280x720, 1920x1080, 2560x1440, veuillez vérifier /usr/bin/uvc_MJPEG.sh pour les mises à jour. Exigences matérielles : l'encodage mpp exige que la hauteur du tampon soit alignée à 16, sinon le dépassement de l'accès à la mémoire se produira.

<!-- en PDF p.30; unit 212 -->

## 6. Introduction du pilote RKISP1 {#6-rkisp1-driver-introduction}

<!-- en PDF p.30; unit 213 -->

Le code de pilote de RKISP1 est situé dans le répertoire des pilotes/media/platform/rockchip/isp1. Il est principalement basé sur v4l2 / cadre multimédia pour mettre en œuvre la configuration matérielle, interrompre le traitement, la rotation du tampon de commande, sous-device de contrôle (comme mipi dphy et capteur) puissance sur et hors fonctions. Voici une brève introduction au contenu de chaque fichier du pilote :

<!-- en PDF p.30; unit 214 -->

```text
# tree drivers/media/platform/rockchip/isp1/
drivers/media/platform/rockchip/isp1/
├── capture.c  #Contains the configuration of mp/sp and vb2, frame interrupt processing
├── dev.c   #Include probe, sensor registration, clock, pipeline, iommu
├── isp_params.c #3A Related parameter settings
├── isp_stats.c #3A related statistics
├── regs.c   #register related read and write operations
├── rkisp1.c  #corresponding to rkisp-isp-sd entity, including receiving data from mipi/dvp and crop
function
```

<!-- en PDF p.30; unit 215 -->

Le code de Mipi Dphy est situé dans drivers/phy/rockchip/phy-rockchip-mipi-rx.c . C'est aussi un sous-appareil v4l2. Les nœuds de la figure ci-dessous sont les diagrammes de connexion que les utilisateurs rencontrent souvent pendant le développement et l'utilisation, du capteur à la sortie ISP.

<!-- en PDF p.31; unit 216 -->

![Chiffre technique source · EN PDF p.31](/docs/rockchip-linux44-camera/assets/en-p031-vector-01.webp)

Application Espace utilisateur

<!-- en PDF p.31; unit 217 -->

MP: Path Principal Video Device SP: Auto-path Video Device Interface mémoire Interface mémoire

<!-- en PDF p.31; unit 218 -->

MpOutResize SpOutResize

<!-- en PDF p.31; unit 219 -->

Voie principale dans la culture auto-piste dans la culture

<!-- en PDF p.31; unit 220 -->

Découpe du sous-appareil d'ISP

<!-- en PDF p.31; unit 221 -->

ISP en culture

<!-- en PDF p.31; unit 222 -->

DVP Capteur MIPI DPHY

<!-- en PDF p.31; unit 223 -->

Capteur MIPI A Capteur MIPI B

<!-- en PDF p.31; unit 224 -->

Comme indiqué ci-dessus, RKISP1 possède les caractéristiques suivantes : Il peut être adapté à l'interface MIPI ou DVP, MIPI DPHY est nécessaire lors de la connexion au capteur MIPI. Plusieurs capteurs peuvent être connectés, mais un seul est actif en même temps. Une fois qu'une image est entrée dans le FSI, elle peut être divisée en deux sorties de MP et SP. Après que MP et SP sont traités sur la même image brute, les deux canaux peuvent être produits simultanément. MP signifie Main Path. il peut afficher des images en pleine résolution, jusqu'à 4416x3312. MP peut afficher des images yuv ou brutes, et seul MP peut produire des images brutes.

<!-- en PDF p.32; unit 225 -->

SP représente le Sentier de l'auto. Prend en charge jusqu'à 1920x1080 résolution. SP peut afficher des images yuv ou rgb, mais pas des images brutes. MP et SP ont des fonctions de crop et de redimensionnement, qui ne se touchent pas. La comparaison des fonctions de sortie MP et SP est la suivante :

<!-- en PDF p.32; unit 226 -->

| Dispositif de sortie | Résolution maximale | Format pris en charge | Culture/rédimensionnement |
| --- | --- | --- | --- |
| SP | 1920x1080 | YUV, RGB | Assistance |
| MP | 4416x3312 | YUV, RAW | Assistance |

<!-- en PDF p.32; unit 227 -->

RKISP1 possède également d'autres nœuds tels que les params d'entrée rkisp1, les statistiques rkisp1 qui sont spécialement utilisés pour le tunning 3A; rkisp1_rawpath et rkisp1_dmapath sont utilisés dans des cas particuliers, et généralement ne seront pas utilisés pendant le développement de l'application.

<!-- en PDF p.32; unit 228 -->

### 6.1 Configuration du tableau de Rkisp1 dts {#61-rkisp1-dts-board-configuration}

<!-- en PDF p.32; unit 229 -->

Lorsque les SDKs Linux RK sont libérés, si la puce prend en charge ISP, le noeud rkisp1 a été défini dans son dtsi, comme le nœud isp dans rk3288-rkisp1.dtsi, et les nœuds rkisp1_0 et rkisp1_1 dans rk3399.dtsi. Le tableau suivant décrit les renseignements fournis par les FSI pour chaque puce.

<!-- en PDF p.32; unit 230 -->

| Puce | Noeud DTS | DPHIE MIPI | IOMMU |
| --- | --- | --- | --- |
| RK3399 | rkisp1_0 | mipi_dphy_rx0 | isp0_mmu |
| RK3399 | rkisp1_1 | mipi_dphy_tx1rx1 | isp1_mmu |
| RK3288 | Les données sont disponibles sur le site internet de l'Agence. | mipi_phy_rx0 ou mipi_phy_tx1rx1 | isp_mmu |
| PX30/RK3326 | Les données sont disponibles sur le site internet de l'Agence. | mipi_dphy_rx0 | isp_mmu |
| RK1808 | Les données sont disponibles sur le site internet de l'Agence. | mipi_dphy_rx | isp_mmu |

<!-- en PDF p.32; unit 231 -->

Dans le tableau ci-dessus : RK3399 a deux îlots correspondant respectivement à dphy et mmu différents RK3288 n'a qu'un seul îlot, mais le matériel dphy peut choisir rx0 ou tx1rx1 Lors de la configuration du plan de bord, vous devez uniquement activer séparément les nœuds correspondants et établir une relation de liaison distante. Veuillez vous référer à la configuration existante du noyau, comme : arch/arm64/boot/dts/rockchip/rk3326-evb-lp3-v10-linux.dts , Capteur d'activation, mipi_dphy_rx0, rkisp1, isp_mmu respectivement, et le nœud associé de point distant. Il est particulièrement important de noter que pour les capteurs MIPI, le capteur de paramètres de la voie de données et mipi_dphy_rx0 doivent être configurés correctement avec la même valeur.

<!-- en PDF p.33; unit 232 -->

## 7. Introduction du pilote RKCIF {#7-rkcif-driver-introduction}

<!-- en PDF p.33; unit 233 -->

TODO.

## Différences de code source {#source-code-differences}

Le texte principal suit sa source linguistique; RU/DE suit la norme EN. Différents fragments de code de l'autre source sont conservés ci-dessous, y compris les différences de commentaires/différences de distribution. Ce sont des exemples indépendants, pas un script exécutable combiné ; les paramètres source n'ont pas été écrasés silencieusement.

**CN PDF p.6 · 13**

```text
static int __ov5695_power_on(struct ov5695 *ov5695)
{
  int ret;
  u32 delay_us;
  struct device *dev = &ov5695->client->dev;

  ret = clk_set_rate(ov5695->xvclk, OV5695_XVCLK_FREQ);

  if (clk_get_rate(ov5695->xvclk) != OV5695_XVCLK_FREQ)
   dev_warn(dev, "xvclk mismatched, modes are based on 24MHz\n");
  ret = clk_prepare_enable(ov5695->xvclk);

  if (!IS_ERR(ov5695->reset_gpio))
   gpiod_set_value_cansleep(ov5695->reset_gpio, 1);

  ret = regulator_bulk_enable(OV5695_NUM_SUPPLIES, ov5695->supplies);

  if (!IS_ERR(ov5695->reset_gpio))
   gpiod_set_value_cansleep(ov5695->reset_gpio, 0);

  if (!IS_ERR(ov5695->pwdn_gpio))
   gpiod_set_value_cansleep(ov5695->pwdn_gpio, 1);

  /* 8192 cycles prior to first SCCB transaction */
  delay_us = ov5695_cal_delay(8192);
  usleep_range(delay_us, delay_us * 2);

  return 0;
}
```

**CN PDF p.8 · 28**

```text
ov5695: ov5695@36 {
  compatible = "ovti,ov5695";
  reg = <0x36>;

  clocks = <&cru SCLK_CIF_OUT>;
  clock-names = "xvclk";

  avdd-supply = <&vcc2v8_dvp>;
  dovdd-supply = <&vcc1v8_dvp>;
  dvdd-supply = <&vdd1v5_dvp>;

  /*reset-gpios = <&gpio2 14 GPIO_ACTIVE_HIGH>;*/
  pwdn-gpios = <&gpio2 14 GPIO_ACTIVE_HIGH>;

  rockchip,camera-module-index = <0>;
  rockchip,camera-module-facing = "back";
  rockchip,camera-module-name = "TongJu";
  rockchip,camera-module-lens-name = "CHT842-MD";

  port {
   ucam_out: endpoint {
     remote-endpoint = <&mipi_in_ucam>;
```

**CN PDF p.9 · 29**

```text
     data-lanes = <1 2>;
   };
  };
};
```

**CN PDF p.10 · 45**

```text
# grep -rn LIBV4L_UTILS -- buildroot/configs/rockchip/camera.config
BR2_PACKAGE_LIBV4L_UTILS=y
```

**CN PDF p.11 · 56**

```text
[root@rk3326_64:/]# media-ctl -p -d /dev/media1
- entity 9: irs16x5c 1-003d (1 pad, 1 link)
     type V4L2 subdev subtype Sensor flags 0
     device node name /dev/v4l-subdev2
   pad0: Source
       [fmt:SBGGR12_1X12/224x1557@10000/300000 field:none]
       -> "rockchip-mipi-dphy-rx":0 [ENABLED,DYNAMIC]

- entity 10: irs16x5c 2-003d (1 pad, 1 link)
      type V4L2 subdev subtype Sensor flags 0
      device node name /dev/v4l-subdev3
   pad0: Source
       [fmt:SBGGR12_1X12/224x1557@10000/300000 field:none]
       -> "rockchip-mipi-dphy-rx":0 [DYNAMIC]
```

**CN PDF p.16 · 103**

```text
# v4l2-ctl -d /dev/video3 --set-ctrl 'exposure=1216,analogue_gain=10'
```

**CN PDF p.16 · 106**

```text
# media-ctl -d /dev/media0 \
  --set-v4l2 '"ov5695 7-0036":0[fmt:SBGGR10_1X10/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":0[fmt:SBGGR10_1X10/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":0[crop:(0,0)/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":2[fmt:SBGGR10_1X10/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":2[crop:(0,0)/2592x1944]'
# v4l2-ctl -d /dev/video4 \
  --set-ctrl 'exposure=1216,analogue_gain=10' \
  --set-selection=target=crop,top=0,left=0,width=2592,height=1944 \
  --set-fmt-video=width=2592,height=1944,pixelformat=BG10 \
  --stream-mmap=3 \
  --stream-to=/tmp/mp.raw.out \
  --stream-count=1 \
  --stream-poll
```

**CN PDF p.24 · 182**

```text
int test_capture_mmap_quick()
{
  const struct rkisp_api_ctx *ctx;
  const struct rkisp_api_buf *buf;
  int count = 10;

  ctx = rkisp_open_device("/dev/video1", 0);
  if (ctx == NULL)
   return -1;

  rkisp_set_fmt(ctx, 1920, 1080, ctx->fcc);

  if (rkisp_start_capture(ctx))
   return -1;

  do {
   buf = rkisp_get_frame(ctx, 0);

   /* Deal with the buffer */

   rkisp_put_frame(ctx, buf);
  } while (count--);

  rkisp_stop_capture(ctx);
  rkisp_close_device(ctx);

  return 0;
}
```

**CN PDF p.25 · 191**

```text
int test_capture_ext_dmabuf()
{
  ctx = rkisp_open_device("/dev/video1", 0);
  if (ctx == NULL)
   return -1;

  for (i = 0, ret = 0; i < buf_count; i++) {
   if (drmGetBuffer(dev.drm_fd, width, height, FORMAT, &buf[i]))
     goto out;
   dmabuf_fd[i] = buf[i].dmabuf_fd;
  }
  rkisp_set_fmt(ctx, width, height, ctx->fcc);
  rkisp_set_buf(ctx, buf_count, dmabuf_fd, buf[0].size);

  if (rkisp_start_capture(ctx))
   goto out;

  buf = rkisp_get_frame(ctx, 0);
  printf("The ext buf fd is: %d\n", buf->fd);
  rkisp_put_frame(ctx, buf);

  rkisp_stop_capture(ctx);

out:
  while (--i >= 0)
   drmPutBuffer(dev.drm_fd, &buf[i]);
```

**CN PDF p.26 · 192**

```text
  rkisp_close_device(ctx);
}
```

**CN PDF p.26 · 200**

```text
#include "uvc_control.h"
#include "uvc_video.h"

int test_uvc_mmap()
{
  const struct rkisp_api_ctx *ctx;
  const struct rkisp_api_buf *buf;
```

**CN PDF p.27 · 201**

```text
  uint32_t flags = 0;
  int extra_cnt = 0;

  ctx = rkisp_open_device("/dev/video1", 0);

  if (ctx == NULL)
   return -1;

  if (rkisp_set_fmt(ctx, 640, 480, V4L2_PIX_FMT_NV12))
   return -1;

  if (rkisp_start_capture(ctx))
   return -1;

  flags = UVC_CONTROL_LOOP_ONCE;
  uvc_control_run(flags);

  do {
   buf = rkisp_get_frame(ctx, 0);
   extra_cnt++;
   uvc_read_camera_buffer(buf->buf, buf->fd, buf->size, &extra_cnt, sizeof(extra_cnt));

   rkisp_put_frame(ctx, buf);
  } while (1);

  uvc_control_join(flags);

  rkisp_stop_capture(ctx);
  rkisp_close_device(ctx);

  return 0;
}
```

**CN PDF p.28 · 210**

```text
# tree drivers/media/platform/rockchip/isp1/
drivers/media/platform/rockchip/isp1/
├── capture.c  #包含 mp/sp 的配置及 vb2,帧中断处理
├── dev.c   #包含 probe、Sensor注册、clock、pipeline、iommu
├── isp_params.c #3A 相关参数设置
├── isp_stats.c #3A 相关统计
├── regs.c   #寄存器相关的读写操作
├── rkisp1.c  #对应 rkisp-isp-sd entity，包含从mipi/dvp接收数据及crop功能
```

{% endraw %}
