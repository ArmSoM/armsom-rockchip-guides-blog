---
title: Guide du développeur de l'audio automobile Rockchip
description: Guide du développeur d'audio automobile Rockchip — V1.0.0
excerpt: Guide du développeur de l'audio automobile Rockchip
translation_key: 234-rockchip-automotive-audio
slug: 234-rockchip-automotive-audio
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
- Audio
- Automobile
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide du développeur de l'audio automobile Rockchip

Achèvement de l'édition technique en huit sections de chinois RK-KF-YF-784. La couverture indique V1.0.0; la dernière entrée de révision indique V0.2.0 (Android 14 fonctionnalités). Cette divergence de source est divulguée. Plates-formes sources applicables: RK3588/RK3576, noyaux 5.10/6.10. Les énoncés non soutenus décrivent le SDK historique, qui ne présente pas de compatibilité. Il n'existe qu'une source chinoise; aucun chiffre original anglais. Il n'y a pas d'images ou de tables techniques; tous les codes et configurations sont modifiables. Les pages de contenu juridiques/de contact, d'audience, de révision et de duplicata sont omises. Aucune configuration ni aucun essai matériel n'ont été effectués.

Audit éditorial: code joint à la page-split, restauré le audioUseDynamicRouting Boolean dans un bloc de code et a joint un identifiant MMAP enveloppé. Les numéros de source retenus sont trois groupes de volume, mais une référence à un quatrième; attchedDevices, audio_policy_configuraion.xml, CarAudioManger, ture et orthographes allowed. XML comprend AUDIO_CHANNEL_OUT_STREO, </mixPort missing >, étiquettes extérieures non fermées et original *** / .... omissions. Ces travaux ne sont pas achevés en silence. Valider contre la branche cible avant utilisation; les exemples ne sont pas vérifiés des configurations de déploiement. Les alertes de véhicule/audio d'urgence et l'acheminement du volume/de la focalisation peuvent affecter la sécurité : évaluer dans un environnement d'essai isolé, et non pas directement comme politique de production.

<!-- source:cn p2 unit:0 -->

## Concepts de base {#basic-concepts}

<!-- source:cn p2 unit:1-0 -->

AAOS gère le son des applications Android, contrôle ces applications et conduit le son vers les périphériques de sortie HAL selon le type de son.

<!-- source:cn p2 unit:1-1 -->

### Flux audio logiques {#logical-audio-streams}

<!-- source:cn p2 unit:1-2 -->

Les attributs audio identifient les flux. Une application peut générer un ou plusieurs flux de données audio logiques via des API Android standard, comme AudioManager pour le contrôle de la focalisation ou MediaPlayer pour la lecture en ligne. Les flux d'applications sont associés à AudioAttributes. AudioService envoie chaque flux logique à un seul flux de sortie physique disponible.

<!-- source:cn p2 unit:1-3 -->

### Dispositifs de sortie {#output-devices}

<!-- source:cn p2 unit:1-4 -->

Au niveau audio HAL, AUDIO_DEVICE_OUT_BUS est le type générique de dispositif de sortie pour les systèmes audio automobiles. Détails: https://source.android.com/docs/automotive/audio/audio-policy-configuration?hl=zh-cn

<!-- source:cn p2 unit:2 -->

## Configuration des zones audio {#audio-zone-configuration}

<!-- source:cn p2 unit:3-0 -->

Une zone audio est une zone audio indépendante gérée par AAOS. Chaque zone a sa propre gestion de la concentration et le contrôle du volume et correspond à une zone physique du véhicule.

<!-- source:cn p2 unit:3-1 -->

### Activer la gestion dynamique des zones audio {#enable-dynamic-audio-zone-management}

<!-- source:cn p2 unit:3-2 -->

Ajouter le commutateur d'activation dynamique dans la superposition du répertoire de produits correspondant sous l'appareil.

<!-- source:cn p2 unit:4 -->

```text
<bool name="audioUseDynamicRouting">true</bool>
```

<!-- source:cn p3 unit:5-0 -->

