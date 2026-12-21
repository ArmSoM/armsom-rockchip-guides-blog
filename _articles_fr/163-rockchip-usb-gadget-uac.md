---
title: 'Rockchip USB Gadget UAC: Configuration audio, tests et descripteurs de périphérique'
description: 'Rockchip USB Gadget UAC: Configuration audio, tests et descripteurs de périphérique — V1.3.1'
excerpt: 'Rockchip USB Gadget UAC: Configuration audio, tests et descripteurs de périphérique'
translation_key: 163-rockchip-usb-gadget-uac
slug: 163-rockchip-usb-gadget-uac
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- UAC
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip USB Gadget UAC: Configuration audio, tests et descripteurs de périphérique

Référence de la plate-forme ArmSoM de chinois RK-KF-YF-098 V1.3.1. La source couvre les puces Rockchip sauf les MCU et Linux 4.4 ou plus tard; cela n'établit pas l'adaptation de chaque carte ArmSoM. Vérifier la carte, SoC, SDK/BSP, les patchs du noyau, l'interface USB et le codec. Les journaux/tests sont des exemples sources, et non des mesures ArmSoM; aucune validation matérielle n'a été effectuée. Seul un PDF chinois a été fourni; toutes les langues utilisent ses chiffres originaux.

Ambiguïtés de source conservées: Full/High Speed est écrit comme 12/480 MHz; 176 kHz comme 1056 octets; 60×24×96 kHz comme 132 Mbit/s; période SOF comme 128us. Ces unités/calculs nécessitent une vérification et non un remplacement silencieux. Le paragraphe de volume Kernel-5.10 indique uvc_app tandis que d'autres passages disent uac_app. Vérifier les limitations de l'unité de fonctionnalités de Windows UAC2 contre les défauts de nouveau-kernel dans le BSP réel. Exemples supprimer les liens de configuration et de commutation des fonctions USB, potentiellement interrompre ADB; aucun n'a été exécuté.

Préface technique de la source : UAC1/UAC2 prend en charge l'enregistrement/le playback de base ; UAC1 Legacy a besoin d'une vraie carte son et supporte la lecture seulement ; Source Audio prend en charge l'enregistrement seulement avec 15 taux d'échantillonnage. Sélectionnez selon les besoins du produit. Les boutons physiques pour le volume/mouton nécessitent un contrôle HID supplémentaire, non supporté par le SDK décrit dans la source. Références pour le développement:

`Kernel/Documentation/usb/gadget-testing.txt` — 6. Fonction HID

`Kernel/Documentation/ABI/testing/configfs-usb-gadget-hid`

Spécification de la classe de périphériques audio de bus série universelle pour les appareils audio de base — 8 prise en charge HID dans les appareils audio de base

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

## 1. Configuration UAC du noyau {#1-kernel-uac-configuration}

### 1.1 Le noyau associé s'engage {#11-related-kernel-commits}

Mettre à jour le code Kernel-5.10 UAC1/UAC2 pour au moins le commit suivant pour toutes les fonctionnalités.

```text
usb: gadget: u_audio: add uevent for ppm compensation
```

Pour le noyau-4.4/4.19 UAC1/UAC2, vérifiez d'abord que le noyau comprend la série de patchs suivante. Si les correctifs sont absents, signalez le problème par l'intermédiaire de Rockchip Redmine ou contactez l'auteur du document source. Liste des lots :

```text
usb: gadget: f_uac1: set baInterfaceNr of ac_header_desc dynamically
usb: gadget: u_audio: fix dev_dbg information
usb: gadget: f_uac: fix volume control to uevent
usb: gadget: u_audio: disable eps when usb disconnect
usb: gadget: u_audio: add uevent for ppm compensation
usb: gadget: f_uac: update maxpacket in function bind
usb: gadget: f_uac: add pktsize calculating at setting playback srate
usb: gadget: f_uac: add volume and mute feature unit
UPSTREAM: usb: gadget: f_uac2: fix packet size calculation
usb: gadget: u_audio: fix the risk of strcpy out of bounds
usb: gadget: f_uac1: disable IN/OUT ep if unused
usb: gadget: u_audio: add uevent for set_alt and set_srate
FROMLIST: usb: gadget: f_uac*: Support multiple sampling rates
FROMLIST: usb: gadget: f_uac*: Reduce code duplication
FROMLIST: usb: gadget: f_uac1: Fix endpoint reading
```

### 1.2 Configuration connexe {#12-related-configuration}

CONFIG_USB_CONFIGFS_F_UAC1 permet UAC1; CONFIG_USB_CONFIGFS_F_UAC2 permet UAC2; CONFIG_USB_CONFIGFS_F_UAC1_LEGACY permet UAC1 Legacy; CONFIG_USB_CONFIGFS_F_ACC est nécessaire par Source Audio; CONFIG_USB_CONFIGFS_F_AUDIO_SRC permet Source Audio.

### 1.3 Documents connexes {#13-related-documents}

`Documentation/usb/gadget_configfs.txt`

`Documentation/usb/gadget-testing.txt`

`Documentation/ABI/testing/configfs-usb-gadget-uac1`

`Documentation/ABI/testing/configfs-usb-gadget-uac1_legacy`

`Documentation/ABI/testing/configfs-usb-gadget-uac2`

### 1.4 Liste de soutien {#14-support-list}

Tableau 1-1. Les caractéristiques du périphérique UAC1/UAC2 sur Rockchip.

| Fonction | Contrôle des événements | Taux d'échantillonnage multiples | Nombreuses chaînes | Unité de fonctions | Synchronisation de l'horloge |
| --- | --- | --- | --- | --- | --- |
| UAC1 | YES | YES | YES | YES | YES |
| UAC2 | YES | YES | YES | YES | YES |

[1] Le contrôle Uevent signifie que le noyau envoie des événements de démarrage/arrêt UAC, de débit d'échantillon et de volume à l'espace utilisateur uac_app pour contrôler la carte son; voir Uevent. [2] Le contrôle du volume de l'unité de fonctionnalités UAC2 est incompatible avec Windows. Activez-le pour UAC1 et désactivez-le pour UAC2; voir UAC Utilisation. [3] La synchronisation de l'horloge ajuste dynamiquement la fréquence audio-horloge pour synchroniser les horloges USB et audio-appareils. Dans la source SDK, seul RV1126-Linux-4.19 supporte cette option; voir la compensation PPM.

## 2. Utilisation et essais de UAC1/UAC2 {#2-uac1uac2-usage-and-tests}

### 2.1 Informations UAC1 {#21-uac1-information}

Norme Audio USB Classe 1 (1998) : la source décrit un maximum de 24 bits/96 kHz, alors que la norme elle-même n'impose aucune limite de taux d'échantillonnage. La classe 1 est liée à la vitesse maximale d'USB 1, indiquée comme 12 MHz dans la source. Un paquet est envoyé chaque milliseconde, avec un maximum de 1023 octets. Deux canaux × 24 bits × 96000 Hz = 4608000 bits/s ou 576 octets/ms, dans cette limite.

La source indique qu'un taux commun plus élevé tel que 176 kHz nécessite 1056 octets, dépassant la limite du paquet. Win, OSX et Linux support Class 1 nativement : pas d'installation de pilote, plug-and-play, deux canaux à 24 bits/96 kHz. Rockchip UAC1 implémente la spécification de classe audio USB 1.0 avec capture et lecture et n'a pas besoin de carte sonore physique. Il définit bInterval=4. Défauts : Haute vitesse ; lecture/capture 48 KHz ; deux canaux chacun ; 16 bits chacun. [1] Audio 1.0 prédate USB 2.0 et n'a pas de concept de Haute vitesse. Les règles empiriques, telles que le paramètre isochrone bInterval=4, permettent une vitesse élevée sur des OS particuliers. La source signale l'opération sur différentes plateformes et une meilleure compatibilité que UAC2 sur les versions Windows. [2] Interfaces de noyau configurent le taux d'échantillonnage, les canaux et la profondeur des bits; voir UAC Utilisation.

