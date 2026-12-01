---
title: 'FAQ UART Rockchip: Taux de baud, broches, interruptions, DMA et diagnostics de démarrage'
description: 'FAQ UART Rockchip: Taux de baud, broches, interruptions, DMA et diagnostics de démarrage'
excerpt: 'FAQ UART Rockchip: Taux de baud, broches, interruptions, DMA et diagnostics de démarrage'
translation_key: 156-rockchip-uart-faq
slug: 156-rockchip-uart-faq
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

# FAQ UART Rockchip: Taux de baud, broches, interruptions, DMA et diagnostics de démarrage

Traduction complète des 13 chapitres de la version chinoise de V1.1.0. La source couvre les plateformes de Rockchip Linux, avec des exemples de registres du noyau 3.10, 4.4, 4.19 et RK3568. Aucun original anglais n'existe dans cette entrée; l'anglais, le russe et l'allemand sont des traductions complètes du chinois.

Référence de la plate-forme ArmSoM uniquement : vérifier la carte SoC, SDK/BSP, pilote noyau, DTS pin mux, niveaux de tension et circuit externe. Le soutien universel de la carte n'est pas réclamé. Aucun chiffre technique autonome ne se trouve dans la source; tous les codes, journaux et configurations restent des textes copiables. Les descriptions des tests sources ne sont pas des mesures ArmSoM. Aucun registre, flashing ou autre commande matérielle n'a été exécuté.

> L'accès direct à l'enregistrement, les changements d'horloge ou la désactivation de la console peuvent briser la communication, supprimer l'accès de débogage ou empêcher le démarrage. Vérifier contre la puce exacte TRM/BSP; ne pas réutiliser les adresses RK3568 sur d'autres puces. La source utilise 115200 comme limite cristalline/PLL dans 2.1 mais 1,5M dans 2.2.3; cette incohérence reste non résolue et n'est pas une règle universelle de conduite. L'instruction source sur le support RS232 ne signifie pas que les broches SoC tolèrent les tensions RS232; vérifier les niveaux physiques et les émetteurs.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau de puces de roche](https://github.com/rockchip-linux/kernel)

## 1. Utilisation {#1-usage}

### 1.1 Documents connexes {#11-related-documents}

Avant d'utiliser cette FAQ, lisez Rockchip_Developer_Guide_UART_CN (développement UART Linux Kernel Rockchip) et le chapitre UART de Rockchip_Developer_Guide_UBoot_Nextdev_CN (développement U-Boot UART Rockchip) pour comprendre les fonctionnalités, l'utilisation et le débogage de l'UART. Le même symptôme peut nécessiter différentes solutions selon l'application et la plate-forme matériel/logiciel. La source indique que la transmission et la réception UART de base dans les SDK Rockchip ont été testées. Pour un SDK plus ancien, obtenir la source actuelle du SDK et comparer les pilotes UART. Contactez la FAE par l'intermédiaire de Rockchip Redmine si vous avez besoin d'aide.

### 1.2 Registres de démarrage {#12-boot-logs}

Les messages caractéristiques à chaque étape de démarrage identifient l'endroit où se produit un problème UART, permettant un diagnostic ciblé. Après l'alimentation ou la remise à zéro d'une carte de développement Rockchip, les journaux RK356x typiques et les messages notables sont montrés ci-dessous.

```text
DDR Version <version information>        # DDR阶段(TPL阶段)打印
...
U-Boot SPL board init                    # Miniloader阶段(SPL阶段)打印
U-Boot SPL <version information>
...
INFO:    Preloader serial: 2             # Trust阶段(BL31阶段)打印
NOTICE:  BL31: <version information>
NOTICE:  BL31: Built : <version information>
...
I/TC: Rockchip release version: 1.0      # OP-TEE阶段(BL32阶段)打印
I/TC: OP-TEE version: <version information>
...
U-Boot <version information>             # U-Boot阶段打印
Model: Rockchip RK3568 Evaluation Board
PreSerial: 2, raw, 0xfe660000
DRAM:  2 GiB
Sysmem: init
...
Starting kernel ...
[    0.000000] Booting Linux             # Linux Kernel earlycon打印
[    0.000000] Linux version <version information>
[    0.000000] Machine model: Rockchip RK3568 EVB2 LP4X V10 Board
[    0.000000] earlycon: uart8250 at MMIO32 0x00000000fe660000
[    0.000000] bootconsole [uart8250] enabled
...
[    0.193783] console [ttyFIQ0] enabled # 切换到fiq_debugger打印
[    0.194484] bootconsole [uart8250] disabled
...
[    0.411356] Serial: 8250/16550 driver # 普通UART初始化
[    0.412586] fe650000.serial: ttyS1 at MMIO 0xfe650000 (irq = 67, base_baud = 1500000) is a 16550A
[    0.413461] fe690000.serial: ttyS5 at MMIO 0xfe690000 (irq = 68, base_baud = 1500000) is a 16550A
```