### Configuration des zones audio {#audio-area-configuration}

<!-- source:cn p3 unit:5-1 -->

Configurer les zones audio en éditant car_audio_configuration.xml et audio_policy_configuration.xml dans le répertoire de produits correspondant sous périphérique.

<!-- source:cn p3 unit:5-2 -->

### Configuration car_audio_configuration.xml {#car_audio_configurationxml-configuration}

<!-- source:cn p3 unit:5-3 -->

Le produit par défaut XML configure quatre zones audio correspondant aux utilisateurs dans quatre zones. L'exemple suivant utilise la zone audio primaire, avec la zone d'occupant ID 0. Il définit trois groupes de volume; les appareils d'un groupe ont le même gain audio. Le premier groupe définit bus0_media_out et bus6_notification_out; bus0_media_out gère les contextes musicaux et d'annonce. La source dit que les deuxième, troisième et quatrième suivent de la même façon. Supprimer les groupes ou les zones de volume selon les besoins. Remarques:

<!-- source:cn p3 unit:6 -->

1. La zone audio primaire a toujours audioZoneId zéro.

<!-- source:cn p3 unit:7 -->

2. Les valeurs audioZoneId et occupantZoneId ne doivent pas être dupliquées. occupantZoneId map UserID et DisplayID. Par exemple, trois valeurs occupantZoneId 0, 1 et 2 dans car_audio_configuration.xml définissent les configurations pour trois zones audio.

<!-- source:cn p3 unit:8 -->

3. audioZoneId et occupantZoneId doivent avoir une cartographie unique.

<!-- source:cn p3 unit:9 -->

4. Chaque contexte doit être assigné à une adresse de l'appareil et ne peut être assigné qu'une seule adresse de l'appareil.

<!-- source:cn p3 unit:10 -->

```text
<carAudioConfiguration version="2">
    <zones>
        <zone name="primary zone" isPrimary="true" occupantZoneId="0">
            <volumeGroups>
                <group>
                    <device address="bus0_media_out">
                        <context context="music"/>
                        <context context="announcement"/>
                    </device>
                    <device address="bus6_notification_out">
                        <context context="notification"/>
                        <context context="system_sound"/>
                        <context context="emergency"/>
                        <context context="safety"/>
                        <context context="vehicle_status"/>
                        <context context="alarm"/>
                    </device>
                </group>
                <group>
                    <device address="bus1_navigation_out">
                        <context context="navigation"/>
                    </device>
                    <device address="bus2_voice_command_out">
                        <context context="voice_command"/>
                    </device>
                </group>
                <group>
                    <device address="bus4_call_out">
                        <context context="call"/>
                        <context context="call_ring"/>
                    </device>
                </group>
            </volumeGroups>
        </zone>
    </zones>
</carAudioConfiguration>
```

<!-- source:cn p4 unit:11-0 -->

###  Configuration audio_policy_configuration.xml {#audio_policy_configurationxml-configuration}

<!-- source:cn p4 unit:11-1 -->

Après avoir configuré le XML utilisé par le service de couche supérieure, configurer les flux et les périphériques framework : ajouter attchedDevices, mixport, périphériqueport et les itinéraires entre mixport et périphériqueport. L'exemple ci-dessous définit les appareils, les ports de flux, les ports et les itinéraires requis par la zone audio primaire.

<!-- source:cn p4 unit:12 -->

