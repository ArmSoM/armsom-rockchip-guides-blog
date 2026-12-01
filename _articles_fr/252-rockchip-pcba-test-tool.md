---
title: Guide de développement d'outil de test PCBA Rockchip
description: Guide de développement d'outil de test PCBA Rockchip
excerpt: Guide de développement d'outil de test PCBA Rockchip
translation_key: 252-rockchip-pcba-test-tool
slug: 252-rockchip-pcba-test-tool
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- Rockchip
- ArmSoM
- Android
- PCBA
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide de développement d'outil de test PCBA Rockchip

Édition technique complète du RK-KF-YF-264 V1.3 bilingue : aperçu, essais, configuration, extensions de paramètres/tests, interfaces, rotation et instructions de construction/d'exécution. Le contexte de version technique conserve la détection automatique Bluetooth après Android 5.0 et V1.3 pour Android 10.0. Il s'agit de la portée historique de la source; vérifier le PSF cible. Aucun essai matériel n'a été effectué. Chinois/Anglais suivent leurs passages sources respectifs; Russe/Allemand sont des traductions complètes. Il n'existe pas d'images techniques ou de tableaux dans la source; aucune n'est inventée. Les dates de couverture, les avertissements, les coordonnées, l'audience et l'historique des révisions sont supprimés.

Audit : pages continues jointes; explications d'interfaces transférées des commentaires à la prose entièrement traduite; commentaires de code chinois abrégés localisés. Les sources sont conservées : UST HOST/USB HOST, test_cong.cfg/test_config.cfg, Expample, Boardconfig.mk boyau, l'énoncé de programme non utilisé par rapport à la configuration case1/case2, et le placement de codec dans des tests automatiques malgré la catégorie=1. Les guillemets Curly module_args, erreurs/n, ...... et les conditions non mises en œuvre appartiennent à l'exemple source, pas un programme directement compilable. Le chinois décrit plus précisément les réactions acoustiques que l'anglais - -bruit; le russe/allemand conserve cette spécificité. Formatage efface les données : vérifier les supports et sauvegarder. Protéger la confidentialité de l'enregistrement et l'audition lors des tests audio. Aucun test, formatage ou construction n'a été exécuté.

<!-- source:bilingual p2 unit:0 -->

## Aperçu {#overview}

<!-- source:bilingual p2 unit:1 -->

L'outil de test PCBA est utilisé pour identifier rapidement les caractéristiques du produit en cas de défaillance pendant la production afin d'améliorer l'efficacité de la production. Les éléments de test actuels comprennent le panneau (LCD), le sans fil (Wi-Fi), Bluetooth, DDR/eMMC mémoire, carte SD, USB HOST, KEY, écouteur haut-parleur (Codec).

<!-- source:bilingual p2 unit:2 -->

Ces éléments d'essai comprennent des éléments d'essai automatiques et des éléments d'essai manuels. Réseau sans fil, DDR/eMMC, Ethernet sont des éléments de test automatiques, tandis que clé, carte SD, hôte USB, Codec sont des éléments de test manuels.

<!-- source:bilingual p2 unit:3 -->

L'outil configure les éléments de test à travers le fichier de configuration test_config.cfg, et peut ajouter de nouveaux éléments de test selon les exigences. Pour la configuration détaillée, veuillez consulter l'instruction de configuration -.

<!-- source:bilingual p3 unit:4 -->

## Présentation de l'élément d'essai {#test-item-introduction}

<!-- source:bilingual p3 unit:5 -->

Les éléments d'essai sont divisés en éléments d'essai automatiques et en éléments d'essai manuels.

<!-- source:bilingual p3 unit:6 -->

Le système teste et juge automatiquement le résultat du test pour les éléments d'essai automatiques, tels que le réseau, la mémoire, etc. Bien qu'il exige des gens d'aider à tester ou à juger le résultat du test pour les éléments de test manuel, tels que l'enregistrement audio, KEY, disque U, carte SD, etc.

<!-- source:bilingual p3 unit:7 -->

Il y a deux couleurs -red et -yellow pour afficher séparément l'état de test différent pour les éléments de test.

<!-- source:bilingual p3 unit:8 -->

Jaune : l'objet en attente d'un test ou en cours de test, il affichera [PASS] après avoir été testé avec succès.

<!-- source:bilingual p3 unit:9 -->

Rouge: échec de l ' essai

<!-- source:bilingual p3 unit:10 -->

### Éléments d'essai automatiques {#automatic-test-items}

