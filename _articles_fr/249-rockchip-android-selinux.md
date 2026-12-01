---
title: Rockchip Android SELinux (Sepolicy) Guide du développeur
description: Rockchip Android SELinux (Sepolicy) Developer Guide — sepolicy, init, Binder, HAL, AVC, Android 7.1–10
excerpt: Rockchip Android SELinux (Sepolicy) Guide du développeur
translation_key: 249-rockchip-android-selinux
slug: 249-rockchip-android-selinux
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- Rockchip
- ArmSoM
- Android
- SELinux
- Sépolitique
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Android SELinux (Sepolicy) Guide du développeur

Référence de la plateforme ArmSomM basée sur le document chinois Rockchip RK-KF-YF-217 V1.0, dans son contexte technique 2019. Il couvre Android 7.1, 8.0+ et quelques 10.0 exemples BSP, sans une matrice de support uniforme SoC, noyau ou ArmSoM. Vérifiez les répertoires de sepolicy, la syntaxe init, les partitions et les variables de construction par rapport au SDK réel. Aucune validation matérielle n'a été effectuée.

Les exemples de racines, de flashs, de permis et de permis sensibles sont uniquement destinés aux dispositifs de développement autorisés. Restaurer et valider le contrôle d'accès obligatoire pour la production; ne pas contourner jamais ni copier aveuglément les subventions générales. Reculez avant les opérations. Aucune commande n'a été exécutée.

## 1. Introduction à SeAndroid {#1-introduction-to-seandroid}

### 1.1 Objet de SeAndroid {#11-purpose-of-seandroid}

Le modèle de sécurité Android repose en partie sur les bacs à sable d'application : chaque application fonctionne dans sa propre bac à sable. Avant Android 4.3, l'installation a assigné à chaque application un accès unique aux ressources uid, et à base d'uid, suivi le contrôle d'accès facultatif (DAC) traditionnel Linux. A partir d'Android 4.3, SELinux définit plus loin les limites des bacs à sable. Android utilise le contrôle d'accès obligatoire (MAC) pour tous les processus, y compris ceux avec des privilèges racine; la politique de sepolicy limite les processus privilégiés. La source indique que Android 4.4 a activé le mode Enforcing avec la politique AOSP par défaut. En mode Enforcement, les violations de la politique sont bloquées et l'accès non autorisé est enregistré dans dmesg et logcat. L'inspection de ces registres permet de déceler les violations et d'améliorer les logiciels et les politiques. Cet état historique est conservé comme compte source, et non comme une affirmation universelle de diffusion/support.

### 1.2 Politique de sécurité SeAndroid {#12-seandroid-security-policy}

Un contexte de sécurité est une étiquette attachée à un objet. C'est une chaîne séparée par un colon contenant l'utilisateur, le rôle, le type et le niveau de sécurité de SELinux : `user:role:type:rank`. Inspectez-le avec `ps -Z`:

```text
LABEL                           USER     PID   PPID  NAME
u:r:init:s0                     root      1     0     /init
u:r:kernel:s0                  root      2     0     kthreadd
...
u:r:kernel:s0                  root      258   2     irq/322-HPH_R O
u:r:logd:s0                     logd      259   1     /system/bin/logd
u:r:healthd:s0                 root      260   1     /sbin/healthd
u:r:lmkd:s0                     root      261   1     /system/bin/lmkd
u:r:servicemanager:s0          system    262   1     /system/bin/servicemanager
u:r:vold:s0                     root      263   1     /system/bin/vold
```

