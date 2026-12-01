---
title: 'Rockchip RT-Thread CAN/CANFD Guide du développeur : HAL, Transmission et IOMUX'
description: 'Rockchip RT-Thread CAN/CANFD Guide du développeur : HAL, Transmission et IOMUX — RK-KF-YF-162 V0.1.0'
excerpt: 'Rockchip RT-Thread CAN/CANFD Guide du développeur : HAL, Transmission et IOMUX'
translation_key: 131-rockchip-rtthread-can-canfd
slug: 131-rockchip-rtthread-can-canfd
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- Filetage RT
- CAN
- CANFD
- HAL
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RT-Thread CAN/CANFD Guide du développeur : HAL, Transmission et IOMUX

Traduction complète de chinois RK-KF-YF-162 V0.1.0, pages 4 à 9. Portée de la source: RK3568 CAN; RK2118, RK3576 et RK3506 CANDD; RT-Thread & HAL, sans une version RT-Thread commune spécifiée. Exemple de chemins utilise RK3506-32. Référence de la plate-forme: vérifier le ArmSoM SoC, RT-Thread BSP/HAL, transceiver, terminaison, domaine de tension et pins. Ce n'est pas Linux SocketCAN configuration ou preuve de support universel de carte. Seule une source chinoise existe, sans chiffres techniques autonomes. Tout code d'exemple est conservé en quatre langues; aucune validation matérielle ou transmission de bus n'a été effectuée.

> Questions de source retenues : `can_tx` écrit can_name deux fois, écraser argv[1]; il ne vérifie pas argg ou len, et id=0 laisse un identifiant aléatoire. Avant utilisation, vérifier le tampon de message réel, les limites de cadre CAN/CANFD et le cycle de vie des fils/appareils. Ne pas fonctionner directement sur les autobus de production ou de sécurité critiques. Orthographes des paramètres `initStrust`, `bsp` et les comptes de morceaux de patch restent tels qu'ils sont fournis. Seuls les emballages souples PDF sont réparés; les patchs ne sont pas censés s'appliquer directement.

[ArmSoM Docs](https://docs.armsom.org/) · [RT-Thread](https://github.com/RT-Thread/rt-thread)

## 1. Configuration CAN et CANDD {#1-can-and-canfd-configuration}

### 1.1 HAL CAN et CANDD {#11-hal-can-and-canfd}

#### 1.1.1 pilote {#111-driver}

Fichier pilote : `bsp/rockchip/common/hal/lib/hal/src/hal_canfd.c`

#### 1.1.2 API courantes {#112-common-apis}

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

#### 1.1.3 Initialisation {#113-initialisation}

```text
HAL_Status HAL_CANFD_Config(struct CAN_REG *pReg, eCANFD_Bps nbps, eCANFD_Bps dbps);
HAL_Status HAL_CANFD_Init(struct CAN_REG *pReg, struct CANFD_CONFIG *initStrust);
HAL_Status HAL_CANFD_Start(struct CAN_REG *pReg);
```

#### 1.1.4 TX et RX {#114-tx-and-rx}

```text
HAL_Status HAL_CANFD_Transmit(struct CAN_REG *pReg, struct CANFD_MSG *TxMsg);
HAL_Status HAL_CANFD_Receive(struct CAN_REG *pReg, struct CANFD_MSG *RxMsg);
```

### 1.2 Configuration du fil de frappe RT {#12-rt-thread-can-configuration}

#### 1.2.1 Interface RT-Thread CAN {#121-rt-thread-can-interface}

```text
int rockchip_canfd_dev_init(void)
```

#### 1.2.2 Fil de la RT macros CAN {#122-rt-thread-can-macros}

Exemple d'utilisation :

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

#### 1.2.3 RT-Thread CAN exemple de transmission/réception {#123-rt-thread-can-transmitreceive-example}

Le code par défaut dans la source ne fournit que `can_sample`, qui envoie un cadre. Utilisation :

```text
can_sample rk_can0
```

Pour envoyer plusieurs images ou différents formats de trame, utilisez le correctif source suivant :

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

Recevez :

```text
can_open rk_can0
```

Recevez et transmettez:

```text
can_open rk_can0
can_tx rk_can0 0 0 8 0 10 1 //间隔1ms 连续发10帧 标准帧 数据帧
can_tx rk_can0 1 0 8 0 10 1 //间隔1ms 连续发10帧 扩展帧 数据帧
can_tx rk_can0 0 1 8 0 10 1 //间隔1ms 连续发10帧 标准帧 远程帧
can_tx rk_can0 1 1 8 0 10 1 //间隔1ms 连续发10帧 扩展帧 远程帧
```

#### 1.2.4 Taux de débit binaire du fil de fer {#124-rt-thread-can-bit-rate}

```text
rockchip_canfd0.config.baud_rate = CAN500kBaud;
```

### 1.3 Configuration de la FNQ RT-Thread {#13-rt-thread-canfd-configuration}

Dans la version RT-Thread de la source, il n'y a pas de support standard pour le changement de débit BIT CANDD. Pour le supporter, la source modifie directement `hal_canfd.c` pour définir le débit binaire de la phase de données. Les autres paramètres suivent la configuration de CAN. Exemple :

```text
HAL_CANFD_Config(pReg, initStrust->bps, CANFD_BPS_2MBAUD);
```

Recevez :

```text
can_open rk_can0
```

Recevez et transmettez:

```text
can_open rk_can0
can_tx rk_can0 0 0 64 0 10 1 //间隔1ms 连续发10帧 标准帧 数据帧 64byte
can_tx rk_can0 1 0 64 0 10 1 //间隔1ms 连续发10帧 扩展帧 数据帧 64byte
```

### 1.4 Configuration RT-Thread CAN/CANFD IOMUX {#14-rt-thread-cancanfd-iomux-configuration}

Exemple d'utilisation : ajouter ce qui suit à `iomux.c` :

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
