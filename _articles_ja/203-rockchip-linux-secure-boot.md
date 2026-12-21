---
title: RockchipLinuxセキュアブート開発者ガイド
description: RockchipLinuxセキュアブート開発者ガイド — V4.1.1 / V4.0.0
excerpt: RockchipLinuxセキュアブート開発者ガイド
translation_key: 203-rockchip-linux-secure-boot
slug: 203-rockchip-linux-secure-boot
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: system
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- セキュアブート
- AVB
- FIT
- TEE
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipLinuxセキュアブート開発者ガイド

RK-KF-YF-379中国語V4.1.1(2025-04-16、44ページ)に基づいて、英語V4.0.0(2024-01-11、40ページ)と比較して。 完全な英語の技術的なテキストは、コードと表を含む新しい中国語の追加を追記しています。 章、技術図、コードをすべてカバー。前記事項、法・連絡先資料、修正履歴は除外されます。 ArmSoMプラットフォーム参照のみ:ハードウェア検証は行われていません。 ボード、SDK、中型、ブートチェーン、TEEバージョンをチェックします。 OTP/eFuse プログラミングは不可逆であり、デバイスを永久にロックする可能性があります。 製造中の例の秘密やパスワードを使用しないでください。 コマンドは、ソースレコードで、実行されていない、または認証された安全なペーストです。

| プラットフォーム(中国語V4.1.1) | サインイン | メディス | TEE レベル設定可能 | 特別ノート |
| --- | --- | --- | --- | --- |
| RK3308 / RK3328 / RK3326 / PX30 / RK3358 | AVB | OTP | いいえ | いいえ |
| RK3399 | AVB | EFUSE | いいえ | いいえ |
| RK3566 / RK3568 | FIT | OTP | いいえ | いいえ |
| RK3588 / RK3576 / RK3562 | FIT | OTP | はい | いいえ |
| RV1126 | FIT | OTP | いいえ | はい |
| RV1106 / RV1103 / RK3506 | FIT | OTP | はい | はい |
| RV1126B | FIT | OTP | はい | いいえ |

## 1. . セキュアブートの紹介 {#1-secure-boot-introduction}

Secure Boot は、デバイス上で実行されるファームウェアの完全性と合法性を確保するために設計された検証プロセスのセットです。 その主な目的は、不正な第三者のユーザーによる悪意のあるソフトウェア注入に対する保護策として行動することです。 保護されたパーティションが改ざんされている場合、セキュアブートを有効にすると、デバイスはエラーを生成するか、操作を中止します。 セキュアブートは、主にシステムの前ブートパーティションを保護します。 システムとユーザーパーティションでは、このドキュメントはパーティションの暗号化と検証スキームを提供します。

|  | システム・バージョン | システム暗号化 |
| --- | --- | --- |
| ディスク上 | クリアテキスト | テキスト |
| システムキー | Boot.img(ソースワーキング、ルートハッシュの明確化を参照してください)でクリアテキスト公開鍵 | RPMBの暗号化されたキー [1] |
| 反コピー | いいえ | はい |
| 反タンパー | はい。不正な変更により、I/O エラーが発生します。 | はい、ソースで;変更は、認証された統合保証ではなく、誤った復号化を生成します |

進む前に、チッププラットフォームの分類を知るために製品バージョンを参照してください。 異なるプラットフォームは、チップリソースが異なり、さまざまなセキュリティ戦略を採用しています。 分類に応じて関連するセクションを読んでください。 本ドキュメントは、一般的なSDKをベースに、お客様のセキュリティソリューションをゼロから構築するお手伝いをします。 また、安全なファームウェアの構築プロセスを管理し、合理化するために、スクリプトを提供しています。

### 1.1 Linux セキュア ブート プロセス {#11-linux-secure-boot-process}

![RockchipLinuxセキュアブート開発者ガイド — en 6](/docs/rockchip-linux-secure-boot/assets/en-p006-figure-01.webp)

上記のフローチャートは、ローダーを検証するブートロームのプロセスを記述し、他のファームウェアの検証プロセスは似ています。 要約すると、署名されたファームウェアパッケージは、ファームウェア(OBMコード)+デジタル署名+公開鍵で構成されています。 署名ツールで、Digital SignatureとPublic Keyの両方が追加されます。 ストレージの面では、署名されたファームウェアはeMMCまたはFlashに置き、パブリックキーハッシュは、チップのOTP(eFuse)に保存されます。 起動時に、ファームウェアの公開鍵は OTP のハッシュを使用して検証され、パブリックキーを使用してデジタル署名が確認されます。 このプロセスは署名されたコードと破片の結合を保障します。 詳細は「Rockchip-Secure-Boot-Application-Note-V1.9.pdf」をご覧ください。

![RockchipLinuxセキュアブート開発者ガイド — en 7](/docs/rockchip-linux-secure-boot/assets/en-p007-figure-01.webp)

注: Trust ファームウェアは Uboot ファームウェアと同じレベルで、SPL または loader によって検証されたものと同じレベルの Uboot と同じ検証プロセスです。 新規チッププラットフォームでは、TrustファームウェアがUbootファームウェアに統合されています。 上記の規則に基づいて、各ファームウェアは署名のためのキーの同じセットを利用します。それはパブリックキーハッシュを OTP/eFuse に書き込むだけです。 その後、各ファームウェアは、パブリックキーハッシュを使用して、その後のファームウェアをキャッシュする方法で検証し、信頼できるチェーンを形成して、チェーン内のファームウェアが不正確で正当なものであることを確認します。 Secure Boot のプライマリコードは U-boot によって提供され、U-boot の背後にあるファームウェアのセキュリティを確保します。 システムの検証や暗号化は、Ramdisk(システムセキュリティセクションを参照してください)によって処理されます。

### 1.2 安全な貯蔵 {#12-secure-storage}

信頼できるチェーンのセキュリティを強化するために、チェーンの信頼されるルートはハードウェアモジュールに保存され、ハードウェアとの強力な結合状態を確立する必要があります。 信頼できるルートストレージに加えて、Linuxプラットフォームは、カスタム情報を保存するために、顧客に複数のセキュリティストレージ領域を提供します。

| 貯蔵区域 | 説明 |
| --- | --- |
| OTP / eFuse | SoC の内側に、 不可逆ヒューズプログラミング。 Miniloader/SPL は OTP をプログラムできます。 eFuse は PC ツールが必要です。 歴史英語リスト: eFuse RK3399/RK3288; OTP RK3308/RK3326/PX30/RK3328。 容量は、通常1つまたは2つのキーだけ変わります。 |
| RPMB | 物理的なeMMCの仕切り、ファイルシステムとして見えない;認証されたSOC/TEEアクセスのみ、暗号化されて、取付けられません。 |
| セキュリティの仕切り | ログオンされたRPMBを交換する論理的なフラッシュパーティション。 TEEを介して暗号化され、アクセス可能である必要はありません。 強制消去が可能 英語 V4.0.0 では TEE が失敗し、安全なブートが開始されないと述べています。中国語 V4.1.1 は TEE が再初期化され、古いコンテンツが失われていると述べています。 |

※OTP(eFuse)は、主にRockchipが内部で使用しているため、お客様のセキュリティ情報はRPMB/Securityなどの他の領域を優先するべきです。 具体的な要件がある場合には、ビジネスチャネルを通じて対応する情報を入力してください。

## 2. . セキュアブート {#2-secure-boot}

Linux システムでは、FIT スキームと AVB スキームの 2 つのセキュア ブート スキームがあります。 両スキームの効果は同じですが、変更できない。 各チップの採用方法を決定するために製品バージョンセクションを参照してください。

### 2.1 フィット {#21-fit}

FIT(Flattened Image Tree)は、U-Bootが新しいタイプのファームウェアに対応し、複数の画像のパッケージングと検証をサポートしています。 FITは、画像情報を記述するために(Image Source File)を利用し、最終的にmkimageツールを使用して、その画像(イメージ・ツリー・ブロブ)を生成します。 ファイルは、DTS(Device Tree Source)の構文ルールに従い、libfdtライブラリと関連ツールとの大きな柔軟性と直接互換性を提供します。 セキュリティー検証方法の新セットも付属しています。 FITに関する詳細は、Rockchip_Developer_Guide_UBoot_Nextdevの第十八章を参照してください。

#### 2.1.1 鍵生成 {#211-keys-generation}

U-Boot プロジェクト内で次の3つのコマンドを実行して、署名用のRSAキーペアを生成します。 通常、このプロセスは一度だけ行われる必要があります。 続いて、このキーペアを使用して、ファームウェアの署名と検証を行います。 安全に保管してください。

```text
# 1. The directory where the key is placed: keys
mkdir -p keys

# 2. Use Rockchip's "rk_sign_tool" tool to generate RSA2048 private keys,
privateKey.pem and publicKey.pem, rename and store them as keys/dev.key and
keys/dev.pubkey respectively. The command is:
../rkbin/tools/rk_sign_tool kk --bits 2048 --out .
ln -s privateKey.pem keys/dev.key
ln -s publicKey.pem keys/dev.pubkey

# 3.Use -x509 and the private key to generate a self-signed certificate:
keys/dev.crt (the effect is essentially the same as the public key)
openssl req -batch -new -x509 -key keys/dev.key -out keys/dev.crt
```

エラーメッセージがユーザディレクトリに.rndファイルがないことです。 /home4/cjh/.rndをRNG 140522933268928にロードできません:error:2406F079:random 番号ジェネレータ:RAND_load_file:ファイルを開くことができないファイルを開く:../crypto/rand/randfile.c:88:Filename=/home4/cjh/.rnd 最初に手動で作成してください: touch/rnd. ls キー/ を使用して、結果を表示します。

```text
dev.crt dev.key dev.pubkey
```

注意: "keys"、 "dev.key"、 "dev.crt"、 "dev.pubkey" の上記の名前は固定され、変更しないでください。 これらの名前は、そのファイルに静的に定義されているため、変更された場合にパッケージは失敗します。

#### 2.1.2 構成 {#212-configuration}

U-Boot の defconfig の次の設定を開きます。

```text
# Required
CONFIG_FIT_SIGNATURE=y
CONFIG_SPL_FIT_SIGNATURE=y

# Optional
CONFIG_FIT_ROLLBACK_PROTECT=y       # boot.img Rollback protect
CONFIG_SPL_FIT_ROLLBACK_PROTECT=y   # uboot.img Rollback protect
```

「メニュー設定を作ろう」で設定を選択して「保存defconfig」で元の defconfig ファイルを更新することをお勧めします。このようにして、 defconfig の設定を非表示にすることで、不適切な依存を回避できます。これにより、コンパイルの失敗がつながります。

#### 2.1.3 Uボットコンパイルとファームウェア署名 {#213-u-boot-compilation-and-firmware-signing}

U-Bootコンパイル中、boot.img、recovery.img、loader.bin、uboot.img を同時に署名します。 そのため、コンパイル前に、boot.imgとrecovery.imgの配置を署名する必要があります。 (1) 基本的なコマンド(非ロールバック):

```text
./make.sh rv1126 --spl-new --boot_img boot.img --recovery_img recovery.img
```

コンパイル結果:

```text
#......
# After compilation is completed, generate signed uboot.img, boot.img and
recovery.img.
start to sign rv1126_spl_loader_v1.00.100.bin
# ......
sign loader ok.
# ......
Image(signed, version=0):  uboot.img (FIT with uboot, trust...) is ready
Image(signed, version=0):  recovery.img (FIT with kernel, fdt, resource...) is
ready
Image(signed, version=0):  boot.img (FIT with kernel, fdt, resource...) is ready
Image(signed):  rv1126_spl_loader_v1.05.106.bin (with spl, ddr, usbplug) is ready
pack uboot.img okay! Input: /home4/cjh/rkbin/RKTRUST/RV1126TOS.ini

Platform RV1126 is build OK, with new .config(make rv1126-secure_defconfig)
```

(2)拡張コマンド1:反ロールバックが有効になっている場合、上記の(1)にロールバックパラメータを追加する必要があります。 たとえば:

```text
// Specify the minimum version numbers of uboot.img, boot.img and recovery.img as
10, 12 and 12 respectively.
./make.sh rv1126 --spl-new --boot_img boot.img --recovery_img recovery.img --
rollback-index-uboot 10 --rollback-index-boot 12 --rollback-index-recovery 12
```

コンパイル結果:

```text
...

// After the compilation is completed, the signed uboot.img, boot.img and
recovery.img are generated, and include the anti-rollback version number.
start to sign rv1126_spl_loader_v1.00.100.bin
......
sign loader ok.
......
Image(signed, version=0, rollback-index=10):  uboot.img (FIT with uboot, trust)
is ready
Image(signed, version=0, rollback-index=12):  recovery.img (FIT with kernel, fdt,
resource...) is ready
Image(signed, version=0, rollback-index=12):  boot.img (FIT with kernel, fdt,
resource...) is ready
Image(signed):  rv1126_spl_loader_v1.00.100.bin (with spl, ddr, usbplug) is ready
```

(3) コマンドの拡張:パブリックキーハッシュを OTP/eFUSE に焼く場合は、上記(1)または(2)に --burn-key-ハッシュパラメータを追加する必要があります。 たとえば:

```text
# Specify the minimum version numbers of uboot.img, boot.img and recovery.img as
10, 12 and 12 respectively.
# Require burning the public key hash into OTP/eFUSE in the SPL stage.
./make.sh rv1126 --spl-new --boot_img boot.img --recovery_img recovery.img --
rollback-index-uboot 10 --rollback-index-boot 12 --rollback-index-recovery 12 --
burn-key-hash
```

ロールバックをオンにした後、更新されたバージョン番号は以前のバージョンよりも低くならず(同じ場合もあります)、それ以外の場合は、起動コンパイル結果を許可しません。

```text
#......
# Enable burn-key-hash
### spl/u-boot-spl.dtb: burn-key-hash=1

# After compilation is completed, generate signed uboot.img, boot.img and
recovery.img, and include the anti-rollback version number.
start to sign rv1126_spl_loader_v1.00.100.bin
# ......
sign loader ok.
# ......
Image(signed, version=0, rollback-index=10):  uboot.img (FIT with uboot, trust)
is ready
Image(signed, version=0, rollback-index=12):  recovery.img (FIT with kernel, fdt,
resource...) is ready
Image(signed, version=0, rollback-index=12):  boot.img (FIT with kernel, fdt,
resource...) is ready
Image(signed):  rv1126_spl_loader_v1.00.100.bin (with spl, ddr, usbplug) is ready
```

デバイス上での電源を入れると、SPLプリント:「RSA: Write key hash」が正常に表示されるはずです。注記:パブリックキーハッシュが焼いているかどうかは、マスクがローダーを検証するかどうかにのみ影響し、焼いたら、再発できません。 ローダー、Uボット、およびその後の段階の検証プロセスは一貫して残っています。 そのため、デバッグフェーズ中に「バーンキーハッシュ」を使用しないことがお勧めです。 (4) 拡張コマンド 3: FITファームウェア署名 拡張コマンド 3 起動と回復の利便性のために、 U ボットは、署名ブートまたは回復ファームウェアを別々にサポートします。 少なくとも一度前に署名してU-Bootファームウェアの完全なコンパイルが必要です。

```text
./make.sh rv1126 --spl-new
# Before compilation, ensure that U-Boot has been compiled at least once with
signing enabled.

./scripts/fit.sh --boot_img boot.img            # Sign boot.img separately
./scripts/fit.sh --recovery_img recovery.img    # Sign recovery.img separately
```

U-bootには、スクリプトが含まれていることを確認してください。 fit.sh: ブート/リカバリを個別に再パックする(変更点:Ib9c0396625971469e13e8092d233e2ae5714486)(5) ノート: --boot_img : オプション。 署名するboot.imgを指定します。 --recovery_img : オプションです。 署名するrecovery.imgを指定します。 --rollback-index-uboot 、 --rollback-index-boot 、 --rollback-index-recovery : オプションです。 反ロールバックバージョン番号を指定します。 --spl-new : このパラメータがコンパイルコマンドに含まれていない場合は、デフォルトで loader を生成するために rkbin から spl ファイルを使用します。 それ以外の場合は、読み込みをパッケージ化するためにコンパイルしたsplファイルを使用します。

u-boot-spl.dtb は RSA の公開鍵(ユーザが提供)を含まなければならないため、Rockchip がリリースした SDK は rkbin リポジトリにセキュアな起動をサポートする spl ファイルを送信しません。 そのため、コンパイル時に --spl-new パラメータを指定する必要があります。 しかし、ユーザーは自分のsplバージョンをrkbinプロジェクトに送信することもできます。その後、ファームウェアコンパイル時にこのパラメータを指定する必要はありません。 毎回、この安定したバージョンのsplファイルを使うことができます。 コンパイル後、3つのファームウェアファイルが生成されます: loader, uboot.img, boot.img. RSAキーが変更されていない限り、これらのファームウェアファイルを個別に更新することができます。

#### 2.1.4 ログを有効にします {#214-enable-log}

ファームウェアの設定は正常です。 キーハッシュを「キーハッシュ」に従ってOTPに書き込む。 以下のログが表示されます。

```text
...
Trying to boot from MMC1
//SPL completes signature verification
sha256,rsa2048:dev+
// Anti-rollback detection: The current uboot.img firmware version number is 10,
and the minimum version number of this device is 9
rollback index: 10 >= 9, OK
// SPL completes hash verification of each sub-mirror
### Checking optee ... sha256+ OK
### Checking uboot ... sha256+ OK
### Checking fdt ... sha256+ OK

Jumping to U-Boot via OP-TEE
I/TC:
E/TC:0 0 plat_rockchip_pmu_init:2003 0
E/TC:0 0 plat_rockchip_pmu_init:2006 cpu off
E/TC:0 0 plat_rockchip_pmusram_prepare:1945 pmu sram prepare 0x14b10000 0x8400880
0x1c
E/TC:0 0 plat_rockchip_pmu_init:2020 pmu sram prepare
E/TC:0 0 plat_rockchip_pmu_init:2056 remap
I/TC: OP-TEE version: 3.6.0-233-g35ecf936 #1 Tue Mar 31 08:46:13 UTC 2020 arm
I/TC: Next entry point address: 0x00400000
I/TC: Initialized
......
### Loading kernel from FIT Image at 3d8122c0 ...
   Using 'conf' configuration
   // Uboot completes signature verification
   Verifying Hash Integrity ... sha256,rsa2048:dev+ OK
   // Anti-rollback detection: The current boot.img firmware version number is
22, and the minimum version number of this device is 21
   Verifying Rollback-index ... 22 >= 21, OK
   Trying 'kernel' kernel subimage
......
   Verifying Hash Integrity ... sha256+ OK  // hash verification of kernel is
completed
### Loading ramdisk from FIT Image at 3d8122c0 ...
   Using 'conf' configuration
   Trying 'ramdisk' ramdisk subimage
......
```

```text
   Verifying Hash Integrity ... sha256+ OK  // hash verification of ramdisk is
completed
   Loading ramdisk from 0x3dd3d4c0 to 0x0a200000
### Loading fdt from FIT Image at 3d8122c0 ...
   Using 'conf' configuration
   Trying 'fdt' fdt subimage
......
   Verifying Hash Integrity ... sha256+ OK // hash verification of Fdt is
completed
   Loading fdt from 0x3d812ec0 to 0x08300000
   Booting using the fdt blob at 0x8300000
   Loading Kernel Image from 0x3d8234c0 to 0x02008000 ... OK
   Using Device Tree in place at 08300000, end 0831359d
Adding bank: 0x00000000 - 0x08400000 (size: 0x08400000)
Adding bank: 0x0848a000 - 0x40000000 (size: 0x37b76000)
Total: 236.327 ms

Starting kernel ...
```

署名されていないファームウェアの交換は、システムが正常に起動できない状態になります。

### 2.2 AVB(アッブ) {#22-avb}

AVB(Android Verified Boot)は、主にAndroidシステムで使用され、U-Bootファームウェアの周りの完全な信頼されたチェーンを確立し、ハードウェア保護された信頼できるルートから始まり、U-Boot前後(ブートや回復パーティションなど)にブートローダとパーティションのすべての方法を拡張します。 Linux システムでは、Android システムコンポーネントの欠如による、AVB は起動と回復パーティションのみ検証を実行するために作製されます。 ロードダからU-Bootへの検証は、RK独自のソリューションによって処理されます。

#### 2.2.1 鍵生成 {#221-keys-generation}

ロードダからUボットへの検証は、RKの独自ソリューションによって完了します。RSAキーペアのセットを生成する必要があります。FITソリューションと同じsaは、FITキー生成を参照してください。 これに加えて、AVBには、製品ルートキー(PRK):eFuseデバイスでベースセキュアブートのキーによって検証されたAVBのルートキー:次の4つのキーが含まれています。 OTPデバイスでは、OTPで保存されているPRK-Hash情報から直接読み出します。 製品中間キー(PIK): 仲介ロールの中間キー。 製品の署名キー(PSK):ファームウェアの署名に使用されます。 製品ロック解除キー(PUK):デバイスをロック解除するために使用。

![RockchipLinuxセキュアブート開発者ガイド — en 15](/docs/rockchip-linux-secure-boot/assets/en-p015-figure-01.webp)

AVBは、上記の画像に示すように、これらの4つのキーに基づいて一連のファイルを導き出します。 詳細は、Google AVBのオープンソースのドキュメントを参照してください。https://android.googlesource.com/platform/ext ernal/avb/+/master/README.md. オリジナルのAVBと比較して、Linuxでは主にAVBのコアファームウェア検証機能の抽出に重点を置いています。 eFuse デバイス上でRockchipプラットフォームに適応させるには、permanent_attributes_cer.bin を追加生成しました。 これにより、eFuse のスペースを直接検証することで、ローダーの公開鍵を使用して permanent_attributes.bin 情報を直接検証し、eFuse に保存する必要はありません。 テスト証明書とキーのセットは、ツール/linux/Linux_SecurityAVB/avb_keys の下に既に利用可能です。 デバッグフェーズ中に、利便性を発揮します。 ただし、最終製品の場合は、専用の鍵で交換してください。 以下に示す手順で生成できます。

```text
cd tools/linux/Linux_SecurityAVB/
touch avb_keys/temp.bin

# Input 16 bytes product id, like "0123456789ABCDE"
# Or use random id,
# head -c 16 /dev/urandom | od -An -t x | tr -d ' \n' > avb_keys/product_id.bin
echo -n $PRODUCT_ID > avb_keys/product_id.bin

# Generate test keys.
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -outform PEM -out
avb_keys/testkey_prk.pem
```

```text
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -outform PEM -out
avb_keys/testkey_psk.pem
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -outform PEM -out
avb_keys/testkey_pik.pem
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -outform PEM -out
avb_keys/testkey_puk.pem

# Generate certificate.bin and metadata.
python scripts/avbtool make_atx_certificate --output=avb_keys/pik_certificate.bin
--subject=avb_keys/temp.bin --subject_key=avb_keys/testkey_pik.pem --
subject_is_intermediate_authority --subject_key_version 42 --
authority_key=avb_keys/testkey_prk.pem
python scripts/avbtool make_atx_certificate --output=avb_keys/psk_certificate.bin
--subject=avb_keys/product_id.bin --subject_key=avb_keys/testkey_psk.pem --
subject_key_version 42 --authority_key=avb_keys/testkey_pik.pem
python scripts/avbtool make_atx_certificate --output=avb_keys/puk_certificate.bin
--subject=avb_keys/product_id.bin --subject_key=avb_keys/testkey_puk.pem --
usage=com.google.android.things.vboot.unlock --subject_key_version 42 --
authority_key=avb_keys/testkey_pik.pem
python scripts/avbtool make_atx_metadata --output=avb_keys/metadata.bin --
intermediate_key_certificate=avb_keys/pik_certificate.bin --
product_key_certificate=avb_keys/psk_certificate.bin

# Generate permanent_attributes.bin
python scripts/avbtool make_atx_permanent_attributes --
output=avb_keys/permanent_attributes.bin --product_id=avb_keys/product_id.bin --
root_authority_key=avb_keys/testkey_prk.pem

# If eFuse device used, generate permanent_attributes.bin.
openssl dgst -sha256 -out avb_keys/permanent_attributes_cer.bin -sign dev.key
avb_keys/permanent_attributes.bin
```

そのため、AVBソリューションキーには、次の2つの部分が含まれている。