<!-- source:bilingual p3 unit:11 -->

#### Détection de la capacité DDR/EMMC {#ddremmc-capacity-detection}

<!-- source:bilingual p3 unit:12 -->

La détection de capacité DDR/EMMC est l'élément d'essai automatique, qui affichera automatiquement la taille DDR et EMMC du dispositif actuel avec l'unité GB. En général, la capacité de DDR est 1GB, 2GB, 4GB, etc., tandis que la capacité EMMC est 2GB, 4GB, 8GB, 16GB, 32GB, 64GB, 128GB, etc. Voici l'exemple du résultat du test : -Mémorisation système : [PASS] { DDR:2GB,EMMC:16GB }

<!-- source:bilingual p3 unit:13 -->

#### Réseau sans fil (essai Wi-Fi) {#wireless-network-wi-fi-test}

<!-- source:bilingual p3 unit:14 -->

Wi-Fi est l'élément de test automatique. Il va automatiquement scanner l'AP environnant et afficher le nom et la force du signal de l'AP qui a le plus fort signal. La résistance du signal s'affiche de 0 à 4 bars en fonction de la résistance du PA. Le résultat du test est: `network: [Pass] { -AP WIFI -Score du signal 4 bars }-

<!-- source:bilingual p3 unit:15 -->

#### Essai Ethernet {#ethernet-test}

<!-- source:bilingual p3 unit:16 -->

Il y a deux méthodes d'essai. La valeur par défaut est de tester la fonction de communication Ethernet en ping. Envoyez 5 paquets, recevez 5 paquets, 0 paquet est perdu. Le site local et le site cible ping sont modifiés dans external/rk-pcba-test/res/test_cong.cfg.

<!-- source:bilingual p3 unit:17 -->

L'autre méthode d'essai consiste à déterminer si la carte réseau est activée ou non. Il y aura un site internet inet6 si la carte réseau est activée, comme -(inet6 addr: fe80::c8eb:eaff:fe6d:730d/64 Portée:Link.

<!-- source:bilingual p3 unit:18 -->

Si le site internet inet6 est détecté, il est considéré comme normal. (cette méthode ne peut pas confirmer si la communication réseau est normale ou non). Si vous devez utiliser cette méthode pour tester Ethernet, vous devez modifier external/rk-pcba-test/lan_test.c. Il suffit de commenter -use_ping = 1;- dans le fichier c.

<!-- source:bilingual p4 unit:19 -->

#### Essai d'écouteur/parleur (codec) {#earphonespeaker-codec-test}

<!-- source:bilingual p4 unit:20 -->

Le test Codec a deux modes : jouer pendant l'enregistrement, jouer avant l'enregistrement. L'efficacité de l'essai avant le mode d'enregistrement est relativement faible, et il n'y a pas de bruit lors de l'utilisation de haut-parleur. Vous pouvez sélectionner ce mode lors de l'utilisation de haut-parleur. L'efficacité de test de la lecture en mode enregistrement est élevée, mais il y a du bruit lors de l'utilisation de haut-parleur. Vous pouvez sélectionner ce mode lors de l'utilisation de l'écouteur. Le volume d'enregistrement après test change en fonction de l'entrée réelle, avec une plage de 0 à 100%: - Volume d'enregistrement: [25%] - (configuration du mode se réfère à l'instruction de configuration dans ce document).

<!-- source:bilingual p4 unit:21 -->

#### Essai Bluetooth {#bluetooth-test}

<!-- source:bilingual p4 unit:22 -->

Le test Bluetooth est l'élément de test automatique. Lorsque la détection est activée, le système détecte et affiche automatiquement PASS ou FAIL en fonction du résultat du test.

<!-- source:bilingual p4 unit:23 -->

Le test Bluetooth utilise le port /dev/ttyS0 par défaut. Si le port utilisé n'est pas ttyS0, il faut modifier le fichier de configuration : hardware/broadcom/libbt/conf/rockchip/rksdk/bt_vendor.conf, en changeant UartPort dans bt_vendor.conf vers le port utilisé.

<!-- source:bilingual p4 unit:24 -->

### Éléments d'essai manuels {#manual-test-items}

<!-- source:bilingual p4 unit:25 -->

#### Essai de la carte SD {#sd-card-test}

<!-- source:bilingual p4 unit:26 -->

Une fois la carte SD insérée, le système exécutera la détection automatique. Après la détection, l'écran affiche si la carte SD est passée ou non. Si elle est passée, elle affichera les informations de capacité de la carte SD.

<!-- source:bilingual p4 unit:27 -->

La carte SD doit être au format FAT32. D'autres formats ne sont pas pris en charge! La carte entière ne peut avoir qu'une seule partition. Si la carte ne répond pas à l'exigence, veuillez la formater au format standard en formatant.

<!-- source:bilingual p4 unit:28 -->

#### Essai de la clé USB HOST {#usb-host-test}

<!-- source:bilingual p4 unit:29 -->

USB HOST utilise habituellement le disque U pour tester. Après avoir inséré le disque U, il va automatiquement détecter. Après la détection, il affichera si pass ou non, et affichera les informations de capacité du disque U.

<!-- source:bilingual p4 unit:30 -->

Comme la carte SD, le disque U doit être au format FAT32. D'autres formats ne sont pas pris en charge! La carte entière ne peut avoir qu'une seule partition. Si elle ne répond pas à l'exigence, veuillez la formater au format standard en formatant.

<!-- source:bilingual p5 unit:31 -->

## Instructions de configuration du fichier {#configuration-file-instruction}

<!-- source:bilingual p5 unit:32 -->

PCBA tous les éléments de test sont configurés par le script de configuration test_config.cfg, qui est in-Android SDK-Y/bootable/recovery/pcba_core/res/test_config.cfg. Les utilisateurs peuvent configurer le fichier test_config.cfg en fonction de la configuration matérielle du projet, déterminer quels modules tester et transférer les paramètres relatifs pour le programme de test.

<!-- source:bilingual p5 unit:33 -->

Le script utilise le format de fichier ini, qui se compose de segment, clé et valeur. Généralement, un segment représente une configuration de module. Actuellement, le fichier de configuration est nécessaire pour utiliser l'encodage UTF-8, et d'autres formats de compilation peuvent causer une erreur inconnue.

<!-- source:bilingual p5 unit:34 -->

### 1.3.1 Exemple de fichier de configuration {#131-configuration-file-example}

<!-- source:bilingual p5 unit:35 -->

```text
[example]
display_name= "Example"
activated = 1
program = "example.sh"
category = 0
[example]
```

<!-- source:bilingual p5 unit:36 -->

#### [exemple] / Exemple {#example--example}

<!-- source:bilingual p5 unit:37 -->

Exemple représente un nom de module de configuration. Si c'est le nom du module dans le fichier cfg, il ne peut pas être modifié, sinon cela fera que certains éléments de test ne seront pas démarrés par système de test.

<!-- source:bilingual p5 unit:38 -->

#### display_name {#display_name}

<!-- source:bilingual p5 unit:39 -->

display_name représente le nom du module de test affiché sur l'écran. Il peut être modifié selon vos besoins. Le nom peut être jusqu'à 64 octets, et si elle est nulle, le programme de test ne sera pas exécuté.

<!-- source:bilingual p5 unit:40 -->

#### activé {#activated}

<!-- source:bilingual p5 unit:41 -->

Activé représente s'il faut tester ou non ce module, 0: ne pas tester ce module, 1: tester ce module.

<!-- source:bilingual p5 unit:42 -->

#### programme {#program}

<!-- source:bilingual p5 unit:43 -->

Actuellement, il n'est pas utilisé. Pas besoin de configurer.

<!-- source:bilingual p5 unit:44 -->

#### Catégorie {#category}

<!-- source:bilingual p5 unit:45 -->

La catégorie représente la méthode d ' essai, 0: essai automatique, 1: essai manuel.

<!-- source:bilingual p5 unit:46 -->

#### Exemple {#example}

<!-- source:bilingual p6 unit:47 -->

```text
[Key] // key test
display_name= "Key"
activated = 1 // test this item
program = "keytester"
category = 1 // manual test
```

<!-- source:bilingual p6 unit:48 -->

### Configuration des éléments d'essai spécifiques {#configuration-of-specific-test-items}

<!-- source:bilingual p6 unit:49 -->

#### Essai audio {#audio-test}

<!-- source:bilingual p6 unit:50 -->

```text
[Codec]
display_name= "Codec"
activated = 1 // test this item
program = "case1" //case1, case2
category = 1 // manual test
run_type = 1
delay = 5
volume = 40
```

<!-- source:bilingual p6 unit:51 -->

##### Décision 1 {#case1}

<!-- source:bilingual p6 unit:52 -->

Jouer avant d'enregistrer le mode, l'efficacité de test est relativement faible, il n'y a pas de bruit lors de l'utilisation d'un haut-parleur, vous pouvez sélectionner ce mode lors de l'utilisation d'un haut-parleur.

<!-- source:bilingual p6 unit:53 -->

##### Décision 2 {#case2}

<!-- source:bilingual p6 unit:54 -->

Enregistré en mode lecture, l'efficacité du test est élevée, il y a du bruit lors de l'utilisation d'un haut-parleur, vous pouvez sélectionner ce mode lors de l'utilisation d'un écouteur.

<!-- source:bilingual p6 unit:55 -->

#### Essai Bluetooth {#bluetooth-test-1}

<!-- source:bilingual p6 unit:56 -->

```text
[bluetooth]
display_name= "bluetooth"
activated = 1
program =
category =
run_type = 1
chip_type = "" ; rk903, mt6622, rda587x, rda5990,rtk8723as
```

<!-- source:bilingual p6 unit:57 -->

chip_type est de sélectionner le type de chipset BT correspondant. Il est nul par défaut, c'est-à-dire pour ne pas tester BT. Il n'y a pas besoin de sélectionner après Android5.0, et le système l'identifiera automatiquement.

<!-- source:bilingual p6 unit:58 -->

#### Essai du capteur {#sensor-test}

<!-- source:bilingual p6 unit:59 -->

```text
[allsensor]
display_name= "allsensor"
activated = 0
program = ""
category = 0
run_type = 1
sensor_type = 39
```

<!-- source:bilingual p7 unit:60 -->

sensor_type est le type de capteur sélectionné. 1 : GSENSOR, 2 : GYROSCOPE, 4 : COMPASSE, 8 : LSENSOR, 16 : PSENSOR, 32 : GSENSOR_CALIBRATE. Si nécessaire, il suffit de calculer la somme des valeurs correspondant aux types de capteurs. La valeur par défaut de sensor_type est 39, soit GSENSOR_CALIBRATE(32)+COMPASS(4)+GYROSCOPE(2)+GSENSOR(1).

<!-- source:bilingual p7 unit:61 -->

#### Essai de la caméra {#camera-test}

<!-- source:bilingual p7 unit:62 -->

```text
[camera]
display_name = "camera"
activated = 1
category = 0
program = ""
number = 2
```

<!-- source:bilingual p7 unit:63 -->

Le nombre représente la quantité de la caméra à tester. Il supporte 2 caméras au maximum.

<!-- source:bilingual p7 unit:64 -->

Si vous devez ajouter un module de test par vous-même, veuillez consulter le document "RK_PCBA_Camera移植说明 v1.0.doc".

<!-- source:bilingual p7 unit:65 -->

## Extension des paramètres du script de configuration {#configuration-script-parameter-extension}

<!-- source:bilingual p7 unit:66 -->

Les paramètres de l'élément de test dans le script de configuration test_config.cfg peuvent être étendus plus loin. Si un module doit transférer un paramètre relatif par le script de configuration, vous pouvez faire l'extension comme suit:

<!-- source:bilingual p7 unit:67 -->

```text
[example]
display_name= "Example"
activated = 1
program = "example.sh"
module_args = “xxx”
```

<!-- source:bilingual p7 unit:68 -->

Dans le programme de test spécifique, vous pouvez obtenir les valeurs relatives des paramètres définis par script_fetch api:

<!-- source:bilingual p7 unit:69 -->

```text
int script_fetch(char *main_name, char *sub_name, int value[], int count);
```

<!-- source:bilingual p7 unit:70 -->

main_name: le nom du module test, élément test dans le fichier de test_config.cfg, -Exemple -

<!-- source:bilingual p7 unit:71 -->

sub_name: valeur clé, comme activée, display_name, module_args et ainsi de suite.

<!-- source:bilingual p7 unit:72 -->

### Exemple de récupération d'une valeur {#example-of-fetching-a-value}

<!-- source:bilingual p8 unit:73 -->

```text
if(script_fetch("example", "module_args", (int *)des, 8) == 0)
{
printf("module_args value is: %s\n",des);
}
```

<!-- source:bilingual p8 unit:74 -->

## Extension de l'élément d'essai {#test-item-extension}

<!-- source:bilingual p8 unit:75 -->

Ce programme PCBA permet aux utilisateurs d'étendre leur propre exemple de test. Si vous avez besoin d'utiliser le module actuellement non supporté en raison de l'exigence du projet, vous pouvez ajouter le programme de test par vous-même et ensuite intégrer dans le cadre de test.

<!-- source:bilingual p8 unit:76 -->

La méthode d'intégration est la suivante:

<!-- source:bilingual p8 unit:77 -->

Préparez d'abord votre propre programme de test et fichier d'en-tête. Le programme d'essai doit être emballé comme interface avec le format vide * xxxx_test(éviter *argv, display_callback *hook).

<!-- source:bilingual p8 unit:78 -->

Confirmer que cet élément de test est un élément de test manuel ou automatique, et ajouter la configuration nécessaire dans test_config.cfg.

<!-- source:bilingual p8 unit:79 -->

Enregistrez votre propre code de test dans rkfactory_test.cpp.

<!-- source:bilingual p8 unit:80 -->

```text
/* new_test.h */
#ifndef _NEW_TEST_H_
#define _NEW_TEST_H_
#include "display_callback.h"
void *new_test(void *argv, display_callback *hook);
#endif
/* new_test.cpp */
void *new_test(void *argv, display_callback *hook) {
struct testcase_info *tc_info = (struct testcase_info *)argv;
char msg[50];
snprintf(msg, sizeof(msg), "%s:[%s..]", "New Test", PCBA_TESTING);
hook->handle_refresh_screen(tc_info->y, msg);
if (/* pass or fail */) {
hook->handle_refresh_screen_hl(tc_info->y, msg, highlight);
}
}
/* rkfactory_test.cpp */
#include "new_test.h"
int start_test_pthread(struct testcase_info *tc_info) {
......
if (!strcmp(tc_info->base_info->name, "new")) {
init_title_lines_for_testcase(tc_info->base_info->name, tc_info);
std::thread *temp = new std::thread(&new_test, tc_info, get_display_hook());
if (!temp) {
printf("create %s test thread error/n", tc_info->base_info->name);
}
}
......
}
```

<!-- source:bilingual p9 unit:81 -->

### Introduction de l'interface {#interface-introduction}

<!-- source:bilingual p9 unit:82 -->

msg_index : l'index du message affiché ; passe normalement sa position à la création, correspondant à son emplacement dans le tableau de messages. msg : le message à afficher, fourni sous la forme de std::string.

<!-- source:bilingual p9 unit:83 -->

```text
handle_refresh_screen(int msg_index, string msg);
```

<!-- source:bilingual p9 unit:84 -->

mettre en évidence : si vous souhaitez mettre en évidence le message ; le mis en évidence par défaut est rouge. Normalement, passez vrai lorsque le test échoue.

<!-- source:bilingual p9 unit:85 -->

```text
handle_refresh_screen_hl(int msg_index, string msg, boolean highlight);
```

<!-- source:bilingual p9 unit:86 -->

new_test est la fonction de test du module.

<!-- source:bilingual p9 unit:87 -->

## Configuration de rotation du panneau {#panel-rotation-configuration}

<!-- source:bilingual p9 unit:88 -->

Le test PCBA supporte la fonction de rotation du panneau. Rotation 0°, 90°, 180° ou 270° selon l'exigence de supporter différents affichages paysage/portrait. 0°, et 180° sont utilisés pour soutenir le portrait, tandis que 90° et 270° sont utilisés pour soutenir le paysage. La valeur par défaut est 0°.

<!-- source:bilingual p9 unit:89 -->

La configuration de la rotation du panneau est en device/rockchip/common/Boardconfig.mk

<!-- source:bilingual p9 unit:90 -->

```text
#rotate screen to 0, 90, 180, 270
#0: ROTATION_NONE ORIENTATION_0 : 0
#90: ROTATION_RIGHT ORIENTATION_90 : 90
#180: ROTATION_DOWN ORIENTATION_180: 180
#270: ROTATION_LEFT ORIENTATION_270: 270
# For Recovery Rotation
TARGET_RECOVERY_DEFAULT_ROTATION ?= ROTATION_NONE
```

<!-- source:bilingual p9 unit:91 -->

## Configuration et emballage de construction d'images {#image-build-configuration-and-packaging}

<!-- source:bilingual p9 unit:92 -->

PCBA test program est dans le répertoire de -Android SDK-O/bootable/recovery/pcba_core. Compilation sera statique liée pcba_core en récupération. Les fichiers relatifs dans pcba_core/res seront automatiquement copiés dans le répertoire pcba de récupération lors de la compilation.

<!-- source:bilingual p9 unit:93 -->

PCBA programme est exécuté dans le système de récupération. Le processus de test détaillé est : entrer récupération après la mise en marche, démarrer PCBA programme de test pour faire les tests de fonction.

{% endraw %}
