---
title: RockchipPCIeデバイス仮想化:QEMU、KVM、SMMU、VFIOガイドの完全化
description: RockchipPCIeデバイス仮想化:QEMU、KVM、SMMU、VFIOガイドの完全完全完全QEMU、RK-KF-YF-170 V1.0.0、カーネル4.19、RK3588。
translation_key: 112-rockchip-pcie-virtualization
slug: 112-rockchip-pcie-virtualization
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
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
excerpt: RockchipPCIeデバイス仮想化:QEMU、KVM、SMMU、VFIOガイドの完全完全完全QEMU、RK-KF-YF-170 V1.0.0、カーネル4.19、RK3588。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipPCIeデバイス仮想化:QEMU、KVM、SMMU、VFIOガイドの完全化

本記事では、中国RK-KF-YF-170 V1.0.0の完全技術体(ページ4～7)と技術面を保ちます。 QEMU + ARM KVM + PCIe + SMMU + VFIOは、仮想マシンを直接PCIe周辺機器にアクセスし、NVMe SSDを取り付け、PCIe NICを接続することができます。 ソースは、SMMUとカーネル4.19でRockchipチップをカバーし、RK3588は、例えばレジスタとして登録します。 ArmSoM では、個々のボードの SoC SMMU/PCIe、カーネルブランチ、BSP、デバイスツリー、IOMMU 分離を確認します。 これは、ArmSoMハードウェア検証なしでプラットフォームリファレンスです。 中国語PDFのみが利用可能です。英語、ロシア語、ドイツ語は完全な翻訳です。 オリジナルの技術は独立した数字を持っていません。