### 2.2 Informations UAC2 {#22-uac2-information}

USB Audio Class 2 (2009) prend en charge en outre 32 bits et des taux communs au-dessus de 96 kHz. Il utilise la vitesse élevée, indiquée comme 480 MHz dans la source, nécessitant USB 2 ou 3. À 40 reprises, la vitesse maximale, l'enregistrement de 60 canaux × 24 bits × 96 kHz (132 Mbit/s dans la source) est décrit comme possible. La source ne décrit pas de limite de résolution de lecture et de compatibilité avec la classe 1. OSX 10.6.4 et Linux ont des pilotes de classe 2 depuis mi-2010, supportant jusqu'à 384 kHz. Microsoft manquait initialement de UAC2; une mise à jour Windows 10 en avril 2017 a ajouté des pilotes natifs. Windows plus vieux nécessite un pilote tiers. Rockchip UAC2 implémente la classe audio 2.0, capture/jouage sans carte sonore physique. Défauts : Haute vitesse ; lecture/capture 48 KHz et deux canaux.

Le support Native Windows UAC2 commence avec Windows 10 version 1703. [2] Windows et Linux répondent à des événements audio légèrement différemment et nécessitent une gestion de compatibilité; Linux se comporte comme Android. [3] Windows se souvient des pilotes de périphérique: après les modifications de configuration, de préférence désinstaller le pilote afin qu'il détecte le périphérique. [4] Interfaces de noyau configurent le taux, les canaux et la profondeur; voir UAC Utilisation.

### 2.3 Utilisation des UAC {#23-uac-usage}

La configuration et la fonctionnalité de Rockchip UAC1/UAC2 sont largement identiques; la compatibilité et le protocole diffèrent. Ajouter CONFIG_USB_CONFIGFS_F_UAC1=y pour UAC1 ou CONFIG_USB_CONFIGFS_F_UAC2=y pour UAC2 au fichier defconfig du noyau. configfs Linux : exemple de script Kernel-4.4/4.19 suit.

```text
#!/bin/sh

UAC=uac2

USB_ATTRIBUTE=0x409
USB_GROUP=rockchip
USB_SKELETON=b.1

CONFIGFS_DIR=/sys/kernel/config
USB_CONFIGFS_DIR=${CONFIGFS_DIR}/usb_gadget/${USB_GROUP}
USB_STRINGS_DIR=${USB_CONFIGFS_DIR}/strings/${USB_ATTRIBUTE}
USB_FUNCTIONS_DIR=${USB_CONFIGFS_DIR}/functions
USB_CONFIGS_DIR=${USB_CONFIGFS_DIR}/configs/${USB_SKELETON}

function_init()
{
    mkdir ${USB_FUNCTIONS_DIR}/${UAC}.gs0
}

configfs_init()
{
    echo "Debug: configfs_init"
    mkdir /dev/usb-ffs

    mount -t configfs none ${CONFIGFS_DIR}
    mkdir ${USB_CONFIGFS_DIR} -m 0770
    echo 0x2207 > ${USB_CONFIGFS_DIR}/idVendor
    echo 0x0310 > ${USB_CONFIGFS_DIR}/bcdDevice
    echo 0x0200 > ${USB_CONFIGFS_DIR}/bcdUSB
    mkdir ${USB_STRINGS_DIR}   -m 0770
    SERIAL=`cat /proc/cpuinfo | grep Serial | awk '{print $3}'`
    if [ -z $SERIAL ];then
        SERIAL=0123456789ABCDEF
    fi
    echo $SERIAL > ${USB_STRINGS_DIR}/serialnumber
    echo "rockchip"  > ${USB_STRINGS_DIR}/manufacturer
    echo "uac-test"  > ${USB_STRINGS_DIR}/product

    function_init

    mkdir ${USB_CONFIGS_DIR}  -m 0770
    mkdir ${USB_CONFIGS_DIR}/strings/${USB_ATTRIBUTE}  -m 0770
}

parameter_init()
{
    if [ "$UAC" == "uac2" ]; then
        CONFIG_STRING=uac2
        echo "parameter_init ${CONFIG_STRING}"
    elif [ "$UAC" == "uac1" ];then
        CONFIG_STRING=uac1
        echo "parameter_init ${CONFIG_STRING}"
    else
        echo "parameter_init ${UAC} is invalid"
    fi
}

config_init()
{
    UAC_GS0=${USB_FUNCTIONS_DIR}/$1.gs0
    echo 3 > ${UAC_GS0}/p_chmask
    echo 2 > ${UAC_GS0}/p_ssize
    echo 8000,16000,44100,48000 > ${UAC_GS0}/p_srate
    echo ${FU} > ${UAC_GS0}/p_feature_unit
    echo 3 > ${UAC_GS0}/c_chmask
    echo 2 > ${UAC_GS0}/c_ssize
    echo 8000,16000,44100,48000 > ${UAC_GS0}/c_srate
    echo ${FU} > ${UAC_GS0}/c_feature_unit
}

syslink_function()
{
    ln -s ${USB_FUNCTIONS_DIR}/$1 ${USB_CONFIGS_DIR}/f${USB_FUNCTIONS_CNT}
    let USB_FUNCTIONS_CNT=USB_FUNCTIONS_CNT+1
}

bind_functions()
{
    USB_FUNCTIONS_CNT=1

    if [ "$UAC" == "uac2" ]; then
        syslink_function uac2.gs0
    elif [ "$UAC" == "uac1" ];then
        syslink_function uac1.gs0
    else
        echo "parameter_init ${UAC} is invalid"
    fi

    echo ${CONFIG_STRING} > ${USB_CONFIGS_DIR}/strings/${USB_ATTRIBUTE}/configuration
}

program_kill()
{
    P_PID=`ps | grep $1 | grep -v grep | awk '{print $1}'`
    test -z ${P_PID} || kill -9 ${P_PID}
}

usb_device_stop()
{
    echo "none" > ${USB_CONFIGFS_DIR}/UDC
    program_kill adbd
    program_kill mtp-server
    ls ${USB_CONFIGS_DIR} | grep f[0-9] | xargs -I {} rm ${USB_CONFIGS_DIR}/{}
}

case "$1" in
start)
    echo "usb_config in $1"
    DIR=$(cd `dirname $0`; pwd)
    parameter_init
    if [ -z $CONFIG_STRING ]; then
        echo "$0: no function be selected"
        exit 0
    fi
    test -d ${USB_CONFIGFS_DIR} || configfs_init
    echo 0x0019 > ${USB_CONFIGFS_DIR}/idProduct
    config_init
    bind_functions
    sleep 1
    UDC=`ls /sys/class/udc/| awk '{print $1}'`
    echo $UDC > ${USB_CONFIGFS_DIR}/UDC
    ;;
stop)
    usb_device_stop
    ;;
restart|reload)
    # Do restart usb by udev
    echo "USB_FORCE_CHANGED" >> /tmp/.usb_config
    usb_device_stop
    sleep 1
    $0 start
    # Don't forget to clear "USB_FORCE_CHANGED"
    sed -i "/USB_FORCE_CHANGED/d" /tmp/.usb_config
    ;;
*)
    echo "Usage: $0 {start|stop|restart}"
    exit 1
esac

exit 0
```

