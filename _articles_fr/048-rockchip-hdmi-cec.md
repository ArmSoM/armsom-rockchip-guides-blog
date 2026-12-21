---
title: 'Guide complet Rockchip HDMI-CEC : Android HAL, Linux cec-ctl, flux de messages et débogage'
description: 'Guide complet Rockchip HDMI-CEC : Android HAL, Linux cec-ctl, flux de messages et débogage'
translation_key: 048-rockchip-hdmi-cec
slug: 048-rockchip-hdmi-cec
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
products: []
tags:
- HDMI-CEC
- Rockchip
- Android
- HAL
- Linux
- cec-ctl
keywords: ArmSoM Rockchip HDMI CEC Android HAL Linux cec-ctl
excerpt: 'Guide complet Rockchip HDMI-CEC : Android HAL, Linux cec-ctl, flux de messages et débogage'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide complet Rockchip HDMI-CEC : Android HAL, Linux cec-ctl, flux de messages et débogage

Il s'agit d'une référence de plateforme Rockchip HDMI-CEC basée sur le chinois V1.1.0 PDF (39 pages); aucun original en anglais n'a été fourni. L'anglais et le russe traduisent entièrement le corps technique, et les trois langues utilisent des chiffres de source chinoise avec un texte alt localisé. La source couvre Android 5.x et plus tard, noyau Linux 4.4/4.19 et RK322X/RK3328/RK3368/RK3399/RK3288. Ceci ne permet pas d'établir le support sur tous les BSP ou ArmSoM actuels. Vérifiez le câblage actuel SoC, HDMI CEC, HAL, CEC driver, services Android et firmware standby. Aucun test de compatibilité hardware ou TV ArmSoM n'a été effectué; les journaux et procédures sont des exemples sources.

