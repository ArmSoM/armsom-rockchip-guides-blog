---
title: Rockchip Android Développement automobile
description: 'Rockchip Android Configuration automobile: multi-affichage et utilisateurs, interface utilisateur système, VHAL, Véhicule-dummy et audio AAOS. Référence de la plateforme avec les mises en garde spécifiques au SDK.'
excerpt: 'Rockchip Android Configuration automobile: multi-affichage et utilisateurs, interface utilisateur système, VHAL, Véhicule-dummy et audio AAOS. Référence de la plateforme avec les mises en garde spécifiques au SDK.'
translation_key: 247-rockchip-android-automotive
slug: 247-rockchip-android-automotive
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Android Développement automobile

Source:Rockchip Android Automotive Developer Guide, RK-KF-YF-792,V1.1.0,21 pages, chinois seulement; cette révision met à jour la configuration d'affichage. Les quatre versions utilisent la figure d'architecture de source chinoise, dont les étiquettes sont en anglais. Ce sont des exemples de configuration de Rockchip SDK, pas des essais matériels/véhicules ArmSoM. Les commandes et correctifs n'ont pas été exécutés. Les règles de distraction du pilote, la politique de puissance et l'intégration des véhicules exigent une validation de sécurité spécifique au produit; les exemples ne sont pas des approbations de production.

Android Automotive est une plate-forme Android qui exécute des applications IVI préinstallées et des applications Android de deuxième ou troisième partie optionnelles. Son code libre/open fournit des fonctions d'infodivertissement de base; les implementateurs peuvent personnaliser les produits, tandis que les cadres Android communs, langues et API réutiliser l'écosystème de développeur plus large. Ce n'est pas une fourche Android ou une plateforme parallèle : elle partage des dépôts/codes avec des téléphones/tablettes, réutilise la sécurité, la compatibilité, l'outillage et l'infrastructure développés depuis plus d'une décennie, et ajoute des exigences/caractéristiques spécifiques au véhicule pour former une plate-forme d'infodivertissement complète. Le guide documente ses caractéristiques et sa configuration.

| Puce | Noyau | Android |
| --- | --- | --- |
| RK3588 | 5.10 | 12 |
| RK3588/RK3576 | 6.1 | 14 |

## 1 plateforme AAOS {#1-aaos-platform}

Tablet SDK utilise AOSP; automobile SDK utilise AAOS avec Google automobile UI, permis de pilote/passager différenciés, plusieurs affichages/touch/fuels, zones audio et prise en charge des clusters. Certains patchs de grappes ont été fournis par Redmine. Cela permet à un pilote et à plusieurs passagers d'opérer de manière indépendante. Les interfaces supérieures sont des API Google standard; référence:https://source.android.com/docs/devices/automotive. API de voiture comprend CarSensorManager; API supportées live dans les paquets/services/Car/car-lib. CarService:emballages/services/voiture/; Voiture APKs:emballages/applications/voiture/; Véhicules HAL Interfaces OEM-propriété:matériel/interfaces/automobile/véhicule/.

![Architecture du véhicule HAL et AAOS](/docs/rockchip-android-automotive/images/aaos-architecture.webp)

Architecture HAL et AAOS du véhicule - Figure source originale; page 4 (PDF).

## 2.1 Mode multiutilisateur sans tête {#21-headless-multiuser-mode}

Le SDK par défaut prend en charge un pilote et jusqu'à cinq passagers, chacun avec un contrôle indépendant de l'affichage/touch et des applications indépendantes, y compris la même application sur différents utilisateurs. Activer le mode utilisateur système sans tête dans device/rockchip/common/car/packages_car.mk. Référence:https://source.android.google.cn/docs/devices/admin/multi-user?hl=zh-cn#android-automotive-multi-user.

```make
PRODUCT_SYSTEM_DEFAULT_PROPERTIES += \
    ro.fw.mu.headless_system_user?=true
```

## 2.2 Activer les utilisateurs {#22-enable-users}

Définissez les deux booléens CarService vrai. Le nombre d'utilisateurs maximum et en fonctionnement simultané est les deux9. Ceci est distinct de six zones d'occupant/d'affichage. Les chemins sont conservés par version Android, y compris le chemin source Android14 sans commune/.

| Configuration | Android14 | Android12 |
| --- | --- | --- |
| Service de voiture | device/rockchip/common/car/overlay/packages/services/Car/service/res/values/config.xml | device/rockchip/rk3588/rk3588m_car/overlay/packages/services/Car/service/res/values/config.xml |
| Cadre | device/rockchip/car/overlay/frameworks/base/core/res/res/values/config.xml | device/rockchip/rk3588/rk3588m_car/overlay/frameworks/base/core/res/res/values/config.xml |

```xml
<bool name="enablePassengerSupport">true</bool>
<bool name="enableProfileUserAssignmentForMultiDisplay" translatable="false">true</bool>
<integer name="config_multiuserMaximumUsers">9</integer>
<integer name="config_multiuserMaxRunningUsers">9</integer>
```