### 1.3 La commande io {#13-the-io-command}

Les plateformes Rockchip incluent généralement la commande io pour lire et écrire directement le registre. Sa source est sous externe dans le SDK Android. Les éléments suivants utilisent RK3568 UART5_M0 pour démontrer des opérations de débogage communes. UART5 pclk doit être activé avant d'accéder à ses registres de contrôleur. Configurez les registres CRU appropriés en utilisant le TRM ou utilisez la commande suivante.

```text
echo 1 > /sys/kernel/debug/clk/pclk_uart5/clk_enable_count
```

Lire tous les registres du contrôleur UART5 :

```text
io -4 -l 0x100 0xFE690000
```

Activer l'écaille UART5 de façon à ce que UART5 puisse fonctionner normalement :

```text
cat /sys/kernel/debug/clk/clk_summary | grep uart5    # UART5相关时钟
cat /sys/kernel/debug/clk/sclk_uart5/clk_rate         # UART5工作时钟频率
echo 24000000 > /sys/kernel/debug/clk/sclk_uart5/clk_rate
cat /sys/kernel/debug/clk/sclk_uart5/clk_enable_count # UART5工作时钟状态
echo 1 > /sys/kernel/debug/clk/sclk_uart5/clk_enable_count
```

Vérifiez UART5_M0 IOMUX afin que les signaux atteignent les broches prévues. Consultez les registres du chapitre GRF de la MRT :

```text
io -4 0xFDC60310    # uart5_iomux_sel,选择iomux group 0 或 group 1
fdc60310:  00000000 # bit 0为0,说明UART5_M0配置正确
io -4 0xFDC60020    # gpio2a1_sel和gpio2a2_sel,rx和tx的GPIO function
fdc60020:  00001331 # bit 7:4和bit 11:8均为3,说明UART5_M0 RX和TX配置正确
```

Configurez les registres UART5 directement pour la transmission et la réception de base à 115200 baud:

```text
io -4 0xFE690088 0x00000007 # SRR寄存器,对UART和FIFO进行reset
io -4 0xFE690010 0x00000010 # MCR寄存器,将UART配置成loopback模式
io -4 0xFE69000C 0x00000080 # LCR寄存器,div_lat_access置1
io -4 0xFE690000 0x0000000D # DLL寄存器,配置波特率分频系数
io -4 0xFE690004 0x00000000 # DLH寄存器,配置波特率分频系数
io -4 0xFE69000C 0x00000003 # LCR寄存器,div_lat_access清0和配置UART协议参数
io -4 0xFE690010 0x00000000 # MCR寄存器,将UART配置成一般模式
io -4 0xFE690004 0x00000001 # IER寄存器,打开接收中断
io -4 0xFE690008 0x00000041 # FCR寄存器,打开FIFO,FIFO触发阈值配置为1/4
io -4 0xFE69009C            # SRT寄存器,读写RX FIFO触发阈值
io -4 0xFE6900A0            # STET寄存器,读写TX FIFO触发阈值
io -4 0xFE690000 0x00000055 # THR寄存器,发送“U”,0x55
io -4 0xFE690000            # RBR寄存器,上位机发送“U”,读取到0x55
```

Avant de configurer DLL et DLH, définissez LCR bit 7 (div_lat_access) à 1. Avant cela, mettez MCR bit 4 (loopback) à 1 pour placer UART en mode loopback. Sinon, une interférence externe sur RX pendant que DLL/DLH est configuré peut mettre UART dans l'état occupé, empêchant LCR bit 7 d'être nettoyé à 0 et causant une erreur.

### 1.4 Suppression d'autres sorties {#14-suppress-other-output}

Pendant le débogage, supprimer les autres sorties avec :

```text
su
echo 0 > /proc/sysrq-trigger
```

## 2. Taux de baud {#2-baud-rate}

L'opération à un taux de baudisme donné dépend principalement du diviseur interne UART et de la stratégie de division horloge-horloge CRU. Le diviseur interne est contrôlé par DLL/DLH. L'horloge de travail CRU est généralement appelée uart_sclk et doit avoir une relation 16:1 avec le taux de baud. Pour plus de précision, utilisez des tarifs courants tels que 115200, 460800, 921600, 1,5M, 3M ou 4M; Rockchip ne garantit pas des tarifs non standard. Voir include/uapi/asm-generic/termbits.h pour des taux standard supplémentaires dans le cadre. Rockchip UART IP prend en charge une exploitation stable jusqu'à 4M; des taux plus élevés ne sont pas garantis et nécessitent des modifications du cadre UART. Les uart_sclk moteur sign_off la contrainte est normalement 100MHz ; même les demandes spéciales ne doivent pas dépasser 6M baud. Si le SDK est ancien, contactez Rockchip pour mettre à jour les sources UART.

