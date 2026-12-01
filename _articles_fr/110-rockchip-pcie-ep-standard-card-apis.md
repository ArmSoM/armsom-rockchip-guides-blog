---
title: 'Référence de l''API de carte standard de PCIe de Rockchip: Linux RC, Windows ioctl et EP'
description: 'Référence complète de l''API de carte standard de PCIe de Rockchip: Linux RC, Windows ioctl et EP — V3.3.0.'
excerpt: 'Référence complète de l''API de carte standard de PCIe de Rockchip: Linux RC, Windows ioctl et EP — V3.3.0.'
translation_key: 110-rockchip-pcie-ep-standard-card-apis
slug: 110-rockchip-pcie-ep-standard-card-apis
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- PCIe
- API
- DMA
- Connexion de puces
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Référence de l'API de carte standard de PCIe de Rockchip: Linux RC, Windows ioctl et EP

Source V3.3.0, 57 pages dans chaque langue. Les API, syntaxe, paramètres, valeurs de retour, structures et exemples sont conservés. Il s'agit d'une référence de plate-forme : vérifier les capacités actuelles d'EP/RC ArmSoM PCIe, la version SDK chips_connect, le noyau et le pilote ABI. Ces API ne sont pas une garantie de la prise en charge éprouvée par ArmSoM ; aucune réinitialisation, aucun téléchargement de micrologiciel ou opération DMA n'ont été effectués. Aucun chiffre technique indépendant n'est disponible dans la source; les tableaux peuvent être modifiés.

> Les écarts de source retenus : les getters bar5 sont décrits comme bar1 ; rk_pcie_task_destroy renvoie à rk_pcie_ap_init ; prérequis rk_pcie_dev_init diffère de rk_pcie_device_init ; le titre de Windows dit EP tout en listant RC ioctl. Vérifiez ces derniers avec le SDK correspondant plutôt que de deviner les changements d'API.

> L'orthographe de l'API diffère selon les sources : les pages chinoises 30 et 56 utilisent `E_TASK_MSG_DESTORY`, tandis que l'anglais utilise `E_TASK_MSG_DESTROY`. Chaque orthographe source est conservée (russe et allemand suivre l'anglais); utilisez l'en-tête SDK correspondant lors de la compilation. Les appels `pthread_mutex_unlock` répétés et la branche d'exemple `if (ret)` sont également conservés sans validation d'exécution.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

## 1. Référence API de connexion de puces {#1-chips-connect-api-reference}

### 1.1 Complexe racine Linux PCIe {#11-pcie-linux-root-complex}

#### 1.1.1 rk_pcie_get_pci_bus_addresses {#111-rk_pcie_get_pci_bus_addresses}



**Description**

 Récupérer toutes les adresses de bus PCI correspondantes dans le système. 

**Syntaxe**



```text
int rk_pcie_get_pci_bus_addresses(int vendor_id, int device_id, struct pcie_dev_bus
*pci_bus)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| vendor_id | Identificateur du fournisseur PCIe | Entrée |
| device_id | Identificateur de produit PCIe | Entrée |
| pci_bus | PCI périphérique bus adresse structure | Sortie |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Échec, veuillez consulter les codes d'erreur. |



**Exemple**

 Veuillez vous référer à l'exemple dans rk_pcie_device_init. 

** Sujets connexes**

 rk_pcie_get_pci_bus_addresses

#### 1.1.2 rk_pcie_device_init {#112-rk_pcie_device_init}



**Description**

 Initialiser l'appareil PCIe.



**Syntaxe**



```text
RK_PCIE_HANDLES rk_pcie_device_init(struct pcie_dev_attr_st *dev)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| dev | Structure de configuration du périphérique PCIe | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| Non-NUL | Succès |
| NULL | Défaut |



**Exemple**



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



** Sujets connexes**

 rk_pcie_device_deinit

#### 1.1.3 rk_pcie_device_deinit {#113-rk_pcie_device_deinit}



**Description**

 Désinitialisez l'appareil PCIe et relâchez les ressources. 

**Syntaxe**



```text
int rk_pcie_device_deinit(RK_PCIE_HANDLES handles, int en_remove)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |
| en_remove | Relâcher les ressources et enlever l'appareil | Entrée |



**Valeur de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Normal |
| Non zéro | Exception, veuillez consulter les codes d'erreur |



**Exemple**

 Veuillez vous référer à l'exemple dans rk_pcie_device_init. 

** Sujets connexes**

 rk_pcie_device_init

#### 1.1.4 rk_pcie_task_create {#114-rk_pcie_task_create}



**Description**

 Créez une tâche basée sur les attributs, répartissez la mémoire correspondante et gérez les BUFFs. Cette interface bloquera et attendra que le périphérique EP appelle l'interface de création des tâches. 

**Syntaxe**



```text
int rk_pcie_task_create(RK_PCIE_HANDLES handles, struct pcie_task_attr_st *task)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |
| tâche | Structure de configuration des tâches PCIe | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| Supérieur à 0 | Normal, task_id |
| Moins de 0 | Exception, veuillez consulter les codes d'erreur |



**Exemple**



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



** Sujets connexes**

 rk_pcie_task_destroy 

**Note**

 Cette interface dépend de rk_pcie_dev_init , et rk_pcie_dev_init doit être appelé d'abord pour initialiser l'appareil avant l'initialisation des tâches.

#### 1.1.5 rk_pcie_task_destroy {#115-rk_pcie_task_destroy}



**Description**

 Déinitialisez la tâche, en libérant la mémoire et les ressources de gestion BUFF associées à la tâche. 

**Syntaxe**



```text
int rk_pcie_task_destroy(RK_PCIE_HANDLES handles, int task_id)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |
| task_id | ID de la tâche | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Normal |
| Non zéro | Échec, veuillez consulter les codes d'erreur. |



**Exemple**

 Veuillez vous référer à l'exemple dans rk_pcie_ap_init. 

** Sujets connexes**

 rk_pcie_ap_init

#### 1.1.6 rk_pcie_boot_init {#116-rk_pcie_boot_init}



**Description**

 Initialise le PCIE BOOT. 

**Syntaxe**



```text
int rk_pcie_boot_init(RK_PCIE_HANDLES handles)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Normal |
| Non zéro | Erreur, voir Codes d'erreur. |



**Exemple**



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



** Sujets connexes**

 rk_pcie_boot_deinit 

