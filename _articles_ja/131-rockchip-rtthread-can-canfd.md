---
title: 'Rockchip RT スレッド CAN/CANFD 開発者ガイド: HAL、トランスミッション、IOMUX'
description: 'Rockchip RT-Thread CAN/CANFD 開発者ガイド: HAL、トランスミッション、IOMUX — RK-KF-YF-162 V0.1.0'
excerpt: 'Rockchip RT スレッド CAN/CANFD 開発者ガイド: HAL、トランスミッション、IOMUX'
translation_key: 131-rockchip-rtthread-can-canfd
slug: 131-rockchip-rtthread-can-canfd
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- RTスレッド
- CAN
- CANFD
- HAL
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RT スレッド CAN/CANFD 開発者ガイド: HAL、トランスミッション、IOMUX

中国語 RK-KF-YF-162 V0.1.0 の 4–9 のページの完全な翻訳。 ソーススコープ: RK3568 CAN、RK2118、RK3576、RK3506 CANFD、RTスレッド&HAL、一般的なRTスレッドバージョンを指定せずに。 パスは、RK3506-32 を使用します。 プラットホームの参照:ArmSoC、RTスレッドBSP / HAL、トランシーバー、終了、電圧ドメインおよびピンを確認します。 これは、LinuxのSocketCAN構成やユニバーサルボードのサポートの証明ではありません。 中国のソースのみが、スタンドアローンの技術的な数字はありません。 ハードウェア検証やバス送信は4言語で保持されます。

> ソースの問題は保持されます: `can_tx` は、argv[1] を上書きする、can_name を二度書いています。 argc や len をチェックせず、id=0 はランダム ID を残します。 使用する前に、実際のメッセージバッファ、CAN/CANFDフレームの制限とスレッド/デバイスライフサイクルを確認します。 生産や安全評論バスに直接走らないでください。 パラメーターは、`initStrust`、`bsp`、パッチチャンク数を供給するままに綴ります。 PDFソフトラップのみ修理、パッチは直接申請する請求はありません。

