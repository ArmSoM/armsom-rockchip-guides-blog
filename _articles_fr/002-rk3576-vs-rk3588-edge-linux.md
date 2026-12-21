---
title: 'RK3576 ou RK3588 : choisir une carte ArmSoM pour Linux en périphérie'
description: Comparez les interfaces CPU, mémoire, NPU et carte RK3576 et RK3588. Choisissez Sige5, Sige7, CM5, AIM7 ou LM7 et inspectez un prototype Linux avec des commandes pratiques.
excerpt: Comparez les interfaces CPU, mémoire, NPU et carte RK3576 et RK3588. Choisissez Sige5, Sige7, CM5, AIM7 ou LM7 et inspectez un prototype Linux avec des commandes pratiques.
translation_key: 002-rk3576-vs-rk3588-edge-linux
slug: rk3576-vs-rk3588-edge-linux
lang: fr
date: '2026-10-12'
last_modified_at: '2026-12-01'
author: Rédaction ArmSoM
category: migration
content_type: platform-reference
evidence_label: Comparaison des plateformes
products:
- Sige5
- Sige7
- CM5
- AIM7
- LM7
tags:
- RK3576
- RK3588
- Linux
- ArmSoM
- Sige5
- Sige7
- CM5
- AIM7
- LM7
keywords: RK3576 vs RK3588, ArmSoM, Sige5, Sige7, CM5, AIM7, LM7, Linux
image: /assets/002-rk3576-vs-rk3588-edge-linux-flow.svg
social_image: /assets/social/002-rk3576-vs-rk3588-edge-linux-en.webp
social_image_alt: RK3576 ou RK3588 ? Partez des caractéristiques de la carte
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

**Choisissez le RK3576 si les interfaces du Sige5 ou du CM5, une capacité mémoire maximale de 16 GB et la charge mesurée de votre application répondent aux besoins du projet. Évaluez le RK3588 si vous avez besoin d’un bus mémoire plus large, de la connexion NVMe PCIe 3.0 ×4 et des deux ports 2,5GbE du Sige7, ou d’une marge CPU/GPU pour des tâches simultanées.** Les deux plateformes annoncent 6 TOPS ; ce chiffre ne suffit pas à déterminer laquelle exécutera le mieux votre application.

Ce guide relie les spécifications des puces aux cartes ArmSoM, au logiciel Linux et à une procédure d'acceptation. Il utilise une documentation publiée vérifiée le 18 novembre 2026 ; les recommandations en matière de charge de travail sont des conseils d'ingénierie et non les résultats d'un benchmark comparatif ArmSoM. Les modes de fonctionnement réels dépendent de la révision de la carte, de la carte porteuse et du BSP.

![Carte de sélection RK3576 et RK3588 pour les cartes et modules ArmSoM](/assets/002-rk3576-vs-rk3588-edge-linux-flow.svg)

## 1. Qu'est-ce qui diffère réellement entre RK3576 et RK3588? {#1-what-actually-differs-between-rk3576-and-rk3588}

| Article | RK3576 | RK3588 | Que vérifier dans votre projet |
|---|---|---|---|
| CPU | 4 × Cortex-A72 + 4 × Cortex-A53 | 4 × Cortex-A76 + 4 × Cortex-A55 | Temps CPU pour la logique applicative, le prétraitement, les bases de données et les conteneurs |
| GPU | Mali-G52 MC3 | Mali-G610 MC4 | Pilote graphique, compositeur, prise en charge API et charge de travail d'affichage réelle |
| NPU | Deux cœurs ; 6 TOPS INT8 annoncés sous condition de calcul creux (sparsité) | Trois cœurs ; 6 TOPS annoncés | Conversion de modèle, opérateurs pris en charge, précision, planification de base et latence |
| Interface mémoire | 2×16 bits; LPDDR4/4X/5; jusqu'à 16 GB espace d'adresse | 4×16 bits; LPDDR4/4X/5; jusqu'à 32 GB espace d'adresse | Mémoire réellement installée sur la carte et utilisation maximale des applications |
| PCIe | Ressources PCIe 2.1, y compris les interfaces multiplexées | PCIe 3.0 et ressources PCIe supplémentaires | Voies exposées, routage des opérateurs, PHY partagés et vitesse de liaison négociée |
| Médias | ISP, RGA, codecs matériels et interfaces d'affichage multiples | ISP, RGA, codecs matériels, écrans multiples et HDMI RX | Limites spécifiques aux codecs, pilotes de capteurs et modes simultanés pris en charge |
| Famille de logiciels NPU | RKNN-Toolkit2 / RKNPU2 | RKNN-Toolkit2 / RKNPU2 | Un outil de conversion, un runtime et un pilote de noyau compatibles pour chaque cible |

