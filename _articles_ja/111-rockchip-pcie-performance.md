---
title: RockchipPCIeパフォーマンス:DMA、バー、インタールプト、NVMeテストとバスチューニング
description: RockchipPCIeパフォーマンス:DMA、バー、インタールプト、NVMeテストとバスチューニング — RK-KF-YF-460 V2.9.0
excerpt: RockchipPCIeパフォーマンス:DMA、バー、インタールプト、NVMeテストとバスチューニング — RK-KF-YF-460 V2.9.0
translation_key: 111-rockchip-pcie-performance
slug: 111-rockchip-pcie-performance
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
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

# RockchipPCIeパフォーマンス:DMA、バー、インタールプト、NVMeテストとバスチューニング

ソース: RK-KF-YF-460 V2.9.0, PCIeとLinux 4.4以降でチップをカバー. これは、プラットフォームの参照です. 実際のArmSoMボードSOCを確認します, PCIe配線, SDK / BSP, カーネルと周辺機器. すべてのパフォーマンステーブルは、ソースベンダーEVBの結果です, ないArmSoM測定. 中国は、中国の数字を使用しています; 他の言語は、英語の数字を使用します. レジスタ, ファームウェア, 電力 - およびフォーマットの例は、バックアップされたハードウェアのテストと実際の検証に必要があり、BSP.

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

<!-- en PDF p.6 -->

## 1. . 背景: {#1-background}

<!-- en PDF p.6 -->

### 1.1 導入事例 {#11-introduction}

<!-- en PDF p.6 -->

このドキュメントでは、RK PCIe アプリケーションとテスト方法に関連するパフォーマンスメトリックを紹介しています。テストの目的は、単純で正確で制御可能なアプリケーションインタフェースを介して、対応するパフォーマンスメトリックを取得することです。 「背景」セクションは、主にテストプロセスに関与する知識背景のいくつかをカバーし、「Brief はじめに to Transfer rate」セクションは、PCIeの理論的計算データを提供し、残りのセクションは特定の性能メトリックとその試験方法について説明します。

<!-- en PDF p.6 -->

### 1.2 PCIe sysfs の {#12-pcie-sysfs}

<!-- en PDF p.6 -->

Linux PCIe は、主に以下のリソースを提供する sysfs インターフェイスをサポートしています。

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

詳細な参照のため:

<!-- en PDF p.7 -->

## 2. . 転送料金の紹介 {#2-introduction-to-transfer-rates}

<!-- en PDF p.7 -->

### 2.1 PCIe帯域幅 {#21-pcie-bandwidth}

<!-- en PDF p.7 -->

| PCIe の生成 | スキームのエンコーディング | 転送速度 | x1レーン | x2レーン | x4レーン | x8レーン |
| --- | --- | --- | --- | --- | --- | --- |
| 1.0 | 8b/10b | 2.5GT/sの | 250MB/s | 500MB/s | 1GB/s | 2GB/s |
| 2.0 | 8b/10b | 5GT/sの | 500MB/s | 1GB/s | 2GB/s | 4GB/s |
| 3.0 | 128b/130b | 8GT/sの | 984.6MB/s | 1.969GB/s | 3.938GB/s | 7.877GB/s |
| 4.0 | 128b/130b | 16GT/sの | 1.969GB/s | 3.938GB/s | 7.877GB/s | 15.754GB/s |

<!-- en PDF p.7 -->

転送速度 転送速度は、転送量が追加のスループットを提供していないオーバーヘッドビットを含むので、毎秒、GT /秒、ビット数ではなく、データ転送速度です。 例えば、PCIe 1.xとPCIe 2.xは、元のチャネルの帯域幅の20%(2/10)を占める8b / 10bエンコーディングスキームを使用します。 GT /秒:ギガトランザクション/秒、つまり毎秒トランザクションの数を意味します。 Gbps: Giga Bits Per Second。GT/sとGbpsの比例した変換関係はありません。 PCIe利用可能な帯域幅スループット = 転送速度 * スキームをエンコードする例: PCIe 2.0プロトコルの各レーンは、58 / 10 = 4 Gbps = 500 MB / sのレートをサポートし、PCIeの場合

<!-- en PDF p.7 -->

2.0 x8 チャンネル、x8 の利用可能な帯域幅は 48 = 32 Gbps = 4 GB/s です。

<!-- en PDF p.7 -->

### 2.2 PCIe TLP損失 {#22-pcie-tlp-loss}

<!-- en PDF p.7 -->

パケットヘッダ、パケットテール(LCRC、ECRCなど)、データリンクレイヤー等で追加したパケット番号、データリンクレイヤー等による実際のデータペイロード率は帯域幅と比較して下がります。

<!-- en PDF p.8 -->

![オリジナル英語図 — 8](/docs/rockchip-pcie-performance/assets/en-p008-figure-01.webp)

*オリジナル英語図 — 8*

<!-- en PDF p.8 -->

28バイトのTLPオーバーヘッドは、ヘッダー(16バイト)、オプションECRC(4バイト)、LCRC(4バイト)、シーケンス番号(2バイト)、およびフラミングシンボルSTPとEND(2バイト)を含む最も冗長な伝送パケットです。 したがって、Gen3 PCIe帯域幅を例として服用してください。

<!-- en PDF p.8 -->

| PCIe の生成 | スキームのエンコーディング | 転送速度 | x1レーン | x2レーン | x4レーン | x8レーン |
| --- | --- | --- | --- | --- | --- | --- |
| 3.0 | 128b/130b | 8GT/sの | 984.6MB/s | 1.969GB/s | 3.938GB/s | 7.877GB/s |

<!-- en PDF p.8 -->

TLP の頭上式の会計の後で:

<!-- en PDF p.8 -->

| PCIe世代遺伝子3 | x1レーン | x2レーン | x4レーン | x8レーン |
| --- | --- | --- | --- | --- |
| PCIe帯域幅(TLP頭上) | 984.6MB/s | 1.969GB/s | 3.938GB/s | 7.877GB/s |
| TLP損失後の256Bペイロード(256/284) | 887.5MB/s | 1.775GB/s | 3.550GB/s | 7.1002GB/s |
| TLP損失後の128Bペイロード(128/156) | 807.8MB/s | 1.616GB/s | 3.232GB/s | 6.464GB/s |

<!-- en PDF p.9 -->

### 2.3 PCIeアプリケーションシナリオ転送レート {#23-pcie-application-scenarios-transfer-rates}

<!-- en PDF p.9 -->

Ack/Nak および Flow Control の DLLP などの要因の影響を考慮した場合、リンクトレーニングと速度をスキップするためのOrder Sets は実際のデータ転送率も下回ります。特定のアプリケーションシナリオでは、eDMA 転送は最適なソリューションと考えられています。

