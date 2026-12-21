---
title: 完全なRockchipの安全なブートの塗布ガイド:署名、eFuse、OTPおよび確認
description: 完全なRockchipの安全なブートの応用ガイド:署名、eFuse、OTPおよび検証 — RK-SM-YF-024 V2.2.0
translation_key: 105-rockchip-secure-boot
slug: 105-rockchip-secure-boot
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- セキュアブート
- eFuse
- OTP
excerpt: 完全なRockchipの安全なブートの応用ガイド:署名、eFuse、OTPおよび検証 — RK-SM-YF-024 V2.2.0
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# 完全なRockchipの安全なブートの塗布ガイド:署名、eFuse、OTPおよび確認

完全な技術転写/英語RK-SM-YF-024 V2.2.0の翻訳、ページ2〜3およびすべての技術的なコンテンツの技術的な前面を保持する8〜43。 英語PDFのみが利用可能です。 すべての言語は、英語のソース図を使用しています。そのツールインターフェイスは中国語です。 サポートされているチップはソースに従い、新しいSoCsまたはすべてのArmSoMボードへの拡張ではありません。 SDK / BSP、Loader / Uブート、ボード、電源、およびハードウェアのロック、ハードウェアのロック、およびフラッシュ、ハードウェアのロック、ハードウェアのロック、およびディスクのロック、およびディスクのロック、およびディスクのロック、およびディスクのロック、およびディスクのロック、およびディスク、およびディスク、およびディスクのロック、およびディスク、およびディスク、およびディスク、ディスク、およびディスク、およびディスク、およびディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、ディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、ディスク、ディスク、またはディスク、またはディスク、またはディスク、ディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、またはディスク、ディスク、またはディスク、またはディスク、ディスク、ディスク、ディスク、またはディスク、またはディスク

