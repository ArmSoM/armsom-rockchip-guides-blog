---
title: 'Rockchip EtherCAT IgH: Kernel en temps réel, Master Development, TSN et Performance'
description: 'Rockchip EtherCAT IgH: noyau en temps réel, Master Development, TSN et Performance — V1.0.3'
excerpt: 'Rockchip EtherCAT IgH: Kernel en temps réel, Master Development, TSN et Performance'
translation_key: 177-rockchip-linux-ethercat-igh
slug: 177-rockchip-linux-ethercat-igh
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: industrial
products: []
tags:
- ArmSoM
- Rockchip
- ÉtherCAT
- TSN
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Explications chinoises de commentaires sources : activez le module STMMAC EtherCAT ; désactivez le sommeil du processeur ou CONFIG_ARM_PSCI_CPUIDLE ; des exemples isolent CPU3 ou CPU7. gmac0 sert EtherCAT alors que gmac1 reste Ethernet ordinaire. Remplacer la chaîne d'outils, l'architecture, le répertoire du noyau et les emplacements d'installation par des chemins réels; obtenir main_devices MAC à partir de la sortie ifconfig réelle. L'option de performance permet de tester. Adapter les AOP au manuel de servo, et non à un moteur inconnu; la boucle app_run mesure l'extrema de chronométrage.

# Rockchip EtherCAT IgH: Kernel en temps réel, Master Development, TSN et Performance

Référence de la plate-forme: CN/EN V1.0.3, RK-YH-YF-A18. Portée de la source: RK3588/Linux5.10; RK3576/Linux6.1; RK3568/Linux5.10 ou4.19; RK3506/Linux6.1. Vérifier les correctifs réels d'ArmSoM Ethernet, PHY, BSP et temps réel; aucun essai matériel ou réclamation de support universel. ZH utilise des chiffres chinois; EN/RU/DE chiffres anglais. Les valeurs de performance sont des exemples de fournisseurs, et non des mesures ArmSoM.

Les ambiguïtés de source retenues : alias -p 0 0 est annoté comme changeant à1; ec_stmmac.ko est copié en /userdata/ mais insmod utilise /userdata/ethercat_out/; la ligne finale stmmac alors qu'elle manque d'un corps/terminateur complet. Les en-têtes de diff répétés et les chemins de placeholder sont conservés, et non les correctifs directement applicables. [] required/<> optional est la convention source. L'assurance temps dur-RT préempte n'est que la description de la source; les systèmes actuels ont besoin d'une validation de la latence la plus défavorable. La commande motrice comporte des risques de mouvement; aucun exemple n'est exécuté.