**Note**

 Cette interface dépend de rk_pcie_dev_init , vous devez appeler rk_pcie_dev_init pour initialiser l'appareil avant de procéder à l'initialisation du démarrage.

#### 1.1.7 rk_pcie_boot_deinit {#117-rk_pcie_boot_deinit}



**Description**

 Déinitialise le PCIe BOOT. 

**Syntaxe**



```text
int rk_pcie_boot_deinit(RK_PCIE_HANDLES handles)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Normal |
| Non zéro | Échec, veuillez consulter les codes d'erreur. |



**Exemple**

 rk_pcie_boot_init 

** Sujets connexes**

 rk_pcie_boot_init

#### 1.1.8 rk_pcie_boot_download_firmware {#118-rk_pcie_boot_download_firmware}



**Description**

 Téléchargez le firmware PCIE BOOT. 

**Syntaxe**



```text
int rk_pcie_boot_download_firmware(RK_PCIE_HANDLES handles, unsigned char *firmware, size_t
firmware_size, unsigned long remote_load_addr)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |
| firmware | Données firmware | Entrée |
| firmware_size | Taille du micrologiciel | Entrée |
| remote_load_addr | Adresse de chargement du firmware à distance | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Normal |
| Non zéro | Échec, veuillez consulter les codes d'erreur. |



**Exemple**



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



** Sujets connexes**

 rk_ep_download_firmware

#### 1.1.9 rk_pcie_boot_run {#119-rk_pcie_boot_run}



**Description**

 Démarrez le micrologiciel PCIe BOOT. 

**Syntaxe**



```text
int rk_pcie_boot_run(RK_PCIE_HANDLES handles)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Normal |
| Non zéro | Échec, veuillez consulter les codes d'erreur. |



**Exemple**

 rk_pcie_boot_init 

** Sujets connexes**

 rk_pcie_boot_run

#### 1.1.10 rk_pcie_get_ep_info {#1110-rk_pcie_get_ep_info}



**Description**

 Récupérer les informations sur le statut EP, avec un support maximum de 96KB. 

**Syntaxe**



```text
int rk_pcie_get_ep_info(RK_PCIE_HANDLES handles, void *status, size_t status_size)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |
| État | pointeur de vide, structure d'état définie par l'utilisateur | Sortie |
| status_size | Taille de la structure de l'état | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Normal |
| Non zéro | Échec, veuillez consulter les codes d'erreur. |



**Exemple**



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



** Sujets connexes**

 rk_pcie_get_ep_info

#### 1.1.11 rk_pcie_get_user_cmd {#1111-rk_pcie_get_user_cmd}



**Description**

 Obtenez un pointeur mémoire à un emplacement spécifique de BAR0 pour les zones de commande définies par l'utilisateur. Supporte jusqu'à 256KB. 

**Syntaxe**



```text
void *rk_pcie_get_user_cmd(RK_PCIE_HANDLES handles)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |



**Valeur de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| Non-NUL | Normal, pointeur vers une zone de commande personnalisée |
| NULL | Erreur |



**Exemple**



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



** Sujets connexes**

 rk_pcie_get_user_cmd

#### 1.1.12 rk_pcie_get_buff {#1112-rk_pcie_get_buff}



**Description**

 Obtenir un tampon PCIe disponible. 

**Syntaxe**



```text
struct pcie_buff_node *rk_pcie_get_buff(RK_PCIE_HANDLES handles, int task_id, enum
EBuff_Type type)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |
| task_id | ID de la tâche | Entrée |
| type | Type de picotement PCIe | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| Non-NUL | Pointeur vers le Buff disponible |
| NULL | Pas de pointeur de Buff disponible |



**Exemple**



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



** Sujets connexes**

 rk_pcie_release_buff

#### 1.1.13 rk_pcie_send_buff {#1113-rk_pcie_send_buff}



**Description**

 Envoie le tampon PCIE, et bloque jusqu'à ce que le transfert DMA soit terminé. 

**Syntaxe**



```text
int rk_pcie_send_buff(RK_PCIE_HANDLES handles, int task_id, struct pcie_buff_node *pbuff)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |
| task_id | ID de la tâche | Entrée |
| Pibuff | Pointeur de tampons PCIE | Entrée |



**Valeur de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Envoyer avec succès, indiquant que les données ont été transférées par l'intermédiaire du DMA. |
| Non zéro | Échec, veuillez consulter les codes d'erreur. |



**Exemple**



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



** Sujets connexes**

 rk_pcie_send_buff

#### 1.1.14 rk_pcie_get_bar1_user_buffer {#1114-rk_pcie_get_bar1_user_buffer}



**Description**

 Obtenir l'adresse de cartographie virtuelle de la barre1. 

**Syntaxe**



```text
void *rk_pcie_get_bar1_user_buffer(RK_PCIE_HANDLES handles)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée de tous les appareils correspondants | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| vide * | Adresse virtuelle |
| NULL | Erreur, voir Codes d'erreur. |

#### 1.1.15 rk_pcie_get_bar5_user_buffer {#1115-rk_pcie_get_bar5_user_buffer}



**Description**

 Obtient l'adresse de cartographie virtuelle de la barre1. 

**Syntaxe**



```text
void *rk_pcie_get_bar5_user_buffer(RK_PCIE_HANDLES handles)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée de tous les appareils correspondants | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| vide * | Adresse virtuelle |
| NULL | Erreur, voir Codes d'erreur. |

#### 1.1.16 rk_pcie_set_bar_inbound_cpu_addr {#1116-rk_pcie_set_bar_inbound_cpu_addr}



**Description**

 Réglez la carte d'arrivée de BAR. 

**Syntaxe**



```text
u_int64_t rk_pcie_set_bar_inbound_cpu_addr(RK_PCIE_HANDLES handles, u_int32_t atu_index,
u_int64_t cpu_address, u_int32_t size)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée de tous les appareils correspondants | Entrée |
| atu_index | Indice ATU | Entrée |
| cpu_address | Adresse du processeur cartographié | Entrée |
| taille | Limite de taille de la cartographie | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| cpu_address | Retourne l'adresse du processeur |

#### 1.1.17 rk_pcie_release_buff {#1117-rk_pcie_release_buff}



**Description**

 Libérez le tampon PCIE. 

**Syntaxe**