```text
PC:~/SDK$ tree u-boot/keys/
.
├── dev.key
└── dev.pubkey

PC:~/SDK$ tree tools/linux/Linux_SecurityAVB/avb_keys
.
├── metadata.bin
├── permanent_attributes.bin
├── pik_certificate.bin
├── product_id.bin
├── psk_certificate.bin
├── puk_certificate.bin
├── testkey_pik.pem
├── testkey_prk.pem
├── testkey_psk.pem
└── testkey_puk.pem
# testkey_*.pem is the key of AVB, and the other bin files are key certificates
derived from the AVB key according to specific uses.
```

#### 2.2.2 構成 {#222-configuration}

2.2.2.1 トラスト

rkbin/RKTRUST を入力し、RK3308 を例に取り、RK3308TRUST.ini を見つけ、変更します。

```text
[BL32_OPTION]
SEC=0
```

に:

```text
[BL32_OPTION]
SEC=1
```

BL32_OPTIONは、RK3288TOS.iniなどのTOSフォーマットとの信頼でデフォルトで有効になっています。

2.2.2.2 U-boot

U-boot は、次の機能を必要とします。

```text
# OPTEE support
CONFIG_OPTEE_CLIENT=y
CONFIG_OPTEE_V1=y           #RK312x/RK322x/RK3288/RK3228H/RK3368/RK3399 and V2
are mutually exclusive
CONFIG_OPTEE_V2=y           #RK3308/RK3326 and V1 are mutually exclusive

# CRYPTO support
CONFIG_DM_CRYPTO=y          # IT is required for eFuse device
CONFIG_ROCKCHIP_CRYPTO_V1=y # For eFuse devices,For example, RK3399/RK3288,
select according to chip
CONFIG_ROCKCHIP_CRYPTO_V2=y # eFuse device, For example, RK1808, select according
to chip
# AVB support
CONFIG_AVB_LIBAVB=y
CONFIG_AVB_LIBAVB_AB=y
CONFIG_AVB_LIBAVB_ATX=y
CONFIG_AVB_LIBAVB_USER=y
CONFIG_RK_AVB_LIBAVB_USER=y
CONFIG_AVB_VBMETA_PUBLIC_KEY_VALIDATE=y
CONFIG_ANDROID_AVB=y
CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y # For a non-eMMC device, to enable
it, a security partition must exist.
CONFIG_ROCKCHIP_PRELOADER_PUB_KEY=y          # Only available for eFuse devices
CONFIG_RK_AVB_LIBAVB_ENABLE_ATH_UNLOCK=y

#fastboot support
CONFIG_FASTBOOT=y
CONFIG_FASTBOOT_BUF_ADDR=0x2000000           # Can be modified if necessary
CONFIG_FASTBOOT_BUF_SIZE=0x08000000          # Can be modified if necessary
CONFIG_FASTBOOT_FLASH=y
CONFIG_FASTBOOT_FLASH_MMC_DEV=0
```

一部のプラットフォームでは、U-boot の設定でデフォルトでは fastboot が有効になっていません。 通常の起動時に、Ctrl-Mを保持することで現在のメモリ状態を表示できます。 CONFIG_FASTBOOT_BUF_*を手動で設定するには、開始アドレスとサイズが現在のメモリ構成と競合しないことを確認してください。 ./make.sh xxxx を使用して uboot.img、trust.img、および loader.bin を発生させます。

2.2.2.3 変数

vbmetaはパーティションテーブルの必須項目であり、ハードウェアに応じてセキュリティパーティションをオプションに追加できます。vbmetaパーティションは、ターゲットパーティションの署名情報を格納し、1Mのサイズを持っています。 セキュリティパーティションは、一般的にRPMBの代替として使用されます。 デバイスが非eMMCデバイスにRPMBを持っていない場合、このパーティションは4Mのサイズで追加する必要があります。 CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITIONが有効になっている場合、セキュリティパーティションの使用が強制されます。 そのため、典型的なテーブルの割り当ては次のようになります。

```text
# AVB parameter:
0x00002000@0x00004000(uboot),0x00002000@0x00006000(trust),0x00002000@0x00008000(
misc),0x00010000@0x0000a000(boot),0x00010000@0x0001a000(recovery),0x00010000@0x0
002a000(backup),0x00020000@0x0003a000(oem),0x00300000@0x0005a000(system),0x00000
800@0x0035a000(vbmeta),0x00002000@0x0035a800(security),-
@0x0035c800(userdata:grow)
uuid:system=614e0000-0000-4b53-8000-1d28000054a9
```

ダウンロード時に、ダウンロードツールのパーティション名を同時に変更する必要があります。 変更後、parameter.txtを再ロードする必要があります。

#### 2.2.3 ファームウェアの署名 {#223-firmware-signature}

rk_sign_toolは、ローダー、Uboot、およびトラストに署名するために使用されています

```text
export RK_SIGN_TOOL=${SDK_DIR}/rkbin/tools/rk_sign_tool
export KEYS=${SDK_DIR}/u-boot/keys    # Keys generates chapters. The key is
stored under uboot/keys by default,.
${RK_SIGN_TOOL} cc --chip $CHIP
${RK_SIGN_TOOL} lk --key $KEYS/dev.key --pubkey $KEYS/dev.pubkey

${RK_SIGN_TOOL} sl --loader < path to loader.bin >
${RK_SIGN_TOOL} si --img < path to trust.img or uboot.img >
```