> eFuse/OTP プログラミングは不可逆的です; 不正確なキーか電圧はブートか更新を防ぐことができます。 これらは、ベンダーの参照手順で、既定のボードのレシピではありません。 ソースの問題は、§2.5 rsaHash[128] 対RSA2048;RK3336 §7.5 対RK3326; 廃止セクションのクロスリファレンス; そしてRSA暗号化/復号用語. 値が推測されることはありません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipU-Boot](https://github.com/rockchip-linux/u-boot)

## 1. . プレファクチャ {#1-preface}

用語(ソース定義):

| 用語集 | 定義 |
| --- | --- |
| セクター | セクターサイズは512バイトです |
| eFuse | SoCのワンタイムプログラム可能なメモリIP |
| RSAの暗号化 | 暗号化用のパブリックキーを使用する |
| RSAの復号化 | 復号化のための秘密鍵を使う |
| OTP | SoCのワンタイムプログラム可能なメモリIP |
| マスクローム | BootROM, ブート読み取り専用メモリ SoC |
| ロード | ブートの積込み機/最初の積込み機、一般にRKMiniloaderかSPL (uboot) |
| OBMコード | 一般的にOEM/OBMでコンパイルまたは信頼されるコード |

このドキュメントでは、Rockchipのセキュアブートの実装について説明します。 ファームウェアの有効性を検証して、ファームウェアのアップグレードや起動を防ぐことができます。 プログラムされたeFuseを持つデバイスは、安全な起動ROMを有効にし、符号化されていないファームウェアを起動できません。 署名されていないファームウェアまたは一致しないキーで署名されたファームウェアをアップグレードします。

注: 有効な署名されたファームウェアは、同じCPUプラットフォームでコピーされたデバイス回路基板またはハードウェア上で起動できます。 セキュアブートは、ハードウェアではなくソフトウェアの有効性を検証します。

ソースはRK3126、RK3128、RK3228、RK3229、RK3288、RK3368、RK3399、RK3228H、RK3328、RK3326、RK3308およびPX30をカバーします。 特徴:安全なブートROM、SHA256、RSA2048、およびeFuse/OTPの公有鍵のハッシュ検証。

ソースツールの要件: EfuseツールV1.35以降; SecureBootTool 1.79以降; RKBatchTool 1.8以降(廃止、FactoryToolの使用); FactoryTool 1.39以降。 これらは、この文書の歴史的要件です。 §7.6は別々にSecureBootTool V1.9またはそれ以上が必要です。

## 2. . 建築設計 {#2-architecture}

### 2.1 セキュアブートプロセス {#21-secure-boot-process}

![英語のソース図、ページ8](/docs/rockchip-secure-boot/assets/en-p008-figure-01.webp)

図1-1 セキュアブートプロセス

### 2.2 セキュアブートシーケンス {#22-secure-boot-sequence}

![英語のソース図、ページ9](/docs/rockchip-secure-boot/assets/en-p009-figure-01.webp)

図1-2 セキュアブートシーケンス

### 2.3 MaskRom ブートを最初のローダー (RKminiLoader/U-Boot) へ {#23-maskrom-boot-to-the-first-loader-rkminiloaderu-boot}

![英語のソース図、ページ9](/docs/rockchip-secure-boot/assets/en-p009-figure-02.webp)

図1-3-1 MaskRom to loader 順序 フラッシュテーブル1〜1の最初のローダーデータレイアウト

| 範囲 | 説明 |
| --- | --- |
| 0-63 セクター | 64 セクターの逆転 |
| 初回積込み機(8128系)(5枚) | ブートの積込み機の仕切り |
| 0-2047 | ローダーヘッダー |
| 2048-4095 | 公共キーとデジタル署名 |
| 4096 - | 生のバイナリ |
| ... |  |
| ブートの積込み機copy(4)の仕切り |  |
| 0-2047 | ローダーヘッダー |
| 2048-4095 | 公共キーとデジタル署名 |
| 4096 - | 生のバイナリ |

パブリックキーとデジタル署名のレイアウトの構成は2048〜4095アドレスで行います。

```c
typedef struct tagBOOT_HEADER
{
    uint32 tag;
    uint32 version;
    uint32 flags;
    uint32 size;
    uint32 reserved1[3];
    uint16 HashBits;
    uint16 RSABits;        /* length in bits of modulus */
    uint32 RSA_N[64];      /* RSA public key*/
    uint32 RSA_E[64];
    uint32 RSA_C[64];
    uint32 HashData[(8+1)*2];
    uint32 signature[64];
}BOOT_HEADER, *PBOOT_HEADER;
```

パブリックキー:uint32 RSA_N[64]、RSA_E[64]、RSA_C[64]; デジタル署名:uint32 signature[64] Step1:最初のローダーパーティションから公開鍵を取得します。 Step2:公開鍵のハッシュ(SHA256)を計算し、OTP.Ifで保存されたハッシュと比較します。数学の場合、最初の loader を正常にロードし、それ以外の場合は起動失敗しました。 Step3: 生バイナリのハッシュ(SHA256)を計算し、RSA2048 暗号化(ステップ1で取得されています)と比較します。 マッチした場合、最初の loader を正常にロードし、それ以外の場合は起動失敗しました。

### 2.4 最初に u-boot に loader ブートを最初に起動します(二次ブートローダー、オプション) {#24-first-loader-boot-to-u-bootsecondary-boot-loader-option}

![英語のソース図、ページ11](/docs/rockchip-secure-boot/assets/en-p011-figure-01.webp)

図1-4-1は-ubootフローへ起動します

![英語のソース図、ページ11](/docs/rockchip-secure-boot/assets/en-p011-figure-02.webp)

U-Bootエリアは4MBで、4つのコピーです。 ソース範囲と内容:

| インスタンス | 範囲 | 説明 |
| --- | --- | --- |
| Uブート | 0-2047 | ヘッダー、デジタル署名 |
| Uブート | 2048- | 生のバイナリ |
| ... | ... | ... |
| Uボットコピー(3) | 0-2047 | ヘッダー、デジタル署名 |
| Uボットコピー(3) | 2048- | 生のバイナリ |

表1-4 u-bootレイアウトフラッシュ アドレス0から2047までのデジタル署名レイアウトを持つヘッダーの構造:

```c
typedef struct tag_second_loader_hdr
{
    unsigned char magic[LOADER_MAGIC_SIZE];
    unsigned int version;
    unsigned int reserved0;
    unsigned int loader_load_addr;         /* load to DDR address */
    unsigned int loader_load_size;         /* size in bytes */
    unsigned int crc32;                    /* crc32 */
    unsigned int hash_len;                 /* 20 or 32 , 0 is no hash */
    unsigned char hash[LOADER_HASH_SIZE];  /* sha256 */
    unsigned int js_hash;                  /* js hsah */
    unsigned char reserved[1024-32-32-4];
    unsigned int signTag;                  /* 0x4E474953, "NGIS" */
    unsigned int signlen;                  /* 256 */
    unsigned char rsaHash[256];            /* digital signature */
    unsigned char reserved2[2048-1024-256-8];
}second_loader_hdr;
```

デジタル署名:署名されていない文字rsaHash[256]; lステップ1:最初の loaderパーティションlステップ2から公開鍵を入手してください。公開鍵のハッシュ(sha256)を計算し、OTPでハッシュと比較します。マッチした場合には、次のステップに進みます。それ以外の場合は、起動が失敗しました。 lステップ3:未加工バイナリのハッシュ(SHA256)を計算し、RSA2048暗号化(署名済み)とそれを比較して、UVを正常に起動して、UVをロードして、UVを成功に、UVを認証します。

### 2.5 U-Boot Boot へ ブート イメージ と Linux カーネル {#25-u-boot-boot-to-boot-image-with-linux-kernel}

![英語のソース図、ページ12](/docs/rockchip-secure-boot/assets/en-p012-figure-01.webp)

図1-5 U-Boot で起動シーケンステーブル 1-2 ブートデータレイアウト

| boot.img | 説明 |
| --- | --- |
| 0-2047 | ヘッダー |
| 2048-4095 | デジタル署名 |
| 4096- | カーネル、ラムディスク、dtb... |
| ... |  |

レイアウトの構造 0-2047 (ヘッダー):

```c
#define BOOT_MAGIC_SIZE 8
#define BOOT_NAME_SIZE 16
#define BOOT_ARGS_SIZE 512
typedef struct tag_boot_img_hdr
{
    unsigned char magic[BOOT_MAGIC_SIZE]; /* "ANDROID!" */
    unsigned int kernel_size;             /* size in bytes */
    unsigned int kernel_addr;             /* physical load addr */
    unsigned int ramdisk_size;            /* size in bytes */
    unsigned int ramdisk_addr;            /* physical load addr */
    unsigned int second_size;             /* size in bytes */
    unsigned int second_addr;             /* physical load addr */
    unsigned int tags_addr;               /* physical addr for kernel tags */
    unsigned int page_size;               /* flash page size we assume */
    unsigned int unused[2];               /* future expansion: should be 0 */
    unsigned char name[BOOT_NAME_SIZE];   /* asciiz product name */
    unsigned char cmdline[BOOT_ARGS_SIZE];
    unsigned int id[8];                   /* timestamp / checksum / sha1 / etc */
    unsigned char reserved[0x400-0x260];
    unsigned int signTag;                 /* 0x4E474953 */
    unsigned int signlen;                 /* 128 */
    unsigned char rsaHash[128];
}boot_img_hdr;
```

デジタル署名:署名されていない文字rsaHash[128]; lステップ1:U-Bootは、最初のローダーから得られた公開鍵を取得します。 lステップ2:公開鍵のハッシュ(sha256)を計算し、OTPでハッシュと比較して、マッチした場合には次のステップに進み、それ以外の場合は失敗しました。 lステップ3:Hash(SHA256)の生バイナリを生成し、RSA2048暗号化(カーネルの起動時に公開キーを使用して、署名が無効にした場合、署名が無効に、署名がない場合、署名が無効にしました。

### 2.6 Uボットブートから回復 {#26-u-boot-boot-to-recovery}

ブートイメージと同じ、詳細は第1.4章を参照してください。

## 3. eFuseのレイアウト {#3-efuse-layout}

RK3368、RK3288、RK3229およびRK3228は1024ビットeFuseを安全なブート、データレイアウトのために使用されます:テーブル2-1 eFuseのデータレイアウト

| 32ビットワードアドレス | 説明 |
| --- | --- |
| 0x00 | セキュリティflagBits [7:0] セキュリティは、フラグビットを有効にします [31:8] 予約済み |
| 0x01-0x3 | 予約済み |
| 0x04-0x07 | 予約済み |
| 温度: 0x8-0xF | RSA の公共のキーのハッシュ |
| 0x10-0x17 | 予約済み |
| 0x18 | 予約済み |
| 0x19-0x1A | 予約済み |
| 0x1B-0x1D | 予約済み |
| 0x1E | 予約済み |
| 0x1F | eFuseはロックビットを書いています |

RK3228H と RK3328 は、安全なブート、データレイアウトのために 7680 ビット OTP を使用しました。テーブル 2-2 OTP データレイアウト

| 32ビットワードアドレス | 説明 |
| --- | --- |
| 0-63 | パブリックキー(N) |
| 64-127 | パブリックキー(E) |
| 128 | セキュリティー flagBits [7:0] 0xff: セキュリティは、flagBitsを有効にします [15:8] RSA_E サイズ (単語のuint)ビット [31:16] |
| 129 | 信頼されるファームウェアの取消カウンター(ID #0) |
| 130-131 | 受託業務の不信化(ID#1) |
| 132-239 | 予約済み |

RK3326、PX30およびRK3308は安全なブートのための4096ビットOTP、データレイアウトを使用しました:テーブル2-3 OTPのデータレイアウト2

| 32ビットワードアドレス | 説明 |
| --- | --- |
| 0 | セキュアブート機能で、フラグが有効 |
| 1-3 | 予約済み |
| 4-11 | RSA の公共のキーのハッシュ(SHA256 を使用して) |
| 12-19 | デバイスルートキー |
| 20-23 | FW 暗号化キー |
| 24-25 | 信頼されるファームウェアの取消カウンター(ID #0) |
| 26-31 | 受託業務の不信化(ID#1) |
| 32-97 | OEMの |

## 4. . 全体操作の流れ {#4-overall-operation-flow}

安全なブートフローを有効にします。

1. パッケージ update.img

2. 印のファームウェア(update.img)

3. プログラム EFUSE または OTP

4. アップグレードファームウェア(update.img)

5. セキュアなブートを有効にチェック

![英語のソース図、ページ 18](/docs/rockchip-secure-boot/assets/en-p018-figure-01.webp)

図3-1 セキュアブート操作プロセス

## 5. .. Update.imgを作る {#5-make-updateimg}

### 5.1 イメージの生成 {#51-generate-images}

Android をビルドした後、次のスクリプトを使用して、./mkimage.sh オタオを生成します。

![英語のソース図、21ページ](/docs/rockchip-secure-boot/assets/en-p021-figure-01.webp)

```text
./mkimage.sh ota
TARGET_PRODUCT=rk3288
TARGET_HARDWARE=rk30board
system filesystem is ext4
make ota images...
create boot.img with kernel... done.
create recovery.img with kernel... done.
create misc.img... done.
create system.img... done.
```

図4-1 スクリプトで画像を生成する

### 5.2 パケット Update.img {#52-packet-updateimg}

RKTools/windows/AndroidTool/rockdev/package-file を参照してください。 ファイルがパッケージ化されるファイルを制御するファイルです。 たとえば、RK3288 を、例えば取ります。 ブートローダパス、コメントリソース、カーネルラインの変更、バックアップのセットアップ

![英語のソース図、21ページ](/docs/rockchip-secure-boot/assets/en-p021-figure-02.webp)

```text
# NAME      Relative path
#
#HWDEF      HWDEF
package-file    package-file
bootloader  Image/RK3288UbootLoader.bin
parameter   rk3288-3.10-uboot.parameter.txt
#uboot      Image/uboot.img
misc        Image/misc.img
#resource   Image/resource.img
#kernel     Image/kernel.img
boot        Image/boot.img
recovery    Image/recovery.img
system      Image/system.img
# 要写入backup分区的文件就是自身（update.img）
# SELF 是关键字，表示升级文件（update.img）自身
# 在生成升级文件时，不加入SELF文件的内容，但在头部信息中有记录
# 在解包升级文件时，不解包SELF文件的内容
# RESERVED不打包backup
backup      RESERVED
update-script   update-script
recover-script  recover-script
```

図4-2 パッケージのコピーRKTools/windowsフォルダをWindowsシステムに制御するためのパッケージファイル、その後、AndroidTool / rockdev / mkupdate.batを実行してupdate.imgを生成します。

![英語のソース図、ページ 22](/docs/rockchip-secure-boot/assets/en-p022-figure-01.webp)

図4-3 スクリプト・ツー・生成・画像

## 6. .. ファームウェアサインフロー {#6-firmware-sign-flow}

Linux はそれ自身のものを持っている間、この命令は Windows 用具のためです。

### 6.1 RSAキーの生成 {#61-generating-rsa-key}

![英語版の英文図、24ページ](/docs/rockchip-secure-boot/assets/en-p024-figure-01.webp)

図5-1 SecureBootTool はRSAキーを生成します

### 6.2 RSAキーを保存 {#62-save-rsa-key}

このキーは、署名されたファームウェアとOTAのために使用されます。安全なストレージに戻してください。注記: キーペアは非常に重要です! 安全に保存してください。 紛失または漏洩したら、製品がリスクが高いで露出されるだけでなく、古いデバイスはもう更新できません。それは、製品ライフサイクル全体を通して維持されるべきです

![英語版の英文図、25ページ](/docs/rockchip-secure-boot/assets/en-p025-figure-01.webp)

図 5-2 SecureBootTool は RSA キーを保存します

### 6.3 ローディング RSA のキー {#63-loading-rsa-key}

![英語版の英文図、25ページ](/docs/rockchip-secure-boot/assets/en-p025-figure-02.webp)

図5-3 SecureBootToolはRSAキーを読み込む

### 6.4 構成 {#64-configuration}

![英語のソース図、ページ 26](/docs/rockchip-secure-boot/assets/en-p026-figure-01.webp)

SOCプラットフォームを選択

![英語のソース図、ページ 26](/docs/rockchip-secure-boot/assets/en-p026-figure-02.webp)

オプションの「ヒューズ」は、RSA の公開鍵のハッシュを保存するために eFuse を使用して意味し、安全なブート ROM(推奨)を有効にします。オプションの「ソフト」は、いくつかの特別なアプリケーションでは、安全なブート ROM を有効にしません。RSA1024 と SHA160 を使用しました。

![英語のソース図、ページ 26](/docs/rockchip-secure-boot/assets/en-p026-figure-03.webp)

ファームウェアやOTAを再度アップグレードできない場合は、必ずRSAキーを1回だけ生成します。

![英語のソース図、ページ 26](/docs/rockchip-secure-boot/assets/en-p026-figure-04.webp)

バックアップ RSA キーを読み込みます(opensl で生成される .pem ファイル形式をサポート)

![英語のソース図、ページ 26](/docs/rockchip-secure-boot/assets/en-p026-figure-05.webp)

ファームウェアの署名

### 6.5 印のファームウェア {#65-sign-firmware}

カーネルイメージに「boot.img」と「recovery.img」が含まれていることを確認してください。 パックコマンドを参照してください。

![英語のソース図、ページ 26](/docs/rockchip-secure-boot/assets/en-p026-figure-06.webp)

```text
./mkimage.sh ota
TARGET_PRODUCT=rk3288
TARGET_HARDWARE=rk30board
system filesystem is ext4
make ota images...
create boot.img with kernel... done.
create recovery.img with kernel... done.
create misc.img... done.
create system.img... done.
```

図 5-4 Images'pack コマンド Open ファームウェアイメージ:

![英語のソース図、27ページ](/docs/rockchip-secure-boot/assets/en-p027-figure-01.webp)

図 5-5 SecureBootTool は、ファームウェアの署名されたファームウェアを選択します。

![英語のソース図、27ページ](/docs/rockchip-secure-boot/assets/en-p027-figure-02.webp)

図5-6 セキュアブートツール署名ファームウェア

## 7. . プログラミング eFuse {#7-programming-efuse}

### 7.1ハードウェア条件 {#71-hardware-conditions}

Rockchip APシリーズでは、ユーザがセキュアなデータをプログラムする方法が2つあります。もう一つは「eFuseプログラミング」で、もう一つは「OTPプログラミング」です(チップ数回のみ対応)。以下は導入です。

#### 7.1.1 eFuseプログラミング {#711-efuse-programming}

RK3126、RK3128、RK3228、RK3229、RK3288、RK3368およびRK3399サポートeFuseプログラミングは、以下は一般的な要件です。 A. 製品のeFuseデータプログラミングを必要としない場合、eFuseパワーピンを直接GNDに接続することをお勧めします。 誤操作によるeFuseデータ変更を回避します。 (RK3126/RK3126C eFuseパワーピンはSARADC機能で再使用され、それが接地されないようにします。)B. 製品のeFuseプログラミングが必要な場合は、eFuseパワーピンでGNDにプルダウン抵抗を接続し、eFuseパワーピンが通常の作業条件で変動しないことを確認してください。 また、誤動作によるeFuseデータ変更を避けるために。 プルダウン抵抗値で、各チッププラットフォームの参照回路図を参照して下さい。一般的には47Ω-10KΩの範囲です。 . . eFuseのプログラミングのための2つのタイプの電源があります:a)オンボードの電源モード 利点:PCBAソケットのテスト板は必要とされず、最初にeFuseデータをプログラムし、ファームウェアをアップグレードできます。 システムの動作が正常状態の場合、ファームウェアは、eFuseの電源がオンでないことを確認する必要があります。,0Vをキープして操作を防ぐ. 電源回路は基板上に配置する必要があります。 素材のコストが増加し、ファームウェアがいつでも誤動作しないことを確認する必要があります。 応用分野: PCBAのテスト プロセスを加えたくない顧客には、この電源モードが適用されます。 例えば、いくつかのBOX製品、インターフェイスと組み立ては、PCBAテストで使用するソケットボードを必要としない、単純です。 b) PCBAテストボード(推奨)による電源の利点:必要なテストポイントのみ。 基板上の電源回路はなく、ソフトウェアを介したく割れることはできません。 欠点:PCBAテストプロセスを増加させ、テストコストが高くなります。 l 申し込む:錠剤のような製品、それらの組み立ては複雑です。 PCBAが異常な場合、それは再作業と交換するより複雑です、従ってこれらの種類のプロダクトは通常PCBAのテスト プロセス、プログラミングeFuseをこのプロセスで有利ですあります。 ツイート 電子回路導入:各チッププラットフォームのeFuse電源電圧は異なります(1.5/1.8/2.5Vなど)、電源ピン番号と電流の要件も異なります。

電源容量が50mAであるべきであることを、詳細な電圧およびプルダウン抵抗値のために、回路図を参照できることをお勧めします。 要約されたアドバイスは次のとおりです。 表6-1ハードウェアパラメータ

| 破片の部品番号 | eFusePower | プログラミングモード | VQPSの現在の条件 | プルダウン抵抗値 | eFusePower ピン番号 | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| RK3126/RK3126C | 2.5V | PCBAのテスト ボードによる力 | >50mA | なし | PIN68 | ADC で再利用 |
| RK3128 | 2.5V | 外部からのオンボードまたは動力を与えられた | >50mA | <=10K | R10 |  |
| RK3168/RK3188 | 1.5V | 外部からのオンボードまたは動力を与えられた | >50mA | <=510R | Y10 |  |
| RK3228/RK3229 | 1.6V | 外部からのオンボードまたは動力を与えられた | >50mA | <=100R | R10 |  |
| RK3288 | 1.5V | 外部からのオンボードまたは動力を与えられた | >50mA | <=510R | P19 |  |
| RK3368 | 1.5V | 外部からのオンボードまたは動力を与えられた | >50mA | <=47R | Y10 |  |
| RK3399 | 1.8V | 外部からのオンボードまたは動力を与えられた | >50mA | <=1K | AD23 |  |

推奨電源モードは、以下の図のように示されます。 a) PartA:eFuse電源回路、上の電圧要件に応じて適切なLDO部品番号を選択してください、この部品回路は、メインボードに配置することができ、またPCBAテストボードに置くことができます。 b)PartB:プルダウン抵抗R4(47R-10K)のeFuseパワーピン、誤動作を避けるために電圧低レベルを維持します。 PCBAテストボードに電源回路を配置する場合、SOCのメインボードは、フィクスチャーピンタッチを容易にするために、応答テストポイントを追加する必要があります。 注意: a) RK3126CのeFuseの力はADC機能と再使用されるので、それはプルダウン抵抗を接続できません。 b) RK3228/RK3229のeFuseの電源はより安定させるために1.55-1.6Vに調節されることを提案します。 c)装置がオンボードの電源モードを使用している場合は、必ず必ずオンボードの電源モードをご使用ください 以下の図にあるeFuse_PWRENは、LDOを制御する独立したGPIOを配布しています。 通常の作業条件では、VCC_eFuse PINに出力がない場合、必ず電源出力がないことを確認してください。GPIOが配布されていない場合は、RKがリリースした参照回路を参照するか、外部電源モードにお問い合わせください。

