---
title: Rockchip Android 11 racine de débogue source de lot
description: Rockchip Android 11 racine de débogage source de lot — V1.0.0
excerpt: Rockchip Android 11 racine de débogue source de lot
translation_key: 236-rockchip-android11-root-debug-patches
slug: 236-rockchip-android11-root-debug-patches
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
- Déboguement
- Sécurité
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Android 11 racine de débogue source de lot

Compléter le corps chinois de trois pages de android11_root.pdf. Le nom de fichier n'a pas de suffixe de langue, mais ses instructions sont chinoises. Il n'existe pas de source en anglais, de chiffres originaux ou de tableaux techniques, et aucune date de publication ou de version de document n'est indiquée. Les quatre étapes originales et cinq extraits de patchs sont modifiables, avec des chemins répertoriés séparément. Le PDF source n'a pas été modifié; aucun correctif, aucun test de construction ou de matériel n'a été exécuté.

Matériel de débogage à haut risque : ces modifications de source désactivent l'application de SELinux, suppriment la restriction d'identité su caller-identity, changent le mode su en 06755, sautent la réduction de la capacité de liaison Zygote-set, et commentent les arguments de capacité du noyau / contrôles de permission, affaiblissant considérablement l'isolement du système. Étude uniquement sur les dispositifs de laboratoire indépendants ou explicitement autorisés, non pas sur les dispositifs de production, de réseau ou de données sensibles; restauration de la politique de sécurité et de l'image originale après test. Le contexte original du patch et les enveloppes PDF, y compris le contexte de fonction tronquée et le fragment final, sont conservés. Il ne s'agit pas d'un fichier patch directement applicable ou validé, ni de preuves d'une solution racine fiable complète.

<!-- source:cn p1 unit:0 -->

## 1. Construisez une version utilisateurdebug {#1-build-a-userdebug-version}

<!-- source:cn p1 unit:1 -->

## 2. Désactiver les selinux {#2-disable-selinux}

<!-- source:cn p1 unit:2 -->

```text
device/rockchip/common
```

<!-- source:cn p1 unit:3 -->

```text
diff --git a/BoardConfig.mk b/BoardConfig.mk
index 3706d7b7..8099919f 100755
--- a/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -59,7 +59,7 @@ BOARD_BOOT_HEADER_VERSION ?= 2
 BOARD_MKBOOTIMG_ARGS :=
 BOARD_PREBUILT_DTBOIMAGE ?= $(TARGET_DEVICE_DIR)/dtbo.img
 BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE ?= false
-BOARD_SELINUX_ENFORCING ?= true
+BOARD_SELINUX_ENFORCING ?= false
```

<!-- source:cn p1 unit:4 -->

## 3. Modifier su.cpp pour commenter la vérification des permissions utilisateur/groupe {#3-modify-sucpp-to-comment-out-the-usergroup-permission-check}

<!-- source:cn p1 unit:5 -->

```text
system/extras/su/su.cpp
```

<!-- source:cn p1 unit:6 -->

```text
diff --git a/su/su.cpp b/su/su.cpp
index 1a1ab6bf..af3d2a68 100644
--- a/su/su.cpp
+++ b/su/su.cpp
@@ -80,8 +80,8 @@ void extract_uidgids(const char* uidgids, uid_t* uid, gid_t*
gid, gid_t* gids, i
 }
 int main(int argc, char** argv) {
-    uid_t current_uid = getuid();
-    if (current_uid != AID_ROOT && current_uid != AID_SHELL) error(1, 0, "not
allowed");
+    //uid_t current_uid = getuid();
+    //if (current_uid != AID_ROOT && current_uid != AID_SHELL) error(1, 0, "not
allowed");
     // Handle -h and --help.
     ++argv;
```

<!-- source:cn p1 unit:7 -->

## 4. Accorder les permissions racine au fichier su par défaut {#4-grant-root-permissions-to-the-su-file-by-default}

<!-- source:cn p1 unit:8 -->

```text
system/core/libcutils/fs_config.cpp
```

<!-- source:cn p2 unit:9 -->

```text
diff --git a/libcutils/fs_config.cpp b/libcutils/fs_config.cpp
index 5805a4d19..92e93e76f 100644
--- a/libcutils/fs_config.cpp
+++ b/libcutils/fs_config.cpp
@@ -188,7 +188,7 @@ static const struct fs_path_config android_files[] = {
     // the following two files are INTENTIONALLY set-uid, but they
     // are NOT included on user builds.
     { 06755, AID_ROOT,      AID_ROOT,      0, "system/xbin/procmem" },
-    { 04750, AID_ROOT,      AID_SHELL,     0, "system/xbin/su" },
+    { 06755, AID_ROOT,      AID_SHELL,     0, "system/xbin/su" },
     // the following files have enhanced capabilities and ARE included
     // in user builds.
```

<!-- source:cn p2 unit:10 -->

```text
frameworks/base/core/jni/com_android_internal_os_Zygote.cpp
```

<!-- source:cn p2 unit:11 -->

```text
diff --git a/core/jni/com_android_internal_os_Zygote.cpp
b/core/jni/com_android_internal_os_Zygote.cpp
index 9eede83e21e5..694eec2a40ac 100644
--- a/core/jni/com_android_internal_os_Zygote.cpp
+++ b/core/jni/com_android_internal_os_Zygote.cpp
@@ -656,6 +656,7 @@ static void EnableKeepCapabilities(fail_fn_t fail_fn) {
 }
 static void DropCapabilitiesBoundingSet(fail_fn_t fail_fn) {
+/*
   for (int i = 0; prctl(PR_CAPBSET_READ, i, 0, 0, 0) >= 0; i++) {;
     if (prctl(PR_CAPBSET_DROP, i, 0, 0, 0) == -1) {
       if (errno == EINVAL) {
@@ -666,6 +667,7 @@ static void DropCapabilitiesBoundingSet(fail_fn_t fail_fn) {
       }
     }
   }
+  */
 }
```

<!-- source:cn p2 unit:12 -->

```text
kernel/security/commoncap.c
```

<!-- source:cn p2 unit:13 -->

```text
diff --git a/security/commoncap.c b/security/commoncap.c
index f86557a8e43f6..19124dd6239a1 100644
--- a/security/commoncap.c
+++ b/security/commoncap.c
@@ -1147,12 +1147,12 @@ int cap_task_setnice(struct task_struct *p, int nice)
 static int cap_prctl_drop(unsigned long cap)
 {
        struct cred *new;
-
+/*
        if (!ns_capable(current_user_ns(), CAP_SETPCAP))
                return -EPERM;
        if (!cap_valid(cap))
                return -EINVAL;
-
+*/
        new = prepare_creds();
if (!new)
        return -ENOMEM;
```

{% endraw %}