```text
<modules>
      <!-- Primary Audio HAL -->
      <module name="primary" halVersion="3.0">
          <attachedDevices>
              <!-- One bus per context -->
              <item>bus0_media_out</item>
              <item>bus1_navigation_out</item>
              <item>bus2_voice_command_out</item>
              <item>bus4_call_out</item>
              <item>bus6_notification_out</item>
          </attachedDevices>
          <defaultOutputDevice>bus0_media_out</defaultOutputDevice>
          <mixPorts>
              <mixPort name="mixport_bus0_media_out" role="source"
                       flags="AUDIO_OUTPUT_FLAG_PRIMARY">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
                           channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
              </mixPort>
              <mixPort name="mixport_bus1_navigation_out" role="source">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
                           channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
              </mixPort>
              <mixPort name="mixport_bus2_voice_command_out" role="source">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
                           channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
              </mixPort>
              <mixPort name="mixport_bus4_call_out" role="source">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
                           channelMasks="AUDIO_CHANNEL_OUT_STREO"/>
              </mixPort
              <mixPort name="mixport_bus6_notification_out" role="source">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
                           channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
              </mixPort>
          </mixPorts>
          <devicePorts>
              <devicePort tagName="bus0_media_out" role="sink"
type="AUDIO_DEVICE_OUT_BUS"
                          address="bus0_media_out">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
                  <gains>
                      <gain name="" mode="AUDIO_GAIN_MODE_JOINT"
                            minValueMB="-3200" maxValueMB="600"
                            defaultValueMB="0" stepValueMB="100"/>
                  </gains>
              </devicePort>
              <devicePort tagName="bus1_navigation_out" role="sink"
type="AUDIO_DEVICE_OUT_BUS"
                      address="bus1_navigation_out">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
                  <gains>
                      <gain name="" mode="AUDIO_GAIN_MODE_JOINT"
                            minValueMB="-3200" maxValueMB="600"
                            defaultValueMB="0" stepValueMB="100"/>
                  </gains>
              </devicePort>
              <devicePort tagName="bus2_voice_command_out" role="sink"
type="AUDIO_DEVICE_OUT_BUS"
                          address="bus2_voice_command_out">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
                  <gains>
                      <gain name="" mode="AUDIO_GAIN_MODE_JOINT"
                            minValueMB="-3200" maxValueMB="600"
                            defaultValueMB="0" stepValueMB="100"/>
                  </gains>
              </devicePort>
              <devicePort tagName="bus4_call_out" role="sink"
type="AUDIO_DEVICE_OUT_BUS"
                          address="bus4_call_out">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
                  <gains>
                      <gain name="" mode="AUDIO_GAIN_MODE_JOINT"
                            minValueMB="-3200" maxValueMB="600"
                            defaultValueMB="0" stepValueMB="100"/>
                  </gains>
              </devicePort>
              <devicePort tagName="bus6_notification_out" role="sink"
type="AUDIO_DEVICE_OUT_BUS"
                          address="bus6_notification_out">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
                  <gains>
                      <gain name="" mode="AUDIO_GAIN_MODE_JOINT"
                            minValueMB="-3200" maxValueMB="600"
                            defaultValueMB="0" stepValueMB="100"/>
                  </gains>
              </devicePort>
          </devicePorts>
          <!-- route declaration, i.e. list all available sources for a
given sink -->
          <routes>
              <route type="mix" sink="bus0_media_out"
sources="mixport_bus0_media_out"/>
              <route type="mix" sink="bus1_navigation_out"
sources="mixport_bus1_navigation_out"/>
              <route type="mix" sink="bus2_voice_command_out"
                     sources="mixport_bus2_voice_command_out"/>
              <route type="mix" sink="bus4_call_out"
sources="mixport_bus4_call_out"/>
              <route type="mix" sink="bus6_notification_out"
                     sources="mixport_bus6_notification_out"/>
          </routes>
</module>
```

<!-- source:cn p6 unit:15-0 -->

### Lecture de l'audio passager dans la zone primaire (Android 14) {#play-passenger-audio-in-the-primary-zone-android-14}

<!-- source:cn p6 unit:15-1 -->

Jouer l'audio de la zone passager avec contexte Musique à travers le périphérique de la zone écran primaire. La source décrit le passage de la zone passagers userrid par l'API CarAudioManager allowMediaAudioOnPrimaryZone(long requestId, booleanallowed) pour activer cette fonction.

<!-- source:cn p6 unit:15-2 -->

### Configuration dynamique des zones audio (Android 14) {#dynamic-audio-zone-configuration-android-14}

<!-- source:cn p6 unit:15-3 -->