![英語のソース図、31ページ](/docs/rockchip-secure-boot/assets/en-p031-figure-01.webp)

図6-1 eFuse回路

#### 7.1.2 OTPプログラミング {#712-otp-programming}

RK3328およびRK3228HサポートOTPプログラミング モード、このモードは必要性の外的な電源回路、OTP_VCC18 (PIN16)です常にVCC_18によって動力を与えられるです。OTPのプログラミングのための特別な時間の順序を動かすだけ必要は付加的な変更のabooutハードウェアを必要としません。

![英語のソース図、31ページ](/docs/rockchip-secure-boot/assets/en-p031-figure-02.webp)

図6-2 OTP回路

### 7.2 ツール UI {#72-tool-ui}

![英語のソース図、31ページ](/docs/rockchip-secure-boot/assets/en-p031-figure-03.webp)

図6-3 eFuseツールUI

### 7.3 署名されたファームウェアをロードする {#73-load-the-signed-firmware}

![英語版の英文図、32ページ](/docs/rockchip-secure-boot/assets/en-p032-figure-01.webp)

図6-4 署名されたファームウェアをロードする

### 7.4 'run' ボタンをクリックすると、 {#74-click-run-button-to-start}

![英語版の英文図、32ページ](/docs/rockchip-secure-boot/assets/en-p032-figure-02.webp)