### 2.1 Division horloge {#21-clock-division}

Pour le noyau Linux 4.19, inspectez ces fichiers et fonctions du pilote :

```text
drivers/tty/serial/8250/8250_dw.c    # dw8250_set_termios
drivers/clk/clk-fractional-divider.c # clk_fd_set_rate
drivers/clk/rockchip/clk.c           # rockchip_fractional_approximation
```

dw8250_set_termios dans drivers/tty/serial/8250/8250_dw.c sélectionne le cristal 24M pour des vitesses allant jusqu'à 115200, et la PLL contrôlée par CRU au-dessus de 115200. Pour les tarifs spéciaux, la division CRU peut avoir une erreur importante; demander deux fois l'horloge peut aider: sclk_rate = baud_rate x 16 x 2. Pour réduire les jitters, le diviseur fractionnaire CRU a une contrainte de relation 20 fois. Comme UART a son propre diviseur interne, la suppression de cette limite peut encore répondre aux exigences générales en matière de signal. Voir CLK_FRAC_DIVIDER_NO_LIMIT dans rockchip_fractional_approximation dans drivers/clk/rockchip/clk.c. Certains SDK plus anciens ne disposent pas du patch; obtenir de Rockchip FAE.

### 2.2 Cas {#22-cases}

#### 2.2.1 Mesure de la baudrouille incorrecte {#221-incorrect-baud-measurement}

Utilisez toujours un oscilloscope pour mesurer la vitesse de baud en cas de diagnostic : seule la forme d'onde UART TX saisie donne la vitesse réelle. Les mesures de l'analyseur logique ou de l'UART-USB peuvent ne pas être fiables. Comparer trois valeurs : la vitesse de baud sur TX, la fréquence UART rapportée des heures de travail et la fréquence théorique des heures de travail de la stratégie de diviseur. Si l'horloge déclarée est correcte mais que la baud mesurée est erronée, vérifiez la procédure de mesure. Si les horloges d'entrée calculées et déclarées diffèrent, changez la stratégie de division de l'horloge ou essayez un autre taux de baud.

#### 2.2.2 Erreurs pendant l'utilisation, normale après redémarrage {#222-errors-during-use-normal-after-reboot}

Si des erreurs de transmission apparaissent après un fonctionnement prolongé, comme des tests de vieillissement, vérifiez la source sélectionnée par la stratégie de diviseur. Pour une source CRU PLL, comparez les paramètres de PLL avant et après la défaillance. La baud UART dépend de son horloge de travail; suspendre/reprendre ou la fréquence peut changer la fréquence réelle de PLL et donc changer la baud pendant la transmission.

#### 2.2.3 Défaut de passer de haut en bas baud {#223-failure-switching-from-high-to-low-baud}

Si le passage de la basse à la haute baud fonctionne mais que le retour échoue, vérifiez que l'horloge UART bascule correctement entre les sources CRU et cristal. La puce de roche utilise normalement un cristal 24MHz; avec la relation 16:1, les vitesses jusqu'à 1,5M utilisent le cristal et les vitesses au-dessus de 1,5M utilisent la PLL CRU. Comparez les informations UART rapportées avant et après le problème pour les localiser.

## 3. Multiplication par épingle {#3-pin-multiplexing}

Les signaux UART ont normalement plusieurs groupes IOMUX. Configurer et, en cas d'échec, lire les deux paramètres de registre GRF avec io : la fonction pin GPIO doit sélectionner la fonction UART parmi les modules multiplexés, et uart_iomux_sel doit sélectionner le groupe prévu pour le contrôleur dans son ensemble. Le code pinctrl GRF contient généralement les paramètres, mais ils sont ajoutés manuellement et Rockchip ne peut pas garantir que chaque groupe est complet et correct; vérifier les valeurs réelles du registre.

### 3.1 Cas {#31-cases}

#### 3.1.1 TX fonctionne sur plusieurs groupes IOMUX, RX ne fonctionne pas {#311-tx-works-on-multiple-iomux-groups-rx-does-not}

IOMUX améliore l'utilisation des broches; un contrôleur UART peut sélectionner un seul groupe. Vérifier le passage réussi du groupe à RX. Les broches TX de UART M0 et M1 n'ont pas de commutateur de sélection, de sorte que les deux peuvent afficher des données si les deux fonctions de broche sont définies à UART. RX a un commutateur de sélection, de sorte que les deux broches RX ne peuvent pas recevoir les données UART simultanément.

