---
title: 'Développement personnalisé 3A de Rockchip ISP30 : API AE, AWB, AF et statistiques'
description: Compléter RK3588 Linux 5.10 référence pour l'enregistrement personnalisé 3A, les callbacks et structures AE/AWB, les statistiques et filtres AF, et les exemples de sources.
translation_key: 077-rockchip-isp30-3a
slug: 077-rockchip-isp30-3a
lang: fr
date: '2026-10-19'
author: Rédaction ArmSoM · documentation source Rockchip
category: camera
products: []
tags:
- Rockchip
- ISP30
- RK3588
- 3A
- AE
- AWB
- AF
keywords: ArmSoM Rockchip ISP30 RK3588 3A AE AWB AF
excerpt: Compléter RK3588 Linux 5.10 référence pour l'enregistrement personnalisé 3A, les callbacks et structures AE/AWB, les statistiques et filtres AF, et les exemples de sources.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Développement personnalisé 3A de Rockchip ISP30 : API AE, AWB, AF et statistiques

Cet article conserve l'ensemble de l'organisme technique (PDF pp.5–46) de la source anglaise V1.1.0 de 46 pages, avec des traductions en chinois et en russe. Aucun PDF chinois correspondant n'a été fourni. Les trois articles utilisent les 14 chiffres originaux en anglais-PDF, en conservant les étiquettes chinoises d'assurance-chômage déjà présentes dans les originaux. Code, commentaires, API, paramètres, valeurs de registre et constantes d'exemple conservent le texte source; les légendes et la prose sont localisées.

La portée du produit source et le support de l'OS sont reproduits ci-dessous. Ce sont des enregistrements sources, et non des revendications de compatibilité pour toutes les versions actuelles. Il s'agit d'une référence de plate-forme ArmSoM : vérifier la carte réelle, RK3588, Sensor/VCM, ISP30, SDK/BSP, AIQ et les versions noyau. Aucune validation matérielle ArmSoM n'a été effectuée. Ne pas étendre la description source des bibliothèques mixtes RK/client aux versions non vérifiées. L'exposition, le gain, la mise au point et la commande moteur peuvent changer la capture d'image ou l'état matériel; aucun code, configuration de l'appareil ou fonctionnement moteur n'a été exécuté.

**Caves de source :** descriptions/en-têtes d'interfaces répétées, noms `uapi`/`uapi2` mixtes, renvois ISP32, deux descriptions de tables en relief et paramètres de fenêtres contradictoires sont conservés et enregistrés. Le code est un exemple source, pas une garantie de compilabilité. Voir les notes rédactionnelles.

| SoC | Noyau |
|---|---|
| RK3588 | Linux 5.10 |

| SoC | Construire la pierre | Debian | Yocto | Android |
|---|---|---|---|---|
| RK3588 | Y | N | N | Y |

Mises en garde sur les sources et l'adaptation :
[NOTES ÉDITORIALES](/docs/rockchip-isp30-3a/EDITORIAL-NOTES.md). [ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source EN PDF p.5, block 0 -->

## 1 Aperçu général {#1-overview}

<!-- Source EN PDF p.5, block 1 -->

Ce document introduit principalement la mise en œuvre de bibliothèques 3A, visant à guider les utilisateurs sur la façon de mettre en œuvre des bibliothèques d'algorithmes 3A personnalisées.

<!-- Source EN PDF p.5, block 2 -->

La bibliothèque d'algorithmes 3A dépend de l'AIQ, qui contient déjà la bibliothèque d'algorithmes 3A de RK et est activée par défaut. Les utilisateurs peuvent mettre en œuvre des bibliothèques 3A personnalisées selon ce document au besoin.

<!-- Source EN PDF p.5, block 3 -->

### 1.1 Idées de conception {#11-design-ideas}

<!-- Source EN PDF p.5, block 4 -->

L'idée de conception de base est présentée dans la figure suivante:

<!-- Source EN PDF p.5, block 5 -->

![Chiffre technique de la source anglaise, PDF p.5](/docs/rockchip-isp30-3a/assets/en-p05-figure1.webp)

* Chiffre technique de la source anglaise, PDF p.5.*

<!-- Source EN PDF p.5, block 6 -->

La bibliothèque 3A est enregistrée auprès de la bibliothèque ISP par inscription, notez que la bibliothèque 3A de RK a été implicitement enregistrée et n'exige pas de l'utilisateur d'afficher l'enregistrement

<!-- Source EN PDF p.5, block 7 -->

Après l'enregistrement de la bibliothèque 3A dans la bibliothèque ISP, après que la bibliothèque ISP ait obtenu les statistiques 3A du pilote, elle rappelle à l'interface de la bibliothèque 3A pour obtenir les nouveaux paramètres 3A, et la bibliothèque ISP définit les nouveaux paramètres 3A au pilote

<!-- Source EN PDF p.5, block 8 -->

### 1.2 Organisation du fichier {#12-file-organization}

<!-- Source EN PDF p.5, block 9 -->

L'organisation de fichier est représentée dans la figure suivante :

<!-- Source EN PDF p.6, block 10 -->

![Chiffre technique de la source anglaise, PDF p.6](/docs/rockchip-isp30-3a/assets/en-p06-figure1.webp)

* Chiffre technique tiré de la source anglaise, PDF p.6.*

<!-- Source EN PDF p.6, block 11 -->

ISP Firmware est divisé en couche d'application librkaiq.so et couche de pilote pilotes ISP et pilotes périphériques, y compris Sensor, VCM et Flashlight

<!-- Source EN PDF p.6, block 12 -->

librkaiq.so contient de nombreuses bibliothèques d'algorithmes, telles que la bibliothèque 3A, la bibliothèque HDR, etc., la bibliothèque d'algorithmes existe sous forme de bibliothèque statique, et enfin des liens sous forme de librkaiq.so. Sauf pour la bibliothèque 3A librkaiq_ae/awb/af.a, qui ne fournit pas de code source, le code source d'autres bibliothèques de base est ouvert.

<!-- Source EN PDF p.6, block 13 -->

La bibliothèque d'algorithmes de tous les modules supportés par le framework utilise l'algorithme client, mais en général, sauf pour la bibliothèque 3A qui veut être personnalisée, d'autres bibliothèques de base peuvent utiliser la bibliothèque par défaut fournie par RK.

<!-- Source EN PDF p.6, block 14 -->

### 1.3 Mode de développement {#13-development-mode}

<!-- Source EN PDF p.6, block 15 -->

Les trois modes de développement suivants sont soutenus :

<!-- Source EN PDF p.6, block 16 -->

La bibliothèque 3A utilise la bibliothèque RK. Lors de l'utilisation de cette méthode, les API de la bibliothèque 3A de RK peuvent être utilisées, y compris : rk_aiq_user_api2_ae.h, rk_aiq_user_api2_af.h et rk_aiq_user_api2_awb.h.

<!-- Source EN PDF p.6, block 17 -->

3Une bibliothèque utilise en partie la bibliothèque RK et une partie utilise une bibliothèque définie par l'utilisateur. Par exemple, la bibliothèque AE utilise une bibliothèque personnalisée, et la bibliothèque AWB utilise la bibliothèque RK.

<!-- Source EN PDF p.6, block 18 -->

3Une bibliothèque personnalisée et une bibliothèque RK sont utilisées en même temps. Par exemple, lorsque la bibliothèque AE et la bibliothèque RK fonctionnent en même temps, la bibliothèque RK AE sera exécutée en premier, puis la bibliothèque AE personnalisée sera exécutée, et le résultat de la bibliothèque personnalisée écrasera le résultat de la bibliothèque RK AE. Ce mode est utilisé pour simplifier le développement de bibliothèques personnalisées, qui n'ont pas besoin de produire tous les résultats requis par le cadre AIQ, et certains des résultats peuvent être exportés par la bibliothèque RK AE.

<!-- Source EN PDF p.7, block 19 -->

### 1.4 Processus logiciels {#14-software-processes}

<!-- Source EN PDF p.7, block 20 -->

#### 1.4.1 Processus de base {#141-basic-processes}

<!-- Source EN PDF p.7, block 21 -->

L'algorithme RK 3A n'exige pas l'enregistrement de l'affichage utilisateur, qui est implicitement enregistré dans le cadre de l'AIQ. Enregistrement personnalisé 3A algorithme, en prenant l'enregistrement personnalisé de l'algorithme AE comme exemple, l'exemple pseudocode est comme suit:

<!-- Source EN PDF p.7, block 22 -->

```text
// Initialize the usage scenario, not required, defaults to normal, day, which is used to select scene parameters in the JSON IQ file
if (work_mode == RK_AIQ_WORKING_MODE_NORMAL)
        ret = rk_aiq_uapi2_sysctl_preInit_scene(sns_entity_name, "normal",
"day");
  else
        ret = rk_aiq_uapi2_sysctl_preInit_scene(sns_entity_name, "hdr", "day");
// Depending on whether the usage pattern is surround view or single camera, initialize Group Ctx or AIQ ctx
   if (!group_mode)
        ctx->aiq_ctx = rk_aiq_uapi2_sysctl_init(sns_entity_name, ctx->iqpath,
NULL, NULL);
  else {
       rk_aiq_camgroup_instance_cfg_t camgroup_cfg;
       memset(&camgroup_cfg, 0, sizeof(camgroup_cfg));
       camgroup_cfg.sns_num = 1;
       camgroup_cfg.sns_num++;
       camgroup_cfg.sns_ent_nm_array[0] = sns_entity_name;
       camgroup_cfg.sns_ent_nm_array[1] = sns_entity_name2;
       camgroup_cfg.config_file_dir = ctx->iqpath;
       camgroup_cfg.overlap_map_file = "srcOverlapMap.bin";
       ctx->camgroup_ctx = rk_aiq_uapi2_camgroup_create(&camgroup_cfg);
  }
// If you need to register a custom AE algorithm, register a custom AE callback
  rk_aiq_customeAe_cbs_t cbs = {
                           .pfn_ae_init = custom_ae_init,
                           .pfn_ae_run = custom_ae_run,
                           .pfn_ae_ctrl = custom_ae_ctrl,
                           .pfn_ae_exit = custom_ae_exit,
                       };
  rk_aiq_uapi2_customAE_register((const rk_aiq_sys_ctx_t*)(ctx->camgroup_ctx),
&cbs);
// If you need to run a third-party AE algorithm, enable the custom AE algorithm. Third-party AE library registration interface, single camera and surround view shared.
//In the current AIQ version, both the default RK algorithm and the third-party algorithm will run, and if necessary, you can call rk_aiq_uapi2_sysctl_enableAxlib to force off RK AE.
  rk_aiq_uapi2_customAE_enable((const rk_aiq_sys_ctx_t*)(ctx->camgroup_ctx),
true);
// Prepare the ISP pipeline and configure initialization parameters such as ISP and Sensor
// If necessary, you can call the module API before prepare to modify the module initialization parameters, otherwise the initialization parameters are specified by the IQ file, or are specified by hard code in AIQ, or the chip reset value
 if (!group_mode) {
      rk_aiq_uapi2_sysctl_prepare(ctx->aiq_ctx, ctx->width, ctx->height,
work_mode);
      rk_aiq_uapi2_sysctl_start(ctx->aiq_ctx );
 } else {
      rk_aiq_uapi2_camgroup_prepare(ctx->camgroup_ctx, work_mode);
      ret = rk_aiq_uapi2_camgroup_start(ctx->camgroup_ctx);
 }
// Turn on the VI data flow and note that no AIQ library interfaces are called in this section.
start_capturing(ctx);
......
// AIQ internal thread loop work: obtain 3A statistics from the driver, call each algorithm library to calculate new ISP parameters, sensor parameters, etc., and issue new parameters to ISP drivers and sensor drivers.
// This procedure calls the API to set parameters for each algorithm module
......
// Stop the data flow first on exit
stop_capturing(ctx);
// Stop AIQ ctx or Group ctx
 if (!group_mode)
       rk_aiq_uapi2_sysctl_stop(ctx->aiq_ctx, false);
else
       rk_aiq_uapi2_camgroup_stop(ctx->camgroup_ctx);
// Anti-register third-party AEs
 rk_aiq_uapi2_customAE_unRegister(ctx->aiq_ctx);
// Deinitialize AIQ ctx or Group ctx
 if (!group_mode)
        rk_aiq_uapi2_sysctl_deinit(ctx->aiq_ctx);
else
       rk_aiq_uapi2_camgroup_destroy(ctx->camgroup_ctx);
```

<!-- Source EN PDF p.8, block 24 -->

#### 1.4.2 Processus opérationnels internes {#142-internal-operational-processes}

<!-- Source EN PDF p.8, block 25 -->

Le fonctionnement interne de l'AIQ est représenté par la figure suivante:

<!-- Source EN PDF p.9, block 26 -->

![Chiffre technique de la source anglaise, PDF p.9](/assets/localized/figures/en/e2c197fe395106ff4da0.webp)

* Chiffre technique de la source anglaise, PDF p.9.*

<!-- Source EN PDF p.9, block 27 -->

Obtenez le fil statistique : ce fil récupère en permanence les statistiques 3A du pilote ISP et les envoie au fil de calcul 3A.

<!-- Source EN PDF p.9, block 28 -->

3A thread de calcul : Après avoir reçu les statistiques, le thread commence à appeler l'algorithme du module (y compris les callbacks d'algorithmes tiers), calcule de nouveaux paramètres, puis envoie les nouveaux paramètres au thread de paramétrage du paramètre ISP et au thread SOF.