[1] Exécutez le redémarrage uac.sh pour passer à UAC1/UAC2. [2] ${UAC} sélectionne UAC1 ou UAC2. [3] Définissez idProduct pour le produit sans entrer en collision avec ses autres ID USB. [4] Windows cache les pilotes de périphérique; après avoir changé de configuration, désinstallez le pilote pour la détection. Kernel-5.10 intègre la configuration dans /oem/usr/bin/usb_config.sh:

```text
[...]

uac1_device_config()
{
  UAC=$1
  mkdir ${USB_FUNCTIONS_DIR}/${UAC}.gs0
  UAC_GS0=${USB_FUNCTIONS_DIR}/${UAC}.gs0
  echo 3 > ${UAC_GS0}/p_chmask
  echo 2 > ${UAC_GS0}/p_ssize
  echo 1 > ${UAC_GS0}/p_mute_present
  echo 1 > ${UAC_GS0}/p_volume_present
  echo -5120 > ${UAC_GS0}/p_volume_min #-20db min must > -96db
  echo 8000,16000,44100,48000 > ${UAC_GS0}/p_srate

  echo 3 > ${UAC_GS0}/c_chmask
  echo 2 > ${UAC_GS0}/c_ssize
  echo 4 > ${UAC_GS0}/req_number
  echo 1 > ${UAC_GS0}/c_mute_present
  echo 1 > ${UAC_GS0}/c_volume_present
  echo -3200 > ${UAC_GS0}/c_volume_min #-12.5db
  echo 0 > ${UAC_GS0}/c_volume_max   #0db
  echo 32 > ${UAC_GS0}/c_volume_res #0.125db
  echo 8000,16000,44100,48000 > ${UAC_GS0}/c_srate

  ln -s ${UAC_GS0} ${USB_CONFIGS_DIR}/f2
}
uac2_device_config()
{
  UAC=$1
  mkdir ${USB_FUNCTIONS_DIR}/${UAC}.gs0
  UAC_GS0=${USB_FUNCTIONS_DIR}/${UAC}.gs0
  echo 3 > ${UAC_GS0}/p_chmask
  echo 2 > ${UAC_GS0}/p_ssize
  echo 1 > ${UAC_GS0}/p_mute_present
  echo 1 > ${UAC_GS0}/p_volume_present
  echo -5120 > ${UAC_GS0}/p_volume_min #-20db min must > -96db
  echo 8000,16000,44100,48000 > ${UAC_GS0}/p_srate

  echo 3 > ${UAC_GS0}/c_chmask
  echo 2 > ${UAC_GS0}/c_ssize
  echo 4 > ${UAC_GS0}/req_number
  echo 1 > ${UAC_GS0}/c_mute_present
  echo 1 > ${UAC_GS0}/c_volume_present
  echo -3200 > ${UAC_GS0}/c_volume_min #-12.5db
  echo 0 > ${UAC_GS0}/c_volume_max   #0db
  echo 32 > ${UAC_GS0}/c_volume_res #0.125db
  echo 8000,16000,44100,48000 > ${UAC_GS0}/c_srate

  ln -s ${UAC_GS0} ${USB_CONFIGS_DIR}/f2
}

[...]
```

#### 2.3.1 Paramètres {#231-parameters}

Le répertoire de fonctions Kernel-4.4/4.19 UAC1/UAC2 expose ces interfaces de paramètres :

```text
[root@RV1126_RV1109:/sys/kernel/config/usb_gadget/rockchip/functions/uac1.gs0]# ls
c_chmask        c_srate  p_chmask        p_srate  req_number
c_feature_unit  c_ssize  p_feature_unit  p_ssize
```

c signifie capture sur la carte son virtuelle USB, correspondant à la lecture de l'hôte; p signifie lecture de la carte virtuelle, correspondant à l'enregistrement de l'hôte. Ces chaînes sont indépendantes. Taux d'échantillonnage : p_srate/c_srate par défaut à un seul taux de 48000; les taux multiples sont séparés par des virgules, p.ex. `echo 8000,16000,44100,48000 > ${UAC_GS0}/c_srate`. Chaîne : c_chmask/p_chmask par défaut à 3 (stério); plusieurs canaux ou désactivation d'une direction sont pris en charge. Pour un appareil d'enregistrement 5.1 sans lecture : `echo 0x3F > p_chmask`, puis `echo 0 > c_chmask`. Profondeur du bit: p_ssize/c_ssize par défaut à 2 octets (16 bits). Volume: c_feature_unit/p_feature_unit par défaut à 0 (arrêt); écrire 1 permet le contrôle.

Le contrôle du volume de l'unité de fonctionnalités UAC2 est incompatible avec Windows, donc activez-le pour UAC1 et désactivez-le pour UAC2. req_number est le nombre de tampons que le pilote UAC soumet au contrôleur USB. USB permet AUCUNE DATA paquets quand un périphérique isochrone n'a pas de données préparées, mais macOS est incompatible avec ce comportement. Sous une charge élevée de CPU, l'augmentation de req_number augmente le tamponnage et la compatibilité OS. Le répertoire de fonctions Kernel-5.10 diffère du 4.4/4.19 comme suit:

```text
#ls /sys/kernel/config/usb_gadget/rockchip/functions/uac1.gs0/
c_chmask          p_ssize           p_volume_max      c_volume_max
c_srate           req_number        p_volume_res      c_volume_res
c_ssize           p_mute_present    c_mute_present    function_name
p_chmask          p_volume_present  c_volume_present
p_srate           p_volume_min      c_volume_min
```

Le volume/mute permet de changer les nœuds de c_feature_unit/p_feature_unit vers p_mute_present/p_volume_present et c_mute_present/c_volume_present. Le noyau permet le volume/muet par défaut; le SDK uac_app n'a pas besoin de les contrôler par défaut. MIN_DB/MAX_DB/RES_DB changement à -100 dB/0 dB/1 dB. Les nœuds p_volume_max/p_volume_min/p_volume_res et c_volume_max/c_volume_min/c_volume_res permettent aux produits d'adapter les valeurs à leur codec. [1] Adapter uac_app pour que le curseur PC contrôle la sortie de codec plus linéairement; Voir les contrôles de volume taperés audio Windows [2] L'appareil signale MIN_DB/MAX_DB pendant le dénombrement; le PC map slider 0/100 à ces paramètres.

#### 2.3.2 Uévé {#232-uevent}

Pour un démarrage/arrêt audio précis, plusieurs débits d'échantillons et un contrôle de volume, l'espace utilisateur uac_app doit recevoir et répondre aux événements du noyau. Uevents avise l'espace utilisateur ; surveille le noeud uac et extrait les chaînes de clés. Début/arrêt :

```text
g_audio_work: sent uac uevent USB_STATE=SET_INTERFACE STREAM_DIRECTION=IN STREAM_STATE=OFF
g_audio_work: sent uac uevent USB_STATE=SET_INTERFACE STREAM_DIRECTION=OUT STREAM_STATE=ON
```

Taux d'échantillonnage multiples:

```text
g_audio_work: sent uac uevent USB_STATE=SET_SAMPLE_RATE STREAM_DIRECTION=OUT SAMPLE_RATE=44100
```

Volume/muet:

```text
g_audio_work: sent uac uevent USB_STATE=SET_VOLUME STREAM_DIRECTION=IN VOLUME=-1154
g_audio_work: sent uac uevent USB_STATE=SET_VOLUME STREAM_DIRECTION=IN VOLUME=-350
g_audio_work: sent uac uevent USB_STATE=SET_VOLUME STREAM_DIRECTION=IN VOLUME=0
g_audio_work: sent uac uevent USB_STATE=SET_VOLUME STREAM_DIRECTION=IN VOLUME=1739
g_audio_work: sent uac uevent USB_STATE=SET_VOLUME STREAM_DIRECTION=IN VOLUME=2612
```

[1] IN signifie enregistrement hôte; OUT signifie lecture hôte. [2] Kernel-4.4/4.19 UAC1/UAC2 convertit la valeur de contrôle du volume brut de PC en un pourcentage et la déclare en uac_app par uevent. [3] Kernel-5.10 rapporte la valeur de PC brut directement; uvc_app (orthographe source) doit la convertir en la valeur de codec dB en utilisant la formule de référence suivante:

```text
// volume control 与 db 的转换公式
#define VOLUME_USB_TO_DB(v_usb) (v_usb <= 0x7FFF) ? v_usb : (-(((rt_int16_t)0xFFFF - v_usb) + 1))

// uac_app 将 db 转化为⾳量的⽅法
P：百分⽐；a：当前⾳量分⻉值；m：最⼤⾳量分⻉值
P = 10 ^ [(a - m)/10]
a = 10 * lg(P) + m
```

#### 2.3.3 Indemnisation en PPM {#233-ppm-compensation}

Le timing USB vient de l'hôte, tandis que le timing codec vient du périphérique. Les horloges indépendantes provoquent la perte de données audio, considérées comme des messages périodiques de sous-exécution/overrun d'ALSA. La compensation PPM compare les paquets SOF d'hôte envoyés chaque 128us (valeur source) avec le temps du système, calcule la différence PPM sur un intervalle et la rapporte par uevent:

```text
g_audio_work: sent uac uevent USB_STATE=SET_AUDIO_CLK PPM=12
g_audio_work: sent uac uevent USB_STATE=SET_AUDIO_CLK PPM=-1
```

PPM est calculé en continu pendant que USB est connecté. Userspace écoute les valeurs uevent et ajuste l'horloge de codec par son interface. L'estimation devient plus stable au fil du temps; en général, aucune nouvelle valeur PPM n'est signalée après dix minutes. Une déconnexion USB redémarre le comptage SOF : PPM retourne à 0 avant de se fixer à une nouvelle valeur. Les demandes sans exigences strictes en temps réel peuvent ignorer les rapports de rémunération.

#### 2.3.4 Compatibilité {#234-compatibility}

Pour UAC2 sous Windows, désactiver le contrôle du volume en réglant c_feature_unit et p_feature_unit à 0; sinon Windows ne peut pas charger correctement le pilote UAC2. Tableau 2-1: Support du système hôte pour le contrôle du volume UAC.

|  | Windows10 | Linux(ubuntu) | MacOS |
| --- | --- | --- | --- |
| UAC1 | Pris en charge | Non pris en charge | Pris en charge |
| UAC2 | Défaut de pilote | Non pris en charge | Pris en charge |

### 2.4 Essais UAC {#24-uac-tests}

UAC1 et UAC2 utilisent des procédures d'essai identiques; UAC1 est l'exemple. Après une configuration réussie, connectez USB au PC. Il devrait reconnaître l'audio USB comme indiqué dans les figures 2-1 (Windows), 2-2 (sortie Ubuntu) et 2-3 (entrée Ubuntu).

![Chiffre source — PDF p16](/docs/rockchip-usb-gadget-uac/assets/cn-p016-figure-01.webp)

Figure 2-1. Classe audio USB Windows 1.

![Chiffre source — PDF p17](/assets/localized/figures/en/8903b8389a72e376f41b.webp)

Graphique 2-2. Sortie Ubuntu USB Audio Class 1.

![Chiffre source — PDF p17](/assets/localized/figures/en/9b5367fec920c54b5cf8.webp)

Graphique 2-3. Entrée Ubuntu USB Audio Classe 1. Le dénombrement de RK3308 UART enregistre le résultat du recensement de UAC1 comme suit:

```text
dwc2 ff400000.usb: new device is high-speed
dwc2 ff400000.usb: new address 19
android_work: sent uevent USB_STATE=CONNECTED
configfs-gadget gadget: high-speed config #1: b
android_work: sent uevent USB_STATE=CONFIGURED
```

Inspectez les informations de la carte son UAC1. Dans cet exemple, c'est card2 (UAC1Gadget), avec le nœud de lecture pcmC2D0p et capture le noeud pcmC2D0c.

```text
# cat /proc/asound/cards
 0 [rockchiprk3308v]: rockchip_rk3308 - rockchip,rk3308-vad
                      rockchip,rk3308-vad
 1 [rockchiprk3308p]: rockchip_rk3308 - rockchip,rk3308-pcm
                      rockchip,rk3308-pcm
 2 [UAC1Gadget     ]: UAC1_Gadget - UAC1_Gadget
                      UAC1_Gadget 0
 7 [Loopback       ]: Loopback - Loopback
                      Loopback 1

# ls -lh /proc/asound/card2
-r--r--r--    1 root     root           0 Dec 31 19:14 id
dr-xr-xr-x    3 root     root           0 Dec 31 19:14 pcm0c
dr-xr-xr-x    3 root     root           0 Dec 31 19:14 pcm0p

# ls /dev/snd/
controlC0  controlC7  pcmC1D0c   pcmC2D0p   pcmC7D1c
controlC1  pcmC0D0c   pcmC1D0p   pcmC7D0c   pcmC7D1p
controlC2  pcmC0D0p   pcmC2D0c   pcmC7D0p   timer
```

#### 2.4.1 Essais UAC Windows {#241-windows-uac-tests}

Ouvrez les paramètres sonores de Windows et sélectionnez USB Audio en sortie et entrée/microphone, comme dans la figure 2-4.

![Chiffre source — PDF p19](/assets/localized/figures/en/4a960f1f9c8be3d48c89.webp)

Graphique 2-4. Paramètres audio de Windows. Pour tester la lecture de Windows UAC1, exécutez la commande suivante via RK3308 UART :

```text
arecord -f dat -t wav -r 48000 -c 2 -D hw:2,0 | aplay -f dat -r 48000 -c 2 -D hw:0,0
```

La commande enregistre la carte2 (USB Audio) et joue via la carte locale0. Lecture de musique sur Windows; RK3308 la sortie en temps réel. Pour le test d'enregistrement de Windows UAC1, préparez un son jouable en utilisant la poussée ADB ou arecord : 48 KHz, deux canaux, 16 bits.

Par exemple, exécutez arecord via RK3308 UART pour enregistrer test.wav:

```text
arecord -f dat -t wav -r 48000 -c 2 -D hw:2,0 /tmp/test.wav
```

Après avoir enregistré test.wav, exécutez la commande d'enregistrement UAC1 :

```text
aplay /tmp/test.wav -c 2 -r 48000 -D hw:2,0
```

Ensuite, utilisez le enregistreur de voix Windows intégré pour enregistrer l'enregistrement, comme dans la figure 2-5.

![Chiffre source — PDF p20](/assets/localized/figures/en/97b25989ff7244d475c7.webp)

Graphique 2-5. Enregistreur vocal Windows. Alternativement, surveillez l'enregistrement en temps réel : Paramètres sonores → Panneau de configuration du son → Enregistrement → Propriétés → Écouter ; activer Écouter cet appareil et sélectionner l'enceinte de lecture. Voir figures 2-6 et 2-7.

![Chiffre source — PDF p21](/docs/rockchip-usb-gadget-uac/assets/cn-p021-figure-01.webp)

