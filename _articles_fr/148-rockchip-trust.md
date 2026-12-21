---
title: 'Rockchip Trust: Complete TrustZone, PSCI, Secure World et Guide PANIC'
description: 'Rockchip Trust: Complete TrustZone, PSCI, Secure World et Guide PANIC — V1.1.1'
excerpt: 'Rockchip Trust: Complete TrustZone, PSCI, Secure World et Guide PANIC'
translation_key: 148-rockchip-trust
slug: 148-rockchip-trust
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Zone de confiance
- PSCI
- OP-TEE
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Trust: Complete TrustZone, PSCI, Secure World et Guide PANIC

Les deux sources sont V1.1.1. Portée : RK3036/RK3126C/RK3288/RK322X/RK3368/RK3328/RK3399/PX30/RK3308; noyaux 3.10, 4.4 et 4.19. Référence de la plateforme ArmSoM uniquement : vérifier la carte, SoC, SDK/BSP, Trust/ATF/OP-TEE et le noyau ; aucune réclamation universelle de support de la carte. Le chinois utilise des chiffres chinois; EN/RU/DE utilise des chiffres anglais. Les journaux sont des exemples sources, et non des tests matériels; la configuration de sécurité n'a pas été modifiée.

> Les régions mémoire, les adresses d'entrée et les journaux appartiennent à des exemples sources; ne les appliquez pas aveuglément à un autre PSF. Les adresses et les valeurs de registre sont conservées. Les énoncés historiques de distribution binaire ne décrivent pas toutes les plateformes actuelles.

Préface technique : la source présente Trust comme un firmware Rockchip SDK, expliquant son rôle et sa collection d'informations sur les défaillances. Elle décrit l'accès à la source complète comme limité à certains ingénieurs internes, tout en notant explicitement les fonctions de base open-source pour RK322x/RK3328/RK3368/RK3399/PX30. Ce sont des énoncés de sources historiques, pas une garantie de disponibilité actuelle. Cet article conserve le document technique complet plutôt que de le remplacer par un résumé.

