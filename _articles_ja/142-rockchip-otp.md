---
title: RockchipOTP:安全な地域、キーおよびライフサイクル
description: RockchipOTP:安全な地域、キー、ライフサイクル — V1.9.2
translation_key: 142-rockchip-otp
slug: 142-rockchip-otp
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: production
products: []
tags:
- ArmSoM
- Rockchip
- OTP
- TEE
excerpt: RockchipOTP:安全な地域、キー、ライフサイクル — V1.9.2
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

中国語/英語V1.9.2のオリジナル(24/25ページ)からの完全な技術コンテンツ。このArmSoMプラットフォームリファレンスでは、各サポートマトリックスをSOC、SDK/BSP、U-Boot、OP-TEE、カーネルドライバに対して確認する必要があります。すべてのボードの汎用カーネルバージョンやサポートは不可欠ではありません。ArmSoMハードウェアテストは行われていません。コマンドと出力はベンダーの例です。

> OTPプログラミング、ロック、ライフサイクルのパーミッション削減は、永続的かつ不可逆的であることができます。エラーはブートとキーアクセスを解除することができます。チップマニュアルとマッチングの実装を確認し、専用のテストボードで検証します。プログラミング、セキュリティ設定、ロックコマンドは実行されません。

> ソースコードの問題は、return ret が含まれている: void demo(void) です。一部の TEE_InvokeTACommand エラーはログのみで、機能はまだ TEE_SUCCESS を返します。 DTS の例では、インラインノートの # を使用します。使用前にコンパイラとドライバをチェックしてください。アルゴリズムと戻り値は無声に変更されませんでした。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipU-Boot](https://github.com/rockchip-linux/u-boot)

## 1 概要 {#1-overview}

OTP NVM(非揮発性メモリの1回)は、繰り返し消去/書き込みをサポートするFLASHとは異なり、一度だけプログラムできます。 OTPは、セキュアOTPと非セキュアOTPに分けられます。 通常の世界(例えば、U-Bootとuserspace)は、直接非安全なデータを読み込むことができますが、安全なデータを直接読み書きすることはできません。 センシティブデータは、一般にセキュアなOTPで保持されます。Miniloader/SPLやOP-TEEなどの安全な世界のみが直接アクセスできます。TrustZone/TEEのコンセプトについては、Rockchip_Developer_Guide_TEE_SDK_CN.mdまたはArmのドキュメントを参照してください。

## 2. . 非セキュアOTP {#2-non-secure-otp}

非セキュアな OTP は通常、製造中にプログラムされた Rockchip プライベート チップタイプと CPUID データを格納します。ほとんどのプラットフォームは OEM 領域を予約しないため、カーネルのドライバーは読み取りのみを表示します。以下のプラットフォームのみが、非セキュア OTP OEM 領域を予約し、顧客シリアル番号、MAC アドレス、製品情報、同様のデータに対するプログラミングをexpose します。標準ファイル API は、OEM 領域を読み取り/書き込みできます。

### 2.1 サポートされているプラットフォーム {#21-supported-platforms}

| プラットフォーム | OTP_OEM_OFFSET | RANGE | トータルサイズ |
| --- | --- | --- | --- |
| RV1126/RV1109 | 0x100 | 温度: 0x100 ~ 0x1EF | 240バイト |

### 2.2 使用法 {#22-usage}

OEM の読書

```text
/*
 * @offset: offset from oem base
 * @buf: buf to store data which read from oem
 * @len: data len in bytes
 */
int rockchip_otp_oem_read(int offset, char *buf, int len)
{
    int fd = 0, ret = 0;

    fd = open("/sys/bus/nvmem/devices/rockchip-otp0/nvmem", O_RDONLY);
    if (fd < 0)
        return -1;

    ret = lseek(fd, OTP_OEM_OFFSET + offset, SEEK_SET);
    if (ret < 0)
        goto out;

    ret = read(fd, buf, len);
out:
    close(fd);

    return ret;
}
```

OEM の記述

1. 誤記の書きを防ぐため、OEM Write がすべての前に書き込みスイッチを有効にします。

```text
int rockchip_otp_enable_write(void)
{
    char magic[] = "1380926283";
    int fd, ret;

    fd = open("/sys/module/nvmem_rockchip_otp/parameters/rockchip_otp_wr_magic", O_WRONLY);
    if (fd < 0)
        return -1;

    ret = write(fd, magic, 10);
    close(fd);

    return ret;
}
```

2. サイズとオフセットを書けば4バイトの整列が必要です。 書き込みデータは書き込み保護されています。次のリブート後に保護が有効になります。

