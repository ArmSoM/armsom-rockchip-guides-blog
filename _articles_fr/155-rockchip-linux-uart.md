---
title: 'Rockchip Linux UART: Ports série, console, DMA et contrôle de débit'
description: 'Rockchip Linux UART: Ports série, console, DMA et contrôle de débit'
excerpt: 'Rockchip Linux UART: Ports série, console, DMA et contrôle de débit'
translation_key: 155-rockchip-linux-uart
slug: 155-rockchip-linux-uart
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- UART
- Linux
- DMA
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux UART: Ports série, console, DMA et contrôle de débit

Entièrement recoupé avec le chinois V1.5.0 et l'anglais V1.5.1. La révision anglaise ne modifie que l'ID du document; la comparaison n'a trouvé aucun autre chapitre technique ou paramètre de commande. Les différences de version sont enregistrées sans inventer d'additions. Portée technique : les plates-formes Linux 3.10, 4.4 et suivantes, y compris des exemples 4.19/RK3568.

Référence de la plate-forme ArmSoM uniquement : vérifier la carte SoC, SDK/BSP, pilote noyau, DTS pin mux, niveaux de tension et circuit externe. Le soutien universel de la carte n'est pas réclamé. Aucun chiffre technique autonome ne se trouve dans la source; tous les codes, journaux et configurations restent des textes copiables. Les descriptions des tests sources ne sont pas des mesures ArmSoM. Aucun registre, flashing ou autre commande matérielle n'a été exécuté.

> L'accès direct à l'enregistrement, les changements d'horloge ou la désactivation de la console peuvent briser la communication, supprimer l'accès de débogage ou empêcher le démarrage. Vérifier contre la puce exacte TRM/BSP; ne pas réutiliser les adresses RK3568 sur d'autres puces.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau de puces de roche](https://github.com/rockchip-linux/kernel)

## 1. Caractéristiques {#1-features}

Rockchip UART (Universal Asynchrone Receiver/Transmetteur) est basé sur la norme de port série 16550A. Le module complet prend en charge les fonctions suivantes : Prise en charge 5, 6, 7, 8 bits de données. Soutien 1, 1,5, 2 bits stop bits. Supportez un contrôle impair et même, le contrôle de marque et l'espace ne sont pas pris en charge. Soutien recevant des FIFO et envoyant des FIFO, généralement 32 octets ou 64 octets. Supporte jusqu'à 4M baud rate, le support réel de baud rate nécessite la coopération de la stratégie de division de fréquence de puces horloge. Support interrompre le mode de transfert et le mode de transfert DMA. Support matériel automatique de contrôle de débit, RTS+CTS. Notez que les fonctionnalités supportées par l'UART dans la puce réelle sont soumises à la description dans le chapitre UART du manuel de puces, et certaines fonctionnalités UART seront adaptées de façon appropriée.

## 2. Comme un port série normal {#2-as-a-normal-serial-port}

### 2.1 Emplacement du pilote {#21-driver-path}

Dans le noyau Linux 3.10, les fichiers pilotes suivants sont utilisés:

```text
drivers/tty/serial/rk_serial.c
```

Dans le noyau Linux 4.4 et le noyau Linux 4.19, le pilote universel de port série 8250 est utilisé. Les fichiers principaux du pilote sont les suivants:

```text
drivers/tty/serial/8250/8250_core.c     # 8250串口驱动核心
drivers/tty/serial/8250/8250_dw.c       # Synopsis DesignWare 8250串口驱动
drivers/tty/serial/8250/8250_dma.c      # 8250串口DMA驱动
drivers/tty/serial/8250/8250_port.c     # 8250串口端口操作
drivers/tty/serial/8250/8250_early.c    # 8250串口early console驱动
```

### Configuration de menuconfig 2.2 {#22-menuconfig-configuration}

Dans différentes versions du noyau Linux, la configuration de menuconfig liée à UART se trouve dans les options de chemin suivantes. La description des options est très détaillée et ne sera pas étendue ici:

```text
Device Drivers  --->
    Character devices  --->
        Serial drivers  --->
```

Il est recommandé d'utiliser la configuration par défaut UART fournie dans Rockchip SDK.

### 2.3 configuration des dts {#23-dts-configuration}

Dans différentes versions du noyau Linux, la configuration UART DTS suit ce modèle typique. L'exemple utilise RK3568 avec le noyau Linux 4.19 dans rk3568.dtsi:

```text
uart1: serial@fe650000 {
    compatible = "rockchip,rk3568-uart", "snps,dw-apb-uart";
    reg = <0x0 0xfe650000 0x0 0x100>;
    interrupts = <GIC_SPI 117 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&cru SCLK_UART1>, <&cru PCLK_UART1>;
    clock-names = "baudclk", "apb_pclk";
    reg-shift = <2>;
    reg-io-width = <4>;
    dmas = <&dmac0 2>, <&dmac0 3>;
    dma-names = "tx", "rx";
    pinctrl-names = "default";
    pinctrl-0 = <&uart1m0_xfer>;
    status = "disabled";
};
```