```text
int rk_pcie_release_buff(RK_PCIE_HANDLES handles, int task_id, struct pcie_buff_node *pbuff)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée pour tous les appareils correspondants | Entrée |
| task_id | ID de la tâche | Entrée |
| Pibuff | Pointeur vers le tampon PCIE | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Débloqué avec succès |
| Non zéro | Erreur, voir Codes d'erreur. |



**Exemple**

 rk_pcie_get_buff 

** Sujets connexes**

 rk_pcie_release_buff

#### 1.1.18 rk_pcie_get_buff_max_size {#1118-rk_pcie_get_buff_max_size}



**Description**

 Obtenir la taille maximale supportée par le tampon. 

**Syntaxe**



```text
long rk_pcie_get_buff_max_size(RK_PCIE_HANDLES handles, int task_id, enum EBuff_Type type)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée de tous les appareils correspondants | Entrée |
| task_id | ID de la tâche | Entrée |
| type | Type de tampon PCIE | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| Supérieur ou égal à 0 | Taille du tampon |
| Moins de 0 | Erreur, voir Codes d'erreur |



**Exemple**



```text
long buffer_size = rk_pcie_get_buff_max_size(ctx->rk_handle, ctx->task_id, E_SEND);
```



** Sujets connexes**

 rk_pcie_get_buff_max_size

#### 1.1.19 rk_pcie_get_ep_mode {#1119-rk_pcie_get_ep_mode}



**Description**

 Récupérer le mode d'exploitation actuel du périphérique EP, supportant l'acquisition de statut de chargeur, noyau, application et autres modes. Les informations sur le mode peuvent être obtenues en rk_pcie_rc.h 

**Syntaxe**



```text
int rk_pcie_get_ep_mode(RK_PCIE_HANDLES handles, struct pcie_dev_mode *devmode)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |
| devmode | Structure du mode périphérique | Sortie |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Erreur, veuillez consulter les codes d'erreur |



**Exemple**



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



** Sujets connexes**

 rk_pcie_get_ep_mode

#### 1.1.20 Réscannage des dispositifs PCI {#1120-rescanning-pci-devices}



**Description**

 Systèmes de réscannage Les périphériques PCI sont nécessaires pour les périphériques EP pour récupérer après un redémarrage anormal en supprimant puis en rescannant les périphériques. 

**Syntaxe**



```text
void rk_pcie_rescan_devices(void)
```



**Paramètres**



Aucun 

**Valeur de retour**

 Aucun 

**Exemple**

 Aucun 

** Sujets connexes**

 rk_pcie_rescan_devices

#### 1.1.21 rk_pcie_send_msg_to_ep_bus {#1121-rk_pcie_send_msg_to_ep_bus}



**Description**

 Envoyez un message au côté EP, avec un maximum de 1504Bytes par message. 

**Syntaxe**



```text
int rk_pcie_send_msg_to_ep_bus(RK_PCIE_HANDLES handles, int task_id, void *data, size_t
size)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |
| task_id | ID de la tâche | Entrée |
| données | Pointeur du message | Entrée |
| taille | Longueur du message | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Erreur, veuillez consulter les codes d'erreur |



**Exemple**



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



** Sujets connexes**

 rk_pcie_send_msg_to_ep_bus

#### 1.1.22 rk_pcie_get_msg_for_task_id {#1122-rk_pcie_get_msg_for_task_id}



**Description**

 Récupérer les messages EP via l'ID de la tâche 

**Syntaxe**



```text
int rk_pcie_get_msg_for_task_id(RK_PCIE_HANDLES handles, struct pcie_task_msg_st *msg, int
task_id, int timeout_ms)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |
| message | Pointeur vers la structure des messages | Sortie |
| task_id | ID de la tâche | Entrée |
| timeout_ms | Délai en millisecondes, -1 pour le mode de blocage (non recommandé, attendra indéfiniment dans le noyau), 100ms recommandé | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Erreur, veuillez consulter les codes d'erreur |



**Exemple**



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



** Sujets connexes**

 rk_pcie_get_msg_for_task_id

#### 1.1.23 rk_pcie_get_ep_obj_info {#1123-rk_pcie_get_ep_obj_info}



**Description**

 Récupérer les informations de base du dispositif EP 

**Syntaxe**



```text
int rk_pcie_get_ep_obj_info(RK_PCIE_HANDLES handles, struct pcie_ep_obj_info_for_user *info)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |
| Informations | Buffer pour les informations de base | Sortie |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Erreur, voir Codes d'erreur |



**Exemple**



```text
struct pcie_ep_obj_info_for_user info;
ret = rk_pcie_get_msg_for_task_id(rc_ctx.rk_handle, &info);
if (ret == RK_PCIE_OK) {
    return ret;
}
```

#### 1.1.24 rk_pcie_get_ep_err_event_count {#1124-rk_pcie_get_ep_err_event_count}



**Description**

 Obtenez le compte d'erreur PCIe EP. 

**Syntaxe**



```text
int rk_pcie_get_ep_err_event_count(RK_PCIE_HANDLES handles, struct pcie_err_event_count
*info)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |
| Informations | Nombre d'événements d'erreur PCIe | Sortie |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Défaut, se référer aux codes d'erreur |



**Exemple**



```text
struct pcie_err_event_count info;
ret = rk_pcie_get_ep_err_event_count(rc_ctx.rk_handle, &info);
if (ret == RK_PCIE_OK) {
    return ret;
}
```

#### 1.1.25 rk_pcie_is_alive {#1125-rk_pcie_is_alive}



**Description**

 Vérifiez si le lien PCIe est normal. 

**Syntaxe**



```text
int rk_pcie_is_alive(RK_PCIE_HANDLES handles);
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| cc_true | Lien normal |
| cc_false | Le lien est anormal |



**Exemple**



```text
ret = rk_pcie_is_alive(rc_ctx.rk_handle);
if (!ret) {
    printf("PCIe link down\n");
    return ret;
}
```

#### 1.1.26 rk_pcie_device_hardware_reset {#1126-rk_pcie_device_hardware_reset}



**Description**

 Interface de pilote de noyau personnalisée pour le contrôleur de réinitialisation matérielle. Le pilote de périphérique doit implémenter l'opération ioctl PCIE_EP_RESET_CTRL. Pendant le processus, le signal PERST# sera contrôlé pour réinitialiser matériellement l'EP. 

**Syntaxe**