<!-- Source EN PDF p.9, block 30 -->

Jeu de paramètres ISP : Après avoir reçu une nouvelle requête de réglage de paramètres ISP, le thread l'envoie au pilote ISP au moment approprié.

<!-- Source EN PDF p.9, block 31 -->

Fil SOF : Ce fil est la fonction de réponse de l'événement en-tête du cadre du capteur, qui reçoit une nouvelle demande de réglage d'exposition et prend le nouveau paramètre d'exposition de la file d'attente au pilote du capteur.

<!-- Source EN PDF p.10, block 32 -->

## 2 Guide du développeur {#2-developer-guide}

<!-- Source EN PDF p.10, block 33 -->

### 2.1 Enregistrement des algorithmes AE {#21-ae-algorithm-registration}

<!-- Source EN PDF p.10, block 34 -->

Le processus d'enregistrement des algorithmes AE implique l'enregistrement des algorithmes, l'activation des algorithmes, la désinscription des algorithmes, l'enregistrement et l'invocation des interfaces rk_aiq_uapi_customAE_register, l'activation des interfaces rk_aiq_uapi_customAE_enable et la désinscription des interfaces rk_aiq_uapi_customAE_unRegister

<!-- Source EN PDF p.10, block 35 -->

#### 2.1.1 rk_aiq_uapi2_customAE_register {#211-rk_aiq_uapi2_customae_register}

<!-- Source EN PDF p.10, block 36 -->

-Description -Enregistrez la bibliothèque d'algorithmes AE

<!-- Source EN PDF p.10, block 37 -->

-Grammar

<!-- Source EN PDF p.10, block 38 -->

```text
XCamReturn
rk_aiq_uapi2_customAE_register(const rk_aiq_sys_ctx_t* ctx,
rk_aiq_customeAe_cbs_t* cbs)
```

<!-- Source EN PDF p.10, block 39 -->

-Paramètres

<!-- Source EN PDF p.10, block 40 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ pour les applications monocaméra et surround | entrée |
| Cbs | Pointeur de fonction de rappel |  |

<!-- Source EN PDF p.10, block 41 -->

Valeur de retour

<!-- Source EN PDF p.10, block 42 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.11, block 43 -->

#### 2.1.2 rk_aiq_uapi2_customAE_enable {#212-rk_aiq_uapi2_customae_enable}

<!-- Source EN PDF p.11, block 44 -->

-Description -Enregistrez la bibliothèque d'algorithmes AE

<!-- Source EN PDF p.11, block 45 -->

-Grammar

<!-- Source EN PDF p.11, block 46 -->

```text
XCamReturn
rk_aiq_uapi2_customAE_enable(const rk_aiq_sys_ctx_t* ctx, bool enable);
```

<!-- Source EN PDF p.11, block 47 -->

-Paramètres

<!-- Source EN PDF p.11, block 48 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ pour les applications monocaméra et surround | entrée |
| activer | L'algorithme AE active bit | entrée |

<!-- Source EN PDF p.11, block 49 -->

Valeur de retour

<!-- Source EN PDF p.11, block 50 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.11, block 51 -->

#### 2.1.3 rk_aiq_uapi2_customAE_unRegister {#213-rk_aiq_uapi2_customae_unregister}

<!-- Source EN PDF p.11, block 52 -->

-Description -Enregistrez la bibliothèque d'algorithmes AE

<!-- Source EN PDF p.11, block 53 -->

-Grammar

<!-- Source EN PDF p.11, block 54 -->

```text
XCamReturn
rk_aiq_uapi2_customAE_unRegister(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.11, block 55 -->

-Paramètres

<!-- Source EN PDF p.11, block 56 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ pour les applications monocaméra et surround | Entrée |

<!-- Source EN PDF p.11, block 57 -->

Valeur de retour

<!-- Source EN PDF p.12, block 58 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.12, block 59 -->

#### 2.1.4 Fonctions de rappel et types de données {#214-callback-functions-and-data-types}

<!-- Source EN PDF p.12, block 60 -->

Les utilisateurs doivent mettre en œuvre les fonctions de rappel suivantes dans la bibliothèque AE personnalisée autodéveloppée :

<!-- Source EN PDF p.12, block 61 -->

```text
rk_aiq_customeAe_cbs_t cbs = {
.pfn_ae_init = custom_ae_init,
.pfn_ae_run = custom_ae_run,
.pfn_ae_ctrl = custom_ae_ctrl,
.pfn_ae_exit = custom_ae_exit,
};
```

<!-- Source EN PDF p.12, block 62 -->

| Nom du membre | Descriptif |
|---|---|
| pfn_ae_init | Initialiser le pointeur de la fonction callback d'AE |
| pfn_ae_run | Lancer le pointeur de la fonction callback d'AE |
| pfn_ae_ctrl | Pointeur vers la fonction callback qui contrôle l'état interne d'AE [Ce paramètre est temporairement invalide] |
| pfn_ae_exit | Détruisez le pointeur de la fonction callback d'AE |

<!-- Source EN PDF p.12, block 63 -->

##### 2.1.4.1 custom_ae_init {#2141-custom_ae_init}

<!-- Source EN PDF p.12, block 64 -->

-Description - Initialiser la bibliothèque d'algorithmes AE

<!-- Source EN PDF p.12, block 65 -->

-Grammar

<!-- Source EN PDF p.12, block 66 -->

```text
int32_t custom_ae_init(void* ctx);
```

<!-- Source EN PDF p.12, block 67 -->

-Paramètres

<!-- Source EN PDF p.12, block 68 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ pour les applications monocaméra et surround | Entrée |

<!-- Source EN PDF p.12, block 69 -->

Valeur de retour

<!-- Source EN PDF p.13, block 70 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.13, block 71 -->

##### 2.1.4.2 custom_ae_run {#2142-custom_ae_run}

<!-- Source EN PDF p.13, block 72 -->

-Description - Exécuter la bibliothèque d'algorithmes AE pour calculer le temps d'exposition et le gain du capteur, le gain numérique du FSI, et mettre à jour les paramètres de configuration matérielle

<!-- Source EN PDF p.13, block 73 -->

-Grammar

<!-- Source EN PDF p.13, block 74 -->

```text
int32_t custom_ae_run(void* ctx, const rk_aiq_customAe_stats_t* pstAeInfo,
                      rk_aiq_customeAe_results_t* pstAeResult);
