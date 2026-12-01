---
title: 完全なRockchipPCIe EPの標準的なカードAPIの参照:Linux RC、Windows ioctlおよびEP
description: 完全なRockchipPCIe EP標準カードAPIリファレンス:Linux RC、Windows ioctl、EP — V3.3.0。
excerpt: 完全なRockchipPCIe EP標準カードAPIリファレンス:Linux RC、Windows ioctl、EP — V3.3.0。
translation_key: 110-rockchip-pcie-ep-standard-card-apis
slug: 110-rockchip-pcie-ep-standard-card-apis
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- PCIe
- API
- DMA
- チップ接続
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# 完全なRockchipPCIe EPの標準的なカードAPIの参照:Linux RC、Windows ioctlおよびEP

ソースV3.3.0、各言語で57ページ。 API、構文、パラメータ、戻り値、構造物、サンプルが保持されます。 これはプラットフォーム参照です。実際のArmSoM PCIe EP / RC機能、chips_connect SDKバージョン、カーネルとドライバABI。 これらのAPIはArmSoMテストのサポートの保証ではありません。 リセット、ファームウェアのダウンロード、またはDMA操作は行われません。 ソースに独立した技術的な図が発生しません。 テーブルは編集可能です。

> ソースの矛盾を保持: bar5 ゲッターは bar1 として記述されます; rk_pcie_task_destroy は rk_pcie_ap_init を参照します; 前提条件 rk_pcie_dev_init はリストされた rk_pcie_device_init と異なり、Windows 見出しは EP を言う RC ioctl をリストしている間。 マッチング SDK でこれらを検証するのではなく、API の変更を推測する。

> API のスペルは、ソースと異なる:中国語ページ 30 と 56 では、`E_TASK_MSG_DESTORY` を使用します。一方、英語は `E_TASK_MSG_DESTROY` を使用します。各ソースのスペルは保持されます(ロシア語とドイツ語は英語をフォローします)。コンパイル時に一致する SDK ヘッダを使用してください。繰り返し `pthread_mutex_unlock` 呼び出しと `if (ret)` の例のブランチは、ランタイム検証なしでも保持されます。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

## 1. . チップはAPI参照を接続します {#1-chips-connect-api-reference}

### 1.1 PCIe Linuxルートコンプレックス {#11-pcie-linux-root-complex}

#### 1.1.1 rk_pcie_get_pci_bus_addresses {#111-rk_pcie_get_pci_bus_addresses}



**記述**

 マッチングするPCIデバイスバスアドレスをシステムに取得します。 

**Syntax**(シンタックス)**



```text
int rk_pcie_get_pci_bus_addresses(int vendor_id, int device_id, struct pcie_dev_bus
*pci_bus)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| vendor_id | PCIeベンダー識別子 | 入力 |
| device_id | PCIe製品識別子 | 入力 |
| pci_bus | PCIデバイスバスアドレスの指示 | 出力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | エラーは、エラーコードを参照してください。 |



**例**

 以下は、rk_pcie_device_initの一例です。 

**関連トピック**

 rk_pcie_get_pci_bus_addresses

#### 1.1.2 rk_pcie_device_init {#112-rk_pcie_device_init}



**記述**

 PCIeデバイスを初期化します。



**Syntax**(シンタックス)**



```text
RK_PCIE_HANDLES rk_pcie_device_init(struct pcie_dev_attr_st *dev)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| 開発 | PCIeデバイス構成構造 | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| NULL 以外 | 成功 |
| NULL | 失敗 |



**例**



```text
#define VENDOR_ID                   0x1d87
#define DEVICE_ID                   0x356a

struct pcie_dev_bus dev_bus;
struct pcie_dev_attr_st dev_attr;
RK_PCIE_HANDLES rk_handle;
int ret;

ret = rk_pcie_get_pci_bus_addresses(VENDOR_ID, DEVICE_ID, &dev_bus);
if (ret != 0) {
    printf("get pci bus address fail\n");
    return -1;
}

printf("ep dev max num : %d\n", dev_bus.dev_max_num);
if (dev_bus.dev_max_num == 0) {
    printf("no ep device, exit ... \n");
} else {
    // Initialize PCIe device
    dev_attr.using_rc_dma = 0; // Disable RC DMA, use EP DMA transfer
    dev_attr.rc_dma_chn = 0;
    dev_attr.vendor_id = VENDOR_ID;
    dev_attr.device_id = DEVICE_ID;
    dev_attr.use_dma_only_in_rc = 0;
    // Select the first matching device
    memcpy(dev_attr.pci_bus_address, dev_bus.pci_bus_address[0],
strlen(dev_bus.pci_bus_address[0]));

    // Initialize EP device
    rk_handle = rk_pcie_device_init(&dev_attr);
    if (rk_handle == NULL) {
        printf("pcie device init fail:%s \n", dev_attr.pci_bus_address);
        return -1;
    }

    // Deinitialize PCIe device, release resources
    ret = rk_pcie_device_deinit(rk_handle, 0);
    if (ret != 0) {
        printf("pcie deinit device fail....ret = %d\n", ret);
        return -1;
    }
}
```



**関連トピック**

 rk_pcie_device_deinit

#### 1.1.3 rk_pcie_device_deinit {#113-rk_pcie_device_deinit}



**記述**

 PCIeデバイスとリリースリソースを初期化します。 

**Syntax**(シンタックス)**



```text
int rk_pcie_device_deinit(RK_PCIE_HANDLES handles, int en_remove)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |
| en_remove | リソースを解放し、デバイスを削除 | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | ノーマル |
| ノンゼロ | 例外は、エラーコードを参照してください。 |



**例**

 以下は、rk_pcie_device_initの一例です。 

**関連トピック**

 rk_pcie_device_init

#### 1.1.4 rk_pcie_task_create {#114-rk_pcie_task_create}



**記述**

 属性に基づいてタスクを作成, 対応するメモリを割り当てる, BUFFs を管理します。. このインターフェイスは、タスク作成インターフェイスを呼び出すために、EP デバイスをブロックし、待機します。. 

**Syntax**(シンタックス)**



```text
int rk_pcie_task_create(RK_PCIE_HANDLES handles, struct pcie_task_attr_st *task)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |
| タスク | PCIeタスク構成構造 | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0よりも大きい | ノーマル、task_id |
| 0未満 | 例外は、エラーコードを参照してください。 |



**例**



```text
// Select the first matching device
rc_ctx.rk_handle = rk_pcie_device_init(&rc_ctx.dev_attr);
if (rc_ctx.rk_handle == NULL) {
    printf("pcie device init fail:%s \n", rc_ctx.dev_attr.pci_bus_address);
    return -1;
}

rc_ctx.task_attr.send_buff_num = 5; // Number of send buffers
rc_ctx.task_attr.send_buff_size = 1048576;   // Size of send buffer
rc_ctx.task_attr.recv_buff_num = 5; // Number of receive buffers
rc_ctx.task_attr.recv_buff_size = 8294408 ;  // Size of receive buffer
rc_ctx.task_attr.wait_timeout_ms = -1;  // Blocking wait
rc_ctx.task_id = rk_pcie_task_create(rc_ctx.rk_handle, &rc_ctx.task_attr);
if (rc_ctx.task_id < 0) {
    printf("pcie init create task fail....\n");
    return -1;
}

rk_pcie_get_ep_mode(rc_ctx.rk_handle, &rc_ctx.devmode);
printf("ep ap init, dev mode: %d, submode: %d\n", rc_ctx.devmode.mode,
rc_ctx.devmode.submode);
ret = rk_pcie_task_destroy(rc_ctx.rk_handle, rc_ctx.task_id);
if (ret != 0) {
    printf("pcie destory task fail....ret = %d\n", ret);
    return -1;
}
```



**関連トピック**

 rk_pcie_task_destroy 

免責事項

 このインターフェイスは、rk_pcie_dev_init に依存し、rk_pcie_dev_init は、タスクの初期化の前にデバイスを初期化するために最初に呼び出されなければならない。

#### 1.1.5 rk_pcie_task_destroy {#115-rk_pcie_task_destroy}



**記述**

 タスクを脱着し、タスクに関連するメモリとBUFF管理リソースを解放します。 

**Syntax**(シンタックス)**



