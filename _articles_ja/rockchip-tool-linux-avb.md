---
title: 'Linux SecurityAVB: キー、署名されたブートのイメージおよび版の境界'
description: 付属のLinux AVBパッケージは、証明書と永続属性を使用して、古い検証済みのブートアレンジを文書化します。
excerpt: 付属のLinux AVBパッケージは、証明書と永続属性を使用して、古い検証済みのブートアレンジを文書化します。
translation_key: rockchip-tool-linux-avb
slug: rockchip-tool-linux-avb
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- Linux SecurityAVB(Linux SecurityAVB)のリリース
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Linux SecurityAVB(Linux SecurityAVB)のリリース](/assets/rockchip-tools/flows/linux-avb-en.svg)

## 完全なLinux AVB V2.2.5の技術マニュアル {#complete-linux-avb-v225-technical-manual}

AVBは、U-Bootを通じて、ブートやリカバリなどの後続のパーティションに、信頼されていないコードや破損コードをチェックするハードウェア保護された信頼のルートを拡張します。 以下は、2020 V2.2.5 マニュアルのプラットフォームとレイアウト要件を保持し、新しい SDK の仮定を混合することなく保持します。

| チップ | セキュリティストレージ | カーネル | Uブート | 営業部 |
|---|---|---|---|---|
| RK3308 | OTP | ALL | d3a731e | e00dab6 |
| RK3326 | OTP | 4.4 | d3a731e | 20af526 |
| PX30 | OTP | 4.4 | d3a731e | 20af526 |
| RK3328 | OTP | 4.4 | d3a731e | 158ccc6 |
| RK3399 | eFuse | 4.4 | d3a731e | 158ccc6 |
| RK3288 | eFuse | 4.4 | d3a731e | c021945 |
| RK1808 | eFuse | 4.4 | d3a731e | 890556f |

### 1. . 前提条件 {#1-prerequisites}

ロック解除されたデバイスは、boot.img を検証し、エラーを報告するが、起動を続行する。ロックされたデバイスは、無効な画像で停止します。 このマニュアルでは、圧縮されたカーネルイメージをサポートしていません。 eFuse ベースのチップは、ベース SecureBoot が必要です。

### 2. . 信頼とUボット {#2-trust-and-u-boot}

trust.img がセキュアなサポートを可能にしていることを確認してください。 U ボット make.sh で選択した `rkbin/RKTRUST/RK3308TRUST.ini` の場合、BL32 SEC を 0 から 1 に変更します。 RK3288TOS.iniなどのTOSフォーマットでは、デフォルトでセキュアなサポートが可能になります。

```diff
diff --git a/RKTRUST/RK3308TRUST.ini b/RKTRUST/RK3308TRUST.ini
index 0b2839d..51ec627 100644
--- a/RKTRUST/RK3308TRUST.ini
+++ b/RKTRUST/RK3308TRUST.ini
@@ -8,7 +8,7 @@ SEC=1
 PATH=bin/rk33/rk3308_bl31_v2.21.elf
 ADDR=0x00010000
 [BL32_OPTION]
-SEC=0
+SEC=1
 PATH=bin/rk33/rk3308_bl32_v1.12.bin
 ADDR=0x00200000
 [BL33_OPTION]
```

ソース設定リストは、非開示を有効にするためのセットではありません。 OPTEE V1は、rk3288/rk3328/rk3399とV2にrk3308/rk3326/px30/rk1808に適用され、相互に排他的です。 CRYPTO_V1は、rk3399/rk3288やV2などのeFuseチップをrk1808に適用します。 `CONFIG_ANDROID_AB`は任意です。 RPMBが存在しないときにセキュリティパーティションのストレージを有効にします。 アドレスとサイズは調整可能な例です。

