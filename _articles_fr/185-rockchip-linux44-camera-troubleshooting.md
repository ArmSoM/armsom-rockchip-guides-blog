---
title: Rockchip Linux 4.4 Dépannage de l'appareil photo
description: Rockchip Linux 4.4 Dépannage de l'appareil photo · V1.0.1
excerpt: Rockchip Linux 4.4 Dépannage de l'appareil photo
translation_key: 185-rockchip-linux44-camera-troubleshooting
slug: 185-rockchip-linux44-camera-troubleshooting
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



Référence de la plateforme: fournisseur V1.0.1, RK3xxx; Linux 4.4+. Les pilotes de caméras, l'intégration des capteurs, la capture et le débogage sont traités dans les chapitres techniques complets ci-dessous. Les combinaisons spécifiques ArmSoM board/BSP/SDK/kernel sont non vérifiées : plans de vérification, interfaces, puissance/heures, pilotes et fichiers IQ. Les exemples et les mesures sont des documents de fournisseurs, et non des tests ArmSoM; aucune commande matérielle n'a été exécutée. ZH utilise des chiffres originaux chinois; EN/RU/DE utiliser des originaux anglais.



[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)



<!-- en PDF p.5; unit 0 -->

## 1. Indique si le capteur est allumé {#1-whether-the-sensor-is-lighted-up}

<!-- en PDF p.5; unit 1 -->

### 1.1 ID du capteur ne peut pas être reconnu, communication I2C {#11-sensor-id-cannot-be-recognized-i2c-communication}

<!-- en PDF p.5; unit 2 -->

Fails

<!-- en PDF p.5; unit 3 -->

Si l'identifiant du capteur n'est pas reconnu, il n'a rien à voir avec le RKISP ou le RKCIF, mais la séquence de puissance du capteur ne répond pas aux exigences. Veuillez vérifier les éléments suivants dans les commandes:

<!-- en PDF p.5; unit 4 -->

1. L'identifiant d'esclave i2c 7 bits du capteur est-il correct ? Est-ce écrit en 8 bits par erreur ?

<!-- en PDF p.5; unit 5 -->

2. Si le 24M mclk a une sortie et si l'amplitude de tension est correcte?

<!-- en PDF p.5; unit 6 -->

3. Si la séquence de puissance du capteur répond aux exigences, y compris avdd, dovdd, dvdd, d'alimentation en panne, de remise à zéro, etc.

<!-- en PDF p.5; unit 7 -->

#### 1.1.1 Qu'est-ce que l'adresse 7 bits {#111-what-is-7-bits-address}

<!-- en PDF p.5; unit 8 -->

Le moins significatif (LSB) des 8 bits représente R/W, et le plus haut 7bits est i2c esclave id nous avons besoin.

<!-- en PDF p.5; unit 9 -->

#### 1.1.2 L'alimentation électrique 24M mclk et vdd ne peut être détectée après {#112-the-24m-mclk-and-vdd-power-supply-cannot-be-detected-after}

<!-- en PDF p.5; unit 10 -->

Puissance

<!-- en PDF p.5; unit 11 -->

Dans la mise en œuvre du pilote de capteur, mclk et puissance sont généralement activés seulement lorsque nécessaire, de sorte que mclk et puissance sont désactivés par défaut après le démarrage. Lors du débogage, vous pouvez commenter l'implémentation de la fonction power_off() dans le pilote, de sorte qu'il ne sera pas éteint et est pratique pour la mesure.

<!-- en PDF p.5; unit 12 -->

#### 1.1.3 La mclk de 24M ne peut toujours pas être détectée {#113-the-24m-mclk-still-cannot-be-detected}

<!-- en PDF p.5; unit 13 -->

Lors de l'utilisation d'un oscilloscope, vérifiez si la bande passante de l'oscilloscope est suffisante. Une bande passante d'au moins 48M est recommandée.

<!-- en PDF p.5; unit 14 -->

1. Lorsque le capteur n'ouvre pas correctement mclk, veuillez vous référer à l'opération de mclk dans drivers/media/i2c/ov5695.c .

<!-- en PDF p.5; unit 15 -->

2. Lorsque le gpio est occupé par d'autres modules, il y aura quelques conseils dans le log du noyau. Vous pouvez également utiliser la commande io pour vérifier si le réglage du registre pin-ctrl est correct.

<!-- en PDF p.6; unit 16 -->

#### 1.1.4 Il y a une mclk, mais l'amplitude de tension est mauvaise et différente {#114-there-is-a-mclk-but-the-voltage-amplitude-is-wrong-and-different}

<!-- en PDF p.6; unit 17 -->

du domaine de puissance réel

<!-- en PDF p.6; unit 18 -->

Ceci est dû à une mauvaise configuration des domaines. En général, la tension des io-domaines est de 1,8v ou

<!-- en PDF p.6; unit 19 -->

3.3v, selon votre schéma. Vérifiez le schéma et modifiez les io-domaines en conséquence, comme:

<!-- en PDF p.6; unit 20 -->

```text
&io_domains {
    status = "okay";

    vccio1-supply = <&vcc1v8_soc>;
    vccio2-supply = <&vccio_sd>;
    vccio3-supply = <&vcc1v8_dvp>;
    vccio4-supply = <&vcc_3v0>;
    vccio5-supply = <&vcc_3v0>;
};
```

<!-- en PDF p.6; unit 21 -->

Dans l'exemple ci-dessus, le port io de vccio3 est alimenté par vcc1v8_dvp, et son domaine de puissance est

<!-- en PDF p.6; unit 22 -->

1.8v, donc la mclk détectée devrait également être 1.8v. Pendant le processus de démarrage, io_domains peut être initialisé plus tard que le capteur. Lorsque la lecture de l'id du capteur échoue, essayez de réessayer plusieurs fois, comme suit:

<!-- en PDF p.6; unit 23 -->

```text
diff --git a/drivers/media/i2c/ov7251.c b/drivers/media/i2c/ov7251.c
index e0c608f..7842812 100644
--- a/drivers/media/i2c/ov7251.c
+++ b/drivers/media/i2c/ov7251.c
@@ -961,7 +961,8 @@ static int ov7251_check_sensor_id(struct ov7251 *ov7251,
                              OV7251_REG_VALUE_16BIT, &id);
        if (id != CHIP_ID) {
                dev_err(dev, "Unexpected sensor id(%06x), ret(%d)\n", id, ret);
-               return -ENODEV;
+               return -EPROBE_DEFER;
        }
```

<!-- en PDF p.6; unit 24 -->

Si io_domains n'a pas été initialisé lorsque le capteur est initialisé, io_domains utilisera la valeur par défaut. Si la valeur par défaut est différente du domaine de puissance matérielle réel, la tension de mclk ne correspond pas aux attentes. Le retour de -EPROBE_DEFER permettra à ce moment-là au capteur d'essayer à nouveau la sonde dans le processus de démarrage ultérieur.