```text
int rk_pcie_task_destroy(RK_PCIE_HANDLES handles, int task_id)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |
| task_id | タスク ID | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | ノーマル |
| ノンゼロ | エラーは、エラーコードを参照してください。 |



**例**

 以下は、rk_pcie_ap_initの一例です。 

**関連トピック**

 rk_pcie_ap_init

#### 1.1.6 rk_pcie_boot_init {#116-rk_pcie_boot_init}



**記述**

 PCIE BOOTを初期化 

**Syntax**(シンタックス)**



```text
int rk_pcie_boot_init(RK_PCIE_HANDLES handles)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | ノーマル |
| ノンゼロ | エラー、エラーコードを参照してください。 |



**例**



```text
// Initialize PCIE device
rc_ctx.rk_handle = rk_pcie_device_init(&rc_ctx.dev_attr);
if (rc_ctx.rk_handle == NULL) {
    printf("device init fail \n");
    return -1;
}

// Initialize PCIE Boot
ret = rk_pcie_boot_init(rc_ctx.rk_handle);
if (ret != 0) {
    printf("pcie boot init ep fail....ret = %d\n", ret);
    return -1;
}

// pcie boot
rk_pcie_boot_download_firmware_list(&rc_ctx, &pcie_boot_info, &pcie_boot_ini);

// ep boot
rk_ep_boot_download_firmware_list(&rc_ctx, &ep_boot_info, &ep_boot_ini);

// Release PCIE Boot resources
ret = rk_pcie_boot_deinit(rc_ctx.rk_handle);
if (ret != 0) {
    printf("pcie boot deinit ep fail....ret = %d\n", ret);
    return -1;
}

printf("download ep end\n");
```



**関連トピック**

 rk_pcie_boot_deinit 

免責事項

 このインターフェイスは、rk_pcie_dev_initに依存します。, あなたは、起動初期化を進める前に、デバイスを初期化するためにrk_pcie_dev_initを呼び出す必要があります.

#### 1.1.7 rk_pcie_boot_deinit {#117-rk_pcie_boot_deinit}



**記述**

 PCIe BOOTを脱硝する。 

**Syntax**(シンタックス)**



```text
int rk_pcie_boot_deinit(RK_PCIE_HANDLES handles)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | ノーマル |
| ノンゼロ | エラーは、エラーコードを参照してください。 |



**例**

 rk_pcie_boot_init 

**関連トピック**

 rk_pcie_boot_init

#### 1.1.8 rk_pcie_boot_download_firmware {#118-rk_pcie_boot_download_firmware}



**記述**

 PCIE BOOTファームウェアをダウンロードします。 

**Syntax**(シンタックス)**



```text
int rk_pcie_boot_download_firmware(RK_PCIE_HANDLES handles, unsigned char *firmware, size_t
firmware_size, unsigned long remote_load_addr)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |
| ファームウェア | ファームウェアデータ | 入力 |
| firmware_size | ファームウェアのサイズ | 入力 |
| remote_load_addr | リモートファームウェアの負荷アドレス | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | ノーマル |
| ノンゼロ | エラーは、エラーコードを参照してください。 |



**例**



```text
int rk_ep_download_firmware(struct rc_context_st *rc_ctx, char *firmware, unsigned long
load_addr)
{
    int fd;
    unsigned long len;
    unsigned long size = 1024 * 1024;
    void *buffer = malloc(size);
    int ret;
    fd = open(firmware, O_RDONLY);
    if (fd == -1) {
        printf(" open %s file error, ret = %d \n", firmware, fd);
        return -1;
    }

    while ((len = read(fd, buffer, size)) > 0) {
        ret = rk_pcie_boot_download_firmware(rc_ctx->rk_handle, buffer, len, load_addr);
        if (ret != 0) {
            return -1;
        }

        load_addr += len;
    }

    close(fd);
    return 0;
}
```



**関連トピック**

 rk_ep_download_firmware

#### 1.1.9 rk_pcie_boot_run {#119-rk_pcie_boot_run}



**記述**

 PCIe BOOTファームウェアを起動します。 

**Syntax**(シンタックス)**



```text
int rk_pcie_boot_run(RK_PCIE_HANDLES handles)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | ノーマル |
| ノンゼロ | エラーは、エラーコードを参照してください。 |



**例**

 rk_pcie_boot_init 

**関連トピック**

 rk_pcie_boot_run

#### 1.1.10 rk_pcie_get_ep_info {#1110-rk_pcie_get_ep_info}



**記述**

 96KB の最大のサポートで、EP ステータス情報を取得します。 

**Syntax**(シンタックス)**



```text
int rk_pcie_get_ep_info(RK_PCIE_HANDLES handles, void *status, size_t status_size)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |
| ステータス | void ポインタ、ユーザが定義するステータス構造 | 出力 |
| status_size | ステータス構造のサイズ | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | ノーマル |
| ノンゼロ | エラーは、エラーコードを参照してください。 |



**例**



```text
struct ep_info_st {
    unsigned int link_status;
    unsigned int temp;
    long long timestamp;
    unsigned char cpu_load;
    unsigned char npu_load;
    unsigned char gpu_load;
};

long long timestamp;
while(1) {
    ret = rk_pcie_get_ep_info(rc_ctx.rk_handle, ep_info, sizeof(struct ep_info_st));
    if(timestamp == ep_info->timestamp) {
        printf("EP device status is abnormal \n");
        break;
    }
    timestamp = ep_info->timestamp;
}
```



**関連トピック**

 rk_pcie_get_ep_info

#### 1.1.11 rk_pcie_get_user_cmd {#1111-rk_pcie_get_user_cmd}



**記述**

 ユーザ定義のコマンド領域で、BAR0の特定の場所にあるメモリポインタを取得します。 256KBまでサポートします。 

**Syntax**(シンタックス)**



```text
void *rk_pcie_get_user_cmd(RK_PCIE_HANDLES handles)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| NULL 以外 | 通常、カスタムコマンドエリアへのポインタ |
| NULL | エラー |



**例**



```text
struct user_cmd_st {
    unsigned int max_chn;
    unsigned int width;
    unsigned int height;
    unsigned int codecid;
    unsigned int output_id;
    unsigned int init;
};

user_cmd = (struct user_cmd_st *)rk_pcie_get_user_cmd(rc_ctx.rk_handle);
user_cmd->max_chn = rc_ctx.max_chn;
user_cmd->width = rc_ctx.width;
user_cmd->height = rc_ctx.height;
user_cmd->codecid = rc_ctx.codecid;
user_cmd->output_id = 1; //0:RGB888 1:BGRA8888
user_cmd->init = 1;
```



**関連トピック**

 rk_pcie_get_user_cmd

#### 1.1.12 rk_pcie_get_buff {#1112-rk_pcie_get_buff}



**記述**

 利用可能なPCIeバッファを取得します。 

**Syntax**(シンタックス)**



```text
struct pcie_buff_node *rk_pcie_get_buff(RK_PCIE_HANDLES handles, int task_id, enum
EBuff_Type type)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |
| task_id | タスク ID | 入力 |
| 型 号 | PCIeバフタイプ | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| NULL 以外 | 利用可能なバフのポインター |
| NULL | 利用可能なバフポインターなし |



**例**



```text
node = rk_pcie_get_buff(ctx->rk_handle, ctx->task_id, E_RECV); //Obtain an available receive BUF
if (node) {
    if (check_info(node->vir_addr + node->size - CHECK_SIZE) == 0) { //Verify the BUF data is correct
        pthread_mutex_unlock(&ctx->mutex_stream_speed);
        ctx->stream_speed_index++;
        pthread_mutex_unlock(&ctx->mutex_stream_speed);
        memset(node->vir_addr + node->size - CHECK_SIZE, 0, CHECK_SIZE);
    } else {
        printf("check data ==================== error \n");
        for (int i = 0; i < CHECK_SIZE; i++) {
            unsigned char *p = node->vir_addr + node->size - CHECK_SIZE;
            printf("%d ", p[i]);
        }
        printf("\ncheck data ===ssss========node->size = %d======== error \n", (int)node-
>size);
    }
    rk_pcie_release_buff(ctx->rk_handle, ctx->task_id, node);  //Release BUF
} else {
    usleep(1000);
}
```



**関連トピック**

 rk_pcie_release_buff

#### 1.1.13 rk_pcie_send_buff {#1113-rk_pcie_send_buff}



**記述**

 PCIEバッファを送信します。DMA転送が完了するまでブロックします。 

