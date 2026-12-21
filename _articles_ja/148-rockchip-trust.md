---
title: 'Rockchip信託: 完全なTrustZone、PSCI、安全な世界およびPANICガイド'
description: Rockchip信託:完全なTrustZone、PSCI、安全な世界とPANICガイド — V1.1.1
excerpt: 'Rockchip信託: 完全なTrustZone、PSCI、安全な世界およびPANICガイド'
translation_key: 148-rockchip-trust
slug: 148-rockchip-trust
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- トラストゾーン
- PSCI
- OP-TEE
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip信託: 完全なTrustZone、PSCI、安全な世界およびPANICガイド

ソースは V1.1.1 です。 範囲: RK3036/RK3126C/RK3288/RK322X/RK3368/RK3328/RK3399/PX30/RK3308; カーネル 3.10、4.4および 4.19. ArmSoMプラットフォーム参照のみ: ボード、SoC、SDK/BSP、trust/ATF/OP-TEE、カーネルを検証します。 ユニバーサルボードサポートの要求はありません。 中国語は中国語の数字を使用しています。EN/RU/DEは英語の数字を使用します。 ログは、ハードウェアテストではなく、ソース例です。セキュリティ設定は変更されません。

> メモリ領域、エントリアドレス、ログはソース例に属しています。別のBSPにブラインドして適用しないでください。 アドレスとレジスタ値が保存されます。 歴史あるバイナリーディストリビューションステートメントは、現在のプラットフォームごとに記述しません。