<!-- en PDF p.6; unit 25 -->

#### 1.1.5 Vérifier si la séquence de capteur est en marche {#115-check-whether-the-power-on-sequence-of-sensor-meets-the}

<!-- en PDF p.6; unit 26 -->

Exigences

<!-- en PDF p.6; unit 27 -->

La fiche technique d'un capteur décrit généralement en détail la séquence de puissance et les exigences d'intervalle de chaque alimentation. Vérifiez si elle satisfait aux exigences par un oscilloscope. Il n'existe pas de procédure de séquence chronologique pour l'alimentation en courant vdd de certains capteurs, tels que ov5695, qui peuvent utiliser regulator_bulk pour gérer l'alimentation électrique de son pilote; mais certains capteurs ont des exigences séquentielles, comme ov2685.c , qui utilise plusieurs régulateurs pour contrôler séparément dans le pilote. avdd_regulator , dovdd_regulator - Oui. Veuillez choisir en conséquence.

<!-- en PDF p.7; unit 28 -->

### 1.2 Quelles sont les valeurs par défaut de exp_def , hts_def , et {#12-what-are-the-default-values-of-exp_def--hts_def--and}

<!-- en PDF p.7; unit 29 -->

vts_def dans le pilote de capteur

<!-- en PDF p.7; unit 30 -->

Si vous avez les coordonnées du fournisseur de capteurs, veuillez les contacter pour obtenir. Sinon, veuillez trouver le registre correspondant dans la fiche technique et trouver la valeur configurée lors de l'initialisation à partir de la liste des registres. Prenez ov2685.c comme exemple:

<!-- en PDF p.7; unit 31 -->

```text
#define OV2685_REG_VTS                  0x380e

...

        {0x380e, 0x05},
        {0x380f, 0x0e},

...

                .vts_def = 0x050e,
```

<!-- en PDF p.7; unit 32 -->

Les registres 0x380e et 0x380f sont des vts correspondants. La valeur configurée pendant l'initialisation est 0x050e, puis vts_def est 0x050e. Les valeurs par défaut sont utilisées pour les exp et hts et peuvent être trouvées directement dans la fiche technique. Si vous n'aimez pas l'application pour ajuster l'exposition et la vitesse de l'image, exp, hts, vts ne sont pas nécessaires. Généralement, un capteur au format RAW nécessite ces trois paramètres.

<!-- en PDF p.7; unit 33 -->

### 1.3 Ce qui devrait être les valeurs link_freq et pixel_rate {#13-what-should-be-link_freq-and-pixel_rate-values}

<!-- en PDF p.7; unit 34 -->

Le link_freq se réfère à la fréquence réelle de MIPI clk. Notez que ce n'est pas 24M mclk, mais MIPI dn/dp clk. Vérifiez d'abord auprès du fournisseur ou trouvez si la fiche technique a des paramètres pertinents. En général, la valeur réelle de link_freq ne sera pas inférieure au résultat du calcul de la formule suivante avec unité est (Hz)

<!-- en PDF p.7; unit 35 -->

```text
width * height * fps * bits_per_pixel / lanes / 2
```

<!-- en PDF p.7; unit 36 -->

Si vous ne connaissez vraiment pas la valeur réelle de link_freq , vous pouvez mesurer par un oscilloscope. Le pixel_rate se réfère au nombre de pixels transmis par seconde. Après la détermination de link_freq, on peut utiliser la formule suivante pour calculer :

<!-- en PDF p.7; unit 37 -->

```text
link_freq * 2 * lanes / bits_per_pixel
```

<!-- en PDF p.7; unit 38 -->

### 1.4 Comment s'assurer qu'un capteur est allumé {#14-how-to-make-sure-a-sensor-is-lighted-up}

<!-- en PDF p.7; unit 39 -->

Premièrement, l'identifiant du capteur peut être reconnu, c'est-à-dire qu'il ne devrait pas y avoir d'anomalies dans la lecture et l'écriture de i2c. Pour l'instant, les informations détaillées du capteur telles que le nom et la résolution devraient pouvoir être vérifiées par media-ctl -p -d /dev/media0 .

<!-- en PDF p.8; unit 40 -->

Deuxièmement, lorsque le calque supérieur capture des images, MIPI doit être capable de produire des données sans signaler les erreurs MIPI/ISP, et le calque d'application peut recevoir des images.

<!-- en PDF p.8; unit 41 -->

### 1.5 Liste des capteurs AVL {#15-sensor-avl-list}

<!-- en PDF p.8; unit 42 -->

Le capteur RGB AVL est situé à https://redmine.rockchip.com.cn/projects/rockchip_camera_module_ support_list/camera. Les informations détaillées des modules de capteurs sont présentées dans la liste de support. Si c'est un autre capteur non RGB, comme le capteur YUV, vous pouvez directement trouver le répertoire drivers/media/i2c/ du code source du noyau. Les pilotes ont tous été mis au point par Rockchip.

<!-- en PDF p.8; unit 43 -->

## 2. IGP/ISP Anormal {#2-mipiisp-abnormal}

<!-- en PDF p.8; unit 44 -->

Au début du tunning des capteurs, les problèmes suivants se sont peut-être rencontrés fréquemment:

<!-- en PDF p.8; unit 45 -->

1. Aucune donnée de cadre n'est reçue et aucune erreur n'est signalée par ISP/MIPI

<!-- en PDF p.8; unit 46 -->

2. Continuer à imprimer le journal des erreurs MIPI

<!-- en PDF p.8; unit 47 -->

3. Rapports du FSI PIC_SIZE_ERROR

<!-- en PDF p.8; unit 48 -->

4. Erreurs MIPI occasionnellement

<!-- en PDF p.8; unit 49 -->

5. MIPI continue de signaler des erreurs jusqu'à ce qu'il s'écrase

<!-- en PDF p.8; unit 50 -->

### 2.1 Quels paramètres doivent être définis dans le MIPI {#21-what-parameters-need-to-be-set-in-mipi}

<!-- en PDF p.8; unit 51 -->

Il y a 4 paramètres à régler dans la communication MIPI entre le capteur et le FSI, veuillez confirmer l'exactitude des 4 paramètres MIPI.

<!-- en PDF p.8; unit 52 -->

1. Résolution de sortie du capteur

<!-- en PDF p.8; unit 53 -->

2. La sortie de format d'image du capteur est YUV ou RGB RAW, 8 bits, 10 bits ou 12 bits

<!-- en PDF p.8; unit 54 -->

3. La sortie ink_freq du MIPI du capteur

<!-- en PDF p.8; unit 55 -->

4. S'il y a plusieurs voies MIPI dans le capteur, assurez-vous qu'elles sont configurées correctement en dts

