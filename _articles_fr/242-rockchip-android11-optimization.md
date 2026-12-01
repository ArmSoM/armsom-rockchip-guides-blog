---
title: 'Rockchip Android 11 Optimisation: démarrage, performance, mémoire et analyse'
description: 'Rockchip Android 11 Optimisation: Boot, Performance, Mémoire et Analyse — V1.0.0, ART, ZRAM, Bootchart, Perfetto'
excerpt: 'Rockchip Android 11 Optimisation: démarrage, performance, mémoire et analyse'
translation_key: 242-rockchip-android11-optimization
slug: 242-rockchip-android11-optimization
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android11
- optimisation
- ART
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Android 11 Optimisation: démarrage, performance, mémoire et analyse

Référence de la plateforme ArmSoM, en préservant le guide d'optimisation de la plate-forme Android Rockchip chinois 1.0.0 (document 290, 10 pages). Son nom de fichier spécifie Android 11, mais les exemples couvrent également RK3399 Android 7.1/Linux 4.4, Linux 4.19, Android 8.1+ et RK3568; ne les traitez pas comme un seul patch BSP. L'anglais, le russe et l'allemand traduisent la seule source chinoise. Il ne contient pas de chiffres techniques, donc aucun n'est inventé. Aucun ArmSoM ou autre matériel n'a été testé; tous les chiffres de temps, de score et de mémoire sont des exemples sources.

## Applicabilité et mise en garde de la source {#applicability-and-source-caveats}

- Il n'y a pas d'édition anglaise à comparer. Vérifiez chaque exemple historique contre son noyau, gouverneur, DTS, init syntaxe, ART et SDK; les nœuds peuvent ne pas exister dans un autre BSP. Ne pas désactiver AVB ou affaiblir SELinux dans la production pour des performances. La source exige explicitement de garder la trace pour le CTS. Enlever les pilotes uniquement pour le matériel absent; initialisation asynchrone et chargement .ko nécessitent une validation de dépendance/commande.
- Des fréquences de démarrage tactile plus élevées et des fréquences target_loads plus basses affectent la puissance et la chaleur. Pinner consomme une mémoire irréprochable; soyez prudent avec un petit DDR. La formulation source à un seul noyau contrastée avec RK3399 big/LETTLE est ambiguë : inspecter la topologie de la politique du CPU plutôt que d'assumer qu'un cluster signifie un noyau physique.
- file_contexts/genfs_contexts ne sont pas interchangeables sans envisager l'applicabilité du système de fichiers/étiquetage. Un système 32 bits doit encore satisfaire à l'application ABI, certification et exigences du produit.
- ART nomme speed-profile, tandis que les commentaires pour PRODUCT_DEXPREOPT_SPEED_APPS et PRODUCT_SYSTEM_SERVER_APPS spécifient la vitesse. Ces filtres ne sont pas assimilés silencieusement. `TARGET_ARCH_VARIANT := armv8-2a` est conservé; vérifiez que SDK l'accepte.
- Les quatre tableaux sont des exemples de sources, et non des tests A/B contrôlés. La table Pinner modifie également la version Android. L'installation d'Honneur de Kings 1.9G est d'environ 1:44 à 1:31; FilesGoogle avec DDR 3G/630MHz environ 2000ms à 1100ms; 1GB optimisation après une minute de ralenti environ 320MB à 450M. Aucune méthodologie manquante ni aucun avantage garanti n'est inventé.
- Le code conserve les commentaires et les recommandations originaux; deux correctifs de page croisée ont été joints et des enveloppes de ligne uniquement en format PDF ont été réparées. `...`, `do_something` et `xxxxx` restent des supports de place, pas des correctifs exécutables complets. La phrase explicative à l'intérieur du bloc de l'arpentage a été déplacée et traduite. Aucun flash, modification du système ou tests de singe n'ont été effectués.

## 1. Bouton {#1-u-boot}

Supprimer les fonctionnalités U-Boot inutilisées pour réduire le temps de chargement. La source propose également de désactiver la fonction de chargement/de boot série et, selon les exigences, de vérifier AVB. Les paramètres suivants permettent U-Boot AVB. La vérification invalidante affaiblit la chaîne de confiance de démarrage vérifiée; il ne s'agit pas d'une recommandation pour la production ou les appareils certifiés.

```text
CONFIG_ANDROID_AVB=y
CONFIG_AVB_LIBAVB=y
CONFIG_AVB_LIBAVB_AB=y
CONFIG_AVB_LIBAVB_ATX=y
CONFIG_AVB_LIBAVB_USER=y
CONFIG_RK_AVB_LIBAVB_USER=y
```