```text
/*
 * @offset: offset from oem base, MUST be 4 bytes aligned
 * @buf: data buf for write
 * @len: data len in bytes, MUST be 4 bytes aligned
 */
int rockchip_otp_oem_write(int offset, char *buf, int len)
{
    int fd = 0, ret = 0;

    /* MUST be 4 bytes aligned */
    if (len % 4)
        return -1;

    fd = open("/sys/bus/nvmem/devices/rockchip-otp0/nvmem", O_WRONLY);
    if (fd < 0)
        return -1;
    ret = lseek(fd, OTP_OEM_OFFSET + offset, SEEK_SET);
    if (ret < 0)
        goto out;

    ret = write(fd, buf, len);
out:
    close(fd);

    return ret;
}
```

デモデモ

1. OEM領域でオフセット0で値0〜15を書きます。

```text
void demo(void)
{
    char buf[16] = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15 };
    int ret = 0;

    ret = rockchip_otp_enable_write();
    if (ret < 0)
        return ret;

    rockchip_otp_oem_write(0, buf, 16);
}
```

2. OEM の読書か hexdump によって結果を点検して下さい。 次のコマンドは OEM の調整データを表示します。

```text
# hexdump -C /sys/bus/nvmem/devices/rockchip-otp0/nvmem
00000000  52 56 11 26 91 fe 21 4b  50 41 30 31 37 00 00 00
00000010  00 00 00 00 10 25 16 12  2f 0e 0f 00 08 00 00 00
00000020  00 00 00 e0 0a e0 0a 1e  00 00 00 00 00 00 00 00
00000030  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00
*
00000100  00 01 02 03 04 05 06 07  08 09 0a 0b 0c 0d 0e 0f
00000110  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00
*
000001e0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00
000001f0  00 00 00 00 00 00 00 00  0f 00 00 00 00 00 00 00
```

## 3. . セキュアOTP {#3-secure-otp}

安全なOTPは異なった条件のための別のOEMの地帯を予約します。

### 3.1 OEM OTPの記述 {#31-oem-otp-description}

表は、OEMデータをサポートしました。 Rockchipは、OEMオフセットを自動的に設定する読み取り/書き込みインターフェイスを提供します。 発信者は、明示的なオフセットではなく、データの長さだけを必要とします。

| コンテンツ | タイトル | 説明 | サポートプラットフォーム |
| --- | --- | --- | --- |
| 公共キーハッシュ | 32 または 64 バイト | 公開鍵ハッシュ: セキュアブートは、公開鍵を検証し、ファームウェアの検証に使用します。 | すべてのプラットフォーム |
| セキュアブートを有効にするフラグ | 4ビットか1バイト | Secure Boot は、セキュアブートが有効になっているときにフラグを設定します。 その後、ファームウェアの認証をブートします。 | すべてのプラットフォーム |
| AVB属性ハッシュ | 32 バイト | AVBのルート証明書をAVBで確認するために使用されるAVBの根証明書ハッシュ。 | すべての OTP プラットフォーム |
| FW 暗号化キー | 16 バイト | ファームウェアの暗号化/復号化キーを使用して、起動時にファームウェアを解読します。 | RK3562/RK3568/RV1126B |
| TA 暗号化キー | 32 バイト | TA暗号化/復号化キー:暗号化されたTAは、ロード前にこのキーで復号化されます。 | RV1126/RV1109 RK3308/PX30/RK3326/ RK3358/RK3566/RK3568 RK3588/RK3528/RK3562 RV1106/RV1103/RK3576 RV1106B/RV1103B RK3506/RV1126B |
| セキュリティレベル | 1 または 2 バイト | TEEセキュリティレベルは、キーの派生のためにルートキーを選択します。 レベルは、eMMC /安全なストレージ用の異なる保護強度を提供します。 | RK3588/RK3528/RK3562 RV1106/RV1103/RK3576 RV1106B/RV1103B RK3506/RV1126B |
| OEM HUK(ヒューク) | 32 バイト | OEM 定義のハードウェア ユニク キー、TEE のセキュリティ レベル 1 のために規定され、キーの派生のための TEE によって後で使用されて。 | RK3588/RK3528/RK3562 RV1106/RV1103/RK3576 RV1106B/RV1103B RK3506/RV1126B |
| OEM 暗号化データ | 16 バイト | 基板認証を検証するために、中レベルのアンチコピーソリューションのために規定されているOEMプライベートデータ。 | RV1126/RV1109 RK3566/RK3568 RK3588/RK3528/RK3562 RV1106/RV1103/RK3576 RV1106B/RV1103B RK3506/RV1126B |
| 保護されたOEMの地帯 | セクションを見る ProtectedOEM Zone | 保護されたOEMの地帯を見て下さい | セクション保護されたOEMZoneを見て下さい |
| 非保護されたOEMの地帯 | セクション非保護OEMZoneを参照してください | セクション非保護OEMZoneを参照してください | セクション非保護OEMZoneを参照してください |
| OEMの暗号キー | セクションを見る OEM CipherKey | セクションOEMの暗号キーを見て下さい | セクションOEMの暗号キーを見て下さい |