```text
int rk_pcie_device_hardware_reset(RK_PCIE_HANDLES handles);
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| poignées | Poignée du périphérique | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Réinitialiser le succès |
| Non zéro | Réinitialiser a échoué ou n'a pas été pris en charge, se référer aux codes d'erreur |



**Exemple**

 Avant de réinitialiser le contrôleur, arrêtez toutes les transactions PCIe. Par exemple:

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

#### 1.1.27 Types de données {#1127-data-types}

Les types de données et les définitions de la structure des données liés à PCIE RC sont les suivants : RK_PCIE_HANDLES : Définit la poignée du périphérique. EBuff_Type : Définit le type de PcIE Buff. ETask_Msg_Type : Définit le type de message de tâche. struct pcie_buff_node : Définit la structure de l'attribut PcIE buff. struct pcie_dev_bus : Définit l'information du bus du périphérique PCI.

struct pcie_dev_mode: Définit le mode périphérique PCIE EP. struct pcie_dev_attr_st: Définit la structure d'attribut du périphérique PCIE EP. struct pcie_task_attr_st: Définit la structure de l'attribut Tâche. struct pcie_task_msg_st: Définit la structure du message Tâche. struct pcie_ep_obj_info_for_user: Définit la structure de l'information de base PCIe. struct pcie_err_event_count: Définit la structure de l'information d'événement d'erreur PCIe.

##### 1.1.27.1 RK_PCIE_HANDLES {#11271-rk_pcie_handles}



**Description**

 Définit la poignée de l'appareil. 

**Définition**



```text
typedef void* RK_PCIE_HANDLES;
```

##### 1.1.27.2 EBuff_Type {#11272-ebuff_type}



**Description**

 Définit les types de PCIE Buff. 

**Définition**



```text
enum EBuff_Type {
    E_SEND = 0,
    E_RECV,
};
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| E_SEND | Envoi du tampon. |
| E_RECV | - Je reçois un tampon. |

##### 1.1.27.3 ETask_Msg_Type {#11273-etask_msg_type}



**Explication**

 Définit les types de messages PCIE. 

**Définition**



```text
enum ETask_Msg_Type {
    E_TASK_MSG_NONE = 0,
    E_TASK_MSG_CREATE,
    E_TASK_MSG_DESTROY,
    E_TASK_MSG_USER,
    E_TASK_MSG_MAX,
};
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| E_TASK_MSG_NONE | Valeur par défaut, aucune signification. |
| E_TASK_MSG_CREATE | Création de tâches. |
| E_TASK_MSG_DESTROY | Détruire les tâches. |
| E_TASK_MSG_USER | Message défini par l'utilisateur. |
| E_TASK_MSG_MAX | Type de message maximum. |

##### 1.1.27.4 Noeud tampon PCIe {#11274-pcie-buffer-node}



**Explication**

 Définit la structure de l'attribut tampon PCIE. 

**Définition**



```text
struct pcie_buff_node{
    void *vir_addr;
    size_t phy_addr;
    size_t size;
};
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| vir_addr | Adresse virtuelle. |
| phy_addr | Adresse physique. |
| taille | Taille de la mémoire. Envoi du tampon : Les utilisateurs doivent configurer la taille des données, qui ne doit pas dépasser la taille totale de la mémoire du tampon. tampon de réception : La taille des données envoyées par l'autre extrémité. |

##### 1.1.27.5 Bus PCIe de périphérique {#11275-pcie-device-bus}



**Explication**

 Définit les informations de bus pour les appareils PCI. 

**Définition**



```text
struct pcie_dev_bus {
    int dev_max_num;
    char pci_bus_address[PCI_DEV_MAX][PCI_BUS_MAX_NAME];
};
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| dev_max_num | Le nombre de dispositifs assortis par le système. |
| pci_bus_address | L'adresse du bus des appareils PCI. |

##### 1.1.27.6 Mode de périphérique PCIe EP {#11276-pcie-ep-device-mode}



**Description**

 Définit le mode de périphérique PCIe EP. 

**Définition**



```text
struct pcie_dev_mode {
    unsigned short mode;
    unsigned short submode;
};
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| mode | Mode actuel du périphérique PCIe EP, avec les plages de valeurs suivantes : #define RKEP_MODE_BOOTROM 1 #define RKEP_MODE_LOADER 2 #define RKEP_MODE_KERNEL 3 #define RKEP_MODE_FUN0 4 #define RKEP_MODE_ERR 0xffff //Dispositif exception nécessite un rechargement |
| sous-mode | État correspondant au mode du périphérique PCIe EP, avec les gammes de valeurs suivantes : #define RKEP_SMODE_INIT 0 #define RKEP_SMODE_LNKRDY 1 #define RKEP_SMODE_LNKUP 2 #define RKEP_SMODE_FWDLRDY 0x10 #define RKEP_SMODE_FWDLDONE 0x11 #define RKEP_SMODE_APPRDY 0x20 #define RKEP_SMODE_APPDEINIT 0x21 #define RKEP_SMODE_ERR 0xffff |

##### 1.1.27.7 pcie_dev_attr_st {#11277-pcie_dev_attr_st}



**Description**

 Définit la structure des attributs de périphériques PCIE EP. 

**Définition**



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



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| vendor_id | ID du fournisseur de l'appareil EP. |
| device_id | ID du périphérique EP. |
| pci_bus_address | Adresse du bus de l'appareil EP. |
| using_rc_dma | Dans le scénario d'interconnexion RK, ce mode peut être activé pour utiliser le DMA côté RC pour augmenter le taux de transmission. Il est recommandé de désactiver cette configuration dans des scénarios multi-EP et d'utiliser le DMA EP. |
| rc_dma_chn | RC DMA prend en charge 2 canaux, avec des valeurs 0/1. |
| enable_speed | Activer la fonction de statistiques de vitesse. Le débit total de transmission du périphérique EP actuel peut être visualisé via cat /tmp/pcie_debug*. |
| use_dma_only_in_rc | Appelez uniquement DMA pour transmettre et recevoir les données du côté RC. |

##### 1.1.27.8 Structure des attributs de tâches PCIe {#11278-pcie-task-attribute-structure}



**Description**

 Définit la structure pour les attributs PCIe Task. 

**Définition**



