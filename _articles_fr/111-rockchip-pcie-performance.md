---
title: 'Performance PCIe Rockchip: DMA, BAR, Interrupts, NVMe Tests et Tuning Bus'
description: 'Performance PCIe de puces de roche: DMA, BAR, Interrupts, NVMe Tests et Tuning Bus — RK-KF-YF-460 V2,9.0'
excerpt: 'Performance PCIe de puces de roche: DMA, BAR, Interrupts, NVMe Tests et Tuning Bus — RK-KF-YF-460 V2,9.0'
translation_key: 111-rockchip-pcie-performance
slug: 111-rockchip-pcie-performance
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- PCIe
- DMA
- NVMe
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Performance PCIe Rockchip: DMA, BAR, Interrupts, NVMe Tests et Tuning Bus

Source: RK-KF-YF-460 V2.9.0, couvrant les puces PCIe et Linux 4.4 ou plus tard. C'est une référence de plateforme. Vérifier la carte ArmSoM SoC, le câblage PCIe, SDK/BSP, le noyau et le périphérique. Tous les tableaux de performance sont des résultats EVB source-vendor, pas des mesures ArmSoM. Le chinois utilise des chiffres chinois; d'autres langues utilisent des chiffres anglais. Les exemples d'enregistrement, de firmware, de politique de puissance et de formatage nécessitent du matériel de test sauvegardé et une validation par rapport au BSP réel.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

<!-- en PDF p.6 -->

## 1. Historique {#1-background}

<!-- en PDF p.6 -->

### 1.1 Présentation {#11-introduction}

<!-- en PDF p.6 -->

Ce document présente les mesures de rendement liées aux applications RK PCIe et à leurs méthodes d'essai, l'objectif des tests étant d'obtenir les mesures de rendement correspondantes par des interfaces d'application simples, précises et contrôlables. La section « Contexte » couvre principalement certains des connaissances acquises dans le cadre du processus d'essai, la section « Introduction au sommaire aux taux de transfert » fournit des données de calcul théoriques pour PCIe, et les autres sections détaillent des mesures de rendement spécifiques et leurs méthodes d'essai.

<!-- en PDF p.6 -->

### 1.2 Systèmes PCIe {#12-pcie-sysfs}

<!-- en PDF p.6 -->

Linux PCIe prend en charge l'interface de sysfs, qui fournit principalement les ressources suivantes:

<!-- en PDF p.6 -->

```text
/sys/devices/pci0000:17
|-- 0000:17:00.0
|   |-- class
|   |-- config
|   |-- device
|   |-- enable
|   |-- irq
|   |-- local_cpus
|   |-- remove
|   |-- resource
|   |-- resource0
|   |-- resource1
|   |-- resource2
|   |-- resource2_wc        # 64bits-pref mem resource and supports write combining, which has an optimization effect on PCIe mem to dev operations.
|   |-- revision
|   |-- rom
|   |-- subsystem_device
|   |-- subsystem_vendor
|   `-- vendor
`-- ...
```

<!-- en PDF p.6 -->

Pour une référence détaillée:

<!-- en PDF p.7 -->

## 2. Introduction aux taux de transfert {#2-introduction-to-transfer-rates}

<!-- en PDF p.7 -->

### 2.1 Bande passante PCIe {#21-pcie-bandwidth}

<!-- en PDF p.7 -->

| PCIe Génération | Régime de codage | Taux de transfert | x1 Voie | x2 Voie | x4 Voie | x8 Voie |
| --- | --- | --- | --- | --- | --- | --- |
| 1.0 | 8b/10b | 2,5GT/s | 250MB/s | 500MB/s | 1GB/s | 2GB/s |
| 2.0 | 8b/10b | 5GT/s | 500MB/s | 1GB/s | 2GB/s | 4GB/s |
| 3.0 | 128b/130b | 8GT/s | 984.6MB/s | 1.969GB/s | 3.938GB/s | 7.877GB/s |
| 4.0 | 128b/130b | 16GT/s | 1.969GB/s | 3.938GB/s | 7.877GB/s | 15.754GB/s |

<!-- en PDF p.7 -->

Taux de transfert Le taux de transfert est le nombre de données transférées par seconde, GT/s, et non le nombre de bits par seconde, Gbps, parce que le montant de transfert comprend les bits aériens qui ne fournissent pas de débit supplémentaire; par exemple, PCIe 1.x et PCIe 2.x utilisent un schéma d'encodage 8b/10b, qui occupe 20% (2/10) de la bande passante originale. GT/s: Transaction Giga par seconde, ce qui signifie le nombre de transactions par seconde. Gbps: Giga Bits par seconde. Il n'existe pas de relation proportionnelle de conversion entre GT/s et Gbps. PCIe Disponible Bande passante = Taux de transfert * Schéma d'encodage Par exemple : Chaque voie du protocole PCIe 2.0 supporte un taux de 58 / 10 = 4 Gbps = 500 MB/s, et pour un PCIe

<!-- en PDF p.7 -->

2.0 x8 canal, la bande passante disponible pour x8 est 48 = 32 Gbps = 4 GB/s.

<!-- en PDF p.7 -->

### 2.2 Perte de PCIe TLP {#22-pcie-tlp-loss}

<!-- en PDF p.7 -->

En raison de l'ajout d'informations de conditionnement après le passage des données à travers la couche Transaction et la couche Lien de données, comme les en-têtes de paquets, les queues de paquets (LCRC et ECRC, etc.), la numérotation des paquets ajoutée par la couche Lien de données, etc., le taux réel de charge utile de données est plus faible que la bande passante.

<!-- en PDF p.8 -->

![Figure originale en anglais — 8](/docs/rockchip-pcie-performance/assets/en-p008-figure-01.webp)

* Figure originale anglaise — 8*

<!-- en PDF p.8 -->

Le 28 octets TLP est le paquet de transmission le plus redondant, y compris l'en-tête (16 octets), l'ECRC optionnel (4 octets), le LCRC (4 octets), le numéro de séquence (2 octets) et les symboles de cadrage STP et END (2 octets). Donc prendre la bande passante Gen3 PCIe comme exemple:

<!-- en PDF p.8 -->

| PCIe Génération | Régime de codage | Taux de transfert | x1 Voie | x2 Voie | x4 Voie | x8 Voie |
| --- | --- | --- | --- | --- | --- | --- |
| 3.0 | 128b/130b | 8GT/s | 984.6MB/s | 1.969GB/s | 3.938GB/s | 7.877GB/s |

<!-- en PDF p.8 -->

Après comptabilisation des frais généraux de la PDT:

<!-- en PDF p.8 -->

| PCIe Generation Gen3 | x1 Voie | x2 Voie | x4 Voie | x8 Voie |
| --- | --- | --- | --- | --- |
| PCIe Bande passante (sans frais généraux de la PLT) | 984.6MB/s | 1.969GB/s | 3.938GB/s | 7.877GB/s |
| 256B charge utile après perte de PDT (256/284) | 887.5MB/s | 1.775GB/s | 3.550GB/s | 7.1002GB/s |
| 128B charge utile après perte de PDT (128/156) | 807.8MB/s | 1.616GB/s | 3.232GB/s | 6.464GB/s |

<!-- en PDF p.9 -->

### 2.3 Scénarios de demande de PCIe Taux de transfert {#23-pcie-application-scenarios-transfer-rates}

<!-- en PDF p.9 -->

En considérant l'impact de facteurs tels que DLLP pour Ack/Nak et Flow Control, et Order Sets pour la formation de lien et Sauter sur le taux, le taux réel de transfert de données sera encore plus faible. Dans des scénarios d'application spécifiques, le transfert eDMA est considéré comme la solution optimale.

<!-- en PDF p.9 -->

## 3. Orientations générales d'optimisation des performances {#3-general-performance-optimization-directions}

<!-- en PDF p.9 -->

### 3.1 CPU et DDR Set Fréquence maximale {#31-cpu-and-ddr-set-maximum-frequency}

<!-- en PDF p.9 -->

Veuillez consulter le code source DVFS et DRAM pour les ajustements.

<!-- en PDF p.9 -->

### 3.2 Stratégie de l'arrêt de l'unité centrale {#32-cpu-shutdown-idle-strategy}

<!-- en PDF p.9 -->

Prise en exemple de la plate-forme RK3588

<!-- en PDF p.9 -->