[ArmSoM Docs](https://docs.armsom.org/)・[RT-Thread](https://github.com/RT-Thread/rt-thread)

## 1. . CAN および CANFD の設定 {#1-can-and-canfd-configuration}

### 1.1 ハル・カンブド {#11-hal-can-and-canfd}

#### 1.1.1 ドライバー {#111-driver}

ドライバーファイル: `bsp/rockchip/common/hal/lib/hal/src/hal_canfd.c`

#### 1.1.2 共通API {#112-common-apis}

```text
HAL_Status HAL_CANFD_Config(struct CAN_REG *pReg, eCANFD_Bps nbps, eCANFD_Bps dbps);
HAL_Status HAL_CANFD_Init(struct CAN_REG *pReg, struct CANFD_CONFIG *initStrust);
HAL_Status HAL_CANFD_Start(struct CAN_REG *pReg);
HAL_Status HAL_CANFD_Stop(struct CAN_REG *pReg);
HAL_Status HAL_CANFD_SetNBps(struct CAN_REG *pReg, eCANFD_Bps bsp);
HAL_Status HAL_CANFD_SetDBps(struct CAN_REG *pReg, eCANFD_Bps bps);
HAL_Status HAL_CANFD_Transmit(struct CAN_REG *pReg, struct CANFD_MSG *TxMsg);
HAL_Status HAL_CANFD_Receive(struct CAN_REG *pReg, struct CANFD_MSG *RxMsg);
uint32_t HAL_CANFD_GetInterrupt(struct CAN_REG *pReg);
uint32_t HAL_CANFD_GetErrInterruptMaskCombin(eCANFD_IntType type);
```

#### 1.1.3 初期化 {#113-initialisation}

```text
HAL_Status HAL_CANFD_Config(struct CAN_REG *pReg, eCANFD_Bps nbps, eCANFD_Bps dbps);
HAL_Status HAL_CANFD_Init(struct CAN_REG *pReg, struct CANFD_CONFIG *initStrust);
HAL_Status HAL_CANFD_Start(struct CAN_REG *pReg);
```

#### 1.1.4 TXおよびRX {#114-tx-and-rx}

```text
HAL_Status HAL_CANFD_Transmit(struct CAN_REG *pReg, struct CANFD_MSG *TxMsg);
HAL_Status HAL_CANFD_Receive(struct CAN_REG *pReg, struct CANFD_MSG *RxMsg);
```

### 1.2 RT-Thread CAN の設定 {#12-rt-thread-can-configuration}

#### 1.2.1 RTスレッド CAN インターフェイス {#121-rt-thread-can-interface}

```text
int rockchip_canfd_dev_init(void)
```

#### 1.2.2 RTスレッド CAN マクロ {#122-rt-thread-can-macros}

使用例：

```diff
diff --git a/bsp/rockchip/rk3506-32/hal_conf.h b/bsp/rockchip/rk3506-32/hal_conf.h
index ceba993bc0f9..b9add69a24dc 100644
--- a/bsp/rockchip/rk3506-32/hal_conf.h
+++ b/bsp/rockchip/rk3506-32/hal_conf.h
@@ -43,6 +43,10 @@
 #define HAL_CRU_MODULE_ENABLED
 #endif

+#ifdef RT_USING_CAN
+#define HAL_CANFD_MODULE_ENABLED
+#endif
+
```

```diff
diff --git a/bsp/rockchip/rk3506-32/rtconfig.h b/bsp/rockchip/rk3506-32/rtconfig.h
index aaf767598e7d..2ca4bab357bf 100644
--- a/bsp/rockchip/rk3506-32/rtconfig.h
+++ b/bsp/rockchip/rk3506-32/rtconfig.h
@@ -86,6 +89,7 @@
 #define RT_USING_SERIAL
 #define RT_USING_SERIAL_V1
 #define RT_SERIAL_RB_BUFSZ 512
+#define RT_USING_CAN
+#define RT_USING_CAN0
```

#### 1.2.3 RTスレッドは、送信/受信例をすることができます {#123-rt-thread-can-transmitreceive-example}

ソースのデフォルトコードは、`can_sample`のみを提供し、1フレームを送信します。 使用法:

```text
can_sample rk_can0
```

複数のフレームや異なるフレームフォーマットを送信するには、次のソースパッチを使用します。

```diff
diff --git a/bsp/rockchip/common/drivers/drv_canfd.c b/bsp/rockchip/common/drivers/drv_canfd.c
index 3438e2c3990c..38888bcaeac9 100644
--- a/bsp/rockchip/common/drivers/drv_canfd.c
+++ b/bsp/rockchip/common/drivers/drv_canfd.c
@@ -565,6 +565,90 @@ int can_sample(int argc, char *argv[])
     return res;
 }
 MSH_CMD_EXPORT(can_sample, can device sample);
+
+int can_open(int argc, char *argv[])
+{
+    rt_err_t res = 0;
+    rt_thread_t thread;
+    char can_name[RT_NAME_MAX];
+
+    if (argc == 2)
+    {
+        rt_strncpy(can_name, argv[1], RT_NAME_MAX);
+    }
+    else
+    {
+        rt_strncpy(can_name, CAN_DEV_NAME, RT_NAME_MAX);
+    }
+    can_dev = rt_device_find(can_name);
+    if (!can_dev)
+    {
+        rt_kprintf("find %s failed!\n", can_name);
+        return RT_ERROR;
+    }
+
+    rt_sem_init(&rx_sem, "rx_sem", 0, RT_IPC_FLAG_FIFO);
+    res = rt_device_open(can_dev, RT_DEVICE_FLAG_INT_TX | RT_DEVICE_FLAG_INT_RX);
+    RT_ASSERT(res == RT_EOK);
+    rt_device_control(can_dev, RT_CAN_CMD_SET_MODE, (void *)RT_CAN_MODE_NORMAL);
+    thread = rt_thread_create("can_rx", can_rx_thread, RT_NULL, 2048, 25, 10);
+    if (thread != RT_NULL)
+    {
+        rt_thread_startup(thread);
+    }
+    else
+    {
+        rt_kprintf("create can_rx thread failed!\n");
+    }
+    return res;
+}
+MSH_CMD_EXPORT(can_open, can device open);
+
+int can_tx(int argc, char *argv[])
+{
+    struct rt_can_msg msg = {0};
+    char can_name[RT_NAME_MAX];
+    rt_err_t res = 0;
+    rt_size_t  size;
+    int i = 0, j = 0;
+    int ide, rtr, len, cnt, ms;
+    rt_uint32_t id;
+
+    rt_strncpy(can_name, argv[1], RT_NAME_MAX);
+    rt_strncpy(can_name, CAN_DEV_NAME, RT_NAME_MAX);
+    ide = strtol(argv[2], NULL, 10);
+    rtr = strtol(argv[3], NULL, 10);
+    len = strtol(argv[4], NULL, 10);
+    id = strtol(argv[5], NULL, 16);
+    cnt = strtol(argv[6], NULL, 10);
+    ms = strtol(argv[7], NULL, 10);
+
+    for (i = 0; i < cnt; i++) {
+        msg.ide = ide;
+        if (msg.ide)
+            msg.id = (unsigned int)rand() & 0x1fffffff;
+        else
+            msg.id = (unsigned int)rand() & 0x7ff;
+
+        if (id)
+           msg.id = id;
+        msg.rtr = rtr;
+        msg.len = len;
+        for (j = 0; j < msg.len; j++) {
+            msg.data[j] = (unsigned int)rand();
+        }
+        size = rt_device_write(can_dev, 0, &msg, sizeof(msg));
+        if (size == 0)
+        {
+            rt_kprintf("can dev write data failed!\n");
+        }
+        if (ms)
+            rt_thread_mdelay(ms);
+
+    }
+    return res;
+}
+MSH_CMD_EXPORT(can_tx, can device tx);
```

受取人:

```text
can_open rk_can0
```

受取および送信:

```text
can_open rk_can0
can_tx rk_can0 0 0 8 0 10 1 //间隔1ms 连续发10帧 标准帧 数据帧
can_tx rk_can0 1 0 8 0 10 1 //间隔1ms 连续发10帧 扩展帧 数据帧
can_tx rk_can0 0 1 8 0 10 1 //间隔1ms 连续发10帧 标准帧 远程帧
can_tx rk_can0 1 1 8 0 10 1 //间隔1ms 连续发10帧 扩展帧 远程帧
```

#### 1.2.4 RTスレッド CANビットレート {#124-rt-thread-can-bit-rate}

```text
rockchip_canfd0.config.baud_rate = CAN500kBaud;
```

### 1.3 RT-Thread CANFD の設定 {#13-rt-thread-canfd-configuration}

ソースのRT-Threadバージョンでは、CANFDビットレート切り替え用の標準サポートはありません。 対応するため、ソースは、データ相ビットレートを設定するために、直接`hal_canfd.c`を変更します。 その他の設定は CAN の設定に従います。 事例:

```text
HAL_CANFD_Config(pReg, initStrust->bps, CANFD_BPS_2MBAUD);
```

受取人:

```text
can_open rk_can0
```

受取および送信:

```text
can_open rk_can0
can_tx rk_can0 0 0 64 0 10 1 //间隔1ms 连续发10帧 标准帧 数据帧 64byte
can_tx rk_can0 1 0 64 0 10 1 //间隔1ms 连续发10帧 扩展帧 数据帧 64byte
```

### 1.4 RT-Thread CAN/CANFD IOMUX の設定 {#14-rt-thread-cancanfd-iomux-configuration}

使用法例:`iomux.c`に次を加えて下さい:

```diff
diff --git a/bsp/rockchip/rk3506-32/board/evb1/iomux.c b/bsp/rockchip/rk3506-32/board/evb1/iomux.c
index 941e1aaa342a..bd5440082cc1 100644
--- a/bsp/rockchip/rk3506-32/board/evb1/iomux.c
+++ b/bsp/rockchip/rk3506-32/board/evb1/iomux.c
@@ -20,6 +20,22 @@ void rt_hw_iodomain_config(void)
 {
 }

+#ifdef RT_USING_CAN0
+/**
+ * @brief  Config iomux for CAN0
+ */
+void can0_iomux_config(void)
+{
+    HAL_PINCTRL_SetRMIO(GPIO_BANK1,
+                        GPIO_PIN_D2,
+                        RMIO_CAN0_TX);
+
+    HAL_PINCTRL_SetRMIO(GPIO_BANK1,
+                        GPIO_PIN_D3,
+                        RMIO_CAN0_RX);
+}
+#endif
+
 void sai1_iomux_config(void)
 {
     HAL_PINCTRL_SetIOMUX(GPIO_BANK0,
@@ -48,6 +64,10 @@ void rt_hw_iomux_config(void)
     i2c0_iomux_config();
 #endif

+#if defined(RT_USING_CAN0)
+    can0_iomux_config();
+#endif
+
 #if defined(RT_USING_SDIO0)
     emmc_iomux_config();
 #endif
```

{% endraw %}
