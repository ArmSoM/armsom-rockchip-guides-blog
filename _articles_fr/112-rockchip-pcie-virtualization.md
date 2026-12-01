---
title: 'Virtualisation des périphériques PCIe Rockchip : Guide complet QEMU, KVM, SMMU et VFIO'
description: 'Virtualisation complète des périphériques PCIe Rockchip: QEMU, KVM, SMMU et VFIO Guide complet — RK-KF-YF-170 V1.0.0, noyau 4.19, RK3588.'
translation_key: 112-rockchip-pcie-virtualization
slug: 112-rockchip-pcie-virtualization
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- PCIe
- QEMU
- KVM
- SMMU
- VFIO
excerpt: 'Virtualisation complète des périphériques PCIe Rockchip: QEMU, KVM, SMMU et VFIO Guide complet — RK-KF-YF-170 V1.0.0, noyau 4.19, RK3588.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Virtualisation des périphériques PCIe Rockchip : Guide complet QEMU, KVM, SMMU et VFIO

Cet article préserve le corps technique complet (pages 4-7) et la préface technique de la RK-KF-YF-170 V1.0.0. QEMU + ARM KVM + PCIe + SMMU + VFIO permet à une machine virtuelle d'accéder directement aux périphériques PCIe, y compris le montage des SSD NVMe et la connexion des NIC PCIe. La source couvre les puces Rockchip avec SMMU et noyau 4.19, en utilisant les registres RK3588 comme exemple. Pour ArmSoM, vérifier la carte individuelle de SoC SMMU/PCIe, branche du noyau, BSP, arbre de périphérique et OIMMU. Il s'agit d'une référence de plate-forme sans validation matérielle ArmSoM. Seul un PDF chinois est disponible; l'anglais, le russe et l'allemand sont des traductions complètes. L'original n'a pas de chiffres techniques indépendants.