## 2.3 Occupants et affichages {#23-occupants-and-displays}

Utilisez les chemins CarService config.xml ci-dessus pour les zones d'occupants et les affectations d'affichage. Chaque zone possède un occupantZoneId unique non signé. occupantType est CarOccupantZoneManager.OCCUPANT_TYPE_* (DRIVER,FRONT_PASSENGER,REAR_PASSENGER); seatRow est une rangée de sièges; seatSide est gauche/centre/droite (type source rgith), ou pilote/centre/oppositeDriver pour la neutralité de la conduite gauche/droite. Si la main est non spécifiée, on suppose que le pilote est à gauche. DEFAULT_DISPLAY, s'il est assigné, doit toujours appartenir à la zone du pilote.

```xml
<string-array translatable="false" name="config_occupant_zones">
<item>occupantZoneId=0,occupantType=DRIVER,seatRow=1,seatSide=driver</item>
<!--
<item>occupantZoneId=1,occupantType=DRIVER,seatRow=1,seatSide=driver</item> -->
<item>occupantZoneId=1,occupantType=FRONT_PASSENGER,seatRow=1,seatSide=oppositeDriver</item>
<item>occupantZoneId=2,occupantType=REAR_PASSENGER,seatRow=2,seatSide=left</item>
<item>occupantZoneId=3,occupantType=REAR_PASSENGER,seatRow=2,seatSide=right</item>
<item>occupantZoneId=4,occupantType=REAR_PASSENGER,seatRow=3,seatSide=left</item>
<item>occupantZoneId=5,occupantType=REAR_PASSENGER,seatRow=3,seatSide=right</item>
</string-array>
<string-array translatable="false" name="config_occupant_display_mapping">
<item>displayPort=0,displayType=MAIN,occupantZoneId=0</item>
<item>displayPort=1,displayType=MAIN,occupantZoneId=1</item>
<!--
<item>displayPort=1,displayType=INSTRUMENT_CLUSTER,occupantZoneId=0</item> -->
<item>displayPort=2,displayType=MAIN,occupantZoneId=2</item>
<item>displayPort=3,displayType=MAIN,occupantZoneId=3</item>
<item>displayPort=4,displayType=MAIN,occupantZoneId=4</item>
<item>displayPort=5,displayType=MAIN,occupantZoneId=5</item>
</string-array>
```

displayPort est l'identifiant de port physique unique de l'affichage dumpsys. En option, displayUniqueId est également présent dans ce site; les ID VirtualDisplay ont virtuel:<package>:<ID> Les données de l'enquête sont disponibles sur le site Web de la DGSPNI. displayType utilise CarOccupantZoneManager.DISPLAY_TYPE_* tel que MAIN ou INSTRUMENT_CLUSTER. occupantZoneId liens retour à la zone. dumpsys carservice expose OccupantZoneService décharges: occupant/affichage et relations occupant/utilisateur, zones disponibles et configuration AudioZone. pm list users shows UserInfo compt/state; dumpsys user shows names,state,permissions,creation/start times,restrictions and display liards.

```sh
dumpsys display
dumpsys carservice
pm list users
dumpsys user
```

## 2.4 Configuration de l ' affichage HWC {#24-hwc-display-configuration}

RK3588 possède4 ports vidéo et par défaut 4 écrans; RK3576 dispose3 ports/3 écrans. Le mode à six écrans RK3588 utilise un multi-affichage à mailles HWC, décrit dans RKDocs/common/display/Rockchip_Developer_Guide_Android_Car_MultiDisplay_CN.pdf. Par défaut, le DSI primaire et les extensions eDP/HDMI-A doivent correspondre au matériel. supply.hwc.device.principal doit nommer l'interface primaire réelle, sinon le timing d'animation du démarrage et les performances multiaffichage souffrent. Les deux exemples de puces utilisent les mêmes propriétés :

```make
PRODUCT_PROPERTY_OVERRIDES += vendor.hwc.device.primary=DSI
PRODUCT_PROPERTY_OVERRIDES += vendor.hwc.device.extend=HDMI-A,eDP
```

## 2.5 Projecteurs et API de luminosité {#25-backlights-and-brightness-apis}

display_settings.xml définit les identifiants d'affichage/chemins de rétroéclairage; les valeurs par défaut correspondent à l'EVB et doivent être adaptées au produit. Les emplacements sont listés ci-dessous. identificateur1 correspond au nom du port ID,0 à l'identifiant unique. Obtenir le port:* ou local:* de dumpsys display or dumpsys SurfaceFlinger; les ID doivent correspondre à displayPort/displayUniqueId dans config_occupant_display_mapping ou CarOccupantZoneService ne peut pas trouver l'affichage. backlightPath doit correspondre à cet écran et DTS; l'exemple DSI est /sys/class/backlight/backlight/brightness. Le port source4 path edp2lvds_backligh1 manque de t présent dans son exemple de permission ultérieur; conservé comme une incohérence source.

