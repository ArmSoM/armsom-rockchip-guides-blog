---
title: RK3399 PCIe開発者ガイド:DTS、NVMe、ASPMおよびトラブルシューティング
description: 'RK3399 PCIe 開発者ガイド: DTS、NVMe、ASPM およびトラブルシューティング — RK-KF-YF-175 V1.1.0; Linux 4.4/4.19'
translation_key: 113-rockchip-rk3399-pcie
slug: 113-rockchip-rk3399-pcie
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK3399
- PCIe
- NVMe
excerpt: 'RK3399 PCIe 開発者ガイド: DTS、NVMe、ASPM およびトラブルシューティング — RK-KF-YF-175 V1.1.0; Linux 4.4/4.19'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RK3399 PCIe開発者ガイド:DTS、NVMe、ASPMおよびトラブルシューティング

中国のRK-KF-YF-175 V1.1.0、ページ4–8の完全な技術的な翻訳。 ソースはRK3399およびカーネル4.4/4.19に適用されます。 これはプラットフォームの参照です。 いいえマッチングArmSoMボードが確認されず、すべてのArmSoMボードまたは他のSoCに拡張されません。 実際のSDK / BSP、PCIeピン、電源、デバイスツリー、および基板の周辺ドライバを確認します。 中国語PDFのみが利用可能です。すべての4つの言語は、その数字を使用します。テーブル結果は、ベンダーRK3399 EVB3の例であり、ArmSoM測定ではありません。ハードウェア検証は行われていません。