**Syntax**(シンタックス)**



```text
int rk_pcie_send_buff(RK_PCIE_HANDLES handles, int task_id, struct pcie_buff_node *pbuff)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |
| task_id | タスク ID | 入力 |
| パンフ | PCIEバッファポインター | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | データをDMA経由で転送されていることを示す、成功を送信してください。 |
| ノンゼロ | エラーは、エラーコードを参照してください。 |



**例**



```text
node = rk_pcie_get_buff(ctx->rk_handle, ctx->task_id, E_SEND); // Get an available send buffer
if (node) {
    node->size = buffer_size;
    // Operate on the buffer, write data
    memcpy(node->vir_addr, mptr, node->size);
    add_check_info(node->vir_addr + node->size - CHECK_SIZE);
    rk_pcie_send_buff(ctx->rk_handle, ctx->task_id, node); // Send to the other end
    index++;
} else {
    usleep(1000);
}
```



**関連トピック**

 rk_pcie_send_buff

#### 1.1.14 rk_pcie_get_bar1_user_buffer {#1114-rk_pcie_get_bar1_user_buffer}



**記述**

 bar1の仮想マッピングアドレスを取得する。 

**Syntax**(シンタックス)**



```text
void *rk_pcie_get_bar1_user_buffer(RK_PCIE_HANDLES handles)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | マッチング機器の全てのハンドル | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 無効 * | バーチャルアドレス |
| NULL | エラー、エラーコードを参照してください。 |

#### 1.1.15 rk_pcie_get_bar5_user_buffer {#1115-rk_pcie_get_bar5_user_buffer}



**記述**

 bar1 の仮想マッピングアドレスを取得します。 

**Syntax**(シンタックス)**



```text
void *rk_pcie_get_bar5_user_buffer(RK_PCIE_HANDLES handles)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | マッチング機器の全てのハンドル | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 無効 * | バーチャルアドレス |
| NULL | エラー、エラーコードを参照してください。 |

#### 1.1.16 rk_pcie_set_bar_inbound_cpu_addr {#1116-rk_pcie_set_bar_inbound_cpu_addr}



**記述**

 棒インバウンドマッピングを設定します。 

**Syntax**(シンタックス)**



```text
u_int64_t rk_pcie_set_bar_inbound_cpu_addr(RK_PCIE_HANDLES handles, u_int32_t atu_index,
u_int64_t cpu_address, u_int32_t size)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | マッチング機器の全てのハンドル | 入力 |
| atu_index | ATUインデックス | 入力 |
| cpu_address | マッピングされた CPU アドレス | 入力 |
| サイズ | マッピングサイズ制限 | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| cpu_address | CPUアドレスを返す |

#### 1.1.17 rk_pcie_release_buff {#1117-rk_pcie_release_buff}



**記述**

 PCIE バッファを解放します。 

**Syntax**(シンタックス)**



```text
int rk_pcie_release_buff(RK_PCIE_HANDLES handles, int task_id, struct pcie_buff_node *pbuff)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | マッチングデバイスの全対応 | 入力 |
| task_id | タスク ID | 入力 |
| パンフ | PCIE Bufferへのポインター | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功裏にリリース |
| ノンゼロ | エラー、エラーコードを参照してください。 |



**例**

 rk_pcie_get_buff 

**関連トピック**

 rk_pcie_release_buff

#### 1.1.18 rk_pcie_get_buff_max_size {#1118-rk_pcie_get_buff_max_size}



**記述**

 バッファでサポートされる最大サイズを取得します。 

**Syntax**(シンタックス)**



```text
long rk_pcie_get_buff_max_size(RK_PCIE_HANDLES handles, int task_id, enum EBuff_Type type)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | マッチング機器の全てのハンドル | 入力 |
| task_id | タスク ID | 入力 |
| 型 号 | PCIEバッファの種類 | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 に大きいか等しい | バッファサイズ |
| 0未満 | エラー、エラーコードを参照してください。 |



**例**



```text
long buffer_size = rk_pcie_get_buff_max_size(ctx->rk_handle, ctx->task_id, E_SEND);
```



**関連トピック**

 rk_pcie_get_buff_max_size

#### 1.1.19 rk_pcie_get_ep_mode {#1119-rk_pcie_get_ep_mode}



**記述**

 EPデバイスの現在の動作モードを取得する、ローダー、カーネル、アプリケーション、その他のモードからステータス取得をサポートする。 rk_pcie_rc.hでモード情報を得ることができます 

**Syntax**(シンタックス)**



```text
int rk_pcie_get_ep_mode(RK_PCIE_HANDLES handles, struct pcie_dev_mode *devmode)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |
| 開発モード | デバイスモード構造 | 出力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | エラーは、エラーコードを参照してください。 |



**例**



```text
struct rc_context_st {
    RK_PCIE_HANDLES rk_handle;
    struct pcie_task_attr_st dev_attr;
    struct pcie_dev_mode devmode;
}rc_ctx;

// Initialize the first matching device
rc_ctx.rk_handle = rk_pcie_device_init(&rc_ctx.dev_attr);
if (rc_ctx.rk_handle == NULL) {
    printf("device init fail \n");
    usleep(1000000);
    continue;
}

rk_pcie_get_ep_mode(rc_ctx.rk_handle, &rc_ctx.devmode);
printf("111 ep device init, dev mode: 0x%.2x, submode: 0x%.2x\n", rc_ctx.devmode.mode,
rc_ctx.devmode.submode);
```



**関連トピック**

 rk_pcie_get_ep_mode

#### 1.1.20 PCIデバイスを再スキャン {#1120-rescanning-pci-devices}



**記述**

 再スキャンシステムPCIデバイスは、EPデバイスが異常な再起動後に回復するために必要であり、デバイスを取り外して再スキャンします。 

**Syntax**(シンタックス)**



```text
void rk_pcie_rescan_devices(void)
```



**パラメータ**



なし 

**戻り値**

 なし 

**例**

 なし 

**関連トピック**

 rk_pcie_rescan_devices

#### 1.1.21 rk_pcie_send_msg_to_ep_bus {#1121-rk_pcie_send_msg_to_ep_bus}



**記述**

 EP 側へメッセージを送信し、メッセージごとに最大 1504Bytes を送信します。 

**Syntax**(シンタックス)**



```text
int rk_pcie_send_msg_to_ep_bus(RK_PCIE_HANDLES handles, int task_id, void *data, size_t
size)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |
| task_id | タスク ID | 入力 |
| データ | メッセージのポインタ | 入力 |
| サイズ | メッセージの長さ | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | エラーは、エラーコードを参照してください。 |



**例**



```text
rc_ctx.task_attr.send_buff_num = 5;
rc_ctx.task_attr.send_buff_size = 5 * 1024 * 1024;
rc_ctx.task_attr.recv_buff_num = 5;
rc_ctx.task_attr.recv_buff_size = 5 * 1024 * 1024;
rc_ctx.task_attr.wait_timeout_ms = -1;
rc_ctx.task_id = rk_pcie_task_create(rc_ctx.rk_handle, &rc_ctx.task_attr);
if (rc_ctx.task_id < 0) {
    printf("pcie init create task fail....\n");
    return -1;
}

rk_pcie_get_ep_mode(rc_ctx.rk_handle, &rc_ctx.devmode);
printf("ep ap init, dev mode: 0x%.2x, submode: 0x%.2x\n", rc_ctx.devmode.mode,
rc_ctx.devmode.submode);

rc_ctx.user_cmd.cmd = EP_TEST_STATUS_RUN_APP;
rk_pcie_send_msg_to_ep_bus(rc_ctx.rk_handle, rc_ctx.task_id, (void *)&rc_ctx.user_cmd,
sizeof(struct task_user_cmd_st));
```



**関連トピック**

 rk_pcie_send_msg_to_ep_bus

#### 1.1.22 rk_pcie_get_msg_for_task_id {#1122-rk_pcie_get_msg_for_task_id}



**記述**

 タスク ID による EP メッセージの取得 

**Syntax**(シンタックス)**