Seuls les paramètres suivants de la configuration de la carte de niveau dts de UART peuvent être modifiés : dma-names : "tx" Activer tx dma "rx" Activer rx dma "!tx" Désactiver tx dma "!rx" Désactiver rx dma pinctrl-0 : &uart1m0_xfer Configurer tx et rx pins en tant que groupe iomux 0 &uart1m1_xfer Configurer tx et Les pins rx comme iomux groupe 1 &uart1m0_ctsn et &uart1m0_rtsn Configurent le matériel automatique de contrôle de flux cts et les pins rts comme iomux groupe 0 &uart1m1_ctsn et &uart1m1_rtsn Configurez le matériel automatique de contrôle de flux cts et pins rts comme iomux groupe 1 statut: "okay" Activer "disabled" Désactiver Par exemple, allumez RK3568 UART1, allumez dma, configurez les tx, rx, cts, rts iomux de UART1 avec le contrôle de flux automatique matériel activé en groupe0, la configuration dans le niveau de la carte dts est comme suit:

```text
&uart1 {
    dma-names = "tx", "rx";
    pinctrl-names = "default";
    pinctrl-0 = <&uart1m0_xfer &uart1m0_ctsn &uart1m0_rtsn>;
    status = "okay";
};
```

Il convient de noter que le fonctionnement du contrôle de débit automatique matériel dans le paramètre pinctrl-0 n'est que la configuration des pins rts et cts iomux. Le fonctionnement réel de la commande automatique du débit matériel est dans le pilote UART. Si vous n'avez pas besoin d'utiliser le contrôle de flux automatique matériel, la configuration de rts et cts pins iomux peut être supprimée.

### 2.4 Configuration du taux de baudrage {#24-baud-rate-configuration}

Taux de baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-baud-bow-baw-bow-bow-bow-bow-bow-bow-bow-bow-bow-bow-bowd-bowdowd'w-bow/c-bow-bow-bow-bow/co/f-bow/co-bow-bow-bow-bow-bow-bow-bow-bow-bowd-bow-bow-bow-bow-c/co-c/co-c/co-c/co-c/co-c/co-c/co-c/co-c/co-c/co-c/co-c/co-c/co/co/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/f/ Lorsque la source de l'horloge de travail est directement fournie par l'oscillateur cristal 24M, l'UART utilisera le coefficient de fréquence interne pour obtenir la vitesse de baud. Lorsque la source de l'horloge de travail est fournie par le module CRU via la division de fréquence PLL, le taux de baud UART est généralement de 1/16 de la source de l'horloge de travail. La vitesse baud que UART permet en fait de configurer et la stabilité de la transmission des données sous ce taux baud sont principalement déterminées par la stratégie de division de l'horloge de travail UART dans le logiciel. Actuellement, le pilote UART obtiendra automatiquement la fréquence requise d'horloge de travail selon la fréquence de baud. La fréquence de l'horloge de travail UART peut être interrogée par la commande suivante:

```text
cat /sys/kernel/debug/clk/clk_summary | grep uart
```

Rockchip UART assure un support stable pour les taux de baud communes tels que 115200, 460800, 921600, 1500000, 3000000, 4000000, etc. Pour certains tarifs spéciaux, il peut être nécessaire de modifier la stratégie de division de fréquence de l'horloge de travail pour la soutenir.

### 2.5 Utiliser le DMA {#25-use-dma}

UART utilise le mode de transfert DMA pour produire un effet plus évident de réduction de la charge sur le processeur seulement lorsque la quantité de données est importante. Dans des circonstances normales, par rapport au mode de transfert interrompu, UART utilisant le mode de transfert DMA n'augmente pas nécessairement la vitesse de transmission des données. D'une part, les performances du processeur sont très élevées maintenant, et le goulot d'étranglement de la transmission se trouve dans les périphériques. D'autre part, le démarrage du DMA doit consommer des ressources supplémentaires et, comme les données UART ont la caractéristique d'une longueur incertaine, il réduira l'efficacité de transmission du DMA. Il est donc recommandé d'utiliser le mode de transmission par défaut d'interruption en général, et les impressions suivantes seront faites:

```text
failed to request DMA, use interrupt mode
```

Dans les scénarios où les ressources des canaux DMA sont serrées, vous pouvez envisager d'éteindre la transmission DMA TX, et les impressions suivantes apparaîtront :

```text
got rx dma channels only
```

### 2.6 Utiliser le matériel automatique de contrôle du débit {#26-use-hardware-automatic-flow-control}