Les caractéristiques des puces proviennent des [spécifications RK3576](https://www.rock-chips.com/a/en/products/RK35_Series/2024/1212/2033.html), des [spécifications RK3588](https://www.rock-chips.com/a/en/products/RK35_Series/2022/0926/1660.html) et des fiches techniques présentées dans nos [guides RK3576](/fr/articles/rk3576-datasheet-v10/) et [RK3588](/fr/articles/rk3588-datasheet-v14/). Elles ne décrivent pas les connecteurs disponibles sur chaque produit.

Le bus mémoire est plus large sur RK3588, mais ce n'est pas une promesse de deux fois le débit d'application. Le type et l'horloge DRAM, le comportement cache, les copies de mémoire et les clients concurrents affectent tous la bande passante utilisable. De même, les noms de cœur du CPU n'établissent pas de multiplicateur de performance fixe ni de comparaison puissance-consommation.

Pour la vidéo, distinguez **le décodage, l’encodage et la sortie d’affichage**. Les spécifications détaillées du RK3588 indiquent des maxima différents pour H.265 et AV1 : la mention « 8K » ne s’applique pas à tous les codecs. Pour le RK3576, l’ancienne fiche technique complète et les fiches de présentation plus récentes présentent également les limites vidéo de manière différente. Choisissez un codec, un profil, une profondeur de couleur, une résolution et une fréquence d’images précis, puis vérifiez cette combinaison sur l’image système prévue. Ne combinez pas simplement les valeurs maximales de documents différents.

## 2. Sige5 versus Sige7: comparez les connecteurs que vous pouvez utiliser {#2-sige5-versus-sige7-compare-the-connectors-you-can-use}

Pour un prototype SBC, le routage de la carte est plus immédiatement utile que le diagramme de bloc complet de SoC. Le manuel actuel [Sige5](https://docs.armsom.org/armsom-sige5) et [Sige7 manuel](https://docs.armsom.org/armsom-sige7) fournissent ces distinctions:

| Élément du tableau | ArmSoM Sige5 | ArmSoM Sige7 |
|---|---|---|
| Processeur | RK3576 | RK3588 |
| Configurations de RAM répertoriées | 8/16 GB, 32 bits LPDDR4X | 8/16/32 GB, 64 bits LPDDR4/4X |
| Prise NVMe | Clé M.2 M, PCIe 2.1 ×1 | Clé M.2 M, PCIe 3.0 ×4 |
| Réseau filaire | 2 × Gigabit Ethernet | 2 × 2,5 Gigabit Ethernet |
| Connecteurs de caméra | 2 × MIPI CSI à quatre voies | 2 × MIPI CSI à quatre voies |
| Interfaces d'affichage | HDMI, DisplayPort USB-C et MIPI DSI | HDMI, DisplayPort USB-C et MIPI DSI |
| Empreinte de la carte | 92 × 62 mm | 92 × 62 mm |

Un SSD compatible PCIe 3.0 ×4 peut négocier une connexion plus lente et plus étroite sur un autre hôte. Ses performances de bureau annoncées ne sont pas répercutées sur le lien ×1 de Sige5. Les deux manuels identifient le socket M.2 comme NVMe ; n'achetez pas un disque M.2 SATA simplement parce que le connecteur semble similaire.

Pour les ports 2,5GbE de Sige7, le switch, le câble et le homologue doivent également prendre en charge le mode négocié. Deux ports ne fournissent pas automatiquement une connexion deux fois plus rapide. De même, deux connecteurs CSI n'établissent pas la compatibilité des caméras : vérifiez le pilote du capteur, le câblage des voies, les rails d'alimentation, l'horloge, l'arborescence des périphériques et le réglage du ISP.

Les dimensions de la carte partagée simplifient la planification initiale du boîtier, mais n'établissent pas des dégagements de montage, des positions de connecteur ou une compatibilité des broches électriques identiques. Confirmez les dessins mécaniques avant de réutiliser un boîtier.

## 3. D'une carte de développement à CM5, AIM7 ou LM7 {#3-from-a-development-board-to-cm5-aim7-or-lm7}

Un SBC fournit déjà des connecteurs et une grande partie des circuits environnants. Un module de calcul déplace une partie de cette intégration sur votre opérateur.

| Produit | Plateforme et format | Point de départ approprié |
|---|---|---|
| [CM5](https://www.armsom.org/cm5) | RK3576; 55 × Module 40 mm | Un support personnalisé compact pour un terminal, une passerelle ou un appareil de vision |
| [AIM7](https://www.armsom.org/aim7) | RK3588; module SO-DIMM à 260 broches | Un module de calcul amovible sur support validé |
| [LM7](https://www.armsom.org/lm7) | RK3588; 45 × Module LGA 50 mm | Un module soudé intégré dans un support de production |

La [documentation CM5](https://docs.armsom.org/armsom-cm5) distingue les configurations V1.3 avec LPDDR5 et V2.0 avec LPDDR4X. La prise en charge de la LPDDR5 par le RK3576 ne signifie pas que toutes les cartes Sige5 ou tous les modules CM5 utilisent cette mémoire. Vérifiez la référence commandée et sa révision.

Pour [AIM7](https://docs.armsom.org/armsom-aim7), vérifiez son pinout et la configuration validée du support; un contour correspondant du module ne garantit pas la compatibilité avec chaque support Jetson ou avec le logiciel CUDA. Pour [LM7](https://docs.armsom.org/armsom-lm7), inclure l'assemblage, l'intégrité du signal de porte, le séquençage de puissance et la stratégie de réparation dans la décision. Le passage d'un SBC à un module nécessite toujours une nouvelle validation périphérique et périphérique.

## 4. Sélectionner par l'application entière {#4-select-by-the-whole-application}

### Caméra IA et inspection industrielle {#camera-ai-and-industrial-inspection}

Un pipeline de caméra comprend la capture, le traitement ou le décodage ISP, le redimensionnement/conversion des couleurs, l'inférence et le post-traitement. Commencez avec Sige5 lorsque ses chemins de caméra et son budget mémoire répondent aux exigences du prototype. Considérez Sige7 lorsque des services simultanés supplémentaires, la mise en mémoire tampon de trame ou le traitement CPU/GPU rendent ces ressources limitantes. Aucun des deux choix ne garantit un nombre particulier de flux de caméras AI.

Mesurez le temps écoulé entre l'arrivée de la trame et un résultat utilisable, y compris les files d'attente et les transferts de mémoire. Un faible temps d'inférence peut coexister avec une faible latence de bout en bout si le redimensionnement du processeur ou les copies de trames dominent. Le [référentiel RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2) répertorie les deux plates-formes, mais chaque modèle doit être converti et vérifié pour la cible prévue.

### NAS, enregistrement de données et passerelles réseau {#nas-data-logging-and-network-gateways}

Sige5 mérite d'être évalué lorsque la double connexion Gigabit Ethernet et une connexion NVMe à voie unique répondent aux exigences. Sige7 offre un point de départ plus solide pour une conception nécessitant une double connexion 2,5 GbE et une connexion NVMe plus large. Il s’agit de différences d’interface et non de taux de transfert de fichiers mesurés.

Incluez le chiffrement, le comportement du système de fichiers, l'accès aux petits fichiers, la température du SSD et la récupération après coupure de courant dans l'essai. Un contrôleur SATA dans la spécification de la puce ne transforme pas un socket de carte uniquement NVMe en un socket SATA.

### IHM, kiosques et terminaux d'affichage {#hmi-kiosks-and-display-terminals}

Pour un terminal avec une configuration d'écran définie, prouver d'abord les timings du panneau, l'entrée tactile, le compositeur et le chemin vidéo matériel. Évaluer RK3588 lorsque la charge de travail graphique ou d'affichage simultanée réelle nécessite plus de salle de tête. Ne pas déduire la prise en charge d'un arrangement multi-affichage particulier à partir du nombre total de moteurs d'affichage SoC; les connecteurs peuvent partager des ressources et le BSP doit supporter la combinaison.

### Conteneurs et services de périphérie {#containers-and-edge-services}

Pour une passerelle exécutant une base de données, un service de courtage de messages et d'inférences, une mémoire budgétaire pour le système d'exploitation, le modèle, les tampons frame, le cache du système de fichiers et les files d'attente de pointe. Les produits RK3588 offrant 32 GB peuvent être utiles lorsqu'une exigence de mémoire mesurée dépasse 16 GB.

## 5. Choisissez l'image Linux avant de geler le matériel {#5-choose-the-linux-image-before-freezing-the-hardware}

« Démarrage Linux » et « tous les accélérateurs fonctionnent dans mon application » sont des points d'acceptation différents. Commencez par l'image recommandée pour la carte exacte dans [Documentation de démarrage d'ArmSoM](https://docs.armsom.org/getting-started), puis enregistrez ses versions de noyau et de package.

| Couche logicielle | Vérifiez avant de vous engager dans une conception |
|---|---|
| Chargeur de démarrage, noyau et arborescence des périphériques | Révision correcte de la carte, configuration du régulateur, multiplexage des broches et périphériques activés |
| Graphiques et affichage | Pilote du noyau, espace utilisateur Mesa ou fournisseur, compositeur et versions d'API requises |
| Traitement vidéo et image | Bibliothèques MPP/RGA ainsi que l'intégration réelle de l'accélération de l'application |
| NPU | Objectif de conversion, runtime RKNN, compatibilité des pilotes et précision du modèle |
| Entretien du produit | Mises à jour d'images, correctifs de sécurité, procédure de récupération et référence de version détenue |

[Rockchip MPP](https://github.com/rockchip-linux/mpp) fournit des composants de traitement multimédia ; la simple installation de FFmpeg ou GStreamer ne prouve pas qu'une version choisie les utilise. Vérifiez les journaux d'application et la charge du processeur lors de la lecture de fichiers représentatifs. Les BSP des fournisseurs et les distributions orientées amont peuvent exposer différents ensembles de fonctionnalités, même sur la même carte.

Pour la conversion RKNN-Toolkit2, utilisez `target_platform="rk3576"` ou `target_platform="rk3588"` selon le cas et conservez les artefacts de modèle distincts. Ne présumez pas qu’un modèle converti, un masque principal NPU, une image de démarrage ou une arborescence de périphériques peuvent être copiés sans modification entre les deux plates-formes. Conservez le modèle, les données d'étalonnage et les versions du SDK/runtime dans l'enregistrement de déploiement.

## 6. Inspecter un prototype Linux avec des commandes réelles {#6-inspect-a-linux-prototype-with-real-commands}

Les commandes suivantes lisent les informations système ; ils ne flashent pas le stockage et ne modifient pas les paramètres de l'horloge. Ce sont des exemples pour un shell Linux, pas pour Android ADB. La disponibilité dépend de l'image. Des utilitaires manquants ou des autorisations restreintes ne prouvent pas que le matériel est absent.

### Identifiez la carte, le système d'exploitation et la mémoire {#identify-the-board-os-and-memory}

```bash
uname -a
cat /etc/os-release
for f in /proc/device-tree/model /proc/device-tree/compatible; do
  if [ -r "$f" ]; then
    printf '\n%s\n' "$f"
    tr '\000' '\n' < "$f"
  fi
done
command -v lscpu >/dev/null 2>&1 && lscpu
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
```

`MemTotal`/`free` signale la mémoire disponible pour Linux, qui peut être inférieure à la capacité physique de la RAM en raison des régions réservées. `lsblk` identifie l'arrangement de stockage actif ; ce n'est pas un test de débit. Enregistrez la révision matérielle de l'étiquette de la carte ainsi que ces sorties.

### Vérifiez les liens PCIe, USB et réseau {#check-pcie-usb-and-network-links}

```bash
command -v lspci >/dev/null 2>&1 && lspci -nn
command -v lsusb >/dev/null 2>&1 && lsusb -t
for d in /sys/bus/pci/devices/*; do
  [ -d "$d" ] || continue
  printf '\n%s\n' "${d##*/}"
  for f in current_link_speed current_link_width; do
    [ -r "$d/$f" ] && { printf '%s: ' "$f"; cat "$d/$f"; }
  done
done
if command -v ethtool >/dev/null 2>&1; then
  for d in /sys/class/net/*; do
    name=${d##*/}
    [ "$name" = lo ] && continue
    printf '\n%s\n' "$name"
    ethtool "$name"
  done
fi
```

Les valeurs PCIe correspondent à l'état actuel de la liaison et non à une référence en matière de bande passante. Examinez une liaison étroite, une génération inattendue, un repli USB 2.0 ou une négociation Ethernet 100 Mb/s avant de comparer les performances des applications. Si une image ne dispose pas de ces utilitaires, les noms typiques des packages Debian/Ubuntu sont `pciutils`, `usbutils` et `ethtool`.

### Rechercher des points de terminaison de caméra et d'affichage {#find-camera-and-display-endpoints}

```bash
command -v v4l2-ctl >/dev/null 2>&1 && v4l2-ctl --list-devices
if command -v media-ctl >/dev/null 2>&1; then
  for d in /dev/media*; do
    [ -e "$d" ] || continue
    media-ctl -d "$d" -p
  done
fi
for d in /sys/class/drm/card*-*; do
  [ -r "$d/status" ] || continue
  printf '\n%s\n' "${d##*/}"
  cat "$d/status"
  [ -r "$d/modes" ] && cat "$d/modes"
done
```

L'existence de `/dev/video*` ne prouve pas qu'il s'agit de votre caméra : les appareils codecs peuvent également utiliser des nœuds vidéo. Identifiez le capteur et le graphique du support, puis capturez-le avec l'exemple pris en charge par la carte. Un mode HDMI répertorié par DRM est un mode annoncé et ne constitue pas une preuve que l'ensemble du pipeline de rendu ou de lecture le prend en charge. `v4l2-ctl` et `media-ctl` sont communément fournis par `v4l-utils`.

### Observez la température et la fréquence pendant votre charge de travail {#observe-temperature-and-frequency-during-your-workload}

```bash
for d in /sys/class/thermal/thermal_zone*; do
  [ -r "$d/temp" ] || continue
  printf '%s ' "${d##*/}"
  [ -r "$d/type" ] && tr '\n' ' ' < "$d/type"
  cat "$d/temp"
done
for d in /sys/devices/system/cpu/cpufreq/policy*; do
  [ -d "$d" ] || continue
  printf '\n%s\n' "${d##*/}"
  for f in scaling_governor scaling_cur_freq scaling_max_freq; do
    [ -r "$d/$f" ] && { printf '%s: ' "$f"; cat "$d/$f"; }
  done
done
```

Les températures de la zone thermique sont normalement en millidegrés Celsius; les valeurs de cpufreq indiquées sont en kHz. Les noms de zone et les fichiers exposés dépendent du BSP. Ces relevés sont des instantanés, non des mesures de puissance électrique ou une preuve de throttling. Répétez les observations sous la même charge de travail et corrélez les changements de fréquence avec la température et la latence.

## 7. Exécuter un test d'acceptation qui peut modifier la décision {#7-run-an-acceptance-test-that-can-change-the-decision}

![Pipeline de validation Edge Linux et les mesures nécessaires à chaque étape](/assets/002-rk3576-vs-rk3588-edge-linux-validation.svg)

Utilisez les mêmes données d'entrée, paramètres de modèle et configuration de service sur les deux candidats. Autorisez les pilotes spécifiques à la carte et la conversion de modèles spécifiques à la cible, et enregistrez ces différences. Un exemple d'exigence telle que « deux flux de caméra 1080p plus un enregistrement d'événement » est une définition de test et non une affirmation selon laquelle l'un ou l'autre des produits l'a déjà réussi.

| Zone d'acceptation | Enregistrer | Problème typique à résoudre |
|---|---|---|
| Couverture fonctionnelle | Tous les modes périphériques et simultanés requis | Connecteur présent mais pilote ou ressource partagée indisponible |
| Performances des applications | Débit soutenu, latence p50/p95 et profondeur de file d'attente | Le prétraitement du processeur ou les copies de tampon dominent le temps NPU |
| Mémoire et stockage | Mémoire maximale, activité d'échange, comportement d'écriture et espace libre | L'ensemble de travail ou les rafales d'enregistrement dépassent le budget |
| Fonctionnement soutenu | Durée de la charge de travail, conditions ambiantes, enceinte et températures | Les limites de chaleur ou de puissance modifient les performances après l'échauffement |
| Récupération et mises à jour | Résultats du redémarrage, de la reconnexion des périphériques et de la restauration | Une exécution d'atelier réussie ne peut pas être reproduite après une mise à jour |

Fixer les limites de réussite/échec à partir des exigences du produit avant l'essai. Comparer le coût total du système, y compris le refroidissement, le stockage, l'alimentation et le travail de porteuse; aucun -RK3576 général utilise toujours moins de puissance.

## 8. Questions communes de sélection {#8-common-selection-questions}

### Le même 6 TOPS signifie-t-il les mêmes performances de l'IA ? {#does-the-same-6-tops-mean-the-same-ai-performance}

- Non, c'est pas vrai. La figure indiquée par RK3576 , comprend une condition de sparsité, et le support du modèle/opérateur, le mouvement des données et l'ordonnancement sont également importants. Comparez le même modèle avec la précision et la latence de bout en bout sur la pile logicielle prévue.

### Puis-je réutiliser une image Sige5 sur Sige7 ? {#can-i-reuse-a-sige5-image-on-sige7}

Utilisez la bonne image pour chaque tableau. Les sources d'application ou les conteneurs portables peuvent être réutilisables, mais les composants de démarrage, les arborescences de périphériques et les bibliothèques d'accélérateurs nécessitent une validation spécifique à la plate-forme.

### RK3588S est-il interchangeable avec RK3588 ici ? {#is-rk3588s-interchangeable-with-rk3588-here}

No. RK3588S a des ressources périphériques différentes. Cette comparaison est PCIe Sige7 et les énoncés réseau décrivent Sige7, pas CM7S ou Sige7S. Voir le [Guide RK3588S](/fr/articles/rk3588s-chip-guide/) séparé avant de sélectionner ces produits.

### Avec quel produit ArmSoM dois-je commencer ? {#which-armsom-product-should-i-start-with}

Commencez par [Sige5](https://www.armsom.org/sige5) ou [Sige7](https://www.armsom.org/sige7) pour valider les périphériques et logiciels accessibles. Déplacez-vous vers CM5, AIM7 ou LM7 lorsque les exigences de la carte porteuse, de la taille et de la fabrication sont claires. Conserver le manuel de la carte à côté du tableau des exigences pendant toute la transition.

## 9. Poursuivre la mise en œuvre des guides {#9-continue-with-the-implementation-guides}

- [Architecture de puces RK3576 et planification de l'application](/fr/articles/rk3576-chip-guide/)
- [Architecture de puces RK3588 et planification de l'application](/fr/articles/rk3588-chip-guide/)
- [RKNN2 versus RKNN3: choisissez la pile logicielle NPU correcte](/fr/articles/rockchip-npu-rknn2-rknn3-getting-started/)
- [Guide de développement Rockchip MPP](/fr/articles/089-rockchip-mpp/)
- [Projets Armbian avec Sige5 et Sige7](/fr/articles/sige5-sige7-armbian-projects/)