## 2. Amandes {#2-kernel}

### Optimisation du temps de démarrage {#boot-time-optimization}

#### Préparation : démarrage du noyau de mesure {#preparation-measure-kernel-startup}

Commencez par le premier log du noyau :

```text
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
```

Fin du chargement du noyau :

```text
[    1.259604] Freeing unused kernel memory: 3136K
```

L'intervalle entre les deux logs correspond à la durée de démarrage du noyau. `CONFIG_RK_CONSOLE_THREAD` est activé par défaut pour réduire l'impact de sortie série, de sorte que les horodatages ne sont pas 100% précis mais reflètent largement le temps écoulé.

#### Mesurer l'initialisation de chaque pilote {#measure-each-drivers-initialization}

Ajouter `initcall_debug` aux bootargs pour mesurer le chargement du pilote. Ce patch RK3568 permet la sortie diagnostique:

```text
+++ b/arch/arm64/boot/dts/rockchip/rk3568-android.dtsi
@@ -6,7 +6,7 @@

 / {
        chosen: chosen {
-               bootargs = "earlycon=uart8250,mmio32,0xfe660000 console=ttyFIQ0";
+               bootargs = "earlycon=uart8250,mmio32,0xfe660000 console=ttyFIQ0 initcall_debug loglevel=8";
        };
```

#### Trouver et optimiser les pilotes lents {#find-and-optimize-slow-drivers}

Deux façons de supprimer un module pilote:

1. Désactive sa configuration du noyau. C'est la seule option pour les modules sans nœuds DTS, y compris certaines fonctionnalités de débogage du noyau.

2. Désactivez son nœud DTS. L'élimination de la configuration réduit également la taille du noyau, non seulement le temps d'initialisation, mais empêche la réutilisation de ce noyau pour différents matériels via différents arbres de périphériques. Si le matériel n'utilise certainement jamais un module, l'exclure de la compilation est approprié. Les journaux d'initialisation suivants illustrent les pilotes lents.

```text
[    3.723183] initcall rknand_driver_init+0x0/0x40 returned -1 after 2261968 usecs
```

NAND prend environ 2.2s. Si NAND n'est pas nécessaire, supprimer `CONFIG_RK_NAND`.

```text
[    3.212658] ov5695 4-0036-1: Unexpected sensor id(000000),ret(-5)
[    3.213655] probe of 4-0036-1 returned 0 after 599822 usecs

... ...

[    3.052600] gc8034 4-0037: gc8034 read reg:0xf0 failed !
[    3.852833] gc8034 4-0037: gc8034 read reg:0xf1 failed !
[    3.852874] gc8034 4-0037: Unexpected sensor id(000000), ret(-6)
[    3.853169] probe of 4-0037 returned 0 after 1598844 usecs
```

ov5695 et gc8034, l'identifiant du capteur est en panne. Si ces capteurs sont physiquement absents, retirez `CONFIG_VIDEO_GC8034` et `CONFIG_VIDEO_OV5695` ou désactivez leurs nœuds DTS.

```text
[    0.412736] calling  tracer_init_tracefs+0x0/0x1d4 @ 1
[    0.524499] initcall tracer_init_tracefs+0x0/0x1d4 returned 0 after 109063 usecs
```

Cela correspond à `CONFIG_TRACING`. Le repérage supporte le débogage des performances, mais augmente la taille de l'image et le temps d'initialisation. La source propose de supprimer `CONFIG_FTRACE` et `CONFIG_TRACING` dans les constructions d'expédition, ce qui pourrait réduire le temps de démarrage d'autres modules. Toutefois, l'avertissement CTS ci-dessous a priorité pour les utilisateurs de CTS. Linux 4.19 a besoin de ce correctif pour éviter une erreur de construction après suppression:

```text
diff --git a/drivers/staging/android/ion/ion_trace.h b/drivers/staging/android/ion/ion_trace.h
index 8233691a73eb..4ac3c3786448 100644
--- a/drivers/staging/android/ion/ion_trace.h
+++ b/drivers/staging/android/ion/ion_trace.h
@@ -14,6 +14,7 @@
 #include <linux/tracepoint.h>

 #ifndef __ION_PTR_TO_HASHVAL
+#ifdef CONFIG_FTRACE
 static unsigned int __ion_ptr_to_hash(const void *ptr)
 {
        unsigned long hashval;
@@ -24,6 +25,7 @@ static unsigned int __ion_ptr_to_hash(const void *ptr)
        /* The hashed value is only 32-bit */
        return (unsigned int)hashval;
 }
+#endif
```