| Variante | display_settings.xml |
| --- | --- |
| Par défaut | device/rockchip/common/display_settings.xml |
| RK3588 Android12 | device/rockchip/rk3588/rk3588m_car/display_settings.xml |
| RK3588 Android14 | device/rockchip/rk3588/rk3588m_u/displays/display_settings.xml |
| RK3576 Android14 | device/rockchip/rk3576/rk3576m_u/displays/display_settings.xml |

```xml
<?xml version='1.0' encoding='utf-8' standalone='yes' ?>
<display-settings>
<config identifier="1" />
<display
name="port:0"
backlightPath="/sys/class/backlight/backlight/brightness" />
<display
name="port:1"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/edp2lvds_backlight0/brightness"
/>
<display
name="port:2"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/dsi2lvds_backlight1/brightness"
/>
<display
name="port:3"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/dp2lvds_backlight0/brightness" />
<display
name="port:4"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/edp2lvds_backligh1/brightness" />
<display
name="port:5"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/dp2lvds_backlight1/brightness" />
</display-settings>
```

Donner la propriété du système des nœuds rétroéclairage dans init.rc. D'autres paramètres d'affichage sont définis par Google dans frameworks/base/services/core/java/com/android/server/wm/DisplayWindowSettingsProvider.java; référence:https://source.android.google.cn/docs/core/display/multi_display/recommended-practices?hl=zh-cn#windowing.

```text
on boot
# backlight
chown system system /sys/class/backlight/backlight/brightness
chown system system /sys/class/backlight/dp2lvds_backlight0/brightness
chown system system /sys/class/backlight/dp2lvds_backlight1/brightness
chown system system /sys/class/backlight/dsi2lvds_backlight1/brightness
chown system system /sys/class/backlight/edp2lvds_backlight0/brightness
chown system system /sys/class/backlight/edp2lvds_backlight1/brightness
```

Les API DisplayManager de niveau système nécessitent des privilèges système et synchronisent les modifications à ContentProvider ; elles se comportent de la même manière avec ou sans multi-utilisateurs. La référence source est les paquets/apps/Car/Settings/src/com/android/car/settings/qc/BrightnessSlider.java.

```java
DisplayManager mDisplayManager =
context.getSystemService(DisplayManager.class);
//参考代码
packages/apps/Car/Settings/src/com/android/car/settings/qc/BrightnessSlider.java
//设置亮度
float linearFloat = BrightnessSynchronizer.brightnessIntToFloat(linear);
mDisplayManager.setBrightness(displayId, linearFloat);
//获取亮度
float linearFloat = mDisplayManager.getBrightness(displayId);
int linear = BrightnessSynchronizer.brightnessFloatToInt(linearFloat);
```

La luminosité au niveau de l'activité est 0–1 et n'affecte que l'activité actuelle, revenant à la valeur du système à la sortie; multiutilisateur ne change pas cela. Assurez-vous que l'Activité , DisplayId est la cible réelle; un Contexte générique peut se référer à l'affichage incorrect. Réglages.La luminosité du système est de 0–255 et nécessite des privilèges système; sans multi-utilisateur AAOS, il ne peut pas ajuster les écrans non primaires. Réglez le mode manuel avant la valeur. L'identificateur source birghtessValue est mal orthographié et conservé.

```java
//获取当前Activity亮度(0-1)
float brightness = getWindow().getAttributes().screenBrightness;
//设置当前Activity亮度(0-1)
Window window = getWindow();
WindowManager.LayoutParams lp = window.getAttributes();
lp.screenBrightness = (float)brightness;
window.setAttributes(lp);
```

```java
//获取当前系统亮度（0-255）
Settings.System.getIntForUser(mContext.getContentResolver(),
Settings.System.SCREEN_BRIGHTNESS, defValue, userId);
//设置当前系统亮度
//设置系统背光模式为手动调节
Settings.System.putIntForUser(mContext.getContentResolver(),
Settings.System.SCREEN_BRIGHTNESS_MODE,
Settings.System.SCREEN_BRIGHTNESS_MODE_MANUAL, userId);
//设置系统背光亮度
Settings.System.putIntForUser(mContext.getContentResolver(),
Settings.System.SCREEN_BRIGHTNESS, birghtessValue, userId);
```

## 2.6 Associations d'entrée/d'affichage {#26-inputdisplay-associations}

Les ports physiques associent des périphériques d'entrée avec des écrans dans /vendor/etc/input-port-associations.xml. display est le port d'affichage de l'affichage des systèmes de décharge; input est l'emplacement du périphérique depuis l'entrée des systèmes de décharge. Les fichiers produits et l'exemple RK3588 Android14 suivent. Les commentaires de source # après les éléments XML ne sont pas des commentaires XML valides; conservés comme texte source annoté, pas un fichier XML directement parseable.

```text
device/rockchip/rk3588/rk3588m_car/input-port-associations.xml
device/rockchip/rk3588/rk3588m_u/displays/input-port-associations.xml
device/rockchip/rk3576/rk3576m_u/displays/input-port-associations.xml
```