```text
/* dtsi disable cpu-sleep */
--- a/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
@@ -585,6 +585,7 @@
idle-states {
    entry-method = "psci";
    CPU_SLEEP: cpu-sleep {
        compatible = "arm,idle-state";
        local-timer-stop;
        arm,psci-suspend-param = <0x0010000>;
        entry-latency-us = <100>;
        exit-latency-us = <120>;
        min-residency-us = <1000>;
+       status = "disabled";
    };
};

/* cmdline disable ARM's default wfi, for Android platform, please modify rk3588-android.dtsi */
--- a/arch/arm64/boot/dts/rockchip/rk3588-linux.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588-linux.dtsi
@@ -12,7 +12,7 @@
chosen: chosen {
-               bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0 irqchip.gicv3_pseudo_nmi=0 root=PARTUUID=614e0000-0000 rw rootwait rcupdate.rcu_expedited=1 rcu_nocbs=all";
+               bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0 irqchip.gicv3_pseudo_nmi=0 root=PARTUUID=614e0000-0000 rw rootwait rcupdate.rcu_expedited=1 rcu_nocbs=all nohlt";
};
```

<!-- en PDF p.10 -->

### 3.3 Stratégie du PCIe RC MPS {#33-pcie-rc-mps-strategy}

<!-- en PDF p.10 -->

Reportez-vous à la section « Comment configurer la taille de charge utile maximale » du document « Rockchip_Developer_Guide_PCIe_CN.pdf », vous pouvez essayer de le configurer sous la forme de pci=pcie_bus_perf . Après avoir activé, confirmez que le MPS défini est une valeur prise en charge par tous les périphériques PCIe connectés.

<!-- en PDF p.10 -->

### 3.4 PCIe contrôleur de bus QoS Tuning {#34-pcie-controller-bus-qos-tuning}

<!-- en PDF p.10 -->

La transmission PCIe, en particulier la transmission DMA, peut occuper les ressources de bande passante du contrôleur PCIe à DRAM lorsque le débit est augmenté, ce qui conduit à l'arbitrage de la contestation de bus avec d'autres IP. Dans le cas de scénarios aussi extrêmes, la priorité peut être augmentée en modifiant le PCIe bus de contrôleur QoS. Voir l'annexe « Registres d'écoute de la QoS du contrôleur PCIe dans divers SoC » dans ce document pour les ajustements de configuration.

<!-- en PDF p.10 -->

### 3.5 Tunning PCIe ASPM {#35-pcie-aspm-tuning}

<!-- en PDF p.10 -->

La fonction PCIe ASPM a un certain impact sur les performances de transmission, il est donc recommandé de désactiver la fonction ASPM lors des essais. Dans les produits réels, le changement dynamique du support ASPM peut être réalisé dans le pilote de fonction EP pour assurer les performances en temps réel en construisant des scénarios de test.

<!-- en PDF p.10 -->

### 3.6 Réglage de la politique du processeur pour réduire le nombre d'accès au processeur EP {#36-adjusting-cpu-policy-to-reduce-ep-cpu-access-mapping-address-jitter}

<!-- en PDF p.10 -->

Pour les scénarios spécifiques où PCIe master et CPU master rivalisent pour les ressources DRAM, le jeu de l'accès PCIe peut être réduit par les configurations suivantes : Ajustez le comportement de pré-fichage du cache SOC du côté RC, et désactivez le préfichage. Ajustez le comportement de flux d'écriture SOC du côté RC, et désactivez la diffusion d'écriture. Ces configurations doivent être modifiées avec prudence dans Trust Firmware, et il faut confirmer que le produit répond à ses propres exigences.

<!-- en PDF p.10 -->

### 3.7 Ajuster la stratégie d'autobus pour réduire le nombre de cartes d'accès au processeur EP {#37-adjusting-bus-strategy-to-reduce-ep-cpu-access-mapping-address-jitter}

<!-- en PDF p.10 -->

Pour les applications sensibles au comportement des joueurs PCIe, pensez à se référer à la section « Adaptation au vieillissement de l'écran DRAM pour les joueurs PCIe dans certains SoC » de l'annexe du présent document pour l'optimisation. RK3568 Exemple :

<!-- en PDF p.11 -->

```text
io -4 -w 0xfe100010 0xff010101 # DDR timing configuration, further communication required, can be left unchanged during testing
io -4 -w 0xfe10002c 0x1 # Aging base reduced to 1, which affects all IPs
io -4 -w 0xfe100030 0x1 # The aging coefficient for the channel where PCIe is located is reduced to 1, with both base and coefficient at 1 for the fastest response speed
```

<!-- en PDF p.11 -->

### 3.8 Surveillance des signaux de PCIe anormals {#38-monitoring-performance-jitters-caused-by-abnormal-pcie-signals}

<!-- en PDF p.11 -->

Consultez la section « Statistiques de stabilité du noyau » du document « Rockchip_Developer_Guide_PCIe_CN.pdf » pour savoir s'il y a des problèmes de performance causés par des signaux PCIe, tels que relien de liaison ou rejouage TLP. S'il y a un nombre important de paquets d'erreurs, la priorité devrait être donnée à la résolution des problèmes de signal avant de procéder à l'optimisation.

<!-- en PDF p.11 -->

## 4. Méthodes pour limiter les performances des bus PCIe {#4-methods-to-restrict-pcie-bus-performance}

<!-- en PDF p.11 -->

Lorsque la communication entre les périphériques PCIe affecte d'autres modules ayant des exigences élevées en temps réel, comme le module PCIe de la puce RK3562 provoquant un scintillement d'écran VOP, le module PCIe0 de la puce RK3576 causant une perte de cadre d'enregistrement vidéo MIPI CSI, le module PCIe de la puce RK3568 causant des fluctuations de performance GMAC, le module PCIe de la puce RK3588 causant une dégradation des performances du module SATA, etc., les lignes directrices suivantes peuvent être suivies pour les tests individuels: Se référer à la section "Registres d'ajustement QoS des contrôleurs PCIe dans divers SoCs" dans l'appendice, et essayer de réduire la priorité d'accès à la mémoire pour l'interface PCIe en sens inverse; Se référer à la section "Registres d'ajustement de configuration des contrôleurs PCIe dans certains SoCs" dans l'appendice, et de réduire la granularité d'accès au PCIe pour voir si le problème peut être atténué. Consultez les « Registres d'ajustement de la restriction de la largeur de bande des contrôleurs PCIe dans certains SoC » pour limiter la bande passante des PCIe, en améliorant les modules touchés pour répondre aux exigences du produit. Si les mesures ci-dessus sont inefficaces, il est possible d'examiner s'il existe des configurations qui peuvent migrer les ports d'accès aux données sur puce des modules concernés, comme certains modules d'affichage (vop, vicap, etc.) qui sont connus pour avoir des capacités de migration de port. Après avoir trouvé les configurations de priorité, de shaper et de bande passante appropriées, les paramètres de configuration peuvent être solidifiés dans les dts de niveau produit de la carte:

<!-- en PDF p.11 -->

1. Cochez la section « Registres de réglage QoS des contrôleurs PCIe dans divers SoCs » de l'annexe du présent document pour obtenir les nœuds QoS où chaque contrôleur PCIe est situé dans le dtsi.

<!-- en PDF p.11 -->

2. Le dts de niveau de la carte fait référence au nœud QoS correspondant et place les paramètres de priorité et de bande passante testés, en prenant le contrôleur RK3568 PCIe2x1 comme exemple

<!-- en PDF p.12 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3568-xxx.dts
+++ b/arch/arm64/boot/dts/rockchip/rk3568-xxx.dts
@@ -2325,16 +2325,25 @@
&qos_pcie2x1{
+       /* Priority parameters */
+       priority-init = <0x202>;
+       /* Bandwidth parameters */
+       mode-init = <0x1>;
+       bandwidth-init = <0x100>;
+       saturation-init = <0x100>;
};
```

<!-- en PDF p.12 -->

3. Le nœud de shaper peut être obtenu en cochant la section "Registres de réglage de la configuration des contrôleurs PCIe dans certains SoCs" de l'annexe, en prenant le contrôleur RK3562 PCIe2x1 comme exemple

<!-- en PDF p.12 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3562-xxx.dts
+++ b/arch/arm64/boot/dts/rockchip/rk3562-xxx.dts
&shaping_pcie{
+   shaping-init = <0x5>;
};
```

