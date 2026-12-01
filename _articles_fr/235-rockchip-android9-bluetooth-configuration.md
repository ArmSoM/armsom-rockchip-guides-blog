---
title: Configuration Bluetooth pour puces de roche Android 9.0
description: Configuration Bluetooth pour puces de roche Android 9.0 — V1.0.0
excerpt: Configuration Bluetooth pour puces de roche Android 9.0
translation_key: 235-rockchip-android9-bluetooth-configuration
slug: 235-rockchip-android9-bluetooth-configuration
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
- Bluetooth
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Configuration Bluetooth pour puces de roche Android 9.0

Configuration complète et dépannage du texte des pages techniques 4 à 7 de la source chinoise V1.0 de sept pages (2018-11-16). Son titre dit Android 9.0 mais son but paragraphe dit Android 8.1; les deux sont conservés comme des réclamations source historique, pas les garanties de compatibilité actuelle. Il n'existe qu'une source chinoise; aucun chiffre original anglais. L'organisme technique n'a pas d'images ou de tables; DTS et commandes sont modifiables. Couverture, révision, contenu et en-têtes/pieds répétés sont omis. Aucune commande, aucun changement de firmware ou test matériel n'a été effectué.

Audit : joint page-split BT DTS et la disposition enveloppe dans les chemins libbt et les propriétés snoop. Les 32k originaux, les GPIO, les ports, les propriétés et l'orthographe du code sont conservés. La source du DTS pinctrl a des brances/sémimolons incomplets; ceux-ci ne sont pas devinés. Vérifiez la source et le matériel réels avant l'utilisation. Les commandes de puissance sont uniquement pour les appareils autorisés. Snoop logs peut exposer les communications et les informations de l'appareil : restreindre l'accès, désactiver la log après le débogage et supprimer les logs inutiles.

<!-- source:cn p4 unit:0 -->

## 1 Objet {#1-purpose}

<!-- source:cn p4 unit:1 -->

Expliquez la compatibilité automatique BT sur Android 8.1 et les précautions associées. Firmware construit selon les instructions de compatibilité entièrement automatiques de ce document prend en charge les modules BT correspondants; une image firmware peut prendre en charge plusieurs modules BT.

<!-- source:cn p4 unit:2 -->

### 1.1 Considérations relatives aux amandes {#11-kernel-considerations}

<!-- source:cn p4 unit:3 -->

1. Configurez d'abord wifi_chip_type. Le système charge différentes bibliothèques libbt selon chip_type.

<!-- source:cn p4 unit:4 -->

```text
wireless-wlan {
compatible = "wlan-platdata";
wifi_chip_type ="ap6255"; //或者如”rtl8723ds”;
WIFI,host_wake_irq = <&gpio0 GPIO_D4 GPIO_ACTIVE_HIGH>;
status = "okay";
};
```

<!-- source:cn p4 unit:5 -->

2. BT DTS configuration

<!-- source:cn p4 unit:6 -->

```text
wireless-bluetooth {
compatible = "bluetooth-platdata";
clocks = <&rk808 1>;
clock-names = "ext_clock";
//wifi-bt-power-toggle;
uart_rts_gpios = <&gpio2 19 GPIO_ACTIVE_LOW>;
pinctrl-names = "default", "rts_gpio";
pinctrl-0 = <&uart0_rts>;
pinctrl-1 = <&uart0_gpios>;
//BT,power_gpio = <&gpio3 19 GPIO_ACTIVE_HIGH>;
BT,reset_gpio = <&gpio0 9 GPIO_ACTIVE_HIGH>;
BT,wake_gpio = <&gpio2 26 GPIO_ACTIVE_HIGH>;
BT,wake_host_irq = <&gpio0 4 GPIO_ACTIVE_HIGH>;
status = "okay";
};
&pinctrl {
wireless-bluetooth {
uart0_gpios: uart0-gpios {
rockchip,pins =
<2 19 RK_FUNC_GPIO &pcfg_pull_none>;
}
};
```

<!-- source:cn p5 unit:7 -->

La configuration BT DTS précédente définit principalement la commande de puissance, les interruptions et les autres broches de fonction. Modifier selon le schéma matériel actuel.

<!-- source:cn p5 unit:8 -->

3. Le pilote de contrôle de puissance BT est net/rfkill/rfkill-bt.c. Il crée /sys/class/rfkill/rfkill0/state.

<!-- source:cn p5 unit:9 -->

La première commande ci-dessous s'active manuellement sur le module Bluetooth ; la seconde l'éteint. Le système l'alimente automatiquement lorsque Bluetooth est activé.