Graphique 2-6. Moniteur d'enregistrement Windows, étape 1.

![Chiffre source — PDF p22](/docs/rockchip-usb-gadget-uac/assets/cn-p022-figure-01.webp)

Graphique 2-7. Moniteur d'enregistrement Windows, étape 2.

#### 2.4.2 Essais Ubuntu UAC {#242-ubuntu-uac-tests}

Ouvrez les paramètres de son Ubuntu et sélectionnez USB Audio à la fois en sortie et en entrée/microphone; voir les figures 2-8 et 2-9.

![Chiffre source — PDF p23](/assets/localized/figures/en/8903b8389a72e376f41b.webp)

Graphique 2-8. Paramètres de sortie audio Ubuntu.

![Chiffre source — PDF p23](/assets/localized/figures/en/9b5367fec920c54b5cf8.webp)

Graphique 2-9. Paramètres d'entrée audio Ubuntu. Pour tester la lecture de UAC1, lancez cette commande via RK3308 UART :

```text
arecord -f dat -t wav -r 48000 -c 2 -D hw:2,0 | aplay -f dat -r 48000 -c 2 -D hw:0,0
```

La commande enregistre la carte2 (USB Audio) et joue par la carte locale0. Jouez de la musique sur Ubuntu et RK3308 la sortie en temps réel. Pour l'enregistrement, préparez le lecteur 48 KHz, deux canaux, audio 16 bits en utilisant la poussée ADB ou arecord. Exemple : sauvegarde test.wav avec arecord via RK3308 UART.

```text
arecord -f dat -t wav -r 48000 -c 2 -D hw:2,0 /tmp/test.wav
```

Après avoir enregistré test.wav, exécutez la commande d'enregistrement UAC1 :

```text
aplay /tmp/test.wav -c 2 -r 48000 -D hw:2,0
```

Après avoir exécuté la commande, ouvrez un enregistreur Ubuntu tel que l'audace pour le test. Installer l'audace avec :

```text
sudo apt install audacity
```

La figure 2-10 montre l'interface d'enregistrement de l'audace.

![Chiffre source — PDF p24](/docs/rockchip-usb-gadget-uac/assets/cn-p024-figure-01.webp)

Graphique 2-10. L'audace de Ubuntu.

## 3. Utilisation et essais de UAC1 Legacy {#3-uac1-legacy-usage-and-tests}

### 3.1 Utilisation du legacy UAC1 {#31-uac1-legacy-usage}

Significations par défaut du paramètre : audio_buf_size est la taille du tampon audio, 48000; fn_cap est capture PCM `/dev/snd/pcmC0D0c`; fn_cntl est le périphérique de contrôle `/dev/snd/controlC0`; fn_play est lecture PCM `/dev/snd/pcmC0D0p`; req_buf_size est la taille du tampon de demande ISO OUT, 200; req_count est le nombre de demandes ISO OUT, 256.

Rockchip UAC1 Legacy implémente la classe audio 1.0 mais prend en charge la lecture uniquement et nécessite une carte sonore physique, par défaut /dev/snd/pcmC0D0p. Défauts : Haute Vitesse, lecture 48 KHz (non configurable), deux canaux (non configurable), 16 bits. Ajouter CONFIG_USB_CONFIGFS_F_UAC1_LEGACY=y au noyau defconfig. Exemple de configuration RK3308 EVB:

```text
mount -t configfs none /sys/kernel/config
mkdir /sys/kernel/config/usb_gadget/rockchip  -m 0770
echo 0x2207 > /sys/kernel/config/usb_gadget/rockchip/idVendor
echo 0x0019 > /sys/kernel/config/usb_gadget/rockchip/idProduct
echo 0x0100 > /sys/kernel/config/usb_gadget/rockchip/bcdDevice
mkdir /sys/kernel/config/usb_gadget/rockchip/strings/0x409   -m 0770
echo "0123456789ABCDEF" > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/serialnumber
echo "rockchip"  > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/manufacturer
echo "USB Audio Device"  > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/product
mkdir /sys/kernel/config/usb_gadget/rockchip/configs/b.1  -m 0770
mkdir /sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409  -m 0770
echo 500 > /sys/kernel/config/usb_gadget/rockchip/configs/b.1/MaxPower
echo "uac1" > /sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409/configuration
mkdir /sys/kernel/config/usb_gadget/rockchip/functions/uac1_legacy.gs0
ln -s /sys/kernel/config/usb_gadget/rockchip/functions/uac1_legacy.gs0
/sys/kernel/config/usb_gadget/rockchip/configs/b.1/uac1_legacy.gs0
echo ff400000.usb > /sys/kernel/config/usb_gadget/rockchip/UDC
```

Si un script de configuration ADB fonctionne au démarrage de RK3308, la configuration ci-dessus échouera. Lors du débogage, configurer manuellement UAC1 Legacy avec les commandes suivantes. Pour le produit final, intégrer les scripts ADB et UAC1 Legacy selon les exigences.

```text
rm -rf /sys/kernel/config/usb_gadget/rockchip/configs/b.1/ffs.adb

mkdir /sys/kernel/config/usb_gadget/rockchip/functions/uac1_legacy.gs0
echo 0x0019 > /sys/kernel/config/usb_gadget/rockchip/idProduct
echo 0x0100 > /sys/kernel/config/usb_gadget/rockchip/bcdDevice
echo "USB Audio Device" > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/product
echo "uac1" > /sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409/configuration
cd /sys/kernel/config/usb_gadget/rockchip/configs/b.1
ln -s ../../functions/uac1_legacy.gs0

echo ff400000.usb > ../../UDC
```

idProduct peut être défini par le produit mais ne doit pas entrer en collision avec d'autres fonctions USB. UDC est le nom du contrôleur sous /sys/class/udc/. Windows cache les pilotes; après les modifications de configuration désinstallez le pilote pour la détection. Après avoir réussi à configurer, connectez USB au PC; il reconnaît USB Audio comme dans la figure 3-1.

![Chiffre source — PDF p26](/assets/localized/figures/en/933f41a67e7fbefdd890.webp)

Graphique 3-1. Windows USB Audio Classe 1 Legacy. Log UART RK3308 de dénombrement réussi:

```text
configfs-gadget gadget: Hardware params: access 3, format 2, channels 2, rate 48000
dwc2 ff400000.usb: bound driver configfs-gadget
dwc2 ff400000.usb: new device is high-speed
dwc2 ff400000.usb: new address 25
android_work: sent uevent USB_STATE=CONNECTED
configfs-gadget gadget: high-speed config #1: b
android_work: sent uevent USB_STATE=CONFIGURED
```

UAC1 Legacy expose ces interfaces de configuration. Les modifications ne sont pas appliquées dynamiquement et doivent être exécutées dans le script de configuration UAC.

```text
# ls -lh /sys/kernel/config/usb_gadget/g1/functions/uac1_legacy.gs0/
-rw-r--r--    1 root     root        4.0K Dec 31 19:08 audio_buf_size
-rw-r--r--    1 root     root        4.0K Dec 31 19:08 fn_cap
-rw-r--r--    1 root     root        4.0K Dec 31 19:08 fn_cntl
-rw-r--r--    1 root     root        4.0K Dec 31 19:08 fn_play
-rw-r--r--    1 root     root        4.0K Dec 31 19:08 req_buf_size
-rw-r--r--    1 root     root        4.0K Dec 31 19:08 req_count

audio_buf_size - audio buffer size 默认设置为 48000
fn_cap - capture pcm device file name 默认设置为 /dev/snd/pcmC0D0c
fn_cntl - control device file name 默认设置为 /dev/snd/controlC0
fn_play - playback pcm device file name 默认设置为 /dev/snd/pcmC0D0p
req_buf_size - ISO OUT endpoint request buffer size 默认设置为 200
req_count - ISO OUT endpoint request count 默认设置为 256
```