### 3.2保護されたOEMの地帯 {#32-protected-oem-zone}

このOEMゾーンは、OP-TEE OSで動作する信頼できるアプリケーションによってのみアクセスすることができます。通常の世界は直接アクセスできません。通常の世界に曝されない機密データに使用できます。RK3588は、保護されたOEMゾーンプログラミングを無効にすることもできます。一度無効にすると、再びプログラムすることはできません。

#### 3.2.1 サポートされているプラットフォーム {#321-supported-platforms}

| プラットフォーム | 保護されたOEMの地帯の長さ | サポート 書き込み ロック |
| --- | --- | --- |
| RV1126/RV1109 | 2048バイト | サポートなし |
| RK3308/PX30/RK3326/RK3358 | 64バイト | サポートなし |
| RK3566/RK3568 | 224バイト | サポートなし |
| RK3588 | 1536 バイト | サポート |
| RK3528/RK3562 | 128バイト | サポートなし |
| RV1106/RV1103 | 224バイト | サポートなし |
| RK3576 | 128バイト | サポートなし |
| RV1106B/RV1103B | 64バイト | サポートなし |
| RK3506 | 128バイト | サポートなし |
| RV1126B | 64バイト | サポートなし |

#### 3.2.2 使用法 {#322-usage}

まず、Rockchip_Developer_Guide_TEE_SDK_CN.md に従って、rk_tee_user/ で CA および TA アプリケーションをビルド/実行します。 デモの rk_tee_user/v2/ta/rk_test/rktest_otp.c を参照してください。 欠乏した場合は、次の TA 関数を直接呼び出します。 保護された OEM ゾーンのサイズを入手してください:

```text
static TEE_Result get_oem_otp_size(uint32_t *size)
{
    TEE_UUID sta_uuid = { 0x527f12de, 0x3f8e, 0x434f,
            { 0x8f, 0x40, 0x03, 0x07, 0xae, 0x86, 0x4b, 0xaf } };
    TEE_TASessionHandle sta_session = TEE_HANDLE_NULL;
    uint32_t origin;
    TEE_Result res;
    TEE_Param taParams[4];
    uint32_t nParamTypes;

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    res = TEE_OpenTASession(&sta_uuid, 0, nParamTypes, taParams, &sta_session, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_OpenTASession failed\n");
        return res;
    }

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_VALUE_OUTPUT,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    res = TEE_InvokeTACommand(sta_session, 0, 160, nParamTypes,
                              taParams, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_InvokeTACommand returned 0x%x\n", res);
    }
    *size = taParams[0].value.a;

    TEE_CloseTASession(sta_session);
    sta_session = TEE_HANDLE_NULL;

    return TEE_SUCCESS;

}
```

保護されたOEMの地帯を読んで下さい

```text
/*
 * read_offset： 偏移区间从0 - (size - 1)
 * read_data： 参数请使⽤TA中定义的变量
 * read_data_size：读取⻓度，以字节为单位
 */
static TEE_Result read_oem_otp(uint32_t read_offset, uint8_t *read_data, uint32_t
read_data_size)
{
    TEE_UUID sta_uuid = { 0x527f12de, 0x3f8e, 0x434f,
            { 0x8f, 0x40, 0x03, 0x07, 0xae, 0x86, 0x4b, 0xaf } };
    TEE_TASessionHandle sta_session = TEE_HANDLE_NULL;
    uint32_t origin;
    TEE_Result res;
    TEE_Param taParams[4];
    uint32_t nParamTypes;

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);
    res = TEE_OpenTASession(&sta_uuid, 0, nParamTypes, taParams, &sta_session, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_OpenTASession failed\n");
        return res;
    }

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_VALUE_INPUT,
            TEE_PARAM_TYPE_MEMREF_INOUT,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    taParams[0].value.a = read_offset;
    taParams[1].memref.buffer = read_data;
    taParams[1].memref.size = read_data_size;

    res = TEE_InvokeTACommand(sta_session, 0, 130, nParamTypes,
                              taParams, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_InvokeTACommand returned 0x%x\n", res);
    }

    TEE_CloseTASession(sta_session);
    sta_session = TEE_HANDLE_NULL;

    return TEE_SUCCESS;

}
```