<!-- source:cn p5 unit:10 -->

```text
echo 1 > /sys/class/rfkill/rfkill0/state
echo 0 > /sys/class/rfkill/rfkill0/state
```

<!-- source:cn p5 unit:11 -->

### 1.2 Considérations concernant Android {#12-android-considerations}

<!-- source:cn p5 unit:12 -->

#### 1. Libbits {#1-libbt}

<!-- source:cn p5 unit:13 -->

Libbt initialise la puce Bluetooth, y compris le chargement de son firmware. Différentes puces utilisent différentes implémentations libbt, généralement fournies par le fournisseur de puces. La source utilise principalement Broadcom et Realtek, avec du code dans le hardware/broadcom/libbt et du hardware/realtek/rtkbt/code/libbt-vendor respectivement. Libbt n'a normalement pas besoin de changement au-delà du port et du chemin du firmware du module Bluetooth. Broadcom et Realtek utilisent différents fichiers de configuration : hardware/broadcom/libbt/conf/rockchip/rksdk/bt_vendor.conf et hardware/realtek/rtkbt/code/vendor/etc/bluetooth/rtkbt.conf respectivement.

<!-- source:cn p6 unit:14 -->

#### 2. bluedroid {#2-bluedroid}

<!-- source:cn p6 unit:15 -->

La source Bluedroid est sous système/bt. À partir de Android 9.0, sa bibliothèque compilée est libbluetooth.so. Certaines macros configurables peuvent être placées dans device/rockchip/rk3368/bluetooth/bdroid_buildcfg.h.

<!-- source:cn p6 unit:16 -->

Modifier /system/etc/bt_stack.conf sur l'appareil pour modifier les niveaux de sortie du journal des composants Bluedroid.

<!-- source:cn p6 unit:17 -->

Définir "persist.bluetooth.btsnoopenable" pour contrôler la logarithme snoop. "persist.bluetooth.btsnooppath" change son chemin de sortie, qui par défaut est "/data/misc/bluetooth/logs/btsnoop_hci.log". "persist.bluetooth.btsnoopsize" définit la taille du fichier snoop log.

<!-- source:cn p6 unit:18 -->

#### 3. Essais PCBA BT {#3-pcba-bt-testing}

<!-- source:cn p6 unit:19 -->

Le code de test PCBA BT suppose que /dev/ttyS0 soit le port du module Bluetooth. Si un autre port est nécessaire, configurez-le dans /system/etc/bt_stack.conf.

<!-- source:cn p7 unit:20 -->

## 2 BT dépannage {#2-bt-troubleshooting}

<!-- source:cn p7 unit:21 -->

### 2.1 BT ne peut pas être activé {#21-bt-cannot-be-enabled}

<!-- source:cn p7 unit:22 -->

#### 1. Problèmes matériels {#1-hardware-problems}

<!-- source:cn p7 unit:23 -->

(1) Mesurer si BT est correct; (2) vérifier que l'horloge de 32k est fournie normalement; (3) vérifier la communication normale des données du port série.

<!-- source:cn p7 unit:24 -->

#### 2. Problèmes logiciels {#2-software-problems}

<!-- source:cn p7 unit:25 -->

(1) Confirmer que le port de communication BT-module/host-CPU est configuré correctement; (2) confirmer que le DTS du noyau correspond à la conception matérielle; (3) confirmer que le firmware correspond au module Bluetooth.

<!-- source:cn p7 unit:26 -->

3. La source indique que la pile Bluetooth après Android 8.0 nécessite BLE par défaut. Un module compatible BLE est donc nécessaire, sinon Bluetooth ne peut pas démarrer.

<!-- source:cn p7 unit:27 -->

### 2.2 Bégourdissements de la musique Bluetooth {#22-bluetooth-music-stutters}

<!-- source:cn p7 unit:28 -->

#### 1. Problèmes matériels {#1-hardware-problems-1}

<!-- source:cn p7 unit:29 -->

(1) Vérifier si la soudure correcte de l'antenne BT; (2) mesurer si la performance RF BT satisfait aux exigences.

<!-- source:cn p7 unit:30 -->

#### 2. Problèmes logiciels {#2-software-problems-1}

<!-- source:cn p7 unit:31 -->

Le bégaiement de musique est souvent causé par le matériel. La coexistence Wi-Fi/BT peut également en causer, donc d'abord assurez-vous que le pilote Wi-Fi est à jour. De nombreux modules de combo Wi-Fi/BT bas de gamme peuvent également causer des bégaiements de musique Bluetooth lors de la numérisation Wi-Fi ou BT.

{% endraw %}