```text
int rk_pcie_get_msg_for_task_id(RK_PCIE_HANDLES handles, struct pcie_task_msg_st *msg, int
task_id, int timeout_ms)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |
| メッセージ | メッセージを構造化するためのポインター | 出力 |
| task_id | タスク ID | 入力 |
| timeout_ms | ミリ秒単位でタイムアウト, -1 ブロックモード (推奨しない, カーネルが無期限に待機します), 推奨 100ms | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | エラーは、エラーコードを参照してください。 |



**例**



```text
unsigned char cmd;
struct pcie_task_msg_st msg;
ret = rk_pcie_get_msg_for_task_id(rc_ctx.rk_handle, &msg, rc_ctx.task_id, 100);
if (ret == RK_PCIE_OK) {
    cmd = msg.data[0];
    printf("recv ep msg: %d \n", cmd);
    if (cmd == 10) {
        break;
    }
}
```



**関連トピック**

 rk_pcie_get_msg_for_task_id

#### 1.1.23 rk_pcie_get_ep_obj_info {#1123-rk_pcie_get_ep_obj_info}



**記述**

 EPデバイスの基本的な情報を取得する 

**Syntax**(シンタックス)**



```text
int rk_pcie_get_ep_obj_info(RK_PCIE_HANDLES handles, struct pcie_ep_obj_info_for_user *info)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |
| 情報 | 基本情報のためのバッファ | 出力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | エラー、エラーコードを参照してください。 |



**例**



```text
struct pcie_ep_obj_info_for_user info;
ret = rk_pcie_get_msg_for_task_id(rc_ctx.rk_handle, &info);
if (ret == RK_PCIE_OK) {
    return ret;
}
```

#### 1.1.24 rk_pcie_get_ep_err_event_count {#1124-rk_pcie_get_ep_err_event_count}



**記述**

 PCIe EPエラーイベントカウントを取得します。 

**Syntax**(シンタックス)**



```text
int rk_pcie_get_ep_err_event_count(RK_PCIE_HANDLES handles, struct pcie_err_event_count
*info)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |
| 情報 | PCIe エラーイベントカウント | 出力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | エラー、エラーコードを参照 |



**例**



```text
struct pcie_err_event_count info;
ret = rk_pcie_get_ep_err_event_count(rc_ctx.rk_handle, &info);
if (ret == RK_PCIE_OK) {
    return ret;
}
```

#### 1.1.25 rk_pcie_is_alive {#1125-rk_pcie_is_alive}



**記述**

 PCIeリンクが正常かどうかを確認してください。 

**Syntax**(シンタックス)**



```text
int rk_pcie_is_alive(RK_PCIE_HANDLES handles);
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| cc_true | リンクは正常です |
| cc_false | リンクが異常 |



**例**



```text
ret = rk_pcie_is_alive(rc_ctx.rk_handle);
if (!ret) {
    printf("PCIe link down\n");
    return ret;
}
```

#### 1.1.26 rk_pcie_device_hardware_reset {#1126-rk_pcie_device_hardware_reset}



**記述**

 ハードウェアリセットコントローラー用のカスタムカーネルドライバインターフェイス。デバイスドライバは、PCIE_EP_RESET_CTRL ioctlの動作を実行する必要があります。プロセス中に、PERST#信号がEPをリセットするハードウェアに制御されます。 

**Syntax**(シンタックス)**



```text
int rk_pcie_device_hardware_reset(RK_PCIE_HANDLES handles);
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | デバイスハンドル | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功をリセット |
| ノンゼロ | エラーコードのリセットが失敗またはサポートされていない、エラーコードを参照してください。 |



**例**

 コントローラーをリセットする前に、PCIe のすべてのトランザクションを停止します。 たとえば:

```text
printf("Reset beging...\n");
/* Reset Progress: Stop all transmision */
rc_ctx.recv_ep_exit = 1;
rc_ctx.send_ep_exit = 1;
for (int i = 0; i < THREADS_MAX; i++) {
    pthread_join(rc_ctx.thr_recv_ep[i], NULL);
    pthread_join(rc_ctx.thr_send_ep[i], NULL);
}
usleep(500000);

/* Reset Progress: Destroy task */
ret = rk_pcie_task_destroy(rc_ctx.rk_handle, rc_ctx.task_id);
if (ret != 0) {
    printf("pcie destroy task fail....ret = %d\n", ret);
    return -1;
}
usleep(100000);

/* Reset Progress: Hardware reset */
ret = rk_pcie_device_hardware_reset(rc_ctx.rk_handle);
if (ret != 0) {
    printf("pcie device hardware reset fail....ret = %d\n", ret);
}

/* Reset Progress: Wait for link up */
usleep(1000000);

/* Reset Progress: Deinit device */
ret = rk_pcie_device_deinit(rc_ctx.rk_handle, 1);
if (ret != 0) {
    printf("pcie deinit device fail....ret = %d\n", ret);
    return -1;
}

/* Reset Progress: Rescan PCI */
rk_pcie_rescan_devices();
printf("Reset done\n");

return 0;
```

#### 1.1.27 データ型 {#1127-data-types}

PCIE RC関連のデータ型とデータ構造の定義は、次のようにします。RK_PCIE_HANDLES: デバイスハンドルを定義します。 EBuff_Type: PCIE Buffタイプを定義します。 ETask_Msg_Type: タスクメッセージタイプを定義します。 struct pcie_buff_node: PCIEバフ属性構造を定義します。 struct pcie_dev_bus: PCIデバイスバス情報を定義します。

struct pcie_dev_mode: PCIE EPデバイスモードを定義します。 struct pcie_dev_attr_st: PCIE EPデバイス属性構造を定義します。 struct pcie_task_attr_st: タスク属性構造を定義します。 pcie_task_msg_st: タスクメッセージ構造を定義します。 struct pcie_ep_obj_info_for_user: PCIe基本情報構造を定義します。 struct pcie_err_event_count: エラーイベント構造を定義します。

##### 1.1.27.1 RK_PCIE_HANDLES {#11271-rk_pcie_handles}



**記述**

 デバイスのハンドルを定義します。 

**定義**



```text
typedef void* RK_PCIE_HANDLES;
```

##### 1.1.27.2 EBuff_Type {#11272-ebuff_type}



**記述**

 PCIE Buff の型を定義します。 

**定義**



```text
enum EBuff_Type {
    E_SEND = 0,
    E_RECV,
};
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| E_SEND | バッファの送信 |
| E_RECV | バッファを受け取る。 |

##### 1.1.27.3 ETask_Msg_Type {#11273-etask_msg_type}



**説明**

 PCIEメッセージの種類を定義します。 

**定義**



```text
enum ETask_Msg_Type {
    E_TASK_MSG_NONE = 0,
    E_TASK_MSG_CREATE,
    E_TASK_MSG_DESTROY,
    E_TASK_MSG_USER,
    E_TASK_MSG_MAX,
};
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| E_TASK_MSG_NONE | デフォルト値、重要度なし。 |
| E_TASK_MSG_CREATE | タスク作成。 |
| E_TASK_MSG_DESTROY | タスクの破壊。 |
| E_TASK_MSG_USER | ユーザー定義メッセージ |
| E_TASK_MSG_MAX | 最大のメッセージタイプ。 |

##### 1.1.27.4 PCIeバッファノード {#11274-pcie-buffer-node}



**説明**

 PCIE バッファ属性構造を定義します。 

**定義**



```text
struct pcie_buff_node{
    void *vir_addr;
    size_t phy_addr;
    size_t size;
};
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| vir_addr | バーチャルアドレス |
| phy_addr | 物理的な住所。 |
| サイズ | メモリサイズ。バッファを送信する: ユーザーは、データサイズを設定する必要があります。これは、バッファのメモリサイズを上回らないはずです。 受信バッファ: 他のエンドから送信されたデータのサイズ。 |

##### 1.1.27.5 PCIeデバイスバス {#11275-pcie-device-bus}



**説明**

 PCIデバイス用のバス情報を定義します。 

**定義**