プログラムによって保護されるOEMの地帯

```text
/*
 * write_offset： 偏移区间从0 - (size - 1)
 * write_data： 参数请使⽤TA中定义的变量
 * write_data_size：烧写⻓度，以字节为单位
 */
static TEE_Result write_oem_otp(uint32_t write_offset, uint8_t *write_data, uint32_t
write_data_size)
{
    TEE_UUID sta_uuid = { 0x527f12de, 0x3f8e, 0x434f,
            { 0x8f, 0x40, 0x03, 0x07, 0xae, 0x86, 0x4b, 0xaf } };
    TEE_TASessionHandle sta_session = TEE_HANDLE_NULL;
    uint32_t origin;
    TEE_Result res;
    TEE_Param taParams[4];
    uint32_t nParamTypes;

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);
    res = TEE_OpenTASession(&sta_uuid, 0, nParamTypes, taParams, &sta_session, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_OpenTASession failed\n");
        return res;
    }

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_VALUE_INPUT,
            TEE_PARAM_TYPE_MEMREF_INOUT,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    taParams[0].value.a = write_offset;
    taParams[1].memref.buffer = write_data;
    taParams[1].memref.size = write_data_size;

    res = TEE_InvokeTACommand(sta_session, 0, 140, nParamTypes,
                              taParams, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_InvokeTACommand returned 0x%x\n", res);
    }

    TEE_CloseTASession(sta_session);
    sta_session = TEE_HANDLE_NULL;

    return TEE_SUCCESS;

}
```

保護されたOEMの地帯のプログラミングを無効にして下さい

```text
enum rk_otp_flag_type {
    LIFE_CYCLE_TO_MISSIONED,
    OEM_OTP_WRITE_LOCK,
};
#define CMD_SET_OTP_FLAGS       170
static TEE_Result set_oem_otp_write_lock(void)
{
    TEE_UUID sta_uuid = { 0x527f12de, 0x3f8e, 0x434f,
            { 0x8f, 0x40, 0x03, 0x07, 0xae, 0x86, 0x4b, 0xaf } };
    TEE_TASessionHandle sta_session = TEE_HANDLE_NULL;
    uint32_t origin;
    TEE_Result res;
    TEE_Param taParams[4];
    uint32_t nParamTypes;

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    res = TEE_OpenTASession(&sta_uuid, 0, nParamTypes, taParams, &sta_session, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_OpenTASession failed\n");
        return res;
    }

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_VALUE_INPUT,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    taParams[0].value.a = OEM_OTP_WRITE_LOCK;
    //disable Protected OEM Zone write from 0 to 511
    taParams[0].value.b = 0;
    res = TEE_InvokeTACommand(sta_session, 0, CMD_SET_OTP_FLAGS, nParamTypes,
                              taParams, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_InvokeTACommand returned 0x%x\n", res);
    }

    //disable Protected OEM Zone write from 512 to 1023
    taParams[0].value.b = 1;
    res = TEE_InvokeTACommand(sta_session, 0, CMD_SET_OTP_FLAGS, nParamTypes,
                              taParams, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_InvokeTACommand returned 0x%x\n", res);
    }

    //disable Protected OEM Zone write from 1024 to 1535
    taParams[0].value.b = 2;
    res = TEE_InvokeTACommand(sta_session, 0, CMD_SET_OTP_FLAGS, nParamTypes,
                              taParams, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_InvokeTACommand returned 0x%x\n", res);
    }

    TEE_CloseTASession(sta_session);
    sta_session = TEE_HANDLE_NULL;

    return TEE_SUCCESS;

}
```

保護されたOEMの地帯のためのTAの参照のデモ:

```text
TEE_Result demo_for_oem_otp(void)
{
    TEE_Result res = TEE_SUCCESS;
    uint32_t otp_size = 0;
    res = get_oem_otp_size(&otp_size);
    if (res != TEE_SUCCESS) {
        EMSG("get_oem_otp_size failed with code 0x%x", res);
        return res;
    }
    IMSG("The OEM Zone size is %d byte.", otp_size);

    uint32_t write_len = 2;
    uint8_t write_data[2] = {0xaa, 0xaa};
    uint32_t write_offset = 0;

    res = write_oem_otp(write_offset, write_data, write_len);
    if (res != TEE_SUCCESS) {
        EMSG("write_oem_otp failed with code 0x%x", res);
        return res;
    }
    IMSG("write_oem_otp succes with data: 0x%x, 0x%x", write_data[0], write_data[1]);

    uint32_t read_len = 2;
    uint8_t read_data[2];
    uint32_t read_offset = 0;

    res = read_oem_otp(read_offset, read_data, read_len);
    if (res != TEE_SUCCESS) {
        EMSG("read_oem_otp failed with code 0x%x", res);
        return res;
    }
    IMSG("read_oem_otp succes with data: 0x%x, 0x%x", read_data[0], read_data[1]);
    return res;
}
```