図6-5 チップのプログラミング

### 7.5 プログラミング eFuse {#75-programming-efuse}

USBケーブルでデバイスをPCに接続します。ツールはRSAパブリックキーのハッシュをeFuseに自動的にプログラムします。プログラミングeFuseは外部電源を必要とし、詳細な情報はSOCのデータシートを参照してください。 通知:RK3228H、RK3328、RK3336、RK3308およびPX30はステップ6.2から6.4を必要としません。 署名されたファームウェアをアップグレードすることによってプログラミングが行われます。

### 7.6 プログラミング OTP {#76-programming-otp}

RK3228H、RK3328、RK3326、RK3308およびPX30サポートOTPプログラミング。 パブリックキーハッシュは、OTPにプログラムが必要です。 プログラミング OTP は、

1. まず、上記の手順に従って、署名されたファームウェアを焼く。 マシンが正常に起動できる場合は、署名プロセスが正しい。 その後、OTPはプログラムすることができます。

2. 署名ツールは、SecureBootTool V1.9以上のバージョンを使用しています。 config.iniファイルを開き、ツールディレクトリーで開きます。 「sign_flag="、セット」sign_flag = 0x20」(ビット5セット1)を見つけて、RKMiniLoaderでOTPを書き込むことができます。 config.iniファイルを保存します。 SecureBootTool.exeをファームウェアまたはRKMiniLoaderに署名します。