> Éléments sources à vérifier : l'exemple Realtek 8169 donne l'ID du périphérique `0000` ; il est conservé, mais utilise la sortie lspci réelle sur le matériel. La solution finale de rechange `dev->archdata.dma_coherent = false;` est propre à la source; vérifier les structures du noyau cible et les exigences de cohérence. La source mentionne un disque préconstruit, mais seul le PDF a été fourni, pas le firmware; cet article ne prétend pas le fournir. Le non-liquant interrompt l'utilisation de l'hôte de l'appareil. Les commandes ci-dessous sont des exemples de référence et n'ont pas été exécutées.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerne Linux Rockchip](https://github.com/rockchip-linux/kernel)

## 1. Configuration de l'environnement {#1-environment-setup}

### 1.1 Configuration du noyau de l'OS invité {#11-guest-os-kernel-configuration}

Activer les options suivantes.

```text
CONFIG_ARM64_VA_BITS_39=y
CONFIG_ARM64_VA_BITS=39
```

Désactivez les options suivantes.

```text
CONFIG_HUGETLBFS
CONFIG_HUGETLB_PAGE
```

Construisez l'image du noyau OS invité avec la commande suivante.

```text
make ARCH=arm64
```

Emplacement de l'image :

```text
arch/arm64/boot/Image
```

### 1.2 Préparation du disque de ramsk de l'OS invité {#12-guest-os-ramdisk-preparation}

Inclure la boîte à tâches, lspci et ifconfig.

### 1.3 Configuration du noyau HOST OS {#13-host-os-kernel-configuration}

Activez les options supplémentaires suivantes en plus de rockchip_defconfig.

```text
CONFIG_KVM
CONFIG_VFIO
CONFIG_VFIO_PCI
CONFIG_IOMMU_SUPPORT
CONFIG_ARM_SMMU_V3
CONFIG_VFIO_IOMMU_TYPE1
CONFIG_BLK_DEV_NVME
CONFIG_R8169
CONFIG_PCIE_DW
CONFIG_PCIE_DW_HOST
CONFIG_PCIE_DW_ROCKCHIP
```

### 1.4 Préparation de l'UMCQ {#14-qemu-preparation}

Compilez qemu en utilisant le projet Rockchip buildroot. L'exécutable est nommé qemu-system-aarch64.

### 1.5 Préparation du disque de ramsk de l'OS hôte {#15-host-os-ramdisk-preparation}

Générez un disque dur avec le projet de buildroot Rockchip, y compris qemu-system-aarch64, l'image du noyau OS invité et l'image du disque dur OS invité. Référez-vous à la documentation buildroot pour la configuration et la compilation du projet. Le guide source fournit un répertoire de disque dur précompilé contenant toutes les images requises. Sous Ubuntu, abootimg-pack-initrd génère initrd.img en parallèle du répertoire ramdisk; abootimg-unpack-initrd décompacte initrd.img.

## 2. Configuration DTS {#2-dts-configuration}

### 2.1 Configuration SMMU {#21-smmu-configuration}

```text
compatible = "arm,smmu-v3";
```

Requis pour correspondre au pilote ARM SMMU-v3. La configuration d'enregistrement et d'interruption ci-dessous utilise RK3588 comme exemple.

```text
reg = <0x0 0xfc900000 0x0 0x100000>;
```

ARM SMMU-v3 adresse de base et taille.

```text
interrupts = <GIC_SPI 369 IRQ_TYPE_EDGE_RISING>,
             <GIC_SPI 371 IRQ_TYPE_EDGE_RISING>,
             <GIC_SPI 374 IRQ_TYPE_EDGE_RISING>,
             <GIC_SPI 367 IRQ_TYPE_EDGE_RISING>;
interrupt-names = "eventq", "gerror", "priq", "cmdq-sync";
```

Voir Documentation/devicetree/bingues/iommu/arm,smmu-v3.txt.

```text
#iommu-cells = <1>;
```

Doit être 1 pour décrire l'ID du flux de périphérique. Voir Documentation/devicetree/bindings/iommu/arm,smmu-v3.txt.

### 2.2 Configuration supplémentaire de PCIe {#22-additional-pcie-configuration}

```text
iommu-map = <0x0 &smmu 0x0 0x10000>;
```

Créer des tables de pages SMMU pour les périphériques PCIe.

## 3. Courir {#3-running}

1. Débranchez le pilote de périphérique PCIe hôte. Utilisez lspci pour obtenir l'adresse du périphérique. En supposant 0002:21:00.0, exécutez la commande suivante pour le débrancher.

```text
echo 0002:21:00.0 > /sys/bus/pci/devices/0002\:21\:00.0/driver/unbind
```

2. Reliez le périphérique PCIe à VFIO-PCI. Obtenez l'identifiant du fournisseur et l'identifiant du périphérique avec lspci. La source utilise un exemple Realtek 8169 PCIe NIC avec l'identifiant du fournisseur 10ec et l'identifiant du périphérique 0000, et lie le fichier comme suit.

```text
echo 10ec 0000 > /sys/bus/pci/drivers/vfio-pci/new_id
```

3. Courez le qemu.

```text
qemu-system-aarch64 -nographic -monitor none -m 128 -machine virt,highmem=off -serial stdio -cpu host -enable-kvm  -device vfio-pci,host=0002:21:00.0 -kernel /Image -initrd /ramdisk_ok.img
```

Les paramètres de qemu sont expliqués ci-dessous.

```text
qemu-system-aarch64
```

L'exécutable qemu construit par Rockchip buildroot, placé dans le répertoire bin/ du système de fichiers racine OS hôte.

```text
-m 128
```

Allouer 128M de mémoire à la machine virtuelle.

```text
highmem=off
```

Utilisez l'espace d'adresse 32 bits bas.

```text
-device vfio-pci,host=0002:21:00.0
```

Créez un appareil vfio en utilisant l'adresse du périphérique PCIe comme paramètre, permettant à la machine virtuelle d'y accéder.

```text
-kernel /Image -initrd /ramdisk_ok.img
```

Ces derniers spécifient l'image du noyau OS invité et l'image du système de fichiers racine, respectivement. Les deux images sont placées dans le répertoire racine du système de fichiers racine OS hôte.

4. Après le démarrage de la machine virtuelle, configurer le NIC PCIe avec les commandes suivantes.

```text
ifconfig eth0 up

ifconfig eth0 192.168.31.120 netmask 255.255.255.0

route add default gw 192.168.31.1
```

Configurez l'adresse et la passerelle du réseau réel.

5. Tester la connectivité réseau avec la commande suivante.

```text
ping 8.8.8.8
```

Normalement, la sortie de ping doit apparaître.

## 4. Reste à régler {#4-remaining-issue}

Dans la machine virtuelle, les périphériques PCIe sont définis de manière cohérente par défaut, de sorte que les tampons dma attribués sont cacheables, ce qui cause des problèmes de cohérence des données. Pour éviter cela, la source nécessite de régler manuellement le périphérique non cohérent lors de la sonde PCIe de la machine virtuelle comme suit.

```text
dev->archdata.dma_coherent = false;
```

{% endraw %}
