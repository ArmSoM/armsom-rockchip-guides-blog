---
title: Guide de test du logiciel et du système Rockchip Linux
description: Guide de test du logiciel et système de Rockchip Linux — V2.0.2
excerpt: Guide de test du logiciel et du système Rockchip Linux
translation_key: 200-rockchip-linux-software-test
slug: 200-rockchip-linux-software-test
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: system
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- Essai
- Construire la racine
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide de test du logiciel et du système Rockchip Linux

Basé sur le chinois et l'anglais RK-SM-YF-352 V2.0.2 (2024-05-16), le chinois étant la base technique. Les cinq chapitres, commandes, paramètres de test et captures d'écran sont conservés. Il s'agit d'une référence de plate-forme ArmSoM : vérifier le tableau, SoC, SDK/BSP et les périphériques. Aucun test de dispositif n'a été effectué. Avertissement : la source dd écrit des partitions écraser, la création/mise à niveau SD inclut l'effacement flash, et le menu de récupération inclut tout effacer. Sauvegarder les données et vérifier les cibles; ne pas exécuter ces exemples sur des appareils contenant des données précieuses. killall bash met également fin à des processus Bash non liés.

## 1. Essai des fonctions {#1-functions-test}

### 1.1 La racine de construction {#11-buildroot}

#### 1.1.1 Vidéo {#111-video}

Vidéo :

```text
rkisp_demo --device=/dev/video1 --output=/tmp/isp.yuv --iqfile=/etc/iqfiles/OV5695.xml
```

Lecture vidéo: Tirez le fichier dans le répertoire /tmp/cif.yuv sur PC: adb pull /tmp/cif.yuv /tmp/cif.yuv , et lisez-le à travers un outil YUV.

#### 1.1.2 Enregistrement {#112-recording}

arecord -c canal -r fréquence d'échantillonnage -f bits d'échantillonnage -d durée d'enregistrement/enregistrement chemin de stockage/enregistrement nom du fichier . Canal ch_tbl=2 4 6 8" Fréquence d'échantillonnage: fs_tbl=8000 11025 16000 22050 32000 44100 48000 64000 88200 96000 176400 192000" Débits d'échantillonnage: bits_tbl="S16_LE S24_LE S32_LE" Format de paquet "wmv, wav, mp3, Par exemple : Enregistrement limité dans le temps- après enregistrement pendant 10 secondes va sortir et enregistrer automatiquement :

```text
arecord -c 2 -r 44100 -f S16_LE –d 10 /tmp/record.wav
```

Enregistrement illimité du temps -ctrl+c: sortie pour enregistrer:

```text
arecord -c 2 -r 44100 -f S16_LE /tmp/record.wav
```

Lire les fichiers d'enregistrement & #160;:

```text
aplay /tmp/record.wav
```

#### 1.1.3 Connexion Wi-Fi {#113-wi-fi-connecting}

Méthode 1: script wifi_start.sh Si le sdk intègre le script wifi_start.sh, vous pouvez ajouter ssid et mot de passe directement après le script.

```text
wifi_start.sh WiFi-AP password
```

Méthode 2: Modifier le fichier de configuration

```text
$ vi /data/cfg/wpa_supplicant.conf
ctrl_interface=/var/run/wpa_supplicant #It is not recommended to modify by default!
ap_scan=1
update_config=1 #This configuration enables the hotspots configured by the wpa_cli command to be saved in the
conf file (wpa_cli save_config)
#Encrypted wi-fi
network={
    ssid="WiFi-AP"   # Wi-Fi name
    psk="password"   # Wi-Fi password
    key_mgmt=WPA-PSK # Authentication method
}
#Unencrypted Wi-Fi:
network={
    ssid="WiFi-AP"  # Wi-Fi name
    key_mgmt=NONE   # Authentication method
}

#Let the wpa_supplicant process re-read the above configuration:
wpa_cli -i wlan0 -p /var/run/wpa_supplicant reconfigure
#Initiate connection:
wpa_cli -i wlan0 -p /var/run/wpa_supplicant reconnect
```

Méthode 3: Outil wpa_cli