<!-- en PDF p.9 -->

## 3. . パフォーマンスの最適化の全般的な方向 {#3-general-performance-optimization-directions}

<!-- en PDF p.9 -->

### 3.1 CPUおよびDDRセットの最高の頻度 {#31-cpu-and-ddr-set-maximum-frequency}

<!-- en PDF p.9 -->

調整用DVFSとDRAM関連ソースコードを参照ください。

<!-- en PDF p.9 -->

### 3.2 CPUの操業停止ひよこ戦略 {#32-cpu-shutdown-idle-strategy}

<!-- en PDF p.9 -->

RK3588プラットフォームを例に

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

### 3.3 PCIe RC MPS戦略 {#33-pcie-rc-mps-strategy}

<!-- en PDF p.10 -->

ドキュメント "Rockchip_Developer_Guide_PCIe_CN.pdf" の「Maxペイロードサイズの設定方法」セクションを参照し、pci=pcie_bus_perf として設定しようとする場合があります。有効化後、設定されたMPSが接続されているすべての PCIeデバイスでサポートされている値であることを確認します。

<!-- en PDF p.10 -->

### 3.4 PCIeコントローラーバスQoSチューニング {#34-pcie-controller-bus-qos-tuning}

<!-- en PDF p.10 -->

PCIe 送信、特に DMA 伝送は、PCIe コントローラーから DRAM へのバスの分裂を増加させたときに、他の IP とのバスの分光を誘導するバスの分光器にバスの割り当てを占有する。このような極端なシナリオの場合、優先順位は PCIe コントローラー バス QoS を変更することによって増加することができます。このドキュメントでは、設定調整のための付録「PCIe コント ローラー QoS の登録」を参照してください。

<!-- en PDF p.10 -->

### 3.5 PCIe ASPM チューニング {#35-pcie-aspm-tuning}

<!-- en PDF p.10 -->

PCIe ASPM機能には、伝送性能に一定の衝撃がありますので、テスト中にASPM機能を無効にすることをお勧めします。実際の製品では、テストシナリオを構築することで、実際のパフォーマンスを確保するために、EP機能ドライバでASPMサポートの動的切り替えが実行できます。

<!-- en PDF p.10 -->

### 3.6 CPUポリシーを調整して、EP CPUアクセスマッピングアドレスジッタを削減 {#36-adjusting-cpu-policy-to-reduce-ep-cpu-access-mapping-address-jitter}

<!-- en PDF p.10 -->

PCIeマスターとCPUマスターがDRAMリソースに競争する特定のシナリオでは、PCIeアクセスのジッタは、次の構成によって削減することができます。RC側のSOCキャッシュの予報動作を調整し、プレフェッチを無効にします。 書き込みストリームの動作をRC側に調整し、書き込みのストリーミングを無効にします。 これらの構成は、CutionでTrust Firmwareで変更されなければならない、そして、全体的な製品は独自の要件を満たしていることを確認する必要があります。

<!-- en PDF p.10 -->

### 3.7 EP CPUアクセスマッピングアドレスジッタを削減するためのバス戦略を調整する {#37-adjusting-bus-strategy-to-reduce-ep-cpu-access-mapping-address-jitter}

<!-- en PDF p.10 -->

PCIeジッタ動作に敏感なアプリケーションについては、このドキュメントの付録にある「PCIe用DRAMスケジューラエイジングアジャッジアジャストメント」セクションを参照して、最適化のための検討してください。 RK3568例:

<!-- en PDF p.11 -->

```text
io -4 -w 0xfe100010 0xff010101 # DDR timing configuration, further communication required, can be left unchanged during testing
io -4 -w 0xfe10002c 0x1 # Aging base reduced to 1, which affects all IPs
io -4 -w 0xfe100030 0x1 # The aging coefficient for the channel where PCIe is located is reduced to 1, with both base and coefficient at 1 for the fastest response speed
```

<!-- en PDF p.11 -->

### 3.8 異常なPCIe信号によって使用される性能のジッターを監視して下さい {#38-monitoring-performance-jitters-caused-by-abnormal-pcie-signals}

<!-- en PDF p.11 -->

ドキュメント「Rockchip_Developer_Guide_PCIe_CN.pdf」の「カーネルの安定性統計」セクションを参照して、リンクリリンクやTLPリプレイなど、PCIe信号の問題によって引き起こされるパフォーマンスジッタが発生したかどうかを監視します。 重要なエラーパケット数がある場合、最適化を進める前に、信号の問題解決に優先すべきです。

<!-- en PDF p.11 -->

## 4. . PCIeバスのパフォーマンスを制限する方法 {#4-methods-to-restrict-pcie-bus-performance}

<!-- en PDF p.11 -->

PCIeデバイス間の通信は、VOP画面のフリッカリングを引き起こしているRK3562チップのPCIeモジュール、MIPI CSIビデオ録画フレームロスを引き起こしたRK3576チップのPCIe0モジュール、PCIe0モジュール、GMAC性能変動を引き起こしているRK3568チップのPCIeモジュールなど、高リアルタイム要件で他のモジュールに影響を及ぼす場合 SATAモジュールの性能劣化などを引き起こしたRK3588チップのPCIeモジュールは、個々のテストに従うことができる:付録内のPCIeコントローラーのQoS調整レジスタを参照し、逆にPCIeインターフェイスへのメモリアクセスの優先度を低下させようとする; 付録の「PCIeコントローラーのShaper Adjustment Registers」セクションを参照し、問題が緩和できるかどうか確認するためにPCIeアクセスの粒度を削減します。 PCIeの帯域幅を制限するPCIeコントローラーの帯域幅調整登録を参照し、影響を受けるモジュールを改善して製品要件を満たします。 上記対策が有効でないと、ポートマイグレーション機能を持つ既知のディスプレイモジュール(vop、vicapなど)などの影響を受けるモジュールのオンチップデータアクセスポートを移行できる構成があるかどうかを調べることができます。 適切な優先順位、シェーダー、および帯域幅の設定を見つけた後、設定パラメータは製品ボードレベルのdtsで固着できます。

<!-- en PDF p.11 -->

1. このドキュメントの付録にある「PCIe ControllersのQoS Adjustment Registers」セクションで、各PCIeコントローラーがdtsiにあるQoSノードを取得するようにチェックします。

<!-- en PDF p.11 -->

2. ボードレベルのdtsは、対応するQoSノードを参照し、テストされた優先順位と帯域幅パラメータを配置し、RK3568 PCIe2x1コントローラーを例として使用しています。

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