技術的なプレファス: ソースは、その役割と失敗情報収集を説明する、RockchipSDKファームウェアとして信頼を提示します。 社内エンジニアに限らず、オープンソースの基本的な機能を明示的に指摘しながら、完全なソースアクセスを記述します。 RK322x/RK3328/RK3368/RK3399/PX30 . . . これらは、現在の可用性を保証するものではありません。 本記事では、要約で置き換えるのではなく、完全な技術文書を保存します。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipツール](https://github.com/rockchip-linux/rkdeveloptool)

## 1. . ARM TrustZone(アームトラストゾーン) {#1-arm-trustzone}

ARM TrustZone [1]は、ARM Security Extensions で導入したCortex-Aプロセッサーの基本的な機能です。 ベンダー、プラットフォーム、アプリケーションを横断する一貫したプログラマーモデルをハードウェアにバックアップしたセキュアな環境で提供します。 TrustZoneは、セキュリティ保護、デジタル権利管理(DRM)、企業およびWebサービスを含む高性能アプリケーション向けのシステム全体でセキュリティアプローチです。 コアテックスAと密接に統合し、AMBA AXIバスとTrustZone専用IPを介して拡張され、ハードウェアレベルでセキュリティを提供します。 安全なメモリ、暗号化ブロック、キーボード、ディスプレイはソフトウェア攻撃から保護することができます。 ARM Trusted FirmwareとOP-TEE OS [2] を幅広く使用しており、低レベルのARMファームウェアプロジェクトの両方で統合または使用することができます。

### 1.1 システムアーキテクチャ {#11-system-architecture}

ARM TrustZone は、以下の 64 ビットアーキテクチャーで、以下の 64 ビットアーキテクチャーを使用します。 左と右にある安全な世界にシステムが分けられます。 安全な世界は、非安全な世界が非安全なリソースにアクセスできる両方のリソースにアクセスすることができます。 安全でない世界から安全なリソースへのアクセスは、ハードウェアバスの障害や同様の例外を引き起こし、リソースを取得しません。 ARMは、ファームウェアが2つの世界を橋渡しする。 安全な世界に入るためには、非安全なCPUが最初にARM SMC命令を使用してARMの信頼されたファームウェアに入ります; セキュアモニターコードは、そのアイデンティティを安全に変更し、安全な世界に入ります。 逆転は同様に動作します。 アイデンティティスイッチはハードウェアレベルのものです。 Rockchip・トラストは、ARM Trusted FirmwareとOP-TEE OSを組み合わせ、世界転換の核となる、必要なセキュア・ワールド・サービスおよびSecure Monitorを実行しています。

![英国TrustZoneアーキテクチャ図](/docs/rockchip-trust/assets/en-p006-figure-01.webp)

*英語のTrustZoneアーキテクチャ図*

![英国TrustZoneアーキテクチャ図](/docs/rockchip-trust/assets/en-p006-figure-02.webp)

*英語のTrustZoneアーキテクチャ図*

### 1.2 CPU の特権レベル {#12-cpu-privilege-levels}

次の図は、TrustZone で CPU の特権モードを示します。 64ビットCPUにはEL0、EL1、EL2、EL3があります。 世界中で、EL0/EL1は安全または非安全です。 32ビットCPUは、Mon、Hyp、SVC、ABT、IRQ、FIQ、UND、SYS、USERモードを持っています。 SVC、ABT、IRQ、FIQ、UND、SYS、USERは同様に安全でないバリアントを持っています。 Rockchip信託は、EL3とセキュアEL1として理解することができます。

![英国TrustZoneアーキテクチャ図](/docs/rockchip-trust/assets/en-p007-figure-01.webp)

*英語のTrustZoneアーキテクチャ図*

![英国TrustZoneアーキテクチャ図](/docs/rockchip-trust/assets/en-p007-figure-02.webp)

*英語のTrustZoneアーキテクチャ図*

## 2. . Rockchipプラットフォームの信頼 {#2-trust-on-rockchip-platforms}

### 2.1 導入 {#21-implementation}

説明したRockchip 64ビット SoCsは、ARM TrustedファームウェアをOP-TEE OSと併用しています。32ビットSoCはOP-TEE OSを使用します。

### 2.2 ブートフロー {#22-boot-flow}

ARMはファームウェアがEL0、EL1、EL2およびEL3およびブートの段階BL1、BL2、BL31、BL32およびBL33を信頼しました。 独自のソースは、BL1、BL2、BL31を提供します。 Rockchip は、BL31 の実装のみを使用し、BL1/BL2 独自の ZXZ を供給しています。 そのため、ARMは一般的に、BL31をRockchipで意味していますが、BL32はOP-TEE OSです。 マスロム(BL1)、ローダー(BL2)、トラスト(BL31:ARM 信頼できるファームウェア + BL32:OP-TEE OS)、Uボット(BL33) アンドロイドファームウェアのブートの順序:

```text
Maskrom -> Loader -> Trust -> U-Boot -> kernel -> Android
```

![英国TrustZoneアーキテクチャ図](/docs/rockchip-trust/assets/en-p008-figure-01.webp)

*英語のTrustZoneアーキテクチャ図*

### 2.3 ファームウェアの取得 {#23-obtaining-firmware}

ソースは、ソースコードなしでバイナリとして配布を記述します。 トラスト・バイナリーは、U-Bootプロジェクトにあります。

```text
./tools/rk_tools/bin/rk30/
./tools/rk_tools/bin/rk31/
./tools/rk_tools/bin/rk32/
./tools/rk_tools/bin/rk33/
```

uboot.imgがプラットフォーム用に構築されると、trust.imgはU-Bootルートディレクトリに同時にパッケージ化されます。 初期ファイルでは、trust.img をパッケージ化するためのバイナリーをインデックス化します。 これらの ini ファイルは U-Boot プロジェクトに含まれています:

```text
tools/rk_tools/RKTRUST/
```

開発者は、プラットフォームのビンファイルを含む、別の rkbinリポジトリをダウンロードすることもできます。

### 2.4 DTS によるエンブラリング {#24-enabling-through-dts}

#### 2.4.1 カーネル 3.10 {#241-kernel-310}

##### 2.4.1.1 32ビットプラットフォーム {#2411-32-bit-platforms}

(1) psci ノードを追加します。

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

(2) 選択またはパラメータに psci=enable を追加

```text
chosen {
    bootargs = "psci=enable vmalloc=496M cma=4M rockchip_jtag";
};
```

##### 2.4.1.2 64ビットプラットフォーム {#2412-64-bit-platforms}

(1) psci ノードを追加します。

```text
psci {
        compatible = "arm,psci-0.2";
        method = "smc";
};
```

(2) 有効メソッド = "psci" を追加し、cpu ノードの下に。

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

#### 2.4.2 カーネル 4.4+ {#242-kernel-44}

##### 2.4.2.1 32ビットプラットフォーム {#2421-32-bit-platforms}

psci ノードを追加します。

```text
psci {
        compatible = "arm,psci-1.0";
        method = "smc";
};
```

##### 2.4.2.2 64ビットプラットフォーム {#2422-64-bit-platforms}

(1) psci ノードを追加します。

```text
psci {
        compatible = "arm,psci-1.0";
        method = "smc";
};
```

(2) 有効メソッド = "psci" を追加し、cpu ノードの下に。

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

#### 2.4.3 カーネルのドキュメント {#243-kernel-documentation}

カーネルのドキュメントはPSCIの説明を次のように提供します。

```text
./Documentation/devicetree/bindings/arm/psci.txt
```

### 2.5 ランタイムの記憶および寿命 {#25-runtime-memory-and-lifetime}

#### 2.5.1 実行メモリ {#251-runtime-memory}

ARMはファームウェアがDRAMで0M-2Mをオフセットし、エントリーアドレス0x10000(64KB)で動作します。 OP-TEE OSは、プラットフォームの要件によって異なるエンドアドレスとエントリアドレス0x08400000(132M)をDRAMオフセットで実行します。

#### 2.5.2 ライフタイム {#252-lifetime}

電源オン初期化後、運用中のメモリに残っているトラスト。

### 2.6 セキュリティ {#26-security}

TrustZone では、ファームウェアは安全でない世界との間で分けられます。 Rockchip、ローダー、トラストは安全な世界で実行します。安全なドライバーやアプリケーションを除き、Uボット、カーネル、Androidは非安全な世界で実行されます。

### 2.7 関数 {#27-functions}

#### 2.7.1 PSCI(パワーステートコーディネーションインターフェース) {#271-pscipower-state-coordination-interface}

SoC IC は、特に CPU の電力管理と大きく異なる設計です。 Vendor 固有のソフトウェアシーケンスフラグメントカーネルコードと統一が困難です。 通常の開発者も、CPUアーキテクチャやIC設計に密接に依存し、十分に理解したり実装したりするのは困難である、これらの実装の詳細を必要としません。 カーネルは、CPUの電源管理をベンダーファームウェアに移行し、制御ポリシーを保持し、カーネルコードを均一にすることを好む。 そのためにPSCI(パワーステート・コオシネーション・インターフェース) [3]が導入されました。 CPU コアのパワー管理インターフェイスは、ARM SMC の指示を使用して CPU オン/オフ、ディープ システム停止、リセット、シャットダウンなどの操作を Trust に入力します。 主なインタフェース:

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

Kernel 4.4+コードパス

```text
./arch/arm/kvm/psci.c
./arch/arm/kernel/smccc-call.S
./arch/arm64/kernel/psci.c
./arch/arm64/kernel/smccc-call.S
./drivers/firmware/psci.c
./drivers/firmware/rockchip_sip.c
```

Kernel 3.10コードパス

```text
./arch/arm/kernel/psci.c
./arch/arm64/kernel/psci.c
./arch/arm/mach-rockchip/psci.c
```

#### 2.7.2 セキュアモニター {#272-secure-monitor}

セキュアモニターは、安全でない世界との間でCPU状態の変化をブリッジします。 信頼で実装されている。それなしで、CPUはセキュリティ状態を切り替えることができず、TrustZoneは目的を失うだろう。 SMC の指示を使用します。 ARM マニュアルでは、Secure Monitor Call 例外が Security Extensions の一部であることを説明しています。SMC は Secure Monitor 機能のリクエストをし、S Monitor モードへのエントリを引き起こします。

#### 2.7.3 セキュリティ設定 {#273-security-configuration}

コアテックス・アインテグレーションを超えて、TrustZoneはAMBA AXIと専用システムIPを通じて拡張します。 これらの関連IPモジュールのセキュリティ設定は、一般にTrustで設定する必要があります。

#### 2.7.4 安全なデータの保護 {#274-protection-of-secure-data}

セキュアなデータ保護には、安全な支払い、DRM、エンタープライズサービス、Webサービスセキュリティ情報のためのストレージ保護が含まれます。

## 3. . Rockchip信託のトラブルシューティング {#3-troubleshooting-rockchip-trust}

ソースは、一般に供給された Trust ファームウェアをバイナリのみとして記述します。 デバッグオプションは制限され、専用のJTAGツールが頻繁に必要です。 普通のユーザーは、Trust が失敗するような問題をデバッグし解決することができません。そのため、故障状態を保存し、Trust メンテナの十分な情報を収集します。 ユーザーは、Trust メッセージ、ファームウェアのバージョン、PANIC情報を認識する必要があります。

### 3.1 Boot-log の例 {#31-boot-log-example}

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

### 3.2 ログメッセージの特定 {#32-identifying-log-messages}

ブートメッセージとは別に、ARM Trusted Firmwareは一般的にタイムスタンプなしでこのランタイム形式を使用します。

```text
INFO: *********
```

OP-TEE OS フォーマット、タイムスタンプなし:

```text
INF [0x0] TEE-CORE: *********
```

### 3.3 ファームウェアバージョンの識別 {#33-identifying-firmware-versions}

ARMはファームウェア版を信頼しました:4c793da。

```text
NOTICE:  BL31: v1.3(debug):4c793da
```

OP-TEE OSバージョン: 27532f4(主要なgを無視)。

```text
INF [0x0] TEE-CORE:init_primary_helper:337: Initializing (1.1.0-127-g27532f4 #54
Mon Dec 18 02:01:14 UTC 2017 aarch64)
```

### 3.4 PANICメッセージの識別 {#34-identifying-panic-messages}

#### 3.4.1 ARMはファームウェアのパニックを信頼しました {#341-arm-trusted-firmware-panic}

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

#### 3.4.2 OP-TEE OSパニック {#342-op-tee-os-panic}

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

## 4. . 付録:参考文献 {#4-appendix-references}

[0] オープンソースのダウンロード:

ARMはファームウェアを信頼しました:https://github.com/ARM-software/arm-trusted-firmware

OP-TEE OS:https://github.com/OP-TEE/optee_os

[1] ARM TrustZone:

https://www.arm.com/products/security-on-arm/trustzone

https://developer.arm.com/technologies/trustzone

[2] OP-TEE ウェブサイト: https://www.op-tee.org/

[3] PSCI:http://infocenter.arm.com/help/topic/com.arm.doc.den0022c/DEN0022C_Power_State_Coordination_Interface.pdf「パワーステートコオディネーションインターフェイス PDD(ARM DEN 0022C)」

{% endraw %}