```text
struct pcie_dev_bus {
    int dev_max_num;
    char pci_bus_address[PCI_DEV_MAX][PCI_BUS_MAX_NAME];
};
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| dev_max_num | システムにマッチしたデバイスの数。 |
| pci_bus_address | PCI機器のバスアドレス。 |

##### 1.1.27.6 PCIe EP 装置モード {#11276-pcie-ep-device-mode}



**記述**

 PCIe EPデバイスモードを定義します。 

**定義**



```text
struct pcie_dev_mode {
    unsigned short mode;
    unsigned short submode;
};
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| モード | PCIe EP デバイスの現在のモードは、次の値範囲で: #define RKEP_MODE_BOOTROM 1 #define RKEP_MODE_LOADER 2 #define RKEP_MODE_KERNEL 3 #define RKEP_MODE_FUN0 4 #define RKEP_MODE_ERR 0xffffff //Device 例外は再読み込みを必要とします |
| サブモード | PCIe EP デバイスのモードに対応するステータス、次の値範囲で: #define RKEP_SMODE_INIT 0 #define RKEP_SMODE_LNKRDY 1 #define RKEP_SMODE_LNKUP 2 #define RKEP_SMODE_FWDLRDY 0x10 #define RKEP_SMODE_FWDLDONE 0x11 #define RKEP_SMODE_APPRDY 0x20 #define RKEP_SMODE_APPDEINIT 0x21 #define RKEP_SMODE_ERR 0xffff |

##### 1.1.27.7 pcie_dev_attr_st {#11277-pcie_dev_attr_st}



**記述**

 PCIE EPデバイス属性の構造を定義します。 

**定義**



```text
struct pcie_dev_st {
    int vendor_id;
    int device_id;
    char pci_bus_address[PCI_BUS_MAX_NAME];
    unsigned char using_rc_dma: 1;
    unsigned char rc_dma_chn: 1;
    unsigned char enable_speed: 1;
    unsigned char use_dma_only_in_rc: 1; // Only call DMA to transmit and receive data on the RC side
};
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| vendor_id | EPデバイスのベンダーID。 |
| device_id | EPデバイスのデバイスID。 |
| pci_bus_address | EPデバイスのバスアドレス。 |
| using_rc_dma | RK 相互接続のシナリオでは、このモードは RC-side DMA を使用して伝送速度を増加させるように有効にすることができます。マルチ EP シナリオでこの設定を無効にし、EP DMA を使用することをお勧めします。 |
| rc_dma_chn | RC DMAは2チャンネルをサポートし、0/1値で2チャンネルに対応しています。 |
| enable_speed | 速度統計機能を有効にします。現在のEPデバイスの総伝送速度は、猫/tmp/pcie_debug*を介して確認できます。 |
| use_dma_only_in_rc | のみDMAを呼び出して、RC側にデータを送信して受信します。 |

##### 1.1.27.8 PCIe タスク属性構造 {#11278-pcie-task-attribute-structure}



**記述**

 PCIe タスク属性の構造を定義します。 

**定義**



```text
struct pcie_task_attr_st {
    int wait_timeout_ms;
    unsigned int send_buff_num;
    size_t send_buff_size;
    unsigned int recv_buff_num;
    size_t recv_buff_size;
};
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| wait_timeout_ms | インターフェイスタイムアウト、-1 をブロックモードに設定します。 |
| send_buff_num | PCIE のバッファのポーリングにバッファを送信します。 |
| send_buff_size | 送信バッファのメモリサイズ。 |
| recv_buff_num | PCIE のバッファーが受信するバッファの数。 |
| recv_buff_size | 受信バッファのメモリサイズ。 |

##### 1.1.27.9 pcie_task_msg_st {#11279-pcie_task_msg_st}



**記述**

 PCIE タスク メッセージ構造を定義します。 

**定義**



```text
struct pcie_task_msg_st {
    enum ETask_Msg_Type type;
    int task_id;
    size_t size;
    char lock;
    unsigned char data[TASK_MSG_DATA_SIZE];
};
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| 型 号 | メッセージを入力 |
| task_id | タスクID。 |
| サイズ | メッセージを入力 |
| コインロッカー | スタッフ紹介 |
| データ | 本文です。 |

##### 1.1.27.10 pcie_ep_obj_info_for_user {#112710-pcie_ep_obj_info_for_user}



**記述**

 PCIEの基本情報構造を定義します。 

**定義**



```text
struct pcie_ep_obj_info_for_user {
    unsigned int magic;
    unsigned int rc_cc_version;
    unsigned int ep_cc_version;
    unsigned int func_drv_version;
    unsigned short vid;
    unsigned int did;
    unsigned int sub_vid;
    unsigned int sub_did;
};
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| 魔法の魔法 | チップは開発パッケージの魔法、32ビット幅、デフォルト値は0x524B4550、EPカーネルのドライバーによって割り当てられます |
| rc_cc_version | RCチップ 開発パッケージのバージョン情報、32ビット幅、増分数を繋ぎます。例えば0x1はV1に対応します |
| ep_cc_version | EPチップ 開発パッケージのバージョン情報、32ビット幅、増分数を繋ぎます。例えば0x1はV1に対応します |
| func_drv_version | PCIeドライババージョン情報、32ビット幅、8ビットの冗長性、残りは8ビットごとにバージョン情報を表します。例えば、0x00030100はV3.1.0に対応します |
| 恋物癖 | PCIメーカーID、16ビット幅 |
| 行なった | PCIデバイスID、16ビット幅 |
| sub_vid | サブシステムメーカーID、16ビット幅 |
| sub_did | サブシステム機器ID、16ビット幅 |

##### 1.1.27.11 pcie_err_event_count {#112711-pcie_err_event_count}



**記述**

 PCIe エラーイベントのカウント情報構造を定義します。 

**定義**



```text
struct pcie_err_event_count {
    unsigned char ebuf_overflow;
    unsigned char ebuf_under_run;
    unsigned char decode_error;
    unsigned char running_disparity_error;
    unsigned char skp_os_parity_error;
    unsigned char sync_header_error;
    unsigned char ctl_skp_os_parity_error;
    unsigned char detect_ei_infer;
    unsigned char receiver_error;
    unsigned char rx_recovery_request;
    unsigned char n_fts_timeout;
    unsigned char framing_error;
    unsigned char deskew_error;
    unsigned char bad_tlp;
    unsigned char lrc_error;
    unsigned char bad_dllp;
    unsigned char replay_number_rollover;
    unsigned char replay_timeout;
    unsigned char rx_nak_dllp;
    unsigned char tx_nak_dllp;
    unsigned char retry_tlp;
    unsigned char fc_timeout;
    unsigned char poisoned_tlp;
    unsigned char ecr_error;
    unsigned char unsupported_request;
    unsigned char completer_abort;
    unsigned char completion_timeout;
    /* The location above is hardware information and cannot be changed */
    unsigned char redundant_phase;
};
```



**会員**



| メンバー名 | 略語 | 説明 |
| --- | --- | --- |
| ebuf_overflow | EBUF オーバーフロー | - |
| ebuf_under_run | EBUF アンダーラン | - |
| decode_error | エラーをデコードする | パケットの解読エラー、信号異常 |
| running_disparity_error | 異常エラーの実行 | 8b/10bエンコーディング、Gen2信号異常の分散エラー |
| skp_os_parity_error | SKP OS のパーティーエラー | SKPシーケンスパーリティエラー、Gen3シグナル異常 |
| sync_header_error | SYNC ヘッダーエラー | 同期ヘッダーエラー、信号の問題 |
| ctl_skp_os_parity_error | CTL SKP OS のパーソナリティエラー | 制御されたSKPの順序のparityの間違い、Gen3信号の異常 |
| detect_ei_infer | EI Infer の検出 | 検出された信号の交差話 |
| receiver_error | 受信機の間違い | 受信機の間違い |
| rx_recovery_request | Rx 回復要求 | RX信号は信号の訂正のための回復状態に入るために周辺機器を受け取ります |
| n_fts_timeout | N_FTSのタイムアウト | 周辺機器のn_FTSは標準に合わないため、L0sは異常にL0に戻り、回復状態に入ります。 |
| framing_error | エラーをフラム | フレームの解読の間違い、信号の異常 |
| deskew_error | エラーを取り除きます | 障害物エラー、信号異常 |
| bad_tlp | マネージドTLP | erroneous TLP パケットを受信 |
| lrc_error | LCRC の間違い | CRCエラー、信号異常リンク |
| bad_dllp | ダイバーシティ | 誤ってDLLPのパケット、信号異常 |
| replay_number_rollover | 再生数 ロールオーバー | 積分再送信パケットのオーバーフロー再生バッファ |
| replay_timeout | タイムアウトを再生 | 誤ったパケットの転送時間アウト |
| rx_nak_dllp | Rx ナック DLLP | ダウンストリームからDLLPを受け、アクセスを拒否 |
| tx_nak_dllp | テックス・ナック DLLP | ダウンストリームに送信されたDLLPは拒否されました |
| retry_tlp | エントリー TLP | 再送信されたTLPのパケット数、エラー率を表示できます |
| fc_timeout | FCタイムアウト | フロー制御更新タイムアウト |
| poisoned_tlp | 毒 TLP | 誤ったTLPタイプを報告し、リンクの問題やRAMビットフリップによる可能性があります。 |
| ecr_error | ECRC エラー | 終了CRCエラー、信号異常 |
| unsupported_request | サポートされていないリクエスト | 未サポートリクエスト型 TLP パケットを受信し、周辺アクセスを拒否する可能性があります。 |
| completer_abort | 完全アブソート | デバイスはRCからのリクエストを受けましたが、内部エラーが発生しました。アクセス要求の終了を要求します |
| completion_timeout | 完了タイムアウト | 周辺関連リソースの読み込み時間アウト、TLP のタイムアウト |
| redundant_phase | 冗長フェーズ | ステータス情報が継続的に更新されるかどうかを判断する変数をカウント |