```text
#EncryptedWi-Fi:
wpa_cli -i wlan0 -p /var/run/wpa_supplicant remove_network 0
wpa_cli -i wlan0 -p /var/run/wpa_supplicant ap_scan 1
wpa_cli -i wlan0 -p /var/run/wpa_supplicant add_network
wpa_cli -i wlan0 -p /var/run/wpa_supplicant set_network 0 ssid "WiFi-AP"
wpa_cli -i wlan0 -p /var/run/wpa_supplicant set_network 0 key_mgmt WPA-PSK
wpa_cli -i wlan0 -p /var/run/wpa_supplicant set_network 0 psk '"password"'
wpa_cli -i wlan0 -p /var/run/wpa_supplicant select_network 0
wpa_cli -i wlan0 -p /var/run/wpa_supplicant save_config #Save the above configuration to the conf file
#Unencrypted Wi-Fi:
wpa_cli -i wlan0 -p /var/run/wpa_supplicant remove_network 0
wpa_cli -i wlan0 -p /var/run/wpa_supplicant ap_scan 1
wpa_cli -i wlan0 -p /var/run/wpa_supplicant add_network
wpa_cli -i wlan0 -p /var/run/wpa_supplicant set_network 0 ssid "WiFi-AP"
wpa_cli -i wlan0 -p /var/run/wpa_supplicant set_network 0 key_mgmt NONE
wpa_cli -i wlan0 -p /var/run/wpa_supplicant select_network 0
wpa_cli -i wlan0 -p /var/run/wpa_supplicant save_config
```

Vérifier l'état de la connexion & #160;:

```text
wpa_cli -i wlan0 -p /var/run/wpa_supplicant status
```

Pour plus de détails, veuillez consulter Rockchip_Developer_Guide_Linux_WIFI_BT_CN.pdf

#### 1.1.4 Joueur de musique {#114-music-player}

```text
aplay /media/usb0/musicdemo.wmv
```

#### 1.1.5 Heure du système {#115-system-time}

```text
date                               #check system time
date --set='2018-12-24 15:17:42'   #Set system time
hwclock --show                     #check hardware time
hwclock --systohc                  #synchronous display of hardware time and system time
```

#### 1.1.6 Horloge du CCF {#116-rtc-clock}

Vérifiez si l'heure a changé dans l'état courant ou après le redémarrage.

```text
cat /sys/class/rtc/rtc0/time
```

#### 1.1.7 Lecture vidéo {#117-video-playback}

Lecture vidéo dans une seule fenêtre :

```text
gst-play-1.0 /oem/SampleVideo_1280x720_5mb.mp4
```

Lecture vidéo dans plusieurs fenêtres :

```text
sh /rockchip-test/video/test_gst_multivideo.sh
```

#### 1.1.8 Mise à jour et démarrage de la carte SD {#118-sd-card-upgrade-and-boot}

Insérez la carte SD dans le PC, exécutez le SD_Firmware_Tool.exe sur le PC, sélectionnez le firmware upgrade/SD boot, sélectionnez firmware- update.img et commencez à créer. Après que le SDK entre dans le maskrom et efface le flash, allumez. Insérez la carte SD préparée, l'alimentation sur le SDK, et il va automatiquement graver le firmware.

![Guide de test du logiciel et système de Rockchip Linux — fr 6](/docs/rockchip-linux-software-test/assets/en-p006-figure-01.webp)

#### 1.1.9 Recherche dans le fichier {#119-search-the-file}

```text
find ./ -name ***
```

#### 1.1.10 Mémoires de contrôle {#1110-check-memories}

```text
cat /proc/meminfo or free –h
```

#### 1.1.11 Vérifier l'utilisation du disque (titre source: Vérifiez l'utilisation de la mémoire) {#1111-check-disk-usage-source-heading-check-memory-usage}

```text
df -h
```

### 1.2 Debian {#12-debian}

#### 1.2.1 Position du terminal {#121-terminal-position}

Position du terminal: démarrage -&gt; Outils Système -&gt; LXTerminal

#### 1.2.2 Connexion Wi-Fi {#122-wi-fi-connection}

Saisissez la commande suivante dans le port série :

```text
nmcli r wifi on  #steps 1：turn on Wi-Fi
nmcli dev wifi   #steps 2：scan nearby AP
#steps 3：connect AP
nmcli dev wifi connect "DIR-803" password "839919060" ifname wlan0
nmcli r wifi off #steps 4：turn off Wi-Fi
```

#### 1.2.3 Double écran avec affichage différent {#123-dual-screen-with-different-display}

Utilisez xrandr pour vérifier le nombre de dispositifs d'affichage. Par exemple, les deux dispositifs suivants, HDMI-1 et DP-1 peuvent être détectés :

```text
root@linaro-alip:/# xrandr
Screen 0: minimum 320 x 200, current 1920 x 1920, maximum 16384 x 16384
HDMI-1 connected primary 1920x1080+0+0 (normal left inverted right x axis y axis) 0mm x 0mm
   1920x1080     60.00 +  60.00*   50.00    30.00    24.00
   1920x1080i    60.00    50.00    50.00
   1280x1024     60.02
   1280x720      60.00    50.00    50.00
   720x576       50.00    50.00
   720x576i      50.00
   720x480       59.94    59.94
   720x480i      59.94
HDMI-2 disconnected (normal left inverted right x axis y axis)
```