Dans une zone audio, un contexte peut avoir deux adresses de bus de sortie et basculer entre elles pendant la lecture. Modifier la configuration audio automobile pour les zones dynamiques. L'exemple configure zone 1 config 0 et zone 1 config 1 pour la zone audio ID 1.

<!-- source:cn p6 unit:16 -->

```text
<carAudioConfiguration version="3">
  <zones>
      <zone name="Zone1" audioZoneId="1" occupantZoneId="1">
          <zoneConfigs>
              <zoneConfig name="Zone 1 Config 0" isDefault="true">
                  <volumeGroups>
                      <group>
                          <device address="bus_100">
                              <context context="music"/>
                                  ***
                          </device>
                      </group>
                  </volumeGroups>
              </zoneConfig>
              <zoneConfig name="Zone 1 Config 1">
                  <volumeGroups>
                      <group>
                          <device address="bus_101">
                              <context context="music"/>
                                  ***
                          </device>
                      </group>
                  </volumeGroups>
              </zoneConfig>
          </zoneConfigs>
      </zone>
</zones>
```

<!-- source:cn p6 unit:17 -->

Remarques :

<!-- source:cn p6 unit:18 -->

1. Les deux adresses zoneConfig diffèrent; elles ne peuvent être ajoutées qu'à une zone non primaire.

<!-- source:cn p6 unit:19-0 -->

2. Définir l'adresse de périphérique ajoutée dans audio_policy_configuraion.xml.

<!-- source:cn p6 unit:19-1 -->

### Rétroviseur en zone audio (Android 14) {#audio-zone-mirroring-android-14}

<!-- source:cn p7 unit:20 -->

Le miroir audio permet aux passagers de partager l'audio : deux appareils ou plus reçoivent les mêmes données audio. La configuration suivante définit un périphérique miroir avec adresse bus_1000. Une application externe appelle enableMirrorForAudioZones et transmet la liste miroir zoneID au système. Le système automobile produit des données audio identiques à toutes les adresses de bus associées à ces zoneIDs.

<!-- source:cn p7 unit:21 -->

```text
<carAudioConfiguration version="3">
   <mirroringDevices>
       <mirroringDevice address="bus_1000"/>
   </mirroringDevices>
  <zones>
    ....
  </zones>
</carAudioConfiguration>
```

<!-- source:cn p7 unit:22 -->

## Couverture audio {#audio-focus}

<!-- source:cn p7 unit:23-0 -->

### Les bases audio-focus {#audio-focus-basics}

<!-- source:cn p7 unit:23-1 -->

La focalisation audio permet aux utilisateurs d'entendre le son souhaité lorsque plusieurs applications jouent de l'audio et empêche la confusion de la sortie mixte. Avant de jouer un son, demandez focus; commencez la lecture seulement après que focus est accordé.

<!-- source:cn p7 unit:23-2 -->

### API pour l'acquisition de la focalisation audio {#api-for-acquiring-audio-focus}

<!-- source:cn p7 unit:23-3 -->

Android audioManager fournit requestAudioFocus pour acquérir la focalisation.

<!-- source:cn p7 unit:23-4 -->

### Gestion des demandes de renseignements sur les AAOS {#aaos-focus-request-handling}

<!-- source:cn p7 unit:23-5 -->

CarAudioService décide si une requête de focus réussit à partir de ses paramètres et du contexte actuellement actif. Les règles utilisent une matrice d'interaction : le CarAudioContext demandé et le CarAudioContext actuel du détenteur de focus ont des interactions exclusives, rejetées ou simultanées prédéfinies. Voir https://source.android.com/docs/devices/automotive/audio/audio-focus?hl=zh-cn . La source spécifie audioUseHalDuckingSignals=ture dans car_audio_configuration.xml: pour AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK, audioControl HAL onDevicesToDuckChange est appelé pour réduire le volume. Si faux, les événements de canard ne sont pas envoyés à HAL et la couche supérieure ne fait aucune manipulation.

<!-- source:cn p7 unit:24 -->

## Ajustement du volume {#volume-adjustment}

<!-- source:cn p7 unit:25-0 -->