### 3.3 非保護されたOEMの地帯 {#33-non-protected-oem-zone}

このOEMゾーンは、Uボットとユーザースペースからアクセスでき、通常のメモリにデータを露出します。非セキュアOTPは小さく、セキュリティ上の理由で、一部のプラットフォームは非セキュアOTP OEMゾーンを予約しています。このような予約なしにプラットフォームは、U-Boot /ユーザースペースOTPアクセスが必要になったときにこのゾーンを使用することができます。

#### 3.3.1 サポートされているプラットフォーム {#331-supported-platforms}

| プラットフォーム | 非保護されたOEMの地帯の長さ |
| --- | --- |
| RK3308/PX30/RK3326/RK3358 | 64バイト |
| RK3566/RK3568/RK3588 | 64バイト |
| RV1106/RV1103 | 64バイト |
| RK3528/RK3562/RK3576 | 32 バイト |
| RV1106B/RV1103B/RK3506/RV1126B | 32 バイト |

#### 3.3.2 使用法 {#332-usage}

##### 3.3.2.1 Uボット使用 {#3321-u-boot-usage}

U-Bootでは、trusty_read_oem_ns_otpを使用して非保護OEMゾーンを読み、trusty_write_oem_ns_otpを使用してプログラムを、u-boot/lib/optee_clientApi/OpteeClientInterface.cで使用して、それをプログラムします。 参照のデモ:

```text
uint32_t demo_for_oem_ns_otp(void)
{
    TEEC_Result res = TEEC_SUCCESS;

    uint32_t write_len = 2;
    uint8_t write_data[2] = {0xbb, 0xbb};
    uint32_t write_offset = 0;

    res = trusty_write_oem_ns_otp(write_offset, write_data, write_len);
    if (res != TEEC_SUCCESS) {
        printf("trusty_write_oem_ns_otp failed with code 0x%x", res);
        return res;
    }
    printf("trusty_write_oem_ns_otp succes with data: 0x%x, 0x%x", write_data[0],
write_data[1]);

    uint32_t read_len = 2;
    uint8_t read_data[2];
    uint32_t read_offset = 0;

    res = trusty_read_oem_ns_otp(read_offset, read_data, read_len);
    if (res != TEEC_SUCCESS) {
        printf("trusty_read_oem_ns_otp failed with code 0x%x", res);
            return res;
        }
    printf("trusty_read_oem_ns_otp succes with data: 0x%x, 0x%x", read_data[0],
read_data[1]);
    return res;
}
```

##### 3.3.2.2 ユーザースペースの使用状況 {#3322-userspace-usage}

ユーザスペースアクセスでは、カーネルが非保護OEMゾーンドライバを含むかどうかを確認します。kernel/drivers/nvmem/rockchip-secure-otp.cは統合を示しています。現在、次の手順に従ってください。

1. TEE ドライバーを有効にします。プラットフォーム dtsi には以下のものがあります。

```text
firmware {
    optee: optee {
        compatible = "linaro,optee-tz";
        method = "smc";
    };
};
```

これらの2つの設定オプションを追加します。

```text
CONFIG_TEE=y
CONFIG_OPTEE=y
```

/dev/tee0 と /dev/teepriv0 の存在は、TEE ドライバーが有効になっていることを示しています。

2. 非保護されたOEMゾーンドライバーを有効にします。プラットフォームdtsiが含まれていることを確認してください。

```text
secure_otp: secure-otp {
    compatible = "rockchip,secure-otp";
    rockchip,otp-size = <32>;#此处应该修改成对应平台 Non-Protected OEM Zone 实际⼤⼩
};
```

この設定オプションを追加します。

```text
CONFIG_NVMEM_ROCKCHIP_SEC_OTP=y
```

ノード/sys/bus/nvmem/devices/rockchip-secure-otp0/nvmemは、非保護OEMゾーンドライバーが有効になっていることを示します。

3. 未保護OEMゾーンをお読みください