<!-- en PDF p.12 -->

Note : Pour les plates-formes dont SoC dtsi ne réserve pas la configuration des nœuds de configuration, il n'est pas possible de solidifier la configuration par dtsi, donc veuillez intégrer directement la configuration du registre dans le code.

<!-- en PDF p.12 -->

## 5. Contrôleur - débit d'interface DMA {#5-controller---dma-interface-throughput}

<!-- en PDF p.12 -->

### 5.1 Taux de données théoriques {#51-theoretical-data-rate}

<!-- en PDF p.12 -->

Le taux de transfert du DMA approche théoriquement le taux après avoir pris en compte la « perte PCIe TLP », avec la valeur théorique mentionnée dans la section « perte PCIe TLP ».

<!-- en PDF p.12 -->

### 5.2 Méthode d ' essai {#52-test-method}

<!-- en PDF p.12 -->

#### 5.2.1 Essais standard EP {#521-standard-ep-testing}

<!-- en PDF p.12 -->

Tester est basé sur le test "Développement standard de la fonction EP" + "Kernel DMATEST" : Pour Linux, se référer aux sections pertinentes du document Rockchip_Developer_Guide_PCIe_CN.pdf Pour RT-Thread, se reporter aux sections pertinentes du document Rockchip_Developer_Guide_RT- Thread_PCIe_CN.md

<!-- en PDF p.13 -->

#### 5.2.2 Configuration d'autres paramètres {#522-other-parameter-configuration}

<!-- en PDF p.13 -->

1. Régler la fréquence élevée pour le processeur et le DDR

<!-- en PDF p.13 -->

2. Définir la stratégie PCIe RC MPS à pci=pcie_bus_perf

<!-- en PDF p.13 -->

3. Pour améliorer les performances en temps réel et tester avec précision la bande passante DMA, utilisez le sondage PIO pour déterminer l'état d'achèvement DMA

<!-- en PDF p.13 -->

```text
diff --git a/drivers/pci/controller/dwc/pcie-dw-dmatest.c b/drivers/pci/controller/dwc/pcie-dw-dmatest.c
index 4b0d4d3e01c8..df4595af962e 100644
--- a/drivers/pci/controller/dwc/pcie-dw-dmatest.c
+++ b/drivers/pci/controller/dwc/pcie-dw-dmatest.c
@@ -231,7 +231,7 @@ struct dma_trx_obj *pcie_dw_dmatest_register(struct device *dev, bool irq_en)
        }

        /* Enable IRQ transfer as default */
-       dmatest_dev->irq_en = irq_en;
+       dmatest_dev->irq_en = false;
        cur_dmatest_dev++;

        return obj;
```

<!-- en PDF p.13 -->

### 5.3 Résultats des essais {#53-test-results}

<!-- en PDF p.13 -->

#### 5.3.1 RK3568 − Essai EP standard {#531-rk3568---standard-ep-test}

<!-- en PDF p.13 -->

Équipement d'essai RC: RK3568-EVB1-DDR4-V10 PCIe 3.0 2 voies ARM: 1.99G DDR: 1.5G EP: RK3568-IOTEST-DDR3-V10 PCIe 3.0 2 voies ARM: 1.99G DDR: 1.0G Résultats des essais

<!-- en PDF p.13 -->

| Taille de la DMA | 64B | 256B | 4K | 64KB | 1MB | 4MB |
| --- | --- | --- | --- | --- | --- | --- |
| Écrire | 12.2MB/s | 51.7MB/s | 529.1MB/s | 941.6MB/s | 1418.2MB/s | 1454.3MB/s |
| Lire | 6.0MB/s | 44.3MB/s | 442.3MB/s | 680.5MB/s | 938.9MB/s | 1080.2MB/s |

<!-- en PDF p.13 -->

#### 5.3.2 RK3588 - Essais standard EP {#532-rk3588---standard-ep-testing}

<!-- en PDF p.13 -->

Équipement d'essai RC: RK3588-EVB1-LP4X-V10 PCIe 3.0 4 voies noyau principal 2,4G, peu de cœur 1,8G EP: RK3588-EVB4-LP4X-V10 PCIe 3.0 4 voies noyau principal 2,4G, peu de cœur 1,8G

<!-- en PDF p.14 -->

Résultats des essais

<!-- en PDF p.14 -->

| Taille de la DMA | 64B | 256B | 4K | 64KB | 1MB | 4MB |
| --- | --- | --- | --- | --- | --- | --- |
| Écrire | 14.7MB/S | 60.9MB/S | 660.6MB/S | 2313.4MB/S | 3026.1MB/S | 3066.1MB/s |
| Lire | 13.9MB/S | 52.6MB/S | 568.7MB/S | 1490.5MB/S | 1619.8MB/S | 1660.6MB/s |

<!-- en PDF p.14 -->

#### 5.3.3 RK3588 Gen2x1 - Essai EP standard {#533-rk3588-gen2x1---standard-ep-test}

<!-- en PDF p.14 -->

Équipement d'essai RC: RK3588-EVB1-LP4X-V10 PCIe 3.0 4 voies Core haute 2.4G Core basse 1.8G EP: RK3588-EVB4-LP4X-V10 PCIe 3.0 4 voies (réduit en Gen2 1 voie) Core haute 2.4G Core basse 1.8G Résultats des essais

<!-- en PDF p.14 -->

| Taille de la DMA | 64B | 256B | 4K | 64KB | 1MB | 4MB |
| --- | --- | --- | --- | --- | --- | --- |
| Écrire | 3.8MB/S | 14.6MB/S | 152.7MB/S | 362.6MB/S | 419.5MB/S | 427.1MB/s |
| Lire | 3.8MB/S | 14.7MB/S | 146.8MB/S | 360.5MB/S | 419.2MB/S | 427.3MB/s |

<!-- en PDF p.14 -->

Explication : Ce test est uniquement pour référence. La capacité DMA du contrôleur RK3588 PCIe3x4 doit être basée sur la section "RK3588 - Test EP standard" en théorie.

<!-- en PDF p.14 -->

#### 5.3.4 RK1820 Gen2x1 - Essai EP standard {#534-rk1820-gen2x1---standard-ep-test}

<!-- en PDF p.14 -->

Équipement d'essai RC: RK3588-EVB1-LP4X-V10 PCIe 3.0 4 voies, gros noyau 2,4G, petit noyau 1,8G EP: RK1820-EVB1-V10 PCIe 2.0 1 voie RK1820 SRAM Mémoire Résultats

<!-- en PDF p.14 -->

| Taille de la DMA | 64B | 256B | 4K | 64KB | 128KB | 512KB |
| --- | --- | --- | --- | --- | --- | --- |
| Écrire | 10MB/S | 42MB/S | 256MB/S | 400MB/S | 422MB/s | 422MB/s |
| Lire | 8MB/S | 36MB/S | 192MB/S | 310MB/S | 325MB/s | 330MB/s |

<!-- en PDF p.14 -->

Explication : Ce test est uniquement destiné à la référence et est lié à la bande passante. D'autres tests devraient être combinés avec des scénarios opérationnels réels tels que chips_connect pilotes. RK1820 DRAM Memory Test Résultats

<!-- en PDF p.15 -->

| Taille de la DMA | 64B | 256B | 4K | 64KB | 128KB | 512KB |
| --- | --- | --- | --- | --- | --- | --- |
| Écrire | 10MB/S | 42MB/S | 256MB/S | 401MB/S | 402MB/s | 410MB/s |
| Lire | 8MB/S | 36MB/S | 193MB/S | 314MB/S | 320MB/s | 323MB/s |

<!-- en PDF p.15 -->

Explication : Ce test est uniquement destiné à la référence et est lié à la bande passante. D'autres tests devraient être combinés avec des scénarios opérationnels réels tels que les pilotes chips_connect.

<!-- en PDF p.15 -->

## 6. Contrôleur - Débit d'interface de barre {#6-controller---bar-interface-throughput}

<!-- en PDF p.15 -->

### 6.1 Présentation {#61-introduction}

<!-- en PDF p.15 -->

Généralement, le comportement d'accès à la barre le plus courant pour les utilisateurs est l'instruction charge/stock 32bits, d'où la métrique est basée sur le plan de test "User Space Load/stock 32bits Instruction". Ceci est réalisé en effectuant des tests de lecture/écriture à travers l'interface pci_mmap_resource fournie par PCIe sysfs Linux.