### 1.2 PCIEのWindows EP {#12-pcie-windows-ep}

Windows のドライバーは適用のためのさまざまな ioctl 機能を提供します:

| ioctlの | 機能記述 |
| --- | --- |
| IOCTL_RKEP_DOWNLOAD_FIRMWARE | ファームウェアをEPに転送する |
| IOCTL_RKEP_BOOT_RUN | ファームウェア転送後のEPブートを初期化 |
| IOCTL_RKEP_CREATE_TASK | タスクの作成 |
| IOCTL_RKEP_DESTROY_TASK | リリースタスク |
| IOCTL_RKEP_SEND_BUF | EP にバッファを送信 |
| IOCTL_RKEP_GET_BUF | EP からバッファデータを取得する |
| IOCTL_RKEP_GET_EP_MODE | EP の現在のモードを取得する |
| IOCTL_RKEP_SEND_MSG_TO_EP_BUS | EPにメッセージイベントを送信 |
| IOCTL_RKEP_GET_MSG_FOR_TASK_ID | EPからのメッセージイベントを受け取る |

#### 1.2.1 データ タイプ {#121-data-types}

PCIE RC 関連のデータ型とデータ構造の定義は、次のようにします。RK_PCIE_TASK_ATTR: タスク属性構造を定義します。RK_PCIE_DESTROY_TASK: タスク構造を解放します。

RK_PCIE_IOCTL_STATUS: PCIE ioctl 呼び出しステータス構造を定義します。 RK_PCIE_TASK_MSG: タスク メッセージ構造を定義します。 RK_PCIE_BUFF_NODE: PCIE EP BUF 構造を定義します。 RK_PCIE_DEV_MODE: PCIE EP デバイスモード構造を定義します。 RK_PCIE_TASK_INFO: タスク情報構造を定義します。 RK_PCIE_DOWNLOAD_FIRMWARE: ファームウェアのダウンロード構造を定義します。

##### 1.2.1.1 RK_PCIE_TASK_ATTR {#1211-rk_pcie_task_attr}



**記述**

 PCIE タスク属性の構造を定義します。 

**定義**



```text
typedef struct _RK_PCIE_TASK_ATTR {
    int WaitTimeoutMs;
    int SendBuffNum;
    int SendBuffSize;
    int RecvBuffNum;
    int RecvBuffSize;
}  RK_PCIE_TASK_ATTR, *PRK_PCIE_TASK_ATTR;
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| ウェイトタイムアウトMs | インターフェイスタイムアウトを設定し、ブロックモードをサポートしていません。 |
| 送信バッファナム | バッファポーリングに使われるPCIEの送信バッファの数。 |
| 送信バッファサイズ | 送信バッファのメモリサイズ。 |
| レクフバフナム | PCIE のバッファはバッファポーリングに使われるバッファを受け取ります。 |
| RecvBuffSize(リクブバフサイズ) | 受信バッファのメモリサイズ。 |

##### 1.2.1.2 RK_PCIE_DESTROY_TASK {#1212-rk_pcie_destroy_task}



**記述**

 PCIEタスクを解放するための構造を定義します。 

**定義**



```text
typedef struct _RK_PCIE_DESTROY_TASK {
    int TaskID;
}  RK_PCIE_DESTROY_TASK, *PRK_PCIE_DESTROY_TASK;
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| タスクID | タスク ID を解放する |

##### 1.2.1.3 RK_PCIE_IOCTL_STATUS {#1213-rk_pcie_ioctl_status}



**記述**

 PCIE ioctl 呼び出しステータス構造を定義します。 

**定義**



```text
typedef struct _RK_PCIE_IOCTL_STATUS {
    int Status;
    char Data[0];
} RK_PCIE_IOCTL_STATUS, *PRK_PCIE_IOCTL_STATUS;
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| ステータス | ioctl 呼び出しの戻り値、詳細は enum を参照します。 _RK_PCIE_RET リスト |
| コンテンツ | ioctl で返されるデータ |

##### 1.2.1.4 RK_PCIE_TASK_MSG {#1214-rk_pcie_task_msg}



**記述**

 タスクメッセージ構造を定義します。 

**定義**



```text
typedef struct _RK_PCIE_TASK_MSG {
    int TaskID;
    int Size;
    char Data[TASK_MSG_DATA_SIZE];
} RK_PCIE_TASK_MSG, *PRK_PCIE_TASK_MSG;
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| タスクID | タスク ID |
| サイズ | 送信速度は最大長さ1504バイト |
| コンテンツ | メッセージ内容 |

##### 1.2.1.5 RK_PCIE_BUFF_NODE {#1215-rk_pcie_buff_node}



**記述**

 PCIE EP BUF構造を定義します。 

**定義**



```text
typedef struct _RK_PCIE_BUFF_NODE {
    int Size;
    int TaskID;
    int TimeOut10Ms;
    char Reserved[52];  // 64 = 52 + 4 + 4 + 4
    char Data[0];
} RK_PCIE_BUFF_NODE, *PRK_PCIE_BUFF_NODE;
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| サイズ | データ長 |
| タスクID | タスク ID |
| TimeOut10Msの特長 | インターフェイスタイムアウトを設定し、ブロックモードをサポートしていません。 最小単位は10msです |
| 予約済み | 注文サイズ |
| コンテンツ | コンテンツ |

##### 1.2.1.6 RK_PCIE_DEV_MODE {#1216-rk_pcie_dev_mode}



**記述**

 PCIE EPデバイスモードの構造を定義します。 

**定義**



```text
typedef struct _RK_PCIE_DEV_MODE {
    unsigned short Mode;
    unsigned short SubMode;
} RK_PCIE_DEV_MODE, *PRK_PCIE_DEV_MODE;
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| モード | PCIE EPデバイスの現在のモード、次の可能な値: #define RKEP_MODE_BOOTROM 1 #define RKEP_MODE_LOADER 2 #define RKEP_MODE_KERNEL 3 #define RKEP_MODE_FUN0 4 #define RKEP_MODE_ERR 0xffffffffffff //Device 例外、再読み込みが必要 |
| サブモード | PCIE EP デバイスのモードに対応するステータス、次の値で: #define RKEP_SMODE_INIT 0 #define RKEP_SMODE_LNKRDY 1 #define RKEP_SMODE_LNKUP 2 #define RKEP_SMODE_FWDLRDY 0x10 #define RKEP_SMODE_FWDLDONE 0x11 #define RKEP_SMODE_APPRDY 0x20 #define RKEP_SMODE_APPDEINIT 0x21 #define RKEP_SMODE_ERR 0xffff |

##### 1.2.1.7 RK_PCIE_TASK_INFO {#1217-rk_pcie_task_info}



**記述**

 タスク情報構造を定義します。 

**定義**



```text
typedef struct _RK_PCIE_TASK_INFO {
    int TaskID;
} RK_PCIE_TASK_INFO, *PRK_PCIE_TASK_INFO;
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| タスクID | タスク ID |

##### 1.2.1.8 RK_PCIE_DOWNLOAD_FIRMWARE {#1218-rk_pcie_download_firmware}



**記述**

 ファームウェアのダウンロード構造を定義します。 

**定義**



```text
typedef struct _RK_PCIE_DOWNLOAD_FIRMWARE {
    size_t RemoteLoadAddr;
    size_t Size;
    char Data[0];
} RK_PCIE_DOWNLOAD_FIRMWARE, *PRK_PCIE_DOWNLOAD_FIRMWARE;
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| RemoteLoadAddr リモートロードアダジューラ | EPデバイスメモリアドレス |
| サイズ | ファームウェアの長さ |
| コンテンツ | ファームウェアコンテンツ |