### Ajustement du volume {#volume-adjustment-1}

<!-- source:cn p7 unit:25-1 -->

Les applications externes devraient utiliser les API CarAudioManger pertinentes pour obtenir et définir le volume. Dans le produit superposition sous l'appareil, définissez config_useFixedVolume=true pour ajuster le volume à travers un amplificateur externe. Les appareils du même volumeGroup dans car_audio_configuration.xml changent le volume ensemble. Définir config_handleVolumeKeysInWindowManager=true dans cette superposition pour envoyer la gestion des clés directement à CarService plutôt que le cadre Android. Définir audioUseCarVolumeGroupMuting=true (recommandé) pour permettre le mutage indépendant de chaque groupe de volume. Avec false (par défaut), le muting individuel de groupe est désactivé et le muting devient maître muet. La gestion des appels de volume de clés et d'interface utilisateur est retournée dans carAudioService au lieu du système Android audio framework; les clés peuvent contrôler seulement le volume de la zone d'écran primaire.

<!-- source:cn p7 unit:26 -->

## Greffons PCM {#pcm-plugins}

<!-- source:cn p8 unit:27-0 -->

Les plugins PCM étendent les capacités des appareils PCM, traitent la conversion de taux d'échantillonnage, copie entre les canaux et autres opérations. Configurez-les par vendor/etc/asound.conf. Pour le format, voir le projet ALSA - la référence de la bibliothèque C: plugins PCM (audio numérique) (alsa-project.org).

<!-- source:cn p8 unit:27-1 -->

### plugin dshare {#dshare-plugin}

<!-- source:cn p8 unit:27-2 -->

Ce plugin partage plusieurs canaux entre plusieurs clients, avec un accès exclusif à chaque canal. Contrairement au plugin share, il n'a pas besoin d'un processus de serveur explicite : les clients accèdent simultanément à un tampon partagé, comme dmix et dsnoop. Les paramètres pris en charge suivent.

<!-- source:cn p8 unit:28 -->

```text
pcm.name {
    type dshare     # Direct sharing
    ipc_perm INT        # IPC permissions (octal, default 0600)
    slave STR
    # or
    slave {         # Slave definition
        pcm STR     # slave PCM name
        # or
        pcm { }     # slave PCM definition
        format STR  # format definition
        rate INT    # rate definition
        channels INT
        period_time INT # in usec
        # or
        period_size INT # in frames
        buffer_time INT # in usec
        # or
        buffer_size INT # in frames
        periods INT # when buffer_size or buffer_time is not specified
    }
    bindings {      # note: this is client independent!!!
        N INT       # maps slave channel to client channel N
    }
}
```

<!-- source:cn p8 unit:29-0 -->

### plugin dsnoop {#dsnoop-plugin}

<!-- source:cn p8 unit:29-1 -->

Ce plugin divise un flux de capture multicanaux entre plusieurs clients, avec un accès exclusif à chaque canal. Les paramètres pris en charge suivent.

<!-- source:cn p8 unit:30 -->

```text
pcm.name {
    type dsnoop     # Direct snoop
    slave STR
    # or
    slave {         # Slave definition
        pcm STR     # slave PCM name
        # or
        pcm { }     # slave PCM definition
        format STR  # format definition
        rate INT    # rate definition
        channels INT
        period_time INT # in usec
        # or
        period_size INT # in frames
        buffer_time INT # in usec
        # or
        buffer_size INT # in frames
        periods INT # when buffer_size or buffer_time is not specified
    }
    bindings {      # note: this is client independent!!!
        N INT       # maps slave channel to client channel N
    }
}
```

<!-- source:cn p9 unit:32 -->

## HAL audio {#audio-hal}

<!-- source:cn p9 unit:33-0 -->

Android gère le son d'application, contrôle les applications, et conduit leur son à HAL selon le type. HAL sélectionne les périphériques de sortie correspondants et les conduit vers des haut-parleurs appropriés.

<!-- source:cn p9 unit:33-1 -->

### Dispositifs de sortie {#output-devices-1}