![英語のソース図、33ページ](/docs/rockchip-secure-boot/assets/en-p033-figure-01.webp)

図6-6-1 SecureBootTool

![英語版の英文図、34ページ](/docs/rockchip-secure-boot/assets/en-p034-figure-01.webp)

```text
[System]
support_chip=3308|3326|3399|3228h|3229|3368|3228|3288|3128|3036
new_crypto=3308|3326
#using software to check signature,using sha160 ,belong to "soft_sign"
soft_sign=3128|3036
hard_sign_big_hash=3228h|3368|3228|3288
hard_sign_little_hash=3399
hard_sign_pss=3308|3326|3229

sign_flag=0x20
sign_soft_version=
sign_nonce=
```

一部のコメントは、ソーススクリーンショットの右端にクリップされます。 表示される構成キーと値はすべて上述されます。 クリップされたコメント終了は推測されません。

図6-6-2 config.ini

3. 再署名されたファームウェアまたはRKMiniLoaderバーンニングを使用します。 バーンニング後、マシンを再起動します。 RKMiniLoaderは、公開鍵のハッシュを生成し、起動時にOTPに書き込む責任があり、安全な起動を有効にします。

![英語版の英文図、ページ35](/docs/rockchip-secure-boot/assets/en-p035-figure-01.webp)