```text
<ports>
<port display="0" input="himax-2-0048/input0" /> #DSI0 720P
<port display="1" input="ili210x-5-0041/input0" /> #EDP0 1080P
<port display="2" input="himax-6-0048/input0" /> #DSI1 720P
<port display="3" input="himax-4-0048/input0" /> #DP0 720P
<port display="241" input="ili210x-7-0041/input0" /> #EDP1 1080P
<port display="243" input="himax-8-0048/input0" /> #DP1 720P
</ports>
```

## 2.7 Zones audio {#27-audio-zones}

Le SDK configure initialement quatre zones audio, de sorte que seuls ces quatre occupants mapisés peuvent lire de manière indépendante l'audio/vidéo. Ajouter plus de zones et de cartes des dispositifs/occupants de sortie pour plus d'occupants. Modifier les deux audio_policy_configuration.xml et car_audio_configuration.xml sous les chemins de version ci-dessous. Détails:Rockchip_RK3588M_Developer_Guide_Android12_Audio_CN.md.

| Variante | Répertoire pour les deux fichiers XML |
| --- | --- |
| RK3588 Android12 | dispositif/puce à roche/rk3588/rk3588m_car/ |
| RK3588 Android14 | Dispositif/puce à roche/rk3588/rk3588m_u/audio/ |
| RK3576 Android14 | dispositif/puce à roche/rk3576/rk3576m_u/audio/ |

## 2.8 Bougie à chaud {#28-hotplug}

Rockchip AAOS supporte l'affichage hotplug. En mode multiutilisateur, débrancher et reconnecter un écran occupant du même type d'interface (HDMI/eDP/DP/MIPI etc.) préserve son ancien utilisateur/configuration et restaure la pile d'application ouverte.

## 2.9 Stockage {#29-storage}

Les montages multi-utilisateurs diffèrent de l'utilisateur unique et FUSE rend certains chemins inaccessibles au shell. AAOS permet à FUSE de passer à /mnt/pass_through/ pour réduire les transitions utilisateur/kernel répétées. Environment.getExternalStorageDirectory() retourne /storage/emuled/{userid}, non accessible par le shell dans cette configuration; la source donne /mnt/user/userid/emuled/{userid} comme chemin du shell. Le stockage USB externe est disponible pour tous les utilisateurs via l'API MediaProvider:mount /mnt/pass_through/{userId}/{UUID}{userId}, chemin d'application /storage/{UUID}{userId}. Préserver les orthographes et la concaténation des sources userrid placeholder; confirmer les montages réels. Références:https://source.android.google.cn/docs/core/storage?hl=zh-cn et https://www.kernel.org/doc/html/latest/filesystems/fuse.html.

## 2.10–2.12 Autorisations d'utilisation, préinstallation et restrictions UX {#210212-user-permissions-preinstalls-and-ux-restrictions}

Configurez les capacités de l'utilisateur telles que les appels, la réinitialisation en usine et l'installation d'applications dans packages/services/Car/car_product/overlay/frameworks/base/core/res/res/xml/config_user_types.xml. Détails:https://source.android.google.cn/docs/devices/admin/multi-user?hl=zh-cn#user_types. Chaque paquet système ne convient pas à tous les types d'utilisateurs: allowlist paquets préinstallés pour réduire le temps de création/démarrage utilisateur et la mémoire. Configuration:packages/services/Car/car_product/build/preinstalled-packages-product-car-base.xml; référence:https://source.android.google.cn/docs/core/permissions/preinstalled-packages?hl=zh-cn#base.

Le paragraphe UX-restriction dit littéralement que le pilote a -"display activé -" tout en conduisant et aucune restriction quand garé/en ralentissant; autres sièges libres. Le titre concerne les restrictions UX, ce qui rend cette formulation ambiguë : ne la traitez pas comme une autorisation pour l'interaction sans restriction avec le pilote pendant le déplacement. Configurez les exigences du produit en device/rockchip/common/car/overlay/packages/services/Car/service/res/xml/car_ux_restrictions_map.xml et validez la sécurité de conduite. Référence:https://source.android.google.cn/docs/automotive/driver_distraction/guidelines?hl=zh_cn.

## 2.13 Désactiver multiutilisateur et activer le miroir {#213-disable-multiuser-and-enable-mirroring}

Définir ro.fw.mu.headless_system_user=false dans device/rockchip/common/car/packages_car.mk et définir les deux booléens CarService faux dans les chemins Android12/14 CarService config.xml à partir de §2.2. Plusieurs affichages restent indépendants par défaut après avoir désactivé le multiutilisateur. Pour le miroir, appliquez les modifications appropriées pour chaque version ci-dessous, et non les deux versions ensemble.

```make
PRODUCT_SYSTEM_DEFAULT_PROPERTIES += \
    ro.fw.mu.headless_system_user?=false
```

```xml
<bool name="enablePassengerSupport">false</bool>
<bool name="enableProfileUserAssignmentForMultiDisplay" translatable="false">false</bool>
```

