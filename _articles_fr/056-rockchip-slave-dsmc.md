---
title: 'Guide Rockchip SLAVE DSMC : bus local, mémoire réservée et interruptions'
description: 'Guide Rockchip SLAVE DSMC : bus local, mémoire réservée et interruptions avec sections techniques complètes, code, paramètres et mises en garde sur la source.'
translation_key: 056-rockchip-slave-dsmc
slug: 056-rockchip-slave-dsmc
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- Rockchip
- DSMC
keywords: ArmSoM Rockchip rockchip-esclave-dsmc
excerpt: 'Guide Rockchip SLAVE DSMC : bus local, mémoire réservée et interruptions avec sections techniques complètes, code, paramètres et mises en garde sur la source.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide Rockchip SLAVE DSMC : bus local, mémoire réservée et interruptions

Cet article technique basé sur la source complète est une référence de plateforme ArmSoM. Portée de la source : RK3506, noyau Linux 6.1. Vérifier la carte, SoC, SDK/BSP, pins et périphériques avant utilisation. Aucune validation matérielle au niveau du tableau n'a été effectuée, et le support sur tous les tableaux ArmSoM n'est pas implicite. Les sorties et les mesures sont des exemples sources, et non des résultats d'essais ArmSoM.

Le chinois suit la source chinoise ; L'anglais suit la source anglaise ; Le russe traduit entièrement le corps technique anglais. Le code, les commentaires et les sorties de commandes conservent leur langue source. Le chinois utilise les chiffres du PDF chinois ; L'anglais et le russe utilisent des figures du PDF anglais.

Versions : chinois V1.0.0 et anglais V1.0.1 ; la révision anglaise enregistre des corrections de caractères chinois. Le contenu technique correspond ; la section d'interruption est de 2,4 en chinois et de 3 en anglais/russe. La numérotation originale et les identifiants de code sont conservés.

**Attention opérationnelle :** la mémoire réservée, le DMA, le multiplexage des broches et les écritures sur les appareils affectent le matériel. Des commandes sont fournies pour la lecture ; aucune opération matérielle n'a été exécutée. Vérifiez le schéma, l'alimentation, la synchronisation et le périphérique réel. Tout xxx ou points de suspension dans DTS est un espace réservé source, et non une configuration complète utilisable.

Sources et réparations : [NOTES-ÉDITORIALES](/docs/rockchip-slave-dsmc/EDITORIAL-NOTES.md)。Références officielles : [ArmSoM](https://docs.armsom.org/), [Rockchip Linux](https://github.com/rockchip-linux).

Tableau des versions du produit source (PDF p.2 ; portée de la source, pas de validation au niveau de la carte) :

| Jeu de puces | Version du noyau |
| --- | --- |
| RK3506 | noyau 6.1 |

<!-- Source EN PDF p.4, block 0 -->

## 1. Aperçu général {#1-overview}

<!-- Source EN PDF p.4, block 1 -->

Le contrôleur de mémoire série à double débit de données (SLAVE DSMC) sert d'esclave au DSMC, ne prenant en charge que le protocole de bus local, et doit être utilisé en conjonction avec le contrôleur hôte DSMC développé par RK ou un contrôleur avec le même protocole de transmission. Par exemple, deux EVB RK3506 peuvent être connectés, l'un agissant comme hôte DSMC et l'autre comme esclave de bus local DSMC. La méthode de connexion est indiquée dans la figure suivante:

<!-- Source EN PDF p.4, block 2 -->

![Exemple de connexion source avec deux RK3506 EVB](/docs/rockchip-slave-dsmc/assets/en-p04-figure1.webp)

<!-- Source EN PDF p.4, block 3 -->

## 2. ESSAI DSMC Driver {#2-slave-dsmc-driver}

<!-- Source EN PDF p.4, block 4 -->

### 2.1 Fichiers du pilote {#21-driver-files}

<!-- Source EN PDF p.4, block 5 -->

Les fichiers du pilote pour SLAVE DSMC se trouvent comme suit :

<!-- Source EN PDF p.4, block 6 -->

```text
drivers/memory/rockchip/dsmc-lb-slave.c /* DSMC local bus slave driver */
```

<!-- Source EN PDF p.4, block 7 -->

### 2.2 Configuration DTS {#22-dts-configuration}

<!-- Source EN PDF p.4, block 8 -->

```text
&dsmc_lb_slave {
    memory-region = <&dsmc_lb_slave_mem>; /* Memory region for dsmc local bus
slave */
    status = "okay"; /* Enable dsmc local bus slave */
};
&reserved_memory {
    /*
     * Memory region for dsmc local bus slave, generally occupying a continuous
space in DDR
     */
    dsmc_lb_slave_mem: dsmc-lb-slave-mem@6000000 {
        compatible = "rockchip,dsmc-lb-slave-mem";
        /* Define the start address and size of the memory space for dsmc local
bus slave */
        reg = <0x6000000 0x2000000>;
    };
};
```

<!-- Source EN PDF p.5, block 10 -->

Par défaut, l'espace mémoire alloué à l'esclave du bus local DSMC sert d'espace FIFO fusionné pour l'hôte DSMC. Par conséquent, la plage d’espace mémoire de l’esclave du bus local DSMC doit être cohérente avec la configuration de la propriété rockchip,ranges côté hôte DSMC.

<!-- Source EN PDF p.5, block 11 -->

### 2.3 Configuration du noyau {#23-kernel-configuration}

<!-- Source EN PDF p.5, block 12 -->

```text
Symbol: ROCKCHIP_DSMC_SLAVE [=y]
                             │
  │ Type : tristate
                             │
  │ Prompt: Rockchip Double Data Rate Serial Memory Controller(DSMC) slave
driver
                                 │
  │ Depends on: MEMORY [=y] && ARCH_ROCKCHIP
                             │
  │ Location:
                           │
  │ -> Device Drivers
                           │
  │ -> Memory Controller drivers (MEMORY [=y])
                             │
  │ -> Rockchip Double Data Rate Serial Memory Controller(DSMC) slave
driver (ROCKCHIP_DSMC_SLAVE [=y])
                    │
```

<!-- Source EN PDF p.6, block 13 -->

## 3. Interruptions {#3-interrupts}

<!-- Source EN PDF p.6, block 14 -->

Le pilote d'esclaves DSMC enregistre une routine de service d'interruption. Lorsque l'hôte DSMC écrit au registre LBC_CONx de l'esclave DSMC, il déclenche l'interruption SLAVE_DSMC (interruption de l'esclave hôte2). Après que le CPU esclave DSMC reçoit l'interruption, il exécute la routine de service d'interruption rockchip_dsmc_lb_slave_irq. Si une valeur non nulle est écrite à LBC_CON15, elle déclenchera l'interruption libraire2host en écrivant à APP_CON15. Une fois que l'hôte DSMC reçoit l'interruption, il lance automatiquement un certain nombre de requêtes matérielles DMA, déclenchant le transfert DMA.

{% endraw %}