<!-- en PDF p.8; unit 56 -->

### 2.2 Aucune donnée de cadre n'est reçue et aucune erreur n'est signalée {#22-no-frame-data-is-received-and-no-error-is-reported}

<!-- en PDF p.8; unit 57 -->

de la FSI/MIPI

<!-- en PDF p.8; unit 58 -->

1. Confirmez s'il y a des erreurs concernant MIPI dans le log du noyau. Par exemple, vérifiez s'il y a des erreurs par dmesg \ . grep MIPI .

<!-- en PDF p.8; unit 59 -->

2. Confirmez s'il y a une erreur de lecture et d'écriture dans le log du noyau. Si le capteur ne configure pas les registres, il peut ne pas être initialisé correctement et permettre la sortie.

<!-- en PDF p.8; unit 60 -->

3. Mesurer s'il y a des sorties d'information de clk et de lignes de données de MIPI. Sinon, il est recommandé d'analyser l'initialisation et le matériel des capteurs.

<!-- en PDF p.9; unit 61 -->

4. Il y a une sortie de signal MIPI dans la mesure, mais aucune erreur n'est signalée et aucune donnée ne peut être reçue : Veuillez vérifier conformément à la Section 2.1 Quels paramètres doivent être définis dans le MIPI à nouveau Veuillez confirmer qu'il n'y a pas d'erreur dans la communication I2C, et la liste d'initialisation du registre du capteur a été écrite au capteur Dans le pilote du capteur, le dernier pour activer la sortie MIPI est s_stream() . Assurez-vous qu'avant cette fonction, en particulier s_power() , il n'y a pas de sortie de signal MIPI. La raison est le contrôleur MIPI n'est pas réellement prêt à recevoir des données avant s_stream() . Si les données sont sorties avant s_stream() , elles peuvent entraîner la perte du signal SOT en-tête du protocole MIPI. Changer la voie d'horloge du côté du capteur de caméra de continuer le mode à aucun continue.

<!-- en PDF p.9; unit 62 -->

### 2.3 Erreur de MIPI {#23-mipi-error}

<!-- en PDF p.9; unit 63 -->

#### 2.3.1 Tableau détaillé des messages d'erreur MIPI {#231-the-detailed-mipi-error-message-table}

<!-- en PDF p.9; unit 64 -->

Pour RK3288/RK3399/RK3368, la table des messages d'erreur est la suivante:

<!-- en PDF p.9; unit 65 -->

| Erreur bit (Bit) | Abréviation | Descriptif |
| --- | --- | --- |
| 25 | ADD_DATA_OVFLW | données supplémentaires sur le débordement de fifo |
| 24 | FRAME_END | Un cadre est reçu normalement, pas une erreur |
| 23 | ERR_CS | erreur de somme de contrôle |
| 22 | ERR_ECC1 | Erreur ecc 1-bit |
| 21 | ERR_ECC2 | Erreur ecc 2 bits |
| 20 | ERR_PROTOCOL | démarrage du paquet détecté dans le paquet courant |
| 19:16 | ERR_CONTROL | Erreur de contrôle d'interface PPI, un bit par voie |
| 15:12 | ERR_EOT_SYNC | Synchronisation MIPI EOT(Fin de Transmission), un bit par voie |
| 11:8 | ERR_SOT_SYNC | Synchronisation MIPI SOT(Démarrage de la transmission), un bit par voie |
| 7:4 | ERR_SOT | MIPI SOT(Démarrage de la transmission), un bit par voie |
| 3:0 | SYNC_FIFO_OVFLW | synchronisation fifo débordement est survenu, un bit par voie |

<!-- en PDF p.9; unit 66 -->

Pour RK3326/PX30/RK1808, les trois tables de messages d'erreur sont les suivantes:

<!-- en PDF p.10; unit 67 -->

| Erreur de ERR1 Bit (Bit) | Abréviation | Descriptif |
| --- | --- | --- |
| 28 | ERR_ECC | ERREUR DE LA CCE |
| 27:24 | ERR_CRC | ERREUR DU CRC |
| 23:20 | ERR_FRAME_DATA | La transmission de la trame est complète, mais au moins une erreur CRC est incluse |
| 19:16 | ERR_F_SEQ | Le numéro de cadre n'est pas continu ne répond pas aux attentes |
| 15:12 | ERR_F_BNDRY | Le début et la fin de la trame ne correspondent pas |
| 11:8 | ERR_SOT_SYNC | Erreur de synchronisation MIPI PHY SOT(Démarrage de la transmission) |
| 7:4 | ERR_EOT_SYNC | Erreur de synchronisation MIPI PHY EOT(Fin de Transmission) |

<!-- en PDF p.10; unit 68 -->

| Erreur ERR2 Bit(Bit) | Abréviation | Descriptif |
| --- | --- | --- |
| 19:16 | ERR_CONTROL |  |
| 15:12 | ERR_ID |  |
| 11:8 | ERR_ECC_CORRECTED |  |
| 7:4 | ERR_SOTHS | Erreur de PHY SOTHS |
| 3:0 | ERR_ESC | Erreur de l'ESC PHY |

<!-- en PDF p.10; unit 69 -->

Veuillez lire les chapitres suivants pour l'analyse des problèmes fréquemment rencontrés.

<!-- en PDF p.10; unit 70 -->

#### 2.3.2 Comment faire face aux erreurs SOT/SOT_SYNC {#232-how-to-deal-with-sotsot_sync-errors}

<!-- en PDF p.10; unit 71 -->

Le signal SOT doit être conforme à MIPI_D-PHY_Specification. Si vous avez besoin d'une analyse approfondie, veuillez rechercher les documents pdf directement depuis Internet et il est suggéré de se concentrer sur les points suivants:

<!-- en PDF p.10; unit 72 -->

1. Transmission de données à grande vitesse

<!-- en PDF p.10; unit 73 -->

2. Séquence de début de la transmission

<!-- en PDF p.10; unit 74 -->

3. Déclenchement de la transmission des données du SH

<!-- en PDF p.10; unit 75 -->

4. Transmission de l'horloge haute vitesse

<!-- en PDF p.10; unit 76 -->

5. Paramètres de l'opération globale de synchronisation Mais, généralement, si le capteur a été réglé sur d'autres plateformes, il y aura peu de possibilité de ne pas se conformer au protocole MIPI. Il est recommandé aux clients:

<!-- en PDF p.10; unit 77 -->

1. Veuillez d'abord confirmer au fournisseur de capteurs si le capteur a effectivement transmis avec succès des données sur l'interface MIPI

<!-- en PDF p.10; unit 78 -->

2. Reconfirmer si link_freq est correct. Comme la touche Ths dans la séquence SOT doit être configurée correctement au niveau du côté récepteur MIPI, link_freq est si important.

<!-- en PDF p.11; unit 79 -->