UAC1 Legacy ne crée pas de nœud correspondant pour les appareils de cartes son sur RK3308.

### 3.2 Essais de l ' héritage UAC1 {#32-uac1-legacy-tests}

Pour les paramètres de lecture de PC, voir la section de test UAC Windows ou Ubuntu. Aucune commande n'est nécessaire sur RK3308 : après une connexion USB, UAC1 Legacy ouvre automatiquement la carte locale0 pour la lecture.

## 4. Utilisation et essais des sources audio {#4-audio-source-usage-and-tests}

### 4.1 Utilisation des sources audio {#41-audio-source-usage}

Rockchip Audio Source implémente la classe Audio 1.0 mais prend en charge l'enregistrement uniquement. Par défaut : Haute vitesse; vitesse de lecture 44.1 KHz, avec les 15 vitesses suivantes, configurables dynamiquement par le PC.

```text
8000, 11025, 16000, 22050, 24000,
32000, 40000, 44100, 48000, 56000,
64000, 72000, 80000, 88200, 96000,
```

Playback a deux canaux (non configurables) et une profondeur de 16 bits. Ajouter CONFIG_USB_CONFIGFS_F_ACC=y, requis par Audio Source, et CONFIG_USB_CONFIGFS_F_AUDIO_SRC=y au noyau defconfig.

Exemple de configuration de RK3308 EVB Audio Source:

```text
mount -t configfs none /sys/kernel/config
mkdir /sys/kernel/config/usb_gadget/rockchip  -m 0770
echo 0x2207 > /sys/kernel/config/usb_gadget/rockchip/idVendor
echo 0x0019 > /sys/kernel/config/usb_gadget/rockchip/idProduct
mkdir /sys/kernel/config/usb_gadget/rockchip/strings/0x409   -m 0770
echo "0123456789ABCDEF" > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/serialnumber
echo "rockchip"  > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/manufacturer
echo "USB Audio Device"  > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/product
mkdir /sys/kernel/config/usb_gadget/rockchip/configs/b.1  -m 0770
mkdir /sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409  -m 0770
echo 500 > /sys/kernel/config/usb_gadget/rockchip/configs/b.1/MaxPower
echo "audio" >
/sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409/configuration
mkdir /sys/kernel/config/usb_gadget/rockchip/functions/audio_source.gs0
ln -s /sys/kernel/config/usb_gadget/rockchip/functions/audio_source.gs0
/sys/kernel/config/usb_gadget/rockchip/configs/b.1/audio_source.gs0
echo ff400000.usb > /sys/kernel/config/usb_gadget/rockchip/UDC
```

Si RK3308 démarre automatiquement un script de configuration ADB, la configuration ci-dessus échoue. Pour déboger, configurer manuellement Audio Source avec les commandes ci-dessous. Intégrer les scripts ADB et Audio Source de manière appropriée pour le produit final.

```text
rm -rf /sys/kernel/config/usb_gadget/rockchip/configs/b.1/ffs.adb

mkdir /sys/kernel/config/usb_gadget/rockchip/functions/audio_source.gs0
echo 0x0019 > /sys/kernel/config/usb_gadget/rockchip/idProduct
echo 0x0100 > /sys/kernel/config/usb_gadget/rockchip/bcdDevice
echo "USB Audio Device" > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/product
echo "audio" >
/sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409/configuration
cd /sys/kernel/config/usb_gadget/rockchip/configs/b.1
ln -s ../../functions/audio_source.gs0

echo ff400000.usb > ../../UDC
```

idProduct peut être défini sans conflit avec d'autres fonctions USB. UDC est le nom du contrôleur sous /sys/class/udc/. Après les modifications, désinstallez les pilotes Windows caches pour détecter le périphérique. Une fois configuré, connectez USB : le PC reconnaît USB Audio comme dans les figures 4-1 et 4-2.

![Chiffre source — PDF p29](/assets/localized/figures/en/10c0cbab7993c3feab93.webp)

Graphique 4-1. Source audio USB Windows.

![Chiffre source — PDF p29](/assets/localized/figures/en/bf61213d8eeb72db6d65.webp)

Graphique 4-2. Source audio USB Ubuntu. Log UART RK3308 de la numération normale des sources audio :

```text
dwc2 ff400000.usb: new device is high-speed
dwc2 ff400000.usb: new address 23
android_work: sent uevent USB_STATE=CONNECTED
configfs-gadget gadget: high-speed config #1: b
android_work: sent uevent USB_STATE=CONFIGURED
```

Audio Source n'expose aucune interface de noyau configurable. Inspectez ses informations comme suit : l'exemple est card2 (audiosource), avec seulement le nœud de lecture pcmC2D0p.

```text
# cat /proc/asound/cards
 0 [rockchiprk3308v]: rockchip_rk3308 - rockchip,rk3308-vad
                      rockchip,rk3308-vad
 1 [rockchiprk3308p]: rockchip_rk3308 - rockchip,rk3308-pcm
                      rockchip,rk3308-pcm
 2 [audiosource    ]: audio_source - audio_source
                      USB accessory audio source
 7 [Loopback       ]: Loopback - Loopback
                      Loopback 1

# ls -lh /proc/asound/card2
-r--r--r--    1 root     root           0 Dec 31 19:06 id
dr-xr-xr-x    3 root     root           0 Dec 31 19:06 pcm0p

# ls /dev/snd/
controlC0  controlC2  pcmC0D0c   pcmC1D0c   pcmC2D0p   pcmC7D0p   pcmC7D1p
controlC1  controlC7  pcmC0D0p   pcmC1D0p   pcmC7D0c   pcmC7D1c   timer
```

### 4.2 Essais de sources audio {#42-audio-source-tests}

Pour l'enregistrement de source audio, utilisez les paramètres d'enregistrement Windows ou Ubuntu décrits plus haut. Commande de test RK3308, en supposant la valeur par défaut de 44,1 KHz :

```text
aplay /tmp/test.wav -r 44100 -c 2 -D hw:2,0
```

test.wav doit avoir la même fréquence d'échantillonnage que l'enregistrement; autrement, le bruit ou le silence peuvent en résulter. Le PC peut choisir dynamiquement parmi 15 taux : Paramètres sonores → Panneau de contrôle du son → Enregistrement → Propriétés → Avancé, puis choisir le taux (Figure 4-3).

![Chiffre source — PDF p31](/docs/rockchip-usb-gadget-uac/assets/cn-p031-figure-01.webp)

Graphique 4-3. Paramètres de Windows USB Audio Source.

## 5. Utilisation et essais composites UAC1 Legacy et Audio Source {#5-uac1-legacy-and-audio-source-composite-usage-and-tests}

### 5.1 Utilisation des dispositifs composites {#51-composite-device-usage}

UAC1 Legacy et Audio Source peuvent former un seul périphérique USB composite avec enregistrement et lecture. Ajouter CONFIG_USB_CONFIGFS_F_UAC1_LEGACY=y, CONFIG_USB_CONFIGFS_F_ACC=y (dépendance de la source audio) et CONFIG_USB_CONFIGFS_F_AUDIO_SRC=y au noyau defconfig. Appliquer également support_uac1_legacy_and_audio_source.patch séparément. Exemple de configuration composite RK3308 EVB :