#### 3.1.2 L'UART échoue après l'activation d'un autre module {#312-uart-fails-after-another-module-is-enabled}

D'autres modules peuvent reconfigurer des registres IOMUX partagés et des transferts UART corrompus. Les conflits courants incluent le rétroéclairage PWM, le stockage de démarrage SDMMC et JTAG (force jtag doit rester désactivé). Portez une attention particulière aux modules partageant les fonctions console-UART pin; conflits sortie console corrompue. Lisez les registres de la fonction IOMUX des pins touchés pour diagnostiquer cela.

## 4. Niveaux de broches {#4-pin-levels}

Des niveaux de broches UART erronés causent une défaillance de la communication. TX et RX utilisent normalement des pull-ups internes ; sur certaines plates-formes plus anciennes Rockchip, RX est retiré pendant que TX conserve son réglage par défaut. Vérifiez la configuration de niveau RX/TX dans le noyau DTS, le réglage du domaine I/O (1v8 ou 3v0) contre la feuille de données de puce, et mesurez directement si RX/TX est élevé à la tension correcte. Contactez les ingénieurs en matériel Rockchip pour le support matériel.

### 4.1 Cas {#41-cases}

#### 4.1.1 Erreurs de conception des PCB {#411-pcb-design-errors}

Si les paramètres du logiciel sont corrects, inspecter le PCB, y compris mais sans s'y limiter, les traces RX/TX échangées ou les traces attachées haute/bas; le contrôle du débit activé avec CTS est forcé à l'extérieur; les niveaux périphériques mal appariés, les tensions incorrectes ou la protection manquante.

#### 4.1.2 La conception du matériel ne correspond pas à la variante de puce {#412-hardware-design-does-not-match-chip-variant}

Les familles de puces à puces contiennent des variantes identifiées par suffixes. Confirmer que le manuel de puce utilisé pour la conception du matériel de référence correspond à la variante déployée exacte. Répéter le test sur un EVB Rockchip et inspecter les niveaux d'épingles lors de l'enquête sur ces questions.

#### 4.1.3 Le TX périphérique ne peut pas tirer le RX de l'hôte {#413-peripheral-tx-cannot-pull-host-rx-low}

Si le TX périphérique ne peut pas tirer le RX de l'hôte bas pour démarrer le transfert UART, d'abord vérifier si il peut tirer d'autres broches GPIO bas. Ensuite, inspectez les composants de niveau-transfert entre l'hôte et le périphérique et si le périphérique a une force de transmission suffisante.

## 5. Interruptions {#5-interrupts}

Les interruptions UART incluent TX et RX; parce que le contrôleur utilise généralement des FIFO, analysez les interruptions avec la configuration de FIFO. Principaux registres: IER permet les interruptions. 0x80 PTIME (Programmable THRE Interrupt Mode Activer) améliore l'envoi interrompu en déclenchant le THRI tôt au seuil de la FIFO TX, en préparant le prochain transfert. 008 MSI (Modem Status Interrupt) est une quatrième priorité, déclenchée par le modem UART; les registres connexes sont MCR/MSR. 0x04 RLSI (Receive Line Status Interrupt) a la plus haute priorité et couvre les erreurs de dépassement/parité/framing, interruption de pause et interruption d'adresse reçue; les registres connexes sont LCR/LSR. 0x02 THRI (Transmittor Holding Register Interrupt), troisième priorité, allume lorsque TX FIFO est vide si PTIME est éteint, ou atteint/chute en dessous du seuil si PTIME est activé. 0x01 RDI (Receive Data Interrupt), deuxième priorité, allume lorsque les données RX atteignent/excédent son seuil, ou au moment de l'expiration lorsque RX FIFO a des données mais qu'aucune nouvelle donnée n'arrive pour quatre caractères. L'IIR identifie le déclenchement subruptif. Outre les quatre types activés par IER, il inclut l'Indication de détection de bus comme cinquième, type de priorité inférieure.

FCR est le registre de contrôle des FIFO, qui contrôle les seuils RX/TX et les paramètres connexes.

### 5.1 Cas {#51-cases}

#### 5.1.1 Seuil d'interruption de réception {#511-receive-interrupt-threshold}

