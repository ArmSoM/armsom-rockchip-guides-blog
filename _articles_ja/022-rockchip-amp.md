---
title: 'ArmSoM Rockchip AMP: 完全な開発者ガイド'
description: ArmSoM RK3588とRK3576プラットフォーム用の完全なAMPガイド:Linux、RTスレッド、RK HAL、RPMsg、メモリおよび割込み構成。
translation_key: 022-rockchip-amp
slug: 022-rockchip-amp
lang: ja
date: '2026-10-14'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products:
- Sige7
- AIM7
- Sige5
- CM5
- AIM5
tags:
- AMP
- RK3588
- RK3576
- RTスレッド
- RK・ハル
- RPMsg
keywords: ArmSoM、RockchipAMP、RK3588、RK3576、RTスレッド、RPMsg
excerpt: ArmSoM RK3588とRK3576プラットフォーム用の完全なAMPガイド:Linux、RTスレッド、RK HAL、RPMsg、メモリおよび割込み構成。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# ArmSoM Rockchip AMP: 完全な開発者ガイド

<style>.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:24px auto}.article-content th{min-width:100px}.article-content h3,.article-content h4{overflow-wrap:anywhere}</style>

このガイドは、Sige7 / AIM7(RK3588)とSige5 / CM5 / AIM5(RK3576)を含む、対応するRockchip SoCsを使用してArmSoMプラットフォーム上のAMP適応をサポートしています。 マッチングAMP SDK、U-Boot、カーネル、デバイスツリー、RT-Thread/RK HALプロジェクトを使用します。 構成をボードの回路図、実際のDDRレイアウトおよび周辺所有権に適応させます。 ソースの章、構成例、元のベンチマークデータ、イラストは全部保持されます。 ベンチマーク図は、ArmSoMで作られた測定ではなく、Rockchipから作られています。

編集者注: 最新の中国語ファイルは技術的なベースラインです。英語は同じバージョンの公式ドキュメントと照合されます。テーブルとコードのインデントが再構築されました。 RK3588 32/64 ビットのサポート表は、序文とセクション 1.2.1 で異なります。両方の元の値が残ります。 MCU アドレス変換と GPIO0 / GPIO1_IRQn の関係を実際の BSP/TRM に対して確認します。ハードウェア定数は推測されていません。修正については [EDITORIAL-NOTES.md](/docs/rockchip-amp/EDITORIAL-NOTES.md) を参照してください。