3. Si plusieurs voies sont utilisées, voir si le fournisseur de capteurs peut le modifier en 1 voie pour la transmission.

<!-- en PDF p.11; unit 80 -->

#### 2.3.3 Comment traiter les erreurs CRC/CheckSum(CS), ECC/ECC1/ECC2 {#233-how-to-deal-with-crcchecksumcs-eccecc1ecc2-errors}

<!-- en PDF p.11; unit 81 -->

Lorsque l'erreur ECC et la vérification CS se sont produites, les données étaient incomplètes pendant la transmission. Il est proposé que :

<!-- en PDF p.11; unit 82 -->

1. Vérifier d'abord les signaux matériels

<!-- en PDF p.11; unit 83 -->

2. Si plusieurs voies sont utilisées, vérifiez si le fournisseur de capteurs peut le modifier en 1 voie pour la transmission. Comme plusieurs voies ne sont pas bien synchronisées, des erreurs de CEC peuvent également se produire.

<!-- en PDF p.11; unit 84 -->

#### 2.3.4 Comment faire face aux erreurs ERR_PROTOCOL/ERR_F_BNDRY {#234-how-to-deal-with-err_protocolerr_f_bndry-errors}

<!-- en PDF p.11; unit 85 -->

Cette erreur indique que l'EOT/SOT attendu n'a pas été reçu. Et SOT et EOT devraient apparaître par paires. Il est recommandé de vérifier la forme d'onde.

<!-- en PDF p.11; unit 86 -->

#### 2.3.5 Recevoir les images Normalement, mais les erreurs MIPI apparaissent occasionnellement {#235-receive-frames-normally-but-mipi-errors-appear-occasionally}

<!-- en PDF p.11; unit 87 -->

Si c'est une erreur MIPI, veuillez vous référer à la description d'erreur ci-dessus. Il est recommandé d'analyser les erreurs liées au signal à partir du matériel. En particulier, si l'erreur MIPI se produit seulement au début de la capture d'images, il est possible qu'il y ait une sortie de signal MIPI pendant la mise en marche du capteur, mais elle ne se conforme pas au protocole, de sorte que l'erreur est signalée. Dans ce cas, vous pouvez essayer de modifier comme suit:

<!-- en PDF p.11; unit 88 -->

1. Mettre l'initialisation du registre complet du capteur dans s_power() . Comme le récepteur MIPI n'a pas encore commencé à recevoir des données, toutes les données seront ignorées.

<!-- en PDF p.11; unit 89 -->

2. À la fin de la fonction s_power(), désactiver la sortie du capteur, en d'autres termes, appeler stop_stream()

<!-- en PDF p.11; unit 90 -->

3. Dans start_stream() et stop_stream() , la sortie de MIPI est activée ou désactivée uniquement.

<!-- en PDF p.11; unit 91 -->

#### 2.3.6 Signaler de nombreuses erreurs de MIPI ou même des crashs {#236-report-many-mipi-errors-or-even-crashes}

<!-- en PDF p.11; unit 92 -->

Il peut s'agir d'une situation pire mentionnée à la section 2.3.5 Recevoir les images Normalement, mais les erreurs MIPI apparaissent occasionnellement. La raison en est que le signal MIPI ne satisfait pas à l'exigence, et certaines erreurs au côté de la réception MIPI sont des interruptions de tension, ce qui entraîne une tempête d'interruption et éventuellement des accidents. Vous pouvez essayer de vérifier si elle prendra effet conformément à la section 2.3.5 Recevoir les images Normalement, mais les erreurs MIPI apparaissent occasionnellement.

<!-- en PDF p.12; unit 93 -->

#### 2.3.7 Comment traiter avec ISP PIC_SIZE_ERROR {#237-how-to-deal-with-isp-pic_size_error}

<!-- en PDF p.12; unit 94 -->

L'erreur de taille d'image est une erreur de niveau du ISP, ce qui indique que le nombre prévu de lignes et de colonnes n'a pas été reçu. Donc vérifiez la taille de résolution de tous les niveaux. Si le niveau précédent (c'est-à-dire MIPI) a signalé une erreur, l'erreur MIPI doit être résolue en premier. Veuillez vérifier les éléments suivants :

<!-- en PDF p.12; unit 95 -->

1. La fréquence de DDR est-elle trop petite? Cette erreur peut également se produire lorsque la fréquence de DDR est trop basse et que la vitesse de réponse est insuffisante. Essayez de fixer la fréquence DDR à la plus haute fréquence pour voir si elle va mal : performance d'écho &gt; /sys/class/devfreq/dmc/governor

<!-- en PDF p.12; unit 96 -->

2. Dans l'ensemble du lien FSI, est-il possible que la résolution de cette dernière étape soit plus grande que celle de l'étape précédente. Vous pouvez utiliser media-ctl -p -d /dev/media0 pour vérifier la topologie.La résolution doit satisfaire Sensor == MIPI_DPHY &gt;= isp_sd entrée &gt;= sortie isp_sd. Si vous ne l'avez pas modifié manuellement, il devrait répondre à cette condition par défaut.

<!-- en PDF p.12; unit 97 -->

3. La résolution de sortie du capteur est-elle correcte ? Essayez de forcer la résolution à être plus petite dans le code du pilote. Par exemple, la résolution par défaut dans ov7251.c est 640x480:

<!-- en PDF p.12; unit 98 -->

```text
static const struct ov7251_mode supported_modes[] = {
        {
                .width = 640,
                .height = 480,
```

<!-- en PDF p.12; unit 99 -->

Changer la largeur et la hauteur pour être plus petite, comme 320x240, la configuration du registre n'a pas besoin d'être modifiée, afin de confirmer si la taille de configuration du capteur dépassera la taille réelle de sortie.

<!-- en PDF p.12; unit 100 -->

```text
static const struct ov7251_mode supported_modes[] = {
        {
                .width = 320,
                .height = 240,
```

<!-- en PDF p.12; unit 101 -->

## 3. À propos de Capturer des Images {#3-about-capturing-images}

<!-- en PDF p.12; unit 102 -->

Ce chapitre va introduire des problèmes communs liés à la capture d'images.

<!-- en PDF p.12; unit 103 -->

### 3.1 Les moyens de capturer des images {#31-ways-to-capture-pictures}

<!-- en PDF p.12; unit 104 -->

Les pilotes RKISP et RKCIF supportent l'interface v4l2, vous pouvez utiliser les moyens suivants pour capturer des images :

<!-- en PDF p.12; unit 105 -->

1. Utilisez l'outil v4l2-ctl du paquet v4l-utils pour capturer des images. Dans le processus de réglage, il est d'abord recommandé d'utiliser cet outil pour vérifier si les images peuvent être sorties avec succès.Les images v4l2-ctl capturent et les sauvegardent en tant que fichier, mais il ne peut pas analyser les images et les afficher. Si vous avez besoin d'analyse, mplayer peut être utilisé dans Ubuntu/Debian, et 7yuv, etc.