```text
# OPTEE support
CONFIG_OPTEE_CLIENT=y
CONFIG_OPTEE_V1=y
CONFIG_OPTEE_V2=y
# CRYPTO support
CONFIG_DM_CRYPTO=y
CONFIG_ROCKCHIP_CRYPTO_V1=y
CONFIG_ROCKCHIP_CRYPTO_V2=y
# AVB support
CONFIG_AVB_LIBAVB=y
CONFIG_AVB_LIBAVB_AB=y
CONFIG_AVB_LIBAVB_ATX=y
CONFIG_AVB_LIBAVB_USER=y
CONFIG_RK_AVB_LIBAVB_USER=y
CONFIG_AVB_VBMETA_PUBLIC_KEY_VALIDATE=y
CONFIG_ANDROID_AVB=y
CONFIG_ANDROID_AB=y
CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y
CONFIG_ROCKCHIP_PRELOADER_PUB_KEY=y
CONFIG_RK_AVB_LIBAVB_ENABLE_ATH_UNLOCK=y
# fastboot support
CONFIG_FASTBOOT=y
CONFIG_FASTBOOT_BUF_ADDR=0x2000000
CONFIG_FASTBOOT_BUF_SIZE=0x08000000
CONFIG_FASTBOOT_FLASH=y
CONFIG_FASTBOOT_FLASH_MMC_DEV=0
```

`CONFIG_ROCKCHIP_PRELOADER_PUB_KEY` および DM_CRYPTO は eFuse に加えます。 上記のUボットはATH_UNLOCKを使わずに、`46a8a26905fc68e6683b93c97adae0dd9a4e37ba`に対して以下のパッチが提供され、`rk_auth_unlock()`が実行されます。 実際のツリーでこの歴史パッチを比較します。 2番目のパッチは、A/B が Ramdisk を必要とするときに skip_initramfs を削除します。 ソースは、Android の競合のために、そのマスターにマージされないと言います。

```diff
diff --git a/drivers/usb/gadget/f_fastboot.c b/drivers/usb/gadget/f_fastboot.c
index 99d62a6..fec465e 100755
--- a/drivers/usb/gadget/f_fastboot.c
+++ b/drivers/usb/gadget/f_fastboot.c
@@ -1370,7 +1370,7 @@ static void cb_oem(struct usb_ep *ep, struct usb_request *req)
                         fastboot_tx_write_str("FAILThe vboot is disable!");
                 } else {
                         lock_state = 1;
-#ifdef CONFIG_RK_AVB_LIBAVB_ENABLE_ATH_UNLOCK
+#if 1
                         if (rk_auth_unlock((void *)CONFIG_FASTBOOT_BUF_ADDR,
                                            &out_is_trusted)) {
                                 printf("rk_auth_unlock ops error!\n");

diff --git a/common/android_bootloader.c b/common/android_bootloader.c
index 230bf0e..e5c81e6 100644
--- a/common/android_bootloader.c
+++ b/common/android_bootloader.c
@@ -1061,9 +1061,6 @@ int android_bootloader_boot_flow(struct blk_desc *dev_desc,
                  * "skip_initramfs" to the cmdline to make it ignore the
                  * recovery initramfs in the boot partition.
                  */
-#ifdef CONFIG_ANDROID_AB
-               mode_cmdline = "skip_initramfs";
-#endif
                 break;
         case ANDROID_BOOT_MODE_RECOVERY:
                 /* In recovery mode we still boot the kernel from "boot" but
```

`./make.sh xxx` を実行して、uboot.img、trust.img および loader.bin を生成します。 `xxx` は、ターゲットプラットフォームの略です。

### 3. . パラメーターとソースの矛盾 {#3-parameter-and-source-discrepancies}

1Mのvbmetaおよびシステム仕切りを要求して下さい。 uuid パーティション名を含むシステムに rootfs をビルドします。 eMMC RPMB がなければ、セキュリティストアは AVB 情報を暗号化しました。 偽りによると 4M. ソース値が保存されます。セキュリティ `0x00002000` は、512 バイトのセクターで 4 MiB に対応し、Vbmeta `0x00000800` を 1 MiB に 1 回まで保持します。 A/B ユーザデータアドレスは、前端に目に見える `0x0065f00` を記述しています。それは静かに修正されていません。 実際のレイアウトを有効化して使用する前に、

```text
# AVB parameter:
0x00002000@0x00004000(uboot),0x00002000@0x00006000(trust),0x00002000@0x00008000(misc),0x00010000@0x0000a000(boot),0x00010000@0x0001a000(recovery),0x00010000@0x0002a000(backup),0x00020000@0x0003a000(oem),0x00300000@0x0005a000(system),0x00000800@0x0035a000(vbmeta),0x00002000@0x0035a800(security),-@0x0035c800(userdata:grow)
uuid:system=614e0000-0000-4b53-8000-1d28000054a9

# AVB and A/B parameter:
0x00002000@0x00004000(uboot),0x00002000@0x00006000(trust),0x00004000@0x00008000(misc),0x00010000@0x0000c000(boot_a),0x00010000@0x0001c000(boot_b),0x00010000@0x0002c000(backup),0x00020000@0x0003c000(oem),0x00300000@0x0005c000(system_a),0x00300000@0x0035c000(system_b),0x00000800@0x0065c000(vbmeta_a),0x00000800@0x0065c800(vbmeta_b),0x00002000@0x0065d000(security),-@0x0065f00(userdata:grow)
```