```text
/*
 * @offset: offset from Non-Protected OEM Zone, MUST be 4 bytes aligned
 * @buf: buf to store data which read from Non-Protected OEM Zone
 * @len: data len in bytes, MUST be 4 bytes aligned
 */
int rockchip_otp_non_protected_oem_read(int offset, char *buf, int len)
{
    int fd = 0, ret = 0;

    /* MUST be 4 bytes aligned */
    if ((offset % 4) || (len % 4))
        return -1;

    fd = open("/sys/bus/nvmem/devices/rockchip-secure-otp0/nvmem", O_RDONLY);
    if (fd < 0)
        return -1;

    ret = lseek(fd, offset, SEEK_SET);
    if (ret < 0)
        goto out;

    ret = read(fd, buf, len);
out:
    close(fd);

    return ret;
}
```

4. プログラム 保護されていないOEMの地帯

```text
/*
 * @offset: offset from Non-Protected OEM Zone, MUST be 4 bytes aligned
 * @buf: data buf for write
 * @len: data len in bytes, MUST be 4 bytes aligned
 */
int rockchip_otp_non_protected_oem_write(int offset, char *buf, int len)
{
    int fd = 0, ret = 0;

    /* MUST be 4 bytes aligned */
    if ((offset % 4) || (len % 4))
        return -1;

    fd = open("/sys/bus/nvmem/devices/rockchip-secure-otp0/nvmem", O_WRONLY);
    if (fd < 0)
        return -1;

    ret = lseek(fd, offset, SEEK_SET);
    if (ret < 0)
        goto out;

    ret = write(fd, buf, len);
out:
    close(fd);

    return ret;
}
```

5. デモを読む/書き込み

```text
void demo(void)
{
    char wbuf[4] = { 0, 1, 2, 3};
    char rbuf[4];
    int ret = 0;

    ret = rockchip_otp_non_protected_oem_write(0, wbuf, sizeof(wbuf));
    if (ret < 0) {
        printf("write non protected oem fail!\n");
        return;
    }

    ret = rockchip_otp_non_protected_oem_read(0, rbuf, sizeof(rbuf));
    if (ret < 0) {
        printf("read non protected oem fail!\n");
        return;
    }
}
```

結果は六角形で検査することもできます。

```text
# busybox hexdump -C -v /sys/bus/nvmem/devices/rockchip-secure-otp0/nvmem
00000000  00 01 02 03 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000010  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000020
```

カーネルが非保護OEMゾーンドライバーが不足している場合は、Rockchip_Developer_Guide_TEE_SDK_CN.mdに従ってrk_tee_user/をビルドします。 CAでは、invoke_otp_ns_readとinvoke_otp_ns_writeをrk_tee_user/v2/host/rk_test/rktest.cでフォローしてください。

### 3.4 OEMの暗号キー {#34-oem-cipher-key}

このOEMゾーンは、プログラミング後に変更できない顧客キーを保存します。プログラムされたキーはデータを暗号化/復号化することができます。開示を防ぐため、システムではプログラミングが提供されず、読み取りインターフェースはありません。プログラミングとアルゴリズムインターフェイスは、U-Bootおよびユーザースペースから呼び出すことができます。

#### 3.4.1 サポートされているプラットフォーム {#341-supported-platforms}

| プラットフォーム | OEMの暗号キーの長さ | サポート ハードウェアは読みます |
| --- | --- | --- |
| RV1126/RV1109 | キー0-3: 16 か 32 | サポートなし |
| RK3566/RK3568 | キー0-3: 16 か 24 か 32 | サポートなし |
| RK3588 | キー2:16または24のキー0 1 3:16か24か32 | サポート |
| RK3528/RK3562/RK3576 | キー0-3: 16 か 24 か 32 | サポート |
| RV1106/RV1103/RV1106B/RV1103B | キー0-3: 16 か 24 か 32 | サポートなし |
| RK3506/RV1126B | キー0-3: 16 か 24 か 32 | サポート |

#### 3.4.2 使用法 {#342-usage}

##### 3.4.2.1 Uボット使用量 {#3421-u-boot-usage}

Uボットでは、u-boot/lib/optee_clientApi/OpteeClientInterface.cのtrusty_write_oem_otp_keyとプログラムOEMの暗号キー。 uint32_t trusty_write_oem_otp_key (enum RK_OEM_OTP_KEYID key_id、uint8_t * byte_buf、uint32_t byte_len)のため、key_idは次のように定義されます。

```text
enum RK_OEM_OTP_KEYID {
    RK_OEM_OTP_KEY0 = 0,
    RK_OEM_OTP_KEY1 = 1,
    RK_OEM_OTP_KEY2 = 2,
    RK_OEM_OTP_KEY3 = 3,
    RK_OEM_OTP_KEY_FW = 10, //keyid of fw_encryption_key
    RK_OEM_OTP_KEYMAX
};
```