```text
struct pcie_task_attr_st {
    int wait_timeout_ms;
    unsigned int send_buff_num;
    size_t send_buff_size;
    unsigned int recv_buff_num;
    size_t recv_buff_size;
};
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| wait_timeout_ms | Définit le délai d'interface, -1 pour le mode de blocage. |
| send_buff_num | Nombre de tampons envoyés par PCIE pour le sondage. |
| send_buff_size | Taille de mémoire du tampon d'envoi. |
| recv_buff_num | Nombre de tampons de PCIE pour le vote tampon. |
| recv_buff_size | Taille de mémoire du tampon de réception. |

##### 1.1.27.9 pcie_task_msg_st {#11279-pcie_task_msg_st}



**Description**

 Définit la structure des messages de tâches de PCIE. 

**Définition**



```text
struct pcie_task_msg_st {
    enum ETask_Msg_Type type;
    int task_id;
    size_t size;
    char lock;
    unsigned char data[TASK_MSG_DATA_SIZE];
};
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| type | Type de message. |
| task_id | Identification de la tâche. |
| taille | Longueur du message. |
| verrou | Réservé. |
| données | Contenu du message. |

##### 1.1.27.10 pcie_ep_obj_info_for_user {#112710-pcie_ep_obj_info_for_user}



**Description**

 Définit la structure d'information de base du PCIE. 

**Définition**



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



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| magie | Chips Connect paquet de développement magique, largeur 32 bits, valeur par défaut est 0x524B4550, assigné par pilote de noyau EP |
| rc_cc_version | RC Chips Connectez les informations de version du paquet développement, largeur 32 bits, nombre d'accroissement, par exemple 0x1 correspond à V1 |
| ep_cc_version | EP Chips Connecter les informations de version du paquet développement, largeur 32 bits, nombre d'accroissement, par exemple 0x1 correspond à V1 |
| func_drv_version | Informations de version du pilote PCIe, largeur 32 bits, redondance de huit bits, le reste de chaque 8 bits représente une information de version, par exemple 0x00030100 correspond à V3.1.0 |
| Vd | ID du fabricant PCI, largeur 16 bits |
| a fait | ID du périphérique PCI, largeur 16 bits |
| sub_vid | Numéro de fabricant du sous-système, largeur 16 bits |
| sub_did | ID du périphérique de sous-système, largeur 16 bits |

##### 1.1.27.11 pcie_err_event_count {#112711-pcie_err_event_count}



**Description**

 Définit la structure d'information de comptage des événements d'erreur PCIe. 

**Définition**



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



** Membres**



| Nom du membre | Abréviation | Descriptif |
| --- | --- | --- |
| ebuf_overflow | EBUF Dépassement | - |
| ebuf_under_run | EBUF Sous-exécution | - |
| decode_error | Erreur de décodage | Erreur de décodage du paquet, anomalie du signal |
| running_disparity_error | Erreur de disparité en cours d'exécution | Erreur de disparité dans l'encodage 8b/10b, anomalie du signal Gen2 |
| skp_os_parity_error | Erreur de parité de SKP OS | Erreur de parité de séquence SKP, anomalie du signal Gen3 |
| sync_header_error | Erreur d'en-tête SYNC | Erreur d'en-tête de synchronisation, problème de signal |
| ctl_skp_os_parity_error | Erreur de parité de l'OS de SKP CTL | Erreur de parité de séquence SKP contrôlée, anomalie du signal Gen3 |
| detect_ei_infer | Détecter l'indice d'IE | Tracé de signal détecté |
| receiver_error | Erreur du récepteur | Erreur du récepteur |
| rx_recovery_request | Demande de récupération Rx | Le signal RX reçoit une demande périphérique pour entrer l'état de récupération pour la correction du signal |
| n_fts_timeout | Heure d'arrêt N_FTS | n_FTS de périphérique ne répond pas à la norme, L0s retourne à L0 anormalement et entre dans l'état de récupération |
| framing_error | Erreur de mise en forme | Erreur de décodage du cadre, anomalie du signal |
| deskew_error | Erreur de Deskew | Erreur de bureau, anomalie du signal |
| bad_tlp | TLP DE LA BANDE | Paquet TLP reçu par erreur |
| lrc_error | Erreur LCRC | Lien erreur CRC, anomalie du signal |
| bad_dllp | DÉSIGNATION DE LA BAD | Paquet DLLP Erroneous, anomalie du signal |
| replay_number_rollover | Rejouer le nombre de roulements | Les paquets de retransmission accumulés débordent le tampon replay |
| replay_timeout | Rejouer le timeout | Délai de retransmission pour les paquets erronés |
| rx_nak_dllp | Rx Nak DLLP | Reçu un DLLP en aval et refusé son accès |
| tx_nak_dllp | Tx Nak DLLP | Le DLLP envoyé en aval a été rejeté. |
| retry_tlp | Réessayer le PLT | Nombre de paquets TLP retransmis, peut indiquer le taux d'erreur |
| fc_timeout | Temps d'arrêt du FC | Temps d'arrêt de la mise à jour du contrôle de flux |
| poisoned_tlp | TLP empoisonné | Type de TLP erroné signalé, peut-être en raison de problèmes de lien ou de bit de RAM flips |
| ecr_error | Erreur ECRC | Erreur de fin CRC, anomalie du signal |
| unsupported_request | Demande non prise en charge | Reçu un paquet TLP de type requête non pris en charge, peut-être en raison d'un accès périphérique refusé |
| completer_abort | Complète Avorter | L'appareil a reçu une demande de RC mais a rencontré une erreur interne, nécessitant la résiliation de la demande d'accès |
| completion_timeout | Délai d'achèvement | Temps d'arrêt pour la lecture des ressources périphériques, temps d'arrêt de retour TLP |
| redundant_phase | Phase redondante | Variable de comptage pour déterminer si l'information sur l'état est mise à jour en permanence |

### 1.2 PCIE Windows EP {#12-pcie-windows-ep}

Les pilotes Windows fournissent diverses fonctions ioctl pour les applications:

| ioctl | Description de la fonction |
| --- | --- |
| IOCTL_RKEP_DOWNLOAD_FIRMWARE | Transfert du micrologiciel à EP |
| IOCTL_RKEP_BOOT_RUN | Lancer le démarrage EP après le transfert de firmware |
| IOCTL_RKEP_CREATE_TASK | Créer une tâche |
| IOCTL_RKEP_DESTROY_TASK | Tâche de publication |
| IOCTL_RKEP_SEND_BUF | Envoyer le tampon à EP |
| IOCTL_RKEP_GET_BUF | Récupérer les données tampons d'EP |
| IOCTL_RKEP_GET_EP_MODE | Obtenez le mode actuel de EP |
| IOCTL_RKEP_SEND_MSG_TO_EP_BUS | Envoyer un message à EP |
| IOCTL_RKEP_GET_MSG_FOR_TASK_ID | Recevez un message de EP |