```text
DSI-1 connected 1080x1920+0+0 (normal left inverted right x axis y axis) 0mm x 0mm
   1080x1920     59.90*+
DP-1 disconnected (normal left inverted right x axis y axis)
DP-2 disconnected (normal left inverted right x axis y axis)
```

xrandr est utilisé pour définir la relation entre les deux écrans:

```text
su linaro-c "DISPLAY=:0 xrandr--output HDMI-1--above DSI-1"
```

Le --ci-dessus peut être remplacé par le droit de, gauche, ci-dessous, le même-comme, préféré, off, etc. Pour plus de détails, veuillez consulter Rockchip_Developer_Guide_Linux_Graphics_CN.pdf

#### 1.2.4 Double écran avec différents sons {#124-dual-screen-with-different-audio}

Méthode 1: Ouvrez le Sound&amp;Video----&gt;PulseAudio Volume Control dans le coin inférieur gauche:

![Guide de test du logiciel et système de Rockchip Linux — fr 7](/assets/localized/figures/en/d8716d33a4874489035d.webp)

Méthode 2: Utilisez aplay pour confirmer la carte son et sélectionnez la carte son à jouer:

```text
root@linaro-alip:/# aplay -l
**** List of PLAYBACK Hardware Devices ****
card 0: rockchipdp0 [rockchip,dp0], device 0: rockchip,dp0 spdif-hifi-0 [rockchip,dp0 spdif-hifi-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 1: rockchipes8388 [rockchip-es8388], device 0: dailink-multicodecs ES8323.7-0011-0 [dailink-multicodecs
ES8323.7-0011-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 2: rockchiphdmi0 [rockchip-hdmi0], device 0: rockchip-hdmi0 i2s-hifi-0 [rockchip-hdmi0 i2s-hifi-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0

dp0: aplay-Dplughw:0,0/dev/urandom
es8388: aplay-Dplughw:1,0/dev/urandom
hdmi0: aplay-Dplughw:2,0/dev/urandom
```

Méthode 3 : Ouvrez une chanson et faites-la glisser de l'écran principal à l'écran secondaire, puis sélectionnez une carte son pour jouer de la même manière sur l'écran principal pour compléter le double écran avec une fonction audio différente. Pour plus de détails, veuillez consulter Rockchip_Developer_Guide_Linux_Graphics_CN.pdf

#### 1.2.5 Rotation de l'affichage {#125-display-rotation}

Rotation normale/gauche/droite:

```text
vi /etc/X11/xorg.conf.d/20-modesetting.conf
```

Changez la normale à gauche/droite/ et elle prendra effet après le redémarrage.

## 2. Essai de performance {#2-performance-test}

### 2.1 Essai de lecture et d'écriture des disques {#21-disk-read-and-write-test}

Vérifiez d'abord les nœuds de l'appareil avec fdisk -l. La source utilise la dernière partition, mmcblk0p8 (14,6G), comme données utilisateur en écriture pour les tests de performance eMMC. Cela n'établit pas que chaque dernière partition de la carte est en écriture ; le test d'écriture suivant écrase ses données.

```text
root@linaro-alip:~# fdisk -l
Disk /dev/mmcblk0: 29.1 GiB, 31268536320 bytes, 61071360 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 1124E418-9008-41F8-9E3D-8D872216C8A1
Device           Start      End  Sectors  Size Type
/dev/mmcblk0p1    16384    24575     8192    4M unknown
/dev/mmcblk0p2    24576    32767     8192    4M unknown
/dev/mmcblk0p3    32768   163839   131072   64M unknown
/dev/mmcblk0p4   163840   425983   262144  128M unknown
/dev/mmcblk0p5   425984   491519    65536   32M unknown
/dev/mmcblk0p6   491520 29851647 29360128   14G unknown
/dev/mmcblk0p7 29851648 30113791   262144  128M unknown
/dev/mmcblk0p8 30507008 61071295 30564288 14.6G unknown
```

#### 2.1.1 eMMC Lecture et écriture {#211-emmc-read-and-write}

Écrivez :

```text
dd if=/dev/zero of=/dev/mmcblk0p8 bs=1M count=2000 oflag=direct,nonblock
```

Lire :

```text
dd if=/dev/mmcblk0p8 of=/dev/null bs=1M count=2000 iflag=direct,nonblock
```