Lorsque l'UART utilise un contrôle de flux automatique matériel, vous devez vous assurer que le pilote UART permet la fonction de contrôle de flux automatique matériel, et l'iomux des broches de contrôle de flux cts et rts a été commuté dans les dts. Il est recommandé d'utiliser le contrôle automatique du débit matériel dans des scénarios à débit élevé (1,5 M et plus) et de gros volumes de données, c'est-à-dire utiliser l'UART à quatre fils.

### 2.7 Utiliser le port série pour réveiller le système {#27-use-serial-port-to-wake-up-the-system}

La fonction de réveil du port série est de garder le port série ouvert lorsque le système est en veille, et de régler l'interruption du port série comme source de réveil. Lors de l'utilisation, vous devez ajouter les paramètres suivants dans dts:

```text
&uart1 {
    wakeup-source;
};
```

Notez que le système de réveil de port série doit modifier le firmware de confiance en même temps, veuillez contacter Rockchip pour le support.

### 2.8 Enregistrement des appareils {#28-device-registration}

Après avoir activé UART en dts, vous pouvez voir l'impression correspondante suivante dans le journal de démarrage du système, indiquant que l'appareil est enregistré normalement :

```text
fe650000.serial: ttyS1 at MMIO 0xfe650000 (irq = 67, base_baud = 1500000) is a
16550A
```

Les périphériques série ordinaires numéroteront les ports série en fonction de l'alias en dts et les enregistreront comme périphériques ttySx. Les alias en dts sont les suivants:

```text
aliases {
    serial0 = &uart0;
    serial1 = &uart1;
    serial2 = &uart2;
    serial3 = &uart3;
    ......
```

Si vous devez enregistrer uart3 sous la forme de ttyS1, vous pouvez apporter les modifications suivantes :

```text
aliases {
    serial0 = &uart0;
    serial1 = &uart3;
    serial2 = &uart2;
    serial3 = &uart1;
    ......
```

## 3. Comme une console {#3-as-a-console}

### 3.1 Emplacement du pilote {#31-driver-path}

Rockchip UART est utilisé comme console et utilise le processus fiq_debugger. Rockchip SDK configure généralement uart2 comme un périphérique ttyFIQ0. Utilisez les fichiers de pilotes suivants:

```text
drivers/staging/android/fiq_debugger/fiq_debugger.c # 驱动文件
drivers/soc/rockchip/rk_fiq_debugger.c              # kernel 4.4及之后的平台实现
arch/arm/mach-rockchip/rk_fiq_debugger.c            # kernel 3.10平台实现
```

### 3.2 Configuration de menuconfig {#32-menuconfig-configuration}

Dans différentes versions du noyau Linux, la configuration menuconfig liée à fiq_debugger se trouve dans les options de chemin suivantes:

```text
Device Drivers  --->
    [*] Staging drivers  --->
        Android  --->
```

Il est recommandé d'utiliser la configuration par défaut de Rockchip SDK.

### 3.3 configuration des dts {#33-dts-configuration}

En prenant le noyau Linux 4.19 RK3568 comme exemple, la configuration du noeud fiq_debugger dans dts est la suivante. Comme fiq_debugger et les ports série ordinaires sont mutuellement exclusifs, le nœud de port série ordinaire correspondant uart doit être désactivé après l'activation du noeud fiq_debugger.

```text
chosen: chosen {
    bootargs = "earlycon=uart8250,mmio32,0xfe660000 console=ttyFIQ0";
};

fiq-debugger {
    compatible = "rockchip,fiq-debugger";
    rockchip,serial-id = <2>;
    rockchip,wake-irq = <0>;
    /* If enable uart uses irq instead of fiq */
    rockchip,irq-mode-enable = <1>;
    rockchip,baudrate = <1500000>;  /* Only 115200 and 1500000 */
    interrupts = <GIC_SPI 252 IRQ_TYPE_LEVEL_LOW>;
    pinctrl-names = "default";
    pinctrl-0 = <&uart2m0_xfer>;
    status = "okay";
};

&uart2 {
    status = "disabled";
};
```

Plusieurs paramètres sont décrits ci-dessous : rockchip, serial-id : numéro UART utilisé. Modifier l'id série en un autre UART, le périphérique fiq_debugger sera également enregistré comme un périphérique ttyFIQ0. rockchip,irq-mode-enable: Configurer à 1 pour utiliser irq interruption, et à 0 pour utiliser fiq interruption. interrompre: interromps auxiliaires configurés, il suffit de garder la valeur par défaut.

### 3.4 Configuration parameter.txt {#34-parametertxt-configuration}

Si vous utilisez les noyaux Linux 3.10 et 4.4, vous devez vous assurer qu'il y a les commandes spécifiques suivantes pour la console dans le fichier parameter.txt :