```

<!-- Source EN PDF p.13, block 75 -->

-Paramètres

<!-- Source EN PDF p.13, block 76 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ pour les applications monocaméra et surround | Entrée |
| pstAeInfo | Entrée d'un pointeur de paramètres de données contenant des statistiques matérielles AE et leurs informations d'exposition synchronisées Entrée |  |
| pstAeResult | Pointeur de résultat de l'algorithme de sortie contenant les paramètres de résultat d'exposition du capteur et mettre à jour les paramètres de configuration matérielle | Sortie |

<!-- Source EN PDF p.13, block 77 -->

Valeur de retour

<!-- Source EN PDF p.13, block 78 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.13, block 79 -->

##### 2.1.4.3 custom_ae_ctrl {#2143-custom_ae_ctrl}

<!-- Source EN PDF p.13, block 80 -->

-Description - Modifiez l'état interne de la bibliothèque d'algorithmes et ne pouvez pas être utilisé temporairement

<!-- Source EN PDF p.13, block 81 -->

-Grammar

<!-- Source EN PDF p.13, block 82 -->

```text
int32_t custom_ae_ctrl(void* ctx, uint32_t u32Cmd, void *pValue);
```

<!-- Source EN PDF p.13, block 83 -->

-Paramètres

<!-- Source EN PDF p.14, block 84 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ pour les applications monocaméra et surround | Entrée |

<!-- Source EN PDF p.14, block 85 -->

Valeur de retour

<!-- Source EN PDF p.14, block 86 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.14, block 87 -->

##### 2.1.4.4 custom_ae_exit {#2144-custom_ae_exit}

<!-- Source EN PDF p.14, block 88 -->

-Description - Désenregistrer la bibliothèque de l'algorithme AE

<!-- Source EN PDF p.14, block 89 -->

-Grammar

<!-- Source EN PDF p.14, block 90 -->

```text
int32_t custom_ae_exit(void* ctx)；
```

<!-- Source EN PDF p.14, block 91 -->

-Paramètres

<!-- Source EN PDF p.14, block 92 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ pour les applications monocaméra et surround | Entrée |

<!-- Source EN PDF p.14, block 93 -->

Valeur de retour

<!-- Source EN PDF p.14, block 94 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.14, block 95 -->

#### 2.1.5 Saisir les paramètres de données {#215-enter-data-parameters}

<!-- Source EN PDF p.14, block 96 -->

Description

<!-- Source EN PDF p.14, block 97 -->

Les paramètres de données d'entrée AE tiers incluent des statistiques de luminance d'image et des valeurs correspondantes de paramètre d'exposition, qui sont compatibles avec les applications de vision surround et caméra unique.

<!-- Source EN PDF p.15, block 98 -->

```text
#define RK_AIQ_MAX_HDR_FRAME (3)
typedef struct rk_aiq_customAe_stats_s
{
    //hw stats
    Aec_Stat_Res_t rawae_stat[RK_AIQ_MAX_HDR_FRAME]; // before awb gain
    Aec_Stat_Res_t extra; // after awb gain, lsc, TMO
    //exposure
    RkAiqExpParamComb_t linear_exp;
    RkAiqExpParamComb_t hdr_exp[RK_AIQ_MAX_HDR_FRAME];
    struct rk_aiq_customAe_stats_s* next; // for surround view(multiple cams)
} rk_aiq_customAe_stats_t;
```

<!-- Source EN PDF p.15, block 99 -->

Membres

<!-- Source EN PDF p.15, block 100 -->

| Nom du membre | Descriptif |
|---|---|
| rawae_stat[RK_AIQ_MAX_HDR_FRAME] | Sur la base des statistiques pré-hardware des images RAW, jusqu'à 3 images RAW peuvent être comptées. En mode d'exposition linéaire, seul rawae_stat [0] est valide et en mode d'exposition HDR, rawae_stat [0-2] représente les statistiques matérielles pour les cadres courts, moyens et longs |
| supplémentaire | Statistiques matérielles post-affichage basées sur les images RAW, mode HDR : représente les statistiques matérielles des cadres composites |
| linear_exp | Paramètres d'exposition en mode linéaire, synchronisés avec les statistiques matérielles |
| hdr_exp[RK_AIQ_MAX_HDR_FRAME] | Les paramètres d'exposition en mode HDR sont synchronisés avec les statistiques matérielles, où 0~2 représente les paramètres d'exposition des cadres courts, moyens et longs, respectivement |
| suivant | Le pointeur n'est valable que dans les applications multicaméras surround, le pointeur indique les paramètres de données d'entrée de la prochaine caméra et les membres correspondants des paramètres d'entrée de chaque caméra sont les mêmes |

<!-- Source EN PDF p.15, block 101 -->

Description

<!-- Source EN PDF p.15, block 102 -->

Les paramètres de données d'entrée sont divisés en deux types de paramètres, à savoir les statistiques matérielles de l'image et les paramètres d'exposition correspondant à l'image.

<!-- Source EN PDF p.15, block 103 -->

Les paramètres de données d'entrée peuvent être compatibles avec les applications multicaméras de visionnement de caméra unique et d'affichage surround, et les paramètres de données d'entrée de plusieurs caméras peuvent être obtenus par le pointeur suivant

<!-- Source EN PDF p.15, block 104 -->

Le type de données de statistiques matérielles de l'image est Aec_Stat_Res_t, le type de données d'information sur l'exposition est RkAiqExpParamComb_t, et la description du type de données est détaillée dans le document Rockchip_Development_Guide_ISP30

<!-- Source EN PDF p.15, block 105 -->

RK_AIQ_MAX_HDR_FRAME indique que RK supporte jusqu'à 3 cadres de HDR

<!-- Source EN PDF p.16, block 106 -->

#### 2.1.6 Paramètres de résultat de l'algorithme de sortie {#216-output-algorithm-result-parameters}

<!-- Source EN PDF p.16, block 107 -->

Description

<!-- Source EN PDF p.16, block 108 -->

Les paramètres de sortie AE tiers comprennent les paramètres d'exposition, les paramètres matériels, etc., et sont compatibles avec les applications de visionnement surround et caméra unique

<!-- Source EN PDF p.16, block 109 -->

Définition

<!-- Source EN PDF p.16, block 110 -->

```text
#define RK_AIQ_MAX_HDR_FRAME (3)
typedef struct rk_aiq_i2c_data_s {
    bool bValid;
    unsigned int nNumRegs;
    unsigned int* pRegAddr;
    unsigned int* pRegValue;
    unsigned int* pDelayFrames;
} rk_aiq_i2c_data_t;
typedef struct rk_aiq_customeAe_results_singel_s
{
    //exposure result (including:reg value & real value)
    RkAiqExpParamComb_t linear_exp;
    RkAiqExpParamComb_t hdr_exp[RK_AIQ_MAX_HDR_FRAME];
    rk_aiq_i2c_data_t exp_i2c_params;
    //hw result
    struct window meas_win;
    unsigned char meas_weight[15 * 15];
    struct rk_aiq_customeAe_results_singel_s* next; // for surround view(multiple
cams)
} rk_aiq_customeAe_results_single_t;
typedef struct rk_aiq_customeAe_results_s
{
    //exposure result (including:reg value & real value)
    RkAiqExpParamComb_t linear_exp;
    RkAiqExpParamComb_t hdr_exp[RK_AIQ_MAX_HDR_FRAME];
    rk_aiq_i2c_data_t exp_i2c_params;
    //hw result
    struct window meas_win;
    unsigned char meas_weight[15 * 15];
    RkAiqIrisParamComb_t Iris;
    uint32_t frame_length_lines;
    bool is_longfrm_mode;
    struct rk_aiq_customeAe_results_singel_s* next; // for surround view(multiple
cams)
} rk_aiq_customeAe_results_t;
```

<!-- Source EN PDF p.16, block 111 -->

Membres

<!-- Source EN PDF p.17, block 112 -->

| Nom du membre | Enfants membres | Descriptif |
|---|---|---|
| linear_exp | exp_real_params exp_sensor_params | Paramètres d'exposition en mode linéaire, contenant la valeur réelle d'exposition (exp_real_params) et la valeur enregistrée au format RK (exp_sensor_params) |
| hdr_exp[RK_AIQ_MAX_HDR_FRAME] | exp_real_params exp_sensor_params | Les paramètres d'exposition en mode HDR comprennent la valeur réelle de l'exposition (exp_real_params) et la valeur de registre du format RK (exp_sensor_params), où 0~2 représente les paramètres d'exposition des cadres courts, moyens et longs, respectivement, pour le calcul du cadre HDR2, 0 et 1 éléments sont valides, pour le calcul du cadre HDR3, 0-2 sont valides |
| exp_i2c_params | bValid nNumRegs pRegAddr pRegValue pDelayFrames | Le paramètre valeur de registre i2c est défini avec le paramètre exp_i2c_params lorsque bValid est vrai, et le paramètre linear_exp ou hdr_ ci-dessus lorsque bValid est faux Le paramètre valeur de registre au format RK dans exp est utilisé pour définir le registre |
| frame_length_lines |  | La valeur VTS du capteur, qui est liée au réglage de la vitesse de l'image |
| is_longfrm_mode |  | Mode frame long active bit true: active le mode frame long; false: Éteignez le mode frame long, ce paramètre n'est valable qu'en mode HDR |
| Iris | Les | Paramètres de réglage d'ouverture, y compris les paramètres d'ouverture P et d'ouverture DC |
| meas_win | h_offs v_offs h_size v_size | Le paramètre de la zone de la fenêtre des statistiques matérielles h/v_offs indique le décalage horizontal et vertical du sommet supérieur gauche de la fenêtre par rapport au sommet supérieur gauche de la zone photosensible. h/v_size indique les dimensions de la fenêtre dans les directions horizontale et verticale, respectivement |
| meas_weight |  | Paramètres de poids statistique matériels, y compris les paramètres de poids 15X15, la plage de valeurs est de 0~32 |
| suivant |  | Pour les applications non-surround view, le pointeur doit être vide; En regardant autour de l'application, si plusieurs caméras doivent définir le même résultat algorithme, le pointeur doit être vide, seuls les membres du rk_aiq_customeAe_results_t doivent être définis, et toutes les caméras utilisent le résultat algorithme dans le rk_aiq_customeAe_results_t comme résultat final; Si plusieurs caméras doivent définir différents résultats algorithme, l'utilisateur doit demander la mémoire du pointeur suivant et ajouter le résultat algorithme de la prochaine caméra |

<!-- Source EN PDF p.18, block 114 -->

Précautions

<!-- Source EN PDF p.18, block 115 -->

Résultats d'algorithmes de sortie, compatibles avec les applications monocaméra et les applications multicameras surround. Dans les applications multicameras surround, il peut être compatible avec les résultats d'algorithmes uniques et les résultats de plusieurs algorithmes.

<!-- Source EN PDF p.18, block 116 -->

meas_win les paramètres de zone de fenêtre pour les statistiques matérielles AE, les statistiques matérielles (vitesse de la lumière, histogramme) vont s'étendre en fonction de la zone de fenêtre. Pour les applications d'exposition multi-images HDR, la fenêtre de statistiques matérielles est la même par défaut pour tous les cadres.

<!-- Source EN PDF p.18, block 117 -->

meas_weight est le paramètre de poids requis pour les statistiques histogrammes pondérées, généralement en accord avec le poids (poids logiciel) utilisé pour la moyenne pondérée de luminance pondérée en tuiles

<!-- Source EN PDF p.18, block 118 -->

Lors de la configuration de l'exposition, vous devez configurer la valeur réelle d'exposition et la valeur de registre correspondante. La valeur réelle d'exposition comprend : le temps d'exposition (unité : secondes), le gain d'exposition (unité : multiple), l'état DCG (0:LCG, 1:HCG), pour d'autres modules d'algorithmes; La valeur de registre d'exposition est la valeur de registre qui s'interface avec le capteur et prend en charge le format RK et les formats tiers.

<!-- Source EN PDF p.18, block 119 -->

Lors de la mise en place de la valeur du registre d'exposition, le format RK et le format tiers sont pris en charge. La valeur du fichier RK n'a pas besoin d'être définie par le client, et elle est convertie en interne selon la valeur réelle de l'exposition, et la valeur bValid dans le format exp_i2c_params est requise pour être fausse; les formats tiers exigent que l'utilisateur définisse la valeur du registre et l'adresse correspondante, et que la valeur bValid dans le exp_i2c_params soit vraie.

<!-- Source EN PDF p.18, block 120 -->

Pour les applications de vision surround, si toutes les caméras en vue surround doivent définir les mêmes valeurs d'exposition et de matériel, ne régler que les paramètres du rk_aiq_customeAe_results_t, le pointeur suivant est vide; Si chaque caméra dans la vue surround doit définir différentes expositions et matériel, vous devez définir les valeurs de résultat dans l'ordre, attribuer la mémoire au pointeur suivant pour pointer vers le résultat de l'algorithme de caméra suivant. Il faut noter qu'il y a des différences entre rk_aiq_customeAe_results_t et les paramètres du rk_aiq_customeAe_results_single_t, le premier a plus de paramètres de résultat individuels que les deux, qui est un paramètre public et toutes les caméras sont définies à la même valeur par défaut.

<!-- Source EN PDF p.19, block 121 -->

Le type de données de statistiques matérielles pour l'image est Aec_Stat_Res_t, le type de données d'information d'exposition RK est RkAiqExpParamComb_t et le type de données de paramètre d'ouverture RK est RkAiqIrisParamComb_t. Pour plus de détails sur les types de données ci-dessus, voir le document Rockchip_Development_Guide_ISP30.

<!-- Source EN PDF p.19, block 122 -->

### 2.2 Enregistrement des algorithmes AWB {#22-awb-algorithm-registration}

<!-- Source EN PDF p.19, block 123 -->

L'algorithme RK AWB implémente une fonction d'enregistrement rk_aiq_uapi_customAWB_register, et l'utilisateur appelle la fonction d'enregistrement pour enregistrer l'algorithme personnalisé AWB avec le ISP, l'exemple est similaire à l'enregistrement de la bibliothèque de l'algorithme AE, et l'algorithme personnalisé AWB est activé par le rk_aiq_uapi_customAWB_enable.

<!-- Source EN PDF p.19, block 124 -->

Remarque : Pour une transplantation sans heurt, il est recommandé de revoir :

<!-- Source EN PDF p.19, block 125 -->

(1) Le contenu suivant du document "Rockchip_Color_Optimization_Guide",

<!-- Source EN PDF p.19, block 126 -->

a) Contenu de la section "2 AWB/2.1 Description de la fonction" et contenu du diagramme de flux AWB

<!-- Source EN PDF p.19, block 127 -->

b) Diagramme de flux de détection des points blancs AWB dans la section «2 AWB/2.2 Processus de détection des points blancs pour les paramètres clés/logiciels»

<!-- Source EN PDF p.19, block 128 -->

(2) Section «Statistiques / Types de données / rk_aiq_isp_awb_stats2_v3x_t» de Rockchip_Development_Guide_ISP30

<!-- Source EN PDF p.19, block 129 -->

#### 2.2.1 API {#221-api}

<!-- Source EN PDF p.19, block 130 -->

##### 2.2.1.1 rk_aiq_uapi_customAWB_register {#2211-rk_aiq_uapi_customawb_register}

<!-- Source EN PDF p.19, block 131 -->

Description Exclusivité de l'enregistrement d'algorithme AWB personnalisé.

<!-- Source EN PDF p.19, block 132 -->

-Grammar

<!-- Source EN PDF p.19, block 133 -->

```text
XCamReturn
rk_aiq_uapi_customAWB_register(const rk_aiq_sys_ctx_t* ctx,
rk_aiq_customeAwb_cbs_t* cbs);
```

<!-- Source EN PDF p.19, block 134 -->

-Paramètres

<!-- Source EN PDF p.19, block 135 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| Cbs | Pour la fonction callback enregistrée par l'algorithme AWB personnalisé avec la bibliothèque ISP, reportez-vous à la description de structure rk_aiq_customeAwb_cbs_t ci-dessous Entrée |  |

<!-- Source EN PDF p.19, block 136 -->

Valeur de retour

<!-- Source EN PDF p.20, block 137 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.20, block 138 -->

Remarque

<!-- Source EN PDF p.20, block 139 -->

Vous devez d'abord appeler rk_aiq_uapi_sysctl_init pour initialiser le pointeur de contexte AIQ ctx.

<!-- Source EN PDF p.20, block 140 -->

[Exigences]

<!-- Source EN PDF p.20, block 141 -->

En-tête : rk_aiq_user_api_custom_awb.h

<!-- Source EN PDF p.20, block 142 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.20, block 143 -->

##### 2.2.1.2 rk_aiq_uapi_customAWB_enable {#2212-rk_aiq_uapi_customawb_enable}

<!-- Source EN PDF p.20, block 144 -->

Description Exclusivité de l'algorithme AWB personnalisé activé.

<!-- Source EN PDF p.20, block 145 -->

-Grammar

<!-- Source EN PDF p.20, block 146 -->

```text
XCamReturn
rk_aiq_uapi_customAWB_enable(const rk_aiq_sys_ctx_t* ctx, bool enable);
```

<!-- Source EN PDF p.20, block 147 -->

-Paramètres

<!-- Source EN PDF p.20, block 148 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |
| activer | Valeur de commutation de l'option AWB personnalisée: true / false par défaut: false | Entrée |

<!-- Source EN PDF p.20, block 149 -->

Valeur de retour

<!-- Source EN PDF p.20, block 150 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.20, block 151 -->

Remarque

<!-- Source EN PDF p.20, block 152 -->

Appelé après que rk_aiq_uapi_customAWB_register ait terminé l'enregistrement de l'algorithme personnalisé AWB.

<!-- Source EN PDF p.20, block 153 -->

[Exigences]

<!-- Source EN PDF p.20, block 154 -->

En-tête : rk_aiq_user_api_custom_awb.h

<!-- Source EN PDF p.20, block 155 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.21, block 156 -->

##### 2.2.1.3 rk_aiq_uapi_customAWB_unRegister {#2213-rk_aiq_uapi_customawb_unregister}

<!-- Source EN PDF p.21, block 157 -->

Description .Découvrez l'algorithme AWB personnalisé.

<!-- Source EN PDF p.21, block 158 -->

-Grammar

<!-- Source EN PDF p.21, block 159 -->

```text
XCamReturn
rk_aiq_uapi_customAWB_unRegister(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.21, block 160 -->

-Paramètres

<!-- Source EN PDF p.21, block 161 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| Ctx | Pointeur de contexte AIQ | Entrée |

<!-- Source EN PDF p.21, block 162 -->

Valeur de retour

<!-- Source EN PDF p.21, block 163 -->

| Valeur de retour | Descriptif |
|---|---|
| 0 | Succès |
| Non-0 | Défaut, voir la table de code d'erreur |

<!-- Source EN PDF p.21, block 164 -->

Remarque

<!-- Source EN PDF p.21, block 165 -->

Appelé après que rk_aiq_uapi_customAWB_register ait terminé l'enregistrement de l'algorithme personnalisé AWB.

<!-- Source EN PDF p.21, block 166 -->

[Exigences]

<!-- Source EN PDF p.21, block 167 -->

En-tête : rk_aiq_user_api_custom_awb.h

<!-- Source EN PDF p.21, block 168 -->

Fichier bibliothèque : librkaiq.so

<!-- Source EN PDF p.21, block 169 -->

#### 2.2.2 Types de données {#222-data-types}

<!-- Source EN PDF p.21, block 170 -->

##### 2.2.2.1 Une fonction de rappel enregistrée dans la bibliothèque des FSI {#2221-a-callback-function-registered-with-the-isp-library}

<!-- Source EN PDF p.21, block 171 -->

###### 2.2.2.1.1 rk_aiq_customeAwb_cbs_t {#22211-rk_aiq_customeawb_cbs_t}

<!-- Source EN PDF p.21, block 172 -->

Description Définition de la fonction callback que l'algorithme AWB personnalisé enregistre avec la bibliothèque ISP.

<!-- Source EN PDF p.21, block 173 -->

Définition

<!-- Source EN PDF p.22, block 174 -->

```text
typedef struct rk_aiq_customeAwb_cbs_s
{
    int32_t (*pfn_awb_init)(void* ctx);
    int32_t (*pfn_awb_run)(void* ctx, const rk_aiq_customAwb_stats_t* pstAwbInfo,
rk_aiq_customeAwb_results_t* pstAwbResult);
    int32_t (*pfn_awb_run)(void* ctx, uint32_t u32Cmd, void *pValue);
    int32_t (*pfn_awb_exit)(void* ctx);
} rk_aiq_customeAwb_cbs_t;
```

<!-- Source EN PDF p.22, block 175 -->

Membre

<!-- Source EN PDF p.22, block 176 -->

| Nom du membre | Descriptif |
|---|---|
| pfn_awb_init | Après l'initialisation , la première initialisation est appelée par la fonction AwbDemoPrepare |
| pfn_awb_ctrl | Les pointeurs de fonction de rappel qui contrôlent l'état interne de Custom AWB ne sont pas actuellement pris en charge. |
| pfn_awb_run | Consultez les instructions ci-dessous pour le pointeur de fonction de rappel rk_aiq_customAwb_stats_t et rk_aiq_customeAwb_results_t pour exécuter Custom AWB. Si pstAwbResult==nullptr est représenté comme initialisation, il est utilisé pour configurer le pstAwbResult à l'initialisation, sinon vous devez implémenter la fonction de calcul de pstAwbResult basé sur les statistiques pstAwbInfo. Si c'est le mode de vue surround, et que tous les paramètres de configuration de la caméra sont les mêmes, vous pouvez l'implémenter comme décrit ci-dessus, sinon vous devez configurer pstAwbResult- >next (correspondant à la première caméra), pstAwbResult->next->next (correspondant à la deuxième caméra) et tous les appareils (Note : pstAwbResult correspond à la configuration de la 0ème caméra). |
| pfn_awb_exit | La mémoire demandée, etc. est appelée par AwbDemoDestroyCtx |

<!-- Source EN PDF p.22, block 177 -->

Remarque

<!-- Source EN PDF p.22, block 178 -->

Les utilisateurs doivent implémenter les fonctions de rappel ci-dessus dans la bibliothèque AWB personnalisée.

<!-- Source EN PDF p.22, block 179 -->

pfn_awb_run implémente le pseudocode dans les fonctions custom_awb_run qui peuvent être référées à third_party_awb_algo.cpp

<!-- Source EN PDF p.22, block 180 -->

##### 2.2.2.2 Statistiques {#2222-statistics}

<!-- Source EN PDF p.22, block 181 -->

###### 2.2.2.2.1 rk_aiq_customAwb_stats_t {#22221-rk_aiq_customawb_stats_t}

<!-- Source EN PDF p.22, block 182 -->

Description Définition des statistiques matérielles de balance blanche obtenues par l'algorithme personnalisé AWB.

<!-- Source EN PDF p.22, block 183 -->

Définition

<!-- Source EN PDF p.23, block 184 -->

```text
typedef struct rk_aiq_customAwb_stats_s
{
    rk_aiq_awb_stat_wp_res_light_v201_t light[RK_AIQ_AWB_MAX_WHITEREGIONS_NUM];
    int WpNo2[RK_AIQ_AWB_MAX_WHITEREGIONS_NUM];
    rk_aiq_awb_stat_blk_res_v201_t blockResult[RK_AIQ_AWB_GRID_NUM_TOTAL];
    rk_aiq_awb_stat_wp_res_light_v201_t multiwindowLightResult[4];
    rk_aiq_awb_stat_wp_res_v201_t
excWpRangeResult[RK_AIQ_AWB_STAT_WP_RANGE_NUM_V201];
    unsigned int WpNoHist[RK_AIQ_AWB_WP_HIST_BIN_NUM];
    struct rk_aiq_customAwb_stats_s* next;
} rk_aiq_customAwb_stats_t;
```

<!-- Source EN PDF p.23, block 185 -->

Membre

<!-- Source EN PDF p.23, block 186 -->

| Nom du membre | Descriptif |
|---|---|
| Lumière | Statistiques en points blancs pour différentes sources lumineuses sous la fenêtre principale, jusqu'à RK_AIQ_AWB_MAX_WHITEREGIONS_NUM sources lumineuses. |
| Numéro de code | Le nombre de points blancs à l'intersection du domaine XY et du domaine UV sous différentes sources de lumière dans la fenêtre principale, sans décimales. |
| blockResult | L'image d'accumulation RGB pour chaque bloc est également carrelée dans un total de 15x15 (RK_AIQ_AWB_GRID_NUM_TOTAL) blocs. |
| multiwindowLightResult | Statistiques en points blancs sous différentes sources lumineuses dans plusieurs sous-fenêtres (seulement les 4 premières sources lumineuses sont enregistrées, toutes les sources lumineuses peuvent être enregistrées par la méthode du multiplexage de division temporelle), jusqu'à 4 sous-fenêtres. |
| excWpRangeResult | Statistiques des points qui tombent dans la région excludeWpRange (seulement les quatre premières régions de excludeWpRange sont enregistrées), jusqu'à 4 régions. |
| C'est pas vrai. | Le nombre de points blancs par bac dans l'histogramme point blanc, pas de décimales; La valeur du point blanc de la boîte XY ou de la boîte en XY est déterminée par le registre xyRangeTypeForWpHist. |
| suivant | Utile uniquement dans les applications multicaméras surround, le pointeur pointe vers les statistiques matérielles de balance blanche de la prochaine caméra. |

<!-- Source EN PDF p.23, block 187 -->

Remarque

<!-- Source EN PDF p.23, block 188 -->

Pour plus de détails sur chaque membre, consultez la section « Statistiques/Types de données » de Rockchip_Development_Guide_ISP30 rk_aiq_isp_awb_stats2_v3x_t Définition des membres de structure.

<!-- Source EN PDF p.24, block 189 -->

##### 2.2.2.3 Résultat de l ' opération {#2223-the-result-of-the-operation}

<!-- Source EN PDF p.24, block 190 -->

###### 2.2.2.3.1 rk_aiq_customeAwb_results_t {#22231-rk_aiq_customeawb_results_t}

<!-- Source EN PDF p.24, block 191 -->

-Description -Définissez les paramètres de configuration et les résultats de calcul de l'algorithme AWB personnalisé.

<!-- Source EN PDF p.24, block 192 -->

Définition

<!-- Source EN PDF p.24, block 193 -->

```text
typedef struct rk_aiq_customeAwb_results_s
{
    bool IsConverged; true: converged; false: not converged
    rk_aiq_wb_gain_t awb_gain_algo;
    float awb_smooth_factor;
    rk_aiq_customAwb_hw_cfg_t awbHwConfig;
    rk_aiq_customeAwb_single_results_t *next;//defalut vaue is nullptr,which means all cameras with the same cfg;
} rk_aiq_customeAwb_results_t;
```

<!-- Source EN PDF p.24, block 194 -->

Membre

<!-- Source EN PDF p.25, block 195 -->

| Nom du membre | Descriptif |
|---|---|
| Est-ce que c'est convergé? | caractériser si le courant AWBgain converge; true converged, false unconverged; Valeur par défaut: false; Doit être configuré. |
| awb_gain_algo | Le gain des canaux de couleur R, GR, GB, B dérivés par l'algorithme personnalisé AWB; Valeur par défaut : {1.0, 1.0, 1.0, 1.0}, aucune correction de la balance blanche; Doit être configuré. |
| awb_smooth_factor | Le facteur de lissage inter-cadres fourni au CCM et au LSC, avec des valeurs plus grandes et des poids plus petits pour le cadre actuel; plage de valeurs : [0,1]; Valeur par défaut : 0,5; peut être laissé non configuré. |
| awbHwConfig | Paramètres de configuration matérielle pour l'algorithme personnalisé AWB; La plupart des paramètres et des paramètres liés au module doivent être configurés correctement, et d'autres paramètres ont été configurés avec des valeurs par défaut, qui ne peuvent pas être mises à jour; Voir la description de structure rk_aiq_customAwb_hw_cfg_t ci-dessous pour plus de détails. |
| suivant | Pas besoin de s'inquiéter de visionnement non-surround. Si plusieurs caméras doivent définir le même résultat algorithme, le pointeur doit être vide, et toutes les caméras utilisent le résultat algorithme en rk_aiq_customeAwb_results_t comme résultat final, si plusieurs caméras doivent définir différents résultats de membres rk_aiq_customeAwb_single_results_t, l'utilisateur doit appliquer pour la mémoire de pointeur suivant, ajouter le résultat rk_aiq_customeAwb_single_results_t de la prochaine caméra, alors la valeur de membre correspondant à la suivante remplacera la valeur de membre dans rk_aiq_customeAwb_results_t. Les définitions de rk_aiq_customeAwb_single_results_t sont décrites ci-dessous. |

<!-- Source EN PDF p.25, block 196 -->

###### 2.2.2.3.2 rk_aiq_customeAwb_single_results_t {#22232-rk_aiq_customeawb_single_results_t}

<!-- Source EN PDF p.25, block 197 -->

-Description -Définition des paramètres de configuration et des résultats de calcul de chaque caméra dans le mode de vue surround de l'algorithme AWB personnalisé, et la vue non-surround n'ont pas besoin de prendre soin

<!-- Source EN PDF p.25, block 198 -->

Définition

<!-- Source EN PDF p.25, block 199 -->

```text
typedef struct rk_aiq_customeAwb_single_results_s
{
    rk_aiq_wb_gain_t awb_gain_algo;//for each camera
    rk_aiq_customAwb_single_hw_cfg_t awbHwConfig;//for each camera
    struct rk_aiq_customeAwb_single_results_s *next;
} rk_aiq_customeAwb_single_results_t;
```

<!-- Source EN PDF p.25, block 200 -->

Membre

<!-- Source EN PDF p.26, block 201 -->

| Nom du membre | Descriptif |
|---|---|
| awb_gain_algo | Signification du membre awb_gain_algo dans le même rk_aiq_customeAwb_results_s |
| awbHwConfig | Ce membre de structure a la même signification que le membre ayant le même nom dans la structure awbHwConfig dans la structure rk_aiq_customeAwb_results_s |
| suivant | Inutile, signification d'un membre suivant dans le même rk_aiq_customeAwb_results_s |

<!-- Source EN PDF p.26, block 202 -->

###### 2.2.2.3.3 rk_aiq_wb_gain_t {#22233-rk_aiq_wb_gain_t}

<!-- Source EN PDF p.26, block 203 -->

Voir la définition de l'élément Rockchip_Development_Guide_ISP32 "AWB/Function-Level API/Data Type" de la section rk_aiq_wb_gain_t.

<!-- Source EN PDF p.26, block 204 -->

###### 2.2.2.3.4 rk_aiq_customAwb_hw_cfg_t {#22234-rk_aiq_customawb_hw_cfg_t}

<!-- Source EN PDF p.26, block 205 -->

Description Définition des paramètres de configuration matérielle pour l'algorithme AWB personnalisé, configuration multi-fenêtres de fenêtre principale, sélection statistique des cadres, etc.

<!-- Source EN PDF p.26, block 206 -->

Définition

<!-- Source EN PDF p.26, block 207 -->

```text
typedef struct rk_aiq_customAwb_hw_cfg_s {
    bool awbEnable;
    bool lscBypEnable;
    uint8_t frameChoose;
    unsigned short windowSet[4];
    unsigned char lightNum;
    unsigned short maxR;
    unsigned short minR;
    unsigned short maxG;
    unsigned short minG;
    unsigned short maxB;
    unsigned short minB;
    unsigned short maxY;
    unsigned short minY;
    bool uvDetectionEnable;
    rk_aiq_awb_uv_range_para_t uvRange_param[RK_AIQ_AWB_MAX_WHITEREGIONS_NUM];
    bool xyDetectionEnable;
    rk_aiq_rgb2xy_para_t rgb2xy_param;
    rk_aiq_awb_xy_range_para_t xyRange_param[RK_AIQ_AWB_MAX_WHITEREGIONS_NUM];
    bool threeDyuvEnable;
    unsigned short threeDyuvIllu[RK_AIQ_AWB_YUV_LS_PARA_NUM];
    short icrgb2RYuv_matrix[12];
    rk_aiq_awb_rt3dyuv_range_para_t
ic3Dyuv2Range_param[RK_AIQ_AWB_YUV_LS_PARA_NUM];
    bool multiwindow_en;
    unsigned short multiwindow[RK_AIQ_AWB_MULTIWINDOW_NUM_V201][4];
} rk_aiq_customAwb_hw_cfg_t;
```

<!-- Source EN PDF p.26, block 208 -->

Membre

<!-- Source EN PDF p.27, block 209 -->

| Nom du membre | Descriptif |
|---|---|
| awbEnable | Les statistiques AWB permettent l'interrupteur; true activé, false non activé; Valeur par défaut: true. |
| lscBypEnable | LSC bypass active le commutateur pour la voie statistique AWB : true activé (sans LSC), false non activé (via LSC), valeur par défaut : false. |
| frameChoose | Le cadre d'entrée des statistiques matérielles AWB peut être sélectionné dans la plage de valeurs de {0,1,2}, ce qui signifie des images courtes, moyennes et longues, respectivement, et la valeur par défaut est 0 en mode linéaire et 1 en mode large gamme dynamique. |
| windowSet | Configuration de la fenêtre principale des statistiques AWB; windowSet=[h_offset,v_offset,h_size,v_size],h: horizontale, v: verticale; Plage de valeurs: [0x0, 0xfff]; h_size* v_size doit être inférieure à 5120*2880; valeur par défaut: {0, 0, RawWidth, RawHeight}, fenêtre pleine, si vous ne changez pas la fenêtre, aucune configuration n'est requise. |
| lightNum | Le nombre de sources lumineuses à compter, la plage de valeurs : [0, 7] et la valeur par défaut : 7. Il doit être configuré en fonction du nombre de sources lumineuses utilisées lors de l'étalonnage, et l'outil d'étalonnage sera utilisé. |
| maxR | Lorsque le domaine RGB compte des informations de point blanc, la limite supérieure du canal R détecté par détection de point blanc; plage de valeurs : [0x0, 0xff]; valeur par défaut : 230. |
| minR | Lorsque le domaine RGB compte les informations de point blanc, la limite inférieure du canal R pour la détection de point blanc; plage de valeurs : [0x0, 0xff]; valeur par défaut : 3. |
| maxG | Lorsque le domaine RGB compte les informations de point blanc, la limite supérieure du canal G détectée par la plage de valeur de point blanc : [0x0, 0xff] ; valeur par défaut : 230. |
| minG | Lorsque le domaine RGB compte les informations de point blanc, la limite inférieure du canal G de détection de point blanc; plage de valeurs : [0x0, 0xff]; valeur par défaut : 3. |
| maxB | Lorsque le domaine RGB compte les informations de point blanc, la limite supérieure du canal B de détection de point blanc; plage de valeurs : [0x0, 0xff]; valeur par défaut : 230. |
| minB | Lorsque le domaine RGB compte les informations de point blanc, la limite inférieure du canal B de détection de point blanc; plage de valeurs : [0x0, 0xff]; valeur par défaut : 3. |
| maxY | Lorsque le domaine RGB compte les informations de point blanc, la limite supérieure du canal Y détectée par la plage de valeur de point blanc; [0x0, 0xff]; valeur par défaut: 230. |
| minY | Lorsque le domaine RGB compte les informations de point blanc, la limite inférieure du canal Y de détection de point blanc; plage de valeurs : [0x0, 0xff]; valeur par défaut : 3. |
| uvDetectionEnable | La détection de points blancs du domaine UV permet l'interrupteur, true activé (les points dans la plage de points blancs du domaine UV sont des points blancs), false n'est pas activé (tous les points sont des points blancs), valeur par défaut : true. |
| uvRange_param | Le paramètre limite de zone de tache blanche quadrilatérale du domaine UV prend en charge jusqu'à 7 sources lumineuses, et le paramètre lié au module doit être configuré correctement lorsque uvDetectionEnable est réglé à la taille, et les paramètres non spécifiés peuvent être obtenus par l'outil d'étalonnage, voir la description de structure rk_aiq_awb_uv_range_para_t ci-dessous. |
| xyDetectionEnable | La détection de points blancs du domaine XY permet l'interrupteur, true activé (les points dans l'intervalle de points blancs du domaine XY sont des points blancs), false n'est pas activé (tous les sommets sont des points blancs), valeur par défaut : true. |
| rgb2xy_param | Les paramètres de conversion de domaine RGB en domaine XY, liés au module, doivent être configurés correctement lorsque xyDetectionEnable est vrai, et les paramètres non spécifiés qui peuvent être obtenus à partir de l'outil d'étalonnage sont décrits dans la description de structure rk_aiq_rgb2xy_para_t ci-dessous. |
| xyRange_param | Le paramètre limite de zone de points blancs quadrilatéral XY prend en charge jusqu'à 7 sources lumineuses, et le module doit être configuré correctement lorsque xyDetectionEnable est vrai, et les paramètres non spécifiés peuvent être obtenus par l'outil d'étalonnage, voir la description de structure rk_aiq_awb_xy_range_para_t ci-dessous. |
| threeDyuvEnable | YUV domaine de détection de points blancs activer interrupteur, true activé, false non activé, valeur par défaut: true. |
| threeDyuvIllu | La plage de valeurs est [0, 7], 7 indique que la détection de points blancs YUV est désactivée (tous les points sont des points blancs), et d'autres chiffres indiquent que la source lumineuse correspondante est activée, et la valeur par défaut est {7, 7, 7}. |
| icrgb2RYuv_matrix | Les paramètres de la matrice de rotation de domaine RGB à YUV; liés au module, lorsque threeDyuvEnable et turethreeDyuvIllu ne sont pas 7, ils doivent être configurés correctement; Plage de valeurs: la dernière colonne [-2^12,2^12-1], le reste des paramètres [-2^9,2^9-1] peut être obtenu par l'outil d'étalonnage sans points fixes; |
| ic3Dyuv2Range_param | Les paramètres de limite de points blancs du domaine YUV, liés au module, lorsque threeDyuvEnable et turethreeDyuvIllu ne sont pas 7, doivent être configurés correctement, les paramètres non spécifiés peuvent être obtenus par l'outil d'indexation, voir la description de structure rk_aiq_awb_rt3dyuv_range_para_t pour plus de détails. |
| multiwindow_en | Les statistiques multi-fenêtres AWB permettent l'interrupteur; true activé, false non activé; valeur par défaut: false. |
| multifenêtre | Configuration multi-fenêtres AWB, support jusqu'à 4 fenêtres, multi-fenêtre[i]= [h_offset,v_offset,h_size,v_size], h: horizontale, v: verticale; plage de valeurs: [0x0, 0xfff]. |
| excludeWpRange | Un maximum de 7 intervalles de points blancs ou non blancs peut être configuré dans le domaine UV ou XY, dont les 4 premiers peuvent être configurés avec des intervalles de points blancs supplémentaires, qui sont liés au module. Voir la description de structure rk_aiq_awb_exc_range_v201_t ci-dessous |
| wpDiffWeiEnable | La configuration de réglage du poids de luminosité du point blanc permet le commutateur, true permet, false n'est pas activé, et la valeur par défaut est fausse. |
| wpDiffwei_y | L'intervalle de luminance de l'histogramme de luminance à point blanc a un total de 9 paramètres, et la plage de valeurs: [0x0, 0xff]. wpDiffwei_y L'intervalle adjacent doit être de la puissance de 2. |
| wpDiffwei_w | wpDiffwei_y Le poids de chaque vertex, la plage de valeurs : [0, 31], 5 décimales, la valeur par défaut : 31. |
| xyRangeTypeForWpHist | Sélectionnez si les statistiques de l'histogramme de luminosité du point blanc sont dans la grande boîte ou la boîte centrale, et la plage de valeurs est RK_AIQ_AWB_XY_TYPE_NORMAL_V201 ou RK_AIQ_AWB_XY_TYPE_BIG_V201, ce qui indique que la boîte centrale et la grande boîte sont sélectionnées, respectivement, et la valeur par défaut est RK_AIQ_AWB_XY_TYPE_NORMAL_V201. |
| blkWeightEn | La configuration du poids de bloc permet l'interrupteur;rue activé, false non activé;valeur par défaut: false. |
| blkWeight | Poids du bloc: plage de valeurs: [0,63], 6 décimales. |
| blkMeasureMode | Il est utilisé pour sélectionner si le point blanc ou tous les points sont comptés dans le bloc, et la plage de valeur est RK_AIQ_AWB_BLK_STAT_MODE_ALL_V201 ou RK_AIQ_AWB_BLK_STAT_MODE_REALWP_V201, ce qui indique que tous les points du bloc et seul le point blanc dans le bloc participent aux statistiques, et la valeur par défaut est RK_AIQ_AWB_BLK_STAT_MODE_ALL_V201. |
| xyRangeTypeForBlkStatistics | Il est utilisé pour sélectionner si le point blanc du bloc est grand ou moyen (cette configuration n'a de sens que lorsque blkMeasureMode est RK_AIQ_AWB_BLK_STAT_MODE_REALWP_V201), et la plage de valeurs est RK_AIQ_AWB_XY_TYPE_NORMAL_V201 ou RK_AIQ_AWB_XY_TYPE_BIG_V201, qui représente la Région Normale et Big, respectivement; Par défaut: RK_AIQ_AWB_XY_TYPE_NORMAL_V201. |
| illIdxForBlkStatistics | Le point blanc de la source lumineuse utilisée pour sélectionner les statistiques (cette configuration n'a de sens que lorsque blkMeasureMode est RK_AIQ_AWB_BLK_STAT_MODE_REALWP_V201) peut être utilisé dans les valeurs suivantes: {RK_AIQ_AWB_BLK_STAT_REALWP_ILL0, RK_AIQ_AWB_BLK_STAT_REALWP_ILL1, RK_AIQ_AWB_BLK_STAT_REALWP_ILL2, RK_AIQ_AWB_BLK_STAT_REALWP_ILL3, RK_AIQ_AWB_BLK_STAT_REALWP_ILL4, RK_AIQ_AWB_BLK_STAT_REALWP_ILL5, RK_AIQ_AWB_BLK_STAT_REALWP_ILL6, RK_AIQ_AWB_BLK_STAT_REALWP_ALL}; |

<!-- Source EN PDF p.29, block 212 -->

Remarque

<!-- Source EN PDF p.29, block 213 -->

Notez que les paramètres marqués en noir peuvent être configurés avec des valeurs par défaut

<!-- Source EN PDF p.29, block 214 -->

Pour une compréhension plus approfondie de ces paramètres, veuillez consulter les documents suivants dans le document Rockchip_Color_Optimization_Guide :

<!-- Source EN PDF p.29, block 215 -->

a) Contenu de la section "2 AWB/2.1 Description de la fonction" et contenu du diagramme de flux AWB

<!-- Source EN PDF p.29, block 216 -->

b) Diagramme de flux de détection des points blancs AWB dans la section «2 AWB/2.2 Processus de détection des points blancs pour les paramètres clés/logiciels»