```text
mount -t configfs none /sys/kernel/config
mkdir /sys/kernel/config/usb_gadget/rockchip  -m 0770
echo 0x2207 > /sys/kernel/config/usb_gadget/rockchip/idVendor
echo 0x0019 > /sys/kernel/config/usb_gadget/rockchip/idProduct
echo 0x0100 > /sys/kernel/config/usb_gadget/rockchip/bcdDevice
mkdir /sys/kernel/config/usb_gadget/rockchip/strings/0x409   -m 0770
echo "0123456789ABCDEF" > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/serialnumber
echo "rockchip"  > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/manufacturer
echo "USB Audio Device"  > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/product
mkdir /sys/kernel/config/usb_gadget/rockchip/configs/b.1  -m 0770
mkdir /sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409  -m 0770
echo 500 > /sys/kernel/config/usb_gadget/rockchip/configs/b.1/MaxPower
echo "uac1" > /sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409/configuration
mkdir /sys/kernel/config/usb_gadget/rockchip/functions/uac1_legacy.gs0
ln -s /sys/kernel/config/usb_gadget/rockchip/functions/uac1_legacy.gs0
/sys/kernel/config/usb_gadget/rockchip/configs/b.1/uac1_legacy.gs0
mkdir /sys/kernel/config/usb_gadget/rockchip/functions/audio_source.gs0
ln -s /sys/kernel/config/usb_gadget/rockchip/functions/audio_source.gs0
/sys/kernel/config/usb_gadget/rockchip/configs/b.1/audio_source.gs0
echo ff400000.usb > /sys/kernel/config/usb_gadget/rockchip/UDC
```

Pour d'autres méthodes de configuration et de débogage, voir Utilisation du legacy et utilisation des sources audio UAC1.

### 5.2 Essais sur dispositifs composites {#52-composite-device-tests}

Voir le test de l'héritage et le test des sources audio UAC1.

## 6. Références {#6-references}

Protocoles USB de USB-IF:

- Spécification universelle des bus série, Révision 2.0
- Spécification de la classe de périphérique audio de bus série universelle pour les appareils audio de base
- Définition de la classe de périphériques de bus série universelle pour les appareils audio, version 1.0
- Définition de la classe de périphériques de bus série universelle pour les appareils audio, version 2.0
- Définition de la classe de périphériques de bus série universelle pour les formats de données audio (formats de données audio USB)
- Définition de la classe de périphériques de bus série universelle pour les types de terminaux (types de terminaux audio USB)

Autres références:

- L'ordinateur bien tempéré (une introduction à l'audio de l'ordinateur) — USB
- Pilotes USB Audio 2.0 Windows
- Contrôles de volume tapés audio de Windows

## 7. Annexe A: Descripteur de périphérique UAC1 {#7-appendix-a-uac1-device-descriptor}

```text
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0
  bDeviceProtocol         0
  bMaxPacketSize0        64
  idVendor           0x2207
  idProduct          0x0019
  bcdDevice            1.00
  iManufacturer           1 rockchip
  iProduct                2 USB Audio Device
  iSerial                 3 0123456789ABCDEF
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength          174
    bNumInterfaces          3
    bConfigurationValue     1
    iConfiguration          4 audio
    bmAttributes         0x80
      (Bus Powered)
    MaxPower              500mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass         1 Audio
      bInterfaceSubClass      1 Control Device
      bInterfaceProtocol      0
      iInterface              5 AC Interface
      AudioControl Interface Descriptor:
        bLength                10
        bDescriptorType        36
        bDescriptorSubtype      1 (HEADER)
        bcdADC               1.00
        wTotalLength           52
        bInCollection           2
        baInterfaceNr( 0)       1
        baInterfaceNr( 1)       2
      AudioControl Interface Descriptor:
        bLength                12
        bDescriptorType        36
        bDescriptorSubtype      2 (INPUT_TERMINAL)
        bTerminalID             1
        wTerminalType      0x0101 USB Streaming
        bAssocTerminal          0
        bNrChannels             2
        wChannelConfig     0x0003
          Left Front (L)
          Right Front (R)
        iChannelNames           7 Playback Channels
        iTerminal               6 Playback Input terminal
      AudioControl Interface Descriptor:
        bLength                 9
        bDescriptorType        36
        bDescriptorSubtype      3 (OUTPUT_TERMINAL)
        bTerminalID             2
        wTerminalType      0x0301 Speaker
        bAssocTerminal          0
        bSourceID               1
        iTerminal               8 Playback Output terminal
      AudioControl Interface Descriptor:
        bLength                12
        bDescriptorType        36
        bDescriptorSubtype      2 (INPUT_TERMINAL)
        bTerminalID             3
        wTerminalType      0x0201 Microphone
        bAssocTerminal          0
        bNrChannels             2
        wChannelConfig     0x0003
          Left Front (L)
          Right Front (R)
        iChannelNames          10 Capture Channels
        iTerminal               9 Capture Input terminal
      AudioControl Interface Descriptor:
        bLength                 9
        bDescriptorType        36
        bDescriptorSubtype      3 (OUTPUT_TERMINAL)
        bTerminalID             4
        wTerminalType      0x0101 USB Streaming
        bAssocTerminal          0
        bSourceID               3
        iTerminal              11 Capture Output terminal
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol      0
      iInterface             12 Playback Inactive
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       1
      bNumEndpoints           1
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol      0
      iInterface             13 Playback Active
      AudioStreaming Interface Descriptor:
        bLength                 7
        bDescriptorType        36
        bDescriptorSubtype      1 (AS_GENERAL)
        bTerminalLink           1
        bDelay                  1 frames
        wFormatTag              1 PCM
      AudioStreaming Interface Descriptor:
        bLength                11
        bDescriptorType        36
        bDescriptorSubtype      2 (FORMAT_TYPE)
        bFormatType             1 (FORMAT_TYPE_I)
        bNrChannels             2
        bSubframeSize           2
        bBitResolution         16
        bSamFreqType            1 Discrete
        tSamFreq[ 0]        48000
      Endpoint Descriptor:
        bLength                 9
        bDescriptorType         5
        bEndpointAddress     0x02  EP 2 OUT
        bmAttributes            9
          Transfer Type            Isochronous
          Synch Type               Adaptive
          Usage Type               Data
        wMaxPacketSize     0x00c8  1x 200 bytes
        bInterval               4
        bRefresh                0
        bSynchAddress           0
        AudioControl Endpoint Descriptor:
          bLength                 7
          bDescriptorType        37
          bDescriptorSubtype      1 (EP_GENERAL)
          bmAttributes         0x01
            Sampling Frequency
          bLockDelayUnits         1 Milliseconds
          wLockDelay              1 Milliseconds
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        2
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol      0
      iInterface             14 Capture Inactive
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        2
      bAlternateSetting       1
      bNumEndpoints           1
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol      0
      iInterface             15 Capture Active
      AudioStreaming Interface Descriptor:
        bLength                 7
        bDescriptorType        36
        bDescriptorSubtype      1 (AS_GENERAL)
        bTerminalLink           4
        bDelay                  1 frames
        wFormatTag              1 PCM
      AudioStreaming Interface Descriptor:
        bLength                11
        bDescriptorType        36
        bDescriptorSubtype      2 (FORMAT_TYPE)
        bFormatType             1 (FORMAT_TYPE_I)
        bNrChannels             2
        bSubframeSize           2
        bBitResolution         16
        bSamFreqType            1 Discrete
        tSamFreq[ 0]        48000
      Endpoint Descriptor:
        bLength                 9
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            5
          Transfer Type            Isochronous
          Synch Type               Asynchronous
          Usage Type               Data
        wMaxPacketSize     0x00c8  1x 200 bytes
        bInterval               4
        bRefresh                0
        bSynchAddress           0
        AudioControl Endpoint Descriptor:
          bLength                 7
          bDescriptorType        37
          bDescriptorSubtype      1 (EP_GENERAL)
          bmAttributes         0x01
            Sampling Frequency
          bLockDelayUnits         0 Undefined
          wLockDelay              0 Undefined
Device Qualifier (for other device speed):
  bLength                10
  bDescriptorType         6
  bcdUSB               2.00
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0
  bDeviceProtocol         0
  bMaxPacketSize0        64
  bNumConfigurations      1
Device Status:     0x0000
  (Bus Powered)
```