```text
CMDLINE: console=ttyFIQ0 androidboot.console=ttyFIQ0
```

## 4. Débogueur {#4-driver-debugging}

Rockchip UART debugging fournit un programme de test ts_uart.uart, deux fichiers de test send_0x55 et send_00_ff, qui peuvent être obtenus auprès de Rockchip FAE. Placez le programme de test dans un chemin exécutable sur la carte de développement à travers l'outil adb. Placez par exemple les éléments suivants dans le chemin de données :

```text
adb root
adb remount
adb push ts_uart.uart /data
adb push send_0x55 /data
adb push send_00_ff /data
```

Modifier les autorisations du programme d'essai sur le tableau de développement:

```text
su
chmod +x /data/ts_uart.uart
```

Utilisez la commande suivante pour obtenir de l'aide sur le programme :

```text
console:/ # ./data/ts_uart.uart

 Use the following format to run the HS-UART TEST PROGRAM
 ts_uart v1.1
 For sending data:
 ./ts_uart <tx_rx(s/r)> <file_name> <baudrate> <flow_control(0/1)> <max_delay(0-
100)> <random_size(0/1)>
 tx_rx : send data from file (s) or receive data (r) to put in file
 file_name : file name to send data from or place data in
 baudrate : baud rate used for TX/RX
 flow_control : enables (1) or disables (0) Hardware flow control using RTS/CTS
lines
 max_delay : defines delay in seconds between each data burst when sending.
Choose 0 for continuous stream.
 random_size : enables (1) or disables (0) random size data bursts when sending.
Choose 0 for max size.
 max_delay and random_size are useful for sleep/wakeup over UART testing. ONLY
meaningful when sending data
 Examples:
 Sending data (no delays)
 ts_uart s init.rc 1500000 0 0 0 /dev/ttyS0
 loop back mode:
 ts_uart m init.rc 1500000 0 0 0 /dev/ttyS0
 receive, data must be 0x55
 ts_uart r init.rc 1500000 0 0 0 /dev/ttyS0
```

### 4.1 Données d ' envoi des essais {#41-test-sending-data}

Les commandes envoyées dans le test sont les suivantes, send_0x55 et send_00_ff sont les fichiers à envoyer:

```text
./data/ts_uart.uart s ./data/send_0x55 1500000 0 0 0 /dev/ttyS1
./data/ts_uart.uart s ./data/send_00_ff 1500000 0 0 0 /dev/ttyS1
```

La transmission réussie peut être connectée au PC par l'intermédiaire de la carte USB à UART, et l'outil de débogage du port série sur le PC peut être utilisé pour vérifier.

### 4.2 Données de réception des essais {#42-test-receiving-data}

Les commandes reçues dans le test sont les suivantes, receive_0x55 est le fichier reçu:

```text
./data/ts_uart.uart r ./data/receive_0x55 1500000 0 0 0 /dev/ttyS1
```

Vous pouvez utiliser l'outil de débogage du port série côté PC pour envoyer des données. Le programme de test détecte automatiquement que U (0x55) est reçu correctement. Si d'autres caractères sont détectés, la valeur de code ASCII hexadécimale sera imprimée. Vous pouvez vérifier si la réception est correcte.

### 4.3 Essai de retour en boucle interne {#43-test-internal-loopback}

Les commandes loopback dans le test sont les suivantes:

```text
./data/ts_uart.uart m ./data/send_00_ff 1500000 0 0 0 /dev/ttyS1
```

Appuyez sur Ctrl+C pour arrêter le test, vous pouvez observer le log de fin comme suit. Comparer si les données envoyées et reçues sont cohérentes:

```text
Sending data from file to port...
send:1172, receive:1172 total:1172 # 收发数据一致,测试成功
send:3441, receive:3537 total:3441 # 收发数据不一致,测试失败
```

Si le test échoue, cela signifie qu'il y a un problème avec le port série actuel ou d'autres programmes utilisent le même port série en même temps. Vous pouvez utiliser la commande suivante pour vérifier que ces programmes ont ouvert le port série :

```text
lsof | grep ttyS1
```

### 4.4 Régulateur de débit d ' essai {#44-test-flow-control}

Pour tester le CTS, faites d'abord remonter manuellement le niveau de la broche CTS, puis utilisez les commandes suivantes pour envoyer les données :

```text
./data/ts_uart.uart s ./data/send_0x55 1500000 1 0 0 /dev/ttyS1
```

Lorsque le niveau CTS est tiré à haute vitesse, l'envoi de données est bloqué. Lorsque le niveau CTS est libéré à un niveau bas, les données bloquées sont envoyées. Pour tester le RTS, confirmez en mesurant si le niveau de la broche RTS peut être tiré de haut en bas normalement.

{% endraw %}