Android12:commenter le filtre secondaire Home , dans packages/apps/Car/Launcher/AndroidManifest.xml, puis désactiver config_enableBottom2SystemBar dans packages/apps/Car/SystemUI/res/values/config.xml.

```diff
diff --git a/AndroidManifest.xml b/AndroidManifest.xml
index c7078b89..cf3d8235 100644
--- a/AndroidManifest.xml
+++ b/AndroidManifest.xml
@@ -126,11 +126,11 @@
android:exported="true"
android:enabled="true"
android:configChanges="orientation|screenSize|smallestScreenSize|screenLayout|colorMode|density">
- <intent-filter>
+ <!--<intent-filter>
<action android:name="android.intent.action.MAIN" />
<category
android:name="android.intent.category.SECONDARY_HOME" />
<category android:name="android.intent.category.DEFAULT"
/>
- </intent-filter>
+ </intent-filter>-->
</activity>
<service
android:name=".homescreen.audio.telecom.InCallServiceImpl"
android:permission="android.permission.BIND_INCALL_SERVICE"
```

```diff
diff --git a/res/values/config.xml b/res/values/config.xml
index 6b2ffe1f..f8c44cfa 100644
--- a/res/values/config.xml
+++ b/res/values/config.xml
@@ -31,7 +31,7 @@
<bool name="config_enableLeftSystemBar">false</bool>
<bool name="config_enableRightSystemBar">false</bool>
<bool name="config_enableBottomSystemBar">true</bool>
- <bool name="config_enableBottom2SystemBar">true</bool>
+ <bool name="config_enableBottom2SystemBar">false</bool>
<!-- Configure the type of each system bar. Each system bar must have
a unique type. -->
<!-- STATUS_BAR = 0-->
```

Android14:set config_localDisplaysMirrorContent=true dans packages/services/Car/car_product/overlay/frameworks/base/core/res/res/values/config.xml et supprimer MultiDisplaySecondaryHomeTestLauncher de packages_car.mk. La source commente l'entrée makefile après une ligne PRODUCT_PACKAGES continue; review résultant make syntaxe pour l'arborescence réelle.

```diff
diff --git a/car_product/overlay/frameworks/base/core/res/res/values/config.xml b/car_product/overlay/frameworks/base/core/res/res/values/config.xml
index 59053739cc..c38c29eecb 100644
--- a/car_product/overlay/frameworks/base/core/res/res/values/config.xml
+++ b/car_product/overlay/frameworks/base/core/res/res/values/config.xml
@@ -23,7 +23,7 @@
<!-- The dreams feature (screensavers) is not supported in android
auto -->
<bool name="config_dreamsSupported">false</bool>
<!-- Disable local-display-mirror-content -->
- <bool name="config_localDisplaysMirrorContent">false</bool>
+ <bool name="config_localDisplaysMirrorContent">true</bool>
<!-- Enable multi-user. -->
<bool name="config_enableMultiUserUI">true</bool>
<!-- Maximum number of supported users -->
```

```diff
diff --git a/car/packages_car.mk b/car/packages_car.mk
index 6c820a44..afb91b85 100644
--- a/car/packages_car.mk
+++ b/car/packages_car.mk
@@ -164,7 +165,7 @@ PRODUCT_PACKAGES += \
libcarservicehelperjni \
com.android.car.procfsinspector \
com.android.permission \
- MultiDisplaySecondaryHomeTestLauncher \
+ #MultiDisplaySecondaryHomeTestLauncher \
```

## 3 Mise en œuvre du lanceur {#3-launcher-implementation}

AAOS diffère de l'AOSP en se défonçant aux écrans indépendants :Android14 config_localDisplaysMirrorContent=false dans le framework superlay ci-dessus. Chaque affichage non par défaut utilise SecondaryLauncher. Android12 l'implémente dans CarLauncher et exécute tous les lanceurs secondaires comme User10; utiliser CarOccupantManager pour obtenir l'affichage , l'utilisateur réel et effectuer des opérations avec cet UserId. Android14 utilise MultiDisplaySecondaryHomeTestLauncher, déjà en cours d'exécution comme l'utilisateur mappé par CarOccupantManager, donc utilisez l'utilisateur de processus actuel. Toutes les actions de Launcher doivent tenir compte de l'utilisateur actuel; APIs app AOSP/AAOS acceptent généralement UserId. Attendez le déverrouillage de l'utilisateur avant que les opérations ou les données de l'utilisateur ne deviennent incohérentes. Code:Android14 paquets/services/Car/tests/MultiDisplaySecondaireHomeTestLauncher; Android12 paquets/apps/Car/Launcher.

## 4 Différences entre les systèmes d'information {#4-systemui-differences}

Android12 a un processus SystemUI; CarSystemBar crée des barres secondaires, activées par config_enableBottom2SystemBar=true dans packages/apps/Car/SystemUI/res/values/config.xml. Android14 crée SystemUI par utilisateur; CarSystemBar utilise OverlayManager et config_enableBottomSystemBar=true dans device/rockchip/common/car/overlay/packages/services/Car/car_product/rro/CarSystemUIPassengerRRO/res/values/config.xml. SystemBarConfig vérifie NotificationPanel:BottomSystemBar nécessite BottomNotificationPanelViewMediator. Code:emballages/applications/Car/SystemUI/src/com/android/systemui/car/systembar/SystemBarConfigs.java.

