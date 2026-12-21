---
title: 'Rockchip Linux USB Gadget: Configuration, Audio, Réseautage, Stockage et Composite'
description: 'Rockchip Linux USB Gadget: Configuration, Audio, Réseautage, Stockage et Composite des périphériques — V1.0.0'
excerpt: 'Rockchip Linux USB Gadget: Configuration, Audio, Réseautage, Stockage et Composite'
translation_key: 176-rockchip-linux-usb-gadget
slug: 176-rockchip-linux-usb-gadget
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- Gadget
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux USB Gadget: Configuration, Audio, Réseautage, Stockage et Composite

Référence de plate-forme ArmSomM basée sur le chinois/anglais V1.0.0, RK-JC-YF-316, introduisant l'utilisation de Linux USB Gadget. Plateforme source : Linux, noyau v4.4. Vérifier le véritable ArmSoM SoC, BSP, noyau, port OTG et rkscript; ne pas assumer le support universel. Le chinois utilise des chiffres chinois; l'anglais, le russe et l'allemand utilisent des chiffres anglais, huit chacun. Les données sources, et non les mesures matérielles, en sont des exemples.

Risques/ambiguïtés de source : le redémarrage USB peut déconnecter ADB/network ; les blocs UMS nécessitent un accès exclusif. Aucune commande de commutation/montage exécutée. La prose source dit parfois S50usbdevce, contrairement à la commande S50usbdevice. La dernière section indique ADB+RNDIS mais les commandes activent MTP+ADB ; conservé, non corrigé silencieusement ou traité comme un exemple RNDIS exécutable. Le support Windows/UAC décrit la période source, et non une garantie de compatibilité actuelle.

Significations de code-comment: S50usbdevice vit dans /etc/init.d/ et utilise .usb_config là; usbdevice est dans /usr/bin/, règles dans /lib/udev/rules.d/, /tmp/.usb_config est généré. La syntaxe ALSA de périphérique est -D "hw:${card},${device}", par exemple hw:2,0; plughw résample le taux configuré. Exemple RNDIS correctifs 169.254.21.6.1 UMS peut utiliser /userdata/ums_shared.img au lieu d'une partition ; l'exemple génère FAT/8M et des automounts. ACM envoie un test d'écho de PC et reçoit avec chat sur Device; UVC par défaut à 640x480.

[ArmSoM Docs](https://docs.armsom.org/) · [Linux Gadget](https://www.kernel.org/doc/htmldocs/gadget/intro.html)

## 1. Cadre d'API Gadget Linux-USB {#1-linux-usb-gadget-api-framework}

USB Gadget est un système fonctionnant à l'intérieur d'un périphérique USB a normalement au moins trois couches à l'intérieur du noyau pour gérer le traitement de protocole USB, et peut avoir des couches supplémentaires dans le code d'espace utilisateur. L'API gadget est utilisée par la couche intermédiaire pour interagir avec le niveau le plus bas (qui gère directement le matériel). Dans Linux, du bas vers le haut, ces couches sont : Contrôleur USB : C'est le niveau le plus bas du logiciel. C'est la seule couche qui parle au matériel. Ce matériel est exposé par des objets de fin de série, qui acceptent des flux de tampons IN/OUT, et par des callbacks qui interagissent avec les pilotes gadget. Gadget USB : La limite inférieure de ce pilote implémente des fonctions USB neutres du matériel, en utilisant les appels au pilote de contrôleur. Par exemple, configurer une fonction en utilisant la réponse du protocole ep0, y compris les fonctionnalités spécifiques à la classe, et gérer les transferts IN et OUT sur tous les paramètres actuellement activés. Niveau supérieur : La plupart des pilotes gadget ont une limite supérieure qui se connecte à un pilote ou un cadre Linux dans Linux. Par cette frontière, les données que le pilote gadget produit et/ou consomme sont transmises par protocole sur USB. Calques supplémentaires : D'autres calques peuvent exister. Ces éléments pourraient inclure des couches de noyau, telles que les piles de protocole réseau, ainsi que des applications en mode utilisateur en se basant sur des API standard d'appel système POSIX telles que open(), close(), read() et write().

![Chiffre source — PDF p5](/docs/rockchip-linux-usb-gadget/assets/en-p005-figure-01.webp)

NOTE: Documents de référence: https://www.kernel.org/doc/htmldocs/gadget/intro.html

### 1.1 Configuration du noyau {#11-kernel-configuration}

La fonction Gadget USB est configurée dans menuconfig comme suit:

```text
Location:
  -> Device Drivers
    -> USB support
      -> USB Gadget Support
        -> USB Gadget Drivers
```

Il existe un ensemble de scripts de configuration automatique sous RK Linux, pour réaliser les fonctions de configuration automatique suivantes:

```text
CONFIG_USB_CONFIGFS_ACM
CONFIG_USB_CONFIGFS_RNDIS
CONFIG_USB_CONFIGFS_MASS_STORAGE
CONFIG_USB_CONFIGFS_F_FS
CONFIG_USB_CONFIGFS_F_MTP
CONFIG_USB_CONFIGFS_F_UAC1
CONFIG_USB_CONFIGFS_F_UAC2
CONFIG_USB_CONFIGFS_F_UVC
```

### 1.2 Configfs USB {#12-usb-configfs}

configfs est un système de fichiers basé sur le ram qui fournit l'inverse de la fonctionnalité de sysfs. Lorsque sysfs est une vue basée sur le système de fichiers des objets du noyau, configfs est un gestionnaire basé sur le système de fichiers des objets du noyau, ou config_items. Avec sysfs, un objet est créé dans le noyau (par exemple, lorsqu'un périphérique est découvert) et il est enregistré avec sysfs. Ses attributs apparaissent alors dans les sysfs, permettant à l'espace utilisateur de lire les attributs via readdir/read. Il peut permettre de modifier certains attributs par écrit. Le point important est que l'objet est créé et détruit dans le noyau, le noyau contrôle le cycle de vie de la représentation sysfs, et sysfs est simplement une fenêtre sur tout cela. Une configfs config_item est créée par une opération explicite de l'espace utilisateur : mkdir. Il est détruit par rmdir. Les attributs apparaissent à l'heure de mkdir, et peuvent être lus ou modifiés par lecture et écriture. Comme avec les sysfs, readdir interroge la liste des éléments et/ou attributs. symlink peut être utilisé pour regrouper les éléments. Contrairement aux systèmes, la durée de vie de la représentation est entièrement déterminée par l'espace utilisateur. Les modules du noyau qui soutiennent les éléments doivent y répondre.

