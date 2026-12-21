---
title: Rockchip Android démarrage / animation de bas en bas et son
description: Personnalisez les archives d'animation de démarrage et d'arrêt Android, les formats audio, le calendrier des cadres et l'emballage ODM.
excerpt: Personnalisez les archives d'animation de démarrage et d'arrêt Android, les formats audio, le calendrier des cadres et l'emballage ODM.
translation_key: 260-rockchip-android-boot-shutdown-animation
slug: 260-rockchip-android-boot-shutdown-animation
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


Source:RK-SM-YF-202 V1.1,bilingue chinois/anglais. S'applique à Android8.1 et plus tard dans le SDK documenté;V1.1 met à jour Android Q. Ce sont des instructions Rockchip, pas des tests ArmSoM ou une confirmation pour chaque version ultérieure. Aucune commande exécutée. Les deux captures d'écran se produisent une fois dans le PDF bilingue, avec l'interface utilisateur chinoise; aucune capture d'écran en anglais séparée n'existe. Toutes les langues conservent ces originaux.

## 1 Aperçu général {#1-overview}

Cela couvre la personnalisation du son de démarrage Android, son de Shutdown, animation de démarrage et animation d'arrêt. Pour une configuration rapide voir §2.

## 2 Configuration rapide {#2-quick-setup}

### 2.1 Activer et désactiver {#21-enable-and-disable}

Dans device/rockchip/common/BoardConfig.mk changer BOOT_SHUTDOWN_ANIMATION_RINGING de faux à vrai. Cela permet d'emballer les fichiers dans le firmware pendant la compilation. false désactive l'emballage à temps de construction.

```make
BOOT_SHUTDOWN_ANIMATION_RINGING := true
```

### 2.2 Emplacements des fichiers {#22-file-locations}

Animation et son ont été combinés depuis Android7.0. Copiez l'animation de démarrage/décrochage, y compris le son, dans les chemins sources respectifs ci-dessous. La sortie de construction est $OUT/odm/media/;flash odm.img pour le matériel ajouté à prendre effet.

| Utilisation | Voie de la source | Chemin du périphérique |
| --- | --- | --- |
| Démarrage | périphérique/puce à roche/common/bootshutdown/bootanimation.zip | /odm/media/bootanimation.zip |
| Arrêt | périphérique/puce à roche/commun/bootshutdown/shutdownanimation.zip | /odm/media/shutdownanimation.zip |

### 2.3 Construction de la sortie {#23-build-output}

Les supports compilés sont placés sous $OUT/odm/media/. Flash odm.img pour que l'animation et les fichiers sonores ajoutés prennent effet.

## 3 Exigences relatives aux fichiers {#3-file-requirements}

Le son de démarrage doit être WAV; le son de bas en bas doit être WAV ou OGG. Les images doivent être PNG avec profondeur de bit de couleur8 et dimensions adaptées à la résolution d'affichage.

### 3.1 Construire bootanimation.zip {#31-build-bootanimationzip}

L'animation de démarrage est une séquence de cadres PNG individuels, pas un seul GIF. Cadres de paquet comme bootanimation.zip en utilisant ZIP Store (pas de compression). desc.txt est enregistré au format ANSI et spécifie la taille de l'image, le taux d'images, le nombre de répétitions et les noms de dossiers. part0 détient des cadres PNG de première étape;part1 détient des cadres de deuxième étape. La capture d'écran d'archive contient également la partie2, bien que l'exemple décrit ne définisse que la partie0/part1.

![Contenu de l'archive: UI chinois en source bilingue](/assets/localized/figures/en/59ec24ec427c389cfaac.webp)

Contenu de l'archive : UI chinois en source bilingue - figure source originale; page 7 (BILINGUAL) en format PDF.

```text
480 427 30
p 1 0 part0
p 0 10 part1
```

Ligne1 signifie largeur480, hauteur427,30 cadres/s. Chaque ligne suivante est marqueur,compte de répétition,pause dans les durées d'images,et répertoire. La source nécessite le marqueur p. Répéter0 signifie la répétition infinie de cette étape ; ainsi, la partie0 répète une fois avec pause0, et la partie1 répète indéfiniment avec pause10. Un cadre à30fps dure1/30s. .33.3ms, donc pause10 représente environ33ms. Pendant les pauses, le processus d'animation dort, laissant du temps CPU pour l'initialisation du système. La source note que les pauses plus longues peuvent accélérer le démarrage mais affecter l'apparence.

Préparer une séquence d'animation continue, redimensionner les cadres en lot pour convenir au panneau cible et exporter PNG avec des noms séquentiels tels que0000.png,0001.png. Placer les cadres dans la partie0/part1 et adapter desc.txt. La capture d'écran source illustre les fichiers PNG numérotés.

![Cadres PNG séquentiels (pas une boîte de dialogue de paramètres ZIP)](/docs/rockchip-android-boot-shutdown-animation/images/zip-store.webp)

Cadres PNG séquentiels (pas une boîte de dialogue de paramètres ZIP) - Figure source originale; page 9 (BILINGUAL).

Enfin créez bootanimation.zip:le format d'archive doit être ZIP et la méthode doit être Store; sinon le système décrit ne peut pas le lire. Remplacer l'animation originale après la création réussie. Le texte chinois nécessite en outre bootanimation.zip permissions755; le paragraphe parallèle anglais omet cette phrase. Préservez cette exigence chinoise et vérifiez-la pour le SDK cible.

{% endraw %}
