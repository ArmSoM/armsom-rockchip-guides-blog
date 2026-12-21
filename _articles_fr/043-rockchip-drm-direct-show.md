---
title: 'Rockchip DRM Direct Show : API d''affichage du noyau et logo du noyau'
description: Référence complète de Rockchip DRM Direct Show couvrant les API d'affichage du noyau, les champs de tampon, les tests automatisés et la configuration du logo du noyau.
translation_key: 043-rockchip-drm-direct-show
slug: 043-rockchip-drm-direct-show
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- DRM
- Spectacle direct
- Logo du noyau
- RK356X
- RK3588
keywords: ArmSoM Rockchip DRM Direct Afficher le logo du noyau RK356X RK3588
excerpt: Référence complète de Rockchip DRM Direct Show couvrant les API d'affichage du noyau, les champs de tampon, les tests automatisés et la configuration du logo du noyau.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip DRM Direct Show : API d'affichage du noyau et logo du noyau

## Applicabilité d’ArmSoM {#armsom-applicability}

Il s'agit d'une référence de plate-forme fournisseur, et non d'un rapport de test matériel ArmSoM. La source couvre RK356X/RK3588 avec le Rockchip BSP correspondant en utilisant le noyau Linux 5.10 ou plus tard. Vérifier la configuration du tableau cible, la branche SDK, les API DRM Direct Show, la sortie d'affichage et les noms de plan. Un noyau suffisamment récent à lui seul n'implique pas de prise en charge dans un noyau principal ou sur chaque tableau ArmSoM. Aucune validation matérielle n'a été effectuée.

Source : le chinois *Rockchip DRM Direct Show Developer Guide*, V1.0.0, 8 pages. Aucun PDF en anglais n'a été fourni. Le corps technique complet a été traduit du chinois vers l’anglais et le russe ; les trois versions utilisent la figure originale du PDF chinois. Le matériel de couverture non technique, le public visé et l'historique des révisions ont été supprimés. [Notes éditoriales](/docs/rockchip-drm-direct-show/EDITORIAL-NOTES.md). Vérifiez l'adaptation de la carte par rapport à la [documentation officielle ArmSoM](https://docs.armsom.org/).

## Préface et version du produit {#preface-and-product-version}

Ce guide décrit les interfaces d'affichage-soumission de l'espace noyau fournies par le framework de pilote d'affichage Rockchip DRM. Les utilisations typiques incluent l'affichage rapide des images, l'affichage du logo du noyau et les tests automatisés.

| Puce | Version du noyau |
| --- | --- |
| RK356X/RK3588 | Noyau Linux 5.10 ou version ultérieure |

## 1. Afficher directement les API et l'utilisation {#1-direct-show-apis-and-usage}

### 1.1 Description des API {#11-api-descriptions}

#### 1.1.1 Obtenir le périphérique DRM {#111-obtain-the-drm-device}

```c
struct drm_device *rockchip_drm_get_dev(void);
```

Obtient le périphérique DRM. L'allocation et la libération ultérieures de la mémoire tampon, l'acquisition du crtc et de l'avion et la soumission de l'affichage nécessitent toutes ce périphérique.

#### 1.1.2 Allouer de la mémoire {#112-allocate-memory}

```c
int rockchip_drm_direct_show_alloc_buffer(struct drm_device *drm,
                                         struct rockchip_drm_direct_show_buffer *buffer)
```

entrées tampon :

| Variable | Descriptif |
| --- | --- |
| largeur | Largeur du tampon en pixels |
| hauteur | Hauteur du tampon en pixels |
| pixel_format | Format du tampon ; voir les définitions en `include/uapi/drm/drm_fourcc.h` |
| drapeau | Spécifie le type de tampon. La valeur par défaut 0 sélectionne la mémoire dispersée et non contiguë; `ROCKCHIP_BO_CONTIG` sélectionne la mémoire contiguë |

sorties tampon :

