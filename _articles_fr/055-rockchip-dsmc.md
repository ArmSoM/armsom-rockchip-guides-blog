---
title: 'Guide du développeur Rockchip DSMC : DTS, PSRAM, bus local, accès mémoire et débogage'
description: 'Référence Rockchip DSMC complète : pilote et DTS, accès au noyau et à l''espace utilisateur, espaces d''adressage PSRAM/Local Bus, interaction FIFO/registre et débogage.'
translation_key: 055-rockchip-dsmc
slug: 055-rockchip-dsmc
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- Rockchip
- DSMC
keywords: ArmSoM Rockchip DSMC
excerpt: 'Référence Rockchip DSMC complète : pilote et DTS, accès au noyau et à l''espace utilisateur, espaces d''adressage PSRAM/Local Bus, interaction FIFO/registre et débogage.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide du développeur Rockchip DSMC : DTS, PSRAM, bus local, accès mémoire et débogage

Cette référence technique complète suit Rockchip V1.2.0. La portée source est RK3576 / RK3506 / RV1126B, noyau 6.10. C'est une référence de plate-forme ArmSoM: vérifier la configuration réelle du tableau, la branche SoC, SDK/BSP, le noyau et le périphérique. Aucune validation matérielle au niveau du tableau n'a été effectuée; la prise en charge de chaque tableau ArmSoM n'est pas implicite.

Le chinois suit le PDF chinois de 17 pages ; L'anglais suit le PDF anglais de 19 pages et le russe traduit entièrement son texte technique. Le chinois utilise des chiffres de source chinoise ; L'anglais et le russe utilisent des chiffres PDF en anglais, y compris toutes les étiquettes d'interface utilisateur chinoise présentes dans ces originaux. Les conflits de sources et les réparations d'extraction sont enregistrés dans les [notes éditoriales](/docs/rockchip-dsmc/EDITORIAL-NOTES.md). Les commentaires et la sortie du code conservent leur langue source.

**Risque opérationnel :** Les mappages DSMC, l'accès direct à la mémoire et le DMA peuvent provoquer des exceptions de bus, une perte de données ou un échec de démarrage. Les adresses, les horaires et le code sont conservés à titre d'exemples de sources ; Vérifiez le schéma réel, la capacité de l'esclave, la séquence d'alimentation/initialisation et le SDK. Le noyau source 6.10 n'est pas modifié silencieusement vers une autre version. Les problèmes de code nécessitant une vérification sont enregistrés dans les notes éditoriales. Aucune lecture ou écriture matérielle n'a été exécutée.