#### 1.2.1 Types de données {#121-data-types}

Les types de données et les définitions de la structure des données liés à PCIE RC sont les suivants : RK_PCIE_TASK_ATTR : Définit la structure de l'attribut Task. RK_PCIE_DESTROY_TASK : sort la structure Task.

RK_PCIE_IOCTL_STATUS: Définit la structure d'état des appels PCIE ioctl. RK_PCIE_TASK_MSG: Définit la structure des messages de tâches. RK_PCIE_BUFF_NODE: Définit la structure des appels PCIE EP BUF. RK_PCIE_DEV_MODE: Définit la structure des modes de périphériques PCIE EP. RK_PCIE_TASK_INFO: Définit la structure des informations de tâches. RK_PCIE_DOWNLOAD_FIRMWARE: Définit la structure de téléchargement du firmware.

##### 1.2.1.1 RK_PCIE_TASK_ATTR {#1211-rk_pcie_task_attr}



**Description**

 Définit la structure des attributs de tâches PCIE. 

**Définition**



```text
typedef struct _RK_PCIE_TASK_ATTR {
    int WaitTimeoutMs;
    int SendBuffNum;
    int SendBuffSize;
    int RecvBuffNum;
    int RecvBuffSize;
}  RK_PCIE_TASK_ATTR, *PRK_PCIE_TASK_ATTR;
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| Temps d'attente | Définit le délai d'interface, ne supporte pas le mode de blocage. |
| SendBuffNum | Le nombre de tampons d'envoi de PCIE, utilisé pour le sondage de tampon. |
| Taille de SendBuffSize | La taille de la mémoire du tampon d'envoi. |
| RecvBuffNum | Le nombre de tampons PCIE est utilisé pour le vote par tampon. |
| Taille de la plaquette | La taille de mémoire du tampon de réception. |

##### 1.2.1.2 RK_PCIE_DESTROY_TASK {#1212-rk_pcie_destroy_task}



**Description**

 Définir la structure pour la publication de la tâche PCIE. 

**Définition**



```text
typedef struct _RK_PCIE_DESTROY_TASK {
    int TaskID;
}  RK_PCIE_DESTROY_TASK, *PRK_PCIE_DESTROY_TASK;
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| TaskID | L'ID de la tâche à publier |

##### 1.2.1.3 RK_PCIE_IOCTL_STATUS {#1213-rk_pcie_ioctl_status}



**Description**

 Définit la structure d'état des appels ioctl de PCIE. 

**Définition**



```text
typedef struct _RK_PCIE_IOCTL_STATUS {
    int Status;
    char Data[0];
} RK_PCIE_IOCTL_STATUS, *PRK_PCIE_IOCTL_STATUS;
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| État | La valeur de retour de l'appel ioctl, pour les détails se référer à la liste éno _RK_PCIE_RET |
| Données | Données retournées par ioctl |

##### 1.2.1.4 RK_PCIE_TASK_MSG {#1214-rk_pcie_task_msg}



**Description**

 Définit la structure des messages de tâche. 

**Définition**



```text
typedef struct _RK_PCIE_TASK_MSG {
    int TaskID;
    int Size;
    char Data[TASK_MSG_DATA_SIZE];
} RK_PCIE_TASK_MSG, *PRK_PCIE_TASK_MSG;
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| TaskID | ID de la tâche |
| Taille | Longueur du message, longueur maximale est de 1504 octets |
| Données | Contenu du message |

##### 1.2.1.5 RK_PCIE_BUFF_NODE {#1215-rk_pcie_buff_node}



**Description**

 Définit la structure du PCIE EP BUF. 

**Définition**



```text
typedef struct _RK_PCIE_BUFF_NODE {
    int Size;
    int TaskID;
    int TimeOut10Ms;
    char Reserved[52];  // 64 = 52 + 4 + 4 + 4
    char Data[0];
} RK_PCIE_BUFF_NODE, *PRK_PCIE_BUFF_NODE;
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| Taille | Longueur des données |
| TaskID | ID de la tâche |
| Heure d'arrêt10Ms | Définit le délai d'interface, ne supporte pas le mode de blocage. L'unité minimale est 10ms |
| Réservé | Taille réservée |
| Données | Données |

##### 1.2.1.6 RK_PCIE_DEV_MODE {#1216-rk_pcie_dev_mode}



**Description**

 Définit la structure du mode de périphérique PCIE EP. 

**Définition**



```text
typedef struct _RK_PCIE_DEV_MODE {
    unsigned short Mode;
    unsigned short SubMode;
} RK_PCIE_DEV_MODE, *PRK_PCIE_DEV_MODE;
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| Mode | Mode actuel du périphérique PCIE EP, avec les valeurs possibles suivantes : #define RKEP_MODE_BOOTROM 1 #define RKEP_MODE_LOADER 2 #define RKEP_MODE_KERNEL 3 #define RKEP_MODE_FUN0 4 #define RKEP_MODE_ERR 0xffff //Exception de l'appareil, recharge nécessaire |
| Sous-mode | État correspondant au mode du périphérique PCIE EP, avec les valeurs possibles suivantes : #define RKEP_SMODE_INIT 0 #define RKEP_SMODE_LNKRDY 1 #define RKEP_SMODE_LNKUP 2 #define RKEP_SMODE_FWDLRDY 0x10 #define RKEP_SMODE_FWDLDONE 0x11 #define RKEP_SMODE_APPRDY 0x20 #define RKEP_SMODE_APPDEINIT 0x21 #define RKEP_SMODE_ERR 0xffff |

##### 1.2.1.7 RK_PCIE_TASK_INFO {#1217-rk_pcie_task_info}



**Description**

 Définit la structure d'information de la tâche. 

**Définition**



```text
typedef struct _RK_PCIE_TASK_INFO {
    int TaskID;
} RK_PCIE_TASK_INFO, *PRK_PCIE_TASK_INFO;
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| TaskID | ID de la tâche |

##### 1.2.1.8 RK_PCIE_DOWNLOAD_FIRMWARE {#1218-rk_pcie_download_firmware}



**Description**

 Définit la structure de téléchargement du firmware. 

**Définition**



```text
typedef struct _RK_PCIE_DOWNLOAD_FIRMWARE {
    size_t RemoteLoadAddr;
    size_t Size;
    char Data[0];
} RK_PCIE_DOWNLOAD_FIRMWARE, *PRK_PCIE_DOWNLOAD_FIRMWARE;
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| RemoteLoadAddr | Adresse mémoire du périphérique EP |
| Taille | Longueur du micrologiciel |
| Données | Contenu du micrologiciel |