図6-6-3 OTPプログラムフロー

4. OTPプログラムの成功が終わったら、シリアルポートは「otp書き込みキーの成功!」を印刷します。 OTPプログラムが失敗した場合は、シリアルポートプリント「otp書き込みエラー:!」を書いてください。

## 8. . ファームウェアのアップグレード {#8-firmware-upgrade}

### 8.1 ファームウェアのアップグレード {#81-firmware-upgrade}

署名されたファームウェアを開き、eFuseをUSBケーブルでPCにプログラムしたデバイスを接続します。

![英語版の英文図、ページ 37](/docs/rockchip-secure-boot/assets/en-p037-figure-01.webp)

図 7-1 アップグレードツール 1 「アップグレード」オプションを選択し、「実行」ボタンをクリックし、ファームウェアのアップグレードを開始し、完了するまで待ちます。

![英語版の英文図、38ページ](/docs/rockchip-secure-boot/assets/en-p038-figure-01.webp)

図7-2 アップグレードツール2

## 9. . 認証 {#9-verification}

### 9.1 セキュアフラグをチェック {#91-check-secure-flag}

シリアルポートツール(例:シリアルポートツール) SecureCRT) システム起動のログを取得する。 これらの単語は、セキュリティブートがオンであることを示しています: セキュアブートモード: 0x1 または SecureMode = 0x1