## 2. Utilisation de Gadget USB {#2-usb-gadget-usage}

### 2.1 Processus de gestion USB {#21-usb-management-process}

Il y a trois fichiers liés à USB dans le paquetage RKScript:

```text
S50usbdevice # /etc/init.d/ 使⽤时，配合同级⽬录的.usb_config使⽤
usbdevice # /usr/bin/
61-usbdevice.rules # /lib/udev/rules.d/
#还有两个相关⽂件需要⽤⼾⾃建或修改
.usb_config # /etc/init.d/
/tmp/.usb_config # S50usbdevice ⾃动⽣成
```

![Chiffre source — PDF p7](/docs/rockchip-linux-usb-gadget/assets/en-p007-figure-01.webp)

Vous pouvez modifier directement .usb_config et exécuter le script S50usbdevce pour configurer la fonction USB au besoin. Une fois la fonction USB configurée avec succès, le journal suivant sera affiché pour indiquer que l'USB est prêt :

```text
[   66.178517] android_work: sent uevent USB_STATE=CONNECTED
[   66.179977] configfs-gadget gadget: high-speed config #1: b
[   66.180663] android_work: sent uevent USB_STATE=CONFIGURED
```

### 2.2 Configuration de la fonction {#22-function-configuration}

La configuration de la fonction USB est écrite dans /etc/init.d/.usb_config . Vous pouvez modifier la fonction USB en modifiant /tmp/.usb_config et exécuter /etc/init.d/S50usbdevice redémarrer pendant l'état d'exécution. Actuellement, la configuration automatique USB Gadget prend en charge les options suivantes pour .usb_config :

```text
usb_adb_en
usb_uac1_en
usb_uac2_en
usb_rndis_en
usb_mtp_en
usb_ums_en
usb_acm_en
usb_uvc_en
```

Différences entre /etc/init.d/.usb_config et /tmp/.usb_config :

/etc/init.d/.usb_config est la configuration par défaut, parfois votre système peut être un système en lecture seule, et le fichier est incapable de modifier. Il n'est donc pas recommandé de modifier ce fichier en cours d'exécution, sauf dans les cas spéciaux. /tmp/.usb_config est un fichier de copie de /etc/init.d/.usb_config . Après le démarrage, S50usbdevice copiera le /etc/init.d/.usb_config à /tmp qui est un espace de ram et pourrait être modifié à tout moment. Lorsque vous devez modifier la fonction USB dans l'état d'exécution, vous pouvez modifier ce fichier et réinitialiser la fonction USB par /etc/init.d/S50usbdevice redémarrer .