3. シェーパノードは、付属の「PCIeコントローラーのShaper Adjustment Registers in Some SoCs」セクションをチェックし、RK3562 PCIe2x1コントローラーを例にまとめて取得できます。

<!-- en PDF p.12 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3562-xxx.dts
+++ b/arch/arm64/boot/dts/rockchip/rk3562-xxx.dts
&shaping_pcie{
+   shaping-init = <0x5>;
};
```

<!-- en PDF p.12 -->

注: SoC dtsi が設定ノードをシェイピングする未準備のプラットフォームでは、dtsi で設定を固着させることはできませんので、直接コード内のレジスタ構成を統合してください。

<!-- en PDF p.12 -->

## 5. .. コントローラー - DMAインターフェイススループット {#5-controller---dma-interface-throughput}

<!-- en PDF p.12 -->

### 5.1理論データレート {#51-theoretical-data-rate}

<!-- en PDF p.12 -->

DMA転送速度は、理論的に「PCIe TLP損失」セクションで参照される理論値で「PCIe TLP損失」の会計後に率に近づいています。

<!-- en PDF p.12 -->

### 5.2 テスト方法 {#52-test-method}

<!-- en PDF p.12 -->

#### 5.2.1標準的なEPのテスト {#521-standard-ep-testing}

<!-- en PDF p.12 -->

試験は「標準EP機能開発」+「カーネルDMATEST」テストに基づいています:Linuxの場合、RTスレッド用のドキュメントRockchip_Developer_Guide_PCIe_CN.pdfの関連セクションを参照してください。ドキュメントRockchip_Developer_Guide_RT- Thread_PCIe_CN.mdの関連セクションを参照してください

<!-- en PDF p.13 -->

#### 5.2.2 他の変数構成 {#522-other-parameter-configuration}

<!-- en PDF p.13 -->

1. CPU および DDR のための高い頻度を置いて下さい

<!-- en PDF p.13 -->

2. PCIe RC MPS 戦略を pci=pcie_bus_perf に設定する

<!-- en PDF p.13 -->

3. リアルタイムのパフォーマンスを改善し、DMA帯域幅を正確にテストするには、DMA補完ステータスのPIOポーリングを使用する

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

### 5.3 試験結果 {#53-test-results}

<!-- en PDF p.13 -->

#### 5.3.1 RK3568 - 標準EPテスト {#531-rk3568---standard-ep-test}

<!-- en PDF p.13 -->

試験装置RC:RK3568-EVB1-DDR4-V10 PCIe 3.0 2車ARM:1.09G DDR:1.5G EP:RK3568-IOTEST-DDR3-V10 PCIe 3.0 2車線ARM:1.09G DDR:1.0Gテスト結果

<!-- en PDF p.13 -->

| DMAのサイズ | 64B | 256B | 4K | 64KB | 1MB | 4MB |
| --- | --- | --- | --- | --- | --- | --- |
| 書く | 12.2MB/s | 51.7MB/s | 529.1MB/s | 941.6MB/s | 1418.2MB/s | 1454.3MB/s |
| 読む | 6.0MB/s | 44.3MB/s | 442.3MB/s | 680.5MB/s | 938.9MB/s | 1080.2MB/s |

<!-- en PDF p.13 -->

#### 5.3.2 RK3588 - 標準EPテスト {#532-rk3588---standard-ep-testing}

<!-- en PDF p.13 -->

試験装置RC:RK3588-EVB1-LP4X-V10 PCIe 3.0 4車主要な中心2.4Gの少し中心1.8G EP:RK3588-EVB4-LP4X-V10 PCIe 3.0 4車主要な中心2.4Gの少し中心1.8G

<!-- en PDF p.14 -->

試験結果

<!-- en PDF p.14 -->

| DMAのサイズ | 64B | 256B | 4K | 64KB | 1MB | 4MB |
| --- | --- | --- | --- | --- | --- | --- |
| 書く | 14.7MB/S | 60.9MB/S | 660.6MB/S | 2313.4MB/S | 3026.1MB/S | 3066.1MB/s |
| 読む | 13.9MB/S | 52.6MB/S | 568.7MB/S | 1490.5MB/S | 1619.8MB/S | 1660.6MB/s |

<!-- en PDF p.14 -->

#### 5.3.3 RK3588 Gen2x1 - 標準EPテスト {#533-rk3588-gen2x1---standard-ep-test}

<!-- en PDF p.14 -->

試験装置RC:RK3588-EVB1-LP4X-V10 PCIe 3.0 4車高コア2.4Gローコア1.8G EP:RK3588-EVB4-LP4X-V10 PCIe 3.0 4車線(Gen2 1車に分解される)高い中心2.4Gの低コア1.8Gの基幹1.8Gの低い中心1.8Gテスト結果の結果を出して下さい

<!-- en PDF p.14 -->

| DMAのサイズ | 64B | 256B | 4K | 64KB | 1MB | 4MB |
| --- | --- | --- | --- | --- | --- | --- |
| 書く | 3.8MB/S | 14.6MB/S | 152.7MB/S | 362.6MB/S | 419.5MB/S | 427.1MB/s |
| 読む | 3.8MB/S | 14.7MB/S | 146.8MB/S | 360.5MB/S | 419.2MB/S | 427.3MB/s |

<!-- en PDF p.14 -->

説明: このテストは参考のためだけです。 RK3588 PCIe3x4 コントローラーの DMA 機能は理論の「RK3588 - 標準 EP テスト」セクションに基づいてあるべきです。

<!-- en PDF p.14 -->

#### 5.3.4 RK1820 Gen2x1 - 標準EPテスト {#534-rk1820-gen2x1---standard-ep-test}

<!-- en PDF p.14 -->

試験装置RC:RK3588-EVB1-LP4X-V10 PCIe 3.0 4車線、大きい中心2.4Gの少し中心1.8G EP:RK1820-EVB1-V10 PCIe 2.0 1車線RK1820 SRAMの記憶試験結果

<!-- en PDF p.14 -->

| DMAのサイズ | 64B | 256B | 4K | 64KB | 128KB | 512KB |
| --- | --- | --- | --- | --- | --- | --- |
| 書く | 10MB/S | 42MB/S | 256MB/S | 400MB/S | 422MB/s | 422MB/s |
| 読む | 8MB/S | 36MB/S | 192MB/S | 310MB/S | 325MB/s | 330MB/s |

<!-- en PDF p.14 -->

説明: このテストは参照のみのためであり、転送帯域幅に関連しています。さらに、chips_connectドライバなどの実際のビジネスシナリオと組み合わせるべきです。 RK1820 DRAMメモリテスト結果

<!-- en PDF p.15 -->

| DMAのサイズ | 64B | 256B | 4K | 64KB | 128KB | 512KB |
| --- | --- | --- | --- | --- | --- | --- |
| 書く | 10MB/S | 42MB/S | 256MB/S | 401MB/S | 402MB/s | 410MB/s |
| 読む | 8MB/S | 36MB/S | 193MB/S | 314MB/S | 320MB/s | 323MB/s |

<!-- en PDF p.15 -->

説明: このテストは参照のみであり、転送帯域幅に関連しています。さらに、chips_connectドライバなどの実際のビジネスシナリオと組み合わせる必要があります。

<!-- en PDF p.15 -->

## 6. .. コントローラー - バーインターフェイススループット {#6-controller---bar-interface-throughput}

<!-- en PDF p.15 -->

### 6.1 はじめに {#61-introduction}

<!-- en PDF p.15 -->

通常、ユーザーにとって最も一般的なバーアクセス動作は、Load/Store 32bits の指示です。したがって、メトリックは「ユーザースペース負荷/ストア 32bits 指示」テストプランに基づいています。これは、Linux の PCIe sysf が提供する pci_mmap_resource インターフェイスを介して読み取り/書き込みテストを実施することによって達成されます。

<!-- en PDF p.15 -->

### 6.2 APPのテスト {#62-testing-app}

<!-- en PDF p.15 -->

詳細な手順については、付属の "resource_mmap_test.c" ソースコードを参照し、ソースコード内の次のパラメーターを確認します。例えば、デバイスメモリ属性で mmap Resource を選択します。たとえば、APP の resource2 コンピレーション メソッドは、RK3588 Android を例に使用します。

<!-- en PDF p.15 -->

```text
/home1/ldq/rk-linux/prebuilts/gcc/linux-x86/aarch64/gcc-arm-10.2-2020.11-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-gcc -mcpu=cortex-a76 -O0 -static -DROPT -o resource_mmap_test resource_mmap_test.c
```

<!-- en PDF p.15 -->

説明: コンパイルの最適化レベル -O0 は、読み取りと書き込みコマンドの最適化を回避する必要があります。

<!-- en PDF p.16 -->

### 6.3 試験結果 {#63-test-results}

<!-- en PDF p.16 -->

| RC | EP | 32bit ストア | 32bitのロード |
| --- | --- | --- | --- |
| RK3568 PCIe 3.0 2車線 | RK3588 PCIe 3.0 4車線の大きい中心2.4Gの小さい中心1.8G | 52.5MB/s | 3.7MB/s |
| RK3568 PCIe 2.0 1車線 | RK3588 PCIe 3.0 4車線の大きい中心2.4Gの小さい中心1.8G | 36.0MB/s | 2.4MB/s |
| RK3588 PCIe 3.0 4車線 | RK3588 PCIe 3.0 4車線の大きい中心2.4Gの小さい中心1.8G | 53.3MB/s | 4.2MB/s |
| RK3588 PCIe 2.0 1車線 | RK3588 PCIe 3.0 4車線の大きい中心2.4Gの小さい中心1.8G | 26.7MB/s | 2.6MB/s |
| RK3528 PCIe 2.0 1車線 | RK3588 PCIe 3.0 4車線の大きい中心2.4Gの小さい中心1.8G | 67.7MB/s | 2.3MB/s |
| RK3562 PCIe 2.0 1車線 | RK3588 PCIe 3.0 4車線の大きい中心2.4Gの小さい中心1.8G | 66.3MB/s | 2.3MB/s |
| RK3572 PCIe 2.0 1車線 | RK3588 PCIe 3.0 4車線の大きい中心2.4Gの小さい中心1.8G | 67.7MB/s | 2.4MB/s |

<!-- en PDF p.16 -->

説明: 64bits-pref (resource0..N) のテスト結果は、32bits-np (resource0.N) のものと一致しています。

<!-- en PDF p.16 -->

### 6.4 パフォーマンス最適化の方向 {#64-performance-optimization-directions}

<!-- en PDF p.16 -->

#### 6.4.1 増加データビット幅 {#641-increasing-data-bit-width}

<!-- en PDF p.16 -->

導入 PCIe Barの読み書き速度のボトルネックは、主にPCIe TLPの数によるものです。 TLPの効果的なデータペイロードの増加はTLPの数を減らすことができます。つまり、バスのLoad/Storeリクエストのデータビット幅が増加するということは、TLPの合計数を減らすことができます。 PCIeバーにアクセスするユーザーの一般的な動作は次のとおりです。 ユーザーモードロード/ストアのデータビット幅32ビット、実際の結果はアセンブリに基づいている、例えば:

<!-- en PDF p.16 -->

```text
str    w1, [x0]
```

<!-- en PDF p.16 -->

ユーザーモード ロード/ストア SIMD データビット幅 128bits これは通常、コンパイラの最適化後の動作です。例えば、-O3 コンパイルの最適化オプションを使用して SIMD をサポートする SOC は、この結果を達成する可能性があります。実際の結果は、アセンブリ結果に基づいているものです。例えば:

<!-- en PDF p.17 -->

```text
str    q1, [x1], #16
```

<!-- en PDF p.17 -->

Kernelモード ロード/ストアデータビット幅 32bits カーネルモード memset_io/memcpy_fromioインターフェイス テスト結果 RK3588 を例に挙げます。

<!-- en PDF p.17 -->

| アクセス行動 | 店舗(MB/s) | ロード(MB/s) |
| --- | --- | --- |
| ユーザー モード ロード/ストア 32bits | 53 | 4 |
| ユーザー モード 負荷/貯えられたSIMD 128bits | 203 | 16 |
| カーネルモード ロード/ストア 32bits | 53 | 4 |
| カーネルモード memset_io/memcpy_fromio | 106 | 7 |

<!-- en PDF p.17 -->

説明: テスト環境: RC: RK3588-EVB1-LP4X-V10 PCIe 3.0 4レーン ビッグコア 2.4G 小さなコア 1.8G EP: RK3588-EVB4-LP4X-V10 PCIe 3.0 4レーン 大きな 2.4G 小さなコア 2.4G コア 1.8G ユーザーモード ロード/ストア 32bit アクセス動作、 V8 ガイド: V8a 参照: V8

<!-- en PDF p.17 -->

```text
LDR <Wt>, [<Xn|SP>, (<Wm>|<Xm>){, <extend> {<amount>}}]
STR <Wt>, [<Xn|SP>, (<Wm>|<Xm>){, <extend> {<amount>}}]
```

<!-- en PDF p.17 -->

ユーザー モード 負荷/貯えて下さい SIMD 128bit アクセスの行動、アセンブリV8-aの指示の参照:

<!-- en PDF p.17 -->

```text
LDR <Qt>, [<Xn|SP>, (<Wm>|<Xm>){, <extend> {<amount>}}]
STR <Qt>, [<Xn|SP>, (<Wm>|<Xm>){, <extend> {<amount>}}]
```

<!-- en PDF p.17 -->

カーネルモード ロード/ストア 32bits

<!-- en PDF p.17 -->

#### 6.4.2 多読化 - 効果が大きい {#642-multi-threading---ineffective}

<!-- en PDF p.17 -->

同時実行中のresource_mmap_test.cの複数のインスタンス, 異なるバーへの読み書き, バス利用が増加しなかった論理アナライザによって確認. 重要な改善のない実際の帯域幅のために (10%を超えることはありません), 帯域幅の利用も増加していませんでした, しかし、確かに異なるバースペースでTLPの代替状況を観察しました.

<!-- en PDF p.18 -->

## 7. . コントローラ - 中断応答速度 - ELBI {#7-controller---interrupt-response-speed---elbi}

<!-- en PDF p.18 -->

### 7.1 はじめに {#71-introduction}

<!-- en PDF p.18 -->

DWC PCIe EPモードのELBI(Endpoint Local Interrupt Bypass)は、EP(エンドポイント)構成スペースのマッピングによって実装されています。RCは、ELBIマッピングレジスタにELBIマッピングを記述することで、EPのELBI割込みをERBIにトリガーし、EPシステムの応答性を高めます。ELBI割込みの応答速度は、主にEPシステムの帯域幅、およびデバイスの最適化機能などの要因によって異なります。

<!-- en PDF p.18 -->

### 7.2 試験APP {#72-testing-app}

<!-- en PDF p.18 -->

PCIe ELBI RCエンドポイントパケット送信コード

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

PCIe ELBI RCエンドポイントパケット送信コードの統合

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

PCIe ELBI EPエンドポイント速度測定コード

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

PCIe ELBI EPエンドポイント速度測定コードの統合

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

### 7.3 試験結果 {#73-test-results}

<!-- en PDF p.20 -->

| RC | EP | デフォルトレイテンシ(us) |
| --- | --- | --- |
| RK3568-EVB1-DDR4-V10 PCIe 3.0 2車ARM: 1.99G DDR:1.5G | RK3568-IOTEST-DDR3-V10 PCIe 3.0 2車線 ARM: 1.99G DDR: 1.0G | 6 |
| RK3588-EVB1-LP4X-V10 PCIe 3.0 4車大きい中心2.4Gの少し中心1.8G | RK3588-EVB4-LP4X-V10 PCIe 3.0 4車大きい中心2.4Gの少し中心1.8G | 6 |

<!-- en PDF p.20 -->

説明:システム構成、ハードウェアプラットフォーム、およびドライバー要件に応じて、特定の実装とアプリケーションシナリオが異なる可能性があることに注意してください。

<!-- en PDF p.20 -->

### 7.4 パフォーマンスの最適化の方向 {#74-performance-optimization-direction}

<!-- en PDF p.20 -->

ELBI割込み応答速度は、主にEPシステムバス帯域幅、デバイスのドライバーの最適化レベル、プロセッサの処理能力などの要因に依存します。 RK3588を例に挙げます。

<!-- en PDF p.21 -->

| モデル | デフォルトレイテンシ(us) | 会員登録 読み取り/書き込み速度(us/s) | CPU_SLEEPモード無効な待ち時間(例) | CPU 固定頻度 最高の頻度 潜伏(us) |
| --- | --- | --- | --- | --- |
| RK3588 | 6 | 2 | 6 | 4 |

<!-- en PDF p.21 -->

説明: 読み取り/書き込み速度を登録します。RCがELBIの書き込み設定インターフェイスを呼び出すことでELBIリクエストを開始した最大レートです。ただし、EPの割込みスケジュール応答時間により得られる実際の応答速度は、この結果よりも低いことになります。

<!-- en PDF p.21 -->

## 8. . コントローラ - 中断応答速度 - MSI {#8-controller---interrupt-response-speed---msi}

<!-- en PDF p.21 -->

### 8.1 導入 {#81-introduction}

<!-- en PDF p.21 -->

MSI(メッセージ信号送信インタールプ)は、PCIeの中断伝達メカニズムの一種です。 MSIは、特定のメッセージアドレスに中断メッセージを送信することによって、中断をトリガーします。 各デバイスには複数のメッセージアドレスが格納され、各アドレスは割り込みに対応するためです。 これは、中断リクエストの並列処理を可能にし、応答速度とシステム性能を大幅に向上させます。 MSI割込み応答率は、RCシステムバスの帯域幅、デバイスのドライバーの最適化レベル、プロセッサの処理能力など要因によって異なります。 一般的に、MSI割込み条件は、MSIの負荷速度とシステム性能を著しく低下させる可能性があります。

<!-- en PDF p.21 -->

### 8.2テストAPP {#82-test-app}

<!-- en PDF p.21 -->

PCIe MSI EPエンドポイントパケット伝送コード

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

PCIe MSI EPエンドポイントパケット伝送コードの統合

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

PCIe MSI RCエンドポイント速度測定コード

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

PCIe MSI RCエンドポイント速度測定コードの呼び出しリファレンス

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

### 8.3 テスト結果 {#83-test-results}

<!-- en PDF p.23 -->

| RC | EP | デフォルトレイテンシ(us) |
| --- | --- | --- |
| RK3568-EVB1-DDR4-V10 PCIe 3.0 2車ARM: 1.99G DDR:1.5G | RK3568-IOTEST-DDR3-V10 PCIe 3.0 2車線 ARM: 1.99G DDR: 1.0G | 2 |
| RK3588-EVB1-LP4X-V10 PCIe 3.0 4車大きい中心2.4Gの少し中心1.8G | RK3588-EVB4-LP4X-V10 PCIe 3.0 4車大きい中心2.4Gの少し中心1.8G | 2 |

<!-- en PDF p.23 -->

説明:システム構成、ハードウェアプラットフォーム、およびドライバー要件に応じて、特定の実装とアプリケーションシナリオが異なる可能性があることに注意してください。

<!-- en PDF p.24 -->

### 8.4 パフォーマンスの最適化の方向 {#84-performance-optimization-direction}

<!-- en PDF p.24 -->

MSI率の最適化方向はELBI割込みの最適化方向と一致しており、詳細な参照については、「Controller - Interrupt Response Rate - ELBI」セクションを参照してください。

<!-- en PDF p.24 -->

## 9. . コントローラー - 周辺CPUアクセスマッピングアドレス応答率 {#9-controller---peripheral-cpu-access-mapping-address-response-rate}

<!-- en PDF p.24 -->

### 9.1 はじめに {#91-introduction}

<!-- en PDF p.24 -->

PCIeは、バーインターフェースからRC側からCPUアクセス動作を開始し、周辺データを読み取り、書き込み、EP側からCPUアクセス動作を促すとともに、マップされたアドレスからRC側でデータを読み書きするなどをサポートしています。

<!-- en PDF p.24 -->

![オリジナル英語図 — 24](/docs/rockchip-pcie-performance/assets/en-p024-figure-01.webp)

*オリジナル英語図 — 24*

<!-- en PDF p.24 -->

### 9.2 テストAPP {#92-test-app}

<!-- en PDF p.24 -->

導入のテスト RK3588 EP のアウトバウンドを設定し、CPU を使用してアウトバウンド アドレスにアクセスし、読み直し、このサイクルを繰り返して書き込みのサイクルを完了します。テストコマンド RC: CPU/DRAM の高周波を設定します。追加負荷を追加することなく、デフォルトで、対応する負荷を製品シナリオに従って追加します。

<!-- en PDF p.25 -->

EP: u-boot、EP テスト コマンド参照の下の test_memory:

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

### 9.3 試験結果 {#93-test-results}

<!-- en PDF p.26 -->

#### 9.3.1 RK3566 Gen2x1 {#931-rk3566-gen2x1}

<!-- en PDF p.26 -->

基本的な環境装置RC:RK_EVB_3566_LP4X_V10のデフォルトPCIe Gen2x1mps 128B EP:RK3588 EVB1 PCIe Gen3x4テスト結果

<!-- en PDF p.26 -->

| 説明 | エイブグ(us) | マックス(us) |
| --- | --- | --- |
| 基本テスト | 1.7 | 2.3 |
| DRAM負荷テスト | 1.9 | 7.9 |

<!-- en PDF p.26 -->

注:RCはDRAM負荷がないので、PCIeマッピングされたスペースへのEP CPUアクセスが最小限のジッタです。RCにはDRAM負荷があり、PCIeマッピングされたスペースへのアクセスには、重要なジッタがあります。このような問題に対する一般的な最適化の方向は次のとおりです。セクション「EP CPUアクセスジッターをマップされたアドレスに削減するCPUポリシーを調整する」を参照してください。セクション「EP CPUアクセスジッタをマップされたアドレスに減らすためのバスポリシーを調整する」DRAMロードテストには、Bit Flip FlipとMemテストが含まれています。

<!-- en PDF p.27 -->

## 日 時 周辺機器 - NVMe スループット {#10-peripherals---nvme-throughput}

<!-- en PDF p.27 -->

### 10.1 試験方法 {#101-testing-method}

<!-- en PDF p.27 -->

#### 10.1.1 結晶のフィオシミュレーション {#1011-fio-simulation-of-crystalmark}

<!-- en PDF p.27 -->

| 試験項目 | サブライトム | コマンドをテストする | ユニット |
| --- | --- | --- | --- |
| SEQ1M Q32T1 READの特長 |  | ./data/fio -filename=/mnt/test -direct=1 -iodepth 32 -thread -rw=read -ioengine=libaio -bs=1024K -size=10G -numjobs=1 -runtime=180 -group_reporting -name=read_seq_1024k_q32_t1 | 日 時 分 |
| SEQ1M Q32T1 WRITEの特長 |  | ./data/fio -filename=/mnt/test -direct=1 -iodepth 32 -thread -rw=write -ioengine=libaio -bs=1024K -size=10G -numjobs=1 -runtime=180 -group_reporting -name=write_seq_1024k_q32_t1 | 日 時 分 |
| RND4K Q32T1 READの特長 | ソリューション | ./data/fio -filename=/mnt/test -direct=1 -iodepth 32 -thread -rw=randread -io=libaio -bs=4K -size=4G -numjobs=1 -runtime=180 -group_reporting -name=read_rand_4k_q32_t1 | MB/s K(IOPS) の |
| RND4K Q32T1 WRITEの特長 | ソリューション | ./data/fio -filename=/mnt/test -direct=1 -iodepth 32 -thread -rw=randwrite -ioengine=libaio -bs=4K -size=4G -numjobs=1 -runtime=180 -group_reporting -name=write_rand_4k_q32_t1 | MB/s K(IOPS) の |

<!-- en PDF p.27 -->

説明: テスト環境がリバリオインストールされていない場合、psyncは代替psyncとして使用できる同期メソッドを使用して、IOリクエストの同時多量送信を複数のスレッドでカーネルにシミュレートするリバオはカーネルネイティブAIOを採用しています。これは、IOリクエストを一度にカーネルに一括して送信できます。psyncと比較して、より低いオーバーヘッド、より良いパフォーマンスがあり、NVMeパフォーマンスを評価するのに適しています。ext4、Linuxシステムを使用してLinuxシステムを作成する:

<!-- en PDF p.27 -->

```text
mkfs.ext4 /dev/nvme0n1
mount -t ext4 /dev/nvme0n1 /mnt
```

<!-- en PDF p.27 -->

オンラインでf2fsを作成する、Androidシステムを使用して例を示します。

<!-- en PDF p.27 -->

```text
make_f2fs /dev/block/nvme0n1
mount -t f2fs -o fsync_mode=nobarrier /dev/block/nvme0n1 /mnt
```

<!-- en PDF p.28 -->

### 10.2 試験結果 {#102-test-results}

<!-- en PDF p.28 -->

#### 10.2.1 RK3568 Gen3x2の特長 {#1021-rk3568-gen3x2}

<!-- en PDF p.28 -->

ホストの概要 RK3568 EVB1 PCIe Gen3x2のコントローラー Gen3x2 PCIeの移動率のネックはPCIeのコントローラーで主に、テスト装置CPU/DDRの変数使用のデフォルトの構成の周辺装置Samsung 980 M.2 NVMe SSD 1TB PCIe Gen3x4のフィオシミュレーションCrystalDiskMark 8.0.1テスト結果

<!-- en PDF p.28 -->

| APPテスト名前 | 転送速度 MB/s | IOPS(K) |
| --- | --- | --- |
| SEQ1M Q32T1 READの特長 | 1510 | \ |
| SEQ1M Q32T1 WRITEの特長 | 1488 | \ |
| RND4K Q32T1 READの特長 | 152 | 40 |
| RND4K Q32T1 WRITEの特長 | 145 | 37 |

<!-- en PDF p.28 -->

#### 10.2.2 RK3588 Gen3x4 {#1022-rk3588-gen3x4}

<!-- en PDF p.28 -->

ホストの概要 RK3588 EVB1 PCIe Gen3x4のホスト コントローラー Port0/1 x4 RCの固定頻度大きい中心2.4G、少し中心1.8G、mq-deadline、f2fs nobarrier、LPDDR4X、2112MHz Peripherals Samsung 980 M.2 NVMe SSD 1TB PCIe Gen3x4 PCの水晶DiskMarkテスト結果:

<!-- en PDF p.28 -->

| PC のクリスタルマーク 8.0.1 | 転送速度 MB/s | IOPS(K) |
| --- | --- | --- |
| SEQ1M Q32T1 READの特長 | 3222 | \ |
| SEQ1M Q32T1 WRITEの特長 | 2600 | \ |
| RND4K Q32T1 READの特長 | 708 | \ |
| RND4K Q32T1 WRITEの特長 | 486 | \ |

<!-- en PDF p.28 -->

fio によって模倣される水晶印 8.0.1 のテスト結果

<!-- en PDF p.29 -->

| APPテスト名前 | 転送速度 MB/s | IOPS(K) |
| --- | --- | --- |
| SEQ1M Q32T1 READの特長 | 3219.2 | \ |
| SEQ1M Q32T1 WRITEの特長 | 3108.7 | \ |
| RND4K Q32T1 READの特長 | 794 | 203 |
| RND4K Q32T1 WRITEの特長 | 647 | 165 |

<!-- en PDF p.29 -->

#### 10.2.3 RK3588 Gen3x2の特長 {#1023-rk3588-gen3x2}

<!-- en PDF p.29 -->

ホストの概要 RK3588 EVB1 PCIe3x4 ホスト コントローラー Port0 x2 RC 固定周波数の大きい中心 2.4G、少し中心 1.8G、mq-deadline、f2fs nobarrier、LPDDR4X、2112MHz 周辺機器 PHISON 128G BGA SSD PC の水晶DiskMark テスト結果:

<!-- en PDF p.29 -->

| クリスタルマーク 8.0.1 | 転送速度 MB/s | IOPS(K) |
| --- | --- | --- |
| SEQ1M Q32T1 READの特長 | 1615 | \ |
| RND4K Q32T1 READの特長 | 434 | \ |
| SEQ1M Q32T1 WRITEの特長 | 626 | \ |
| RND4K Q32T1 WRITEの特長 | 230 | \ |

<!-- en PDF p.29 -->

fio によって模倣される水晶印 8.0.1 のテスト結果

<!-- en PDF p.29 -->

| APPテスト名前 | 転送速度 MB/s | IOPS(K) |
| --- | --- | --- |
| SEQ1M Q32T1 READの特長 | 1572.4 | \ |
| SEQ1M Q32T1 WRITEの特長 | 600 | \ |
| RND4K Q32T1 READの特長 | 422 | 101 |
| RND4K Q32T1 WRITEの特長 | 355 | 90 |

<!-- en PDF p.29 -->

#### 10.2.4 RK3588s Gen2x1 {#1024-rk3588s-gen2x1}

<!-- en PDF p.29 -->

ホストの概要 RK3588s EVB1 PCIe2x1l1のホスト コントローラー Port0 x1 RCの固定周波数の大きい中心2.4G、少し中心1.8Gのmq-deadline、f2fsのnobarrier、LPDDR4X、2112MHz

<!-- en PDF p.30 -->

周辺機器 PHISON 128G BGA SSD. フィオシミュレーション CrystalDiskMark 8.0.1 結果

<!-- en PDF p.30 -->

| APPテスト名前 | 転送速度 MB/s | IOPS(K) |
| --- | --- | --- |
| SEQ1M Q32T1 READの特長 | 407 | \ |
| SEQ1M Q32T1 WRITEの特長 | 350 | \ |
| RND4K Q32T1 READの特長 | 400 | 102 |
| RND4K Q32T1 WRITEの特長 | 134 | 32 |

<!-- en PDF p.30 -->

#### 10.2.5 RK3528 Gen2x1 {#1025-rk3528-gen2x1}

<!-- en PDF p.30 -->

ホストの概要 RK3528 EVB2 PCIe Gen2x1のコントローラー Gen2x1 PCIeの移動率のネックはPCIeのコントローラー、それ故テスト装置CPU/DDRおよび他の変数の使用デフォルト構成内の完全にです。 周辺機器 サムスン980 M.2 NVMe SSD 1TB PCIe Gen3x4 fio シミュレーション CrystalDiskMark 8.0.1 結果

<!-- en PDF p.30 -->

| APPテスト名前 | 転送速度 MB/s | IOPS(K) |
| --- | --- | --- |
| SEQ1M Q32T1 READの特長 | 410 | \ |
| SEQ1M Q32T1 WRITEの特長 | 392 | \ |
| RND4K Q32T1 READの特長 | 327 | 83 |
| RND4K Q32T1 WRITEの特長 | 300 | 76 |

<!-- en PDF p.30 -->

#### 10.2.6 RK3562 Gen2x1 {#1026-rk3562-gen2x1}

<!-- en PDF p.30 -->

ホストの概要 RK3562 EVB1 PCIe Gen2x1のホスト・コントローラー Gen2x1 PCIeの移動率のネックはPCIeのコントローラー、それ故テスト装置CPU/DDRおよび他の変数がデフォルトの構成を使用する完全にです。 ペリフェラル サムスン980 M.2 NVMe SSD 1TB PCIe Gen3x4

<!-- en PDF p.31 -->

fioシミュレーションクリスタルDiskMark 8.0.1 結果

<!-- en PDF p.31 -->

| APPテスト名前 | 転送速度 MB/s | IOPS(K) |
| --- | --- | --- |
| SEQ1M Q32T1 READの特長 | 409 | \ |
| SEQ1M Q32T1 WRITEの特長 | 391 | \ |
| RND4K Q32T1 READの特長 | 343 | 85 |
| RND4K Q32T1 WRITEの特長 | 253 | 63 |

<!-- en PDF p.31 -->

#### 10.2.7 RK3576 Gen2x1 {#1027-rk3576-gen2x1}

<!-- en PDF p.31 -->

ホストの概要 RK3576 EVB1 PCIe 2x1のコントローラー Gen2x1 PCIeの移動率のネックはPCIeのコントローラーの内で完全に、テスト装置CPU/DDRおよび他の変数がデフォルトの構成を使用するので。 周辺機器 サムスン980 M.2 NVMe SSD 1TB PCIe Gen3x4 fio シミュレーション CrystalDiskMark 8.0.1 結果

<!-- en PDF p.31 -->

| APPテスト名前 | 転送速度 MB/s | IOPS(K) |
| --- | --- | --- |
| SEQ1M Q32T1 READの特長 | 397 | \ |
| SEQ1M Q32T1 WRITEの特長 | 391 | \ |
| RND4K Q32T1 READの特長 | 313 | 78 |
| RND4K Q32T1 WRITEの特長 | 255 | 63 |

<!-- en PDF p.31 -->

## 11.11.11 エクステンション {#11-appendix}

<!-- en PDF p.31 -->

### 11.1 PCIeコントローラーQoSのさまざまなSoCsの登録簿を調整 {#111-pcie-controller-qos-tuning-registers-in-various-socs}

<!-- en PDF p.31 -->

下記の表のレジスタコマンドの例は、優先度の高い順に設定されています。必要に応じてテスト条件に従って調整してください。

<!-- en PDF p.32 -->

| チップ | コントローラー | コマンドの登録 | dtsi のノード |
| --- | --- | --- | --- |
| RK1808 | pcie0の特長 | io -4 0xfe880008 0x303 | qos_pcie |
| RK3528 | pcie2x1の特長 | io -4 0xff280188 0x404 | qos_pcie |
| RK3562 | pcie2x1の特長 | io -4 0xfeea0008 0x404 | qos_pcie |
| RK3566 RK3568 | pcie2x1の特長 | io -4 0xfe190008 0x80000303 | qos_pcie2x1 |
| RK3566 RK3568 | pcie3x1の特長 | io -4 0xfe190088 0x80000303 | qos_pcie3x1 |
| RK3566 RK3568 | pcie3x2の特長 | io -4 0xfe190108 0x80000303 | qos_pcie3x2 |
| RK3576 | pcie0の特長 | io -4 0x27f0a008 0x303 | qos_mmu0 |
| RK3576 | pcie1の特長 | io -4 0x27f0a088 0x303 | qos_mmu1 |
| RK3588 | PCIe1L0/1/2の | io -4 0xfdf3a008 0x404 | qos_gic600_m0 |
| RK3588 | PCIe3x4 PCIe3x2 | io -4 0xfdf3a208 0x404 | qos_gic600_m1 |

<!-- en PDF p.32 -->

### 一部のSoCsの11.2 PCIeコントローラーシェーダー調整レジスタ {#112-pcie-controller-shaper-adjustment-registers-in-some-socs}

<!-- en PDF p.32 -->

次の表は、現在シェーダー調整レジスタを持つチップをリストします。コマンド例では、許可されたアクセスの粒度(つまり0xff)にセットされます。許可されたコンフィギュラブル値は0x1から0xffの範囲で、より小さい値で細かい粒度を示すものです。 調整は実際のテスト条件に基づいて行われるべきです。

<!-- en PDF p.32 -->

| チップ | コントローラー | コマンドの登録 | dtsi のノードをシェーピング |
| --- | --- | --- | --- |
| RK3562 | pcie2x1の特長 | io -4 0xfeea0088 0xff | shaping_pcie |
| RK3576 | pcie0の特長 | io -4 0x27f0a108 0xff | なし |
| RK3576 | pcie1の特長 | io -4 0x27f0a188 0xff | なし |
| RK3588 | PCIe1L0/1/2の | io -4 0xfdf3a088 0xff | なし |
| RK3588 | PCIe3x4 PCIe3x2 | io -4 0xfdf3a288 0xff | なし |

<!-- en PDF p.33 -->

### 11.3 PCIe コントローラーの帯域幅はある SoCs の調節の登録を制限します {#113-pcie-controller-bandwidth-limit-adjustment-registers-in-some-socs}

<!-- en PDF p.33 -->

値は、0から0x1ffの範囲の設定を可能にし、小さめの値はPCIe帯域幅の低い制限を示す。

<!-- en PDF p.33 -->

| チップ | コントローラー | コマンドの登録 |
| --- | --- | --- |
| RK3562 | pcie2x1の特長 | io -4 0xfeea000c 0x1 io -4 0xfeea0010 値 io -4 0xfeea0014 値 |
| RK3566 RK3568 | pcie2x1の特長 | io -4 0xfe19000c 0x1 io -4 0xfe190010 値 io -4 0xfe190014 値 |
| RK3566 RK3568 | pcie3x1の特長 | io -4 0xfe19008c 0x1 io -4 0xfe190090 値 io -4 0xfe190094 値 |
| RK3566 RK3568 | pcie3x2の特長 | io -4 0xfe19010c 0x1 io -4 0xfe190110 値 io -4 0xfe190114 値 |
| RK3576 | pcie0の特長 | io -4 0x27f0a00c 0x1 io -4 0x27f0a010 値 io -4 0x27f0a014 値 |
| RK3576 | pcie1の特長 | io -4 0x27f0a08c 0x1 io -4 0x27f0a090 値 io -4 0x27f0a094 値 |
| RK3588 | PCIe1L0/1/2の | io -4 0xfdf3a00c 0x1 io -4 0xfdf3a010 値 io -4 0xfdf3a014 値 |
| RK3588 | PCIe3x4 PCIe3x2 | io -4 0xfdf3a20c 0x1 io -4 0xfdf3a210 値 io -4 0xfdf3a214 値 |

<!-- en PDF p.34 -->

### 一部SoCのPCIe-Related DRAMスケジューラエイジング調整 {#114-pcie-related-dram-scheduler-aging-adjustments-in-some-socs}

<!-- en PDF p.34 -->

| チップ | コントローラー | コマンドの登録 | 備考 |
| --- | --- | --- | --- |
| RK3568 | PCIe2x1/PCIe3x2/PCIe3x1 | io -4 0xfe10002c 0x1 io -4 0xfe100030 0x1 | DDRへのパイプのAging0は調整を必要とします |
| RK3588(S) | PCIe1L0/1/2の | io -4 0xfe00002c 0x1 io -4 0xfe00003c 0x1 io -4 0xfe00202c 0x1 io -4 0xfe00103c 0x1 io -4 0xfe00402c 0x1 io -4 0xfe00403c 0x1 io -4 0xfe00602c 0x1 io -4 0xfe0010x1 io -4 0xfe00603c 0xfe003c 0x1 o -4 0xfe004 0x1x1 o -4 0x1 | 4チャンネルポート3(老化3)の調整 |
| RK3588(S) | PCIe3x4 PCIe3x2 | io -4 0xfe00002c 0x1 io -4 0xfe000038 0x1 io -4 0xfe00202c 0x1 io -4 0xfe002038 0x1 io -4 0xfe00402c 0x1 io -4 0xfe004038 0x1 io -4 0xfe00602c 0x1 io -4 0xfe00603 0xfe0038 0x1 o -4 0xfe0038 0x1 o -4 0xfe0038 0x1 o -4 0xfe003 0x1 o o o -4 0x1 o -4 0x1 o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o o | 全4チャンネルポート2(aging2)は調整が必要 |

{% endraw %}