| Variable | Descriptif |
| --- | --- |
| pb | Nombre de bits par pixel dérivé de `buffer->pixel_format` |
| emplacement[3] | La largeur virtuelle du tampon dérivée de `buffer->width`, `buffer->pixel_format` et des règles d'alignement |
| vir_addr[3] | Adresse virtuelle de l'espace noyau du tampon alloué |
| phy_addr[3] | Adresse physique du tampon alloué |
| rk_gem_obj | Abstraction utilisée par le pilote rockchip drm gem pour gérer ce tampon |
| Facebook | Abstraction de ce tampon pour l'affichage du plan DRM |
| dmabuf_fd | dmabuf_fd exporté de ce tampon, potentiellement utilisé par d'autres modules |

Pour `buffer->pitch[3]`, `buffer->vir_addr[3]` et `buffer->phy_addr[3]`, prenez `buffer->pitch[3]` comme exemple : RGB utilise `buffer->pitch[0]` par défaut ; NV12 a 2 plans et utilise `buffer->pitch[0]` et `buffer->pitch[1]` ; un format avec 3 plans utilise `buffer->pitch[0]`, `buffer->pitch[1]` et `buffer->pitch[2]`.

#### 1.1.3 Obtenir le crtc {#113-obtain-the-crtc}

```c
struct drm_crtc *rockchip_drm_direct_show_get_crtc(struct drm_device *drm)
```

Obtient le crtc actuellement utilisé.

#### 1.1.4 Obtenir l'avion {#114-obtain-the-plane}

```c
struct drm_plane *rockchip_drm_direct_show_get_plane(struct drm_device *drm,
                                                  char *name)
```

Obtient le plan correspondant au nom de l'affichage. Par exemple, obtenez Emart0-win0:

```c
plane = rockchip_drm_direct_show_get_plane(drm_dev, "Esmart0-win0")
```

#### 1.1.5 Soumettre pour affichage {#115-submit-for-display}

```c
int rockchip_drm_direct_show_commit(struct drm_device *drm,
                                    struct rockchip_drm_direct_show_commit_info *commit_info)
```

| Variable commit_info | Descriptif |
| --- | --- |
| crtc | Spécifie le crtc auquel soumettre |
| avion | Spécifie le plan à soumettre |
| tampon | Tampon soumis pour affichage |
| top_zpos | false : utilise la configuration par défaut ; vrai : place en haut |
| src_x/src_y/src_w/src_h | Décalage et taille de la région tampon utilisée pour l'affichage ; voir la figure ci-dessous |
| dst_x/dst_y/dst_w/dst_h | Position et taille du plan actuel sur l'écran ; voir la figure ci-dessous |