[Sige7](https://docs.armsom.org/armsom-sige7)・[Sige5](https://docs.armsom.org/armsom-sige5)・[CM5](https://docs.armsom.org/armsom-cm5)・[AIM7](https://docs.armsom.org/armsom-aim7)・[AIM5](https://docs.armsom.org/armsom-aim5)

### Rockchip AMP 開発者ガイド {#rockchip-amp-developer-guide}

ID：RK-KF-YF-160

リリースバージョン：V1.2.0

序文

概要

このドキュメントは主に、Rockchip AMP (非対称マルチプロセッシング) システムに基づくプロジェクト開発におけるエンジニアをガイドします。

サポートされているプラットフォーム

| チップモデル | プロセッサコア | Linux | RTOS | ベアメタル |
| --- | --- | --- | --- | --- |
| RK3588 | 4×ARM Cortex-A76 | カーネル5.10 | N/A | N/A |
| RK3588 | 4×ARM Cortex-A55 | カーネル5.10 | RTT 3.1-32 RTT 4.1-64 (RTT 3.1-32 RTT 4.1-64) の特長 | HAL-32 ハル 64 |
| RK3588 | 1×ARM Cortex-M0 | N/A | RTT 3.1 RTT 4.1 の特長 | HAL |
| RK3576 | 4×ARM Cortex-A72 | カーネル6.1 | N/A | N/A |
| RK3576 | 4×ARM Cortex-A53 | カーネル6.1 | RTT 4.1-32 | HAL-32 |
| RK3576 | 1×ARM Cortex-M0 | N/A | RTT 4.1 | HAL |
| RK3568 | 4×ARM Cortex-A55 | カーネル 4.19 カーネル 5.10 | RTT 3.1-32 | HAL-32 |
| RK3568 | 1×RISC-V | N/A | RTT 3.1 | HAL |
| RK3562 | 4×ARM Cortex-A53 | カーネル5.10 | RTT 4.1-32 | HAL-32 |
| RK3562 | 1×ARM Cortex-M0 | N/A | RTT 4.1 | HAL |
| RK3358 | 4×ARM Cortex-A35 | N/A | RTT 3.1-32 | HAL-32 |
| RK3308 | 4×ARM Cortex-A35 | カーネル5.10 | RTT 3.1-32 RTT 4.1-32の特長 | HAL-32 |

## 1. . 第1章 変異体マルチコアシステム {#1-chapter-1-heterogeneous-multi-core-systems}

### 1.1 概要 {#11-overview}

#### 1.1.1 ヘテロジニアス マルチコア システムの概要 {#111-introduction-to-heterogeneous-multi-core-systems}

ヘテロジニアス マルチコア システムは、同じ SoC 内の異なるプロセッサ コア上で異なるプラットフォームを独立して動作させるコンピューティング システムです。対称型マルチプロセッシング システム用の SMP (対称型マルチプロセッシング) と非対称型マルチプロセッシング システム用の AMP (非対称型マルチプロセッシング) の両方をサポートします。

ヘテロジニアス マルチコア システムでは、従来のプラットフォームの 2 つのシステムが 1 つに統合されます。従来のプラットフォームでは、Linux システムとリアルタイム システムは通常、2 つの完全に別個のシステムであり、2 つの完全なプロセッサと 2 セットの周辺回路が必要です。ただし、ヘテロジニアス マルチコア システムでは、プロセッサ コア、周辺機器、その他のリソースを適切に割り当てることで、同じ SoC チップで Linux とリアルタイム システムの両方を独立して実行できます。これにより、システムのリアルタイム要件を満たしながら、豊富なシステム ソフトウェア機能とハードウェア周辺機器の要件が満たされます。

![オリジナルRockchipAMPイラスト: 1.1.1 ヘテロジェンシーマルチコアシステム入門 — 9](/docs/rockchip-amp/assets/en-p009-fig01.webp)

ヘテロジニアス マルチコア システムは、同じ SoC チップ上の複数のリアルタイム システムの同時独立動作もサポートします。

![元のRockchipAMPの実例: 1.1.1 ヘテルゲン系マルチコアシステム入門 — 10](/docs/rockchip-amp/assets/en-p010-fig01.webp)

さらに、ヘテロジニアス マルチコア システムは、SMP + AMP モードの両方で同じ SoC チップの動作をサポートします。

![元のRockchipAMPの実例: 1.1.1 ヘテルゲン系マルチコアシステム入門 — 10](/docs/rockchip-amp/assets/en-p010-fig02.webp)

ヘテロジニアス マルチコア システムを製品設計に適用すると、費用対効果と製品サイズの点で大きな利点が得られます。これらは現在、電力、産業用制御、家庭用電化製品、自動車用電子機器など、さまざまな業界の製品に広く使用されています。

#### 1.1.2 Rockchip ヘテロジニアス マルチコア システム {#112-rockchip-heterogeneous-multi-core-system}

Rockchip ヘテロジニアス マルチコア システムは、Rockchip が提供する汎用マルチコア ヘテロジニアス システム ソリューションです。これは、AMP 非対称マルチプロセッシング システムのサポートを追加することにより、既存の SMP 対称マルチプロセッシング システムを基盤としています。このドキュメントでは主に AMP ソリューションを紹介します。これには、主に AMP ブート ソリューションと AMP 通信ソリューションが含まれます。詳細な実装原則については、このドキュメントの関連セクションで参照されています。

オペレーティング プラットフォームに関しては、Linux は標準 Linux カーネルを提供し、RTOS はオープンソースの RT-Thread を提供し、Bare-metal は RK HAL ハードウェア抽象化レイヤーに基づくベアメタル開発ライブラリを提供します。同時に、Rockchip ヘテロジニアス マルチコア システムは、RK HAL ハードウェア抽象化レイヤーに基づいて指定された RTOS を適応させるなど、顧客がより多くのオペレーティング プラットフォームに独自に適応できるようにサポートします。

![元のRockchipAMPの実例: 1.1.2 Rockchip Heterogeneous マルチコア システム — 11](/docs/rockchip-amp/assets/en-p011-fig01.webp)

プロセッサ コアに関しては、Rockchip ヘテロジニアス マルチコア システムは、SoC 内の各同種 ARM Cortex-A プロセッサ コアが独立して動作することをサポートしています。また、SoC 内の異種 ARM Cortex-M または RISC-V プロセッサ コアの独立実行もサポートしています。 Rockchip マルチコア ヘテロジニアス システムは、プロセッサ コア リソースを合理的に割り当てることにより、特定のタスクを処理に最適なプロセッサ コアに割り当て、それによって SoC が優れたパフォーマンスとエネルギー効率を発揮できるようにします。

![元のRockchipAMPの実例: 1.1.2 Rockchip Heterogeneous マルチコア システム — 11](/docs/rockchip-amp/assets/en-p011-fig02.webp)

現在、Rockchip マルチコア ヘテロジニアス システムは主に教師なし AMP 方式を採用しています。仮想化管理を使用しないため、リアルタイム システムの実行時により高速な割り込み応答が実現され、電力や産業用制御などの産業アプリケーションにおける厳しいハード リアルタイム要件を満たすことができます。

将来的には、Rockchip マルチコア ヘテロジニアス システムはオプション機能として仮想化管理も提供する予定です。 RPMsg および RemoteProc フレームワークに基づいて、標準の OpenAMP をサポートします。産業用制御産業アプリケーションの場合、Type-1 Hypervisor Jailhouse がサポートされます。 Rockchip が今後発売する SoC では、Rockchip マルチコア ヘテロジニアス システムの柔軟性と信頼性を高めるために、ハードウェア リソース分離のサポートがさらに追加されます。

### 1.2 プラットフォームのサポート {#12-platform-support}

#### 1.2.1 RK3588 {#121-rk3588}

##### 1.2.1.1 プロセッサコア {#1211-processor-cores}

| プロセッサの種類 | プロセッサコア |
| --- | --- |
| AP | 4 x ARM Cortex-A76 + 4 x ARM Cortex-A55 |
| MCU | 1×ARM Cortex-M0 |

##### 1.2.1.2 実行プラットフォームのサポート {#1212-running-platform-support}

| プロセッサコア | ARM コーテックス-A76 | ARM コーテックス-A55 | ARM コーテックス-M0 |
| --- | --- | --- | --- |
| Linuxのサポート | カーネル5.10 | カーネル5.10 | N/A |
| RTOSのサポート | N/A | RT-Thread 3.1-32 RT-Thread 4.1-32 | RT-Thread 3.1 RT-Thread 4.1 の動作 |
| ベアメタルのサポート | N/A | HAL-32 | HAL |

#### 1.2.2 RK3576 {#122-rk3576}

##### 1.2.2.1 プロセッサコア {#1221-processor-cores}

```text
Processor Cores
```

| プロセッサの種類 | プロセッサコア |
| --- | --- |
| AP | 4 x ARM Cortex-A72 + 4 x ARM Cortex-A53 |
| MCU | 1×ARM Cortex-M0 |

```text
1 x ARM Cortex-M0
```

##### 1.2.2.2 実行プラットフォームのサポート {#1222-running-platform-support}

| プロセッサコア | ARM コーテックス-A72 | ARM コーテックス-A53 | ARM コーテックス-M0 |
| --- | --- | --- | --- |
| Linuxのサポート | カーネル6.1 | カーネル6.1 | N/A |
| RTOSのサポート | N/A | RTT 4.1-32 | RTT 4.1 |
| ベアメタルのサポート | N/A | HAL-32 | HAL |

#### 1.2.3 RK3568 {#123-rk3568}

##### 1.2.3.1 プロセッサコア {#1231-processor-cores}

| プロセッサの種類 | コア構成 |
| --- | --- |
| AP | 4×ARM Cortex-A55 |
| MCU | 1×RISC-V |

##### 1.2.3.2 オペレーティングプラットフォームのサポート {#1232-operating-platform-support}

```text
Processor Cores
```

| プロセッサコア | ARM コーテックス-A55 | RISC-V |
| --- | --- | --- |
| Linuxのサポート | カーネル 4.19 カーネル 5.10 | N/A |
| RTOSのサポート | RTT 3.1-32 | RTT 3.1 |
| ベアメタルのサポート | HAL-32 | HAL |

#### 1.2.4 RK3562 {#124-rk3562}

##### 1.2.4.1 プロセッサコア {#1241-processor-cores}

```text
Processor Type
```

| プロセッサの種類 | プロセッサコア |
| --- | --- |
| AP | 4×ARM Cortex-A53 |
| MCU | 1×ARM Cortex-M0 |

```text
MCU
```

##### 1.2.4.2 サポートされているオペレーティング プラットフォーム {#1242-supported-operating-platforms}

| プロセッサコア | ARM コーテックス-A53 | ARM コーテックス-M0 |
| --- | --- | --- |
| Linuxのサポート | カーネル5.10 | N/A |
| RTOSのサポート | RTT 4.1-32 | RTT 4.1 |
| ベアメタルのサポート | HAL-32 | HAL |

#### 1.2.5 RK3358 {#125-rk3358}

##### 1.2.5.1 プロセッサコア {#1251-processor-core}

| プロセッサの種類 | プロセッサコア |
| --- | --- |
| AP | 4×ARM Cortex-A35 |

##### 1.2.5.2 オペレーティングプラットフォームのサポート {#1252-operating-platform-support}

| プロセッサコア | ARM コーテックス-A35 |
| --- | --- |
| Linuxのサポート | N/A |
| RTOSのサポート | RTT 3.1-32 |
| ベアメタルのサポート | HAL-32 |

#### 1.2.6 RK3308 {#126-rk3308}

##### 1.2.6.1 プロセッサコア {#1261-processor-cores}

| プロセッサの種類 | プロセッサコア |
| --- | --- |
| AP | 4×ARM Cortex-A35 |

##### 1.2.6.2 サポートされているオペレーティング プラットフォーム {#1262-supported-operating-platforms}

| プロセッサコア | ARM コーテックス-A35 |
| --- | --- |
| Linuxのサポート | カーネル5.10 |
| RTOSのサポート | RTT 3.1-32 RTT 4.1-32の特長 |
| ベアメタルのサポート | HAL-32 |

### 1.3 製品事例の紹介 {#13-product-case-introduction}

#### 1.3.1 AP + AP のケース: パワーリレー保護デバイス {#131-ap--ap-case-power-relay-protection-device}

パワーリレー保護デバイスには、さまざまな電気量のリアルタイム収集およびデータ分析などのシステムのリアルタイム機能と、保護制御信号へのリアルタイム応答の両方に対する要件があります。また、システムの豊富さに対する需要もあり、複雑なソフトウェア機能や、ディスプレイ デバイス、USB デバイス、イーサネット デバイスなどのハードウェア周辺機器の使用が必要になります。Rockchip のマルチコア ヘテロジニアス システムを使用することにより、従来のプラットフォームの 2 つのシステムが 1 つに統合され、単一のボードで Linux システムとリアルタイム システムを同時に独立して実行でき、前述のすべての機能を実現できます。

![元のRockchipAMPの実例: 1.3.1 AP + APの場合: パワーリレー保護装置 — 15](/docs/rockchip-amp/assets/en-p015-fig01.webp)

さらに、AP の高性能特性のおかげで、リアルタイム システム処理タスクに使用すると、より効率的な操作と強力な計算能力を得ることができます。

#### 1.3.2 AP + MCU の場合: ロボット掃除機 {#132-ap--mcu-case-robot-vacuum-cleaner}

ロボット掃除機の場合、Linux システムを操作し、WiFi、カメラ、オーディオなどの複雑な周辺機器を利用して、ネットワーク接続、マップ ストレージ、アルゴリズム処理などの機能を実現する必要があります。さらに、リアルタイム システムは、環境認識、動作制御、および状態監視を実装するために、PWM、SPI、UART、ADC、GPIO などの単純な周辺機器で動作する必要があります。 Rockchip マルチコアヘテロジニアスシステムを採用することで、従来のプラットフォームの 2 つのシステムが 1 つに統合され、外部 MCU の必要性がなくなり、前述のすべての機能が実現されます。

![元のRockchipAMPの実例: 1.3.2 AP + MCUの場合: ロボット掃除機 — 16](/docs/rockchip-amp/assets/en-p016-fig01.webp)

さらに、SoC の内部 MCU をリアルタイム プロセッサまたはコプロセッサとして使用することにより、Linux システムのより完全なパフォーマンス リリースを実現することもできます。

## 2. . チャプター2 AMP SDK {#2-chapter-2-amp-sdk}

### 2.1 ディレクトリ構造 {#21-directory-structure}

Rockchip社のマルチコアヘテロジニアスシステムが提供するAMP SDKのソースコード構造は以下のとおりです。コメント内の * が付いている部分は AMP SDK のメイン ディレクトリです。

```text
.
├── app        # Linux system user interface example
├── buildroot  # Buildroot system compilation directory
├── debian     # Debian system compilation directory
├── device     # * AMP SDK compilation scripts and configuration files
├── docs       # * AMP SDK documentation
├── external   # Supplementary applications for Buildroot system
├── hal        # * Bare-metal system compilation directory
├── kernel-*   # * Compilation directories for different versions of the Linux Kernel
├── prebuilts  # * Pre-installed compilation toolchains
├── rkbin      # * Binary files used by the AMP SDK
├── rtos       # * RTOS system compilation directory
├── tools      # Tool set used by the AMP SDK
├── u-boot     # * U-Boot compilation directory
├── uefi       # UEFI compilation directory
└── yocto      # Yocto system compilation directory
```

### 2.2 デバイスディレクトリ {#22-device-directory}

デバイスディレクトリには、AMP SDK のコンパイルスクリプトとデフォルト設定が含まれています。RK3562 を例にすると、メインファイルは次のようになります。

```text
device/rockchip
├── common
│   ├── build.sh                       # Common compilation script for AMP SDK
│   └── scripts
│       └── mk-amp.sh                  # Common compilation script for RTOS / Bare-metal
└── rk3562
    ├── amp.its                        # Firmware packaging configuration file for RTOS + Bare-metal
    ├── amp_linux.its                  # Firmware packaging configuration file for Linux +
RTOS / Bare-metal
    ├── amp_mcu.its                    # Firmware packaging configuration file for Linux +
RTOS / Bare-metal MCU
    └── rockchip_rk3562_xxx_defconfig  # Board-level compilation configuration file
```

関連セクション:

第 3 章 コンパイル設定

### 2.3 カーネルディレクトリ {#23-kernel-directory}

カーネル ディレクトリには、Linux システムのソース コードが含まれています。 AMP SDK は標準の Linux カーネルを提供します。

各SOCプラットフォームのサポート状況は以下のとおりです。

| SOC | カーネル 4.19 | カーネル5.10 | カーネル6.1 |
| --- | --- | --- | --- |
| RK3588 |  | ✔ |  |
| RK3576 |  |  | ✔ |
| RK3568 | ✔ | ✔ |  |
| RK3562 |  | ✔ |  |
| RK3308 |  | ✔ |  |

たとえば、RK3562 を取ると、メインファイルが次のものになります。

```text
kernel
├── arch/arm64/boot/dts/rockchip
│   ├── rk3562-amp.dtsi                # AMP dtsi file
│   └── rk3562-xxx-amp.dts             # AMP dts board-level configuration file
├── drivers
│   ├── mailbox                        # Mailbox inter-core communication solution
│   ├── rpmsg                          # RPMsg inter-core communication solution
│   ├── soc/rockchip
│   │   └── rockchip_amp.c             # Resource partitioning, lifecycle management of the
slave core, etc.
└── include
```

Linux + RTOS / ベアメタル動作モードの場合、Linux システムを実行しているコアは、マルチコア異種システム全体のリソースの分割とスレーブ コア (リモート コア) の管理を担当するマスター コアとして機能する必要があります。

関連セクション:

第 3 章 コンパイル設定

第 4 章 リソースの分割

第 5 章 ブートソリューション

第6章 通信ソリューション

### 2.4 HAL ディレクトリ {#24-hal-directory}

hal ディレクトリには、ベアメタル システムのソース コードが含まれています。 AMP SDK は、RK HAL ハードウェア抽象化レイヤーに基づいたベアメタル開発ライブラリを提供します。

RK HAL は、マイクロコントローラー ソフトウェア インターフェイス標準の ARM CMSIS (Cortex Microcontroller Software Interface Standard) に基づくハードウェア抽象化レイヤーです。ユーザーは、ベアメタル システム開発に RK HAL を直接使用することも、指定された RTOS に RK HAL を適応させることもできます。

各SOCプラットフォームのサポート状況は以下のとおりです。

| SOC | AP HAL-32 | MCUハル |
| --- | --- | --- |
| RK3588 | ✔ | ✔ |
| RK3576 | ✔ | ✔ |
| RK3568 | ✔ | ✔ |
| RK3562 | ✔ | ✔ |
| RK3358 | ✔ | N/A |
| RK3308 | ✔ | N/A |

RK3562を例にとらえ、メインファイルが以下を含む。

```text
├── doc
│   └── Rockchip_User_Guide_HAL_CN.md    # RK HAL Development Documentation
├── lib
│   ├── bsp                              # Board Support Package
│   ├── CMSIS                            # ARM Microcontroller Software Interface Standard Library
│   ├── Core                             # MCU Related Files
│   ├── Core_A                           # AP 32-bit Related Files
│   ├── Core_A_64                        # AP 64-bit Related Files
│   ├── Device/RK3562
│   │   ├── Include
│   │   │   ├── rk3562.h                 # RK3562 Register Definition
│   │   │   ├── soc.h                    # RK3562 SOC Related Definition
│   │   │   └── system_rk3562.h
│   │   └── Source/Templates
│   │       ├── GCC                      # Using GCC Cross-Compilation Toolchain
│   │       │   ├── gcc_arm.ld           # Linker Script Example
│   │       │   ├── start_m0.S           # MCU Startup File
│   │       │   └── startup_rk3562.c     # AP Startup File
│   │       ├── mmu_rk3562.c             # AP MMU Map Configuration File
│   │       ├── system_rk3562.c
│   │       └── system_rk3562_mcu.c
│   ├── DSP                              # DSP Related Files
│   └── RISCV                            # RISC-V Related Files
│   └── hal
│       ├── inc                          # Module Driver Header Files
│       └── src                          # Module Driver Files
├── middleware                           # Bare-metal System Middleware
│   ├── benchmark                        # Performance Testing
│   ├── rpmsg-lite                       # RPMsg Inter-Processor Communication Solution
│   └── simple_console                   # Console
├── project                              # Bare-metal System Project Examples
│   ├── common
│   │   └── GCC
│   │       ├── Cortex-A.mk              # AP Common Compilation File
│   │       ├── Cortex-M.mk              # MCU Common Compilation File
│   │       └── riscv.mk                 # RISC-V Common Compilation File
│   ├── rk3562
│   │   ├── GCC
│   │   │   ├── build.sh                 # AP Compilation Script
│   │   │   ├── gcc_arm.ld.S             # AP Linker Script
│   │   │   └── Makefile                 # AP Compilation File
│   │   ├── Image
│   │   │   ├── amp.img                  # Packaged Bare-metal System Firmware
│   │   │   ├── amp.its                  # RTOS + Bare-metal Firmware Packaging Configuration File
│   │   │   ├── amp_linux.its            # Linux + RTOS / Bare-metal Firmware Packaging Configuration File
│   │   │   ├── halx.bin
│   │   │   ├── halx.elf
│   │   │   └── parameter.txt            # Partition Table Configuration File
│   │   ├── mkimage.sh                   # AP Firmware Packaging Script
│   │   └── src
│   │       ├── hal_conf.h               # RK HAL Configuration File
│   │       ├── main.c                   # Bare-metal System Example
│   │       └── test_demo.c              # Bare-metal System Module and Function Example
│   └── rk3562-mcu
│       ├── GCC
│       │   ├── gcc_bus_m0.ld            # MCU Linker Script
│       │   └── Makefile                 # MCU Compilation File
│       ├── Image
│       │   ├── amp.img                  # Packaged Bare-metal System Firmware
│       │   ├── amp_mcu.its              # Linux + RTOS / Bare-metal MCU Firmware Packaging Configuration File
│       │   ├── mcu.bin
│       │   ├── mcu.elf
│       │   └── parameter.txt            # Partition Table Configuration File
│       ├── mkimage.sh                   # MCU Firmware Packaging Script
│       └── src
│           ├── hal_conf.h               # RK HAL Configuration File
│           ├── main.c                   # Bare-metal System Example
│           └── test_demo.c              # Bare-metal System Module and Function Example
├── test                                 # Bare-metal System Module Test Files
└── tools                                # Bare-metal System Tool Set
```

関連セクション:

第 3 章 コンパイル設定

第 4 章 リソースの割り当て

第 5 章 ブート ソリューション

第6章 通信ソリューション

### 2.5 RTOS ディレクトリ {#25-rtos-directory}

rtos ディレクトリには、RTOS システムのソース コードが含まれています。 AMP SDK は、オープンソースの RT スレッドを提供します。

RT-Thread は、中国で独自に開発された成熟した安定したオープンソース RTOS であり、国内最大のインストール ベースを誇ります。 RT-Thread プラットフォームは、リアルタイム オペレーティング システム カーネル、ミドルウェア コンポーネント、およびオープンソース開発者コミュニティを統合する技術プラットフォームです。 RT-Thread Documentation Center にアクセスして、オンラインの技術ドキュメントを参照できます。

Rockchip マルチコアヘテロジニアスシステムで提供される RT-Thread は、RK HAL に基づいて適合されています。 RK HAL ファイルは bsp/rockchip/common/hal/lib にあります。 RTOS デバイス ドライバー ファイルは bsp/rockchip/common/drivers にあります。

各SOCプラットフォームのサポート状況は以下のとおりです。

| SOC | AP RTT 3.1-32 | AP RTT 4.1-32 | AP RTT 4.1-64 | MCU RTT 3.1 | MCU RTT 4.1 |
| --- | --- | --- | --- | --- | --- |
| RK3588 | ✔ |  | ✔ | ✔ | ✔ |
| RK3576 |  |  | ✔ |  | ✔ |
| RK3568 | ✔ |  |  | ✔ |  |
| RK3562 |  | ✔ |  |  | ✔ |
| RK3358 | ✔ |  |  | N/A | N/A |
| RK3308 | ✔ | ✔ |  | N/A | N/A |

たとえば、RK3562 を取る, RT-Thread V4.1 の主なファイルには、次のものが含まれます:

```text
├── applications                         # Common application files
├── bsp/rockchip                         # Board Support Package
│   ├── common                           # Common modules and feature-related files
│   │   ├── drivers                      # RTOS Device Driver files
│   │   ├── fwmgr                        # Firmware management related files
│   │   ├── hal                          # RK HAL files
│   │   └── test                         # Module and feature test files
│   ├── rk3562-32                        # RK3562 AP 32-bit
│   │   ├── applications                 # Application files
│   │   ├── board                        # Board configuration files
│   │   ├── driver                       # Driver files
│   │   ├── Image
│   │   │   ├── amp.img                  # Packaged RTOS / Bare-metal firmware
│   │   │   ├── amp.its                  # RTOS + Bare-metal firmware packaging configuration file
│   │   │   ├── amp_linux.its            # Linux + RTOS / Bare-metal firmware packaging configuration file
│   │   │   ├── rttx.bin
│   │   │   ├── rttx.elf
│   │   │   ├── parameter.txt            # Partition table configuration file
│   │   │   └── smp.its                  # RTOS SMP firmware packaging configuration file
│   │   ├── test                         # Test files
│   │   ├── build.sh                     # AP compilation script
│   │   ├── gcc_arm.ld.S                 # AP linking script
│   │   ├── hal_conf.h                   # RK HAL configuration file
│   │   ├── Kconfig
│   │   ├── mkimage.sh                   # AP firmware packaging script
│   │   ├── rtconfig.h
│   │   ├── rtconfig.py
│   │   ├── SConscript
│   │   └── SConstruct
│   ├── rk3562-mcu                       # RK3562 MCU
│   │   ├── applications                 # Application files
│   │   ├── board                        # Board configuration files
│   │   ├── driver                       # Driver files
│   │   ├── Image
│   │   │   ├── amp.img                  # Packaged RTOS system firmware
│   │   │   ├── amp_mcu.its              # Linux + RTOS / Bare-metal MCU firmware packaging configuration file
│   │   │   ├── mcu.bin
│   │   │   └── mcu.elf
│   │   ├── gcc_arm.ld.S                 # MCU linking script
│   │   ├── hal_conf.h                   # RK HAL configuration file
│   │   ├── Kconfig
│   │   ├── mkimage.sh                   # MCU firmware packaging script
│   │   ├── rtconfig.h
│   │   ├── rtconfig.py
│   │   ├── SConscript
│   │   └── SConstruct
│   └── tools                            # Toolset
├── components
├── examples
├── include
├── libcpu
├── src
├── third_party
└── tools
```

関連セクション:

第 3 章 コンパイル設定

第 4 章 リソースの割り当て

第 5 章 ブートスキーム

第6章 通信方式

### 2.6 U-Boot ディレクトリ {#26-u-boot-directory}

u-boot ディレクトリには、U-Boot ソース コードが含まれています。 AMP SDK では、次の設定を有効にするために rk-amp.config を追加する必要があります。

```text
CONFIG_AMP=y
CONFIG_ROCKCHIP_AMP=y
```

AMP SDK に関連するメインファイルには、RK3562 を例に挙げます。

```text
arch/arm/mach-rockchip/rk3562/rk3562.c   # SOC initialization file
drivers/cpu/rockchip_amp.c               # AMP startup solution
include/configs/rk3562_common.h          # Common chip configuration file
```

関連セクション:

第 3 章 コンパイル設定

第5章 起動スキーム

### 2.7 rkbin ディレクトリ {#27-rkbin-directory}

rkbin ディレクトリには、AMP SDK で使用されるバイナリ ファイルが含まれているため、このディレクトリと組み合わせて使用する必要があります。

AMP SDK に関連するメインファイルには、RK3562 を例に挙げます。

```text
bin/rk35/rk3562_bl31_xxx.elf             # Common bl31 file
bin/rk35/rk3562_bl31_cpu3_xxx.elf        # bl31 file for pre-level running on CPU3
RKTRUST/RK3562TRUST.ini                  # Common configuration file
RKTRUST/RK3562TRUST_CPU3.ini             # Configuration file for pre-level running on CPU3
```

関連セクション:

第 3 章 コンパイル設定

第 5 章 ブート ソリューション

## 3. . Chapter-3 コンパイル構成 {#3-chapter-3-compilation-configuration}

### 3.1 設定ファイル {#31-configuration-file}

AMP SDK をコンパイルする前に、まず関連する構成ファイルを選択して変更してください。

#### 3.1.1 共通コンパイル設定ファイル {#311-common-compilation-configuration-file}

AMP SDK のコンパイル構成: Primarily は、RTOS および Bare-metal のプロジェクトの場所に関するコンパイルスクリプトと、同行するプロジェクトのための特定の設定を通知します。 AMP SDK のデフォルト設定は、&lt;AMP_SDK&gt;/device/rockchip/.chip/rockchip_xxx_defconfig にあり、次の構成があります。

```text
RK_AMP=y                                          # Support for AMP RTOS / Bare-metal
RK_AMP_ARCH="arm"                                 # 32-bit is used for RTOS / Bare-metal
                                                  # Use "arm64" for 64-bit
RK_AMP_HAL_TARGET="rk3562"                        # The project directory name corresponding to AP Bare-metal
RK_AMP_RTT_TARGET="rk3562-32"                     # The project directory name corresponding to AP RTOS
RK_AMP_MCU_HAL_TARGET="rk3562-mcu"                # The project directory name corresponding to MCU Bare-metal
RK_AMP_MCU_RTT_TARGET="rk3562-mcu"                # The project directory name corresponding to MCU RTOS
RK_AMP_CFG is not set                             # Auxiliary configuration file
RK_AMP_FIT_ITS="amp_linux.its"                    # Configuration file for AMP firmware packaging
RK_UBOOT_CFG_FRAGMENTS="rk-amp"                   # Add configuration file for AMP U-Boot config
RK_UBOOT_TRUST_INI is not set                     # Configuration file required when using a special rkbin
RK_PARAMETER="parameter.txt"                      # Partition table configuration file
```

AMP SDK の設定には make menuconfig メソッドを使用することをお勧めします。この方法を使用すると、コンパイル マクロ間の依存関係が自動的に整理され、無効なコンパイル設定の生成が防止されます。

![元のRockchipAMPのイラスト: 3.1.1 一般的なコンパイル構成ファイル — 25](/docs/rockchip-amp/assets/en-p025-fig01.webp)

#### 3.1.2 AMP ファームウェアのパッケージ化設定ファイル {#312-amp-firmware-packaging-configuration-file}

AMP ファームウェアは、U-Boot がネイティブでサポートし、非常に推奨される標準の FIT 形式を利用しています。ITS 設定ファイルを変更することで、RTOS または Bare-metal を実行している各 AMP プロセッサコアに対してさまざまな構成をサポートできます。たとえば、RK3562 を例にすると、RK3562 には 3 つのデフォルト AMP 設定スキームがあります。

amp_linux.its : Linux + RTOS / Bare-metalのハイブリッド展開スキーム。

amp.its : RTOS + ベアメタルのハイブリッド展開スキーム。

amp_mcu.its : Linux + MCU RTOS / Bare-metalのハイブリッド展開スキーム。

##### 3.1.2.1 amp_linux.its の {#3121-amp_linuxits}

Linux + RTOS / ベアメタルハイブリッド展開スキーム。 次の例では、Linux SMPを実行している残りのプロセッサコアと独立してRTOSを実行しているRK3562 CPU3を示しています。

```text
/dts-v1/;
/ {
    description = "FIT source file for Rockchip AMP";
    #address-cells = <1>;
    images {
        // amp3 node configures CPU3, other processor cores are similar.
        amp3 {
            description  = "RTOS core3";          // Firmware description information
            data         = /incbin/("rtt3.bin"); // Specifies the firmware location to be
packaged (with path)
            type         = "firmware";           // AP is set to firmware
            compression  = "none";               // Keep the default none
            arch         = "arm";                // Specifies the processor architecture
            cpu          = <0x3>;                // Specifies the processor's hardware ID
            thumb        = <0>;                  // Specifies the processor's instruction set
            hyp          = <0>;                  // Specifies whether the processor runs the Hypervisor
            load         = <0x01800000>;         // Specifies the firmware load and run address
            compile {                            // Configuration at compile time, automatically cleared after compilation
                size     = <0x00800000>;         // Running memory size
                sys      = "rtt";                // RTOS (rtt) or Bare-metal (hal)
                core     = "ap";                 // Processor core type: ap or mcu
                rtt_config   = "board/rk3562_evb1_lp4x/amp_defconfig";
            };
            udelay       = <10000>;              // Delay to start the next processor core
            hash {
                algo = "sha256";                 // Specifies the algorithm for firmware integrity check
            };
        };
    };
    share {                                           // Shared memory configuration at
compile time, automatically cleared after compilation
        shm_base         = <0x07800000>;          // Shared memory start address
        shm_size         = <0x00400000>;          // Shared memory size
        rpmsg_base       = <0x07c00000>;          // RPMsg shared memory start address
        rpmsg_size       = <0x00500000>;          // RPMsg shared memory size
    };
    configurations {
        default = "conf";
        conf {
            description = "Rockchip AMP images";
            rollback-index = <0x0>;
            loadables = "amp3";                   // Specifies the firmware to be loaded, as well as the loading and startup order
            signature {
                algo = "sha256,rsa2048";
                padding = "pss";
                key-name-hint = "dev";
                sign-images = "loadables";
            };
            /* - run linux on cpu0 * - it is brought up by amp(that run on U-Boot) * - it is boot entry depends on U-Boot */
            linux {                               // Supports Linux hybrid deployment
                description  = "linux-os";
                arch         = "arm64";
                cpu          = <0x000>;
                thumb        = <0>;
                hyp          = <0>;
                udelay       = <0>;
                // If the AMP firmware load location conflicts with the Linux Kernel load location, it needs to be adjusted
                load         = <0x2000000>;        // Linux Kernel load location
                load_c       = <0x4880000>;        // Compressed Linux Kernel load location
            };
        };
    };
};
```

##### 3.1.2.2アンペア {#3122-ampits}

RTOS +ベアメタルハイブリッド展開スキーム。次の例では、RK3562 CPU1が独自にRTOSを実行し、3つの独立したベアメタルインスタンスを実行している残りのプロセッサコアが示されています。

```text
/dts-v1/;
/ {
    description = "FIT source file for Rockchip AMPAK";
    #address-cells = <1>;
    images {
        amp0 {
            description  = "Bare-metal-core0";
            data         = /incbin/("rtt0.bin");
            type         = "firmware";
            compression  = "none";
            arch         = "arm";
            cpu          = <0x0>;
            thumb        = <0>;
            hyp          = <0>;
            load         = <0x02000000>;
            udelay       = <10000>;
            compile {
                size    = <0x00800000>;
                sys     = "hal";
            };
            hash {
                algo = "sha256";
            };
        };
        amp1 {
            description  = "RTOS-core1";
            data         = /incbin/("rtt1.bin");
            type         = "firmware";
            compression  = "none";
            arch         = "arm";
            cpu          = <0x1>;
            thumb        = <0>;
            hyp          = <0>;
            load         = <0x00800000>;
            udelay       = <10000>;
            compile {
                size    = <0x00800000>;
                sys     = "rtos";
            };
            hash {
                algo = "sha256";
            };
        };
        amp2 {
            description  = "Bare-metal-core2";
            data         = /incbin/("rtt2.bin");
            type         = "firmware";
            compression  = "none";
            arch         = "arm";
            cpu          = <0x2>;
            thumb        = <0>;
            hyp          = <0>;
            load         = <0x01000000>;
            udelay       = <10000>;
            compile {
                size    = <0x00800000>;
                sys     = "hal";
            };
            hash {
                algo = "sha256";
            };
        };
        amp3 {
            description  = "Bare-metal-core3";
            data         = /incbin/("rtt3.bin");
            type         = "firmware";
            compression  = "none";
            arch         = "arm";
            cpu          = <0x3>;
            thumb        = <0>;
            hyp          = <0>;
            load         = <0x01800000>;
            udelay       = <10000>;
            compile {
                size    = <0x00800000>;
                sys     = "hal";
            };
            hash {
                algo = "sha256";
            };
        };
    }
    share {
        shm_base         = <0x07800000>;
        shm_size         = <0x00400000>;
    };
    configurations {
        default = "conf";
        conf {
            description = "Rockchip AMPAK images";
            rollback-index = <0x0>;
            loadables = "amp0", "amp1", "amp2", "amp3";
            signature {
                algo = "sha256,rsa2048";
                padding = "pss";
                key-name-hint = "dev";
                sign-images = "loadables";
            };
        };
    };
};
```

##### 3.1.2.3 amp_mcu.itsの {#3123-amp_mcuits}

Linux + MCU RTOS / ベアメタルハイブリッド配備スキーム。次の例では、Linux SMPを実行しているRK3562 AP、およびMCUは、ベアメタルAMPを独立して実行しています。

```text
/dts-v1/;
/ {
    description = "Rockchip AMP FIT Image";
    #address-cells = <1>;
    images {
        mcu {
            description  = "mcu";
            data         = /incbin/("./rtt.bin");
            type         = "standalone";          // MCU is set to standalone
            compression  = "none";
            arch         = "arm";
            load         = <0x08200000>;
            udelay       = <1000000>;
            compile {
                size     = <0x00800000>;
                sys      = "hal";
                core     = "mcu";                 // Processor core type: ap or mcu
            };
            hash {
                algo = "sha256";
            };
        };
    };
    share {
        shm_base         = <0x07800000>;
        shm_size         = <0x00400000>;
        rpmsg_base       = <0x07c00000>;
        rpmsg_size       = <0x00500000>;
    };
    configurations {
        default = "conf";
        conf {
            description = "Rockchip AMP images";
            rollback-index = <0x0>;
            loadables = "mcu";
            signature {
                algo = "sha256,rsa2048";
                padding = "pss";
                key-name-hint = "dev";
                sign-images = "loadables";
            };
        };
    };
};
```

注: Rockchip のマルチコア ヘテロジニアス システムを使用する場合、競合を避けるためにランタイム メモリと共有メモリを合理的に計画する必要があります。

関連セクション:

第 4 章 リソースの割り当て

#### 3.1.3 補助設定ファイル {#313-auxiliary-configuration-file}

SoCプラットフォームの中には、&lt;AMP_SDK&gt;/device/rockchip/.chip/$RK_AMP_CFG補助設定ファイルの追加使用が必要です。補助設定ファイルのパラメータは、コンパイルを支援する環境変数に直接エクスポートされます。

例えば、共有LOG関数を使用するには、RK3308では、次の設定を追加する必要があります。

```text
## Chapter-3 RTT config
## Chapter-3 Share Memory config
RTT_SHLOG0_SIZE=0x00001000
RTT_SHLOG1_SIZE=0x00001000
RTT_SHLOG2_SIZE=0x00001000
RTT_SHLOG3_SIZE=0x00001000
## Chapter-3 HAL config
## Chapter-3 Share Memory config same as RTT
SHLOG0_SIZE=$RTT_SHLOG0_SIZE
SHLOG1_SIZE=$RTT_SHLOG1_SIZE
SHLOG2_SIZE=$RTT_SHLOG2_SIZE
SHLOG3_SIZE=$RTT_SHLOG3_SIZE
```

#### 3.1.4 パーティションテーブル設定ファイル {#314-partition-table-configuration-file}

開発プロセスでは、使用する記憶媒体の実際の容量と AMP ファームウェアのサイズに応じてパーティション テーブルの構成を調整する必要があります。

手動でパーティションテーブルの設定ファイルparameter.txtを変更します。 パーティションテーブル構成ファイルは、次のとおりです。 &lt;AMP_SDK&gt;/device/rockchip/.chip/$RK_PARAMETER。 パーティションを追加するフォーマットはsize@start(part_name)で、ユニットはセクター(512バイト)です。 例えば、2Mampを追加するために:パーティション:

```text
CMDLINE:
mtdparts=:0x00002000@0x00004000(uboot),0x00002000@0x00006000(misc),0x00020000@0x00008000(boot),0x00001000@0x00028000(amp),0x00040000@0x00029000(recovery),0x00010000@0x00069000(backup),0x01c00000@0x00079000(rootfs),0x00040000@0x01c79000(oem),-@0x01cb9000(userdata:grow)
```

スクリプトを使用して、新しいアンプ パーティションを挿入します。

```text
./build.sh list-parts
==========================================
          Partition table
==========================================
1:        uboot at 0x00004000 size=0x00002000(4M)
2:         misc at 0x00006000 size=0x00002000(4M)
3:         boot at 0x00008000 size=0x00020000(64M)
4:     recovery at 0x00028000 size=0x00040000(128M)
5:       backup at 0x00068000 size=0x00010000(32M)
6:       rootfs at 0x00078000 size=0x01c00000(14G)
7:          oem at 0x01c78000 size=0x00040000(128M)
8:     userdata at 0x01cb8000 size=-(grow)
./build.sh insert-part:4:amp:2M
./build.sh list-parts
==========================================
          Partition table
==========================================
1:        uboot at 0x00004000 size=0x00002000(4M)
2:         misc at 0x00006000 size=0x00002000(4M)
3:         boot at 0x00008000 size=0x00020000(64M)
4:          amp at 0x00028000 size=0x00001000(2M)
5:     recovery at 0x00029000 size=0x00040000(128M)
6:       backup at 0x00069000 size=0x00010000(32M)
7:       rootfs at 0x00079000 size=0x01c00000(14G)
8:          oem at 0x01c79000 size=0x00040000(128M)
9:     userdata at 0x01cb9000 size=-(grow)
```

### 3.2 コンパイルコマンド {#32-compilation-commands}

#### 3.2.1 共通コンパイルコマンド {#321-common-compilation-command}

AMP SDK の一般的なコンパイル コマンドは次のとおりで、ワンクリック コンパイルおよびパッケージ化機能をサポートしています。

```text
./build.sh chip         # Select the SoC platform
./build.sh lunch        # Select the default configuration file
./build.sh              # One-click compilation and packaging
./build.sh uboot        # Compile U-Boot separately
./build.sh kernel       # Compile the Linux Kernel separately
./build.sh amp          # Compile RTOS / Bare-metal separately
./build.sh cleanall     # Clean all
./build.sh help         # Get help
```

./build.sh amp は、AMP ファームウェアのパッケージ化設定ファイルを読み取り、 amp.img のコンパイルとパッケージ化を自動的に完了します。

#### 3.2.2 個別のコンパイルコマンド {#322-individual-compilation-commands}

AMP SDK 付属のベースファームウェアの build_info.txt から各種コンポーネントのコンパイルコマンドを個別に取得できます。

##### 3.2.2.1 Linux カーネルのコンパイル コマンド {#3221-linux-kernel-compilation-commands}

Linuxカーネルをスタンドアローンコンポーネントとしてコンパイルするとき、RK3562 AP を例にすると、参照コマンドは次のようになります。

```text
cd <AMP_SDK>/kernel
export ARCH=arm64                              # Specify the architecture of the processor
export CROSS_COMPILE="path to compiler"        # Specify the cross-compilation toolchain
## Chapter-3 For example:
export CROSS_COMPILE=../prebuilts/gcc/linux-x86/aarch64/gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-
make rockchip_linux_defconfig                  # Specify the compilation configuration
make rk3562-evb1-lp4x-v10-linux-amp.img -j8    # Compile the specified dts board-level configuration
```

##### 3.2.2.2 RTスレッドコンパイルコマンド {#3222-rt-thread-compilation-command}

RT-Thread をスタンドアローンコンポーネントとしてコンパイルするとき、たとえば RK3562 AP を呼び出して、参照コマンドは次のようになります。

```text
cd <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/
./build.sh <cpu_id 0~3 or all>
./mkimage.sh
scons -j8
scons -c
```

##### 3.2.2.3 RK HAL コンパイルコマンド {#3223-rk-hal-compilation-command}

RK HALをスタンドアロンコンポーネントとしてコンパイルするとき、RK3562 APを例にすると、参照コマンドは次のようになります。

```text
cd <AMP_SDK>/hal/project/rk3562/GCC
./build.sh <cpu_id 0~3 or all>
cd ..
./mkimage.sh
make -j8
make clean
```

##### 3.2.2.4 U-Boot コンパイル コマンド {#3224-u-boot-compilation-command}

U-Bootをスタンドアローンコンポーネントとしてコンパイルするとき、たとえばRK3562を取ることは、参照コマンドは次のようになります。

```text
cd <AMP_SDK>/u-boot/
make rk3562_defconfig rk-amp.config
./make.sh
```

特別な rkbin が必要な場合は、例えば、前のステージで CPU3 上で実行する rkbin が参照コマンドは次のようになります。

```text
cd <AMP_SDK>/u-boot/
make rk3562_defconfig rk-amp.config
./make.sh ../rkbin/RKTRUST/RK3562TRUST_CPU3.ini
```

関連セクション:

第 5 章 ブート ソリューション

## 4. . 第4章 資源配分 {#4-chapter-4-resource-allocation}

### 4.1 システムアーキテクチャ {#41-system-architecture}

#### 4.1.1 AP + AP システムアーキテクチャ {#411-ap--ap-system-architecture}

Rockchip マルチコア ヘテロジニアス システムでは、AP + AP システム アーキテクチャは Linux + RTOS / ベアメタルと RTOS + ベアメタルの 2 つのタイプに分けられます。 Linux + RTOS / ベアメタル システム アーキテクチャでは、Linux を実行するプロセッサ コアがマスター コアとして機能します。 RTOS / ベアメタルを実行するプロセッサ コアはリモート コアとして機能します。 RTOS + ベアメタル システム アーキテクチャでは、最初に起動するプロセッサ コアがマスター コアとして機能します。他のプロセッサ コアはリモート コアとして機能します。マスターコアは、マルチコアヘテロジニアスシステム全体における共有リソースの分割と管理を担当し、マスターステーションサービスプログラムを実行します。

![オリジナルRockchipAMPイラスト: 4.1.1 AP + APシステムアーキテクチャ — 34](/docs/rockchip-amp/assets/en-p034-fig01.webp)

![オリジナルRockchipAMPイラスト:4.1.1 AP + APシステムアーキテクチャ — 35](/docs/rockchip-amp/assets/en-p035-fig01.webp)

#### 4.1.2 AP + MCU システムアーキテクチャ {#412-ap--mcu-system-architecture}

Rockchip マルチコア ヘテロジニアス システムでは、AP + MCU システム アーキテクチャは Linux + MCU RTOS / ベアメタルです。 Linux を実行する AP プロセッサ コアはマスター コアとして機能します。 RTOS / ベアメタルを実行する MCU プロセッサ コアは、リモート コアとして機能します。マスター コアは、マルチコア ヘテロジニアス システム全体における共有リソースの割り当てと管理を担当し、マスター ステーション サービス プログラムを実行します。

![オリジナルRockchipAMPイラスト:4.1.2 AP + MCUシステムアーキテクチャ — 36](/docs/rockchip-amp/assets/en-p036-fig01.webp)

### 4.2 Linuxカーネルのリソース構成 {#42-resource-configuration-of-the-linux-kernel}

#### 4.2.1 Linux カーネル設定ファイル {#421-linux-kernel-configuration-files}

##### 4.2.1.1 DTS 関連ファイル {#4211-dts-related-files}

Linux カーネルのリソース構成は DTS ファイルにあります。 Rockchip マルチコア ヘテロジニアス システムの DTS ファイルは rkxxxx-evbxxxxx-amp.dts という名前が付けられ、 rkxxxx-amp.dtsi が含まれます。次に例を示します。

```text
arch/arm64/boot/dts/rockchip/rk3562-amp.dtsi
arch/arm64/boot/dts/rockchip/rk3562-evb1-lp4x-v10-linux-amp.dts
```

rk3562-amp.dtsi は、マルチコア異種システムの共有リソースを集中管理するために Linux カーネルによって使用されます。

```text
/ {
        rockchip_amp: rockchip-amp {
                compatible = "rockchip,amp";
                /* Clock resources used by AMP */
                clocks = <&cru FCLK_BUS_CM0_CORE>, <&cru CLK_BUS_CM0_RTC>,
                        <&cru PCLK_MAILBOX>, <&cru PCLK_INTC>,
                        <&cru SCLK_UART7>, <&cru PCLK_UART7>,
                        <&cru PCLK_TIMER>, <&cru CLK_TIMER4>, <&cru CLK_TIMER5>;
                /* Pin resources used by AMP */
                pinctrl-names = "default";
                pinctrl-0 = <&uart7m1_xfer>;
                /* Interrupt resources used by AMP */
                amp-cpu-aff-maskbits = /bits/ 64 <0x0 0x1 0x1 0x2 0x2 0x4 0x3 0x8>;
                amp-irqs = /bits/ 64 <GIC_AMP_IRQ_CFG_ROUTE(147, 0xd0, CPU_GET_AFFINITY(3, 0))>;
                status = "okay";
        };
};
```

##### 4.2.1.2 AMPドライバー関連ファイル {#4212-amp-driver-related-files}

AMP のドライバーの関連ファイル: &lt;AMP_SDK&gt;/kernel/drivers/soc/rockchip/rockchip_amp.c

```text
// ...
// Centralized management of AMP's interrupt resources, called by the GIC driver
static void amp_gic_get_irqs_config(struct device_node *np, struct amp_gic_ctrl_s *amp_ctrl)
{
    // ....
}
static int rockchip_amp_probe(struct platform_device *pdev)
{
    // ...
    // Centralized management of AMP's clock resources
    rkamp_dev->num_clks = devm_clk_bulk_get_all(&pdev->dev, &rkamp_dev->clks);
    // Centralized management of AMP's power supply resources
    rkamp_dev->num_pds =
        of_count_phandle_with_args(pdev->dev.of_node, "power-domains",
                                   "#power-domain-cells");
    // Centralized management of AMP's core resources, lifecycle management of the core, such as open, close, restart, etc.
    cpus_node = of_get_child_by_name(pdev->dev.of_node, "amp-cpus");
    // ...
}
// Pin resources, processed by the pinctrl driver before calling rockchip_amp_probe.
static const struct of_device_id rockchip_amp_match[] = {
    { .compatible = "rockchip,amp" }, // Corresponds to the property in the DTS file
    // ...
};
```

#### 4.2.2 Linux コアの構成 {#422-linux-cores-configuration}

HAL/RTOS を実行しているコア ノードはシールドする必要があるため、DTS で関連するノードを削除する必要があります。各プラットフォームのコアは「rkxxxx.dtsi」で定義されています。したがって、構成された DTSI を AMP の DTS に含めて、使用する必要があるコアを削除するだけです。たとえば、A55 の RK3588 の Core3 を HAL/RTOS として使用します。

```text
/ {
    model = "Rockchip RK3588 EVB1 LP4 V10 Board";
    compatible = "rockchip,rk3588-evb1-lp4-v10", "rockchip,rk3588";
    cpus {
        cpu-map {
            cluster0 {
                /delete-node/ core3;
            };
        };
    };
    reserved-memory {
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;
        amp_reserved: amp@800000 {
            reg = <0x0 0x00800000 0x0 0x01800000>;
            no-map;
        };
    };
};
&arm_pmu {
    interrupt-affinity = <&cpu_l0>, <&cpu_l1>, <&cpu_l2>,
                 <&cpu_b0>, <&cpu_b1>, <&cpu_b2>, <&cpu_b3>;
};
/delete-node/ &cpu_l3;
```

A76 の RK3588 の Core3 を HAL/RTOS として使用して下さい:

```text
/ {
    model = "Rockchip RK3588 EVB1 LP4 V10 Board";
    compatible = "rockchip,rk3588-evb1-lp4-v10", "rockchip,rk3588";
    cpus {
        cpu-map {
            cluster2 {
                /delete-node/ core1;
            };
        };
    };
    reserved-memory {
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;
        amp_reserved: amp@800000 {
            reg = <0x0 0x00800000 0x0 0x01800000>;
            no-map;
        };
    };
};
&arm_pmu {
    interrupt-affinity = <&cpu_l0>, <&cpu_l1>, <&cpu_l2>, <&cpu_l3>,
                 <&cpu_b0>, <&cpu_b1>, <&cpu_b2>;
};
/delete-node/ &cpu_b3;
```

#### 4.2.3 Linux カーネルのメモリ リソース {#423-linux-kernel-memory-resources}

##### 4.2.3.1 実行中のメモリ構成 {#4231-running-memory-configuration}

DRAM はシステムの専用実行メモリです。 Linux カーネルは、デフォルトですべての DDR リソースを DRAM として使用します。したがって、マルチコアのヘテロジニアス システムでは、Linux カーネル DTS 上に他のシステムの DRAM のスペースを確保する必要があります。

RK3562を例に挙げる:

```text
/ {
    reserved-memory {
        /* rk3588-amp.dtsi */
        /* MCU address */
        mcu_reserved: mcu@8200000 {
            reg = <0x0 0x8200000 0x0 0x100000>;
            no-map;
        };
        /* rk3588-evb1-lp4-v10-linux-amp.dts */
        /* AP address */
        amp_reserved: amp@800000 {
            reg = <0x0 0x01800000 0x0 0x00800000>;
            no-map;
        };
    };
};
```

##### 4.2.3.2 共有メモリ構成 {#4232-share-memory-configuration}

Share Memoryは、複数のシステム間で情報を交換するための空間として機能します。 Linux カーネルは、デフォルトで、すべての DDR リソースを DRAM として利用します。したがって、マルチコアのヘテロジニアス システムでは、Linux カーネル DTS 上に共有メモリを予約する必要があります。

予約構成操作は、名前が異なる限り、Linux カーネル DRAM 構成と一貫しています。

RK3562を例に挙げる:

```text
/ {
    reserved-memory {
        /* rk3588-amp.dtsi */
        rpmsg_reserved: rpmsg@7c00000 {
            reg = <0x0 0x07c00000 0x0 0x400000>;
            no-map;
        };
    };
};
```

#### 4.2.4 Linux カーネルの周辺リソース {#424-peripheral-resources-of-the-linux-kernel}

Linux カーネルは、デフォルトで、すべての SoC リソースをデバイス ツリー ソース (DTS) に定義します。したがって、AMP が Linux カーネルの外部の周辺リソースを使用する必要がある場合は、DTS 内の対応するモジュールを無効にして、AMP が使用する他のシステムにリソースを割り当てる必要があります。

次の例では、LinuxカーネルからReal-Time Operating System (RTOS) に RK3562 EVB1 で使用するための I2C1 リソースを転送する方法を示します。

まず、 rk3562.dtsi で I2C1 の定義を見つけます。

```text
i2c1: i2c@ffa00000 {                                                 /* Module Name */
        compatible = "rockchip,rk3562-i2c", "rockchip,rk3399-i2c";
        reg = <0x0 0xffa00000 0x0 0x1000>;
        clocks = <&cru CLK_I2C1>, <&cru PCLK_I2C1>;                  /* Clock References */
        clock-names = "i2c", "pclk";
        interrupts = <GIC_SPI 13 IRQ_TYPE_LEVEL_HIGH>;               /* Interrupt Reference */
        pinctrl-names = "default";
        pinctrl-0 = <&i2c1m0_xfer>;                                  /* Pin Reference */
        #address-cells = <1>;
        #size-cells = <0>;
        status = "disabled";
};
```

DTS から、I2C1 のリソース構成は、I2C1 が次のことを必要とすることを示しています。

割り込みリソース

ピンリソース

クロックリソース

まず、DTS の I2C1 リソースを無効にします。

```text
&i2c1 {
       status = "disabled";
};
```

##### 4.2.4.1 割り込み構成 {#4241-interrupt-configuration}

I2C1 の割り込みリソースを Rockchip-amp の amp-irqs ノードに追加します。

```text
/ {
        rockchip_amp: rockchip-amp {
                compatible = "rockchip,amp";
                // ......
                /* Interrupt resources used by AMP */
-               amp-irqs = /bits/ 64 <GIC_AMP_IRQ_CFG_ROUTE(147, 0xd0, CPU_GET_AFFINITY(3, 0))>;
+               amp-irqs = /bits/ 64 <GIC_AMP_IRQ_CFG_ROUTE(147, 0xd0, CPU_GET_AFFINITY(3, 0))
+                                     GIC_AMP_IRQ_CFG_ROUTE(45, 0xd0, CPU_GET_AFFINITY(3, 0))>;
                                      // Add I2C1: 45 = I2C1 interrupt 13 + fixed offset 32
                // ......
        };
};
```

注: モジュールの割り込み番号と amp-irqs が参照する割り込み番号のオフセットは 32 に固定されています。

##### 4.2.4.2 ピン配置 {#4242-pin-configuration}

I2C1 ピン リソースを Rockchip-amp ノードに追加します。

```text
/ {
        rockchip_amp: rockchip-amp {
                compatible = "rockchip,amp";
                // ......
                /* Pin resources used by AMP */
                pinctrl-names = "default";
-               pinctrl-0 = <&uart7m1_xfer>;
+               pinctrl-0 = <&uart7m1_xfer>, <&i2c1m0_xfer>;
                // ......
        };
};
```

注: モジュールは複数のピン リソース セットを使用する場合があります。実際に加算に使用するグループを選択します。

##### 4.2.4.3 クロック構成 {#4243-clock-configuration}

I2C1 クロック リソースを Rockchip-amp ノードに追加します。

```text
/ {
        rockchip_amp: rockchip-amp {
                compatible = "rockchip,amp";
                // ......
                /* Clock resources used by AMP */
                clocks = <&cru FCLK_BUS_CM0_CORE>, <&cru CLK_BUS_CM0_RTC>,
                        <&cru PCLK_MAILBOX>, <&cru PCLK_INTC>,
                        <&cru SCLK_UART7>, <&cru PCLK_UART7>,
-                       <&cru PCLK_TIMER>, <&cru CLK_TIMER4>, <&cru CLK_TIMER5>;
+                       <&cru PCLK_TIMER>, <&cru CLK_TIMER4>, <&cru CLK_TIMER5>,
+                       <&cru CLK_I2C1>, <&cru PCLK_I2C1>;
                // ......
        };
};
```

### 4.3 RTOS リソース構成 {#43-rtos-resource-configuration}

#### 4.3.1 RT スレッド設定ファイル {#431-rt-thread-configuration-file}

一般的に、SoCレベルのプロジェクトでは、複数のボードレベルの構成がプリセットされます。プロジェクトの使用中に、CONFIG_RT_BOARD_NAMEの設定は、同じプロジェクトを複数のボードに適応させる必要がある場合に、scons --menuconfigコマンドを介して変更されます。

したがって、RT スレッド設定の内容には次のものが含まれます。

```text
<AMP_SDK>/internal/rk3588/rtos/bsp/rockchip/rk3562-32/
├── applications
├── board
│   ├── common                  # Common configuration
│   ├── Kconfig
│   ├── rk3562_evb1_lp4x        # Board-level configuration
│   └── SConscript
├── build.sh                    # Build script, containing some build configurations
└── ...
```

共通構成部分: チップの基本構成。プロジェクトの必須コードであり、すべてのボードレベルのプロジェクトに役立ちます。

ボードレベル構成部分: ボードレベル構成。GPIO、UART、I2C など、特定のボードの関連機能を構成します。

ビルド コマンド: ビルド コマンドは、コンパイル中にシステム パラメーターの受け渡しを実現し、柔軟なコンパイル手順を提供します。 build.sh スクリプトがある場合、その中でパラメータを直接定義できます。あるいは、特定のビルド パラメータをエクスポートし、scons コマンドを使用してコンパイルすることもできます。

##### 4.3.1.1 ボードレベルの関連ファイル {#4311-board-level-related-files}

RT-Thread プロジェクトのリソース構成 (一般的な構成とボードレベルの構成を含む)。

一般的な構成ファイルには次のものが含まれます。

```text
## Chapter-4 General Configuration
<AMP_SDK>/rtos/bsp/rockchip/rk3562-32/board/common/board_base.c
<AMP_SDK>/rtos/bsp/rockchip/rk3562-32/board/common/iomux_base.c
```

一般的な構成は、ハードウェア起動とデフォルトハードウェアリソースの初期化シーケンスを定義し、多数のRT_WEAK定義を提供しながら、ユーザーはボードレベルの設定でそれらを置き換えるのに便利です。

```text
RT_WEAK const struct clk_init clk_inits[];            // Weak definition of structure, can
be redefined in board-level configuration
RT_WEAK  void rt_hw_iomux_config(void);               // Weak definition of function, can be
redefined in board-level configuration
// ...                                                // Weak definition resources vary with different SoCs, not listed one by one
void rt_hw_board_init(void)
{
    // ... Initialization sequence, do not modify
}
```

ボードレベルの設定ファイルには次のものが含まれます。

```text
## Chapter-4 Board-Level Configuration
<AMP_SDK>/rtos/bsp/rockchip/rk3562-32/board/rk3562_evb1_lp4x/board.c
<AMP_SDK>/rtos/bsp/rockchip/rk3562-32/board/rk3562_evb1_lp4x/iomux.c
```

ボードレベルの構成では、RT_WEAKリソースを再定義する必要があります。

```text
// <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/board/rk3562_evb1_lp4x/iomux.c
void rt_hw_iomux_config(void)
{
    // ...
}
```

##### 4.3.1.2 コンパイル関連ファイル {#4312-compilation-related-files}

RT-Thread はコンパイルに SCONS を使用し、コンパイルに含まれるファイルは次のとおりです。

```text
cd <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/
rk3562-32/rtconfig.h               # Configuration file used for compilation
rtconfig.py                        # Compilation script, determining the location of the
compilation chain, and the input parameters of the compilation command, etc.
SConscript                         # SCONS link file
SConstruct                         # SCONS link file
build.sh                           # RT-Thread AP Core quick compilation script, MCU Core does not have this script
```

AP コアは ./build.sh スクリプトを使用してコンパイルを完了しますが、MCU コアは make コマンドを使用してコンパイルを完了します。

#### 4.3.2 RT スレッドのメモリ リソース {#432-rt-thread-memory-resources}

RT スレッドのメモリ割り当ては、コンパイルされたリンカー スクリプト ファイルによって割り当てられます。

```text
<AMP_SDK>/rtos/bsp/rockchip/rk3562-32/gcc_arm.ld.S
<AMP_SDK>/rtos/bsp/rockchip/rk3562-mcu/gcc_link.ld.S
```

##### 4.3.2.1 AP ランタイム メモリ構成 {#4321-ap-runtime-memory-configuration}

```text
/* cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/gcc_arm.ld.S */
MEMORY
{
    SRAM  (rxw) : ORIGIN = 0xfe480000, LENGTH = 64K            /* SYSTEM SRAM */
    DRAM  (rxw) : ORIGIN = FIRMWARE_BASE, LENGTH = DRAM_SIZE   /* DRAM */
    SHMEM (rxw) : ORIGIN = SHMEM_BASE, LENGTH = SHMEM_SIZE     /* shared memory for all cpu */
    LINUX_RPMSG (rxw) : ORIGIN = LINUX_RPMSG_BASE, LENGTH = LINUX_RPMSG_SIZE
}
## Chapter-4 cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/rtconfig.py
## Chapter-4 variable conversion, connecting the build.sh script and gcc_arm.ld.S file
CFLAGS += ' -DFIRMWARE_BASE={a} -DDRAM_SIZE={b} -DSHMEM_BASE={c} -DSHMEM_SIZE={d} -DLINUX_RPMSG_BASE={e} -DLINUX_RPMSG_SIZE={f}'.format(a=PRMEM_BASE, b=PRMEM_SIZE, c=SHMEM_BASE, d=SHMEM_SIZE, e=LINUX_RPMSG_BASE, f=LINUX_RPMSG_SIZE)
## Chapter-4 cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/build.sh
export RTT_PRMEM_BASE=$(eval echo \$CPU$1_MEM_BASE)            /* DRAM start location */
export RTT_PRMEM_SIZE=$(eval echo \$CPU$1_MEM_SIZE)            /* DRAM capacity size */
export RTT_SHMEM_BASE=0x07800000                               /* shared memory start location */
export RTT_SHMEM_SIZE=0x00400000                               /* shared memory capacity size */
export LINUX_RPMSG_BASE=0x07c00000                             /* rpmsg start location */
export LINUX_RPMSG_SIZE=0x00500000                             /* rpmsg capacity size */
```

RT-Thread AP Coreのメモリ構成は、gcc_arm.ld.Sにあります。コンパイル設定の利便性のために、rtconfig.pyからbuild.shに簡単にコンパイル変更を変換するパラメータもあります。

AP Coreに設定されるアドレス情報は、DDRの実際の物理アドレス情報に相当します。

DRAM は、build.sh のパラメータを通じて設定できます。

```text
CPU3_MEM_BASE=0x01800000
CPU3_MEM_SIZE=0x00800000
export RTT_PRMEM_BASE=$(eval echo \$CPU$1_MEM_BASE)             /* DRAM start location */
export RTT_PRMEM_SIZE=$(eval echo \$CPU$1_MEM_SIZE)             /* DRAM capacity size */
```

さまざまな変数名は rtconfig.py を通じて変換されます。

##### 4.3.2.2 AP 共有メモリ構成 {#4322-ap-shared-memory-configuration}

共有メモリのLINUX_RPMSGを例にとらえ、以下のコンテンツはgcc_arm.ld.Sで定義する必要があります。

```text
MEMORY {
    LINUX_RPMSG (rxw) : ORIGIN = LINUX_RPMSG_BASE, LENGTH = LINUX_RPMSG_SIZE
}
.linux_share_rpmsg (NOLOAD):
{
    PROVIDE(__linux_share_rpmsg_start__ = .);
    . += LINUX_RPMSG_SIZE;
    PROVIDE(__linux_share_rpmsg_end__ = .);
} > LINUX_RPMSG
```

LINUX_RPMSGの物理的なアドレスポインタは、コードで直接入手できます。

```text
/* [AMP_SDK]/rtos/bsp/rockchip/rk3562-32/board/common/rpmsg_base.h */
/* RPMSG shared memory information */
extern uint32_t __share_rpmsg_start__[];
extern uint32_t __share_rpmsg_end__[];
#define RPMSG_MEM_BASE      ((uint32_t)&__share_rpmsg_start__)
#define RPMSG_MEM_END       ((uint32_t)&__share_rpmsg_end__)
```

##### 4.3.2.3 MCU ランタイムメモリ構成 {#4323-mcu-runtime-memory-configuration}

```text
/* cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-mcu/gcc_link.ld.S */
MEMORY
{
    DDR   (rxw) : ORIGIN = 0x00000000, LENGTH = 512K               /* DRAM */
}
/* cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-mcu/Image/amp.its */
/ {
    images {
        mcu {
            //...
            load         = <0x08200000>;
            //...
        };
    };
};
```

RT-Thread MCU Coreのメモリ構成は、gcc_link.ld.Sとamp.itsが共同で完了します。

MCU コアと AP コアの違いは、MCU コアの起動位置が MCU コア自体の 0 番地であることです。したがって、MCU コアが認識するアドレスと実際の物理アドレスの間には固定オフセットが存在します。

```text
/* cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-mcu/gcc_link.ld.S */
MEMORY
{
    DDR   (rxw) : ORIGIN = 0x00000000, LENGTH = 512K               /* DRAM */
}
/* cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-mcu/Image/amp.its */
/ {
    images {
        mcu {
            //...
            load         = <0x08200000>;
            //...
        };
    };
};
```

上の例は、物理アドレス 0x08200000 、容量 512K の RT スレッド MCU DRAM の設定を示しています。

##### 4.3.2.4 MCU 共有メモリ構成 {#4324-mcu-shared-memory-configuration}

共有メモリLINUX_RPMSGをRK3562 RTスレッドMCUに追加する例として、以下の内容がgcc_arm.ld.Sで定義する必要があります。

```text
/* cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-mcu/gcc_link.ld.S */
MEMORY {
    // ...
    LINUX_RPMSG (rxw) : ORIGIN = 0x00100000, LENGTH = 0x00500000
}
//...
.linux_share_rpmsg (NOLOAD):
{
    PROVIDE(__linux_share_rpmsg_start__ = .);
    . += LINUX_RPMSG_SIZE;
    PROVIDE(__linux_share_rpmsg_end__ = .);
} > LINUX_RPMSG
/* cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-mcu/Image/amp.its */
/ {
    images {
        mcu {
            //...
            load         = <0x08200000>;
            //...
        };
    };
};
0x08300000 = 0x08200000 + 0x00100000
```

この例では、LINUX_RPMSGの物理的なアドレスは0x08300000 = 0x08200000 + 0x00100000です。 MCU可視相対アドレスは0x00100000です。 そのサイズは0x00500000バイト(5 MiB)です。

コードでは、LINUX_RPMSGの情報は入手できます。MCUでは、すべてのアドレス情報は独自の読み込みアドレスでオフセットされます。

```text
/* RPMSG share memory information */
extern uint32_t __share_rpmsg_start__[];
extern uint32_t __share_rpmsg_end__[];
#define RPMSG_MEM_BASE      ((uint32_t)&__share_rpmsg_start__)      /* 0x00100000 */
#define RPMSG_MEM_END       ((uint32_t)&__share_rpmsg_end__)        /* 0x00500000 */
```

#### 4.3.3 RTスレッドの周辺リソース {#433-peripheral-resources-of-rt-thread}

例えば、I2C1 リソースを RK3562 に追加することで、このセクションでは RT-Thread に周辺モジュールを追加する方法を紹介します。

##### 4.3.3.1 AP 割り込み構成 {#4331-ap-interrupt-configuration}

MCU コアを使用している場合は、このセクションをスキップしてください。 MCU は別個の NVIC コントローラーを使用するため、この構成は必要ありません。

irqsConfigのI2C1割に応答する必要性を宣言して下さい。

```text
// <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/board/common/board_base.c
// The system runs on CPU3, so CPU3 needs to respond to I2C1 interrupts.
#define CUR_CPU       3
static struct GIC_AMP_IRQ_INIT_CFG irqsConfig[] =
{
    // ...
    GIC_AMP_IRQ_CFG_ROUTE(I2C1_IRQn, 0xd0, CPU_GET_AFFINITY(CUR_CPU, 0)),
    // ...
}
```

##### 4.3.3.2 MCU 割り込み構成 {#4332-mcu-interrupt-configuration}

MCU に直接接続された割り込みは NVIC インターフェイスを経由し、他のすべての割り込みは INTMUX インターフェイスを経由する必要があります。

```text
<AMP_SDK>/hal/project/rk3562/src/test_demo.c
// NVIC interface example
/************************************************/
/*                                              */
/*                SOFTIRQ_TEST                  */
/*                                              */
/************************************************/
#ifdef SOFTIRQ_TEST
static void soft_isr(void)
{
    printf("softirq_test: enter isr\n");
}
static void softirq_test(void)
{
    printf("softirq_test start\n");
    HAL_NVIC_SetIRQHandler(RSVD0_MCU_IRQn, soft_isr);
    HAL_NVIC_EnableIRQ(RSVD0_MCU_IRQn);
    HAL_DelayMs(4000);
    HAL_NVIC_SetPendingIRQ(RSVD0_MCU_IRQn);
}
#endif
// INTMUX interface example
/************************************************/
/*                                              */
/*                  GPIO_TEST                   */
/*                                              */
/************************************************/
#ifdef GPIO_TEST
    //......
static void gpio_test(void)
{
    //......
    /* Test GPIO interrupt */
    HAL_GPIO_SetPinDirection(GPIO1, GPIO_PIN_B7, GPIO_IN);
    HAL_INTMUX_SetIRQHandler(GPIO1_IRQn, gpio1_isr, NULL);
    HAL_IRQ_HANDLER_SetGpioIRQHandler(GPIO_BANK1, GPIO_PIN_B7, b7_call_back, NULL);
    HAL_INTMUX_EnableIRQ(GPIO1_IRQn);
    HAL_GPIO_SetIntType(GPIO1, GPIO_PIN_B7, GPIO_INT_TYPE_EDGE_BOTH);
    HAL_GPIO_EnableIRQ(GPIO1, GPIO_PIN_B7);
    printf("test_gpio interrupt ready\n");
}
#endif
```

##### 4.3.3.3 ピン配置 {#4333-pin-configuration}

rt_hw_iomux_configのI2C1ピン構成を初期化して下さい。

```text
// <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/board/rk3562_evb1_lp4x/iomux.c
void i2c1_m0_iomux_config(void)
{
    HAL_PINCTRL_SetIOMUX(GPIO_BANK0,
                         GPIO_PIN_B3 | GPIO_PIN_B4,
                         PIN_CONFIG_MUX_FUNC1);
}
void rt_hw_iomux_config(void)
{
    // ...
    i2c1_m0_iomux_config();
    // ...
}
```

##### 4.3.3.4 クロック構成 {#4334-clock-configuration}

RT スレッドには CRU モジュールが組み込まれているため、追加のクロック スイッチ構成が不要です。

この時点から、RT-Thread の I2C インターフェイスを利用して I2C1 で動作できるようになります。

### 4.4 ベアメタルリソースの割り当て {#44-bare-metal-resource-allocation}

#### 4.4.1 RK HAL 設定ファイル {#441-rk-hal-configuration-file}

##### 4.4.1.1 ボードレベルの関連ファイル {#4411-board-level-related-files}

すべての RK HAL リソースは main.c で直接定義されており、ユーザーは独自に割り当て方法を設定できます。

##### 4.4.1.2 コンパイル関連ファイル {#4412-compilation-related-files}

RK HAL ビルドに関連するファイルは以下のとおりです。

```text
cd <AMP_SDK>/hal/project/rk3562/GCC
Makefile                           # Configuration file used for compilation
build.sh                           # Quick compilation script for RT-Thread AP Core, MCU Core does not have this script
```

AP コアは ./build.sh スクリプトを使用してコンパイルを完了しますが、MCU コアは make コマンドを使用してコンパイルを完了します。

#### 4.4.2 RK_HALの記憶資源 {#442-rk_hal-memory-resources}

HAL のメモリ割り当ては、コンパイルされたリンカー スクリプトによって割り当てられます。

```text
<AMP_SDK>/hal/project/rk3562/GCC/gcc_arm.ld.S
<AMP_SDK>/hal/project/rk3562-mcu/GCC/gcc_bus_m0.ld
```

##### 4.4.2.1 AP ランタイム メモリ構成 {#4421-ap-runtime-memory-configuration}

```text
/* cat <AMP_SDK>/hal/project/rk3562/GCC/gcc_arm.ld.S */
MEMORY
{
    SRAM  (rxw) : ORIGIN = SRAM_BASE, LENGTH = SRAM_SIZE            /* SYSTEM SRAM */
    DRAM  (rxw) : ORIGIN = FIRMWARE_BASE, LENGTH = DRAM_SIZE   /* DRAM */
    SHMEM (rxw) : ORIGIN = SHMEM_BASE, LENGTH = SHMEM_SIZE     /* shared memory for all cpu */
    LINUX_RPMSG (rxw) : ORIGIN = LINUX_RPMSG_BASE, LENGTH = LINUX_RPMSG_SIZE
}
## Chapter-4 cat <AMP_SDK>/hal/lib/CMSIS/Device/RK3562/Source/Templates/mmu_rk3562.c
## Chapter-4 Memory mapping, connect build.sh script and gcc_arm.ld.S file
## Chapter-4 if defined(NC_MEM_BASE) && defined(NC_MEM_SIZE)
    MMU_TTSection(MMUTable, FIRMWARE_BASE, (DRAM_SIZE - NC_MEM_SIZE) >> 20, Sect_Normal);
    MMU_TTSection(MMUTable, NC_MEM_BASE, NC_MEM_SIZE >> 20, Sect_Normal_NC);
#else
    MMU_TTSection(MMUTable, FIRMWARE_BASE, DRAM_SIZE >> 20, Sect_Normal);
#endif
    MMU_TTSection(MMUTable, SHMEM_BASE, SHMEM_SIZE >> 20, Sect_Normal_SH);
//    MMU_TTSection(MMUTable, SHMEM_BASE, SHMEM_SIZE >> 20, Sect_Normal_NC_SH);
#ifdef LINUX_RPMSG_BASE
    MMU_TTSection(MMUTable, LINUX_RPMSG_BASE, LINUX_RPMSG_SIZE >> 20, Sect_Normal_NC_SH);
#endif
## Chapter-4 cat <AMP_SDK>/hal/project/rk3562/GCC/build.sh
export FIRMWARE_CPU_BASE=$(eval echo \$CPU$1_MEM_BASE)            /* DRAM start position */
export DRAM_SIZE=$(eval echo \$CPU$1_MEM_SIZE)                    /* DRAM capacity size */
export SHMEM_BASE=0x07800000                                      /* shared memory start position */
export SHMEM_SIZE=0x00400000                                   /* shared memory capacity size */
export LINUX_RPMSG_BASE=0x07c00000                             /* rpmsg start position */
export LINUX_RPMSG_SIZE=0x00500000                             /* rpmsg capacity size */
```

HAL AP Coreのメモリ構成はgcc_arm.ld.Sにあります。コンパイル設定の利便性のために、build.shからmmu_rk3562.cにいくつかのパラメータが変換され、コンパイルの変更を促進します。

AP Coreに設定されるアドレス情報は、DDRの実際の物理アドレス情報に相当します。

DRAM は、build.sh のパラメータを通じて設定できます。

```text
CPU3_MEM_BASE=0x01800000
CPU3_MEM_SIZE=0x00800000
export FIRMWARE_CPU_BASE=$(eval echo \$CPU$1_MEM_BASE)             /* DRAM start position */
export DRAM_SIZE=$(eval echo \$CPU$1_MEM_SIZE)                     /* DRAM capacity size */
```

上記変数は、gcc_arm.ld.SのDRAM領域に対応しています。

```text
DRAM  (rxw) : ORIGIN = FIRMWARE_BASE, LENGTH = DRAM_SIZE    /* DRAM */
```

異なる変数名は mmu_rk3562.c で変換されます。

##### 4.4.2.2 AP 共有メモリ構成 {#4422-ap-shared-memory-configuration}

共有メモリのLINUX_RPMSGを例にとらえ、以下のコンテンツはgcc_arm.ld.Sで定義する必要があります。

```text
MEMORY {
    LINUX_RPMSG (rxw) : ORIGIN = LINUX_RPMSG_BASE, LENGTH = LINUX_RPMSG_SIZE
}
.linux_share_rpmsg (NOLOAD):
{
    PROVIDE(__linux_share_rpmsg_start__ = .);
    . += LINUX_RPMSG_SIZE;
    PROVIDE(__linux_share_rpmsg_end__ = .);
} > LINUX_RPMSG
```

直接、コード内のLINUX_RPMSGの物理的アドレスポインタを取得できます。

```text
/* <AMP_SDK>/hal/project/rk3562/src/test_demo.c */
extern uint32_t __linux_share_rpmsg_start__[];
extern uint32_t __linux_share_rpmsg_end__[];
#define RPMSG_LINUX_MEM_BASE ((uint32_t)&__linux_share_rpmsg_start__)
#define RPMSG_LINUX_MEM_END  ((uint32_t)&__linux_share_rpmsg_end__)
#define RPMSG_LINUX_MEM_SIZE (2UL * RL_VRING_OVERHEAD)
```

##### 4.4.2.3 MCU ランタイムメモリ構成 {#4423-mcu-runtime-memory-configuration}

```text
/* cat <AMP_SDK>/hal/project/rk3562-mcu/GCC/gcc_bus_m0.ld */
MEMORY
{
    DDR   (rxw) : ORIGIN = 0x00000000, LENGTH = 512K               /* DRAM */
}
/* cat <AMP_SDK>/hal/project/rk3562-mcu/Image/amp.its */
/ {
    images {
        mcu {
            //...
            load         = <0x08200000>;
            //...
        };
    };
};
```

HAL MCUコアのメモリ構成は、gcc_bus_m0.ldとamp.itsによって共同で定義されます。

MCU コアと AP コアの違いは、MCU コアの起動位置が MCU コア自体の 0 番地であることです。したがって、MCU コアが認識するアドレスと実際の物理アドレスの間には固定オフセットが存在します。

##### 4.4.2.4 MCU 共有メモリ構成 {#4424-mcu-shared-memory-configuration}

共有メモリLINUX_RPMSGをRK3562 HAL MCUに追加して、以下のコンテンツはgcc_bus_m0.ldで定義する必要があります。

```text
/* cat <AMP_SDK>/hal/project/rk3562-mcu/GCC/gcc_bus_m0.ld */
MEMORY {
    // ...
    LINUX_RPMSG (rxw) : ORIGIN = 0x00100000, LENGTH = 0x00500000
}
//...
.linux_share_rpmsg (NOLOAD):
{
    PROVIDE(__linux_share_rpmsg_start__ = .);
    . += LINUX_RPMSG_SIZE;
    PROVIDE(__linux_share_rpmsg_end__ = .);
} > LINUX_RPMSG
/* cat <AMP_SDK>/hal/project/rk3562-mcu/Image/amp.its */
/ {
    images {
        mcu {
            //...
            load         = <0x08200000>;
            //...
        };
    };
};
0x08300000 = 0x08200000 + 0x00100000
```

この例では、LINUX_RPMSGの物理的なアドレスは0x08300000 = 0x08200000 + 0x00100000です。 MCU可視相対アドレスは0x00100000です。 そのサイズは0x00500000バイト(5 MiB)です。

コードでは、LINUX_RPMSGの情報は入手できます。MCUでは、すべてのアドレス情報はセルフローディングアドレスでオフセットされます。

#### 4.4.3 RK HAL 周辺リソース {#443-rk-hal-peripheral-resources}

##### 4.4.3.1 AP 割り込み構成 {#4431-ap-interrupt-configuration}

RK HAL リソースは、main.c で直接定義されます。この例では、RK HAL の周辺モジュールを RK3562 に I2C1 リソースを追加することで追加する方法を示します。

```text
/* ------------------ I2C1 Interrupt Configuration --------------------*/
/* RK HAL bare CORE*/
static struct GIC_AMP_IRQ_INIT_CFG irqsConfig[] = {
    GIC_AMP_IRQ_CFG_ROUTE(I2C1_IRQn, 0xd0, CPU_GET_AFFINITY(3, 0)),
    GIC_AMP_IRQ_CFG_ROUTE(0, 0, CPU_GET_AFFINITY(1, 0)), /* sentinel */
};
static struct GIC_IRQ_AMP_CTRL irqConfig = {
    .cpuAff = CPU_GET_AFFINITY(1, 0),
    .defPrio = 0xd0,
    .defRouteAff = CPU_GET_AFFINITY(1, 0),
    .irqsCfg = &irqsConfig[0],
};
/* ------------------ I2C1 Pin Resources --------------------*/
static void HAL_IOMUX_I2C1M0_Config(void)
{
    HAL_PINCTRL_SetIOMUX(GPIO_BANK0,
                         GPIO_PIN_B3 | GPIO_PIN_B4,
                         PIN_CONFIG_MUX_FUNC1);
}
void main(void)
{
    uint32_t freq;
    struct I2C_HANDLE instance;
    /* HAL BASE Init */
    HAL_Init();
    /* BSP Init */
    BSP_Init();
    /* Interrupt Init */
    HAL_GIC_Init(&irqConfig);
    HAL_IOMUX_I2C1M0_Config();
    freq = HAL_CRU_ClkGetFreq(g_i2c1dev.clkID);
    HAL_I2C_Init(&instance, g_i2c1dev.pReg, freq, I2C_100K);
    // i2c operations ...
    while (1);
}
```

##### 4.4.3.2 MCU 割り込み構成 {#4432-mcu-interrupt-configuration}

RK HAL リソースは、main.c で直接定義されます。RK3562 MCU の I2C1 リソースの追加を例にすると、このセクションでは、RK HAL の周辺モジュールを追加する方法を示します。

```text
/* ------------------ I2C1 Pin Resources --------------------*/
static void HAL_IOMUX_I2C1M0_Config(void)
{
    HAL_PINCTRL_SetIOMUX(GPIO_BANK0,
                         GPIO_PIN_B3 | GPIO_PIN_B4,
                         PIN_CONFIG_MUX_FUNC1);
}
void main(void)
{
    uint32_t freq;
    struct I2C_HANDLE instance;
    /* HAL BASE Init, MCU Core uses NVIC controller, HAL_Init completes NVIC initialization */
    HAL_Init();
    /* BSP Init */
    BSP_Init();
    HAL_IOMUX_I2C1M0_Config();
    freq = HAL_CRU_ClkGetFreq(g_i2c1dev.clkID);
    HAL_I2C_Init(&instance, g_i2c1dev.pReg, freq, I2C_100K);
    // i2c operations ...
    while (1);
}
```

##### 4.4.3.3 ピン配置 {#4433-pin-configuration}

I2C1ピン構成はMCUとAPの上で同じで、HAL_PINCTRL_SetIOMUX機能を使用して必須ピン関数が構成されます。

```text
/* ------------------ I2C1 Pin Resources --------------------*/
static void HAL_IOMUX_I2C1M0_Config(void)
{
    HAL_PINCTRL_SetIOMUX(GPIO_BANK0,
                         GPIO_PIN_B3 | GPIO_PIN_B4,
                         PIN_CONFIG_MUX_FUNC1);
}
void main(void)
{
    //......
    HAL_IOMUX_I2C1M0_Config();
    //......
}
```

##### 4.4.3.4 クロック構成 {#4434-clock-configuration}

I2C1 クロック構成は、MCU と AP の同じで、HAL_CRU_ClkGetFreq と HAL_I2C_Init はクロック周波数を取得し、I2C デバイスを初期化します。

```text
void main(void)
{
   uint32_t freq;
   struct I2C_HANDLE instance;
   //......
   HAL_CRU_ClkGetFreq(g_i2c1dev.clkID);
   HAL_I2C_Init(&instance, g_i2c1dev.pReg, freq, I2C_100K);
   //......
}
```

### 4.5 キャッシュの一貫性 {#45-cache-coherence}

#### 4.5.1 キャッシュの一貫性を維持する 3 つの方法 {#451-three-ways-to-maintain-cache-coherence}

キャッシュの一貫性を維持するには、次の 3 つの方法があります。

1. キャッシュを無効にするのが最も簡単な方法ですが、CPU パフォーマンスが大幅に低下する可能性があります。

2. ソフトウェア管理によるコヒーレンスは、データ共有の問題に対する従来のソリューションであり、ソフトウェアがキャッシュ内のダーティ データをクリアまたはリフレッシュし、古いデータを無効にしてキャッシュ コヒーレンスを維持します。ただし、ソフトウェア インターフェイスを頻繁に呼び出すと、システム リソースが消費されます。

3. ハードウェア管理のコヒーレンスは、簡素化されたソフトウェア ソリューションを提供します。ハードウェアを通じて、「共有」としてマークされたキャッシュ データは常に自動的に更新されます。共有ドメイン内のすべてのプロセッサと、CPU キャッシュのハードウェア整合性バス (ACP など) に参加している周辺機器は、まったく同じデータを参照します。

#### 4.5.2 APコアとMCUコア間 {#452-between-ap-cores-and-mcu-cores}

AP コアと MCU コアの間には、ハードウェア管理による一貫性はありません。使用できる方法は 1 と 2 のみです。

#### 4.5.3 AP コア間 {#453-between-ap-cores}

AP コアの場合、ARM Cortex-A シリーズ プロセッサは、ハードウェアによって維持されるキャッシュ コヒーレンスを幅広くサポートします。マニュアルで確認できます。 3 つの方法はすべて使用できます。

ハードウェア管理のコヒーレンスの場合、同じクラスター内で、複数のコア間のキャッシュ コヒーレンスは、DynamIQ アーキテクチャの場合は DSU (DynamIQ System Unit) によって、big.LITTLE アーキテクチャの場合は SCU (Snoop Control Unit) によって維持されます。異なるクラスター間のキャッシュ コヒーレンスは、CCI (キャッシュ コヒーレント インターコネクト) によって維持されます。これらは MOESI/MESI プロトコルに従います。

ハードウェアを使用してキャッシュ コヒーレンスを維持する場合、ソフトウェアは共有メモリ アドレスに対応する MMU ページ テーブルの共有可能属性とキャッシュ可能属性を設定するだけでよく、他の設定は必要ありません。

共有可能属性とキャッシュ可能属性がキャッシュ コヒーレンスに及ぼす影響を要約すると、次のようになります。

|  | 共有不可 | 内部共有可能 | 外部共有可能 |
| --- | --- | --- | --- |
| キャッシュ不可能な | データはキャッシュされません | データはキャッシュされません | データはキャッシュされません |
| write-back キャッシュ可能 | ハードウェアはキャッシュの一貫性を維持しません | ハードウェアは、コア間で同じクラスター内でキャッシュの一貫性を維持します | ハードウェアは、異なるクラスター間のキャッシュ一貫性を維持 |
| キャッシュ可能な書き込みスルー | 上記と同じ | 上記と同じ | 上記と同じ |

## 5. .. Chapter-5 ブートソリューション {#5-chapter-5-booting-solution}

### 5.1 Rockchip SoC プロセッサのアーキテクチャ {#51-rockchip-soc-processor-architecture}

Rockchip マルチコア ヘテロジニアス システムでは、Rockchip SoC プロセッサ アーキテクチャは次の図に示すように抽象化できます。

AP コア (アプリケーション プロセッサ)、通常は ARM Cortex-A プロセッサ コア。

MCU コア (マイクロ コントローラー ユニット)、通常は ARM Cortex-M または RISC-V プロセッサ コア。

![元のRockchipAMPの実例:5.1 RockchipSoCプロセッサーアーキテクチャー — 58](/docs/rockchip-amp/assets/en-p058-fig01.webp)

### 5.2 デュアル AP ブート ソリューション {#52-dual-ap-boot-solution}

RK3562 を例にとると、RK3562 はクアッドコア ARM Cortex-A53 プロセッサであり、CPU0、CPU1、CPU2、および CPU3 に抽象化されます。 Rockchip のマルチコア ヘテロジニアス システムを実行する場合、動作モードのさまざまな組み合わせがサポートされます。

#### 5.2.1 Linux + RTOS またはベアメタル {#521-linux--rtos-or-bare-metal}

##### 5.2.1.1 ファームウェアの例: カーネル + RT スレッド / HAL {#5211-example-firmware-kernel--rt-thread--hal}

カーネル+ RT-Thread / HALブートソリューションを使用する場合、デフォルトのRTOSはCPU3で動作します。 起動中に、BootloaderはCPU0で稼働し、最初にU-Bootにロードします。 U-Bootでは、CPU3で実行されているAMPファームウェアを読み、開始します。 U-BootはCPU0で実行し、Linuxカーネルをロードして起動し、オンにCPU1とCPU2が起動します。 フローは次のとおりです。

![オリジナルRockchipAMPイラスト:5.2.1.1例ファームウェア:カーネル+ RTスレッド/HAL — 59](/docs/rockchip-amp/assets/en-p059-fig01.webp)

カーネル+ RTスレッド/ HALのamp_linux.itパッケージファイルは、次のように設定します。

```text
/dts-v1/;
/ {
    description = "FIT source file for Rockchip AMP";
    #address-cells = <1>;
    images {
        amp3 {
            description  = "bare-metal-core3";
            data         = /incbin/("cpu3.bin");
            type         = "firmware";
            compression  = "none";
            arch         = "arm";         // arm or arm64, it is arm by default
            cpu          = <0x3>;         // CPU ID
            thumb        = <0>;
            hyp          = <0>;
            load         = <0x01800000>;  // DRAM start address
            // Compilation configuration, automatically cleared by the compilation script after compilation
            compile {
                size         = <0x00800000>; // DRAM size
                srambase     = <0xfe480000>; // SRAM start address
                sramsize     = <0x00010000>; // SRAM size
                sys          = "rtt"; // CPU running system: HAL or RT-Thread
                // RT-Thread compilation configuration file
                rtt_config   = "board/rk3562_evb1_lp4x/defconfig";
            };
            udelay       = <10000>; // CPU startup delay, the delay time when multiple CPUs start in sequence
            hash {
                algo = "sha256";
            };
        };
        // An images can contain multiple sub-nodes, SDK will traverse all nodes under images and compile and package automatically according to node information
    };
    // Shared memory information, compilation configuration, automatically cleared by the compilation script after compilation
    share {
        shm_base         = <0x07800000>; // Multi-core CPU shared SDRAM memory start address
        shm_size         = <0x00400000>; // Multi-core CPU shared SDRAM memory allocation size
        rpmsg_base       = <0x07C00000>; // RPMSG shared memory start address
        rpmsg_size       = <0x00500000>; // RPMSG shared memory allocation size
        // Main system core ID, when multiple AMPs contain multiple systems, this parameter sets the CPU ID of the main system
        // In pure RTOS AMP, it defaults to "0x01"
        // When an AMP system includes linux, the linux cpu0 is configured as the main core by default
        primary = <0x0>;
    };
    configurations {
        default = "conf";
        conf {
            description = "Rockchip AMP images";
            rollback-index = <0x0>;
            loadables = "amp3"; // Loadable image, only "amp3" in this example
            signature {
                algo = "sha256,rsa2048";
                padding = "pss";
                key-name-hint = "dev";
                sign-images = "loadables";
            };
            /* - run linux on cpu0 * - it is brought up by amp (that run on U-Boot) * - it is boot entry depends on U-Boot */
            linux {
                description  = "linux-os";
                arch         = "arm64";
                cpu          = <0x000>;
                thumb        = <0>;
                hyp          = <0>;
                udelay       = <0>;
                // If the AMP system conflicts with the Kernel loading position, adjust the Kernel loading position
                load         = <0x2000000>; // Kernel loading position
                load_c       = <0x4880000>; // Compressed Kernel loading position
            };
        };
    };
};
```

##### 5.2.1.2 ファームウェア例: カーネル + 3 HAL {#5212-example-firmware-kernel--3-hal}

カーネル + 3 * HAL ブート ソリューションを使用する場合、デフォルトの Linux は CPU0 で実行されます。起動中、ブートローダーは CPU0 で実行され、最初に U-Boot にロードされます。 U-Boot では、amp.img ファームウェアを読み取り、ロード可能 = "amp1"、"amp2"、"amp3" の順序でベアメタル ファームウェアをロードします。 、対応する CPU1、CPU2、および CPU3 コアを開始します。 U-Boot は引き続き CPU0 で実行され、Linux カーネルのロードを続けます。プロセスのフローチャートは次のとおりです。

![オリジナルRockchipAMPイラスト:5.2.1.2例ファームウェア:Kernel + 3 HAL — 61](/docs/rockchip-amp/assets/en-p061-fig01.webp)

カーネルのamp_linux.its + 3 * HAL / RT-Threadのパッケージファイルの設定は次のとおりです。

```text
description = "FIT source file for Rockchip AMP";
#address-cells = <1>;
images {
    amp1 {
    // ......
    }
    amp2 {
    // ......
    }
    amp3 {
        description  = "bare-metal-core3";
        data         = /incbin/("cpu3.bin");
        type         = "firmware";
        compression  = "none";
        arch         = "arm";         // arm or arm64, default arm
        cpu          = <0x3>;         // CPU ID
        thumb        = <0>;
        hyp          = <0>;
        load         = <0x01800000>;  // DRAM start address
        // Compile configuration, automatically cleared by the compile script after compilation
        compile {
            size         = <0x00800000>; // DRAM size
            srambase     = <0xfe480000>; // SRAM start address
            sramsize     = <0x00010000>; // SRAM size
            sys          = "hal"; // CPU running system: HAL or RT-Thread
            // RT-Thread compilation configuration file
            rtt_config   = "board/rk3562_evb1_lp4x/defconfig";
        };
        udelay       = <10000>; // CPU startup delay, delay time when multiple CPUs start in sequence
        hash {
            algo = "sha256";
        };
    };
    // An images can contain multiple sub-nodes, and the SDK will traverse all nodes under images, automatically compiling and packaging based on node information
};
## Chapter-5 Shared memory information, compile configuration, automatically cleared by the
compile script after compilation
share {
    shm_base         = <0x07800000>; // Multi-core CPU shared SDRAM memory start address
    shm_size         = <0x00400000>; // Multi-core CPU shared SDRAM memory allocation size
    rpmsg_base       = <0x07C00000>; // RPMSG shared memory start address
    rpmsg_size       = <0x00500000>; // RPMSG shared memory allocation size
    // Master system core ID, when multiple AMPs contain multiple systems, this parameter sets the CPU ID of the main system
    // In pure RTOS AMP, it is default to "0x01"
    // When the AMP system contains Linux, the Linux cpu0 is configured as the main core by default
    primary = <0x0>;
};
configurations {
    default = "conf";
    conf {
        description = "Rockchip AMP images";
        rollback-index = <0x0>;
        // Image load list: When there are multiple amp images,
        // For example: loadables = "amp0", "amp1", "amp2", "amp3"...
        // When CPU0 is the boot core, the actual loading order is: amp1-->amp2-->amp3->...-
>amp0
        // And so on, the boot core is occupied during the boot phase and will be the last to start
        // Load the image, in this example, there are "amp1", "amp2", "amp3"
        loadables = "amp1", "amp2", "amp3";
        signature {
            algo = "sha256,rsa2048";
            padding = "pss";
            key-name-hint = "dev";
            sign-images = "loadables";
        };
        /* - run linux on cpu0 * - it is brought up by amp(that run on U-Boot) * - it is boot entry depends on U-Boot */
        linux {
            description  = "linux-os";
            arch         = "arm64";
            cpu          = <0x000>;
            thumb        = <0>;
            hyp          = <0>;
            udelay       = <0>;
            // If the AMP system conflicts with the Kernel loading position, adjust the Kernel loading position
            load         = <0x2000000>; // Kernel loading position
            load_c       = <0x4880000>; // Compressed Kernel loading position
        };
    };
};
```

#### 5.2.2 RTOS + ベアメタル {#522-rtos--bare-metal}

##### 5.2.2.1 ファームウェア例: HAL + HAL {#5221-example-firmware-hal--hal}

HAL + HAL ブート ソリューションを使用する場合、プライマリ ブートローダーは CPU0 で動作し、最初に U-Boot にロードされ、amp.img ファームウェアを読み取り、ベアメタル ファームウェア cpu1.bin、cpu2.bin、cpu3.bin をロードして、対応するコア CPU1、CPU2、および CPU3 コアを開始します。 U-Boot は引き続き CPU0 で実行され、残りのベアメタル cpu0.bin ファームウェアをロードします。プロセスのフローチャートは次のとおりです。

![オリジナルRockchipAMPイラスト:5.2.2.1例ファームウェア:HAL + HAL — 63](/docs/rockchip-amp/assets/en-p063-fig01.webp)

HAL + HAL のパッケージングファイル amp_linux.its は、次のように構成されます。

```text
description = "FIT source file for Rockchip AMP";
        #address-cells = <1>;
        images {
                amp0 {
                // ......
                }
                amp1 {
                        description  = "Bare-metal core3";
                        data         = /incbin/("cpu1.bin");
                        type         = "firmware";
                        compression  = "none";
                        arch         = "arm";         // arm or arm64, default arm
                        cpu          = <0x1>;         // CPU ID
                        thumb        = <0>;
                        hyp          = <0>;
                        load         = <0x00800000>;  // DRAM start address
                        // Compilation configuration, automatically cleared by the compilation script after Compilation
                        compile {
                                size         = <0x00800000>; // DRAM size
                                srambase     = <0xfe480000>; // SRAM start address
                                sramsize     = <0x00010000>; // SRAM size
                                sys          = "hal"; // CPU running system: HAL or RT-Thread
                                // RT-Thread compilation configuration file
                                rtt_config   = "board/rk3562_evb1_lp4x/defconfig";
                        };
                        udelay       = <10000>; // CPU startup delay, delay time when multiple CPUs start in sequence
                        hash {
                                algo = "sha256";
                        };
                }
                amp2 {
                // ......
                }
                amp3 {
                // ......
                };
                // Multiple sub-nodes can be included under one images, SDK will traverse all nodes under images, and automatically compile and package according to the node information
        };
        // Shared memory information, compilation configuration, automatically cleared by the compilation script after compilation
        share {
                shm_base         = <0x07800000>; // Multi-core CPU shared SDRAM memory start address
                shm_size         = <0x00400000>; // Multi-core CPU shared SDRAM memory allocation size
                rpmsg_base       = <0x07C00000>; // RPMSG shared memory start address
                rpmsg_size       = <0x00500000>; // RPMSG shared memory allocation size
                // Master system core ID, when multiple AMPs contain multiple systems, this parameter sets the CPU ID of the primary system
                // In pure RTOS AMP, it is defaulted to "0x01"
                // When the AMP system contains Linux, the Linux cpu0 is configured as the primary core by default
                primary = <0x0>;
        };
        configurations {
                default = "conf";
                conf {
                        description = "Rockchip AMP images";
                        rollback-index = <0x0>;
                        // Image load list: when there are multiple amp images,
                        // For example: loadables = "amp0", "amp1", "amp2", "amp3"...
                        // When CPU0 is the boot core, the actual loading order is: amp1--
>amp2-->amp3-->...-->amp0
                        // And so on, the boot core is occupied during the boot phase and will be the last to start in the AMP
                        // Load image, in this example there are "amp1", "amp2", "amp3"
                        loadables = "amp0", "amp1", "amp2", "amp3";
                        signature {
                                algo = "sha256,rsa2048";
                                padding = "pss";
                                key-name-hint = "dev";
                                sign-images = "loadables";
                        };
                };
        };
```

##### 5.2.2.2 ファームウェアの例: RT スレッド + HAL {#5222-example-firmware-rt-thread--hal}

RTOS + ベアメタル ブート ソリューションを使用する場合、予備ブートローダーは CPU0 で実行され、最初に U-Boot にロードされ、amp.img ファームウェアを読み取り、次に cpu1.bin (RTOS ファームウェア) と cpu2.bin、cpu3.bin 2 つのベアメタル ファームウェアをロードし、対応する CPU1、CPU2、CPU3 コアを起動します。 U-Boot は引き続き CPU0 で実行され、ベアメタル ファームウェア、つまり cpu0.bin のロードと起動を続けます。フローチャートは次のとおりです。

![オリジナルRockchipAMPイラスト:5.2.2.2例ファームウェア:RTスレッド+HAL — 66](/docs/rockchip-amp/assets/en-p066-fig01.webp)

RT-Thread + HAL、amp_linux.it のパッケージングファイルは以下のとおりです。

```text
description = "FIT source file for Rockchip AMP";
        #address-cells = <1>;
        images {
                amp0 {
                // ......
                }
                amp1 {
                        description  = "Bare-metal core3";
                        data         = /incbin/("cpu1.bin");
                        type         = "firmware";
                        compression  = "none";
                        arch         = "arm";         // arm or arm64, default arm
                        cpu          = <0x1>;         // CPU ID
                        thumb        = <0>;
                        hyp          = <0>;
                        load         = <0x00800000>;  // DRAM start address
                        // Compilation configuration, automatically cleared by the compilation script after compilation
                        compile {
                                size         = <0x00800000>; // DRAM size
                                srambase     = <0xfe480000>; // SRAM start address
                                sramsize     = <0x00010000>; // SRAM size
                                sys          = "rtt"; // CPU running system: HAL or RT-Thread
                                // RT-Thread compilation configuration file
                                rtt_config   = "board/rk3562_evb1_lp4x/defconfig";
                        };
                        udelay       = <10000>; // CPU startup delay, delay time when multiple CPUs start in sequence
                        hash {
                                algo = "sha256";
                        };
                }
                amp2 {
                // ......
                }
                amp3 {
                // ......
                };
                // Under one images, multiple sub-nodes can be included, and the SDK will traverse all nodes under images, automatically compiling and packaging based on node information
        };
        // Shared memory information, compilation configuration, automatically cleared by the compilation script after compilation
        share {
                shm_base         = <0x07800000>; // Multi-core CPU shared SDRAM memory start address
                shm_size         = <0x00400000>; // Multi-core CPU shared SDRAM memory allocation size
                rpmsg_base       = <0x07C00000>; // RPMSG shared memory start address
                rpmsg_size       = <0x00500000>; // RPMSG shared memory allocation size
                // Master system core ID, when multiple AMPs contain multiple systems, this parameter sets the CPU ID of the main system
                // In pure RTOS AMP, it is defaulted to "0x01"
                // When the AMP system contains Linux, the Linux cpu0 is configured as the main core by default
                primary = <0x0>;
        };
        configurations {
                default = "conf";
                conf {
                        description = "Rockchip AMP images";
                        rollback-index = <0x0>;
                        // Image load list: when there are multiple amp images,
                        // For example: loadables = "amp0", "amp1", "amp2", "amp3"...
                        // When CPU0 is the boot core, the actual load order is: amp1-->amp2-
->amp3-->...-->amp0
                        // And so on, the boot core is occupied during the boot phase and will be the last to start in the AMP
                        // Load image, this example has "amp1", "amp2", "amp3"
                        loadables = "amp0", "amp1", "amp2", "amp3";
                        signature {
                                algo = "sha256,rsa2048";
                                padding = "pss";
                                key-name-hint = "dev";
                                sign-images = "loadables";
                        };
                };
        };
```

### 5.3 AP + MCU ブート ソリューション {#53-ap--mcu-boot-solution}

#### 5.3.1 Linux + MCU RTOS またはベアメタル {#531-linux--mcu-rtos-or-bare-metal}

##### 5.3.1.1 ファームウェアの例: カーネル + MCU RT スレッドまたは HAL {#5311-example-firmware-kernel--mcu-rt-thread-or-hal}

Linux + 1 MCU ブート ソリューションを使用して、起動時に、ブートローダは、CPU0 で実行され、最初に U ボットにロードします。 U ボットでは、AMP ファームウェアを実行している MCU を読み込み、開始します。 U ボットは CPU0 で実行し続け、Linux カーネルの読み込みと起動を続けます。その後、CPU1、CPU2、および CPU3 を起動します。 プロセスフローチャートは次のとおりです。

![オリジナルRockchipAMPイラスト:5.3.1.1例ファームウェア:Kernel + MCU RT-Thread or HAL — 68](/docs/rockchip-amp/assets/en-p068-fig01.webp)

Kernel + MCU RT-Thread / HAL、amp_linux.itsのパッケージファイルは、次のように設定します。

```text
/dts-v1/;
/ {
        description = "Rockchip AMP FIT Image";
        #address-cells = <1>;
        images {
                mcu {
                        description  = "mcu"; // The firmware compiled from the hal, rtt
system is unified as mcu.bin
                        data         = /incbin/("./mcu.bin");
                        type         = "standalone"; // must be "standalone"
                        compression  = "none";
                        arch         = "arm"; // "arm64" or "arm", the same as U-Boot state
                        load         = <0x08200000>; // MCU program RAM start address
                        udelay       = <1000000>; // Boot delay time
                        hash {
                                algo = "sha256";
                        };
                };
        };
        configurations {
                default = "conf";
                conf {
                        description = "Rockchip AMP images";
                        rollback-index = <0x0>;
                        // Load image, only "mcu" in this example
                        loadables = "mcu";
                        signature {
                                algo = "sha256,rsa2048";
                                padding = "pss";
                                key-name-hint = "dev";
                                sign-images = "loadables";
                        };
                };
        };
};
```

### 5.4 異なるメモリのブート ソリューション {#54-boot-solutions-for-different-memory}

SDK は、eMMC、Flash、SD カードなどのさまざまなストレージ メディア向けのブートソリューションをサポートしています。これにより、開発者は異なるストレージデバイスの利点をよりよく使用し、特定のプロジェクト要件に応じて最適なストレージソリューションを選択することができます。

#### 5.4.1 eMMC /フラッシュから起動 {#541-booting-from-emmc--flash}

Rockchip ソリューションは、通常、システム起動を開始する主要なブートデバイスとして eMMC / Flash を利用しています。システムのブートローダとオペレーティングシステムカーネルのファームウェアは、eMMC / フラッシュチップに保存されます。主なプロセスは次のとおりです。

1. パワーオンブート:

チップの電源がオンになると、デバイスの内部ブート ROM コードが実行されます。

ブート ROM は、ブートローダーをメモリにロードする役割を果たします。

2. ブートローダー:

bootloader は、eMMC / Flash ストレージデバイスのブートパーティションにあるコードの特別なセグメントです。

ブートローダーは通常、U-Boot または Rockchip が提供するカスタム ブートローダーです。

ブートローダーは、システム ハードウェアの初期化、カーネルとファイル システムのロード、およびカーネルへの制御の転送を担当します。

3. カーネルの読み込み:

bootloader は、eMMC/Flash のブートパーティションから Linux カーネルイメージをメモリにロードします。

ブートローダーは、デバイス ツリー Blob (DTB) およびその他の必要なファイルをロードすることもできます。

4. カーネルブート:

ロードされたカーネル イメージはメモリに解凍され、実行が開始されます。

カーネルはハードウェアの初期化、割り込みの設定、スケジューラの起動などを行います。

カーネルは、デバイス ツリー Blob (DTB) からの情報に基づいてハードウェア デバイスを構成し、識別します。

カーネルは起動時にrootファイルシステムをマウントします。 5. .. ファイル システム土台:

カーネルは、デバイスツリーブロブ(DTB)の指示に従って、eMMC /フラッシュからルートファイルシステムをマウントします。

ルート ファイル システムには、ext4、FAT などのタイプがあります。

ファイル システムがマウントされると、システムはファイル システム内のファイルおよびディレクトリにアクセスできるようになります。

6. ユーザー空間の初期化:

初期化スクリプトまたはシステム サービスは、ユーザー空間のプロセスとサービスを開始する役割を果たします。

ユーザー空間のプロセスとサービスは、必要に応じてアプリケーション、ネットワーク サービスなどを開始できます。

詳細と構成については、「Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdf」というタイトルのドキュメントの「ストレージ」セクションを参照してください。

### 5.5 クイックスタートガイド {#55-quick-start-guide}

#### 5.5.1 SDカードブート {#551-sd-card-boot}

SD カード ブートは、SD カードからの直接ブートを可能にする RK のツールによって容易になり、ユーザーがデバイスの内部ストレージにファームウェアを再フラッシュすることなく、ブート ファームウェアを更新するプロセスが大幅に簡素化されます。詳細な実装手順は、ファームウェアを SD カードに書き込み、SD カードをプライマリ ストレージとして使用することです。コントローラーが SD カードから起動すると、ファームウェアと一時ファイルの両方が SD カードに保存されるため、ローカルのプライマリ ストレージの存在に関係なく、通常の操作が可能になります。

詳しい起動プロセスと関連詳細については、ドキュメント「Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdf」および「Rockchip_Developer_Guide_SD_Boot_CN.pdf」の SD カード起動セクションの説明を参照してください。

### 5.6 高速ブートソリューション {#56-fast-boot-solution}

SDK はシステムの高速ブート ソリューションをサポートしています。 SoC に組み込まれた高性能 MCU を使用することで、ブート フェーズ中に AP 側でいくつかの単純なスレッド操作を実行できるように支援し、操作タスクの迅速な実行を可能にします。

#### 5.6.1 SPL ブート ソリューション {#561-spl-boot-solution}

SPL ソリューションとは、SPL 段階で事前に MCU ファームウェアをリリースしてロードすることで、電源投入から MCU ファームウェアのロードまでの時間を短縮するアプローチを指します。

たとえば、RK3562 をパワーアップからMCUの第一次制御業務完了まで、200mS と同じくらい高速にすることができます。

SPL ブート ソリューションの詳細な構成は次のとおりです。

SPL ステージでの起動は、 rkbin リポジトリの RKTRUST/RK3562TRUST.ini を変更して MCU を有効にする必要があります。デフォルトファームウェアは 0x08200000 で動作します。

```text
MCU=bin/rk35/rk3562_mcu_v1.00.bin,0x08200000,okay
```

uboot リポジトリで、次のコマンドを使用してコンパイルします。

```text
./make.sh rk3562 --spl-new
```

MCU ファームウェアは uboot.img にパッケージ化されており、SPL によるロードとリリースを担当します。

#### 5.6.2 デュアルストレージブートソリューション {#562-dual-storage-boot-solution}

デュアルストレージソリューションは、NORとeMMCを組み合わせる構成を指します。MCUファームウェアは小さなフラッシュメモリに保存され、APファームウェアはeMMCファームウェアに配置されます。eMMCと比較してパワーアップ時のフラッシュの非常に短い初期化時間のために、MCUファームウェアはより迅速に読み込むことができます。

デュアル ストレージ ソリューションの詳細な構成については、文書『Rockchip 開発者ガイド デュアル ストレージ CN.pdf』を参照してください。

## 6. .. 第6章 コミュニケーション戦略 {#6-chapter-6-communication-strategy}

### 6.1 プロセッサ間割り込みのトリガ {#61-inter-processor-interrupt-triggering}

Rockchip AMP 通信戦略は、共有メモリと組み合わせた割り込みを使用して実装されます。送信者は共有メモリ内のデータを更新した後、割り込みをトリガーして、受信者にデータを処理するよう通知します。現在、プロセッサ間割り込みトリガーには、メールボックス割り込みトリガー、ソフトウェア割り込みトリガー、および SGI トリガーの 3 つの方法が提供されています。さらに、Rockchip マルチコア ヘテロジニアス システムは、信頼性の高いアトミック操作のためのハードウェア スピンロックも提供します。

#### 6.1.1 メールボックス割り込みトリガー {#611-mailbox-interrupt-trigger}

コア間通信に RK メールボックス モジュールを利用すると、メールボックス割り込みをトリガーしながら 32 ビットのコマンド レジスタ データと 32 ビットのデータ レジスタ データを送信できます。

```text
#ifdef PRIMARY_CPU
// Master interrupt handling, the function will be callback here
static void mbox_master_isr(int vector, void *param)
{
    HAL_MBOX_IrqHandler(vector, pMBox);
    HAL_GIC_EndOfInterrupt(vector);
}
//  Interrupt Callback in the Mailbox
static void mbox_master_cb(struct MBOX_CMD_DAT *msg, void *args)
{
    uint32_t cpu_id;
    struct MBOX_CMD_DAT rx_msg = *msg;
    cpu_id = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    // Process the received 32-bit Command data and a 32-bit Data
    printf("mbox master: receive cpu-%ld cmd=0x%lx data=0x%lx\n", cpu_id, rx_msg.CMD, rx_msg.DATA);
}
#else
// Remote interrupt handling, the function will be callback here
static void mbox_remote_isr(int vector, void *param)
{
    HAL_MBOX_IrqHandler(vector, pMBox);
    HAL_GIC_EndOfInterrupt(vector);
}
static void mbox_remote_cb(struct MBOX_CMD_DAT *msg, void *args)
{
    uint32_t cpu_id;
    struct MBOX_CMD_DAT rx_msg = *msg;
    cpu_id = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    // Process the received 32-bit Command data and a 32-bit Data
    printf("mbox remote: receive cpu-%ld cmd=0x%lx data=0x%lx\n", cpu_id, rx_msg.CMD, rx_msg.DATA);
}
#endif
#ifdef PRIMARY_CPU
// Master side channel registration
static struct MBOX_CLIENT mbox_client2_m = { "mbox-cl2m", MBOX0_CH2_B2A_IRQn,
mbox_master_cb, (void *)MBOX_CH_2 };
static void mbox_master_test(void)
{
    struct MBOX_CLIENT *mbox_cl2m;
    struct MBOX_CMD_DAT tx_msg;
    uint32_t cpu_id;
    int ret = 0;
    cpu_id = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    mbox_cl2m = &mbox_client2_m;
    tx_msg.CMD = cpu_id & 0xFU;
    tx_msg.DATA = 0x12345678;
    /* Master core uses MBOX_A2B and remote core uses MBOX_B2A */
    HAL_MBOX_Init(pMBox, MBOX_A2B);
    ret = HAL_MBOX_RegisterClient(pMBox, MBOX_CH_2, mbox_cl2m);
    if (ret) {
        printf("mbox_cl2m register failed, ret=%d\n", ret);
    }
    HAL_IRQ_HANDLER_SetIRQHandler(MBOX0_CH2_B2A_IRQn, mbox_master_isr, NULL);
    HAL_GIC_Enable(MBOX0_CH2_B2A_IRQn);
    HAL_DelayMs(4000);
    printf("mbox master: send cmd=0x%lx data=0x%lx\n", tx_msg.CMD, tx_msg.DATA);
    // Send data, 32-bit Command data and a 32-bit Data
    HAL_MBOX_SendMsg(pMBox, MBOX_CH_2, &tx_msg);
}
#endif
#ifdef CPU2
// Remote side channel registration
static struct MBOX_CLIENT mbox_client2_r = { "mbox-cl2r", MBOX0_CH2_A2B_IRQn,
mbox_remote_cb, (void *)MBOX_CH_2 };
static void mbox_remote_test(void)
{
    struct MBOX_CLIENT *mbox_cl2r;
    struct MBOX_CMD_DAT tx_msg;
    uint32_t cpu_id;
    int ret = 0;
    cpu_id = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    mbox_cl2r = &mbox_client2_r;
    tx_msg.CMD = cpu_id & 0xFU;
    tx_msg.DATA = 0x98765432;
    /* Master core uses MBOX_A2B and remote core uses MBOX_B2A */
    HAL_MBOX_Init(pMBox, MBOX_B2A);
    ret = HAL_MBOX_RegisterClient(pMBox, MBOX_CH_2, mbox_cl2r);
    if (ret) {
        printf("mbox_cl2r register failed, ret=%d\n", ret);
    }
    HAL_IRQ_HANDLER_SetIRQHandler(MBOX0_CH2_A2B_IRQn, mbox_remote_isr, NULL);
    HAL_GIC_Enable(MBOX0_CH2_A2B_IRQn);
    HAL_DelayMs(2000);
    printf("mbox remote: send cmd=0x%lx data=0x%lx\n", tx_msg.CMD, tx_msg.DATA);
    // Send data, 32-bit Command data and a 32-bit Data
    HAL_MBOX_SendMsg(pMBox, MBOX_CH_2, &tx_msg);
}
#endif
```

#### 6.1.2 ソフトウェア割り込みのトリガー {#612-software-interrupt-triggering}

保留中のトリガーをアクティブに送信することにより、共有ペリフェラル割り込みで予約されている IRQ である GIC SPI 割り込みを使用します。

```text
static void soft_isr(int vector, void *param)
{
    printf("soft_isr, vector = %d\n", vector);
    HAL_GIC_EndOfInterrupt(vector);
}
static void softirq_test(void)
{
    HAL_IRQ_HANDLER_SetIRQHandler(RSVD0_IRQn, soft_isr, NULL);
    HAL_GIC_Enable(RSVD0_IRQn);
    // Trigger the software interrupt
    HAL_GIC_SetPending(RSVD0_IRQn);
}
```

#### 6.1.3 SGI のトリガー {#613-sgi-triggering}

GIC SGI の使用、つまりソフトウェア割り込みトリガー。 Linux SMP は 8 つの非セキュア SGI 割り込み番号を占有し、他の 8 つのセキュア SGI 割り込み番号には特別なアプリケーションが必要です。したがって、複数のスレーブ コア間の同期には、SGI トリガーの方法が一般的に使用されます。

```text
#define IPI_CPU0               0x01
#define IPI_CPU1               0x02
#define IPI_CPU2               0x04
#define IPI_CPU3               0x08
#define IPI_TO_TARGETLIST      0
#define IPI_TO_ALL_EXCEPT_SELF 1
static void ipi_sgi_isr(int vector, void *param)
{
    uint32_t cpu_id;
    cpu_id = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    if (cpu_id == 2) {
        HAL_DelayMs(1000);
    } else if (cpu_id == 3) {
        HAL_DelayMs(2000);
    }
    printf("ipi sgi: cpu_id=%ld vector = %d\n", cpu_id, vector);
    HAL_GIC_EndOfInterrupt(vector);
}
static void ipi_sgi_test(void)
{
    uint32_t cpu_id;
    cpu_id = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    HAL_IRQ_HANDLER_SetIRQHandler(IPI_SGI7, ipi_sgi_isr, NULL);
    HAL_GIC_Enable(IPI_SGI7);
    if (cpu_id == 1) {
        printf("ipi sgi: cpu_id=%ld test start\n", cpu_id);
        HAL_DelayMs(2000);
        // Trigger CPU0 SGI7 interrupt
        HAL_GIC_SendSGI(IPI_SGI7, 0, IPI_TO_ALL_EXCEPT_SELF);
        HAL_DelayMs(4000);
        HAL_GIC_SendSGI(IPI_SGI7, IPI_CPU3, IPI_TO_TARGETLIST);
        HAL_DelayMs(4000);
        HAL_GIC_SendSGI(IPI_SGI7, IPI_CPU3 | IPI_CPU2, IPI_TO_TARGETLIST);
        HAL_DelayMs(4000);
        HAL_GIC_SendSGI(IPI_SGI7, IPI_CPU3 | IPI_CPU2 | IPI_CPU0, IPI_TO_TARGETLIST);
    }
}
```

### 6.2 低レベルインターフェースソリューション {#62-low-level-interface-solution}

Rockchip マルチコア ヘテロジニアス システムは、オープンなコア間割り込み + 共有メモリの基盤となるドライバー インターフェイスを顧客に提供します。すでにマルチコアの異種システムを使用しているお客様は、対応する基盤となるドライバー インターフェイスを直接置き換えて、プラットフォームの移植作業を完了できます。

RK AMP は現在、メールボックスやソフトウェア割り込みなどのコア間割り込みトリガー方式をサポートしていますが、Linux は共有メモリの非キャッシュのみをサポートしており、残りはデフォルトでキャッシュ可能をサポートしています。

Linux でのメールボックス割り込みメソッドについては、次のパスにあるコードを参照してください: drivers/rpmsg/rockchip_rpmsg_mbox.c

Linux でのソフトウェア割り込み方法については、次のパスにあるコードを参照してください: drivers/rpmsg/rockchip_rpmsg_softirq.c

ベアメタルの RPMsg-Lite については、次のパスにあるコードを参照してください: hal/middleware/rpmsg-lite/lib/rpmsg_lite/porting/platform/RKXX/rpmsg_platform.c

RTOS での RPMsg-Lite については、次のパスにあるコードを参照してください: rtos/rockchip/common/drivers/rpmsg-lite/lib/rpmsg_lite/porting/platform/RKXX/rpmsg_platform.c

### 6.3 RPMsg プロトコル ソリューション {#63-rpmsg-protocol-solution}

#### 6.3.1 標準フレームワーク {#631-standard-framework}

Rockchip は、RPMsg に適応する Linux カーネル、RTOS、および RPMsg-Lite に適応するベアメタルを備えた、マルチコア異種システムにおける RPMsg プロトコルの標準フレームワーク ソリューションを提供します。これは、AMP システムのコア間の通信に使用される標準バイナリ インターフェイスを定義します。

RPMsg は、VirtIO 上に実装されたメッセージング メカニズムです。これは、仮想ネットワーク カード、仮想ディスクなどと同様の、仮想化 IO を実装するための一般的なアーキテクチャであり、すべてこのテクノロジを使用します。 VirtIO では、共有メモリを介したデータ送受信を実装する VirtIO-Ring に基づいており、vring は単方向です。 1 つの vring はリモート コアにデータを送信するためにのみ使用され、もう 1 つの vring はリモート コアからデータを受信するために使用されます。

したがって、フレームワーク全体の観点から見ると、RPMsg は、マスター コアとリモート コアの間のコア間割り込みと、共有メモリの 3 つのセグメント (vring0、vring1、および vdev バッファ) で構成されます。

![オリジナルRockchipAMPイラスト: 6.3.1 標準フレームワーク — 76](/docs/rockchip-amp/assets/en-p076-fig01.webp)

#### 6.3.2 通信プロセス {#632-communication-process}

RPMsg では、マスター コアとリモート コアは割り込みと共有メモリを通じて通信し、マスター コアがメモリ管理を担当します。通信方向ごとに USED と AVAIL の 2 つのバッファがあり、RPMsg メッセージ フォーマットに応じてセグメントに分割でき、これらのメモリ ブロックをリンクしてリングを形成できます。

![オリジナルRockchipAMPイラスト: 6.3.2 通信プロセス — 77](/docs/rockchip-amp/assets/en-p077-fig01.webp)

したがって、マスター コアとリモート コアが通信するときは次のようになります。

1. マスター コアは送信時に vring0(USED) からバッファを取得し、RPMsg プロトコルに従ってメッセージを埋めます。

2. 処理されたメモリ バッファは vring1(AVAIL) にリンクされます。

3. 処理すべきデータがあることをリモート コアに通知するために、割り込みがトリガーされます。

![オリジナルRockchipAMPイラスト: 6.3.2 通信プロセス — 77](/docs/rockchip-amp/assets/en-p077-fig02.webp)

同様に、リモート コアがマスター コアと通信する必要がある場合は、次のようになります。

1. リモート コアはキューに従って vring1(AVAIL) からバッファを取得し、RPMsg プロトコルに従ってメッセージを埋めます。

2. 処理されたメモリ バッファは vring0(USED) にリンクされます。

3. 処理すべきデータがあることをマスター コアに通知するために、割り込みがトリガーされます。

![オリジナルRockchipAMPイラスト: 6.3.2 通信プロセス — 78](/docs/rockchip-amp/assets/en-p078-fig01.webp)

メッセージの転送が完了すると、使用されていたバッファが解放され、次のデータの送信を待ちます。リモート コアが送信する場合、プロセスはマスター コアの送信プロセスの逆になります。通信中の共有データは vdev バッファに置かれます。

RPMsg が一度に送信できる最大データ長はペイロード長によって異なります。SDK のデフォルトでは 512 バイトです。 RPMsg も 16 バイトのデータヘッダを持っているため、一度に転送できる最大データ量は 496 バイトです。詳細はdrivers/rpmsg/virtio_rpmsg_bus.cをご参照ください。

![オリジナルRockchipAMPイラスト: 6.3.2 通信プロセス — 78](/docs/rockchip-amp/assets/en-p078-fig02.webp)

#### 6.3.3 RPMsg の適応 {#633-rpmsg-adaptation}

##### 6.3.3.1 Linux カーネル RPMsg の適応 {#6331-linux-kernel-rpmsg-adaptation}

Linux Kernel RPMsg の主なコード構造は次のとおりです。

![オリジナルRockchipAMPイラスト:6.3.3.1 LinuxカーネルRPMsg適応 — 79](/docs/rockchip-amp/assets/en-p079-fig01.webp)

kernel/drivers/rpmsg/rockchip_rpmsg_mbox.c はプラットフォーム バスに登録されているドライバーであり、デバイスを VirtIO バスに登録しています。これは、メールボックスのコア間割り込みと共有メモリの基盤となるドライバー インターフェイスに基づいて物理層を実装します。

kernel/drivers/rpmsg/rockchip_rpmsg_softirq.c はプラットフォーム バスに登録されているドライバーでもあり、デバイスを VirtIO バスにも登録します。これは、softirq コア間割り込みと共有メモリの基盤となるドライバー インターフェイスに基づいて物理層を実装します。

kernel/drivers/rpmsg/virtio_rpmsg_bus.c は VirtIO バスに登録されているドライバーで、デバイスを RPMsg バスに登録します。 VirtIO および Virtqueue は、一般的な RPMsg プロトコル用に選択された MAC 層 (MAC 層) です。

kernel/drivers/rpmsg/rpmsg_core.c は RPMsg バスを作成し、トランスポート層 (Transport Layer) インターフェイスを提供します。

kernel/drivers/rpmsg/rockchip_rpmsg_test.c は、コア間通信チャネルの作成とデータの送受信の簡単な例を示しています。

RPMsg TTY のサポート

Linux カーネルは、RPMsg を TTY デバイスとしてマウントすることもサポートしています。原理とソフトウェア構造は前述の Linux と一致しています。 Linux 側の RPMsg は通常、マスターとして機能します。 Remoteで接続する場合はエンドポイントを作成する必要があります。チャネルでは複数のエンドポイントを作成でき、サーバー名 (サービス名) によって送信されるサーバー名 (サービス名) を介してさまざまなエンドポイントが作成されます。つまり、Linux (Master) 上のローカルサーバー名 (ローカルサービス名) と、リモート Remote が送信するサーバー名が一致すると、チャネル (channel) の両端に相互に通信できる 2 台の端末が作成されます。

kernel/drivers/rpmsg/rockchip_rpmsg_test.c に示すように:

```text
static struct rpmsg_device_id rockchip_rpmsg_test_id_table[] = {
    { .name = "rpmsg-ap3-ch0" },
    { .name = "rpmsg-mcu0-test" },
    { .name = "rpmsg-perf-bw-test" },
    { .name = "rpmsg-perf-pingpong-bw-test" },
    { .name = "rpmsg-latency-test" },
    { /* sentinel */ },
};
```

kernel/drivers/rpmsg/rockchip_rpmsg_test.cには上記のサーバー名（サービス名）が宣言されており、リモートエンドがリンクされた後、対応するサーバー名を送信することでリンクを作成できます。名前が一致すると、プローブ関数が呼び出されます。

RPMsg TTYの原則も同じです。設定を有効にした後、Remote end はマッチングサーバー名を送信します。また、Linux RPMsg はマッチングネームを受信した後にプローブ関数を呼び出し、同時に TTY デバイスとして RPMsg を登録します。登録が成功すると、/dev/ttyRPMSG ノードが発見できます。

TTY の作成例は次のとおりです。

リモートエンドがターミナルを作成した後、rpmsg_ns_announceを使用して「rpmsg-tty」サーバー名を送信します。

```text
ept = rpmsg_lite_create_ept(instance, RPMSG_HAL_REMOTE_TEST3_EPT, remote_ept_cb, info);
rpmsg_ns_announce(instance, ept, "rpmsg-tty", RL_NS_CREATE);
```

kernel/drivers/tty/rpmsg_tty.c

```text
static struct rpmsg_device_id rpmsg_driver_tty_id_table[] = {
    { .name = "rpmsg-tty" },
    { },
};
```

##### 6.3.3.2 RPMsg-Lite の適応 {#6332-rpmsg-lite-adaptation}

RPMsg-Lite は、Linux RPMsg に似た構造を持つサードパーティのオープンソース ソリューションです。

RPMsg-Lite の主なコード構造は次のとおりです。

![オリジナルRockchipAMPイラスト:6.3.3.2 RPMsg-Lite適応 — 81](/docs/rockchip-amp/assets/en-p081-fig01.webp)

RPMsg-Lite の実装は 3 つのコンポーネントに分割でき、そのうち 2 つはオプションです。コアコンポーネントはrpmsg_lite.cにあります。 2 つのオプションのコンポーネントは、受信ブロッキング API (rpmsg_queue.c) と、エンドポイント ノードの作成と宣言に使用されるネーム サービス エンドポイント (rpmsg_ns.c) を実装するために使用されます。

実際のメモリ アクセスは virtqueue.c に実装されており、主に vring や virtqueue などの共有メモリの使用を管理するために使用されるデータ構造を定義します。

移植部分は、環境とプラットフォームの 2 つの層で構成されます。 rpmsg_env_bm.cはベアメタル環境、rpmsg_env_rt_thread.cはRT-Thread環境というように環境ごとに分けて実装します。もちろん、開発者はコードのこの部分を参照して、指定された RTOS のサポートを実装することもできます。プラットフォームは、主に割り込み構成とトリガーのために rpmsg_platform.c に実装されています。上で紹介したように、この段階ではさまざまな割り込み (メールボックスまたはソフト割り込み) を使用できます。キャッシュまたは共有メモリのアドレス オフセットがある場合は、プラットフォームで特定の操作を実行する必要もあります。 RPMsg-Lite は以下を参照できます。

![オリジナルRockchipAMPイラスト:6.3.3.2 RPMsg-Lite適応 — 82](/docs/rockchip-amp/assets/en-p082-fig01.webp)

##### 6.3.3.3 MCU RPMsg-Lite の適応 {#6333-mcu-rpmsg-lite-adaptation}

MCUsは、RPMsg-Liteも利用しています。MCUsのメモリマッピングのために、共有メモリのアドレスを変更したい場合は、ubootとrpmsg_platform.cを再構成する必要があります。現在、RPMsgの共有メモリはunCacheのすべてであるため、メモリデータの一貫性を確保するためにCacheをリフレッシュする必要はありません。MCUのプラットフォームでは、通常、それは単にUbootの共有メモリにのみ注意が必要です。

MCU の RAM の開始アドレスは ITS 構成によって渡され、実際の物理アドレスからのオフセットがあります。したがって、MCU から見える共有メモリ アドレスと実際の物理アドレスにもオフセットがあります。後続の操作を容易にするために、共有メモリ アドレスを MCU の後に配置することをお勧めします。

たとえば、RK3562 をとって、登録の説明は TRM のドキュメントを参照することができます。 現在のSDK共有アドレス構成は0x07C00000で、0x500000のサイズです。 アドレスの開始アドレスは、ITSからUbootに渡され、0x7b00000として設定されます。 したがって、ファイルu-boot/arch/arm/mach- rockchip/rk3562/rk3562.c:

```text
int fit_standalone_release(char *id, uintptr_t entry_point)
{
    /* bus m0 configuration: */
    /* open hclk_dcache / hclk_icache / clk_bus m0 rtc / fclk_bus_m0_core */
    writel(0x03180000, TOP_CRU_BASE + TOP_CRU_GATE_CON23);
    /* open bus m0 sclk / bus m0 hclk / bus m0 dclk */
    writel(0x00070000, TOP_CRU_BASE + TOP_CRU_CM0_GATEMASK);
    /* * mcu_cache_peripheral_addr * The uncache area ranges from 0x7c00000 to 0xffb400000 * and contains rpmsg shared memory */
    /* Here, 0x07c00000 to 0xffb40000 are all set to uncache to ensure shared memory is in uncache */
    writel(0x07c00000, SYS_GRF_BASE + SYS_GRF_SOC_CON5);
    writel(0xffb40000, SYS_GRF_BASE + SYS_GRF_SOC_CON6);
    /* Configure the starting address of MCU RAM */
    sip_smc_mcu_config(ROCKCHIP_SIP_CONFIG_BUSMCU_0_ID,
               ROCKCHIP_SIP_CONFIG_MCU_CODE_START_ADDR,
               0xffff0000 | (entry_point >> 16));
    /* release dcache / icache / bus m0 jtag / bus m0 */
    writel(0x03280000, TOP_CRU_BASE + TOP_CRU_SOFTRST_CON23);
    /* release pmu m0 jtag / pmu m0 */
    /* writel(0x00050000, PMU1_CRU_BASE + PMU1_CRU_SOFTRST_CON02); */
    return 0;
}
```

MCU のアンプ内:

```text
/* * Copyright (C) 2023 Rockchip Electronics Co., Ltd * * SPDX-License-Identifier: GPL-2.0 */
/dts-v1/;
/ {
    description = "Rockchip AMP FIT Image";
    #address-cells = <1>;
    images {
        mcu {
            description  = "mcu";
            data         = /incbin/("./mcu.bin");
            type         = "standalone";    // must be "standalone"
            compression  = "none";
            arch         = "arm";        // "arm64" or "arm", the same as U-Boot state
            load         = <0x07b00000>; //MCU RAM starting address
            udelay       = <1000000>;
            hash {
                algo = "sha256";
            };
        };
    };
    configurations {
        default = "conf";
        conf {
            description = "Rockchip AMP images";
            rollback-index = <0x0>;
            loadables = "mcu";
            signature {
                algo = "sha256,rsa2048";
                padding = "pss";
                key-name-hint = "dev";
                sign-images = "loadables";
            };
        };
    };
};
```

gcc_bus_m0.ld の設定では、共有メモリアドレスがオフセットアドレスであることが確認できます。

```text
/* SPDX-License-Identifier: BSD-3-Clause */
/* * Copyright (c) 2023 Rockchip Electronics Co., Ltd. */
MEMORY
{
    # RAM starting address, actual physical address 0x07b00000
    RAM(rxw) : ORIGIN = 0x00000000, LENGTH = 0x100000
    # RPMsg shared memory address, actual physical address 0x07c00000
    LINUX_RPMSG (rxw) : ORIGIN = 0x00100000, LENGTH = 0x00500000
}
```

同時に、マスターはメモリ管理を担当し、MCU はリモートエンドとして機能します。 vringから取得したバッファアドレスが実際の物理アドレスとなるため、送受信時にはオフセット処理が必要です。 rpmsg_platform.cを参照してください。

```text
#ifdef HAL_MCU_CORE
/* MCU offset address */
#ifdef HAL_CACHE_DECODED_ADDR_BASE
#define RL_PHY_MCU_OFFSET HAL_CACHE_DECODED_ADDR_BASE
#else
#define RL_PHY_MCU_OFFSET (0U)
#endif
#endif
/** * platform_patova * * Dummy implementation * */
void *platform_patova(uint32_t addr)
{
#ifdef HAL_MCU_CORE
    addr -= RL_PHY_MCU_OFFSET;
#endif
    return ((void *)(char *)addr);
}
```

### 6.4 RPMsg コンパイル設定 {#64-rpmsg-compilation-configuration}

#### 6.4.1 カーネル + RT スレッド {#641-kernel--rt-thread}

カーネル構成:

```text
## Chapter-6 Enable MailBox support
CONFIG_MAILBOX=y
CONFIG_ROCKCHIP_MBOX=y
## Chapter-6 MailBox interrupt triggering
CONFIG_RPMSG_ROCKCHIP_MBOX=y
CONFIG_RPMSG_VIRTIO=y
```

TTY サポートを有効にします。

```text
CONFIG_RPMSG_TTY=y
```

RT スレッド構成: scons --menuconfig を実行します。

```text
## Chapter-6 Enable RPMsg-Lite support
CONFIG_RT_USING_RPMSG_LITE=y
## Chapter-6 Enable Linux+RTT RPMsg
CONFIG_RT_USING_LINUX_RPMSG=y
```

#### 6.4.2 カーネル + HAL {#642-kernel--hal}

カーネル構成:

```text
## Chapter-6 Enable MailBox support
CONFIG_MAILBOX=y
CONFIG_ROCKCHIP_MBOX=y
## Chapter-6 MailBox interrupt trigger
CONFIG_RPMSG_ROCKCHIP_MBOX=y
CONFIG_RPMSG_VIRTIO=y
```

HAL 構成: HAL はデフォルトで RPMSG サポートを有効にします。HAL を使用してテスト デモをアクティブにする方法の詳細については、「RPMsg テスト例」セクションを参照してください。

```text
// Enable in test_demo.c
#define RPMSG_LINUX_TEST
```

#### 6.4.3 RT スレッド + HAL {#643-rt-thread--hal}

RT スレッド構成: scons --menuconfig を実行します。

```text
## Chapter-6 Enable RPMsg-Lite support
CONFIG_RT_USING_RPMSG_LITE=y
```

### 6.5 RPMsg テストの例 {#65-rpmsg-testing-example}

#### 6.5.1 カーネル + RT スレッド {#651-kernel--rt-thread}

カーネル RPMSG プロセッサ間通信フレームワーク。VirtIO アプローチを使用した基礎的な適応が行われます。主なコードパスは次のとおりです。

```text
kernel/drivers/rpmsg/rpmsg_core.c
kernel/drivers/rpmsg/virtio_rpmsg_bus.c
kernel/drivers/rpmsg/rockchip_rpmsg_softirq.c
kernel/include/linux/rpmsg/rockchip_rpmsg.h
```

##### 6.5.1.1 共有メモリ {#6511-shared-memory}

SDK が提供するデモを例として、RPMSG に 5M の共有メモリを割り当てます。ここで、4M は VRING BUFFER 用、1M は VDEV BUFFER 用です。

カーネルの現在の rpmsg コードは、デフォルトでメモリをキャッシュ不可として共有するように構成されているため、デフォルトでは両端がキャッシュ不可に設定されます。

カーネル パス: SDK/kernel/arch/arm64/boot/dts/rockchip/rkxxxx-amp.dtsi

```text
reserved-memory {
    #address-cells = <2>;
    #size-cells = <2>;
    ranges;
    /* remote amp core address */
    amp_reserved: amp@2e00000 {
        reg = <0x0 0x2e00000 0x0 0x1200000>;
        no-map;
    };
    rpmsg_reserved: rpmsg@7c00000 {
        reg = <0x0 0x07c00000 0x0 0x400000>;
        no-map;
    };
    rpmsg_dma_reserved: rpmsg-dma@8000000 {
        compatible = "shared-dma-pool";
        reg = <0x0 0x08000000 0x0 0x100000>;
        no-map;
    };
};
```

RTT パス: SDK/rtos/bsp/rockchip/rk3308-32/board/common/board_base.c

```text
1.MMU is mapped as unCache
    {LINUX_SHMEM_BASE, LINUX_SHMEM_BASE + LINUX_SHMEM_SIZE - 1, LINUX_SHMEM_BASE,
UNCACHED_MEM},
```

rpmsg のデータ転送速度の要件がある場合は、共有メモリをキャッシュ可能として構成できます。たとえば、rk3576 のすべての CPU が 1416 MHz に固定され、DDR 周波数が 2112 MHz である条件下で、共有メモリがキャッシュ不可に設定されている場合、カーネル側の送信から rtt 側の受信までの測定帯域幅は 77 MB/s です。共有メモリがキャッシュ可能として構成されている場合、測定された帯域幅は 1880 MB/s です。

両端で一貫したキャッシュ属性を優先します。 Linux がキャッシュ可能なメモリを使用し、RTT がキャッシュ不可能なメモリを使用する場合、Linux は、書き込まれたデータを RTT が消費する前にクリーンアップする必要があります。 Linux は、RTT で書き込まれたデータを読み取る前に、古いキャッシュ ラインを無効にする必要があります。これらの操作をバッファーの所有権と実際の SDK 実装に合わせて調整します。

共有メモリをキャッシュ可能として構成する場合は、rpmsg ドライバー フレームワーク コードを変更する必要があります。

カーネル パス: SDK/kernel/drivers/rpmsg/virtio_rpmsg_bus.c

dma_alloc_coherentをioremap_cacheに置き換えます。それらの中で、addrはrpmsg_dma_reservedのアドレスです。

```text
--- a/drivers/rpmsg/virtio_rpmsg_bus.c
+++ b/drivers/rpmsg/virtio_rpmsg_bus.c
@@ -913,9 +913,7 @@ static int rpmsg_probe(struct virtio_device *vdev)
        total_buf_space = vrp->num_bufs * vrp->buf_size;
        /* allocate coherent memory for the buffers */
-       bufs_va = dma_alloc_coherent(vdev->dev.parent,
-                                    total_buf_space, &vrp->bufs_dma,
-                                    GFP_KERNEL);
+       bufs_va = ioremap_cache(addr, total_buf_space);
```

RTT パス: SDK/rtos/bsp/rockchip/rkxxxx/board/common/board_base.c

```text
struct mem_desc platform_mem_desc[] =
{
#if (defined(LINUX_RPMSG_VRING_BASE) && defined(LINUX_RPMSG_BUFF_BASE))
    {LINUX_RPMSG_VRING_BASE, LINUX_RPMSG_VRING_BASE + LINUX_RPMSG_VRING_SIZE,
LINUX_RPMSG_VRING_BASE, NORMAL_NOCACHE_MEM},
    {LINUX_RPMSG_BUFF_BASE, LINUX_RPMSG_BUFF_BASE + LINUX_RPMSG_BUFF_SIZE,
LINUX_RPMSG_BUFF_BASE, NORMAL_MEM},
#endif
}
```

rpmsg 共有メモリは vring 領域と buff_pool 領域に分かれています。 buff_pool領域には実際のデータパケットが格納され、vring領域には管理用のデータパケットのアドレスが格納されます。データアクセスは主にbuff_pool領域で発生します。ここでは、buff_pool 領域のみがキャッシュ可能に設定されています。このコードでは、LINUX_RPMSG_VRING_BASE はデバイス ツリー ノードのアドレス rpmsg_reserved、つまり vring 領域に対応し、LINUX_RPMSG_BUFF_BASE はアドレス rpmsg_dma_reserved、つまり buff_pool 領域に対応します。

##### 6.5.1.2 テストデモ {#6512-testing-demo}

###### 6.5.1.2.1 カーネルのデモ {#65121-kernel-demo}

カーネル/arch/arm64/configs/xxxx_defconfig で Kernel プロジェクト内の設定ファイルを変更します。

```text
CONFIG_RPMSG_ROCKCHIP_TEST
```

または、menuconfig インターフェイスを通じて設定します。

```text
## Chapter-6 Open the configuration interface
make ARCH=arm64 rkxxxx_linux_defconfig
make ARCH=arm64 menuconfig
    # Enable the following macro switch
    CONFIG_RPMSG_ROCKCHIP_TEST
## Chapter-6 Save the configuration
make ARCH=arm64 savedefconfig
cp defconfig arch/arm64/configs/rkxxxx_linux_defconfig
```

カーネル デモ パス: kernel/drivers/rpmsg/rockchip_rpmsg_test.c

```text
1. Main process of the demo
static struct rpmsg_driver rockchip_rpmsg_test = {
    .drv.name   = KBUILD_MODNAME,
    .drv.owner  = THIS_MODULE,
    .id_table   = rockchip_rpmsg_test_id_table,
    .probe      = rockchip_rpmsg_test_probe,
    .callback   = rockchip_rpmsg_test_cb,
    .remove     = rockchip_rpmsg_test_remove,
};
2. rockchip_rpmsg_test_id_table
/* Wait for remote core announce a new ept name from the master core, and if it matches the name in the following list, enter the probe function */
static struct rpmsg_device_id rockchip_rpmsg_test_id_table[] = {
    { .name = "rpmsg-ap3-ch0" },
    { .name = "rpmsg-mcu0-test" },
    { /* sentinel */ },
};
3. rockchip_rpmsg_test_probe
static int rockchip_rpmsg_test_probe(struct rpmsg_device *rp)
{
    int ret, size;
    uint32_t master_ept_id, remote_ept_id;
    struct instance_data *idata;
    master_ept_id = rp->src;
    remote_ept_id = rp->dst;
    dev_info(&rp->dev, "new channel: 0x%x -> 0x%x!\n", master_ept_id,
             remote_ept_id);
    /* probe send a message to the remote to let it know the master ept id */
    ret = rpmsg_send(rp->ept, LINUX_TEST_MSG_1, strlen(LINUX_TEST_MSG_1));
    if (ret) {
        dev_err(&rp->dev, "rpmsg_send failed: %d\n", ret);
        return ret;
    }
    /* Run the test */
    ret = rpmsg_sendto(rp->ept, LINUX_TEST_MSG_2, strlen(LINUX_TEST_MSG_2),
                       remote_ept_id);
    if (ret) {
        dev_err(&rp->dev, "rpmsg_send failed: %d\n", ret);
        return ret;
    }
    return 0;
}
4. rockchip_rpmsg_test_cb
static int rockchip_rpmsg_test_cb(struct rpmsg_device *rp, void *payload,
                                  int payload_len, void *priv, u32 src)
{
    int ret, size;
    uint32_t remote_ept_id;
    struct instance_data *idata = dev_get_drvdata(&rp->dev);
    /* After the master sends a message to the remote, the remote will also send a message back */
    remote_ept_id = src;
    dev_info(&rp->dev, "rx msg %s rx_count %d(remote_ept_id: 0x%x)\n",
            (char *)payload, ++idata->rx_count, remote_ept_id);
    /* Test to stop after receiving and sending 10000 messages */
    if (idata->rx_count >= MSG_LIMIT) {
        dev_info(&rp->dev, "Rockchip rpmsg test exit!\n");
        return 0;
    }
    /* After receiving data, send another message to the remote */
    ret = rpmsg_sendto(rp->ept, LINUX_TEST_MSG_2, strlen(LINUX_TEST_MSG_2),
                       remote_ept_id);
    if (ret)
        dev_err(&rp->dev, "rpmsg_send failed: %d\n", ret);
        return ret;
    }
```

インターフェイス機能の詳細な説明は次のとおりです。

| 機能 | 説明 |
| --- | --- |
| rpmsg_send() | リモートプロセッサにメッセージを送信する |
| rpmsg_sendto() | 指定されたリモート EPT ID を使用してリモート プロセッサにメッセージを送信します。 |

src はローカルエンドポイントを識別します。 dst はリモート エンドポイントを識別します。マスターの場合、src はマスター エンドポイント、dst はリモート エンドポイントです。リモートの場合は役割が逆になります。

###### 6.5.1.2.2 RTT デモ {#65122-rtt-demo}

設定メニューの設定: scons --menuconfig

```text
CONFIG_RT_USING_RPMSG_LITE=y
CONFIG_RT_USING_LINUX_RPMSG=y
CONFIG_RT_USING_COMMON_TEST_LINUX_RPMSG_LITE=y
```

RTT デモ パス: rtos/bsp/rockchip/common/tests/rpmsg_test.c

```text
static void rpmsg_linux_test(void)
{
    int j;
    uint32_t master_id, remote_id;
    struct rpmsg_info_t *info;
    struct rpmsg_block_t *block;
    rpmsg_queue_handle remote_queue;
    char *rx_msg = (char *)rt_malloc(RL_BUFFER_PAYLOAD_SIZE);
    uint32_t master_ept_id;
    uint32_t ept_flags;
    void *ns_cb_data;
    rpmsg_share_mem_check();
    master_id = MASTER_ID;
    remote_id = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    rt_kprintf("rpmsg remote: remote core cpu_id-%ld\n", remote_id);
    rt_kprintf("rpmsg remote: shmem_base-0x%lx shmem_end-%lx\n",
    RPMSG_LINUX_MEM_BASE, RPMSG_LINUX_MEM_END);
    info = malloc(sizeof(struct rpmsg_info_t));
    if (info == NULL) {
        rt_kprintf("info malloc error!\n");
        while (1) {
            ;
        }
    }
    info->private = malloc(sizeof(struct rpmsg_block_t));
    if (info->private == NULL) {
        rt_kprintf("info malloc error!\n");
        while (1) {
            ;
        }
    }
    /* Initialize rpmsg endpoint */
    info->instance = rpmsg_lite_remote_init((void *)RPMSG_LINUX_MEM_BASE,
    RL_PLATFORM_SET_LINK_ID(master_id, remote_id), RL_NO_FLAGS);
    rpmsg_lite_wait_for_link_up(info->instance);
    rt_kprintf("rpmsg remote: link up! link_id-0x%lx\n",
               info->instance->link_id);
    rpmsg_ns_bind(info->instance, rpmsg_ns_cb, &ns_cb_data);
    remote_queue  = rpmsg_queue_create(info->instance);
    info->ept = rpmsg_lite_create_ept(info->instance,
    RPMSG_RTT_REMOTE_TEST3_EPT_ID, rpmsg_queue_rx_cb, remote_queue);
    /* The remote core announce a new ept name corresponding to the master end */
    ept_flags = RL_NS_CREATE;
    rpmsg_ns_announce(info->instance, info->ept,
    RPMSG_RTT_REMOTE_TEST_EPT3_NAME, ept_flags);
    /****************** rpmsg test run **************/
    for (j = 0; j < 100; j++)
    {
        rpmsg_queue_recv(info->instance, remote_queue,
                         (uint32_t *)&master_ept_id, rx_msg,
                         RL_BUFFER_PAYLOAD_SIZE, RL_NULL, RL_BLOCK);
    //    rpmsg_queue_recv_nocopy(remote_rpmsg, remote_queue, (uint32_t *)&src,
                                  (char **)&rx_msg, RL_NULL, RL_BLOCK);
        rt_kprintf("rpmsg remote: master_ept_id-0x%lx rx_msg: %s\n",
                   master_ept_id, rx_msg);
        rpmsg_lite_send(info->instance, info->ept, master_ept_id,
        RPMSG_RTT_TEST_MSG, strlen(RPMSG_RTT_TEST_MSG), RL_BLOCK);
    }
}
```

インターフェース機能の詳細な説明:

| 機能 | 説明 |
| --- | --- |
| rpmsg_lite_remote_init() | RPMsg-lite リモート エンドを初期化します。 |
| rpmsg_queue_create() | RPMsg-lite でキューを作成します。 |
| rpmsg_lite_create_ept() | エンドポイントを作成します。 |
| rpmsg_queue_recv() | 受信したデータは自動的にバッファ領域にコピーされます。 |
| rpmsg_ns_bind() | 名称サービス ept に結合します。 (ept id 0x35 は、新しいチャンネルの名前を渡すための名前サービスのために特別です)。 |
| rpmsg_ns_announce() | リモートの新しいept名を発表します。 |
| rpmsg_lite_send() | メッセージを送信します。 |

###### 6.5.1.2.3 成功したテストのログ {#65123-successful-test-log}

Linux マスター コア RPMSG は正常にマウントされ、次の出力が表示されます。

```text
[    1.105178] rockchip-rpmsg 7c00000.rpmsg: Rockchip RPMSG platform probe.
[    1.105228] rockchip-rpmsg 7c00000.rpmsg: assigned reserved memory node rpmsg_dma@8000000
[    1.105239] rockchip-rpmsg 7c00000.rpmsg: rpdev vdev0: vring0 0x7c00000, vring1 0x7c08000
[    1.105720] virtio_rpmsg_bus virtio0: RPMSG host is online
```

リモート コアがネーム サービスのアナウンスを開始すると、Linux マスター コアは次の出力を確認できます。

```text
[    1.105808] virtio_rpmsg_bus virtio0: creating channel rpmsg-ap3-ch0 addr 0xc3
[    1.105980] rockchip_rpmsg_test virtio0.rpmsg-ap3-ch0.-1.195: RPMSG master: new channel:
0x400 -> 0xc3!
```

ここで、rpmsg-ap3-ch0 は EPT 名、0x400 はマスター EPT ID、0xc3 はリモート EPT ID です。

RT-Thread テストの結果には、次のブート ログ情報が表示されます。

```text
[(3)0.101.712] rpmsg remote: remote core cpu_id-3
[(3)0.101.890] rpmsg remote: shmem_base-0x7c00000 shmem_end-8100000
[(3)0.506.840] rpmsg remote: link up! link_id-0x3
```

RPMSG FLAG の定義は次のとおりです。

```text
/* RPMSG flag bit definition * bit 0: Set 1 to indicate remote processor is ready * bit 1: Set 1 to use reserved memory region as shared DMA pool * bit 2: Set 1 to use cached share memory as vring buffer */
#define RPMSG_REMOTE_IS_READY            BIT(0)
#define RPMSG_SHARED_DMA_POOL            BIT(1)
#define RPMSG_CACHED_VRING                BIT(2)
```

#### 6.5.2 RT スレッド + HAL {#652-rt-thread--hal}

RTOS の RPMsg-lite コア間通信は、コア間割り込みと共有メモリに基づいています。複数のコア間の通信を実現するには、標準化されたフレームワークが使用されます。デフォルトでは、CPU 1 はマスターとして構成され、他の CPU はリモートとして構成されます。

##### 6.5.2.1 共有メモリ {#6521-shared-memory}

RT スレッド共有メモリの開始アドレスとサイズ

共有メモリ領域の詳細な割り当て

パス:rtos/bsp/rockchip/rkxxxx-32/gcc_arm.ld.S

```text
.share_lock (NOLOAD):
    {
        . = ALIGN(64);
        PROVIDE(__spinlock_mem_start__ = .);
        . += __SPINLOCK_MEM_SIZE;
        PROVIDE(__spinlock_mem_end__ = .);
        . = ALIGN(64);
    } > SHMEM
   .share_rpmsg (NOLOAD):
    {
        . = ALIGN(0x1000);
        PROVIDE(__share_rpmsg_start__ = .);
        . += __SHARE_RPMSG_SIZE;
        PROVIDE(__share_rpmsg_end__ = .);
        . = ALIGN(0x1000);
    } > SHMEM
    .share_data :
    {
        . = ALIGN(64);
        PROVIDE(__share_data_start__ = .);
        KEEP(*(.share_data))
        PROVIDE(__share_data_end__ = .);
        . = ALIGN(64);
    } > SHMEM AT > DRAM
```

HAL 共有メモリの開始アドレスとサイズ:

共有メモリ領域の詳細な割り当て

パス: hal/project/rkxxxx/GCC/gcc_arm.ld.S

```text
.share_lock (NOLOAD) :
     {
         . = ALIGN(64);
         PROVIDE(__spinlock_mem_start__ = .);
         . += __SPINLOCK_MEM_SIZE;
         PROVIDE(__spinlock_mem_end__ = .);
         . = ALIGN(64);
     } > SHMEM
     .share_rpmsg (NOLOAD):
     {
         . = ALIGN(0x1000);
         PROVIDE(__share_rpmsg_start__ = .);
         . += SHRPMSG_SIZE; // Assuming SHRPMSG_SIZE is a typo and should be
__SHARE_RPMSG_SIZE
         PROVIDE(__share_rpmsg_end__ = .);
         . = ALIGN(0x1000);
     } > SHMEM
     .share_ramfs (NOLOAD):
     {
         . = ALIGN(0x1000);
         PROVIDE(__share_ramfs_start__ = .);
         . += SHRAMFS_SIZE;
         PROVIDE(__share_ramfs_end__ = .);
         . = ALIGN(0x1000);
     } > SHMEM
     .share_log (NOLOAD):
     {
         . = ALIGN(64);
         PROVIDE(__share_log0_start__ = .);
         . += SHLOG0_SIZE;
         PROVIDE(__share_log0_end__ = .);
         . = ALIGN(64);
         PROVIDE(__share_log1_start__ = .);
         . += SHLOG1_SIZE;
         PROVIDE(__share_log1_end__ = .);
         . = ALIGN(64);
         PROVIDE(__share_log2_start__ = .);
         . += SHLOG2_SIZE;
         PROVIDE(__share_log2_end__ = .);
         . = ALIGN(64);
         PROVIDE(__share_log3_start__ = .);
         . += SHLOG3_SIZE;
         PROVIDE(__share_log4_end__ = .); // Assuming there was a typo and the correct
symbol should be __share_log4_end__
         . = ALIGN(64);
     } > SHMEM
```

##### 6.5.2.2 テストデモ {#6522-testing-demo}

###### 6.5.2.2.1 RTT デモ {#65221-rtt-demo}

パス: SDK/rtos/bsp/rockchip/rkxxxx-32

メニュー構成: scons --menuconfig

```text
CONFIG_RT_USING_RPMSG_LITE=y
CONFIG_RT_USING_COMMON_TEST_RPMSG_LITE=y
```

RTT デモ パス: rtos/bsp/rockchip/common/tests/rpmsg_test.c

RPMsg-lite のコア コードは、rtos/bsp/rockchip/common/drivers/rpmsg-lite ディレクトリにあります。インターフェイス機能の詳細な説明は次のとおりです。

| 機能 | 説明 |
| --- | --- |
| rpmsg_lite_master_init() | RPMsg-lite マスターエンドを初期化する |
| rpmsg_lite_remote_init() | RPMsg-lite リモート エンドを初期化する |
| rpmsg_lite_wait_for_link_up() | RPMsg-liteリモートエンドは、初期化リンクが成功するのを待ちます |
| rpmsg_queue_create() | RPMsg-lite のキューを作成する |
| rpmsg_lite_create_ept() | エンドポイントを作成する |
| rpmsg_queue_recv() | 受信したデータをローカルバッファにコピーする |
| rpmsg_queue_recv_nocopy() | 受信データのポインタを直接渡す |
| rpmsg_lite_send() | メッセージを送信する |

```text
Send a message
```

###### 6.5.2.2.2 HAL デモ {#65222-hal-demo}

ファイル: SDK/hal/project/rkxxxx/src/main.c

```text
#define TEST_DEMO
#define TEST_USE_RPMSG_INIT
```

ファイル: SDK/hal/project/rkxxxx/src/test_demo.c

```text
#define RPMSG_TEST
```

HAL デモ パス: hal/project/rkxxxx/src/test_demo.c

RPMsg-lite のコア コードは、ディレクトリ hal/middleware/rpmsg-lite/ にあります。以下に、インターフェイス関数の詳細な説明を示します。

| 機能 | 説明 |
| --- | --- |
| rpmsg_lite_master_init() | RPMsg-lite マスター側の初期化 |
| rpmsg_lite_remote_init() | RPMsg-lite リモート側を初期化する |
| rpmsg_lite_wait_for_link_up() | RPMsg-lite リモート エンドは初期化リンクが成功するまで待機します |
| rpmsg_lite_create_ept() | エンドポイントを作成する |
| rpmsg_lite_send() | メッセージを送信する |

###### 6.5.2.2.3 テスト結果 {#65223-test-results}

シリアル ターミナルにシリアル ポート コマンドを入力して、ログ情報を表示します。

```text
## Chapter-6 RPMSG Test Command
msh >rpmsg_master_test
## Chapter-6 Test Results
[(1)21.952.622] rpmsg probe remote cpu(0) ept(0x80008000) success!
[(1)22.031.235] rpmsg probe remote cpu(2) ept(0x80008002) success!
[(1)22.086.368] rpmsg probe remote cpu(3) ept(0x80008003) success!
[(1)22.086.410] rpmsg_master_send: master[1]-->remote[0], remote ept addr = 0x80008000
[(0)22.152.780]rpmsg_remote_recv: remote[0]<--master[1], master ept addr = 0x80000000
[(0)22.152.959]rpmsg_remote_send: remote[0]-->master[1], master ept addr = 0x80000000
[(1)22.153.616] rpmsg_master_recv: master[1]<--remote[0], remote ept addr = 0x80008000
[(1)22.154.272] rpmsg_master_send: master[1]-->remote[2], remote ept addr = 0x80008002
[(2)22.231.397]rpmsg_remote_recv: remote[2]<--master[1], master ept addr = 0x80000002
[(2)22.231.580]rpmsg_remote_send: remote[2]-->master[1], master ept addr = 0x80000002
[(1)22.232.237] rpmsg_master_recv: master[1]<--remote[2], remote ept addr = 0x80008002
[(1)22.232.893] rpmsg_master_send: master[1]-->remote[3], remote ept addr = 0x80008003
[(3)22.286.525]rpmsg_remote_recv: remote[3]<--master[1], master ept addr = 0x80000003
[(3)22.286.706]rpmsg_remote_send: remote[3]-->master[1], master ept addr = 0x80000003
[(1)22.287.363] rpmsg_master_recv: master[1]<--remote[3], remote ept addr = 0x80008003
[(1)22.288.017] rpmsg test OK!
```

## 7. . Chapter-7 中断 {#7-chapter-7-interrupts}

### 7.1 Cortex-A GIC {#71-cortex-a-gic}

Cortex-A GIC (汎用割り込みコントローラー) は、割り込み要求を処理するために設計されたモジュールです。その機能は、さまざまなタイプの割り込みを管理および分散し、それらをプロセッサ コアに送信して、対応する割り込みサービス ルーチンを実行することです。

GIC は GICv2 と GICv3 のバージョンに分けることができ、一般的に使用されるチップ プラットフォームのサポート状況は次のとおりです。

```text
SoC
```

| SoC | GICv2 | GICv3 |
| --- | --- | --- |
| RK3588 |  | ✔ |
| Rk3576 | ✔ |  |
| RK3568 |  | ✔ |
| RK3562 | ✔ |  |
| RK3358 | ✔ |  |
| RK3308 | ✔ |  |

```text
RK3308
```

GIC には 3 種類の割り込みが含まれています。

1. SGI: 割り込み番号 0 ～ 15、ソフトウェア生成割り込み、各 CPU 専用。

2. PPI: 割り込み番号 16 ～ 31、プライベート ペリフェラル割り込み、各 CPU にプライベート。

3. SPI: 32 から始まる割り込み番号。すべての CPU で共有される共通ペリフェラル割り込み。

3つの割り込みを組み合わせることで、多彩なアプリケーションを実現します。同時に、さまざまな設定ファイルで、異なる割り込みグループには異なるグループ化オフセットも与えられます。

割り込みを使用する手順には次の側面が含まれます。

1. GIC 割り込み設定: 指定した割り込み番号に対応する割り込み優先順位と、どの CPU が割り込みサービス ルーチンを実行するかを設定します。

2. GIC 割り込みサービスルーチンの登録: 指定した割り込み番号に対応する割り込みサービスルーチンを登録します。

3. GIC 割り込みイネーブル: 割り込みを有効にし、システムが割り込みを受信して応答できるようにします。

4. 周辺モジュールの割り込みを設定して、モジュールが割り込みを生成できるようにします。

たとえば、RK3562ベアメタルとRTOSでGPIO割込みの設定をすることで、設定方法の簡単な紹介が提供されます。

#### 7.1.1 GIC 割り込み構成 {#711-gic-interrupt-configuration}

ベアメタルとRTOS環境のirqsConfig構造の定義を探します。

RTOS: &lt;AMP_SDK&gt;/rtos/bsp/rockchip/rk3562/board/common/board_base.c

ベール金属: &lt;AMP_SDK&gt;/hal/project/rk3562/src/main.cか&lt;AMP_SDK&gt;/hal/project/rk3308/src/main.c、コンパイルのために使用されるマクロによって、別の構成は加えられます

コード構造は次のとおりです。

```text
#define DEFAULT_IRQ_CPU 1 /* Points to the core of main system, modify according to actual situation */
struct GIC_AMP_IRQ_INIT_CFG irqsConfig[] = {
    GIC_AMP_IRQ_CFG_ROUTE(GPIO0_IRQn, 0xd0, CPU_GET_AFFINITY(0, 0)), /* Add a path for CPU0 to respond to CPU0 interrupts */
    GIC_AMP_IRQ_CFG_ROUTE(0, 0, CPU_GET_AFFINITY(DEFAULT_IRQ_CPU, 0)),   /* sentinel */
};
struct GIC_IRQ_AMP_CTRL irqConfig = {
    .cpuAff = CPU_GET_AFFINITY(DEFAULT_IRQ_CPU, 0),
    .defPrio = 0xd0,
    .defRouteAff = CPU_GET_AFFINITY(DEFAULT_IRQ_CPU, 0),
    .irqsCfg = &irqsConfig[0],
};
int main()
{
    HAL_GIC_Init(&irqConfig);
    // ......
}
```

マルチシステムのベアメタルおよび RTOS 構成では、すべてのシステムがこのテーブルを共有します。

ユーザーが変更可能な場所:

DEFAULT_IRQ_CPU: デフォルトですべての割込みに対応するCPU。irqsConfigで構成されていない割り込みはすべてDEFAULT_IRQ_CPUで応答します。

GIC_AMP_IRQ_CFG_ROUTE (irqNum、優先順位、CPU_GET_AFFINITY (cpuID、cpuCluster)) 変数 記述:

```text
Description
```

| パラメータ | 説明 |
| --- | --- |
| irqNum | 割り込み番号 |
| 優先順位 | 優先度 (デフォルト値を使用します。変更する必要はありません) |
| cpuID | 割り込みに応答したCPUの番号 |
| cpuCluster | CPU クラスター、一般的には big.LITTLE システムで見られます。 RK3562 では、常に 0 です。 |

#### 7.1.2 GIC 割り込みサービスルーチン {#712-gic-interrupt-service-routine}

##### 7.1.2.1 ベアメタル GIC 割り込みサービス ルーチン {#7121-bare-metal-gic-interrupt-service-routine}

以下は、GPIO割込みの使い方の簡単な紹介です。GPIO0 C4ピンを上昇エッジの割込みを設定するための例として使用しています。

```text
// Main entry point for GPIO0 interrupt service routine
static void gpio_isr(int vector, void *param)
{
    // ......
    HAL_GPIO_IRQHandler(GPIO0, GPIO_BANK0);
    // ......
}
// Interrupt callback function for GPIO0 C4 pin
static HAL_Status c4_call_back(eGPIO_bankId bank, uint32_t pin, void *args)
{
    // ......
    return HAL_OK;
}
// Example of using GPIO interrupts
static void gpio_test(void)
{
    // ......
    /* Step 1: GIC Configuration */
    /* Set the GIC (GPIO0) interrupt service routine, enable the interrupt, and allow the system to receive module interrupts */
    HAL_IRQ_HANDLER_SetIRQHandler(GPIO0_IRQn, gpio_isr, NULL);
    HAL_GIC_Enable(GPIO0_IRQn);
    /* Step 2: Module Configuration */
    /* Set GPIO0 C4 as an input pin */
    HAL_GPIO_SetPinDirection(GPIO0, GPIO_PIN_C4, GPIO_IN);
    /* Set the interrupt type and callback function for GPIO0 C4, and enable the IO interrupt for GPIO0 C4 */
    HAL_IRQ_HANDLER_SetGpioIRQHandler(GPIO_BANK0, GPIO_PIN_C4, c4_call_back, NULL);
    HAL_GPIO_SetIntType(GPIO0, GPIO_PIN_C4, GPIO_INT_TYPE_EDGE_RISING);
    /* Enable the GPIO interrupt to allow the module to generate an interrupt */
    HAL_GPIO_EnableIRQ(GPIO0, GPIO_PIN_C4);
}
```

この例では、割り込み構成は 2 つの部分に分かれています。

GIC 構成: 割込み応答機能 gpio_isr を設定し、システムが中断を受け取ることを可能にします。 この部分は、すべての割込みに共通で、統一された構成インターフェイスを持っています。

モジュール構成: GIC モジュールへの割り込み信号を生成するようにモジュール割り込みを構成します。この部分は主にモジュール独自のルールに従いますが、かなり異なっており、コードを記述するにはモジュールのドキュメントを詳細に参照する必要があります。

GPIO割込みは、GPIO割込み信号を32ピンで共有しているため、特定のピンのコールバック機能をディスパッチするための割込みサービスでHAL_GPIO_IRQHandler機能が含まれています。

##### 7.1.2.2 RTOS GIC 割り込みサービス ルーチン {#7122-rtos-gic-interrupt-service-routine}

RTOSでは、ベアメタルインターフェイスを使用することができます。, ベアメタルGIC割込みサービスのルーチンの登録によって実行. または, RTOSによってカプセル化された公式インターフェイスが使用することができます. 同様に, GPIO0のC4ピンを使用して上昇端に割り込みトリガーを設定する例はRTOSで設定されています:

```text
// Example of using GPIO pin interrupts
void irq_callback(void *args)
{
    // .......
}
static void gpio_test(void)
{
    struct rt_device_pin_mode   pin_mode;
    rt_device_t pin_dev = rt_device_find("pin");
    rt_device_open(pin_dev, RT_DEVICE_FLAG_RDWR);
    pin_mode.pin = BANK_PIN(0, GPIO_PIN_C4); /* GPIO0_C4 */
    pin_mode.mode = PIN_MODE_INPUT;
    rt_device_control(pin_dev, 0, &pin_mode);
    rt_pin_attach_irq(pin_mode.pin, PIN_IRQ_MODE_RISING, irq_callback, RT_NULL);
    rt_pin_irq_enable(pin_mode.pin, PIN_IRQ_ENABLE);
}
```

モジュールは大幅に異なる場合があるため、詳細については、公式 RT-Thread ドキュメントを参照してください。

### 7.2 Cortex-M NVIC {#72-cortex-m-nvic}

Cortex-M NVIC (Nested Vectored Interrupt Controller) は、プロセッサ内の割り込みを管理するための重要なコンポーネントです。外部および内部ソースからの割り込み要求を管理および割り当て、処理のために適切なプロセッサ コアに割り込み要求をディスパッチする役割を果たします。

サポートされているプラットフォームには、RK3588、RK3576、RK3562、Cortex-M0シリーズのマスターコアがあります。

Cortex-M0 シリーズは、最大 32 個の割り込みをサポートできます。これは、追加の割り込みには二次ポーリングが必要であることを意味します。これに対処するために、INTMUX メカニズムが導入され、より多くの割り込みに対応できるようになり、ソフトウェア開発が容易になります。

NVIC 割り込みを使用する手順には、次の側面が含まれます。

1. NVIC 割り込みの初期化: 割り込みベクタ テーブルと NVIC コントローラを初期化します。

2. NVIC 割り込みサービス ルーチンの登録: 指定した割り込み番号に対応する割り込みサービス ルーチンを登録します。

3. NVIC 割り込みイネーブル: システムが割り込みを受信して応答できるように、割り込みを有効にします。

4. 周辺モジュールの割り込みを設定して、モジュールが割り込みを生成できるようにします。

RK3562 ベアメタル MCU と RTOS MCU で GPIO 割込みの設定例として、設定方法について簡単な紹介が提供されます。

#### 7.2.1 NVIC割り込みの初期化 {#721-nvic-interrupt-initialization}

ベアメタルおよびRTOS環境では、NVIC割込み初期化はHAL_Init();に含まれています。 HAL_Init を直接呼び出すか、NVIC の操作を分けて抽出すれば、両方は初期化を達成できます。

```text
/* <AMP_SDK>/hal/lib/hal/src/hal_base.c */
HAL_Status HAL_Init(void)
{
#ifdef __CORTEX_M
#ifdef HAL_NVIC_MODULE_ENABLED
    /* Set Interrupt Group Priority */
    HAL_NVIC_Init();
    /* Set Interrupt Group Priority */
    HAL_NVIC_SetPriorityGrouping(NVIC_PRIORITYGROUP_DEFAULT);
#endif
#endif
    // .......
    return HAL_OK;
}
```

#### 7.2.2 NVIC 割り込みサービス ルーチン {#722-nvic-interrupt-service-routine}

##### 7.2.2.1 ベアメタル GIC 割り込みサービス ルーチン {#7221-bare-metal-gic-interrupt-service-routine}

ここに、GPIO割込みの使い方を簡単な紹介です。GPIO0のC4ピンの設定例で、上昇端をトリガーします。

```text
// Main entry point for the GPIO0 interrupt service routine
static void gpio_isr(int vector, void *param)
{
    // ......
    HAL_GPIO_IRQHandler(GPIO0, GPIO_BANK0);
    // ......
}
// Interrupt callback function for the GPIO0 C4 pin
static HAL_Status c4_call_back(eGPIO_bankId bank, uint32_t pin, void *args)
{
    // ......
    return HAL_OK;
}
// Example of using GPIO pin interrupts
static void gpio_test(void)
{
    // ......
    /* Step 1: GIC Configuration */
    /* Set the NVIC (GPIO0) interrupt service routine and enable the interrupt to allow the system to receive module interrupts */
    HAL_INTMUX_SetIRQHandler(GPIO1_IRQn, gpio_isr, NULL);
    HAL_INTMUX_EnableIRQ(GPIO1_IRQn);
    /* Step 2: Module Configuration */
    /* Set GPIO0 C4 as an input pin */
    HAL_GPIO_SetPinDirection(GPIO0, GPIO_PIN_C4, GPIO_IN);
    /* Set the interrupt type and callback function for GPIO0 C4, and enable the IO interrupt for GPIO0 C4 */
    HAL_IRQ_HANDLER_SetGpioIRQHandler(GPIO_BANK0, GPIO_PIN_C4, c4_call_back, NULL);
    HAL_GPIO_SetIntType(GPIO0, GPIO_PIN_C4, GPIO_INT_TYPE_EDGE_RISING);
    /* Enable the GPIO interrupt to allow the module to generate an interrupt */
    HAL_GPIO_EnableIRQ(GPIO0, GPIO_PIN_C4);
}
```

この例では、割り込み構成は 2 つの部分に分かれています。

NVIC 構成: 割込み応答機能 gpio_isr の設定とシステム割込み受信を有効にします。この部分は、すべての割込みに共通して統一された構成インターフェイスを使用します。この機能では、元の NVIC インターフェイスは、INTMUX のメカニズムの使用のために HAL_INTMUX*** でカプセル化され、元の NVIC 関数と同じ方法で使用されます。

モジュール構成: モジュール割り込みを構成して、モジュールが NVIC モジュールへの割り込み信号を生成できるようにします。この部分は主にモジュール独自のルールに従いますが、これはまったく異なるものであり、コードを記述するにはモジュールのドキュメントを詳細に参照する必要があります。

GPIO割込みは、GPIO割込み信号を32ピンで共有しているため、特定のピンのコールバック機能をディスパッチするための割込みサービスにHAL_GPIO_IRQHandler機能が追加されています。

##### 7.2.2.2 RTOS NVIC 割り込みサービス ルーチン {#7222-rtos-nvic-interrupt-service-routine}

「RTOS GIC 割り込みサービス ルーチン」を参照してください。

### 7.3 RISC-V割り込みコントローラ {#73-risc-v-interrupt-controller}

RISC-V IPIC (Integrated Programmable Interrupt Controller) は、割り込みの管理に使用されるプロセッサ内の重要なコンポーネントです。外部および内部ソースからの割り込み要求を管理および割り当て、処理のために適切なプロセッサ コアに割り込み要求をディスパッチする役割を果たします。

サポートされているプラットフォームには、RISC-VシリーズであるマスターコアであるRK3568が含まれます。

RISC-V シリーズが処理できる割り込みの最大数は 32 です。これは、追加の割り込みには二次ポーリングが必要であることを意味します。これに対応するために、INTMUX メカニズムが導入され、より多くの割り込みが可能になり、ソフトウェア開発が容易になります。

IPIC 割り込みを使用する手順には次の側面が含まれます。

1. IPIC 割り込みの初期化: 割り込みベクタ テーブルと IPIC コントローラを初期化します。

2. IPIC 割り込みサービスルーチンの登録: 指定した割り込み番号に対応する割り込みサービスルーチンを登録します。

3. IPIC 割り込みイネーブル: システムが割り込みを受信して応答できるように、割り込みを有効にします。

4. 周辺モジュールの割り込みを設定して、モジュールが割り込みを生成できるようにします。

RK3568 ベアメタル RISC-V と RTOS RISC-V で GPIO 割込みの設定例として、設定方法の簡単な紹介が提供されます。

#### 7.3.1 IPIC 割り込みの初期化 {#731-ipic-interrupt-initialization}

ベアメタルとRTOS環境の両方において、IPIC割込みの初期化はHAL_INTMUX_Init()に含まれています。直接HAL_INTMUX_Init()を呼び出したり、IPIC操作を抽出したりすることで、初期化を実現することができます。

```text
/* <AMP_SDK>/hal/lib/hal/src/hal_intmux.c */
HAL_Status HAL_INTMUX_Init(void)
{
    // .......
#ifdef HAL_RISCVIC_MODULE_ENABLED
    HAL_RISCVIC_Init();
#endif
    // .......
    return HAL_OK;
}
```

#### 7.3.2 IPIC 割り込みサービス ルーチン {#732-ipic-interrupt-service-routine}

##### 7.3.2.1 ベアメタル GIC 割り込みサービス ルーチン {#7321-bare-metal-gic-interrupt-service-routine}

以下は、GPIO割込みを使用する方法の簡単な導入です。, GPIO4 C5ピンを増加エッジに割込みトリガーを設定する例として.

```text
// The main entry for the GPIO0 interrupt service routine
static void gpio_isr(int vector, void *param)
{
    // ......
    HAL_GPIO_IRQHandler(GPIO4, GPIO_BANK4);
    // ......
}
// The interrupt callback function for the GPIO0 C4 pin
static HAL_Status c5_call_back(eGPIO_bankId bank, uint32_t pin, void *args)
{
    // ......
    return HAL_OK;
}
// Example of using GPIO interrupts
static void gpio_test(void)
{
    // ......
    /* Step 1: GIC Configuration */
    /* Set the interrupt service routine for IPIC (GPIO4), enable the interrupt, and allow the system to receive module interrupts */
    HAL_INTMUX_SetIRQHandler(GPIO4_IRQn, gpio_isr, NULL);
    HAL_INTMUX_EnableIRQ(GPIO4_IRQn);
    /* Step 2: Module Configuration */
    /* Set GPIO4 C5 as an input */
    HAL_GPIO_SetPinDirection(GPIO4, GPIO_PIN_C5, GPIO_IN);
    /* Set the interrupt type and callback function for GPIO4 C5, and enable the IO interrupt for GPIO4 C5 */
    HAL_IRQ_HANDLER_SetGpioIRQHandler(GPIO_BANK4, GPIO_PIN_C5, c5_call_back, NULL);
    HAL_GPIO_SetIntType(GPIO4, GPIO_PIN_C5, GPIO_INT_TYPE_EDGE_RISING);
    /* Enable the GPIO interrupt, allowing the module to generate an interrupt */
    HAL_GPIO_EnableIRQ(GPIO4, GPIO_PIN_C5);
}
```

この例では、割り込み構成は 2 つの部分に分かれています。

IPIC構成: 中断応答機能gpio_isrを構成し、システムが中断を受け取ることを可能にする。 この部分はすべての中断に共通して、統一された構成インターフェイスを使用します。 この機能では、元のIPICインターフェイスはHAL_INTMUX_Initとカプセル化され、元のIPIC機能と同じ方法で使用されます。

モジュール構成: IPIC モジュールの割り込み信号を生成するようにモジュール割り込みを構成します。この部分は主にモジュール独自のルールに従いますが、これはまったく異なり、コーディングの際にはモジュールの説明を詳細に参照する必要があります。

GPIO割込みは、GPIO割込み信号を32ピンで共有しているため、特定のピンのコールバック機能をディスパッチするための割込みサービスにHAL_GPIO_IRQHandler機能が追加されました。

##### 7.3.2.2 RTOS IPIC 割り込みサービス ルーチン {#7322-rtos-ipic-interrupt-service-routine}

「RTOS GIC 割り込みサービス ルーチン」を参照してください。

## 8. . Chapter-8 モジュール {#8-chapter-8-modules}

### 8.1 eMMC {#81-emmc}

#### 8.1.1 HAL {#811-hal}

ハードウェアコントローラーによっては、eMMC ドライバーは SDIO と SDHCI に分けられ、ソースコードは hal/lib/src/ と hal/middleware/sdhci/ にあります。 HAL は基本的な読み取りと書き込みインターフェースを提供します。 RK3568 を例として捉えています。

```text
#include "mmc_api.h"
#define TestSector   8
#define maxTestSector (TestSector * 4)
static int pWriteBuf[maxTestSector * 128];
static int pReadBuf[maxTestSector * 128];
static int userCapSize;
static int SdhciInit(void)
{
    int ioctlParam[5] = {0, 0, 0, 0, 0};
    int ret;
    sdmmc_init((void *)0xFE310000);
    ret = sdmmc_ioctrl(SDM_IOCTRL_REGISTER_CARD, ioctlParam);
    if (ret) {
        printf("eMMC init error!\n");
        return -1;
    }
    ret = sdmmc_ioctrl(SDM_IOCTR_GET_CAPABILITY, ioctlParam);
    if (ret) {
        printf("eMMC get capability error!\n");
        return -1;
    }
    userCapSize = ioctlParam[1];
}
static int SdhciTest(void)
{
    int i, j, loop = 0;
    int testEndLBA;
    int testLBA = 0;
    int testSecCount = 1;
    int printFlag;
    testEndLBA = userCapSize / 32;
    for (i = 0; i < (maxTestSector * 128); i++)
        pWriteBuf[i] = i;
    for (loop = 0; loop < 2; loop++) {
        HAL_DBG("---------Test loop = %d---------\n", loop);
        HAL_DBG("---------Test ftl write [Start]---------\n", "");
        testSecCount = 1;
        HAL_DBG("testEndLBA = %x\n", testEndLBA);
        HAL_DBG("testLBA = %x\n", testLBA);
        for (testLBA = 0x10000 + loop; (testLBA + testSecCount) < testEndLBA;) {
            sdmmc_write(testLBA, testSecCount, pWriteBuf);
            sdmmc_read(testLBA, testSecCount, pReadBuf);
            printFlag = testLBA & 0x1FF;
            if (printFlag < testSecCount)
                HAL_DBG("testLBA = %x\n", testLBA);
            for (j = 0; j < testSecCount * 128; j++) {
                if (pWriteBuf[j] != pReadBuf[j]) {
                    printf("write not match:row=%x, num=%x, write=%x, read=%x\n", testLBA, j, pWriteBuf[j], pReadBuf[j]);
                    while (1);
                }
            }
            testLBA += testSecCount;
            testSecCount++;
            if (testSecCount > maxTestSector)
                testSecCount = 1;
        }
        HAL_DBG("---------Test ftl check [Start]---------%s\n", "");
        testSecCount = 1;
        for (testLBA = 0x10000 + loop; (testLBA + testSecCount) < testEndLBA;) {
            sdmmc_read(testLBA, testSecCount, pReadBuf);
            printFlag = testLBA & 0x7FF;
            if (printFlag < testSecCount)
                HAL_DBG("testLBA = %x\n", testLBA);
            for (j = 0; j < testSecCount * 128; j++) {
                if (pWriteBuf[j] != pReadBuf[j]) {
                    printf("check not match:row=%x, num=%x, write=%x, read=%x\n", testLBA, j, pWriteBuf[j], pReadBuf[j]);
                    while (1);
                }
            }
            testLBA += testSecCount;
            testSecCount++;
            if (testSecCount > maxTestSector)
                testSecCount = 1;
        }
    }
    HAL_DBG("---------Test end---[End]------\n", "");
    return 0;
}
```

#### 8.1.2 RTスレッド {#812-rt-thread}

RT-Thread は、SDIO ドライバーのファイル システム サポートを提供し、SDHCI は基本的なブロック読み取りおよび書き込みインターフェイスを提供します。

SDIO 設定: Menuconfig 設定エントリ:

```text
RT-Thread Components  -->
    Device Drivers  -->
    [*] Using SD/MMC device drivers
RT_USING_SDIO=y
RT_USING_SDIO0=y
RT_USING_DMA=y
RT_USING_DMA_PL330=y
RT_USING_DMA0=y
```

SDHCI 構成:

```text
RT_USING_SDHCI=y
```

RT スレッド elm-fat ファイル システム サポート: Menuconfig 設定エントリ:

```text
RT-Thread Components -->
    Device virtual file system  -->
    [*] Using device virtual file system
    [*]   Using mount table for file system /* Implement the corresponding registration partition table to enable automatic mounting of partitions on power-up */
    [*]   Enable elm-chan fatfs /* FAT file system */
      elm-chan's FatFs, Generic FAT Filesystem Module  -->
      (4096) Maximum sector size to be handled. /* Must be changed to 4096 for products with SPI Nor */
RT_USING_DFS=y
RT_SDCARD_MOUNT_POINT="/"
DFS_FILESYSTEMS_MAX=4
DFS_FILESYSTEM_TYPES_MAX=4
RT_USING_DFS_MNTTABLE=y
RT_USING_DFS_ELMFAT=y
RT_DFS_ELM_MAX_SECTOR_SIZE=4096
```

RT-Thread は、mount_table に従ってストレージにファイルシステムをインストールします。 パーティション機能付きファイルシステムの自動マウントが有効になっている場合は、mnt.c で対応するパーティション登録情報を追加できます。例えば、"root" パーティションを "/" ディレクトリに追加します。

```text
const struct dfs_mount_tbl mount_table[] =
{
    {"root", "/", "elm", 0, 0},
    {0}
};
```

独自のファイル システム マウント プロセスを設計したい場合は、次のコードを使用してファイル システム マウントを実現することもできます。

```text
dfs_mount("root", "/", "elm", 0, 0)
```

eMMCに対応するファイルシステムがない場合、ファイルシステムをフォーマットし、マウントすることができます。

```text
mkfs -t elm sd0      # Format sd0 as an elm-FAT file system
mount sd0 / elm      # Mount sd0 as elm-FAT in the / directory
```

ファイル システムが正常にマウントされたら、シリアル ポート コマンドを使用してファイル システムを操作し、ファイル システムの機能を確認できます。

```text
## Chapter-8 Create a file in the root directory
echo "This is a test!" /test.txt
## Chapter-8 Check the directory
ls
Directory /:
test.txt
## Chapter-8 Check the file content
cat test.txt
This is a test!
```

#### 8.1.3 カーネル {#813-kernel}

カーネルeMMCの詳細な使用については、「Rockchip_Developer_Guide_SDMMC_SDIO_eMMC_EN.pdf」というドキュメントを参照することができます。

### 8.2 UART {#82-uart}

#### 8.2.1 HAL での UART 構成 {#821-uart-configuration-in-hal}

HAL の UART 構成は主に次の手順で構成されます。

1. IOMUX の構成

2. 割り込みテーブルで UART 割り込みを構成する

3. 初期化インターフェイスを呼び出す

RK3562を例に挙げる:

```text
static void HAL_IOMUX_Uart7M1Config(void)
{
    HAL_PINCTRL_SetIOMUX(GPIO_BANK1,
                         GPIO_PIN_B3,
                         PIN_CONFIG_MUX_FUNC3);
    HAL_PINCTRL_SetIOMUX(GPIO_BANK1,
                         GPIO_PIN_B4,
                         PIN_CONFIG_MUX_FUNC3);
}
static struct GIC_AMP_IRQ_INIT_CFG irqsConfig[] = {
/* TODO: Config the irqs here. * GIC version: GICv2 */
    GIC_AMP_IRQ_CFG_ROUTE(UART7_IRQn, 0xd0, CPU_GET_AFFINITY(1, 0)),
    GIC_AMP_IRQ_CFG_ROUTE(0, 0, CPU_GET_AFFINITY(1, 0)),   /* sentinel */
};
void main(void)
{
    struct HAL_UART_CONFIG hal_uart_config = {
        .baudRate = UART_BR_1500000,
        .dataBit = UART_DATA_8B,
        .stopBit = UART_ONE_STOPBIT,
        .parity = UART_PARITY_DISABLE,
    };
    HAL_IOMUX_Uart7M1Config();
    HAL_UART_Init(&g_uart7Dev, &hal_uart_config);
}
```

#### 8.2.2 RTスレッドでのUART設定 {#822-uart-configuration-in-rt-thread}

RT-Thread での UART 設定は主に次の手順に分かれています。

1. scons --menuconfig による UART サポートを有効にする

2. 対応する IOMUX を構成する

3. ボードレートなどを含むg_uart_board情報の設定

4. 割り込みテーブルで UART 割り込みを構成する

RT-Thread の UART は、上記のように既に設定されているものがあり、 scons --menuconfig によって直接有効化できます。 たとえば、RK3562 を取る:

Menuconfig 構成エントリ:

```text
RT-Thread rockchip RK3562 drivers  -->
    Enable UART  -->
    [*] Enable UART
    [*]   Enable UART0
## Chapter-8 UART0
RT_CONSOLE_DEVICE_NAME="uart0"
RT_USING_UART=y
RT_USING_UART0=y
## Chapter-8 UART7
RT_CONSOLE_DEVICE_NAME="uart7"
RT_USING_UART=y
RT_USING_UART7=y
/* Configure the corresponding IOMUX */
#ifdef RT_USING_UART0
RT_WEAK void uart0_m0_iomux_config(void)
{
    HAL_PINCTRL_SetIOMUX(GPIO_BANK0,
                         GPIO_PIN_D0 |
                         GPIO_PIN_D1,
                         PIN_CONFIG_MUX_FUNC1);
}
#endif
#ifdef RT_USING_UART7
RT_WEAK void uart7_m1_iomux_config(void)
{
    HAL_PINCTRL_SetIOMUX(GPIO_BANK1,
                         GPIO_PIN_B3 |
                         GPIO_PIN_B4,
                         PIN_CONFIG_MUX_FUNC3);
}
#endif
/* Call IOMUX */
void rt_hw_iomux_config(void)
{
    rt_hw_iodomain_config();
#ifdef RT_USING_UART0
    uart0_m0_iomux_config();
#endif
#ifdef RT_USING_UART7
    uart7_m1_iomux_config();
#endif
#ifdef RT_USING_GMAC
#ifdef RT_USING_GMAC0
    gmac0_m0_iomux_config();
#endif
#endif
/* Configure `g_uart_board` information */
#if defined(RT_USING_UART0)
RT_WEAK const struct uart_board g_uart0_board =
{
    .baud_rate = UART_BR_1500000,
    .dev_flag = ROCKCHIP_UART_SUPPORT_FLAG_DEFAULT,
    .bufer_size = RT_SERIAL_RB_BUFSZ,
    .name = "uart0",
};
#endif /* RT_USING_UART0 */
/* Configure UART interrupt in the interrupt table */
static struct GIC_AMP_IRQ_INIT_CFG irqsConfig[] =
{
    /* Config the irqs here. */
    // todo...
    GIC_AMP_IRQ_CFG_ROUTE(UART0_IRQn, 0xd0, CPU_GET_AFFINITY(3, 0)),
    GIC_AMP_IRQ_CFG_ROUTE(0, 0, CPU_GET_AFFINITY(1, 0)),   /* sentinel */
};
```

#### 8.2.3 カーネル {#823-kernel}

Soc プラットフォームに対応するカーネル DTS ファイル kernel/arch/arm64/boot/dts/rockchip/rkxxxx.dtsi には、必要に応じて有効にできるすべての UART 設定が含まれています。カーネル UART の詳細については、ドキュメント「Rockchip_Developer_Guide_UART_CN.pdf」を参照してください。

AMP システムでは、周辺リソースの競合を防ぐために、UART を含むカーネル DTS 内の他のシステムによって使用されているリソースを分離して無効にする必要があります。したがって、rkxxxx-amp.dtsi ファイルでは、他のシステムが使用する UART を分離し、UART 割り込みを使用する CPU に設定する必要があります。

```text
/* In the DTS, route the UART7 interrupt (69) to CPU3, and declare the clock for UART7. If other DTSs use the clock, an error will be reported, to achieve resource isolation */
/ {
    rockchip_amp: rockchip-amp {
        compatible = "rockchip,amp";
        clocks = <&cru FCLK_BUS_CM0_CORE>, <&cru CLK_BUS_CM0_RTC>,
            <&cru PCLK_MAILBOX>, <&cru PCLK_INTC>,
            <&cru SCLK_UART7>, <&cru PCLK_UART7>,
            <&cru PCLK_TIMER>, <&cru CLK_TIMER4>, <&cru CLK_TIMER5>;
        pinctrl-names = "default";
        pinctrl-0 = <&uart7m1_xfer>;
        amp-cpu-aff-maskbits = /bits/ 64 <0x0 0x1 0x1 0x2 0x2 0x4 0x3 0x8>;
        amp-irqs = /bits/ 64 <GIC_AMP_IRQ_CFG_ROUTE(147, 0xd0, CPU_GET_AFFINITY(3, 0))
                            GIC_AMP_IRQ_CFG_ROUTE(69, 0xd0, CPU_GET_AFFINITY(3, 0))>;
        status = "okay";
    };
    /* Disable UART7 in the DTS */
    &uart7 {
        status = "disabled";
    }
}
```

### 8.3 SPI フラッシュ {#83-spi-flash}

SPI FLASH の詳しい使用方法については、ドキュメント「Rockchip_Developer_Guide_RT-Thread_SPIFLASH_EN.pdf」を参照してください。

Rockchip プラットフォームでは、利用可能な SPI フラッシュ コントローラには FSPI、SFC、および SPI が含まれます。

FSPI (フレキシブル シリアル ペリフェラル インターフェイス) は、次の主な機能を備えた柔軟なシリアル伝送コントローラです。

SPI Nor、SPI Nand、Psram、および SPI プロトコルの SRAM をサポート

標準 SPI (単一回線)、デュアル SPI、クアッド SPI をサポートし、一部のバージョンはオクタル SPI をサポートします

SDR (シングルエッジ伝送) をサポート、一部のバージョンは DTR (デュアルエッジ伝送) をサポート

XIPテクノロジー

DMA転送（DMA内蔵）

SFC (Serial Flash Controller) は、次の主な機能を備えたシリアル伝送コントローラです。

SPI Nor、SPI Nand、SPI プロトコル Psram、および SRAM をサポート

標準SPI（シングルライン）、デュアルSPI、クアッドSPIをサポート

SDR（シングルエッジ伝送）をサポート

DMA転送（DMA内蔵）

SPI (Serial Peripheral Interface) は、次の主な機能を備えた汎用シリアル伝送コントローラです。

SPI Nor、SPI Nand、SPI プロトコル Psram をサポート

標準SPI（単線）をサポート

SDR（シングルエッジ伝送）をサポート

DMA転送（外部DMA）

#### 8.3.1 ハードウェア抽象化レイヤー (HAL) {#831-hardware-abstraction-layer-hal}

RK HALは、SPI Nor転送プロトコルに基づいてHAL_SNORプロトコルレイヤーを提供し、HALソースコードはhal/lib/hal/src/にあります。 RK HALは、ユーザーがSPI FLASHを読み書きする方法を参考にできる、hal/test/hal/の下でインターフェイスの使用のためのデモを提供しています。

SPI フラッシュ モデルは多岐にわたるため、ソフトウェアはフラッシュ ID を通じて特定のチップを識別します。サポートされている SPI FLASH チップは、以下に示すようにソース コードで確認できます。

```text
HAL_SECTION_SRAM_CODE static const struct FLASH_INFO s_spiFlashbl[] = {
    /* GD25LQ16E */
    { 0xc86015, 128, 8, 0x03, 0x02, 0x6B, 0x32, 0x20, 0xD8, 0x0D, 12, 9, 0 },
    /* GD25Q32B */
    { 0xc84016, 128, 8, 0x03, 0x02, 0x6B, 0x32, 0x20, 0xD8, 0x0D, 13, 9, 0 },
    /* GD25Q64B */
    { 0xc84017, 128, 8, 0x03, 0x02, 0x6B, 0x32, 0x20, 0xD8, 0x0D, 14, 9, 0 },
    /* GD25Q127C and GD25Q128C */
    { 0xc84018, 128, 8, 0x03, 0x02, 0x6B, 0x32, 0x20, 0xD8, 0x0C, 15, 9, 0 },
    /* GD25Q256B/C/D */
    { 0xc84019, 128, 8, 0x13, 0x12, 0x6C, 0x3E, 0x21, 0xDC, 0x1C, 16, 6, 0 },
    /* GD55LT01GE */
    { 0xc8661b, 128, 8, 0x13, 0x12, 0x6B, 0x32, 0x20, 0xD8, 0x3C, 18, 0, 0 },
    /* GD25LQ64C */
    { 0xc86017, 128, 8, 0x03, 0x02, 0x6B, 0x32, 0x20, 0xD8, 0x0D, 14, 9, 0 },
    /* GD25LQ32E */
    { 0xc86016, 128, 8, 0x03, 0x02, 0x6B, 0x32, 0x20, 0xD8, 0x0D, 13, 9, 0 },
    /* GD25LX256E */
    { 0xc86819, 128, 8, 0x13, 0x12, 0x00, 0x00, 0x21, 0xDC, 0x10, 16, 0, 0x0D },
}
```

構成の説明:

```text
#define HAL_SNOR_MODULE_ENABLED    /* SNOR support */
#define HAL_SFC_MODULE_ENABLED     /* SFC controller support */
#define HAL_SNOR_SFC_HOST          /* SFC controller support */
```

#### 8.3.2 RTスレッド {#832-rt-thread}

基本設定 Menuconfig 設定エントリ:

```text
RT-Thread rockchip common drivers  --->
    [*] Enable ROCKCHIP SPI NOR Flash
    (80000000) Reset the speed of SPI Nor flash in Hz
    [ ]   Set SPI Host DUAL IO Lines /* If the FSPI master only reserves IO0~1, Dual mode should be used */
            Choose SPI Nor Flash Adapter (Attach FSPI controller to SNOR) --->
```

構成の説明:

```text
RT_USING_MTD_NOR=y
RT_USING_SNOR=y
RT_SNOR_SPEED=80000000 /* I/O interface speed */
## Chapter-8 RT_SNOR_DUAL_IO=n /* It is not configured by Default, Quad SPI is limited to Duad SPI usage */
## Chapter-8 RT_SNOR_XIP_DATA_BEGIN=0 /* It is not configured by Default, XIP read interface implementation starting address, refer to "Nor Flash XIP Technology" for details */
RT_USING_SNOR_FSPI_HOST=y /* FSPI controller solution */
## Chapter-8 RT_USING_SNOR_SFC_HOST=y /* SFC controller solution */
## Chapter-8 RT_USING_SNOR_SPI_HOST=y /* SPI controller solution */
## Chapter-8 RT_SNOR_SPI_DEVICE_NAME="spi2_0" /* SPI controller solution, specify the target controller */
```

RT スレッド elm-fat ファイル システムのサポート

```text
RT-Thread Components --->
    Device virtual file system  --->
    [*] Using device virtual file system
    [*]   Using mount table for file system /* Implement the corresponding registration partition table to enable automatic mounting of partitions at power-up */
    [*]   Enable elm-chan fatfs /* FAT file system */
        elm-chan's FatFs, Generic FAT Filesystem Module  --->
        (4096) Maximum sector size to be handled. /* Must be changed to 4096 for SPI Nor products */
```

パーティションを含むファイル システムの自動マウントを有効にすると、対応するパーティション登録情報を mnt.c に追加できます。たとえば、「root」パーティションを「/」ディレクトリに追加できます。

```text
const struct dfs_mount_tbl mount_table[] =
{
    {"root", "/", "elm", 0, 0},
    {0}
};
```

独自のファイル システム マウント プロセスを設計したい場合は、次のコードを使用してファイル システム マウントを実現することもできます。

```text
dfs_mount("root", "/", "elm", 0, 0)
```

次のコマンドを使用して、対応するパーティションが正常に登録されているかどうかを確認できます。

```text
msh />list_device
device          type         ref count
------- -------------------- ----------
root     Block Device         1            /* Partition name is root, partition type is block device, Nor flash supports setting.ini to modify the setting to MTD device */
snor     MTD Device           0            /* SPI Nor root storage device, partition read and write ultimately access this node to complete read, write, and erase */
```

#### 8.3.3 カーネル {#833-kernel}

Kernel SPI FLASH の詳細な使用方法については、「Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_EN.pdf」というタイトルのドキュメントを参照してください。

### 8.4 GMAC {#84-gmac}

#### 8.4.1 ハル {#841-hal}

RK HAL は、GMAC 用の基本ドライバーと、標準 PHY レジスターの読み取りおよび書き込みのための操作を提供します。ドライバーのソース コードは hal/lib/hal/src/gmac にあります。

設定の説明: TRM 内の対応する SOC によって使用される GMAC 設定を参照してください。

```text
#define HAL_GMAC_MODULE_ENABLED        /* GMAC driver support*/
#define HAL_GMAC1000_MODULE_ENABLED    /* GMAC1000 driver support*/
```

hal/test/hal/test_gmac.c で提供されているインターフェースの使用デモを参照できます。

HAL の GMAC は主に次の手順で構成されます。

1. IOMUX の構成

2. GMAC_ETH_CONFIGテーブルの設定

3. 割込みテーブルのGMAC0_IRQn割込みの設定

RK3562を例に挙げる:

```text
/* Configure IOMUX */
static void GMAC_Iomux_Config(uint8_t id)
{
    /* GMAC0 iomux */
    HAL_PINCTRL_SetIOMUX(GPIO_BANK3,
                         GPIO_PIN_A0 | /* RGMII_RSTn */
                         GPIO_PIN_A1 , /* RGMII_INT/PMEB_M0 */
                         PIN_CONFIG_MUX_FUNC0);
    HAL_GPIO_SetPinDirection(GPIO3, GPIO_PIN_A1, GPIO_IN);
    HAL_GPIO_SetPinDirection(GPIO3, GPIO_PIN_A0, GPIO_OUT);
    HAL_GPIO_SetPinLevel(GPIO3, GPIO_PIN_A0, GPIO_HIGH);
    HAL_PINCTRL_SetIOMUX(GPIO_BANK3,
                         GPIO_PIN_D4 | /* RGMII_TXD2_M0 */
                         GPIO_PIN_D5 | /* RGMII_TXD3_M0 */
                         GPIO_PIN_D6 | /* RGMII_TXCLK_M0 */
                         GPIO_PIN_D7 , /* RGMII_RXD2_M0 */
                         PIN_CONFIG_MUX_FUNC2);
    HAL_PINCTRL_SetIOMUX(GPIO_BANK4,
                         GPIO_PIN_A0 | /* RGMII_RXD3_M0 */
                         GPIO_PIN_A1 | /* RGMII_RXCLK_M0 */
                         GPIO_PIN_A2 | /* RGMII_TXD0_M0 */
                         GPIO_PIN_A3 | /* RGMII_TXD1_M0 */
                         GPIO_PIN_A4 | /* RGMII_TXEN_M0 */
                         GPIO_PIN_A5 | /* RGMII_RXD0_M0 */
                         GPIO_PIN_A6 | /* RGMII_RXD1_M0 */
                         GPIO_PIN_A7 | /* RGMII_RXDV_M0 */
                         GPIO_PIN_B1 | /* ETH_CLK_25M_OUT_M0 */
                         GPIO_PIN_B2 | /* RGMII_MDC_M0 */
                         GPIO_PIN_B3 | /* RGMII_MDIO_M0 */
                         GPIO_PIN_B7 , /* RGMII_CLK_M0 */
                         PIN_CONFIG_MUX_FUNC2);
}
/* Configure the GMAC_ETH_CONFIG table */
static struct GMAC_ETH_CONFIG ethConfigTable[] =
{
    {
        .halDev = &g_gmac0Dev,
        .mode = PHY_INTERFACE_MODE_RGMII,
        .maxSpeed = 1000,
        .phyAddr = 0,                        /* PHY address */
        .extClk = false,                     /* true if clock input is provided by PHY */
        .resetGpioBank = GPIO3,              /* PHY reset pin */
        .resetGpioNum = GPIO_PIN_A0,
        .resetDelayMs = { 0, 20, 100 },      /* PHY reset timing */
        .txDelay = 0x3C,
        .rxDelay = 0,
    },
};
/* Configure the GMAC0_IRQn interrupt in the interrupt table */
static struct GIC_AMP_IRQ_INIT_CFG irqsConfig[] = {
/* TODO: Config the irqs here. * GIC version: GICv2 * The priority higher than 0x80 is non-secure interrupt. */
    GIC_AMP_IRQ_CFG_ROUTE(GMAC0_IRQn, 0xd0, CPU_GET_AFFINITY(0, 0)),
};
```

#### 8.4.2 RTスレッド {#842-rt-thread}

設定の説明: Menuconfig エントリ:

```text
RT-Thread rockchip RK3562 drivers  --->
    Enable GMAC  --->
    [*] Enable GMAC
    [*]   Enable GMAC0
RT_USING_GMAC=y          /* Enable GMAC configuration */
RT_USING_GMAC0=y         /* Enable GMAC0 configuration */
```

RT-Thread の GMAC は主に次のステップに分かれています。

1. IOMUX の構成

2. rockchip_eth_configテーブルの設定

3. 割込みテーブルのGMAC0_IRQn割込みの設定(SMPシステムでは不要)

RK3562を例に挙げる:

```text
/* Configure IOMUX */
RT_WEAK void gmac0_m0_iomux_config(void)
{
    /* GMAC0 iomux */
    HAL_PINCTRL_SetIOMUX(GPIO_BANK3,
                         GPIO_PIN_A0 | /* RGMII_RSTn */
                         GPIO_PIN_A1,  /* RGMII_INT/PMEB_M0 */
                         PIN_CONFIG_MUX_FUNC0);
    HAL_GPIO_SetPinDirection(GPIO3, GPIO_PIN_A1, GPIO_IN);
    HAL_GPIO_SetPinDirection(GPIO3, GPIO_PIN_A0, GPIO_OUT);
    HAL_GPIO_SetPinLevel(GPIO3, GPIO_PIN_A0, GPIO_HIGH);
    HAL_PINCTRL_SetIOMUX(GPIO_BANK3,
                         GPIO_PIN_D4 | /* RGMII_TXD2_M0 */
                         GPIO_PIN_D5 | /* RGMII_TXD3_M0 */
                         GPIO_PIN_D6 | /* RGMII_TXCLK_M0 */
                         GPIO_PIN_D7,  /* RGMII_RXD2_M0 */
                         PIN_CONFIG_MUX_FUNC2);
    HAL_PINCTRL_SetIOMUX(GPIO_BANK4,
                         GPIO_PIN_A0 | /* RGMII_RXD3_M0 */
                         GPIO_PIN_A1 | /* RGMII_RXCLK_M0 */
                         GPIO_PIN_A2 | /* RGMII_TXD0_M0 */
                         GPIO_PIN_A3 | /* RGMII_TXD1_M0 */
                         GPIO_PIN_A4 | /* RGMII_TXEN_M0 */
                         GPIO_PIN_A5 | /* RGMII_RXD0_M0 */
                         GPIO_PIN_A6 | /* RGMII_RXD1_M0 */
                         GPIO_PIN_A7 | /* RGMII_RXDV_M0 */
                         GPIO_PIN_B1 | /* ETH_CLK_25M_OUT_M0 */
                         GPIO_PIN_B2 | /* RGMII_MDC_M0 */
                         GPIO_PIN_B3 | /* RGMII_MDIO_M0 */
                         GPIO_PIN_B7,  /* RGMII_CLK_M0 */
                         PIN_CONFIG_MUX_FUNC2);
}
/* Configure the rockchip_eth_config table */
const struct rockchip_eth_config rockchip_eth_config_table[] =
{
    {
        .halDev = &g_gmac0Dev,
        .mode = PHY_INTERFACE_MODE_RGMII,
        .maxSpeed = 1000,
        .phyAddr = 0,                        /* PHY address */
        .extClk = false,                     /* true if clock input is provided by PHY */
        .resetGpioBank = GPIO3,              /* PHY reset pin */
        .resetGpioNum = GPIO_PIN_A0,
        .resetDelayMs = { 0, 20, 100 },      /* PHY reset timing */
        .txDelay = 0x3C,
        .rxDelay = 0,
    },
};
```

RT-Thread は LWIP のサポートを提供します。LWIP は、対応する機能サポートを開いて scons --menuconfig を通じて有効にできます。

メニュー構成エントリ:

```text
RT-Thread Components  --->
    Network  --->
    [*] LwIP: light weight TCP/IP stack  --->
    --- LwIP: light weight TCP/IP stack
    [ ]   Use LwIP local version only (NEW)
    LwIP version (LwIP v2.0.3)  --->
    [ ]   IPV6 protocol (NEW)
    (4)   Memory alignment (NEW)
    [*]   IGMP protocol (NEW)
    -*-   ICMP protocol
    [ ]   SNMP protocol (NEW)
    [*]   Enable DNS for name resolution (NEW)
    [*]   Enable alloc IP address through DHCP (NEW)
    (1)     SOF broadcast (NEW)
    (1)     SOF broadcast recv (NEW)
    Static IPv4 Address  --->
NETDEV_USING_PING=y
RT_USING_LWIP=y
RT_USING_LWIP203=y
RT_USING_LWIP_VER_NUM=0x20003
RT_LWIP_MEM_ALIGNMENT=4
RT_LWIP_IGMP=y
RT_LWIP_ICMP=y
RT_LWIP_DNS=y
#Enable DHCP, static IP does not need to be configured
RT_LWIP_DHCP=y
IP_SOF_BROADCAST=1
IP_SOF_BROADCAST_RECV=1
/* Static IPv4 Address */
RT_LWIP_IPADDR="XXX.XXX.XXX.XXX"
RT_LWIP_GWADDR="XXX.XXX.XXX.XXX"
RT_LWIP_MSKADDR="XXX.XXX.XXX.XXX"
RT_LWIP_UDP=y
RT_LWIP_TCP=y
RT_LWIP_RAW=y
RT_MEMP_NUM_NETCONN=8
RT_LWIP_PBUF_NUM=16
RT_LWIP_RAW_PCB_NUM=4
RT_LWIP_UDP_PCB_NUM=4
RT_LWIP_TCP_PCB_NUM=4
RT_LWIP_TCP_SEG_NUM=40
RT_LWIP_TCP_SND_BUF=8196
RT_LWIP_TCP_WND=8196
RT_LWIP_TCPTHREAD_PRIORITY=10
RT_LWIP_TCPTHREAD_MBOX_SIZE=8
RT_LWIP_TCPTHREAD_STACKSIZE=1024
RT_LWIP_ETHTHREAD_PRIORITY=12
RT_LWIP_ETHTHREAD_STACKSIZE=1024
RT_LWIP_ETHTHREAD_MBOX_SIZE=8
LWIP_NETIF_STATUS_CALLBACK=1
LWIP_NETIF_LINK_CALLBACK=1
SO_REUSE=1
LWIP_SO_RCVTIMEO=1
LWIP_SO_SNDTIMEO=1
LWIP_SO_RCVBUF=1
LWIP_SO_LINGER=0
LWIP_NETIF_LOOPBACK=0
RT_LWIP_USING_PING=y
```

ping を有効にした後、まずネットワーク ケーブルが接続されていることを確認して接続を確認し、次のように「ping」コマンドで操作を続行します。

```text
## Chapter-8 Successful network connection log information
[(1)3.357.573] e0: 100M
[(1)3.357.592] e0: full duplex
[(1)3.357.610] e0: flow control off
[(1)3.357.811] e0: link up.
## Chapter-8 Sending ping packets to the gateway and execution results
msh >ping 192.168.31.1
[(1)52.351.270] 60 bytes from 192.168.31.1 icmp_seq=0 ttl=64 time=0 ms
[(1)53.355.786] 60 bytes from 192.168.31.1 icmp_seq=1 ttl=64 time=0 ms
[(1)54.361.215] 60 bytes from 192.168.31.1 icmp_seq=2 ttl=64 time=0 ms
[(1)55.366.645] 60 bytes from 192.168.31.1 icmp_seq=3 ttl=64 time=0 ms
```

#### 8.4.3 カーネル {#843-kernel}

Kernel GMAC の詳しい使用方法については、ドキュメント「Rockchip_Developer_Guide_Linux_GMAC_Mode_Configuration_CN.pdf」を参照してください。

Linux + RT_Thread を使用して、RT_Thread の下で GMAC を利用している場合、カーネルは DTS で対応する GMAC を無効にし、 GMAC クロックを宣言する必要があります。 RK3562 を例に挙げる:

```text
/ {
       rockchip_amp: rockchip-amp {
           compatible = "rockchip,amp";
           clocks = <&cru FCLK_BUS_CM0_CORE>, <&cru CLK_BUS_CM0_RTC>,
           # GMAC clock declaration
           <&cru PCLK_GMAC>, <&cru ACLK_GMAC>, <&cru CLK_GMAC_125M_CRU_I>,
           <&cru CLK_GMAC_50M_CRU_I>, <&cru CLK_GMAC_ETH_OUT2IO>,
           <&cru SCLK_UART7>, <&cru PCLK_UART7>, <&cru PCLK_TIMER>,
           <&cru CLK_TIMER4>, <&cru CLK_TIMER5>;
           pinctrl-names = "default";
           pinctrl-0 = <&uart7m1_xfer>;
           amp-cpu-aff-maskbits = /bits/ 64 <0x0 0x1 0x1 0x2 0x2 0x4 0x3 0x8>;
           amp-irqs = /bits/ 64 <GIC_AMP_IRQ_CFG_ROUTE(147, 0xd0, CPU_GET_AFFINITY(3, 0))
                             # GMAC interrupt configuration
                             GIC_AMP_IRQ_CFG_ROUTE(105, 0xd0, CPU_GET_AFFINITY(3, 0))>;
           status = "okay";
        };
&gmac0 {
       status = "disabled";
};
```

### 8.5 PCIE {#85-pcie}

ベアメタルまたはRT_Thread環境で、次の基本機能のみがサポートされています。

コントローラレジスタへのアクセス

主にバーおよび CFG スペースを含む周辺機器への CPU アクセス

uDMA転送

INTx レガシー割り込み

#### 8.5.1 HAL / RT スレッド {#851-hal--rt-thread}

テストコードのパスはhal/test/hal/test_pcie.cです

詳細は、ドキュメントのhal/doc/guides/Rockchip_User_Guide_HAL_PCIe_CN.mdを参照してください。

### 8.6 CPU キャッシュ ECC {#86-cpu-cache-ecc}

RK3568プラットフォームは、キャッシュECC機能をサポートしており、単一ビットエラーを検出し修正したり、検出したりする機能で二重ビットエラーを修正したりすることができます。また、機能検証のためのエラーの手動追加もサポートします。

#### 8.6.1 RTスレッド {#861-rt-thread}

キャッシュ ECC 操作は安全な環境で行う必要があり、顧客による評価が必要です。詳しい操作や設定についてはドキュメント「Rockchip_Developer_Guide_RT-Thread_CacheECC_EN.pdf」を参照してください。

### 8.7 DDR ECC {#87-ddr-ecc}

RK3568 プラットフォームは DDR ECC（Sideband ECC）に対応し、SEC/DED によって DDR データのエラーを検出・訂正できます。1 ビットエラーは検出・訂正できます。2 ビットエラーは検出して記録できますが、訂正はできません。また、機能検証用にエラーを手動で注入する機能もあります。

#### 8.7.1 HAL {#871-hal}

HAL の詳細な操作と設定については、ドキュメント「Rockchip_Developer_Guide_HAL_DDR_ECC_EN.pdf」を参照してください。

#### 8.7.2 カーネル {#872-kernel}

Linux での詳細な操作と構成については、Rockchip-Developer-Guide-DDR-CN.pdf というドキュメントを参照してください。

## 9. . Chapter-9 デバッグ {#9-chapter-9-debugging}

### 9.1 シリアルポートのデバッグ {#91-serial-port-debugging}

Rockchip マルチコア異種システムのデフォルトのシリアル デバッグ ポート構成は次のとおりです。

| ボーレート | データビット | ストップビット | パリティ | フロー制御 |
| --- | --- | --- | --- | --- |
| 1500000 | 8 | 1 | なし | なし |

関連セクション: 第 8 章 コンパイル設定

#### 9.1.1 U-Boot ブート出力 {#911-u-boot-boot-output}

たとえば、Rockchipマルチコアの異種系ブートのとき、RK3562を服用すると、ファームウェアのRAMがCPU3のアドレスをロードするのは0x01800000です。

```text
AMP: Brought up cpu[3] with state 0x10, entry 0x01800000 ...OK
```

#### 9.1.2 RK HAL ブート出力 {#912-rk-hal-boot-output}

```text
*****************************************
  Hello RK3562 Bare-metal using RK_HAL!
       Rockchip Electronics Co.Ltd
              CPI_ID(3)
*****************************************
[(3)0.671.983] CPU(3) Initial OK!
```

#### 9.1.3 RT スレッドのブート出力 {#913-rt-thread-boot-output}

```text
 \ | /
- RT -     Thread Operating System
 / | \     4.1.1 build Apr 12 2024 20:28:35
 2006 - 2022 Copyright by RT-Thread team
```

### 9.2 OpenOCD を使用した AP のデバッグ {#92-ap-debugging-with-openocd}

AP は OpenOCD を使用したデバッグをサポートしています。デバッグに使用されるハードウェア ツールは、Rockchip によって設計された JTAG ミニ ボードです。シングルステップ実行、ブレークポイント トレース、データ監視、レジスタ/メモリ ダンプなどの一般的な機能をサポートします。詳細については、「JTAG および SWD 接続の開発とデバッグ」を参照してください。

#### 9.2.1 Windows環境のセットアップ {#921-setting-up-a-windows-environment}

##### 9.2.1.1 ソフトウェアのインストール {#9211-software-installation}

1. OpenOCD 開発環境をインストールする

OpenOCD開発パッケージはopenocd_eclipse-2020-09.zipです。 圧縮されたファイルを指定されたディレクトリに抽出します。 RK 圧縮パッケージディレクトリ:

```text
.
├── eclipse-workspace        # Workspace directory, Eclipse has set the workspace directory to this folder by default
├── OpenOCD                  # OpenOCD related files
│   ├── bat                  # Windows batch files, double-click to connect to the SoC directly
│   ├── bin                  # Contains openocd.exe and *gdb.exe
│   ├── doc                  # Driver installation documentation and usage documentation
│   └── tcl                  # Script files
└── SVD                      # Mainly used to view SoC registers
```

2. Eclipseの実行に必要なJREツールキットをインストールします。

JREツールキットは、ダウンロードした材料パッケージディレクトリーにある / 環境設定ソフトウェア/jdk_8.0.1310.11_64.exe 。詳細なインストールと構成手順については、ダウンロードした材料パッケージのドキュメントRockchip_Developer_Guide_GNU_MCU_Eclipse_OpenOCD_CN.pdfを参照してください。

3. JTAGドライバーをインストールする

JTAG ドライバーは、ダウンロードしたマテリアル パッケージ ディレクトリの /Environment Setup Software/zadig-2.7.exe にあります。インストールと設定の詳細な手順については、ダウンロードしたマテリアル パッケージ内のドキュメント Rockchip_Developer_Guide_FT232H_USB2JTAG.pdf を参照してください。

##### 9.2.1.2 ハードウェア接続 {#9212-hardware-connection}

FT232HはUSBインターフェイスを通してコンピュータと通信し、JTAGおよびSWDのための拡張機能を提供することができる「未来の技術装置インターナショナル株式会社」からのSoCです。

![オリジナルRockchipAMPイラスト:9.2.1.2ハードウェア接続 — 125](/docs/rockchip-amp/assets/en-p125-fig01.webp)

FT232Hミニボードは、上の図に示されています。

LEDインジケータライト、LED1:パワーインジケータ; LED2:オフ:接続されていない、点滅:接続; LED3:現時点で未定義

ARM 20PIN JTAG インターフェース

USBインターフェース：TYPECインターフェースとmini USBインターフェースの2種類があります

ディップスイッチ

SWDモード時、1、3、5オフ、2、4、6オン

JTAG モードでは、1、3、5 がオン、2、4、6 がオフ

ピンヘッダー、VCC、TCS、TCK、GND、フライングワイヤでボードに接続可能

ピンヘッダー、3.3V、VCCIO、1.8V。ジャンパーで VCCIO から3.3V または 1.8V に接続できます。これを接続する必要があります。接続しない場合、JTAG 通信は失敗します。

#### 9.2.2 使用例 {#922-usage-example}

RK3562を例にとらえ、OpenOCD開発環境の設定を行います。

1. ドキュメント「Rockchip_Developer_Guide_GNU_MCU_Eclipse_OpenOCD_CN.pdf」を参照して、ターゲットSoCのコンフィグレーションアイテムを作成します。

2. eclipse.exe を実行して「デバッグ構成」項目に入り、「デバッガー」タブを開いて、「構成オプション」項目に以下を追加します。

```text
-c "set SMPMASK 0x8"                   # 0x8 represents CPU3, configure CPU3 to run
RT_Thread
-r rk3562                              # Specify the SoC
-c "cpu3 configure -rtos RT_Thread"    # Specify CPU3 to run RT_Thread
-c "adapter speed 15000"               # JTAG TCK rate, unit KHz
```

![オリジナルRockchipAMPイラスト: 9.2.2 使用例 — 126](/docs/rockchip-amp/assets/en-p126-fig01.webp)

3. 「デバッグ構成」設定項目を入力し、ソースタブを開き、「パスマッピング:新規マッピング」項目を編集し、RK356x AMP SDKのプロジェクトパスを追加または変更します。

```text
<AMP_SDK>/hal/         # Project path for GCC compilation
D:<AMP_SDK>\hal        # Project path for source code debugging tracking under Windows
```

![オリジナルRockchipAMPイラスト: 9.2.2 使用例 — 126](/docs/rockchip-amp/assets/en-p126-fig02.webp)

上記の2つのパスは、実際には同じです, &lt;AMP_SDK&gt;/rk3562/hal/は、シンボルテーブル解像度に必要なパス情報です. D:&lt;AMP_SDK&gt;\hal\は、Windows下プロジェクトソースコードをロードするためのパスです. また、開発ボードにダウンロードしたファームウェアがデバッグコードと一致していることを保証する必要があります.

4. 上記の設定が完了したら、「デバッグ設定」の「デバッグ」ボタンをクリックしてデバッグを開始します。この時点で、デバッグ情報が「デバッガー コンソール」ウィンドウに表示されます。

![オリジナルRockchipAMPイラスト: 9.2.2 使用例 — 127](/docs/rockchip-amp/assets/en-p127-fig01.webp)

コンソール ウィンドウで、次のコマンドを使用して 4 つの CPU の *.elf ファイルをそれぞれ追加します。

```text
    # ......
    For help, type "help".
    Type "apropos word" to search for commands related to "word".
    # ......
    add-symbol-file D:/rk3562/hal/project/rk3562/GCC/0_TestDemo.elf
    add-symbol-file D:/rk3562/hal/project/rk3562/GCC/1_TestDemo.elf
    add-symbol-file D:/rk3562/hal/project/rk3562/GCC/2_TestDemo.elf
    add-symbol-file D:/rk3562/hal/project/rk3562/GCC/3_TestDemo.elf
```

### 9.3 Ozone を使用した MCU デバッグ {#93-mcu-debugging-with-ozone}

#### 9.3.1 Windows環境のセットアップ {#931-setting-up-the-windows-environment}

Ozone ツールは、便利なグラフィカル インターフェイスを備えた一般的に使用される組み込みデバッグ ツールです。 J-Link ハードウェアの助けを借りて、コードのリアルタイム追跡、ステップバイステップ実行、およびマルチブレークポイントトリガー機能を実現できます。公式ウェブサイト: Ozone – パフォーマンス アナライザー (segger.com)。公式では商用利用ライセンスと非商用利用ライセンスの2つのモードを提供しています。ユーザーは合法的な使用を保証するために、実際のニーズに応じて適切なライセンス モードを選択する必要があります。

![オリジナルRockchipAMPイラスト: 9.3.1 Windows環境の設定 — 128](/docs/rockchip-amp/assets/en-p128-fig01.webp)

RK3562を例に挙げる:

1. J-Linkデバイスとデバッグボードを接続し、Ozoneソフトウェアを開きます。デフォルトでは、プロジェクト構成オプションがポップアップ表示されます。または、「ファイル」->「新規」->「新規プロジェクトウィザード」をクリックします。

![元のRockchipAMPイラスト: 9.3.1 Windows環境の設定 — 129](/docs/rockchip-amp/assets/en-p129-fig01.webp)

![オリジナルRockchipAMPイラスト: 9.3.1 Windows環境の設定 — 130](/docs/rockchip-amp/assets/en-p130-fig01.webp)

赤いボックスで接続されている J-Link デバイスを選択します。

![オリジナルRockchipAMPイラスト: 9.3.1 Windows環境の設定 — 131](/docs/rockchip-amp/assets/en-p131-fig01.webp)

![オリジナルRockchipAMPイラスト: 9.3.1 Windows環境の設定 — 132](/docs/rockchip-amp/assets/en-p132-fig01.webp)

2. ターゲット ファイルをロードする: Ozone のロード機能を使用して、ターゲット ファイル (通常は生成された実行可能ファイル) をデバッガーにロードします。 RK HAL コード リポジトリが Linux 環境にあり、Ozone デバッグ ツールが Windows 環境にインストールされている場合は、最初に Linux パスを Windows システムのネットワーク ディスクにマッピングする必要があります。たとえば、Linux システムの「/home/xxx」を Windows システムの「Z:」にマッピングします。次に、Ozone ソフトウェア インターフェイスの左下隅で、コマンド ラインで次のコマンドを使用してプロジェクト パスをマッピングします。パラメータ「/home/xxx」は Windows にマウントされた Linux パス、「Z:」は対応する Windows パスです。

```text
Project.AddPathSubstitute "/home/xxx" "Z:"
```

この一連の操作を完了すると、次のような Ozone インターフェースが得られます。

![オリジナルRockchipAMPイラスト: 9.3.1 Windows環境の設定 — 133](/docs/rockchip-amp/assets/en-p133-fig01.webp)

赤いボックス内のボタンはデバッグ スイッチで、段階的なデバッグ機能を実現したり、デバッグ用にコード ウィンドウにブレークポイントを直接追加したりできます。

## 日 時 Chapter-10 デモ {#10-chapter-10-demos}

### 10.1 パフォーマンステスト {#101-performance-testing}

#### 10.1.1 整数のパフォーマンステスト {#1011-integer-performance-testing}

CoreMark は、CPU パフォーマンスを評価するために使用されるベンチマーク プログラムであり、一般的にプロセッサーの整数計算パフォーマンスを測定するために使用されます。 Coremark を実行すると単一の数値スコアが生成されるため、ユーザーはさまざまなプロセッサをすばやく比較できます。組み込みシステムのマイクロコントローラー (MCU) と中央処理装置 (CPU) のパフォーマンスを測定するために使用されます。次の表は、さまざまなプラットフォームの Coremark テスト データをまとめたものです。

| プロセッサー | RK3568 AP ハラール | RK3562 AP ハラール | RK3562マイコン | RK3576マイコン |
| --- | --- | --- | --- | --- |
| クロック周波数 | 816MHz | 816MHz |  |  |
| 操作モード | DDR4 1560MHZ | DDR4 1332MHZ |  |  |
| キャッシュ | 有効 | 有効 |  |  |
| TCM | なし | なし |  |  |
| コアマーク | 3273 | 2387 |  |  |
| コアマーク/MHz | 4.0 | 2.92 |  |  |

ベアメタルのテスト方法は次のとおりです。

次のマクロ スイッチを開いてテスト コードを有効にします。

コードパス: hal/project/rkxxx/src/main.c

```text
-//#define TEST_DEMO
+#define TEST_DEMO
```

コードパス: hal/project/rkxxx/src/test_demo.c

```text
-//#define PERF_TEST
+#define PERF_TEST
```

コードパス: /hal/middleware/benchmark/benchmark

```text
INCLUDES += -I"$(BENCHMARK_PATH)" -I"$(BENCHMARK_PATH)/coremark" -
I"$(BENCHMARK_PATH)/coremark/barebones" SRC_DIRS += $(BENCHMARK_PATH)
$(BENCHMARK_PATH)/coremark $(BENCHMARK_PATH)/coremark/barebones
```

コードパス: /hal/middleware/benchmark/benchmark.h

```text
#define HAL_BENCHMARK_COREMARK
//#define HAL_BENCHMARK_LINPACK
//#define HAL_BENCHMARK_TINYMEMBENCH
```

#### 10.1.2 浮動小数点のパフォーマンステスト {#1012-floating-point-performance-testing}

浮動小数点演算のパフォーマンスをテストするには、Linpack を使用します。 Linpack テストの主な指標は、システムが 1 秒あたりに実行できる浮動小数点演算の数を表す 1 秒あたりの浮動小数点演算 (FLOPS) です。通常、MFLOPS (1 秒あたり 100 万回の浮動小数点演算) で測定されます。次の表は、さまざまなプラットフォームの Linpack テスト データをまとめたものです。

| プロセッサー | RK3568 AP ハラール | RK3562 AP ハラール | RK3562マイコン | RK3576マイコン |
| --- | --- | --- | --- | --- |
| クロック周波数 | 816MHz | 816MHz |  |  |
| 操作モード | DDR4 1560MHZ | DDR4 1332MHZ |  |  |
| キャッシュ | 有効 | 有効 |  |  |
| TCM | なし | なし |  |  |
| リンパック MFLOPS | 154.7 | 79.38 |  |  |

ベアメタル端のテスト方法は次のとおりです。

以下のマクロスイッチをオンにしてテストコードを有効にします。

コードパス: hal/project/rkxxx/src/main.c

```text
-//#define TEST_DEMO
+#define TEST_DEMO
```

コードパス: hal/project/rkxxx/src/test_demo.c

```text
-//#define PERF_TEST
+#define PERF_TEST
```

コードパス: /hal/middleware/benchmark/benchmark.mk

```text
INCLUDES += -I"$(BENCHMARK_PATH)" -I"$(BENCHMARK_PATH)/linpack" SRC_DIRS +=
$(BENCHMARK_PATH) $(BENCHMARK_PATH)/linpack
```

コードパス: /hal/middleware/benchmark/benchmark.h

```text
//#define HAL_BENCHMARK_COREMARK
#define HAL_BENCHMARK_LINPACK
//#define HAL_BENCHMARK_TINYMEMBENCH
```

#### 10.1.3 メモリのテスト {#1013-memory-testing}

RTOS / ベアメタルは tinymembench を利用してメモリのパフォーマンスをテストします。 Tinymembench は、コンピューター システムのメモリ パフォーマンスを評価するために設計された簡単なメモリ ベンチマーク ツールです。メモリ帯域幅、レイテンシ、ランダム アクセス パフォーマンスなどの主要な指標を評価します。次の表は、さまざまなプラットフォームでの tinymembench テストのデータをまとめたものです。

| プロセッサー | RK3568 AP ハラール | RK3562 AP ハラール | RK3562マイコン | RK3576マイコン |
| --- | --- | --- | --- | --- |
| クロック速度 | 816MHz | 816MHz |  |  |
| 操作モード | DDR4 1560MHZ | DDR4 1332MHZ |  |  |
| キャッシュ | 有効 | 有効 |  |  |
| TCM | なし | なし |  |  |
| 記憶帯域幅テスト | 下記の詳細情報をご覧ください。 | なし |  |  |
| 記憶潜在能力テスト | 下記の詳細情報をご覧ください。 | なし |  |  |

RK3568 AP HALデータ

```text
==========================================================================
== Memory bandwidth tests                                               ==
==                                                                      ==
== Note 1: 1MB = 1000000 bytes                                          ==
== Note 2: Results for 'copy' tests show how many bytes can be          ==
==         copied per second (adding together read and written           == ==         bytes would have provided twice higher numbers)              ==
== Note 3: 2-pass copy means that we are using a small temporary buffer ==
==         to first fetch data into it, and only then write it to the   ==
==         destination (source -> L1 cache, L1 cache -> destination)    ==
== Note 4: If sample standard deviation exceeds 0.1%, it is shown in    ==
==         brackets                                                     ==
==========================================================================
 C copy backwards                                     :   1673.8 MB/s
 C copy backwards (32 byte blocks)                    :   1687.0 MB/s
 C copy backwards (64 byte blocks)                    :   1673.8 MB/s
 C copy                                               :   1920.2 MB/s
 C copy prefetched (32 bytes step)                    :   1563.7 MB/s
 C copy prefetched (64 bytes step)                    :   1941.1 MB/s (0.1%)
 C 2-pass copy                                        :    995.7 MB/s
 C 2-pass copy prefetched (32 bytes step)             :   1036.3 MB/s
 C 2-pass copy prefetched (64 bytes step)             :   1007.0 MB/s
 C fill                                               :   3297.4 MB/s
 C fill (shuffle within 16 byte blocks)               :   3297.4 MB/s
 C fill (shuffle within 32 byte blocks)               :   3297.4 MB/s
 C fill (shuffle within 64 byte blocks)               :   3292.3 MB/s
 ---
 standard memcpy                                      :   1165.1 MB/s
 standard memset                                      :   3322.9 MB/s
 ---
 ARM fill (STM with 8 registers)                      :   3343.7 MB/s
 ARM fill (STM with 4 registers)                      :   3322.9 MB/s
==========================================================================
== Memory latency test                                                  ==
==                                                                      ==
== Average time is measured for random memory accesses in the buffers   ==
== of different sizes. The larger is the buffer, the more significant   ==
== are relative contributions of TLB, L1/L2 cache misses and SDRAM      ==
== accesses. For extremely large buffer sizes we are expecting to see   ==
== page table walk with several requests to SDRAM for almost every      ==
== memory access (though 64MiB is not nearly large enough to experience == == this effect to its fullest).                                         ==
==                                                                      ==
== Note 1: All the numbers are representing extra time, which needs to  ==
==         be added to L1 cache latency. The cycle timings for L1 cache ==
==         latency can be usually found in the processor documentation. ==
== Note 2: Dual random read means that we are simultaneously performing ==
==         two independent memory accesses at a time. In the case if    ==
==         the memory subsystem can't handle multiple outstanding       ==
==         requests, dual random read has the same timings as two       ==
==         single reads performed one after another.                    ==
==========================================================================
block size : single random read / dual random read
      1024 :    0.0 ns          /     0.0 ns
      2048 :    0.0 ns          /     0.0 ns
      4096 :    0.0 ns          /     0.0 ns
      8192 :    0.0 ns          /     0.0 ns
     16384 :    0.0 ns          /     0.0 ns
     32768 :   11.2 ns          /     0.3 ns
     65536 :   22.4 ns          /    32.7 ns
    131072 :   33.3 ns          /    43.9 ns
    262144 :   39.4 ns          /    47.2 ns
    524288 :   48.8 ns          /    56.1 ns
   1048576 :  176.3 ns          /   253.8 ns
   2097152 :  240.5 ns          /   317.2 ns
   4194304 :  272.0 ns          /   339.1 ns
   8388608 :  285.9 ns          /   328.5 ns
```

ベアメタルのテスト方法は次のとおりです。

次のマクロ スイッチを開いてテスト コードを有効にします。

コードパス: hal/project/rkxxx/src/main.c

```text
-//#define TEST_DEMO
+#define TEST_DEMO
```

コードパス: hal/project/rkxxx/src/test_demo.c

```text
-//#define PERF_TEST
+#define PERF_TEST
```

コードパス: /hal/middleware/benchmark/benchmark.mk

```text
INCLUDES += -I"$(BENCHMARK_PATH)" -I"$(BENCHMARK_PATH)/tinymembench" SRC_DIRS +=
$(BENCHMARK_PATH) $(BENCHMARK_PATH)/tinymembench
```

コードパス: /hal/middleware/benchmark/benchmark.h

```text
//#define HAL_BENCHMARK_COREMARK
//#define HAL_BENCHMARK_LINPACK
#define HAL_BENCHMARK_TINYMEMBENCH
```

#### 10.1.4 割り込み応答時間のテスト {#1014-interrupt-response-time-testing}

テストには、HAL の組み込み割り込み遅延テスト デモを使用します。割り込み応答遅延とは、割り込みイベントの発生からシステムが割り込み処理を開始するまでの時間間隔を指し、コンピュータ システムの割り込み処理のパフォーマンスを評価するために使用されるテスト方法です。次の表は、さまざまなプラットフォームの割り込み応答遅延テストのデータをまとめたものです。

| プロセッサー | RK3568 AP ハラール | RK3562 AP ハラール | RK3562マイコン | RK3576マイコン |
| --- | --- | --- | --- | --- |
| クロック周波数 | 816MHz | 816MHz |  |  |
| 操作モード | DDR4 1560MHZ | DDR4 1332MHZ |  |  |
| キャッシュ | 有効 | 有効 |  |  |
| TCM | なし | なし |  |  |
| イラクラテンシーテスト | 平均値 = 3.42 us max = 4.13 us min = 3.21 us | 平均値 = 1.543296 us max = 2.916667 us min = 0.875000 us |  |  |

ベアメタル端のテスト方法は次のとおりです。

ベアメタル システムで割り込み遅延応答データをテストするには、次のマクロ スイッチを有効にする必要があります。

hal/project/rkxxx/src/main.c

```text
-//#define TEST_DEMO
+#define TEST_DEMO
```

hal/project/rkxxx/src/test_demo.c

```text
-//#define IRQ_LATENCY_TEST
+#define IRQ_LATENCY_TEST
```

### 10.2 リアルタイムパフォーマンスデモ {#102-real-time-performance-demo}

RK3568プラットフォームを例にとらえ、このデモでは、AMPソリューションのLinuxオペレーティングシステムとRTOSのリアルタイムパフォーマンスを示しています。 このプレゼンテーションを通じて、AMPソリューションの実時間データ処理における機能の理解、および関連する機能やツールの理解が容易になります。

#### 10.2.1 試験方法 {#1021-test-method}

Linux システムは、cyclictest ツールを利用してシステムの応答時間と遅延を評価します。 cyclictest ツールは、Linux ディストリビューションのソフトウェア リポジトリまたは cyclictest の公式 Web サイトからダウンロードしてインストールできます。

RTOS は、システム応答時間とレイテンシを評価するために、割込みレイテンシーテストを採用しています。 事例コードパス:hal/project/rk3568/src/test_demo.c

#### 10.2.2 テストの原則 {#1022-testing-principle}

テストの原則には、固定ループ時間で動作する 1 つ以上のリアルタイム スレッドの作成が含まれます。各スレッドは各サイクルの時間を記録し、実際のループ時間と偏差を計算します。これにより、システムの応答時間と遅延の測定が可能になります。

#### 10.2.3 テスト結果 {#1023-test-results}

テストでは、各サイクルの現在の遅延時間と最大遅延時間などを含む結果が出力されます。テスト結果は次の図に示されています。

![オリジナルRockchipAMPイラスト: 10.2.3 試験結果 — 140](/docs/rockchip-amp/assets/en-p140-fig01.webp)

テストの出力には、次の例のようないくつかの重要な指標が含まれています。

Min: 測定された最小サイクル時間。

Avg: 測定された平均サイクル時間。

Max: 測定された最大サイクル時間。

Now: 現在の時刻値を記録します。

発生: 遅延時間間隔が発生した回数を記録します。

私たちのレイテンシー: 遅延時間の間隔

これらの指標は、システムのリアルタイム パフォーマンスを評価するために使用できます。最大遅延時間が小さいほど、システムのリアルタイム パフォーマンスは向上します。

## 11.11.11 Chapter-11 付録 {#11-chapter-11-appendix}

### 11.1 用語と解釈 {#111-terms-and-interpretation}

```text
Definition
```

| 略語 | フルネーム | 定義 |
| --- | --- | --- |
| リリース | 汎用マルチプロセッシングを開く | オープンソースの非対称マルチプロセスシステム |
| AMP | 対称マルチ処理 | 対称マルチプロセスシステム |
| HAL | ハードウェア抽象化層 | ハードウェア抽象化層 |
| ベアメタル | ベアメタル | ベアメタル開発のためのハードウェア抽象化レイヤーに基づく開発ライブラリ。 |
| メールボックス | メールボックス | CPU と MCU コアが書き込み操作で生成された割込みを介して互いに通信できるようにするシンプルな APB 周辺機器。 |
| RPMsg | リモート・プロセッサのメッセージング | マルチコアプロセッサーにおけるインターコア通信のためのプロトコル。 |
| RTOS | リアルタイムのオペレーティング システム | リアルタイムアプリケーション向けに、イベントにタイムリーな対応を必要とするオペレーティングシステムです。 |
| RTT | RTスレッド | 中国のオープンソースコミュニティが主体的に開発したオープンソースのリアルタイムオペレーティングシステムです。 |
| SDK | ソフトウェア開発キット | 特定のソフトウェアパッケージ用のアプリケーションの作成を可能にするソフトウェア開発ツールのセット。 |
| Linux | Linux | 無料のオープンソースの Unix 風のオペレーティング システム。 |
| カーネル | Linuxカーネル | Linux のオペレーティング システムの中心部分は、コンピュータのハードウェアリソースの管理と基本的なシステム サービスを提供することを担当します。 |
| ハイパーバイザー | 仮想マシンモニター | 仮想マシンを作成および実行するソフトウェア、ファームウェア、またはハードウェア。これにより、物理的なハードウェアリソースを共有できます。 |
| ジェイハウス | ジェイハウス | 工業用グレードのアプリケーションを作成するために設計された小さなハイパーバイザー。 |

### 11.2 文書索引 {#112-document-index}

```text
Reference Document
```

| 参考資料 | 説明 | ドキュメントパス |
| --- | --- | --- |
| Rockchip_Developer_Guide_FT232H_USB2JTAG.pdf | FHT232ミニボードの紹介 | openocd_eclipse-2020- 09/RK\OpenOCD\doc |
| Rockchip_Developer_Guide_GNU_MCU_Eclipse_OpenOCD_CN.pdf | OpenOCD の使用方法 | openocd_eclipse-2020- 09/RK\OpenOCD\doc |
| Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdf | Uボット開発ドキュメント | docs\cn\Common\UBOOT |
| Rockchip_Developer_Guide_Linux_AB_System_CN.pdf | AB デュアルパーティションの説明 | docs\cn\Common\UBOOT |
| Rockchip_Developer_Guide_SDMMC_SDIO_eMMC_CN.pdf | eMMCの使用法の指示 | docs\cn\Common\MMC |
| Rockchip_Developer_Guide_UART_CN.pdf | UART の使用手順 | docs\cn\Common\UART |
| Rockchip_Developer_Guide_RT-Thread_SPIFLASH_CN.pdf | SPI フラッシュの使用説明書 | docs\cn\Common\NVM |

{% endraw %}