<!-- Source EN PDF p.29, block 217 -->

###### 2.2.2.3.5 rk_aiq_customAwb_hw_cfg_t {#22235-rk_aiq_customawb_hw_cfg_t}

<!-- Source EN PDF p.29, block 218 -->

-Description -Définition de la configuration matérielle différenciée de chaque CAMEA en mode de vue surround, et la vue non-surround n'a pas besoin d'être concernée

<!-- Source EN PDF p.29, block 219 -->

Définition

<!-- Source EN PDF p.29, block 220 -->

```text
typedef struct rk_aiq_customAwb_single_hw_cfg_t {
    unsigned short windowSet[4];
    bool multiwindow_en;
    unsigned short multiwindow[RK_AIQ_AWB_MULTIWINDOW_NUM_V201][4];
    bool blkWeightEnable;
    unsigned char blkWeight[RK_AIQ_AWB_GRID_NUM_TOTAL];
} rk_aiq_customAwb_single_hw_cfg_t;
```

<!-- Source EN PDF p.29, block 221 -->

Membre

<!-- Source EN PDF p.29, block 222 -->

| Nom du membre | Descriptif |
|---|---|
| windowSet | La signification de windowSet dans le même rk_aiq_customAwb_hw_cfg_t |
| multiwindow_en | multiwindow_en signifiant dans le même rk_aiq_customAwb_hw_cfg_t |
| multifenêtre | La signification de multifenêtre dans le même rk_aiq_customAwb_hw_cfg_t |
| blkWeightEnable | Tongke_Ike_Kustomab_Hall_Cob_T-Bulkwertnabul sens |
| blkWeight | Tongke_Ike_Coustomab_Hall_Cove_Tur en Burkwaite sens |