#### 2.1.2 Disque U Lecture et écriture {#212-u-disk-read-and-write}

Écrivez :

```text
dd if=/dev/zero of=/dev/sda1 bs=1M count=2000 oflag=direct,nonblock
```

Lire :

```text
dd if=/dev/sda1 of=/dev/null bs=1M count=2000 iflag=direct,nonblock
```

### 2.2 Mode de fonctionnement défini {#22-set-performance-mode}

```text
echo performance | tee $(find /sys/ -name *governor)
```

### 2.3 Vérifier la fréquence de DDR du processeur {#23-check-cpu-ddr-frequency}

```text
cat /sys/kernel/debug/clk/clk_summary |grep -E "cpu|arm|ddr"
```

### 2.4 Glmark2 Score de performance {#24-glmark2-performance-score}

Buildroot glmark2 Affiche la performance de l'écran :

```text
sh /rockchip-test/gpu/test_fullscreen_glmark2.sh
```

Ne pas afficher la partition de performance de l'écran :

```text
sh /rockchip-test/gpu/test_offscreen_glmark2.sh
```

## 3. Essai de stabilité du matériel {#3-hardware-stability-test}

### 3.1 OO-DOMAGNES {#31-io-domains}

La tension d'alimentation matérielle de tous les domaines d'alimentation GPIO est nécessaire pour correspondre à la configuration du logiciel. Veuillez réexaminer la justesse de la configuration de tension avant la production en série, en particulier la configuration des alimentations Wi-Fi, FLASH et Ethernet IO. Sinon, les problèmes suivants se poseront : Si la configuration du logiciel est 1.8V, mais que l'alimentation matérielle est 3.3V, cela causera le fonctionnement du circuit de basse tension en surtension et le jeu de puces sera endommagé après un long travail. Si la configuration du logiciel est 3.3V, mais que l'alimentation matérielle est 1.8V, le circuit fonctionnera anormalement; Pour la méthode de vérification de configuration, veuillez consulter la documentation sous la plateforme de puce correspondante. Par exemple, pour RK3568, veuillez vous référer à : Rockchip_RK356X_Introduction_IO_Power_Domains_Configuration_CN.pdf

### 3.2 Alimentation électrique {#32-power-supply}