<!-- en PDF p.13; unit 106 -->

Pour les instructions détaillées des outils v4l2-ctl et mplayer, veuillez vous référer à "Rockchip_Developer_Guide_Linux_Camera_CN.pdf".Le v4l2-ctl est également livré avec le document --help v4l2-ctl détaillé.

<!-- en PDF p.13; unit 107 -->

2. Le SDK Linux fourni par RK contient l'application qcamera.Ouvrez l'application caméra directement sur le bureau, sélectionnez l'appareil vidéo et prévisualiser.L'application est une démo basée sur Qt, pour référence seulement. Dans les projets clients, il est recommandé de développer des applications par vous-même.

<!-- en PDF p.13; unit 108 -->

3. Utilisez le plugin v4l2src de gstreamer pour obtenir des images de /dev/video et les afficher à l'écran. Le SDK Linux fourni par RK contiendra quelques scripts sous le répertoire /rockchip_test/camera/, veuillez vous référer à lui en premier. Note: RK a fourni plusieurs versions de plugins gstreamer isp, tels que rkisp, rkv4l2src, qui ne sont plus pris en charge. Veuillez utiliser le plugin v4l2src qui est livré avec gstreamer directement. Il y a deux raisons principales : 3A ne doit plus être ajusté en rkisp ou rkv4l2src. Veuillez vous référer au chapitre 4 A propos de 3A pour plus de détails L'interface v4l2 conduite par rkisp est plus standardisée

<!-- en PDF p.13; unit 109 -->

4. Les outils open source tels que vlc sont utilisés dans le système Debian Après avoir installé vlc via apt, vous pouvez utiliser la commande suivante pour afficher l'image de la caméra à l'écran :

<!-- en PDF p.13; unit 110 -->

```text
vlc v4l2:///dev/video1:width=640:height=480
```

<!-- en PDF p.13; unit 111 -->

Notez que la permission du groupe d'utilisateurs vidéo ou de l'utilisateur super root est requise.

<!-- en PDF p.13; unit 112 -->

### 3.2 La couleur de l'image capturée est incorrecte, et la {#32-the-color-of-the-captured-image-is-wrong-and-the}

<!-- en PDF p.13; unit 113 -->

La luminosité est évidemment plus sombre ou plus légère

<!-- en PDF p.13; unit 114 -->

Selon les types de capteurs:

<!-- en PDF p.13; unit 115 -->

1. Si le capteur est la sortie de RAW RGB, comme RGGB, BGGR, etc. Il faut que 3A fonctionne normalement. Veuillez consulter le chapitre 4 Vers 3A. Lorsque 3A tourne normalement, veuillez vérifier à nouveau si le format utilisé pour l'analyse/affichage des images est correct et si le composant uv est inversé.

<!-- en PDF p.13; unit 116 -->

2. Si le capteur est en sortie yuv, ou RGB comme RGB565, RGB888, à ce moment-là ISP est en état de contournement, Si la couleur est incorrecte, veuillez confirmer si le format de sortie du capteur est mal configuré et si le composant uv est inversé. Lorsque vous avez confirmé qu'ils sont corrects, il est recommandé de contacter le fournisseur de capteur Si la luminosité est manifestement erronée, veuillez contacter le fournisseur de capteur

<!-- en PDF p.14; unit 117 -->

### 3.3 Qu'est-ce que la topologie des FSI et comment utiliser les médias-ctl {#33-what-is-isp-topology-and-how-to-use-media-ctl}

<!-- en PDF p.14; unit 118 -->

Commande

<!-- en PDF p.14; unit 119 -->

RKISP ou RKCIF peuvent être connectés à plusieurs capteurs, multiplexage de partage du temps; en même temps, RKISP a également une fonction de coupe à plusieurs niveaux. Par conséquent, chaque noeud est connecté par topologie, et les paramètres peuvent être configurés séparément par media-ctl. Concernant l'utilisation de media-ctl, il y a une description plus complète dans le document "Rockchip_Developer_Guide_Linux_Camera_CN.pdf".

<!-- en PDF p.14; unit 120 -->

#### 3.3.1 Comment un ISP se connecte-t-il à plusieurs capteurs {#331-how-does-one-isp-connect-to-multiple-sensors}

<!-- en PDF p.14; unit 121 -->

Plusieurs capteurs peuvent être connectés, mais seulement le multiplexage du partage du temps. En configurant dts, après avoir relié plusieurs capteurs à MIPI DPHY, les capteurs peuvent être commutés par media-ctl.

<!-- en PDF p.14; unit 122 -->

### 3.4 Si les images RAW capturées sont exactement les mêmes que {#34-whether-captured-raw-images-are-exactly-the-same-as}

<!-- en PDF p.14; unit 123 -->

les images originales

<!-- en PDF p.14; unit 124 -->

Lorsque les images RAW du capteur de capture ISP (comme RGGB, BGGR) en mode dérivation, un alignement 8bit est nécessaire, et si ce n'est pas 8bit, le bit bas sera rempli avec 0, c'est-à-dire s'il s'agit d'images originales 8bit, 16bit, les images capturées par l'application sont l'original, et non remplies S'il s'agit d'images originales 10bit, 12bit, le bit bas de chaque pixel sera rempli de 0 à 16bit Seul le périphérique vidéo correspondant à MP peut produire des images RAW, SP ne peut pas supporter la sortie d'image RAW.

<!-- en PDF p.14; unit 125 -->

### 3.5 Comment les FSI produisent-ils deux canaux (MP, SP) {#35-how-does-isp-output-two-channels-mp-sp}

<!-- en PDF p.14; unit 126 -->

Simultanément

<!-- en PDF p.14; unit 127 -->

RKISP a deux sorties : SP et MP, c'est-à-dire une image du capteur, SP et MP peut couper et modifier le format de l'image séparément, et la sortie en même temps. Pour les capacités de traitement vidéo détaillées de SP et MP, veuillez consulter "Rockchip_Developer_Guide_Linux_Camera_CN.pdf". Seulement quand SP et MP sortent tous les deux RGB ou YUV, ils peuvent sortir en même temps. Si MP affiche des images RAW, alors il n'y aura pas de sortie de SP

<!-- en PDF p.14; unit 128 -->

### 3.6 Les FSI ont-ils une fonction d'amplification {#36-does-isp-have-amplify-function}

<!-- en PDF p.14; unit 129 -->

Cette fonction est supportée sur le matériel, mais il n'est pas recommandé de l'utiliser. Et il est également désactivé par défaut dans le pilote.

<!-- en PDF p.15; unit 130 -->

### 3.7 Est-ce que le FSI a une fonction de rotation {#37-does-isp-have-rotation-function}