<!-- Source EN PDF p.30, block 223 -->

###### 2.2.2.3.6 rk_aiq_awb_uv_range_para_t {#22236-rk_aiq_awb_uv_range_para_t}

<!-- Source EN PDF p.30, block 224 -->

-Illustrate -Définit les paramètres de restriction de zone de tache blanche quad du domaine UV pour l'algorithme AWB personnalisé

<!-- Source EN PDF p.30, block 225 -->

![Chiffre technique de la source anglaise, PDF p.30](/docs/rockchip-isp30-3a/assets/en-p30-figure1.webp)

* Chiffre technique de la source anglaise, PDF p.30.*

<!-- Source EN PDF p.30, block 226 -->

Définition

<!-- Source EN PDF p.30, block 227 -->

```text
typedef struct rk_aiq_awb_uv_range_para_s {
    unsigned short pu_region[5];
    unsigned short pv_region[5];
    int slope_inv[4];
} rk_aiq_awb_uv_range_para_t;
```

<!-- Source EN PDF p.30, block 228 -->

Membre

<!-- Source EN PDF p.30, block 229 -->

| Nom du membre | Descriptif |
|---|---|
| pu_region | Les coordonnées U de la zone de point blanc du domaine UV forment une boucle fermée, comme [u0, u1,u2, u3, u0], et la plage de valeurs est [0x0, 0x1ff], avec une décimale. |
| pv_region | La coordonnée V de la zone de tache blanche dans le domaine UV forme une boucle fermée, comme [v0, v1, v2, v3, v0], et la plage de valeurs est [0x0, 0x1ff], avec une décimale. |
| slope_inv | La pente réciproque des quatre côtés de la zone de tache blanche du domaine UV peut être prise à 10 décimales. |