Le niveau de déclenchement de la FCR de la FIFO RX est crucial. Rockchip RX FIFO est généralement 64 ou 32 Bytes et supporte quatre niveaux: 2'b00: 1 caractère dans le FIFO; 2'b01: FIFO 1/4 plein; 2'b10: FIFO 1/2 plein; 2'b11: FIFO 2 moins que plein. Les seuils inférieurs ont reçu les données plus tôt, mais consomment plus de CPU par interruption. La valeur par défaut est habituellement à moitié pleine. Modifier UART_FCR_R_TRIG_10 dans serial8250_do_set_termios() dans drivers/tty/serial/8250/8250_port.c. Pour les erreurs de réception, essayez 2'b00 afin que chaque caractère reçu déclenche une interruption.

## 6. DMA {#6-dma}

Rockchip utilise normalement PL330 DMA; certaines puces utilisent DW. Vérifiez la puce TRM. Sauf indication contraire, cette section concerne PL330. Les données UART de longueur variable nécessitent une stratégie spéciale PL330. Par défaut, le mode DMA est en mode éclatement avec une longueur d'éclatement 1: chaque octet déclenche une requête. Ceci suit les caractéristiques de PL330. Le seuil de 2'b10 (demi-FIFO) par défaut de la FIFO en mode interruption UART ne correspond pas à ce paramètre DMA, donc confirmer que le FCR est changé à 2'b00 (un octet); voir la section interruption. Pour améliorer l'efficacité, les deux extrémités peuvent transmettre des données strictement alignées sur la longueur de rupture, rembourrant le paquet final; la longueur de rupture doit correspondre au seuil UART FIFO. Pendant la réception DMA, si la longueur et le seuil de rupture dépassent un octet et que le dernier paquet n'est pas rembourré, ce paquet est reçu par CPU interruption par le mécanisme de timeout. La réception CPU et DMA sont alors en compétition, ce qui risque de perdre des données. DW DMA n'a pas ce problème, mais le même schéma est utilisé pour maintenir la configuration du contrôleur cohérente. Pendant l'opération DMA, confirmez les positions de départ/fin de chaque transfert et le contrôleur DMA active l'état avant de commencer le prochain transfert.

### 6.1 Cas {#61-cases}

#### 6.1.1 La configuration DMA diffère d'un noyau à l'autre {#611-dma-configuration-differs-between-kernels}

Après une mise à niveau OS, réutiliser aveuglément les paramètres DTS DMA peut causer des problèmes parce que les versions du noyau diffèrent. Par exemple, le noyau 4.4 utilise des périphériques-req-type-burst, tandis que le noyau 4.19 utilise un bras,pl330-périph-burst pour le mode burst.

#### 6.1.2 Perte intermittente de réception DMA à haut baud {#612-intermittent-dma-reception-loss-at-high-baud}

À des taux élevés, DMA RX utilise un tampon circulairement écrasé. Un petit tampon peut écraser les données non lues et causer une perte intermittente. Essayez d'augmenter rx_size dans serial8250_request_dma dans drivers/tty/serial/8250/8250_dma.c; un PAGE_SIZE est de 4k.

## 7. Contrôle du débit du matériel {#7-hardware-flow-control}

Utilisez le contrôle de débit automatique matériel (UART à quatre fils) à 1,5 M de baud et au-dessus ou pour de gros volumes de données. L'ajout de RTS/CTS offre une plus grande fiabilité de transmission que DMA seul. N'utilisez pas le contrôle de flux logiciel sur Rockchip UART.

### 7.1 Affaires {#71-cases}

#### 7.1.1 Impossible d'envoyer après avoir activé le contrôle du débit {#711-cannot-send-after-enabling-flow-control}

C'est généralement un problème matériel. Vérifiez si les erreurs de conception ou les défauts de PCB forcent le CTS élevé, ou si le RTS pair ne peut pas basculer haut/bas et maintient le CTS local haut après connexion.

## 8. Erreurs de réception {#8-reception-errors}

Les défaillances de réception signifient soit aucune donnée ou des données corrompues. Matériel : vérifier le tirant interne RX, la tension/courant externe, les niveaux de broches à puce et essayer un meilleur câble/adaptateur USB-sérial. Pilote : utiliser io pour désactiver les interruptions IER, exécuter le test de réception et inspecter RFL pour les données conservées; vérifier si le seuil de RX FCR satisfait aux exigences. Application : vérifier qu'il supprime les données de UART FIFO, aucun autre programme n'utilise le même UART, rapport/traitement correspond au seuil RX, et le tampon de réception est assez grand.

Pour un ancien SDK, contactez Rockchip FAE pour obtenir des sources UART mises à jour. Lisez attentivement les autres sections et combinez-les avec les méthodes de débogage dans Rockchip_Developer_Guide_UART_CN.

### 8.1 Affaires {#81-cases}

#### 8.1.1 Transmission incorrecte par les pairs {#811-incorrect-peer-transmission}