リストされているプラットフォームはすべてRK_OEM_OTP_KEY0、RK_OEM_OTP_KEY1、RK_OEM_OTP_KEY2およびRK_OEM_OTP_KEY3をサポートしています。 RV1126/RV1109は、主にBootROMによって使用されてLoaderファームウェアを解読するサポートRK_OEM_OTP_KEY_FWを、主に支えます。 顧客はまた、アプリケーションデータまたはカーネルファームウェアの復号化のためにそれを使うかもしれません。 Uブートプログラミングのデモ:

```text
uint32_t demo_for_trusty_write_oem_otp_key(void)
{
    uint32_t res;
    uint8_t key[16] = {
        0x53, 0x46, 0x1f, 0x93, 0x4b, 0x16, 0x00, 0x28,
        0xcc, 0x34, 0xb1, 0x37, 0x30, 0xa4, 0x72, 0x66,
    };
    res = trusty_write_oem_otp_key(RK_OEM_OTP_KEY0, key, sizeof(key));
    if (res)
        printf("test trusty_write_oem_otp_key fail! 0x%08x\n", res);
    else
        printf("test trusty_write_oem_otp_key success.\n");
    return res;
}
```

OEMの暗号キーが既にプログラムされているかどうかUブートでテストするには、u-boot/lib/optee_clientApi/OpteeClientInterface.cのtrusty_oem_otp_key_is_writtenを呼び出します。 参照のデモ:

```text
void demo_for_trusty_oem_otp_key_is_written(void)
{
    uint8_t value;
    uint32_t res = trusty_oem_otp_key_is_written(RK_OEM_OTP_KEY0, &value);
    if (res == TEEC_SUCCESS) {
        printf("oem otp key is %s", value ? "written" : "empty");
    } else {
        printf("access oem otp key fail!");
    }
}
```

一部のプラットフォームは、ハードウェア読み取りをサポートしています。 trusty_set_oem_hr_otp_read_lock を呼び出すと、u-boot/lib/optee_clientApi/OpteeClientInterface.c は CPU アクセスをキーに削除します。 キーデータは、セキュアで通常のメモリでも表示され、CPU から隔離されます。 ハードウェアは、自動的に暗号化操作用の暗号モジュールに配信されます。 RK3588では、RK_OEM_OTP_KEY0、RK_OEM_OTP_KEY1 または RK_OEM_OTP_KEY2 はまた他の OTP データへの CPU アクセスを変えます: SecureBoot、セキュリティレベルおよび類似の分野はプログラミングの許可を失います。それを呼び出す前にこれ以上 OTP プログラミングが要求されないことを保障します。 RK3588 の RK_OEM_OTP_KEY3 を締めることは他の OTP アクセスに影響を与えません。 RK3588 U ブート ハードウェア 読書デモ:

```text
uint32_t demo_for_trusty_set_oem_hr_otp_read_lock(void)
{
    uint32_t res;

    res = trusty_set_oem_hr_otp_read_lock(RK_OEM_OTP_KEY0);
    if (res)
        printf("test trusty_set_oem_hr_otp_read_lock fail! 0x%08x\n", res);
    else
        printf("test trusty_set_oem_hr_otp_read_lock success.\n");
    return res;
}
```

U ボットの OEM の暗号鍵と暗号化/復号化するには、u-boot/lib/optee_clientApi/OpteeClientInterface.c の trusty_oem_otp_key_cipher を呼び出します。 参照のデモ:

```text
uint32_t demo_for_trusty_oem_otp_key_cipher(void)
{
    uint32_t res;
    rk_cipher_config config;
    uintptr_t src_phys_addr, dest_phys_addr;
    uint32_t key_id = RK_OEM_OTP_KEY0;
    uint32_t key_len = 16;
    uint32_t algo = RK_ALGO_AES;
    uint32_t mode = RK_CIPHER_MODE_CBC;
    uint32_t operation = RK_MODE_ENCRYPT;
    uint8_t iv[16] = {
        0x10, 0x44, 0x80, 0xb3, 0x88, 0x5f, 0x02, 0x03,
        0x05, 0x21, 0x07, 0xc9, 0x44, 0x00, 0x1b, 0x80,
    };
    uint8_t inout[16] = {
        0xc9, 0x07, 0x21, 0x05, 0x80, 0x1b, 0x00, 0x44,
        0xac, 0x13, 0xfb, 0x23, 0x93, 0x4a, 0x66, 0xe4,
    };
    uint32_t data_len = sizeof(inout);

    config.algo = algo;
    config.mode = mode;
    config.operation = operation;
    config.key_len = key_len;
    config.reserved = NULL;
    memcpy(config.iv, iv, sizeof(iv));

    src_phys_addr = (uintptr_t)inout;
    dest_phys_addr = src_phys_addr;

    res = trusty_oem_otp_key_cipher(key_id, &config,
                    src_phys_addr,
                    dest_phys_addr,
                    data_len);
    if (res)
        printf("test trusty_oem_otp_key_phys_cipher fail! 0x%08x\n", res);
    else
        printf("test trusty_oem_otp_key_phys_cipher success.\n");

    return res;
}
```