<!-- Source EN PDF p.30, block 230 -->

Remarque

<!-- Source EN PDF p.30, block 231 -->

Paramètres fixes ou convertis basés sur la section de détecteur de points blancs du domaine AWB/UV du Rockchip_Color_Optimization_Guide_ISP30, qui sont obtenus par l'outil d'étalonnage

<!-- Source EN PDF p.30, block 232 -->

Pour les modules, uvDetectionEnable doit être configuré correctement lorsqu'il s'agit de

<!-- Source EN PDF p.30, block 233 -->

###### 2.2.2.3.7 rk_aiq_rgb2xy_para_t {#22237-rk_aiq_rgb2xy_para_t}

<!-- Source EN PDF p.30, block 234 -->

-Illustre -Définissez le domaine RGB en paramètres de conversion de domaine XY pour l'algorithme AWB personnalisé.

<!-- Source EN PDF p.30, block 235 -->

Définition

<!-- Source EN PDF p.31, block 236 -->

```text
typedef struct rk_aiq_rgb2xy_para_s {
    unsigned short pseudoLuminanceWeight[3];
    short rotationMat[9];
} rk_aiq_rgb2xy_para_t;
```

<!-- Source EN PDF p.31, block 237 -->

Membre

<!-- Source EN PDF p.31, block 238 -->

| Nom du membre | Descriptif |
|---|---|
| pseudoLuminanceWeight | RGB domaine en XY domaine de conversion paramètre: [0, 2^12-1], 12 décimales. |
| rotationMat | RGB domaine en XY domaine de conversion paramètre: [-2^14, 2^14-1], 12 décimales. |

<!-- Source EN PDF p.31, block 239 -->

Remarque

<!-- Source EN PDF p.31, block 240 -->

Sur la base de la section "AWB/RGB2XY" Rockchip_Color_Optimization_Guide_ISP30, les paramètres sont fixés et les paramètres sont obtenus par l'outil d'étalonnage

<!-- Source EN PDF p.31, block 241 -->

En ce qui concerne le module, lorsque xyDetectionEnable est réglé à ture, il doit être configuré correctement

<!-- Source EN PDF p.31, block 242 -->

###### 2.2.2.3.8 rk_aiq_awb_xy_range_para_t {#22238-rk_aiq_awb_xy_range_para_t}

<!-- Source EN PDF p.31, block 243 -->

-Illustrate -Définit le paramètre de restriction de zone de tache blanche quadrilatérale du domaine XY pour l'algorithme personnalisé AWB.

<!-- Source EN PDF p.31, block 244 -->

![Figure technique de la source anglaise, PDF p.31](/docs/rockchip-isp30-3a/assets/en-p31-figure1.webp)

* Chiffre technique tiré de la source anglaise, PDF p.31.*

<!-- Source EN PDF p.31, block 245 -->

Définition

<!-- Source EN PDF p.31, block 246 -->

```text
typedef struct rk_aiq_awb_xy_range_para_s {
    int NorrangeX[2];
    int NorrangeY[2];
    int SperangeX[2];
    int SperangeY[2];
    int SmalrangeX[2];
    int SmalrangeY[2];
} rk_aiq_awb_xy_range_para_t;
```

<!-- Source EN PDF p.31, block 247 -->

Membre

<!-- Source EN PDF p.32, block 248 -->

| Nom du membre | Descriptif |
|---|---|
| NorrangeX | Les coordonnées horizontales de début et de fin de l'intervalle de points blancs dans le champ XY [x0,00], la plage de valeurs: [-2^13, 2^13-1], 10 décimales. |
| Norrangé | Les coordonnées verticales de début et de fin de l'intervalle de points blancs dans le champ XY [y0,y1], la plage de valeurs: [-2^13, 2^13-1], 10 décimales. |
| SperangeX | Les coordonnées horizontales de début et de fin de l'intervalle de points blancs dans le domaine XY sont [x0,x1], et la plage de valeurs est [-2^13, 2^13-1], avec 10 décimales. |
| Spermey | Les coordonnées verticales de début et de fin de l'intervalle de points blancs dans le domaine XY sont [y0,y1], et la plage de valeurs est [-2^13, 2^13-1], avec 10 décimales. |
| SmalrangeX | Les coordonnées horizontales de début et de fin de l'intervalle de points blancs dans la zone de champ XY [x0,00] ne sont pas prises en charge dans la version actuelle, et la plage de valeurs est [-2^13, 2^13-1], avec 10 décimales. |
| Maladroit | Les coordonnées verticales de début et de fin de l'intervalle de points blancs dans la zone de champ XY [y0,y1] ne sont pas prises en charge dans la version actuelle, et la plage de valeurs est [-2^13, 2^13-1], avec 10 décimales. |

<!-- Source EN PDF p.32, block 249 -->

Remarques

<!-- Source EN PDF p.32, block 250 -->

Basé sur les paramètres en points fixes de la section "détecteur de points blancs du domaine AB/XY" de la Rockchip_Color_Optimization_Guide_ISP30, qui sont obtenus par l'outil d'étalonnage.

<!-- Source EN PDF p.32, block 251 -->

En ce qui concerne les modules, lorsque xyDetectionEnable est réglé à ture, il doit être configuré correctement.

<!-- Source EN PDF p.32, block 252 -->

###### 2.2.2.3.9 rk_aiq_awb_rt3dyuv_range_para_t {#22239-rk_aiq_awb_rt3dyuv_range_para_t}

<!-- Source EN PDF p.32, block 253 -->

-Illustre -Définit le paramètre de limite de point blanc du domaine YUV pour l'algorithme personnalisé AWB.

<!-- Source EN PDF p.32, block 254 -->

Définition

<!-- Source EN PDF p.32, block 255 -->

```text
typedef struct rk_aiq_awb_rt3dyuv_range_para_s {
    unsigned char thcurve_u[6];
    unsigned short thcure_th[6];
    unsigned short lineP1[3];
    short vP1P2[3];
    unsigned char disP1P2;
} rk_aiq_awb_rt3dyuv_range_para_t;
```

<!-- Source EN PDF p.32, block 256 -->

Membre

<!-- Source EN PDF p.33, block 257 -->