<!-- en PDF p.15 -->

### 6.2 Essais {#62-testing-app}

<!-- en PDF p.15 -->

Consultez le code source de l'appendice "resource_mmap_test.c" pour des instructions détaillées, et validez les paramètres suivants dans le code source : Sélectionnez la ressource mmap avec les attributs de mémoire de périphérique, par exemple : ressource2 Méthode de compilation pour l'APP, en utilisant RK3588 Android comme exemple :

<!-- en PDF p.15 -->

```text
/home1/ldq/rk-linux/prebuilts/gcc/linux-x86/aarch64/gcc-arm-10.2-2020.11-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-gcc -mcpu=cortex-a76 -O0 -static -DROPT -o resource_mmap_test resource_mmap_test.c
```

<!-- en PDF p.15 -->

Explication : Le niveau d'optimisation de compilation -O0 est nécessaire pour éviter l'optimisation des commandes de lecture et d'écriture.

<!-- en PDF p.16 -->

### 6.3 Résultats des essais {#63-test-results}

<!-- en PDF p.16 -->

| RC | EP | Magasinez 32bits | Charger 32bits |
| --- | --- | --- | --- |
| RK3568 PCIe 3.0 2 voies | RK3588 PCIe 3.0 4 voies Big Core 2.4G Small Core 1.8G | 52.5MB/s | 3.7MB/s |
| RK3568 PCIe 2.0 1 voie | RK3588 PCIe 3.0 4 voies Big Core 2.4G Small Core 1.8G | 36.0MB/s | 2.4MB/s |
| RK3588 PCIe 3.0 4 voies | RK3588 PCIe 3.0 4 voies Big Core 2.4G Small Core 1.8G | 53.3MB/s | 4.2MB/s |
| RK3588 PCIe 2.0 1 voie | RK3588 PCIe 3.0 4 voies Big Core 2.4G Small Core 1.8G | 26.7MB/s | 2.6MB/s |
| RK3528 PCIe 2.0 1 voie | RK3588 PCIe 3.0 4 voies Big Core 2.4G Small Core 1.8G | 67.7MB/s | 2.3MB/s |
| RK3562 PCIe 2.0 1 voie | RK3588 PCIe 3.0 4 voies Big Core 2.4G Small Core 1.8G | 66.3MB/s | 2.3MB/s |
| RK3572 PCIe 2.0 1 voie | RK3588 PCIe 3.0 4 voies Big Core 2.4G Small Core 1.8G | 67.7MB/s | 2.4MB/s |

<!-- en PDF p.16 -->

Explication : Les résultats des tests pour 64bits-pref (resource0..N) sont cohérents avec ceux de 32bits-np (resource0..N).

<!-- en PDF p.16 -->

### 6.4 Orientations d'optimisation des performances {#64-performance-optimization-directions}

<!-- en PDF p.16 -->

#### 6.4.1 Augmentation de la largeur du bit de données {#641-increasing-data-bit-width}

<!-- en PDF p.16 -->

Introduction Le goulot d'étranglement dans la vitesse de lecture/écriture de PCIe Bar est principalement dû au nombre de PCIe TLP. L'augmentation de la charge utile de données de TLP peut réduire le nombre de TLP, ce qui signifie que l'augmentation de la largeur du bit de données des demandes de charge/de stockage sur le bus peut diminuer le nombre total de TLP. Les comportements communs pour les utilisateurs accédant à PCIe Bar comprennent: Mode utilisateur Charger/Store data bit width 32bits, les résultats réels sont basés sur les résultats de montage, par exemple:

<!-- en PDF p.16 -->

```text
str    w1, [x0]
```

<!-- en PDF p.16 -->

Mode utilisateur Charge/Store SIMD largeur de bit 128bits Ce comportement est généralement le comportement après optimisation du compilateur, par exemple, un SOC qui prend en charge SIMD en utilisant l'option d'optimisation de compilation -O3 peut atteindre ceci, les résultats réels sont basés sur les résultats de montage, par exemple:

<!-- en PDF p.17 -->

```text
str    q1, [x1], #16
```

<!-- en PDF p.17 -->

Mode noyau Charge/Store largeur du bit 32bits Mode noyau Interface memset_io/memcpy_fromio Résultats des essais Prise en exemple de RK3588 :

<!-- en PDF p.17 -->

| Accès au comportement | A conserver (MB/s) | Charge (MB/s) |
| --- | --- | --- |
| Mode utilisateur Charge/Store 32bits | 53 | 4 |
| Mode utilisateur Charge/Store SIMD 128bits | 203 | 16 |
| Mode noyau Charge/Store 32bits | 53 | 4 |
| Mode noyau memset_io/memcpy_fromio | 106 | 7 |

<!-- en PDF p.17 -->

Explication : Environnement d'essai : RC : RK3588-EVB1-LP4X-V10 PCIe 3.0 4 voies grand coeur 2,4G petit noyau 1,8G EP : RK3588-EVB4-LP4X-V10 PCIe 3.0 4 voies grand cœur 2,4G petit noyau 1,8G Mode d'utilisation Comportement d'accès charge/stock 32 bits, montage V8-une référence d'instruction :

<!-- en PDF p.17 -->

```text
LDR <Wt>, [<Xn|SP>, (<Wm>|<Xm>){, <extend> {<amount>}}]
STR <Wt>, [<Xn|SP>, (<Wm>|<Xm>){, <extend> {<amount>}}]
```

<!-- en PDF p.17 -->

Mode d'utilisation Charge/Store SIMD 128bit comportement d'accès, montage V8-une référence d'instruction:

<!-- en PDF p.17 -->

```text
LDR <Qt>, [<Xn|SP>, (<Wm>|<Xm>){, <extend> {<amount>}}]
STR <Qt>, [<Xn|SP>, (<Wm>|<Xm>){, <extend> {<amount>}}]
```

<!-- en PDF p.17 -->

Mode noyau Charge/Store 32bits

<!-- en PDF p.17 -->

#### 6.4.2 Multifiltrage - Inefficacité {#642-multi-threading---ineffective}

<!-- en PDF p.17 -->