### 1.3 Point d'arrivée du PCIE {#13-pcie-endpoint}

#### 1.3.1 rk_pcie_device_init {#131-rk_pcie_device_init}



**Description**

 Initialise le périphérique PCIe 

**Syntaxe**



```text
int rk_pcie_device_init(void)
```



**Paramètres**

 Aucun 

**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Erreur, voir Codes d'erreur |



**Exemple**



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



** Sujets connexes**

 rk_pcie_device_deinit

#### 1.3.2 rk_pcie_device_deinit {#132-rk_pcie_device_deinit}



**Description**

 Déinitialisez PCIe, des ressources de publication 

**Syntaxe**



```text
int rk_pcie_device_deinit(void)
```

#### 1.3.3 rk_pcie_task_create {#133-rk_pcie_task_create}



**Description**

 Créez une tâche et initialisez la gestion de la mémoire et du BUFF. 

**Syntaxe**



```text
int rk_pcie_task_create(int task_id)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| task_id | ID de tâche, passé par message de RC fin | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Erreur, veuillez consulter les codes d'erreur |



**Exemple**

 Veuillez vous référer à l'exemple dans rk_pcie_device_init. 

** Sujets connexes**

 rk_pcie_device_deinit

#### 1.3.4 rk_pcie_task_destroy {#134-rk_pcie_task_destroy}



**Description**

 Déinitialisez la tâche, libérez la mémoire, la gestion BUFF et d'autres ressources. 

**Syntaxe**



```text
int rk_pcie_task_destroy(int task_id)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| task_id | ID de la tâche | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Erreur, voir Codes d'erreur |



**Exemple**

 Veuillez vous référer à l'exemple dans rk_pcie_device_init. 

** Sujets connexes**

 rk_pcie_device_init

#### 1.3.5 rk_pcie_set_ep_info {#135-rk_pcie_set_ep_info}



**Description**

 Définir les informations sur l'état de l'EP. 

**Syntaxe**



```text
int rk_pcie_set_ep_info(void *status, size_t status_size)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| État | pointeur de vide, structure d'état définie par l'utilisateur | Entrée |
| status_size | taille de la structure de statut | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Erreur, voir Codes d'erreur |



**Exemple**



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



** Sujets connexes**

 rk_pcie_get_ep_info

#### 1.3.6 rk_pcie_get_user_cmd {#136-rk_pcie_get_user_cmd}



**Description**

 Récupérer un pointeur mémoire à un emplacement spécifique dans BAR0 pour les zones de commande définies par l'utilisateur. 

**Syntaxe**



```text
void *rk_pcie_get_user_cmd(void)
```



**Paramètres**

 Aucun 

**Valeur de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| Non-NUL | Normal, pointeur vers la mémoire personnalisée de la zone de commande |
| NULL | Défaut |



**Exemple**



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



** Sujets connexes**

 rk_pcie_get_user_cmd

#### 1.3.7 rk_pcie_get_bar1_user_buffer {#137-rk_pcie_get_bar1_user_buffer}



**Description**

 Obtenez l'adresse de cartographie virtuelle de la barre1. 

**Syntaxe**



```text
void *rk_pcie_get_bar1_user_buffer(void)
```



**Paramètres**

 Aucune. 

**Valeur de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| vide * | Adresse virtuelle |
| NULL | Échec, veuillez consulter les codes d'erreur. |

#### 1.3.8 rk_pcie_get_bar5_user_buffer {#138-rk_pcie_get_bar5_user_buffer}



**Description**

 Obtient l'adresse de cartographie virtuelle de la barre1. 

**Syntaxe**



```text
void *rk_pcie_get_bar5_user_buffer(void)
```



**Paramètres**



Aucune. 

**Valeur de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| vide * | Adresse virtuelle |
| NULL | Erreur, voir Codes d'erreur. |

#### 1.3.9 rk_pcie_set_bar_inbound_cpu_addr {#139-rk_pcie_set_bar_inbound_cpu_addr}



**Description**

 Réglez la carte d'arrivée de BAR. 

**Syntaxe**



```text
u_int64_t rk_pcie_set_bar_inbound_cpu_addr(u_int32_t atu_index, u_int64_t cpu_address,
u_int32_t size)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| atu_index | Indice ATU | Entrée |
| cpu_address | Adresse du processeur cartographié | Entrée |
| taille | Limite de taille de la cartographie | Entrée |



**Valeur de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| cpu_address | Retourne l'adresse du processeur |

#### 1.3.10 rk_pcie_get_buff {#1310-rk_pcie_get_buff}



**Description**

 Obtenir un tampon PCIE disponible. 

**Syntaxe**



```text
struct pcie_buff_node *rk_pcie_get_buff(int task_id, enum EBuff_Type type)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| task_id | ID de la tâche | Entrée |
| type | Type de piqué PCIE | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| Non-NUL | Pointeur vers le Buff disponible |
| NULL | Pas de Buff disponible |



**Exemple**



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



** Sujets connexes**

 rk_pcie_send_buff

#### 1.3.11 rk_pcie_send_buff {#1311-rk_pcie_send_buff}



**Description**

 Envoi du tampon PCIE. 

**Syntaxe**



```text
int rk_pcie_send_buff(int task_id, struct pcie_buff_node *pbuff)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| task_id | ID de la tâche | Entrée |
| Pibuff | Pointeur de tampons PCIE | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Envoi réussi |
| Non zéro | Erreur, voir Codes d'erreur |



**Exemple**

 rk_pcie_get_buff 

** Sujets connexes**

 rk_pcie_get_buff

#### 1.3.12 rk_pcie_release_buff {#1312-rk_pcie_release_buff}



**Description**

 Relâche le tampon PCIE. 

**Syntaxe**



```text
int rk_pcie_release_buff(int task_id, struct pcie_buff_node *pbuff)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| task_id | ID de la tâche | Entrée |
| Pibuff | Pointeur de la pression de la pression | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Débloqué avec succès |
| Non zéro | Erreur, voir Codes d'erreur |



**Exemple**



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



** Sujets connexes**

 rk_pcie_release_buff

#### 1.3.13 rk_pcie_get_buff_max_size {#1313-rk_pcie_get_buff_max_size}



**Description**

 Obtenir la taille maximale supportée du tampon. 

**Syntaxe**



```text
long rk_pcie_get_buff_max_size(int task_id, enum EBuff_Type type)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| task_id | ID de la tâche | Entrée |
| type | Type de tampon PCIE | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| Supérieur ou égal à 0 | taille du tampon |
| Moins de 0 | Erreur, veuillez consulter les codes d'erreur |