<!-- en PDF p.15; unit 131 -->

- Non, c'est pas vrai. Si vous avez besoin de la fonction de rotation, il est recommandé de : Si c'est flip, miroir, d'abord vérifier si le capteur a cette fonction, si oui, l'utiliser directement. C'est le plus efficace S'il n'y a pas de capteur flip, miroir, module RGA est pris en considération, son code et démo sont situés dans le répertoire externe/linux-rga/, et les documents connexes sont situés dans le répertoire docs/

<!-- en PDF p.15; unit 132 -->

### 3.8 Comment saisir une image grise {#38-how-to-capture-a-gray-image}

<!-- en PDF p.15; unit 133 -->

Tant que ISP peut afficher YUV ou la sortie de capteur est Y8 image grise, l'application peut toujours utiliser le format V4L2_PIX_FMT_GREY (FourCC pour GREY) pour capturer des images directement.

<!-- en PDF p.15; unit 134 -->

### 3.9 Quels formats sont pris en charge par RGB Images {#39-which-formats-are-supported-by-rgb-images}

<!-- en PDF p.15; unit 135 -->

Tout d'abord, seul SP peut prendre en charge la sortie RGB, le format étant : V4L2_PIX_FMT_XBGR32, V4L2_PIX_FMT_RGB565. Le XBGR32 (corrélatif à FourCC est XR24) contient quatre composants de R, G, B et X, et X est toujours 0. Ne supporte pas la sortie de format 24bit RGB888.

<!-- en PDF p.15; unit 136 -->

### 3.10 Comment prévisualiser rapidement une carte sans écran {#310-how-to-quickly-preview-a-board-without-screen}

<!-- en PDF p.15; unit 137 -->

Le répertoire externe/uvc_app/ du SDK fournit la fonction de simuler la carte dans une caméra uvc. Veuillez consulter le fichier d'introduction et le code dans le répertoire. Une fois le tableau connecté à un PC, une caméra USB peut être reconnue et les images peuvent être prévisualisées.

<!-- en PDF p.15; unit 138 -->

### 3.11 Comment distinguer SP et MP {#311-how-to-distinguish-sp-and-mp}

<!-- en PDF p.15; unit 139 -->