#### 2.2.1 BAD (Pont de débogage Android) {#221-adb-android-debug-bridge}

ADB est un outil de débogage polyvalent en ligne de commande qui peut être utilisé pour le transfert de fichiers, la connexion Unix Shell et d'autres fonctions. ADB sera correctement démarré par l'application de couche supérieure adbd, et le commutateur de compilation adbd doit être activé dans Buildroot.

```text
BR2_PACKAGE_ANDROID_TOOLS_ADBD
```

Après s'être assuré qu'un adbd est en cours d'exécution dans votre système, exécutez la commande suivante et connectez-vous à PC:

```text
echo usb_adb_en > /tmp/.usb_config
/etc/init.d/S50usbdevice restart
```

Exécutez des appareils adb, vous pouvez obtenir des appareils sur PC. Remarque : Si vous ne trouvez pas le périphérique par adb sous Linux, exécutez la commande suivante :

```text
adb kill-server
sudo adb devices
```

Dans le système Windows, le pilote ADB doit être installé, les appareils adb doivent fonctionner en tant qu'administrateur si nécessaire.

#### 2.2.2 UAC (classe audio USB) {#222-uac-usb-audio-class}

UAC implémente la fonction de transmission audio entre le périphérique et l'hôte pour les périphériques Host via l'interface PCM standard virtuel USB. UAC a deux versions, UAC1 et UAC2. Les différences entre UAC2 et UAC1 sont les suivantes : La bande passante de UAC2 est supérieure à UAC1 (la mise en œuvre de chaque plateforme est légèrement différente selon les tests réels) Windows 7 et certains systèmes Windows 10 ne prennent pas en charge UAC2 par défaut. Vous devez installer le pilote manuellement, mais ils supportent tous UAC1. Vous pouvez activer UAC en exécutant la commande suivante :

```text
echo usb_uac1_en > /tmp/.usb_config # or usb_uac2_en
/etc/init.d/S50usbdevice restart
```

Les tests UAC nécessitent une bibliothèque libre de tiers ALSA. Utilisez aplay -l ou arecord -l pour trouver les cartes son prises en charge utilisées pour jouer ou enregistrer:

```text
# aplay -l
card 2: rk3xxx [rk3xxx], device 0: USB Audio [USB Audio]
  Subdevices: 1/1
  Subdevice #0: subdevice #0

# 指定设备设⽤ -D "hw:${card},${device}" (上述信息即可写为 -D "hw:2,0")
```

Le processus de test UAC doit construire un retour en boucle de flux de données audio pour tester les fonctions de lecture et de capture UAC en même temps:

![Chiffre source — PDF p9](/docs/rockchip-linux-usb-gadget/assets/en-p009-figure-01.webp)

(1) PC lit audio sur le périphérique Linux:

```text
aplay -D "plughw:2,0" -f S16_LE -r 48000 -c 2 /userdata/test.wav
# plughw 如果⾳频采样率和设置的不符，alsa将对⾳频进⾏重采样，保证输出⾳频采样率和设置的⼀致
```

Windows : Faites un clic droit sur l'icône du son en bas à droite-> Ouvrez les paramètres du son -> Sélectionnez l'appareil de sortie et sélectionnez l'appareil (généralement son nom est Source/Sink qui est lié à la version Windows), puis ouvrez le lecteur pour jouer de la musique.

![Chiffre source — PDF p9](/assets/localized/figures/en/1ade6270601b9ba29147.webp)

(2) Le périphérique redirigera l'audio de la lecture UAC vers Capture

```text
arecord -D "hw:3,0" -f S16_LE -r 48000 -c 2 -t raw -N |  aplay -D "hw:3,0" -f S16_LE -r 48000 -c 2 -t raw -N
```

(3) PC redirigera l'audio de UAC Capture vers les haut-parleurs normaux Linux

```text
arecord -D "hw:2,0" -f S16_LE -r 44100 -c 2 -t raw -N | aplay -D "hw:1,0" -f S16_LE -r 44100 -c 2 -t raw -N
```

Windows : Cliquez-droit sur l'icône du son dans le coin inférieur droit-> "Ouvrir les paramètres du son"-> Sélectionnez l'appareil d'entrée et sélectionnez l'appareil (généralement son nom est Source/Sink qui est lié à la version Windows)

![Chiffre source — PDF p10](/docs/rockchip-linux-usb-gadget/assets/en-p010-figure-01.webp)