Plusieurs instances de resource_mmap_test.c fonctionnant simultanément, lisant et écrivant à différentes barres, ont confirmé par un analyseur logique que l'utilisation du bus n'augmentait pas. Pour la bande passante réelle sans amélioration significative (n'excédant pas 10%), l'utilisation de la bande passante n'a pas augmenté, mais a en effet observé la situation alternée de TLP dans différents espaces de barre.

<!-- en PDF p.18 -->

## 7. Contrôleur - Vitesse de réponse d'interruption - ELBI {#7-controller---interrupt-response-speed---elbi}

<!-- en PDF p.18 -->

### 7.1 Présentation {#71-introduction}

<!-- en PDF p.18 -->

Le mode ELBI (Parpass d'interruption locale en bout) en mode EP DWC PCIe est implémenté par la cartographie de l'espace de configuration EP (Endpoint). Le RC déclenche l'interruption ELBI du EP en écrivant aux registres de cartographie ELBI dans l'espace de configuration du EP, améliorant ainsi la réactivité du système EP. Le taux de réponse des interruptions ELBI dépend principalement de facteurs tels que la bande passante du système EP, le niveau d'optimisation du pilote de périphérique et la capacité de traitement du processeur.

<!-- en PDF p.18 -->

### 7.2 Essais APP {#72-testing-app}

<!-- en PDF p.18 -->

Code d'envoi du paquet de fin de série de PCIe ELBI RC

<!-- en PDF p.18 -->

```text
#include <linux/kthread.h>

// Create a new kernel thread to trigger ELBI interrupts
static int pcie_rkep_elbi_test_real(void *p)
{
    struct pcie_rkep *pcie_rkep = (struct pcie_rkep *)p;

    // In an infinite loop, call the rockchip_pcie_raise_elbi_irq function to trigger ELBI interrupts (using IRQ number 0)
    while(1)
        rockchip_pcie_raise_elbi_irq(pcie_rkep, 0);
}

// Use the pcie_rkep_elbi_test_real function to create a kernel thread to trigger ELBI interrupts
static int pcie_rkep_elbi_test(struct pcie_rkep *pcie_rkep)
{
    struct task_struct *tsk;

    // Use the pcie_rkep_test function to perform some test operations
    pcie_rkep_test(pcie_rkep);

    // Create a kernel thread named "rkep-elbi" and pass pcie_rkep as a parameter to the pcie_rkep_elbi_test_real function
    tsk = kthread_run(pcie_rkep_elbi_test_real, pcie_rkep, "rkep-elbi");
    if (IS_ERR(tsk)) {
        pr_err("rkep elbi start rk-pcie thread failed\n");
        return PTR_ERR(tsk);
    }

    return 0;
}
```

<!-- en PDF p.19 -->

PCIe ELBI RC Endpoint Packet Intégration de code d'envoi

<!-- en PDF p.19 -->

```text
 static int pcie_rkep_probe(struct pci_dev *pdev, const struct pci_device_id *id)
 {
        int ret, i;
@@ -774,6 +812,7 @@ static int pcie_rkep_probe(struct pci_dev *pdev, const struct pci_device_id *id)
                 pcie_rkep->obj_info->version);

        device_create_file(&pdev->dev, &dev_attr_rkep);
+       pcie_rkep_elbi_test(pcie_rkep);

        return 0;
 err_register_obj:
```

<!-- en PDF p.19 -->

Code de mesure de la vitesse de pointe du point d'extrémité de PCIe ELBI EP

<!-- en PDF p.19 -->

```text
#include <linux/kthread.h>

// Create a new kernel thread to measure the triggering frequency of ELBI interrupts
static int pcie_rkep_elbi_test_real(void *p)
{
    struct rockchip_pcie *rockchip = (struct rockchip_pcie *)p;
    int cur_count, last_count = rockchip->elbi_count;
    u64 us = 0;

    // In an infinite loop, perform the following operations every 1 second
    while(1) {
        msleep(1000); // Wait for 1 second

        // Get the current ELBI interrupt count
        cur_count = rockchip->elbi_count;

        // If the current interrupt count is not 0, calculate the time interval between the last and current interrupt counts (in microseconds)
        if (cur_count) {
            us = 1000000 / (cur_count - last_count);
        }

        // Print the current ELBI interrupt count and triggering frequency
        pr_err("elbi count=%d %lluus\n", cur_count, us);

        // Update the last interrupt count
        last_count = rockchip->elbi_count;
    }
}

// Use the pcie_rkep_elbi_test_real function to create a kernel thread to measure the triggering frequency of ELBI interrupts
static __maybe_unused int pcie_rkep_elbi_test(struct rockchip_pcie *rockchip)
{
    struct task_struct *tsk;
    // Create a kernel thread named "rkep-elbi" and pass rockchip as a parameter to the pcie_rkep_elbi_test_real function
    tsk = kthread_run(pcie_rkep_elbi_test_real, rockchip, "rkep-elbi");
    if (IS_ERR(tsk)) {
        pr_err("rkep elbi start rk-pcie thread failed\n");
        return PTR_ERR(tsk);
    }

    return 0;
}
```

<!-- en PDF p.20 -->

PCIe ELBI EP Intégration du code de mesure de vitesse de point d'extrémité

<!-- en PDF p.20 -->

```text
 static int rockchip_pcie_ep_probe(struct platform_device *pdev)
 {
        struct device *dev = &pdev->dev;
@@ -1276,6 +1316,7 @@ static int rockchip_pcie_ep_probe(struct platform_device *pdev)
                goto deinit_phy;

        rockchip_pcie_add_misc(rockchip);
+       pcie_rkep_elbi_test(rockchip);

        return 0;
```

<!-- en PDF p.20 -->

### 7.3 Résultats des essais {#73-test-results}

<!-- en PDF p.20 -->

| RC | EP | Latence par défaut (nous) |
| --- | --- | --- |
| RK3568-EVB1-DDR4-V10 PCIe 3.0 2 voies ARM: 1.99G DDR: 1.5G | RK3568-IOTEST-DDR3-V10 PCIe 3.0 2 voies ARM: 1.99G DDR: 1.0G | 6 |
| RK3588-EVB1-LP4X-V10 PCIe 3.0 4 voies Big Core 2.4G Little Core 1.8G | RK3588-EVB4-LP4X-V10 PCIe 3.0 4 voies Big Core 2.4G Little Core 1.8G | 6 |

<!-- en PDF p.20 -->

Explication : Veuillez noter que les scénarios d'implémentation et d'application spécifiques peuvent varier selon la configuration du système, la plate-forme matérielle et les exigences du pilote.

<!-- en PDF p.20 -->

### 7.4 Direction de l'optimisation des performances {#74-performance-optimization-direction}

<!-- en PDF p.20 -->

Le taux de réponse d'interruption ELBI dépend principalement de facteurs tels que la bande passante du bus du système EP, le niveau d'optimisation des pilotes de périphériques et la capacité de traitement du processeur. Prendre RK3588 comme exemple:

<!-- en PDF p.21 -->

| Modèle | Latence par défaut (nous) | Taux de lecture/écriture (us/s) | Latence avec handicap en mode CPU_SLEEP (nous) | CPU Fréquence fixe Fréquence maximale Latence (nous) |
| --- | --- | --- | --- | --- |
| RK3588 | 6 | 2 | 6 | 4 |

<!-- en PDF p.21 -->

Explication : Inscrivez le taux de lecture/écriture : Le taux maximal auquel le CR lance une demande ELBI en appelant l'interface de configuration ELBI write. Cependant, le taux de réponse réel obtenu en raison du temps de réponse d'interruption de l'EP sera inférieur à ce résultat.

<!-- en PDF p.21 -->

## 8. Contrôleur - Vitesse de réponse d'interruption - MSI {#8-controller---interrupt-response-speed---msi}

<!-- en PDF p.21 -->

### 8.1 Présentation {#81-introduction}

<!-- en PDF p.21 -->

MSI (Message Signaled Interrupt) est un type de mécanisme de transmission d'interruption dans PCIe. MSI déclenche des interruptions en envoyant des messages d'interruption à des adresses de message spécifiques. Chaque appareil peut avoir plusieurs adresses de message, chaque adresse correspondant à une interruption. Cela permet le traitement parallèle des demandes d'interruption, améliorant considérablement la vitesse de réponse et les performances du système. Le taux de réponse d'interruption du MSI dépend de facteurs tels que la bande passante du bus système RC, le niveau d'optimisation des pilotes de périphériques et les capacités de traitement du processeur. De manière générale, les systèmes utilisant le mécanisme d'interruption MSI peuvent réduire significativement la latence d'interruption et maintenir de bons taux de réponse même dans des conditions de charge élevée.

<!-- en PDF p.21 -->

### 8.2 APP d ' essai {#82-test-app}

<!-- en PDF p.21 -->

Code de transmission du paquet d'extrémité EP PCIe MSI

<!-- en PDF p.21 -->

```text
#include <linux/kthread.h>

// PCIe MSI RC and EP endpoint example code

static int pcie_rkep_elbi_test_real(void *p)
{
    struct rockchip_pcie *rockchip = (struct rockchip_pcie *)p;

    // EP endpoint continuously sends MSI interrupts to the RC endpoint
    while(1) {
        rockchip_pcie_raise_msi_irq(rockchip, 0);
    }
}

static int pcie_rkep_elbi_test(struct rockchip_pcie *rockchip)
{
    struct task_struct *tsk;

    // Create a kernel thread to execute the pcie_rkep_elbi_test_real function
    tsk = kthread_run(pcie_rkep_elbi_test_real, rockchip, "rkep-elbi");

    // Check if the thread creation was successful
    if (IS_ERR(tsk)) {
        pr_err("Failed to start rkep elbi thread\n");
        return PTR_ERR(tsk);
    }

    return 0;
}
```

<!-- en PDF p.22 -->

Intégration du code de transmission de paquets endpoint EP PCIe MSI

<!-- en PDF p.22 -->

```text
 static int pcie_rkep_probe(struct pci_dev *pdev, const struct pci_device_id *id)
 {
        int ret, i;
@@ -774,6 +812,7 @@ static int pcie_rkep_probe(struct pci_dev *pdev, const struct pci_device_id *id)
                 pcie_rkep->obj_info->version);

        device_create_file(&pdev->dev, &dev_attr_rkep);
+       pcie_rkep_elbi_test(pcie_rkep);

        return 0;
 err_register_obj:
```

<!-- en PDF p.22 -->

Code de mesure de la vitesse de point d'extrémité du PCIe MSI RC

<!-- en PDF p.22 -->

```text
#include <linux/kthread.h>

static int pcie_rkep_elbi_test_real(void *p)
{
    struct pcie_rkep *pcie_rkep = (struct pcie_rkep *)p;
    int cur_count, last_count = pcie_rkep->msi_count;
    u64 us = 0;

    // Execute in an infinite loop, printing the current msi_count value and the time interval between two prints once per second
    while(1) {
        msleep(1000);
        cur_count = pcie_rkep->msi_count;
        if (cur_count) {
            us = 1000000 / (cur_count - last_count); // Calculate the time interval (microseconds)
        }
        pr_err("msi count=%d %lluus\n", cur_count, us); // Print msi_count and time interval
        last_count = pcie_rkep->msi_count;
    }
    return 0;
}

static __maybe_unused int pcie_rkep_elbi_test(struct pcie_rkep *pcie_rkep)
{
    struct task_struct *tsk;

    tsk = kthread_run(pcie_rkep_elbi_test_real, pcie_rkep, "rkep-elbi"); // Create a kernel thread to execute the pcie_rkep_elbi_test_real function
    if (IS_ERR(tsk)) {
        pr_err("rkep elbi start rk-pcie thread failed\n");
        return PTR_ERR(tsk);
    }

    return 0;
}
```

<!-- en PDF p.23 -->

PCIe MSI RC Code de mesure de la vitesse de point d'extrémité Invocation Référence

<!-- en PDF p.23 -->

```text
 static int pcie_rkep_probe(struct pci_dev *pdev, const struct pci_device_id *id)
 {
        int ret, i;
@@ -774,6 +812,7 @@ static int pcie_rkep_probe(struct pci_dev *pdev, const struct pci_device_id *id)
                 pcie_rkep->obj_info->version);

        device_create_file(&pdev->dev, &dev_attr_rkep);
+       pcie_rkep_elbi_test(pcie_rkep);

        return 0;
 err_register_obj:
```

<!-- en PDF p.23 -->

### 8.3 Résultats des essais {#83-test-results}

<!-- en PDF p.23 -->

| RC | EP | Latence par défaut (nous) |
| --- | --- | --- |
| RK3568-EVB1-DDR4-V10 PCIe 3.0 2 voies ARM: 1.99G DDR: 1.5G | RK3568-IOTEST-DDR3-V10 PCIe 3.0 2 voies ARM: 1.99G DDR: 1.0G | 2 |
| RK3588-EVB1-LP4X-V10 PCIe 3.0 4 voies Big Core 2.4G Little Core 1.8G | RK3588-EVB4-LP4X-V10 PCIe 3.0 4 voies Big Core 2.4G Little Core 1.8G | 2 |

<!-- en PDF p.23 -->

Explication : Veuillez noter que les scénarios d'implémentation et d'application spécifiques peuvent varier selon la configuration du système, la plate-forme matérielle et les exigences du pilote.

<!-- en PDF p.24 -->

### 8.4 Orientation de l'optimisation des performances {#84-performance-optimization-direction}

<!-- en PDF p.24 -->

La direction d'optimisation du taux MSI est conforme à la direction d'optimisation d'interruption ELBI, pour référence détaillée, veuillez vous référer à la section "Contrôleur - Interrupt Rate - ELBI".

<!-- en PDF p.24 -->

## 9. Contrôleur - CPU périphérique Accès Mapping Adresse Taux de réponse {#9-controller---peripheral-cpu-access-mapping-address-response-rate}

<!-- en PDF p.24 -->

### 9.1 Présentation {#91-introduction}

<!-- en PDF p.24 -->

PCIe prend en charge le comportement d'accès CPU initiant du côté RC à travers l'interface de la barre pour lire et écrire des données périphériques, et prend également en charge le comportement d'accès CPU initiant du côté EP à travers les adresses mapées pour lire et écrire des données du côté RC.

<!-- en PDF p.24 -->

![Chiffre original en anglais — 24](/docs/rockchip-pcie-performance/assets/en-p024-figure-01.webp)

* Figure originale anglaise — 24*

<!-- en PDF p.24 -->

### 9.2 Essai APP {#92-test-app}

<!-- en PDF p.24 -->

Introduction aux tests Définissez le départ pour RK3588 EP, utilisez le processeur pour accéder à l'adresse sortante et terminez un cycle d'écriture suivi de lecture, répétant ce cycle 10 000 fois. Commandes de test RC : Définissez la fréquence élevée pour CPU/DRAM, par défaut sans ajouter de charges supplémentaires, ajoutez les charges correspondantes selon votre scénario produit.

<!-- en PDF p.25 -->

EP: Le test_memory sous u-boot, référence de commande de test EP:

<!-- en PDF p.25 -->

```text
#define TEST_ITERATIONS 3000000

#define TEST_RECORD_LENGTH 256
static uint32_t record[TEST_RECORD_LENGTH];
static volatile uint32_t value;
static uint32_t max_duration;
static uint32_t total_duration;
static uint32_t loops;

void test_memory(volatile uint32_t *address) {
    ulong duration;

    int i;

    printf("Memory write-read test starting...\n");

    for (i = 0; i < TEST_ITERATIONS; i++) {
        // Get start time
        duration = get_ticks();

        // Write to memory
        *address = 0x12345678;

        // Read from memory
        value = *address;

        // Get end time
        duration = get_ticks() - duration;

        // Update maximum duration
        if (duration > max_duration) {
            max_duration = duration;
        }

        // Accumulate total duration
        total_duration += duration;
        //printf("Iteration %d: %lu ticks\n", i + 1, duration);
        record[duration]++;
    }

    // Calculate average duration
    uint32_t average_duration = total_duration / (loops * TEST_ITERATIONS);

    printf("Maximum duration: %u ticks %lu us\n", max_duration, max_duration / (gd->arch.timer_rate_hz / 1000000));
    printf("Average duration: %u ticks %lu us\n", average_duration, average_duration / (gd->arch.timer_rate_hz / 1000000));
    printf("ticks - count (24tick/1us)\n");
    for (i = 0; i < TEST_RECORD_LENGTH; i++) {
        if (record[i])
            printf("%d - %d\n", i, record[i]);
    }
}

static int main(void)
{
        printf("mmio mem\n");
        memset(record, 0, 4 * TEST_RECORD_LENGTH);
        max_duration = 0;
        total_duration = 0;
        for (loops = 1; loops < 1000; loops++) {
            test_memory((volatile u32 *)(0xf0000000));
        }
    }
}
```

<!-- en PDF p.26 -->

### 9.3 Résultats des essais {#93-test-results}

<!-- en PDF p.26 -->

#### 9.3.1 RK3566 Gen2x1 {#931-rk3566-gen2x1}

<!-- en PDF p.26 -->

Dispositifs d'environnement de base RC: RK_EVB_3566_LP4X_V10 par défaut PCIe Gen2x1 mps 128B EP: RK3588 EVB1 PCIe Gen3x4 Résultats des tests

<!-- en PDF p.26 -->

| Descriptif | (nous) | max(us) |
| --- | --- | --- |
| Essai de base | 1.7 | 2.3 |
| Essai de charge DRAM | 1.9 | 7.9 |

<!-- en PDF p.26 -->

Remarques: RC n'a pas de charge DRAM, l'accès au processeur EP à PCIe est minimal. RC a une charge DRAM, l'accès au processeur EP à PCIe a un jeu important. Les directions d'optimisation communes pour ces questions comprennent: Se référer à la section "Ajuster les politiques du processeur pour réduire le Jitter d'accès au processeur EP aux adresses Mapped" Se reporter à la section "Ajuster les politiques de bus pour réduire le Jitter d'accès au processeur EP aux adresses Mapped" RC DRAM test de charge comprend Bit Flip et Inversed Mem tests.

<!-- en PDF p.27 -->

## 10. Périphériques - NVMe par débit {#10-peripherals---nvme-throughput}

<!-- en PDF p.27 -->

### 10.1 Méthode d'essai {#101-testing-method}

<!-- en PDF p.27 -->

#### 10.1.1 fio Simulation de CrystalMark {#1011-fio-simulation-of-crystalmark}

<!-- en PDF p.27 -->

| Élément d'essai | Point subsidiaire | Commande d'essai | Unité |
| --- | --- | --- | --- |
| SEQ1M Q32T1 LIRE |  | adb shell ./data/fio -filename=/mnt/test -direct=1 -ioprofondeur 32 -fil -rw=read -ioengine=libaio -bs=1024K -size=10G -numjobs=1 -runtime=180 -group_reporting -name=read_seq_1024k_q32_t1 | MB/s |
| SEQ1M Q32T1 ÉCRIT |  | adb shell ./data/fio -filename=/mnt/test -direct=1 -ioprofondeur 32 -fil -rw=write -ioengine=libaio -bs=1024K -size=10G -numjobs=1 -runtime=180 -group_reporting -name=write_seq_1024k_q32_t1 | MB/s |
| RND4K Q32T1 LIRE | Débit | adb shell ./data/fio -filename=/mnt/test -direct=1 -ioprofondeur 32 -file -rw=randread -ioengine=libaio -bs=4K -size=4G -numjobs=1 -runtime=180 -group_reporting -name=read_rand_4k_q32_t1 | MB/s K(IOPS) |
| RND4K Q32T1 ÉCRIT | Débit | adb shell ./data/fio -filename=/mnt/test -direct=1 -ioprofondeur 32 -fil -rw=randwrite -ioengine=libaio -bs=4K -size=4G -numjobs=1 -runtime=180 -group_reporting -name=write_rand_4k_q32_t1 | MB/s K(IOPS) |

<!-- en PDF p.27 -->

Explication : Si l'environnement de test n'a pas installé libaio, psync peut être utilisé comme alternative psync utilise une méthode synchrone pour simuler la soumission simultanée en vrac des requêtes d'IO au noyau avec plusieurs threads libaio emploie Kernel Native AIO, qui peut soumettre des demandes d'IO au noyau en vrac à la fois. Par rapport à psync, il a des frais généraux plus faibles, de meilleures performances et est plus approprié pour évaluer les performances NVMe. Création d'ext4 en ligne, en utilisant le système Linux comme exemple :

<!-- en PDF p.27 -->

```text
mkfs.ext4 /dev/nvme0n1
mount -t ext4 /dev/nvme0n1 /mnt
```

<!-- en PDF p.27 -->

Création de f2fs en ligne, en utilisant le système Android comme exemple:

<!-- en PDF p.27 -->

```text
make_f2fs /dev/block/nvme0n1
mount -t f2fs -o fsync_mode=nobarrier /dev/block/nvme0n1 /mnt
```

<!-- en PDF p.28 -->

### 10.2 Résultats des essais {#102-test-results}

<!-- en PDF p.28 -->

#### 10.2.1 RK3568 Gen3x2 {#1021-rk3568-gen3x2}

<!-- en PDF p.28 -->

Aperçu de l'hôte RK3568 EVB1 PCIe contrôleur Gen3x2 Le goulot d'étranglement du taux de transfert de PCIe Gen3x2 est principalement dans le contrôleur PCIe, d'où l'équipement de test CPU / DDR paramètres utilisent des configurations par défaut Périphériques Samsung 980 M.2 NVMe SSD 1TB PCIe Gen3x4 fio simulation CrystalDiskMark 8.0.1 Résultats des tests

<!-- en PDF p.28 -->

| Nom de l'essai APP | Taux de transfert MB/s | IOPS (K) |
| --- | --- | --- |
| SEQ1M Q32T1 LIRE | 1510 | \ |
| SEQ1M Q32T1 ÉCRIT | 1488 | \ |
| RND4K Q32T1 LIRE | 152 | 40 |
| RND4K Q32T1 ÉCRIT | 145 | 37 |

<!-- en PDF p.28 -->

#### 10.2.2 RK3588 Gen3x4 {#1022-rk3588-gen3x4}

<!-- en PDF p.28 -->

Aperçu de l'hôte RK3588 EVB1 PCIe Gen3x4 Host Controller Port0/1 x4 RC Fréquence fixe gros coeur 2,4G, petite noyau 1,8G, mq-deadline, f2fs nobarrier, LPDDR4X, 2112MHz Périphériques Samsung 980 M.2 NVMe SSD 1TB PCIe Gen3x4 PC CrystalDiskMark Résultats du test :

<!-- en PDF p.28 -->

| PC CrystalMark 8.0.1 | Taux de transfert MB/s | IOPS (K) |
| --- | --- | --- |
| SEQ1M Q32T1 LIRE | 3222 | \ |
| SEQ1M Q32T1 ÉCRIT | 2600 | \ |
| RND4K Q32T1 LIRE | 708 | \ |
| RND4K Q32T1 ÉCRIT | 486 | \ |

<!-- en PDF p.28 -->

fio Simulated CrystalMark 8.0.1 Résultats d'essai

<!-- en PDF p.29 -->

| Nom de l'essai APP | Taux de transfert MB/s | IOPS (K) |
| --- | --- | --- |
| SEQ1M Q32T1 LIRE | 3219.2 | \ |
| SEQ1M Q32T1 ÉCRIT | 3108.7 | \ |
| RND4K Q32T1 LIRE | 794 | 203 |
| RND4K Q32T1 ÉCRIT | 647 | 165 |

<!-- en PDF p.29 -->

#### 10.2.3 RK3588 Gen3x2 {#1023-rk3588-gen3x2}

<!-- en PDF p.29 -->

Aperçu de l'hôte RK3588 EVB1 PCIe3x4 Contrôleur d'hôte Port0 x2 RC Grandes fréquences fixes 2.4G, petite carotte 1.8G, mq-deadline, f2fs nobarrier, LPDDR4X, 2112MHz Périphériques PHISON 128G BGA SSD PC CrystalDiskMark Résultats du test :

<!-- en PDF p.29 -->

| Marque cristal 8.0.1 | Taux de transfert MB/s | IOPS (K) |
| --- | --- | --- |
| SEQ1M Q32T1 LIRE | 1615 | \ |
| RND4K Q32T1 LIRE | 434 | \ |
| SEQ1M Q32T1 ÉCRIT | 626 | \ |
| RND4K Q32T1 ÉCRIT | 230 | \ |

<!-- en PDF p.29 -->

fio Simulated CrystalMark 8.0.1 Résultats d'essai

<!-- en PDF p.29 -->

| Nom de l'essai APP | Taux de transfert MB/s | IOPS (K) |
| --- | --- | --- |
| SEQ1M Q32T1 LIRE | 1572.4 | \ |
| SEQ1M Q32T1 ÉCRIT | 600 | \ |
| RND4K Q32T1 LIRE | 422 | 101 |
| RND4K Q32T1 ÉCRIT | 355 | 90 |

<!-- en PDF p.29 -->

#### 10.2.4 RK3588s Gen2x1 {#1024-rk3588s-gen2x1}

<!-- en PDF p.29 -->

Aperçu de l'hôte RK3588s EVB1 PCIe2x1l1 Contrôleur d'hôte Port0 x1 RC Grandes cœurs de fréquences fixes 2,4G, petite noyau 1,8G, mq-deadline, f2fs nobarrier, LPDDR4X, 2112MHz

<!-- en PDF p.30 -->

Périphériques PHISON 128G BGA SSD. fio Simulation CrystalDiskMark 8.0.1 Résultats des tests

<!-- en PDF p.30 -->

| Nom de l'essai APP | Taux de transfert MB/s | IOPS (K) |
| --- | --- | --- |
| SEQ1M Q32T1 LIRE | 407 | \ |
| SEQ1M Q32T1 ÉCRIT | 350 | \ |
| RND4K Q32T1 LIRE | 400 | 102 |
| RND4K Q32T1 ÉCRIT | 134 | 32 |

<!-- en PDF p.30 -->

#### 10.2.5 RK3528 Gen2x1 {#1025-rk3528-gen2x1}

<!-- en PDF p.30 -->

Aperçu de l'hôte Contrôleur PCIe Gen2x1 RK3528 EVB2 Le taux de transfert PCIe Gen2x1 est entièrement intégré au contrôleur PCIe, d'où le périphérique de test CPU/DDR et d'autres paramètres utilisent des configurations par défaut. Périphériques Samsung 980 M.2 NVMe SSD 1TB PCIe Gen3x4 fio Simulation CrystalDiskMark 8.0.1 Résultats des tests

<!-- en PDF p.30 -->

| Nom de l'essai APP | Taux de transfert MB/s | IOPS (K) |
| --- | --- | --- |
| SEQ1M Q32T1 LIRE | 410 | \ |
| SEQ1M Q32T1 ÉCRIT | 392 | \ |
| RND4K Q32T1 LIRE | 327 | 83 |
| RND4K Q32T1 ÉCRIT | 300 | 76 |

<!-- en PDF p.30 -->

#### 10.2.6 RK3562 Gen2x1 {#1026-rk3562-gen2x1}

<!-- en PDF p.30 -->

Aperçu de l'hôte RK3562 EVB1 PCIe Gen2x1 contrôleur hôte Le goulot d'étranglement du taux de transfert de PCIe Gen2x1 est entièrement dans le contrôleur PCIe, d'où l'équipement de test CPU/DDR et d'autres paramètres utilisent la configuration par défaut. Périphériques Samsung 980 M.2 NVMe SSD 1TB PCIe Gen3x4

<!-- en PDF p.31 -->

fio Simulation CrystalDiskMark 8.0.1 Résultats des essais

<!-- en PDF p.31 -->

| Nom de l'essai APP | Taux de transfert MB/s | IOPS (K) |
| --- | --- | --- |
| SEQ1M Q32T1 LIRE | 409 | \ |
| SEQ1M Q32T1 ÉCRIT | 391 | \ |
| RND4K Q32T1 LIRE | 343 | 85 |
| RND4K Q32T1 ÉCRIT | 253 | 63 |

<!-- en PDF p.31 -->

#### 10.2.7 RK3576 Gen2x1 {#1027-rk3576-gen2x1}

<!-- en PDF p.31 -->

Aperçu de l'hôte Contrôleur PCIe 2x1 RK3576 EVB1 Le taux de transfert PCIe Gen2x1 est entièrement intégré au contrôleur PCIe, d'où l'équipement de test CPU/DDR et d'autres paramètres utilisent des configurations par défaut. Périphériques Samsung 980 M.2 NVMe SSD 1TB PCIe Gen3x4 fio Simulation CrystalDiskMark 8.0.1 Résultats des tests

<!-- en PDF p.31 -->

| Nom de l'essai APP | Taux de transfert MB/s | IOPS (K) |
| --- | --- | --- |
| SEQ1M Q32T1 LIRE | 397 | \ |
| SEQ1M Q32T1 ÉCRIT | 391 | \ |
| RND4K Q32T1 LIRE | 313 | 78 |
| RND4K Q32T1 ÉCRIT | 255 | 63 |

<!-- en PDF p.31 -->

## 11. Annexe {#11-appendix}

<!-- en PDF p.31 -->

### 11.1 Registres de tuning du contrôleur QoS PCIe dans divers SoC {#111-pcie-controller-qos-tuning-registers-in-various-socs}

<!-- en PDF p.31 -->

Les exemples de commande de registre dans le tableau ci-dessous sont configurés pour la plus haute priorité autorisée; veuillez les ajuster en fonction des conditions d'essai au besoin.

<!-- en PDF p.32 -->

| Puce | Contrôleur | Commande d'enregistrement | Numéro en dtsi |
| --- | --- | --- | --- |
| RK1808 | Pcie0 | io -4 0xfe88008 0x303 | qos_pcie |
| RK3528 | Pcie2x1 | io -4 0xff280188 0x404 | qos_pcie |
| RK3562 | Pcie2x1 | io -4 0xfeea0008 0x404 | qos_pcie |
| RK3566 RK3568 | Pcie2x1 | io -4 0xfe190008 0x80000303 | qos_pcie2x1 |
| RK3566 RK3568 | Pcie3x1 | io -4 0xf190088 0x80000303 | qos_pcie3x1 |
| RK3566 RK3568 | Pcie3x2 | io -4 0xfe190108 0x80000303 | qos_pcie3x2 |
| RK3576 | Pcie0 | io -4 0x27f0a008 0x303 | qos_mmu0 |
| RK3576 | Pcie1 | io -4 0x27f0a088 0x303 | qos_mmu1 |
| RK3588 | PCIe1L0/1/2 | io -4 0xfdf3a008 0x404 | qos_gic600_m0 |
| RK3588 | PCIe3x4 PCIe3x2 | io -4 0xfdf3a208 0x404 | qos_gic600_m1 |

<!-- en PDF p.32 -->

### 11.2 Registres de réglage du shaper de contrôleur PCIe dans certains SoC {#112-pcie-controller-shaper-adjustment-registers-in-some-socs}

<!-- en PDF p.32 -->

Le tableau suivant énumère les puces qui ont actuellement des registres de réglage du shaper, avec l'exemple de commande réglé à la granularité d'accès maximale autorisée (c.-à-d. 0xff). Les valeurs configurables autorisées vont de 0x1 à 0xff, avec des valeurs plus petites indiquant une granularité plus fine.

<!-- en PDF p.32 -->

| Puce | Contrôleur | Commande d'enregistrement | La formation du nœud en dtsi |
| --- | --- | --- | --- |
| RK3562 | Pcie2x1 | io -4 0xfeea0088 0xff | shaping_pcie |
| RK3576 | Pcie0 | io -4 0x27f0a108 0xff | Aucun |
| RK3576 | Pcie1 | io -4 0x27f0a188 0xff | Aucun |
| RK3588 | PCIe1L0/1/2 | io -4 0xfdf3a088 0xff | Aucun |
| RK3588 | PCIe3x4 PCIe3x2 | io -4 0xfdf3a288 0xff | Aucun |

<!-- en PDF p.33 -->

### 11.3 Registres de réglage des limites de bande de contrôleur PCIe dans certains SoC {#113-pcie-controller-bandwidth-limit-adjustment-registers-in-some-socs}

<!-- en PDF p.33 -->

La valeur permet de configurer une plage allant de 0 à 0x1ff, où une valeur plus petite indique une limite plus faible sur la bande passante PCIe.

<!-- en PDF p.33 -->

| Puce | Contrôleur | Commande d'enregistrement |
| --- | --- | --- |
| RK3562 | Pcie2x1 | Valeur de l'article 4 |
| RK3566 RK3568 | Pcie2x1 | Valeur io -4 0xfe19000c 0x1 io -4 0xfe190010 |
| RK3566 RK3568 | Pcie3x1 | Valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur de la valeur ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée ajoutée a eu lieue par rapport par rapport a eument a eu égard a eu lieu lieu lieu lieu lieu lieu lieu lieu lieu lieu lieu lieu lieu lieu lieu lieu a eu lieu a |
| RK3566 RK3568 | Pcie3x2 | Valeur io -4 0xfe19010c 0x1 io -4 0xfe190110 |
| RK3576 | Pcie0 | Valeur io -4 0x27f0a00c 0x1 io -4 0x27f0a010 |
| RK3576 | Pcie1 | Valeur de io -4 0x27f0a08c 0x1 io -4 0x27f0a090 |
| RK3588 | PCIe1L0/1/2 | Valeur io -4 0xfdf3a00c 0x1 io -4 0xfdf3a010 |
| RK3588 | PCIe3x4 PCIe3x2 | Valeur io -4 0xfdf3a20c 0x1 io -4 0xfdf3a210 Valeur io -4 0xfdf3a214 |

<!-- en PDF p.34 -->

### 11.4 Rajustements du vieillissement des employés de programmes de RAD liés au PCIe dans certaines provinces {#114-pcie-related-dram-scheduler-aging-adjustments-in-some-socs}

<!-- en PDF p.34 -->

| Puce | Contrôleur | Commande d'enregistrement | Remarques |
| --- | --- | --- | --- |
| RK3568 | PCIe2x1/PCIe3x2/PCIe3x1 | io -4 0xfe10002c 0x1 io -4 0xfe100030 0x1 | Le vieillissement0 des tuyaux au DDR doit être ajusté |
| RK3588(S) | PCIe1L0/1/2 | io -4 0xfe00002c 0x1 io -4 0 xfe00003c 0x1 IO -4 0xfe00202c 0x1 ion -4 0xfe00203c 0x1 ia -4 0xfe00402c 0x1 io -4 0xfe00603c 0x1 | Le port3 des quatre canaux (âge3) doit être ajusté |
| RK3588(S) | PCIe3x4 PCIe3x2 | io -4 0xfe00002c 0x1 io -4 0 xfe000038 0x1 io –4 0xfe00202c 0x1 ion -4 0xfe002038 0x1 ion –4 0xfe00402c 0x1 ion -4 0xfe00438 0x1 IO -4 0xfe00602c 0x1 | Le port2 des quatre canaux (âge2) doit être ajusté |

{% endraw %}