デフォルトシグネチャは、デバッグを容易にするOTPパブリックキーハッシュを燃やしません。 OTP 公開鍵ハッシュを焼くには、${sign_flag=0x20 に ${SDK_DIR}/rkbin/tools/setting.ini の avbtool をブートと復元に署名するために使用します。

```text
# Sign boot.img
IMAG=boot.img # path to boot.img
SIZE=`ls ${IMAGE} -l | awk '{printf $5}'`
SIZE=$[(SIZE / 4096 + 18) * 4096] # Align 4K
python scripts/avbtool add_hash_footer --image ${IMAGE} --partition_size ${SIZE}
--partition_name boot --key avb_keys/testkey_psk.pem --algorithm SHA512_RSA4096
# Generate the boot.img with signed information

python scripts/avbtool make_vbmeta_image --public_key_metadata
avb_keys/metadata.bin --include_descriptors_from_image ${IMAGE} --algorithm
SHA256_RSA4096 --rollback_index 0 --key avb_keys/testkey_psk.pem  --output
out/vbmeta.img
# Generated the out/vbmeta.img corresponding to boot.img

# Sign recovery.img
IMAG=recovery.img # path to recovery.img
SIZE=$(get_from_parameter) # Get the size of the recovery partition from
parameter. Partition size must be 4K aligned.
python scripts/avbtool add_hash_footer --image ${IMAGE} --partition_size ${SIZE}
--partition_name boot --key avb_keys/testkey_psk.pem --algorithm SHA512_RSA4096 -
-public_key_metadata avb_keys/metadata.bin
# Generate recovery.img with signed information. Recovery does not need to be
bound to vbmeta and comes with metadata information.
```

#### 2.2.4 AVBのキーの焼却プロセス {#224-avb-keys-burning-process}

AVBファームウェアは、デバイスがロックで動作し、2つの状態をロック解除することができます:ロック:デバイスは厳格なファームウェア検証を受けており、ファームウェアの検証が失敗した場合、ブートプロセスは停止されます。 製造に適したモードです。 鍵を開けて下さい:装置はファームウェアの検証失敗の間違いの警告を発行する適用範囲が広いファームウェアの検証モードで作動しますが、ブート プロセスを停止しません。 デバッグ用途に適したモードです。 AVBのロック状態は「fastboot」モードで変更できます。 そのため、AVBファームウェアを燃焼した後、デバイスは再起動し、fastbootモードに入り、PCのfastbootコマンドと組み合わせてAVBキーをデバイスに焼くと、セキュリティ保護を実現するためにロックする必要があります。 U-bootバージョンによっては、AVBが最初に起動したときに、一部のバージョンは直接fastbootモードを入力する場合があります。ただし、他のバージョンはシステムに直接起動する可能性があります。 デバイスがシステムに直接起動する場合、再起動のfastbootコマンドを使用して、デバイスを高速ブートモードに強制することができます。 fastboot モードでは、AVB キーを焼くために次のコマンドを使用して、デバイスをロックします。

```text
cd ${SDK_DIR}/tools/linux/Linux_SecurityAVB

# download permanent_attributes.bin
./scripts/fastboot stage avb_keys/permanent_attributes.bin
./scripts/fastboot oem fuse at-perm-attr

# If eFuse device:
./scripts/fastboot stage avb_keys/permanent_attributes_cer.bin
./scripts/fastboot oem fuse at-rsa-perm-attr

# Lock device
./scripts/fastboot oem at-lock-vboot
```

ロックが成功し、再起動した後、次のログを見ることができます。

```text
ANDROID: reboot reason: "(none)"
read_is_device_unlocked() ops returned that device is LOCKED
```

デバイスをアンロックする必要がある場合は、次のコマンドを使用します。

```text
./scripts/fastboot oem at-get-vboot-unlock-challenge
./scripts/fastboot get_staged raw_unlock_challenge.bin
python ./scripts/avb-challenge-verify.py raw_unlock_challenge.bin
avb_keys/product_id.bin # Generate unlock_challenge.bin
python ./scripts/avbtool make_atx_unlock_credential --
output=unlock_credential.bin --
intermediate_key_certificate=avb_keys/pik_certificate.bin --
unlock_key_certificate=avb_keys/puk_certificate.bin --
challenge=unlock_challenge.bin --unlock_key=$KEYS/testkey_puk.pem
./scripts/fastboot stage unlock_credential.bin
./scripts/cmd_fastboot oem at-unlock-vboot
```

#### 2.2.5 ログを有効にします {#225-enable-log}

AVBファームウェアを完全に燃焼し、デバイスをロックした後、次の出力を見ることができます。

```text
DDR Version V1.31 20210118
...
Boot1 Release Time: Mar 29 2021 14:15:15, version: 1.27
...
StorageInit ok = 10694
SecureMode = 1                            # OTP / eFuse have been burned
Secure read PBA: 0x4
# Head flags=0x20b3                       # | Only when burning the signature
loader with Sign_flag = 0x20 for the first time
# SecureCheckHeader 0, 0, 0               # | The OTP burning Log will be
printed, and then power on the computer again, but there will be no such Log.
# SecureWriteOTP                          # |
# enable secure flag!                     # |
# otp write key success! !!               # |
atags_set_pub_key: ret:(0)                # public key verification is valid
```

```text
SecureInit ret = 0, SecureMode = 1        # Start by SecureMode
...
U-Boot 2017.09-gfae486e407-210107 #zain (Aug 18 2021 - 17:34:57 +0800)
...
Hit key to stop autoboot('CTRL+C'):  0
ANDROID: reboot reason: "(none)"
Vboot=1, AVB images, AVB erify
read_is_device_unlocked() ops returned that device is LOCKED # The device is in
Lock state
Fdt Ramdisk skip relocation
Booting IMAGE kernel at 0x00680000 with fdt at 0x1f00000...  # Kernel loads
normally and no errors are reported.
...
```

#### 2.2.6 速いスクリプト {#226-quick-script}

上記のAVB操作手順を簡素化するため、管理スクリプトはツール/linux/Linux_SecurityAVB/ で提供され、avb_user_avb_user_tool.shは、次のショートカット機能を提供します。

```text
# Generate AVB Keys
./avb_user_tool.sh -n <Product ID> #The size of Product ID is 16 bytes.

# Sign boot and recovery, final image in `out`.
./avb_user_tool.sh -s -b < /path/to/boot.img > -r < /path/to/recovery.img > #
Remove -r option if no recovery.img
# Loader / Uboot / Trust still use `rk_sign_tool`.

# Lock and Unlock device
# Save root password for fastboot operation.
./avb_user_tool.sh --su_pswd < /user/password >
# Mark eFuse tool, and generate permanent_attributes_cer.bin. OTP device skip
this step.
./avb_user_tool.sh -f < /path/to/privatekey.pem >
# download AVB Keys
./avb_user_tool.sh -d
# Lock device
./avb_user_tool.sh -l # reboot device after finishing lock.

# Unlock device
./avb_user_tool.sh -u # reboot device after finishing unlock.
```

#### 2.2.7 AVB機能の簡素化変更 {#227-simplified-modification-of-avb-functionality}

AVBの従来の使用は、通常のファームウェアのダウンロードプロセスの外で別のAVBのキーのダウンロードステップを必要とし、書き込みプロセスをコンパイルし、生産コストを増加させます。 通常のAVBキーのダウンロードでは、認証目的のためにのみ使用されるAVBの公開鍵を使用しています。 そのため、公開鍵が改ざんされていない限り、ファームウェア内のクリアテキストを保持することができます。 この原則に基づいて、このセクションでは、AVB パブリックキーを U ブート コードにパッケージ化するためのソリューションを提供します。 通常のように、U-bootはローダーによって検証され、

公開鍵は正当で有効です。 標準のAVBソリューションと比較して、高速ブートによるAVBキーダウンロード手順は省略できます。 このソリューションは、標準的なAVBプロセスと異なるし、非標準の変更と見なされます。 その結果、コードは手動で適用されなければならず、メインラインにマージすることはできません。

```text
diff --git a/common/android_bootloader.c b/common/android_bootloader.c
index 5525fe620e8..7d59257633f 100644
--- a/common/android_bootloader.c
+++ b/common/android_bootloader.c
@@ -801,6 +801,7 @@ static AvbSlotVerifyResult android_slot_verify(char
*boot_partname,
        if (ops->read_is_device_unlocked(ops, (bool *)&unlocked) !=
AVB_IO_RESULT_OK)
                printf("Error determining whether device is unlocked.\n");

+       unlocked = 0; /* Lock State Fixed */
        printf("read_is_device_unlocked() ops returned that device is %s\n",
               (unlocked & LOCK_MASK)? "UNLOCKED" : "LOCKED");

diff --git a/lib/avb/libavb_user/avb_ops_user.c
b/lib/avb/libavb_user/avb_ops_user.c
index 18c0c1fb237..bb96a4bade2 100644
--- a/lib/avb/libavb_user/avb_ops_user.c
+++ b/lib/avb/libavb_user/avb_ops_user.c
@@ -42,6 +42,7 @@
 #include <android_avb/avb_vbmeta_image.h>
 #include <android_avb/avb_atx_validate.h>
 #include <boot_rkimg.h>
+#include <android_avb/avb_root_pub.h>

 static void byte_to_block(int64_t *offset,
                          size_t *num_bytes,
@@ -192,21 +193,17 @@ validate_vbmeta_public_key(AvbOps *ops,
                           size_t public_key_metadata_length,
                           bool *out_is_trusted)
 {
-/* remain AVB_VBMETA_PUBLIC_KEY_VALIDATE to compatible legacy code */
-#if defined(CONFIG_AVB_VBMETA_PUBLIC_KEY_VALIDATE) || \
-    defined(AVB_VBMETA_PUBLIC_KEY_VALIDATE)
-       if (out_is_trusted) {
-               avb_atx_validate_vbmeta_public_key(ops,
-                                                  public_key_data,
-                                                  public_key_length,
-                                                  public_key_metadata,
-                                                  public_key_metadata_length,
-                                                  out_is_trusted);
+       if (!public_key_length || !out_is_trusted || !public_key_data) {
+               printf("%s: Invalid parameters\n", __func__);
+               return AVB_IO_RESULT_ERROR_IO;
        }
-#else
-       if (out_is_trusted)
+
```

```text
+       *out_is_trusted = false;
+       if (public_key_length != avb_root_pub_bin_len)
+               return AVB_IO_RESULT_ERROR_IO;
+       if (memcmp(public_key_data, avb_root_pub_bin, public_key_length) == 0)
                *out_is_trusted = true;
-#endif
+
        return AVB_IO_RESULT_OK;
 }

@@ -558,21 +555,17 @@ AvbIOResult validate_public_key_for_partition(AvbOps *ops,
                                              bool *out_is_trusted,
                                              uint32_t
*out_rollback_index_location)
 {
-/* remain AVB_VBMETA_PUBLIC_KEY_VALIDATE to compatible legacy code */
-#if defined(CONFIG_AVB_VBMETA_PUBLIC_KEY_VALIDATE) || \
-    defined(AVB_VBMETA_PUBLIC_KEY_VALIDATE)
-       if (out_is_trusted) {
-               avb_atx_validate_vbmeta_public_key(ops,
-                                                  public_key_data,
-                                                  public_key_length,
-                                                  public_key_metadata,
-                                                  public_key_metadata_length,
-                                                  out_is_trusted);
+       if (!public_key_length || !out_is_trusted || !public_key_data) {
+               printf("%s: Invalid parameters\n", __func__);
+               return AVB_IO_RESULT_ERROR_IO;
        }
-#else
-       if (out_is_trusted)
+
+       *out_is_trusted = false;
+       if (public_key_length != avb_root_pub_bin_len)
+               return AVB_IO_RESULT_ERROR_IO;
+       if (memcmp(public_key_data, avb_root_pub_bin, public_key_length) == 0)
                *out_is_trusted = true;
-#endif
+
        *out_rollback_index_location = 0;
        return AVB_IO_RESULT_OK;
 }
```

公開鍵ファイルを生成し、U-bootに置き、コンパイルを待ちます。

```text
./scripts/avbtool extract_public_key --key avb_keys/testkey_psk.pem --output
avb_root_pub.bin

echo "#ifndef __AVB_ROOT_PUB_H_" > avb_root_pub.h
echo "#define __AVB_ROOT_PUB_H_" >> avb_root_pub.h
echo "" >> avb_root_pub.h
xxd -i avb_root_pub.bin >> avb_root_pub.h
echo "" >> avb_root_pub.h
echo "#endif /* __AVB_ROOT_PUB_H_ */" >> avb_root_pub.h

cp avb_root_pub.h $UBoot/include/android_avb/.
```

AVB U-boot の設定を続けて、署名された U-boot をコンパイルします。

## 3. . システムセキュリティ {#3-system-security}

![RockchipLinuxセキュアブート開発者ガイド — en 24](/docs/rockchip-linux-secure-boot/assets/en-p024-figure-01.webp)

上記の図は、boot.imgがシステムを検証または復号化する方法を大体示しています。

1. Boot.imgは、このメカニズムのセキュリティ基盤を確保するために、安全なブートの下で保護されなければなりません。

2. Ramdisk は Luksmeta ツールセットを使用して、カーネルの Device-Mapper 機能に呼び出して、セキュリティシステムを vroot システムノードとして仮想化し、switch_root コマンドを使用して最終システムに切り替えます。

3. 最終システムまたはユーザーが、デバイスマッパーを介してセキュリティシステムパーティションに反映されている最終システムまたはユーザーによるルートファイルシステムへの読み込みと書き込み。

4. システムパーティションのコンテンツで改ざんが検出されると、システムがIOエラーを返すようになり、改ざんされた部分は正常に機能しません。

### 3.1 DM導入 {#31-dm-introduction}

システムの仕切りは、一般的にはボリュームではるかに大きいです。 起動時にパーティション全体にハッシュを計算すると、多くの時間を消費します。 そのため、システムパーティションの検証は、デバイスマッパー機能を有効にすることでカーネルで行われる必要があります。これにより、起動時間をを大幅に削減できます。 Crypt と Device-Mapper テクノロジーを組み合わせることで、大きなファームウェアの迅速な検証や暗号化/復号化を実現できます。 導入事例として迅速な検証をしましょう。 Device-Mapper-Verity メカニズムは、検証ファームウェアを 4K チャンクに分割し、4K データチャンクごとにハッシュを計算し、複数のレイヤーで反復し、対応するハッシュマップとルートハッシュを生成します。

![RockchipLinuxセキュアブート開発者ガイド — en 25](/docs/rockchip-linux-secure-boot/assets/en-p025-figure-01.webp)

Root-Hashは、最初にHash-Mapを検証して、その精度を確保し、仮想パーティションがDevice-Mapper-Verityとマウントされたことにより作成されます。 パーティションを使用するときは、カーネルはアクセスI/Oが発生した4Kパーティションに別々にハッシュ検証を実行し、Hash-Mapと比較します。 検証中にエラーが検出されると、ファイルシステム破損の症状に似ているI/Oエラーを返します。 同様に、暗号化と復号化は、ハッシュアルゴリズムを対称暗号化アルゴリズムに変更することです。 デバイスマッパーの利点は、高速検証、ファームウェアの大きいほど、効果が顕著になります。 不利な点は、記憶読み込み速度が若干影響を受ける可能性があることです。 詳細は、ドキュメンテーション/デバイスマップ/またはhttps://source.android.google.cn/security/verifiedboot/dm-verity.のカーネルのドキュメントを参照できます。

#### 3.1.1 構成 {#311-configuration}

デバイス・マッパー機能は、カーネルが次の設定を有効にする必要があります。

```text
CONFIG_BLK_DEV_DM=y
CONFIG_DM_CRYPT=y
CONFIG_BLK_DEV_CRYPTOLOOP=y
CONFIG_DM_VERITY=y
```

この時点で、カーネルコンパイルによって生成されるboot.imgは、積極的にシステム検証や復号化を行う機能はありません。 システムセキュリティの図表に示すように、RamdiskとKernelを一緒にパッケージして、Ramdisk Configurationセクションで導入するようなアクティブ検証や復号化の能力を持っている必要があります。

### 3.2 システム処理 {#32-system-processing}

必要に応じて、次の操作のいずれかを選択します。

#### 3.2.1 システム プロパティ {#321-system-verity}

サードパーティ製のツールのveritysetupによってシステム検証が実行されます。 veritysetupは、Linuxシステムでdm-verity(Device-Mapper-Verity)を設定および管理するために使用されるコマンドラインツールです。 dm-verityは、デバイスマッパーに基づいてカーネル内のモジュールであり、ブロックレベルのデータ保護を提供します。 一般的に、ファイルシステムやシステムファイルへの不正な変更を防ぐために使用されます。 検証設定は、ターゲットシステムイメージに基づいてハッシュマップとルートハッシュを生成します。 ハッシュマップは、ルートハッシュがboot.imgのRamdiskにパッケージされている間、ツールを使用してシステムイメージの最後に直接追加することができます。 スタートアップ中、Ramdiskは、Dm-verityを通じてターゲットイメージをvrootブロックデバイスとして仮想化するためにRoot-Hashを使用することに責任があります。 実装後、switch_rootコマンドでターゲットシステムに切り替えます。 PC上では、システムイメージの最後にハッシュマップに添付して、ルートハッシュを保存することで、システムイメージで処理を行います。

```text
target_image=$(realpath $path_to_system_img)             #Enter the system image,
and the verification information is directly attached to the input image.

sectors=$(ls -l "$target_image" | awk '{printf $5}')     # Get image size
hash_offset=$[(sectors / 1024 / 1024 + 2) * 1024 * 1024] # The system is aligned
at 1M, calculates the offset of Hash-Map placement, and the 2M space behind the
system image
result=$(veritysetup --hash-offset=$hash_offset format "$target_image"
"$target_image")
# Save data for subsequent operations
echo "root_hash=$(echo ${result##*:})" > security.info
echo "hash_offset=$hash_offset" >> security.info
```

Root-Hashはsecurity.infoに保存され、Ramdisk初期スクリプト設定で使用されます。 Note: このメソッドで作成したイメージは、元の画像と比較してHash-Mapのデータの追加セグメントが含まれています。 それらはまだ規則的なシステムとして扱われ、veritysetupの処理を通すことなしで直接取付けられ、使用することができます。

#### 3.2.2 システム暗号化 {#322-system-encryption}

サードパーティ製のツールdmsetupによって、システム暗号化が実現します。 dmsetupは、Linuxシステムで使用されるコマンドラインツールで、デバイスマッピングデバイスを管理することができます。 これにより、ユーザーは仮想ブロックデバイスを作成および管理できます。これにより、マージ、分割、リマッピング、暗号化などのさまざまな操作を実行できます。 PCでは、dmsetup は、システムが暗号化される場所に設置され、暗号化プロセスを完了するために、デバイスマッピングパーを使用して暗号化コンテナを作成するために使用されます。

```text
target_image=$(realpath $path_to_system_img)    # Enter system image
security_system=${path_to_output_system}        # Output encryption system
key=$(cat ${path_to_key_file})                  # To read the encryption key, the
key length must match the following algorithm
cipher=${cipher_name}                           # Symmetric encryption algorithm
name, such as aes-cbc-plain

sectors=$(ls -l "$target_image" | awk '{printf $5}')
sectors=$[(sectors + (21 * 1024 * 1024) - 1) / 512] # remain 20M for partition
info / unit: 512 bytes

#Create an encrypted container
loopdevice=$(losetup -f)
mappername=encfs-$(shuf -i 1-10000000000000000000 -n 1)
dd if=/dev/null of="$security_system" seek=$sectors bs=512
sudo losetup $loopdevice "$security_system"
sudo dmsetup create $mappername --table "0 $sectors crypt $cipher $key 0
$loopdevice 0 1 allow_discards"

#Put the system into an encrypted container
sudo dd if="$target_image" of=/dev/mapper/$mappername conv=fsync

sync && sudo dmsetup remove $mappername
sudo losetup -d $loopdevice

# Save data for subsequent operations
echo "cipher=$cipher" > security.info
echo "key=$key" >> security.info
```

暗号化されたシステムが暗号化されたテキストで、直接使用のために解読することはできません。 暗号化されたシステムを使用する際のシステム検証と同様に、Ramdisk は関与しています。 暗号化アルゴリズムとRamdiskキーを提供し、システムパーティションはdmsetupツールを使用して/dev/mapper/vrootノードに仮想化され、使用のためにマウントされます。 Ramdisk の設定については、Ramdisk 初期スクリプト設定セクションを参照してください。 システム・バージョンとは対照的に、システム暗号化用の暗号化キーは、Ramdiskファームウェアに直接保存できません。

3.2.2.1 キーストレージ

システム・バージョンとは対照的に、システム暗号化用の暗号化キーは、Ramdiskファームウェアに直接保存できません。 SDK は、デフォルトで misc.img にキーを保存します。Ramdisk は、misc.img からキーを読み、保存(RPMB またはセキュリティパーティション)を保護するために転送し、同時に misc.img をクリアします。 PC では、次のコマンドでキーを misc.img にパッケージ化できます。

```text
# The key is stored at an offset of 10K in the misc image by default.
MISC=misc.img                                             # Original misc file
key="af16857cf77982040e6dbeee739d00619847b0e16a25c8a9589b4ce93aced6b1"
dd if="$MISC" of=security-misc.img bs=1k count=10
echo -en "\x40\x00" >> security-misc.img                  # Declare that the key
length bit is 64 bytes (0x40)
echo -n "$key" >> security-misc.img                       # write key
skip=$[10 * 1024 + 64 + 2]
dd if="$MISC" of=security-misc.img seek=$skip skip=$skip bs=1
# Generate security-misc.img of the key
```

ラムディスクでは、キー処理プロセスが図に描かれています。

![RockchipLinuxセキュアブート開発者ガイド — en 28](/docs/rockchip-linux-secure-boot/assets/en-p028-figure-01.webp)

図では、RPMBからキーを読み書きするための操作は、KeyBoxソフトウェアを介して行われます。 また、KeyBoxが無許可使用のためにRamdiskから抽出されるのを防ぐため、特定のランタイム制限が実装されています。 例えば、PID=1 でプログラム内で実行し、Ramdisk で実行する必要があります。 KeyBox の詳細については、KeyBox セクションを参照できます。

### 3.3 Ramdiskの構成 {#33-ramdisk-configuration}

Linux SDK では、Ramdisk は Buildroot によって生成される小さなシステムで、カーネルと boot.img にパッケージ化されています。 システムセキュリティソリューションでは、Ramdiskは主にシステムの復号化または検証を担当しています。 システム復号化や検証が完了した後、switch_rootを使用して、ターゲットシステムに切り替えて、自己指示を行います。 利用目的に応じて、異なる構成が必要になります。

#### 3.3.1 Ramdisk初期スクリプトの設定 {#331-ramdisk-initial-script-configuration}

Ramdisk では、全てのタスクは /init (buildroot/output/rockchip_${chip}_ramboot/target/init) スクリプトで実行されます。 初期スクリプトは、システムのパッケージタイプに基づいてシステムを解読または検証し、vrootデバイスを均一に生成します。 一般的なプロセスは、A/Bシステム、システム検証、システム暗号化に対応している図で示されます。

![RockchipLinuxセキュアブート開発者ガイド — en 29](/docs/rockchip-linux-secure-boot/assets/en-p029-figure-01.webp)

[1] 暗号化されたシステムでは、システムパーティションの実際のサイズに応じてシステムスペースが拡大されます。

initスクリプトは、ビルドルート/ボード/ロックチップ/common/security- ramdisk-overlay/init.in によって変更および生成されます。 動作前に、システム・バージョンまたはシステム・暗号化の要件に応じて、対応するセキュリティ情報を作成します。 下記の操作を行います。

```text
cp buildroot/board/rockchip/common/security-ramdisk-overlay/init.in \
   buildroot/board/rockchip/common/security-ramdisk-overlay/init
init_file=buildroot/board/rockchip/common/security-ramdisk-overlay/init
optee_storage=RPMB #Depending on the actual hardware conditions, optee_storage is
filled with RPMB or SECURITY (security partition)
source security.info

# Choose between system-Encryption or System-Verity:
# - System-Verity
sed -i "s/ENC_EN=/ENC_EN=false/" $init_file
sed -i "s/OFFSET=/OFFSET=$hash_offset/" $init_file
sed -i "s/HASH=/HASH=$root_hash/" $init_file
sed -i "s/# exec busybox switch_root/exec busybox switch_root/" "$init_file"

# - System-Encryption
sed -i "s/ENC_EN=/ENC_EN=true/" $init_file
sed -i "s/CIPHER=/CIPHER=$cipher/" $init_file
sed -i "s/SECURITY_STORAGE=RPMB/SECURITY_STORAGE=$optee_storage/" $init_file
sed -i "s/# exec busybox switch_root/exec busybox switch_root/" "$init_file"
```

#### 3.3.2 ラムディスクコンパイル構成 {#332-ramdisk-compilation-configuration}

デフォルトでは、Ramdisk の構成は、一般的にロックチップ_&lt;chip_name&gt;_ramboot_defconfig です。 システム検証(システム検証)の目的に構成が設定されます。 お客様がシステム暗号化(システム暗号化)の要件がある場合、次の追加設定を追加します。

```text
BR2_PACKAGE_TEE_USER_APP=y # Refer to the KeyBox chapter configuration. Some SDKs
can be included "tee_aarch64_v2.config" directly.
BR2_PACKAGE_TEE_USER_APP_COMPILE_CMD="6432"
BR2_PACKAGE_TEE_USER_APP_TEE_VERSION="v2"
BR2_PACKAGE_TEE_USER_APP_EXTRA_TOOLCHAIN="$(PATH_TO_CROSS_COMPILE)"

BR2_PACKAGE_RECOVERY=y
BR2_PACKAGE_RECOVERY_UPDATEENGINEBIN=y # The encryption key is stored in misc,
and the Recovery option is to add the misc parsing program.
```

デフォルト設定には、Ramdisk 初期スクリプトの設定の init スクリプトを Ramdisk に置く、BR2_ROOTFS_OVERLAY+="board/rockchip/common/security-ramdisk-overlay/" が含まれます。 BR2_PACKAGE_TEE_USER_APP 関連の構成は、実際のニーズに応じて、KeyBox の章を参照してください。 Ramdiskの本質は完全な中間の層システムです、従ってそのコンパイルは規則的なBuildrootのコンパイルと同じです:

```text
cd buildroot
./build/envsetup.sh rockchip_${chip}_ramboot_defconfig   # chip: Fill in
according to actual situation
make # Firmware is generated in
output/rockchip_${chip}_ramboot/images/rootfs.cpio.gz
```

お客様が、Ramdisk を独自に用意し、以下の要件に従ってカスタマイズすることもできます。

1. ラムディスクには、システム検証とdmsetupがシステム暗号化のために使用できる、少なくともその頂点が利用可能なことを保証するLuxmetaツールセットが含まれている必要があります。

2. システム暗号化の場合、TEEプログラムでは暗号化キーの読み込み/書き込み操作を処理するポートが必要です。 UpdateEngineプログラムでは、キーを誤りから読み込むためにポートされる必要があります。この部分は独立したプログラムに分けることができます。また、別のソースからキーを渡すことができます。

3. Ramdiskの初期起動スクリプトは、新しいシステムをマウントする要件を満たすRamdisk初期スクリプト構成に基づいて変更する必要があります。

#### 3.3.3 ラムディスク包装 {#333-ramdisk-packaging}

生成されたRamdiskシステムは、カーネルファームウェアとboot.imgにパッケージ化する必要があります。 包装方法は、使用方法によって異なります。

```text
# Package it with kernel into boot.img, choose one of FIT / AVB solutions
cd ${RK_SDK_DIR} # SDK root directory
# FIT solution
./device/rockchip/common/scripts/mk-fitimage.sh boot.img \
    device/rockchip/${chip}/boot4recovery.its \
    kernel/arch/arm64/boot/Image \
    kernel/arch/arm64/boot/dts/rockchip/${RK_KERNEL_DTB} \
    kernel/resource.img \
    buildroot/output/rockchip_${chip}_ramboot/images/rootfs.cpio.gz

#AVB solution
./kernel/scripts/mkbootimg \
    --kernel kernel/arch/arm64/boot/Image \
    --ramdisk buildroot/output/rockchip_${chip}_ramboot/images/rootfs.cpio.gz \
    --second kernel/arch/arm64/boot/dts/rockchip/${RK_KERNEL_DTB} \
    -o boot.img
```

上記に生成されたboot.imgに署名してください。 FITファームウェアのシグネチャーエクステンションコマンド3またはAVBファームウェアシグネチャを参照してください。

## 4. . キーボックス {#4-keybox}

パーティションやシステム暗号化を使用する場合は、キーを格納するための場所が必要です。 通常、キーは、RPMB または OPTEE によるセキュリティパーティションに保存されます。 このコードはメーカーの秘密鍵と直接やり取りするように設計されていますので、一般的にメーカーはこの部分自体を設計するだろうと期待しています。 ただし、一部の顧客は、OPEEに精通していない可能性があることを考えると、SDKには、KeyBoxと呼ばれる例のコードが含まれている。 デモ目的でシステム暗号化で使用されます。(コードを再ファクタリングするためには推奨されます) OPTEE関連のコードは、&lt;SDK&gt;/外部/セキュリティに含まれています。そして、バイナリとrk_tee_userの2つのリポジトリが含まれます。 binには、非公開コードとヘッダーのプレコンパイル部分が含まれており、OPEEの基礎ライブラリを形成しています。 rk_tee_userは、お客様自身のCA/TAをコンパイルするプロジェクトで、デモテストプロジェクトも含まれています。 OPTEEの使い方については、詳しい説明を記載するRockchip_Developer_Guide_TEE_SDK_CN.pdfのドキュメントを参照してください。 ここでは、KeyBoxプログラムのコンパイル方法に焦点を当てます。

### 4.1 独立コンパイル {#41-independent-compilation}

KeyBox のコードは &lt;SDK&gt;/buildroot/package/rockchip/tee-user-app にあります

```text
# tree buildroot/package/rockchip/tee-user-app/
buildroot/package/rockchip/tee-user-app/
├── Config.in
├── extra_app
│   ├── host
│   │   ├── main.c
│   │   └── Makefile
│   └── ta
│       ├── include
│       │   ├── ta_keybox.h
│       │   └── user_ta_header_defines.h
│       ├── keybox.c
│       ├── Makefile
│       └── sub.mk
└── tee-user-app.mk
```

コンパイル時に、extra_app の下のホストとタをそれぞれ rk_tee_user に置きます。

```text
# tree rk_tee_user/v2/host/extra_app/ rk_tee_user/v2/ta/extra_app/
rk_tee_user/v2/host/extra_app/
├── main.c
└── Makefile
rk_tee_user/v2/ta/extra_app/
├── include
│   ├── ta_keybox.h
│   └── user_ta_header_defines.h
├── keybox.c
├── Makefile
└── sub.mk
```

rk_tee_userのコンパイルは、同時にCA(keybox_app)とTAプログラムを生成します。 異なる環境で動作する2つのプログラム。 CA はシステムのユーザスペースで実行され、コンパイルチェーンはシステムコンパイルチェーンと一致しています。 トラストゾーン環境でTAが実行され、コンパイルチェーンはBL32(TEE)と一致する必要があります。 特別な宣言がなければ、デフォルトは32ビットのコンパイルチェーンです。 そのため、rk_tee_userコンパイルには2つの異なるコンパイルチェーン構成が必要になる場合があります。 64ビットシステムとTAを32ビットシステムとして呼び出す。

```text
cd rk_tee_user/v2 # v1 is the same, but the compilation directory is different.
./build.sh 6432
ARM32_TOOLCHAIN=${ARM32_CROSS_COMPILER_PATH} \
AARCH64_TOOLCHAIN=${AARCH64_CROSS_COMPILER_PATH} \
./build.sh 6432                     # Compile 64-bit CA, 32-bit TA
# Generate program:
# out/ta/extra_app/8c6cf810-685d-4654-ae71-8031beee467e.ta
# out/extra_app/keybox_app
```

### 4.2 tee_user_appのコンパイル {#42-tee_user_app-compilation}

KeyBox プログラムは、tee_user_app パッケージを使用してビルドルートとコンパイルされます。 たとえば、32ビットTAコンパイルで64ビットシステムを取ると、コンパイルを達成するために次のコンテンツを設定します。

```text
BR2_PACKAGE_TEE_USER_APP=y
BR2_PACKAGE_TEE_USER_APP_COMPILE_CMD="6432"
BR2_PACKAGE_TEE_USER_APP_TEE_VERSION="v2"
BR2_PACKAGE_TEE_USER_APP_EXTRA_TOOLCHAIN="$(PATH_TO_CROSS_COMPILE)"
```

生成されたKeyBoxプログラムとTAはシステムに自動的に統合されます。

### 4.3 カーネルで OPTEE を有効にする {#43-enable-optee-in-kernel}

KeyBox は、OPEE 機能に基づいて開発されています。 ご使用の際は、カーネルにOPEEサポートを追加いたします。

```text
CONFIG_TEE=y
CONFIG_OPTEE=y
```

同時に、dts の optee ノードを構成します。

```text
optee: optee {
        compatible = "linaro,optee-tz";
        method = "smc";
        status = "okay";
}
```

### 4.4 KeyBox変更推奨事項 {#44-keybox-modification-recommendations}

KeyBox セクションでは、キーストレージの一般的な操作をリストし、これはすべての顧客にオープンソースソリューションです。 キーストレージのセキュリティを強化するために、顧客はKeyBoxプログラムに修正を行い、次の提案を検討することをお勧めします。 KeyBoxの使用法環境は安全な環境にあり、FITセキュリティソリューションまたはAVBセキュリティソリューションと一緒に使用する必要があります。 TAファイルは、Rockchip_Developer_Guide_TEE_SDK_CN.pdf文書の章5、TA署名に従って署名することができます。 署名後、第三者は、お客様のデバイス上でカスタムTAを実行できません。 CA の使用環境を厳格に制限し、CA がコピーされた後、他の非安全な環境でキーが読み出されるのを防ぐことができます。 デフォルトコードでは、KeyBoxはどんな状況下でもキーの書き込み操作を実行できますが、Ramdisk 内のキーと PID=1 のプログラム内でのみ読み込むことができます。 CA-TA のインタラクションを変更します。 デフォルトコードでは、CA-TA のインタラクションで、単純なランダムな検証が実行されます。 CA-TA のインタラクションにエラーがある場合、ランダムキーは直接出力されます。

## 5. .. 安全な情報バーン {#5-secure-information-burning}

### 5.1 キーハッシュ {#51-key-hash}

異なるチップは、安全なストレージのために異なるメディアを使用します。 製品バージョンに基づいてチップで使用したストレージメディアを確認し、必要な手順に従ってください。

#### 5.1.1 OTP(オタク) {#511-otp}

チップがセキュアブート機能を有効にするには、チップのOTPピンがローダーフェーズ中に電源が入っていることを確認してください。 AndroidTool(Windows)/ upgrade_tool(Linux)を使用してファームウェアをダウンロードします。 最初に再起動すると、LoaderはキーのハッシュをOTPに書き込む責任があり、セキュアブートを有効にします。 次回の再起動時にファームウェアは保護モードになります。

![RockchipLinuxセキュアブート開発者ガイド — en 35](/docs/rockchip-linux-secure-boot/assets/en-p035-figure-01.webp)

#### 5.1.2 eFuse {#512-efuse}

チップがeFuseを使用してセキュアブート機能を有効にすると、VCC_IOはSomasRom状態(デフォルトハードウェア状態)で電源を持っていることを確認し、VCC_EFUSEは、次の電力制御回路が必要です。

![RockchipLinuxセキュアブート開発者ガイド — en 35](/docs/rockchip-linux-secure-boot/assets/en-p035-figure-02.webp)

ツール/ウィンドウ/ eFusetool_vXX.zip を使用して、ボードを MaskRom 状態にします。 署名されたupdate.imgまたはMiniloader.binを選択し、「スタート」をクリックしてeFuseを焼く。

![RockchipLinuxセキュアブート開発者ガイド — en 36](/docs/rockchip-linux-secure-boot/assets/en-p036-figure-01.webp)

正常にeFuseを燃焼した後、電源遮断し、ボードを再起動し、SomasRomモードに入り、他の署名済みのファームウェアをボードにダウンロードします。

### 5.2 注文の保安情報 {#52-custom-security-information}

セキュリティー情報をカスタマイズするためには、OPEE ストレージを使用することをお勧めします。 詳細はRockchip_Developer_Guide_TEE_SDK_CN.pdfドキュメントをご覧ください。

## 6. .. セキュリティデモ {#6-security-demo}

前のセクションでは、ファームウェアのセキュリティソリューションをゼロから構築する方法について説明します。 セットアッププロセスを簡素化するため、SDKは一般的なコンパイルスクリプトbuild.shに統合される複数の管理スクリプトを提供します。 シンプルな構成で、システム暗号化やシステム検証ができます。 注意:このセクションでは、原則と操作の詳細な説明は提供していません。 業務内容の理解が必要な場合は、上記セクションを参照してください。 簡略化スクリプトについては、共通SDKに基づいて開発されています。 ただし、SDKが反復的に更新されるため、SDKのバージョンによっては共通SDKと競合する場合がありますので、各SDKバージョンでは、単純化されたスクリプトが正しく動作するのは保証できません。 単純化されたスクリプトでエラーが発生した場合は、以前のセクションを参照し、デバッグをお試しください。

ファームウェアのセキュリティの感度が向上し、このソリューションはすべての顧客のためのオープンソースであるため、システムの設定を迅速に進めながら、その原則を徹底的に分析し、ソリューションを変更して独自の基準を満たす安全なファームウェアを作成することをお勧めします。

### 6.1 SDK の設定 {#61-sdk-configuration}

SDK のルートディレクトリでは、SDK コンパイル設定用のメニュー設定を行えます。 RK_SECURITY でセキュリティ関連の構成が一元化されます:

![RockchipLinuxセキュアブート開発者ガイド — en 37](/docs/rockchip-linux-secure-boot/assets/en-p037-figure-01.webp)

sdetailed の設定は次の通りです:

```text
RK_SECURITY                             # Security function is enabled

RK_SECUREBOOT_FIT                       # Basic security function mode, choose
one of FIT / AVB
RK_SECUREBOOT_AVB

RK_SECURITY_OPTEE_STORAGE_RPMB          # OPTEE Secure Storage Medium，choose one
between the two
RK_SECURITY_OPTEE_STORAGE_SECURITY      # Choose RPMB for eMMC storage and
SECURITY for flash storage.

RK_SECURITY_CHECK_SYSTEM_BASE           # Just check loader + uboot + boot
RK_SECURITY_CHECK_SYSTEM_VERITY         # Add rootfs verification to the base
RK_SECURITY_CHECK_SYSTEM_ENCRYPTION     # Add rootfs encryption to the base

RK_SECURITY_INITRD_BASE_CFG             # When there is rootfs verification or
encryption, ramboot needs to be configured
RK_SECURITY_INITRD_TYPE
RK_SECURITY_FIT_ITS

RK_SECURITY_BURN_KEY                    # Enable public key hash burning function
```

RK_SECURITY_BURN_KEY に注目してください。 デバッグ中に便利な日本酒はデフォルトでクローズします。 閉じると、キーハッシュは OTP に書かれていないので、デフォルトでは loader.bin は安全と見なされます。検証を必要としません。置換できます。 しかし、ローダーから始まると、厳密な検証は、OTPを焼くプロセスに類似したu-ブートに適用されます。 正式な製品を製造する際には、このオプションを開き、キーハッシュを焼くようにしてください。 上記のオプションを設定した後、./build.sh を使うか、ビルドすることも可能です。 このプロセスでは、エラーメッセージやプロンプトに基づいて解決できるエラーが発生することがあります。 あるいは、ドキュメントに従って変更を継続できます。 コンパイル時にチェックするエラーは重要な設定のみをチェックし、

SDK 間でのデフォルト設定は異なります。 その結果、ファームウェアが完全に機能するセキュリティ機能を備えているため、最終検証は必須となります。 問題がある場合、まずファームウェアの検証の一部が問題となっているかを確認し、特定のデバッグ手順のドキュメントを参照してください。

### 6.2 詳細設定 {#62-detailed-configuration}

#### 6.2.1 主生成 {#621-key-generation}

主世代

```text
./build.sh createkeys
```

システム暗号化が使用される場合、ユーザパスワードはU-Bootのroot権限で保存します

```text
echo "Password for sudo" > u-boot/keys/root_passwd
```

暗号化システムを構築すると、システムのループバック機能が使用されます。 コンパイルコンピューターにroot操作権限を持つユーザが必要です。つまり、このメソッドはサーバー環境でコンパイルできないということです(ユーザがroot権限を持っている限り)。

#### 6.2.2 Uボット修正 {#622-u-boot-modification}

製品バージョンの「カーネル検証方法」によると、U-Bootの設定は次のように分けられます。FITソリューションは追加する必要があります。

```text
CONFIG_FIT_SIGNATURE=y
CONFIG_SPL_FIT_SIGNATURE=y
```

AVBソリューションは、AVBのUボットにかなり少ない変更を加える必要があります。詳細は、AVB U-boot Configurationを参照してください。

#### 6.2.3カーネルの修正 {#623-kernel-modification}

カーネルは、OPEE と Device Mapper の設定を追加する必要があります。

```text
CONFIG_BLK_DEV_DM=y
CONFIG_DM_CRYPT=y
CONFIG_BLK_DEV_CRYPTOLOOP=y
CONFIG_DM_VERITY=y

CONFIG_TEE=y                 # It is required in encryption system
CONFIG_OPTEE=y               # It is required in encryption system
```

DTS ファイルは、OPEE ノードを追加する必要があります。

```text
optee: optee {
        compatible = "linaro,optee-tz";
        method = "smc";
        status = "okay";
}
```

#### 6.2.4 ビルドルート修正 {#624-buildroot-modification}

ビルドルート システム構成は追加する必要があります。

```text
BR2_ROOTFS_OVERLAY+="board/rockchip/common/security-system-overlay"
```

#### 6.2.5 ラムディスク修正 {#625-ramdisk-modification}

デフォルトでは、システム検証に従って、Ramdisk の設定が構成されます。 システム暗号化に変更する必要がある場合は、次の設定を追加する必要があります。

```text
BR2_PACKAGE_TEE_USER_APP=y                   # Refer to the KeyBox chapter
configuration. Some SDKs can directly include "tee_aarch64_v2.config"
BR2_PACKAGE_TEE_USER_APP_COMPILE_CMD="6432"
BR2_PACKAGE_TEE_USER_APP_TEE_VERSION="v2"
BR2_PACKAGE_TEE_USER_APP_EXTRA_TOOLCHAIN="$(PATH_TO_CROSS_COMPILE)"

BR2_PACKAGE_RECOVERY=y
BR2_PACKAGE_RECOVERY_UPDATEENGINEBIN=y     # The encryption key is stored in
misc, and the Recovery option is to add the misc parser
```

### 6.3 検証方法 {#63-verification-method}

文書に記載されているセキュリティソリューションは、ローダー、信頼、Uボット、ブート、システムなど、いくつかのレベルを保護する。 ドキュメントのメソッドを継承し、安全なファームウェアを構築し、キーを正しくダウンロードし、システムが正常に起動します。 異常な起動問題がある場合、まずはトラブルシューティングを行ってください。

次に、鍵が置換されたファームウェアやファームウェアを用意します。 セキュアなシステムの保護されたパーティションで設定した2番目のファームウェアから任意のイメージを置き換えると、システムが起動できない状態になります。 交換プロセス中に、保護が特定のパーティションで侵害されていることを見つけた場合は、認証のどの部分が失敗したかを識別するために、パーティションセキュリティプロセス図を参照してください。 それから、ドキュメントの特定のセクションを調べて、設定を確認してください。

### 6.4 デバッグ方法 {#64-debugging-method}

初期処理がシステムに正しく移行できない場合は、DEBUG関数をデバッグして、プライベートプリントを追加することができます。 手順に従って、Ramdisk初期スクリプト設定で実行時間の状態を判断します。

```text
diff --git a/board/rockchip/common/security-ramdisk-overlay/init.in
b/board/rockchip/common/security-ramdisk-overlay/init.in
index 756d0b5375..c3267e28b1 100755
--- a/board/rockchip/common/security-ramdisk-overlay/init.in
+++ b/board/rockchip/common/security-ramdisk-overlay/init.in
@@ -16,7 +16,7 @@ BLOCK_TYPE_SUPPORTED="
 mmcblk
 flash"

-MSG_OUTPUT=/dev/null
+MSG_OUTPUT=/dev/kmsg
 DEBUG() {
        echo $1 > $MSG_OUTPUT
 }
```

## 7. . リファレンス {#7-references}

Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdf Rockchip-Secure-Boot-Application-Note-V1.9.pdf Rockchip-Secure-Boot2.0.pdf Rockchip_Developer_Guide_TEE_SDK_CN.pdf SDK/kernel/ドキュメンテーション/デバイザー/ https://android.googlesource.com/platform/external/avb/+/master/README.md https://source.android.google.cn/security/verifiedboot/dm-verity

## 中国語 V4.1.1 追加と交換構成 {#chinese-v411-additions-and-replacement-configuration}

### 1.4 主要タイプ(中国語 V4.1.1) {#14-key-types-chinese-v411}

以下の表は、該当するチップとユースケースのキー、ストレージ、目的、プロビジョニングステージを識別します。

| 主キー | ストレージ [1] | 目的 | 提供の規定 |
| --- | --- | --- | --- |
| セキュアブート公共キーハッシュ | OTP または EFUSE の | U-Boot を経由して bootrom を検証します。 FIT は、ブート/回復も検証します。 | SPLファームウェアのプロビジョニング(eFuse:PC-tool制限を参照してください)。 |
| アクセシビリティ permanent_attributes.bin | OTP または RPMB [2] | AVBのみ [3]. OTP は、 RPMB を優先します。 vbmeta と AVB の fastboot データを検証します。vbmeta は、boot/Recovery を検証します。 | Uボット、Fastboot |
| アクセシビリティ permanent_attributes_cer.bin | EFUSE(ソースラベル) | AVBのみ [3]; OTP SoCs をスキップします。 RPMBに保存されているpermanent_attributes.binを指定します。 | Uボット、Fastboot |
| システム暗号化キー [4] | RPMB [2] | システムを解読します。 デモは、最初の起動時に、miscからRPMBにクリアテキストキーを移動し、miscを上書きします。 | ラムディスク、キーボックス |

[1] ストレージ領域は、セキュアストレージで記述されています。 [2] RPMBは、eMMCに固有のものです。セキュリティは、eMMC以外のデバイスに代わるものとして使用します。 [3] プラットフォームテーブルを参照してください。

[4] システム暗号化を参照してください。 デモは初期に、クリアテキストキーを誤って配置し、最初の起動時にストレージを保護し、クリアテキストを上書きするために転送します。

中国語 V4.1.1、ソースページ 9:

```text
# 1. 放key的⽬录：keys
mkdir -p keys

# 2. 使⽤RK的"rk_sign_tool"⼯具⽣成RSA2048的私钥privateKey.pem和publicKey.pem，分别更名存放为：
keys/dev.key和keys/dev.pubkey。命令为：
../rkbin/tools/rk_sign_tool kk --bits 2048 --out $(pwd)/keys/
ln -s privateKey.pem keys/dev.key
ln -s publicKey.pem keys/dev.pubkey

# 3. 使⽤-x509和私钥⽣成⼀个⾃签名证书：keys/dev.crt （效果本质等同于公钥）
openssl req -batch -new -x509 -key keys/dev.key -out keys/dev.crt
```

#### 2.1.2 FIT rkbinの設定(中国語の配置を更新) {#212-fit-rkbin-configuration-new-chinese-placement}

rkbin/RKTRUSTでは、RK3308のソースのRK3308TRUST.iniの一例を探し、次の設定を変更します。 これは、RK3308がプラットフォームテーブルでFITを使用するという主張ではなく、ソース例です。

中国語 V4.1.1、ソースページ 10:

```text
[BL32_OPTION]
SEC=0
```

次のように変更します。

中国語 V4.1.1、ソースページ 10:

```text
[BL32_OPTION]
SEC=1
```

RK3288TOS.iniなどのTOSフォーマットの信頼は、デフォルトでBL32_OPTIONを有効にします。 中国語 AVB セクション 2.2.2.1 は、この共有設定に戻ります。

中国語 V4.1.1、ソースページ 10:

```text
# 必选。
CONFIG_OPTEE_CLIENT=y
CONFIG_OPTEE_V1=y           #RK312x/RK322x/RK3288/RK3228H/RK3368/RK3399 与V2互斥
CONFIG_OPTEE_V2=y           #RK3308/RK3326/RV1126B 与V1互斥
CONFIG_SPL_ROCKCHIP_SECURE_OTP=y
CONFIG_FIT_SIGNATURE=y
CONFIG_SPL_FIT_SIGNATURE=y

# 可选。
CONFIG_FIT_ROLLBACK_PROTECT=y       # boot.img防回滚
CONFIG_SPL_FIT_ROLLBACK_PROTECT=y   # uboot.img防回滚
CONFIG_SPL_ROVOKE_PUB_KEY=y         # 密钥撤销

# RV1126B新增keylad模块，需要开启keylad相关配置。
CONFIG_SPL_KEYLAD=y
CONFIG_SPL_KEYLAD_SUPPORT=y
CONFIG_ROCKCHIP_CIPHER=y
CONFIG_SPL_ROCKCHIP_CIPHER=y
```

#### 2.1.5 キーの取消(RV1126Bだけ) {#215-key-revocation-rv1126b-only}

RV1126B は、ここで説明したリボカレーション手順をサポートしています。 (1) オリジナルのキーを u-boot/ori_keys に置き、u-boot/keys の新しいキーで生成します。 FIT のキー生成で生成します。 (2) 次の U-Boot オプションを有効にします。

中国語 V4.1.1、ソースページ13:

```text
CONFIG_SPL_ROVOKE_PUB_KEY=y
```

(3) U ボット署名手順を使用してビルドとフラッシュ: 新しいキーが書かれ、有効になっています。 (4) 以降の操作でマクロを無効化します。

中国語 V4.1.1、ソースページ13:

```text
CONFIG_SPL_ROVOKE_PUB_KEY=n
```

ori_keysは不要で、通常ビルドします。 (5) 現在の U ボットはデフォルトで 1 つのリボケーションをサポートしています。 複数のリボケーションは、Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdfの関連手順を必要とします。 このプラットフォーム固有の置換は、OTP/eFuseプログラミングの消去や逆転ではありません。

#### 2.2.8 セキュリティパーティション付きAVB予防措置 {#228-avb-precautions-with-the-security-partition}

セキュリティストレージを選択した場合は、中国のソースは、検証済みのUボットコードでロックを強制する簡略化されたAVB変更が必要です。 論理パーティションが消去されると、セキュリティに保存されたAVBロック状態が失われる可能性があるため、デフォルトのロック解除初期化と保護の損失を引き起こします。 RPMBは認証されたアクセスを必要とし、ここで説明する同じ誤った検証動作を持っていません。 セキュリティが確実に安全なブートを停止する古い英語の主張に依存しないでください。

|  | システム・バージョン | システム暗号化 |
| --- | --- | --- |
| ディスク上 | クリアテキスト | テキスト |
| システムキー | Boot.img(ソースワーキング、ルートハッシュの明確化を参照してください)でクリアテキスト公開鍵 | RPMBの暗号化されたキー [1] |
| 反コピー | いいえ | はい |
| 反タンパー | はい。不正な変更により、I/O エラーが発生します。 | はい、ソースで;変更は、認証された統合保証ではなく、誤った復号化を生成します |
| ファイルシステムのサポート | すべてのファイルシステム、読み取り専用マウントのみ | UBIFSなし; 読み書きマウント [2] |

[1] デモは、最初に、クリアテキストキーを誤って保存し、最初の起動時にRPMBに転送し、誤ったキーを上書きします。 [2] UBIFSは書き込み可能なブロックデバイスを露出しません。そのため、この書き込み可能な暗号化方式は適用できません。 読み取り専用暗号化では、まずUBI_SQUASHFSに変換します。これは、UBIFSよりも読み取り専用で一般的に小さいです。 ソースは、UBI_SQUAHSFS を誤って綴り、ツールをチェックするときの区別を保存します。

中国語 V4.1.1、ソースページ 31:

```text
BR2_PACKAGE_TEE_USER_APP=y # 参考KeyBox章节配置，部分SDK可以直接 include "tee_aarch64_v2.config"
或 "tee_arm_v2.config"
BR2_PACKAGE_TEE_USER_APP_COMPILE_CMD="6432" # 32位处理器件，填写"3232"
BR2_PACKAGE_TEE_USER_APP_TEE_VERSION="v2"
BR2_PACKAGE_TEE_USER_APP_EXTRA_TOOLCHAIN="$(PATH_TO_CROSS_COMPILE)" #
BR2_PACKAGE_TEE_USER_APP_COMPILE_CMD="6432" 需要补充32位编译链

BR2_PACKAGE_RECOVERY=y
BR2_PACKAGE_RECOVERY_UPDATEENGINEBIN=y # 加密Key是存放在misc中的，Recovery 选项是为了添加misc解析
程序
```

### 4.1 セキュリティーパーティション (中国語 V4.1.1) {#41-security-partition-chinese-v411}

非eMMCデバイスは、OPEEセキュアストレージのセキュリティパーティションをRPMB代替として必要とします。 利用可能な場合の優先回転数:セキュリティは論理的なパーティションであり、誤って消去することができます。 コンテンツは暗号化され、パーティションを直接読み込むことで復号化することはできません。 バックアップ用に1M、ハーフ(512K)の最小サイズが予約可能です。 一般的な4Mの割り当てはAVBの例と異なります。

#### 4.3.1 tee_user_appビルドの失敗 {#431-tee_user_app-build-failures}

ビルドルートがtee_user_appをビルド中に失敗した場合、以下の一般的なエラーを診断し、パッケージのクリーンかつ再構築を行います。

中国語 V4.1.1、ソースページ 34:

```text
cd buildroot/output/${system_name}
make tee_user_app-dirclean # 或者 rm build/tee_user_app* -rf

make tee_user_app # 或者重新编译整个buildroot⼯程
```

一般的なエラー:

1. Crypto.Signature というモジュールは、ビルドホストに欠落している Python の暗号化依存性を示すものはありません。 ソースの履歴コマンドは、グローバルパッケージ削除を自動的に適用しません。

中国語 V4.1.1、ソースページ 34:

```text
pip uninstall Crypto
pip uninstall pycrypto
pip install pycrypto
```

2. ModuleNotFoundError: 'Cryptodome' というモジュールはありません。 ソースインストールコマンドは pip3 をインストールします。 [-user] pycryptodomex で、 [-user] はオプションの引数を記述しない、リテラルブラケットではありません。 古いSDKは、tee_user_appビルドエラーを止めなかったため、故障を隠す可能性があります。 以下のrk_tee_userパッチを確認してください。それなしで、tee_user_appを独立してコンパイルし、成功を確認してください。

中国語 V4.1.1、ソースページ 35:

```text
commit 2dcba4774da20ee5f4aebfe6c797eb3ee555468d
Author: Zain Wang <wzz@rock-chips.com>
Date:   Sat May 11 11:47:38 2024 +0800

 v1/v2: add errexit for build.sh

 Easier to be called by other scripts.

 Signed-off-by: Zain Wang <wzz@rock-chips.com>
 Change-Id: I7f8ff92d800ffec580c6f4fbba19c5f5c948ba23
```

### 4.5 TEEセキュリティレベル {#45-tee-security-level}

一部のプラットフォームでは、デバッグとデフォルトで低レベルに弱いTEEレベルを明示しています。プラットフォームテーブルを参照してください。 構成不可能なプラットフォームは、強力なスキームにデフォルトで設定できます。 生産装置は強い方式を使用する必要があります。 プラットフォーム固有の手順でRockchip_Developer_Guide_TEE_SDK_CN.pdfに従ってください。

### 4.7 TEE SDK の使用状況 {#47-tee-sdk-usage}

詳細情報: Rockchip_Developer_Guide_TEE_SDK_CN.pdf。

中国語 V4.1.1、ソースページ 39:

```text
./build.sh security-createkeys
```

中国語 V4.1.1、ソースページ 39:

```text
CONFIG_BLK_DEV_DM=y
CONFIG_DM_CRYPT=y
CONFIG_DM_VERITY=y
CONFIG_BLK_DEV_LOOP=y
CONFIG_CRYPTO_USER=y
CONFIG_CRYPTO_USER_API_HASH=y
CONFIG_BLK_DEV_CRYPTOLOOP=y        # 低于 Kernel 6.1 的需要选上

CONFIG_TEE=y                                           # 加密系统必须选
CONFIG_OPTEE=y                                     # 加密系统必须选
```

Buildroot に次のパッチが含まれている場合、セキュリティシステム上書きの変更はスキップできます。

中国語 V4.1.1、ソースページ40:

```text
commit adf939df39823efa3e017463bc707a42e891e308
Author: Zain Wang <wzz@rock-chips.com>
Date:   Thu Nov 28 14:31:21 2024 +0800

board: security: Remove S00mount_sys.sh in security-system

Using "mount --move" in ramboot to mount devtempfs,
Other base serives can be mounted by system.

Signed-off-by: Zain Wang <wzz@rock-chips.com>
Change-Id: I3f29965ebcdfb02f311689c26e2d5d9718377e
```

システム暗号化が使用される場合、上記のTEEセキュリティレベルの硬化を完了します。

### 6.5 サードパーティ製システム {#65-third-party-systems}

以前のスクリプトは、Buildroot をターゲットにします。 ビルドルート以外のシステムでは、update.img をパッケージ化する前にサードパーティのイメージを処理します。 SDKスクリプトがこれをサポートするかどうかを確認してください。

中国語 V4.1.1、ソースページ41:

```text
# ./build.sh --help | grep security

security-createkeys                     create keys for security
security-misc                           build misc with system encryption key
security-ramboot[:system_image]         build security ramboot
security-system[:system_image]          build security system
clean-security                          cleanup security
```

セキュリティシステム上の[:system_image]サフィックスは、サードパーティの画像サポートを示します。

SDK のセキュリティ設定で、まず、完全なセキュリティデモビルドを完了します。 処理は、その設定に従いますが、ビルドルートのターゲットをサードパーティのイメージに置き換えます。 たとえばDebianイメージ:&lt;SDK&gt;/debian/linaro-rootfs.img.

中国語 V4.1.1、ソースページ 42:

```text
cd <SDK>
./build.sh security-system:debian/linaro-rootfs.img
# 在⽬标系统同级⽬录下，⽣成处理好的安全固件`debian/security_system.img`和安全信息⽂件
`debian/security.info`

./build.sh security-ramboot:debian/linaro-rootfs.img
# ⽣成附带安全信息的`ramboot`，打包并签名成`output/firmware/boot.img`

cd output/firmware
ln -rsf ../../debian/security_system.img/security_system.img rootfs.img
./build.sh updateimg
# 重新链接rootfs.img，并打包成update.img
```

これらのスクリプトオプションが不在の場合、手動でシステム処理とRamdisk設定に従ってシステムとラモボットを処理します。

## 7. . ユーザー パーティションのセキュリティ {#7-user-partition-security}

### 7.1 ユーザーパーティション暗号化 {#71-user-partition-encryption}

PC上でユーザーパーティションイメージを暗号化します。

中国語 V4.1.1、ソースページ 42:

```text
./device/rockchip/common/scripts/mk-security.sh system system-encryption
path_to_userdate_img
# path_to_userdate_img统计⽬录下，⽣成安全固件security_system.img和安全信息security.info

cat $(dirname "path_to_userdate_img")/security.info
touch="2024-12-27 15:46"
sectors=8972288
cipher=aes-cbc-plain
key=af16857cf77982040e6dbeee739d00619847b0e16a25c8a9589b4ce93aced6b1
```

たとえばuserdataなどのターゲットパーティションにsecurity_system.imgをフラッシュします。 デバイス上で、security.info からの値を使用して暗号化された userdata をマウントします。

中国語 V4.1.1、ソースページ 42:

```text
dmsetup create userdata --table "0 ${sectors} crypt ${cipher} ${key} 0 /dev/block/by-
name/userdata 0 1 allow_discards"
# ⽣成 /dev/mapper/userdata 节点

mount /dev/mapper/userdata userdata
# 挂载加密分区到userdata节点
```

抽出されるファイルシステムに直接ではなく、暗号化キーを別々に保存します。 ストレージのオプションは、KeyBox または TEE ガイドを参照してください。

### 7.2 ユーザー分割検証 {#72-user-partition-verification}

PC上のユーザーパーティションイメージの検証データを用意します。

中国語 V4.1.1、ソースページ 43:

```text
./device/rockchip/common/scripts/mk-security.sh system system-verity path_to_userdate_img
# path_to_userdate_img统计⽬录下，⽣成安全固件security_system.img和安全信息security.info

cat $(dirname "path_to_userdate_img")/security.info
touch="2024-12-27 15:46"
hash_offset=4595908608
root_hash=23ea81cdc7f0b903257bcfd38c734064226a8b5d4e59493218418ec0c2fcd743
```

Flash security_system.img は、例えばユーザデータに。 検証されたパーティションをマウントするためにsecurity.infoを使用します。 ソースのvroot/userdataのmapper-nameの不一致は、以下に議論されます。

中国語 V4.1.1、ソースページ 43:

```text
veritysetup --hash-offset=${hash_offset} create vroot /dev/block/by-name/userdata
/dev/block/by-name/userdata ${root_hash}
# ⽣成 /dev/mapper/userdata 节点

mount /dev/mapper/userdata userdata
# 挂载加密分区到userdata节点
```

## 8. . SDK固有の処理 {#8-sdk-specific-handling}

### 8.1 RK3506 SDK {#81-rk3506-sdk}

RK3506 は、小さな RAM/ストレージをターゲットにし、TEE のランタイムメモリを一切保持しません。 システム暗号化、KeyBox、またはOPEEの場合、手動でTEEを有効にします。 SDK では、メニュー設定を行い、TRUST ファームウェアの設定を追加します。

中国語 V4.1.1、ソースページ 43:

```text
RK_UBOOT_TRUST_INI="RK3506TOS_TA.ini"
```

カーネルDTSでTEEランタイムメモリを準備:

中国語 V4.1.1、ソースページ 44:

```text
+&reserved_memory {
+       ta_tee:ta-tee@3c00000 {
+               reg = <0x03c00000 0x00400000>;
+               no-map;
+       };
+};
```

これらの手順がなければ、TA の呼び出しはコード 0xffff0008 起源 0x3 で失敗した TEEC_Opensession を報告するかもしれません。 同じエラーは、欠落したメモリ/ファームウェアが唯一の原因であることを証明しません。

### 8.2 RVシリーズ IPC SDK {#82-rv-series-ipc-sdk}

RV IPC SDK ディレクトリのレイアウトは一般的な SDK と異なるため、このドキュメントのセキュリティデモは直接使用できません。 原則と独立したコンパイルは参照のままです。 IPC SDK ビルドスクリプトは、対応するチップのクイックスタートドキュメントに従います。

## 9. . 更新された参照 {#9-updated-references}

Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdf;Rockchip-Secure-Boot-Application-Note-V1.9.pdf;Rockchip-Secure-Boot2.0.pdf;SDK/kernel/Documentation/device-mapper/;https://android.googlesource.com/platform/external/avb/+/master/README.md; https://source.android.google.cn/security/verifiedboot/dm-verity.

### 9.1 その他のセキュリティ文書 {#91-other-security-documents}

&lt;SDK&gt; / ドキュメント: OPTEE — Rockchip_Developer_Guide_TEE_SDK_CN.pdf; 顧客OTPフィールド — Rockchip_Developer_Guide_OTP_CN.pdf; ボードコピー防止 — Rockchip_Developer_Guide_Anti_Copy_Board_CN.pdf; 暗号化/HWRNG — Rockchip_Developer_Guide_Crypto_HWRNG_CN.pdf.

## バージョンの調整と実行チェック {#version-reconciliation-and-execution-checks}

- 中国語は9つの章を持っています。英語は7を持っています。 新規材料には、キーテーブル、RV1126Bキーラダー/リボベーション、AVBセキュリティパーティションリスク、TEEレベル/ビルド障害、サードパーティシステム、ユーザーパーティション、RK3506 / RV IPCが含まれます。 下記の通りです。 歴史ある英語ストレージは、RK3288をリストします。これは、新しいプラットフォームテーブルでのサポートの主張ではありません。 中国語は特定のモデルと単語を単語する広いRK356Xを取り替えます。
- 古い比較には4つの基準があります。中国語はファイルシステムのサポートを追加します。 システム・バージョンの「クリアテキスト公開鍵」は、秘密の復号化キーではなく、信頼できるルートハッシュと検証メタデータへのコンテキストを指しています。 aes-cbc-plain は認証タグがありません。 ソースの反改ざん主張は、暗号化の完全性やアクティブ・改ざんの保証ではなく、破損した復号化を記述します。適切な検証/認証メカニズムを使用してください。
- 中国のアップデートRSAは$(pwd)/keys/およびキー生成に出力しました。/build.shのセキュリティクリエイトキー(英語:現在のディレクトリと作成キー)。 tee_arm_v2.config と強力な TEE の要件を追加します。 CONFIG_BLK_DEV_CRYPTOLOOPは6.1以下のカーネルにマークされています。 SDK と一致し、相互に排他的な OPTEE V1/V2 の選択肢を組み合わせません。
- セキュリティは、RPMBと等しいものではありません。 英語は、強制的な消去が通常のセキュアブートを防止すると言う。中国語はTEEがそれを再初期化し、コンテンツを失うこと、そしてAVBロック状態を警告するとリセットすることができます。 パーティションを想定するのではなく、セキュリティを使用するときに検証されたU-Bootでロックを強制する新しい要件に従ってください。
- 鍵表は、Fastboot のプロビジョニングと RPMB 検証を記述しながら permanent_attributes_cer.bin ストレージ EFUSE をラベル付けします。 この短い方法は、eFuseファイルレイアウトではありません。 同様に、SPLプロビジョニングラベルはPCのみeFuse制限を上書きしません。 SoC のレイアウト/ツールを検証します。
- avb_user_avb_user_tool.shは、重複したソース名です。コマンドはavb_user_tool.shを使用します。 中国語ページ-21 重複したテーブル抽出は、AVB キー生成コードブロックとして復元されます。 コードは、元のコメントとPDFのラッピングを保持します。使用前に分割されたコマンドを調べます。 秘密鍵・パスワード・ハッシュは生産秘密ではありません。
- サードパーティ製のln -rsfは、security_system.img/security_system.imgを繰り返します。 ./build.sh cd出力/ファームウェアがパスに感心しています。 実際のパスを確認してください。 ユーザー パーティションのverityは vroot を生成しますが、後ほどコメント/マウント使用 userdata: 実行前に実際のメーカ名を統一します。 元のコードとpath_to_userdate_imgのスペルは、監査のために保持されます。
- pip/pycrypto のトラブルシューティングは、現在の依存性やセキュリティのアドバイスではなく、歴史環境を記録します。システム Python を盲目的に変更しないでください。 RK3506 TRUST/保存メモリは、その設定にのみ適用されます。 TEEC_Opensessionエラーには、他の原因があります。 RV IPCは、このセキュリティデモを直接実行できません。クイックスタートを実行してください。 ライセンス、ID、原文のコード化はそのままに。 英語の技術的な数字は、英語/ロシア語/ドイツ語で使用されます。図は、ボードの電気設計を検証しません。

また、AVB 署名コードをチェック: IMAG を割り当てるが、 IMAGE を読み込む。 リカバリ例は --partition_name 起動、get_from_parameter は実装プレースホルダーです。 動詞を予約するが、実行前に実際のAVB/partitionレイアウトに対して検証する。 歴史図は、RSA2048 操作の暗号化/復号化をラベル付けています。この回路図は、実際のシグネチャスキームやパディングの仕様ではありません。

{% endraw %}