## 5 Suspendre et réveiller {#5-suspend-and-wake}

VMCU contrôle généralement la puissance/les périphériques automobiles, de sorte que la suspension AAOS diffère de l'AOSP. Simuler avec les dumpsys car_service suspendre/résumer. Pendant l'hôte, suspendre désactiver les sources de sillage inappropriées telles que le battement du cœur, le modem, le Wi-Fi et le Bluetooth; dans l'architecture décrite, seule la VMCU interrompre les sillages de la SoC, en supposant que la VMCU écoute des événements de modem distants tels que le démarrage du moteur à distance. Si l'AP gère cette fonction, ajoutez une source de sillage modem. Adapter le noyau ou CarPowerManagerService.java doHandleFinish() pour désactiver les sources de veille secondaires RTC/Wi-Fi/Ethernet/Bluetooth; restaurer les périphériques dans handleWaitForVhal() au besoin.

Le SDK n'a pas de power_policy.xml par défaut – toute la puissance est activée. Définir la politique du produit:https://source.android.com/docs/automotive/power/power_policy?hl=zh-cn; Aperçu:https://source.android.google.cn/docs/automotive/power?hl=zh_cn. Les références sources (mais ne sont pas intégrées) https://source.android.com/static/docs/devices/automotive/images/automotive_power_deep_sleep.png?hl=zh-cn. Android14 peut suspendre un écran secondaire individuel. L'API est imprimée sous le nom de CarPowerManster.setDisplayPowerState(displayid,false/true), un typo apparent de nom de classe; conservez pour la traçabilité des sources et vérifiez l'API SDK réelle. La forme de la coquille est ci-dessous.

```sh
dumpsys car_service suspend
dumpsys car_service resume
dumpsys car_service set-display-state displayid false/true
```

## 6 Déplacer les applications entre les écrans {#6-move-apps-between-displays}

L'AAOS a souvent deux ou plusieurs affichages, mais peu d'interaction entre eux. Rockchip ajoute la migration de plusieurs doigts d'une application vers un autre affichage. Code:services/core/java/com/android/server/wm/FingersAffichageAnimationEventListener.java; configuration:device/rockchip/common/car/config_three_fingers.xml, installé à /system/etc/config_three_fingers.xml. onPointerEvent calcule les gestes et peut être adapté.

```xml
<?xml version="1.0" encoding="utf-8"?>
<config>
<!-- option value:
OFF : don't use this feature
PARTIAL : only white app list can use
FULL : only black app list don't user
-->
<log-enable>true</log-enable>
<enable>PARTIAL</enable>
<finger-num>3</finger-num>
<min-swipe-distance-ratio>0.05</min-swipe-distance-ratio>
<effective-distance-ratio>0.5</effective-distance-ratio>
<white-app-lists>
<package>com.bilibili.bilithings</package>
<package>com.android.car.settings</package>
<package>android.rk.RockVideoPlayer</package>
</white-app-lists>
<black-app-lists>
<package>com.android.car.carlauncher</package>
<package>com.android.car.mapsplaceholder</package>
<package>com.android.systemui</package>
<package>com.android.permissioncontroller</package>
<package>com.android.car.developeroptions</package>
</black-app-lists>
<location>
<display>
<uniqueId>local:0</uniqueId>
<top>local:1</top>
<left>local:2</left>
<right>local:3</right>
<bottom>local:0</bottom>
</display>
<display>
<uniqueId>local:1</uniqueId>
<top>local:2</top>
<left>local:3</left>
<right>local:1</right>
<bottom>local:0</bottom>
</display>
<display>
<uniqueId>local:2</uniqueId>
<top>local:3</top>
<left>local:2</left>
<right>local:0</right>
<bottom>local:1</bottom>
</display>
<display>
<uniqueId>local:3</uniqueId>
<top>local:3</top>
<left>local:0</left>
<right>local:1</right>
<bottom>local:2</bottom>
</display>
</location>
</config>
```

| Paramètre | Signification |
| --- | --- |
| activer | OFF désactivé; Liste d'autorisation partielle seulement (recommandation de source); FULL tous sauf la liste de refus |
| doigt-num | Nombre de doigts |
| min-swipe-distance-ratio | Fraction de balayage minimale;0,05×1080=54 pour activer |
| ratio distance-efficace | Commit seuil;0.5×1080=540, application de déplacement plus grand, moins d'animation de retour |
| listes d'applications blanches / listes d'applications noires | Autorise la liste / la liste de refus |
| emplacement / affichage | Disposition physique / entrée d'affichage |
| uniqueId | Affichage de la source UniqueId |
| en haut / en bas / à gauche / à droite | Cible UniqueId pour glisser vers le haut/vers le bas/vers la gauche/ vers la droite |