## 8. Annexe B: Descripteur de périphérique UAC2 {#8-appendix-b-uac2-device-descriptor}

```text
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0
  bDeviceProtocol         0
  bMaxPacketSize0        64
  idVendor           0x2207
  idProduct          0x0019
  bcdDevice            2.00
  iManufacturer           1 rockchip
  iProduct                2 USB Audio Device
  iSerial                 3 0123456789ABCDEF
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength          219
    bNumInterfaces          3
    bConfigurationValue     1
    iConfiguration          4 audio
    bmAttributes         0x80
      (Bus Powered)
    MaxPower              500mA
    Interface Association:
      bLength                 8
      bDescriptorType        11
      bFirstInterface         0
      bInterfaceCount         3
      bFunctionClass          1 Audio
      bFunctionSubClass       0
      bFunctionProtocol      32
      iFunction               5 Source/Sink
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass         1 Audio
      bInterfaceSubClass      1 Control Device
      bInterfaceProtocol     32
      iInterface              6 Topology Control
      AudioControl Interface Descriptor:
        bLength                 9
        bDescriptorType        36
        bDescriptorSubtype      1 (HEADER)
        bcdADC               2.00
        bCategory               8
        wTotalLength           83
        bmControl            0x00
      AudioControl Interface Descriptor:
        bLength                 8
        bDescriptorType        36
        bDescriptorSubtype     10 (CLOCK_SOURCE)
        bClockID                6
        bmAttributes         0x01 Internal fixed Clock
        bmControls           0x01
          Clock Frequency Control (read-only)
        bAssocTerminal          0
        iClockSource            7 48000Hz
      AudioControl Interface Descriptor:
        bLength                 8
        bDescriptorType        36
        bDescriptorSubtype     10 (CLOCK_SOURCE)
        bClockID                5
        bmAttributes         0x01 Internal fixed Clock
        bmControls           0x01
          Clock Frequency Control (read-only)
        bAssocTerminal          0
        iClockSource            8 64000Hz
      AudioControl Interface Descriptor:
        bLength                17
        bDescriptorType        36
        bDescriptorSubtype      2 (INPUT_TERMINAL)
        bTerminalID             1
        wTerminalType      0x0101 USB Streaming
        bAssocTerminal          0
        bCSourceID              5
        bNrChannels             2
        bmChannelConfig   0x00000003
          Front Left (FL)
          Front Right (FR)
        bmControls    0x0003
          Copy Protect Control (read/write)
        iChannelNames           0
        iTerminal               9 USBH Out
      AudioControl Interface Descriptor:
        bLength                17
        bDescriptorType        36
        bDescriptorSubtype      2 (INPUT_TERMINAL)
        bTerminalID             2
        wTerminalType      0x0201 Microphone
        bAssocTerminal          0
        bCSourceID              6
        bNrChannels             2
        bmChannelConfig   0x00000003
          Front Left (FL)
          Front Right (FR)
        bmControls    0x0003
          Copy Protect Control (read/write)
        iChannelNames           0
        iTerminal              10 USBD Out
      AudioControl Interface Descriptor:
        bLength                12
        bDescriptorType        36
        bDescriptorSubtype      3 (OUTPUT_TERMINAL)
        bTerminalID             4
        wTerminalType      0x0101 USB Streaming
        bAssocTerminal          0
        bSourceID               2
        bCSourceID              6
        bmControls         0x0003
          Copy Protect Control (read/write)
        iTerminal              11 USBH In
      AudioControl Interface Descriptor:
        bLength                12
        bDescriptorType        36
        bDescriptorSubtype      3 (OUTPUT_TERMINAL)
        bTerminalID             3
        wTerminalType      0x0301 Speaker
        bAssocTerminal          0
        bSourceID               1
        bCSourceID              5
        bmControls         0x0003
          Copy Protect Control (read/write)
        iTerminal              12 USBD In
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol     32
      iInterface             13 Playback Inactive
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       1
      bNumEndpoints           1
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol     32
      iInterface             14 Playback Active
      AudioStreaming Interface Descriptor:
        bLength                16
        bDescriptorType        36
        bDescriptorSubtype      1 (AS_GENERAL)
        bTerminalLink           1
        bmControls           0x00
        bFormatType             1
        bmFormats         0x00000001
          PCM
        bNrChannels             2
        bmChannelConfig   0x00000003
          Front Left (FL)
          Front Right (FR)
        iChannelNames           0
      AudioStreaming Interface Descriptor:
        bLength                 6
        bDescriptorType        36
        bDescriptorSubtype      2 (FORMAT_TYPE)
        bFormatType             1 (FORMAT_TYPE_I)
        bSubslotSize            2
        bBitResolution         16
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x02  EP 2 OUT
        bmAttributes            9
          Transfer Type            Isochronous
          Synch Type               Adaptive
          Usage Type               Data
        wMaxPacketSize     0x0100  1x 256 bytes
        bInterval               4
        AudioControl Endpoint Descriptor:
          bLength                 8
          bDescriptorType        37
          bDescriptorSubtype      1 (EP_GENERAL)
          bmAttributes         0x00
          bmControls           0x00
          bLockDelayUnits         0 Undefined
          wLockDelay              0
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        2
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol     32
      iInterface             15 Capture Inactive
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        2
      bAlternateSetting       1
      bNumEndpoints           1
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol     32
      iInterface             16 Capture Active
      AudioStreaming Interface Descriptor:
        bLength                16
        bDescriptorType        36
        bDescriptorSubtype      1 (AS_GENERAL)
        bTerminalLink           4
        bmControls           0x00
        bFormatType             1
        bmFormats         0x00000001
          PCM
        bNrChannels             2
        bmChannelConfig   0x00000003
          Front Left (FL)
          Front Right (FR)
        iChannelNames           0
      AudioStreaming Interface Descriptor:
        bLength                 6
        bDescriptorType        36
        bDescriptorSubtype      2 (FORMAT_TYPE)
        bFormatType             1 (FORMAT_TYPE_I)
        bSubslotSize            2
        bBitResolution         16
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes           13
          Transfer Type            Isochronous
          Synch Type               Synchronous
          Usage Type               Data
        wMaxPacketSize     0x00c0  1x 192 bytes
        bInterval               4
        AudioControl Endpoint Descriptor:
          bLength                 8
          bDescriptorType        37
          bDescriptorSubtype      1 (EP_GENERAL)
          bmAttributes         0x00
          bmControls           0x00
          bLockDelayUnits         0 Undefined
          wLockDelay              0
Device Qualifier (for other device speed):
  bLength                10
  bDescriptorType         6
  bcdUSB               2.00
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0
  bDeviceProtocol         0
  bMaxPacketSize0        64
  bNumConfigurations      1
Device Status:     0x0000
  (Bus Powered)
```

{% endraw %}