##### 3.4.2.2 ユーザースペースの使用状況 {#3422-userspace-usage}

OEM Cipher KeyのUserspaceプログラミング/使用はU-Bootに似ています。同じ注意が適用されます。 librkcrypto/demo/demo_otpkey.cを参照してください。 librkcryptoソースとRockchip_Developer_Guide_Crypto_HWRNG_CN.pdfはデフォルトでSDKに統合されています。 Androidでは、librkcryptoはハードウェア/ロックチップ/下にあります。

Linux では、librkcrypto ソースは外部/下にあります。

### 3.5 OTPの寿命 {#35-otp-life-cycle}

一部のプラットフォームは、さまざまなライフサイクルステージでデータアクセス権限をコントロールするOTPライフサイクルをサポートしています。

#### 3.5.1 サポートされているプラットフォーム {#351-supported-platforms}

| プラットフォーム | OTPのライフ サイクルのタイプ | 説明 |
| --- | --- | --- |
| RK3588 | ブランク/テスト済み/提案/撮影 | 許可書を空白(最上位)からミッション(最下)に読み書きします。 より高いパーミッションステージは、逆に決して下へ移行することができます。 チップは、工場を所定の状態で残します。 OEMはミッションを付与することができます。この変更は、一部のOTPデータへのアクセス権限を変更します。 |

#### 3.5.2 許可変更 {#352-permission-changes}

表は、暫定およびミッションのステージでRK3588 OTPアクセス権限を表示します。 RW は読み書きを意味します。R は読み取り専用を意味します。

| コンテンツ | 提供: | ミッション | 説明 |
| --- | --- | --- | --- |
| セキュアブートを有効にするフラグ | RW | R | 機能が必要であれば、OTPライフサイクルを変更する前にセキュアブートを有効にします。 Rockchip_Developer_Guide_Secure_Boot_Application_Note_EN.md を参照してください。 |
| RSA パブリックハッシュ | RW | R | 上記と同じ |
| セキュリティレベル | RW | R | 選択可能なセキュリティ強度については、OTPライフサイクルを変更する前にセキュリティレベルを選択します。 Rockchip_Developer_Guide_TEE_SDK_CN を参照してください。 |
| OEMの暗号Key0-2 | RW | 読み込み/書き込みアクセスなし | OEMの暗号のキー セクションを参照してください。 |
| FW 暗号化キー | RW | 読み込み/書き込みアクセスなし | 主にLoaderファームウェアを暗号化します。 bootRomは起動時にこのキーで復号化します。 |

#### 3.5.3 使用法 {#353-usage}

OTPライフサイクルは、現在、安全な世界でのみ変更できます。 ミッションを規定する変更には、Rockchip_Developer_Guide_TEE_SDK_CN.md に従って、rk_tee_user/ の CA/TA をビルド/実行し、次に TA で次の関数を呼び出す。

```text
enum rk_otp_flag_type {
    LIFE_CYCLE_TO_MISSIONED,
    OEM_OTP_WRITE_LOCK,
};
#define CMD_SET_OTP_FLAGS       170
static TEE_Result set_otp_life_cycle_to_missioned(void)
{
    TEE_UUID sta_uuid = { 0x527f12de, 0x3f8e, 0x434f,
            { 0x8f, 0x40, 0x03, 0x07, 0xae, 0x86, 0x4b, 0xaf } };
    TEE_TASessionHandle sta_session = TEE_HANDLE_NULL;
    uint32_t origin;
    TEE_Result res;
    TEE_Param taParams[4];
    uint32_t nParamTypes;

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    res = TEE_OpenTASession(&sta_uuid, 0, nParamTypes, taParams, &sta_session, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_OpenTASession failed\n");
        return res;
    }

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_VALUE_INPUT,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    taParams[0].value.a = LIFE_CYCLE_TO_MISSIONED;
    res = TEE_InvokeTACommand(sta_session, 0, CMD_SET_OTP_FLAGS, nParamTypes,
                              taParams, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_InvokeTACommand returned 0x%x\n", res);
    }

    TEE_CloseTASession(sta_session);
    sta_session = TEE_HANDLE_NULL;

    return TEE_SUCCESS;

}
```

{% endraw %}