![英語版の英文図、40ページ](/docs/rockchip-secure-boot/assets/en-p040-figure-01.webp)

図8-1 システム起動のログ

### 9.2 セキュアブートテスト {#92-secure-boot-test}

プログラムはeFuseをプログラムしたデバイスは、安全なブートROMを有効にし、署名されていないファームウェアから起動できませんでした。 そのため、署名されていないファームウェアや一致しないキーの署名されたファームウェアをアップグレードしようとすると、失敗します。 そして、一致する署名されたファームウェアをアップグレードすると、成功が起動します。 SOC RK3128とRK3126は、「ローダーを待ちます」で失敗します。

![英語版の英文の数字、41ページ](/docs/rockchip-secure-boot/assets/en-p041-figure-01.webp)

図8-2 アップグレードが失敗します 1 その他 SOC は「ブートをダウンロード」で失敗します:

![英語版の英文の数字、41ページ](/docs/rockchip-secure-boot/assets/en-p041-figure-02.webp)

図8-3 アップグレード失敗2

## 日 時 安全なデバッグ {#10-secure-debug}

### 10.1 導入 {#101-introduction}

安全なデバッグは、署名されていないカーネルをアップグレードするための無効なセキュアブート検証機能のみをサポートし、デバッグをスピードアップします。各SOCには128ビット固有のCPU IDがあります。署名ツールはCPU IDを読み、RSAプライベートキーを使用して復号化し、証明書を取得した後、RSAパブリックキーを使用してそれを検証します。証明書が確認された後、デバイスはubootで安全なブート検証を無効にします。

### 10.2 セキュアデバッグプロセス {#102-secure-debug-process}

![セキュアなデバッグフロー(英語オリジナル)](/docs/rockchip-secure-boot/assets/en-p043-secure-debug.webp)

{% endraw %}