Déterminer si la faute est une réception locale ou une transmission par les pairs incorrecte, à l'aide d'un oscilloscope ou d'un adaptateur USB-UART. Si les vérifications montrent que la réception locale est correcte, vérifiez soigneusement les données transmises par le pair.

#### 8.1.2 Les grandes réceptions sont segmentées {#812-large-receptions-are-segmented}

Utilisez le mode de transfert interrompu et vérifiez le seuil FIFO dans la CCR. UART reçoit des interruptions de lecture de l'ID IIR et traite/rapporte séparément 4'b0100 (seuil RX) et 4'b1100 (délai RX). Vérifier si la logique de rapport satisfait aux exigences de la demande. max_count doit correspondre au nombre de boucles de réception de caractères : dans le noyau 3.10, receive_chars dans drivers/tty/serial/rk_serial.c; dans le noyau 4.4/4.19, serial8250_rx_chars dans drivers/tty/serial/8250/8250_port.c.

#### 8.1.3 Lire la demande différée {#813-delayed-application-reads}

Le noyau Linux n'est pas un système en temps réel. UART rapporte les données aux applications par une file d'attente de travail; une file d'attente bloquée peut retarder la lecture. Dans le noyau 3.10, le cadre UART offre des rapports d'interruption pour une meilleure réactivité, avec ce patch:

```text
diff --git a/drivers/tty/serial/rk_serial.c b/drivers/tty/serial/rk_serial.c
index 9870873c1200..ff81be78a53a 100644
--- a/drivers/tty/serial/rk_serial.c
+++ b/drivers/tty/serial/rk_serial.c
@@ -2074,6 +2074,9 @@ static int serial_rk_probe(struct platform_device *pdev)
        up->port.uartclk = 24000000;
 #endif

+       /* update recv data quickly instead of workqueue */
+       up->port.flags |= UPF_LOW_LATENCY;
```

Les éléments 4.4 et 4.19 ne soutiennent que les rapports de la file d'attente de travail dans le cadre de l'UART. Utilisez un RTOS pour des exigences strictes en temps réel.

## 9. Périphériques et autres contrôleurs {#9-peripherals-and-other-controllers}

Pour Bluetooth, WIFI, NFC ou autres contrôleurs, déterminez d'abord quel point d'arrivée échoue. Utilisez l'analyseur de protocole de périphérique ou deux adaptateurs USB-UART sur l'hôte RX/TX pour capturer le trafic. Enquêter localement si l'hôte échoue; autrement travailler avec le fournisseur de l'appareil. Analyser la position, le nombre et les valeurs des octets erronés pour les motifs. Des octets supplémentaires peuvent provenir d'un processus d'écriture vers l'UART dans des conditions spéciales, en particulier la sortie au début de la conversion d'une console UART vers un port normal. Pour les données manquantes, vérifiez si un autre module/processus l'a consommé et si UART est configuré correctement. Pour le DMA, suivez la section DMA pour vérifier les paramètres.

### 9.1 Affaires {#91-cases}

#### 9.1.1 Erreurs de transfert Bluetooth {#911-bluetooth-transfer-errors}

Pour Bluetooth à 1,5 M de baud ou plus et de gros volumes de données, sélectionnez Bluetooth à quatre fils avec contrôle du débit matériel. La source signale que des essais prolongés ont montré des décrochages de lecture avec Bluetooth à deux fils, même avec DMA, lors de l'utilisation de casques/enceintes. Le goulot d'étranglement est principalement le module Bluetooth, de sorte que l'optimisation côté hôte ne peut pas le résoudre. Vérifier d'abord le firmware fournisseur, le mettre à jour avec les mises à niveau de l'OS. Utilisez les sections au niveau des broches et IOMUX pour le diagnostic de l'hôte. Pour Bluetooth à quatre fils, la pinctrl RTS est commutée dans le nœud Bluetooth tandis que la pinctrl CTS est commutée dans le noeud UART. Ceci suit la stratégie de suspension/reprise et améliore la stabilité de la réception lors du réveil. Le DMA Bluetooth à deux fils peut avertir de l'absence d'un tampon de bague; configurer le tampon DMA pour le cas d'utilisation réel.

#### 9.1.2 Erreurs RS485 {#912-rs485-errors}

La source indique que Rockchip UART ne supporte pas nativement RS485 et ne supporte que RS232. Un convertisseur externe est donc nécessaire pour RS485. Si RS485 échoue, inspecter le circuit matériel et les niveaux de signal.

## 10. Sortie de la console {#10-console-output}