<!-- source:cn p9 unit:33-2 -->

Au niveau Audio HAL, AUDIO_DEVICE_OUT_BUS fournit des périphériques de sortie automobile génériques avec des ports adressables, chacun représentant un port de périphérique physique. La source s'attend à ce que AUDIO_DEVICE_OUT_BUS soit le seul type de sortie automobile pris en charge. Le type est passé par start_output_stream ; l'adresse BUS est fixée au démarrage lorsque open_output_stream ouvre le flux.

<!-- source:cn p9 unit:34 -->

```text
if (out->devices[i] == AUDIO_DEVICE_OUT_SPEAKER ||
  out->devices[i] == AUDIO_DEVICE_OUT_WIRED_HEADSET ||
  out->devices[i] == AUDIO_DEVICE_OUT_WIRED_HEADPHONE ||
  out->devices[i] == AUDIO_DEVICE_OUT_BUS) {
  audio_devices_t route_device = out->devices[i];
  route_pcm_card_open(adev->dev_out[SND_OUT_SOUND_CARD_SPEAKER].card,
getRouteFromDevice(route_device));
  if (out->address == NULL) {
      card = adev->dev_out[SND_OUT_SOUND_CARD_SPEAKER].card;
      device = adev->dev_out[SND_OUT_SOUND_CARD_SPEAKER].device;
  } else {
      if (strcmp(out->address, "bus0_media_out") == 0) {
          card = 103;
          device = 0;
      } else if (strcmp(out->address, "bus1_navigation_out") == 0) {
           card = 103;
           device = 1;
      } else if (strcmp(out->address, "bus2_voice_command_out") == 0) {
           card = 103;
           device = 2;
      } else if (strcmp(out->address, "bus4_call_out") == 0) {
           card = 103;
           device = 3;
      } else if (strcmp(out->address, "bus6_notification_out") == 0) {
           card = 103;
           device = 4;
      } else if (strcmp(out->address, "bus100_audio_zone_1") == 0) {
          card = 103;
          device = 5;
      } else if (strcmp(out->address, "bus200_audio_zone_2") == 0) {
          card = 103;
          device = 6;
      } else if (strcmp(out->address, "bus300_audio_zone_3") == 0) {
          card = 103;
          device = 7;
      } else {
          card = 103;
          device = 0;
      }
  }
}
```

<!-- source:cn p10 unit:36-0 -->

### Dispositifs d'entrée {#input-devices}

<!-- source:cn p10 unit:36-1 -->

Au cours de l'enregistrement, Audio HAL reçoit openInputStream avec un paramètre AudioSource indiquant comment gérer le flux audio enregistré.

<!-- source:cn p10 unit:36-2 -->

### Notes importantes {#important-notes}

<!-- source:cn p10 unit:37 -->

1. Les ID de cartes et de périphériques en asound.conf doivent correspondre à la configuration HAL. Par exemple, bus0_media_out utilise cardID 103 et le périphérique 0; asound.conf doit définir le nœud PCM correspondant pcmC103D0p.

<!-- source:cn p10 unit:38 -->

2. La source nécessite la numérotation de la carte son pour les plugins dshare/dsnoop pour commencer à 100.

<!-- source:cn p10 unit:39 -->

## HAL de contrôle audio {#audiocontrol-hal}

<!-- source:cn p10 unit:40-0 -->

AudioControl HAL est le contrôle audio-matériel automobile HAL introduit dans AAOS. Le service audio automobile communique avec lui. Matériel externe, comme les instruments et les radios, signale l'état sonore au service par l'intermédiaire de HAL; l'état audio AAOS peut également interagir avec le matériel audio externe par l'intermédiaire de HAL.

<!-- source:cn p10 unit:40-1 -->

### Contrôle du volume (Android 12 support) {#volume-control-android-12-support}

<!-- source:cn p10 unit:40-2 -->

Le service audio Android 12 automobile contrôle le volume externe de matériel audio automobile par l'intermédiaire d'AudioControl HAL. La source dit Android 14 ne supporte pas encore cela ; d'autres fonctions telles que le canardage et l'équilibre ne sont pas encore supportés.