| Nom du membre | Descriptif |
|---|---|
| thcurve_u | la composante u de la ligne de la pièce u-th; Plage de valeurs: [0x0, 0xff]; Note: Il est nécessaire de satisfaire la puissance de 2 avec la différence entre les deux composants u adjacents. |
| thcure_th | la composante ème de la ligne de sens des pièces u-th; plage de valeur: [0x0, 0xfff], 4 décimales; Note: La ligne de sens des pièces u-th doit être incrémentée de façon monotonique. |
| lineP1 | Calculer les paramètres requis pour le point blanc théorique (y',u0,v0), les coordonnées du point p1 dans le domaine YUV; La plage de valeurs de chaque composant est [0x0, 0xfff], 4 décimales. |
| vP1P2 | Calculer les paramètres requis pour le point blanc théorique (y', u0, v0), le vecteur de p1 à p2 dans le domaine YUV; La plage de valeurs de chaque composant est [-2^12, 2^12-1], 4 décimales. |
| disP1P2 | La distance euclidienne entre p1 et p2 est de 2^disP1P2; plage de valeurs: [0,5]. |

<!-- Source EN PDF p.33, block 258 -->

Remarques

<!-- Source EN PDF p.33, block 259 -->

![Figure technique de la source anglaise, PDF p.33](/docs/rockchip-isp30-3a/assets/en-p33-figure1.webp)

* Chiffre technique tiré de la source anglaise, PDF p.33.*

<!-- Source EN PDF p.33, block 260 -->

Basé sur les paramètres fixes ou convertis de la section "détecteur de points blancs du domaine WAB/YUV" Rockchip_Color_Optimization_Guide_ISP30, qui sont obtenus par l'outil d'étalonnage.

<!-- Source EN PDF p.33, block 261 -->

En ce qui concerne le module, lorsque threeDyuvEnable est réglé à ture et que threeDyuvIllu n'est pas réglé à 7, il doit être configuré correctement.

<!-- Source EN PDF p.33, block 262 -->

###### 2.2.2.3.10 rk_aiq_awb_exc_range_v201_t {#222310-rk_aiq_awb_exc_range_v201_t}

<!-- Source EN PDF p.33, block 263 -->

-Illustre -Définissez les paramètres de restriction de points blancs UV ou XY pour l'algorithme personnalisé AWB.

<!-- Source EN PDF p.33, block 264 -->

Définition

<!-- Source EN PDF p.34, block 265 -->

```text
typedef struct rk_aiq_awb_exc_range_v201_s {
    rk_aiq_awb_exc_range_domain_t domain;
    bool excludeEnable[RK_AIQ_AWB_XY_TYPE_MAX_V201];
    bool measureEnable;
    int xu[2];
    int yv[2];
} rk_aiq_awb_exc_range_v201_t;
```

<!-- Source EN PDF p.34, block 266 -->

Membre

<!-- Source EN PDF p.34, block 267 -->

| Nom du membre | Descriptif |
|---|---|
| rk_aiq_awb_exc_range_domain_t | Contrôler l'exclusion/addition de l'intervalle point blanc dans le domaine XY ou la sélection UV AND ; Valeurs valides : RK_AIQ_AWB_EXC_RANGE_DOMAIN_UV ou RK_AIQ_AWB_EXC_RANGE_DOMAIN_XY, représentant respectivement les domaines UV et XY. |
| excludeEnable | Zone d'exclusion active l'interrupteur; true activé, false non activé; Valeur par défaut: true. |
| measureEnable | Indique si la somme des canaux RGain BGain dans la région exclue/additionnelle est comptée; true compte, false ne fait pas; Valeur par défaut: false. |
| xu | Coordonnées horizontales de début et de fin du domaine UV ou XY exclusion/surface supplémentaire, xu = {x0,0x1}; plage de valeurs: -2^13, 2^13-1. |
| V.V. | Coordonnées verticales de début et de fin du domaine UV ou XY exclusion/zone supplémentaire, yv = {y0,1}; plage de valeurs: -2^13, 2^13-1. |

<!-- Source EN PDF p.34, block 268 -->

Remarques

<!-- Source EN PDF p.34, block 269 -->

Un maximum de 7 fenêtres peut être configuré, mais seules les 4 premières measureEnable peuvent être configurées à true.

<!-- Source EN PDF p.34, block 270 -->

### 2.3 Développer les algorithmes de AF utilisateur {#23-develop-user-af-algorithms}

<!-- Source EN PDF p.34, block 271 -->

Lorsque l'utilisateur n'utilise pas la bibliothèque d'algorithmes RK AF, l'algorithme AF peut être développé en fonction de la valeur statistique 3A pour réaliser des fonctions telles que zoom focusing.

<!-- Source EN PDF p.34, block 272 -->

Lorsque l'utilisateur implémente l'algorithme AF,

<!-- Source EN PDF p.34, block 273 -->

1\. Premièrement, appelez rk_aiq_user_api2_af_SetAttrib pour configurer les statistiques AF;

<!-- Source EN PDF p.34, block 274 -->

2\. Deuxièmement, utilisez le rk_aiq_uapi_sysctl_get3AStatsBlk pour obtenir des valeurs statistiques 3A, qui est une API de blocage, et quand une nouvelle valeur statistique 3A est générée, elle sera retournée immédiatement;

<!-- Source EN PDF p.35, block 275 -->

3\. Ensuite, l'algorithme AF de l'utilisateur peut effectuer des calculs pertinents selon la valeur statistique 3A, et conduire le moteur zoom et le moteur focus pour se déplacer;

<!-- Source EN PDF p.35, block 276 -->

4\. Enfin, vous devez appeler rk_aiq_uapi_sysctl_release3AStatsRef pour libérer la valeur statistique 3A obtenue;

<!-- Source EN PDF p.35, block 277 -->

Le débit global de l'algorithme est représenté dans la figure suivante.

<!-- Source EN PDF p.35, block 278 -->

![Chiffre technique de la source anglaise, PDF p.35](/docs/rockchip-isp30-3a/assets/en-p35-figure1.webp)

* Chiffre technique tiré de la source anglaise, PDF p.35.*

<!-- Source EN PDF p.35, block 279 -->

#### 2.3.1 Module statistique AF {#231-af-statistics-module}

<!-- Source EN PDF p.35, block 280 -->

![Chiffre technique de la source anglaise, PDF p.35](/docs/rockchip-isp30-3a/assets/en-p35-figure2.webp)

* Chiffre technique tiré de la source anglaise, PDF p.35.*

<!-- Source EN PDF p.35, block 281 -->

Si le capteur entre une image HDR, le module AF peut sélectionner l'image de sortie de l'exposition HDR courte/moyenne/longe ou une donnée de l'image composite HDR comme données d'entrée des statistiques AF.

<!-- Source EN PDF p.35, block 282 -->

Si le capteur entre une image normale, le module AF peut sélectionner l'image d'entrée du capteur ou l'image de débayeur comme données d'entrée pour les statistiques AF.

<!-- Source EN PDF p.35, block 283 -->

Au total, deux fenêtres sont supportées, la fenêtre principale A et la fenêtre indépendante B.

<!-- Source EN PDF p.35, block 284 -->

La fenêtre principale A contient 15\*15 sous-fenêtres, qui peuvent être configurés avec quatre filtres de V1/V2/H1/H2, et produire quatre valeurs FV, des valeurs de luminosité et mettre en évidence les valeurs statistiques de V1/V2/H1/H2.

<!-- Source EN PDF p.35, block 285 -->

La fenêtre B indépendante utilise un opérateur fixe pour calculer la valeur FV, et peut afficher une valeur FV, une valeur de luminosité et mettre en évidence la valeur statistique.

<!-- Source EN PDF p.36, block 286 -->

#### 2.3.2 Configuration du guichet de statistiques AF {#232-af-statistics-window-configuration}

<!-- Source EN PDF p.36, block 287 -->

Fenêtre principale A et Fenêtre indépendante B supportent les configurations rectangulaires de la fenêtre. Vous pouvez configurer les coordonnées du coin supérieur gauche de la fenêtre rectangulaire ainsi que la largeur et la hauteur de la fenêtre.

<!-- Source EN PDF p.36, block 288 -->

![Figure technique de la source anglaise, PDF p.36](/assets/localized/figures/en/3f02f164fb8d4a83893a.webp)

* Chiffre technique tiré de la source anglaise, PDF p.36.*

<!-- Source EN PDF p.36, block 289 -->

#### 2.3.3 Gamma {#233-gamma}

<!-- Source EN PDF p.36, block 290 -->

Gamma convertit l'image RAW de l'entrée du capteur en la mesure dans laquelle l'œil humain perçoit la luminosité naturelle. Le segment de coordonnées x est de 0 à 1023: 16 16 16 16 32 32 32 64 64 64 128 128 128 128 128 128 La plage de valeur de la coordonnée y est de 0 à 1023.

<!-- Source EN PDF p.36, block 291 -->

![Figure technique de la source anglaise, PDF p.36](/docs/rockchip-isp30-3a/assets/en-p36-figure2.webp)

* Chiffre technique tiré de la source anglaise, PDF p.36.*

<!-- Source EN PDF p.36, block 292 -->

#### 2.3.4 Filtre de mise au point {#234-focus-filter}

<!-- Source EN PDF p.36, block 293 -->

La fenêtre principale A fournit quatre filtres pour V1/V2/H1/H2 à définir, et la fenêtre indépendante B utilise des opérateurs fixes pour le calcul.

<!-- Source EN PDF p.37, block 294 -->

Les bandes de fréquence des filtres V1/V2/H1/H2 peuvent être ajustées et les valeurs du registre des filtres sont générées à l'aide d'outils de conception de filtres.

<!-- Source EN PDF p.37, block 295 -->

![Figure technique de la source anglaise, PDF p.37](/docs/rockchip-isp30-3a/assets/en-p37-figure1.webp)

* Chiffre technique tiré de la source anglaise, PDF p.37.*

<!-- Source EN PDF p.37, block 296 -->

#### 2.3.5 Luma/Frais de surf {#235-lumahighlight}

<!-- Source EN PDF p.37, block 297 -->

La fenêtre principale A fournit des statistiques de luminance et met en évidence les statistiques de comptage.

<!-- Source EN PDF p.37, block 298 -->

La valeur FV est facilement affectée par la source lumineuse, et lorsque le focus est flou, la composante basse fréquence de l'image augmente en raison de la diffusion du halo, et le flou de l'image apparaîtra et la valeur FV deviendra plus grande.

<!-- Source EN PDF p.37, block 299 -->

La solution générale est d'utiliser un compteur de points forts, lorsque le focus est flou, parce que le halo se développe, le nombre de points forts augmentera, et quand il sera clair, le nombre de points forts sera le plus petit.

<!-- Source EN PDF p.37, block 300 -->

#### 2.3.6 Gains en fonction du Luma {#236-luma-depend-gain}

<!-- Source EN PDF p.37, block 301 -->

L'effet de la source lumineuse peut également être supprimé par la fonction LDG, qui atténue la valeur FV en fonction de la luminosité du pixel et réduit la valeur FV aux points lumineux et trop sombres.

<!-- Source EN PDF p.38, block 302 -->

![Figure technique de la source anglaise, PDF p.38](/docs/rockchip-isp30-3a/assets/en-p38-figure1.webp)

* Chiffre technique tiré de la source anglaise, PDF p.38.*

<!-- Source EN PDF p.38, block 303 -->

Lorsque la valeur de luminosité est comprise entre [ldg_xl, ldg_xh], la valeur de gain est de 1, et la valeur FV n'est pas atténuée;

<!-- Source EN PDF p.38, block 304 -->

Lorsque la valeur de luminosité est comprise entre [0, ldg_xl], la valeur de gain est atténuée selon la pente ldg_kl, et la valeur de gain est au moins ldg_yl;

<!-- Source EN PDF p.38, block 305 -->

`gain = 256 - ldg_kl*(ldg_xl - x)/256; gain = max(gain, ldg_yl);`

<!-- Source EN PDF p.38, block 306 -->

Lorsque la valeur de luminosité est comprise entre [ldg_xh, 255], la valeur de gain est atténuée selon la pente ldg_kh, et la valeur de gain est au moins ldg_yh.

<!-- Source EN PDF p.38, block 307 -->

`gain = 256 - ldg_kh*(x-ldg_xh)/256; gain = max(gain, ldg_yh);`

<!-- Source EN PDF p.38, block 308 -->

Horizontal H1/H2 partage une courbe LDG, vertical V1/V2 partage une courbe LDG.

<!-- Source EN PDF p.38, block 309 -->

#### 2.3.7 Seuil Fv {#237-fv-threshold}

<!-- Source EN PDF p.38, block 310 -->

Lorsque la valeur Fv est inférieure à l'information du seuil Fv, la sortie finale n'est pas comptée, ce qui peut réduire l'influence du bruit.

<!-- Source EN PDF p.39, block 311 -->

![Figure technique de la source anglaise, PDF p.39](/docs/rockchip-isp30-3a/assets/en-p39-figure1.webp)

* Chiffre technique tiré de la source anglaise, PDF p.39.*

<!-- Source EN PDF p.39, block 312 -->

Le seuil Fv est le seuil de la valeur de sortie LDG après le résultat filtré.

<!-- Source EN PDF p.39, block 313 -->

#### 2.3.8 Fv Calc {#238-fv-calc}

<!-- Source EN PDF p.39, block 314 -->

La valeur Fv prend en charge le mode valeur absolue et le mode carré, et le mode carré carré la valeur Fv, qui peut augmenter la proportion de valeur FV dans une position claire.

<!-- Source EN PDF p.39, block 315 -->

Afin d'éviter que la dernière valeur de sortie Fv ne déborde, vous pouvez définir quatre valeurs de décalage de droite de v1/v2/h1/h2 dans la fenêtre principale, et deux valeurs de décalage de droite de fv/luma dans la fenêtre indépendante.

<!-- Source EN PDF p.39, block 316 -->

#### 2.3.9 Fv Sortie {#239-fv-output}

<!-- Source EN PDF p.39, block 317 -->

La sortie de la fenêtre principale A contient les informations v1/v2/h1/h2 Fv pour 1515 et luma/surlignement pour 1515.

<!-- Source EN PDF p.39, block 319 -->

La distribution de la sortie de la fenêtre principale A sur l'image est montrée ci-dessous.

<!-- Source EN PDF p.39, block 320 -->

La sortie de la fenêtre B de Standalone contient un message Fv, un message de luminance et une statistique de mise en évidence.

<!-- Source EN PDF p.40, block 321 -->

![Figure technique de la source anglaise, PDF p.40](/docs/rockchip-isp30-3a/assets/en-p40-figure1.webp)

* Chiffre technique tiré de la source anglaise, PDF p.40.*

transcription modifiable de la grille source de VF:

|  | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 2 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 3 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 4 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 5 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 6 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 7 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 8 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 9 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 10 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 11 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 12 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 13 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 14 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 15 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |

<!-- Source EN PDF p.40, block 322 -->

#### 2.3.10 Calcul de la valeur finale FV {#2310-calculation-of-the-final-fv-value}

<!-- Source EN PDF p.40, block 323 -->

H1 et V1 peuvent être configurés dans la bande passe-bas pour la recherche grossière et H2 et V2 dans la bande passe-haut pour la recherche fine.

<!-- Source EN PDF p.40, block 324 -->

La sortie horizontale du filtre H et la sortie verticale du filtre V peuvent être pondérées avec certains poids.

<!-- Source EN PDF p.40, block 325 -->

`FV = FvH * weight + FvV * (1-weight)`

<!-- Source EN PDF p.40, block 326 -->

Les valeurs FV obtenues de chaque bloc peuvent également être pondérées selon un certain poids, au besoin.

<!-- Source EN PDF p.40, block 327 -->

#### 2.3.11 Configuration des statistiques AF {#2311-configuration-of-af-statistics}

<!-- Source EN PDF p.40, block 328 -->

Utiliser rk_aiq_user_api2_af_SetAttrib pour la configuration

<!-- Source EN PDF p.40, block 329 -->

```text
XCamReturn
rk_aiq_user_api2_af_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx, rk_aiq_af_attrib_t
attr);
```

<!-- Source EN PDF p.40, block 330 -->

| Nom du paramètre | Descriptif | Entrée/sortie |
|---|---|---|
| sys_ctx | Pointeur de contexte AIQ | Entrée |
| et de | Propriétés du paramètre de focalisation | Entrée |

<!-- Source EN PDF p.40, block 331 -->

Les rk_aiq_af_algo_meas_v30_t du paramètre rk_aiq_af_attrib_t sont décrits comme suit:

<!-- Source EN PDF p.40, block 332 -->

```text
typedef struct {
    unsigned char af_en;
    unsigned char rawaf_sel;
    unsigned char gamma_en;
    unsigned char gaus_en;
    unsigned char v1_fir_sel;
    unsigned char hiir_en;
    unsigned char viir_en;
unsigned char v1_fv_outmode; // 0 square, 1 absolute
unsigned char v2_fv_outmode; // 0 square, 1 absolute
unsigned char h1_fv_outmode; // 0 square, 1 absolute
unsigned char h2_fv_outmode; // 0 square, 1 absolute
unsigned char ldg_en;
unsigned char accu_8bit_mode; // fix to 1
unsigned char ae_mode;
unsigned char y_mode; // fix to 0
unsigned char line_en[RKAIQ_RAWAF_LINE_NUM];
unsigned char line_num[RKAIQ_RAWAF_LINE_NUM];
unsigned char window_num;
unsigned short wina_h_offs;
unsigned short wina_v_offs;
unsigned short wina_h_size;
unsigned short wina_v_size;
unsigned short winb_h_offs;
unsigned short winb_v_offs;
unsigned short winb_h_size;
unsigned short winb_v_size;
unsigned short gamma_y[RKAIQ_RAWAF_GAMMA_NUM];
// [old version param]
unsigned short thres;
unsigned char shift_sum_a;
unsigned char shift_sum_b;
unsigned char shift_y_a;
unsigned char shift_y_b;
/**********[Vertical IIR (v1 & v2)]************/
short v1_iir_coe[9];
short v1_fir_coe[3];
short v2_iir_coe[3];
short v2_fir_coe[3];
/**********[Horizontal IIR (h1 & h2)]************/
short h1_iir1_coe[6];
short h2_iir1_coe[6];
short h1_iir2_coe[6];
short h2_iir2_coe[6];
/**********[Focus value statistic param]**********/
// level depended gain
// input8 lumi, output8bit gain
unsigned char h_ldg_lumth[2]; //luminance thresh
unsigned char h_ldg_gain[2]; //gain for [minLum,maxLum]
unsigned short h_ldg_gslp[2]; //[slope_low,-slope_high]
unsigned char v_ldg_lumth[2];
unsigned char v_ldg_gain[2];
unsigned short v_ldg_gslp[2];
// coring
unsigned short v_fv_thresh;
unsigned short h_fv_thresh;
    // left shift, more needed if outmode=square
    unsigned char v1_fv_shift; //only for sel1
    unsigned char v2_fv_shift;
    unsigned char h1_fv_shift;
    unsigned char h2_fv_shift;
    /**********[High light]**********/
    unsigned short highlit_thresh;
} rk_aiq_af_algo_meas_v30_t;
```

<!-- Source EN PDF p.43, block 336 -->

| Nom du membre | Descriptif |
|---|---|
| af_en | Indique si AF est activé Statistiques de l'information, 0 est désactivé et 1 est activé |
| rawaf_sel | Sélectionnez le canal des statistiques d'information AF, la plage de valeurs est 0-3, la sélection longue/medium/court/synthétique du canal correspondant au mode HDR, la sélection générale du canal moyen AF, le mode non HDR est réglé à 0 et le mode HDR est réglé à 1 |
| gamma_en | Le module gamma permet l'interrupteur, 0 est éteint et 1 est allumé |
| gaus_en | Le réglage doit être fixé à 1 |
| v1_fir_sel | Le réglage doit être fixé à 1 |
| hiir_en | interrupteur d'activation de canal H1/H2, 0 est désactivé et 1 est activé |
| viir_en | interrupteur d'activation de canal V1/V2, 0 est désactivé et 1 est activé. Notez que lorsque le gamma_en est ouvert, le viir_en doit être réglé sur 1 |
| v1_fv_outmode | Sélection de mode de sortie V1 canal FV, 0 pour mode carré, 1 pour mode valeur absolue |
| v2_fv_outmode | Sélection du mode de sortie V2 canal FV, 0 pour le mode carré, 1 pour le mode absolu |
| h1_fv_outmode | Sélection du mode de sortie FV H1 canal, 0 pour le mode carré, 1 pour le mode absolu |
| h2_fv_outmode | Sélection de mode de sortie FV canal H2, 0 pour mode carré, 1 pour mode absolu |
| ldg_en | La fonction LDG permet l'interrupteur, 0 est désactivé et 1 est activé |
| accu_8bit_mode | Le réglage doit être fixé à 1 |
| ae_mode | Lorsque le ae_mode est réglé à 1, RAWAF permet des statistiques de luminance moyenne de 15x15, en multipliant la logique du module RAWAE_BIG |
| y_mode | Le réglage doit être fixé à 0 |
| line_en | Il n'est pas encore en vigueur |
| line_num | Il n'est pas encore en vigueur |
| window_num | Le nombre de fenêtres en vigueur, lorsque la window_num est 1, WinA (fenêtre principale) prend effet; Lorsque la window_num est 2, WinA (fenêtre principale) et WinB (fenêtre indépendante) prennent effet |
| wina_h_offs | La coordonnée horizontale du premier pixel dans le coin supérieur gauche de Wina (fenêtre principale), qui doit être supérieure ou égale à 2 |
| wina_v_offs | La coordonnée verticale du premier pixel dans le coin supérieur gauche de WinA (fenêtre principale), qui doit être supérieure ou égale à 1 |
| wina_h_size | la largeur de la fenêtre de Wina (fenêtre principale), qui doit être inférieure à la largeur d'image -2-wina_h_offs; |
| wina_v_size | la largeur de la fenêtre de Wina (fenêtre principale), qui doit être inférieure à la largeur d'image -2-wina_v_offs; |
| winb_h_offs | La coordination horizontale du premier pixel dans le coin supérieur gauche de Winb (Fenêtre Standaleone), qui doit être supérieure ou égale à 2 |
| winb_v_offs | La coordination verticale du premier pixel dans le coin supérieur gauche de Winb (Fenêtre Standaleone), qui doit être supérieure ou égale à 1 |
| winb_h_size | La largeur de la fenêtre de wumb (fenêtre indépendante), qui doit être inférieure à la largeur de l'image -2-wina_h_offs |
| winb_v_size | La hauteur de la fenêtre de WinB (Fenêtre indépendante), qui doit être inférieure à la hauteur de l'image -2-wina_v_offs |
| gamma_y | La valeur y du tableau gamma, la plage de valeurs est de 0-1023; Le segment de coordonnées x est de 0 à 1023: 16 16 16 16 32 32 32 64 64 64 128 128 128 128 128 128 |
| les thres | Lorsque la valeur fv calculée est inférieure à cette valeur, la valeur fv est changée à 0 pour réduire l'influence du bruit, et la plage de valeurs est de 0-0xFFFF |
| shift_sum_a | Il est actuellement indisponible et peut être fixé à 0 |
| shift_sum_b | La valeur de bit de merde de la valeur fv de window indépendant (win b) déplacera la valeur fv à droite selon cette valeur pour éviter le débordement de la valeur fv obtenue, et la plage de valeurs est 0-7 |
| shift_y_a | Il est actuellement indisponible et peut être fixé à 0 |
| shift_y_b | La valeur de la valeur de luma de winner b (fenêtre indépendante) déplacera la valeur de luma vers la droite en fonction de cette valeur pour éviter le débordement de la valeur de luma, et la plage de valeurs est 0-7 |
| v1_iir_coe[9] | Le facteur 3X3 IIR pour le canal V1 est réglé en fonction de la sortie de l'outil de génération de coefficients de filtre AF |
| v1_fir_coe[3] | Le facteur FIR 1x3 pour le canal V1 est réglé à la sortie de l'outil de génération de coefficients de filtre AF |
| v2_iir_coe[3] | Le facteur IIR 1x3 pour le canal V2 est réglé en fonction de la sortie de l'outil de génération de coefficients de filtre AF |
| v2_fir_coe[3] | Le facteur FIR 1x3 pour le canal V2 est réglé en fonction de la sortie de l'outil de génération de coefficients de filtre AF |
| h1_iir1_coe[6] | Le coefficient 1X6 IIR1 pour le canal H1 est réglé en fonction de la sortie de l'outil AF Filter Factor Generation |
| h2_iir1_coe[6] | Le coefficient 1X6 IIR1 pour le canal H2 est réglé en fonction de la sortie de l'outil de génération de coefficients de filtre AF |
| h1_iir2_coe[6] | Le coefficient 1X6 IIR2 pour le canal H1 est réglé en fonction de la sortie de l'outil de génération de coefficients de filtre AF |
| h2_iir2_coe[6] | Le coefficient 1X6 IIR2 pour le canal H2 est réglé en fonction de la sortie de l'outil de génération de coefficients de filtre AF |
| h_ldg_lumth[2] | Le coefficient de luminosité du module ldg utilisé pour les canaux H1/H2, 0 est défini pour la zone noire gauche, 1 est la zone de mise en évidence droite et la plage de valeurs est de 0~255 |
| h_ldg_gain[2] | La valeur de gain minimum du module ldg utilisé pour les canaux H1/H2, 0 est la valeur de réglage de la zone noire gauche, 1 est la valeur de réglage de la zone de mise en évidence droite, la plage de valeurs est 0~255 |
| h_ldg_gslp[2] | Le coefficient de pente du module ldg utilisé pour les canaux H1/H2, 0 est défini pour la zone noire gauche, 1 est défini pour la zone de mise en évidence droite et la plage de valeurs est de 0~65535 |
| v_ldg_lumth[2] | Le coefficient de luminosité du module ldg utilisé pour les canaux V1/V2, 0 est défini pour la zone noire gauche, 1 est la zone de mise en évidence droite et la plage de valeurs est 0~255 |
| v_ldg_gain[2] | La valeur de gain minimum du module ldg utilisé pour les canaux V1/V2, 0 est la zone sombre gauche, 1 est la zone de surbrillance droite, la plage de valeurs est 0~255 |
| v_ldg_gslp[2] | La valeur de gain minimum du module ldg utilisé pour les canaux V1/V2, 0 est la zone sombre gauche, 1 est la zone de surbrillance droite, la plage de valeurs est 0~255 |
| v_fv_thresh | Pour le seuil statistique AF utilisé pour les canaux V1/V2, lorsque la valeur fv calculée est inférieure à cette valeur, la valeur fv est changée à 0, ce qui peut réduire l'influence du bruit, et la plage de valeurs est de 0-0x0FFF |
| h_fv_thresh | Pour le seuil statistique AF utilisé pour les canaux H1/H2, lorsque la valeur fv calculée est inférieure à cette valeur, la valeur fv est changée à 0, ce qui peut réduire l'influence du bruit, et la plage de valeurs est de 0-0x0FFF |
| v1_fv_shift | La valeur de la valeur de la merde de la valeur fv utilisée pour le canal V1 déplacera la valeur fv à droite selon cette valeur pour éviter le débordement de la valeur fv obtenue, et la plage de valeurs est 0-7 |
| v2_fv_shift | La valeur de la valeur fv utilisée pour le canal V2 de la merde de bits déplacera la valeur fv à droite selon cette valeur pour éviter le débordement de la valeur fv obtenue, et la plage de valeurs est 0-7 |
| h1_fv_shift | La valeur de la valeur fv utilisée pour le canal H1 de la merde de bits déplacera la valeur fv vers la droite selon cette valeur pour éviter le débordement de la valeur fv obtenue, et la plage de valeurs est 0-7 |
| h2_fv_shift | La valeur de bit de merde de la valeur fv utilisée pour le canal H2 déplacera la valeur fv à droite selon cette valeur pour éviter le débordement de la valeur fv obtenue, et la plage de valeurs est 0-7 |
| highlit_thresh | Indique le seuil des statistiques de points forts, lorsqu'il est supérieur à cette valeur, il est considéré comme étant des points forts, inclus dans les statistiques, seulement le nombre de points saillants élevés dans chaque secteur est accumulé, et la plage de valeurs est de 0-0x0FFF |

<!-- Source EN PDF p.45, block 339 -->

#### 2.3.12 Acquisition de valeurs statistiques AF {#2312-acquisition-of-af-statistical-values}

<!-- Source EN PDF p.45, block 340 -->

Voir la section « Statistiques » de Rockchip_Development_Guide_ISP30 pour plus de détails

<!-- Source EN PDF p.45, block 341 -->

`rk_aiq_uapi_sysctl_get3AStatsBlk () / rk_aiq_uapi_sysctl_release3AStatsRef()`

<!-- Source EN PDF p.46, block 342 -->

La structure pertinente pour les résultats statistiques AF est rk_aiq_af_algo_stat_v30_t

<!-- Source EN PDF p.46, block 343 -->

#### 2.3.13 Utilisation d'outils de conception de filtres {#2313-use-of-filter-design-tools}

<!-- Source EN PDF p.46, block 344 -->

Veuillez consulter la documentation sur l'outil de conception des filtres.

<!-- Source EN PDF p.46, block 345 -->

### 2.4 Se référer à l'échantillon de code {#24-refer-to-the-code-sample}

<!-- Source EN PDF p.46, block 346 -->

Pour les exemples de code de référence d'implémentation d'algorithmes 3A du client, vous pouvez consulter :

<!-- Source EN PDF p.46, block 347 -->

Répertoire: racine AIQ/rkisp_demo/demo/

<!-- Source EN PDF p.46, block 348 -->

\ .-------ae_algo_demo // Code de référence de l'algorithme AE

<!-- Source EN PDF p.46, block 349 -->

\ .-------awb_algo_demo // Code de référence de l'algorithme AWB

<!-- Source EN PDF p.46, block 350 -->

\ .-------af_algo_demo // Code de référence de l'algorithme AF

{% endraw %}