[ArmSoM Docs](https://docs.armsom.org/) · [Outils de puces](https://github.com/rockchip-linux/rkdeveloptool)

## 1. ARM TrustZone {#1-arm-trustzone}

ARM TrustZone [1] est une caractéristique de base des processeurs Cortex-A, introduite par ARM Security Extensions. Ces systèmes offrent un modèle de programmeur cohérent entre les fournisseurs, les plateformes et les applications, avec un environnement sécurisé soutenu par le matériel. TrustZone est une approche de sécurité à l'échelle du système pour les applications à haut rendement, y compris le paiement sécurisé, la gestion des droits numériques (DRM), les services d'entreprise et les services Web. Il est étroitement intégré avec Cortex-A et étendu par le bus AMBA AXI et l'IP dédié du système TrustZone, fournissant une sécurité au niveau du matériel. La mémoire sécurisée, les blocs cryptographiques, les claviers et les écrans peuvent ainsi être protégés contre les attaques logicielles. Les implémentations open-source largement utilisées comprennent le firmware ARM Trusted et OP-TEE OS [2], deux projets de firmware ARM de faible niveau; ils peuvent être combinés ou utilisés séparément.

### 1.1 Architecture du système {#11-system-architecture}

L'architecture 64 bits suivante utilise ARM TrustZone. Le système est divisé en un monde non sécurisé à gauche et un monde sécurisé à droite. Le monde sécurisé peut accéder aux ressources dans les deux; le monde non sécurisé peut accéder uniquement aux ressources non sécurisées. L'accès à des ressources sécurisées du monde non sécurisé cause des défaillances de bus matériel ou des exceptions similaires et n'obtient pas les ressources. ARM Trusted Firmware relie les deux mondes. Pour entrer dans le monde sécurisé, un processeur non sécurisé entre d'abord ARM Trusted Firmware en utilisant l'instruction ARM SMC; Secure Monitor code change son identité pour sécuriser, puis entre dans le monde sécurisé. La transition inverse fonctionne de la même manière. Le commutateur d'identité est de niveau matériel. Rockchip Trust combine ARM Trusted Firmware et OP-TEE OS, mettant en œuvre les services requis sécurisés et Secure Monitor, le cœur du changement de monde.

![Diagramme d'architecture TrustZone source anglaise](/docs/rockchip-trust/assets/en-p006-figure-01.webp)

* Diagramme d'architecture TrustZone source anglaise*

![Diagramme d'architecture TrustZone source anglaise](/docs/rockchip-trust/assets/en-p006-figure-02.webp)

* Diagramme d'architecture TrustZone source anglaise*

### 1.2 Niveaux de privilèges du processeur {#12-cpu-privilege-levels}

Le schéma suivant montre les modes de privilèges CPU avec TrustZone. Un processeur 64 bits possède EL0, EL1, EL2 et EL3; selon son monde, EL0/EL1 sont sécurisés ou non. Un processeur 32 bits a des modes Mon, Hyp, SVC, ABT, IRQ, FIQ, UND, SYS et UTILISATEUR; SVC, ABT, IRQ, FIQ, UND, SYS et UTILISATEUR ont également des variantes sécurisées/non sécurisées. Rockchip Trust peut être compris comme EL3 plus sécurisé EL1.

![Diagramme d'architecture TrustZone source anglaise](/docs/rockchip-trust/assets/en-p007-figure-01.webp)

* Diagramme d'architecture TrustZone source anglaise*

![Diagramme d'architecture TrustZone source anglaise](/docs/rockchip-trust/assets/en-p007-figure-02.webp)

* Diagramme d'architecture TrustZone source anglaise*

## 2. Confiance sur les plateformes Rockchip {#2-trust-on-rockchip-platforms}

### 2.1 Mise en œuvre {#21-implementation}

Les SoC 64 bits Rockchip décrits utilisent ARM Trusted Firmware avec OP-TEE OS; 32 bits SoC utilisent OP-TEE OS.

### 2.2 Débit de démarrage {#22-boot-flow}

Le firmware ARM Trusted décrit les étapes EL0, EL1, EL2 et EL3 et les étapes de démarrage BL1, BL2, BL31, BL32 et BL33. Sa propre source fournit BL1, BL2 et BL31. Rockchip utilise uniquement son implémentation BL31 et fournit sa propre BL1/BL2. Ainsi, ARM Trusted Firmware signifie généralement BL31 sur Rockchip, tandis que BL32 est OP-TEE OS. Cartographie vers le firmware Rockchip: Maskrom (BL1), Loader (BL2), Trust (BL31: ARM Trusted Firmware + BL32: OP-TEE OS), U-Boot (BL33). Commande de démarrage de firmware Android:

```text
Maskrom -> Loader -> Trust -> U-Boot -> kernel -> Android
```

![Diagramme d'architecture TrustZone source anglaise](/docs/rockchip-trust/assets/en-p008-figure-01.webp)

* Diagramme d'architecture TrustZone source anglaise*

### 2.3 Obtenir un micrologiciel {#23-obtaining-firmware}

La source décrit la distribution comme des binaires sans code source complet. Les binaires de fiducie sont situés dans le projet U-Boot :

```text
./tools/rk_tools/bin/rk30/
./tools/rk_tools/bin/rk31/
./tools/rk_tools/bin/rk32/
./tools/rk_tools/bin/rk33/
```

Lorsque uboot.img est construit pour une plate-forme, son trust.img est emballé dans le répertoire racine U-Boot en même temps. Un fichier ini indexe les binaires pour l'emballage trust.img. Ces fichiers ini sont dans le projet U-Boot:

```text
tools/rk_tools/RKTRUST/
```

Les développeurs peuvent également télécharger le dépôt rkbin séparé, contenant des fichiers de bin de plate-forme.

### 2.4 Permettre par le biais du SRD {#24-enabling-through-dts}

#### 2.4.1 Amandes 3.10 {#241-kernel-310}

##### 2.4.1.1 Plates-formes 32 bits {#2411-32-bit-platforms}

(1) Ajouter un noeud psci :

```text
psci {
    compatible      = "arm,psci";
    method          = "smc";
    cpu_suspend     = <0x84000001>;
    cpu_off         = <0x84000002>;
    cpu_on          = <0x84000003>;
    affinity_info   = <0x84000004>;
};
```

(2) Ajouter psci=enable à choisi ou paramètre.

```text
chosen {
    bootargs = "psci=enable vmalloc=496M cma=4M rockchip_jtag";
};
```

##### 2.4.1.2 Plates-formes 64 bits {#2412-64-bit-platforms}

(1) Ajouter un noeud psci :

```text
psci {
        compatible = "arm,psci-0.2";
        method = "smc";
};
```

(2) Ajouter la méthode d'activation = "psci"; sous le nœud cpu.

```text
cpus {
        #address-cells = <2>;
        #size-cells = <0>;

        cpu@0 {
                device_type = "cpu";
                compatible = "arm,cortex-a53", "arm,armv8";
                reg = <0x0 0x0>;
                enable-method = "psci";
                cpu-idle-states = <&CPU_SLEEP>;
        };
        cpu@1 {
                device_type = "cpu";
                compatible = "arm,cortex-a53", "arm,armv8";
                reg = <0x0 0x1>;
                enable-method = "psci";
                cpu-idle-states = <&CPU_SLEEP>;
        };
        cpu@2 {
                device_type = "cpu";
                compatible = "arm,cortex-a53", "arm,armv8";
                reg = <0x0 0x2>;
                enable-method = "psci";
                cpu-idle-states = <&CPU_SLEEP>;
        };
        cpu@3 {
                device_type = "cpu";
                compatible = "arm,cortex-a53", "arm,armv8";
                reg = <0x0 0x3>;
                enable-method = "psci";
                cpu-idle-states = <&CPU_SLEEP>;
        };

        .....
};
```

#### 2.4.2 Amandes 4.4+ {#242-kernel-44}

##### 2.4.2.1 Plates-formes 32 bits {#2421-32-bit-platforms}

Ajouter le nœud psci:

```text
psci {
        compatible = "arm,psci-1.0";
        method = "smc";
};
```

##### 2.4.2.2 Plates-formes 64 bits {#2422-64-bit-platforms}

(1) Ajouter un noeud psci :

```text
psci {
        compatible = "arm,psci-1.0";
        method = "smc";
};
```

(2) Ajouter la méthode d'activation = "psci"; sous le nœud cpu.

```text
cpus {
        #address-cells = <2>;
        #size-cells = <0>;

        cpu@0 {
                device_type = "cpu";
                compatible = "arm,cortex-a53", "arm,armv8";
                reg = <0x0 0x0>;
                enable-method = "psci";
                cpu-idle-states = <&CPU_SLEEP>;
        };
        cpu@1 {
                device_type = "cpu";
                compatible = "arm,cortex-a53", "arm,armv8";
                reg = <0x0 0x1>;
                enable-method = "psci";
                cpu-idle-states = <&CPU_SLEEP>;
        };
        cpu@2 {
                device_type = "cpu";
                compatible = "arm,cortex-a53", "arm,armv8";
                reg = <0x0 0x2>;
                enable-method = "psci";
                cpu-idle-states = <&CPU_SLEEP>;
        };
        cpu@3 {
                device_type = "cpu";
                compatible = "arm,cortex-a53", "arm,armv8";
                reg = <0x0 0x3>;
                enable-method = "psci";
                cpu-idle-states = <&CPU_SLEEP>;
        };

        .....
};
```

#### 2.4.3 Documentation sur les noyaux {#243-kernel-documentation}

La documentation sur le noyau fournit des explications à l'adresse suivante :

```text
./Documentation/devicetree/bindings/arm/psci.txt
```

### 2.5 Mémoire et durée de vie des temps de course {#25-runtime-memory-and-lifetime}

#### 2.5.1 Mémoire de l'exécution {#251-runtime-memory}

ARM Trusted Firmware fonctionne aux décalages DRAM 0M–2M, avec l'adresse d'entrée 0x10000 (64KB). OP-TEE OS fonctionne aux décalages DRAM 132M–148M, avec son adresse finale variant selon les exigences de la plateforme, et l'adresse d'entrée 0x08400000 (132M).

#### 2.5.2 Durée de vie {#252-lifetime}

Après l'initialisation, Trust reste en mémoire tout au long de son opération.

### 2.6 Sécurité {#26-security}

Avec TrustZone, le firmware est divisé entre mondes sécurisés et non-sécurisés. Sur Rockchip, Loader et Trust fonctionnent dans le monde sécurisé; U-Boot, noyau et Android fonctionnent dans le monde non-sécurisé, sauf les pilotes et applications sécurisés.

### 2.7 Fonctions {#27-functions}

#### 2.7.1 PSCI(Interface de coordination de l'État de puissance) {#271-pscipower-state-coordination-interface}

Les conceptions de SoC IC diffèrent considérablement, en particulier la gestion de l'alimentation du CPU. Les séquences logicielles spécifiques aux fournisseurs fragmentent le code du noyau et sont difficiles à unifier. Les développeurs ordinaires ont également rarement besoin de ces détails d'implémentation, qui dépendent étroitement de l'architecture CPU et de la conception IC et sont difficiles à comprendre ou à mettre en œuvre pleinement. Le noyau préfère donc déplacer la gestion de l'énergie CPU dans le firmware du fournisseur tout en conservant la politique de contrôle, rendant le code du noyau plus uniforme. Le PSCI (Power State Coordination Interface) [3] a été introduit à cette fin. Il fournit des interfaces de gestion de puissance de cœur du processeur qui utilisent les instructions ARM SMC pour entrer Trust for CPU on/off, suspendre, remettre à zéro, arrêter et autres opérations. Interfaces principales :

```text
PSCI_VERSION
PSCI_FEATURES
CPU_ON
CPU_OFF
CPU_SUSPEND
SYSTEM_SUSPEND
AFFINITY_INFO
SYSTEM_OFF
SYSTEM_RESET
......
```

Chemins de code du noyau 4.4+

```text
./arch/arm/kvm/psci.c
./arch/arm/kernel/smccc-call.S
./arch/arm64/kernel/psci.c
./arch/arm64/kernel/smccc-call.S
./drivers/firmware/psci.c
./drivers/firmware/rockchip_sip.c
```

Chemins de code du noyau 3.10

```text
./arch/arm/kernel/psci.c
./arch/arm64/kernel/psci.c
./arch/arm/mach-rockchip/psci.c
```

#### 2.7.2 Surveillance sécurisée {#272-secure-monitor}

Secure Monitor connecte les changements d'état du CPU entre les mondes sécurisés et non sécurisés. Il est implémenté en Trust; sans lui, le CPU ne pourrait pas changer d'état de sécurité et TrustZone perdrait son objectif. Entrée utilise l'instruction SMC. Le manuel ARM explique que l'exception Secure Monitor Call fait partie des Extensions de Sécurité seulement; SMC demande une fonction Secure Monitor et provoque l'entrée en mode Monitor.

#### 2.7.3 Configuration de sécurité {#273-security-configuration}

Au-delà de l'intégration Cortex-A, TrustZone s'étend sur AMBA AXI et IP dédiée du système. Les paramètres de sécurité de ces modules IP liés doivent donc être configurés, généralement en Trust.

#### 2.7.4 Protection des données sécurisées {#274-protection-of-secure-data}

La protection des données sécurisées comprend la protection du stockage pour les informations de sécurité sur le paiement sécurisé, la gestion des données, le service d'entreprise et le service Web.

## 3. Dépannage de Rockchip Trust {#3-troubleshooting-rockchip-trust}

La source décrit le firmware Trust fourni publiquement comme binaire seulement. Les options de débogage sont limitées et nécessitent souvent des outils JTAG dédiés. Les utilisateurs ordinaires ne peuvent généralement pas déboguer et résoudre eux-mêmes les défaillances de confiance, ainsi préserver l'état d'échec et recueillir suffisamment d'informations pour le responsable de la confiance. Les utilisateurs doivent reconnaître les messages de confiance, les versions de firmware et les informations PANIC.

### 3.1 Exemple de journal de démarrage {#31-boot-log-example}

```text
NOTICE:  BL31: v1.3(debug):4c793da
NOTICE:  BL31: Built : 18:13:44, Dec 25 2017
NOTICE:  BL31:Rockchip release version: v1.3
INFO:    ARM GICv2 driver initialized
INFO:    Using opteed sec cpu_context!
INFO:    boot cpu mask: 1
INFO:    plat_rockchip_pmu_init: pd status 0xe
INFO:    BL31: Initializing runtime services
INFO:    BL31: Initializing BL32
INF [0x0] TEE-CORE:init_primary_helper:337: Initializing (1.1.0-127-g27532f4 #54
Mon Dec 18 02:01:14 UTC 2017 aarch64)
INF [0x0] TEE-CORE:init_primary_helper:338: Release version: 1.4
INF [0x0] TEE-CORE:init_teecore:83: teecore inits done
INFO:    BL31: Preparing for EL3 exit to normal world
INFO:    Entry point address = 0x200000
INFO:    SPSR = 0x3c9
```

### 3.2 Identification des messages de journal {#32-identifying-log-messages}

En dehors des messages de démarrage, ARM Trusted Firmware utilise généralement ce format d'exécution sans horodatage:

```text
INFO: *********
```

Format OP-TEE OS, sans chronomètre:

```text
INF [0x0] TEE-CORE: *********
```

### 3.3 Identification des versions de micrologiciels {#33-identifying-firmware-versions}

Version du Firmware fiable ARM: 4c793da.

```text
NOTICE:  BL31: v1.3(debug):4c793da
```

OP-TEE OS version: 27532f4 (ignorer le g de tête).

```text
INF [0x0] TEE-CORE:init_primary_helper:337: Initializing (1.1.0-127-g27532f4 #54
Mon Dec 18 02:01:14 UTC 2017 aarch64)
```

### 3.4 Identification des messages PANIC {#34-identifying-panic-messages}

#### 3.4.1 Panne de ARM confiance en le firmware {#341-arm-trusted-firmware-panic}

```text
Unhandled Exception in EL3.
x30 =           0x00000000ff00fff0
x0 =            0x00000000000101c0
x1 =            0x0000000000000000
x2 =            0x0000000000000000
x3 =            0x0000000000000000
x4 =            0x0000000000cd383b
x5 =            0x0000000000080001
x6 =            0x0000000080803520
x7 =            0x00000000000342a0
x8 =            0x00000000000101c0
x9 =            0x0000000000000000
x10 =           0x0000000000000000
x11 =           0x0000000000000000
x12 =           0x0000000000000001
x13 =           0x00000000000101b8
x14 =           0x000000000001a950
x15 =           0x0000000000000000
x16 =           0x00000000000101c0
x17 =           0x0000000000000000
x18 =           0x0000000000000000
x19 =           0x0000000000000000
x20 =           0x0000000040000000
x21 =           0x0000000000000040
x22 =           0x00000000000305b0
x23 =           0x000000000001016c
x24 =           0x00000000000101c0
x25 =           0x0000000000000000
x26 =           0x0000000000000000
x27 =           0x0000000000000000
x28 =           0x0000000000035bf8
x29 =           0x0000000000000000
scr_el3 =       0x00000000000101c0
sctlr_el3 =     0x0000000000000000
cptr_el3 =      0x0000000000000000
tcr_el3 =       0x0000000000000000
daif =          0x0000000000000238
mair_el3 =      0x0000000000cd383b
spsr_el3 =      0x0000000000000000
elr_el3 =       0x0000000080803520
ttbr0_el3 =     0x00000000000101c0
esr_el3 =       0x0000000000000000
far_el3 =       0x0000000000000000
spsr_el1 =      0x00000000000101c0
elr_el1 =       0x0000000000000000
spsr_abt =      0x0000000000000000
......
```

#### 3.4.2 Panacée OP-TEE OS {#342-op-tee-os-panic}

```text
core data-abort at address 0xc121b16c

 fsr 0x00000805  ttbr0 0x6847446a  ttbr1 0x6847006a  cidr 0x2
 cpu #0          cpsr 0x200001d1
 r0 0x20068000      r4 0x68407195    r8 0x00000000   r12 0x00000000
 r1 0x00000049      r5 0x6848068b    r9 0x6840a3bd    sp 0xc121b1a4
 r2 0x6848068c      r6 0x6848068c   r10 0x684808cc    lr 0x684296a6
 r3 0x0000001f      r7 0x00000001   r11 0x68404f9d    pc 0x6840041c

ERR [0x0] TEE-CORE:tee_pager_handle_fault:125: Unexpected page fault! Trap CPU
PANIC: tee_pager_handle_fault core/arch/arm/include/mm/tee_pager.h:126
```

## 4. Annexe: références {#4-appendix-references}

[0] Téléchargements en open-source:

Firmware fiable ARM:https://github.com/ARM-software/arm-trusted-firmware

OP-TEE OS:https://github.com/OP-TEE/optee_os

[1] ARM TrustZone:

https://www.arm.com/products/security-on-arm/trustzone

https://developer.arm.com/technologies/trustzone

[2] Site Web OP-TEE: https://www.op-tee.org/

[3] PSCI:http://infocenter.arm.com/help/topic/com.arm.doc.den0022c/DEN0022C_Power_State_Coordination_Interface.pdf "Interface de coordination de l'État de puissance PDD (ARM DEN 0022C)"

{% endraw %}