La colonne de gauche est le processus SContext. La source appelle son premier processus `/system/bin/logwrapper` et donne `u:r:init:s0`, bien que la première ligne affichée soit `/init`. `u` désigne l'utilisateur de SELinux (SeAndroid définit `u`); `r` indique un rôle. Un utilisateur peut appartenir à plusieurs rôles avec différentes permissions. `init` est le domaine/type de processus; la source décrit plus de 100 types Android. `S0` est l'orthographe source du niveau de sécurité (l'échantillon utilise en fait `s0`). MLS classifie les processus et les fichiers de sorte que l'accès nécessite un niveau correspondant. Préserver ces incohérences de source pour vérification.

### 1.3 Fichiers SeAndroid clés {#13-key-seandroid-files}

Les fichiers source de la politique se terminent dans `*.te` et définissent les domaines et les étiquettes. De nouveaux fichiers peuvent être nécessaires sous `/device/manufacturer/device-name/sepolicy`, mais mettre à jour les fichiers existants si possible. Les fichiers contextuels description suivent.

1. `file_contexts` étiquette les fichiers et est utilisé par plusieurs composants de l'espace utilisateur. Créer ou mettre à jour lors de l'ajout d'étiquettes. Reconstruisez l'image du système de fichiers ou exécutez `restorecon` sur des fichiers nécessitant un relabellage. Lors de la mise à niveau, ses modifications s'appliquent automatiquement au système et aux données utilisateur. Pour les autres partitions, ajoutez `restorecon_recursive` à `init.board.rc` après avoir monté leur lecture-écriture.

2. `genfs_contexts` étiquette les systèmes de fichiers sans attributs étendus, tels que proc ou vfat. Il est chargé dans le cadre de la politique du noyau, mais les changements peuvent ne pas affecter les inodes du noyau existantes. Redémarrer ou démonter/remonter pour appliquer complètement. La source décrit également `context=mount` pour l'attribution d'une étiquette spécifique aux systèmes de fichiers montés tels que vfat; vérifier la syntaxe réelle de montage dans le système cible.

3. `property_contexts` étiquette les propriétés du système Android pour contrôler quels processus peuvent les définir. init lit pendant le démarrage.

4. `service_contexts` étiquette Android Binder services et contrôles qui processus peuvent ajouter/enregistrer ou trouver/query leurs références Binder. servicemanager lit au démarrage.

5. `seapp_contexts` étiquette les processus app et `/data/data`. zygote le lit sur chaque lancement d'application; installé le lit pendant le démarrage.

6. `mac_permissions.xml` attribue des étiquettes seinfo en utilisant les signatures de l'application et en option les noms de paquets. `seapp_contexts` utilise ensuite seinfo comme clé pour attribuer des étiquettes spécifiques à toutes les applications correspondantes. system_server le lit au démarrage.

BoardConfig.mk: après avoir modifié les fichiers politiques/contextes, mettre à jour `/device/rockchip/device-name/BoardConfig.mk`.

```text
BOARD_SEPOLICY_DIRS += \
        <root>/device/rockchip/device-name/sepolicy
```

Android 8.0+ n'a pas besoin de la partie suivante. La ponctuation de la piste dans la source `sepolicy.te。` est conservée comme un problème.

```text
BOARD_SEPOLICY_UNION += \
        genfs_contexts \
        file_contexts \
        sepolicy.te。
```

## 2. Confirmation des problèmes liés à la politique de sé- {#2-confirming-sepolicy-related-problems}

1. Si la fonctionnalité échoue avec une image utilisateur mais fonctionne avec userdebug, les permissions manquantes peuvent être responsables.

2. Les dénis de SELinux apparaissent sous `avc:denied` dans les journaux du noyau ou Android. Identifiez d'abord le mode Enforcement par rapport au mode permissif. Si elle est reproductible, tester temporairement en mode permissif pour déterminer si les contraintes de SELinux sont en jeu. Restreindre cela au débogage contrôlé.

```text
adb shell setenforce 0
```

La source appelle `setenforce 0` temporairement Selinux désactivant et `setenforce 1` activant. Plus précisément, ils changent de permis/d'application; ils ne suppriment ni ne désactivent SELinux lui-même.

3. Capturer les journaux pertinents avec l'une ou l'autre commande :

```text
adb shell logcat | grep avc

adb shell dmesg | grep avc
```

## 3. Ajouter et valider les règles de la politique de sécu rité {#3-adding-and-validating-sepolicy-rules}

### 3.1 Autorisations de dérivation à partir de journaux {#31-deriving-permissions-from-logs}

Exemple 1

```text
audit(1444651438.800:8): avc: denied { search } for pid=158 comm="setmacaddr"
name="/" dev="nandi" ino=1 scontext=u:r:engsetmacaddr:s0
tcontext=u:object_r:vfat:s0 tclass=dir permissive=0
```

Autorisation manquante: `search`; sujet: `engsetmacaddr`; cible: `vfat`; classe de fichier: `dir`. Règle de source résultante:

```text
allow engsetmacaddr vfat:dir { search };
```

Exemple 2

```text
auditd  (  627):  avc: denied { write } for pid=15848 comm=“system_server”
name=“enable” dev=“sysfs” ino=9381 scontext=u:r:zygote:s0
tcontext=u:object_r:sysfs:s0 tclass=file permissive=1
```

Autorisation manquante: `write`; sujet: `scontext=u:r:zygote:s0`; cible: `tcontext=u:object_r:sysfs:s0`; classe de fichier: `tclass=file`. Règle de source résultante:

```text
allow zygote sysfs:file write
```

Exemple 3

```text
audit(1441759284.810:5): avc: denied { read } for pid=1494 comm="sdcard"
name="0" dev="nandk" ino=245281 scontext=u:r:sdcardd:s0
tcontext=u:object_r:system_data_file:s0 tclass=dir permissive=0
```

Autorisation manquante: `read`; sujet: `sdcardd`; cible: `system_data_file`; classe de fichier: `dir`. Règle de source résultante:

```text
allow sdcardd system_data_file:dir read
```

Exemple 4: manipulation spécifique à l'ioctl

```text
avc: denied { ioctl } for path="/dev/cmx_ddlsw" dev="tmpfs" ino=10422
ioctlcmd=4d02 scontext=u:r:system_server:s0
tcontext=u:object_r:cmx_ddlsw_device:s0 tclass=chr_file permissive=0
```

Après avoir autorisé ioctl, spécifiez le béton iocmd basé sur le code source. Les règles originales suivent (`chr_file` diffère de `file`; l'orthographe originale de `allowxperm` est conservée). Vérifier contre le SDK cible avant utilisation.

```text
allow system_server cmx_ddlsw_device:file { ioctl };
allowxperm system_server cmx_ddlsw_device:file ioctl { 0x4d02 };
```

1. Un journal AVC peut révéler une seule défaillance de permission à la fois : après lecture est autorisée, écrire peut échouer ensuite. La source recommande un débogage contrôlé en mode permissif pour voir plus de dénis et réduire les essais répétés.

2. Les permissions de groupe dans les appareils ou utiliser des macros; la source favorise fortement les macros pour la compatibilité. Exemple :

```text
allow engsetmacaddr vfat:dir { search write add_name create};
```

### 3.2 Simplifier la génération de règles avec audit2allow {#32-simplifying-rule-generation-with-audit2allow}

1. Extraire les entrées refusées par AVC de logcat ou de sortie série; cet exemple extrait toutes les entrées correspondantes:

```text
$ adb shell "cat /proc/kmsg | grep avc" > avc_log.txt
```

2. Générer une politique avec audit2allow après que `source build/envsetup.sh` importe l'environnement. La source l'épelle également audio2allow ici ; ceci est enregistré comme une typo source.

```text
$ audit2allow -i avc_log.txt
```

3. Ajouter la politique générée au fichier te approprié, habituellement sous `/device/<company>/common/sepolicy` ou `/device/<company>/$DEVICE/sepolicy`. Déterminer le répertoire réel avec `get_build_var`, comme dans le chapitre 5. Examiner les autorisations plutôt que d'accorder aveuglément chaque règle générée.

### 3.3 Application des changements {#33-applying-changes}

Après les journaux, modifiez les fichiers de politique correspondants sous `$SDK/device/rockchip/common`. Reconstruisez et flashez `vendor.img` sur Android 8.0+ (`boot.img` sur les anciennes versions) pour valider. Pour Android 10.0 la source spécifie clignotant `odm.img` via fastboot.

## 4. Essais liés aux GMS {#4-gms-related-tests}

```text
GtsSecurityHostTestCases
CtsSecurityHostTestCases
```

## 5. Autorisations pour les nouveaux services de démarrage {#5-permissions-for-new-boot-services}

### 5.1 Ajout d'un service de cadre: redmine:179485 {#51-adding-a-framework-service-redmine179485}

Un service Java Binder peut être nécessaire pour appeler des interfaces framework ou fournir des interfaces spéciales aux applications:

```text
    @Override
    public void onStart() {
        publishBinderService("ccc_service", new BinderService());

        publishLocalService(CCCServiceInternal.class, new LocalService());

        Watchdog.getInstance().addMonitor(this);
        Watchdog.getInstance().addThread(mHandler);
    }
```

Lancez `get_build_var BOARD_PLAT_PRIVATE_SEPOLICY_DIR`. Dans le répertoire retourné, éditer `service.te`, par exemple `device/rockchip/common/sepolicy/private/service.te`, et insérer :

```text
type ccc_service, system_api_service, system_server_service, service_manager_type;
```

Ensuite, ajoutez cette association de contexte à `device/rockchip/common/sepolicy/private/service_contexts` dans le même répertoire pour inscrire le service. La source mentionne également un répertoire service_context. Vérifier la différence de nommage entre `ccc` ici et `ccc_service` ci-dessus.

```text
ccc u:object_r:ccc_service:s0
```

### 5.2 Service binaire Autostart: Android 7.1 {#52-autostart-binary-service-android-71}

Ajoutez un binaire ou un script à exécuter automatiquement au démarrage, comme `rockchip.sample.nougat.sh`.

```text
#! /system/bin/sh
echo "starting service..."
```

La première ligne de script doit identifier le shell; la source demande un espace après `!`, comme ci-dessus. Les fichiers modifiés dans cette section sont dans les répertoires retournés par `get_build_var BOARD_SEPOLICY_DIRS`.

Déclarez le service dans init.rc, tout fichier rc chargé ou tout nouveau fichier rc déclaré.

```text
service rockchip-sample-nougat-sh /system/bin/rockchip.sample.nougat.sh
    class main
    user root
    group root wifi
    oneshot
```

Syntaxe est `service service_name service_path`. Le script doit être exécutable et suivre le nom du service directement, avec une étiquette file_context. N'utilisez pas `/system/bin/sh xxx.sh`, ce qui fait que sh/shell le sujet du service plutôt que le script. `class` spécifie la phase de démarrage; ajuster selon les besoins. `oneshot` démarre une fois et sort. La source indique que les services non-autostart utilisent `disable` et `start servic_name` ; les deux orthographes sont enregistrés comme écrits et doivent être vérifiés par rapport à la syntaxe init.

Exemple de script-service incorrect :

```text
service rockchip-sample-nougat-sh /system/bin/sh /system/bin/rockchip.sample.nougat.sh
    class main
    user root
    group root wifi
    oneshot
```

Déclarez le domaine dans une nouvelle `rockchip_sample_nougat.te` sous la politique de sépolitie:

```text
type rockchip_sample_nougat, domain;
type rockchip_sample_nougat_exec, exec_type, file_type;

init_daemon_domain(rockchip_sample_nougat)
```

Étiquette l'exécutable et lie-le à la déclaration de te en ajoutant à la politique `file_contexts`:

```text
/system/bin/rockchip\.sample\.nougat\.sh u:object_r:rockchip_sample_nougat_exec:s0
```

Format: `service_path u:object_r:te_type_name_exec:s0`, correspondant au type de te déclaré. Observez le personnage d'échappement `\`. Ceci complète l'exemple.

### 5.3 Service binaire Autostart : Android 8.0+ {#53-autostart-binary-service-android-80}

Tous les fichiers sont dans des répertoires retournés par `get_build_var BOARD_SEPOLICY_DIRS`. L'exemple xxxservice ressemble à Android 7.1, mais le programme/script doit être sous fournisseur/bin/. 1. init.rc ou autre fichier rc:

```text
service xxxservice /vendor/bin/xxxservice
    class main
    oneshot
```

2. xxxservice.te: associez le type exec avec vendor_file_type aussi.

```text
type xxxservice, domain;
type xxxservice_exec, exec_type, vendor_file_type, file_type;
init_daemon_domain(xxxservice)
```

3. file_contexts: comme sur Android 7.1, ajouter:

```text
/vendor/bin/xxxservice u:object_r:xxxservice_exec:s0
```

### 5.4 Exemple de nouveau service binaire complet pour Android 7.1–9.0 (référence interne) {#54-complete-new-binary-service-example-for-android-7190-internal-reference}

```text
https://10.10.10.29/#/q/topic:%22npu+monitor+service%22
```

Il s'agit de l'adresse source du réseau interne; elle n'a pas été consultée et peut ne pas être disponible à l'extérieur.

### 5.5 Ajout d'un service HAL sur Android 8.0+ {#55-adding-a-hal-service-on-android-80}

Android 8.0 introduit hwservice; consulter la documentation Google pour le concept. Il prend en charge le matériel comme les modules NFC, empreintes digitales ou de reconnaissance de l'iris. Cet exemple ajoute un service NXP NFC HAL.

Ajouter un noeud d'instance : exécuter `get_build_var DEVICE_MANIFEST_FILE`, modifier le fichier retourné (par exemple `device/rockchip/common/manifest.xml`) et ajouter le noeud de service :

```text
 <hal format="hidl">
        <name>vendor.nxp.nxpnfc</name>
        <transport>hwbinder</transport>
        <version>1.0</version>
        <interface>
            <name>INxpNfc</name>
            <instance>default</instance>
        </interface>
    </hal>
```

Utilisez hwservice pour le démarrage unifié; rc exemple:

```text
service vendor.nxp.nxpnfc-1-0 /vendor/bin/hw/vendor.nxp.nxpnfc@1.0-service

    class hal
    user system
    group system
```

La déclaration de `class hal` dans rc le classe comme un service HAL ; la source dit que ces démarrages par hwservice à init ès début de phase hal.

Déclarez hwservice: exécutez `get_build_var BOARD_SEPOLICY_DIRS` et modifiez hwservice.te dans le répertoire retourné.

```text
type vnd_nxpnfc_hwservice, hwservice_manager_type;
```

Reliez l'étiquette exécutable du service : repérez le répertoire avec `get_build_var BOARD_SEPOLICY_DIRS` et modifiez file_contexts :

```text
/vendor/bin/hw/vendor\.nxp\.nxpnfc@1\.0-service u:object_r:nxpnfc_hal_exec:s0
```

Reliure l'instance manifeste : éditer hwservice_contexts sous `get_build_var BOARD_SEPOLICY_DIRS`. Vérifiez le nom de la nouvelle instance manifeste; il doit correspondre.

```text
vendor.nxp.nxpnfc::INxpNfc u:object_r:vnd_nxpnfc_hwservice:s0
```

Déclaration de service : créez nxpnfc.te dans le répertoire retourné par `get_build_var BOARD_SEPOLICY_DIRS`. La add_hwservice finale est nécessaire seulement lorsque le processus nfc démarre le nouveau service.

```text
type nxpnfc_hal, domain;
type nxpnfc_hal_exec, exec_type, vendor_file_type, file_type;
init_daemon_domain(nxpnfc_hal)
add_hwservice(nfc, vnd_nxpnfc_hwservice)
```

## 6. Dépannage Android 8.0+ {#6-android-80-troubleshooting}

### 6.1 Comment SELinux peut-il être désactivé sur Android 8.0+ ? {#61-how-can-selinux-be-disabled-on-android-80}

La source dit Android 8.0+ ne peut pas désactiver SELinux, seulement exécuter permissive. À la fin d'un journal de déni, `permissive=0` signifie que le déni est exécuté; `permissive=1` est informatif et que le déni ne bloque pas l'opération. Exécuter `adb shell getenforce` : permissive indique permissive, l'exécution indique Enforcing. Ceci décrit le contexte BSP source et ne remplace pas la validation de sécurité de la construction-cible.

### 6.12 Comment SELinux est-il changé en permissif? {#612-how-is-selinux-changed-to-permissive}

Ajouter `androidboot.selinux=permissive` à la ligne cmd. Identifiez d'abord la branche uboot :

```text
cd u-boot; git branch -a
```

develop: add to parameter.txt. next-dev: add to bootargs of the choiced node in a kernel dts, par exemple px30-android.dtsi.

### 6.13 Comment est autorisé activé dans le firmware utilisateur? {#613-how-is-permissive-enabled-in-user-firmware}

Après la section 6.12, appliquer le changement de source suivant sous système/noyau. C'est une référence de débogage, pas une politique de sécurité de production par défaut.

```text
kenjc@ubuntu:~/1_RK3326_P_29/system/core/init$ git diff
diff --git a/init/Android.mk b/init/Android.mk
index c4a6a50..58161ca 100644
--- a/init/Android.mk
+++ b/init/Android.mk
@@ -14,7 +14,7 @@ init_options += \
 else
 init_options += \
     -DALLOW_LOCAL_PROP_OVERRIDE=0 \
-    -DALLOW_PERMISSIVE_SELINUX=0 \
+    -DALLOW_PERMISSIVE_SELINUX=1 \
     -DREBOOT_BOOTLOADER_ON_PANIC=0 \
     -DWORLD_WRITABLE_KMSG=0 \
     -DDUMP_ON_UMOUNT_FAILURE=0
```

### 6.2 Pourquoi une application peut-elle toujours ne pas accéder à un nœud dans Permissive après avoir ajouté des permissions? {#62-why-can-an-app-still-not-access-a-node-in-permissive-after-adding-permissions}

La source identifie les permissions sensibles par `c512,c768` dans les journaux. Une tentative d'ajout à untrusted_app.te est :

```text
allow untrusted_app audio_device:chr_file { open write read };
```

Le déni suivant apparaît toujours :

```text
[ 141.935275] type=1400 audit(1546939304.786:43): avc: denied { write } for
pid=1836 comm="Thread-4" name="pcmC0D1c" dev="tmpfs" ino=11947
scontext=u:r:untrusted_app:s0:c512,c768 tcontext=
u:object_r:audio_device:s0 tclass=chr_file permissive=1
```

Tout d'abord, déterminez si le noeud est le audio_device sensible. Lorsque c'est possible, changez le répertoire/fichier auquel vous avez accès et réduisez la portée de ce type.

1. Identifiez le nœud exact à partir de la source ou des journaux, comme `/dev/pcmc00xx`.
2. Déclarez un nouveau type dans le fichier te pertinent, comme file.te:

```text
type test_audio_device, dev_type;
```

3. Relier le nœud exact au nouveau type dans file_context:

```text
/dev/pcmc00xx u:object_r:test_audio_device:s0
```

4. Ajouter ou modifier les autorisations requises :

```text
allow untrusted_app test_audio_device:chr_file { open write read };
```

La source dit également que sans la certification GMS de tels objets pourraient être assignés mlstrustedobject, mais explicitement décourage cela parce qu'il cause de graves problèmes de sécurité. Les éléments suivants sont conservés comme exemple de source dangereuse, et non comme recommandation :

```text
typeattribute audio_device mlstrustedobject;
```

### 6.3 Pourquoi un nouveau service ne démarre pas sur Android 8.0+ ? {#63-why-does-a-new-service-not-start-on-android-80}

Dépannage à l'aide du chapitre 5. Les nouveaux services sur Android 8.0+ appartiennent sous fournisseur.

### 6.4 Construisez l'échec après l'octroi des autorisations: jamais allow xxx {#64-build-failure-after-granting-permissions-neverallow-xxx}

La source attribue cette possibilité à des permissions trop larges et recommande de les restreindre en déclarant et en spécifiant les nœuds exacts nécessaires. Son renvoi croisé dit --section 2--Utilisez la règle réelle et ne jamais permettre le diagnostic pour localiser le problème plutôt que de supprimer les contraintes.

### 6.5 Commandes système via system() échouent dans les services binaires fournisseurs après Android 8.0 {#65-system-commands-via-system-fail-in-vendor-binary-services-after-android-80}

Le service de fournisseur PATH est dépassé par `/vendor/bin:/vendor/xbin`, donc il ne peut pas trouver de commandes dans la partition système.

```text
cc_binary {
    name: "sh_vendor",
    defaults: ["sh-defaults"],
    stem: "sh",
    vendor: true,
    cflags: [
        // Additional flags for vendor variant
        "-UMKSH_DEFAULT_PROFILEDIR",
        "-UMKSHRC_PATH",
        "-UMKSH_DEFAULT_EXECSHELL",
        "-DMKSH_DEFAULT_PROFILEDIR=\"/vendor/etc\"",
        "-DMKSHRC_PATH=\"/vendor/etc/mkshrc\"",
        "-DMKSH_DEFAULT_EXECSHELL=\"/vendor/bin/sh\"",
        "-DMKSH_DEFPATH_OVERRIDE=\"/vendor/bin:/vendor/xbin\"",
    ],
}
```

Ajouter le chemin système dans l'appel, par exemple :

```text
system("export PATH=$PATH:/system/bin; input tap 0 0");
```

système forks un processus enfant: ne pas appeler l'exportation et l'entrée séparément; exécutez-les ensemble en un seul appel.

### 6.6 Quels répertoires devraient être modifiés et comment les modifications prennent-elles effet? {#66-which-directories-should-be-edited-and-how-do-changes-take-effect}

Localiser les fichiers avec les commandes get_build_var dans chaque section. La source dit Android 8.0+ ne nécessite pas d'édition système/sepolicy; créer des fichiers cibles manquants. Les cartes de sortie de construction suivent; vérifier le PSF réel:

```text
BOARD_SEPOLICY_DIRS/BOARD_PLAT_PUBLIC_SEPOLICY_DIR -> vendor/etc/selinux
BOARD_PLAT_PRIVATE_SEPOLICY_DIR -> system/etc/selinux
```

### 6.7 Pourquoi les dénégations se poursuivent-elles après avoir permis ioctl? {#67-why-do-denials-continue-after-allowing-ioctl}

ioctl fonctionne directement sur les pilotes et couvre des milliers de commandes, donc les autorisations doivent identifier le béton cmd. Voir l'exemple 4 de la section 3.1.

## Notes d'édition et notes de source {#editorial-and-source-notes}

- Il n'existe pas de PDF anglais correspondant; l'anglais, le russe et l'allemand traduisent l'ensemble du corps technique chinois. Les six chapitres de dix pages sont conservés, y compris le contenu technique de la page 1. Il n'existe pas de chiffres techniques. Les tableaux de couverture non techniques, la liste des contenus et la classification sont omis.
- Les explications à l'intérieur des boîtes grises sont restaurées comme prose modifiable, pas mal classées comme code. Les journaux, les règles, Java, init, XML, patchs et des exemples de construction restent. Des fi ligatures de même position, un code fractionné, des explications déplacées et des enveloppes visuelles sont réparées.
- Les questions de source restent explicites : /system/bin/logwrapper versus /init; S0/s0; ccc/ccc_service; manquants allow semi-colons; chr_file/file and allowxperm; audio2allow; sepolicy.te=; désactivé; servic_name; context=mount; historique chemins et rôles d'image. Vérifier chaque cible par rapport au SDK. La numérotation de la source 6.12/6.13 est conservée.
- La source traite c512,c768 comme des permissions sensibles et suggère de restreindre les permissions résout les constructions de ne jamais admettre. Ce sont des explications sources, pas des diagnostics universels validés. L'exemple d'objet dangereux et son avertissement de risque grave demeurent.
- Les GTS/CTS sont des noms de test source, et non des résultats ArmSoM. Le lien interne n'a pas été consulté. Toutes les langues partagent le code restauré; la prose explicative n'est pas un code exécutable.

[Rockchip](https://www.rock-chips.com/) · [ArmSoM](https://docs.armsom.org/) · [AOSP SELinux](https://source.android.com/docs/security/features/selinux/customize)

{% endraw %}
