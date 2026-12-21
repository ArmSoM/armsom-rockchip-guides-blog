---
title: 'Dépannage de la caméra: Capteurs, MIPI, 3A, démarrage rapide et AOV'
description: 'Rockchip Linux 5.10 Dépannage de l''appareil photo : capteurs, MIPI, 3A, démarrage rapide et AOV · V1.0.3'
excerpt: 'Dépannage de la caméra: Capteurs, MIPI, 3A, démarrage rapide et AOV'
translation_key: 186-rockchip-linux510-camera-troubleshooting
slug: 186-rockchip-linux510-camera-troubleshooting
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



Référence de la plate-forme: fournisseur V1.0.3, RV1106/RV1103/RV1103B/RV1106B; Linux 5.10+. Les pilotes de caméras, l'intégration des capteurs, la capture et le débogage sont traités dans les chapitres techniques complets ci-dessous. Les combinaisons spécifiques ArmSoM board/BSP/SDK/kernel sont non vérifiées : plans de vérification, interfaces, puissance/heures, pilotes et fichiers IQ. Les exemples et les mesures sont des documents de fournisseurs, et non des tests ArmSoM; aucune commande matérielle n'a été exécutée. ZH utilise des chiffres originaux chinois; EN/RU/DE utiliser des originaux anglais.



[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)



<!-- en PDF p.5; unit 0 -->

## 1. Questions liées au capteur {#1-sensor-related-issues}

<!-- en PDF p.5; unit 1 -->

### 1.1 Identification du capteur non détectée, défaillance de la communication I2C {#11-sensor-id-not-detected-i2c-communication-failure}

<!-- en PDF p.5; unit 2 -->

Si l'identifiant du capteur n'est pas détecté, cela n'a aucun rapport avec le RKISP ou le RKCIF; il est simplement dû à la séquence de mise en marche du capteur ne répondant pas aux exigences. Dépannage dans l'ordre suivant :

<!-- en PDF p.5; unit 3 -->

1. L'identificateur d'esclave I2C 7 bits du capteur est-il correct ? Assurez-vous qu'il n'a pas été écrit par erreur comme un ID 8 bits.

<!-- en PDF p.5; unit 4 -->

2. La sortie de mclk est-elle correcte et l'amplitude de tension est-elle appropriée? Le mclk fonctionne généralement à 24MHz, bien que 27MHz soit également possible.

<!-- en PDF p.5; unit 5 -->

3. Est-ce que la séquence de mise en marche du capteur répond aux exigences nécessaires, qui comprennent principalement avdd, dovdd, dvdd, d'alimentation en baisse et de remise à zéro.

<!-- en PDF p.5; unit 6 -->

#### 1.1.1 Quelle est l'adresse 7 bits {#111-what-is-the-7-bits-address}

<!-- en PDF p.5; unit 7 -->

Le bits le moins significatif (LSB) parmi les 8 bits indique R/W, et les 7 bits supérieurs représentent l'id esclave i2c dont nous avons besoin.

<!-- en PDF p.5; unit 8 -->

#### 1.1.2 Impossible de détecter 24M mclk et VDD après le démarrage {#112-unable-to-detect-24m-mclk-and-vdd-power-after-booting}

<!-- en PDF p.5; unit 9 -->

Dans la mise en œuvre du pilote de capteur, mclk et puissance sont généralement activés seulement lorsque nécessaire, par conséquent ils sont par défaut être éteints après le démarrage. Pour le débogage, vous pouvez commenter l'implémentation de la fonction power_off() dans le pilote, ce qui empêchera la baisse d'alimentation et facilitera la mesure.

<!-- en PDF p.5; unit 10 -->

#### 1.1.3 Impossible de détecter 24M mclk {#113-still-unable-to-detect-24m-mclk}

<!-- en PDF p.5; unit 11 -->

Lorsque vous utilisez un oscilloscope, vérifiez si la bande passante de l'oscilloscope est suffisante. Il est recommandé d'avoir une bande passante d'au moins 48M.

<!-- en PDF p.5; unit 12 -->

1. Le capteur n'a pas correctement activé mclk. Veuillez vous référer aux opérations sur mclk dans drivers/media/i2c/ov5695.c .

<!-- en PDF p.5; unit 13 -->

2. Le gpio peut être occupé par d'autres modules. Dans de tels cas, le log du noyau fournira généralement des instructions correspondantes. Vous pouvez également vérifier si les paramètres du registre pin-ctrl sont corrects en utilisant la commande io.

<!-- en PDF p.6; unit 14 -->

#### 1.1.4 Vérifier la séquence de puissance du capteur {#114-verifying-the-power-up-sequence-of-the-sensor}

<!-- en PDF p.6; unit 15 -->

La fiche technique d'un capteur fournit généralement une description détaillée de la séquence d'alimentation et des exigences de chronométrage pour chaque alimentation. Veuillez utiliser un oscilloscope pour vérifier si ces exigences sont respectées. Certains capteurs, comme ov5695 , n'ont pas de conditions de temps spécifiques pour l'alimentation en courant vdd pendant le processus de mise en marche, et leurs pilotes peuvent utiliser regulator_bulk pour gérer l'alimentation en courant. Cependant, d'autres, comme ov2685.c , ont des exigences séquentielles spécifiques, et leurs pilotes utilisent plusieurs régulateurs pour contrôler l'alimentation, tels que avdd_regulator et dovdd_regulator . Veuillez sélectionner la méthode appropriée en fonction de la situation réelle.

<!-- en PDF p.6; unit 16 -->

### 1.2 Quelles sont les valeurs par défaut pour exp_def , hts_def , et {#12-what-are-the-default-values-for-exp_def--hts_def--and}

<!-- en PDF p.6; unit 17 -->

vts_def dans le pilote de capteur

<!-- en PDF p.6; unit 18 -->

Si vous avez les coordonnées du fabricant du capteur, veuillez communiquer avec lui pour obtenir ces renseignements. Sinon, vous devriez consulter la fiche technique pour localiser les registres correspondants et trouver ensuite les valeurs définies lors de l'initialisation à partir de la liste des registres. Prendre ov2685.c comme exemple:

<!-- en PDF p.6; unit 19 -->

```text
#define OV2685_REG_VTS                  0x380e

...

        {0x380e, 0x05},
        {0x380f, 0x0e},

...

                .vts_def = 0x050e,
```

<!-- en PDF p.6; unit 20 -->

Les registres correspondant à VTS sont 0x380e et 0x380f, et les valeurs définies lors de l'initialisation sont 0x050e, de sorte que le vts_def est 0x050e. Les valeurs par défaut pour exp et hts peuvent être directement trouvées dans la fiche technique. Si l' application n' est pas censée ajuster l' exposition ou le taux de trame, il n' est pas nécessaire d' utiliser exp , hts , vts . Généralement, les capteurs de format RAW nécessitent ces trois paramètres.

<!-- en PDF p.6; unit 21 -->

### 1.3 Que devraient être les valeurs de link_freq et pixel_rate {#13-what-should-the-values-of-link_freq-and-pixel_rate}

<!-- en PDF p.6; unit 22 -->

Être

<!-- en PDF p.6; unit 23 -->

link_freq se réfère à la fréquence réelle de l'horloge MIPI. Notez que ce n'est pas la 24M mclk, mais l'horloge MIPI dn/dp. Il est préférable de demander par l'intermédiaire du fabricant, ou de vérifier la fiche technique pour les paramètres pertinents. En général, la valeur réelle de link_freq ne doit pas être inférieure au résultat calculé par la formule suivante, l'unité étant (Hz):

<!-- en PDF p.6; unit 24 -->

```text
link_freq = width * height * fps * bits_per_pixel / lanes / 2
```

<!-- en PDF p.7; unit 25 -->

Si la valeur réelle de link_freq est encore inconnue, elle peut être mesurée avec un oscilloscope. pixel_rate se réfère au nombre de pixels transmis par seconde. Une fois que link_freq est fixé, il peut être calculé à l'aide de la formule suivante:

<!-- en PDF p.7; unit 26 -->

```text
pclk = link_freq * 2 * lanes / bits_per_pixel
```

<!-- en PDF p.7; unit 27 -->

### 1.4 Comment déterminer si le capteur est allumé {#14-how-to-determine-if-the-sensor-is-lit-up}

<!-- en PDF p.7; unit 28 -->

Premièrement, il est nécessaire de reconnaître l'ID du capteur, ce qui signifie qu'il ne devrait pas y avoir d'anomalies dans la lecture et l'écriture de l'IC. À ce stade, l'utilisation de media-ctl -p -d /dev/media0 devrait vous permettre de voir les informations spécifiques du capteur, telles que le nom et la résolution. Comme indiqué ci-dessous :

<!-- en PDF p.7; unit 29 -->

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
                [fmt:SBGGR10_1X10/2688x1520@10000/300000 field:none]
                <- "m00_b_sc450ai 4-0030":0 [ENABLED]
        pad1: Source
                -> "rockchip-mipi-csi2":0 [ENABLED]

- entity 63: m00_b_sc450ai 4-0030 (1 pad, 1 link)
             type V4L2 subdev subtype Sensor flags 0
             device node name /dev/v4l-subdev2
        pad0: Source
                [fmt:SBGGR10_1X10/2688x1520@10000/300000 field:none]
                -> "rockchip-csi2-dphy0":0 [ENABLED]
```

<!-- en PDF p.7; unit 30 -->

Si media-ctl ou v4l2-ctl n'est pas compilé et emballé dans le système, il est nécessaire d'utiliser dmesg pour imprimer le journal du noyau pour vérifier si le capteur pertinent est détecté avec succès. Deuxièmement, lorsque vous capturez des images à la couche application, MIPI doit pouvoir afficher des données sans signaler les erreurs liées à MIPI / ISP, et la couche application peut recevoir des images.

<!-- en PDF p.8; unit 31 -->

### 1.5 Comment définir la sortie du capteur recadré {#15-how-to-set-sensor-cropped-output}

<!-- en PDF p.8; unit 32 -->

Parfois, il est nécessaire de recadrer un capteur d'une résolution plus grande à une plus petite pour la sortie. Ce qui peut être réalisé en modifiant les fichiers du pilote de capteur et IQ. Modifier le fichier pilote Sensor, principalement en configurant l'implémentation de l'interface xxxx_get_selection. En prenant le capteur sc530ai comme exemple, changez la résolution du capteur de 2880x1616 à la sortie recadrée de 2560x1440, le code modifié est le suivant:

<!-- en PDF p.8; unit 33 -->

```text
  +++ b/drivers/media/i2c/sc530ai.c
  @@ -1593,8 +1593,8 @@ static int sc530ai_open(struct v4l2_subdev *sd, struct
v4l2_subdev_fh *fh)
   }
   #endif

  -#define DST_WIDTH 2880
  -#define DST_HEIGHT 1616
  +#define DST_WIDTH 2560
  +#define DST_HEIGHT 1440
```

<!-- en PDF p.8; unit 34 -->

Modifier la résolution dans le fichier de capteur IQ correspondant à la résolution de sortie recadrée. Pour les étapes sur la façon de modifier la résolution dans le fichier IQ, reportez-vous à la section 4 Comment modifier la résolution dans le fichier IQ du capteur.

<!-- en PDF p.8; unit 35 -->

### 1.6 Utilisation de l'outil i2ctransfert {#16-usage-of-the-i2ctransfer-tool}

<!-- en PDF p.8; unit 36 -->

Les pilotes de capteurs, en tant que dispositifs I2C, ont inévitablement besoin de lire ou d'écrire les valeurs du registre du capteur lors du débogage. Cette section introduit des méthodes communes pour utiliser l'outil i2ctransfert.

<!-- en PDF p.8; unit 37 -->

```text
# i2ctransfer -f -y 4 w3@0x32 0x43 0x24 0x18

4: Represents the I2C bus ID (which can be 0, 1, 2, 3, ...)
w: Represents write
3: Represents writing 3 Bytes
0x32: Represents the I2C device address
The following three data represent the data to be written, where 0x4324 is
assumed to be a 16-bit register address, and 0x18 is the value to be written.

# i2ctransfer -f -y 4 w1@0x30 0x08 r3

4: Represents the I2C bus number (which can be 0, 1, 2, 3, ...)
w: Indicates write
1: Indicates writing 1 Byte
0x30: Represents the I2C device address
r: Represents read
3: Represents reading 3 Bytes