> ソース項目が検証する: Realtek 8169の例は、デバイスID `0000`を与えます。それは保持されますが、実際のlspci出力をハードウェアで使用しています。最終の`dev->archdata.dma_coherent = false;`の回避策はソース固有のものです。ターゲット・カーネル構造と一貫性の要件を確認します。ソースは、あらかじめ構築されたラムディスクに言及しますが、PDFのみが供給され、ファームウェアではありません。この記事はそれを供給すると主張しません。この記事は、デバイスコマンドの使用を中断しません。例は、参照元ではなく、実行されません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinuxカーネル](https://github.com/rockchip-linux/kernel)

## 1. . 環境設定 {#1-environment-setup}

### 1.1 ゲストOSカーネルの設定 {#11-guest-os-kernel-configuration}

次のオプションを有効にします。

```text
CONFIG_ARM64_VA_BITS_39=y
CONFIG_ARM64_VA_BITS=39
```

以下のオプションを無効にします。

```text
CONFIG_HUGETLBFS
CONFIG_HUGETLB_PAGE
```

下記のコマンドで、ゲストOSカーネルイメージをビルドします。

```text
make ARCH=arm64
```

映像の場所:

```text
arch/arm64/boot/Image
```

### 1.2 ゲストOS ramdiskの準備 {#12-guest-os-ramdisk-preparation}

忙しいボックス、lspci、 ifconfig を含める。

### 1.3 HOST OSカーネルの設定 {#13-host-os-kernel-configuration}

rockchip_defconfig の上部に次の追加オプションを有効にします。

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

### 1.4 QEMUの準備 {#14-qemu-preparation}

Rockchipビルドルートプロジェクトを使用してコンパイルqemu。実行可能はqemu-system-aarch64という名前です。

### 1.5 ホスト OS の ramdisk の準備 {#15-host-os-ramdisk-preparation}

qemu-system-aarch64、ゲストOSカーネルイメージ、ゲストOS ramdiskイメージを含むRockchipビルドルートプロジェクトで ramdisk を生成します。プロジェクト構成とコンパイル用のビルドルートドキュメントを参照してください。ソースガイドは、必要なすべての画像を含む事前コンパイル済みの ramdisk ディレクトリを供給します。 Ubuntu では、abootimg-pack-initrd は ramdisk ディレクトリーと initrd.img を生成します。 abootimg-unpack-initrd は initrd.img をアンパックします。

## 2. . DTSの設定 {#2-dts-configuration}

### 2.1 SMMU構成 {#21-smmu-configuration}

```text
compatible = "arm,smmu-v3";
```

ARM SMMU-v3ドライバと一致する必要があります。 以下のレジスタと割込み設定は、RK3588を例として使用しています。

```text
reg = <0x0 0xfc900000 0x0 0x100000>;
```

ARM SMMU-v3 ベースアドレスとサイズ。

```text
interrupts = <GIC_SPI 369 IRQ_TYPE_EDGE_RISING>,
             <GIC_SPI 371 IRQ_TYPE_EDGE_RISING>,
             <GIC_SPI 374 IRQ_TYPE_EDGE_RISING>,
             <GIC_SPI 367 IRQ_TYPE_EDGE_RISING>;
interrupt-names = "eventq", "gerror", "priq", "cmdq-sync";
```

ドキュメント/devicetree/bindings/iommu/arm、smmu-v3.txt を参照してください。

```text
#iommu-cells = <1>;
```

デバイスストリームIDを記述するには、1つでなければなりません。ドキュメンテーション/デビストツリー/バインド/iommu/arm、smmu-v3.txtを参照してください。

### 2.2 追加PCIe設定 {#22-additional-pcie-configuration}

```text
iommu-map = <0x0 &smmu 0x0 0x10000>;
```

PCIe周辺機器用のSMUページテーブルを作成します。

## 3. . ランニング {#3-running}

1. ホストPCIeデバイスドライバをアンバインドします。 lspciを使用して、デバイスアドレスを取得します。 0002:21:00.0を仮定して、次のコマンドを実行して、それをアンバインドします。

```text
echo 0002:21:00.0 > /sys/bus/pci/devices/0002\:21\:00.0/driver/unbind
```

2. PCIeデバイスをVFIO-PCIに結合しました。 ベンダーIDと機器IDをlspciで取得します。 ソースは、Realtek 8169 PCIe NIC例をベンダーID 10ecとデバイスID 0000で使用し、以下のようにバインドします。

```text
echo 10ec 0000 > /sys/bus/pci/drivers/vfio-pci/new_id
```

3. qemuを実行します。

```text
qemu-system-aarch64 -nographic -monitor none -m 128 -machine virt,highmem=off -serial stdio -cpu host -enable-kvm  -device vfio-pci,host=0002:21:00.0 -kernel /Image -initrd /ramdisk_ok.img
```

qemu パラメータは以下で説明しています。

```text
qemu-system-aarch64
```

Rockchipビルドルートで構築された qemu 実行可能で、ホスト OS のルートファイルシステムの bin/ ディレクトリに置かれます。

```text
-m 128
```

仮想マシンにメモリの128Mを割り当てます。

```text
highmem=off
```

低い32ビットアドレススペースを使用してください。

```text
-device vfio-pci,host=0002:21:00.0
```

PCIeデバイスアドレスを使用してvfioデバイスをパラメータとして作成し、仮想マシンがアクセスできるようにします。

```text
-kernel /Image -initrd /ramdisk_ok.img
```

これらは、それぞれ、ゲストOSカーネルイメージとroot-filesystemイメージを指定します。どちらの画像もホストOSルートファイルシステムのルートディレクトリに配置されます。

4. 仮想マシンが起動した後、PCIe NIC を次のコマンドで設定します。

```text
ifconfig eth0 up

ifconfig eth0 192.168.31.120 netmask 255.255.255.0

route add default gw 192.168.31.1
```

実際のネットワークのアドレスとゲートウェイを設定します。

5. 下記のコマンドでネットワーク接続をテストします。

```text
ping 8.8.8.8
```

通常、ping出力が表示されるはずです。

## 4. . 問題の残留 {#4-remaining-issue}

仮想マシンでは、PCIeデバイスはデフォルトで一貫性を設定しているため、割り当てられたdmaバッファはキャッシュ可能で、データ一貫性の問題を引き起こします。 これを避けるために、ソースは、次のように仮想マシンPCIeデバイスプローブ中にデバイス非コヒーレントを設定する必要があります。

```text
dev->archdata.dma_coherent = false;
```

{% endraw %}