![Figure originale en chinois et en PDF : zones de tampon source et dimensions de l'écran de destination](/docs/rockchip-drm-direct-show/assets/cn-p6-X55.webp)

#### 1.1.6 Désactiver l'avion {#116-disable-the-plane}

```c
int rockchip_drm_direct_show_disable_plane(struct drm_device *drm,
                                         struct drm_plane *plane)
```

Lorsque le plan courant n'a plus besoin d'être affiché, cette interface désactive son affichage.

#### 1.1.7 Libérer la mémoire {#117-release-memory}

```c
void rockchip_drm_direct_show_free_buffer(struct drm_device *drm,
                                        struct rockchip_drm_direct_show_buffer *buffer)
```

Après avoir désactivé l'avion, utilisez cette interface pour libérer et récupérer sa mémoire tampon si le tampon n'est plus nécessaire.

### 1.2 Séquence d'utilisation {#12-usage-sequence}

Rockchip DRM Direct Show est désactivé par défaut. Activez-le dans `rockchip_defconfig` si nécessaire :

```diff
diff --git a/arch/arm64/configs/rockchip_defconfig b/arch/arm64/configs/rockchip_defconfig
index b1c92060c6f9..2e3091f8631f 100644
--- a/arch/arm64/configs/rockchip_defconfig
+++ b/arch/arm64/configs/rockchip_defconfig
@@ -588,6 +588,8 @@ CONFIG_DRM_IGNORE_IOTCL_PERMIT=y
 CONFIG_DRM_DP_AUX_CHARDEV=y
 CONFIG_DRM_LOAD_EDID_FIRMWARE=y
 CONFIG_DRM_ROCKCHIP=y
+CONFIG_ROCKCHIP_DRM_DIRECT_SHOW=y
```

La séquence d'utilisation de base comprend ces 7 étapes :

1. Obtenez le périphérique drm.
2. Allouez un tampon avec le format et les dimensions requis.
3. Dessinez l'image requise dans le tampon alloué.
4. Récupérez le crtc et l'avion.
5. Soumettre pour affichage.
6. Désactivez l'avion lorsque l'affichage n'est plus nécessaire.
7. Libérez et récupérez la mémoire.

## 2. Cas d'essai automatisé {#2-automated-test-case}

Un programme de test automatisé de Rockchip DRM est mis en place à l'aide de Rockchip DRM Direct Show. Les développeurs peuvent l'utiliser comme référence ou comme programme de test automatisé pour le pilote Rockchip DRM. Cette fonctionnalité est désactivée par défaut ; activez-la dans `rockchip_defconfig` :

```diff
diff --git a/arch/arm64/configs/rockchip_defconfig b/arch/arm64/configs/rockchip_defconfig
index b1c92060c6f9..2e3091f8631f 100644
--- a/arch/arm64/configs/rockchip_defconfig
+++ b/arch/arm64/configs/rockchip_defconfig
@@ -588,6 +588,8 @@ CONFIG_DRM_IGNORE_IOTCL_PERMIT=y
 CONFIG_DRM_DP_AUX_CHARDEV=y
 CONFIG_DRM_LOAD_EDID_FIRMWARE=y
 CONFIG_DRM_ROCKCHIP=y
 CONFIG_ROCKCHIP_DRM_DIRECT_SHOW=y
+CONFIG_ROCKCHIP_DRM_SELF_TEST=y
```

## 3. Affichage du logo du noyau {#3-kernel-logo-display}

Certains produits n'utilisent pas l'U-Boot officiel de Rockchip, ou ne peuvent pas activer l'affichage du logo U-Boot pour une autre raison, mais nécessitent toujours un logo du noyau. Modifier le programme de test automatisé de Direct Show pour mettre en œuvre ceci:

```diff
diff --git a/drivers/gpu/drm/rockchip/rockchip_drm_self_test.c b/drivers/gpu/drm/rockchip/rockchip_drm_self_test.c
index 74c395441e96..355632125914 100644
--- a/drivers/gpu/drm/rockchip/rockchip_drm_self_test.c
+++ b/drivers/gpu/drm/rockchip/rockchip_drm_self_test.c
@@ -20,7 +20,7 @@
 #include "kernel_logo_img.h"
 
-#define USE_BUFFER_NUM 2
+#define USE_BUFFER_NUM 1
 #define BUFFER_WIDTH 652
 #define BUFFER_HEIGHT 268
 #define BUFFER_FORMAT DRM_FORMAT_RGB565 /* DRM_FORMAT_RGB565/DRM_FORMAT_XRGB8888/DRM_FORMAT_NV12 */
@@ -159,7 +159,7 @@ static void rockchip_drm_self_test_commit(struct work_struct *work)
             goto free_buffer;
        }
 
-#if 1 /* for self test pattern */
+#if 0 /* for self test pattern */
        /* commit to display */
        do {
             u32 i = 0;
```

Ici, `kernel_logo_img.h` stocke les données générées par la conversion d'un fichier BMP avec bmp2hex ou un outil similaire. Ajustez les macros `BUFFER_WIDTH`, `BUFFER_HEIGHT` et `BUFFER_FORMAT` pour qu'elles correspondent à l'image réelle.

Si un outil bmp2hex approprié n'est pas disponible, recherchez bmp2hex dans l'[entrée de document Rockchip Redmine spécifiée par la source](https://redmine.rock-chips.com/documents/97). L’accès au compte peut être requis.

> Note éditoriale : les blocs de comparaison sont des extraits de la source. Leur nombre de morceaux d'origine et leur contexte sont conservés ; il n'est pas garanti qu'ils s'appliquent sous forme de correctifs complets. Les exemples d'API conservent la présence ou l'absence de points-virgules dans la source. Vérifiez le BSP correspondant ; voir les notes éditoriales.

{% endraw %}