Avertissement : Les utilisateurs de CTS ne doivent pas modifier ftrace. L'enlever empêche la systrace et les fonctions connexes et provoque des défaillances CTS.

Tailler le noyau sur le matériel réel; les exemples concernent les modules optionnels. Pour les modules requis avec un démarrage long, envisager les deux approches suivantes.

1. Déplacer les opérations coûteuses dans les éléments de travail Linux pour une exécution parallèle sans bloquer l'initialisation du pilote.

2. Envisagez de charger le pilote comme module `.ko`.

### Optimisation des performances {#performance-optimization}

### Coup de pouce {#touch-boost}

L'activité tactile/mouse augmente la vitesse du processeur. Les valeurs par défaut évitent normalement la fréquence maximale pour équilibrer la puissance et les performances. Pour les charges de travail sensibles à la latence, la source suggère de porter la fréquence pertinente à son maximum; cet exemple de RK3399 Linux 4.4 l'illustre. Vérifiez d'abord les limites thermiques et de puissance.

```text
diff --git a/drivers/cpufreq/cpufreq_interactive.c b/drivers/cpufreq/cpufreq_interactive.c
index 7a627216ac39..cad6026da0f5 100644
--- a/drivers/cpufreq/cpufreq_interactive.c
+++ b/drivers/cpufreq/cpufreq_interactive.c
@@ -1329,9 +1329,9 @@ static void rockchip_cpufreq_policy_init(struct cpufreq_policy *policy)
        if (policy->cpu == 0) {
                tunables->hispeed_freq = 1008000;
                tunables->touchboostpulse_duration_val = 500 * USEC_PER_MSEC;
-               tunables->touchboost_freq = 1200000;
+               tunables->touchboost_freq = 1416000;
        } else {
-               tunables->hispeed_freq = 816000;
+               tunables->hispeed_freq = 1800000;
        }

        index = (policy->cpu == 0) ? 0 : 1;
```

RK3399 a des noyaux gros/LETTLE, donc l'exemple change deux endroits. Pour le cas de la source, modifier cette branche :

```text
if (policy->cpu == 0)
```

Appliquer le changement à l'intérieur de cette branche.

### CPU target_loads {#cpu-target_loads}

En plus du régulateur de fréquence choisi, Linux balance la fréquence avec charge. `target_loads` définit le seuil de charge applicable à ce nœud:

```text
/sys/devices/system/cpu/cpufreq/policy0/interactive/target_loads
```

Une valeur plus faible facilite l'accès aux fréquences plus élevées. La valeur par défaut décrite est 90 : à chaque fréquence, la charge de 90% déclenche une augmentation. Des valeurs plus faibles peuvent favoriser la réactivité à un coût de puissance. La plupart des produits ont besoin des deux, donc fixer des objectifs de charge pour les points de fréquence multiples. Le patch suivant RK3399 Android 7.1 démontre cet équilibre.

```text
commit 0d73bc800b4fdd9a4b5d4a31d521e1e897b107e2
Author: Wenping Zhang <wenping.zhang@rock-chips.com>
Date:   Tue Dec 25 15:21:29 2018 +0800

    change the target_loads of cpu frequence policy for cpuB.

    previous target_loads is 65, which will cause cpu increase to
    high freqence when load is low, so we change the target_loads
    to make sure cpu will transmit to high frequence when cpu load
    is high and make sure cpu will stay in low frequence when load
    is low.

    Change-Id: I3c99039ac79d5915f1186994d7c2f58ffcbdd581
    Signed-off-by: Wenping Zhang <wenping.zhang@rock-chips.com>

diff --git a/init.tablet.rc b/init.tablet.rc
index faac269..8b535ec 100755
--- a/init.tablet.rc
+++ b/init.tablet.rc
@@ -19,7 +19,7 @@ on boot
     write /dev/cpuset/background/cpus 0
     write /dev/cpuset/system-background/cpus 0-3
     write /dev/cpuset/top-app/cpus 0-5
-    write /sys/devices/system/cpu/cpufreq/policy4/interactive/target_loads 65
+    write /sys/devices/system/cpu/cpufreq/policy4/interactive/target_loads "65 1008000:70 1200000:75 1416000:80 1608000:90"
     ioprio rt 4
service lan_bridge_on /system/bin/sh /system/bin/lan_bridge_on.sh
```