### 4. . 4つのAVBの主役割 {#4-four-avb-key-roles}

PRK (製品ルートキー) は、root: eFuse では、関連する情報は Base SecureBoot Key によって検証されます。 OTP は、事前保存された PRK-Hash を使用します。 PIKは、中級、PSKの標識ファームウェアとPUKがデバイスのロックを解除します。 元のテスト資格情報; 配布パッケージの省略サンプルキー。 プロジェクト固有の生産キーを保護する。 `-n`は、再生する前にavb_keysを削除しました。製品IDは16バイトです。 下の角度ブラケットは、ソースプレースホルダーではなく、リテラルシェル入力です。

```text
./avb_user_tool.sh -n <Product ID>
./avb_user_tool.sh -f < /Path/to/PrivateKey.pem >
```

eFuse は、ベース SecureBoot PrivateKey.pem を使用して、permanent_attributes_cer.bin の2番目のコマンドが必要です。 `.setting` を作成し、eFuse を選択します。デバイスタイプを変更する場合は、`efuse`/`otp` を明示的にチェックします。 生成されたすべてのファイルやロック解除、アップグレードを一切保存することは不可能になる場合があります。

### 5. .. 署名、パッケージ化、書き込みの設定 {#5-sign-package-and-configure-flashing}

```text
./avb_user_tool.sh -s -b < /path/to/boot.img > -r < /path/to/recovery.img >
```

回復なしで`-r`を省略して下さい。 署名された画像とvbmeta.imgは、`out`に行きます。 ファームウェアワークフローでAVB構成のuboot/trust/loader、avb_keysおよびアウト結果をパッケージ化します。 ベース SecureBoot も使用している場合は、update.img に `exclude_boot_sign = True` を 署名します。 Windows RKDevToolでは、vbmetaとオプションでセキュリティ、クリアアドレス、リロードパラメータを追加します。 U-Bootはセキュリティを初期化し、画像がダウンロードされていません。 初期状態がロック解除されるので、正常に書き込みしても無効な画像の拒否は証明されません。

### 6. .. ロック、ロック解除、検証ログ {#6-lock-unlock-and-verification-log}

起動時に起動ボタン、OSの`reboot fastboot`、またはU-Bootで`fastboot usb 0`を使用して、fastbootを入力します。 CONFIG_BOOTDELAY は U ボット コンソールに入力するために Ctrl-C の時間を割り当てることができます。 ソースは保存されたsudo-passwordオプションを提供しています。使用前に認証ストレージを調べます。 ルート情報プログラムのルートは`-l`/`-u`の前に`-d`、そして再起動します。 パスワード/パスの値がプレースホルダーです。

```text
./avb_user_tool.sh --su_pswd < /user/password >
./avb_user_tool.sh -d
./avb_user_tool.sh -l
./avb_user_tool.sh -u

ANDROID: reboot reason: "(none)"
Could not find security partition
read_is_device_unlocked() ops returned that device is LOCKED
```

最後の3行は、ソースのVerity例です。 セキュリティーパーティションが見つかりませんでした。ロックされた行は、完全な検証を証明しません。 RPMB/security の設定と、無効な署名ブートテストを組み合わせます。 これらは、ここで行なわれなかった。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/linux-avb)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| Linux/マニュアル 2.2.5 | `linux-security-avb-without-keys.zip` | `fc7eae22caeadd51d85723b65451c70e88475a2c9ba7e7f5394ca1314688d17d` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- Rockchip_User_Manual_Linux_AVB_EN.pdf

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [RockchipLinuxセキュアブート開発者ガイド](/ja/articles/203-rockchip-linux-secure-boot/)
- [RockchipU-Boot Nextdev 開発者ガイド: ブート、ドライバー、FITおよびプラットフォーム構成](/ja/articles/157-rockchip-uboot-nextdev/)
- [rk_sign_tool と sign_tool: 署名済みのRockchipファームウェアの準備と検証](/ja/articles/rockchip-tool-rk-sign-tool/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