> 保持されたソースの問題: DTS の表記 `status = <okay>;` および供給の参照 `vpcie0v9-supply = <&vdd_pcie1v8>;` は、実際の BSP/schematic に対してチェックされなければ、盲目にコピーされません。 レーンの交換、電力および帯域幅のステートメントは、ソースのクレームです。 ベンダーは明示的にレーンの交換をテストしなかった。 下の fio はターゲットブロックデバイスを上書きします。 データを含むデバイスでそれを実行しません。 後電圧増加の提案は安全な操作指示ではないです;板/部品指定を超過しません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinuxカーネル](https://github.com/rockchip-linux/kernel)

## 1. . DTSの設定 {#1-dts-configuration}

1. `ep-gpios = <&gpio3 13 GPIO_ACTIVE_HIGH>;`は、PCIe PERST#リセット信号を設定します。 デバイスがスロットに差し込まれているか、またはダウンをはんだ付けするかにかかわらず、回路図内のこのピンを見つけて正しく設定します。 それ以外のリンクの確立は失敗します。

2. `num-lanes = <4>;`はPCIeデバイスで使用されているレーンの数を設定します。 通常、調整は必要ありません。ソフトウェアは、未使用車線を検出して無効にし、電力を節約します。

3. `status = <okay>;`は、ソースの正確な表記です。 `pcie0`と`pcie_phy`の両方を有効にします。 それらはデフォルトで無効になっています。PCIe検出は、周辺機器が取り付けられていないときに、大きな起動遅延を追加します。 プロジェクトは、PCIeが必要である必要があります。 使用する前に、ソースの構文に関する編集ノートを参照してください。

4. `vpcie3v3-supply = <&vdd_pcie3v3>;`はオプションで、周辺機器の3V3供給を構成します。その供給が有効である信号を制御する必要がある場合は、対応するレギュレータを例に定義します。規制設定については、`Documentation/devicetree/bindings/regulator/`を参照してください。

5. `vpcie1v8-supply = <&vdd_pcie1v8>;` — アイテム4を参照してください。

6. `vpcie0v9-supply = <&vdd_pcie1v8>;` — アイテム4を参照してください。このソース値は、正しいボード供給として確認されていないまま保持されます。

## 2. メニュー設定 {#2-menuconfig-configuration}

1. PCIe 機能の次のオプションを有効にします。

```text
CONFIG_PCI=y
CONFIG_PCI_DOMAINS=y
CONFIG_PCI_DOMAINS_GENERIC=y
CONFIG_PCI_SYSCALL=y
CONFIG_PCI_BUS_ADDR_T_64BIT=y
CONFIG_PCI_MSI=y
CONFIG_PCI_MSI_IRQ_DOMAIN=y
CONFIG_PHY_ROCKCHIP_PCIE=y
CONFIG_PCIE_ROCKCHIP=y
CONFIG_PCIEPORTBUS=y
CONFIG_PCIEASPM=y
CONFIG_PCIEASPM_POWERSAVE=y
CONFIG_PCIE_PME=y
CONFIG_GENERIC_MSI_IRQ=y
CONFIG_GENERIC_MSI_IRQ_DOMAIN=y
CONFIG_IRQ_DOMAIN=y
CONFIG_IRQ_DOMAIN_HIERARCHY=y
```

2. NVMe デバイスを有効にします。(PCIe 接続 SSD):

```text
CONFIG_BLK_DEV_NVME=y
```

3. AHCI デバイスを有効にします。 (PCIe-to-SATA アダプターの背後にある SATA SSD):

```text
CONFIG_SATA_PMP=y
CONFIG_SATA_AHCI=y
CONFIG_SATA_AHCI_PLATFORM=y
CONFIG_ATA_SFF=y
CONFIG_ATA=y
```

Note: デフォルトのオープンソース4.4カーネルは、`drivers/ata/ahci.c`にリストされているデバイスのみをサポートしています。 他のデバイスについては、デバイスメーカーやディストリビューターにお問い合わせください。

4. PCIe Wi-Fi の設定については、各 Wi-Fi ベンダーのドキュメントを参照してください。

## 3. . Kernelコマンド・ライン構成 {#3-kernel-command-line-configuration}

カーネル内の `Documentation/kernel-parameters.txt` を参照して、詳細を確認してください。 いくつかの重要なパラメーターのみがここに記述されています。

1. `nomsi`: パラメータに`pci=nomsi`を追加して、レガシー割込みを使用する。

2. `pcie_bus_safe`: ソースは、`pci=pcie_bus_safe` を PCIe 階層全体で最大ペイロードサイズ(MPS)を調整し、帯域幅を改善できると述べています。この説明は、ソースの要求として保持されます。実際のカーネルの実装とデバイスの制限を確認してください。

3. `pcie_aspm`:テストのための動的リンクの電力管理を無効にするために`pcie_aspm=off`を置きます。 それ以外の場合、デフォルト設定はハードウェア交渉に従います。

## 4. . よくある質問 {#4-frequently-asked-application-questions}

### Q1: レーンはPCBのルーティングを簡素化するために交換できますか? {#q1-can-lanes-be-interchanged-to-simplify-pcb-routing}

A1: ソースは、これが理論的に可能であると言う:RCレーン[1–4]は、ソフトウェアの変更なしでEP /スイッチレーン[1–4]に任意に対応できます。 **ベンダーは明示的にこれが実際に検証されていない状態であり、慎重に評価します。**

### Q2: 1レーン内の差分偏差は交換できますか? {#q2-can-the-differential-polarity-within-one-lane-be-interchanged}

例えば、RC lane1 RX+ から EP/switch RX-,TX+ から TX- などの RX/TX 偏光の組み合わせ?

A2: ソースは、追加のソフトウェアの処理なしでこれらの組み合わせを許可します。 PCIe 検出状態のマシンアカウントは、それらのために。

### Q3:RK3399の4レーンは1-1-1-1、2-2または他の組み合わせに分割できますか? {#q3-can-rk3399s-four-lanes-be-split-into-1-1-1-1-2-2-or-another-combination}

A3: RK3399 は 1 つの RC を持っており、この防備をサポートしていません。複数のデバイスに PCIe スイッチを使用します。ベンダーは Pericom スイッチをテストし、その時点でおそらく最も安いオプションとしてそれを記述しました。これは、現在の価格の推奨ではなく、歴史的ソースステートメントです。

### Q4: RK3399はSSDを支えますか。 {#q4-does-rk3399-support-ssds}

A4: ソースは、SATA を使用して、mSATA SSD から物理的なインターフェイスで PCIe を使用して NVMe SSD を区別します。後者は、PCIe-to-SATA または USB-to-SATA アダプターを使用します。

### Q5:NVMeの最大容量は? 起動ドライブは? {#q5-what-is-the-maximum-nvme-capacity-and-can-it-be-a-boot-drive}

A5: ソースは、ドライバではなくファイルシステムに容量制限を属性します。 RK3399は、U-BootからNVMeブートサポートを開始することができ、MetROMがNVMeやPCIeドライバを持っていないため、ミニローダーを保持するために追加のSPI-NORを必要とする。

### Q6:NVMeデバイスで帯域幅が達成され、どのようにテストされるか? {#q6-what-bandwidth-is-achieved-with-an-nvme-device-and-how-is-it-tested}

A6: ベンダーは fio を使用しました。 静的にリンクされている libaio で独自の fio を構築します。 元のコマンドとベンダーの結果が続きます。 これらは ArmSoM 測定ではありません。

```sh
./fio -filename=/dev/block/nvme0n1 -direct=1 -iodepth 4 -thread=1 -rw=write -ioengine=libaio -bs=1M -size=200G -numjobs=30 -runtime=60 -group_reporting -name=my
```

![ベンダーテストテーブル(中国語オリジナル)](/docs/rockchip-rk3399-pcie/assets/cn-p006-figure-01.webp)

フィオ・RK3399 EVB3・PCIe1.0×4・ペイロード:256・SSD: Samsung SM961 MZVPW256HEGL

| 試験結果 | iodepth(オオオディープ) | スレッド | ioengine(オオオエンジン) | パフォーマンス | AVG IOPS(エイブ・アイプ) |
| --- | --- | --- | --- | --- | --- |
| 1Mシーケンシャル読み取り | 4 | 1 | ライバリオ | 784032KB/s |  |
| 1Mシーケンシャル書き込み | 4 | 1 | ライバリオ | 792945KB/s |  |
| 4K ランダム 書き込み | 64 | 6 | ライバリオ |  | 194343 |
| 8Kランダム書き込み | 64 | 6 | ライバリオ |  | 98200 |
| 16K ランダム 書き込み | 64 | 6 | ライバリオ |  | 49159 |
| 4Kランダム読み込み | 64 | 6 | ライバリオ |  | 170677 |
| 8Kランダム読み込み | 64 | 6 | ライバリオ |  | 93934 |
| 16Kランダム読み込み | 64 | 6 | ライバリオ |  | 44893 |

![ベンダーテストテーブル(中国語オリジナル)](/docs/rockchip-rk3399-pcie/assets/cn-p006-figure-02.webp)

フィオ・RK3399 EVB3・PCIe2.0×4・ペイロード:256・SSD: Samsung SM961 MZVPW256HEGL

| 試験結果 | iodepth(オオオディープ) | スレッド | ioengine(オオオエンジン) | パフォーマンス | AVG IOPS(エイブ・アイプ) |
| --- | --- | --- | --- | --- | --- |
| 1Mシーケンシャル読み取り | 4 | 1 | ライバリオ | 1452.2MB/s |  |
| 1Mシーケンシャル書き込み | 4 | 1 | ライバリオ | 1039.1MB/s |  |
| 4K ランダム 書き込み | 64 | 6 | ライバリオ |  | 208538 |
| 8Kランダム書き込み | 64 | 6 | ライバリオ |  | 105924 |
| 16K ランダム 書き込み | 64 | 6 | ライバリオ |  | 47737 |
| 4Kランダム読み込み | 64 | 6 | ライバリオ |  | 246223 |
| 8Kランダム読み込み | 64 | 6 | ライバリオ |  | 174749 |
| 16Kランダム読み込み | 64 | 6 | ライバリオ |  | 80787 |

### Q7: RK3399は、ディスクリートGPUをサポートしていますか? {#q7-does-rk3399-support-a-discrete-gpu}

A7: ARM ドライバーが利用可能な場合、理論的にはい、ソースは実用的ではないと述べています。物理 PCIe バスアドレスのスペースの 32M だけは、通常、ディスクリート GPU 未満で、バーに利用可能です。スイッチはこれを解決しません。アドレス空間自体を必要とし、RC のアドレス空間要件を増加させます。

### Q8:PCIeデバイスがどの電源を使用するか? {#q8-which-power-supplies-do-pcie-devices-use}

A8: ソースは、0.9V、3V3、3V3_AUXと12Vをリストします。 これは、主にPCIe Wi-Fiと3V3と、ほとんどのデバイスで0.9Vを関連付けます。 補助3V3_AUXは、デバイスが動作し続ける必要があるときにサスペンションの間に電源残さなければなりません。 例えば、ホストをW-Fiが動かす。 12Vは、GPUおよび実際の要件に応じて、GPUWW-Fiなどの高出力機器が使用されます。

### Q9:RK3399でASPMを制御する方法は? {#q9-how-can-aspm-be-controlled-on-rk3399}

A9: 5つの方法が与えられる:

1. カーネルコマンドラインに`pcie_aspm=off`を追加します。
2. コンソールで`link_state`を設定; これは、`CONFIG_PCIEASPM_DEBUG=y`を必要とします:

```text
# cat /sys/bus/pci/devices/0000:00:00.0/power/link_state
7
# echo 0 > /sys/bus/pci/devices/0000:00:00.0/power/link_state
```

3. 無効な`CONFIG_PCIEASPM`。
4. `setpci` は、例えば `setpci -s 0:0 0xd0.w=0xC00` を使用します。 ターゲットデバイスの BDF を最初に知る。
5. コンソールで`echo performance > /sys/module/pcie_aspm/parameters/policy`を実行します。

### Q10: PCIeデバイス情報をRK3399でどのように検査できますか? {#q10-how-can-pcie-device-information-be-inspected-on-rk3399}

A10:元の質問は、チップ`RK399`をスペルします。 `lspci`をデバイスにコピーし、権限を実行します。 一般的なコマンドは、プロパティと動作状態の`lspci -vvv`であり、PCIeトポロジーツリーの`lspci -t`です。 他のパラメータについては、`lspci --help`を参照してください。

### Q11: ユーザスペースからPCIeレジスタを変更する方法 {#q11-how-can-pcie-registers-be-modified-from-user-space}

A11: 対象となるBDFを`lspci`で取得した後にのみ`setpci`を使用し、プロトコル内の関連するレジスタオフセットを理解します。`setpci --help`に相談してください。このソースは、この高度なツールを呼び出し、十分なPCIeプロトコル知識なしで使用することをお勧めします。

## 5. .. トラブルシューティング {#5-troubleshooting}

### 5.1 リンクの訓練の失敗 {#51-link-training-failure}

```text
rockchip-pcie f8000000.pcie: PCIe link training gen1 timeout!
rockchip-pcie: probe of f8000000.pcie failed with error -1
```

ソースは、周辺機器が動作していないトレーニング障害を属性します。まず、`ep-gpios` をチェックし、周辺電力が現在および十分に存在するかどうかを確認します。 3.3V は理論的に十分であるべきだが、一部のデバイスに 3.8V または 4V が必要であると主張する。**これは、デバイスを過回すための非検証的な歴史的ソース要求であり、ボードやコンポーネントの限界を超えないようにします。** 電圧の電圧が十分に制限されるかどうか、このようなテストが必要です。

### 5.2 設定中にハング {#52-hang-during-configuration}

```text
[ 0.459371] pci 0000:00:00.0: bridge configuration invalid ([bus 00-00]), reconfiguring
[ 0.459585] pci 0000:01:00.0: reg 0x10: initial BAR value 0x00000000 invalid
[ 0.460043] pci 0000:01:00.1: reg 0x10: initial BAR value 0x00000000 invalid
[ 0.460503] pci 0000:01:00.2: reg 0x10: initial BAR value 0x00000000 invalid
[ 0.460535] pci 0000:01:00.2: reg 0x14: initial BAR value 0x00000000 invalid
[ 0.460904] Bad mode in Error handler detected, code 0xbf000002 -- SError
[ 0.460919] Internal error: Oops - bad mode: 0 [#1] PREEMPT SMP
[ 0.466658] Modules linked in:
[ 0.466938] CPU: 5 PID: 1 Comm: swapper/0 Not tainted 4.4.55 #41
[ 0.467464] Hardware name: Rockchip RK3399 Excavator Board edp (Android) (DT)
[ 0.468089] task: ffffffc0f2160000 ti: ffffffc0f2168000 task.ti: ffffffc0f2168000
[ 0.468752] PC is at rockchip_pcie_rd_conf+0xb8/0x138
[ 0.469200] LR is at pci_bus_read_config_dword+0x78/0xbc
```

この例では、デバイスが作動し、列挙を完了しましたが、通信は空にしました。 ソースは、このようなケースのほとんどが不十分な供給電圧または電力を属性します。

### 5.3 RK3399 PCIe PHY PLLはロックしません {#53-rk3399-pcie-phy-pll-does-not-lock}

```text
[ 0.440803] rockchip-pcie f8000000.pcie: no vpcie3v3 regulator found
[ 0.440831] rockchip-pcie f8000000.pcie: no vpcie1v8 regulator found
[ 0.440854] rockchip-pcie f8000000.pcie: no vpcie0v9 regulator found
[ 1.443759] pll lock timeout!
[ 1.443826] phy phy-phy@e220.5: phy poweron failed --> -22
[ 1.443847] rockchip-pcie f8000000.pcie: fail to power on phy, err -22
[ 1.443968] rockchip-pcie: probe of f8000000.pcie failed with error -22
```

`PCIE_AVDD_0V9`と`PCIE_AVDD_1V8`が正常な電圧と十分な供給能力を持っているかどうかを確認してください。 ソースは、このレールのLDOの供給を指定します。 実際のボード設計から確認します。

### 5.4 PCIeとUSB 3.0が同時に動作する際のエラー {#54-errors-when-pcie-and-usb-30-operate-simultaneously}

NVMe 操作中に USB デバイスがインサートされたときに、以下のソースログがシステムエラーを記録します。

```text
[ 2.801962] Unhandled fault: synchronous external abort (0x96000210) at 0xffffff800936401c
[ 2.801997] Internal error: : 96000210 [#1] PREEMPT SMP
[ 2.803157] Modules linked in:
[ 2.803437] CPU: 2 PID: 146 Comm: nvme Not tainted 4.4.16 #146
[ 2.803949] Hardware name: rockchip,rk3399-firefly-mini (DT)
[ 2.804445] task: ffffffc07187d400 ti: ffffffc071910000 task.ti: ffffffc071910000
[ 2.805108] PC is at nvme_kthread+0x84/0x1f8
[ 2.805484] LR is at nvme_kthread+0x60/0x1f8
```

ソースは、`PCIE_AVDD_0V9`が不十分または不安定であることを結論し、静電容量を追加したり、電圧を増加させる提案する。 これはトレーサビリティのために保持されます。**承認された変更ではありません**。 ハードウェア変更前の電力の完全性およびコンポーネント/ボードの評価を確認します。 指定された制限を超えて電圧を上げないでください。

{% endraw %}