Pour plus de détails sur target_loads, voir le noyau `Documentation/cpu-freq/governors.txt`.

## 3. Android {#3-android}

### Optimisation du temps de démarrage {#boot-time-optimization-1}

`init.rc` prend en charge les fréquences CPU/DDR fixes pendant le démarrage par défaut; la source signale une amélioration notable du démarrage.

Pour les actions supplémentaires, ajouter à `init.rc` :

```text
on early-init
    do_something

on property:sys.boot_completed=1
    do_some_resume
```

### Améliorer l'efficacité des E/S {#improve-io-efficiency}

La mise en marche implique des E/S séquentielles substantielles. Le réglage de lecture peut améliorer le débit et le temps de démarrage. L'exemple SDK utilise `mmcblk2` et plusieurs partitions fortement lues. Vérifier les partitions réelles du périphérique et appliquer des modifications analogues à d'autres partitions fortement lues.

```text
on late-fs
    # boot time fs tune
    write /sys/block/mmcblk2/queue/iostats 0
    write /sys/block/mmcblk2/queue/read_ahead_kb 2048
    write /sys/block/mmcblk2/queue/nr_requests 256
    write /sys/block/dm-0/queue/read_ahead_kb 2048

on property:sys.boot_completed=1
    # end boot time fs tune
    write /sys/block/mmcblk2/queue/read_ahead_kb 128
    write /sys/block/mmcblk2/queue/nr_requests 128
    write /sys/block/dm-0/queue/read_ahead_kb 128
    write /sys/block/mmcblk2/queue/iostats 1
```

DTS peut lier l'ordre d'initialisation EMMC :

```text
aliases {
    mmc0 = &sdmmc0;
    mmc1 = &sdmmc1;
    mmc2 = &sdhci;
    mmc3 = &sdmmc2;
};
```

#### Vérifier si le service est anormal pendant le démarrage {#check-for-abnormal-service-waits-during-boot}

Corrélation de l'arpentage avec les journaux de démarrage. Si une tâche s'exécute sur un seul thread, déterminez si elle bloque la séquence de démarrage.

### Optimiser la politique de SELinux {#optimize-selinux-policy}

La source décrit les nœuds d'étiquette du périphérique à travers file_contexts ou genfs_contexts et les contraste comme suit. Leur applicabilité réelle dépend du système de fichiers et du contexte politique; ils ne sont pas librement interchangeables.

1. file_contexts prend en charge la correspondance d'expression régulière, mais la source le décrit comme plus lent.

2. genfs_contexts ne supporte pas les expressions régulières et est décrit comme plus rapide. Évitez les combinaisons inutiles de joker et utilisez genfs_contexts le cas échéant pour réduire le temps de chargement des politiques.

### Optimisation des performances {#performance-optimization-1}

### Service de pinner {#pinner-service}

Android 7.1 et plus tard peut pincer des modules sélectionnés en mémoire pour éviter les expulsions/rechargement répétés. Rockchip Android 11 préconfigure les modules fréquemment utilisés sous:

```text
vendor/rockchip/common/apps:
RockchipPinnerService
```

Cette application est un module de superposition; la construction distingue automatiquement les systèmes 32-bit et 64-bit. Activez-le en ajoutant à `device.mk` :

```text
PRODUCT_PACKAGES += RockchipPinnerService
```

1. Pour Android 10.0 et plus tôt, consultez cette source APK et modifiez directement `config.xml` dans frameworks/base, en sélectionnant vous-même les fichiers 32 bits/64 bits.

2. Utilisez `lsof` pour inspecter l'utilisation de la bibliothèque. Les bibliothèques de référence sont largement utilisées par system_server et d'autres processus, rendant le pinning utile. Ajouter des bibliothèques gaspille aveuglément la mémoire et peut réduire les performances; adapter les choix à la charge de travail.

3. Pinning consomme de la mémoire ; évitez de l'essayer sur des appareils avec peu de DDR.

4. La source signale des scores plus élevés pour AnTuTu et suggère de considérer quand la RAM est suffisante. Sa comparaison après avoir permis PinnerService sur RK3399 -Excavator -Suivant ; cela compare également différentes versions Android et n'isole pas l'effet du service.

| Version Android | Score de l'AnTuTu |
| --- | --- |
| androïde 10,0 | environ 13w (130.000) |
| androïde 11,0 | environ 14,3w (143 000) |