## 7 Groupe {#7-cluster}

Le pilote occupe un écran Cluster supplémentaire, configuré dans config_occupant_display_mapping et résolu par CarOccupantService au démarrage. ClusterOsDouble reçoit les commandes VHAL et rend les vitesses,RPM,vitesse,température de refroidissement etc.; il fournit un VirtualDisplay pour ClusterHomeSample afin qu'un second crash d'application ne perturbe pas les données de base des instruments. Gardez cette application simple et stable:valeurs véhicule plus VirtualDisplay, pas de contenu complexe.

ClusterHomeSample est l'interface utilisateur par défaut ClusterHomeService qui gère l'affichage virtuel central. Remplacer config_clusterHomeActivity dans packages/services/Car/service/res/values/config.xml pour sélectionner un autre APK. La valeur source se termine par .ClusterHomeActivit (manquant y); vérifier le nom de l'activité réelle. Implémentez votre propre interface utilisateur de navigation/musique/settings/téléphone en fonction de l'échantillon, en utilisant le VirtualDisplay et l'état de cluster obtenu par l'intermédiaire du gestionnaire de clusters. Contacts de source pour les patchs de cluster:zhijun.xie@rock-chips.com / tao.weng@rock-chips.com; aucun contact n'a été fait ici.

```xml
<string name="config_clusterHomeActivity" translatable="false">com.android.car.cluster.home/.ClusterHomeActivit</string>
```

## 8 Supprimer les emballages de produits {#8-remove-product-packages}

Rockchip , la macro PRODUCT_REMOVE_PACKAGES supprime PRODUCT_PACKAGES non désiré sans rechercher chaque déclaration source. Exemple :

```make
PRODUCT_REMOVE_PACKAGES += \
    Contacts \
    Music \
    android.hardware.lights-service.rockchip
```

## 9 Véhicule HAL {#9-vehicle-hal}

VHAL définit les propriétés et métadonnées des véhicules mis en œuvre par les OEM, y compris le type entier et les modes de changement autorisés. Son interface lit, écrit et s'abonne aux propriétés représentant les fonctions. Référence:https://source.android.google.cn/docs/automotive/vhal?hl=zh_cn. Le SDK fournit AAOS VHAL natif à matériel/interfaces/automobile/véhicule et véhicule-batterie à matériel/puce de roche/rvcam. Activez ce dernier avec ce patch :

```diff
#device/rockchip/common
diff --git a/car/pre_google_car.mk b/car/pre_google_car.mk
index d85f017a..228be91f 100644
--- a/car/pre_google_car.mk
+++ b/car/pre_google_car.mk
@@ -56,7 +56,7 @@ $(call inherit-product, device/rockchip/common/car/packages_generic_system.mk)
PRODUCT_PACKAGES += \
android.hardware.broadcastradio-service.default
-SOONG_CONFIG_rvcam_has_vhal := false
+SOONG_CONFIG_rvcam_has_vhal := true
ifneq ($(strip $(SOONG_CONFIG_rvcam_has_vhal)), true)
PRODUCT_PACKAGES += \
```

Android 14 recommande de remplacer HIDL HAL par AIDL HAL; Véhicule HAL utilise donc AIDL. Si un produit nécessite un retour en arrière de la LIDH, la source apporte des changements aux matrices 8 et 9 du manifeste, du service et de la compatibilité. Ceci est un extrait de patch source, pas un patch vérifié pour chaque révision SDK:

```diff
# device/rockchip/common
diff --git a/car/manifest.xml b/car/manifest.xml
index 30a042f4..bd4a56b6 100644
--- a/car/manifest.xml
+++ b/car/manifest.xml
@@ -14,10 +14,19 @@
limitations under the License.
-->
<manifest version="1.0" type="framework">
- <hal format="aidl">
+ <!-- <hal format="aidl">
<name>android.hardware.automotive.vehicle</name>
<version>2</version>
<fqname>IVehicle/default</fqname>
+ </hal> -->
+ <hal format="hidl">
+ <name>android.hardware.automotive.vehicle</name>
+ <transport>hwbinder</transport>
+ <version>2.0</version>
+ <interface>
+ <name>IVehicle</name>
+ <regex-instance>.*</regex-instance>
+ </interface>
</hal>
<hal format="aidl">
<name>android.hardware.broadcastradio</name>
diff --git a/car/pre_google_car.mk b/car/pre_google_car.mk
index d85f017a..88adf69d 100644
--- a/car/pre_google_car.mk
+++ b/car/pre_google_car.mk
@@ -60,7 +60,8 @@ SOONG_CONFIG_rvcam_has_vhal := false
ifneq ($(strip $(SOONG_CONFIG_rvcam_has_vhal)), true)
PRODUCT_PACKAGES += \
- android.hardware.automotive.vehicle@V1-default-service
+ android.hardware.automotive.vehicle@2.0-default-service
+ # android.hardware.automotive.vehicle@V1-default-service
endif
# Car init.rc
# hardware/interfaces/compatibility_matrices
diff --git a/compatibility_matrices/compatibility_matrix.8.xml b/compatibility_matrices/compatibility_matrix.8.xml
index 5ea075a377..2f12b12869 100644
--- a/compatibility_matrices/compatibility_matrix.8.xml
+++ b/compatibility_matrices/compatibility_matrix.8.xml
@@ -92,6 +92,14 @@
<instance>default</instance>
</interface>
</hal>
+ <hal format="hidl" optional="true">
+ <name>android.hardware.automotive.vehicle</name>
+ <version>2.0</version>
+ <interface>
+ <name>IVehicle</name>
+ <regex-instance>.*</regex-instance>
+ </interface>
+ </hal>
<hal format="aidl" optional="true">
<name>android.hardware.automotive.vehicle</name>
<version>1-2</version>
diff --git a/compatibility_matrices/compatibility_matrix.9.xml b/compatibility_matrices/compatibility_matrix.9.xml
index 188746d79b..15098f814c 100644
--- a/compatibility_matrices/compatibility_matrix.9.xml
+++ b/compatibility_matrices/compatibility_matrix.9.xml
@@ -101,6 +101,14 @@
<instance>default</instance>
</interface>
</hal>
+ <hal format="hidl" optional="true">
+ <name>android.hardware.automotive.vehicle</name>
+ <version>2.0</version>
+ <interface>
+ <name>IVehicle</name>
+ <regex-instance>.*</regex-instance>
+ </interface>
+ </hal>
<hal format="aidl" optional="true">
<name>android.hardware.automotive.remoteaccess</name>
<interface>
```

Les deux implémentations VHAL utilisent les mêmes méthodes de débogage app/HAL. --help liste les commandes de référence VHAL; --get lit une propriété comme INFO_VIN. CarService peut injecter des événements de propriété avec une zone optionnelle, des données séparées par des virgules et un délai. L'exemple final simule AP_POWER_STATE_REQ::SHUTDOWN_PREPARE; ne pas effectuer d'essais d'arrêt sur un véhicule en service. Kitchen Sink lit/ensembles Propriétés du véhicule HAL.

```text
dumpsys android.hardware.automotive.vehicle.IVehicle/default --help
dumpsys android.hardware.automotive.vehicle.IVehicle/default --get 0x11100100
dumpsys car_service -h
dumpsys car_service inject-vhal-event <PROPERTY_ID in Hex or Decimal> [zone] data(can be comma separated list) [-t delay_time_seconds]
dumpsys car_service inject-vhal-event 289475072 1,0
```

## 10 Véhicule-dumpy {#10-vehicle-dummy}

Le Véhicule-Dummy simule certains événements de Véhicule HAL. Les produits réels doivent intégrer leur propre matériel MCU/CAN. Mise en œuvre:hardware/rockchip/rvcam/drivers/vehicle-dummy/vehicle_dummy_hw.c. Nœuds disponibles :

```text
/sys/devices/platform/vehicle-dummy/ac_on
/sys/devices/platform/vehicle-dummy/auto_on
/sys/devices/platform/vehicle-dummy/defrost_left
/sys/devices/platform/vehicle-dummy/defrost_right
/sys/devices/platform/vehicle-dummy/fan_direction
/sys/devices/platform/vehicle-dummy/fan_speed
/sys/devices/platform/vehicle-dummy/gear
/sys/devices/platform/vehicle-dummy/hvac_on
/sys/devices/platform/vehicle-dummy/power_req
/sys/devices/platform/vehicle-dummy/recirc_on
/sys/devices/platform/vehicle-dummy/seat_temp_left
/sys/devices/platform/vehicle-dummy/seat_temp_right
/sys/devices/platform/vehicle-dummy/temp_left
/sys/devices/platform/vehicle-dummy/temp_right
/sys/devices/platform/vehicle-dummy/turn
```

Démo de marque tournante : 1 à droite, 2 à gauche, 0 à l'arrêt.

```sh
echo 1 > /sys/devices/platform/vehicle-dummy/turn
echo 2 > /sys/devices/platform/vehicle-dummy/turn
echo 0 > /sys/devices/platform/vehicle-dummy/turn
```

La direction aérienne se réfère à VehicleHvacFanDirection; la vitesse du ventilateur se réfère à HVAC_FAN_SPEED. La source écrit des alternatives séparées par slash ci-dessous:sélectionnez un entier, pas l'expression de slash littérale. D'autres simulations partielles sont documentées par l'implémentation de véhicules-poumon.

```text
echo 1/2/3/4/6 > /sys/devices/platform/vehicle-dummy/fan_direction
echo 1/2/3/4/5/6 > /sys/devices/platform/vehicle-dummy/fan_speed
```

## 11 AAOS audio {#11-aaos-audio}

Pour la configuration de la zone audio Rockchip AAOS, le réglage du volume, la gestion de la focale et AudioControl, reportez-vous à RKDocs/common/Audio/Rockchip_Developer_Guide_AAOS_Audio_CN.pdf.

{% endraw %}