[Notes éditoriales](/docs/rockchip-hdmi-cec/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. CCE Introduction {#1-cec-introduction}

### 1.1 Ce que signifie la CEC {#11-what-cec-means}

CEC signifie Contrôle de l'électronique grand public. Il permet un contrôle avancé des équipements audiovisuels domestiques connectés par HDMI, permettant aux utilisateurs de contrôler les appareils interconnectés avec une seule télécommande.

![Chiffre technique de la source chinoise, p. 4](/assets/localized/figures/en/4c7735dafa07fb598492.webp)

Comme illustré, la télécommande du téléviseur ou celle du décodeur peut contrôler à la fois le téléviseur et le boîtier.

### 1.2 Aperçu du protocole CEC {#12-cec-protocol-overview}

CEC suppose que toutes les sources audiovisuelles se connectent directement ou indirectement à un écran racine. Les connexions HDMI forment une arborescence descendante : l'écran est la racine, les appareils de commutation sont les branches et les sources sont les feuilles. Chaque appareil a besoin d'exactement une adresse physique pour que CEC puisse l'adresser et le contrôler. Le logiciel attribue des adresses physiques sur tout le réseau CEC à l'aide d'EDID.

![Chiffre technique de la source chinoise, p. 4](/assets/localized/figures/en/11793de7a0a49289f119.webp)

Chaque appareil sur le bus CEC doit lier une adresse logique identifiant son type. Chaque adresse logique ne peut appartenir qu'à un seul appareil, à l'exception de l'adresse 15. La plupart des appareils utilisent une seule adresse logique ; quelques-uns peuvent en utiliser jusqu’à deux.

![Chiffre technique de la source chinoise, p. 5](/docs/rockchip-hdmi-cec/assets/cn-p5-1.webp)

| Adresse | Appareil |
| --- | --- |
| 0 | TV |
| 1 | Appareil d'enregistrement 1 |
| 2 | Appareil d'enregistrement 2 |
| 3 | Accordeur 1 |
| 4 | Appareil de lecture 1 |
| 5 | Système audio |
| 6 | Accordeur 2 |
| 7 | Accordeur 3 |
| 8 | Appareil de lecture 2 |
| 9 | Appareil d'enregistrement 3 |
| 10 | Accordeur 4 |
| 11 | Appareil de lecture 3 |
| 12 | Réservé |
| 13 | Réservé |
| 14 | Utilisation spécifique |
| 15 | Non enregistré (initiateur) / Diffusion (destination) |

L'attribution des adresses logiques est illustrée ci-dessous. Un POLL MSG avec des adresses SRC et DST identiques vérifie si un autre appareil occupe déjà cette adresse.

![Chiffre technique de la source chinoise, p. 6](/docs/rockchip-hdmi-cec/assets/cn-p6-1.webp)

Les appareils CEC communiquent en envoyant des messages CEC.

![Chiffre technique de la source chinoise, p. 6](/docs/rockchip-hdmi-cec/assets/cn-p6-2.webp)

Un message CEC contient un ou plusieurs blocs. Chaque bloc possède 8 bits d'en-tête/données, un bit EOM et un bit ACK. EOM=1 marque le bloc final, sans autres données. L'expéditeur définit ACK sur 1 ; un destinataire qui reçoit avec succès le message le met à 0 comme accusé de réception.

![Chiffre technique de la source chinoise, p. 6](/docs/rockchip-hdmi-cec/assets/cn-p6-3.webp)

Le bloc d'en-tête est le premier bloc. Ses quatre bits d'information supérieurs contiennent l'adresse logique de l'expéditeur et les quatre bits inférieurs l'adresse de destination. Un bloc de données contient un opcode ou des paramètres dans ses bits d'information.

## 2. Mise en œuvre de la CCE {#2-cec-implementation}

### 2.1 Cadre Android CEC {#21-android-cec-framework}

#### 2.1.1 Aperçu du cadre {#211-framework-overview}

De nombreux fabricants implémentent HDMI-CEC, ce qui rend possible le fonctionnement entre fournisseurs. Cependant, les différences de mise en œuvre et de fonctionnalités empêchent une compatibilité complète ; deux produits annoncés comme compatibles CEC ne sont pas nécessairement interopérables. Avec Android TIF (TV Input Framework), HDMI-CEC permet la communication entre les appareils connectés tout en minimisant les problèmes de compatibilité. Android a introduit HdmiControlService à cet effet. Faisant partie de l'écosystème Android, il vise à fournir à tous les fournisseurs une implémentation HDMI-CEC standard et à réduire les incompatibilités. Auparavant, les fournisseurs développaient leur propre implémentation ou utilisaient des solutions tierces. La source décrit HdmiControlService comme un service Android testé avec des appareils HDMI-CEC largement utilisés, éclairé par des recherches de compatibilité et des suggestions de partenaires industriels expérimentés. Il équilibre la norme avec les modifications nécessaires aux produits déjà présents au domicile des utilisateurs ; ce sont des déclarations sources et non des tests de compatibilité effectués pour cet article.

##### 2.1.1.1 Service de contrôle HDMI {#2111-hdmicontrolservice}

HdmiControlService travaille avec TIF, services audio, gestion de l'énergie et d'autres composants du système pour mettre en œuvre CEC. Le diagramme montre la transition d'un contrôleur CEC personnalisé à une couche d'abstraction matérielle HDMI-CEC plus simple et détaille le service de contrôle HDMI. Les principaux éléments sont les suivants :

HdmiControlManager fournit des API aux applications autorisées. Les services système tels que TV Input Manager et les services audio peuvent utiliser cette classe directement.

Chemin source :

```text
frameworks/base/core/java/android/hardware/hdmi
```

Le service est conçu pour prendre en charge plusieurs types de périphériques logiques.

Chemin source :

```text
frameworks/base/services/core/java/com/android/server/hdmi
```

HDMI-CEC accède au matériel via un HAL, faisant abstraction des différences de protocole et de signalisation entre les appareils. Les fournisseurs peuvent implémenter leur propre HAL en utilisant la définition d'interface existante.

![Chiffre technique de la source chinoise, p. 8](/docs/rockchip-hdmi-cec/assets/cn-p8-1.webp)

![Chiffre technique de la source chinoise, p. 8](/docs/rockchip-hdmi-cec/assets/cn-p8-2.webp)

##### 2.1.1.2 HDMI-CEC HAL {#2112-hdmi-cec-hal}

Pour que le service CEC fonctionne, implémentez le HDMI-CEC HAL selon la définition d'Android. Il résume les différences matérielles et expose les opérations brutes telles que l'attribution, la lecture et l'écriture à travers les API. Les fabricants d'appareils doivent prendre en charge ces API. TX/RX/événements:

send_message

register_event_callback

Informations :

get_physical_address

get_version

get_vendor_id

get_port_info

Adresses logiques :

add_logical_address

clear_logical_address

État :

is_connected; set_option

set_audio_return_channel

Extrait de la définition de l'API HDMI-CEC HAL :

```text
#ifndef ANDROID_INCLUDE_HARDWARE_HDMI_CEC_H
#define ANDROID_INCLUDE_HARDWARE_HDMI_CEC_H


...

/*
 * HDMI-CEC HAL interface definition.
 */
typedef struct hdmi_cec_device {
   /**
   * Common methods of the HDMI-CEC device. This *must* be the first member of
   * hdmi_cec_device as users of this structure will cast a hw_device_t to
hdmi_cec_device
   * pointer in contexts where it's known the hw_device_t references a
hdmi_cec_device.

   */
   struct hw_device_t common;

   /*
   * (*add_logical_address) passes the logical address that will be used
   * in this system.
   *
   * HAL may use it to configure the hardware so that the CEC commands
addressed
   * the given logical address can be filtered in. This method can be called
   * as many times as necessary in order to support multiple logical devices.
   * addr should be in the range of valid logical addresses for the call
   * to succeed.

   *
   * Returns 0 on success or -errno on error.
   */
   int (*add_logical_address)(const struct hdmi_cec_device* dev,
cec_logical_address_t addr);

   /*
   * (*clear_logical_address) tells HAL to reset all the logical addresses.
   *
   * It is used when the system doesn't need to process CEC command any more,
   * hence to tell HAL to stop receiving commands from the CEC bus, and change
    * the state back to the beginning.
    */
   void (*clear_logical_address)(const struct hdmi_cec_device* dev);


   /*
    * (*get_physical_address) returns the CEC physical address. The
    * address is written to addr.
    *
    * The physical address depends on the topology of the network formed
    * by connected HDMI devices. It is therefore likely to change if the cable
    * is plugged off and on again. It is advised to call get_physical_address
    * to get the updated address when hot plug event takes place.
    *
    * Returns 0 on success or -errno on error.
    */

   int (*get_physical_address)(const struct hdmi_cec_device* dev, uint16_t*
addr);

   /*
    * (*send_message) transmits HDMI-CEC message to other HDMI device.
    *
    * The method should be designed to return in a certain amount of time not
    * hanging forever, which can happen if CEC signal line is pulled low for
    * some reason. HAL implementation should take the situation into account
    * so as not to wait forever for the message to get sent out.
    *
    * It should try retransmission at least once as specified in the standard.
    *

    * Returns error code. See HDMI_RESULT_SUCCESS, HDMI_RESULT_NACK, and
    * HDMI_RESULT_BUSY.
    */
   int (*send_message)(const struct hdmi_cec_device* dev, const cec_message_t*);

   /*
    * (*register_event_callback) registers a callback that HDMI-CEC HAL
    * can later use for incoming CEC messages or internal HDMI events.
    * When calling from C++, use the argument arg to pass the calling object.
    * It will be passed back when the callback is invoked so that the context
    * can be retrieved.
    */

   void (*register_event_callback)(const struct hdmi_cec_device* dev,
         event_callback_t callback, void* arg);

   /*
    * (*get_version) returns the CEC version supported by underlying hardware.
    */
   void (*get_version)(const struct hdmi_cec_device* dev, int* version);

   /*
    * (*get_vendor_id) returns the identifier of the vendor. It is
    * the 24-bit unique company ID obtained from the IEEE Registration
    * Authority Committee (RAC).
    */

   void (*get_vendor_id)(const struct hdmi_cec_device* dev, uint32_t*
vendor_id);
   /*
   * (*get_port_info) returns the hdmi port information of underlying hardware.
   * info is the list of HDMI port information, and 'total' is the number of

   * HDMI ports in the system.
   */
   void (*get_port_info)(const struct hdmi_cec_device* dev,
         struct hdmi_port_info* list[], int* total);

   /*
   * (*set_option) passes flags controlling the way HDMI-CEC service works down
   * to HAL implementation. Those flags will be used in case the feature needs
   * update in HAL itself, firmware or microcontroller.
   */
   void (*set_option)(const struct hdmi_cec_device* dev, int flag, int value);


   /*
   * (*set_audio_return_channel) configures ARC circuit in the hardware logic
   * to start or stop the feature. Flag can be either 1 to start the feature
   * or 0 to stop it.
   *
   * Returns 0 on success or -errno on error.
   */
   void (*set_audio_return_channel)(const struct hdmi_cec_device* dev, int
flag);

   /*
   * (*is_connected) returns the connection status of the specified port.
   * Returns HDMI_CONNECTED if a device is connected, otherwise

HDMI_NOT_CONNECTED.
   * The HAL should watch for +5V power signal to determine the status.
   */
   int (*is_connected)(const struct hdmi_cec_device* dev, int port);

   /* Reserved for future use to maximum 16 functions. Must be NULL. */
   void* reserved[16 - 11];
} hdmi_cec_device_t;

#endif /* ANDROID_INCLUDE_HARDWARE_HDMI_CEC_H */
```

Grâce à ces API, le service CEC utilise des ressources matérielles pour transmettre/recevoir des commandes HDMI-CEC, configurer les paramètres et éventuellement communiquer avec un microprocesseur de bas niveau responsable du contrôle CEC pendant qu'Android est en veille.

#### 2.1.2 Chemins d'accès aux sources associés {#212-related-source-paths}

Chemins de code liés à CEC et leurs fonctions :

| Chemin | Descriptif |
| --- | --- |
| kernel/drivers/media/cec/cec-adap.c | Pilote Core CEC : lie les adresses physiques/logiques et gère les événements CEC et les messages TX/RX. |
| kernel/drivers/media/cec/cec-api.c | Fournit des appels IOCTL à l’espace utilisateur. |
| kernel/drivers/media/cec/cec-core.c | Enregistre les appareils CEC. |
| kernel/drivers/media/cec/cec-notifier.c | Informe le pilote CEC des changements d’adresse physique. |
| kernel/drivers/media/cec/cec-edid.c | Assistants EDID, extrayant principalement l’adresse physique. |
| kernel/drivers/gpu/drm/bridge/synopsys/dw-hdmi-cec.c | Pilote DW-HDMI CEC, exploitant principalement les registres DW-HDMI CEC. |

Chemins des sources Android :

| Chemin | Descriptif |
| --- | --- |
| hardware/rockchip/hdmicec/hdmi_cec.cpp | Implémente l'interface standard CEC HAL. |
| hardware/rockchip/hdmicec/hdmicec_event.cpp | Un thread surveille les messages/événements CEC du noyau et les signale vers le haut. |
| frameworks/base/services/core/java/com/android/server/hdmi/HdmiControlService.java | Service d'envoi et de traitement des messages de contrôle HDMI et des commandes CEC. |
| frameworks/base/services/core/java/com/android/server/hdmi/HdmiCecController.java | Gère les commandes et les opérations CEC. Convertit les commandes utilisateur en CEC pour HAL ; analyse les messages entrants et les distribue aux modules. |
| frameworks/base/services/core/java/com/android/server/hdmi/HdmiCecLocalDevice.java | Modélise un périphérique CEC logique, l'initialise et appelle des gestionnaires spécifiques au périphérique pour les messages reçus. |
| frameworks/base/services/core/java/com/android/server/hdmi/HdmiCecLocalDevicePlayback.java | Extrait un périphérique PLAYBACK et expose ses interfaces. |

### 2.2 Applications Linux HDMI CEC {#22-linux-hdmi-cec-applications}

Sous Linux, cec-ctl de v4l-utils contrôle les périphériques CEC à partir de la ligne de commande.

#### 2.2.1 Installation de v4l-utils {#221-installing-v4l-utils}

Sur Debian, installez v4l-utils avec :

```text
sudo apt-get install v4l-utils
```

Sur Buildroot, activez ces options de build :

```text
BR2_PACKAGE_LIBV4L=y
BR2_PACKAGE_LIBV4L_UTILS=y
```

#### 2.2.2 Commandes {#222-commands}

Commande de lecture :

```text
[root@rk3288:/]#cec-ctl --playback -o Rockchip -V 0xaabbcc -M -T
```

Sortie partielle :

```text
CEC_ADAP_G_CAPS returned 0 (Success)
CEC_ADAP_G_PHYS_ADDR returned 0 (Success)

CEC_ADAP_S_LOG_ADDRS returned 0 (Success)
CEC_ADAP_S_LOG_ADDRS returned 0 (Success)
CEC_ADAP_G_LOG_ADDRS returned 0 (Success)
Driver Info:
Driver Name : dwhdmi-rockchip
Adapter Name : dw_hdmi
Capabilities : 0x0000000e
Logical Addresses
Transmit
Passthrough
Driver version : 4.4.167
Available Logical Addresses: 4
Physical Address : 1.0.0.0

Logical Address Mask : 0x0010
CEC Version : 2.0
Vendor ID : 0xaabbcc
Logical Address : 4 (Playback Device 1)
Primary Device Type : Playback
Logical Address Type : Playback
All Device Types : Playback
RC TV Profile : None
Device Features : None
Monitor All mode is not supported, falling back to regular monitoring
CEC_S_MODE returned 0 (Success)
CEC_DQEVENT returned 0 (Success)
```

L'initialisation CEC échange des informations de base telles que l'ID du fournisseur, le nom OSD et la version CEC :

```text
Received from TV to Playback Device 1 (0 to 4): CEC_MSG_GIVE_DEVICE_VENDOR_ID
(0x8c)
CEC_RECEIVE returned 0 (Success)

Transmitted by Playback Device 1 to all (4 to 15): CEC_MSG_DEVICE_VENDOR_ID
(0x87):
vendor-id: 11189196 (0x00aabbcc)
CEC_RECEIVE returned 0 (Success)

Received from TV to Playback Device 1 (0 to 4): CEC_MSG_GIVE_OSD_NAME (0x46)
CEC_RECEIVE returned 0 (Success)
Transmitted by Playback Device 1 to TV (4 to 0): CEC_MSG_SET_OSD_NAME (0x47):
name: Rockchip
CEC_RECEIVE returned 0 (Success)
```

Lorsque le téléviseur passe en veille, il envoie un message de veille au SoC :

```text
Received from TV to all (0 to 15): CEC_MSG_STANDBY (0x36)
CEC_RECEIVE returned 0 (Success)
```

Lorsque le téléviseur change de source d'entrée, il envoie ces messages :

```text
Received from TV to all (0 to 15): CEC_MSG_SET_STREAM_PATH (0x86):
phys-addr: 2.0.0.0

CEC_RECEIVE returned 0 (Success)
Received from TV to all (0 to 15): CEC_MSG_ROUTING_CHANGE (0x80):
orig-phys-addr: 0.0.0.0
new-phys-addr: 2.0.0.0
CEC_RECEIVE returned 0 (Success)
```

Commande de lecture à une touche :

```text
[root@rk3288:/]# cec-ctl --help-one-touch-play
One Touch Play Feature:

--active-source=phys-addr=<val> Send ACTIVE_SOURCE message (0x82)
--image-view-on Send IMAGE_VIEW_ON message (0x04)
--text-view-on Send TEXT_VIEW_ON message (0x0d)
```

Réveillez la télévision :

```text
[root@rk3288:/]#cec-ctl --image-view-on -to 0
```

Commande de veille :

```text
[root@rk3288:/]# cec-ctl --standby --to 0
```

Voir cec-ctl --help pour plus de commandes d'espace utilisateur.

Remarques

L'implémentation source ne prend pas encore en charge la suspension/le réveil du SoC via la veille/le réveil du téléviseur.

Pour suspendre, suivez l'exemple de lecture au §2.2.2: après avoir reçu CEC_MSG_STANDBY, invoquez echo mem > /sys/power/state pour suspendre le SoC synchronement. Le réveil implique la confiance, cec-clk et HDMI PHY manipulation pendant la veille et n'est pas bien supporté dans l'implémentation source.

Tous les appareils HDMI ne prennent pas en charge CEC. Vérifiez d'abord la prise en charge CEC et la prise en charge de la commande spécifique sur le téléviseur ou l'écran HDMI.

### 2.3 Flux logiciels CEC {#23-cec-software-flows}

#### 2.3.1 Initialisation CEC {#231-cec-initialization}

##### 2.3.1.1 Inscription des pilotes CEC {#2311-cec-driver-registration}

![Chiffre technique de la source chinoise, p. 15](/docs/rockchip-hdmi-cec/assets/cn-p15-1.webp)

Le diagramme ci-dessus montre l'enregistrement du pilote CEC.

dw_hdmi_cec_probe:

Initialise le pilote CEC et connecte le périphérique système abstrait au matériel CEC réel. Il initialise également les registres CEC et enregistre le message d'interruption TX/RX (cec->irq).

cec_allocate_adapter:

(1) Crée et configure l'adaptateur.

Structure de l'adaptateur :

```text
struct cec_adapter {
      struct module *owner;

      char name[32];
      struct cec_devnode devnode;
      struct mutex lock;
      struct rc_dev *rc;
      struct list_head transmit_queue;
      unsigned int transmit_queue_sz;

      struct list_head wait_queue;
      struct cec_data *transmitting;

      struct task_struct *kthread_config;
      struct completion config_completion;

      struct task_struct *kthread;
      wait_queue_head_t kthread_waitq;
      wait_queue_head_t waitq;

      const struct cec_adap_ops *ops;
      void *priv;

      u32 capabilities;
      u8 available_log_addrs;
     u32 monitor_all_cnt;
      u32 monitor_pin_cnt;
      u32 follower_cnt;
      struct cec_fh *cec_follower;
      struct cec_fh *cec_initiator;
      bool passthrough;
      struct cec_log_addrs log_addrs;

      u32 tx_timeouts;

#ifdef CONFIG_CEC_NOTIFIER

      struct cec_notifier *notifier;
#endif
#ifdef CONFIG_CEC_PIN
      struct cec_pin *pin;
#endif

      struct dentry *cec_dir;
      struct dentry *status_file;

      u16 phys_addrs[15];
      u32 sequence;


      char input_name[32];
      char input_phys[32];
      char input_drv[32];
};
```

Les membres importants de la structure sont décrits ci-dessous :

| Nom | Descriptif |
| --- | --- |
| transmit_queue | File d'attente de transmission CEC en attente. |
| transmit_queue_sz | Longueur de la file d’attente de transmission en attente. |
| wait_queue | Stocke les messages en attente de réponse lorsque l'attente de réponse est demandée ; inutilisé dans cette version. |
| transmettre | Message CEC en cours de transmission. |
| kthread_config | Thread effectuant la configuration de l’initialisation CEC. |
| config_completion | Objet de complétion utilisé pour attendre l'initialisation CEC (la source l'appelle un sémaphore). |
| kthread | Descripteur pour cec_thread_func, gestion de la file d'attente de transmission CEC. |
| kthread_waitq | Attendez la file d'attente pour cec_thread_func. |
| opérations | Rappels d'adaptateur ; voir kernel/drivers/gpu/drm/bridge/synopsys/dw-hdmi-cec.c. |
| capacités | Capacités de l'adaptateur configurées. |
| available_log_addrs | Nombre maximum d'adresses logiques allouables. |
| phys_addr | Adresse physique actuelle. |
| is_configuring | La configuration de l'initialisation est en cours. |
| is_configured | La configuration de l'initialisation est terminée. |
| follower_cnt | Nombre de followers ; 1 dans la solution source. |
| cec_follower | Actuellement cec_follower; fh dans cette version. |
| cec_initiator | Actuellement cec_initiator; fh dans cette version. |
| passage | Indique si le cec_follower actuel utilise passthrough. |
| log_addrs | Une ou plusieurs adresses logiques actuellement allouées. |
| tx_timeouts | Décompte du délai d'attente de transmission CEC ; normalement rare. |
| notifiant | Notifiant CEC. |
| phys_addrs | Adresses physiques pour le cas d’adresses logiques multiples. |
| séquence | Numéro de séquence de transmission de l'adaptateur, utilisé pour tracer les messages en attente de réponses. |

(2) Exécute cec_thread_func pour gérer la file d'attente de transmission des messages CEC.

(3) Configure les capacités de l'adaptateur, décrites ci-dessous :

| Nom | Descriptif |
| --- | --- |
| CEC_CAP_PHYS_ADDR | L'espace utilisateur doit définir l'adresse physique. |
| CEC_CAP_LOG_ADDRS | L'espace utilisateur doit définir des adresses logiques. |
| CEC_CAP_TRANSMIT | Permet à l'espace utilisateur de transmettre des messages CEC. |
| CEC_CAP_PASSTHROUGH | Le pilote transfère les messages reçus directement vers l’espace utilisateur sans les gérer. |
| CEC_CAP_RC | Prend en charge le contrôle du pilote de télécommande de CEC. |
| CEC_CAP_MONITOR_ALL | Reçoit tous les messages CEC, y compris ceux adressés à d'autres, normalement à des fins de débogage. |
| CEC_CAP_NEEDS_HPD | Active CEC uniquement lorsque HDMI HPD est élevé. |
| CEC_CAP_MONITOR_PIN | Surveille les changements sur la broche CEC. |

cec_register_adapter:

(1) Enregistre le nœud du périphérique CEC.

(2) Enregistre les nœuds de débogage CEC.

cec_register_cec_notifier:

Enregistre un notificateur CEC et le lie à l'adaptateur.

##### 2.3.1.2 Paramètres d'initialisation CEC {#2312-cec-initialization-settings}

La CEC exige une initialisation correcte : activez les commutateurs pertinents, liez et enregistrez l'adresse logique et complètez la configuration du pilote. Les flux de FREMEMEWORK, JNI et HAL sont présentés ci-après:

![Chiffre technique de la source chinoise, p. 19](/docs/rockchip-hdmi-cec/assets/cn-p19-1.webp)

Étapes importantes :

initializeCec:

initializeCec est le principal stade d'initialisation. Il fonctionne au démarrage, après le CV et lorsque CEC est activé dans Paramètres. Il initialise les appareils locaux, alloue des adresses logiques et permet les commutateurs CEC. Dans la source Android implémentation seuls les appareils TV et PLAYBACK sont pris en charge; Rockchip utilise principalement PLAYBACK.

initializeLocalDevices:

(1) Crée et initialise le périphérique local de la CEC, HdmiCecLocalDevicePlayback. (2) localDevice.init appelle getPreferredAddress à lire persist.sys.hdmi.addr.playback. Une adresse précédemment attribuée est essayée en premier; sinon l'attribution commence à la première adresse du type de périphérique, 0x4 pour PLAYBACK. (3) localDevices.add ajoute le périphérique initialisé à la liste localDevices.

hdmi_cec_set_option:

L'initialisation appelle le HAL pour activer ces options CEC :

| Nom | Descriptif |
| --- | --- |
| HDMI_OPTION_WAKEUP | Lorsqu'il est faux, Image View On/Text View On et les autres messages de réveil ne réveillent pas le système. Ce commutateur n'a aucun effet pratique dans la version source car le réveil du système CEC n'est pas implémenté. |
| HDMI_OPTION_ENABLE_CEC | Interrupteur principal CEC. Lorsqu'il est faux, HAL n'envoie ni ne reçoit de messages CEC. Contrôlé par l'interrupteur principal CEC dans Paramètres. |
| HDMI_OPTION_SYSTEM_CEC_CONTROL | Définissez false lors de la suspension et true lors de la reprise. False signifie qu'Android cesse de gérer les messages CEC signalés et qu'un logiciel de bas niveau prend le relais. Cela n’a actuellement aucun effet pratique ; le futur support de réveil CEC pourra l’utiliser. |

allocateLogicalAddress:

Alloue principalement l’adresse logique.

(1) Appelle HAL hdmi_cec_send_message pour envoyer des messages POLLE. Si toutes les tentatives reçoivent NACK, cette adresse est sélectionnée. Le compte de tentative est HdmiConfig.ADDRESS_ALLOCATION_RETRY.

(2) Appelle HAL hdmi_cec_add_logical_address pour transmettre l'adresse sélectionnée au pilote.

(3) Après l'attribution, onAddressAllocated envoie plusieurs messages CEC, y compris ReportPhysicalAddress.

Cela crée une inadéquation de flux. L'attribution d'adresse logique CEC nécessite des messages POLL : NACK signifie que l'adresse est inoccupée et peut être sélectionnée.

Android FRAMEWORK appelle HAL hdmi_cec_send_message pour envoyer plusieurs messages POLLE directement. Si aucun n'est reconnu, il sélectionne l'adresse et ne la transmet qu'au pilote. Le pilote CEC du noyau nécessite plutôt une initialisation/configuration d'abord, complète l'allocation par IOCTL CEC_ADAP_S_PHYS_ADDR comme décrit par la source, et signale l'adresse vers le haut. Avant cela il interdit la transmission directe send_message POLL. Le flux détaillé de la source utilise CEC_ADAP_S_LOG_ADDRS; cette distinction est conservée pour vérification.

La HAL adapte ces différents flux. Lorsque FRAMEWORK demande un POLLE via hdmi_cec_send_message, HAL interroge l'adresse du noyau avec CEC_ADAP_G_LOG_ADDRS. Si aucune adresse n'est attribuée (CEC_LOG_ADDR_INVALID), elle en répartit une par CEC_ADAP_S_LOG_ADDRS. Si l'adresse du noyau correspond à l'adresse POLLE demandée, HAL retourne NACK; sinon, il retourne le succès. SECTIONS puis sondages la prochaine adresse jusqu'à ce que sa sélection corresponde à celle du noyau.

Flux d'initialisation du noyau CEC :

![Chiffre technique de la source chinoise, p. 21](/docs/rockchip-hdmi-cec/assets/cn-p21-1.webp)

HAL invoque cec_adap_s_log_addrs par l'intermédiaire de IOCTL CEC_ADAP_S_LOG_ADDRS.

cec_claim_log_addrs démarre cec_config_thread_func et attend d'être complété avec wait_for_completion(&adap->config_completion).

```text
static void cec_claim_log_addrs(struct cec_adapter *adap, bool block)
{

   if (WARN_ON(adap->is_configuring || adap->is_configured))
      return;
   init_completion(&adap->config_completion);

   /* Ready to kick off the thread */

   adap->is_configuring = true;
   adap->kthread_config = kthread_run(cec_config_thread_func, adap,
                 "ceccfg-%s", adap->name);
   if (IS_ERR(adap->kthread_config)) {
      adap->kthread_config = NULL;
   } else if (block) {
      mutex_unlock(&adap->lock);
      wait_for_completion(&adap->config_completion);
      mutex_lock(&adap->lock);
   }
}
```

cec_config_thread_func file d'attente et transmet POLLE par cec_transmit_msg_fh. Si aucun accusé de réception n'est reçu, il attribue cette adresse.

Le callback adap->ops->adap_log_addr invoque dw_hdmi_cec_log_addr pour écrire l'adresse assignée dans les registres CEC.

L'initialisation est maintenant terminée (adap->is_configured=true). cec_post_state_event signale le changement de l'état du pilote vers le haut.

cec_msg_report_physical_addr crée un message d'ajout physique de rapport, le fait en file d'attente et le transmet.

complet(&adap->config_completion) réveille le thread en attente de configuration.

#### 2.3.2 Transmission des messages CEC {#232-transmitting-cec-messages}

La transmission de la couche supérieure est simple : appelez sendCecCommand, comme indiqué.

![Chiffre technique de la source chinoise, p. 22](/docs/rockchip-hdmi-cec/assets/cn-p22-1.webp)

Pour le paramètre HdmiCecMessage de sendCecCommand, voir:

```text
frameworks/base/services/core/java/com/android/server/hdmi/HdmiCecMessageBuilder.java
```

Flux du noyau :

![Chiffre technique de la source chinoise, p. 23](/docs/rockchip-hdmi-cec/assets/cn-p23-1.webp)

HAL invoque finalement le pilote cec_transmit par l'intermédiaire de IOCTL CEC_TRANSMIT.

```text
static long cec_transmit(struct cec_adapter *adap, struct cec_fh *fh,
         bool block, struct cec_msg __user *parg)
{

   struct cec_msg msg = {};
   long err = 0;

   if (!(adap->capabilities & CEC_CAP_TRANSMIT))
      return -ENOTTY;
   if (copy_from_user(&msg, parg, sizeof(msg)))
      return -EFAULT;

   /* A CDC-Only device can only send CDC messages */
   if ((adap->log_addrs.flags & CEC_LOG_ADDRS_FL_CDC_ONLY) &&
      (msg.len == 1 || msg.msg[1] != CEC_MSG_CDC_MESSAGE))
      return -EINVAL;


   mutex_lock(&adap->lock);
   if (adap->log_addrs.num_log_addrs == 0)
      err = -EPERM;
   else if (adap->is_configuring)
      err = -ENONET;
   else if (!adap->is_configured &&
      (adap->needs_hpd || msg.msg[0] != 0xf0))
      err = -ENONET;
   else if (cec_is_busy(adap, fh))
      err = -EBUSY;
   else
      err = cec_transmit_msg_fh(adap, &msg, fh, block);
   mutex_unlock(&adap->lock);
   if (err)

      return err;
   if (copy_to_user(parg, &msg, sizeof(msg)))
      return -EFAULT;
   return 0;
}
```

Une série de vérifications détermine d'abord si le pilote peut envoyer un message. cec_transmit_msg_fh l'ajoute ensuite à la file d'attente en attente de transmission. Structure du message:

```text
struct cec_msg {
      __u64 tx_ts;

      __u64 rx_ts;
      __u32 len;
      __u32 timeout;
      __u32 sequence;
      __u32 flags;
      __u8 msg[CEC_MAX_MSG_SIZE];
      __u8 reply;
      __u8 rx_status;
      __u8 tx_status;
      __u8 tx_arb_lost_cnt;
      __u8 tx_nack_cnt;
      __u8 tx_low_drive_cnt;
      __u8 tx_error_cnt;

};
```

Champs de structure :

| Nom | Descriptif |
| --- | --- |
| tx_ts | Horodatage nanoseconde défini une fois la transmission terminée. |
| rx_ts | Horodatage nanoseconde défini une fois la réception terminée. |
| len | Longueur du message. |
| séquence | Numéro de séquence de transmission attribué par le framework, utilisé pour tracer les réponses aux messages précédents. |
| message | Stocke la charge utile du message CEC. |
| répondre | TX uniquement : requêtes non nulles en attente d'une réponse, par ex. donner l'état d'alimentation de l'appareil attend le rapport de l'état d'alimentation. L'implémentation source définit toujours 0 et n'attend pas les réponses à l'intérieur du pilote. |
| rx_status | Recevoir le statut défini après la fin: CEC_RX_STATUS_OK, CEC_RX_STATUS_TIMEOUT, CEC_RX_STATUS_FEATURE_ABORT. |
| tx_status | Transmettre le statut défini après l'achèvement : CEC_TX_STATUS_OK, CEC_TX_STATUS_ARB_LOST, CEC_TX_STATUS_NACK, CEC_TX_STATUS_LOW_DRIVE, CEC_TX_STATUS_ERROR, CEC_TX_STATUS_MAX_RETRIES. |
| tx_arb_lost_cnt | Arbitrage Nombre d'erreurs perdu après la transmission. |
| tx_nack_cnt | Nombre d'erreurs non reconnues après la transmission. |
| tx_low_drive_cnt | Nombre d'erreurs détectées sur le lecteur faible après la transmission. |
| tx_error_cnt | Nombre d'erreurs après la transmission. |

cec_thread_func gère la file d'attente de transmission. Lorsqu'aucun message n'est transmis, il attend de nouveaux messages.

```text
wait_event_interruptible(adap->kthread_waitq,
  kthread_should_stop ||
  (!adap->transmitting &&

   !list_empty(&adap->transmit_queue)));
```

Après que cec_transmit_msg_fh file un message, il réveille cec_thread_func si aucune transmission n'est active. Sinon le message attend dans la file d'attente jusqu'à ce que la transmission actuelle soit terminée.

```text
if (fh)
   list_add_tail(&data->xfer_list, &fh->xfer_list);
list_add_tail(&data->list, &adap->transmit_queue);
adap->transmit_queue_sz++;
if (!adap->transmitting)

   wake_up_interruptible(&adap->kthread_waitq);

/* All done if we don't need to block waiting for completion */
if (!block)
   return 0;

/*
* If we don't get a completion before this time something is really
* wrong and we time out.
*/
timeout = CEC_XFER_TIMEOUT_MS;
/* Add the requested timeout if we have to wait for a reply as well */

if (msg->timeout)
   timeout += msg->timeout;

/*
* Release the lock and wait, retake the lock afterwards.
*/
mutex_unlock(&adap->lock);
res = wait_for_completion_killable_timeout(&data->c,
                msecs_to_jiffies(timeout));
mutex_lock(&adap->lock);

if (data->completed) {
   /* The transmit completed (possibly with an error) */

   *msg = data->msg;
   kfree(data);
   return 0;
}
```

Le callback adap->ops->adap_transmit appelle dw_hdmi_cec_transmit pour programmer les registres CEC et lancer la transmission.

Lorsque la transmission se termine, une interruption CEC se produit. dw_hdmi_cec_hardirq lit les registres et enregistre le succès ou le type d'erreur dans tx_status.

cec_transmit_done_ts collecte les erreurs et les réticule si nécessaire. Sans erreur, cec_data_completed termine la transmission et réveille cec_thread_func pour le message suivant.

#### 2.3.3 Réception de messages CEC {#233-receiving-cec-messages}

![Chiffre technique de la source chinoise, p. 27](/docs/rockchip-hdmi-cec/assets/cn-p27-1.webp)

Un message CEC entrant déclenche une interruption. dw_hdmi_cec_hardirq lit les registres CEC RX DATA pour l'obtenir.

cec_received_msg_ts vérifie si le message reçu est utilisable.

Sauf si le mode passthrough est activé, cec_receive_notify répond automatiquement selon CEC. L'implémentation source utilise toujours passthrough, donc il file en file d'attente le message reçu avec cec_queue_msg_fh et réveille poll_wait pour avertir l'espace utilisateur.

```text
 */
static void cec_queue_msg_fh(struct cec_fh *fh, const struct cec_msg *msg)

{
   static const struct cec_event ev_lost_msgs = {
      .event = CEC_EVENT_LOST_MSGS,
      .lost_msgs.lost_msgs = 1,
   };
   struct cec_msg_entry *entry;

   mutex_lock(&fh->lock);
   entry = kmalloc(sizeof(*entry), GFP_KERNEL);
   if (entry) {
      entry->msg = *msg;
      /* Add new msg at the end of the queue */
      list_add_tail(&entry->list, &fh->msgs);


      if (fh->queued_msgs < CEC_MAX_MSG_RX_QUEUE_SZ) {
         /* All is fine if there is enough room */
         fh->queued_msgs++;
         mutex_unlock(&fh->lock);
         wake_up_interruptible(&fh->wait);
         return;
      }
      /*
      * if the message queue is full, then drop the oldest one and

      * send a lost message event.
      */
      entry = list_first_entry(&fh->msgs, struct cec_msg_entry, list);
      list_del(&entry->list);
      kfree(entry);
   }
   mutex_unlock(&fh->lock);

   /*
   * We lost a message, either because kmalloc failed or the queue
   * was full.
   */

   cec_queue_event_fh(fh, &ev_lost_msgs, ktime_get_ns);
}
```

Lorsque le thread de surveillance des événements uevent_loop de HAL reçoit le message, il récupère les messages en file d'attente via IOCTL CEC_RECEIVE.

![Chiffre technique de la source chinoise, p. 28](/docs/rockchip-hdmi-cec/assets/cn-p28-1.webp)

FRAMEWORK passe les messages reçus vers le haut à travers les calques; onMessage envoie finalement chaque opcode à son gestionnaire correspondant, comme illustré.

#### 2.3.4 Gestion des événements CEC {#234-cec-event-handling}

Le pilote signale les changements d'état via ces types d'événements :

| Nom | Descriptif |
| --- | --- |
| CEC_EVENT_STATE_CHANGE | L'état de l'adaptateur a changé, par ex. configuré sur non configuré. |
| CEC_EVENT_LOST_MSGS | Messages perdus car la file d'attente de réception n'a pas été lue à temps. |
| CEC_EVENT_PIN_CEC_LOW | La broche CEC devient faible ; inutilisé dans la version source. |
| CEC_EVENT_PIN_CEC_HIGH | La broche CEC devient haute ; inutilisé dans la version source. |
| CEC_EVENT_PIN_HPD_LOW | La source indique que HPD devient élevé, normalement un plug-in HDMI. Cela est en conflit avec le nom de l'événement LOW ; conservé en attendant vérification. |
| CEC_EVENT_PIN_HPD_HIGH | La source indique que le HPD devient faible, normalement le HDMI est débranché. Cela est en conflit avec le nom de l'événement HIGH ; conservé en attendant vérification. |

Exemple de connexion à chaud HDMI :

![Chiffre technique de la source chinoise, p. 29](/docs/rockchip-hdmi-cec/assets/cn-p29-1.webp)

Le plug/unplug HDMI déclenche une interruption HDMI, qui appelle cec_queue_pin_hpd_event pour créer un événement HPD CEC.

cec_queue_event_fh fait la queue et réveille poll_wait pour le signaler.

HAL invoque cec_dqevent par l'intermédiaire de IOCTL CEC_DQEVENT pour récupérer l'événement et compléter la notification.

![Chiffre technique de la source chinoise, p. 30](/docs/rockchip-hdmi-cec/assets/cn-p30-1.webp)

HAL gère différents types d'événements séparément ; HPD continue de progresser.

onHotplug effectue la manipulation finale. Pour le plug-in, il appelle allocateLogicalAddress pour réaffecter l'adresse logique, en suivant essentiellement §2.3.1.2 (la source se réfère incorrectement à §2.2.1.2).

### 2.4 Interfaces pour ajouter des fonctionnalités CEC {#24-interfaces-for-adding-cec-features}

Le code original d'Android prend déjà en charge de nombreuses fonctionnalités CEC. Utilisez les interfaces suivantes pour ajouter des fonctionnalités non prises en charge:

Lancement d'un message CEC :

```text
frameworks/base/services/core/java/com/android/server/hdmi/HdmiControlService.java
```

```text
   /**
   * Transmit a CEC command to CEC bus.
   *

   * @param command CEC command to send out
   * @param callback interface used to the result of send command
   */
   @ServiceThreadOnly
   void sendCecCommand(HdmiCecMessage command, @Nullable SendMessageCallback
callback) {
      assertRunOnServiceThread;
      if (mMessageValidator.isValid(command) == HdmiCecMessageValidator.OK) {
         mCecController.sendCommand(command, callback);
      } else {
         HdmiLogger.error("Invalid message type:" + command);
         if (callback != null) {

           callback.onSendCompleted(SendMessageResult.FAIL);
         }
      }
   }

   @ServiceThreadOnly
   void sendCecCommand(HdmiCecMessage command) {
      assertRunOnServiceThread;
      sendCecCommand(command, null);
}
```

Créez le paramètre de commande HdmiCecMessage via l'interface correspondante à l'adresse :

```text
frameworks/base/services/core/java/com/android/server/hdmi/HdmiCecMessageBuilder.java
```

```text
  @Override
   @ServiceThreadOnly
   protected void onStandby(boolean initiatedByCec, int standbyAction) {

      assertRunOnServiceThread;
      if (!mService.isControlEnabled || initiatedByCec || !mAutoTvOff) {
         return;
      }
      switch (standbyAction) {
         case HdmiControlService.STANDBY_SCREEN_OFF:
           Slog.e(TAG, "send standby eee");
           /* cec cts specification requires that standby message must be
broadcast */
           mService.sendCecCommand(
                 HdmiCecMessageBuilder.buildStandby(mAddress,
Constants.ADDR_BROADCAST));
           break;

         case HdmiControlService.STANDBY_SHUTDOWN:
           // ACTION_SHUTDOWN is taken as a signal to power off all the
devices.
           mService.sendCecCommand(
                 HdmiCecMessageBuilder.buildStandby(mAddress,
Constants.ADDR_BROADCAST));
           break;
      }
}
```

Pour que la boîte mette le téléviseur en veille, CEC nécessite un message de veille. L'exemple appelle sendCecCommand avec un message créé par HdmiCecMessageBuilder.buildStandby.

Ajout de la gestion des messages CEC :

Le système reçoit et signale déjà des messages. S'il manque un gestionnaire pour un message entrant, ajoutez-en un. Les messages reçus atteignent onMessage, où le message.getOpcode obtient l'opcode et les fonctions handlexxxx gèrent les messages correspondants.

```text
frameworks/base/services/core/java/com/android/server/hdmi/HdmiCecLocalDevice.java
```

```text
@ServiceThreadOnly
 protected final boolean onMessage(HdmiCecMessage message) {
    assertRunOnServiceThread;

    if (dispatchMessageToAction(message)) {
   return true;
}
switch (message.getOpcode) {

   case Constants.MESSAGE_ACTIVE_SOURCE:
      return handleActiveSource(message);
   case Constants.MESSAGE_INACTIVE_SOURCE:
      return handleInactiveSource(message);
   case Constants.MESSAGE_REQUEST_ACTIVE_SOURCE:
      return handleRequestActiveSource(message);
   case Constants.MESSAGE_GET_MENU_LANGUAGE:
      return handleGetMenuLanguage(message);
   case Constants.MESSAGE_SET_MENU_LANGUAGE:
      return handleSetMenuLanguage(message);
   case Constants.MESSAGE_GIVE_PHYSICAL_ADDRESS:
      return handleGivePhysicalAddress;

   case Constants.MESSAGE_GIVE_OSD_NAME:
      return handleGiveOsdName(message);
   case Constants.MESSAGE_GIVE_DEVICE_VENDOR_ID:
      return handleGiveDeviceVendorId;
   case Constants.MESSAGE_GET_CEC_VERSION:
      return handleGetCecVersion(message);
   case Constants.MESSAGE_REPORT_PHYSICAL_ADDRESS:
      return handleReportPhysicalAddress(message);
   case Constants.MESSAGE_ROUTING_CHANGE:
      return handleRoutingChange(message);
   case Constants.MESSAGE_ROUTING_INFORMATION:
      return handleRoutingInformation(message);
   case Constants.MESSAGE_INITIATE_ARC:

      return handleInitiateArc(message);
   case Constants.MESSAGE_TERMINATE_ARC:
      return handleTerminateArc(message);
   case Constants.MESSAGE_SET_SYSTEM_AUDIO_MODE:
      return handleSetSystemAudioMode(message);
   case Constants.MESSAGE_SYSTEM_AUDIO_MODE_STATUS:
      return handleSystemAudioModeStatus(message);
   case Constants.MESSAGE_REPORT_AUDIO_STATUS:
      return handleReportAudioStatus(message);
   case Constants.MESSAGE_STANDBY:
      return handleStandby(message);
   case Constants.MESSAGE_TEXT_VIEW_ON:

      return handleTextViewOn(message);
   case Constants.MESSAGE_IMAGE_VIEW_ON:
      return handleImageViewOn(message);
   case Constants.MESSAGE_USER_CONTROL_PRESSED:
      return handleUserControlPressed(message);
   case Constants.MESSAGE_USER_CONTROL_RELEASED:
      return handleUserControlReleased;
   case Constants.MESSAGE_SET_STREAM_PATH:
      return handleSetStreamPath(message);
   case Constants.MESSAGE_GIVE_DEVICE_POWER_STATUS:
      return handleGiveDevicePowerStatus(message);
   case Constants.MESSAGE_MENU_REQUEST:
      return handleMenuRequest(message);

   case Constants.MESSAGE_MENU_STATUS:
      return handleMenuStatus(message);
   case Constants.MESSAGE_VENDOR_COMMAND:
        return handleVendorCommand(message);
      case Constants.MESSAGE_VENDOR_COMMAND_WITH_ID:
        return handleVendorCommandWithId(message);

      case Constants.MESSAGE_SET_OSD_NAME:
        return handleSetOsdName(message);
      case Constants.MESSAGE_RECORD_TV_SCREEN:
        return handleRecordTvScreen(message);
      case Constants.MESSAGE_TIMER_CLEARED_STATUS:
        return handleTimerClearedStatus(message);
      case Constants.MESSAGE_REPORT_POWER_STATUS:
        return handleReportPowerStatus(message);
      case Constants.MESSAGE_TIMER_STATUS:
        return handleTimerStatus(message);
      case Constants.MESSAGE_RECORD_STATUS:
        return handleRecordStatus(message);

      default:
        return false;
   }
}
```

Par conséquent, ajoutez le gestionnaire correspondant au commutateur pour prendre en charge un nouveau message CEC.

## 3. Méthodes courantes de débogage {#3-common-debugging-methods}

Lorsque CEC ne fonctionne pas correctement, déboguez dans cet ordre :

Exécutez le script de débogage pour capturer l’état et les journaux du nœud de débogage.

Utilisez l'état du nœud pour vérifier l'initialisation correcte et le fonctionnement normal.

Inspectez les journaux du noyau pour confirmer la réussite de la transmission/réception CEC.

Inspectez les journaux Android pour vérifier la gestion correcte des fonctionnalités.

### 3.1 Script de débogage {#31-debug-script}

Script de débogage CEC :

```text
#!/system/bin/sh

log ************start cec debug script**************

echo 2 > sys/module/cec/parameters/debug

if [ -f "/data/cec_status.txt" ]
then
rm /data/cec_status.log
fi

if [ -f "/data/cec_log.txt" ]
then
rm /data/cec_log.txt
fi
cat /sys/kernel/debug/cec/cec0/status >> /data/cec_status.txt
cat /sys/kernel/debug/dw-hdmi/ctrl >> /data/cec_status.txt


logcat -b all -f /data/cec_log.txt
```

Utilisation :

Poussez cec_debug.sh dans /system/bin.

Exécutez ./system/bin/cec_debug.sh avant de reproduire l'échec ; le chemin relatif de la source est conservé.

Le marqueur de journal ****start cec debug script****** identifie le moment où le script démarre.

Effectuez les opérations qui reproduisent la panne.

L'état de debug-node de la CEC est enregistré dans /data/cec_status.txt.

La sortie du noyau et du logcat synchronisé est enregistrée dans /data/cec_log.txt.

#### 3.1.1 Comprendre les journaux {#311-understanding-logs}

Le script capture les états et les journaux de debug-node. Les détails du nœud sont au §3.1.2. Se concentrer sur ces trois catégories de journaux :

Les messages contenant cec-dw_hdmi sont des logs de noyau :

```text
04-11 11:44:50.969 0 0 I cec-dw_hdmi: cec_transmit_msg_fh: 44
```

Capturez-les manuellement avec :

```text
dmesg | grep cec-dw_hdmi
```

Les messages contenant hdmicec sont des journaux HAL :

```text
04-11 12:39:59.015 281 281 I hdmicec : hdmi_cec_set_option: system_control:
value: 0
```

Capturez-les manuellement avec :

```text
logcat | grep hdmicec
```

Les messages contenant Hdmi sont des journaux de framework :

```text
04-11 11:44:50.565 391 494 W HdmiCecController: Failed to send <Give Device
Power Status> src: 4, dst: 0 with errorCode=-1
```

Capturez-les manuellement avec :

```text
logcat | grep Hdmi
```

Voir §3.2 pour des exemples d'analyse de log.

#### 3.1.2 Nœuds de débogage CEC {#312-cec-debug-nodes}

Chemin du nœud de débogage de l’état CEC :

```text
/sys/kernel/debug/cec/cec0/status
```

Le lire avec cat produit :

![Chiffre technique de la source chinoise, p. 35](/docs/rockchip-hdmi-cec/assets/cn-p35-1.webp)

```text
configured: 0
configuring: 0
phys_addr: f.f.f.f
number of LAs: 1
LA mask: 0x0000
has CEC follower (in passthrough mode)
pending transmits: 0
```

Descriptions des paramètres :

| Nom | Descriptif |
| --- | --- |
| configuré | 1 : correctement configuré. 0 : pas correctement configuré. |
| configuration | 1 : configuration en cours. 0 : non démarré ni terminé. |
| phys_addr | Adresse physique lue à partir du TV EDID. f.f.f.f signifie CEC non initialisé ou échec d'obtention d'une adresse. |
| Masque de Los Angeles | Masque d'adresse logique : 0x0000 avant initialisation. Le décalage donnant 0x1 identifie l'adresse ; par ex. 0x0010 >> 4 = 0x1 signifie l'adresse logique 0x4. |
| a un suiveur CEC (en mode passthrough) | Le pilote CEC ne gère pas directement les messages. |
| transmissions en attente | Nombre de messages CEC en attente de transmission. |

Nœud d'enregistrement du contrôleur HDMI :

```text
/d/dw-hdmi/ctrl
```

cat sur ce nœud affiche les registres du contrôleur HDMI. Inspectez les registres liés au CEC et consultez la fiche technique du contrôleur HDMI pour les définitions.

#### 3.1.3 Activation des journaux du noyau CEC {#313-enabling-cec-kernel-logs}

```text
echo 2 > /sys/module/cec/parameters/debug
```

Activez les journaux TX/RX des messages CEC.

```text
echo 1 > /sys/module/cec/parameters/debug
```

Activez d’autres journaux CEC.

### 3.2 Dépannage des pannes courantes {#32-troubleshooting-common-failures}

#### 3.2.1 Toutes les fonctions CEC échouent {#321-all-cec-functions-fail}

Effectuez ces vérifications même lorsque seules certaines fonctions CEC échouent.

Vérifiez que le commutateur CEC sous Paramètres/Entrée est activé.

Recherchez l'erreur d'ouverture de hdmi_cec_device_open dans les journaux et lancez ls -l /dev/cec0.

```text
130|rk3328_box:/ # ls -l /dev/cec0

crw-rw---- 1 system system 250, 0 2016-01-21 08:50 /dev/cec0
```

Vérifiez que les permissions de cec0 sont au moins celles affichées. Si la modification est insuffisante, vérifiez la modification suivante :

```text
diff --git a/ueventd.rockchip.rc b/ueventd.rockchip.rc
index a7d1356..9eb824d 100755

--- a/ueventd.rockchip.rc
+++ b/ueventd.rockchip.rc
@@ -96,6 +96,7 @@

 #for hdmi cec
 /dev/cec 0666 system system
+/dev/cec0 0660 system system
 #sofia
 /dev/dcc 0666 system system
 /dev/pmem_gfx 0666 system system
```

Vérifiez /sys/kernel/debug/cec/cec0/status pour un état normal (§3.1.2; la source se réfère au §3.1.1 et divise le statut du mot). Les échecs typiques suivent:

(1) phys_addr=f.f.f: vérifier la lecture EDID et le support TV CEC. (2) masque LA=0x0000: l'attribution logique des adresses a échoué.

```text
04-11 08:56:51.764 296 296 E hdmicec : can't make kernel addr done
```

Si le document est présent, vérifier la lecture correcte de l'EDID. Sinon, cherchez :

```text
04-11 08:56:51.764 296 296 D hdmicec : kernel logic addr:ff, preferred logic
addr:04
04-11 08:56:51.764 296 296 I hdmicec : kernel logaddr is not existing

04-11 08:56:51.764 296 296 D hdmicec : set_kernel_logical_address, logic
addr:04
```

logique addr n'a pas besoin d'être 04 mais doit être l'un des 04, 08 ou 0b. Si ce journal est absent, tracez le code à l'adresse suivante:

```text
Hardware/rockchip/hdmicec/hdmi_cec.cpp
```

Une fois le journal ci-dessus présent, vérifiez :

```text
04-11 08:35:37.297 0 0 I cec-dw_hdmi: new physical address 3.0.0.0
04-11 08:35:37.297 0 0 I cec-dw_hdmi: physical address: 3.0.0.0, claim 1

logical addresses
```

En cas d'absence, tracez cec_adap_s_log_addrs à :

```text
Kernel/drivers/media/cec/cec-api.c
```

Vérifiez ensuite ces journaux. 44 dans la première ligne est l'adresse POLL ; il peut également être 88 ou bb, et des journaux pour les trois peuvent se produire. Vérifiez le nombre d'appareils CEC connectés au téléviseur par rapport aux adresses ; voir le chapitre CEC de la spécification HDMI pour le processus complet. Inspectez l’état sur la deuxième ligne. Si l'adresse est confirmée libre mais que l'état n'est pas 04 (NACK), analysez les registres du contrôleur HDMI avec la forme d'onde CEC.

```text
04-11 08:35:37.297 0 0 I cec-dw_hdmi: cec_transmit_msg_fh: 44
04-11 08:35:37.326 0 0 I cec-dw_hdmi: cec_transmit_done_ts: status 04
```

#### 3.2.2 Le téléviseur entre en veille mais la box reste éveillée {#322-tv-enters-standby-but-the-box-stays-awake}

Android désactive par défaut la boîte de secours déclenchée par CEC. Set persistent.sys.hdmi.keep_awake à false, ou change sa valeur par défaut à false comme suit:

```text
diff --git
--- a/services/core/java/com/android/server/hdmi/HdmiCecLocalDevicePlayback.java

+++ b/services/core/java/com/android/server/hdmi/HdmiCecLocalDevicePlayback.java
@@ -210,7 +210,7 @@
   private ActiveWakeLock getWakeLock {
      assertRunOnServiceThread;
      if (mWakeLock == null) {
-        if (SystemProperties.getBoolean(Constants.PROPERTY_KEEP_AWAKE,
true)) {
+        if (SystemProperties.getBoolean(Constants.PROPERTY_KEEP_AWAKE,
false)) {
            mWakeLock = new SystemWakeLock;
         } else {
            // Create a dummy lock object that doesn't do anything about
wake lock,
```

Vérifiez les journaux capturés pour voir si la boîte a reçu une veille (0x36) :

```text
[ 3465.670484] cec-dw_hdmi: cec_received_msg_ts: 0f 36
[ 3465.670617] cec-dw_hdmi: cec_receive_notify: 0f 36
01-21 09:47:47.675 0 0 I cec-dw_hdmi: cec_received_msg_ts: 0f 36

04-11 09:16:32.963 299 342 D hdmicec : poll revent:41
01-21 09:47:47.675 0 0 I cec-dw_hdmi: cec_receive_notify: 0f 36
04-11 09:16:32.963 299 342 D hdmicec : poll receive msg
04-11 09:16:32.963 299 342 D hdmicec : poll receive msg[0]:0f
04-11 09:16:32.963 299 342 D hdmicec : poll receive msg[1]:36
```

Dans le cas contraire, utilisez un oscilloscope sur le bus CEC pour vérifier que le téléviseur a bien transmis en veille.

#### 3.2.3 La Box passe en veille mais le téléviseur reste éveillé {#323-box-enters-standby-but-the-tv-stays-awake}

Si cela se produit immédiatement après avoir allumé le téléviseur, attendez 15 secondes et réessayez. Certains téléviseurs ignorent brièvement les messages de veille après la mise sous tension.

Consultez ces journaux pour vérifier le flux de secours :

```text
04-11 08:37:13.823 394 394 V HdmiControlService: On standby-action cleared:4
04-11 08:37:13.823 394 394 V HdmiControlService: onStandbyCompleted

04-11 08:37:13.927 296 296 I hdmicec : send msg LEN:2,opcode:36,addr:4f
```

S'il est absent ou si seules les deux premières lignes apparaissent, tracez le code à l'adresse :

```text
frameworks/base/services/core/java/com/android/server/hdmi/HdmiControlService.java
```

Vérifiez ensuite ces journaux pour confirmer la transmission réussie du message de veille :

```text
04-11 08:37:13.928 0 0 I cec-dw_hdmi: cec_transmit_msg_fh: 4f 36
04-11 08:37:13.991 0 0 I cec-dw_hdmi: cec_transmit_done_ts: status 01
```

En cas d'absence, vérifier que hdmi_cec_send_message sur le chemin suivant est appelé correctement et invoque avec succès IOCTL CEC_TRANSMIT :

```text
Hardware/rockchip/hdmicec/hdmi_cec.cpp
```

Si les deux journaux apparaissent mais que le statut cec_transmit_done_ts n'est pas 01, une erreur de bus CEC s'est produite pendant la transmission. Analyser ensemble les registres des contrôleurs HDMI et les signaux CEC.

#### 3.2.4 La Box se réveille mais pas le téléviseur {#324-box-wakes-but-the-tv-does-not}

Vérifier la reprise normale de la box et vérifier l'initialisation CEC comme au §3.2.1.

Vérifiez si le message de réveil CEC a été envoyé avec succès :

```text
04-11 09:27:37.540 0 0 I cec-dw_hdmi: cec_transmit_msg_fh: 40 0d
04-11 09:27:37.593 0 0 I cec-dw_hdmi: cec_transmit_done_ts: status 01
04-11 09:27:37.594 0 0 I cec-dw_hdmi: cec_transmit_msg_fh: 4f 82 30 00

04-11 09:27:37.707 0 0 I cec-dw_hdmi: cec_transmit_done_ts: status 01
```

Si les deux journaux apparaissent mais que la transmission échoue (le statut n'est pas 01), analyser les registres du contrôleur HDMI et les signaux CEC. Si elle n'est pas disponible, suivre le flux de transmission ActiveSource et TextViewOn en commençant par onAddressAllocated dans :

```text
Frameworks/base/services/core/java/com/android/server/hdmi/HdmiCecLocalDevicePlayback.java
```

#### 3.2.5 La télécommande du téléviseur ne peut pas contrôler l'interface utilisateur de la box {#325-tv-remote-cannot-control-the-box-ui}

Les marques et les modèles de téléviseurs diffèrent considérablement, il n’existe donc pas de solution universelle. Les suggestions basées sur l'expérience suivantes peuvent ne pas s'appliquer à tous les téléviseurs.

Recherchez une source d’entrée CEC dédiée. Certains téléviseurs Samsung nécessitent de passer à l'entrée Anynet pour cette fonction.

Une fois que le téléviseur a atteint un état de fonctionnement stable, envoyez ActiveSource, par exemple via l'interface système onetouchplay :

```text
Frameworks/base/services/core/java/com/android/server/hdmi/OneTouchPlayAction.java
```

## 4. Références {#4-references}

HDMISpecification1_4b.pdf

RockchipAndroid5.x_HDMI_CEC_软件说明.doc (nom de fichier source)

[Service de contrôle HDMI-CEC (documentation Android)](https://source.android.google.cn/devices/tv/hdmi-cec)

{% endraw %}