This command means to read 3 Bytes from the address offset by 0x08 from 0x30,
where the number following r indicates the number of bytes to be read.
```

<!-- en PDF p.9; unit 38 -->

Pour d'autres utilisations d'outils i2c, vous pouvez consulter le blog: https://blog.csdn.net/qq_42952079/arti cle/details/125217208. Remarque : La plate-forme Linux peut avoir différentes versions bit (32 bits, 64 bits), et la version de i2ctransfer utilisée peut varier en conséquence. Si cet outil n'est pas disponible, il peut être téléchargé ou obtenu auprès de l'équipe de développement.

<!-- en PDF p.9; unit 39 -->

### 1.7 Liste des capteurs AVL {#17-sensor-avl-list}

<!-- en PDF p.9; unit 40 -->

Le capteur RGB AVL est situé à https://redmine.rockchip.com.cn/projects/rockchip_camera_mo dule_support_list/camera, qui affiche des informations détaillées sur les modules du capteur. Pour d'autres capteurs non-RGB, tels que les capteurs YUV, vous pouvez directement consulter le code source du noyau dans le répertoire drivers/media/i2c/. Les pilotes de Rockchip ont été débrouillés.

<!-- en PDF p.9; unit 41 -->

### 1.8 Document de référence sur le débogage du pilote du capteur {#18-sensor-driver-debugging-reference-document}

<!-- en PDF p.9; unit 42 -->

Lors du débogage d'un nouveau capteur dans le SDK RV1106 / RV1103, vous pouvez consulter le document de développement du pilote suivant: /docs/zh/isp/&lt;Rockchip_Driver_Guide_VI_CN_v1.1.5.pdf&gt;.

<!-- en PDF p.9; unit 43 -->

## 2. Anomalies MIPI/FSI {#2-mipi--isp-anomalies}

<!-- en PDF p.9; unit 44 -->

Au cours des premières étapes du débogage des capteurs, plusieurs problèmes communs sont fréquemment rencontrés:

<!-- en PDF p.9; unit 45 -->

1. Aucune donnée de trame reçue et aucune erreur observée dans le FSI/MIPI.

<!-- en PDF p.9; unit 46 -->

2. Enregistrement continu des erreurs MIPI.

<!-- en PDF p.9; unit 47 -->

3. Le FSI signale PIC_SIZE_ERROR.

<!-- en PDF p.9; unit 48 -->

4. Erreurs occasionnelles de MIPI.

<!-- en PDF p.9; unit 49 -->

5. Erreurs persistantes de MIPI entraînant un crash du système.

<!-- en PDF p.9; unit 50 -->

### 2.1 Paramètres MIPI à définir {#21-mipi-parameters-to-set}

<!-- en PDF p.9; unit 51 -->

Pour la communication MIPI entre le capteur et le ISP, quatre paramètres doivent être définis. Veuillez vérifier l'exactitude des quatre paramètres MIPI. Sortie de la taille de résolution par la sortie du format d'image du capteur, qu'il s'agisse de YUV ou RGB RAW, 8 bits, 10 bits ou 12 bits La sortie réelle de link_freq par le MIPI du capteur Le nombre de voies MIPI utilisées par le capteur, qui doit être correctement configuré en deux endroits dans les dts

<!-- en PDF p.10; unit 52 -->

### 2.2 Aucune donnée de cadre reçue, aucune erreur observée dans le FSI/IPIM {#22-no-frame-data-received-no-errors-observed-in-ispmipi}

<!-- en PDF p.10; unit 53 -->

1. Vérifiez s'il y a des erreurs liées au MIPI dans le log du noyau, par exemple, en utilisant dmesg \ . grep MIPI pour vérifier les messages d'erreur.

<!-- en PDF p.10; unit 54 -->

2. Assurez-vous qu'il n'y a pas de pannes de lecture/écriture I2C pour le capteur dans le log du noyau. Si le capteur ne configure pas les registres, il peut ne pas initialiser et activer correctement la sortie.

<!-- en PDF p.10; unit 55 -->

3. Mesurer physiquement s'il y a une sortie de signal sur les lignes MIPI clk et de données. S'il n'y a pas de signal, il est recommandé d'analyser du point de vue de l'initialisation du capteur et des problèmes matériels.

<!-- en PDF p.10; unit 56 -->

4. S'il y a une sortie de signal MIPI mais pas d'erreurs et aucune donnée reçue : Veuillez examiner 2.1 Quels paramètres MIPI doivent être définis à nouveau, Assurez-vous qu'il n'y a pas d'erreurs de communication I2C et que la liste d'initialisation du registre du capteur a été entièrement écrite au Sensor, Dans le pilote du capteur, la sortie finale de MIPI par Activate MIP est la fonction s_stream(). Confirmez qu'avant cette fonction, surtout avant s_power() , la sortie du signal MIPI n'est pas autorisée. C'est parce qu'avant s_stream() , le contrôleur MIPI n'est pas encore complètement prêt à recevoir des données. La sortie de données avant s_stream() peut entraîner la perte du signal SOT du protocole MIPI. Il est également possible de changer la voie d'horloge à l'extrémité du capteur de caméra du mode continu au mode non continu.

<!-- en PDF p.10; unit 57 -->

### 2.3 Commande correcte, sélectionnez Erreur de délai {#23-command-correct-select-timeout-error}

<!-- en PDF p.10; unit 58 -->

Il est courant de rencontrer des situations où aucune donnée n'est retournée lors de la capture de données brutes, et il n'y a pas d'erreurs signalées par le port série, mais une erreur indiquant « sélectionner le temps d'arrêt » se produit pendant le processus de capture. Cette question peut être débogée comme suit :

<!-- en PDF p.10; unit 59 -->

1. Vérifiez l'état DPHY Reportez-vous à la MRT pour vérifier l'état d'arrêt de la dphy pour déterminer s'il y a des données entrantes. Par exemple, lors de la vérification de RK3588 CSI0:

<!-- en PDF p.10; unit 60 -->

```text
io -4 -l 0x100 0xfdd30000
```

<!-- en PDF p.10; unit 61 -->

Il est nécessaire de lire en permanence le registre ci-dessus dix fois. Si le signal MIPI est reconnu, l'état d'arrêt correspondant devrait alterner entre 0 et 1.

<!-- en PDF p.10; unit 62 -->

2. Mesurer le signal MIPI Utilisez un oscilloscope pour vérifier la présence de signaux MIPI.

<!-- en PDF p.10; unit 63 -->

3. Confirmer les registres de sortie du capteur Assurez-vous que les registres de sortie MIPI du capteur sont normaux. L'outil i2c peut être utilisé pour la lecture, avec une recommandation d'utiliser i2ctransfert.

<!-- en PDF p.10; unit 64 -->

4. Vérifier les épingles de sommeil et de remise à zéro de la puce Assurez-vous que les niveaux de sommeil et de remise à zéro de la puce sont normaux.

<!-- en PDF p.11; unit 65 -->

### 2.4 Erreur MIPI {#24-mipi-error}

<!-- en PDF p.11; unit 66 -->

#### 2.4.1 Tableau détaillé du message d'erreur MIPI {#241-mipi-error-message-detail-table}

<!-- en PDF p.11; unit 67 -->

Pour RK3288/RK3399/RK3368, la table des messages d'erreur est la suivante:

<!-- en PDF p.11; unit 68 -->

| Erreur Bit (Bit) | Abréviation | Descriptif |
| --- | --- | --- |
| 25 | ADD_DATA_OVFLW | Données supplémentaires sur le débordement de la FIFO |
| 24 | FRAME_END | Cadre normal reçu, pas une erreur |
| 23 | ERR_CS | Erreur de contrôle |
| 22 | ERR_ECC1 | Erreur de CCE 1 bits |
| 21 | ERR_ECC2 | Erreur de CCE 2 bits |
| 20 | ERR_PROTOCOL | Démarrage du paquet détecté dans le paquet courant |
| 19:16 | ERR_CONTROL | Erreur de contrôle de l'interface PPI, un bit par voie |
| 15:12 | ERR_EOT_SYNC | Synchronisation MIPI EOT (Fin de Transmission), un bit par voie |
| 11:8 | ERR_SOT_SYNC | Synchronisation MIPI SOT (Démarrage de la transmission), un bit par voie |
| 7:4 | ERR_SOT | MIPI SOT (Démarrage de la transmission), un bit par voie |
| 3:0 | SYNC_FIFO_OVFLW | Synchronisation du débordement de FIFO, un bit par voie |

<!-- en PDF p.11; unit 69 -->

Pour RK3326/PX30/RK1808, les trois tables de messages d'erreur sont les suivantes:

<!-- en PDF p.11; unit 70 -->

| Erreur de ERR1 Bit (Bit) | Abréviation | Descriptif |
| --- | --- | --- |
| 28 | ERR_ECC | ERREUR DE LA CCE |
| 27:24 | ERR_CRC | ERREUR DU CRC |
| 23:20 | ERR_FRAME_DATA | Transmission de la trame terminée, mais au moins une erreur CRC incluse |
| 19:16 | ERR_F_SEQ | Le numéro de la structure n'est pas continu comme prévu |
| 15:12 | ERR_F_BNDRY | Le début et la fin de la trame ne correspondent pas |
| 11:8 | ERR_SOT_SYNC | Erreur de synchronisation MIPI PHY SOT (Démarrage de la transmission) |
| 7:4 | ERR_EOT_SYNC | Erreur de synchronisation de la fin de transmission de l'EOT de PHY (MiPI) |

<!-- en PDF p.12; unit 71 -->

| Erreur de ERR2 Bit (Bit) | Abréviation | Descriptif |
| --- | --- | --- |
| 19:16 | ERR_CONTROL |  |
| 15:12 | ERR_ID |  |
| 11:8 | ERR_ECC_CORRECTED |  |
| 7:4 | ERR_SOTHS | Erreur de PHY SOTHS |
| 3:0 | ERR_ESC | Erreur de l'ESC PHY |

<!-- en PDF p.12; unit 72 -->

L'analyse des erreurs courantes est détaillée dans la sous-section suivante.

<!-- en PDF p.12; unit 73 -->

#### 2.4.2 Comment gérer les erreurs SOT/SOT_SYNC {#242-how-to-handle-sotsot_sync-errors}

<!-- en PDF p.12; unit 74 -->

SOT (Démarrage de la transmission) et SOT_SYNC (Démarrage de la synchronisation de transmission) sont des types d'erreurs qui peuvent survenir dans l'interface MIPI (Mobile Industry Processor Interface). Le signal SOT doit être conforme au MIPI_D-PHY_Specification. Pour une analyse approfondie, veuillez consulter ce document pdf en ligne et consulter les sections suivantes : Transmission de données haute vitesse Séquence de démarrage de transmission HS Transmission de données Déclenchement de la transmission d'horloge haute vitesse Paramètres d'utilisation globale Généralement, si un capteur a été utilisé avec succès sur d'autres plateformes, il y a moins de chances qu'il ne se conforme pas au protocole MIPI est relativement faible. Il est recommandé aux clients : d'abord, confirmer auprès du fabricant du capteur si le capteur a été utilisé avec la transmission de données de l'interface MIPI dans la pratique, reconfirmer le link_freq. Puisque le réglage de la touche de commande dans le temps SOT doit être correctement configuré sur le côté du récepteur MIPI, link_freq est crucial, Si plusieurs voies sont utilisées, vérifiez si le fabricant du capteur peut modifier la transmission à 1 voie. Vérifiez la connexion physique : Assurez-vous que la connexion physique de l'interface MIPI est bonne. Vérifiez si les câbles, les connecteurs et les contacts sont lâches, endommagés ou ont un mauvais contact. Les problèmes de connexion physique peuvent entraîner des erreurs de transmission de données et des interruptions de communication. Vérifier l'alimentation électrique : Vérifiez la stabilité de l'alimentation électrique pour l'interface MIPI. Veiller à ce que les connexions de la ligne d'alimentation soient normales et à ce que les niveaux de tension de l'alimentation répondent aux exigences de spécification. Les problèmes d'alimentation électrique peuvent entraîner des erreurs de communication et des anomalies de protocole. Régler les paramètres de synchronisation : Les paramètres de synchronisation de l'interface MIPI sont cruciaux pour la stabilité de la communication. Essayez d'ajuster les paramètres tels que la fréquence des horloges et le délai de la ligne de données pour obtenir une communication plus stable. Cela peut nécessiter une référence aux spécifications du dispositif et des recommandations du fabricant pour une optimisation appropriée et

<!-- en PDF p.13; unit 75 -->

des ajustements. Vérifier les paramètres du protocole : Assurez-vous que les paramètres du protocole pour l'interface MIPI sont corrects et correspondent au protocole de communication entre les appareils. Cela comprend les paramètres pour la fréquence de l'horloge, le délai de la ligne de données, le mode de communication, etc. Consultez les spécifications de l'interface MIPI et les documents connexes pour vous assurer que la configuration du protocole répond aux exigences. Analyser les journaux d'erreurs : Examiner les journaux d'erreurs du système ou du périphérique pour en savoir plus sur les erreurs SOT et SOT_SYNC. Les journaux d'erreurs peuvent contenir des informations sur le type d'erreur, l'emplacement et l'horodatage, ce qui peut aider à localiser le problème. Outils et équipements de débogage : Utilisez des outils et des équipements de débogage d'interface MIPI, comme les analyseurs logiques, les analyseurs de protocole ou les générateurs de signaux, pour surveiller et analyser les signaux et le processus de communication de l'interface MIPI. Ces outils peuvent fournir des capacités de débogage plus en profondeur pour aider à localiser et résoudre les erreurs SOT et SOT_SYNC. Il convient de noter que les erreurs SOT et SOT_SYNC peuvent être causées par diverses raisons, notamment des problèmes de connexion physique, des problèmes d'alimentation électrique, des réglages de protocole incorrects, etc. Par conséquent, les méthodes de résolution du problème peuvent varier selon la situation particulière. Dans le processus de dépannage, il est utile de tenir compte des facteurs dans le matériel, les logiciels et la communication, et de procéder à un dépannage et une vérification étape par étape pour localiser et résoudre ces erreurs.

<!-- en PDF p.13; unit 76 -->

#### 2.4.3 Comment gérer les erreurs CRC/Checksum (CS) et ECC/ECC1/ECC2 {#243-how-to-handle-crcchecksum-cs-and-eccecc1ecc2-errors}

<!-- en PDF p.13; unit 77 -->

La survenue d'erreurs de CCE et de contrôle CS indique que les données sont incomplètes pendant la transmission. Il est recommandé de : Prioriser les signaux matériels de dépannage. Si vous utilisez plusieurs voies, vérifiez si le fabricant du capteur a une méthode pour passer à la transmission de 1 voie. Comme la synchronisation entre plusieurs voies peut ne pas être bien gérée, des erreurs de CCE peuvent également se produire. Vérifier les connexions physiques : S'assurer que les connexions physiques de l'interface MIPI sont normales, y compris les câbles, les connecteurs et les articulations. Vérifiez si vous avez des problèmes de contact. Vérifier l'alimentation électrique : S'assurer que l'alimentation électrique de l'interface MIPI est stable. Vérifiez si les lignes électriques sont correctement connectées et si les niveaux de tension satisfont aux spécifications. Vérifier la configuration du timing : Le bon fonctionnement de l'interface MIPI nécessite la configuration correcte des paramètres de timing, tels que la fréquence des horloges et le retard de la ligne de données. Assurez-vous que la configuration de l'appareil correspond aux exigences de l'appareil et qu'elle se situe dans la plage normale. Vérifier les paramètres du protocole : L'interface MIPI utilise différents protocoles, tels que MIPI D-PHY ou MIPI C-PHY. Assurez-vous que les paramètres du protocole sont corrects et correspondent au protocole de communication entre les appareils. Analysez les journaux d'erreurs : vérifiez les journaux d'erreurs du système ou du périphérique pour obtenir des informations plus détaillées sur les erreurs ECC. Les journaux d'erreurs peuvent contenir des informations sur le type d'erreur, l'emplacement et l'horodatage, ce qui peut aider à localiser le problème.

<!-- en PDF p.14; unit 78 -->

Outils et équipements de débogage : Utilisez des outils et des équipements de débogage pour l'interface MIPI, comme les analyseurs logiques, les analyseurs de protocole ou les générateurs de signaux, pour surveiller et analyser les signaux et le processus de communication de l'interface MIPI. Ces outils peuvent fournir des capacités de débogage plus poussées pour aider à identifier la cause des erreurs ECC. Consulter les fabricants d'équipement ou les équipes de soutien technique : Si les étapes ci-dessus ne résolvent pas le problème, consulter les fabricants d'équipement ou les équipes de soutien technique liées à l'interface MIPI pour obtenir de l'aide et des conseils. Ils ont généralement une compréhension et une expertise plus approfondies et peuvent fournir des solutions de dispositifs et d'applications spécifiques. Il convient de noter que les erreurs de CEC peuvent être causées par divers facteurs, notamment les défaillances matérielles, l'interférence du signal, les erreurs de configuration, etc. Par conséquent, les méthodes de règlement de la question peuvent varier selon la situation particulière. Pendant le processus de dépannage, il est utile de tenir compte des facteurs liés au matériel, aux logiciels et à la communication, et de mener une enquête et une vérification étape par étape pour localiser et résoudre les erreurs ECC.

<!-- en PDF p.14; unit 79 -->

#### 2.4.4 Comment gérer les erreurs ERR_PROTOCOL/ERR_F_BNDRY {#244-how-to-handle-err_protocolerr_f_bndry-errors}

<!-- en PDF p.14; unit 80 -->

Cette erreur indique que l'EOT/SOT attendu n'a pas été reçu. SOT et EOT doivent apparaître dans des paires correspondantes. Il est recommandé de vérifier la forme d'onde réelle mesurée. Vérifier les paramètres du protocole : Assurez-vous que les paramètres du protocole pour l'interface MIPI sont corrects et correspondent au protocole de communication entre les appareils. Cela comprend les paramètres pour la fréquence de l'horloge, le délai de la ligne de données, le mode de communication, et plus encore. Se reporter aux spécifications de l'interface MIPI et à la documentation connexe pour s'assurer que la configuration du protocole répond aux exigences. Vérifier l'alimentation électrique : Vérifiez la stabilité de l'alimentation électrique à l'interface MIPI. Assurez-vous que les connexions de la ligne d'alimentation sont normales et que les niveaux de tension d'alimentation sont conformes aux spécifications. Les problèmes de puissance peuvent entraîner des erreurs de communication et des anomalies de protocole. Inspecter les connexions physiques : S'assurer que les connexions physiques à l'interface MIPI sont bonnes. Vérifiez les câbles, connecteurs et joints lâches, endommagés ou mal contactés. Les problèmes liés aux connexions physiques peuvent entraîner des erreurs de transmission de données et des interruptions de communication. Paramètres de chronométrage : Les paramètres de chronométrage de l'interface MIPI sont cruciaux pour la stabilité de la communication. Essayez d'ajuster les paramètres tels que la fréquence des horloges et le délai de la ligne de données pour obtenir une communication plus stable. Cela peut nécessiter de se référer aux spécifications du dispositif et aux recommandations du fabricant pour une optimisation et des ajustements appropriés. Analyser les journaux d'erreurs : Consultez les journaux d'erreurs du système ou du périphérique pour en savoir plus sur les erreurs ERR_PROTOCOL et ERR_F_BNDRY. Les journaux d'erreurs peuvent contenir des informations sur le type d'erreur, l'emplacement et les horodatages, ce qui peut aider à cerner le problème. Utiliser les outils et équipements de débogage : Utiliser les outils et équipements de débogage de l'interface MIPI, tels que les analyseurs logiques, les analyseurs de protocole ou les générateurs de signaux, pour surveiller et analyser les signaux et le processus de communication de l'interface MIPI. Ces outils peuvent fournir des capacités de débogage plus profondes pour aider à localiser et résoudre les erreurs ERR_PROTOCOL et ERR_F_BNDRY.

<!-- en PDF p.15; unit 81 -->

Il est à noter que les erreurs ERR_PROTOCOL et ERR_F_BNDRY peuvent être causées par une variété de raisons, notamment l'inadéquation du protocole, les problèmes de connexion physique et les paramètres de synchronisation incorrects. Par conséquent, les méthodes de règlement des problèmes peuvent varier selon la situation. Dans le processus de dépannage, il est utile de tenir compte des facteurs liés au matériel, aux logiciels et à la communication, et de déboguer et vérifier étape par étape, localiser et résoudre ces erreurs.

<!-- en PDF p.15; unit 82 -->

#### 2.4.5 Les cadres peuvent normalement être reçus, mais parfois des erreurs MIPI {#245-frames-can-be-normally-received-but-occasionally-mipi-errors}

<!-- en PDF p.15; unit 83 -->

En cours

<!-- en PDF p.15; unit 84 -->

Si c'est une erreur MIPI, reportez-vous à la description d'erreur mentionnée ci-dessus. Pour les problèmes liés au signal, il est recommandé d'analyser à partir des signaux matériels. En particulier, si l'erreur MIPI se produit seulement au début de la capture du cadre, il est possible que le capteur émette des signaux MIPI pendant le processus de mise en marche, mais ces signaux ne sont pas conformes au protocole, ce qui entraîne une erreur. Dans ce cas, vous pouvez essayer de modifier le processus comme suit : Placez l'initialisation complète des registres du capteur dans la fonction s_power(). Comme le récepteur MIPI n'a pas encore commencé à recevoir des données à ce stade, il ignorera toutes les données. À la fin de la fonction s_power(), éteignez la sortie du capteur, ce qui équivaut à appeler stop_stream() . Dans les fonctions start_stream() et stop_stream(), activez ou désactivez uniquement la sortie MIPI.

<!-- en PDF p.15; unit 85 -->

#### 2.4.6 Nombre d'erreurs MIPI ou même de panne système {#246-many-mipi-errors-or-even-system-crash}

<!-- en PDF p.15; unit 86 -->

Il peut s'agir d'un cas plus grave de la question décrite à l'article 2.4.5 Capacité de recevoir des images Normalement, mais rencontre occasionnellement des erreurs MIPI. La raison de ce phénomène est que le signal MIPI ne répond pas aux exigences, et certaines erreurs du côté récepteur MIPI sont déclenchées par un niveau, entraînant une tempête d'interruption et, en fin de compte, provoquant l'écrasement du système. Vous pouvez essayer la méthode décrite à 2.4.5 Capable de recevoir des images Normalement, mais parfois rencontre des erreurs MIPI pour voir si elle est efficace.

<!-- en PDF p.15; unit 87 -->

#### 2.4.7 Comment gérer ISP PIC_SIZE_ERROR {#247-how-to-handle-isp-pic_size_error}

<!-- en PDF p.15; unit 88 -->

L'erreur de taille d'image est une erreur de niveau ISP, indiquant que le nombre prévu de lignes et de colonnes n'a pas été reçu. Par conséquent, vérifiez la taille de résolution à tous les niveaux. S'il y a une erreur du niveau précédent (c.-à-d. MIPI), elle doit être résolue en premier. Veuillez vérifier les éléments suivants : Si la fréquence de DDR est trop basse. Lorsque la fréquence de DDR est trop basse, la vitesse de réponse peut ne pas être suffisante, ce qui peut également conduire à cette erreur. Essayez de régler le DDR à la fréquence la plus élevée pour voir si l'erreur persiste :

<!-- en PDF p.15; unit 89 -->

```text
echo performance > /sys/class/devfreq/dmc/governor
```

<!-- en PDF p.16; unit 90 -->

S'il y a une situation dans toute la chaîne des FSI où la résolution du niveau en aval est plus grande que celle du niveau en amont. Vous pouvez utiliser media-ctl -p -d /dev/media0 pour visualiser la structure topologique. La résolution doit satisfaire au capteur de condition == MIPI_DPHY &gt;= isp_sd entrée &gt;= sortie isp_sd. Si vous ne l'avez pas modifié manuellement, la valeur par défaut doit répondre à cette condition. Indique si la taille de résolution de sortie du capteur est correcte. Essayez de réduire la résolution par la force dans le code du pilote. Par exemple, dans ov7251.c, la résolution par défaut est 640x480,

<!-- en PDF p.16; unit 91 -->

```text
static const struct ov7251_mode supported_modes[] = {
          {
                  .width = 640,
                  .height = 480,
```

<!-- en PDF p.16; unit 92 -->

Réduire la largeur et la hauteur, par exemple, à 320x240, et il n'est pas nécessaire de modifier la configuration du registre. Ceci permet de confirmer si la taille de configuration du capteur dépasse la taille réelle de sortie.

<!-- en PDF p.16; unit 93 -->

```text
static const struct ov7251_mode supported_modes[] = {
        {
                .width = 320,
                .height = 240,
```

<!-- en PDF p.16; unit 94 -->

## 3. Obtenir des images Questions connexes {#3-obtaining-image-related-issues}

<!-- en PDF p.16; unit 95 -->

Cette section traite principalement des questions communes liées à la capture d'images.

<!-- en PDF p.16; unit 96 -->

### 3.1 Quelles méthodes sont disponibles pour capturer des images {#31-what-methods-are-available-for-capturing-images}

<!-- en PDF p.16; unit 97 -->

Les pilotes RKISP et RKCIF prennent en charge l'interface v4l2, qui peut être utilisée pour capturer les images comme suit : Utilisez l'outil v4l2-ctl du paquet v4l-utils pour capturer les images. Il est recommandé d'utiliser cet outil d'abord pendant le processus de débogage pour vérifier si les images sortent normalement. L'outil v4l2-ctl peut enregistrer les images capturées dans un fichier, mais il n'interprète pas et n'affiche pas les images. Si l'interprétation est nécessaire, des outils comme mplayer peuvent être utilisés dans les environnements Ubuntu/Debian, et des outils comme 7yuv peuvent être utilisés sur Windows. Pour des informations détaillées sur les outils v4l2-ctl et mplayer, veuillez vous référer au "Rockchip_Developer_Guide_Linux_Camera_CN.pdf". L'outil v4l2-ctl est également livré avec une documentation complète v4l2-ctl --help. Utilisez le programme binaire de démonstration fourni dans la bibliothèque multimédia rockit pour capturer et enregistrer des images.

<!-- en PDF p.17; unit 98 -->

```text
Common commands include:
# Capture raw image
rk_mpi_vi_test -w 1920 -h 1080 -d 0 -c 0 -m 0 -l 10 -n /dev/video0 -f 131076

# Capture yuv image from the mainpath channel and save it to a file. The file
directory is /data/test_0_0_0.bin, which can be opened with tools like 7yuv.
The file name is based on the dev id, pipe id, and chn id.
rk_mpi_vi_test -w 1920 -h 1080 -d 0 -c 0 -m 0 -l 10 -o 1

# Capture yuv image from the mainpath channel, encode it, and write it to a
file. The file is saved in /data/venc_0.bin, and the file name is related to
the chn id.
rk_mpi_vi_test -w 1920 -h 1080 -d 0 -c 0 -m 1 -l 10 -o 1
...
```

<!-- en PDF p.17; unit 99 -->

Pour d'autres démos, consultez la documentation de développement multimédia rockit et utilisez la commande d'aide de démonstration pour apprendre à les utiliser. Aperçu en temps réel. Pendant le développement, si un aperçu en temps réel du flux capturé est nécessaire, la démo simple fournie dans le SDK peut être utilisée.

<!-- en PDF p.17; unit 100 -->

```text
# Use the simple_vi_bind_venc_rtsp demo for real-time preview via rtsp
(configure the board-side IP with tools like vlc or potplayer).
simple_vi_bind_venc_rtsp -I 0 -w 1920 -h 1080 (rtsp://ip/live/0)
```

<!-- en PDF p.17; unit 101 -->

### 3.2 Couleur et luminosité incorrectes dans les images captées {#32-incorrect-color-and-brightness-in-captured-images}

<!-- en PDF p.17; unit 102 -->

Selon le capteur, différentes approches sont nécessaires :

<!-- en PDF p.17; unit 103 -->

1. Si le capteur est en sortie au format RAW RGB, comme RGGB ou BGGR, la 3A (exposition automatique, focalisation automatique et équilibre blanc automatique) doit fonctionner correctement. Vous pouvez consulter les questions connexes de la 3A pour plus de détails. Une fois que vous avez confirmé que le 3A fonctionne correctement, veuillez vérifier à nouveau que le format utilisé pour analyser ou afficher l'image est correct et que les composants UV n'ont pas été inversés.

<!-- en PDF p.17; unit 104 -->

2. Si le capteur est en sortie au format YUV ou RGB comme RGB565 ou RGB888, le FSI (Image Signal Processor) est en mode de contournement. Si la couleur est incorrecte, veuillez vérifier que le format de sortie du capteur est configuré correctement et que les composants UV n'ont pas été inversés. Si tout semble être en ordre, il est recommandé de contacter le fabricant du capteur. Si la luminosité est évidemment fausse, veuillez contacter le fabricant du capteur.

<!-- en PDF p.18; unit 105 -->

### 3.3 Quelle est la topologie du FSI et comment utiliser les médias- {#33-what-is-the-topology-of-isp-and-how-to-use-the-media-}

<!-- en PDF p.18; unit 106 -->

Commande ctl

<!-- en PDF p.18; unit 107 -->

RKISP ou RKCIF peuvent être connectés à plusieurs capteurs, avec multiplexage de division du temps; en même temps, RKISP a également des capacités de recadrage à plusieurs niveaux. Par conséquent, les différents nœuds sont reliés de manière en chaîne, et les paramètres peuvent être configurés séparément pour chacun d'eux en utilisant la commande media-ctl. Pour une utilisation plus complète des médias-ctl, reportez-vous au document "Rockchip_Developer_Guide_Linux_Camera_CN.pdf".

<!-- en PDF p.18; unit 108 -->

#### 3.3.1 Comment connecter plusieurs capteurs pour un FSI {#331-how-to-connect-multiple-sensors-for-an-isp}

<!-- en PDF p.18; unit 109 -->

Plusieurs capteurs peuvent être connectés, mais seulement par le multiplexage de division du temps. En configurant les dts, plusieurs capteurs peuvent être reliés au DPHY MIPI, après quoi le média-ctl peut être utilisé pour basculer entre les capteurs.

<!-- en PDF p.18; unit 110 -->

### 3.4 Les images RAW sont capturées par ISP Identique à la {#34-are-raw-images-captured-by-isp-identical-to-the}

<!-- en PDF p.18; unit 111 -->

Original: ANGLAIS

<!-- en PDF p.18; unit 112 -->

Lorsque le FSI capture des images RAW de capteur (comme RGGB, BGGR) en mode de contournement, il nécessite un alignement de 8 bits. Si la profondeur de bit est inférieure à 8 bits, remplissez le bit bas avec 0, c'est-à-dire : Si l'image originale est de 8 bits ou 16 bits, l'application obtient l'image originale sans remplir Si l'image originale est de 10 bits ou 12 bits, chaque pixel aura des zéros remplis aux bits inférieurs pour le faire 16 bits. Seul le périphérique vidéo correspondant à MP peut afficher des images RAW ; SP ne supporte pas la sortie d'image RAW.

<!-- en PDF p.18; unit 113 -->

### 3.5 Comment produire simultanément les deux chemins (MP, SP) dans les FSI {#35-how-to-simultaneously-output-dual-paths-mp-sp-in-isp}

<!-- en PDF p.18; unit 114 -->

RKISP dispose de sorties doubles via SP et MP, ce qui signifie qu'une seule image du capteur peut être traitée séparément par SP et MP pour la conversion de rainure et de format, puis sortie simultanément. SP et MP ont différentes capacités de traitement vidéo, qui sont détaillées dans le document "Rockchip_Developer_Guide_Linux_Camera_CN.pdf". La sortie simultanée n'est possible que lorsque la sortie SP et MP est en RGB ou en YUV. Si MP affiche des données d'image RAW, SP ne peut pas afficher une image.

<!-- en PDF p.18; unit 115 -->

### 3.6 Le FSI a-t-il une fonction d'amplification {#36-does-isp-have-an-amplification-feature}

<!-- en PDF p.18; unit 116 -->

Cette fonctionnalité est disponible sur le matériel, mais il n'est pas recommandé d'utiliser. Il est également désactivé par défaut dans le pilote.

<!-- en PDF p.19; unit 117 -->

### 3.7 Est-ce que le FSI a une fonction de rotation {#37-does-isp-have-a-rotation-feature}

<!-- en PDF p.19; unit 118 -->

- Non, c'est pas vrai. Si la fonction de rotation est requise, il est recommandé de : Si c'est une opération de retournement ou de miroir, d'abord vérifier si le capteur a cette fonction. Si c'est le cas, utilisez-le directement. C'est la méthode la plus efficace. Si le capteur ne peut pas être utilisé, pensez à utiliser le module RGA. Son code et sa démo sont situés dans le répertoire externe/linux-rga/, et la documentation pertinente peut être trouvée dans le répertoire docs/.

<!-- en PDF p.19; unit 119 -->

### 3.8 Comment saisir des images à échelle grise (GREY) {#38-how-to-capture-grayscale-grey-images}

<!-- en PDF p.19; unit 120 -->

Lorsque le FSI peut afficher YUV, ou lorsque la sortie du capteur est une image à échelle de gris Y8, l'application peut toujours capturer directement des images en utilisant le format V4L2_PIX_FMT_GREY (avec le code FourCC GREY).

<!-- en PDF p.19; unit 121 -->

### 3.9 Comment distinguer MP, SP et BP {#39-how-to-distinguish-mp-sp-and-bp}

<!-- en PDF p.19; unit 122 -->

Vous pouvez inspecter la topologie en utilisant media-ctl -p -d /dev/media0 (s'il y a plusieurs dispositifs multimédias, essayez également /dev/media1, /dev/media2), comme indiqué dans la sortie partielle suivante:

<!-- en PDF p.19; unit 123 -->

```text
# media-ctl -p -d /dev/media0
...
- entity 2: rkisp1_mainpath (1 pad, 1 link)              // Indicates that this
entity is MP (MainPath)
            type Node subtype V4L flags 0
            device node name /dev/video1                 // The corresponding
device node is /dev/video1
        pad0: Sink
                <- "rkisp1-isp-subdev":2 [ENABLED]

- entity 3: rkisp1_selfpath (1 pad, 1 link)              // Indicates that this
entity is SP (SelfPath)
            type Node subtype V4L flags 0
            device node name /dev/video2                 // The corresponding
device node is /dev/video2
        pad0: Sink
                <- "rkisp1-isp-subdev":2 [ENABLED]
...
```

<!-- en PDF p.19; unit 124 -->

Dans certains cas, si la commande media-ctl n'est pas disponible, vous pouvez rechercher via les nœuds /sys/, comme:

<!-- en PDF p.20; unit 125 -->

```text
# grep '' /sys/class/video4linux/video*/name
/sys/class/video4linux/video0/name:stream_cif
/sys/class/video4linux/video1/name:rkisp1_mainpath       # MP node corresponds to
/dev/video1
/sys/class/video4linux/video2/name:rkisp1_selfpath       # SP node corresponds to
/dev/video2
/sys/class/video4linux/video3/name:rkisp1_rawpath
/sys/class/video4linux/video4/name:rkisp1_dmapath
/sys/class/video4linux/video5/name:rkisp1-statistics
/sys/class/video4linux/video6/name:rkisp1-input-params
```

<!-- en PDF p.20; unit 126 -->

Pour les plateformes RV1106 / RV1103, il existe également des canaux de prélèvement pour BP et MP, et des canaux de prélèvement pour BP.

<!-- en PDF p.20; unit 127 -->

```text
# media-ctl -p -d /dev/media1
...
- entity 6: rkisp_mainpath (1 pad, 1 link)
            type Node subtype V4L flags 0
            device node name /dev/video11
        pad0: Sink
                <- "rkisp-isp-subdev":2 [ENABLED]

- entity 12: rkisp_selfpath (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video12
        pad0: Sink
                <- "rkisp-isp-subdev":2 [ENABLED]

- entity 18: rkisp_bypasspath (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video13
        pad0: Sink
                <- "rkisp-isp-subdev":2 [ENABLED]

- entity 24: rkisp_mainpath_4x4sampling (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video14
        pad0: Sink
                <- "rkisp-isp-subdev":2 [ENABLED]

- entity 30: rkisp_bypasspath_4x4sampling (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video15
        pad0: Sink
                <- "rkisp-isp-subdev":2 [ENABLED]
 ...
```

<!-- en PDF p.20; unit 128 -->

### 3.10 Questions de division d'images {#310-image-splitting-issue}

<!-- en PDF p.20; unit 129 -->

Phénomène : Lorsque le canal MIPI est interféré, un problème d'écran de division se produit. Il est également facile à reproduire; il suffit d'interférer avec les données ou les lignes d'horloge du canal MIPI pour obtenir un écran divisé, et la position de la fraction variera à chaque fois.

<!-- en PDF p.21; unit 130 -->

Solution : Il y a deux scénarios : Split écran au démarrage, lorsque le périphérique divise l'écran pendant le démarrage, c'est parce que le périphérique n'a pas été réinitialisé avant d'obtenir l'image (à la fois réinitialiser en douceur et réinitialiser en dur). La remise à zéro de RN6725V1 est indiquée dans la figure ci-dessous:

<!-- en PDF p.21; unit 131 -->

![Figure originale · FR PDF p.21](/docs/rockchip-linux510-camera-troubleshooting/assets/en-p021-figure-01.webp)

```c
ret = rn6752_write(client, 0x80, 0x31);
usleep_range(200, 500);
ret |= rn6752_write(client, 0x80, 0x30);
if (ret)
{
    dev_err(&client->dev, "rn6752 soft reset failed\n");
    return ret;
}
```

<!-- en PDF p.21; unit 132 -->

L'écran de fractionnement pendant l'opération, lorsque l'image est normalement en cours d'exécution et est interféré avec une partie matérielle, il peut également conduire à un écran de fractionnement. Par exemple, le fractionnement de l'écran lors de la connexion à CSI0, mais pas lors de la connexion à CSI1, est dû au fait que son canal CSI0 passe par le module VICP, tandis que CSI1 est directement connecté au module ISP. Cela est dû au fait que le VICP n'a pas permis la fonction de détection d'anomalies d'image. Pour résoudre ce problème, il suffit d'ajouter la fonction de détection d'anomalie au canal CIF. Pour des opérations spécifiques, reportez-vous aux paramètres de remise anormale VICAP.

<!-- en PDF p.21; unit 133 -->

### 3.11 Comment augmenter la fréquence des FSI {#311-how-to-increase-isp-frequency}

<!-- en PDF p.21; unit 134 -->

Sur la plateforme RV1106/RV1103, pour résoudre des problèmes tels que la lente sortie de données, la lenteur du traitement des FSI et le décalage du système dans certains scénarios, il peut être nécessaire d'augmenter la fréquence des FSI. Les mesures suivantes peuvent être prises:

<!-- en PDF p.21; unit 135 -->

```text
# cat /proc/clk/summary | grep isp
        clk_core_isp3p2       1        1        0   339428572          0     0
 50000
        aclk_isp3p2           1        1        0   339428572          0     0
 50000
        hclk_isp3p2           1        1        0   148500000          0     0
 50000
        isp0clk_vicap         2        2        0           0          0     0
 50000
```

<!-- en PDF p.21; unit 136 -->

définir la vitesse clk: echo [clk_name] [rate(Hz)] &gt; /proc/clk/rate Par exemple:

<!-- en PDF p.22; unit 137 -->

```text
# echo clk_core_isp3p2 420000000 > /proc/clk/rate

# cat /proc/clk/summary | grep isp
            aclk_isp3p2           1        1        0   339428572          0
0  50000
            hclk_isp3p2           1        1        0   148500000          0
0  50000
            clk_core_isp3p2       1        1        0   420000000          0
0  50000
            isp0clk_vicap         2        2        0           0          0
0  50000
```

<!-- en PDF p.23; unit 138 -->

## 4. 3A Questions connexes {#4-3a-related-issues}

<!-- en PDF p.23; unit 139 -->

Si le capteur nécessite un réglage 3A, comme lorsque le format de sortie du capteur est RAW BAYER RGB comme RGGB, BGGR, etc., alors le traitement d'image doit être fourni par RKISP. Selon la version de camera_engine_rkaiq, il y a des différences dans la méthode de traitement 3A. Il est recommandé de mettre à niveau la dernière version de camera_engine_rkaiq dans la mesure du possible. Veuillez d'abord confirmer si le module est dans la liste de support, Si il est déjà dans la liste de support, il y aura un fichier json correspondant sous le répertoire media/isp/camera_engine_rkaiq/rkaiq/iqfiles/ Sinon, veuillez lancer une demande de débogage du module à la fenêtre d'affaires.

<!-- en PDF p.23; unit 140 -->

### 4.1 Comment confirmer la version de camera_engine_rkaiq {#41-how-to-confirm-the-version-of-camera_engine_rkaiq}

<!-- en PDF p.23; unit 141 -->

Vérifiez à partir du code source

<!-- en PDF p.23; unit 142 -->

```text
# grep RK_AIQ_VERSION_REAL media/isp/camera_engine_rkaiq/rkaiq/RkAiqVersion.h

#define RK_AIQ_VERSION_REAL_V "v5.0x5.0"
```

<!-- en PDF p.23; unit 143 -->

#### 4.1.1 Comment confirmer la version requise du pilote rkisp noyau pour {#411-how-to-confirm-the-required-rkisp-kernel-driver-version-for}

<!-- en PDF p.23; unit 144 -->

camera_engine_rkaiq

<!-- en PDF p.23; unit 145 -->

Le camera_engine_rkisp nécessite une version spécifique du pilote rkisp du noyau, assurant que le pilote rkisp est à jour. Consultez la version du pilote ISP à partir du code source du noyau

<!-- en PDF p.23; unit 146 -->

```text
# grep RKISP_DRIVER_VERSION drivers/media/platform/rockchip/isp/version.h
```

<!-- en PDF p.23; unit 147 -->

Consultez la version du pilote ISP à partir du registre de noyau

<!-- en PDF p.23; unit 148 -->

```text
  # dmesg | grep "version"

dmesg | grep "version"
[    0.848252] udevd[65]: starting version 3.2.7
[    3.889404] imx415 4-001a: driver version: 00.01.08
[    3.967388] os04a10 4-0036: driver version: 00.01.05
[    4.084418] sc4336 4-0030-3: driver version: 00.01.01
[    4.114867] sc3336 4-0030-1: driver version: 00.01.01
[    4.152066] sc530ai 4-0030: driver version: 00.01.01
[    4.180572] sc200ai 4-0030-6: driver version: 00.01.09
[    4.237776] rkcif rkcif-mipi-lvds: rkcif driver version: v00.02.00
[    4.260419] rkisp rkisp-vir0: rkisp driver version: v02.05.00
```

<!-- en PDF p.24; unit 149 -->

### 4.2 Mise à niveau de camera_engine_rkaiq {#42-upgrading-camera_engine_rkaiq}

<!-- en PDF p.24; unit 150 -->

Le processus comprend trois parties:

<!-- en PDF p.24; unit 151 -->

1. Le camera_engine_rkaiq Situé dans le répertoire media/isp/camera_engine_rkaiq du SDK, il peut être mis à jour directement à l'aide d'outils git ou repo. Il est possible de mettre à jour uniquement ce répertoire sans affecter les autres répertoires du SDK.

<!-- en PDF p.24; unit 152 -->

2. Le noyau doit être mis à niveau en conséquence en fonction des exigences de camera_engine_rkaiq En vérifiant la connexion git dans le répertoire media/isp/camera_engine_rkaiq, vous pouvez trouver le numéro de version du pilote rkisp du noyau qu'il nécessite. Par exemple:

<!-- en PDF p.24; unit 153 -->

```text
 # git log
commit 3d71d22e1e1cc080cd299b914e4e8daac2a58329
Author: ZhongYichong <zyc@rock-chips.com>
Date:   Sun Feb 18 10:17:18 2024 +0800

    release v5.0x5.0

    cherry-pick:
    6227d46 Revert "fastboot: remove rk_aiq_uapi2_sysctl_preInit_tb_info"
    f8efdd6 Revert "fastboot: _first_awb_cfg use pointer replace struct"
```

<!-- en PDF p.24; unit 154 -->

### 4.3 Comment confirmer si 3A fonctionne normalement {#43-how-to-confirm-if-3a-is-working-normally}

<!-- en PDF p.24; unit 155 -->

En saisissant des images pour vérifier si la couleur et l'exposition des images sont normales. En même temps, vérifiez s'il y a un processus en cours nommé rkisp_3A_server en arrière-plan comme suit :

<!-- en PDF p.24; unit 156 -->

```text
# ps -ef | grep rkisp_3A_server
  706 root      9176 S    /usr/bin/rkisp_3A_server --mmedia=/dev/media1
  746 root      2408 S    grep rkisp_3A_server
# pidof rkisp_3A_server
706
```

<!-- en PDF p.24; unit 157 -->

On peut voir que l'ID 706 du processus est rkisp_3A_server.

<!-- en PDF p.24; unit 158 -->

#### 4.3.1 Aucun processus rkisp_3A_server détecté {#431-no-rkisp_3a_server-process-detected}

<!-- en PDF p.24; unit 159 -->

Tout d'abord, confirmez l'existence du fichier exécutable /usr/bin/rkisp_3A_server. Si elle n'existe pas, veuillez vérifier la version et la compilation de camera_engine_rkaiq. Vérifiez les erreurs liées à rkisp_3A dans /var/log/syslog. Si des erreurs sont trouvées, vérifiez l'erreur spécifique et si elle est due à l'incapacité de localiser ou d'inadéquation du fichier IQ du module Sensor (xxx.json). Exécuter rkisp_3A_server --mmedia=/dev/media0 dans le shell (s'il y a plusieurs périphériques /dev/media, sélectionnez celui correspondant à /dev/video) et capturez des images d'un autre shell. Obtenir les informations d'erreur correspondant à rkisp_3A_server.

<!-- en PDF p.25; unit 160 -->

#### 4.3.2 Comment rkisp_3A_server démarre-t-il {#432-how-is-rkisp_3a_server-started}

<!-- en PDF p.25; unit 161 -->

Dans le SDK Linux, le rkisp_3A_server est initié par le script /etc/init.d/S40rkisp_3A et fonctionne en arrière-plan. Si le fichier /etc/init.d/S40rkisp_3A n'est pas trouvé, vérifiez la version de camera_engine_rkisp et le script de compilation du paquet buildroot.

<!-- en PDF p.25; unit 162 -->

#### 4.3.3 Comment déterminer le nom et le chemin du fichier de configuration du capteur IQ {#433-how-to-determine-the-sensor-iq-configuration-file-name-and-path}

<!-- en PDF p.25; unit 163 -->

Le fichier Sensor IQ se compose de trois parties : Type de capteur, comme sc200ai. Nom du module, défini dans les dts, par exemple, sur le tableau rv1106g2 rk evb, le nom est "CMK-OT2115-PC1": rockchip, nom de la caméra-module = "CMK-OT2115-PC1"; Nom du module des lentilles, défini dans les dts, tel que le nom « 30IRC-F16 » suivant : rockchip,camera-module-lens = « 30IRC-F16 »; Dans l'exemple ci-dessus, le nom du fichier iq est : sc200ai_CMK-OT2115-PC1_30IRC-F16.json et il est stocké dans le répertoire /etc/iqfiles/. Notez que cette affaire est sensible.

<!-- en PDF p.25; unit 164 -->

### 4.4 Comment ajuster manuellement l'exposition {#44-how-to-manually-adjust-exposure}

<!-- en PDF p.25; unit 165 -->

Lorsque l'exposition manuelle est requise, le processus rkisp_3A_server doit être mis fin en premier. Ensuite, référez-vous au programme rkisp_demo.cpp ou au code source de librkisp_api.so.

<!-- en PDF p.25; unit 166 -->

### 4.5 Comment activer librkaiq Log {#45-how-to-enable-librkaiq-log}

<!-- en PDF p.25; unit 167 -->

En réglant la variable d'environnement persist_camera_engine_log , les bits correspondants représentent les éléments suivants :

<!-- en PDF p.25; unit 168 -->

```text
bits:    23-20   19-16 15-12  11-8  7-4   3-0
module: [xcore]  [ISP] [AF]   [AWB] [AEC] [NO]

0: error
1: warning
2: info
3: verbose
4: debug
```

<!-- en PDF p.25; unit 169 -->

Par exemple, pour activer les journaux de débogage pour ISP et AWB:

<!-- en PDF p.25; unit 170 -->

```text
# /etc/init.d/S40rkisp_3A stop
# export persist_camera_engine_log=0x040400
# /usr/bin/rkisp_3A_server &
```

<!-- en PDF p.26; unit 171 -->

### 4.6 Comment modifier la résolution dans le fichier IQ du capteur {#46-how-to-modify-resolution-in-sensor-iq-file}

<!-- en PDF p.26; unit 172 -->

Si vous avez déjà un fichier d'effet IQ correspondant au capteur, et si vous devez modifier la résolution de ce fichier pour obtenir un autre fichier IQ avec une résolution différente, vous pouvez suivre ces étapes : Modifier la largeur et la hauteur du champ sensor_calib aux dimensions souhaitées. Recherchez les mots-clés de la résolution originale dans le fichier IQ original et remplacez-les tous par la taille de résolution prévue. Modification du tableau de modules LSC Rechercher lsc_v2 et modifier les tableaux lsc_sect_size_x et lsc_sect_size_y. Chaque élément du tableau lsc_sect_size_x est dst_width / 16, et il y a un total de 16 éléments; chaque élément du tableau lsc_sect_size_y est dst_height / 16, et il y a un total de 16 éléments; Note: En raison de l'existence de plusieurs scénarios (jour, nuit, hdr), tous les lsc_v2 lsc_sect_size_x et lsc_sect_size_y du fichier IQ doivent être modifiés.

<!-- en PDF p.26; unit 173 -->

## 5. Développement d'applications {#5-application-development-related}

<!-- en PDF p.26; unit 174 -->

C Language Reference Demo RK fournit un SDK Linux qui inclut l'outil rkisp_demo et son code source. rkisp_demo est un outil simple pour capturer des images. Comme l'outil v4l2-ctl, rkisp_demo n'affiche pas d'images; il est principalement fourni comme référence pour le code source. Le code source est situé dans le répertoire &lt;SDK&gt;/media/isp/camera_engine_rkaiq/rkisp_demo. Le SDK de la CIB fourni par RK comprend le code source de démonstration d'échantillon et le code source de démonstration simple. La démo échantillon est un programme d'exemple développé par RK basé sur la bibliothèque multimédia rockit et la bibliothèque rkaiq. Il fournit des applications connexes pour différents modules ou fonctions. Le code source est situé dans le répertoire &lt;SDK&gt;/media/samples/exemple:

<!-- en PDF p.26; unit 175 -->

```text
.
├── audio
│   ├── Makefile
│   ├── sample_ai_aenc.c
│   └── sample_ai.c
├── avs
│   ├── Makefile
│   ├── sample_avs.c
│   └── sample_multi_vi_avs.c
├── common
│   ├── fillimage.c
│   ├── isp2.x
```

<!-- en PDF p.27; unit 176 -->

```text
│   ├── isp3.x
│   ├── lib
│   ├── loadbmp.c
│   ├── loadbmp.h
│   ├── Makefile
│   ├── sample_comm_aenc.c
│   ├── sample_comm_ai.c
│   ├── sample_comm_ao.c
│   ├── sample_comm_avs.c
│   ├── sample_comm.c
│   ├── sample_comm.h
│   ├── sample_comm_iva.c
│   ├── sample_comm_ivs.c
│   ├── sample_comm.o
│   ├── sample_comm_rgn.c
│   ├── sample_comm_tde.c
│   ├── sample_comm_venc.c
│   ├── sample_comm_vi.c
│   ├── sample_comm_vo.c
│   ├── sample_comm_vpss.c
├── demo
│   ├── Makefile
│   ├── sample_demo_aiisp.c
│   ├── sample_demo_dual_aiisp.c
│   ├── sample_demo_dual_camera.c
│   ├── sample_demo_dual_camera_wrap.c
│   ├── sample_demo_multi_camera_eptz.c
│   ├── sample_demo_vi_avs_venc.c
│   ├── sample_demo_vi_venc.c
│   └── sample_rv1103_dual_memory_opt.c
├── Makefile
├── out
│   ├── bin
│   └── install_to_userdata
├── test
│   ├── Makefile
│   ├── sample_ai_aenc_adec_ao_stresstest.c
│   ├── sample_avs_stresstest.c
│   ├── sample_demo_aiisp_stresstest.c
│   ├── sample_demo_dual_aiisp_stresstest.c
│   ├── sample_demo_vi_avs_venc_stresstest.c
│   ├── sample_demo_vi_venc_stresstest.c
│   ├── sample_isp_stresstest.c
│   ├── sample_mulit_isp_stresstest.c
│   ├── sample_rgn_stresstest.c
│   ├── sample_venc_stresstest.c
│   ├── sample_vpss_stresstest.c
│   └── source
├── venc
│   ├── Makefile
│   ├── sample_multi_vi_avs_osd_venc.c
│   └── sample_vi_vpss_osd_venc.c
├── vi
│   ├── Makefile
│   ├── sample_multi_vi.c
│   ├── sample_vi.c
```

<!-- en PDF p.28; unit 177 -->

```text
│   └── sample_vi_eis.c
└── vo
    ├── Makefile
    └── sample_vi_vo.c
```

<!-- en PDF p.28; unit 178 -->

Le répertoire de démonstration fournit des exemples d'application, le répertoire de test fournit des exemples d'applications de test de stress. D'autres répertoires sont divisés selon des modules fonctionnels tels que les modules communs, VI, VO, VENC, AUDIO, AVS, etc.

<!-- en PDF p.28; unit 179 -->

## 6. Rapides {#6-fast-boot-related}

<!-- en PDF p.28; unit 180 -->

### 6.1 Modification du DTS {#61-dts-modification}

<!-- en PDF p.28; unit 181 -->

1. Basé sur le schéma matériel de la carte périphérique spécifique, configurer correctement les relations de connexion liées au capteur, les broches de puissance/arrêt et les configurations de domaine de puissance.

<!-- en PDF p.28; unit 182 -->

2. Configurer correctement l'allocation de mémoire de démarrage rapide rkisp_thunderboot, et configurer la taille et l'offset de ramdisk_r et ramdisk_c en fonction de la résolution réelle du capteur et du nombre de tampons de cadre hors ligne VICAP. RV1106 / RV1103:

<!-- en PDF p.28; unit 183 -->

```text
&rkisp_thunderboot {
    /* reg's offset MUST match with RTOS */
    /*
    * vicap, capture raw10, ceil(w*10/8/256)*256*h *4(buf num)
    * e.g. 2304x1296: 0xf30000
    */
 // 2560 x 1440: 0x1248000
    reg = <0x00860000 0x1248000>;

&ramdisk_r {
reg = <0x1aa8000 (10 * 0x00100000)>;
};

&ramdisk_c {
    reg = <0x24a8000 (5 * 0x00100000)>;
};
```

<!-- en PDF p.28; unit 184 -->

RV1103B / RV1106B:

<!-- en PDF p.28; unit 185 -->

```text
&rkisp_thunderboot {
    /* reg's offset MUST match with RTOS */
    /*
     * vicap, capture raw10, ceil(w*10/8/256)*256*h *3(buf num) +
sizeof(rkisp_thunderboot_resmem_head)
     * In RV1103B the size of rkisp_thunderboot_resmem_head is 0x9000, and it
is 0x6000 in RV1103/RV1106
     * e.g. 2688x1520: 0xf96000(raw picture size) + 0x9000 = 0xf9f000
     */
```

<!-- en PDF p.29; unit 186 -->

```text
    reg = <0x00860000 0xf9f000>;
};

&ramdisk_r {
    reg = <0x17ff000 (10 * 0x00100000)>;
};

&ramdisk_c {
    reg = <0x21ff000 (4 * 0x00100000)>;
};
```

<!-- en PDF p.29; unit 187 -->

### 6.2 Pilote du capteur de noyau {#62-kernel-sensor-driver}

<!-- en PDF p.29; unit 188 -->

1. Suivant le document d'orientation "Rockchip_RV1106_RV1103_Quick_Start_Linux_Battery_IPC_Doorbell_CN.md", modifiez le pilote de capteur actuel pour ajouter un code qui supporte la solution de démarrage rapide. Remarque : Dans la solution de démarrage rapide, la séquence du registre Sensor n'est pas configurée dans l'interface de démarrage du flux, seul le registre de démarrage du flux est écrit.

<!-- en PDF p.29; unit 189 -->

```text
static int __sc401ai_start_stream(struct sc401ai *sc401ai)
{
    int ret;

    if (!sc401ai->is_thunderboot) {
        ret = sc401ai_write_array(sc401ai->client, sc401ai->cur_mode->reg_list);
        if (ret)
            return ret;

        /* In case these controls are set before streaming */
        ret = __v4l2_ctrl_handler_setup(&sc401ai->ctrl_handler);
        if (ret)
            return ret;
    }

    // Only write the start stream register.
    return sc401ai_write_reg(sc401ai->client,
                             SC401AI_REG_CTRL_MODE,
                             SC401AI_REG_VALUE_08BIT,
                             SC401AI_MODE_STREAMING);
}
```

<!-- en PDF p.29; unit 190 -->

2. Le pilote du capteur doit configurer correctement l'exposition, le gain et les interfaces VBLANK, sinon des conditions d'écran anormales peuvent survenir.

<!-- en PDF p.29; unit 191 -->

```text
static int sc401ai_set_ctrl(struct v4l2_ctrl *ctrl)
{
    ......

    switch (ctrl->id) {
    case V4L2_CID_EXPOSURE:  // Exposure
        if (sc401ai->cur_mode->hdr_mode == NO_HDR) {
```

<!-- en PDF p.30; unit 192 -->

```text
        val = ctrl->val << 1;
        /* 4 least significant bits of exposure are fractional part */
        ret = sc401ai_write_reg(sc401ai->client,
                                 SC401AI_REG_EXPOSURE_H,
                                 SC401AI_REG_VALUE_08BIT,
                                 SC401AI_FETCH_EXP_H(val));
        ret |= sc401ai_write_reg(sc401ai->client,
                                  SC401AI_REG_EXPOSURE_M,
                                  SC401AI_REG_VALUE_08BIT,
                                  SC401AI_FETCH_EXP_M(val));
        ret |= sc401ai_write_reg(sc401ai->client,
                                  SC401AI_REG_EXPOSURE_L,
                                  SC401AI_REG_VALUE_08BIT,
                                  SC401AI_FETCH_EXP_L(val));
    }
    break;
case V4L2_CID_ANALOGUE_GAIN:  // Analog Gain
    if (sc401ai->cur_mode->hdr_mode == NO_HDR)
        ret = sc401ai_set_gain_reg(sc401ai, ctrl->val);
    break;
case V4L2_CID_VBLANK:  // VBLANK, affects frame rate
    ret = sc401ai_write_reg(sc401ai->client,
                             SC401AI_REG_VTS_H,
                             SC401AI_REG_VALUE_08BIT,
                             (ctrl->val + sc401ai->cur_mode->height)
                             >> 8);
    ret |= sc401ai_write_reg(sc401ai->client,
                              SC401AI_REG_VTS_L,
                              SC401AI_REG_VALUE_08BIT,
                              (ctrl->val + sc401ai->cur_mode->height)
                              & 0xff);
    if (!ret)
        sc401ai->cur_vts = ctrl->val + sc401ai->cur_mode->height;
    sc401ai_modify_fps_info(sc401ai);
    break;
case V4L2_CID_TEST_PATTERN:  // pattern test mode
    ret = sc401ai_enable_test_pattern(sc401ai, ctrl->val);
    break;
case V4L2_CID_HFLIP:  // Horizontal mirror
    ret = sc401ai_read_reg(sc401ai->client, SC401AI_FLIP_MIRROR_REG,
                            SC401AI_REG_VALUE_08BIT, &val);
    ret |= sc401ai_write_reg(sc401ai->client,
                              SC401AI_FLIP_MIRROR_REG,
                              SC401AI_REG_VALUE_08BIT,
                              SC401AI_FETCH_MIRROR(val, ctrl->val));
    break;
case V4L2_CID_VFLIP:  // Vertical flip
    ret = sc401ai_read_reg(sc401ai->client, SC401AI_FLIP_MIRROR_REG,
                            SC401AI_REG_VALUE_08BIT, &val);
    ret |= sc401ai_write_reg(sc401ai->client,
                              SC401AI_FLIP_MIRROR_REG,
                              SC401AI_REG_VALUE_08BIT,
                              SC401AI_FETCH_FLIP(val, ctrl->val));
    break;

    ......
```

<!-- en PDF p.31; unit 193 -->

```text
    }

    pm_runtime_put(&client->dev);
    return ret;
}
```

<!-- en PDF p.31; unit 194 -->

### 6.3 Le pilote du capteur RTT MCU Questions connexes {#63-mcu-rtt-sensor-driver-related-issues}

<!-- en PDF p.31; unit 195 -->

Lors de la mise au point du pilote de capteur RTT, il convient de noter les points suivants:

<!-- en PDF p.31; unit 196 -->

1. Dans le pilote RTT Sensor, la configuration du registre pour les basses et les hautes résolutions ne devrait pas inclure de paramètres pour le MIPI ou des registres qui contrôlent le capteur pour démarrer le flux. Si configuré, il causera une convergence anormale de l'AE pendant la phase RTT. Lorsque vous passez au noyau pour récupérer le flux à l'image haute résolution, il ne sera pas possible de le faire.

<!-- en PDF p.31; unit 197 -->

```text
static const uint8_t g_sc401ai_2560x1440_30fps_reg_table[] = {
    ......
    0x3,  0x36,  0xf9,  0x14,
    // 0x3,  0x01,  0x00,  0x01,  // The 0x0100 register, which used to start
stream of the sensor, should not be configured
    0x3a,
}
```

<!-- en PDF p.31; unit 198 -->

2. Le calcul des valeurs d'exposition et de gain dans le pilote du capteur RTT doit suivre la méthode utilisée dans le pilote du capteur du noyau.

<!-- en PDF p.31; unit 199 -->

### 6.4 Fichiers IQ du capteur {#64-sensor-iq-files}

<!-- en PDF p.31; unit 200 -->

Pour utiliser le bon fichier IQ, convertissez le fichier IQ du format JSON au format BIN comme suit :

<!-- en PDF p.31; unit 201 -->

```text
./media/isp/release_camera_engine_rkaiq_rv1106_arm-rockchip830-linux-
uclibcgnueabihf/host/j2s4b input_json_file output_bin_file
```

<!-- en PDF p.31; unit 202 -->

Pour compiler rapidement après avoir modifié le fichier IQ : Le fichier IQ BIN peut être placé directement dans le répertoire out/media_out/isp_iqfiles,

<!-- en PDF p.31; unit 203 -->

```text
cd output/out/media_out/isp_iqfiles
```

<!-- en PDF p.31; unit 204 -->

Utilisez l'outil j2s4b pour la conversion:

<!-- en PDF p.31; unit 205 -->

```text
../host/j2s4b mis2032_CMK-OT2115-PC1_30IRC-F16.json mis2032_CMK-OT2115-
PC1_30IRC-F16.bin
```

<!-- en PDF p.31; unit 206 -->

Compilez la partition de la méta et flashez le firmware de la partition de la méta:

<!-- en PDF p.31; unit 207 -->

```text
cd -
./build.sh meta
```

<!-- en PDF p.32; unit 208 -->

Vous pouvez aussi pousser le fichier IQ BIN vers le panneau, consulter la documentation SDK, mettre à jour le paramètre de partition de la méta sensor_iq_bin et redémarrer pour prendre effet. Pour la question des premières images montrant le vert dans le flux de démarrage rapide: Considérez la possibilité d'anomalies AWB ou d'exposition, et vous pouvez activer la fonctionnalité earlierAwbAct dans le fichier JSON;

<!-- en PDF p.32; unit 209 -->

```text
"earlierAwbAct": {
  "enable": 1,
  ...
}
```

<!-- en PDF p.32; unit 210 -->

En même temps, désactiver le module CAC:

<!-- en PDF p.32; unit 211 -->

```text
"cac_v11": {
  "SettingPara": {
    "enable": 0,
  }
}
```

<!-- en PDF p.32; unit 212 -->

### 6.5 Résolution de la question {#65-issue-resolution}

<!-- en PDF p.32; unit 213 -->

#### 6.5.1 Erreur de configuration du capteur principal de la caméra non trouvée {#651-not-found-main-camera-sensor-configuration-error}

<!-- en PDF p.32; unit 214 -->

Lors de la compilation du firmware, un problème peut se poser lorsque la configuration du capteur principal de la caméra ne peut être trouvée, comme indiqué ci-dessous:

<!-- en PDF p.32; unit 215 -->

```text
[build_meta.sh:error] Not found main camera sensor config, please add
[support_sensors] in build_meta.sh
```

<!-- en PDF p.32; unit 216 -->

Étapes de résolution : Tout d'abord, vérifiez si le fichier iq existe et assurez-vous que le script build_meta.sh a ajouté le capteur pris en charge. Modifier la configuration du plan de configuration pour définir RK_CAMERA_SENSOR_IQFILES dans le fichier IQ du capteur actuel. Placez le fichier de bin IQ pour le capteur correspondant directement dans le répertoire sortie/sortie/media_out/isp_iqfiles, puis compilez le noyau et le firmware. Re-clasher la partition de démarrage.

<!-- en PDF p.32; unit 217 -->

#### 6.5.2 Problèmes de configuration de la sensibilité à la lumière {#652-light-sensitivity-configuration-issues}

<!-- en PDF p.32; unit 218 -->

Pendant l'opération rtt, l'erreur suivante s'est produite:

<!-- en PDF p.33; unit 219 -->

```text
Meta: ok
## Verified-boot: 0

iq_bin_mode=0
scene(day) frmRate: mode=0, val=25, keep fps
scene(night) frmRate: mode=1, val=25, update fps=15
load iq bin file finished!
gc5603-sensor_0 cur resolution, width 1480, height 832, fps 60!
gc5603-sensor_0 find dst resolution, width 2880, height 1616, fps 15!
[FASTAE]: fps/hts/vts: RTT=[60, 3223, 875], MainAIQ=[15, 3200, 3500]
[AELIB]: fastae: 3.0.5
[FASTAE]: ADC run failed! can't find rk_adc0 device!
Illegal instruction
```

<!-- en PDF p.33; unit 220 -->

Ceci est généralement dû à une erreur dans la configuration de sensibilité de la lumière dans le méta. Les types de sensibilité à la lumière comprennent : sensibilité à la lumière du logiciel, sensibilité à la lumière analogique, sensibilité à la lumière numérique.

<!-- en PDF p.33; unit 221 -->

```text
typedef enum  {
    ALS_TYPE_NONE    = 0,   // Software Light Sensitivity
    ALS_TYPE_ANALOG  = 1,   // Analog Light Sensitivity
    ALS_TYPE_DIGITAL = 2,   // Digital Light Sensitivity
} eALS_TYPE;
```

<!-- en PDF p.33; unit 222 -->

Dans procject/make_meta/sensor_init/xxx_init.c : Configurez le type correct en fonction du type de sensibilité à la lumière sélectionné dans le projet réel.

<!-- en PDF p.33; unit 223 -->

```text
.als_type = ALS_TYPE_ANALOG,
.als_value = FIX2INT16(10.0),
```

<!-- en PDF p.33; unit 224 -->

Remarque : Lors du réglage de la sensibilité à la lumière analogique ALS_TYPE_ANALOG, la configuration de la carte du capteur doit être activée : SDK/sysdrv/source/mcu/rt-thread/bsp/rockchip/xxx_mcu/board/ : CONFIG_RT_USING_SARADC=y Lors du réglage de la sensibilité à la lumière logicielle ALS_TYPE_NONE, la configuration du capteur ne devrait pas être activée: #CONFIG_RT_USING_SARADC n'est pas configurée

<!-- en PDF p.33; unit 225 -->

#### 6.5.3 Crash de noyau {#653-kernel-crash}

<!-- en PDF p.33; unit 226 -->

Après le démarrage de RTT et le démarrage du noyau, il s'écrase à l'exception de rk_csirx_irq1_handler . La raison en est que le pilote hôte a été correctement enregistré, mais pendant la phase d'exploitation RTT, une erreur MIPI se produit. À ce moment, il entre dans l'interruption err1, mais d'ici là, RTT est presque fini, donc RTT éteint l'horloge hôte, entraînant une erreur lors de l'accès au registre pendant l'interruption.

<!-- en PDF p.34; unit 227 -->

```text
[    0.274655] [<b037486c>] (rk_csirx_irq1_handler) from [<b022e2a7>]
(__handle_irq_event_percpu+0x25/0x7e)
        [    0.275490] [<b022e2a7>] (__handle_irq_event_percpu) from [<b022e30f>]
(handle_irq_event_percpu+0xf/0x30)
        [    0.276334] [<b022e30f>] (handle_irq_event_percpu) from [<b022e34b>]
(handle_irq_event+0x1b/0x28)
        [    0.277121] [<b022e34b>] (handle_irq_event) from [<b02300d9>]
(handle_fasteoi_irq+0x57/0x90)
        [    0.277864] [<b02300d9>] (handle_fasteoi_irq) from [<b022df6f>]
(__handle_domain_irq+0x4b/0x64)
        [    0.278630] [<b022df6f>] (__handle_domain_irq) from [<b02ee983>]
(gic_handle_irq+0x41/0x4e)
        [    0.279375] [<b02ee983>] (gic_handle_irq) from [<b0208d13>]
(__irq_svc+0x53/0x7c)
```

<!-- en PDF p.34; unit 228 -->

Solution : Mettre à jour le pilote rkcif pour y inclure la manipulation des exceptions.

<!-- en PDF p.34; unit 229 -->

#### 6.5.4 Comment confirmer l'effet de sortie d'un capteur sans objectif {#654-how-to-confirm-the-output-effect-of-a-sensor-without-a-lens}

<!-- en PDF p.34; unit 230 -->

Lorsque vous confirmez l'effet d'un capteur sans objectif, vous pouvez activer le mode de test de motif pour afficher des barres de couleur ou des images à échelle grise afin de vérifier la qualité de sortie de l'image. Le code du mode patron est ajouté dans l'interface de flux de démarrage, avant de régler le registre de flux de démarrage. Prendre SC200AI comme exemple:

<!-- en PDF p.34; unit 231 -->

```text
#define SC200AI_REG_TEST_PATTERN    0x4501
#define SC200AI_TEST_PATTERN_BIT_MASK   BIT(3)
...
static int sc200ai_enable_test_pattern(struct sc200ai *sc200ai, u32 pattern)
{
    u32 val = 0;
    int ret = 0;

    ret = sc200ai_read_reg(sc200ai->client, SC200AI_REG_TEST_PATTERN,
                           SC200AI_REG_VALUE_08BIT, &val);
    if (pattern)
        val |= SC200AI_TEST_PATTERN_BIT_MASK;
    else
        val &= ~SC200AI_TEST_PATTERN_BIT_MASK;

    ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_TEST_PATTERN,
                             SC200AI_REG_VALUE_08BIT, val);
    return ret;
}

static int sc200ai_set_ctrl(struct v4l2_ctrl *ctrl)
{
    ...
    case V4L2_CID_TEST_PATTERN:
        ret = sc200ai_enable_test_pattern(sc200ai, ctrl->val);
```

<!-- en PDF p.35; unit 232 -->

```text
        break;
    ...
}
```

<!-- en PDF p.35; unit 233 -->

#### 6.5.5 Le noyau imprime en continu MIPI SIZE ERROR après démarrage {#655-kernel-continuously-prints-mipi-size-error-after-booting}

<!-- en PDF p.35; unit 234 -->

Assurez-vous que la largeur et la hauteur d'image réelles configurées pendant la phase RTT sont correctes. Vérifier soigneusement la configuration du registre du capteur en fonction de la description manuelle.

<!-- en PDF p.35; unit 235 -->

#### 6.5.6 Échec de l'arrêt de la décompression: decompress@ff520000 {#656-failed-to-stop-decompress-decompressff520000}

<!-- en PDF p.35; unit 236 -->

Lorsque vous rencontrez "Echec de l'arrêt de la décompress: decompress@ff520000, ret=-119", ce qui indique une défaillance de la décompression du noyau, vous pouvez essayer de résoudre le problème en modifiant la fréquence maximale du nœud spi_nor dans le fichier sysdrv/source/uboot/u- boot/arch/arm/dts/rv1106-evb2.dts, en le réduisant à 100MHz ou moins.

<!-- en PDF p.35; unit 237 -->

```text
&spi nor {
        spi-max-frequency = <125000000> to spi-max-frequency = <100000000>
```

<!-- en PDF p.35; unit 238 -->

#### 6.5.7 Échec de l'arrêt de la décompression: decompress@ff520000, ret=-110 {#657-failed-to-stop-decompress-decompressff520000-ret-110}

<!-- en PDF p.35; unit 239 -->

Lorsque vous rencontrez la situation de décompression du noyau « Échec à l'arrêt de la décompressation : decompress@ff520000, ret=-110 », essayez de modifier la taille du disque et de l'allocateur de mémoire contigu, en veillant à ce qu'aucun d'eux n'est trop grand.

<!-- en PDF p.35; unit 240 -->

#### 6.5.8 Comment définir des applications de démarrage rapide ne pas démarrer automatiquement {#658-how-to-set-fast-boot-applications-not-to-auto-start}

<!-- en PDF p.35; unit 241 -->

Si le script de démarrage du noyau est configuré pour démarrer automatiquement des applications de démarrage rapide au démarrage, il peut parfois causer des inconvénients pendant le développement et le débogage. La commande suivante peut être utilisée pour définir des applications de démarrage rapide et non pas pour démarrer automatiquement.

<!-- en PDF p.35; unit 242 -->

```text
make_meta --update --meta_path /dev/block/by-name/meta --cmdline NoAuto=1
```

<!-- en PDF p.35; unit 243 -->

Activer l'impression de journal AE tout en réglant l'application de démarrage rapide pour ne pas démarrer automatiquement.

<!-- en PDF p.35; unit 244 -->

```text
make_meta --update --meta_path /dev/block/by-name/meta --cmdline "persist_camera_engine_log=0x1ff4 NoAuto=1"
```

<!-- en PDF p.35; unit 245 -->

Remarque : Actuellement, seul RV1106/RV1103/RV1103B/RV1106B SDK prend en charge cette commande.

<!-- en PDF p.36; unit 246 -->

#### 6.5.9 Comment configurer l'impression de la liste des grains pendant le processus de démarrage rapide {#659-how-to-set-up-kernel-log-printing-during-the-fast-boot-process}

<!-- en PDF p.36; unit 247 -->

Méthode 1 : Modifier le loglevel=8 dans les paramètres de démarrage des dts correspondants, recompiler le noyau et flasher le firmware de partition de démarrage. Méthode 2 : Après le démarrage, entrez la commande par le port série

<!-- en PDF p.36; unit 248 -->

```text
make_meta --update --meta_path /dev/block/by-name/meta --cmdline "loglevel=8"
```

<!-- en PDF p.36; unit 249 -->

#### 6.5.10 Comment confirmer si le capteur produit des données à l'avance après {#6510-how-to-confirm-whether-sensor-outputs-data-in-advance-after}

<!-- en PDF p.36; unit 250 -->

RTT bascule vers la configuration de grande image

<!-- en PDF p.36; unit 251 -->

Lorsque RTT passe à une grande séquence d'images, il est nécessaire de confirmer si le capteur commence à produire des données à l'avance. Cela peut être maintenu par spl pendant 1 sans entrer dans le noyau et ensuite mesurer la forme d'onde MIPI liée au capteur à l'aide d'un oscilloscope. cd sysdrv/source/uboot/u-boot:

<!-- en PDF p.36; unit 252 -->

```text
git diff common/spl/spl.c
diff --git a/common/spl/spl.c b/common/spl/spl.c
index 6836796b4e..070388c066 100644
--- a/common/spl/spl.c
+++ b/common/spl/spl.c
@@ -739,4 +739,5 @@ void spl_cleanup_before_jump(struct spl_image_info
*spl_image)

        us = (get_ticks() - gd->sys_start_tick) / 24UL;
        printf("Total: %ld.%ld ms\n\n", us / 1000, us % 1000);
+       while(1);
}
```

<!-- en PDF p.36; unit 253 -->

#### 6.5.11 Comment localiser rapidement les problèmes de cadre hors ligne pendant la démarrage rapide {#6511-how-to-quickly-locate-offline-frame-issues-during-the-fast-boot}

<!-- en PDF p.36; unit 254 -->

Phase

<!-- en PDF p.36; unit 255 -->

Le vicap a réservé un interrupteur de débogage. Après activation, il peut imprimer les interruptions FS/FE des 15 premiers cadres, ainsi que la rotation du tampon et d'autres informations de débogage. Lorsque des erreurs de frame splicing ou frame se produisent, le problème peut être rapidement localisé en analysant les journaux pertinents. Méthode d'activation:

<!-- en PDF p.37; unit 256 -->

```text
diff --git a/drivers/media/platform/rockchip/cif/dev.c
b/drivers/media/platform/rockchip/cif/dev.c
index c3b59414eede3..bb616b1897b58 100644
--- a/drivers/media/platform/rockchip/cif/dev.c
+++ b/drivers/media/platform/rockchip/cif/dev.c
@@ -1957,7 +1957,7 @@ int rkcif_plat_init(struct rkcif_device *cif_dev, struct
device_node *node, int
        cif_dev->sensor_linetime = 0;
        cif_dev->early_line = 0;
        cif_dev->is_thunderboot = false;
-       cif_dev->rdbk_debug = 0;
+       cif_dev->rdbk_debug = 3;

        cif_dev->resume_mode = 0;
        memset(&cif_dev->channels[0].capture_info, 0, sizeof(cif_dev->channels[0].capture_info));
```

<!-- en PDF p.37; unit 257 -->

#### 6.5.12 Comment saisir de petites images à l'étape RTT et vérifier {#6512-how-to-capture-small-images-at-the-rtt-stage-and-check-the}

<!-- en PDF p.37; unit 258 -->

Effets

<!-- en PDF p.37; unit 259 -->

En dts, commentez tous les rkisp, rkcif, et mipi: désactivés csi2_dphy_hw:désactivés csi2_dphy0:désactivés mipi0_csi2:désactivés rkcif:désactivés rkcif_mipi_lvds:désactivés rkcif_mipi_lvds_sditf:désactivés rkisp:désactivés rkisp_vir0:désactivésUtilisez la commande io -rf /tmp/1.yuv -l 393216 0x866000 0 pour enregistrer les petites images, qui ne peuvent enregistrer que les 5 derniers cadres de données. Vous pouvez forcer une modification en réglant fastae_max_run_frame=5

<!-- en PDF p.37; unit 260 -->

```text
[STREAM]: L 0, 1, 0, 0x866000, 783360, 0x45d, 0x8000, tick:59
[STREAM]: L 1, 2, 0, 0x926000, 783360, 0x45d, 0x8000, tick:76
[STREAM]: L 2, 3, 0, 0x9e6000, 783360, 0x45d, 0x8000, tick:87
[STREAM]: L 3, 4, 0, 0xaa6000, 783360, 0x45d, 0x1828, tick:98
[STREAM]: L 4, 5, 0, 0xb66000, 783360, 0x45d, 0x48d, tick:109
```

<!-- en PDF p.37; unit 261 -->

Les adresses telles que 0x866000, 0x926000, etc., représentent les dernières images de données enregistrées pendant l'étape RTT.

<!-- en PDF p.37; unit 262 -->

#### 6.5.13 Anormalité de la couleur de l'image de la première image {#6513-first-frame-image-color-abnormality}

<!-- en PDF p.37; unit 263 -->

Lorsque la première image apparaît trop sombre ou trop verte, elle est généralement due à un fichier IQ incorrect, entraînant une AWB anormale (Équilibre Blanc Automatique) et causant l'anomalie. Dans le log RTT suivant, la luminosité de luma a une très petite valeur, ce qui donne un premier cadre sombre:

<!-- en PDF p.38; unit 264 -->

```text
[FASTTAE]: >>> als type: 1, als value: 0xa0000, night mode: 0
start_stream 278 tick 23
[isp_0]:rk_isr_hw_set_vicap_clk enable is 1
[FASTAE]: set_firstae 1733 tick 23
[STREAM]: L 0, 1, 0, 0x866000, 178r400, 0x2, 0x40, tick:43
[AELIB]: 1,luma=1.0000,setpoint=60.0000,curexp=0.0000,newexp=0.0000,T?
8.0000,G=1.0000,ispG=1.0000,regT=2,regG=64

[STREAM]: L 1, 2, 0, 0x9b80000 1382400, 0x2, 0x40, tick:62
[AELIB]:2,luma=1.0000,setpoint=60.0000,curexp=0.0000,newexp=0.0000,T=0.0000,G=1.0
000,ispG=1.0000 regT=2,regG=64

[STREAM]: L 2, 3, 0, 0xb0a000, 138r400, 0x2, 0x40, tick:80
[AELIB]: 3,luma=1.0000,setpoint=60.0000,curexp=0.0000 ==========fastae is
match===========
```

<!-- en PDF p.38; unit 265 -->

Solution : Vérifiez si le paramètre earlierAwbAct du fichier IQ est activé et configuré correctement. Comme suit:

<!-- en PDF p.38; unit 266 -->

```text
"earlierAwbAct":    {
        "enable":   1,
        "mode": "CALIB_AWB_EARLACT_XYREG_FIXED",
        "xyRegion": [{
        "normal":   [-161, 286, 81, -95],
        "big":  [-161, 286, 112, -125]
        }, {
        "normal":   [-803, -161, 135, -199],
        "big":  [-803, -161, 185, -224]
        }, {
        "normal":   [-1467, -796, 121, -78],
        "big":  [-1559, -796, 136, -93]
        }, {
        "normal":   [-2062, -1535, 65, -130],
        "big":  [-2017, -1535, 130, -130]
        }]
    }
```

<!-- en PDF p.38; unit 267 -->

Remarque : Pour les applications de démarrage rapide, il est nécessaire d'activer la fonction earlierAwbAct dans le JSON pour régler AWB dès que possible. Normalement, AWB prend 2 images pour calculer un résultat. Sans AWB rapide, il utilise la valeur AWB initiale, et le gain WB est 1, ce qui donne une couleur verte. Pour le démarrage rapide, il est nécessaire que lors du réglage, le mode a priori soit activé, le mode AUTO est sélectionné et les paramètres correspondants sont remplis.

<!-- en PDF p.39; unit 268 -->

## 7. AOV liée {#7-aov-related}

<!-- en PDF p.39; unit 269 -->

### 7.1 Comment soutenir le mode de veille matériel de capteur {#71-how-to-support-sensor-hardware-standby-mode}

<!-- en PDF p.39; unit 270 -->

Le mode veille désigne l'état où le capteur, afin de réduire la consommation d'énergie, est en mode veille ou réinitialisation. Mode sommeil Le capteur arrête le flux de données d'image et fonctionne dans un état de faible puissance, en maintenant les valeurs du registre actuel. En prenant SC200AI comme exemple, il y a deux façons d'entrer en mode veille :

<!-- en PDF p.39; unit 271 -->

1. Tirez le PWDN bas, à quel point I2C lire et écrire ne sont pas pris en charge.

<!-- en PDF p.39; unit 272 -->

2. Écrivez le registre de contrôle du flux à 0, auquel point I2C lit et écrit sont pris en charge. Mode de réinitialisation Le capteur arrête le flux de données d'image et fonctionne dans un état de faible puissance, réinitialisant tous les registres. En prenant SC200AI comme exemple, il y a deux façons d'entrer le mode de réinitialisation :

<!-- en PDF p.39; unit 273 -->

1. Tirez le XSHUTDN bas, à quel point I2C lire et écrire ne sont pas pris en charge.

<!-- en PDF p.39; unit 274 -->

2. Écrivez le fichier de réinitialisation soft enable à 1, et ce mode de réinitialisation dure pour 150ns. Mode de veille matérielle : désigne le capteur entrant en mode veille en tirant la broche PWDN bas, fonctionnant ainsi dans un état de faible puissance où I2C n'est pas lisible ou écrivant. En prenant SC200AI comme exemple, dans les dts, le nœud Sensor ajoute l'attribut rockchip,camera- module-stb = &lt;1&gt; pour supporter le mode de veille matérielle. La valeur de cet attribut indique si le mode de secours matériel est supporté, avec 1 signalant le support et 0 signalant aucun support.

<!-- en PDF p.39; unit 275 -->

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

<!-- en PDF p.39; unit 276 -->

Dans l'interface de la sonde du pilote Sensor, il est nécessaire d'ajouter l'analyse pour cette valeur d'attribut pour déterminer si le mode de secours matériel est supporté et pour l'enregistrer dans la variable sc200ai- &gt;standby_hw.

<!-- en PDF p.40; unit 277 -->

Si le mode de veille matérielle est pris en charge, dans l'interface de traitement ioctl, la commande quick_stream va tirer le PWDN GPIO correspondant vers le haut ou vers le bas selon l'état de démarrage et d'arrêt du flux. Pendant le sommeil et le réveil, une commande ioctl v4l2 sera émise pour réinitialiser l'exposition, les registres de gains, etc.

<!-- en PDF p.40; unit 278 -->

```text
    case RKMODULE_SET_QUICK_STREAM:
        stream = *((u32 *)arg);
        if (sc200ai->standby_hw) { // hardware standby
            if (stream) {
                if (!IS_ERR(sc200ai->pwdn_gpio))
                    gpiod_set_value_cansleep(sc200ai->pwdn_gpio, 1);
                ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_ON);

                ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);

                dev_info(&sc200ai->client->dev, "quickstream, streaming on: exit standby mode\n");
                sc200ai->is_standby = false;
            } else {
                ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_SW_STANDBY);

                ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_OFF);

                if (!IS_ERR(sc200ai->pwdn_gpio))
                    gpiod_set_value_cansleep(sc200ai->pwdn_gpio, 0);

                dev_info(&sc200ai->client->dev, "quickstream, streaming off: enter standby mode\n");
                sc200ai->is_standby = true;
            }
        } else {    // software standby
            ...
        }
```

<!-- en PDF p.40; unit 279 -->

Pour de plus amples renseignements, veuillez consulter le pilote SC200AI. Mode de veille logicielle : Le mode de veille logicielle désigne la méthode où, après avoir entré le réveil &amp;, la configuration complète du registre de capteurs est écrite, puis dans l'interface Capteur ioctl, la commande quick_stream est traitée directement pour configurer le mode de réveil &amp; du registre de flux.

<!-- en PDF p.40; unit 280 -->

```text
......
} else {    // software standby
        if (stream) {
            ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_ON);

            ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);
```

<!-- en PDF p.41; unit 281 -->

```text
            dev_info(&sc200ai->client->dev, "quickstream, streaming on: exit soft standby mode\n");
       } else {
           ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                                   SC200AI_REG_VALUE_08BIT,
SC200AI_MODE_SW_STANDBY);

           ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                                    SC200AI_REG_VALUE_08BIT,
SC200AI_MIPI_CTRL_OFF);
           dev_info(&sc200ai->client->dev, "quickstream, streaming off: enter soft standby mode\n");
        }
}
```

<!-- en PDF p.41; unit 282 -->

### 7.2 Contrôle de la lumière de remplissage {#72-controlling-the-fill-light}

<!-- en PDF p.41; unit 283 -->

En mode AOV, il est possible de contrôler la lumière de remplissage. Chaque capteur peut contrôler une lumière de remplissage, et les types de lumières de remplissage PWM et GPIO sont pris en charge. Les paramètres de contrôle sont les suivants:

<!-- en PDF p.41; unit 284 -->

1. Ajouter un nœud light_ctl dans la configuration de la carte DTS, et dans les propriétés du noeud, ajouter les dispositifs de contrôle ou les broches correspondant au PWM et GPIO de la lumière de remplissage en fonction de la connexion matérielle réelle. Voici un exemple : la lumière de remplissage est contrôlée par le périphérique pwm7, avec un index de 0, et le gpio n'est pas utilisé.

<!-- en PDF p.41; unit 285 -->

```text
/ {
    model = "Rockchip RV1106G EVB2 V10 Board";
    compatible = "rockchip,rv1106g-evb2-v10", "rockchip,rv1106";

    chosen {
        bootargs = "loglevel=0 rootfstype=erofs rootflags=dax console=ttyFIQ0 root=/dev/rd0 snd_soc_core.prealloc_buffer_size_kbytes=16 coherent_pool=0 driver_async_probe=dwmmc_rockchip";
    };
    ...
    light_ctrl: light-ctl {
        compatible = "rockchip,light-ctl";
        pwms=<&pwm7 0 25000 0>;
        light-gpios =<&gpio3 RK_PD2 GPIO_ACTIVE_HIGH>;
        rockchip,module-index = <0>;
        status = "okay";
    };
};
```

<!-- en PDF p.41; unit 286 -->

2. Activer la configuration CONFIG_LIGHT_CTL dans les paramètres du noyau.

<!-- en PDF p.41; unit 287 -->

3. Ajouter les interfaces de contrôle pertinentes dans le pilote du capteur.

<!-- en PDF p.41; unit 288 -->

```text
 #include <linux/clk.h>
@@ -40,8 +41,9 @@
 #include "../platform/rockchip/isp/rkisp_tb_helper.h"
```

<!-- en PDF p.42; unit 289 -->

```text
 #include "cam-tb-setup.h"
 #include "cam-sleep-wakeup.h"
+#include "light_ctl.h"

-#define DRIVER_VERSION         KERNEL_VERSION(0, 0x01, 0x09)
+#define DRIVER_VERSION         KERNEL_VERSION(0, 0x01, 0x10)

 #ifndef V4L2_CID_DIGITAL_GAIN
 #define V4L2_CID_DIGITAL_GAIN      V4L2_CID_GAIN
@@ -192,6 +194,7 @@ struct sc200ai {
    bool            is_standby;
    struct preisp_hdrae_exp_s init_hdrae_exp;
    struct cam_sw_info  *cam_sw_inf;
+   struct rk_light_param   light_ctl_param;
 };

 #define to_sc200ai(sd) container_of(sd, struct sc200ai, subdev)
@@ -1191,6 +1194,8 @@ static long sc200ai_ioctl(struct v4l2_subdev *sd,
unsigned int cmd, void *arg)
    u32 i, h, w;
    long ret = 0;
    u32 stream = 0;
+   int rt = 0;
+   struct rk_light_param *light_param;

    switch (cmd) {
    case RKMODULE_GET_MODULE_INFO:
@@ -1238,6 +1243,22 @@ static long sc200ai_ioctl(struct v4l2_subdev *sd,
unsigned int cmd, void *arg)

        stream = *((u32 *)arg);

+       dev_err(&sc200ai->client->dev, "%s: quick_stream = %d\n",
+           __func__, stream);
+       // light control
+       if (stream) {
+           sc200ai->light_ctl_param.light_enable = true;
+           rt = light_ctl_write(sc200ai->module_index,
+                        &sc200ai->light_ctl_param);
+       } else {
+           sc200ai->light_ctl_param.light_enable = false;
+           rt = light_ctl_write(sc200ai->module_index,
+                        &sc200ai->light_ctl_param);
+       }
+
+       dev_err(&sc200ai->client->dev, "%s: light_ctl_write ret:%d\n",
+            __func__, rt);
+
        if (sc200ai->standby_hw) { // hardware standby
            if (stream) {
                if (!IS_ERR(sc200ai->pwdn_gpio))
@@ -1284,6 +1305,18 @@ static long sc200ai_ioctl(struct v4l2_subdev *sd,
unsigned int cmd, void *arg)
        ch_info = (struct rkmodule_channel_info *)arg;
        ret = sc200ai_get_channel_info(sc200ai, ch_info);
        break;
```

<!-- en PDF p.43; unit 290 -->

```text
+
+   case RKCIS_CMD_FLASH_LIGHT_CTRL:
+       light_param = (struct rk_light_param *)arg;
+       dev_err(&sc200ai->client->dev,
+           "%s: RKCIS_CMD_FLASH_LIGHT_CTRL type: %s enable: %s\n",
+           __func__,
+           light_param->light_type == LIGHT_PWM ? "pwm" : "gpio",
+           light_param->light_enable ? "enable" : "disable");
+
+       memcpy(&sc200ai->light_ctl_param, light_param, sizeof(*light_param));
+
+       break;
    default:
        ret = -ENOIOCTLCMD;
        break;
@@ -1304,6 +1337,7 @@ static long sc200ai_compat_ioctl32(struct v4l2_subdev
*sd,
    struct rkmodule_channel_info *ch_info;
    long ret;
    u32 stream = 0;
+   struct rk_light_param *light_param = NULL;

    switch (cmd) {
    case RKMODULE_GET_MODULE_INFO:
@@ -1400,6 +1434,19 @@ static long sc200ai_compat_ioctl32(struct v4l2_subdev
*sd,
        }
        kfree(ch_info);
        break;
+   case RKCIS_CMD_FLASH_LIGHT_CTRL:
+       light_param = kzalloc(sizeof(*light_param), GFP_KERNEL);
+       if (!light_param) {
+           ret = -ENOMEM;
+           return ret;
+       }
+       ret = copy_from_user(light_param, up, sizeof(*light_param));
+       if (!ret)
+           ret = sc200ai_ioctl(sd, cmd, light_param);
+       else
+           ret = -EFAULT;
+       kfree(light_param);
+       break;
    default:
        ret = -ENOIOCTLCMD;
        break;
@@ -1451,6 +1498,10 @@ static int __sc200ai_stop_stream(struct sc200ai
*sc200ai)
        sc200ai->is_first_streamoff = true;
        pm_runtime_put(&sc200ai->client->dev);
    }
+   sc200ai->light_ctl_param.duty_cycle = 0;
+   sc200ai->light_ctl_param.light_enable = false;
+   light_ctl_write(sc200ai->module_index,
+           &sc200ai->light_ctl_param);
    return sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                 SC200AI_REG_VALUE_08BIT, SC200AI_MODE_SW_STANDBY);
```

<!-- en PDF p.44; unit 291 -->

```text
 }
@@ -1973,6 +2024,7 @@ static int sc200ai_initialize_controls(struct sc200ai
*sc200ai)
    sc200ai->subdev.ctrl_handler = handler;
    sc200ai->has_init_exp = false;
    sc200ai->is_standby = false;
+   sc200ai->light_ctl_param.duty_cycle = 0;

    return 0;
```

<!-- en PDF p.44; unit 292 -->

4. Exemple de code d'application:

<!-- en PDF p.44; unit 293 -->

```text
--- a/sample_aov_vi.c
+++ b/sample_aov_vi.c
@@ -572,6 +572,19 @@ int main(int argc, char *argv[]) {
        if (!ctx->vi.bIfQuickStart) {
                RK_MPI_VI_StartPipe(ctx->vi.u32PipeId);
        }
+
+       // Enable VI light
+       VI_LIGHT_CTL_PARAM_S tLightCtlParam;
+       printf("%s - VI_LIGHT_CTL_PARAM_S size:%d\n", __func__,
sizeof(VI_LIGHT_CTL_PARAM_S));
+       memset(&tLightCtlParam, 0, sizeof(tLightCtlParam));
+       tLightCtlParam.light_enable = RK_TRUE;
+       tLightCtlParam.light_type = LIGHT_TYPE_PWM;
+       tLightCtlParam.duty_cycle = 25000;
+       tLightCtlParam.period = 25000;
+       tLightCtlParam.polarity = 0;
+
+       RK_MPI_VI_DevEnableLight(ctx->vi.s32DevId, ctx->vi.s32DevId,
&tLightCtlParam);
+
        if (s32ViFrameMode == 0)
                pthread_create(&vi_thread_id, 0, vi_get_stream, (void *)
(&ctx->vi));
```

<!-- en PDF p.44; unit 294 -->

### 7.3 Document de référence sur le développement de l'AOV {#73-aov-development-reference-document}

<!-- en PDF p.44; unit 295 -->

Pour la documentation détaillée de développement relative à l'AOV, veuillez consulter le « Rockchip_RV1106_Developer_Guide_Linux_AOV_CN.md ».

## Différences de code source {#source-code-differences}

Le texte principal suit sa source linguistique; RU/DE suit la norme EN. Différents fragments de code de l'autre source sont conservés ci-dessous, y compris les différences de commentaires/différences de distribution. Ce sont des exemples indépendants, pas un script exécutable combiné ; les paramètres source n'ont pas été écrasés silencieusement.

**CN PDF p.6 · 28**

```text
# media-ctl -p -d /dev/media0 | tail -n 30
                -> "rkcif_tools_id2":0 []
        pad11: Source
                -> "stream_cif_mipi_id0":0 []
                -> "stream_cif_mipi_id1":0 []
                -> "stream_cif_mipi_id2":0 []
```

**CN PDF p.7 · 29**

```text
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
                [fmt:SBGGR10_1X10/2688x1520@10000/300000 field:none]
                <- "m00_b_sc450ai 4-0030":0 [ENABLED]
        pad1: Source
                -> "rockchip-mipi-csi2":0 [ENABLED]

- entity 63: m00_b_sc450ai 4-0030 (1 pad, 1 link)
             type V4L2 subdev subtype Sensor flags 0
             device node name /dev/v4l-subdev2
        pad0: Source
                [fmt:SBGGR10_1X10/2688x1520@10000/300000 field:none]
                -> "rockchip-csi2-dphy0":0 [ENABLED]
```

**CN PDF p.7 · 33**

```text
+++ b/drivers/media/i2c/sc530ai.c
@@ -1593,8 +1593,8 @@ static int sc530ai_open(struct v4l2_subdev *sd, struct
v4l2_subdev_fh *fh)
 }
 #endif

-#define DST_WIDTH 2880
-#define DST_HEIGHT 1616
+#define DST_WIDTH 2560
+#define DST_HEIGHT 1440
```

**CN PDF p.8 · 37**

```text
# i2ctransfer -f -y 4 w3@0x32 0x43 0x24 0x18

4：代表 IIC 的总线号(对应的可为0,1,2,3...)
w：代表写
3：代表写 3 Byte
0x32：代表 IIC 设备地址
后边三个数据代表要写的数据,这⾥0x4324假如为16bit的寄存器地址，0x18为要写⼊的值。

# i2ctransfer -f -y 4 w1@0x30 0x08 r3

4：代表 IIC 的总线号(对应的可为0,1,2,3...)
w：表⽰写
1：表⽰写 1 Byte
0x30：代表 IIC 设备地址
r：代表读取
3：代表读取 3 Byte

这句代表的意思是从0x30地址上偏移0x08之后读取3个Byte，r后数字表⽰读取的个数。
```

**CN PDF p.14 · 84**

```text
static const struct ov7251_mode supported_modes[] = {
        {
                .width = 640,
                .height = 480,
```

**CN PDF p.15 · 91**

```text
常⻅命令有：
# 取 raw 图
rk_mpi_vi_test -w 1920 -h 1080 -d 0 -c 0 -m 0 -l 10 -n /dev/video0 -f 131076

# 从 mainpath 通道取 yuv 图，并保存在⽂件中。⽂件⽬录 /data/test_0_0_0.bin,可使⽤
7yuv等⼯具打开。⽂件命名根据 dev id， pipe id， chn id相关。
rk_mpi_vi_test -w 1920 -h 1080 -d 0 -c 0 -m 0 -l 10 -o 1

# 从 mainpath 通道取 yuv 图，并并编码，写⽂件。⽂件保存在/data/venc_0.bin,⽂件命名跟
chn id 有关。
rk_mpi_vi_test -w 1920 -h 1080 -d 0 -c 0 -m 1 -l 10 -o 1
...
```

**CN PDF p.15 · 93**

```text
# 使⽤ simple_vi_bind_venc_rtsp demo，通过rtsp 实时预览(使⽤vlc 或 potplayer⼯具配
置板端IP).
simple_vi_bind_venc_rtsp -I 0 -w 1920 -h 1080 (rtsp://ip/live/0)
```

**CN PDF p.17 · 116**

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
...
```

**CN PDF p.17 · 118**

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

**CN PDF p.20 · 134**

```text
#grep RK_AIQ_VERSION_REAL media/isp/camera_engine_rkaiq/rkaiq/RkAiqVersion.h

#define RK_AIQ_VERSION_REAL_V "v5.0x5.0"
```

**CN PDF p.20 · 139**

```text
  # dmesg  | grep "version"

dmesg | grep "version"
[    0.848252] udevd[65]: starting version 3.2.7
[    3.889404] imx415 4-001a: driver version: 00.01.08
[    3.967388] os04a10 4-0036: driver version: 00.01.05
[    4.084418] sc4336 4-0030-3: driver version: 00.01.01
[    4.114867] sc3336 4-0030-1: driver version: 00.01.01
[    4.152066] sc530ai 4-0030: driver version: 00.01.01
[    4.180572] sc200ai 4-0030-6: driver version: 00.01.09
[    4.237776] rkcif rkcif-mipi-lvds: rkcif driver version: v00.02.00
[    4.260419] rkisp rkisp-vir0: rkisp driver version: v02.05.00
```

**CN PDF p.24 · 166**

```text
.
├── audio
│   ├── Makefile
│   ├── sample_ai_aenc.c
│   └── sample_ai.c
├── avs
│   ├── Makefile
│   ├── sample_avs.c
│   └── sample_multi_vi_avs.c
├── common
│   ├── fillimage.c
│   ├── isp2.x
│   ├── isp3.x
│   ├── lib
│   ├── loadbmp.c
│   ├── loadbmp.h
│   ├── Makefile
│   ├── sample_comm_aenc.c
│   ├── sample_comm_ai.c
│   ├── sample_comm_ao.c
│   ├── sample_comm_avs.c
│   ├── sample_comm.c
│   ├── sample_comm.h
│   ├── sample_comm_iva.c
│   ├── sample_comm_ivs.c
│   ├── sample_comm.o
│   ├── sample_comm_rgn.c
│   ├── sample_comm_tde.c
│   ├── sample_comm_venc.c
│   ├── sample_comm_vi.c
│   ├── sample_comm_vo.c
│   ├── sample_comm_vpss.c
├── demo
│   ├── Makefile
│   ├── sample_demo_aiisp.c
│   ├── sample_demo_dual_aiisp.c
│   ├── sample_demo_dual_camera.c
```

**CN PDF p.25 · 167**

```text
│   ├── sample_demo_dual_camera_wrap.c
│   ├── sample_demo_multi_camera_eptz.c
│   ├── sample_demo_vi_avs_venc.c
│   ├── sample_demo_vi_venc.c
│   └── sample_rv1103_dual_memory_opt.c
├── Makefile
├── out
│   ├── bin
│   └── install_to_userdata
├── test
│   ├── Makefile
│   ├── sample_ai_aenc_adec_ao_stresstest.c
│   ├── sample_avs_stresstest.c
│   ├── sample_demo_aiisp_stresstest.c
│   ├── sample_demo_dual_aiisp_stresstest.c
│   ├── sample_demo_vi_avs_venc_stresstest.c
│   ├── sample_demo_vi_venc_stresstest.c
│   ├── sample_isp_stresstest.c
│   ├── sample_mulit_isp_stresstest.c
│   ├── sample_rgn_stresstest.c
│   ├── sample_venc_stresstest.c
│   ├── sample_vpss_stresstest.c
│   └── source
├── venc
│   ├── Makefile
│   ├── sample_multi_vi_avs_osd_venc.c
│   └── sample_vi_vpss_osd_venc.c
├── vi
│   ├── Makefile
│   ├── sample_multi_vi.c
│   ├── sample_vi.c
│   └── sample_vi_eis.c
└── vo
    ├── Makefile
    └── sample_vi_vo.c
```

**CN PDF p.26 · 175**

```text
&rkisp_thunderboot {
    /* reg's offset MUST match with RTOS */
    /*
     * vicap, capture raw10, ceil(w*10/8/256)*256*h *3(buf num) +
sizeof(rkisp_thunderboot_resmem_head)
     * In RV1103B the size of rkisp_thunderboot_resmem_head is 0x9000, and it
is 0x6000 in RV1103/RV1106
     * e.g. 2688x1520: 0xf96000(raw picture size) + 0x9000 = 0xf9f000
     */
    reg = <0x00860000 0xf9f000>;
};

&ramdisk_r {
    reg = <0x17ff000 (10 * 0x00100000)>;
};

&ramdisk_c {
    reg = <0x21ff000 (4 * 0x00100000)>;
};
```

**CN PDF p.27 · 178**

```text
static int __sc401ai_start_stream(struct sc401ai *sc401ai)
{
    int ret;

    if (!sc401ai->is_thunderboot) {
        ret = sc401ai_write_array(sc401ai->client, sc401ai->cur_mode->reg_list);
        if (ret)
            return ret;

        /* In case these controls are set before streaming */
        ret = __v4l2_ctrl_handler_setup(&sc401ai->ctrl_handler);
        if (ret)
            return ret;
    }

    // 仅写⼊起流寄存器。
    return sc401ai_write_reg(sc401ai->client,
                SC401AI_REG_CTRL_MODE,
                SC401AI_REG_VALUE_08BIT,
                SC401AI_MODE_STREAMING);
}
```

**CN PDF p.27 · 180**

```text
static int sc401ai_set_ctrl(struct v4l2_ctrl *ctrl)
{
    ......

    switch (ctrl->id) {
    case V4L2_CID_EXPOSURE: // 曝光
        if (sc401ai->cur_mode->hdr_mode == NO_HDR) {
            val = ctrl->val << 1;
            /* 4 least significant bits of expsoure are fractional part */
            ret = sc401ai_write_reg(sc401ai->client,
                        SC401AI_REG_EXPOSURE_H,
                        SC401AI_REG_VALUE_08BIT,
                        SC401AI_FETCH_EXP_H(val));
            ret |= sc401ai_write_reg(sc401ai->client,
                         SC401AI_REG_EXPOSURE_M,
                         SC401AI_REG_VALUE_08BIT,
                         SC401AI_FETCH_EXP_M(val));
            ret |= sc401ai_write_reg(sc401ai->client,
                         SC401AI_REG_EXPOSURE_L,
                         SC401AI_REG_VALUE_08BIT,
                         SC401AI_FETCH_EXP_L(val));
```

**CN PDF p.28 · 181**

```text
        }
        break;
    case V4L2_CID_ANALOGUE_GAIN:    //模拟Gain
        if (sc401ai->cur_mode->hdr_mode == NO_HDR)
            ret = sc401ai_set_gain_reg(sc401ai, ctrl->val);
        break;
    case V4L2_CID_VBLANK:       // VBLANK, 影响帧率
        ret = sc401ai_write_reg(sc401ai->client,
                    SC401AI_REG_VTS_H,
                    SC401AI_REG_VALUE_08BIT,
                    (ctrl->val + sc401ai->cur_mode->height)
                    >> 8);
        ret |= sc401ai_write_reg(sc401ai->client,
                     SC401AI_REG_VTS_L,
                     SC401AI_REG_VALUE_08BIT,
                     (ctrl->val + sc401ai->cur_mode->height)
                     & 0xff);
        if (!ret)
            sc401ai->cur_vts = ctrl->val + sc401ai->cur_mode->height;
        sc401ai_modify_fps_info(sc401ai);
        break;
    case V4L2_CID_TEST_PATTERN: // pattern 测试模式
        ret = sc401ai_enable_test_pattern(sc401ai, ctrl->val);
        break;
    case V4L2_CID_HFLIP:    // ⽔平镜像
        ret = sc401ai_read_reg(sc401ai->client, SC401AI_FLIP_MIRROR_REG,
                       SC401AI_REG_VALUE_08BIT, &val);
        ret |= sc401ai_write_reg(sc401ai->client,
                     SC401AI_FLIP_MIRROR_REG,
                     SC401AI_REG_VALUE_08BIT,
                     SC401AI_FETCH_MIRROR(val, ctrl->val));
        break;
    case V4L2_CID_VFLIP:    // 垂直翻转
        ret = sc401ai_read_reg(sc401ai->client, SC401AI_FLIP_MIRROR_REG,
                       SC401AI_REG_VALUE_08BIT, &val);
        ret |= sc401ai_write_reg(sc401ai->client,
                     SC401AI_FLIP_MIRROR_REG,
                     SC401AI_REG_VALUE_08BIT,
                     SC401AI_FETCH_FLIP(val, ctrl->val));
        break;

      ......
    }

    pm_runtime_put(&client->dev);
    return ret;
}
```

**CN PDF p.29 · 185**

```text
static const uint8_t g_sc401ai_2560x1440_30fps_reg_table[] = {
    ......
    0x3,  0x36,  0xf9,  0x14,
    // 0x3,  0x01,  0x00,  0x01,    // 0x0100 寄存器起流控制寄存器不能配置
    0x3a,
}
```

**CN PDF p.29 · 189**

```text
./media/isp/release_camera_engine_rkaiq_rv1106_arm-rockchip830-linux-
uclibcgnueabihf/host/j2s4b   json⽂件   bin⽂件
```

**CN PDF p.29 · 197**

```text
"earlierAwbAct ":{
    "enable":   1,
    ......
```

* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *

```text
"cac_v11":  {
                "SettingPara":  {
                    "enable":   0,
            }
```

**CN PDF p.30 · 207**

```text
Meta: ok
## Verified-boot: 0

iq_bin_mode=0
scene(day) frmRate: mode=0, val=25, keep fps
scene(night) frmRate: mode=1, val=25, update fps=15
load iq bin file finished!
gc5603-sensor_0 cur resulotion, width 1480, height 832, fps 60!
gc5603-sensor_0 find dst resulotion, width 2880, height 1616, fps 15!
[FASTAE]: fps/hts/vts: RTT=[60, 3223, 875], MainAIQ=[15, 3200, 3500]
[AELIB]: fastae: 3.0.5
[FASTAE]: ADC run failed! can't find rk_adc0 device!
Illegal instruction
```

**CN PDF p.30 · 209**

```text
typedef enum  {
    ALS_TYPE_NONE    = 0,   // 软光敏
    ALS_TYPE_ANALOG  = 1,   // 模拟光敏
    ALS_TYPE_DIGITAL = 2,   // 数字光敏
} eALS_TYPE;
```

**CN PDF p.31 · 219**

```text
#define SC200AI_REG_TEST_PATTERN    0x4501
#define SC200AI_TEST_PATTERN_BIT_MASK   BIT(3)
...
static int sc200ai_enable_test_pattern(struct sc200ai *sc200ai, u32 pattern)
```

**CN PDF p.32 · 220**

```text
{
    u32 val = 0;
    int ret = 0;

    ret = sc200ai_read_reg(sc200ai->client, SC200AI_REG_TEST_PATTERN,
                   SC200AI_REG_VALUE_08BIT, &val);
    if (pattern)
        val |= SC200AI_TEST_PATTERN_BIT_MASK;
    else
        val &= ~SC200AI_TEST_PATTERN_BIT_MASK;

    ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_TEST_PATTERN,
                 SC200AI_REG_VALUE_08BIT, val);
    return ret;
}

static int sc200ai_set_ctrl(struct v4l2_ctrl *ctrl)
{
    ...
    case V4L2_CID_TEST_PATTERN:
        ret = sc200ai_enable_test_pattern(sc200ai, ctrl->val);
        break;
    ...
}
```

**CN PDF p.32 · 225**

```text
&spi nor {
        spi-max-frequency = <125000000> 为 spi-max-frequency = <100000000>
```

**CN PDF p.36 · 262**

```text
case RKMODULE_SET_QUICK_STREAM:
```

**CN PDF p.37 · 263**

```text
        stream = *((u32 *)arg);
        if (sc200ai->standby_hw) { // hardware standby
            if (stream) {
                if (!IS_ERR(sc200ai->pwdn_gpio))
                    gpiod_set_value_cansleep(sc200ai->pwdn_gpio, 1);
                ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_ON);

                ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);

                dev_info(&sc200ai->client->dev, "quickstream, streaming on: exit standby mode\n");
                sc200ai->is_standby = false;
            } else {
                ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_SW_STANDBY);

                ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_OFF);

                if (!IS_ERR(sc200ai->pwdn_gpio))
                    gpiod_set_value_cansleep(sc200ai->pwdn_gpio, 0);

                dev_info(&sc200ai->client->dev, "quickstream, streaming off: enter standby mode\n");
                sc200ai->is_standby = true;
            }
        } else {    // software standby
            ...
        }
```

**CN PDF p.37 · 265**

```text
......
} else {    // software standby
        if (stream) {
            ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_ON);

            ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);
            dev_info(&sc200ai->client->dev, "quickstream, streaming on: exit soft standby mode\n");
       } else {
           ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                                   SC200AI_REG_VALUE_08BIT,
SC200AI_MODE_SW_STANDBY);

           ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
```

**CN PDF p.38 · 266**

```text
                                    SC200AI_REG_VALUE_08BIT,
SC200AI_MIPI_CTRL_OFF);
           dev_info(&sc200ai->client->dev, "quickstream, streaming off: enter soft standby mode\n");
        }
}
```

**CN PDF p.38 · 273**

```text
 #include <linux/clk.h>
@@ -40,8 +41,9 @@
 #include "../platform/rockchip/isp/rkisp_tb_helper.h"
 #include "cam-tb-setup.h"
 #include "cam-sleep-wakeup.h"
+#include "light_ctl.h"

-#define DRIVER_VERSION         KERNEL_VERSION(0, 0x01, 0x09)
+#define DRIVER_VERSION         KERNEL_VERSION(0, 0x01, 0x10)

 #ifndef V4L2_CID_DIGITAL_GAIN
 #define V4L2_CID_DIGITAL_GAIN      V4L2_CID_GAIN
@@ -192,6 +194,7 @@ struct sc200ai {
    bool            is_standby;
```

**CN PDF p.39 · 274**

```text
    struct preisp_hdrae_exp_s init_hdrae_exp;
    struct cam_sw_info  *cam_sw_inf;
+   struct rk_light_param   light_ctl_param;
 };

 #define to_sc200ai(sd) container_of(sd, struct sc200ai, subdev)
@@ -1191,6 +1194,8 @@ static long sc200ai_ioctl(struct v4l2_subdev *sd,
unsigned int cmd, void *arg)
    u32 i, h, w;
    long ret = 0;
    u32 stream = 0;
+   int rt = 0;
+   struct rk_light_param *light_param;

    switch (cmd) {
    case RKMODULE_GET_MODULE_INFO:
@@ -1238,6 +1243,22 @@ static long sc200ai_ioctl(struct v4l2_subdev *sd,
unsigned int cmd, void *arg)

        stream = *((u32 *)arg);

+       dev_err(&sc200ai->client->dev, "%s: quick_stream = %d\n",
+           __func__, stream);
+       // light control
+       if (stream) {
+           sc200ai->light_ctl_param.light_enable = true;
+           rt = light_ctl_write(sc200ai->module_index,
+                        &sc200ai->light_ctl_param);
+       } else {
+           sc200ai->light_ctl_param.light_enable = false;
+           rt = light_ctl_write(sc200ai->module_index,
+                        &sc200ai->light_ctl_param);
+       }
+
+       dev_err(&sc200ai->client->dev, "%s: light_ctl_write ret:%d\n",
+            __func__, rt);
+
        if (sc200ai->standby_hw) { // hardware standby
            if (stream) {
                if (!IS_ERR(sc200ai->pwdn_gpio))
@@ -1284,6 +1305,18 @@ static long sc200ai_ioctl(struct v4l2_subdev *sd,
unsigned int cmd, void *arg)
        ch_info = (struct rkmodule_channel_info *)arg;
        ret = sc200ai_get_channel_info(sc200ai, ch_info);
        break;
+
+   case RKCIS_CMD_FLASH_LIGHT_CTRL:
+       light_param = (struct rk_light_param *)arg;
+       dev_err(&sc200ai->client->dev,
+           "%s: RKCIS_CMD_FLASH_LIGHT_CTRL type: %s enable: %s\n",
+           __func__,
+           light_param->light_type == LIGHT_PWM ? "pwm" : "gpio",
+           light_param->light_enable ? "enable" : "disable");
+
+       memcpy(&sc200ai->light_ctl_param, light_param, sizeof(*light_param));
+
```

**CN PDF p.40 · 275**

```text
+       break;
    default:
        ret = -ENOIOCTLCMD;
        break;
@@ -1304,6 +1337,7 @@ static long sc200ai_compat_ioctl32(struct v4l2_subdev
*sd,
    struct rkmodule_channel_info *ch_info;
    long ret;
    u32 stream = 0;
+   struct rk_light_param *light_param = NULL;

    switch (cmd) {
    case RKMODULE_GET_MODULE_INFO:
@@ -1400,6 +1434,19 @@ static long sc200ai_compat_ioctl32(struct v4l2_subdev
*sd,
        }
        kfree(ch_info);
        break;
+   case RKCIS_CMD_FLASH_LIGHT_CTRL:
+       light_param = kzalloc(sizeof(*light_param), GFP_KERNEL);
+       if (!light_param) {
+           ret = -ENOMEM;
+           return ret;
+       }
+       ret = copy_from_user(light_param, up, sizeof(*light_param));
+       if (!ret)
+           ret = sc200ai_ioctl(sd, cmd, light_param);
+       else
+           ret = -EFAULT;
+       kfree(light_param);
+       break;
    default:
        ret = -ENOIOCTLCMD;
        break;
@@ -1451,6 +1498,10 @@ static int __sc200ai_stop_stream(struct sc200ai
*sc200ai)
        sc200ai->is_first_streamoff = true;
        pm_runtime_put(&sc200ai->client->dev);
    }
+   sc200ai->light_ctl_param.duty_cycle = 0;
+   sc200ai->light_ctl_param.light_enable = false;
+   light_ctl_write(sc200ai->module_index,
+           &sc200ai->light_ctl_param);
    return sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                 SC200AI_REG_VALUE_08BIT, SC200AI_MODE_SW_STANDBY);
 }
@@ -1973,6 +2024,7 @@ static int sc200ai_initialize_controls(struct sc200ai
*sc200ai)
    sc200ai->subdev.ctrl_handler = handler;
    sc200ai->has_init_exp = false;
    sc200ai->is_standby = false;
+   sc200ai->light_ctl_param.duty_cycle = 0;

    return 0;
```

{% endraw %}