<!-- source:cn p10 unit:41 -->

## Audio {#aaudio}

<!-- source:cn p10 unit:42-0 -->

### Concepts de base {#basic-concepts-1}

<!-- source:cn p10 unit:42-1 -->

AAudio est une API audio introduite dans Android 8.0 et plus tard. Son chemin de données à faible latence réduit le délai de lecture et d'enregistrement lorsqu'il est utilisé avec un HAL et un pilote compatible MMAP. AAudio a des modes partagés et exclusifs. En mode exclusif, le code d'application client écrit directement dans un tampon mémorisé partagé avec le pilote ALSA. En mode partagé, un mixeur fonctionnant dans AudioServer utilise le tampon MMAP. Le mode exclusif contourne le mélangeur et réduit considérablement la latence.

<!-- source:cn p10 unit:42-2 -->

### Ajout de la configuration {#adding-configuration}

<!-- source:cn p10 unit:42-3 -->

AAudio MMAP n'est pas activé dans le SDK par défaut.

<!-- source:cn p10 unit:43 -->

1. Activer AAudio dans build.prop dans le répertoire de produits.

<!-- source:cn p10 unit:44 -->

```text
PRODUCT_PROPERTY_OVERRIDES += aaudio.mmap_policy=2
PRODUCT_PROPERTY_OVERRIDES += aaudio.mmap_exclusive_policy=2
```

<!-- source:cn p10 unit:45 -->

Choisissez 1, 2 ou 3 selon le cas; 2 est recommandé. 1 = AAUDIO_POLICY_NEVER : chemin legs seulement, pas de MMAP. 2 = AAUDIO_POLICY_AUTO : essayez MMAP, en revenant sur le chemin de l'héritage si elle échoue ou n'est pas disponible. 3 = AAUDIO_POLICY_ALWAYS: MMAP seulement, sans retour en arrière.

<!-- source:cn p10 unit:46 -->

2. Configurez la carte de sortie et le périphérique pour AAudio. La propriété suivante sélectionne la carte pour le chemin de sortie AAudio. Sans cela, le SDK par défaut pour la carte 1, périphérique 0.

<!-- source:cn p10 unit:47 -->

```text
PRODUCT_PROPERTY_OVERRIDES += aaudio.mmap_card=card:0dev:0
```

<!-- source:cn p11 unit:48 -->

3. Ajouter des ports de flux MMAP à audio_policy_configuration.xml. Ajouter les mixports mmap_no_irq_out et mmap_no_irq_in comme montré et créer des itinéraires vers leurs périphériques. channelMasks en XML, le nombre de canaux TDM en DTS et le nombre de canaux que HAL configure pour le noyau doivent être d'accord. La valeur par défaut du SDK est de huit canaux.

<!-- source:cn p11 unit:49 -->

```text
<mixPort name="mmap_no_irq_out" role="source"
flags="AUDIO_OUTPUT_FLAG_DIRECT|AUDIO_OUTPUT_FLAG_MMAP_NOIRQ">
 <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
          samplingRates="48000"
channelMasks="AUDIO_CHANNEL_OUT_STEREO,AUDIO_CHANNEL_INDEX_MASK_8"/>
</mixPort>
<mixPort name="mmap_no_irq_in" role="sink"
flags="AUDIO_INPUT_FLAG_MMAP_NOIRQ">
 <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"

samplingRates="8000,11025,12000,16000,22050,24000,32000,44100,48000"

channelMasks="AUDIO_CHANNEL_IN_MONO,AUDIO_CHANNEL_IN_STEREO,AUDIO_CHANNEL_IN_FRONT_BACK"/>
</mixPort>
<routes>
 <route type="mix" sink="bus0_media_out"
sources="mixport_bus0_media_out,mmap_no_irq_out"/>
 <route type="mix" sink="mmap_no_irq_in"
    sources="Built-In Mic,Built-In Back Mic,Echo-Reference Mic"/>
</routes>
```

{% endraw %}