**Exemple**



```text
long buffer_size = rk_pcie_get_buff_max_size(ctx->task_id, E_SEND);
```



** Sujets connexes**

 rk_pcie_get_buff_max_size

#### 1.3.14 rk_pcie_get_msg_for_bus {#1314-rk_pcie_get_msg_for_bus}



**Description**

 Attendez le message côté RC. 

**Syntaxe**



```text
int rk_pcie_get_msg_for_bus(struct pcie_task_msg_st *msg, int timeout_ms)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| timeout_ms | Période de temps, -1 pour le mode de blocage (non recommandé, attend indéfiniment dans le noyau), il est recommandé d'utiliser 100ms, unité ms | Entrée |



**Valeurs de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Erreur, veuillez consulter les codes d'erreur |



**Exemple**

 Veuillez vous référer à l'exemple dans rk_pcie_device_init. 

** Sujets connexes**

 rk_pcie_device_deinit

#### 1.3.15 rk_pcie_send_msg_to_rc_task {#1315-rk_pcie_send_msg_to_rc_task}



**Description**

 Envoyer un message au côté RC 

**Syntaxe**



```text
int rk_pcie_send_msg_to_rc_task(int task_id, void *data, size_t size)
```



**Paramètres**



| Nom du paramètre | Descriptif | Entrée/sortie |
| --- | --- | --- |
| task_id | ID de la tâche | Entrée |
| données | Pointeur de message | Entrée |
| taille | Longueur du message | Entrée |



**Valeur de retour**



| Valeur de retour | Descriptif |
| --- | --- |
| 0 | Succès |
| Non zéro | Erreur, veuillez consulter les codes d'erreur |



**Exemple**

 Veuillez vous référer à l'exemple dans rk_pcie_device_init. 

** Sujets connexes**

 rk_pcie_device_deinit

#### 1.3.16 Types de données {#1316-data-types}

Les types de données et les définitions de la structure des données liés à PCIE RC sont les suivants : EBuff_Type : Définit le type de tampon PCIe. ETask_Msg_Type : Définit le type de message Tâche. struct pcie_buff_node : Définit la structure de l'attribut tampon PCIe. struct pcie_task_msg_st : Définit la structure de l'attribut message.

##### 1.3.16.1 EBuff_Type {#13161-ebuff_type}



**Description**

 Définit les types de PCIE Buff. 

**Définition**



```text
enum EBuff_Type {
    E_SEND = 0,
    E_RECV,
};
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| E_SEND | Envoie le tampon. |
| E_RECV | Recevoir le tampon. |

##### 1.3.16.2 ETask_Msg_Type {#13162-etask_msg_type}



**Description**

 Définit les types de messages de tâches. 

**Définition**



```text
enum ETask_Msg_Type {
    E_TASK_MSG_NONE = 0,
    E_TASK_MSG_CREATE,
    E_TASK_MSG_DESTROY,
    E_TASK_MSG_USER,
    E_TASK_MSG_MAX,
};
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| E_TASK_MSG_NONE | Valeur par défaut, aucune signification |
| E_TASK_MSG_CREATE | Créer une tâche |
| E_TASK_MSG_DESTROY | Détruire la tâche |
| E_TASK_MSG_USER | Message défini par l'utilisateur |
| E_TASK_MSG_MAX | Type de message maximal |

##### 1.3.16.3 Noeud tampon PCIe {#13163-pcie-buffer-node}



**Description**

 Définit la structure des attributs du tampon PCIe. Toute modification de cette structure nécessite des modifications à la fois pour RC et pour EP. 

**Définition**



```text
struct pcie_buff_node {
    void *vir_addr;
    size_t phy_addr;
    size_t size;
};
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| vir_addr | Adresse virtuelle. |
| phy_addr | Adresse physique. |
| taille | Taille de la mémoire. Envoyer le tampon : Les utilisateurs doivent configurer la taille des données, qui ne doit pas dépasser la taille totale de la mémoire du tampon. Recevez le tampon : La taille des données envoyées par la contrepartie. |

##### 1.3.16.4 pcie_task_msg_st {#13164-pcie_task_msg_st}



**Description**

 Définit la structure des attributs de message. Cette structure doit être modifiée simultanément dans RC et EP. 

**Définition**



```text
struct pcie_task_msg_st {
    enum ETask_Msg_Type type;
    int task_id;
    size_t size;
    char lock;
    unsigned char data[TASK_MSG_DATA_SIZE];
};
```



** Membres**



| Nom du membre | Descriptif |
| --- | --- |
| type | Type de message. |
| task_id | Identification de la tâche. |
| taille | Longueur du message. |
| verrou | Réservé. |
| données | Contenu du message. |

### 1.4 Codes d'erreur {#14-error-codes}

| Code d'erreur | Définition macro | Descriptif |
| --- | --- | --- |
| -1 | RK_PCIE_ERR_BAD | Lien PCIE anormale |
| -2 | RK_PCIE_ERR_UNKNOWN | Exception système |
| -3 | RK_PCIE_ERR_NULL_PTR | Erreur de pointeur Null |
| -4 | RK_PCIE_ERR_MALLOC | Défaut d'attribution de la mémoire |
| -5 | RK_PCIE_ERR_OPEN_FILE | Fichier Ouvrir une erreur |
| -6 | RK_PCIE_ERR_VALUE | Valeur d'erreur |
| -8 | RK_PCIE_ERR_TIMEOUT | Retour dans le temps |
| -10 | RK_PCIE_ERR_UNSUPPORT | Fonctionnalité non prise en charge |
| -13 | RK_PCIE_ERR_HW_UNSUPPORT | Matériel non pris en charge |
| -15 | RK_PCIE_ERR_MMAP | Défaut de la carte M |
| -65 | RK_PCIE_ERR_INIT | Défaut d'initialisation |
| -66 | RK_PCIE_ERR_NOINIT | Système non initialisé |
| -68 | RK_PCIE_ERR_NOMEM | Mémoire insuffisante |
| -69 | RK_PCIE_ERR_OUTOF_RANGE | Paramètre hors de portée |

{% endraw %}