### 1.3 PCIEエンドポイント {#13-pcie-endpoint}

#### 1.3.1 rk_pcie_device_init {#131-rk_pcie_device_init}



**記述**

 PCIeデバイスを初期化 

**Syntax**(シンタックス)**



```text
int rk_pcie_device_init(void)
```



**パラメータ**

 なし 

**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | エラー、エラーコードを参照してください。 |



**例**



```text
typedef struct
{
    pthread_t thr_recv_rc;
    pthread_t thr_send_rc;
    char recv_rc_exit;
    char send_rc_exit;
} ep_context_st;
int main(void)
{
    int ret = 0;
    struct task_context_st task_ctx[PCIE_DMA_TASK_MAX] = {0};
    struct pcie_task_msg_st msg;
    struct task_user_cmd_st *user_cmd;

    ret = rk_pcie_device_init();
    if (ret != 0) {
        printf("pcie init device error....\n");
        return -1;
    }

    while (1) {
        ret = rk_pcie_get_msg_for_bus(&msg, 100);
        if (ret) {
            printf("task_id:%d type:%d size:%ld \n", msg.task_id, msg.type, msg.size);
            switch (msg.type) {
            case E_TASK_MSG_CREATE:
                task_create(&task_ctx[msg.task_id], msg.task_id);
                break;
            case E_TASK_MSG_DESTORY:
                task_destory(&task_ctx[msg.task_id], msg.task_id);
                break;
            case E_TASK_MSG_USER: {
                user_cmd = (struct task_user_cmd_st *)msg.data;
                switch (user_cmd->cmd) {
                case TASK_USER_CMD_INIT_APP:
                    app_create(&task_ctx[msg.task_id], msg.task_id);
                    break;
                case TASK_USER_CMD_DEINIT_APP:
                    app_destory(&task_ctx[msg.task_id], msg.task_id);
                    break;
                }
            }
            break;
            default:
                printf("error msg type!!! \n");
                break;
            }
        }
    }

    rk_pcie_device_deinit();

    return 0;
}
```



**関連トピック**

 rk_pcie_device_deinit

#### 1.3.2 rk_pcie_device_deinit {#132-rk_pcie_device_deinit}



**記述**

 PCIeの脱硝、リリースリソース 

**Syntax**(シンタックス)**



```text
int rk_pcie_device_deinit(void)
```

#### 1.3.3 rk_pcie_task_create {#133-rk_pcie_task_create}



**記述**

 タスクを作成し、メモリとBUFF管理を初期化します。 

**Syntax**(シンタックス)**



```text
int rk_pcie_task_create(int task_id)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| task_id | RCエンドからのメッセージで渡されるタスクID | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | エラーは、エラーコードを参照してください。 |



**例**

 以下は、rk_pcie_device_initの一例です。 

**関連トピック**

 rk_pcie_device_deinit

#### 1.3.4 rk_pcie_task_destroy {#134-rk_pcie_task_destroy}



**記述**

 タスクの初期化、メモリの解放、BUFF管理、その他のリソースの削除 

**Syntax**(シンタックス)**



```text
int rk_pcie_task_destroy(int task_id)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| task_id | タスク ID | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | エラー、エラーコードを参照してください。 |



**例**

 以下は、rk_pcie_device_initの一例です。 

**関連トピック**

 rk_pcie_device_init

#### 1.3.5 rk_pcie_set_ep_info {#135-rk_pcie_set_ep_info}



**記述**

 EPステータス情報を設定します。 

**Syntax**(シンタックス)**



```text
int rk_pcie_set_ep_info(void *status, size_t status_size)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ステータス | void ポインタ、ユーザが定義するステータス構造 | 入力 |
| status_size | ステータス構造のサイズ | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | エラー、エラーコードを参照してください。 |



**例**



```text
struct ep_info_st {
    unsigned int link_status;
    unsigned int temp;
    long long timestamp;
    unsigned char cpu_load;
    unsigned char npu_load;
    unsigned char gpu_load;
};

ep_info_st ep_info;
while(1) {
    ep_info.timestamp = time(NULL);
    rk_pcie_set_ep_info((void *)&ep_info, sizeof(struct ep_info_st));
}
```



**関連トピック**

 rk_pcie_get_ep_info

#### 1.3.6 rk_pcie_get_user_cmd {#136-rk_pcie_get_user_cmd}



**記述**

 ユーザ定義されたコマンド領域の BAR0 の特定の場所にあるメモリポインタを取得します。 

**Syntax**(シンタックス)**



```text
void *rk_pcie_get_user_cmd(void)
```



**パラメータ**

 なし 

**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| NULL 以外 | 通常、カスタムコマンド領域メモリへのポインタ |
| NULL | 失敗 |



**例**



```text
struct user_cmd_st {
    unsigned int max_chn;
    unsigned int width;
    unsigned int height;
    unsigned int codecid;
    unsigned int output_id;
    unsigned int init;
};
ep_ctx.user_cmd = rk_pcie_get_user_cmd();

while(ep_ctx.user_cmd->init != 1) {
    usleep(1000);
}

ep_ctx.video_obj.width = ep_ctx.user_cmd->width;
ep_ctx.video_obj.height = ep_ctx.user_cmd->height;
ep_ctx.video_obj.input_mode = ep_ctx.user_cmd->codecid;
ep_ctx.video_obj.output_mode = ep_ctx.user_cmd->output_id;
ep_ctx.video_obj.max_chn = ep_ctx.user_cmd->max_chn;
ep_ctx.max_chn = ep_ctx.video_obj.max_chn;
```



**関連トピック**

 rk_pcie_get_user_cmd

#### 1.3.7 rk_pcie_get_bar1_user_buffer {#137-rk_pcie_get_bar1_user_buffer}



**記述**

 bar1 の仮想マッピングアドレスを取得します。 

**Syntax**(シンタックス)**



```text
void *rk_pcie_get_bar1_user_buffer(void)
```



**パラメータ**

 なし。 

**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 無効 * | バーチャルアドレス |
| NULL | エラーは、エラーコードを参照してください。 |

#### 1.3.8 rk_pcie_get_bar5_user_buffer {#138-rk_pcie_get_bar5_user_buffer}



**記述**

 bar1 の仮想マッピングアドレスを取得します。 

**Syntax**(シンタックス)**



```text
void *rk_pcie_get_bar5_user_buffer(void)
```



**パラメータ**



なし。 

**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 無効 * | バーチャルアドレス |
| NULL | エラー、エラーコードを参照してください。 |

#### 1.3.9 rk_pcie_set_bar_inbound_cpu_addr {#139-rk_pcie_set_bar_inbound_cpu_addr}



**記述**

 棒インバウンドマッピングを設定します。 

**Syntax**(シンタックス)**



```text
u_int64_t rk_pcie_set_bar_inbound_cpu_addr(u_int32_t atu_index, u_int64_t cpu_address,
u_int32_t size)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| atu_index | ATUインデックス | 入力 |
| cpu_address | マッピングされた CPU アドレス | 入力 |
| サイズ | マッピングサイズ制限 | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| cpu_address | CPUアドレスを返す |

#### 1.3.10 rk_pcie_get_buff {#1310-rk_pcie_get_buff}



**記述**

 利用可能なPCIEバッファを取得します。 

**Syntax**(シンタックス)**



```text
struct pcie_buff_node *rk_pcie_get_buff(int task_id, enum EBuff_Type type)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| task_id | タスク ID | 入力 |
| 型 号 | PCIEの緩衝タイプ | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| NULL 以外 | 利用可能なバフのポインター |
| NULL | 利用可能なバフなし |



**例**



```text
node = rk_pcie_get_buff(ctx->task_id, E_SEND);
if (node) {
    node->size = buffer_size;
    memset(node->vir_addr, index, node->size);
    add_check_info(node->vir_addr + node->size - CHECK_SIZE);
    rk_pcie_send_buff(ctx->task_id, node);
    index++;
} else {
    usleep(1000);
}
```



**関連トピック**

 rk_pcie_send_buff

#### 1.3.11 rk_pcie_send_buff {#1311-rk_pcie_send_buff}



**記述**

 PCIE バッファの送信 

**Syntax**(シンタックス)**



```text
int rk_pcie_send_buff(int task_id, struct pcie_buff_node *pbuff)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| task_id | タスク ID | 入力 |
| パンフ | PCIEバッファポインター | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功に送られる |
| ノンゼロ | エラー、エラーコードを参照してください。 |