Ressources officielles : [ArmSoM](https://docs.armsom.org/)、[Rockchip Linux](https://github.com/rockchip-linux)。

| SoC | Noyau |
|---|---|
| RK3576 / RK3506 / RV1126B | noyau 6.10 |

<!-- Source EN PDF p.4, block 0 -->

## 1. Terminologie {#1-terminology}

<!-- Source EN PDF p.4, block 1 -->

DSMC : Contrôleur de mémoire série à double débit de données.

<!-- Source EN PDF p.4, block 2 -->

PSRAM : Mémoire vive pseudo-statique.

<!-- Source EN PDF p.4, block 3 -->

DPRAM : mémoire à accès aléatoire à double port.

<!-- Source EN PDF p.4, block 4 -->

## 2. Aperçu général {#2-overview}

<!-- Source EN PDF p.4, block 5 -->

Le contrôleur de mémoire série à double débit de données (DSMC) offre une bande passante élevée avec moins de broches grâce au multiplexage temporel des lignes de commande, d'adresse et de données, les données étant transmises sur les fronts montants et descendants. La largeur des données prend en charge x8, x16 et jusqu'à 4 sélections de puces. Le protocole prend en charge Hyperbus PSRAM, Xccela PSRAM et le bus local. Si vous utilisez le protocole de bus local, l'appareil esclave doit utiliser le modèle esclave conçu par Rockchips ou un appareil avec un protocole de transmission similaire. Si vous utilisez les protocoles HYPERBUS PSRAM ou XCCELA PSRAM, le périphérique esclave prend en charge les puces PSRAM de fabricants tels que Winbond, AP Memory, Cypress et ISSI.

<!-- Source EN PDF p.4, block 6 -->

## 3. Pilote DSMC {#3-dsmc-driver}

<!-- Source EN PDF p.4, block 7 -->

### 3.1 Fichiers du pilote {#31-driver-files}

<!-- Source EN PDF p.4, block 8 -->

Emplacements des fichiers du pilote DSMC :

<!-- Source EN PDF p.4, block 9 -->

```text
drivers/memory/rockchip/dsmc-host.c /* Main driver program */
drivers/memory/rockchip/dsmc-controller.c /* The DSMC controller behavior configuration */
drivers/memory/rockchip/dsmc-lb-device.c /* The DSMC Local bus device */
```

<!-- Source EN PDF p.4, block 10 -->

### 3.2 Configuration DTS {#32-dts-configuration}

<!-- Source EN PDF p.4, block 11 -->

```text
    dsmc: dsmc@2a280000 {
        ...
        clock-frequency = <100000000>; /* DSMC interface frequency */
        ...
        /* Slave device properties */
        slave {
            rockchip,dqs-dll = <0x20 0x20 /* DQS0, DQS1 DLL delay for slave device cs0
*/
                   0x20 0x20 /* DQS0, DQS1 DLL delay for slave device cs1
*/
                   0x20 0x20 /* DQS0, DQS1 DLL delay for slave device cs2
*/
                   0x20 0x20>; /* DQS0, DQS1 DLL delay for slave device cs3
*/
            /*
             * rockchip,ranges: Base address and size of DSMC access to slave device memory;
             * If different CS have different memory space sizes, configure the largest.
             * rockchip,ranges = <0x0 0x10000000 0x0 0x2000000> means that if the slave is
             * PSRAM, allocate 0x2000000 memory size for each CS;
             * If the slave is Local Bus, allocate 0x2000000 memory size for each region
             */
            rockchip,ranges = <0x0 0x10000000 0x0 0x2000000>;
            rockchip,slave-dev = <&dsmc_slave>;
        };
    };
    dsmc_slave: dsmc_slave {
        compatible = "rockchip,dsmc-slave";
        rockchip,clk-mode = <0>; /* Clock mode, only for Local bus */
        status = "disabled";
        /*
         * Enable the corresponding slave device cs nodes when the slave
         * device is PSRAM (Hyperbus Psram or Xccela Psram).
         */
        psram {
            /*
             * When using PSRAM, there is no need to specify the bit width as
             * the driver automatically adapts it.
             */
            psram0 {
                status = "disabled"; /* If the slave device cs0 is PSRAM, change to "okay"
*/
            };
            psram1 {
                status = "disabled"; /* If the slave device cs1 is PSRAM, change to "okay"
*/
            };
            psram2 {
                status = "disabled"; /* If the slave device cs2 is PSRAM, change to "okay"
*/
            };
            psram3 {
                status = "disabled"; /* If the slave device cs3 is PSRAM, change to "okay"
*/
            };
        };
        /* Enable and configure the corresponding nodes if the slave is a Local bus device
*/
        lb-slave {
            rockchip,io-width = <16>; /* The data width of the local bus slave */
            dsmc_lb_slave0: lb-slave0 {
                rockchip,mtr-timing = <1 0 0 0 0 0 2 2>; /* The core timing, modifiable
according to slave design */
                rockchip,int-en = <0x0>; /* The current cs uses the interrupt sequence
number on the pin */
                status = "disabled";/* If the cs0 slave is a Local bus, change to "okay" */
                dsmc_p0_region: region {
                    dsmc_p0_region0: region0 {/* Attributes of this slave region0 */
                        rockchip,attribute = "Merged FIFO";/* The region0 is merged FIFO */
                        rockchip,ca-addr-width = <0>;/* CA transfer format, 0: 32bit, 1:
16bit */
                        rockchip,dummy-clk-num = <1>;/* Write transfer dummy clk cycle
number */
                        rockchip,cs0-be-ctrled = <0>;/* cs0 is controlled by cs1, cs2, cs3
*/
                        rockchip,cs0-ctrl = <0>; /* cs0 controls cs1, cs2, cs3 */
                        status = "disabled";
                    };
                    dsmc_p0_region1: region1 {/* Attributes of this slave region1 */
                        rockchip,attribute = "No-Merge FIFO";/* region1 is unmerged FIFO */
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p0_region2: region2 {/* Attributes of this slave region2 */
                        rockchip,attribute = "DPRA";/* region2 is DPRAM */
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p0_region3: region3 {/* Attributes of this slave region3 */
                        rockchip,attribute = "Register";/* region3 is register */
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                };
            };
            dsmc_lb_slave1: lb-slave1 {
                rockchip,mtr-timing = <1 0 0 0 0 0 2 2>; /* The core timing, modifiable
according to slave design */
                rockchip,int-en = <0x1>; /* The current cs uses the interrupt sequence
number on the pin */
                status = "disabled";/* If cs1 slave is a Local bus, change to "okay" */
                dsmc_p1_region: region {
                    dsmc_p1_region0: region0 {
                        rockchip,attribute = "Merged FIFO";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p1_region1: region1 {
                        rockchip,attribute = "No-Merge FIFO";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p1_region2: region2 {
                        rockchip,attribute = "DPRA";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p1_region3: region3 {
                        rockchip,attribute = "Register";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                };
            };
            dsmc_lb_slave2: lb-slave2 {
                rockchip,mtr-timing = <1 0 0 0 0 0 2 2>; /* The core timing, modifiable
according to slave design */
                rockchip,int-en = <0x2>; /* The current cs uses the interrupt sequence
number on the pin */
                status = "disabled";/* If cs2 slave is a Local bus, change to "okay" */
                dsmc_p2_region: region {
                    dsmc_p2_region0: region0 {
                        rockchip,attribute = "Merged FIFO";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p2_region1: region1 {
                        rockchip,attribute = "No-Merge FIFO";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p2_region2: region2 {
                        rockchip,attribute = "DPRA";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p2_region3: region3 {
                        rockchip,attribute = "Register";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                };
            };
            dsmc_lb_slave3: lb-slave3 {
                rockchip,mtr-timing = <1 0 0 0 0 0 2 2>; /* The core timing, modifiable
according to slave design */
                rockchip,int-en = <0x3>; /* The current cs uses the interrupt sequence
number on the pin */
                status = "disabled";/* If cs3 slave is a Local bus, change to "okay" */
                dsmc_p3_region: region {
                    dsmc_p3_region0: region0 {
                        rockchip,attribute = "Merged FIFO";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p3_region1: region1 {
                        rockchip,attribute = "No-Merge FIFO";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p3_region2: region2 {
                        rockchip,attribute = "DPRA";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p3_region3: region3 {
                        rockchip,attribute = "Register";
                    rockchip,ca-addr-width = <0>;
                    rockchip,dummy-clk-num = <1>;
                    rockchip,cs0-be-ctrled = <0>;
                    rockchip,cs0-ctrl = <0>;
                    status = "disabled";
                };
            };
        };
    };
};
```

<!-- Source EN PDF p.9, block 21 -->

En fonction du type de périphérique esclave réel, l'utilisateur doit activer le nœud correspondant. Pour les appareils PSRAM, le nœud psramx correspondant doit être activé en fonction du nombre séquentiel de CS connecté au PCB. Qu'il s'agisse d'Hyperbus ou de Xcella PSRAM, il sera automatiquement détecté par le pilote. Lorsque le périphérique esclave est un esclave DSMC conçu par RK, le nœud lb_slavex correspondant doit être activé en fonction du numéro séquentiel du CS connecté au PCB. De plus, la configuration de la région correspondante doit être modifiée en fonction des attributs du périphérique esclave. Le paramètre en mode clk contrôle les trois comportements de l'horloge supportée : le mode clk = 0 indique aucune horloge pendant le niveau CS, mais l'horloge est présente pendant le niveau CS bas ; le mode clk = 1 indique que l'horloge est toujours présente indépendamment des changements CS, permettant au périphérique esclave de l'utiliser comme horloge de référence. Cependant, dans ce mode, le fonctionnement à haute fréquence n'est pas possible et divers paramètres de synchronisation réglables en courant alternatif ne sont pas disponibles. Le mode clk = 2 indique qu'il y a une horloge pendant les niveaux élevés et bas de CS, mais plusieurs horloges seront désactivées avant et après le bord de transition CS.

<!-- Source EN PDF p.9, block 22 -->

Pour le périphérique de bus local, l'espace mémoire est le suivant :

<!-- Source EN PDF p.9, block 23 -->

![Chiffre technique source — PDF 9](/docs/rockchip-dsmc/assets/en-p09-figure1.webp)

Transcription modifiable de la figure :

| Région | CS0 | CS1 | CS2 | CS3 |
|---|---|---|---|---|
| 0 | FIFO (fusionné) | FIFO (fusionné) | FIFO (fusionné) | FIFO (fusionné) |
| 1 | FIFO (non fusionné) | FIFO (non fusionné) | FIFO (non fusionné) | FIFO (non fusionné) |
| 2 | DPRA | DPRA | DPRA | DPRA |
| 3 | S'inscrire | S'inscrire | S'inscrire | S'inscrire |

<!-- Source EN PDF p.9, block 24 -->

L'espace d'accès de sélection de puce (CS) de chaque périphérique esclave peut être divisé en 1, 2 ou 4 régions (réparties également). Seul l'attribut « statut » correspondant de la région doit être activé dans le fichier Device Tree Source (DTS).

<!-- Source EN PDF p.9, block 25 -->

Pour la propriété rockchip,ranges, telle que rockchip,ranges = `<0x0 0x10000000 0x0 0x2000000>`, elle configure l'adresse de départ et la taille de l'espace mémoire dans le périphérique esclave. La signification de ces valeurs varie selon le type de périphérique.

<!-- Source EN PDF p.10, block 26 -->

Si l'esclave est PSRAM, la propriété rockchip,range configure la taille de l'espace CS maximum. La division de l'espace mémoire pour chaque CS est la suivante:

<!-- Source EN PDF p.10, block 27 -->

![Chiffre technique source — PDF 10](/docs/rockchip-dsmc/assets/en-p10-figure1.webp)

Transcription modifiable de la figure :

| CS | Limite de départ | Limite suivante |
|---|---|---|
| cs0 | 0x10000000 | 0x12000000 |
| cs1 | 0x12000000 | 0x14000000 |
| cs2 | 0x14000000 | 0x16000000 |
| cs3 | 0x16000000 | 0x18000000 |

<!-- Source EN PDF p.10, block 28 -->

Si l'esclave est le bus local, la propriété rockchip,ranges configure la taille de l'espace régional maximum. Pour ne permettre que les régions du Registre et de la zone de fusion-FIFO 2, la division spatiale régionale pour chaque CS est la suivante:

<!-- Source EN PDF p.10, block 29 -->

![Chiffre technique source — PDF 10](/docs/rockchip-dsmc/assets/en-p10-figure2.webp)

Transcription modifiable de la figure :

| CS | Région | Limite de départ | Limite suivante |
|---|---|---|---|
| cs0 | fusionné-FIFO | 0x10000000 | 0x12000000 |
| cs0 | S'inscrire | 0x12000000 | 0x14000000 |
| cs1 | fusionné-FIFO | 0x14000000 | 0x16000000 |
| cs1 | S'inscrire | 0x16000000 | 0x18000000 |
| cs2 | fusionné-FIFO | 0x18000000 | 0x1a000000 |
| cs2 | S'inscrire | 0x1a000000 | 0x1c000000 |
| cs3 | fusionné-FIFO | 0x1c000000 | 0x1e000000 |
| cs3 | S'inscrire | 0x1e000000 | 0x20000000 |

<!-- Source EN PDF p.11, block 30 -->

### 3.3Configuration du noyau {#33-kernel-configuration}

<!-- Source EN PDF p.11, block 31 -->

```text
Symbol: ROCKCHIP_DSMC [=y]
       │
  │ Type : bool
       │
  │ Prompt: Rockchip DSMC(Double Data Rate Serial Memory Controller) driver
       │
  │ Depends on: MEMORY [=y]
       │
  │ Location:
       │
  │ -> Device Drivers
       │
  │ -> Memory Controller drivers (MEMORY [=y])
       │
  │ -> Rockchip DSMC(Double Data Rate Serial Memory Controller) driver (ROCKCHIP_DSMC
[=y])│
```

<!-- Source EN PDF p.11, block 32 -->

## 4. Accès en mode noyau au DSMC {#4-kernel-mode-access-to-dsmc}

<!-- Source EN PDF p.11, block 33 -->

### 4.1 Invocation de l'interface du pilote {#41-driver-interface-invocation}

<!-- Source EN PDF p.11, block 34 -->

Le pilote DSMC dans drivers/memory/rockchip/dsmc-host.c implémente les interfaces d'accès suivantes :

<!-- Source EN PDF p.11, block 35 -->

```text
struct rockchip_dsmc_device *rockchip_dsmc_find_dev(void);
static struct dsmc_ops rockchip_dsmc_ops = {
    .read = dsmc_read,
    .write = dsmc_write,
    .copy_from = dsmc_copy_from,
    .copy_from_state = dsmc_copy_from_state,
    .copy_to = dsmc_copy_to,
    .copy_to_state = dsmc_copy_to_state,
};
```

<!-- Source EN PDF p.12, block 36 -->

En appelant la fonction rockchip_dsmc_find_device_by_compat() , le périphérique DSMC est recherché et les paramètres privés de ce périphérique sont obtenus. L'accès CPU et DMA au périphérique esclave DSMC est implémenté par dsmc_dev.ops . Les ops->read et ops->write sont utilisés pour lire et écrire les opérations du processeur dans l'espace mémoire du périphérique esclave DSMC. L'ops->copy_from est utilisé pour la lecture de DMA à partir de la mémoire du périphérique esclave et écrire à la mémoire de l'hôte. L'ops->copy_to est utilisé pour la lecture de DMA à partir de la mémoire du périphérique esclave.

<!-- Source EN PDF p.12, block 37 -->

```text
static void test(void)
{
    u32 cs;
    struct rockchip_dsmc_device *dsmc_dev;
    dsmc_dev = rockchip_dsmc_find_device_by_compat(rockchip_dsmc_get_compat(0));
    if (dsmc_dev == NULL){
        printk("error: can not find dsmc device\n");
        return 0;
    }
    for (cs = 0; cs < DSMC_MAX_SLAVE_NUM; cs++) {
        if (dsmc_dev->dsmc.cfg.cs_cfg[i].device_type == DSMC_UNKNOWN_DEVICE)
            continue;
        dsmc_dev->ops->write(dsmc_dev, cs, 0, test_addr, test_data);
        /* TODO */
    }
}
```

<!-- Source EN PDF p.12, block 38 -->

### 4.2 Accès direct {#42-direct-access}

<!-- Source EN PDF p.12, block 39 -->

Le processeur ou le maître peut accéder directement à l'espace mémoire de l'esclave DSMC (prenant en charge l'accès aux adresses aléatoires pour les octets, les demi-mots et les mots ; prenant en charge les méthodes de mappage pouvant être mises en cache, non mises en cache et combinées en écriture).

<!-- Source EN PDF p.12, block 40 -->

## 5. Mode utilisateur Accès au DSMC {#5-user-mode-access-to-dsmc}

<!-- Source EN PDF p.12, block 41 -->

### 5.1 Accès via des nœuds spécifiques {#51-access-through-specific-nodes}

<!-- Source EN PDF p.12, block 42 -->

Dans le cas d'un Bus local activé, le pilote DSMC créera 4 nœuds de puces de périphérique de sélection d'esclaves (CS) sous /dev/dsmc/ , et sous chaque CS, 4 régions de mémoire seront créées, chaque attribut correspondant aux descriptions dans le DTS. S'il est nécessaire d'accéder au FIFO fusionné, il correspond à la région 0 et le nœud correspondant de la région sous le CS respectif doit être exploité. Le processus est le suivant :

<!-- Source EN PDF p.12, block 43 -->

1\. Utilisez l'interface open() pour ouvrir le nœud de périphérique de région correspondant et obtenir le descripteur de fichier.

<!-- Source EN PDF p.12, block 44 -->

2\. Utilisez l'appel système mmap() pour mapper la mémoire du périphérique de région susmentionnée dans l'espace d'adressage du processus et obtenir l'adresse mappée.

<!-- Source EN PDF p.12, block 45 -->

3\. Lire et écrire la mémoire de l'appareil.

<!-- Source EN PDF p.12, block 46 -->

4\. Utilisez munmap() pour démapper la mémoire.

<!-- Source EN PDF p.13, block 47 -->

5\. Utilisez close() pour fermer le descripteur de fichier.

<!-- Source EN PDF p.13, block 48 -->

L'exemple de code est le suivant :

<!-- Source EN PDF p.13, block 49 -->

```text
device_name = "/dev/dsmc/cs0/region0"
wantbytes = 0x200000;
memfd = open(device_name, O_RDWR | O_SYNC);
if (memfd == -1) {
    fprintf(stderr, "failed to open %s for physical memory: %s\n",
        device_name, strerror(errno));
    exit(EXIT_FAILURE);
}
/*
 * Open the file with O_SYNC flag and MAP_LOCKED flag to make the
 * memory space uncached for mmap operation.
 */
buf = (void volatile *) mmap(0, wantbytes, PROT_READ | PROT_WRITE,
                                 MAP_SHARED | MAP_LOCKED, memfd,
                                 0x0);
if (buf == MAP_FAILED) {
        fprintf(stderr, "failed to mmap %s for physical memory: %s\n",
                device_name, strerror(errno));
        exit(EXIT_FAILURE);
}
bufsize = wantbytes;
halflen = bufsize / 2;
count = halflen / sizeof(u32);
bufa = (u32v *) buf;
bufb = (u32v *) ((size_t) buf + halflen);
test_dsmc(bufa, bufb, count);/* Read or write DSMC slave memory */
if (munmap((void*)buf, wantbytes) == -1) {
    perror("munmap");
    close(memfd);
    exit(EXIT_FAILURE);
}
close(memfd);
```

<!-- Source EN PDF p.13, block 50 -->

### 5.2 Accès direct {#52-direct-access}

<!-- Source EN PDF p.13, block 51 -->

Le CPU peut accéder directement à l'espace mémoire esclave DSMC maped par dev/mem . Par exemple, sur RK3576, utilisez la commande io pour accéder à la région0 de la mémoire esclave DSMC: io -4 0x10000000 .

<!-- Source EN PDF p.14, block 52 -->

## 6. Dotation de mémoire d'esclave DSMC {#6-dsmc-slave-memory-allocation}

<!-- Source EN PDF p.14, block 53 -->

L'allocation de l'espace mémoire pour les esclaves DSMC est contrôlée par l'attribut rockchip,ranges, qui configure l'adresse de départ et la taille de l'espace mémoire de l'appareil.

<!-- Source EN PDF p.14, block 54 -->

### 6.1 PSRAM {#61-psram}

<!-- Source EN PDF p.14, block 55 -->

Par exemple, si vous configurez la carte, ranges = `<0x0 0x10000000 0x0 0x2000000>`; et l'esclave est PSRAM, la configuration des plages représente la taille de l'espace CS (Chip Select) maximum. Pour le contrôleur DSMC, chaque esclave a la même capacité. Si différents esclaves sont peuplés de PSRAM de capacités différentes, il est important de prêter attention aux limites lors de leur accès. L'allocation de l'espace mémoire pour chaque esclave est la suivante:

<!-- Source EN PDF p.14, block 56 -->

![Chiffre technique source — PDF 14](/docs/rockchip-dsmc/assets/en-p14-figure1.webp)

Transcription modifiable de la figure :

| CS | Limite de départ | Limite suivante |
|---|---|---|
| cs0 | 0x10000000 | 0x12000000 |
| cs1 | 0x12000000 | 0x14000000 |
| cs2 | 0x14000000 | 0x16000000 |
| cs3 | 0x16000000 | 0x18000000 |

<!-- Source EN PDF p.14, block 57 -->

Remarque : En théorie, DSMC prend en charge différents esclaves avec PSRAM de différents fabricants, permettant différentes capacités. Cependant, la largeur de bits (x8 ou x16) des différents esclaves doit être la même.

<!-- Source EN PDF p.14, block 58 -->

### 6.2 Autobus locaux {#62-local-bus}

<!-- Source EN PDF p.14, block 59 -->

Si l'esclave est le bus local, chaque esclave a également la même capacité pour le contrôleur DSMC. Chaque esclave peut être divisé en 1, 2 ou 4 régions, chaque région ayant des attributs tels que DPRAM, Register, FIFO fusionné et FIFO non fusionné. Si les capacités réelles des régions de chaque esclave sont différentes, il convient de prêter attention aux frontières lors de l'accès à celles-ci.

<!-- Source EN PDF p.15, block 60 -->

![Chiffre technique source — PDF 15](/docs/rockchip-dsmc/assets/en-p15-figure1.webp)

Transcription modifiable de la figure :

| Région | CS0 | CS1 | CS2 | CS3 |
|---|---|---|---|---|
| 0 | FIFO (fusionné) | FIFO (fusionné) | FIFO (fusionné) | FIFO (fusionné) |
| 1 | FIFO (non fusionné) | FIFO (non fusionné) | FIFO (non fusionné) | FIFO (non fusionné) |
| 2 | DPRA | DPRA | DPRA | DPRA |
| 3 | S'inscrire | S'inscrire | S'inscrire | S'inscrire |

<!-- Source EN PDF p.15, block 61 -->

Pour le bus local, la configuration de la carte et des plages représente la taille de l'espace maximal de la région.

<!-- Source EN PDF p.15, block 62 -->

Si l'esclave a 2 régions activées, la taille de chaque région est déterminée par le DTS (Device Tree Source) avec carte, plages = 0x0 0x10000000 0x0 0x2000000 pour le noeud DSMC du périphérique esclave. L'attribution de l'espace mémoire pour chaque région de chaque CS est la suivante :

<!-- Source EN PDF p.15, block 63 -->

![Chiffre technique source — PDF 15](/docs/rockchip-dsmc/assets/en-p15-figure2.webp)

Transcription modifiable de la figure :

| CS | Région | Limite de départ | Limite suivante |
|---|---|---|---|
| cs0 | fusionné-FIFO | 0x10000000 | 0x12000000 |
| cs0 | S'inscrire | 0x12000000 | 0x14000000 |
| cs1 | fusionné-FIFO | 0x14000000 | 0x16000000 |
| cs1 | S'inscrire | 0x16000000 | 0x18000000 |
| cs2 | fusionné-FIFO | 0x18000000 | 0x1a000000 |
| cs2 | S'inscrire | 0x1a000000 | 0x1c000000 |
| cs3 | fusionné-FIFO | 0x1c000000 | 0x1e000000 |
| cs3 | S'inscrire | 0x1e000000 | 0x20000000 |

<!-- Source EN PDF p.16, block 64 -->

## 7. DSMC Interaction des données de bus local entre l'hôte et l'esclave {#7-dsmc-local-bus-data-interaction-between-the-host-and-slave}

<!-- Source EN PDF p.16, block 65 -->

### 7.1 FIFO {#71-fifo}

<!-- Source EN PDF p.16, block 66 -->

Lorsque le DSMC utilise le protocole de bus local et est connecté à un esclave conçu par Rockchips, l'esclave dispose d'un FIFO. Lors de l'accès à une région avec les attributs "merged-FIFO" ou "un-merged FIFO", les données transmises depuis l'hôte passent par le FIFO et sont ensuite écrites dans la mémoire de l'esclave, telle que DDR ou SRAM. Ce FIFO n'est pas visible, et pour l'hôte DSMC, l'espace mémoire de la DDR ou de la SRAM de l'esclave est considéré comme l'espace mémoire de l'esclave. Toutes les données écrites via DSMC seront finalement écrites dans la mémoire de l'esclave. Il est important de gérer l'espace mémoire de l'esclave et d'assurer la cohérence des données lors de son utilisation.

<!-- Source EN PDF p.16, block 67 -->

### 7.2 S'inscrire {#72-register}

<!-- Source EN PDF p.16, block 68 -->

Lorsque le DSMC utilise le protocole de bus local et qu'il est connecté à un esclave conçu par rockchips, il existe un registre appelé "SLAVE_CSR Register". Lorsqu'il accède à une région avec l'attribut "Registre", il se réfère à l'accès à ce segment du registre SLAVE_CSR. Ce segment peut être utilisé pour un échange rapide d'informations entre l'hôte et l'esclave.

<!-- Source EN PDF p.16, block 69 -->

Les registres disponibles pour l’échange d’informations :

<!-- Source EN PDF p.16, block 70 -->

![Chiffre technique source — PDF 16](/docs/rockchip-dsmc/assets/en-p16-figure1.webp)

Transcription modifiable de la figure :

| APP_CONx | LBC_CONx |
|---|---|
| APP_CON0 | LBC_CON0 |
| APP_CON1 | LBC_CON1 |
| ... | ... |
| APP_CON14 | LBC_CON14 |
| APP_CON15 | LBC_CON15 |

<!-- Source EN PDF p.16, block 71 -->

Parmi eux, les registres APP_CONx ont lu et écrit les permissions pour l'esclave, tandis que l'hôte n'a lu que les permissions. Les registres LBC_CONx ont lu les permissions pour l'esclave, tandis que l'hôte a lu et écrit les permissions.

<!-- Source EN PDF p.16, block 72 -->

Lorsque l'hôte écrit dans les registres LBC_CONx, il déclenche une interruption host2slave au CPU de l'esclave, qui est utilisé pour traiter les données transmises à partir de l'hôte.

<!-- Source EN PDF p.16, block 73 -->

Lorsque l'esclave écrit aux registres APP_CONx, il déclenche une interruption de l'serveur2host via la pin INT, qui est ensuite reçue par l'hôte. Le processeur de l'hôte peut également répondre à l'interruption et récupérer les données transmises de l'esclave. Après réception du signal INT, DSMC peut également lancer une demande matérielle DMA pour démarrer le transfert de données (DMA doit être configuré à l'avance).

<!-- Source EN PDF p.16, block 74 -->

Scénario typique 1

<!-- Source EN PDF p.16, block 75 -->

L'hôte écrit des informations aux registres LBC_CONx, déclenchant une interruption host2slave. L'esclave lit les informations des registres LBC_CONx. L'esclave écrit des informations aux registres APP_CONx, déclenchant une interruption esclave2host. L'hôte lit les informations des registres APP_CONx.

<!-- Source EN PDF p.16, block 76 -->

Scénario typique 2

<!-- Source EN PDF p.17, block 77 -->

Après la configuration des DSMC et DMA du côté hôte, l'hôte avise l'esclave en écrivant aux registres LBC_CONx. L'esclave écrit ensuite aux registres APP_CONx pour renvoyer un signal valide à l'hôte par l'intermédiaire de la pin INT. Après réception de ce signal, l'hôte DSMC lance une demande matérielle DMA pour démarrer le transfert de données.

<!-- Source EN PDF p.17, block 78 -->

Remarque : APP_CON15 et LBC_CON15 sont déjà en service. Le pilote DSMC pour la requête matérielle DMA a été implémenté. Lorsque la configuration DMA de l'hôte est terminée, l'hôte écrit la valeur originale de LBC_CON15 plus 1 dans le registre LBC_CON15. L'esclave, après avoir reçu ces données, écrit 1 dans le registre APP_CON15 pour déclencher une interruption esclave2host. L'hôte DSMC lance automatiquement un certain nombre de requêtes matérielles DMA dès réception de cette interruption, initiant le transfert de données.

<!-- Source EN PDF p.17, block 79 -->

## 8. Remarque {#8-note}

<!-- Source EN PDF p.17, block 80 -->

### 8.1 Fréquence d'interface sur DSMC IO {#81-interface-frequency-on-dsmc-io}

<!-- Source EN PDF p.17, block 81 -->

1\. Il est configuré par le paramètre clock-frequence = `<100000000>` ; dans le nœud dsmc du dts. Cependant, la fréquence réelle peut ne pas correspondre exactement à la fréquence cible en raison des dépendances sur la sortie de la PLL ou de l'oscillateur à cristal de la plate-forme actuelle. La fréquence finale sera réglée à la valeur la plus proche possible.

<!-- Source EN PDF p.17, block 82 -->

2\. Le contrôleur DSMC possède un diviseur fixe inhérent à 2, ce qui signifie que la fréquence fournie par la PLL ou l'oscillateur à cristal au contrôleur DSMC est le double de la fréquence sur l'interface DSMC IO.

<!-- Source EN PDF p.17, block 83 -->

### 8.2 Concernant la largeur de bits DSMC {#82-regarding-dsmc-bit-width}

<!-- Source EN PDF p.17, block 84 -->

1\. La largeur de bits d'un esclave DSMC connecté externe ne peut pas être détectée automatiquement. Par défaut, le code suppose une largeur x16 bits. Si un RK3506 est connecté comme esclave DSMC (qui supporte seulement la largeur x8 bits), la largeur de bits doit être corrigée manuellement.

<!-- Source EN PDF p.17, block 85 -->

Dans la nouvelle version, la io-width de l'esclave peut être modifiée dans le dts.

<!-- Source EN PDF p.17, block 86 -->

```text
&dsmc_slave {
    status = "okay";
    lb-slave {
        rockchip,io-width = <8>;
        ...
    };
};
```

<!-- Source EN PDF p.17, block 87 -->

Pour l'ancienne version, il faut le modifier dans le code.

<!-- Source EN PDF p.18, block 88 -->

```text
diff --git a/drivers/memory/rockchip/dsmc-host.c b/drivers/memory/rockchip/dsmc-host.c
index 44182923acc9..5214c9128320 100644
--- a/drivers/memory/rockchip/dsmc-host.c
+++ b/drivers/memory/rockchip/dsmc-host.c
@@ -782,7 +782,7 @@ static void dsmc_data_init(struct rockchip_dsmc *dsmc)
                        cs_cfg->rd_bdr_xfer_en = 1;
                        cs_cfg->wr_bdr_xfer_en = 1;
                } else {
- cs_cfg->io_width = MCR_IOWIDTH_X16;
+ cs_cfg->io_width = MCR_IOWIDTH_X8;
                        cs_cfg->wrap_size = DSMC_BURST_WRAPSIZE_16CLK;
                        cs_cfg->wrap2incr_en = 1;
                        cs_cfg->acs = 1;
```

<!-- Source EN PDF p.18, block 89 -->

2\. Si elle est connectée à la PSRAM, la largeur de bits est détectée automatiquement et ne nécessite aucune modification manuelle. Si la PSRAM prend en charge les modes x8 et x16, le mode x16 est utilisé par défaut.

<!-- Source EN PDF p.18, block 90 -->

### 8.3 Échec du démarrage du système après l'activation de DSMC {#83-system-boot-failure-after-enabling-dsmc}

<!-- Source EN PDF p.18, block 91 -->

Après que DSMC est activé, il tente de lire/écrire à partir/vers l'esclave. Si une erreur d'accès survient (p. ex., aucun signal DQS n'est retourné pendant la lecture), DSMC signale une erreur au bus, ce qui fait que le système entre dans un état d'exception. Un journal d'erreurs typique est le suivant:

<!-- Source EN PDF p.18, block 92 -->

```text
...
[ 1.391589] dsmc 21ca0000.dsmc: init cs0 LB device # After being loaded, the DSMC driver
will access the slave.
[ 1.394238] 8<--- cut here ---
[ 1.394243] Unhandled fault: external abort on non-linefetch (0x1008) at 0xf0600100
[ 1.394250] [f0600100] *pgd=40b0f811, *pte=10000653, *ppte=10000453
[ 1.394267] Internal error: Oops - BUG: 1008 [#1] PREEMPT SMP THUMB2
...
```

<!-- Source EN PDF p.18, block 93 -->

Si ce problème se produit, vérifiez la connectivité matérielle entre le maître DSMC et l'esclave.

<!-- Source EN PDF p.18, block 94 -->

Remarque : lors de l'initialisation du maître DSMC, l'esclave doit déjà être sous tension et initialisé ; sinon, des exceptions d'accès peuvent survenir.

<!-- Source EN PDF p.18, block 95 -->

### 8.4 Statut anormal de l'autotest DSMC {#84-dsmc-self-test-status-abnormal}

<!-- Source EN PDF p.18, block 96 -->

Une fois l'initialisation du pilote DSMC terminée, il vérifie les registres d'état DSMC pour confirmer si des anomalies se sont produites lors de l'initialisation. Lorsque les messages anormaux suivants apparaissent, cela indique qu'une exception s'est produite lors de l'initialisation.

<!-- Source EN PDF p.18, block 97 -->

```text
dsmc ff8b0000.dsmc: DSMC: csr status error(0x800)! #The specific status error value may vary
dsmc ff8b0000.dsmc: DSMC status error, please check hardware matched(io, slave etc.)
```

<!-- Source EN PDF p.18, block 98 -->

Si ce problème se produit, vérifiez la connectivité matérielle entre le maître DSMC et l'esclave.

<!-- Source EN PDF p.19, block 99 -->

Remarque : lors de l'initialisation du maître DSMC, l'esclave doit déjà être sous tension et initialisé ; sinon, des exceptions d'accès peuvent survenir.

{% endraw %}