La sortie de console Rockchip utilise fiq_debugger. Comme FIQ désactive les interruptions globales, l'impression est threadée : les données sont écrites à la mémoire avant sortie. Activer CONFIG_RK_CONSOLE_THREAD=y. Voir Rockchip_Developer_Guide_UART_CN pour le code/configuration; obtenir la source fiq_debugger mise à jour de Rockchip FAE pour les anciens SDK. Toutes les étapes doivent utiliser le même taux de baud; voir la section sur la sortie invalidante ou la déplacer vers un autre UART. Augmenter FIFO_SIZE dans le pilote pour agrandir le tampon fileté-sortie lors de l'impression de grandes quantités de données.

### 10.1 Affaires {#101-cases}

#### 10.1.1 Shell est accroché sous de nombreuses commandes de test de console {#1011-shell-hangs-under-many-console-test-commands}

Cela se produit souvent lors des tests de contrainte automatisés envoyant de nombreuses commandes à travers la console. L'écran Android peut accrocher ; utiliser un shell ou bash basé sur BusyBox à la place.

#### 10.1.2 Retour et nouvelle ligne de transport {#1012-carriage-return-and-newline}

La sortie de la console gère généralement le retour de chariot `\r` (0x0D) et la nouvelle ligne `\n` (0x0A) spécialement. Lorsque UART envoie une nouvelle ligne au terminal, il insère généralement un retour de chariot avant lui. Faites une attention particulière à 0x0D et 0x0A lors de la vérification du trafic UART ASCII.

## 11. Suspendre, réveiller et consommation d'énergie {#11-suspend-wake-up-and-power-consumption}

Rockchip UART suspend/wake-up est mis en place en fiducie. Ajouter une source de réveil dans le noyau afin que UART reste actif comme source de réveil en suspension. Diagnose les problèmes de réveil UART à la fois dans la confiance et le noyau. Mettre à jour le firmware de confiance pour la version SDK actuelle; si le problème persiste, contactez l'ingénieur de Rockchip Trust. Pour des limites de puissance de suspension strictes, utilisez un cristal comme horloge de travail UART pour éviter la consommation de puissance du diviseur fractionnaire CRU.

## 12. Le Conseil de sécurité Désactivez toute sortie ou déplacez-la vers un autre UART {#12-disable-all-output-or-move-it-to-another-uart}

La sortie UART s'étend normalement sur DDR, Miniloader, TF-A (Firmware fiable-A), OP-TEE, U-Boot et Kernel. Voir la section « Boot-log » pour les marqueurs de scène. Il y a deux façons de désactiver toute sortie ou de la déplacer vers un autre UART :

Utilisez un firmware spécial à chaque étape avec impression désactivée ou redirigée; les plates-formes Rockchip précoce ne supportent généralement que cette méthode, donc demandez un firmware spécial de Rockchip. Alternativement, utiliser le paramètre passant : modifier les paramètres de sortie de la chargeur DDR UART prend effet tout au long des premières étapes ; le noyau doit être modifié séparément. Le passage du paramètre est maintenant le principal schéma. Les SDK plus âgés peuvent en manquer à un stade précoce; contacter Rockchip pour obtenir du soutien.

### 12.1 Changements de chargeur DDR {#121-ddr-loader-changes}

Pour désactiver ou rediriger la sortie du chargeur DDR, modifiez ces paramètres UART dans rkbin/tools/ddrbin_param.txt :

```text
uart id=         # UART控制器id,配置为0xf为关闭打印
uart iomux=      # 复用的IOMUX引脚
uart baudrate=   # 115200 or 1500000
```

Voir ddrbin_tool_user_guide.txt pour plus de détails. Régénérer ddr.bin avec la commande suivante après modification, en remplaçant le nom de fichier ddr.bin utilisé par votre SDK.

```text
./ddrbin_tool ddrbin_param.txt path/to/ddr.bin
```

### 12.2 Changements dans les bottes U {#122-u-boot-changes}

Pour désactiver la sortie U-Boot, activez CONFIG_DISABLE_CONSOLE dans menuconfig et enregistrez-la dans .config.

```text
console  --->
    disable console in&out
```

La redirection de sortie U-Boot suit le passage des paramètres et n'a pas besoin de changement supplémentaire. Parsing est implémenté par board_init_f_init_serial() dans arch/arm/mach-rockchip/board.c.

### 12.3 Changements dans le noyau {#123-kernel-changes}

#### 12.3.1 Désactiver la sortie du noyau {#1231-disable-kernel-output}

Désactiver CONFIG_SERIAL_8250_CONSOLE dans menuconfig.

```text
Device Drivers  --->
    Character devices  --->
        Serial drivers  --->
            [ ] Console on 8250/16550 and compatible serial port
```

Trouvez des paramètres similaires DTS et supprimez les paramètres UART de base et console.