**例**

 rk_pcie_get_buff 

**関連トピック**

 rk_pcie_get_buff

#### 1.3.12 rk_pcie_release_buff {#1312-rk_pcie_release_buff}



**記述**

 PCIE バッファを解放します。 

**Syntax**(シンタックス)**



```text
int rk_pcie_release_buff(int task_id, struct pcie_buff_node *pbuff)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| task_id | タスク ID | 入力 |
| パンフ | PCIEのバフ ポインター | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功裏にリリース |
| ノンゼロ | エラー、エラーコードを参照してください。 |



**例**



```text
node = rk_pcie_get_buff(ctx->task_id, E_RECV);
if (node) {
    if (check_info(node->vir_addr + node->size - CHECK_SIZE) == 0) {
        pthread_mutex_lock(&ctx->mutex_stream_speed);
        ctx->stream_speed_index++;
        pthread_mutex_unlock(&ctx->mutex_stream_speed);
        // if (mptr != NULL) {
        //     memcpy(mptr, node->vir_addr, node->size);
        // }
        memset(node->vir_addr + node->size - CHECK_SIZE, 0, CHECK_SIZE);
    } else {
        printf("check data ==================== error \n");
        for (int i = 0; i < CHECK_SIZE; i++) {
            unsigned char *p = node->vir_addr + node->size - CHECK_SIZE;
            printf("%d ", p[i]);
        }
        printf("\ncheck data ===ssss========node->size = %d======== error \n", (int)node-
>size);
    }
    rk_pcie_release_buff(ctx->task_id, node);
} else {
    usleep(1000);
}
```



**関連トピック**

 rk_pcie_release_buff

#### 1.3.13 rk_pcie_get_buff_max_size {#1313-rk_pcie_get_buff_max_size}



**記述**

 バッファの最大サポートサイズを取得します。 

**Syntax**(シンタックス)**



```text
long rk_pcie_get_buff_max_size(int task_id, enum EBuff_Type type)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| task_id | タスク ID | 入力 |
| 型 号 | PCIEの緩衝タイプ | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 に大きいか等しい | バッファサイズ |
| 0未満 | エラーは、エラーコードを参照してください。 |



**例**



```text
long buffer_size = rk_pcie_get_buff_max_size(ctx->task_id, E_SEND);
```



**関連トピック**

 rk_pcie_get_buff_max_size

#### 1.3.14 rk_pcie_get_msg_for_bus {#1314-rk_pcie_get_msg_for_bus}



**記述**

 RC側メッセージ待ち 

**Syntax**(シンタックス)**



```text
int rk_pcie_get_msg_for_bus(struct pcie_task_msg_st *msg, int timeout_ms)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| timeout_ms | タイムアウト期間、-1 ブロックモード (推奨しない、カーネルで無期限に待ちます) の場合は、100ms を使用することをお勧めします。 | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | エラーは、エラーコードを参照してください。 |



**例**

 以下は、rk_pcie_device_initの一例です。 

**関連トピック**

 rk_pcie_device_deinit

#### 1.3.15 rk_pcie_send_msg_to_rc_task {#1315-rk_pcie_send_msg_to_rc_task}



**記述**

 RC側へメッセージを送る 

**Syntax**(シンタックス)**



```text
int rk_pcie_send_msg_to_rc_task(int task_id, void *data, size_t size)
```



**パラメータ**



| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| task_id | タスク ID | 入力 |
| データ | メッセージポインター | 入力 |
| サイズ | メッセージの長さ | 入力 |



**戻り値**



| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | エラーは、エラーコードを参照してください。 |



**例**

 以下は、rk_pcie_device_initの一例です。 

**関連トピック**

 rk_pcie_device_deinit

#### 1.3.16 データ型 {#1316-data-types}

PCIE RC関連のデータ型とデータ構造の定義は、次のようにします。EBuff_Type: PCIeバッファタイプを定義します。 ETask_Msg_Type: タスクメッセージタイプを定義します。 struct pcie_buff_node: PCIeバッファ属性構造を定義します。 struct pcie_task_msg_st: メッセージ属性構造を定義します。

##### 1.3.16.1 EBuff_Type {#13161-ebuff_type}



**記述**

 PCIE Buff の型を定義します。 

**定義**



```text
enum EBuff_Type {
    E_SEND = 0,
    E_RECV,
};
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| E_SEND | バッファを送信します。 |
| E_RECV | バッファを受け取ります。 |

##### 1.3.16.2 ETask_Msg_Type {#13162-etask_msg_type}



**記述**

 タスクメッセージの種類を定義します。 

**定義**



```text
enum ETask_Msg_Type {
    E_TASK_MSG_NONE = 0,
    E_TASK_MSG_CREATE,
    E_TASK_MSG_DESTROY,
    E_TASK_MSG_USER,
    E_TASK_MSG_MAX,
};
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| E_TASK_MSG_NONE | デフォルト値、重要性なし |
| E_TASK_MSG_CREATE | タスクの作成 |
| E_TASK_MSG_DESTROY | 破壊的なタスク |
| E_TASK_MSG_USER | ユーザー定義メッセージ |
| E_TASK_MSG_MAX | 最大のメッセージタイプ |

##### 1.3.16.3 PCIeバッファノード {#13163-pcie-buffer-node}



**記述**

 PCIe バッファ属性構造を定義します。この構造の変更は、RC と EP の両方に変更が必要です。 

**定義**



```text
struct pcie_buff_node {
    void *vir_addr;
    size_t phy_addr;
    size_t size;
};
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| vir_addr | バーチャルアドレス |
| phy_addr | 物理的な住所。 |
| サイズ | メモリサイズ。 バッファを送信する: ユーザーは、データサイズを設定する必要があります。これは、バッファのメモリサイズを上回らないはずです。 受信バッファ: カウンターパーティーで送信されたデータのサイズ。 |

##### 1.3.16.4 pcie_task_msg_st {#13164-pcie_task_msg_st}



**記述**

 メッセージ属性構造を定義します。この構造は、RC と EP の両方で同時に変更する必要があります。 

**定義**



```text
struct pcie_task_msg_st {
    enum ETask_Msg_Type type;
    int task_id;
    size_t size;
    char lock;
    unsigned char data[TASK_MSG_DATA_SIZE];
};
```



**会員**



| メンバー名 | 説明 |
| --- | --- |
| 型 号 | メッセージを入力 |
| task_id | タスクID。 |
| サイズ | メッセージを入力 |
| コインロッカー | スタッフ紹介 |
| データ | 本文です。 |

### 1.4 エラーコード {#14-error-codes}

| エラーコード | マクロ定義 | 説明 |
| --- | --- | --- |
| -1 | RK_PCIE_ERR_BAD | 異常な PCIE リンク |
| -2 | RK_PCIE_ERR_UNKNOWN | システム例外 |
| -3 | RK_PCIE_ERR_NULL_PTR | 数値ポインタエラー |
| -4 | RK_PCIE_ERR_MALLOC | 記憶配分の失敗 |
| -5 | RK_PCIE_ERR_OPEN_FILE | ファイルオープン障害 |
| -6 | RK_PCIE_ERR_VALUE | エラー値 |
| -8 | RK_PCIE_ERR_TIMEOUT | タイムアウトのリターン |
| -10 | RK_PCIE_ERR_UNSUPPORT | サポートされていない機能 |
| -13 | RK_PCIE_ERR_HW_UNSUPPORT | ハードウェア サポートされていない |
| -15 | RK_PCIE_ERR_MMAP | Mmap 障害 |
| -65 | RK_PCIE_ERR_INIT | 初期化失敗 |
| -66 | RK_PCIE_ERR_NOINIT | 初期化されていないシステム |
| -68 | RK_PCIE_ERR_NOMEM | 不十分な記憶 |
| -69 | RK_PCIE_ERR_OUTOF_RANGE | 変数 範囲から |

{% endraw %}