Cliquez sur Propriétés de l'appareil->Propriétés supplémentaires de l'appareil , sélectionnez l'élément Écouter et écouter cet appareil , cliquez sur Lire à travers cet appareil pour sélectionner l'appareil de lecture original de PC.

![Chiffre source — PDF p10](/docs/rockchip-linux-usb-gadget/assets/en-p010-figure-02.webp)

De cette façon, vous entendrez l'audio de test de l'enceinte de votre PC.

#### 2.2.3 RNDIS (Spécifications d'interface du pilote réseau à distance) {#223-rndis-remote-network-driver-interface-specification}

RNDIS fournit des spécifications d'interface réseau basées sur USB. L'interaction des données entre le périphérique et l'hôte peut être effectuée par des commandes réseau (comme SSH, etc.). Exécutez les commandes suivantes pour activer la fonction RNDIS :

```text
echo usb_rndis_en > /tmp/.usb_config
/etc/init.d/S50usbdevice restart
```

Vous pouvez trouver une nouvelle carte réseau sur Host et Device par ifconfig :

```text
# Host Linux
ifconfig
enp0s20u3u4u4 Link encap:Ethernet  HWaddr d6:11:03:17:c3:97
          inet6 addr: fe80::3fa6:da84:77bd:122a/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:61 errors:0 dropped:0 overruns:0 frame:0
          TX packets:187 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:7198 (7.1 KB)  TX bytes:41844 (41.8 KB)
# Device
ifconfig
usb0      Link encap:Ethernet  HWaddr 46:26:71:47:E3:9F
          inet addr:169.254.216.27  Bcast:169.254.255.255  Mask:255.255.0.0
          inet6 addr: fe80::9e72:7f20:cc68:4a34/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:606 errors:606 dropped:0 overruns:0 frame:606
          TX packets:125 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:100024 (97.6 KiB)  TX bytes:30346 (29.6 KiB)
```

Host n'a pas assigné d'adresse IPv4 qui peut être spécifiée manuellement par la commande ifconfig :

```text
#固定RNDIS地址为169.254.216.1
ifconfig enp0s20u3u4u4 down
ifconfig enp0s20u3u4u4 169.254.216.1
ifconfig enp0s20u3u4u4 up
```

Maintenant, vous pouvez utiliser la commande ping sur Device ou Host pour communiquer entre eux. Remarque : l'adresse IPV4 est assignée automatiquement et avec succès sans affectation manuelle sous Windows.

#### 2.2.4 PMT (Protocole de transfert des médias) {#224-mtp-media-transfer-protocol}

MTP est un protocole de transfert de fichiers multimédia proposé par Microsoft, qui peut partager facilement des fichiers multimédias entre l'appareil et l'hôte. MTP pourrait commencer normalement dépendait du serveur mtp de l'application de couche supérieure. et le commutateur de compilation de serveur mtp dans Buildroot devrait être activé.

```text
BR2_PACKAGE_MTP
```

Après s'être assuré qu'il y a un serveur mtp dans le système, exécutez la commande suivante et connectez-vous à PC :

```text
echo usb_mtp_en > /tmp/.usb_config
/etc/init.d/S50usbdevice restart
```

Ensuite, vous verrez le périphérique "--- MODEL ---" sur le PC, qui est le même dans Linux et Windows. Remarque : Le nom d'attribut MTP peut être modifié dans buildroot/package/rockchip/mtp, veuillez vous référer au patch. Le répertoire /userdata est partagé par défaut.

#### 2.2.5 UMS (entreposage de masse de l'USB) {#225-ums-usb-mass-storage}

UMS fournit un stockage externe de grande capacité pour les appareils Host. Les différences entre UMS et MTP sont les suivantes : UMS fonctionne en blocs, mais MTP fonctionne en fichiers. Lorsque UMS fonctionne, le bloc cible fonctionne exclusivement, si multi-utilisateur actionne le même bloc cause des erreurs ; mais MTP prend en charge l'opération multi-utilisateur. Exécutez la commande suivante pour activer UMS :

```text
echo usb_ums_en > /tmp/.usb_config
echo "ums_block=/dev/block/by-name/userdata" >> /tmp/.usb_config # 可⽤镜像⽂件替换具体分区，例如/userdata/ums_shared.img
/etc/init.d/S50usbdevice restart
```

Vous verrez un nouveau lecteur USB sur votre PC. Comme UMS Block fonctionne exclusivement, S50usbdevice fournit une nouvelle propriété qui permet à UMS Block d'être désinstallé de l'appareil lorsqu'il est connecté à un PC pour empêcher l'appareil de fonctionner mal; lorsque l'ordinateur est déconnecté, il sera remonté à /mnt/ums . Vous pouvez activer les propriétés suivantes dans .usb_config :