#### Optimisation spécifique de la charge de travail {#workload-specific-optimization}

Voir la référence AOSP de la source: https://source.android.com/devices/bootloader/boot-image-profiles

Avertissement : modifier le profil après un seul scénario utilisateur peut ralentir le démarrage du périphérique et l'exécution APK.

### Utiliser un système 32 bits {#use-a-32-bit-system}

La source rapporte une meilleure réactivité globale avec Android 32 bits sur les appareils de DDR à faible capacité ou à basse fréquence. Ajouter à `BoardConfig.mk`, après vérification des exigences de l'application et de la plateforme:

```text
TARGET_ARCH := arm
TARGET_ARCH_VARIANT := armv8-2a
TARGET_CPU_ABI := armeabi-v7a
TARGET_CPU_ABI2 := armeabi

TARGET_2ND_ARCH :=
TARGET_2ND_ARCH_VARIANT :=
TARGET_2ND_CPU_ABI :=
TARGET_2ND_CPU_ABI2 :=
TARGET_2ND_CPU_VARIANT :=
```

### Configurer la compilation ART {#configure-art-compilation}

La source propose une liste d'applications de base et une compilation guidée par profil utilisant `speed-profile` pour améliorer les performances de lancement/exécution. Les exemples ci-dessous sélectionnent le filtre `speed` pour les applications listées; conservez cette distinction. Les commentaires décrivent les applications de base, les applications résidentes comme SystemUI obtenant seulement une autre opportunité de profilé-guidé après le redémarrage, et l'avantage possible d'utiliser toujours AOT pour eux. Les applications de serveur système sont également par défaut à la vitesse.

```text
# ⼀个应⽤列表，⽤于列出哪些应⽤已被确定为产品的核⼼应⽤。
# 添加后将使⽤ speed 编译过滤器对其进⾏编译。
# 注意，常驻应⽤（如 SystemUI）只有在下次系统重新启动时才有机会使⽤配置⽂件引导型编译。
# 因此对于产品来说，让这些应⽤始终采⽤ AOT 编译可能会更好。
PRODUCT_DEXPREOPT_SPEED_APPS += \
    Settings \
    Camera2 \
    ...

# 系统服务器加载的应⽤的列表。这些应⽤将默认使⽤ speed 编译过滤器进⾏编译
PRODUCT_SYSTEM_SERVER_APPS += \
    FilesGoogle \
    Settings \
    ...
```

Comparaison source-temps de lancement avant/après l'activation, DDR 3G/630MHz:

| FichiersGoogle | Heure de lancement: je démarre -S -W |
| --- | --- |
| PRODUCT_DEXPREOPT_SPEED_APPS non ajouté | environ 2000ms |
| PRODUCT_DEXPREOPT_SPEED_APPS ajouté | environ 1100ms |

La source dit que PRODUCT_SYSTEM_SERVER_APPS fonctionne mieux avec un système 32 bits sur les appareils DDR basse fréquence.

Autrement, il ne peut qu'augmenter l'utilisation du système de stockage sans avantage évident.

#### Essai de compilation manuelle {#manual-compilation-test}

```text
adb shell cmd package compile -m speed-profile -f com.android.settings
```

#### Filets de compilation et affinité CPU {#compilation-threads-and-cpu-affinity}

Depuis Android 11, les options de compilation permettent plusieurs fils de compilateur sur un ensemble de processeurs choisi:

1. `dalvik.vm.boot-dex2oat-cpu-set`: CPUs pour les fils dex2oat pendant le démarrage.

2. `dalvik.vm.image-dex2oat-cpu-set`: CPUs pour dex2oat lors de la compilation des images de démarrage.

3. `dalvik.vm.dex2oat-cpu-set`: CPUs pour les fils dex2oat après démarrage.

4. `dalvik.vm.dex2oat-threads`: compilation multifils. Exemple :

```text
PRODUCT_PRODUCT_PROPERTIES += \
    dalvik.vm.dex2oat-cpu-set=0,1,2,3 \
    dalvik.vm.boot-dex2oat-threads=4 \
    dalvik.vm.dex2oat-threads=4
```

Correspondez au nombre de fils dex2oat au nombre de CPU sélectionné pour éviter les conflits inutiles entre CPU et E/S.

Plusieurs fils peuvent améliorer la vitesse d'installation de l'APK, en particulier pour les grands APK. Comparaison des sources:

| Honneur des Rois (1.9G) | time adb installer *.apk |
| --- | --- |
| N/A | vers 1h44 |
| 4 fils | vers 1 h 31 |