Il est recommandé que la conception de l'alimentation électrique du matériel du projet utilise notre conception de référence. Si la solution d'alimentation électrique est modifiée ou si les composants sont sélectionnés différemment, en particulier lorsque l'on utilise des alimentations discrètes plutôt que notre solution d'alimentation PMIC adaptée, il faut effectuer des essais nécessaires (y compris tester la séquence d'alimentation pendant les démarrages et les redémarrages à froid, la tension et les ondulations dans des conditions de charge élevée) sur toutes les alimentations de base liées au démarrage des puces, comme : VDD_LOGIC, VDD_ARM, VCC_PMU, Fournitures VCC_DDR, etc.

### 3.3 Signal {#33-signal}

Une fois les schémas matériels du projet terminés, il est recommandé de les soumettre par le biais du système Redmine à nos ingénieurs pour qu'ils puissent les examiner, en particulier la section DDR, qui doit suivre strictement notre modèle de conception. En même temps, la sélection des puces DDR, EMMC et FLASH doit être faite à partir de notre AVL, qui peut être obtenu par Redmine.

### 3.4 Essai à haute et basse température {#34-high-and-low-temperature-test}

En plus des essais de stabilité à température ambiante, il est recommandé que les clients effectuent des essais de résistance au CPU, de résistance au DDR, de réinitialisation et de démarrage à froid dans des environnements à haute et basse température qui sont les températures réelles de fonctionnement du produit pour assurer la stabilité du produit dans des environnements à haute et basse température.

## 4. Essai de stabilité du logiciel {#4-software-stability-test}

Cette section présente principalement les outils de base utilisés par la suite de test Rockchip et comment utiliser la suite de test Rockchip pour terminer les tests de stabilité logicielles pour les produits.

### 4.1 Outils de base {#41-basic-tools}

#### 4.1.1 Essai de résistance {#411-stressapptest}

##### 4.1.1.1 Aperçu général {#4111-overview}

Stressapptest créera des fils à copier et directement lus à partir du disque et à écrire. Il essaie de maximiser la charge mémoire du système autant que possible pour effectuer des tests plus efficaces. En outre, il vise à randomiser les données du processeur et des E/S vers la mémoire, créant un environnement réel simulé pour tester la stabilité des appareils matériels actuels. Il a été utilisé chez Google depuis un certain temps et maintenant il est disponible sous la licence apache 2.0. stressapptest peut être utilisé pour les fins suivantes: Test de stress: comme décrit ici. Qualification matérielle et débogage. Test d'interface mémoire : voir la théorie derrière cela. Tests de disque.

##### 4.1.1.2 Utilisation {#4112-usage}

Pour exécuter, une commande typique serait :

```text
stressapptest -s 20 -M 256 -m 8 -W    # Test 256MB, running 8 "warm copy" threads. Exit after 20 seconds.
stressapptest --help                  # list the available arguments.
```

Arguments communs

| Option | Signification / par défaut |
|---|---|
| `-M mbytes` | Mégaoctets RAM à tester; détecter automatiquement la mémoire disponible |
| `-s seconds` | Secondes à courir; 20 |
| `-m threads` | Fil de copie mémoire; détecte automatiquement le nombre de processeurs |
| `-W` | Copies plus intensives de processeurs; faux |
| `-n ipaddr` | Fil réseau se reliant à ipaddr; aucun |
| `--listen` | Écouter et répondre aux fils de réseau; 0 |
| `-f filename` | Fil de disque utilisant un nom de fichier temporaire; aucun |
| `-F` | Ne pas vérifier chaque transaction; utiliser libc memcpy; false |
| `-l logfile` | Fichier de sortie de journal; aucun |
| `-v level` | Verbosité 0–20; défaut 8 |

#### 4.1.2 memtester {#412-memtester}

##### 4.1.2.1 Aperçu général {#4121-overview}

Un utilitaire d'espace utilisateur pour tester le sous-système mémoire pour détecter les défauts. Il est portable et devrait compiler et travailler sur tout système de type Unix 32- ou 64-bit. (Oui, même bizarre, Unices propriétaires, et même Mac OS X.) Pour les développeurs de systèmes embarqués, memtester peut être dit de tester la mémoire en commençant à une adresse physique particulière comme de la version 4.1.0 de memtester.

##### 4.1.2.2 Utilisation {#4122-usage}

```text
memtester [-p physaddrbase [-d device]] <mem>[B|K|M|G] [loops]
```

Éléments de test détaillés dans la boucle:

```text
Stuck Address
Random Value
Compare XOR
Compare SUB
Compare MUL
Compare DIV
Compare OR
Compare AND
Sequential Increment
Solid Bits
Block Sequential
Checkerboard
Bit Spread
Bit Flip
Walking Ones
Walking Zeroes
8-bit Writes
16-bit Writes
```

### 4.2 Essai de puces {#42-rockchip-test}

Le chemin de sortie du journal pour les tests de stress de Rockchip est /userdata/rockchip-test, alors veuillez vous assurer que le répertoire a lu et écrit les permissions avant de tester. Un registre de port série complet est utile pour une meilleure analyse et la localisation des problèmes. Par conséquent, lors des essais, le produit doit être connecté à un port série et la machine hôte de port série devrait avoir la capacité d'enregistrer tous les journaux.

#### 4.2.1 Activement de la configuration {#421-configuration-enablement}

Dans le buildroot, pour permettre le paquet d'essai Rockchip, les configurations suivantes doivent être activées:

```text
#  - stress test on cpu and memory
BR2_PACKAGE_STRESSAPPTEST=y
#  - memtest used to testing the memory subsystem for faults
BR2_PACKAGE_MEMTESTER=y
#  - audio, reboot, bluetooth, ddr, dvfs, flash, suspend/resume, wifi
BR2_PACKAGE_ROCKCHIP_TEST=y
```

#### 4.2.2 Liste d ' essais {#422-test-list}

La liste des essais de résistance actuellement pris en charge est la suivante:

```text
# bash /rockchip-test/rockchip_test.sh
"******************************************************"
"***                                                ***"
"***          *****************************         ***"
"***          *     ROCKCHIP TEST TOOLS    *         ***"
"***          *  V2.0 updated on 20220928  *         ***"
"***          *****************************         ***"
"***                                                ***"
"*****************************************************"

"*****************************************************"
"ddr test:              1 (ddr stress test)"
"cpu test:              2 (cpu stress test)"
"gpu test:              3 (gpu stress test)"
"npu test:              4 (npu stress test)"
"suspend_resume test:   5 (suspend resume test)"
"reboot test:           6 (auto reboot test)"
"power lost test:       7 (power lost test)"
"flash stress test:     8 (flash stress test)"
"recovery test:         9 (recovery wipe all test)"
"audio test:           10 (audio test)"
"camera test:          11 (camera test)"
"video test:           12 (video test)"
"bluetooth test:       13 (bluetooth on off test)"
"wifi test:            14 (wifi on off test)"
"chromium test:        15 (chromium with video test)"
"*****************************************************"
```

#### 4.2.3 Échelle d ' essai {#423-testing-scale}

Il est recommandé que chaque projet d'essai soit déployé pour 10 unités * 24 heures ou plus, avec des ajustements effectués en fonction du degré de stabilité requis par le projet.

#### 4.2.4 Méthodes d'essai {#424-testing-methods}

Voici un exemple des méthodes d'essai pour chaque unité de l'essai de résistance au DDR utilisant le memtester. Les tests unitaires peuvent être exécutés à partir du script rockchip_test ou en exécutant directement le script correspondant.

##### 4.2.4.1 Essai de puces {#4241-rockchip-test}

```text
bash rockchip-test/rockchip_test.sh
```

Saisissez le numéro 1 correspondant pour l ' essai de DDR dans la liste des essais de contrainte d ' entrée

```text
"*****************************************************"
"***                                               ***"
"***            DDR TEST                           ***"
"***                                               ***"
"*****************************************************"
"*****************************************************"
"memtester:                                      1"
"stressapptest:                                  2"
"stressapptest + memtester:                      3"
"ddr auto scaling:                               4"
"stressapptest + memtester + ddr auto scaling:   5"
"*****************************************************"
```

Ensuite, entrez le numéro 1 correspondant au memtre de l'élément d'essai pour commencer l'essai.

##### 4.2.4.2 Exécuter directement {#4242-execute-directly}

```text
bash /rockchip-test/ddr/memtester_test.sh
```

#### 4.2.5 Détails de l ' essai {#425-test-details}

##### 4.2.5.1 Essais de DDR {#4251-ddr-testing}

Les essais de résistance au DDR sont fondés sur les cinq scénarios suivants :

```text
"memtester:                                      1"
"stressapptest:                                  2"
"stressapptest + memtester:                      3"
"DDR auto scaling:                               4"
"stressapptest + memtester + DDR auto scaling:   5"
```

Si le produit ne supporte pas l'échelle de fréquence, vous pouvez choisir l'option 3, qui est d'utiliser l'échelle stressapptest + memtester pour tester. Si le produit supporte l'échelle de fréquence, vous pouvez choisir l'option 5, qui est d'utiliser le scénario stressapptest + memtester + DDR automatique de variation de fréquence pour les tests. Le test de contrainte CPU se compose du script d'entrée ddr_test.sh et des trois scripts suivants :

```text
/rockchip-test/ddr/ddr_freq_scaling.sh
/rockchip-test/ddr/memtester_test.sh
/rockchip-test/ddr/stressapptest_test.sh
```

###### 4.2.5.1.1 Élargissement de la fréquence des DDR {#42511-ddr-frequency-scaling}

Sans arguments, le script d'échelle de fréquence DDR change automatiquement la fréquence.

```text
bash /rockchip-test/ddr/ddr_freq_scaling.sh
cnt: 0, ddr freq: success change to 528000000 Hz
..
cnt:100, ddr freq: success change to 324000000 Hz
```

Lorsque le script est exécuté avec un argument de fréquence qui se trouve dans les fréquences supportées, il sera gradué à la fréquence correspondante.

```text
bash /rockchip-test/ddr/ddr_freq_scaling.sh 528000000
ddr freq: success change to 528000000 Hz
```

Si le script est exécuté avec un argument de fréquence qui n'est pas dans les fréquences prises en charge, il imprimera les fréquences disponibles et la fréquence courante.

```text
bash /rockchip-test/ddr/ddr_freq_scaling.sh 1
ddr freq: 1 is not in available frequencies: 324000000 528000000
ddr freq: now 528000000 Hz
```

Arrêter l'essai

```text
killall bash
```

###### 4.2.5.1.2 stressapptest_test {#42512-stressapptest_test}

Par défaut, stressapptest utilise la moitié de la mémoire disponible et s'arrête après 24 heures. Arrête l'essai:

```text
killall stressapptest
```

###### 4.2.5.1.3 memtester_test {#42513-memtester_test}

Par défaut, le memtester utilise la moitié de la mémoire disponible. Arrête l'essai:

```text
killall memtester
```

Remarque : Memtester n'arrêtera pas automatiquement le test en cas d'erreur; il est nécessaire de surveiller le journal du processus d'exécution du programme.

##### 4.2.5.2 Essais de l ' UC {#4252-cpu-testing}

Les essais de résistance du processeur supportent les trois scénarios suivants :

```text
"stressapptest test:                               1"
"cpu auto scaling:                                 2"
"stressapptest + cpu auto scaling:                 3"
```

Si le produit ne supporte pas la variation de fréquence, vous pouvez choisir l'option 2, qui est d'utiliser le scénario d'essai de stress. Si le produit supporte la variation de fréquence, vous pouvez choisir l'option 3, qui est d'utiliser l'application de contrainte combinée avec l'échelle automatique de fréquence CPU pour les tests. Le test de contrainte CPU se compose des scripts d'entrée cpu_test.sh et cpu_freq_scaling.sh .

###### 4.2.5.2.1 Écaillage de fréquence du processeur {#42521-cpu-frequency-scaling}

Sans arguments, le script change automatiquement de fréquence.

```text
bash /rockchip-test/cpu/cpu_freq_scaling.sh
cnt: 0, cpu freq policy:0 success change to 816000 KHz
...
cnt: 100, cpu freq policy:0 success change to 1104000 KHz
```

Si le script est exécuté avec un argument de fréquence qui se trouve dans les fréquences supportées, il sera à l'échelle de la fréquence correspondante.

```text
bash /rockchip-test/cpu/cpu_freq_scaling.sh 1104000
cpu freq policy:0 success change to 1104000 KHz
```

Si le script est exécuté avec un argument de fréquence qui n'est pas dans les fréquences supportées, il affichera les points de fréquence supportés ainsi que la fréquence courante.

```text
bash /rockchip-test/cpu/cpu_freq_scaling.sh 1
cpu freq: 1 is not in available frequencies: 600000 816000 1008000 1104000 1416000
cpu freq: now 1104000 Hz
```

Arrête l'essai:

```text
killall bash
```

##### 4.2.5.3 Essais éclair {#4253-flash-testing}

Générer 7 fichiers de données sources aléatoires dans 5MB en $test_dir/src_test_data , les copier dans les cinq sous-répertoires de $test_dir/des_test_data , et comparer les valeurs md5 en boucle pendant 200 fois.

##### 4.2.5.4 Essai de veille en attente&amp; {#4254-standbywake-up-test}

Pour permettre la veille automatique&amp;wake-up, il faut la présence d'un CCF (réalité) dans le système, qui doit fonctionner correctement. Par défaut, le système exécutera le processus de veille&amp;wake-up 10 000 fois avant la sortie, chaque période de réveil étant un nombre aléatoire entre 3 et 6 secondes.

##### 4.2.5.5 Essai de redémarrage {#4255-reboot-testing}

Le comportement par défaut est d'arrêter les tests après 10 000 rappels, le système s'arrêtant automatiquement 8 secondes après chaque démarrage. Arrêt des essais à l'avance

```text
echo off > /userdata/rockchip_test/reboot_cnt
```

Si le système a activé CONFIG_PSTORE_RAM, le script vérifiera les journaux de pannes ou d'autres anomalies lors du processus d'arrêt après chaque démarrage, et arrêtera automatiquement le test si l'un d'entre eux est trouvé.

##### 4.2.5.6 Essais GPU {#4256-gpu-testing}

Le test de contrainte GPU est basé sur glmark-es2, en utilisant le script test_stress_glmark2.sh, qui exécute principalement glmark- es2 avec le paramètre run-forever. glmark-es2 est un point de référence pour OpenGL ES 2.0. Il utilise uniquement le sous-ensemble de l'API OpenGL 2.0 compatible avec OpenGL ES 2.0.

##### 4.2.5.7 Essais de la caméra {#4257-camera-testing}

Les essais de résistance à la caméra peuvent être effectués selon l'une des deux méthodes suivantes:

1. camera_stresstest_rkisp_demo.sh Assurez-vous que la configuration de buildroot est activée :

```text
BR2_PACKAGE_CAMERA_ENGINE_RKAIQ_RKISP_DEMO=y
```

L'utilisation de rkisp_demo ne nécessite pas la configuration du pipeline ISP via media-ctl . Cette méthode n'effectue pas de tests de contrainte sur la caméra USB. Le processus de test implique une boucle qui capture les données de la caméra de l'interface CIF ISP pour 100 images chacune, mais ne vérifie pas la taille du fichier.

2. camera_stresstest_v4l2.sh Assurez-vous que la configuration de buildroot est activée :

```text
BR2_PACKAGE_LIBV4L_UTILS=y
```

L'utilisation de v4l2-ctl peut nécessiter la configuration du pipeline ISP via media-ctl . Cette méthode effectue des tests de contrainte sur la caméra USB. Le processus de test capture les données de la caméra depuis l'interface USB ISP CIF dans une boucle à une résolution de 640x480 pour 5 images chacune et vérifie la taille du fichier. Choisissez l'une des méthodes ci-dessus en fonction du scénario d'application réel.

##### 4.2.5.8 Essais vidéo {#4258-video-testing}

Le test de stress vidéo implique la lecture continue de fichiers vidéo situés dans le répertoire /mnt/udisk/videos ou /userdata/videos. Avant de tester, placez le fichier vidéo à tester dans l'un des répertoires mentionnés ci-dessus. Le répertoire /userdata/videos est d'abord coché. Si aucun des deux répertoires n'existe, le test va déclencher un message et sortir.

##### 4.2.5.9 Essais de la technologie par Wi-Fi BT {#4259-wi-fi-bt-testing}

Les tests Wi-Fi BT impliquent des tests automatiques et hors tension.

### 4.3 Essais de scénarios de l'utilisateur {#43-user-scenario-testing}

En plus des essais unitaires susmentionnés pour la fonctionnalité du système, nous pouvons aussi simuler des scénarios réalistes pour effectuer des essais de résistance, en complément des essais de stabilité du système. Par exemple, pour la forme de produit d'un stylo dictionnaire, un scénario utilisateur typique pourrait être:

Puissance sur → scanner et reconnaître → lire la traduction → laisser le silence jusqu'à ce que le deuxième niveau de veille → se réveiller et utiliser à nouveau, avec des toggles Wi-Fi/BT aléatoires.

Nous pouvons utiliser les commandes du script de base mentionné ci-dessus pour construire ce scénario réaliste:

Puissance sur la boucle → (v4l2 capture → lecture de lecture → pm-suspend → RTC sake), avec des bascules Wi-Fi/BT aléatoires pendant que vous êtes éveillé.

## 5. À faire {#5-to-do}

### 5.1 Ajout de méthodes communes d'analyse des problèmes {#51-adding-common-problem-analysis-methods}

### 5.2 Ajout de NPU, récupération, audio, navigateur, instructions de test d'alimentation {#52-adding-npu-recovery-audio-browser-power-off-test-instructions}

## Différences de source, défauts de source et limites d'exécution {#source-differences-source-defects-and-execution-limits}

- Les deux sources sont V2.0.2 : chinois 20 pages, anglais 14. L'anglais ajoute uniquement la recherche de fichiers au 1.1.9, changeant les sous-sections mémoire/disque par une. Son cap df -h dit mal l'utilisation de la mémoire; chinois dit correctement l'espace disque.
- Les deux séquences de scénarios de la page 14 en anglais débordent la mise en page et sont absentes du texte extrait. Ils sont restaurés à partir de la page 20 de la Chine et traités comme prose, pas comme code. Le chapitre 5 est une source TODO, non complétée instructions pour NPU, récupération, audio, navigateur ou tests de perte de puissance.
- Enregistrement écrit /tmp/isp.yuv mais lecture tire /tmp/cif.yuv: réconcilier les noms de fichiers avant utilisation. Les imprimés –d dans arecord et –h dans libre requirement ASCII -d et -h; -or , n'est pas un opérateur de shell. La liste des conteneurs wmv/mp3 et aplay musicdemo.wmv sont des exemples sources, pas des garanties de support format.
- Le texte chinois et la sortie xrandr réelle identifient HDMI-1 et DSI-1; la prose anglaise dit incorrectement DP-1. Anglais xrandr et aplay-Dplughw exemples omettre les espaces. Chinese fournit su linaro -c "DISPLAY=:0 xrandr --output HDMI-1 --about DSI-1" et aplay -Dplughw:0,0 /dev/urandom (utiliser la carte 1 ou 2 selon le cas). --prefered/-off ne sont pas des options de position et ne peuvent pas être substitués mécaniquement.
- Le paragraphe DDR dit incorrectement le stress du CPU. Le menu CPU map 1=stressapptest, 2=cpu auto scale, 3=combiné, mais les deux versions prose recommandent 2 sans scale de fréquence. Vérifiez le menu de script réel. Les exemples de processeurs utilisent généralement KHz, tandis que la sortie finale de fréquence invalide indique Hz; DDR utilise Hz. Ne pas confler les unités.
- stressapptest -W et -F par défaut à false; chinois fausse translate false as -wrong. . La table des paramètres clarifie la valeur par défaut désactivée. /userdata/rockchip-test logs et /userdata/rockchip_test/reboot_cnt utilisent différents séparateurs: vérifiez les scripts réels. Les commentaires originaux, les sorties diagnostiques, les SSID et les mots de passe ne sont que des exemples sources; aucun n'a été exécuté ou utilisé.

{% endraw %}