```text
chosen: chosen {
    bootargs = "earlycon=uart8250,mmio";
}
```

Dans fiq-debugger, définissez sériary-id à 0xffffffffff et supprimez les paramètres de pin-mux UART. Gardez le nœud de débogueur fiq activé : le système a encore besoin du flux de débogueur fiq pour démarrer normalement.

```text
fiq-debugger {
    compatible = "rockchip,fiq-debugger";
    rockchip,serial-id = <0xffffffff>;
    rockchip,wake-irq = <0>;
    /* If enable uart uses irq instead of fiq */
    rockchip,irq-mode-enable = <1>;
    rockchip,baudrate = <1500000>;  /* Only 115200 and 1500000 */
    interrupts = <GIC_SPI 252 IRQ_TYPE_LEVEL_LOW>;
    status = "okay";
    };
```

#### 12.3.2 Déplacer la sortie du noyau {#1232-move-kernel-output}

Par exemple, pour déplacer la sortie du noyau de UART2 vers UART3, trouvez des paramètres similaires DTS et remplacez l'adresse de base UART2 par UART3.

```text
chosen: chosen {
    bootargs = "earlycon=uart8250,mmio32,0xfe670000 console=ttyFIQ0";
}
```

Définissez fiq-debugger serial-id à 3 et changez la configuration de pin-mux UART3. Désactive également le nœud UART3 ordinaire utilisé pour la sortie de console.

```text
fiq-debugger {
    compatible = "rockchip,fiq-debugger";
    rockchip,serial-id = <3>;
    rockchip,wake-irq = <0>;
    /* If enable uart uses irq instead of fiq */
    rockchip,irq-mode-enable = <1>;
    rockchip,baudrate = <1500000>;  /* Only 115200 and 1500000 */
    interrupts = <GIC_SPI 252 IRQ_TYPE_LEVEL_LOW>;
    pinctrl-names = "default";
    pinctrl-0 = <&uart3m0_xfer>;
    status = "okay";
    };
```

#### 12.3.3 Réutiliser la console UART comme UART normal {#1233-reuse-console-uart-as-a-normal-uart}

Après avoir désactivé ou déplacé la console UART, réactiver cette UART comme un port normal. Dans DTS, désactivez/déplacez la console et relâchez l'UART, puis activez son nœud UART normal.

### 12.4 Changements Android {#124-android-changes}

Android récupération doit arrêter d'utiliser la console, sinon l'usine réinitialise les pends. Commenter console dans android/device/rockchip/common/recovery/etc/init.rc.

```text
service recovery /sbin/recovery
    #console
    seclabel u:r:recovery:s0
```

### 12.5 Affaires {#125-cases}

#### 12.5.1 Problèmes après conversion de console en UART normal {#1251-problems-after-converting-console-to-normal-uart}

Si une console convertie échoue, répétez le test sur une autre console. Si l'autre UART fonctionne, obtenir un firmware spécial de Rockchip qui désactive la sortie de UART directement dans la source, puis continuer le diagnostic. Des opérations spéciales de phase antérieure, comme les changements de fréquence de DDR, peuvent insérer ou perdre des données sur une UART convertie à partir d'une console.

## 13. Autres questions {#13-other-issues}

### 13.1 Affaires {#131-cases}

#### 13.1.1 Le noyau ne démarre pas avec certains outils d'hôte {#1311-kernel-fails-to-boot-with-some-host-tools}

Certains outils série hôte, tels que MobaXterm ou Putty, permettent par défaut le contrôle du flux logiciel Xon/Xoff. Au démarrage, des opérations telles que les changements de fréquence DDR peuvent produire une sortie dépassant le tampon de réception de l'hôte. Le contrôle du flux logiciel envoie ensuite à plusieurs reprises Xoff (Control+S) vers UART RX. Lors du démarrage de Rockchip, Control+S déclenche le mode U-Boot Debug et empêche le démarrage normal. La source considère que ce défaut est inapproprié car le contrôle du flux logiciel n'est pas fiable et n'est pas utilisé sur les plateformes Rockchip. Vérifiez les paramètres de l'outil hôte si cela se produit.

#### 13.1.2 Modifier les numéros de périphérique UART {#1312-change-uart-device-numbers}

Pour modifier les numéros de périphériques UART, par exemple, échangez ttyS3 et ttyS4, modifiez le DTS comme suit:

```text
aliases {
    serial3 = &uart4;
    serial4 = &uart3;
}
```

Pour échanger les numéros de console-UART et de périphérique UART ordinaire, modifiez directement tty_line_name() dans drivers/tty/tty_io.c et testez les numéros à modifier.

{% endraw %}