## 4. Optimisation des dispositifs à faible mémoire {#4-low-memory-device-optimization}

Pour les périphériques 1GB, améliorer l'utilisation de ZRAM et récupérer périodiquement les caches de fichiers et les pages anonymes des processus de fond. La source indique un niveau global de mémoire acceptable pour l'utilisation typique de 1GB. Obtenez l'archive de patch ci-dessous et appliquez-le selon son README.

```text
RKDocs/android/patches/memory_optimization/MemoryReclaim_*.tar.gz
```

| Mémoire libre après le démarrage et une minute de ralenti | adb shell dumpsys meminfo |
| --- | --- |
| N/A | environ 320MB |
| Après optimisation | environ 450 millions d'euros |

L'archive comprend une certaine affinité des fonctions, l'ajuster aux besoins réels du produit.

## 5. Outils d'analyse {#5-analysis-tools}

### organigramme d'amorçage {#bootchart}

bootchart analyse le démarrage Linux, recueillant l'heure de début de chaque processus et l'activité CPU/I/O et rendant une image. Android peut l'utiliser aussi. Activez-le manuellement avec les commandes suivantes pour identifier les services coûteux et l'optimisation du temps de démarrage cible; la source se réfère également à l'utilisation des ressources CPU/ROM.

```text
adb shell 'touch /data/bootchart/enabled'
adb reboot
# 开机后，pull出相关数据⽂件
adb shell 'tar -czf /sdcard/bootchart.tgz /data/bootchart'
adb pull /sdcard/bootchart.tgz .
bootchart bootchart.tgz -o bootchart.png
```

Les commandes produisent une image de l'utilisation des ressources de service. Utilisez également le script SDK `./system/extras/boottime_tools/bootanalyze/bootanalyze.py -h`; ajoutez `-b` pour capturer le répertoire de démarrage.

### Régler la priorité CPU/I/O et l'ordre de démarrage pour éviter les disputes simultanées {#adjust-cpuio-priority-and-startup-ordering-to-avoid-simultaneous-contention}

Utilisez `priority` et `ioprio` dans init.rc pour ajuster les priorités CPU et E/S. L'exemple de service privilégié de la source suit; ces valeurs ne sont pas un défaut de sécurité universel.

```text
service xxxxx /vendor/bin/hw/xxxx
    user root
    group root system
    priority -20
    ioprio rt 0
    writepid /dev/cpuset/foreground/tasks
```

### Analyse de la mémoire {#memory-analysis}

Android 11 noyaux peuvent collecter des informations dmabuf pour analyser la mémoire DMA:

```text
cat /d/dma_buf/bufinfo
cat /d/dma_buf/bufprocs
```

Le SDK ajoute une option singe pour capturer l'information dmabuf dans des conditions de faible mémoire. Utilisez le patch suivant comme référence et modifiez le singe pour saisir des preuves utiles en cas d'échec.

```text
development:
commit f82c5582bfc5f1fb9fcf46c9716e5f414bf89c84
Author: Bian Jin chen <kenjc.bian@rock-chips.com>
Date:   Fri Apr 2 16:20:38 2021 +0800

    Capture dmabuf info when the device is in low memory.

    Use: monkey ** --dump-dmabuf
    Example: monkey --throttle 200 --ignore-crashes \
            --ignore-timeouts --ignore-security-exceptions --dump-dmabuf -v -v 5000000

    Signed-off-by: Bian Jin chen <kenjc.bian@rock-chips.com>
    Change-Id: Ic0c0629158ef45db2cea4bbe30b9147cf4023363
```

### Capturer des traces avec Perfetto {#capture-traces-with-perfetto}

Android 9.0 et plus tard prend en charge le traçage côté appareil suivi en tirant le fichier et le visionnant dans un navigateur.

1. Activer la recherche de système dans les options de développeur. Activer en option Afficher la configuration rapide pour ajouter un commutateur de capture à la nuance de notification.

2. Après capture, tirez le fichier trace avec adb:

```text
adb pull data/local/traces .
```

3. Ouvrir https://ui.perfetto.dev/#!/

4. Ouvrez le fichier de trace pour inspecter les données capturées.

5. L'option Open de la source avec l'interface utilisateur léguée affiche la systrace à l'ancien format. La disponibilité de l'interface peut différer du guide 2021.

[Rockchip](https://www.rock-chips.com/) · [ArmSoM](https://docs.armsom.org/)

{% endraw %}