```text
echo "ums_block_auto_mount=on" >> /tmp/.usb_config
```

Si vous ne voulez pas utiliser une partition logique pour charger UMS, vous pouvez utiliser un fichier image au lieu d'une partition logique. image peut être générée par vous-même ou automatiquement générée par le script S50usbdevice.

```text
# ⾃动⽣成⼀个 fat 格式， 8M ⼤⼩的image⽂件，并开启UMS⾃动挂载
echo usb_ums_en > /tmp/.usb_config
echo "ums_block=/userdata/ums_shared.img" >> /tmp/.usb_config
echo "ums_block_size=8" >> /tmp/.usb_config #Unit M
echo "ums_block_type=fat" >> /tmp/.usb_config
echo "ums_block_auto_mount=on" >> /tmp/.usb_config
/etc/init.d/S50usbdevice restart
```

Toutes les opérations ci-dessus peuvent être configurées dans Buildroot dans ce chemin : Paquets cibles-> Paquets Rockchip BSP-> stockage de masse de rockchip USB. Après la configuration, rebâtir RKscript pour générer automatiquement /etc/init.d/.usb_config.

![Chiffre source — PDF p12](/docs/rockchip-linux-usb-gadget/assets/en-p012-figure-01.webp)

#### 2.2.6 ACM (CDC - ACM: Classe de dispositif de communication - Modèle de contrôle abstrait) {#226-acm-cdc---acm-communication-device-class---abstract-control-model}

Il peut être compris comme un port série virtuel USB, et génère des périphériques ATS à la fois dans l'appareil et l'hôte. Exécutez la commande suivante pour activer ACM :

```text
echo usb_acm_en > /tmp/.usb_config
/etc/init.d/S50usbdevice restart
```

Après avoir activé ACM, le périphérique /dev/ttyGS0 sera trouvé sur le Device et le périphérique /dev/ttyACM0 sera trouvé sur le PC.

```text
#PC上运⾏
echo test > /dev/ttyACM0
#Device上运⾏
cat /dev/ttyGS0 #得到 test 输出
```

#### 2.2.7 UVC (classe vidéo de l'USB) {#227-uvc-usb-video-class}

La fonction UVC nécessite une application UVC pour démarrer normalement. Une démo de test ( uvc_app ) est fournie dans Buildroot, et le commutateur de compilation correspondant doit être activé dans Buildroot.

```text
BR2_PACKAGE_UVC_APP
```

Pour modifier manuellement le script S50usbdevice et ajouter :

```text
-       # Add uvc app here with start-stop-daemon
+       if [ $UVC_EN = on ];then
+               start-stop-daemon --start --quiet --background --exec
/usr/bin/uvc_app -- 640 480
+       fi
```

Utilisez la commande suivante pour activer UVC :

```text
echo usb_uvc_en > /tmp/.usb_config #默认输出640x480格式图像
/etc/init.d/S50usbdevice restart
```

Outil de vérification sur l'hôte: il recommande d'utiliser guvcview dans Linux et amcap dans Windows, sélectionnez Device-> Caméra UVC / Options-> Aperçu

![Chiffre source — PDF p13](/docs/rockchip-linux-usb-gadget/assets/en-p014-figure-01.webp)

Le coin inférieur gauche montre le taux de trame. Remarque : uvc_app n'est qu'une démonstration de test, pas une application formelle. Il affiche 4 bandes de couleur unie. Les utilisateurs peuvent modifier l'application en fonction de cette démo. L'application UVC est nécessaire lorsque vous utilisez la fonction UVC; sinon, le démarrage direct de la fonction UVC causera des fonctions USB anormales. Si votre système est un système de fichiers en lecture seule, S50usbdevice doit être modifié à l'avance avant que le système est emballé UVC n'est pas amical prise en charge hot plug. Une fois USB Gadget terminé l'action sans soudure, UVC ne sera pas utilisé normalement, ce qui est causé par le mécanisme d'enregistrement V4L2.

### 2.3 Dispositif composite USB {#23-usb-composite-device}

Si les conditions de port et de bande passante le permettent, la fonction composite de USB Gadget peut être utilisée pour combiner plusieurs fonctions USB Gadegt en un seul port USB. Par exemple: combiner ADB + RNDIS:

```text
echo usb_mtp_en > /tmp/.usb_config
echo usb_adb_en >> /tmp/.usb_config
/etc/init.d/S50usbdevice restart
```

{% endraw %}