Le media-ctl -p -d /dev/media0 (s'il y a plusieurs périphériques multimédias, /dev/media1, /dev/media2 peut également être essayé) peut être utilisé pour voir la topologie, et lister une partie de la sortie comme suit:

<!-- en PDF p.15; unit 140 -->

```text
# media-ctl -p -d /dev/media0
...
- entity 2: rkisp1_mainpath (1 pad, 1 link)              //Means the entity is
MP(MainPath)
            type Node subtype V4L flags 0
            device node name /dev/video1                 //The corresponding
device node is/dev/video1
        pad0: Sink
                <- "rkisp1-isp-subdev":2 [ENABLED]

- entity 3: rkisp1_selfpath (1 pad, 1 link)              //Means the entity is
SP(SelfPath)
            type Node subtype V4L flags 0
```

<!-- en PDF p.16; unit 141 -->

```text
            device node name /dev/video2                 //The corresponding
device node is/dev/video2
        pad0: Sink
                <- "rkisp1-isp-subdev":2 [ENABLED]
...
```

<!-- en PDF p.16; unit 142 -->

Dans quelques cas, s'il n'y a pas de commande media-ctl, vous pouvez rechercher dans /sys/ noeud, comme:

<!-- en PDF p.16; unit 143 -->

```text
# grep '' /sys/class/video4linux/video*/name
/sys/class/video4linux/video0/name:stream_cif
/sys/class/video4linux/video1/name:rkisp1_mainpath       # Corresponding MP
node/dev/video1
/sys/class/video4linux/video2/name:rkisp1_selfpath       # Corresponding SP
Node/dev/video2
/sys/class/video4linux/video3/name:rkisp1_rawpath
/sys/class/video4linux/video4/name:rkisp1_dmapath
/sys/class/video4linux/video5/name:rkisp1-statistics
/sys/class/video4linux/video6/name:rkisp1-input-params
```

<!-- en PDF p.16; unit 144 -->

## 4. Environ 3A {#4-about-3a}

<!-- en PDF p.16; unit 145 -->

Si un capteur a besoin d'un tunning 3A, comme RAW BAYER format RGB de RGGB, BGGR ,etc. sortie de format du capteur, alors RKISP est nécessaire pour fournir le traitement d'image. Selon la version de camera_engine_rkisp, les méthodes de traitement 3A sont différentes. Il est recommandé de mettre à niveau camera_engine_rkisp à la dernière version autant que possible. Veuillez d'abord confirmer si le module est dans la liste de support Pour ceux qui sont déjà dans la liste de support, il y aura un fichier xml correspondant dans le répertoire externe/camera_engine_rkisp/iqfiles/ Sinon, veuillez appliquer une application de réglage de module par entreprise

<!-- en PDF p.16; unit 146 -->

### 4.1 Comment confirmer la version de camera_engine_rkisp {#41-how-to-confirm-the-version-of-camera_engine_rkisp}

<!-- en PDF p.16; unit 147 -->

1. Vérifiez à partir du code source

<!-- en PDF p.16; unit 148 -->

```text
  # grep CONFIG_CAM_ENGINE_LIB_VERSION interface/rkisp_dev_manager.h
  define CONFIG_CAM_ENGINE_LIB_VERSION "v2.2.0"           # The output v2.2.0 is
the version number of librkisp.so
```

<!-- en PDF p.16; unit 149 -->

2. Vérifier depuis le journal en cours d'exécution

<!-- en PDF p.16; unit 150 -->

```text
  # persist_camera_engine_log=0x4000 rkisp_3A_server --mmedia=/dev/media1 | grep
"CAM ENGINE LIB VERSION"
        CAM ENGINE LIB VERSION IS v2.2.0                # The output v2.2.0 is
the version number of librkisp.so
```

<!-- en PDF p.17; unit 151 -->

Si le numéro de version est inférieur à v2.2.0, veuillez envisager de mettre à jour v2.2.0 ou une version plus récente.

<!-- en PDF p.17; unit 152 -->

#### 4.1.1 Comment confirmer le numéro de version du pilote rkisp Kernel {#411-how-to-confirm-the-version-number-of-rkisp-kernel-driver}

<!-- en PDF p.17; unit 153 -->

Requis par camera_engine_rkisp

<!-- en PDF p.17; unit 154 -->

Le camera_engine_rkisp a des exigences pour la version du pilote du noyau, vous devez donc vous assurer que le pilote rkisp est assez récent.

<!-- en PDF p.17; unit 155 -->

1. Vérifiez la version du pilote ISP à partir du code source du noyau

<!-- en PDF p.17; unit 156 -->

```text
  # grep RKISP1_DRIVER_VERSION drivers/media/platform/rockchip/isp1/version.h
  define RKISP1_DRIVER_VERSION KERNEL_VERSION(0, 1, 0x5) # The output v0.1.5 is
the version number of the rkisp driver
```

<!-- en PDF p.17; unit 157 -->

2. Vérifiez la version du pilote ISP à partir du journal du noyau

<!-- en PDF p.17; unit 158 -->

```text
# dmesg  | grep "rkisp1 driver version"
[    0.867864] rkisp1 ff4a0000.rkisp1: rkisp1 driver version: v00.01.05
```

<!-- en PDF p.17; unit 159 -->

### 4.2 Comment mettre à jour camera_engine_rkisp {#42-how-to-upgrade-camera_engine_rkisp}

<!-- en PDF p.17; unit 160 -->

Il y a trois parties:

<!-- en PDF p.17; unit 161 -->

1. Le corps de camera_engine_rkisp Il est situé dans le répertoire externe/camera_engine_rkisp du SDK, il peut être mis à jour directement via des outils git ou repo. Vous ne pouvez mettre à jour le répertoire que sans affecter les répertoires d'autres SDK.

<!-- en PDF p.17; unit 162 -->

2. Le noyau est mis à niveau selon les besoins de camera_engine_rkisp En vérifiant la connexion git dans le répertoire externe/camera_engine_rkisp, vous pouvez trouver le numéro de version du pilote rkisp du noyau. Par exemple:

<!-- en PDF p.17; unit 163 -->

```text
# git log
commit e456a50a5524792d64dac384604d4136a697deac
Author: ZhongYichong <zyc@rock-chips.com>
Date:   Mon Jul 1 11:26:32 2019 +0800

    librkisp: v2.2.0

    (BY ZSQ: UPDATE v2.2.0 iq version: from v1.4.0 to v1.5.0)

    3A lib version:
      af:  v0.2.17
      awb: v0.0.e
      aec: v0.0.e
    iq version: v1.5.0
    iq magic version code: 706729
```

<!-- en PDF p.18; unit 164 -->

```text
matched rkisp1 driver version:
  v0.1.5                 # The needed kernel driver version is v0.1.5

Change-Id: I3d2adb949dadec259b9ba587a3e3b2770a1c155d
Signed-off-by: ZhongYichong <zyc@rock-chips.com>
Signed-off-by: Shunqian Zheng <zhengsq@rock-chips.com>
```

<!-- en PDF p.18; unit 165 -->

3. Le script de compilation de camera_engine_rkisp dans buildroot Il est situé dans le répertoire buildroot/package/rockchip/camera_engine_rkisp. S'il n'est pas pratique de mettre à jour l'ensemble de buildroot, vous pouvez mettre à jour ce répertoire seul.

<!-- en PDF p.18; unit 166 -->

### 4.3 Comment confirmer si 3A fonctionne correctement {#43-how-to-confirm-whether-3a-is-working-properly}

<!-- en PDF p.18; unit 167 -->

Après avoir confirmé que camera_engine_rkisp est déjà v2.2.0 ou version ultérieure. En saisissant une image, vérifiez si la couleur et l'exposition de l'image sont normales. En même temps, en vérifiant s'il y a un processus rkisp_3A_server en arrière-plan, comme suit:

<!-- en PDF p.18; unit 168 -->

```text
# ps -ef | grep rkisp_3A_server
  706 root      9176 S    /usr/bin/rkisp_3A_server --mmedia=/dev/media1
  746 root      2408 S    grep rkisp_3A_server
# pidof rkisp_3A_server
706
```

<!-- en PDF p.18; unit 169 -->

Vous pouvez voir que le processus numéro 706 est rkisp_3A_server.

<!-- en PDF p.18; unit 170 -->

#### 4.3.1 N'a pas trouvé le processus rkisp_3A_server {#431-did-not-found-the-rkisp_3a_server-process}

<!-- en PDF p.18; unit 171 -->

1. Vérifiez d'abord si le fichier /usr/bin/rkisp_3A_server exécutable existe, sinon, veuillez vérifier la version camera_engine_rkisp et le construire.

<!-- en PDF p.18; unit 172 -->

2. Vérifiez s'il y a des erreurs liées à rkisp_3A dans /var/log/syslog. Si oui, voyez quelle est l'erreur détaillée et si le xml correspondant au module du capteur n'est pas trouvé ou ne correspond pas.

<!-- en PDF p.18; unit 173 -->

3. Exécuter rkisp_3A_server --mmedia=/dev/media0 dans un shell (s'il y a plusieurs périphériques /dev/media, sélectionnez celui correspondant à /dev/video), et capturez des images d'un autre shell, Pour obtenir le message d'erreur correspondant à rkisp_3A_server

<!-- en PDF p.18; unit 174 -->

#### 4.3.2 Comment démarrer rkisp_3A_server {#432-how-to-start-rkisp_3a_server}

<!-- en PDF p.18; unit 175 -->

Dans le SDK Linux, rkisp_3A_server est démarré par le script /etc/init.d/S40rkisp_3A et exécuté en arrière-plan. Si le fichier /etc/init.d/S40rkisp_3A n'est pas trouvé, vérifiez la version de camera_engine_rkisp et le script de compilation du paquet buildroot.

<!-- en PDF p.19; unit 176 -->

#### 4.3.3 Comment s'assurer du nom et de la trajectoire de la configuration du capteur IQ {#433-how-to-make-sure-the-name-and-path-of-sensor-iq-configuration}

<!-- en PDF p.19; unit 177 -->

Fichier (xml)

<!-- en PDF p.19; unit 178 -->

Le fichier de capteur iq se compose de trois parties,

<!-- en PDF p.19; unit 179 -->

1. Type de capteur, tels que ov5695, imx327

<!-- en PDF p.19; unit 180 -->

2. Nom du module, est défini en dts, par exemple, rk3326/px30 rk evb board, le nom est "TongJu": rockchip,camera-module-name = "TongJu";

<!-- en PDF p.19; unit 181 -->

3. Nom de l'objectif du module, défini dans dts, comme le "CHT842-MD" suivant: rockchip,camera-module-lens-name = "CHT842-MD"; Le nom du fichier iq dans l'exemple ci-dessus est: ov5695_TongJu_CHT842-MD.xml, qui est stocké dans le répertoire /etc/iqfiles/. Notez la sensibilité à la casse.

<!-- en PDF p.19; unit 182 -->

### 4.4 Comment faire une exposition manuelle {#44-how-to-manually-expose}

<!-- en PDF p.19; unit 183 -->

Dans le cas d'une exposition manuelle, le processus rkisp_3A_server doit être terminé en premier. Vous pouvez ensuite vous référer au code source du programme rkisp_demo.cpp ou librkisp_api.so.

<!-- en PDF p.19; unit 184 -->

### 4.5 Comment ouvrir le journal librkisp {#45-how-to-open-librkisp-log}

<!-- en PDF p.19; unit 185 -->

En configurant la variable d'environnement persist_camera_engine_log, les bits correspondants sont listés comme suit:

<!-- en PDF p.19; unit 186 -->

```text
bits:    23-20   19-16 15-12  11-8  7-4   3-0
module: [xcore]  [ISP] [AF]   [AWB] [AEC] [NO]

0: error
1: warning
2: info
3: verbose
4: debug
```

<!-- en PDF p.19; unit 187 -->

Par exemple, ouvrez le journal de débogage des FSI et des AWB :

<!-- en PDF p.19; unit 188 -->

```text
# /etc/init.d/S40rkisp_3A stop
# export persist_camera_engine_log=0x040400
# /usr/bin/rkisp_3A_server --mmedia=/dev/media0
```

<!-- en PDF p.20; unit 189 -->

![Chiffre technique source · EN PDF p.20](/docs/rockchip-linux44-camera-troubleshooting/assets/en-p020-vector-01.webp)

## 5. Développement des applications {#5-application-development}

<!-- en PDF p.20; unit 190 -->

### 5.1 C Démo de référence linguistique {#51-c-language-reference-demo}

<!-- en PDF p.20; unit 191 -->

1. Les SDK Linux fournis par RK incluent l'outil rkisp_demo et le code source rkisp_demo est un outil simple qui peut être utilisé pour capturer des images. Comme l'outil v4l2-ctl, rkisp_demo ne peut pas afficher les images non plus. Il fournit principalement le code source pour référence. Le code source est situé dans le répertoire externe/camera_engine_rkisp/apps. Si votre code est périmé, veuillez vous référer au code source situé dans le répertoire externe/camera_engine_rkisp/tests.

<!-- en PDF p.20; unit 192 -->

2. Les SDK Linux fournis par RK incluent la bibliothèque de liens dynamiques rkisp_api.so et le code source, vous pouvez modifier la base sur elle ou utiliser directement le langage C pour développer des programmes Le code source est situé dans le répertoire externe/camera_engine_rkisp/apps. Si votre code est obsolète et ne peut pas trouver le répertoire, veuillez le mettre à jour.

<!-- en PDF p.20; unit 193 -->

### 5.2 Qu'est-ce que le tampon DMA et quels sont les avantages {#52-what-is-dma-buffer-and-what-are-the-benefits}

<!-- en PDF p.20; unit 194 -->

Le tampon DMA est une partie de la mémoire attribuée par le pilote. Ce tampon peut être partagé entre plusieurs modules du noyau pour réduire la copie mémoire. Surtout pour le traitement d'image, il peut optimiser les performances et réduire la charge de DDR. Par exemple, l'image de la caméra doit être encodée par mpp:

<!-- en PDF p.20; unit 195 -->

Codage partagé du PMP par le tampon DMA RKISP

<!-- en PDF p.20; unit 196 -->

RKISP peut recevoir le tampon DMA d'autres modules (comme MPP, RGA) et peut également attribuer la mémoire et exporter le tampon DMA à d'autres modules. Pour plus de détails, veuillez consulter le code source de la bibliothèque librkisp_api.so.

## Différences de code source {#source-code-differences}

Le texte principal suit sa source linguistique; RU/DE suit la norme EN. Différents fragments de code de l'autre source sont conservés ci-dessous, y compris les différences de commentaires/différences de distribution. Ce sont des exemples indépendants, pas un script exécutable combiné ; les paramètres source n'ont pas été écrasés silencieusement.

**CN PDF p.13 · 108**

```text
# media-ctl -p -d /dev/media0
...
- entity 2: rkisp1_mainpath (1 pad, 1 link)              //表⽰该entity是
MP(MainPath)
            type Node subtype V4L flags 0
            device node name /dev/video1                 //对应的设备节点
是/dev/video1
        pad0: Sink
                <- "rkisp1-isp-subdev":2 [ENABLED]

- entity 3: rkisp1_selfpath (1 pad, 1 link)              //表⽰该entity是
SP(SelfPath)
            type Node subtype V4L flags 0
            device node name /dev/video2                 //对应的设备节点
是/dev/video2
        pad0: Sink
                <- "rkisp1-isp-subdev":2 [ENABLED]
```

**CN PDF p.14 · 109**

```text
...
```

**CN PDF p.14 · 111**

```text
# grep '' /sys/class/video4linux/video*/name
/sys/class/video4linux/video0/name:stream_cif
/sys/class/video4linux/video1/name:rkisp1_mainpath       # MP节点对应/dev/video1
/sys/class/video4linux/video2/name:rkisp1_selfpath       # SP节点对应/dev/video2
/sys/class/video4linux/video3/name:rkisp1_rawpath
/sys/class/video4linux/video4/name:rkisp1_dmapath
/sys/class/video4linux/video5/name:rkisp1-statistics
/sys/class/video4linux/video6/name:rkisp1-input-params
```

**CN PDF p.14 · 116**

```text
  # grep CONFIG_CAM_ENGINE_LIB_VERSION interface/rkisp_dev_manager.h
  define CONFIG_CAM_ENGINE_LIB_VERSION "v2.2.0"           # 输出的v2.2.0是
librkisp.so的版本号
```

**CN PDF p.14 · 118**

```text
  # persist_camera_engine_log=0x4000 rkisp_3A_server --mmedia=/dev/media1 | grep
"CAM ENGINE LIB VERSION"
        CAM ENGINE LIB VERSION IS v2.2.0                # 输出的v2.2.0是librkisp.so
的版本号
```

**CN PDF p.15 · 122**

```text
  # grep RKISP1_DRIVER_VERSION drivers/media/platform/rockchip/isp1/version.h
  define RKISP1_DRIVER_VERSION KERNEL_VERSION(0, 1, 0x5) # 输出的v0.1.5是rkisp驱动的
版本号
```

* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *

```text
# git log
commit e456a50a5524792d64dac384604d4136a697deac
Author: ZhongYichong <zyc@rock-chips.com>
Date:   Mon Jul 1 11:26:32 2019 +0800

    librkisp: v2.2.0

    (BY ZSQ: UPDATE v2.2.0 iq version: from v1.4.0 to v1.5.0)

    3A lib version:
      af:  v0.2.17
      awb: v0.0.e
      aec: v0.0.e
    iq version: v1.5.0
    iq magic version code: 706729

    matched rkisp1 driver version:
      v0.1.5                 # 所需要的kernel驱动版本为v0.1.5

    Change-Id: I3d2adb949dadec259b9ba587a3e3b2770a1c155d
    Signed-off-by: ZhongYichong <zyc@rock-chips.com>
    Signed-off-by: Shunqian Zheng <zhengsq@rock-chips.com>
```

{% endraw %}