[ArmSoM Docs](https://docs.armsom.org/) · [IgH EtherCAT](https://docs.etherlab.org/ethercat/1.5/doxygen/index.html)

## 1. Aperçu général {#1-overview}

IgH EtherCAT est une station maître d'EtherCAT ouverte conçue pour fonctionner sur les systèmes Linux. Le maître IgH EtherCAT communique avec les périphériques esclaves d'EtherCAT en construisant un périphérique de caractères Linux, permettant aux applications d'accéder au module maître d'EtherCAT via le périphérique de caractères. Le paquet de développement IgH EtherCAT comprend des outils EtherCAT, qui fournissent diverses commandes qui peuvent être exécutées au niveau de l'application Linux. Ces commandes permettent l'accès direct et la configuration des périphériques esclaves, tels que la configuration des adresses des esclaves, l'affichage des configurations de bus, l'affichage des données PDO et la lecture et l'écriture des paramètres SDO.

![Diagramme de la source](/docs/rockchip-linux-ethercat-igh/assets/en-p005-figure-01.webp)

Pour plus de détails, veuillez consulter le site officiel de l'IgH: IgH EtherCAT Documentation

## 2. Introduction à l'environnement logiciel EtherCAT IgH {#2-introduction-to-ethercat-igh-software-environment}

EtherCAT est généralement divisé en quatre parties : noyau, pilote, espace utilisateur et application EtherCAT. Nous fournirons des fichiers de bin précompilés:

|  | Est pré-compilé | Fichiers inclus | Fonction |
| --- | --- | --- | --- |
| Chauffeur | Y | phylink.ko, pcs-xpcs.ko, ec_master.ko, ec_stmmac.ko | Fournir un environnement de pilote en temps réel |
| Espace utilisateur | Y | Éthercat, libethercat.so | ethercat est l'outil de débogage pour EtherCAT IgH, libethercat.so fournit l'interface d'appel pour les applications de niveau utilisateur |
| Demande d'EtherCAT | N | libmadht1505ba1.so, rk_test, etc. | Applications à couche supérieure |

### 2.1 Amandes {#21-kernel}

EtherCAT IgH nécessite des performances élevées en temps réel, et Preempt-RT est un noyau Linux optimisé pour les performances en temps réel. Par rapport au noyau Linux standard, Preempt-RT présente les avantages suivants:

1. Performance en temps réel : Preempt-RT offre des performances en temps réel plus fiables et précises. Il utilise des stratégies et des mécanismes de planification en temps réel qui permettent d'exécuter les tâches selon des exigences de temps strictes, ce qui le rend adapté pour des applications qui nécessitent une grande prévisibilité et peu de latence, comme l'automatisation industrielle et le contrôle robotique.

2. Capacité en temps réel dur : Preempt-RT possède des capacités en temps réel difficiles, ce qui signifie qu'elle peut s'assurer que les tâches sont accomplies dans un délai déterminé sans interférence d'autres tâches ou interruptions. Cela est crucial pour les applications qui exigent des contraintes de temps strictes, comme l'aérospatiale et l'équipement médical.

3. Calendrier des tâches : Preempt-RT utilise des algorithmes de planification des tâches plus efficaces et optimisés, tels que les algorithmes de planification en temps réel fondés sur des priorités, pour s'assurer que les tâches hautement prioritaires sont traitées et exécutées en temps opportun sans être affectées par des tâches peu prioritaires.

4. Manipulation intermittente : Preempt-RT a été optimisé pour la manipulation intermittente, ce qui a permis de raccourcir les temps de réponse et de réagir plus rapidement aux événements externes.

5. Minuteurs de noyau : Preempt-RT fournit des minuteurs de noyau plus précis et configurables, permettant une précision de synchronisation de microsecondes adaptée aux applications avec des exigences de temps extrêmement élevées.

6. Extensions en temps réel : Preempt-RT propose des mécanismes d'extension en temps réel qui permettent aux utilisateurs de personnaliser et d'étendre facilement le noyau pour répondre aux exigences des applications spécifiques. En résumé, Preempt-RT excelle dans les performances en temps réel, la fiabilité et la précision par rapport au noyau Linux standard et est largement utilisé dans les applications avec des exigences de performance en temps réel élevées. Rockchip fournit le patch Preempt-RT qui vient avec le SDK.

### 2.2 Espace utilisateur {#22-user-space}

L'espace utilisateur se compose principalement de deux fichiers, Ethercat et libethercat.so. L'un est l'outil de débogage EtherCAT IgH, et l'autre est la bibliothèque dynamique EtherCAT IgH, qui fournit une interface pour le niveau utilisateur. Pour l'espace utilisateur, veuillez consulter le code source IgH de https://gitlab.com/etherlab.org/ethercat/-/tree/master? ref_type=heads, et après compilation, il génère le fichier binaire éthercat, libethercat.so, et quelques exemples, etc. Les composants spatiaux utilisateurs peuvent également utiliser des fichiers binaires précompilés d'EtherCAT IgH et libethercat.so.

| Espace utilisateur | Fonction | Voie de stockage |
| --- | --- | --- |
| libethercat.so | Mise en œuvre de la norme EtherCAT, fournissant une interface aux applications | SDK/externe/rk_ethercat_release/ethercat_igh/lib/ |
| éthercat | Ethercat est l'outil de débogage d'EtherCAT IgH | SDK/externe/rk_ethercat_release/ethercat_igh/bin/ |

### 2.3 pilote {#23-driver}

Le pilote se compose principalement de ec_master.ko et de plusieurs modules du noyau optimisés par RK.

| Chauffeur | Fonction détaillée |
| --- | --- |
| ec_master.ko | ec_master.ko est un module noyau Linux qui prend en charge les fonctionnalités d'EtherCAT Master. Ce module est chargé de la gestion de la communication sur le bus EtherCAT, de l'échange de données et de la synchronisation entre les stations maître et esclave. |
| ec_stmmac.ko | stmmac est un pilote réseau optimisé en temps réel pour l'interface réseau sous-jacente par RK. |
| pcs-xpcs.ko | Utilisé pour soutenir la fonctionnalité des cartes réseau EtherCAT. |
| phylink.ko | Utilisé pour gérer la communication entre la couche physique et la couche de liaison des interfaces réseau, ainsi que les paramètres et la gestion de l'état liés au support physique. |

### 2.4 Application de l'IgH pour l'ÉtherCAT {#24-ethercat-igh-application}

L'application EtherCAT IgH doit être mise en œuvre sur la base des servomoteurs utilisés, et cette partie n'est pas universelle. L'exemple de référence fourni par RK utilise les éléments suivants:

| Composante | Nom |
| --- | --- |
| Maître | Conseils de développement RK3588/RK3576/RK3568 |
| pilote d'esclaves | Panasonic MADHT1505BA1 |
| Servomoteur | Panasonic MDMS012S1U |
| Connexion | Câbles d'alimentation et d'encodeur |

## 3. Compilation et déploiement de logiciels EtherCAT IgH {#3-ethercat-igh-software-compilation-and-deployment}

### 3.1 Amandes {#31-kernel}

#### 3.1.1 Étape 1 : Ajouter le lot de préemption-RT {#311-step-one-add-preempt-rt-patch}

Choisissez la solution du noyau Preempt-RT et ajoutez le patch selon le document de référence: SDK/docs/Patches/Real-Time-Performance/README.md

#### 3.1.2 Étape 2 : Activer la configuration du noyau correspondante {#312-step-two-enable-corresponding-kernel-configuration}

 3.1.2.1 5.10 Amandes (Traitant RK3568 comme exemple)

```text
#修改内核配置 把stmmac驱动设置为模块编译
--- a/arch/arm64/configs/rockchip_linux_defconfig
+++ b/arch/arm64/configs/rockchip_linux_defconfig
@@ -202,7 +202,7 @@ CONFIG_R8168=y
 # CONFIG_NET_VENDOR_SILAN is not set
 # CONFIG_NET_VENDOR_SIS is not set
 # CONFIG_NET_VENDOR_SMSC is not set
-CONFIG_STMMAC_ETH=y
+CONFIG_STMMAC_ETH=m
 # CONFIG_NET_VENDOR_SUN is not set
 # CONFIG_NET_VENDOR_SYNOPSYS is not set
 # CONFIG_NET_VENDOR_TEHUTI is not set

#把cpu休眠关闭（这⾥也可以通过关闭CONFIG_ARM_PSCI_CPUIDLE来阻⽌cpu休眠）
--- a/arch/arm64/boot/dts/rockchip/rk3568.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3568.dtsi
index 778752440303..dba79303e34b 100644
--- a/arch/arm64/boot/dts/rockchip/rk3568.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3568.dtsi
@@ -74,7 +74,7 @@
                        enable-method = "psci";
                        clocks = <&scmi_clk 0>;
                        operating-points-v2 = <&cpu0_opp_table>;
-                       cpu-idle-states = <&CPU_SLEEP>;
+                       //cpu-idle-states = <&CPU_SLEEP>;
                        #cooling-cells = <2>;
                        dynamic-power-coefficient = <187>;
                };
@@ -86,7 +86,7 @@
                        enable-method = "psci";
                        clocks = <&scmi_clk 0>;
                        operating-points-v2 = <&cpu0_opp_table>;
-                       cpu-idle-states = <&CPU_SLEEP>;
+                       //cpu-idle-states = <&CPU_SLEEP>;
                };

                cpu2: cpu@200 {
@@ -96,7 +96,7 @@
                        enable-method = "psci";
                        clocks = <&scmi_clk 0>;
                        operating-points-v2 = <&cpu0_opp_table>;
-                       cpu-idle-states = <&CPU_SLEEP>;
+                       //cpu-idle-states = <&CPU_SLEEP>;
                };

                cpu3: cpu@300 {
@@ -106,7 +106,7 @@
                        enable-method = "psci";
                        clocks = <&scmi_clk 0>;
                        operating-points-v2 = <&cpu0_opp_table>;
-                       cpu-idle-states = <&CPU_SLEEP>;
+                       //cpu-idle-states = <&CPU_SLEEP>;
                };

                idle-states {

#隔离cpu核⼼
--- a/arch/arm64/boot/dts/rockchip/rk3568-linux.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3568-linux.dtsi
@@ -13,7 +13,7 @@
        };

        chosen: chosen {
-               bootargs = "earlycon=uart8250,mmio32,0xfe660000 console=ttyFIQ0 root=PARTUUID=614e0000-0000 rw rootwait";
+               bootargs = "earlycon=uart8250,mmio32,0xfe660000 console=ttyFIQ0 root=PARTUUID=614e0000-0000 isolcpus=3 nohz_full=3 rw rootwait";
        };

        fiq-debugger {
diff --git a/arch/arm64/configs/rockchip_linux_defconfig b/arch/arm64/configs/rockchip_linux_defconfig
index 1a342fe17a5d..1d3a939659b1 100644
--- a/arch/arm64/configs/rockchip_linux_defconfig
+++ b/arch/arm64/configs/rockchip_linux_defconfig
@@ -649,3 +649,4 @@ CONFIG_RCU_CPU_STALL_TIMEOUT=60
 CONFIG_FUNCTION_TRACER=y
 CONFIG_BLK_DEV_IO_TRACE=y
 CONFIG_LKDTM=y
+CONFIG_NO_HZ_FULL=y
```

 3.1.2.2 6.1 Amandes (Prenez RK3576 comme exemple)

```text
#修改内核配置 把stmmac驱动设置为模块编译：
--- a/arch/arm64/configs/rockchip_linux_defconfig
+++ b/arch/arm64/configs/rockchip_linux_defconfig
@@ -197,7 +197,7 @@ CONFIG_R8168=y
 # CONFIG_NET_VENDOR_SILAN is not set
 # CONFIG_NET_VENDOR_SIS is not set
 # CONFIG_NET_VENDOR_SMSC is not set
-CONFIG_STMMAC_ETH=y
+CONFIG_STMMAC_ETH=m
 # CONFIG_NET_VENDOR_SUN is not set
 # CONFIG_NET_VENDOR_SYNOPSYS is not set
 # CONFIG_NET_VENDOR_TEHUTI is not set

 --- a/arch/arm64/configs/rockchip_rt.config
+++ b/arch/arm64/configs/rockchip_rt.config
@@ -22,3 +22,4 @@ CONFIG_JUMP_LABEL=y
 CONFIG_HZ_PERIODIC=y
 CONFIG_HZ_1000=y
 CONFIG_PREEMPT_RT=y
+# CONFIG_DEBUG_PREEMPT is not set

#隔离cpu
--- a/arch/arm64/boot/dts/rockchip/rk3576-linux.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3576-linux.dtsi
@@ -6,7 +6,7 @@

 / {
        chosen: chosen {
-               bootargs = "earlycon=uart8250,mmio32,0x2ad40000 console=ttyFIQ0 clk_gate.always_on=1 pm_domains.always_on=1 root=PARTUUID=614e0000-0000 rw rootwait rcupdate.rcu_expedited=1 rcu_nocbs=all";
+               bootargs = "earlycon=uart8250,mmio32,0x2ad40000 console=ttyFIQ0 clk_gate.always_on=1 pm_domains.always_on=1 root=PARTUUID=614e0000-0000 isolcpus=7 nohz_full=7 rw rootwait rcupdate.rcu_expedited=1 rcu_nocbs=all";
        };

        fiq_debugger: fiq-debugger {
```

 3.1.2.3 6.1 Amandes (RK3506)

```text
diff --git a/arch/arm/configs/rk3506_defconfig b/arch/arm/configs/rk3506_defconfig
index e6d3ba608a77..3029973ade8c 100644
--- a/arch/arm/configs/rk3506_defconfig
+++ b/arch/arm/configs/rk3506_defconfig
@@ -2,6 +2,7 @@
 CONFIG_KERNEL_XZ=y
 CONFIG_DEFAULT_HOSTNAME="localhost"
 CONFIG_SYSVIPC=y
+CONFIG_NO_HZ_FULL=y
 CONFIG_NO_HZ=y
 CONFIG_HIGH_RES_TIMERS=y
 CONFIG_PREEMPT=y
@@ -119,12 +120,13 @@ CONFIG_NETDEVICES=y
 # CONFIG_NET_VENDOR_SOLARFLARE is not set
 # CONFIG_NET_VENDOR_SMSC is not set
 # CONFIG_NET_VENDOR_SOCIONEXT is not set
-CONFIG_STMMAC_ETH=y
+CONFIG_STMMAC_ETH=m
 # CONFIG_DWMAC_GENERIC is not set
 # CONFIG_NET_VENDOR_SYNOPSYS is not set
 # CONFIG_NET_VENDOR_VIA is not set
 # CONFIG_NET_VENDOR_WIZNET is not set
 # CONFIG_NET_VENDOR_XILINX is not set
+CONFIG_PHYLIB=y
 CONFIG_MOTORCOMM_PHY=y
 CONFIG_PPP=y
 # CONFIG_WLAN is not set
```

 3.1.2.4 Prise en charge du port réseau double

Si l'appareil intègre deux ports réseau GMAC et doit être configuré comme un maître EtherCAT et une interface Ethernet standard respectivement, la configuration suivante peut être appelée:

```text
gmac0⽤于ethercat，gmac1⽤于默认以太⽹：
    gmac0: ethernet@fe2a0000 {
-       compatible = "rockchip,rk3568-gmac", "snps,dwmac-4.20a";
+       compatible = "rockchip,rk3568-gmac-ethercat", "snps,dwmac-4.20a";
        reg = <0x0 0xfe2a0000 0x0 0x10000>;
```

#### 3.1.3 Troisième étape: Compiler le noyau en temps réel {#313-step-three-compile-the-real-time-kernel}

Ensuite, générer le noyau en temps réel basé sur le rt-linux README.md.

### 3.2 Espace utilisateur {#32-user-space}

La méthode de compilation du code source dans un environnement Linux est la suivante:

```text
#进⼊源码⽬录
cd source

#指定编译链路径（编译链在SDK中有提供）
export PATH=SDK/prebuilts/gcc/linux-x86/(arch)/gcc-arm-10.3-2021.07-x86_64-(arch)-none-linux-gnu/bin:$PATH

#配置,指定内核⽬录，选择SDK下的kernel-6.1或者kernel-5.10，这⾥使⽤kernel-6.1。
./bootstrap
./configure --prefix=（编译后你需要存放的⽬录） --host=(arch)-none-linux-gnu --with-linux-dir=SDK/kernel-6.1 --enable-8139too=no --enable-stmmac=yes --enable-generic=no --enable-wildcards=yes

#编译
make -j8
make install systemdsystemunitdir=（编译后你需要存放的⽬录，和configure命令上的prefix下跟的参数需要⼀
直）

#部署，从你指定的输出⽬录中拷⻉⽂件到开发板上
cp libethercat.so*  /usr/lib/(开发板上)
cp ethercat  /usr/bin/(开发板上)
```

### 3.3 pilote {#33-driver}

```text
cp phylink.ko /userdata/(开发板上)  内核编译
cp pcs-xpcs.ko /userdata/(开发板上) 内核编译
cp ec_master.ko /userdata/(开发板上)
cp ec_stmmac.ko /userdata/(开发板上)

#加载驱动
insmod /userdata/phylink.ko
insmod /userdata/pcs-xpcs.ko
insmod /userdata/ec_master.ko main_devices=62:36:B8:01:5B:59（这个是你的⽹⼝的物理地址，可以通过
ifconfig命令查看，如果mac地址没有给对，ethercat ⽆法使⽤）
insmod /userdata/ethercat_out/ec_stmmac.ko

#调整soc为性能模式
echo performance | tee $(find /sys/ -name *governor)
```

Remarque : Si elle ne fonctionne pas correctement, le journal suivant apparaîtra lors du chargement de ko:

```text
[  585.900540] rk_gmac-dwmac fe1c0000.ethernet: stmmac_dvr_probe: ecdev: 0x0
[  585.927904] rk_gmac-dwmac fe1c0000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-0
[  585.931176] rk_gmac-dwmac fe1c0000.ethernet eth0: yt8521_config_init done, phy addr: 0,
chip mode = 0, polling mode = 2
[  585.933386] rk_gmac-dwmac fe1c0000.ethernet eth0: PHY [stmmac-1:00] driver [YT8521
Ethernet] (irq=POLL)
[  585.934039] dwmac4: Master AXI performs any burst length
[  585.934057] rk_gmac-dwmac fe1c0000.ethernet eth0: No Safety Features support found
[  585.934075] rk_gmac-dwmac fe1c0000.ethernet eth0: IEEE 1588-2008 Advanced Timestamp
supported
[  585.934469] rk_gmac-dwmac fe1c0000.ethernet eth0: registered PTP clock
[  585.938567] rk_gmac-dwmac fe1c0000.ethernet eth0: FPE workqueue start
```

L'adresse mac est incorrecte. Veuillez vérifier l'adresse de mac.

### 3.4 Demande d'EtherCAT IgH {#34-ethercat-igh-application}

L'application EtherCAT IgH doit être écrite sur la base du serveur spécifique, nécessitant l'utilisation des outils EtherCAT IgH compilés dans l'espace utilisateur pour obtenir certaines informations de configuration des pilotes de servomoteurs, puis compléter le développement du code d'application. Pour plus de détails, veuillez consulter la section « Guide du développeur d'applications IgH d'EtherCAT » ci-dessous.

## 4. Outils d'EtherCAT IgH Introduction {#4-ethercat-igh-tools-introduction}

Les outils EtherCAT IgH peuvent être vérifiés par la commande Ethercat --help, ces outils peuvent afficher diverses informations sur les esclaves connectés à la station maître. Ces outils peuvent aider au développement d'applications de stations-maîtres. Voici plusieurs commandes et paramètres couramment utilisés, où [ ] est requis et < > est des paramètres optionnels.

```text
#设置别名地址(下⾯的例⼦代表设置位置0的别名修改为1)
ethercat alias -p 0 0

#设置别名地址(下⾯的例⼦代表别名0的别名修改为1)
ethercat alias -a 0 1

#以c语⾔的形式输出pdo信息
ethercat cstruct

#输出识别到的从站
ethercat slaves
0  0(别名)):0（位置）  PREOP  +  MADHT1505BA1

#输出pdo信息
ethercat pdos
```

Pour les outils supplémentaires, veuillez consulter la documentation officielle https://docs.etherlab.org/ethercat/1.5/doxyge n/index.html.

## 5. Référence pour le développement d'applications de l'IgH d'EtherCAT {#5-ethercat-igh-application-development-reference}

Après avoir alimenté les stations maître et esclave de la carte de développement, et avoir raccordé le servomoteur à la station esclave, charger le pilote sur la carte de développement et utiliser les commandes suivantes pour vérifier si la communication est normale:

```text
#输出识别到的从站
ethercat slaves

#如果通讯成功，就会显⽰出识别到的从站位置信息，别名和型号，如下：
0  0(别名)):0（位置）  PREOP  +  MADHT1505BA1

#输出pdo信息，这些pdo信息只是默认的，具体要根据需求，参考伺服驱动器⼿册来编写
ethercat pdos

#以c语⾔的形式输出pdo信息
ethercat cstruct
```

Avec les informations de base obtenues ci-dessus, vous pouvez écrire une application simple EtherCAT IgH, qui peut se référer au code dans ethercat_igh\examples\dc_user\main.c . Remplacer les informations PDO obtenues par la cstruct éthercat par les el3102_pdo_entries et el4102_pdos dans l'exemple officiel pour effectuer une simple initialisation. Le processus principal est le suivant :

![Diagramme de la source](/docs/rockchip-linux-ethercat-igh/assets/en-p015-figure-01.webp)

Voici un exemple de démo autodéveloppée par RK comme référence : Voici le diagramme topologique de la démo autodéveloppée RK :

![Diagramme de la source](/docs/rockchip-linux-ethercat-igh/assets/en-p016-figure-02.webp)

La station principale est connectée à un MADHT1505BA1 par un câble Ethernet, et le MADHT1505BA1 est connecté à un autre MADHT1505BA1 par un câble Ethernet, avec les moteurs connectés au lecteur MADHT1505BA1 à l'aide de câbles d'alimentation et de câbles encodeurs. Vous pouvez obtenir l'application de la démo auto-développée RK à partir de l'emplacement suivant:

```text
SDK/external/rk_ethercat_release/demo
```

Ceci peut être utilisé comme référence pour écrire vos propres applications personnalisées. Nous fournissons également quelques modèles de démonstration pour l'interface utilisateur de contrôle moteur, qui peut être utilisé avec les programmes de test moteur ci-dessus. Pour plus de détails, veuillez consulter:

```text
SDK/app/lvgl_demo/motor_demo
```

## 6. TSN {#6-tsn}

Actuellement, seul RK3576/RK3588 supporte la fonction TSN. Le point de soumission du code de conduite doit inclure les soumissions suivantes:

```text
commit f6349faa5303de458a0b9dc23eba1baf5d3e2fd1 (HEAD -> last, origin/master, origin/HEAD)
Author: ZiHan Huang <zack.huang@rock-chips.com>
Date:   Tue Jul 22 16:37:07 2025 +0800

    Support dual network ports

    Change-Id: I719e2271d3417c1dc3ba95dca0b0207edfc47615
    Signed-off-by: ZiHan Huang <zack.huang@rock-chips.com>
```

Les passes sur la fonction ne supportent pas dans la file d'attente est 0, il est donc nécessaire d'ouvrir la file d'attente dans le fichier de périphérique de lecteur 1, exemple: l'arc/arm64 / boot/dts/rockchip/rk3576 dtsi

```text
gmac0: ethernet@2a220000 {
    ...
    gmac0_mtl_rx_setup: rx-queues-config {
        snps,rx-queues-to-use = <2>;
        queue0 {};
        queue1 {};
    };

    gmac0_mtl_tx_setup: tx-queues-config {
        snps,tx-queues-to-use = <2>;
        queue0 {};
        queue1 {};
    };
};
```

Pour les modifications à l'application de la couche supérieure, veuillez vous référer au répertoire Code source /demo/ec_master_test_RK3568_MADHT1505BA1.c. Parmi eux, deux méthodes, est et tbs, peuvent être sélectionnées pour implémenter la fonction TSN. est : En utilisant le paramètre de configuration est_qopt, l'entrée représente la liste fermée de la file d'envoi, gate_mask=0x2 (binaire 10), intervalle=800000 indique que la file 1 est ouverte et que la file 0 est fermée à ce moment, avec une durée de 800us, tandis que gate_mask=0x1 (binaire 01) Si l'intervalle =200000, il indique que la file 1 est fermée et que la file 0 est ouverte à ce moment, avec une durée de 200us. cycle_time représente la durée de toutes les entrées, c'est-à-dire le moment où la boucle de liste fermée est exécutée. Dans l'exemple suivant, cycle_time est 1ms. "base_time" indique le moment où la première entrée est exécutée pour la première fois. activ=1 indique que la fonction est activée; Les paramètres ci-dessus peuvent être configurés par les utilisateurs en fonction de leurs besoins réels. Parmi eux, est_qopt.base_time = TIMESPEC2NS(wakeupTime) + est_qopt.cycle_time + 200000, où 200us doit être cohérent avec les entrées[1].interval Il indique que le point de temps du premier paquet de données envoyé est 200us après le cycle de sommeil, puis les paquets de données sont envoyés périodiquement par le biais de la liste fermée cycle_time.

```text
 diff --git a/demo/ec_master_test_RK3568_MADHT1505BA1.c b/demo/ec_master_test_RK3568_MADHT1505BA1.c
index 5bd3cef..d2d5559 100644
--- a/demo/ec_master_test_RK3568_MADHT1505BA1.c
+++ b/demo/ec_master_test_RK3568_MADHT1505BA1.c
@@ -22,7 +22,7 @@
 // Application parameters
 // #define FREQUENCY 250
 #define FREQUENCY 1000
-#define CLOCK_TO_USE CLOCK_MONOTONIC
+#define CLOCK_TO_USE CLOCK_REALTIME
 #define MEASURE_TIMING  1
 #define TARGET_VELOCITY        1124000 /*target velocity*/
@@ -418,14 +418,30 @@ void cyclic_task_velocity_mode()
              latency_min_ns = 0, latency_max_ns = 0,
              period_min_ns = 0, period_max_ns = 0,
              exec_min_ns = 0, exec_max_ns = 0;
+
+    ec_est_sched_entry_t est_entries[2];
+    ec_est_qopt_offload_t est_qopt;

     period_max_ns = 0;
     period_min_ns = 0xffffffff;
     latency_max_ns = 0;
     latency_min_ns = 0xffffffff;
+
+    est_entries[0].gate_mask = 0x2;
+    est_entries[0].interval = 800000;
+    est_entries[1].gate_mask = 0x1;
+    est_entries[1].interval = 200000;
+    est_qopt.num_entries = 2;
+    est_qopt.enable = 1;
+    est_qopt.entries = est_entries;
+    est_qopt.cycle_time = TIMESPEC2NS(cycletime);

     clock_gettime(CLOCK_TO_USE, &lastStartTime);
     clock_gettime(CLOCK_TO_USE, &wakeupTime);
+
+    est_qopt.base_time = TIMESPEC2NS(wakeupTime) + est_qopt.cycle_time + 200000;
+    ecrt_master_set_est(master, &est_qopt);
+
     while(app_run) {
         wakeupTime = timespec_add(wakeupTime, cycletime);
         clock_nanosleep(CLOCK_TO_USE, TIMER_ABSTIME, &wakeupTime, NULL);
```

tbs : Utilisez le paramètre de configuration tbs_qopt. enable=1 indique que la fonction tbs est activée, et file d'attente=1 indique que le tbs de file d'attente 1 est activé. La file d'attente enverra des paquets de données au point de temps correspondant en fonction du temps d'application défini par ecrt_master_application_time. Parmi eux, ecrt_master_application_time(master, TIMESPEC2NS(wakeupTime) + 200000), où 200us se réfère à l'envoi de paquets de données après 200us, et les utilisateurs peuvent le configurer par eux-mêmes. Réglez cette période après chaque cycle de sommeil pour obtenir l'envoi périodique de paquets de données.

```text
 diff --git a/demo/ec_master_test_RK3568_MADHT1505BA1.c b/demo/ec_master_test_RK3568_MADHT1505BA1.c
index 5bd3cef..46b3588 100644
--- a/demo/ec_master_test_RK3568_MADHT1505BA1.c
+++ b/demo/ec_master_test_RK3568_MADHT1505BA1.c
@@ -22,7 +22,7 @@
 // Application parameters
 // #define FREQUENCY 250
 #define FREQUENCY 1000
-#define CLOCK_TO_USE CLOCK_MONOTONIC
+#define CLOCK_TO_USE CLOCK_REALTIME
 #define MEASURE_TIMING  1
 #define TARGET_VELOCITY        1124000 /*target velocity*/
@@ -419,13 +419,21 @@ void cyclic_task_velocity_mode()
              period_min_ns = 0, period_max_ns = 0,
              exec_min_ns = 0, exec_max_ns = 0;

+    ec_tbs_qopt_offload_t tbs_qopt;
+
     period_max_ns = 0;
     period_min_ns = 0xffffffff;
     latency_max_ns = 0;
     latency_min_ns = 0xffffffff;
+
+    tbs_qopt.enable = 1;
+    tbs_qopt.queue = 1;

     clock_gettime(CLOCK_TO_USE, &lastStartTime);
     clock_gettime(CLOCK_TO_USE, &wakeupTime);
+
+    ecrt_master_set_tbs(master, &tbs_qopt);
+
     while(app_run) {
         wakeupTime = timespec_add(wakeupTime, cycletime);
         clock_nanosleep(CLOCK_TO_USE, TIMER_ABSTIME, &wakeupTime, NULL);
@@ -435,7 +443,7 @@ void cyclic_task_velocity_mode()
         // It is a good idea to use the target time (not the measured time) as
         // application time, because it is more stable.
         //
-        ecrt_master_application_time(master, TIMESPEC2NS(wakeupTime));
+        ecrt_master_application_time(master, TIMESPEC2NS(wakeupTime) + 200000);

         /*Receive process data*/
         ecrt_master_receive(master);
```

De plus, la couche d'application doit aussi synchroniser le temps du système et le temps ptp de gmac. La commande suivante est utilisée : ptp0 indique gmac0.

```text
phc2sys -s /dev/ptp0 -c CLOCK_REALTIME -O 0
```

## 7. Résultats {#7-performance}

### 7.1 Méthode d ' essai {#71-test-method}

Veuillez vous référer à la fonction cyclic_task_velocity_mode dans le code SDK/external/rk_ethercat_release/demo/ec_master_test_RK3568_MADHT1505BA1.c, qui implémente le calcul des valeurs maximales et minimales passées en cycle.

```text
static int clean_cycle = 0;//5 * 60 * FREQUENCY;
void cyclic_task_velocity_mode()
{
    static unsigned int timeout_error = 0;
    struct timespec wakeupTime, time;
    uint16_t    status;
    int8_t      opmode;
    int32_t     cur_velocity;
    bool        print = false;

    struct timespec startTime, endTime, lastStartTime = {};
    uint32_t period_ns = 0, exec_ns = 0, latency_ns = 0,
             latency_min_ns = 0, latency_max_ns = 0,
             period_min_ns = 0, period_max_ns = 0,
             exec_min_ns = 0, exec_max_ns = 0;

    period_max_ns = 0;
    period_min_ns = 0xffffffff;
    latency_max_ns = 0;
    latency_min_ns = 0xffffffff;

    clock_gettime(CLOCK_TO_USE, &lastStartTime);
    clock_gettime(CLOCK_TO_USE, &wakeupTime);
    while(app_run) {//这⾥会⼀直在循环
        wakeupTime = timespec_add(wakeupTime, cycletime);
        clock_nanosleep(CLOCK_TO_USE, TIMER_ABSTIME, &wakeupTime, NULL);

        // Write application time to master
        //
        // It is a good idea to use the target time (not the measured time) as
        // application time, because it is more stable.
        //
        ecrt_master_application_time(master, TIMESPEC2NS(wakeupTime));

        /*Receive process data*/
        ecrt_master_receive(master);
        ecrt_domain_process(domain);
        // check process data state (optional)
        check_domain_state();

        if (counter) {
            counter--;
        }else {
            counter = FREQUENCY;
            check_master_state();
            check_slave_config_states();
            /*Check process data state(optional)*/

            EC_WRITE_U16(domain_pd + control_word, 0x80);
            // EC_WRITE_U8(domain_pd + modes_of_operation, 9);
            /*Read inputs*/
            status = EC_READ_U16(domain_pd + status_word);
            opmode = EC_READ_U8(domain_pd + modes_of_operation_display);
            cur_velocity = EC_READ_S32(domain_pd + current_velocity);
            printf_debug("madht:  act velocity = %d ,  status = 0x%x, opmode = 0x%x\n",
cur_velocity,  status, opmode);
            if( (status & 0x004f) == 0x0040) {
                printf_debug("0x06\n");
                EC_WRITE_U16(domain_pd + control_word, 0x0006);
                EC_WRITE_U8(domain_pd + modes_of_operation, 9);
            }

            else if( (status & 0x006f) == 0x0021) {
                printf_debug("0x07\n");
                EC_WRITE_U16(domain_pd + control_word, 0x0007);
            }

            else if( (status & 0x006f) == 0x0023) {
                printf_debug("0x0f\n");
                EC_WRITE_U16(domain_pd + control_word, 0x000f);
                EC_WRITE_S32(domain_pd + target_velocity, TARGET_VELOCITY);
            }

            //operation enabled
            else if( (status & 0x006f) == 0x0027) {
                printf_debug("0x1f\n");
                EC_WRITE_U16(domain_pd + control_word, 0x001f);
            }
        }

        clock_gettime(CLOCK_TO_USE, &time);
        ecrt_master_sync_reference_clock_to(master, TIMESPEC2NS(time));
        ecrt_master_sync_slave_clocks(master);
        // send process data
        ecrt_domain_queue(domain);
        ecrt_master_send(master);

        clock_gettime(CLOCK_TO_USE, &startTime);
        latency_ns = DIFF_NS(wakeupTime, startTime);
        period_ns = DIFF_NS(lastStartTime, startTime);
        //exec_ns = DIFF_NS(lastStartTime, endTime);
    /* clean */
        if (clean_cycle >= (5 * 60 * 1000)) {
            clean_cycle = 0;
            period_max_ns = 0;
            period_min_ns = 0xffffffff;
            latency_max_ns = 0;
            latency_min_ns = 0xffffffff;
        }

//计算抖动最⼤最⼩值
        if (latency_ns > latency_max_ns) {
            latency_max_ns = latency_ns;
        }
        if (latency_ns < latency_min_ns) {
            latency_min_ns = latency_ns;
        }

        if (period_ns > period_max_ns) {
            period_max_ns = period_ns;
            print = true;
        }
        if (period_ns < period_min_ns) {
            period_min_ns = period_ns;
            print = true;
        }

        clean_cycle++;
        lastStartTime = startTime;
        // output timing stats
        if (print) {
            printf("period     %10u ... %10u\n",
                    period_min_ns, period_max_ns);
        //printf("exec       %10u ... %10u\n",
        //        exec_min_ns, exec_max_ns);
        printf("latency    %10u ... %10u\n",
                latency_min_ns, latency_max_ns);
        }
        print = false;
    }
}
```

Si le cycle est 1ms, la valeur maximale est la valeur maximale moins la valeur minimale, qui peut être utilisée pour évaluer les performances en temps réel de la station maître. Note : La fonction TSN étant implémentée en contrôlant le temps d'envoi de la file d'attente matérielle, lorsque la fonction tx du pilote se termine et retourne directement, le paquet de données ne sera pas envoyé immédiatement à ce moment. Par conséquent, si le calque d'application acquiert immédiatement le temps de calculer le temps de jeu après l'envoi de la fonction, il y aura une erreur relativement importante. Si vous devez afficher un jitter relativement précis dans le journal, le code correctif suivant doit être ajouté aux périphériques/stmmac/stmmac_main-6.1- ethercat.c. Si la forme d'onde de txen est observée à l'aide d'un oscilloscope, ce patch n'est pas nécessaire et il sera plus précis.

```text
diff --git a/devices/stmmac/stmmac_main-6.1-ethercat.c b/devices/stmmac/stmmac_main-6.1-ethercat.c
index d04856a..904c1eb 100644
--- a/devices/stmmac/stmmac_main-6.1-ethercat.c
+++ b/devices/stmmac/stmmac_main-6.1-ethercat.c
@@ -4628,6 +4628,11 @@ static netdev_tx_t stmmac_xmit(struct sk_buff *skb, struct net_device *dev)
        if (!priv->ecdev)
                stmmac_tx_timer_arm(priv, queue);

+       if (priv->ecdev && skb->tstamp) {
+               if ((priv->plat->est && priv->plat->est->enable) || (tx_q->tbs & STMMAC_TBS_EN))
+                       while(((readl(priv->ioaddr + 0x0114) & GENMASK(18,17)) >> 17) != 0x3)
+       }
+
        return NETDEV_TX_OK;

 dma_map_err:
```

### 7.2 Données d ' essai {#72-test-data}

Dans le cadre d'un cycle de contrôle 1ms, les données de performance pour chaque plateforme supportée sont les suivantes:

| SOC | Cycle | Délai de mise en garde | Délai de mise en garde (TSN) |
| --- | --- | --- | --- |
| Rockchip RK3588 | 1ms | 15us | 1us |
| Rockchip RK3576 | 1ms | 30us | 1us |
| Rockchip RK3568 | 1ms | 50us | N/A |
| Rockchip RK3506 | 1ms | 100us | N/A |

{% endraw %}
